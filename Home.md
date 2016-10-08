## Angular 2 初体验

自从2014年AngularJS团队宣布开发 Angular2 开始，关于Angular 2的各种小道消息就一直没有间断过。直到2014年的 ng-europe 大会，Angular2 才揭开了一点点神秘的面纱，相较于Angular 1.x，Angular2 在诸多方面都有了很大的改动，比如：

* 没有了controller
* 没有了$scope
* 没有了$apply
* 没有了数据双向绑定
* 没有了directive
除了这些改动之外，Angular2 还宣布将采用一种叫做 AtScript 的新语言来进行开发，在 AtScript 的设计草案中，我们可以看到，AtScript 是JavaScript语言的一个超集，它对 JavaScript 的一些"缺点"进行了补充，同时还进行了一些增强，其中比较重要的部分就是增加了annotation，中文译为"注解"，其中又包括:

* 类型注解
* 字段注解
* 元数据注解

> 当前的 Angular 版本是 2.0.0 。请参考 [变更记录](https://github.com/angular/angular/blob/master/CHANGELOG.md) 了解最新的增强、修复和破坏性变更。


## 首页

## 核心文档

### [快速起步](https://github.com/RLwu/Angular2/wiki/Angular-for-Javascript)

### 开发指南

### API参考手册

## Quick start

现在用TypeScript构建一个应用

### Installing TypeScript

有两种安装TypeScript工具的方式：

* 通过 npm
* 安装TypeScript’s Visual Studio插件([Visual Studio 2015](https://www.typescriptlang.org/#download-links))

**For NPM users:**
* 安装nodejs/npm
```
node 》 v5.x.x  (v6.6.0)
npm  》 v3.x.x  (v3.10.8)
```
* 创建工作目录
```

mkdir angular2-app
cd angular2-app
```

* 安装依赖包
```

npm install 

```
* 如果没有typings目录，需手动安装

```
npm run typings install

```

### 创建应用

* 在根目录下创建APPModule

```
mkdir app

app/app.module.ts -->这里是应用的入口点

```

### 创建组件并添加到应用中

> 每个组件都会通过它相关的模块老控制屏幕上的一小块

编辑 app.module.ts ,导入组件

### 启动加载根组件

```
app/main.ts
```

### 定义应用的宿主页面

```
index.html
style.css
```

### 编辑并运行应用程序，启动动态应用服务器localhost:3000

```
npm start
```
