# algorithm

![矩陣鏈乘法的執行時間比較](docs/images/matrix-chain-multiplication.png)

## I. 專題簡介

使用 Python 實作常見演算法，透過實驗量測不同解法的執行時間，並繪製成折線圖來比較效率。主題包含搜尋演算法、費氏數列和矩陣鏈乘法。

## II. 技術與工具

* Python 3
* `matplotlib`：繪製執行時間的折線圖。
* `time`：量測執行時間。
* `random`：產生測試資料。
* Google Colab：線上執行 notebook，不需在本機安裝環境。

## III. 功能說明

### i. 功能總覽

| 主題 | 比較的方法 | 線上執行 |
|---|---|---|
| 時間複雜度 | 線性搜尋、二元搜尋、費氏搜尋 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/whsh99/algorithm/blob/main/time_complexity.ipynb) |
| 動態規劃 | 以遞迴與動態規劃計算費氏數列 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/whsh99/algorithm/blob/main/dynamic_programming.ipynb) |
| 矩陣鏈乘法 | 以暴力法與動態規劃找出最少的乘法次數 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/whsh99/algorithm/blob/main/matrix_chain_multiplication.ipynb) |

### ii. 檔案結構

```text
algorithm
├─ time_complexity.ipynb                # 搜尋演算法的執行時間比較
├─ dynamic_programming.ipynb            # 費氏數列的執行時間比較
├─ matrix_chain_multiplication.ipynb    # 矩陣鏈乘法的執行時間比較
└─ docs/images                          # 圖表
```

### iii. 實作說明

#### 1. 時間複雜度

`time_complexity.ipynb` 比較三種搜尋演算法。n 從 10 遞增至 1000，每次增加 10，每個 n 取 5 次執行時間的平均值。

| 方法 | 函式 | 時間複雜度 |
|---|---|---|
| 線性搜尋（Linear search） | `linear_search()` | O(n) |
| 二元搜尋（Binary search） | `binary_search()` | O(log n) |
| 費氏搜尋（Fibonacci search） | `fibonacci_search()` | O(log n) |

#### 2. 動態規劃

`dynamic_programming.ipynb` 計算費氏數列的第 n 項 F(n)，n 從 10 遞增至 100，每次增加 10。

| 方法 | 函式 | 時間複雜度 |
|---|---|---|
| 遞迴（Recursive） | `fib_r()` | O(2ⁿ) |
| 動態規劃（Dynamic programming） | `fib_dp()` | O(n) |

遞迴的執行時間會隨 n 急遽增加，因此只量測到 n = 50。動態規劃會保留先前算過的結果，n = 100 時仍可立即得到答案。

#### 3. 矩陣鏈乘法

`matrix_chain_multiplication.ipynb` 計算一連串矩陣相乘時，最少需要幾次純量乘法。矩陣的個數從 2 開始遞增，直到暴力法的單次執行時間達到 5 分鐘為止。

| 方法 | 函式 | 時間複雜度 |
|---|---|---|
| 暴力法（Brute force） | `bfMatrixChainMCL()` | O(3ⁿ) |
| 動態規劃（Dynamic programming） | `dpMatrixChainMCL()` | O(n³) |

在 20 個矩陣的測試中，暴力法花費超過 350 秒，動態規劃的執行時間則接近 0 秒。

## IV. 安裝與使用

### i. 系統需求

* 線上執行：Google 帳戶。
* 本機執行：Python 3、Jupyter Notebook 和 `matplotlib`。

### ii. 安裝與執行

線上執行：

1. 在[功能總覽](#i-功能總覽)選擇主題，按下「Open in Colab」。
2. 登入 Google 帳戶。
3. 執行程式。

本機執行：

1. 下載此專案，並進入專案資料夾。
2. 安裝套件並開啟 Jupyter Notebook：

    ```bash
    pip install notebook matplotlib
    jupyter notebook
    ```

3. 開啟要執行的 `.ipynb` 檔案，並執行程式。

### iii. 操作說明

* 每個 notebook 執行完後，會在程式下方顯示折線圖。
* `dynamic_programming.ipynb` 需要較長的時間，其中遞迴計算 F(50) 在 Colab 約需 1.5 小時。若只想快速查看結果，可以將程式中的 `n <= 50` 改為 `n <= 30`。
* `matrix_chain_multiplication.ipynb` 會執行到暴力法的單次時間達到 5 分鐘才停止，總執行時間會更長。
