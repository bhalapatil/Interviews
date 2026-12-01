- What are generators? #card
	- Generators are iterators and hence implement the next method
	- They calculate and hand out elements one at a time as requested
- How to define the generators? #card
	- The syntax is similar to the comprehensions. The paranthesis is used
	- ```python
	  ( i ** 2 for i in range(5))
	  ```
	- the generators use **Lazy generation** concept
	- the elements are not calculated until requested
	- They can be only used once
- What are advantages of using generator? #card
	- memory efficiency
	- Ex : Take a row from a file, transform it and write to another file
	- This avoids loading the entire file into memory
	- Performance: I need to read a few elements and not read the entire thing
- What are disadvantages of generators? #card
	- They are one-time use
	- not useful if you need to iterate the elements many number of time
- What are the different methods of creating generators? #card
	- using the generator expressions
	- using the yield keyword with functions
- What is the difference between `yield` and `yield from` in python generators? #card
	-
	- ## `yield` vs `yield from`
		- The easiest way to remember it:
		- |  | `yield` | `yield from` |
		  | --- | --- | --- |
		  | Purpose | Produce a value | Delegate to another iterable/generator |
		  | Example | `yield 10` | `yield from [10, 20, 30]` |
		  | Produces | One value | Multiple values |
		  | Delegates control? | No | Yes |
		- For example:
		- ```
		  `def a():     yield [1, 2, 3]`
		  ```
		- This produces **one value**:
		- ```
		  `[1, 2, 3]`
		  ```
		- Whereas:
		- ```
		  `def b():     yield from [1, 2, 3]`
		  ```
		- produces **three values**:
		- ```
		  `1 2 3`
		  ```
		- That's probably the most important distinction.
- How to read all the entries of the generator and convert into a list?
	- use the list constructor or use the unpack argument operator
	- ```python
	  l1 - list(gen_obj)
	  l2 = [*gen_obj]
	  ```
-