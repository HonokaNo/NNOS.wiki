Welcome to the NNOS wiki!

# 内容/ファイル
ここは今のところNNOSのファイルを配布するところになっています。
![動作イメージ](wiki/img/runimg.png)


[ver.1.0 download](wiki/file/NNOS_1.0.zip)

# 推奨(必要)スペック
IntelのCPUである必要があります
今どき買えるCPUであれば大丈夫でしょう
メモリは64MB以上あれば基本問題ないです
古い機体以外はほぼ満たされているでしょう

~~まあ仮想環境だから関係ないけど~~

# 実行方法
中に入っているrun.batを実行すると自動でOSが起動します。<br>
windowsしか対応していません。<br>
macやlinuxはbatファイルを読んでその通りにコマンドを打てば動くとは思います

# コマンドざっくり紹介
(いつかREADME作ります)

**gview [画像ファイル]**<br>
画像ファイルを表示できます<br>
night.bmpとfujisan.jpgがこのOSには入っています<br>
fujisan.jpgは画像が大きいのでウィンドウを動かすのが大変です<br>

**mmlplay [mmlファイル]**<br>
ビープ音で音楽を鳴らします<br>
この中に入っているqemuでは音が鳴りません(泣)<br>

**tview [-tタブサイズ -w横幅文字数 -h縦幅文字数][テキストファイル]**<br>
テキストファイルを表示します<br>
この中に入っている面白そうなテキストは<br>
_ipl.nas daigo.mml daiku.mml fujisan.mml kirakira.mml euc.txt_<br>
です euc.txtはデフォルトだと文字化けします(詳しくは後述)

**langmode [0/1/2]**<br>
言語モードを変更します
0:ASCII 1:SJIS 2:EUC-JP
ファイルによっては文字化けすることがありますがエンコードを変えるとうまくいくでしょう
(テキストファイルはすべて3つのうちどれかで表示されるようになっています)

**invader**<br>
インベーダーゲーム　ピコピコ<br>
左右で動き、スペースでビームを打って敵を倒しましょう。<br>

**mem**<br>
メモリの使用量を表示します<br>

**dir**<br>
入っているファイルを表示します
