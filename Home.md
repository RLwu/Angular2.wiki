[Angular for Dart](1)Welcome to the Angular2 wiki!

## Angular 2 初体验

自从2014年AngularJS团队宣布开发Angular 2开始，关于Angular 2的各种小道消息就一直没有间断过。直到2014年的ng-europe大会，Angular 2才揭开了一点点神秘的面纱，相较于Angular 1.x，Angular 2在诸多方面都有了很大的改动，比如：

* 没有了controller
* 没有了$scope
* 没有了$apply
* 没有了数据双向绑定
* 没有了directive
除了这些改动之外，Angular 2还宣布将采用一种叫做AtScript的新语言来进行开发，在AtScript的设计草案中，我们可以看到，AtScript是JavaScript语言的一个超集，它对JavaScript的一些"缺点"进行了补充，同时还进行了一些增强，其中比较重要的部分就是增加了annotation，中文译为"注解"，其中又包括:

* 类型注解
* 字段注解
* 元数据注解

## angular 2.x、react和vue谁是2016年的主流？

### 主流并不一定只有一个赢家

首先，我觉得框架间的竞争并不是零和游戏。虽然解决的核心痛点有重合，但适用场景还是有区别。比如 React/Vue 这样以 view layer 为核心，可以灵活选择整体架构和工具链的框架，和 Angular 2 这样大而全一站到底的框架，各有各适合的场景。Vue 因为不需要构建也能直接用，也能用在一些比 React 更轻量的场景中。撇开场景，也有开发风格的偏好问题。有些人用 React 更有效率，有些人用 Vue 更有效率，而 C#/Java 生态圈一大群人会觉得 TypeScript 和 Angular 2 让他们更有效率。最理想的情况是大家都找到最符合自己场景需求和开发偏好的框架，所以我觉得多框架的并存是合理且有意义的，不太可能出现 Angular 2 火了就没人再用 React/Vue 的情况。

### 技术角度

React 和 Angular 2 都有服务端渲染和原生渲染的功能（Angular 2 只是号称会有，具体啥时候会有，好不好用还不知道）。这两个东西在对此有需求的场景下，是很有吸引力的，但实际上对此有硬需求的场景占多少百分比则是个问题。比如服务端渲染的前提是前端渲染层得用 Node.js 交给『全栈』去做，原生渲染的多端代码复用率会因应用实际需求而变化，制约它们发挥的条件还是不少的，因此我个人乐观地认为这并不会影响 Vue 在整个市场中占有一席之地。另一方面，手淘已经押宝 Weex，也不排除哪天我会搞个 Vue 服务端渲染。

性能方面，这里不深入谈了，这几个主流框架都应该可以轻松应付大部分常见场景的性能需求，区别在于可优化性和优化对于开发体验的影响。这一点上我觉得 Vue 可能是最简单的，加好 track-by 就 ok 了。React 需要 shouldComponentUpdate 或者全面 Immutable，Angular 2 需要手动指定 change detection strategy，都有一定程度的侵入性。但是从整体趋势上来说，浏览器和手机还会越变越快，框架本身的渲染性能在整个前端性能优化体系中，会渐渐淡化，更多的优化点还是在构建方式、缓存、图片加载、网络链路、HTTP/2 等方面。顺道说一句，Angular 2 压缩后的大小是 500 多 kb，在移动场景反正我是不敢用。

### 开发体验

这方面，我个人认为 Vue 是最容易上手，最具亲和度的。工具链方面最近刚发布了 vue-cli，1 分钟搞定 webpack 配置。Vue 组件格式只要你会 HTML/CSS/JS 就能写，你要用 coffeescript 或者 less/sass 也没问题。React 的 JSX 是道坎，但跨过去之后会有一定的生产力提升。社区工具丰富，但实在太多，配置工具麻烦。CSS in JS 也不是每个人的菜。Angular 2 目前上手配置也非常麻烦，官方正在写一个 cli，但体验如何要出来了才知道。它推荐的默认语言是 TypeScript，这个对于静态类型爱好者来说是个大优点，配合 WebStorm/VSCode 体验会很不错，但也不是所有人的菜。


### 社区生态

作者：尤雨溪
链接：https://www.zhihu.com/question/38989845/answer/79216477
来源：知乎
著作权归作者所有，转载请联系作者获得授权。

* React 是目前最成熟也最活跃的，但有一个问题就是过于频繁的方案迭代，几个月前的最佳实践可能明天就变过去式了，而 FB 官方对于最佳实践基本是采取让社区自行发展的态度，因此社区长期处于一个百家争鸣的状态，直到今年下半年才慢慢地开始合流到了 React + react-router + redux 的主流方案，并且这两天也开始讨论工具链的最佳实践。这些东西一旦稳定下来，会进一步巩固 React 的地位。

* Vue 的社区固然比不上 React，但也不算太小。Gitter 聊天室里有 1300 来号人，国内听说也有几百人的 QQ 群，论坛上也还算有些活跃度。社区组件也在稳步发展：vuejs/awesome-vue · GitHub 当然比起 React 来说还是小巫见大巫，希望 2016 能更进一步。比起 React 来说，Vue 的一个好处就是提供了官方推荐的 Vue + vue-router + vuex + webpack + vue-loader 的全套方案，如果你不想三个月换一套，就跟着官方推荐走；如果自己有想法，那就自己整也没问题。

* Angular 2 的社区，目前来说基本没有，到现在连文档都没写完呢，也没法有什么生态。更伤的是 ng2 和 ng1 的生态是完全割裂的。2016 年能怎么发展，要看 Google 的社区运营做得如何，但不管怎么说 Google 的影响力在那边，群众基数还是很大的...

## 用户来源

这一块 @徐飞 老师分析得很具体了。当然了，在中国还有另一个制约条件，那就是 IE8，这三个框架里面只有 React 支持 IE8，所以这应该会对 React 在中国的份额有所帮助... 另外徐飞叔预测 2016 年底 Vue 能和另外两个在同一数量级，我觉得还是太乐观了，我个人觉得不太可能 =_=

### 说在最后

看到有人说这个题是在拍马屁。React/Angular 的作者们都不上知乎，那只能认为是在针对我了，但我是理解不了问问题的人拍我马屁有什么好处... 我知道 Vue 最近在国内被提起的比较多，难免会有人觉得是不是吹太过了，对于有这样的想法的同学我有如下建议：

1. 如果你没用过 Vue，去用一用，自然会有你自己的判断；
2. 如果你用过 Vue，觉得确实吹过头了，欢迎写文章有理有节地来批评。有批评我才能改进 Vue，我会非常感谢你。
3. 如果你用过之后觉得确实不错，欢迎你加入社区贡献一份力量，一起推动项目的发展。


## 语种

接下来我将要用 TypeScript 来写 Angular2 , 也可以用 JavaScript 或者 Dart . 但是,API参考手册以及附件文档章节在 JavaScript 语种下不可用,官方建议TypeScript 版本 .

* [Angular for TypeScript ](https://github.com/RLwu/Angular2/wiki/Angular-for-Typescript)
* [Angular for JavaScript ](https://github.com/RLwu/Angular2/wiki/Angular-for-Javascript)
* [Angular for Dart](https://github.com/RLwu/Angular2/wiki/Angular-for-Dart)

##  一、快速上手

* [1.1. Why Angular2](https://github.com/RLwu/Angular2/wiki/1.1--Why-Angular2)
* [1.2. ES6工具链](https://github.com/RLwu/Angular2/wiki/1.2--ES6%E5%B7%A5%E5%85%B7%E9%93%BE)
* [1.3. 初识Angular2](https://github.com/RLwu/Angular2/wiki/1.3--%E5%88%9D%E8%AF%86Angular2)
* [1.4. 注解/Annotation](https://github.com/RLwu/Angular2/wiki/1.4--%E6%B3%A8%E8%A7%A3Annotation)
* [1.5. 小结](https://github.com/RLwu/Angular2/wiki/1.5---%E5%B0%8F%E7%BB%93)
    
##  二、组件开发 - 声明元数据
 
* [2.1. selector - 声明选择符](https://github.com/RLwu/Angular2/wiki/2.1-selector---%E5%A3%B0%E6%98%8E%E9%80%89%E6%8B%A9%E7%AC%A6)
* [2.2. template/templateUrl - 声明模板](https://github.com/RLwu/Angular2/wiki/2.2-template-templateUrl---%E5%A3%B0%E6%98%8E%E6%A8%A1%E6%9D%BF)
* [2.3. styles/styleUrls - 设置样式](https://github.com/RLwu/Angular2/wiki/2.3-styles-styleUrls-%E8%AE%BE%E7%BD%AE%E6%A0%B7%E5%BC%8F)
* [2.4. properties - 声明属性](https://github.com/RLwu/Angular2/wiki/2.4-properties-%E5%A3%B0%E6%98%8E%E5%B1%9E%E6%80%A7)
* [2.5. events - 声明事件](https://github.com/RLwu/Angular2/wiki/2.5-events-%E5%A3%B0%E6%98%8E%E4%BA%8B%E4%BB%B6)
* [2.6. directives - 引用指令](https://github.com/RLwu/Angular2/wiki/2.6-directives--%E5%BC%95%E7%94%A8%E6%8C%87%E4%BB%A4)

##  三、组件开发 - 模板基本语法

* [3.1. {{model}} - 文本插值](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(1)-%7B%7Bmodel%7D%7D-%E6%96%87%E6%9C%AC%E6%8F%92%E5%80%BC)
* [3.2. [property] - 属性绑定](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(2)-%5Bproperty%5D--%E5%B1%9E%E6%80%A7%E7%BB%91%E5%AE%9A)
* [3.3. (event) - 事件绑定](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(3)-(event)-%E4%BA%8B%E4%BB%B6%E7%BB%91%E5%AE%9A)
* [3.4. #var - 局部变量](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(4)-%23var-%E5%B1%80%E9%83%A8%E5%8F%98%E9%87%8F)

##  四、组件开发 - 在模板中使用预置指令
 
* [4.1. NgStyle - 内联样式](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(1)-NgStyle-%E5%86%85%E8%81%94%E6%A0%B7%E5%BC%8F)
* [4.2.NgClass - 样式类](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(2)-NgClass-%E6%A0%B7%E5%BC%8F%E7%B1%BB)
* [4.3. NgIf- 条件逻辑](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(3)-NgIf-%E6%9D%A1%E4%BB%B6%E9%80%BB%E8%BE%91)
* [4.4. NgSwitch - 分支逻辑](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(4)-NgIf-%E6%9D%A1%E4%BB%B6%E9%80%BB%E8%BE%91)
* [4.5. NgFor - 循环逻辑](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4-(5)-NgFor-%E5%BE%AA%E7%8E%AF%E9%80%BB%E8%BE%91)

##  五、组件开发 - 在模板中使用管道

* [5.1. | - 管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93--(1)-%7C-%E7%AE%A1%E9%81%93)
* [5.2. 预置管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(2)%E9%A2%84%E7%BD%AE%E7%AE%A1%E9%81%93)
* [5.3. 管道级联](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(3)-%E7%AE%A1%E9%81%93%E7%BA%A7%E8%81%94)
* [5.4. 定制管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(4)-%E5%AE%9A%E5%88%B6%E7%AE%A1%E9%81%93)
* [5.5. 有状态管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(5)-%E6%9C%89%E7%8A%B6%E6%80%81%E7%AE%A1%E9%81%93)
* [5.6. AsyncPipe](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(6)-AsyncPipe-%E9%A2%84%E7%BD%AEde%E6%9C%89%E7%8A%B6%E6%80%81%E7%AE%A1%E9%81%93)
    
##  六、组件开发 - 在模板中处理表单输入
 
* [6.1. NgForm - 表单指令](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(1)-NgForm-%E8%A1%A8%E5%8D%95%E6%8C%87%E4%BB%A4)
* [6.2. NgControlName - 命名控件指令](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(2)-NgControlName---%E5%91%BD%E5%90%8D%E6%8E%A7%E4%BB%B6%E6%8C%87%E4%BB%A4)
* [6.3. NgControlGroup -命名控件组](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(3)-NgControlName-%E5%91%BD%E5%90%8D%E6%8E%A7%E4%BB%B6%E7%BB%84)
* [6.4. NgFormControl - 绑定已有控件对象](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(4)-NgFormControl--%E7%BB%91%E5%AE%9A%E5%B7%B2%E6%9C%89%E6%8E%A7%E4%BB%B6%E5%AF%B9%E8%B1%A1)
* [6.5. NgFormModel - 绑定已有控件组](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(5)-NgFormModel-%E7%BB%91%E5%AE%9A%E5%B7%B2%E6%9C%89%E6%8E%A7%E4%BB%B6%E7%BB%84)

##  七、指令开发 - 增强HTML功能

* [7.1. Directive - 定义指令元数据](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(1)-Directive---%E5%AE%9A%E4%B9%89%E6%8C%87%E4%BB%A4%E5%85%83%E6%95%B0%E6%8D%AE)
* [7.2. inputs - 声明属性值映射](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(2)-inputs-%E5%A3%B0%E6%98%8E%E5%B1%9E%E6%80%A7%E5%80%BC%E6%98%A0%E5%B0%84)
* [7.3. host - 声明事件监听](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(3)-host--%E5%A3%B0%E6%98%8E%E4%BA%8B%E4%BB%B6%E7%9B%91%E5%90%AC)
* [7.4. renderer - 使用渲染器](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(4)-renderer--%E4%BD%BF%E7%94%A8%E6%B8%B2%E6%9F%93%E5%99%A8)

##  八、服务开发 - 封装与注入

* [8.1. 服务 - 封装可复用代码](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(1)-%E6%9C%8D%E5%8A%A1---%E5%B0%81%E8%A3%85%E5%8F%AF%E5%A4%8D%E7%94%A8%E4%BB%A3%E7%A0%81)
* [8.2. 注入服务 - providers](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(2)-%E6%B3%A8%E5%85%A5%E6%9C%8D%E5%8A%A1--providers)
* [8.3. Injector - 注入器](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(3)-Injector--%E6%B3%A8%E5%85%A5%E5%99%A8)
* [8.4. Provider - 服务提供者](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(4)-Provider-%E6%9C%8D%E5%8A%A1%E6%8F%90%E4%BE%9B%E8%80%85)
* [8.5. TOKEN - 服务标识](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(5)-TOKEN-%E6%9C%8D%E5%8A%A1%E6%A0%87%E8%AF%86)
* [8.6. Provider的其他选项](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(6)-Provider%E7%9A%84%E5%85%B6%E4%BB%96%E9%80%89%E9%A1%B9)
* [8.7. Injector Tree- 注入器树](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(7)Injector-Tree--%E6%B3%A8%E5%85%A5%E5%99%A8%E6%A0%91)

##  九、路由管理 - 原理与应用

* [9.1. 组件路由 - 初体验](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(1)-%E8%B7%AF%E7%94%B1---%E5%88%9D%E4%BD%93%E9%AA%8C)
* [9.2. 路由 - 应用步骤](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(2)-%E8%B7%AF%E7%94%B1-%E5%BA%94%E7%94%A8%E6%AD%A5%E9%AA%A4)
* [9.3. RouteConfig - 路由配置注解](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(3)-RouteConfig-%E8%B7%AF%E7%94%B1%E9%85%8D%E7%BD%AE%E6%B3%A8%E8%A7%A3)
*[ 9.4. RouterLink - 路由入口指令](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(4)-RouterLink-%E8%B7%AF%E7%94%B1%E5%85%A5%E5%8F%A3%E6%8C%87%E4%BB%A4)
* [9.5. RouteRegistry - 路由注册表](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(5)-RouteRegistry-%E8%B7%AF%E7%94%B1%E6%B3%A8%E5%86%8C%E8%A1%A8)
* [9.6. RouteParams - 路由参数](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(6)-RouteParams-%E8%B7%AF%E7%94%B1%E5%8F%82%E6%95%B0)
