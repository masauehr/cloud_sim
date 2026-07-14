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

## 実行できる範囲の目安

- box / parcelモデル、Jupyter notebookのサンプル程度: 手元のMacBook Proで快適に動く。
- 3D領域の大規模積乱雲シミュレーション: スパコン級のリソースが必要なため対象外。

## ステータス

2026-07-15 新規作成。環境構築・動作確認はこれから。
