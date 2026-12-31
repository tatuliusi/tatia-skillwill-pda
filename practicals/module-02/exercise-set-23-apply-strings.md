# სავარჯიშო ნაკრები 23 — `apply()` და სტრიქონული ოპერაციები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები:**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "customer":  ["  Ana Gelashvili ", "GIORGI BERIDZE", "nino kapanadze", " Luka Tsiklauri"],
>     "email":     ["ANA@Mail.com", "giorgi@MAIL.COM", "Nino@mail.com", "luka@Mail.Com"],
>     "city":      ["Tbilisi", "Batumi", "Tbilisi", "Kutaisi"],
>     "sales":     [261.9, 731.9, 14.6, 957.6],
>     "score":     [85, 92, 78, 95],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
`customer` სვეტს მოაშორე ზედმეტი ჰარები (`.str.strip()`).

### ამოცანა 2
`email` სვეტი გადააქციე მთლიანად პატარა ასოებად.

### ამოცანა 3
შექმენი სვეტი `customer_upper` — `customer` დიდი ასოებით.

### ამოცანა 4
შექმენი სვეტი `name_length` — `customer`-ის სიმბოლოთა რაოდენობა (strip-ის შემდეგ).

### ამოცანა 5
`apply` + `lambda`-თი შექმენი სვეტი `sales_rounded` — `sales` დამრგვალებული მთელ რიცხვამდე.

---

## 🟡 საშუალო

### ამოცანა 6
`customer`-დან (strip-ის შემდეგ) ამოიღე მხოლოდ **სახელი** (პირველი სიტყვა) ახალ სვეტში `first_name`.

### ამოცანა 7
ამოიღე **გვარი** (ბოლო სიტყვა) სვეტში `last_name`.

### ამოცანა 8
`apply` + ჩვეული ფუნქციით შექმენი სვეტი `grade`: `score>=90`→"A", `>=80`→"B", დანარჩენი→"C".

### ამოცანა 9
`map`-ით შექმენი სვეტი `city_ka`: Tbilisi→"თბილისი", Batumi→"ბათუმი", Kutaisi→"ქუთაისი".

### ამოცანა 10
ამოიღე `email`-იდან **დომენი** (`@`-ის შემდეგ ნაწილი) სვეტში `domain`. (მინიშნება: `.str.split("@").str[1]`.)

### ამოცანა 11
`apply(axis=1)`-ით შექმენი სვეტი `label`: `"{first_name} ({city})"` ფორმატში.

---

## 🔴 რთული

### ამოცანა 12
შექმენი სვეტი `initials` — სახელისა და გვარის პირველი ასოები (მაგ. "Ana Gelashvili" → "A.G."). (მინიშნება: `apply` + `split`.)

### ამოცანა 13
გაწმინდე `customer` სრულად: strip + title case (`.str.title()`) ისე, რომ ყველა ასე გამოიყურებოდეს: "Ana Gelashvili".

### ამოცანა 14
შექმენი სვეტი `email_valid` — `True` თუ email შეიცავს `"@"` **და** მთავრდება `".com"`-ით. (მინიშნება: `&`, `.str.contains`, `.str.endswith`.)

### ამოცანა 15
ერთ ჯაჭვში: აიღე `customer`, გაწმინდე (strip + title), ამოიღე პირველი სიტყვა, და დათვალე რამდენი უნიკალური სახელია (`nunique`).

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df["customer"] = df["customer"].str.strip()
```

### ამოცანა 2
```python
df["email"] = df["email"].str.lower()
```

### ამოცანა 3
```python
df["customer_upper"] = df["customer"].str.upper()
```

### ამოცანა 4
```python
df["name_length"] = df["customer"].str.strip().str.len()
```

### ამოცანა 5
```python
df["sales_rounded"] = df["sales"].apply(lambda x: round(x))
# ან ვექტორიზებულად: df["sales"].round().astype(int)
```

### ამოცანა 6
```python
df["first_name"] = df["customer"].str.strip().str.split().str[0]
```

### ამოცანა 7
```python
df["last_name"] = df["customer"].str.strip().str.split().str[-1]
```

### ამოცანა 8
```python
def grade(s):
    if s >= 90:
        return "A"
    elif s >= 80:
        return "B"
    return "C"

df["grade"] = df["score"].apply(grade)
# 85→B, 92→A, 78→C, 95→A
```

### ამოცანა 9
```python
df["city_ka"] = df["city"].map({"Tbilisi":"თბილისი","Batumi":"ბათუმი","Kutaisi":"ქუთაისი"})
```

### ამოცანა 10
```python
df["domain"] = df["email"].str.split("@").str[1]
# mail.com (ყველასთვის, lower-ის შემდეგ)
```

### ამოცანა 11
```python
df["label"] = df.apply(lambda row: f"{row['first_name']} ({row['city']})", axis=1)
```

### ამოცანა 12
```python
def initials(full):
    parts = full.strip().split()
    return ".".join(p[0] for p in parts) + "."

df["initials"] = df["customer"].apply(initials)
# "Ana Gelashvili" → "A.G."
```

### ამოცანა 13
```python
df["customer"] = df["customer"].str.strip().str.title()
# "GIORGI BERIDZE" → "Giorgi Beridze", "nino kapanadze" → "Nino Kapanadze"
```

### ამოცანა 14
```python
df["email_valid"] = df["email"].str.contains("@") & df["email"].str.endswith(".com")
# ყველა True (email-ები ვალიდურია lower-ის შემდეგ)
```

### ამოცანა 15
```python
unique_names = (df["customer"]
                .str.strip()
                .str.title()
                .str.split().str[0]
                .nunique())
print(unique_names)   # 4 — Ana, Giorgi, Nino, Luka
```

</details>
