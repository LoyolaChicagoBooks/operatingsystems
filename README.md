# Operating Systems

**George K. Thiruvathukal** · Loyola University Chicago

[Read online](https://os.cs.luc.edu/) · [Download the latest PDF](https://github.com/LoyolaChicagoBooks/operatingsystems/releases/latest/download/OperatingSystems.pdf) · [Browse the companion code](https://github.com/SoftwareSystemsLaboratory/systems-code-examples)

*Operating Systems* is a free, open source textbook for students and instructors
studying operating systems and systems programming. The chapters pair concepts
with programs you can compile, run, and change. Most examples use C so you can
see how pointers, memory layout, file descriptors, and system calls affect
what a program does.

## What you'll learn

The book begins with a history of operating systems and a review of computer
architecture and discrete mathematics. The remaining chapters follow a few
questions that arise when programs share a machine.

- **Processes and scheduling.** How does a shell start a program? How does the
  kernel decide which runnable process gets the CPU next?
- **Files and I/O.** How do programs use file descriptors to open, read,
  write, and redirect data?
- **Concurrency and communication.** How can processes exchange data and
  coordinate access to shared resources? Explore mutual exclusion, deadlock,
  and interprocess communication.
- **Memory management.** Follow an address through virtual memory and page
  tables, then look inside a process at stacks, heaps, and allocation.
- **Storage and filesystems.** Connect disks, flash, scheduling, and RAID to
  the structures that represent files, directories, metadata, and free space.

See [About the Book](https://os.cs.luc.edu/meta.html) for the teaching
approach and a chapter-by-chapter guide.

## Get the book and companion code

Clone the repository with its Git submodules. Sphinx reads source files
directly from these checkouts when it builds the book. A ZIP download of
the book repository alone omits the example source.

```sh
git clone --recurse-submodules https://github.com/LoyolaChicagoBooks/operatingsystems.git
cd operatingsystems
```

If you already have a clone, run `git submodule update --init --recursive`
from the repository root. This checks out the revisions the book references.

| Companion repository | Local directory |
| --- | --- |
| [C and C++ systems examples](https://github.com/SoftwareSystemsLaboratory/systems-code-examples) | `examples/systems-code-examples/` |
| [Java concurrency examples](https://github.com/LoyolaChicagoCode/hpjpc-source-java) | `examples/hpjpc/` |
| [Java multicast example](https://github.com/gkthiruvathukal/multicast-java) | `examples/multicast-java/` |

### Try the process example

With a C compiler installed, run these commands from the repository root.
The program writes a file named `test_file`, so run it in a temporary directory.

```sh
demo_dir=$(mktemp -d)
cc examples/systems-code-examples/fork/main.c -o "$demo_dir/fork-demo"
(cd "$demo_dir" && ./fork-demo)
```

Both processes start with `SomeValue` set to 100. The child changes its copy
to 200. Why does the parent still print 100? Compare your output with the
[Processes chapter](https://os.cs.luc.edu/processes.html). The order of the
messages can vary. Compiling the examples is optional for building the book.

## Build locally on macOS or Linux

Use Git, Make, and Python 3.11 or newer. The automated build uses Python 3.11.
For PDF output, also install a full TeX distribution with `pdflatex` and
`latexmk`. The HTML build needs no TeX installation.

- **macOS** — Install Apple's command line tools with `xcode-select --install`.
  Install Python 3.11 or newer, for example with `brew install python`.
  For PDF output, install [MacTeX](https://tug.org/mactex/) and reopen your
  terminal so it can find the TeX commands.
- **Debian or Ubuntu** — Run
  `sudo apt install git build-essential python3 python3-venv python3-pip`.
  Check `python3 --version` before continuing. For PDF output, also run
  `sudo apt install texlive-full latexmk`. The full TeX installation is large.

### Set up Python

From the repository root, create a virtual environment and install the pinned
versions of Sphinx and the Sphinx Book Theme.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
```

In a new terminal, reactivate the environment with `. .venv/bin/activate`.

### Build and preview HTML

```sh
make html
python -m http.server 8000 --bind 127.0.0.1 --directory build/html
```

Open [localhost:8000](http://127.0.0.1:8000/) or open `build/html/index.html`
directly. Press Ctrl+C to stop the server. Run `make html` again after edits
and refresh the browser.

### Build the PDF

```sh
make latexpdf
```

Sphinx generates LaTeX in `build/latex/`, then Make runs the TeX tools to
compile **`build/latex/OperatingSystems.pdf`**. To inspect the intermediate
files or isolate a compilation problem, run the two stages separately.

```sh
make latex
make -C build/latex all-pdf
```

If TeX reports `TeX capacity exceeded` at `\sphinxmidrule`, see the
[Sphinx table issue](https://github.com/sphinx-doc/sphinx/issues/14465).
The release workflow uses TeX Live 2025 to avoid this incompatibility.

## How publishing works

[GitHub Actions](.github/workflows/main.yml) builds HTML and PDF independently
on pushes to `main`. GitHub Pages deploys the HTML artifact to
[os.cs.luc.edu](https://os.cs.luc.edu/). The PDF on the releases page changes
only when a release is published.

Release tags use `vYYYY.N`, where `N` counts releases within the year.
A tag push builds the PDF for that tag, attaches it to the GitHub release,
and triggers a website refresh from `main`. Between releases the website can
contain newer edits than the downloadable PDF. Local builds use the nearest
version tag on the branch's first-parent history. If the version reads
`development`, check that your clone has the history and tags.

## Contributing

Start with the [contribution guidelines](source/code-of-conduct.rst) and
[acknowledgments](source/contributors.rst). Chapters are written in
reStructuredText under [source/](source/). The [table of contents](source/index.rst)
sets their order. Please check the rendered output and include only source
changes in your pull request. Report problems in the
[issue tracker](https://github.com/LoyolaChicagoBooks/operatingsystems/issues).
