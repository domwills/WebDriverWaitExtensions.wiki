**Method:**  
```c#
UntilTextToMatchElementValue(IWebElement element, string text)
```
**Summary:**  
An expectation for checking if the given text matches the specified elements value attribute.

**Parameter:**  
`element` - the WebElement.   
`text` - the text to match the element value.

**Returns:**  
The `IWebElement` once the element value matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element value.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

Wait.UntilTextToMatchElementValue(element, "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element value attribute does not match 'example text'.

Attribute text: A different string
Should be: example text
```