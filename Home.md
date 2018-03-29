# 1. 什么是Flex布局
   由于传统的布局方案基于盒模型，依赖于**display、position、float**等属性来实现定位，但对于一些特殊的样式布局颇不方便。09年W3C提出Flex布局，可以简便、完整、响应式地实现各种页面布局。
   目前容器、行内元素都能使用flex布局。   
   容器使用flex布局：
`.box{
display:flex;
}`
   行内元素使用flex布局：
`.box{
display:inline-flex;
}`