# To create a `bs4_book` (in existing repo)

Create all the template files in the root of your repo:

```r
bookdown::create_bs4_book()
```

The to render into the `docs` folder, either:

1. Add `output_dir: "docs"` to `_bookdown.yml`; or
2. When rendering the book, type `bookdown::render_book(output_dir = "docs")`.

You can't have the book files in the `docs` folder, because it will just create another `docs` folder within it. 

