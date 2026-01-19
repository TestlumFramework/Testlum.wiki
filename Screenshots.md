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



# Screenshot Masking in Visual Comparison

## Overview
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


## How to use it


1.Open necessary image, in which you would like to use masking and click green eye icon. 

**!!!Pay attention!!! To use this feature image have to be located inside scenario folder**


<img width="1000" height="700" alt="1 step" src="https://github.com/user-attachments/assets/8412be69-7b0b-41be-a07e-f006fbabd3df" />


“Edit image mask” window will be opened.



2.Select necessary area , that you want to exclude via “Click and drag” action. Selected area has red frame and red background.

You can see excluded areas coordinates in scenario tree or XML Editor accordingly.




<img width="700" height="500" alt="the end2" src="https://github.com/user-attachments/assets/15ddc774-a0c3-44c2-b9ad-42f80994be5f" />

<img width="591" height="273" alt="the end1" src="https://github.com/user-attachments/assets/4c0374b2-2795-4d47-ad47-3904396148fb" />




3.Use undo/redo buttons or remove button if needed. 


<img width="700" height="600" alt="step 4" src="https://github.com/user-attachments/assets/2b748ac3-db95-41f3-b06a-1149faf485e7" />

4.Click “Save” button




Selected areas will be excluded from comparison while test run

