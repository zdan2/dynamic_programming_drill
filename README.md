ご提示いただいたチャット履歴（ChatGPTとのやり取り）を分析し、そこに含まれるすべてのオンラインジャッジ（AtCoder, LeetCode, Codeforces, USACO, HackerRank, AOJ）の良問を「一つにまとめ」、レベル別・テーマ別に再構築しました。

これが、DP初級の壁を越えて上級者になるための「最強の問題集ロードマップ」です。

---

## 【決定版】動的計画法（DP）最強ロードマップ＆厳選問題集
（AtCoder, LeetCode, Codeforces, USACO, HackerRank, AOJ 総合版）

### 学習の進め方（推奨）

1.  **レベル順に進める:** Lv.1から順に、各テーマの基礎を固めます。
2.  **「型」を意識する:** 各問題がどのDPパターン（ナップサック、区間DPなど）に分類されるかを強く意識します。
3.  **詰まったら:** 60分考えて分からなければ、解説（状態定義や遷移）を読みます。ただし、コードは見ずに自力で実装し、翌日もう一度解き直すことで定着させます。

---

### Lv.1：基礎の型（DPの設計と思考法）
**目標:** 1D/2D DP、ナップサック、LCSの「状態定義」「遷移」「初期値」「ループ順」を説明できる。

#### 1. 1D DP（配列DP・基本）
* **[LeetCode 70] Climbing Stairs** (基本の1D)
* **[LeetCode 746] Min Cost Climbing Stairs** (最小化)
* **[AtCoder EDPC A] Frog 1** (最小化)
* **[AtCoder EDPC B] Frog 2** (K項間遷移)
* **[LeetCode 53] Maximum Subarray** (Kadaneのアルゴリズム)
* **[Codeforces 455A] Boredom** (House Robber型)
* **[LeetCode 213] House Robber II** (輪環)

#### 2. 2D DP（グリッド・LCS）
* **[AtCoder EDPC H] Grid 1** (経路数え上げ)
* **[LeetCode 221] Maximal Square** (2Dグリッド)
* **[AtCoder EDPC F] LCS (Longest Common Subsequence)**
* **[LeetCode 1143] Longest Common Subsequence** (同上)
* **[AOJ ALDS1_10_C] LCS** (同上)

#### 3. ナップサックDP
* **[AtCoder EDPC D] Knapsack 1** (0-1 ナップサック)
* **[AOJ DPL_1_B] 0-1 Knapsack** (同上)
* **[AtCoder EDPC E] Knapsack 2** (価値と重さの入れ替え)
* **[LeetCode 322] Coin Change** (最小枚数 / 個数制限なし)
* **[LeetCode 518] Coin Change II** (組合せ数え上げ / 個数制限なし)
* **[HackerRank] The Coin Change Problem** (同上)
* **[Codeforces 189A] Cut Ribbon** (個数制限なし)

---

### Lv.2：パターンの拡張（中級テクニック）
**目標:** LIS、区間、Bitmask、木、文字列、期待値など、主要なDPパターンを使い分ける。

#### 4. LIS (最長増加部分列)
* **[LeetCode 300] Longest Increasing Subsequence** ($O(N^2)$ と $O(N \log N)$ の両方を実装)
* **[AOJ DPL_1_D] LIS** (同上)
* **[AtCoder EDPC Q] Flowers** (座標圧縮 + LIS (Segment Tree/Fenwick Tree))

#### 5. 区間DP (Interval DP)
* **[AtCoder EDPC N] Slimes** (典型的な区間DP)
* **[LeetCode 312] Burst Balloons** (区間DP)
* **[USACO] Teamwork** (区間分割DP)
* **[AtCoder EDPC L] Deque** (ゲームDP / 区間)

#### 6. Bitmask DP (ビットDP)
* **[AtCoder EDPC O] Matching** (典型的なBitmask DP)
* **[Codeforces 580D] Kefa and Dishes** (Bitmask + 最後に選んだ要素)

#### 7. 木DP (Tree DP)
* **[AtCoder EDPC P] Independent Set** (典型的な木DP)
* **[Codeforces 461B] Appleman and Tree** (色制約・組合せ)
* **[AtCoder EDPC V] Subtree** (全方位木DP / Rerooting)

#### 8. 文字列DP
* **[LeetCode 139] Word Break** (分割可否)
* **[LeetCode 97] Interleaving String** (2D充填DP)
* **[Codeforces 10D] LCIS (Longest Common Increasing Subsequence)** (LCSとLISの混成)

#### 9. 数え上げ・確率・期待値DP
* **[AtCoder EDPC M] Candies** (制約付き配分 / 累積和DP)
* **[Codeforces 474D] Flowers** (漸化式 + 多クエリ)
* **[Codeforces 431C] k-Tree** (条件付き分割)
* **[AtCoder EDPC I] Coins** (確率DP)
* **[AtCoder EDPC J] Sushi** (期待値DP)

---

### Lv.3：最適化と高等テクニック（上級）
**目標:** 計算量を $O(N^2)$ から $O(N \log N)$ などに落とす最適化手法や、桁DPなどの特殊なDPを習得する。

#### 10. Digit DP (桁DP)
* **[AtCoder EDPC S] Digit Sum** (典型的な桁DP)
* **[LeetCode 600] Non-negative Integers without Consecutive Ones**
* **[LeetCode 902] Numbers At Most N Given Digit Set**

#### 11. 高速化 (DP Optimization)
* **Divide & Conquer DP:**
    * **[Codeforces 321E] Ciel and Gondolas** (分割統治最適化)
* **Convex Hull Trick (CHT):**
    * **[Codeforces 319C] Kalila and Dimna in the Logging Industry** (直線追加 + 点問い合わせ)
    * **[AtCoder EDPC Z] Frog 3** (CHTで解ける)
* **Knuth Optimization:**
    * (理論: 区間DPの $O(N^3) \to O(N^2)$ 最適化。cp-algorithmsなどで理論を学ぶ)

#### 12. 特殊DP (SOS, 確率応用, etc.)
* **SOS DP (Sum Over Subsets):**
    * **[Codeforces 165E] Compatible Numbers**
* **確率DP (応用):**
    * **[Codeforces 16E] Fish** (確率 × Bitmask DP)
* **その他応用:**
    * **[USACO] Time is Mooney** (時系列 × 遷移)

---

### 参考リソース（理論補強）

* **EDPC (AtCoder):** DPの基礎から応用まで網羅。
* **cp-algorithms:** DP最適化（D&C, CHT, Knuth）の理論。
* **USACO Guide:** DPモジュール（区間, 桁, SOS, CHTなど）。
* **AtCoder Problems:** EDPCの進捗管理に。
* **Topcoder:** SRM (Single Round Match) の過去問 (実戦練習用)。
* **HackerRank:** Dynamic Programming サブドメイン (練習問題用)。