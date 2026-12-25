bpm - Bash Package Manager
==========================

Install Bash libraries and programs, load libraries with their dependencies, and build programs into single files that run without bpm. Pure Bash 3.2+; needs `curl` or `wget` and `tar` for downloads, and `git` to install from GitHub repositories by version.

    #!/usr/bin/env bash
    . bpm
    bpm::include string

    string::toUpper result "hello"
    echo "$result"  # HELLO

`. bpm` defines `bpm::include` and nothing else of bpm's. `bpm::include string` loads the `string` library after the libraries it depends on.


Installation
============

For everyone on the machine:

    curl -fsSOL https://raw.githubusercontent.com/bpm-rocks/bpm/master/bpm
    chmod 755 bpm
    sudo mv bpm /usr/bin/

Or just for you, in a `~/bin/` folder that is in your `PATH`:

    curl -fsSOL https://raw.githubusercontent.com/bpm-rocks/bpm/master/bpm
    chmod 755 bpm
    mv bpm ~/bin/

Programs that packages install go to `~/.bpm/.bin/` (user installs) or `/usr/bin/` (`--global`); add `~/.bpm/.bin` to `PATH` to run them. Upgrade by installing again; `which bpm` shows where it is.

To uninstall, delete `bpm` and the libraries: `~/.bpm/` for user installs, `/usr/lib/bpm/` for global installs. Global installs also leave program wrappers in `/usr/bin/`; each contains "Generated command file for bpm".


Commands
========

`bpm help [TOPIC]` shows help. `bpm help bundle` shows help for `bpm bundle`.


`bpm install [-g | --global] [PACKAGE [VERSION] | USER/REPO[@REF]]`
-------------------------------------------------------------------

Without `PACKAGE`, installs the `[dependencies]` and `[devDependencies]` of the `bpm.ini` in the current folder or the closest parent, into `bpm-modules/` next to it. With `PACKAGE`, installs that package there, or into `~/.bpm/` when there is no `bpm.ini` (bpm prints a line saying so), or into `/usr/lib/bpm/` with `--global`. Each package's own `[dependencies]` are installed too.

`VERSION`, and the values in `[dependencies]`, say where to get a package:

| Value                            | Means                                                 |
|----------------------------------|-------------------------------------------------------|
| `*` (default), `^2.0.0`, `>=1.2 <2`, ... | A [version range](#version-ranges) from the [registry] |
| `./lib`, `../lib`, `/opt/lib`    | A local folder                                        |
| `./lib.tar.gz`, `lib.zip`        | A local archive (`.tar`, `.tar.gz`, `.tar.bz2`, `.zip`) |
| `https://...`, `file://...`      | The URL of an archive                                 |
| `github:USER/REPO[@REF]`         | A [GitHub repository](#github-repositories)            |

A value is a range when it has no `/`, does not start with `.` and is a valid range. Otherwise it is an existing folder or archive, then `github:`, then a URL. Write local paths with a `/` (`./1.0`) when they could look like a range.

`bpm install` exits 1 if any package or dependency fails, after trying all of them and naming each failure on stderr; a failed package is removed, so running it again retries it. `bpm install PACKAGE` never changes `bpm.ini`. (Before 2.1.2 only the last package counted.)

An installed package is not replaced. When it is outside the requested range, `bpm install` warns; remove its folder and install again to change it. bpm refuses a package whose `bpm=` range does not include this bpm, and warns about a package without `bpm.ini`, because `bpm::include` can not load it and its programs are not installed.

A package from the registry doesn't need its own `bpm.ini` (since bpm 2.4.0): the registry can say what to load and which programs to install, see [Packages without `bpm.ini`](#packages-without-bpmini).

Programs listed in a package's `[install]` section, as `NAME=FILE`, get a small wrapper named NAME in the program folder (`bpm-modules/.bin/`, `~/.bpm/.bin/` or `/usr/bin/`). Running the wrapper runs FILE; sourcing it sources FILE. An existing file that bpm did not make is never replaced.

### GitHub repositories

Since bpm 2.2.0, packages can come straight from a public GitHub repository, as in [bpkg](https://github.com/bpkg/bpkg):

    bpm install fidian/ansi                  # Highest version tag, named "ansi"
    bpm install fidian/ansi@^4.0.0           # Highest version tag in a range
    bpm install colors github:fidian/ansi    # Choose the package name

In `bpm.ini`, write `github:` in front, so the value can not be mistaken for a folder:

    [dependencies]
    ansi=github:fidian/ansi@^4.0.0

On the command line, a `PACKAGE` with a `/` is always `USER/REPO` (package names have no `/`); the package is named after `REPO`, in lowercase. To install a folder, give a name: `bpm install NAME ./folder`.

bpm lists the repository's tags and branches with `git ls-remote` (no account or API token needed) and downloads GitHub's `.tar.gz` archive with `curl` or `wget`. `REF` picks what to install, in this order:

1. None or `*`: the highest tag that is a version (`1.2.3` or `v1.2.3`; prereleases only when the range names one). When no tag is a version, the latest commit of the default branch, with a warning.
2. A tag name, such as `v1.2.3` or `stable`: that tag.
3. A [version range](#version-ranges): the highest version tag in it.
4. A branch name: the latest commit of that branch.
5. A commit hash of 7 to 40 hexadecimal digits: that commit.

A branch whose name is also a range (`1.x`) is read as a range; a hash of digits only is read as a range too, so give more digits or use the full hash. Branches and the default branch are downloaded by commit, so `.bpm-source` and bundle headers record the exact commit along with the archive's SHA-256. Without `git`, only a tag, branch or commit `REF` works, and it is downloaded without checking it first.

`USER`, `REPO` and `REF` may only use the characters GitHub allows in them (and those of ranges), so they are always safe in URLs. Only `https://github.com` is used; set `BPM_GITHUB_URL` to another `https://` server, such as GitHub Enterprise, or a `file://` folder for tests. Private repositories are not supported.

The repository is installed like any other archive, so it needs a `bpm.ini` for `bpm::include` and its programs. A repository with only bpkg's `bpkg.json` or `package.json` is installed with a warning, and its files can be sourced from `bpm-modules/REPO/`. There is no `bpm update`: remove the package's folder and run `bpm install` again, or use `bpm bundle --update`.


`bpm run [SCRIPT [ARGUMENT ...]]`
---------------------------------

Runs a script from the `[scripts]` section of the closest `bpm.ini`, in the folder that has it, with `bpm-modules/.bin/` and `~/.bpm/.bin/` added to `PATH`. Arguments are added to the end of the command. Without `SCRIPT`, lists the scripts.

When a script is listed more than once in `bpm.ini`, the last one is used. `SCRIPT` with the same capitalization is used first; if there is none, capitalization is ignored.


`bpm bundle [--check | --outdated | --update] [-o FILE] SCRIPT`
---------------------------------------------------------------

Writes `SCRIPT` with the libraries it uses built in, so it runs where bpm is not installed.

    mkdir -p dist                                   # The folder must exist
    bpm bundle -o dist/my-tool bin/my-tool          # Write the bundle
    bpm bundle --check -o dist/my-tool bin/my-tool  # In CI: fail if out of date
    bpm bundle --outdated -o dist/my-tool bin/my-tool  # List newer libraries

The folder of `-o FILE` must exist and be writable; `bpm bundle` does not make it, and stops with an error before doing anything else when it is missing.

The libraries are the `[dependencies]` of the closest `bpm.ini`, and theirs, as installed in `bpm-modules/`. The bundle is:

1. `SCRIPT`'s `#!` line.
2. A comment listing each library with its version, the URL it was installed from and the SHA-256 of the archive.
3. The libraries, each after the libraries it needs, depth first, each once.
4. The rest of `SCRIPT`.

A line of `SCRIPT` that is only `bpm::include NAME` is replaced by NAME and the libraries it needs that are not in the bundle yet, so a script can choose where they go; lines that are only `. bpm` or `source bpm` are removed. Bundling the same files always gives the same bytes. `--update` installs the latest version in range of each dependency first. `-` as `SCRIPT` reads stdin.

`--check` bundles again with exactly the packages in the header of `FILE` and compares, so a new release of a library never makes it fail. It downloads each archive from its URL into a temporary folder and verifies its SHA-256; it doesn't need `bpm install`. It exits with 1 when:

* the script, the project's own library or `FILE` changed, or this version of bpm bundles differently ("out of date");
* a version in the header is not in the range in `bpm.ini`, or a dependency is not in the header;
* a URL in the header is not where the package comes from, see below;
* an archive can't be downloaded, or its checksum is different;
* the header was edited: names, versions, URLs and checksums must be as `bpm bundle` writes them, and URLs must be `https://` (or `file://`, for tests), without a password or query.

So that nobody can point the header at another archive, `--check` compares each URL, also of the dependencies of dependencies, with what the `bpm.ini` that needs the package asks for. Packages in a version range must have the registry's URL for the version in the header; the check fails when the registry doesn't have that version or can't be reached. For `github:USER/REPO@REF` the URL must be of that repository, with the tag REF, a version tag in the range REF (or any version tag without REF), or the commit REF, written as the full hash of 40 digits. The check fails for a bundle made from a branch, a short commit hash, or without REF in a repository without version tags: GitHub also serves commits of forks from the original repository's URL, so such a commit can't be verified. `bpm install` and `bpm bundle` without `--check` do accept those.

A package that was installed from a folder or a local archive has no URL in the header. For those, `--check` uses the installed copy in `bpm-modules/`, so run `bpm install` first.

`--outdated` lists what `--update` would change in `FILE`, one package per line on stdout, such as `string 3.0.0 -> 3.0.1`, and nothing when everything is up to date. It uses the registry and a temporary folder, and doesn't change the project. The exit status is 0 in both cases, and 1 only for errors, so a scheduled job can test whether there was output without failing. Newer releases outside of the range are mentioned on the same line, or on stderr for packages that are otherwise up to date. See bpm's own [weekly workflow](.github/workflows/outdated.yml), which keeps an issue up to date.

`--check`, `--outdated` and `--update` can't be combined.

`bpm bundle` refuses a library with top-level commands; see [Writing a library](#writing-a-library).

A program can also bundle the library of its own package. When the project's `bpm.ini` has `name=NAME` and `include=FILE` in `[package]`, a line `bpm::include NAME` in `SCRIPT` is replaced by the project's `[dependencies]` that are not bundled yet and then `FILE`, checked like any other library. Only that line does it; without it the project's library is not bundled. The header lists the project as `source: this project`, without a checksum, so `--check` only fails when the files change. This applies to scripts in the project's folder and below it, but not in its `bpm-modules` folder: there, and in other projects, NAME is the installed package. In the project, NAME always means the project, even when a package with the same name is installed in `bpm-modules`; the project can not depend on a package with its own name (that is a dependency cycle).

    [package]
    name=my-lib
    include=libmy-lib

    [install]
    my-tool=dist/my-tool

    # bin/my-tool has the line "bpm::include my-lib"
    bpm bundle -o dist/my-tool bin/my-tool

`bpm::include NAME` follows the same rule when the script runs without bundling (since bpm 2.1.1), so `bin/my-tool` also works as it is, after `bpm install`. The project is the closest folder with `bpm.ini` above the script that calls `bpm::include`. When NAME is that project's `name` and it has `include=FILE`, and the script is not in its `bpm-modules` folder, `bpm::include` loads the project's `[dependencies]` from its `bpm-modules`, then `FILE`, from the project's folder, once, after checking its `bpm=` range. For any other name, or when the project has no `include=`, it searches `bpm-modules` folders and the user's and system's libraries as before.


`bpm version`
-------------

Shows bpm's version.


`bpm.ini`
=========

    [package]
    name=sample
    version=2.0.0
    include=libsample
    description=A sample library.
    license=MIT
    bpm=>=2.0.0 <3.0.0

    [dependencies]
    assign=^2.0.0

    [devDependencies]
    unittest=*

    [scripts]
    test=unittest test/*.test

    [install]
    sample=bin/sample

* `[package]`: `include` is the file `bpm::include` loads. `bpm` is the range of bpm versions the package works with (optional).
* `[dependencies]`: packages needed at run time; `bpm::include` loads them first, and `bpm bundle` builds them in.
* `[devDependencies]`: packages needed to work on this one, such as a test framework. Not installed for packages that depend on this one, and not bundled.
* `[scripts]`: commands for `bpm run`.
* `[install]`: programs, as `NAME=FILE`; the command NAME is installed and runs FILE, like `bin` in npm. Before bpm 2.1.1 the command was named after FILE's file name instead.

See the [INI file] documentation for details.


Version ranges
==============

Ranges work like npm's; see [semver] for all of the rules.

| Range               | Means                                     |
|---------------------|-------------------------------------------|
| `*`                 | Any version                               |
| `^2.1.0`            | `>=2.1.0 <3.0.0`                          |
| `~2.1.0`            | `>=2.1.0 <2.2.0`                          |
| `2.x`, `2`          | `>=2.0.0 <3.0.0`                          |
| `>=1.2 <2`          | Both must match                           |
| `1.2.3 - 2.3.4`     | `>=1.2.3 <=2.3.4`                         |
| `^1.0.0 \|\| ^2.0.0` | Either                                   |
| `1.2.3`             | Exactly 1.2.3                             |

The [registry] lists each package in `packages/NAME.ini`. bpm installs the highest version in the range from its `[versions]` section:

    [is]
    type=library
    description=Functions to determine properties of variables and functions.
    license=MIT
    projectUrl=https://github.com/bpm-rocks/is
    readmeUrl=https://raw.githubusercontent.com/bpm-rocks/is/{version}/README.md

    [versions]
    1.0.1=https://github.com/bpm-rocks/is/archive/refs/tags/1.0.1.tar.gz
    1.1.0=https://github.com/bpm-rocks/is/archive/refs/tags/1.1.0.tar.gz
    2.0.0=https://github.com/bpm-rocks/is/archive/refs/tags/2.0.0.tar.gz

bpm does not read `readmeUrl`: it is the README's Markdown source, with `{version}` for the version, which [the website](https://bpm-rocks.github.io/packages/) shows on the package's page. The [registry README][registry] describes every field. `downloadUrl` in the `[NAME]` section is optional and the registry's packages leave it out: only a package without `[versions]` needs it, and then bpm installs it for any range, and warns when the range is not `*`. As in npm, prereleases (`2.0.0-rc.1`) only match ranges that name a prerelease of the same version. The version that was picked is recorded in the package's `.bpm-source` file. Set `BPM_REGISTRY_URL` to use another registry, such as a `file://` folder for tests.

### Packages without `bpm.ini`

Many projects have no `bpm.ini`. Since bpm 2.4.0 their file in the registry can have the parts that `bpm install` needs: `include=FILE` in the `[NAME]` section and an `[install]` section, both as in `bpm.ini`.

    [sample]
    type=library,command
    description=A sample package that has no bpm.ini.
    license=MIT
    projectUrl=https://github.com/you/sample
    include=lib/sample.sh

    [versions]
    1.0.0=https://github.com/you/sample/archive/refs/tags/1.0.0.tar.gz

    [install]
    sample=bin/sample

When the downloaded archive has no `bpm.ini`, bpm writes one from this into the installed package, with its name and version. `bpm::include`, `bpm bundle` and the rest then work as for any other package, and the files are checked in the same way: they must exist and stay inside the package. An archive's own `bpm.ini` always wins; nothing from the registry is added to it. The information is for every version in the file, and only for packages installed from the registry by version range, not from a folder, a URL or `github:`.

Older versions of bpm ignore this information and install the package's files with a warning. After upgrading bpm, remove the package's folder and install it again to get its programs.


Writing a library
=================

A library file only defines things. `bpm::include` loads its dependencies, listed in `bpm.ini`, before it, so the file does not load bpm or other libraries. At its top level, outside functions, `bpm bundle` allows:

* comments and blank lines;
* function definitions (their bodies are not checked);
* variable assignments (`NAME=value`, `NAME+=value`, `NAME=(...)`, `NAME[i]=value`);
* `export` and `shopt` (for example `shopt -s extglob`, needed before defining functions that use extended patterns);
* `if`/`elif`/`else`/`fi` and `case`/`esac` blocks made of the above, for example to pick a faster function on newer Bash. Their conditions are not checked.

Everything else is refused with the file and line: commands, loops, `set`, `trap`, `source`, and `declare`/`typeset`/`local`/`readonly` (a library is sourced inside a function, which makes those variables local; `readonly` also fails when a library is loaded twice). The check is best effort and expects a function's closing `}` at the same indentation as its first line.

A program is a separate file in `[install]`. It decides whether to run with [sourced]:

    #!/usr/bin/env bash
    . bpm
    bpm::include sourced
    bpm::include string

    main() {
        string::toUpper result "${1-hello}"
        echo "$result"
    }

    sourced::isSourced || main "$@"

To ship it as one file, bundle it, commit the bundle, and run `bpm bundle --check` in CI.


Upgrading from 1.x
==================

For library authors:

* Remove `. bpm` and `bpm::include` lines from library files. List the dependencies in `bpm.ini` `[dependencies]` instead; `bpm::include` and `bpm bundle` load them first.
* Move commands out of library files into programs (entry files in `[install]`), and build programs that need libraries with `bpm bundle`.
* `bpm::isSourced` was removed. Add `sourced` to `[dependencies]` and use `sourced::isSourced`.
* Optionally, declare the bpm versions the package works with: `bpm=>=2.0.0 <3.0.0` in `[package]`.
* Use version ranges in `[dependencies]` (`assign=^2.0.0`) once the registry lists versions for them.

Libraries made for 1.x still work: their `. bpm` and `bpm::include` lines do nothing when the library is already being loaded, and `bpm bundle` removes those lines with a warning. `[install]`, `[scripts]` and the folder, archive and URL forms of dependencies work as before. Bundles no longer contain `bpm::include` or `bpm::isSourced`.


Contributing and license
========================

See [CONTRIBUTING.md](CONTRIBUTING.md); the `bpm` file is built from `lib/` and `src/` with `util/build`. This project is placed under an [MIT License](LICENSE.md).

[INI file]: doc/bpm-ini.md
[registry]: https://github.com/bpm-rocks/registry
[semver]: https://github.com/bpm-rocks/semver
[sourced]: https://github.com/bpm-rocks/sourced
