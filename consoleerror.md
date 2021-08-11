# Console Errors
Javascript and other browser errors can be retrieved at any time from the browser.

`await this.browser.get().consoleErrors()` 

returns the array of ERRORS from the browser console.

Example:

`const errors = await this.browser.get().consoleErrors()`


#### Note:
Each entry in the errors array corresponds to one line of error on the console.

If the length of the errors array is 0, no errors were displayed on the console.

The console is cleared after each browser refresh, page redirect or navigation.



#### Sample step using cucumber:
    Then('The console should not have any errors', async function (){
      const errors = await this.browser.get().consoleErrors()
      expect(errors).to.have.lengthOf(0, errors)
    })