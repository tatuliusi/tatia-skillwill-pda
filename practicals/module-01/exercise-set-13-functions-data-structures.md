# სავარჯიშო ნაკრები 13 — ფუნქციები მონაცემთა სტრუქტურებზე

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში ან Colab-ის notebook-ში
- **ყველა ამოცანა ფუნქციაა** — `print` ფუნქციის გარეთ, `return` შიგნით
- ყოველი ფუნქციის შემდეგ დაწერეთ ტესტები — გამოძახება მაგალითებით

---

## საერთო მონაცემები

ამ ნაკრების ამოცანების უმეტესობა იყენებს ამ მონაცემებს. ჩააკოპირეთ ფაილის თავში:

```python
students = [
    {"სახელი": "ანა",      "ქულა": 95, "ქალაქი": "თბილისი", "ჯგუფი": "A"},
    {"სახელი": "გიორგი",   "ქულა": 82, "ქალაქი": "ბათუმი",  "ჯგუფი": "B"},
    {"სახელი": "ნინო",     "ქულა": 91, "ქალაქი": "ქუთაისი", "ჯგუფი": "A"},
    {"სახელი": "ლუკა",     "ქულა": 68, "ქალაქი": "თბილისი", "ჯგუფი": "B"},
    {"სახელი": "მარიამი",  "ქულა": 78, "ქალაქი": "ბათუმი",  "ჯგუფი": "A"},
    {"სახელი": "დავითი",   "ქულა": 88, "ქალაქი": "თბილისი", "ჯგუფი": "B"},
    {"სახელი": "სალომე",   "ქულა": 73, "ქალაქი": "ბათუმი",  "ჯგუფი": "A"},
]
```

---

## 🟢 მარტივი

### ამოცანა 1: სვეტის ამოღება

დაწერეთ ფუნქცია `get_column(data, key)`, რომელიც ლექსიკონების სიიდან ერთი გასაღების ყველა მნიშვნელობას აბრუნებს სიის სახით.

```python
print(get_column(students, "სახელი"))
print(get_column(students, "ქულა"))
```

**მოსალოდნელი შედეგი:**
```
['ანა', 'გიორგი', 'ნინო', 'ლუკა', 'მარიამი', 'დავითი', 'სალომე']
[95, 82, 91, 68, 78, 88, 73]
```

> 💡 ერთი ხაზით ამოხსენით — comprehension-ით.

---

### ამოცანა 2: დათვლა პირობით

დაწერეთ ფუნქცია `count_where(data, key, value)` — ითვლის რამდენ ჩანაწერში უდრის `key` ველი `value`-ს.

```python
print(count_where(students, "ქალაქი", "თბილისი"))
print(count_where(students, "ჯგუფი", "A"))
print(count_where(students, "ქალაქი", "რუსთავი"))
```

**მოსალოდნელი შედეგი:**
```
3
4
0
```

---

### ამოცანა 3: საშუალო ველის მიხედვით

დაწერეთ ფუნქცია `average_of(data, key)` — აბრუნებს რიცხვითი ველის საშუალოს. **ცარიელ სიაზე `0`-ს აბრუნებს** (და არა შეცდომას).

```python
print(average_of(students, "ქულა"))
print(round(average_of(students, "ქულა"), 1))
print(average_of([], "ქულა"))
```

**მოსალოდნელი შედეგი:**
```
82.14285714285714
82.1
0
```

---

### ამოცანა 4: ზღვარზე მაღლა

დაწერეთ ფუნქცია `names_above(data, key, threshold)` — აბრუნებს **მხოლოდ სახელების სიას** იმ ჩანაწერებისა, რომლებშიც `key` ველი `threshold`-ზე მეტია ან ტოლი.

```python
print(names_above(students, "ქულა", 85))
print(names_above(students, "ქულა", 95))
print(names_above(students, "ქულა", 100))
```

**მოსალოდნელი შედეგი:**
```
['ანა', 'ნინო', 'დავითი']
['ანა']
[]
```

---

## 🟡 საშუალო

### ამოცანა 5: უსაფრთხო განახლება

დაწერეთ ფუნქცია `updated(record, field, value)` — აბრუნებს **ახალ ლექსიკონს** განახლებული ველით. ორიგინალი უცვლელი უნდა დარჩეს.

```python
ana = {"სახელი": "ანა", "ქულა": 95, "ქალაქი": "თბილისი"}
new_ana = updated(ana, "ქალაქი", "ბათუმი")

print(new_ana["ქალაქი"])
print(ana["ქალაქი"])
print(updated(ana, "შეფასება", "A"))
```

**მოსალოდნელი შედეგი:**
```
ბათუმი
თბილისი
{'სახელი': 'ანა', 'ქულა': 95, 'ქალაქი': 'თბილისი', 'შეფასება': 'A'}
```

> ⚠️ თუ `ana["ქალაქი"]` „ბათუმს" ბეჭდავს — `.copy()` დაგავიწყდათ.

---

### ამოცანა 6: უნივერსალური დაჯგუფება

დაწერეთ ფუნქცია `group_by(data, key)` — აბრუნებს ლექსიკონს `{მნიშვნელობა: [ჩანაწერები]}`.

```python
by_city = group_by(students, "ქალაქი")

print(list(by_city.keys()))
print(len(by_city["ბათუმი"]))
print([s["სახელი"] for s in by_city["ქუთაისი"]])
```

**მოსალოდნელი შედეგი:**
```
['თბილისი', 'ბათუმი', 'ქუთაისი']
3
['ნინო']
```

---

### ამოცანა 7: სიხშირის ლექსიკონი

დაწერეთ ფუნქცია `count_by(data, key)` — აბრუნებს ლექსიკონს `{მნიშვნელობა: რაოდენობა}`.

```python
print(count_by(students, "ქალაქი"))
print(count_by(students, "ჯგუფი"))
```

**მოსალოდნელი შედეგი:**
```
{'თბილისი': 3, 'ბათუმი': 3, 'ქუთაისი': 1}
{'A': 4, 'B': 3}
```

> 💡 ორი გზა არსებობს: `.get(key, 0) + 1` ან `group_by`-ის გამოყენება. სცადეთ ორივე.

---

### ამოცანა 8: ტოპ N

დაწერეთ ფუნქცია `get_score(student)` (დალაგების გასაღები) და ფუნქცია `top_n(data, n=3)`, რომელიც `sorted(..., key=...)`-ით აბრუნებს საუკეთესო `n` **ჩანაწერს**.

```python
for s in top_n(students, 3):
    print(f"{s['სახელი']}: {s['ქულა']}")

print(len(top_n(students)))
print(top_n(students, 1)[0]["სახელი"])
```

**მოსალოდნელი შედეგი:**
```
ანა: 95
ნინო: 91
დავითი: 88
3
ანა
```

---

## 🔴 რთული

### ამოცანა 9: შემაჯამებელი ცხრილი

დაწერეთ ფუნქცია `summary_table(data, group_key, value_key)` — აბრუნებს ლექსიკონს:
`{ჯგუფი: {"რაოდენობა": n, "საშუალო": x, "მაქსიმუმი": y}}`

**გამოიყენეთ უკვე დაწერილი `group_by` და `average_of`** — ახალი ლოგიკა არ დაწეროთ.

```python
table = summary_table(students, "ქალაქი", "ქულა")

for city, stats in table.items():
    print(f"{city}: {stats['რაოდენობა']} სტუდენტი, საშუალო {stats['საშუალო']:.1f}, მაქს {stats['მაქსიმუმი']}")
```

**მოსალოდნელი შედეგი:**
```
თბილისი: 3 სტუდენტი, საშუალო 83.7, მაქს 95
ბათუმი: 3 სტუდენტი, საშუალო 77.7, მაქს 82
ქუთაისი: 1 სტუდენტი, საშუალო 91.0, მაქს 91
```

---

### ამოცანა 10: გამეორებული მნიშვნელობები

დაწერეთ ფუნქცია `find_duplicates(data, key)` — აბრუნებს **სეტს** იმ მნიშვნელობებისა, რომლებიც ერთზე მეტჯერ გვხვდება.

```python
print(find_duplicates(students, "ქალაქი"))
print(find_duplicates(students, "ჯგუფი"))
print(find_duplicates(students, "სახელი"))
```

**მოსალოდნელი შედეგი:**
```
{'თბილისი', 'ბათუმი'}
{'A', 'B'}
set()
```

> 💡 `count_by`-ით დაიწყეთ, შემდეგ set comprehension პირობით.
>
> ℹ️ სეტი დაულაგებელია — ელემენტების რიგითობა ბეჭდვისას შეიძლება სხვაგვარი იყოს (`{'ბათუმი', 'თბილისი'}`). ეს შეცდომა არ არის.

---

### ამოცანა 11: ადგილების მინიჭება

დაწერეთ ფუნქცია `rank_students(data)` — აბრუნებს **ახალ სიას**, სადაც ყოველ ჩანაწერს დამატებული აქვს ველი `"ადგილი"` (1 = საუკეთესო ქულა). ორიგინალი ჩანაწერები უცვლელი უნდა დარჩეს.

```python
ranked = rank_students(students)

for s in ranked[:3]:
    print(f"{s['ადგილი']}. {s['სახელი']} — {s['ქულა']}")

print("ადგილი" in students[0])   # ორიგინალი შემოწმება
```

**მოსალოდნელი შედეგი:**
```
1. ანა — 95
2. ნინო — 91
3. დავითი — 88
False
```

---

### ამოცანა 12: სრული სტატისტიკა მედიანით

დაწერეთ ფუნქცია `describe(data, key)` — აბრუნებს ლექსიკონს ხუთი მაჩვენებლით: `რაოდენობა`, `საშუალო`, `მედიანა`, `მინიმუმი`, `მაქსიმუმი`.

**მედიანა** = დალაგებული სიის შუა ელემენტი. თუ ელემენტების რაოდენობა ლუწია — ორი შუა ელემენტის საშუალო.

```python
print(describe(students, "ქულა"))
print(describe([{"x": 1}, {"x": 2}, {"x": 3}, {"x": 10}], "x"))
print(describe([], "ქულა"))
```

**მოსალოდნელი შედეგი:**
```
{'რაოდენობა': 7, 'საშუალო': 82.14285714285714, 'მედიანა': 82, 'მინიმუმი': 68, 'მაქსიმუმი': 95}
{'რაოდენობა': 4, 'საშუალო': 4.0, 'მედიანა': 2.5, 'მინიმუმი': 1, 'მაქსიმუმი': 10}
{}
```

> 💡 ეს ფუნქცია pandas-ის `.describe()`-ის ხელით დაწერილი ვერსიაა. მე-6 კვირიდან ერთი ხაზი გახდება.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
def get_column(data, key):
    """ლექსიკონების სიიდან ერთი ველის ყველა მნიშვნელობას აბრუნებს."""
    return [row[key] for row in data]

print(get_column(students, "სახელი"))
print(get_column(students, "ქულა"))
```

### ამოცანა 2

```python
def count_where(data, key, value):
    """ითვლის ჩანაწერებს, სადაც key ველი value-ს უდრის."""
    return len([row for row in data if row[key] == value])

# ალტერნატივა — ციკლით
def count_where_v2(data, key, value):
    """იგივე, ციკლით."""
    count = 0
    for row in data:
        if row[key] == value:
            count += 1
    return count

print(count_where(students, "ქალაქი", "თბილისი"))   # 3
print(count_where(students, "ჯგუფი", "A"))          # 4
print(count_where(students, "ქალაქი", "რუსთავი"))   # 0
```

### ამოცანა 3

```python
def average_of(data, key):
    """რიცხვითი ველის საშუალოს აბრუნებს. ცარიელ სიაზე — 0."""
    if not data:
        return 0
    values = [row[key] for row in data]
    return sum(values) / len(values)

print(average_of(students, "ქულა"))          # 82.14285714285714
print(round(average_of(students, "ქულა"), 1))  # 82.1
print(average_of([], "ქულა"))                # 0
```

### ამოცანა 4

```python
def names_above(data, key, threshold):
    """ზღვარზე მაღალი ჩანაწერების სახელებს აბრუნებს."""
    return [row["სახელი"] for row in data if row[key] >= threshold]

print(names_above(students, "ქულა", 85))    # ['ანა', 'ნინო', 'დავითი']
print(names_above(students, "ქულა", 95))    # ['ანა']
print(names_above(students, "ქულა", 100))   # []
```

### ამოცანა 5

```python
def updated(record, field, value):
    """ახალ ლექსიკონს აბრუნებს განახლებული ველით. ორიგინალი უცვლელია."""
    new_record = record.copy()
    new_record[field] = value
    return new_record

ana = {"სახელი": "ანა", "ქულა": 95, "ქალაქი": "თბილისი"}
new_ana = updated(ana, "ქალაქი", "ბათუმი")

print(new_ana["ქალაქი"])   # ბათუმი
print(ana["ქალაქი"])       # თბილისი ✅
print(updated(ana, "შეფასება", "A"))
```

### ამოცანა 6

```python
def group_by(data, key):
    """ჩანაწერებს აჯგუფებს ველის მიხედვით: {მნიშვნელობა: [ჩანაწერები]}."""
    groups = {}
    for row in data:
        value = row[key]
        if value not in groups:
            groups[value] = []
        groups[value].append(row)
    return groups

by_city = group_by(students, "ქალაქი")
print(list(by_city.keys()))                        # ['თბილისი', 'ბათუმი', 'ქუთაისი']
print(len(by_city["ბათუმი"]))                      # 3
print([s["სახელი"] for s in by_city["ქუთაისი"]])   # ['ნინო']
```

### ამოცანა 7

```python
# ვარიანტი 1 — .get()-ით
def count_by(data, key):
    """სიხშირის ლექსიკონს აბრუნებს: {მნიშვნელობა: რაოდენობა}."""
    counts = {}
    for row in data:
        value = row[key]
        counts[value] = counts.get(value, 0) + 1
    return counts

# ვარიანტი 2 — group_by-ზე დაშენებული (კოდის ხელახალი გამოყენება)
def count_by_v2(data, key):
    """იგივე, group_by-ით."""
    return {value: len(rows) for value, rows in group_by(data, key).items()}

print(count_by(students, "ქალაქი"))   # {'თბილისი': 3, 'ბათუმი': 3, 'ქუთაისი': 1}
print(count_by(students, "ჯგუფი"))    # {'A': 4, 'B': 3}
```

### ამოცანა 8

```python
def get_score(student):
    """სტუდენტის ქულას აბრუნებს — დალაგების გასაღები."""
    return student["ქულა"]

def top_n(data, n=3):
    """საუკეთესო n ჩანაწერს აბრუნებს ქულის მიხედვით."""
    return sorted(data, key=get_score, reverse=True)[:n]

for s in top_n(students, 3):
    print(f"{s['სახელი']}: {s['ქულა']}")

print(len(top_n(students)))              # 3 — default
print(top_n(students, 1)[0]["სახელი"])   # ანა
```

### ამოცანა 9

```python
def summary_table(data, group_key, value_key):
    """ჯგუფების შემაჯამებელ ცხრილს აბრუნებს."""
    groups = group_by(data, group_key)
    table = {}
    for name, rows in groups.items():
        table[name] = {
            "რაოდენობა": len(rows),
            "საშუალო": average_of(rows, value_key),
            "მაქსიმუმი": max(get_column(rows, value_key)),
        }
    return table

table = summary_table(students, "ქალაქი", "ქულა")

for city, stats in table.items():
    print(f"{city}: {stats['რაოდენობა']} სტუდენტი, "
          f"საშუალო {stats['საშუალო']:.1f}, მაქს {stats['მაქსიმუმი']}")
```

### ამოცანა 10

```python
def find_duplicates(data, key):
    """ერთზე მეტჯერ გამეორებული მნიშვნელობების სეტს აბრუნებს."""
    counts = count_by(data, key)
    return {value for value, count in counts.items() if count > 1}

print(find_duplicates(students, "ქალაქი"))   # {'თბილისი', 'ბათუმი'}
print(find_duplicates(students, "ჯგუფი"))    # {'A', 'B'}
print(find_duplicates(students, "სახელი"))   # set()
```

### ამოცანა 11

```python
def rank_students(data):
    """ახალ სიას აბრუნებს 'ადგილი' ველით. ორიგინალი უცვლელია."""
    ordered = sorted(data, key=get_score, reverse=True)
    ranked = []
    for position, student in enumerate(ordered, start=1):
        ranked.append(updated(student, "ადგილი", position))
    return ranked

ranked = rank_students(students)

for s in ranked[:3]:
    print(f"{s['ადგილი']}. {s['სახელი']} — {s['ქულა']}")

print("ადგილი" in students[0])   # False ✅ — ორიგინალი ხელუხლებელია
```

> `updated()` აქ უკვე მეორედ გამოგვადგა — ასე მუშაობს კოდის ხელახალი გამოყენება.

### ამოცანა 12

```python
def median_of(values):
    """რიცხვების სიის მედიანას აბრუნებს."""
    ordered = sorted(values)
    n = len(ordered)
    middle = n // 2
    if n % 2 == 1:
        return ordered[middle]
    return (ordered[middle - 1] + ordered[middle]) / 2

def describe(data, key):
    """სრული სტატისტიკა: რაოდენობა, საშუალო, მედიანა, მინიმუმი, მაქსიმუმი."""
    if not data:
        return {}
    values = get_column(data, key)
    return {
        "რაოდენობა": len(values),
        "საშუალო": sum(values) / len(values),
        "მედიანა": median_of(values),
        "მინიმუმი": min(values),
        "მაქსიმუმი": max(values),
    }

print(describe(students, "ქულა"))
print(describe([{"x": 1}, {"x": 2}, {"x": 3}, {"x": 10}], "x"))
print(describe([], "ქულა"))
```

</details>
