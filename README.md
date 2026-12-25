#  Python – Data Structures & Decision Logic

### Lists • Dictionaries • Sets • If-Elif-Else — hands-on, with real outputs


## 📌 Overview

This repository is a hands-on practice project built while learning Python as part of my journey to becoming a **data analyst**. It covers the core Python data structures and decision-making logic that every analysis script depends on.

Every task is solved in a Jupyter/Colab notebook in a **one task → one answer** format, with the code, the output, and a written explanation where needed.

---

## 🎯 What's Covered

| # | Topic | Skills Practised |
|---|-------|------------------|
| 1️⃣ | **Lists** | Creation, `append()`, `insert()`, `remove()`, `pop()`, `extend()`, `sort()`, `max()`, `min()`, `sum()`, indexing & slicing |
| 2️⃣ | **Dictionaries** | Creation, key access, adding & updating entries, `keys()`, `values()`, `items()` |
| 3️⃣ | **Sets** | Duplicate removal, immutability of indexing, `union()`, `intersection()` |
| 4️⃣ | **Conditionals** | `input()`, `if` / `elif` / `else`, comparison & logical operators, input validation |

---

## 🗂️ Repository Structure

```
📦 python-data-structures-decision-logic
 ┣ 📓Python_Assignment_2_Data_Structures _List_Dictionary_Set .ipynb
 ┗ 📄 README.md
```

---

## 🧩 Solutions at a Glance

### 📋 1. Lists

```python
age_list  = [21, 22, 23, 24, 25]
name_list = ["Moni", "Ranju", "Jaya", "Anu", "Azeema"]
```

| Operation | Code | Result |
|-----------|------|--------|
| Append | `name_list.append("Yazhini")` | `['Moni', 'Ranju', 'Jaya', 'Anu', 'Azeema', 'Yazhini']` |
| Insert at index 2 | `age_list.insert(2, 30)` | `[21, 22, 30, 23, 24, 25]` |
| Remove | `name_list.remove("Yazhini")` | `['Moni', 'Ranju', 'Jaya', 'Anu', 'Azeema']` |
| Pop last | `age_list.pop()` | removes `25` → `[21, 22, 30, 23, 24]` |
| Extend | `age_list.extend([29, 30, 26])` | `[21, 22, 30, 23, 24, 29, 30, 26]` |
| Sort (descending) | `age_list.sort(reverse=True)` | `[30, 30, 29, 26, 24, 23, 22, 21]` |
| Max / Min / Sum | `max()`, `min()`, `sum()` | **30** / **21** / **205** |

**Accessing elements of `name_list`:**

| Task | Code | Output |
|------|------|--------|
| First element | `name_list[0]` | `Moni` |
| Last element | `name_list[-1]` | `Azeema` |
| Index 2 to 4 | `name_list[2:5]` | `['Jaya', 'Anu', 'Azeema']` |
| Reverse order | `name_list[::-1]` | `['Azeema', 'Anu', 'Jaya', 'Ranju', 'Moni']` |

> 💡 Slicing excludes the end index, so `[2:5]` is used to include index 4.

---

### 📖 2. Dictionary

```python
student_marks = {"Moni": 92, "Ranju": 85, "Jaya": 78, "Anu": 88, "Azeema": 69}
```

| Task | Code | Output |
|------|------|--------|
| Access a mark | `student_marks["Moni"]` | `92` |
| Add a student | `student_marks["Janani"] = 80` | `Janani` added with `80` |
| Update a mark | `student_marks["Jaya"] = 82` | Jaya: `78` → `82` |

```python
print("Keys  :", list(student_marks.keys()))
print("Values:", list(student_marks.values()))
print("Items :", list(student_marks.items()))
```

```
Keys  : ['Moni', 'Ranju', 'Jaya', 'Anu', 'Azeema', 'Janani']
Values: [92, 85, 82, 88, 69, 80]
Items : [('Moni', 92), ('Ranju', 85), ('Jaya', 82), ('Anu', 88), ('Azeema', 69), ('Janani', 80)]
```

---

### 🔢 3. Sets

**a) Creating `my_set` from a list with duplicates**

```python
my_set = set(['a', 'e', 'i', 'o', 'u', 'a', 'a', 'i'])
print(my_set)      # {'e', 'i', 'o', 'u', 'a'}
```

🔍 **Explanation:** A set stores only **unique** values, so the repeated `'a'` and `'i'` are removed automatically. Sets are also **unordered**, so the elements may print in a different order each time.

**b) Trying to change an element by index**

```python
my_set[4] = 's'
```

```
TypeError: 'set' object does not support item assignment
```

🔍 **Explanation:** Sets have no index positions, so you cannot read or assign elements by index. To modify a set, use methods such as `add()`, `remove()`, `discard()` or `update()`.

**c & d) Union and intersection**

```python
set1 = {1, 3, 5, 7, 9}
set2 = {2, 3, 5, 8, 10}

print("Union:", set1.union(set2))               # {1, 2, 3, 5, 7, 8, 9, 10}
print("Intersection:", set1.intersection(set2)) # {3, 5}
```

---

### 🚦 4. Performance Category Program

```python
score = int(input("Enter your score (0 to 10): "))

if score < 0 or score > 10:
    print("Invalid score! Please enter a value between 0 and 10.")
elif score > 7:
    print("Above Average: Excellent work! Keep up the great performance.")
elif score >= 4:
    print("Average: Good effort! Keep practicing, there's room for improvement.")
else:
    print("Below Average: Need to improve your performance, consistent practice will lead to better results.")
```

| Score | Category | Message |
|:-----:|----------|---------|
| 8 – 10 | 🟢 **Above Average** | Excellent work! Keep up the great performance. |
| 4 – 7 | 🟡 **Average** | Good effort! Keep practicing, there's room for improvement. |
| 0 – 3 | 🔴 **Below Average** | Need to improve your performance, consistent practice will lead to better results. |
| other | ⚠️ **Invalid** | Please enter a value between 0 and 10. |

**Sample run:**

```
Enter your score (0 to 10): 7
Average: Good effort! Keep practicing, there's room for improvement.
```

---

## 🧠 Key Learnings

- Lists are **mutable and ordered**, so they support changes by position (`insert`, `pop`, slicing).
- Dictionaries map **keys to values**, which makes lookups fast and readable.
- Sets are **unordered and unique**, which is ideal for removing duplicates and comparing groups of values.
- `if / elif / else` order matters: conditions are checked top to bottom, and the first match wins.
- Validating user input first (the range check) prevents wrong results later.
- Jupyter cells keep state, so running a modifying cell twice changes the data twice. Run cells in order.

---

---

## 👩‍💻 About Me

I'm **Monisha**, an aspiring Data Analyst passionate about learning **Python, SQL, Excel, and Power BI**.

I'm continuously developing my technical skills through hands-on projects and practical exercises, building a strong foundation for my journey into Data Analytics.

---
⭐ *If you find this repository helpful, feel free to give it a star!* ⭐

Thank you for visiting my repository! 💙

*Built with curiosity, one cell at a time.* 🚀

</div>
