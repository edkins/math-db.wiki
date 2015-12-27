# JSON subset

Programs and data values are encoded using a subset of JSON. The only part of JSON that's missing is noninteger numbers. That is, -513581899198538998, 0 and 42 are all considered valid numbers but 1.7 and 1e+10 are not.

The following features of JSON *are* included. That means that they may be included in a valid data value.

* objects
* arrays
* numbers (positive and negative integers only, no decimal point or scientific notation)
* strings (including escape characters)
* true, false, null

Some data values also correspond to valid programs but others do not. That's what the rest of this document will be talking about.

The JSON specification is here: http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf

# Bottom value

In addition to data values, an expression may sometimes evaluate to _bottom_. This represents the result of a non-terminating computation or various other kinds of error.

In _terminating_ variants of the language, bottom simply does not exist as a value.

Variants of the language which do include bottom are _eager_, meaning that bottom cannot be included as a member of an object or array. Any attempt to do so will cause the whole thing to equal bottom.

Note that bottom must not be confused with null, although many operations which can return bottom on error have a variant which returns null on error.

Most operations are _strict_, meaning that if any of their subexpressions evaluate to bottom, the result is bottom. A notable exception is `if`, which allows control flow to be defined. Also `given`.

# Data values

A data value may be:

* An _object_ (a finite map from strings to data values). The order they're written in the original JSON is entirely insignificant. I haven't decided whether mapping to _null_ is equivalent to being absent from the map.
* An _array_ (a finite list of data values)
* An _integer_ (can be arbitrarily large, and can be negative)
* A _string_ (string manipulation functions don't exist. A string is essentially an opaque identifier or token).
* A _boolean_ (`true` or `false`)
* `null`

This definition is inductive. In particular this means that data values are _finite_. You can't have a list that contains itself, for example.

A data value may not be bottom. Expressions, on the other hand, may evaluate to bottom. This is the only non-data-value that can arise as the result of evaluating an expression.

There is no upper limit on the size of a data value, however. In particular this means that functions can operate on data values that are too big to store explicitly in a computer's memory.

# Code as values

There is no additional datatype for functions or code. If we want to pass around functions, we do so by passing around their source code.

Code may be something evaluable, such as `["+",["val",2],["val",2]]`.

It may instead by a lambda expression such as `["lambda","x",["+",["var","x"],["val",2]]]`

# Facts

A fact is an expression together with a valid proof of that expression's truth. Any builtin operation which operates on facts will return bottom if it's passed in an invalid fact (even if it's mostly correctly formed but has an invalid proof). And builtin operations which claim to return facts will always return valid facts (or bottom or possibly null). This means when you're passing facts around you can be confident they are actually true facts.

# Environment

In an evaluation context, the environment maps variables to values. In that sense it's just a json object.

In a proof context, the environment consists of a bunch of expressions which have been assumed true, together with a bunch of symbols which have been fixed.

# Expressions

An expression is encoded as a nonempty list. The first element of the list is a string which identifies what kind of expression node we're dealing with. It also determines what the length of the list must be.

The remainder of the list usually consists of subexpressions, but not always. Counterexamples are "lit" and "var".

Expressions are interpreted in the context of some _environment_. The environment determines the value of "var"s. The environment is an object (i.e. a finite map from strings to values).

Possible expressions are:

* `["val", json]` -- represents a data value given by `json`. `json` is not subject to any further evaluation - it is treated as a literal. It may be any kind of valid value (object, array, integer etc.)
* `["var", x]` -- represents whatever value is stored in the environment at `x`. `x` must be a string.
* `["inc", x]`
* `["dec", x]`
* `["=", x, y]` -- tests x and y for equality. Always returns true or false, even if one side is bottom. This makes in uncomputable. For a computable version, consider `["compute","==",[x,y]]`
* `["given", p, q]` -- logical implication but returns true if p is false and q is bottom. Equivalent to `["if", p, q, true]` except that if p is true, q must be a boolean.
* `["if", p, x, y]` -- returns x if p is true, y if p is false, bottom otherwise. Note that the branch which isn't taken is allowed to be bottom.
* `["let", x, v, e]` -- x is a string, v and e are expressions. First evaluates v. Then sets x to v in the environment (hiding it if it's already there), and evaluates e.
* `["repeat", x, v, n, e]` -- x is a string, x0 is an expression, n is an expression that evaluates to an integer. Repeatedly evaluate e, n times, with x mapped to the result of the last evaluation (or v initially).
* `["all", x, e]` -- x is a string, e is an expression. Evaluates e with _every possible value of x_. Returns true if they're all true, false if one of them is false, and bottom if one of them is non-boolean. If x is already in the environment then it gets hidden by the local x. Note that this operation is always well-defined but not necessarily computable. It therefore can't be used in the computable subset of the language.
* `["exist", x, e]`
* `["the", x, e]` -- returns the unique value of x which causes e to be true. Returns bottom if it's not unique, or if e is always false.

## Type-checking expressions

These return true or false depending whether the expression has the desired type.

* `["object", o]`
* `["array", a]`
* `["integer", n]`
* `["natural", n]` an integer that is nonnegative
* `["string", s]`
* `["boolean", p]`

## Expressions dealing with arrays

Generally things return bottom if something isn't of the expected type.

* `["cons", x, xs]`
* `["empty", xs]`
* `["head", xs]`
* `["tail", xs]`

## Expressions dealing with objects

* `["key", obj]` -- returns an arbitrary key from obj. The rule for which one gets returned is unspecified, but it's probably going to be the first alphabetically.
* `["has", obj, member]` -- returns a boolean
* `["get", obj, member]` -- member is a string. Returns bottom if `member` isn't actually a member.
* `["set", obj, member, value]`
* `["delete", obj, member]` -- does nothing if `member` isn't a member?

## Expressions dealing with functions

* `["compute", code, vs]` -- `code` is an expression which evaluates to `["lambda",xs,e]`. The value of `e` is then computed against an environment `{x0:v0, x1:v1, ...}`. Returns bottom if e is a malformed expression, represents a nonterminating computation or attempts to perform anything uncomputable (such as `"all"`).

## Standard library functions

These are defined as computations, rather than being built-in.

* `["compute", "==", [x, y]]` -- returns true if x and y are the same, false if they're different (or different types), and bottom if either is bottom.
* `["compute", "+", [m, n]]`
* `["compute", "-", [m, n]]`
* `["compute", "*", [m, n]]`
* `["compute", "<", [m, n]]`
* `["compute", "<=", [m, n]]`,
* `["compute", ">", [m, n]]`,
* `["compute", ">=", [m, n]]`
* `["compute", "not", [p]]`
* `["compute", "&", [p, q]]` -- returns `true` if expressions p and q both evaluate to true. Returns `bottom` if one or other evaluates to a non-boolean. Returns `false` otherwise.
* `["compute", "|", [p, q]]` -- similarly for logical or
* `["compute", "->", [p, q]]` -- logical implication. Note that if p is false and q is bottom (or not a boolean) then the result is bottom, so this behaves a bit differently from `if`.
* `["compute", "@", [xs, i]]` -- returns bottom if i is negative or beyond the end of xs.
* `["compute", "box", [x]]` -- returns a singleton list containing x
* `["compute", "++", [xs, ys]]`
* `["compute", "length", [xs]]`
* `["compute", "take", [n, xs]]` -- returns bottom if n is too large or negative
* `["compute", "drop", [n, xs]]` -- returns bottom if n is too large or negative

# Axioms

These determine the behaviour of the above expressions, and also serve as the building blocks of proofs.

* `["given", ["natural", n], ["integer", n]]`
* `["given", ["natural", n], ["natural", ["inc", n]]]`
* `["given", ["integer", n], ["integer", ["inc", n]]]`
* `["given", ["integer", n], ["integer", ["dec", n]]]`
* `["given", ["integer", n], ["=", ["inc", ["dec", n]], n]]
* `["given", ["integer", n], ["=", ["dec", ["inc", n]], n]]

The axiom of induction is somewhat complex, and looks a bit like this:

    ["given",
      ["&",
        subst e N ["val",0],
        ["all", N,
          ["given", ["natural", n]["given", e, subst e N ["inc",N]]]], ["all", N, ["given",e]]`


# Proofs

Proofs are not expressions, though they may contain expressions.