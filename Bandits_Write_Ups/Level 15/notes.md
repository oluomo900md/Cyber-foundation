# Bandit Level 15 -> 16

Concept: How to talk to a service with SSL encryption

Command: cat .bandit14.password
echo "YOUR-PASSWORD" | openssl s_client -connect localhost:30001 -quiet

Lesson:
- Same as Level 14, but now encrypted
- nc = plain text, will fail here
- openssl s_client = makes SSL encrypted connection
- localhost:30001 = encrypted service on your own machine
- -quiet = hide extra SSL certificate noise
- Send current password, it replies with next password
- In real life, always use encrypted, never plain text for passwords
