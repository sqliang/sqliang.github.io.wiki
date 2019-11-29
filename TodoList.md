## pulldown的各种实现（`除css transform之外是否具有稳妥的方法来实现`）

## LRU算法（`双向链表的实现`）
怎么用双向链表来实现？

## 图片懒加载怎么防止触发重绘，来提高性能，百度大搜H5搜索结果页是怎么做到的？？？
性能监控火焰图怎么用？？

## 一个不错的架构设计学习。对后期复杂的设计有很好的指导作用(结合微服务和微前端会有比较好的架构方式)
**级别： P0**
> 作用：对于更大集成portal-like application能解决前端庞大的耦合。文章内容可以仔细吸收，其中的github代码库需要重点分析下。

![](https://cdn-images-1.medium.com/max/1600/1*Su-0eftp-6fnxitqXijn0w.png)

### 文章地址：
https://blog.logrocket.com/taming-the-front-end-monolith-dbaede402c39
### 相关代码库地址：
1、https://github.com/FlorianRappl/react-arbiter
2、https://github.com/FlorianRappl/portal-sample
3、https://github.com/smapiot/piral（Prial： Easily build a next generation portal application）

### 微前端架构：实现增量升级、代码解耦、独立部署
链接：https://mp.weixin.qq.com/s?__biz=MzUxMzcxMzE5Ng==&mid=2247491517&idx=1&sn=dd1c4c13438a8b19928f92fcb91da26d&chksm=f951aafece2623e8ea6cd1c17d715c8b11cfc5b9cf9b1379a6575878118117ed53737473d538&xtrack=1&scene=0&subscene=91&sessionid=1560854617&clicktime=1560854634&ascene=7&devicetype=android-28&version=2700043c&nettype=WIFI&abtest_cookie=BQABAAoACwASABMAFQAGACOXHgBWmR4Av5keANyZHgD1mR4ADJoeAAAA&lang=zh_CN&pass_ticket=cio9d2f5%2F2ANiU9yHX9DPPwZ8%2BKK1e5NLH%2Bsv9EqZ%2Fe5Xew8GDU3j9MI5C6OM9EF&wx_header=1

## Promise总结，分片上传Promise实现，Promise控制

## 代理的使用（HTTP HTTPS抓包，替换等操作）
> 级别: P0
1、基于Charles的各种使用心得，可以配置一些东西来完成日常工作中的使用
2、基于开源代码库来使用，并且深入学习代理
github地址：https://github.com/avwo/whistle 官网地址：https://wproxy.org/whistle/




## es8新特性
https://juejin.im/post/5b353534f265da595f0d3f7e


## axios在项目中的使用，二次封装经验总结（尽量出一个文件）
### 资料收集
https://juejin.im/post/5a293e50f265da432153f190
https://juejin.im/entry/598a4f095188257deb5e8c07
https://juejin.im/entry/587599388d6d810058a7a41a
https://juejin.im/post/5abe0f94518825558a06bcd9
https://juejin.im/post/5a32705a6fb9a045117127fa

## 3. 业务引擎的使用与封装总结

## 4. 微前端
============小程序是否可以引入这种开发模式？？？？（提供便利的开发、部署体验，面向不同的定制需求）
**使用前端插件化的形式进行个性化扩展**
**可以容纳多个技术栈**
https://microfrontend.cn/
https://microfrontend.cn/#%E5%AE%9E%E6%96%BD%E5%BE%AE%E5%89%8D%E7%AB%AF%E7%9A%84%E5%85%AD%E7%A7%8D%E6%96%B9%E5%BC%8F


## 5. 领域模型的封装解决方案—
### 基于后端原始Model提炼出不同的应用Model，对数据进行格式化 如DDM工具：https://github.com/phodal/ddm
### 处理后端接口流和数据格式化工具， Rxjs等
> 前端View的渲染多变，跟随这需求变化很大，接口一般增加的比较快。目前很多MVVM已经简化了视图层的处理，但是仍然有很多业务逻辑代码跟视图代码耦合在一起。因此，可以考虑：
(1) 请求基础服务封装，如现在的cms系统封装了底层服务
(2) 服务调用的串行和并行等逻辑，可以调研下
(3) 领域模型和数据格式化
基于后端领域模型演变出前端不同的应用领域模型来流入视图渲染，触发动作后数据再流入后端（请求并行or串行流程处理，必要的数据格式化）


**微服务E2E架构**

### 资料搜集
https://mp.weixin.qq.com/s/HHr0ngSs6eBxZ-miYB3U3A

## 5. Feed流的推拉（原理解说，以及如何做到推拉结合）

## 6. 消息聊天的实现（原理解说）