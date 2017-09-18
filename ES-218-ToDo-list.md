- [ ] Fix font issue: pages are not properly loading open sans fonts from Google page.
- [x] Incorporate  `dplyr`'s `case_when` function inside of `mutate` (instead of nested if-else solution) in Week 3's lecture notes. But I'll wait until version 0.6 of `dplyr` is released since this seems to have added the `mutate` [functionality](https://github.com/tidyverse/dplyr/issues/1719).
- [x] Do away with any references to `mutate_each` and `summarise_each` since these will be deprecated in favor of `mutate_all/at/if`
- [x] I need to add a dedicated section on conditional operations such as `ifelse` and alternatives like `case_when`. Also, I need to mention that `ifelse` does not preserve type (a good alternative may be `dplyr`'s `if_else`).
- [x] Evaluate `forcats` functionality, I may have students use this package for factor manipulation instead of base functionality. One example of its function is `fct_reorder` in the geom_bar section of the ggplot tutorial. 
- [ ] Another useful function is `fct_recode` for recoding levels in a piping operation.
- [x] Check that `MASS` is not loaded after `dplyr` in any of the tutorials since the former's `select` function will override that of `dplyr`.
- [x] Add the count operators `count` and `n()` to the `dplyr` tutorial 
- [x] Move the data preparation section in the ggplot tutorial to its own page or section under the Data Manipulation rubric. It's complex enough to require its own space outside of the plotting tutorial.
- [ ] In [the qqplot tutorial](http://mgimond.github.io/ES218/Week05b.html#using-the-base-qqplot), I have students create a `qqplot` data.frame. At some point, I may want to show them how to embed the call to `qqplot` in a piping operation.
- [x] Add a section on `ggplot::coord_trans()` (e.g. `coord_trans(x=scales::boxcox_trans(-0.2))`). Compare its output to that of plotted re-expressed variables. Also, note how it will _transform_ any fitted lines.
- [x] Assign a different variable to the color geom in the ggplot's color section.
- [ ] a section on mosaic plots is needed somewhere under the two-way table rubric (but this may require adding a section on frequency/count tables since the two-way table rubric focuses on continuous variables).
- [x] replace median polish animation with static views
- [x] Boolean: `a=="B" | a == "C"` vs. `a==c("B","C")`



