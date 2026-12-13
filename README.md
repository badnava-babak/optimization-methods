# Optimization Methods and Their Applications

Course website: lecture notes, slides, worked Jupyter notebooks, and problem sets for all 16
chapters, from convex modeling and duality through large-scale, stochastic, discrete, and robust
optimization.

**Live site:** https://badnava-babak.github.io/optimization-methods/

## How it's built

The LaTeX course sources, kept in a separate private repo, are the single source of truth.
`scripts/build_site.py` generates every page here from them:

| Source (course repo) | Site page |
|---|---|
| `notes/body.tex` | `chapters/<slug>/notes.qmd`: pandoc plus a Lua filter; numbering matches the PDF book exactly, and cross-references link across chapters |
| `assignments/problems.tex` | `chapters/<slug>/problems.qmd` (solutions are stripped before conversion) |
| `README.md` | `chapters/<slug>/index.qmd` (chapter overview) |
| `examples/*.ipynb` | rendered from saved outputs, with an "Open in Colab" badge |
| notes, slides, pset | `chapters/<slug>/pdf/`; the complete book is in `pdf/all-notes.pdf` |
| `syllabus/`, `projects/` | `syllabus/*.qmd`, `projects/*.qmd` |

```bash
python3 scripts/build_site.py ../courses/optimization-methods   # regenerate everything
quarto render && python3 scripts/check_site.py                       # build + link/solution checks
quarto publish gh-pages                                              # deploy
```

Course-specific settings (repo, title, semester split, Colab installs, companion-course link)
live in `site.yml`; the scripts are shared with the sister course site and kept identical.

Options: `--chapters 3,5` (only those chapters), `--no-pdf`, `--no-book`. Requires
[Quarto](https://quarto.org) (it bundles pandoc), `latexmk`, and Python with PyYAML.

## License

[CC BY-NC-SA 4.0](LICENSE)
