### TOKEN - 服务标识
引入TOKEN的意义在于提供了第二个级别的解耦：你的代码将仅仅依赖于一个抽象的TOKEN， 而非特定的类。

在下面的示例中，Render类定义了一个渲染器的接口，而DomRender类则是其接口的DOM实现版本， CanvasRender类是其接口的Canvas实现版本，我们使用Render作为TOKEN：

![token](https://raw.githubusercontent.com/RLwu/Angular2/master/images/wiki/token.png)

当我们需要使用DOM版本的Render时，只需要将TOKEN绑定到DomRender类：

```
var injector = Injector.resolveAndCreate([
    provide(Render,{useClass:DomRender})    
]);
```

当一段依赖于Render的代码运行时，被注入的就是DomRender实例：

```
class SomeCode{
    constructor(@Inject(Render) render){
        //got render -> DomRender
    }
}
```

很显然，如果在创建注入器时，将TOKEN绑定到CanvasRender，上面的代码将被 注入CanvasRender实例，而这一切，对于SomeCode都是透明的，也就是说，SomeCode 仅仅依赖于一个抽象的TOKEN —— Render，它实现了与Render具体实现的解耦。