# tree

A fast directory lister for Linux and Windows, written in
[Nia](https://github.com/nialang/nia). It prints the contents of directories as
an indented tree. The options follow GNU tree's names, so existing habits carry
over, but the output is not meant to match GNU tree byte for byte.

```text
$ tree -h src tests
src
└── [4.5K]  main.nia
tests
└── [ 17K]  unit.nia

0 directories, 2 files
```

## Features

- **Listing.** `-a` lists hidden entries, `-d` directories only, `-L level`
  limits the depth. `-P pattern` lists only the files a pattern matches and
  `-I pattern` leaves out the entries it matches; patterns use `*`, `?`,
  `[...]`, and `|` between alternatives, with `--ignore-case` available.
  `--gitignore` reads each directory's `.gitignore` and hides the entries
  it would hide under git.
- **Printing.** `-f` prints full paths, `-i` drops the indentation lines, `-s`
  and `-h` print sizes in bytes or in a human-readable form, `-F` marks
  directories, symbolic links, FIFOs, and sockets, `-C` colours directories and
  links, and `--charset ascii` draws the lines with ASCII.
- **Sorting.** Entries are sorted by name unless `-U` keeps directory order;
  `-r` reverses the order and `--dirsfirst` lists directories first.
- **One code base.** Both platforms use Nia's standard library. A release build
  is a single static executable with no C library.

`tree --help` lists every option.

## Differences From GNU tree

| | GNU tree | tree |
| --- | --- | --- |
| A directory that cannot be listed | `[error opening dir]` | the reason: `[not found]`, `[permission denied]`, `[symlink loop]`, `[not a directory]`, `[error opening dir]`, or `[error reading dir]` |
| A file given as a root | `file [error opening dir]` | the file is listed and counted |
| `-F` on a symbolic link | always `@` | marked as what it points to, such as `/` for a directory |
| Exit status | 2 when a directory was not listed | 1 for a minor problem (a directory below a root, or a write); 2 for a bad command line or a root that could not be listed, as `ls` does |
| Hidden entries on Windows | not applicable | `-a` shows names that start with `.` and entries with the hidden attribute |
| `.gitignore` | always read, entries hidden | hidden only when `--gitignore` is given; files above the walk root are not consulted |
| Sorting | by the locale's collation | ASCII case-insensitive, ties broken by bytes, whatever the locale |

## Building

tree needs the current `main` of [Nia](https://github.com/nialang/nia) (the
0.4 development line, protocol epoch 4). In this directory:

```sh
nia build --release          # writes build/out/tree (tree.exe on Windows)
nia build test               # runs the unit tests
```

Pass `--target x86_64-unknown-linux` to build the Linux executable on Windows,
or the reverse.

## Status

Version 0.1.0 is unreleased. It runs on Linux and Windows; macOS is not yet
tested. `-C` colours output whenever it is given, without checking for a
terminal or reading `LS_COLORS`.

## License

tree is licensed under the [MIT license](LICENSE).
