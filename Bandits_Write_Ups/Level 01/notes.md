# Bandit Level 1 -> 2

**Concept:** How to read a file named `-` (dash)

**Command:**
cat ./-

**Lesson:**
- `-` alone means stdin to Linux, not a file name.
- `./-` tells Linux: this is a file in this folder named `-`.
- `ls -l` shows the file is owned by bandit2.
- `whoami` and `id` confirm you are logged in as bandit1.
