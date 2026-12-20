# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
text = "google"
rev = text[::-1]

if text == rev:
    print(text, "is a palindrome.")
else:
    print(text, "is not a palindrome.")


```
## Output

<img width="1431" height="340" alt="{574C7184-9B33-4CBD-8E13-04B773558A8B}" src="https://github.com/user-attachments/assets/e35d5605-4f9f-4c2a-805c-5cac15d1df79" />


## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was successfully executed, and the output was verified.
