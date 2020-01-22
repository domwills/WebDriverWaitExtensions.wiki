**Method:**  
```c#
UntilElementToBeSelected(IWebElement element)
```
**Summary:**  
An expectation for checking if the given element is selected.  

**Parameter:**  
`locator` -  the WebElement.  

**Returns:**  
The `IWebElement` once the given element is selected; otherwise, `NotExpectedException` if the element is not selected.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

var element = driver.FindElement(By.Id("myId"));

wait.UntilElementToBeSelected(element); 
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The element selected state is not set to 'True'.

Locator: By.Id: myId
Displayed: True
Enabled: True
Location: {X=1,Y=0}
Selected: False
Size: {Width=5, Height=10}
TagName: div
Text: apple
```