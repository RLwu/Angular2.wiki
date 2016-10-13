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

    [1. Why Angular2](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(1)--Why-Angular2)
    [2. ES6工具链](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(2)--ES6%E5%B7%A5%E5%85%B7%E9%93%BE)
    [3. 初识Angular2](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(3)--%E5%88%9D%E8%AF%86Angular2)
    [4. 注解/Annotation](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(4)--%E6%B3%A8%E8%A7%A3Annotation)
    [5. 小结](https://github.com/RLwu/Angular2/wiki/%E4%B8%80%E3%80%81%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B(5)---%E5%B0%8F%E7%BB%93)
    
##  组件开发 - 声明元数据
 
    1. selector - 声明选择符
    2. template/templateUrl - 声明模板
    3. styles/styleUrls - 设置样式
    4. properties - 声明属性
    5. events - 声明事件
    6. directives - 引用指令

##  组件开发 - 模板基本语法

    1. {{model}} - 文本插值
    2. [property] - 属性绑定
    3. (event) - 事件绑定
    4. #var - 局部变量

##  组件开发 - 在模板中使用预置指令
 
    1. NgStyle - 内联样式
    2. NgClass - 样式类
    3. NgIf- 条件逻辑
    4. NgSwitch - 分支逻辑
    5. NgFor - 循环逻辑

##  组件开发 - 在模板中使用管道

    1. | - 管道
    2. 预置管道
    3. 管道级联
    4. 定制管道
    5. 有状态管道
    6. AsyncPipe
    
##  组件开发 - 在模板中处理表单输入
 
    1. NgForm - 表单指令
    2. NgControlName - 命名控件指令
    3. NgControlGroup -命名控件组
    4. NgFormControl - 绑定已有控件对象
    5. NgFormModel - 绑定已有控件组

##  指令开发 - 增强HTML功能

    1. Directive - 定义指令元数据
    2. inputs - 声明属性值映射
    3. host - 声明事件监听
    4. renderer - 使用渲染器

##  服务开发 - 封装与注入

    1. 服务 - 封装可复用代码
    2. 注入服务 - providers
    3. Injector - 注入器
    4. Provider - 服务提供者
    5. TOKEN - 服务标识
    6. Provider的其他选项
    7. Injector Tree- 注入器树

##  路由管理 - 原理与应用

    1. 组件路由 - 初体验
    2. 路由 - 应用步骤
    3. RouteConfig - 路由配置注解
    4. RouterLink - 路由入口指令
    5. RouteRegistry - 路由注册表
    6. RouteParams - 路由参数
