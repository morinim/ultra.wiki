# Symbolic regression

![https://xkcd.com/1725/](https://imgs.xkcd.com/comics/linear_regression.png)

[Symbolic regression][sr] is a type of regression analysis that searches the space of mathematical expressions to find the model that *best fits* a given dataset.

**No predefined model is assumed at the outset**. Instead, candidate expressions are formed by randomly combining mathematical building blocks such as operators, analytic functions, constants, and input variables (sometimes referred to as *state variables*).

# Genetic programming

While Genetic Programming (GP) can be used to perform a wide variety of tasks, symbolic regression is probably one of the most frequent areas of application (the term *symbolic regression* stems from earlier work by [John Koza][koza] on GP).

GP builds a population of simple random formulae to represent relationships among independent variables in order to predict new data. Successive generations of formulae (aka individuals / programs) are evolved from the previous one by selecting the fittest individuals from the population to undergo genetic operations.

The fitness function that drives the evolution can take into account not only error metrics (to ensure the models accurately predict the data), but also special complexity measures, thus ensuring that the resulting models reveal the data's underlying structure in a way that's understandable from a human perspective. This facilitates reasoning and increases the chances of gaining insights about the data-generating system.

# The code

```C++
#include "kernel/ultra.h"

int main()
{
  using namespace ultra;

  // DATA SAMPLE (output, input)
  src::raw_data training =  // the target function is `y = x + sin(x)`
  {
    {   "Y",  "X"},
    {-9.456,-10.0},
    {-8.989, -8.0},
    {-5.721, -6.0},
    {-3.243, -4.0},
    {-2.909, -2.0},
    { 0.000,  0.0},
    { 2.909,  2.0},
    { 3.243,  4.0},
    { 5.721,  6.0},
    { 8.989,  8.0}
  };

  // READING INPUT DATA
  src::problem prob(training, symbol_init::all);

  // SEARCHING
  src::search s(prob);
  const auto result(s.run());

  std::cout << "\nCANDIDATE SOLUTION\n"
            << out::c_language << result.best_individual()
            << "\n\nFITNESS\n" << *result.best_measurements().fitness << '\n';
}
```
*(for convenience, the above code is available in [examples/symbolic_regression/symbolic_regression.cc][source] file)*

All the classes and functions are placed into the *ultra* `namespace`.

## Line by line description

```C++
#include "kernel/ultra.h"
```

`ultra.h` is the only header file you have to include: it provides everything needed for genetic programming (both symbolic regression and classification), genetic algorithms, and differential evolution.

---

The training data is provided in the `f(X), X` format. In this example, it's hardcoded as a table in memory:

```C++
  src::raw_data training =
  {
    {   "Y",  "X"},
    {-9.456,-10.0},
    {-8.989, -8.0},
    ...
  };
```

but in general it can be read from a stream or a file (such as a [CSV][format] file):

```C++
std::istringstream training(R"(
  -9.456,-10.0
  -8.989, -8.0
  ...
)");
```

The data points are generated from an unknown target function `f`. Our goal is to discover this function.

---

On a graph:

![Guess the function][01]

---

```C++
src::problem prob(training, symbol_init::all);
```

The `src::problem` object encapsulates everything required for evolution: parameters, dataset, and symbol definitions.

By passing `symbol_init::all`, ULTRA automatically enables a **predefined set of mathematical primitives** (such as arithmetic operators and common analytic functions). This allows you to start immediately without worrying about which building blocks to include.

Input variables are still inferred directly from the dataset.

---

Now all that's left is to start the search:

```C++
src::search s(prob);
const auto result(s.run());
```

and print the results:

```C++
std::cout << "\nCANDIDATE SOLUTION\n"
          << out::c_language << result.best_individual()
          << "\n\nFITNESS\n" << *result.best_measurements().fitness << '\n';
```

`out::c_language` is a [manipulator][manipulators] that makes it possible to control the output format. `python_language` and `cpp_language` are other possibilities (see [individual_format.h][individual_format] for the full list).

---

# Customising the primitive set

The predefined set is convenient, but in many cases you may want finer control over the search space.

Instead of using `symbol_init::all`, you can explicitly specify which primitives to include:

```c++
src::problem prob(training);

prob.insert<real::sin>();
prob.insert<real::cos>();
prob.insert<real::add>();
prob.insert<real::sub>();
prob.insert<real::div>();
prob.insert<real::mul>();
```
*(the above code is available in [examples/symbolic_regression/symbolic_regression_bis.cc][source_bis] file)*

ULTRA provides a rich collection of ready-to-use primitives (see [primitive set][primitive]).

Choosing the right set of primitives is important:

- **fewer primitives** → simpler models, faster convergence;
- **more primitives** → richer models, but a larger and harder search space.

This trade-off is central to symbolic regression and often problem-dependent.

---

# What you get

A typical run produces something like:

```
[INFO] Importing dataset...
[INFO] ...dataset imported
[INFO] Automatically setting up symbol set...
[INFO] Setting up terminals...
[INFO] Category 0 variables: `X`
[INFO] Category 0 ephemeral `REAL` interval [-10, 10)
[INFO] ...terminals ready
[INFO] Setting up functions...
[INFO] Category 0 symbols: `FADD` `FDIV` `FMUL` `FSIN` `FSUB` `FLN` `FEXP`
[INFO] ...functions ready
[INFO] ...symbol set setup complete
[INFO] Examples: 10, features: 1, classes: 0, categories: 1
[INFO] Number of layers set to 1
[INFO] Population size set to 72
   0.014       0   evolution: -2.76702e-05
[INFO] Evolution completed at generation: 100. Elapsed time: 2.024
Run 0 TRAINING. Fitness: -2.76702e-05  Accuracy:

CANDIDATE SOLUTION
X+sin(X)

FITNESS
-2.76702e-05
```

Graphically, this is what happens to the population:

![Population evolution][02]

(if you're curious about the animation take a look at [examples/symbolic_regression/symbolic_regression02.cc][source02] and [examples/symbolic_regression/symbolic_regression02.py][pyplot02])

---

**[PROCEED →][part1]**

[01]: img/symbolic_regression01.png "Guess the function"
[02]: img/symbolic_regression02.gif "Population evolution"
[format]: dataset_format
[individual_format]: https://github.com/morinim/ultra/blob/main/src/kernel/individual_format.h
[koza]: https://en.wikipedia.org/wiki/John_Koza
[manipulators]: https://en.cppreference.com/w/cpp/io/manip
[part1]: symbolic_regression_part1
[primitive]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/primitive/real.h
[pyplot02]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression02.py
[source]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression.cc
[source02]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression02.cc
[source_bis]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression_bis.cc
[sr]: https://en.wikipedia.org/wiki/Symbolic_regression