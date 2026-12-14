<img align="left" width="400" src="img/dataframe.png" alt="" />

*Structurally*, the [`ultra::src::dataframe`][dataframe_h] is a 2D data structure designed to hold columns of various types, similar to a SQL table or a spreadsheet.

While it shares functional similarities with Python's [pandas](https://pandas.pydata.org/) library, it is specifically tailored for evolutionary computation tasks.

Key differences from pandas include:

1. **Feature-label splitting**. It automatically distinguishes between _features_ (inputs) and _labels_ (outputs) by default.
2. **Row-oriented design**. Unlike pandas, which is predominantly column-oriented, this implementation is more row-oriented to suit the needs of genetic programming.
3. **Focused scope**. It supports only a subset of pandas' operations, as it is intended for basic usage rather than extensive data pre-processing.

It supports storing **unlabelled** examples (e.g. for unsupervised learning tasks or for storing examples to be classified).

## Basic functionality

### Import data

A user can import data from a [CSV][csv_dataset] file:

```C++
std::istringstream dataset(R"(
   A,   B, C,  D
  a0, 0.0, 0, d0
  a1, 0.1, 1, d1
  a2, 0.2, 2, d2)");

dataframe d;
d.read(dataset);
```

Or from a table in memory:

```C++
// `raw_data` is basically a table: rows of variant values.
raw_data dataset2 =
{
  { "A", "B", "C",  "D"},
  {"a0", 0.0,   0, "d0"},
  {"a1", 0.1,   1, "d1"},
  {"a2", 0.2,   2, "d2"}
};

dataframe d;
d.read(dataset2);
```

In both cases, we have the following:

```C++
d.columns[0].name() == "A"
d.columns[1].name() == "B"
d.columns[2].name() == "C"
d.columns[3].name() == "D"
```

By default, the first column (column `0`) is treated as the **output column**. The user can specify a different column of the CSV / table:

```C++
dataframe d(dataset2, dataframe::params().output(2));
```

In this case, the specified output column is shifted to the first position:

```C++
d.columns[0].name() == "C"
d.columns[1].name() == "A"
d.columns[2].name() == "B"
d.columns[3].name() == "D"
```

Note:
- for CSV files, the parser *sniffs* for the presence of column headers. If this fails (CSV is a textbook example of how **not** to design a text-based file format) the user can manually indicate the correct configuration (using `params::header` / `params::no_header`);
- for tables in memory, `read` behaves differently and **simply assumes the first row contains the headers**.

To access label (output value) and features (input values):

```C++
std::cout << "Label of the first example is: " << lexical_cast<double>(d.front().output)
          << "\nFeatures are:"
          << "\nA: " << lexical_cast<std::string>(d.front().input[0])
          << "\nB: " << lexical_cast<double>(     d.front().input[1])
          << "\nD: " << lexical_cast<std::string>(d.front().input[2]) << '\n';
```

For **unlabeled examples**, use the `no_output` modifier:

```C++
dataframe d(dataset2, dataframe::params().no_output());
```

In this case:

```C++
d.columns[0].name() == ""
d.columns[1].name() == "A"
d.columns[2].name() == "B"
d.columns[3].name() == "C"
d.columns[4].name() == "D"
```

a surrogate empty output column is added at the beginning and `has_value(d.front().output) == false`.

### Columns

To access information about the columns structure, use the `columns` member:

```C++
std::cout << "Name of the first column: " << d.columns[0].name()
          << "\nDomain of the first column: " << d.columns[0].domain();

std::cout << "\nThere are " << d.columns.size() << " columns\n";
```

## Descriptive statistics

To inspect the distribution of dataset values, [`dataframe_summary`][dataframe_summary_h] scans the dataframe in a single pass and computes summary statistics for each column.

You can construct a summary directly or use the `describe` helper:

```C++
dataframe_summary summary(d);
std::cout << summary << '\n';

// Or equivalently:
std::cout << describe(d) << '\n';
```

When formatted to an output stream, it displays a tabular overview:
- for **numerical columns**: count of observations, mean, sample standard deviation, minimum, and maximum;
- for **categorical columns**: count of observations, number of unique values, most frequent value (`top`), and its frequency (`freq`);
- for **unassigned output columns**: `N/A`.

You can also query specific column ranges programmatically (e.g. for input normalization or ERC bounds):

```C++
if (const auto bounds = summary.range("B"))
  std::cout << "B min: " << bounds->first << ", max: " << bounds->second << '\n';
```

Individual column statistics are accessible via index or column name:

```C++
const auto &desc = summary["A"];
std::cout << "Column " << desc.name << " has domain " << desc.domain << '\n';
```

## Manual setup

If you need to build the `dataframe` one piece at a time, you have to:

- set up the general schema;
- insert the data.

For example:

```c++
dataframe d;

d.set_schema({{"A", ultra::d_string}, {"B", ultra::d_double},
              {"C", ultra::d_double}, {"D", ultra::d_string}});

d.push_back({"a0", {0.0,   0, "d0"}});
d.push_back({"a1", {0.1,   1, "d1"}});
d.push_back({"a2", {0.2,   2, "d2"}});
```

This produces the same `dataframe` as before.


## References

- [CSV dataset format][csv_dataset]


[csv_dataset]: dataset_format
[dataframe_h]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/src/dataframe.h
[dataframe_summary_h]: https://github.com/morinim/ultra/blob/main/src/kernel/gp/src/dataframe_summary.h
