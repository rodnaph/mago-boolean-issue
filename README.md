# Boolean Reproducer

Reproduces a possible issue with boolean checking. It seems the boolean could be true or false at this point.

# Reproduce

```
$> composer install
$> vendor/bin/mago analyze
help[redundant-type-comparison]: Redundant condition: variable `$boolean` (type `bool`) is already known to be `false`.
   ┌─ src/App/File.php:11:33
   │
11 │         if (null === $object || false === $boolean) {
   │                                 ^^^^^^^^^^^^^^^^^^ This condition always evaluates to true
   │
   = The type of variable `$boolean` (type `bool`) already satisfies the condition that it is `false`. This check is redundant.
   = Help: This condition is always true and the associated code block will always execute if reached. Consider simplifying.

help: found 1 issues: 1 help message(s)
```
