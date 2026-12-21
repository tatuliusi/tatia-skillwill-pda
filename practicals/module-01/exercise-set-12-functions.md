# სავარჯიშო ნაკრები 12 — ფუნქციები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- ამოხსნები ჩაწერეთ `.py` ფაილში
- გაუშვით ფაილი შედეგის შესამოწმებლად

---

## 🟢 მარტივი

### ამოცანა 1: ლუწობის შემოწმება

დაწერეთ ფუნქცია `is_even(n)`, რომელიც `True` აბრუნებს თუ რიცხვი ლუწია, `False` — თუ კენტი.

**მოსალოდნელი შედეგი:**
```
is_even(4) → True
is_even(7) → False
is_even(0) → True
```

---

### ამოცანა 2: ცელსიუსი → ფარენჰაიტი

დაწერეთ ფუნქცია `celsius_to_fahrenheit(celsius)`, რომელიც ცელსიუსს ფარენჰაიტში გარდაქმნის. ფორმულა: `F = C * 9/5 + 32`.

**მოსალოდნელი შედეგი:**
```
celsius_to_fahrenheit(0) → 32.0
celsius_to_fahrenheit(100) → 212.0
celsius_to_fahrenheit(37) → 98.6
```

---

### ამოცანა 3: მისალმება

დაწერეთ ფუნქცია `greet(name, greeting="გამარჯობა")`, რომელიც ფორმატირებულ მისალმებას აბრუნებს.

**მოსალოდნელი შედეგი:**
```
greet("ანა") → გამარჯობა, ანა!
greet("გიორგი", "საღამო მშვიდობისა") → საღამო მშვიდობისა, გიორგი!
```

---

### ამოცანა 4: მაქსიმუმის პოვნა

დაწერეთ ფუნქცია `find_max(numbers)`, რომელიც სიაში ყველაზე დიდ რიცხვს აბრუნებს. `max()` ჩაშენებული ფუნქცია **არ** გამოიყენოთ.

მოცემულია:
```python
data = [45, 12, 78, 34, 90, 23]
```

**მოსალოდნელი შედეგი:**
```
find_max([45, 12, 78, 34, 90, 23]) → 90
```

---

### ამოცანა 5: სიტყვების დათვლა

დაწერეთ ფუნქცია `count_words(text)`, რომელიც ტექსტში სიტყვების რაოდენობას აბრუნებს.

**მოსალოდნელი შედეგი:**
```
count_words("Python არის შესანიშნავი ენა") → 4
count_words("") → 0
count_words("ერთი") → 1
```

---

## 🟡 საშუალო

### ამოცანა 6: ფასის ფორმატირება

დაწერეთ ფუნქცია `format_price(amount, currency="₾", decimals=2)`, რომელიც ფორმატირებულ ფასს აბრუნებს.

**მოსალოდნელი შედეგი:**
```
format_price(49.9) → "49.90 ₾"
format_price(49.9, "$") → "49.90 $"
format_price(1234.5, "€", 0) → "1234 €"
```

---

### ამოცანა 7: მინიმუმი და მაქსიმუმი

დაწერეთ ფუნქცია `min_max(numbers)`, რომელიც ერთდროულად აბრუნებს სიის მინიმუმსა და მაქსიმუმს (ტაპლად).

მოცემულია:
```python
data = [45, 12, 78, 34, 90, 23]
```

**მოსალოდნელი შედეგი:**
```
smallest, largest = min_max([45, 12, 78, 34, 90, 23])
# smallest = 12, largest = 90
```

---

### ამოცანა 8: ფაქტორიალი (რეკურსია)

დაწერეთ ფუნქცია `factorial(n)`, რომელიც რეკურსიულად ითვლის ფაქტორიალს.

> **მინიშნება:** `n! = n * (n-1)!`, ხოლო `0! = 1` (საბაზო შემთხვევა)

**მოსალოდნელი შედეგი:**
```
factorial(0) → 1
factorial(5) → 120
factorial(7) → 5040
```

---

### ამოცანა 9: ქულების სტატისტიკა

დაწერეთ ფუნქცია `calculate_stats(scores)`, რომელიც აბრუნებს სამ მნიშვნელობას: საშუალო, მინიმუმ და მაქსიმუმ.

მოცემულია:
```python
scores = [85, 92, 78, 95, 88, 73, 91]
```

**მოსალოდნელი შედეგი:**
```
avg, low, high = calculate_stats([85, 92, 78, 95, 88, 73, 91])
საშუალო: 86.0
მინიმუმი: 73
მაქსიმუმი: 95
```

---

### ამოცანა 10: სიის ფილტრაცია

დაწერეთ ფუნქცია `filter_by_length(words, min_length=5)`, რომელიც აბრუნებს მხოლოდ იმ სიტყვებს, რომლებიც `min_length`-ზე გრძელია (ან ტოლი).

მოცემულია:
```python
words = ["Python", "AI", "data", "analytics", "ml", "visualization"]
```

**მოსალოდნელი შედეგი:**
```
filter_by_length(words) → ['Python', 'analytics', 'visualization']
filter_by_length(words, 3) → ['Python', 'data', 'analytics', 'visualization']
```

---

## 🔴 რთული

### ამოცანა 11: სტრინგის ანალიზატორი

დაწერეთ ფუნქციების ნაკრები:
- `count_vowels(text)` — ხმოვნების (a, e, i, o, u) რაოდენობა
- `count_consonants(text)` — თანხმოვნების რაოდენობა (ასოები, რომლებიც ხმოვნები არ არის)
- `analyze_text(text)` — იძახებს ორივე ფუნქციას და აბრუნებს ლექსიკონს

მოცემულია:
```python
text = "Hello World"
```

**მოსალოდნელი შედეგი:**
```
analyze_text("Hello World") → {'ხმოვნები': 3, 'თანხმოვნები': 7, 'სიგრძე': 11}
```

---

### ამოცანა 12: პაროლის სიძლიერის შემოწმება

დაწერეთ ფუნქცია `check_password(password)`, რომელიც აბრუნებს პაროლის სიძლიერეს: `"სუსტი"`, `"საშუალო"` ან `"ძლიერი"`.

კრიტერიუმები:
- **სუსტი:** 8 სიმბოლოზე ნაკლები
- **საშუალო:** 8+ სიმბოლო, მაგრამ ჰქონდეს ან ციფრი ან დიდი ასო
- **ძლიერი:** 8+ სიმბოლო, ჰქონდეს ციფრი **და** დიდი ასო **და** პატარა ასო

> **მინიშნება:** გამოიყენეთ `any()` ფუნქცია: `any(c.isdigit() for c in password)`

**მოსალოდნელი შედეგი:**
```
check_password("abc") → "სუსტი"
check_password("abcdefgh") → "საშუალო"
check_password("Abc12345") → "ძლიერი"
```

---

### ამოცანა 13: რიცხვის ფორმატირება სიტყვებით

დაწერეთ ფუნქცია `format_number(n)`, რომელიც რიცხვს ფორმატირებულ სტრინგად გარდაქმნის:
- 1000+ → `"1.0K"`
- 1000000+ → `"1.0M"`
- 1000000000+ → `"1.0B"`
- სხვა → რიცხვი სტრინგად

**მოსალოდნელი შედეგი:**
```
format_number(500) → "500"
format_number(1500) → "1.5K"
format_number(2500000) → "2.5M"
format_number(1200000000) → "1.2B"
```

---

### ამოცანა 14: სტუდენტების რეიტინგი

დაწერეთ სამი ფუნქცია:
- `calculate_grade(score)` — ქულის მიხედვით ასოს აბრუნებს (90+ → "A", 80+ → "B", 70+ → "C", 60+ → "D", სხვა → "F")
- `create_report(students)` — სტუდენტების სიაზე (ლექსიკონი: სახელი + ქულა) აბრუნებს ანგარიშს ასო-შეფასებით
- `print_report(report)` — ანგარიშის ბეჭდვა ფორმატირებულად

მოცემულია:
```python
students = [
    {"სახელი": "ანა", "ქულა": 95},
    {"სახელი": "გიორგი", "ქულა": 82},
    {"სახელი": "ნინო", "ქულა": 67},
    {"სახელი": "ლუკა", "ქულა": 91},
    {"სახელი": "მარიამი", "ქულა": 55}
]
```

**მოსალოდნელი შედეგი:**
```
=== სტუდენტების ანგარიში ===
1. ანა — 95 — A
2. გიორგი — 82 — B
3. ნინო — 67 — D
4. ლუკა — 91 — A
5. მარიამი — 55 — F
```

---

### ამოცანა 15: მათემატიკური ფუნქციების ბიბლიოთეკა

შექმენით ფუნქციების ნაკრები:
- `is_prime(n)` — მარტივი რიცხვია თუ არა (True/False)
- `fibonacci(n)` — ფიბონაჩის მიმდევრობის პირველი `n` ელემენტი (სიად)
- `gcd(a, b)` — უდიდესი საერთო გამყოფი (ევკლიდეს ალგორითმით)
- `math_summary(n)` — ბეჭდავს: n არის ლუწი/კენტი, მარტივი/არამარტივი, ფიბონაჩის `n` ელემენტი, GCD(n, 12)

**მოსალოდნელი შედეგი:**
```
math_summary(7)
→ 7 არის კენტი
→ 7 არის მარტივი
→ ფიბონაჩი (7): [0, 1, 1, 2, 3, 5, 8]
→ GCD(7, 12) = 1
```

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1

```python
def is_even(n):
    """ლუწობის შემოწმება."""
    return n % 2 == 0

print(is_even(4))    # True
print(is_even(7))    # False
print(is_even(0))    # True
```

### ამოცანა 2

```python
def celsius_to_fahrenheit(celsius):
    """ცელსიუსს ფარენჰაიტში გარდაქმნის."""
    return celsius * 9 / 5 + 32

print(celsius_to_fahrenheit(0))     # 32.0
print(celsius_to_fahrenheit(100))   # 212.0
print(celsius_to_fahrenheit(37))    # 98.6
```

### ამოცანა 3

```python
def greet(name, greeting="გამარჯობა"):
    """ფორმატირებული მისალმება."""
    return f"{greeting}, {name}!"

print(greet("ანა"))
print(greet("გიორგი", "საღამო მშვიდობისა"))
```

### ამოცანა 4

```python
def find_max(numbers):
    """სიაში ყველაზე დიდი რიცხვის პოვნა (max()-ის გარეშე)."""
    biggest = numbers[0]
    for num in numbers:
        if num > biggest:
            biggest = num
    return biggest

data = [45, 12, 78, 34, 90, 23]
print(find_max(data))   # 90
```

### ამოცანა 5

```python
def count_words(text):
    """ტექსტში სიტყვების რაოდენობა."""
    if not text.strip():
        return 0
    return len(text.split())

print(count_words("Python არის შესანიშნავი ენა"))   # 4
print(count_words(""))                                # 0
print(count_words("ერთი"))                           # 1
```

### ამოცანა 6

```python
def format_price(amount, currency="₾", decimals=2):
    """ფასის ფორმატირება."""
    return f"{amount:.{decimals}f} {currency}"

print(format_price(49.9))               # 49.90 ₾
print(format_price(49.9, "$"))           # 49.90 $
print(format_price(1234.5, "€", 0))     # 1234 €
```

### ამოცანა 7

```python
def min_max(numbers):
    """მინიმუმი და მაქსიმუმი ტაპლად."""
    return min(numbers), max(numbers)

data = [45, 12, 78, 34, 90, 23]
smallest, largest = min_max(data)
print(f"მინ: {smallest}, მაქს: {largest}")   # მინ: 12, მაქს: 90
```

### ამოცანა 8

```python
def factorial(n):
    """ფაქტორიალი რეკურსიულად."""
    if n == 0:
        return 1
    return n * factorial(n - 1)

print(factorial(0))   # 1
print(factorial(5))   # 120
print(factorial(7))   # 5040
```

### ამოცანა 9

```python
def calculate_stats(scores):
    """საშუალო, მინიმუმი, მაქსიმუმი."""
    avg = sum(scores) / len(scores)
    return avg, min(scores), max(scores)

scores = [85, 92, 78, 95, 88, 73, 91]
avg, low, high = calculate_stats(scores)
print(f"საშუალო: {avg:.1f}")   # საშუალო: 86.0
print(f"მინიმუმი: {low}")      # მინიმუმი: 73
print(f"მაქსიმუმი: {high}")    # მაქსიმუმი: 95
```

### ამოცანა 10

```python
def filter_by_length(words, min_length=5):
    """სიტყვების ფილტრაცია სიგრძის მიხედვით."""
    result = []
    for word in words:
        if len(word) >= min_length:
            result.append(word)
    return result

words = ["Python", "AI", "data", "analytics", "ml", "visualization"]
print(filter_by_length(words))        # ['Python', 'analytics', 'visualization']
print(filter_by_length(words, 3))     # ['Python', 'data', 'analytics', 'visualization']
```

### ამოცანა 11

```python
def count_vowels(text):
    """ხმოვნების დათვლა."""
    vowels = "aeiouAEIOU"
    count = 0
    for char in text:
        if char in vowels:
            count += 1
    return count

def count_consonants(text):
    """თანხმოვნების დათვლა."""
    vowels = "aeiouAEIOU"
    count = 0
    for char in text:
        if char.isalpha() and char not in vowels:
            count += 1
    return count

def analyze_text(text):
    """ტექსტის სრული ანალიზი."""
    return {
        "ხმოვნები": count_vowels(text),
        "თანხმოვნები": count_consonants(text),
        "სიგრძე": len(text)
    }

print(analyze_text("Hello World"))
# {'ხმოვნები': 3, 'თანხმოვნები': 7, 'სიგრძე': 11}
```

### ამოცანა 12

```python
def check_password(password):
    """პაროლის სიძლიერის შემოწმება."""
    if len(password) < 8:
        return "სუსტი"
    
    has_digit = any(c.isdigit() for c in password)
    has_upper = any(c.isupper() for c in password)
    has_lower = any(c.islower() for c in password)
    
    if has_digit and has_upper and has_lower:
        return "ძლიერი"
    return "საშუალო"

print(check_password("abc"))          # სუსტი
print(check_password("abcdefgh"))     # საშუალო
print(check_password("Abc12345"))     # ძლიერი
```

### ამოცანა 13

```python
def format_number(n):
    """რიცხვის ფორმატირება (K, M, B)."""
    if n >= 1_000_000_000:
        return f"{n / 1_000_000_000:.1f}B"
    elif n >= 1_000_000:
        return f"{n / 1_000_000:.1f}M"
    elif n >= 1_000:
        return f"{n / 1_000:.1f}K"
    return str(n)

print(format_number(500))           # 500
print(format_number(1500))          # 1.5K
print(format_number(2500000))       # 2.5M
print(format_number(1200000000))    # 1.2B
```

### ამოცანა 14

```python
def calculate_grade(score):
    """ქულის ასო-შეფასებად გარდაქმნა."""
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    elif score >= 70:
        return "C"
    elif score >= 60:
        return "D"
    return "F"

def create_report(students):
    """ანგარიშის შექმნა — ასო-შეფასების დამატება."""
    report = []
    for student in students:
        entry = {
            "სახელი": student["სახელი"],
            "ქულა": student["ქულა"],
            "შეფასება": calculate_grade(student["ქულა"])
        }
        report.append(entry)
    return report

def print_report(report):
    """ანგარიშის ბეჭდვა."""
    print("=== სტუდენტების ანგარიში ===")
    for i, entry in enumerate(report, 1):
        print(f"{i}. {entry['სახელი']} — {entry['ქულა']} — {entry['შეფასება']}")

students = [
    {"სახელი": "ანა", "ქულა": 95},
    {"სახელი": "გიორგი", "ქულა": 82},
    {"სახელი": "ნინო", "ქულა": 67},
    {"სახელი": "ლუკა", "ქულა": 91},
    {"სახელი": "მარიამი", "ქულა": 55}
]

report = create_report(students)
print_report(report)
```

### ამოცანა 15

```python
def is_prime(n):
    """მარტივი რიცხვია თუ არა."""
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

def fibonacci(n):
    """ფიბონაჩის მიმდევრობის პირველი n ელემენტი."""
    if n <= 0:
        return []
    if n == 1:
        return [0]
    fib = [0, 1]
    for _ in range(2, n):
        fib.append(fib[-1] + fib[-2])
    return fib

def gcd(a, b):
    """უდიდესი საერთო გამყოფი (ევკლიდეს ალგორითმი)."""
    while b:
        a, b = b, a % b
    return a

def math_summary(n):
    """რიცხვის მათემატიკური შეჯამება."""
    parity = "ლუწი" if n % 2 == 0 else "კენტი"
    primality = "მარტივი" if is_prime(n) else "არამარტივი"
    print(f"{n} არის {parity}")
    print(f"{n} არის {primality}")
    print(f"ფიბონაჩი ({n}): {fibonacci(n)}")
    print(f"GCD({n}, 12) = {gcd(n, 12)}")

math_summary(7)
```

</details>
