### ES6工具链

要让Angular2应用跑起来不是件轻松的事，因为它用了太多还不被当前主流浏览器支持 的技术。所以，我们需要一个工具链：

![toolchain](https://raw.githubusercontent.com/RLwu/Angular2/master/images/wiki/es6-toolchain.png)

Angular2是 **面向未来** 的科技，要求浏览器支持ES6+，我们现在要尝试的话，需要加一些 **垫片**来抹平当前浏览器与ES6的差异：

* **angular2 polyfills** - 为ES5浏览器提供ES6特性支持，比如Promise等。
* **systemjs** - 通用模块加载器，支持AMD、CommonJS、ES6等各种格式的JS模块加载
* **typescript** - TypeScript转码器，将TypeScript代码转换为当前浏览器支持的ES5 代码。在本教程中，systemjs被配置为使用TypeScript转码器。
* **reactive extension** - javascript版本的反应式编程/Reactive Programming实 现库，被打包为systemjs的包格式，以便systemjs动态加载。
* **angular2** - Angular2框架，被打包为systemjs的包格式，以便systemjs动态加载模块。
<br/>处于方便代码书写的考虑，我们将这些基本依赖打包到一个压缩文件中：

* **angular2.beta.stack.min.js**

源代码及说明参见： [http://github.com/hubwiz/angular2-beta-stack](http://github.com/hubwiz/angular2-beta-stack)。