# figures · 两张图的生成方式

仓库里不放截图，放**可复现的图**：数据写在脚本里，任何人 `python fig.py` 就能得到同一张图。

## 图 1 · 因子定位图（ICIR × 第 10 组超额）

目的：一眼看出哪几只因子在“右上角”（既稳定、又能落到收益端）。

```python
# fig1.py
import matplotlib.pyplot as plt
plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei"]
plt.rcParams["axes.unicode_minus"] = False

data = {                      # 早段口径 2021/09-2023/09
    "f1_chrom_rc25": (0.7118, 0.1610),
    "s7_liq_corr":   (0.7787, 0.2481),
    "s7_pe_vol":     (0.5500, 0.2395),   # ICIR 取区间中值，正式版请替换为平台实际值
    "s12_m_dev45":   (0.5500, 0.1714),   # 同上
}
fig, ax = plt.subplots(figsize=(6, 4.2), dpi=200)
for k, (x, y) in data.items():
    ax.scatter(x, y * 100, s=42, c="#111")
    ax.annotate(k, (x, y * 100), textcoords="offset points", xytext=(6, 4), fontsize=8)
ax.set_xlabel("ICIR")
ax.set_ylabel("第 10 组年化超额（%）")
ax.set_title("Factor map · 早段 2021/09-2023/09", fontsize=10, loc="left")
for s in ("top", "right"):
    ax.spines[s].set_visible(False)
ax.grid(alpha=.15)
fig.tight_layout()
fig.savefig("fig1_factor_map.png")
```

> **注意**：`s7_pe_vol` / `s12_m_dev45` 的 ICIR 是区间中值占位，正式发布前必须换成平台上的实际值，否则就是编数据。

## 图 2 · 换手–净超额曲线

目的：证明你懂“alpha 是扣完成本剩下的东西”。

```python
# fig2.py
import numpy as np, matplotlib.pyplot as plt
gross = 0.2481           # s7_liq_corr 毛超额
cost  = 0.0010           # 单边 0.10%
t = np.linspace(0.05, 0.60, 56)          # 单期双边换手
net_daily  = gross - t * 244 * cost
net_weekly = gross - t * 52  * cost
plt.figure(figsize=(6, 4), dpi=200)
plt.plot(t * 100, net_daily * 100, label="Daily (244/yr)")
plt.plot(t * 100, net_weekly * 100, label="Weekly (52/yr)")
plt.axhline(0, lw=.8, c="k")
plt.xlabel("Turnover per rebalance (%)"); plt.ylabel("Net excess (%)")
plt.legend(frameon=False); plt.grid(alpha=.15)
plt.tight_layout(); plt.savefig("fig2_turnover_net.png")
```

## 放到哪里

1. 图导出后放进本目录（`figures/`）。
2. README 第 2 节表格下方插两行：
   `![factor map](figures/fig1_factor_map.png)`
   `![turnover](figures/fig2_turnover_net.png)`
3. 两张就够。做十张会稀释重点。
