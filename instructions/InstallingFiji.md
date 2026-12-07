# Fijiのインストールの仕方

20241021 三浦　耕太
（20261207 更新）

## ダウンロードとインストール

以下のリンク先に移動し、使っているマシンに適合したインストーラーをダウンロードしてインストールすればよい。

Fiji  
https://fiji.sc/

<img width="500" alt="image" src="https://github.com/user-attachments/assets/55efa340-5011-42e9-b6b5-703d3c4a6abe" />

緑色のバナーの右端にある矢じりをクリックすると、使用するOSに応じたインストーラを選ぶことができる。


なお、Fijiを使った解析を論文で公表する場合には、かならず以下の文献を引用する。

Schindelin, J., Arganda-Carreras, I., Frise, E., Kaynig, V., Longair, M., Pietzsch, T., … Cardona, A. (2012). Fiji: an open-source platform for biological-image analysis. Nature Methods, 9(7), 676–682. [doi:10.1038/nmeth.2019](https://doi.org/10.1038/nmeth.2019)

## Windowsのマシンに関する注意

arm64とx86-64のインストーラがある。使っているマシンがどちらのシステムのタイプなのかを知るには、Settings > System > Aboutで調べることができる。

Fijiはデスクトップに置くとよい。Windowsでのパスの問題や、ファイルを追加したり変更する際の権限の問題でエラーが発生することがあるので、これを回避するためである。

最近のマシンはほぼすべて64bitであるが、古いラップトップは32-bitのマシンであることがまれにある。OSの設定＞システム＞バージョン情報を選び、そこにマシンが32bitか64bitが書いてあるので、確認するとよいだろう。
32-bitのマシンである場合には、"More Downloads"をクリックすると、インストーラを探すことができる。


## Macのマシンに関する注意

M1, M2, M3など最近のマックのCPUはarm64と呼ばれるタイプで（シリコンマックとも呼ばれる）、一般的なインテルのCPU(x86, x64などと略称される)とは演算の命令の仕方が異なっている。それぞれのタイプにあったインストーラ（Apple SiliconないしIntel）を選んでダウンロードしよう。

## バージョン番号

論文にFijiを記載する際に、使ったバージョン番号を記載することは必須である。バージョン番号は以下のようにいくつかの方法で知ることができる。

#### 立ち上げたときに情報バーに表示される。

![image-20241021152528113](figs/FijiMenuBar.png)

この例に従えば、例えば論文では次のように記載する。

```
Fiji version 2.14.0/1.54f was used for image analysis (Schindelin et al, 2012)
```

#### メニューから知る
[Plugins > Utilities > ImageJ Properties]を選ぶと、”Properties”という名前の長いテキストファイルのウィンドウが開く。ここから"IJ.getVersion"という行を探すと、そこにバージョン番号が書かれている。

![image-20241021160243958](figs/IJproperties.png)



#### スクリプトで知る

Jythonのスクリプトであれば

```
from ij import IJ

print(IJ.getVersion())
#  IJ.getVersion: 2.14.0/1.54f
```

のようにして知ることもできる。

### プラグインのバージョン番号

論文では使ったプラグインのバージョン番号も記載すべきである。バージョン番号によって、計算方法が変わっていることは珍しくない。

バージョン番号は、ImageJ Updater機能で知ることができる。メニューから[Help > Update...]を選ぶと、状態を自動スキャンしたあとで、ImageJ Updaterのウィンドウが表示される。ウィンドウの下の"Advanced Mode"のボタンをクリックしてウィンドウの表示を変え、上から二行目の"View Options"のドロップダウンメニューから"View all files"を選ぶと、下の図のようにFijiのすべてのファイルが表示される。

![image-20241021153631008](figs/updaterViewAllFIles.png)

この状態で、一番上の"Search"の検索フィールドにMorphoLibJの先頭の"Morph"と打ち込んでリストを絞り込む。そうすると、下の図のようにヒットしたファイルがリストされる。plugins/MorphoLibJ_.jarをクリックすると、右側の"Details"というフィールドに、このファイルの詳細が表示される。

![image-20241021154543191](figs/MorphoLibJversion.png)



この情報のうち、"File:"に続くFile名にある3ケタの数字（ここでは1.6.3）が使っているMorphoLibJのバージョン番号である。したがって論文には

```
For 3D connected component analysis, MorpholibJ version 1.6.3 was used (Legland et. al. 2016).
```

のように表記する。

