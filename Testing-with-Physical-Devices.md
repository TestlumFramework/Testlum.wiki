# Testing with Physical Devices

### Enable USB debugging mode on your Android device

> Note: enabling the developer options or debug mode on your device may differ depending on the device and OS version. 
> In case our guide does not suit you, please check how it is done on your device’s manufacturer's official website or check the official Android Studio [documentation](https://developer.android.com/studio/debug/dev-options) on how it is done.

First, we need to enable developer options if they were hidden from your phone Settings until now. 
On your device, find the Build number option. 
The location of the Build number settings is usually this way: `Settings > About phone > Build number` (click several times).

Once developer options are enabled, we must enable the USB debugging mode on your Android device.

For that, go to `Settings > Additional settings > Developer Options > USB debugging` and turn it `on`.

Also, you need to enable installation via USB and USB debugging (Security settings) because devices running Android 9 (Pie) or above have restrictions on accessing certain internal settings that have been introduced.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/dq2rmw39i8g1fvuxdjlwjilu146lb1v4sn98vant9c3d2c8rtwcxnzqazpchr875.jpeg">
</div>

Then, connect your Android device to the computer via a USB cable and allow USB debugging mode.

### Install drivers for your device

Usually, all the devices install drivers automatically once they are connected to the computer. But, if you have a problem connecting your device to your computer, try to do this:

> If your device manufacturer is Google, you can install your USB drivers from Android Studio.
> 
> - Open Android Studio and go to `Settings > Languages&Frameworks > Android SDK`
> - In the window that opens, select the `SDK Tools` tab, check the box `Google USB Driver`, and click `Apply`.

> For other devices:
> 
> - Find in a search engine on your computer the `Device Manager` settings.
> - Find `Portable Devices`, right-click on `Your Device Name`, and choose `Update driver`.
> - Choose the `Search automatically` option.
> - Or download and install them manually from your manufacturer's official website.

### Setting up the configuration file

> ⚠️ Note: If you have not yet installed and configured [Android Studio](https://developer.android.com/studio), please do it to continue with real device testing.

Open Android Studio and create a new project, then name it

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/tu5y2djzxpzau5teh1u4d0lfjo9jhqzh0kqehc37xfl8ayclwac75ew4uuotwz3b.png">
</div>

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/195vzxjemrp0950ly6pwr2j9t9an9p8d9fn626p4wh3b80nwcdqsvshxpmxjsy04.png">
</div>

Open tab `View > Tool Windows > Device Manager`.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/wv7em2tu5bkh7anysaglj4rx09k047ejjcp1opwoaq6pcru6vq27dn5tc2hmw8se.png">
</div>

🛠️ Configure `ui.xml` File

Inside your `config` folder, locate and edit the `<native>` block in the `ui.xml` file.  
Use `<appiumServer>` inside `<connection>` and `<appiumCapabilities>` inside `<device>`.  
Fill in the following tags:

|       **Tag**       | **Description**                                                       |
|:-------------------:|:----------------------------------------------------------------------|
|   `<deviceName>`    | Copy the device name from Android Studio and paste it.                |
| `<platformVersion>` | Find it on your device (Settings ➔ About phone) or in Android Studio. |
|      `<udid>`       | Run `adb devices` in your CLI and copy the device ID.                 |

⚡ Launch Appium Server

- If you don't have Appium installed, install it first.
- Then launch Appium by running the command:

```bash
appium
```

> 🗂️ Example `ui.xml` Configuration
> 
> ```xml
> <native enabled="true">
>    <takeScreenshots enable="false"/>
>    <elementAutowait seconds="300"/>
>    <connection>
>        <appiumServer>
>            <serverUrl>http://127.0.0.1:4723/</serverUrl>
>        </appiumServer>
>    </connection>
>    <devices>
>        <device alias="NATIVE_0" platformName="android" enabled="true">
>            <appiumCapabilities>
>               <deviceName>Xiaomi 2201116SG</deviceName>
>               <platformVersion>13.0</platformVersion>
>               <udid>453d10d9af64</udid>
>               <appPackage>com.todoist</appPackage>
>               <appActivity>com.todoist.activity.HomeActivity</appActivity>
>            </appiumCapabilities>
>        </device>
>    </devices>
> </native>
> ```

🛎️ Final Step: Appium Settings Installation

> After starting a native test scenario, your device may automatically prompt you to install **Appium Settings**.  
> 👉 Simply **accept** the installation to ensure everything works smoothly.

✅ Now you are ready to run native tests on a real device with Testlum!  
Enjoy your seamless mobile automation journey! 🚀