## 相関法
### _Block Matching_
Included:OpenCV, OpenCV with CUDA  


### _Semi-Global Block Matching_
Included:OpenCV  
OpenCVではSADを用いて相関を計算している  

下記サイトは相関の計算方法がOpencVとは違うが,実装手法は参考になった.  
画像のセンサス変換+ハミング距離で相関を計算してる  
参考:[Daily Tech Blog - Semi Global Matchingと動的計画法](http://daily-tech.hatenablog.com/entry/2018/10/20/125423)  

### 相関の計算について
[参考書庫-画像の相関](http://www.sanko-shoko.net/note.php?id=f7j3)のサイトに相関値の計算方法についてまとめられてる  
## 確率伝搬法
### _Belief Propagation_
Included:OpenCV with CUDA  
論文:Stereo Matching Using Belief Propagation([pdf](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.86.9063&rep=rep1&type=pdf))  

### _Constant Space Belief Propagation_
Included:OpenCV with CUDA  
論文:A Constant-Space Belief Propagation Algorithm for Stereo Matching([pdf](http://vision.ai.illinois.edu/publications/yang_cvpr10a.pdf))
## バイラテラルフィルタによる視差マップの補正
Included:OpenCV with CUDA  
[OpenCVwithCUDAでの実装](https://docs.opencv.org/4.2.0/d8/d4f/classcv_1_1cuda_1_1DisparityBilateralFilter.html)  

[pdf](https://www-robotics.jpl.nasa.gov/publications/Adnan_Ansar/3dpvt.pdf)  