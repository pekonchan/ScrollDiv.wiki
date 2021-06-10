# v1.3.5
### 新增效果
针对自定义滚动条（含webkit内核使用css美化的滚动条），默认增加悬浮上去hover，颜色加深。

> 需要注意，如果用户二次自定义了滚动条的颜色，hover效果需要自己加上

### 问题修复
1. 复宽高传入calc计算值时，滚动容器宽度计算有误的问题。现在统一改成针对父容器的宽高100%做计算

# v1.3.4
### 新增特性
以下新增特性仅针对自定义的滚动条，即使用div模拟滚动条的方案中，而mac上或要采用webkit浏览器用样式修改原生滚动条的方案中并不适用：

1. 支持全局设置所有使用该组件的各个prop的默认值。
	- 该功能当前主要是为了实现能够自定义滚动条的样式问题，当前新增了三个prop：
		- barStyle：传入css的各种属性组成的对象，值的形式跟在vue里的标签上使用`:style`一样。常见的设置滚动条的颜色，则值为`{backgroundColor: 'pink'}`
		- size：设置滚动条的大小，值为`Number` or `String`类型，传入数字类型时，单位是`px`。如传入8，则垂直滚动条宽度为8px，横向滚动条高度为8px。一般情况下，该属性值也会影响到滚动条的`border-radius`值，等同该值。如果用户有特别需求，可以另外设置`border-radius`样式进行覆盖，也可以用上述`barStyle`
		- offset：滚动条距离页面边界的偏移值，值为`Number` or `String`类型，传入数字类型时，单位是`px`。如传入2，则垂直滚动条距离页面右边边界2px，横向滚动条距离页面底部边界2px

使用示例：
```
Vue.use(ScrollDiv,{
  barStyle: {
    backgroundColor: 'pink', // 滚动条的颜色
  },
  size: 6, // 滚动条的大小
  offset: 2 // 滚动条距离边界的偏移量
})
```
2. 现在支持常驻滚动条，默认情况下（以前只实现了）滚动条只有滚动时才会显示出来（表现跟mac上的滚动条一致），通过`awaysShowScroll`属性传递。但是需要注意的是，由于以前只有滚动的时候滚动条才出现，出现的时候会重新基于容器的各种高度指标计算滚动条的长度比例，所以是没问题的。但是现在变成常驻的话，由于内容会发生改变，进而会影响滚动条的长度比例，目前暂时只能提供一个方法`updateScrollBar`暴露给使用者，使用者在内容发生变化或改变页面大小时需要主动调用这个方法以及时更改滚动条长度比例或是否展示。后续可优化这个如何监听变化机制。

### 变化内容
该变化内容会更改掉原本的一些属性设置样式等，可能会对历史用户升级组件后产生影响，须注意。
1. 对原本自定义滚动条样式做出调整
	- `.scroll-div-y`的`right`属性值变成`0`
	- `.scroll-div-y-bar`添加样式`position: relative;right: 1px;`
	- `.scroll-div-x`的`bottom`属性值变成`0`
	- `.scroll-div-x-bar`添加样式`position: relative;bottom: 1px;`
	
#### 其他注意事项
当前更新是针对自定义滚动条的优化，其中，假设需要对使用了原生滚动条用`webkit`样式进行滚动条样式更改的，即开启了`useNative: true`，要针对这种情况做滚动条样式的修改，当前只能在使用者的项目中使用全局样式覆盖的形式来统一修改了，后续这边想下如何优化这种情况。

# v1.2.4
- 新增prop属性：`scroll`，支持用作为滚动容器绑定滚动事件监听,函数的第一个形参是表示触发事件的`event`对象
- 新增method方法：`scrollTo`，可以指定滚动容器滚到指定位置
具体请看[说明](https://github.com/pekonchan/ScrollDiv/blob/master/lang/readme_cn.md)


# v1.1.4
### 重要更新
1. 当采用自定义滚动条时，由于渲染出了两层结构，之前是只对里层的`div.scroll-div-view`直接赋值，导致当设定`width="100%"`或`height: 100%`时，外层父元素`div.scroll-div`没有设置宽高，就没有参考的百分比基准，导致滚动容器的宽高设置不如预期。现已改正过来，鉴于要实现这点，做了一些重要的调整：
    - 最外层元素`div.scroll-div`去掉`display: inline-block`样式，变回一个块状元素
    - `div.scroll-div`和`div.scroll-div-view`都设置了`box-sizing: border-box`
    - 取消通过prop属性`viewClass`来设置滚动容器的宽高内边距的支持，仅支持直接通过prop属性`width or height or padding`来设置，因为通过类名添加的话，不好监听捕获设定值，进而做接下来的一系列计算
2. 修复在Firefox或IE浏览器下，自定义滚动条容器里，`padding-bottom`不起效的问题。解决方法时，添加一个占据等同于`padding-bottom`高度的`div`。因此就会多渲染了一个无用的元素，且有其内部计算规则，消耗一定的性能，故新增了prop属性`optimize`，默认值是`true`，即仅针对Firefox或IE浏览器才这么处理，因为暂时发现这俩浏览器才会这样，如果你想更加稳妥起见，那么可以设置`optimize: false`，对所有采用自定义滚动条的情况下都用一个多余的`div`代替`padding-bottom`。_但是有一种情况,如果`Scroll-Div`容器内有一个容器设定了高度,内容过多溢出,但是未设置`overflow`,这种情况,`padding-bottom`的修复效果可能会欠佳存在不足._