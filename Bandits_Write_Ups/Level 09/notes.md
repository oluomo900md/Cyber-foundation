# Bandit Level 9 -> 10

**Concept:** How to find readable text inside a binary file

**Command:**
strings data.txt | grep ==

**Lesson:**
- `data.txt` is binary, `cat` shows junk.
- `strings` extracts only human-readable text from a binary file.
- `|` pipes that text into grep.
- `grep ==` filters for lines with `==`, which is the password format.
- `ls -l` shows data.txt is 19382 bytes, too big to read manually.
