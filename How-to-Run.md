# Options for installing and running Testlum

> Please note that you need to input your values for the filenames and the absolute path.

Example of test resources can be found also in details of last [release](https://github.com/TestlumFramework/Testlum/releases) (**RESOURCES_EXAMPLE.zip**).

### Run from sources
1. Clone the repository to your local machine.
2. Open project in your favourite IDE.
3. Setup required program arguments -c={config-file-name}.xml -p=path/to/test-resources.
4. Launch main java class - ```com.knubisoft.testlum.starter.TESTLUMStarter```.


### Run from CLI
You can download .jar file of Testlum from our [releases](https://github.com/TestlumFramework/Testlum/releases).

And then simply execute following command in CLI.
```shell
  java -jar testlum-{version}.jar -c={config-file-name}.xml -p=path/to/test-resources
```

### Run in your java project
1. Add our official maven dependency.
```xml
<repositories>
    <repository>
        <id>testlum</id>
        <name>Testlum Releases</name>
        <url>https://mvnrepository.knubisoft.com/artifactory/testlum</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
      <groupId>com.testlum</groupId>
      <artifactId>tesltum-engine</artifactId>
      <version>1.0.0</version>
    </dependency>
</dependencies>
```
2. And use our starter.
```java
public static void main(String[] args) {
    TESTLUMStarter.main(new String[]{"-c={config-file-name}", "-p=/path-to-resources"});
}
```

### Run using docker
After cloning repository to your local machine:
- navigate to root project folder
- build image from **Dockerfile**

```shell
  docker build -t testlum:1.0 .
```

- execute **run-docker-local** bash script by passing test resources location

```shell 
  sh run-docker-local imageName configFileName testResourcesPath
  sh run-docker-local testlum:1.0 global-config.xml ~/Users/user/test-resources 
```

Or you can use our official docker image from [Docker Hub](https://hub.docker.com/r/testlum/testlum).

```shell
  docker pull testlum/testlum
```

### Run via Testlum IDE
1. You need to create an account on the Testlum website https://testlum.com/sign-up.
2. Download a necessary build for your OS from https://testlum.com/account/builds.

<div align="center">
    <img src="https://uploads.developerhub.io/prod/N9E3/akrq0euw0ovg2iqx9yz46gc0431h9o0ovteg5eto5d8rkfly04yw584so887ztr1.png" alt="AWS" width="1000"/>
</div>

3. Open the downloaded Testlum on the laptop (if necessary, give access in System Settings to open an app that was downloaded not from the official app store).
4. Login with your credentials from the Testlum website.
5. Create a new project (it’s recommended to use JDK 11+). If you want to have an example of the scenario, mark the checkbox "Add sample code". It includes an example of test resources containing the required folder structure, a configuration file with minimal settings, a few simple test scenarios, and other needed data (e.g., db patches, web element locators, etc.).

<div align="center">
    <img src="https://uploads.developerhub.io/prod/N9E3/zsdonjbf4laps4ov31ckb761535m7f838tinovg8lp3yfoi63allsjuygkam5513.png" alt="AWS" width="1000"/>
</div>

6. That’s all. Now you can create and run the first test scenarios by clicking the Run button:

<div align="center">
    <img src="https://uploads.developerhub.io/prod/N9E3/r4xcggpnl0nlb7lfxe57k8z8s4cixas7d4qcv8abwwf9r6ofu28jk5c2tdn5j4a1.png" alt="AWS" width="1000"/>
</div>