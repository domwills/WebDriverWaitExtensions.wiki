# Description
An expectation for checking if the given text matches the specified elements value attribute.

# Variations
```c#
UntilTextInElement().ValueIs(By locator, string text)
UntilTextInElement().ValueIs(By locator, string text, TimeSpan timeout)
UntilTextInElement().ValueIs(By locator, string text, out Condition condition)
UntilTextInElement().ValueIs(By locator, string text, TimeSpan timeout, out Condition condition)
```