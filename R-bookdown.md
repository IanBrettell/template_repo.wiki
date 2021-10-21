# To create a `bs4_book` (in existing repo)

Create all the template files into the folder `book`:

```r
bookdown::create_bs4_book()
```

Then to render into the `docs` folder, either:

1. Add `output_dir: "../docs"` to `_bookdown.yml` and then `bookdown::render_book("book")`; **OR**
2. When rendering the book, type `bookdown::render_book("book", output_dir = "../docs")`.
