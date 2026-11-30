# ლექცია: ტიპის კონვერტაცია და ლოგიკური ოპერატორები

**კვირა 2 | სამშაბათი | 18:00–21:00 (3 სთ)**
**ლექციის ნაწილი: ~1 სთ | პრაქტიკა: ~2 სთ**

---

## კვირის განრიგი — კვირა 2

| დღე | თემა | სავარჯიშო |
|-----|------|-----------|
| ორშაბათი (3სთ) | სტრინგები და f-strings | ნაკრები 04 |
| სამშაბათი (3სთ) | **ტიპის კონვერტაცია + ლოგიკური ოპერატორები** | ნაკრები 05 |
| ოთხშაბათი (2სთ) | პირობითი ოპერატორები (if/elif/else) | ნაკრები 06 |
| ხუთშაბათი (2სთ) | while ციკლი | ნაკრები 07 |

> გუშინ ვისწავლეთ სტრინგები და f-strings. დღეს ვისწავლით ტიპების გარდაქმნას, truthy/falsy მნიშვნელობებს და ლოგიკურ ოპერატორებს — ხვალინდელი `if`-ის საფუძვლებს.

---

## 1. ტიპის კონვერტაცია (25 წთ)

### საკვანძო საკითხები

- `int()` — სტრინგს ან float-ს გადაიყვანს მთელ რიცხვში (წყვეტს, არ ამრგვალებს!)
- `float()` — სტრინგს ან int-ს გადაიყვანს წილად რიცხვში
- `str()` — ნებისმიერ მნიშვნელობას გადაიყვანს ტექსტში
- `bool()` — ნებისმიერ მნიშვნელობას გადაიყვანს True ან False-ში
- Falsy მნიშვნელობები: `0`, `0.0`, `""`, `None`, `False`
- Truthy: ყველაფერი დანარჩენი
- `input()` ყოველთვის `str`-ს აბრუნებს — კონვერტაცია აუცილებელია გამოთვლებისთვის

### კოდის მაგალითები

**ძირითადი კონვერტაციები:**
```python
# str → int
age = int("25")
print(age, type(age))        # 25 <class 'int'>

# str → float
price = float("49.99")
print(price, type(price))    # 49.99 <class 'float'>

# int → str
count = str(42)
print(count, type(count))    # 42 <class 'str'>

# float → int (წყვეტს, არ ამრგვალებს!)
print(int(3.99))    # 3  (არა 4!)
print(int(3.01))    # 3
print(int(-2.7))    # -2 (ნულისკენ წყვეტს)
```

**bool() — truthy და falsy:**
```python
# Falsy მნიშვნელობები — bool() აბრუნებს False
print(bool(0))       # False — ნული
print(bool(0.0))     # False — ნულოვანი float
print(bool(""))      # False — ცარიელი სტრინგი
print(bool(None))    # False — None
print(bool(False))   # False — თავად False

# Truthy მნიშვნელობები — bool() აბრუნებს True
print(bool(1))       # True  — ნებისმიერი არანულოვანი რიცხვი
print(bool(-5))      # True  — უარყოფითიც truthy-ა!
print(bool(42))      # True
print(bool("hello")) # True  — არაცარიელი სტრინგი
print(bool("0"))     # True  — სტრინგი "0" არაცარიელია!
print(bool(" "))     # True  — სივრცეც სიმბოლოა
```

**input() + კონვერტაცია — სტანდარტული პატერნი:**
```python
# input() ყოველთვის str-ს აბრუნებს
name = input("სახელი: ")             # str — კონვერტაცია არ სჭირდება
age = int(input("ასაკი: "))          # str → int
salary = float(input("ხელფასი: "))   # str → float

# გამოთვლა კონვერტაციის შემდეგ
tax = salary * 0.20
net = salary - tax
print(f"წმინდა ხელფასი: {net:,.2f} ₾")
```

**კონვერტაციის ჯაჭვი:**
```python
# str → float → int (ორ ნაბიჯში)
text = "3.14"
# int(text)         # ValueError! int() ვერ გარდაქმნის "3.14"-ს
number = int(float(text))   # პირველ float, შემდეგ int
print(number)               # 3

# bool → int (სასარგებლო ხრიკი)
print(int(True))    # 1
print(int(False))   # 0
# ანუ True + True = 2, True * 10 = 10
```

**რატომ არის კონვერტაცია მნიშვნელოვანი:**
```python
# კონვერტაციის გარეშე
a = input("პირველი რიცხვი: ")   # მომხმარებელი შეიყვანს "5"
b = input("მეორე რიცხვი: ")     # მომხმარებელი შეიყვანს "3"
print(a + b)                     # "53" — სტრინგების შეერთება!

# კონვერტაციით
a = int(input("პირველი რიცხვი: "))
b = int(input("მეორე რიცხვი: "))
print(a + b)                     # 8 — რიცხვების ჯამი
```

### გავრცელებული შეცდომები

- `int("3.14")` → `ValueError` — პირველ float-ში გადაიყვანეთ
- `int("hello")` → `ValueError` — ტექსტი ვერ გახდება რიცხვი
- `"5" + "3"` = `"53"` — str + str = შეერთება, არა ჯამი
- `bool("False")` → `True` — სტრინგი `"False"` არაცარიელია, ამიტომ truthy-ა!
- `bool("0")` → `True` — სტრინგი `"0"` ცარიელი არ არის

### კავშირი მონაცემთა ანალიტიკასთან

- CSV ფაილიდან ყველა მონაცემი ტექსტად იტვირთება → კონვერტაცია აუცილებელია
- pandas-ში: `df["price"] = df["price"].astype(float)` — სვეტის ტიპის შეცვლა
- `pd.to_numeric(errors='coerce')` — ვერ-გარდაქმნილ მნიშვნელობებს NaN-ით ცვლის
- Truthy/falsy ლოგიკა pandas-ის ფილტრაციის საფუძველია

> **გადასვლა:** ტიპების გარდაქმნა ვისწავლეთ — ახლა ვისწავლოთ ლოგიკური ოპერატორები, რომელთა გარეშე ხვალ `if`-ს ვერ დავწერთ.

---

## 2. ლოგიკური ოპერატორები (20 წთ)

### საკვანძო საკითხები

- `and` — ორივე პირობა True უნდა იყოს
- `or` — ერთი მაინც True უნდა იყოს
- `not` — ინვერსია (True → False, False → True)
- Short-circuit: `and`-ში თუ პირველი False-ია, მეორე არ მოწმდება
- Short-circuit: `or`-ში თუ პირველი True-ა, მეორე არ მოწმდება
- ლოგიკური ოპერატორები truthy/falsy მნიშვნელობებთან მუშაობს

### კოდის მაგალითები

**and — ორივე ჭეშმარიტი:**
```python
age = 25
has_id = True

# ორივე პირობა True უნდა იყოს
print(age >= 18 and has_id)      # True  — 25 >= 18 და has_id = True
print(age >= 30 and has_id)      # False — 25 >= 30 არის False

# ჭეშმარიტების ცხრილი (truth table)
# True  and True  → True
# True  and False → False
# False and True  → False
# False and False → False
```

**or — ერთი მაინც ჭეშმარიტი:**
```python
is_student = True
is_senior = False

# ერთი მაინც True უნდა იყოს
print(is_student or is_senior)   # True  — is_student = True
print(False or False)            # False — არცერთი

# ჭეშმარიტების ცხრილი
# True  or True  → True
# True  or False → True
# False or True  → True
# False or False → False
```

**not — ინვერსია:**
```python
is_blocked = False

print(not is_blocked)     # True  — False-ის ინვერსია
print(not True)           # False
print(not 0)              # True  — 0 არის falsy, not falsy = True
```

**პრაქტიკული მაგალითები:**
```python
# სესხის დამტკიცება: ასაკი 21+ და შემოსავალი 2000+
age = 25
income = 3000
approved = age >= 21 and income >= 2000
print(f"სესხი: {'დამტკიცებულია' if approved else 'უარყოფილია'}")

# შეღავათიანი ტარიფი: 7 წლამდე ან 65 წლის ზემოთ
age = 70
discount = age < 7 or age > 65
print(f"შეღავათი: {discount}")     # True

# წვდომის შემოწმება
is_admin = False
is_owner = True
has_access = is_admin or is_owner
print(f"წვდომა: {has_access}")     # True
```

**Short-circuit (მოკლე ჩართვა):**
```python
# and: თუ პირველი False-ია, მეორე არ შემოწმდება
x = 0
# x != 0 არის False, ამიტომ 10 / x არ შესრულდება
result = x != 0 and 10 / x > 2
print(result)   # False (და არა ZeroDivisionError!)

# or: თუ პირველი True-ა, მეორე არ შემოწმდება
name = "ანა"
# name არაცარიელია (truthy), ამიტომ "უცნობი" არ გამოიყენება
display = name or "უცნობი"
print(display)   # "ანა"

# ცარიელი სახელის შემთხვევაში
name = ""
display = name or "უცნობი"
print(display)   # "უცნობი"
```

### გავრცელებული შეცდომები

- `and`/`or` პრიორიტეტი: `and` უფრო მაღალია ვიდრე `or`
  ```python
  print(True or False and False)    # True  — ჯერ and: False and False = False, შემდეგ or: True or False = True
  print((True or False) and False)  # False — ფრჩხილები ცვლის თანმიმდევრობას
  ```
- `not` ერთ მნიშვნელობაზე მოქმედებს: `not x > 5` ნიშნავს `(not x) > 5`, არა `not (x > 5)`
- ბუნებრივი ენის ლოგიკა ≠ Python-ის ლოგიკა: "x არის 5 ან 10" ≠ `x == 5 or 10` (სწორია: `x == 5 or x == 10`)

### კავშირი მონაცემთა ანალიტიკასთან

- pandas-ში ფილტრაცია ლოგიკურ ოპერატორებს იყენებს:
  ```python
  # Python-ში: and, or, not
  # pandas-ში: &, |, ~  (ფრჩხილებით!)
  # df[(df["age"] > 25) & (df["salary"] > 3000)]
  ```
- `or` პატერნი = ნაგულისხმევი მნიშვნელობის მიცემა: `name or "N/A"`
- მრავალი პირობის კომბინაცია = კომპლექსური ფილტრაცია

> **გადასვლა:** ლოგიკური ოპერატორები მზადაა — ახლა ვისწავლოთ სრული პრიორიტეტის ცხრილი.

---

## 3. ოპერატორების სრული პრიორიტეტი (15 წთ)

### საკვანძო საკითხები

- პრიორიტეტი განსაზღვრავს, რომელი ოპერაცია შესრულდება პირველი
- მაღალი პრიორიტეტი = ადრე შესრულდება
- ფრჩხილები `()` ყოველთვის ყველაზე მაღალი პრიორიტეტია
- წესი: **ეჭვისას გამოიყენეთ ფრჩხილები!**

### კოდის მაგალითები

**სრული პრიორიტეტის ცხრილი (მაღალიდან დაბალისკენ):**
```python
# 1. ()         — ფრჩხილები
# 2. **         — ხარისხში აყვანა
# 3. -, +       — უნარული (მაგ. -x)
# 4. *, /, //, % — გამრავლება, გაყოფა
# 5. +, -       — შეკრება, გამოკლება
# 6. ==, !=, >, <, >=, <= — შედარება
# 7. not        — ლოგიკური უარყოფა
# 8. and        — ლოგიკური და
# 9. or         — ლოგიკური ან
```

**კომპლექსური მაგალითები:**
```python
# მაგალითი 1: არითმეტიკა + შედარება + ლოგიკა
result = 2 + 3 * 4 > 10 and not False
# ნაბიჯები:
# 1. 3 * 4 = 12            (გამრავლება)
# 2. 2 + 12 = 14           (შეკრება)
# 3. 14 > 10 = True        (შედარება)
# 4. not False = True       (not)
# 5. True and True = True   (and)
print(result)   # True

# მაგალითი 2: or vs and პრიორიტეტი
print(True or False and False)
# 1. False and False = False  (and ჯერ)
# 2. True or False = True     (or მერე)
# შედეგი: True

# მაგალითი 3: ფრჩხილებით ცვლა
print((True or False) and False)
# 1. True or False = True     (ფრჩხილები ჯერ)
# 2. True and False = False   (and მერე)
# შედეგი: False
```

**პრაქტიკული მაგალითი:**
```python
age = 25
salary = 3000
is_student = True

# ფრჩხილების გარეშე — რთული წასაკითხი
result = age > 18 and salary > 2000 or is_student
# 1. age > 18 = True
# 2. salary > 2000 = True
# 3. True and True = True
# 4. True or True = True

# ფრჩხილებით — გასაგები!
result = (age > 18 and salary > 2000) or is_student
# იგივე შედეგი, მაგრამ წაკითხვადი

# სხვა ჯგუფირება — სხვა შედეგი
result = age > 18 and (salary > 2000 or is_student)
```

### გავრცელებული შეცდომები

- `not x == 5` ნიშნავს `(not x) == 5`, არა `not (x == 5)` — გამოიყენეთ ფრჩხილები
- `x == 5 or 10` ნიშნავს `(x == 5) or 10`, არა `x == 5 or x == 10`
  ```python
  x = 3
  print(x == 5 or 10)      # 10 (truthy! — 10 არ არის False)
  print(x == 5 or x == 10) # False (სწორი გზა)
  ```

### კავშირი მონაცემთა ანალიტიკასთან

- pandas-ში ოპერატორების პრიორიტეტი განსხვავებულია → ფრჩხილები **სავალდებულოა**:
  ```python
  # Python:  age > 25 and salary > 3000
  # pandas:  (df["age"] > 25) & (df["salary"] > 3000)
  # ფრჩხილების გარეშე → TypeError!
  ```

---

## შეჯამება

| თემა | რა ვისწავლეთ |
|------|-------------|
| ტიპის კონვერტაცია | `int()`, `float()`, `str()`, `bool()` |
| Truthy/Falsy | `0`, `0.0`, `""`, `None`, `False` = Falsy; დანარჩენი = Truthy |
| input() პატერნი | `int(input(...))`, `float(input(...))` |
| ლოგიკური ოპერატორები | `and`, `or`, `not`, short-circuit |
| პრიორიტეტი | `**` → `* /` → `+ -` → შედარება → `not` → `and` → `or` |

---

## შეამოწმე ცოდნა

1. რა შედეგს დაბეჭდავს `bool("0")`? რატომ?
2. რატომ იძლევა `int("3.14")` შეცდომას და როგორ ავარიდოთ თავი?
3. რა არის short-circuit evaluation? მოიყვანეთ `and`-ის მაგალითი.
4. რა განსხვავებაა `x == 5 or 10` და `x == 5 or x == 10` შორის?

---

**შემდეგი ლექცია (ოთხშაბათი):** პირობითი ოპერატორები — `if`/`elif`/`else` გადაწყვეტილების მიღება.
