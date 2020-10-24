**Summary:**  
An expectation for checking that an element is present on the DOM of a page and visible. Visibility means that the element is not only displayed but also has a height and width that is greater than 0.

**Method:**  
```c#
UntilElement().IsVisible()
```

**Variations:**  
```c#
UntilElement().IsVisible(By locator)
UntilElement().IsVisible(By locator, int waitTimeInSeconds)
UntilElement().IsVisible(IWebElement element)
UntilElement().IsVisible(IWebElement element, int waitTimeInSeconds)
UntilElement().IsVisible<Condition>(By locator)
UntilElement().IsVisible<Condition>(By locator, int waitTimeInSeconds)
UntilElement().IsVisible<Condition>(IWebElement element)
UntilElement().IsVisible<Condition>(IWebElement element, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once it is located and visible; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not displayed.  
or  
A `Condition` object providing the condition result and error if encountered.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().IsVisible(By.Id("myId")); 
```
or
```c#
wait.UntilElement().IsVisible(By.Id("myId"))
.Click();
```
or
```c#
var condition = wait.UntilElement().IsVisible<Condition>(By.Id("myId")); 

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is not visible.

Locator: By.Id: myId
Displayed: False
Enabled: True
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```