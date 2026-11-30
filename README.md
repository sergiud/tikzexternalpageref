<!--
SPDX-FileCopyrightText: 2020, 2026 Sergiu Deitsch
SPDX-License-Identifier: LPPL-1.3c+
-->

# TikZ `pageref` library

This repository provides a TikZ library that adds support for `\pageref` in
externalized TikZ figures.

## Motivation

TikZ is a library for drawing figures directly in LaTeX which can also
externalize them. Externalization of figures reduces the compilation time of
later runs of the main document.

While TikZ allows referring to labels created in externalized pictures, the
label support is limited. Specifically, referring to page numbers using the
`\pageref` command does not work out of the box. The typeset page number is not
the page where the picture lands. Since LaTeX 2025-06-01, it is the page where
the source of the picture stands, and before, the page where the reference
stands. `\pageref` support is, however, essential for usage of packages
such as `varioref`.

[PGF/TikZ issue #371](https://github.com/pgf-tikz/pgf/issues/371), submitted in
November 2015, describes the problem and remains open more than a decade later.
This library patches PGF/TikZ to add the missing `\pageref` support.

This library defers the labels of externalized pictures until the page is
shipped out and replaces only their page numbers, so that they refer to the
page the picture lands on. Everything else about the labels stays as TikZ
writes it. It runs entirely in TeX and needs neither external programs nor
`-shell-escape`.

## Getting Started

Usage is straightforward: simply load the library in your preamble:

```tex
\usetikzlibrary{pageref}
```

The library requires LaTeX and the TikZ `external` library, and works with
pdfTeX, LuaTeX and XeTeX. Plain TeX and ConTeXt have no LaTeX labels to
correct, and TikZ copies the labels of externalized pictures only under LaTeX.
The library does not require `-shell-escape` itself, but TikZ needs it to
externalize pictures in its default mode, unlike in the mode `list and make`.

## Building

[l3build](https://ctan.org/pkg/l3build) generates the library, builds the
manual and runs the regression tests in `testfiles/`:

```sh
l3build unpack
l3build doc
l3build check
```

## License

The library is distributed under the [LaTeX Project Public License
1.3c](https://ctan.org/license/lppl1.3c) or later.
