這個類別使用陀螺儀、PID控制機器人朝向特定方位移動

Package `org.team6083.lib.auto`

```java
Gyro gyro = new ADXRS450_Gyro();
GyroWalker gyroWalker = new GyroWalker(gyro);
```

# 設定目標方位

使用 `setTargetAngle​(double angle)` 設定目標方位， `GyroWalker` 會自動調整輸出轉向到目標方位。

```java
gyroWalker.setTargetAngle(90); //set target to 90 deg
```

# 使用 `GyroWalker` 控制

使用 `calculate​(double leftSetPower, double rightSetPower)` 計算輸出值

```java
gyroWalker.calculate​(0.5, 0.5);
```
在計算完成後，使用 `getLeftPower()` & `getRightPower()` 取得左、右馬達輸出值

```java
double leftSpeed = gyroWalker.getLeftPower();
double rightSpeed = gyroWalker.getRightPower();
```

# 調整PID參數

目前 `GyroWalker` 只有支援 kP, kI，還不支援kD控制。

使用 `setkP()` & `setkI()` 設定 kP, kI。

```java
double kP = 0.001;
double kI = 0.005;

gyroWalker.setkP(kP);
gyrowalker.setkI(kI);
```
