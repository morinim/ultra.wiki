# How to analyze the performance of an evolutionary algorithm experimentally?
*(First revision posted on [Computer Science - Stackexchange][stackexchange])*

The typical approach is executing several runs of the EA and plot the **average performance over time** (average performance of best-of-run-individual NOT population average).

A good rule of thumb is performing a minimum of 30 runs (of course 50-100 runs is better).

The average performance is better than the best-value-achieved-in-a-set-of-runs but variance should also be taken into account.

You can see a nice example from [Randy Olson's website][randy_olson]:
![Average fitness](blog/img/randy_olson_average_fitness.png)
![Average fitness](./img/randy_olson_average_fitness.png)
*The average fitness of both algorithms over several replicates. From this graph, we would conclude that our algorithm performs better than the current best algorithm on average.*

![average fitness with conficende interval](img/randy_olson_average_fitness_ci.png)
*The average fitness with a 95% confidence interval for each algorithm. This graph shows us that our algorithm does not actually perform better than the current best algorithm, and only appeared to perform better on average due to chance.*

---

The basic breakdown of how to calculate a confidence interval for a population mean is as follows:

1. Identify the sample mean $\bar{x}$. While $\bar{x}$ differs from $\mu$, population mean, they are still calculated the same way: $$\bar x = \sum {x_{i} \over n}$$

2. Identify the (corrected) sample standard deviation $s$: $$s = \sqrt{\frac{\sum_{i=1}^{n}{(x_i - \bar{x})^2}} {n-1}}$$ $s$ is an [estimation] of the population standard deviation $\sigma$.

3. Calculate the critical value, $t^*$, of the Student-t distribution. This value is dependent on the confidence level, $C$, and the number of observations, $n$.

    The critical value is found from the *t-distribution* table (most statistical textbooks list it). In this table $t^*$ is written as $$t^*(\alpha, r)$$ where $r = n-1$ is the **degrees of freedom** (found by subtracting one from the number of observations) and $\alpha = {1-C \over 2}$ is the **significance level**.

    A better way to a fully precise critical $t^*$ value is the statistical function implemented in spreadsheets (e.g. [T.INV.2T][tinv2t] function) / scientific computing environments (e.g. SciPy [stats.t.ppf][statstppf]), language libraries (e.g. C++ and [boost::math::students_t][student_t]).

4. Plug the found values into the appropriate equation: $$\left({\bar x} - t^{*}{\frac {s} {\sqrt n}}, {\bar x} + t^{*}{\frac {s} {\sqrt n}}\right)$$

5. The final step is to [interpret] the answer. Since the found answer is an interval with an upper and lower bound it's appropriate to state that, based on the given data, the true mean of the population is between the **lower bound** and **upper bound** with the chosen confidence level.

---

The more the confidence intervals of two algorithms overlap, the more likely the algorithms are to perform the same (or we haven't sampled enough to discriminate between the two). If the 95% confidence intervals don't overlap, then the algorithm with the highest average performance performs significantly better.

In EA, the source distribution is essentially never normal and what said so far formally applies only to a normal distribution!

Indeed it still tells many things. The following table summarizes the performance of the t-intervals under four situations:

|                           | Normal curve | Not Normal curve |
| ---                       | ---          | ---              |
| Small sample size (n<30)  | Good         | Poor             |
| Larger sample size (n≥30) | Good         | Fair             |

For more accurate answers, **non-parametric** statistics are the way to go (see [An Introduction to Statistics for EC Experimental Analysis][wineberg] by Mark Wineberg and Steffen Christensen for further details).


[estimation]: https://en.wikipedia.org/wiki/Unbiased_estimation_of_standard_deviation
[interpret]: https://en.wikipedia.org/wiki/Confidence_interval#Interpretation
[randy_olson]: https://randalolson.com/
[stackexchange]: https://cs.stackexchange.com/a/60104/50003
[statstppf]: https://stackoverflow.com/a/19339372/3235496
[student_t]: https://www.boost.org/doc/libs/1_85_0/libs/math/doc/html/math_toolkit/stat_tut/weg/st_eg/tut_mean_intervals.html
[tinv2t]: https://www.excelfunctions.net/excel-t-inv-2t-function.html
[wineberg]: https://www.cis.uoguelph.ca/~wineberg/publications/ECStat2004.pdf