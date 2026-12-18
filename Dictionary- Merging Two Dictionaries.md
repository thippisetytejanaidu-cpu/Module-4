## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

# Merging Two Dictionaries

dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

def merge(d1, d2):
    merged = {**d1, **d2}
    return merged

print("Dictionary 1:", dict1)
print("Dictionary 2:", dict2)
print("Merged Dictionary:", merge(dict1, dict2))

## Output
Dictionary 1: {'a': 10, 'b': 20}
Dictionary 2: {'c': 30, 'd': 40}
Merged Dictionary: {'a': 10, 'b': 20, 'c': 30, 'd': 40}
## Result
Thus the Python program to merge two dictionaries using the ** unpacking operator was executed successfully and the output was verified.
