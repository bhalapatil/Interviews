- What is the python unittest framework? Also called pyunit
	- Python's built-in **`unittest`** framework (sometimes referred to as PyUnit) is a robust, object-oriented testing library inspired by Java's JUnit. It provides a structured environment for writing, organizing, and executing automated tests.
	-
- What are the key features of the unit test module?
	- ### 🌟 Key Features of Python's `unittest` Module
		- The `unittest` module is built around four core concepts that support a clean testing lifecycle:
			- 1.  **Test Case (`unittest.TestCase`)**
				- The smallest unit of testing. It checks for a specific response to a particular set of inputs.
				- By subclassing `unittest.TestCase`, you gain access to a rich set of **assertion methods** (e.g., `assertEqual()`, `assertTrue()`, `assertRaises()`, `assertAlmostEqual()`) to validate your code's behavior.
			- 2.  **Test Fixtures (`setUp` and `tearDown`)**
				- Allows you to prepare the environment before a test runs and clean it up afterward.
				- `setUp()` / `tearDown()` run **before and after every single test method**.
				- `setUpClass()` / `tearDownClass()` run **once** for the entire class (highly useful for database connections or opening files).
			- 3.  **Test Suite (`unittest.TestSuite`)**
				- A collection of test cases or other test suites. It is used to group tests that should be executed together.
			- 4.  **Test Runner (`unittest.TextTestRunner`)**
				- The engine that coordinates the execution of tests and provides the output/results (either in the terminal or as a formatted report).
			- 5.  **Test Discovery**
				- `unittest` can automatically find and run all test files in a project directory if they follow a naming convention (typically `test_*.py`).
-
- How to filter for tests from the command line?
	- You don't need to run your entire test suite every time. `unittest` provides a powerful **`-k` (pattern matching)** command-line argument that lets you filter and run only specific test classes or individual test methods.
	- #### 1. Filter by Test Method Name
		- If you only want to run tests that have the word "login" in their name:
		-
		- ```
		  python -m unittest -k login
		  ```
	- #### 2. Filter by Test Class Name
		- If you want to run all test methods inside a specific test class (e.g., `TestUserRegistration`):
		- `python -m unittest -k TestUserRegistration
	- #### 3. Complex Filtering (Wildcards and Substrings)
		- The `-k` flag matches substrings case-sensitively. You can target specific files, classes, or methods directly:
		- Run 'test_validation' inside the 'TestDatabase' class
			- `python -m unittest -k TestDatabase.test_validation`
			- #### 4. Standard Direct Path Syntax (No pattern matching)
				- If you prefer not to use pattern matching, you can specify the exact import path of the test you want to run:
				- bash
				- ```
				  ```
- How to run a specific method in a test class
	- Structure: python -m unittest module.ClassName.method_name
		- `python -m unittest tests.test_auth.TestLogin.test_successful_login`
		- ---
		- ### 🛠️ Quick Cheat Sheet: Common Command Line Flags
			- | Flag | What it does | Example |
			  | --- | --- | --- |
			  | **`-v`** (Verbose) | Shows detailed test progress (displays the name and status of each test). | `python -m unittest -v` |
			  | **`-f`** (Failfast) | Stops the test run immediately upon encountering the first failure or error. | `python -m unittest -f` |
			  | **`-b`** (Buffer) | Buffers standard output (`stdout`) and standard error (`stderr`) during test runs. If a test passes, its print statements are discarded; if it fails, they are shown. | `python -m unittest -b` |
			  | **`discover`** | Automatically finds and runs tests from the current directory. | `python -m unittest discover` |