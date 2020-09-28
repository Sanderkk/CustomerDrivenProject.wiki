## Code Convention Philosophy
>  Our code convention philosophy: Code is far more read than it is written, so we will favor read-time convenience to write-time convenience. 

These conventions are based on Simon McConnell’s framework for code conventions from the book Code Complete.

***

## Frontend code formatter
[Prettier](https://github.com/prettier/prettier-vscode)

Tip: enable formatOnSave to automatically format your file when saving:
* Make sure you have Prettier extension installed in VSCode
* Open VSCode settings (`Ctrl+,`)
* Search formatOnSave
* Enable `Editor: Format On Save` checkbox


## General Conventions
### Human Language
English Language when naming variables, functions, classes and comments

Use descriptive language when naming functions/variables. They should be self-explanatory.


```python
#BAD
mxpl = 7
current = datetime.datetime.now()

def date():
  return current
```

```python
#GOOD
max_people = 7
current_date = datetime.datetime.now()

def getCurrentDate():
  return current_date
```

### Computer Language
#### Javascript - camelCase
```javascript
const camelCaseVariable = "This looks good"
```
#### Json - camelCase
```json
{
"camelCaseVariable" : "This looks good"
}
```
#### CSS - underscore
```css
.navbar_logo{
    float: left
}
```
#### C#
##### Naming rules
Naming rules follow [Microsoft’s C# naming guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines). Where Microsoft’s naming guidelines are unspecified (e.g. private and local variables), rules are taken from the [CoreFX C# coding guidelines](https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md)

##### Code style
We follow [Microsoft C# Coding Conventions for code and layout](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions).

### No Magic numbers
This is numbers directly in the functions that serve a specific value.
``` python 
# BAD
if password_length > 7:
    print("Password has to be shorter")
```
```python 
# GOOD
MAX_PASSWORD_LENGTH = 7
if password_length > MAX_PASSWORD_LENGTH:
    print("Password has to be shorter")

```


## Naming Specifics
### Constants
UPPERCASE_LETTERS with snake_case

```python
MAX_PASSWORD_LENGTH = 99
```

### Boolean 
Use positive boolean names

```python 
#BAD
notFound = true

#GOOD
found = true
```