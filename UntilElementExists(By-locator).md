**Method:**  
```c#
UntilElementExists(By locator)
```

**Summary:**  
An expectation for checking that an element is present on the DOM of a page. This does not necessarily mean that the element is visible.  

**Parameter:**  
`locator` - the locator used to find the element.  

**Returns:**  
The `IWebElement` once it is located; otherwise, `NoSuchElementException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementExists(By.Id("myId"));
```