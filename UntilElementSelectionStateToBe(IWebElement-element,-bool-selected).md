**Method:**  
```c#
UntilElementSelectionStateToBe(IWebElement element, bool selected)
```
**Summary:**  
An expectation for checking if the given element is in the correct state.

**Parameter:**  
`locator` -  the WebElement.  
`selected` - selected or not selected.  

**Returns:**  
The `IWebElement` once the given element is in the correct state; otherwise, `NotExpectedException` if the element is not in the correct state.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5)); 

var element = driver.FindElement(By.Id("myId"));   

wait.UntilElementSelectionStateToBe(element, true); 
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