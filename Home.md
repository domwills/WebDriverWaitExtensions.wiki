# WebDriverWaitExtensions

## Description

This is an extension class for the WebDriverWait object which provides helpful wait conditions. This builds on the Expected Conditions class which was previously included with Selenium. Each method will now provide a meaningful exception rather than the standard WebDriverTimeoutException exception.  
  
**Old error message:**
```
Message: OpenQA.Selenium.WebDriverTimeoutException : Timed out after 10 seconds
```
**New error message:**
```
Message: WebDriverWaitExtensions.NotExpectedException : The URL doesn't match 'www.different.com'.

Current URL: www.example.co.uk
Expected URL: www.different.com
```
## Usage
The package will provide extension methods which can be used as follows:
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitle().Is("titleToCheck");
```
Every method will allow you to provide an `int` which can be used to override the WebDriverWait timeout property. The code below would wait 20 seconds for the expected condition instead of the 5 seconds which was set when the object was created.
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitle().Is("titleToCheck", 20);
```
## Methods
Each method provides different conditions that are expected to be met.  
  
[UntilElement()](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElement())  
[UntilFrame()](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilFrame())  
[UntilText()](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilText())  
[UntilTitle()](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTitle())  
[UntilUrl()](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilUrl())  