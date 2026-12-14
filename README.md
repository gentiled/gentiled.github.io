# Edit the portfolio

Open gentiled.github.io.Rproj in RStudio. Edit index.qmd for the homepage, about.qmd for the bio, or the relevant Quarto file in work/ for project details.

## Preview

Run quarto preview in the RStudio Terminal. The local preview includes the AI coding study. To review the public version, run quarto render --profile release --output-dir _release-preview.

## Publish after approval

Run quarto render --profile release to build the public portfolio into docs/. Review git status and stage the approved source and generated files by name. Keep the AI coding study and any unpublished material out of the commit. Review git diff --cached before committing and pushing to main.
