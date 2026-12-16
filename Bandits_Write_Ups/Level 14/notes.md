# Bandit Level 14 -> 15

Concept: How to talk to a service on localhost with plain text

Command: cat /etc/bandit_pass/bandit14
echo "YOUR-PASSWORD" | nc localhost 30000

Lesson:
- Password is in /etc/bandit_pass/bandit14, not in authorized_keys
- authorized_keys is a public key, not a password
- nc = netcat, talks in plain text, no encryption
- localhost = your own machine
- 30000 = port where the service is listening
- Send current password, it replies with next password
- Plain text is not safe in real life, anyone can listen
