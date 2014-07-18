## Initial setup

Create a fork of the Stockfish repository: https://github.com/official-stockfish/Stockfish/fork and create a git clone of your forked version.

Github has good help on this process: https://help.github.com/articles/fork-a-repo

## Contributor Guidelines

1. Keep your final change as small and neat as possible: http://tirania.org/blog/archive/2010/Dec-31.html
1. Even if a change passes the fishtest tests, it is not a guarantee that it will be merged.  Patches that add significant complexity will need to show a big benefit to be considered.
1. Never submit a test that is a bundle of multiple ideas. Submit each idea individually as its own test.
1. Participate in the [fishcooking forum](https://groups.google.com/forum/#!forum/fishcooking). This is the place to communicate with moderators and other developers. If your patch is complex, prior to making a pull request, please create a new thread on fishcooking and explain to others how your patch works. You will likely get valuable feedback.

## Create your test

Note: the branch name/signature are just examples. We assume the test branch is called `passed_pawns` and the bench signature is `4190940`

1. Create a branch for your work `git checkout -b passed_pawns`
1. Edit the Stockfish source to make your changes
1. Compile `make build ARCH=x86-64`
1. Get signature from `./stockfish bench`, which will look like `Nodes searched  : 4190940`
1. Commit your changes locally with `git commit -am "My commit message"`
1. Push your branch to Github: `git push origin passed_pawns`

## Run your test

1. Go to http://tests.stockfishchess.org/tests/run
1. Fill in test branch `passed_pawns` and test signature `4190940`
1. Fill in base branch (usually master) and base signature (bench output for master branch)
1. Make sure your test repo is correct (eg. https://github.com/yourname/Stockfish)
1. Fill in the notes describing your change
1. Please follow the testing methodology below, unless you have a good reason to do differently.
1. Click run test
1. If your test passes, first, congratulations!  Second, please create a pull request against the official-stockfish repository, so your changes can be code reviewed.  Please remember, even if a patch passes, it is not guaranteed to be committed.

## Testing methodology

* STC = Short time control (15+0.05)
* LTC = Long time control (60+0.05)
* SPRT(x,y) = SPRT test with elo0 = x and elo1 = y

### Standard

Used for almost all the tests. It is our workhorse, designed to commit only patches that (almost) surely work. Its goal is to reduce at minimum possibility of regression and to avoid adding unnecessary complexity.

1. STC: SPRT(-1.5, 4.5)
1. LTC: SPRT(0, 6)

Pass-rate for  0 ELO patches:    1%  
Pass-rate for -1 ELO patches:    0.05%  
Pass-rate for +1 ELO patches:    10%  
Average run for zero ELO patch:  24.5K + 17.5K  

### Parameter tweaks

For parameters tweak only, i.e. patches where the only change is in the value of one or more parameters. The rationale is that a parameter tweak does not introduces new code and is also more sensible to this kind of tests because usually even a successful parameter tweak falls in the +1-3 ELO ball park.

1. STC: SPRT(0, 4)
1. LTC: SPRT(0, 4)
  
Pass-rate for  0 ELO patches:    5%  
Pass-rate for -1 ELO patches:    0.34%  
Pass-rate for +1 ELO patches:    41%  
Average run for zero ELO patch:  34K  

### No-regression

This is used for small simplifications, even one-liners, when removed code is suspected to be detrimental to SF strength. We try to reject an ELO loss and even a neutral patch can fail, nevertheless because the code under test is simpler/smaller than original, we don't require the stricter standard mode. This test is used also for bug fixes and other special cases, but only after being discussed and approved in advance to avoid people testing with no-regression mode their preferred toy, instead of using standard mode.

1. STC: SPRT(-3, 1)
1. LTC: SPRT(-3, 1)
  
Pass-rate for  0 ELO patches:    67%  
Pass-rate for -1 ELO patches:    12%  
Pass-rate for +1 ELO patches:    96%  
Average run for zero ELO patch:  54.5K + 54.5K

### Non-functional changes

If your patch is a non functional change, you do not need to run it through fishtest.

#### Code refactoring

Send a pull request directly, explaining the rationale of your changes.

#### Speed optimization

Test it on your machine, by running `stockfish bench`. It is recommended to run it several times, and compute a mean and stdev to see if the improvement is statistically significant, for windows you can use [FishBench](https://github.com/zardav/FishBench/releases/latest).

Then send us a pull request. We will verify the speed up, for 3 reasons:

1. The speedup needs to be statistically significant and not just random noise.
1. The speedup needs to be confirmed on different machines. Sometimes a speedup on one machine is a slowdown on another.
1. The speedup needs to be put in perspective with the code changes. If the code changes are invasive and/or ugly, only to achieve a small speedup, we will probably not accept the patch. This is subject to our appreciation.