# სავარჯიშო ნაკრები 30 — Merge & Join

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები (ecommerce — სამი ცხრილი):**
> ```python
> import pandas as pd
>
> orders = pd.DataFrame({
>     "order_id":    [1, 2, 3, 4, 5, 6],
>     "customer_id": [101, 102, 101, 103, 102, 105],
>     "product_id":  ["P1", "P2", "P3", "P1", "P2", "P4"],
>     "amount":      [250, 100, 400, 150, 300, 90],
> })
> customers = pd.DataFrame({
>     "customer_id": [101, 102, 103, 104],
>     "name":        ["ანა", "გიორგი", "ნინო", "დათო"],
>     "city":        ["თბილისი", "ბათუმი", "ქუთაისი", "თბილისი"],
> })
> products = pd.DataFrame({
>     "product_id": ["P1", "P2", "P3"],
>     "product":    ["სკამი", "ტელეფონი", "მაგიდა"],
>     "category":   ["Furniture", "Technology", "Furniture"],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1
გააერთიანე `orders` და `customers` `customer_id`-ით (`inner`).

### ამოცანა 2
შედეგში აჩვენე მხოლოდ `order_id`, `name`, `amount`.

### ამოცანა 3
გააერთიანე `orders` და `products` `product_id`-ით.

### ამოცანა 4
`inner` merge-ის შემდეგ, რამდენი მწკრივი დარჩა `orders`-ის 6-დან? რატომ?

---

## 🟡 საშუალო

### ამოცანა 5
`left` merge: `orders` + `customers`. რომელ შეკვეთას აქვს `name = NaN` და რატომ? (მინიშნება: customer_id 105.)

### ამოცანა 6
`right` merge: `orders` + `customers`. რომელი მომხმარებელი ჩნდება `amount = NaN`-ით? (მინიშნება: ვისაც შეკვეთა არ აქვს.)

### ამოცანა 7
`outer` merge `indicator=True`-თ. რამდენი მწკრივია `both`, რამდენი `left_only`/`right_only`?

### ამოცანა 8
სამი ცხრილის ჯაჭვი: `orders` → `customers` (`left`) → `products` (`left`). აჩვენე `order_id`, `name`, `product`, `amount`.

### ამოცანა 9
ჯაჭვის შემდეგ, რომელ შეკვეთებს აკლია `product` ინფო და რატომ? (მინიშნება: P4.)

---

## 🔴 რთული

### ამოცანა 10
`left` merge-ის შემდეგ (orders+customers), დათვალე რამდენ შეკვეთას აკლია მომხმარებლის ინფო (`name` NaN).

### ამოცანა 11
სრული ჯაჭვის (3 ცხრილი) შემდეგ, გამოთვალე ჯამური `amount` თითო `city`-ში. (ხარვეზიანი ქალაქები გამორიცხე ან მონიშნე.)

### ამოცანა 12
შექმენი `returns` ცხრილი და აჩვენე `suffixes`-ის მუშაობა:
```python
returns = pd.DataFrame({"order_id": [1, 3], "amount": [50, 100]})
```
გააერთიანე `orders`-თან `order_id`-ით, `suffixes=("_order", "_return")`.

### ამოცანა 13
ჯამურ ჯაჭვში იპოვე: რომელი `category` ყველაზე მეტს ყიდის ჯამური `amount`-ით? (merge + groupby.)

### ამოცანა 14
`shape` შემოწმება: დაბეჭდე `orders.shape`, შემდეგ `inner` merge-ის შედეგის `shape` (customers-თან). დაკარგა თუ არა მწკრივები?

### ამოცანა 15
მინი-ანალიზი: სრული ცხრილი (3 merge) → ვინ არის ტოპ მომხმარებელი ჯამური `amount`-ით, რა არის მისი ქალაქი, და რამდენი შეკვეთა გააკეთა.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
pd.merge(orders, customers, on="customer_id")
# customer_id 105 ქრება (customers-ში არ არის)
```

### ამოცანა 2
```python
pd.merge(orders, customers, on="customer_id")[["order_id", "name", "amount"]]
```

### ამოცანა 3
```python
pd.merge(orders, products, on="product_id")
# P4 ქრება (products-ში არ არის) → 5 მწკრივი
```

### ამოცანა 4
```python
# inner: customer_id 105 (order 6) არ არის customers-ში → ქრება
# 6 → 5 მწკრივი
len(pd.merge(orders, customers, on="customer_id"))   # 5
```

### ამოცანა 5
```python
pd.merge(orders, customers, on="customer_id", how="left")
# order 6 (customer_id 105) → name = NaN (105 არ არის customers-ში)
```

### ამოცანა 6
```python
pd.merge(orders, customers, on="customer_id", how="right")
# customer 104 (დათო) → amount = NaN (შეკვეთა არ აქვს)
```

### ამოცანა 7
```python
pd.merge(orders, customers, on="customer_id", how="outer", indicator=True)
# both: 101,102,103-ის შეკვეთები (5 მწკრივი)
# left_only: order 6 (customer 105)
# right_only: customer 104
```

### ამოცანა 8
```python
full = (orders
        .merge(customers, on="customer_id", how="left")
        .merge(products, on="product_id", how="left"))
full[["order_id", "name", "product", "amount"]]
```

### ამოცანა 9
```python
# order 6 → product_id "P4" products-ში არ არის → product = NaN
full[full["product"].isna()]
```

### ამოცანა 10
```python
left = pd.merge(orders, customers, on="customer_id", how="left")
print(left["name"].isna().sum())    # 1 (order 6)
```

### ამოცანა 11
```python
full = (orders
        .merge(customers, on="customer_id", how="left")
        .merge(products, on="product_id", how="left"))
full.groupby("city")["amount"].sum()
# NaN city (order 6) ავტომატურად გამოირიცხება groupby-ში
```

### ამოცანა 12
```python
returns = pd.DataFrame({"order_id": [1, 3], "amount": [50, 100]})
pd.merge(orders, returns, on="order_id", suffixes=("_order", "_return"))
# amount_order და amount_return — ორი ცალკე სვეტი
```

### ამოცანა 13
```python
full = orders.merge(products, on="product_id", how="left")
full.groupby("category")["amount"].sum().sort_values(ascending=False)
# Furniture: P1(250)+P3(400)+P1(150) = 800; Technology: P2(100)+P2(300) = 400
# → Furniture ლიდერობს
```

### ამოცანა 14
```python
print(orders.shape)                                           # (6, 4)
print(pd.merge(orders, customers, on="customer_id").shape)    # (5, 6) — 1 მწკრივი დაიკარგა (105)
```

### ამოცანა 15
```python
full = (orders
        .merge(customers, on="customer_id", how="left")
        .merge(products, on="product_id", how="left"))
by_customer = full.groupby("name").agg(
    total=("amount", "sum"),
    orders=("order_id", "count"),
)
top = by_customer.sort_values("total", ascending=False)
print(top)
# ანა: 250+400 = 650 (2 შეკვეთა) → ტოპი; გიორგი: 100+300 = 400 (2)
print(full[full["name"] == "ანა"]["city"].iloc[0])   # თბილისი
```

</details>
