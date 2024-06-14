# String guessing with Genetic Algorithms

<img align="left" width="100" src="img/weasel.png" alt="String guessing with Genetic Algorithms" />

The goal is to guess a secret phrase by evolving an initial set of random guesses.

---

This problem is similar to:

- [Hangman]: you pass a letter sequence to the person who knows the target word and the only feedback you get is how many of your letters are correct
- [Mastermind] / [Bulls and Cows][bulls_cows] using only the white key pegs

and is related to the [Dawkins' weasel][dawkins_weasel] thought experiment.

So it's a good starting point for experimenting with GAs.

---

The ingredients of a genetic algorithm are:

- a population of individuals (aka chromosomes);
- a fitness function;
- the evolution strategy.

So let's see how to specify them in Ultra.

An individual encodes a possible solution, a fixed-length string of characters in a given char-set:

```C++
const std::string target = "Hello World";
const std::string CHARSET =
  " abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!";

// ...

ga::problem prob(target.length(), {0, CHARSET.size()});
```

The size of population, as well as many other parameters, is controlled via the [`parameters`][parameters] structure (part of the `ga::problem` class). `300` individuals are more than enough:

```C++
prob.params.population.individuals = 300;
```

Last but not least the fitness function:

```C++
double fitness(const ultra::ga::individual &x)
{
  double found(0.0);

  for (std::size_t i(0); i < target.length(); ++i)
    if (target[i] == CHARSET[x[i]])
      ++found;

  return found;
}
```

It evaluates an individual (`ga::individual`) by calculating the number of matching characters (its fitness).

Now just start the evolution:

```C++
ga::search search(prob, fitness);
auto result(search.run().best_individual);
```

As you can see running the code, a small population can find, in a few generations, the correct solution.

---

The full source for this example is contained in the [examples/string_guess.cc][string_guess] file.

---

Further readings:

- the Hacker News [discussion]
- [string guessing doesn't work][string_guessing_doesnt_work] (in Python)


[bulls_cows]: https://en.wikipedia.org/wiki/Bulls_and_cows
[dawkins_weasel]: https://en.wikipedia.org/wiki/Weasel_program
[discussion]: https://news.ycombinator.com/item?id=3047046
[Hangman]: https://en.wikipedia.org/wiki/Hangman_(game)
[Mastermind]: https://en.wikipedia.org/wiki/Mastermind_(board_game)
[parameters]: https://github.com/morinim/ultra/blob/main/src/kernel/parameters.h
[string_guess]: https://github.com/morinim/vita/blob/master/src/examples/string_guess.cc
[string_guessing_doesnt_work]: https://github.com/morinim/documents/blob/master/ga_string_guessing/article.md