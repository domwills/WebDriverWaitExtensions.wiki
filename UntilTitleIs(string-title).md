**Method:**  
```c#
UntilTitleIs(string title)
```

**Summary:**  
An expectation for checking the title of a page.

**Parameter:**  
`title` - the expected title, which must be an exact match.

**Returns:**  
`true` when the title matches; otherwise, `false`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitleIs("titleToCheck");
```
**Exception example:**
```
Message: WebDriverWaitExtensions.NotExpectedException : The browser window title doesn't match 'titleToCheck'.

Current title: About | Example
Expected title: titleToCheck
```