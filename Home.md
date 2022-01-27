Welcome to the OverRobotLib wiki!

OverRobotLib JavaDocs:
[https://team6083.github.io/OverRobotLibDocs/index.html](https://team6083.github.io/OverRobotLibDocs/index.html)

# Add this library to your project

**目前最新版本**
![Latest version](https://maven-badges.herokuapp.com/maven-central/io.github.team6083/overrobotlib/badge.svg)

## 使用 **GradleRIO**

加入以下幾行到 **build.gradle** 的 `repositories`

```gradle
maven {
    mavenCentral()
}
```

如果沒有 `repositories` 的話，就在 `dependencies` 區塊的前面自行加上
Example.

```
repositories {
    maven {
        mavenCentral()
    }
}
```

另外，在 `dependencies` 加入以下( `<version>` 是版本名稱)

```gradle
compile 'io.github.team6083:overrobotlib:<version>'
```
這樣就可以使用 `OverRobotLib` 了