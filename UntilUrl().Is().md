# Description
An expectation for the URL of the current page to be a specific URL.

# Variations
```c#
UntilUrl().Is(string url)
UntilUrl().Is(string url, out Condition condition)
UntilUrl().Is(string url, out Condition condition)
UntilUrl().Is(string url, TimeSpan timeout, out Condition condition)
```