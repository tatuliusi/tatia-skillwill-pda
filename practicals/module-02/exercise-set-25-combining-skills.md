# სავარჯიშო ნაკრები 25 — უნარების გაერთიანება (კვირა 7)

## ინსტრუქცია
- ეს არის **კომბინირებული** ნაკრები: ფილტრი + `apply` + `.str` + თარიღები ერთად
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში; ყოველ ამოცანას ახლავს **ინტერპრეტაცია** (1 წინადადება)

> **ნიმუში მონაცემები:**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "order_id":   ["CA-1001","CA-1002","US-1003","CA-1004","US-1005","CA-1006","US-1007","CA-1008"],
>     "customer":   [" Ana G. ","GIORGI B.","nino k.","Luka T.","ANA G.","Nino K."," Dato M.","giorgi b."],
>     "region":     ["West","East","Central","West","South","Central","East","West"],
>     "order_date": ["2017-01-05","2017-03-12","2017-06-20","2017-09-01","2017-11-15","2018-01-10","2018-04-22","2018-08-30"],
>     "sales":      [261.9, 731.9, 14.6, 957.6, 1706.2, 88.5, 503.1, 340.2],
>     "discount":   [0.0, 0.0, 0.2, 0.0, 0.45, 0.1, 0.0, 0.2],
>     "profit":     [41.9, 219.6, 5.1, 383.0, -383.0, 20.1, 125.8, 40.8],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
გაწმინდე `customer`: strip + title case. *ინტერპრეტაცია: რამდენი უნიკალური მომხმარებელი დარჩა?*

### ამოცანა 2
გადააქციე `order_date` `datetime`-ში და შექმენი სვეტი `year`.

### ამოცანა 3
აჩვენე მხოლოდ `"West"` რეგიონის შეკვეთები.

### ამოცანა 4
შექმენი სვეტი `margin = profit / sales * 100`.

---

## 🟡 საშუალო

### ამოცანა 5
აჩვენე 2017 წლის შეკვეთები, სადაც `sales > 200`.

### ამოცანა 6
`apply`-ით შექმენი სვეტი `tier`: `sales>=1000`→"დიდი", `>=300`→"საშუალო", დანარჩენი→"პატარა".

### ამოცანა 7
იპოვე ზარალიანი შეკვეთები (`profit < 0`) და აჩვენე მათი `order_id`, `discount`, `profit`. *ინტერპრეტაცია: რა აქვთ საერთო?*

### ამოცანა 8
`map`-ის ან `apply`-ის გარეშე, მხოლოდ `.str`-ით: ამოიღე `order_id`-დan პრეფიქსი (`"CA"` ან `"US"`) სვეტში `country_code`. (მინიშნება: `.str[:2]`.)

---

## 🔴 რთული

### ამოცანა 9
შექმენი სვეტი `customer_clean` (strip+title), შემდეგ გაფილტრე ყველა შეკვეთა მომხმარებლისა "Ana G." — რამდენია და რა არის მათი ჯამური `sales`?

### ამოცანა 10
2018 წლის შეკვეთებისთვის გამოთვალე საშუალო `profit`. შეადარე 2017 წელს. *ინტერპრეტაცია: რომელი წელი იყო უკეთესი?*

### ამოცანა 11
იპოვე შეკვეთები, სადაც `discount > 0` **და** `margin < 10` (გამოიყენე ამოცანა 4-ის `margin`). *ინტერპრეტაცია: ფასდაკლება ამცირებს მარჟას?*

### ამოცანა 12
სრული მინი-ანალიზი: გაწმინდე მონაცემი (customer, თარიღი, margin), შემდეგ იპოვე:
(ა) ყველაზე მომგებიანი რეგიონი საშუალო `profit`-ით,
(ბ) რომელ თვეში იყო ყველაზე მეტი შეკვეთა,
(გ) ტოპ-3 შეკვეთა `sales`-ით.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df["customer"] = df["customer"].str.strip().str.title()
print(df["customer"].nunique())
# "Ana G.", "Giorgi B.", "Nino K.", "Luka T.", "Dato M." → 5 უნიკალური
```

### ამოცანა 2
```python
df["order_date"] = pd.to_datetime(df["order_date"])
df["year"] = df["order_date"].dt.year
```

### ამოცანა 3
```python
df[df["region"] == "West"]      # CA-1001, CA-1004, CA-1008
```

### ამოცანა 4
```python
df["margin"] = df["profit"] / df["sales"] * 100
```

### ამოცანა 5
```python
df[(df["order_date"].dt.year == 2017) & (df["sales"] > 200)]
# CA-1001(261.9), CA-1002(731.9), CA-1004(957.6), US-1005(1706.2)
```

### ამოცანა 6
```python
def tier(s):
    if s >= 1000:
        return "დიდი"
    elif s >= 300:
        return "საშუალო"
    return "პატარა"

df["tier"] = df["sales"].apply(tier)
```

### ამოცანა 7
```python
loss = df[df["profit"] < 0][["order_id", "discount", "profit"]]
print(loss)
# US-1005: discount=0.45, profit=-383.0
# საერთო: მაღალი ფასდაკლება თან ახლავს ზარალს.
```

### ამოცანა 8
```python
df["country_code"] = df["order_id"].str[:2]   # "CA" / "US"
```

### ამოცანა 9
```python
df["customer"] = df["customer"].str.strip().str.title()
ana = df[df["customer"] == "Ana G."]
print(len(ana), ana["sales"].sum())
# 2 შეკვეთა (CA-1001, US-1005), ჯამი = 261.9 + 1706.2 = 1968.1
```

### ამოცანა 10
```python
y2018 = df[df["order_date"].dt.year == 2018]["profit"].mean()
y2017 = df[df["order_date"].dt.year == 2017]["profit"].mean()
print(f"2017: {y2017:.1f}, 2018: {y2018:.1f}")
# 2017 ≈ 53.3, 2018 ≈ 62.2 — 2018 უკეთესი საშუალო მოგებით
```

### ამოცანა 11
```python
df["margin"] = df["profit"] / df["sales"] * 100
df[(df["discount"] > 0) & (df["margin"] < 10)]
# US-1003 (0.2 / 34.9%... → არა), US-1005 (0.45 / -22.4%), CA-1008 (0.2 / 12%... → არა)
# ზარალიანი/დაბალ-მარჟიანი შეკვეთები ფასდაკლებიანია → დიახ, ფასდაკლება ამცირებს მარჟას.
```

### ამოცანა 12
```python
df["customer"] = df["customer"].str.strip().str.title()
df["order_date"] = pd.to_datetime(df["order_date"])
df["margin"] = df["profit"] / df["sales"] * 100

# (ა) ყველაზე მომგებიანი რეგიონი
best_region = df.groupby("region")["profit"].mean().idxmax()

# (ბ) ყველაზე ხშირი თვე
busiest_month = df["order_date"].dt.month.value_counts().idxmax()

# (გ) ტოპ-3 sales
top3 = df.nlargest(3, "sales")[["order_id", "sales"]]

print(best_region, busiest_month)
print(top3)
```

> შენიშვნა: groupby დეტალურად კვირა 8-ში — აქ მხოლოდ გასაცნობად.

</details>
