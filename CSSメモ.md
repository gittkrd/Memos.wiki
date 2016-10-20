

##グラデーション（線形）
http://dotinstall.com/lessons/basic_css3_v2/31912

background-image: linear-gradient(開始の色, 終わりの色); で指定
方向指定、3色や割合指定、繰り返し（repaeting-linear-gradient）も可能
```
div {
  width: 200px;
  height: 200px;
  /*background-image: linear-gradient(skyblue, blue);*/
  /*background-image: linear-gradient(to top left, skyblue, blue);*/
  /*background-image: linear-gradient(45deg, skyblue, blue);*/
  /*background-image: linear-gradient(lightgreen, skyblue, blue);*/
  /*background-image: linear-gradient(lightgreen 10%, skyblue 70%, blue);*/
  background-image: repeating-linear-gradient(lightgreen, skyblue 20px);
}
```
##グラデーション（円形）
http://dotinstall.com/lessons/basic_css3_v2/31913
radial-gradient()

楕円はellipse,正円はcircle、一番遠い辺はfartest-side、繰り返しはrepeating-radial-gradient

```
div {
  width: 200px;
  height: 200px;
  /*background-image: radial-gradient(skyblue, blue);*/
  /*background-image: radial-gradient(at 30px 40px, skyblue, blue);*/
  /*background-image: radial-gradient(ellipse 20px 30px at 30px 40px, skyblue, blue);*/
  /*background-image: radial-gradient(circle 20px at 30px 40px, skyblue, blue);*/
  /*background-image: radial-gradient(farthest-side at 30px 40px, skyblue, blue);*/
  background-image: repeating-radial-gradient(
    skyblue, blue 20px);
}
```
##影をつける（box-shadow, text-shadow）


