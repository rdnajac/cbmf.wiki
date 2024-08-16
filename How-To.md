# How To Write Robust Shell Scripts

This page was inspired by [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls)
and seeing the same mistakes repeated in many scripts. For starters, `set -euo pipefail`,
the "unofficial bash strict mode", does not always work as expected. Read about
why [here](https://mywiki.wooledge.org/BashPitfalls#set_-euo_pipefail).

## How to...

- [Loop across files of the same extension](#loop-across-files-of-the-same-extension)
- [Safely change directories](#safely-change-directories)
- [Correctly define functions](#correctly-define-functions)

<!-- toc -->

## Loop across files of the same extension

Don't use `ls` or `find`. Instead, use a glob pattern:

```sh
for file in ./*.bam; do  # Loop across all .bam files in the current directory
    command "$file"      # Quote the variable to handle spaces in filenames
done

# single-line loop
for file in ./*.bam; do command "$file"; done
```

[source](https://mywiki.wooledge.org/BashPitfalls#for_f_in_.24.28ls_.2A.mp3.29)

## Safely change directories

Don't use `cd` without checking if it was successful.
You might end up executing commands in the wrong directory.

```sh
cd /path/to/some/dir || exit  # Exit if the directory doesn't exist or is inaccessible
rm -rf *                      # This could be very bad if the cd failed
```

[source](https://mywiki.wooledge.org/BashPitfalls#cd_.2Ffoo.3B_bar)

## Correctly define functions

Don't use `function` to define functions! It's ugly and not portable.
Just use the function name followed by parentheses. We'll know it's a function.

```sh
# bad
function myfunc {
    echo "Hello, world!"
}

# very bad
function myfunc() {
    echo "Hello, world!"
}

# good
myfunc() {
    echo "Hello, world!"
}
```

[source](https://mywiki.wooledge.org/BashPitfalls#function_foo.28.29)

> [!TIP]
> To define single-line functions, add a semicolon before the closing brace:
>
> ```sh
> myfunc() { echo "Hello, world!"; }
> ```
