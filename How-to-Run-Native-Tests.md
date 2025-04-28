# 🚀 Run Native Applications Test

[![Watch the video](https://img.youtube.com/vi/NR0VB2LOE3c/0.jpg)](https://www.youtube.com/watch?v=NR0VB2LOE3c)

> 1. Choose your testing platform: [Android Studio/Xcode](./Testing-with-Android-Studio-and-XCode), [BrowserStack](./Testing-with-BrowserStack), or [Physical Devices](./Testing-with-Physical-Devices).

> 2. Adjust global settings and [native configuration](./UI-Configuration#Native-Applications) to suit your needs.

> 3. Inside the `scenarios` folder, create a test folder, and then add a `scenario.xml` file:
> ``` 
> main-test-resources-folder/
> ├──scenarios/
> ├──── native-test/
> │      └── scenario.xml
> ```

> 4. Set up your locators by creating a [locators page](./Locators) file inside the `pages` folder and adding the necessary locators.
> Locators collecting in native apps described [here](./Locators-Collecting-in-Native-Applications.md).

> 5. Structure your `scenario.xml` as follows:
> ```xml
> <scenario xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
>           xmlns="http://www.knubisoft.com/testlum/testing/model/scenario"
>           xsi:schemaLocation="http://www.knubisoft.com/testlum/testing/model/scenario scenario.xsd">
> 
>     <overview>
>         <description>My first Testlum Test for Native App</description>
>         <name>Initial Test</name>
>     </overview>
> 
>     <settings>
>         <tags>native</tags>
>     </settings>
> 
> </scenario>
> ```

> 6. Now, inside the `<native>` command, write your test scenario, for example:
> ```xml
> <native comment="Start native script">
>
>     <input comment="Input user email" locator="login.email" value="test@testlum.com"/>
>        
> </native>
> ```