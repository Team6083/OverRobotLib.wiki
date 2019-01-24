這個類別使用Encoder控制機器人走特定長度的路徑

Package `org.team6083.lib.auto`

# 建立 `EncoderWalker` 物件

`EncoderWalker` 需要左、右側的Encoder計算機器人行走距離。

建構式 `EncoderWalker(Encoder left, Encoder right, EncoderWalker.Mode mode)`

## 控制模式

`EncoderWalker` 有以下幾種控制模式

* **LeftOnly** 只使用左側Encoder
* **RightOnly** 只使用右側Encoder
* **Average** 使用兩側Encoder，並且將讀數平均
* **Both** 使用兩側Encoder，兩側都要達到目標值


```java
Encoder leftEnc = new Encoder(0,1);
Encoder rightEnc = new Encoder(2,3);
// define two encoder

EncoderWalker encWalker = new EncoderWalker(leftEnc, rightEnc, EncoderWalker.Mode.Average);
```