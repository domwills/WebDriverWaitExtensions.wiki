# Description
An expectation for checking that the title of a page contains a case-sensitive substring.

# Variations
```c#
UntilTitle().Contains(string title)
UntilTitle().Contains(string title, out Condition condition)
UntilTitle().Contains(string title, out Condition condition)
UntilTitle().Contains(string title, TimeSpan timeout, out Condition condition)
```