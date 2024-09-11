# Description
An expectation for checking if the given text is present in the specified elements value attribute.

# Variations
```c#
UntilTextInElement().ValueContains(By locator, string text)
UntilTextInElement().ValueContains(By locator, string text, TimeSpan timeout)
UntilTextInElement().ValueContains(By locator, string text, out Condition condition)
UntilTextInElement().ValueContains(By locator, string text, TimeSpan timeout, out Condition condition)
```