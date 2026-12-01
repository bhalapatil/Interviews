- import csv
- # 1. Your list of dictionaries (each dict represents a row)
  data = [
    {"name": "Alice", "age": 28, "city": "Bengaluru"},
    {"name": "Bob", "age": 34, "city": "Mumbai"},
    {"name": "Charlie", "age": 22, "city": "Delhi"}
  ]
- # 2. Define the header/column names (must match the keys in your dictionaries)
  fieldnames = ["name", "age", "city"]
- # 3. Specify the output file path
  output_file = "users.csv"
- # 4. Open the file and write the data
  with open(output_file, mode="w", newline="", encoding="utf-8") as f:
- # Create the DictWriter object
    writer = csv.DictWriter(f, fieldnames=fieldnames)
- # Write the header row (column names)
    writer.writeheader()
- # Write all the rows at once
    writer.writerows(data)
  
  print(f"🎉 Successfully wrote {len(data)} rows to {output_file}")