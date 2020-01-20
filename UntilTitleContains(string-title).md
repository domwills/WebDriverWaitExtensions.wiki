**Method:**  
```c#
UntilTitleContains(string title)
```

**Summary:**  
An expectation for checking that the title of a page contains a case-sensitive substring.

**Parameter:**  
`title` - the fragment of title expected.

**Returns:**  
`true` when the title matches; otherwise, `NotExpectedException`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.TitleContains("fragmentToCheck");
```

**Exception example:**  
```
Message: WebDriverWaitExtensions.NotExpectedException : The browser window title doesn't contain 'fragmentToCheck'.

Current title: About | Example
Should contain: fragmentToCheck
```