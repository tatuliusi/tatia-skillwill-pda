# სავარჯიშო ნაკრები 31 — Concat და Pivot Tables

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები:**
> ```python
> import pandas as pd
>
> jan = pd.DataFrame({"product": ["A","B","C"], "sales": [100, 200, 150]})
> feb = pd.DataFrame({"product": ["A","C","D"], "sales": [120, 180, 90]})
> mar = pd.DataFrame({"product": ["B","C","D"], "sales": [210, 160, 110]})
>
> sales = pd.DataFrame({
>     "region":   ["West","East","West","East","West","East","Central","Central"],
>     "category": ["Furniture","Furniture","Technology","Technology","Office","Office","Furniture","Technology"],
>     "amount":   [100, 200, 300, 400, 50, 150, 120, 260],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
`concat`-ით დააწყვე `jan`, `feb`, `mar` ვერტიკალურად, `ignore_index=True`.

### ამოცანა 2
შედეგის `shape` — რამდენი მწკრივია?

### ამოცანა 3
`sales`-ზე შექმენი pivot: `index="region"`, `columns="category"`, `values="amount"`, `aggfunc="sum"`.

### ამოცანა 4
იგივე pivot, მაგრამ `aggfunc="mean"`.

---

## 🟡 საშუალო

### ამოცანა 5
გაერთიანებულ (concat) მონაცემზე გამოთვალე ჯამური `sales` თითო `product`-ზე.

### ამოცანა 6
`concat`-ს დაუმატე `keys=["jan","feb","mar"]` — რას ცვლის ინდექსში?

### ამოცანა 7
pivot `margins=True`-თ — რას ამატებს ("All" სტრიქონი/სვეტი)?

### ამოცანა 8
pivot `fill_value=0`-ით — რა ხდება ცარიელ (NaN) უჯრებს?

### ამოცანა 9
შეადარე: `sales.groupby(["region","category"])["amount"].sum().unstack()` და იგივე `pivot_table`. იგივე შედეგია?

---

## 🔴 რთული

### ამოცანა 10
შექმენი "wide" ცხრილი და `melt`-ით გადააქციე "long"-ად:
```python
wide = pd.DataFrame({"region":["West","East"], "2017":[1000,1200], "2018":[1500,1300]})
```

### ამოცანა 11
pivot `aggfunc=["sum","count"]`-ით — რამდენიმე აგრეგაცია ერთდროულად.

### ამოცანა 12
concat-ის შემდეგ, რომელ `product`-ს აქვს ყველაზე მაღალი ჯამური გაყიდვა სამ თვეში?

### ამოცანა 13
pivot: `index="category"`, `columns="region"`, `values="amount"`, `aggfunc="sum"`, `margins=True`. რომელი კატეგორია-რეგიონის კომბინაცია ლიდერობს?

### ამოცანა 14
`melt`-ის შემდეგ (ამოცანა 10), გამოთვალე ჯამური `sales` თითო `year`-ზე.

### ამოცანა 15
მინი-ანალიზი: concat სამი თვის მონაცემზე → pivot არ გამოდგება (არ არის month სვეტი), ამიტომ ჯერ დაამატე `month` სვეტი concat-ისას (`keys` ან ხელით), მერე pivot `index="product"`, `columns="month"`, `values="sales"`. რა ხედავ პროდუქტების ტრენდში?

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
all_q = pd.concat([jan, feb, mar], ignore_index=True)
```

### ამოცანა 2
```python
all_q.shape        # (9, 2) — 3+3+3
```

### ამოცანა 3
```python
sales.pivot_table(index="region", columns="category", values="amount", aggfunc="sum")
```

### ამოცანა 4
```python
sales.pivot_table(index="region", columns="category", values="amount", aggfunc="mean")
```

### ამოცანა 5
```python
all_q = pd.concat([jan, feb, mar], ignore_index=True)
all_q.groupby("product")["sales"].sum()
# A: 220, B: 410, C: 490, D: 200
```

### ამოცანა 6
```python
pd.concat([jan, feb, mar], keys=["jan","feb","mar"])
# ქმნის MultiIndex-ს: გარე დონე = თვის label, შიდა = თავდაპირველი ინდექსი
```

### ამოცანა 7
```python
sales.pivot_table(index="region", columns="category", values="amount",
                  aggfunc="sum", margins=True)
# ამატებს "All" სტრიქონს (სვეტების ჯამი) და "All" სვეტს (სტრიქონების ჯამი)
```

### ამოცანა 8
```python
sales.pivot_table(index="region", columns="category", values="amount",
                  aggfunc="sum", fill_value=0)
# ცარიელი (კომბინაცია არ არსებობს) → 0 NaN-ის ნაცვლად
```

### ამოცანა 9
```python
a = sales.groupby(["region","category"])["amount"].sum().unstack()
b = sales.pivot_table(index="region", columns="category", values="amount", aggfunc="sum")
# დიახ — იგივე შედეგი. pivot_table უფრო მკაფიოა ჯვარედინი ცხრილისთვის.
```

### ამოცანა 10
```python
wide = pd.DataFrame({"region":["West","East"], "2017":[1000,1200], "2018":[1500,1300]})
long = wide.melt(id_vars="region", var_name="year", value_name="sales")
```

### ამოცანა 11
```python
sales.pivot_table(index="region", values="amount", aggfunc=["sum","count"])
```

### ამოცანა 12
```python
all_q = pd.concat([jan, feb, mar], ignore_index=True)
all_q.groupby("product")["sales"].sum().idxmax()
# C (490) — ყველაზე მაღალი ჯამური
```

### ამოცანა 13
```python
sales.pivot_table(index="category", columns="region", values="amount",
                  aggfunc="sum", margins=True)
# Technology/East = 400 — ყველაზე მაღალი ერთეული კომბინაცია
```

### ამოცანა 14
```python
long.groupby("year")["sales"].sum()
# 2017: 2200, 2018: 2800
```

### ამოცანა 15
```python
jan["month"] = "jan"; feb["month"] = "feb"; mar["month"] = "mar"
all_q = pd.concat([jan, feb, mar], ignore_index=True)
trend = all_q.pivot_table(index="product", columns="month", values="sales", fill_value=0)
print(trend)
# ხედავ, რომელი პროდუქტი იზრდება/იკლებს თვეების მიხედვით (NaN/0 = არ გაიყიდა იმ თვეს)
```

</details>
