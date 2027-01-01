# პრაქტიკული გამოცდა — მოდული 3 (numpy + სტატისტიკა)

**ხანგრძლივობა:** 2 საათი
**გარემო:** Google Colab / Jupyter Notebook
**ჩაბარების სახე:** `.ipynb` ფაილი (ან Word, სადაც ჩასმულია კოდისა და output-ის screenshot-ები თითო ნაწილზე).

---

## რას ვამოწმებთ

ამ გამოცდამდე შევისწავლეთ:
- numpy მასივები: შექმნა, ფორმა, ინდექსირება, reshape, broadcasting
- ufuncs და ვექტორიზებული ოპერაციები
- აღწერითი სტატისტიკა: mean, median, std, var, percentile, argmin/argmax, cumsum, axis
- boolean masking: `&`, `|`, `~`, `count_nonzero`, `np.where`, `np.select`
- კორელაცია: `corrcoef`, ინტერპრეტაცია, კორელაცია ≠ მიზეზობრიობა
- ამონარიდები (IQR, z-ქულა), binning, შეწონილი საშუალო
- numpy + pandas ინტეგრაცია

**ერთი სრული სტატისტიკური ანალიზი.** ყველა მონაცემი კოდშია. ფასდება **გამოთვლის სისწორე და ინტერპრეტაცია ორივე.**

> ⚠️ ყოველ რიცხვს თან სდევს ახსნა. მხოლოდ რიცხვი — ნახევარი ქულა.

---

## მონაცემები

```python
import numpy as np

# ონლაინ კურსის 40 სტუდენტის მონაცემი
rng = np.random.default_rng(2027)
study_hours = rng.integers(2, 40, 40)                         # სწავლის საათები
quiz_score  = np.clip(study_hours * 2 + rng.normal(0, 8, 40), 0, 100).round()
final_score = np.clip(quiz_score * 0.8 + rng.normal(10, 6, 40), 0, 100).round()
age         = rng.integers(18, 50, 40)
```

---

## ნაწილი A — აღწერითი სტატისტიკა (20 ქულა)

1. `study_hours`-ისთვის გამოთვალე: საშუალო, მედიანა, std, მინ, მაქს, Q1, Q3, IQR.
2. `final_score`-ისთვის იგივე.
3. **ინტერპრეტაცია:** `final_score`-ში საშუალო და მედიანა ახლოსაა თუ შორს? რას ამბობს ეს ასიმეტრიაზე?

---

## ნაწილი B — boolean ანალიზი (20 ქულა)

1. რამდენმა სტუდენტმა ჩააბარა ფინალი (`final_score >= 60`)? რა წილმა?
2. ამოიღე იმ სტუდენტების `study_hours`, ვინც ფინალი ჩააბარა.
3. რამდენი სტუდენტი სწავლობდა 20+ საათს **და** მიიღო 70+ ფინალზე? (`&`)
4. `np.where`-ით შექმენი მასივი "ჩააბარა"/"ვერ" `final_score`-ისთვის.

---

## ნაწილი C — კორელაცია (20 ქულა)

1. გამოთვალე კორელაცია `study_hours`↔`quiz_score`.
2. გამოთვალე კორელაცია `quiz_score`↔`final_score`.
3. გამოთვალე კორელაცია `age`↔`final_score`.
4. **ინტერპრეტაცია:** დაახასიათე თითო (ძალა + მიმართულება). რომელია ყველაზე ძლიერი? დაწერე ერთი წინადადება, რატომ **არ** ნიშნავს `age`↔`final_score` კავშირი (ან მისი არარსებობა) მიზეზობრიობას.

---

## ნაწილი D — ამონარიდები და კატეგორიზაცია (25 ქულა)

1. IQR მეთოდით იპოვე ამონარიდები `final_score`-ში (თუ არსებობს).
2. გამოთვალე `study_hours`-ის z-ქულები; იპოვე სტუდენტები |z| > 2-ით.
3. `np.select`-ით შექმენი შეფასების სვეტი `final_score`-ის მიხედვით: ≥90→"A", ≥75→"B", ≥60→"C", <60→"F".
4. დათვალე თითო შეფასების რაოდენობა (`np.unique(..., return_counts=True)`).

---

## ნაწილი E — ინტერპრეტაცია და დასკვნა (15 ქულა)

Markdown უჯრაში დაწერე **ანალიტიკური დასკვნა (5–7 წინადადება):**
- ტიპური სტუდენტი (ცენტრი)
- რამდენად განსხვავდებიან სტუდენტები (იფანტება)
- მთავარი კავშირი, რაც აღმოაჩინე
- ერთი კონკრეტული რეკომენდაცია კურსის გუნდს მონაცემის საფუძველზე

---

## შეფასების სქემა

| ნაწილი | თემა | ქულა |
|--------|------|------|
| A | აღწერითი სტატისტიკა | 20 |
| B | boolean ანალიზი | 20 |
| C | კორელაცია + ინტერპრეტაცია | 20 |
| D | ამონარიდები + `np.select` | 25 |
| E | დასკვნა | 15 |
| **ჯამი** | | **100** |

**გამსვლელი ზღვარი:** 60/100.
**ინტერპრეტაციის ქულა (A3 + C4 + E ≈ 35):** ახსნის გარეშე ამ ნაწილებში ქულა არ ირიცხება.

---

## წესები

1. პირველ Markdown უჯრაში — სახელი, გვარი, თარიღი.
2. ყოველი ნაწილი ცალკე განყოფილებად, სათაურით.
3. Kernel → Restart & Run All — შეცდომის გარეშე.
4. seed არ შეცვალო (`2027`) — შედეგი გამეორებადი უნდა იყოს.
5. ვექტორიზაცია ამჯობინე ციკლს სადაც შესაძლებელია.

---

<details>
<summary>გასაღები და შეფასების მითითებები (მენტორისთვის)</summary>

```python
import numpy as np
rng = np.random.default_rng(2027)
study_hours = rng.integers(2, 40, 40)
quiz_score  = np.clip(study_hours * 2 + rng.normal(0, 8, 40), 0, 100).round()
final_score = np.clip(quiz_score * 0.8 + rng.normal(10, 6, 40), 0, 100).round()
age         = rng.integers(18, 50, 40)

# A
def stats(a):
    q1, q3 = np.percentile(a, [25, 75])
    return dict(mean=round(a.mean(),1), median=float(np.median(a)),
                std=round(a.std(),1), q1=float(q1), q3=float(q3), iqr=float(q3-q1))
print(stats(study_hours)); print(stats(final_score))

# B
passed = final_score >= 60
print(passed.sum(), round(passed.mean()*100,1))
print(study_hours[passed])
print(np.count_nonzero((study_hours >= 20) & (final_score >= 70)))

# C
print(round(np.corrcoef(study_hours, quiz_score)[0,1], 3))   # ძლიერი დადებითი
print(round(np.corrcoef(quiz_score, final_score)[0,1], 3))   # ძლიერი დადებითი
print(round(np.corrcoef(age, final_score)[0,1], 3))          # სუსტი (შემთხვევითი)

# D
q1, q3 = np.percentile(final_score, [25, 75]); iqr = q3 - q1
print(final_score[(final_score < q1-1.5*iqr) | (final_score > q3+1.5*iqr)])
z = (study_hours - study_hours.mean()) / study_hours.std()
print(study_hours[np.abs(z) > 2])
cond = [final_score >= 90, final_score >= 75, final_score >= 60]
grade = np.select(cond, ["A", "B", "C"], default="F")
print(dict(zip(*np.unique(grade, return_counts=True))))
```

**შეფასების პრინციპები:**
- **A:** თითო სტატისტიკა +2–3 ქულა; ინტერპრეტაცია (A3) 5 ქულა.
- **B:** სწორი ნიღაბი/დათვლა; `&` ფრჩხილებით.
- **C:** სამი კორელაცია + ძალის სწორი დახასიათება; მიზეზობრიობის ახსნა.
  - მოსალოდნელი: `study_hours↔quiz_score` ძლიერი (~0.9), `quiz↔final` ძლიერი, `age↔final` სუსტი.
- **D:** IQR ფორმულა სწორი; `np.select` პირობების სწორი რიგით (მკაცრი ჯერ).
- **E:** დასკვნა მონაცემს ეყრდნობა, არა ზოგად ფრაზებს.

**ზოგადი:** `argmax`=ინდექსი, `corrcoef`=მატრიცა (`[0,1]`), `and`/`or` მასივზე — ტიპური შეცდომები, ქულის დაკლება.

</details>
