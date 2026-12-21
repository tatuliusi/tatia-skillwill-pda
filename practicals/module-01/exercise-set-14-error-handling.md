# სავარჯიშო ნაკრები 14 — შეცდომების დამუშავება

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- გაუშვით ფაილი შედეგის შესამოწმებლად

---

## 🟢 მარტივი

### ამოცანა 1: შეცდომის ტიპის ამოცნობა

ქვემოთ მოცემულია კოდის ნაჭრები. თითოეულისთვის დაწერეთ კომენტარი — რა ტიპის შეცდომას გამოიწვევს. შემდეგ გაუშვით და შეამოწმეთ.

```python
# ა) რა შეცდომაა?
# result = "ასაკი: " + 25

# ბ) რა შეცდომაა?
# number = int("hello")

# გ) რა შეცდომაა?
# fruits = ["ვაშლი", "მსხალი"]
# print(fruits[5])

# დ) რა შეცდომაა?
# student = {"სახელი": "ანა"}
# print(student["ასაკი"])

# ე) რა შეცდომაა?
# result = 100 / 0
```

**მოსალოდნელი შედეგი:**
```
ა) TypeError
ბ) ValueError
გ) IndexError
დ) KeyError
ე) ZeroDivisionError
```

---

### ამოცანა 2: try/except — რიცხვის შეყვანა

დაწერეთ კოდი, რომელიც სტრინგს `int`-ად გარდაქმნის `try/except`-ით. ტესტ-მნიშვნელობებზე შეამოწმეთ.

```python
test_values = ["42", "hello", "3.14", "", "100"]
```

**მოსალოდნელი შედეგი:**
```
"42" → 42
"hello" → შეცდომა: არ არის რიცხვი
"3.14" → შეცდომა: არ არის რიცხვი
"" → შეცდომა: არ არის რიცხვი
"100" → 100
```

---

### ამოცანა 3: ფაილის უსაფრთხო წაკითხვა

დაწერეთ კოდი, რომელიც ცდილობს სამი ფაილის წაკითხვას. ერთი ფაილი რეალურად არსებობს, ორი — არა.

```python
filenames = ["existing.txt", "missing1.txt", "missing2.txt"]
# ჯერ შექმენით existing.txt
```

**მოსალოდნელი შედეგი:**
```
existing.txt: წარმატებით წაიკითხა (3 ხაზი)
missing1.txt: ფაილი ვერ მოიძებნა
missing2.txt: ფაილი ვერ მოიძებნა
```

---

### ამოცანა 4: ლექსიკონის უსაფრთხო წვდომა

მოცემულია:
```python
student = {"სახელი": "ანა", "ქულა": 95}
keys_to_check = ["სახელი", "ქულა", "ასაკი", "ქალაქი"]
```

`try/except`-ით სცადეთ ყოველი გასაღების მიღება. `KeyError`-ის შემთხვევაში დაბეჭდეთ „ვერ მოიძებნა".

**მოსალოდნელი შედეგი:**
```
სახელი: ანა
ქულა: 95
ასაკი: ვერ მოიძებნა
ქალაქი: ვერ მოიძებნა
```

---

## 🟡 საშუალო

### ამოცანა 5: უსაფრთხო გაყოფა

დაწერეთ ფუნქცია `safe_divide(a, b)`, რომელიც:
- ნორმალურ შემთხვევაში გაყოფის შედეგს აბრუნებს
- ნულზე გაყოფისას `None` აბრუნებს და შეტყობინებას ბეჭდავს
- არარიცხვითი ტიპისას `None` აბრუნებს და შეტყობინებას ბეჭდავს

```python
# ტესტები
test_cases = [(10, 3), (10, 0), ("10", 2), (100, 7)]
```

**მოსალოდნელი შედეგი:**
```
10 / 3 = 3.33
10 / 0 → შეცდომა: ნულზე გაყოფა!
"10" / 2 → შეცდომა: არასწორი ტიპი!
100 / 7 = 14.29
```

---

### ამოცანა 6: უსაფრთხო ტიპის გარდაქმნა

დაწერეთ ფუნქცია `safe_convert(value, target_type)`, რომელიც მნიშვნელობას მითითებულ ტიპად გარდაქმნის. შეცდომისას `None` აბრუნებს.

```python
# ტესტები
tests = [
    ("42", int),
    ("3.14", float),
    ("hello", int),
    ("True", bool),
    ("", float)
]
```

**მოსალოდნელი შედეგი:**
```
"42" → int: 42
"3.14" → float: 3.14
"hello" → int: None (ValueError)
"True" → bool: True
"" → float: None (ValueError)
```

---

### ამოცანა 7: სიის უსაფრთხო წვდომა

დაწერეთ ფუნქცია `safe_get(lst, index, default=None)`, რომელიც სიიდან ელემენტს იღებს ინდექსით. `IndexError`-ის შემთხვევაში `default`-ს აბრუნებს.

```python
data = [10, 20, 30, 40, 50]
# ტესტები
indices = [0, 2, 7, -1, 10]
```

**მოსალოდნელი შედეგი:**
```
ინდექსი 0: 10
ინდექსი 2: 30
ინდექსი 7: None
ინდექსი -1: 50
ინდექსი 10: None
```

---

### ამოცანა 8: CSV-ის უსაფრთხო წაკითხვა

დაწერეთ ფუნქცია `safe_read_csv(filename)`, რომელიც:
- ფაილის ვერპოვნისას — შეტყობინებას ბეჭდავს და ცარიელ სიას აბრუნებს
- წარმატებისას — ლექსიკონების სიას აბრუნებს
- ფასის სვეტს `float`-ად გარდაქმნის `try/except`-ით (ცუდ მნიშვნელობას 0.0-ით ცვლის)

ტესტისთვის შექმენით CSV, სადაც ერთ ხაზში ფასი „N/A" არის.

**მოსალოდნელი შედეგი:**
```
წარმატება: 4 ჩანაწერი (1 ფასი გასწორდა)
```

---

## 🔴 რთული

### ამოცანა 9: იპოვეთ და გაასწორეთ ბაგი — ციკლის შეცდომა

ქვემოთ მოცემულ კოდში ბაგია. იპოვეთ, ახსენით რა არის შეცდომა, და გაასწორეთ.

```python
# ამოცანა: სიის საშუალოს გამოთვლა
def calculate_average(numbers):
    total = 0
    for i in range(1, len(numbers)):   # ბაგი!
        total += numbers[i]
    average = total / len(numbers)
    return average

scores = [90, 85, 92, 78, 88]
print(f"საშუალო: {calculate_average(scores)}")
# მოსალოდნელი: 86.6
# ფაქტობრივი: ?
```

> **მინიშნება:** შეამოწმეთ — `range(1, len(numbers))` რომელი ელემენტებს გადის?

---

### ამოცანა 10: იპოვეთ და გაასწორეთ ბაგი — ტიპის შეცდომა

ქვემოთ მოცემულ კოდში ბაგია. იპოვეთ და გაასწორეთ.

```python
# ამოცანა: სტუდენტების ქულების ჯამი CSV-დან
import csv

def total_scores(filename):
    total = 0
    with open(filename, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for row in reader:
            total += row["ქულა"]   # ბაგი!
    return total

# ტესტ-ფაილი:
with open("scores.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["სახელი", "ქულა"])
    writer.writerow(["ანა", "95"])
    writer.writerow(["გიორგი", "82"])

print(f"ჯამი: {total_scores('scores.csv')}")
# მოსალოდნელი: 177
# ფაქტობრივი: ?
```

> **მინიშნება:** CSV-დან წაკითხული მნიშვნელობები რა ტიპისაა?

---

### ამოცანა 11: იპოვეთ და გაასწორეთ ბაგი — ცვლადის სახელი

ქვემოთ მოცემულ კოდში რამდენიმე ბაგია. იპოვეთ ყველა და გაასწორეთ.

```python
# ამოცანა: პროდუქტების სიიდან ძვირი პროდუქტების ფილტრაცია
products = [
    {"სახელი": "ლეპტოპი", "ფასი": 2500},
    {"სახელი": "მაუსი", "ფასი": 45},
    {"სახელი": "მონიტორი", "ფასი": 800},
]

threshold = 100
expensive = []

for prodcut in products:   # ბაგი 1!
    if product["ფასი"] > treshold:   # ბაგი 2!
        expensive.append(prodcut["სახელი"])   # ბაგი 3!

print(f"ძვირი პროდუქტები: {expensive}")
# მოსალოდნელი: ['ლეპტოპი', 'მონიტორი']
```

> **მინიშნება:** ყურადღება მიაქციეთ ცვლადების სახელებს — ყველგან ერთნაირად არის?

---

### ამოცანა 12: იპოვეთ და გაასწორეთ ბაგი — სრული სკრიპტი

ქვემოთ მოცემულ სკრიპტში რამდენიმე ბაგია. იპოვეთ ყველა (მინიმუმ 4), ახსენით და გაასწორეთ.

```python
# ამოცანა: სტუდენტების მონაცემების დამუშავება
import csv

def read_students(filename):
    students = []
    with open(filename, "r") as f:   # ბაგი — encoding?
        reader = csv.DictReader(f)
        for row in reader:
            students.append(row)
    return students

def calculate_average(students):
    total = 0
    for student in students:
        total += student["ქულა"]   # ბაგი — ტიპი?
    return total / len(students)

def find_best(students):
    best = students[0]
    for student in students:
        if student["ქულა"] > best["ქულა"]:   # ბაგი — შედარება?
            best = student
    return best

def main():
    # ტესტ-ფაილის შექმნა
    with open("class.csv", "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["სახელი", "ქულა"])
        writer.writerow(["ანა", "95"])
        writer.writerow(["გიორგი", "82"])
        writer.writerow(["ნინო", "91"])

    students = read_students("class.csv")
    avg = calculate_average(students)
    best = find_best(students)

    print(f"საშუალო: {avg:.1f}")
    print(f"საუკეთესო: {best['სახელი']} ({best['ქულა']})")

main()
```

> **მინიშნება:** CSV-ში ყველაფერი სტრინგია! + encoding ქართულისთვის

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
# ა) TypeError — სტრინგს int-ს ვერ მივუმატებთ
# ბ) ValueError — "hello" რიცხვი არ არის
# გ) IndexError — ინდექსი 5 არ არსებობს (მხოლოდ 0, 1)
# დ) KeyError — "ასაკი" გასაღები არ არსებობს
# ე) ZeroDivisionError — ნულზე გაყოფა

errors = {
    "ა": ("TypeError", '"ასაკი: " + 25'),
    "ბ": ("ValueError", 'int("hello")'),
    "გ": ("IndexError", "fruits[5]"),
    "დ": ("KeyError", 'student["ასაკი"]'),
    "ე": ("ZeroDivisionError", "100 / 0")
}

for key, (error_type, code) in errors.items():
    print(f"{key}) {error_type}")
```

### ამოცანა 2

```python
test_values = ["42", "hello", "3.14", "", "100"]

for val in test_values:
    try:
        result = int(val)
        print(f'"{val}" → {result}')
    except ValueError:
        print(f'"{val}" → შეცდომა: არ არის რიცხვი')
```

### ამოცანა 3

```python
# ტესტ-ფაილის შექმნა
with open("existing.txt", "w", encoding="utf-8") as f:
    f.write("ხაზი 1\nხაზი 2\nხაზი 3\n")

filenames = ["existing.txt", "missing1.txt", "missing2.txt"]

for filename in filenames:
    try:
        with open(filename, "r", encoding="utf-8") as f:
            lines = f.readlines()
        print(f"{filename}: წარმატებით წაიკითხა ({len(lines)} ხაზი)")
    except FileNotFoundError:
        print(f"{filename}: ფაილი ვერ მოიძებნა")
```

### ამოცანა 4

```python
student = {"სახელი": "ანა", "ქულა": 95}
keys_to_check = ["სახელი", "ქულა", "ასაკი", "ქალაქი"]

for key in keys_to_check:
    try:
        print(f"{key}: {student[key]}")
    except KeyError:
        print(f"{key}: ვერ მოიძებნა")
```

### ამოცანა 5

```python
def safe_divide(a, b):
    """უსაფრთხო გაყოფა."""
    try:
        result = a / b
        print(f"{a} / {b} = {result:.2f}")
        return result
    except ZeroDivisionError:
        print(f"{a} / {b} → შეცდომა: ნულზე გაყოფა!")
        return None
    except TypeError:
        print(f"{repr(a)} / {b} → შეცდომა: არასწორი ტიპი!")
        return None

test_cases = [(10, 3), (10, 0), ("10", 2), (100, 7)]
for a, b in test_cases:
    safe_divide(a, b)
```

### ამოცანა 6

```python
def safe_convert(value, target_type):
    """უსაფრთხო ტიპის გარდაქმნა."""
    try:
        result = target_type(value)
        print(f'"{value}" → {target_type.__name__}: {result}')
        return result
    except (ValueError, TypeError) as e:
        print(f'"{value}" → {target_type.__name__}: None ({type(e).__name__})')
        return None

tests = [
    ("42", int),
    ("3.14", float),
    ("hello", int),
    ("True", bool),
    ("", float)
]

for value, t in tests:
    safe_convert(value, t)
```

### ამოცანა 7

```python
def safe_get(lst, index, default=None):
    """სიიდან უსაფრთხო წვდომა."""
    try:
        return lst[index]
    except IndexError:
        return default

data = [10, 20, 30, 40, 50]
indices = [0, 2, 7, -1, 10]

for idx in indices:
    result = safe_get(data, idx)
    print(f"ინდექსი {idx}: {result}")
```

### ამოცანა 8

```python
import csv

def safe_read_csv(filename):
    """CSV-ის უსაფრთხო წაკითხვა."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            reader = csv.DictReader(f)
            data = []
            fixed = 0
            for row in reader:
                try:
                    row["ფასი"] = float(row["ფასი"])
                except ValueError:
                    row["ფასი"] = 0.0
                    fixed += 1
                data.append(row)
            print(f"წარმატება: {len(data)} ჩანაწერი ({fixed} ფასი გასწორდა)")
            return data
    except FileNotFoundError:
        print(f"ფაილი '{filename}' ვერ მოიძებნა")
        return []

# ტესტ-ფაილი
with open("test_prices.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["პროდუქტი", "ფასი"])
    writer.writerow(["ლეპტოპი", "2500"])
    writer.writerow(["მაუსი", "N/A"])
    writer.writerow(["მონიტორი", "800"])
    writer.writerow(["კლავიატურა", "120"])

safe_read_csv("test_prices.csv")
```

### ამოცანა 9

```python
# ბაგი: range(1, len(numbers)) — 0-ინდექსის ელემენტი გამოტოვდა!
# გასწორება: range(len(numbers)) ან range(0, len(numbers))

def calculate_average(numbers):
    total = 0
    for i in range(len(numbers)):   # 0-დან!
        total += numbers[i]
    average = total / len(numbers)
    return average

scores = [90, 85, 92, 78, 88]
print(f"საშუალო: {calculate_average(scores):.1f}")   # 86.6
```

### ამოცანა 10

```python
# ბაგი: row["ქულა"] სტრინგია CSV-დან — int()-ად გარდაქმნა სჭირდება!
import csv

def total_scores(filename):
    total = 0
    with open(filename, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for row in reader:
            total += int(row["ქულა"])   # int() დამატებული!
    return total

with open("scores.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["სახელი", "ქულა"])
    writer.writerow(["ანა", "95"])
    writer.writerow(["გიორგი", "82"])

print(f"ჯამი: {total_scores('scores.csv')}")   # 177
```

### ამოცანა 11

```python
# ბაგი 1: "prodcut" → "product" (ცვლადის სახელი შეცდომით)
# ბაგი 2: "treshold" → "threshold" (ცვლადის სახელი შეცდომით)
# ბაგი 3: "prodcut" → "product" (ბაგი 1-ის გამეორება)

products = [
    {"სახელი": "ლეპტოპი", "ფასი": 2500},
    {"სახელი": "მაუსი", "ფასი": 45},
    {"სახელი": "მონიტორი", "ფასი": 800},
]

threshold = 100
expensive = []

for product in products:   # გასწორებული: product
    if product["ფასი"] > threshold:   # გასწორებული: threshold
        expensive.append(product["სახელი"])   # გასწორებული: product

print(f"ძვირი პროდუქტები: {expensive}")
# ['ლეპტოპი', 'მონიტორი']
```

### ამოცანა 12

```python
# ბაგი 1: encoding="utf-8" აკლია read_students-ში
# ბაგი 2: student["ქულა"] სტრინგია — int()/float() სჭირდება calculate_average-ში
# ბაგი 3: student["ქულა"] სტრინგი vs სტრინგი შედარება — "95" > "9" = True, "82" > "95" = False (ტექსტური!)
# ბაგი 4: len(students) = 0 შემთხვევაში ZeroDivisionError

import csv

def read_students(filename):
    students = []
    with open(filename, "r", encoding="utf-8") as f:   # encoding დამატებული!
        reader = csv.DictReader(f)
        for row in reader:
            row["ქულა"] = int(row["ქულა"])   # ტიპის გარდაქმნა!
            students.append(row)
    return students

def calculate_average(students):
    if not students:
        return 0   # ცარიელ სიაზე დაცვა!
    total = 0
    for student in students:
        total += student["ქულა"]   # ახლა int-ია
    return total / len(students)

def find_best(students):
    best = students[0]
    for student in students:
        if student["ქულა"] > best["ქულა"]:   # ახლა int შედარება
            best = student
    return best

def main():
    with open("class.csv", "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["სახელი", "ქულა"])
        writer.writerow(["ანა", "95"])
        writer.writerow(["გიორგი", "82"])
        writer.writerow(["ნინო", "91"])

    students = read_students("class.csv")
    avg = calculate_average(students)
    best = find_best(students)

    print(f"საშუალო: {avg:.1f}")                               # 89.3
    print(f"საუკეთესო: {best['სახელი']} ({best['ქულა']})")   # ანა (95)

main()
```

</details>
