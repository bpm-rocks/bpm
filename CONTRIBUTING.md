Contributing
============

Here's a quick list of tips for contributing to this project:

1. We follow the Tests Always Included [Style Guide].
2. Tests should support any additional functionality.
3. You should make sure your editor uses [EditorConfig] so you can follow our whitespace rules easily. This is optional, but a convenient way to configure your editor to match our style.
4. Since this is Bash, please lint with [ShellCheck].
5. The `bpm` file is generated. Change the files in `lib/` and `src/`, then rebuild it and commit the rebuilt `bpm` too. CI fails when `bpm` is out of date.

Building
--------

`util/build` (or `bpm run build`) makes `bpm` with `bpm bundle`, running the code in `lib/` and `src/` of your working copy, so it doesn't need an installed `bpm`. The libraries in `bpm.ini` must be installed in `bpm-modules/` first. In a fresh clone:

    ./bpm install          # Uses the committed bpm to install the libraries
    util/build             # Writes ./bpm
    util/build --check     # Fails if ./bpm is not up to date, like CI
    PATH="$PWD:$PATH" bpm run test

`util/build --update` installs the latest version of each library first, then builds. Install the libraries with `bpm` 2.0.0 or newer: it picks the highest release in each range of `bpm.ini` from the registry and records the archive's URL and checksum, which the header of `bpm` lists.

`util/build --check` bundles with the exact archives in that header, so new releases don't make CI fail. `util/build --outdated` lists them. A weekly workflow does that too and opens an issue; then rebuild with `util/build --update`.

The build has no date in it, so the same source always gives the same `bpm`. To record a date, set `SOURCE_DATE_EPOCH` to a time in seconds since 1970, for example `SOURCE_DATE_EPOCH=$(date +%s) util/build`; `util/build --check` then needs the same value.

Thanks for helping out!

[EditorConfig]: http://editorconfig.org/
[ShellCheck]: http://shellcheck.net/
[Style Guide]: https://tests-always-included.github.io/style-guide/
