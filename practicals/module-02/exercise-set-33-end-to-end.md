# სავარჯიშო ნაკრები 33 — ბოლომდე ანალიზი (End-to-End)

## ინსტრუქცია
- ეს არის **8 მინი-ანალიზი**, რომლებიც აერთიანებს კვირა 6–9-ის ყველა უნარს
- თითო ამოცანა = პატარა "საქმე": კითხვა → კოდი → პასუხი + ინტერპრეტაცია
- იმუშავეთ Jupyter Notebook-ში; ყოველ ანალიზს დაურთეთ 1–2 წინადადება დასკვნა

> **ნიმუში მონაცემები (ორი ცხრილი):**
> ```python
> import pandas as pd
> import numpy as np
>
> orders = pd.DataFrame({
>     "order_id":    range(1, 13),
>     "customer_id": [101,102,103,101,104,102,105,103,101,104,102,105],
>     "order_date":  pd.to_datetime([
>         "2017-01-05","2017-02-11","2017-03-20","2017-05-01","2017-06-15",
>         "2017-08-10","2017-09-22","2017-11-30","2018-01-10","2018-03-05",
>         "2018-05-18","2018-07-24"]),
>     "category":    ["Furniture","Technology","Office","Technology","Furniture",
>                     "Office","Technology","Furniture","Office","Technology","Furniture","Office"],
>     "sales":       [261.9, 731.9, 14.6, 957.6, 1706.2, 22.4, 503.1, 155.0, 9.9, 1199.0, 88.5, 340.2],
>     "discount":    [0.0, 0.0, 0.2, 0.0, 0.45, 0.2, 0.0, 0.1, 0.8, 0.0, 0.0, 0.2],
>     "profit":      [41.9, 219.6, 5.1, 383.0, -383.0, 2.1, 125.8, 18.0, -12.4, 299.0, 20.1, 40.8],
> })
> customers = pd.DataFrame({
>     "customer_id": [101,102,103,104,105],
>     "name":        ["ანა","გიორგი","ნინო","ლუკა","თამარ"],
>     "city":        ["თბილისი","ბათუმი","თბილისი","ქუთაისი","ბათუმი"],
>     "segment":     ["Consumer","Corporate","Consumer","Home Office","Corporate"],
> })
> ```

---

## ანალიზი 1 — ვინ არის ტოპ მომხმარებელი?
გააერთიანე `orders` და `customers`, იპოვე ტოპ-3 მომხმარებელი ჯამური `sales`-ით.

## ანალიზი 2 — რომელი ქალაქი ყიდის ყველაზე მეტს?
ჯამური `sales` თითო `city`-ში (merge-ის შემდეგ). დაალაგე კლებადობით.

## ანალიზი 3 — მომგებიანობა კატეგორიების მიხედვით
თითო `category`-ზე: ჯამური `sales`, ჯამური `profit`, საშუალო `profit` მარჟა (`profit/sales*100`).

## ანალიზი 4 — ფასდაკლების გავლენა
შეადარე საშუალო `profit` ფასდაკლებიან (`discount > 0`) და უფასდაკლებო შეკვეთებზე. დასკვნა?

## ანალიზი 5 — დროითი ტრენდი
შექმენი `year` სვეტი და გამოთვალე ჯამური `sales` წლების მიხედვით. გაიზარდა თუ შემცირდა?

## ანალიზი 6 — სეგმენტის ანალიზი
merge-ის შემდეგ, `pivot_table`: `index="segment"`, `columns="category"`, `values="sales"`, `aggfunc="sum"`, `margins=True`.

## ანალიზი 7 — ზარალიანი შეკვეთები
იპოვე ყველა ზარალიანი შეკვეთა (`profit < 0`), დაურთე მომხმარებლის სახელი და ქალაქი. რა აქვთ საერთო?

## ანალიზი 8 — სრული "მილსადენი"
ერთ method chain-ში: merge → `query("sales > 100")` → `groupby("segment")` → `agg(total_sales, avg_profit, orders)` → `sort_values`. დაურთე 2 დასკვნა.

---

<details>
<summary>პასუხები (ჩონჩხი)</summary>

### ანალიზი 1
```python
full = orders.merge(customers, on="customer_id")
full.groupby("name")["sales"].sum().sort_values(ascending=False).head(3)
# ანა (101): 261.9+957.6+9.9 = 1229.4
# ლუკა (104): 1706.2+1199.0 = 2905.2  ← ტოპი
# გიორგი (102): 731.9+22.4+88.5 = 842.8
# თამარ (105): 503.1+340.2 = 843.3
# → ლუკა, ანა, თამარ (ან გიორგი — ახლოსაა)
```

### ანალიზი 2
```python
full.groupby("city")["sales"].sum().sort_values(ascending=False)
# თბილისი (ანა+ნინო), ბათუმი (გიორგი+თამარ), ქუთაისი (ლუკა)
```

### ანალიზი 3
```python
by_cat = orders.groupby("category").agg(
    total_sales=("sales", "sum"),
    total_profit=("profit", "sum"),
)
by_cat["margin_pct"] = by_cat["total_profit"] / by_cat["total_sales"] * 100
print(by_cat)
```

### ანალიზი 4
```python
orders.groupby(orders["discount"] > 0)["profit"].mean()
# discount>0 → დაბალი/უარყოფითი საშუალო; discount==0 → მაღალი
# დასკვნა: ფასდაკლება მოგებას ამცირებს.
```

### ანალიზი 5
```python
orders["year"] = orders["order_date"].dt.year
orders.groupby("year")["sales"].sum()
# 2017: 4352.7, 2018: 1637.6 (ამ ნიმუშში 2017 მეტი)
```

### ანალიზი 6
```python
full = orders.merge(customers, on="customer_id")
full.pivot_table(index="segment", columns="category", values="sales",
                 aggfunc="sum", margins=True)
```

### ანალიზი 7
```python
full = orders.merge(customers, on="customer_id")
loss = full[full["profit"] < 0][["order_id","name","city","discount","profit"]]
print(loss)
# order 5 (ლუკა, discount 0.45) და order 9 (ანა, discount 0.8)
# საერთო: მაღალი ფასდაკლება.
```

### ანალიზი 8
```python
summary = (
    orders.merge(customers, on="customer_id")
          .query("sales > 100")
          .groupby("segment")
          .agg(total_sales=("sales","sum"),
               avg_profit=("profit","mean"),
               orders=("order_id","count"))
          .sort_values("total_sales", ascending=False)
          .reset_index()
)
print(summary)
# დასკვნა 1: რომელ სეგმენტს აქვს ყველაზე მაღალი ჯამური გაყიდვა.
# დასკვნა 2: მაღალი გაყიდვა ≠ მაღალი საშუალო მოგება (ფასდაკლების გამო).
```

> შენიშვნა: ზუსტი რიცხვები თვითონ გაუშვი და დაადასტურე — ანალიზი არის კოდი + ინტერპრეტაცია.

</details>
