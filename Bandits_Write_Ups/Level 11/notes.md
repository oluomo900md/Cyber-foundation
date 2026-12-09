# Bandit Level 11 -> 12

**Concept:** How to decode ROT13

**Command:**
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'

**Lesson:**
- The text looks like English but letters are shifted by 13.
- ROT13 moves each letter 13 places forward in the alphabet.
- `tr` translates letters: A becomes N, B becomes O, and so on.
- `'A-Za-z'` is the normal alphabet, `'N-ZA-Mn-za-m'` is the shifted alphabet.
- Running it twice brings the text back to normal.
