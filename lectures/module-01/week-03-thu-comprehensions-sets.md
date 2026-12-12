# ლექცია: List Comprehensions + Sets — მოკლე და ელეგანტური კოდი

**კვირა 3 | ხუთშაბათი | 17:00–19:00 (2 სთ)**
**ლექციის ნაწილი: ~1 სთ | პრაქტიკა: ~1 სთ**

---

## კვირის განრიგი — კვირა 3

| დღე | თემა | სავარჯიშო |
|-----|------|-----------|
| ორშაბათი (3სთ) | for ციკლის გაღრმავება (nested, enumerate, zip) | ნაკრები 08 |
| სამშაბათი (3სთ) | სიები (Lists) | ნაკრები 09 |
| ოთხშაბათი (2სთ) | ტაპლები + ლექსიკონები (Tuples + Dicts) | ნაკრები 10 |
| **ხუთშაბათი (2სთ)** | **→ List Comprehensions + Sets** | **ნაკრები 11** |

> ამ კვირას ვისწავლეთ for ციკლის ტექნიკები, სიები და ლექსიკონები. დღეს ვისწავლით comprehension-ებს — ციკლის მოკლე ჩაწერას — და sets-ს (სიმრავლეებს).

---

## 1. List Comprehension — ძირითადი სინტაქსი (15 წთ)

### საკვანძო საკითხები

- List comprehension — ციკლის + append-ის მოკლე, ერთხაზიანი ჩანაწერი
- სინტაქსი: `[expression for item in iterable]` — კვადრატულ ფრჩხილებში ციკლი გამოსახულებით
- ეკვივალენტურია for ციკლისა + ცარიელი სიის + append-ის კომბინაციისა
- მუშაობს ნებისმიერ iterable-ზე: `range()`, სტრინგები, სიები, ტაპლები
- expression — ნებისმიერი გამოსახულება: მათემატიკური, ფუნქციის გამოძახება, მეთოდი
- უფრო წაკითხვადი და Pythonic ვიდრე ხელით ციკლი მარტივ შემთხვევებში
- მონაცემთა ანალიტიკაში ვექტორიზებული ოპერაციები (pandas) იგივე იდეაა — "თითოეულ ელემენტზე გამოიყენე"

### კოდის მაგალითები

**ციკლი vs comprehension — გვერდიგვერდ:**
```python
# === ტრადიციული for ციკლი ===
squares = []
for x in range(1, 11):
    squares.append(x ** 2)
print(squares)   # [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

# === იგივე comprehension-ით — ერთი ხაზი ===
squares = [x ** 2 for x in range(1, 11)]
print(squares)   # [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

**სტრინგზე comprehension:**
```python
# სტრინგის ყოველი სიმბოლო — დიდი ასოთი
letters = [char.upper() for char in "hello"]
print(letters)   # ['H', 'E', 'L', 'L', 'O']

# სტრინგის თითოეული სიმბოლოს Unicode კოდი
codes = [ord(c) for c in "Python"]
print(codes)   # [80, 121, 116, 104, 111, 110]
```

**სიაზე comprehension:**
```python
# სიტყვების სიგრძეები
words = ["Python", "მონაცემები", "ანალიტიკა", "სია"]
lengths = [len(word) for word in words]
print(lengths)   # [6, 9, 10, 3]

# სახელების ფორმატირება
names = ["ანა", "გიორგი", "ნინო"]
greetings = [f"გამარჯობა, {name}!" for name in names]
print(greetings)
# ['გამარჯობა, ანა!', 'გამარჯობა, გიორგი!', 'გამარჯობა, ნინო!']
```

**პრაქტიკული მაგალითი — სტრინგ-ფასების float-ად გარდაქმნა:**
```python
# მონაცემები ხშირად სტრინგებად მოდის (CSV ფაილიდან, API-დან)
price_strings = ["12.50", "8.99", "25.00", "3.75", "17.20"]

# ტრადიციული ციკლი
prices = []
for p in price_strings:
    prices.append(float(p))

# comprehension — ერთი ხაზი
prices = [float(p) for p in price_strings]
print(prices)        # [12.5, 8.99, 25.0, 3.75, 17.2]
print(sum(prices))   # 67.44
```

**range()-ით comprehension:**
```python
# ლუწი რიცხვების კვადრატები
even_squares = [x ** 2 for x in range(2, 21, 2)]
print(even_squares)   # [4, 16, 36, 64, 100, 144, 196, 256, 324, 400]

# ტემპერატურა ფარენჰაიტიდან ცელსიუსში
fahrenheit = [32, 50, 68, 86, 104]
celsius = [(f - 32) * 5 / 9 for f in fahrenheit]
print([f"{c:.1f}" for c in celsius])   # ['0.0', '10.0', '20.0', '30.0', '40.0']
```

### გავრცელებული შეცდომები

- გამოსახულების არასწორ პოზიციაზე დაწერა — `[for x in range(10) x ** 2]` არასწორია! გამოსახულება `for`-ის წინ წერეთ
- კვადრატული ფრჩხილების დავიწყება — `x ** 2 for x in range(10)` ფრჩხილების გარეშე generator-ს ქმნის, არა სიას
- ძალიან რთული comprehension-ის დაწერა — თუ ხაზი ძნელად იკითხება, ჩვეულებრივი ციკლი ჯობია
- `print()` comprehension-ში — `[print(x) for x in items]` ტექნიკურად მუშაობს, მაგრამ ცუდი პრაქტიკაა (None-ების სიას ქმნის)

### კავშირი მონაცემთა ანალიტიკასთან

- Comprehension-ის იდეა — "თითოეულ ელემენტს გარდაქმენი" — pandas-ში ვექტორიზაციაა
- `[float(p) for p in prices]` → pandas-ში `df["price"].astype(float)` — სვეტის ტიპის გარდაქმნა
- `[x ** 2 for x in nums]` → pandas-ში `df["value"] ** 2` — სვეტზე მათემატიკური ოპერაცია
- `.apply()` მეთოდი pandas-ში — comprehension-ის ანალოგი რთული ფუნქციებისთვის

> **გადასვლა:** ძირითადი comprehension ვიცით — ახლა დავამატოთ პირობა, რომ შევარჩიოთ ან გარდავქმნათ ელემენტები.

---

## 2. პირობითი Comprehension (10 წთ)

### საკვანძო საკითხები

- ფილტრი: `[expr for item in iterable if condition]` — მხოლოდ პირობის შესაბამისი ელემენტები
- ტრანსფორმაცია: `[expr_true if cond else expr_false for item in iterable]` — ტერნარი ყველა ელემენტზე
- **კრიტიკული განსხვავება:** ფილტრის `if` წერეთ **ბოლოში** (for-ის შემდეგ), ტრანსფორმაციის `if/else` წერეთ **თავში** (for-ის წინ)
- ფილტრი — ამცირებს სიის ზომას (ზოგიერთი ელემენტი ამოვარდება)
- ტრანსფორმაცია — ზომა იგივე რჩება (ყველა ელემენტი რჩება, მაგრამ გარდაქმნილი)
- ორივე შეიძლება გაერთიანდეს ერთ comprehension-ში

### კოდის მაგალითები

**ფილტრის comprehension — `if` ბოლოში:**
```python
# ლუწი რიცხვების გაფილტვრა
evens = [x for x in range(20) if x % 2 == 0]
print(evens)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# ჩაბარებული ქულების გაფილტვრა
scores = [45, 82, 55, 91, 38, 76, 60, 29, 88]
passing = [s for s in scores if s >= 50]
print(passing)   # [82, 55, 91, 76, 60, 88]
print(f"ჩააბარა: {len(passing)} / {len(scores)}")   # ჩააბარა: 6 / 9
```

**ტრანსფორმაციის comprehension — `if/else` თავში:**
```python
# ქულების სტატუსი — ტერნარი ყველა ელემენტზე
scores = [45, 82, 55, 91, 38, 76]
statuses = ["ჩაბარებული" if s >= 50 else "ჩაიჭრა" for s in scores]
print(statuses)
# ['ჩაიჭრა', 'ჩაბარებული', 'ჩაბარებული', 'ჩაბარებული', 'ჩაიჭრა', 'ჩაბარებული']

# რიცხვების კლასიფიკაცია
numbers = [3, -7, 0, 15, -2, 8]
signs = ["დადებითი" if n > 0 else "ნული" if n == 0 else "უარყოფითი" for n in numbers]
print(signs)
# ['დადებითი', 'უარყოფითი', 'ნული', 'დადებითი', 'უარყოფითი', 'დადებითი']
```

**if პოზიციის განსხვავება — ვიზუალურად:**
```python
scores = [45, 82, 55, 91, 38, 76]

# ფილტრი — if ბოლოში → სია მცირდება
passing = [s for s in scores if s >= 50]
print(passing)       # [82, 55, 91, 76] — 4 ელემენტი (6-დან)

# ტრანსფორმაცია — if/else თავში → სიის ზომა იგივეა
labels = ["pass" if s >= 50 else "fail" for s in scores]
print(labels)        # ['fail', 'pass', 'pass', 'pass', 'fail', 'pass'] — 6 ელემენტი
```

**კომბინირებული — ფილტრი + ტრანსფორმაცია:**
```python
# სახელები — 3 სიმბოლოზე გრძელი, Title case-ით
names = ["ანა", "გიორგი", "ნინო", "ია", "თამარი", "ლუკა"]
long_names = [name.title() for name in names if len(name) > 3]
print(long_names)   # ['გიორგი', 'ნინო', 'თამარი', 'ლუკა']

# ფასები — მხოლოდ 10 ლარზე მეტი, 20%-იანი ფასდაკლებით
prices = [5.0, 15.0, 8.0, 25.0, 12.0, 3.0]
discounted = [p * 0.8 for p in prices if p > 10]
print(discounted)   # [12.0, 20.0, 9.6]
```

### გავრცელებული შეცდომები

- `if`-ის პოზიციის აღრევა — ფილტრისთვის `if` ბოლოში, ტრანსფორმაციისთვის `if/else` თავში
- ფილტრში `else`-ის დაწერა — `[x for x in items if x > 0 else -x]` არასწორია! ფილტრს `else` არ აქვს
- ტრანსფორმაციაში `else`-ის გამოტოვება — `[x if x > 0 for x in items]` → `SyntaxError`! ტრანსფორმაციას `else` აუცილებლად სჭირდება

### კავშირი მონაცემთა ანალიტიკასთან

- ფილტრის comprehension → pandas-ში `df[df["score"] >= 50]` — boolean ფილტრაცია
- ტრანსფორმაციის comprehension → pandas-ში `df["score"].apply(lambda x: "pass" if x >= 50 else "fail")`
- `np.where(condition, true_val, false_val)` — NumPy-ის ტერნარი მთელ სვეტზე
- `.query()` მეთოდი pandas-ში — ფილტრაციის კიდევ ერთი გზა

> **გადასვლა:** Comprehension-ებით სიებს ვქმნით და ვფილტრავთ — ახლა ვისწავლოთ sets (სიმრავლეები), რომლებიც უნიკალურ ელემენტებს ინახავს.

---

## 3. Sets — სიმრავლეები (15 წთ)

### საკვანძო საკითხები

- Set (სიმრავლე) — არამოწესრიგებული (unordered) კოლექცია, სადაც ყოველი ელემენტი უნიკალურია
- შექმნა: `{elem1, elem2}` ან `set()` კონსტრუქტორით
- **კრიტიკული:** `{}` ქმნის ცარიელ **ლექსიკონს**, არა set-ს! ცარიელი set-ისთვის `set()` გამოიყენეთ
- ავტომატური დედუპლიკაცია — დუბლიკატები ავტომატურად წაიშლება
- `add(elem)` — ელემენტის დამატება; `remove(elem)` — წაშლა (KeyError თუ არ არსებობს); `discard(elem)` — უსაფრთხო წაშლა
- სიიდან დუბლიკატების მოცილება: `unique = list(set(original))`
- `in` ოპერატორი set-ზე ძალიან სწრაფია (O(1) vs სიის O(n))
- set-ში მხოლოდ hashable (იმუტაბელური) ტიპები ინახება — სიებს ვერ ჩავსვამთ

### კოდის მაგალითები

**Set-ის შექმნა და ავტომატური დედუპლიკაცია:**
```python
# set-ის შექმნა — ფიგურული ფრჩხილებით
fruits = {"ვაშლი", "მსხალი", "ბანანი", "ვაშლი", "მსხალი"}
print(fruits)       # {'ვაშლი', 'მსხალი', 'ბანანი'} — დუბლიკატები წაიშალა
print(len(fruits))  # 3

# set() კონსტრუქტორით სიიდან
numbers = set([1, 2, 2, 3, 3, 3, 4])
print(numbers)   # {1, 2, 3, 4}

# სტრინგიდან set — უნიკალური სიმბოლოები
chars = set("abracadabra")
print(chars)   # {'a', 'b', 'r', 'c', 'd'} — თანმიმდევრობა არ არის გარანტირებული
```

**ცარიელი set — ხაფანგი:**
```python
# ყურადღება! {} ქმნის ცარიელ ლექსიკონს!
wrong = {}
print(type(wrong))   # <class 'dict'> — ეს ლექსიკონია!

# ცარიელი set-ისთვის set() გამოიყენეთ
correct = set()
print(type(correct))   # <class 'set'> — ეს set-ია
```

**ელემენტების დამატება და წაშლა:**
```python
colors = {"წითელი", "ლურჯი", "მწვანე"}

# add() — ელემენტის დამატება
colors.add("ყვითელი")
print(colors)   # {'წითელი', 'ლურჯი', 'მწვანე', 'ყვითელი'}

# add() — თუ უკვე არსებობს, არაფერი ხდება (შეცდომას არ იძლევა)
colors.add("წითელი")
print(colors)   # იგივე — 'წითელი' უკვე იყო

# remove() — წაშლა (KeyError თუ არ არსებობს!)
colors.remove("ლურჯი")
print(colors)   # {'წითელი', 'მწვანე', 'ყვითელი'}
# colors.remove("ვარდისფერი")   # KeyError! არ არსებობს

# discard() — უსაფრთხო წაშლა (შეცდომას არ იძლევა)
colors.discard("ვარდისფერი")   # არაფერი ხდება — შეცდომა არ არის
colors.discard("მწვანე")
print(colors)   # {'წითელი', 'ყვითელი'}
```

**სიიდან დუბლიკატების მოცილება:**
```python
# მონაცემებში ხშირია დუბლიკატები
cities = ["თბილისი", "ბათუმი", "თბილისი", "ქუთაისი", "ბათუმი", "თბილისი"]
print(f"ორიგინალი: {len(cities)} ქალაქი")   # 6

# set-ით დედუპლიკაცია
unique_cities = list(set(cities))
print(f"უნიკალური: {len(unique_cities)} ქალაქი")   # 3
print(unique_cities)   # ['ბათუმი', 'ქუთაისი', 'თბილისი'] — თანმიმდევრობა შეიძლება შეიცვალოს!
```

**in ოპერატორი — სისწრაფის განსხვავება:**
```python
# set-ზე in — ძალიან სწრაფი (O(1))
valid_codes = {"GEO", "USA", "GBR", "FRA", "DEU", "ITA", "ESP"}

user_code = "GEO"
if user_code in valid_codes:
    print(f"{user_code} — ვალიდურია")
# GEO — ვალიდურია

# სიაზე in — ნელი (O(n)), set-ზე — სწრაფი (O(1))
# მილიონი ელემენტის შემთხვევაში განსხვავება მნიშვნელოვანია
```

**set-ში მხოლოდ hashable ელემენტები:**
```python
# ეს მუშაობს — რიცხვები, სტრინგები, ტაპლები hashable-ია
valid = {1, "hello", (1, 2)}
print(valid)   # {1, 'hello', (1, 2)}

# ეს არ მუშაობს — სიები მუტაბელურია (unhashable)
# invalid = {[1, 2], [3, 4]}   # TypeError: unhashable type: 'list'
```

### გავრცელებული შეცდომები

- `{}` ცარიელი ლექსიკონის შექმნა — ცარიელი set-ისთვის `set()` გამოიყენეთ
- `remove()` არარსებულ ელემენტზე → `KeyError` — `discard()` უსაფრთხოა
- set-ში სიის (list) ჩასმა → `TypeError: unhashable type: 'list'` — ტაპლი გამოიყენეთ
- set-ის თანმიმდევრობაზე დაყრდნობა — set არამოწესრიგებულია, ინდექსირება არ მუშაობს `my_set[0]` → `TypeError`
- `list(set(original))` — თანმიმდევრობა არ შენარჩუნდება! თუ თანმიმდევრობა მნიშვნელოვანია, `dict.fromkeys(original)` გამოიყენეთ

### კავშირი მონაცემთა ანალიტიკასთან

- `list(set(data))` → pandas-ში `.unique()` — სვეტის უნიკალური მნიშვნელობები
- `len(set(data))` → pandas-ში `.nunique()` — უნიკალურთა რაოდენობა
- დუბლიკატების მოცილება → pandas-ში `.drop_duplicates()` — მწკრივების დედუპლიკაცია
- `in` ოპერატორი → pandas-ში `.isin()` — სვეტში მნიშვნელობის შემოწმება
- მონაცემთა წმენდისას პირველი ნაბიჯი ხშირად დუბლიკატების მოცილებაა

> **გადასვლა:** Set-ის საფუძვლები ვიცით — ახლა ვისწავლოთ set-ის ოპერაციები და dict comprehension.

---

## 4. Set ოპერაციები + Dict Comprehension (15 წთ)

### საკვანძო საკითხები

- გაერთიანება (union): `a | b` — ორივე set-ის ყველა ელემენტი
- გადაკვეთა (intersection): `a & b` — ორივეში საერთო ელემენტები
- სხვაობა (difference): `a - b` — ელემენტები, რომლებიც `a`-შია, მაგრამ `b`-ში არა
- სიმეტრიული სხვაობა (symmetric difference): `a ^ b` — ელემენტები, რომლებიც მხოლოდ ერთ-ერთშია
- Dict comprehension: `{key: value for item in iterable}` — ლექსიკონის შექმნა comprehension-ით
- Dict comprehension-ს ფილტრიც შეიძლება: `{k: v for k, v in dict.items() if condition}`
- Set ოპერაციები ახალ set-ს ბრუნებენ — ორიგინალი უცვლელია

### კოდის მაგალითები

**Set ოპერაციები — კურსების ჩარიცხვა:**
```python
# ორი კურსის სტუდენტები
python_students = {"ანა", "გიორგი", "ნინო", "ლუკა", "თამარ"}
sql_students = {"ნინო", "თამარ", "დათო", "ელენე", "გიორგი"}

# გაერთიანება | — ორივე კურსის ყველა სტუდენტი
all_students = python_students | sql_students
print(f"სულ უნიკალური: {all_students}")
# {'ანა', 'გიორგი', 'ნინო', 'ლუკა', 'თამარ', 'დათო', 'ელენე'}

# გადაკვეთა & — ორივე კურსზე ჩარიცხული
both = python_students & sql_students
print(f"ორივეზე: {both}")
# {'ნინო', 'თამარ', 'გიორგი'}

# სხვაობა - — მხოლოდ Python-ზე (SQL-ზე არა)
only_python = python_students - sql_students
print(f"მხოლოდ Python: {only_python}")
# {'ანა', 'ლუკა'}

# სხვაობა - — მხოლოდ SQL-ზე (Python-ზე არა)
only_sql = sql_students - python_students
print(f"მხოლოდ SQL: {only_sql}")
# {'დათო', 'ელენე'}

# სიმეტრიული სხვაობა ^ — მხოლოდ ერთ კურსზე ჩარიცხული
exclusive = python_students ^ sql_students
print(f"მხოლოდ ერთზე: {exclusive}")
# {'ანა', 'ლუკა', 'დათო', 'ელენე'}
```

**Set ოპერაციები — სტატისტიკა:**
```python
python_students = {"ანა", "გიორგი", "ნინო", "ლუკა", "თამარ"}
sql_students = {"ნინო", "თამარ", "დათო", "ელენე", "გიორგი"}

print(f"Python-ის სტუდენტები: {len(python_students)}")    # 5
print(f"SQL-ის სტუდენტები: {len(sql_students)}")          # 5
print(f"სულ უნიკალური: {len(python_students | sql_students)}")   # 7
print(f"ორივეზე: {len(python_students & sql_students)}")         # 3
```

**Dict Comprehension — ძირითადი სინტაქსი:**
```python
# სიტყვების სიგრძეების ლექსიკონი
words = ["Python", "data", "analytics", "set", "comprehension"]
word_lengths = {word: len(word) for word in words}
print(word_lengths)
# {'Python': 6, 'data': 4, 'analytics': 9, 'set': 3, 'comprehension': 13}

# რიცხვების კვადრატების ლექსიკონი
squares = {x: x ** 2 for x in range(1, 6)}
print(squares)
# {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# სტუდენტების ქულა — სიიდან ლექსიკონი
names = ["ანა", "გიორგი", "ნინო"]
scores = [95, 82, 91]
gradebook = {name: score for name, score in zip(names, scores)}
print(gradebook)
# {'ანა': 95, 'გიორგი': 82, 'ნინო': 91}
```

**Dict Comprehension — ფილტრით:**
```python
# მხოლოდ ჩაბარებული სტუდენტები
scores = {"ანა": 95, "გიორგი": 42, "ნინო": 88, "ლუკა": 35, "თამარ": 76}

passing = {name: score for name, score in scores.items() if score >= 50}
print(passing)
# {'ანა': 95, 'ნინო': 88, 'თამარ': 76}

failing = {name: score for name, score in scores.items() if score < 50}
print(failing)
# {'გიორგი': 42, 'ლუკა': 35}
```

**Set Comprehension — ბონუსი:**
```python
# set comprehension — ფიგურულ ფრჩხილებში, მაგრამ key:value-ის გარეშე
sentence = "comprehension არის ძალიან სასარგებლო ინსტრუმენტი"
unique_lengths = {len(word) for word in sentence.split()}
print(unique_lengths)   # {13, 7, 8, 12, 14} — სიტყვების უნიკალური სიგრძეები
```

### გავრცელებული შეცდომები

- Set ოპერაციების შედეგი ახალი set-ია — ორიგინალი არ იცვლება
- Set-ის ინდექსირების მცდელობა — `my_set[0]` → `TypeError`! set არამოწესრიგებულია
- Dict comprehension-ში `items()` დავიწყება — `{k: v for k, v in scores}` არ მუშაობს, `scores.items()` სჭირდება
- `{}` აღქმა — Python-ში `{}` არის dict, `{expr for x in items}` არის set comprehension, `{k: v for ...}` არის dict comprehension

### კავშირი მონაცემთა ანალიტიკასთან

- `a & b` (intersection) → SQL-ში `INNER JOIN` — ორ ცხრილში საერთო მწკრივები
- `a | b` (union) → SQL-ში `FULL OUTER JOIN` ან `UNION` — ყველა მწკრივი
- `a - b` (difference) → SQL-ში `LEFT JOIN WHERE b IS NULL` — მხოლოდ ერთ ცხრილში
- Dict comprehension → pandas-ში `df.set_index("name")["score"].to_dict()` — სვეტიდან ლექსიკონის შექმნა
- Set ოპერაციები მონაცემთა ანალიზში ეხმარება ორი მონაცემთა ნაკრების შედარებას

---

## შეჯამება

| თემა | რა ვისწავლეთ |
|------|-------------|
| List Comprehension | `[expr for item in iterable]` — ციკლის მოკლე ჩანაწერი, სიის გენერაცია ერთ ხაზში |
| პირობითი Comprehension | ფილტრი `if` ბოლოში, ტრანსფორმაცია `if/else` თავში — პოზიცია კრიტიკულია |
| Sets (სიმრავლეები) | `set()`, უნიკალური ელემენტები, `add()`/`remove()`/`discard()`, `{}` ≠ ცარიელი set |
| Set ოპერაციები + Dict Comprehension | `\|` `&` `-` `^` — SQL JOIN-ის ანალოგი; `{k: v for ...}` — ლექსიკონის გენერაცია |

---

## შეამოწმე ცოდნა

1. რა განსხვავებაა ტრადიციულ for ციკლსა და list comprehension-ს შორის? როდის ჯობია ტრადიციული ციკლის გამოყენება?
2. რა განსხვავებაა ფილტრის (`if` ბოლოში) და ტრანსფორმაციის (`if/else` თავში) comprehension-ებს შორის?
3. რა მოხდება თუ `empty = {}` დავწერთ — ეს set იქნება თუ ლექსიკონი? როგორ შევქმნათ ცარიელი set?
4. რა განსხვავებაა `remove()` და `discard()` მეთოდებს შორის set-ში?
5. როგორ მოვცილოთ სიიდან დუბლიკატები set-ის გამოყენებით? რა ნაკლი აქვს ამ მიდგომას?
6. რა ოპერატორით ვიპოვით ორ set-ში საერთო ელემენტებს? რა ანალოგია აქვს ამ ოპერაციას SQL-ში?

---

**კვირა 3 დასრულებულია!** ვისწავლეთ: for ციკლის გაღრმავება (enumerate, zip, nested), სიები, ტაპლები, ლექსიკონები, comprehensions და sets.

**საშინაო დავალება:** "ფილმების რეიტინგის ანალიზატორი" — სიების და ლექსიკონების გამოყენებით ფილმების მონაცემების ანალიზი. ჩაბარების ვადა: 21 დეკემბერი.

**შემდეგი კვირა:** ფუნქციები, ფაილებთან მუშაობა (File I/O) და შეცდომების დამუშავება.
