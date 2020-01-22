**Method:**  
```c#
UntilElementSelectionStateToBe(By locator, bool selected)
```
**Summary:**  
An expectation for checking if the given element is in the correct state.

**Parameter:**  
`locator` -  the locator used to find the element.  
`selected` - selected or not selected.  

**Returns:**  
The `IWebElement` once the given element is in the correct state; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not in the correct state.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementSelectionStateToBe(By.Id("myId"), true); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element selected state is not set to 'True'.

Locator: By.Id: myId
Displayed: True
Enabled: True
Location: {X=1,Y=0}
Selected: False
Size: {Width=5, Height=10}
TagName: div
Text: apple
```