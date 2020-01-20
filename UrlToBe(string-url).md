**Method:**  
```c#
UntilUrlToBe(string url)
```

**Summary:**  
An expectation for the URL of the current page to be a specific URL.  

**Param:**  
The URL that the page should be on.  

**Returns:**  
`true` when the URL is what it should be; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UrlToBe("https://www.example.com");
```  

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The URL doesn't match 'https://www.example.com'  

Current URL: https://www.different.com
Expected URL: https://www.example.com
```