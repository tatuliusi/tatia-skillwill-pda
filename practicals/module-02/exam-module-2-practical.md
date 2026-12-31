# პრაქტიკული გამოცდა — მოდული 2 (pandas)

**ხანგრძლივობა:** 2 საათი
**გარემო:** Google Colab / Jupyter Notebook
**ჩაბარების სახე:** `.ipynb` ფაილი (ან Word, სადაც ჩასმულია კოდისა და output-ის screenshot-ები თითო ნაწილზე).

---

## რას ვამოწმებთ

ამ გამოცდამდე შევისწავლეთ:
- `read_csv`, ექსპლორაცია (`info`, `describe`, `value_counts`)
- შერჩევა (`loc`, `iloc`), ფილტრაცია (`&`, `|`, `isin`, `between`, `query`)
- `apply`, `.str`, ტიპები (`to_numeric`, `to_datetime`, `.dt`)
- ხარვეზები (`isna`, `dropna`, `fillna`)
- `groupby` / `agg` / `transform`, `merge`, `pivot_table`
- method chaining და `.plot()`

**ერთი სრული პიპლაინი + ანალიზი.** ყველა მონაცემი კოდშია ჩაწერილი (ან მითითებული CSV). ფასდება **სისწორე, ლოგიკა და ინტერპრეტაცია**.

---

## მონაცემები

```python
import pandas as pd
import numpy as np

orders = pd.DataFrame({
    "order_id":   [f"O-{200+i}" for i in range(16)],
    "customer_id":[1,2,3,1,4,2,5,3,1,4,2,5,3,1,4,2],
    "date_raw":   ["2018-01-07","2018-02-19","2018-03-28","2018-05-03","2018-06-14",
                   "2018-07-25","2018-08-30","2018-10-11","2018-11-22","2018-12-30",
                   "2019-01-15","2019-02-26","2019-03-19","2019-04-27","2019-05-08","2019-06-30"],
    "category":   ["Electronics","Clothing","Home",None,"Electronics","Clothing","Home","Electronics",
                   "Clothing","Home","Electronics",None,"Home","Clothing","Electronics","Home"],
    "price_raw":  ["$299","$49","$120","$799","$1,299","N/A","$89","$450",
                   "$59","$199","$349","$75","$149","$39","$999","$110"],
    "qty":        [1, 3, 2, 1, 1, 4, 2, 1, 5, 2, 1, 3, 2, 6, 1, np.nan],
})
customers = pd.DataFrame({
    "customer_id": [1, 2, 3, 4, 5],
    "name":        ["ანა","გიორგი","ნინო","ლუკა","თამარ"],
    "city":        ["თბილისი","ბათუმი","თბილისი","ქუთაისი","ბათუმი"],
    "tier":        ["Gold","Silver","Gold","Bronze","Silver"],
})
```

---

## ქულები

| ნაწილი | თემა | ქულა |
|---|---|---|
| A | წმენდა (ტიპები, ხარვეზები, ტექსტი) | 30 |
| B | გამოთვლები და ფილტრაცია | 20 |
| C | GroupBy და Merge | 30 |
| D | Pivot, ვიზუალიზაცია, დასკვნა | 20 |
| **ჯამი** | | **100** |

გასავალი: 55/100.

---

## ნაწილი A — წმენდა (30 ქ.)

1. `price_raw` → `price` (float): მოაშორე `$`, `,`; `"N/A"` → NaN. (8 ქ.)
2. `date_raw` → `date` (datetime); შექმენი `year`. (6 ქ.)
3. ხარვეზები: `category` → `"Unknown"`; `qty` → მედიანა; `price` → **კატეგორიის** საშუალო (`transform`). (12 ქ.)
4. დაადასტურე `isna().sum()` = 0 ყველგან. (4 ქ.)

## ნაწილი B — გამოთვლები და ფილტრაცია (20 ქ.)

5. `revenue = price * qty`. (5 ქ.)
6. აჩვენე შეკვეთები `revenue > 500` **და** `category == "Electronics"`. (8 ქ.)
7. `query`-ით: შეკვეთები 2019 წლის და `revenue` 100-დან 500-მდე. (7 ქ.)

## ნაწილი C — GroupBy და Merge (30 ქ.)

8. ჯამური `revenue` და საშუალო `price` თითო `category`-ში (`agg`). (8 ქ.)
9. `orders` + `customers` (`left` merge). (6 ქ.)
10. merge-ის შემდეგ: ჯამური `revenue` თითო `city`-სა და `tier`-ზე. (8 ქ.)
11. ტოპ-3 მომხმარებელი ჯამური `revenue`-ით. (8 ქ.)

## ნაწილი D — Pivot, ვიზუალიზაცია, დასკვნა (20 ქ.)

12. `pivot_table`: `index="tier"`, `columns="category"`, `values="revenue"`, `aggfunc="sum"`, `fill_value=0`, `margins=True`. (8 ქ.)
13. ააგე 2 გრაფიკი: `revenue` კატეგორიებზე (bar), `revenue` წლებზე (bar/line). (6 ქ.)
14. დაწერე 3 დასკვნა Markdown-ში. (6 ქ.)

---

## რჩევები

- ჯერ წაიკითხე მთელი დავალება, დაგეგმე, მერე დაიწყე.
- ნაწილობრივი ამოხსნაც ფასდება — დაიწყე მარტივიდან.
- ყოველ ანალიზს (C, D) დაურთე ერთი წინადადება ინტერპრეტაცია.

---

> **სოლუშენი:** ინახება ცალკე (`solutions/module-02/` — gitignored, მხოლოდ ლექტორისთვის). რეფერენს-გადაწყვეტა მიჰყვება ზუსტად ზემოთ მოცემულ ნაბიჯებს: `str.replace` + `to_numeric`, `to_datetime` + `.dt.year`, `fillna` (transform კატეგორიის საშუალოთი), `revenue`, boolean-ფილტრი, `query`, `groupby.agg`, `left merge`, `pivot_table(margins=True)`, `.plot()`.
