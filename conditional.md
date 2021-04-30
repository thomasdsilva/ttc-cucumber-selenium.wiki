# Conditional Execution
In certain cases, certain elements might appear randomly on the screen. For such cases, there is an if exists clause. For example:

    if(await this.browser.element('username').isVisible()){
       await this.browser.element('username').overwrite('SomeText')
    }

the above commands will not fail if element is not found and will be skipped silently.
