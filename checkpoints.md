### Checkpoints
#### isDisabled
To check if an input element is disabled on page or not

`await this.browser.checkbox('Summer').isDisabled()`

`await this.browser.radio('Euro').isDisabled()`

Note: this returns a true or false which can be used for further processing using an `if` loop


#### isVisible
To check if an element is visible on page

`await this.browser.element('logo').isVisible()`

Note: this returns a true or false which can be used for further processing using an `if` loop

#### waitForVisibility
To pause execution until an element is visible on page

`await this.browser.element('search-result-count').waitForVisibility()`

Note: this command would stop execution if the element is not visible within the timeout

#### waitForInvisibility
To pause execution until an element is visible on page

`await this.browser.element('loading-spinner').waitForVisibility()`

Note: this command would stop execution if the element is still visible after the timeout

The default timeout for checkpoints in defined in `.config/selenium.json` file. Timeouts(in seconds) can also be passed as a parameters to the isVisible(), waitForVisibility() and waitForInvisibility() like

`await this.browser.element('loading-spinner').waitForVisibility(30)`

Here the timeout in the above example is 30 seconds