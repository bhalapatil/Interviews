- What are the dunder methods? #card
	- These are methods that start with  double underscores `__` and end with double underscores `__`. Ex `__init__()`
	- These are special methods that are defined by python to define the functionality with classes and objects
	- #+BEGIN_IMPORTANT
	  You must **NOT** define your custom methods using this convention
	  #+END_IMPORTANT
- How to get a string a representation of the class/object? #card
	- You and use the `__str__(self)` and `__repr__(self)` methods must be defined in the class to get a string representation
	- when the str(obj) is called it used `__str__` method and when the repr(obj) is called it uses the `__repr__` method
- What is the difference between the `__str__` and the `__repr__` methods? #card
	- The str method is generally used for string representation for users and the `repr` is used for developers with more details
	-
- How does the print method on the custom classes work? #card
	- print method uses the `__str__` method is present; else it uses the repr method is present. If both are not present then it used the default (class name and object id)
- How to define the object equality on the custom classes? #card
	- It can be done using the `__eq__` method
	- ```python
	  class Person:
	    def __init__(self, name):
	      self.name = name
	      
	    def __eq__(self, other): # the other object to compare
	      return self.name == other.name
	    
	  c1 = Person("Alex")
	  c2 = Person("Alex")
	  
	  c1 == c2 # it the __eq__ defined it returns true
	  
	  #c1 will the self and the c2 will be passed as other. c1.__eq__(c2)
	  
	  ```
- How to do a less than comparison on the custom classes? #card
	- by defining the `__lt__(self, other)` method on the class
	- ```python
	  class Person:
	    def __init__(self, name):
	      self.name = name
	      
	    def __eq__(self, other): # the other object to compare
	      return self.name == other.name
	    
	    def __lt__(self, other): # the other object to compare
	      return self.name < other.name
	    
	  c1 = Person("Alex")
	  c2 = Person("Alex")
	  
	  c1 == c2 # it the __eq__ defined it returns true
	  
	  #c1 will the self and the c2 will be passed as other. c1.__eq__(c2)
	  ```
-