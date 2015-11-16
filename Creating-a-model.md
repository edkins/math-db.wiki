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

## Implementing behaviour you're not supposed to

This is a more subtle class of problem than simply implementing behaviour incorrectly, but it's still important. When we are validating software against the x86 model, we are interested in which features the software is using. If our x86 model were to implement functionality that it hasn't declared, then software will appear to be using fewer features than it really is.

This can make writing tests difficult, because the test needs to be precise about which features it is and isn't testing.

## Model status

The model under test can be in one of these states:

* Fails one of the tests
* Implements behaviour it's not supposed to
* Doesn't implement behaviour that it's supposed to
* Everything's fine

## Feature status

Each feature may be in one of these states:

* Unimplemented
* Partially implemented
* Implemented
* Broken
* Untested

The idea is to get a model into the state where every feature is either unimplemented or implemented. Partially implemented and broken features cause problems.

## Development workflow

Start off with the model `const Nothing` and an empty test suite. All features will then be in the Untested state.

Choose a feature and write some tests for it, moving that feature from the Untested state to the Unimplemented state.

Then implement the feature. As you are implementing it, the feature will enter the Partially Implemented or Broken states. When it hits Broken, just look at which test failed and either fix the code or fix the test.

When the feature reaches the Implemented state, you can either write more tests or if it seems fully tested, move onto the next feature.

## Making sure a feature is actually tested

If you have a small system whose input is a pattern of bits, you can test whether each bit has an effect by constructing a test which depends on that bit, and check that the output is different in each case.

## Testing against a real system

In the case of an x86 CPU, we have a real one available that we can test against. We should obviously take advantage of this.

We want to start with unit testing. In order to compare our units against a real system, we need a way of exposing that functionality through all the different layers. This will vary depending which part of the system we are testing.