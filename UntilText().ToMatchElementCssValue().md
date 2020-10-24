**Summary:**  
An expectation for checking if the given text matches the given elements CSS value.

**Method:**  
```c#
UntilText().ToMatchElementCssValue()
```

**Method:**  
```c#
UntilText().ToMatchElementCssValue(By locator, string cssValue, string text)
UntilText().ToMatchElementCssValue(By locator, string cssValue, string text, int waitTimeInSeconds)
UntilText().ToMatchElementCssValue(IWebElement element, string cssValue, string text)
UntilText().ToMatchElementCssValue(IWebElement element, string cssValue, string text, int waitTimeInSeconds)
UntilText().ToMatchElementCssValue<Condition>(By locator, string cssValue, string text)
UntilText().ToMatchElementCssValue<Condition>(By locator, string cssValue, string text, int waitTimeInSeconds)
UntilText().ToMatchElementCssValue<Condition>(IWebElement element, string cssValue, string text)
UntilText().ToMatchElementCssValue<Condition>(IWebElement element, string cssValue, string text, int waitTimeInSeconds)
```

**Parameter:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`cssValue` - the CSS value which will be compared.  
`text` - the text to match the element attribute.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element CSS value matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element CSS value.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().ToMatchElementCssValue(By.Id("myId"), "exampleCssValue", "example text");
```
or
```c#
wait.UntilText().ToMatchElementCssValue(By.Id("myId"), "exampleCssValue", "example text")
.Click();
```
or
```c#
var condition = wait.UntilText().ToMatchElementCssValue<Condition>(By.Id("myId"), "exampleCssValue", "example text");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element CSS value 'exampleCssValue' does not match 'example text'.

CSS value text: A different string
Should be: example text
```