# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
# Sort Dictionary by Keys and Values

dictionary = {'banana': 3, 'apple': 1, 'mango': 2, 'orange': 4}

print("Original Dictionary:", dictionary)

# Sort by Keys
sorted_by_keys = dict(sorted(dictionary.items()))
print("Sorted by Keys:", sorted_by_keys)

# Sort by Values
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by Values:", sorted_by_values)

## Sample Output
Original Dictionary: {'banana': 3, 'apple': 1, 'mango': 2, 'orange': 4}
Sorted by Keys: {'apple': 1, 'banana': 3, 'mango': 2, 'orange': 4}
Sorted by Values: {'apple': 1, 'mango': 2, 'banana': 3, 'orange': 4}
## Result
Thus the Python program to sort a dictionary by keys and values was executed successfully and the output was verified.
