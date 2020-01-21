**Method:**  
```c#
UntilTextToBePresentInElement(IWebElement element, string text)
```
**Summary:**  
An expectation for checking if the given text is present in the element that matches the given locator.

**Parameter:**  
`element` -  the WebElement.  
`text` - the text to be present in the element.

**Returns:**  
The `IWebElement` once the element contains the given text; otherwise, `NotExpectedException` if the text is not present in the element.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));

var element = driver.FindElement(By.Id("myId"));

Wait.UntilTextToBePresentInElement(element, "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element text does not contain 'example text'.

Element text: A different string
Should contain: example text
```