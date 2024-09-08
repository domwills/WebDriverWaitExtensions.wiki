# Description
An expectation for checking that an element is not present on the DOM of a page.

# Variations
```c#
UntilElement().DoesNotExist(By locator)
UntilElement().DoesNotExist(By locator, TimeSpan timeout)
UntilElement().DoesNotExist(By locator, out Condition condition)
UntilElement().DoesNotExist(By locator, TimeSpan timeout, out Condition condition)
```