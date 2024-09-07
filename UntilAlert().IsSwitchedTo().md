# UntilAlert().IsSwitchedTo()
An expectation for checking whether the given alert is available to switch to. If the alert is available it switches the given driver to the specified alert.

## Variations
```c#
UntilAlert().IsSwitchedTo()
UntilAlert().IsSwitchedTo(TimeSpan timeout)
UntilAlert().IsSwitchedTo(out Condition condition)
UntilAlert().IsSwitchedTo(TimeSpan timeout, out Condition condition)
```