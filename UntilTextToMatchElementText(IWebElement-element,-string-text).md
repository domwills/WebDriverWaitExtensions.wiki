**Method:**  
```c#
UntilTextToMatchElementText(IWebElement element, string text)
```
**Summary:**  
An expectation for checking if the given text matches the element text.

**Parameter:**  
`element` - the WebElement.    
`text` - the text to match the element text.

**Returns:**  
The `IWebElement` once the element text matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text doesn't match the element text.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

Wait.UntilTextToMatchElementText(element, "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element text does not match 'example text'.

Element text: A different string
Should be: example text
```