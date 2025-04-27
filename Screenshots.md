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

> Takes screenshots for each UI test step.
> 
> Screenshots will appear in screenshots folder. And they can be check after running the test.
> 
> In addition, they can be seen in reports: open the test report in the report folder and see each step of the UI test with an attached screenshot.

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