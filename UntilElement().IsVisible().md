# Description
An expectation for checking that an element is not present on the DOM of a page.

# Variations
```c#
UntilElement().IsVisible(By locator)
UntilElement().IsVisible(By locator, TimeSpan timeout)
UntilElement().IsVisible(By locator, out Condition condition)
UntilElement().IsVisible(By locator, TimeSpan timeout, out Condition condition)
```