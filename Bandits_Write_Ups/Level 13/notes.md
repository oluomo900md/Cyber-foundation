# Bandit Level 13 -> 14

Concept: How to login with an SSH private key instead of a password

Command: cp sshkey.private /tmp/mykey
chmod 600 /tmp/mykey
cat /tmp/mykey/sshkey.private
cat > ~/mykey
chmod 600 ~/mykey
ssh -i ~/mykey bandit14@bandit.labs.overthewire.org -p 2220

## Repeat to check

Lesson:
- Private key = your identity, not a password
- You cannot chmod the original, it belongs to bandit14
- Copy it to /tmp, lock YOUR copy, then bring it to your phone
- SSH will reject a key if others can read it
- `-i` tells SSH which key to use
- No password prompt = key worked
