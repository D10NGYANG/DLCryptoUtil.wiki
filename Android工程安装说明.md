## 1. 配置maven镜像地址
### Gradle版本小于7
打开工程根目录的`build.gradle.kts`文件，修改`repositories`信息
```kotlin
allprojects {
    repositories {
        mavenCentral()
        maven("https://raw.githubusercontent.com/D10NGYANG/maven-repo/main/repository")
    }
}
```
### Gradle版本大于等于7
打开工程根目录的`settings.gradle.kts`文件，修改`repositories`信息
```kotlin
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven("https://raw.githubusercontent.com/D10NGYANG/maven-repo/main/repository")
    }
}
```

## 2. 添加依赖
打开工程目录的`build.gradle.kts`文件，修改`dependencies`信息
```kotlin
dependencies {
    // 加密解密工具，可以使用最新版本号替换动态版本号+
    implementation("com.github.D10NGYANG:DLCryptoUtil-jvm:+")
}
```

## 3. 混淆
```properties
-keep class com.d10ng.crypto.** {*;}
-dontwarn com.d10ng.crypto.**
```