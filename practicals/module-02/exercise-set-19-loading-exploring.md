# სავარჯიშო ნაკრები 19 — ჩატვირთვა და ექსპლორაცია

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში
- თუ Superstore ფაილი გაქვთ: `df = pd.read_csv("Sample - Superstore.csv", encoding="latin-1")`.
  თუ არა — გამოიყენეთ ქვემოთ მოცემული ნიმუში (იგივე სქემა, პატარა ზომა).

> **ნიმუში მონაცემები (Superstore-ის ქვესიმრავლე):**
> ```python
> import pandas as pd
>
> df = pd.DataFrame({
>     "Order ID":     [f"CA-2017-{1000+i}" for i in range(12)],
>     "Region":       ["West","East","Central","West","South","East","West","Central","South","East","West","Central"],
>     "Category":     ["Furniture","Technology","Office Supplies","Technology","Furniture",
>                      "Office Supplies","Technology","Furniture","Office Supplies","Technology","Furniture","Office Supplies"],
>     "Segment":      ["Consumer","Corporate","Consumer","Home Office","Consumer","Corporate",
>                      "Consumer","Consumer","Corporate","Home Office","Consumer","Corporate"],
>     "Sales":        [261.9, 731.9, 14.6, 957.6, 1706.2, 22.4, 503.1, 155.0, 9.9, 1199.0, 88.5, 340.2],
>     "Quantity":     [2, 3, 2, 5, 9, 1, 4, 3, 1, 6, 2, 5],
>     "Discount":     [0.0, 0.0, 0.2, 0.0, 0.45, 0.2, 0.0, 0.1, 0.8, 0.0, 0.0, 0.2],
>     "Profit":       [41.9, 219.6, 5.1, 383.0, -383.0, 2.1, 125.8, 18.0, -12.4, 299.0, 20.1, 40.8],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1: ფორმა
დაბეჭდე, რამდენი მწკრივი და სვეტია `df`-ში.

### ამოცანა 2: head და tail
დაბეჭდე პირველი 3 და ბოლო 2 მწკრივი.

### ამოცანა 3: სვეტები
დაბეჭდე ყველა სვეტის სახელი სიად.

### ამოცანა 4: info
გაუშვი `df.info()`. რამდენი არა-ცარიელი მნიშვნელობაა `Sales` სვეტში?

### ამოცანა 5: describe
გაუშვი `df.describe()`. რა არის `Sales`-ის საშუალო და მაქსიმუმი?

---

## 🟡 საშუალო

### ამოცანა 6: value_counts
დაბეჭდე, რამდენი შეკვეთაა თითო `Region`-ში.

### ამოცანა 7: value_counts პროცენტებად
იგივე `Region`-ისთვის, მაგრამ წილებად (`normalize=True`).

### ამოცანა 8: nunique
დაბეჭდე, რამდენი უნიკალური `Category` და `Segment` არსებობს.

### ამოცანა 9: unique
დაბეჭდე `Category`-ის უნიკალური მნიშვნელობები.

### ამოცანა 10: ტექსტური describe
გაუშვი `df.describe(include="object")`. რომელი `Region` გვხვდება ყველაზე ხშირად (`top`)?

### ამოცანა 11: sample
დაბეჭდე 4 შემთხვევითი მწკრივი. (მინიშნება: `df.sample(4, random_state=1)` — განმეორებადი შედეგისთვის.)

---

## 🔴 რთული

### ამოცანა 12: ცალკე სვეტის სტატისტიკა
მხოლოდ `Profit` სვეტზე დაბეჭდე: საშუალო, მინიმუმი, მაქსიმუმი. რამდენი შეკვეთაა ზარალიანი (`Profit < 0`)? (მინიშნება: `(df["Profit"] < 0).sum()`.)

### ამოცანა 13: ჩაწერა ფაილში
შეინახე `df` ფაილში `summary.csv` ისე, რომ ინდექსი არ ჩაიწეროს. შემდეგ ხელახლა ჩატვირთე და შეამოწმე `shape`.

### ამოცანა 14: "გაცნობის რიტუალი"
დაწერე ფუნქცია `explore(data)`, რომელიც თანმიმდევრულად ბეჭდავს: `shape`, სვეტების სია, `dtypes`, და `describe()`. გაუშვი `df`-ზე.

### ამოცანა 15: მოკლე დასკვნა
`describe()`-ისა და `value_counts()`-ის საფუძველზე დაწერე 2–3 დაკვირვება ამ მონაცემებზე (მაგ. "ყველაზე ხშირი რეგიონია …", "არის ზარალიანი შეკვეთები …"). ეს ტექსტია, არა კოდი.

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
print(df.shape)              # (12, 8)
```

### ამოცანა 2
```python
print(df.head(3))
print(df.tail(2))
```

### ამოცანა 3
```python
print(list(df.columns))
```

### ამოცანა 4
```python
df.info()
# Sales — 12 non-null (ხარვეზი არ არის ამ ნიმუშში)
```

### ამოცანა 5
```python
print(df.describe())
# Sales: mean ≈ 499.1, max = 1706.2
```

### ამოცანა 6
```python
print(df["Region"].value_counts())
# West 4, East 3, Central 3, South 2
```

### ამოცანა 7
```python
print(df["Region"].value_counts(normalize=True))
# West ≈ 0.333, East = 0.25, Central = 0.25, South ≈ 0.167
```

### ამოცანა 8
```python
print(df["Category"].nunique())   # 3
print(df["Segment"].nunique())    # 3
```

### ამოცანა 9
```python
print(df["Category"].unique())
# ['Furniture' 'Technology' 'Office Supplies']
```

### ამოცანა 10
```python
print(df.describe(include="object"))
# top (Region) = West
```

### ამოცანა 11
```python
print(df.sample(4, random_state=1))
```

### ამოცანა 12
```python
print(df["Profit"].mean())        # ≈ 63.33
print(df["Profit"].min())         # -383.0
print(df["Profit"].max())         # 383.0
print((df["Profit"] < 0).sum())   # 2 — ზარალიანი შეკვეთა
```

### ამოცანა 13
```python
df.to_csv("summary.csv", index=False)
df2 = pd.read_csv("summary.csv")
print(df2.shape)                  # (12, 8)
```

### ამოცანა 14
```python
def explore(data):
    print("ფორმა:", data.shape)
    print("სვეტები:", list(data.columns))
    print("\nტიპები:")
    print(data.dtypes)
    print("\nსტატისტიკა:")
    print(data.describe())

explore(df)
```

### ამოცანა 15
სავარაუდო დაკვირვებები:
- ყველაზე ხშირი რეგიონია **West** (4 შეკვეთა 12-დან, ~33%).
- არსებობს **2 ზარალიანი შეკვეთა** (Profit < 0), ერთ-ერთი დიდი ფასდაკლებით (0.45).
- `Sales` ფართო დიაპაზონშია (14.6-დან 1706.2-მდე) — რამდენიმე დიდი შეკვეთა სწევს საშუალოს.

</details>
