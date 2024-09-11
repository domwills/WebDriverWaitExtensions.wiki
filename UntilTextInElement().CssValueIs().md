# Description
An expectation for checking if the given text matches the given elements CSS value.

# Variations
```c#
UntilTextInElement().CssValueIs(By locator, string cssValue, string text)
UntilTextInElement().CssValueIs(By locator, string cssValue, string text, TimeSpan timeout)
UntilTextInElement().CssValueIs(By locator, string cssValue, string text, out Condition condition)
UntilTextInElement().CssValueIs(By locator, string cssValue, string text, TimeSpan timeout, out Condition condition)
```