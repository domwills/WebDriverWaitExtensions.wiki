**Method:**  
```c#
UntilFrameToBeAvailableAndSwitchToIt(By locator)
```
**Summary:**  
An expectation for checking whether the given frame is available to switch to. If the frame is available it switches the given driver to the specified frame.

**Parameter:**  
`locator` -  Locator for the Frame.  

**Returns:**  
`IWebDriver` once the frame has been switched to; otherwise, `NoSuchFrameException`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilFrameToBeAvailableAndSwitchToIt(By.Id("myFrameLocator")); 
```