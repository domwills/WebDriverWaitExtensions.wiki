# Description
An expectation for checking if the given text is not present in the element that matches the given locator.

# Variations
```c#
UntilTextInElement().DoesNotContain(By locator, string text)
UntilTextInElement().DoesNotContain(By locator, string text, TimeSpan timeout)
UntilTextInElement().DoesNotContain(By locator, string text, out Condition condition)
UntilTextInElement().DoesNotContain(By locator, string text, TimeSpan timeout, out Condition condition)
```