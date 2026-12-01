#programing
# [[Proqramlaşdırmanın əsaslərı (roadmap)|BACK]]

## Part 1. Strings as sequences
### Slicing: s[start:stop:step] 
[::-1]-->Reversed string
[ :3]--->The first three characters
[3: ]--->everything from index 3 
[::2]--->every second chrachter

### Unlike a list, a string cannot be changed in place. Every “change” creates a new string.
``` python
word = "Hello"
word[0] = "h"
```
Output---> ==🔴TypeError: 'str' object does not support item assignment==

Build a new string instead
``` python
word = "Hello"
new_word = "h"+word[1:]
print(word, new_world)
```

### Every character has a numeric code (ASCII / Unicode). *ord* gives the code of a character, *chr* gives the character of a code
``` python
print(ord("A"), ord("a"), ord("0"))
print(chr(66), chr(98))
c = "D"
print(chr(ord(c) - 1), chr(ord(c) + 1))
print(ord("7") - ord("0"))

```
Output --->
65 97 48 
B b
C E
7
- **Letters are consecutive**
So chr(ord(c) + 1) is the next letter, and ord(c) − ord('A') is the position of a capital letter in the alphabet (0 … 25).

### Strings are compared character by character using their codes — like words in a dictionary, but every capital letter comes before every lowercase one.
``` python
print("apple" < "banana")
print("apple" < "Apple")
print("Zoo" < "apple")
print("10" < "9")
print("cat" in "concatenate")
```
Output --->
True 
False
True 
True
True

- **"10">"9"**
As text, "1" comes before "9". Numbers read with input() must be converted with int before comparing them as number.

- **in for substrings**
"cat" in "concatenate" checks for a whole substring, not just one character

### +, * and converting between text and numbers
``` python
first = "Hello"
print(first + ", " + "Alice" + "!")
print("ha" * 3)
print("5" + "3", 5 + 3)
print(int("5") + int("3"), str(5) + str(3))
```
Output --->
Hello, Alice!
hahaha
53 8
8 53

## Part 2.String methods
### Changing case
``` python
text = "hello wORLD"
print(text.upper())
print(text.lower())
print(text.capitalize())
print(text.title())
print(text.swapcase())
```
Output --->
HELLO WORLD
hello world
Hello world
Hello World
HELLO World

- s.upper()-->all capitals
- s.lower()-->all lowercase
- s.capitalize()-->first letter capital, rest lowercase
- s.title()-->every word starts with a capital
- s.swapcse-->capitals <--> lowercase

### Checking characters
``` python
print("abc".isalpha(), "abc1".isalpha())
print("2025".isdigit(), "-5".isdigit())
print("Hello123".isalnum(), "$".isalnum())
print("ABC".isupper(), "abc".islower())
print("   ".isspace())
```
Output --->
True False
True False
True False
True True
True

- isalpha()--->has only letters
- isdigit()--->has only digits
- isalnum()--->has only letters and digits
- isupper, islower---> is in capitals/lowercase
- isspace()---> has only whitespace

- **"-5".isdigit() is False**
The minus sign is not a digit.To check a whole number, also allow a leading '-'.

### Searching in a string
``` python
s = "banana"
print("nan" in s, "x" in s)
print(s.find("an"), s.rfind("an"))
print(s.find("x"))
print(s.count("a"))
print(s.startswith("ban"), s.endswith("na"))
```
Output --->
True False
1 3
-1
3
True True

- t in s-->True/False
- s.find(t)-->first index, or -1
- s.rfind(t)-->last index, or -1
- s.index(t)-->first index, or ValueError
- s.count(t)-->number of occurrences
- s.startswith(t)-->does s begin with t?
- s.endswith(t)-->does s end with t?
### replace and strip
**replace(old, new) — every occurrence, or only the first n**
``` python
text = "hello world"
print(text.replace("world", "Python"))
print("abrakadabra".replace("a", ""))
print("a-b-c".replace("-", " ", 1))
```
Output --->
hello Python
brkdbr
a b-c

- **Deleting = replacing with ""**
s.replace("a", "") removes every ‘a’. A third argument limits the number of replacements

**strip — remove characters from the ends**
``` python
s = "   Hello, World!   "
print("[" + s.strip() + "]")
print("[" + s.lstrip() + "]")
print("[" + s.rstrip() + "]")
print("---Hi---".strip("-"))
```
Output --->
[Hello, World!]
[Hello, World!   ]
[   Hello, World!]
Hi

- **strip only touches the ends**
Spaces inside the text stay. strip("-") removes the given characters instead of whitespace.

### split and join
**split - text into a list of parts**
``` python
text = "Hello world!   Hello,  country!"
words = text.split()
print(words, len(words))
print("12:45".split(":"))
print("a,b,,c".split(","))
```
Output -->
['Hello', 'world!', 'Hello,', 'country!'] 4
['12', '45']
['a', 'b', '', 'c']

- **split() versus split(",")**
Without an argument, any run of spaces separates words and no empty parts appear. With a separator, every separator counts — so ,, gives an empty part

**join - a list strings into one text**
``` python
words = ["Hello", "world", "!"]
print(" ".join(words))
print("".join(["P", "y"]))
print("-".join("abc"))
nums = [1, 2, 3]
print(", ".join(str(x) for x in nums))
```
Output -->
Hello world !
Py
a-b-c
1, 2, 3

- **join needs strings**
Numbers must be converted first:",".join(str(x) for x in nums)

## Part 3.Formatting and text processing

### f-strings
``` python
name, age = "Alice", 25
print(f"My name is {name} and I am {age}.")
pi = 3.14159
print(f"{pi:.2f} {pi:.4f}")
print(f"{7:5}|{7:<5}|{7:^5}|")
print(f"{42:05d} {{braces}}")
```
Output --->
My name is Alice and I am 25.
3.14 3.1416
|  7|7    |  7  |
00042 {braces}

>[!note] Meanings
>- {x:.2f}--->2 decimal places 
>- {x:5}--->width 5(numbers right-aligned)
>- {x:<5} {x:>5} {x:^5}--->left/right/centre
>- {x:05d}---> pad with zeros to width 5
>- {{}}---> literal braces
### Formatted tables and other styles
Width and alingment line up columns:
``` python
items = [["pen", 1.5], ["notebook", 3.25], ["bag", 20]]
for name, price in items:
    print(f"{name:<10}{price:>8.2f}")
```
Output --->
pen           1.50
notebook      3.25
bag          20.00

Older styles you will meet in other code:
``` python
name, age = "Alice", 25
print("My name is {} and I am {}.".format(name, age))
print("%.3f" % 2.71828)
```
Output --->
My name is Alice and I am 25.
2.718

>[!tip] One style is enough
>Use f-strings in your own code.Recongnise .format() and % when you read code written by others

## Classic text-processing patterns 
Classify every character
``` python
s = "Python 3.12 is out!"
letters = digits = spaces = 0
for ch in s:
    if ch.isalpha():
        letters += 1
    elif ch.isdigit():
        digits += 1
    elif ch == " ":
        spaces += 1
print(letters, digits, spaces)
```

>[!example] Output
>11, 3, 3

The longest word
``` python
text = "the quick brown fox jumps"
best = ""
for w in text.split():
    if len(w) > len(best):
        best = w
print(best, len(best))
```

>[!example] Output
>quick 5 


>[!tip] The recipe
>Loop over characters when the task is about letters and symbols; split() into words when it is about words; join to put the text back together.

## Cheat sheet

| Code                         | Meaning                     | Code                    | Meaning          |
| ---------------------------- | --------------------------- | ----------------------- | ---------------- |
| s[i], s[-1], s[a:b], s[::-1] | index, last, slice, reverse | s.find(t), s.rfind(t)   | position or -1   |
| len(s)                       | number of characters        | s.count(t)              | how many times   |
| for ch in s:                 | each character              | s.replace(a, b)         | new string a-->b |
| res += ch                    | build a new string          | s.strip()               | trim both ends   |
| ord(c), chr(n)               | character <-> code          | s.split(), s.split(",") | text-->list      |
| s.upper(), s.lower()         | change case                 | " ".join(lst)           | list-->text      |
| s.isalpha(), s.isdigit()     | check characters            | s.startswitch(t)        | prefix test      |
| t in s                       | substring test              | f"{x:.2f}", f"{x:>5}"   | format output    |

