# [[Proqramlaşdırmanın əsaslərı (roadmap)|BACK]]
#programing 
## Part 1. Reading text files

### What a text file really contains
>[!example] What you see in editor 
>Hello, world!
Python makes files easy.
This is the last line.

>[!example] How it is drawn on these conspect
>**example.txt**
>Hello, world!↵
Python makes files easy.↵
This is the last line.↵

``` python
#What Python sees: one long string
"Hello, world!\nPython makes files easy.\nThis is the last line.\n"
```

>[!info] Think of a book
>Reading a file is like reading a book with a bookmark: Python always continues from where it stopped.

>[!info] Everything is text 
>Even the number 42 in a file is the two characters '4' and '2' — like input()

>[!important] \n is one character
>Each line break is the character \n (↵ on the slides). The file has 59 visible characters + 3 line breaks = 62.

### open(): connecting to a file

``` python
f = open("example.txt", "r", encoding="utf-8")
#example.txt == file name
#"r" == mode: "r" = read
#how characters are sorted
```


| Mode | Meaning                               | if the file does not exist |
| ---- | ------------------------------------- | -------------------------- |
| "r"  | read (the default)                    | FileNotFoundError          |
| "w"  | write - erases the old contents first | it is created              |
| "a"  | append - adds at the end              | it is created              |
>[!info] The result is a file object
>f is not the text — it is a connection to the file, like a bookmark in it. You read and write through f.

>[!info] Where is "example.txt"?
>In the folder the program runs from. Keep data files next to your .py file.

### with: the file is closed automatically
**With with**
``` python
with open("example.txt") as f:
    content = f.read()
    # the file is open here

# here the file is already closed
print(content)
```

**Without with — you must close it yourself**
``` python
f = open("example.txt")
content = f.read()
f.close()
```

**Life of the file object**

Open(connection created) --> Independent block(you read / write) --> 
end of block (closed - automatically)

>[!important] Why it matters
>An open file can be locked, and written text may not reach the disk until the file is closed. with guarantees the close — even if an error happens inside. All examples from now on use with.

### read(): the whole file as one string 
Example.txt(on disk)
______
Hello, world!↵
Python makes files easy.↵
This is the last line.↵

As a code:
``` python
with open("example.txt") as file:
    content = file.read()
print(content)
print(len(content))
```

>[!example] Screen
>Hello, world!
Python makes files easy.
This is the last line.
>
>62

>[!info] Where does the empty line come from?
>content ends with ↵ (the last line break of the file), and print adds its own ↵. Two line breaks in a row = one empty line

>[!info] One string — everything from week 9 works
>len(content) is 62. content.count("l"), content.split(), content.upper() all work

>[!question] What does this program print?
>Example text 
>Hello, world!↵
>Python makes files easy.↵
>This is the last line.↵
>``` python 
>with open("example.txt") as f:
 >  first = f.read()
 >  second = f.read()
>print(len(first), len(second))
>```

>[!answer]- 
>**62 0** 
>read() moves the pointer ▶ to the end. The second read() finds nothing left and returns the empty string "". To read again, open the file again.

>[!warning] If you want went to the begining of text you use f.seek(0) first 
### The file pointer: Python's bookmark 
>[!note] after open()
>▶ Hello, world!↵
  Python makes files easy.↵
  This is the last line.↵
>**returns**
>_

>[!note] a = f.readline()
>  Hello, world!↵
▶ Python makes files easy.↵
  This is the last line.↵
  >
  >**return**
  >'Hello, world!\n'
  
>[!note] b = f.readline()
> Hello, world!↵
  Python makes files easy.↵
▶ This is the last line.↵
>
>**return**
>'Python makes files easy.\n'

>[!note] c = f.read()
>  Hello, world!↵
  Python makes files easy.↵
  This is the last line.↵
▶ end of file
>
>**returns**
>'This is the last line.\n'

>[!tip] readline()
>Returns the next line, including its ↵ (shown as \n), and moves ▶ to the following line.

>[!tip] read()
>Returns everything from ▶ to the end — here only the last line, because two were already read.

>[!important] At the end
>Once ▶ is at the end, readline() and read() return "" — the empty string.

### readlines(): a list of all the lines
>[!text] example.txt
>Hello, world!↵
Python makes files easy.↵
This is the last line.↵
```python
with open("example.txt") as f:
    lines = f.readlines()
print(lines)
```
>[!info] Lines - a list with 3 strings
>'Hello, world!\n' ---> lines[0]
>'Python makes files easy.\n' ---> lines[1]
>'This is the last line.\n' ---> lines[2]


- **Every line keeps its \n**
	That is why we use line.strip(): it removes \n and spaces at both ends.

- **A list — so week 6 applies**
	len(lines), lines[0], lines[-1], lines[::-1], for line in lines …

>[!task] What does this proqram print
>```  python
>with open("example.txt") as f:
 >   lines = f.readlines()
>print(len(lines))
>print("[" + lines[0] + "]")
>	```  
>Hello, world!↵
Python makes files easy.↵
This is the last line.↵

>[!Answer]-
> 3
[Hello, world!
]
>**Why?**
>lines[0] is 'Hello, world!\n'. Gluing "[" + lines[0] + "]" puts the line break before the closing bracket
>**The fix**
>"[" + lines[0].strip() + "]" prints [Hello, world!] on one line.

### for line in f: one line per iteration
``` python
with open("example.txt") as f:
    n = 1
    for line in f:
        print(n, line.strip())
        n += 1
```
>[!note] Screen
>1 Hello, world!
2 Python makes files easy.
3 This is the last line.

- line.strip remove the \n
>[!note] The everyday way to read
>The loop takes one line at a time, so even a huge file never needs to fit in memory. It is the same loop as for line in sys.stdin from week 4 — the keyboard is a file too.

### Numbers from a file 
``` python
total = 0
with open("numbers.txt") as f:
    for line in f:
        for word in line.split():
            total += int(word)
print(total)
```

>[!note] Two loops
>The outer loop goes over lines, the inner one over the numbers in each line. split() also drops the ↵.

>[!note] int(word)
>Every word is text, like a value from input(). Without int, the program fails — see the next checkpoint.

>[!question] What happen when this code work?
>numbers.txt
>12 7 30↵
5 18↵
-4 9↵
>``` python
>total = 0
>with open("numbers.txt") as f:
>    for line in f:
>        for word in line.split():
 >           total += word
>print(total)
>```

>[!warning] TypeError: unsupported operand type(s) for +=: 'int' and 'str'

### readline() works like input()
>[!note] **Input:**
>	4↵
>	10 20 30↵
>	7 30 0↵
>	23 59 59↵
>	10 5 0↵
``` python 
with open("times.txt") as file:
    n = int(file.readline())
    times = []
    for _ in range(n):
        h, m, s = map(int, file.readline().split())
        times.append([h, m, s])
times.sort()
for t in times:
    print(*t)
```
>[!note] Screen
>7 30 0
10 5 0
10 20 30
23 59 59

>[!warning] times.sort() funksiyadir orda

## Part 2.Writing files
### write(): your text goes into the file
``` python 
with open("out.txt", "w") as f:
    f.write("first line\n")
    f.write("second line\n")
    f.write(str(42) + "\n")
```
>[!note] **out.txt** *after the proqram*
>first line↵
second line↵
42↵

>[!tip] Mode "w"
>Creates out.txt if it does not exist — and erases it if it does.

>[!tip] Only strings
>write(42) is an error; write(str(42)) works.

>[!important] No automatic ↵
>write adds nothing — you put \n at the end yourself.

>[!warning] Nothing appears on the screen — the output goes to the file.

### Two traps with write()
**Trap 1:forgetting \n**
``` python
with open("out.txt", "w") as f:
    f.write("no newline")
    f.write("so this sticks")
```
>[!note] **out.txt** (*after*)
>no newlineso this sticks

**Trap 2:writing a number**
``` python 
with open("out.txt", "w") as f:
    f.write(42)
```
>[!warning] TypeError: write() argument must be str, not int

>[!tip] Python is telling you: write accepts only text. Convert first: f.write(str(42)) — or use print(42, file=f).

### print (...,file=f): the easy way to write 
```python
with open("out.txt", "w") as f:
    print("Total:", 42, file=f)
    print(1, 2, 3, sep=", ", file=f)
```
>[!note] out.txt *after*
>Total: 42↵
1, 2, 3↵


|                    | f.write(x)                 | print(x,file=f)              |
| ------------------ | -------------------------- | ---------------------------- |
| **number**         | error - convert with str() | converted automaticly        |
| **several values** | glue them yourself         | seperated by spaces(sep=...) |
| **line break**     | add \n yourself            | added automatically(end=...) |

>[!question] What will out.txt contain?
>``` python
>with open("out.txt", "w") as f:
>   f.write("A")
>   f.write("B\n")
>   print("C", file=f)
>   print("D", "E", sep="-", file=f)
>```

>[!answer]-
>AB↵
C↵
D-E↵

### "w" erases, "a" appends 

``` python 
with open("log.txt", "w") as f:
    f.write("one\n")
```
>[!note] log.txt *after step 1*
>one↵

``` python 
with open("log.txt", "w") as f:
    f.write("two\n")
```
>[!note] log.txt *after step 2*
>two↵

``` python
with open("log.txt", "a") as f:
    f.write("three\n")
```
>[!note] log.txt *after step 3*
>two↵
three↵

>[!important] Step 2
>"w" erased "one" before writing "two". Opening with "w" always starts from an empty file.

>[!important] Step 3
>"a" keeps everything and adds at the end — use it for logs, attendance lists, high scores.

>[!question] What is in log.txt after all four programs?
>1
>``` python
>with open("log.txt", "w") as f:
>   f.write("1\n")
>``` 
>2
>``` python 
>with open("log.txt", "a") as f:
>   f.write("2\n")
>```
>3
>``` python
>with open("log.txt", "w") as f:
>   f.write("3\n")
>```
>4
>``` python
>with open("log.txt", "a") as f:
>   f.write("4\n")
>```

>[!answer]-
>3↵
4↵
>**Step by step**
>1 → "1".  2 appends → "1, 2".  3 uses "w": the file is erased, then "3" is written.  4 appends → "3, 4".

### Read, process, write

| Grades.csv                                                                 |
| -------------------------------------------------------------------------- |
| Name grade↵                                                                |
| Aynur,87↵<br>Elvin,45↵<br>Leyla,92↵<br>Murad,51↵<br>Nigar,38↵<br>Orxan,74↵ |
``` python 
with open("grades.csv") as f:
    f.readline()
    rows = [line.strip().split(",") for line in f]

with open("passed.txt", "w") as out:
    for name, grade in rows:
        if int(grade) >= 51:
            print(name, grade, file=out)
```


| ==🟠passed.txt==                                 |
| ------------------------------------------------ |
| Aynur 87↵<br>Leyla 92↵<br>Murad 51↵<br>Orxan 74↵ |
1. Read the input file into a list 
2. Process: keep grades => 51
3. Write the result file

### Where does Python look for the file?
>[!note] Path
> ▸ project
>		main.py
>		==🟡grades.csv==
>			▸ data
>				people.csv


| In main.py                     | Finds                           |
| ------------------------------ | ------------------------------- |
| open("grades,csv")             | the file next to main.py        |
| open("data/people.csv")        | the file inside the data folder |
| open(r"d:\project\grades.csv") | full (absolute) path            |
**Writing a Windows path in Python**
``` python
print(r"d:\data\input.txt")
print("d:/data/input.txt")
print("d:\\data\\input.txt")
```
**Screen**
d:\data\input.txt
d:/data/input.txt
d:\data\input.txt

>[!warning] Backslash trap
>\ starts an escape sequence (week 1). Use r"…", forward slashes, or  \ \

### encoding : letters such as  ə, ş, ğ, ć
Characters are stored as bytes. **UTF-8** is the standard way; Windows often uses an older default. Reading a **UTF-8** file the wrong way breaks on letters like ć in “Jokić”.

#### With encoding = "utf-8"
``` python
with open("2024-25.csv", encoding="utf-8") as f:
    lines = f.readlines()
print(lines[3].split(",")[1])
```
>[!note] Screen
>Nikola Jokić

#### With a Windows default encoding (cp1252)
```python
with open("2024-25.csv", encoding="cp1252") as f:
    lines = f.readlines()
print(lines[3].split(",")[1])
```
>[!warning] Screen - the program stops with an error
>UnicodeDecodeError: 'charmap' codec can't decode byte 0x8d in position 1198: character…



### notes.txt does not exist. Which line stops the program?

``` python
f1 = open("notes.txt", "w")
f2 = open("notes.txt", "a")
f3 = open("notes.txt", "r")
```
### None - "w" creates the file before "r" needs it
| Mode | Meaning                               | if the file does not exist |
| ---- | ------------------------------------- | -------------------------- |
| "w"  | write - erases the old contents first | it is created              |
| "a"  | append - adds at the end              | it is created              |
| "r"  | read (the default)                    | FileNotFoundError          |
>[!warning] Read the code in order
>Line 1 ("w") already creates an empty notes.txt. When line 3 opens it for reading, the file exists — no error.

>[!note] On its own 
>open("notes.txt", "r") as the first line would raise FileNotFoundError. Only "r" requires the file to exist.

### Common mistakes

| Symptom                                 | Cause                                  | Fix                          |
| --------------------------------------- | -------------------------------------- | ---------------------------- |
| FileNotFoundError                       | another folder, or a misspelled        | keep it next to the .py file |
| the file suddenly empty                 | opened with "w",which erases it        | "a" to add "r" to read       |
| all text one line                       | write does not add \n                  | add \n or use print(file=f)  |
| TypeError: write() argument must be str | a number was written                   | str(x), or print(x, file=f)  |
| TypeError: … 'int' and 'str'            | calculating with text from the file    | int(word) / float(word)      |
| UnicodeDecodeError                      | wrong encoding                         | encoding="utf-8"             |
| a second read() returns ""              | ▶ is already at the end                | reopen the file              |
| empty lines between lines               | the line has \n and print adds another | line.strip()                 |

## Part 3. CSV files and folders

### CSV: one table, three views

**1.As Excel shows it**

| Name    | Age | Country |
| ------- | --- | ------- |
| Alice   | 30  | USA     |
| Bob     | 25  | UK      |
| Charlie | 35  | Canada  |
**2.as the file stores it**

| people.csv                                                             |
| ---------------------------------------------------------------------- |
| Name,Age,Country↵<br>Alice,30,USA↵<br>Bob,25,UK↵<br>Charlie,35,Canada↵ |
**3.As csv.reader gives it**
*one list per row*
['Name', 'Age', 'Country']
['Alice', '30', 'USA']
['Bob', '25', 'UK']
['Charlie', '35', 'Canada']

>[!note] CSV = comma-separated values
>Each line is a row; commas separate the columns. Excel can open and save CSV files.

>[!warning] All values are strings
>'30' is text — convert with int() before calculating. The first row is the header.

### csv.reader:skip the header,then calculate
``` python
import csv

total = 0
count = 0
with open("people.csv") as file:
    reader = csv.reader(file)
    next(reader)
    for row in reader:
        total += int(row[1])
        count += 1
print("Average age:", total / count)
```
**Screen**--> Average age :30.0
>[!important] next(reader)
>Takes the first row — the header — and throws it away, so the loop sees only data rows.

>[!note] row[1]
>The second column, Age. Ages 30, 25, 35 → total 90, count 3 → 30.0.

>[!note] Why not split(",")?
>It works for simple files, but csv also handles values like "Baku, AZ" that contain commas.

### What happens when this proqram runs?

| people.csv                                                                   |
| ---------------------------------------------------------------------------- |
| ==🟡Name,Age,Country↵==<br>Alice,30,USA↵<br>Bob,25,UK↵<br>Charlie,35,Canada↵ |
``` python
import csv

total = 0
with open("people.csv") as file:
    reader = csv.reader(file)
    for row in reader:
        total += int(row[1])
print(total)
```

>[!answer]-
>==🔴ValueError: invalid literal for int() with base 10: 'Age'==

### csv.writer: lists in, CSV lines out

``` python
import csv

rows = [["Name", "Score"], ["Aynur", 87], ["Elvin", 45]]
with open("scores.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)
```

| scores.csv *after*                    |
| ------------------------------------- |
| Name,Score↵<br>Aynur,87↵<br>Elvin,45↵ |
>[!tip] writerows
>Writes a list of rows; each row is a list. Numbers are converted to text automatically.

>[!note] newline=""
>Always add it when writing CSV — otherwise Windows shows an empty line after every row.

>[!note] Opens in Excel
>Double-click scores.csv and Excel shows a table with two columns.

### Real data : NBA player statistics 2024-25

| Player           | TEAM | GP  | MIN  | PTS  |
| ---------------- | ---- | --- | ---- | ---- |
| Domantas Sabonis | SAC  | 56  | 35.3 | 19.5 |
| Karl-Anthony     | NYK  | 56  | 35.2 | 24.2 |
| Nikola Jokić     | DEN  | 57  | 36.3 | 28.9 |
| Ivica Zubac      | LAC  | 61  | 32.3 | 15.9 |
``` python
import csv

count = 0
with open("2024-25.csv", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)
    col = header.index("MIN")
    for row in reader:
        if float(row[col]) > 30:
            count += 1
print("Players over 30 minutes:", count)
```
**Screen**
Players over 30 minutes: 27

>[!warning] Find a column by its name
>header.index("MIN") gives its number (4), so the code keeps working if columns change.

>[!note] float, not int
>Minutes and points are averages such as 35.3.

### The os module: looking at the folder
- **project**
	example.txt
	numbers.txt
	times.txt
	grades.csv

``` python
import os

for name in sorted(os.listdir()):
    if os.path.isfile(name) and name.endswith(".txt"):
        print(f"{name:<12}{os.path.getsize(name):>4} bytes")
```
**Screen**
example.txt   62 bytes
numbers.txt   18 bytes
times.txt     34 bytes

``` python
import os

print(os.path.exists("example.txt"))
print(os.path.exists("nope.txt"))
print(os.path.splitext("report.final.txt"))
print(os.path.join("data", "2025", "grades.csv"))
```
**Screen**
True
False
('report.final', '.txt')
data/2025/grades.csv


| Function        | Does              |
| --------------- | ----------------- |
| listdir()       | names is a folder |
| path.isfile(p)  | is it a file?     |
| path.getsize(p) | size in bytes     |
| path.exist(p)   | does it exist?    |
| path.join(a, b) | buil a path       |
### pandas: data analysis in a few lines

pandas is a library for tables (pip install pandas). A DataFrame is like an Excel sheet; a column such as df["PTS"] has ready-made statistics.

``` python
import pandas as pd

df = pd.read_csv("2024-25.csv")
print(round(df["PTS"].mean(), 2))
print((df["MIN"] > 30).sum())
print(df["Player"][df["PTS"].idxmax()])
```
**Screen**
14.97
27
Giannis Antetokounmpo


| Code                   | Does                                  |
| ---------------------- | ------------------------------------- |
| pd.read_csv("f.csv")   | read a CSV into a DataFrame           |
| df["PTS"].mean()       | average of a column                   |
| (df["MIN"] > 30).sum() | count matching rows — 27, as with csv |
| df["PTS"].idxmax()     | row of the largest value              |
| df.to_csv("out.csv")   | save as CSV                           |
