# 🌐 API Testing with Testlum

[//]: # (TODO: change this)

> Testlum provides powerful and flexible capabilities for testing various types of APIs, including:
> 
> - 📡 **HTTP APIs** (RESTful services)
> - 🔌 **WebSocket APIs** (real-time communication)
> - 🔷 **GraphQL APIs** (structured query-based APIs)

<details>
<summary>http</summary>

## 🌐 `http`

The `http` command allows you to perform API requests such as `GET`, `POST`, `PUT`, `DELETE`, and more within your test scenarios.

### ⚙️ General Parameters

| **Parameter** |      **Type**      | **Required** | **Default** |                    **Description**                    |
|:-------------:|:------------------:|:------------:|:-----------:|:-----------------------------------------------------:|
|   `comment`   |       String       |      ✅       |      -      |           Description of the HTTP request.            |
|    `alias`    |       String       |      ✅       |      -      |    Unique name from your `integration.xml` setup.     |
|  `condition`  | Boolean Expression |      ❌       |      -      |            Condition to execute this step.            |
|  `threshold`  |    Integer (ms)    |      ❌       |      -      | Max allowed time for execution (failure if exceeded). |

## 🛠️ Inside HTTP Methods

Each HTTP method block (like `<get>`, `<post>`, etc.) may contain the following sections:

### 📍 Endpoint

> ```xml
> <get endpoint="/activity">
> ```
> 
> endpoint - URL path to the specific resource.

### 📩 Response Validation

| Parameter |                  Description                  |
|:---------:|:---------------------------------------------:|
|  `code`   | Expected HTTP response code (e.g., 200, 404). |
|  `file`   |   File with the expected JSON/XML response.   |

> ```xml
> <response code="200" file="expected_1.json"/>
> ```

### 📑 Headers

| Parameter |                 Description                 |
|:---------:|:-------------------------------------------:|
|  `name`   | Name of the header (e.g., `Authorization`). |
|  `data`   |    Header value (e.g., `Bearer token`).     |

> ```xml
> <header name="Authorization" data="Bearer YOUR_TOKEN"/>
> ```

### 📝 Body (for POST, PUT, PATCH)

> - You can pass a request body **from a file** (`request_N.json`)
> - Or **write it raw** inside the scenario.
>
> ```xml
> <body>
>     <raw>
>         {
>             "username": "admin",
>             "password": "password123"
>         }
>     </raw>
> </body>
> ```
> 
> or
> 
> ```xml
> <body>
>     <from file="request_1.json"/>
> </body>
> ```

### 🧩 Parameters (Query / Path)

| Parameter |           Description            |
|:---------:|:--------------------------------:|
|  `name`   | Parameter name (e.g., `userId`). |
|  `data`   | Parameter value (e.g., `12345`). |

```xml
<param name="userId" data="12345"/>
```

---

### 📤 Multipart (for file uploads)

|   Parameter   |          Description           |
|:-------------:|:------------------------------:|
|    `file`     |       Path to the file.        |
|    `name`     |      Form field key name.      |
|  `fileName`   |    File name to upload as.     |
| `contentType` | MIME type (e.g., `image/png`). |

```xml
<multipart file="path/to/image.png" name="profilePic" fileName="profile.png" contentType="image/png"/>
```

### 🧠 Execution Sequence Reminder

> Inside the methods there should be a sequence:
> 1. response
> 2. header
> 3. body/param
> 4. multipart
>
> ✅ This ensures maximum clarity and reliability in request validation!

### 🧪 Real Example

> ```xml
> <http alias="BORED" comment="Get activity by type">
>     <post endpoint="/api/v1/users">
>         <response code="200" file="expected_1.json">
>             <header name="Response-Header" data="value"/>
>         </response>
>         <header name="Content-Type" data="application/json"/>
>         <body>
>             <from file="request_1.json"/>
>         </body>
>     </post>
> </http>
> ```

### YouTube Usage Guide

[![Watch the video](https://img.youtube.com/vi/zqOXVxgTjps/0.jpg)](https://www.youtube.com/watch?v=zqOXVxgTjps)


### Merge test (WEB/API)

Testlum provides you with ability to conduct different types of testing within one scenario. So that you can easily increase efficiency and coverage level of your tests.

Here is an example of merge test scenario with WEB and API test steps within one scenario

[![Watch the video](https://img.youtube.com/vi/mrpf0fnWid0/0.jpg)](https://www.youtube.com/watch?v=mrpf0fnWid0)

</details>