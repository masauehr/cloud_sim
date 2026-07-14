# CLAUDE.md — cloud_sim

## プロジェクト概要
PySDM（Super-Droplet Method）を使った雲物理シミュレーションの検証・学習用プロジェクト。
詳細は [README.md](README.md) / [MANUAL.md](MANUAL.md) を参照。

## 技術スタック
- Python 3.11 / conda環境（環境名: `pysdm`）
- PySDM / PySDM-examples
- バックエンドはCPU (Numba) のみ。GPU (ThrustRTC/CUDA) は本Mac環境では非対応のため使用しない。

## 注意事項
- 3D領域の大規模シミュレーション（SCALE-SDM本体等）は対象外。box / parcelモデル、
  notebookレベルの検証にとどめる。
- OpenMP並列化を使う場合は `libomp` (Homebrew) または conda経由のnumbaが必要になることがある。
- 大規模計算・長時間実行になりそうな場合は、実行前にユーザーに確認する。

## コーディング規約
- コメントは日本語で記述
- インデント: スペース4つ（Python）
- ファイル名: スネークケース

## GitHub更新ルール
- ファイルを変更・追加した場合は、必ず `git add` → `git commit` → `git push` までを行うこと（push前にユーザー確認）
