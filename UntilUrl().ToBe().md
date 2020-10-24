**Summary:**  
An expectation for the URL of the current page to be a specific URL.  

**Method:**  
```c#
UntilUrl().ToBe()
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
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilUrl().ToBe("https://www.example.com");
```  
or
```c#
var condition = wait.UntilUrl().ToBe("https://www.example.com");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The URL doesn't match 'https://www.example.com'.

Current URL: https://www.different.com
Expected URL: https://www.example.com
```