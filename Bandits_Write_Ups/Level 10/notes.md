# Bandit Level 10 -> 11

**Concept:** How to decode Base64

**Command:**
cat data.txt | base64 -d

**Lesson:**
- `data.txt` is not plain text, it is Base64 encoded.
- Base64 ends with `==` and uses only letters, numbers, `+`, `/`.
- `base64 -d` means decode it back to plain text.
- `|` pipes the encoded text into the decoder.
- The decoded output is the password.
