# Description
An expectation for checking an element is visible and enabled such that you can click it.

# Variations
```c#
UntilElement().IsClickable(By locator)
UntilElement().IsClickable(By locator, TimeSpan timeout)
UntilElement().IsClickable(By locator, out Condition condition)
UntilElement().IsClickable(By locator, TimeSpan timeout, out Condition condition)
```