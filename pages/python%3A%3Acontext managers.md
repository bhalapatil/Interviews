- How is the try..finally..executed? #card
	- the try..finally...section. In this the finally is always executed , even if there is an exception in the except bloci. It is also executed even if there is a return within the try or except block
- What is the pattern in which the context managers are useful? #card
	- create some object
		- do some work with that object
	- clean up the object after we're done using it
	- We want to make this easy by automatic cleanup after we are done using the object
- What is the general syntax of using the context manager?
	- ```python
	  with context as obj_name:
	    # with block (can use obj_nane)
	  
	  # after the with block, context is cleaned up automatically
	  ```
	- ```python
	  with open(filename) as f:  #entered the context
	    # file is open and it can read or written
	  # the file is closed after the block is completed
	  
	  ```
- Explain the context management protocol ? #card
	- This means that two special functions must be implemented by the class
	- `__enter__` : setup, and optionally return some object
	- `__exit__` : on exit of context manager
	- ```python
	  with CtxManager() as obj:
	    # do something
	  # done with context
	  
	  ```
	- the above code using the protocol is translated into
	- ```python
	  mgr = CtxManager()
	  obj = mgr.__enter__()
	  try:
	    # do something
	  finally:
	    mgr.__exit__()
	  ```
- What are some common use cases for context manager? #card
	- opening and closing a file
	- Lock-Release (enter and exit patter)
	- Change-Reset (change and then reset at the end)
	- Start - Stop (ex: Start a time when the activity is started and then stop timer on exit)
	- ![image.png](../assets/image_1790764115591_0.png)
	- ![image.png](../assets/image_1790764131003_0.png)
	-
- Give some examples to show that the finally is called  in all the circumstances? #card
	- ```python
	  try:
	      10 / 2
	  except:
	      print('Zero division exception occured')
	  finally:
	      print('finally ran')
	      
	  ```
	- ```python
	  # the finally will be execued even when there is an exception
	  try:
	      10 / 0
	  except:
	      print('Zero division exception occured')
	  finally:
	      print('finally ran')
	  ```
	- the finally will be execute even the function returns
	-
- How to create a class with features of  context manager? #card
	- ```python
	  class MyContextWithSuppress:
	      def __init__(self):
	          print("Executing init")
	          self.obj = None
	  
	      def __enter__(self):
	          print("Executing enter")
	          self.obj = " The return object"
	          return self.obj
	  
	      def __exit__(self, exc_type, exc_value , exc_tb):
	          print("Executing exit method")
	          if exc_type:
	              print(f" exception occured {exc_type} value: {exc_value}")
	          return True # the exception is not bubbled up 
	  ```
	- ```python
	  ctxsupper = MyContextWithSuppress()
	  with ctxsupper as obj1:
	      print('inside the with block' , obj1)
	      raise ValueError("custom message")
	  ```
	- The below code has a resource that is managed by the Resource manager. The resource manager provides the context management features
	- ```python
	  class ResourceManager:
	      def __init__(self, name):
	          self.name = name
	          self.resource = None
	  
	      def __enter__(self):
	          self.resource = Resource(self.name)
	          self.resource.state = 'created'
	          return self.resource
	  
	      def __exit__(self , exc_type , exc_value , exc_tb):
	          print('Exiting the context')
	          self.resource.state = 'destroyed'
	          if exc_type:
	              print('Got exception')
	          return False
	  ```
	- ```python
	  with ResourceManager('spam') as res:
	      print(f"resource state {res.state}")
	  print(f"resource state {res.state}")
	  ```
	- for the detailed output see the demo.py (marimo notebook) under the python\context_managers folder
- What is the issue with using context managers and lazy iterators? #card
	- When using lazy iterators we should ensure that the resource does not get closed. For example if using a lazy iterator we should use the `yield from` the iterator so that the context manager does not exit out and the function is paused
	- ```python
	  import csv
	  
	  def read_data():
	      with open('test.txt') as f:
	          yield from csv.reader(f , delimiter = ',' , quotechar ='"')
	          
	  
	  ```
	- In the function above the csv.reader is lazy iterator and the yield from should be used to ensure that the context does not close and the file handle being used in the csv.reader function does not get closed
- Give an example of using the context manager and the iterator protocol ? #card
	- ```python
	  class DataIterator:
	      def __init__(self,fname):
	          self._fname = fname
	          self._f = None
	  
	      #implement the iterator protocal
	      def __iter__(self):
	          return self
	  
	      def __next__(self):
	          row = next(self._f)
	          return row.strip('\n').split(',')
	  
	      # implement the iterator protocol
	      def __enter__(self):
	          self._f = open(self._fname)
	          return self
	  
	      def __exit__(self, exc_type, exc_value,exc_tb):
	          if not self._f.closed:
	              self._f.close()
	          return False
	  ```
- Additional use cases
	- Pattern : Open - Close - ex open a file or socket and close them
	- start - stop pattern : perform database operations and then commit or rollback a transaction
	- start a time and stop a timer
	- lock and release - lock a resource and release a resource
	- redirect stdout to a file
		- perform some operations that write to stdout and then reset stdout to original value
	-