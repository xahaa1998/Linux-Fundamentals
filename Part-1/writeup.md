# Linux Fundamentals Part 1

## Task 1: Who are you on this machine?

Commands practiced:
- whoami 
- echo prints exact text i wrote

## Task 2: Linux Navigation

Commands practiced:
- ls lists the folders in the particular forlder
- cd move to the files 
- cat shows what is in that particular file
- pwd which tells me where directory i am in 


# Linux Fundamentals Part 1 – TryHackMe

## Introduction

This write-up documents my learning and practical exercises from the TryHackMe Linux Fundamentals Part 1 room. I learned basic Linux commands, terminal navigation, file searching, and combining commands using operators and redirection.

## Task 1: Who Are You on This Machine?

### Commands Practiced

**1. `whoami`**

Displays the username of the currently logged-in user.

**2. `echo`**

Displays text in the terminal.

Example:

```bash
whoami
echo "TryHackMe"
```

Output of the second command:

```text
TryHackMe
```

### What I Learned

I learned that Linux commands are instructions given to the operating system through the terminal. The output is the information returned after executing a command.

## Task 2: Move Around Without Ever Touching a Mouse

### Commands Practiced

| Command | Explanation |
|---|---|
| `ls` | Lists files and folders in the current directory. |
| `cd` | Changes the current directory. |
| `cat` | Displays the contents of a file. |
| `pwd` | Shows the current working directory. |

Additional commands:

```bash
cd /
cd ~
cd ..
```

### What I Learned

Linux organizes files and directories in a hierarchical structure. I learned how to navigate between directories, list their contents, and read files using the terminal.

## Task 3: Never Search for Things by Hand Again

### Commands Practiced

**1. `find`**

Searches for files and directories by name or other conditions.

Example:

```bash
find -name passwords.txt
```

**2. `grep`**

Searches for specific text inside files.

Practical exercise:

```bash
cd /home/tryhackme
grep "THM" access.log
```

### What I Learned

I learned that searching through large files manually is inefficient. The `grep` command helps locate important text quickly, while `find` helps locate files.

## Task 4: Combine Commands and Capture Their Output

### Linux Operators

| Operator | Explanation |
|---|---|
| `&` | Runs a command in the background. |
| `&&` | Runs the next command only if the previous command succeeds. |
| `>` | Redirects output into a file, overwriting existing content. |
| `>>` | Redirects output into a file without overwriting existing content. |

### Practical Exercises

**1. Create a file and save text:**

```bash
echo "TryHackMe" > thm
```

**2. Append additional text:**

```bash
echo "thm" >> thm
```

**3. Read the file:**

```bash
cat thm
```

Expected output:

```text
TryHackMe
thm
```

### What I Learned

I learned how to redirect command output into files. The `>` operator replaces existing content, whereas `>>` adds new content at the end.

## Task 5: Practical Review

This room's practical exercises helped me understand how Linux commands work together.

Commands reviewed:

```bash
whoami
echo "Hello World"
pwd
ls
ls -l
ls -la
cd /
cd ~
cd ..
cat filename
find -name filename
grep "THM" access.log
echo "TryHackMe" > thm
echo "thm" >> thm
```

## Conclusion

Completing Linux Fundamentals Part 1 improved my understanding of the Linux command-line interface. I learned how to identify the current user, navigate directories, read files, search for information, and redirect command output.

These skills provide a foundation for further Linux learning and cybersecurity practice.

## Screenshots

Practical exercise screenshots are stored in the `screenshots` folder.

- Task 1: User identification and text output
- Task 2: Directory navigation
- Task 3: Searching for a flag
- Task 4: Command operators and output redirection
- Completion: TryHackMe room progress
