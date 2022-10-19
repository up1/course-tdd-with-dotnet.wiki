## UI Testing
* [Selenium](https://www.selenium.dev/)
  * [Selenium IDE](https://www.selenium.dev/selenium-ide/)
  * [Robotframework](https://robotframework.org/) + [SeleniumLibrary](https://github.com/robotframework/SeleniumLibrary/)
  * [Chrome Driver](https://chromedriver.chromium.org/)
* [Cypress](https://www.cypress.io/)
* [Playwright](https://playwright.dev/)
* [Puppeteer](https://github.com/puppeteer/puppeteer)
* Mobile testing with [Appium](https://appium.io/)


## Robotframework + SeleniumLibrary
* Python 3

Install
```
$pip install robotframework
$pip install robotframework-seleniumlibrary
```

Create test script `google.robot`
```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Case 01
	ไปหน้าแรกของ google
	Input Text   name:q2    data

*** Keywords ***
ไปหน้าแรกของ google
	Open Browser    https://www.google.com   browser=gc

```

Run test
```
$robot google.robot
```