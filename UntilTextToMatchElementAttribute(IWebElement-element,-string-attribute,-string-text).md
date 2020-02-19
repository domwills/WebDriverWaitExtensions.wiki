**Method:**  
```c#
UntilTextToMatchElementAttribute(IWebElement element, string attribute, string text)
```
**Summary:**  
An expectation for checking if the given text matches the given elements attribute.

**Parameter:**  
`element` - the WebElement.   
`attribute` - the attribute which will be compared.
`text` - the text to match the element attribute.

**Returns:**  
The `IWebElement` once the element attribute matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element attribute.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));  

var element = driver.FindElement(By.Id("myId"));  

Wait.UntilTextToMatchElementAttribute(element, "exampleAttribute", "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element attribute 'exampleAttribute' does not match 'example text'.

Attribute text: A different string
Should be: example text
```