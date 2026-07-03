# §4 转盘旋转 — 抽奖转动揭晓

**效果**：点击后转盘先快速旋转再逐渐减速停在指定奖品位置。
**典型场景**：大转盘抽奖、幸运轮盘。

**HTML 约定**：转盘是完整轮盘切图（`id` 标识），指针固定不随转盘转，转盘以中心旋转。

```html
<img id="lucky-wheel" src="./assets/wheel.png"
     style="position:absolute; left:0; top:100px; width:375px; transform-origin:center center;">
<button class="hotspot" id="btn-spin" aria-label="开始转动"
        style="position:absolute; left:150px; top:280px; width:75px; height:75px;"></button>
```

**CSS**：
```css
#lucky-wheel { transform-origin: center center; will-change: transform; }
```

**JS**：
```js
var _wheelCurrentDeg = 0, _wheelSpinning = false;
// prizeIndex: 中奖格索引(从0,顺时针); totalSegments: 总格数; onDone: 停下回调
function spinWheel(wheelId, prizeIndex, totalSegments, onDone, duration) {
  if (_wheelSpinning) return; _wheelSpinning = true;
  duration = duration || 2600;
  var wheel = document.getElementById(wheelId);
  var segDeg = 360 / totalSegments;
  var targetOffset = 360 - prizeIndex * segDeg - segDeg / 2;
  var totalDeg = 5 * 360 + targetOffset - (_wheelCurrentDeg % 360);
  _wheelCurrentDeg += totalDeg;
  wheel.style.transition = 'transform ' + duration + 'ms cubic-bezier(0.17,0.67,0.12,1)';
  wheel.style.transform = 'rotate(' + _wheelCurrentDeg + 'deg)';
  setTimeout(function(){ _wheelSpinning = false; wheel.style.transition = ''; if (typeof onDone === 'function') onDone(); }, duration + 50);
}
```

**调用**：
```js
document.getElementById('btn-spin').addEventListener('click', function(){
  spinWheel('lucky-wheel', 2, 6, function(){ showModal('prize-result'); });
});
```

**注意**：切图转盘第 0 格不在正上方时，在 `targetOffset` 上加该偏移角度。
