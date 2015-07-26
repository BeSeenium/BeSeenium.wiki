It would probably be useful to go through some definitions of concepts used in this project:

**[[Action|Actions]]** - this is a rather broad concept that covers most functionality contained in the Selenium WebDriver, this includes things like FindElementBy..., GetPage, GetAttributes and so on. Actions rely on an ActionData to provide the necessary data to complete the action.

**[[ActionData||ActionData]]** - this is a data object, containing a string input parameter, a WebDriver object specifying the browser to be used and a WebElement object representing the html tag to operate on. An ActionData object is used in conjunction with a specific Action. After the action has been executed the ActionData object is then passed to the next Action in the list.

###Structure
The Actions make up the abstract and concrete commands of the overarching [[command pattern|CommandPattern]]
