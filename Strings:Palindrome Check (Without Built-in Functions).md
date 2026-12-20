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
string = "google"
reverse = ""

for i in string:
    reverse = i + reverse

if string == reverse:
    print("Palindrome")
else:
    print("Not a Palindrome")


## Output
Not a Palindrome
## Result
## **Ex: Strings – Palindrome Check in Python (Without Built-in Functions)**

### **Aim**

To write a Python program to check whether the string `"google"` is a palindrome or not, without using built-in palindrome checking functions.

### **Program**

```
string = "google"reverse = ""for i in string:    reverse = i + reverseif string == reverse:    print("Palindrome")else:    print("Not a Palindrome")
```

### **Output**

```
Not a Palindrome
```

### **Result**

Thus, the Python program to check whether the string "google" is a palindrome without using built-in palindrome checking functions was executed successfully, and the expected output was obtained.
