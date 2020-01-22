# WebDriverWaitExtensions

## Description

This is an extension class for a WebDriverWait object which provides helpful wait conditions. This builds on the Expected Conditions class which was previously included with Selenium. Each method will now provide a meaningful exception rather than the standard WebDriverTimeoutException exception.  
  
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

## Methods
[UntilTitleIs(string title)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTitleIs(string-title))  
[UntilTitleContains(string title)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTitleContains(string-title))  
[UntilUrlToBe(string url)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UrlToBe(string-url))  
[UntilUrlContains(string fraction)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilUrlContains(string-fraction))  
[UntilElementExists(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementExists(By-locator))  
[UntilElementIsVisible(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsVisible(By-locator))   
[UntilElementIsVisible(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsVisible(IWebElement-element))  
[UntilElementIsNotVisible(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsNotVisible(By-locator))  
[UntilElementIsNotVisible(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsNotVisible(IWebElement-element))  
[UntilTextToBePresentInElement(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElement(By-locator,-string-text))  
[UntilTextToBePresentInElement(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElement(IWebElement-element,-string-text))  
[UntilTextToBePresentInElementValue(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementValue(By-locator,-string-text))  
[UntilTextToBePresentInElementValue(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementValue(IWebElement-element,-string-text))  
[UntilFrameToBeAvailableAndSwitchToIt(string frameLocator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilFrameToBeAvailableAndSwitchToIt(string-frameLocator))  
[UntilFrameToBeAvailableAndSwitchToIt(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilFrameToBeAvailableAndSwitchToIt(By-locator))  
[UntilElementToBeClickable(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementToBeClickable(By-locator))  
[UntilElementToBeClickable(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementToBeClickable(IWebElement-element))  
[UntilElementToBeSelected(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementToBeSelected(By-locator))  
[UntilElementToBeSelected(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementToBeSelected(IWebElement-element))  
[UntilElementSelectionStateToBe(By locator, bool selected)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementSelectionStateToBe(By-locator,-bool-selected))  
[UntilElementSelectionStateToBe(IWebElement element, bool selected)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementSelectionStateToBe(IWebElement-element,-bool-selected))  
[UntilElementStopsMoving(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementStopsMoving(By-locator))  
[UntilElementStopsMoving(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementStopsMoving(IWebElement-element))  