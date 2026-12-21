`bpm` - Bash Package Manager
============================

Welcome to the simplistic Bash package manager, allowing you to install libraries and programs easily.

Programmers are hired because of their experience and they also bring with themselves various collections of functions and libraries. When writing a lot of code, there are certain patterns that you fall into and repetitious tasks where you do not want to repeat yourself, so you copy and paste into your new program. That quickly becomes difficult to maintain. This duplicated code is eventually broken out into a library and programs include the functionality instead of duplicating it, easing the burden of maintenance.

A problem with Bash is that it doesn't have a package manager, unlike other languages like Go and Node.js. Also, there's no convenient way to scour folders and find libraries that may be installed. `bpm` is a package manager to help download and include libraries for Bash, attempting to mitigate both of these problems.


Installation and Upgrade Instructions
-------------------------------------

To install for everyone on the system, run these commands. This folder should already be in your `$PATH`, so it should be searched automatically when running commands. Other users on the system won't need to do anything to run this program. It is preferred to use this method when possible.

    curl -fsSOL https://raw.githubusercontent.com/bpm-rocks/bpm/master/bpm
    chmod 755 bpm
    sudo mv bpm /usr/bin/

The other option is to install it just for you into your own `~/bin/` folder. This assumes you've already created a `~/bin/` folder. You almost certainly need to add your `~/bin/` folder to `$PATH` so it is searched for programs. Other users on the system will also need to do the same if they want to run any commands that use `bpm` to find libraries. Use this method when you do not have administrator access to a machine.

    curl -fsSOL https://raw.githubusercontent.com/bpm-rocks/bpm/master/bpm
    chmod 755 bpm
    mv bpm ~/bin/


### Adding to `$PATH`

`bpm` relies on being in the path in order to load libraries easily.

If you chose to install it globally, then `/usr/bin/` may already be in your `$PATH`. When installing it locally, you often need to add your `bin/` folder to the `$PATH`. You can verify it by using this command:

    echo "$PATH"

If the folder is there, you're done. Otherwise, you need to add a line to either your `.bashrc` or `.profile` (it depends on the system) that looks like one of the following.

    # If a global install, add it last.
    PATH="$PATH:/usr/bin"

    # If a user install, add it first. You also need to add the location
    # where commands get installed.
    PATH="$HOME/bin:$HOME/.bpm/.bin:$PATH"


### Upgrading

Upgrading `bpm` is the same process as installation.

To determine which installation method was followed, use `which bpm` and look at the path where `bpm` was installed.


### Uninstalling

The instructions are different for user and global installs.  First, let's deal with global installs.

    # Delete the program.
    sudo rm /usr/bin/bpm

    # Delete libraries.
    sudo rm -rf /usr/lib/bpm/

    # Delete programs that were installed. These are wrapper scripts and they
    # all will contain "command file for bpm".
    grep "command file for bpm" -rZ --binary-files=without-match /usr/bin | xargs -0 sudo rm

For user installs, the commands are slightly different.

    # Delete the program
    rm ~/bin/bpm

    # Delete libraries and installed commands.
    rm -rf ~/.bpm/

    # Edit your .bashrc or .profile and remove the $PATH entry

That last step is a manual one to remove the lines that were added to update your `$PATH` environment variable.


How Does It Work?
-----------------

Well, like many other programs out there, you can get a help message by running `bpm help`. It will tell you the limited amount of commands it supports.


### `bpm bundle [--update] [--check] [-o FILE] SCRIPT`

Makes a copy of `SCRIPT` with all of the libraries it uses built in, so it runs on machines without `bpm`. It works like a C preprocessor for `bpm::include`: the libraries are put where the script's `. bpm` line was, each one after the libraries it needs.

    # Write the bundle to stdout.
    bpm bundle bin/my-tool > dist/my-tool

    # Or write it to a file. The file is only replaced when bundling worked,
    # and it is made executable.
    bpm bundle -o dist/my-tool bin/my-tool

The libraries come from the [INI file] in the script's folder or the closest parent: everything in `[dependencies]` and their dependencies, as installed in `bpm-modules/` by `bpm install`. `[devDependencies]` are not bundled. It is an error when a dependency is not installed or when dependencies need each other in a cycle.

* `--update` first installs the latest version of each dependency, the way `bpm install` does, then bundles.
* `--check` writes nothing. It bundles again and compares the result with the file from `-o`. When they differ, it shows the differences and exits with 1. Use it in CI to make sure the bundle is up to date.
* Use `-` as `SCRIPT` to read the script from stdin. The search for `bpm.ini` then starts in the current folder.

The bundle starts with a comment that lists each bundled package, its version, where it was installed from and the SHA-256 checksum of the downloaded archive. `bpm install` records the last two in a `.bpm-source` file in each package's folder; packages installed with older versions of `bpm` show them as unknown until they are installed again. The bundle contains no dates and no paths from your machine, so bundling the same files always gives the same bytes.

Inside the bundle, `bpm::include` does not search for files. It succeeds for bundled libraries and prints an error and returns 1 for anything else. `bpm::isSourced` works as usual. The bundle never loads a `bpm` from `$PATH`, so it works when none is installed and when a different version is.

To bundle an existing script:

1. Make sure the script loads its libraries with `. bpm` and `bpm::include NAME`.
2. Put a `bpm.ini` in the script's folder or a parent and list the libraries under `[dependencies]` (see below). Only the top-level libraries are needed; their own dependencies are found automatically.
3. Run `bpm install` next to `bpm.ini`, then `bpm bundle -o OUTPUT SCRIPT`.
4. Commit both, and run `bpm bundle --check -o OUTPUT SCRIPT` in CI.

`bpm bundle` warns when the script or a library has a `bpm::include NAME` line for a library that is not a dependency, because it would fail when the bundle runs.


### `bpm help [TOPIC]`

This displays a simple help message. `bpm help bundle` shows help for `bpm bundle`.


### `bpm install [OPTIONS] [PACKAGE [VERSION]]`

Installs packages. When there are no packages nor options on the command-line, this searches a `bpm.ini` file and installs all of the `[dependencies]` and `[devDependencies]` that are listed.

With a package name, that package will be installed. It is installed into a parent folder that contains a [`bpm.ini` file][INI file]. If no parent is found, it will install into your local package folder, `~/.bpm/`.

`VERSION` says where to get the package. It is `*` when not given, which looks the package up in the [registry]. It can also be a local folder, a local archive (`.tar`, `.tar.gz`, `.tar.bz2` or `.zip`), or the URL of an archive. The same values work in the `[dependencies]` section of a `bpm.ini` file.

    # Install from a GitHub tarball instead of the registry.
    bpm install string https://github.com/bpm-rocks/string/archive/master.tar.gz

Using the `--global` or `-g` flags will install the listed packages into the system's package folder. You'll probably need to also use `sudo` when you use `--global`.

Programs that packages install are small wrapper scripts. `bpm` will not replace a file in the program folder (such as `/usr/bin/` for global installs) unless it is a wrapper that `bpm` made.


### `bpm run <SCRIPT> [ARGUMENT [...]]`

Run a script from a `bpm.ini` that is in the current folder or any parent folder. Script names are case-insensitive, and are in the `[scripts]` section of the [INI file]. Arguments are all passed to the script; they are added to the end of the script's command. The script runs in the folder that has the `bpm.ini` file, and the `bpm-modules/.bin/` folder next to it and `~/.bpm/.bin/` are added to `$PATH`.

Without a script name, this lists the scripts.


### `bpm version`

Shows the version of `bpm`, and when it was built if the build recorded a date. Builds normally have no date, so building the same source always gives the same file.


How to Leverage `bpm` Modules
-----------------------------

This was made to be super simple for shell scripts.  First, you need to source `bpm` in order to get the loader functions, then start loading libraries.

    #!/usr/bin/env bash
    # Load bpm include function. This works because bpm is in $PATH.
    . bpm

    # Now load necessary libraries. This loads the string library.
    bpm::include string

Pretty easy, but this program doesn't have the string library available. Let's install it.

    # Use this when bpm is installed globally.
    sudo bpm install -g string

    # Use this when you are using a user install.
    bpm install string

    # Use this if you want to make an INI file and list dependencies with the program.
    bpm install

That last command requires the use of an [INI file]. Here is the absolutely smallest one to install the `string` library.

    [dependencies]
    string=*

There's a lot more that can go in this file, and it's all [documented][INI file].


Limitations
-----------

This is a very simplistic package manager. If the project gains some steam, it is entirely possible that these limitations would be overcome by later revisions and contributions.


### No Versioning

Because Bash does not have any sense of namespacing, libraries must be always backward-compatible or offer a significant period of time where the API can change. This is a huge negative, but does make the package dependency resolution significantly easier.


Other Alternatives
------------------

*Deps* is if the tool supports dependencies. **Locations** is where libraries can be installed (globally, in a user's home folder, or in a specific repository).

| Software  | Deps | Versions | Locations          |
|-----------|------|----------|--------------------|
| basher    | Yes  | No       | Global, User       |
| [bpkg]    | Yes  | Yes      | Global, User, Repo |
| `bpm`     | Yes  | No       | Global, User, Repo |
| [Jean]    | No   | No       | Global             |
| [pkgtool] | Yes  | Yes      | Global             |
| [Tarp]    | Yes  | No       | Global             |
| [Themis]  | Yes  | Yes      | Global, User, Repo |

* [basher] - No central repository required; uses GitHub repositories. Thoroughly tested code. Includes completions. Geared much more for binary programs instead of Bash libraries. Keeps the package repositories.
* [bpkg] - Lightweight Bash package manager. Centralized repository for searching and installs inside of a project's "deps" folder. Confusingly, it uses `package.json` like Node.js projects. Meant more for executables.
* [Jean] - The missing shell package manager for Linux. List of packages is stored locally (`packages.txt`) and currently lists 4 packages. Looks like it is missing anything to tie the scripts together, like what the "main" property does for an npm-style `package.json`. Really dislikes spaces in folder names.
* [pkgtool] - Developed by Slackware. Installs tarballs to the system.
* [Tarp Package Manager][Tarp] - Installs tarballs to the system. Deprecated code and developer is off the net.
* [Themis] - a cross platform package manager for GNU/Linux distributions written in bash. Users can be create and published bash libraries packages on their repositories.

[basher]: https://github.com/basherpm/basher
[bpkg]: http://www.bpkg.sh/
[INI File]: doc/bpm-ini.md
[Jean]: https://github.com/ziyaddin/jean
[pkgtool]: http://www.slackbook.org/html/package-management.html
[registry]: https://github.com/bpm-rocks/registry
[Tarp]: https://code.google.com/archive/p/tarp-package-manager/
[Themis]: https://github.com/ByCh4n-Group/themis
