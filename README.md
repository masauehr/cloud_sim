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
