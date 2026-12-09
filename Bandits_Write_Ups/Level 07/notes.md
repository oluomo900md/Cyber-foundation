# Bandit Level 7 -> 8

**Concept:** How to search inside a big file with grep

**Command:**
grep -i 'millionth' data.txt

**Lesson:**
- `data.txt` is too big to read with `cat` or `less`.
- `grep` searches for a word inside a file.
- `-i` means ignore case, so Millionth and millionth both match.
- `'millionth'` in quotes keeps it as one search term.
- `head` shows only the top of the file, to check what it looks like first.
