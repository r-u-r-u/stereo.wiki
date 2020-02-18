## Iterative Closest Point (ICP)
PCLに実装がある3Dマッチング  
論文:Efficient Variants of the ICP Algorithm([pdf](http://www.pcl-users.org/file/n4037867/Rusinkiewicz_Effcient_Variants_of_ICP.pdf))

ICPは**ある程度合わせてある点群**同士をより高精度に合成させる際に用いられる手法.  
2DのSLAMでもよくつかわれるっぽい.  

## SHOT Feature Matching
3D点群のSHOT特徴量を計算し,それらのマッチングを求める手法.  
PCLでできるっポイけど自分の環境はうまくいってない.[参考](http://pointclouds.org/documentation/tutorials/correspondence_grouping.php)  