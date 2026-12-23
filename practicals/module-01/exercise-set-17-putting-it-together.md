# სავარჯიშო ნაკრები 17 — ყველაფრის გაერთიანება

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- თითოეული ამოცანა სრული მინი-სკრიპტია: ფუნქციები + ფაილები + შეცდომების დამუშავება
- გაუშვით ფაილი შედეგის შესამოწმებლად

---

## 🟢 მარტივი

### ამოცანა 1: ტექსტის სტატისტიკა

დაწერეთ სკრიპტი, რომელიც:
1. ქმნის ტექსტურ ფაილს `sample.txt`
2. ფუნქციით `analyze_file(filename)` წაიკითხავს და დათვლის: ხაზებს, სიტყვებს, სიმბოლოებს
3. შედეგებს ჩაწერს `stats.txt`-ში

```python
# sample.txt-ის შიგთავსი:
text = """Python არის შესანიშნავი ენა
მონაცემთა ანალიტიკისთვის
ვისწავლოთ ერთად"""
```

**მოსალოდნელი შედეგი:**
```
=== ფაილის სტატისტიკა ===
ფაილი: sample.txt
ხაზები: 3
სიტყვები: 7
სიმბოლოები: 65
stats.txt შექმნილია
```

---

### ამოცანა 2: ქულების ანგარიში

დაწერეთ სკრიპტი:
1. ქმნის `scores.txt` — ყოველ ხაზზე „სახელი ქულა" ფორმატში
2. ფუნქციით `read_scores(filename)` წაიკითხავს → ლექსიკონების სია
3. ფუნქციით `generate_report(data)` გამოთვლის საშუალოს, საუკეთესოს, ჩავარდნილს
4. ანგარიშს ჩაწერს `score_report.txt`-ში

```python
# scores.txt-ის შიგთავსი:
# ანა 95
# გიორგი 82
# ნინო 91
# ლუკა 55
# მარიამი 78
```

**მოსალოდნელი შედეგი:**
```
=== ქულების ანგარიში ===
სტუდენტები: 5
საშუალო: 80.2
საუკეთესო: ანა (95)
60-ზე ქვემოთ: ლუკა (55)
```

---

### ამოცანა 3: ტემპერატურის კონვერტორი

დაწერეთ სკრიპტი:
1. ქმნის `temperatures.txt` — ყოველ ხაზზე ცელსიუსის მნიშვნელობა
2. ფუნქციით `convert_all(filename)` გარდაქმნის ფარენჰაიტში
3. შედეგს ჩაწერს `converted.txt`-ში (ორივე მნიშვნელობით)

```python
# temperatures.txt-ის შიგთავსი:
# 0
# 20
# 37
# 100
```

**მოსალოდნელი შედეგი (`converted.txt`):**
```
0.0°C = 32.0°F
20.0°C = 68.0°F
37.0°C = 98.6°F
100.0°C = 212.0°F
```

---

## 🟡 საშუალო

### ამოცანა 4: პროდუქტების ფილტრი

დაწერეთ სკრიპტი:
1. ქმნის `inventory.csv` (პროდუქტი, კატეგორია, ფასი, რაოდენობა)
2. ფუნქციით `load_inventory(filename)` ჩატვირთავს (try/except ფაილისთვის + ტიპების გარდაქმნა)
3. ფუნქციით `filter_expensive(data, min_price)` გაფილტრავს ძვირ პროდუქტებს
4. ფუნქციით `save_filtered(data, filename)` ჩაწერს ახალ CSV-ში

```python
# inventory.csv:
# პროდუქტი,კატეგორია,ფასი,რაოდენობა
# ლეპტოპი,ტექნიკა,2500,10
# მაუსი,ტექნიკა,45,100
# წიგნი,განათლება,25,50
# მონიტორი,ტექნიკა,800,15
# კურსი,განათლება,150,200
```

**მოსალოდნელი შედეგი:**
```
ჩატვირთულია 5 პროდუქტი
ძვირი (200+ ₾): 2 პროდუქტი
expensive_products.csv შექმნილია
```

---

### ამოცანა 5: სიტყვების სიხშირე

დაწერეთ სკრიპტი:
1. ქმნის ტექსტურ ფაილს რამდენიმე წინადადებით
2. ფუნქციით `count_word_frequency(filename)` დათვლის თითოეული სიტყვის სიხშირეს
3. ფუნქციით `save_frequency(freq_dict, filename)` ჩაწერს CSV-ში (სიტყვა, რაოდენობა), კლებადობით დახარისხებულს

```python
text = """Python არის საუკეთესო ენა
Python გამოიყენება მონაცემთა ანალიტიკაში
მონაცემთა ანალიტიკა არის საინტერესო
Python არის პოპულარული"""
```

**მოსალოდნელი შედეგი:**
```
=== სიხშირის ანალიზი ===
უნიკალური სიტყვები: 11
ტოპ 5:
  არის: 3
  Python: 3
  მონაცემთა: 2
  ანალიტიკა: 1
  ანალიტიკაში: 1
word_frequency.csv შექმნილია
```

---

### ამოცანა 6: JSON კონფიგურაცია

დაწერეთ სკრიპტი:
1. ფუნქცია `load_config(filename)` — JSON კონფიგურაციის ჩატვირთვა (FileNotFoundError-ისას default-ს ქმნის)
2. ფუნქცია `update_config(config, key, value)` — პარამეტრის შეცვლა
3. ფუნქცია `save_config(config, filename)` — JSON-ში შენახვა

```python
default_config = {
    "ენა": "ქართული",
    "თემა": "ღია",
    "ფონტის_ზომა": 14,
    "ავტო_შენახვა": True
}
```

**მოსალოდნელი შედეგი:**
```
კონფიგურაცია ვერ მოიძებნა — შეიქმნა default
პარამეტრი შეიცვალა: თემა → მუქი
კონფიგურაცია შენახულია config.json-ში
```

---

### ამოცანა 7: თანამშრომლების დაჯგუფება

დაწერეთ სკრიპტი:
1. ქმნის `employees.csv` (სახელი, განყოფილება, ხელფასი)
2. ფუნქციით `group_by_department(data)` აჯგუფებს განყოფილებების მიხედვით
3. თითოეული განყოფილებისთვის: თანამშრომლები, საშუალო ხელფასი, ჯამი
4. შედეგს JSON-ში და ტექსტურ ფაილში ჩაწერს

**მოსალოდნელი შედეგი:**
```
=== განყოფილებების ანალიზი ===
IT: 3 თანამშრომელი, საშ. ხელფასი: 3833 ₾
მარკეტინგი: 2 თანამშრომელი, საშ. ხელფასი: 2650 ₾
ფინანსები: 1 თანამშრომელი, საშ. ხელფასი: 3100 ₾
```

---

## 🔴 რთული

### ამოცანა 8: მრავალფაილიანი ანალიზი

დაწერეთ სკრიპტი:
1. ქმნის 3 CSV ფაილს: `jan_sales.csv`, `feb_sales.csv`, `mar_sales.csv` (პროდუქტი, რაოდენობა, ფასი)
2. ფუნქციით `read_all_files(filenames)` წაიკითხავს ყველას ერთ სიაში (ფაილი ვერპოვნისას გამოტოვებს)
3. ფუნქციით `quarterly_report(data)` გამოთვლის: ჯამური გაყიდვები, საუკეთესო პროდუქტი, თვეების შედარება
4. ანგარიშს ჩაწერს `quarterly_report.txt`-ში

**მოსალოდნელი შედეგი:**
```
=== კვარტალური ანგარიში ===
ჩატვირთულია 3 ფაილი
ჯამური გაყიდვები: 15,750 ₾
საუკეთესო პროდუქტი: ლეპტოპი
quarterly_report.txt შექმნილია
```

---

### ამოცანა 9: მონაცემების ვალიდატორი

დაწერეთ სკრიპტი:
1. ქმნის `raw_data.csv` (სახელი, ასაკი, ელფოსტა, ქულა) — ზოგი მნიშვნელობა არასწორია
2. ფუნქციით `validate_row(row)` ამოწმებს: ასაკი = 0-120, ქულა = 0-100, ელფოსტაში `@` არის
3. ფუნქციით `separate_data(filename)` ყოფს ორ ფაილად: `valid_data.csv` და `invalid_data.csv`
4. ანგარიშს ბეჭდავს: რამდენი სწორი, რამდენი არასწორი, შეცდომის მიზეზები

```python
# raw_data.csv-ში ცუდი ჩანაწერების მაგალითები:
# ანა,25,ana@mail.com,95        ← სწორი
# გიორგი,abc,gio@mail.com,82   ← ცუდი ასაკი
# ნინო,22,nino_mail,91          ← ცუდი ელფოსტა
# ლუკა,19,luka@mail.com,150    ← ცუდი ქულა
```

**მოსალოდნელი შედეგი:**
```
=== ვალიდაციის ანგარიში ===
სულ ჩანაწერი: 6
სწორი: 3 → valid_data.csv
არასწორი: 3 → invalid_data.csv
შეცდომები:
  ცუდი ასაკი: 1
  ცუდი ელფოსტა: 1
  ცუდი ქულა: 1
```

---

### ამოცანა 10: მინი-მონაცემთა ბაზა

დაწერეთ სკრიპტი:
1. ფუნქცია `load_db(filename)` — JSON ფაილიდან ჩატვირთვა (არ არსებობისას ცარიელი სია)
2. ფუნქცია `save_db(data, filename)` — JSON-ში შენახვა
3. ფუნქცია `add_record(db, record)` — ჩანაწერის დამატება
4. ფუნქცია `search_db(db, field, value)` — ძიება ველის მიხედვით
5. ფუნქცია `delete_record(db, field, value)` — წაშლა
6. ფუნქცია `generate_report(db)` — ანგარიშის ჩაწერა ტექსტურ ფაილში

მონაცემები: წიგნების ბაზა (სათაური, ავტორი, წელი, ჟანრი).

**მოსალოდნელი შედეგი:**
```
=== წიგნების ბაზა ===
ჩატვირთულია 0 ჩანაწერი
დაემატა: "ვეფხისტყაოსანი" (შოთა რუსთაველი)
დაემატა: "კაცია-ადამიანი" (ილია ჭავჭავაძე)
დაემატა: "მე, ბებია, ილიკო და ილარიონი" (ნოდარ დუმბაძე)
ძიება "ჟანრი=პოეზია": 1 შედეგი
წაიშალა: "კაცია-ადამიანი"
შენახულია books.json-ში (2 ჩანაწერი)
book_report.txt შექმნილია
```

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
def create_sample_file(filename, text):
    """ტესტ-ფაილის შექმნა."""
    with open(filename, "w", encoding="utf-8") as f:
        f.write(text)

def analyze_file(filename):
    """ფაილის სტატისტიკა."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            content = f.read()
    except FileNotFoundError:
        print(f"ფაილი '{filename}' ვერ მოიძებნა")
        return None

    lines = content.strip().split("\n")
    words = content.split()
    chars = len(content)

    return {"ხაზები": len(lines), "სიტყვები": len(words), "სიმბოლოები": chars}

def save_stats(stats, filename, source_file):
    """სტატისტიკის ფაილში ჩაწერა."""
    with open(filename, "w", encoding="utf-8") as f:
        f.write("=== ფაილის სტატისტიკა ===\n")
        f.write(f"ფაილი: {source_file}\n")
        for key, value in stats.items():
            f.write(f"{key}: {value}\n")

text = "Python არის შესანიშნავი ენა\nმონაცემთა ანალიტიკისთვის\nვისწავლოთ ერთად"
create_sample_file("sample.txt", text)
stats = analyze_file("sample.txt")

if stats:
    print("=== ფაილის სტატისტიკა ===")
    print(f"ფაილი: sample.txt")
    for key, value in stats.items():
        print(f"{key}: {value}")
    save_stats(stats, "stats.txt", "sample.txt")
    print("stats.txt შექმნილია")
```

### ამოცანა 2

```python
def create_scores_file(filename):
    """ქულების ფაილის შექმნა."""
    data = "ანა 95\nგიორგი 82\nნინო 91\nლუკა 55\nმარიამი 78"
    with open(filename, "w", encoding="utf-8") as f:
        f.write(data + "\n")

def read_scores(filename):
    """ქულების წაკითხვა."""
    students = []
    with open(filename, "r", encoding="utf-8") as f:
        for line in f:
            parts = line.strip().split()
            if len(parts) == 2:
                try:
                    students.append({"სახელი": parts[0], "ქულა": int(parts[1])})
                except ValueError:
                    pass
    return students

def generate_report(data):
    """ანგარიშის გენერაცია."""
    scores = [d["ქულა"] for d in data]
    avg = sum(scores) / len(scores)
    best = max(data, key=lambda d: d["ქულა"])
    failing = [d for d in data if d["ქულა"] < 60]

    report = ["=== ქულების ანგარიში ==="]
    report.append(f"სტუდენტები: {len(data)}")
    report.append(f"საშუალო: {avg:.1f}")
    report.append(f"საუკეთესო: {best['სახელი']} ({best['ქულა']})")
    for f_student in failing:
        report.append(f"60-ზე ქვემოთ: {f_student['სახელი']} ({f_student['ქულა']})")
    return "\n".join(report)

create_scores_file("scores.txt")
data = read_scores("scores.txt")
report = generate_report(data)
print(report)

with open("score_report.txt", "w", encoding="utf-8") as f:
    f.write(report + "\n")
```

### ამოცანა 3

```python
def celsius_to_fahrenheit(c):
    """ცელსიუსი → ფარენჰაიტი."""
    return c * 9 / 5 + 32

def convert_all(input_file, output_file):
    """ტემპერატურების კონვერტაცია ფაილიდან."""
    with open(input_file, "r", encoding="utf-8") as f_in:
        lines = f_in.readlines()

    results = []
    for line in lines:
        try:
            c = float(line.strip())
            f_val = celsius_to_fahrenheit(c)
            results.append(f"{c}°C = {f_val:.1f}°F")
        except ValueError:
            pass

    with open(output_file, "w", encoding="utf-8") as f_out:
        for r in results:
            f_out.write(r + "\n")

    return results

with open("temperatures.txt", "w", encoding="utf-8") as f:
    f.write("0\n20\n37\n100\n")

results = convert_all("temperatures.txt", "converted.txt")
for r in results:
    print(r)
```

### ამოცანა 4

```python
import csv

def create_inventory(filename):
    """ტესტ-ინვენტარის შექმნა."""
    with open(filename, "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["პროდუქტი", "კატეგორია", "ფასი", "რაოდენობა"])
        writer.writerow(["ლეპტოპი", "ტექნიკა", "2500", "10"])
        writer.writerow(["მაუსი", "ტექნიკა", "45", "100"])
        writer.writerow(["წიგნი", "განათლება", "25", "50"])
        writer.writerow(["მონიტორი", "ტექნიკა", "800", "15"])
        writer.writerow(["კურსი", "განათლება", "150", "200"])

def load_inventory(filename):
    """ინვენტარის ჩატვირთვა."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            reader = csv.DictReader(f)
            data = []
            for row in reader:
                try:
                    row["ფასი"] = float(row["ფასი"])
                    row["რაოდენობა"] = int(row["რაოდენობა"])
                    data.append(row)
                except ValueError:
                    pass
        return data
    except FileNotFoundError:
        print(f"ფაილი '{filename}' ვერ მოიძებნა")
        return []

def filter_expensive(data, min_price):
    """ძვირი პროდუქტების ფილტრი."""
    return [p for p in data if p["ფასი"] >= min_price]

def save_filtered(data, filename):
    """ფილტრირებულის შენახვა."""
    with open(filename, "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["პროდუქტი", "კატეგორია", "ფასი"])
        for p in data:
            writer.writerow([p["პროდუქტი"], p["კატეგორია"], p["ფასი"]])

create_inventory("inventory.csv")
data = load_inventory("inventory.csv")
print(f"ჩატვირთულია {len(data)} პროდუქტი")

expensive = filter_expensive(data, 200)
print(f"ძვირი (200+ ₾): {len(expensive)} პროდუქტი")

save_filtered(expensive, "expensive_products.csv")
print("expensive_products.csv შექმნილია")
```

### ამოცანა 5

```python
def create_text_file(filename, text):
    """ტექსტური ფაილის შექმნა."""
    with open(filename, "w", encoding="utf-8") as f:
        f.write(text)

def count_word_frequency(filename):
    """სიტყვების სიხშირის დათვლა."""
    with open(filename, "r", encoding="utf-8") as f:
        content = f.read()

    words = content.lower().split()
    freq = {}
    for word in words:
        freq[word] = freq.get(word, 0) + 1
    return freq

def save_frequency(freq_dict, filename):
    """სიხშირის CSV-ში ჩაწერა."""
    import csv
    sorted_freq = sorted(freq_dict.items(), key=lambda x: x[1], reverse=True)

    with open(filename, "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["სიტყვა", "რაოდენობა"])
        for word, count in sorted_freq:
            writer.writerow([word, count])

    return sorted_freq

text = "Python არის საუკეთესო ენა\nPython გამოიყენება მონაცემთა ანალიტიკაში\nმონაცემთა ანალიტიკა არის საინტერესო\nPython არის პოპულარული"
create_text_file("text_sample.txt", text)
freq = count_word_frequency("text_sample.txt")

print(f"=== სიხშირის ანალიზი ===")
print(f"უნიკალური სიტყვები: {len(freq)}")
print("ტოპ 5:")
sorted_freq = save_frequency(freq, "word_frequency.csv")
for word, count in sorted_freq[:5]:
    print(f"  {word}: {count}")
print("word_frequency.csv შექმნილია")
```

### ამოცანა 6

```python
import json

def load_config(filename):
    """კონფიგურაციის ჩატვირთვა."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            config = json.load(f)
        print("კონფიგურაცია ჩატვირთულია")
        return config
    except FileNotFoundError:
        default = {"ენა": "ქართული", "თემა": "ღია", "ფონტის_ზომა": 14, "ავტო_შენახვა": True}
        print("კონფიგურაცია ვერ მოიძებნა — შეიქმნა default")
        return default

def update_config(config, key, value):
    """პარამეტრის შეცვლა."""
    config[key] = value
    print(f"პარამეტრი შეიცვალა: {key} → {value}")

def save_config(config, filename):
    """კონფიგურაციის შენახვა."""
    with open(filename, "w", encoding="utf-8") as f:
        json.dump(config, f, ensure_ascii=False, indent=2)
    print(f"კონფიგურაცია შენახულია {filename}-ში")

config = load_config("config.json")
update_config(config, "თემა", "მუქი")
save_config(config, "config.json")
```

### ამოცანა 7

```python
import csv
import json

def create_employees_csv(filename):
    """თანამშრომლების CSV შექმნა."""
    with open(filename, "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["სახელი", "განყოფილება", "ხელფასი"])
        writer.writerow(["ანა", "IT", "3500"])
        writer.writerow(["გიორგი", "მარკეტინგი", "2800"])
        writer.writerow(["ნინო", "IT", "4200"])
        writer.writerow(["ლუკა", "ფინანსები", "3100"])
        writer.writerow(["მარიამი", "IT", "3800"])
        writer.writerow(["დავითი", "მარკეტინგი", "2500"])

def load_employees(filename):
    """თანამშრომლების ჩატვირთვა."""
    with open(filename, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        return [{"სახელი": r["სახელი"], "განყოფილება": r["განყოფილება"], "ხელფასი": int(r["ხელფასი"])} for r in reader]

def group_by_department(data):
    """განყოფილებების მიხედვით დაჯგუფება."""
    groups = {}
    for emp in data:
        dept = emp["განყოფილება"]
        if dept not in groups:
            groups[dept] = []
        groups[dept].append(emp)
    return groups

create_employees_csv("employees.csv")
data = load_employees("employees.csv")
groups = group_by_department(data)

print("=== განყოფილებების ანალიზი ===")
report = {}
for dept, emps in groups.items():
    salaries = [e["ხელფასი"] for e in emps]
    avg = round(sum(salaries) / len(salaries))
    print(f"{dept}: {len(emps)} თანამშრომელი, საშ. ხელფასი: {avg} ₾")
    report[dept] = {"თანამშრომლები": len(emps), "საშუალო_ხელფასი": avg, "ჯამი": sum(salaries)}

with open("department_report.json", "w", encoding="utf-8") as f:
    json.dump(report, f, ensure_ascii=False, indent=2)
```

### ამოცანა 8

```python
import csv

def create_sales_files():
    """სამთვიანი გაყიდვების ფაილების შექმნა."""
    months = {
        "jan_sales.csv": [("ლეპტოპი", 3, 2500), ("მაუსი", 20, 45), ("მონიტორი", 2, 800)],
        "feb_sales.csv": [("ლეპტოპი", 2, 2500), ("მაუსი", 15, 45), ("კლავიატურა", 10, 120)],
        "mar_sales.csv": [("ლეპტოპი", 4, 2500), ("მონიტორი", 3, 800), ("მაუსი", 25, 45)]
    }
    for filename, rows in months.items():
        with open(filename, "w", encoding="utf-8", newline="") as f:
            writer = csv.writer(f)
            writer.writerow(["პროდუქტი", "რაოდენობა", "ფასი"])
            for row in rows:
                writer.writerow(row)

def read_all_files(filenames):
    """ყველა ფაილის წაკითხვა ერთ სიაში."""
    all_data = []
    loaded = 0
    for filename in filenames:
        try:
            with open(filename, "r", encoding="utf-8") as f:
                reader = csv.DictReader(f)
                for row in reader:
                    row["რაოდენობა"] = int(row["რაოდენობა"])
                    row["ფასი"] = int(row["ფასი"])
                    row["ფაილი"] = filename
                    all_data.append(row)
            loaded += 1
        except FileNotFoundError:
            print(f"  {filename} ვერ მოიძებნა — გამოტოვდა")
    print(f"ჩატვირთულია {loaded} ფაილი")
    return all_data

def quarterly_report(data, filename):
    """კვარტალური ანგარიში."""
    total_sales = sum(d["რაოდენობა"] * d["ფასი"] for d in data)
    product_sales = {}
    for d in data:
        name = d["პროდუქტი"]
        product_sales[name] = product_sales.get(name, 0) + d["რაოდენობა"] * d["ფასი"]

    best = max(product_sales, key=product_sales.get)

    report = f"=== კვარტალური ანგარიში ===\nჯამური გაყიდვები: {total_sales:,} ₾\nსაუკეთესო პროდუქტი: {best}"
    print(report)

    with open(filename, "w", encoding="utf-8") as f:
        f.write(report + "\n")
    print(f"{filename} შექმნილია")

create_sales_files()
data = read_all_files(["jan_sales.csv", "feb_sales.csv", "mar_sales.csv"])
quarterly_report(data, "quarterly_report.txt")
```

### ამოცანა 9

```python
import csv

def create_raw_data(filename):
    """ცუდი მონაცემებიანი ფაილის შექმნა."""
    with open(filename, "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["სახელი", "ასაკი", "ელფოსტა", "ქულა"])
        writer.writerow(["ანა", "25", "ana@mail.com", "95"])
        writer.writerow(["გიორგი", "abc", "gio@mail.com", "82"])
        writer.writerow(["ნინო", "22", "nino_mail", "91"])
        writer.writerow(["ლუკა", "19", "luka@mail.com", "150"])
        writer.writerow(["მარიამი", "30", "mari@mail.com", "78"])
        writer.writerow(["დავითი", "200", "dato@mail.com", "88"])

def validate_row(row):
    """ერთი ჩანაწერის ვალიდაცია."""
    errors = []
    try:
        age = int(row["ასაკი"])
        if age < 0 or age > 120:
            errors.append("ცუდი ასაკი")
    except ValueError:
        errors.append("ცუდი ასაკი")

    if "@" not in row["ელფოსტა"]:
        errors.append("ცუდი ელფოსტა")

    try:
        score = int(row["ქულა"])
        if score < 0 or score > 100:
            errors.append("ცუდი ქულა")
    except ValueError:
        errors.append("ცუდი ქულა")

    return errors

def separate_data(filename):
    """მონაცემების გაყოფა სწორ/არასწორად."""
    with open(filename, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        rows = list(reader)

    valid = []
    invalid = []
    error_counts = {}

    for row in rows:
        errors = validate_row(row)
        if errors:
            invalid.append(row)
            for err in errors:
                error_counts[err] = error_counts.get(err, 0) + 1
        else:
            valid.append(row)

    fields = ["სახელი", "ასაკი", "ელფოსტა", "ქულა"]
    for data, fname in [(valid, "valid_data.csv"), (invalid, "invalid_data.csv")]:
        with open(fname, "w", encoding="utf-8", newline="") as f:
            writer = csv.DictWriter(f, fieldnames=fields)
            writer.writeheader()
            writer.writerows(data)

    print(f"=== ვალიდაციის ანგარიში ===")
    print(f"სულ ჩანაწერი: {len(rows)}")
    print(f"სწორი: {len(valid)} → valid_data.csv")
    print(f"არასწორი: {len(invalid)} → invalid_data.csv")
    print("შეცდომები:")
    for err, count in error_counts.items():
        print(f"  {err}: {count}")

create_raw_data("raw_data.csv")
separate_data("raw_data.csv")
```

### ამოცანა 10

```python
import json

def load_db(filename):
    """ბაზის ჩატვირთვა JSON-დან."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            db = json.load(f)
        print(f"ჩატვირთულია {len(db)} ჩანაწერი")
        return db
    except FileNotFoundError:
        print("ჩატვირთულია 0 ჩანაწერი")
        return []

def save_db(data, filename):
    """ბაზის შენახვა."""
    with open(filename, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    print(f"შენახულია {filename}-ში ({len(data)} ჩანაწერი)")

def add_record(db, record):
    """ჩანაწერის დამატება."""
    db.append(record)
    print(f"დაემატა: \"{record['სათაური']}\" ({record['ავტორი']})")

def search_db(db, field, value):
    """ძიება ველის მიხედვით."""
    results = [r for r in db if r.get(field) == value]
    print(f"ძიება \"{field}={value}\": {len(results)} შედეგი")
    return results

def delete_record(db, field, value):
    """ჩანაწერის წაშლა."""
    for i, record in enumerate(db):
        if record.get(field) == value:
            removed = db.pop(i)
            print(f"წაიშალა: \"{removed['სათაური']}\"")
            return True
    print(f"ვერ მოიძებნა: {field}={value}")
    return False

def generate_report(db, filename):
    """ანგარიშის შექმნა."""
    with open(filename, "w", encoding="utf-8") as f:
        f.write("=== წიგნების ბაზა ===\n")
        f.write(f"სულ: {len(db)} წიგნი\n\n")
        for i, book in enumerate(db, 1):
            f.write(f"{i}. {book['სათაური']} — {book['ავტორი']} ({book['წელი']})\n")
    print(f"{filename} შექმნილია")

db = load_db("books.json")

add_record(db, {"სათაური": "ვეფხისტყაოსანი", "ავტორი": "შოთა რუსთაველი", "წელი": 1180, "ჟანრი": "პოეზია"})
add_record(db, {"სათაური": "კაცია-ადამიანი", "ავტორი": "ილია ჭავჭავაძე", "წელი": 1859, "ჟანრი": "პროზა"})
add_record(db, {"სათაური": "მე, ბებია, ილიკო და ილარიონი", "ავტორი": "ნოდარ დუმბაძე", "წელი": 1960, "ჟანრი": "პროზა"})

search_db(db, "ჟანრი", "პოეზია")
delete_record(db, "სათაური", "კაცია-ადამიანი")
save_db(db, "books.json")
generate_report(db, "book_report.txt")
```

</details>
