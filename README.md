# cloud_sim

PySDM（Super-Droplet Method）を使った雲物理シミュレーションの検証・学習用プロジェクト。

詳しくは [MANUAL.md](MANUAL.md) を参照。

## 概要

- 粒子ベース（super-droplet法）の雲微物理モデル [PySDM](https://github.com/open-atmos/PySDM) を用いて、
  box / parcelモデルレベルの雲シミュレーションを手元のMacBook Proで動かす。
- GPU (CUDA) は使わず、CPU (Numba) バックエンドのみで実行する。
- 3D領域の大規模積乱雲シミュレーション（SCALE-SDM本体等）はスコープ外。あくまでアルゴリズム理解・小規模検証が目的。

## 環境構築

```bash
conda create -n pysdm python=3.11
conda activate pysdm
conda install numba
pip install PySDM PySDM-examples
```

詳細・注意点は [MANUAL.md](MANUAL.md) を参照。

## ディレクトリ構成

```
cloud_sim/
├── README.md       # このファイル
├── CLAUDE.md        # Claude Code向けプロジェクト固有ルール
├── MANUAL.md         # 環境構築手順・Mac対応状況（pc_docsマニュアルのコピー）
└── notebooks/        # PySDM-examplesベースの検証用notebook
```

## ステータス

2026-07-15 新規作成。環境構築・動作確認はこれから。
