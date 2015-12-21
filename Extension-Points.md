#Extension Points:

##McGraph Filter

This Extension point allows the user to add a filter to the view. This can be done by implementing the McGraphFilter interface, that has two methods:

###boolean accept(ClassElement, MethodDeclaration)

With this method you can use the ClassElement and the MethodDeclaration of each method to decide if its showed(true) or if it's removed(false); All methods that are represented in the McGraphView need to be accepted by all the activated Filters.

###boolean acceptDependencies(ClassElement, MethodDeclaration)

Every single method that is called by other enters this method. If it return false the method or in the method above will NOT be visible in McGraph View The method will be visible if it has any dependencies with a method what return true in this method Ps: Alguma Duvida Apitem

##McGraph Layout