# WOPR - Visualisation Tool for ULTRA

Analyzing the large amount of data produced by evolutionary algorithms is a challenging task.

WOPR is a visualisation tool designed to display such data at various levels, enabling a deeper understanding of the underlying evolutionary process.

The name "WOPR" is a nod to the iconic "War Operation Plan Response" computer from the film [*Wargames*][wargames], as the main window evokes the blinking panels and multiple screens of the fictional system.

## Search logs

ULTRA can be configured to produce several types of search logs:

- the **dynamic file** contains summary information recorded by generation, including changes in fitness (both of the best individual found so far and of the entire population);
- the **layers file** provides a snapshot of each layer in the population structure, detailing data such as ages and fitness levels;
- the **population file** offers a detailed representation of the clustering of individuals during evolution.


[wargames]: https://en.wikipedia.org/wiki/WarGames