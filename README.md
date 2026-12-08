# seandemarco.github.io

Source for the personal academic website of Sean De Marco, PhD researcher in scientific machine learning at Imperial College London: <https://seandemarco.github.io>

Built with Jekyll on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT licence, see `LICENSE`).

## Structure

- `_config.yml`: site settings, author sidebar, SEO and social links
- `_pages/about.md`: home page
- `_pages/cv.md`: CV
- `_data/navigation.yml`: top menu
- `images/`, `files/`: images and downloadable files

## Adding a section (publications, talks, teaching, portfolio, blog)

1. Add entries to the matching collection folder (`_publications/`, `_talks/`, `_teaching/`, `_portfolio/`, `_posts/`). See the [template's examples](https://github.com/academicpages/academicpages.github.io) for the front matter.
2. Remove `published: false` from the listing page in `_pages/` (e.g. `publications.html`).
3. Uncomment the section in `_data/navigation.yml`.

## Running locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Then open <http://localhost:4000>.
