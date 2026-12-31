# სავარჯიშო ნაკრები 34 — სრული ანალიზი I (3სთ პრაქტიკა)

## ინსტრუქცია
- ეს არის **სრული ანალიზის სავარჯიშო**: ჩატვირთვა → წმენდა → ექსპლორაცია → ანალიზი → ვიზუალიზაცია
- იმუშავე Jupyter Notebook-ში, ნაბიჯ-ნაბიჯ, ყოველ ნაბიჯს დაურთე Markdown ინტერპრეტაცია
- ეს არის შეფასების "გენერალური რეპეტიცია" — იმუშავე დამოუკიდებლად

> **მონაცემები (ონლაინ-მაღაზია, განზრახ ოდნავ ბინძური):**
> ```python
> import pandas as pd
> import numpy as np
>
> df = pd.DataFrame({
>     "order_id":   [f"ORD-{1000+i}" for i in range(15)],
>     "date_raw":   ["2017-01-10","2017-02-14","2017-03-30","2017-05-02","2017-06-18",
>                    "2017-08-21","2017-09-09","2017-11-11","2018-01-05","2018-02-28",
>                    "2018-04-14","2018-06-01","2018-07-19","2018-09-23","2018-12-25"],
>     "region":     ["West","east","Central","WEST","South","East","west","Central",
>                    "South","East","West","central","East","West","South"],
>     "category":   ["Furniture","Technology","Office","Technology","Furniture",
>                    "Office",None,"Furniture","Technology","Office",
>                    "Technology","Furniture","Office","Technology","Furniture"],
>     "price_raw":  ["$120","$800","$15","$950","$1,500","$20","$300","N/A",
>                    "$1,100","$45","$780","$160","$25","$1,250","$90"],
>     "quantity":   [2, 3, 2, 5, 9, 1, 4, 3, 6, np.nan, 2, 5, 1, 7, 2],
>     "profit":     [40, 220, 5, 380, -380, 2, 120, 18, 300, -12, 150, 40, 8, 290, 20],
> })
> ```

---

## ნაბიჯი 1 — გაცნობა
`shape`, `head()`, `info()`, `isna().sum()`. ჩამოთვალე პრობლემები.

## ნაბიჯი 2 — ტექსტის წმენდა
`region`-ის რეგისტრი გაასწორე title case-ში (`West`, `East`, `Central`, `South`). დაადასტურე `value_counts()`-ით.

## ნაბიჯი 3 — ტიპების წმენდა
- `price_raw` → `price` (float): მოაშორე `$`, `,`; `"N/A"` → NaN.
- `date_raw` → `date` (datetime), შექმენი `year`.

## ნაბიჯი 4 — ხარვეზები
- `category` ხარვეზი → `"უცნობი"`.
- `quantity` ხარვეზი → მედიანა.
- `price` ხარვეზი → რეგიონის საშუალო (`transform`).

## ნაბიჯი 5 — გამოთვლილი სვეტები
- `revenue = price * quantity`.
- `margin = profit / revenue * 100`.

## ნაბიჯი 6 — ფილტრაცია
აჩვენე შეკვეთები `revenue > 1000` **და** `profit > 0`.

## ნაბიჯი 7 — GroupBy
- ჯამური `revenue` და საშუალო `margin` თითო `region`-ში (`agg`).
- ჯამური `profit` თითო `category`-ში.

## ნაბიჯი 8 — Pivot
`pivot_table`: `index="region"`, `columns="category"`, `values="revenue"`, `aggfunc="sum"`, `fill_value=0`, `margins=True`.

## ნაბიჯი 9 — ვიზუალიზაცია
- bar: `revenue` რეგიონებზე.
- line/bar: `revenue` წლების მიხედვით.

## ნაბიჯი 10 — დასკვნები
დაწერე 4–5 დაკვირვება: ტოპ რეგიონი, ტოპ კატეგორია, ზარალის წყარო, ტრენდი.

---

<details>
<summary>პასუხები (ჩონჩხი)</summary>

```python
import pandas as pd
import numpy as np

# ნაბიჯი 1
print(df.shape)                # (15, 7)
print(df.isna().sum())         # category 1, quantity 1 (price_raw-ში "N/A" ტექსტია)

# ნაბიჯი 2
df["region"] = df["region"].str.strip().str.title()
print(df["region"].value_counts())   # West, East, Central, South (გაერთიანდა რეგისტრი)

# ნაბიჯი 3
df["price"] = pd.to_numeric(
    df["price_raw"].str.replace("$","",regex=False).str.replace(",","",regex=False),
    errors="coerce",
)
df["date"] = pd.to_datetime(df["date_raw"])
df["year"] = df["date"].dt.year

# ნაბიჯი 4
df["category"] = df["category"].fillna("უცნობი")
df["quantity"] = df["quantity"].fillna(df["quantity"].median())
df["price"] = df["price"].fillna(df.groupby("region")["price"].transform("mean"))

# ნაბიჯი 5
df["revenue"] = df["price"] * df["quantity"]
df["margin"] = df["profit"] / df["revenue"] * 100

# ნაბიჯი 6
df[(df["revenue"] > 1000) & (df["profit"] > 0)]

# ნაბიჯი 7
df.groupby("region").agg(total_rev=("revenue","sum"), avg_margin=("margin","mean"))
df.groupby("category")["profit"].sum()

# ნაბიჯი 8
df.pivot_table(index="region", columns="category", values="revenue",
               aggfunc="sum", fill_value=0, margins=True)

# ნაბიჯი 9
import matplotlib.pyplot as plt
df.groupby("region")["revenue"].sum().plot(kind="bar"); plt.show()
df.groupby("year")["revenue"].sum().plot(kind="bar"); plt.show()
```

> ზუსტი რიცხვები თვითონ გაუშვი — მთავარია ლოგიკა და ინტერპრეტაცია. ზარალი (`profit < 0`) კონცენტრირებულია მაღალ-ფასდაკლებიან/დაბალ-მარჟიან შეკვეთებზე.

</details>
