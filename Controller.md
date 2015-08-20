The Controller is made up of three parts: ActionDataFactory, ActionFactory and ActionController.

**[[ActionDataFactory|ActionDataFactory]]** - factory method object that creates ActionData objects specific to a particular WebDriver i.e. FirefoxActionData, RemoteActionData, ChromeActionData etc

**[[ActionFactory|ActionFactory]]** - factory method object that creates AbstractAction derived objects. i.e. creates different actions.

**[[Test|Test]]** - This object, once instantiated, represents a Test; and a Test is made up of a series of Actions to be executed in order. This is one of the fundemental concepts core to the BeSeenium project.