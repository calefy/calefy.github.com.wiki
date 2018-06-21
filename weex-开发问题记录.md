最近再次更新了weex-toolkit，版本1.3.8，weexpack版本1.1.6。版本号有了小升级，没发现什么变化，文档更是感觉很久都没变化了。记录下自己发现的一些坑，只是处于探索研究阶段，很多实际开发的功能还没涉及，但仅这些皮毛已经有足够的理由放弃了。

Weex宣称是一次开发、多端适配，这点上比ReactNative需要针对不同端使用不同组件开发的方式看起来美好了很多，无论是成本还是效率，肯定都有巨大的益处。一旦你相信了，兴冲冲跑进去，才发现底下是一个多大的陷阱（如果能爬上来，肯定有很大进步😏）。开发时，上层组件看起来是统一了，但下面其实是N多的多端适配补丁，只是将ReactNative多端开发的不同下移了，而且这个不同还是各端Native代码。

Weex总体思想是好的，帮开发者封装不同端的差异，只是感觉这个活刚干了表面一层，剩下就烂尾了。。。

### 1.页面跳转问题

页面跳转几乎就是web开发的核心，多页还是单页，对用户是体验感官问题，对开发者则是数据流程等基础架构问题。关于页面跳转weex文档并没有提及，严格说也是提及了，前提是读者有native开发经验。

#### 单页内跳转

单页基于vue-router实现跳转，这种方式还是传统的web开发，能减少很多额外的问题。如果不在乎依赖包的版本比较老旧，那么基于weex-hacknews这个demo修改最简单，相对问题也少。

单页最大的问题，在于你的app就真的成了一个浏览器容器，每次打开都是一个全新的浏览器。

如果想基于weex-toolkit创建的项目做单页开发，需要自己调整很多东西，这个脚手架本身是为了多页而存在的。一些不成体系的趟坑经验见[weex vue router开发尝试](https://github.com/calefy/calefy.github.com/wiki/weex-vue-router-%E5%BC%80%E5%8F%91%E5%B0%9D%E8%AF%95)

#### 多页跳转

这种方式不止是weex-toolkit脚手架应用，也是weex-ui所推荐的，但内层的机制却需要开发者熟悉native的跳转方式，关键这也是开发时必须熟知的。

针对三端（web端是为了方便开发），跳转方式和路径都是不同的：

- Web端，比较简单，使用document.location，跳转路径使用 `/about.html` 形式。
- Android端，跳转要基于Activity（Android开发的基础概念，后续相关的不再备注），有两种方式，一是使用navigator模块，它使用action+category方式跳转Activity，因该模块中写死了category，不改变SDK的基础上，为了防止多个weex应用在被同样的category呼起时冲突，需使用第二种方式，即使用 event 模块，它会显式调用WXPageActivity(脚手架中的java类)，重新渲染当前Activity。跳转路径是本地资源路径 `file://assets/dist/xxxx.js`
- iOs端，可以正常使用navigator模块（具体的跳转机制与Android不同，这块我不太熟）。跳转路径是本地路径 `file://..../bundlejs/xxxx.js` 或 hot reload的`http://.../xxxx.js`

> *weex提供的navigator模块与event模块都是响应跳转路径的，但是event应该是比较老的方式，因为放到了脚手架源码中，反而可以作为自己开发的自定义模块方便控制。但在Android的跳转机制上，是刷新Activity，而不是跳转新的*
> 
> *脚手架native部分的源码中，很大一部分是处理HotReload部分的，会导致与实际打包后引用业务js路径不同*

统一封装一个跳转方法，实现区分代码如下：
```js
/**
 * 跳转页面
 *   根据传入的跳转相对路径（/about、/views/user等），对三端区别处理，添加前后缀
 *   该方法可以通过Vue.mixin()机制全局注入，但src/entry.js中Vue.mixin()无法打包入weexjs，因此需要定义在src/lib/utils.js中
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
    // android中navigator会根据action+category区分，
    // 为了防止多个weex应用呼起导致冲突，使用event模块方式跳转(显式调用intent)
    const event = weex.requireModule('event')
    event.openURL(url)
  } else {
    const navigator = weex.requireModule('navigator')
    navigator.push({url: url, animated: "true"})
  }
}
```

> 有一个需要注意的地方，就是脚手架中Android实现代码有bug，需要修复 WXPageActivity.java中 mUri 赋值问题，否则无论如何跳转，最终都是获取的初始加载页面：
>
> ```java
> try {
>   // 注意这里添加了if块：如果uri不是hot reload传过来的对象，需要为mUri赋值
>   if (uri.toString().indexOf('{') != 0) {
>     mUri = uri;
>   }
>   JSONObject initData = new JSONObject(uri.toString());
>   ...
> ```

### list渲染问题








登录





## 其他发现问题

1. iOs下 <list/>无法渲染问题：如果list的父级或更上层组件有定义 align-items:center 样式，则iOs下无法渲染整个list列表。
2. weex-ui中的popup组件中放置list，在iOs下无法渲染，估计popup组件定义中有align-items定义
3. 独立页面中，怎么书写能简便异步判断登录情况？目前只能想到在created()中判断登录后回调具体的数据请求
4. 1、2两个问题应该都源于list无法自动计算宽度、高度所致，主要原则就是iOS下需要指定list的宽高
5. iOS不支持多级的css样式

