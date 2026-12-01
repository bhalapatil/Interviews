- what is an iterable? #card
	- an iterable is something that can be iterated over. We can take one element, then the next, then the next until we have covered all the eleents
- Give some example of iterable types? #card
	- sequence type using the positional ordering such as list and arrays
	- dictionaries - using the keys or insert order
	- set - there is no fixed order
- What are the two concepts - iterable and the iterator? #card
	- The iterable is the collection of object over which we can iterate
	- The iterator is the one that is making a request for the next element
- What is the functionality of the iterator? #card
	- It gives us the next item
	- keeps track of what it's given so far (so it does not give us the same element twice)
	- informs us when there's nothing left for it to give us
- How are iterables and iterators related? #card
	- the iterables generally do not know how to iterate
	- The iterables however can create and return an iterator. This is done by implementing the `__iter__()` method by the iterable. The iterator can be also obtained by calling the iter() function
	- the iterator implements the `__next__` method that returns the next object. The `next(iterator)` can also be used to get the next object
	- When iterator reaches the end it raises a StopIteration exception
- Can you reuse an iterator that has exhausted all the elements? #card
	- No, it cannot be reused. To iterate over the iterable again a new iterator must be created and the iteration started again
- How does the for loop use the iterator? #card
	- ```python
	  l = [ 1 ,2 ,3, 4 ,5]
	  
	  iterator = iter(l)
	  try:
	    while True:
	      print(next(iterator))
	   	
	  except StopIteration:
	    pass
	    
	  ```
- range(num) is a lazy iterable but not an iterator
-