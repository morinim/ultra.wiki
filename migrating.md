Generally speaking migrating code from Vita isn't too hard: Ultra has a simpler interface but the backbone structure is similar in many respects.

Many of the [examples][tutorials] have been ported to Ultra and are a good starting point for understanding the differences.

## Common aspects

- The majority of class specializations have their own namespace. So instead of `vita::de_problem`, `vita::de_search`, `vita::de_individual` you should use `ultra:de::problem`, `ultra:de::search`, `ultra::de::individual`.
- You usually haven't to specify template arguments since they're automatically deduced:

    ```C++
    vita::de_search<decltype(neg_rastrigin)> search(prob, neg_rastrigin);
    ```

    is now the simpler:

    ```C++
    de::search search(prob, neg_rastrigin);
    ```
- Return results of a search are contained in a different structure (`search_stats` defined in `kernel/search.h`).

[tutorials]: tutorials