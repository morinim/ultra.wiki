# Symbolic regression - custom evaluator, teams, and variables

Evolving multiple programs at the same time is useful, but some problems also require **multiple input variables**.

How should we handle both aspects together?

# Preliminary note

If you only need **multiple variables** (without teams), `src::search` is sufficient. In that case, you can safely stop here and refer to the [tutorial][part1] or the [example source][source01].

In general, prefer `src::search` whenever possible: it provides built-in support for model metrics and validation strategies.

# Complex problem

This extends the previous example: we now need to evolve **multiple programs** that depend on **multiple variables**.

$$
\begin{pmatrix} a_1 \\\\ a_2 \\\\ \vdots \\\\ a_n \end{pmatrix} = \begin{bmatrix} b_{11} & b_{12} & \cdots & b_{1n} \\\\ b_{21} & b_{22} & \cdots & b_{2n} \\\\ \vdots & \vdots & \vdots & \vdots \\\\ b_{n1} & b_{n2} & \cdots & b_{nn} \end{bmatrix} \cdot \begin{pmatrix} \boldsymbol{f_1}(x_1,x_2,x_3) \\\\ \boldsymbol{f_2}(x_1,x_2,x_3) \\\\ \vdots \\\\ \boldsymbol{f_n}(x_1,x_2,x_3) \end{pmatrix}
$$

This combination (teams + variables) cannot be handled by a single predefined abstraction. Instead, the user must customise the generic `ultra::search` class to match the problem.

# Setting up code

A painstaking extension of the [previous example][source04] is technically viable, but we have a better option.

Instead of defining a custom terminal (`c`), we use the predefined [`ultra::variable`][variable] terminal.

Variables act as placeholders whose values are provided at execution time.

In the `main()` function:

```C++
prob.sset.insert<c>();
```

has been replaced with:

```C++
prob.insert<src::variable>(0, "x1");
prob.insert<src::variable>(1, "x2");
prob.insert<src::variable>(2, "x3");
```

Each variable is defined by:

1. an **index**, used to retrieve its value at execution time (e.g. `0`);
2. a **name**, used for display.

At evaluation time, the index refers to a position inside a vector of input values.

---

A training case/example can be represented with a simple structure:

```C++
example(const std::vector<double> &ex_a, const ultra::matrix<double> &ex_b,
        const std::vector<double> &ex_x)
  : a(ex_a), b(ex_b)
{
  std::ranges::copy(ex_x, std::back_inserter(x));
}

std::vector<double>         a;
ultra::matrix<double>       b;
std::vector<ultra::value_t> x {};
```

`x` contains the value of the variables for a given example (`x[i]` is the value of the `i`-th variable).

Our problem crunches real numbers so the constructor takes vectors of `double`s.

Ultra, however, tries to support many use cases by adopting `ultra::value_t` for storing/passing values. This necessitates a conversion from a vector of `double`s (`ex_x`) to a vector of `value_t`s (`x`).

[`std::ranges::copy`][copy] performs the conversion once and for all (delaying the conversion at parameter-passing-time is less efficient).

---

The training set is a collection of examples:

```C++
using training_set = std::vector<example>;
```

Almost any iterable container could be used (e.g. `std::list` instead of `std::vector`).

---

Now we can take advantage of the existing `sum_of_errors_evaluator` (see [`src/evaluator.h`][src_evaluator]) class to quickly write your evaluator.

`sum_of_errors_evaluator` is a template class that, given an error [functor] (`F`) and a training set (`T`):

- calculates the sum of the errors of a model/program over the training set;
- converts the total error in a [standardized fitness][fitness].

```C++
template<Individual P, class F, class D = multi_dataset<dataframe>>
requires ErrorFunction<F, D>
class sum_of_errors_evaluator : public evaluator<D>
{
public:
  explicit sum_of_errors_evaluator(D &);

  [[nodiscard]] auto operator()(const P &) const;
  
  // ...
};
```

The error functor object (`F`) acquires a program via its constructor and calculates the error on a specific example:

```C++
const F err_fctr(prg);

auto error(err_fctr(example));
```

Implementing `F::operator()` isn't hard since the code from the previous example is already good:

```C++
class error_functor
{
public:
  error_functor(const candidate_solution &s) : s_(s) {}

  double operator()(const example &ex) const
  {
    using namespace ultra;

    std::vector<double> f(N);
    std::ranges::transform(s_, f.begin(),
                   [&ex](const auto &prg)
                   {
                     const auto ret(run(prg, ex.x));

                     return has_value(ret) ? std::get<D_DOUBLE>(ret) : 0.0;
                   });

    std::vector<double> model(N, 0.0);
    for (unsigned i(0); i < N; ++i)
      for (unsigned j(0); j < N; ++j)
        model[i] += ex.b(i, j) * f[j];

    double delta(std::inner_product(ex.a.begin(), ex.a.end(),
                                    model.begin(), 0.0,
                                    std::plus{},
                                    [](auto v1, auto v2)
                                    {
                                      return std::fabs(v1 - v2);
                                    }));

    return delta;
  }

private:
  candidate_solution s_;
};
```

Note that `run(prg)` has been changed to `run(prg, ex.x)`, thus enabling the passage of values from the training case to the variables.

*(for your ease all the code is in the [examples/symbolic_regression05.cc][source05] file)*

[copy]: https://en.cppreference.com/w/cpp/algorithm/ranges/copy
[fitness]: anatomy#fitness
[functor]: https://en.wikipedia.org/wiki/Function_object
[part1]: symbolic_regression_part1
[source01]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression01.cc
[source04]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression04.cc
[source05]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression05.cc
[src_evaluator]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/src/evaluator.h
[variable]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/src/variable.h