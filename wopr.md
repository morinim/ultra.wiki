# WOPR - Visualisation Tool for ULTRA

<img src="img/fictional_wopr.webp" width=400 alt="" />

Analysing the large amount of data produced by evolutionary algorithms is a complex and critical task.

WOPR is a visualisation tool designed to simplify this process by displaying data at various levels, enabling a deeper understanding of the underlying evolutionary processes. I also allows to conduct testing on multiple datasets with real time comparison with reference results.

The name "WOPR" pays homage to the iconic "War Operation Plan Response" computer from the film [*Wargames*][wargames]. The main interface evokes the aesthetic of the fictional system, with its blinking panels and multiple screens.

## Monitoring evolution
`wopr monitor`

### Search logs

ULTRA can be configured to produce several types of search logs, each offering unique insights into the evolutionary process:

- the **dynamic file** contains summary information recorded by generation, including changes in fitness (both of the best individual found so far and of the entire population);
- the **layers file** provides a snapshot of each layer in the population structure, detailing data such as ages and fitness levels;
- the **population file** offers a detailed representation of the clustering of individuals during evolution.

As the evolution process progresses, ULTRA continuously updates these files generation by generation. Simultaneously, WOPR polls the files and generates graphical representations of the system's current state and its trajectory over time.

### Methods of Visualisation

WOPR employs a variety of visualisation methods to present data effectively.

---

#### Plots depending on dynamic file

- Error bars plot displaying the mean and standard deviation of the population's fitness, alongside the best fitness achieved in each generation.
- Error bars plot showing the mean, max and standard deviation of the population's age grouped by generation.
- Combo box maintaining a sequence list of the best individuals found.

#### Plots depending on population file

- Histogram showing the number of individuals clustered by fitness bins.
- Shaded plot illustrating the trend of the entropy.

#### Plots depending on layers file

- Heat map where each row represents a layer and each column corresponds to the fitness of an individual.
- Error bars diagram illustrating the range of ages within each layer, with vertical lines marking the *suprema* (upper bounds) for ages of individuals in a given layer.

---

By transforming complex data into clear, visually intuitive formats, WOPR provides a powerful way to explore and understand the dynamics of evolutionary algorithms.


## Testing
`wopr test`


## Command line guide

```
 _       ___   ___   ___ 
\ \    // / \ | |_) | |_)
 \_\/\/ \_\_/ |_|   |_| \

GREETINGS PROFESSOR FALKEN.

Please enter your selection:

> wopr monitor [log_folder]

  The log folder must contain at least one search log produced by Ultra.
  If omitted, the current working directory is used.

  Available switches:

  --dynamic    filepath
  --layers     filepath
  --population filepath
      Allow monitoring of files with names different from the default
      ones.
  --basename   name
      Restrict monitoring to log files matching the `basename_*.txt`
      format.

> wopr test [test_folder]

  The test folder must contain at least a dataset and, optionally, a test
  configuration file. If omitted, the current working directory is used.

  Available switches:

  --generations <nr>
      Set the maximum number of generations in a run.
  --reference directory <directory>
      Specify a directory containing reference results.
  --runs <nr>
      Perform the specified number of evolutionary runs.
  --threshold <val>
      Set the success threshold for a run. If the value ends with '%', it
      is interpreted as an accuracy measure; otherwise, it is treated as
      a fitness value.

--help
    Show this help screen.
--imguidemo
    Enable ImGUI demo panel.

SHALL WE PLAY A GAME?
```

[wargames]: https://en.wikipedia.org/wiki/WarGames