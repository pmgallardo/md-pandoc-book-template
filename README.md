<!--
SPDX-FileCopyrightText: 2026 Pablo Gallardo <pmgallardo@usal.es>

SPDX-License-Identifier: CC0-1.0
-->

# Book Template in Markdown + Pandoc

This repo offers a template for writing a book in Markdown and building it with Pandoc.

It includes the main features of a technical book:

- Cover
- Table of contents
- Cross-chapter references
- Index

You may change this text with your own notes.

## License

This template is licensed under CC0-1.0.

The project licenses were set using the [`reuse`](https://reuse.software/) tool.

Check the licenses used on [`REUSE.toml`](REUSE.toml) file and the rest of files.

Also check the license info

## Writing instructions

Create the chapter files within the [`chapters`](chapters/) folder.

You can use the existing chapter files as templates.

Update the [`chapters.txt`](chapters.txt) with the list of existing files within chapters.

## Configuration instructions

Check the [`metadata.yaml`](metadata.yaml) file to the configuration.

Some examples of configurable options:

- `lang`: language to be used on automatic fields (e.g. table of contents, index).
- `numbersections`: set numbered headings.

## Build instructions

You can find the intructions to generate a PDF file below.

### Unix-like (macOS, Linux)

Requirements:

- pandoc
- latexmk

Build PDF from a terminal:

```shell
pandoc --metadata-file=metadata.yaml $(cat chapters.txt) \
  --file-scope \
  --toc   --toc-depth=2 \
  --pdf-engine=latexmk \
  -o book.pdf
```

### Windows (PowerShell)

Recommended requirements:

- pandoc
- TeX Live (recommended) with latexmk

Alternative requirements:

- pandoc
- MiKTeX
- Perl (e.g. Strawberry Perl), required for latexmk

Build PDF from PowerShell:

```powershell
pandoc --metadata-file=metadata.yaml --toc --toc-depth=2 --pdf-engine=latexmk `
  @(Get-Content .\chapters.txt) `
  -o book.pdf
```
