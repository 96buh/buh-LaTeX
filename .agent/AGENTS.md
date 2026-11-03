# Repository Guidelines

## Project Structure & Module Organization

This repository is a LuaLaTeX note template. `main.tex` is the document entry point and should stay focused on document content and high-level structure. `buh.sty` contains shared package imports, colors, theorem boxes, fonts, and language options such as `\usepackage[lang=en]{buh}` or `\usepackage[lang=zh-TW]{buh}`. `references.bib` stores BibLaTeX references. Local font assets live in `fonts/`, currently including `fonts/BiauKai.ttc`. Build intermediates are written under `temp/`; generated files such as logs, aux files, and SyncTeX output should not be committed.

## Build, Test, and Development Commands

- `latexmk -lualatex -shell-escape -outdir=temp main.tex`: build the PDF with LuaLaTeX. `-shell-escape` is required because `buh.sty` loads `minted`.
- `biber temp/main`: refresh bibliography data when citations or `references.bib` change, then rerun `latexmk`.
- `latexmk -c -outdir=temp main.tex`: remove auxiliary build files from `temp/`.
- `latexindent -w -l=localSettings.yaml main.tex buh.sty`: format TeX and style sources using the repository indentation settings.

## Coding Style & Naming Conventions

Use four-space indentation, matching `localSettings.yaml`. Keep reusable macros, colors, theorem definitions, and package configuration in `buh.sty`; keep prose and document-specific sections in `main.tex`. Prefer descriptive macro names with the existing `buh` prefix for public helpers. For `expl3` internals, follow the current double-underscore module pattern such as `\__buh_setup_zcref:nn`.

## Testing Guidelines

There is no automated test suite. Treat a clean PDF build as the primary validation step. Before submitting changes, run the LuaLaTeX build command and check `temp/main.log` for new warnings or errors. For bibliography edits, verify that `\printbibliography` renders and that cited entries resolve without missing-reference warnings.

## Commit & Pull Request Guidelines

Use concise imperative commit messages, following the existing `Initialize LaTeX short report template` commit; for example, `Update theorem box styling`. Pull requests should describe the visible document or style change, list the build command used, and include screenshots or the generated PDF when layout, typography, or color output changes. Link related issues when available.

## Security & Configuration Tips

Because `minted` requires shell escape, build only trusted TeX sources. Keep machine-specific editor settings out of the repository unless they are needed for reproducible builds. Do not commit large generated artifacts unless they are intentionally maintained as release outputs.

## Agent Working Files

Keep agent plans, findings, and progress notes under `.agent/`; these local working files are ignored. The root `AGENTS.md` links to the tracked `.agent/AGENTS.md` so repository instructions remain discoverable.
