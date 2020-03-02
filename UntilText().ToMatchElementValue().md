**Summary:**  
An expectation for checking if the given text matches the specified elements value attribute.

**Method:**  
```c#
UntilText().ToMatchElementValue()
```

**Variations:**  
```c#
UntilText().ToMatchElementValue(By locator, string text)
UntilText().ToMatchElementValue(By locator, string text, int waitTimeInSeconds)
UntilText().ToMatchElementValue(IWebElement element, string text)
UntilText().ToMatchElementValue(IWebElement element, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`text` - the text to match the element value.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element value matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilText().ToMatchElementValue(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute does not match 'example text'.

Attribute text: A different string
Should be: example text
```