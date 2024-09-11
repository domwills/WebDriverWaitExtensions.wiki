# Description
An expectation for checking whether the given frame is available to switch to. If the frame is available it switches the given driver to the specified frame.

# Variations
```c#
UntilFrame().IsSwitchedTo(string frameLocator)
UntilFrame().IsSwitchedTo(string frameLocator, TimeSpan timeout)
UntilFrame().IsSwitchedTo(string frameLocator, out Condition condition)
UntilFrame().IsSwitchedTo(string frameLocator, TimeSpan timeout, out Condition condition)

UntilFrame().IsSwitchedTo(By locator)
UntilFrame().IsSwitchedTo(By locator, TimeSpan timeout)
UntilFrame().IsSwitchedTo(By locator, out Condition condition)
UntilFrame().IsSwitchedTo(By locator, TimeSpan timeout, out Condition condition)
```