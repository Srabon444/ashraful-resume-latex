<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo-light.svg" alt="Resume in LaTeX" width="446">
  </picture>
</p>

<p align="center"><b>My resume, built from source as a LaTeX PDF and a Word document.</b></p>

<p align="center">
  <img alt="LaTeX two pages" src="https://img.shields.io/badge/LaTeX-two%20pages-008080?style=flat-square&logo=latex&logoColor=white">
  <img alt="Word .docx" src="https://img.shields.io/badge/Word-.docx-2B579A?style=flat-square">
  <img alt="builds in Docker" src="https://img.shields.io/badge/builds%20in-Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Node docx" src="https://img.shields.io/badge/Node-docx-339933?style=flat-square&logo=nodedotjs&logoColor=white">
</p>

<p align="center">
  <a href="#build-the-latex-version">Build the LaTeX version</a> ·
  <a href="#build-the-word-version">Build the Word version</a>
</p>

My resume in two formats, both built from source in this repo.

| Format | Source | Output |
|---|---|---|
| LaTeX (one column, two pages) | `resume.tex` | `Ashraful_Islam_Resume.pdf` |
| Word | `scripts/build-docx.js` | `word/Ashraful_Islam_Resume.docx` and `word/Ashraful_Islam_Resume.pdf` |

The PDFs and the `.docx` are build outputs and are not committed.

## Build the LaTeX version

No local TeX install needed; it compiles in Docker. Build the image once, then compile:

```sh
docker build -t latex .
npm run latex
```

This writes `Ashraful_Islam_Resume.pdf` in the repo root.

## Build the Word version

Needs Node.js and LibreOffice. The body font is Carlito (`sudo apt install fonts-crosextra-carlito`); without it LibreOffice falls back to another font.

```sh
npm install
npm run docx
```

This writes `Ashraful_Islam_Resume.docx` and its PDF into `word/`.
