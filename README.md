# Professor Barry Quinn

[Complete CV](https://quinfer.github.io/resume/) · [Download PDF](https://quinfer.github.io/resume/index.pdf) · [Biographies](bios.md) · [Personal website](https://www.quinference.com/)

This repository publishes the complete curriculum vitae of Barry Quinn, Professor of Finance and Financial Technology at Ulster University Business School and Director of the Centre for Finance and Responsible Technology.

## Source files

The reviewed publishing copy is maintained from a separate research programme. Changes to roles, publications, awards or qualifications should be reconciled there first. The programme’s local sync previews a list of named files and applies only the reviewed changes. The personal site and other profiles are updated separately.

| Location | Purpose |
|---|---|
| [Full CV](src/index.qmd) | Website and downloadable PDF |
| [Shared sections](sections/README.md) | Contact details, publication lists, experience, service and supervision |
| [Totals](sections/_profile_totals.qmd) | Calculates publication, supervision and project figures from public lists and grant data |
| [Grants](data/Grant_income.csv) and [bibliography](data/bqpubs.bib) | Project values and citation metadata |
| [Academic](src/cv_academic.qmd), [industry](src/cv_industry.qmd) and [grants](src/cv_grants.qmd) | Tailored extracts for local use |
| `assets/` | HTML template, stylesheet and portrait |
| `dist/` | Local build output for comparison with the served files |

## Building locally

Use Python 3, Quarto, R and the tidyverse, knitr, rmarkdown, kableExtra and scales packages. The complete PDF uses Typst. Building tailored PDFs also requires LaTeX.

```sh
python3 scripts/build_cvs.py         # Complete CV in dist/
python3 scripts/build_cvs.py --all   # Include all three tailored extracts
python3 scripts/dev_build.py index   # Quick HTML preview
python3 scripts/deploy_local.py      # Rebuild the complete CV and refresh root copies
```

For a release, check the displayed website, the PDF download, publication counts, project totals and contact links. The public build removes the optional extracts from `dist/`. GitHub Pages publishes the generated files at the root of main. The [release checks](.github/workflows/publish.yml) compare those copies with `dist/` and check for accidental inclusion of private material. A manual run also tests the Quarto build. Review the diff before pushing, as the automated checks run after the files are public.

Contact [Barry Quinn](mailto:b.quinn1@ulster.ac.uk) · [ORCID](https://orcid.org/0000-0002-8637-9060) · [GitHub](https://github.com/quinfer)
