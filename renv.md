renv and quarto and projects
================
ANLY 503 Instructors <br/> (Last edited: Dasgupta)
February 9, 2023

If you create multiple projects but want to use the same R environment
for all of them (e.g., homeworks, labs, project), there is a way.

We have provided a repo called `environment` that stores the R and
Python environment specifications for ANLY 503. We expect you to have
pulled this repo down into your computer.

> I’ll assume this is at `~/environment`, but it could be someplace
> else; please note where you’ve done this.

To access the R environment in `~/environment` from other projects or
folders, what you need is

1.  Have the `renv` package installed in your default R installation
2.  Run the R command `renv::load("~/environment")` as the first thing
    you run (of course, replacing the path with whereever you have the
    `environment` repo)
3.  If you want this as default behavior for your RStudio Project, you
    can
    - Create a `.Rprofile` file in the top folder in your RStudio
      Project

    - Within it, type the command given above, and save it

    - Restart R (`Ctrl/Cmd+Shift+0`).

### Using this with Quarto

For Quarto, we have been using both R and Python for various things. If
you have R code in your Quarto document, you must use the `knitr` engine
rather than the Jupyter engine, so the following only is applicable
where you’re using R somewhere in the file.

To cover both the R and Python environments provided and making sure
both are accessbile in every `.qmd` file that runs on the `knitr`
engine, make the following the first chunk after the YAML metadata in
your document:

```` markdown
```{r}
#| include: false
renv::load("~/environment") # replace with your own path
reticulate::use_condaenv("anly503")
```
````

This ensures that all R and Python chunks in your document read the
proper environments.
