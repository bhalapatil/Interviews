## Introduction
	- API stands for Application programming interface
	- One software interacts with the other using the API also called an interface of the application. The internal details of how the work is done is hidden and irrelevant
	- Python class exposes an API - methods and properties that are exposed
	- When the applications are over the network or in the cloud. then the API is exposed via the http(s)
	- The http has different methods or verb
		- GET request: To fetch the data `GET https://www.google.com/path/to/page.html`. The response can be other than a web page ex: JSON
		- POST method for sending the data
- ## REST API
	- Special type of API and they are different in how they are implemented and how they behave
	- Calls are independent of each other .i.e, stateless
	- Many times the state information is needed
	- Authentication/Authorization
		- REST PAI are generaly secured and need to be authenticated
		- This is done using a secret token in the request and passed in the header. It is another bucket of key value pairs along with the request
	- Authorization is about what can you do. Permission on the resources like the read
	- API data format
		- JSON or XML
	- ![image.png](../assets/image_1792566543919_0.png){:height 402, :width 476}
	- ![image.png](../assets/image_1792566705402_0.png){:height 465, :width 480}
	- ![image.png](../assets/image_1792566936944_0.png){:height 311, :width 487}
		-
- # request library
	- a module library for makin the http requests but it a low level interace
	- 3rd party library - request
	- documentation is `https://requests.readthedocs.io/en/master`
	- ## Making request
		- all standard/methods/verbs are implented as function
		- ```python
		  requests.get(..)
		  requests.post()
		  requests.put()
		  ```
		- The common arguments to these function
			- url - the url request will be sent to/
			- params - query parameters are passed as a dictionary.. key/value
			- json - json sent in the request (usually for POSt and PUT etc)
			- headers - dict of key and value pairs
	- ## Receiving the reponse
		- The result of making a request is a Response object
		- The Response object has the following properties
			- status_code : eq 200, 403
			- reason OK ,Forbidden
			- text : content of the response
			- json  : contains the json data deserialized JSON and so a dict. Reading this property if no JSON is present raises a ValueError
			- headers : some info ex how long it took to process the query. May be useful. dict again
			- cookies : cookier received from server. To maintain some state information
			- Example of using the request
			- ```python
			  import requests
			  response = requests.get(url ="https://www.google.com/search" , 
			                         params= {'q' : 'python http requests' , 'num' : 5})
			  
			  print(response.status_code)
			  print(response.reason)
			  print(response.text) # html
			  
			  
			  ```
			-
			-
			-
		-
		-
		-
		-