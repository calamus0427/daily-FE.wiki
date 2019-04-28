# 前端工程化、模块化

## 打包工具
### webpack
#### 打包原理
1. 识别入口文件
2. 通过逐层识别模块依赖。（Commonjs、amd或者es6的import，webpack都会对其进行分析。来获取代码的依赖）
3. webpack做的就是分析代码。转换代码，编译代码，输出代码
4. 最终形成打包后的代码

#### webpack loader
对加载的资源文件，进行一些处理。在js进入执行之前对其做改动。比如把less、sass文件编译成css文件，负责这个处理过程的，就是webpack的loader。
如果想编译less，可以用less-loader；想加载html文件并打包它内链的静态文件，可以使用html-loader。只要我们想对文件进行处理时，我们都可以去找想对应的loader。
##### 创建一个loader
1. 编写loader规则
```js
//接收一个参数，并且return一个内容
module.exports = function (src) {
  if (src) {
    //do something
  }
  return `module.exports=${src}`;
}

```
2. 配置webpack
```js
module.exports = {
  entry: {
    index: './src/js/index.js'
  },
  plugins: [...],
  optimization: {...},
  output: {...},
  module: {
      //处理一个文件可以使用多个loader，loader的执行顺序是和本身的顺序是相反的
    rules: [
      ...,
      {
        test: /\.js$/,
        use: [
          {
              loader: path.resolve('path/to/loader.js'),
              options: {/* ... */}
          }
        ]
      }
    ]
  }
}
```


#### webpack plugin
在 Webpack 运行的生命周期中会广播出许多事件，Plugin 可以监听这些事件，在合适的时机通过 Webpack 提供的 API 改变输出结果。
##### 创建一个简单的plugin
1. 创建插件
```js
class MyPlugin {
  // 构造方法
  constructor (options) {
    console.log('MyPlugin constructor:', options)
  }
  // 应用函数
  apply (compiler) {
    // 绑定钩子事件
    compiler.plugin('compilation', compilation => {
      console.log('MyPlugin')
    ))
  }
}

module.exports = MyPlugin

```
2. 配置webpack
```js
const MyPlugin = require('./plugins/MyPlugin')
module.exports = {
  entry: {
    index: './src/js/index.js'
  },
  plugins: [
    ...,
    new MyPlugin({param: 'xxx'})
  ],
  ...
};

```

##### plugin和loader的区别
- 对于loader，它就是一个转换器，将A文件进行编译形成B文件，这里操作的是文件，比如将A.scss或A.less转变为B.css，单纯的文件转换过程
- plugin是一个扩展器，它丰富了wepack本身，针对是loader结束后，webpack打包的整个过程，它并不直接操作文件，而是基于事件机制工作，会监听webpack打包过程中的某些节点，执行广泛的任务。


#### 参考资料
- [编写自己的Webpack Loader](https://juejin.im/post/59df06e6f265da430d5701d0)
- [webpack loader和plugin编写](https://juejin.im/post/5bbf190de51d450ea52fffd3)
- [webpack入坑之旅](https://blog.guowenfh.com/2016/03/24/vue-webpack-01-base/)