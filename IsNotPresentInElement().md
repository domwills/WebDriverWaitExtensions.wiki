**Summary:**  
An expectation for checking if the given text is not present in the element that matches the given locator.

**Method:**  
```c#
UntilText().IsNotPresentInElement(By locator, string text)
```

**Variations:**  
```c#
UntilText().IsNotPresentInElement(By locator, string text)
UntilText().IsNotPresentInElement(By locator, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElement(IWebElement element, string text)
UntilText().IsNotPresentInElement(IWebElement element, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`text` - the text not to be present in the element.

**Returns:**  
The `IWebElement` once the element does not contain the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is present in the element.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilText().IsNotPresentInElement(By.Id("myId"), "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element text still contains 'example text'.

Element text: A different string
```