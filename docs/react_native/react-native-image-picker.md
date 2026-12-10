---
title: React Native Image Picker
tags:
    - image
    - 选择图片
    - 照相机
    - camera

---


### 注意
`我当前使用的react native 版本为："react-native": "0.63.4"`
### React Native Image Picker 简介
>这是要给用于选择手机上的图片或视频的组件


### 安装
>npm i react-native-image-picker

### 链接库
####  android\settings.gradle
```js
include ':react-native-image-picker'
project(':react-native-image-picker').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-image-picker/android')
```
#### android\app\build.gradle
```js
dependencies {
     implementation project(':react-native-image-picker')
}
```
#### 设置`AndroidManifest.xml` 

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
  package="com.social_app" xmlns:tools="http://schemas.android.com/tools">
................
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-sdk tools:overrideLibrary="com.imagepicker"/>
    <application
      android:requestLegacyExternalStorage="true">
................
    </application>

</manifest>

```

#### `注册react native picker`我是没有进行注册，最开始注册了之后反而报错了。应该是0.6版本以上的版本，引入大多数的第三方包都不需要注册。
```java
//android\app\src\main\java\com\social_app\MainApplication.java
import com.imagepicker.ImagePickerPackage; // <-- add this import

public class MainApplication extends Application implements ReactApplication {
    @Override
    protected List<ReactPackage> getPackages() {
        return Arrays.<ReactPackage>asList(
            new MainReactPackage(),
            new ImagePickerPackage(), // <-- add this line
            // OR if you want to customize dialog style
            new ImagePickerPackage(R.style.my_dialog_style)
        );
    }
}

//android\app\src\main\java\com\social_app\MainActivity.java
// 1. 添加以下两行：
    import com.imagepicker.permissions.OnImagePickerPermissionsCallback; // <- add this import
    import com.facebook.react.modules.core.PermissionListener; // <- add this import

    public class MainActivity extends ReactActivity {
        // 2. 添加如下一行：
        private PermissionListener listener; // <- add this attribute

        /**
         * Returns the name of the main component registered from JavaScript.
         * This is used to schedule rendering of the component.
         */
        @Override
        protected String getMainComponentName() {
            return "native_camera";
        }
    }
```

### 使用过程中可能会遇到的问题

1、报错 提示 image-picker 和 sdk 版本问题 ，可以打开你项目下android/app/src/main/AndroidManifest.xml文件添加以下两行代码：

![在这里插入图片描述](https://img-blog.csdnimg.cn/img_convert/fdd7345e346509db10fe59dfc3b12396.png#pic_center)

```
xmlns:tools="http://schemas.android.com/tools"
<uses-sdk tools:overrideLibrary="com.imagepicker"/>
```

### 调试错误

- `Task :app:processDebugManifest FAILED`
>错误的原因：其实这种Manifest merger可以归结为，AndroidManifest.xml或者build.gradle中的配置问题。详细错误，可看gradle console即在as右下角位置。

#### 打包错误
- 原因：
>这个问题原本不是rn版本的问题，原因是0.61.3将Android SDK的版本更新到28了，这与有些原生代码的插件不兼容了，因为第三方更新不及时，SDK还是旧的版本。

![在这里插入图片描述](https://img-blog.csdnimg.cn/2021031215075064.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl8zOTc1MzUxMQ==,size_16,color_FFFFFF,t_70)
`修改这几个地方即可`

- 参考[ReactNative打包错误：Execution failed for task ':xxxxx:verifyReleaseResources'.](https://blog.csdn.net/hxl517116279/article/details/102982200)


### 参考
[react-native-image-picker 2.x版本和3.x版本（最新版本）的使用详解](https://www.cnblogs.com/freecolor/p/13992759.html)
[错误解析](https://blog.csdn.net/qq_30552993/article/details/74009129)