# Python Beginners

This repository is a beginner-friendly Python learning outline. Most of the teaching materials live inside [`py_be/`](./py_be), where each topic is explained in a separate lesson file with examples you can read and run.

The structure already contains the core path for a beginner: starting Python, understanding basic syntax, working with data, writing functions, handling files, using SQLite, and seeing a simple GUI example.

## Course Outline

### 1. Getting Started
- [Chapter 1: Getting Started with Python](./py_be/getting_started/README.md)
  - What Python can do
  - Setup and installation
  - Important beginner notes

### 2. Core Concepts
- [Core concepts: `print()`, comments, variables, and input](./py_be/core_concepts_explanation.py)
- [User input lesson](./py_be/input.py)
- [User input notes in Markdown](./py_be/input_explaination.md)
- [Built-in data types](./py_be/data_types_explanation.py)

Topics covered:
- Printing output with `print()`
- Writing comments
- Creating and reassigning variables
- Collecting user input with `input()`
- Converting user input to `int` and `float`
- Understanding strings, numbers, booleans, sequences, dictionaries, sets, and binary types

### 3. Operators
- [Operators explanation](./py_be/operators_explanation.py)

Topics covered:
- Arithmetic operators
- Logical operators
- Comparison operators
- Assignment operators
- Bitwise operators
- Identity operators

### 4. Flow Control
- [Flow control: `if`, `try...except`, and loops](./py_be/flow_control_explanation.py)
- [Dedicated loops lesson](./py_be/loops_explanation.py)

Topics covered:
- `if`, `elif`, and `else`
- Nested conditions
- Error handling with `try...except`
- `for` loops
- `while` loops
- `break` and `continue`

### 5. Data Structures
- [Data structures explanation](./py_be/data_structures_explanation.py)

Topics covered:
- Lists
- Tuples
- Dictionaries
- Sets
- Tuple unpacking
- Named tuples
- Common operations like add, remove, update, and iterate

### 6. Functions
- [Functions explanation](./py_be/functions_explanation.py)
- [Deeper dive into lambda functions](./py_be/lambda_functions_explanation.py)

Topics covered:
- Defining functions with `def`
- Parameters and arguments
- Return values
- Default arguments
- Keyword arguments
- `*args` and `**kwargs`
- Lambda functions
- Using lambda with `sorted()`, `map()`, and `filter()`

### 7. File Handling
- [File handling explanation](./py_be/file_handling_explanation.py)

Topics covered:
- Opening files with `open()`
- Using `with`
- Reading files with `read()`, `readlines()`, and iteration
- Writing and appending to files
- Understanding file modes like `r`, `w`, `a`, and `r+`

Related sample files:
- [Example text file](./py_be/example.txt)
- [Backend text file sample](./py_be/file_back_end.txt)
- [victor.txt](./py_be/victor.txt)
- [writer.txt](./py_be/writer.txt)
- [year.txt](./py_be/year.txt)

### 8. Databases
- [SQLite lesson with `sqlite3`](./py_be/database_sqlite3_explanation.py)

Topics covered:
- Connecting to a SQLite database
- Creating a table
- Inserting records
- Querying data
- Updating rows
- Deleting rows
- Closing the database connection

Related database files:
- [example.db](./py_be/example.db)
- [new_db.db](./py_be/new_db.db)

### 9. GUI Development
- [CustomTkinter GUI example](./py_be/gui_customtkinter_explanation.py)

Topics covered:
- Installing `customtkinter`
- Creating a main window
- Adding labels, entries, frames, and buttons
- Handling button click events
- Running a GUI app with `mainloop()`

### 10. Practice and Scratch Files

These files look like practice work, experiments, or rough classroom exercises:

- [assignment.py](./py_be/assignment.py)
- [test.py](./py_be/test.py)
- [db_test.py](./py_be/db_test.py)
- [tryy.py](./py_be/tryy.py)
- [year.py](./py_be/year.py)
- [eg.php](./py_be/eg.php)

They can still be useful for beginners because they show trial-and-error coding, partial exercises, and simple experiments with topics like loops, functions, files, and databases.

## Recommended Learning Order

If you are using this repository as a beginner roadmap, follow this order:

1. [Getting Started](./py_be/getting_started/README.md)
2. [Core Concepts](./py_be/core_concepts_explanation.py)
3. [Input Practice](./py_be/input.py)
4. [Data Types](./py_be/data_types_explanation.py)
5. [Operators](./py_be/operators_explanation.py)
6. [Flow Control](./py_be/flow_control_explanation.py)
7. [Loops](./py_be/loops_explanation.py)
8. [Data Structures](./py_be/data_structures_explanation.py)
9. [Functions](./py_be/functions_explanation.py)
10. [Lambda Functions](./py_be/lambda_functions_explanation.py)
11. [File Handling](./py_be/file_handling_explanation.py)
12. [SQLite Databases](./py_be/database_sqlite3_explanation.py)
13. [GUI Development](./py_be/gui_customtkinter_explanation.py)

## Repository Map

### Main teaching files
- [`py_be/getting_started/README.md`](./py_be/getting_started/README.md)
- [`py_be/core_concepts_explanation.py`](./py_be/core_concepts_explanation.py)
- [`py_be/input.py`](./py_be/input.py)
- [`py_be/input_explaination.md`](./py_be/input_explaination.md)
- [`py_be/data_types_explanation.py`](./py_be/data_types_explanation.py)
- [`py_be/operators_explanation.py`](./py_be/operators_explanation.py)
- [`py_be/flow_control_explanation.py`](./py_be/flow_control_explanation.py)
- [`py_be/loops_explanation.py`](./py_be/loops_explanation.py)
- [`py_be/data_structures_explanation.py`](./py_be/data_structures_explanation.py)
- [`py_be/functions_explanation.py`](./py_be/functions_explanation.py)
- [`py_be/lambda_functions_explanation.py`](./py_be/lambda_functions_explanation.py)
- [`py_be/file_handling_explanation.py`](./py_be/file_handling_explanation.py)
- [`py_be/database_sqlite3_explanation.py`](./py_be/database_sqlite3_explanation.py)
- [`py_be/gui_customtkinter_explanation.py`](./py_be/gui_customtkinter_explanation.py)

### Existing outline files
- [`py_be/README.md`](./py_be/README.md)
- [`py_be/GEMINI.md`](./py_be/GEMINI.md)

## How To Use This Repo

- Read the topic file for the lesson you are learning.
- Run the Python examples one topic at a time.
- Compare the polished explanation files with the practice files to see both the lesson version and the experiment version.
- Use the sample `.txt` and `.db` files to understand what file and database scripts create.

## Notes

- The folder name is currently `python_begginers`, but the content is clearly intended to be a Python beginners outline.
- Some files are clean lesson materials, while others are informal practice files. That mix is normal for a teaching repository.
- A few files contain spelling variations like `begginers` and `input_explaination`, but the links above point to the exact existing filenames so navigation works correctly.
