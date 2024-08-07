# Scripting with `bash`

The default shell on Ubuntu is `bash` and it is the most common shell on Linux systems.
Writing scripts in `bash` (and being explicit about it) is a good way to
ensure maintainability since we can expect it to be available on any AWS EC2 instance.

From the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html):

> Restricting all executable shell scripts to `bash` gives us a consistent shell
> language that’s installed on all our machines. In particular, this means there
> is generally no need to strive for POSIX-compatibility or otherwise avoid "bashisms".

## Resources

- `man bash`
- [Bash Reference Manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html)
- [Bash Guide](https://mywiki.wooledge.org/BashGuide)
- [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
- [Safety First!](https://github.com/anordal/shellharden/blob/master/how_to_do_things_safely_in_bash.md)
- ["Bashisms"](https://mywiki.wooledge.org/Bashism)
- [arrays](https://mywiki.wooledge.org/BashFAQ/005)
- [Shell script templates](https://stackoverflow.com/questions/430078/shell-script-templates)
  https://www.talisman.org/~erlkonig/documents/commandname-extensions-considered-harmful/

## Check your version

`$ bash --version`

> ```console
> GNU bash, version 5.1.16(1)-release (x86_64-pc-linux-gnu)
> Copyright (C) 2020 Free Software Foundation, Inc.
> License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
> ```

If you are unsure whether `bash` is running, you can check the `$SHELL`
environment variable: `$ echo $SHELL`

## Quick reference

There are special variables that can be used in `bash` scripts.
Some of them are more useful in interactive shells.

| Command         | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| `!!`            | Repeat the last command.                                     |
| `!$`            | Last argument of the last command.                           |
| `$_`            | Last argument of the last command.                           |
| `!^`            | First argument of the last command.                          |
| `$?`            | Exit status of the last command.                             |
| `!n`            | Repeat command number `n` from history.                      |
| `!!:n`          | The `n`-th argument of the last command.                     |
| `!!:s/old/new/` | Substitute `old` with `new` in the last command.             |
| `!cmd `         | Run the most recent command starting with `cmd`.             |
| `!+ `           | Next command in the history list (after the current one).    |
| `!-n `          | The command `n` lines before the current command in history. |
| `!!:p `         | Print the last command without executing it.                 |
| `!!:x  `        | Extract and display the `x`-th argument of the last command. |

[!TIP]
The `!!` command is particularly useful when you forget to run a command with `sudo`.

```bash
$ apt update
E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
$ sudo !!
```

Another useful technique is getting all args except for the first and running those.
For example, if you performed a dryrun with echo and want to run the command for real:

```bash
$ echo sudo apt-get install -y vim
$ !:2-*
```

## Arcana

You can do a lot but its also really easy to make a fancy footgun.

### Multiline comments

Use `: '` to open and `'` to close.

```sh
: '
This is a
very neat comment
in bash
'
```

### Here documents

A here document is a way to pass multiple lines of input to a command without
having to store it in a file.

```sh
cat << EOF
This is a here document.
It can be used to pass multiple lines of input to a command.
EOF
```

### Executing over `ssh`

If you have a script on your local machine that you want to run on a remote machine;

```bash
ssh user@remote 'bash -s' < script.sh
```

The `-s` flag tells `bash` to read commands from the standard input
while the `<` operator redirects the contents of `script.sh` to the standard input.
