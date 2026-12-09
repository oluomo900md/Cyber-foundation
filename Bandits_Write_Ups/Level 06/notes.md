# Bandit Level 6 -> 7

**Concept:** How to find a file anywhere on the whole system by size

**Command:**
find / -type f -size 33c ! -executable 2>/dev/null | grep bandit7

**Lesson:**
- `find /` searches the whole system, not just your folder.
- `-size 33c` means exactly 33 bytes.
- `! -executable` means not executable.
- `2>/dev/null` hides permission denied errors.
- `file` confirms it is ASCII text before you cat it.
