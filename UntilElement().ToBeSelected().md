**Summary:**  
An expectation for checking if the given element is selected.

**Method:**  
```c#
UntilElement().ToBeSelected()
```  

**Variations:**  
```c#
UntilElement().ToBeSelected(By locator)
UntilElement().ToBeSelected(By locator, int waitTimeInSeconds)
UntilElement().ToBeSelected(IWebElement element)
UntilElement().ToBeSelected(IWebElement element, int waitTimeInSeconds)
UntilElement().ToBeSelected<Condition>(By locator)
UntilElement().ToBeSelected<Condition>(By locator, int waitTimeInSeconds)
UntilElement().ToBeSelected<Condition>(IWebElement element)
UntilElement().ToBeSelected<Condition>(IWebElement element, int waitTimeInSeconds)
```  

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the given element is selected; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the element is not selected.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().ToBeSelected(By.Id("myId")); 
```
or
```c#
wait.UntilElement().ToBeSelected(By.Id("myId"))
.Click();
```
or
```c#
var condition = wait.UntilElement().ToBeSelected<Condition>(By.Id("myId"));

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