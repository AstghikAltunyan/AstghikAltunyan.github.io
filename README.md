# astghikaltunyan.github.io

Personal academic website of Astghik Altunyan, PhD candidate in Cognitive Science at Cornell University.

Live at **https://astghikaltunyan.github.io**

## Where things live

| What | File |
| --- | --- |
| About / home page | `_pages/about.md` |
| Publications page | `_pages/publications.md` (entries in `_bibliography/papers.bib`) |
| Teaching | `_pages/teaching.md` |
| Resources | `_pages/resources.md` |
| Social links | `_data/socials.yml` |
| Site settings | `_config.yml` |
| Profile photo, CV | `assets/img/prof_pic.jpg`, `assets/pdf/cv.pdf` |

## Publishing

Every push to `main` that touches site content is built and deployed by `.github/workflows/deploy.yml` to the `gh-pages` branch.

To preview locally (Ruby 3.3 and ImageMagick required):

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) starter (MIT license, see `LICENSE`).
