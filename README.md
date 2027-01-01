# Data Science Book

My personal book on data science, written in R Markdown and published with bookdown.

[Read the book](https://JanSliacky.github.io/data-science-book/)

## Write a chapter

Add a file such as `03-data-cleaning.Rmd` in the repository root, starting with
`# Data cleaning`. Use `##` for sections and unique names for R code chunks.
For example, name chunks `linear-setup` and `logistic-setup` instead of reusing
`setup` in multiple chapters. Footnote identifiers must also be unique across
the book.

Chapters are discovered automatically: `index.Rmd` comes first, followed by the
remaining `.Rmd` files in filename order. Use zero-padded numeric prefixes to
control the order. Files starting with `_` are excluded.

Put images in `images/` and datasets in `data/`, and use paths relative to the
repository root. Add any R packages your chapters need to `Imports` in
`DESCRIPTION`; GitHub Actions installs these before building the book.

## Build locally

Install R and Pandoc (RStudio includes Pandoc). Open `data-science-book.Rproj`
in RStudio and run:

```r
install.packages(c("bookdown", "knitr", "rmarkdown"))
bookdown::render_book("index.Rmd", output_format = "bookdown::gitbook")
```

Open `_book/index.html` to read the result, or use RStudio's **Build Book**.
Generated output is ignored by Git and published as a GitHub Actions artifact.

## Publish

In the GitHub repository, select **Settings → Pages → Source → GitHub Actions**.
Every push to `main` builds and publishes the book. Pull requests build the book
without deploying it. You can also run **Build and publish book** manually from
the Actions tab. No personal access token is needed by the workflow.

Edit `index.Rmd` for book metadata, `_output.yml` for appearance, and
`_bookdown.yml` for book settings.
