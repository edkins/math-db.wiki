Creating a model is different from creating regular code. Given a set of inputs, regular code will either do the right thing or the wrong thing. But a model has another option: it may say "I don't know". This ability to underspecify a model is very useful, as it means for example we don't need to describe the _entire_ x86 instruction set to be able to prove that certain classes of x86 program behave a certain way.

So what does this mean for developing a model?

# Deterministic models

I will assume that the model is deterministic. This means it has the following form:

    step :: State -> Maybe State

If the model doesn't know what to do then it returns `Nothing`, otherwise it returns a single successor state.

## Tests

A test returns one of three results: *pass*, *fail* or *unimplemented*. (There's actually a fourth, *discarded*, for when the test setup doesn't meet the test's preconditions).

If the model returns `Nothing` then the test must return unimplemented. Otherwise the test returns pass or fail depending on whether the test code observed the model behaving correctly.

## Features

A test is associated with a set of features. The model also has a set of features which it is supposed to implement. If a test returns unimplemented, and the model claimed to support all the features that the test claims that it's testing, then that counts as a failure.

## Negative tests

Sometimes a test needs to be written for a case where no correct behaviour is known. (For example, where the spec explicitly says the behaviour is undefined).

In these cases the model is expected to return `Nothing`. The test's list of features will include something that the model is not expected to support, and the test's postcondition will be false (i.e. if the model returns anything besides `Nothing`, the test fails).

## Model status

The model under test can be in one of these states:

* Known to be bad (at least according to one of the tests)
* Implements behaviour it's not supposed to
* Doesn't implement behaviour that it's supposed to
