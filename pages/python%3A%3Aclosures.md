- What is a closure? #card
	- Consider the function definition below
	- ```python
	  def outer(a, b):
	    c = 100
	    def inner():
	      	print(a,b,c) # the inner function has visibility to the outer variables and also captures the value
	    return inner
	  ```
	- the inner function can see the variables a, b and c
	- It even retains the values when it is returned. Basically the inner function is capturing the values of the outer variable.
	- Such a function is called a **Closure**
	-
-