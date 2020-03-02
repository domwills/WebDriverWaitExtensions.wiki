**Summary:**  
An expectation for checking if the given text matches the element text.

**Method:**  
```c#
UntilText().ToMatchElementText()
```

**Variations:**  
```c#
UntilText().ToMatchElementText(By locator, string text)
UntilText().ToMatchElementText(By locator, string text, int waitTimeInSeconds)
UntilText().ToMatchElementText(IWebElement element, string text)
UntilText().ToMatchElementText(IWebElement element, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`text` - the text to match the element text.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element text matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text doesn't match the element text.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilText().ToMatchElementText(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element text does not match 'example text'.

Element text: A different string
Should be: example text
```