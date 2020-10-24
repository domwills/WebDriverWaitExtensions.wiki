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
UntilText().IsNotPresentInElementCssValue<Condition>(By locator, string cssValue, string text)
UntilText().IsNotPresentInElementCssValue<Condition>(By locator, string cssValue, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElementCssValue<Condition>(IWebElement element, string cssValue, string text)
UntilText().IsNotPresentInElementCssValue<Condition>(IWebElement element, string cssValue, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`cssValue` - the CSS value which will be compared.  
`text` - the text not to be present in the element CSS value.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
The `IWebElement` once the element CSS value does not contain the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is present in the element CSS value.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().IsNotPresentInElementCssValue(By.Id("myId"), "cssValue", "example text");
```
or
```c#
wait.UntilText().IsNotPresentInElementCssValue(By.Id("myId"), "cssValue", "example text")
.Click();
```
or
```c#
var condition = wait.UntilText().IsNotPresentInElementCssValue<Condition>(By.Id("myId"), "cssValue", "example text");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element CSS value 'cssValue' does not contain 'example text'.

CSS value text: example text
```