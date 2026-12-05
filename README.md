<div align="center">

# 🔢 Python NumPy — Detailed Notes & Code Examples

### A complete, structured, and beginner-friendly guide to numerical computing with NumPy

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-orange?style=for-the-badge)

</div>

---

## 📖 About This Repository

This repository is a **topic-wise collection of Jupyter Notebooks on NumPy**, built while learning numerical computing from scratch to an ML-ready level. Every notebook focuses on **one core concept**, explained with:

- 📘 Clear definitions & Hinglish explanations
- ⚡ Quick reference tables for every function
- 💻 Clean, runnable code cells with outputs
- 🎯 "Yaad rakhne wali baat" — key points & common mistakes

Whether you're **starting out with NumPy** or **revising before an interview or project**, these notebooks give you both **conceptual clarity** and **practical code** in one place.

---

## 🗂️ Repository Structure

One notebook = one roadmap section. Open any notebook and run the cells top to bottom (`Shift + Enter`).

```
📦 Python-NumPy
 ┣ 📓 00_Roadmap.ipynb                             → Full NumPy roadmap (topic tree + notebook map)
 ┣ 📓 01_Introduction.ipynb                        → What is NumPy, why it's fast, first ndarray
 ┣ 📓 02_DataTypes.ipynb                           → dtype codes, astype(), int/float/bool/str types
 ┣ 📓 03_Numpy Array Initialization.ipynb          → zeros, ones, full, eye, arange, linspace, random
 ┣ 📓 04_Indexing & Slicing.ipynb                  → 1D / 2D / 3D indexing, negative index, slicing
 ┣ 📓 05_Copy & View.ipynb                         → copy vs view, base attribute, ravel vs flatten
 ┣ 📓 06_Reshaping Arrays.ipynb                    → reshape, -1 dimension, flatten, copy or view
 ┣ 📓 07_Joining & Spliting.ipynb                  → concatenate, stack, hstack, vstack, split
 ┣ 📓 08_Searching & Sorting.ipynb                 → where, searchsorted, sort, argsort
 ┣ 📓 09_Filtering Array.ipynb                     → boolean masks, multiple conditions, 2D filters
 ┣ 📓 10_Numpy Iteration.ipynb                     → loops over 1D/2D/3D, nditer, ndenumerate
 ┣ 📓 11_Numpy Important Functions.ipynb           → append, insert, delete, unique, clip & more
 ┣ 📓 12_Arithmetic Operations & Ufuncs.ipynb      → + − × ÷, power, mod, rounding, ufuncs
 ┣ 📓 13_Statistics in Numpy.ipynb                 → mean, median, std, percentile, IQR outliers
 ┣ 📓 14_Numpy Random.ipynb                        → seed, default_rng, choice, shuffle, distributions
 ┣ 📓 15_Set Operations & Logical Functions.ipynb  → unique, union, intersect, setdiff, any/all
 ┣ 📓 16_Handling Missing Values (NaN).ipynb       → nan & inf, nan-safe functions, cleaning
 ┣ 📓 17_File IO (Save & Load).ipynb               → save/load .npy .npz, savetxt, loadtxt, genfromtxt
 ┣ 📓 18_Structured Arrays & Datetime.ipynb        → structured / record arrays, datetime64
 ┣ 📓 19_Numpy for AIML.ipynb                      → broadcasting, vectorization, linalg, axis ops for ML
 ┣ 📄 gas_prices.csv                               → Sample CSV for the File I/O notebook
 ┣ 📄 requirements.txt                             → Libraries needed to run the notebooks
 ┗ 📜 README.md                                    → You are here 📍
```

---

## 📌 Topics Covered

<table>
<tr>
<td>

### 🏗️ Fundamentals
- ✅ What is NumPy & ndarray
- ✅ Data Types & `astype()`
- ✅ Array Initialization
- ✅ Indexing & Slicing
- ✅ Copy vs View

</td>
<td>

### 🔧 Array Manipulation
- ✅ Reshaping & Flattening
- ✅ Joining & Splitting
- ✅ Searching & Sorting
- ✅ Boolean Filtering
- ✅ Iteration & `nditer`

</td>
</tr>
<tr>
<td>

### 🧮 Math & Statistics
- ✅ Arithmetic & Universal Functions
- ✅ Statistics (mean, std, percentile)
- ✅ Random Module & `default_rng`
- ✅ Set & Logical Operations
- ✅ Handling NaN & Inf

</td>
<td>

### 🚀 Advanced & Real-World
- ✅ File I/O (`.npy`, `.npz`, CSV)
- ✅ Structured Arrays & Datetime
- ✅ Broadcasting & Vectorization
- ✅ Linear Algebra (`np.linalg`)
- ✅ NumPy for Machine Learning & AI

</td>
</tr>
</table>

---

## 📚 Notebook Index

| # | Notebook | What you'll learn |
|---|----------|-------------------|
| 00 | [`00_Roadmap`](00_Roadmap.ipynb) | Full NumPy roadmap (topic tree + notebook map) |
| 01 | [`01_Introduction`](01_Introduction.ipynb) | What is NumPy, why it's fast, first ndarray |
| 02 | [`02_DataTypes`](02_DataTypes.ipynb) | dtype codes, astype(), int/float/bool/str types |
| 03 | [`03_Numpy Array Initialization`](03_Numpy%20Array%20Initialization.ipynb) | zeros, ones, full, eye, arange, linspace, random |
| 04 | [`04_Indexing & Slicing`](04_Indexing%20%26%20Slicing.ipynb) | 1D / 2D / 3D indexing, negative index, slicing |
| 05 | [`05_Copy & View`](05_Copy%20%26%20View.ipynb) | copy vs view, base attribute, ravel vs flatten |
| 06 | [`06_Reshaping Arrays`](06_Reshaping%20Arrays.ipynb) | reshape, -1 dimension, flatten, copy or view |
| 07 | [`07_Joining & Spliting`](07_Joining%20%26%20Spliting.ipynb) | concatenate, stack, hstack, vstack, split |
| 08 | [`08_Searching & Sorting`](08_Searching%20%26%20Sorting.ipynb) | where, searchsorted, sort, argsort |
| 09 | [`09_Filtering Array`](09_Filtering%20Array.ipynb) | boolean masks, multiple conditions, 2D filters |
| 10 | [`10_Numpy Iteration`](10_Numpy%20Iteration.ipynb) | loops over 1D/2D/3D, nditer, ndenumerate |
| 11 | [`11_Numpy Important Functions`](11_Numpy%20Important%20Functions.ipynb) | append, insert, delete, unique, clip & more |
| 12 | [`12_Arithmetic Operations & Ufuncs`](12_Arithmetic%20Operations%20%26%20Ufuncs.ipynb) | + − × ÷, power, mod, rounding, ufuncs |
| 13 | [`13_Statistics in Numpy`](13_Statistics%20in%20Numpy.ipynb) | mean, median, std, percentile, IQR outliers |
| 14 | [`14_Numpy Random`](14_Numpy%20Random.ipynb) | seed, default_rng, choice, shuffle, distributions |
| 15 | [`15_Set Operations & Logical Functions`](15_Set%20Operations%20%26%20Logical%20Functions.ipynb) | unique, union, intersect, setdiff, any/all |
| 16 | [`16_Handling Missing Values (NaN)`](16_Handling%20Missing%20Values%20%28NaN%29.ipynb) | nan & inf, nan-safe functions, cleaning |
| 17 | [`17_File IO (Save & Load)`](17_File%20IO%20%28Save%20%26%20Load%29.ipynb) | save/load .npy .npz, savetxt, loadtxt, genfromtxt |
| 18 | [`18_Structured Arrays & Datetime`](18_Structured%20Arrays%20%26%20Datetime.ipynb) | structured / record arrays, datetime64 |
| 19 | [`19_Numpy for AIML`](19_Numpy%20for%20AIML.ipynb) | broadcasting, vectorization, linalg, axis ops for ML |

---

## ⚡ Quick Taste

```python
import numpy as np

marks = np.array([78, 92, 65, 88, 95])
print(marks.mean())          # 83.6
print(marks[marks > 80])     # [92 88 95]  ← boolean filtering
print(marks.reshape(1, 5))   # [[78 92 65 88 95]]
```

---

## 🎯 Why This Repository?

| Feature | Description |
|---|---|
| 📘 **Concept-first** | Every notebook starts with a clear explanation before the code |
| ⚡ **Quick reference** | Parameter / function tables at the top of each notebook |
| 🧩 **Real examples** | Marks, prices, images, sensor data — real-life arrays used throughout |
| 🧱 **Structured** | Numbered notebooks (00 → 19) follow the roadmap order |
| 🏆 **Project included** | Ends with a real-world project that uses everything learned |

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/mr-ankit-singh/Python-NumPy.git
   cd Python-NumPy
   ```

2. **Install the requirements**
   ```bash
   pip install -r requirements.txt
   ```

3. **Open the notebooks** in Jupyter or VS Code
   ```bash
   jupyter notebook
   ```

4. **Follow the numbering** (00 → 19) for a structured learning path, or jump directly to the topic you want to revise.

> 💡 GitHub renders notebooks directly — you can read every notebook (with outputs) right in the browser.

---

## 🧭 Recommended Learning Path

```
00_Roadmap → 01_Introduction → 02_DataTypes → 03_Initialization
     ↓                                          (basics)
04_Indexing → 05_Copy_View → 06_Reshaping → 07_Joining → 08_Searching
     ↓                                          (manipulation)
09_Filtering → 10_Iteration → 11_Functions → 12_Arithmetic → 13_Statistics
     ↓                                          (computation)
14_Random → 15_Set_Ops → 16_NaN → 17_File_IO → 18_Structured → 19_AIML
```

---

## 🔗 Related Repositories

| Repository | Topic |
|---|---|
| 🐼 **[Python-Pandas](https://github.com/mr-ankit-singh/Python-Pandas)** | Data analysis with Pandas |
| 📊 **[Python-Matplotlib](https://github.com/mr-ankit-singh/Python-Matplotlib)** | Data visualization with Matplotlib |
| 🎨 **[Python-Seaborn](https://github.com/mr-ankit-singh/Python-Seaborn)** | Statistical data visualization with Seaborn |

---

## 🏷️ Tech Stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![VS Code](https://img.shields.io/badge/-VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## 🤝 Contributing

Found a typo, mistake, or want to add a missing topic? Feel free to open an **Issue** or submit a **Pull Request** — contributions are always welcome!

---

## ⭐ Support

If these notes helped you understand NumPy better, consider giving this repo a **⭐ star** — it motivates further improvements and helps others discover it too.

---

<div align="center">

### 📚 Made with dedication while mastering NumPy from the ground up.

**Happy Learning! 🚀**

</div>
