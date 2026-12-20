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
import re

words = ["apple", "cat", "dog", "pen", "fish", "book"]

result = [word for word in words if not re.search("e", word)]

print("Original list:", words)
print("Words without letter 'e':", result)
## Output
Original list: ['apple', 'cat', 'dog', 'pen', 'fish', 'book']
Words without letter 'e': ['cat', 'dog', 'fish', 'book']
## Result
## **Ex: Regex in Python – Filter Words Without the Letter 'e'**

### **Aim**

To write a Python program that filters out and returns all elements from a list that do not contain the letter `'e'`, using regular expressions (regex).

### **Program**

```
import rewords = ["apple", "cat", "dog", "pen", "fish", "book"]result = [word for word in words if not re.search("e", word)]print("Original list:", words)print("Words without letter 'e':", result)
```

### **Output**

```
Original list: ['apple', 'cat', 'dog', 'pen', 'fish', 'book']
Words without letter 'e': ['cat', 'dog', 'fish', 'book']
```

### **Result**

Thus, the Python program to filter words without the letter `'e'` using regular expressions was executed successfully, and the expected output was obtained.
