**Summary:**  
An expectation for checking an element is visible and enabled such that you can click it.

**Method:**  
```c#
UntilElement().ToBeClickable()
```

**Variations:**  
```c#
UntilElement().ToBeClickable(By locator)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the web element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once it is located and clickable (visible and enabled); otherwise, `NoSuchElementException` if element is not found or `NotExpectedException` if element is not displayed or enabled.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().ToBeClickable(By.Id("myId")); 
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