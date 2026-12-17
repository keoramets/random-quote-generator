# Random Quote Generator

[View live site](https://keoramets.github.io/random-quote-generator/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

A JavaScript exercise that pairs a quotation with its author and any available source information.

[![Random Quote Generator homepage](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/random-quote-generator.jpg)](https://keoramets.github.io/random-quote-generator/)

## Try it

Select **Show another quote** a few times. Compare entries that include a year and citation with entries that only have an author.

## Implementation

[js/script.js](js/script.js) separates random selection from rendering. The quotations are stored alongside the code, so changing the quote requires no network request.

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).
