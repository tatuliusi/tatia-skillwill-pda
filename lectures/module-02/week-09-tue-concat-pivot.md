# ლექცია: Concat და Pivot Tables

**კვირა 9 | სამშაბათი | 18:00–21:00 (3 სთ)**
**ლექციის ნაწილი: ~1 სთ | პრაქტიკა: ~2 სთ**

---

## კვირის განრიგი — კვირა 9

| დღე | თემა | სავარჯიშო |
|-----|------|-----------|
| ორშაბათი (3სთ) | Merge & Join | ნაკრები 30 |
| **სამშაბათი (3სთ)** | **→ Concat + Pivot Tables** | **ნაკრები 31** |
| ოთხშაბათი (2სთ) | Method Chaining + გრაფიკები | ნაკრები 32 |
| ხუთშაბათი (2სთ) | ბოლომდე ანალიზი | ნაკრები 33 |

> `merge` ცხრილებს **გასაღებით** აერთიანებს (გვერდი-გვერდ). დღეს: `concat` ცხრილებს **აწყობს** (ერთმანეთზე ან გვერდით), ხოლო `pivot_table` ქმნის **ჯვარედინ** შემაჯამებელ ცხრილს — ზუსტად იმას, რასაც Excel-ის pivot table აკეთებს.

---

## 1. `concat()` — ცხრილების დაწყობა (20 წთ)

### საკვანძო საკითხები

- `pd.concat([df1, df2])` — აწყობს ცხრილებს **ვერტიკალურად** (ერთმანეთზე, ნაგულისხმევი `axis=0`).
- `axis=1` — ჰორიზონტალურად (გვერდი-გვერდ).
- `ignore_index=True` — ინდექსის ხელახალი ნუმერაცია.
- გამოყენება: ერთი და იგივე სტრუქტურის ფაილების გაერთიანება (მაგ. 12 თვის ფაილი).

### კოდის მაგალითები

```python
import pandas as pd

jan = pd.DataFrame({"product": ["A", "B"], "sales": [100, 200]})
feb = pd.DataFrame({"product": ["A", "C"], "sales": [150, 300]})

# ვერტიკალური — ერთმანეთზე დაწყობა
all_months = pd.concat([jan, feb], ignore_index=True)
print(all_months)
#   product  sales
# 0       A    100
# 1       B    200
# 2       A    150
# 3       C    300

# keys — წარმომავლობის მონიშვნა
labeled = pd.concat([jan, feb], keys=["იანვარი", "თებერვალი"])

# ჰორიზონტალური (axis=1) — გვერდი-გვერდ
pd.concat([df1, df2], axis=1)
```

### `concat` vs `merge`

| | `concat` | `merge` |
|---|---|---|
| მიზანი | დაწყობა (იგივე სტრუქტურა) | გაერთიანება გასაღებით |
| ტიპური | 12 თვის ფაილი → ერთი | orders + customers |
| გასაღები | არ სჭირდება | სჭირდება |

### გავრცელებული შეცდომები

- `ignore_index`-ის დავიწყება → დუბლირებული ინდექსები (0,1,0,1...).
- სხვადასხვა სვეტების ცხრილების concat → აკლია სვეტები NaN-ით ივსება.
- `concat` სიას იღებს: `pd.concat([df1, df2])`, არა `pd.concat(df1, df2)`.

> **გადასვლა:** დაწყობა ვიცით — ახლა მონაცემის "გადაბრუნება" შემაჯამებელ ცხრილად: pivot.

---

## 2. `pivot_table()` — ჯვარედინი შეჯამება (25 წთ)

### საკვანძო საკითხები

- `pivot_table(values, index, columns, aggfunc)` — ქმნის მატრიცას: სტრიქონები × სვეტები, უჯრებში აგრეგაცია.
- `index` — სტრიქონების გასაღები; `columns` — სვეტების გასაღები; `values` — რას ვაჯამებთ; `aggfunc` — როგორ (`mean`, `sum`, `count`).
- `margins=True` — ჯამების სტრიქონი/სვეტი ("All").
- ფაქტობრივად `groupby` ორი განზომილებით, ლამაზ ცხრილად.

### კოდის მაგალითები

```python
df = pd.DataFrame({
    "region":   ["West","East","West","East","West","East"],
    "category": ["Furniture","Furniture","Technology","Technology","Office","Office"],
    "sales":    [100, 200, 300, 400, 50, 150],
})

# ჯვარედინი ცხრილი: რეგიონი × კატეგორია, უჯრებში საშუალო sales
pivot = df.pivot_table(
    values="sales",
    index="region",
    columns="category",
    aggfunc="mean",
)
print(pivot)
# category  Furniture  Office  Technology
# region
# East            200     150         400
# West            100      50         300

# ჯამებით (margins)
df.pivot_table(values="sales", index="region", columns="category",
               aggfunc="sum", margins=True)

# რამდენიმე აგრეგაცია
df.pivot_table(values="sales", index="region", aggfunc=["sum", "mean", "count"])

# ცარიელი უჯრების შევსება
df.pivot_table(values="sales", index="region", columns="category",
               aggfunc="sum", fill_value=0)
```

### `pivot_table` vs `groupby`

```python
# იგივე შედეგი, ორი გზა:
df.groupby(["region", "category"])["sales"].mean().unstack()
df.pivot_table(values="sales", index="region", columns="category", aggfunc="mean")
# pivot_table უფრო მკაფიოა ჯვარედინი (2D) შეჯამებისთვის
```

### გავრცელებული შეცდომები

- `aggfunc`-ის დავიწყება → ნაგულისხმევად `mean` (ზოგჯერ `sum` გინდა).
- ცარიელი უჯრები → NaN. `fill_value=0` თუ ნული სჯობს.
- `columns`-ში ბევრი უნიკალური მნიშვნელობა → უზარმაზარი, გაუგებარი ცხრილი.

> **გადასვლა:** pivot ("ფართო") ვიცით — ხანდახან უკუპროცესი გვჭირდება: wide → long. ეს არის `melt`.

---

## 3. `melt()` — wide → long (15 წთ)

### საკვანძო საკითხები

- `melt()` — "ფართო" ცხრილს (სვეტები = მნიშვნელობები) "გრძელად" აქცევს (სტრიქონები).
- `id_vars` — სვეტები, რომლებიც რჩება; დანარჩენი "იკეცება" `variable`/`value` წყვილებად.
- გამოყენება: როცა მონაცემი ანალიზისთვის/გრაფიკისთვის "long" ფორმატში სჭირდება.

### კოდის მაგალითები

```python
wide = pd.DataFrame({
    "region": ["West", "East"],
    "2017":   [1000, 1200],
    "2018":   [1500, 1300],
})

# wide → long
long = wide.melt(id_vars="region", var_name="year", value_name="sales")
print(long)
#   region  year  sales
# 0   West  2017   1000
# 1   East  2017   1200
# 2   West  2018   1500
# 3   East  2018   1300
```

### კავშირი მონაცემთა ანალიტიკასთან

- `pivot_table` — მენეჯერული ანგარიშები, Excel-ის მსგავსი ჯვარედინი ცხრილები.
- `concat` — ბევრი პერიოდის/წყაროს ფაილის გაერთიანება ერთ ანალიზში.
- `melt` — "tidy data" ფორმატი, რომელიც ბევრ გრაფიკსა და ანალიზს სჭირდება (long ფორმა).

> **გადასვლა:** სამი ფორმის-შემცვლელი ინსტრუმენტი ვიცით — შევაჯამოთ.

---

## შეჯამება

| ოპერაცია | რას აკეთებს | მაგალითი |
|---|---|---|
| `concat([...])` | ცხრილების დაწყობა | 12 თვის ფაილი → ერთი |
| `concat(axis=1)` | გვერდი-გვერდ | სვეტების დამატება |
| `pivot_table` | ჯვარედინი შეჯამება | რეგიონი × კატეგორია |
| `margins=True` | ჯამების სტრიქონი/სვეტი | "All" |
| `melt` | wide → long | წლების სვეტები → სტრიქონები |

---

## შეამოწმე ცოდნა

1. რა განსხვავებაა `concat`-სა და `merge`-ს შორის? როდის რომელი?
2. რას აკეთებს `ignore_index=True` და რატომ ხშირად გვჭირდება?
3. `pivot_table`-ში რას განსაზღვრავს `index`, `columns`, `values`, `aggfunc`?
4. როგორ დავამატო ჯამების სტრიქონი/სვეტი pivot-ში?
5. რა განსხვავებაა `pivot_table`-სა და `groupby().unstack()`-ს შორის?
6. როდის გამოგადგება `melt` (wide → long)?

---

**შემდეგი ლექცია (ოთხშაბათი):** Method chaining (ოპერაციების ჯაჭვი) და `df.plot()` სწრაფი ვიზუალიზაციისთვის.
