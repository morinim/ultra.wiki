# Sonar

![Designed by macrovector / Freepik (https://www.freepik.com)](img/sonar.jpg)

# Dataset

The [original dataset](https://github.com/morinim/ultra/blob/main/src/examples/sonar/sonar.csv) contains `208` examples organized on `60` features:

![Pandas dataframe obtained from sonar.csv](img/sonar01.png)
(you can take a look at [sonar.md](https://github.com/morinim/ultra/blob/main/src/examples/sonar/sonar.md) for additional information about the dataset)

All attributes / features are numerical except the last one.

The last column holds the label / class of the examples (values "R" and "M", which stands for "Rock" or "Mine" observation). We will try to predict it based on the columns from `0` to `59`.

We can also look at the class balance:

![sonar.csv class balance](img/sonar02.png)