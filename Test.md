##Introduction
This is the class that the [[View|View]] interacts with and is where most of the backend functionality comes together into a usable state.

##Structure
Really speaking it is a fairly simple class to understand, it provides the following methods:
```java
Test()

void setBrowser(String browserDriver)

void configureRemoteDriver(String key, String value)

void addAction(String actionName, String inputParameter, int optionalIndex)

void removeAction(int actionToRemove)

List<String> executeActions()

void emergencyShutdown()
```
for the most part they pretty much do what the name implies. The class holds references to a controller.ActionFactory, controller.ActionDataFactory and model.ActionInvoker, and the above methods manipulate these objects to create the functionality implied by the method names.

The only method really worth elucidating further is the `emergencyShutdown()` method, this works by iteratively clearing the invoker and placing one instance of the BrowserQuit AbstractAction into it, followed by a call to the ActionInvoker's execute() method. It exists to provide the frontend with the ability to shutdown a browser instance in case of an [[exception|Exception-Handling]], otherwise the server could get clogged up with orphaned browser instances....always kill orphans.