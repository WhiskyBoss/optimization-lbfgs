# L-BFGS 最佳化 L-BFGS Optimization

有限記憶 BFGS 實驗室（單檔 `index.html`，零外部相依，繁體中文介面）。

- L-BFGS 雙迴圈遞迴（two-loop recursion）、完整 BFGS、最速下降法（GD）三方對照
- 強 Wolfe 線搜尋（Nocedal & Wright bracketing + zoom），解析梯度
- 函數：Rosenbrock、旋轉病態二次型（可調條件數 κ）、Beale、Himmelblau
- 等高線路徑圖＋log 收斂曲線＋迭代/函數評估統計表

誠實標示：核心為一般 n 維向量實作，視覺化為二維；非凸函數僅保證駐點。

免責聲明：非營利教育用途，僅供學習示範，不構成投資或工程建議。
