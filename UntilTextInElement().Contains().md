# Description
An expectation for checking if the given text is present in the element that matches the given locator.

# Variations
```c#
UntilTextInElement().Contains(By locator, string text)
UntilTextInElement().Contains(By locator, string text, TimeSpan timeout)
UntilTextInElement().Contains(By locator, string text, out Condition condition)
UntilTextInElement().Contains(By locator, string text, TimeSpan timeout, out Condition condition)
```