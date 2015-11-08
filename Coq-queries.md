This page lists useful query commands in Coq.

## Check _term_

Returns something of the form

`term : type`

...except that the term is not necessarily exactly as you originally wrote it. For example, `S (S O)` gets turned into `2`. They should equal each other though.

## Compute _term_

Returns something of the form

`= expression : type`

This can be used to look up the definitions of things; definitions get expanded.
