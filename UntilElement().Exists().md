**Summary:**  
An expectation for checking that an element is present on the DOM of a page. This does not necessarily mean that the element is visible.  

**Method:**  
```c#
UntilElement().Exists()
```

**Variations:**
```c#
UntilElement().Exists(By locator)
UntilElement().Exists(By locator, int waitTimeInSeconds)
UntilElement().Exists<Condition>(By locator)
UntilElement().Exists<Condition>(By locator, int waitTimeInSeconds)
```

**Parameters:**  
`locator` - the locator used to find the element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout. 

**Returns:**  
The `IWebElement` once it is located; otherwise, `NoSuchElementException`.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElement().Exists(By.Id("myId"));
```
or
```c#
wait.UntilElement().Exists(By.Id("myId"))
.Click();
```
or
```c#
var condition = wait.UntilElement().Exists<Condition>(By.Id("myId"));

Assert.IsTrue(condition.Result, condition.Error);
```