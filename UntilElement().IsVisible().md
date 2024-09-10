# Description
An expectation for checking that an element is present on the DOM of a page and visible. Visibility means that the element is not only displayed but also has a height and width that is greater than 0.

# Variations
```c#
UntilElement().IsVisible(By locator)
UntilElement().IsVisible(By locator, TimeSpan timeout)
UntilElement().IsVisible(By locator, out Condition condition)
UntilElement().IsVisible(By locator, TimeSpan timeout, out Condition condition)
```