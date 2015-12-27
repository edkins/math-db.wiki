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

# Data values

A data value may be:

* An _object_ (a finite map from strings to data values). The order they're written in the original JSON is entirely insignificant. I haven't decided whether mapping to _null_ is equivalent to being absent from the map.
* An array (a finite list of data values)
* An integer (can be arbitrarily large, and can be negative)
* A string (string manipulation functions don't exist. A string is essentially an opaque identifier or token).
* true or false
* null

This definition is inductive. In particular this means that data values are _finite_. You can't have a list that contains itself, for example.

There is no upper limit on the size of a data value, however. In particular this means that functions can operate on data values that are too big to store explicitly in a computer's memory.

# Expressions

An expression is encoded as a nonempty list. The first element of the list is a string which identifies what kind of expression node we're dealing with. It also determines what the length of the list must be.

The remainder of the list usually consists of subexpressions, but not always. Counterexamples are "lit" and "var".

Expressions are interpreted in the context of some _environment_. The environment determines the value of "var"s. The environment is an object (i.e. a finite map from strings to values).

Possible expressions are:

* `["lit", json]` -- represents a data value given by `json`. `json` is not subject to any further evaluation - it is treated as a literal. It may be any kind of valid value (object, array, integer etc.)
* `["var", x]` -- represents whatever value is stored in the environment at `x`. `x` must be a string.
* `["+", m, n]` -- represents `m + n`, where m and n are expressions. If either m or n does not evaluate to an integer then `m + n` evaluates to null.
* `["-", m, n]`
* `["*", m, n]`
* `["=", x, y]` -- tests x and y for equality, where x and y are expressions. This always returns true or false, never null. Objects of different types are never equal.
* `["<", m, n]` -- tests m and n for less-than. Returns null if one or other isn't an integer.
* `["<=", m, n]`, `[">", m, n]`, `[">=", m, n]` -- similarly
* `["&", p, q]` -- returns `true` if expressions p and q both evaluate to true. Returns `null` if one or other evaluates to a non-boolean. Returns `false` otherwise. I haven't completely decided whether `["&", false, 42]` should be `false` or `null`.
* `["|", p, q]`, `["->", p, q]` -- similarly for logical or and implication.
* `["all", x, e]` -- x is a string, e is an expression. Evaluates e with _every possible value of x_. Returns true if they're all true, false if one of them is false, and null if one of them is non-boolean. If x is already in the environment then it gets hidden by the local x. Note that this operation is always well-defined but not necessarily computable. It therefore can't be used in the computable subset of the language.
* `["exist", x, e]`
* `["the", x, e]` -- returns the unique value of x which causes e to be true. Returns null if it's not unique, or if e is always false.
