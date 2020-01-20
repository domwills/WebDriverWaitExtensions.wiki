**Method:**  
```c#
UntilUrlContains(string fraction)
```
**Summary:**  
An expectation for checking that the URL of the current page contains a case-sensitive substring.  

**Parameter:**  
`fraction` - the fraction of the url that the page should be on.  

**Returns:**  
`true` when the URL contains the text; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilUrlContains("example");
```
**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The URL doesn't contain 'example'.  

Current URL: https://www.different.com
Should contain: example
```