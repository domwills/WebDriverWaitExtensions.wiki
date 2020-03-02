**Summary:**  
An expectation for checking if the given text is present in the element that matches the given locator.

**Method:**  
```c#
UntilText().ToBePresentInElement(By locator, string text)
```

**Variations:**  
```c#
UntilText().ToBePresentInElement(By locator, string text)
UntilText().ToBePresentInElement(By locator, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElement(IWebElement element, string text)
UntilText().ToBePresentInElement(IWebElement element, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`text` - the text to be present in the element.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element contains the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is not present in the element.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilText().ToBePresentInElement(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element text does not contain 'example text'.

Element text: A different string
Should contain: example text
```