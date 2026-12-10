---
title: 安装React Devtools调试工具
tags:
  - ReactDevtools
  - Devtools
  - React Native 调试
---


### 安装React Devtools调试工具
在运行一个react项目的时候浏览器控制台会提醒你去安装react devtools调试工具

Download the React DevTools for a better development experience: https://fb.me/react-devtools

记录下我安装React Devtools调试工具的步骤： 

1、去git上下载react-devtools文件到本地，https://github.com/facebook/react-devtools 

2、进入到react-devtools-master文件夹，用npm安装依赖

3、安装依赖成功后，我们便可以打包一份扩展程序出来

npm run build:extension:chrome 
会在你的项目目录中生成一个新的文件夹，react-devtools -> shells -> chrome -> build -> unpacked文件夹

4、打开chrome扩展程序chrome://extensions/，加载已解压的扩展程序，选择第3步中的生成的unpacked文件夹。这时就会添加一个新的扩展程序react-devtools，并在你的浏览器右上角会有个react标志, 就表示成功啦。



### 调试工具,使用此命令安装下来的版本太低
npm install -g react-devtools

react-devtools


#打开手机debug模式
adb shell input keyevent 82