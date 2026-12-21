# ლექცია: შეცდომების დამუშავება — try/except და დებაგინგი

**კვირა 4 | ოთხშაბათი | 17:00–19:00 (2 სთ)**
**ლექციის ნაწილი: ~45 წთ | პრაქტიკა: ~1 სთ 15 წთ**

---

## კვირის განრიგი — კვირა 4

| დღე | თემა | სავარჯიშო |
|-----|------|-----------|
| ორშაბათი (3სთ) | ფუნქციები (Functions) | ნაკრები 12 |
| სამშაბათი (3სთ) | ფაილებთან მუშაობა (File I/O) | ნაკრები 13 |
| **ოთხშაბათი (2სთ)** | **→ შეცდომების დამუშავება (Error Handling)** | **ნაკრები 14** |
| ხუთშაბათი (2სთ) | ყველაფრის გაერთიანება (Putting It Together) | ნაკრები 15 |

> ამ კვირას ვისწავლეთ ფუნქციები და ფაილებთან მუშაობა. დღეს ვისწავლით შეცდომების დამუშავებას — როგორ გავიგოთ Python-ის შეცდომის შეტყობინებები და როგორ ავირიდოთ პროგრამის ავარიული გათიშვა.

---

## 1. გავრცელებული შეცდომების ტიპები (10 წთ)

### საკვანძო საკითხები

- **SyntaxError** — კოდის სინტაქსი არასწორია (Python ვერ კითხულობს)
- **TypeError** — არასწორი ტიპის ოპერაცია (`"hello" + 5`)
- **ValueError** — სწორი ტიპი, მაგრამ არასწორი მნიშვნელობა (`int("abc")`)
- **NameError** — ცვლადი არ არსებობს (შეცდომა სახელში ან ჯერ არ შეგიქმნიათ)
- **IndexError** — სიის ინდექსი საზღვრებს გარეთ (`lst[10]` როცა 5 ელემენტია)
- **KeyError** — ლექსიკონის გასაღები არ არსებობს (`d["missing_key"]`)
- **FileNotFoundError** — ფაილი ვერ მოიძებნა
- **ZeroDivisionError** — ნულზე გაყოფა

### კოდის მაგალითები

**თითოეული შეცდომის დემონსტრაცია:**
```python
# TypeError — ტიპების შეუთავსებლობა
# result = "ასაკი: " + 25
# TypeError: can only concatenate str (not "int") to str
result = "ასაკი: " + str(25)   # სწორი

# ValueError — მნიშვნელობის შეცდომა
# number = int("abc")
# ValueError: invalid literal for int() with base 10: 'abc'

# NameError — ცვლადი არ არსებობს
# print(username)
# NameError: name 'username' is not defined

# IndexError — ინდექსი საზღვრებს გარეთ
fruits = ["ვაშლი", "მსხალი", "ბანანი"]
# print(fruits[5])
# IndexError: list index out of range

# KeyError — გასაღები არ არსებობს
student = {"სახელი": "ანა", "ქულა": 95}
# print(student["ასაკი"])
# KeyError: 'ასაკი'

# ZeroDivisionError — ნულზე გაყოფა
# result = 100 / 0
# ZeroDivisionError: division by zero

# FileNotFoundError — ფაილი ვერ მოიძებნა
# with open("missing.txt", "r") as f:
#     data = f.read()
# FileNotFoundError: [Errno 2] No such file or directory: 'missing.txt'
```

### გავრცელებული შეცდომები

- SyntaxError-ს Python კოდის გაშვებამდე პოულობს — ის განსხვავდება სხვა შეცდომებისგან
- KeyError-ის ნაცვლად `.get()` გამოიყენეთ: `student.get("ასაკი", "უცნობი")`

### კავშირი მონაცემთა ანალიტიკასთან

- ValueError — CSV ფაილის რიცხვით სვეტში ტექსტი (`int("N/A")`)
- KeyError — ლექსიკონში/DataFrame-ში არარსებული სვეტი
- FileNotFoundError — არასწორი ფაილის გზა, გადატანილი ფაილი

> **გადასვლა:** შეცდომები ვიცნობთ — ახლა ვისწავლოთ Traceback-ის წაკითხვა.

---

## 2. Traceback-ის წაკითხვა (5 წთ)

### საკვანძო საკითხები

- Traceback = შეცდომის „კვალი" — აჩვენებს სად მოხდა შეცდომა
- **ქვემოდან ზემოთ** წაიკითხეთ: ბოლო ხაზი = შეცდომის ტიპი + აღწერა
- `File "script.py", line 5` — ფაილი და ხაზის ნომერი
- ბოლო ხაზი = შეცდომის ტიპი: `ValueError: invalid literal for int()`

### კოდის მაგალითები

```python
# თუ გავუშვებთ ამ კოდს:
def calculate_average(numbers):
    total = sum(numbers)
    return total / len(numbers)

data = []
result = calculate_average(data)

# Traceback (most recent call last):
#   File "script.py", line 6, in <module>
#     result = calculate_average(data)
#   File "script.py", line 3, in calculate_average
#     return total / len(numbers)
# ZeroDivisionError: division by zero

# წაკითხვა ქვემოდან ზემოთ:
# 1. ZeroDivisionError — ნულზე გაყოფა
# 2. ხაზი 3 — total / len(numbers) — len(numbers) = 0
# 3. ხაზი 6 — calculate_average(data) — data ცარიელი სიაა
```

### კავშირი მონაცემთა ანალიტიკასთან

- pandas-ის Traceback-ები გრძელია — ბოლო ხაზი ყოველთვის ყველაზე მნიშვნელოვანია
- Jupyter-ში შეცდომა მხოლოდ იმ უჯრას ჩერდება, სხვები აგრძელებს მუშაობას

> **გადასვლა:** Traceback წაკითხვა ვიცით — ახლა ვისწავლოთ try/except.

---

## 3. try/except — შეცდომის დაჭერა (15 წთ)

### საკვანძო საკითხები

- `try:` — კოდი რომელიც შეიძლება შეცდომას გამოიწვევს
- `except ErrorType:` — რა მოხდეს შეცდომის შემთხვევაში
- `except ErrorType as e:` — შეცდომის ობიექტი `e`-ში (შეტყობინების სანახავად)
- `except:` (ტიპის გარეშე) — ნებისმიერ შეცდომას ჭერს (არ არის რეკომენდებული!)
- რამდენიმე `except` — სხვადასხვა შეცდომისთვის სხვადასხვა დამუშავება

### კოდის მაგალითები

**ძირითადი try/except:**
```python
# ნულზე გაყოფის დაჭერა
def safe_divide(a, b):
    """უსაფრთხო გაყოფა — ნულზე გაყოფისას None აბრუნებს."""
    try:
        result = a / b
        return result
    except ZeroDivisionError:
        print("შეცდომა: ნულზე გაყოფა შეუძლებელია!")
        return None

print(safe_divide(10, 3))    # 3.3333333333333335
print(safe_divide(10, 0))    # შეცდომა: ნულზე გაყოფა შეუძლებელია! → None
```

**as e — შეცდომის შეტყობინება:**
```python
def safe_int(text):
    """სტრინგის int-ად გარდაქმნა — შეცდომის შემთხვევაში None."""
    try:
        return int(text)
    except ValueError as e:
        print(f"შეცდომა: {e}")
        return None

print(safe_int("42"))      # 42
print(safe_int("abc"))     # შეცდომა: invalid literal for int() with base 10: 'abc' → None
print(safe_int("3.14"))    # შეცდომა: invalid literal for int() with base 10: '3.14' → None
```

**რამდენიმე except:**
```python
def get_student_score(students, name, index):
    """სტუდენტის კონკრეტული ქულის მიღება."""
    try:
        scores = students[name]
        return scores[index]
    except KeyError:
        print(f"სტუდენტი '{name}' ვერ მოიძებნა")
        return None
    except IndexError:
        print(f"ქულის ინდექსი {index} არ არსებობს")
        return None

data = {"ანა": [95, 88, 92], "გიორგი": [82, 79]}

print(get_student_score(data, "ანა", 1))       # 88
print(get_student_score(data, "ნინო", 0))      # სტუდენტი 'ნინო' ვერ მოიძებნა → None
print(get_student_score(data, "გიორგი", 5))    # ქულის ინდექსი 5 არ არსებობს → None
```

**ფაილის უსაფრთხო წაკითხვა:**
```python
def read_file(filename):
    """ფაილის უსაფრთხო წაკითხვა."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError:
        print(f"ფაილი '{filename}' ვერ მოიძებნა")
        return None

content = read_file("missing.txt")   # ფაილი 'missing.txt' ვერ მოიძებნა
if content is not None:
    print(content)
else:
    print("ფაილი ვერ წაიკითხა")
```

### გავრცელებული შეცდომები

- `except:` ტიპის გარეშე — `KeyboardInterrupt`-საც დაიჭერს (Ctrl+C ვეღარ გამოვა!)
- ძალიან ფართო try ბლოკი — მხოლოდ ის ხაზი ჩასვით, რომელიც შეცდომას იწვევს
- შეცდომის ჩუმად გადაყლაპვა (`except: pass`) — პრობლემა დამალულია, დებაგინგი შეუძლებელი

### კავშირი მონაცემთა ანალიტიკასთან

- CSV-ში „N/A", „missing", „—" მნიშვნელობები → `ValueError` `int()`-ისას — `try/except`-ით ვმართავთ
- pandas `pd.to_numeric(errors='coerce')` = ჩაშენებული try/except — შეცდომისას NaN ჩასვამს
- ფაილის წაკითხვა ყოველთვის try/except-ში — ფაილი შეიძლება არ არსებობდეს

> **გადასვლა:** try/except ვიცით — ახლა ვისწავლოთ else და finally.

---

## 4. else და finally (5 წთ)

### საკვანძო საკითხები

- `else:` — სრულდება მხოლოდ თუ **არ** მოხდა შეცდომა
- `finally:` — ყოველთვის სრულდება — შეცდომით თუ უშეცდომოდ
- სრული სტრუქტურა: `try → except → else → finally`
- `finally` გამოიყენება რესურსების გათავისუფლებისთვის (ფაილის დახურვა, კავშირის გაწყვეტა)

### კოდის მაგალითები

```python
def process_number(text):
    """რიცხვის დამუშავება სრული try/except/else/finally-ით."""
    try:
        number = int(text)
    except ValueError:
        print(f"'{text}' — არ არის რიცხვი")
    else:
        # მხოლოდ წარმატების შემთხვევაში
        print(f"წარმატება! რიცხვი: {number}, კვადრატი: {number ** 2}")
    finally:
        # ყოველთვის სრულდება
        print("--- დამუშავება დასრულდა ---")

process_number("7")
# წარმატება! რიცხვი: 7, კვადრატი: 49
# --- დამუშავება დასრულდა ---

process_number("abc")
# 'abc' — არ არის რიცხვი
# --- დამუშავება დასრულდა ---
```

### გავრცელებული შეცდომები

- `else` ხშირად ავიწყდებათ — ის `try` ბლოკიდან კოდს გამოიტანს (try ბლოკი რაც შეიძლება მცირე უნდა იყოს)
- `finally` არ არის სავალდებულო — `with` statement ფაილებისთვის საკმარისია

### კავშირი მონაცემთა ანალიტიკასთან

- `else` — „თუ ფაილი წარმატებით წაიკითხა, დაამუშავე" — ლოგიკურად გამოყოფილი ნაწილები
- `finally` — მონაცემთა ბაზის კავშირის დახურვა, დროებითი ფაილის წაშლა

> **გადასვლა:** სრული try/except ვიცით — შევაჯამოთ დებაგინგის სტრატეგიები.

---

## 5. დებაგინგის სტრატეგიები (5 წთ)

### საკვანძო საკითხები

- **წაიკითხეთ Traceback** — ქვემოდან ზემოთ, ბოლო ხაზი = შეცდომის ტიპი
- **print() debugging** — საეჭვო ადგილას `print(variable)` ჩასვით
- **ტიპის შემოწმება** — `print(type(x))` — ხშირად str/int აღრევაა პრობლემა
- **გაამარტივეთ** — კომპლექსური ხაზი ნაწილებად დაყავით
- **Google/Stack Overflow** — შეცდომის შეტყობინება + „python" ძიებაში

### კოდის მაგალითები

**print() debugging:**
```python
def calculate_total(prices, tax_rate):
    """ჯამური ფასის გამოთვლა."""
    total = 0
    for price in prices:
        print(f"DEBUG: price={price}, type={type(price)}")   # დებაგი
        total += price
    
    print(f"DEBUG: total={total}, tax_rate={tax_rate}")   # დებაგი
    return total * (1 + tax_rate)

prices = ["10", "20", "30"]   # შეცდომა — სტრინგებია!
# calculate_total(prices, 0.18)
# DEBUG: price=10, type=<class 'str'>
# TypeError: unsupported operand type(s) for +=: 'int' and 'str'
# გამოვლინდა — prices სტრინგების სიაა, არა რიცხვების!
```

---

## შეჯამება

| თემა | რა ვისწავლეთ |
|------|-------------|
| შეცდომის ტიპები | TypeError, ValueError, KeyError, IndexError, FileNotFoundError, ZeroDivisionError |
| Traceback | ქვემოდან ზემოთ — ბოლო ხაზი = შეცდომის ტიპი და აღწერა |
| try/except | შეცდომის დაჭერა, `as e` — შეტყობინება, რამდენიმე except |
| else/finally | else = წარმატებისას, finally = ყოველთვის |
| დებაგინგი | print() debugging, ტიპის შემოწმება, Traceback-ის წაკითხვა |

---

## შეამოწმე ცოდნა

1. რა განსხვავებაა `TypeError`-სა და `ValueError`-ს შორის?
2. Traceback-ს რომელი მხრიდან უნდა წავიკითხოთ?
3. რატომ არ არის რეკომენდებული `except:` ტიპის გარეშე?
4. რა განსხვავებაა `else`-სა და `finally`-ს შორის try/except-ში?
5. `except: pass` რატომ არის ცუდი პრაქტიკა?
6. ფაილის წაკითხვისას რა შეცდომას ველოდებით?

---

**შემდეგი ლექცია (ხუთშაბათი):** ყველაფრის გაერთიანება — კოდის ორგანიზაცია და სრული სკრიპტები.
