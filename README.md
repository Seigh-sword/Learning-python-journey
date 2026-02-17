# Learning python journey
Hello! I will showcase my training from a vibe coder to, a python dev read all of the documentations, and check out all the websites and programs and what I have built. Its all, levels and, points which I get, Welcome to my journey!

# Level 1 to 5

## level 1
- I started with **[codecademy](https://www.codecademy.com/learn)**
- started with the python3 basics
- learned things about python.
- ran my first code
  ***
  ```python
  my_name = "Seigh_sword"
  print("Hello and welcome " + my_name + "!")
  ```
***

- Learning about comments.
  
***

  ```py
  # this is a comment, still learning its a basic I know this.
  ```
***

- started the most basic command `print(" hello, world! ")`
- **MY FIRST `Hello world!`**

***
```py
print("Hello world!")
```
output:
```output
Hello world!
```

***

- Ok, thats all for today I will continue tommarrow untill then **bye👋**

### level 2

- learning ```input```...
- running my code:

  ***
```python
name = input("Name: ")
print("Hey! " + name + " How are you?)
 ```

output:

```output

Name: example Hey! example How are you?

```

***
- learning about ``` f-strings ```

**re-made code with f-strings**

***

```python
name = input("Whats your name? \n")
print(f"Hey! {name} how are you?")
```

output:
```output

Whats your name? example
Hey! example How are you?

```

***

- Its much better now with some, things added, and re-polished
- Learning how, to run `math` with `int`

```python

x = int(321)
y = int(284)

print(x+y)

```

output:

```output

605

```

***

- experimenting...

### Basics

- use `-` for subtraction.
- use `+` for addition.
- use `/` for division.
- use `*` for multiplication.

**Always use `int()` and, not plain numbers, if you want to convert a string into a whole number**

***

- learing about `if then`, and ``else,``
- learing more, and info about ``elif``
- ohh this, one is... Ya, kinda tricky but I think I can do this!
- understanding how, they all work...
- learning different types of operators.

```python
name = input("whats your name? \n")

if name == "example":
    print("Hey! how are you example?")
else:
    print(f"Hey {name}! how are you?")
```

- running...

output:

```output

whats your name? 
Hey! how are you example?

```

**OR**

output:

```output
whats your name? 
Hey jhon! how are you?
```

***
- ***ok thats all for today! wiill continue with if then and, more tomorrow👋***

## Day 3

- learning more operators...
- experimenting with them, and learning about them.
- learning about `elif` and its usages.
- hmm, so `elif` is short for, `else if`, interesting... well its hard.

- running my code:

```python
guess = int(input("guess the number between, 1 to 3: \n"))

if guess < int(2):
  print(f"{guess} is small try again.")
elif guess == int(2):
  print(f"It was {guess} good job!")
else:
  print(f"{guess} is big, try again")
```

output:

```output1
guess the number between, 1 to 3: 
1 is small try again.
```

**OR**

```output2
guess the number between, 1 to 3: 
It was 2 good job!
```

**OR**

```output3
guess the number between, 1 to 3: 
3 is big, try again
```
***

**I will take a break and, continue, and enter level 4**

## level 4

- I have a made a new `xp system` where, when I learn a hard command, I get more points also, I will be using **Gemini** as, I cant find a website which, allows me, to learn python free.

- learning about `loop`

<img width="350" height="250" alt="image" src="https://github.com/user-attachments/assets/bed2077b-72ff-4af7-9009-435475ddd7f6" />

- running my code...
- checking if there are any errors

```python

guess = 0

while guess != 2:
    guess = int(input("guess the number from 1 to 10: \n"))

    if guess == 2:
        print(f"It was {guess} good job!")
    elif guess < 2:
        print(f" {guess} is small, try again \n")
    elif guess > 2:
        print(f" {guess} is big, try again \n")

print("thanks for playing!")

```
output:

```output
guess the number from 1 to 10: 
1
 1 is small, try again 

guess the number from 1 to 10: 
3
 3 is big, try again 

guess the number from 1 to 10: 
4
 4 is big, try again 

guess the number from 1 to 10: 
5
 5 is big, try again 

guess the number from 1 to 10: 
6
 6 is big, try again 

guess the number from 1 to 10: 
7
 7 is big, try again 

guess the number from 1 to 10: 
8
 8 is big, try again 

guess the number from 1 to 10: 
9
 9 is big, try again 

guess the number from 1 to 10: 
2
It was 2 good job!
thanks for playing!
```

***

- I am litterally surprised that, I am achiving this first try!
- `Xp = 600` Yay! now lets learn about ` for loop ` we have learnt ` while loop ` now, its going to be ` for loop `

```python
for i in range(1,6):
    print(f"count: {i}")
print("Done counting!")
```

output:

```output
count: 1
count: 2
count: 3
count: 4
count: 5
Done counting!
```

***

- So, I have learnt, it from... **[scratch!](https://scratch.mit.edu/)** Yes...  its the `loop` and, `repeat ( i ) times` blocks.
- ``Xp = 700`` Yay! now I have 700 points!

- Ok, I will return in a bit!

## level 5

- learning about `functions`
- learning how to use the `def` command, and more...
- running my code...
- checking for mistakes...
- Oops, forgot to close a bracket...
- fixing that... and... its **DONE**!

```python
def hello(user):
    print(f"Hello! {user} how are you?")

hello(input("Whats your name? \n"))
```

output:

```output
Whats your name? 
example
Hello! example how are you?
```

***

- `Xp = 800` Yay! just `200` xp points, from `````````````````1000`````````````````
- ok... so, what next let me check and...
- Ok, I found something its... `return`
- its... a command which, gives a, variable which is request
- let me try it... and...

```python
def square_number(i):
    return i * i

x = square_number(5)

print(f" the square number is... {x}")

```

output: 

```ouput

 the square number is... 25

```

***

- ```xp = 950``` yay! just... `50` away from, ```````````````````````````````````````````````````````````````````````````````````````````````````````````````````````````````````1000``````````````````````````````````````````````````````````````````````````````````````````````````````````````````````````````````` this, is awsome!

- I combined my knowledge and, made this with my newly learnt `list variables`

```python
names = ["john" , "example" , "tina" , "person1" , "person2" , "person3" ]

for i in names:
    print(i)

```
output:

```output

john
example
tina
person1
person2
person3

```

- ``xp = 1000`` Yay! finnally I reached 1000.

***

Thats all, for this little series I, will still continue but... I will not document anything thats all... I will continue to make different projects and, try python... BYE!
