# §6 通用浮层 — modal / sheet / toast（按需读取）

页面有弹窗 / 底部面板 / Toast 时读本节，照抄 CSS+JS+接线，不现编。前提：已写入 `_base.md` 的缓动变量（`--ease-spring` / `--ease-slide`）。

```css
[data-modal] { display:none; position:absolute; inset:0; opacity:0; transition:opacity 0.2s ease-out; }
[data-modal].open { display:block; opacity:1; }
[data-modal-backdrop] { position:absolute; inset:0; background:rgba(0,0,0,.8); }   /* 拼装浮层显式写出；整图浮层自带可省 */
[data-modal-content] { opacity:0; transform:translateY(20px) scale(0.92); transform-origin:center; transition:transform 0.35s var(--ease-spring), opacity 0.2s ease-out; }
[data-modal].open [data-modal-content] { opacity:1; transform:none; }
[data-sheet] { position:absolute; left:0; right:0; bottom:0; }
[data-sheet-content] { transform:translateY(100%); transition:transform 0.4s var(--ease-slide); }
[data-sheet].open [data-sheet-content] { transform:none; }
[data-toast] { position:absolute; bottom:80px; left:50%; translate:-50% 0; pointer-events:none; }
[data-toast-content] { opacity:0; transition:opacity 0.25s ease-out; }
[data-toast].show [data-toast-content] { opacity:1; }
```

```js
function showModal(id){const e=document.querySelector(`[data-modal="${id}"]`);e.style.display='block';requestAnimationFrame(()=>e.classList.add('open'));}
function hideModal(id){const e=document.querySelector(`[data-modal="${id}"]`);e.classList.remove('open');setTimeout(()=>e.style.display='none',350);}
function showSheet(id){document.querySelector(`[data-sheet="${id}"]`).classList.add('open');}
function hideSheet(id){document.querySelector(`[data-sheet="${id}"]`).classList.remove('open');}
function showToast(id,ms=2000){const e=document.querySelector(`[data-toast="${id}"]`);e.classList.add('show');setTimeout(()=>e.classList.remove('show'),ms);}
```

**UI 类型标记**：

| 类型 | HTML 标记 | 调用 |
|---|---|---|
| modal | 外层 `data-modal="id"` + 内层 `data-modal-content`；拼装浮层另加 `data-modal-backdrop` | `showModal/hideModal("id")` |
| sheet | 外层 `data-sheet="id"` + 内层 `data-sheet-content` | `showSheet/hideSheet("id")` |
| toast | 外层 `data-toast="id"` + 内层 `data-toast-content` | `showToast("id")` |

**浮层 HTML 结构**——PNG 都塞进 `data-X-content` 层（位置尺寸走 inline style）。整图浮层（完整 PNG 自带遮罩）**不加 backdrop**；拼装浮层（切图拼出）**必须显式写 `<div data-modal-backdrop></div>`**。

**浮层接线**——点热区调对应函数（`showModal` 等），不用 setState 直接跳页；关闭后需跳转则串联 `hideModal("x"); setTimeout(()=>setState("page-3"), 350)`（等动效结束）。
