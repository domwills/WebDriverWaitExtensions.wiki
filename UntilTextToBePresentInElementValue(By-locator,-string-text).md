**Method:**  
```c#
UntilTextToBePresentInElementVlue(By locator, string text)
```
**Summary:**  
An expectation for checking if the given text is present in the specified elements value attribute.

**Parameter:**  
`locator` -  the locator used to find the element.  
`text` - the text to be present in the element value.

**Returns:**  
The `IWebElement` once the element contains the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is not present in the element value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilTextToBePresentInElement(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute does not contain 'example text'.

Attribute text: a different string
Should contain: example text
```