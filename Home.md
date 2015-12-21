
Welcome to the pa.iscde.mcgraph wiki!

#Description

McGraph is a component of Pidesco, a IDE created for Advanced Programming subject.
It's mainly a view that shows all the Methods of your project and their dependecies to other methods, to simplify we have the following main:  

`public static void main(String[] args) {  

Game g = new Game();  

g.start();  
  
}`  

As you can see it creates a instance of Game.java class and uses the method Start from the same class, therefore it appears in our view like this:  
![Example](https://scontent-lhr3-1.xx.fbcdn.net/hphotos-xfp1/v/t34.0-12/12399144_948564025224973_1891624158_n.jpg?oh=6268fbe9174fc22286c2f6b66a08bbbc&oe=56799C8B)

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

###Map<MethodDeclaration, ClassElement> getHighLighted()

Returns all methods that all highlighted in McGraphFilter. Each entry in the Map its a combination of MethodDeclaration  and a ClassElement. If none is highlighted it return a empty list.

###void highLight(ClassElement, MethodDeclaration)

Gives the command to highlight a method in McGraphView. For that to happen you need to send the ClassElement of the method that you want to highlight and the MethodDeclaration. If the method isn't found nothing happens.

###void addListener(McGraphListener)

Adds a McGraphListener to the view. (See [McGraphListener] (../wiki/_new#listeners))

###void removeListener(McGraphListener)

Removes a McGraphListener from the view. (See [McGraphListener] (../wiki/_new#listeners))

###activateFilter(String)

Activates a McGraphFilter that already exists, using it's ID (See McGraphFilter)

###deactivateFilter(String)

Deactivates a McGraphFilter that already exists, using it's ID (See McGraphFilter)

#Extension Points:

## McGraph Filter

This Extension point allows the user to add a filter to the view. This can be done by implementing the McGraphFilter interface, that has two methods:

###boolean accept(ClassElement, MethodDeclaration)

With this method you can use the ClassElement and the MethodDeclaration of each method to decide if its showed(true) or if it's removed(false);
All methods that are represented in the McGraphView need to be accepted by all the activated Filters.

###boolean acceptDependencies(ClassElement, MethodDeclaration)

Every single method that is called by other enters this method.
If it return false the method or in the method above will NOT be visible in McGraph View
The method will be visible if it has any dependencies with a method what return true in this method
Ps: Alguma Duvida Apitem

## McGraph Layout