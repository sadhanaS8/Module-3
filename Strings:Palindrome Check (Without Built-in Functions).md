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
    print("Palindrome")
else:
    print("Not a palindrome")
```

## Output

<img width="1265" height="527" alt="image" src="https://github.com/user-attachments/assets/bab92210-5390-40e7-b363-d69db1bbde8c" />


## Result
Thus, the Python program to check whether the string "google" is a palindrome was written and executed successfully, and the output was verified.
