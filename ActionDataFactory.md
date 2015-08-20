##Introduction
This this class subscribes to a factory method pattern and its sole purpose is to provide the user of this class with appropriately specific ActionData objects.

##Structure
The MakeData interface defines only one method: 
```java 
ActionData makeActionData()
``` 
who's sole purpose it is to have derived classed provide an implementation that returns an ActionData specific to that derived type. So a subclass such as MakeFirefoxData will return an ActionData object containing a FirefoxDriver etc.

ActionDataFactory then stores these factory subclasses in a:
```java
Map<String, MakeData>
```
container so that they can be easily accessed and created using a String provided by the user. The only exception to this is for a blank/empty ActionData, which is needed at costruction time, hence this is created in the ActionDataFactory constructor rather than dynamically at runtime using the `Map` ;although it can be accessesed dynamically through the `ActionData makeActionData()` method <sub><sup>(ActionDataFactory is also a subclass of MakeData)</sup></sub>. `remote` ActionData's are also not created using the map but inside a conditional statement in the `makeActionData(String ActionDataKey)` method.

The other responsibility of the ActionDataFactory is to set the capabilities associated with the `remote` ActionData, this is necessary in order for the browserStack integration to be useful. It uses its: 
```java 
void setCapabilities(String key, String value)
```
method to do this. For the most part this is fairly self explanatory i.e. you pass it a key value pair like "os", "windows" and "os_version", "8.1" and the method inserts these into a capability object class variable wich gets used by the `makeActionData(String ActionDataKey)` method. This same method also builds up a URL  needed by browserstack.

##Why not static?
unfortunately due to the servlets on the frontend having concurrency built in, it is not possible to have the ActionDataFactory  be Static.