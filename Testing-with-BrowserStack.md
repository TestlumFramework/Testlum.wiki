# Testing with BrowserStack

## Overview

Testing with BrowserStack is a comfortable solution for remote testing which does not require the resources of your computer. With BrowserStack you can test both native apps and mobile browsers on Android and iOS mobile/tablet devices.

Register your account [here](https://www.browserstack.com/users/sign_up).

## Account credentials

> After you register an account, you can choose one of the testing types:
> - for native app testing - [App Automate](https://app-automate.browserstack.com/dashboard/v2/getting-started)
> - for mobile browser testing - just [Automate](https://automate.browserstack.com/dashboard/v2/getting-started)

On the top of one of these pages, you can find an element called `ACCESS KEY`. Here you’ll find your `Username` and `Access key`, which you’ll need to connect to the BrowserStack server. In the next step, we’ll establish a connection between your computer and the BrowserStack server to start your tests.

<div align="center">
<img src="https://uploads.developerhub.io/prod/N9E3/13e1r6u49ece7qhw7jn1h04zih049xmqaba7cb5mpxtjtlqiajrbncc7xi01k8dz.png">
</div>

## Local Binary

### 🔗 Setting Up BrowserStack Local Connection

Before running tests with BrowserStack, you need to establish a local connection between your machine and the BrowserStack servers.  
Follow these simple steps:

#### 📥 Step 1: Download the BrowserStack Local Binary

- Download the [Local Binary](https://www.browserstack.com/docs/automate/selenium/local-testing-binary) suitable for your operating system (Windows, Mac, or Linux).
- After downloading, **unzip** the file.


#### 🖥️ Step 2: Run the Binary

You have two options to launch the BrowserStack Local binary:

#### Option 1: From Command-Line Interface (CLI)

1. Open your terminal (Command Prompt / Terminal).
2. Navigate to the folder where the binary is located.
3. Run the following command (replace `<your access key>` with your BrowserStack access key):

```bash
# For OS X / Linux:
./BrowserStackLocal --key <your access key>

# For Windows:
BrowserStackLocal.exe --key <your access key>
```

✅ Result: BrowserStack Local starts running and connects your machine.

#### Option 2: From Terminal Inside Testlum

1. Open the terminal directly inside Testlum.
2. Run the binary using the absolute path:

```bash
/Users/user/Downloads/BrowserStackLocal --key <your access key>
```

✅ Result: Same successful connection established.

> ⚡ **Important Note:**  
> Always start the BrowserStack Local binary **before** running your tests.  
> You only need to start it **once** per testing session.  
> When you're done testing, simply press **Ctrl+C** to close the local binary.

> ⚡ **Important Note:**
> 
> **Don't forget to update [browserStack connection](./UI-Configuration#BrowserStack-Login) and [device configurations](./UI-Configuration#Mobile-Browser) in `global config`!**

## Running your tests
After you start your tests you can see the test execution in real time, interact with the device during test execution, and view your test results. 
Depending on which type of testing you have chosen, go to the [App Automate](https://app-automate.browserstack.com/dashboard/v2/getting-started) or [Automate](https://automate.browserstack.com/dashboard/v2/getting-started) page. 
Here you’ll see your tests dashboard where you can find tests in execution and finished ones in the All Builds section on the left. 
After the test is finished, you can view the results. 
BrowserStack provides test records, all kinds of logs, and other useful information.

🌟 **Now you are ready to run your automated tests securely through BrowserStack!** 🚀

