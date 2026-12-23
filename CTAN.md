# Devicon for LaTeX submission details

| Field | Suggested value |
| --- | --- |
| Package | `devicon` |
| Version | `0.3.0` |
| Summary | Devicon for pdfLaTeX, XeLaTeX and LuaLaTeX |
| CTAN directory | `/fonts/devicon` |
| License | MIT |
| Upload archive | `dist/devicon-ctan.zip` |

**Description**

`devicon` brings Devicon v2.18.0 to pdfLaTeX, XeLaTeX and LuaLaTeX.
Use `\devicon[plain]{python}` (or `\devicon{python-plain}`) to insert an icon
at the current text size and color. A PDF catalog lists the available icon
names.

**Announcement**

Version 0.3.0 adds variant options such as `\devicon[plain]{python}` (alongside
`original`, `line`, `wordmark`, `plain-wordmark`, `original-wordmark`, and
`line-wordmark`), makes `artifact` the default for decorative icons, and adds
curated built-in PDF `ActualText` labels for acronyms and symbols (such as
`C++`, `C#`, `.NET`, `VS Code`, and `AWS`) when `artifact=false` is used.
Passing `actualtext={...}` continues to override the label and automatically
disables `artifact`. Documentation has also been updated for installing via
CTAN/TeX Live and Overleaf Rolling TeX Live.

Before uploading, confirm the catalog name, supply the maintainer's public
name and the uploader's contact email, and confirm the copyright credit in
`LICENSE`. Run the build with `--verify-luatex` on a TeX installation with
`luaotfload`. Add the source repository URL if one is available. The upstream
MIT notice travels alongside the original Devicon font and its sources.
Use the Upload link on <https://ctan.org/pkg/devicon> to submit an update.
