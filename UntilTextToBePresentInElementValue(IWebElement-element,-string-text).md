**Method:**  
```c#
UntilTextToBePresentInElementValue(IWebElement element, string text)
```
**Summary:**  
An expectation for checking if the given text is present in the specified elements value attribute.  

**Parameter:**  
`element` -  the WebElement.  
`text` - the text to be present in the element value.

**Returns:**  
The `IWebElement` once the element contains the given text; otherwise, `NotExpectedException` if the text is not present in the element value.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));

var element = driver.FindElement(By.Id("myId"));

Wait.UntilTextToBePresentInElementValue(element, "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute does not contain 'example text'.

Attribute text: a different string
Should contain: example text
```