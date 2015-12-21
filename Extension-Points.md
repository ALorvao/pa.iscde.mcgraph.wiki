#Extension Points:

##McGraph Filter

This Extension point allows the user to add a filter to the view. This can be done by implementing the McGraphFilter interface, that has two methods:

###boolean accept(ClassElement, MethodDeclaration)

With this method you can use the ClassElement and the MethodDeclaration of each method to decide if its showed(true) or if it's removed(false); All methods that are represented in the McGraphView need to be accepted by all the activated Filters.

###boolean acceptDependencies(ClassElement, MethodDeclaration)

Every single method that is called by other enters this method. If it return false the method or in the method above will NOT be visible in McGraph View The method will be visible if it has any dependencies with a method what return true in this method Ps: Alguma Duvida Apitem

###How to use it:

Click the Pidesco Tool Available in McGraphView and a new Shell will appear. It will start with default filters for each class. The checked filters are the filters that are currently active.
![Tool](https://scontent-lhr3-1.xx.fbcdn.net/hphotos-xaf1/v/t34.0-12/12395653_948577955223580_656358691_n.jpg?oh=b42da01f1545aa67817d8af056895148&oe=5679893D)

##McGraph Layout