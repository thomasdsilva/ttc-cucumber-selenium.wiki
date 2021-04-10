# Features
The goal of this framework is to allow you to write your tests as close as possible to your way of saying it in plain English.

### Cucumber step definitions
All of the features apply to creating cucumber steps. Step Definitions are a way to give a better name to a sequence of steps.

You can create a step definition named "I go to product page" and then use it in your test or feature like this:

    Given I go to product page
    Then I check page contains "Add to cart"

By default, you should be able to create step definitions in plain English. The steps themselves can contain instructions, data and variables that are in double-quotes. 


The list of commands for [Element Interaction](https://github.com/thomasdsilva/ttc-cucumber-selenium/wiki/elementinteraction) and [Browser Navigation](https://github.com/thomasdsilva/ttc-cucumber-selenium/wiki/browsernavigation) available is just an example of how you can express it, we actually support many other ways to do it.
