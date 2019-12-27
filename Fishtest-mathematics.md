##  The math in Fishtest

* Fishtest uses the [pentanomial model](https://www.chessprogramming.org/Match_Statistics#Statistical_Analysis) for engine matches. This model is more accurate than the traditional trinomial model (win,draw,loss) and leads to a substantial saving of resources.
* For sequential testing Fishtest uses the [GSPRT](http://stat.columbia.edu/~jcliu/paper/GSPRT_SQA3.pdf) which is a generalization of the [SPRT](https://en.wikipedia.org/wiki/Sequential_probability_ratio_test) which replaces unknown parameters by their maximum likelihood estimates under H0 and H1. The generalized likelihood ratio for the pentanomial model is calculated using the formulas in this [document](http://hardy.uhasselt.be/Fishtest/support_MLE_multinomial.pdf).
* To calculate elo estimates from the results of GSPRT tests Fishtest uses the final formula in this [document](http://hardy.uhasselt.be/Fishtest/brownian_approximation.pdf). To model a GSPRT as a random walk the main result of this [document](http://hardy.uhasselt.be/Fishtest/GSPRT_approximation.pdf) is used which gives a simplified approximation for the generalized likelihood ratio.

Fishtest calculates some interesting meta information about tests.
*  The difference between the pentanomial and the trinomial model yields an estimate for the Root Mean Square value of the biases in the opening book by the [accounting identity](http://hardy.uhasselt.be/Fishtest/accounting_identity.pdf).
* Fishtest also calculates the "sensitivity" of a test. It is shown in Section 5 of this [document](http://hardy.uhasselt.be/Fishtest/normalized_elo.pdf) that the amount of resources required by tests with the same power to separate engines is inversely quadratic in the sensitivity. Sensitivity is mainly determined by the opening book. 

Most formulas used in Fishtest were validated by [simulation](https://github.com/vdbergh/pentanomial). 