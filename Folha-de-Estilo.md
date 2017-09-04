# Introdução
Como exigência do cliente, o software deverá se implementado utilizado a linguagem Python, aliada do framework Django. Portanto, esta folha de estilo foi totalmente baseada no PEP 8, que é um artefato de convenções de código para Python.

# 1. Code Layout

## 1.1. Identation

**1.1.1. Use 4 spaces for identation level.**

_Wrong Example:_

```python
if (iterator > constant)
  do_something()
```

_Right Example:_

```python
if iterator > constant:
    do_something()


# Add a comment, which will provide some distinction in editors
# supporting syntax highlighting.
if (this_is_one_thing and
    that_is_another_thing):
    # Since both conditions are true, we can frobnicate.
    do_something()
```
**1.1.2. Lines are limited to a maximum of 80 characters**

_Wrong Example:_
```python
total = ((number_of_items * base_price) + (taxes * dollar_quotation) - (sub_total - commercial_discount))
```

_Right Example:_
```python
total = ((number_of_items * base_price) + (taxes * dollar_quotation)
         - (sub_total - commercial_discount))

with open('/path/to/some/file/you/want/to/read') as file_1, \
     open('/path/to/some/file/being/written', 'w') as file_2:
    file_2.write(file_1.read())
```

**1.1.3. Align operands with delimiter's opening.**

_Wrong Examples:_

```python
# Arguments on first line forbidden when not using vertical alignment.
foo = long_function_name(var_one, var_two,
    var_three, var_four)
```

```python
# Further indentation required as indentation is not distinguishable.
def long_function_name(
    var_one, var_two, var_three,
    var_four):
    print(var_one)
```

_Right Examples:_
```python
# Aligned with opening delimiter.
foo = long_function_name(var_one, var_two,
                         var_three, var_four)

# More indentation included to distinguish this from the rest.
def long_function_name(
        var_one, var_two, var_three,
        var_four):
    print(var_one)

```
**1.1.4. Closing brace/bracket/parenthesis may be lined up under the first character of the line that starts the multi-line construct.**

_Wrong Example:_

```python
my_vector = [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9]
```

_Right Example:_
```python
my_vector = [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9
]

result = some_function_that_takes_arguments(
    'a', 'b', 'c',
    'd', 'e', 'f',
)
```

**1.1.5. A line should break after a binary operator**

_Wrong Example:_
```python
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```

_Right Example:_
```python
income = (gross_wages +
          taxable_interest +
          (dividends - qualified_dividends) -
          ira_deduction -
          student_loan_interest)
```

## 1.2. Blank Lines

**1.2.1. Surround top-level function and class definitions with two blank lines.**

**1.2.2. Method definitions inside a class are surrounded by a single blank line.**

**1.2.3. Blank lines may be used to separate groups of related functions. Blank lines may be omitted between a bunch of related one-liners.**

_Wrong Example:_
```python
var_1 = 0
var_2 = 2 ** 5
result = var_1 + var_2
string_1 = “Hello ”
string_2 = “World!”
phrase = string + string2
```

_Right Example:_
```python
var_1 = 0
var_2 = 2 ** 5
result = var_1 + var_2

string_1 = “Hello ”
string_2 = “World!”
phrase = string + string2
```

## 1.3. Imports
**1.3.1. Imports should be on separate lines**

_Wrong Example:_
```python
import sys, os
```

_Right Example:_
```python
import os
import sys
```

**1.3.2. Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.**


# 2. Comments Structure


<br/><b>2.1 Comments should be complete sentences.</b>
<br/><b>2.2 All comments must have a blank line above before begins</b>
<br/><b>2.3 Comments must have a maximum of 75 characters per line</b>
<br/><b>2.4 Single line comments must be written with # (space) (comment)</b>
<br/><b>2.5 All comments must be idented with the code</b>
<br/><b>2.6 All comments must begin with first letter capitalized</b>
<br/><b>2.7 All comments must be written in English</b>

_Wrong Example:_
```python
# Loop to iterate in the range of table
  for x in range(0, 3):
#Imprimindo a interação
    print(x)
```
_Right Example:_

```python
  # Loop to iterate in the range of table

  for x in range(0,3):

  # Printing the iterator

    print(x)
```
<br/><b>2.8 Multiple line comments must be writed with """ (space) (comment) (space) """ at the end</b>
<br/><b>2.9 Lines bellow the first one must be allign with the line above</b>

_Wrong Example:_
```python
# Loop to iterate in the range of table bla bla bla bla bla bla
# Bla bla bla bla bla bla bla
for x in range(0, 3):

#Printing the iterator
print(x)
```
_Right Example:_
```python

""" Loop to iterate in the range of table
      of students """

for x in range(0, 3):

      # Printing the iterator iterator iterator iterator

      print(x)
```
## 3. Organizing control structures

<br/><b>3.1 Use '(' in paraghaphs decision structures </b>

_Wrong Example:_
```python
if age >= 18:
print (maior de idade)
```
_Right Example:_
```python
if (age >= 18):
   print (maior de idade)
```
<br/><b>3.1 In a Big conditions put space between they</b>
<br/>_Wrong Example:_
```python
if((name=='Carlos'and age==10)or(name=='Ana'and age == 8)):
```
_Right Example:_
```python
if((name == 'Carlos' and age == 10) or (name == 'Ana' and age == 8)):
```
<br/><b>3.1 Put white lines between paraghaphs</b>

_Wrong Example:_
```python
name = input ('digite seu nome')<br />
age = input ('digite sua idade')<br />
people = People(name , age) <br />
print(people.getName()) <br />
print(people.getAge()) <br />
```
_Right Example:_
```python
name = input ('digite seu nome')<br />
age = input ('digite sua idade') <br />

people = People(name,age) <br />

print(people.getName()) <br />
print(people.getAge()) <br />
```
## 4. Indentation of control structures

<br/><b>4.1 When a structure is subordinated to another, it should be indented under that structure.</b>

_Right Example:_

```python

if (var_1 > 100):
    do_this( )
else:
    do_that( )

```
_Wrong Example:_

```python

if (var_1 > 100):
    do_this( )
    else:
    do_that( )

```
(Wrong because the _else_ instruction is indented under the _for_ instruction, but is not subordinated to it)

<br/><b>4.2 Complicated expressions</b>

In overly complicated instructions you should write each condition in a line, aligned with the condition's open character.

_Right Example:_
```python
if (((var_1 > var_2) && (var_1 > var_3)) ||
    ((var_1 > 1) && (var_2 < 10)) ||
    (var_3 = 0)):
        do_this( )
else:
   do_that( )
```
_Wrong Example 1:_
```python
if (((var_1 > var_2) && (var_1 > var_3)) ||
((var_1 > 1) && (var_2 < 10)) ||
(var_3 = 0)):
    do_this( )
else:
    do_that( )
```
_Wrong Example 2:_
```python
if (((var_1 > var_2) && (var_1 > var_3)) || ((var_1 > 1) && (var_2 < 10)) || (var_3 = 0)):
    do_this( )
else:
    do_that( )
```

## 5. Routines

<br/><b>5.1 Use blank lines to separate parts of the routine.</b>

_Right example:_
```python
def showAccount(accountNumber):

    print(accountNumber)

def retrieveAccount(accountNumber):

    findNumber()

```
_Wrong example:_

```python

def showAccount(accountNumber):
    print(accountNumber)
def retrieveAccount(accountNumber):
    findNumber()

```
<br/><b>5.1 Use standart identation on the parameters of the routine

_Right example:_
```python

def setBalance (
    id ,
    balance,
    date,
    user
):

```
_Wrong example:_

```python

def setBalance (id, balance, date, user):

```

## 6. Naming Conventions

<br/><b>6.1 Avoid characters 'l' (lowercase letter 'L'), 'O' (uppercase letter 'o') or 'I' (uppercase letter 'i') as single character variable names.</b>

<br/><b>6.2 Class names should use the CapitalizedWords convention.</b>

_Right example:_

```python

class PersonNames:

```

_Wrong example:_

```python

class person_Names:

```

<br/><b>6.3 Variable shoud use lower_case_with_underscores convention.</b>

_Right example:_

```python

person_name = "John"
person_last_name = "Smith"

```

_Wrong example:_

```python

PersonName = "John"
PersonLastName = "Smith"

```

<br/><b>6.4 Type variables should use short names following CapitalizedWords convention.</b>

_Right example:_

```python

AnyStr = Var('AnyStr', bytes, str)

```

_Wrong example:_

```python

any_str = Var('any_str', bytes, str)

```


<br/><b>6.5 Exeption names should follow class naming convention with the suffix "Error".</b>

_Right example:_

```python

except IOError:

```

_Wrong example:_

```python

except i_o_error:

```

<br/><b>6.6 Function and method names should be lowercase, with words separated by underscores.</b>

_Right example:_

```python

def calc_total(number_1, number_2):

```

_Wrong example:_

```python

def calcTotal(number_1, number_2):

```

<br/><b>6.7 Constants should be written in UPPERCASE with underscores separating words.</b>

_Right example:_

```python

MAX_SIZE = 25

```

_Wrong example:_

```python

max_size = 25

```