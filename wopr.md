# WOPR - Visualisation Tool for ULTRA

<img src="img/fictional_wopr.webp" width=400 alt="" />

Analysing the large amount of data produced by evolutionary algorithms is a challenging task.

WOPR is a visualisation tool designed to display such data at various levels, enabling a deeper understanding of the underlying evolutionary process.

The name "WOPR" is a nod to the iconic "War Operation Plan Response" computer from the film [*Wargames*][wargames], as the main window evokes the blinking panels and multiple screens of the fictional system.

## Search logs

ULTRA can be configured to produce several types of search logs:

- the **dynamic file** contains summary information recorded by generation, including changes in fitness (both of the best individual found so far and of the entire population);
- the **layers file** provides a snapshot of each layer in the population structure, detailing data such as ages and fitness levels;
- the **population file** offers a detailed representation of the clustering of individuals during evolution.

Once the evolution process begins, ULTRA continuously updates these files generation by generation. In parallel, WOPR polls the files and generates graphical representations of the current state and the *trajectory* of the system.

## Methods of Visualisation

The tool employs several visualisation methods:

- **Dynamic File**

  WOPR uses the dynamic file to generate an error bars plot showing the mean and standard deviation of the population's fitness, alongside the best fitness achieved in each generation. A sequence list of the best individuals found is also maintained for reference.

- **Population File**

  Data from the population file is used to create a scatter plot showing the number of individuals clustered by fitness.

- **Layers File**

  The layers file is used to produce:

  - a heat map where each row represents a layer and each column represents the fitness of an individual;
  - an error bars diagram illustrating the range of ages encompassed by the individuals in each layer.


[wargames]: https://en.wikipedia.org/wiki/WarGames