# Testlum Advantages

An accessible and functionally unlimited framework for developing automated tests, which is easily integrated with CI/CD development tools, and can test WEB / REST - API within one test scenario with the ability to interact with multiple databases and API.

We are developing a product that will fully cover your needs, working with projects of any complexity. It is no secret that high-quality software is a product, which has a complete testing coverage. Our test framework for end2end testing will bring you a bit closer to developing a perfect software.

### Languages and Tools:
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="AWS" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="50"/>
<img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JS" width="50"/>
<img src="https://www.vectorlogo.zone/logos/jenkins/jenkins-icon.svg" alt="jenkins" width="50"/>
<img src="https://www.vectorlogo.zone/logos/apache_kafka/apache_kafka-icon.svg" alt="Kafka" width="50"/>
<img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="kubernetes" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="mysql" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/oracle/oracle-original.svg" alt="oracle" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="postgresql" width="50"/>
<img src="https://www.vectorlogo.zone/logos/rabbitmq/rabbitmq-icon.svg" alt="RabbitMQ" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="Redis" width="50"/>
<img src="https://raw.githubusercontent.com/detain/svg-logos/780f25886640cef088af994181646db2f6b1a3f8/svg/selenium-logo.svg" alt="Selenium" width="50"/>
<img src="https://www.vectorlogo.zone/logos/springio/springio-icon.svg" alt="Spring" width="50"/>


<div align="center">

[![Watch the video](https://img.youtube.com/vi/VOTWJJxHwPg/0.jpg)](https://www.youtube.com/watch?v=VOTWJJxHwPg)

</div>


### Simple test structure
The test scenario has a very clean and readable look due to the structure of commands and XML. By looking at this test scenario, any member of your team will be able to figure out what this scenario is testing, and what methods and data are used for this. Because each command that is used in Testlum has a mandatory 'comment' field, which allows you to quickly understand what is happening.

```xml
<click comment="Click on Registration Button" locatorId="mainPage.registrationButton"/>

<input comment="Input email" locatorId="registrationPage.email" value="my.email@email.com"/>

<input comment="Input Password" locatorId="registrationPage.password" value="myPassword!@#1"/>

<click comment="Click on finish registration button" locatorId="registrationPage.confirm"/>

<assert comment="Asserting that user was redirected to profile page">
    <title comment="assert title">
        <content>Profile</content>
    </title>
</assert>
```
➡️ **[Test UI Builder](./Test-UI-Builder)** – We've created special UI builder for tests creation to simplify everything even more.

Test scenarios are living test cases.

New members of your team will not need to spend a lot of time sorting through a large amount of test documentation, they will simply open the project in Testlum and personally will be able to apply the test case they see in practice.

### Flexibility
One of the key differences from competitive products is that the Testlum tool supports connecting modules as dependencies - if there is any special one, it will not be a problem to add it and use it in the future. We have an individual approach to the client, and we will be happy to develop any feature for you that only you will have.

As we can see, by using our tool you will not be limited only to the functionality that is available in the box.

### Full test coverage
Due to the possibilities and integrations that are available in Testlum, the team that has mastered this tool will be able to cover all the functionality of the project with tests without any problems.

Developers have the ability to create Unit tests (tests allowing to check the correctness of individual modules of the source code of the program, and check the performance of the written code).

After that, QA-specialists can start writing integration tests that check the interaction of system modules with each other. All together, it will move into the stage of regression testing, where all the above actions will be repeated until the successful completion of software development with regular regression tests.

This approach will ensure high-test coverage of your product.