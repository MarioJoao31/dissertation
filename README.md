# Dissertation — Secure Development and Testing Tool for MCP Implementations

LaTeX source of the MEI dissertation. The compiled PDF is `main.pdf`.

## Install

You need a TeX distribution that includes `pdflatex`, `bibtex` and `makeglossaries` (which needs Perl).

- **macOS:** `brew install --cask mactex-no-gui` (or the full [MacTeX](https://tug.org/mactex/))
- **Ubuntu/Debian:** `sudo apt install texlive-full`
- **Windows:** [MiKTeX](https://miktex.org/) or [TeX Live](https://tug.org/texlive/), plus [Strawberry Perl](https://strawberryperl.com/) for `makeglossaries`

Check the tools are available:

```sh
pdflatex --version && bibtex --version && makeglossaries --version
```

## Build

```sh
git clone https://github.com/MarioJoao31/dissertation.git
cd dissertation
./build.sh
```

`build.sh` runs `pdflatex` → `bibtex` → `makeglossaries` → `pdflatex` ×2 and removes the auxiliary files on success. If the build fails, check `main.log`.

Diagrams in `images/` that exist only as `.svg` must be exported to `.pdf` before building locally (Overleaf converts them automatically).

### Overleaf

Upload the repository as a zip, set the main document to `main.tex`, and compile with pdfLaTeX.
