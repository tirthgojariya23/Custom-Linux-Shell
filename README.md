# Custom Linux Shell

A custom Linux shell implemented in C++ that demonstrates core operating system and system programming concepts.

## Features

- Built-in commands: `cd`, `pwd`, `echo`, `ls`, `pinfo`, `search`, `history`, and `exit`.
- Foreground and background process execution.
- Process creation using `fork()` and `execvp()`.
- Signal handling (`SIGINT`, `SIGTSTP`, `SIGCHLD`).
- Command piping.
- Input and output redirection.
- Command history with persistent storage.
- Tab-based command and file auto-completion.
- Job management.

## Technologies Used

- C++
- Linux
- POSIX System Calls
- Operating Systems Concepts

## Compilation

Compile the source code using:

```bash
g++ main.cpp -o myshell
```

## Execution

```bash
./myshell
```

## Project Structure

```text
Custom-Linux-Shell/
├── main.cpp
├── test.txt
└── README.md
```

