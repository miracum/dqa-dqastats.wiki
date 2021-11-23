# Advanced Configurations

## R package `DIZutils`

Generic functions e.g. for logging purposes or database connections of the packages [`DQAstats`](https://gitlab.miracum.org/miracum-dqa/dqastats) and [`DQAgui`](https://gitlab.miracum.org/miracum-dqa/dqagui) have been outsourced to the R package [`DIZutils`](https://cran.r-project.org/web/packages/DIZutils/index.html) in order to be more easily maintained and integrable into other R packages.

Thus, if developers want to add interfaces for new database types, the basic implementation takes place in `DIZutils` and only the DQA tool specific adoptions are implemented in the downstream packages, such as the logic to call the new database interface in `DQAstats` or the definition of a new Config-Tab for `DQAgui`.

## Configuration of New Datasets

## `DQAgui` Development
