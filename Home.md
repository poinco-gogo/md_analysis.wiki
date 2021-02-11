Welcome to the md_analysis wiki!  
(Japanese language only)
# Common
ZIP ファイルを解凍すると `md_analysis-master` というディレクトリが作成されます。この中には以下のファイルとディレクトリが含まれます：
```
LICENSE		README.md	include		src
```
ソースコードの本体は `src` ディレクトリに含まれています。 `include` ディレクトリには補助的なファイルを設置します（下記）。

このプログラムは C++ 線形代数ライブラリ [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) を使用します。  
Eigen のダウンロードファイルは `eigen-eigen-5a0156e40feb.tar.gz` のようなファイルです。これを解凍すると `eigen-eigen-5a0156e40feb` のようなディレクトリが作成されます。この中の `Eigen` というディレクトリへのリンクを上記の `include` ディレクトリの中に作成してください（インクルードパスが通っている場所ならどこでも可）。

また、 [MDTraj](https://github.com/mdtraj/mdtraj) のソースコードに付属している以下のファイルが必要です：  

```
dcdplugin.c
dcdplugin.h   fastio.h      molfile_plugin.h
endianswap.h  largefiles.h  vmdplugin.h
```
これらのうち、 `dcdplugin.c` を `dcdplugin.cpp` に名前変更して、 `src` ディレクトリに置いてください。  
残りのヘッダファイルはお好きなインクルードディレクトリに入れてください。よくわからなければ以下のようにしてください。  
`include` ディレクトリの中に `uiuc` ディレクトリを作り、その中に上記の .h ファイルを置く。

解析プログラムは `d_delta.cpp` のように `d_xxx.cpp` のようなファイル名になっています。対応する make ファイルは `makefile_d_xxx` となっています。コンパイルするには

```
$ make -f makefile_d_xxx
```
としてください。

すべてのソースコードは `C++11` で記述されています。古いコンパイラでは対応していないことがあります（例： `g++ 4.4.7`）。

## d_sasa.x
PDB 形式のファイルから特定の残基の溶媒露出表面積（solvent accessible surface area, SASA）を計算します。

計算アルゴリズムは Shrake & Rupley (J. Mol. Biol. 1973, 79, 351-371.)に従っています（原子の周りに複数の点を配置し、溶媒に露出した点の数に基づいて SASA を計算）。水素原子も（系に存在すれば）計算に含みます。
```
$ d_sasa.x psf pdb npoints resid mode
```
と指定します。
* `psf`: PSF ファイルを指定します。
* `pdb`: PDB ファイルを指定します。
* `npoints`: 配置する点の数を指定します。
* `resid`: 計算対象の残基番号を指定します。
* `mode`: 点の配置方法を指定します。 mode=1 の場合、[ガウス分布からサンプリングした乱数を使用する方法](https://stats.stackexchange.com/questions/7977/how-to-generate-uniformly-distributed-points-on-the-surface-of-the-3-d-unit-sphe)を採用します。乱数のシードは現在時刻から決定します。 mode=2 の場合、[黄金比を利用する方法（Fibonacci sphere algorithm）](https://stackoverflow.com/questions/9600801/evenly-distributing-n-points-on-a-sphere)を採用します。

（注1） van der Waals 半径は Bondi の値（J. Phys. Chem. 1964, 68(3), 441-451.）を採用しています。

## d_trj_delta.x
DCD 形式で保存されたトラジェクトリデータから原子間距離を計算します。
```
$ d_trj_delta.x psf dcd id1 id2
```
`id1` と `id2` は距離を計算したい原子のインデックスです。

アウトプットの一部は以下のようになります：
```
         ...
REMARK atom1:5 CA @ALA3  0.21e  12.011amu
REMARK atom2:9 HB2 @ALA3  0.09e  1.008amu
REMARK============
         1  2.18649260e+00
         2  2.22019684e+00
         3  2.24309568e+00
         ...
```
`REMARK` と書かれた行に、引数で指定したインデックスの原子の情報が以下のように書かれています：

（atom1:インデックス）（PDB における原子名）（@残基名+残基番号）（原子の部分電荷）（原子の質量）

（注1） 距離はオングストローム単位です。

## d_trj_ave.x
DCD 形式で保存されたトラジェクトリデータから平均構造を計算します。
```
$ d_trj_ave.x psf[natom] dcd ofilename
```
`psf` は PSF ファイルを指定します（PSF ファイルの代わりに原子数 `natom` を指定することもできます）。計算結果は PDB 形式で（PSF ファイルの代わりに原子数を指定した場合には NAMD の .coor 形式で） `ofilename` に出力されます。

（注1） 拡張子を .psf としないと PSF ファイルとは認識されません。

## d_trj_fitting.x
トラジェクトリを参照構造にフィッティングし、RMSD を計算します。 DCD 形式のみをサポートしています。
```
$ d_trj_fitting.x psf dcd ref ind yes
```
とした場合、`dcd` の各構造が `ref` で指定した構造にフィッティングされます。最後の引数が `yes` の場合、フィッティングされた構造は `outdcd` に出力されます（"no" の場合、フィッティングされた構造は保存されません）。

`ref` は PDB または NAMD の .coor 形式をサポートしています。ファイルの種類は拡張子で判別されます。
  
`ind` はフィッティング対象の原子インデックスを指定するファイルです。
```
$ cat ind
5 7 9 16
```
のように、インデックスの間にスペースを挟んで並べてください。  
ログは
```
         1  1.93365216e+00  1.70217817e+00
         2  1.94852248e+00  1.82196332e+00
         3  2.56262033e+00  1.96095933e+00
         4  3.43121228e+00  2.45245138e+00
         5  2.92636266e+00  2.20682234e+00
```
のように出力されます。左から（スナップショットの番号）（フィッティング前の RMSD）（フィッティング後の RMSD）となっています。

## d_trj_vcv.x
DCD 形式で保存されたトラジェクトリデータから、分散共分散行列を計算します。
```
$ d_trj_vcv.x psf[natom] dcd ave[pdb/coor] ofilename first last ind
```
と指定した場合、トラジェクトリ（`dcd`）の `first` から `last` ステップの構造を用いて計算します。

第一引数には、PSF ファイル名（.psf）か原子数（`natom`）を与えます。

`ave` は平均構造を保存したファイルで、 PDB 形式か NAMD の .coor 形式に対応しています（拡張子で判別されます）。

`ofilename` はアウトプットファイル名です。例えば `output` と指定した場合、以下の 3 つのファイルが出力されます：
```
output.vcv.up
output.vcv.eval
output.vcv.evec
```
これらは上から順に：
1. 分散共分散行列
2. 分散共分散行列の対角化によって得られた固有値
3. 分散共分散行列の対角化によって得られた固有ベクトル

となっています。

`ind` は行列の計算に使用する原子のインデックスを指定するファイルです。
```
$ cat ind
5 7 9 16
```
のように、インデックスの間にスペースを挟んで並べてください。

## d_trj_wrap.x
```
$ d_trj_wrap.x psf dcd stride origin
```
とした場合、原点を中心に原子を巻き戻します。`origin` の代わりに `pcom` と指定すると、タンパク質（現状、psf ファイルの segment id が PRA, PRB, PRC, PRD, PRI, PRJ, PRK, PRL, PRT である原子）の周りに巻き戻すことができます。  
巻き戻されたトラジェクトリは `outdcd` に出力されます。

## d_trj_smvcv_mpi.x
平滑化分散共分散行列を計算します。  
このプログラムは [Boost](https://www.boost.org/) の MPI ライブラリを使用します。  
12000 構造（12 ns, 1 ps/ frame）のトラジェクトリで、 100 ps のウィンドウを使う場合、

```
$ mpiexec -n N d_trj_smvcv_mpi.x natom input.dcd 100 100 951 1050
```

と指定します（`N` は任意の CPU コア数、`natom` は原子数）。インプットの dcd はアラインメント済みであることが前提です。  
`N=30, natom=289` の場合、 3 分ほどで計算は終了します。

このプログラムは途中の計算結果を `tmp???.vcv` というファイルに書き出します。上の例で言えば、 `tmp951.vcv` から `tmp1050.vcv` までの 100 個の中間ファイルが生成されます。求めたい平滑化分散共分散行列は別の解析プログラム `d_sum_matrix.x` を用いて

```
$ d_sum_matrix.x tmp???.vcv tmp????.vcv 100 output.vcv.up
```
とすることで計算できます。上のコマンドで `???` はワイルドカードです。結果は output.vcv.up に出力されます。

## d_histogram.x
データからヒストグラムを生成します。
```
$ d_histogram.x file min max nbin col normalize?
```
とした場合、 `file` の `col` 番目の列のデータについてのヒストグラムを生成します。ヒストグラムは、 `min` から `max` の範囲を `nbin` 個の区間に分割することで計算します。
`normalize?` の引数に `yes` と指定すると、規格化された密度関数をヒストグラムの代わりに出力します（`yes` 以外の文字列を指定した場合はヒストグラムを出力）。

## d_kde_1d_gauss.x
ガウス関数を使用したカーネル密度推定により、密度関数を計算します。
```
$ d_kde_1d_gauss.x file min max nbin col band_width
```
とした場合、 `file` の `col` 番目の列のデータについての密度関数を生成します。密度関数は、 `min` から `max` の範囲を均等に `nbin` 分割する点に対して計算します。
`band_width` はバンド幅を指定します。

## d_wham.x
アンブレラ・サンプリングのデータから WHAM 解析により PMF を計算します。インプットの仕様は Alan Grossfield （Rochester 大）の WHAM プログラム（[こちら](http://membrane.urmc.rochester.edu/?page_id=126)）に合わせています。
```
$ d_wham.x metadatafile min max nbin tol temperature [P/Ppi]
```
とした場合、 `min` から `max` の間の反応座標（集団座標）を `nbin` 分割し、 bias を付加したことによる自由エネルギーが `tol` より小さくなった時に iteration を終了します。`temperature` はアンブレラ・サンプリング時の系の温度を指定します。
`metadatafile` にはアンレラ・サンプリングのデータを以下のように指定します：
```
trajfile1 center1 consk1
trajfile2 center2 consk2
...
trajfileN centerN conskN
```
ここで `trajfile1` はアンブレラ・サンプリング時のトラジェクトリデータから計算した反応座標が
```
           0    1.79979640484675e+02
         100   -1.60743293281862e+02
         200   -1.59077870983399e+02
         300   -1.61608339479306e+02
         400   -1.56819365674122e+02
         ...
```
のように並んでいるものと仮定しています。 `center1` は bias ポテンシャルの中心で、 `consk1` はバネ定数を指定します。

最後の `[P/Pi]` は、反応座標が周期性を持つ場合に指定します（何も指定しないか、P/Pi 以外の文字列を指定した場合は、周期性を持たないものと判断されます）。

`P` は、 360° の周期性を持つ反応座標に対して使用します。単位が degree であることに注意してください。

`Ppi` は、 2*pi の周期性を持つ反応座標に対して使用します。単位が radian であることに注意してください。

（注1）本プログラムは bias ポテンシャルの形を
```
0.5 k (x - x0)^2
```
のように、 `0.5` がつくものと仮定しています。 MD プログラムによっては（GENESIS等） 0.5 が無いこともあるので注意してください。

（注2） PMF は標準出力に出力されます。単位は kcal/mol となっています。

（注3） 本プログラムは 2 次元以上の PMF 計算には対応しておりません。

## d_mbar.x
アンブレラ・サンプリングのデータから MBAR 解析を行い、その結果を利用して PMF を計算します。
```
$ d_mbar.x metadatafile ndim min max nbin tol temperature ofilename nself [P/Ppi]
```
とした場合、 `min` から `max` の間の反応座標（集団座標）を `nbin` 分割し、 bias を含む系の自由エネルギーが `tol` より小さくなった時に iteration を終了します。
* `ndim` は反応座標の次元です。現在の実装では 2 次元以上の解析は行えません。
* `temperature` はアンブレラ・サンプリング時の系の温度を指定します。
* `metadatafile` の書式は `d_wham.x` と同じです（この上のセクションを参照してください）。
* `ofilename` は、アウトプットファイルの名前（拡張子を除いた部分）を指定します。 `d_mbar.x` は 3 つのアウトプットファイル、 `ofilename.fene`/`ofilename{}.weight`/`ofilename.pmf` を生成します。
* `ofilename.fene` には、bias を含む系の自由エネルギーが保存されています。
* `ofilename{}.weight` には、アンブレラ・サンプリングのデータを reweight するための因子が保存されています。
* `ofilename.pmf` には、反応座標に沿った自由エネルギープロファイルが保存されています（`ndim = 1` のときのみ出力）。
* `nself` は自然数を指定します。この数値で指定された回数だけ self-consistent iteration での収束を試みます。自由エネルギーが収束しなかった場合、 Newton-Raphson 法による収束を試みます。

（注）　単純なイテレーション（self-consistent iteration）による収束は Newton-Raphson (NR)に比べて非常に遅いです。 `nself = 10` 程度にして、残りを NR で計算することをお勧めします。

## d_mbar_nd.x
d_mbar.x の多次元バージョンです。実行コマンドは以下のようになります：
```
$ d_mbar_nd.x metadatafile ndim nbias tol temperature ofilename nself
```

以下、 M 個のバイアス・ポテンシャルを用いて、 N 次元の反応座標のアンブレラ・サンプリングを行う状況を考えます。

この時、 `metadatafile` の書式は以下のようになります。
```
references.dat
trajfile1 consk1
trajfile2 consk2
...
trajfileM conskM
```
ここで `trajfilei` は、 i 番目のバイアス・ポテンシャルを用いたシミュレーション由来のトラジェクトリから計算された反応座標の値が
```
               1 -4.77848473e+01  1.05290527e+01 -1.58794651e+01
               2 -4.75574455e+01  1.03175344e+01 -1.52769909e+01
               3 -4.75310135e+01  1.06078081e+01 -1.57165108e+01
               ...
```
のように並んでいるものとしています。横軸方向に N 個の反応座標の値を列挙してください（上の例は 3 次元の反応座標）。

`references.dat` には、アンブレラ・ポテンシャルの中心座標を以下のように記述します。
```
1 -47.0329 -46.9599 -46.8870
2   8.1662   8.1517   8.1372
3 -16.6026 -16.6449 -16.6872
...
N -17.2629 -17.3022 -17.3412
```
今度は縦軸方向が反応座標を識別するインデックスであることに注意してください。横軸方向にバイアス・ポテンシャルの中心座標を列挙してください（上の例は 3 つのバイアス・ポテンシャル）。

* `ndim` は反応座標の数を指定します。
* `nbias` はバイアス・ポテンシャルの数を指定します。
* `tol` は自由エネルギー収束の閾値です。
* `temperature` はアンブレラ・サンプリング実行時の温度を指定します。
* `ofilename` にはアウトプットファイルの名前（拡張子を除いた部分）を指定します。 `d_mbar_nd.x` は、各データに対する重みを `ofilename{}.weight` に出力します。例えば `M=3` の場合、 `ofilename1.weight` `ofilename2.weight` `ofilename3.weight` が生成されます。
* `nself` は `d_mbar.x` の時と同様です。

（注）　`d_mbar_nd.x` は、二面角のような周期性のあるデータには対応していません。