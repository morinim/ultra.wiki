# Symbolic regression - Multiple variables

Extension to multiple variables is straight-forward.

For example consider the $f(x,y) = ln(x^2 + y^2)$ function:

![ln(x·x + y·y)][03]

We only need to add a column to the input data:

```C++
std::istringstream training(R"(
  -2.079, 0.25, 0.25
  -0.693, 0.50, 0.50
   0.693, 1.00, 1.00
   0.000, 0.00, 1.00
   0.000, 1.00, 0.00
   1.609, 1.00, 2.00
   1.609, 2.00, 1.00
   2.079, 2.00, 2.00
)");
```

and a function to the function set:

```C++
prob.insert<real::ln>();
```
*(for your ease the above code is in the [examples/symbolic_regression/symbolic_regression01.cc][source01] file)*

and what we get is:

```
[INFO] Importing dataset...
[INFO] ...dataset imported
[INFO] Automatically setting up symbol set...
[INFO] Setting up terminals...
[INFO] Category 0 variables: `X1` `X2`
[INFO] ...terminals ready
[INFO] ...symbol set setup complete
[INFO] Examples: 8, features: 2, classes: 0, categories: 1
[INFO] Number of layers set to 1
[INFO] Population size set to 100
   0.015       0   evolution:    -0.259389
   0.197       6   evolution:    -0.119767
   0.417      17   evolution:    -0.100854
   0.511      21   evolution: -8.70696e-05
[INFO] Evolution completed at generation: 100. Elapsed time: 3.548
Run 0 TRAINING. Fitness: -8.70696e-05  Accuracy:

CANDIDATE SOLUTION
log((X2*X2)+(X1*X1))

FITNESS
-8.70696e-05
```

---

**[PROCEED TO PART 2→][part2]**

[03]: img/symbolic_regression03.png
[part2]: symbolic_regression_part2
[source01]: https://github.com/morinim/ultra/blob/main/src/examples/symbolic_regression/symbolic_regression01.cc
