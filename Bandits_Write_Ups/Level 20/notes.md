# Bandit Level 20 -> 21

## Concept
There is a setuid binary called suconnect in the home directory.
It does not give the next password directly.
It connects to localhost on a port you give it, reads one line of text from that connection, and compares it to the current bandit20 password.
If it matches, it sends back the bandit21 password.
If it does not match, it says FAIL!
So I must create my own listener that serves my current password, then run suconnect to connect to it.

## Commands - In Correct Order

1. Login
ssh bandit20@bandit.labs.overthewire.org -p 2220

2. Check files
ls -l
./suconnect
cat /etc/bandit_pass/bandit20

3. Start listener in background with current password - use ONE port only, e.g. 31500
echo "<bandit20-password>" | nc -l -p 31500 &

4. Run suconnect on the SAME port
./suconnect 31500

5. Result
Read: <bandit20-password>
Password matches, sending next password
<bandit21-password>

6. Login to next level
ssh bandit21@bandit.labs.overthewire.org -p 2220

## Problems I Faced And How I Fixed Them
1. nc: Address already in use. Cause: Port 30001 was already used by another player. Fix: Use a new free port like 30002, 31500. Do not reuse 30001.
2. Permission denied on login. Cause: I forgot -p 2220, so I connected to port 22 instead of Bandit port
