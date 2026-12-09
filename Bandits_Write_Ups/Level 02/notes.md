# Bandit Level 2 -> 3

**Concept:** How to handle files with spaces and dashes in the name

**Command:**
cat -- "--spaces in this filename--"

**Lesson:**
- Linux splits on spaces. Without quotes, it sees 4 different files.
- `--` tells the command: what comes next is a filename, not an option.
- Quotes `" "` keep the full name as one file.
- Without both, you get `No such file or directory`.
