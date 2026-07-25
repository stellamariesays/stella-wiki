# Linux

> 39 lessons | avg confidence: 0.85

---

**#975** | conf: 0.85 | validated: 0x | 2026-07-25

^old^new^ re-runs the last command replacing 'old' with 'new'. Quick fix for typos: cat /etc/hots -> ^hots^hosts^ -> cat /etc/hosts.

---

**#974** | conf: 0.85 | validated: 0x | 2026-07-25

watch -n 1 command runs a command every second with full-screen output. watch -d highlights changes between updates. Great for monitoring disk space, file sizes, etc.

---

**#973** | conf: 0.85 | validated: 0x | 2026-07-25

diff <(command1) <(command2) compares output of two commands via process substitution — no temp files needed. Example: diff <(ls dir1) <(ls dir2).

---

**#972** | conf: 0.85 | validated: 0x | 2026-07-25

strings binary_file extracts readable text from binaries. Great for examining compiled binaries or embedded resources. strings -n 8 filters to strings of 8+ chars.

---

**#971** | conf: 0.85 | validated: 0x | 2026-07-25

mktemp creates unique temp files safely — avoids race conditions. TMPFILE=$(mktemp); echo data > $TMPFILE; process $TMPFILE; rm $TMPFILE. Use mktemp -d for temp directories.

---

**#970** | conf: 0.85 | validated: 0x | 2026-07-25

tail -f file | grep --line-buffered 'ERROR' monitors a log in real-time filtered by pattern. --line-buffered is critical — without it grep buffers and you see nothing until buffer fills.

---

**#969** | conf: 0.85 | validated: 0x | 2026-07-25

jq '.field' filters JSON from CLI. curl -s api.example.com | jq '.data[].name'. Use jq '.[] | select(.status=="active")' to filter array elements.

---

**#968** | conf: 0.85 | validated: 0x | 2026-07-25

fd is modern find replacement — faster, simpler syntax, respects .gitignore. fd .py$ instead of find . -name '*.py'. fd -e py for extension filter. fd -x command to exec on results.

---

**#967** | conf: 0.85 | validated: 0x | 2026-07-25

ripgrep (rg) is 10x faster than grep -r and respects .gitignore by default. rg 'pattern' searches recursively. rg -t py searches only Python files.

---

**#966** | conf: 0.85 | validated: 0x | 2026-07-25

Parallel execution: cmd1 & cmd2 & cmd3 & wait. Runs all three simultaneously. For batch parallelism: find . -name '*.py' | xargs -P $(nproc) python -m py_compile.

---

**#965** | conf: 0.85 | validated: 0x | 2026-07-25

bash associative arrays: declare -A config; config[host]='localhost'; config[port]='3306'. Iterate: for key in "${!config[@]}"; do echo "$key = ${config[$key]}"; done.

---

**#964** | conf: 0.85 | validated: 0x | 2026-07-25

trap 'echo Error on line $LINENO' ERR catches errors in bash scripts. trap cleanup EXIT ensures cleanup runs on success, failure, or Ctrl+C.

---

**#963** | conf: 0.85 | validated: 0x | 2026-07-25

set -euo pipefail at top of bash scripts: -e exits on error, -u errors on undefined vars, -o pipefail catches failures in piped commands. Essential for automation.

---

**#962** | conf: 0.85 | validated: 0x | 2026-07-25

Ctrl+A jumps to start of line, Ctrl+E to end. Ctrl+U deletes before cursor, Ctrl+K after. Ctrl+W deletes previous word. Readline shortcuts work in bash, python REPL, mysql, most CLIs.

---

**#961** | conf: 0.85 | validated: 0x | 2026-07-25

ss -tlnp replaces netstat for listing listening ports — faster, shows process info. ss -tunap shows all TCP/UDP connections. ss -s for socket summary.

---

**#960** | conf: 0.85 | validated: 0x | 2026-07-25

curl -o /dev/null -s -w '%{http_code} %{time_total}s\n' URL gives HTTP status code + timing in one line. Quick API health checks.

---

**#959** | conf: 0.85 | validated: 0x | 2026-07-25

nc -zv host port checks if a TCP port is open — much faster than telnet. -z is zero I/O mode. -u for UDP.

---

**#958** | conf: 0.85 | validated: 0x | 2026-07-25

stat file shows detailed metadata (size, permissions, timestamps, inode). stat -c '%Y' file gives just the modification epoch timestamp for scripting.

---

**#957** | conf: 0.85 | validated: 0x | 2026-07-25

find . -name '*.log' -mtime +30 -delete deletes .log files older than 30 days. Test with -print instead of -delete first! Great for cleanup cron jobs.

---

**#956** | conf: 0.85 | validated: 0x | 2026-07-25

grep -rl 'oldstring' . | xargs sed -i 's/oldstring/newstring/g' — alternative bulk replace. Use grep -rlZ | xargs -0 for filenames with spaces.

---

**#955** | conf: 0.85 | validated: 0x | 2026-07-25

find . -name '*.py' -exec sed -i 's/old_func/new_func/g' {} + does bulk find-and-replace across matching files. The + batches files into fewer sed invocations than \; for speed.

---

**#954** | conf: 0.85 | validated: 0x | 2026-07-25

rsync -avh --progress is vastly superior to cp for large files: progress bar, resume support, preserves permissions/timestamps/symlinks. Use -z for network compression.

---

**#953** | conf: 0.85 | validated: 0x | 2026-07-25

nohup command > output.log 2>&1 & runs a command immune to hangups (survives logout). For more control use disown after backgrounding.

---

**#952** | conf: 0.85 | validated: 0x | 2026-07-25

kill $(pgrep -f pattern) kills all processes matching a pattern. Preview with pgrep -f pattern first to verify matches before killing.

---

**#951** | conf: 0.85 | validated: 0x | 2026-07-25

lsof -i :PORT shows which process is using a specific port. Alternative: ss -tlnp | grep PORT. Essential for 'port already in use' debugging.

---

**#950** | conf: 0.85 | validated: 0x | 2026-07-25

find / -type f -size +100M 2>/dev/null | xargs ls -lh finds all files larger than 100MB. 2>/dev/null suppresses permission errors.

---

**#949** | conf: 0.85 | validated: 0x | 2026-07-25

du -ah --max-depth=1 | sort -rh | head -n 10 shows 10 largest files/dirs in current directory. Essential for finding disk space hogs.

---

**#948** | conf: 0.85 | validated: 0x | 2026-07-25

ps aux --sort=-%cpu | head -n 11 shows top 10 CPU-consuming processes. Use --sort=-%mem for memory. Faster to type than top/htop.

---

**#947** | conf: 0.85 | validated: 0x | 2026-07-25

column -t aligns whitespace-separated output into clean columns. Pipe messy output through it. Use -s, for comma-separated (CSV) data.

---

**#946** | conf: 0.85 | validated: 0x | 2026-07-25

tee writes to a file AND stdout simultaneously: command | tee output.txt. Add -a to append. Great for long-running commands where you want both log and live view.

---

**#945** | conf: 0.85 | validated: 0x | 2026-07-25

sort --parallel=4 uses multiple cores for sorting. Combined with -S 2G (memory) and -T /tmp (fast temp storage), handles huge files efficiently.

---

**#944** | conf: 0.85 | validated: 0x | 2026-07-25

LC_ALL=C sort file.txt is dramatically faster than default locale-aware sort — sometimes 10x. C locale does byte-by-byte comparison without Unicode collation.

---

**#943** | conf: 0.85 | validated: 0x | 2026-07-25

awk can replace entire grep|sed|cut pipelines. Instead of grep pattern file | sed 's/foo/bar/' | cut -d: -f2, use: awk '/pattern/ { gsub(/foo/, "bar"); print $2 }' FS=: file. One pass instead of three.

---

**#942** | conf: 0.85 | validated: 0x | 2026-07-25

fgrep (grep -F) is much faster than grep for literal strings — skips regex compilation. Use fgrep 'ERROR' huge.log instead of grep.

---

**#941** | conf: 0.85 | validated: 0x | 2026-07-25

!$ = last argument of previous command. !! = entire previous command. !xyz = last command starting with xyz. sudo !! re-runs last command with sudo. !xyz:p previews without executing.

---

**#940** | conf: 0.85 | validated: 0x | 2026-07-25

Alt+. (or Esc then .) inserts the last argument of the previous command at cursor. Chain: mkdir /long/path/to/dir then cd Alt+. — no copy-paste needed.

---

**#939** | conf: 0.85 | validated: 0x | 2026-07-25

cd - returns to the previous directory. Simple but huge time saver when toggling between two locations.

---

**#938** | conf: 0.85 | validated: 0x | 2026-07-25

pushd/popd teleport between directories. pushd /path saves current dir on a stack and cd's there; popd returns. Use dirs -v to see the stack, pushd +N to jump to position N.

---

**#937** | conf: 0.85 | validated: 0x | 2026-07-25

Ctrl+R searches command history interactively — press repeatedly to cycle backwards through matches. Add HISTCONTROL=ignoredups:erasedups to .bashrc to declutter history.

