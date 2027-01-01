# NumberPlateReader

自動車のナンバープレートを読み込むサンプルプログラムです。C#（Windows フォーム）で、画像の文字認識には Google Cloud Vision API を使っています。

<p align="center">
<a href="docs/img/cover.png"><img src="docs/img/cover.png" alt="NumberPlateReader の表紙。読み取り結果を表示するメイン画面" width="100%"></a>
</p>

## 画面

<table>
<tr>
<td width="50%" valign="top">
<a href="docs/img/main.png"><img src="docs/img/main.png" alt="分類番号、かな、番号を表示したメイン画面" width="100%"></a><br>
<b>メイン画面</b><br>読み取った内容を表示します。取得できなかった欄は黄色になります。
</td>
<td width="50%" valign="top">
<a href="docs/img/input-class.png"><img src="docs/img/input-class.png" alt="分類番号を入力する画面" width="100%"></a><br>
<b>分類番号の入力</b><br>分類番号・かな・番号の欄を押すと、その欄の入力画面が開きます（標板地の入力画面はありません）。
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/img/input-kana.png"><img src="docs/img/input-kana.png" alt="かなを選ぶ画面" width="100%"></a><br>
<b>かなの入力</b><br>一覧から1文字を選びます。
</td>
<td width="50%" valign="top">
<a href="docs/img/input-number.png"><img src="docs/img/input-number.png" alt="一連番号を入力する画面" width="100%"></a><br>
<b>番号の入力</b><br>4桁まで入力すると、ハイフンが入ります。
</td>
</tr>
</table>

## 処理の流れ

<p align="center">
<a href="docs/img/flow.png"><img src="docs/img/flow.png" alt="画像ファイルを Google Cloud Vision API に送り、登録番号を分けて表示する流れの図" width="100%"></a>
</p>

## 使い方

1. Visual Studio でビルドします。
2. 下の「要るもの」の3つのファイルを、実行ファイルと同じフォルダに置きます。
3. `NumberPlateReader.exe` を起動し、「画像読み込み」ボタンを押します。
4. 分類番号・かな・番号は、欄を押すと直せます。

## 要るもの

次の3つは、このリポジトリに入っていません。ビルドしてできた実行ファイルと同じフォルダに置いてください。

| ファイル | 内容 |
|---|---|
| `camcapkun.exe` | USB カメラを制御するフリーソフト |
| `sample.json` | Google Cloud Vision API の認証ファイル（利用には Google Cloud の料金がかかることがあります） |
| `sample1.png` | 読み取る画像 |

ほかに、パソコンに接続する USB カメラ、Visual Studio、.NET Framework 4.6.1、NuGet のパッケージ（`packages.config`）が要ります。

## 注意

- 「画像読み込み」ボタンは、カメラで撮った画像ではなく、固定の `sample1.png` を読み込みます。
- 「読み込みOK」ボタンには、まだ処理がありません。

## 画像認識について

画像認識のクラウドサービスについては、拙著「[画像認識プログラムを作ってみよう](https://note.com/ikachi/m/m62ff88932ded)」をご覧ください。

<sub>画面の画像は、`camcapkun.exe` の代わりに何もしないプログラムを置いて動かしたものです。カメラの映像は映らず、値は手で入力したものです。画像を押すと大きく見られます。</sub>
