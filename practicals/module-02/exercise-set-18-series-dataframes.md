# სავარჯიშო ნაკრები 18 — Series და DataFrame

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში (ან `.py` ფაილში)
- ყოველი ამოცანის დასაწყისში დაამატეთ: `import pandas as pd`

> **ნიმუში მონაცემები.** სადაც DataFrame გჭირდებათ, გამოიყენეთ ეს ბლოკი:
> ```python
> import pandas as pd
>
> students = pd.DataFrame({
>     "name":   ["ანა", "გიორგი", "ნინო", "ლუკა", "თამარ", "დათო"],
>     "age":    [22, 25, 20, 28, 23, 21],
>     "city":   ["თბილისი", "ბათუმი", "თბილისი", "ქუთაისი", "ბათუმი", "თბილისი"],
>     "score":  [85, 92, 78, 95, 88, 67],
> })
> ```

---

## 🟢 მარტივი

### ამოცანა 1: პირველი Series
შექმენი Series სიიდან `[10, 20, 30, 40, 50]` და დაბეჭდე. რა არის მისი `dtype`?

### ამოცანა 2: Series ინდექსით
შექმენი Series ტემპერატურებისა `[12, 15, 11, 18, 20]` ინდექსით `["ორშ","სამ","ოთხ","ხუთ","პარ"]`. დაბეჭდე ხუთშაბათის ტემპერატურა.

### ამოცანა 3: Series სტატისტიკა
Series-ისთვის `[85, 92, 78, 95, 88]` დაბეჭდე საშუალო, მაქსიმუმი და მინიმუმი (`.mean()`, `.max()`, `.min()`).

### ამოცანა 4: DataFrame-ის შექმნა
ზემოთ მოცემული `students` DataFrame-ი შექმენი და დაბეჭდე.

### ამოცანა 5: ფორმა და სვეტები
`students`-ისთვის დაბეჭდე: რამდენი მწკრივია, რამდენი სვეტი, და სვეტების სახელები (`.shape`, `.columns`).

---

## 🟡 საშუალო

### ამოცანა 6: ვექტორიზაცია
`score` Series-ს დაუმატე 5 ქულა ყველას (ვექტორიზებულად, ციკლის გარეშე) და დაბეჭდე.

### ამოცანა 7: ერთი სვეტი vs ცხრილი
`students`-დან ამოიღე (ა) `score` სვეტი როგორც Series, (ბ) `name` და `score` სვეტები როგორც DataFrame. დაბეჭდე ორივეს `type()`.

### ამოცანა 8: bool Series
შექმენი bool Series, რომელიც აჩვენებს, ვისი `score` ≥ 90.

### ამოცანა 9: ტიპების შემოწმება
`students`-ისთვის დაბეჭდე `.dtypes`. რომელი სვეტებია `object` და რატომ?

### ამოცანა 10: describe
`students`-ის რიცხვით სვეტებზე გაუშვი `.describe()`. რა არის `age`-ის საშუალო?

### ამოცანა 11: dict-ების სიიდან DataFrame
შექმენი DataFrame ამ ჩანაწერებიდან:
```python
records = [
    {"product": "Chair", "price": 120, "qty": 3},
    {"product": "Desk",  "price": 300, "qty": 1},
    {"product": "Lamp",  "price": 45,  "qty": 5},
]
```
დაბეჭდე და დაბეჭდე მისი `shape`.

---

## 🔴 რთული

### ამოცანა 12: გამოთვლილი Series
ზემოთ `records` DataFrame-ს დაუმატე სვეტი `total = price * qty`. დაბეჭდე მთლიანი ჯამი (`total`-ის `.sum()`).

### ამოცანა 13: Series ფილტრი
`score` Series-დან ამოიღე მხოლოდ ის მნიშვნელობები, რომლებიც საშუალოზე მაღალია (`s[s > s.mean()]`).

### ამოცანა 14: value_counts
`students`-ის `city` სვეტზე გაუშვი `.value_counts()`. რომელ ქალაქშია ყველაზე მეტი სტუდენტი?

### ამოცანა 15: მინი-პროფილი
დაწერე კოდი, რომელიც `students`-ისთვის ბეჭდავს:
```
მწკრივები: 6
სვეტები: 4
საშუალო ასაკი: 23.2
საშუალო ქულა: 84.2
ქალაქები: 3
```

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
import pandas as pd
s = pd.Series([10, 20, 30, 40, 50])
print(s)
print(s.dtype)        # int64
```

### ამოცანა 2
```python
temps = pd.Series([12, 15, 11, 18, 20], index=["ორშ","სამ","ოთხ","ხუთ","პარ"])
print(temps["ხუთ"])   # 18
```

### ამოცანა 3
```python
s = pd.Series([85, 92, 78, 95, 88])
print(s.mean())   # 87.6
print(s.max())    # 95
print(s.min())    # 78
```

### ამოცანა 4
```python
students = pd.DataFrame({
    "name":  ["ანა", "გიორგი", "ნინო", "ლუკა", "თამარ", "დათო"],
    "age":   [22, 25, 20, 28, 23, 21],
    "city":  ["თბილისი", "ბათუმი", "თბილისი", "ქუთაისი", "ბათუმი", "თბილისი"],
    "score": [85, 92, 78, 95, 88, 67],
})
print(students)
```

### ამოცანა 5
```python
print(students.shape)            # (6, 4)
print(students.shape[0])         # 6 მწკრივი
print(students.shape[1])         # 4 სვეტი
print(list(students.columns))    # ['name', 'age', 'city', 'score']
```

### ამოცანა 6
```python
print(students["score"] + 5)
```

### ამოცანა 7
```python
col = students["score"]          # Series
tbl = students[["name", "score"]]  # DataFrame
print(type(col))   # <class 'pandas.core.series.Series'>
print(type(tbl))   # <class 'pandas.core.frame.DataFrame'>
```

### ამოცანა 8
```python
print(students["score"] >= 90)
```

### ამოცანა 9
```python
print(students.dtypes)
# name: object (str), age: int64, city: object (str), score: int64
# ტექსტური სვეტები object-ია
```

### ამოცანა 10
```python
print(students.describe())
# age-ის mean = 23.166...
```

### ამოცანა 11
```python
records = [
    {"product": "Chair", "price": 120, "qty": 3},
    {"product": "Desk",  "price": 300, "qty": 1},
    {"product": "Lamp",  "price": 45,  "qty": 5},
]
df = pd.DataFrame(records)
print(df)
print(df.shape)   # (3, 3)
```

### ამოცანა 12
```python
df["total"] = df["price"] * df["qty"]
print(df["total"].sum())   # 360 + 300 + 225 = 885
```

### ამოცანა 13
```python
s = students["score"]
print(s[s > s.mean()])    # 85, 92, 95, 88 (mean ≈ 84.17)
```

### ამოცანა 14
```python
print(students["city"].value_counts())
# თბილისი    3  ← ყველაზე მეტი
# ბათუმი     2
# ქუთაისი    1
```

### ამოცანა 15
```python
print(f"მწკრივები: {students.shape[0]}")
print(f"სვეტები: {students.shape[1]}")
print(f"საშუალო ასაკი: {students['age'].mean():.1f}")
print(f"საშუალო ქულა: {students['score'].mean():.1f}")
print(f"ქალაქები: {students['city'].nunique()}")
```

</details>
