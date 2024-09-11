# Description
An expectation for checking if the given text is not present in the given elements attribute.

# Variations
```c#
UntilTextInElement().AttributeDoesNotContain(By locator, string attribute, string text)
UntilTextInElement().AttributeDoesNotContain(By locator, string attribute, string text, TimeSpan timeout)
UntilTextInElement().AttributeDoesNotContain(By locator, string attribute, string text, out Condition condition)
UntilTextInElement().AttributeDoesNotContain(By locator, string attribute, string text, TimeSpan timeout, out Condition condition)
```