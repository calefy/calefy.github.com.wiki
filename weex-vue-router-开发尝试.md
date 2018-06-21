
*这篇不成体系，大体尝试了基于vue-router改造weex-toolkit脚手架。更多内容请见[weex开发问题记录](https://github.com/calefy/calefy.github.com/wiki/weex-%E5%BC%80%E5%8F%91%E9%97%AE%E9%A2%98%E8%AE%B0%E5%BD%95)*

***


为了使用最新版的 weex + vue-router 开发多端应用，耗了差不多两周多的时间，才摸索出一个可用的方式，主要时间都用在测试各种组合上了。官方文档这么烂，也真是服了。

先上解决方式，有兴趣可以看看我的趟坑之旅。

## 解决方案

为了让web与native共用一套代码，有些地方web测试可以的，native会失效。因此代码要调整到两端都适应。

### 开发版本

- weex-toolkit：1.2.9
- vue: 2.5.11
- vue-router: 3.0.1
- weex-vue-render: 0.12.26

### web端解决方案

1. 使用 weex-toolkit 创建模板框架，安装router与vuex依赖 `npm i --save vue-router vuex vuex-router-sync`
2. 修改 `configs/webpack.common.conf.js`
  ```js
  // 1. 取消多入口打包方式：默认会递归遍历src目录下所有.vue文件，将其作为入口文件打包
  // getEntryFile();
  // 2. 设置web端与native端打包使用同一入口
  webEntry.index = weexEntry.index = helper.root('entry.js');

  // 3. 修改web端和native端的webpack打包配置，将Vue、weex-vue-render设为外部资源，不打入包中
  externals: { vue: 'Vue', 'weex-vue-render': 'weex' }
  ```
3. 修改 `web/index.html`，添加对 Vue、weex-vue-render 的全局js引入
  ```html
  <script src="./node_modules/vue/dist/vue.js"></script>
  <script src="./node_modules/weex-vue-render/dist/index.js"></script>
  ```
4. 修改 `src/entry.js`，添加router调用，同时增加相关依赖文件
  ```js
  import Vue from 'vue'
  import weex from 'weex-vue-render'
  import { sync } from 'vuex-router-sync'
  // 目前这个整体方案，andriod下不存在weex.init方法。
  // 如果web端使用weex.init()，其他本地依赖Vue的文件引用，需要放到init调用下面，
  // 否则加载不到如toast等weex的内部模块，且必须使用 require('...').default 方式
  //weex.init(Vue)
  //const router = require('./router').default
  //const store = require('./store').default
  //const App = require('./index.vue')
  import router from './router'
  import store from './store'
  import App from './index.vue'

  sync(store, router)
  new Vue(Vue.util.extend({ el: '#root', router, store  }, App))
  router.push('/') // 该句保证android端初始页面渲染
  ```
### android解决方案

开发android使用 Android Studio 3.0.1，创建一个新的项目，目录指向到 platform/android。

1. 在app的build.grandle中添加依赖：
  ```grandle
  dependencies {
    ...
    implementation 'com.android.support:support-v4:26.1.0'
    implementation 'com.android.support:recyclerview-v7:26.1.0'
    implementation 'com.alibaba:fastjson:1.2.9'
    implementation 'com.taobao.android:weex_sdk:0.16.0'
    implementation 'com.squareup.picasso:picasso:2.5.2' // 该依赖为ImageAdapter引用
  }
  ```
2. 根据官方文档 [集成weex到已有应用](https://weex-project.io/cn/guide/integrate-to-your-app.html)，实现或修改三个类文件： WXApplication.java、MainActivity.java、ImageAdapter.java
3. 修改AndroidManifest.xml，添加权限，指定Application
  ```xml
  <uses-permission android:name="android.permission.INTERNET"/>
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
  <application
        android:name=".WXApplication"
        ...
  ```
4. 为项目创建Assets文件夹，将打包生成的weex js文件拷贝到该目录下。


## 其他

1. weex提供的内部组件的 click 事件，应该是绑定到 touch 上了，浏览器中需要切换到手机模式才有效。



-----
-----

## 解决方法

weex开发主要的坑在于官方文档很凌乱，关键点、概念没有说明。自己根据一些demo摸索。

## 背景介绍

- 熟悉react开发，只看过vue.js文档
- 完全没有手机端开发经验，了解一些java
- 基于vue-router多页面开发，涉及播放部分，使用原生
- web端开发，手机端适配，增加开发效率

## 起步
1. 实验了weex-hackernews，可以正常使用
2. 想要使用最新内容，于是开始用weex-toolkit
3. toolkit生成的项目，
  - 递归src下每个.vue作为入口；手机端默认是预览界面，自己定制去掉顶部时，对初学者逻辑比较深
  - 没有范例介绍如何整合router，自己直接整合各种问题。这是最大问题

各种尝试无果后，返回hackernews，升级包，准备使用最新内容。结果各种白屏失败。

##成果
总体思路是，web端使用toolkit生成的代码，修改打包逻辑，仅余单页面入口即可，都是vue的知识；因android项目是platforms/android目录下，使用android studio生成最新干净的项目，参考hackernews和文档中代码，实现调用weex+js

### 打包调整

weex-toolkit生成了打包配置文件，主要在 `configs/webpack.common.conf.js` 中修改。

默认会递归遍历整个src目录下所有.vue文件，通过整合entry.js生成多个入口文件，放到.temp/ 目录下去调用。这时如果文件中有相对路径的引用，需要使用webpack中配置的alias:@，否则会因跑到.temp/下而无法调用。

