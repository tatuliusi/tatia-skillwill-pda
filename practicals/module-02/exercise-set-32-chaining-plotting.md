# სავარჯიშო ნაკრები 32 — Method Chaining და გრაფიკები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში; გრაფიკებისთვის: `import matplotlib.pyplot as plt`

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
ერთ ჯაჭვში: გაფილტრე `sales > 100`, შემდეგ დააჯგუფე `region`-ით და აიღე ჯამური `profit`.

### ამოცანა 2
ჯაჭვში: `groupby("category")["sales"].sum().sort_values()`.

### ამოცანა 3
ააგე სვეტური (bar) გრაფიკი: ჯამური `sales` თითო `region`-ში.

### ამოცანა 4
ააგე ჰისტოგრამა `sales` სვეტისა (`kind="hist"`).

---

## 🟡 საშუალო

### ამოცანა 5
მრავალხაზიანი ჯაჭვი (ფრჩხილებში): `query("sales > 100")` → `groupby("region")` → `agg(total=("sales","sum"), avg=("profit","mean"))` → `sort_values("total", ascending=False)` → `reset_index()`.

### ამოცანა 6
ააგე scatter: `x="sales"`, `y="profit"`. რა კავშირი ჩანს?

### ამოცანა 7
ჯაჭვში ააგე გრაფიკი: `groupby("category")["sales"].sum().sort_values().plot(kind="barh")`.

### ამოცანა 8
ააგე box plot `sales`-ისა — სად არის outlier?

---

## 🔴 რთული

### ამოცანა 9
ჯაჭვში: იპოვე ტოპ-3 რეგიონი ჯამური მოგებით და ააგე მათზე bar გრაფიკი.

### ამოცანა 10
ჯაჭვში გამოთვალე საშუალო `profit` თითო `category`-ზე, გაფილტრე მხოლოდ დადებითი საშუალო, დაალაგე კლებადობით.

### ამოცანა 11
`value_counts` + `plot`: ააგე გრაფიკი, რამდენი შეკვეთაა თითო რეგიონში.

### ამოცანა 12
მინი-დეშბორდი: ერთ უჯრაში ააგე 2 გრაფიკი — (ა) ჯამური sales რეგიონებზე (bar), (ბ) sales-ის განაწილება (hist). (მინიშნება: `plt.subplots(1, 2)` ან ცალ-ცალკე.) დაურთე 2 დაკვირვება.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
(df[df["sales"] > 100]
 .groupby("region")["profit"]
 .sum())
```

### ამოცანა 2
```python
df.groupby("category")["sales"].sum().sort_values()
```

### ამოცანა 3
```python
import matplotlib.pyplot as plt
df.groupby("region")["sales"].sum().plot(kind="bar", title="გაყიდვა რეგიონის მიხედვით")
plt.show()
```

### ამოცანა 4
```python
df["sales"].plot(kind="hist", bins=8, title="გაყიდვების განაწილება")
plt.show()
```

### ამოცანა 5
```python
report = (
    df.query("sales > 100")
      .groupby("region")
      .agg(total=("sales", "sum"), avg=("profit", "mean"))
      .sort_values("total", ascending=False)
      .reset_index()
)
print(report)
```

### ამოცანა 6
```python
df.plot(kind="scatter", x="sales", y="profit", title="გაყიდვა vs მოგება")
plt.show()
# ზოგადად მაღალი sales → მაღალი profit, მაგრამ ფასდაკლებიანი outlier (1706/-383) არღვევს კავშირს.
```

### ამოცანა 7
```python
(df.groupby("category")["sales"].sum()
   .sort_values()
   .plot(kind="barh", title="გაყიდვა კატეგორიით"))
plt.show()
```

### ამოცანა 8
```python
df["sales"].plot(kind="box")
plt.show()
# outlier — 1706.2 (South, Furniture), ბევრად მაღლა დანარჩენებზე.
```

### ამოცანა 9
```python
top3 = df.groupby("region")["profit"].sum().sort_values(ascending=False).head(3)
top3.plot(kind="bar", title="ტოპ-3 რეგიონი მოგებით")
plt.show()
```

### ამოცანა 10
```python
(df.groupby("category")["profit"].mean()
   .loc[lambda s: s > 0]
   .sort_values(ascending=False))
# Technology დადებითია; Furniture/Office საშუალო უარყოფითი/დაბალია
```

### ამოცანა 11
```python
df["region"].value_counts().plot(kind="bar", title="შეკვეთები რეგიონის მიხედვით")
plt.show()
```

### ამოცანა 12
```python
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
df.groupby("region")["sales"].sum().plot(kind="bar", ax=axes[0], title="Sales რეგიონებზე")
df["sales"].plot(kind="hist", bins=8, ax=axes[1], title="Sales განაწილება")
plt.tight_layout()
plt.show()
# დაკვირვება 1: East/West ლიდერობენ ჯამური გაყიდვით.
# დაკვირვება 2: გაყიდვების უმეტესობა დაბალია, რამდენიმე დიდი outlier-ით.
```

</details>
