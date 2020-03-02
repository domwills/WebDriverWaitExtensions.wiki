**Summary:**  
An expectation for checking whether the given frame is available to switch to. If the frame is available it switches the given driver to the specified frame.

**Method:**  
```c#
UntilFrame().ToBeAvailableAndSwitchToIt()
```
**Variations:**  
```c#
UntilFrame().ToBeAvailableAndSwitchToIt(string frameLocator)
UntilFrame().ToBeAvailableAndSwitchToIt(string frameLocator, int waitTimeInSeconds)
UntilFrame().ToBeAvailableAndSwitchToIt(By locator)
UntilFrame().ToBeAvailableAndSwitchToIt(By locator, int waitTimeInSeconds)
```

**Parameters:**  
`frameLocator` -  Used to find the frame (id or name).    
`locator` - Locator for the Frame.

**Returns:**  
`IWebDriver` once the frame has been switched to; otherwise, `NoSuchFrameException`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilFrame().ToBeAvailableAndSwitchToIt("myLocator"); 
```