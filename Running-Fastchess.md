Fishtest uses [fastchess](https://github.com/Disservin/fastchess), a command-line interface for managing chess games.

### Supported Platforms
| Operating System | CPU |
| --- | --- |
| Linux | x86_64, x86_32 |
| Linux | aarch64, armv7 |
| macOS | x86_64, arm64 |
| Windows: WSL | x86_64 |
| Windows: MSYS2, Cygwin | x86_64, x86_32 |
| Windows | x86_64, x86_32 |

To run `fastchess` in a way equivalent to fishtest use (linux example below):

```
./fastchess -recover -repeat -games 2 -rounds 10 -ratinginterval 1 -scoreinterval 1 -autosaveinterval 0 -report penta=true\
            -pgnout results.pgn -site https://tests.stockfishchess.org/tests/view/678435a84fe0ba5930ec15c6\
            -event Batch 153: master vs master -srand 5895699939700649196 -resign movecount=3 score=600\
            -draw movenumber=34 movecount=8 score=20 -variant standard -concurrency 3\
            -openings file=UHO_Lichess_4852_v1.epd format=epd order=random plies=16 start=15619\
            -engine name=New tc=1.0+0.01 cmd=./stockfish_new dir=. option.Hash=16\
             option.EvalFile=nn-1c0000000000.nnue option.EvalFileSmall=nn-37f18f62d772.nnue\
            -engine name=Base tc=1.0+0.01 cmd=./stockfish_base dir=. option.Hash=16 option.EvalFile=nn-1c0000000000.nnue\
             option.EvalFileSmall=nn-37f18f62d772.nnue\
            -each proto=uci option.Threads=1 -pgnout result.pgn
```

The book `UHO_4060_v3.epd` can be downloaded from the [books repo](https://github.com/official-stockfish/books).
The `EvalFile` is specific to the binary, can be downloaded from [the network server](https://tests.stockfishchess.org/nns), and must be specified with the full path. Look at `./fastchess --help` for more options.

In certain WSL2 workers, fastchess will encounter a lot of time losses, this is most likely due to a bugged patch for WSL2 that caused it be non-responsive in some systems, details of the issue can be found [here](https://github.com/carlfriedrich/wsl-kernel-build/issues/1). The temporary fix for this is by downgrading the WSL2 kernel to an older stable version. The process for doing this is simple: Open `%USERPROFILE%/.wslconfig` or `C:\Users\UserName/.wslconfig` and add `[wsl2]
kernel=C:\\Path\\To\\Kernel\\bzImage-5.4.0-microsoft-standard-WSL2`. The kernel build can be downloaded [here](https://github.com/carlfriedrich/wsl-kernel-build/releases/tag/v5.4).