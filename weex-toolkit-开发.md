使用weex-toolkit开发 v1.2.9，weexpack 1.1.1，创建中使用推荐项。

根据weex-ui推荐，使用单页面开发。

1. 页面中不要试图引入weex，它必须是一个全局项，否则android会报错，只要有错误，android都会报成 2013。同时 configs/webpack.common.conf.js 需要针对weexConfig指定weex是外部变量。
  ```js
  // .eslintrc.js 添加全局weex配置：
  globals: {weex: true, WXEnvironment: true}
  
  // configs/webpack.common.conf.js 中为weexConfig添加：
  externals: {'weex-vue-render': 'weex'}
  ```
2. 跳转页面使用 event模块，weex-vue-render中包含了js端代码，android中有event模块的定义注册。不要使用navigator
