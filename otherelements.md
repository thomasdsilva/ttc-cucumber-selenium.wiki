# Reference to Other Elements
### By Reference
You can select elements based on it's position in relation to some other element. For example, you can refer to elements in certain sections like: 

`await this.browser.element('Delete').below().element('Actions').click()`

#### Supported relative locations are

* `toLeftOf()`
* `toRightOf()`
* `above()`
* `below()`

You can also refer to the elements by 2 references: 

`await this.browser.element('Delete').below().element('Section Name').toRightOf().element('label').click()`

#### exactly()
On top of it you can specify how the relative position should be used: `exactly()` to only consider elements immediately below/above/right/left or otherwise using reference element in more generic sense. 

`await this.browser.element('Delete').exactly().below().element('Actions').click()`

### By Context
You can select elements within the context of other elements. For example, you can pinpoint row at the table and ask to click a button in the context of that row or another web element using `within()`: 

`await this.browser.element('username').within().element('login-modal').click()`