**Summary:**  
An expectation for checking that an element is not present on the DOM of a page.

**Method:**  
```c#
UntilElement().DoesNotExist()
```

**Variations:**
```c#
UntilElement().DoesNotExist(By locator)
UntilElement().DoesNotExist(By locator, int waitTimeInSeconds)
UntilElement().DoesNotExist<Condition>(By locator)
UntilElement().DoesNotExist<Condition>(By locator, int waitTimeInSeconds)
```

**Parameters:**  
`locator` - the locator used to find the element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout. 

**Returns:**  
A `Condition` object providing the condition result and error if encountered. 

**Usage examples:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

condition = wait.UntilElement().DoesNotExist(By.Id("myId"));
```
or
```c#
var condition = wait.UntilElement().DoesNotExist(By.Id("myId"));

Assert.IsTrue(condition.Result, condition.Error);
```