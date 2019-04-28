## object常用方法
1. [Object.assign(target, sources)](#objectassign)
2. [Object.entries()](#objectentries)
3. [Object.keys()](#objectkeys)
4. [Object.values()](#objectvalues)
5. [Object.defineProperty()](#objectdefineProperty)

#### Object.assign()
将两个对象进行合并操作;
浅拷贝对象；

#### Object.entries()
方法返回一个给定对象自身可枚举属性的键值对数组，其排列与使用 for...in 循环遍历该对象时返回的顺序一致（区别在于 for-in 循环也枚举原型链中的属性）

#### Object.keys()
方法会返回一个由一个给定对象的自身可枚举属性组成的数组，数组中属性名的排列顺序和使用 for...in 循环遍历该对象时返回的顺序一致。

***

注意⚠️：
在ES5里，如果此方法的参数不是对象（而是一个原始值），那么它会抛出 TypeError。在ES2015中，非对象的参数将被强制转换为一个对象。


#### Object.values()
Object.values()方法返回一个给定对象自身的所有可枚举属性值的数组，值的顺序与使用for...in循环的顺序相同 ( 区别在于 for-in 循环枚举原型链中的属性 )。


#### Object.defineProperty()
```javascript
Object.defineProperty(obj, prop, descriptor)
```
直接在一个对象上定义一个新属性，或者修改一个对象的现有属性， 并返回这个对象。

该方法允许精确添加或修改对象的属性。通过赋值操作添加的普通属性是可枚举的，能够在属性枚举期间呈现出来（for...in 或 Object.keys 方法）， 这些属性的值可以被改变，也可以被删除。这个方法允许修改默认的额外选项（或配置）。默认情况下，使用 Object.defineProperty() 添加的属性值是不可修改的。