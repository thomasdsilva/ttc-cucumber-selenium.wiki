# Exact Matches and Case
### Case Sensitivity
By default the attributes provided to identify elements are treated case sensitively

### Exact Match
You can choose to deal with only `exact()` matches, i.e. case sensitive full strings match, or just say "case sensitive" to make matching case sensitive: 

`await this.browser.element('Delete').click()`

It can be combined with the strict type selection like so: 

`await this.browser.exact().element('Delete').click()`
