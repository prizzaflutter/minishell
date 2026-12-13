<div align="center">
  <img src="assets/banner.png" alt="MiniShell — UNIX shell and process engineering" width="100%" />
</div>

*Academic project developed as part of the 42 curriculum at 1337 Coding School.*

## 01 // Project overview

MiniShell is a small UNIX-style command interpreter written in C. It explores how a shell reads input, parses commands, expands variables, executes programs and connects processes using pipes and file descriptors.

![Command execution architecture](assets/architecture.png)

## 02 // Engineering features

![Engineering features](assets/features.png)

- Interactive input using GNU Readline.
- Tokenization, syntax handling, quoting and environment variable expansion.
- Single commands and pipelines, input/output redirections and heredocs.
- Built-in commands: `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`.
- External command path resolution and exit-status handling.
- Signal handling and allocation tracking for cleanup.

## 03 // Technology stack

| Area | Technology |
| --- | --- |
| Language | C |
| Environment | Linux / UNIX |
| Interactive input | GNU Readline |
| Systems concepts | Processes, pipes, file descriptors, signals |
| Build and diagnostics | GNU Make, C compiler, Valgrind |

## 04 // Repository structure

```text
minishell/
├── Makefile
├── README.md
├── includes/
├── lib/
├── srcs/
│   ├── parsing/
│   └── execution/
└── assets/
```

## 05 // Getting started

Requirements: a UNIX-like development environment (Linux recommended), a C compiler, GNU Make and GNU Readline development headers. Valgrind is optional for diagnostics.

On Debian or Ubuntu, install dependencies if needed:

```bash
sudo apt install build-essential libreadline-dev valgrind
```

```bash
git clone https://github.com/prizzaflutter/minishell.git
cd minishell
make
./minishell
```

### Example commands

These are illustrative commands to try interactively, not captured test results.

```bash
echo hello | wc -c
pwd
export PROJECT=minishell
echo "$PROJECT"
echo hello > output.txt
cat < output.txt
exit
```

## 06 // Build and diagnostics

| Command | Purpose |
| --- | --- |
| `make` | Compile the shell |
| `make clean` | Remove object files |
| `make fclean` | Remove object files and executable |
| `make re` | Rebuild |
| `make valgrind` | Run with leak checks and origin tracking |
| `make fdvalgrind` | Run with leak and file descriptor checks |

## 07 // Engineering takeaways

This project demonstrates command parsing, process coordination, inter-process communication, environment management and resource cleanup. It is an educational shell implementation, not a complete Bash replacement.

---

**Idriss Askour** · 1337 / 42 Network

[GitHub](https://github.com/prizzaflutter) · [LinkedIn](https://www.linkedin.com/in/idriss-askour-6bb64726a/)

*Building systems behind the interface.*
