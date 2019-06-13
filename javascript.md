# javascript相关题目

* [柯里化与反柯里化](https://github.com/calamus0427/daily-FE/wiki/%E6%9F%AF%E9%87%8C%E5%8C%96%E4%B8%8E%E5%8F%8D%E6%9F%AF%E9%87%8C%E5%8C%96)
* [Object常用方法](https://github.com/calamus0427/daily-FE/wiki/object)
* [promise](https://github.com/calamus0427/daily-FE/wiki/Promise)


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

