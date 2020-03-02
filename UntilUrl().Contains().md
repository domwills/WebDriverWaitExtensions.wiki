**Summary:**  
An expectation for checking that the URL of the current page contains a case-sensitive substring.  

**Method:**  
```c#
UntilUrl().Contains()
```

**Variations:**  
```c#
UntilUrl().Contains(string fraction)
UntilUrl().Contains(string fraction, int waitTimeInSeconds)
```

**Parameters:**  
`fraction` - the fraction of the URL that the page should be on.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
`true` when the URL contains the text; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilUrl().Contains("example");
```
**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The URL doesn't contain 'example'.  

Current URL: https://www.different.com
Should contain: example
```