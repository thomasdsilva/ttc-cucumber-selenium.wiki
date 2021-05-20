# Interacting with Browser Alerts

## Alert
The alert box takes the focus away from the current window, and forces the browser to read the message. The following methods can be used to accept, dismiss and read the text from the alert

#### isVisible()
To check whether an alert is Visible on the page. `isVisible()` Returns true or false
	
`await this.browser.alert.isVisible()`

#### accept()
To accept an alert
	
`await this.browser.alert.accept()`

#### dismiss()
To dismiss an alert
	
`await this.browser.alert.dismiss()`

#### get.text()
To read the text displayed in the alert and return it
	
`const alerttext = await this.browser.alert.get.text()`