# cv

Adam Reeder's CV, written in LaTeX.

- **Read it:** https://areed145.github.io/cv/
- **PDF:** https://areed145.github.io/cv/cv.pdf
- **Projects:** https://areed145.github.io/

Every push to `master` builds `cv.tex` with GitHub Actions and publishes the PDF, with a small viewer page, to GitHub Pages. Pull requests build the PDF too, as a downloadable workflow artifact, without publishing it.

## Build locally

```bash
latexmk -pdf cv.tex
```

The published version has no phone number. To build a copy that includes it, copy `private.example.tex` to `private.tex` and put your number in it. `private.tex` is gitignored, so it never reaches GitHub.
