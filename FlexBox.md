# 1. 什么是Flex布局
   由于传统的布局方案基于盒模型，依赖于**display、position、float**等属性来实现定位，但对于一些特殊的样式布局颇不方便。09年W3C提出Flex布局，可以简便、完整、响应式地实现各种页面布局。   

一个容器使用flex布局：
`.box{
display:flex;
}`
   
行内元素使用flex布局：
`.box{
display:inline-flex;
}`

# 2. 概念
* 采用Flex布局的元素称为"Flex容器"
* 容器的子元素会自动成为容器成员，称为"Flex项目"
* 默认存在两根轴：水平的主轴（main axis）和垂直的交叉轴（cross axis）
* 主轴开始位置叫做main start，结束位置叫做main end
* 交叉轴的开始位置叫做cross start，结束位置叫做cross end

![](http://www.runoob.com/wp-content/uploads/2015/07/3791e575c48b3698be6a94ae1dbff79d.png)

# 3. 容器属性
**1. flex-direction 决定主轴的方向**

`flex-direction: row | row-reverse | column | column-reverse;`
 * row(默认值): 主轴为水平方向，起点在左端。
 * row-reverse: 主轴为水平方向，起点在右端。
 * column: 主轴为垂直方向，起点在上沿。
 * column-reverse: 主轴为垂直方向，起点在下沿。 

**2. flex-wrap 若一条轴线排不下，如何换行**

`flex-wrap: nowrap | wrap | wrap-reverse;`
 * nowrap(默认值): 不换行。
 * wrap: 换行，第一行在上方。
 * wrap-reverse: 换行，第一行在下方。

**3. flex-flow flex-direction属性和flex-wrap属性的简写形式**

`flex-flow: <flex-direction> || <flex-wrap>;`

**4. flex-flow 属性定义了项目在主轴上的对齐方式**

`flex-flow: justify-content: flex-start | flex-end | center | space-between | space-around;`
* flex-start（默认值）：左对齐
* flex-end：右对齐
* center： 居中
* space-between：两端对齐，项目之间的间隔都相等。
* space-around：每个项目两侧的间隔相等。

**5. align-items 属性定义项目在交叉轴上的对齐方式**

`align-items: flex-start | flex-end | center | baseline | stretch;`
* flex-start：交叉轴的起点对齐。
* flex-end：交叉轴的终点对齐。
* center：交叉轴的中点对齐。
* baseline：项目的第一行文字的基线对齐。
* stretch（默认值）：如果项目未设置高度或为auto,将占满整个容器高度。


**6. align-content 属性定义多跟轴线的对齐方式**

`align-content: flex-start | flex-end | center | space-between | space-around | stretch;`
* flex-start：与交叉轴的起点对齐。
* flex-end：与交叉轴的终点对齐。
* center：与交叉轴的中点对齐。
* space-between：与交叉轴两端对齐，轴线之间的间隔平均分布。
* space-around：每根轴线两侧的间隔都相等。
* stretch（默认值）：轴线占满整个交叉轴。

# 4. 项目属性

**1. order 属性定义项目的排列顺序。数字越小排列越靠前。**

`order:<integer>;`

**2. flex-grow 属性定义项目的放大比例。**

`flex-grow:<number>;/* 默认为0 */`

**3. flex-shrink 属性定义项目的缩小比例。**

`flex-shrink:<number>;/* 默认为1 */`

**4. flex-basis 属性定义了在分配多余空间之前，项目占据的主轴空间。**

`flex-basis: <length> | auto; /* 默认为auto */`

**5. flex 属性为flex-grow,flex-shrink和flex-basis的简写，默认值为0 1 auto.**

`flex: none | [ <'flex-grow'> <'flex-shrink'> || <'flex-basis'> ]`

注意：auto = (1 1 auto)  none = (0 0 auto)。

**6. align-self 属性允许单个项目有与其他项目不一样的对齐方式，**

`align-self: auto | flex-start | flex-end | center | baseline | stretch;`

align-self的默认值为auto，表示继承父元素的align-items属性，如果没有父元素，则等同于stretch。