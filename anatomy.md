**This document is a *work in progress***

---

**Abstract**. *This paper presents an extended specification for Ultra evolutionary framework. Architectural choices will be detailed and their conceptual significance underlined. Implementation detail issues will be discussed.*

---

# Population

![Default population: layered structure][default_population]

The default population is organized in multiple subgroups / layers. In the picture each subgroups is represented as a *torus* to mark the fact that many evolutionary strategies may use a [Trivial Geography scheme][3] in which individuals are viewed as having a 1-dimensional spatial structure, actually a circle, as we consider the first and last locations to be adjacent; the production of an individual for location `i` is permitted to involve only parents from `i`'s local neighborhood.

![A subgroup/layer with trivial geography scheme][layer_trivial_geography]

Actually this not fixed and can be turned-off setting the parameters `parameters::population::mate_zone` to a large enough value. Each layer is implemented in the [`linear_population`][linear_population] class.

The global population is implemented in the [`layered_population`][layered_population] class. The first and the last layer are painted with a different color since some algorithms handle them in a specific manner. Notably the ALPS algorithm segregates individuals based on their ages:

- the first layer contains the youngest individuals;
- upper layers contain progressively older individuals;
- the last layer contains the oldest individual (without an age limit).

On the contrary the standard [evolutionary strategy][evolutionary_strategy] threats each layer in the same way.

Regardless of the evolutionary strategy, layers / subgroups are evolved in parallel. Possible interactions among layers depends on the strategy, e.g. using the standard evolutionary strategy and the differential evolution strategy there isn't any direct interaction; with ALPS the `i`-th layer may sometimes access the `i-1`-th layer for selection / recombination and upper layers for replacement.

The `linear_population` class contains a mutex (```[[nodiscard]] auto &mutex() const;```) that the user must use to coordinate accesses in a multi-thread environment.


[3]: bibliography#3
[9]: bibliography#9
[default_population]: img/default_population.svg
[evolutionary_strategy]: https://github.com/morinim/ultra/blob/main/src/kernel/evolutionary_strategy.h
[layer_trivial_geography]: img/trivial_geography_scheme.svg
[layered_population]: https://github.com/morinim/ultra/blob/main/src/kernel/layered_population.h
[linear_population]: https://github.com/morinim/ultra/blob/main/src/kernel/linear_population.h