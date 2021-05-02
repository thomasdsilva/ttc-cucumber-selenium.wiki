# Screenshots
Both browser and element screenshots are supported and can be used for later processing such as visual comparisons or for attaching them to the reports

### Entire Page
The current state of the page can be captured as an image using

`const screenshot = await this.browser.screenshot()`

### Individual Element
The current state of a specific element on the screen can also be captured 

`const screenshot = await this.browser.element('Log In').below().element('Username').screenshot()`
