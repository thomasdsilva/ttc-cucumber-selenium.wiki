# Setup and Run in 10 Minutes
This is a quick guide showing how to setup the cucumber-selenium-nodejs environment and run a sample test.


## Environment setup
See [Basic Setup](https://github.com/thomasdsilva/ttc-cucumber-selenium/wiki/basicsetup) guide.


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


## Run the Test
Once you have both feature and step definition files in the `features/` directory, open a command prompt in the root directory and execute following command:

    node ./node_modules/cucumber/bin/cucumber-js features/ -f json:reports/cucumber_report.json --tags '@MyNewFeature'
To run the entire feature file

    node ./node_modules/cucumber/bin/cucumber-js features/ -f json:reports/cucumber_report.json --tags '@InvalidLogin'
To run a specific scenario using its tag


## Check Results
At the end of script output, there's a generated report URL, e.g.:

    1 scenario (1 passed)
    3 steps (3 passed)
    1m25.152s

    🚀 Cucumber HTML report ./cucumber-framework/reports/Cucumber Test Report 2021-03-18 090536.html generated successfully 👍