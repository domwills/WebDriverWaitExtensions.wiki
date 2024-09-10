# Description
An expectation for checking that an element is either invisible or not present on the DOM.

# Variations
```c#
UntilElement().IsNotVisible(By locator)
UntilElement().IsNotVisible(By locator, TimeSpan timeout)
UntilElement().IsNotVisible(By locator, out Condition condition)
UntilElement().IsNotVisible(By locator, TimeSpan timeout, out Condition condition)
```