**Method:**  
```c#
UntilTextToMatchElementValue(By locator, string text)
```
**Summary:**  
An expectation for checking if the given text matches the specified elements value attribute.

**Parameter:**  
`locator` -  the locator used to find the element.  
`text` - the text to match the element value.

**Returns:**  
The `IWebElement` once the element value matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilTextToMatchElementValue(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute does not match 'example text'.

Attribute text: A different string
Should be: example text
```