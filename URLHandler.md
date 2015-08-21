##Introduction
This class is the link between the [[View|view]] and the [[Controller|Controller]]. It gets passed URL parameter values and uses these to activate the appropriate functionality in the controller.

##Structure
The URLHandler contains a Test object member variable which is manipulated via its `handle`... methods. There is also a method called `String[][] splitString(String string)` which is necessary for ` String handleCapabilities(String capabilities)` and `String handleAddActions(String addActions)` in order to the split up the specially delimited string that gets passed to them.

Lastly this class provides a `String shutdown(Exception e)` method which hooks into the Test objects emergency shutdown method.

##usage
Other than manipulating the test object this class is also responsible for the majority of the end of chain exception handling. each of the `handle`... methods catches exceptions relevent to whatever it is handling, and converts them to strings that are transmitted on to the servlet to display. This is so as to provide the frontend with meaningful error messages that it can then display to the user.