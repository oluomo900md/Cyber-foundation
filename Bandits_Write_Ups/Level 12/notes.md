# Bandit Level 12 -> 13

**Concept:** How to unpack a file that is compressed many times

**Command:**
xxd -r data.txt > data0.txt
gzip -d data0.txt.gz
bzip2 -d data0.txt.bz2
tar -xf data0.txt.tar
**Repeat with file to check type each time**

**Lesson:**
- The file is compressed over and over:
