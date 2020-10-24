**Summary:**  
An expectation for checking an element is visible and enabled such that you can click it.

**Method:**  
```c#
UntilElement().IsClickable()
```

**Variations:**  
```c#
UntilElement().IsClickable(By locator)
UntilElement().IsClickable(By locator, int waitTimeInSeconds)
UntilElement().IsClickable(IWebElement element)
UntilElement().IsClickable(IWebElement element, int waitTimeInSeconds)
UntilElement().IsClickable<Condition>(By locator)
UntilElement().IsClickable<Condition>(By locator, int waitTimeInSeconds)
UntilElement().IsClickable<Condition>(IWebElement element)
UntilElement().IsClickable<Condition>(IWebElement element, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once it is located and clickable (visible and enabled); otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not displayed or enabled.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().IsClickable(By.Id("myId")); 
```
or
```c#
wait.UntilElement().IsClickable(By.Id("myId"))
.Click(); 
```
or
```c#
var condition = wait.UntilElement().IsClickable<Condition>(By.Id("myId")); 

Assert.IsTrue(condition.Result, condition.Error);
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