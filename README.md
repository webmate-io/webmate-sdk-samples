# webmate Java SDK Samples <img src="https://avatars.githubusercontent.com/u/13346605" alt="webmate logo" width="28"/>

This repository contains examples of how to use the [webmate Java SDK](https://github.com/webmate-io/webmate-sdk-java).

## Usage

Use a webmate API key and a project UUID. Pass them as JVM system properties
in your IDE's test run configuration, or pass them to Maven when running an
individual sample.

```bash
mvn -q -Dtest=QueryDeployablesTest \
  -Dwm_sdk_sample_apikey="$WEBMATE_API_TOKEN" \
  -Dwm_sdk_sample_projectId="$WEBMATE_PROJECT_ID" test
```

Set `WEBMATE_API_TOKEN` and `WEBMATE_PROJECT_ID` in your shell before running
the command. For an on-premises installation, set the JVM properties
`wm_sdk_sample_api` and `wm_sdk_sample_selenium` to your API and Selenium
endpoints. The SaaS defaults are in [MyCredentials.java](src/test/java/examples/MyCredentials.java).

## Samples

<table>
    <tr>
        <th>Test</th>
        <th>Frameworks</th>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/AppiumTestWithUpload.java">AppiumTestWithUpload</a>
        </td>
        <td>Appium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/DeployDeviceWithRequirements.java">DeployDeviceWithRequirements</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/UrlBasedLayoutComparisonTest.java">UrlBasedLayoutComparisonTest</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/DeviceInteractionTest.java">DeviceInteractionTest</a>
        </td>
        <td>JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/SeleniumBasedCrossbrowserTest.java">SeleniumBasedCrossbrowserTest</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/QueryDeployablesTest.java">QueryDeployablesTest</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/SeleniumBasedRegressionTest.java">SeleniumBasedRegressionTest</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/SeleniumTest.java">SeleniumTest</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/SeleniumTestScheduling.java">SeleniumTestScheduling</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/SeleniumTestWithActionRule.java">SeleniumTestWithActionRule</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/SeleniumTestWithActionRuleAlternative.java">SeleniumTestWithActionRuleAlternative</a>
        </td>
        <td>Selenium, JUnit</td>
    </tr>
    <tr>
        <td>
            <a href="./src/test/java/examples/UrlBasedCrossbrowserTest.java">UrlBasedCrossbrowserTest</a>
        </td>
        <td>JUnit</td>
    </tr>
</table>

## webmate API

Although, the SDK provides a number of features and convenience wrappers it doesn't exhaust the full potential of the webmate API.
See the REST API [Swagger documentation](https://app.webmate.io/swagger) for a comprehensive summary of the webmate functionalities.
