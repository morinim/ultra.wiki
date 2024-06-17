# Nonograms puzzle

<img src="img/nonogram.png" alt="Solving nonograms via genetic algorithms" />

[Nonograms][nonograms], also known as Japanese puzzles, are logic puzzles that are sold by many news paper vendors. The challenge is to fill a grid with black and white pixels in such a way that a given description for each row and column, indicating the lengths of consecutive segments of black pixels, is adhered to. Although the Nonograms in puzzle books can usually be solved by hand, the general problem of solving Nonograms is NP-hard.

---

## Introduction

Each row and column of a rectangular grid is annotated with the lengths of its distinct runs of occupied cells (clues). Using only these lengths you should find one valid configuration of empty and occupied cells, or show a failure message.

**Example**
```
Problem:                 Solution:

. . . . . . . .  3       . # # # . . . .  3
. . . . . . . .  2 1     # # . # . . . .  2 1
. . . . . . . .  3 2     . # # # . . # #  3 2
. . . . . . . .  2 2     . . # # . . # #  2 2
. . . . . . . .  6       . . # # # # # #  6
. . . . . . . .  1 5     # . # # # # # .  1 5
. . . . . . . .  6       # # # # # # . .  6
. . . . . . . .  1       . . . . # . . .  1
. . . . . . . .  2       . . . # # . . .  2
1 3 1 7 5 3 4 3          1 3 1 7 5 3 4 3
2 1 5 1                  2 1 5 1
```

---

Nonograms can be considered as a generalization of a well-known problem in [Discrete Tomography][tomography]: reconstructing hv-convex sets (where the black pixels in each row and column must be consecutive). For this Discrete Tomography problem, the description for each line consists of a single number, indicating the length of the segment of black pixels along that line. The problem of reconstructing hv-convex polyominoes can be solved in polynomial time, whereas the reconstruction problem for general hv-convex sets is NP-hard. Therefore, the reconstruction problem for Nonograms is also NP-hard (and, clearly, NP-complete).

The Nonogram problem can also be related to several job scheduling problems, where each row corresponds to a single processor and the jobs for the processors are indicated by the row descriptions. In such scheduling problems, the type of constraints that occur in Nonograms only apply to the rows, or the columns, but not both.

---

There can be considerable differences in the difficulty level of Nonograms. On the one hand, the Nonograms that appear in newspapers can typically be solved by applying a series of simple logical rules, each of which considers only a single
horizontal or vertical line. These *simple* puzzles will always have a unique solution. On the other hand, large random puzzles can be very difficult to solve, even using a computer, and may have many different solutions. Clearly, the fact that solving Nonograms is NP-hard indicates that not all puzzles can be solved using simple logic reasoning.

## Start coding

```
Problem:

. . . . . . . .  3
. . . . . . . .  2 1
. . . . . . . .  3 2
. . . . . . . .  2 2
. . . . . . . .  6
. . . . . . . .  1 5
. . . . . . . .  6
. . . . . . . .  1
. . . . . . . .  2
1 3 1 7 5 3 4 3
2 1 5 1
```

The problem above can be represented by two lists of lists:

```Python
row_clues = [[3], [2,1], [3,2], [2,2], [6], [1,5], [6], [1], [2]]
col_clues = [[1,2], [3,1], [1,5], [7,1], [5], [3], [4], [3]]
```

or, using C++ syntax:

```C++
std::vector<std::vector<unsigned>> row_clues =
{
  {3}, {2,1}, {3,2}, {2,2}, {6}, {1,5}, {6}, {1}, {2}
};
std::vector<std::vector<unsigned>> col_clues =
{
  {1,2}, {3,1}, {1,5}, {7,1}, {5}, {3}, {4}, {3}
};
```

These two data structures are the base of the `nonogram_problem` struct (which also offers various useful functions).

### Genome

A *candidate solution* (i.e. an *individual* of the GAs population) can be encoded as a sequence of integers.

Consider the following problem:

```
. # # # . . . .  3
# # . # . . . .  2 1
. # # # . . # #  3 2
. . # # . . # #  2 2
. . # # # # # #  6
# . # # # # # .  1 5
# # # # # # . .  6
. . . . # . . .  1
. . . # # . . .  2
1 3 1 7 5 3 4 3
2 1 5 1
```

the pattern can be encoded (column-order) as:

```
COLUMN (zero-based indexing)
| 0  |  1  |  2  |  3  | 4| 5| 6| 7|

{1, 2, 0, 2, 0, 0, 0, 0, 4, 4, 2, 2}

 ^  ^                          ^  ^
 |  |                          |  +-- last block (size 3)
 |  |                          +----- second to last block (size 4)
 .  .                          .  .
 .  .                          .  .
 .  .                          .  .
 |  +-------------------------------- second block (size 2)
 +----------------------------------- first block (size 1)
```

where each number represents the distance of a block from the first **allowed** placing position. In total there are 12 blocks on 8 columns.

The encoding *by column* is an arbitrary choice (adopted in the source code). The same pattern could be represented (*row-order*) as:

```C++
{1, 0, 0, 1, 1, 2, 1, 2, 0, 0, 0, 4, 3}
```

This time there are 13 blocks on 9 rows.

Depending on the problem structure (i.e. number and type of the clues) one approach could be better than the other (from a performance point of view).

Anyway it's always possible to:

1. swap row and column clues
2. solve the resulting problem
3. transpose the solution matrix to get the solution of the original problem

---

In C++ we can write:

```C++
nonogram_problem np;

// ...

// A candidate solution is a sequence of `np.blocks()` integers in the
// `[0, np.rows()[` interval.
ga::problem prob(np.blocks(), {0, np.rows()});
```

Note that the representation allows *invalid individuals*. Consider the following column:

```
.
.
.
.
1
2
```

The only solution is `{0,0}`:

```
#
.
#
#
1
2
```

but our representation also allows `{0,1}`, `{0,2}`, `{0,3}`, ... `{3,2}`, `{3,3}`.

To "keep it simple" invalid integers can be mapped to a valid range (e.g. via the *modulo operator*) thus creating a separation between the genotype (the list of integers) and the phenotype (the real position of the blocks).

This is very similar to the Grammatical Evolution scheme in which the objects the search algorithm operates on and what the fitness evaluation function interprets are distinct.

### Decoding the genotype

The `nonogram_problem::board` function decodes an individual producing a filled `true`/`false` matrix:

```C++
ultra::matrix<bool> board(const ultra::ga::individual &x) const
```

For each block it calculates:

- the first allowed starting position (`start`) which depends on the already placed blocks;
- the number of allowed positions (`allowed`) considering the already placed and the remaining blocks;
- where to place the current block (`placed`): `placed = start + encoded_distance % allowed`.

A simple example should help. Given the column

```
.
.
.
.
.
.
.
.
.
1
2
2
```

and the `{1,7,6}` genome, the algorithm starts considering the position of the first block (`1`), supposing the remaining blocks placed "as far as possible":

```
start   = 0
allowed = 3
placed  = 1  // start + 1 % allowed
```
```
.  <-- start, allowed position
.  <-- allowed position
.  <-- allowed position
.
#
#
.
#
#
1
2
2
```

The first block is placed on the second cell:

```
.
#
.
.
.
.
.
.
.
1
2
2
```

Now we have:

```
start   = 3
allowed = 3
placed  = 4  // start + 7 % 3
```
```
.
#
.
.  <-- start, allowed position
.  <-- allowed position
.  <-- allowed position
.
#
#
1
2
2
```

The second block is placed on the fourth cell:

```
.
#
.
.
#
#
.
.
.
1
2
2
```

Note how the `%` operator is used to fix / map the genotype to a correct phenotype. For the last block:

```
start   = 7
allowed = 1
placed  = 7  // 7 + 6 % 1
```
```
.
#
.
.
#
#
.
.  <-- start, allowed position
.
1
2
2
```

and the final placing is:

```
.
#
.
.
#
#
.
#
#
1
2
2
```


[nonograms]: http://en.wikipedia.org/wiki/Nonogram
[tomography]: https://en.wikipedia.org/wiki/Discrete_tomography