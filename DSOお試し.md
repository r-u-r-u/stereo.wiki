# ros kineticでDSO  
# kinetic
[wiki](http://wiki.ros.org/kinetic/Installation)に従ってinstall.  
# DSO
まずは[本家DSO](https://github.com/JakobEngel/dso)のREADMEのとおりにセットアップする.  
[Pangolin](https://github.com/stevenlovegrove/Pangolin)も忘れずに入れる.  
OpenCV4系列の場合,本家DSOはビルドエラーを吐くので[こっち](https://github.com/r-u-r-u/dso)を使うと良いかも.  

[dso_ros](https://github.com/JakobEngel/dso_ros)のcatkinブランチをcatkin_wsにclone
```
$ git clone -b catkin https://github.com/JakobEngel/dso_ros.git
```
```export DSO_PATH=[PATH_TO_DSO]/dso```したら```catkin_make```でビルド.

# 動かす  
1.カメラからimageを垂れ流すノードを作る  
2.dso_rosのdso_liveにimageとcalibを渡して実行  
参考にしたサイト:[DSOでAR ~ 2. ROSパッケージインストール-tetro](https://tenteroring.luna.ddns.vc/tenteroring/2018/06/1781)

# 動かした
pointgrayのカメラを使ってシャッタースピードや露光を固定して動かした.  
PC内臓のwebカメラでは,そこら辺を固定できなかったため失敗がちだったが,固定すると結構きれいにトラッキングできていた.  
ただ,画像サイズがでかすぎた(?)のかフレームレートが低く,早く動かすととらっきんぐできなくなってしまった.  
また,最初からnon-texturedな場所を映すと,多分キーフレームが作成できなくなって死ぬっぽい  
dso_stereoも試したいところ.  