## General features

* GP / GA / [HGA][hga] / Differential Evolution support.
* Native support for concurrency.
* Essentially parameterless (very very few mandatory parameters).
* User programmable instruction set / termination criteria.
* Loading and saving of populations and genetic programs (checkpoint and restoring mechanism).
* Constraint handling.
* CSV / [Weka XRFF](https://waikato.github.io/weka-wiki/formats_and_processing/xrff/) dataset file format compatibility.

## Algorithms

* Advanced linear genetic programming representation [[1](bibliography#1)][[2](bibliography#2)].
* Multiple crossover operators: one-point, two-point, uniform crossover, PMX, tree crossover.
* ALPS (Age-Layered Population Structure) [[9](bibliography#9)].
* Brood recombination [[6](bibliography#6)][[7](bibliography#7)]
* Cache for improving performance.
* Demetic grouping - Trivial Geography in Genetic Programming [[3](bibliography#3)].
* Differential evolution [[4](bibliography#4)][[5](bibliography#5)][[8](bibliography#8)].
* Gaussian Distribution for multi-class classification [[13](bibliography#13)].
* Self-adaptive crossover operator [[14](wiki/bibliography#14)].
* Steady state kernel.
* STGP (Strongly Typed Genetic Programming) [[10](bibliography#10)].
* Team support [[16](bibliography#16)].

## Data

* Holdout validation.
* Stratified sampling.

## Source

* Completely ISO C++20 compliant.
* Structured object oriented architecture.
* Strict const-correctness.
* Limited use of 3rd party libraries.
* Comprehensive, [searchable API documentation](https://morinim.github.io/ultra/) generated from the source (Doxygen).



[hga] https://github.com/morinim/ultra/wiki/terminology#heterogeneous-genetic-algorithm-hga

<!---
* Constraint Handling [[8](bibliography#8)].
* DSS (Dynamic subset selection) [[7](bibliography#7)]
* FUSS ([Fitness Uniform Optimization](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.137.2999) - Marcus Hutter, Shane Legg - 2006).
* Slotted Dynamic Class Boundary Determination ([Multiclass Object Classification Using Genetic Programming](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.153.738) - Mengjie Zhang, Will Smart).
--->