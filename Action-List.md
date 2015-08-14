#Introduction
There are different types of Action that you can use in your test: Page-Scope actions, Element-Scope actions and Browser-Scope actions each operating in their own particular scope i.e. Page-Scope actions operate on an entire web page and either have zero dependancies or require you to be on a valid web page. Element-Scope actions operate on a HTML element, in order for these actions to work you must have previously defined a Page-Scope action that finds an element. Browser-Scope actions perform some kind of browser functionality and generally have no dependancies.

##Input Parameter and Index
Other than having a name, many actions require some additional information in order to work (As nice as it would be to have all actions be atomic this is not always possible). Therefore an Input parameter and Index must also be provided to the action list.


###Summary Table
|Action Name           |Input Parameter                             |Index                                     |
|----------------------|--------------------------------------------|------------------------------------------|
|||