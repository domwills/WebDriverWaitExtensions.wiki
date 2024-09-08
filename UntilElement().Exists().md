# Description
An expectation for checking that an element is present on the DOM of a page. This does not necessarily mean that the element is visible.

# Variations
```c#
UntilElement().Exists(By locator)
UntilElement().Exists(By locator, TimeSpan timeout)
UntilElement().Exists(By locator, out Condition condition)
UntilElement().Exists(By locator, TimeSpan timeout, out Condition condition)
```