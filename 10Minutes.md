# Setup and Run in 10 Minutes
This is a quick guide showing how to setup the AET environment and run a sample test.

## Environment setup
See Basic Setup guide.

## Set up a test
#### Selenium Configuration
Update the `.config/selenium.json` with the following contents

    {
      "browser": "chrome",
      "height": null,
      "width": null,
      "headless": false,
      "downloadsPath": "./reports/downloads",
      "timeout": 5,
      "incognito": false,
      "grid": null,
      "grids": {
        "local": "http://localhost:4444"
      }
    }

#### Add a feature file
Create a new `.feature` file under `features\` such as `mytest.feature` with the contents

    @MyNewFeature
    Feature: Creating a new feature file to test login page

        @Launch
        Scenario: This is a sample feature to test launch GitHub.com
            Given I open GitHub.com
            Then I should see the Sign In page

        @InvalidLogin
        Feature: This is a sample feature to test GitHub invalid login
            Given I open GitHub.com
            When I sign in with invalid credentials
            Then I should see the Sign In error page

#### Add a step definition file
Create a new `.js` file under `features\` such as `sample_steps.js` with the contents

    const { Given, When, Then } = require('cucumber')
    const { expect } = require('chai')

    Given('I open GitHub.com', async function(){
        await this.browser.goto('https://github.com/')
    })

    Then('I should see the Sign In page', async function(){
        await this.browser.element('Sign in').waitForVisibility()
        expect(await this.browser.title()).to.contain('GitHub: Where the world builds software')
    })

    When('I sign in with invalid credentials', async function(){
        await this.browser.element('Sign in').click()
        await this.browser.element('Username or email address').write('sampleuser@gmail.com')
        await this.browser.element('Password').write('dummy_password')
        await this.browser.element('Sign in').click()
    })

    Then('I should see the Sign In error page', async function(){
        await this.browser.element('Incorrect username or password.').waitForVisibility()
    })

### Run the Test
Once you have both suite.xml and aet.sh files in the same directory, open a command prompt in that directory and execute following command:

./aet.sh http://localhost:8181
If your suite file is not named suite.xml or it's in a different directory than aet.sh, you need to specify the suite path:

./aet.sh http://localhost:8181 path/to/my-suite.xml

### Check Results
At the end of script output, there's a generated report URL, e.g.:

Report url:
http://aet-vagrant/report.html?company=company&project=project&correlationId=company-project-test-suite-1535375408860
Open the report URL in your browser to see the test results.

Congratulations! You have successfully created and run your first AET test.

### Build and Upload the Application
You need JDK 8 and Maven 3.3.1 or newer to build the AET application. To build and upload the application use the following command in the application root:

mvn clean install -P upload

#### Upload Vagrant Prequisities:
In order to be able to deploy bundles to the Karaf instance define the location of the vagrant vm in your settings.xml file ($USER_HOME/.m2):

<server>
  <id>aet-vagrant-instance</id>
  <username>developer</username>
  <password>developer</password>
</server>