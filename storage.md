# 存储
### [基础](#基础)
#### [cookies](#cookie)
#### [localStorage](#localStorage)
#### [sessionStorage](#sessionStorage)
#### [indexDb](#indexDb)
#### [localStorage，sessionStorage、cookie和indexDB的区别](localstoragesessionstoragecookie和indexdb的区别)


### 基础

#### cookie
##### 应用场景
Cookie 的本职工作并非本地存储，而是“维持状态”
- 记住密码，下次自动登录。
- 购物车功能。
- 记录用户浏览数据，进行商品（广告）推荐。
##### 生成方式
- http response header中的set-cookie
- js中可以通过document.cookie可以读写cookie，以键值对的形式展
##### 优缺点
- 缺点
    - 存储小：大小限制在4KB左右，对于复杂的存储需求来说是不够用的。此外很多浏览器对一个站点的cookie个数也是有限制的。（注意⚠️各浏览器的cookie每一个name=value的value值大概在4k，所以4k并不是一个域名下所有的cookie共享的,而是一个name的大小。）
    - 过多的 Cookie 会带来巨大的性能浪费
    - 由于在HTTP请求中的Cookie是明文传递的，所以安全性成问题，除非用HTTPS。



#### localStorage
##### 特点
- 保存的数据长期存在，下一次访问该网站的时候，网页可以直接读取以前保存的数据。
- 大小为5M左右
- 仅在客户端使用，不和服务端进行通信
- 接口api封装较好
##### 应用场景
HTML5 专门为浏览器存储而提供的数据存储机制，不与服务端发生通信
##### 优缺点
- 缺点
    - 存储容量限制，大部分浏览器应该最多5M。
    - 仅支持字符串，如果是存对象还需要将使用JSON.stringify和JSON.parse方法互相转换，有些啰嗦。
    - 读取都是同步的。大多数情况下，还挺好使的。但，如果存储数据比较大，例如一张重要图片base64格式存储了，再读可能会有可感知的延迟时间。



#### sessionStorage
保存的数据用于浏览器的一次会话，当会话结束（通常是该窗口关闭），数据被清空；sessionStorage 特别的一点在于，即便是相同域名下的两个页面，只要它们不在同一个浏览器窗口中打开，那么它们的 sessionStorage 内容便无法共享；localStorage 在所有同源窗口中都是共享的；cookie也是在所有同源窗口中都是共享的。除了保存期限的长短不同，SessionStorage的属性和方法与LocalStorage完全一样。
##### 特点
- 会话级别的浏览器存储
- 大小为5M左右
- 仅在客户端使用，不和服务端进行通信
- 接口封装较好
##### 应用场景



#### IndexedDB
IndexedDB是HTML5规范里新出现的浏览器里内置的数据库。跟NoSQL很像,提供了类似数据库风格的数据存储和使用方式。但IndexedDB里的数据是永久保存，适合于储存大量结构化数据，有些数据本应该存在服务器，但是通过indexedDB，可以减轻服务器的大量负担，实现本地读取修改使用，以对象的形式存储，每个对象都有一个key值索引。
##### 特点
- 异步
IndexedDB 操作时不会锁死浏览器，用户依然可以进行其他操作，这与 LocalStorage 形成对比，后者的操作是同步的。异步设计是为了防止大量数据的读写，拖慢网页的表现。
- 支持事务（transaction）
这意味着一系列操作步骤之中，只要有一步失败，整个事务就都取消，数据库回滚到事务发生之前的状态，不存在只改写一部分数据的情况。
- 同源限制
受到同源限制，每一个数据库对应创建它的域名。网页只能访问自身域名下的数据库，而不能访问跨域的数据库。
- 储存空间大
- 支持二进制储存
不仅可以储存字符串，还可以储存二进制数据（ArrayBuffer 对象和 Blob 对象）

##### 应用场景
IndexedDB 用于客户端存储大量结构化数据

##### indexedDB优缺点
- 优点
    - 替代web SQL，与service work搭配简直无敌，实现离线访问不在话下，
    - 数据储存量无限大（一般来说不会小于250M），Chrome规定了最多只占硬盘可用空间的1/- 它不仅可以存储字符串，还可以存储二进制数据。可以储存结构化数据,节省服务器的开支。
- 缺点
    - 兼容性问题，只有ie11以上，根据业务场景慎重考虑需求。
    - 同源策略，部分浏览器如Safari手机版隐私模式在访问IndexedDB时，可能会出现由于没有权限而导致的异常（LocalStorage也会），需要进行异常处理。
    - API类似SQL比较复杂，操作大量数据的时候，可能存在性能上的消耗。用户在清除浏览器缓存时，可能会清除IndexedDB中相关的数据。




### localStorage，sessionStorage、cookie和indexDB的区别
- 共同点
都是保存在浏览器端、且同源的
- 不同
    - 数据存储方面
        - cookie数据始终在同源的http请求中携带（即使不需要），即cookie在浏览器和服务器间来回传递。cookie数据还有路径（path）的概念，可以限制cookie只属于某个路径下
        - sessionStorage和localStorage和indexDb不会自动把数据发送给服务器，仅在本地保存。

    - 存储数据大小
        - 存储大小限制也不同，cookie数据不能超过4K，同时因为每次http请求都会携带cookie、所以cookie只适合保存很小的数据，如会话标识。
        - sessionStorage和localStorage虽然也有存储大小的限制，但比cookie大得多，可以达到5M或更大
        - indexBd存储空间无限大

    - 数据存储有效期
        - sessionStorage：仅在当前浏览器窗口关闭之前有效；
        - localStorage：始终有效，窗口或浏览器关闭也一直保存，本地存储，因此用作持久数据；（相同的协议、主机名、端口）
        - cookie：只在设置的cookie过期时间之前有效，即使窗口关闭或浏览器关闭
        - indexDb除非被清理，否则一直存在


    - 作用域不同
        - sessionStorage不在不同的浏览器窗口中共享，即使是同一个页面；
        - localstorage在所有同源窗口中都是共享的；也就是说只要浏览器不关闭，数据仍然存在
        - cookie: 也是在所有同源窗口中都是共享的.也就是说只要浏览器不关闭，数据仍然存在
