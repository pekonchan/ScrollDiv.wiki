# v1.2.4
- 新增prop属性：`scroll`，支持用作为滚动容器绑定滚动事件监听,函数的第一个形参是表示触发事件的`event`对象
- 新增method方法：`scrollTo`，可以指定滚动容器滚到指定位置
具体请看[说明](https://github.com/pekonchan/ScrollDiv/blob/master/lang/readme_cn.md)

---

# v1.1.4
### 重要更新
1. 当采用自定义滚动条时，由于渲染出了两层结构，之前是只对里层的`div.scroll-div-view`直接赋值，导致当设定`width="100%"`或`height: 100%`时，外层父元素`div.scroll-div`没有设置宽高，就没有参考的百分比基准，导致滚动容器的宽高设置不如预期。现已改正过来，鉴于要实现这点，做了一些重要的调整：
    - 最外层元素`div.scroll-div`去掉`display: inline-block`样式，变回一个块状元素
    - `div.scroll-div`和`div.scroll-div-view`都设置了`box-sizing: border-box`
    - 取消通过prop属性`viewClass`来设置滚动容器的宽高内边距的支持，仅支持直接通过prop属性`width or height or padding`来设置，因为通过类名添加的话，不好监听捕获设定值，进而做接下来的一系列计算
2. 修复在Firefox或IE浏览器下，自定义滚动条容器里，`padding-bottom`不起效的问题。解决方法时，添加一个占据等同于`padding-bottom`高度的`div`。因此就会多渲染了一个无用的元素，且有其内部计算规则，消耗一定的性能，故新增了prop属性`optimize`，默认值是`true`，即仅针对Firefox或IE浏览器才这么处理，因为暂时发现这俩浏览器才会这样，如果你想更加稳妥起见，那么可以设置`optimize: false`，对所有采用自定义滚动条的情况下都用一个多余的`div`代替`padding-bottom`。_但是有一种情况,如果`Scroll-Div`容器内有一个容器设定了高度,内容过多溢出,但是未设置`overflow`,这种情况,`padding-bottom`的修复效果可能会欠佳存在不足._