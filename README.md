# Adem Limani — personal website

Built with [Quarto](https://quarto.org). Published free on GitHub Pages at
https://ademlimani.github.io

## Files

| File | What it is |
|---|---|
| `index.qmd` | Home page (bio, research, contact) |
| `publications.qmd` | Publications |
| `teaching.qmd` | Teaching and supervision |
| `notes.qmd` | The Notes (blog) index — lists everything in `notes/` |
| `notes/<name>/index.qmd` | One folder per note |
| `files/` | Photo, CV, PDFs |
| `_quarto.yml` | Site settings and menu |
| `styles.scss` | Colours and fonts |

## Writing a new note

1. Copy `notes/welcome/` to e.g. `notes/2026-11-a-remark-on-bloch-functions/`.
2. Edit `index.qmd`: change title, date, description; remove `draft: true`.
3. Write in Markdown with ordinary LaTeX (`$...$`, `$$...$$`).
4. Commit and push (or edit directly on github.com). The site rebuilds itself in ~1 minute.

## Previewing on your own computer (optional)

Install Quarto from https://quarto.org/docs/get-started/ then run `quarto preview` in this folder.
