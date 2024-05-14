# How to make predictions

Now let's backtrack a little bit. Somehow we have obtained an interesting individual, the accuracy and/or other performance measurements are promising and we would like to use it to make predictions.

Example *[examples/titanic04.cc][14]* explains how to proceed:

```C++
const auto model(s.lambdify(summary.best.solution));
const auto example(random::element(titanic.data()));
const auto result(model->tag(example));

std::cout << "Correct class: " << label(example)
          << "   Prediction: " << result.label
          << "   Sureness: " << result.sureness << '\n';
```

The [`vita::src_search`][15] class provides `lambdify(individual)` member function which returns a functor exploitable for symbolic regression and classification tasks.

The key definition is:

```C++
const auto model(s.lambdify(summary.best.solution));
```

The `model` object is a `std::unique_ptr<some strange object>` smart pointer but this isn't very important. Rather it accepts an example (`dataframe::example`) and gives the predicted class (`(*model)(example)`).

Even better it has the `tag` member functions:

```C++
const auto result(model->tag(example));
```

`result` is a `struct` containing the predicted class (`result.label`) and the *sureness* of the prediction (`result.sureness`, varies in the `[0, 1]` interval):

```C++
std::cout << "Correct class: " << label(example)
          << "   Prediction: " << result.label
          << "   Sureness: " << result.sureness << '\n';
```

---

The model can be made persistent:

```C++
std::stringstream ss;
serialize::save(ss, model);

// ... and reload it when needed.
const auto model2(serialize::lambda::load(ss, titanic.sset));
const auto result2(model2->tag(example));
std::cout << "   Prediction: " << result2.label
          << "   Sureness: " << result2.sureness << '\n';
assert(result2.label == result.label);
```

---

The individual at the core of the model can be exported in several languages:

```C++
  std::cout << "\nC LANGUAGE\n" << std::string(40, '-') << '\n'
            << out::c_language << summary.best.solution
            << "\n\nPYTHON LANGUAGE\n" << std::string(40, '-') << '\n'
            << out::python_language << summary.best.solution
            << "\n\nGRAPHVIZ FORMAT\n" << std::string(40, '-') << '\n'
            << out::graphviz << summary.best.solution
            << "\n\nLIST (DEBUG) FORMAT\n" << std::string(40, '-') << '\n'
            << out::list << summary.best.solution
            << '\n';
```

but in this case it's not so useful: the individual acts as a discriminant function and so it's just a part of the classification model.
