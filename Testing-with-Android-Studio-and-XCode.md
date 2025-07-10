# Testing with Android Studio and XCode

<details open>
<summary>Android Studio</summary>

> The first step is to download AndroidStudio from the official [website](https://developer.android.com/studio?gclid=Cj0KCQiAic6eBhCoARIsANlox87h-OE6qCvbrT4GBiKgT7QC0VamT-q0JgeX0szu5Xh5WVpmlFZyODgaAiBdEALw_wcB&gclsrc=aw.ds).

> Install and launch the application.

> Click `More Actions`.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/h9av9vcn12m93eezo4d2d7wjwbjn0c6heu878xztzd6shungukxoy5ociot8t3sg.png">
</div>

> Click on `Virtual Device Manager`.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/ec8fdh1aqatmqvztkj5558ofrre23k2zngrqtvdrf1ls7cdra8mrp6srb6v0gyg5.png">
</div>

> To create a new device click `Create Virtual Device`.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/djkdb3eaot6zp8shxelfrus8kb6gj1w9rw42iqh5qmaw60k8wylvwcxt2edm4yv1.png">

</div>

> Choose the appropriate one from the list of all available devices and finish the process of setting up.

> Launch the emulator.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/qu96pn5mjn7858j4ufzdafowmcrohmyixivnuwjtlkpvsi7ts2cvmg6zvniqwpql.png">

</div>

> After Android installation emulator is ready to be used.

>  ⚠️ **Note**: Additional steps for `native` apps:

> Launch the emulator and download the application from the Play Market or download it from third-party resources.

> Run the downloaded application and open Logсat.

> Clear logs on the left.

> Enter the command in the search engine `.android.intent.action.MAIN`.

> Find in the logs the value `cmp=com` We need this value in the config file.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/m3jkdypredtkdpflpbsq57l3fu28a4jrztgjyy1z67oaikpzgmd2l67092zomt6z.png">
</div>

> ⚠️ [About Mobile Browser Configuration](./UI-Configuration#Mobile-Browser)
> 
> - `deviceName` – field that represent the name of the emulator. It is setted up automatically by default as the name of the device and API version.
> - `platformVersion` – version of the Android that is installed on the device.
> - `udid` – Unique Device Identifier. Emulator-5554 is default UDID for an Android device.
> - `appPackage` – app package name.
> - `appActivity` – app activity that found in previous screenshot or if it does not work, then you can download the "apk info" application to the device and find an activity with the name MainActivity or HomeActivity.
>
> ```xml
> <deviceName>Pixel 5 API 31</deviceName>
> <platformVersion>15.0</platformVersion>
> <udid>emulator-5554</udid>
> <appPackage>com.todoist</appPackage>
> <appActivity>com.todoist/.alias.HomeActivityDefault</appActivity>
> ```

</details>

<details open>
<summary>Launching iOS simulator</summary>

> Download [xcode](https://apps.apple.com/us/app/xcode/id497799835?mt=12).

> Click on Xcode on toolbar.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/onpbo3vvcunprmbmxbtten1y2m0phg7700gtu7ykyo9zjrmqrocjgiizk5pobhty.png">

</div>

> Click on `Open developer tool` and there choose simulator.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/av2s2gx008pr217xxfrgsosdo5ka7e363cfq3vbm8k334ia1tsn74kywaufzn5n3.png">

</div>

> Click on `File` and choose `Open simulator`. Choose iOS version and proper device. Click on that device.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/6s6rk0rxar62r9vzygb86wdcv7t1irlg67yjdeod2vzwebdeyojnn8inl31rlko1.png">

</div>

> After loading of the iOS simulator is ready to be used.

> To get `UDID` of the iOS simulator you need to go back to Xcode. On the tool bar choose `Window` and choose there `devices and simulators`.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/c8sq43d4kk4cmy2fjg60g9851f9hxhxzjj068it5trdfs43db2t4wqj7u4mb2y8d.png">

</div>

> Click on the `simulators`, choose needed simulator and get its `UDID`.

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/rimm0nz07g3485l3c35yv5442nvuc71v05x4a1k7hhmkjixaau8b6woy4420pet5.png">

</div>

</details>

<details open>
<summary>Simulator connection to Appium</summary>

> Make sure that You have installed [node](https://nodejs.org/en/download).
> To connect Testlum to the simulator you need to download additional software – [appium](https://appium.io/docs/en/2.0/quickstart/install/) server.

> After Appium installation install additional Appium driver
> ```shell
> sudo appium driver install uiautomator2
> ```

> And launch Appium with permission for chromedriver autodownload
> ```shell
> appium --allow-insecure chromedriver_autodownload
> ```

> [Set up](./UI-Configuration#Mobile-Browser) connecting in the config file in Testlum:
> ```xml
> <connection>
>    <appiumServer>
>        <serverUrl>http://127.0.0.1:4723/</serverUrl>
>    </appiumServer>
> </connection>
> ```

> Click on “Edit configurations”.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/2c5czzqrz63ccdrmcjd0wnrhnh5n21sqfyf1a1weieqovinzqjy9qgonorx7fa6c.png">
</div>

> Provide path to Java and Android SDK (this folder can be found after installing Android Studio) if they are not declared as global home variables.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/e1gn74d3xtynuposhvlhkad36u4vpsthtxhehkdn6ex5d6eu7ujoyyf8j0bpj4kf.png">
</div>

> Click `Save and Restart`.

> Run simulator and start Appium server - Android testing ready to use.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/pfiilzcrgim8lpr3kwiv6v52t9by70id1tvdyzjtushyh4mrw8a068ks1gnej220.png">
</div>

> ⚠️ **How to deal with set up errors**
> 
> If there is a driver error when launching the emulator for a mobile browser, the following will help you:
> - You need to go to the site https://chromedriver.chromium.org/downloads and download your version of your Chrome driver in the emulator.
> - The downloaded Chrome driver needs to be thrown into this path.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/hlpw1hutbwicrhwzl5eby8qsnalk3sjqn177uwtbfppkauf2ywllbpnj7jxn0qs8.png">
</div>

> Now save your changes Save As Preset and your saved config will show up in Preset.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/kx3qvi5zti8z2yeasihhcwpqqfv6y7v6knavs6vl0oe8rhjeaxbfxwz7xbt6vll8.png">
</div>

> Run the simulator and start the Appium server - Android testing ready to use.

> ⚠️ **For iOS testing, it is needed to download [appium web driver agent](https://github.com/appium/WebDriverAgent/releases).**
> - Choose the latest release download it and unzip it.
> - Go to the Appium server. Right-click on it, choose “Show package content”.
> - Open “Contents”.
> - Open “Resources”.
> - Open “App”.
> - Open “Node modules”.
> - Open “Appium”.
> - Open “Node modules”.
> - Here delete all old files in appium-webdriveragent and paste new ones from that folder which was downloaded in the first step.
> 
> To finish setting up just relaunch Appium server. Start Appium server, fill in the config and the iOS simulator is ready for the test.
> Type to search, ESC to discardType to search, ESC to discardType to search, ESC to discard.


</details>