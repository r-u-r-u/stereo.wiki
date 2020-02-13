# Visual SLAM 関連資料置き場

## イントロ的資料  

[V-SLAMに関するMathworksの資料](https://jp.mathworks.com/discovery/slam.html)
### V-SLAMに関する動向が軽く書いてあるブログ  
[趣味なし奴のメモ帳](https://noshumi.blogspot.com/2017/07/orb-slam.html)
## V-SLAMの手法  
 - 疎:PTAM,ORB-SLAM  
 - 密:DTAM,LSD-SLAM,DSO,SVO  

## 最近のvisual-SLAMで精度の高そうなもの(Direct Sparse Odometry)  
### 単眼
 - [DSO](https://vision.in.tum.de/research/vslam/dso)  
 - [pdf](https://arxiv.org/pdf/1607.02565.pdf)  
論文の内容を日本語で解説してるslide  
 - [kanekoさん](https://www.slideshare.net/MasayaKaneko/direct-sparse-odometry)  
 - [takakiさん](https://www.slideshare.net/KenTakaki/slam-direct-sparse-odometry)  

[dso_rosを試している例1](https://tenteroring.luna.ddns.vc/tenteroring/2018/06/1781)  
dsoのビルド,dso_rosのcatkin_makeはjetson_nano上で成功した.  

### ステレオ
 - [stereo DSO](https://vision.in.tum.de/research/vslam/stereo-dso)  
 - [pdf](https://arxiv.org/pdf/1708.07878.pdf)  

ほかのV-SLAMやstereo visionとなると,DeepLearning的手法が精度の面では強そう.  