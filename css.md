# css相关题目

### 盒模型
可以认为每个html标签都是一个方块，然后这个方块又包着几个小方块，如同盒子一层层的包裹着，这就是所谓的盒模型。
#### 分类
盒模型分为IE盒模型和W3C标准盒模型。
1. W3C 标准盒模型：
属性width,height只包含内容content，不包含border和padding。
2. IE 盒模型：
属性width,height包含border和padding，指的是content+padding+border。

#### 属性控制

```css
    box-sizing：content-box（标准盒模型）| border-box（IE盒模型）
```

### BFC 
BFC全称是Block Formatting Context，即块格式化上下文。它是CSS2.1规范定义的，关于CSS渲染定位的一个概念。
创建了BFC的元素规定了内部的块级盒如何布局，并且使该盒子在页面上形成一个隔离的独立容器，容器里面的子元素不会影响到外面的元素，反之亦然。

#### BFC的生成
1. 根元素或其他包含它的元素
2. float的值不为none
3. overflow的值不为visible
4. position的值为absolute或fixed
5. 表格单元格display: table-cell、表格标题table-caption、匿名表格单元格元素（元素的 display为 table、table-row、 table-row-group、table-header-group、table-footer-group（分别是HTML table、row、tbody、thead、tfoot的默认属性）或 inline-table）
6. display的值为inline-block、flex、inline-flex
7. 网格元素(display:grid，或inline-grid的直接子元素)

#### BFC的约束规则
1. 内部的Box会在垂直方向上一个接一个的放置
2. 垂直方向上的距离由margin决定。（完整的说法是：属于同一个BFC的两个相邻Box的margin会发生重叠（塌陷），与方向无关。）
3. 每个元素的左外边距与包含块的左边界相接触（从左向右），即使浮动元素也是如此。（这说明BFC中子元素不会超出他的包含块，而position为absolute的元素可以超出他的包含块边界）
4. BFC的区域不会与float的元素区域重叠
5. 计算BFC的高度时，浮动子元素也参与计算
6. BFC就是页面上的一个隔离的独立容器，容器里面的子元素不会影响到外面元素，反之亦然

#### BFC在布局中的应用
1. 防止margin重叠（塌陷）
2. 清除内部浮动
3. 自适应多栏布局的


### display

#### display 属性
- none 此元素不会被显示。
- block 此元素将显示为块级元素，此元素前后会带有换行符。
- contents  定义元素是否完全生成显示盒
浏览器会将所有将 display 设置为 contents 的元素从可访问性树中移除。这会导致该元素及其后续元素不再被屏幕阅读技术访问。但内容保留。
元素本身不产生任何边界框，而元素的子元素与伪元素仍然生成边界框，元素文字照常显示。为了同时照顾边界框与布局，处理这个元素时，要想象这个元素不在元素树型结构里，而只有内容留下。这包括元素在元文档中的子元素与伪元素，比如::before和::after这两个伪元素，如平常一样，前者仍然在元素子元素之前生成，后者在之后生成。


- inline（默认值） 此元素会被显示为内联元素，元素前后没有换行符。
- inline-block 行内块元素。
  
- inherit  规定应该从父元素继承 display 属性的值。
- initial  
- unset
  
- list-item 此元素会作为列表显示。
- list-item block;
- list-item inline;
- list-item flow;
- list-item flow-root;
- list-item block flow;
- list-item block flow-root;
- flow list-item block;
 
- run-in  此元素会根据上下文作为块级元素或内联元素显示。
  
像 table 和 ruby 这样的布局模型有着复杂的内部结构，因此它们的孩子和后面的元素可能具有多个角色。这一类关键字就是用来定义这些“内部”显示类型，并且只有在这些特定的布局模型中才有意义。

- table 此元素会作为块级表格来显示（类似 <table>），表格前后带有换行符。
- inline-table  此元素会作为内联表格来显示（类似 <table>），表格前后没有换行符。
- table-row-group 此元素会作为一个或多个行的分组来显示（类似 <tbody>）。
- table-header-group	此元素会作为一个或多个行的分组来显示（类似 <thead>）。
- table-footer-group	此元素会作为一个或多个行的分组来显示（类似 <tfoot>）
- table-row	此元素会作为一个表格行显示（类似 <tr>）。
- table-column-group	此元素会作为一个或多个列的分组来显示（类似 <colgroup>）。
- table-column	此元素会作为一个单元格列显示（类似 <col>）
- table-cell	此元素会作为一个表格单元格显示（类似 <td> 和 <th>）
- table-caption	此元素会作为一个表格标题显示（类似 <caption>）

- ruby; 
旁注标记.但是目前除了Firefox以外其它浏览器对它的支持都不太好。
- ruby-base;
- ruby-text;
- ruby-base-container;
- ruby-text-container;

- flex 
- inline-flex
  
- grid
- inline-grid

- flow;
- flow-root;

#### inline-block去除水平间隙
1. 使用margin负值
由于外部环境的不确定性，不同字体不同浏览器margin值不同以及最后一个元素多出的父margin值等问题，这个方法不适合大规模使用。
```css
.space a {
    display: inline-block;
    margin-right: -3px;
}
```

2.  font-size:0
这个方法，基本上可以解决大部分浏览器下inline-block元素之间的间距(IE7等浏览器有时候会有1像素的间距)。注意重置font-size
```css
.space {
    font-size: 0;
    -webkit-text-size-adjust:none;
}
.space a {
    font-size: 12px;
}
```

3.  使用letter-spacing 字符间距
基本上所有浏览器都可以实现
```css
.space {
    letter-spacing: -3px;
}
.space a {
    letter-spacing: 0;
}
```

4. 使用word-spacing 单词间距
```css
.space {
    word-spacing: -6px;
}
.space a {
    word-spacing: 0;
}
```

5.  其他大神的方法
```css
//yui3
.yui3-g {
    letter-spacing: -0.31em; /* webkit */
    *letter-spacing: normal; /* IE < 8 重置 */
    word-spacing: -0.43em; /* IE < 8 && gecko */
}

.yui3-u {
    display: inline-block;
    zoom: 1; *display: inline; /* IE < 8: 伪造 inline-block */
    letter-spacing: normal;
    word-spacing: normal;
    vertical-align: top;
}
```
```css
//demo示例
li {
    display:inline-block;
    background: orange;
    padding:10px;
    word-spacing:0;
    }
ul {
    width:100%;
    display:table;  /* 兼容webkit*/
    word-spacing:-1em;
}

.nav li { *display:inline;}
```
