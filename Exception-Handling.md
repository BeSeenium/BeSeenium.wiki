##Introduction
A custom exception hierarchy has been put in place to provide more meaningful errors than using the exceptions provided (see <a href="http://jpchanson.github.io/BeSeenium/docs/html/namespacebeseenium_1_1exceptions.html" target="_blank">beseenium.exceptions</a>) and sub packages).

##Structure
At the root of this hierarchy is the BeSeeniumException, it is never really used as an exception in its own right, its a little too general for that but as a base class that the rest of the hierarchy can subscribe to.

under that are three child exceptions: ActionException, AcionDataException and TestException providing the coursest granularity of usable exceptions, each of these has child exceptions for more specific problems.

##Usage
At the bottom layer, in the [[Model|Model]], AbstractActions throw ActionExceptions, and some throw more specific exceptions: ClickException, SubmitException etc. These exceptions are not caught in the [[controller|Controller]] but thrown up to the View layer where most exceptions are caught and translated into some useful output for the frontend to deal with. Simillarly with Exceptions thrown in the Controller