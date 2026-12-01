- The `argparse` module is the standard Python library for writing user-friendly command-line interfaces. It automatically handles parsing input arguments, validating datatypes, and generating a professional `--help` menu.
- Here is a complete, step-by-step guide to setting up and using `argparse`.
- import argparse
  
  def main():
- # 1. Initialize the parser
    parser = argparse.ArgumentParser(
        description="A script to process CSV data and export results."
    )
- # 2. Add arguments
- # Positional argument (Required)
    parser.add_name = parser.add_argument(
        "input_file", 
        type=str, 
        help="Path to the input CSV file"
    )
- # Optional argument with a default value
    parser.add_argument(
        "-o", "--output", 
        type=str, 
        default="output.csv", 
        help="Path to the output file (default: output.csv)"
    )
- # Optional integer argument
    parser.add_argument(
        "-b", "--batch-size", 
        type=int, 
        default=64, 
        help="Batch processing size (default: 64)"
    )
- # Flag/Boolean switch (True if provided, False otherwise)
    parser.add_argument(
        "-v", "--verbose", 
        action="store_true", 
        help="Enable verbose logging output"
    )
- # 3. Parse the arguments
    args = parser.parse_parse = parser.parse_args()
- # 4. Use the arguments in your program
    print(f"📂 Processing file: {args.input_file}")
    print(f"💾 Saving to: {args.output}")
    print(f"⚙️  Batch size: {args.batch_size}")
    
    if args.verbose:
        print("🔍 Verbose mode is ON.")
  
  if __name__ == "__main__":
    main()
-
- ### 🛠️ Common Patterns You will Need
	- #### 1. True/False Flags (`action='store_true'`)
		- Instead of making the user type `--verbose True`, you can configure a "flag" that becomes `True` simply by being present:
		- python
		- ```
		  ```
		- parser.add_argument('--clean', action='store_true', help="Clean temp files")
		- ```
		  ```
			- **Command:** `python script.py --clean` $\rightarrow$ `args.clean` is `True`.
			- **Command:** `python script.py` $\rightarrow$ `args.clean` is `False`.
	- #### 2. Restricting Choices (`choices=[...]`)
		- If you only want to accept specific strings, use `choices`:
		- python
		- ```
		  ```
		- parser.add_argument(
			- "--mode",
			- choices=["train", "predict", "evaluate"],
			- default="train",
			- help="Execution mode"
		- )
		- ```
		  ```
			- If a user tries to run `python script.py --mode wrong`, Python will immediately reject it and display a clean error listing the valid options.
	- #### 3. Handling Required Optional Arguments (`required=True`)
		- Normally, arguments starting with dashes (`-` or `--`) are optional. If you want a dashed argument to be strictly required, use `required=True`:
		- python
		- ```
		  ```
		- parser.add_argument("-k", "--api-key", required=True, help="API Key is required")
		- ```
		  ```
		- ---
- ### 💻 How to Run It
	- #### Run in Terminal / Command Prompt:
		- bash
		- ```
		  ```
		- python process_data.py my_data.csv --output results.csv --batch-size 128 --verbose
		- ```
		  ```
	- #### Run inside Jupyter Notebook (via `%run`):
		- You can run it inside your Jupyter workspace and pass arguments just like the terminal:
		- python
		- ```
		  ```
		- %run process_data.py my_data.csv -o results.csv -b 128 --verbose
		- ```
		  ```
	- #### Get help menu automatically:
		- If you run your script with `-h` or `--help`, Python will automatically output a clean, formatted CLI manual:
		- bash
		- ```
		  ```
		- python process_data.py --help
		- ```
		  ```
		- **Output:**
		- text
		- ```
		  ```
		- usage: process_data.py [-h] [-o OUTPUT] [-b BATCH_SIZE] [-v] input_file
		- A script to process CSV data and export results.
		- positional arguments:
			- input_file            Path to the input CSV file
		- options:
			- -h, --help            show this help message and exit
			- -o OUTPUT, --output OUTPUT
				- Path to the output file (default: output.csv)
			- -b BATCH_SIZE, --batch-size BATCH_SIZE
				- Batch processing size (default: 64)
			- -v, --verbose         Enable verbose logging output
		- ```
		  ```
		- ---
- ### ⚠️ Pitfall Warning
	- Do not name your variable starting with a dash in Python code. `argparse` automatically strips the dashes and converts hyphens to underscores.
		- `--batch-size` is accessed in code as `args.batch_size`
		- `-o`, `--output` is accessed in code as `args.output`
		-