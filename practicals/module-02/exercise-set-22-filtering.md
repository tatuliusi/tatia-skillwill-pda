# სავარჯიშო ნაკრები 22 — ფილტრაცია (Boolean Indexing)

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები (Superstore-ის ქვესიმრავლე):**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "Order ID":  [f"CA-2017-{1000+i}" for i in range(12)],
>     "Region":    ["West","East","Central","West","South","East","West","Central","South","East","West","Central"],
>     "Category":  ["Furniture","Technology","Office Supplies","Technology","Furniture",
>                   "Office Supplies","Technology","Furniture","Office Supplies","Technology","Furniture","Office Supplies"],
>     "Segment":   ["Consumer","Corporate","Consumer","Home Office","Consumer","Corporate",
>                   "Consumer","Consumer","Corporate","Home Office","Consumer","Corporate"],
>     "Sales":     [261.9, 731.9, 14.6, 957.6, 1706.2, 22.4, 503.1, 155.0, 9.9, 1199.0, 88.5, 340.2],
>     "Quantity":  [2, 3, 2, 5, 9, 1, 4, 3, 1, 6, 2, 5],
>     "Discount":  [0.0, 0.0, 0.2, 0.0, 0.45, 0.2, 0.0, 0.1, 0.8, 0.0, 0.0, 0.2],
>     "Profit":    [41.9, 219.6, 5.1, 383.0, -383.0, 2.1, 125.8, 18.0, -12.4, 299.0, 20.1, 40.8],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
აჩვენე ყველა შეკვეთა, სადაც `Sales > 500`.

### ამოცანა 2
აჩვენე ყველა შეკვეთა რეგიონიდან `"West"`.

### ამოცანა 3
აჩვენე ზარალიანი შეკვეთები (`Profit < 0`).

### ამოცანა 4
დათვალე, რამდენი შეკვეთაა `"Technology"` კატეგორიაში. (მინიშნება: `len(...)` ან `.shape[0]`.)

### ამოცანა 5
აჩვენე შეკვეთები ფასდაკლების გარეშე (`Discount == 0`).

---

## 🟡 საშუალო

### ამოცანა 6
აჩვენე შეკვეთები, სადაც `Sales > 300` **და** `Profit > 0`.

### ამოცანა 7
აჩვენე შეკვეთები რეგიონიდან `"West"` **ან** `"East"` (გამოიყენე `|`).

### ამოცანა 8
იგივე, რაც ამოცანა 7, მაგრამ `isin`-ით.

### ამოცანა 9
აჩვენე შეკვეთები, სადაც `Sales` არის 100-დან 1000-მდე (`between`).

### ამოცანა 10
აჩვენე ყველა შეკვეთა, რომელიც **არ** არის `"Consumer"` სეგმენტი (`~` ან `!=`).

### ამოცანა 11
`query()`-ით აჩვენე შეკვეთები, სადაც `Discount > 0` **და** `Profit < 0`.

---

## 🔴 რთული

### ამოცანა 12
იპოვე შეკვეთები, რომლებიც "საეჭვოა": `Discount >= 0.2` **და** `Profit < 50`. რამდენია?

### ამოცანა 13
აჩვენე `"Furniture"` ან `"Technology"` კატეგორიის შეკვეთები, სადაც `Sales > 200` — მხოლოდ `Order ID`, `Category`, `Sales` სვეტები.

### ამოცანა 14
გამოთვალე: როგორია საშუალო `Profit` ფასდაკლებიან შეკვეთებზე (`Discount > 0`) vs ფასდაკლების გარეშე (`Discount == 0`)? რას ასკვნი?

### ამოცანა 15
`query()`-ით და გარე ცვლადით (`@`): მომხმარებელმა მიუთითა `min_sales = 500`; აჩვენე ყველა შეკვეთა ამ ზღვარზე მაღლა.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df[df["Sales"] > 500]        # CA-...1001, 1003, 1004, 1006, 1009 (731.9, 957.6, 1706.2, 503.1, 1199.0)
```

### ამოცანა 2
```python
df[df["Region"] == "West"]   # 4 შეკვეთა
```

### ამოცანა 3
```python
df[df["Profit"] < 0]         # 2 შეკვეთა (-383.0, -12.4)
```

### ამოცანა 4
```python
len(df[df["Category"] == "Technology"])   # 4
```

### ამოცანა 5
```python
df[df["Discount"] == 0]      # 6 შეკვეთა (Discount 0.0)
```

### ამოცანა 6
```python
df[(df["Sales"] > 300) & (df["Profit"] > 0)]
# 731.9/219.6, 957.6/383.0, 503.1/125.8, 1199.0/299.0, 340.2/40.8
```

### ამოცანა 7
```python
df[(df["Region"] == "West") | (df["Region"] == "East")]   # 4 + 3 = 7
```

### ამოცანა 8
```python
df[df["Region"].isin(["West", "East"])]   # იგივე 7
```

### ამოცანა 9
```python
df[df["Sales"].between(100, 1000)]
# 261.9, 731.9, 957.6, 503.1, 155.0, 340.2
```

### ამოცანა 10
```python
df[~(df["Segment"] == "Consumer")]        # ან df[df["Segment"] != "Consumer"]
```

### ამოცანა 11
```python
df.query("Discount > 0 and Profit < 0")   # CA-...1004 (0.45/-383.0), 1008 (0.8/-12.4)
```

### ამოცანა 12
```python
suspicious = df[(df["Discount"] >= 0.2) & (df["Profit"] < 50)]
print(len(suspicious))
# Discount>=0.2: indices 2(0.2),4(0.45),5(0.2),8(0.8),11(0.2)
# მათგან Profit<50: 2(5.1), 4(-383.0), 5(2.1), 8(-12.4), 11(40.8) → 5 შეკვეთა
```

### ამოცანა 13
```python
df[df["Category"].isin(["Furniture","Technology"]) & (df["Sales"] > 200)][
    ["Order ID", "Category", "Sales"]
]
# Furniture/Tech & Sales>200: 261.9, 731.9, 957.6, 1706.2, 503.1, 1199.0
```

### ამოცანა 14
```python
with_disc = df[df["Discount"] > 0]["Profit"].mean()
no_disc   = df[df["Discount"] == 0]["Profit"].mean()
print(f"ფასდაკლებით: {with_disc:.1f}, გარეშე: {no_disc:.1f}")
# ფასდაკლებიან შეკვეთებს საშუალოდ ბევრად დაბალი (ან უარყოფითი) მოგება აქვთ —
# დიდი ფასდაკლება ხშირად ზარალს იწვევს.
```

### ამოცანა 15
```python
min_sales = 500
df.query("Sales > @min_sales")
```

</details>
