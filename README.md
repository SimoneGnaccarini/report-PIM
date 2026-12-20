# report-PIM

LaTeX project for the preparation and version control of a scientific report on Polymers of Intrinsic Microporosity (PIMs).

This repository contains the LaTeX source files required to compile the report locally.

## 1. Prerequisites

This guide explains how to install and configure LaTeX on macOS using the Terminal.

The required tools are:

- Git: for version control and repository management.
- Homebrew: for installing software on macOS.
- MacTeX: a complete LaTeX distribution for macOS.
- Visual Studio Code (optional): for editing LaTeX documents.

## 2. Install Homebrew

Homebrew is a package manager for macOS.

Check whether Homebrew is already installed:

```bash
brew --version
```

If the command is not recognized, install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, configure Homebrew in your shell if required.

For Apple Silicon Macs (M1, M2, M3, etc.):

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verify the installation:

```bash
brew --version
```

## 3. Install Git

Check whether Git is installed:

```bash
git --version
```

If Git is not installed, run:

```bash
brew install git
```

Verify:

```bash
git --version
```

## 4. Install LaTeX

MacTeX is a complete LaTeX distribution for macOS.

It includes:

- pdfLaTeX
- XeLaTeX
- LuaLaTeX
- BibTeX
- Biber
- TeX Live packages
- LaTeX utilities

Install MacTeX using Homebrew:

```bash
brew install --cask mactex
```

**Note:** MacTeX is a large installation and requires several gigabytes of disk space.

After installation, close and reopen the Terminal.

Verify that LaTeX is available:

```bash
pdflatex --version
```

Check the LaTeX installation directory:

```bash
which pdflatex
```

If the command is not found, add the TeX binaries to your PATH:

```bash
export PATH="/Library/TeX/texbin:$PATH"
```

To make this configuration permanent:

```bash
echo 'export PATH="/Library/TeX/texbin:$PATH"' >> ~/.zprofile
```

Restart the Terminal and verify again:

```bash
pdflatex --version
```

## 5. Install latexmk

`latexmk` automates the LaTeX compilation process.

It can automatically run LaTeX multiple times and process bibliographies when required.

Check whether it is installed:

```bash
latexmk -v
```

MacTeX normally includes `latexmk`.

If the command is available, no additional installation is required.

## 6. Clone the GitHub repository

Open the Terminal.

Navigate to the directory where you want to store the project:

```bash
cd ~/Documents
```

Clone the repository:

```bash
git clone https://github.com/SimoneGnaccarini/report-PIM.git
```

Enter the project directory:

```bash
cd report-PIM
```

Check the repository status:

```bash
git status
```

**Note:** If the repository is private, GitHub authentication and appropriate access permissions are required.

## 7. Compile the LaTeX document

Identify the main LaTeX file:

```bash
ls *.tex
```

Assuming the main docume*t is named `main.tex`, compile it *sing:

```bash
pdflatex main.tex
`*`

For documents containing refere*ces and cross-references, it may b* necessary to compile multiple tim*s.

The recommended method is to u*e `latexmk`:

```bash
latexmk -pdf*main.tex
```

This automatically p*rforms the necessary compilation s*eps.

The resulting PDF will be:

*``text
main.pdf
```

To open the g*nerated PDF on macOS:

```bash
ope* main.pdf
```

### Alternative com*ilation engines

For XeLaTeX:

```*ash
latexmk -xelatex main.tex
```
*For LuaLaTeX:

```bash
latexmk -lu*latex main.tex
```

The correct en*ine depends on the packages and co*figuration used by the document.

*# 8. Bibliography management

If t*e document uses BibTeX or Biber, `*atexmk` can automatically manage b*bliography compilation.

For a sta*dard pdfLaTeX workflow:

```bash
l*texmk -pdf main.tex
```

For manua* compilation using BibTeX:

```bas*
pdflatex main.tex
bibtex main
pdf*atex main.tex
pdflatex main.tex
``*

For projects using `biblatex` wi*h the Biber backend:

```bash
pdfl*tex main.tex
biber main
pdflatex m*in.tex
pdflatex main.tex
```

Make*sure the bibliography file (for ex*mple, `references.bib`) is present*in the repository.

## 9. Clean au*iliary files

LaTeX generates temp*rary files during compilation.

To*remove auxiliary files while prese*ving the PDF:

```bash
latexmk -c
*``

To remove auxiliary files and *enerated PDFs:

```bash
latexmk -C*```

Use the second command carefu*ly, as it removes generated output*files.

## 10. Install Visual Stud*o Code (optional)

Visual Studio C*de can be used as a LaTeX editor.
*Install it using Homebrew:

```bas*
brew install --cask visual-studio*code
```

Open the project in VS C*de:

```bash
code .
```

If the `c*de` command is unavailable, open V* Code and use the Command Palette *o select:

`Shell Command: Install*'code' command in PATH`

### Recom*ended extension

Install the LaTeX*Workshop extension:

```bash
code *-install-extension James-Yu.latex-*orkshop
```

LaTeX Workshop provid*s:

- Syntax highlighting
- Automa*ic compilation
- PDF preview
- Err*r detection
- LaTeX autocompletion*- Forward and inverse search

## 1*. Update the local repository

To *ownload the latest changes from Gi*Hub:

```bash
git pull origin main*```

Check the current status:

``*bash
git status
```

## 12. Save a*d upload modifications*
After modifying the LaTeX source *iles, check the changes:

```bash
*it status
```

Stage the modified *iles:

```bash
git add .
```

Crea*e a commit:

```bash
git commit -m*"Updated LaTeX report"
```

Upload*the changes to GitHub:

```bash
gi* push origin main
```

## 13. Vers*on management

Git tags can be use* to identify specific versions of *he report.

Create a version*tag:

```bash
git tag -a v1.0.0 -m*"First version of the report"
```
*Upload the tag:

```bash
git push *rigin v1.0.0
```

List available v*rsions:

```bash
git tag
```

View*the commit history:

```bash
git l*g --oneline --decorate --graph --a*l
```

## 14. Troubleshooting

###*pdflatex: command not found

Check*whether MacTeX is installed:

```b*sh
ls /Library/TeX/texbin
```

If *he directory exists, configure the*PATH:

```bash
export PATH="/Libra*y/TeX/texbin:$PATH"
```

### Missi*g LaTeX packages

MacTeX includes *ost commonly used LaTeX packages.
*If a package is missing, first upd*te*the TeX Live package manager:

```*ash
sudo tlmgr update --self
```

*hen install the missing package:

*``bash
sudo tlmgr install PACKAGE_*AME
```

Replace `PACKAGE_NAME` wi*h the required TeX Live package na*e.

### Compilation errors

Run:

*``bash
latexmk -pdf -file-line-err*r -halt-on-error main.tex
```

Thi* provides more detailed error mess*ges.

### Git authentication error*

If GitHub authentication is requ*red, GitHub CLI can be used:

```b*sh
gh auth login
```

If GitHub CL* is not installed:

```bash
brew i*stall gh
```

## 15. Useful comman*s

| Command | Description |
|----*----|-------------|
| `git status`*| Check repository status |
| `git*pull origin main` | Download the l*test changes |
| `git add .` | Sta*e modifications |
| `git commit -m*"message"` | Create a commit |
| `*it push origin main` | Upload comm*ts |
| `git tag` | List available *ersions |
| `pdflatex main.tex` | *ompile using pdfLaTeX |
| `latexmk*-pdf main.tex` | Automatically com*ile the document |
| `latexmk -c` * Remove auxiliary files |
| `open *ain.pdf` | Open the generated PDF *
| `code .` | Open the project in *S Code |

## Author

**Simone Gnac*arini**

University of Bologna

Ph* Research Project