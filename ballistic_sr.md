# Strongly typed GP: categories, physical dimensions, and the ballistic range

<img src="https://upload.wikimedia.org/wikipedia/commons/6/61/Ideal_projectile_motion_for_different_angles.svg" alt="Projectile motion">

In classical symbolic regression, the evolutionary engine has no innate understanding of physical reality. Given columns of numbers, an unconstrained Genetic Programming (GP) algorithm will happily compute expressions like:

$$\sin(v) + \exp(g) - t$$

While such an expression might superficially fit a finite set of training points through overfitting, it's physically nonsensical: one cannot take the sine of a velocity, exponentiate an acceleration, or subtract time from a dimensionless transcendental quantity.

In real-world engineering and scientific discovery, variables possess **physical units**. By enforcing [dimensional consistency](https://en.wikipedia.org/wiki/Dimensional_analysis) as a compile-time type system, we can eliminate millions of unphysical candidate expressions before evaluation even begins.

ULTRA provides native, first-class support for **Strongly Typed Genetic Programming** through its **category system**. This tutorial explains how domains and categories work in ULTRA, how to leverage them for physical measurements, and walks through a complete example: discovering the classical **projectile range formula** in [`examples/ballistic_sr.cc`][source].

---

## 1. Domains vs categories in ULTRA

To take full advantage of typing in ULTRA, it's essential to distinguish between **domains** and **categories**.

| Concept | C++ Type | Purpose | Examples |
| :--- | :--- | :--- | :--- |
| **Domain** | [`domain_t`](https://github.com/morinim/ultra/blob/main/src/kernel/value.h) | Machine data type / memory representation | `d_double`, `d_int`, `d_string`, `d_void` |
| **Category** | [`symbol::category_t`](https://github.com/morinim/ultra/blob/main/src/kernel/symbol.h) | Semantic sub-domain / physical dimension | Length ($m$), Velocity ($m/s$), Angle ($rad$) |

### The core distinction

* A **domain** defines how a value is stored in memory and which low-level C++ operations can execute on it (e.g. IEEE 754 floating-point arithmetic);
* a **category** defines whether two values of the *same* machine domain are semantically or dimensionally interchangeable.

For example, a distance ($10.5\text{ m}$) and a duration ($2.3\text{ s}$) both belong to the `d_double` domain. However, they belong to different categories (`Length` vs `Time`).

### How ULTRA enforces categories structurally

ULTRA represents GP individuals using a [**Straight Line Program** genome](https://github.com/morinim/ultra/wiki/bibliography#1), a 2D matrix of instructions indexed by locus:

```
locus = (instruction_index, category)
```

In ULTRA:
1. every instruction at column $c$ produces a value of category $c$ by construction;
2. when a function requires an argument of category $c_{\text{arg}}$, it is structurally constrained to select either an input terminal of category $c_{\text{arg}}$ or the output of a preceding instruction in column $c_{\text{arg}}$;
3. recombination (crossover) and mutation operators preserve category alignments across loci.

```mermaid
flowchart TD
    subgraph Col0["Column 0 : Category 0 (Target / Length)"]
        direction TB
        Term0["Terminals (Cat 0)"]
        L0_0["Locus (0, 0) : Cat 0"]
        L1_0["Locus (1, 0) : Cat 0"]
        Lroot["Locus (N-1, 0) : Cat 0 [Start / Root]"]
        Term0 ~~~ L0_0 ~~~ L1_0 ~~~ Lroot
    end

    subgraph Col1["Column 1 : Category 1 (Dimensionless)"]
        direction TB
        Term1["Terminals (Cat 1: THETA)"]
        L0_1["Locus (0, 1) : Cat 1"]
        L1_1["Locus (1, 1) : Cat 1"]
        LN_1["Locus (N-1, 1) : Cat 1"]
        Term1 ~~~ L0_1 ~~~ L1_1 ~~~ LN_1
    end

    subgraph Col2["Column 2 : Category 2 (Velocity)"]
        direction TB
        Term2["Terminals (Cat 2: V0)"]
        L0_2["Locus (0, 2) : Cat 2"]
        L1_2["Locus (1, 2) : Cat 2"]
        LN_2["Locus (N-1, 2) : Cat 2"]
        Term2 ~~~ L0_2 ~~~ L1_2 ~~~ LN_2
    end

    Term1 -->|"terminal arg (Cat 1)"| L0_1
    Term2 -->|"terminal arg (Cat 2)"| L0_2
    Term0 -->|"terminal arg (Cat 0)"| L1_0
    L0_1 -->|"typed backward ref (Cat 1, row 0 < 1)"| L1_0
    L1_0 -->|"typed backward ref (Cat 0, row 1 < N-1)"| Lroot
    Lroot --> Result(["Evaluated Target Result (Category 0)"])

    style L1_0 fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
    style Lroot fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Result fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

Because constraints are enforced at the structural level, **no unphysical trees are ever built, and no fitness penalties are required**.

### The Special Role of Category `0`

In ULTRA, program execution begins at the root instruction:

$$\text{start locus} = (\text{code\_length} - 1,\; \mathtt{symbol::default\_category})$$

where `symbol::default_category` is `0`.

> [!IMPORTANT]
> The target variable (the dependent column being predicted) is always evaluated at **category `0`**. Any dimensional model should map the target variable's physical dimension to category `0`.

---

## 2. Dimensional analysis as a type system

Physical quantities obey well-defined algebraic rules:

### A. Transcendental functions ($D_0 \to D_0$)
Trigonometric and [transcendental functions](https://en.wikipedia.org/wiki/Transcendental_function) ($\sin, \cos, \exp, \ln$) are defined via Taylor series:

$$\sin(x) = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \cdots$$

If $x$ had a physical unit (e.g. meters), calculating $x - x^3/6$ would subtract $m^3$ from $m$, violating dimensional homogeneity. Therefore:
* the argument of any transcendental function must be **dimensionless**;
* the result of any transcendental function is **dimensionless**.

All transcendental functions belong to the same signature:

$$\sin, \cos, \exp, \ln : \text{Dimensionless} \longrightarrow \text{Dimensionless}$$

This makes the dimensionless category a closed algebraic family. Mutation can freely swap $\sin$ for $\cos$ or $\exp$ without altering dimensional validity.

### B. Unit-preserving arithmetic ($D + D \to D$)
Addition and subtraction require identical dimensions:

$$\text{Length} + \text{Length} \longrightarrow \text{Length}$$

Adding a Velocity to a Duration is structurally invalid.

### C. Dimension-transforming arithmetic ($D_a \times D_b \to D_{a+b}$)
Multiplication and division generate new physical dimensions by adding or subtracting dimension exponents:

$$\begin{aligned}
\text{Velocity } [LT^{-1}] \times \text{Time } [T] &\longrightarrow \text{Length } [L] \\
\text{Velocity } [LT^{-1}] \times \text{Velocity } [LT^{-1}] &\longrightarrow \text{Specific Energy } [L^2 T^{-2}] \\
\text{Specific Energy } [L^2 T^{-2}] \;/\; \text{Acceleration } [LT^{-2}] &\longrightarrow \text{Length } [L]
\end{aligned}$$

By declaring only the allowable transformations, the search space collapses from an intractable combinatorial explosion to a guided traversal of physically consistent equations.

---

## 3. The ballistic range example (`ballistic_sr.cc`)

Let's discover the classical projectile range formula for a launch over horizontal ground:

$$R = \frac{v_0^2}{g} \sin(2\theta)$$

### Variables and physical units

* $R$: range of projectile ($\text{Length } [L]$) - **Target variable**
* $\theta$: launch angle ($\text{Dimensionless / Radians } [1]$)
* $v_0$: initial launch speed ($\text{Velocity } [LT^{-1}]$)
* $g$: local gravitational acceleration ($\text{Acceleration } [LT^{-2}]$)

### Step 1: define the category mapping

Because the target $R$ has dimension Length, **Length must be assigned category `0`**:

```C++
enum dim : ultra::symbol::category_t
{
  length        = 0,  // Target output category (root instruction)
  dimensionless = 1,  // THETA, pure scalars, transcendental domain/range
  velocity      = 2,  // V0
  acceleration  = 3,  // G
  energy_spec   = 4   // V0^2 (intermediate dimension L^2 T^-2)
};
```

---

### Step 2: prepare training data and enable strong typing

We generate training points with diverse angles, initial velocities, and varying gravities (e.g. Earth, Mars, Moon):

```C++
const src::raw_data training =
{
  {"R",     "THETA", "V0",   "G"},
  { 5.0968, 0.2618,  10.0,   9.81},  // 15 deg (2*theta = 30 deg)
  { 8.8280, 0.5236,  10.0,   9.81},  // 30 deg (2*theta = 60 deg)
  {10.1937, 0.7854,  10.0,   9.81},  // 45 deg (2*theta = 90 deg)
  { 8.8280, 1.0472,  10.0,   9.81},  // 60 deg
  {40.7747, 0.7854,  20.0,   9.81},  // 45 deg, v0=20
  {11.1895, 0.5236,  10.0,   7.74},  // Synthetic g
  {20.3874, 0.7854,  10.0,   4.905}  // Half-g
};

src::dataframe::params df_params;
df_params.strong_data_typing();  // Assigns each column its own category

src::problem prob(src::dataframe(training, df_params), symbol_init::variables);
```

Under `strong_data_typing()`, ULTRA assigns categories sequentially to each column:
* Column `0` (`"R"`): category `0` (`dim::length`)
* Column `1` (`"THETA"`): category `1` (`dim::dimensionless`)
* Column `2` (`"V0"`): category `2` (`dim::velocity`)
* Column `3` (`"G"`): category `3` (`dim::acceleration`)

`symbol_init::variables` automatically creates input variable terminals for `THETA`, `V0`, and `G`.

---

### Step 3: populate terminals for all active categories

> [!IMPORTANT]
> **The terminal rule in ULTRA:**
> If a category is accepted as an input argument by *any* registered function, that category **must** have at least one terminal in the symbol set. At instruction `0`, when no prior instructions exist, arguments can only be drawn from terminals.

We supply ephemeral random constants or literals for categories that serve as function inputs:

```C++
  // Ephemeral constants for scalar multipliers, length offsets, and energy scales
  prob.insert<real::number>(-5, 5, dim::dimensionless);
  prob.insert<real::number>(-10, 10, dim::length);
  prob.insert<real::number>(-10, 10, dim::energy_spec);
```

---

### Step 4: register typed primitives

We now declare the allowed functional forms. ULTRA's `insert` overload accepts braced category lists:

```C++
// Transcendental functions: strictly closed on category 1 (dimensionless)
prob.insert<real::sin>(dim::dimensionless);
prob.insert<real::cos>(dim::dimensionless);

// Dimensionless arithmetic: dimensionless * dimensionless -> dimensionless
prob.insert<real::mul>(dim::dimensionless, {dim::dimensionless, dim::dimensionless});

// Dimension-transforming arithmetic:
// V0 * V0 -> V0^2 (Specific Energy)
prob.insert<real::mul>(dim::energy_spec, {dim::velocity, dim::velocity});

// (V0^2) / G -> Length
prob.insert<real::div>(dim::length, {dim::energy_spec, dim::acceleration});

// Length * Dimensionless -> Length
prob.insert<real::mul>(dim::length, {dim::length, dim::dimensionless});
```

Look at the dimensional grammar we have established:
1. `sin` can **only** evaluate on dimensionless arguments (`THETA` or scalars);
2. velocity squared can only be formed by multiplying `velocity * velocity`;
3. length can only be formed by dividing `energy_spec / acceleration` or scaling `length * dimensionless`.

It's **structurally impossible** for ULTRA to formulate an unphysical expression.

---

### Step 5: run the evolutionary search

```C++
src::search s(prob);
prob.params.evolution.generations = 200;

const auto result(s.run());

std::cout << "\nCANDIDATE SOLUTION\n"
          << out::c_language << result.best_individual()
          << "\n\nFITNESS\n" << *result.best_measurements().fitness << '\n';
```

---

## 4. Full source code

The complete implementation is available in [`src/examples/ballistic_sr.cc`][source]:

```C++
#include "kernel/ultra.h"

enum dim : ultra::symbol::category_t
{
  length        = 0,  // Target output category (root)
  dimensionless = 1,  // THETA, pure scalars, transcendental domain/range
  velocity      = 2,  // V0
  acceleration  = 3,  // G
  energy_spec   = 4   // V0^2 (L^2 T^-2)
};

int main()
{
  using namespace ultra;

  // TRAINING DATA: Columns = { R (target), theta, v0, g }
  // Target R is column 0 (category 0: length).
  src::raw_data training =
  {
    {"R",     "THETA", "V0",   "G"},
    { 5.0968, 0.2618,  10.0,   9.81},  // 15 deg (2*theta = 30 deg)
    { 8.8280, 0.5236,  10.0,   9.81},  // 30 deg (2*theta = 60 deg)
    {10.1937, 0.7854,  10.0,   9.81},  // 45 deg (2*theta = 90 deg)
    { 8.8280, 1.0472,  10.0,   9.81},  // 60 deg
    {40.7747, 0.7854,  20.0,   9.81},  // 45 deg, v0=20
    {11.1895, 0.5236,  10.0,   7.74},  // Different g
    {20.3874, 0.7854,  10.0,   4.905}  // Different g
  };

  src::dataframe::params df_params;
  df_params.strong_data_typing();  // each column receives its own category

  src::problem prob(src::dataframe(training, df_params),
                    symbol_init::variables);

  // CONSTANTS.
  prob.insert<real::number>(-5, 5, dim::dimensionless);
  prob.insert<real::number>(-10, 10, dim::length);
  prob.insert<real::number>(-10, 10, dim::energy_spec);

  // Transcendental functions: strictly closed on category 1 (dimensionless).
  prob.insert<real::sin>(dim::dimensionless);
  prob.insert<real::cos>(dim::dimensionless);

  // Dimensionless arithmetic.
  prob.insert<real::mul>(dim::dimensionless,
                         {dim::dimensionless, dim::dimensionless});

  // Dimension-transforming arithmetic.
  // v0 * v0 -> v0^2
  prob.insert<real::mul>(dim::energy_spec, {dim::velocity, dim::velocity});

  // (v0^2) / g -> length
  prob.insert<real::div>(dim::length, {dim::energy_spec, dim::acceleration});

  // length * dimensionless -> length
  prob.insert<real::mul>(dim::length, {dim::length, dim::dimensionless});

  // SEARCH.
  src::search s(prob);

  prob.params.evolution.generations = 200;

  const auto result(s.run());

  std::cout << "\nCANDIDATE SOLUTION\n"
            << out::c_language << result.best_individual()
            << "\n\nFITNESS\n" << *result.best_measurements().fitness << '\n';
}
```

---

## 5. Execution output

When executed, ULTRA isolates the exact physical formula in a few generations:

```text
[INFO] Importing dataset...
[INFO] ...dataset imported
[INFO] Examples: 7, features: 3, classes: 0, categories: 0
[INFO] Automatically setting up symbol set...
[INFO] Setting up terminals...
[INFO] Category 1 variables: `THETA`
[INFO] Category 2 variables: `V0`
[INFO] Category 3 variables: `G`
[INFO] ...terminals ready
[INFO] ...symbol set setup complete
[INFO] Number of layers set to 1
[INFO] Population size set to 100
0.073       0   evolution:     -14.4585
0.277       3   evolution:     -4.24796
0.395       5   evolution:  -0.00094263

CANDIDATE SOLUTION
((V0*V0)/G)*sin(THETA*2)

FITNESS
-0.00094263
```

Without category typing, a genetic programming run on this dataset would spend hundreds of generations exploring invalid polynomials, unphysical transcendental compositions, and spurious combinations. With categories, physical laws emerge cleanly, rapidly, and interpretably.

---

[source]: https://github.com/morinim/ultra/blob/main/src/examples/ballistic_sr.cc
