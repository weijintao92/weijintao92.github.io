---
title: react-native-linear-gradient
tags:
  - 渐变
  - gradient
  - ui
---


### react-native-linear-gradient说明
[npm参考](https://www.npmjs.com/package/react-native-linear-gradient)

### android安装
```
npm install react-native-linear-gradient --save
```


1. 在 android/settings.gradle
```js
include ':react-native-linear-gradient'
project(':react-native-linear-gradient').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-linear-gradient/android')
```
2. 在android/app/build.gradle添加：
```js
dependencies {
    ...
    implementation project(':react-native-linear-gradient')
}
```