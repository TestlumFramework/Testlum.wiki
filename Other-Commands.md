# 🔍 Other Commands

Testlum provides powerful tools for working with **ElasticSearch** and executing **Shell scripts** as part of your testing scenarios.

## Supported Commands

- 🔎 [ElasticSearch](#-elasticsearch-command)
- 💻 [Shell](#-shell-command)

<details>
<summary>ElasticSearch</summary>

[//]: # (TODO: change elastic as http and sendgrid)

# 🔍 ElasticSearch Command

## 📖 Overview

> **Description:**  
> **Elasticsearch** is an open-source, distributed search and analytics engine based on Apache Lucene. It is designed to handle large data volumes and provides real-time search and analysis capabilities. Elasticsearch is widely used in applications requiring fast and accurate search functionalities.

### ⚙️ Command: `<elasticsearch>`

The `<elasticsearch>` command is used to send Elasticsearch queries and handle responses in your Testlum scenarios.

### ⚙️ Parameters

| **Parameter** |                **Type**                | **Required** |                           **Description**                            |
|:-------------:|:--------------------------------------:|:------------:|:--------------------------------------------------------------------:|
|   `comment`   |                 String                 |      ✅       |            Description of the Elasticsearch query action.            |
|    `alias`    |                 String                 |      ✅       | Unique alias for the Elasticsearch integration in `integration.xml`. |
|   `method`    | `post`, `get`, `put`, `delete`, `head` |      ✅       |               Specifies the HTTP method for the query.               |
|  `endpoint`   |                 String                 |      ✅       |              The endpoint for your Elasticsearch query.              |
|  `condition`  |                Boolean                 |      ❌       |           Optional condition for executing the test step.            |
|  `threshold`  |              Integer (ms)              |      ❌       |   Maximum allowed execution time for this step (in milliseconds).    |

### 🧩 `method` Parameters

| **Parameter** | **Required** |                               **Description**                                |
|:-------------:|:------------:|:----------------------------------------------------------------------------:|
|  `response`   |      ✅       |   Expected response for the query. Contains: `code`, `file`, and `header`.   |
|   `header`    |      ❌       |        Optional headers for the query, defined by `name` and `data`.         |
|    `param`    |      ❌       |       Optional parameters for the query, defined by `name` and `data`.       |
|    `body`     |      ❌       | Request body, with options like `raw`, `from file`, `param`, or `multipart`. |

### 🧩 Example Usage — Elasticsearch Command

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

### 🧩 Wait Between Requests

> It is recommended to add a `<wait>` command between requests when performing actions like `POST`, `DELETE`, or `PUT` to allow Elasticsearch sufficient time to process the request and make the document available.

> ```xml
> <wait comment="Wait 1 second to ensure document is available" time="1000"/>
> ```

> ### ✅ Tips:
> - **Use `wait`** between Elasticsearch requests to ensure documents are available after actions like `POST`, `PUT`, or `DELETE`.
> - **Check response status** to validate that the request was successful (e.g., `code="201"` for successful creation).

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