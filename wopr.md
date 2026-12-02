# WOPR - Visualisation tool for ULTRA

<img src="img/wopr1.png" width=400 alt="" />

<video width="800" autoplay loop muted playsinline>
  <source src="https://ultraevolution.org/assets/wopr_run.webm" type="video/webm">
  Your browser does not support HTML video.
</video>

Analysing the large volume of data produced by evolutionary algorithms is a complex and critical task.

WOPR is a visualisation tool designed to simplify this process by displaying data at various levels, enabling a deeper understanding of the emergent evolutionary processes. It also allows testing on multiple datasets with real-time comparisons against reference results.

The name **WOPR** pays homage to the iconic "War Operation Plan Response" computer from the film [*WarGames*][wargames]. The main interface evokes the aesthetic of the fictional system, with its blinking panels and multiple screens.

## Monitoring evolution `wopr monitor`

### Search logs

ULTRA can be configured to produce several types of search logs, each offering unique insights into the evolutionary process:

- the **dynamic file** contains summary information recorded per generation, including changes in fitness (both of the best individual found so far and of the entire population);
- the **layers file** provides a snapshot of each layer in the population structure, detailing data such as ages and fitness levels;
- the **population file** offers a detailed representation of the clustering of individuals during evolution.

As the evolution process progresses, ULTRA continuously updates these files generation by generation. Simultaneously, WOPR polls the files and generates an interactive HTML dashboard (`monitor.html` beside the monitored logs by default, becoming self-contained once monitoring stops; configurable with `--html` and `--interval`).

### Methods of visualisation

---

#### Plots based on the dynamic file

- **Fitness dynamic**: an error bar plot displaying the mean and standard deviation of population fitness alongside best fitness per generation, with a selector listing the best programs found.
- **Length dynamic**: an error bar plot showing mean, standard deviation and maximum individual length per generation.
- **Crossover dynamics**: a line plot tracking the usage of each crossover type across generations.

#### Plots based on the population file

- A histogram showing the distribution of individuals across fitness bins.
- A shaded plot illustrating the trend in entropy.

#### Plots based on the layers file

- A heat map where each row represents a layer and each column corresponds to an individual's fitness.
- An error bar diagram illustrating the range of ages within each layer, with vertical lines marking the suprema (upper bounds) of ages in each layer.

---

By turning complex numerical data into clear, visually intuitive formats, WOPR provides a powerful environment for exploring and understanding the dynamics of evolutionary algorithms.

### Examples

```shell
wopr monitor iris
```

Displays evolution information for the _Iris_ dataset (requires at least one of the files `iris.dynamic.txt`, `iris.layers.txt`, `iris.population.txt`).

The user can also specify a directory:

```
wopr monitor iris_folder/
```

This works when `iris_folder/` contains log files for a single run; otherwise specify the test prefix (for example `wopr monitor iris_folder/iris`).


## Running tests `wopr run`

Performs one or more evolutionary searches on one or multiple datasets, optionally comparing the results with reference data. Produces one XML output file per input dataset.

### Examples

```shell
wopr run --runs 4 --generations 100 iris.csv
```

Runs 4 evolutions of 100 generations each using the _Iris_ dataset. The results are saved to `iris.summary.xml`.

```shell
~/wopr/$ ls

wopr*  sonar.csv  sonar.xml

~/wopr/$ ./wopr run sonar.csv
```

Here `wopr` starts a test on `sonar.csv` implicitly using the search parameter contained in `sonar.xml`:

```xml
<ultra>
  <common_random_numbers>true</common_random_numbers>
  <search>
    <generations>200</generations>
    <runs>200</runs>
    <threshold>90%</threshold>
  </search>
  <dataset>
    <output_index>last</output_index>
  </dataset>
</ultra>
```

You can execute multiple tests at the same time:

```shell
~/wopr/$ ls

wopr*  sonar.csv  sonar.xml  petalrose.csv  petalrose.xml  iris.csv  iris.xml

~/wopr/$ ./wopr run
```

This performs parallel tests on `sonar.csv`, `petalrose.csv` and `iris.csv` (use `--threads <nr>` or `-j <nr>` to limit concurrent searches). The `--crn` flag enables common random numbers to match dataset splitting and initial populations across runs. Results are written to an interactive HTML dashboard (`run.html` in the output directory by default, becoming self-contained once the run completes; `--html` overrides the path, `--html ""` disables HTML generation, and `--interval` controls live refresh frequency).

### XML settings file

Each dataset file (`.csv`) may be accompanied by an optional XML file with the same base name and extension `.xml`. This file specifies parameters for the search and dataset configuration. If the XML file is missing or cannot be read, default settings are used.

The XML file must contain a root element `<ultra>`, which may include optional configuration elements and the sections `<search>` and `<dataset>`:

```xml
<ultra>
  <common_random_numbers>true</common_random_numbers>

  <search>
    <generations>200</generations>
    <runs>50</runs>
    <threshold>0.95</threshold>
  </search>

  <dataset>
    <output_index>last</output_index>
  </dataset>
</ultra>
```

- `<common_random_numbers>`. Matches dataset splitting and initial populations across runs (`true`/`false`, defaults to `false`).

#### Search parameters

The `<search>` section controls the evolutionary search:

- `<generations>`. Maximum number of generations per run;
- `<runs>`. Number of independent runs;
- `<threshold>`. Success threshold (text value interpreted internally).

#### Dataset parameters

The `<dataset>` section controls dataset interpretation:

- `<output_index>`. Output column, either a zero-based index:

    `<output_index>2</output_index>`

    or the keyword:

    `<output_index>last</output_index>`.

Only the elements described above are interpreted, additional elements are ignored.


## Summary `wopr summary`

Generates a self-contained interactive HTML report comparing completed test summaries (`summary.html` in the first input directory by default; configurable with `--html`).

### Plottings

- **Number of runs**. Shows, for each dataset, how many runs have been executed relative to the configured limits. Each dataset is represented by a group of vertical bars on the x-axis. The bars indicate the number of runs: the current runs performed for the dataset and, optionally, the reference runs used for comparison. A horizontal line is drawn for each dataset at the level of the configured maximum number of runs, providing a clear visual indication of the allowed capacity.
- **Success rate / Time per run**. When datasets specify a success threshold, vertical bars show the success rate achieved on each dataset (with optional reference comparisons); datasets without a threshold are marked as "No success threshold defined". Selecting a dataset (by clicking its bar or using the selector) opens an interactive **Threshold sensitivity** curve showing how success rate varies across thresholds while holding any other configured criterion fixed. If no dataset specifies a threshold, this panel automatically displays **Time per run**: horizontal bars plot the average time in seconds per completed run, with a secondary axis showing estimated remaining execution time for each dataset.
- **Fitness across datasets**. Provides a compact, side-by-side comparison of fitness statistics across all datasets. Each dataset is displayed in its own subplot, arranged in a square grid for efficient use of space. The x-axis represents the number of runs executed, while the y-axis shows fitness values. For each dataset, the plot displays: the **mean fitness**, shown as a point with vertical error bars representing the standard deviation and the **best fitness**, shown as a separate marker at the same run count. If both current and reference best fitness values are finite and the current best is worse than the reference, the subplot background is highlighted in red. This provides an immediate visual cue for underperforming datasets.
- **Elite runs**. Displays up to the 10 best runs per dataset, ranked from best to worst. Accuracy (in percentage) is annotated on each bar, with the run identifier shown above.
  This visualisation provides a concise view of the quality distribution within the top-performing runs, making it easier to identify consistency among elite results, detect performance gaps between current and reference experiments, spot outliers or unusually strong runs.
  When reference data are available, current and reference elite runs are shown side by side for direct comparison.

### HTML dashboard controls

Generated dashboards (`monitor.html`, `run.html` and `summary.html`) share interactive controls:
- **Live refresh (`LIVE` / `HOLD`)**: pause or resume automatic page reloads during active runs or monitoring via the header button or `P`.
- **Panel navigation**: toggle panel visibility, or maximise and restore panels via their header buttons or shortcuts `1`–`4` (`Esc` restores the grid).
- **Theme & telemetry**: toggle the WOPR Terminal theme in the header (enabling missile-trajectory progress in `RUNS`, the live launch cipher, and an interactive command console via `/` or `` ` ``); alert badges highlight failed runs and fitness regressions against reference data, and `COPY` buttons on evolved programs copy expressions directly to the clipboard.

### Examples

```shell
wopr summary new/
```

If you want to compare the overview with another batch of tests, you can specify a second directory:

```shell
wopr summary new/ reference/
```

## Command line guide

<img src="img/wopr2.png" width=400 alt="" />

```
 _       ___   ___   ___
\ \    // / \ | |_) | |_)
 \_\/\/ \_\_/ |_|   |_| \

GREETINGS PROFESSOR FALKEN.

Please enter your selection:


wopr [OPTIONS] SUBCOMMAND


OPTIONS:
  -h,     --help              Print this help message and exit

SUBCOMMANDS:
  monitor                     Observe a running test in real-time
  run                         Execute tests on dataset(s)
  summary                     Display or compare stats for completed tests


SHALL WE PLAY A GAME?
```

## Related tools
- [checksum_summary.py]. A command-line utility to verify and update CRC32 checksums in ULTRA summary XML files.
- [merge_summary.py]. A small command-line utility designed to merge two ULTRA experiment summaries into a single consolidated XML report.


[checksum_summary.py]: checksum_summary
[merge_summary.py]: merge_summary
[wargames]: https://en.wikipedia.org/wiki/WarGames
