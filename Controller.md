The Controller is made up of three parts: ActionDataFactory, ActionFactory and ActionController.

**[[ActionDataFactory|ActionDataFactory]]** - factory method object that creates ActionData objects specific to a particular WebDriver i.e. FirefoxActionData, RemoteActionData, ChromeActionData etc

**[[ActionFactory|ActionFactory]]** - factory method object that creates AbstractAction derived objects. i.e. creates different actions.

**[[Test|ActionController]]** -