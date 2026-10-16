# CI/CD

In simple words, CI / CD (Continuous Integration, Continuous Delivery - continuous integration and delivery) is a technology for automating testing and delivering new modules of a project under development to interested parties (developers, analysts, quality engineers, end users, etc.).

Testlum easily integrates with software development and testing tools that use the CI / CD method. Namely with tools such as:

1. VCS (Git, Bitbucket, etc.)
   - The environment allows you to manage project repositories, document the functionality and results of improvements and tests, as well as track errors, and work with the CI / CD pipeline.
2. Docker
   - Automatic project deployment system. It supports containerization and allows you to pack the project along with all the environment and dependencies into a container.
3. Jenkins (or any CI/CD tool)
   - Customize CI/CD processes for specific product development requirements.

<div align="center">
    <img src="https://uploads.developerhub.io/prod/N9E3/rlqfpmsjejk8zogc7hg7tiwii9ipo639avb3frhm4bcncky93a078jyxvrz3s801.png" alt="AWS" width="1000"/>
</div>

All together it will allow us to ensure the promptness of the output of new product functionality (working with customer requests). As a rule, it is a matter of days or weeks. At the same time, with the classical approach to developing a client’s software, this could take a year. In addition, the development team receives a pool of code alternatives, which optimizes the cost of resources for solving the problem (by automating the initial testing of the functionality). Parallel testing of the functional blocks of the future system enhances the quality of the product. Bottlenecks and critical moments are captured and processed early in the cycle.

With the help of Testlum and CI / CD development, the Product Owner takes full control of the entire phase of development and testing of his product. This allows the testing team to improve software quality, run continuous regression testing, and monitor software quality in real-time with the ability to run parallel tests. Moreover, it will allow developers to monitor the cleanliness of the written code by running their branches on builds. Thus, we conclude that it becomes even easier to develop the perfect software.

> Logs in Jenkins have become more pleasant to read by customizing logs in Testlum

<div align="center">
    <img src="https://uploads.developerhub.io/prod/N9E3/fu7jh6sm5aagdtwr3qmjsgym5kaj7mobo9dzdgjofz4g9hbdbbcm21t56sv3ffe0.png" alt="AWS" width="1000"/>
</div>

### Exit codes
Testlum's exit code tells your CI/CD tool whether the run passed. Any code other than `0` marks the build step as failed.

| Exit code | Status                | Description                                                                                                             | Typical action in pipeline                                   |
|:---------:|-----------------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
|    `0`    | Tests passed          | Every scenario that ran passed.                                                                                         | Continue the pipeline                                        |
|    `1`    | Tests failed          | At least one scenario failed or was aborted, or the test launcher reported an error.                                    | Fail the build, check the report                             |
|    `2`    | No tests found        | No scenarios were found at the given path (`-p`) or scope (`-s`).                                                       | Check the test resources path / scenario scope               |
|    `3`    | Invalid configuration | Missing required arguments, the config file or resources were not found, or the application failed to start.            | Check the program arguments and the config file              |
|    `4`    | Tests failed to load  | Some scenarios should have run but couldn't be loaded (e.g. a parse error, or an integration turned off in the config). | Fix the broken scenarios or turn on the integration they use |

Example of handling the exit code in a shell step:
```shell
java -jar testlum-{version}.jar -c=global-config.xml -p=/path/to/test-resources
EXIT_CODE=$?
case $EXIT_CODE in
  0) echo "Tests passed" ;;
  1) echo "Tests failed" ;;
  2) echo "No tests found" ;;
  3) echo "Invalid configuration" ;;
  4) echo "Some tests failed to load" ;;
esac
exit $EXIT_CODE
```
