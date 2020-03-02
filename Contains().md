**Summary:**  
An expectation for checking that the title of a page contains a case-sensitive substring.

**Method:**  
```c#
UntilTitle().Contains(string title)
```

**Variations:**  
```c#
UntilTitle().Contains(string title)
UntilTitle().Contains(string title, int waitTimeInSeconds)
```

**Parameters:**  
`title` - the fragment of title expected.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.  

**Returns:**  
`true` when the title matches; otherwise, `NotExpectedException`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitle().Contains("fragmentToCheck");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The browser window title doesn't contain 'fragmentToCheck'.

Current title: About | Example
Should contain: fragmentToCheck
```