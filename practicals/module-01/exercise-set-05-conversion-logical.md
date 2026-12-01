# სავარჯიშო ნაკრები 05 — ტიპის კონვერტაცია და ლოგიკური ოპერატორები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- გაუშვით ფაილი შედეგის შესამოწმებლად

---

## 🟢 მარტივი

### ამოცანა 1: ძირითადი კონვერტაციები

მოცემულია:
```python
age_str = "25"
price_str = "49.99"
count = 42
flag = True
```

თითოეული გარდაქმენით:
- `age_str` → `int`
- `price_str` → `float`
- `count` → `str`
- `flag` → `int`

დაბეჭდეთ ყოველი შედეგი და ტიპი.

---

### ამოცანა 2: bool() — truthy და falsy

მოცემულია:
```python
values = [0, 1, -5, 0.0, 3.14, "", "hello", "0", None, True, False, " "]
```

თითოეულისთვის დაბეჭდეთ: მნიშვნელობა, `bool()` შედეგი.

**ნიმუში:**
```
0 → False
1 → True
-5 → True
...
```

---

### ამოცანა 3: and ოპერატორი

მოცემულია:
```python
a = True
b = False
```

დაბეჭდეთ ყოველი კომბინაციის შედეგი:
- `a and a`
- `a and b`
- `b and a`
- `b and b`

---

### ამოცანა 4: or ოპერატორი

იგივე ცვლადებით (`a = True`, `b = False`) დაბეჭდეთ:
- `a or a`
- `a or b`
- `b or a`
- `b or b`

---

### ამოცანა 5: not ოპერატორი

მოცემულია:
```python
is_student = True
is_blocked = False
balance = 0
name = ""
```

დაბეჭდეთ:
- `not is_student`
- `not is_blocked`
- `not balance` (რატომ?)
- `not name` (რატომ?)

---

## 🟡 საშუალო

### ამოცანა 6: კონვერტაციის ჯაჭვი

მოცემულია:
```python
text = "3.14"
```

1. სცადეთ `int(text)` — რა ხდება? კომენტარში ჩაწერეთ პასუხი
2. გადაიყვანეთ ორ ნაბიჯში: `text` → `float` → `int`. დაბეჭდეთ შედეგი
3. მოცემულია `number = 3.99`. გადაიყვანეთ `int`-ში. რას მიიღებთ? რატომ?

---

### ამოცანა 7: truthy/falsy — პრაქტიკული

მოცემულია:
```python
username = ""
default_name = "სტუმარი"
```

გამოიყენეთ `or` ოპერატორი, რომ `display_name` იყოს `username` (თუ არაცარიელია) ან `default_name`.

ტესტი:
- `username = ""` → `display_name` უნდა იყოს `"სტუმარი"`
- `username = "ანა"` → `display_name` უნდა იყოს `"ანა"`

---

### ამოცანა 8: პრიორიტეტის თავსატეხი

ჯერ თავში გამოთვალეთ, შემდეგ გაუშვით და შეამოწმეთ:

```python
print(True or False and False)
print((True or False) and False)
print(not True or True)
print(not (True or True))
print(True and True or False and False)
print(10 > 5 and 3 < 1 or 7 == 7)
```

თითოეულისთვის კომენტარში ჩაწერეთ ნაბიჯ-ნაბიჯ ამოხსნა.

---

### ამოცანა 9: input() + კონვერტაცია

დაწერეთ პროგრამა, რომელიც:
1. `input()`-ით მოითხოვს 2 რიცხვს (float)
2. გამოთვლის ჯამს, სხვაობას, ნამრავლს და განაყოფს
3. შედეგებს დაბეჭდავს 2 ათწილადის სიზუსტით

**მაგალითი:**
```
პირველი რიცხვი: 15.5
მეორე რიცხვი: 4.2
15.50 + 4.20 = 19.70
15.50 - 4.20 = 11.30
15.50 * 4.20 = 65.10
15.50 / 4.20 = 3.69
```

---

### ამოცანა 10: კომბინირებული პირობები

მოცემულია:
```python
age = 25
income = 3000
has_id = True
is_student = False
```

დაბეჭდეთ:
1. სესხის უფლება: `age >= 21 and income >= 2000` → ?
2. შეღავათიანი ტარიფი: `age < 7 or age > 65` → ?
3. სრული წვდომა: `has_id and not is_student` → ?
4. რაიმე შეღავათი: `is_student or age < 18 or age > 65` → ?

---

## 🔴 რთული

### ამოცანა 11: რთული ბულიანი

ჯერ თავში გამოთვალეთ, შემდეგ გაუშვით:

```python
x = 5
y = 10
z = 0

print(x > 3 and y < 20 and z == 0)
print(x > 10 or y > 10 or z > 10)
print(not (x == y) and (x + y > 10))
print(x > 0 and y / x > 1 or z > 0)
print(z == 0 and not (x > y or y < 0))
```

---

### ამოცანა 12: პრიორიტეტის სრული ცხრილი

გამოთვალეთ ნაბიჯ-ნაბიჯ (ყოველ ნაბიჯს კომენტარში ჩაწერეთ):

```python
result1 = 2 ** 3 + 4 * 2 > 10 and not False or True
result2 = not 5 > 3 or 10 // 3 == 3 and 7 % 2 != 0
result3 = True or False and not True or False and True
```

**ფორმატი:**
```python
# result1:
# ნაბიჯი 1: 2 ** 3 = 8
# ნაბიჯი 2: 4 * 2 = 8
# ნაბიჯი 3: 8 + 8 = 16
# ნაბიჯი 4: 16 > 10 = True
# ნაბიჯი 5: not False = True
# ნაბიჯი 6: True and True = True
# ნაბიჯი 7: True or True = True
# შედეგი: True
```

---

### ამოცანა 13: input-ის ვალიდაცია

დაწერეთ პროგრამა, რომელიც:
1. `input()`-ით მოითხოვს მნიშვნელობას
2. შეამოწმებს `isdigit()` მეთოდით, რიცხვია თუ არა
3. თუ რიცხვია → გადაიყვანს `int`-ში და დაბეჭდავს ორმაგს
4. თუ არა → დაბეჭდავს "ეს რიცხვი არ არის"

**მაგალითი:**
```
შეიყვანეთ: 42
42 × 2 = 84
```
```
შეიყვანეთ: hello
ეს რიცხვი არ არის
```

> **მინიშნება:** `"42".isdigit()` → True, `"hello".isdigit()` → False. ეს `if`-ის გარეშეც შეიძლება: `result = int(value) * 2 if value.isdigit() else "ეს რიცხვი არ არის"`.

---

### ამოცანა 14: ტიპის დეტექტორი

მოცემულია:
```python
values = ["42", "3.14", "hello", "", "True", "0", "  ", "-5"]
```

თითოეულისთვის დაადგინეთ ტიპი:
- თუ `isdigit()` → "მთელი რიცხვი"
- თუ წერტილის ამოღების შემდეგ `isdigit()` → "წილადი"
- თუ ცარიელია ან მხოლოდ სივრცეებია → "ცარიელი"
- სხვა შემთხვევაში → "ტექსტი"

**მოსალოდნელი შედეგი:**
```
"42" → მთელი რიცხვი
"3.14" → წილადი
"hello" → ტექსტი
"" → ცარიელი
"True" → ტექსტი
"0" → მთელი რიცხვი
"  " → ცარიელი
"-5" → ტექსტი
```

> **მინიშნება:** `"3.14".replace(".", "", 1).isdigit()` — ერთ წერტილს ამოიღებს და შეამოწმებს.

---

### ამოცანა 15: მინი-აპლიკაცია

დაწერეთ პროგრამა, რომელიც `input()`-ით აგროვებს: სახელს, ქალაქს, ასაკს (int) და ხელფასს (float).

გამოთვალეთ:
- დაბადების წელი (2026 - ასაკი)
- წლიური შემოსავალი
- გადასახადი (20%)
- წმინდა წლიური შემოსავალი
- აკმაყოფილებს თუ არა ორივე პირობას: ასაკი >= 21 **და** ხელფასი >= 2000

დაბეჭდეთ ფორმატირებული ანგარიში:
```
═══════════════════════════
  სახელი: ანა
  ქალაქი: თბილისი
  დაბ. წელი: 2001
  ხელფასი: 3,500.00 ₾/თვე
  წლიური: 42,000.00 ₾
  გადასახადი: 8,400.00 ₾
  წმინდა: 33,600.00 ₾
  სესხის უფლება: True
═══════════════════════════
```

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
age_str = "25"
price_str = "49.99"
count = 42
flag = True

age = int(age_str)
print(age, type(age))

price = float(price_str)
print(price, type(price))

count_str = str(count)
print(count_str, type(count_str))

flag_int = int(flag)
print(flag_int, type(flag_int))
```

### ამოცანა 2

```python
values = [0, 1, -5, 0.0, 3.14, "", "hello", "0", None, True, False, " "]

for v in values:
    print(f"{v!r} -> {bool(v)}")
```

### ამოცანა 3

```python
a = True
b = False

print("a and a:", a and a)
print("a and b:", a and b)
print("b and a:", b and a)
print("b and b:", b and b)
```

### ამოცანა 4

```python
a = True
b = False

print("a or a:", a or a)
print("a or b:", a or b)
print("b or a:", b or a)
print("b or b:", b or b)
```

### ამოცანა 5

```python
is_student = True
is_blocked = False
balance = 0
name = ""

print(not is_student)    # False
print(not is_blocked)    # True
print(not balance)       # True  (0 არის falsy)
print(not name)          # True  ("" არის falsy)
```

### ამოცანა 6

```python
text = "3.14"

# 1. int(text) გამოიწვევს ValueError, რადგან "3.14" შეიცავს წერტილს
# int("3.14")  # ValueError: invalid literal for int()

# 2. ორ ნაბიჯში
result = int(float(text))
print(result)  # 3

# 3. int() ჭრის ათწილადს, არ ამრგვალებს
number = 3.99
print(int(number))  # 3 (არა 4!)
```

### ამოცანა 7

```python
username = ""
default_name = "სტუმარი"

display_name = username or default_name
print(display_name)  # "სტუმარი"

username = "ანა"
display_name = username or default_name
print(display_name)  # "ანა"
```

### ამოცანა 8

```python
# 1. True or False and False
# ნაბიჯი 1: False and False = False  (and პირველი)
# ნაბიჯი 2: True or False = True
print(True or False and False)        # True

# 2. (True or False) and False
# ნაბიჯი 1: True or False = True  (ფრჩხილები პირველი)
# ნაბიჯი 2: True and False = False
print((True or False) and False)      # False

# 3. not True or True
# ნაბიჯი 1: not True = False  (not პირველი)
# ნაბიჯი 2: False or True = True
print(not True or True)               # True

# 4. not (True or True)
# ნაბიჯი 1: True or True = True  (ფრჩხილები პირველი)
# ნაბიჯი 2: not True = False
print(not (True or True))             # False

# 5. True and True or False and False
# ნაბიჯი 1: True and True = True
# ნაბიჯი 2: False and False = False
# ნაბიჯი 3: True or False = True
print(True and True or False and False)  # True

# 6. 10 > 5 and 3 < 1 or 7 == 7
# ნაბიჯი 1: 10 > 5 = True
# ნაბიჯი 2: 3 < 1 = False
# ნაბიჯი 3: 7 == 7 = True
# ნაბიჯი 4: True and False = False
# ნაბიჯი 5: False or True = True
print(10 > 5 and 3 < 1 or 7 == 7)    # True
```

### ამოცანა 9

```python
a = float(input("პირველი რიცხვი: "))
b = float(input("მეორე რიცხვი: "))

print(f"{a:.2f} + {b:.2f} = {a + b:.2f}")
print(f"{a:.2f} - {b:.2f} = {a - b:.2f}")
print(f"{a:.2f} * {b:.2f} = {a * b:.2f}")
print(f"{a:.2f} / {b:.2f} = {a / b:.2f}")
```

### ამოცანა 10

```python
age = 25
income = 3000
has_id = True
is_student = False

print("სესხის უფლება:", age >= 21 and income >= 2000)
print("შეღავათიანი ტარიფი:", age < 7 or age > 65)
print("სრული წვდომა:", has_id and not is_student)
print("რაიმე შეღავათი:", is_student or age < 18 or age > 65)
```

### ამოცანა 11

```python
x = 5
y = 10
z = 0

print(x > 3 and y < 20 and z == 0)         # True
print(x > 10 or y > 10 or z > 10)          # False
print(not (x == y) and (x + y > 10))       # True
print(x > 0 and y / x > 1 or z > 0)       # True
print(z == 0 and not (x > y or y < 0))     # True
```

### ამოცანა 12

```python
# result1 = 2 ** 3 + 4 * 2 > 10 and not False or True
# ნაბიჯი 1: 2 ** 3 = 8
# ნაბიჯი 2: 4 * 2 = 8
# ნაბიჯი 3: 8 + 8 = 16
# ნაბიჯი 4: 16 > 10 = True
# ნაბიჯი 5: not False = True
# ნაბიჯი 6: True and True = True
# ნაბიჯი 7: True or True = True
result1 = 2 ** 3 + 4 * 2 > 10 and not False or True
print(result1)  # True

# result2 = not 5 > 3 or 10 // 3 == 3 and 7 % 2 != 0
# ნაბიჯი 1: 5 > 3 = True
# ნაბიჯი 2: not True = False
# ნაბიჯი 3: 10 // 3 = 3
# ნაბიჯი 4: 3 == 3 = True
# ნაბიჯი 5: 7 % 2 = 1
# ნაბიჯი 6: 1 != 0 = True
# ნაბიჯი 7: True and True = True
# ნაბიჯი 8: False or True = True
result2 = not 5 > 3 or 10 // 3 == 3 and 7 % 2 != 0
print(result2)  # True

# result3 = True or False and not True or False and True
# ნაბიჯი 1: not True = False
# ნაბიჯი 2: False and False = False
# ნაბიჯი 3: False and True = False
# ნაბიჯი 4: True or False = True
# ნაბიჯი 5: True or False = True
result3 = True or False and not True or False and True
print(result3)  # True
```

### ამოცანა 13

```python
value = input("შეიყვანეთ: ")

if value.isdigit():
    print(f"{int(value)} x 2 = {int(value) * 2}")
else:
    print("ეს რიცხვი არ არის")
```

### ამოცანა 14

```python
values = ["42", "3.14", "hello", "", "True", "0", "  ", "-5"]

for v in values:
    if v.strip() == "":
        print(f'"{v}" -> ცარიელი')
    elif v.isdigit():
        print(f'"{v}" -> მთელი რიცხვი')
    elif v.replace(".", "", 1).isdigit():
        print(f'"{v}" -> წილადი')
    else:
        print(f'"{v}" -> ტექსტი')
```

### ამოცანა 15

```python
name = input("სახელი: ")
city = input("ქალაქი: ")
age = int(input("ასაკი: "))
salary = float(input("ხელფასი: "))

birth_year = 2026 - age
annual = salary * 12
tax = annual * 0.20
net = annual - tax
loan_eligible = age >= 21 and salary >= 2000

print("═══════════════════════════")
print(f"  სახელი: {name}")
print(f"  ქალაქი: {city}")
print(f"  დაბ. წელი: {birth_year}")
print(f"  ხელფასი: {salary:,.2f} ₾/თვე")
print(f"  წლიური: {annual:,.2f} ₾")
print(f"  გადასახადი: {tax:,.2f} ₾")
print(f"  წმინდა: {net:,.2f} ₾")
print(f"  სესხის უფლება: {loan_eligible}")
print("═══════════════════════════")
```

</details>
