-
- ---
- title: Demo
- marimo-version: 0.23.8
- width: medium
- ---
- ```python {.marimo}
  ```
- ```python {.marimo}
  import marimo as mo
  ```
- ```python {.marimo}
  try:
      10 / 2
  except:
      print('Zero division exception occured')
  finally:
      print('finally ran')
  ```
- ```python {.marimo}
  try:
      10 / 0
  except:
      print('Zero division exception occured')
  finally:
      print('finally ran')
  ```
- The finally is executed even when the function exits as below
- ```python {.marimo name="*my_func"}
  def my_func():
      try:
          10 /0
      except:
          print("Exception occured")
          return
      finally:
          print("Finally ran")
  ```
- ```python {.marimo}
  my_func()
  ```
- the common use case is to open and close the file in finally section
- ```python {.marimo}
  try:
      print("Opening the file...")
      f = open("test.txt", 'w')
      a = 1/ 0 #create exception
  finally:
      print('closing the file')
      f.close()
  ```
- the context managr protocal automates the process. The enter method is simple but the exit method needs to know about the excepition that occurs.
- In the example below note that the object f is available outside the with since the with does not have a scope of its own and is operating in the global scope. So the variables created inside the with block are in the global scope
- ```python {.marimo}
  with open('test.txt','w') as f1:
      print('inside with: file closed:' , f1.closed)
  print('outside with: file closed' , f1.closed)
  ```
- In the code below the function exits but the file object created inside the function is still available as its returned. But the file given the file handle is closed
- ```python {.marimo name="*fun2"}
  def fun2():
      with open('test.txt' , 'w') as filer:
          print('inside the with .. filer closed:' , filer.closed)
          return filer
      print('This is never executed')
  ```
- ```python {.marimo}
  filer1 = fun2()
  ```
- ```python {.marimo}
  filer1.closed
  ```
- ```python {.marimo}
  ```
-