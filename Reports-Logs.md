# Reports and Logs in Testlum

<details>
<summary>Logs</summary>

Testlum has informative and easy to read logs.

Each tag has a unique display structure in the logs, due to the individual approach and visualization of tags in the logs.

> Uniqueness of logs:
> 
> * Ease of perception
> * Table structure
> * Step by step analysis of the execution of each step of the scenario
> * Detailed analysis of the execution of each tag
> * Informative output of exceptions
> * Displaying the overall result of passing scenarios

<details>
<summary>WEB Log's Structure</summary>

> An example of tags display:
> 
> `click`
> 
> `wait`
> 
> `input`

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/8g6fmd2o0i4wmlpdoppswk4vuz62fqw4i16sltw24y4d9u7yl309hgbqxpyrspeh.png" alt="Logs"/>

</div>

In these logs, we can see all the specific steps in passing our test scenarios, with a display of the transmitted and used data.

> In the `click` command we see:
>
> `Comment` - a unique parameter for each tag that describes the action of the step.
> `Locator` - passed WEB interaction element, with folder name, and unique element name.
> `Execution time` - a unique value for each tag that prints the execution time of each command.

> In the `wait` command we see:
> 
> `Comment` - a unique parameter for each tag that describes the action of the step.
> `wait time & unit` - a time for which the scenario pauses the passage of the scenario to perform a certain function that requires a wait.
> `Execution time` - a unique value for each tag that prints the execution time of each command.

> In the `input` command we see:
> 
> `Comment` - a unique parameter for each tag that describes the action of the step.
> `Locator` - passed WEB interaction element, with folder name, and unique element name.
> `Value` - output of the passed value.
> `Execution time` - a unique value for each tag that prints the execution time of each command.

This structure allows you to quickly find errors in the test scenarios, and see the display of high-quality logs.
    
</details>

<details>
<summary>HTTP Log's Structure</summary>

> An example of displaying a `http` request:

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/50clyy92b32rf1f7jwtogz5oedk4y3uus45tk5goftmtci7ezfglyb926321eueg.png" alt="Logs"/>

</div>

> In the `http` command we see:
> 
> `Comment` - a unique parameter for each tag that describes the action of the step.
> `Alias` - the unique name of the API we are interacting with.
> `Method` - display of the http method used.
> `Endpoint` - used endpoint.
> `Body` - display of the transmitted request body.
> `Status` code - API response code.
> `Execution time` - a unique value for each tag that prints the execution time of each command.

</details>

<details>
<summary>DB Log's Structure</summary>

> An example of displaying a `postgres` request:

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/equvikfk8zjqzah3hg427l2eg9uqkrvi1mqbzxt0m094qyln5o4xbzu1e46x8cgg.png" alt="Logs"/>

</div>

> In the `postgres` command we see:
> 
> `Comment` - a unique parameter for each tag that describes the action of the step.
> `Alias` - unique alias of the database we are interacting with.
> `Query` - database queries.
> `Execution time` - a unique value for each tag that prints the execution time of each command.

</details>

</details>

<details>
<summary>Reports</summary>

### System Stability Monitoring
> Reports Features
> - Convenient dashboard with graphs of the results of passing test scenarios
> - Using the Reporting Tool locally and on the server
> - Step-by-step analysis of each step of the test script
> - Full stacktrace of each step
> - Access to view screenshots of each step
> - Availability for the entire development team


### Dive Deeper

<details>
<summary>Using the Reporting Tool locally and on the server</summary>

> Testlum gives you the ability to view the passing statistics of your test scenarios:
> - Locally
> - On the server

> To set up Reporting Tool configurations:
> - Configure `report` section in `global-config.xml`
>
> ```xml
> <report>
>         <extentReports projectName="mega-test-app" onlyFailedScenarios="false">
>             <htmlReportGenerator enabled="true"/>
>             <klovServerReportGenerator enabled="false">
>                 <mongoDB host="localhost" port="27016"/>
>                 <klovServer url="http://localhost:1010"/>
>             </klovServerReportGenerator>
>         </extentReports>
> </report>
> ```

|            **Tag**            | **Attribute(s)** | **Required** |       **Default**       |                           **Description**                           |
|:-----------------------------:|:----------------:|:------------:|:-----------------------:|:-------------------------------------------------------------------:|
|       `<extentReports>`       |  `projectName`   |     true     |            -            |                  Indicating a name of the project                   |
|    `<htmlReportGenerator>`    |    `enabled`     |     true     |            -            |  Turning on/Turning off the local HTML report (`true` \| `false`)   |
| `<klovServerReportGenerator>` |    `enabled`     |     true     |            -            | Turning on/Turning off the report on the server (`true` \| `false`) |
|          `<mongoDB>`          |  `host`, `port`  |     true     |  `localhost`, `27017`   |   Passing your host and port to generate the report on the server   |
|        `<klovServer>`         |      `url`       |     true     | `http://localhost:1010` |              Indicating URL of the server for reports               |

</details>

<details>
<summary>Local report generation</summary>

> 1. To run a local html report, make sure that `<htmlReportGenerator enable="true"/>`.
> 2. Run your test scenarios.
> 3. Open the report folder.
> 4. Open the generated report in the suggested browser:

Reports dashboard:

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/2gr1wjkgqap1ptzbsbfvf5j49td85px1j5eq8unspplxros1a6asja3504hgafwa.png" alt="Logs"/>

</div>

> The report dashboard contains all the necessary information about the tests passed
> 
> - Number of running tests
> - Time and launch date
> - Test results
> - Number of passed/failed steps
> - Log events
> - Timeline
> - Tags
> - Detailed report Exception
> - Exceptions on each step of the test scenario

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/4zaioc32elgvw8l46kvfi95iek7pa4fwkabiwz73ysujddc0jkiqiyrayo20v7he.png" alt="Logs"/>

</div>

> - Ability to view every step of the test scenario
> - Opening the screenshots of each WEB step

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/0jj4xazax488snkoxi0r9pbh4fn6ifbizz2ybuduo6gendeu7ujdkazdgwsxqkg6.png" alt="Logs"/>

</div>

</details>

<details>
<summary>Report generation on the server</summary>

> To generate a report on the server, you must have a 'docker-compose-report.file' created and configured.
> ```dockerfile
> version: "3.4"
> services:
>   mongodb:
>     image: mongo:5.0.9
>     container_name: mongo_klov
>     ports:
>       - 27017:27017
> 
>   klov:
>     image: anshooarora/klov:1.0.1
>     container_name: klov
>     environment:
>       - SPRING_DATA_MONGODB_URI=mongodb://mongodb:27017
>     ports:
>       - 1010:80
>     depends_on:
>       - mongodb
> ```

>Running a report
> 1. To run a report on the server, make sure that `<klovServerReportGenerator enable="true">`.
> 2. Run your docker-compose-report.file.
> 3. Go to the specified host in global.config.file - inside the tag `<klovServer url="http://localhost:1010"/>`.
> 4. Run the test scenarios.

Dashboard Server Report:
<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/gzdjxkft85scniw7bce53rq6saz47pstsw8bg48svtmvjnjr89keon98fadqeghi.png" alt="Logs"/>

</div>

> The dashboard page contains information about:
> - Total number of runs
> - Result of the last run
> - Number of tests passed
> - Number of failed tests
> - A general overview of your runs in the form of a graph
> - Performance graph
> - Ability to sort all runs
> - Ability to search for a specific test scenario
> - Displaying all the runs:

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/xqg00fypxctpxnn82dm7cflor3x8xpywy225ecqilr2stbxwaksnjc5vhtyaz9bh.png" alt="Logs"/>

</div>

> - Ability to view every step of the test scenario

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/24s5bu7zhxk9hw3d859t0zji3fun3eqsjh3l2qeh494sf432qtn4qqf3o8e6agay.png" alt="Logs"/>

</div>

> - Detailed display using 'Comparison' functionality

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/ro7ni21jotlooehf814tj57kdu4w4j5fvupjog4un2lke49zwdd3n2nn6017nmio.png" alt="Logs"/>

</div>

> - Ability to view all the screenshots of each WEB step

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/q5pccrwnu61cxnbzijrmiiu4nooncnrjkl8l273y4qjx9i83rppwtfedvqj7t7yf.png" alt="Logs"/>

</div>

> - Full stackTrace

<div align="center">

<img src="https://uploads.developerhub.io/prod/N9E3/th5lis5znkt2pgu327sgbsu1c6dzqi4pwtcw3pw6a1te4ljkwz2ljb9aq4h6j7gp.png" alt="Logs"/>

</div>

</details>

<details>
<summary>TestRail Integration</summary>

TestRail integration allows you to synchronize test execution results with a TestRail project. Once configured, execution results can be automatically sent to TestRail after each test run, scenarios can be mapped to TestRail test cases, and test coverage can be tracked.

### How to Connect TestRail

#### Prerequisites

Before configuring the integration, ensure that:

- You have access to a TestRail instance.
- You have a TestRail username or email address and API key.
- You know the URL of your TestRail instance and the ID of the target project.
- The TestRail API is enabled.

#### Enable the API in TestRail

To allow communication with TestRail through the API:

1. Log in to TestRail using an account with access to the administrative settings.
2. Navigate to Admin → Site Settings → API.
3. Enable the Enable API checkbox.
4. Click Save settings to apply the changes.

The API must be enabled before connecting TestRail.
![Enable TestRail API](images/testRailEnableAPI.png)

#### Generate an API Key

To authenticate with TestRail, you need an API key associated with your TestRail account.

1. Log in to TestRail.
2. Click your username in the top-right corner and select My Settings → API Keys tab.
3. Click Add API Key and enter a name for the key.
4. Click Generate API Key.
5. Copy the generated API key and store it securely. TestRail displays the key only once.
6. Click Add Key, then Save Settings to save the configuration.

![Generate TestRail API Key](images/testRailAddAPIkey.png)

### Configuration

TestRail integration can be configured:

Through `global-config.xml`: Configure the integration manually under `report → extentReports → testRailReports`. The parameters used in the XML configuration are described in the tables below.

Example configuration in `global-config.xml`:

```xml
<report>
    <extentReports onlyFailedScenarios="false"
                   projectName="Project">
        <htmlReportGenerator enabled="true"/>
        <klovServerReportGenerator enabled="false">
            <mongoDB host="localhost" port="27017"/>
            <klovServer url="http://localhost:80"/>
        </klovServerReportGenerator>
        <testRailReports addScreenshotForFailure="true"
                         enabled="true">
            <username>YOUR_USERNAME</username>
            <apiKey>YOUR_API_KEY</apiKey>
            <url>YOUR_URL</url>
            <projectId>1</projectId>
            <caseMatchKey>custom_case_YOUR_KEY</caseMatchKey>
            <defaultRunName>YOUR_RUN_NAME</defaultRunName>
            <defaultRunDescription>YOUR_RUN_DESCRIPTION</defaultRunDescription>
        </testRailReports>
    </extentReports>
</report>
```

### Connection Settings

| **Parameter** | **Type** | **Required** |                                                                              **Description**                                                                               |
|:-:|:-:|:-:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `enabled` | Boolean | ✅ |                                                               Enables or disables the TestRail integration.                                                                |
| `username` | String | ✅ |                                               The username or email address used to authenticate with the TestRail account.                                                |
| `apiKey` | String | ✅ |                                                 The API key associated with the TestRail account, used for authentication.                                                 |
| `url` | String | ✅ | The base API URL of your TestRail instance, in the format `https://<instance>.testrail.io/index.php?/api/v2/`. Replace `<instance>` with your TestRail instance subdomain. |
| `projectId` | Positive integer | ✅ |                                                  The ID of the TestRail project to which test results will be associated.                                                  |

### Advanced Settings

| **Parameter** | **Type** | **Required** |                                                     **Description**                                                      |
|:-:|:-:|:-:|:------------------------------------------------------------------------------------------------------------------------:|
| `caseMatchKey` | String | ❌ | The custom field key used to match scenarios with TestRail test cases. The value must include the `custom_case_` prefix. |
| `defaultRunName` | String | ❌ |                               The default name assigned to a test run created in TestRail.                               |
| `defaultRunDescription` | String | ❌ |                           The default description assigned to a test run created in TestRail.                            |
| `addScreenshotForFailure` | Boolean | ❌ |          Specifies whether screenshots are attached when test execution fails. Defaults to `false` if omitted.           |

**Note:** 
1) Optional string parameters must not be empty when provided.
2) To use the **Add Screenshots on Failure** option, make sure that **Take screenshots** is also enabled in the `ui.xml` file. If **Take screenshots** is disabled, screenshots will not be sent to the corresponding test case in TestRail, even if **Add Screenshots on Failure** is enabled.

### Case Match Key Format

The `caseMatchKey` parameter identifies the custom field used to match scenarios with TestRail test cases.

The value must include the `custom_case_` prefix followed by the corresponding custom field key in TestRail. For example, if the custom field key in TestRail is `automation`, enter: `custom_case_automation`

![TestRail Case Match Key](images/testRailCaseMatchKeyFormat.png)

Use the key corresponding to the custom field configured in your TestRail instance.

**Note:** The `custom_case_` prefix is currently required by the integration. This requirement may change if TestRail updates its custom field naming conventions.

### TestRail Integration: Scenario Configuration

#### Preconditions: Check the TestRail Connection

Before configuring a scenario, verify that the TestRail integration is enabled in the `global-config.xml`.

Locate the testRailReports element and check that the enabled attribute is set to true and the required connection parameters are configured.

Example configuration in `global-config.xml`:
```xml
<testRailReports enabled="true">
  <username>YOUR_USERNAME</username>
  <apiKey>YOUR_API_KEY</apiKey>
  <url>YOUR_URL</url>
  <projectId>1</projectId>
</testRailReports>
```

### Enable TestRail Integration for the Scenario

To enable TestRail integration for a scenario, add the following parameter to the scenario.xml overview section:  `<testRail enabled="true"/>`

Example in `scenario.xml`:

 ```xml 
<overview>
  <description>Web automation test</description>
  <name>web</name>
  <testRail enabled="true"/>
</overview>                                               
```

### Link the Scenario to a Test Case in TestRail

You can link a scenario to a TestRail test case using one of the following parameters:

- Case ID -  the ID of an existing test case in TestRail.
- Case Match Key Value - a custom key value used to match the scenario with the corresponding test case in TestRail.

##### Option 1. Using Case ID

Use this option when you know the ID of the test case you want to link to the scenario.

- Enter the testCaseId attribute to the ID of the required TestRail test case in the `scenario.xml`
  
_Important:_ The test case must already exist in TestRail.

Example in `scenario.xml`:

```xml
<overview>
  <description>Web automation test</description>
  <name>web</name>
  <testRail enabled="true" testCaseId="4"/>
</overview>
``` 
##### Option 2: Using Case Match Key Value

Use this option to match a scenario with a test case using a custom field in TestRail.

1. Create a custom field in TestRail and assign a value to it for the corresponding test case.

![TestRail Custom Field Match Key.png](images/testRailCustomFieldMatchKey.png)

2. Configure the caseMatchKey element in `global-config.xml` to use the system name of the custom field in TestRail, including the `custom_case_ prefix`.

```xml 
<testRailReports enabled="true">
   <username>YOUR_USERNAME</username>
   <apiKey>YOUR_API_KEY</apiKey>
   <url>YOUR_URL</url>
   <projectId>1</projectId>
   <caseMatchKey>custom_case_YOUR_KEY</caseMatchKey>
</testRailReports>
``` 

3. Set the caseMatchKeyValue attribute in the `scenario.xml` file to the same value stored in the custom field of the corresponding TestRail test case.

Example in `scenario.xml`:
```xml 
<overview>
  <description>Web automation test</description>
  <name>Web</name>
  <testRail caseMatchKeyValue="your_match_key_value" 
            enabled="true"/>
</overview>
```
**Note:** Make sure the configured field name and the key value match the TestRail configuration.

### Configure the Run ID
The testRailRunId attribute specifies which TestRail test run will receive the scenario execution results.

You can configure it in one of two ways:

##### Option 1: Use an Existing Test Run
Set the testRailRunId attribute in scenario.xml to the ID of an existing TestRail test run. The scenario execution results will be added to that run.

Example in `scenario.xml`:
```xml
<overview>
  <description>Web automation test</description>
  <name>Web</name>
  <testRail enabled="true" testRailRunId="20"/>
</overview>
```

##### Option 2: Create a New Test Run Automatically

To create a new test run automatically, omit the testRailRunId attribute. When the scenario is executed, a new test run will be created in TestRail, and the execution results will be added to it.

Example in `scenario.xml`:
```xml
<overview>
  <description>Web automation test</description>
  <name>Web</name>
  <testRail enabled="true"/>
</overview>
```

**Note:** The `testRailRunId` attribute is optional. If omitted, a new test run is automatically created in TestRail.

### Example of the Final Configuration
Before executing the scenario, the scenario.xml configuration should look like this:
```xml
<overview>
    <description>Web automation test</description>
    <name>web</name>
    <testRail enabled="true"
        testCaseId="4"
        testRailRunId="20"/>
</overview>
```
**Note:** Ensure that the configuration reflects your intended TestRail test case and test run.

### Run the Scenario and Check the Results

1. Make sure all required integration settings are configured.
2. Run the scenario.
3. Check the scenario execution logs. The logs show information about the test case matched using Case ID or Case Match Key Value, as well as the test run in TestRail.
4. After the scenario execution is complete, open the corresponding test run in TestRail and check that the test results have been added.

INFO | TestRail connection and authentication validated successfully
```text
┌────────────────────────────────────────────────────────────┐
│                      TestRail results                      │
├────────┬────┬───┬──────────────────────────────────────────┤
│Scenario│Case│Run│                  Result                  │
├────────┼────┼───┼──────────────────────────────────────────┤
│  Web   │ 4  │20 │                  Passed                  │
├────────┴────┴───┴──────────────────────────────────────────┤
│         1 result(s) sent, 0 screenshot(s) attached         │
└────────────────────────────────────────────────────────────┘
```

**Note:** If the results do not appear in TestRail, check the execution logs and make sure the integration settings are correct.

### TestRail Scenario Configuration
  
|     **Parameter**      |      **Type**      | **Required** |                                                                                                                                                                                                                                                        **Description**                                                                                                                                                                                                                                                        | 
|:-------------------:|:--------------:|:-:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|      `enabled`      |    Boolean     | ✅ |                                                                                                                                                                                                                                 Enables or disables TestRail integration for the scenario.                                                                                                                                                                                                                                 |
|    `testCaseId`     |     String     | Conditional |                                                                                                                                                                                                                                       Specifies one or more TestRail test case IDs.                                                                                                                                                                                                                                        |
|   `testRailRunId`   |     String     | ❌ |                                                                                                                                                                                                       Specifies the ID of an existing TestRail test run. If not specified, a new test run is created automatically.                                                                                                                                                                                                        |
| `caseMatchKeyValue` | NonEmptyString | Conditional | Defines the value used to match a scenario with a test case in TestRail. To use this attribute, create a custom field for test cases in TestRail settings and assign values to the required test cases.In Global Config /TestRail Integration Panel→ Advanced Settings, specify the system name of this field with the ‘custom_case_’ prefix. Then, set a unique value for the ‘caseMatchKeyValue’ attribute in the scenario. This value must match the value in the custom field of the corresponding TestRail test case. |
   
**Note:** Exactly one of testCaseId or caseMatchKeyValue must be specified. Both attributes cannot be used at the same time, and neither can be omitted.
</details>

</details>