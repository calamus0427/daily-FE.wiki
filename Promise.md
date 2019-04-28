# Promise
### JavaScript 异步方式
* 事件监听
* 回调函数
* 发布/订阅
* Promise
* 生成器
* async/await

### Promise 基础知识
#### Promise 的生命周期
* pending(进行中): 此时操作尚未完成，因此它也是 未处理 (unsettled) 的
* Fulfilled(成功完成): Promise 异步操作成功完成
* Rejected(未能成功完成): 由于程序错误或其他原因，异步操作未能成功完成

#### Promise 构造函数
Promise 本身是一个构造函数，它接收一个叫做 executor 的函数，该函数会被传递两个名为 resolve() 和 reject() 的函数作为参数。resolve() 函数在执行器成功时被调用，而 reject() 在执行器操作失败后被调用。

#### Promise 的 then 方法
then() 方法接收两个函数作为参数，第一个作为 完成 时的回调，第二个作为 拒绝 时的回调。两个参数均为可选，因此你可以只监听 完成，或者只监听 拒绝。其中当第一个参数为 null，第二个参数为回调函数时，它意味着监听 拒绝。在实际应用中，完成 和 拒绝 都应当被监听。

#### Promise 的 catch方法
用于监听拒绝

#### Promise 的 finally方法
无论成功失败都会被执行到
