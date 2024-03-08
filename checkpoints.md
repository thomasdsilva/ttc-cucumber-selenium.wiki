### Checkpoints
#### isDisabled
To check if an input element is disabled on page

`await this.browser.checkbox('Summer').isDisabled()`

`await this.browser.radio('Euro').isDisabled()`

`await this.browser.button('Login'). isDisabled()`

Note: this is an assertion and throws error if the element is not disabled.

#### isEnabled
To check if an input element is enabled on page

`await this.browser.checkbox('Summer').isEnabled()`

`await this.browser.radio('Euro').isEnabled()`

`await this.browser.button('Login').isEnabled()`

Note: this is an assertion and throws error if the element is not enabled.

#### isSelected
To check if an radio button element is selected on page

`await this.browser.radio('mobile').isSelected()`

Note: this is an assertion and throws error if the radio button is not selected.

#### isNotSelected
To check if an radio button element is selected on page

`await this.browser.radio('desktop').isNotSelected()`

Note: this is an assertion and throws error if the radio button is selected.

#### isChecked
To check if an checkbox is checked on page

`await this.browser.checkbox('language').isChecked()`

Note: this is an assertion and throws error if the checkbox is not checked.

#### isUnchecked, isNotChecked
To check if an checkbox is not checked on page

`await this.browser.checkbox('language').isUnchecked()`

`await this.browser.checkbox('language').isNotChecked()`

Note: this is an assertion and throws error if the checkbox is checked.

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