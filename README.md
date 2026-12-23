# Devicon for LaTeX

Version 0.3.0 · 23 December 2026

`devicon` makes the [Devicon](https://devicon.dev/) font available in pdfLaTeX,
XeLaTeX and LuaLaTeX as `\devicon{<name>}`. The package uses the font and CSS names
from Devicon v2.18.0 at upstream revision
[`32fe1d3`](https://github.com/devicons/devicon/commit/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6).
The glyphs take the current text size and color.

```latex
\documentclass{article}
\usepackage{devicon}
\begin{document}
\devicon[plain]{python} Python \quad \devicon[original]{github} GitHub
\end{document}
```

## Installation and use

`devicon` is available on [CTAN](https://ctan.org/pkg/devicon) and in TeX Live.

### Overleaf (Rolling TeX Live)

1. Open **Settings → TeX Live version** and select **Rolling TeX Live**.
   [Selecting a TeX Live version and compiler](https://docs.overleaf.com/getting-started/recompiling-your-project/selecting-a-tex-live-version-and-latex-compiler)
2. Add `\usepackage{devicon}` to the preamble of your main `.tex` file and
   insert icons such as `\devicon[plain]{python}` in the document body.
3. Click **Recompile**. Under **Settings → Compiler**, use **pdfLaTeX**,
   **XeLaTeX**, or **LuaLaTeX**.

Standard Overleaf updates TeX Live annually, so projects on the standard
release can load `\usepackage{devicon}` directly once that release includes
the package. [Overleaf TeX Live policy](https://docs.overleaf.com/troubleshooting-and-support/tex-live)

### Local installation and usage notes

- On TeX Live, install or update the package with `tlmgr install devicon` (or
  use your distribution's package manager, such as MiKTeX Console).
- The package requires LaTeX dated 2021-06-01 or newer. XeLaTeX and LuaLaTeX
  use `fontspec`. pdfLaTeX uses its PDF output mode and the bundled metrics,
  encodings and map, which the package loads automatically.
- The manual `devicon.pdf` lists all accepted names. The command also accepts
  the full CSS class, such as `\devicon{devicon-python-plain}`, or a variant
  option with the base name, such as `\devicon[plain]{python}`,
  `\devicon[original]{github}`, `\devicon[line]{apache}`,
  `\devicon[plain,wordmark]{python}`, or `\devicon[plain-wordmark]{python}`
  (also `original-wordmark`, `line-wordmark`, and `wordmark`).
- Use `\textcolor{blue}{\devicon[plain]{git}}` with `xcolor` for a single-color
  glyph. Use the font variants listed in the manual.

## Accessible icons

Devicon glyphs use Unicode Private Use Area code points. Icons default to
`artifact` (decorative) so you do not need to pass `artifact` when nearby text
already conveys the meaning. For standalone icons, pass `artifact=false` to
emit built-in PDF `ActualText`, or pass `actualtext` with a custom plain-text
label (which automatically disables `artifact`). Built-in labels include
curated display names for acronyms and symbols such as `C++`, `C#`, `.NET`,
`VS Code`, and `AWS`, falling back to the base icon name with `-` and `_`
replaced by spaces.

```latex
\devicon[original]{github} GitHub
\devicon[artifact=false,plain]{cplusplus}
\devicon[actualtext={GitHub},original]{github}
```

In a document with LaTeX PDF tagging active, meaningful icons use a `Span`
with replacement text and decorative icons are marked as artifacts. In other
PDFs, `accsupp` supplies replacement text and suppresses extraction of
decorative icons. Document-wide accessibility still needs a tagged document
and validation of the finished PDF.
[LaTeX tagging guidance](https://tagging-project.latex-project.org/documentation/usage-instructions)

## Licensing

The LaTeX wrapper, documentation source and build script use the MIT License
in `LICENSE`. Devicon's font, CSS and IcoMoon source retain the upstream MIT
notice in `LICENSE-DEVICON` in built archives. Product names and logos belong
to their respective owners. Follow their brand policies when using the icons.
