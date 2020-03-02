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
```

**Parameters:**  
`locator` - the locator used to find the element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout. 

**Returns:**  
`true` when the element is not found; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().DoesNotExist(By.Id("myId"));
```