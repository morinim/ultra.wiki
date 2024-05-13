# Sonar

![Designed by macrovector / Freepik (https://www.freepik.com)](img/sonar.jpg)

# Dataset

The [original dataset](https://github.com/morinim/ultra/blob/main/src/examples/sonar/sonar.csv) contains `208` examples organized on `60` features:

![Pandas dataframe obtained from sonar.csv](img/sonar01.png)
(you can take a look at [sonar.md](https://github.com/morinim/ultra/blob/main/src/examples/sonar/sonar.md) for additional information about the dataset)

The last column holds the label / class of the examples (values "R" and "M", which stands for "Rock" or "Mine" observation). We will try to predict it based on the columns from `0` to `59`.

We can look at the class balance:

![sonar.csv class balance](img/sonar02.png)

concluding that there isn't a [class imbalance](https://github.com/morinim/ultra/wiki/terminology#class-imbalance) problem.

Let's start coding:

```c++
#include "kernel/ultra.h"

int main()
{
  using namespace ultra;

  // READING INPUT DATA
  src::dataframe::params params;
  params.output_index = src::dataframe::params::index::back;

  src::problem prob("sonar.csv", params);

  // ...
}
```

Data preprocessing isn't required (take a look at [dataset format](https://github.com/morinim/ultra/wiki/dataset_format) for details):
- all attributes / features are numerical;
- there isn't a header row (usually it's automatically identified).

All we have to do is point the column containing labels:

```c++
params.output_index = src::dataframe::params::index::back;
```
