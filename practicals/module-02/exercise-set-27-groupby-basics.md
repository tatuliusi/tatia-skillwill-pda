# სავარჯიშო ნაკრები 27 — GroupBy საფუძვლები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები:**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "region":   ["West","East","Central","West","South","East","West","Central","South","East"],
>     "category": ["Furniture","Technology","Office","Technology","Furniture",
>                  "Office","Technology","Furniture","Office","Technology"],
>     "segment":  ["Consumer","Corporate","Consumer","Home Office","Consumer",
>                  "Corporate","Consumer","Consumer","Corporate","Home Office"],
>     "sales":    [261.9, 731.9, 14.6, 957.6, 1706.2, 22.4, 503.1, 155.0, 9.9, 1199.0],
>     "profit":   [41.9, 219.6, 5.1, 383.0, -383.0, 2.1, 125.8, 18.0, -12.4, 299.0],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
საშუალო `sales` თითო `region`-ში.

### ამოცანა 2
ჯამური `profit` თითო `category`-ში.

### ამოცანა 3
რამდენი შეკვეთაა თითო `region`-ში (`size`).

### ამოცანა 4
მაქსიმალური `sales` თითო `category`-ში.

### ამოცანა 5
საშუალო `profit` თითო `segment`-ში.

---

## 🟡 საშუალო

### ამოცანა 6
საშუალო `sales` **და** `profit` თითო `region`-ში (ორი სვეტი ერთად).

### ამოცანა 7
ჯამური `sales` თითო `region`-ში, დალაგებული კლებადობით. რომელი რეგიონი ლიდერობს?

### ამოცანა 8
საშუალო `sales` `region`-ისა **და** `category`-ის კომბინაციით.

### ამოცანა 9
ამოცანა 8-ის შედეგი გადააქციე ბრტყელ ცხრილად (`reset_index`).

### ამოცანა 10
რამდენი უნიკალური `category` არის თითო `region`-ში? (მინიშნება: `groupby("region")["category"].nunique()`.)

### ამოცანა 11
სად არის ყველაზე მაღალი საშუალო მოგება — `region` თუ `segment` მიხედვით? (გამოთვალე ორივე, შეადარე.)

---

## 🔴 რთული

### ამოცანა 12
იპოვე, რომელ `category`-ს აქვს ყველაზე მაღალი **საშუალო** მოგება (`idxmax`).

### ამოცანა 13
თითო `region`-ისთვის იპოვე როგორც ჯამური გაყიდვა, ასევე რამდენი შეკვეთაა ზარალიანი (`profit < 0`). (მინიშნება: ჯერ შექმენი bool სვეტი, მერე `groupby`.)

### ამოცანა 14
გამოთვალე თითო `category`-ის წილი ჯამურ გაყიდვაში (% total sales).

### ამოცანა 15
მინი-ანალიზი: დაწერე კოდი, რომელიც ბეჭდავს ტოპ რეგიონს გაყიდვით, ტოპ კატეგორიას მოგებით და საშუალო შეკვეთის ზომას (`sales.mean()`). დაურთე 2 დაკვირვება.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df.groupby("region")["sales"].mean()
```

### ამოცანა 2
```python
df.groupby("category")["profit"].sum()
```

### ამოცანა 3
```python
df.groupby("region").size()
# West 3, East 3, Central 2, South 2
```

### ამოცანა 4
```python
df.groupby("category")["sales"].max()
```

### ამოცანა 5
```python
df.groupby("segment")["profit"].mean()
```

### ამოცანა 6
```python
df.groupby("region")[["sales", "profit"]].mean()
```

### ამოცანა 7
```python
df.groupby("region")["sales"].sum().sort_values(ascending=False)
# West = 1722.6, East = 1953.3, South = 1716.1, Central = 169.6 → East ლიდერობს
```

### ამოცანა 8
```python
df.groupby(["region", "category"])["sales"].mean()
```

### ამოცანა 9
```python
df.groupby(["region", "category"])["sales"].mean().reset_index()
```

### ამოცანა 10
```python
df.groupby("region")["category"].nunique()
```

### ამოცანა 11
```python
by_region  = df.groupby("region")["profit"].mean()
by_segment = df.groupby("segment")["profit"].mean()
print(by_region.max(), by_segment.max())
```

### ამოცანა 12
```python
df.groupby("category")["profit"].mean().idxmax()
# Technology (ყველაზე მაღალი საშუალო მოგება)
```

### ამოცანა 13
```python
df["is_loss"] = df["profit"] < 0
df.groupby("region").agg(
    total_sales=("sales", "sum"),
    loss_orders=("is_loss", "sum"),
)
```

### ამოცანა 14
```python
cat_sales = df.groupby("category")["sales"].sum()
pct = cat_sales / cat_sales.sum() * 100
print(pct)
```

### ამოცანა 15
```python
top_region   = df.groupby("region")["sales"].sum().idxmax()
top_category = df.groupby("category")["profit"].mean().idxmax()
avg_order    = df["sales"].mean()
print(f"ტოპ რეგიონი (გაყიდვა): {top_region}")
print(f"ტოპ კატეგორია (მოგება): {top_category}")
print(f"საშუალო შეკვეთა: {avg_order:.1f}")
# დაკვირვება 1: East ყველაზე მეტს ყიდის.
# დაკვირვება 2: Technology ყველაზე მომგებიანია საშუალოდ.
```

</details>
