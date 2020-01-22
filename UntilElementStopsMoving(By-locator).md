**Method:**  
```c#
UntilElementStopsMoving(By locator)
```
**Summary:**  
An expectation for checking if the given element has stopped moving.  

**Parameter:**  
`locator` -  the locator used to find the element.  

**Returns:**  
The `IWebElement` once the given element has stopped moving; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element doesn't stop moving.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementStopsMoving(By.Id("myId")); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element has not stopped moving.

First location: {X=2,Y=0}
Second location: {X=1,Y=0}

Locator: By.Id: myId
Displayed: True
Enabled: True
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```