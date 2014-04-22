### Initial setup

Create a fork of the Stockfish repository: https://github.com/mcostalba/Stockfish/fork and create a git clone of your forked version.

Github has good help on this process: https://help.github.com/articles/fork-a-repo

### Create your test

Note: the branch name/signature are just examples. We assume the test branch is called `passed_pawns` and the bench signature is `4190940`

1. Create a branch for your work `git checkout -b passed_pawns`
1. Edit the Stockfish source to make your changes
1. Compile `make build ARCH=x86-64`
1. Get signature from `./stockfish bench`, which will look like `Nodes searched  : 4190940`
1. Commit your changes locally with `git commit -am "My commit message"`
1. Push your branch to Github: `git push origin passed_pawns`

### Run your test

1. Go to http://tests.stockfishchess.org/tests/run
1. Fill in test branch `passed_pawns` and test signature `4190940`
1. Fill in base branch (usually master) and base signature (bench output for master branch)
1. Make sure your test repo is correct (eg. https://github.com/yourname/Stockfish)
1. Fill in the notes describing your change
1. Don't change the defaults, unless you have good reason!
1. Click run test