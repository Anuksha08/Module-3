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

Add code here
```
s = "google"
rev = s[::-1]

if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")
```
## Output
<img width="981" height="450" alt="image" src="https://github.com/user-attachments/assets/a7f52c61-3599-4dcf-9834-0d3212e11c0b" />


## Result
The code is executed successfully!!
