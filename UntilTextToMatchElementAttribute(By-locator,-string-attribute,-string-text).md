**Method:**  
```c#
UntilTextToMatchElementAttribute(By locator, string attribute, string text)
```
**Summary:**  
An expectation for checking if the given text matches the given elements attribute.

**Parameter:**  
`locator` -  the locator used to find the element.  
`attribute` - the attribute which will be compared.
`text` - the text to match the element attribute.

**Returns:**  
The `IWebElement` once the element attribute matches the given text; otherwise, `NoSuchElementException` if the element is not found or `NotExpectedException` if the text does not match the element attribute.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

Wait.UntilTextToMatchElementAttribute(By.Id("myId"), "exampleAttribute", "example text");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element attribute 'exampleAttribute' does not match 'example text'.

Attribute text: A different string
Should be: example text
```