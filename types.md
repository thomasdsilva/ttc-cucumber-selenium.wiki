# Types

### Element Types
`element('some description such as class, placeholder, name, etc')` is flexible and can be used to find any element that matches the text passed in the description.

`await this.browser.element('Month').write('April')` will fail if "Month" is not an input/edit. 

a list of different element properties used to search for elements is down below
* placeholder
* value
* data-test-id
* id
* resource-id
* name
* aria-label
* class
* hint
* title
* tooltip
* alt
* src
* role

#### Supported types
* text
* label
* button
* link
* input (or "edit" or "field")
* dropdown (or "select")
* checkbox (or "switch")
* radiobutton

If the type of the element is known one can also use the below methods

#### checkbox
`await this.browser.checkbox('Month').check()`
 
#### button
`await this.browser.button('Month').isDisabled()`

#### textbox
`await this.browser.textbox('Month').overwrite('April')`

#### radio
`await this.browser.radio('Month').click()`

#### dropdown
`await this.browser.dropdown('Language').hover()`

#### dropdown option
`await this.browser.option('Language').click()`
Example:
`await this.browser.dropdown('Language').click()`
`await this.browser.option('German').click()`
or
`await this.browser.option('German').within().dropdown('Language').isDisplayed()`