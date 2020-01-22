**Method:**  
```c#
UntilElementToBeClickable(IWebElement element)
```
**Summary:**  
An expectation for checking an element is visible and enabled such that you can click it.

**Parameter:**  
`locator` -  the WebElement.    

**Returns:**  
The `IWebElement` once it is located and clickable (visible and enabled); otherwise, `NotExpectedException` if the element is not displayed or enabled.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

wait.UntilElementToBeClickable(element); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element is not visible and not enabled.

Locator: By.Id: myId
Displayed: False
Enabled: False
Location: {X=1,Y=0}
Selected: True
Size: {Width=5, Height=10}
TagName: div
Text: apple
```