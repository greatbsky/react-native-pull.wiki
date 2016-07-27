# react-native-pullview wiki(chinese)

这是一个实现`下拉刷新`的react native组件，可支持android & ios，简单易用！

纯js代码，基于`ScrollView`封装. 比scrollview更强大，有三个下拉状态: **pulling**, **pullok**, **pullrelease**. 还可以使用refreshControl或提供的相关属性实现类似于scrollview的pull-to-refresh.

## Demo
实例项目: https://github.com/greatbsky/react-native-pullview-demo

![](https://raw.githubusercontent.com/greatbsky/react-native-pullview-demo/master/PullViewDemo/image/demo.gif)

## 使用方法
  1. 执行`npm install react-native-pullview --save`
  2. 编写代码:
  ```
  import PullView from 'react-native-pullview';

  onPullRelease(resolve) {
    //do something
    resolve();
  }

  <PullView onPullRelease={this.onPullRelease}>
  //sth...
  </PullView>
  ```
  3. 完整代码: https://github.com/greatbsky/react-native-pullview-demo

  ## 更多配置项

  **下拉效果属性**

  1. **`onPulling`**: 处于`pulling`状态时执行的方法
  2. **`onPullOk`**: 处于`pullok`状态时执行的方法
  * **`onPullRelease`**: 处于`pullrelease`状态时执行的方法
  * **`topIndicatorRender`**: 顶部刷新指示组件的渲染方法, 接受三个参数: ispulling, ispullok, ispullrelease
  * **`topIndicatorHeight`**: 顶部刷新指示组件的高度, 若定义了topIndicatorRender则同时需要此属性
  * **`isPullEnd`**: 是否已经下拉结束，若为true则隐藏顶部刷新指示组件，非必须

  **普通refreshcontrol相关属性**
  * **`onRefresh`**: 开始刷新时调用的方法
  * **`refreshing`**: 指示是否正在刷新

## Licensed
MIT License
