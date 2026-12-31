# ლექცია: მოდული 2 — სწრაფი გამეორება (Rapid Review)

**კვირა 10 | ოთხშაბათი | 18:00–20:00 (2 სთ)**
**გამეორება: ~1 სთ | პრაქტიკა: ~1 სთ (შერეული ნაკრები 36)**

---

## კვირის განრიგი — კვირა 10

| დღე | თემა | სავარჯიშო |
|-----|------|-----------|
| ორშაბათი (3სთ) | პრაქტიკა I — სრული ანალიზი | ნაკრები 34 |
| სამშაბათი (3სთ) | პრაქტიკა II — სრული ანალიზი | ნაკრები 35 |
| **ოთხშაბათი (2სთ)** | **→ მოდულ 2-ის გამეორება** | **ნაკრები 36 (შერეული)** |
| ხუთშაბათი (2სთ) | შეფასებისთვის მომზადება (timed) | — |

> ეს არის მოდულ 2-ის მთელი რუკა ერთ ფურცელზე — სწრაფი გამეორებისთვის შეფასებამდე. თითო თემა ერთ-ორ მაგალითში. გამოიყენეთ როგორც "cheat sheet".

---

## 1. ჩატვირთვა და ექსპლორაცია (კვირა 6)

```python
df = pd.read_csv("file.csv", encoding="latin-1")
df.shape            # (მწკრივები, სვეტები)
df.head()           # პირველი 5
df.info()           # ტიპები + non-null
df.describe()       # რიცხვითი სტატისტიკა
df["col"].value_counts()   # კატეგორიის სიხშირე
df["col"].nunique()        # უნიკალურთა რაოდენობა
```

**"გაცნობის რიტუალი":** `shape` → `head()` → `info()` → `describe()` → `value_counts()`.

---

## 2. შერჩევა (კვირა 6)

```python
df["col"]                   # Series
df[["c1", "c2"]]            # DataFrame
df.iloc[0:3, 0:2]           # პოზიცია (ზედა საზღვარი არ შედის)
df.loc[0:3, "col"]          # label (ზედა საზღვარი შედის!)
df.loc[df["x"] > 5, "col"]  # პირობა + სვეტი
```

---

## 3. სვეტები და დახარისხება (კვირა 6)

```python
df["new"] = df["a"] / df["b"]           # გამოთვლილი სვეტი
df["flag"] = np.where(df["x"] > 0, "+", "-")
df = df.rename(columns={"old": "new"})
df = df.drop(columns=["x"])
df.sort_values("col", ascending=False)
df.nlargest(5, "col")
```

---

## 4. ფილტრაცია (კვირა 7)

```python
df[df["x"] > 5]
df[(df["a"] > 1) & (df["b"] < 9)]       # & | ~ ფრჩხილებით!
df[df["c"].isin(["A", "B"])]
df[df["x"].between(1, 9)]
df.query("x > 5 and y < 9")
```

> **ოქროს წესი:** `&`/`|`/`~`, არა `and`/`or`/`not`. ყოველი პირობა ფრჩხილებში.

---

## 5. გარდაქმნა და ტექსტი (კვირა 7)

```python
df["col"].apply(func)                   # ფუნქცია ელემენტზე
df.apply(lambda r: ..., axis=1)         # მწკრივზე
df["r"].map({"A": "ა"})                 # ჩანაცვლება
df["name"].str.strip().str.lower()      # ტექსტი
df["name"].str.split().str[0]           # პირველი სიტყვა
```

---

## 6. ტიპები და თარიღები (კვირა 7)

```python
df["x"] = df["x"].astype(float)
df["x"] = pd.to_numeric(df["x"], errors="coerce")   # ცუდი → NaN
df["d"] = pd.to_datetime(df["d"])
df["year"] = df["d"].dt.year
df["days"] = (df["d2"] - df["d1"]).dt.days
```

---

## 7. ხარვეზები (კვირა 8)

```python
df.isna().sum()                         # რამდენი თითო სვეტში
df = df.dropna(subset=["col"])          # წაშლა
df["x"] = df["x"].fillna(df["x"].median())   # შევსება
df["c"] = df["c"].fillna("უცნობი")      # კატეგორია
```

> **წესი:** ჯერ გაზომე (`isna().sum()`), მერე გადაწყვიტე (წაშლა/შევსება), დაასაბუთე.

---

## 8. GroupBy (კვირა 8)

```python
df.groupby("r")["s"].mean()
df.groupby(["r", "c"])["s"].sum()
df.groupby("r").agg(total=("s","sum"), avg=("p","mean"))
df.groupby("r")["s"].transform("mean")  # იგივე ზომა
df.groupby("r").filter(lambda g: len(g) >= 3)
```

> **Split → Apply → Combine.** `agg` ამცირებს, `transform` ინარჩუნებს ფორმას, `filter` ჯგუფებს ფილტრავს.

---

## 9. გაერთიანება და ფორმა (კვირა 9)

```python
pd.merge(a, b, on="key", how="left")    # inner/left/right/outer
pd.concat([df1, df2], ignore_index=True)
df.pivot_table(index="r", columns="c", values="s", aggfunc="sum")
df.melt(id_vars="r", var_name="year", value_name="s")
```

> **merge vs concat:** merge გასაღებით (გვერდი-გვერდ), concat დაწყობით (ერთმანეთზე).

---

## 10. Chaining და გრაფიკები (კვირა 9)

```python
(df.query("s > 100")
   .groupby("r")
   .agg(total=("s","sum"))
   .sort_values("total", ascending=False)
   .reset_index())

df.groupby("r")["s"].sum().plot(kind="bar")
df["s"].plot(kind="hist")
```

---

## გავრცელებული შეცდომების სია (გაიმეორე!)

| შეცდომა | სწორი |
|---|---|
| `df[cond1 and cond2]` | `df[(cond1) & (cond2)]` |
| `df.iloc[0:3]` ≡ `df.loc[0:3]` | iloc 3 მწკრივი, loc 4 (ზედა შედის) |
| `df["name"].lower()` | `df["name"].str.lower()` |
| `df["x"] == np.nan` | `df["x"].isna()` |
| `df.sort_values(...)` (ცვლილების გარეშე) | `df = df.sort_values(...)` |
| `df.drop(..., inplace=True)` + მინიჭება | ერთი ან მეორე |
| `df.groupby("r").mean()` ყველა სვეტზე | `df.groupby("r")["s"].mean()` |

---

## შეფასების ფორმატი (ხვალ ვივარჯიშებთ)

პრაქტიკული ამოცანა: ჩატვირთე → გაწმინდე (ხარვეზები, ტიპები) → გაფილტრე/დაალაგე → `groupby`/`merge` → pivot-შეჯამება → ექსპორტი. ფასდება **სისწორე, ლოგიკა და ინტერპრეტაცია**, არა დამახსოვრება.

---

**შემდეგი (ხუთშაბათი):** შეფასებისთვის მომზადება — სრული ანალიზის timed სიმულაცია.
