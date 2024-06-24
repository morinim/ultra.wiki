# Symbolic regression - Custom evaluator and teams

A custom evaluator is nice but not enough. What I really need is a way to evolve multiple programs at the same time and then apply my evaluator. Can it be done?

Yes, it's possible using a team.

# (Not so) toy problem

$$
model[i] = \sum^{N}_{j=0} b_{ij} \cdot f_j(c)
$$

$$
\begin{pmatrix} a1 \\\\ a2 \\\\ \vdots \\\\ a_N \end{pmatrix} = \begin{pmatrix} b_{11} & b_{12} & \ldots & b_{1N} \\\\ b_{21} & b_{22} & \ldots & b_{2N} \\\\ \vdots & \vdots & \vdots & \vdots \\\\ b_{N1} & b_{N2} & \ldots & b_{NN} \end{pmatrix} \cdot \begin{pmatrix} f_1(c) \\\\ f_2(c) \\\\ \vdots \\\\ f_N(c) \end{pmatrix}
$$

This is similar to the previous problem but requires the evolution of multiple candidate solutions at the same time.

# Setting up code

```C++
const auto a = get_vector();  // N-dimensional vector
const auto b = get_matrix();  // NxN matrix
```

This time `a` and `b` aren't scalar. We use two support functions to generate a random vector and a random matrix of the appropriate dimensions.

---

Once again the evaluator needs various changes:

```C++
using candidate_solution = ultra::gp::team<ultra::gp::individual>;

[[nodiscard]] double my_evaluator(const candidate_solution &x)
{
  using namespace ultra;

  std::vector<double> f(N);
  std::ranges::transform(
    x, f.begin(),
    [](const auto &prg)
    {
      const auto ret(run(prg));

      return has_value(ret) ? std::get<D_DOUBLE>(ret) : 0.0;
    });

  std::vector<double> model(N, 0.0);
  for (unsigned i(0); i < N; ++i)
    for (unsigned j(0); j < N; ++j)
      model[i] += b(i, j) * f[j];

  double delta(std::inner_product(a.begin(), a.end(), model.begin(), 0.0,
                                  std::plus<>(),
                                  [](auto v1, auto v2)
                                  {
                                    return std::fabs(v1 - v2);
                                  }));

  return -delta;
}
```

The `candidate_solution` is a [team][team] of individuals/programs. The members of a team are always selected, evaluated and varied simultaneously, so they undergo a co-evolutionary process.

A line by line description of the evaluation process follows:

```C++
std::vector<double> f(N);
std::ranges::transform(
  x, f.begin(),
  [](const auto &prg)
  {
    const auto ret(run(prg));

    return has_value(ret) ? std::get<D_DOUBLE>(ret) : 0.0;
  });
```

This time `f` is a vector (where we store the results of the components of the team/candidate_solution).

```C++
std::vector<double> model(N, 0.0);
for (unsigned i(0); i < N; ++i)
  for (unsigned j(0); j < N; ++j)
    model[i] += b(i, j) * f[j];
```

Mathematically the code is equivalent to:

$$
model[i] = \sum^{N}_{j=0} b_{ij} \cdot f_j(c)
$$


```C++
double delta(std::inner_product(a.begin(), a.end(), model.begin(), 0.0,
                                std::plus{},
                                [](auto v1, auto v2)
                                {
                                  return std::fabs(v1 - v2);
                                }));
```

As before `delta` is a measure of the error based on the absolute value ([`std::inner_product`][stdinner_product] performs ordered map/reduce operation on `a` and `model`) . Mathematically:

![delta][equation03]

---

Only one line of the `main()` function varies:


```C++
prob.params.team.individuals = N;
```

to inform the search engine of the team size.

*(for your ease all the code is in the [examples/symbolic_regression04.cc][source04] file)*

---

**[PROCEED TO PART 4→][part4]**


[equation03]: img/symbolic_regression05.svg "delta = \sum^{N}_{i=0} \left\lvert a_i - model[i] \right\rvert"
[part4]: symbolic_regression_part4
[stdinner_product]: https://en.cppreference.com/w/cpp/algorithm/inner_product
[source04]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression04.cc
[team]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/team.h