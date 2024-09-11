# Description
An expectation for checking if the given text is present in the given elements attribute.

# Variations
```c#
UntilTextInElement().AttributeContains(By locator, string attribute, string text)
UntilTextInElement().AttributeContains(By locator, string attribute, string text, TimeSpan timeout)
UntilTextInElement().AttributeContains(By locator, string attribute, string text, out Condition condition)
UntilTextInElement().AttributeContains(By locator, string attribute, string text, TimeSpan timeout, out Condition condition)
```