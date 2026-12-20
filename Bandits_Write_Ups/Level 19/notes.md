# Bandit 19 -> 20

## Concept: SETUID - Privilege Borrowing
A program runs not as YOU, but as its OWNER. If owner is a higher user, you temporarily borrow their power.

## Commands

    ls -a
    file bandit20-do
    # Shows: setuid ELF

    ./bandit20-do
    # Shows usage

    ./bandit20-do whoami
    # Returns: bandit20 - proof it runs as bandit20, not you

    ./bandit20-do cat /etc/bandit_pass/bandit20
    # Reads file you normally cannot read

## Lesson
You didn't hack the binary. You used it as designed, but abused what it was allowed to do.

In real hacking: Always check for setuid files. If a setuid program lets you run ANY command, it's a free pass to that user's account.

    find / -perm -4000 2>/dev/null
