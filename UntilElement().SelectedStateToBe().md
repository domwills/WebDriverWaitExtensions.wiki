# Description
An expectation for checking if the given element is in the correct state.

# Variations
```c#
UntilElement().SelectedStateToBe(By locator, bool isSelected)
UntilElement().SelectedStateToBe(By locator, bool isSelected, TimeSpan timeout)
UntilElement().SelectedStateToBe(By locator, bool isSelected, out Condition condition)
UntilElement().SelectedStateToBe(By locator, bool isSelected, TimeSpan timeout, out Condition condition)
```