**Summary:**  
An expectation for checking if the given text matches the given elements attribute.

**Method:**  
```c#
UntilText().ToMatchElementAttribute()
```

**Variations:**  
```c#
UntilText().ToMatchElementAttribute(By locator, string attribute, string text)
UntilText().ToMatchElementAttribute(By locator, string attribute, string text, int waitTimeInSeconds)
UntilText().ToMatchElementAttribute(IWebElement element, string attribute, string text)
UntilText().ToMatchElementAttribute(IWebElement element, string attribute, string text, int waitTimeInSeconds)
UntilText().ToMatchElementAttribute<Condition>(By locator, string attribute, string text)
UntilText().ToMatchElementAttribute<Condition>(By locator, string attribute, string text, int waitTimeInSeconds)
UntilText().ToMatchElementAttribute<Condition>(IWebElement element, string attribute, string text)
UntilText().ToMatchElementAttribute<Condition>(IWebElement element, string attribute, string text, int waitTimeInSeconds)
```

**Parameter:**  
`locator` -  the locator used to find the element.  
`element` - the WebElement.  
`attribute` - the attribute which will be compared.  
`text` - the text to match the element attribute.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
The `IWebElement` once the element attribute matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element attribute.  
or  
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilText().ToMatchElementAttribute(By.Id("myId"), "exampleAttribute", "example text");
```
or
```c#
wait.UntilText().ToMatchElementAttribute(By.Id("myId"), "exampleAttribute", "example text")
.Click();
```
or
```c#
var condition = wait.UntilText().ToMatchElementAttribute<Condition>(By.Id("myId"), "exampleAttribute", "example text");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element attribute 'exampleAttribute' does not match 'example text'.

Attribute text: A different string
Should be: example text
```