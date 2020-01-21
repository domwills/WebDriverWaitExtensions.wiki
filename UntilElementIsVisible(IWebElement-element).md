**Method:**  
```c#
UntilElementIsVisible(IWebElement element)
```
**Summary:**  
An expectation for checking that an element is present on the DOM of a page and visible. Visibility means that the element is not only displayed but also has a height and width that is greater than 0.

**Parameter:**  
`element` -  the web element.  

**Returns:**  
The 'IWebElement' once it is visible; otherwise, 'NotExpectedException'.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

wait.UntilElementIsVisible(element); 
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