**Method:**  
```c#
UntilElementIsNotVisible(IWebElement element)
```
**Summary:**  
An expectation for checking that an element is either invisible or not present on the DOM.  

**Parameter:**  
`element` -  the WebElement.  

**Returns:**  
`true` if the element is not displayed; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

wait.UntilElementIsNotVisible(element); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is still visible.

Locator: By.Id: myId
Displayed: True
Enabled: True
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```