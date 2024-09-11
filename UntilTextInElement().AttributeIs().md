# Description
An expectation for checking if the given text matches the given elements attribute.

# Variations
```c#
UntilTextInElement().AttributeIs(By locator, string attribute, string text)
UntilTextInElement().AttributeIs(By locator, string attribute, string text, TimeSpan timeout)
UntilTextInElement().AttributeIs(By locator, string attribute, string text, out Condition condition)
UntilTextInElement().AttributeIs(By locator, string attribute, string text, TimeSpan timeout, out Condition condition)
```