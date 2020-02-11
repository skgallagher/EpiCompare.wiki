With the "recent" overall of `tidyr`, this project attempts to provide a package that allows the user not to have updated `tidyr` <= 0.8.3 to `tidyr` >= 1.0. This will naturally be phased out over time (as fewer users have `tidyr` <= 0.8.3, this wiki attempts to document tools to help deal with this situation.

1. First, your code needs to deal with different version of the package. Rstudio has document on how to do so [here](https://principles.tidyverse.org/changes-multivers.html). They present the idea of a function `dependency_has_new_interface()` which returns a boolean value if the package is the new version or the old version. Our function to do this is: `tidyr_new_interface()` as is defined in the `R/zzz.R` file. We use this in functions when we use new syntax from `tidyr`, for example see `agent_to_agg()` in file `...R`. 

2. How do we integrate this into Travis CI + codecov? 
As you're going to load 2 different versions of a package, you need to make sure it not override the earlier version of the package (which also means caching is out - making your Travis builds take much longer). More importantly, a lot of installs intrinsically update any package you don't have the latest version of, so for packages like those seen below you'll need to state `upgrade = 'never'` as a parameter: 
```{r}
devtools::install_github("package_location", upgrade = "never")
devtools::install_deps(dep = T, upgrade = "never")
```

3. Order of Travis CI: Refer to Travis CI [documentation](https://docs.travis-ci.com/user/languages/r/) for additional information. Also, it's very useful to look at [Customizing the Travis build steps](https://docs.travis-ci.com/user/languages/r/#customizing-the-travis-build-steps) section 
```{yaml}
install <= script
```
Additionally, you can define sections 
```
before_install, after_install
before_script, after script,
after_success
```

4. Codecov 
- "merging data"


cache-ing:
https://docs.travis-ci.com/user/caching/ ("before_cache" phase"

