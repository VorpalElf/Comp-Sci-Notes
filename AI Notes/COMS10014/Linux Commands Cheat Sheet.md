## Week 1: System administration

### Navigation, Files & Directories

| Command         | Flags                                                                                                                                  | Example                                                                                  | Description                                                                      |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| `ls`            | `-l`: long listing format<br>`-a`: include hidden entries (`.*`)<br>`--human-readable`: human-readable file sizes (e.g., `1K`, `234M`) | `ls -l --human-readable ~`, `ls -al ~/.ssh`, `ls /`, `ls -l /bin`, `ls ./**`, `ls *.md`  | Lists directory contents (`~` home directory, `**` recursive bash-ism)           |
| `cd`            | —                                                                                                                                      | `cd .ssh`, `cd ~/.ssh`, `cd /shared`                                                     | Changes the current working directory                                            |
| `mkdir`         | `-p`: create parent directories as needed                                                                                              | `mkdir ~/.ssh`, `mkdir softwaretools`, `mkdir project1`, `mkdir -p .github/workflows`    | Creates a new directory                                                          |
| `touch`         | —                                                                                                                                      | `touch config`                                                                           | Creates an empty file or updates its timestamp                                   |
| `cat`           | —                                                                                                                                      | `cat nigel.jpg`, `cat id_ed25519.pub >> authorized_keys`                                 | Displays file contents or concatenates/appends (`>>`) files                      |
| `less` / `more` | —                                                                                                                                      | `man ssh_config \| less`, `git log \| less`                                              | Pager program that displays text one page at a time (`q` to quit, `/` to search) |
| `tree`          | `-L <n>`: descend only `<n>` directories deep<br>`-f`: print full path prefix for each file                                            | `tree -L 1 /`, `/usr/local/bin/tree -L 1 -f /`                                           | Displays directory structure as a tree                                           |
| `which`         | —                                                                                                                                      | `which ls`                                                                               | Shows the full path of an executable command                                     |
| `echo`          | —                                                                                                                                      | `echo "Post-provision installs go here"`, `echo "${f}"`, `echo "${PATH}"`                | Prints text/strings or variable values to standard output                        |
| `wget`          | `-O <file>`: write downloaded content to `<file>`                                                                                      | `wget https://raw.githubusercontent.com/...`, `wget -O AbcDatalog-0.7.0.jar https://...` | Downloads files from the web via HTTP/HTTPS                                      |
| `mount`         | —                                                                                                                                      | `mount`                                                                                  | Displays mounted filesystems                                                     |

### Manuals & Documentation

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `man` | `-k`: search manual page names/descriptions (same as `apropos`) | `man man`, `man intro`, `man sftp`, `man scp`, `man ssh_config`, `man grep`, `man git-blame` | Opens the system manual pages (`q` to quit, `/` to search, `j`/`k` to scroll) |
| `apropos` | `-a`: require all keywords to match | `apropos git`, `apropos git -a tutorial` | Searches manual page names and descriptions for keywords |

### Users, Permissions & Privilege Escalation

| Command                   | Flags                                           | Example                                                                            | Description                                                                                                                  |
| :------------------------ | :---------------------------------------------- | :--------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `sudo`                    | —                                               | `sudo !!`, `sudo apt install sbcl`, `sudo bash`                                    | Executes a command as superuser (`root`); `sudo !!` re-runs the previous command with `sudo`; `sudo bash` opens a root shell |
| `doas` / `pk-exec` / `su` | `-c`: pass a single command string to the shell | `su -c ...`                                                                        | Alternative commands for running tasks as `root`                                                                             |
| `chmod`                   | `+x`: add execute permission                    | `chmod 600 authorized_keys`, `chmod +x myscript`, `chmod +x .git/hooks/pre-commit` | Changes file/directory access permissions (`600` = `rw-------`)                                                              |
| `chown`                   | —                                               | `chown`                                                                            | Changes the owning user and group of a file or directory                                                                     |
| `whoami`                  | —                                               | `whoami`                                                                           | Prints the current effective username                                                                                        |
| `exit`                    | —                                               | `exit`                                                                             | Exits the current shell or ends an SSH session                                                                               |

### SSH & Remote Access

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `ssh` | `-X`: enable X11 GUI forwarding<br>`-v` / `-vv` / `-vvv`: verbose debug output<br>`-i <file>`: specify identity (private key) file<br>`-p <port>`: connect to `<port>` on remote host | `ssh evelyn@imac`, `ssh -X evelyn@imac firefox`, `ssh -v ...`, `ssh -i KEYFILE ... -p 2222`, `ssh lab` | Connects to a remote machine over SSH |
| `ssh-keygen` | `-t <type>`: specify key algorithm (`ed25519`, `rsa`, etc.) | `ssh-keygen -t ed25519` | Generates an SSH public/private key pair |
| `ssh-keyscan` | `-q`: quiet mode (suppress comments)<br>`-t <type>`: specify host key type to fetch | `ssh-keyscan -q -t ed25519 localhost` | Gathers SSH public host keys to verify fingerprints |
| `scp` | — | `scp ~/.ssh/id_ed25519.pub USER@HOST:~/.ssh/` | Securely copies files between local and remote hosts over SSH |
| `sftp` / `kermit` | — | `man sftp` | Alternative file transfer utilities |

### Package Management & Building from Source

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `apt` / `apt-get` / `apt-file` | `-y`: assume "yes" to prompts (non-interactive) | `apt search 'common lisp compiler'`, `sudo apt install sbcl`, `sudo apt remove PACKAGE`, `apt info PACKAGE`, `sudo apt update`, `sudo apt upgrade`, `sudo apt-get install -y gcc`, `man apt-file` | Debian package manager for searching, inspecting, installing, removing, and updating packages (`apt-file` finds which package owns a file) |
| `dnf` / `brew` | — | — | Alternative package managers for RPM-based Linux (`dnf`) and macOS (`brew`) |
| `./configure`, `make` | — | `./configure; make; sudo make install` | Standard workflow for compiling and installing software manually from source |

### Console Text Editors

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `nano` | — | `nano FILENAME` | Beginner-friendly terminal text editor (`Ctrl+X` to exit) |
| `vim` / `vi` | — | `vimtutor`, `vim goodbye.txt` | Modal terminal text editor (`vimtutor` launches tutorial; `Esc` then `ZZ` saves and exits) |
| `emacs` | — | `emacs` (installed via `emacs-nox`) | Extensible Lisp-based terminal text editor (`Ctrl+X` then `Ctrl+C` to exit) |
| `ed` | — | `ed` | The classic line-oriented UNIX text editor |
| `mcedit` | — | `mcedit filename` | Text editor bundled with Midnight Commander (`mc`) (`Alt+0` to exit) |
| `tilde` | — | `tilde` | Terminal text editor with GUI-style `Alt`-key menus |
| `micro` | — | `micro` | Modern terminal text editor similar to `nano` |

### Services, Logs & System Inspection

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `systemctl` | `--now`: also start/stop unit immediately when enabling/disabling | `systemctl status`, `systemctl status sshd`, `systemctl start sshd`, `systemctl enable sshd`, `systemctl enable --now sshd` | Manages `systemd` services and checks unit status |
| `journalctl` | `-n <num>`: show `<num>` most recent log entries<br>`-u <unit>`: filter logs by systemd unit/service<br>`--since <time>`: show entries since timestamp<br>`--boot`: show messages from current boot | `journalctl -n 3`, `journalctl -u sshd --since '10min ago'`, `journalctl -u sshd --boot` | Queries logs from the `systemd` journal |
| `dmesg` | `-H`: human-readable timestamps and formatting | `sudo dmesg -H` | Prints kernel ring buffer / boot messages |
| `uname` | `-a`: print all system and kernel information | `uname -a` | Prints system and kernel information |
| `hostname` | — | `hostname` | Prints the system's network hostname |
| `kill` | `-HUP`: send hangup signal (`SIGHUP`) to reload config | `kill`, `/bin/kill -HUP $MAINPID` | Sends a signal to terminate or reload a process |
| `fdisk` | — | `fdisk` | Disk partition table manipulation utility |
| `halt` / `reboot` | — | `/sbin/halt`, `/sbin/reboot` | Administrative commands to shut down or reboot the machine |

### Vagrant (VM Management)

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `vagrant` | — | `vagrant up`, `vagrant ssh`, `vagrant halt`, `vagrant destroy` | Creates/starts (`up`), connects to (`ssh`), cleanly shuts down (`halt`), and deletes (`destroy`) virtual machines defined by a `Vagrantfile` |

## Week 2: POSIX fundamentals

### Pipes, Redirection & Stream Utilities

| Command / Operator | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `\|` (Pipe) | — | `ls ./** \| tr '\t' '\n' \| grep '.md'` | Feeds stdout of the left command into stdin of the right command |
| `>` / `>>` / `<` | — | `cat a > b`, `cat a >> b`, `cmd < file`, `sqlite3 test.db < myscript.sql` | Redirects stdout to overwrite a file (`>`), append to a file (`>>`), or feeds a file into stdin (`<`) |
| `<<<` (Here-string) | — | `wc -l <<< "${matches}"`, `./crackme-1 <<<';*3$'` | Feeds a string/variable directly into a command's standard input |
| `1>&2` | — | `1>&2 echo "[WARNING]: Advanced!"` | Redirects standard output (file descriptor `1`) to standard error (`2`) |
| `tr` | — | `tr '\t' '\n'`, `tr a-z A-Z` | Translates, squeezes, or deletes characters from standard input |
| `find` | `-name <pattern>`: match files by filename pattern<br>`-exec <cmd> {} \+`: execute `<cmd>` on found files | `find . -name \*.md`, `find . -name \*.md -exec sed -ie 's/Joseph/Gretchen/g' {} \+` | Searches directory hierarchies for files matching criteria |
| `wc` | `-l`: count lines only | `wc -l` | Counts lines, words, or characters/bytes |
| `printf` | — | `printf "%d match" $(wc -l <<< "${matches}")` | Formats and prints data according to a format string |
| `cut` | `-d <delim>`: use `<delim>` as field delimiter<br>`-f <list>`: select only these field numbers | `cut -d: -f1` | Extracts specific fields/columns from lines |

### Shell Scripting, Variables & Control Flow

| Construct / Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `#!` (Shebang) | — | `#!/usr/bin/env bash`, `#!/usr/bin/env python3`, `#!/bin/sh` | Placed on line 1 of a script to specify the interpreter (`env` locates it portably via `$PATH`) |
| Variables & Expansion | — | `x=5`, `"${x}"`, `${x:?x is not defined}` | Assigns variables (no spaces around `=`); expands values safely in quotes; `:?` errors if unset |
| Special Variables | — | `${0}`, `${@}`, `$?`, `${PWD}`, `${PATH}`, `${IFS}`, `EDITOR`, `CPATH` | Script name (`$0`), all arguments (`$@`), last exit status (`$?`), working dir (`$PWD`), binary search path (`$PATH`), field separator (`$IFS`), default editor (`EDITOR`), C header search path (`CPATH`) |
| Command Substitution (Splices) | — | `$(find . -name \*.md)`, `` `cmd` ``, `<(cmd)` | `$(...)` or `` `...` `` replaces itself with command output; `<(...)` provides output as a temporary file |
| `for` loop | — | `for f in $(find . -name \*.md); do echo "${f}"; done` | Iterates over a list of items/words |
| `seq` | — | `seq 1 3`, `seq 2 6` | Prints a sequence of numbers (useful for counting in `for` loops) |
| `if` / `test` / `[` / `[[` | `-gt`: numeric greater-than comparison<br>`-z`: true if string length is zero (`! -z` = non-empty) | `if [[ ! -z "${masochist}" ]]; then ... fi`, `test "${x}" -gt 3` | Conditional branching and expression evaluation |
| Functions | — | `transition() { find . -name \*.md ...; }` | Defines reusable shell functions (persisted across sessions via `~/.profile`, `~/.bashrc`, or `~/.zshrc`) |
| `source` | — | `source ~/.profile` | Reads and executes commands from another file in the current shell environment |
| `export` | — | `export PATH="${PATH}:~/.local/bin/"`, `export EDITOR=nano`, `export CPATH=/usr/local/include/unity/` | Exports variables to child processes/subshells |
| `env` | — | `env` | Inspects environment variables or runs a program in a modified environment |
| `set` | `-e`: exit immediately if a command exits with non-zero status<br>`-o pipefail`: return exit status of last failed command in a pipeline | `set -e`, `set -o pipefail` | Configures shell execution options |
| `&&` / `\|\|` | — | `cmd1 && cmd2`, `cmd1 \|\| echo "Failed"` | Logical operators: `&&` runs right command if left succeeds; `\|\|` runs right command if left fails |

### Job Control & Terminal Shortcuts

| Command / Shortcut | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `&` (Background) | — | `command &`, `java -jar AbcDatalog-0.7.0.jar &` | Suffixing a command with `&` runs it asynchronously in the background |
| `jobs` / `fg` / `bg` / `wait` | — | `jobs`, `fg`, `bg`, `wait` | Lists active/suspended jobs (`jobs`), resumes in foreground (`fg`) or background (`bg`), or waits for completion (`wait`) |
| Control Shortcuts | — | `Ctrl+C`, `Ctrl+Z`, `Ctrl+D`, `Ctrl+T` | `Ctrl+C` kills process; `Ctrl+Z` suspends process; `Ctrl+D` sends EOF (no more input); `Ctrl+T` shows status info (where supported) |

### Additional POSIX Utilities (Lecture 2 Reference List)

| Command | Flags | Category | Description |
| :--- | :--- | :--- | :--- |
| `cp` / `mv` / `rm` | `-a`: archive mode (preserve attributes & copy recursively)<br>`-r`: recursive<br>`-f`: force | File Operations | Copies (`cp`), moves/renames (`mv`), or deletes (`rm`) files and directories |
| `ln` / `install` | — | File Operations | Creates file/directory links (`ln`) or copies files while setting permissions (`install`) |
| `basename` / `file` | — | File Inspection | Strips directory paths (`basename`) or determines file type (`file`) |
| `head` / `tail` | — | File Viewing | Outputs the top (`head`) or bottom (`tail`) lines of a file |
| `sort` / `uniq` / `comm` | — | Line Processing | Sorts lines (`sort`), removes adjacent duplicates (`uniq`), or finds common lines in sorted files (`comm`) |
| `diff` / `patch` | — | File Comparison | Finds line-by-line differences (`diff`) and applies diff patches (`patch`) |
| `tee` / `xargs` / `yes` | — | Stream Helpers | Duplicates stdout to a file (`tee`), builds command lines from stdin (`xargs`), or repeatedly outputs `y` (`yes`) |
| `tar` / `gz` (`gzip`) | — | Archiving & Compression | Archives files into a tarball (`tar`) or compresses files (`gz`) |
| `df` / `du` / `dd` | — | Disk & Storage | Reports free disk space (`df`), directory space usage (`du`), or performs bulk raw disk/tape copies (`dd`) |
| `ps` / `trap` / `crontab` | `aux`: show all running processes for all users | Processes & Scheduling | Lists running processes (`ps aux`), catches signals in scripts (`trap`), or schedules periodic jobs (`crontab`) |
| `screen` / `tmux` / `stty` | — | Terminal Management | Terminal session multiplexers (`screen`, `tmux`) and terminal line configuration (`stty`) |
| `read` / `bc` / `perl` | — | Input, Math & Scripting | Reads user input (`read`), command-line math calculator (`bc`), and general-purpose scripting (`perl`) |
| `finger` / `wall` / `sendmail` | — | Users & Messaging | Checks logged-in users (`finger`), broadcasts terminal messages (`wall`), or sends command-line email (`sendmail`) |

## Week 3: Regular expressions

### Text Searching & Processing Tools

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `grep` | `-i`: case-insensitive matching<br>`-v`: invert match (print non-matching lines)<br>`-c`: print count of matching lines<br>`-o`: print only the matched substring<br>`-w`: match whole words only<br>`-H`: print filename with each match<br>`-R`: recursively search directories<br>`-E`: use Extended Regular Expressions (ERE)<br>`-P`: use Perl-Compatible Regular Expressions (PCRE) | `grep -iH joseph "${f}"`, `grep -ic '\(.\)\1' /usr/share/dict/words`, `grep -wo PATTERN FILE`, `grep -v PATTERN`, `grep -E`, `grep -R sshd /var/log/` | Searches text/files for matching regex patterns |
| `rg` (`ripgrep`) | — | — | Faster modern alternative to `grep` |
| `sed` / `gsed` | `-n`: suppress automatic printing of pattern space<br>`-e <script>`: add script/expression to commands<br>`-i`: edit files in-place<br>`-E`: use Extended Regular Expressions (ERE) | `sed -ie 's/Joseph/Gretchen/g'`, `sed -n '/pattern/p'`, `sed 'y/ABCDEF/abcdef/'`, `gsed 's/\(.\)\1/\U\1\1/g'` | Stream editor for filtering and transforming text (`s/src/dst/flags` with `g` global / `i` case-insensitive; `y/src/dst/` transliterate; `/re/p` print matching lines; GNU `sed` supports `\U` uppercase) |
| `awk` | `-F <fs>`: set input field separator | `awk -F, '{print $1}' < receipt`, `awk -F, 'BEGIN {sum=0} $2~/^[0-9]/ {sum+=$2} END {print sum}'` | Pattern scanning and structured text processing language (`$0` whole line, `$1`/`$2` fields, `BEGIN{}`/`END{}` blocks, `/re/` line filter, `$2~/re/` or `$2!~/re/` field regex match) |
| `column` | `-t`: determine columns and create a table<br>`-s <sep>`: specify column delimiter characters | `column -ts,` | Formats input into aligned columns |
| `raku` | — | `raku` | Modern sister language to Perl featuring PEG grammars and advanced regex support |

### POSIX Regular Expressions (BRE vs. ERE/PCRE)

| Syntax (BRE / ERE) | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `.` | — | `brian.`, `^..$` | Matches any single character (except newline) |
| `^` / `$` | — | `^R`, `j$`, `^$` | Anchors match to the start (`^`) or end (`$`) of a line/string |
| `[...]` / `[^...]` | — | `[nigel]`, `[^nigel]`, `[a-z0-9]`, `[[:alpha:]]` | Bracket expression: matches any one character in the set/range, or negated (`[^...]`) if starting with `^` |
| `*` | — | `a*`, `.*` | Matches the preceding element zero or more times (greedy by default) |
| `\+` / `+` | — | `squ\(ee\)\+` | Matches the preceding element one or more times (escaped `\+` in POSIX BRE; unescaped `+` in ERE/PCRE) |
| `\?` / `?` | — | `colou\?r` | Matches the preceding element zero or one time (optional; escaped `\?` in POSIX BRE; unescaped `?` in ERE/PCRE) |
| `\{n,m\}` / `{n,m}` | — | `squ\(e\{2\}\)\+`, `\(.\)\{2,3\}`, `[0-9]{1,4}` | Quantifier matching exact count (`{n}`), at least (`{n,}`), or range (`{n,m}`) of repetitions |
| `\(\)` / `()` | — | `\(.\)`, `^t\(.*\)` | Groups expressions into a single unit and captures the matched substring |
| `\1` – `\9` | — | `\(.\)\1`, `\([[:alpha:]]\+\) \1 \1` | Backreference matching the exact text captured by the $n$-th group |
| `\|` / `|` | — | `\(way\|day\)` | Alternation matching either the left or right expression (escaped `\|` in BRE; unescaped `|` in ERE/PCRE) |
| `&` (in `sed` replacement) | — | `s/.*day.*/& day/` | Inserts the entire substring matched by the source regex into the `sed` replacement |

## Weeks 4 & 5: Git basics & Collaborating using Git

### Setup, Core Loop & History Inspection

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `git config` | `--global`: write to user-wide `~/.gitconfig` instead of local repo | `git config --global user.name "NAME"`, `git config --global user.email "EMAIL"`, `git config --global pull.rebase false` (or `true`) | Configures Git identity and default `pull` strategy (merge vs. rebase) |
| `git init` | — | `git init`, `git init .` | Initializes a new empty Git repository in the current directory (creates `.git/`) |
| `git status` | — | `git status` | Shows working tree status (untracked, modified, staged, or conflicted files, plus branch tracking status) |
| `git add` | — | `git add hello.txt`, `git add .` | Stages specific files or all new/modified files (`.`) for commit |
| `git commit` | `-m <msg>`: specify commit message inline<br>`-a`: auto-stage all modified/deleted tracked files<br>`--no-verify`: bypass pre-commit/commit-msg hooks | `git commit`, `git commit -m "Message"`, `git commit -a`, `git commit -am "Message"`, `git commit --no-verify` | Records staged changes to repository history |
| `git log` | — | `git log`, `git log \| less` | Displays the commit history (commit hashes, authors, dates, and messages) |
| `git diff` | — | `git diff`, `git diff [commitID] hello.txt` | Shows line-by-line differences between working directory, index, or specific commits |
| `git restore` | `-s <tree>`: restore working tree files from `<tree>`/commit | `git restore main.c`, `git restore -s [commitID] hello.txt` | Discards uncommitted working directory changes or restores a file from a specific commit |
| `git checkout` | — | `git checkout [commitID]`, `git checkout master` (or `main`) | Switches branches or inspects an older commit in detached HEAD state |
| `git revert` | — | `git revert [commitID]` | Safely undoes a commit by creating a new commit that reverses its changes |
| `git reset` | `--hard`: reset index and working tree (discards all local changes) | `git reset [commitID]`, `git reset --hard [commitID]` | Moves the current branch `HEAD` back to an earlier commit |

### Branching, Remotes & Collaboration

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `git branch` | `-a`: list both local and remote-tracking branches<br>`-d`: delete a branch (only if fully merged)<br>`-D`: force-delete a branch even if unmerged | `git branch`, `git branch -a`, `git branch notesapp`, `git branch -d docs`, `git branch -D badidea` | Lists, creates, or deletes branches |
| `git switch` | — | `git switch notesapp`, `git switch master` (or `main`) | Switches to an existing branch |
| `git merge` | — | `git merge notesapp` | Merges the specified branch's history into the currently active branch |
| `git clone` | — | `git clone git@github.com:USER/REPO.git` | Clones an existing remote repository (via SSH or HTTPS) into a new local directory |
| `git remote` | — | `git remote add origin [URL]`, `git remote show origin` | Manages remote repository connections (`add` links a remote, `show` inspects remote branches and tracking rules) |
| `git fetch` | — | `git fetch` | Downloads commits, files, and refs from a remote repository without modifying local branches |
| `git pull` | — | `git pull` | Fetches and integrates remote changes into the current branch (`merge` or `rebase` depending on config) |
| `git push` | `--set-upstream` / `-u`: set upstream tracking reference<br>`--force`: overwrite remote branch history | `git push`, `git push --set-upstream origin develop`, `git push -u origin master`, `git push --force origin BRANCHNAME` | Uploads local committed updates to a remote repository |
| `git format-patch` | — | `git format-patch origin/main` | Generates `.patch` files representing commits on your branch not yet in `origin/main` (for email/offline collaboration) |
| `git apply` / `git am` | — | `git apply [patchfile]`, `git am [patchfile]` | Applies a patch file to working directory files (`git apply`) or applies it directly as a commit (`git am`) |

### Timeline Editing & Object Recovery

| Command | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `git rebase` | `-i`: interactive rebase (`pick`/`reword`/`edit`/`squash`/`drop`)<br>`--onto <newbase>`: transplant/remove commit ranges<br>`--continue`: resume rebase after conflict resolution<br>`--abort`: cancel rebase and restore original branch<br>`--skip`: discard current conflicting commit | `git rebase master`, `git rebase origin/main`, `git rebase -i HEAD^7`, `git rebase --onto master~5 master~3 master`, `git rebase --continue`, `git rebase --abort`, `git rebase --skip` | Re-plays local commits onto a new base commit or edits commit history |
| `git reflog` | — | `git reflog` | Displays the reference log of where `HEAD` and branch pointers have pointed (useful for recovering lost commits after a rebase) |
| `git cherry-pick` | — | `git cherry-pick [commitID]` | Applies the changes introduced by an existing commit onto the current branch as a new commit |
| `git cat-file` | `-p`: pretty-print object contents based on object type | `git cat-file -p [objectID]` | Inspects the contents and structure of raw Git objects stored in `.git/objects` |
| `git gc` | — | `git gc` | Runs Git garbage collection to compress object files and prune unreachable/dangling commits |

## Week 7: Testing

### Compilation, Build Systems & Automated Hooks

| Command / Tool | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `gcc` | `-o <file>`: specify output executable filename<br>`-I <dir>`: add `<dir>` to header include search path<br>`-l <lib>`: link against library `<lib>`<br>`-D<macro>=<val>`: define preprocessor macro (e.g., `-DNDEBUG=1` disables `assert()`)<br>`-g`: generate debug symbols<br>`-O0`: disable compiler optimizations | `gcc main.c -o program`, `gcc -I /usr/local/include/unity/ -o tests test.c -l unity`, `gcc -DNDEBUG=1 ...`, `gcc -g -O0 -o badcode valgrinddemo.c` | GNU C compiler for building programs, tests, and debug binaries |
| `cmake` | — | `cmake .`, `sudo make install` | Cross-platform build system generator; `cmake .` generates Makefiles in the current directory before compiling/installing |
| `.git/hooks/pre-commit` | — | `chmod +x .git/hooks/pre-commit` | Executable script in `.git/hooks/` triggered automatically before `git commit`; aborts the commit if it exits with a non-zero status |
| `afl` / `lean` | — | — | Tools mentioned for automated fuzz testing (`afl`, American Fuzzy Lop) and formal verification / proof assistance (`lean`) |

## Week 8: Debugging

### System Call Tracing, Dynamic Analysis & Binary Inspection

| Command / Tool | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `strace` | `-e <expr>`: trace only specified system calls<br>`-p <pid>`: attach to running process `<pid>` | `strace ls`, `strace -e open,openat ls`, `strace -p [pid]` | Intercepts and displays OS-level system calls made by a process |
| `ltrace` / `dtrace` | — | `ltrace ./crackme-1 <<<';*3$'` | Intercepts and displays dynamic library function calls (e.g., `puts`, `strcmp`); `dtrace` is the macOS/BSD equivalent |
| `valgrind` | `--leak-check=yes`: show detailed memory leak summary | `valgrind --leak-check=yes ./badcode` | Dynamic analysis and profiling suite; default `memcheck` tool detects memory leaks and invalid memory reads/writes (other tools: `cachegrind`, `callgrind`, `helgrind`, `drd`, `massif`) |
| `strings` | `-d`: scan only initialized data sections of object files | `strings -d ./crackme-1` | Extracts printable ASCII character strings from compiled binaries |
| `objdump` | — | `objdump` | Extracts disassembly and compiled instructions/headers from binary object files and executables |

### GDB (GNU Debugger) Commands

| Command (Shortcut) | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `gdb` | `-p <pid>`: attach to running process `<pid>` | `gdb ./badcode`, `gdb -p [pid]` | Launches the GNU Debugger on an executable or attaches to a running process (`lldb` is the macOS/BSD equivalent) |
| `run` (`r`) | — | `run`, `r <<<';*3$'` | Starts executing the loaded program inside GDB (supports input redirection) |
| `break` (`b`) | — | `break tennumbers`, `b main` | Sets a breakpoint at a function name, line number, or memory address |
| `info` (`i`) | — | `info functions`, `i r` | Inspects program state (`info functions` lists defined functions; `i r` displays CPU register values) |
| `step` (`s`) / `stepi` (`si`) | — | `step`, `s`, `si` | `step` advances to the next source line (stepping *into* function calls); `stepi` advances by a single machine instruction |
| `next` (`n`) | — | `next`, `n` | Advances to the next source line in the current function, stepping *over* subroutine/library calls |
| `print` (`p`) / `set var` | — | `print x`, `p x[0]`, `p x[6] = 100`, `set var x[4]=30` | Evaluates and prints expressions/variables (`print`/`p`), or modifies variable values live in memory (`set var`) |
| `list` / `disas` | — | `list`, `disas` | `list` shows surrounding source code context; `disas` disassembles the current function into assembly instructions |
| `continue` (`c`) / `jump` | — | `continue`, `jump [line]` | `continue` resumes program execution until the next breakpoint; `jump` jumps execution directly to a specified source line |
| `edit` | — | `edit` | Opens the current source file in your `$EDITOR` at the active execution line |
| `apropos` / `help` / `quit` (`q`) | — | `apropos [term]`, `help [command]`, `quit` | Searches GDB commands (`apropos`), views command docs (`help`), or exits GDB (`quit`) |

## Week 9: SQL

### SQLite CLI & SQL Schema/Data Commands

| Command / Statement | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `sqlite3` | — | `sqlite3 test.db`, `sqlite3 < myscript.sql`, `sqlite3 test.db < myscript.sql` | Launches the interactive SQLite shell (in-memory if no filename given, or persistent file `test.db`), or executes a `.sql` script via stdin redirection |
| `.tables` | — | `.tables` | SQLite dot-command that lists all existing tables in the current database |
| `PRAGMA foreign_keys` | — | `PRAGMA foreign_keys = ON;` | Enables enforcement of foreign key constraints in SQLite (off by default) |
| `CREATE TABLE` | — | `CREATE TABLE degree (degreeID INTEGER UNIQUE PRIMARY KEY, name TEXT, school TEXT, durationYears INTEGER);` | Defines a new database table with columns, data types (`INTEGER`, `TEXT`), and constraints (`UNIQUE`, `PRIMARY KEY`, composite `PRIMARY KEY(a, b)`, `FOREIGN KEY(col) REFERENCES other_table(pk)`) |
| `DROP TABLE` | — | `DROP TABLE IF EXISTS tablename;` | Deletes a table (and its data) if it exists; drop referencing tables before referenced tables |
| `INSERT INTO` | — | `INSERT INTO degree VALUES (1001, 'Computer Science', 'COMS', 3), (1002, 'Mathematics', 'MATH', 4);` | Inserts one or multiple rows/records into a table |
| `SELECT` | — | `SELECT * FROM degree;` | Queries and prints rows/columns from a table (`*` selects all columns) |

## Week 10: More SQL

### SQL Constraints, Queries, Joins & Transactions

| Clause / Statement | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `ATTACH DATABASE` | — | `ATTACH DATABASE 'Elections.db' AS elections;` | Attaches another SQLite database file to the current interactive session |
| Column Constraints & Types | — | `TEXT`, `INTEGER`, `REAL`, `BLOB`, `NUMERIC`, `NULL`, `NOT NULL`, `DEFAULT 1`, `CHECK(length(shortname) <= 10)` | SQLite type affinities and column constraints (`NOT NULL` forbids nulls, `DEFAULT` sets fallback value, `CHECK` validates conditions) |
| `SELECT ... AS` | — | `SELECT CustomerID, FirstName AS Name FROM Customer;` | Selects specific columns and assigns column/table aliases with `AS` |
| `WHERE` Operators | — | `WHERE Country = 'France' AND City = 'Paris'`, `WHERE Email LIKE '%yahoo%'`, `WHERE Country IN ('France','Germany')`, `WHERE Company IS NOT NULL` | Filters rows before grouping (`AND`/`OR`, `<`/`>`/`=`, `LIKE` wildcard `%`, `IN (...)` set membership, `IS NULL` / `IS NOT NULL`) |
| `ORDER BY` / `LIMIT` | — | `SELECT ... FROM Customer ORDER BY FirstName DESC LIMIT 10;` | Sorts results ascending (`ASC`, default) or descending (`DESC`), and caps output row count (`LIMIT`) |
| Aggregate Functions | — | `count(*)`, `avg(col)`, `sum(col)`, `min(col)`, `max(col)`, `round(val, 2)` | Summarizes values across rows or groups (`round` rounds floating-point results) |
| `GROUP BY` / `HAVING` | — | `SELECT count(CustomerId) AS NoCustomers, Country FROM Customer GROUP BY Country HAVING NoCustomers > 2;` | Groups rows sharing column values (`GROUP BY`) and filters the resulting groups (`HAVING`) |
| `JOIN` Types | — | `FROM a JOIN b ON a.id = b.id`, `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, `CROSS JOIN`, `SELF JOIN` | Combines rows from multiple tables (`INNER` matches only; `LEFT`/`RIGHT`/`FULL` preserve unmatched rows with `NULL`s; `CROSS` Cartesian product; `SELF JOIN` aliases the same table twice) |
| Sub-queries & Temp Tables | — | `SELECT ... FROM (SELECT ...);`, `CREATE TEMPORARY TABLE AS SELECT ...;` | Nests a `SELECT` inside `FROM` (or `WHERE`) as a derived table, or creates a session-scoped temporary table |
| `UNION` / `UNION ALL` | — | `SELECT ... UNION SELECT ...;` | Combines the result sets of two or more `SELECT` queries vertically |
| `ALTER TABLE` / `UPDATE` | — | `ALTER TABLE ...;`, `UPDATE tbl SET col = val WHERE cond;` | Modifies table schema (`ALTER TABLE`) or updates existing rows (`UPDATE`) |
| `ON CONFLICT` (Upsert) | — | `INSERT INTO vocabulary(word) VALUES('jovial') ON CONFLICT(word) DO UPDATE SET count=count+1;` | Handles uniqueness/primary-key conflicts during `INSERT` by updating the existing row |
| `BEGIN` / `END TRANSACTION` | — | `BEGIN TRANSACTION; ... END TRANSACTION;` | Wraps multiple SQL statements into an atomic ACID transaction (`COMMIT` / `ROLLBACK`) |

## Week 11: Datalog

### CLI Interpreters & Logic Programming Syntax

| Command / Construct | Flags | Example | Description |
| :--- | :--- | :--- | :--- |
| `java` | `-jar <file>`: execute a runnable JAR archive | `java -jar AbcDatalog-0.7.0.jar &` | Launches the Java-based AbcDatalog GUI interpreter (`ssh -X` required over SSH) |
| `swipl` | — | `swipl` | Launches the SWI-Prolog command-line interpreter (supports Datalog/Prolog rules and queries) |
| Facts (Horn Clauses) | — | `parent(pugsley, gomez).`, `directreport('Inah Omoronyia', 'Matthew Edwards').` | Ground predicates declaring known truths; atoms start lowercase or in single quotes `'...'` |
| Rules (`:-`) | — | `grandparent(X, Z) :- parent(X, Y), parent(Y, Z).`, `sibling(X, Y) :- parent(Z, X), parent(Z, Y), X != Y.` | Deduces new relationships (`Head :- Body1, Body2.`); variables start with uppercase or `_`; `!=` checks inequality |
| Recursive Rules | — | `ancestor(X, Y) :- parent(X, Y). ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).` | Defines transitive/recursive traversal over trees and hierarchies (e.g., management chains, delegation) |
| Queries (`?-`) | — | `?- manages(X, 'Matthew Edwards').`, `?- sibling(rudy, X).` | Queries the knowledge base for truth values (`true.`) or matching variable bindings |
| Prepared Statements (C SQLite) | — | `sqlite3_prepare_v2(db, "SELECT * WHERE id = ?", -1, &stmt, 0);`, `sqlite3_bind_text(...)` | Parameterizes SQL queries in application code to prevent SQL injection vulnerabilities |