**Method:**  
```c#
UntilElementToBeSelected(By locator)
```
**Summary:**  
An expectation for checking if the given element is selected.  

**Parameter:**  
`locator` -  the locator used to find the element.  

**Returns:**  
The `IWebElement` once the given element is selected; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not selected.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementToBeSelected(By.Id("myId")); 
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