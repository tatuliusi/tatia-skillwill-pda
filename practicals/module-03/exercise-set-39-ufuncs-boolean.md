# სავარჯიშო ნაკრები 39 — ufuncs და boolean მასივები

## ინსტრუქცია
- ამოხსენით ამოცანები რიგითობის მიხედვით
- 🟢 = მარტივი, 🟡 = საშუალო, 🔴 = რთული
- იმუშავეთ Jupyter Notebook-ში; `import numpy as np`

> **ნიმუში მონაცემები:**
> ```python
> import numpy as np
> a = np.array([1, 4, 9, 16, 25])
> scores = np.array([85, 42, 91, 67, 30, 78, 55, 88])
> grid = np.array([[1, 2, 3], [4, 5, 6]])
> ```

---

## 🟢 მარტივი

### ამოცანა 1
გამოთვალე `a`-ს ყველა ელემენტის კვადრატული ფესვი (`np.sqrt`).

### ამოცანა 2
გამოთვალე `scores`-ის საშუალო, მედიანა, მაქსიმუმი, მინიმუმი.

### ამოცანა 3
გამოთვალე `scores`-ის სტანდარტული გადახრა (`np.std`).

### ამოცანა 4
`scores > 50` — დაბეჭდე boolean მასივი.

### ამოცანა 5
ამოიღე `scores`-დან მხოლოდ 50-ზე მეტი ქულები.

---

## 🟡 საშუალო

### ამოცანა 6
დათვალე, რამდენმა სტუდენტმა ჩააბარა (`scores >= 50`). (მინიშნება: `np.sum(bool)`.)

### ამოცანა 7
რა წილმა ჩააბარა (პროცენტებად)?

### ამოცანა 8
`np.where`-ით შექმენი მასივი "ჩააბარა"/"ვერ ჩააბარა" `scores`-ისთვის.

### ამოცანა 9
`grid`-ზე: გამოთვალე ჯამი `axis=0` (სვეტებზე) და `axis=1` (მწკრივებზე).

### ამოცანა 10
`np.any` და `np.all`: არის თუ არა `scores`-ში 90-ზე მეტი? ყველა დადებითია?

---

## 🔴 რთული

### ამოცანა 11
`scores`-ს დაუმატე პირობითი კატეგორია `np.where`-ით: `>=80`→"A", `>=50`→"B", დანარჩენი→"F". (ჩადგმული `np.where`.)

### ამოცანა 12
აღწერითი სტატისტიკა: `scores`-ისთვის გამოთვალე 25-ე, 50-ე, 75-ე პროცენტილი (`np.percentile`). რამდენი ქულაა Q1-სა და Q3-ს შორის (IQR შუალედში)?

---

<details>
<summary>პასუხები</summary>

### ამოცანა 1
```python
np.sqrt(a)       # [1. 2. 3. 4. 5.]
```

### ამოცანა 2
```python
print(np.mean(scores), np.median(scores), np.max(scores), np.min(scores))
# mean = 67.0, median = 72.5, max = 91, min = 30
```

### ამოცანა 3
```python
np.std(scores)
```

### ამოცანა 4
```python
scores > 50
# [True False True True False True True True]
```

### ამოცანა 5
```python
scores[scores > 50]     # [85 91 67 78 55 88]
```

### ამოცანა 6
```python
np.sum(scores >= 50)    # 6
```

### ამოცანა 7
```python
(scores >= 50).mean() * 100    # 75.0 (%)
```

### ამოცანა 8
```python
np.where(scores >= 50, "ჩააბარა", "ვერ ჩააბარა")
```

### ამოცანა 9
```python
grid.sum(axis=0)     # [5 7 9] — სვეტებზე
grid.sum(axis=1)     # [6 15]  — მწკრივებზე
```

### ამოცანა 10
```python
np.any(scores > 90)      # True (91)
np.all(scores > 0)       # True
```

### ამოცანა 11
```python
np.where(scores >= 80, "A",
         np.where(scores >= 50, "B", "F"))
# [A F A B F B B A]
```

### ამოცანა 12
```python
q1 = np.percentile(scores, 25)
q2 = np.percentile(scores, 50)
q3 = np.percentile(scores, 75)
print(q1, q2, q3)
iqr_count = np.sum((scores >= q1) & (scores <= q3))
print(iqr_count)
# IQR = q3 - q1; რამდენი ქულა ხვდება [Q1, Q3] შუალედში
```

</details>
