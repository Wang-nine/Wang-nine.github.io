---
title: "14 离散方差：均值相同，波动可以不同"
published: 2026-12-14
description: "用两个均值相同的分布比较方差，计算各个结果对波动的贡献。"
image: ''
tags: ["LLM", "NumPy", "数学基础", "概率", "方差"]
category: "LLM 学习"
draft: false
lang: zh_CN
slug: "llm-math-numpy-14"
---

期望描述平均水平。**方差（variance）是平方偏差的期望**：先看每个结果离均值多远，再考虑它有多常出现。

$$
\mu=\sum_i p_i x_i,\qquad
\operatorname{Var}(X)=\sum_i p_i(x_i-\mu)^2
$$

```text
结果和概率 (K,) → 期望 ()
结果减期望 → 偏差 (K,) → 平方 (K,) → 与概率做点积 → 方差 ()
```

| 分布 | 结果 | 概率 | 期望 | 方差 |
| --- | --- | --- | ---: | ---: |
| A | 0、2、5 | 0.3、0.5、0.2 | 2 | 3 |
| B | 1、2、3 | 0.25、0.5、0.25 | 2 | 0.5 |

A 中结果 5 的概率只有 0.2，但它离均值 3 个单位。仅这一项就贡献 `0.2 × 3² = 1.8`，超过 B 的全部方差。

- 直接平均带符号的偏差会相互抵消；平方后各项贡献非负。
- 概率和已经是 1，不再除以 `K`。若结果以元计，方差单位是元²。

[OpenStax §4.2](https://openstax.org/books/introductory-statistics-2e/pages/4-2-mean-or-expected-value-and-standard-deviation) · [上一课：离散期望](/posts/llm-math-numpy-13/)

## 附录：教师示范代码快照

本次按学生明确请求补写方差程序（L4），不计学生独立实现。原文件 为唯一编辑源，快照不自动同步。

```python
r'''
Author: Wang-nine Wang-nine@users.noreply.github.com
Date: 2026-11-19 14:53:37
LastEditors: Wang-nine Wang-nine@users.noreply.github.com
LastEditTime: 2026-12-14 11:52:01
'''
import numpy as np

def main():
    #error test
    test_variance(np.array([]), np.array([]))
    test_variance(np.array([[0], [1]]), np.array([[0.5, 0.5]]))
    test_variance(np.array([0, 1, 2]), np.array([0.5, 0.5]))
    test_variance(np.array([np.inf]), np.array([1]))
    test_variance(np.array([0, 1, 2]), np.array([-0.1, 0.5, 0.6]))
    test_variance(np.array([0, 1, 2]), np.array([0.5, 0.5, 0.5]))
    #example test
    test_variance(np.array([0, 2, 5]), np.array([0.3, 0.5, 0.2]), 3.0)
    test_variance(np.array([1, 2, 3]), np.array([0.25, 0.5, 0.25]), 0.5)
    test_variance(np.array([-2, 4]), np.array([0.75, 0.25]), 6.75)

def fmt(a: np.ndarray) -> str:
    return np.array2string(a, precision=3, floatmode="fixed", separator=", ")

def test_variance(values: np.ndarray, probs: np.ndarray, expected: float | None = None) -> None:
    # None means this case should raise ValueError
    try:
        res = variance(values, probs)
    except ValueError as e:
        if expected is not None:
            raise
        print(e)
        return

    if expected is None:
        raise AssertionError("expected a ValueError for invalid input")
    print(f"the variance of {fmt(values)} and {fmt(probs)} is {res}")
    if not np.isscalar(res) or not np.isclose(res, expected, atol=1e-8, rtol=0):
        raise AssertionError(f"expected {expected}, got {res}")

def variance(values: np.ndarray, probs: np.ndarray) -> float:
    mean = expectation_vectorized(values, probs)
    squared_deviation = (values - mean) ** 2
    return float(squared_deviation @ probs)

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
