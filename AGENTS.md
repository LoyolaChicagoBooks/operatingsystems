# Working on Operating Systems

This file applies to the entire book repository. Read [README.md](README.md)
for setup and [the contribution guidelines](source/code-of-conduct.rst) for
editorial expectations. Keep these instructions portable across machines.

## Start or resume work

- Work from the repository root. Inspect `git status -sb`, `git log -5 --oneline`,
  and `git submodule status --recursive`. Check local edits before changing
  anything. The default branch is `main`.
- On a fresh machine, use the recursive clone in the README. For an existing
  checkout, fetch tags with `git fetch origin --tags` when syncing. If asked
  to update a clean local main, use `git pull --ff-only origin main`.
  Check for edits inside submodules before running
  `git submodule update --init --recursive`.
- Use a machine-local virtual environment. Create it with
  `python3 -m venv .venv`, activate with `. .venv/bin/activate`, and install
  `python -m pip install -r requirements.txt`. See the README for TeX setup.
- Never assume a previous chat, local backup branch, absolute path, or
  generated build is available. Check the current files and workflow.
  When handing off, summarize changes, tests, remaining issues, and whether
  work is committed and pushed. Unpushed changes stay on the current machine.

## Edit the book

- George K. Thiruvathukal is the author and copyright holder. Preserve his
  first-person voice where used. Acknowledge contributions in
  `source/contributors.rst`. Co-authorship requires mutual agreement.
  Do not add AI author credits or AI co-author trailers to commits.
- Teach the concept through a concrete system call, data structure, or
  observable program behavior. Explain what students should try and why it
  works. Distinguish portable behavior from Linux or macOS specifics and
  avoid promising a particular scheduling order.
- Chapters live in `source/*.rst`. Follow nearby heading, index, and
  cross-reference conventions. Add new chapters to the toctree in
  `source/index.rst` and update the chapter guide in `source/meta.rst`.
  Keep chapter-specific figures and code in the matching chapter directory.
- Prefer `.. literalinclude::` for substantial listings. Resolve paths relative
  to the chapter. Check any line ranges against the included file. The three
  repositories under `examples/` are pinned submodules. Do not silently
  advance their revisions. If examples change, make the companion commit
  available upstream before publishing the book's updated submodule pointer.

## Verify changes

- For book edits, run `make html`, inspect warnings, and review affected
  pages in `build/html/`. Check links, images, included code, and navigation.
- For changes affecting print, shared content, or Sphinx configuration,
  run `make latexpdf` and inspect `build/latex/OperatingSystems.pdf`.
  Check tables, long code lines, and page breaks. Generating LaTeX alone
  does not verify the PDF. Report any build you could not run.
- For README or tooling edits, test affected commands and links. Before
  committing, review `git diff --check`, `git diff --cached`, and
  `git status --short`. Stage intended paths explicitly. Keep generated
  `build/`, virtual environments, IDE settings, and demo output out of Git.

## Publish when requested

- Check `.github/workflows/main.yml` before changing automation. Preserve
  independent HTML and PDF builds. Pages deploys directly from Actions for
  `main` at https://os.cs.luc.edu/. Keep the custom domain and HTTPS intact.
- `source/conf.py` derives the version from Git. Never hard-code a release
  number in the book. Compare `git describe --tags --first-parent --abbrev=0 --match 'v[0-9]*'`
  with the homepage and PDF title page on a normal branch build.
- For an authorized release, check existing remote tags and use the agreed
  unused `vYYYY.N` tag on the intended commit. Start at 1 each year.
  Push only the intended tag. Verify the GitHub release, downloaded
  `OperatingSystems.pdf` title page, and live HTML after the Pages refresh.
  Do not move published tags or rewrite history without explicit approval.
