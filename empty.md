[初期にinstallされているopencvのうち消すべきファイル/フォルダ]

コマンドラインで消そうとするとtypoで違うものを消してしまう場合があるので
$ sudo nautilus
で管理者権限を持たせたGUIで操作することを推奨.

・ライブラリ
"/usr/lib"か"/usr/local/lib"にあるlibopencvとつくもの
２つ以上のバージョンが共存しているときはso.x.x.xのx.x.xが消したいバージョンと同じものを消す.

・ヘッダファイル
"/usr/include"か"/usr/local/include"にあるopencvフォルダ

・各種バイナリファイル
"usr/bin"にある"opencv_"とつくファイル.
コマンドラインでopencv_versionと打つとopencvのバージョン情報を見られるのでinstall後に確認することができる.

・その他のファイル
"/usr/share"にあるopencv関係のファイル全消し

[opencvのビルド情報の確認]
コマンドライン上にてopencvのビルド情報が確認できる
```
$ python //pythonを起動
>>> import cv2 #opencvをインポート
>>> print(cv2.getBuildInformation()) #ビルド情報の表示
```

[ROSとCUDAを組み合わせる]
下のブログエントリを参考にするとできた(ROS melodic+CUDA 10.0で動作確認済み)
https://ipx.hatenablog.com/entry/2018/05/21/102659
OpencvのMatをcudaで扱える形式に自前でできるようになると.OpenCV with CUDAをROSに対応させる必要はなくなるかも.

[ROS kineticとOpenCV3.2.0 with CUDA8.0]
https://qiita.com/kendemu/items/a805b0b9828b6f6031db

ROS lunarまではros-<distro>-opencv3の形でインストールできたが,
melodicからはこの形での配布はなくなったので,
上記のやり方はできない(ros-melodic-opencv3が存在しない)

また,自前でbuildしたopencvをincludeしてもbuildまではできるが,
link先が強制的にmelodicの初期状態(3.2.0)に持っていかれるため,
CUDAを使おうとしても実行時にエラーを吐く.

[OpenCV+CUDAの環境構築]
https://qiita.com/kc1210yone/items/4dcb731123f46a5f735d

上記のやり方でさくっとbuildが通せた.
そのままの状態だとビルドに2時間程度かかる.(jetson nanoの場合)
「ビルド準備」の段階でテストのビルドをoffにするとビルド時間が減るかも

[rosbook-pkgsのOpenCV4対応]
そのままだとrosbook-pkgsはopencv3なのでC-likeな書き方の部分でビルドできない.
CV_WINDOW_AUTOSIZE -> cv::WINDOW_AUTOSIZE
のようにCV_をcv::にすれば通るようになる.
しかし
CV_AA -> cv::LINE_AA
CV_GUI_NORMAL -> cv::WINDOW_GUI_NORMAL
という場合もある.単純に書き換えただけでできない場合はぐぐれば出てくる.

OpenCVに標準搭載されているBlockMatching/SemiGlobalBlockMatchingはCPUでは重い上に精度が出にくかった.
CUDAで実行したところ動作速度は格段に上昇していた(と思う)


