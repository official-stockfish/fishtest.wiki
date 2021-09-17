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

### Total Development Progress Rate since SF7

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

<br/>
<details>
  <summary>Full Progression History <i>(work in progress)</i></summary>
  <br/>

  <details>
    <summary>SF13</summary>

| Date | Version | 1 Thread | 8 Threads |
|------|---------|----------|-----------|
| 08/09/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Double probability of using classical eval](https://github.com/official-stockfish/Stockfish/commit/0405f3540366cc16245d51531881c55d3726c8b5) | [+6.49](https://tests.stockfishchess.org/tests/view/5f57f1762f5ee9c2a401eb7c) |
| 21/09/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Add large page support for NNUE weights](https://github.com/official-stockfish/Stockfish/commit/485d517c687a2d3cb0b88cc8c198483759eaf2c7) | [+13.88](https://tests.stockfishchess.org/tests/view/5f684d23ded68c240be72173) | [+8.97](https://tests.stockfishchess.org/tests/view/5f684d42ded68c240be7217c) |
| 28/09/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Include pawns in NNUE scaling](https://github.com/official-stockfish/Stockfish/commit/5af09cfda5b71f9470ef233298e0f4233651337d) | [+23.15](https://tests.stockfishchess.org/tests/view/5f724c7fc96941256e85618f) |
| 18/10/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Do more reductions for late quiet moves](https://github.com/official-stockfish/Stockfish/commit/560c776397483feaaa0deb5b666f46ff3f5b655f) | [+24.09](https://tests.stockfishchess.org/tests/view/5f8c3442e669321c019e509f) | [+21.17](https://tests.stockfishchess.org/tests/view/5f8c346ae669321c019e50a1) |
| 01/11/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Update default net to nn-cb26f10b1fd9.nnue](https://github.com/official-stockfish/Stockfish/commit/dfc7f88650bf8bda4a381d36e209209cf63a9bcc) | [+28.02](https://tests.stockfishchess.org/tests/view/5f9e7c786a2c112b60691e39) |
| 15/11/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Rook Mobility Tweak](https://github.com/official-stockfish/Stockfish/commit/f9595828eb7e5e970b0be3ee5f84ddd726845523) | [+29.99](https://tests.stockfishchess.org/tests/view/5fb11f8467cbf42301d6ab62) | [+25.49](https://tests.stockfishchess.org/tests/view/5fb11fac67cbf42301d6ab64) |
| 29/11/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Update default net to nn-62ef826d1a6d.nnue](https://github.com/official-stockfish/Stockfish/commit/736400675746c6b84a0bdf131babce1b07ade0df) | [+30.61](https://tests.stockfishchess.org/tests/view/5fc3ca3442a050a89f02c9bf) |
| 14/12/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Increase reduction in case of stable best move](https://github.com/official-stockfish/Stockfish/commit/a88a38c3a91749181ffa5d6dc0af7314a70a1c41) | [+32.09](https://tests.stockfishchess.org/tests/view/5fd70ce51ac1691201888628) | [+27.50](https://tests.stockfishchess.org/tests/view/5fd70d211ac169120188862d) |
| 31/12/20 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [WeakUnopposed penalty for backwards on file A or H](https://github.com/official-stockfish/Stockfish/commit/d21e421ad74cff3b157d156d6ea8fdee3634e75b) | [+33.71](https://tests.stockfishchess.org/tests/view/5fee0bee6019e097de3eea80) |
| 13/01/21 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [Optimize generate_moves](https://github.com/official-stockfish/Stockfish/commit/6dddcecb09df268d93810a1a38deb116f97672af) | [+32.40](https://tests.stockfishchess.org/tests/view/6000a2616019e097de3ef77d) | [+28.29](https://tests.stockfishchess.org/tests/view/6000a2796019e097de3ef77f) |
| 16/02/21 | [SF12](https://github.com/official-stockfish/Stockfish/commit/c306d838697011da0a960758dde3f7ede6849060) vs [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) | [+36.03](https://tests.stockfishchess.org/tests/view/602bcccf7f517a561bc49b11) | [+29.08](https://tests.stockfishchess.org/tests/view/602bd7b27f517a561bc49b1e) |
  </details>

  <details>
    <summary>SF14</summary>

| Date | Version | 1 Thread | 8 Threads |
|------|---------|----------|-----------|
| 26/02/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [Introduce DistanceFromPV](https://github.com/official-stockfish/Stockfish/commit/0f3f5d85fb5c9f75199f27fbf7a725ff3e8bb4dc) | [+1.34](https://tests.stockfishchess.org/tests/view/603c9ed1e8971688486fff85) |
| 24/03/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [Small cleanups (march 2021)](https://github.com/official-stockfish/Stockfish/commit/83eac08e7562d93787f75eccd4b7781c4bd45dd3) | [+0.61](https://tests.stockfishchess.org/tests/view/605c304bfa3cc97981cfaab7) |
| 15/04/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [Use classical eval for Bishop vs Pawns](https://github.com/official-stockfish/Stockfish/commit/a7ab92ec25c91e8413630c52cfc2db6b4ecacf0c) | [+1.47](https://tests.stockfishchess.org/tests/view/60795147162adf76afa5b7a1) | [+0.89](https://tests.stockfishchess.org/tests/view/607951a5162adf76afa5b7a6) |
| 22/05/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [Sometimes change the (materialist, positional) balance](https://github.com/official-stockfish/Stockfish/commit/a2f01c07eb91524fc372bd82d6513ab058d3e043) | [+10.12](https://tests.stockfishchess.org/tests/view/60a959adce8ea25a3ef04161) |
| 14/06/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [Update default net to nn-8e47cf062333.nnue](https://github.com/official-stockfish/Stockfish/commit/f8c779dbe538315aa6f65556d0acf11640558504) | [+21.80](https://tests.stockfishchess.org/tests/view/60c70ba5457376eb8bcaaede) | [+16.96](https://tests.stockfishchess.org/tests/view/60c711ab457376eb8bcaaef5) |
| 18/06/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [Make net nn-50144f835024.nnue the default](https://github.com/official-stockfish/Stockfish/commit/adfb23c029e54c7522aadca1adf3e0b15fdcebcd) | [+25.56](https://tests.stockfishchess.org/tests/view/60cd9589457376eb8bcab62d) |
| 29/06/21 | [SF13](https://github.com/official-stockfish/Stockfish/commit/3597f1942ec6f2cfbd50b905683739b0900ff5dd) vs [SF14](https://github.com/official-stockfish/Stockfish/commit/773dff020968f7a6f590cfd53e8fd89f12e15e36) | [+30.27](https://tests.stockfishchess.org/tests/view/60dae5363beab81350aca077) | [+22.62](https://tests.stockfishchess.org/tests/view/60dae6033beab81350aca07b) |
  </details>

</details>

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