**Method:**  
```c#
UntilElementIsNotVisible(By locator)
```
**Summary:**  
An expectation for checking that an element is either invisible or not present on the DOM.  

**Parameter:**  
`locator` -  the locator used to find the element.  

**Returns:**  
`true` if the element is not displayed; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilElementIsNotVisible(By.Id("myId")); 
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