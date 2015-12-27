# JSON subset

Programs and data values are encoded using a subset of JSON. The only part of JSON that's missing is noninteger numbers. That is, -513581899198538998, 0 and 42 are all considered valid numbers but 1.7 and 1e+10 are not.

The following features of JSON *are* included. That means that they may be included in a valid data value.

* objects (but mapping to null is equivalent to being absent from the map)
* arrays
* numbers (positive and negative integers only, no decimal point or scientific notation)
* strings (including escape characters)
* true, false, null

Some data values also correspond to valid programs but others do not. That's what the rest of this document will be talking about.

The JSON specification is here: http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf

# Data values

A data value may be:

* An _object_ (a finite map from strings to data values). The order they're written in the original JSON is entirely insignificant. Mapping to `null` is equivalent to being absent from the map.
* An _array_ (a finite list of data values)
* An _integer_ (can be arbitrarily large, and can be negative)
* A _string_ (string manipulation functions don't exist. A string is essentially an opaque identifier or token).
* A _boolean_ (`true` or `false`)
* `null`

This definition is inductive. In particular this means that data values are _finite_. You can't have a list that contains itself, for example.

There is no upper limit on the size of a data value, however. In particular this means that functions can operate on data values that are too big to store explicitly in a computer's memory.

# Code as values

There is no additional datatype for functions or code. If we want to pass around functions, we do so by passing around their source code.

Code may be a lambda expression such as `["lambda","x",["+",["var","x"],["val",2]]]`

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
* `["=", x, y]` -- tests x and y for equality. Always returns true or false.
* `["not", p]` -- returns false if p is true, otherwise return true.
* `["&", p, q]` -- returns true if both p and q are true, false otherwise.
* `["|", p, q]` -- returns true if either p and q are true, false otherwise.
* `["->", p, q]` -- returns true if p is not true or q is true, false otherwise.
* `["if", p, x, y]` -- returns x if p is true, y otherwise.
* `["let", x, v, e]` -- x is a string, v and e are expressions. First evaluates v. Then sets x to v in the environment (hiding it if it's already there), and evaluates e.
* `["repeat", x, v, n, e]` -- x is a string, x0 is an expression, n is an expression that evaluates to an integer. Repeatedly evaluate e, n times, with x mapped to the result of the last evaluation (or v initially).
* `["all", x, e]` -- x is a string, e is an expression. Evaluates e with _every possible value of x_. Returns true if they're all true, false otherwise. If x is already in the environment then it gets hidden by the local x. Note that this operation is always well-defined but not necessarily computable.
* `["exist", x, e]` -- evaluates e with every possible value of x, and returns true if any of them return true.
* `["the", x, e]` -- returns the unique value of x which causes e to be true. Returns null if it's not unique, or if e is always nontrue.
* `["bigness", x]` -- returns the structural size of x. This is: 0 for null, true, false, strings, [], {}. abs(x) for integer x. max(bigness(head x), bigness(tail x))+1 for nonempty array x. And max(bigness(x.m) | m in x)+1 for nonempty object x.

## Type-checking expressions

These return true or false depending whether the expression has the desired type.

* `["object", o]`
* `["array", a]`
* `["integer", n]`
* `["natural", n]` -- an integer that is nonnegative
* `["string", s]`
* `["boolean", p]`

## Expressions dealing with arrays

These return `null` if xs isn't an array.

* `["cons", x, xs]`
* `["empty", xs]`
* `["head", xs]` -- returns null if xs is empty
* `["tail", xs]` -- returns null if xs is empty

## Expressions dealing with objects

Note this set of operations is somewhat restricted.

* `["get", obj, member]` -- member is a string. Returns `null` if `member` isn't actually a member.
* `["set", obj, member, value]`

## Expressions dealing with functions

* `["compute", code, vs]` -- `code` is an expression which evaluates to `["lambda",xs,e]`. The value of `e` is then computed against an environment `{x0:v0, x1:v1, ...}`. Returns `null` if e is a malformed expression or attempts to perform anything uncomputable (such as `"all"`). Also returns `null` if e attempts to make further calls to `compute` (as this could result in a nonterminating computation).

## Standard library functions

These are defined as computations, rather than being built-in.

* `["compute", "+", [m, n]]`
* `["compute", "-", [m, n]]`
* `["compute", "*", [m, n]]`
* `["compute", "<", [m, n]]`
* `["compute", "<=", [m, n]]`,
* `["compute", ">", [m, n]]`,
* `["compute", ">=", [m, n]]`
* `["compute", "@", [xs, i]]` -- returns bottom if i is negative or beyond the end of xs.
* `["compute", "box", [x]]` -- returns a singleton list containing x
* `["compute", "++", [xs, ys]]`
* `["compute", "length", [xs]]`
* `["compute", "take", [n, xs]]` -- returns bottom if n is too large or negative
* `["compute", "drop", [n, xs]]` -- returns bottom if n is too large or negative

# Axioms

These determine the behaviour of the above expressions, and also serve as the building blocks of proofs.

* `["->", ["natural", n], ["integer", n]]`
* `["->", ["natural", n], ["natural", ["inc", n]]]`
* `["->", ["integer", n], ["integer", ["inc", n]]]`
* `["->", ["integer", n], ["integer", ["dec", n]]]`
* `["->", ["integer", n], ["=", ["inc", ["dec", n]], n]]
* `["->", ["integer", n], ["=", ["dec", ["inc", n]], n]]

The axiom of induction is somewhat complex, and looks a bit like this:

    ["->",
      ["&",
        subst e N ["val",0],
        ["all", N,
          ["->",
            ["natural", ["var",N]],
            ["->", e, subst e N ["inc",N]]
          ]]],
      ["all", N,
        ["->",
          ["natural", ["var", N]],
          e
        ]]]

# Proofs

Proofs are not expressions, though they may contain expressions.