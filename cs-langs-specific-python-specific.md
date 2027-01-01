
# Specific syntax for Python

## Freaking important, basic libraries for all sorts of stuff

```python
import math # because when does anything with computers involve math?
import sys # exit, more than anything else
import os # for just about any local file manipulation
import random # when you want a rando thing to happen
```

## Sanity check

```python
# all 97 characters that can be typed on a standard US keyboard
characters = r"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*()-_=+[]{}\\\|;:'\"<>,./?`~"
for char in input:
    if char not in characters:
        sys.exit("\nYou are either using a non-US standard keyboard, or that's not normal text")
```

## Natively stick text inside other text

```python
for i, char in enumerate(word):
    if char == desired_text:
        result = result[:i]+desired_text+result[i+1:]
```

## String formatting

```python
string.upper() # UPPER CASE
string.lower() # lower case
string.capitalize() # Capitalize first character
string.title() # Capitalize First Letter Of Each Word
string.swapcase() # fLIPS tHE cASE
string.casefold() # lower case, but aggressive
string.isalpha() # test: is Latin, Greek, Cyrillic, or Chinese characters
string.isdigit() # test: is 0-9, Arabic-Indic digits, superscripts, or circled digits
string.isalnum() # test: isalpha or isdigit
string.islower() # test: 1+ cased character exists, and all cased characters are lowercase
string.isupper() # test: 1+ cased character exists, and all cased characters are uppercase
string.isspace() # test: 1+ characters, and every character is whitespace
string.istitle() # test: every word starts uppercase and everything else is lowercase
string.isnumeric() # test: every character is broadly number-based
string.isdecimal() # test: every character can write a base-10 number, includes Arabic-Indic and Devangari but excludes superscripts, fraction characters, and Roman numerals
string.isprintable() # test: all characters can display normally and aren't control or formatting codes
string.isidentifier() # test: can be a legal Python name
string.startswith(prefix) # test: characters are at the beginning of the string
string.endswith(suffix) # test: characters are at the end of the string
```

## Dictionary manipulation

```python
# view objects
dictionary.items() # return everything as comma-separated tuples
dictionary.keys() # return all the keys
dictionary.values() # return all the values
dictionary.get(key, default) # return the specified value

# delete from dictionary
dictionary.clear() # delete everything inside
dictionary.pop(key, default) # delete the key-value pair and return that value
dictionary.popitem() # delete and return the last inserted key-value

# add to dictionary
dictionary.update({key: value, key2: value}) # add or overwrite key-value pairs
dictionary[key] = value # update the value if found

# assignment/duplication
variable = dictionary # same object
variable = dict(dictionary) # shallow-copied object, where the items are still the same objects as a plain dictionary
variable = dictionary.copy() # same as dict(dictionary), but respects subclass overrides
variable = copy.deepcopy(dictionary) # full and independent copy, requires importing "copy"
```
