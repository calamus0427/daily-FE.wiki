# javascript相关题目

* [数据类型](https://github.com/calamus0427/daily-FE/wiki/javascript#%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B)
* [柯里化与反柯里化](https://github.com/calamus0427/daily-FE/wiki/%E6%9F%AF%E9%87%8C%E5%8C%96%E4%B8%8E%E5%8F%8D%E6%9F%AF%E9%87%8C%E5%8C%96)
* [Object常用方法](https://github.com/calamus0427/daily-FE/wiki/object)
* [promise](https://github.com/calamus0427/daily-FE/wiki/Promise)

#### 数据类型
##### 基本数据类型
###### 原始类型
- string
- boolean
- number
- null
- undefined
###### 对象类型
- array
- function
###### ES6新增类型
- symbol（符号）
symbol 表示独一无二的值，通过 Symbol 函数调用生成，由于生成的 symbol 值为原始类型，所以 Symbol 函数不能使用new 调用；

##### 数据类型检测
- tyepof [value]  ：检测数据类型的运算符

  ```javascript
    typeof 'calamus'    // 'string'
    typeof true        // 'boolean'
    typeof 10          // 'number'
    typeof NaN           // 'number'
    typeof Infinity         // 'number'
    typeof Symbol()    // 'symbol'
    typeof null        // 'object' 无法判定是否为 null
    typeof undefined   // 'undefined'
    typeof {}           // 'object'
    typeof []           // 'object'
    typeof(() => {})    // 'function'
  ```
缺点：
1. null 的判定有误差，得到的结果 如果使用 typeof，null得到的结果是object
2. 操作符对对象类型及其子类型，例如函数（可调用对象）、数组（有序索引对象）等进行判定，则除了函数都会得到 object 的结果。
   
- [example] instanceof [class] ： 检测某一个实例是否属于这个类
  
  ```javascript
    [] instanceof Array            // true
    ({}) instanceof Object         // true
    (()=>{}) instanceof Function   // true

    let arr = []
    let obj = {}
    arr instanceof Array    //=>  true
    arr instanceof RegExp    //=> false
    arr instanceof Object   // true
    obj instanceof Object   // true
  ```
缺点：
1. 要求检测的实例必须是对象数据类型的
2. 基本数据类型的实例是无法基于它检测出来的
   - 字面量方式创建的不能检测
   - 构造函数创建的就可以检测
3. instanceof 仍然无法优雅的判断一个值到底属于数组还是普通对象。

- [example].constructor===[class] ：检测实例和类关系的，从而检测数据类型
  
  ```javascript
    let arr = [],
        obj = {},
        num = 10;
    console.log(arr.constructor === Array); //=>true
    console.log(arr.constructor === Object); //=>false
    console.log(obj.constructor === Object); //=>true
    console.log(num.constructor === Number); //=>true 
  ```
它本身不能完成数据类型检测，利用他的实例数据类型检测（不能重定向）

- Object.prototype.toString.call([value])：检测数据类型
原理：
- 每一种数据类型的构造函数的原型上都有toString方法；
- 除了Object.prototype上的toString是用来返回当前实例所属类的信息（检测数据类型的），其余的都是转换为字符串的
- 对象实例.toString() ：toString方法中的THIS是对象实例，也就是检测它的数据类型，也就是THIS是谁，就是检测谁的数据类型
- Object.prototype.toString.call([value]) 所以我们是把toString执行，基于call改变this为要检测的数据值

  ```javascript
    Object.prototype.toString.call({})              // '[object Object]'
    Object.prototype.toString.call([])              // '[object Array]'
    Object.prototype.toString.call(() => {})        // '[object Function]'
    Object.prototype.toString.call('seymoe')        // '[object String]'
    Object.prototype.toString.call(1)               // '[object Number]'
    Object.prototype.toString.call(true)            // '[object Boolean]'
    Object.prototype.toString.call(Symbol())        // '[object Symbol]'
    Object.prototype.toString.call(null)            // '[object Null]'
    Object.prototype.toString.call(undefined)       // '[object Undefined]'
    Object.prototype.toString.call(new Date())      // '[object Date]'
    Object.prototype.toString.call(Math)            // '[object Math]'
    Object.prototype.toString.call(new Set())       // '[object Set]'
    Object.prototype.toString.call(/^\d+$/)       // '[object RegExp]'
    Object.prototype.toString.call(new WeakSet())   // '[object WeakSet]'
    Object.prototype.toString.call(new Map())       // '[object Map]'
    Object.prototype.toString.call(new WeakMap())   // '[object WeakMap]'
  ```
优点：
- 专门用来检测数据类型的方法，基本上不存在局限性的数据类型检测方式
- 可以有效的检测任何数据类型的值
局限性：
- 只能检测内置类，不能检测自定义类
- 只要是自定义类返回的都是‘[Object Object]’

#### 闭包

#### bind apply call
##### apply、call、bind 区别
apply、call、bind 都是可以改变 this 的指向的，但是这三个函数稍有不同。
```js
fun.apply(thisArg, [argsArray])
fun.call(thisArg[, arg1[, arg2[, ...]]])
```
bind()方法创建一个新的函数, 当被调用时，将其this关键字设置为提供的值，在调用新函数时，在任何提供之前提供一个给定的参数序列。
##### 手写一个bind
```js
Function.prototype.myBind = function(thisArg) {
  if (typeof this !== 'function') {
    return
  }
  var _self = this
  var args = Array.prototype.slice.call(arguments, 1)
  var fnNop = function () {} // 定义一个空函数
  var fnBound = function () {
    var _this = this instanceof _self ? this : thisArg

    return _self.apply(_this, args.concat(Array.prototype.slice.call(arguments)))
  }
  // 维护原型关系
  if (this.prototype) {
    fnNop.prototype = this.prototype;
  }

  fnBound.prototype = new fnNop();

  return fnBound;
}
```

