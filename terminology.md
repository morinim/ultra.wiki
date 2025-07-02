The following terms will come up repeatedly in Ultra-related documents.

## Class imbalance

The class imbalance problem arises when certain classes have significantly more instances than others. In such cases, standard classifiers tend to favour the larger classes while neglecting the smaller ones.

## Discriminant function

A discriminant function is a mathematical function used in statistics and machine learning to classify data points into predefined categories or groups. It helps determine the class to which a new, unseen data point likely belongs, based on its features. In essence, it creates boundaries in a feature space to separate different classes. 
Here's a more detailed explanation:

### Key Concepts

- **Classification**: discriminant functions are primarily used for classification problems, where the goal is to assign data points to specific categories.
- **Feature Space**: this refers to the multi-dimensional space defined by the features (variables) of the data points.
- **Decision Boundary**: the discriminant function defines a decision boundary in the feature space that separates different classes. 
- **Linear and Non-linear**: discriminant functions can be linear (straight lines or planes) or non-linear, depending on the complexity of the data and the desired decision boundary. 

### How it works in Ultra

A discriminant function is evolved using a dataset with known class labels (the training data). During evolution, the function learns the relationships between the features and the classes, effectively learning the decision boundary.
Once evolved, the discriminant function is used by an `oracle` to predict the class of a new, unlabeled data point by evaluating the function with the new data point's features. 

## Example

An [instance](#instance) (with its features) and a [label](#label).

In Ultra the class representing an example is `dataframe::example` (see [dataframe.h][1] and [dataframe.cc][2]).

## Heterogeneous Genetic Algorithm (HGA)

Expanding the problem domain of Genetic Algorithms is possible through more complex encoding of solution pools. This is achieved by concatenating multiple types of heterogeneously encoded genes into a single chromosome.

This approach enables solving optimization problems that require vastly different definition domains for the problem parameters. For example, in cascaded controller tuning, the internal loop controller may be a conventional regulator with three parameters, while the external loop could implement a linguistic controller (such as a fuzzy system) with a fundamentally different structure. Such encoding requires a specialized crossover mechanism that recombines the chromosome by section. This technique is particularly useful for modelling and simulating complex adaptive systems, including evolutionary processes.

In Ultra the class used for HGA chromosomes is `hga::individual` (see [hga/individual.h][1] and [hga/individual.cc][2]).

## Instance

An entity for which a prediction is made. For example, an instance might be an image classified as either *hotdog* or *not hotdog* ([Silicon Valley: Season 4 Episode 4](https://www.youtube.com/watch?v=ACmydtFDTGs)).

## Feature

A property of an [instance](#instance) used in a prediction task. For example, a car might have a feature *Mileage*.

NOTE: in Machine Learning a feature has several meanings depending on the context. It can refer to a data type (e.g. *Mileage*) or a data type along with its value. Many people use *attribute* and *feature* interchangeably (including in this wiki).

## Label

An answer for a prediction task, either the machine learning system's output or the correct answer provided in the training data.

For example, the label for an image might be *hotdog*.

Consider the following:

- in *symbolic regression* tasks, labels are numerical values and can be accessed via the `label_as` function;
- in *classification* tasks, class labels may be encoded using different data types. However, Ultra employs a uniform scheme where classes are represented as integers (`class_t`). This simplifies data handling and manipulation.

  The actual label can be accessed via the `label(example)` function, while the original label can be retrieved using the `dataframe::class_name` method.

## Metric

A numerical value of interest. It may or may not be directly optimized.

## Model

A statistical representation of a prediction task. A model is trained on examples and subsequently used to make predictions.

## Objective

A metric that the algorithm aims to optimize.

## Pipeline

The infrastructure surrounding a machine learning algorithm. It encompasses data collection from the front end, processing into training data files, training one or more models, and deploying the models into production.

## Primitive set

The primitive set is the alphabet of a genetic programming program. It consists of a **terminal set** (variables, constants, and functions without arguments) and a **function set** (functions and constructs driven by the the problem domain).

## Stratified sampling

Stratified sampling is a technique used in statistics and machine learning to ensure that the distribution of samples across different classes or categories remains representative of the population.

The population is divided into distinct groups based on specific characteristics (e.g., age, gender, income level), and samples are then randomly selected from each group in proportion to their representation in the population. This method helps ensure adequate representation of each subgroup, reducing potential bias in the analysis.

Stratified sampling is particularly useful when handling imbalanced datasets, where certain classes or categories are significantly more prevalent than others. The goal is to maintain class proportions in the sample that closely reflect those in the overall population.


[1]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/src/dataframe.h
[2]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/src/dataframe.cc
[3]: https://github.com/morinim/ultra/blob/main/src/kernel/hga/individual.h
[4]: https://github.com/morinim/ultra/blob/main/src/kernel/hga/individual.cc