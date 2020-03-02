**Summary:**  
An expectation for checking if the given text is not present in the given elements attribute.

**Method:**  
```c#
UntilText().IsNotPresentInElementAttribute()
```

**Variations:**  
```c#
UntilText().IsNotPresentInElementAttribute(By locator, string attribute, string text)
UntilText().IsNotPresentInElementAttribute(By locator, string attribute, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElementAttribute(IWebElement element, string attribute, string text)
UntilText().IsNotPresentInElementAttribute(IWebElement element, string attribute, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`attribute` - the attribute which will be compared.  
`text` - the text not to be present in the element attribute.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
The `IWebElement` once the element attribute does not contain the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is present in the element attribute.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().IsNotPresentInElementAttribute(By.Id("myId"), "exampleAttribute", "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element attribute 'exampleAttribute' does not contain 'example text'.

Attribute text: A different string
Should contain: example text
```