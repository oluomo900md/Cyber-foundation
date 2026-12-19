# BANDIT 18 -> 19

## Concept
Password is correct, but you get kicked out.
.bashrc was modified to log you out immediately on login.
Solution: Don't get a shell. Pass a command with SSH, it runs before logout.

## Command
ssh -p 2220 bandit18@bandit.labs.overthewire.org cat readme

## What Happens If You Login Normally
ssh -p 2220 bandit18@bandit.labs.overthewire.org
-> Welcome message
-> Byebye !
-> Connection closed

That is NOT failure. That means password was CORRECT.

## Lesson
- ssh user@host command = run command without interactive shell
- cat readme = read file in home directory, no need to stay logged in
- Byebye! = trap, not wrong password
- Permission denied, please try again = WRONG password typed, try again
- readme is already on the server, you don't download it, you just cat it

## Mistake I made
Typing password wrong on first try -> Permission denied
Typing it again correctly -> Byebye! -> That was success
