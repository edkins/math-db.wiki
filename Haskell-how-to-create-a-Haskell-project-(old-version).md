From the instructions here:

https://wiki.haskell.org/How_to_write_a_Haskell_program
https://wiki.haskell.org/Structure_of_a_Haskell_project
https://gist.github.com/mbbx6spp/1343429
http://book.realworldhaskell.org/read/testing-and-quality-assurance.html
http://coldwa.st/e/blog/2013-08-20-Cabal-sandbox.html
https://wiki.haskell.org/Introduction_to_QuickCheck2
http://www.cse.chalmers.se/~rjmh/QuickCheck/manual.html

    mkdir x86-model
    cd x86-model
    mkdir src
    mkdir testsuite
    mkdir doc
    cabal init

`cabal init` will ask you some questions. The only difficult ones are:

* Which license to use? I'm using BSD3 for now.
* Project homepage URL? I'm just pointing it to where the github page will be, in this case https://github.com/edkins/x86-model/
* Project category? If it doesn't fit into any of the 17 listed, pick one from here. https://hackage.haskell.org/packages/

Now commit it to git.

    git init
    git add *
    git commit

Note that git won't add the empty directories. Don't worry about that just yet.

We're using test-driven development here, so the next thing we want to do is think of a test.

    mkdir -p testsuite/tests/Model/X86
    vim testsuite/tests/Model/X86/TestCPU.hs

The contents of the file can look something like this:

    module Model.X86.TestCPU where

    import Test.Framework
    import Test.QuickCheck
    import Model.X86.CPU

    instance Arbitrary X86Machine where
      arbitrary = do
        mem <- arbitrary
        rip <- choose (0, fromIntegral $ length mem - 1)
        return X86Machine {mem = mem, rip = rip}

    opcode_nop = 0x90

    prop_nop_rip :: X86Machine -> Property
    prop_nop_rip machine =
      get_mem machine (rip machine) 1 == Just opcode_nop  ==>  rip (step machine) == rip machine + 1

We also need to create a "main" test module which will pull in the tests from each submodule and run them through test-framework. Edit `testsuite/tests/Main.hs`:

    module Main where

    import Test.Framework
    import Test.Framework.Providers.QuickCheck2 (testProperty)
    import Model.X86.TestCPU

    main = defaultMain tests

    tests = [
      testGroup "CPU" [
        testProperty "prop_nop_rip" prop_nop_rip
        ]
      ]

The test now needs to be integrated with Cabal. Add the following to your .cabal file:

    test-suite x86-model-testsuite
      type:              exitcode-stdio-1.0
      main-is:           Main.hs
      build-depends:     base, QuickCheck, test-framework, test-framework-quickcheck2
      default-language:  Haskell2010
      hs-source-dirs:    src, testsuite/tests

We will create a cabal sandbox and install the dependencies:

    cabal sandbox init
    cabal install --enable-tests --only-dependencies

Then run the following commands to run the tests:

    cabal configure --enable-tests
    cabal build

Obviously the tests aren't going to pass - or even compile - as we haven't written any code yet.

Edit `src/Model/X86/CPU.hs`:

    module Model.X86.CPU where

    import Data.Word

    data X86Machine = X86Machine { mem :: [Word8], rip :: Word64 } deriving (Eq, Show)

    get_mem machine addr len = Nothing

    step machine = machine

Now run the following commands to build and test:

    cabal build
    cabal test

We get the following output:

    Running 1 test suites...
    Test suite x86-model-testsuite: RUNNING...
    CPU:
      prop_nop_rip: [Failed]
    Arguments exhausted after 0 tests
    
             Properties  Total      
     Passed  0           0          
     Failed  1           1          
     Total   1           1          
    Test suite x86-model-testsuite: FAIL

Now, we want our test to fail at this point, but this isn't the right kind of failure. The "Arguments exhausted" bit means that it never satisfied the precondition of our test. This isn't surprising: the precondition says that the RIP (the instruction pointer) happens to lie within the valid memory region, which is probably going to be a very short list. With 2^64 options to choose from, this just isn't going to happen. (And to make it worse, we're insisting that it find byte 0x90 when it looks there).