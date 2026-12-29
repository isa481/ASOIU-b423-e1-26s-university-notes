# [[Proqramlaşdırmanın əsaslərı (roadmap)|BACK]]
#programing 
## Part 1. Inheritance
### Parent and Child
``` python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        print("Hi, I am", self.name)

class Student(Person):
    pass

s = Student("Aysel", 19)
s.greet()
print(s.age)
```
***Screen***
Hi, I am Aysel
19
>[!note] class Student(Person)
>The parent goes in brackets. Student has no code of its own, yet s has a name and an age and can greet(): it inherits all of it from Person.

### Words for the same idea
>[!note] Parent class -----> base class = superclass

>[!note] Child class -----> derived class = subclass 

![[Pasted image 20261213140221.png]]

>[!important] Read the arrow as "is a"
>A Student is a Person, and a Teacher is a Person. Not the other way round: a Person is not always a Student. **One parent can have many children**.

### A child can add its own methods
``` python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        print("Hi, I am", self.name)

class Student(Person):
    def study(self, subject):
        print(self.name, "studies", subject)

s = Student("Aysel", 19)
s.greet()
s.study("Python")

p = Person("Nigar", 45)
p.study("Python")
```
***Screen***
Hi, I am Aysel
Aysel studies Python
**==🔴AttributeError: 'Person' object has no attribute 'study'==**

>[!tip] One direction only
>A Student can do everything a Person can, **plus study()**. **The parent knows nothing about its children**: p is a plain Person, so p.study() fails.

### What does this program print?
``` python
class Animal:
    def __init__(self, name):
        self.name = name

    def info(self):
        return "I am " + self.name

class Dog(Animal):
    def fetch(self):
        return self.name + " fetches the ball"

d = Dog("Rex")
print(d.info())
print(d.fetch())
a = Animal("Tom")
print(a.fetch())
```

>[!question]- Answer
>I am Rex
>Rex fetches the ball
>**==🔴AttributeError: 'Animal' object has no attribute 'fetch'==**

>[!important] Line by line
>d is a Dog: info() comes from Animal, fetch() from Dog. a is an Animal, and Animal has no fetch(), so the third print stops with ==🔴**AttributeError**==. The first two lines are already printed.

## Part 2. Overriding and super()

### Overriding: the child's version wins
``` python
class Animal:
    def speak(self):
        return "..."

    def sleep(self):
        return "Zzz"

class Cat(Animal):
    def speak(self):
        return "Meow"

a = Animal()
c = Cat()
print(a.speak(), a.sleep())
print(c.speak(), c.sleep())
```
***Screnn***
... Zzz
Meow Zzz
![[Pasted image 20261213142547.png]]

>[!note] Same name = replaced
>Cat writes its own speak(), so c.speak() gives Meow. Cat does not write sleep(), so c.sleep() still uses Animal's.

### How Python finds a method
![[Pasted image 20261213143832.png]]

>[!warning] c.speak() Cat->found

>[!note] c.sleep()  cat x --> Animal --> Found

>[!danger] c.fly() Cat x --> Animal x --> object x AttributeError

### What does this program print?
``` python
class A:
    def hello(self):
        return "A hello"

    def bye(self):
        return "A bye"

class B(A):
    def hello(self):
        return "B hello"

x = B()
y = A()
print(x.hello(), x.bye())
print(y.hello())
```

>[!question]- Answer
>B hello A bye
A hello

>[!tip] Follow the search
>x is a B. hello() is found in B, so B's version runs. bye() is not in B, so Python goes up to A. y is an A: it only ever sees A's methods, even though B exists.

### super().`__init__`: the parent sets up its part
``` python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Student(Person):
    def __init__(self, name, age, university):
        super().__init__(name, age)
        self.university = university

s = Student("Aysel", 19, "ASOIU")
print(s.name, s.age, s.university)
```
***Screen***
Aysel 19 ASOIU

1.Student("Aysel", 19, "ASOIU") runs Student's `__init__`.
2.`super().__init__(name, age)` runs Person's `__init__:` it sets name and age.
3.Back in Student: it sets university.
![[Pasted image 20261213153536.png]]

### What does this program print?
``` python
class Person:
    def __init__(self, name):
        self.name = name

    def greet(self):
        return "Hi, " + self.name

class Student(Person):
    def __init__(self, name, group):
        self.group = group

s = Student("Murad", "B423")
print(s.group)
print(s.greet())
```

>[!question]- Answer
>B423
> **==🔴AttributeError: 'Student' object has no attribute 'name'==**

>[!important] Why name is missing
>Student writes its own __init__, so Person's __init__ never runs: s gets group but no name. greet() is inherited, but it needs self.name. Fix: super().__init__(name) as the first line of Student's __init__.

### super() works in any method
``` python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}, {self.age}"

class Student(Person):
    def __init__(self, name, age, university):
        super().__init__(name, age)
        self.university = university

    def __str__(self):
        text = super().__str__()
        return text + ", " + self.university

print(Person("Nigar", 45))
print(Student("Aysel", 19, "ASOIU"))
```
***Screen***
Nigar, 45
Aysel, 19, ASOIU

>[!tip] Extend, don't copy
>Student's `__str__` asks Person's `__str__` for "Aysel, 19" and adds the university. If the parent's format changes, the child follows automatically.

### What does this program print?
``` python
class Ticket:
    def __init__(self, price):
        self.price = price

    def cost(self):
        return self.price

class VipTicket(Ticket):
    def cost(self):
        return super().cost() * 2 + 10

class StudentTicket(Ticket):
    def cost(self):
        return self.price // 2

tickets = [Ticket(20), VipTicket(20), StudentTicket(20)]
for t in tickets:
    print(t.cost())
```
***Screnn***
20
50
10

>[!tip] Each object,its own cost()
>Ticket(20) uses Ticket.cost: 20. VipTicket calls super().cost(), which is 20, then 20 * 2 + 10 = 50. StudentTicket replaces cost completely: 20 // 2 = 10. The loop calls the same t.cost() every time.

## Part 3.Polymorphism

### The same call, a different method for each object
``` python
import math

class Shape:
    def area(self):
        return 0

class Circle(Shape):
    def __init__(self, r):
        self.r = r
    def area(self):
        return math.pi * self.r ** 2

class Rect(Shape):
    def __init__(self, a, b):
        self.a, self.b = a, b
    def area(self):
        return self.a * self.b

shapes = [Circle(1), Rect(2, 3), Circle(2)]
for s in shapes:
    print(f"{s.area():.2f}")
```
***Screen***
3.14
6.00
12.57

![[Pasted image 20261213155208.png]]

>[!note] poly = many, morph = form
>s.area() is one line of code. For a circle it runs Circle.area, for a rectangle Rect.area.

### Why it matters: no if/elif on the kind
``` python
# without polymorphism
for s in shapes:
    if s.kind == "circle":
        area = math.pi * s.r ** 2
    elif s.kind == "rect":
        area = s.a * s.b
    elif s.kind == "triangle":
        area = s.base * s.h / 2
    print(f"{area:.2f}")
```
```python
# with polymorphism
for s in shapes:
    print(f"{s.area():.2f}")
```

>[!tip] Adding a new shape
>Without: find every if/elif in the program and add a branch. With: write one new class with its own area(). The loop does not change.

### What does this program print?
``` python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

    def introduce(self):
        return self.name + ": " + self.speak()

class Dog(Animal):
    def speak(self):
        return "Woof"

class Fish(Animal):
    pass

for a in [Dog("Rex"), Fish("Nemo"), Animal("X")]:
    print(a.introduce())
```
***Screen***
Rex: Woof
Nemo: ...
X: ...

>[!tip] self is the real object
>introduce() is written only in Animal, but self.speak() looks in the object's own class first. For Rex that is Dog.speak: Woof. Fish has no speak(), so it goes up to Animal: ... The parent's code adapts to every child.

### Duck typing: no common parent needed
``` python
class Dog:
    def speak(self):
        return "Woof"

class Robot:              # not an Animal at all
    def speak(self):
        return "Beep boop"

for thing in [Dog(), Robot()]:
    print(thing.speak())
```
***Screen***
Woof
Beep boop

>[!note] if it quacks like a duck...
>Python does not check the class. It only looks for a method called speak() in the object when the line runs. Dog and Robot share no parent, and the loop still works.

>[!note] Inheritance or not?
>Inheritance is for sharing code. Polymorphism only needs the same method name. You will use both together most of the tim
>e.

### What does this program print?
``` python
class Duck:
    def sound(self):
        return "Quack"

class Robot:
    def sound(self):
        return "Beep"

class Stone:
    pass

for thing in [Duck(), Robot(), Stone()]:
    print(thing.sound())
```
***Screen***
Quack
Beep
**==🔴AttributeError: 'Stone' object has no attribute 'sound'==**

>[!note] Checked when the line runs
>Duck and Robot both have sound(). Stone has none, and neither has object, its parent. Python finds this out only when it reaches Stone in the loop, after printing Quack and Beep.

### You have used polymorphism since Week 1
``` python
print(5 + 3)
print("ab" + "cd")
print([1, 2] + [3])
print(len("hello"), len([4, 5, 6]))
```
***Screen***
8
abcd
[1, 2, 3]
5 3

>[!note] One operator,many types
> `+` adds numbers but joins strings and lists. len counts characters in a string and items in a list. Each type brings its own version.

>[!tip] And week 12
>`print(p) calls p.__str__(), and sort() calls __lt__.` Writing them for your own class was polymorphism: the same print, your own text.

## Part 4.Designing hiearchies

### Every class has a parent: object
``` python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(3, 4)
print(p)
print(Point.__bases__)
```
***Screen***
<`__main__`.Point object at 0x7f54ff537230>
(<class 'object'>,)

>[!note] class Point: means class Point(object):
>Point.`__bases__` shows the parent: object. Every class inherits a few methods from it, such as `__str__` and `__eq__`.

>[!tip] That strange text is object's `__str__`
>Point has no `__str__`, so print uses object's: the class name and a memory address, which changes on every run. Writing your own `__str__` in Week 12 was overriding it.

### Inheritance can go several levels deep
``` python
class Animal:
    def __init__(self, name):
        self.name = name

    def eat(self):
        return self.name + " eats"

class Dog(Animal):
    def speak(self):
        return self.name + " says Woof"

class Puppy(Dog):
    def play(self):
        return self.name + " plays"

p = Puppy("Bobik")
print(p.eat())
print(p.speak())
print(p.play())
```
***Screen***
Bobik eats
Bobik says Woof
Bobik plays

![[Pasted image 20261213173135.png]]

### isinstance: is this object a...?
``` python
class Person:
    pass

class Student(Person):
    pass

s = Student()
p = Person()
print(isinstance(s, Student), isinstance(s, Person))
print(isinstance(p, Student))
print(issubclass(Student, Person))
print(issubclass(Person, Student))
print(isinstance(5, int), isinstance("5", int))
```
***Screen***
True True
False
True
False
True False

>[!note] isinstance(obj, C)
>True if obj was built from C or from any child of C. A Student is also a Person; a Person is not a Student.

>[!note] issubclass(B, A)
>The same question for classes: is B a child (or grandchild) of A?

### What does this program print?
``` python
class A:
    def who(self):
        return "A"

class B(A):
    pass

class C(B):
    def who(self):
        return "C" + super().who()

c = C()
b = B()
print(c.who(), b.who())
print(isinstance(c, A), isinstance(b, C))
```

>[!question]- Answer
>CA A
>True False

>[!tip] Up the chain
>c.who() is C's own: "C" + super().who(). B has no who(), so super() lands in A: CA. b.who() also finds A's: A. c is a C, which is a B, which is an A: True. b is a B, not a C: False.

## is a, or has a?
![[Pasted image 20261213174025.png]]

![[Pasted image 20261213174045.png]]


### Designing a small hierarchy
#### 1. List the classes 
Car and Truck: brand, year, plus doors or load
#### 2. Move the shared part up
brand, year and describe() go into Vehicle.
#### 3.Override what differs
Each child writes its own describe(), starting with super().
#### 4.Check every arrow
Say it: a Car is a Vehicle. If it sounds wrong, use has a.

![[Pasted image 20261213174413.png]]