# BANDIT 17 -> 18

## Concept
Two files, almost identical. Only 1 line changed.
That changed line in the NEW file is the password for next level.

## Command
diff passwords.old passwords.new

Output:
42c42

## Rule
< = OLD, throw away
> = NEW, this is the password

## Lesson
- diff compares files line by line.
- Order matters: diff old new
