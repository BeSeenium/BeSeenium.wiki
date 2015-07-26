It would probably be useful to go through some definitions of concepts used in this project:

**[[Action|Actions]]** - this is a rather broad concept that covers most functionality contained in the Selenium WebDriver, this includes things like FindElementBy..., GetPage, GetAttributes and so on. Actions rely on an ActionData to provide the necessary data to complete the action.

**[[ActionData||ActionData]]** - this is a data object, containing a string input parameter, a WebDriver object specifying the browser to be used and a WebElement object representing the html tag to operate on. An ActionData object is used in conjunction with a specific Action. After the action has been executed the ActionData object is then passed to the next Action in the list.

###Structure
The Actions make up the abstract and concrete commands of the overarching [[command pattern|CommandPattern]] starting with an AbstractAction class that defines a common interface for all derived Actions. Methods include:
- **getActionData(): ActionData** - this allows you to retrieve the ActionData after the execution of a derived Action, so that it can be passed on to the following derived Action.

- **execute(int n): String** - this executes the derived Action and returns a string containing some data relevent to the output of the derived Action. It takes an integer parameter which may be used by the action in its execution.

- **setActionData(ActionData context): void** - this allows one to set the ActionData, maybe you need to manipulate the ActionData before passing it to the following action.
