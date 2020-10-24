**Summary:**  
An expectation for checking if the given text is present in the given elements CSS value.

**Method:**  
```c#
UntilText().ToBePresentInElementCssValue()
```

**Variations:**  
```c#
UntilText().ToBePresentInElementCssValue(By locator, string cssValue, string text)
UntilText().ToBePresentInElementCssValue(By locator, string cssValue, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElementCssValue(IWebElement element, string cssValue, string text)
UntilText().ToBePresentInElementCssValue(IWebElement element, string cssValue, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElementCssValue<Condition>(By locator, string cssValue, string text)
UntilText().ToBePresentInElementCssValue<Condition>(By locator, string cssValue, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElementCssValue<Condition>(IWebElement element, string cssValue, string text)
UntilText().ToBePresentInElementCssValue<Condition>(IWebElement element, string cssValue, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`cssValue` - the CSS value which will be compared.  
`text` - the text to be present in the element attribute.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element CSS value contains the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is not present in the element CSS value.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().ToBePresentInElementCssValue(By.Id("myId"), "exampleCssValue", "example text");
```
or
```c#
wait.UntilText().ToBePresentInElementCssValue(By.Id("myId"), "exampleCssValue", "example text")
.Click();
```
or
```c#
var condition = wait.UntilText().ToBePresentInElementCssValue<Condition>(By.Id("myId"), "exampleCssValue", "example text");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element CSS value 'exampleCssValue' does not contain 'example text'.

CSS value text: A different string
Should contain: example text
```