**Summary:**  
An expectation for checking that an element is either invisible or not present on the DOM.  

**Method:**  
```c#
UntilElement().IsNotVisible()
```

**Variations:**  
```c#
UntilElement().IsNotVisible(By locator)
UntilElement().IsNotVisible(By locator, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().IsNotVisible(By.Id("myId")); 
```
or
```c#
var condition = wait.UntilElement().IsNotVisible(By.Id("myId")); 

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is still visible.

Locator: By.Id: myId
Displayed: True
Enabled: True
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```