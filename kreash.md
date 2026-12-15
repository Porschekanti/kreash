# How `kreash.c` Works

`kreash` is a basic command-line shell written in C. It works by repeating three steps in a loop: reading a line of input, breaking it into words, and running the command.

## 1. Main Setup (`main`)
* **Mode Check:** If you run `./kreash` with no arguments, it reads from the keyboard and prints the `kreash> ` prompt. If you pass one filename (`./kreash file.txt`), it reads commands from that file without printing prompts. If you pass more than one file or a file that doesn't exist, it prints an error and exits.
* **Default Path:** Before the loop starts, `init_path()` puts `/bin` into the `search_paths` array so the shell knows where to find standard programs like `ls`.
* **Reading Input:** The `while (1)` loop uses `getline()` to read one line at a time until the user types `exit` or reaches the end of the input (Ctrl+D).

## 2. Parsing the Input (`parse_line`)
* **Splitting Words:** `strsep()` splits the input line wherever it sees spaces, tabs, or newlines. Empty tokens (from extra spaces or tabs) are skipped, and the words are stored in an `args` array ending with `NULL`.
* **Checking Syntax:** The function checks `args[0]` (the command name) to see if it is a built-in command (`exit`, `cd`, or `path`) and verifies that it has the right number of arguments. If the arguments are wrong, it marks the command as a syntax error.

## 3. Running Commands (`execute_command`)
Depending on what `parse_line()` found, the shell runs one of the following:

* **Built-in Commands** (run directly inside the shell process):
  * `exit`: Frees memory and calls `exit(0)` to close the shell.
  * `cd`: Calls `chdir()` to change the current directory.
  * `path add <dir>`: Shifts existing paths to the right and puts the new directory at index `0` so it gets searched first.
  * `path remove <dir>`: Finds the matching directory in `search_paths`, frees its memory, and shifts the remaining paths left.
  * `path clear`: Frees all stored directories and sets the path count to `0`.

* **External Commands** (`exec_external`):
  1. **Find the Program:** Loops through `search_paths` in order, combines each directory with the command name (like `/bin/ls`), and checks if it is executable using `access(full_path, X_OK)`.
  2. **Create a Process:** Calls `fork()` to create a child process.
  3. **Run the Program:** In the child process, `execv()` replaces the shell copy with the target program. Meanwhile, the parent shell calls `waitpid()` to pause until the child finishes.

## 4. Errors and Memory Cleanup
* **Errors:** Whenever anything goes wrong (bad syntax, unknown command, failed `chdir`), `print_error()` writes `"An error has occurred\n"` to `stderr`.
* **Memory:** `strdup()` allocates memory when adding paths, and `free()` cleans up those strings and the `getline()` buffer when paths are removed or when the shell exits.