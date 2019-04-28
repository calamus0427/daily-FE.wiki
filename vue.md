# vue相关
### [vue源码解析](vue)
### [vue-router](#vuerouter)



### vue源码解析
#### 虚拟DOM
#### vue的diff算法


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

##### history
History interface是浏览器历史记录栈提供的接口，通过back(),forward(),go()等方法，我们可以读取浏览器历史记录栈的信息，进行各种跳转操作。
HTML5引入了history.pushState()和history.replaceState()方法，他们分别可以添加和修改历史记录条目。这些方法通常与window.onpopstate配合使用。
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


### 参考资料
- [Vue技术内幕](http://hcysun.me/vue-design/art/)
- [详解vue的diff算法](https://juejin.im/post/5affd01551882542c83301da)