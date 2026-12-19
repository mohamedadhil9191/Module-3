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
         def palindrome(a):
             d=a[::-1]
             if a==d:
                 print("The entered string is palindrome")
             else:
                 print("The entered string is not palindrome")
         a=input()
         palindrome(a)

## Output
<img width="1172" height="221" alt="image" src="https://github.com/user-attachments/assets/d9f9c337-cd65-4862-9ad8-08d708279bd4" />

## Result
The program successfully checks whether the string 'google' is a palindrome or not
