# cloud-sim

PySDM（Super-Droplet Method、粒子ベースの雲物理シミュレーションライブラリ）を使った
雲物理シミュレーションの検証・学習用プロジェクト。

## 概要

- 粒子ベース（super-droplet法）の雲微物理モデル PySDM を用いて、
  box / parcelモデルレベルの雲シミュレーションをMacBook Pro上で動かす。
- GPU (CUDA) は使わず、CPU (Numba) バックエンドのみで実行する。
- 3D領域の大規模積乱雲シミュレーション（SCALE-SDM本体等）はスコープ外。
  アルゴリズム理解・小規模検証が目的。

## Mac対応状況

- **CPU (Numba) バックエンド**: Apple Silicon (`osx-arm64`) / Intel いずれも問題なく動作。
- **GPUバックエンド (ThrustRTC)**: NVIDIA CUDA専用のため非対応。
- **OpenMP並列化**: macOSでは `llvm-openmp` の追加インストールが必要になる場合がある
  （`brew install libomp` または `conda install numba`）。

## セットアップ

```bash
conda create -n pysdm python=3.11
conda activate pysdm
conda install numba
pip install PySDM PySDM-examples
```

### 動作確認済みバージョン（Apple Silicon / arm64）

| パッケージ | バージョン |
|---|---|
| Python | 3.11.15 |
| numba | 0.66.0 |
| numpy | 2.4.6 |
| PySDM | 2.131 |
| PySDM-examples | 2.131 |

`notebooks/00_env_check.ipynb` を実行し、以下を確認済み。

- CPU (Numba) バックエンドのimportおよびビルドが成功する
- 付属サンプル `PySDM_examples.Arabas_and_Shima_2017`（parcelモデル）が完走し、
  相対湿度が過飽和側（RH > 1.0）に達する物理的に妥当な結果が得られる

Jupyterでこの環境をカーネルとして使う場合は以下を実行する。

```bash
conda activate pysdm
pip install ipykernel
python -m ipykernel install --user --name pysdm --display-name pysdm
```

## 実行できる範囲の目安

- box / parcelモデル、Jupyter notebookのサンプル程度: 手元のMacBook Proで快適に動く。
- 3D領域の大規模積乱雲シミュレーション: スパコン級のリソースが必要なため対象外。

## ステータス

2026-07-15 新規作成。
2026-07-26 pysdm conda環境を構築し、動作確認済み（詳細は上記「動作確認済みバージョン」を参照）。
