# §3 Stagger — 列表元素错开进场

**效果**：列表元素依次出现，每个比前一个晚一点，从下方淡入滑上来。
**典型场景**：奖品列表、卡片组、选项列表进场。
**注意**：stagger 会让元素延迟出现，只有 Gate 2 明确确认为主动效时才用。

**HTML 约定**：每个进场元素加 `class="stagger-item"`。

**CSS**：
```css
.stagger-item { opacity:0; transform:translateY(14px); transition:opacity 0.3s ease-out, transform 0.4s cubic-bezier(0.34,1.56,0.64,1); }
.stagger-item.in { opacity:1; transform:none; }
```

**JS**：
```js
function staggerIn(containerSelector, interval) {
  interval = interval || 80;
  var items = document.querySelectorAll(containerSelector + ' .stagger-item');
  items.forEach(function(item, i){ setTimeout(function(){ item.classList.add('in'); }, i * interval); });
}
function staggerReset(containerSelector) {
  document.querySelectorAll(containerSelector + ' .stagger-item').forEach(function(item){ item.classList.remove('in'); });
}
```

**调用**：
```js
document.querySelector('.btn-enter').addEventListener('click', function(){
  setState('page-list'); staggerIn('#page-list', 80);
});
```
