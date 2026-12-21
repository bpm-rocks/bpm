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

    [dependencies]
    assign=*

    [devDependencies]
    unittest=*

    [scripts]
    test=unittest test/*.test

    [install]
    sample=sample

Section names and keys are not case sensitive, thus `[devDependencies]` is the same as `[DEVDEPENDENCIES]` and `name=sample-package` is the same as `NAME=sample-package`. The values are case sensitive.


`[package]`
-----------

Information about the package. `include` is the file, relative to the package, that `bpm::include` loads. It must stay inside the package: absolute paths and `..` are refused.


`[dependencies]`
----------------

Packages this one needs. They are installed along with this package. The key is the package name: letters, numbers, `_`, `.` and `-`, not starting with `.`. The value says where to get it: `*` for the [registry](https://github.com/bpm-rocks/registry), a local folder, a local archive or the URL of an archive.

`bpm bundle` builds these packages, and their own `[dependencies]`, into a bundled script. `[devDependencies]` are never bundled.


`[devDependencies]`
-------------------

Packages needed to work on this one, such as a test framework. They are installed by `bpm install` in this package's folder, but not when this package is installed as a dependency of another.


`[scripts]`
-----------

Commands that `bpm run NAME` runs from the folder with the `bpm.ini` file. Extra arguments to `bpm run` are added to the end of the command.


`[install]`
-----------

Programs to install. The value is the file, relative to the package, and a wrapper with the same file name is written to the program folder (`bpm-modules/.bin/`, `~/.bpm/.bin/` or `/usr/bin/`). The file must stay inside the package, and an existing file that `bpm` did not create is not replaced.

