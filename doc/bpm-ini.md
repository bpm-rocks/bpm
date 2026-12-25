`bpm.ini` File
==============

BPM can base all of its operations off of a `bpm.ini` file, which lists information about a particular software package. The INI file format was chosen because of the easy format for editing, the ability to store comments, the clean separation between data and code, and because it can be parsed with pure Bash.

Here's a short example that shows several features. Each INI file section is explained more thoroughly below.

    [package]
    name=sample
    version=1.0.0
    include=libsample
    description=A sample package to show how packages work.
    license=MIT
    bpm=>=2.0.0 <3.0.0

    [dependencies]
    assign=^2.0.0

    [devDependencies]
    unittest=*

    [scripts]
    test=unittest test/*.test

    [install]
    sample=sample

A package without this file can be installed too. When it comes from the registry, its `include` and `[install]` can be in the registry's file instead (bpm 2.4.0 and newer); see [Packages without `bpm.ini`](../README.md#packages-without-bpmini).

Section names and keys are not case sensitive, thus `[devDependencies]` is the same as `[DEVDEPENDENCIES]` and `name=sample-package` is the same as `NAME=sample-package`. The values are case sensitive.


`[package]`
-----------

Information about the package. `include` is the file, relative to the package, that `bpm::include` loads. It must stay inside the package: absolute paths and `..` are refused.

`bpm` is optional: the range of bpm versions the package works with, such as `>=2.0.0 <3.0.0` or `^2.0.0`. `bpm install` and `bpm::include` refuse the package when the running bpm is not in the range. In a project's own `bpm.ini`, `bpm install` checks it too.


`[dependencies]`
----------------

Packages this one needs. They are installed along with this package. The key is the package name: letters, numbers, `_`, `.` and `-`, not starting with `.`. The value says where to get it:

* A version range for the [registry](https://github.com/bpm-rocks/registry): `*` (any), `^2.0.0`, `~1.2.3`, `2.x`, `>=1.2 <2`, `1.2.3 - 2.3.4`, `^1.0.0 || ^2.0.0`. The highest version in the registry's `[versions]` section that is in the range is installed; without `[versions]`, the package's optional `downloadUrl` is installed for any range, with a warning unless the range is `*`.
* A local folder or archive (`.tar`, `.tar.gz`, `.tar.bz2`, `.zip`).
* The URL of an archive.
* A GitHub repository (bpm 2.2.0 and newer): `github:USER/REPO`, the highest tag that is a version, or `github:USER/REPO@REF`, where REF is a tag, a version range for the tags, a branch or a commit hash. See [GitHub repositories](../README.md#github-repositories).

A value is a range when it has no `/`, does not start with `.` and is a valid range. Otherwise it is an existing folder or archive, then `github:`, then a URL. Write local paths with a `/` (`./1.0`) when they could look like a range. A bare `USER/REPO` is a folder here; only the `bpm install` command line reads it as a GitHub repository.

`bpm::include NAME` loads NAME's dependencies first, in the order they are listed, depth first and once each. `bpm bundle` builds these packages, and their own `[dependencies]`, into a bundled script. `[devDependencies]` are never bundled.


`[devDependencies]`
-------------------

Packages needed to work on this one, such as a test framework. They are installed by `bpm install` in this package's folder, but not when this package is installed as a dependency of another.


`[scripts]`
-----------

Commands that `bpm run NAME` runs from the folder with the `bpm.ini` file. Extra arguments to `bpm run` are added to the end of the command.

Names keep their capitalization: `Test` and `test` can be two scripts. When no name has the same capitalization as NAME, capitalization is ignored, so `bpm run test` runs `Test` if it is the only one. When a name is repeated, the last one is used.


`[install]`
-----------

Programs to install, as `NAME=FILE`, like `bin` in npm's `package.json`. NAME is the command: a wrapper named NAME is written to the program folder (`bpm-modules/.bin/`, `~/.bpm/.bin/` or `/usr/bin/`). FILE is the program it runs, relative to the package; it may be in a subfolder. Running the wrapper runs FILE; sourcing the wrapper sources FILE. NAME may only have letters, numbers, `.`, `_`, `+`, `@` and `-`, and must not start with `.` or `-`. Like all keys, NAME is not case sensitive; the command is NAME in lowercase. The file must stay inside the package, and an existing file that `bpm` did not create is not replaced.

    [install]
    my-tool=bin/my-tool.sh

This installs the command `my-tool`, which runs `bin/my-tool.sh`. Before bpm 2.1.1 the wrapper was named after FILE's file name (`my-tool.sh` here) and NAME was not used, as in bpm 1.x. The wrappers use a copy of `sourced::isSourced` instead of 1.x's `bpm::isSourced`.

