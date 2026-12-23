# სავარჯიშო ნაკრები 15 — ფაილებთან მუშაობა

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- გაუშვით ფაილი შედეგის შესამოწმებლად
- ყოველ ამოცანაში ტესტ-ფაილი ჯერ კოდით შექმენით, შემდეგ წაიკითხეთ

---

## 🟢 მარტივი

### ამოცანა 1: ფაილის შექმნა და წაკითხვა

შექმენით ფაილი `hello.txt` სამი ხაზით, შემდეგ წაიკითხეთ და დაბეჭდეთ.

```python
# ჯერ შექმენით ფაილი
lines = ["გამარჯობა, სამყარო!", "Python-ის სწავლა მიმდინარეობს.", "ფაილებთან მუშაობა საინტერესოა!"]
```

**მოსალოდნელი შედეგი:**
```
გამარჯობა, სამყარო!
Python-ის სწავლა მიმდინარეობს.
ფაილებთან მუშაობა საინტერესოა!
```

---

### ამოცანა 2: ხაზების დათვლა

შექმენით ტექსტური ფაილი `poem.txt` 5 ხაზით, შემდეგ დათვალეთ ხაზების რაოდენობა.

```python
poem = """ვეფხისტყაოსანი
შოთა რუსთაველი
მას აქეთ უჩინო ხელმწიფე გახდა
მისი ამბავი რა გაიგონა
კვლავ მოწინავე გახდა რაინდი"""
```

**მოსალოდნელი შედეგი:**
```
ხაზების რაოდენობა: 5
```

---

### ამოცანა 3: სიტყვების დათვლა

გამოიყენეთ ამოცანა 2-ში შექმნილი `poem.txt`. დათვალეთ სულ რამდენი სიტყვაა ფაილში.

**მოსალოდნელი შედეგი:**
```
სიტყვების რაოდენობა: 18
```

---

### ამოცანა 4: ფაილში ჩაწერა — ანგარიში

მოცემულია:
```python
scores = [85, 92, 78, 95, 88]
```

გამოთვალეთ ჯამი, საშუალო, მინ და მაქს, და ჩაწერეთ `report.txt` ფაილში.

**მოსალოდნელი შედეგი (`report.txt`-ის შიგთავსი):**
```
=== ქულების ანგარიში ===
ჯამი: 438
საშუალო: 87.6
მინიმუმი: 78
მაქსიმუმი: 95
```

---

### ამოცანა 5: ფაილში დამატება (append)

შექმენით ფაილი `log.txt` და ჩაწერეთ 3 ჩანაწერი სხვადასხვა დროს (სამი ცალკე `open()` გამოძახებით `'a'` რეჟიმში). შემდეგ წაიკითხეთ და დაბეჭდეთ.

**მოსალოდნელი შედეგი:**
```
[LOG] პროგრამა დაიწყო
[LOG] მონაცემები ჩაიტვირთა
[LOG] დამუშავება დასრულდა
```

---

## 🟡 საშუალო

### ამოცანა 6: CSV წაკითხვა DictReader-ით

შექმენით `products.csv` და წაიკითხეთ `csv.DictReader`-ით. დაბეჭდეთ ყველა პროდუქტი.

```python
# CSV ფაილის შიგთავსი:
# პროდუქტი,კატეგორია,ფასი
# ლეპტოპი,ტექნიკა,2500
# მაუსი,ტექნიკა,45
# წიგნი,განათლება,25
# კურსი,განათლება,150
# მონიტორი,ტექნიკა,800
```

**მოსალოდნელი შედეგი:**
```
1. ლეპტოპი (ტექნიკა) — 2500 ₾
2. მაუსი (ტექნიკა) — 45 ₾
3. წიგნი (განათლება) — 25 ₾
4. კურსი (განათლება) — 150 ₾
5. მონიტორი (ტექნიკა) — 800 ₾
```

---

### ამოცანა 7: CSV ფილტრაცია

გამოიყენეთ `products.csv` ამოცანა 6-დან. გაფილტრეთ „ტექნიკა" კატეგორიის პროდუქტები და ჩაწერეთ ახალ ფაილში `tech_products.csv`.

**მოსალოდნელი შედეგი (ეკრანზე):**
```
ნაპოვნია 3 ტექნიკის პროდუქტი
tech_products.csv შექმნილია
```

---

### ამოცანა 8: CSV სტატისტიკა

გამოიყენეთ `products.csv`. გამოთვალეთ:
1. პროდუქტების საერთო რაოდენობა
2. საშუალო ფასი
3. ყველაზე ძვირი პროდუქტი
4. კატეგორიების მიხედვით პროდუქტების რაოდენობა

**მოსალოდნელი შედეგი:**
```
=== პროდუქტების სტატისტიკა ===
რაოდენობა: 5
საშუალო ფასი: 704.00 ₾
ყველაზე ძვირი: ლეპტოპი (2500 ₾)
კატეგორიები:
  ტექნიკა: 3 პროდუქტი
  განათლება: 2 პროდუქტი
```

---

### ამოცანა 9: JSON ჩაწერა და წაკითხვა

შექმენით ლექსიკონი სტუდენტების მონაცემებით, ჩაწერეთ `students.json` ფაილში, შემდეგ წაიკითხეთ და დაბეჭდეთ.

```python
students = [
    {"სახელი": "ანა", "ქალაქი": "თბილისი", "ქულები": [95, 88, 92]},
    {"სახელი": "გიორგი", "ქალაქი": "ბათუმი", "ქულები": [82, 79, 85]},
    {"სახელი": "ნინო", "ქალაქი": "ქუთაისი", "ქულები": [91, 94, 89]}
]
```

**მოსალოდნელი შედეგი:**
```
ანა (თბილისი) — საშუალო: 91.7
გიორგი (ბათუმი) — საშუალო: 82.0
ნინო (ქუთაისი) — საშუალო: 91.3
```

---

### ამოცანა 10: CSV → ფილტრაცია → ახალი CSV

შექმენით `employees.csv`:

```python
# სახელი,განყოფილება,ხელფასი
# ანა,IT,3500
# გიორგი,მარკეტინგი,2800
# ნინო,IT,4200
# ლუკა,ფინანსები,3100
# მარიამი,IT,3800
# დავითი,მარკეტინგი,2500
```

გაფილტრეთ თანამშრომლები, რომელთა ხელფასი >= 3000, და ჩაწერეთ `high_salary.csv`.

**მოსალოდნელი შედეგი:**
```
3000+ ხელფასის თანამშრომლები: 4
high_salary.csv შექმნილია
```

---

## 🔴 რთული

### ამოცანა 11: JSON — ჩადგმული მონაცემების ანალიზი

შექმენით `courses.json`:

```python
courses = {
    "Python": {"ლექტორი": "ანა", "სტუდენტები": 25, "ქულა": 4.8},
    "Data Analysis": {"ლექტორი": "გიორგი", "სტუდენტები": 20, "ქულა": 4.5},
    "Machine Learning": {"ლექტორი": "ანა", "სტუდენტები": 15, "ქულა": 4.9},
    "Web Development": {"ლექტორი": "ნინო", "სტუდენტები": 30, "ქულა": 4.2}
}
```

ჩაწერეთ JSON-ში, წაიკითხეთ და გამოთვალეთ:
1. სტუდენტების საერთო რაოდენობა
2. საუკეთესო კურსი (ქულით)
3. თითოეული ლექტორის კურსების რაოდენობა

**მოსალოდნელი შედეგი:**
```
=== კურსების ანალიზი ===
სულ სტუდენტები: 90
საუკეთესო კურსი: Machine Learning (4.9)
ლექტორები:
  ანა: 2 კურსი
  გიორგი: 1 კურსი
  ნინო: 1 კურსი
```

---

### ამოცანა 12: ფორმატების გარდაქმნა — CSV → JSON

წაიკითხეთ `products.csv` (ამოცანა 6-დან) და გარდაქმენით `products.json` ფაილად. JSON-ში ფასი რიცხვი უნდა იყოს (არა სტრინგი).

**მოსალოდნელი შედეგი (`products.json`):**
```json
[
  {"პროდუქტი": "ლეპტოპი", "კატეგორია": "ტექნიკა", "ფასი": 2500.0},
  ...
]
```

---

### ამოცანა 13: JSON → CSV

წაიკითხეთ `students.json` (ამოცანა 9-დან) და გარდაქმენით `students_flat.csv`. ქულების ნაცვლად საშუალო ქულა ჩაწერეთ.

**მოსალოდნელი შედეგი (`students_flat.csv`):**
```
სახელი,ქალაქი,საშუალო_ქულა
ანა,თბილისი,91.67
გიორგი,ბათუმი,82.0
ნინო,ქუთაისი,91.33
```

---

### ამოცანა 14: ორი CSV ფაილის გაერთიანება

შექმენით ორი ფაილი:

`orders.csv`:
```
შეკვეთა_id,პროდუქტი,რაოდენობა
1,ლეპტოპი,2
2,მაუსი,10
3,მონიტორი,3
4,კლავიატურა,5
```

`prices.csv`:
```
პროდუქტი,ფასი
ლეპტოპი,2500
მაუსი,45
მონიტორი,800
კლავიატურა,120
```

გააერთიანეთ პროდუქტის სახელით და ჩაწერეთ `order_totals.csv` (შეკვეთა_id, პროდუქტი, რაოდენობა, ფასი, ჯამი).

**მოსალოდნელი შედეგი:**
```
=== შეკვეთების ჯამი ===
1. ლეპტოპი: 2 × 2500 = 5000 ₾
2. მაუსი: 10 × 45 = 450 ₾
3. მონიტორი: 3 × 800 = 2400 ₾
4. კლავიატურა: 5 × 120 = 600 ₾
სულ: 8450 ₾
```

---

### ამოცანა 15: მრავალფორმატიანი ანგარიში

წაიკითხეთ `employees.csv` (ამოცანა 10-დან). შექმენით სამი სხვადასხვა ფორმატის ანგარიში:
1. `report.txt` — ტექსტური ანგარიში (სტატისტიკა)
2. `department_stats.csv` — განყოფილებების CSV (განყოფილება, თანამშრომლები, საშუალო ხელფასი)
3. `report.json` — სრული JSON ანგარიში

**მოსალოდნელი შედეგი (ეკრანზე):**
```
3 ანგარიში შექმნილია:
  - report.txt (ტექსტური)
  - department_stats.csv (CSV)
  - report.json (JSON)
```

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
# ფაილის შექმნა
lines = ["გამარჯობა, სამყარო!", "Python-ის სწავლა მიმდინარეობს.", "ფაილებთან მუშაობა საინტერესოა!"]
with open("hello.txt", "w", encoding="utf-8") as f:
    for line in lines:
        f.write(line + "\n")

# ფაილის წაკითხვა
with open("hello.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

### ამოცანა 2

```python
# ფაილის შექმნა
poem = "ვეფხისტყაოსანი\nშოთა რუსთაველი\nმას აქეთ უჩინო ხელმწიფე გახდა\nმისი ამბავი რა გაიგონა\nკვლავ მოწინავე გახდა რაინდი"
with open("poem.txt", "w", encoding="utf-8") as f:
    f.write(poem + "\n")

# ხაზების დათვლა
with open("poem.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()
print(f"ხაზების რაოდენობა: {len(lines)}")
```

### ამოცანა 3

```python
with open("poem.txt", "r", encoding="utf-8") as f:
    content = f.read()

word_count = len(content.split())
print(f"სიტყვების რაოდენობა: {word_count}")
```

### ამოცანა 4

```python
scores = [85, 92, 78, 95, 88]

with open("report.txt", "w", encoding="utf-8") as f:
    f.write("=== ქულების ანგარიში ===\n")
    f.write(f"ჯამი: {sum(scores)}\n")
    f.write(f"საშუალო: {sum(scores) / len(scores):.1f}\n")
    f.write(f"მინიმუმი: {min(scores)}\n")
    f.write(f"მაქსიმუმი: {max(scores)}\n")

print("report.txt შექმნილია")
```

### ამოცანა 5

```python
# სამი ცალკე ჩაწერა append რეჟიმში
with open("log.txt", "w", encoding="utf-8") as f:
    f.write("[LOG] პროგრამა დაიწყო\n")

with open("log.txt", "a", encoding="utf-8") as f:
    f.write("[LOG] მონაცემები ჩაიტვირთა\n")

with open("log.txt", "a", encoding="utf-8") as f:
    f.write("[LOG] დამუშავება დასრულდა\n")

# წაკითხვა
with open("log.txt", "r", encoding="utf-8") as f:
    print(f.read().strip())
```

### ამოცანა 6

```python
import csv

# CSV შექმნა
with open("products.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["პროდუქტი", "კატეგორია", "ფასი"])
    writer.writerow(["ლეპტოპი", "ტექნიკა", "2500"])
    writer.writerow(["მაუსი", "ტექნიკა", "45"])
    writer.writerow(["წიგნი", "განათლება", "25"])
    writer.writerow(["კურსი", "განათლება", "150"])
    writer.writerow(["მონიტორი", "ტექნიკა", "800"])

# წაკითხვა DictReader-ით
with open("products.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for i, row in enumerate(reader, 1):
        print(f"{i}. {row['პროდუქტი']} ({row['კატეგორია']}) — {row['ფასი']} ₾")
```

### ამოცანა 7

```python
import csv

# წაკითხვა + ფილტრაცია
tech = []
with open("products.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        if row["კატეგორია"] == "ტექნიკა":
            tech.append(row)

# ჩაწერა
with open("tech_products.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["პროდუქტი", "ფასი"])
    for row in tech:
        writer.writerow([row["პროდუქტი"], row["ფასი"]])

print(f"ნაპოვნია {len(tech)} ტექნიკის პროდუქტი")
print("tech_products.csv შექმნილია")
```

### ამოცანა 8

```python
import csv

with open("products.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    products = list(reader)

prices = [int(p["ფასი"]) for p in products]
categories = {}
for p in products:
    cat = p["კატეგორია"]
    categories[cat] = categories.get(cat, 0) + 1

most_expensive = max(products, key=lambda p: int(p["ფასი"]))

print("=== პროდუქტების სტატისტიკა ===")
print(f"რაოდენობა: {len(products)}")
print(f"საშუალო ფასი: {sum(prices) / len(prices):.2f} ₾")
print(f"ყველაზე ძვირი: {most_expensive['პროდუქტი']} ({most_expensive['ფასი']} ₾)")
print("კატეგორიები:")
for cat, count in categories.items():
    print(f"  {cat}: {count} პროდუქტი")
```

### ამოცანა 9

```python
import json

students = [
    {"სახელი": "ანა", "ქალაქი": "თბილისი", "ქულები": [95, 88, 92]},
    {"სახელი": "გიორგი", "ქალაქი": "ბათუმი", "ქულები": [82, 79, 85]},
    {"სახელი": "ნინო", "ქალაქი": "ქუთაისი", "ქულები": [91, 94, 89]}
]

# ჩაწერა
with open("students.json", "w", encoding="utf-8") as f:
    json.dump(students, f, ensure_ascii=False, indent=2)

# წაკითხვა
with open("students.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for student in data:
    avg = sum(student["ქულები"]) / len(student["ქულები"])
    print(f"{student['სახელი']} ({student['ქალაქი']}) — საშუალო: {avg:.1f}")
```

### ამოცანა 10

```python
import csv

# CSV შექმნა
with open("employees.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["სახელი", "განყოფილება", "ხელფასი"])
    writer.writerow(["ანა", "IT", "3500"])
    writer.writerow(["გიორგი", "მარკეტინგი", "2800"])
    writer.writerow(["ნინო", "IT", "4200"])
    writer.writerow(["ლუკა", "ფინანსები", "3100"])
    writer.writerow(["მარიამი", "IT", "3800"])
    writer.writerow(["დავითი", "მარკეტინგი", "2500"])

# ფილტრაცია
high_salary = []
with open("employees.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        if int(row["ხელფასი"]) >= 3000:
            high_salary.append(row)

# ჩაწერა
with open("high_salary.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["სახელი", "განყოფილება", "ხელფასი"])
    writer.writeheader()
    writer.writerows(high_salary)

print(f"3000+ ხელფასის თანამშრომლები: {len(high_salary)}")
print("high_salary.csv შექმნილია")
```

### ამოცანა 11

```python
import json

courses = {
    "Python": {"ლექტორი": "ანა", "სტუდენტები": 25, "ქულა": 4.8},
    "Data Analysis": {"ლექტორი": "გიორგი", "სტუდენტები": 20, "ქულა": 4.5},
    "Machine Learning": {"ლექტორი": "ანა", "სტუდენტები": 15, "ქულა": 4.9},
    "Web Development": {"ლექტორი": "ნინო", "სტუდენტები": 30, "ქულა": 4.2}
}

with open("courses.json", "w", encoding="utf-8") as f:
    json.dump(courses, f, ensure_ascii=False, indent=2)

with open("courses.json", "r", encoding="utf-8") as f:
    data = json.load(f)

total_students = sum(c["სტუდენტები"] for c in data.values())
best = max(data.items(), key=lambda x: x[1]["ქულა"])

lecturers = {}
for course_info in data.values():
    lec = course_info["ლექტორი"]
    lecturers[lec] = lecturers.get(lec, 0) + 1

print("=== კურსების ანალიზი ===")
print(f"სულ სტუდენტები: {total_students}")
print(f"საუკეთესო კურსი: {best[0]} ({best[1]['ქულა']})")
print("ლექტორები:")
for lec, count in lecturers.items():
    print(f"  {lec}: {count} კურსი")
```

### ამოცანა 12

```python
import csv
import json

# CSV → JSON
products = []
with open("products.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        row["ფასი"] = float(row["ფასი"])
        products.append(row)

with open("products.json", "w", encoding="utf-8") as f:
    json.dump(products, f, ensure_ascii=False, indent=2)

print("products.json შექმნილია")
```

### ამოცანა 13

```python
import json
import csv

with open("students.json", "r", encoding="utf-8") as f:
    students = json.load(f)

with open("students_flat.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["სახელი", "ქალაქი", "საშუალო_ქულა"])
    for s in students:
        avg = round(sum(s["ქულები"]) / len(s["ქულები"]), 2)
        writer.writerow([s["სახელი"], s["ქალაქი"], avg])

print("students_flat.csv შექმნილია")
```

### ამოცანა 14

```python
import csv

# ფაილების შექმნა
with open("orders.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["შეკვეთა_id", "პროდუქტი", "რაოდენობა"])
    writer.writerow(["1", "ლეპტოპი", "2"])
    writer.writerow(["2", "მაუსი", "10"])
    writer.writerow(["3", "მონიტორი", "3"])
    writer.writerow(["4", "კლავიატურა", "5"])

with open("prices.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["პროდუქტი", "ფასი"])
    writer.writerow(["ლეპტოპი", "2500"])
    writer.writerow(["მაუსი", "45"])
    writer.writerow(["მონიტორი", "800"])
    writer.writerow(["კლავიატურა", "120"])

# ფასების ჩატვირთვა ლექსიკონში
price_map = {}
with open("prices.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        price_map[row["პროდუქტი"]] = int(row["ფასი"])

# შეკვეთების წაკითხვა + გაერთიანება
grand_total = 0
print("=== შეკვეთების ჯამი ===")
with open("orders.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        product = row["პროდუქტი"]
        qty = int(row["რაოდენობა"])
        price = price_map[product]
        total = qty * price
        grand_total += total
        print(f"{row['შეკვეთა_id']}. {product}: {qty} × {price} = {total} ₾")

print(f"სულ: {grand_total} ₾")
```

### ამოცანა 15

```python
import csv
import json

# თანამშრომლების წაკითხვა
with open("employees.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    employees = list(reader)

# განყოფილებების სტატისტიკა
departments = {}
for emp in employees:
    dept = emp["განყოფილება"]
    salary = int(emp["ხელფასი"])
    if dept not in departments:
        departments[dept] = []
    departments[dept].append(salary)

# 1. ტექსტური ანგარიში
all_salaries = [int(e["ხელფასი"]) for e in employees]
with open("report.txt", "w", encoding="utf-8") as f:
    f.write("=== თანამშრომლების ანგარიში ===\n")
    f.write(f"სულ: {len(employees)} თანამშრომელი\n")
    f.write(f"საშუალო ხელფასი: {sum(all_salaries) / len(all_salaries):.0f} ₾\n")

# 2. განყოფილებების CSV
with open("department_stats.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["განყოფილება", "თანამშრომლები", "საშუალო_ხელფასი"])
    for dept, salaries in departments.items():
        avg = round(sum(salaries) / len(salaries), 2)
        writer.writerow([dept, len(salaries), avg])

# 3. JSON ანგარიში
report = {}
for dept, salaries in departments.items():
    report[dept] = {
        "თანამშრომლები": len(salaries),
        "საშუალო_ხელფასი": round(sum(salaries) / len(salaries), 2),
        "ჯამი": sum(salaries)
    }

with open("report.json", "w", encoding="utf-8") as f:
    json.dump(report, f, ensure_ascii=False, indent=2)

print("3 ანგარიში შექმნილია:")
print("  - report.txt (ტექსტური)")
print("  - department_stats.csv (CSV)")
print("  - report.json (JSON)")
```

</details>
