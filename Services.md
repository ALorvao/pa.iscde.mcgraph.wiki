#Services:

##Listeners

  McGraphListener

###DoubleClick Listener

Called when a Double Click occurs in McGraph view. It sends the ClassElement and the MethodDeclaration of the method that you clicked. It's only called when a method that is represented was target of a DoubleClick.

###SelectionChanged Listener

Called when a SelectionChanged occurs in McGraph view. It sends the ClassElement and the MethodDeclaration of the method that you clicked. It's only called when a method that is represented was target of a Selection.

###Adapter

Both listeners are implemented in a Adapter class, but both do nothing. Use this if you only want to implement one of the listeners.

##Our component has the following services:

###Map getHighLighted()

Returns all methods that all highlighted in McGraphFilter. Each entry in the Map its a combination of MethodDeclaration and a ClassElement. If none is highlighted it return a empty list.

###void highLight(ClassElement, MethodDeclaration)

Gives the command to highlight a method in McGraphView. For that to happen you need to send the ClassElement of the method that you want to highlight and the MethodDeclaration. If the method isn't found nothing happens.

###void addListener(McGraphListener)

Adds a McGraphListener to the view. (See [McGraphListener](../../_edit#listeners))

###void removeListener(McGraphListener)

Removes a McGraphListener from the view. (See McGraphListener)

###activateFilter(String)

Activates a McGraphFilter that already exists, using it's ID (See McGraphFilter)

###deactivateFilter(String)

Deactivates a McGraphFilter that already exists, using it's ID (See McGraphFilter)