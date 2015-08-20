##Introduction
This this class subscribes to a factory method pattern and its sole purpose is to provide the user of this class with appropriately specific ActionData objects.

##Structure
The MakeData interface defines only one method: 
```java 
ActionData makeAction()
``` 
who's sole purpose it is to have derived classed provide an implementation that returns an Action specific to that derived type. So a subclass such as MakeFindElementsById will return a FindElementsById Action object.

ActionFactory then stores these factory subclasses in a:
```java
Map<String, MakeAction>
```
container so that they can be easily accessed and created using a String provided by the user.

##Why not static?
unfortunately due to the servlets on the frontend having concurrency built in, it is not possible to have the ActionFactory  be Static.