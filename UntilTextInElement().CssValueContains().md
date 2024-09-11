# Description
An expectation for checking if the given text is present in the given elements CSS value.

# Variations
```c#
UntilTextInElement().CssValueContains(By locator, string cssValue, string text)
UntilTextInElement().CssValueContains(By locator, string cssValue, string text, TimeSpan timeout)
UntilTextInElement().CssValueContains(By locator, string cssValue, string text, out Condition condition)
UntilTextInElement().CssValueContains(By locator, string cssValue, string text, TimeSpan timeout, out Condition condition)
```