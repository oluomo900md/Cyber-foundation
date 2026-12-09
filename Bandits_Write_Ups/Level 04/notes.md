# Bandit Level 4 -> 5

**Concept:** How to read files that start with `-` (dash)

**Command:**
cat -- '-file00'

**Lesson:**
- Files starting with `-` look like options to Linux.
- `cat --` tells Linux: what comes next is a file, not an option.
- You must check each file one by one: -file00 to -file09.
- Only one file has the real password. Others are fake.
