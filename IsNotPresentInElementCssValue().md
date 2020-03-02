**Summary:**  
An expectation for checking if the given text is not present in the given elements CSS value.

**Method:**  
```c#
UntilText().IsNotPresentInElementCssValue()
```

**Variations:**  
```c#
UntilText().IsNotPresentInElementCssValue(By locator, string cssValue, string text)
UntilText().IsNotPresentInElementCssValue(By locator, string cssValue, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElementCssValue(IWebElement element, string cssValue, string text)
UntilText().IsNotPresentInElementCssValue(IWebElement element, string cssValue, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`cssValue` - the CSS value which will be compared.  
`text` - the text not to be present in the element attribute.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
The `IWebElement` once the element CSS value does not contain the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is present in the element CSS value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().IsNotPresentInElementCssValue(By.Id("myId"), "cssValue", "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element CSS value 'cssValue' does not contain 'example text'.

Css value text: example text
```