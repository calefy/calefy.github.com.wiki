使用weex-toolkit开发 v1.2.9，weexpack 1.1.5，创建中使用推荐项。下面是针对初始代码的一些说明。

根据weex-ui推荐，使用单页面开发。

## 特别说明

1. src/entry.js中定义的Vue.mixin()无法打包入weexjs，因此一些需要的方法都定义在 src/lib/utils.js 中

## 页面跳转

三端的页面跳转实现方式及指定路径不同

web端，就是简单的document.location，比较单纯。跳转路径使用 /about.html 形式。

android端，navigator模块是使用action+category方式跳转activity，为了防止多个weex应用冲突，故使用 event 模块，它会显示调用WXPageActivity。跳转路径是本地资源 file://assets/dist/xxxx.js

ios端，navigator模块可以正常使用。跳转路径是本地路径 file://..../bundlejs/xxxx.js 或 hot reload的http://.../xxxx.js

实现区分代码如下：
```js
/**
 * 跳转页面
 * 根据传入的跳转相对路径（/about、/views/user等），对三端区别处理，添加前后缀
 * android中navigator会根据action+category区分，为了防止多个weex应用冲突，使用event模块方式跳转(显示intent)
 * @param String url 要跳转的地址
 */
export function jump (url) {
  let platform = weex.config.env.platform.toLowerCase();
  if (url.indexOf('/') === 0) {
    if (platform === 'web') {
      url += '.html'
    } else {
      url = weex.config.bundleUrl.replace(/\/(views\/.+|[^\/]+)\.js$/, url + '.js')
    }
  }
  if (platform === 'android') {
    const event = weex.requireModule('event')
    event.openURL(url)
  } else {
    const navigator = weex.requireModule('navigator')
    navigator.push({url: url, animated: "true"})
  }
}
```

有一个需要注意的地方，就是Android实现代码有bug，需要修复 WXPageActivity.java中 mUri 赋值问题，否则无论如何跳转，最终都是获取的初始加载页面：

```java
try {
  // 注意这里添加了if块：如果uri不是hot reload传过来的对象，需要为mUri赋值
  if (uri.toString().indexOf('{') != 0) {
    mUri = uri;
  }
  JSONObject initData = new JSONObject(uri.toString());
```


## 其他发现问题

1. iOs下 <list/>无法渲染问题：如果list的父级或更上层组件有定义 align-items:center 样式，则iOs下无法渲染整个list列表。
2. weex-ui中的popup组件中放置list，在iOs下无法渲染，估计popup组件定义中有align-items定义
3. 独立页面中，怎么书写能简便异步判断登录情况？目前只能想到在created()中判断登录后回调具体的数据请求
4. 1、2两个问题应该都源于list无法自动计算宽度、高度所致，主要原则就是iOS下需要指定list的宽高
5. iOS不支持多级的css样式

