# სავარჯიშო ნაკრები 29 — ხარვეზები + GroupBy (კვირა 8 პრაქტიკა)

## ინსტრუქცია
- ეს **კომბინირებული** ნაკრებია: ჯერ წმენდა, მერე დაჯგუფება
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში; ყოველ ანალიზს დაურთეთ ინტერპრეტაცია

> **ნიმუში მონაცემები (ხარვეზიანი):**
> ```python
> import pandas as pd
> import numpy as np
>
> df = pd.DataFrame({
>     "region":   ["West","East","Central","West","South","East","West","Central","South","East"],
>     "category": ["Furniture","Technology","Office","Technology","Furniture",
>                  "Office","Technology","Furniture",None,"Technology"],
>     "sales":    [261.9, 731.9, np.nan, 957.6, 1706.2, 22.4, np.nan, 155.0, 9.9, 1199.0],
>     "profit":   [41.9, 219.6, 5.1, 383.0, -383.0, 2.1, 125.8, 18.0, -12.4, 299.0],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
დათვალე ხარვეზები თითო სვეტში.

### ამოცანა 2
შეავსე `sales`-ის ხარვეზები მედიანით.

### ამოცანა 3
შეავსე `category`-ის ხარვეზი `"უცნობი"`-თ.

### ამოცანა 4
წმენდის შემდეგ — საშუალო `sales` თითო `region`-ში.

---

## 🟡 საშუალო

### ამოცანა 5
შეადარე საშუალო `sales` თითო რეგიონში (ა) ხარვეზების წაშლით (`dropna`) და (ბ) მედიანით შევსებით. განსხვავდება?

### ამოცანა 6
წმენდის შემდეგ — ჯამური `profit` თითო `category`-ში (მათ შორის `"უცნობი"`).

### ამოცანა 7
რამდენი შეკვეთაა თითო `region`-ში და მათგან რამდენი ზარალიანი (`profit < 0`)?

### ამოცანა 8
`agg`-ით შექმენი ანგარიში თითო `region`-ზე: `total_sales`, `avg_profit`, `orders` (წმენდის შემდეგ).

---

## 🔴 რთული

### ამოცანა 9
შეავსე `sales`-ის ხარვეზები **რეგიონის საშუალოთი** (არა გლობალურით). (მინიშნება: `transform("mean")` + `fillna`.)

### ამოცანა 10
წმენდის შემდეგ იპოვე, რომელ `region`-ს აქვს ყველაზე მაღალი საშუალო მოგება (`idxmax`).

### ამოცანა 11
შექმენი "ჯანმრთელობის ანგარიში" თითო რეგიონზე: შეკვეთების რაოდენობა, ზარალიანების %, საშუალო გაყიდვა. (`agg` + bool.)

### ამოცანა 12
სრული პიპლაინი: (1) გაწმინდე ხარვეზები, (2) შექმენი `margin = profit/sales*100`, (3) `groupby("region")`-ით იპოვე საშუალო margin, (4) დაასკვენი, რომელი რეგიონი ყველაზე ეფექტურია. დაურთე 2–3 წინადადება.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df.isna().sum()      # category 1, sales 2 (region 0, profit 0)
```

### ამოცანა 2
```python
df["sales"] = df["sales"].fillna(df["sales"].median())
```

### ამოცანა 3
```python
df["category"] = df["category"].fillna("უცნობი")
```

### ამოცანა 4
```python
df.groupby("region")["sales"].mean()
```

### ამოცანა 5
```python
dropped = df.dropna(subset=["sales"]).groupby("region")["sales"].mean()
filled  = df.assign(
    sales=df["sales"].fillna(df["sales"].median())
).groupby("region")["sales"].mean()
print(dropped)
print(filled)
# West განსხვავდება: dropna ითვალისწინებს მხოლოდ 957.6-ს (261.9 და NaN),
# ხოლო median შევსება ამატებს median-ს NaN-ის ნაცვლად.
```

### ამოცანა 6
```python
df["category"] = df["category"].fillna("უცნობი")
df.groupby("category")["profit"].sum()
```

### ამოცანა 7
```python
df["is_loss"] = df["profit"] < 0
df.groupby("region").agg(
    orders=("profit", "count"),
    losses=("is_loss", "sum"),
)
```

### ამოცანა 8
```python
df["sales"] = df["sales"].fillna(df["sales"].median())
df.groupby("region").agg(
    total_sales=("sales", "sum"),
    avg_profit=("profit", "mean"),
    orders=("sales", "count"),
).reset_index()
```

### ამოცანა 9
```python
df["sales"] = df["sales"].fillna(
    df.groupby("region")["sales"].transform("mean")
)
# თითო NaN ივსება თავისი რეგიონის საშუალოთი (უფრო ზუსტი ვიდრე გლობალური)
```

### ამოცანა 10
```python
df.groupby("region")["profit"].mean().idxmax()
```

### ამოცანა 11
```python
df["is_loss"] = df["profit"] < 0
report = df.groupby("region").agg(
    orders=("profit", "count"),
    loss_pct=("is_loss", "mean"),
    avg_sales=("sales", "mean"),
)
report["loss_pct"] = report["loss_pct"] * 100
print(report)
```

### ამოცანა 12
```python
df["sales"] = df["sales"].fillna(df["sales"].median())
df["category"] = df["category"].fillna("უცნობი")
df["margin"] = df["profit"] / df["sales"] * 100
region_margin = df.groupby("region")["margin"].mean().sort_values(ascending=False)
print(region_margin)
# დასკვნა: ყველაზე მაღალი საშუალო margin-ის მქონე რეგიონი ყველაზე ეფექტურია —
# მაღალი გაყიდვა ≠ მაღალი ეფექტურობა (South-ს დიდი გაყიდვა აქვს, მაგრამ ზარალიანი).
```

</details>
