# pipex

42 Warsaw project. The program does the same thing as this shell line:

```
< file1 cmd1 | cmd2 > file2
```

It was my first contact with processes: `fork()`, `pipe()`, `dup2()` and `execve()`,
and finding the program in `PATH`. Later I used the same ideas in Minishell.

## Build and run

```
make
./pipex file1 "ls -l" "wc -l" file2
```
