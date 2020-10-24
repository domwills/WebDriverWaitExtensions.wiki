**Summary:**  
An expectation for checking that an element is focused.

**Method:**  
```c#
UntilElement().IsFocused()
```

**Variations:**  
```c#
UntilElement().IsFocused(By locator)
UntilElement().IsFocused(By locator, int waitTimeInSeconds)
UntilElement().IsFocused(IWebElement element)
UntilElement().IsFocused(IWebElement element, int waitTimeInSeconds)
UntilElement().IsFocused<Condition>(By locator)
UntilElement().IsFocused<Condition>(By locator, int waitTimeInSeconds)
UntilElement().IsFocused<Condition>(IWebElement element)
UntilElement().IsFocused<Condition>(IWebElement element, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element is focused.; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not focused.  
or  
A `Condition` object providing the condition result and error if encountered.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().IsFocused(By.Id("myId")); 
```
or
```c#
wait.UntilElement().IsFocused(By.Id("myId"))
.Click();
```
or
```c#
var condition = wait.UntilElement().IsFocused<Condition>(By.Id("myId")); 

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is not focused.
    
Focused element ID: text
Displayed: False
Enabled: False
Location: {X=0,Y=0}
Selected: False
Size: {Width=0, Height=0}
TagName: 
Text: 
   
Expected element ID: differentElementId
Displayed: True
Enabled: True
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```