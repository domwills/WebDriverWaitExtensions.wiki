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

wait.UntilTitleIs("titleToCheck");
```
Every method will allow you to provide an `int` which can be used to override the WebDriverWait timeout property. The code below would wait 20 seconds for the expected condition instead of the 5 seconds which was set when the object was created.
```c#
var driver = new ChromeDriver();
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(5));    

wait.UntilTitleIs("titleToCheck", 20);
```
## Methods
[UntilTitleIs(string title)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTitleIs(string-title))  
[UntilTitleContains(string title)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTitleContains(string-title))  
[UntilUrlToBe(string url)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilUrlToBe(string-url))  
[UntilUrlContains(string fraction)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilUrlContains(string-fraction))  
[UntilElementExists(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementExists(By-locator))  
[UntilElementIsVisible(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsVisible(By-locator))   
[UntilElementIsVisible(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsVisible(IWebElement-element))  
[UntilElementIsNotVisible(By locator)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsNotVisible(By-locator))  
[UntilElementIsNotVisible(IWebElement element)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilElementIsNotVisible(IWebElement-element))  
[UntilTextIsNotPresentInElement(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextIsNotPresentInElement(By-locator,-string-text))    
[UntilTextIsNotPresentInElement(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextIsNotPresentInElement(IWebElement-element,-string-text))  
[UntilTextToBePresentInElement(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElement(By-locator,-string-text))  
[UntilTextToBePresentInElement(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElement(IWebElement-element,-string-text))  
[UntilTextToBePresentInElementAttribute(By locator, string attribute, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementAttribute(By-locator,-string-attribute,-string-text))  
[UntilTextToBePresentInElementAttribute(IWebElement element, string attribute, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementAttribute(IWebElement-element,-string-attribute,-string-text))  
[UntilTextToBePresentInElementCssValue(By locator, string cssValue, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementCssValue(By-locator,-string-cssValue,-string-text))  
[UntilTextToBePresentInElementCssValue(IWebElement element, string cssValue, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementCssValue(IWebElement-element,-string-cssValue,-string-text))  
[UntilTextToBePresentInElementValue(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementValue(By-locator,-string-text))  
[UntilTextToBePresentInElementValue(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToBePresentInElementValue(IWebElement-element,-string-text))  
[UntilTextToMatchElementText(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementText(By-locator,-string-text))  
[UntilTextToMatchElementText(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementText(IWebElement-element,-string-text))   
[UntilTextToMatchElementAttribute(By locator, string attribute, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementAttribute(By-locator,-string-attribute,-string-text))  
[UntilTextToMatchElementAttribute(IWebElement element, string attribute, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementAttribute(IWebElement-element,-string-attribute,-string-text))  
[UntilTextToMatchElementCssValue(By locator, string cssValue, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementCssValue(By-locator,-string-cssValue,-string-text))  
[UntilTextToMatchElementCssValue(IWebElement element, string cssValue, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementCssValue(IWebElement-element,-string-cssValue,-string-text))  
[UntilTextToMatchElementValue(By locator, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementValue(By-locator,-string-text))  
[UntilTextToMatchElementValue(IWebElement element, string text)](https://github.com/expectedresult/WebDriverWaitExtensions/wiki/UntilTextToMatchElementValue(IWebElement-element,-string-text))  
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