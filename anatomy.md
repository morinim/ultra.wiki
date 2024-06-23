**This document is a *work in progress***

---

**Abstract**. *This paper presents an extended specification for Ultra evolutionary framework. Architectural choices will be detailed and their conceptual significance underlined. Implementation detail issues will be discussed.*

---

# Population

![Default population: layered structure][default_population]

The default population is organized in multiple subgroups / layers. In the picture each subgroups is represented as a *torus* to mark the fact that many evolutionary strategies may use a [Trivial Geography scheme][3] in which individuals are viewed as having a 1-dimensional spatial structure, actually a circle, as we consider the first and last locations to be adjacent; the production of an individual for location `i` is permitted to involve only parents from `i`'s local neighborhood.

![A subgroup/layer with trivial geography scheme][layer_trivial_geography]


Actually this not fixed and can be turned-off setting the parameters `parameters::population::mate_zone` to a large enough value. Each layer is implemented in the [`linear_population`][linear_population] class.


[3]: bibliography#3
[default_population]: img/default_population.svg
[layer_trivial_geography]: img/trivial_geography_scheme.svg
[linear_population]: https://github.com/morinim/ultra/blob/main/src/kernel/linear_population.h