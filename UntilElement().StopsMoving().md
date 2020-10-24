**Summary:**  
An expectation for checking if the given element has stopped moving.  

**Method:**  
```c#
UntilElement().StopsMoving()
```

**Variations:**  
```c#
UntilElement().StopsMoving(By locator)
UntilElement().StopsMoving(By locator, int waitTimeInSeconds)
UntilElement().StopsMoving(IWebElement element)
UntilElement().StopsMoving(IWebElement element, int waitTimeInSeconds)
UntilElement().StopsMoving<Condition>(By locator)
UntilElement().StopsMoving<Condition>(By locator, int waitTimeInSeconds)
UntilElement().StopsMoving<Condition>(IWebElement element)
UntilElement().StopsMoving<Condition>(IWebElement element, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the given element has stopped moving; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element doesn't stop moving.  
or  
A `Condition` object providing the condition result and error if encountered.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().StopsMoving(By.Id("myId")); 
```
or
```c#
wait.UntilElement().StopsMoving(By.Id("myId"))
.Click(); 
```
or
```c#
var condition = wait.UntilElement().StopsMoving<Condition>(By.Id("myId"));

Assert.IsTrue(condition.Result, condition.Error);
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