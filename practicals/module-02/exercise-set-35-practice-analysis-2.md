# სავარჯიშო ნაკრები 35 — სრული ანალიზი II (3სთ პრაქტიკა)

## ინსტრუქცია
- მეორე სრული ანალიზი, ფოკუსი: **method chaining** და **ინტერპრეტაცია**
- თითო პასუხი ერთ ჯაჭვად დაწერე (სადაც შესაძლებელია) + დასკვნა Markdown-ში
- იმუშავე Jupyter Notebook-ში, დამოუკიდებლად

> **მონაცემები (ორი ცხრილი — გაყიდვები + თანამშრომლები):**
> ```python
> import pandas as pd
> import numpy as np
>
> sales = pd.DataFrame({
>     "sale_id":   range(1, 16),
>     "rep_id":    [1,2,3,1,2,3,1,4,2,3,4,1,2,4,3],
>     "date":      pd.to_datetime(["2018-01-05","2018-01-20","2018-02-10","2018-02-25","2018-03-15",
>                                  "2018-03-30","2018-04-12","2018-04-28","2018-05-10","2018-05-22",
>                                  "2018-06-05","2018-06-18","2018-07-01","2018-07-15","2018-08-02"]),
>     "product":   ["A","B","A","C","B","A","C","B","A","C","A","B","C","A","B"],
>     "amount":    [500, 300, 450, 1200, 280, 520, 990, 310, 470, 1050, 600, 290, 880, 540, 320],
> })
> reps = pd.DataFrame({
>     "rep_id": [1, 2, 3, 4],
>     "name":   ["ანა","გიორგი","ნინო","ლუკა"],
>     "team":   ["Blue","Red","Blue","Red"],
> })
> ```

---

## ამოცანა 1 — ჯამური გაყიდვა თითო წარმომადგენელზე
merge + groupby. ვინ არის ტოპი?

## ამოცანა 2 — გუნდების შედარება
method chain: merge → `groupby("team")` → ჯამური და საშუალო `amount`.

## ამოცანა 3 — პროდუქტის მიქსი
`pivot_table`: `index="team"`, `columns="product"`, `values="amount"`, `aggfunc="sum"`, `margins=True`.

## ამოცანა 4 — თვიური ტრენდი
შექმენი `month` (`date.dt.month`), გამოთვალე ჯამური `amount` თვეების მიხედვით. იზრდება?

## ამოცანა 5 — დიდი გარიგებები
method chain: გაფილტრე `amount > 800` → merge reps → აჩვენე `name`, `team`, `amount`, დალაგებული კლებადობით.

## ამოცანა 6 — წარმომადგენლის პროფილი
თითო `name`-ზე: გაყიდვების რაოდენობა, ჯამი, საშუალო, მაქსიმუმი (named `agg`).

## ამოცანა 7 — გუნდის წილი
`transform`-ით გამოთვალე თითო გაყიდვის წილი (%) თავისი გუნდის ჯამში.

## ამოცანა 8 — დასკვნები
დაწერე 4–5 დაკვირვება: ტოპ წარმომადგენელი, ტოპ გუნდი, ტოპ პროდუქტი, ტრენდი.

---

<details>
<summary>პასუხები (ჩონჩხი)</summary>

### ამოცანა 1
```python
full = sales.merge(reps, on="rep_id")
full.groupby("name")["amount"].sum().sort_values(ascending=False)
# ანა (rep 1): 500+1200+990+290 = 2980  ← ტოპი
# ნინო (rep 3): 450+520+1050+320 = 2340
# გიორგი (rep 2): 300+280+470+880 = 1930
# ლუკა (rep 4): 310+600+540 = 1450
```

### ამოცანა 2
```python
(sales.merge(reps, on="rep_id")
      .groupby("team")
      .agg(total=("amount","sum"), avg=("amount","mean")))
```

### ამოცანა 3
```python
full = sales.merge(reps, on="rep_id")
full.pivot_table(index="team", columns="product", values="amount",
                 aggfunc="sum", margins=True)
```

### ამოცანა 4
```python
sales["month"] = sales["date"].dt.month
sales.groupby("month")["amount"].sum()
```

### ამოცანა 5
```python
(sales[sales["amount"] > 800]
 .merge(reps, on="rep_id")
 [["name","team","amount"]]
 .sort_values("amount", ascending=False))
# დიდი გარიგებები: 1200, 1050, 990, 880 (პროდუქტი C ჭარბობს)
```

### ამოცანა 6
```python
(sales.merge(reps, on="rep_id")
      .groupby("name")
      .agg(deals=("amount","count"),
           total=("amount","sum"),
           avg=("amount","mean"),
           best=("amount","max")))
```

### ამოცანა 7
```python
full = sales.merge(reps, on="rep_id")
full["team_pct"] = full["amount"] / full.groupby("team")["amount"].transform("sum") * 100
```

### ამოცანა 8
დასკვნების მაგალითი:
- პროდუქტი C-ის გარიგებები ყველაზე მსხვილია (990, 1200, 1050, 880).
- გუნდი Blue-ს (ანა+ნინო) vs Red-ს (გიორგი+ლუკა) — შეადარე ჯამური გაყიდვა.
- ანა ლიდერობს ჯამური გაყიდვით (2980); გუნდი Blue (5320) > Red (3380).

> ზუსტი რიცხვები თვითონ გაუშვი და დაადასტურე.

</details>
