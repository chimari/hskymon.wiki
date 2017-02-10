# hskymon

''hskymon''はGen2用のスカイモニタープログラムです。  
開発はlinux (ubuntu) で、Gtk+2(2.8以降。ステータスサーバーと通信する場合はxmlrpc-cも)を使用しています。  
Gen2以外の個人のPCでも動作可能であり、linux以外でもWindows((インストーラ形式のものはGtk+ライブラリを同梱していますので特に何も必要ではありません。))やMacOSX((XquartzなどのX環境を使用するか、Gtk+OSXなどのNativeなGtk+ライブラリを使用してコンパイルする必要がある。))などで動作させることができます。

#contents

#  ダウンロード <a name="ダウンロード">
*  最新版ソースはgithubからもダウンロードできます。
```
% git clone https://github.com/chimari/hskymon.git
```
*  source code (UNIX/Windows共通) -- [[ver-2.8.10-20170201:http://hds.skr.jp/hskymon/hskymon-2.8.10-20170201.tar.gz]]
*  Windws 32bit版 (64bitでも動作化、XP以降対応/望遠鏡のステータスはとれません) インストーラ形式 -- [[ver2.8.10:http://hds.skr.jp/hskymon/hskymon-2.8.10-win32-installer-en.EXE]]
*  Windws 64bit版 (32bit版をすでに入れていた場合はアンインストールを先に行ってください。望遠鏡のステータスはとれません) インストーラ形式 -- [[ver2.8.10:http://hds.skr.jp/hskymon/hskymon-2.8.10-win64-installer-en.EXE]]
#br
[[更新履歴:http://hds.skr.jp/hskymon/ChangeLog]]

#  インストール <a name="インストール"></a>
###  sourceからのコンパイル (linux / MacOSX with Xquartz) [#s221fcb4]
1.  sourceのtarを展開してディレクトリに移動
1.  gitからダウロードする場合
```
% git clone https://github.com/chimari/hskymon.git
```
でクローンを作成したのちに
```
% cd hskymon
```
```
% touch configure configure.ac aclocal.m4 Makefile.am Makefile.in
```
としてください(aclocal関連エラーを避けるため)。
+ ''./configure''  
もしくは ''./configure --with-xmlrpc'' (XMLRPCオプション : Gen2のステータスサーバーと通信する場合)  
XMLRPCオプションを使用する場合は libxmlrpc-c-devel(名前はディストリビューションで微妙に違う)のパッケージが必要となります。  
aclocalうんぬんでconfigureが蹴られる場合はかわりに ./autogen.sh を使ってください。
1.  ''make''
1.  ''sudo make install''

###  Windowsでのインストーラの使用 <a name="Windowsでのインストーラの使用"></a>
*  EXE形式のインストーラをダウンロードして実行するだけです。
*  Windows版はXMLRPCオプションはオフになっています。

###  Windowsでのmake <a name="Windowsでのmake"></a>
*  msys + mingw + gtk for Win32 のシステムでコンパイルできます。
*  msys上でsourceを展開して''makewin32.sh''を実行すると、~/dist/bin/の下に実行ファイルが作られます。
###  (開発者メモ) msys2の環境構築 <a name="msys2の環境構築"></a>
*  msys2のダウンロード
[[こちら:http://sourceforge.net/projects/msys2/files/Base/]]から環境にあったものをダウンロードしてください。
64BitOSならば64bit版を落としておきましょう。
(64Bit→x86_64、32Bit→i686です)
*  システム更新
```
$ pacman -Suy
```
*  最低限プログラムのインストール
```
$ pacman -S vim gcc git gcc-libs openssh make
$ pacman -S mingw-w64-x86_64-toolchain
$ pacman -S mingw-w64-x86_64-libxml2
$ pacman -S mingw-w64-x86_64-gtk2
$ pacman -S automake autoconf libtool openssl
```
```
$ pacman -Ss (パッケージ名の一部) で検索
```
*  gitでクローンしてmake
```
% git clone https://github.com/chimari/hskymon.git
% cd hskymon
% touch configure configure.ac aclocal.m4 Makefile.am Makefile.in
```
*  makewin32.shを編集して実行
```
-m pentium3 は消す
CFLAGS=-O3は-O2に。
```
*  ここまでやるとmake は完了するが Segmentation Faultでまったく起動できない。
*  ldd で見るとリンクされているファイルが少なく、どうもリンクがうまくいっていないような気が...。 msys-1.0の環境では問題なく動作する。
*  gimpのパッケージを参考にしてdllをコピー。その他にlib/gdk-pixbuf-2.0/の下にあるloaderのdllが必要だった(ないと起動できるが画像の読み込みに失敗する)。

#  読み込むことができるファイル形式 <a name="ファイル形式"></a>
天体リストは以下のものを読み込むことができます。
###  OPEファイル [#yd19ca0e]
SOSs/Gen2で使用するOPEファイルをそのまま読み込むことができます。
*  標準星などを含むPRMファイルも自動で読み込まれます。また、手動で追加することもできます(メインウィンドウのメニュー→"File"→"Merge PRM")。
*  Gen2で使う場合はIntegGUIでオープンしているOPEファイルをメインウィンドウのメニュー→"File"→"Sync OPE with IntegGUI"で同期することができます。
###  CSV(カンマ区切り)リスト [#d0306996]
下の例のようにカンマ区切りのテキストファイルで
```
天体名, RA(hhmmss.ss), Dec(ddmmss.ss), Equinox, 以下自由なコメント
```
とした天体リストも読み込むことができます。
	HD94028     ,105128.1 ,+201639.0 ,2000,  <comments>
	BD+36 2165  ,111248.0 ,+354343.9 ,2000,  Mv=8.4  Fe/H=-2
	HD97916     ,111554.2 ,+020512.1 ,2000,  Mv=10.2 Fe/H=-2
	BD+51 1696  ,114635.2 ,+505254.7 ,2000   
	BD-13 3442  ,114650.7 ,-140643.5 ,2000,
```
          ....................................
```
メインウィンドウのメニュー→"File"→"Open(Merge) CSV List"で読み込みます。


#  簡単な使い方 & よくありそうな質問 [#c214e5a5]
###  OPEファイルを読み込みたい。 [#cdfda8a7]
Gen2で使っている場合は、Main Windowのメニューで''File''→''Sync OPE w/IntegGUI''とすれば、IntegGUIでオープンしているファイルを読み込むことができます(複数可)。  
Gen2以外でファイルを読み込む場合は同じくMain Windowのメニューで__File__→''Open OPE__、追加読み込みの場合は__Merge OPE''です。

###  一つのOPEファイルに一つの天体しかかかれていないので、複数ロードするのがめんどくさい。 [#kf6d936d]
こういう場合は上記のCSVファイルを作ってください。
置く場所はOPEファイルと同じ場所でかまわないでしょう。

###  観測準備などで特定の時間の天体位置を調べたい。 [#i4743724]
Main Window上部の''Mode''を''Current''から''Set''に変更してください。  
さらに右側の__Date__と''HST__を指定し、__Action__の一番左側のボタン(__Set Date & Time'')を押すことで特定の日時の状態にすることができます。
*  このSetモードでは''Action''の''Rew''/''FF''ボタンで逆/順送りのアニメができます(同じボタンを押せばアニメはストップします)。
*  その両隣にある''Evening''/''Morning''ボタンは、指定した日時の夕方/明け方にジャンプします。

###  全天カメラ(デフォルトはCFHT ASIVA 中間赤外)への接続 [#e597a42e]
''ASC/Telstat''部の''All Sky Camera''ボタン(左端)を押してください。  
*  更新はデフォルトで2分に一回です。
- デフォルトでは雲を強調するために近接二枚の画像の差分を表示します。  
生画像を見たい場合はメニュー上 "AllSky-Cam"⇒"Show Diff. Image"のチェックを外してください。
*  ''Mode''を''SkyCheck''にすると直近20枚のAll Sky Cameraデータをアニメーション表示します。空の変化を知りたい場合に使えます。
*  空の状態を見るのに天体が邪魔な場合は''ASC/TelStat''部の''Hide Objects and Characters''ボタンを押してください。

###  望遠鏡ステータスへの接続 (要XMLRPC) [#f661fc81]
__ASC/TelStat__部の右端にある__Telescope Status__ボタン(すばるマーク)を押してください。
*  ネットワークトラブルや、Gen2側のリセットなどでTimeoutすることがあります。この場合はMain Window右上にエラーメッセージが出ますので、''Telescope Status''ボタンを再度押してください。

###  天体リストの表示 [#t5239a4e]
Main Windowのメニューで__List__→''Object List''でObject List Windowがポップアップします。

###  天体の高度/Az/大気分散プロットの表示 [#eb05e569]
Object Listで表示したい天体をハイライトさせ、ウィンドウ下部にある__Plot__ボタンを押してください。
*  Plot Windowではマウスのホイールを動かすことで表示時間の範囲(X軸)を変更することができます。
*  この表示中心は MidNight/Current/Meridian から選択できます。


###  天体のファインディングチャートの表示 [#c9e1efe7]
Object Listで天体をハイライトさせ、ウィンドウ下部にある__Finding Chart__ボタンを押します。
*  チャートは外部サイト(SkyView, SDSSなど)にアクセスしてHTTP経由でダウンロードします。サイト側の負荷でアクセスが蹴られる場合がありますが、その場合はしばらく待ってリトライしてみてください。SDSSなどの画像がない天域では基本的に黒い画像が表示されると思います。
*  Finding Chart Windowの''Image Source''部で、画像のソース/サイズ/表示レベルなどを変更できます。ここを変更した場合は同じく''Image Source''部の左端にある''Download & Redraw''ボタンを押して画像を取り直す必要があります。
*  ''Instrument''部で表示させる装置を選択することができます。またポジションアングルの選択やFlip(左右反転)をさせることができます。ここを変更した場合は''Instrument''部左端にある''Redraw''ボタンを押します。Gen2に接続している場合は、現在望遠鏡で選択されている装置が自動的に選択されます(上書き可能)。

###  天体をSIMBADで調べたい [#x322f29d]
Object Listで調べたい天体をハイライトさせ、ウィンドウ下部の__SIMBAD__ボタンを押すとブラウザが起動して、天体の座標の__半径2arcmin__をSIMBADで調べた結果を表示します。
*  Gen2ではあらかじめfirefoxを起動しておいた方がWindowサイズが変更できていいようです。

###  全天カメラと星・月・太陽の位置が微妙にずれてるんですけど。 [#fbebe19a]
全天カメラの魚眼レンズの曲率が変化しているため、天体位置のプロットとは(主にElevation方向に)ずれが生じます。
なお、天体位置は一分間隔で更新されますが、位置計算には歳差も考慮していますので数秒角以内の精度が出ています。


#  機能説明 (ver2.8.10準拠)[#m43b1db0]
##  Main Window [#w27f2766]
#ref(hskymon_Main.png)
###  メニュー [#u7f8f102]
#ref(hskymon_Main_Menu.png)
*  ''File''
-- ''Sync OPE w/IntegGUI'' : IntegGUIでオープンしているOPEファイルを同期する(要XMLRPC)  
&color(red){読み込みができるOPEファイルは最大32個まで。天体数はトータルで2000天体まで。};
    *  ''Open OPE'' : OPEファイルを開く
    *  ''Merge OPE'' : OPEファイルを追加読み込みする
    *  ''Reload OPE'' : 開いているOPEファイルのリロード
    *  ''Merge PRM'' : PRMファイルを追加読み込みする
    *  ''Open CSV List'' : カンマ区切りテキスト(CSV)リストを読み込む
    *  ''Merge CSV List'' : CSVリストの追加読み込み
    *  ''Quit'' : プログラムの終了

*  ''List''
    *  ''Object List'' : Object List Windowの表示

*  ''Update''
    *  ''AzEl'' : 天体位置の再計算・描画(通常は一分間隔で自動アップデートしているので使わない)

*  ''AllSky-Cam''
-- ''Show Diff. Image'' : 全天カメラについて生画像を表示するか、差分画像を表示するかの切り替えを行う  
-- ''Diff. Parameters'' : 差分画像を作成するときのパラメータ(コントラスト、ベースおよびアベレージフィルタ)の変更。変更したあとは差分画像を作成し直す  
#ref(hskymon_DiffImage.png)
        *  ''Contrast'' : 差分画像を作成するときのコントラスト。大きくするほどコントラストが強調される。
        *  ''Base'' : 差分画像のゼロ点のカウント 大きくする(最大255)ほど白くなる。
        *  ''Filtering'' : ノイズ除去のため周辺3pixelまたは5pixelでの平均化をするか?
    *  ''Diaplay Parameters'' : 全天カメラ画像の表示時のパラメータの変更(天体を見やすくするため、画像を白or黒くする、サチュレーションファクターを変更する)
#ref(hskymon_DispAllSky.png)
        *  ''Screen'' : 天体を表示しているときに自動的に画面を暗め、もしくは明るめにするときのパラメータ
        *  ''Saturation Factor'' : 値を大きくすると表示画像(通常・差分とも)のコントラストを強制的に引き上げる

*  ''Search Param.''
    *  ''Standard'' : 標準星を検索するときのパラメータ設定。
#ref(hskymon_Std_conf.png)
[[こちら>#e9eef3d3]]の__Standard__でStandard Locator/Rapid Rotator/Mid-IR Standardでの検索を行うときの条件を決定する。
        *  ''Sky Area'' : 検索を行う範囲。Standard Locator/Rapid Rotator/Mid-IR Standardの３つに共通で有効。
    *  ''Database Query'' : ファインディングチャート内の天体をデータベース検索する際のパラメータ設定。詳しくは[[こちら>#z11a34b5]]を参照。

*  ''Info''
    *  ''About'' : このプログラムについて
    *  ''Help'' : メインウィンドウのヘルプ
-- ''Properties'' : [[Properties Window>#m37c6adb]]を表示して設定を変更する。  
ここで変更した設定は~/.hskymonファイルにセーブされ、起動時に自動的に読み込まれる。

###  コマンド [#r0127029]
#ref(hskymon_Main_Com.png)
*  ''Mode''
    *  ''Current'' : 現在(計算機時間で)の天体位置の表示
    *  ''Set'' : 特定時間の天体位置の表示
    *  ''SkyCheck'' : All Sky Cameraの最近20枚のデータをアニメーションして、空の変化を調べる

*  ''Date'' : Setモードで指定したい日付

*  ''HST'' : Setモードで指定したい時間(ローカルタイム)

*  ''ASC/TelStat''
    *  ''All Sky Camera'' : All Sky Cameraへのアクセスを開始する(デフォルトは5分間隔)
    *  ''Hide Objects unused in OPE file'' : OPEファイルでGetObjectに使われていない天体を隠す
    *  ''Hide Objects and Characters'' : 天体と文字を隠す(空をクイックチェックしたいときなどに使用)
    *  ''Telescope Status'' : Gen2のステータスサーバーに接続し望遠鏡の位置情報を取得する(3秒間隔) (要XMLRPC)

*  ''Action''
-- ''Set Date & Time'' : Setモードで指定した時間の天体位置計算を実行する  
Currentモードでこのボタンを押すと現在の時刻が__Date__および__HST__の項目にセットされる
    *  ''Evening'' : Setモードで指定した日付の夕方(日没+24分)に時刻を設定する
    *  ''Rew'' : Setモードで逆送りのアニメーションを行う
-- ''FF'' : Serモードで順送りのアニメーションを行う  
これらのアニメーションは同じボタンを押すと停止する
    *  ''Mornning'' : Setモードで指定した日付の明け方(日の出-24分)に時刻を設定する

- ''Sz.'' : フォントサイズを変更する  


##  Object List Window [#na1daae2]
###  Main Target タブ [#v209e856]
#ref(hskymon_List.png)
&color(red){[[Main Window>#w27f2766]]で天体をクリックするとこのタブのリストと連動して天体を選択することができる。};  
どの項目をテーブルに表示させるかは、[[Properties>#m37c6adb]]で指定することができる。
1.  チェックボタン : 天体をSky Monitor上に表示するかどうかのチェック
+ ロックマーク : 望遠鏡が観測している(と思われる)天体をマークし、すばるロゴを表示する (要XMLRPC)  
天体座標と現在望遠鏡の移動時間が2秒(1度角)以内でかついちばん近いものを"観測している"と判断してマークする  
もちろん、導入時のオフセットやディザリング等で入力されている座標と実際に望遠鏡が向いている座標は微妙にことなるので必ずしも正確ではない
1.  番号 : (OPEファイルの番号)-(OPEファイル内での通し番号)。 (Sort可)
1.  ''Def.'' : OPEファイル内での定義名 (Sort可)。&color(red){デフォルトでは非表示なのでメニューの''Info''→''Properties''→''Obj.List''でチェックを入れる必要がある。};
1.  ''Name'' : 天体名。OPEファイル毎に色分けされる (Sort可)
1.  ''Az'' : Azimuth [deg] (Sort可)
Azはウィンドウ下部にある__AzEl__の項で表示範囲(デフォルトは-180〜180)を変えることができる
1.  ''El'' : Elevation [deg] (Sort可)
1.  上昇/下降マーク : 天体の現在の移動の状態をしめす
    *  青 : El > 60
    *  緑 : 30 < El < 60
    *  黄 : 15 < El < 30 (ADCの補償範囲外)
    *  赤 : 0 < El < 15 (望遠鏡は向けられない) 
    *  表示なし : El < 0
1.  ''Max. El'' : 最大Elevation [deg] と北(N)を通過するか南(S)を通過するかの表示 (Sort可)。&color(red){デフォルトでは非表示なのでメニューの''Info''→''Properties''→''Obj.List''でチェックを入れる必要がある。};
1.  ''Sec Z'' : 天体のAirmass (sec(z))。&color(red){デフォルトでは非表示なのでメニューの''Info''→''Properties''→''Obj.List''でチェックを入れる必要がある。};
1.  ''HA'' : Hour Angle [hour] (Sort可)
1.  ''Slew'' : 現在の望遠鏡の位置から移動にかかる時間 [min&sec] (Sort可/要XMLRPC)
+ ''AD'' : 大気分散 [arcsec]  
観測波長とガイド波長の間の大気分散による距離。それぞれの波長は[[Properties>#m37c6adb]]で指定できる(デフォルトは3500〜6500)
+ ''Ang'' : 大気分散(天頂)方向に向けるためのPosition Angle [deg]  
N=0deg, E=90degとした場合
1.  ''H-PA'' : HDSをw/o ImRで使用したときの現在のPosition Angle [deg] &color(red){デフォルトでは非表示なのでメニューの''Info''→''Properties''→''Obj.List''でチェックを入れる必要がある。};
1.  ''Moon'' : 月との離角 [deg]。&color(red){デフォルトでは非表示なのでメニューの''Info''→''Properties''→''Obj.List''でチェックを入れる必要がある。};
1.  ''RA'' : 天体の赤経 [hhmmss.ss] (Sort可)
1.  ''Dec'' : 天体の赤緯 [+ddmmss.ss] (Sort可)
1.  ''Epoch'' : 座標分点 [year]
1.  ''Note'' : コメント (CSVリストで読み込んだ場合のみに表示される)

###  Main Target タブ下部のコマンドボタン [#e9eef3d3]
#ref(hskymon_List_Com.png)
テーブル上で天体を選択してからそれぞれのボタンを使用する。  

*  ''Plot'' : [[天体の高度等のPlot Window>#m6e2b5a2]]を表示させる
*  ''AD'' : [[大気分散視差(Atmospheric Dispersion)のチャート>#f2bd3cfb]]を表示させる
*  ''Finding Chart'' : [[Finding Chart Window>#lbe2481e]]の表示
*  ''Add'' : 天体の追加。SIMBADまたはNED上で天体名で検索をし、座標を得ることもできる。
#ref(hskymon_AddObj.png)
*  ''Del'' : 天体の削除。
*  ''Up'' : 天体をテーブル上でひとつ上に移動させる
*  ''Down'' : 天体をテーブル上で一つ下に移動させる

*  ''AzEl'' : Azimuth表示の変更。変更したい場合は選択したのちに右側をリロードボタンを押す。
    *  -270 : -270 < Az < +90
    *  Normal : -180 < Az < +180
    *  +270 : -90 < Az <+270
*  リロードボタン : 天体位置のアップデート (普通は一分間隔でおこなっているので必要ない)

*  ''Browse'' : ブラウザを立ち上げ、各種Webサービスにアクセスする。アクセスできるサービスは以下の通り。これらのいずれかを選択して右側の''Go''ボタンを押す。
    *  SIMBAD 
    *  NED
    *  SDSS (Data Release 8)
    *  MAST (Mikulski Archive for Space Telescopes) : HSTなど中心の観測データベース 
    *  MAST Portal : 上記のインタラクティブサイト
    *  IRSA : NASA/UOAC Ubfrared Science Archive : IR中心の観測データベース
    *  Spitzer Archive
    *  CASIS (Cornel Atlas of Spitzer/IRS Sources) : Spitzer/IRSの簡易解析済みスペクトル 

*  ''Standard'' : Main Tagetタブで選択した天体の周囲で標準星を探す。選択できるデータベースは以下の通り。これらのいずれかを選択して右側の''Search''ボタンを押す。結果は[[Standard タブ>#ue1eeae2]]に表示される。
    *  Standard Locator : [[Main Target タブ>#v209e856]]で選択した天体の周囲で、指定した明るさの''UKIRT Faint Standards'', ''HIPPARCOS'', ''SAO'' の各カタログに含まれる天体を探す。
    *  Rapid Rotator : [[Main Target タブ>#v209e856]]で選択した天体の周囲で、高速自転星を探す。
-- Mid-IR Standard : [[Main Target タブ>#v209e856]]で選択した天体の周囲で、指定したIRASフラックスを持つ天体を探す。  
&color(red){上記３つはSIMBADにHTTP経由で検索をかける。};((テンポラリとして /tmp/database_fc.xmlというファイルが作られます))  
以下はプログラム内部にデータベースを持つ。
    *  ESO Opt/UV Standard : [[ESOのOptical and UV spectrophotometric standard:https://www.eso.org/sci/observing/tools/standards/spectra.html]]に記載されている天体を表示する。
    *  IRAF 1D-std (spec16/50) : IRAFのonedspecのstandardのうちspec16とspec50に記載されている天体を表示する。
    *  HST CALSPEC : [[HSTのCALSPEC:http://www.stsci.edu/hst/observatory/crds/calspec.html]]に記載されている天体を表示する。
    *  HDS Efficiency : Subaru HDSの効率測定で使用するspectrophotometric standardを表示する。

###  Standard タブ [#ue1eeae2]
#ref(hskymon_List_Std.png)
[[Main Taget タブ>#v209e856]]のStandard Searchで検索した標準星のリストを表示する(&color(red){最大100天体まで};)。  
見つかった標準星はメインウィンドウに
#ref(hskymon_Stdanime.gif)
のようにピンク色のサークルで表示される。赤枠はリストで選択している標準星。結果をDist.(ターゲットからの距離[deg])でソートするとよい。
*  ''Find Standard'' : 標準星の再検索。
*  ''Display Standards in SkyMon'' : メインウィンドウへの標準星の表示ON/OFF。
*  ''Browse'' : リストで選択した天体をSIMBADで検索しブラウザで表示する。
*  ''OPE Def.'' : OPEファイル用の天体定義を作成。右端の''Copy to clipboard''でクリップボードにコピーしてエディタなどへ転記する。

###  Finding Chart タブ [#va3a6d05]
#ref(hskymon_List_FC.png)
[[Finding Chart Window>#lbe2481e]]でデータベース検索した天体のリストを表示する(&color(red){最大500天体まで};)。  
各ボタンは[[Standard タブ>#ue1eeae2]]でのそれらに準ずる。

##  Plot Window [#m6e2b5a2]
#ref(hskymon_Plot.png)
###  コマンド [#z11a34b5]
#ref(hskymon_Plot_Com.png)
*  ''Parameter'' : 縦軸にプロットするパラメーター
    *  ''Elevation'' : 天体の高度
    *  ''Azimuth'' : 天体のAzimuth (-180〜180で表示)
    *  ''Atmospheric Dispersion'' : 大気分散量と分散方向のPosition Angle
    *  ''AD-PA vs El.'' : 大気分散方向のPosition Angleと天体高度の同時表示
    *  ''Separation from the Moon'' : 月との離角と天体高度の表示
    *  ''HDS PA w/o ImR'' : イメージローテータ(ImR)を仕様していない場合のNsOpt HDSでのスリットPosition Angleの表示
*  ''Action''
    *  ''Refresh'' : 再描画 (Currentモードでは一分間隔で更新されるので使う必要はない)
    *  ''Quit'' : ウィンドウを閉じる
    *  ''Save as PDF'' : プロットをPDFに保存する
    *  ''Print Out'' : プロットを印刷する
-- ''Plot Moon'' : 月を表示する (天体高度のみ)  
&color(red){月の軌道計算は時間がかかるので、多少動作が重くなる};。
*  ''Plot''
    *  ''Single Object'' : Object List Windowで選択されている天体のみをプロット
    *  ''Selected Objects'' : Object List のテーブルのチェックボタンでチェックされている天体のみを表示する
    *  ''All Objects'' : 全天体をプロット
*  ''Centered on'' : 表示(X軸)中心
    *  ''MidNight'' : 深夜24時
    *  ''Current'' : 現時間(を左端から1/4の位置に固定)
    *  ''Meridian'' : 天体の南中時刻

###  ホイールスクロール [#q9369026]
マウスのホイールを使って、X軸方向の表示を拡大・縮小させることができます。

##  Finding Chart Window [#lbe2481e]
#ref(hskymon_FCanime.gif)
###  コマンド [#j9c0f46f]
*  ''Image Source'' : &color(red){ここの枠内を変更した場合は次の''Download & Redraw''ボタンを押して画像を再取得する必要がある};
#ref(hskymon_FC_Source.png)
    *  ''Download & Redraw'' : ファインディングチャート画像の再取得
-- ''Image Source'' : チャートに使う画像のsource  
NASA SkyView, SDSS, ESO, StSciなどにHTTP経由でアクセスして画像を取得する((テンポラリとして /tmp/dss.html /tmp/dss.jpg 等のファイルが作られます))。
-- ''Size'' : 取得する領域一辺サイズ [arcmin]  
指定できるのは正方形のみ。Instrumentを変更すると自動的にこの値は変更される。
    *  ''Scale/Color'' : SkyViewへのアクセスでは、表示スケール(Linear/Log/Sqrt/HistEq/LogLog)と反転(''Inv'')を指定できる。

*  ''Instrument'' : 観測装置のフィールドの描画。&color(red){この枠内を変更した場合は次の''Redraw''ボタンを押して再描画する必要がある};
#ref(hskymon_FC_Instrument.png)
    *  ''Redraw'' : 装置の再描画
    *  ''Instrument'' : 観測装置の選択
    *  ''Detail'' : 観測装置のディテールを表示するか否か
-- ''PA'' : Position Angle [deg]  
SupCamでは(zviewで見て)North is Up=90deg, East is up=0deg、HSCではNorth is Up=-90deg, West is up=0degとしている。  
それ以外ではNorth is up=0deg, East is up=90deg
    *  ''Flip'' : 画像を左右反転(鏡像)にする。

- ''SIMBAD'' or ''NED'' : 表示しているファインディングチャート内でSIMBADもしくはNEDでデータベース検索を行うことができる。  
リストは最大500天体まで検索を行う。NEDの場合は特に膨大になる場合があるので、視野が広い場合は注意する((NEDでは検索範囲外から内向きにしか検索できないようである))。
#ref(hskymon_FC_SIMBAD.png)
    *  ''Query'' : データベース検索をHTTP経由で行う((テンポラリとして /tmp/database_fc.xmlというファイルが作られます))。
    *  ''Disp'' : 検索結果のチャートへの表示のON/OFF。
    *  ''Auto'' : チェックすると新たにファインディングチャート画像を検索するたびにデータベース検索も自動で行う。
    *  ''Search Param.'' : データベース検索の設定ウィンドウを開く。どちらのデータベースを参照するか、検索条件などを変更できる。
#ref(hskymon_FCDB_conf.png)
-- SIMBADで検索を行った場合は天体の''固有運動''を表示できる。  
&color(green){緑線と点};で表示したのが、2000年分点と観測日時(メインウィンドウのDateで表示した日時)の間の差異になる。  
天体リスト[[Finding Chart タブ>#va3a6d05]]の__OPE Def.__で定義を作成した場合は、固有運動を考慮した座標(緑点の位置)が自動的に入る。
#ref(hskymon_FC_ProperMotion.png)
(画像はバーナード星)

*  ''Action''
#ref(hskymon_FC_Action.png)
    *  ''Save as PDF'' : チャートをPDFに保存する
    *  ''Print Out'' : チャートを印刷する
    *  ''Show Help'' : ファインディングチャートWindowに対するヘルプを表示する。
    *  ''Quit'' : Finding Chart Windowを閉じる

###  マウスクリック/スクロール [#ze101a37]
    *  左クリック(データベース検索天体を表示しているとき) : 検索天体の選択。[[Finding Chart タブ>#va3a6d05]]と連動する。
    *  中クリック : クリックした点を表示中心に移動。
    *  右クリック : 二点間の距離を表示。(三点目でクリア)
    *  ホイールスクロール : カーソル付近での画像の拡大 (5段階まで)。
    *  ALT + ホイールスクロール :  中心を変えずに画像を拡大 (5段階まで)。
    *  SHIFT + ホイールスクロール : 5度刻みでPAを回転。
    *  CTRL + ホイールスクロール : 1度刻みでPAを回転。

##  AD Chart Window [#f2bd3cfb]
#ref(hskymon_AD.png)
現在の大気分散の模式図を表示する。
*  ''Action''
    *  ''Quit'' : AD Chart Windowを閉じる
    *  ''Redraw'' : 再描画(通常は一分間隔で自動更新される)
*  ''Instrument'' : 下記を選択した上で、Position Angleおよび像の左右反転(Flip)の有無を選択する
    *  ''ImR / InR'' : イメージローテータもしくはインストゥルメンタルローテータにより、Position Angleを固定できる場合
    *  ''HDS (w/o ImR)'' : NsOpt HDSでイメージローテータを使用していない場合(Position Angleは自動計算される)
    *  ''HDS (zeinth)'' : NsOpt HDSでイメージローテータをzenithモードで使用した場合(Position Angleは自動計算される)。必ず青い光が画面垂直上側にくる(はず)。
- ''Wavelength'' : ターゲットとガイド星の波長 [&#197;]  
波長の長い方が赤、短い側が青で自動的にプロットされる
*  ''Seeing'' : プロットする星のシーイングサイズ [arcsec]
*  ''Plot'' : プロットする範囲 [arcsec]

##  Properties Window [#m37c6adb]
ここで変更する各種設定は__Save__した場合は~/.hskymonに保存され、次回起動時からも反映される。

###  Observatory [#g8c0d788]
観測所の設定。デフォルトはもちろん__すばる__だが、他の観測所にも流用できる。
#ref(hskymon_Prop_Observatory.png)
*  世界各地の主な望遠鏡の位置があらかじめ登録されている他、マニュアルで新規の望遠鏡を指定することができる。
*  すばるのslewing speed はAz/Elともに0.5 deg/sec。
*  Pointing Analysisによる補正値は入力しなくてよい。

###  AllSky Camera [#va8571eb]
全天カメラの設定。デフォルトはCFHTのASIVA (Mid-IR)。
#ref(hskymon_Prop_AllSky.png)
*  これも各地のカメラを登録しているが、マニュアルで新規のカメラを登録することができる。
*  その場合は天頂に相当するピクセル値、水平線までのの直径、North is Upにするときの回転角などを入力する必要がある。
*  デフォルトの更新頻度は120secおき。
*  デフォルトでは20枚の画像をオンメモリで処理し、temporary fileは残さない。

###  Atmospheric Dispersion [#m13e816a]
大気分散を計算する際のパラメータ。
#ref(hskymon_Prop_AD.png)

###  Object List [#uc53338a]
天体リスト([[Main Target タブ>#v209e856]])の表示項目。
#ref(hskymon_Prop_List.png)

###  Telescope Status [#z6316031]
Gen2に接続する際のステータスサーバの設定(要XMLRPC)。
#ref(hskymon_Prop_TelStat.png)

###  Browsing [#y3e4fd30]
ブラウザ関連の設定。
#ref(hskymon_Prop_Browsing.png)
*  Windowsではブラウザを指定しなくてよい（システムデフォルトのブラウザを使う)。
*  Finding ChartでSkyViewの任意の３つのバンドのイメージから擬似三色合成画像を作ることができる(SkyView RGB Composite)。
その際の各色の設定をここで決めることができる。

###  Color/Font [#xb508d1a]
フォント・色の設定。
#ref(hskymon_Prop_Color.png)
*  メインウィンドウで表示する天体名の色・フォントの設定。
