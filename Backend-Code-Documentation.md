The code is divided into three main areas: Model, View and Controller. I've never really been sure what the official stance is regarding MVC, it doesnt appear to be a pattern(in the sense of command, singleton etc) as much as a way of organising code in a logical way and making sure that the coupling between these code sections is as minimal as possible. This is the way in which 'MVC' is used in this project. 

###[[Model|Model]]
The Model consists of  BeSeenium.model(and sub packages). The classes contained in this package provide a wrapper for the [[Selenium WebDriver API|http://www.seleniumhq.org/projects/webdriver/]] that unifies the functionality as a shallow hierarchy of Actions, as well as an ActionData class that contains all the relevent data for a specific action to be performed.

###[[Controller|Controller]]
The Controller is contained in the BeSeenium.controller package. It provides factory classes for the creation of Actions and ActionData objects as well as a Test class that represents a test that the user wishes to run providing methods to manipulate the test add actions to it etc and run it.

###[[View|View]]
The View is contained in the BeSeenium.view package, and consists of an embedded [[Jetty servlet container|http://www.eclipse.org/jetty/documentation/current/]] and http server. Using Jetty allows us to provide an easy way to access and distribute data from the backend to any number of users, taking advantage of the inherent servlet concurrency. There is also a URL handler, that takes the query string provided by the user (see [[user docs|User-Documentation]] for more information), splits it up and forwards it on to the appropriate controller methods.

###[[Exception Handling|Exception-Handling]]
A brief overview of the BeSeenium exception handling and hierarcy, fairly straightforward and self explanatory, but included for completeness.

###[[Main|Main]]
The entry point into the program, didnt know where else to put it so it now has its own page....deal with it.