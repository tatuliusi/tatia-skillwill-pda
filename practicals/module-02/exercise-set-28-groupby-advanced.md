# სავარჯიშო ნაკრები 28 — GroupBy გაფართოებული (`agg`, `transform`, `filter`)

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
>     "sales":    [261.9, 731.9, 14.6, 957.6, 1706.2, 22.4, 503.1, 155.0, 9.9, 1199.0],
>     "profit":   [41.9, 219.6, 5.1, 383.0, -383.0, 2.1, 125.8, 18.0, -12.4, 299.0],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
`agg`-ით გამოთვალე `sales`-ის `mean`, `sum` და `count` თითო `region`-ში.

### ამოცანა 2
`agg`-ით: `sales` → `sum`, `profit` → `mean` თითო `category`-ში.

### ამოცანა 3
`transform("mean")`-ით დაამატე სვეტი `region_avg_sales` (ჯგუფის საშუალო ყველა მწკრივზე).

### ამოცანა 4
`filter`-ით დატოვე მხოლოდ რეგიონები 3+ შეკვეთით.

---

## 🟡 საშუალო

### ამოცანა 5
Named aggregation-ით შექმენი ცხრილი თითო `region`-ზე: `total_sales`, `avg_profit`, `orders`.

### ამოცანა 6
`transform`-ით შექმენი სვეტი `vs_region_avg = sales - region_avg_sales` (რამდენად მეტია შეკვეთა ჯგუფის საშუალოზე).

### ამოცანა 7
`transform("sum")`-ით შექმენი სვეტი `pct_of_region` — თითო შეკვეთის წილი (%) რეგიონის ჯამში.

### ამოცანა 8
`filter`-ით დატოვე მხოლოდ კატეგორიები, სადაც საშუალო `sales > 400`.

---

## 🔴 რთული

### ამოცანა 9
თითო `region`-ზე `agg`-ით გამოთვალე: გაყიდვის `min`, `max`, `mean` და დიაპაზონი (max − min). (მინიშნება: named agg + ცალკე გამოთვლა range-ისთვის.)

### ამოცანა 10
`transform`-ით მონიშნე (`True`/`False`) ის შეკვეთები, რომლებიც თავისი რეგიონის საშუალოზე **მაღლაა** სვეტში `above_region_avg`.

### ამოცანა 11
`filter` + `agg`: ჯერ დატოვე რეგიონები 3+ შეკვეთით, შემდეგ ამ ქვესიმრავლეზე გამოთვალე საშუალო მოგება თითო რეგიონში.

### ამოცანა 12
შეადარე `agg` და `transform` ერთ მაგალითზე: (ა) `groupby("region")["sales"].mean()` — რამდენი მწკრივია შედეგში? (ბ) `groupby("region")["sales"].transform("mean")` — რამდენი? ახსენი განსხვავება.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df.groupby("region")["sales"].agg(["mean", "sum", "count"])
```

### ამოცანა 2
```python
df.groupby("category").agg({"sales": "sum", "profit": "mean"})
```

### ამოცანა 3
```python
df["region_avg_sales"] = df.groupby("region")["sales"].transform("mean")
```

### ამოცანა 4
```python
df.groupby("region").filter(lambda g: len(g) >= 3)
# რჩება West და East (3-3 შეკვეთა); Central და South (2-2) ქრება
```

### ამოცანა 5
```python
df.groupby("region").agg(
    total_sales=("sales", "sum"),
    avg_profit=("profit", "mean"),
    orders=("sales", "count"),
).reset_index()
```

### ამოცანა 6
```python
df["region_avg_sales"] = df.groupby("region")["sales"].transform("mean")
df["vs_region_avg"] = df["sales"] - df["region_avg_sales"]
```

### ამოცანა 7
```python
df["pct_of_region"] = (
    df["sales"] / df.groupby("region")["sales"].transform("sum") * 100
)
```

### ამოცანა 8
```python
df.groupby("category").filter(lambda g: g["sales"].mean() > 400)
# Technology-ის საშუალო ≈ 847.9 > 400 → რჩება;
# Furniture ≈ 707.7 > 400 → რჩება; Office ≈ 15.6 → ქრება
```

### ამოცანა 9
```python
res = df.groupby("region")["sales"].agg(["min", "max", "mean"])
res["range"] = res["max"] - res["min"]
print(res)
```

### ამოცანა 10
```python
df["above_region_avg"] = (
    df["sales"] > df.groupby("region")["sales"].transform("mean")
)
```

### ამოცანა 11
```python
big = df.groupby("region").filter(lambda g: len(g) >= 3)
big.groupby("region")["profit"].mean()
# მხოლოდ West და East (3+ შეკვეთა)
```

### ამოცანა 12
```python
a = df.groupby("region")["sales"].mean()        # 4 მწკრივი (ჯგუფზე 1) — agg ამცირებს
b = df.groupby("region")["sales"].transform("mean")  # 10 მწკრივი (იგივე ზომა) — ინარჩუნებს
print(len(a), len(b))      # 4, 10
# agg აბრუნებს ჯგუფზე ერთ მნიშვნელობას; transform აბრუნებს იგივე ფორმის Series-ს,
# სადაც თითო მწკრივს თავისი ჯგუფის მნიშვნელობა უწერია.
```

</details>
