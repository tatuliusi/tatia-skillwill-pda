# სავარჯიშო ნაკრები 04 — სტრინგები და f-strings

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- გაუშვით ფაილი შედეგის შესამოწმებლად

---

## 🟢 მარტივი

### ამოცანა 1: ინდექსირება

მოცემულია:
```python
word = "Analytics"
```

დაბეჭდეთ:
- პირველი ასო
- ბოლო ასო
- მესამე ასო
- სიგრძე

**მოსალოდნელი შედეგი:**
```
A
s
a
9
```

---

### ამოცანა 2: სლაისინგი

მოცემულია:
```python
text = "Data Analytics Course"
```

სლაისინგით ამოიღეთ და დაბეჭდეთ:
- `"Data"`
- `"Analytics"`
- `"Course"`
- სტრინგი უკუღმა

---

### ამოცანა 3: upper / lower

მოცემულია:
```python
city = "Tbilisi"
```

დაბეჭდეთ:
- დიდი ასოებით
- პატარა ასოებით
- სიგრძე
- შეიცავს თუ არა `"bil"` (True/False)

---

### ამოცანა 4: f-string საფუძვლები

მოცემულია:
```python
name = "ნინო"
age = 22
city = "ბათუმი"
```

f-string-ით დაბეჭდეთ:
```
სახელი: ნინო, ასაკი: 22, ქალაქი: ბათუმი
```

---

### ამოცანა 5: in ოპერატორი

მოცემულია:
```python
email = "user@example.com"
```

დაბეჭდეთ:
- შეიცავს `@`? (True/False)
- შეიცავს `" "` (სივრცეს)? (True/False)
- `"example"` ტექსტს? (True/False)
- იწყება `"user"`-ით? (გამოიყენეთ `startswith`)

---

## 🟡 საშუალო

### ამოცანა 6: მეთოდების ჯაჭვი

მოცემულია:
```python
messy = "   taMta   GeLAShViLi   "
```

გაასუფთავეთ და მიიღეთ `"Tamta Gelashvili"`. გამოიყენეთ `strip()`, `lower()`, `title()` და `split()`/`join()`.

> **მინიშნება:** `split()` (არგუმენტის გარეშე) ავტომატურად ამოიღებს ზედმეტ სივრცეებს.

---

### ამოცანა 7: split და join

მოცემულია:
```python
csv_data = "თბილისი;ბათუმი;ქუთაისი;რუსთავი;ზუგდიდი"
```

1. გაყავით `;`-ით და შეინახეთ ცვლადში
2. დაბეჭდეთ ქალაქების რაოდენობა
3. გააერთიანეთ `, `-ით და დაბეჭდეთ
4. გააერთიანეთ ახალ ხაზზე (`\n`) და დაბეჭდეთ

---

### ამოცანა 8: replace

მოცემულია:
```python
text = "I love Java and Java is great"
```

1. ჩაანაცვლეთ ყველა `"Java"` → `"Python"`
2. დაბეჭდეთ ახალი ტექსტი
3. დათვალეთ, რამდენჯერ გვხვდება `"Python"` შედეგში

---

### ამოცანა 9: f-string ფორმატირება

მოცემულია:
```python
product = "ლეპტოპი"
price = 2499.90
quantity = 3
```

დაბეჭდეთ:
```
პროდუქტი: ლეპტოპი
ფასი: 2,499.90 ₾
რაოდენობა: 3
ჯამი: 7,499.70 ₾
```

> **მინიშნება:** `:,.2f` ერთდროულად ამატებს ათასების გამყოფს და 2 ათწილადს.

---

### ამოცანა 10: სტრინგის შებრუნება

მოცემულია:
```python
word = "Python"
```

1. სლაისინგით შეაბრუნეთ (`nohtyP`)
2. შეამოწმეთ, პალინდრომია თუ არა (ტოლია უკუღმა ვერსიის?)
3. შეამოწმეთ ახალი სიტყვით: `"madam"` — პალინდრომია?

---

## 🔴 რთული

### ამოცანა 11: ტექსტის ანალიზი

მოცემულია:
```python
text = "Python is great for data analytics and data science"
```

დაბეჭდეთ:
- სიტყვების რაოდენობა
- სიმბოლოების რაოდენობა (სივრცეების გარეშე)
- პირველი სიტყვა
- ბოლო სიტყვა
- რამდენჯერ გვხვდება `"data"`

**მოსალოდნელი შედეგი:**
```
სიტყვები: 9
სიმბოლოები: 44
პირველი: Python
ბოლო: science
"data": 2-ჯერ
```

---

### ამოცანა 12: სტრუქტურირებული მონაცემების ამოღება

მოცემულია:
```python
raw_data = "  Name: ანა გელაშვილი, Age: 25, City: თბილისი  "
```

სტრინგის მეთოდებით ამოიღეთ:
- სახელი (`ანა გელაშვილი`)
- ასაკი (`25` — როგორც int)
- ქალაქი (`თბილისი`)

დაბეჭდეთ თითოეული ცალკე.

> **მინიშნება:** გამოიყენეთ `strip()`, `split(",")`, შემდეგ თითოეულ ნაწილზე `split(":")`.

---

### ამოცანა 13: ხელფასის ანგარიში

`input()`-ით მოითხოვეთ:
- თანამშრომლის სახელი
- საათობრივი ტარიფი
- ნამუშევარი საათები

გამოთვალეთ ბრუტო, გადასახადი (20%) და წმინდა ხელფასი.

დაბეჭდეთ ფორმატირებული ანგარიში f-string-ით:
```
══════════════════════════════
  თანამშრომელი: ნინო
  ბრუტო:     2,400.00 ₾
  გადასახადი:   480.00 ₾
  წმინდა:    1,920.00 ₾
══════════════════════════════
```

> **მინიშნება:** გამოიყენეთ `:>12,.2f` გასწორებისთვის.

---

### ამოცანა 14: CSV-ის დამუშავება

მოცემულია:
```python
csv_text = """პროდუქტი,ფასი,რაოდენობა
ყურსასმენი,85.50,3
კლავიატურა,120.00,1
მაუსი,45.99,2"""
```

1. გაყავით ხაზებად (`\n`-ით)
2. პირველი ხაზი = სათაურები (გამოტოვეთ)
3. დანარჩენი ხაზებიდან ამოიღეთ პროდუქტი, ფასი, რაოდენობა
4. გამოთვალეთ თითოეულის ჯამური ფასი
5. დაბეჭდეთ ყველა ჯამი და საბოლოო ჯამი

**მოსალოდნელი შედეგი:**
```
ყურსასმენი: 256.50 ₾
კლავიატურა: 120.00 ₾
მაუსი: 91.98 ₾
---
საერთო ჯამი: 468.48 ₾
```

> **მინიშნება:** `split("\n")` → ციკლი ხაზებზე → `split(",")` ყოველ ხაზზე.

---

### ამოცანა 15: პროფილის ბარათი

`input()`-ით მოითხოვეთ: სახელი, გვარი, ქალაქი, ხელფასი.

გამოთვალეთ:
- ელ-ფოსტის პრეფიქსი: სახელი.გვარი (პატარა ასოებით)
- წლიური შემოსავალი
- გადასახადი (20%)

დაბეჭდეთ ფორმატირებული პროფილის ბარათი:
```
╔══════════════════════════════╗
║  სახელი:   ანა გელაშვილი    ║
║  ქალაქი:   თბილისი          ║
║  ელ-ფოსტა: ana.gelashvili   ║
║  ხელფასი:  3,500.00 ₾/თვე  ║
║  წლიური:   42,000.00 ₾     ║
║  გადასახ.: 8,400.00 ₾      ║
╚══════════════════════════════╝
```

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
word = "Analytics"

print(word[0])
print(word[-1])
print(word[2])
print(len(word))
```

### ამოცანა 2

```python
text = "Data Analytics Course"

print(text[0:4])
print(text[5:14])
print(text[15:21])
print(text[::-1])
```

### ამოცანა 3

```python
city = "Tbilisi"

print(city.upper())
print(city.lower())
print(len(city))
print("bil" in city)
```

### ამოცანა 4

```python
name = "ნინო"
age = 22
city = "ბათუმი"

print(f"სახელი: {name}, ასაკი: {age}, ქალაქი: {city}")
```

### ამოცანა 5

```python
email = "user@example.com"

print("@" in email)
print(" " in email)
print("example" in email)
print(email.startswith("user"))
```

### ამოცანა 6

```python
messy = "   taMta   GeLAShViLi   "

clean = " ".join(messy.strip().lower().split()).title()
print(clean)
```

### ამოცანა 7

```python
csv_data = "თბილისი;ბათუმი;ქუთაისი;რუსთავი;ზუგდიდი"

cities = csv_data.split(";")
print(len(cities))
print(", ".join(cities))
print("\n".join(cities))
```

### ამოცანა 8

```python
text = "I love Java and Java is great"

new_text = text.replace("Java", "Python")
print(new_text)
print(new_text.count("Python"))
```

### ამოცანა 9

```python
product = "ლეპტოპი"
price = 2499.90
quantity = 3

print(f"პროდუქტი: {product}")
print(f"ფასი: {price:,.2f} ₾")
print(f"რაოდენობა: {quantity}")
print(f"ჯამი: {price * quantity:,.2f} ₾")
```

### ამოცანა 10

```python
word = "Python"

reversed_word = word[::-1]
print(reversed_word)
print(word == reversed_word)

word2 = "madam"
print(word2 == word2[::-1])
```

### ამოცანა 11

```python
text = "Python is great for data analytics and data science"

words = text.split()
print("სიტყვები:", len(words))
print("სიმბოლოები:", len(text.replace(" ", "")))
print("პირველი:", words[0])
print("ბოლო:", words[-1])
print(f'"data": {text.count("data")}-ჯერ')
```

### ამოცანა 12

```python
raw_data = "  Name: ანა გელაშვილი, Age: 25, City: თბილისი  "

parts = raw_data.strip().split(",")
name = parts[0].split(":")[1].strip()
age = int(parts[1].split(":")[1].strip())
city = parts[2].split(":")[1].strip()

print(name)
print(age)
print(city)
```

### ამოცანა 13

```python
name = input("სახელი: ")
rate = float(input("საათობრივი ტარიფი: "))
hours = float(input("ნამუშევარი საათები: "))

gross = rate * hours
tax = gross * 0.20
net = gross - tax

print("══════════════════════════════")
print(f"  თანამშრომელი: {name}")
print(f"  ბრუტო:     {gross:>12,.2f} ₾")
print(f"  გადასახადი:   {tax:>12,.2f} ₾")
print(f"  წმინდა:    {net:>12,.2f} ₾")
print("══════════════════════════════")
```

### ამოცანა 14

```python
csv_text = """პროდუქტი,ფასი,რაოდენობა
ყურსასმენი,85.50,3
კლავიატურა,120.00,1
მაუსი,45.99,2"""

lines = csv_text.split("\n")
total = 0

line = lines[1]
parts = line.split(",")
subtotal = float(parts[1]) * int(parts[2])
total += subtotal
print(f"{parts[0]}: {subtotal:.2f} ₾")

line = lines[2]
parts = line.split(",")
subtotal = float(parts[1]) * int(parts[2])
total += subtotal
print(f"{parts[0]}: {subtotal:.2f} ₾")

line = lines[3]
parts = line.split(",")
subtotal = float(parts[1]) * int(parts[2])
total += subtotal
print(f"{parts[0]}: {subtotal:.2f} ₾")

print("---")
print(f"საერთო ჯამი: {total:.2f} ₾")
```

### ამოცანა 15

```python
first = input("სახელი: ")
last = input("გვარი: ")
city = input("ქალაქი: ")
salary = float(input("ხელფასი: "))

email_prefix = f"{first.lower()}.{last.lower()}"
annual = salary * 12
tax = annual * 0.20

print("╔══════════════════════════════╗")
print(f"║  სახელი:   {first} {last}")
print(f"║  ქალაქი:   {city}")
print(f"║  ელ-ფოსტა: {email_prefix}")
print(f"║  ხელფასი:  {salary:,.2f} ₾/თვე")
print(f"║  წლიური:   {annual:,.2f} ₾")
print(f"║  გადასახ.: {tax:,.2f} ₾")
print("╚══════════════════════════════╝")
```

</details>
