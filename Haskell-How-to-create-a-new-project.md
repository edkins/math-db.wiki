From the instructions here:

https://wiki.haskell.org/How_to_write_a_Haskell_program
https://wiki.haskell.org/Structure_of_a_Haskell_project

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

    git init
    git add *
    git commit

Note that git won't add the empty directories. Don't worry about that just yet.

We're using test-driven development here, so the next thing we want to do is think of a test.