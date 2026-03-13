## 授权相关


示例：
浏览器给vscode授权github，
OAuth Device Flow 或 Personal Access Token (PAT) 
凭证被windows管理



## TCP | 连接状态机
### 三次握手/四次挥手
tcp是全双工通信，包含两条独立的数据流，各自独立拥有序列号空间，收发缓存区和滑动窗口处理数据，互不干扰。
确认双向通信能力需要四次握手，但是由于可以通过标志位合并的方式，把确认号和自己的同步请求合并在同一个报文里发送，从而使四次变为三次

至于四次挥手，主要是因为一方在发起FIN信号时，另一方还有数据需要发送，所以需要各自单独处理

补充：物理层是网线中对应不同的线实现全双工，或者通过波分复用/回声抵消技术实现同一介质上的同时通信


## Vue和React
### Vue vs React：设计理念与生态差异
核心差异是设计理念，
Vue是渐进式框架，主打开箱即用，官方维护了核心视图库，路由，状态管理，构建工具以及服务端渲染方案，统一的解决方案减少了沟通问题
React则主打关注点分离，高度自由，是只关注View层的库，需要配合其他解决方案

## Composition API
相比于Options API基于data，methods，computed等的硬性格式要求，Composition API自由的写法实现了业务代码的高内聚，人类阅读更方便，同时在静态检查方面更有优势，不依赖上下文，即方便封装Composable复用，又避免了Options API在使用ts时依赖上下文this指针的复杂处理，同时还在打包时的tree-shaking更有优势

但同时，Composition API过于自由的写法导致了团队规范的建立困难，一般需要另外指定编码规范和Lint规则，此外，更大的问题是，过度的强调Composition API的封装往往会导致耦合过深，出现重复依赖问题，比如订单追踪需要订单信息，订单更新又依赖订单信息和追踪信息，如果在这里没用处理好，往往会导致订单信息被多次请求（解决方案，简单的比如团队规范到父页面管理，高级的pinia Store维护，或者使用单例模式useSingleton）

## HTTP 状态码
1xx 收到
2xx 成功
3xx 重定向
4xx 客户端错误
5xx 服务端错误

## Vue 渲染规则
diff算法和事件循环
https://cn.vuejs.org/guide/extras/rendering-mechanism

### 虚拟DOM
理念是把目标UI通过数据结构存到内存中并和真实的DOM完成映射同步，优点是把组织UI结构和渲染分离

## 慢SQL