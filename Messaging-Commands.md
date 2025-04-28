# 📬 Messaging Services Commands

> Testlum supports direct interaction with messaging services such as **SendGrid**, **SES**, **SMTP**, and **Twilio**.  
> You can send emails, SMS, or perform messaging actions as part of your automated scenarios.

> Each service has a dedicated command with simple, intuitive parameters for configuration and usage.

## Supported Messaging Services

- 📧 [SendGrid](#sendgrid)
- ✉️ [SES (Simple Email Service)](#-ses-simple-email-service-command)
- 📤 [SMTP](#-smtp-command)
- 📞 [Twilio](#-twilio-command)

<details>
<summary>SendGrid</summary>

[//]: # (TODO: add sendgrid)

</details>

<details>
<summary>SES</summary>

# ✉️ SES (Simple Email Service) Command

## 🛠️ Overview

> **Description:**  
> The `<ses>` command allows you to send emails using **Amazon SES (Simple Email Service)** in your Testlum scenarios. It supports sending both **HTML** and **plain-text** email content to one or more recipients.

### ⚙️ Command: `<ses>`

This tag is used to send an email using SES.

### ⚙️ Parameters
### ⚙️ Parameters

| **Parameter** |   **Type**   | **Required** |                           **Description**                            |
|:-------------:|:------------:|:------------:|:--------------------------------------------------------------------:|
|   `comment`   |    String    |      ✅       |           Description of the email action being performed.           |
|    `alias`    |    String    |      ✅       | Unique alias for the SES connection configured in `integration.xml`. |
| `destination` |    String    |      ✅       |                 Recipient email(s) for the message.                  |
|   `source`    |    String    |      ✅       |               Sender's verified email address in SES.                |
|   `message`   |    Object    |      ✅       |     Contains the email body (`html`, `text`) and the `subject`.      |
|    `body`     |    Object    |      ✅       | The body content, which can include both `html` and `text` formats.  |
|    `html`     |    String    |      ❌       |                   HTML body content for the email.                   |
|    `text`     |    String    |      ❌       |                  Plain-text content for the email.                   |
|   `subject`   |    String    |      ✅       |                      Subject line of the email.                      |
|  `condition`  |   Boolean    |      ❌       |  Optional condition to determine when this test step will execute.   |
|  `threshold`  | Integer (ms) |      ❌       |         Optional time limit for execution (in milliseconds).         |

### 🧪 Example Usage

> ```xml
> <ses comment="Sending a message to the email" alias="ALIAS">
>     <destination>example@gmail.com</destination>
>     <source>examplehello@gmail.com</source>
>     <message>
>         <body>
>             <html>Amazon SES test</html>
>             <text>Hello World</text>
>         </body>
>         <subject>TITLE</subject>
>     </message>
> </ses>
> ```

> ✅ **Tips:**
> - Use `destination` to specify multiple recipients by separating emails with commas.
> - Ensure `source` is a verified SES email address.
> - Always validate the `subject`, `html`, and `text` content to ensure proper email delivery formatting.

</details>

<details>
<summary>SMTP</summary>

# 📤 SMTP Command

## 🛠️ Overview

> **Description:**  
> The `<smtp>` command sends an email via **SMTP** protocol in your Testlum scenarios.

### ⚙️ Command: `<smtp>`

This tag is responsible for sending SMTP emails with specified parameters.

### ⚙️ Parameters

|  **Parameter**   |   **Type**   | **Required** |                            **Description**                            |
|:----------------:|:------------:|:------------:|:---------------------------------------------------------------------:|
|     `alias`      |    String    |      ✅       | Unique alias for the SMTP connection configured in `integration.xml`. |
|    `comment`     |    String    |      ✅       |           Description of the email action being performed.            |
| `recipientEmail` |    String    |      ✅       |                     The recipient email address.                      |
|    `subject`     |    String    |      ✅       |                         Subject of the email.                         |
|      `text`      |    String    |      ✅       |                         Content of the email.                         |
|   `condition`    |   Boolean    |      ❌       | Optional condition to determine when this test step will be executed. |
|   `threshold`    | Integer (ms) |      ❌       |             Maximum allowed execution time for this step.             |

### 🧪 Example Usage

> ```xml
> <smtp comment="Testing smtp work" alias="ALIAS" recipientEmail="testlum.test@gmail.com">
>     <subject>Test subject</subject>
>     <text>Test text</text>
> </smtp>
> ```

> ✅ **Tips:**
> - Ensure that the `recipientEmail` is valid.
> - If the `condition` is used, set it for conditional execution of the step.
> - Use `threshold` to define how long the system should wait for the email sending process.

</details>

<details>
<summary>Twilio</summary>

# 📞 Twilio Command

## 🛠️ Overview

> **Description:**  
> The `<twilio>` command allows you to send SMS messages via **Twilio** in your Testlum scenarios.

### ⚙️ Command: `<twilio>`

This tag is responsible for sending text messages through Twilio’s API.

### ⚙️ Parameters

|      **Parameter**       |   **Type**   | **Required** |                            **Description**                             |
|:------------------------:|:------------:|:------------:|:----------------------------------------------------------------------:|
|         `alias`          |    String    |      ✅       |  Unique alias for the Twilio API configuration in `integration.xml`.   |
|        `comment`         |    String    |      ✅       |                 Description of the SMS sending action.                 |
| `destinationPhoneNumber` |    String    |      ✅       | The recipient’s phone number (in E.164 format, e.g., `+380631111111`). |
|        `message`         |    String    |      ✅       |                      Content of the SMS message.                       |
|       `condition`        |   Boolean    |      ❌       |               Optional condition for executing the step.               |
|       `threshold`        | Integer (ms) |      ❌       |     Maximum allowed execution time for the step (in milliseconds).     |

### 🧪 Example Usage

> ```xml
> <twilio comment="Test how Twilio works" alias="ALIAS" destinationPhoneNumber="+380631111111">
>     <message>Testlum!</message>
> </twilio>
> ```

> ✅ **Tips:**
> - Use `destinationPhoneNumber` to specify the phone number for the message (ensure it's in E.164 format).
> - Set the `threshold` for defining the maximum time allowed for sending the message.
> - Use `condition` for conditional execution of the test step.

</details>