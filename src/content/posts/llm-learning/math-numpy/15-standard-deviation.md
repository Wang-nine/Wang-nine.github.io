---
title: "15 标准差：用原来的单位描述波动"
published: 2026-12-14
description: "用配送时间解释标准差，比较平移、缩放和单位换算对波动的影响。"
image: ''
tags: ["LLM", "NumPy", "数学基础", "概率", "方差", "标准差"]
category: "LLM 学习"
draft: false
lang: zh_CN
slug: "llm-math-numpy-15"
---

方差衡量平方偏差的平均水平。若时间用分钟计，方差的单位是分钟²。开平方后，**标准差（standard deviation）**用分钟描述波动，便于与原始数值比较。

```text
结果 (K,) − 均值 () → 偏差 (K,) → 平方 → 按概率加权求和 → 方差 () → 开平方 → 标准差 ()
```

$$
\sigma_X=\sqrt{\operatorname{Var}(X)}
=\sqrt{\sum_i p_i(x_i-\mu)^2},\qquad \mu=\mathbb E[X]
$$

## 谁对方差贡献最大？

配送时间均值为 10 分钟。比较的是概率乘以平方偏差，不是单看概率。

| 时间（分钟） | 概率 | 平方偏差 | 方差贡献（分钟²） |
| ---: | ---: | ---: | ---: |
| 8 | 0.4 | 4 | 1.6 |
| 10 | 0.5 | 0 | 0 |
| 18 | 0.1 | 64 | 6.4 |

最常出现的 10 分钟恰好等于均值，贡献为 0。18 分钟出现最少，贡献却最大。方差为 8 分钟²，标准差约为 2.83 分钟。

## 平移、缩放与单位换算

$$
\begin{aligned}
Y &= aX+b \\
\mu_Y &= a\mu_X+b \\
Y-\mu_Y &= a(X-\mu_X) \\
\operatorname{Var}(Y) &= a^2\operatorname{Var}(X) \\
\sigma_Y &= |a|\sigma_X
\end{aligned}
$$

- 平移时均值和每个结果一起移动，偏差不变。
- 缩放时标准差乘以系数的绝对值。反号会翻转偏差，但不改变其大小。
- 换单位只改变表示方式，不改变实际稳定性。标准差为 0 当且仅当所有**正概率**结果都等于均值。

[OpenStax §4.2](https://openstax.org/books/introductory-statistics-2e/pages/4-2-mean-or-expected-value-and-standard-deviation) · [上一课：方差](/posts/llm-math-numpy-14/)

## 附录：本课代码快照

### std_check.py

原练习文件 沿用上课教师示范的期望与输入校验结构。以下为本课保存版本，不自动同步。

```python
'''
Author: Wang-nine Wang-nine@users.noreply.github.com
Date: 2026-11-19 14:53:37
LastEditors: Wang-nine Wang-nine@users.noreply.github.com
LastEditTime: 2026-12-14 19:57:07
'''
import numpy as np

def main():
    #error test
    test_standard_deviation(np.array([]), np.array([]))
    test_standard_deviation(np.array([[0], [1]]), np.array([[0.5, 0.5]]))
    test_standard_deviation(np.array([0, 1, 2]), np.array([0.5, 0.5]))
    test_standard_deviation(np.array([np.inf]), np.array([1]))
    test_standard_deviation(np.array([0, 1, 2]), np.array([-0.1, 0.5, 0.6]))
    test_standard_deviation(np.array([0, 1, 2]), np.array([0.5, 0.5, 0.5]))
    #example test
    test_standard_deviation(np.array([0, 2, 5]), np.array([0.3, 0.5, 0.2]), 3.0 ** 0.5)
    test_standard_deviation(np.array([5, 7, 10]), np.array([0.3, 0.5, 0.2]), 3.0 ** 0.5)
    test_standard_deviation(np.array([0, 4, 10]), np.array([0.3, 0.5, 0.2]), 12.0 ** 0.5)
    test_standard_deviation(np.array([0, -6, -15]), np.array([0.3, 0.5, 0.2]), 27.0 ** 0.5)

def fmt(a: np.ndarray) -> str:
    return np.array2string(a, precision=3, floatmode="fixed", separator=", ")

def test_standard_deviation(values: np.ndarray, probs: np.ndarray, std_deviation: float | None = None) -> None:
    # None means this case should raise ValueError
    try:
        res = standard_deviation(values, probs)
    except ValueError as e:
        if std_deviation is not None:
            raise
        print(e)
        return

    if std_deviation is None:
        raise AssertionError("expected a ValueError for invalid input")
    print(f"the standard deviation of {fmt(values)} and {fmt(probs)} is {res}")
    if not np.isscalar(res) or not np.isclose(res, std_deviation, atol=1e-8, rtol=0):
        raise AssertionError(f"standard deviation {std_deviation}, got {res}")

def standard_deviation(values: np.ndarray, probs: np.ndarray) -> float:
    mean = expectation_vectorized(values, probs)
    squared_deviation = (values - mean) ** 2
    return float(squared_deviation @ probs) ** 0.5

def expectation_vectorized(values: np.ndarray, probs: np.ndarray) -> float:
    expectation_before_check(values, probs)
    return float(values @ probs)

def expectation_before_check(values: np.ndarray, probs: np.ndarray) -> None:
    #error check
    if values.size == 0 or probs.size == 0:
        raise ValueError("pls make sure vector can not be empty!")
    if values.ndim != 1 or probs.ndim != 1:
        raise ValueError("pls make sure vector just have one dimension!")
    if values.size != probs.size:
        raise ValueError("pls make sure that values should has same size as probs!")
    if values.dtype.kind not in "iuf" or probs.dtype.kind not in "iuf":
        raise ValueError("values and probs must be real numbers")
    if np.any(np.isnan(values)) or np.any(np.isnan(probs)):
        raise ValueError("pls check vector should not contains any Nan element!")
    if np.any(np.isinf(values)) or np.any(np.isinf(probs)):
        raise ValueError("pls check vector should not contains any infinite element!")
    if not np.all(probs >= 0):
        raise ValueError("pls make sure the probs vector should not have negative elements!")
    if not np.isclose(probs.sum(), 1.0, atol=1e-8, rtol=0):
        raise ValueError("pls make sure the sum of the probs is 1!")

if __name__ == "__main__":
    main()
```

*本文于2026-12-14整理公开，日期为导入日期。*
