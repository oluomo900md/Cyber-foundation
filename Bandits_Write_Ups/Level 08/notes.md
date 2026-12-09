# Bandit Level 8 -> 9

**Concept:** How to find the one line that appears only once

**Command:**
sort data.txt | uniq -u

**Lesson:**
- `data.txt` has many repeated lines, only one is unique.
- `sort` puts identical lines together.
- `uniq -u` shows only lines that appear once.
- `|` pipes the sorted output into uniq.
- That unique line is the password.
