# §1 FLIP — 卡牌展开 / 元素飞到新位置

**效果**：同一个元素从 A 状态的位置平滑缩放移动到 B 状态的位置，像同一个物体在变形，而不是消失再出现。
**典型场景**：小卡展开成大卡、元素飞到页面另一处、跨页位置过渡。

**HTML 约定**：
- 两个状态里分别有"出发元素"和"目标元素"，都是普通 `<img>` 绝对定位
- 给它们打上相同的 `data-flip-id` 属性，值唯一

```html
<img data-flip-id="main-card" src="./assets/card-small.png"
     style="position:absolute; left:50px; top:200px; width:120px;">
<img data-flip-id="main-card" src="./assets/card-large.png"
     style="position:absolute; left:20px; top:50px; width:335px;">
```

**CSS**：
```css
[data-flip-id] { will-change: transform; }
```

**JS**：
```js
function flipTransition(flipId, stateChangeFn, duration) {
  duration = duration || 420;
  var allEls = document.querySelectorAll('[data-flip-id="' + flipId + '"]');
  var fromEl = null;
  for (var i = 0; i < allEls.length; i++) {
    if (allEls[i].offsetParent !== null) { fromEl = allEls[i]; break; }
  }
  if (!fromEl) { stateChangeFn(); return; }
  var first = fromEl.getBoundingClientRect();
  stateChangeFn();
  var toEl = null;
  for (var j = 0; j < allEls.length; j++) {
    if (allEls[j] !== fromEl && allEls[j].offsetParent !== null) { toEl = allEls[j]; break; }
  }
  if (!toEl) return;
  var last = toEl.getBoundingClientRect();
  var dx = first.left - last.left, dy = first.top - last.top;
  var sx = first.width / last.width, sy = first.height / last.height;
  toEl.style.transition = 'none';
  toEl.style.transformOrigin = 'top left';
  toEl.style.transform = 'translate(' + dx + 'px,' + dy + 'px) scale(' + sx + ',' + sy + ')';
  requestAnimationFrame(function() {
    requestAnimationFrame(function() {
      toEl.style.transition = 'transform ' + duration + 'ms var(--ease-spring)';
      toEl.style.transform = 'none';
    });
  });
  setTimeout(function() {
    toEl.style.transition = ''; toEl.style.transformOrigin = ''; toEl.style.transform = '';
  }, duration + 50);
}
```

**调用**：
```js
document.querySelector('.btn-expand').addEventListener('click', function() {
  flipTransition('main-card', function() { setState('page-2'); }, 420);
});
```

**分层提示**：函数结尾会把目标元素的 `transform` 清空。若目标元素靠 inline `transform:translateX(-50%)` 居中，清空后居中会丢失——这种元素请按总原则套外层 div 定位、`data-flip-id` 放内层。
