# PoI‑OCR 研究参考文献リスト：物理的知能と幾何学的共鳴の基盤

本資料は、物理的共鳴に基づく文字識別（PoI‑OCR）の理論的背景を支える主要文献の概要と、本研究への貢献をまとめたものである。

全ての実験リソース（ソースコード、ログ、解析済み文献データ）は、以下の GitHub リポジトリで公開されている。
**Repository:** [https://github.com/aikenkyu001/PoI_OCR](https://github.com/aikenkyu001/PoI_OCR)
**DOI:** [https://doi.org/10.5281/zenodo.19689520](https://doi.org/10.5281/zenodo.19689520)

---

## 1. 物理的知能（Physical Intelligence / PoI 哲学）

### **Causal entropic forces**
*   **Source**: Wissner-Gross, A. D., & Freer, C. E. (2013). *Physical Review Letters*.
*   **概要**: 知能を「将来の行動の選択肢（エントロピー）を最大化するように働く物理的な力」として定義。
*   **PoIへの貢献**: 知能を統計的推論ではなく物理法則の帰結として捉える路線の理論的支柱。本研究における「構造慣性」の概念と親和性が高い。

### **The free-energy principle: a unified brain theory?**
*   **Source**: Friston, K. (2010). *Nature Reviews Neuroscience*.
*   **概要**: 脳は自己組織化システムとして「自由エネルギー（驚き/予測誤差）」を最小化するように動作するという原理。
*   **PoIへの貢献**: PoI resonance における「場の整合性」の概念を生物学的・物理的に正当化する。文字の場 $K$ と入力場 $\Omega$ の共鳴は、自由エネルギーの最小化状態に対応する。

### **The Physics of Intelligence**
*   **Source**: Escultura, E. E. (2012). *Journal of Education and Learning* (formerly Applied Math).
*   **概要**: 数学的物理学の延長として知能を物理的状態転移として議論。
*   **PoIへの貢献**: 「知能の物理学」という名称および概念の先駆的提示。PoI理論の歴史的背景を補強。

### **Physics of Intelligence: A Geometric Approach to Information Processing**
*   **Source**: Miyata, F. (2026). *Internal Research Monograph*.
*   **DOI**: [https://doi.org/10.5281/zenodo.19659376](https://doi.org/10.5281/zenodo.19659376)
*   **概要**: 知性を場の構造と共鳴として定式化する PoI 理論の決定本。
*   **PoIへの貢献**: 本研究（PoI‑OCR）の直接的な理論基盤。構造場 K、入力場 Ω、交換子ロック、三体相互作用などの核心概念を定義。

---

## 2. 数学的基盤（多様体学習・スペクトル解析）

### **Laplacian eigenmaps for dimensionality reduction and data representation**
*   **Source**: Belkin, M., & Niyogi, P. (2003). *Neural Computation*.
*   **概要**: グラフ・ラプラシアンの固有値を用いて高次元データの低次元幾何構造（多様体）を抽出する手法。
*   **PoIへの貢献**: 文字の骨格から構成される構造場 $K$ の固有値スペクトル解析の直接的な数学的基盤。

### **Diffusion maps**
*   **Source**: Coifman, R. R., & Lafon, S. (2006). *Applied and Computational Harmonic Analysis*.
*   **概要**: 拡散プロセス（マルコフ連鎖）を用いてデータの多スケールな幾何学的距離を定義するフレームワーク。
*   **PoIへの貢献**: 距離行列 $D$ から構造場 $K$ を生成する際の指数カーネルの妥当性を証明。PoI‑OCR の局所・大域構造の同時評価を支える。

---

## 3. 物理的基礎（量子情報・交換子論）

### **Quantum Computation and Quantum Information (10th Anniv. Ed.)**
*   **Source**: Nielsen, M. A., & Chuang, I. L. (2010). *Cambridge University Press*.
*   **概要**: 量子力学と情報理論の標準的教科書。演算子、固有状態、交換子の理論を詳述。
*   **PoIへの貢献**: **Commutator Lock（交換子ロック）** の物理的意味（同時観測可能性＝構造の同一性）を支える演算子代数の基礎を提供。

---

## 4. OCR 既存技術・アルゴリズム（比較対象と前処理）

### **Attention is all you need**
*   **Source**: Vaswani, A., et al. (2017). *NeurIPS*.
*   **概要**: Transformer アーキテクチャの提案。現代の統計的 AI の中心技術。
*   **PoIへの貢献**: PoI‑OCR が対峙する「統計的・大規模学習アプローチ」の代表指標。PoI の「学習不要・低計算量」という優位性を際立たせるための比較対象。

### **TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models**
*   **Source**: Li, M., et al. (2021). *arXiv*.
*   **概要**: Transformer を OCR に適用した現在の SOTA（最高水準）モデル。
*   **PoIへの貢献**: 統計的手法の限界（回転不変性の欠如、膨大なパラメータ）を明示し、物理モデルによる Green AI としての PoI の価値を相対化する。

### **A fast parallel algorithm for thinning digital patterns**
*   **Source**: Zhang, T. Y., & Suen, C. Y. (1984). *CACM*.
*   **概要**: 二値画像からスケルトン（骨格）を抽出するための標準的な並列アルゴリズム。
*   **PoIへの貢献**: PoI‑OCR の前処理（`to_skeleton`）における位相抽出の正当性とロバスト性を保証する古典的基盤。

---
