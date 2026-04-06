# 超解像化Webアプリケーション
ハッカソン2025
SRResNetとSRGANを使い、アップロードされた画像を高画質にするWebアプリケーションを作成しました。

## 概要
- PyTorchを用いた画像超解像モデルを、Gradioを用いて実装したものです。
- SRResNetとSRGANという2種類のモデルを学習・評価し、最終的に見た目の綺麗さを重視したモデルを採用しました。

## 機能
- 任意の画像をWebアプリにアップロードできます。
- SRGANモデルが、入力された画像を高画質化します。
- 元画像とAIによる高画質化の結果を、並べて比較できます。
- 高画質化された画像を、元のファイル名に基づいた名前`{元ファイル名}_SRGAN_result.png`としてダウンロードできます。

## 実行環境
- Python==3.11.13
- Google Colaboratory
- torch==2.6.0+cu124
- torchvision==0.21.0+cu124
- gradio==5.38.2
- NumPy==2.0.2
- Pillow (PIL)==11.3.0
- tqdm==4.67.1

## 実行方法
1. `training.ipynb` を実行すると、SRResNetおよびSRGANのモデルの作成が可能です。
2. `app.py` をGoogle Colabで開き、`MODEL_PATH`を自分のGoogle Drive上のモデルパスに書き換えて実行すると、Webアプリケーションが起動します。

##ディレクトリ構造
```
├── code/
│   ├── app.py                       # Gradio Webアプリ実行用ノートブック
│   └── training.ipynb               # SRResNetとSRGANの学習用ノートブック
│
├── data/
│   └── (ダウンロードしたデータセット)  # .gitignoreにより管理対象外
│
├── models/
│   └── (学習済みモデル)               # .gitignoreにより管理対象外
│
├── results/
│   └── {元ファイル名}_SRGAN_result.png
│
├── .gitignore
└── README.md                   
```
- **/code**: 使用したソースコードを保存しています。
- **/data**: 学習に使用するデータセットを配置するフォルダです。（.gitignoreによりリポジトリには含まれません）
- **/models**: 学習済みのモデルファイル（.pth）を保存するフォルダです。（.gitignoreによりリポジトリには含まれません）
- **/results**: 生成したSet5の画像を保存するフォルダです。

##利用データセット
- [DIV2K Dataset](https://data.vision.ee.ethz.ch/cvl/DIV2K/)
- Set5 Dataset

##参考文献
- [SRGANをpytorchで実装してみた](https://qiita.com/pacifinapacific/items/ec338a500015ae8c33fe)
- [超解像について （その１・SRCNN まで）](https://note.com/te_ftef/n/ncbb63a7f522f)
- [超解像について （その２・SRGAN と ESRGAN）](https://note.com/te_ftef/n/n6d77d7717677) (SRGANの項目のみ)
- [機械学習向けWeb UIライブラリ Gradio](https://qiita.com/kzkymn/items/901ba79052190e428697)

## 作成者
明治大学 櫻井研究室
鴨志田 圭汰