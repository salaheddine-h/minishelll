# Minishell

A Unix shell written in C — parsing, pipes, redirections, environment handling, builtins and signals (42 Minishell project).

## Overview

Minishell recreates the core behavior of a Unix shell such as Bash. Input is read with GNU Readline, split into tokens, parsed into commands, and executed with process creation (`fork`/`execve`), pipes, and file redirections. The implementation is split into dedicated modules for tokenizing, parsing, execution, builtins, and utilities, on top of a custom `libft`.

## Features

- Interactive prompt with command history (GNU Readline)
- Tokenizer and parser handling quotes, operators, and variable expansion
- Pipes (`|`) connecting multiple commands
- Redirections: input (`<`), output (`>`), append (`>>`), and heredoc (`<<`)
- Environment variable management (`export`, `unset`, `env`, `$VAR` expansion)
- Builtins: `echo`, `cd`, `pwd`, `export`, `unset`, `env`, and `exit`
- Signal handling for interactive use (e.g. Ctrl-C / Ctrl-D behavior)
- Exit status handling (`$?`)

## Tech Stack

- C
- POSIX system calls (`fork`, `execve`, `pipe`, `dup2`, signals)
- GNU Readline
- Custom `libft` library
- Makefile build system

## Build / Run

```bash
make
./minishell
```

Other Makefile targets: `make clean`, `make fclean`, and `make re`.

## Project Structure

```text
.
├── Makefile
├── main.c          # Entry point and main shell loop
├── minishell.h     # Shared types and prototypes
├── tokenizer/      # Lexical analysis of the input line
├── parser/         # Command parsing and expansion
├── execution/      # Pipes, redirections, heredoc and command execution
├── builtins/       # echo, cd, pwd, export, unset, env, exit
├── utils/          # Helpers (environment, signals, memory, errors)
└── libft/          # Custom C library
```

## What I Learned

- How shells work internally: tokenizing, parsing, and executing commands
- Process management with `fork`, `execve`, and `wait`
- Wiring pipes and redirections with file descriptors (`pipe`, `dup2`)
- Handling signals and exit statuses in an interactive program
- Managing environment variables and memory carefully in C

## Author

**Salaheddine Hali** — 1337 Coding School (42 Network)

- Portfolio: https://salaheddine-hali.pages.dev
- LinkedIn: https://www.linkedin.com/in/salaheddine-hali
