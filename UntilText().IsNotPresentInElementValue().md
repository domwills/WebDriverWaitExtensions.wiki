**Summary:**  
An expectation for checking if the given text is not present in the specified elements value attribute.

**Method:**  
```c#
UntilText().IsNotPresentInElementValue()
```

**Variations:**  
```c#
UntilText().IsNotPresentInElementValue(By locator, string text)
UntilText().IsNotPresentInElementValue(By locator, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElementValue(IWebElement element, string text)
UntilText().IsNotPresentInElementValue(IWebElement element, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElementValue<Condition>(By locator, string text)
UntilText().IsNotPresentInElementValue<Condition>(By locator, string text, int waitTimeInSeconds)
UntilText().IsNotPresentInElementValue<Condition>(IWebElement element, string text)
UntilText().IsNotPresentInElementValue<Condition>(IWebElement element, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`text` - the text not to be present in the elements value attribute.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
The `IWebElement` once the elements value attribute does not contain the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is present in the elements value attribute.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().IsNotPresentInElementValue(By.Id("myId"), "example text");
```
or
```c#
wait.UntilText().IsNotPresentInElementValue(By.Id("myId"), "example text")
.Click();
```
or
```c#
var condition = wait.UntilText().IsNotPresentInElementValue<Condition>(By.Id("myId"), "example text");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute still contains 'example text'.

Attribute text: example text
```