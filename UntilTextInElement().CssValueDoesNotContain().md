# Description
An expectation for checking if the given text is not present in the given elements CSS value.

# Variations
```c#
UntilTextInElement().CssValueDoesNotContain(By locator, string cssValue, string text)
UntilTextInElement().CssValueDoesNotContain(By locator, string cssValue, string text, TimeSpan timeout)
UntilTextInElement().CssValueDoesNotContain(By locator, string cssValue, string text, out Condition condition)
UntilTextInElement().CssValueDoesNotContain(By locator, string cssValue, string text, TimeSpan timeout, out Condition condition)
```