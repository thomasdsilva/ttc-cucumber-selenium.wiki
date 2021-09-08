# Working with Tables
You can refer to table cells by the intersection of the row and column by providing value of the any cell in the row and value of the header/top cell in the column. For example command:

`await this.browser.element('submit').within().column('Topic').within().row('some text in my row').click()`

### Methods
#### table()
helps in locating a table using some visible data or a property, this helps when there are multiple tables on a page with similar data

`await this.browser.table('table name or any visible data')`
#### row()
helps in locating the first visible row in any table using some visible data or a property

`await this.browser.row('some data visible in the row')`
#### column()
helps in locating the first visible column in any table using some visible data or a property

`await this.browser.column('some data visible in the column')`
#### within()
helps in locating the first visible column/row in any table using some visible data or a property within a column/row/table

`await this.browser.column('State').within().row('Address entered').within().table('Addresses').get().text()`

### Validation
check if a row is visible in a table with certain data

`await this.browser.row('some text here').waitForVisibility()`

check if a row is visible in a table with certain data in a specific column

`await this.browser.row('some text here').within().column('Some Column Name').waitForVisibility(15)`

### Element Interaction
We support tables for all kinds of operations including but not limited to: validations (checks), clicks, hover, entering data (enter … into), drag and drop, etc. Data can be entered into text fields, buttons clicked and other items interacted with in several ways. Examples:

`await this.browser.element('new icon').within().row('Some Name').click()`

`await this.browser.element('input').within().column('Description').within().row('compact').atIndex(1).overwrite(item.Description)`

`await this.browser.element('State').within().row('Some Details').atIndex(5).select('Texas')`

`await this.browser.element('input').within().column('Value 1').within().row('some text').atIndex(1).focus()`

`const mytext = await this.browser.column('Type').within().row('1889').atIndex(1).get().text()`

You can also specify row by saying that row should contain a certain value. This way we will check all values of every row to find the one which matches. And then you can use `atIndex()` if you need to interact with a specific row in the matching results.



