# სავარჯიშო ნაკრები 21 — სვეტებზე ოპერაციები და დახარისხება

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში

> **ნიმუში მონაცემები:**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "Order ID":  ["CA-1001", "CA-1002", "US-1003", "CA-1004", "CA-1005", "US-1006"],
>     "Region":    ["West", "East", "Central", "West", "South", "East"],
>     "Sales":     [261.9, 731.9, 14.6, 957.6, 1706.2, 88.5],
>     "Quantity":  [2, 3, 2, 5, 9, 2],
>     "Discount":  [0.0, 0.0, 0.2, 0.0, 0.45, 0.1],
>     "Profit":    [41.9, 219.6, 5.1, 383.0, -383.0, 20.1],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1: გამოთვლილი სვეტი
შექმენი სვეტი `Unit Price = Sales / Quantity`.

### ამოცანა 2: პროცენტული სვეტი
შექმენი სვეტი `Margin = Profit / Sales * 100` (მოგების მარჟა %).

### ამოცანა 3: დახარისხება ზრდადობით
დაალაგე `df` `Sales`-ით ზრდადობით.

### ამოცანა 4: დახარისხება კლებადობით
დაალაგე `df` `Profit`-ით კლებადობით.

### ამოცანა 5: სვეტის გადარქმევა
გადაარქვი `Order ID` → `order_id`.

---

## 🟡 საშუალო

### ამოცანა 6: bool სვეტი
შექმენი სვეტი `Profitable`, რომელიც `True`-ა თუ `Profit > 0`.

### ამოცანა 7: სვეტის წაშლა
წაშალე სვეტი `Discount`.

### ამოცანა 8: ყველა სვეტი lowercase-ში
გადააქციე ყველა სვეტის სახელი პატარა ასოებად და შეცვალე ჰარი `_`-ით.

### ამოცანა 9: ტოპ-3
`nlargest`-ით იპოვე ტოპ-3 ყველაზე მომგებიანი შეკვეთა.

### ამოცანა 10: ორმაგი დახარისხება
დაალაგე ჯერ `Region`-ით (ანბანი), მერე თითო რეგიონში `Sales`-ით (კლებადი).

---

## 🔴 რთული

### ამოცანა 11: პირობითი სვეტი (np.where)
`np.where`-ით შექმენი სვეტი `Tier`: თუ `Sales >= 500` → `"დიდი"`, თუ არა → `"პატარა"`.

### ამოცანა 12: მინი-ანალიზი
იპოვე ყველაზე ზარალიანი შეკვეთა (ერთი მწკრივი) და დაბეჭდე მისი `Order ID`, `Sales`, `Discount`, `Profit`. რას ამჩნევ ფასდაკლებასა და ზარალს შორის?

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
df["Unit Price"] = df["Sales"] / df["Quantity"]
```

### ამოცანა 2
```python
df["Margin"] = df["Profit"] / df["Sales"] * 100
```

### ამოცანა 3
```python
df.sort_values("Sales")
```

### ამოცანა 4
```python
df.sort_values("Profit", ascending=False)
```

### ამოცანა 5
```python
df = df.rename(columns={"Order ID": "order_id"})
```

### ამოცანა 6
```python
df["Profitable"] = df["Profit"] > 0
```

### ამოცანა 7
```python
df = df.drop(columns=["Discount"])
```

### ამოცანა 8
```python
df.columns = df.columns.str.lower().str.replace(" ", "_")
```

### ამოცანა 9
```python
df.nlargest(3, "Profit")
# ლუკა (383.0), გიორგი (219.6), ანა (41.9)
```

### ამოცანა 10
```python
df.sort_values(["Region", "Sales"], ascending=[True, False])
```

### ამოცანა 11
```python
import numpy as np
df["Tier"] = np.where(df["Sales"] >= 500, "დიდი", "პატარა")
# დიდი: CA-1002, CA-1004, CA-1005; პატარა: დანარჩენი
```

### ამოცანა 12
```python
worst = df.nsmallest(1, "Profit")
print(worst[["Order ID", "Sales", "Discount", "Profit"]])
# CA-1005: Sales=1706.2, Discount=0.45, Profit=-383.0
# დაკვირვება: ყველაზე დიდი ფასდაკლება (0.45) დაკავშირებულია ყველაზე დიდ ზარალთან —
# მაღალი ფასდაკლება ხშირად "ჭამს" მოგებას.
```

</details>
