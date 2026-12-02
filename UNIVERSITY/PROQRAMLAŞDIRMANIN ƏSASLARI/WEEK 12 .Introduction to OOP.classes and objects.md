# [[Proqramlaşdırmanın əsaslərı (roadmap)|BACK]]
#programing 

## Part 1. Classes and objects
### Why classes?
**Until now:one ist per property**
``` python
names = ["Aynur", "Elvin", "Leyla"]
ages = [19, 20, 19]
grades = [87, 45, 92]
print(names[1], ages[1], grades[1])
```
***Screen:***
Elvin 20 45

**With a class:one object per student**

| s1 : *Student* | s2 : *Student* |
| -------------- | -------------- |
| name = "Aynur" | name = "Elvin" |
| age = 19       | age = 20       |
| grade = 87     | grade = 45     |
>[!Tip] The problem
>One student is spread over three lists. Sort one list, forget another — and the data no longer matches.

>[!note] Object-oriented programming
>Data and the operations on it live together in objects. Python is built this way: 5, "hi" and [1, 2] are objects of the classes int, str and list.

### A class is a blueprint, objects are built from it 


| Class Point |
| ----------- |
| x<br>y      |
*==🔵Blueprint==*     

| p1 *:Point*    |
| -------------- |
| x = 3<br>y = 6 |

| p2 *:Point*    |
| -------------- |
| x = 0<br>y = 0 |

| p3 *:Point*     |
| --------------- |
| x = -2<br>y = 5 |
*==🔴Objects==*

>[!NOTE] Class 
>Says what every object of this kind has (attributes) and can do (methods). Written once.

>[!NOTE] Object
>One concrete thing made from the class, with its own values. You can make as many as you like.

>[!important] Analogy
>A cookie cutter (class) and the cookies (objects): same shape, but each cookie is separate — eat one, the others stay.

### The simplest class
``` python
class Point:
    x = 5
    y = 7

p = Point()
print(p.x, p.y)
```
***Screen***
5 7 

>[!note] **p** *:Point*
>x = 5
>y = 7 
>
>- class Point: starts the blueprint; the name usually starts with a capital letter.
> - Point() — the class name with parentheses — creates a new object.
> - p.x reads the attribute x of the object p (the dot means “of”).

>[!important] Not very useful yet
>Every Point would have x = 5 and y = 7. To give each object its own values we need 
>
>``` python
>__init__
>```

### __ init__: setting up a new object
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(3, 6)
print(p.x, p.y)
```
***Screen***
3 6 

**What p = Point(3, 6) does,step by step**
1. An empty Point object is created.
2. __ init__(self,3, 6)runs - self is that new object.
3. self.x = 3 and self.y = 6 store the values in it
4. The finished object is assigned to p.

>[!important] Constructor
>__ init__ (two underscores on each side) is called automatically for every new object. Its parameters after self are the values you pass in Point(3, 6).

### self:the object the method is working on
**p1** *: Point*
x = 1 
y = 2 

**p2** *: Point*
x = 3
y = 4

``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def show(self):
        print("(" + str(self.x) + "," + str(self.y) + ")")

p = Point(3, 6)
p.show()
Point.show(p)
```
***Screen***
(3,6)
(3,6)

**In p1.show(), self is p1**
**In p2.show(), self is p2**

>[!important] p.show() is shorthand for Point.show(p)
>Python passes the object before the dot as the first argument. That is why every method has self as its first parameter — and why you never write it in the call.

### What does this program print?
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p1 = Point(1, 2)
p2 = Point(3, 4)
p1.x = 10
print(p1.x, p2.x)
```
>[!question]- Answer
>10 3

>[!tip] Each object has its own attributes
>p1.x = 10 changes only p1. p2 was built separately and still has x = 3 — just like two different students have different names.

### Attributes can appear at any time 
**Adding an attribute after creation**
``` python
class Rectangle:
    def __init__(self, x, y):
        self.x = x
        self.y = y

r = Rectangle(2, 3)
r.color = "red"
print(r.x, r.y, r.color)
```
***Screen***
2 3 red ----> x = 2; y = 3; ==🟡**color** = "red" ==

**The danger; a typo creates a new attribute**
``` python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

r = Rectangle(2, 3)
r.widht = 10
print(r.width)
```
***Screen***
2 ----> width = 2; height = 3; ==🟡**width = 10**==

### Reading an attribute that does not exist
``` python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

r = Rectangle(2, 3)
print(r.color)
```
>[!warning] Screen
>**==🔴AttributeError: 'Rectangle' object has no attribute 'color'==**

>[!note] **Python is telling you:** 
>the object r has no attribute called color — it was never assigned. Check the spelling, or set it in **__init__** .

>[!important] Good habit
>Create every attribute in __init__, even if it starts as 0, "" or an empty list. Then every object of the class has the same attributes.

## Methods

### Methods: functions inside the class
``` python
class Rectangle:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def perimeter(self):
        return (self.x + self.y) * 2

    def area(self):
        return self.x * self.y

r = Rectangle(3, 1)
print(r.perimeter(), r.area())
```
***Screen***                **r** *: Rectangle*
8 3                   x = 3 ; y = 1
>[!note] Methods
>**r.perimetr()**
>self = r
>$(self.x + self.y) * 2$
>$(3 + 1) * 2 = 8$
>**r.area()**
>self = r
>$self.x * self.y$
>$3 * 1$

>[!important] Method use the object's own data
>Inside a method, self.x means “the x of the 
>object this method was called on”. No parameters are needed — the rectangle knows its sides.

### Methods can change the object
``` python
class Account:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            print("Not enough money")
        else:
            self.balance -= amount

acc = Account("Aynur", 100)
acc.deposit(50)
acc.withdraw(500)
acc.withdraw(30)
print(acc.owner, acc.balance)
```

**The state of acc after each line**
1. **Account("Aynur", 100)**----> balance = 100
2. **deposit(50)**----> balance = 150
3. **withdraw(500)**----> balance = 150 ==🔴**refused**==
4. **withdraw(30)**----> balance = 120
***Screen***
Not enough money 
Aynur 120

### What happens when this proqram runs?
``` python
class Dog:
    def bark():
        print("Woof")

d = Dog()
d.bark()
```

>[!Question]- Answer
>==🔴TypeError: Dog.bark() takes 0 positional arguments but 1 was given==

>[!note] **Python is telling you:**
>d.bark() means Dog.bark(d) — one argument — but bark was written with no parameters at all.

>[!important] The fix
>def bark(self):  — every method needs self first, even if it never uses it.

### What does this proqram print?
``` python
class Circle:
    def __init__(self, r):
        self.r = r

    def area(self):
        print(3.14 * self.r ** 2)

c = Circle(10)
a = c.area()
print(a)
```
***Screen***
314.0
None 

>[!important] Week 7, again
>area() prints 314.0 while it runs, but has no return — so a becomes None, and print(a) shows None.

>[!note] The fix
>return 3.14 * self.r ** 2 — then print(c.area()) or total += c.area() both work.

>[!note] Rule of thumbs
>Methods calculate and return; the main program prints.

### A list of objects
``` python
class Rectangle:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def area(self):
        return self.x * self.y

rects = [Rectangle(2, 3), Rectangle(4, 5), Rectangle(1, 1)]
total = 0
for r in rects:
    total += r.area()
print(total)
```
***Screen***
27 

>[!important] Everything from week 6 works
>A loop over the list asks every object for its area: 6 + 20 + 1 = 27. Lists of objects can be sorted, filtered and searched like any list.

## Part 3. Special methods
**Without __str__**
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(3, 6)
print(p)
```
***Screen***
<__main__.Point object at 0x7f8fe0bfd730>
>[!important] What is 0x7f...?
>The object's address in memory - different on every run, and useless to be a reader

**With __str__**
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"({self.x}, {self.y})"

p = Point(3, 6)
print(p)
print("Point " + str(p))
```
***Screen***
(3, 6)
Point (3, 6)

### What does this program print?
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"({self.x}, {self.y})"

p = Point(3, 6)
print(p)
print([p])
```

>[!question]- Answer
>(3, 6)
**==🔴[<__ main __.Point object at 0x...>]==**

### Inside a list, Python uses **__repr__**
**Define __repr__ and lists look right now**
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point({self.x}, {self.y})"

pts = [Point(3, 6), Point(1, 2)]
print(pts)
print(pts[0])
```
***Screen***
[Point(3, 6), Point(1, 2)]
Point(3, 6)

>[!important] Two ways to show an object
>`__str__` - for print(p): readable,for users
>`__repr__`- for lists and the interpreter: precise, for programming

### Comparing objects:**__lt__, __eq__** and friends 
``` python
class Box:
    def __init__(self, x, y, z):
        self.x, self.y, self.z = x, y, z

    def getVolume(self):
        return self.x * self.y * self.z

    def __str__(self):
        return f"({self.x},{self.y},{self.z})"

    def __lt__(self, other):
        return self.getVolume() < other.getVolume()

    def __gt__(self, other):
        return self.getVolume() > other.getVolume()

    def __eq__(self, other):
        return self.getVolume() == other.getVolume()

a = Box(2, 4, 5)
b = Box(4, 5, 2)
print(a, "Volume:", a.getVolume())
print(b, "Volume:", b.getVolume())
print(a > b, a == b, a < b)

```
***Screen***
(2,4,5) Volume: 40
(4,5,2) Volume: 40
False True False


| You write | Python calls  |
| --------- | ------------- |
| a < b     | `a.__lt__(b)` |
| a <= b    | `a.__le__(b)` |
| a == b    | `a.__eq__(b)` |
| a != b    | `a.__ne__(b)` |
| a >= b    | `a.__ge__(b)` |
| a > b     | `a.__gt__()`  |

>[!important] You device what "smaller" means
>Boxes compare by volume: (2,4,5) and (4,5,2) are both 40, so == is True.

### What does this program print?
``` python
class P:
    def __init__(self, v):
        self.v = v

a = P(1)
b = P(1)
print(a == b, a == a, a.v == b.v)
```
***Screen***
False True True

>[!important] `a==b` is False
>Two separate objects with equal values — but P has no __eq__, so Python only checks whether a and b are the same object.

>[!tip] a.v == b.v is True
>Comparing the attributes compares numbers. Define `__eq__` to make a == b compare values.

>[!note]- Self note
>- **`a : P` (`v = 1`) və `b : P` (`v = 1`):** Hər ikisinin daxilindəki `v` atributunun dəyəri `1`-dir, amma yaddaşda **iki ayrı obyekt** yaradılıb.
>    
>- **`a == b` niyə `False`-dur?** Dəyərləri (`1` və `1`) eyni olsa da, ayrı-ayrı obyektlərdir və `P` sinfində `__eq__` yazılmayıb. Ona görə Python "eyni obyektdilərmi?" sualına `False` cavabını verir.
>    
>- **`a == a` niyə `True`-dur?** `a` özü ilə müqayisə olunur, yəni eyni obyektdir — nəticə `True`-dur.
>    
>- **`a.v == b.v` niyə `True`-dur?** Burada obyektlərin özü yox, içindəki `v` atributları (yəni adi `1 == 1` ədədləri) müqayisə olunur. Ədədlərin standart müqayisəsi dəyərlərə baxdığı üçün `True` çıxır.

### sort() uses **__lt__**
``` python
class Time:
    def __init__(self, h, m, s):
        self.h, self.m, self.s = h, m, s

    def __str__(self):
        return f"{self.h} {self.m} {self.s}"

    def __lt__(self, other):
        if self.h == other.h and self.m == other.m:
            return self.s < other.s
        if self.h == other.h:
            return self.m < other.m
        return self.h < other.h

times = [Time(10, 20, 30), Time(7, 30, 0),
         Time(23, 59, 59), Time(13, 30, 30)]
times.sort()
for t in times:
    print(t)
```
***Screen***
7 30 0
10 20 30
13 30 30
23 59 59

>[!note] Why only `__lt__`
>sort() only ever asks “is a < b?”. Define __lt__ and lists of your objects can be sorted, and min/max work too.

>[!note] The rule here
>Hours first; equal hours → minutes; equal minutes → seconds. The same Sorting-time problem as week 11, now with a class.

### Sorting with key=: no special method needed
``` python
class Time:
    def __init__(self, h, m, s):
        self.h, self.m, self.s = h, m, s

    def __str__(self):
        return f"{self.h} {self.m} {self.s}"

times = [Time(10, 20, 30), Time(7, 30, 0),
         Time(23, 59, 59), Time(13, 30, 30)]
times.sort(key=lambda t: (t.h, t.m, t.s))
print(*times, sep=" | ")
times.sort(key=lambda t: t.s, reverse=True)
print(*times, sep=" | ")
```
***Screen***
7 30 0 | 10 20 30 | 13 30 30 | 23 59 59
23 59 59 | 10 20 30 | 13 30 30 | 7 30 0

>[!important] key=lambda t:(...)
>For each object, the key gives the value to sort by. A tuple means: first criterion, then the next — like comparing words letter by letter.

>[!note] reverse=True
Sorts from largest to smallest. The second line sorts by seconds only, largest first.

>[!note] `__lt__` or key?
>`__lt__`: one natural order for the class. key: any order you need, right where you sort.

### In which order are the people printed?
``` python
class Person:
    def __init__(self, name, surname, year):
        self.name, self.surname, self.year = name, surname, year

    def __str__(self):
        return f"{self.surname} {self.name} {self.year}"

people = [Person("Murad", "Aliyev", 2004), Person("Aynur", "Aliyev", 2002),
          Person("Elvin", "Babayev", 2003), Person("Aynur", "Aliyev", 2005)]
people.sort(key=lambda p: (p.surname, p.name, -p.year))
for p in people:
    print(p)
```
***Screen***
Aliyev Aynur 2005
Aliyev Aynur 2002
Aliyev Murad 2004
Babayev Elvin 2003
>[!tip] Surname, then name, then the younger first


| Person             | key:(surname,name,-year)    |
| ------------------ | --------------------------- |
| Aynur Aliyev 2005  | ("Aliyev", "Aynur", -2005)  |
| Aynur Aliyev 2002  | ("Aliyev", "Aynur", -2002)  |
| Murad Aliyev 2004  | ("Aliyev", "Murad", -2004)  |
| Elvin Babayev 2003 | ("Babayev", "Elvin", -2003) |
>[!danger] The minus trick
>−2005 < −2002, so the person born in 2005 (younger) comes first — a descending order inside an ascending sort.

### **__add__**:operators for your own classes
``` python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __str__(self):
        return f"<{self.x}, {self.y}>"

u = Vector(1, 2)
v = Vector(3, 5)
print(u + v)
```
***Screen:***
<4, 7>

**u** *: Vector*      **v** *: Vector*        new
x = 1       +   x = 3       ===>  ==🟡x = 4 ==
y = 2           y = 5             ==🟡y = 7==  


| Operator | Method    |
| -------- | --------- |
| a + b    | `__add__` |
| a - b    | `__sub__` |
| a * b    | `__mul__` |
| len(a)   | `__len__` |
>[!warning] Returns a new object
>u + v builds a new Vector; u and v are unchanged. ***Seminar problem 14*** does the same for fractions.

## Part 4.Class attributes and files
``` python
class Student:
    school = "ASOIU"
    count = 0

    def __init__(self, name):
        self.name = name
        Student.count += 1

a = Student("Aynur")
b = Student("Elvin")
print(a.name, b.name)
print(a.school, b.school, Student.count)
```
***Screen***
Aynur Elvin
ASOIU ASOIU 2

>[!imprtant] Where Python looks
>a.school: not in a → found in the class. Change a class attribute through the class: Student.count += 1.

### What does this program print?
``` python
class Student:
    school = "ASOIU"

    def __init__(self, name):
        self.name = name

a = Student("Aynur")
b = Student("Elvin")
a.school = "ADA"
print(a.school, b.school, Student.school)
```

>[!question]- Answer
>**ADA ASOIU ASOIU**

>[!tip] Why only a?
>a.school = "ADA" puts a new attribute into a. It hides the class value for a only; b and Student still see "ASOIU".


### Objects from a CSV file
**people.csv**
Name,Age,Country↵
Alice,30,USA↵
Bob,25,UK↵
Charlie,35,Canada↵
``` python
import csv

class Person:
    def __init__(self, name, age, country):
        self.name = name
        self.age = int(age)
        self.country = country

    def __str__(self):
        return f"{self.name} ({self.age}, {self.country})"

people = []
with open("people.csv") as f:
    reader = csv.reader(f)
    next(reader)
    for name, age, country in reader:
        people.append(Person(name, age, country))

oldest = max(people, key=lambda p: p.age)
print(len(people), "people, oldest:", oldest)
```

>[!important] One line --> one object
>Weeks 11 and 12 together: each row becomes a Person; max(…, key=…) finds the oldest

### Real data as objects : NBA players
``` python
import csv

class Player:
    def __init__(self, name, team, pts):
        self.name, self.team, self.pts = name, team, float(pts)

    def __str__(self):
        return f"{self.name} ({self.team}) {self.pts}"

players = []
with open("2024-25.csv", encoding="utf-8") as f:
    reader = csv.reader(f)
    h = next(reader)
    for row in reader:
        name = row[h.index("Player")]
        team = row[h.index("TEAM")]
        pts = row[h.index("PTS")]
        players.append(Player(name, team, pts))

players.sort(key=lambda p: p.pts, reverse=True)
for p in players[:3]:
    print(p)
```
***Screen***
Giannis Antetokounmpo (MIL) 30.9
Nikola Jokić (DEN) 28.9
Jayson Tatum (BOS) 27.2



>[!important] Read like the task
>“Make a player from every row, sort the players by points, show the best three.” The class gives the code the same words.

>[!abstract] `__str__` decides the look
>print(p) shows name (team) points — defined once, used everywhere.

### Designing a class
1. Nouns in the task → attributes
2. Verbs and questions → methods
3. Rules ("no overdraft") → inside the methods
4. How it prints, compares, sorts → special methods5


| Task           | Attributes               | Methods                  |
| -------------- | ------------------------ | ------------------------ |
| a library      | title, author, available | borrow(), give_back()    |
| a bank account | owner, balance           | deposit(x), withdraw(x)  |
| a student      | name, grades             | average(), passed()      |
| a contest team | name, solved, penalty    | `__lt__` for the ranking |
>[!important] Start small
>Write __init__ and __str__ first, create one object and print it. Then add one method at a time.
