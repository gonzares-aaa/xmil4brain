# X millennium for Brain

SHARP Brain（第3世代・第4世代、Windows CE搭載モデル）で動くSHARP X1エミュレータです。
YUI氏作成の[X millennium](https://yui.ne.jp/xmil/)をもとに、Brainのキーボードで数字や記号、カナ・ローマ字入力ができるよう改変しています。

## ダウンロード

実行ファイルは[Releases](https://github.com/gonzares-aaa/xmil4brain/releases)からダウンロードできます。
zipには`AppMain.exe`だけが入っています。起動には、同じフォルダに`Index.din`、`AppMain.cfg`、`gx.dll`も必要です。

## インストールと使い方

インストール手順、キー割り当て、追加機能（サウンドミュート、ローマ字入力、どこでもセーブ、テープ読込など）の詳細は、[xmil/Readme.md](xmil/Readme.md)にまとめています。
初めての方は、まずそちらをご覧ください。

## 動作環境

- SHARP Brainシリーズ 第3世代・第4世代（Windows CE搭載モデル）
- 第4世代モデル（PW-SB5, 6, 7を除く）は非公式アプリの起動制限があるため、[exeopener v2](https://brain.fandom.com/ja/wiki/%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%B5%B7%E5%8B%95%E6%96%B9%E6%B3%95)を使って起動してください。本体を`AppMain_.exe`に改名し、exeopener v2を`AppMain.exe`として同じフォルダに置く方式です
- 第5世代以降のモデルではWindows CEが搭載されていないため動作しません

## 著作権・ライセンス

ベースとなるエミュレータコアはYUI氏のX millennium、ローマ字入力機能は福永省三氏のQUASI88のソースコードを使用しています。
各コードの著作権は原著作者に帰属します。ライセンスの詳細は[xmil/Readme.md](xmil/Readme.md)およびソースコード内のヘッダー表記をご確認ください。

---

以下はオリジナルのX millenniumのREADMEです。

## X millennium
SHARP X1 エミュレータ

----
Twitter: [@yuinejp](https://twitter.com/yuinejp)
