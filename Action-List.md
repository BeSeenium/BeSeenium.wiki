#Introduction
There are different types of Action that you can use in your test: Page-Scope actions, Element-Scope actions and Browser-Scope actions each operating in their own particular scope i.e. Page-Scope actions operate on an entire web page and either have zero dependancies or require you to be on a valid web page. Element-Scope actions operate on a HTML element, in order for these actions to work you must have previously defined a Page-Scope action that finds an element. Browser-Scope actions perform some kind of browser functionality and generally have no dependancies.

##Input Parameter and Index
Other than having a name, many actions require some additional information in order to work (As nice as it would be to have all actions be atomic this is not always possible). Therefore an Input parameter and Index must also be provided to the action list.

###Input Parameter
if a particular action doesn't actually require an input parameter then it is permissible to leave it blank. In actions that do require one, it represents an action specific piece of data needed to perform that action.

###Index
Find element actions retrieve a list of elements that meet the criterion the user specifies in the input parameter, the Index indicates what elements you wish to select, for instance a value of 0 would mean the first element meeting the criterion, 1 would be the second and so on. Giving a value of -1 would mean you wish to possibly operate on all elements meeting the criterion. This works similarly for page scoped actions, giving an index value of 0 would perform the action on the first element returned by a previous find element action, -1 on all of them, and so forth.

The index may have a different meaning for certain actions so make sure that you know what both the Index and the Input Parameters represenent for a particular action before using it.

#Action List
Here follows the list of currently available actions, sorted by scope.

##

#Summary Table
|Action Name           |Input Parameter                             |Index                                     |
|----------------------|--------------------------------------------|------------------------------------------|
|||