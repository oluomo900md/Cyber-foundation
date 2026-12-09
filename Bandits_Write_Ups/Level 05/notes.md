# Bandit Level 5 -> 6

**Concept:** How to find the one real file among many fake files

**Command:**
for f in *; do echo "==== $f ===="; cat "$f"; echo; done

**Lesson:**
- There are too many files to check one by one.
- `for f in *` loops through every file in the folder.
- `cat "$f"` with quotes handles files with spaces in the name.
- Only one file has the real password. The rest are junk.
- Better pro command: `find . -type f -size 1033c ! -executable`
