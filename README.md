# AI PDF Filler

A small, browser-based tool for turning an HTML document template into a fillable form with a live preview. The included prompt helps create HTML templates from a PDF or image using an AI chat; the editor then fills the template and can print it or save it as a PDF.

## Files

- `AffidavitFiller_Editor.html` — the standalone document editor.
- `Prompt.txt` — instructions for generating compatible HTML templates.

`AffidavitFiller_Analyzer.html` is intentionally excluded from this repository.

## Use

1. Open `AffidavitFiller_Editor.html` in a modern browser.
2. Use the included prompt with an AI chat and your source document to generate a self-contained HTML template. Review the result against the source before using it.
3. Choose the generated HTML file in the editor.
4. Fill the fields, review the preview, and use **Print / PDF** to print or save a PDF.

The editor can also import and export JSON field data. Saved workspace data is kept in the browser's local storage (IndexedDB where available, with a localStorage fallback).

## Privacy and limitations

- The editor processes the selected template in the browser and does not upload it to a server. The separate AI chat used to create a template has its own privacy and data-handling policies.
- Browser-local saved data stays in that browser profile; clear it through the browser if needed.
- This project is experimental and has not been independently audited. Verify every generated template and completed document against the original. It is not legal advice and does not validate legal requirements.
- Keep backups of important work. No license has been added; all rights are reserved by default.
