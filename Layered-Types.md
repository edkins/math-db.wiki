This is just something I was thinking about when doing some Haskell programming for math-db. It came up because there's a lot of text manipulation going on, and converting between different representations of text can be arduous.

Imagine we've got some HTML text. We can think of this in terms of:

* How the text is actually presented to the user, or
* HTML tags, or
* A sequence of characters, or
* A sequence of bytes

There may be other details, such as whether the sequences are stored as "strict" or "lazy" format in memory.

When we write literal strings, we usually (but not always) care about the top layer - how the string will be presented to the user. If we write `"a<b"` we usually don't intend for that to be interpreted as half of an HTML tag.

This introduces the concept of polymorphism. The string `"a<b"` is a fixed concept in presentation-space, but may be implemented as different byte strings depending on whether it ends up as part of an HTML document, some other encoding or plain text. When we write `"a<b"` we want to leave that part unspecified so that we can use the same string in different contexts.

On the other hand, if someone treats `"a<b"` as HTML then we need to do the work of actually turning it into valid HTML, and we might want to leave the result of that cached in case it's needed again.

So what would this look like in terms of code?

`> type Text extends Char, Concat`

Any character is a piece of text. Furthermore, zero or more pieces of text can be concatenated to produce a new piece of text.

`> type HTML represents Text where`  
`>   b : HTML -> HTML`  
`>   i : HTML -> HTML`  
`>   p : HTML -> HTML`  
`>   h1 : HTML -> HTML`

Given a piece of Text, we can ask for its HTML implementation. Also b, i, p and h1 are constructors of HTML (i.e. mutually disjoint injective functions).

`> type Text represents HTML`

Given a piece of HTML, we can ask for the underlying Text representation. This creates a loop, so there somehow has to be a way of specifying which implementation we actually want.

`> type ByteString represents Text as UTF8`

Given a piece of Text, we can ask for the underlying ByteString using the UTF8 encoding.