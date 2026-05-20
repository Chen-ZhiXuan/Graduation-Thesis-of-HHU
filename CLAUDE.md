# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A LaTeX thesis template for Hohai University (河海大学) undergraduate thesis, adapted from [caowenhan/hhuthesis](https://github.com/caowenhan/hhuthesis). The original project targets graduate/PhD theses; this fork modifies it for bachelor's thesis format requirements.

## Build Commands

Build the thesis PDF:
```bash
latexmk hhuthesis-example
```

Clean auxiliary files:
```bash
latexmk -c
```

Full clean (including PDF):
```bash
latexmk -C
```

## Project Structure

- **`hhu-thesis-bachelor.cls`** — Main document class file. Modify this to change formatting, layout, or style.
- **`hhuthesis-example.tex`** — Entry point / main file. Set your thesis metadata (title, author, advisor, etc.) here, and include all chapter and bibliography files here.
- **`latexmkrc`** — Build configuration (XeLaTeX, BibTeX, shell-escape).
- **`chapters/`** — Write thesis content here as separate `.tex` files per chapter.
  - `abstract.tex` — Chinese and English abstracts
  - `acknowledgement.tex` — Acknowledgments
  - `denotation.tex` — Symbol/notation table (optional)
- **`reference/`** — BibTeX `.bib` files for references.
- **`figures/`** — Image files for the thesis.
- **`hhuthesis-numeric.bst`** — Bibliography style file.

## Key Workflow

1. Edit metadata in `hhuthesis-example.tex` (student number, title, name, advisor, etc.)
2. Write thesis content in `chapters/*.tex`
3. Add references in `reference/*.bib`
4. Include all chapter and bib files in `hhuthesis-example.tex`
5. Modify formatting/styling in `hhu-thesis-bachelor.cls` if needed
6. Build with `latexmk hhuthesis-example`

## Important Notes

- The class file `hhu-thesis-bachelor.cls` requires `hhuname.png` in the same directory as the main `.tex` file.
- Thesis compilation uses XeLaTeX. Verify you have TeX Live installed.
- The template uses the `\studentnumber{}`, `\grade{}`, `\reviewer{}` commands for undergraduate-specific metadata not present in the original hhuthesis.
