# Java Command Line Interpreter

This project implements a command line interpreter in Java. It reads commands from the keyboard, parses the input, executes file-system operations, and continues running until the user enters `exit`.

The interpreter includes a parser, a terminal controller, command dispatching, output redirection, and support for common file and directory operations.

## Features

- Interactive command loop.
- Parser that separates command names, arguments, and redirection operators.
- Current working directory tracking.
- File and directory operations.
- Output redirection using `>` and `>>`.
- ZIP archive creation and extraction.
- Basic error handling for invalid commands, missing paths, and incorrect arguments.

## Supported Commands

- `pwd` - print the current working directory.
- `cd` - change directory, including home directory and parent directory navigation.
- `ls` - list current directory contents alphabetically.
- `mkdir` - create one or more directories.
- `rmdir` - remove empty directories, including `rmdir *` for empty directories in the current folder.
- `touch` - create a file.
- `cp` - copy files.
- `cp -r` - copy directories recursively.
- `rm` - remove files.
- `cat` - print one file or concatenate two files.
- `wc` - count lines, words, and characters in a file.
- `echo` - print text, useful with redirection.
- `zip` - compress files or directories.
- `unzip` - extract ZIP archives.
- `exit` - terminate the interpreter.

## Files

- `Terminal.java` - complete Java source code, including the `Parser` and `Terminal` classes.

## Requirements

- Java Development Kit 8 or newer.

## Run

Compile:

```bash
javac Terminal.java
```

Run:

```bash
java Terminal
```

Example usage:

```text
> pwd
> mkdir demo
> cd demo
> touch notes.txt
> echo Hello World > notes.txt
> cat notes.txt
> wc notes.txt
> exit
```

## Redirection

Use `>` to overwrite a file with command output:

```text
echo Hello World > message.txt
```

Use `>>` to append output:

```text
echo Another line >> message.txt
```
