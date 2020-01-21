**Method:**  
```c#
UntilElementIsVisible(By locator)
```
**Summary:**  
An expectation for checking that an element is present on the DOM of a page and visible. Visibility means that the element is not only displayed but also has a height and width that is greater than 0.

**Parameter:**  
`locator` -  the locator used to find the element.  

**Returns:**  
The 'IWebElement' once it is located and visible; otherwise, 'NoSuchElementException' if the element is not found or 'NotExpectedException' if the element is not displayed.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementIsVisible(By.Id("myId")); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is not visible.

Locator: By.Id: myId
Displayed: False
Enabled: True
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```