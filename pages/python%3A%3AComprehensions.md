- What are comprehensions and whey are they used? #card
	- Comprehensions are an easy way to create new iterables from other iterables
	- It is like using a loop, but the syntax is concise
- What are the different comprehensions available in python? #card
	- List comprehensions
	- Dictionary comprehension
	- Set comprehensions
- How to create list comprehension? #card
	- It is used to generate a list with some elements in it
	- We start with a list as in example below
	- ```python
	  numbers = [ 1, 2, 3, 4 ,5]
	  s = [ number ** 2 for number in numbers]
	  ```
	- ![image.png](../assets/image_1790165412491_0.png){:height 252, :width 488}
	-
	- in general  `li = [expression for item in iterable if condition]` . the if and the condition are optional and acts like a filter
	- Comprehensions are actually functions. It builds up and returns the calculated result
	- To create a list of squares of even numbers
	- ```python
	  numbers = [ 1 ,2 ,3 ,4 ,5]
	  squares = [ number ** 2 for number in numbers if number % 2 == 0]
	  
	  ```
	-
- How to create the Dictionary and Set comprehensions? #card
	- The process and the syntax is similar to the List comprehension. Except that the curly braces is used
	- for dictionary comprehensions the syntax is
	- ```python
	  s = {key_expression :value_expression for item in items if condition_expression}
	  ```
	- ```python
	  widgets = ['widget1' ,'widget2' , 'widget3']
	  sales = [ 10,0,20]
	  d = { widgets[i] : sales[i] for i in range(len(widgets)) if sales[i] > 0}
	  ```
	- For set comprehension we just have the values and no keys
	- ```python
	  s = { expr1 for item in items if condition}
	  ```
	-