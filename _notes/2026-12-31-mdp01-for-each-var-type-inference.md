---
layout: post
title: "The for-each var bug that wasn't about local classes"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [mvel/javaparser-mvel]
tags: [symbol-solver, type-inference, var, for-each, local-classes]
---

# The for-each var bug that wasn't about local classes

Issue #24 reported that the symbol solver couldn't resolve generic type
parameters of local classes. Three failure categories: for-each with
`var`, generic field access, and cross-lambda type propagation. I
expected the fix to touch the TypeSolver chain or the Context hierarchy
— the infrastructure that makes local classes visible to the resolver.

None of that was broken.

## What actually failed

Only one of the three categories had a real bug. Generic field access
through local classes already worked. Cross-lambda type propagation
already worked. The for-each with `var` was the only failure — and the
root cause had nothing to do with local classes.

`VarType.inferType()` resolves the element type of `for (var a : l)` by
grabbing the iterable's own type parameters:

```java
iterType.asReferenceType().typeParametersMap().getTypes()
```

For `List<String>`, this returns `[String]` — the first element is the
loop variable's type. For `class L extends ArrayList<A>`, it returns
an empty list. `L` doesn't declare any type parameters. The code falls
through to returning `Object`.

This breaks for *any* non-generic subclass of a generic collection, not
just local classes. `class StringList extends ArrayList<String>` has the
same problem. It's most visible with local classes because that's where
`var` in a for-each is natural — you can't import a type that only
exists inside a method body.

![Before/after comparison of VarType for-each resolution](images/vartype-for-each-before-after.svg)

## The fix

Walk the type hierarchy to find `Iterable<X>` instead of looking at the
iterable's own type parameters. `ResolvedReferenceType.getAllAncestors()`
already does the heavy lifting — it propagates type parameter
substitutions through the entire supertype chain.

For `L extends ArrayList<A>`, the ancestor walk produces:

![Type hierarchy walk from L to Iterable<A>](images/type-hierarchy-walk.svg)

The `A` in `Iterable<A>` comes from the extends clause of `L`. It's
resolved through the context chain — `BlockStmtContext.solveLocalType()`
finds the local class declaration in the enclosing block. That
resolution path was already solid; the issue was that `VarType` never
reached it.

One guard: raw types (`List list` with no type arguments) need to skip
the hierarchy walk. The ancestors of a raw `List` carry unsubstituted
type variables (`Iterable<E>`) — returning `E` as the element type
would be wrong. `isRawType()` catches this and falls back to `Object`,
matching the previous behaviour.

## What I expected vs. what I found

I went in expecting to write a new TypeSolver implementation — something
that would register local class declarations from the parsed AST. The
issue description even proposed this. Instead, the existing
`StatementContext.solveLocalType()` already handled local class lookup
correctly. The supertype hierarchy walking with type parameter
propagation worked. The generic field access path worked.

The actual bug was a shortcut in `VarType` that happened to work for
the common case (`List<String>`, `Set<Integer>`) but broke for any type
that inherits its `Iterable` type parameter rather than declaring it
directly.

A reminder that the investigation matters more than the hypothesis.
