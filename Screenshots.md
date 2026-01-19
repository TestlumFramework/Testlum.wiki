# 📸 Screenshots in Testlum

Testlum allows capturing screenshots during UI test execution to visually track each test step and simplify debugging.

## 🛠️ How to Enable Screenshots

You can configure screenshot capturing via the `ui.xml` file:

```xml
<takeScreenshots enabled="true"/>
```

- When enabled, screenshots are automatically captured after each UI action.
- Screenshots are saved into a `screenshots` folder in the same folder where `scenario.xml` is placed.
- They are also visible inside generated reports for easy step-by-step tracking.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/0nytyuk2aaby7d5a09phmwpdlykkuxk7h7a1czzwzesovcnjd5wifvr00oozucf8.png">
</div>

## 🌟 Advantages of Using Screenshots

- Capturing screenshots without opening the browser window (headless execution).
- Capturing screenshots even inside Docker containers.
- Automatic generation in the scenario's folder structure.
- Capturing screenshots on exceptions to visually detect errors.

## 🛡️ Error Detection with Screenshots

Testlum enhances debugging by capturing the exact step where an error occurs.  
The `<screenshotsLogging>` feature ensures that exceptions are visually traceable, especially across different browser configurations.

**### Screenshot Masking in Visual Comparison**
**## Overview**
Screenshot masking is a feature used in UI testing to exclude specific areas of a screenshot from visual comparison.
Masked areas are ignored during image comparison, allowing tests to focus only on meaningful UI changes.
This functionality is especially useful when parts of the UI change dynamically and cause false test failures
What Masking Covers

Masking allows excluding any rectangular area of a screenshot from comparison, including:

* Dynamic text blocks (dates, counters, IDs)


* User avatars or profile photos


* Advertisements and third-party widgets


* Animated UI elements


* Content that differs across environments (dev / staging / prod)


Masked areas are ignored completely during the comparison process.

