**Method:**  
```c#
UntilTextToBePresentInElement(By locator, string text)
```
**Summary:**  
An expectation for checking if the given text is present in the element that matches the given locator.

**Parameter:**  
`locator` -  the locator used to find the element.  
`text` - the text to be present in the element.

**Returns:**  
The `IWebElement` once the element contains the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is not present in the element.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilTextToBePresentInElement(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element text does not contain 'example text'.

Element text: A different string
Should contain: example text
```