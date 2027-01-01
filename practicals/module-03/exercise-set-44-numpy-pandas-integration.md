# სავარჯიშო ნაკრები 44 — numpy + pandas ინტეგრაცია

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- `import numpy as np` და `import pandas as pd`

> **ნიმუში მონაცემები:**
> ```python
> import numpy as np
> import pandas as pd
>
> df = pd.DataFrame({
>     "product": ["A", "B", "C", "D", "E", "F"],
>     "price":   [100, 250, 80, 300, 150, 220],
>     "qty":     [5, 2, 10, 1, 4, 3],
>     "score":   [88, 45, 72, 95, 60, 30],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
გადაიყვანე `price` სვეტი numpy მასივად (`to_numpy`) და გამოთვალე მისი საშუალო numpy-თი.

### ამოცანა 2
შექმენი სვეტი `total` = `price * qty` (ვექტორიზებული).

### ამოცანა 3
შექმენი სვეტი `log_price` = `np.log(price)`.

### ამოცანა 4
გამოთვალე `score`-ის std `np.std`-ით პირდაპირ სვეტზე.

### ამოცანა 5
`np.where`-ით შექმენი სვეტი `pass` = "ჩააბარა" თუ `score >= 60`, სხვაგვარად "ვერ".

---

## 🟡 საშუალო

### ამოცანა 6
შექმენი z-ქულის სვეტი `z_score` სვეტისთვის `score`: `(score - mean) / std`.

### ამოცანა 7
`np.where`-ით შექმენი `price_tag` = "ძვირი" თუ `price > 200`, სხვაგვარად "იაფი". დათვალე თითო.

### ამოცანა 8
ჩადგმული `np.where`-ით შექმენი `grade`: ≥90→"A", ≥75→"B", ≥60→"C", სხვა→"F".

### ამოცანა 9
იგივე `grade` სვეტი გააკეთე `np.select`-ით. შეადარე შედეგები — ერთნაირია?

### ამოცანა 10
გამოთვალე `total` სვეტის ჯამი და იპოვე პროდუქტი ყველაზე დიდი `total`-ით (`idxmax` ან `argmax`).

---

## 🔴 რთული

### ამოცანა 11
`np.select`-ით შექმენი `segment`: `total >= 500`→"პრემიუმ", `total >= 200`→"სტანდარტ", სხვა→"ბაზისი". დათვალე თითო სეგმენტი.

### ამოცანა 12
გამოთვალე კორელაცია `price`-სა და `score`-ს შორის (numpy-თi სვეტებზე). ძლიერია?

### ამოცანა 13
შექმენი `discounted` სვეტი: 10% ფასდაკლება პროდუქტებზე სადაც `qty >= 5`, სხვაგვარად ფასი უცვლელი. გამოიყენე `np.where`.

### ამოცანა 14
შეადარე სამი გზა `total`-ის გამოსათვლელად: ციკლი, `apply`, ვექტორიზაცია. აჩვენე, რომ სამივე იგივე შედეგს იძლევა (`np.array_equal` ან `.equals`).

### ამოცანა 15
დაამატე ფიჩერი `value_score` = `score / price * 100` (ქულა ერთ ლარზე), შემდეგ დაახარისხე კლებადობით და აჩვენე top-3 პროდუქტი.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
arr = df["price"].to_numpy()
np.mean(arr)    # 183.33
```

### ამოცანა 2
```python
df["total"] = df["price"] * df["qty"]
# [500, 500, 800, 300, 600, 660]
```

### ამოცანა 3
```python
df["log_price"] = np.log(df["price"])
```

### ამოცანა 4
```python
np.std(df["score"])    # ≈ 22.83
```

### ამოცანა 5
```python
df["pass"] = np.where(df["score"] >= 60, "ჩააბარა", "ვერ")
# [ჩააბარა, ვერ, ჩააბარა, ჩააბარა, ჩააბარა, ვერ]
```

### ამოცანა 6
```python
df["z_score"] = (df["score"] - df["score"].mean()) / df["score"].std()
```

### ამოცანა 7
```python
df["price_tag"] = np.where(df["price"] > 200, "ძვირი", "იაფი")
df["price_tag"].value_counts()
# იაფი: 3  (100, 80, 150) | ძვირი: 3  (250, 300, 220)
```

### ამოცანა 8
```python
df["grade"] = np.where(df["score"] >= 90, "A",
              np.where(df["score"] >= 75, "B",
              np.where(df["score"] >= 60, "C", "F")))
# [B, F, C, A, C, F]
```

### ამოცანა 9
```python
conditions = [df["score"] >= 90, df["score"] >= 75, df["score"] >= 60]
choices    = ["A", "B", "C"]
df["grade2"] = np.select(conditions, choices, default="F")
(df["grade"] == df["grade2"]).all()    # True — იგივე შედეგი
```

### ამოცანა 10
```python
df["total"].sum()                 # 3360
df.loc[df["total"].idxmax(), "product"]    # 'C'  (total = 800)
```

### ამოცანა 11
```python
conditions = [df["total"] >= 500, df["total"] >= 200]
choices    = ["პრემიუმ", "სტანდარტ"]
df["segment"] = np.select(conditions, choices, default="ბაზისი")
df["segment"].value_counts()
# პრემიუმ: 5  (500,500,800,600,660) | სტანდარტ: 1  (300) | ბაზისი: 0
```

### ამოცანა 12
```python
np.corrcoef(df["price"], df["score"])[0, 1]    # ≈ -0.146 — სუსტი უარყოფითი (თითქმის კავშირი არ არის)
```

### ამოცანა 13
```python
df["discounted"] = np.where(df["qty"] >= 5, df["price"] * 0.9, df["price"])
# [90.0, 250, 72.0, 300, 150, 220]  (A და C მიიღეს ფასდაკლება)
```

### ამოცანა 14
```python
loop = np.array([p * q for p, q in zip(df["price"], df["qty"])])
appl = df.apply(lambda r: r["price"] * r["qty"], axis=1).to_numpy()
vect = (df["price"] * df["qty"]).to_numpy()
np.array_equal(loop, appl) and np.array_equal(appl, vect)    # True
```
სამივე ერთ პასუხს იძლევა; ვექტორიზებული ყველაზე სწრაფია.

### ამოცანა 15
```python
df["value_score"] = df["score"] / df["price"] * 100
df.sort_values("value_score", ascending=False)[["product", "value_score"]].head(3)
#   product  value_score
# C   C       90.00   (72/80*100)
# A   A       88.00   (88/100*100)
# E   E       40.00   (60/150*100)
```

</details>
