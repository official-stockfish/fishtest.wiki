* Fishtest uses the [pentanomial model](https://www.chessprogramming.org/Match_Statistics#Statistical_Analysis) for engine matches. This model is more accurate than the traditional trinomial model (win,draw,loss) and leads to a substantial saving of resources.
* For sequential testing Fishtest uses the [GSPRT](https://stat.columbia.edu/~jcliu/paper/GSPRT_SQA3.pdf), which is a generalization of the [SPRT](https://en.wikipedia.org/wiki/Sequential_probability_ratio_test) in which unknown parameters are replaced by their maximum likelihood estimates under H0 and H1. It is shown in loc. cit. that the GSPRT asymptotically behaves like the SPRT when the error probabilities go to zero. However, the asymptotic guarantees of the GSPRT do _not_ depend on Elo differences being small. 
* Fishtest expresses the bounds for the GSPRT tests in terms of "normalized Elo". This has the advantage that the expected duration of a test depends
only on the bounds and not on the draw ratio or the opening book. See this [document](https://hardy.uhasselt.be/Fishtest/normalized_elo_practical.pdf).
* For parameter tuning Fishtest uses the [SPSA](https://en.wikipedia.org/wiki/Simultaneous_perturbation_stochastic_approximation) algorithm.
* To calculate Elo estimates from the results of GSPRT tests, Fishtest uses the formula (6.1) in this [document](https://hardy.uhasselt.be/Fishtest/brownian_approximation.pdf). To model a GSPRT as a random walk, we use the formula (2.1) of this [document](https://hardy.uhasselt.be/Fishtest/GSPRT_approximation.pdf) which essentially shows that a GSPRT may be approximated by an SPRT for the drift of a Brownian motion where the infinitesimal variance is estimated from the sample.
* The [SPRT calculator](https://tests.stockfishchess.org/sprt_calc?elo-model=Normalized&elo-0=0.0&elo-1=2.0&draw-ratio=0.49&rms-bias=191) and the resource consumption tables are based on the formulas in this [document](https://hardy.uhasselt.be/Fishtest/sprta.pdf).
* Fishtest uses a [&chi;<sup>2</sup>-test](https://en.wikipedia.org/wiki/Chi-squared_test) to detect anomalous workers.

Fishtest calculates some interesting meta information about tests.
*  The difference between the pentanomial and the trinomial model yields an estimate for the Root Mean Square value of the biases in the opening book by the [accounting identity](https://hardy.uhasselt.be/Fishtest/accounting_identity.pdf).

Many formulas used in Fishtest were validated by simulation. See here: [simul](https://github.com/vdbergh/simul) and
here: [pentanomial](https://github.com/vdbergh/pentanomial). 