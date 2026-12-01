# სავარჯიშო ნაკრები 02 — ცვლადები და მონაცემთა ტიპები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- გაუშვით ფაილი შედეგის შესამოწმებლად

---

## 🟢 მარტივი

### ამოცანა 1: პირველი ცვლადები

შექმენით სამი ცვლადი: `name` (თქვენი სახელი), `age` (თქვენი ასაკი) და `height` (თქვენი სიმაღლე მეტრებში). დაბეჭდეთ თითოეული.

**მოსალოდნელი შედეგი:**
```
თამთა
22
1.68
```

---

### ამოცანა 2: ტიპების შემოწმება

მოცემულია ცვლადები:
```python
a = 42
b = 3.14
c = "hello"
d = True
e = None
```

თითოეულისთვის დაბეჭდეთ მნიშვნელობა და ტიპი ერთ ხაზზე.

**მოსალოდნელი შედეგი:**
```
42 — <class 'int'>
3.14 — <class 'float'>
hello — <class 'str'>
True — <class 'bool'>
None — <class 'NoneType'>
```

> **მინიშნება:** `print(a, "—", type(a))`

---

### ამოცანა 3: ცვლადების გაცვლა

მოცემულია:
```python
x = 10
y = 20
```

გაცვალეთ `x` და `y`-ის მნიშვნელობები (დამხმარე ცვლადის გამოყენებით) და დაბეჭდეთ შედეგი.

**მოსალოდნელი შედეგი:**
```
x = 20, y = 10
```

> **მინიშნება:** შექმენით დროებითი ცვლადი `temp`, ან გამოიყენეთ Python-ის ხერხი: `x, y = y, x`.

---

### ამოცანა 4: პროფილი

შექმენით ცვლადები: `first_name`, `last_name`, `birth_year`, `city`. დაბეჭდეთ ყველა ერთ წინადადებაში `print()`-ის მძიმით.

**მოსალოდნელი შედეგი:**
```
ანა გელაშვილი, 2004, თბილისი
```

> **მინიშნება:** `print(first_name, last_name + ",", birth_year, city)` — `+` აერთებს ტექსტებს, მძიმა ჰარით ყოფს.

---

## 🟡 საშუალო

### ამოცანა 5: int vs float

მოცემულია:
```python
a = 10
b = 3
```

გამოთვალეთ და დაბეჭდეთ:
- `a / b` (ჩვეულებრივი გაყოფა) — რა ტიპის შედეგია?
- `a // b` (მთელრიცხვა გაყოფა) — რა ტიპის შედეგია?
- `a / 5` — რა ტიპის შედეგია, მიუხედავად იმისა რომ გაყოფა ზუსტია?

ყოველ შედეგს გვერდით დაბეჭდეთ ტიპი.

**მოსალოდნელი შედეგი:**
```
a / b = 3.3333333333333335 — <class 'float'>
a // b = 3 — <class 'int'>
a / 5 = 2.0 — <class 'float'>
```

---

### ამოცანა 6: გადანიშვნა

მოცემულია:
```python
mystery = 100
```

1. დაბეჭდეთ `mystery` და მისი ტიპი
2. გადანიშნეთ `mystery = "hundred"` და ისევ დაბეჭდეთ
3. გადანიშნეთ `mystery = True` და ისევ დაბეჭდეთ

რა დასკვნას გამოიტანთ ამ ქცევიდან? ჩაწერეთ კომენტარის სახით (`#`).

**მოსალოდნელი შედეგი:**
```
100 — <class 'int'>
hundred — <class 'str'>
True — <class 'bool'>
```

---

### ამოცანა 7: მრავალი ცვლადის გამოთვლა

ერთ ხაზზე შექმენით სამი ცვლადი:
```python
width, height, depth = 5, 3, 2
```

გამოთვალეთ:
- ფართობი (`width * height`)
- მოცულობა (`width * height * depth`)
- პერიმეტრი (`2 * (width + height)`)

ყველა შედეგი დაბეჭდეთ ტექსტთან ერთად.

**მოსალოდნელი შედეგი:**
```
ფართობი: 15
მოცულობა: 30
პერიმეტრი: 16
```

---

### ამოცანა 8: ტიპების ცხრილი

შექმენით თითო ცვლადი თითოეული ტიპისთვის (`int`, `float`, `str`, `bool`, `None`) და დაბეჭდეთ ცხრილის სახით:

**მოსალოდნელი შედეგი:**
```
მნიშვნელობა     ტიპი
-----------     ----
42              int
3.14            float
გამარჯობა       str
True            bool
None            NoneType
```

> **მინიშნება:** `type(x).__name__` აბრუნებს ტიპის სახელს ტექსტის სახით (მაგ. `"int"` ნაცვლად `<class 'int'>`-ის).

---

## 🔴 რთული

### ამოცანა 9: წუთები → საათები

მოცემულია:
```python
total_minutes = 527
```

გამოთვალეთ რამდენი **სრული საათი** და რამდენი **დარჩენილი წუთია**. გამოიყენეთ `//` და `%`.

**მოსალოდნელი შედეგი:**
```
527 წუთი = 8 საათი და 47 წუთი
```

---

### ამოცანა 10: ტემპერატურის კონვერტორი

მოცემულია:
```python
celsius = 36.6
```

გამოთვალეთ:
- ფარენჰაიტი: `F = C * 9/5 + 32`
- კელვინი: `K = C + 273.15`

დაბეჭდეთ სამივე მნიშვნელობა ორი ათწილადის სიზუსტით.

**მოსალოდნელი შედეგი:**
```
ცელსიუსი:    36.60
ფარენჰაიტი:  97.88
კელვინი:     309.75
```

> **მინიშნება:** ფორმატირებისთვის: `print(f"ცელსიუსი: {celsius:.2f}")`. f-string-ს დეტალურად მომავალ კვირას ვისწავლით — ახლა უბრალოდ `round(value, 2)` გამოიყენეთ.

---

### ამოცანა 11: სტუდენტის პროფილის ანალიზი

შექმენით ცვლადები:
```python
student_name = "ლუკა"
age = 22
gpa = 3.45
credits_completed = 120
credits_required = 240
is_enrolled = True
scholarship = None
```

გამოთვალეთ:
- პროგრესის პროცენტი (`credits_completed / credits_required * 100`)
- აქვს თუ არა სტიპენდია (`scholarship` შეადარეთ `None`-ს: `scholarship != None`)
- ხვდება თუ არა წარჩინებულთა სიაში (`gpa > 3.5`)

ყველა შედეგი დაბეჭდეთ ფორმატირებულ ანგარიშად:

**მოსალოდნელი შედეგი:**
```
=== სტუდენტის ანგარიში ===
სახელი: ლუკა
ასაკი: 22
GPA: 3.45
პროგრესი: 50.0%
ჩარიცხული: True
სტიპენდია: False
წარჩინებული: False
```

---

### ამოცანა 12: float-ის საიდუმლო

დაბეჭდეთ ამ გამოთვლების შედეგი:

```python
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
```

რატომ არის შედეგი მოულოდნელი? ჩაწერეთ პასუხი კომენტარის სახით (`#`) თქვენს კოდში.

შემდეგ იპოვეთ გზა, როგორ შეადაროთ ორი float რიცხვი "დაახლოებით ტოლობაზე":

```python
result = 0.1 + 0.2
expected = 0.3
```

> **მინიშნება:** გამოიყენეთ `round()` ან `abs(result - expected) < 0.0001`.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
name = "თამთა"
age = 22
height = 1.68

print(name)
print(age)
print(height)
```

### ამოცანა 2

```python
a = 42
b = 3.14
c = "hello"
d = True
e = None

print(a, type(a))
print(b, type(b))
print(c, type(c))
print(d, type(d))
print(e, type(e))
```

### ამოცანა 3

```python
x = 10
y = 20

temp = x
x = y
y = temp
print("x =", x, "y =", y)

# ან Python-ის ხერხით:
# x, y = y, x
```

### ამოცანა 4

```python
first_name = "ანა"
last_name = "გელაშვილი"
birth_year = 2004
city = "თბილისი"

print(first_name, last_name + ",", birth_year, city)
```

### ამოცანა 5

```python
a = 10
b = 3

result1 = a / b
result2 = a // b
result3 = a / 5

print("a / b =", result1, type(result1))
print("a // b =", result2, type(result2))
print("a / 5 =", result3, type(result3))
```

### ამოცანა 6

```python
mystery = 100
print(mystery, type(mystery))

mystery = "hundred"
print(mystery, type(mystery))

mystery = True
print(mystery, type(mystery))

# დასკვნა: Python-ში ცვლადს ნებისმიერ დროს შეიძლება სხვა ტიპის მნიშვნელობა მიენიჭოს
```

### ამოცანა 7

```python
width, height, depth = 5, 3, 2

area = width * height
volume = width * height * depth
perimeter = 2 * (width + height)

print("ფართობი:", area)
print("მოცულობა:", volume)
print("პერიმეტრი:", perimeter)
```

### ამოცანა 8

```python
my_int = 42
my_float = 3.14
my_str = "გამარჯობა"
my_bool = True
my_none = None

print("მნიშვნელობა     ტიპი")
print("-----------     ----")
print(my_int, "            ", type(my_int).__name__)
print(my_float, "          ", type(my_float).__name__)
print(my_str, "     ", type(my_str).__name__)
print(my_bool, "           ", type(my_bool).__name__)
print(my_none, "           ", type(my_none).__name__)
```

### ამოცანა 9

```python
total_minutes = 527

hours = total_minutes // 60
minutes = total_minutes % 60

print(total_minutes, "წუთი =", hours, "საათი და", minutes, "წუთი")
```

### ამოცანა 10

```python
celsius = 36.6

fahrenheit = celsius * 9 / 5 + 32
kelvin = celsius + 273.15

print("ცელსიუსი:   ", round(celsius, 2))
print("ფარენჰაიტი: ", round(fahrenheit, 2))
print("კელვინი:    ", round(kelvin, 2))
```

### ამოცანა 11

```python
student_name = "ლუკა"
age = 22
gpa = 3.45
credits_completed = 120
credits_required = 240
is_enrolled = True
scholarship = None

progress = credits_completed / credits_required * 100
has_scholarship = scholarship != None
is_honors = gpa > 3.5

print("=== სტუდენტის ანგარიში ===")
print("სახელი:", student_name)
print("ასაკი:", age)
print("GPA:", gpa)
print("პროგრესი:", str(progress) + "%")
print("ჩარიცხული:", is_enrolled)
print("სტიპენდია:", has_scholarship)
print("წარჩინებული:", is_honors)
```

### ამოცანა 12

```python
print(0.1 + 0.2)        # 0.30000000000000004
print(0.1 + 0.2 == 0.3) # False

# კომპიუტერი ათწილად რიცხვებს ორობით სისტემაში ინახავს.
# 0.1 და 0.2 ზუსტად ვერ გამოისახება ორობითში,
# ამიტომ ჯამი ზუსტად 0.3 არ არის, არამედ 0.30000000000000004.

result = 0.1 + 0.2
expected = 0.3

# გზა 1: round()
print(round(result, 10) == round(expected, 10))  # True

# გზა 2: abs() სხვაობა
print(abs(result - expected) < 0.0001)  # True
```

</details>
