# Description
An expectation for checking if the given element is in the correct state.

# Variations
```c#
UntilElement().SelectedStateIs(By locator, bool isSelected)
UntilElement().SelectedStateIs(By locator, bool isSelected, TimeSpan timeout)
UntilElement().SelectedStateIs(By locator, bool isSelected, out Condition condition)
UntilElement().SelectedStateIs(By locator, bool isSelected, TimeSpan timeout, out Condition condition)
```