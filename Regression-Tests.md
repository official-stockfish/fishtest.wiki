All the graphs below are generated from the results of tests performed on the [Fishtest](https://tests.stockfishchess.org/tests) framework. All single thread tests are performed over 60.000 games at a time control of 60 seconds + 0.6 seconds. All eight thread tests are performed over 40.000 games at a time control of 30 seconds + 0.3 seconds. Results have a confidence interval of +- 1 elo.

**Note:** Beginning 21/11/19, all single thread tests were updated to be performed over 60.000 games.

***

### SF14+ Development Progress Rate

<img alt="SF14+ Development Progress Rate" src="https://imgur.com/EfhIYYH.png" width="100%"><br/>

| Date | Version | 1 Thread | 8 Threads |
|------|---------|----------|-----------|
| 26/07/21 | [SF14](https://github.com/official-stockfish/Stockfish/commit/773dff020968f7a6f590cfd53e8fd89f12e15e36) vs [Update default net to nn-26abeed38351.nnue](https://github.com/official-stockfish/Stockfish/commit/237ed1ef8fddea77779e7fdcde8e4195d92f123b) | [+2.74](https://tests.stockfishchess.org/tests/view/60fe4fa2d8a6b65b2f3a7a59) |
| 15/08/21 | [SF14](https://github.com/official-stockfish/Stockfish/commit/773dff020968f7a6f590cfd53e8fd89f12e15e36) vs [New NNUE architecture and net](https://github.com/official-stockfish/Stockfish/commit/d61d38586ee35fd4d93445eb547e4af27cc86e6b) | [+9.31](https://tests.stockfishchess.org/tests/view/6118e9ae4977aa1525c9c746) | [+6.08](https://tests.stockfishchess.org/tests/view/6118e9f04977aa1525c9c748) |
| 31/08/21 | [SF14](https://github.com/official-stockfish/Stockfish/commit/773dff020968f7a6f590cfd53e8fd89f12e15e36) vs [Update default net to nn-735bba95dec0.nnue](https://github.com/official-stockfish/Stockfish/commit/2807dcfab671bfc7a1bea79f5639dbbd505703ad) | [+15.04](https://tests.stockfishchess.org/tests/view/612e0b9fbb4956d8b78eb635) |
| 15/09/21 | [SF14](https://github.com/official-stockfish/Stockfish/commit/773dff020968f7a6f590cfd53e8fd89f12e15e36) vs [Update default net to nn-13406b1dcbe0.nnue](https://github.com/official-stockfish/Stockfish/commit/723f48dec0eb05204b51cace54b033a5a85a66b9) | [+16.64](https://tests.stockfishchess.org/tests/view/6142172c7315e7c73204a614) | [+12.39](https://tests.stockfishchess.org/tests/view/614217467315e7c73204a616) |

***

### Development Progress Rate Compared

<img alt="Development Progress Rate Compared" src="https://imgur.com/ZAJurbU.png" width="100%">

***

### Average 30 Day Progress Rate Compared

<img alt="Average 30 Day Progress Rate Compared" src="https://imgur.com/NrgXHJb.png" width="100%">

***

### Total Development Progress Rate

<img alt="Total Development Progress Rate" src="https://imgur.com/49JrGqH.png" width="100%">

***

### Draw Rate vs Elo Delta Compared (1 thread)

<img alt="Draw Rate vs Elo Delta Compared (1 thread)" src="https://imgur.com/5dpmcS8.png" width="100%">

***

### Draw Rate vs Elo Delta Compared (8 threads)

<img alt="Draw Rate vs Elo Delta Compared (8 threads)" src="https://imgur.com/IwdW212.png" width="100%">

***

### Fishtest Links

Some key progression tests:

| Date | Version | 1 Thread | 8 Threads |
|------|---------|----------|-----------|
| 30/04/13 | [SF2.3.1](https://github.com/official-stockfish/Stockfish/commit/3caeabf73b12ad53ac7ba64122a2feab819c6527) vs [SF3](https://github.com/official-stockfish/Stockfish/commit/aa2368a6878a867fe63247ee2adf2fde3dfe22be) | [+30.86](https://tests.stockfishchess.org/tests/view/517f5f538f0c3e0fd9df8d35) |
| 18/08/13 | [SF3](https://github.com/official-stockfish/Stockfish/commit/aa2368a6878a867fe63247ee2adf2fde3dfe22be) vs [SF4](https://github.com/official-stockfish/Stockfish/commit/4d120ee02edff250a6661e63d913e70efc37e2b6) | [+56.66](https://tests.stockfishchess.org/tests/view/521077fb0ebc593f4bb9a39d) |
| 30/11/13 | [SF4](https://github.com/official-stockfish/Stockfish/commit/4d120ee02edff250a6661e63d913e70efc37e2b6) vs [SFDD](https://github.com/official-stockfish/Stockfish/commit/c5bb9b9da943c49fbead1507ba7213bd7fb5e415) | [+67.44](https://tests.stockfishchess.org/tests/view/529939330ebc5903719161c0) |
| 26/05/14 | [SFDD](https://github.com/official-stockfish/Stockfish/commit/c5bb9b9da943c49fbead1507ba7213bd7fb5e415) vs [SF5](https://github.com/official-stockfish/Stockfish/commit/54f8a9cb138a1bc0b0054b98f911fafd8d1b03ad) | [+55.26](https://tests.stockfishchess.org/tests/view/5382e5190ebc59646b252a28) |
| 18/01/15 | [SF5](https://github.com/official-stockfish/Stockfish/commit/54f8a9cb138a1bc0b0054b98f911fafd8d1b03ad) vs [SF6](https://github.com/official-stockfish/Stockfish/commit/5b555525d2f9cbff446b7461d1317948e8e21cd1) | [+51.71](https://tests.stockfishchess.org/tests/view/54bbf1c10ebc59238ddbd4d0) |
| 26/10/15 | [SF6](https://github.com/official-stockfish/Stockfish/commit/5b555525d2f9cbff446b7461d1317948e8e21cd1) vs [SF7](https://github.com/official-stockfish/Stockfish/commit/dd9cf305816c84c2acfa11cae09a31c4d77cc5a5) | [+61.76](https://tests.stockfishchess.org/tests/view/562df8850ebc5964d34460a6) |
| 13/10/16 | [SF7](https://github.com/official-stockfish/Stockfish/commit/dd9cf305816c84c2acfa11cae09a31c4d77cc5a5) vs [SF8](https://github.com/official-stockfish/Stockfish/commit/369eff437cc081eb4b8ab5f519cf3f86b79e87d0) | [+77.45](https://tests.stockfishchess.org/tests/view/57ff482c0ebc5910626b9414) |
| 23/01/18 | [SF8](https://github.com/official-stockfish/Stockfish/commit/369eff437cc081eb4b8ab5f519cf3f86b79e87d0) vs [SF9](https://github.com/official-stockfish/Stockfish/commit/378c8bdbb8f930472fc4316aa6c417802294bbad) | [+57.25](https://tests.stockfishchess.org/tests/view/5a673c8a0ebc590d945d5815) |
| 27/11/18 | [SF9](https://github.com/official-stockfish/Stockfish/commit/378c8bdbb8f930472fc4316aa6c417802294bbad) vs [SF10](https://github.com/official-stockfish/Stockfish/commit/b4c239b625285307c5871f1104dc3fb80aa6d5d2) | [+54.21](https://tests.stockfishchess.org/tests/view/5bfcfa2b0ebc5902bced8acf) |
| 18/01/20 | [SF10](https://github.com/official-stockfish/Stockfish/commit/b4c239b625285307c5871f1104dc3fb80aa6d5d2) vs [SF11](https://github.com/official-stockfish/Stockfish/commit/c3483fa9a7d7c0ffa9fcc32b467ca844cfb63790) | [+53.59](https://tests.stockfishchess.org/tests/view/5e2258dd346e35ac603b7d8c) | [+58.07](https://tests.stockfishchess.org/tests/view/5e22593d346e35ac603b7d8f) |
| 02/09/20 | [SF11](https://github.com/official-stockfish/Stockfish/commit/c3483fa9a7d7c0ffa9fcc32b467ca844cfb63790) vs [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) | [+133.65](https://tests.stockfishchess.org/tests/view/5f4faef2ba100690c5cc5e79) | [+117.62](https://tests.stockfishchess.org/tests/view/5f4faf0eba100690c5cc5e7b) |
| 16/02/21 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) | [+36.03](https://tests.stockfishchess.org/tests/view/602bcccf7f517a561bc49b11) | [+29.08](https://tests.stockfishchess.org/tests/view/602bd7b27f517a561bc49b1e) |
| 29/06/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [SF14](https://github.com/official-stockfish/Stockfish/commit/773dff020968f7a6f590cfd53e8fd89f12e15e36) | [+30.27](https://tests.stockfishchess.org/tests/view/60dae5363beab81350aca077) | [+22.62](https://tests.stockfishchess.org/tests/view/60dae6033beab81350aca07b) |

***

### External Links

There are several pages on the web run by chess engine fans. Some collect progress of Stockfish over previous stable versions and development builds. Some compare Stockfish progress to other chess engines. Here is a collection of some useful links in that regard.

[Next Chess Move](https://nextchessmove.com/dev-builds)<br/>
[SF Versions CCRL Blitz](http://ccrl.chessdom.com/ccrl/404/)<br/>
[SF Versions CCRL 40/2 FRC](http://ccrl.chessdom.com/ccrl/404FRC/)<br/>
[SF Versions CCRL 40/15](http://ccrl.chessdom.com/ccrl/4040/)<br/>
[Ipman Chess](http://ipmanchess.yolasite.com)<br/>
[SPCC Stockfish Testing](http://www.sp-cc.de/index.htm)<br/>
[SPCC Stockfish Regression Testing](https://www.sp-cc.de/stockfish-regression.htm)<br/>
[FastGMs Rating Lists (FGRL)](http://www.fastgm.de/60-0.60.html)

***