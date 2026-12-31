# სავარჯიშო ნაკრები 24 — ტიპები და თარიღები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები (განზრახ "ბინძური"):**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "order_date": ["2017-01-03", "2017-06-15", "2017-11-28", "2018-02-10", "2018-07-04"],
>     "ship_date":  ["2017-01-07", "2017-06-18", "2017-12-05", "2018-02-11", "2018-07-10"],
>     "price_raw":  ["$1,200", "$350", "N/A", "$890", "$1,050"],
>     "qty":        ["2", "3", "1", "5", "4"],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
გადააქციე `qty` სვეტი ტექსტიდან მთელ რიცხვში (`astype(int)`). შეამოწმე `df.dtypes`.

### ამოცანა 2
გადააქციე `order_date` `datetime` ტიპში (`pd.to_datetime`).

### ამოცანა 3
`order_date`-დან ამოიღე წელი ახალ სვეტში `year`.

### ამოცანა 4
`order_date`-დან ამოიღე თვე ახალ სვეტში `month`.

### ამოცანა 5
`order_date`-დან ამოიღე კვირის დღის სახელი (`day_name()`) სვეტში `weekday`.

---

## 🟡 საშუალო

### ამოცანა 6
გაასუფთავე `price_raw` → რიცხვითი სვეტი `price`: მოაშორე `$` და `,`, გადააქციე `float`-ში. რა მოხდება `"N/A"`-ს?

### ამოცანა 7
`pd.to_numeric(errors="coerce")`-ით გადააქციე უკვე გაწმენდილი ფასი და დაადასტურე, რომ `"N/A"` → `NaN`.

### ამოცანა 8
გადააქციე `ship_date` `datetime`-ში და გამოთვალე მიწოდების დღეები სვეტში `ship_days = ship_date - order_date`.

### ამოცანა 9
აჩვენე მხოლოდ 2018 წლის შეკვეთები (`.dt.year == 2018`).

### ამოცანა 10
აჩვენე შეკვეთები, რომლებიც `2017-06-01`-ის შემდეგ გაკეთდა.

### ამოცანა 11
რამდენი უნიკალური წელია `order_date`-ში? (`.dt.year.nunique()`.)

---

## 🔴 რთული

### ამოცანა 12
სრული წმენდის პიპლაინი: (1) `qty`→int, (2) `price` გაწმინდე→float, (3) `order_date`/`ship_date`→datetime, (4) შექმენი `total = price * qty`, (5) `ship_days`. დაბეჭდე `info()` — ყველა ტიპი სწორია?

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df["qty"] = df["qty"].astype(int)
print(df.dtypes)        # qty → int64
```

### ამოცანა 2
```python
df["order_date"] = pd.to_datetime(df["order_date"])
```

### ამოცანა 3
```python
df["year"] = df["order_date"].dt.year        # 2017, 2017, 2017, 2018, 2018
```

### ამოცანა 4
```python
df["month"] = df["order_date"].dt.month      # 1, 6, 11, 2, 7
```

### ამოცანა 5
```python
df["weekday"] = df["order_date"].dt.day_name()
```

### ამოცანა 6
```python
df["price"] = (df["price_raw"]
               .str.replace("$", "", regex=False)
               .str.replace(",", "", regex=False))
# "N/A" რჩება ტექსტად — astype(float) აქ შეცდომას მოგცემდა. ამიტომ ამოცანა 7.
```

### ამოცანა 7
```python
df["price"] = pd.to_numeric(df["price"], errors="coerce")
print(df["price"])
# 1200.0, 350.0, NaN, 890.0, 1050.0   ← "N/A" გახდა NaN
```

### ამოცანა 8
```python
df["ship_date"] = pd.to_datetime(df["ship_date"])
df["ship_days"] = (df["ship_date"] - df["order_date"]).dt.days
# 4, 3, 7, 1, 6
```

### ამოცანა 9
```python
df[df["order_date"].dt.year == 2018]        # ბოლო 2 მწკრივი
```

### ამოცანა 10
```python
df[df["order_date"] > "2017-06-01"]         # 4 მწკრივი (ყველა, გარდა 2017-01-03-ისა)
```

### ამოცანა 11
```python
print(df["order_date"].dt.year.nunique())   # 2 (2017, 2018)
```

### ამოცანა 12
```python
df["qty"] = df["qty"].astype(int)
df["price"] = pd.to_numeric(
    df["price_raw"].str.replace("$","",regex=False).str.replace(",","",regex=False),
    errors="coerce",
)
df["order_date"] = pd.to_datetime(df["order_date"])
df["ship_date"]  = pd.to_datetime(df["ship_date"])
df["total"] = df["price"] * df["qty"]
df["ship_days"] = (df["ship_date"] - df["order_date"]).dt.days
df.info()
# qty: int64, price: float64, order_date/ship_date: datetime64, total: float64
# total: 2400.0, 1050.0, NaN(N/A*1), 4450.0, 4200.0
```

</details>
