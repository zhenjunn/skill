# 动效基线（写任何动效前先读）

**分层总原则（所有动效通用）**：动效只改运动（`transform` / `opacity`），**绝不承担定位**。元素同时要定位 + transform 动效（scale / translate / rotate）时，**定位放外层容器、动效放内层**——否则动画 transform 顶掉定位 transform，元素跳位。仅用 `left/top` 定位的容器（如整页 `left:0`）可单层直接作用。

**每个 demo 必写入**——按钮回弹 + 缓动变量（FLIP / overlay 等会引用这两个变量）：

```css
:root { --ease-spring: cubic-bezier(0.34,1.56,0.64,1); --ease-slide: cubic-bezier(0.32,0.72,0,1); }
.hotspot { transition: transform 0.15s; cursor: pointer; }
.hotspot:active { transform: scale(0.94); }
```

`btn` 热区加 `class="hotspot"` 即自动生效。
