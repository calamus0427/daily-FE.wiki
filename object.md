## object常用方法
1. [Object.assign(target, sources)](#Object.assign())
2. [Object.entries()](#Object.entries())
3. [Object.keys()](#Object.keys())
4. [Object.values()](#Object.values())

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