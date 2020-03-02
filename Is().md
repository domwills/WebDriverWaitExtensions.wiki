**Summary:**  
An expectation for checking the title of a page.

**Method:**  
```c#
UntilTitle().Is()
```

**Variations:**  
```c#
UntilTitle().Is(string title)
UntilTitle().Is(string title, int waitTimeInSeconds)
```

**Parameters:**  
`title` - the expected title, which must be an exact match.  
`waitTimeInSeconds` - the time in seconds which is used to overwrite the WebDriverWait timeout.

**Returns:**  
`true` when the title matches; otherwise, `false`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitle().Is("titleToCheck");
```
**Exception example:**
```
Message: WebDriverWaitExtensions.NotExpectedException : The browser window title doesn't match 'titleToCheck'.

Current title: About | Example
Expected title: titleToCheck
```