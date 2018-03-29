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
