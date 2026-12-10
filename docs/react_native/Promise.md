---
titile: Promise笔记
tags:
 - promise
---

### Promise笔记
```js
import Axios from 'axios';
export default {
  // 经纬度反向解析
  regeo(params) {
    return new Promise((resolve, reject) => {
      Axios({
        method: 'get',
        url: 'https://restapi.amap.com/v3/geocode/regeo?parameters',
        params: {
          key: '4fa3c0f2d5cced992d5d61d64b17c6ac',
          location: `${params.longitude},${params.latitude}`,
        },
      })
        .then((res) => {
          resolve(res);
        })
        .catch((error) => {
          reject(error);
        });
    });
  },
};
--------------------


import Amap from './src/pages/utils/amap';
Amap.regeo({longitude: '103', latitude: '30'}).then((res) => {
      console.log(res);
    });
```


#   promise 使用
```js
//  resolve 和 reject 都是函数，其中调用 resolve 代表一切正常，reject 是出现异常时所调用的：

// 实例
new Promise(function (resolve, reject) {
    var a = 0;
    var b = 1;
    if (b == 0) reject("Diveide zero");
    else resolve(a / b);
}).then(function (value) {
      // throw new Error('有哪里不对了');
    console.log("a / b = " + value);
}).catch(function (err) {
    console.log(err);
}).finally(function () {
    console.log("End");
});
```

## 注意
- then 块默认会向下顺序执行，return 是不能中断的，可以通过 throw 来跳转至 catch 实现中断。

- resolve 和 reject 的作用域只有起始函数，不包括 then 以及其他序列；resolve 和 reject 并不能够使起始函数停止运行，别忘了 return。