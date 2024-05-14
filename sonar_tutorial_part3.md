## How to find a better candidate solution?

Tweaking the search parameters is the usual first approach.

Searching longer (more generations), increasing the number of runs, increasing the population size are some ways of trading time for quality (this can be done via the [parameters][parameters] class):

```C++
int main()
{
  vita::src_problem titanic("titanic_train.csv", src_problem::default_symbols);

  titanic.env.mep.code_length =  130;  // <-- 1
  titanic.env.individuals     = 3000;  // <-- 2
  titanic.env.generations     =  200;  // <-- 3

  vita::src_search s(titanic, vita::metric_flags::accuracy);
  const auto summary(s.run(5));        // <-- 4

  std::cout << summary.best.solution << '\n'
            << summary.best.score.accuracy << '\n';
}
```

(the above code is in the [examples/sonar03.cc](https://github.com/morinim/ultra/blob/main/src/examples/sonar03.cc) file)


[parameters]: https://github.com/morinim/ultra/blob/main/src/kernel/parameters.h
[sonar03.cc]: https://github.com/morinim/ultra/blob/main/src/examples/sonar03.cc