**Summary:**  
An expectation for checking if the given element is in the correct state.

**Method:**  
```c#
UntilElement().SelectionStateToBe()
```

**Variations:**  
```c#
UntilElement().SelectionStateToBe(By locator, bool selected)
UntilElement().SelectionStateToBe(By locator, bool selected, int waitTimeInSeconds)
UntilElement().SelectionStateToBe(IWebbElement element, bool selected)
UntilElement().SelectionStateToBe(IWebbElement element, bool selected, int waitTimeInSeconds)
UntilElement().SelectionStateToBe<Condition>(By locator, bool selected)
UntilElement().SelectionStateToBe<Condition>(By locator, bool selected, int waitTimeInSeconds)
UntilElement().SelectionStateToBe<Condition>(IWebbElement element, bool selected)
UntilElement().SelectionStateToBe<Condition>(IWebbElement element, bool selected, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.
`selected` - selected or not selected.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the given element is in the correct state; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not in the correct state.  
or  
A `Condition` object providing the condition result and error if encountered.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().SelectionStateToBe(By.Id("myId"), true); 
```
or  
```c#
wait.UntilElement().SelectionStateToBe(By.Id("myId"), true)
.Click();
```
or  
```c#
var condition = wait.UntilElement().SelectionStateToBe<Condition>(By.Id("myId"), true);

Assert.IsTrue(condition.Result, condition.Error);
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