# Description
An expectation for checking if the given text matches the element text.

# Variations
```c#
UntilTextInElement().Is(By locator, string text)
UntilTextInElement().Is(By locator, string text, TimeSpan timeout)
UntilTextInElement().Is(By locator, string text, out Condition condition)
UntilTextInElement().Is(By locator, string text, TimeSpan timeout, out Condition condition)
```