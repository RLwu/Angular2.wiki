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

## 语种

接下来我将要用 TypeScript 来写 Angular2 , 也可以用 JavaScript 或者 Dart . 但是,API参考手册以及附件文档章节在 JavaScript 语种下不可用,官方建议TypeScript 版本 .

* [Angular for TypeScript ](https://github.com/RLwu/Angular2/wiki/Angular-for-Typescript)
* [Angular for JavaScript ](https://github.com/RLwu/Angular2/wiki/Angular-for-Javascript)
* [Angular for Dart](https://github.com/RLwu/Angular2/wiki/Angular-for-Dart)

##  快速上手

* [1. Why Angular2](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(1)--Why-Angular2)
* [2. ES6工具链](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(2)--ES6%E5%B7%A5%E5%85%B7%E9%93%BE)
* [3. 初识Angular2](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(3)--%E5%88%9D%E8%AF%86Angular2)
* [4. 注解/Annotation](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(4)--%E6%B3%A8%E8%A7%A3Annotation)
* [5. 小结](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(5)---%E5%B0%8F%E7%BB%93)
    
##  组件开发 - 声明元数据
 
* [1. selector - 声明选择符](https://github.com/RLwu/Angular2/wiki/%E4%BA%8C%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91--%E5%A3%B0%E6%98%8E%E5%85%83%E6%95%B0%E6%8D%AE-(1)-selector---%E5%A3%B0%E6%98%8E%E9%80%89%E6%8B%A9%E7%AC%A6)
* [2. template/templateUrl - 声明模板](https://github.com/RLwu/Angular2/wiki/%E4%BA%8C%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91--%E5%A3%B0%E6%98%8E%E5%85%83%E6%95%B0%E6%8D%AE-(2)-template-templateUrl---%E5%A3%B0%E6%98%8E%E6%A8%A1%E6%9D%BF)
* [3. styles/styleUrls - 设置样式](https://github.com/RLwu/Angular2/wiki/%E4%BA%8C%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%A3%B0%E6%98%8E%E5%85%83%E6%95%B0%E6%8D%AE-(3)-styles-styleUrls-%E8%AE%BE%E7%BD%AE%E6%A0%B7%E5%BC%8F)
* [4. properties - 声明属性](https://github.com/RLwu/Angular2/wiki/%E4%BA%8C%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%A3%B0%E6%98%8E%E5%85%83%E6%95%B0%E6%8D%AE-(4)-properties-%E5%A3%B0%E6%98%8E%E5%B1%9E%E6%80%A7)
* [5. events - 声明事件](https://github.com/RLwu/Angular2/wiki/%E4%BA%8C%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%A3%B0%E6%98%8E%E5%85%83%E6%95%B0%E6%8D%AE-(5)-events-%E5%A3%B0%E6%98%8E%E4%BA%8B%E4%BB%B6)
* [6. directives - 引用指令](https://github.com/RLwu/Angular2/wiki/%E4%BA%8C%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%A3%B0%E6%98%8E%E5%85%83%E6%95%B0%E6%8D%AE-(6)-directives--%E5%BC%95%E7%94%A8%E6%8C%87%E4%BB%A4)

##  组件开发 - 模板基本语法

* [1. {{model}} - 文本插值](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(1)-%7B%7Bmodel%7D%7D-%E6%96%87%E6%9C%AC%E6%8F%92%E5%80%BC)
* [2. [property] - 属性绑定](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(2)-%5Bproperty%5D--%E5%B1%9E%E6%80%A7%E7%BB%91%E5%AE%9A)
* [3. (event) - 事件绑定](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(3)-(event)-%E4%BA%8B%E4%BB%B6%E7%BB%91%E5%AE%9A)
* [4. #var - 局部变量](https://github.com/RLwu/Angular2/wiki/%E4%B8%89%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E6%A8%A1%E6%9D%BF%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95-(4)-%23var-%E5%B1%80%E9%83%A8%E5%8F%98%E9%87%8F)

##  组件开发 - 在模板中使用预置指令
 
* [1. NgStyle - 内联样式](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(1)-NgStyle-%E5%86%85%E8%81%94%E6%A0%B7%E5%BC%8F)
* 2. [NgClass - 样式类](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(2)-NgClass-%E6%A0%B7%E5%BC%8F%E7%B1%BB)
* [3. NgIf- 条件逻辑](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(3)-NgIf-%E6%9D%A1%E4%BB%B6%E9%80%BB%E8%BE%91)
* [4. NgSwitch - 分支逻辑](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4(4)-NgIf-%E6%9D%A1%E4%BB%B6%E9%80%BB%E8%BE%91)
* [5. NgFor - 循环逻辑](https://github.com/RLwu/Angular2/wiki/%E5%9B%9B%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%A2%84%E7%BD%AE%E6%8C%87%E4%BB%A4-(5)-NgFor-%E5%BE%AA%E7%8E%AF%E9%80%BB%E8%BE%91)

##  组件开发 - 在模板中使用管道

* [1. | - 管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93--(1)-%7C-%E7%AE%A1%E9%81%93)
* [2. 预置管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(2)%E9%A2%84%E7%BD%AE%E7%AE%A1%E9%81%93)
* [3. 管道级联](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(3)-%E7%AE%A1%E9%81%93%E7%BA%A7%E8%81%94)
* [4. 定制管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(4)-%E5%AE%9A%E5%88%B6%E7%AE%A1%E9%81%93)
* [5. 有状态管道](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(5)-%E6%9C%89%E7%8A%B6%E6%80%81%E7%AE%A1%E9%81%93)
* [6. AsyncPipe](https://github.com/RLwu/Angular2/wiki/%E4%BA%94%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(6)-AsyncPipe-%E9%A2%84%E7%BD%AEde%E6%9C%89%E7%8A%B6%E6%80%81%E7%AE%A1%E9%81%93)
    
##  组件开发 - 在模板中处理表单输入
 
* [1. NgForm - 表单指令](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(1)-NgForm-%E8%A1%A8%E5%8D%95%E6%8C%87%E4%BB%A4)
* [2. NgControlName - 命名控件指令](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(2)-NgControlName---%E5%91%BD%E5%90%8D%E6%8E%A7%E4%BB%B6%E6%8C%87%E4%BB%A4)
* [3. NgControlGroup -命名控件组](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(3)-NgControlName-%E5%91%BD%E5%90%8D%E6%8E%A7%E4%BB%B6%E7%BB%84)
* [4. NgFormControl - 绑定已有控件对象](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(4)-NgFormControl--%E7%BB%91%E5%AE%9A%E5%B7%B2%E6%9C%89%E6%8E%A7%E4%BB%B6%E5%AF%B9%E8%B1%A1)
* [5. NgFormModel - 绑定已有控件组](https://github.com/RLwu/Angular2/wiki/%E5%85%AD%E3%80%81%E7%BB%84%E4%BB%B6%E5%BC%80%E5%8F%91-%E5%9C%A8%E6%A8%A1%E6%9D%BF%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%AE%A1%E9%81%93-(5)-NgFormModel-%E7%BB%91%E5%AE%9A%E5%B7%B2%E6%9C%89%E6%8E%A7%E4%BB%B6%E7%BB%84)

##  指令开发 - 增强HTML功能

* [1. Directive - 定义指令元数据](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(1)-Directive---%E5%AE%9A%E4%B9%89%E6%8C%87%E4%BB%A4%E5%85%83%E6%95%B0%E6%8D%AE)
* [2. inputs - 声明属性值映射](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(2)-inputs-%E5%A3%B0%E6%98%8E%E5%B1%9E%E6%80%A7%E5%80%BC%E6%98%A0%E5%B0%84)
* [3. host - 声明事件监听](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(3)-host--%E5%A3%B0%E6%98%8E%E4%BA%8B%E4%BB%B6%E7%9B%91%E5%90%AC)
* [4. renderer - 使用渲染器](https://github.com/RLwu/Angular2/wiki/%E4%B8%83%E3%80%81%E6%8C%87%E4%BB%A4%E5%BC%80%E5%8F%91-(4)-renderer--%E4%BD%BF%E7%94%A8%E6%B8%B2%E6%9F%93%E5%99%A8)

##  服务开发 - 封装与注入

* [1. 服务 - 封装可复用代码](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(1)-%E6%9C%8D%E5%8A%A1---%E5%B0%81%E8%A3%85%E5%8F%AF%E5%A4%8D%E7%94%A8%E4%BB%A3%E7%A0%81)
* [2. 注入服务 - providers](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(2)-%E6%B3%A8%E5%85%A5%E6%9C%8D%E5%8A%A1--providers)
* [3. Injector - 注入器](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(3)-Injector--%E6%B3%A8%E5%85%A5%E5%99%A8)
* [4. Provider - 服务提供者](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(4)-Provider-%E6%9C%8D%E5%8A%A1%E6%8F%90%E4%BE%9B%E8%80%85)
* [5. TOKEN - 服务标识](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(5)-TOKEN-%E6%9C%8D%E5%8A%A1%E6%A0%87%E8%AF%86)
* [6. Provider的其他选项](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(6)-Provider%E7%9A%84%E5%85%B6%E4%BB%96%E9%80%89%E9%A1%B9)
* [7. Injector Tree- 注入器树](https://github.com/RLwu/Angular2/wiki/%E5%85%AB%E3%80%81%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91-(7)Injector-Tree--%E6%B3%A8%E5%85%A5%E5%99%A8%E6%A0%91)

##  路由管理 - 原理与应用

* [1. 组件路由 - 初体验](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(1)-%E8%B7%AF%E7%94%B1---%E5%88%9D%E4%BD%93%E9%AA%8C)
* [2. 路由 - 应用步骤](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(2)-%E8%B7%AF%E7%94%B1-%E5%BA%94%E7%94%A8%E6%AD%A5%E9%AA%A4)
* [3. RouteConfig - 路由配置注解](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(3)-RouteConfig-%E8%B7%AF%E7%94%B1%E9%85%8D%E7%BD%AE%E6%B3%A8%E8%A7%A3)
*[ 4. RouterLink - 路由入口指令](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(4)-RouterLink-%E8%B7%AF%E7%94%B1%E5%85%A5%E5%8F%A3%E6%8C%87%E4%BB%A4)
* [5. RouteRegistry - 路由注册表](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(5)-RouteRegistry-%E8%B7%AF%E7%94%B1%E6%B3%A8%E5%86%8C%E8%A1%A8)
* [6. RouteParams - 路由参数](https://github.com/RLwu/Angular2/wiki/%E4%B9%9D%E3%80%81%E8%B7%AF%E7%94%B1%E7%AE%A1%E7%90%86-%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8-(6)-RouteParams-%E8%B7%AF%E7%94%B1%E5%8F%82%E6%95%B0)
