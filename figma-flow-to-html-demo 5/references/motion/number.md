# §5 数字跳动 — 金额 / 数值滚动到目标值

**效果**：数字从起始值平滑滚动到目标值，缓出。
**典型场景**：奖励金额、积分增加、倒计时。
**重要限制**：数字必须是 DOM 文本（`<div>`/`<span>` 纯文字），不能烘焙进图片。烘焙进图则此动效做不了，应在 Gate 2 / missing-assets 注明。

**HTML 约定**：
```html
<div id="reward-amount" style="position:absolute; left:80px; top:320px; font-size:48px; font-weight:700; color:#fff;">0</div>
```

**JS**：
```js
function countUp(selector, from, to, duration, suffix) {
  duration = duration || 1200; suffix = suffix || '';
  var el = document.querySelector(selector), startTime = null;
  function easeOut(t){ return 1 - Math.pow(1 - t, 3); }
  function tick(now) {
    if (!startTime) startTime = now;
    var progress = Math.min((now - startTime) / duration, 1);
    el.textContent = Math.round(from + (to - from) * easeOut(progress)) + suffix;
    if (progress < 1) requestAnimationFrame(tick);
  }
  requestAnimationFrame(tick);
}
```

**调用**：
```js
document.querySelector('.btn-confirm').addEventListener('click', function(){
  setState('result-page'); countUp('#reward-amount', 0, 888, 1200, '元');
});
```

**进阶：逐位滚动（老虎机感，强调金额时用）**——HTML 改为多列、每列一位数字，由 JS 动态生成：

```js
function slotCountUp(containerId, to, duration) {
  duration = duration || 1200;
  var container = document.getElementById(containerId);
  var digits = String(to).split(''); container.innerHTML = '';
  digits.forEach(function(d, i) {
    var col = document.createElement('div');
    col.style.cssText = 'display:inline-block;overflow:hidden;height:1em;vertical-align:middle;';
    var inner = document.createElement('div');
    inner.style.cssText = 'display:flex;flex-direction:column;transition:transform ' + (duration - i * 80) + 'ms cubic-bezier(0.32,0.72,0,1);';
    for (var n = 9; n >= 0; n--) {
      var s = document.createElement('span');
      s.style.cssText = 'display:block;height:1em;line-height:1em;'; s.textContent = n;
      inner.appendChild(s);
    }
    col.appendChild(inner); container.appendChild(col);
    setTimeout(function(target){ inner.style.transform = 'translateY(-' + ((9 - target) * 100) + '%)'; }.bind(null, parseInt(d)), 50 + i * 80);
  });
}
```
