# Python Exam Notes: UNIT III & UNIT IV

## UNIT III: Reading and Writing Files & Organizing Files

---

## Part 1: Files and File Paths

### Theory Overview

A **file** is a named sequence of data stored on disk. Understanding file paths is fundamental to file operations in Python because they tell the operating system exactly where a file is located.

#### Key Concepts:

**1. What is a File Path?**
- A file path is a string representing the location of a file in the file system
- Two types: **Absolute paths** (complete path from root) and **Relative paths** (path relative to current directory)

**Absolute Path Example:**
- Windows: `C:\Users\student\Documents\notes.txt`
- Linux/Mac: `/home/student/Documents/notes.txt`

**Relative Path Example:**
- `./notes.txt` (current directory)
- `../documents/notes.txt` (parent directory)

**2. File Extensions:**
- `.txt` - Plain text
- `.csv` - Comma-separated values
- `.json` - JavaScript Object Notation
- `.xlsx` - Excel spreadsheet
- `.pdf` - Portable Document Format

**3. Directory vs File:**
- **Directory (Folder)**: Contains other files and directories
- **File**: Contains data/information

---

## Part 2: The os.path Module

### Theory and Purpose

The `os.path` module provides functions to work with file paths in a way that's compatible with different operating systems (Windows, Linux, Mac). This is crucial because file path separators differ between OS (backslash `\` on Windows, forward slash `/` on Unix).

### Why Use os.path?

Instead of hardcoding paths with `\` or `/`, `os.path` automatically uses the correct separator for your OS. This makes code portable.

### Important os.path Functions:

#### 1. **os.path.join()**
**Theory:** Joins path components intelligently, automatically using the correct separator.

```python
import os

# Instead of: "C:\\Users\\student\\Documents\\notes.txt"
# Use this:
path = os.path.join('C:\\Users', 'student', 'Documents', 'notes.txt')
print(path)  # Output: C:\Users\student\Documents\notes.txt (on Windows)
```

**Example Use Case:** Building file paths dynamically
```python
import os
home_dir = os.path.expanduser('~')
file_path = os.path.join(home_dir, 'Desktop', 'myfile.txt')
print(file_path)  # Automatically works on Windows, Mac, Linux
```

#### 2. **os.path.abspath()**
**Theory:** Converts a relative path to an absolute path.

```python
import os

# If current directory is C:\Users\student
relative_path = "documents/notes.txt"
absolute_path = os.path.abspath(relative_path)
print(absolute_path)  # Output: C:\Users\student\documents\notes.txt
```

#### 3. **os.path.basename() and os.path.dirname()**
**Theory:** Extract the filename or directory name from a path.

```python
import os

full_path = "/home/student/documents/notes.txt"

# Get just the filename
filename = os.path.basename(full_path)
print(filename)  # Output: notes.txt

# Get just the directory
directory = os.path.dirname(full_path)
print(directory)  # Output: /home/student/documents
```

#### 4. **os.path.exists()**
**Theory:** Checks if a file or directory exists.

```python
import os

if os.path.exists('myfile.txt'):
    print("File exists!")
else:
    print("File not found!")
```

#### 5. **os.path.isfile() and os.path.isdir()**
**Theory:** Determine if a path is a file or directory.

```python
import os

path = "C:\\Users\\student\\Documents"

if os.path.isfile(path):
    print("It's a file")
elif os.path.isdir(path):
    print("It's a directory")
```

#### 6. **os.path.getsize()**
**Theory:** Returns the file size in bytes.

```python
import os

file_path = "myfile.txt"
size = os.path.getsize(file_path)
print(f"File size: {size} bytes")
```

---

## Part 3: The File Reading/Writing Process

### Theory Overview

File operations in Python follow a fundamental process:
1. **Open** the file
2. **Read/Write** data
3. **Close** the file

### Why Close Files?

Closing files releases system resources and ensures all data is written properly. If you don't close a file, data might be lost or the file could become corrupted.

### File Modes

| Mode | Purpose |
|------|---------|
| `'r'` | Read (default) - file must exist |
| `'w'` | Write - creates new file or overwrites existing |
| `'a'` | Append - adds to end of file |
| `'r+'` | Read and Write |
| `'b'` | Binary mode (e.g., `'rb'`, `'wb'`) |

### Method 1: Traditional open/close

```python
# Open file
file = open('notes.txt', 'r')

# Read content
content = file.read()  # Reads entire file
print(content)

# Close file
file.close()
```

**Theme Importance**: Always close files to prevent resource leaks!

### Method 2: Using `with` statement (RECOMMENDED)

**Theory:** The `with` statement automatically closes the file, even if an error occurs. This is more reliable.

```python
# File automatically closes after this block
with open('notes.txt', 'r') as file:
    content = file.read()
    print(content)
# File is automatically closed here
```

### Reading Methods:

**1. read() - Read entire file**
```python
with open('notes.txt', 'r') as file:
    content = file.read()  # Returns entire file as string
    print(content)
```

**2. readline() - Read one line**
```python
with open('notes.txt', 'r') as file:
    line1 = file.readline()  # Reads first line with \n
    line2 = file.readline()  # Reads second line with \n
    print(line1)
    print(line2)
```

**3. readlines() - Read all lines as list**
```python
with open('notes.txt', 'r') as file:
    lines = file.readlines()  # Returns list of strings
    for line in lines:
        print(line.strip())  # Remove \n character
```

**4. Loop through file (most efficient)**
```python
with open('notes.txt', 'r') as file:
    for line in file:  # Iterates line by line
        print(line.strip())
```

### Writing Methods:

**1. write() - Write string to file**
```python
with open('output.txt', 'w') as file:
    file.write('Hello, World!\n')
    file.write('Second line\n')
```

**2. writelines() - Write list of strings**
```python
lines = ['First line\n', 'Second line\n', 'Third line\n']

with open('output.txt', 'w') as file:
    file.writelines(lines)
```

**3. Append to file**
```python
with open('notes.txt', 'a') as file:  # 'a' for append
    file.write('New line added\n')
```

### Practical Example: Processing Text Files

```python
# Read a CSV-like file and process it
with open('student_grades.txt', 'r') as input_file:
    with open('student_grades_processed.txt', 'w') as output_file:
        for line in input_file:
            student_data = line.strip().split(',')
            name = student_data[0]
            grade = int(student_data[1])
            
            # Process data
            if grade >= 70:
                status = 'Pass'
            else:
                status = 'Fail'
            
            # Write to output
            output_file.write(f'{name},{grade},{status}\n')
```

---

## Part 4: Saving Variables with the shelve Module

### Theory Overview

The **shelve module** is Python's way of pickling objects and storing them in a persistent dictionary-like file. Unlike plain text files, shelve allows you to save Python objects directly (lists, dictionaries, custom objects) and retrieve them later.

### Why Use Shelve?

- Store complex Python objects, not just text
- No need to parse/format data manually
- Objects are automatically serialized and deserialized

### Key Concepts:

**1. Creating and Writing to a Shelf**

```python
import shelve

# Create/open a shelf file (creates shelf_file.db)
shelf = shelve.open('myshelf')

# Store Python objects
shelf['name'] = 'John'
shelf['age'] = 20
shelf['grades'] = [85, 90, 88, 92]
shelf['student_info'] = {'name': 'John', 'major': 'Computer Science'}

# Close the shelf
shelf.close()
```

**Important:** The shelf file persists on disk and can be reopened later.

**2. Reading from a Shelf**

```python
import shelve

# Open existing shelf
shelf = shelve.open('myshelf')

# Access stored data
print(shelf['name'])  # Output: John
print(shelf['grades'])  # Output: [85, 90, 88, 92]
print(shelf['student_info'])  # Output: {'name': 'John', 'major': 'Computer Science'}

shelf.close()
```

**3. Checking if Key Exists**

```python
import shelve

shelf = shelve.open('myshelf')

if 'name' in shelf:
    print(shelf['name'])
else:
    print('Key not found')

shelf.close()
```

**4. Updating Shelf Data**

```python
import shelve

shelf = shelve.open('myshelf')

# Modify existing data
shelf['age'] = 21
shelf['grades'].append(95)

shelf.close()  # Save changes
```

### Practical Example: Student Database

```python
import shelve

def save_student(student_id, name, major, gpa):
    """Save student information to shelf"""
    shelf = shelve.open('student_db')
    shelf[student_id] = {
        'name': name,
        'major': major,
        'gpa': gpa,
        'courses': []
    }
    shelf.close()

def retrieve_student(student_id):
    """Retrieve student information"""
    shelf = shelve.open('student_db')
    if student_id in shelf:
        student = shelf[student_id]
        shelf.close()
        return student
    shelf.close()
    return None

def add_course(student_id, course_name):
    """Add course to student"""
    shelf = shelve.open('student_db')
    if student_id in shelf:
        shelf[student_id]['courses'].append(course_name)
    shelf.close()

# Usage
save_student('S001', 'Alice', 'Computer Science', 3.8)
save_student('S002', 'Bob', 'Mathematics', 3.6)

add_course('S001', 'Python Programming')
add_course('S001', 'Data Structures')

student = retrieve_student('S001')
print(student)
# Output: {'name': 'Alice', 'major': 'Computer Science', 'gpa': 3.8, 'courses': ['Python Programming', 'Data Structures']}
```

---

## Part 5: Saving Variables with pprint.pformat()

### Theory Overview

The **pprint module** (pretty-print) is used to format complex data structures (lists, dictionaries) in a readable way. The `pformat()` function converts a data structure to a nicely formatted string that you can save to a file.

### Why Use pprint.pformat()?

- Makes complex data structures human-readable
- Perfect for saving structured data as text files
- Output can be evaluated back to get original data structure

### Key Concepts:

**1. Basic pformat() Usage**

```python
import pprint

# Complex data without pformat
data = {'students': [{'name': 'John', 'age': 20, 'grades': [85, 90, 88]}, {'name': 'Jane', 'age': 19, 'grades': [92, 95, 89]}]}

# Without pformat - messy
print(data)
# Output: {'students': [{'name': 'John', 'age': 20, 'grades': [85, 90, 88]}, {'name': 'Jane', 'age': 19, 'grades': [92, 95, 89]}]}

# With pformat - pretty!
formatted = pprint.pformat(data)
print(formatted)
# Output:
# {'students': [{'age': 20,
#                'grades': [85, 90, 88],
#                'name': 'John'},
#               {'age': 19,
#                'grades': [92, 95, 89],
#                'name': 'Jane'}]}
```

**2. Saving Formatted Data to File**

```python
import pprint

data = {
    'students': [
        {'name': 'John', 'age': 20, 'gpa': 3.8},
        {'name': 'Jane', 'age': 19, 'gpa': 3.9}
    ],
    'semester': 'Fall 2024'
}

# Save formatted data
with open('student_data.txt', 'w') as file:
    file.write(pprint.pformat(data))
```

**File contents (student_data.txt):**
```
{'semester': 'Fall 2024',
 'students': [{'age': 20, 'gpa': 3.8, 'name': 'John'},
              {'age': 19, 'gpa': 3.9, 'name': 'Jane'}]}
```

**3. Reading Formatted Data Back**

```python
# Read the formatted string
with open('student_data.txt', 'r') as file:
    content = file.read()

# Convert string back to dictionary
data = eval(content)  # Note: eval() works because pformat() output is valid Python
print(data)
```

### Practical Example: Configuration File

```python
import pprint

# Application configuration
config = {
    'database': {
        'host': 'localhost',
        'port': 5432,
        'username': 'admin'
    },
    'logging': {
        'level': 'INFO',
        'file': 'app.log'
    },
    'features': {
        'dark_mode': True,
        'notifications': True,
        'auto_save': False
    }
}

# Save configuration
with open('config.txt', 'w') as file:
    file.write(pprint.pformat(config))

print("Configuration saved!")

# Later, load configuration
with open('config.txt', 'r') as file:
    loaded_config = eval(file.read())

print(loaded_config['database']['host'])  # Output: localhost
```

### Comparison: shelve vs pprint.pformat()

| Feature | shelve | pprint.pformat() |
|---------|--------|-----------------|
| Save Python objects | Yes | Yes (as formatted string) |
| Human-readable | No | Yes |
| File size | Smaller (binary) | Larger (text) |
| Edit manually | No | Yes |
| Speed | Faster | Slower |
| Use case | Complex apps | Config files, logs |

---

## Part 6: The shutil Module

### Theory Overview

The **shutil module** (shell utilities) provides high-level file operations like copying, moving, and deleting files. It's more powerful than basic file operations.

### Why Use shutil?

- Handles entire directories, not just individual files
- Provides recursive operations
- Cross-platform compatibility

### Important Functions:

**1. shutil.copy() - Copy Files**

Theory: Creates an exact copy of a file

```python
import shutil

# Copy a file
shutil.copy('source.txt', 'destination.txt')

# Copy to directory (keeps original filename)
shutil.copy('notes.txt', '/home/student/Desktop/')
```

**2. shutil.copy2() - Copy with Metadata**

Theory: Like copy(), but preserves modification time and permissions

```python
import shutil

# Preserves original file's metadata
shutil.copy2('important.txt', 'backup.txt')
```

**3. shutil.move() - Move/Rename Files**

Theory: Moves file to new location (essentially cut and paste)

```python
import shutil

# Move file to different directory
shutil.move('myfile.txt', '/home/student/Documents/')

# Rename file
shutil.move('old_name.txt', 'new_name.txt')

# Move and rename
shutil.move('file.txt', '/home/student/Desktop/renamed_file.txt')
```

**4. shutil.copytree() - Copy Entire Directory**

Theory: Recursively copies a directory and all its contents

```python
import shutil

# Copy entire directory
shutil.copytree('/home/student/Projects/Python', 
                 '/home/student/Backup/Python_Backup')
```

**5. shutil.rmtree() - Delete Directory**

Theory: Recursively deletes a directory and all contents (BE CAREFUL!)

```python
import shutil

# Delete entire directory
shutil.rmtree('/home/student/temp')  # Deletes temp and everything inside
```

**Warning:** `rmtree()` is permanent and doesn't go to trash!

**6. shutil.disk_usage() - Check Disk Space**

Theory: Returns disk usage information

```python
import shutil

usage = shutil.disk_usage('/')
print(f"Total: {usage.total} bytes")
print(f"Used: {usage.used} bytes")
print(f"Free: {usage.free} bytes")
```

### Practical Example: File Backup System

```python
import shutil
import os
from datetime import datetime

def backup_directory(source_dir, backup_location):
    """Create timestamped backup of directory"""
    
    # Create timestamped folder name
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    backup_name = f"backup_{os.path.basename(source_dir)}_{timestamp}"
    
    # Full backup path
    full_backup_path = os.path.join(backup_location, backup_name)
    
    # Copy entire directory
    shutil.copytree(source_dir, full_backup_path)
    print(f"Backup created: {full_backup_path}")
    
    return full_backup_path

# Usage
backup_directory('/home/student/Projects', '/home/student/Backups')
```

---

## Part 7: Walking a Directory Tree

### Theory Overview

**Walking a directory tree** means traversing through a directory and all its subdirectories to perform operations on files. The `os.walk()` function generates a tree by walking through the directory.

### Why Walk Directory Trees?

- Process all files in nested folders
- Find files matching certain criteria
- Perform batch operations on multiple files

### os.walk() Function

Theory: Generates tuples of (directory path, subdirectories, filename list)

```python
import os

# Basic os.walk()
for dirpath, dirnames, filenames in os.walk('/home/student/Documents'):
    print(f"Currently in: {dirpath}")
    print(f"Subdirectories: {dirnames}")
    print(f"Files: {filenames}")
    print()
```

### Practical Example: Find All Python Files

```python
import os

def find_python_files(root_directory):
    """Find all .py files in directory tree"""
    python_files = []
    
    for dirpath, dirnames, filenames in os.walk(root_directory):
        for filename in filenames:
            if filename.endswith('.py'):
                full_path = os.path.join(dirpath, filename)
                python_files.append(full_path)
    
    return python_files

# Usage
files = find_python_files('/home/student/Projects')
for file in files:
    print(file)
```

**Example Output:**
```
/home/student/Projects/app.py
/home/student/Projects/utils/helpers.py
/home/student/Projects/utils/validators.py
/home/student/Projects/tests/test_app.py
```

### Example: Count Total Size of Files

```python
import os

def calculate_directory_size(root_directory):
    """Calculate total size of all files in directory"""
    total_size = 0
    
    for dirpath, dirnames, filenames in os.walk(root_directory):
        for filename in filenames:
            file_path = os.path.join(dirpath, filename)
            total_size += os.path.getsize(file_path)
    
    return total_size

# Usage
size = calculate_directory_size('/home/student/Documents')
size_mb = size / (1024 * 1024)  # Convert to MB
print(f"Total size: {size_mb:.2f} MB")
```

### Example: Copy All Text Files to New Location

```python
import os
import shutil

def copy_text_files(source_dir, destination_dir):
    """Copy all .txt files to destination"""
    
    if not os.path.exists(destination_dir):
        os.makedirs(destination_dir)
    
    for dirpath, dirnames, filenames in os.walk(source_dir):
        for filename in filenames:
            if filename.endswith('.txt'):
                source_path = os.path.join(dirpath, filename)
                destination_path = os.path.join(destination_dir, filename)
                
                shutil.copy2(source_path, destination_path)
                print(f"Copied: {filename}")

# Usage
copy_text_files('/home/student/Documents', '/home/student/TextBackup')
```

---

## Part 8: Compressing Files with the zipfile Module

### Theory Overview

The **zipfile module** is used to compress and decompress files into ZIP archives. ZIP is a widely used compression format that reduces file size and allows bundling multiple files together.

### Why Use zipfile?

- Reduce storage space
- Bundle multiple files together
- Email or share files easily
- Archive files for backup

### Key Concepts:

**1. Creating a ZIP File**

```python
import zipfile
import os

# Create a new ZIP file
with zipfile.ZipFile('archive.zip', 'w') as zipf:
    # Add single file
    zipf.write('file1.txt')
    zipf.write('file2.txt')
```

**2. Adding Files with Archive Names**

```python
import zipfile

with zipfile.ZipFile('archive.zip', 'w') as zipf:
    # Add file with custom name in archive
    zipf.write('file1.txt', arcname='documents/file1.txt')
    zipf.write('file2.txt', arcname='documents/file2.txt')
```

**3. Extracting ZIP Files**

```python
import zipfile

# Extract entire ZIP
with zipfile.ZipFile('archive.zip', 'r') as zipf:
    zipf.extractall()  # Extracts to current directory

# Extract to specific directory
with zipfile.ZipFile('archive.zip', 'r') as zipf:
    zipf.extractall('/home/student/extracted_files')

# Extract single file
with zipfile.ZipFile('archive.zip', 'r') as zipf:
    zipf.extract('file1.txt', '/home/student/extracted')
```

**4. Listing Contents of ZIP**

```python
import zipfile

with zipfile.ZipFile('archive.zip', 'r') as zipf:
    # List all files
    file_list = zipf.namelist()
    for filename in file_list:
        print(filename)
    
    # Get file info
    info = zipf.getinfo('file1.txt')
    print(f"File: {info.filename}")
    print(f"Compressed size: {info.compress_size} bytes")
    print(f"Uncompressed size: {info.file_size} bytes")
```

**5. Compression Levels**

```python
import zipfile

# Default compression
with zipfile.ZipFile('archive.zip', 'w', zipfile.ZIP_DEFLATED) as zipf:
    zipf.write('largefile.txt')

# No compression (faster)
with zipfile.ZipFile('archive.zip', 'w', zipfile.ZIP_STORED) as zipf:
    zipf.write('largefile.txt')
```

### Practical Example: Backup Directory as ZIP

```python
import zipfile
import os
from datetime import datetime

def backup_to_zip(directory_to_backup, backup_location):
    """Create ZIP backup of entire directory"""
    
    # Create timestamped filename
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    dir_name = os.path.basename(directory_to_backup)
    zip_filename = f"{dir_name}_backup_{timestamp}.zip"
    zip_path = os.path.join(backup_location, zip_filename)
    
    # Create ZIP file
    with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zipf:
        for root, dirs, files in os.walk(directory_to_backup):
            for file in files:
                file_path = os.path.join(root, file)
                arcname = os.path.relpath(file_path, directory_to_backup)
                zipf.write(file_path, arcname)
    
    print(f"Backup created: {zip_path}")
    return zip_path

# Usage
backup_to_zip('/home/student/Projects', '/home/student/Backups')
```

---

## UNIT IV: Web Scraping

---

## Part 1: Web Scraping: Overview and HTML Basics

### Theory Overview

**Web scraping** is the process of automatically extracting data from websites. It involves:
1. Fetching HTML content from a website
2. Parsing the HTML to find desired information
3. Extracting and storing the data

### Why Web Scraping?

- Automated data collection
- Price tracking
- News aggregation
- Market research
- Job listing collection

### HTML Basics for Scraping

HTML (HyperText Markup Language) structures web pages using **tags**:

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My Website</title>
    </head>
    <body>
        <h1>Welcome</h1>
        <p>This is a paragraph.</p>
        <a href="https://example.com">Link</a>
        <div class="container">
            <p id="main">Important paragraph</p>
        </div>
    </body>
</html>
```

### Key HTML Concepts:

1. **Tags**: `<tag>content</tag>` pairs
2. **Attributes**: Properties of tags like `class`, `id`, `href`
3. **Elements**: Complete tag with content
4. **Classes**: Multiple elements can share same class
5. **IDs**: Unique identifier for element

### Important for Scraping:

```html
<!-- Targeting by class -->
<div class="product">
    <h2>Product Name</h2>
    <p class="price">$19.99</p>
</div>

<!-- Targeting by id -->
<div id="header">
    <h1>Site Title</h1>
</div>

<!-- Targeting by tag -->
<a href="link.html">Click here</a>
```

---

## Part 2: The webbrowser Module - Project: MAPIT.PY

### Theory Overview

The **webbrowser module** opens URLs in your default web browser. It's useful for creating applications that interact with web browsers programmatically.

### Theory on webbrowser Module

```python
import webbrowser

# Open URL in default browser
webbrowser.open('https://www.google.com')

# Open in new tab
webbrowser.open_new_tab('https://www.github.com')

# Open in new window
webbrowser.open_new('https://www.python.org')
```

### Project: MAPIT.PY

**Purpose:** A program that takes an address, maps it on Google Maps, and opens it in the browser.

**Theory:**
- Google Maps has a URL pattern: `https://www.google.com/maps/place/ADDRESS`
- We can construct this URL and open it with webbrowser module
- Use command line arguments to pass address

**Complete Code:**

```python
import webbrowser
import sys

def map_address(address):
    """Open address in Google Maps"""
    # Format address for URL (replace spaces with +)
    formatted_address = '+'.join(address.split())
    
    # Construct Google Maps URL
    maps_url = f'https://www.google.com/maps/place/{formatted_address}'
    
    # Open in browser
    webbrowser.open(maps_url)
    print(f"Opening map for: {address}")

# Get address from command line
if len(sys.argv) > 1:
    address = ' '.join(sys.argv[1:])
    map_address(address)
else:
    print("Usage: python mapit.py <address>")
    print("Example: python mapit.py 1600 Pennsylvania Avenue Washington DC")
```

**How to use:**
```bash
python mapit.py 123 Main Street New York NY
```

**Enhanced Version with Error Handling:**

```python
import webbrowser
import sys

def map_address(address):
    """Open address in Google Maps with error handling"""
    if not address or len(address.strip()) == 0:
        print("Error: Please provide an address")
        return False
    
    # Format address for URL
    formatted_address = '+'.join(address.strip().split())
    
    # Construct Google Maps URL
    maps_url = f'https://www.google.com/maps/place/{formatted_address}'
    
    try:
        # Open in browser
        webbrowser.open(maps_url)
        print(f"✓ Opening map for: {address}")
        return True
    except Exception as e:
        print(f"Error opening map: {e}")
        return False

# Main program
if __name__ == "__main__":
    if len(sys.argv) > 1:
        address = ' '.join(sys.argv[1:])
        map_address(address)
    else:
        print("MAPIT - Address Mapper")
        print("Usage: python mapit.py <address>")
        print("Examples:")
        print("  python mapit.py Big Ben London UK")
        print("  python mapit.py Statue of Liberty New York")
```

---

## Part 3: Downloading Files from the Web with the requests Module

### Theory Overview

The **requests module** is a Python library for making HTTP requests to websites. It allows you to:
- Fetch web pages
- Send data to servers
- Download files
- Handle responses

**Why requests?**
- Simple syntax compared to urllib
- Handles encoding automatically
- Better error handling

### Installing requests

```bash
pip install requests
```

### Basic Theory: HTTP Requests

- **GET**: Retrieve data from server
- **POST**: Send data to server
- **Response**: Server's answer (status code + content)

### Key Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Request successful |
| 404 | Not Found - Page doesn't exist |
| 500 | Server Error |
| 403 | Forbidden - Access denied |

### Making GET Requests

**Theory:** GET request retrieves data without modifying anything on server

```python
import requests

# Simple GET request
response = requests.get('https://www.google.com')

# Check if successful
if response.status_code == 200:
    print("Success!")
    print(response.text)  # HTML content
else:
    print(f"Error: {response.status_code}")
```

### Handling Errors

```python
import requests

try:
    response = requests.get('https://www.example.com', timeout=5)
    response.raise_for_status()  # Raise exception for bad status
    print(response.text)
except requests.exceptions.ConnectionError:
    print("Connection error!")
except requests.exceptions.Timeout:
    print("Request timed out!")
except requests.exceptions.HTTPError as e:
    print(f"HTTP Error: {e}")
```

### Downloading Files

**Theory:** Download file from URL and save to disk

```python
import requests

def download_file(url, filename):
    """Download file from URL"""
    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()
        
        # Save to file
        with open(filename, 'wb') as file:
            file.write(response.content)
        
        print(f"Downloaded: {filename}")
        return True
    
    except requests.exceptions.RequestException as e:
        print(f"Error: {e}")
        return False

# Usage
download_file('https://www.python.org/static/community_logos/python-logo.png', 
              'python_logo.png')
```

### Practical Example: Download Multiple Files

```python
import requests
import os

def download_images(urls, output_directory):
    """Download multiple images"""
    
    # Create directory if doesn't exist
    if not os.path.exists(output_directory):
        os.makedirs(output_directory)
    
    for i, url in enumerate(urls):
        try:
            response = requests.get(url, timeout=10)
            response.raise_for_status()
            
            # Get filename from URL
            filename = url.split('/')[-1]
            if not filename:
                filename = f"image_{i}.jpg"
            
            # Save file
            filepath = os.path.join(output_directory, filename)
            with open(filepath, 'wb') as file:
                file.write(response.content)
            
            print(f"✓ Downloaded: {filename}")
        
        except requests.exceptions.RequestException as e:
            print(f"✗ Failed to download {url}: {e}")

# Usage
image_urls = [
    'https://example.com/image1.jpg',
    'https://example.com/image2.jpg',
    'https://example.com/image3.jpg'
]

download_images(image_urls, './downloaded_images')
```

---

## Part 4: Saving Downloaded Files to the Hard Drive

### Theory Overview

After downloading files using requests, saving them properly requires:
1. **Binary mode** (`'wb'`) for non-text files
2. **Proper error handling**
3. **Path management** using os.path

### Important Concepts:

**Text vs Binary Files**
- **Text files** (`.txt`, `.csv`): Save with `'w'`
- **Binary files** (images, videos, PDFs): Save with `'wb'`

### Saving Different File Types

**1. Saving Images**

```python
import requests
import os

def save_image(url, filename):
    """Download and save image"""
    response = requests.get(url)
    response.raise_for_status()
    
    with open(filename, 'wb') as file:
        file.write(response.content)
    
    print(f"Image saved: {filename}")

# Usage
save_image('https://example.com/photo.jpg', 'my_photo.jpg')
```

**2. Saving PDFs**

```python
import requests

def save_pdf(url, filename):
    """Download and save PDF"""
    response = requests.get(url)
    response.raise_for_status()
    
    with open(filename, 'wb') as file:
        file.write(response.content)
    
    file_size = len(response.content) / (1024*1024)  # Size in MB
    print(f"PDF saved: {filename} ({file_size:.2f} MB)")

# Usage
save_pdf('https://example.com/document.pdf', 'document.pdf')
```

**3. Saving with Progress Tracking**

```python
import requests

def download_with_progress(url, filename):
    """Download with progress indication"""
    response = requests.get(url, stream=True)
    response.raise_for_status()
    
    # Total file size
    total_size = int(response.headers.get('content-length', 0))
    
    # Download in chunks
    downloaded = 0
    with open(filename, 'wb') as file:
        for chunk in response.iter_content(chunk_size=8192):
            if chunk:
                file.write(chunk)
                downloaded += len(chunk)
                
                # Progress percentage
                if total_size:
                    progress = (downloaded / total_size) * 100
                    print(f"Progress: {progress:.1f}%", end='\r')
    
    print(f"\nDownload complete: {filename}")

# Usage
download_with_progress('https://example.com/largefile.zip', 'largefile.zip')
```

### Best Practices for Saving Files

```python
import requests
import os
from pathlib import Path

def safe_save_file(url, directory, filename=None):
    """Safely download and save file with validation"""
    
    # Create directory if needed
    os.makedirs(directory, exist_ok=True)
    
    # Get filename from URL if not provided
    if not filename:
        filename = url.split('/')[-1]
    
    filepath = os.path.join(directory, filename)
    
    # Check if file exists
    if os.path.exists(filepath):
        print(f"File already exists: {filepath}")
        return False
    
    try:
        # Download file
        response = requests.get(url, timeout=30)
        response.raise_for_status()
        
        # Save to disk
        with open(filepath, 'wb') as file:
            file.write(response.content)
        
        # Verify file was created
        if os.path.exists(filepath):
            size = os.path.getsize(filepath)
            print(f"✓ Saved: {filename} ({size} bytes)")
            return True
        else:
            print("Error: File was not saved")
            return False
    
    except requests.exceptions.RequestException as e:
        print(f"Download error: {e}")
        return False
    except IOError as e:
        print(f"File save error: {e}")
        return False

# Usage
safe_save_file('https://example.com/file.zip', './downloads')
```

---

## Part 5: Web Scraping - Parsing HTML

### Theory Overview

After downloading HTML content, you need to **parse** it to extract specific information. Python libraries for parsing:

1. **BeautifulSoup** - Most popular for beginners
2. **lxml** - Faster, more powerful
3. **html.parser** - Built-in Python library

### Installing BeautifulSoup

```bash
pip install beautifulsoup4
```

### Basic HTML Parsing Theory

```python
from bs4 import BeautifulSoup
import requests

# Step 1: Get HTML content
response = requests.get('https://example.com')
html_content = response.text

# Step 2: Parse with BeautifulSoup
soup = BeautifulSoup(html_content, 'html.parser')

# Step 3: Find and extract data
title = soup.find('title').string
print(title)
```

### Selecting Elements

**By Tag:**
```python
from bs4 import BeautifulSoup

html = """
<html>
    <h1>Title</h1>
    <p>First paragraph</p>
    <p>Second paragraph</p>
</html>
"""

soup = BeautifulSoup(html, 'html.parser')

# Find first h1
heading = soup.find('h1')
print(heading.string)  # Output: Title

# Find all paragraphs
paragraphs = soup.find_all('p')
for p in paragraphs:
    print(p.string)
```

**By Class:**
```python
from bs4 import BeautifulSoup

html = """
<div class="product">
    <h2>Laptop</h2>
    <p class="price">$999</p>
</div>
"""

soup = BeautifulSoup(html, 'html.parser')

# Find by class
product = soup.find('div', class_='product')
price = soup.find('p', class_='price')
print(price.string)  # Output: $999
```

**By ID:**
```python
from bs4 import BeautifulSoup

html = """
<div id="main-content">
    <h1>Welcome</h1>
</div>
"""

soup = BeautifulSoup(html, 'html.parser')

# Find by id
content = soup.find(id='main-content')
print(content.h1.string)
```

### Using CSS Selectors

```python
from bs4 import BeautifulSoup

html = """
<div class="article">
    <h2>Article Title</h2>
    <p class="author">By John</p>
    <p class="content">Article content...</p>
</div>
"""

soup = BeautifulSoup(html, 'html.parser')

# Using select() with CSS selectors
# Select all elements with class 'author'
author = soup.select('.author')

# Select element with id 'main'
main = soup.select('#main')

# Select element of type article with class
article = soup.select('div.article')

# Select nested elements
content = soup.select('div.article p.content')
```

### Practical Example: Scrape Product Information

```python
from bs4 import BeautifulSoup
import requests

def scrape_products(url):
    """Scrape product listings from website"""
    
    try:
        # Fetch page
        response = requests.get(url, timeout=10)
        response.raise_for_status()
        
        # Parse HTML
        soup = BeautifulSoup(response.text, 'html.parser')
        
        # Find all product divs
        products = soup.find_all('div', class_='product')
        
        product_list = []
        
        for product in products:
            # Extract information
            name = product.find('h2').string
            price = product.find('span', class_='price').string
            description = product.find('p', class_='description').string
            
            # Store data
            product_list.append({
                'name': name,
                'price': price,
                'description': description
            })
        
        return product_list
    
    except requests.exceptions.RequestException as e:
        print(f"Error: {e}")
        return []

# Usage
products = scrape_products('https://example.com/products')
for product in products:
    print(f"Name: {product['name']}")
    print(f"Price: {product['price']}")
    print(f"Description: {product['description']}")
    print("---")
```

---

## Summary Table: UNIT III & IV

| Topic | Key Function | Purpose |
|-------|--------------|---------|
| File Paths | `os.path.join()` | Build compatible file paths |
| Reading Files | `open()`, `with` | Open and read file content |
| Writing Files | `write()`, `writelines()` | Save data to files |
| shelve | `shelve.open()` | Store Python objects persistently |
| pprint | `pformat()` | Format data for display/saving |
| shutil | `copy()`, `move()`, `copytree()` | File operations |
| Directory Walking | `os.walk()` | Traverse directory trees |
| Compression | `zipfile.ZipFile()` | Create and extract ZIP files |
| Web Requests | `requests.get()` | Download web content |
| Web Parsing | BeautifulSoup | Parse and extract HTML data |
| Browser | `webbrowser.open()` | Open URLs in browser |

---

## Exam Tip Tips:

1. **Always close files** or use `with` statement
2. **Use `os.path`** for cross-platform compatibility
3. **Handle exceptions** in web scraping (servers may be down)
4. **Use `try-except`** blocks for robust code
5. **Remember to install** packages like requests and BeautifulSoup
6. **Test your scraping code** on a test page first
7. **MAPIT.PY concept**: URL construction + webbrowser module
8. **Binary mode** (`'wb'`) for non-text files
9. **shelve persists** data across program runs
10. **`os.walk()`** returns (root, dirs, files) tuples

---

**Good Luck with Your Exam!**
