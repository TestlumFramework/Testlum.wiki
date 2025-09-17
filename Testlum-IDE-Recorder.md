# 🎥 Using the Web Recorder

The **Web Recorder** in Testlum IDE helps you build test scenarios by simply interacting with your website.  
**No need to manually add steps — just click, type, and navigate as a user would, and the recorder will capture everything for you.**

---

## ✨ What Is the Web Recorder?

The Web Recorder is a built-in tool that:

- 🖱️ **Records your real-time interactions** with a web page
- 🔧 **Converts them into structured test steps** inside your current scenario
- 🧠 **Auto-detects actions, elements, inputs, waits, and assertions**
- 💾 Saves all steps directly into the Testlum IDE

This allows anyone, even without coding skills, to quickly build reliable test scenarios by example!

---


## 🚀 How to Start Recording

> !****IMPORTANT** In opened Recorder you would see only valid scenarios (Valid scenario is a scenario that contains  “Settings” and “Overview” and at least one added tag with all required fields filled with correct data).**


<img width="850" height="420" alt="valid scenario" src="https://github.com/user-attachments/assets/f4aebf65-41b1-45c1-b39d-fbb3d07e9791" />


1. Click on the special button to launch the Recorder modal window


![recorder-1.png](images/recorder-1.png)


2. Click on Start button in opened modal window


![recorder-2.png](images/recorder-2.png)


3. After that 2 Recorder windows will be opened: Configuration window and Project Editor. Configuration window consists of 2 tabs: Configuration tab and Website tab. Recorder will automatically open website from ui.xml settings. So make sure that you provided needed website URL.


![recorder-3.png](images/recorder-3.png)

4. Configure test recording if needed.
From Configuration Tab in the left Recorder window you can:
Configure automatic wait command adding with configured time to wait after each recorded step (тут посилання на інструкцію до використання команди wait)
Automatic screenshots capturing after each recorded step with configured match percentage and flexible screen resolution changing (тут посилання на інструкцію по використанню скріншотів)
Also, you can record such actions as: tab (switch, open, close) (тут посилання на інструкцію до використання команди tab by clicking + and navigate (by clicking on Go button).(тут посилання на інструкцію до використання команди navigate) from here. All these steps will be recorded only when recording is enabled from Project Editor of the Recorder.


![recorder-5.png](images/recorder-5.png)

![recorder-4.png](images/recorder-4.png)

5. After that You can verify recorded actions. Make some changes right in recorder and switch back to IDE to verify that all recorded actions were successfully transfered to Your automation test. 

6. Recorder also will generate a list of all possible locators for each web element You interacted with and place them in generated file inside `locators/pages` folder

7. Click **Stop Recording** in the IDE when done

✅ Your test steps will be automatically added to the open scenario.

---

## 💡 What Gets Captured?

The recorder can capture and generate steps for all web commands in Testlum `except`:

- `javascript`
- `repeat`
- `condition`

---

## 🛠 Post-Recording Actions

After recording:

- You can review, edit, or rearrange the recorded steps
- Add assertions or variables to validate behavior
- Parameterize values for reuse or data-driven testing

> The recorder gives you a **solid starting point**, and you can always fine-tune steps in the visual editor.

---

## 🧪 Configuration Tab

From `Configuration Tab` in the left Recorder window You can:

- Record such actions as: `tab` (`switch`, `open`, `close`), `navigate` (by clicking on **Go** button). All these steps will be recorded only when recording is enabled from right window of the Recorder
- Configure automatic `wait` command adding with configured time to wait after each recorded step
- Automatic screenshoots capturing after each recorded step with configured match percentage and flexible screen resolution changing

![recorder-5.png](images/recorder-5.png)

## ✅ Assertion Mode

> Assertion Mode allows you to **quickly verify elements, values, and behaviors** in your application  
without writing code — simply select what you want to validate.

### 🚀 How to Use Assertion Mode

1. Start recording in the right Recorder window 
2. Click the **🔍 Assertion Mode** button
4. Hover over any element — you’ll see an outline around it
5. Click the element to record assetion of web element presence

![recorder-6.png](images/recorder-6.png)

## 🔍 Customizing Locators

> When recording user actions, our tool automatically generates locator IDs (used to identify elements in your tests). By default, these IDs follow a standard pattern, but you can customize both the format and the storage location.

After recording of particular step You can open generated details of the recorded command and change generated locator id using `Locator Id` input field.

Or change Locator File to existing file in Your project in IDE from the drop down or input a new file location inside `pages` folder and we will automatically create file with locator in specified place

Custom locator IDs help:

* Improve test readability
* Reduce test fragility
* Match existing project naming conventions

![recorder-7.png](images/recorder-7.png)