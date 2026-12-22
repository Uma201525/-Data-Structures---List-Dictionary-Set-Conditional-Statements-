# Python Data Structures & Conditional Statements

A practical Python notebook/practice reference covering **Lists**, **Dictionaries**, **Sets**, and **Operators & Conditional Statements (`if` / `elif` / `else`)**, derived from *PDF for Data Structures - List, Dictionary, Set.pdf*.

## Topics Covered

- **Lists**: Creation, appending, inserting, removing, popping, extending, descending sort, aggregations (`max`, `min`, `sum`), indexing, slicing, and reversing.
- **Dictionaries**: Creation, key-based access, adding entries, updating values, and inspecting `keys()`, `values()`, and `items()`.
- **Sets**: Deduplication from iterables, `TypeError` on index assignment (unordered/unindexed structure), set creation, `union()`, and `intersection()`.
- **Operators & Conditional Statements**: Input validation (`0` to `10` inclusive) and performance categorization (`Above Average`, `Average`, `Below Average`) with feedback messages.



### 1. Lists

#### Creation
```python
age_list = [24, 35, 26, 27, 28]
print("age_list:", age_list)

name_list = ["Uma", "Divya", "karthik", "Arun", "Meena"]
print("name_list:", name_list)



age_list: [24, 35, 26, 27, 28]
name_list: ['Uma', 'Divya', 'karthik', 'Arun', 'Meena']

name_list.append("Yazhini")
print(name_list)

age_list.insert(2, 30)
print(age_list)

name_list.remove("Yazhini")
print(name_list)

age_list.pop()
print(age_list)

age_list.extend([29, 30, 26])
print(age_list)

age_list.sort(reverse=True)
print(age_list)

print(max(age_list))
print(min(age_list))
print(sum(age_list))


['Uma', 'Divya', 'karthik', 'Arun', 'Meena', 'Yazhini']
[24, 35, 30, 26, 27, 28]
['Uma', 'Divya', 'karthik', 'Arun', 'Meena']
[24, 35, 30, 26, 27]
[24, 35, 30, 26, 27, 29, 30, 26]
[35, 30, 30, 29, 27, 26, 26, 24]
35
24
227


print(name_list[0])      # First element -> Uma
print(name_list[-1])     # Last element -> Meena
print(name_list[2:5])    # Slice -> ['karthik', 'Arun', 'Meena']
print(name_list[::-1])   # Reversed -> ['Meena', 'Arun', 'karthik', 'Divya', 'Uma']

student_marks = {
    "Uma": 96,
    "Arun": 76,
    "Divya": 88,
    "Karthik": 69,
    "Meena": 89,
}
print(student_marks)

print("Uma marks:", student_marks["Uma"])

student_marks["Janani"] = 80
print(student_marks)

student_marks["Karthik"] = 82
print("karthik marks:", student_marks["Karthik"])

print(student_marks.keys())
print(student_marks.values())
print(student_marks.items())


student_marks = {
    "Uma": 96,
    "Arun": 76,
    "Divya": 88,
    "Karthik": 69,
    "Meena": 89,
}
print(student_marks)

print("Uma marks:", student_marks["Uma"])

student_marks["Janani"] = 80
print(student_marks)

student_marks["Karthik"] = 82
print("karthik marks:", student_marks["Karthik"])

print(student_marks.keys())
print(student_marks.values())
print(student_marks.items())


{'Uma': 96, 'Arun': 76, 'Divya': 88, 'Karthik': 69, 'Meena': 89}
Uma marks: 96
{'Uma': 96, 'Arun': 76, 'Divya': 88, 'Karthik': 69, 'Meena': 89, 'Janani': 80}
karthik marks: 82
dict_keys(['Uma', 'Arun', 'Divya', 'Karthik', 'Meena', 'Janani'])
dict_values([96, 76, 88, 82, 89, 80])
dict_items([('Uma', 96), ('Arun', 76), ('Divya', 88), ('Karthik', 82), ('Meena', 89), ('Janani', 80)])


my_set = set(["a", "e", "i", "o", "u", "a", "a", "i"])
print(my_set)

# Attempting `my_set[4] = 's'` raises:
# TypeError: 'set' object does not support item assignment
# Reason: Python sets are unordered collections and do not support index-based assignment.

set1 = {1, 3, 5, 7, 9}
set2 = {2, 3, 5, 8, 10}
print(set1)
print(set2)

union_set = set1.union(set2)
intersection_set = set1.intersection(set2)
print("union:", union_set)
print("intersection:", intersection_set)


{'e', 'a', 'o', 'i', 'u'}
{1, 3, 5, 7, 9}
{2, 3, 5, 8, 10}
union: {1, 2, 3, 5, 7, 8, 9, 10}
intersection: {3, 5}

score = float(input("Enter your score (0 to 10): "))

if score < 0 or score > 10:
    print("Invalid score! Please enter a value between 0 and 10.")
elif score > 7:
    category = "Above Average"
    message = "Great job! Keep maintaining this strong performance."
    print("Performance Category:", category)
    print("Feedback:", message)
elif 4 <= score <= 7:
    category = "Average"
    message = "Good effort! A bit more focus can take you to Above Average."
    print("Performance Category:", category)
    print("Feedback:", message)
else:
    category = "Below Average"
    message = "Need to improve your performance, consistent practice will lead to better results."
    print("Performance Category:", category)
    print("Feedback:", message)


    Enter your score (0 to 10): 9
Performance Category: Above Average
Feedback: Great job! Keep maintaining.

Enter your score (0 to 10): 4
Performance Category: Average
Feedback: Good effort! A bit more focus can take you to Above Average.
