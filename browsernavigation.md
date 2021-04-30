# Browser Navigation
The following is a list of actions that can be used to interact with browser windows of IE, Firefox, Chrome, Safari, etc.

### Simple Navigation
#### name
To get the name of the currently used browser

`const browsername = await this.browser.name()`

#### os
To get the name of OS being used

`const osname = await this.browser.os()`

#### sleep
To pause the execution with a timeout in milliseconds passed as a parameter

`await this.browser.sleep(5000)`

#### newWindow
To open a new browser window

`await this.browser.newWindow()`

#### close
To close the current browser window

`await this.browser.close()`

#### newTab
To open a new browser tab in current browser

`await this.browser.newTab()`

#### closeTab
To close the current browser tab

`await this.browser.closeTab()`

#### switchTab
To switch to a browser tab with a given title with partial title test

`await this.browser.switchTab('some text from browser title here')`

#### title
gets the title of the currently active browser tab

`const title = await this.browser.title()`

#### currentURL
gets the URL of the currently active browser tab

`const url = await this.browser.currentURL()`

#### maximize, minimize, fullscreen
to maximize or minimize or fullscreen the current browser window

`await this.browser.maximize()`

`await this.browser.minimize()`

`await this.browser.fullscreen()`

#### setSize
to set the height and width of the current browser window

`await this.browser.setSize({width:1080, height:1920})`

#### getSize
to get the height and width of the current browser window

`const size = await this.browser.getSize()`

#### goto
to navigate to a specific URL

`await this.browser.goto('https://myurlhere')`

#### goBack, goForward
to use the browser back and forward functions

`await this.browser.goBack()`

`await this.browser.goForward()`

#### reset
to reset the browser to its pristine state by clearing all data, cache and cookies

`await this.browser.reset()`


### Advanced Selenium Interaction
#### getDriver
to get access to the Selenium WebDriver for any custom operations

`const driver = await this.browser.getDriver()`

#### actions
to perform custom actions using WebDriver actions

`const actions = await this.browser.actions()`