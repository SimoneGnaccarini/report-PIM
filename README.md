# report-PIM

LaTeX source repository for a scientific report on Polymers of Intrinsic Microporosity (PIMs).

This guide explains how to install LaTeX, clone the repository, compile the report, and use Git on **macOS and Windows**.

## 1. Requirements

- Git and a GitHub account
- A LaTeX distribution: **MacTeX** on macOS, **MiKTeX** on Windows
- `latexmk` (included with MacTeX; available through MiKTeX)
- Optional: Visual Studio Code with the **LaTeX Workshop** extension

## 2. macOS installation (Terminal)

### 2.1 Install Homebrew (if needed)

Check:

```bash
brew --version
```

If not installed:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the installer instructions to add `brew` to your shell PATH, then reopen Terminal. On Apple Silicon, the usual configuration is:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### 2.2 Install Git and MacTeX

```bash
brew install git
brew install --cask mactex
```

MacTeX is a large download and requires several GB of disk space. Restart Terminal after installation.

Verify:

```bash
git --version
pdflatex --version
latexmk -v
```

If `pdflatex` is not found after installation:

```bash
export PATH="/Library/TeX/texbin:$PATH"
echo 'export PATH="/Library/TeX/texbin:$PATH"' >> ~/.zprofile
```

## 3. Windows installation (PowerShell)

Open **PowerShell**. If `winget` is available, install Git and MiKTeX:

```powershell
winget --version
winget install --id Git.Git -e
winget install --id MiKTeX.MiKTeX -e
```

Alternatively, use the official installers:

- [Git for Windows](https://git-scm.com/downloads/win)
- [MiKTeX](https://miktex.org/download)

In MiKTeX Console, enable automatic installation of missing packages (preferably with confirmation), and check for updates. Close and reopen PowerShell after installation.

Verify:

```powershell
git --version
pdflatex --version
latexmk -v
```

**Windows note:** `latexmk` may require a Perl interpreter. If MiKTeX reports that Perl is missing, install [Strawberry Perl](https://strawberryperl.com/) and reopen PowerShell, then retry `latexmk -v`.

## 4. Clone the repository

**macOS Terminal:**

```bash
cd ~/Documents
git clone https://github.com/SimoneGnaccarini/report-PIM.git
cd report-PIM
```

**Windows PowerShell:**

```powershell
cd "$HOME\Documents"
git clone https://github.com/SimoneGnaccarini/report-PIM.git
cd report-PIM
```

If the repository is private, authenticate with an account that has access. If your Windows Documents folder is redirected to OneDrive, choose another local working directory as appropriate.

Verify:

```bash
git status
```

## 5. Compile the report (both systems)

From inside the project folder, find the main source file:

**macOS:**

```bash
ls *.tex
```

**Windows PowerShell:**

```powershell
Get-ChildItem -Filter *.tex
```

Assuming the entry point is `main.tex`, run:

```bash
latexmk -pdf main.tex
```

This runs pdfLaTeX and any needed additional passes for cross-references and supported bibliography workflows. To use other engines if required by the document:

```bash
latexmk -xelatex main.tex
latexmk -lualatex main.tex
```

Open the resulting PDF:

**macOS:**

```bash
open main.pdf
```

**Windows PowerShell:**

```powershell
Start-Process .\main.pdf
```

### Bibliography

For projects configured with BibTeX or `biblatex`/Biber, `latexmk` generally invokes the appropriate tool based on the document and generated dependency files. Ensure `.bib` files are present. If bibliography processing fails, inspect the LaTeX log and check whether the project expects BibTeX or Biber.

### Clean generated files

```bash
latexmk -c
```

This removes most auxiliary files while retaining the PDF. To remove generated PDFs as well:

```bash
latexmk -C
```

## 6. Optional: VS Code and LaTeX Workshop

Install [Visual Studio Code](https://code.visualstudio.com/) and the **LaTeX Workshop** extension (`James-Yu.latex-workshop`). If the `code` command is available in your terminal:

```bash
code --install-extension James-Yu.latex-workshop
code .
```

On macOS, enable the `code` command using the VS Code Command Palette: **Shell Command: Install 'code' command in PATH**. On Windows, reopen PowerShell after installation if `code` is not recognized.

## 7. Git workflow (both systems)

Get the latest changes before editing:

```bash
git pull origin main
```

Review modifications:

```bash
git status
git diff
```

Save and upload your changes:

```bash
git add README.md
git commit -m "Update documentation"
git push origin main
```

For other files, stage the relevant paths, or use `git add .` after reviewing `git status` and confirming no generated PDFs, temporary files, credentials, or sensitive data will be committed.

### Version tags

After committing the desired state, create and publish an annotated tag:

```bash
git tag -a v1.0.0 -m "First stable version"
git push origin v1.0.0
```

**Do not run this again if `v1.0.0` already exists.** For subsequent versions, choose a new tag such as `v1.0.1` or `v1.1.0`.

Inspect tags and history:

```bash
git tag -l
git log --oneline --decorate -10
```

A Git tag identifies a particular commit. A GitHub Release is optional and can be created separately from the repository's **Releases** page.

## 8. Troubleshooting

| Problem | Suggested check |
| --- | --- |
| `pdflatex` not found | Restart the terminal; confirm MacTeX/MiKTeX is installed and its binaries are on PATH. |
| `latexmk` not found | Check the TeX installation and package availability. |
| Perl missing on Windows | Install Strawberry Perl, reopen PowerShell, retry. |
| Missing LaTeX package | Update MiKTeX or TeX Live and install the required package through its package manager. |
| Compilation error | Run `latexmk -pdf -file-line-error -halt-on-error main.tex` and inspect the first error. |
| GitHub authentication error | Confirm access to the repository; use Git Credential Manager or `gh auth login` if GitHub CLI is installed. |
| `main.tex` not found | Locate the actual main `.tex` file and substitute its name. |

## 9. Useful references

- [MacTeX](https://www.tug.org/mactex/)
- [MiKTeX](https://miktex.org/)
- [Git documentation](https://git-scm.com/doc)
- [GitHub documentation](https://docs.github.com/)
- [LaTeX Workshop](https://github.com/James-Yu/LaTeX-Workshop)

## Author

**Simone Gnaccarini**  
University of Bologna

## 10. Troubleshooting Git Push Errors (macOS and Windows)

When attempting to push local commits to GitHub, Git may return the following error:

```text
error: RPC failed; HTTP 401 curl 56 The requested URL returned error: 401
send-pack: unexpected disconnect while reading sideband packet
fatal: the remote end hung up unexpectedly
Everything up-to-date
```

This error may occur even when GitHub authentication is successful and the remote repository is correctly configured.

In our case, the issue was resolved by configuring Git to use HTTP/1.1 and increasing the HTTP POST buffer to 10 MiB.

**Note:** These two settings were applied together, so it was not possible to determine which one was responsible for resolving the issue.

### 10.1 Solution for macOS

Open Terminal or the integrated terminal in Visual Studio Code.

Navigate to the local repository directory:

```bash
cd /path/to/report-PIM
```

**Step 1. Configure Git to use HTTP/1.1:**

```bash
git config --local http.version HTTP/1.1
```

**Step 2. Increase the HTTP POST buffer to 10 MiB:**

```bash
git config --local http.postBuffer 10485760
```

These settings are saved in the local `.git/config` file.

**Step 3. Push the commits to GitHub:**

```bash
git push origin main
```

Alternatively, use the **Sync Changes** button in Visual Studio Code.

### 10.2 Solution for Windows

Open PowerShell or the integrated terminal in Visual Studio Code.

Navigate to the local repository directory:

```powershell
cd "C:\path\to\report-PIM"
```

**Step 1. Configure Git to use HTTP/1.1:**

```powershell
git config --local http.version HTTP/1.1
```

**Step 2. Increase the HTTP POST buffer to 10 MiB:**

```powershell
git config --local http.postBuffer 10485760
```

**Step 3. Push the commits to GitHub:**

```powershell
git push origin main
```

Alternatively, use the **Sync Changes** button in Visual Studio Code.

### 10.3 Verify the Git Configuration

The following commands work on both macOS and Windows.

Check the configured HTTP version:

```bash
git config --get http.version
```

Expected output:

```text
HTTP/1.1
```

Check the HTTP POST buffer:

```bash
git config --get http.postBuffer
```

Expected output:

```text
10485760
```

### 10.4 Verify That the Push Was Successful

After pushing the commits, check the repository status:

```bash
git status
```

A successful synchronization should return:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

To verify that the latest local commit has been uploaded to GitHub, compare:

```bash
git rev-parse HEAD
```

with:

```bash
git ls-remote --heads origin main
```

If both commands return the same commit hash, the latest local commit is present on the remote `main` branch.

### 10.5 Important Notes

- The `--local` option applies the settings only to the current repository.
- These settings remain active for subsequent Git operations, including those performed through Visual Studio Code.
- The commands work on both macOS and Windows.
- The configuration does not modify project files, commits, or Git history.
- These settings address potential HTTP transfer compatibility issues but do not resolve all HTTP 401 errors.
- If Git reports `Could not resolve host: github.com`, check the network connection and DNS configuration before attempting another push.
- If authentication fails, verify your GitHub credentials using GitHub CLI or Git Credential Manager.

To remove the local HTTP settings, run:

```bash
git config --local --unset http.version
git config --local --unset http.postBuffer
```