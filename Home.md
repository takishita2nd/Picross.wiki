# ピクロス解析パターン
##  解析パターン1
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/a07816c86238ffff1ec1cd718e3d7bc8.jpg)

* **数字の合計＋(数字の数ー１)＝マスの数**となった場合、その行・列の塗れるマスは確定する

## 解析パターン2
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/4e6a3ee49d2e75c647f7d3cc601009e2.jpg)

* マスクされていない空きマスが数字と一致する場合は、そのマスを塗る

## 解析パターン3
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/cad6868ee63a7c6549e8d03d7c7afcae.jpg)

* 塗られているマスが数字と一致する場合は、それ以外のマスをマスクする

## 解析パターン4
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/f388c7ac82610641cf11ee2a64cf2ae6.jpg)

* 一番小さい数字が塗れない空きマスはマスクする

## 解析パターン5
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/a709efcd869de78a9089702987a1c4a0.jpg)

* マスクされたマスのすぐ右隣に塗られたマスがあった場合、数字分塗る

## 解析パターン6
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/c28c8f611f14909d5b71bd514a1e3748.jpg)

* マスクされたマスのすぐ左隣に塗られたマスがあった場合、数字分塗る

## 解析パターン7
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/fbbededb6d201147a714d6cc3592bf0a.jpg)

* 数字が1つで、2箇所塗られている場合は、その間を塗る

## 解析パターン8
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/1300308aaa973554b7ad77b78f16328b.jpg)

* 空きマスに対して数字が1/2以上大きい場合、空きマスの中央を塗る

## 解析パターン9
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/5ea38e91e639deda88f5a80004290a45.jpg)

* 中央の塗られたマスから塗れないマスをマスクする

## 解析パターン10
![](https://taki-lab.site/bocci/wp-content/uploads/2020/05/b3bce589b07d7f739c9cf4ef5a8c0a70.jpg)

* 数字が2個ある場合、小さい方の数字+1を除いた空きマスの中央を塗る

## 解析パターン11
![](https://taki-lab.site/bocci/wp-content/uploads/2020/06/803f2de2ed4f3fd18d0e679d2d5a9110.jpg)

* 数字の一番大きい数分塗られている場合、その両端をマスクする

## 解析パターン12
![](https://taki-lab.site/bocci/wp-content/uploads/2020/06/2c672f69f96810c7b5a40e2c5a0a96f1.jpg)

* 塗られているポイントの数から、確実に塗れない空白部分をマスクする

## 解析パターン13
![](https://taki-lab.site/bocci/wp-content/uploads/2020/06/8375bc02dba5879cce164e71ed9727fa.jpg)

* すでに塗っている箇所が確定されていて、確実に塗れない空白部分をマスクする

## 解析パターン14
![](https://taki-lab.site/bocci/wp-content/uploads/2020/06/d9fe843e6c0079ad646abef142aea4dd.jpg)

* 数字と空いているマスを照合して塗る

