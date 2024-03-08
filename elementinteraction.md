# Element Interactions
The following is a list of actions that can be performed on various web elements with examples of how they can be implemented.

### All Elements
#### click
To click on an element on screen
	
`await this.browser.element('login').click()`

or:

`await this.browser.element('hello').atIndex(2).click()`

or: 

`await this.browser.exact().element('Log In').click()`

#### hover
To hover on an element on screen
	
`await this.browser.element('Expand').hover()`

#### drag and drop
To drag one element and drop it onto another

`await this.browser.element('Texas').drag()`

`await this.browser.exact().element('State').drop()`

#### scroll
To scroll an element into view

`await this.browser.element('Load More').exactly().below().element('Search Results').scroll()`


### Text Fields
#### write
To write into a text field

`await this.browser.element('Notes').atIndex(5).write('Notes')`


#### overwrite
To overwrite a value in the text field

`await this.browser.element('Name').below().element('Animal').overwrite('Lion')`

#### clear
To clear a value in the text field

`await this.browser.element('Zip').above().element('State').atIndex(2).clear()`

### Checkboxes
#### check
To check a checkbox item

`await this.browser.element('Employed').exactly().toRightOf().element('Current').check()`

#### uncheck
To uncheck a checkbox item

`await this.browser.element('NotEmployed').toLeftOf().element('Current').below().element('Status').check()`

### Dropdown and Select
#### select
To select a value from dropdown using text of the item

`await this.browser.element('State').within().element('Current Address').select('Texas')`

or

`await this.browser.element('State').within().element('Current Address').write('Texas')`

or

To select a value from dropdown using index of the item

`await this.browser.element('State').within().element('Current Address').select(1)`

or

`await this.browser.option('English').within().dropdown('Language').select()`

### CSS Attributes
#### attribute
To retrieve any css attribute of a selected web element

`await this.browser.element('Answer Choice DropDown').atIndex(dropDownIndex).get().attribute('aria-expanded')`

or

`await this.browser.exact().element('Answer Choice DropDown').get().attribute('color')`

#### text
To retrieve any text of a selected web element

`await this.browser.element('active disabled context-').atIndex(dropDownIndex).get().text()`

### Pause Execution
#### sleep
To pause the test for a said number of milliseconds before proceeding to the next step

`await this.browser.sleep(5000)`