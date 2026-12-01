- What are higher order functions? #card
	- In python any object can be passed to a function and any object can be returned from a function including functions or callables
	- callables are objects that can be called such as function , generators , closures etc
	- A function that either takes a function as an input or returns a function as an input is called a **higher order function**
- Give a simple example of a higher order function? #card
	- A calculator kind of example
	- ```python
	  def add(a, b):
	    return a + b
	  
	  def apply(func , x , y):
	    z = func(x , y)
	    return z
	  
	  apply(add , 2 ,3) #returns 5 as the result
	  ```
- Give an example of nested function? #card
	- ```python
	  def say_hello(name):
	    def prefix():
	      return 'Hello :'
	    
	    msg = prefix() + ' ' + name
	    return msg
	  
	  
	  say_hello("Ram")
	  
	  ```
- Give an example of returning a function from a function? #card
	- ```python
	  def create_func(name):
	    def adder(a , b):
	      return a + b
	    
	    def minus(a , b):
	      return a - b
	    
	    if name == "adder":
	      return adder
	    else:
	      return minus
	    
	  
	  f = create_func("minus")
	  f(20 , 5) # will return 15
	  ```
- How does  the map function work? #card
	- the map fuction calls a specified function for every element of some iterable
	- the first argument to map is the function to apply and the second argument is the iterable
	- It returns an iterable. This means to read the elements you need to iterate over the iterable
	- ```python
	  iterator = map(func , iterable)
	  
	  def by_10(x):
	    return x + 10
	  
	  l = [ 0, 2, 4 ,6 ,8]
	  l_iter = map(by_10,l)  #returns an iterable
	  for i in l_iter:
	    print(i)
	    
	  ```
	- In python the similar thing can be achieved using the Comprehension or generator functions and it is more efficient
	- The function in the map function can be anonymous function and can use the lambda syntax
-
-