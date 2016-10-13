{{model}} - 文本插值
在模板中使用可以{{表达式}}的方式绑定组件模型中的表达式，当表达式变化时， Angular2将自动更新对应的DOM对象：

![intepolate](https://raw.githubusercontent.com/RLwu/Angular2/master/images/wiki/interpolate.png)

上图的示例中，模板声明了h1的内容将绑定到组件实例的title变量。Angular2 框架将实时检测title的变化，并在其变化时自动更新DOM树中h1的内容。