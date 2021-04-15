### 全局 API
1. `setAppOption`(**id**: *string*, **option**: *MicroAppOption*, **merge** = true): *void*

设置应用的相关参数
```javascript
import { setAppOption } from '@ambit_tsai/m-app';
```
或者
```html
<script src="path/to/m-app.js"></script>
<script>
    MicroApp.setAppOption(/* ... */);
</script>
```


### MicroAppOption
```typescript
interface MicroAppOption {
    entry: string;
    route?: string;
    shadowMode?: "closed" | "open";
    runtimePath?: string;
    fetchOption?: object;
    beforeReady?: (win: Window) => void;
    initialUrl?: string;
    initialState?: any;
}
```
1. entry：入口 URL
1. route：分配给应用的路由，默认为加载应用时的 `location.pathname`，只需填基础部分 `/app/`，无需 ~~/app/:pathMatch(.\*)\*~~
1. shadowMode：方法 `attachShadow({ mode: ShadowMode })` 的配置参数，默认为 "closed"
1. runtimePath：同源 `<iframe>` 的加载页面，默认为 `/js-runtime.html`
1. fetchOption：加载入口页面时，方法 `fetch` 使用的参数
1. beforeReady：在事件“MicroAppReady”派发前调用，可用于对 `<iframe>` 环境做自定义处理
1. initialUrl: 微应用初始化时所处的 URL，默认为基座应用的 URL
1. initialState: 微应用初始化时 URL 相关的状态数据，默认与基座应用一样


### 元素 &lt;m-app&gt;
1. 属性会被解析为应用初始化的参数
1. 事件 "load"：在入口文件加载结束后触发


### JS 运行环境 &lt;iframe&gt; 中
1. 事件 "MicroAppReady"：在应用初始化完成后触发
1. "window.mRoot"：指向 `ShadowRoot`
1. "window.mRoot.documentElement"：指向 `ShadowRoot` 下的元素 `<html>`
1. "window.mRoot.head"：指向 `ShadowRoot` 下的元素 `<head>`
1. "window.mRoot.body"：指向 `ShadowRoot` 下的元素 `<body>`

