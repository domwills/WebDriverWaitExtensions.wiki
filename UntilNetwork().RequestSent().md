# Description
An expectation for checking whether a network request with the given URL has been sent.

# Variations
```c#
UntilNetwork().RequestSent(string url, Action action)
UntilNetwork().RequestSent(string url, Action action, TimeSpan timeout)
UntilNetwork().RequestSent(string url, Action action, out Condition condition)
UntilNetwork().RequestSent(string url, Action action, TimeSpan timeout, out Condition condition)
```