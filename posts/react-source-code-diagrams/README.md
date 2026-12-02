# react 的源码不过是几张图而已

> 发布于 2026-09-02 · [掘金原文](https://juejin.cn/post/7680769769660432410)

最近重新看 React 原理，发现很多东西单独看都不难：

JSX、Element、Fiber、Reconciliation、Diff、Commit、Hooks……

真正难的是，它们到底怎么串起来。

于是我干脆按照“手写极简 React”的方式，把整个流程画成了几张图。

最后发现，React 的核心主线其实就这一条：

**JSX → Element → Fiber → Reconcile / Diff → Commit → DOM**

再往里拆：

**Fiber**：把渲染工作拆成一个个可处理的工作单元。  
**Diff / Reconciliation**：比较新旧 Fiber，找出最小变化。  
**Commit**：真正去修改 DOM。  
**Function Component**：执行函数，拿到 children。  
**Hooks**：把状态和更新队列挂到对应的 Fiber 上。  
**setState**：不是直接改 DOM，而是触发下一轮 render。

以前看到 `currentRoot`、`wipRoot`、`alternate`、`effectTag`、`reconcileChildren` 会觉得源码很绕。

但手写一遍后会发现，React 一直在解决一个很朴素的问题：

**UI 变了以后，怎么计算出最少需要修改的地方，再把这些变化提交到 DOM。**

所以有时候源码并没有想象中那么神秘。 ![image.png](images/01.webp)

![c6121279-8ad4-4cb2-a7ec-6f837ea47061.png](images/02.webp)

![image.png](images/03.webp)
