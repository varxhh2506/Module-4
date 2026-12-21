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
d = {'b': 30, 'a': 10, 'c': 20}

print("Original Dictionary:", d)

# Sort by keys
key_sort = dict(sorted(d.items()))

print("Sorted by Keys:", key_sort)

# Sort by values
value_sort = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by Values:", value_sort)

## Sample Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4a1b7d73-eb3b-40f5-8151-49378dadddef" />

## Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully.

