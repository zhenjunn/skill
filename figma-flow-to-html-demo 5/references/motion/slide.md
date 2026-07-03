# §2 左右切换 — 页面横向滑动

**效果**：下一步从右侧滑入，当前步推向左侧；返回时方向相反。
**典型场景**：多步骤表单、引导流程、Tab 内容切换。

**HTML 约定**：每个 page/step 容器有独立 `id`；外层 `.stage` 设 `overflow:hidden`。

**CSS**：
```css
.stage { overflow: hidden; }
```

**JS**：
```js
function slideToNext(fromId, toId, duration) {
  duration = duration || 350;
  var from = document.getElementById(fromId), to = document.getElementById(toId);
  to.style.transform = 'translateX(100%)'; to.style.transition = 'none'; to.style.display = 'block';
  requestAnimationFrame(function() {
    requestAnimationFrame(function() {
      var t = 'transform ' + duration + 'ms cubic-bezier(0.32,0.72,0,1)';
      from.style.transition = t; to.style.transition = t;
      from.style.transform = 'translateX(-100%)'; to.style.transform = 'translateX(0)';
    });
  });
  setTimeout(function() {
    from.style.display = 'none'; from.style.transform = ''; from.style.transition = ''; to.style.transition = '';
  }, duration + 20);
}
function slideToPrev(fromId, toId, duration) {
  duration = duration || 350;
  var from = document.getElementById(fromId), to = document.getElementById(toId);
  to.style.transform = 'translateX(-100%)'; to.style.transition = 'none'; to.style.display = 'block';
  requestAnimationFrame(function() {
    requestAnimationFrame(function() {
      var t = 'transform ' + duration + 'ms cubic-bezier(0.32,0.72,0,1)';
      from.style.transition = t; to.style.transition = t;
      from.style.transform = 'translateX(100%)'; to.style.transform = 'translateX(0)';
    });
  });
  setTimeout(function() {
    from.style.display = 'none'; from.style.transform = ''; from.style.transition = ''; to.style.transition = '';
  }, duration + 20);
}
```

**调用**：
```js
document.querySelector('.btn-next').addEventListener('click', function(){ slideToNext('step-1','step-2'); });
document.querySelector('.btn-back').addEventListener('click', function(){ slideToPrev('step-2','step-1'); });
```
