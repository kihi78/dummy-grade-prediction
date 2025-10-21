# Dummy Grade Prediction
## 概要
学生の履修履歴と成績（S/A/B/C/F）に基づき、未履修科目の成績を予測するモデルのPoC（概念実証）プロジェクトです。

現実的な特性（学生の潜在能力、科目の特性、履修選択バイアスなど）を考慮したダミーデータを生成し、SGD（確率的勾配降下法）を用いた行列因子分解モデルを構築・評価します。
## プロジェクト構成
```
dummy-grade-prediction/
 ├── Dockerfile
 ├── README.md
 ├── requirements.txt
 ├── data/
 │   └── processed/
 ├── notebooks/
 └── src/
     ├── data/
     │   └── make_dataset.py
     ├── models/
     │   └── mf_sgd.py
     ├── train.py
     └── predict.py
 ```
## セットアップ
### 1. (オプション) Dockerを使用する場合
```bash
# Dockerイメージのビルド
docker build -t dummy-grade-prediction .

# Dockerコンテナの実行
docker run -it -v $(pwd):/app dummy-grade-prediction /bin/bash
```
### 2. ローカル環境の場合
```bash
# 仮想環境の作成 (推奨)
python -m venv venv
source venv/bin/activate  # Mac/Linux
# venv\Scripts\activate     # Windows

# 必要なライブラリのインストール
pip install -r requirements.txt
```
## 実行手順
### 1. ダミーデータの生成 (今後 `src/train.py に統合予定)
```bash
python src/data/make_dataset.py
```
### 2. モデルの学習と評価
```bash
python src/train.py
```
