[![Report Card](https://goreportcard.com/badge/github.com/durandj/git-ignore)](https://goreportcard.com/report/github.com/durandj/git-ignore)

# git-ignore

A CLI tool for Git to generate `.gitignore` files for your repository.

One common issue when setting up a new Git repository is that at some
point you need to create a `.gitignore` file to make sure that certain
files aren't ever commited. For example, some generated files (`.o`)
or editor specific files (`.swp`/`.swo`). Writing these files isn't
hard but tends to be error prone (did you forget to include a specific
file? Do you know all the files you need to exclude?). Now there are
some solutions to help with this such as
[gitignore.io](https://gitignore.io) or the
[gitignore project](https://github.com/github/gitignore) but both
options have their own problems. gitignore.io requires you to
copy/paste around the file contents that you need and doesn't support
a ton of different services/languages. The gitignore repository does
support a lot of things you might want to ignore but its annoying to
use since you have to dig through all the files to find what you need.
This project works to solve all of those problems by providing a
simple CLI command that can generate a file with a single line.

## Usage

After installing, run `git ignore update` to download the
[GitHub templates](https://github.com/github/gitignore) before your first
`list` or `generate`. Both commands then work offline. Run `update` again
when you want to refresh the templates.

```sh
git ignore update
git ignore list
git ignore generate C C++
```

Use the exact names from `list`, including capitalization. The last command
prints the combined rules for C and C++ so you can review them.

To create a new `.gitignore` in a POSIX shell, capture the output first.
This keeps error messages out of the file if generation fails. The
`set -C` in the subshell prevents overwriting an existing file.

```sh
rules=$(git ignore generate C C++) &&
  (set -C; printf '%s\n' "$rules" > .gitignore)
```

If you already have a `.gitignore`, copy the rules you need from the preview.

## Install

Download the archive for your platform and `checksums.txt` from the
[releases page](https://github.com/durandj/git-ignore/releases).
For example, on Linux x86-64, run these commands in a fresh directory
containing both downloads from [v1.5.0](https://github.com/durandj/git-ignore/releases/tag/v1.5.0).

```sh
archive=git-ignore_Linux_x86_64.tar.gz
grep -F "  $archive" checksums.txt | sha256sum -c - &&
  tar -xzf "$archive" git-ignore
```

Put the extracted `git-ignore` executable on your `PATH` and run
`git ignore -h` to check that Git can find it.

## Developing

Make sure you first install the following dependencies:

### Dependencies

 * Go 1.24+
 * [GolangCI-Lint](https://github.com/golangci/golangci-lint)
 * [Taskfile](https://taskfile.dev)
 * [pre-commit](http://pre-commit.com/)

### Git hooks

`pre-commit` is used to manage the commit hooks which are useful for
ensuring that the practices of this repo are followed as well as
prevent accidents when committing.

To set these hooks up make sure you have `pre-commit` installed and
then run the following:

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

### Tasks

Taskfile provides a way of running different scripts easily (similar
to how Makefiles work but better).

To build the code you can just do `task build`.
To run tests run `task test`.
