# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Words without 'e':", l1)
```
## Output

<img width="1528" height="477" alt="{D04E43A8-63ED-4A12-A60F-99D13D77F2A0}" src="https://github.com/user-attachments/assets/48394293-4d8d-452e-a6a0-c68922cd4813" />


## Result
Thus, the Python program to filter words that do not contain the letter 'e' using the re module was successfully executed, and the output was verified.
