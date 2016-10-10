### events - 声明事件
与属性相反，事件从组件的内部流出，用来通知外部世界发生了一些事情：

![event](https://raw.githubusercontent.com/RLwu/Angular2/master/images/wiki/event.png)

在Angular2中为组件增加事件接口也非常简单：定义一个事件源/EventEmitter， 然后通过Component注解的events接口暴露出来：

```
//EzCard
@Component({
    events:["change"]
})
class EzCard{
    constructor(){
        this.change = new EventEmitter();
    }
}
```

上面的代码将组件EzCard的事件源change暴露为同名事件，这意味着在调用者 EzApp组件的模板中，可以直接使用小括号语法挂接事件监听函数：

```
//EzApp
@Component({
    template : "<ez-card (change)="onChange()"></ez-card>"
})
```

每次EzCard触发change事件时，EzApp的onChange()方法都将被调用。
