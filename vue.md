# vue相关
### [vue源码解析](vue)
### [vue-router](#vuerouter)


## vue基础
### 双向绑定原理及实现
发布者-订阅者模式的方式来实现的
Object.defineProperty()来实现数据劫持的
```js
//实现一个Observer
var Book = {}
var name = '';
Object.defineProperty(Book, 'name', {
  set: function (value) {
    name = value;
    console.log('你取了一个书名叫做' + value);
  },
  get: function () {
    return '《' + name + '》'
  }
})
 
Book.name = 'vue权威指南';  // 你取了一个书名叫做vue权威指南
console.log(Book.name);  // 《vue权威指南》
//Watcher
function Watcher(vm, exp, cb) {
    this.cb = cb;
    this.vm = vm;
    this.exp = exp;
    this.value = this.get();  // 将自己添加到订阅器的操作
}
 
Watcher.prototype = {
    update: function() {
        this.run();
    },
    run: function() {
        var value = this.vm.data[this.exp];
        var oldVal = this.value;
        if (value !== oldVal) {
            this.value = value;
            this.cb.call(this.vm, value, oldVal);
        }
    },
    get: function() {
        Dep.target = this;  // 缓存自己
        var value = this.vm.data[this.exp]  // 强制执行监听器里的get函数
        Dep.target = null;  // 释放自己
        return value;
    }
};

```
1.实现一个监听器Observer，用来劫持并监听所有属性，如果有变动的，就通知订阅者。

2.实现一个订阅者Watcher，可以收到属性的变化通知并执行相应的函数，从而更新视图。

3.实现一个解析器Compile，可以扫描和解析每个节点的相关指令，并根据初始化模板数据以及初始化相应的订阅器。

### Object.defineProperty(obj, prop, descriptor)

- obj
要在其上定义属性的对象。
- prop
要定义或修改的属性的名称。
- descriptor
将被定义或修改的属性描述符。（数据描述符和存取描述符）
- 数据描述符和存取描述符均具有以下可选键值：
  - configurable
  当且仅当该属性的 configurable 为 true 时，该属性描述符才能够被改变，同时该属性也能从对应的对象上被删除。默认为 false。
  - enumerable
  当且仅当该属性的enumerable为true时，该属性才能够出现在对象的枚举属性中。默认为 false。
- 数据描述符同时具有以下可选键值：
    - value
    该属性对应的值。可以是任何有效的 JavaScript 值（数值，对象，函数等）。默认为 undefined。
    - writable
    当且仅当该属性的writable为true时，value才能被赋值运算符改变。默认为 false。
- 存取描述符同时具有以下可选键值：
  - get
  一个给属性提供 getter 的方法，如果没有 getter 则为 undefined。当访问该属性时，该方法会被执行，方法执行时没有参数传入，但是会传入this对象（由于继承关系，这里的this并不一定是定义该属性的对象）。
  默认为 undefined。
  - set
  一个给属性提供 setter 的方法，如果没有 setter 则为 undefined。当属性值修改时，触发执行该方法。该方法将接受唯一参数，即该属性新的参数值。
  默认为 undefined。

### vue源码解析

#### 虚拟DOM
virtual DOM是将真实的DOM的数据抽取出来，以对象的形式模拟树形结构，然后再通过特定的render方法将其渲染成真实的DOM节点。
```javascript
var Vnode = {
    tag: 'div',
    children: [
        { tag: 'p', text: '123' }
    ]
};
```

#### vue的diff算法
先根据真实DOM生成一颗virtual DOM，当virtual DOM某个节点的数据改变后会生成一个新的Vnode，然后Vnode和oldVnode作对比，发现有不一样的地方就直接修改在真实的DOM上，然后使oldVnode的值为Vnode。
dom diff 则是通过JS层面的计算，返回一个patch对象，即补丁对象，在通过特定的操作解析patch对象，完成页面的重新渲染。
document.CreateElement 和 document.CreateTextNode等方法创建真实DOM。
diff的过程就是调用名为patch的函数，比较新旧节点，一边比较一边给真实的DOM打补丁。
在采取diff算法比较新旧节点的时候，比较只会在同层级进行, 不会跨层级比较。
复杂度O(n)
vue并不是收集完所有的patch再一次性更新视图，而是在遍历diff的过程中patch直接更新视图。

##### 优点
这过程中都不需要操作真实DOM，只需要操作JavaScript对象，大大提升了性能。修改以后经过diff算法得出一些需要修改的最小单位，再将这些小单位的视图进行更新。这样做减少了很多不需要的DOM操作，大大提高了性能。

##### 实现步骤
1. 用JavaScript对象模拟DOM
2. 把此虚拟DOM转成真实DOM并插入页面中
3. 如果有事件发生修改了虚拟DOM
4. 比较两棵虚拟DOM树的差异，得到差异对象
5. 把差异对象应用到真正的DOM树上
   
##### 观察者订阅者模式
![img](https://user-gold-cdn.xitu.io/2018/5/19/163777930be304eb?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)
Vue通过数据绑定来修改视图，当某个数据被修改的时候，set方法会让闭包中的Dep调用notify通知所有订阅者Watcher，Watcher通过get方法执行vm._update(vm._render(), hydrating)。

##### patch方法
1. 判断vnode和lodVnode是否相等
2. 判断两节点是否值得比较，值得比较则执行patchVnode方法，不值得比较则直接替换
```javascript
function sameVnode (a, b) {
  return (
    a.key === b.key &&  // key值
    a.tag === b.tag &&  // 标签名
    a.isComment === b.isComment &&  // 是否为注释节点
    // 是否都定义了data，data包含一些具体信息，例如onclick , style
    isDef(a.data) === isDef(b.data) &&  
    sameInputType(a, b) // 当标签是<input>的时候，type必须相同
  )
}
```
3. 如果两个节点都是一样的，那么就深入检查他们的子节点。如果两个节点不一样那就说明Vnode完全被改变了，就可以直接替换oldVnode。
4. 执行更新操作
   
- patchNode
  - 找到对应的真实dom，称为el
  - 判断Vnode和oldVnode是否指向同一个对象，如果是，那么直接return
  - 如果他们都有文本节点并且不相等，那么将el的文本节点设置为Vnode的文本节点。
  - 如果oldVnode有子节点而Vnode没有，则删除el的子节点
  - 如果oldVnode没有子节点而Vnode有，则将Vnode的子节点真实化之后添加到el
  - 如果两者都有子节点，则执行<b>updateChildren</b>函数比较子节点，这一步很重要
- updateChildren
  新旧节点的两端不断循环比较
  - 将Vnode的子节点Vch和oldVnode的子节点oldCh提取出来
  - oldCh和vCh各有两个头尾的变量StartIdx和EndIdx，它们的2个变量相互比较，一共有4种比较方式。如果4种比较都没匹配，如果设置了key，就会用key进行比较，在比较的过程中，变量会往中间靠，一旦StartIdx>EndIdx表明oldCh和vCh至少有一个已经遍历完了，就会结束比较。。

新版本更新：
如果都没有key，新的节点会到旧的children队列里通过samenode对比剩下的节点看看是否可以有重用的节点。不是直接插入。

##### 设置key的重要意义
1. 比较子节点时：不设key，newCh和oldCh只会进行头尾两端的相互比较，设key后，除了头尾两端的比较外，还会从用key生成的对象oldKeyToIdx中查找匹配的节点，所以为节点设置key可以更高效的利用dom。
2. 元素可复用。
3. 不要用index做key
替换操作时：仅仅是调换列表顺序，key值有不变的情况，会对node持续比较大量属性替换等重量级操作。
删除节点时：本来只需要进行节点替换，但是由于key值未变会导致删除错误节点。
4. 不要使用随机数当key
随机数使得原本可以复用的节点无法复用，只能重新销毁再创造。

### vue-router
#### 原理解析
前端路由是通过改变URL，在不重新请求页面的情况下，更新页面视图。
1. [利用URL中的hash](#hash)
2. [利用H5中history](#history)
3. [abstract模式](#abstract)

##### hash
- hash虽然出现在url中，但不会被包括在http请求中，它是用来指导浏览器动作的，对服务器端没影响，因此，改变hash不会重新加载页面。
- 可以为hash的改变添加监听事件：
```javascript
    window.addEventListener("hashchange",funcRef,false)
```
- 每一次改变hash(window.location.hash)，都会在浏览器访问历史中增加一个记录。

每次 hash 值的变化，还会触发hashchange 这个事件，通过这个事件我们就可以知道 hash 值发生了哪些变化。然后我们便可以监听hashchange来实现更新页面部分内容的操作：
```js
function matchAndUpdate () {
   // todo 匹配 hash 做 dom 更新操作
}

window.addEventListener('hashchange', matchAndUpdate)

```

##### history
History interface是浏览器历史记录栈提供的接口，通过back(),forward(),go()等方法，我们可以读取浏览器历史记录栈的信息，进行各种跳转操作。
HTML5引入了history.pushState()和history.replaceState()方法，同时还有popstate 事件,他们分别可以添加和修改历史记录条目,可以改变 url 地址且不会发送请求。这些方法通常与window.onpopstate配合使用。
```js
function matchAndUpdate () {
   // todo 匹配路径 做 dom 更新操作
}

window.addEventListener('popstate', matchAndUpdate)

```
```javascript
/**
    stateObject:当浏览器跳转到新的状态时，将触发popState事件，该事件将携带这个stateObject参数的副本
    title:所添加记录的标题
    url:所添加记录的url(可选的)
*/
    window.history.pushState(stateObject,title,url)
    window.history,replaceState(stateObject,title,url)
/**
pushState和replaceState两种方法的共同特点：当调用他们修改浏览器历史栈后，虽然当前url改变了，但浏览器不会立即发送请求该url，这就为单页应用前端路由，更新视图但不重新请求页面提供了基础。
*/
```
##### abstract
不涉及和浏览器地址的相关记录，流程跟'HashHistory'是一样的，其原理是通过数组模拟浏览器历史记录栈的功能

#### history和hash模式对比
一般的需求场景中，hash模式与history模式是差不多的，history.pushState()相比于直接修改hash主要有以下优势：
- pushState设置的新url可以是与当前url同源的任意url,而hash只可修改#后面的部分，故只可设置与当前同文档的url
- pushState设置的新url可以与当前url一模一样，这样也会把记录添加到栈中，而hash设置的新值必须与原来不一样才会触发记录添加到栈中
- pushState通过stateObject可以添加任意类型的数据记录中，而hash只可添加短字符串
- pushState可额外设置title属性供后续使用

#### 手写实现一个路由
```js
class Observer {
  constructor (value) {
    this.walk(value)
  }

  walk (obj) {
    Object.keys(obj).forEach((key) => {
      // 如果是对象，则递归调用walk，保证每个属性都可以被defineReactive
      if (typeof obj[key] === 'object') {
        this.walk(obj[key])
      }
      defineReactive(obj, key, obj[key])
    })
  }
}

function defineReactive(obj, key, value) {
  let dep = new Dep()
  Object.defineProperty(obj, key, {
    get: () => {
      if (Dep.target) {
        // 依赖收集
        dep.add()
      }
      return value
    },
    set: (newValue) => {
      value = newValue
      // 通知更新，对应的更新视图
      dep.notify()
    }
  })
}

export function observer(value) {
  return new Observer(value)
}

export class Dep {
  constructor () {
    this.deppend = []
  }
  add () {
    // 收集watcher
    this.deppend.push(Dep.target)
  }
  notify () {
    this.deppend.forEach((target) => {
      // 调用watcher的更新函数
      target.update()
    })
  }
}

Dep.target = null

export function setTarget (target) {
  Dep.target = target
}

export function cleanTarget() {
  Dep.target = null
}

// Watcher
export class Watcher {
  constructor (vm, expression, callback) {
    this.vm = vm
    this.callbacks = []
    this.expression = expression
    this.callbacks.push(callback)
    this.value = this.getVal()

  }
  getVal () {
    setTarget(this)
    // 触发 get 方法，完成对 watcher 的收集
    let val = this.vm
    this.expression.split('.').forEach((key) => {
      val = val[key]
    })
    cleanTarget()
    return val
  }

  // 更新动作
  update () {
    this.callbacks.forEach((cb) => {
      cb()
    })
  }
}
//到这里我们实现了一个简单的订阅-发布器，所以我们需要对current.route做数据劫持。一旦current.route更新，我们可以及时的更新当前页面：

  // 响应式数据劫持
  observer(this.current)

  // 对 current.route 对象进行依赖收集，变化时通过 render 来更新
  new Watcher(this.current, 'route', this.render.bind(this))



```


### 参考资料
- [Vue技术内幕](http://hcysun.me/vue-design/art/)
- [详解vue的diff算法](https://juejin.im/post/5affd01551882542c83301da)
- [面试官：为什么 Vue 中不要用 index 作为 key？（diff 算法详解）](https://juejin.im/post/5e8694b75188257372503722)
- [前端路由简介以及vue-router实现原理](https://juejin.im/post/5b10b46df265da6e2a08a724)