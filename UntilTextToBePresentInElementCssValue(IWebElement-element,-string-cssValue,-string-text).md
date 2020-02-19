**Method:**  
```c#
UntilTextToBePresentInElementCssValue(IWebElement element, string cssValue, string text)
```
**Summary:**  
An expectation for checking if the given text is present in the given elements CSS value.

**Parameter:**  
`element` - the WebElement.    
`cssValue` - the CSS value which will be compared.  
`text` - the text to be present in the element attribute.

**Returns:**  
The `IWebElement` once the element CSS value contains the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text is not present in the element CSS value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

Wait.UntilTextToBePresentInElementCssValue(element, "exampleCssValue", "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element CSS value 'exampleCssValue' does not contain 'example text'.

CSS value text: A different string
Should contain: example text
```