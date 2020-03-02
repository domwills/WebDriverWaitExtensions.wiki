**Summary:**  
An expectation for the URL of the current page to be a specific URL.  

**Method:**  
```c#
UntilUrl().ToBe(string url)
```

**Variations:**  
```c#
UntilUrl().ToBe(string url)
UntilUrl().ToBe(string url, int waitTimeInSeconds)
```

**Parameters:**  
`url` - the URL that the page should be on.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
`true` when the URL is what it should be; otherwise, `NotExpectedException`.  

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilUrl().ToBe("https://www.example.com");
```  

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The URL doesn't match 'https://www.example.com'.

Current URL: https://www.different.com
Expected URL: https://www.example.com
```