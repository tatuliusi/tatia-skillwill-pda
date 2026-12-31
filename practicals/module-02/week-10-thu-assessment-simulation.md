# შეფასების სიმულაცია — მოდული 2 (timed, კვირა 10 ხუთშაბათი)

> **ფორმატი:** 2 საათი, დამოუკიდებლად, Jupyter Notebook-ში. ეს არის **რეპეტიცია** — იგივე ფორმატი, რაც კვირა 11-ის რეალურ შეფასებას. ბოლოს ერთად გავარჩევთ.

**მიზანი:** სრული მონაცემთა პიპლაინი — ჩატვირთვა → წმენდა → ანალიზი → შეჯამება → ექსპორტი.

---

## მონაცემები

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "txn_id":    [f"T{100+i}" for i in range(14)],
    "store":     ["Tbilisi","batumi","Tbilisi","KUTAISI","Batumi","Tbilisi","batumi",
                  "Kutaisi","Tbilisi","Batumi","tbilisi","Kutaisi","Batumi","Tbilisi"],
    "category":  ["Food","Drinks","Food","Snacks","Drinks","Food","Snacks",
                  None,"Drinks","Food","Snacks","Drinks","Food","Snacks"],
    "amount_raw":["₾45","₾120","₾30","₾15","N/A","₾60","₾25","₾200","₾90","₾55","₾40","₾110","₾70","₾35"],
    "units":     [3, 2, 2, 1, 4, 5, 2, np.nan, 6, 3, 2, 5, 4, 1],
    "date":      ["2018-01-05","2018-02-11","2018-03-20","2018-04-15","2018-05-30","2018-06-12",
                  "2018-07-01","2018-08-19","2018-09-23","2018-10-05","2018-11-18","2018-12-01",
                  "2019-01-10","2019-02-14"],
})
```

---

## დავალება (თითო ნაწილი ქულიანია)

### ნაწილი A — წმენდა (30 ქულა)
1. `store`: გაასწორე რეგისტრი (title case → "Tbilisi","Batumi","Kutaisi").
2. `amount_raw` → `amount` (float): მოაშორე `₾`, `"N/A"` → NaN.
3. `date` → datetime, შექმენი `year`.
4. ხარვეზები: `category` → "Unknown", `units` → მედიანა, `amount` → მაღაზიის (`store`) საშუალო.
5. დაადასტურე: `isna().sum()` ყველგან 0.

### ნაწილი B — ანალიზი (40 ქულა)
6. `revenue = amount * units`.
7. ჯამური `revenue` თითო `store`-ში (დალაგებული).
8. საშუალო `amount` თითო `category`-ში.
9. ფილტრი: ტრანზაქციები `revenue > 200`.
10. `groupby` + `agg`: თითო `store`-ზე — `total_revenue`, `avg_amount`, `txns`.

### ნაწილი C — შეჯამება (20 ქულა)
11. `pivot_table`: `index="store"`, `columns="category"`, `values="revenue"`, `aggfunc="sum"`, `fill_value=0`, `margins=True`.
12. ჯამური `revenue` წლების მიხედვით (2018 vs 2019).

### ნაწილი D — ექსპორტი + დასკვნა (10 ქულა)
13. შეინახე გაწმენდილი მონაცემი `clean_txns.csv` (`index=False`).
14. დაწერე 3 დასკვნა Markdown-ში.

---

## თვითშეფასების კრიტერიუმები

| ნაწილი | რას ვამოწმებ |
|---|---|
| A (30) | ტიპები სწორია, ხარვეზები მოგვარებული, `isna().sum()` = 0 |
| B (40) | გამოთვლები, ფილტრი, groupby/agg სწორია |
| C (20) | pivot და დროითი შეჯამება სწორია |
| D (10) | ექსპორტი მუშაობს, დასკვნები აზრიანია |

> **რჩევა:** ჯერ წაიკითხე მთელი დავალება, დაგეგმე, მერე დაიწყე. ნაწილობრივი ამოხსნაც ფასდება — დაიწყე იქიდან, რაც გეადვილება.

---

<details>
<summary>სოლუშენის ჩონჩხი (ლექტორისთვის / თვითშემოწმებისთვის)</summary>

```python
# A
df["store"] = df["store"].str.strip().str.title()
df["amount"] = pd.to_numeric(df["amount_raw"].str.replace("₾","",regex=False), errors="coerce")
df["date"] = pd.to_datetime(df["date"]); df["year"] = df["date"].dt.year
df["category"] = df["category"].fillna("Unknown")
df["units"] = df["units"].fillna(df["units"].median())
df["amount"] = df["amount"].fillna(df.groupby("store")["amount"].transform("mean"))
assert df[["amount","units","category"]].isna().sum().sum() == 0

# B
df["revenue"] = df["amount"] * df["units"]
df.groupby("store")["revenue"].sum().sort_values(ascending=False)
df.groupby("category")["amount"].mean()
df[df["revenue"] > 200]
df.groupby("store").agg(total_revenue=("revenue","sum"),
                        avg_amount=("amount","mean"), txns=("txn_id","count"))

# C
df.pivot_table(index="store", columns="category", values="revenue",
               aggfunc="sum", fill_value=0, margins=True)
df.groupby("year")["revenue"].sum()

# D
df.to_csv("clean_txns.csv", index=False)
```

</details>
