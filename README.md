# pipex

*This project has been created as part of the 42 curriculum by feazeved.*

pipex reproduces the shell pipeline `< infile cmd1 | cmd2 > outfile` in C, using `fork`, `pipe`, `dup2` and `execve`.

## Usage

```bash
make
./pipex infile "cmd1" "cmd2" outfile
```

`mandatory/` holds the subject's mandatory part and `bonus/` its bonus part.
