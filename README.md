# cloud_sim

PySDM（Super-Droplet Method）を使った雲物理シミュレーションの検証・学習用プロジェクト。

詳しくは [MANUAL.md](MANUAL.md) を参照。

## 概要

- 粒子ベース（super-droplet法）の雲微物理モデル [PySDM](https://github.com/open-atmos/PySDM) を用いて、
  box / parcelモデルレベルの雲シミュレーションを手元のMacBook Proで動かす。
- GPU (CUDA) は使わず、CPU (Numba) バックエンドのみで実行する。
- 3D領域の大規模積乱雲シミュレーション（SCALE-SDM本体等）はスコープ外。あくまでアルゴリズム理解・小規模検証が目的。

## モデルの解説

### Super-Droplet Method (SDM) / parcelモデルとは

PySDMが実装しているのは **Super-Droplet Method (SDM)**（Shima et al., 2009）と呼ばれる粒子ベースの雲微物理モデル。
大気中の無数の実雲粒を、代表的な「super-droplet」（各々が半径・個数・kappa（吸湿性）などの属性を持つ）で近似する。
1個のsuper-dropletが実際には10^6〜10^12個分の実雲粒を代表する（重み = multiplicity）。

`Arabas_and_Shima_2017` は空間的な広がりを持たない0次元の **parcel（空気塊）モデル**。
空気塊が上昇流 `w` で断熱的に上昇 → 気温低下 → 過飽和度上昇 → 各super-dropletがκ-Köhler理論に基づいて凝結成長、
という物理過程をシミュレートする。

### 何に使えるか

| 用途 | 具体例 |
|---|---|
| 雲物理過程そのものの理解 | エアロゾル→CCN活性化→雲粒成長の一連の流れを、上昇流速度やエアロゾルの吸湿性κを変えて観察する |
| エアロゾル-雲相互作用（Twomey効果）の検証 | CCN数濃度を増やすと雲粒数が増え雲アルベドが上がる、という効果を最小構成で再現する |
| 微物理スキームの精度検証・比較 | 従来のbin法・モーメント法とSDMの結果を突き合わせ、数値誤差の有無を確認する |
| アルゴリズム学習・実装検証 | 3D大規模モデル（SCALE-SDM等）に組み込む前段階として、0次元で物理・数値スキームが正しく動くかを手元で素早く確認する（＝本プロジェクトの目的） |
| 感度実験 | 初期気温・気圧・エアロゾルスペクトル・上昇流速度を1パラメータずつ振り、雲粒スペクトルの応答を調べる |

### SDMならではの利点

- **数値拡散がない**: bin法はサイズ空間を有限個のビンに区切るため隣接ビン間で人為的な数値拡散（false diffusion）が生じるが、SDMは粒子をそのまま連続的な半径で扱うためこの問題が起きない
- **多属性を自然に扱える**: 各super-dropletは半径だけでなく乾燥核サイズ・組成（κ）・位置なども同時に持てる。bin法で同じことをすると次元の呪いで爆発的にビン数が増える
- **質量・個数が厳密に保存される**
- **衝突併合過程も同じ枠組みで扱える**（本プロジェクトでは未使用。`Coalescence` dynamicsを追加すれば拡張可能）
- **3D LESモデルへの拡張が容易**: 同じ粒子ベースの考え方をそのまま空間分布させれば大規模モデルになる

### parcel（0次元）スケールならではの利点

- **計算コストが極めて低い**: MacBook Pro上で数秒〜数十秒で完結する（3D版は本来スパコン級のリソースが必要）
- **力学（乱流・移流）を分離できる**: 空間項がないため、純粋に凝結成長・活性化という微物理過程だけを見たいときに余計な変数が入らない
- **教育・検証に最適**: 「上昇流を強くすると過飽和ピークがどう変わるか」のような1対1の因果関係を素早く可視化できる

### このプロジェクトでの位置づけ

`Arabas_and_Shima_2017` は論文で使われたベンチマーク設定そのものであり、まず「SDMの実装が正しく動いているか」を確認する
基準点として利用している。ここから、エアロゾルスペクトルの変更・上昇流速度の変更・super-droplet数を変えた統計誤差の
収束確認、といった発展的な検証に進める想定。

## 関連リンク

### PySDM本体

- [PySDM (GitHub)](https://github.com/open-atmos/PySDM) — 本プロジェクトで使用しているコアライブラリ
- [PySDM-examples (GitHub)](https://github.com/open-atmos/PySDM-examples) — `Arabas_and_Shima_2017`など論文再現用サンプル集
- [PySDM documentation](https://open-atmos.github.io/PySDM/) — API・使用例ドキュメント
- [open-atmos organization (GitHub)](https://github.com/open-atmos) — PySDM/PyMPDATA等を開発するOSSコミュニティ

### 関連論文

- Shima, S., Kusano, K., Kawano, A., Sugiyama, T. and Kawahara, S. (2009).
  *The super‑droplet method for the numerical simulation of clouds and precipitation: a particle‑based and
  probabilistic microphysics model coupled with a non‑hydrostatic model.*
  Q. J. R. Meteorol. Soc., 135, 1307–1320.
  [DOI: 10.1002/qj.441](https://doi.org/10.1002/qj.441) — SDM原論文
- Arabas, S. and Shima, S. (2017).
  *On the CCN (de)activation nonlinearities.*
  Nonlinear Processes in Geophysics, 24, 535–542.
  [DOI: 10.5194/npg-24-535-2017](https://doi.org/10.5194/npg-24-535-2017) — 本プロジェクトで動作確認に使用している`Arabas_and_Shima_2017`サンプルの元論文

## 環境構築

```bash
conda create -n pysdm python=3.11
conda activate pysdm
conda install numba
pip install PySDM PySDM-examples
```

詳細・注意点は [MANUAL.md](MANUAL.md) を参照。

### 動作確認

`notebooks/00_env_check.ipynb` で以下を確認済み（Apple Silicon / macOS, CPU-Numbaバックエンド）。

- PySDM 2.131 / numba 0.66.0 / numpy 2.4.6 の組み合わせでimport可能
- 付属サンプル `Arabas_and_Shima_2017`（parcelモデル）が完走し、物理的に妥当なRH推移が得られる
- ARM64特有の `Disabling Numba threading due to ARM64 CPU` 警告は既知の仕様で問題なし

## ディレクトリ構成

```
cloud_sim/
├── README.md       # このファイル
├── CLAUDE.md        # Claude Code向けプロジェクト固有ルール
├── MANUAL.md         # 環境構築手順・Mac対応状況（pc_docsマニュアルのコピー）
└── notebooks/        # PySDM-examplesベースの検証用notebook
```

## ステータス

2026-07-15 新規作成。
2026-07-26 pysdm conda環境（Python 3.11 / numba 0.66.0 / PySDM 2.131）を構築し、`notebooks/00_env_check.ipynb` で動作確認済み。
