# css相关题目

### bfc
BFC全称是Block Formatting Context，即块格式化上下文。它是CSS2.1规范定义的，关于CSS渲染定位的一个概念。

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
