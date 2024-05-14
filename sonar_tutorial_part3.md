## How to find a better candidate solution?

Tweaking the search parameters is the usual first approach.

Searching longer (more generations), increasing the number of runs, increasing the population size are some ways of trading time for quality (this can be done via the [parameters][parameters] class):

```C++
int main()
{
  using namespace ultra;

  src::dataframe::params params;
  params.output_index = src::dataframe::params::index::back;

  src::problem prob("sonar.csv", params);
  prob.setup_symbols();

  // TWEAKING THE PARAMETERS
  prob.params.population.init_subgroups =    3;  // <-- 1
  prob.params.population.individuals    = 3000;  // <-- 2
  prob.params.evolution.generations     =  200;  // <-- 3

  src::search s(prob);
  s.validation_strategy<src::holdout_validation>(prob);

  const auto result(s.run(5));                   // <-- 4

  std::cout << "\nCANDIDATE SOLUTION\n"
            << out::c_language << result.best_individual
            << "\n\nACCURACY\n" << *result.best_measurements.accuracy * 100.0
            << '%'
            << "\n\nFITNESS\n" << *result.best_measurements.fitness << '\n';
}
```

(the above code is in the [examples/sonar03.cc](https://github.com/morinim/ultra/blob/main/src/examples/sonar03.cc) file)

1. `prob.params.population.init_subgroups = 3;`

   The search starts with `3` distinct sub-populations evolving **in parallel**. Ultra uses an algorithm called [ALPS][ALPS]  and can take advantage of multithreading / multiprocessing architecture.

2. `prob.params.population.individuals = 3000;`

   A larger population permits a broader exploration of the search space (large populations require more computing power / memory).

3. `prob.params.evolution.generations = 200;`

   More *time* to improve a candidate solution but a possible waste of resources in case of [premature convergence](https://en.wikipedia.org/wiki/Premature_convergence).

4. `s.run(5)`

   We want a five-runs search.


As expected the search now spans over multiple runs (i.e. independent evolution cycles).

The solution of every run is checked against the validation set and the best of the candidate solutions is selected as "winner".


[ALPS]: https://github.com/morinim/ultra/wiki/bibliography#9
[parameters]: https://github.com/morinim/ultra/blob/main/src/kernel/parameters.h
[sonar03.cc]: https://github.com/morinim/ultra/blob/main/src/examples/sonar03.cc