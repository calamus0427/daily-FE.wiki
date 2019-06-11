# 解构赋值
```js
    const { a, b, c } = { a: 'aa', b: 'bb', c: 'cc' }
```

# Map 和 Set
## Map
Map是一组键值对的结构，具有极快的查找速度
### 属性和方法
```javascript
var m = new Map([['Michael', 95], ['Bob', 75], ['Tracy', 85]]);

//has(key)  判断是否存在指定成员，返回值为 true / false
m_1.has('Bob')
//get(key) 获取指定成员的值，如不存在则返回 undefined
m.get('Michael'); // 95
//set(key, value)  为key设置键值，如已经存在该key则更新，否则添加新元素，返回值是实例本身
m.set('Adam', 67);
m.set('Adam', 88); //由于一个key只能对应一个value，所以，多次对一个key放入value，后面的值会把前面的值冲掉：
// delete(key) 删除key的键值对，返回值为 true / false
m.delete('Bob')
//clear() 清空所有成员，无返回值
m.clear()

```
###  遍历map对象
```javascript
// 使用 forEach
m.forEach(function (value, key/index, 对象本身){
    // 对象的每个元素都将执行...
    // 针对Map对象，函数的变量就是元素的value、元素的key、整个对象
    // 针对Array对象，函数的变量就是元素的value、元素的索引（从0开始）、整个对象
});

// 使用 for
for (let [key, value] of m) {
    // key和value就是Map对象某个元素的key与value
}
```

### Map转换为其他类型
#### 转换为数组
```javascript
 [...m];
```
#### Array 转为 Map
```javascript
let arr = [[1, 12], [1, 24], ['name', 'ji'], ['name', 'js']];
let arr_to_m = new Map(arr);

```
#### Map转为对象
```javascript
function strmap_to_object (strmap) {
    let obj = {};
    for (let [key, value] of strmap) {
        obj[key] = value;
    }
    return obj;
}

let strmap = new Map([['name', 'js'], ['age', 18]]);
strmap_to_object(strmap);  //  {name: "js", age: 18}
```
#### 对象转为Map
```javascript
function object_to_strmap (obj) {
    let obj_keys = Object.keys(obj);
    let strmap = new Map();

    for (let item of obj_keys) {
        strmap.set(item, obj[item]);
    }
    return strmap;
}

let obj = {name: 'js', age: 18}
object_to_strmap(obj);  //  Map(2) {"name" => "js", "age" => 18}
```

## Set
Set和Map类似，也是一组key的集合，但不存储value。由于key不能重复，所以，在Set中，没有重复的key。
### 属性和方法
```javascript
//重复元素在Set中自动被过滤：
var s = new Set([1, 2, 3, 3, '3']); // Set {1, 2, 3, '3'}
// size 返回成员数量
s.size
// has(ele) 判断是否存在指定成员，返回值为 true / false	
s.has('3')
//通过add(key)方法可以添加元素到Set中，可以重复添加，但不会有效果：
s.add(4); // Set {1, 2, 3,'3', 4}
//通过delete(key)方法可以删除元素：
s.delete(4); // Set {1, 2, 3, '3'}
//clear()  清空所有成员，无返回值
s.clear()
```
### 遍历
```javascript
# 使用 forEach
s.forEach(function (value, key/index, 对象本身){
    // 对象的每个元素都将执行...
    // 针对Set对象，函数的变量就是元素的value、元素的key、整个对象，其中Set对象的key和value相同而已
    // 针对Array对象，函数的变量就是元素的value、元素的索引（从0开始）、整个对象
});

# 使用 for
for (let ele of s) {
    // ele是Set对象的元素值
}

# 使用Set对象的遍历器
s.keys()  // 返回对象的所有key组成的一个遍历器
s.values()  // 返回对象的所有value组成的一个遍历器
s.entries()  // 返回对象的所有[key, value]组成的一个遍历器
```
### 其他
1. 实现Set的并集和交集
    ```javascript
    let s_1 = new Set([12, 34, 45]);
    let s_2 = new Set([12, 33, 44]);

    let union_set = new Set([...s_1, ...s_2]); // 实现并集 s_1 u s_2
    let intersect_set = new Set([...a].filter(x => s_2.has(x)));  // 实现交集 s_1 n s_2
    ```

2. 实现Set的更新
    ```javascript
    // 利用原Set结构映射出一个新的结构
    let s_1 = new Set([1]);
    s_1 = new Set([...s_1].map(x => opt(x)));

    // 利用 Array.from 方法
    let s_1 = new Set([1]);
    s_1 = new Set(Array.from(s_1, x => opt(x)));
    
    ```

3. Set转数组
   ```javascript
    let array = Array.from(new Set([1,2,3,4,5]));
    ```


# reduce



