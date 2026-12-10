---
title: ReactNativeContacts使用说明
tags:
  - ReactNativeContacts
  - 通讯录
---

### ReactNativeContacts
- [GitHub仓库地址]](https://github.com/morenoh149/react-native-contacts)

### ReactNativeContacts说明
>借助这个组件可以对手机通讯录，进行增、删、改、查。
## 安装

### npm

```
npm install react-native-contacts --save
```

### yarn

```
yarn add react-native-contacts
```


## Android 配置
1. In `android/settings.gradle`

```gradle
...
include ':react-native-contacts'
project(':react-native-contacts').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-contacts/android')
```

2. In `android/app/build.gradle`

```gradle
...
dependencies {
    ...
    implementation project(':react-native-contacts')
}
```
3. 如果你的React Native 的版本大于等于 0.60，那么不要进行下面的注册操作。
```java
//  MainApplication.java
import com.rt2zz.reactnativecontacts.ReactNativeContacts; // <--- import

public class MainApplication extends Application implements ReactApplication {
  ......

  @Override
  protected List<ReactPackage> getPackages() {
    return Arrays.<ReactPackage>asList(
            new MainReactPackage(),
            new ReactNativeContacts()); // <------ add this
  }
  ......
}
```


## 权限配置
配置文件目录：android\app\src\main\AndroidManifest.xml
```xml
<uses-permission android:name="android.permission.WRITE_CONTACTS" />
```

### API 22 and below
Add `READ_CONTACTS` and/or `WRITE_PROFILE` permissions to `AndroidManifest.xml`
```xml
<uses-permission android:name="android.permission.READ_CONTACTS" />

```