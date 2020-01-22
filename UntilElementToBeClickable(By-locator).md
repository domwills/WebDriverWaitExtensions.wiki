**Method:**  
```c#
UntilElementToBeClickable(By locator)
```
**Summary:**  
An expectation for checking an element is visible and enabled such that you can click it.

**Parameter:**  
`locator` -  the locator used to find the element.  

**Returns:**  
The `IWebElement` once it is located and clickable (visible and enabled); otherwise, `NoSuchElementException` if element is not found or `NotExpectedException` if element is not displayed or enabled.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementToBeClickable(By.Id("myId")); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is not visible and not enabled.

Locator: By.Id: myId
Displayed: False
Enabled: False
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```