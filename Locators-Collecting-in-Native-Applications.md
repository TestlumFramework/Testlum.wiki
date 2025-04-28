# Collection of mobile locators

### How to use uiautomatorviewer

> To interact, you will need to run the file `uiautomatorviewer`.
> The file path is in the Android folder `/home/admin/Android/Sdk/tools/bin`.
> For Linux users, you need to enable the feature in order for it to run as an application.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/25qto3ruw7vumvyatw02czuio7dcbmn1qlme5n95ldxuftj81fqpajm5da0y72ac.png">
</div>

> Thanks to `uiautomatorviewer` you can select locators by simply clicking on one of the elements, you can also:
> - upload saved screenshots from folder;
> - take a screenshot of the screen, provided that Android Studio is running;
> - save screenshots in folders.
> 
> After launching the emulator and application the Android Studio in uiautomatorviewer needs to take a screenshot of the device.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/9awngvzbrs9qwgo5z3uc3ahtfomwjl17tap9t738kn6ub13u9j14gzd00xtd5nfe.png">
</div>

#### After taking a screenshot of the screen, you have the opportunity to select locators

> For `id` locator select `resource-id` just need to copy and paste it into the locator

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/dej9uhiowmp4l4pc19e5bci1omo4c34w54sv1awwwcwqp4fxnmgoffed8gc7wgbk.png">
</div>

```xml
<locator locatorId="name">
         <id>com.todoist:id/fab</id>
</locator>
```

> It is also possible to use `xpath` as a locator. This locators is divided into two types:
>
> 1. Using `//` with class with `[@content-desc='name']`.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/bpiorzp3tjf8cx4r14ktgdr4t45sk3y1uc271x0j1cy0fbnbcu5b3ys3ye8kk51r.png">
</div>

```xml
<locator locatorId="name">
       <xpath>//android.widget.nameClass[@content-desc='name']</xpath>
</locator>
```

> 2. Using `//` with class with `[@text='name']`.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/2puu0n8hqy0094vl6yygvvu57yo9pmmesfswk9obmkisbhk30ddwi58e8c788v5h.png">
</div>

```xml
<locator locatorId="name">
       <xpath>//android.widget.nameClass[@text='name']</xpath>
</locator>
```

### How to use Appium Inspector
> 1. **Prerequisites:**
> - **Install Node.js:** Appium requires Node.js to run. If you haven’t already, download and install Node.js from the official website: https://nodejs.org/
> - **Install Appium:** Install the Appium command-line tool using npm (Node Package Manager) by running the following command in your terminal: `npm install -g appium`
> - **Install Appium Server Dependencies:** Appium requires additional dependencies for different platforms (Android and/or iOS).

> 2. **Launch Appium Server:**
> - Open a terminal window.
> - Start the Appium server by running the command: appium.

> 3. **Connect a Mobile Device or Emulator/Simulator:**
> - Make sure you have a physical mobile device connected to your computer with USB debugging enabled, or you have an emulator/simulator set up and running.

> 4. **Open Appium Inspector:**
> - Install and open [Appium Inspector](https://github.com/appium/appium-inspector/releases).

> 5. **Configure Appium Inspector**
> 
> In the Desired Capabilities section, enter the capabilities required for your specific app and device.
> - `Platform`: Select the platform of your device (Android or iOS).
> - `Device Name`: Choose the connected device or emulator/simulator.
> - `Platform Version`: Specify the platform version of the device.
> - `AutomationName`.
> 
> Example for Android
> ```json
> {
>     "platformName": "Android",
>     "appium:deviceName": "MyDevice",
>     "appium:platformVersion": "13.0",
>     "appium:automationName": "uiautomator2"
> }
> ```

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/m2qoipyceyderhzvgmpx4yf9z7ditfvixh5e1trleb248eosw9in2d57vdecd0i3.png">
</div>

> For iOS, set platformName to iOS and configure the capabilities accordingly (like deviceName, platformVersion, automationName, etc.).

> 6. **Start a Session**
> - Click the “Start Session” button in Appium Inspector. This will initiate a connection between the Inspector and the mobile device/emulator. If everything is set up correctly, Appium Inspector will connect to your device or emulator and launch your app for inspection.

> 7. **Inspect and Interact:**
> - The Appium Inspector GUI will display a preview of your app’s user interface.
> - Interact with the app by clicking, tapping, swiping, or performing other actions on the app’s elements.
> - As you interact with elements, Appium Inspector will highlight the selected element and display its properties in the right panel.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/j85h9apmxhz1oc0i0v6mu7ysnq3ejy4kr1vttrz95jdwzqa53tr51tvysr7bx7ci.png">
</div>

> 8. **Identify Elements:**
> - Use Appium Inspector to identify the elements you want to automate. Take note of the element properties, such as resource IDs, accessibility IDs, class names, etc.