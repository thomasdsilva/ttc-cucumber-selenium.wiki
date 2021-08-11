# Types

### Element Types
`element('some description such as class, placeholder, name, etc')` is flexible and can be used to find any element that matches the text passed in the description.

`await this.browser.element('Month').write('April')` will fail if "Month" is not an input/edit. 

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