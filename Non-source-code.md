Sometimes the source code can be difficult to understand. It's often valuable to make the source as generic and polymorphic as possible, which might mean it introduces abstractions and syntax that the novice is unfamiliar with.

One possible solution to this is to introduce non-source code. This is code that's intended to be read by human beings, but which is generated from the original source code by some kind of compiling or preprocessing step.

An example might be:

    (+) : nat -> nat -> nat
    0 + n = n
    S m + n = S (m + n)

This would be non-source code. The source version of `(+)` would probably be defined over all types in the class `Ring`, which means you need to both understand the concept of a ring and the concept of a class. In the non-source code, you only need to understand the concepts which are directly relevant.

Making this work will be non-trivial but I think worth it.

One thing that might go wrong is people trying to change the non-source code when they discover a bug or want to make it work more efficiently or whatever.