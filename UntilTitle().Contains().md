**Summary:**  
An expectation for checking that the title of a page contains a case-sensitive substring.

**Method:**  
```c#
UntilTitle().Contains()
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
A `Condition` object providing the condition result and error if encountered. 

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitle().Contains("fragmentToCheck");
```
or
```c#
var condition = wait.UntilTitle().Contains("fragmentToCheck");

Assert.IsTrue(condition.Result, condition.Error);
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The browser window title doesn't contain 'fragmentToCheck'.

Current title: About | Example
Should contain: fragmentToCheck
```