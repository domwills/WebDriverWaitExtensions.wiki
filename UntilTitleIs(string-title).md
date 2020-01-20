**Method:**  
```c#
Wait.UntilTitleIs(string title)
```

**Summary:**  
An expectation for checking the title of a page.

**Param:**  
The expected title, which must be an exact match.

**Returns:**  
`true` when the title matches; otherwise, `false`.

**Usage:**  
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    
wait.UntilTitleIs("titleToCheck");
```
