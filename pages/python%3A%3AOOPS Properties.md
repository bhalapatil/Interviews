- What is a property in the class definition? #card
	- A property is like an attribute, but
		- the value is set via a method called the setter
		- and the value is retrieved via a method called the getter
	- Ex: If name is a property in the Person class, and p is an instance `p.name = 'Ram'` will call the setter method for name and pass Ram as the input
	- similarly print(p.name) will call the getter method of the property
- How to define the getter and the setter method for a property? #card
	- define a method with the name of the property and decorate with the `@property` decorator. This will make it as a getter
	- The for the setter, define another method with the same name as the property and then decorate with the `@<property_name>.setter` decorator
	- the variable holding the value must be defined using the `_<variable>`. the underscore by convention means that it is a private variable. However, python does not enforce it
	- ```python
	  class Person:
	    def __init__(self, name):
	      self._name = name # the _ denotes a private variable
	    
	    @property
	    def name(self):
	      return self._name
	    
	    @name.setter
	    def name(self, value):
	      self._name = value
	      
	  p= Person('Alex')
	  print(p.name) #calls the getter
	  p.name = 'Tom' #calls the setter method
	  
	  ```
- Give an example of a calculated property? #card
	- They are just methods and can do some simple calculations without needing another variable
	- ```python
	  class Person:
	  	def __init__(self, dob):
	      	self.dob = dob
	          
	  	@property
	      def age(self):
	        age = <calculate current age>
	        return age
	      
	    
	  ```