# WOPR - Visualisation Tool for ULTRA

Analyzing the large amount of data produced by evolutionary algorithms is a challenging task.

WOPR is a visualisation tool designed to display such data at various levels, enabling a deeper understanding of the underlying evolutionary process.

The name "WOPR" is a nod to the iconic "War Operation Plan Response" computer from the film [*Wargames*][wargames], as the main window evokes the blinking panels and multiple screens of the fictional system.

## Search logs

ULTRA can be configured to produce several types of search logs:

- the **dynamic file** contains summary information recorded by generation, including changes in fitness (both of the best individual found so far and of the entire population);
- the **layers file** provides a snapshot of each layer in the population structure, detailing data such as ages and fitness levels;
- the **population file** offers a detailed representation of the clustering of individuals during evolution.

Once the evolution process is started, ULTRA pours, generation after generation, new data in these files. In parallel WOPR polls the files and produces a graphical representation of the situation and of the *trajectory* of the system.

## Methods of Visualization

There are several visualization methods adopted by the tool:

- the dynamic file feeds an error bars plot showing the mean and the standard deviation of the fitness of the population in addition to the best fitness reached per generation. A list of the sequence of best individuals found is maintained for reference;
- the population file is used for a scattered plot of the number of individuals clustered by fitness;
- the layers file produces:
    - a heat map where every line represents a layer and every column the fitness of the individual;
    - an error bars diagram with the range of ages the individuals of each layer encompass.


[wargames]: https://en.wikipedia.org/wiki/WarGames