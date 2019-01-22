這個類別使用陀螺儀、PID控制機器人朝向特定方位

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