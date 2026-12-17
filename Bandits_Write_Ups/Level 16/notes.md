# Bandit Level 16 -> 17

Concept: How to find the real SSL service among many open ports using port scanning

Command: nmap localhost -p 31000-32000
echo "YOUR-PASSWORD" | openssl s_client -connect localhost:PORT -quiet

Lesson:

- Same as Level 15, but now many ports, only 1 is real
- nmap localhost -p 31000-32000 = scan 1001 ports on your own machine
- 5 ports open, 996 ports closed
- 31046, 31518, 31691, 31790, 31960 = open ports found
- unknown = nmap does not know the service without -sV
- openssl s_client = makes SSL encrypted connection
- localhost:PORT = use colon, not space, space gives error
- Port 31046 = not SSL, gives SSL routines: unexpected message, it is a decoy
- Port 31518 = SSL, shows CN=SnakeOil, this is the SSL type to test
- Send current password, real port replies with next password
- In real life, always scan first, then test each open port, most are decoys
