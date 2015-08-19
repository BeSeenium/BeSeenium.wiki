It would probably be useful to go through some definitions of concepts used in this project:

**[[Actions|Action]]** - The Model functionality is based around the concept of an Action; an action is any task that BeSeenium can perform. All Selenium WebDriver functionality is encapsulated as derived AbstractAction objects.

**[[ActionData|ActionData]]** - this is a data object, containing a string input parameter, a WebDriver object specifying the browser to be used and a WebElement object representing the html tag to operate on. An ActionData object is used in conjunction with a derived AbstractAction. After the action has been executed the ActionData object is then passed to the next Action in the list. In this way an action can potentially be executed on the results of a preceding action.

###Structure
The Models overarching organisational principle is that of a GOF [[command pattern|Command Pattern]], with Selenium WebDriver providing the 'Reciever' objects. The shallow inheritance hierarchy of AbstractActions provides the 'Command' objects: AbstractAction = abstractCommand, AbstractAction derived classes = concrete commands; and an ActionInvoker object = Invoker. The client for this command pattern is the model is the [[Controller|Controller]] module.