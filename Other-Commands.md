# 🔍 Other Commands

Testlum provides powerful tools for working with **ElasticSearch** and executing **Shell scripts** as part of your testing scenarios.

## Supported Commands

- 🔎 [ElasticSearch](#-elasticsearch-command)
- 💻 [Shell](#-shell-command)

<details>
<summary>ElasticSearch</summary>

# 🔍 `elasticsearch`

The `elasticsearch` command allows you to perform operations on an Elasticsearch cluster, such as `POST`, `GET`, `PUT`, `DELETE`, and `HEAD`, inside your test scenarios.

## ⚙️ General Parameters

| **Parameter** |      **Type**      | **Required** | **Default** |                    **Description**                    |
|:-------------:|:------------------:|:------------:|:-----------:|:-----------------------------------------------------:|
|   `comment`   |       String       |      ✅       |      -      |       Description of the Elasticsearch operation.     |
|    `alias`    |       String       |      ✅       |      -      |    Unique name from your `integration.xml` setup.     |
|  `condition`  | Boolean Expression |      ❌       |      -      |            Condition to execute this step.            |
|  `threshold`  |    Integer (ms)    |      ❌       |      -      | Max allowed time for execution (failure if exceeded). |

## 🛠️ Inside Elasticsearch Methods

Each Elasticsearch method block (`<post>`, `<get>`, `<put>`, `<delete>`, `<head>`) may contain the following sections:

### 📍 Endpoint

> ```xml
> <post endpoint="/news/_doc/1">
> ```

- `endpoint` — API path to the Elasticsearch document or index.

### 📩 Response Validation

| Parameter |                       Description                       |
|:---------:|:-------------------------------------------------------:|
|  `code`   |      Expected HTTP response code (e.g., 200, 201).      |
|  `file`   |    File with expected response data for validation.     |
| `header`  | Name and expected value for response header validation. |

> ```xml
> <response code="201" file="expected_2.json">
>     <header name="content-length" data="152"/>
> </response>
> ```

### 📑 Headers (Request)

| Parameter |               Description                |
|:---------:|:----------------------------------------:|
|  `name`   |   Header name (e.g., `Content-Type`).    |
|  `data`   | Header value (e.g., `application/json`). |

> ```xml
> <header name="Content-Type" data="application/json"/>
> ```

### 📝 Body

You can define a body in several ways depending on the method:

#### 1. From File

> ```xml
> <body>
>   <from file="request_2.json"/>
> </body>
> ```

- Load JSON content from file stored at the same folder with `scenario.xml`.

#### 2. Raw Inline Body

> ```xml
> <body>
>   <raw>
>     {
>       "title": "New Document",
>       "content": "This is a test."
>     }
>   </raw>
> </body>
> ```

- Directly define raw JSON inside the scenario.

#### 3. Body Parameters (`param`)

| Parameter |           Description           |
|:---------:|:-------------------------------:|
|  `name`   | Parameter name (e.g., `title`). |
|  `data`   | Parameter value (e.g., `Test`). |

Useful when constructing simple dynamic request bodies.

#### 4. Multipart Body

|   Parameter   |              Description              |
|:-------------:|:-------------------------------------:|
|    `file`     |           Path to the file.           |
|    `name`     |         Form field key name.          |
|  `fileName`   |        File name to upload as.        |
| `contentType` | MIME type (e.g., `application/json`). |

For uploading files or sending multipart data formats.

## 🧠 Execution Sequence Reminder

> Inside Elasticsearch methods, always follow this sequence:
> 1. response
> 2. header
> 3. body (from, raw, param, multipart)
> 4. param (URL params)

✅ Following this ensures clean and predictable request execution!

## 🧪 Real Example

> ```xml
> <elasticsearch comment="Execute elasticsearch command post" alias="MY_ELASTICSEARCH">
>     <post endpoint="/news/_doc/1">
>         <header name="content-type" data="application/json"/>
>         <response code="201" file="expected_2.json">
>             <header name="content-length" data="152"/>
>         </response>
>         <body>
>             <from file="request_2.json"/>
>         </body>
>     </post>
> </elasticsearch>
> ```

> ## ⏳ Important Note on Timing!
> 
> If you immediately execute a **`get`** request after **`post`**, **`delete`**, or **`put`**,  
> add a small `<wait>` (1–3 seconds) between them to ensure the document becomes available for retrieval.
> 
> ```xml
> <wait comment="Wait for document availability" time="2" unit="seconds"/>
> ```

> 🚀 **Tip:**  
> Use `headers` and `response validation` to make your Elasticsearch queries not only functional but fully testable within Testlum!

</details>

<details>
<summary>Shell</summary>

# 💻 Shell Command

## 📖 Overview

> **Description:**  
> The `<shell>` command is used to execute shell scripts or individual shell commands within your Testlum scenarios. This command interacts with the system's shell (e.g., Bash, Zsh) to run commands or scripts that perform actions directly on the system.

### ⚙️ Command: `<shell>`

The `<shell>` tag allows you to run shell scripts or specific shell commands as part of your Testlum scenario.

### ⚙️ Parameters

| **Parameter**  |   **Type**   | **Required** |                          **Description**                          |
|:--------------:|:------------:|:------------:|:-----------------------------------------------------------------:|
|   `comment`    |    String    |      ✅       |        Description of the shell command or script action.         |
|     `file`     |    String    |      ✅       | Expected file containing results or output for the shell command. |
|  `shellFile`   |    String    |      ✅       |             Name of the shell script file to execute.             |
| `shellCommand` |    String    |      ✅       |           List of individual shell commands to execute.           |
|  `condition`   |   Boolean    |      ❌       |      Condition to determine if this step should be executed.      |
|  `threshold`   | Integer (ms) |      ❌       |         Maximum allowed execution time (in milliseconds).         |

### 🧩 Example Usage — Shell Command

> ```xml
> <shell comment="Execute a shell script" file="expected_1.json">
>     <shellFile>shell-1.sh</shellFile>
>     <shellCommand>echo "Response:"</shellCommand>
>     <shellCommand>echo "$response"</shellCommand>
> </shell>
> ```

> ### ✅ Tips:
> - You can either use **`shellFile`** to run a complete script or **`shellCommand`** for individual commands within the script.
> - Make sure your **shell script** or **commands** are executable by the system's shell.

</details>