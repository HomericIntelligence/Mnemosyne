---
name: markdown-report-pdf-headless-browser
description: "Render a Markdown report to PDF with a headless browser and verify the result. Use when a host has Chrome or Chromium but no pandoc or WeasyPrint, the report contains tables, fenced code, or relative local images, or the PDF must be regenerated after Markdown changes."
category: documentation
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - markdown
  - pdf
  - headless-chrome
  - report-rendering
  - print-css
  - verification
---

# Markdown Report to PDF with a Headless Browser

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Render a long Markdown report with tables, fenced code, and local images to PDF, and verify the output. |
| **Outcome** | Operational. A Markdown report with relative figures, tables, and fenced raw-output blocks rendered to a valid 48-page PDF with headless Chrome. |

## When to Use

- A Markdown report needs a PDF deliverable, and the host has Chrome or Chromium but no pandoc, LaTeX, or WeasyPrint.
- The report contains tables, fenced code blocks, and relative local image paths.
- A checked-in PDF must be regenerated after Markdown edits, or page layout must stay readable on a fixed page size.
- A render command succeeds, but page count, embedded figures, or text extraction is not verified.

## Verified Workflow

### Quick Reference

```python
import markdown

body = markdown.markdown(
    text,
    extensions=["tables", "fenced_code", "sane_lists"],
    output_format="html5",
)
```

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"  # or google-chrome/chromium
"$CHROME" --headless=new --disable-gpu \
  --user-data-dir="$PROFILE" --allow-file-access-from-files \
  --virtual-time-budget=12000 --no-pdf-header-footer \
  --print-to-pdf="$PDF" "file:///abs/path/.report.preview.html"
```

### Suggested Approach

1. Check the available renderers first. If pandoc, LaTeX, or WeasyPrint is installed, use the repository's existing workflow. Use headless Chrome when the browser is the available renderer.
2. Convert Markdown with Python-Markdown and enable the `tables`, `fenced_code`, and `sane_lists` extensions. Use `output_format="html5"`. The `fenced_code` extension keeps Markdown headings and syntax inside a fenced raw-output block as code.
3. Write the intermediate HTML beside the Markdown file, or set a `<base href>` to the Markdown directory, so relative paths such as `../assets/figure.png` resolve from `file://`. Delete the intermediate HTML after the render. Do not commit it.
4. Add print CSS for the report shape. Set `@page` size and margins. Use small body, table, and `pre` fonts. Set `white-space: pre-wrap`, `word-break: break-word`, and `overflow-wrap: anywhere` on `pre` so long raw output stays inside the page. Use `max-width: 100%` and `page-break-inside: avoid` on images. Use `page-break-after: avoid` on headings and `display: table-header-group` on `thead`.
5. Keep the browser sandbox when the host permits it. Add `--no-sandbox` only when the host or container cannot start the browser with its sandbox. Use a fresh temporary `--user-data-dir`. Use `--allow-file-access-from-files` for local relative images. Use `--no-pdf-header-footer` to remove the browser date and URL header.
6. Verify the PDF as an artifact, not only as a successful command. Resolve every relative image path before the render. Check the page count and render sample pages to images. If the report has figures, confirm that the pages show them. [pipeline-artifact-embedding-verification](pipeline-artifact-embedding-verification.md) gives format-aware probes for embedded content.
7. Regenerate the PDF after the last Markdown edit. If the Markdown content is final and only the filename changes, rename the PDF with the Markdown file and update path references in the pull request body and any shared copy.

### Verification Commands

```bash
# Page count on macOS. Use pdfinfo on Linux when available.
mdls -name kMDItemNumberOfPages -name kMDItemFSSize report.pdf

# Render pages to PNG for visual or OCR checks.
gs -q -dNOSAFER -sDEVICE=png16m -r60 -o page-%02d.png report.pdf

# Extract text from a trusted local PDF.
gs -dNOSAFER -q -sDEVICE=txtwrite -o report.txt report.pdf
```

Use `-dNOSAFER` only for a trusted local PDF. Do not use `strings` to prove that figures are absent or present. Do not use form-feed characters in Ghostscript `txtwrite` output as the page count. Use the page-count probe or the rendered page count.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 21 pt report title on A4 | Used a 21 pt `h1` in the print CSS. | The title wrapped in the middle of the final term. An 18.5 pt `h1` kept the title on one line. | Check the title line in the rendered pages. Set the `h1` size for the selected page width. |
| Page count from text extraction | Split Ghostscript `txtwrite` output on form-feed characters. | The text stream reported one page for a 48-page PDF. | Use `mdls`, `pdfinfo`, or the rendered page count for the page count. |
| Page count with Ghostscript display mode | Used `gs -q -dNODISPLAY` to read the page count from the PDF. | Ghostscript stopped with `/invalidfileaccess` under its default safety mode. | Use a page-count tool, or use `-dNOSAFER` only for a trusted local file. |

## Results & Parameters

### Configuration

```yaml
markdown:
  library: Python-Markdown
  extensions: [tables, fenced_code, sane_lists]
  output_format: html5
print_css:
  page: A4
  margins: 14mm 13mm 16mm 13mm
  body_font_size: 9.1pt
  body_line_height: 1.38
  h1_font_size: 18.5pt
  table_font_size: 7.5pt
  pre_font_size: 6.25pt
  pre_wrap: pre-wrap
  image_max_width: 100%
  break_rules:
    headings: page-break-after: avoid
    table_header: display: table-header-group
    table_rows: page-break-inside: avoid
    images: page-break-inside: avoid
chrome:
  mode: --headless=new
  local_images: --allow-file-access-from-files
  wait_ms: 12000
  chrome_header_footer: --no-pdf-header-footer
  output: --print-to-pdf=<absolute PDF path>
  user_data_dir: fresh temporary directory
verification:
  image_paths: resolve every relative image path before the render
  page_count: mdls or pdfinfo or rendered page count
  visual_check: render pages to PNG with Ghostscript
```

### Expected Output

- A valid PDF with the requested page size and margins.
- A page count that agrees with the rendered page images.
- Tables that fit the page width, code blocks that wrap, and figures that appear on the pages.
- No intermediate HTML file left in the repository.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Documentation report publication | Long Markdown report with relative PNG figures, tables, and fenced raw-output blocks | 48-page PDF rendered with headless Chrome. Page count verified with `mdls` and page rendering; all referenced image paths resolved. |

## References

- [Python-Markdown fenced code blocks](https://python-markdown.github.io/extensions/fenced_code_blocks/)
- [Python-Markdown tables](https://python-markdown.github.io/extensions/tables/)
- [Chrome headless mode](https://developer.chrome.com/docs/chromium/headless)
- [pipeline-artifact-embedding-verification](pipeline-artifact-embedding-verification.md)
- [generated-artifacts-stale-after-input-change-pinned-regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md)
- [weekly-report-remote-access](weekly-report-remote-access.md)
