# References
### Element References
`await this.browser.element('April').click()` will search the following attributes of all elements on the page
* Nested text
* Placeholder
* Value
* data-tid/data-testid/data-test-id
* Id/resource-id
* Name
* aria-label
* CSS Class
* Label from ML classification
* Hint/Title/Tooltip
* Alt/Src
* For inputs/edits/dropdowns/selects/etc. will also search corresponding label

### Indexes
`await this.browser.element('Aprillia').atIndex(5).click()` will locate the fifth element on screen matching the description provided


