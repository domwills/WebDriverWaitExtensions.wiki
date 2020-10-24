**Summary:**  
An expectation for checking if the given text is present in the specified elements value attribute.

**Method:**  
```c#
UntilText().ToBePresentInElementValue()
```

**Variations:**  
```c#
UntilText().ToBePresentInElementValue(By locator, string text)
UntilText().ToBePresentInElementValue(By locator, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElementValue(IWebElement element, string text)
UntilText().ToBePresentInElementValue(IWebElement element, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElementValue<Condition>(By locator, string text)
UntilText().ToBePresentInElementValue<Condition>(By locator, string text, int waitTimeInSeconds)
UntilText().ToBePresentInElementValue<Condition>(IWebElement element, string text)
UntilText().ToBePresentInElementValue<Condition>(IWebElement element, string text, int waitTimeInSeconds)
```

**Parameters:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`text` - the text to be present in the element value.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element contains the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is not present in the element value.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().ToBePresentInElement(By.Id("myId"), "example text");
```
or
```c#
wait.UntilText().ToBePresentInElement(By.Id("myId"), "example text")
.Click();
```
or
```c#
var condition = wait.UntilText().ToBePresentInElement<Condition>(By.Id("myId"), "example text");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute does not contain 'example text'.

Attribute text: a different string
Should contain: example text
```