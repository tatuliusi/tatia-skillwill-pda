# ლექცია: ფაილებთან მუშაობა — open, CSV, JSON

**კვირა 4 | სამშაბათი | 18:00–21:00 (3 სთ)**
**ლექციის ნაწილი: ~1 სთ | პრაქტიკა: ~2 სთ**

---

## კვირის განრიგი — კვირა 4

| დღე | თემა | სავარჯიშო |
|-----|------|-----------|
| ორშაბათი (3სთ) | ფუნქციები (Functions) | ნაკრები 12 |
| **სამშაბათი (3სთ)** | **→ ფაილებთან მუშაობა (File I/O)** | **ნაკრები 13** |
| ოთხშაბათი (2სთ) | შეცდომების დამუშავება (Error Handling) | ნაკრები 14 |
| ხუთშაბათი (2სთ) | ყველაფრის გაერთიანება (Putting It Together) | ნაკრები 15 |

> გუშინ ვისწავლეთ ფუნქციები — კოდის ორგანიზაცია და მრავალჯერადი გამოყენება. დღეს ვისწავლით ფაილებთან მუშაობას — მონაცემების წაკითხვა, ჩაწერა და სხვადასხვა ფორმატებს (ტექსტი, CSV, JSON). ეს არის ხიდი Python-ის საფუძვლებიდან რეალურ მონაცემთა ანალიტიკამდე.

---

## 1. ფაილის გახსნა — open() და with (10 წთ)

### საკვანძო საკითხები

- `open(filename, mode)` — ფაილის გახსნა; mode: `'r'` (წაკითხვა), `'w'` (ჩაწერა), `'a'` (დამატება)
- `with open(...) as f:` — ფაილს ავტომატურად ხურავს ბლოკის დასრულებისას (რეკომენდებული!)
- `encoding="utf-8"` — ქართული ტექსტისთვის აუცილებელია
- `'w'` რეჟიმი ფაილს მთლიანად წაშლის და ახლიდან წერს — ფრთხილად!
- `'a'` რეჟიმი არსებულ ფაილს ბოლოში უმატებს

### კოდის მაგალითები

**with — რეკომენდებული მიდგომა:**
```python
# with ავტომატურად ხურავს ფაილს — ვერ დაგვავიწყდება
with open("test.txt", "w", encoding="utf-8") as f:
    f.write("გამარჯობა, სამყარო!\n")
    f.write("ეს ჩემი პირველი ფაილია.\n")
# აქ ფაილი უკვე დახურულია

# წაკითხვა
with open("test.txt", "r", encoding="utf-8") as f:
    content = f.read()
print(content)
# გამარჯობა, სამყარო!
# ეს ჩემი პირველი ფაილია.
```

**ფაილის რეჟიმები:**
```python
# 'w' — ჩაწერა (წაშლის ძველ შიგთავსს!)
with open("data.txt", "w", encoding="utf-8") as f:
    f.write("ხაზი 1\n")

# 'a' — დამატება (ბოლოში ამატებს)
with open("data.txt", "a", encoding="utf-8") as f:
    f.write("ხაზი 2\n")
    f.write("ხაზი 3\n")

# 'r' — წაკითხვა (ნაგულისხმევი რეჟიმი)
with open("data.txt", "r", encoding="utf-8") as f:
    print(f.read())
# ხაზი 1
# ხაზი 2
# ხაზი 3
```

### გავრცელებული შეცდომები

- `open()` `with`-ის გარეშე — ფაილი შეიძლება არ დაიხუროს (მეხსიერების გაჟონვა)
- `'w'` რეჟიმი არსებულ ფაილზე — ძველი მონაცემები წაიშლება!
- `encoding` პარამეტრის გამოტოვება — ქართული ტექსტი გაფუჭდება (UnicodeDecodeError)
- არარსებული ფაილის `'r'` რეჟიმით გახსნა → `FileNotFoundError`

### კავშირი მონაცემთა ანალიტიკასთან

- `pd.read_csv()` შიგნით `open()` იყენებს — ჩვენ საფუძველს ვსწავლობთ
- ფაილის encoding-ი — ქართულ მონაცემებთან ხშირი პრობლემა
- `with` გარანტიას იძლევა რომ ფაილი დაიხურება — მნიშვნელოვანია დიდ მონაცემებთან

> **გადასვლა:** ფაილის გახსნა ვიცით — ახლა ვისწავლოთ წაკითხვის სხვადასხვა მეთოდი.

---

## 2. წაკითხვის მეთოდები — read, readline, readlines (10 წთ)

### საკვანძო საკითხები

- `f.read()` — მთელ ფაილს ერთ სტრინგად კითხულობს
- `f.readline()` — ერთ ხაზს კითხულობს
- `f.readlines()` — ყველა ხაზს სიად აბრუნებს (ხაზის ბოლოს `\n` რჩება)
- `for line in f:` — ფაილზე ხაზ-ხაზ იტერაცია (მეხსიერებისთვის ეფექტური)

### კოდის მაგალითები

**სამი მეთოდის შედარება:**
```python
# მოსამზადებელი ფაილი
with open("students.txt", "w", encoding="utf-8") as f:
    f.write("ანა\nგიორგი\nნინო\nლუკა\nმარიამი\n")

# read() — მთლიანი ფაილი ერთ სტრინგში
with open("students.txt", "r", encoding="utf-8") as f:
    content = f.read()
print(repr(content))   # 'ანა\nგიორგი\nნინო\nლუკა\nმარიამი\n'

# readlines() — ხაზების სია
with open("students.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()
print(lines)   # ['ანა\n', 'გიორგი\n', 'ნინო\n', 'ლუკა\n', 'მარიამი\n']

# for line in f — ხაზ-ხაზ (რეკომენდებული)
with open("students.txt", "r", encoding="utf-8") as f:
    for line in f:
        name = line.strip()   # \n-ის მოცილება
        print(f"სტუდენტი: {name}")
# სტუდენტი: ანა
# სტუდენტი: გიორგი
# სტუდენტი: ნინო
# სტუდენტი: ლუკა
# სტუდენტი: მარიამი
```

**readline() — თითო ხაზი:**
```python
with open("students.txt", "r", encoding="utf-8") as f:
    first = f.readline().strip()    # პირველი ხაზი
    second = f.readline().strip()   # მეორე ხაზი
print(f"პირველი: {first}, მეორე: {second}")
# პირველი: ანა, მეორე: გიორგი
```

**სიტყვების და ხაზების დათვლა:**
```python
with open("students.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()

line_count = len(lines)
word_count = 0
for line in lines:
    word_count += len(line.split())

print(f"ხაზები: {line_count}, სიტყვები: {word_count}")
# ხაზები: 5, სიტყვები: 5
```

### გავრცელებული შეცდომები

- `readlines()` ხაზებს `\n`-ით აბრუნებს — `.strip()` აუცილებელია!
- `read()` დიდ ფაილზე — მთელი ფაილი მეხსიერებაში ჩაიტვირთება (100MB+ ფაილისთვის ცუდია)
- ფაილის ორჯერ წაკითხვა `with` ბლოკის შიგნით — კურსორი ბოლოშია, მეორეჯერ ცარიელს მიიღებ

### კავშირი მონაცემთა ანალიტიკასთან

- `for line in f` = pandas-ში `chunksize` პარამეტრის ანალოგი — დიდი მონაცემების ნაწილ-ნაწილ დამუშავება
- ხაზების დათვლა ფაილის „შემოწმებაა" — pandas-ში `df.shape[0]`
- `readlines()` + `strip()` = მონაცემების გასუფთავების პირველი ნაბიჯი

> **გადასვლა:** წაკითხვა ვიცით — ახლა ვისწავლოთ ფაილში ჩაწერა.

---

## 3. ფაილში ჩაწერა — write() (5 წთ)

### საკვანძო საკითხები

- `f.write(string)` — სტრინგს წერს ფაილში (ახალ ხაზს ავტომატურად არ ამატებს!)
- `f.write(text + "\n")` — ახალი ხაზის ხელით დამატება
- `f.writelines(list)` — სიის ელემენტებს წერს ერთმანეთის მიყოლებით

### კოდის მაგალითები

**ანგარიშის ჩაწერა:**
```python
scores = [85, 92, 78, 95, 88]
average = sum(scores) / len(scores)

with open("report.txt", "w", encoding="utf-8") as f:
    f.write("=== ქულების ანგარიში ===\n")
    f.write(f"რაოდენობა: {len(scores)}\n")
    f.write(f"საშუალო: {average:.1f}\n")
    f.write(f"მაქსიმუმი: {max(scores)}\n")
    f.write(f"მინიმუმი: {min(scores)}\n")

print("ანგარიში ჩაწერილია report.txt-ში")
```

### გავრცელებული შეცდომები

- `write()` მხოლოდ სტრინგს იღებს — `write(42)` → `TypeError`; `write(str(42))` სჭირდება
- `\n` არ დაგავიწყდეთ — `write()` ახალ ხაზს არ ამატებს `print`-ისგან განსხვავებით

### კავშირი მონაცემთა ანალიტიკასთან

- pandas-ში `df.to_csv("output.csv")` შიგნით `write()`-ს იყენებს
- ანალიზის შედეგების ფაილში შენახვა — სტანდარტული პრაქტიკა

> **გადასვლა:** ტექსტური ფაილი ვიცით — ახლა ვისწავლოთ CSV, მონაცემთა ანალიტიკის ძირითადი ფორმატი.

---

## 4. CSV ფაილები — csv მოდული (15 წთ)

### საკვანძო საკითხები

- CSV = Comma-Separated Values — მარტივი ცხრილური ფორმატი
- `import csv` — Python-ის ჩაშენებული მოდული
- `csv.reader` — ხაზს სიად ყოფს (სვეტებს ინდექსით მივწვდებით)
- `csv.DictReader` — ხაზს ლექსიკონად ყოფს (სვეტებს სახელით მივწვდებით — რეკომენდებული!)
- `csv.writer` — ფაილში სტრუქტურირებულ მონაცემებს წერს
- სეპარატორი შეიძლება `,`-ს გარდა `;` ან `\t` იყოს

### კოდის მაგალითები

**CSV ფაილის შექმნა და csv.reader-ით წაკითხვა:**
```python
import csv

# CSV ფაილის შექმნა
with open("students.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["სახელი", "ქალაქი", "ქულა"])   # სათაური
    writer.writerow(["ანა", "თბილისი", "95"])
    writer.writerow(["გიორგი", "ბათუმი", "82"])
    writer.writerow(["ნინო", "ქუთაისი", "91"])

# csv.reader — ინდექსით
with open("students.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)   # პირველი ხაზი = სათაური
    print(f"სვეტები: {header}")
    for row in reader:
        print(f"{row[0]} — {row[1]} — {row[2]} ქულა")

# სვეტები: ['სახელი', 'ქალაქი', 'ქულა']
# ანა — თბილისი — 95 ქულა
# გიორგი — ბათუმი — 82 ქულა
# ნინო — ქუთაისი — 91 ქულა
```

**csv.DictReader — სახელით (რეკომენდებული):**
```python
import csv

with open("students.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        # row არის ლექსიკონი — სვეტის სახელით მივწვდებით!
        name = row["სახელი"]
        score = int(row["ქულა"])   # CSV-ში ყველაფერი სტრინგია!
        print(f"{name}: {score} ქულა")

# ანა: 95 ქულა
# გიორგი: 82 ქულა
# ნინო: 91 ქულა
```

**csv.DictReader — ფილტრაცია და დამუშავება:**
```python
import csv

# მაღალი ქულის სტუდენტების ძიება
high_scorers = []
with open("students.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        if int(row["ქულა"]) >= 90:
            high_scorers.append(row["სახელი"])

print(f"90+ ქულა: {', '.join(high_scorers)}")
# 90+ ქულა: ანა, ნინო
```

**csv.writer — ფილტრირებული მონაცემების ჩაწერა:**
```python
import csv

# წაკითხვა + ფილტრაცია + ჩაწერა
with open("students.csv", "r", encoding="utf-8") as f_in:
    reader = csv.DictReader(f_in)
    rows = [row for row in reader]

# გაფილტრული CSV
with open("high_scores.csv", "w", encoding="utf-8", newline="") as f_out:
    writer = csv.writer(f_out)
    writer.writerow(["სახელი", "ქულა"])
    for row in rows:
        if int(row["ქულა"]) >= 90:
            writer.writerow([row["სახელი"], row["ქულა"]])

print("high_scores.csv შექმნილია")
```

### გავრცელებული შეცდომები

- CSV-ში ყველა მნიშვნელობა **სტრინგია** — `int(row["ქულა"])` აუცილებელია რიცხვებისთვის!
- Windows-ზე `newline=""` პარამეტრი `open()`-ში — გარეშე ცარიელ ხაზებს ამატებს
- DictReader სვეტების სახელები case-sensitive-ია: `row["სახელი"]` ≠ `row["Სახელი"]`
- ფაილის encoding — ქართული CSV Excel-იდან ხშირად `cp1252`-შია, არა `utf-8`-ში

### კავშირი მონაცემთა ანალიტიკასთან

- CSV — მონაცემთა ანალიტიკის ყველაზე გავრცელებული ფორმატი
- `csv.DictReader` → `pd.read_csv()` — pandas ზუსტად ამას აკეთებს, მხოლოდ უფრო ძლიერად
- ფილტრაცია + ჩაწერა = pandas-ში `df[df["ქულა"] >= 90].to_csv("high_scores.csv")`

> **გადასვლა:** CSV ვიცით — ახლა ვისწავლოთ JSON, მონაცემთა გაცვლის თანამედროვე ფორმატი.

---

## 5. JSON ფაილები — json მოდული (10 წთ)

### საკვანძო საკითხები

- JSON = JavaScript Object Notation — ტექსტური ფორმატი, ჰგავს Python ლექსიკონს
- `import json` — Python-ის ჩაშენებული მოდული
- `json.load(f)` — ფაილიდან კითხულობს → Python ობიექტი (dict/list)
- `json.dump(data, f)` — Python ობიექტს ფაილში წერს
- `ensure_ascii=False` — ქართული ტექსტისთვის აუცილებელია
- `indent=2` — ლამაზი ფორმატირება (ადამიანისთვის წაკითხვადი)

### კოდის მაგალითები

**JSON ფაილის ჩაწერა:**
```python
import json

students = [
    {"სახელი": "ანა", "ქალაქი": "თბილისი", "ქულები": [95, 88, 92]},
    {"სახელი": "გიორგი", "ქალაქი": "ბათუმი", "ქულები": [82, 79, 85]},
    {"სახელი": "ნინო", "ქალაქი": "ქუთაისი", "ქულები": [91, 94, 89]}
]

with open("students.json", "w", encoding="utf-8") as f:
    json.dump(students, f, ensure_ascii=False, indent=2)

print("students.json შექმნილია")
```

**JSON ფაილის წაკითხვა:**
```python
import json

with open("students.json", "r", encoding="utf-8") as f:
    students = json.load(f)   # Python სია/ლექსიკონი

for student in students:
    name = student["სახელი"]
    avg = sum(student["ქულები"]) / len(student["ქულები"])
    print(f"{name}: საშუალო {avg:.1f}")

# ანა: საშუალო 91.7
# გიორგი: საშუალო 82.0
# ნინო: საშუალო 91.3
```

### გავრცელებული შეცდომები

- `json.load()` vs `json.loads()` — `load` ფაილიდან, `loads` სტრინგიდან (s = string)
- `json.dump()` vs `json.dumps()` — `dump` ფაილში, `dumps` სტრინგად
- `ensure_ascii=False` გარეშე — ქართული `ანა` ფორმატით ჩაიწერება
- JSON არ იცნობს ტაპლებს — ტაპლი სიად გარდაიქმნება

### კავშირი მონაცემთა ანალიტიკასთან

- JSON — API-ებიდან მონაცემების მიღების სტანდარტული ფორმატი
- pandas-ში `pd.read_json()` — JSON-ს DataFrame-ად გარდაქმნის
- ჩადგმული (nested) JSON — რეალურ მონაცემებში ხშირი, CSV-ისგან განსხვავებით ბრტყელი არ არის

> **გადასვლა:** JSON ვიცით — ახლა შევადაროთ სამი ფორმატი ერთმანეთს.

---

## 6. ფორმატების შედარება — როდის რომელი? (5 წთ)

### საკვანძო საკითხები

| ფორმატი | გამოიყენება | უპირატესობა | ნაკლი |
|---------|-----------|-------------|-------|
| ტექსტი (.txt) | ლოგები, შენიშვნები | მარტივი | სტრუქტურა არ აქვს |
| CSV (.csv) | ცხრილური მონაცემები | Excel-ში იხსნება, pandas-თან კარგად მუშაობს | ჩადგმული სტრუქტურა ვერ ინახავს |
| JSON (.json) | API-ები, კონფიგურაცია | ჩადგმული სტრუქტურა, ტიპები ინახება | დიდი ფაილისთვის ნელი |

### კოდის მაგალითები

```python
# იგივე მონაცემი სამ ფორმატში:

# ტექსტი — უბრალო ჩამონათვალი
# ანა, 95
# გიორგი, 82

# CSV — ცხრილი
# სახელი,ქულა
# ანა,95
# გიორგი,82

# JSON — სტრუქტურირებული
# [{"სახელი": "ანა", "ქულა": 95}, {"სახელი": "გიორგი", "ქულა": 82}]
```

### კავშირი მონაცემთა ანალიტიკასთან

- **CSV** — მონაცემთა ანალიტიკის სტანდარტი, pandas-თან საუკეთესოდ მუშაობს
- **JSON** — API-ებიდან მონაცემების მიღება, კონფიგურაციის ფაილები
- **ტექსტი** — ლოგების ანალიზი, unstructured data
- რეალურ პროექტებში ხშირად სამივეს ერთად ვიყენებთ

> **გადასვლა:** ფორმატები ვიცით — შევაჯამოთ ლექცია.

---

## 7. სრული მაგალითი — CSV-დან JSON-ში (10 წთ)

### კოდის მაგალითები

**პროდუქტების CSV → ანალიზი → JSON ანგარიში:**
```python
import csv
import json

# CSV ფაილის შექმნა
with open("products.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["პროდუქტი", "კატეგორია", "ფასი"])
    writer.writerow(["ლეპტოპი", "ტექნიკა", "2500"])
    writer.writerow(["მაუსი", "ტექნიკა", "45"])
    writer.writerow(["წიგნი", "განათლება", "25"])
    writer.writerow(["კურსი", "განათლება", "150"])
    writer.writerow(["მონიტორი", "ტექნიკა", "800"])

# წაკითხვა
products = []
with open("products.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        row["ფასი"] = float(row["ფასი"])   # სტრინგი → რიცხვი
        products.append(row)

# ანალიზი — კატეგორიების მიხედვით
categories = {}
for product in products:
    cat = product["კატეგორია"]
    if cat not in categories:
        categories[cat] = []
    categories[cat].append(product)

# ანგარიშის შექმნა
report = {}
for cat, items in categories.items():
    prices = [item["ფასი"] for item in items]
    report[cat] = {
        "რაოდენობა": len(items),
        "საშუალო_ფასი": round(sum(prices) / len(prices), 2),
        "ჯამი": sum(prices)
    }

# JSON-ში შენახვა
with open("report.json", "w", encoding="utf-8") as f:
    json.dump(report, f, ensure_ascii=False, indent=2)

print("report.json შექმნილია")
# ფაილში იქნება:
# {
#   "ტექნიკა": {"რაოდენობა": 3, "საშუალო_ფასი": 1115.0, "ჯამი": 3345.0},
#   "განათლება": {"რაოდენობა": 2, "საშუალო_ფასი": 87.5, "ჯამი": 175.0}
# }
```

---

## შეჯამება

| თემა | რა ვისწავლეთ |
|------|-------------|
| open() + with | ფაილის გახსნა/დახურვა, რეჟიმები ('r', 'w', 'a'), encoding="utf-8" |
| წაკითხვა | `read()`, `readline()`, `readlines()`, `for line in f` |
| ჩაწერა | `write()`, `\n` ხელით, `writelines()` |
| CSV | `csv.reader`, `csv.DictReader` (რეკომენდებული), `csv.writer` |
| JSON | `json.load()`/`json.dump()`, `ensure_ascii=False`, `indent=2` |
| ფორმატები | ტექსტი = მარტივი, CSV = ცხრილი, JSON = სტრუქტურირებული |

---

## შეამოწმე ცოდნა

1. რა განსხვავებაა `'w'` და `'a'` რეჟიმებს შორის?
2. რატომ არის `with open(...)` უკეთესი ვიდრე `open()` ... `close()`?
3. `readlines()` რა ტიპს აბრუნებს? რა პრობლემაა `\n`-თან?
4. რა განსხვავებაა `csv.reader`-სა და `csv.DictReader`-ს შორის?
5. რატომ გვჭირდება `ensure_ascii=False` JSON-ში?
6. CSV-ში რატომ არის `int(row["ქულა"])` აუცილებელი?

---

**შემდეგი ლექცია (ოთხშაბათი):** შეცდომების დამუშავება (Error Handling) — try/except და დებაგინგი.
