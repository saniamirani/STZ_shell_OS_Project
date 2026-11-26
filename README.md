# STZ Shell

### A Lightweight Linux Command-Line Shell Built in C

<p align="center">
  <strong>Execute. Monitor. Debug. Control.</strong>
  <br>
  A custom Linux shell designed to explore the fundamentals of operating systems through practical implementation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c" alt="Language: C">
  <img src="https://img.shields.io/badge/Platform-Linux-orange?style=for-the-badge&logo=linux" alt="Platform: Linux">
  <img src="https://img.shields.io/badge/Build-GNU%20Make-green?style=for-the-badge&logo=cmake" alt="Build: GNU Make">
  <img src="https://img.shields.io/badge/Compiler-GCC-red?style=for-the-badge&logo=gnu" alt="Compiler: GCC">
  <img src="https://img.shields.io/badge/Project-Operating%20Systems-purple?style=for-the-badge" alt="Operating Systems Project">
</p>

---

## Overview

**STZ Shell** is a lightweight, custom-built command-line shell developed in C for Linux-based operating systems. It provides an interactive environment for executing standard Linux commands while introducing additional functionality for process management, system monitoring, debugging, and command safety.

Rather than relying entirely on an existing shell implementation, STZ Shell demonstrates how fundamental operating system concepts work together to create a functional command interpreter.

The project explores the relationship between user input, command parsing, process creation, execution management, inter-process communication, signal handling, and Linux system information.

With multiple operational modes and built-in system utilities, STZ Shell brings several essential operating system concepts together in one terminal-based application.

> **The idea:** Build a functional Linux shell from the ground up while understanding what happens behind every command.

---

## Key Features

STZ Shell combines traditional command-line functionality with specialized operating system utilities.

### 1. Command Execution

Execute standard Linux utilities directly through the custom shell.

- Supports execution of external Linux programs.
- Handles command arguments.
- Uses process creation and execution mechanisms.
- Provides a built-in `cd` command for directory navigation.
- Displays the current working directory in the terminal prompt.

### 2. Pipeline Support

Execute multiple commands connected through pipes.

- Supports command-to-command communication.
- Uses Linux pipes for inter-process communication.
- Connects the output of one process to the input of another.
- Detects and rejects malformed pipeline expressions.

**Example:**

```bash
ls | wc -l
```

This executes `ls` and passes its output to `wc -l`.

### 3. Debug Mode

Understand the internal execution flow of the shell.

Debug Mode provides additional information about command processing and execution.

When enabled, it displays:

- Parsed commands and arguments.
- Process creation information.
- Pipeline setup details.
- Command execution information.
- Process exit status.

Toggle Debug Mode using:

```bash
debug
```

### 4. Safe Mode

A basic command-blocking mechanism designed to demonstrate command filtering.

When Safe Mode is enabled, STZ Shell blocks selected potentially destructive command names.

**Blocked commands include:**

| Command | Description |
|---|---|
| `rm` | Removes files |
| `rmdir` | Removes directories |
| `shutdown` | Shuts down the system |
| `reboot` | Restarts the system |
| `mkfs` | Creates a filesystem |
| `fdisk` | Disk partition management utility |
| `wipefs` | Removes filesystem signatures |
| `dd` | Performs low-level data copying |
| `poweroff` | Powers off the system |

Toggle Safe Mode using:

```bash
safe
```

**Important:** Safe Mode is an educational demonstration, not a security boundary. It implements a limited command-name blocklist and does not provide comprehensive protection against destructive operations.

### 5. System Monitoring

Get an overview of important Linux system information directly from STZ Shell.

The built-in Monitor utility retrieves information from the Linux `/proc` filesystem.

It displays:

- Total system memory (`MemTotal`).
- Available system memory (`MemAvailable`).
- System load averages.

Execute the monitoring utility using:

```bash
monitor
```

The utility provides a snapshot of system information when invoked. It does not continuously refresh.

### 6. Process Management

Explore currently running processes using Linux process information.

The built-in Process Manager retrieves information from the `/proc` filesystem.

It displays:

| Attribute | Description |
|---|---|
| PID | Unique process identifier |
| State | Current process state |
| Name | Process name |

Execute the process utility using:

```bash
procs
```

STZ Shell identifies numeric process directories under `/proc` and reads process information from `/proc/PID/status`.

### 7. Signal Handling

STZ Shell implements signal handling to manage keyboard interrupts.

- The shell ignores `SIGINT` at its interactive prompt.
- Child processes restore the default `SIGINT` behavior.
- Pressing `Ctrl+C` interrupts a running foreground command without unnecessarily terminating the shell.

---

## System Architecture

STZ Shell follows a modular C-based structure in which individual source files handle specific responsibilities.

This separation makes the application easier to understand, maintain, debug, and extend.

### Execution Workflow

The general execution flow is:

```text
             ┌──────────────────────┐
             │      User Input     │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │     Shell Loop       │
             │  Read Input & Prompt │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │    Command Parser    │
             │ Parse Commands & Args│
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │   Command Handling   │
             │ Built-ins & Validation│
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │    Command Executor  │
             │ Process Management  │
             └──────────┬───────────┘
                        │
               ┌────────┴────────┐
               │                 │
               ▼                 ▼
      ┌────────────────┐  ┌────────────────┐
      │ Single Command │  │    Pipelines   │
      │   Execution    │  │ Pipe & Execute │
      └────────┬───────┘  └────────┬───────┘
               │                   │
               └─────────┬─────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │  Execution Result   │
              │ Status & Debug Info │
              └─────────────────────┘
```

### Core Components

| Component | Responsibility |
|---|---|
| `main.c` | Application entry point |
| `shell_loop.c` | Interactive shell loop and user input |
| `parser.c` | Command parsing and argument handling |
| `executor.c` | Command execution and pipeline handling |
| `process_manager.c` | Linux process information |
| `monitor.c` | System memory and load monitoring |
| `signals.c` | Signal handling and keyboard interrupts |
| `safe.c` | Safe Mode command filtering |
| `debug.c` | Debug Mode functionality |
| `shell.h` | Shared declarations and definitions |

---

## Technology Stack

STZ Shell uses standard Linux development tools and low-level C programming facilities.

| Technology | Purpose |
|---|---|
| **C** | Core application development |
| **GCC** | Compilation and executable generation |
| **GNU Make** | Build automation |
| **Linux** | Target operating system |
| **Linux `/proc`** | Process and system information |
| **POSIX System Calls** | Process creation, execution, pipes, and signal handling |

### Operating System Concepts Demonstrated

The project provides practical exposure to the following concepts:

- **Process Creation:** Creating child processes to execute commands.
- **Process Execution:** Running external programs.
- **Inter-Process Communication:** Connecting processes through pipes.
- **Signal Handling:** Managing interrupts using signals.
- **Process Information:** Reading process details from Linux `/proc`.
- **System Monitoring:** Accessing memory and load information.
- **Command Interpretation:** Converting user input into executable commands.

---

## Getting Started

Follow the instructions below to download, compile, and run STZ Shell on a Linux system.

### Prerequisites

Before getting started, make sure your system has:

| Requirement | Description |
|---|---|
| Operating System | Ubuntu or another Linux distribution |
| Compiler | GCC |
| Build Tool | GNU Make |
| System Interface | Linux `/proc` filesystem |
| Terminal | Linux terminal emulator |

### 1. Install Dependencies

On Ubuntu or Debian-based distributions, install the required development tools:

```bash
sudo apt update
sudo apt install build-essential
```

Verify the installations:

```bash
gcc --version
make --version
```

### 2. Clone the Repository

Download the project:

```bash
git clone https://github.com/saniamirani/STZ_shell_OS_Project.git
```

Navigate into the project directory:

```bash
cd STZ_shell_OS_Project
```

### 3. Compile the Project

Clean any previous build artifacts:

```bash
make clean
```

Compile the application:

```bash
make
```

If compilation succeeds, the executable `stz-shell` will be generated in the project directory.

### 4. Launch STZ Shell

Start the application:

```bash
./stz-shell
```

You are now inside STZ Shell.

### 5. Alternative: Build and Run

You can also compile and launch the application using a single command:

```bash
make run
```

### 6. Clean Build Files

To remove the compiled executable:

```bash
make clean
```

---

## Usage Guide

Once STZ Shell starts, you can enter commands directly into its interactive terminal.

### Working with Commands

STZ Shell supports standard Linux command execution.

```bash
pwd
ls
ls -l
date
echo Hello World
```

### Directory Navigation

Navigate between directories using the built-in `cd` command.

```bash
cd ..
```

Navigate to a specific directory:

```bash
cd /home
```

Return to your home directory:

```bash
cd
```

### Working with Pipelines

Connect multiple commands using the pipe operator (`|`).

```bash
ls | wc -l
```

The output of the first command becomes the input of the second command.

### Switching Operational Modes

Toggle Debug Mode:

```bash
debug
```

Toggle Safe Mode:

```bash
safe
```

### System Utilities

Display memory information and load averages:

```bash
monitor
```

Display process information:

```bash
procs
```

### Exit the Shell

Terminate the interactive shell:

```bash
exit
```

---

## Command Reference

The following table summarizes the available commands and their functionality.

| Command | Category | Description |
|---|---|---|
| `ls` | External | Lists directory contents |
| `pwd` | External | Displays current working directory |
| `date` | External | Displays system date and time |
| `echo Hello` | External | Prints text to the terminal |
| `cd path` | Built-in | Changes current working directory |
| `cd` | Built-in | Navigates to the user's home directory |
| `debug` | Built-in | Enables or disables Debug Mode |
| `safe` | Built-in | Enables or disables Safe Mode |
| `procs` | Built-in | Displays process IDs, states, and names |
| `monitor` | Built-in | Displays system memory and load information |
| `exit` | Built-in | Terminates STZ Shell |
| `ls \| wc -l` | Pipeline | Demonstrates inter-process communication |

**Note:** External commands depend on the utilities installed on your Linux system and their availability in the system's executable search path.

---

## Project Structure

The repository is organized into separate source files, with each module responsible for a particular part of the application.

```text
STZ_shell_OS_Project/
│
├── src/
│   ├── main.c
│   ├── shell_loop.c
│   ├── parser.c
│   ├── executor.c
│   ├── process_manager.c
│   ├── monitor.c
│   ├── signals.c
│   ├── safe.c
│   ├── debug.c
│   └── shell.h
│
├── tests/
│   └── README.md
│
├── Makefile
├── README.md
└── .gitignore
```

### Directory Responsibilities

**`src/`**

Contains the complete C implementation of STZ Shell, including the command interpreter, execution engine, system utilities, and supporting modules.

**`tests/`**

Contains project testing documentation and related testing resources.

**`Makefile`**

Automates compilation, cleanup, and application execution.

**`.gitignore`**

Specifies files and generated artifacts that should not be tracked by Git.

---

## Testing and Validation

STZ Shell can be tested through a collection of commands that validate its major functionalities.

### Functional Testing

Launch STZ Shell:

```bash
./stz-shell
```

Execute the following commands inside the shell:

```bash
# Basic command execution
pwd
ls -l
echo Hello World

# Pipeline testing
ls | wc -l

# Directory navigation
cd ..
pwd

# Debug Mode
debug
date
debug

# Safe Mode
safe
rm sample.txt
safe

# Process information
procs

# System monitoring
monitor

# Exit
exit
```

### Pipeline Validation

STZ Shell should reject malformed pipeline expressions.

The following inputs can be used to test pipeline validation:

```bash
ls |
| ls
ls || wc
```

These expressions represent incomplete or incorrectly structured pipelines.

**Important:** Enter the pipe character directly. Do not add a backslash before it.

### Keyboard Interrupt Testing

Test signal handling by executing a foreground command and pressing:

```text
Ctrl + C
```

The running child command should receive the interrupt, while STZ Shell remains available at its prompt.

---

## Operational Modes

STZ Shell provides different modes and utilities to demonstrate how command execution and system interaction can be managed.

| Mode / Utility | Functionality |
|---|---|
| Normal Mode | Executes user commands and external programs |
| Debug Mode | Displays command parsing and execution details |
| Safe Mode | Blocks selected potentially destructive command names |
| Monitor | Displays memory usage information and system load averages |
| Process Manager | Retrieves process information from the Linux `/proc` filesystem |

### Normal Mode

The default operating mode.

It provides the interactive environment for executing commands and navigating the Linux filesystem.

### Debug Mode

Designed to make the shell's internal execution process more transparent.

It helps demonstrate command parsing, process creation, pipeline configuration, and execution results.

### Safe Mode

Provides a basic command filtering mechanism.

It demonstrates how potentially destructive commands can be identified and restricted before execution.

### Monitor

Provides system information using:

```text
/proc/meminfo
/proc/loadavg
```

### Process Manager

Retrieves process information using:

```text
/proc
/proc/PID/status
```

---

## Current Limitations

STZ Shell is an educational implementation focused on fundamental operating system concepts. It intentionally maintains a smaller feature set than production-grade shells.

The following limitations currently apply:

| Feature | Current Status |
|---|---|
| Basic Linux command execution | Supported |
| Command arguments | Supported |
| Built-in directory navigation | Supported |
| Pipeline execution | Supported |
| Debug Mode | Supported |
| Safe Mode | Supported |
| System memory monitoring | Supported |
| Process information | Supported |
| Signal handling | Supported |
| Quoted arguments | Not supported |
| Input redirection (`<`) | Not implemented |
| Output redirection (`>`) | Not implemented |
| Append redirection (`>>`) | Not implemented |
| Command history | Not implemented |
| Background job execution | Not implemented |
| Continuous system monitoring | Not implemented |
| Process termination and control | Not implemented |

Additional implementation notes:

- The parser separates commands and arguments using spaces and tabs.
- Monitor provides a one-time system information snapshot rather than continuous updates.
- System load average should not be interpreted as a direct CPU usage percentage.
- Safe Mode uses a limited command-name blocklist and can be bypassed through other execution paths.
- Process Manager displays process information but does not provide process termination or advanced process control.

STZ Shell is intended to demonstrate core operating system functionality rather than replace established shells such as Bash or Zsh.

---

## Team & Contributions

STZ Shell was developed collaboratively as part of the Operating Systems Laboratory project at Sukkur IBA University.

Each team member contributed to different areas of the implementation and documentation.

| Team Member | Responsibilities |
|---|---|
| **Sania Mirani** | Command parsing, command execution, pipeline implementation, and Debug Mode |
| **Muhammad Taraz** | Process information, system monitoring, signal handling, and Safe Mode |
| **Shahzaib Mahar** | Project documentation, README development, and setup instructions |

The project combines these contributions into a unified command-line application demonstrating fundamental Linux operating system concepts.

---

## Academic Context

**Institution:** Sukkur IBA University  
**Course:** Operating Systems Laboratory  
**Section:** H  
**Project:** STZ Shell — Custom Linux Command-Line Shell  
**Programming Language:** C  
**Target Platform:** Linux

### Learning Objectives

The project was developed to provide practical experience with:

- Linux process management.
- System-level programming in C.
- Process creation and execution.
- Inter-process communication through pipes.
- Unix signal handling.
- Linux process information through `/proc`.
- System resource monitoring.
- Modular programming and collaborative development.

---

## Future Improvements

STZ Shell provides a foundation that can be extended with additional shell capabilities.

Potential improvements include:

- **Command History:** Maintain a record of previously executed commands.
- **Input and Output Redirection:** Support file-based input and output using shell redirection operators.
- **Background Execution:** Allow commands to execute without blocking the interactive shell.
- **Enhanced Parsing:** Introduce support for quoted strings and more advanced command syntax.
- **Advanced Process Management:** Add process control and job management capabilities.
- **Live System Monitoring:** Introduce continuously refreshing system statistics.
- **Improved Safety Controls:** Expand command validation and execution restrictions.

These improvements would help evolve the project into a more capable command-line environment while building on its existing modular architecture.

---

## Contributing

Contributions and suggestions are welcome.

To explore the project or propose improvements:

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement and test your modifications.
4. Commit your changes with a descriptive message.
5. Open a pull request.

For questions, suggestions, or potential improvements, you can also use the repository's GitHub Issues section.

---

## Acknowledgements

We acknowledge the concepts and system-level interfaces provided by the Linux and POSIX environments that make this project possible.

Special appreciation goes to the Operating Systems Laboratory at Sukkur IBA University for providing the academic foundation and practical environment for exploring operating system concepts.

---

## Repository

<p align="center">
  <a href="https://github.com/saniamirani/STZ_shell_OS_Project">
    <img src="https://img.shields.io/badge/GitHub-Explore%20Repository-black?style=for-the-badge&logo=github" alt="Explore GitHub Repository">
  </a>
</p>

**Project Repository:**  
https://github.com/saniamirani/STZ_shell_OS_Project

---

<p align="center">
  <strong>STZ Shell</strong>
  <br>
  Built with C. Powered by Linux. Driven by Systems Programming.
  <br><br>
  <sub>Sukkur IBA University · Operating Systems Laboratory · Section H</sub>
</p>
