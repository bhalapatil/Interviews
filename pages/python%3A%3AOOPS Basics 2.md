- What does the `__doc__` property on the class do and how to define it? #card
	- ```python
	  class Person:
	    '''A simple Person Class'''
	    
	  ```
	- Doing this will assign the string "A simple Person class to the __doc__ property
	- ```python
	  print(Person.__doc__)
	  ```
- What will the `__name__` property contain? #card
	- The string that is the name of the class
	- ```python
	  print(Person.__name__)
	  ```
- How are the attributes and their values of an instance of a class stored? #card
	- Each instance of the class will have a ```__dict__``` property which is a dictionary. The attributes are stored as key value pairs in the same
	- ```python
	  class Circle:
	    '''A simple circle class'''
	    
	  c1 = Circle()
	  c1.radius = 20
	  print(c1.__dict__)
	  
	  ```