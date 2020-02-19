**Method:**  
```c#
UntilTextToMatchElementCssValue(IWebElement element, string cssValue, string text)
```
**Summary:**  
An expectation for checking if the given text matches the given elements CSS value.

**Parameter:**  
`element` - the WebElement.  
`cssValue` - the CSS value which will be compared.
`text` - the text to match the element attribute.

**Returns:**  
The `IWebElement` once the element CSS value matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element CSS value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

Wait.UntilTextToMatchElementCssValue(element, "exampleCssValue", "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element CSS value 'exampleCssValue' does not match 'example text'.

CSS value text: A different string
Should be: example text
```