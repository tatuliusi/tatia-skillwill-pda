# სავარჯიშო ნაკრები 36 — შერეული გამეორება (მოდული 2)

## ინსტრუქცია
- ეს **შერეული** ნაკრებია — ფარავს მოდულ 2-ის ყველა თემას
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იდეალურია შეფასებამდე თვითშემოწმებისთვის

> **ნიმუში მონაცემები:**
> ```python
> import pandas as pd
> import numpy as np
>
> df = pd.DataFrame({
>     "id":       range(1, 11),
>     "region":   ["West","East","West","Central","East","West","Central","East","West","Central"],
>     "category": ["A","B","A","B","A","B","A","B","A","B"],
>     "sales":    [100, 250, np.nan, 400, 150, 300, 50, 500, 200, np.nan],
>     "profit":   [20, 60, 5, -40, 30, 70, 10, 120, 45, 25],
>     "date":     pd.to_datetime(["2017-03-01","2017-05-15","2017-08-20","2017-11-10","2018-01-05",
>                                 "2018-03-22","2018-05-30","2018-08-12","2018-10-01","2018-12-20"]),
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
რამდენი ხარვეზია `sales`-ში? შეავსე მედიანით.

### ამოცანა 2
შექმენი `margin = profit / sales * 100`.

### ამოცანა 3
აჩვენე შეკვეთები `sales > 200`.

### ამოცანა 4
საშუალო `sales` თითო `region`-ში.

---

## 🟡 საშუალო

### ამოცანა 5
აჩვენე `"West"` ან `"East"` რეგიონის შეკვეთები `profit > 0`-ით (`&`, `isin`).

### ამოცანა 6
`groupby` + `agg`: ჯამური `sales`, საშუალო `profit`, რაოდენობა თითო `region`-ზე.

### ამოცანა 7
შექმენი `year`, გამოთვალე ჯამური `sales` წლების მიხედვით.

### ამოცანა 8
`pivot_table`: `index="region"`, `columns="category"`, `values="sales"`, `aggfunc="sum"`, `fill_value=0`.

---

## 🔴 რთული

### ამოცანა 9
`transform`-ით: დაამატე `region_avg_sales` და აჩვენე შეკვეთები, რომლებიც თავისი რეგიონის საშუალოზე მაღლაა.

### ამოცანა 10
method chain: გაფილტრე `sales > 100` → `groupby("category")` → `agg(total=("sales","sum"), avg_margin=("margin","mean"))` → `sort_values("total", ascending=False)`.

### ამოცანა 11
იპოვე ზარალიანი შეკვეთა(ები) (`profit < 0`) და ახსენი, რატომ შეიძლება მოხდა (მარჟა/sales).

### ამოცანა 12
სრული მინი-ანალიზი ერთ უჯრაში: გაწმინდე (`sales` მედიანა) → `margin` → ტოპ რეგიონი ჯამური sales-ით → ტოპ კატეგორია საშუალო margin-ით → ააგე bar გრაფიკი region sales-ზე.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
print(df["sales"].isna().sum())     # 2 (id 3 და 10)
df["sales"] = df["sales"].fillna(df["sales"].median())
```

### ამოცანა 2
```python
df["margin"] = df["profit"] / df["sales"] * 100
```

### ამოცანა 3
```python
df[df["sales"] > 200]
```

### ამოცანა 4
```python
df.groupby("region")["sales"].mean()
```

### ამოცანა 5
```python
df[df["region"].isin(["West","East"]) & (df["profit"] > 0)]
```

### ამოცანა 6
```python
df.groupby("region").agg(
    total=("sales","sum"), avg_profit=("profit","mean"), orders=("sales","count")
)
```

### ამოცანა 7
```python
df["year"] = df["date"].dt.year
df.groupby("year")["sales"].sum()
```

### ამოცანა 8
```python
df.pivot_table(index="region", columns="category", values="sales",
               aggfunc="sum", fill_value=0)
```

### ამოცანა 9
```python
df["region_avg_sales"] = df.groupby("region")["sales"].transform("mean")
df[df["sales"] > df["region_avg_sales"]]
```

### ამოცანა 10
```python
(df[df["sales"] > 100]
 .groupby("category")
 .agg(total=("sales","sum"), avg_margin=("margin","mean"))
 .sort_values("total", ascending=False))
```

### ამოცანა 11
```python
df[df["profit"] < 0]
# id 4 (profit -40) — margin უარყოფითია; ხარჯი/ფასდაკლება აღემატება შემოსავალს.
```

### ამოცანა 12
```python
import matplotlib.pyplot as plt
df["sales"] = df["sales"].fillna(df["sales"].median())
df["margin"] = df["profit"] / df["sales"] * 100
top_region = df.groupby("region")["sales"].sum().idxmax()
top_category = df.groupby("category")["margin"].mean().idxmax()
print(top_region, top_category)
df.groupby("region")["sales"].sum().plot(kind="bar"); plt.show()
```

</details>
