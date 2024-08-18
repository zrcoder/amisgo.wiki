amisgo 基于百度的 [Amis 框架](https://aisuda.bce.baidu.com/amis/zh-CN/docs/index)，Amis 允许用 JSON 配置来定义页面。

amisgo 的想法很简单：用 Go 的 struct 定义各种组件，然后把组件转成 json，用 Go template 的方式渲染一个 Amis SDK 支持的 html。

```html
...
    <div id="root" class="app-wrapper"></div>
    <script src="https://cdn.jsdelivr.net/npm/amis@6.7.0/sdk/sdk.min.js"></script>
    <script type="text/javascript">
      (function () {
...
        let amisScoped = amis.embed(
        '#root', 
        {{ .AmisJson }}, 
...
```

比 Amis 本身的优势: 
1. 强类型系统，减少写json 属性的笔误；
2. 简化 Amis 的表达，Amis中各种 Form 组件对交互事件的描述还是比较复杂，amisgo 希望借助回调函数等简化这一部分，变得明白晓畅。


