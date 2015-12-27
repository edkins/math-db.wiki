The idea is to create an environment for executing binary code. In that sense it's similar to an operating system. But it will also allow the code to be queried and reports made on how it behaves. This will use formal proofs, so the reports are guaranteed to be correct.

Let's take a simple example: the program `tac`. This takes its input and reverses the order of the lines.

Before we can talk about the behaviour of tac or think about running it, we need to think about its **interface description**. In this case it has a standard input and a standard output and that's it.

But there are still different ways we could describe this interface. We could give it a functional flavour: tac is just a function which takes a string and returns a string. Or we could give it a more procedural flavour: tac is a procedure which runs and has access to an input stream and an output stream. This decision is kind of arbitrary, but it will affect both what the implementation looks like, and how we call it.

This introduces the next concept: an **interface cluster**. This is a connected directed graph where each vertex is an interface description and each edge is an implementation of one interface description in terms of another. Every vertex must be reachable from every other. Any time there's a cycle, it must be provably equivalent to the identity implementation. An interface cluster is therefore just a way of saying that two interface descriptions are basically the same.

The next choice is the **implementation language**. I'm expecting the default choice here to be a JSON-encoded language with its own formal specification.

An interesting question is how much expressive power we should give this language. It might be wise to make it impossible to define nonterminating functions, but that would necessarily stop the language from being Turing complete. On the other hand, for some purposes we might want to define uncomputable functions (e.g. when describing the theory of real numbers). So I imagine this bytecode would have various extensions that each extend its expressive power in a different direction.

Once we have an interface and an implementation language, we can go about providing an **implementation**. This is a program written in the implementation language which must provably conform to any restrictions imposed by the interface. An implementation can be seen as a narrowing of an interface - everything permitted by the implementation must be permitted by the interface, but not vice-versa. An implementation may not be fully deterministic, meaning that it can be narrowed still further - you can have a stack of implementations, each providing further narrowing.

