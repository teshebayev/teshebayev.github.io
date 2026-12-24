<style>
  .prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .dt-table { overflow-x: auto; width: 0; min-width: 100%; margin: 1.5em 0; }
  .prose .dt-table table { margin: 0; }
  .prose .math-display, .prose .dt-formula { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .dt-live { border: 1px solid #E0DDD3; border-radius: 16px; padding: 20px 22px; margin: 26px 0;
                    background: #FFFFFF; color: #111111; }
  .prose .dt-live-head strong { font-size: 17px; color: #111111; }
  .prose .dt-live-head p { margin: 6px 0 0; font-size: 14px; color: #5E5850; }
  .prose .dt-live-grid { display: grid; grid-template-columns: minmax(0, 1.5fr) minmax(220px, 1fr); gap: 22px;
                         margin-top: 16px; align-items: start; }
  .prose .dt-live svg { width: 100%; display: block; font-family: Helvetica, Arial, sans-serif; }
  .prose .dt-controls { display: flex; flex-direction: column; gap: 12px; }
  .prose .dt-counter { display: grid; grid-template-columns: 1fr 34px 42px 34px; align-items: center; gap: 6px;
                       font-size: 14px; color: #5E5850; }
  .prose .dt-counter output { text-align: center; font-weight: 700; font-size: 18px; color: #111111;
                              font-variant-numeric: tabular-nums; }
  .prose .dt-live button { font-family: inherit; font-size: 14px; color: #111111; background: #FFFFFF;
                           border: 1px solid #C9C3B6; border-radius: 8px; padding: 5px 9px; cursor: pointer; }
  .prose .dt-live button:hover { border-color: #3576C0; }
  .prose .dt-live button[aria-pressed="true"] { background: #3576C0; border-color: #3576C0; color: #FFFFFF; }
  .prose .dt-presets { display: flex; flex-wrap: wrap; gap: 6px; }
  .prose .dt-presets button { font-size: 13px; }
  .prose .dt-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .prose .dt-metric { border: 1px solid #E0DDD3; border-radius: 10px; padding: 7px 10px; }
  .prose .dt-metric span { display: block; font-size: 12px; color: #5E5850; }
  .prose .dt-metric strong { font-size: 17px; font-variant-numeric: tabular-nums; color: #111111; }
  .prose .dt-metric.is-main { grid-column: 1 / -1; border-color: #73B222; background: #F4FAEC; }
  .prose .dt-metric.is-main strong { font-size: 22px; color: #5F9420; }
  .prose .dt-control label { display: flex; justify-content: space-between; font-size: 14px; color: #5E5850; margin-bottom: 6px; }
  .prose .dt-control output { font-weight: 700; color: #111111; font-variant-numeric: tabular-nums; }
  .prose .dt-control input[type=range] { width: 100%; accent-color: #C29E08; }
  .prose .dt-seg { display: flex; gap: 6px; }
  .prose .dt-seg button { flex: 1; }
  .prose .dt-formula { margin-top: 14px; padding: 10px; border: 1px solid #E0DDD3; border-radius: 10px;
                       text-align: center; overflow-x: auto; color: #111111; font-size: 15px; }
  .prose .dt-note { font-size: 13px; color: #5E5850; margin: 10px 0 0; }
  .prose .dt-bars { margin-top: 14px; overflow-x: auto; width: 0; min-width: 100%; }
  @media (max-width: 820px) { .prose .dt-bars svg { min-width: 640px; } }
  .prose .dt-metric strong.two { white-space: pre-line; font-size: 16px; line-height: 1.35; }
  .prose .dt-bars rect.bar { cursor: pointer; }
  .prose .dt-groups { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-top: 16px; }
  .prose .dt-group { border: 1px solid #E0DDD3; border-radius: 12px; padding: 10px 12px; min-width: 0; }
  .prose .dt-group .dt-formula { margin-top: 8px; font-size: 12.5px; padding: 8px 4px; }
  @media (max-width: 820px) { .prose .dt-live-grid, .prose .dt-groups { grid-template-columns: 1fr; } .prose .dt-live { padding: 16px 14px; } }
</style>
<style>
  .prose .cm-grid { display: grid; grid-template-columns: auto 1fr 1fr; gap: 4px; font-size: 13px; }
  .prose .cm-grid > div { border-radius: 8px; padding: 6px 8px; text-align: center; color: #5E5850; }
  .prose .cm-grid .cm-cell { border: 1px solid #E0DDD3; background: #FFFFFF; }
  .prose .cm-grid .cm-cell b { display: block; font-size: 20px; color: #111111; font-variant-numeric: tabular-nums; }
  .prose .cm-grid .cm-cell.ok { background: #F4FAEC; border-color: #B9D98F; }
  .prose .cm-grid .cm-cell.bad { background: #FDF1F1; border-color: #E8B4B3; }
  .prose .cm-grid .cm-h { font-weight: 700; }
  .prose .cm-grid .cm-row { text-align: right; font-weight: 700; align-self: center; white-space: nowrap; padding: 0 2px; }
  .prose .cm-grid .cm-h { white-space: nowrap; font-size: 12px; padding: 4px 2px; }
  .prose .thr-fig { max-width: 640px; margin: 14px auto 0; }
  .prose .thr-panel { display: grid; grid-template-columns: 0.9fr 1.3fr 1.1fr; gap: 16px; margin-top: 14px; align-items: start; }
  .prose .thr-metrics strong small { display: block; font-size: 12px; font-weight: 400; color: #5E5850; }
  .prose .thr-formulas { display: flex; flex-wrap: wrap; gap: 10px; }
  .prose .thr-formulas .dt-formula { flex: 1 1 260px; width: auto; min-width: 0; }
  @media (max-width: 820px) { .prose .thr-panel { grid-template-columns: 1fr; } }
  .prose .dt-metric.is-bad { grid-column: 1 / -1; border-color: #C30B0A; background: #FDF1F1; }
  .prose .dt-metric.is-bad strong { font-size: 22px; color: #9C0908; }
</style>
<style>
  .prose .cm-fig { margin: 24px 0; overflow-x: auto; width: 0; min-width: 100%; }
  .prose .cm-fig svg { width: 100%; max-width: 760px; display: block; margin: 0 auto; font-family: Helvetica, Arial, sans-serif; }
  @media (max-width: 820px) { .prose .cm-fig svg { min-width: 560px; } }
  .prose .dt-table, .prose .cm-fig, .prose .dt-formula, .prose .math-display, .prose pre { position: relative; }
  .prose .dt-table tr.hl td { background: #EEF4FB; }
  .prose .stage-figure .katex svg { height: inherit; }
  .prose #resTab th, .prose #resTab td { padding: 6px 9px; font-size: 13px; text-align: right; white-space: nowrap; }
  .prose .rm-modes { display: flex; flex-wrap: wrap; gap: 6px; }
  .prose .rm-modes button { flex: 1 1 auto; }
</style>

<p class="lead">
  A model predicts a number, for example the price of an apartment. How well does it do? On four apartments we will look at which metrics are used for regression, what each one measures and which prediction it considers best.
</p>

<p>
  This continues <a href="article.html?slug=classification-metrics-full-cycle">the article on classification metrics</a>. There the model’s answer was a class, and an error could only be counted: right or wrong. Here the answer is a number, and what matters is how far off the model was.
</p>

<p>
  The data and the model come from <a href="article.html?slug=linear-regression-by-shapes">the article on linear regression by matrix shapes</a>: four apartments, area in tens of square meters, building age in tens of years, price in millions. The normal equations gave the weights <span class="math-inline" data-tex="w = (27, -25)/23"></span> and <span class="math-inline" data-tex="b = 74/23"></span>. All predictions and residuals are fractions with denominator 23, so every metric can be checked by hand.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Area, m²</th><th>Building age, years</th><th>Price <span class="math-inline" data-tex="y"></span>, million</th><th>Prediction <span class="math-inline" data-tex="\hat y"></span></th><th>Residual <span class="math-inline" data-tex="e = y - \hat y"></span></th></tr>
  <tr><td>1</td><td>20</td><td>10</td><td>5</td><td><span class="math-inline" data-tex="\tfrac{103}{23} \approx 4.478"></span></td><td><span class="math-inline" data-tex="\tfrac{12}{23} \approx 0.522"></span></td></tr>
  <tr><td>2</td><td>30</td><td>10</td><td>5</td><td><span class="math-inline" data-tex="\tfrac{130}{23} \approx 5.652"></span></td><td><span class="math-inline" data-tex="\tfrac{-15}{23} \approx -0.652"></span></td></tr>
  <tr><td>3</td><td>10</td><td>30</td><td>1</td><td><span class="math-inline" data-tex="\tfrac{26}{23} \approx 1.130"></span></td><td><span class="math-inline" data-tex="\tfrac{-3}{23} \approx -0.130"></span></td></tr>
  <tr><td>4</td><td>40</td><td>20</td><td>6</td><td><span class="math-inline" data-tex="\tfrac{132}{23} \approx 5.739"></span></td><td><span class="math-inline" data-tex="\tfrac{6}{23} \approx 0.261"></span></td></tr>
</table></div>


<p>
  Before computing metrics, move the model’s weights and watch how the lines turn and shift and how the residuals and the numbers under the chart change. The “starting weights” button sets <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span>, where gradient descent started in the shapes article; the “trained model” button sets the weights from the normal equations.
</p>


<div class="dt-live" id="fitLive">
  <div class="dt-live-head"><strong>Interactive: move the model’s weights and watch the error</strong>
    <p>The model is <span class="math-inline" data-tex="\hat y = w_1 \cdot \text{area} + w_2 \cdot \text{age} + b"></span>. Each building age has its own line; the color of a point shows the age of its building. The red dashed segment is the residual, the gray dashed lines are the trained model.</p></div>
  <div class="thr-fig"><svg id="fitSvg" viewBox="0 0 600 380" role="img" aria-label="Apartment prices, model predictions and residuals"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="fitW1"><span>area weight <span class="math-inline" data-tex="w_1"></span></span><output id="fitW1v">2.00</output></label>
        <input id="fitW1" type="range" min="-1" max="3" step="any" value="2"></div>
      <div class="dt-control"><label for="fitW2"><span>age weight <span class="math-inline" data-tex="w_2"></span></span><output id="fitW2v">−1.00</output></label>
        <input id="fitW2" type="range" min="-3" max="1" step="any" value="-1"></div>
      <div class="dt-control"><label for="fitB"><span>intercept <span class="math-inline" data-tex="b"></span></span><output id="fitBv">1.00</output></label>
        <input id="fitB" type="range" min="-2" max="7" step="any" value="1"></div>
    </div>
      <div class="dt-presets" style="align-content: start">
        <button type="button" data-w="2,-1,1">starting weights</button>
        <button type="button" data-w="1.173913,-1.086957,3.217391">trained model</button>
        <button type="button" data-w="0,0,4.25">mean price</button>
      </div>
      <div class="dt-metrics">
        <div class="dt-metric is-main"><span>MSE (loss L)</span><strong id="fitMse">—</strong></div>
        <div class="dt-metric"><span>RMSE</span><strong id="fitRmse">—</strong></div>
        <div class="dt-metric"><span>MAE</span><strong id="fitMae">—</strong></div>
        <div class="dt-metric"><span>R²</span><strong id="fitR2">—</strong></div>
        <div class="dt-metric"><span>mean residual</span><strong id="fitBias">—</strong></div>
      </div>
  </div>
  <div class="dt-formula" id="fitF"></div>
  <p class="dt-note">The best you can get on these four apartments: <span class="math-inline" data-tex="w = (27, -25)/23 \approx (1.17;\ -1.09)"></span>, <span class="math-inline" data-tex="b = 74/23 \approx 3.22"></span>, MSE = 9/46 ≈ 0.1957. No slider position gives a smaller MSE.</p>
</div>
<script>
(function () {
  var svg = document.getElementById('fitSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var D = {"X": [[2, 1], [3, 1], [1, 3], [4, 2]], "y": [5, 5, 1, 6], "fit": [4.4783, 5.6522, 1.1304, 5.7391]};
  var W1 = document.getElementById('fitW1'), W2 = document.getElementById('fitW2'), B = document.getElementById('fitB');
  var VAR = 3.6875;
  var AC = {1: '#3576C0', 2: '#73B222', 3: '#8F7406'}, TH = [27 / 23, -25 / 23, 74 / 23];
  function sx(a) { return 70 + (a - 0.5) / 4 * 440; }
  function sy(v) { return 320 - v * 34; }
  function f2(v) { return fmt(v, 2).replace('-', '−'); }
  function seg(w1, w2, b, age, top, bot) {
    var f = function (a) { return w1 * a + w2 * age + b; }, a0 = 0.5, a1 = 4.5;
    if (Math.abs(w1) > 1e-9) {
      [top, bot].forEach(function (lim) {
        var t = (lim - w2 * age - b) / w1;
        if (w1 > 0) { if (lim === top && f(a1) > top) a1 = Math.min(a1, t); if (lim === bot && f(a0) < bot) a0 = Math.max(a0, t); }
        else { if (lim === top && f(a0) > top) a0 = Math.max(a0, t); if (lim === bot && f(a1) < bot) a1 = Math.min(a1, t); }
      });
    }
    return a1 > a0 ? [a0, f(a0), a1, f(a1)] : null;
  }
  function draw(p, w1, w2, b) {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 600, height: 380, fill: '#FFFFFF'}));
    for (var v = 0; v <= 8; v++) {
      svg.appendChild(el('line', {x1: 70, y1: sy(v), x2: 510, y2: sy(v), stroke: v ? '#F1EEE6' : '#5E5850', 'stroke-width': v ? 1 : 1.2}));
      svg.appendChild(el('text', {x: 62, y: sy(v) + 4, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, String(v)));
    }
    svg.appendChild(el('line', {x1: 70, y1: sy(0), x2: 70, y2: sy(8), stroke: '#5E5850', 'stroke-width': 1.2}));
    [1, 2, 3, 4].forEach(function (a) { svg.appendChild(el('text', {x: sx(a), y: sy(0) + 20, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, String(a * 10))); });
    svg.appendChild(el('text', {x: 510, y: sy(0) + 40, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'area, m²'));
    svg.appendChild(el('text', {x: 64, y: 30, 'font-size': 12, fill: '#5E5850'}, 'price, million'));
    [1, 2, 3].forEach(function (age) {
      var g0 = seg(TH[0], TH[1], TH[2], age, 8.3, -0.3);
      if (g0) svg.appendChild(el('line', {x1: sx(g0[0]), y1: sy(g0[1]), x2: sx(g0[2]), y2: sy(g0[3]), stroke: '#C9C3B6', 'stroke-width': 1.6, 'stroke-dasharray': '6 4'}));
    });
    [1, 2, 3].forEach(function (age) {
      var s0 = seg(w1, w2, b, age, 8.3, -0.3);
      if (!s0) return;
      svg.appendChild(el('line', {x1: sx(s0[0]), y1: sy(s0[1]), x2: sx(s0[2]), y2: sy(s0[3]), stroke: AC[age], 'stroke-width': 3}));
      svg.appendChild(el('text', {x: sx(s0[2]) + 6, y: sy(s0[3]) + 4, 'font-size': 12, 'font-weight': 700, fill: AC[age]}, (s0[2] >= 4.49 ? 'age ' : '') + age * 10 + ' yrs'));
    });
    for (var i = 0; i < 4; i++) {
      var x = sx(D.X[i][0]), y = D.y[i], c = AC[D.X[i][1]], py = Math.max(-0.3, Math.min(8.3, p[i]));
      svg.appendChild(el('line', {x1: x, y1: sy(y), x2: x, y2: sy(py), stroke: '#C30B0A', 'stroke-width': 2.4, 'stroke-dasharray': '5 4'}));
      svg.appendChild(el('circle', {cx: x, cy: sy(py), r: 4.5, fill: '#FFFFFF', stroke: c, 'stroke-width': 2.4}));
      svg.appendChild(el('circle', {cx: x, cy: sy(y), r: 11, fill: c, stroke: '#FFFFFF', 'stroke-width': 1.6}));
      svg.appendChild(el('text', {x: x, y: sy(y) + 4.5, 'text-anchor': 'middle', 'font-size': 12, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
      var e = y - p[i];
      svg.appendChild(el('text', {x: x - 16, y: (sy(y) + sy(py)) / 2 + 4, 'text-anchor': 'end', 'font-size': 12, 'font-weight': 700, fill: '#9C0908'}, (e > 0 ? '+' : '') + f2(e)));
    }
  }
  function update() {
    var w1 = +W1.value, w2 = +W2.value, b = +B.value;
    var p = D.X.map(function (r) { return w1 * r[0] + w2 * r[1] + b; });
    var se = 0, sa = 0, sq = 0;
    p.forEach(function (v, i) { var e = D.y[i] - v; se += e; sa += Math.abs(e); sq += e * e; });
    var mse = sq / 4;
    document.getElementById('fitW1v').textContent = f2(w1);
    document.getElementById('fitW2v').textContent = f2(w2);
    document.getElementById('fitBv').textContent = f2(b);
    document.getElementById('fitMse').textContent = fmt(mse, 4);
    document.getElementById('fitRmse').textContent = fmt(Math.sqrt(mse), 3);
    document.getElementById('fitMae').textContent = fmt(sa / 4, 3);
    document.getElementById('fitR2').textContent = f2(1 - mse / VAR).replace(/(,\d\d)$/, '$1') ;
    document.getElementById('fitBias').textContent = f2(se / 4);
    var c = function (v) { return fmt(Math.abs(v), 2).replace(',', '.'); };
    tex(document.getElementById('fitF'),
        '\\hat y = ' + (w1 < 0 ? '-' : '') + c(w1) + ' \\cdot \\text{area} ' + (w2 < 0 ? '- ' : '+ ') + c(w2) + ' \\cdot \\text{age} ' + (b < 0 ? '- ' : '+ ') + c(b) +
        ',\\qquad \\text{MSE} = \\tfrac{1}{4}\\sum e_i^2 = ' + fmt(mse, 4).replace(',', '.'), 'MSE ' + fmt(mse, 4));
    draw(p, w1, w2, b);
  }
  [W1, W2, B].forEach(function (r) { r.addEventListener('input', update); });
  document.querySelectorAll('#fitLive [data-w]').forEach(function (btn) {
    btn.addEventListener('click', function () { var v = btn.getAttribute('data-w').split(','); W1.value = v[0]; W2.value = v[1]; B.value = v[2]; update(); });
  });
  update();
})();
</script>


<p>
  The trained model has the smallest possible MSE, 0.1957, and its mean residual is exactly zero. But a zero mean residual is easy to get from a bad model too: the “mean price” button also gives zero, with an MSE of 3.69. The mean residual only shows a tilt to one side; the size of the misses is measured by MAE, MSE and RMSE.
</p>

<p>
  In Parts 1–4 the metrics are computed on the same apartments the model was trained on, as in the shapes article. This makes the formulas easier to work through. Part 5 shows why this is not enough to evaluate a model.
</p>


## Part 1. Residuals, MAE, MSE and RMSE

<p>
  All regression metrics start from residuals, the differences between the true answer and the prediction. Then the residuals have to be collapsed into one number, and the way we do it decides which misses matter more.
</p>


<div class="stage" id="stageResid" tabindex="0">
  <div class="stage-figure">
<svg id="residSvg" viewBox="0 0 960 620" role="img" aria-label="Prices of four apartments, the linear regression lines and the residuals"><style>#residSvg { font-family: Helvetica, Arial, sans-serif; }</style>
<rect x="0" y="0" width="960" height="620" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/>
<g data-key="axes"><line x1="120" y1="500" x2="790" y2="500" stroke="#5E5850" stroke-width="1.2"/><line x1="120" y1="500" x2="120" y2="38" stroke="#5E5850" stroke-width="1.2"/><text x="112" y="504" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="112" y="438" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><line x1="120" y1="434" x2="790" y2="434" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="372" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="120" y1="368" x2="790" y2="368" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="306" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">3</text><line x1="120" y1="302" x2="790" y2="302" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="240" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="120" y1="236" x2="790" y2="236" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">5</text><line x1="120" y1="170" x2="790" y2="170" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="108" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="120" y1="104" x2="790" y2="104" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="42" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">7</text><line x1="120" y1="38" x2="790" y2="38" stroke="#F1EEE6" stroke-width="1"/><line x1="203.75" y1="500" x2="203.75" y2="505" stroke="#5E5850" stroke-width="1"/><text x="203.75" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><line x1="371.25" y1="500" x2="371.25" y2="505" stroke="#5E5850" stroke-width="1"/><text x="371.25" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="538.75" y1="500" x2="538.75" y2="505" stroke="#5E5850" stroke-width="1"/><text x="538.75" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><line x1="706.25" y1="500" x2="706.25" y2="505" stroke="#5E5850" stroke-width="1"/><text x="706.25" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="790" y="538" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">area, m²</text><text x="114" y="26" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">price, million</text></g>
<g data-key="sq" data-only="1"><rect x="371.25" y="170" width="34.43" height="34.43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="411.68" y="192.22" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.272</text><rect x="538.75" y="126.96" width="43.04" height="43.04" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="587.79" y="153.48" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.425</text><rect x="203.75" y="425.39" width="8.61" height="8.61" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="218.36" y="434.7" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.017</text><rect x="706.25" y="104" width="17.22" height="17.22" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="729.47" y="117.61" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.068</text></g>
<g data-key="lines"><line x1="120" y1="320.65" x2="790" y2="10.74" stroke="#3576C0" stroke-width="3"/><text x="798" y="15.74" font-size="13" fill="#2A5E9B" text-anchor="start" font-weight="700">age 10 yrs</text><line x1="120" y1="392.39" x2="790" y2="82.48" stroke="#73B222" stroke-width="3"/><text x="798" y="87.48" font-size="13" fill="#5F9420" text-anchor="start" font-weight="700">age 20 yrs</text><line x1="120" y1="464.13" x2="790" y2="154.22" stroke="#8F7406" stroke-width="3"/><text x="798" y="159.22" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">age 30 yrs</text></g>
<g data-key="seg" data-only="1"><line x1="371.25" y1="204.43" x2="371.25" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="126.96" x2="538.75" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="425.39" x2="203.75" y2="434" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="121.22" x2="706.25" y2="104" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="lab" data-only="1"><line x1="371.25" y1="204.43" x2="371.25" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="126.96" x2="538.75" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="425.39" x2="203.75" y2="434" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="121.22" x2="706.25" y2="104" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><text x="355.25" y="192.22" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">+0.52</text><text x="522.75" y="153.48" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">−0.65</text><text x="187.75" y="434.7" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">−0.13</text><text x="690.25" y="117.61" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">+0.26</text></g>
<g data-key="labs" data-only="1"><line x1="371.25" y1="204.43" x2="371.25" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="126.96" x2="538.75" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="425.39" x2="203.75" y2="434" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="121.22" x2="706.25" y2="104" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><text x="355.25" y="192.22" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0.52</text><text x="522.75" y="153.48" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0.65</text><text x="187.75" y="434.7" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0.13</text><text x="690.25" y="117.61" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0.26</text></g>
<g data-key="marks"><circle cx="371.2" cy="204.4" r="5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.4"/><circle cx="538.8" cy="127.0" r="5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.4"/><circle cx="203.8" cy="425.4" r="5" fill="#FFFFFF" stroke="#8F7406" stroke-width="2.4"/><circle cx="706.2" cy="121.2" r="5" fill="#FFFFFF" stroke="#73B222" stroke-width="2.4"/></g>
<g data-key="dots"><circle cx="371.2" cy="170.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="371.25" y="174.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="538.8" cy="170.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="538.75" y="174.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="203.8" cy="434.0" r="11" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.6"/><text x="203.75" y="438.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="706.2" cy="104.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.6"/><text x="706.25" y="108.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g>
<g data-key="f_pred" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\hat y = \tfrac{1}{23}\,(27 \cdot \text{area} - 25 \cdot \text{age} + 74)"></div></foreignObject></g>
<g data-key="f_bias" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\bar e = \tfrac14 \cdot \tfrac{12 - 15 - 3 + 6}{23} = 0"></div></foreignObject></g>
<g data-key="f_mae" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{MAE} = \tfrac14 \cdot \tfrac{12 + 15 + 3 + 6}{23} = \tfrac{9}{23} \approx 0.391\ \text{million}"></div></foreignObject></g>
<g data-key="f_mse" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{MSE} = \tfrac14 \cdot \tfrac{144 + 225 + 9 + 36}{529} = \tfrac{9}{46} \approx 0.196\ \text{million}^2"></div></foreignObject></g>
<g data-key="f_rmse" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{RMSE} = \sqrt{0.196} \approx 0.442\ \text{million} \;\ge\; \text{MAE} \approx 0.391"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axes dots" data-focus="dots">
      <div class="step-kicker">Step 1 · prices</div>
      <h4>Four apartments</h4>
      <p>Area runs horizontally, price in millions vertically. The color of a point shows the building age: the two blue apartments are in 10-year-old buildings, the green one in a 20-year-old building, the brown one in a 30-year-old building.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks f_pred" data-focus="lines f_pred">
      <div class="step-kicker">Step 2 · model</div>
      <h4>The model is three parallel lines</h4>
      <p>The model has two features, so each building age gets its own line. The slope is the same for all: <span class="math-inline" data-tex="27/23 \approx 1.17"></span> million per 10 m². Every 10 years of age lower the line by <span class="math-inline" data-tex="25/23 \approx 1.09"></span> million.</p>
<p>The prediction for an apartment is a point on the line of its color (white circle). For the first one: <span class="math-inline" data-tex="(27 \cdot 2 - 25 \cdot 1 + 74)/23 = 103/23 \approx 4.48"></span> million, while the true price is 5.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks seg lab" data-focus="seg lab">
      <div class="step-kicker">Step 3 · residuals</div>
      <h4>Residual: truth minus prediction</h4>
      <p>The red dashed segment from a point to its line is the residual <span class="math-inline" data-tex="e_i = y_i - \hat y_i"></span>. A point above the line has a plus: the model underestimated the apartment; a point below has a minus: it overestimated. All four residuals are fractions with denominator 23: <span class="math-inline" data-tex="(12,\ -15,\ -3,\ 6)/23"></span>.</p>
<p>In the shapes article the residual is written the other way around, <span class="math-inline" data-tex="R = \hat Y - Y"></span>. The sign does not affect MAE, MSE and RMSE, but it does affect the bias.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks seg lab f_bias" data-focus="f_bias">
      <div class="step-kicker">Step 4 · bias</div>
      <h4>The mean of the residuals is exactly zero</h4>
      <p><span class="math-inline" data-tex="12 - 15 - 3 + 6 = 0"></span>: the points above the lines and below them balance out. This is not a coincidence. For least squares with an intercept, the residuals on the training data always sum to zero: this is the condition <span class="math-inline" data-tex="\tilde X^\top R = 0"></span> for the column of ones from Part 7 of the shapes article.</p>
<p>So the bias of a trained regression is checked only on new data. It says nothing about the size of the misses in any case: pluses and minuses cancel out.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks seg labs f_mae" data-focus="labs f_mae">
      <div class="step-kicker">Step 5 · MAE</div>
      <h4>MAE: the mean length of the dashes</h4>
      <p>Drop the sign and average the lengths of the red segments: MAE <span class="math-inline" data-tex="= 9/23 \approx 0.391"></span> million. The model is off by 391 thousand on average.</p>
<p>MAE is in the same units as the prices and needs no conversion to read. Every ruble of a miss weighs the same.</p>
    </div>
    <div class="step-panel" data-on="axes sq dots lines marks seg f_mse" data-focus="sq f_mse">
      <div class="step-kicker">Step 6 · MSE</div>
      <h4>MSE: the mean area of the squares</h4>
      <p>On each residual we build a square with side <span class="math-inline" data-tex="|e_i|"></span>: the number next to it is its area. The second apartment, with a miss of 0.65, gives 0.425; the third, with a miss of 0.13, gives only 0.017.</p>
<p>The mean of the areas is the MSE <span class="math-inline" data-tex="= 9/46 \approx 0.196"></span>. This is exactly <span class="math-inline" data-tex="L^* = 0.1957"></span> from the shapes article. That is where the name “least squares” comes from: the method places the lines so that the total area of these squares is as small as possible.</p>
    </div>
    <div class="step-panel" data-on="axes sq dots lines marks seg f_rmse" data-focus="f_rmse">
      <div class="step-kicker">Step 7 · RMSE</div>
      <h4>RMSE brings back millions</h4>
      <p>The square root of MSE is in millions again: RMSE <span class="math-inline" data-tex="\approx 0.442"></span>. It is the side of a square whose area equals the mean area of the four squares.</p>
<p>RMSE is never smaller than MAE. The more the misses differ in size, the larger the gap; this is worked out in detail below.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


<p>
  Below, each step is covered in detail: what exactly is computed, how the metric reacts to individual misses and how the metrics are related.
</p>

### The residual and its sign

<p>
  The residual of apartment <span class="math-inline" data-tex="i"></span> is the difference between the true price and the prediction:
</p>

<div class="math-display" data-tex="e_i = y_i - \hat y_i"></div>

<p>
  The sign shows the direction of the miss. A positive residual means the model underestimated the apartment: the first one costs 5 million, and the regression gave <span class="math-inline" data-tex="103/23 \approx 4.478"></span>, so the residual is <span class="math-inline" data-tex="+0.522"></span>. A negative one means it overestimated: the second one costs 5, the model gave <span class="math-inline" data-tex="130/23 \approx 5.652"></span>, so the residual is <span class="math-inline" data-tex="-0.652"></span>.
</p>

<p>
  In the shapes article the residual is written with the opposite sign, <span class="math-inline" data-tex="R = \hat Y - Y"></span>, which is more convenient for deriving the gradient. Metrics more often use <span class="math-inline" data-tex="y - \hat y"></span>. The sign does not affect MAE, MSE and RMSE, but it does affect the bias.
</p>

<p>
  Statistics distinguishes a residual from an error. An error is the deviation from the true relationship, which we do not know. A residual is the deviation from the model’s prediction, and it can be computed. Metrics work with residuals even though their names contain the word error.
</p>

<p>
  All the residuals and what is computed from them, in one table:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th><span class="math-inline" data-tex="y"></span></th><th><span class="math-inline" data-tex="\hat y"></span></th><th><span class="math-inline" data-tex="e = y - \hat y"></span></th><th><span class="math-inline" data-tex="|e|"></span></th><th><span class="math-inline" data-tex="e^2"></span></th></tr>
  <tr><td>1</td><td>5</td><td>4.478</td><td>+0.522 &nbsp;(12/23)</td><td>0.522</td><td>0.272 &nbsp;(144/529)</td></tr>
  <tr class="hl"><td>2</td><td>5</td><td>5.652</td><td>−0.652 &nbsp;(-15/23)</td><td>0.652</td><td>0.425 &nbsp;(225/529)</td></tr>
  <tr><td>3</td><td>1</td><td>1.130</td><td>−0.130 &nbsp;(-3/23)</td><td>0.130</td><td>0.017 &nbsp;(9/529)</td></tr>
  <tr><td>4</td><td>6</td><td>5.739</td><td>+0.261 &nbsp;(6/23)</td><td>0.261</td><td>0.068 &nbsp;(36/529)</td></tr>
  <tr><td><b>sum</b></td><td><b>17</b></td><td><b>17</b></td><td><b>0</b></td><td><b>1.565</b> (36/23)</td><td><b>0.783</b> (414/529)</td></tr>
  <tr><td><b>mean</b></td><td><b>4.25</b></td><td></td><td><b>0</b> (bias)</td><td><b>0.391</b> (MAE)</td><td><b>0.196</b> (MSE)</td></tr>
</table></div>


### Bias

<p>
  The mean of the signed residuals is called the bias:
</p>

<div class="math-display" data-tex="\bar e = \frac{1}{n}\sum_i e_i = \frac{1}{4}\cdot\frac{12 - 15 - 3 + 6}{23} = 0"></div>

<p>
  The zero here is no accident. Least squares chooses the weights so that the residual vector is perpendicular to every column of <span class="math-inline" data-tex="\tilde X"></span>, including the column of ones, which is responsible for the intercept <span class="math-inline" data-tex="b"></span>. Being perpendicular to the column of ones means exactly that <span class="math-inline" data-tex="\sum_i e_i = 0"></span>: this is the condition <span class="math-inline" data-tex="\tilde X^\top R = 0"></span> from Part 7 of the shapes article. Any linear regression with an intercept has zero bias on its training data, so checking the bias makes sense only on new data.
</p>

<p>
  Bias is tied to MSE by an exact formula: the mean square of the residuals equals the square of their mean plus their variance.
</p>

<div class="math-display" data-tex="\text{MSE} = \bar e^{\,2} + \text{Var}(e)"></div>

<p>
  This is the same formula as <span class="math-inline" data-tex="\text{Var}(x) = \overline{x^2} - \bar x^{\,2}"></span>, read in the other direction. For the trained regression <span class="math-inline" data-tex="\bar e = 0"></span>, so the whole MSE is the spread of the residuals: <span class="math-inline" data-tex="0.196 = 0 + 0.196"></span>. If we add 0.5 million to every prediction, the residuals shift by <span class="math-inline" data-tex="-0.5"></span>, the spread stays the same, and the squared bias is added to the MSE: <span class="math-inline" data-tex="0.25 + 0.196 = 0.446"></span>. So shifting all predictions of a trained regression by the same number can only make it worse.
</p>

### MAE: the mean absolute value

<div class="math-display" data-tex="\text{MAE} = \frac{1}{n}\sum_i |e_i| = \frac{1}{4}\cdot\frac{12 + 15 + 3 + 6}{23} = \frac{9}{23} \approx 0.391"></div>

<p>
  MAE is the average distance between prediction and price, in millions: the model is off by 391 thousand on average. For scale: the prices range from 1 to 6 million, and their standard deviation is 1.92 million.
</p>

<p>
  The main property of MAE is that every ruble of a miss costs the same. Move a prediction 0.1 million closer to the price, and MAE drops by <span class="math-inline" data-tex="0.1/4 = 0.025"></span> for any apartment, whether its miss is 0.13 or 0.65. A model that minimizes MAE spends no more effort on large misses than on small ones. Part 3 shows what this leads to: the best constant prediction for MAE is the median.
</p>

<p>
  It is useful to look at the maximum error (max error) next to MAE: for our regression it is 0.652 million, on the second apartment. It is needed where the worst case matters rather than the average one.
</p>

### MSE: the mean square

<div class="math-display" data-tex="\text{MSE} = \frac{1}{n}\sum_i e_i^2 = \frac{1}{4}\cdot\frac{144 + 225 + 9 + 36}{529} = \frac{9}{46} \approx 0.196"></div>

<p>
  Squaring changes the weight of the misses. The second apartment gives 42 % of the sum of absolute values (<span class="math-inline" data-tex="15/36"></span>) but 54 % of the sum of squares (<span class="math-inline" data-tex="225/414"></span>). The third gives 8 % of the absolute values and only 2 % of the squares. The larger a miss, the larger its share of the MSE.
</p>

<p>
  You can also see this in how MSE reacts when one prediction is corrected. Move the prediction 0.1 million closer to the price for:
</p>

<ul>
  <li>the second apartment: the square falls from <span class="math-inline" data-tex="0.652^2 = 0.425"></span> to <span class="math-inline" data-tex="0.552^2 = 0.305"></span>, and MSE drops by 0.030;</li>
  <li>the third: from <span class="math-inline" data-tex="0.130^2 = 0.017"></span> to <span class="math-inline" data-tex="0.030^2 = 0.001"></span>, and MSE drops by 0.004.</li>
</ul>

<p>
  MAE would drop by the same 0.025 in both cases. For the same step MSE rewards correcting the second apartment 7.5 times more: the gain is proportional to the size of the miss, <span class="math-inline" data-tex="(e^2 - (e - \delta)^2)/n \approx 2e\delta/n"></span>. So a model trained on MSE fights large misses first.
</p>

<p>
  MSE is exactly what linear regression minimizes: <span class="math-inline" data-tex="9/46"></span> is <span class="math-inline" data-tex="L^* = 0.1957"></span> from the shapes article, the minimum that gradient descent converges to and that the normal equations give in one formula. No other weights give a smaller MSE on these four apartments. This is not true for MAE: other weights could give an MAE below 0.391, because the regression was not trained on it.
</p>

<p>
  MSE has awkward units, millions squared. On the other hand, it is tied to the variance: the MSE of a constant prediction equal to the mean price is the variance of the prices, 3.6875. This is what <span class="math-inline" data-tex="R^2"></span> in Part 4 is built on.
</p>

### RMSE: the square root of MSE

<div class="math-display" data-tex="\text{RMSE} = \sqrt{\text{MSE}} = \sqrt{0.196} \approx 0.442"></div>

<p>
  The root brings back millions, so RMSE can be placed next to MAE. It is the quadratic mean of the absolute residuals: the side of a square whose area equals the mean area of the four squares in the scene.
</p>

<p>
  RMSE is never smaller than MAE. Apply the same formula, “mean square = square of the mean + variance”, to the absolute residuals:
</p>

<div class="math-display" data-tex="\text{RMSE}^2 = \text{MAE}^2 + \text{Var}(|e|) = 0.391^2 + 0.043 = 0.153 + 0.043 = 0.196"></div>

<p>
  Variance is never negative, so <span class="math-inline" data-tex="\text{RMSE} \ge \text{MAE}"></span>. They are equal only when <span class="math-inline" data-tex="\text{Var}(|e|) = 0"></span>, that is, when all misses have the same size. This was the case for the starting weights <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span> from the shapes article: all four misses are exactly 1 million, and MAE, MSE and RMSE all equal 1.
</p>

<p>
  RMSE is also bounded from above: <span class="math-inline" data-tex="\text{RMSE} \le \sqrt{n}\cdot\text{MAE}"></span>. The bound is reached when the whole miss falls on one apartment. For four apartments the ratio RMSE/MAE lies between 1 and <span class="math-inline" data-tex="\sqrt{4} = 2"></span>; for the trained regression it is 1.13. The closer the ratio is to the upper bound, the more the misses are concentrated on a few objects.
</p>

<p>
  So RMSE cannot be read as a “typical miss”. It reflects both the typical misses and how much the large ones stand out among them.
</p>

<p>
  The interactive recomputes all these formulas every time a prediction moves. The “starting weights” button makes every miss equal to 1 and RMSE equal to MAE. “All predictions +0.5” shows how the bias is added to the MSE. “Error only on apartment 3” brings the ratio RMSE/MAE up to 2.
</p>


<div class="dt-live" id="resLive">
  <div class="dt-live-head"><strong>Interactive: move the predictions and watch the metrics</strong>
    <p>Drag the blue dash of any apartment up or down, or pick an apartment with a button and move the slider. The buttons on the right set ready-made predictions.</p></div>
  <div class="thr-fig"><svg id="resSvg" viewBox="0 0 640 330" role="img" aria-label="Prices, predictions and residuals of four apartments" style="touch-action: pan-y; cursor: ns-resize; user-select: none; -webkit-user-select: none"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="rm-modes" id="resPick"><button type="button" data-k="0" aria-pressed="false">apt 1</button><button type="button" data-k="1" aria-pressed="true">apt 2</button><button type="button" data-k="2" aria-pressed="false">apt 3</button><button type="button" data-k="3" aria-pressed="false">apt 4</button></div>
      <div class="dt-control"><label for="resR"><span id="resLab">prediction, apt 2</span><output id="resV">—</output></label>
        <input id="resR" type="range" min="0" max="8" step="0.05" value="5.65"></div>
      <div class="dt-seg"><button type="button" id="resSq" aria-pressed="false">show squares</button></div>
    </div>
    <div class="dt-presets" style="align-content: start">
      <button type="button" data-preset="fit">trained regression</button>
      <button type="button" data-preset="start">starting weights: every miss is 1</button>
      <button type="button" data-preset="shift">all predictions +0.5</button>
      <button type="button" data-preset="one">error only on apartment 3</button>
    </div>
    <div class="dt-metrics">
      <div class="dt-metric"><span>bias</span><strong id="resB">—</strong></div>
      <div class="dt-metric"><span>MAE</span><strong id="resMae">—</strong></div>
      <div class="dt-metric"><span>MSE</span><strong id="resMse">—</strong></div>
      <div class="dt-metric"><span>RMSE</span><strong id="resRmse">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>RMSE / MAE (from 1 to √4 = 2)</span><strong id="resRatio">—</strong></div>
    </div>
  </div>
  <div class="dt-table"><table class="shape-table" id="resTab"><tr><th></th><th>apt 1</th><th>apt 2</th><th>apt 3</th><th>apt 4</th><th>sum</th></tr></table></div>
  <div class="dt-formula" id="resF1"></div>
  <div class="dt-formula" id="resF2"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('resSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var D = {"y": [5, 5, 1, 6], "p": [4.4783, 5.6522, 1.1304, 5.7391], "s": [4, 6, 0, 7]};
  var n = D.y.length, p = D.p.slice(), sel = 1, squares = false, drag = false;
  var R = document.getElementById('resR');
  var AC = {1: '#3576C0', 2: '#73B222', 3: '#8F7406'}, AREA = [2, 3, 1, 4], AGE = [1, 1, 3, 2];
  function cx(i) { return 70 + (AREA[i] - 0.5) * 140; }
  function sy(v) { return 290 - v * 30; }
  function vy(py) { return Math.max(0, Math.min(8, Math.round((290 - py) / 30 * 20) / 20)); }
  function f3(v) { return fmt(v, 3).replace('-', '−'); }
  function draw(e) {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 640, height: 330, fill: '#FFFFFF'}));
    svg.appendChild(el('rect', {x: cx(sel) - 50, y: 40, width: 100, height: 252, fill: '#EEF4FB'}));
    for (var v = 0; v <= 8; v++) {
      svg.appendChild(el('line', {x1: 50, y1: sy(v), x2: 630, y2: sy(v), stroke: v ? '#F1EEE6' : '#D8D4C8'}));
      svg.appendChild(el('text', {x: 44, y: sy(v) + 4, 'text-anchor': 'end', 'font-size': 11, fill: '#5E5850'}, String(v)));
    }
    svg.appendChild(el('text', {x: 52, y: 32, 'font-size': 11, fill: '#5E5850'}, 'price, million'));
    for (var i = 0; i < n; i++) {
      var s = Math.abs(e[i]) * 30, top = Math.min(sy(D.y[i]), sy(p[i]));
      if (squares && s > 0.5) svg.appendChild(el('rect', {x: cx(i), y: top, width: s, height: s, fill: '#FCE9E9', 'fill-opacity': 0.75, stroke: '#C30B0A', 'stroke-width': 1}));
    }
    for (var j = 0; j < n; j++) {
      svg.appendChild(el('line', {x1: cx(j), y1: sy(p[j]), x2: cx(j), y2: sy(D.y[j]), stroke: '#C30B0A', 'stroke-width': 2.6, 'stroke-dasharray': '5 4'}));
      svg.appendChild(el('circle', {cx: cx(j), cy: sy(D.y[j]), r: 12, fill: AC[AGE[j]], stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: cx(j), y: sy(D.y[j]) + 4, 'text-anchor': 'middle', 'font-size': 11, 'font-weight': 700, fill: '#FFFFFF'}, String(j + 1)));
      svg.appendChild(el('line', {x1: cx(j) - 24, y1: sy(p[j]), x2: cx(j) + 24, y2: sy(p[j]), stroke: j === sel ? '#2A5E9B' : '#3576C0', 'stroke-width': j === sel ? 6 : 4}));
      svg.appendChild(el('text', {x: cx(j), y: 310, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, AREA[j] * 10 + ' m²'));
      svg.appendChild(el('text', {x: cx(j) - 30, y: (sy(p[j]) + sy(D.y[j])) / 2 + 4, 'text-anchor': 'end', 'font-size': 12, 'font-weight': 700, fill: '#9C0908'}, (e[j] > 0 ? '+' : '') + f3(e[j])));
    }
    svg.appendChild(el('text', {x: 630, y: 328, 'text-anchor': 'end', 'font-size': 11, fill: '#5E5850'}, 'area; red dashes: residual e = y − ŷ'));
  }
  function update() {
    var e = D.y.map(function (v, i) { return v - p[i]; });
    var se = 0, sa = 0, sq = 0;
    e.forEach(function (v) { se += v; sa += Math.abs(v); sq += v * v; });
    var b = se / n, mae = sa / n, mse = sq / n, rmse = Math.sqrt(mse);
    document.getElementById('resB').textContent = f3(b);
    document.getElementById('resMae').textContent = fmt(mae, 3);
    document.getElementById('resMse').textContent = fmt(mse, 3);
    document.getElementById('resRmse').textContent = fmt(rmse, 3);
    document.getElementById('resRatio').textContent = mae > 1e-9 ? fmt(rmse / mae, 2) : '—';
    document.getElementById('resLab').textContent = 'prediction, apt ' + (sel + 1);
    document.getElementById('resV').textContent = fmt(p[sel], 2);
    R.value = p[sel];
    var rows = [['e', e, se], ['|e|', e.map(Math.abs), sa], ['e²', e.map(function (v) { return v * v; }), sq]];
    var tab = document.getElementById('resTab');
    while (tab.rows.length > 1) tab.deleteRow(1);
    rows.forEach(function (r) {
      var tr = tab.insertRow();
      tr.insertCell().innerHTML = '<b>' + r[0] + '</b>';
      r[1].forEach(function (v, i) { var c = tr.insertCell(); c.textContent = f3(v); if (i === sel) c.className = 'hl'; });
      tr.insertCell().innerHTML = '<b>' + f3(r[2]) + '</b>';
    });
    var c = function (v) { return fmt(v, 3).replace(',', '.'); };
    tex(document.getElementById('resF1'), '\\text{MSE} = \\bar e^{\\,2} + \\text{Var}(e):\\quad ' + c(mse) + ' = ' + c(b * b) + ' + ' + c(mse - b * b), 'MSE = bias² + Var(e)');
    tex(document.getElementById('resF2'), '\\text{RMSE}^2 = \\text{MAE}^2 + \\text{Var}(|e|):\\quad ' + c(mse) + ' = ' + c(mae * mae) + ' + ' + c(mse - mae * mae), 'RMSE² = MAE² + Var(|e|)');
    draw(e);
  }
  function pick(k) {
    sel = k;
    document.querySelectorAll('#resPick [data-k]').forEach(function (o) { o.setAttribute('aria-pressed', String(+o.getAttribute('data-k') === k)); });
  }
  function fromEvent(ev, start) {
    var r = svg.getBoundingClientRect(), x = (ev.clientX - r.left) * 640 / r.width, y = (ev.clientY - r.top) * 330 / r.height;
    if (start) { var best = 0; for (var q = 1; q < n; q++) if (Math.abs(cx(q) - x) < Math.abs(cx(best) - x)) best = q; pick(best); }
    p[sel] = vy(y); update();
  }
  svg.addEventListener('pointerdown', function (ev) { drag = true; svg.setPointerCapture(ev.pointerId); fromEvent(ev, true); });
  svg.addEventListener('pointermove', function (ev) { if (drag) fromEvent(ev, false); });
  svg.addEventListener('pointerup', function () { drag = false; });
  svg.addEventListener('pointercancel', function () { drag = false; });
  R.addEventListener('input', function () { p[sel] = +R.value; update(); });
  document.querySelectorAll('#resPick [data-k]').forEach(function (b) { b.addEventListener('click', function () { pick(+b.getAttribute('data-k')); update(); }); });
  document.getElementById('resSq').addEventListener('click', function () {
    squares = !squares; this.setAttribute('aria-pressed', String(squares)); this.textContent = squares ? 'hide squares' : 'show squares'; update();
  });
  document.querySelectorAll('#resLive [data-preset]').forEach(function (b) {
    b.addEventListener('click', function () {
      var k = b.getAttribute('data-preset');
      if (k === 'fit') p = D.p.slice();
      if (k === 'start') p = D.s.slice();
      if (k === 'shift') p = D.p.map(function (v) { return v + 0.5; });
      if (k === 'one') { p = D.y.slice(); p[2] = D.y[2] + 2; pick(2); }
      update();
    });
  });
  update();
})();
</script>

## Part 2. MAE versus RMSE: one outlier

<p>
  Suppose the regression is already trained, and the price of the fourth apartment was entered in the database with an extra zero: 60 million instead of 6. The prediction stays the same, <span class="math-inline" data-tex="5.739"></span>, and the residual becomes <span class="math-inline" data-tex="+54.26"></span> instead of <span class="math-inline" data-tex="+0.26"></span>.
</p>


<div class="dt-live" id="outLive">
  <div class="dt-live-head"><strong>Interactive: a typo in the price of one apartment</strong>
    <p>The regression’s predictions stay the same, only the recorded price of apartment 4 changes. The absolute residuals are on top, their squares below.</p></div>
  <div class="thr-fig"><svg id="outSvg" viewBox="0 0 600 360" role="img" aria-label="Absolute and squared residuals of four apartments"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="outR"><span>price of apt 4, million</span><output id="outV">6</output></label>
        <input id="outR" type="range" min="0" max="60" step="0.5" value="6"></div>
      <div class="dt-presets"><button type="button" data-v="6">6, as it was</button><button type="button" data-v="60">extra zero: 60</button></div>
    </div>
    <div class="dt-metrics">
      <div class="dt-metric"><span>MAE</span><strong id="outMae">—</strong></div>
      <div class="dt-metric"><span>RMSE</span><strong id="outRmse">—</strong></div>
    </div>
    <div class="dt-metrics">
      <div class="dt-metric"><span>RMSE / MAE</span><strong id="outRatio">—</strong></div>
      <div class="dt-metric"><span>apt 4 share of the sum of squares</span><strong id="outShare">—</strong></div>
    </div>
  </div>
  <div class="dt-formula" id="outF1"></div>
  <div class="dt-formula" id="outF2"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('outSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var D = {"y": [5, 5, 1, 6], "p": [4.4783, 5.6522, 1.1304, 5.7391]};
  var R = document.getElementById('outR');
  function cx(i) { return 120 + i * 130; }
  function lab(v) { return v >= 100 ? String(Math.round(v)) : fmt(v, v < 10 ? 3 : 1); }
  function update() {
    var y = D.y.slice(); y[3] = +R.value;
    var e = y.map(function (v, i) { return v - D.p[i]; });
    var a = e.map(Math.abs), q = e.map(function (v) { return v * v; });
    var sa = a.reduce(function (s, v) { return s + v; }, 0), sq = q.reduce(function (s, v) { return s + v; }, 0);
    var maeV = sa / 4, rmseV = Math.sqrt(sq / 4);
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 600, height: 360, fill: '#FFFFFF'}));
    var P1 = {top: 34, h: 120, max: Math.max(1, Math.max.apply(null, a))}, P2 = {top: 204, h: 120, max: Math.max(1, Math.max.apply(null, q))};
    [[P1, '|e|, million', a, '#C29E08', '#F6EFD0', maeV, 'MAE '], [P2, 'e², million²', q, '#3576C0', '#DCE8F5', sq / 4, 'MSE ']].forEach(function (r) {
      var P = r[0], vals = r[2], base = P.top + P.h;
      svg.appendChild(el('line', {x1: 40, y1: base, x2: 590, y2: base, stroke: '#D8D4C8'}));
      svg.appendChild(el('text', {x: 40, y: P.top - 14, 'font-size': 13, 'font-weight': 700, fill: '#111111'}, r[1] + ' (scale up to ' + lab(P.max) + ')'));
      vals.forEach(function (v, i) {
        var h = v / P.max * P.h;
        svg.appendChild(el('rect', {x: cx(i) - 30, y: base - h, width: 60, height: h, fill: r[4], stroke: r[3], 'stroke-width': 1.4}));
        svg.appendChild(el('text', {x: cx(i), y: base - h - 5, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, lab(v)));
        svg.appendChild(el('text', {x: cx(i), y: base + 15, 'text-anchor': 'middle', 'font-size': 11, 'font-weight': 700, fill: i === 3 ? '#2A5E9B' : '#5E5850'}, 'apt ' + (i + 1)));
      });
      var my = base - r[5] / P.max * P.h;
      svg.appendChild(el('line', {x1: 44, y1: my, x2: 586, y2: my, stroke: r[3], 'stroke-width': 2, 'stroke-dasharray': '6 4'}));
      svg.appendChild(el('text', {x: 586, y: my - 5, 'text-anchor': 'end', 'font-size': 12, 'font-weight': 700, fill: r[3]}, r[6] + lab(r[5])));
    });
    document.getElementById('outV').textContent = fmt(y[3], y[3] % 1 ? 1 : 0);
    document.getElementById('outMae').textContent = fmt(maeV, 3);
    document.getElementById('outRmse').textContent = fmt(rmseV, 3);
    document.getElementById('outRatio').textContent = fmt(rmseV / maeV, 2);
    document.getElementById('outShare').textContent = fmt(q[3] / sq * 100, q[3] / sq > 0.995 ? 2 : 0) + ' %';
    var c = function (v, d) { return fmt(v, d).replace(',', '.'); };
    tex(document.getElementById('outF1'), '\\text{MAE} = \\dfrac{' + c(sa - a[3], 3) + ' + ' + c(a[3], 3) + '}{4} = ' + c(maeV, 3), 'MAE ' + fmt(maeV, 3));
    tex(document.getElementById('outF2'), '\\text{RMSE} = \\sqrt{\\dfrac{' + c(sq - q[3], 3) + ' + ' + c(q[3], q[3] >= 100 ? 1 : 3) + '}{4}} = ' + c(rmseV, 3), 'RMSE ' + fmt(rmseV, 3));
  }
  R.addEventListener('input', update);
  document.querySelectorAll('#outLive [data-v]').forEach(function (b) { b.addEventListener('click', function () { R.value = b.getAttribute('data-v'); update(); }); });
  update();
})();
</script>


<p>
  MAE grew from 0.391 to 13.89, a factor of 35. RMSE grew from 0.442 to 27.13, a factor of 61. The fourth apartment gives 99.98 % of the sum of squares, and the ratio RMSE/MAE approaches its upper bound of 2: almost the whole miss falls on one object. This RMSE measures a single typo and says nothing about the model.
</p>

<ul>
  <li>RMSE fits when one large miss really is worse than several small ones with the same total. A bank that values an apartment as collateral will survive many misses of 200 thousand, while one miss of 5 million means a loan that is never repaid.</li>
  <li>MAE fits when every ruble of error costs the same, or when the data contain junk such as typos that should not decide the score.</li>
</ul>

<p>
  If RMSE jumps while MAE stays calm, look at the data: the cause is often a typo, not a bad model.
</p>


## Part 3. Which prediction is best for each metric

<p>
  Suppose the model does not look at the features and names the same number <span class="math-inline" data-tex="c"></span> for every apartment. Which <span class="math-inline" data-tex="c"></span> is better? The answer depends on the metric: the mean minimizes the sum of squares, the median minimizes the sum of absolute values.
</p>


<div class="dt-live" id="cLive">
  <div class="dt-live-head"><strong>Interactive: the best constant prediction for MSE and MAE</strong>
    <p>Move the constant c, one prediction for all four apartments. The curve shows the metric for every c, and the blue point marks its minimum.</p></div>
  <div class="thr-fig"><svg id="cLiveSvg" viewBox="0 0 600 330" role="img" aria-label="The metric of a constant prediction as a function of c"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="rm-modes"><button type="button" data-m="mse" aria-pressed="true">MSE</button><button type="button" data-m="mae" aria-pressed="false">MAE</button></div>
      <div class="dt-control"><label for="cLiveC"><span>constant c, million</span><output id="cLiveCv">3</output></label>
        <input id="cLiveC" type="range" min="0" max="8" step="0.05" value="3"></div>
      <div class="dt-presets"><button type="button" data-alt="0" aria-pressed="true">prices as they are</button><button type="button" data-alt="1" aria-pressed="false">apt 4 with an extra zero: 60</button></div>
    </div>
    <div class="dt-metrics" style="grid-column: span 2">
      <div class="dt-metric"><span id="cLiveName">—</span><strong id="cLiveVal">—</strong></div>
      <div class="dt-metric"><span>best c</span><strong id="cLiveBest">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>mean and median of the prices</span><strong id="cLiveMm">—</strong></div>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('cLiveSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var Y0 = [5, 5, 1, 6], ALT = [3, 60];
  var mode = 'mse', useAlt = false, tau = 0.9;
  var C = document.getElementById('cLiveC'), QR = document.getElementById('cLiveQ');
  var NAMES = {mse: 'MSE', mae: 'MAE', mape: 'MAPE', q: 'pinball loss'};
  function ys() { var y = Y0.slice(); if (useAlt) y[ALT[0]] = ALT[1]; return y; }
  function metric(y, c) {
    var s = 0;
    for (var i = 0; i < y.length; i++) {
      var e = y[i] - c;
      if (mode === 'mse') s += e * e;
      else if (mode === 'mae') s += Math.abs(e);
      else if (mode === 'mape') { if (y[i] === 0) return Infinity; s += Math.abs(e) / y[i]; }
      else s += Math.max(tau * e, (tau - 1) * e);
    }
    return s / y.length;
  }
  function fmtv(v) { return mode === 'mape' ? fmt(v * 100, 1) + ' %' : fmt(v, 3); }
  function update() {
    var y = ys(), top = Math.max(8, Math.ceil(Math.max.apply(null, y) + 2));
    C.max = top; var c = Math.min(+C.value, top);
    var sx = function (v) { return 50 + v * 520 / top; };
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 600, height: 330, fill: '#FFFFFF'}));
    svg.appendChild(el('line', {x1: sx(0), y1: 60, x2: sx(top), y2: 60, stroke: '#D8D4C8', 'stroke-width': 1.4}));
    var stepT = top <= 10 ? 1 : 10;
    for (var t = 0; t <= top; t += stepT) {
      svg.appendChild(el('text', {x: sx(t), y: 316, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, String(t)));
      svg.appendChild(el('line', {x1: sx(t), y1: 296, x2: sx(t), y2: 302, stroke: '#5E5850'}));
    }
    svg.appendChild(el('text', {x: sx(top), y: 30, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'apartment prices, million'));
    var vals = [], best = Infinity, K = Math.round(top * 100);
    for (var k = 0; k <= K; k++) { var v = metric(y, k * top / K); vals.push(v); if (v < best) best = v; }
    var finite = isFinite(best), lo = null, hi = null;
    if (finite) vals.forEach(function (v, k) { if (v <= best + 1e-9 * Math.max(1, best)) { if (lo === null) lo = k * top / K; hi = k * top / K; } });
    if (finite) {
      var vmax = Math.max.apply(null, vals), py = function (v) { return 296 - v / vmax * 190; };
      svg.appendChild(el('path', {d: vals.map(function (v, k) { return (k ? 'L' : 'M') + sx(k * top / K).toFixed(1) + ' ' + py(v).toFixed(1); }).join(' '), fill: 'none', stroke: '#C29E08', 'stroke-width': 3}));
      svg.appendChild(el('line', {x1: sx(lo), y1: py(best), x2: sx(hi), y2: py(best), stroke: '#2A5E9B', 'stroke-width': 5}));
      svg.appendChild(el('circle', {cx: sx((lo + hi) / 2), cy: py(best), r: 6, fill: '#2A5E9B', stroke: '#FFFFFF', 'stroke-width': 2}));
      svg.appendChild(el('line', {x1: sx(c), y1: py(metric(y, c)), x2: sx(c), y2: 296, stroke: '#C29E08', 'stroke-dasharray': '3 3'}));
      svg.appendChild(el('circle', {cx: sx(c), cy: py(metric(y, c)), r: 6, fill: '#8F7406', stroke: '#FFFFFF', 'stroke-width': 2}));
    } else {
      svg.appendChild(el('text', {x: 300, y: 190, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: '#9C0908'}, 'MAPE is undefined: one of the prices is zero'));
    }
    svg.appendChild(el('line', {x1: sx(c), y1: 40, x2: sx(c), y2: 80, stroke: '#C29E08', 'stroke-width': 3}));
    var seen = {};
    y.forEach(function (v, i) {
      var dy = (seen[v] = (seen[v] || 0) + 1) > 1 ? -18 : 0;
      svg.appendChild(el('circle', {cx: sx(v), cy: 60 + dy, r: 9, fill: '#3F3A33', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: sx(v), y: 64 + dy, 'text-anchor': 'middle', 'font-size': 10, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
    var srt = y.slice().sort(function (a, b) { return a - b; });
    var mean = y.reduce(function (s, v) { return s + v; }, 0) / y.length, med = (srt[1] + srt[2]) / 2;
    document.getElementById('cLiveCv').textContent = fmt(c, 2);
    document.getElementById('cLiveName').textContent = NAMES[mode] + ' at this c';
    document.getElementById('cLiveVal').textContent = finite ? fmtv(metric(y, c)) : '∞';
    document.getElementById('cLiveBest').textContent = !finite ? '—' : (hi - lo < 0.05 ? fmt((lo + hi) / 2, 2) : 'from ' + fmt(lo, 2) + ' to ' + fmt(hi, 2));
    document.getElementById('cLiveMm').textContent = 'mean ' + fmt(mean, 2) + ', median ' + fmt(med, 2);
    var qb = document.querySelector('#cLive [data-qbox]'); if (qb) qb.style.display = mode === 'q' ? '' : 'none';
  }
  C.addEventListener('input', update);
  if (QR) QR.addEventListener('input', function () { tau = +QR.value; document.getElementById('cLiveQv').textContent = fmt(tau, 2); update(); });
  document.querySelectorAll('#cLive [data-m]').forEach(function (b) {
    b.addEventListener('click', function () { mode = b.getAttribute('data-m');
      document.querySelectorAll('#cLive [data-m]').forEach(function (o) { o.setAttribute('aria-pressed', String(o === b)); }); update(); });
  });
  document.querySelectorAll('#cLive [data-alt]').forEach(function (b) {
    b.addEventListener('click', function () { useAlt = b.getAttribute('data-alt') === '1';
      document.querySelectorAll('#cLive [data-alt]').forEach(function (o) { o.setAttribute('aria-pressed', String(o === b)); }); update(); });
  });
  update();
})();
</script>


<p>
  MSE is smallest at <span class="math-inline" data-tex="c = 4.25"></span>, the mean price: MSE 3.6875, RMSE 1.92. MAE is smallest at <span class="math-inline" data-tex="c = 5"></span>, the median of the prices 1, 5, 5, 6: MAE 1.25. The mean is below the median because the cheap third apartment pulls it down. By absolute error the mean price does worse than the median, 1.625 against 1.25, but by squared error it does better.
</p>

<p>
  The “extra zero” button shows how this works with an outlier. The mean jumps from 4.25 to 17.75, a prediction that fits none of the apartments. The median stays at 5.
</p>

<p>
  The same holds for real models. A regression trained on squared error predicts the mean price of apartments with the given area and age, and a regression trained on absolute error predicts the median price. If you train on MSE but evaluate with MAE, the model aims at one thing and is scored on another. On symmetric data the difference is small; on data with outliers it is visible, as Part 9 shows.
</p>


## Part 4. The baseline model and R²

<p>
  An MAE of 0.391 million does not tell us by itself whether that is good or bad. We need a reference point. The simplest one is a model that does not look at the features at all.
</p>


<div class="stage" id="stageR2" tabindex="0">
  <div class="stage-figure">
<svg id="r2Svg" viewBox="0 0 960 440" role="img" aria-label="Sums of squares around the mean price and around the model’s lines"><style>#r2Svg { font-family: Helvetica, Arial, sans-serif; }</style>
<rect x="0" y="0" width="960" height="440" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/>
<g data-key="axes"><line x1="120" y1="340" x2="790" y2="340" stroke="#5E5850" stroke-width="1.2"/><line x1="120" y1="340" x2="120" y2="39" stroke="#5E5850" stroke-width="1.2"/><text x="112" y="344" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="112" y="301" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><line x1="120" y1="297" x2="790" y2="297" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="258" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="120" y1="254" x2="790" y2="254" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="215" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">3</text><line x1="120" y1="211" x2="790" y2="211" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="172" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="120" y1="168" x2="790" y2="168" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="129" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">5</text><line x1="120" y1="125" x2="790" y2="125" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="86" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="120" y1="82" x2="790" y2="82" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="43" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">7</text><line x1="120" y1="39" x2="790" y2="39" stroke="#F1EEE6" stroke-width="1"/><line x1="203.75" y1="340" x2="203.75" y2="345" stroke="#5E5850" stroke-width="1"/><text x="203.75" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><line x1="371.25" y1="340" x2="371.25" y2="345" stroke="#5E5850" stroke-width="1"/><text x="371.25" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="538.75" y1="340" x2="538.75" y2="345" stroke="#5E5850" stroke-width="1"/><text x="538.75" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><line x1="706.25" y1="340" x2="706.25" y2="345" stroke="#5E5850" stroke-width="1"/><text x="706.25" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="790" y="378" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">area, m²</text><text x="114" y="27" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">price, million</text></g>
<g data-key="sq_m" data-only="1"><rect x="371.25" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="409.5" y="146.12" font-size="13" fill="#111111" text-anchor="start" font-weight="700">0.562</text><rect x="538.75" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="577" y="146.12" font-size="13" fill="#111111" text-anchor="start" font-weight="700">0.562</text><rect x="203.75" y="157.25" width="139.75" height="139.75" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="273.62" y="232.12" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">10.56</text><rect x="706.25" y="82" width="75.25" height="75.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="743.88" y="124.62" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">3.06</text></g>
<g data-key="sq_t" data-only="1"><rect x="371.25" y="125" width="22.43" height="22.43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="399.68" y="141.22" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.272</text><rect x="538.75" y="96.96" width="28.04" height="28.04" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="572.79" y="115.98" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.425</text><rect x="203.75" y="291.39" width="5.61" height="5.61" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="215.36" y="299.2" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.017</text><rect x="706.25" y="82" width="11.22" height="11.22" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="723.47" y="92.61" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0.068</text></g>
<g data-key="sq_s" data-only="1"><rect x="371.25" y="125" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="420.25" y="151.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1.00</text><rect x="538.75" y="82" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="587.75" y="108.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1.00</text><rect x="203.75" y="297" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="252.75" y="323.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1.00</text><rect x="706.25" y="39" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="755.25" y="65.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1.00</text></g>
<g data-key="sq_o" data-only="1"><rect x="371.25" y="125" width="43" height="43" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="420.25" y="151.5" font-size="13" fill="#111111" text-anchor="start" font-weight="700">1.00</text><rect x="538.75" y="125" width="43" height="43" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="587.75" y="151.5" font-size="13" fill="#111111" text-anchor="start" font-weight="700">1.00</text><rect x="203.75" y="110.67" width="186.33" height="186.33" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="296.92" y="208.83" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">18.78</text><rect x="706.25" y="82" width="100.33" height="100.33" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="756.42" y="137.17" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">5.44</text></g>
<g data-key="sq_m0" data-only="1"><rect x="371.25" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><rect x="538.75" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><rect x="203.75" y="157.25" width="139.75" height="139.75" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><rect x="706.25" y="82" width="75.25" height="75.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/></g>
<g data-key="sq_t0" data-only="1"><rect x="371.25" y="125" width="22.43" height="22.43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><rect x="538.75" y="96.96" width="28.04" height="28.04" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><rect x="203.75" y="291.39" width="5.61" height="5.61" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><rect x="706.25" y="82" width="11.22" height="11.22" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/></g>
<g data-key="mline" data-only="1"><line x1="120" y1="157.25" x2="790" y2="157.25" stroke="#5E5850" stroke-width="2.4" stroke-dasharray="8 5"/><text x="798" y="162.25" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">mean 4.25</text></g>
<g data-key="l_t" data-only="1"><line x1="120" y1="223.15" x2="790" y2="21.24" stroke="#3576C0" stroke-width="3"/><text x="798" y="26.24" font-size="13" fill="#2A5E9B" text-anchor="start" font-weight="700">age 10 yrs</text><line x1="120" y1="269.89" x2="790" y2="67.98" stroke="#73B222" stroke-width="3"/><text x="798" y="72.98" font-size="13" fill="#5F9420" text-anchor="start" font-weight="700">age 20 yrs</text><line x1="120" y1="316.63" x2="790" y2="114.72" stroke="#8F7406" stroke-width="3"/><text x="798" y="119.72" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">age 30 yrs</text></g>
<g data-key="l_s" data-only="1"><line x1="120" y1="297" x2="664.38" y2="17.5" stroke="#3576C0" stroke-width="2.6" stroke-dasharray="8 5"/><text x="670.38" y="21.5" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">10 yrs</text><line x1="120" y1="340" x2="748.12" y2="17.5" stroke="#73B222" stroke-width="2.6" stroke-dasharray="8 5"/><text x="754.12" y="21.5" font-size="12" fill="#5F9420" text-anchor="start" font-weight="700">20 yrs</text><line x1="120" y1="383" x2="790" y2="39" stroke="#8F7406" stroke-width="2.6" stroke-dasharray="8 5"/><text x="798" y="44" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">age 30 yrs</text></g>
<g data-key="p_o" data-only="1"><line x1="351.25" y1="168" x2="391.25" y2="168" stroke="#5E5850" stroke-width="4"/><line x1="518.75" y1="168" x2="558.75" y2="168" stroke="#5E5850" stroke-width="4"/><line x1="183.75" y1="110.67" x2="223.75" y2="110.67" stroke="#5E5850" stroke-width="4"/><line x1="686.25" y1="182.33" x2="726.25" y2="182.33" stroke="#5E5850" stroke-width="4"/></g>
<g data-key="s_m" data-only="1"><line x1="371.25" y1="157.25" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="157.25" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="157.25" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="157.25" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="s_t" data-only="1"><line x1="371.25" y1="147.43" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="96.96" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="291.39" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="93.22" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="s_s" data-only="1"><line x1="371.25" y1="168" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="82" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="340" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="39" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="s_o" data-only="1"><line x1="371.25" y1="168" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="168" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="110.67" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="182.33" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="dots"><circle cx="371.2" cy="125.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="371.25" y="129.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="538.8" cy="125.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="538.75" y="129.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="203.8" cy="297.0" r="11" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.6"/><text x="203.75" y="301.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="706.2" cy="82.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.6"/><text x="706.25" y="86.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g>
<g data-key="f_sst" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{SST} = 0.75^2 + 0.75^2 + 3.25^2 + 1.75^2 = 14.75 \qquad \text{MSE of the constant} = 3.6875"></div></foreignObject></g>
<g data-key="f_sse" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{SSE} = \tfrac{144 + 225 + 9 + 36}{529} = \tfrac{18}{23} \approx 0.783"></div></foreignObject></g>
<g data-key="f_r2" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="R^2 = 1 - \dfrac{\text{SSE}}{\text{SST}} = 1 - \dfrac{0.783}{14.75} = 0.947"></div></foreignObject></g>
<g data-key="f_s" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="R^2_{\text{start}} = 1 - \dfrac{4}{14.75} = 0.729"></div></foreignObject></g>
<g data-key="f_o" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="R^2_{\text{mean of others}} = 1 - \dfrac{26.22}{14.75} = -0.778"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axes dots mline s_m sq_m f_sst" data-focus="sq_m f_sst">
      <div class="step-kicker">Step 1 · baseline</div>
      <h4>First, a model without features</h4>
      <p>The simplest model looks at neither area nor age and always answers with the mean price: a horizontal line at 4.25 million. The gray squares are built on the deviations from it, and their sum is SST (total sum of squares) <span class="math-inline" data-tex="= 14.75"></span>.</p>
<p>Almost three quarters of the sum comes from the third apartment: it costs 1 million, 3.25 below the mean. The MSE of this constant, <span class="math-inline" data-tex="3.6875"></span>, is the variance of the prices.</p>
    </div>
    <div class="step-panel" data-on="axes dots l_t s_t sq_t f_sse" data-focus="sq_t f_sse">
      <div class="step-kicker">Step 2 · regression</div>
      <h4>Squares of the regression residuals</h4>
      <p>The same squares for the lines of the trained regression; their sum is SSE <span class="math-inline" data-tex="= 18/23 \approx 0.783"></span>. Next to the gray ones they are barely visible.</p>
    </div>
    <div class="step-panel" data-on="axes dots mline sq_m0 l_t sq_t0 f_r2" data-focus="f_r2">
      <div class="step-kicker">Step 3 · R²</div>
      <h4>R²: what share of the spread the model removed</h4>
      <p>The regression left <span class="math-inline" data-tex="0.783 / 14.75 = 5.3\,\%"></span> of the total area of the squares, so it removed <span class="math-inline" data-tex="94.7\,\%"></span>. This is the coefficient of determination <span class="math-inline" data-tex="R^2"></span>.</p>
<p><span class="math-inline" data-tex="R^2"></span> does not depend on the units: millions and rubles give the same number. <span class="math-inline" data-tex="R^2 = 0"></span> means “no better than the mean price”, and <span class="math-inline" data-tex="R^2 = 1"></span> means the lines pass through all the points. <span class="math-inline" data-tex="R^2"></span> does not show how large the error is in rubles.</p>
    </div>
    <div class="step-panel" data-on="axes dots l_s s_s sq_s f_s" data-focus="l_s sq_s f_s">
      <div class="step-kicker">Step 4 · start</div>
      <h4>Lines with the starting weights</h4>
      <p>The dashed lines are the model with the starting weights <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span>, where gradient descent started in the shapes article. They are steeper than the trained ones, and every point is exactly 1 million away from its line: four unit squares, SSE <span class="math-inline" data-tex="= 4"></span>.</p>
<p><span class="math-inline" data-tex="R^2 = 0.729"></span>, the same number as in the shapes article: even these weights remove almost three quarters of the spread. After training <span class="math-inline" data-tex="R^2"></span> rose to 0.947.</p>
    </div>
    <div class="step-panel" data-on="axes dots mline p_o s_o sq_o f_o" data-focus="sq_o f_o">
      <div class="step-kicker">Step 5 · below zero</div>
      <h4>R² can be negative</h4>
      <p>The gray dashes are a “mean price model” that was not allowed to see the apartment: for each one it answers with the mean of the other three. For the third apartment it says <span class="math-inline" data-tex="(5 + 5 + 6)/3 = 5.33"></span>, although that one costs 1. The prediction shifts away from each apartment, and the squares come out larger than the gray ones in the first step: <span class="math-inline" data-tex="26.22"></span>.</p>
<p><span class="math-inline" data-tex="R^2 = -0.778"></span>. On new data a model can be worse than the mean of those data: the reference is a mean that the model cannot know. The same happens to the regression itself, see Part 5.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


<p>
  All the models in one table. The mean price of the other three and the starting weights are computed on the same apartments:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Model</th><th>MAE</th><th>RMSE</th><th><span class="math-inline" data-tex="R^2"></span></th></tr>
  <tr><td>mean price of the other three</td><td>2.167</td><td>2.560</td><td>−0.778</td></tr>
  <tr><td>starting weights <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span></td><td>1.000</td><td>1.000</td><td>0.729</td></tr>
  <tr><td>trained regression</td><td>0.391</td><td>0.442</td><td>0.947</td></tr>
</table></div>


<p>
  The formula for <span class="math-inline" data-tex="R^2"></span> can be rewritten through MSE: <span class="math-inline" data-tex="R^2 = 1 - \text{MSE} / \text{Var}(y)"></span>, where <span class="math-inline" data-tex="\text{Var}(y)"></span> is the spread of the true answers in the data we compute it on. There is a catch here: the same model with the same MSE gets a different <span class="math-inline" data-tex="R^2"></span> on different data. With an MSE of 0.196 and a price variance of 3.69 we get 0.947. If the prices in the sample were less spread out, with a variance of 0.5, the same MSE would give 0.61. So <span class="math-inline" data-tex="R^2"></span> values are compared only on the same data.
</p>

<p>
  In sklearn, <code>r2_score(y_true, y_pred)</code> is not symmetric: the true answers come first, then the prediction. If you swap them, the mean of the predictions becomes the reference, and the number will be different.
</p>


## Part 5. An honest check

<p>
  All the numbers above are computed on the same four apartments the regression used to fit its weights. Let’s check it honestly, as in the article on classification metrics: each apartment is predicted by a regression trained on the other three (leave-one-out).
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Plane through the other three (<span class="math-inline" data-tex="a"></span>: area, <span class="math-inline" data-tex="g"></span>: age)</th><th>Price</th><th>Prediction without it</th><th>Residual</th><th>Prediction when it was seen</th></tr>
  <tr><td>1</td><td><span class="math-inline" data-tex="1.5 \cdot a - 0.5 \cdot g + 1"></span></td><td>5</td><td>3.5</td><td>+1.5</td><td>4.478</td></tr>
  <tr><td>2</td><td><span class="math-inline" data-tex="1.2 \cdot a - 1.4 \cdot g + 4"></span></td><td>5</td><td>6.2</td><td>−1.2</td><td>5.652</td></tr>
  <tr class="hl"><td>3</td><td><span class="math-inline" data-tex="0 \cdot a + 1 \cdot g + 4"></span></td><td>1</td><td>7.0</td><td>−6.0</td><td>1.130</td></tr>
  <tr><td>4</td><td><span class="math-inline" data-tex="0 \cdot a - 2 \cdot g + 7"></span></td><td>6</td><td>3.0</td><td>+3.0</td><td>5.739</td></tr>
</table></div>


<p>
  The model has three parameters: two weights and an intercept. A plane passes through three points exactly, so each regression in the table is not off by a single ruble on its own three apartments. On the fourth one the error appears. Without the third apartment, the only one in an old building, all the remaining buildings are newer, and they suggest “the older the building, the more expensive”: <span class="math-inline" data-tex="+1"></span> million per ten years. For the third apartment this plane gives 7 million, while the price is 1.
</p>

<p>
  The honest metrics: MAE 2.925, RMSE 3.49, <span class="math-inline" data-tex="R^2 = -2.30"></span>. This is worse than the mean price of the other three (<span class="math-inline" data-tex="R^2 = -0.78"></span>). On the training data it was <span class="math-inline" data-tex="R^2 = 0.947"></span>. The difference shows how well the plane fitted these four points, not how it will predict a fifth.
</p>

<p>
  Four apartments are an extreme case, but there is always a gap between training and new data, and it is larger when there are fewer objects per parameter. Synthetic apartments built like ours, plus noise of 0.8 million; averages over 200 repetitions:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Apartments in training</th><th><span class="math-inline" data-tex="R^2"></span> on the same ones</th><th><span class="math-inline" data-tex="R^2"></span> on new ones</th><th>MAE on the same ones</th><th>MAE on new ones</th></tr>
  <tr><td>4</td><td>0.932</td><td>0.495</td><td>0.284</td><td>1.205</td></tr>
  <tr><td>10</td><td>0.907</td><td>0.844</td><td>0.527</td><td>0.754</td></tr>
  <tr><td>40</td><td>0.894</td><td>0.881</td><td>0.610</td><td>0.662</td></tr>
  <tr><td>400</td><td>0.890</td><td>0.889</td><td>0.635</td><td>0.641</td></tr>
</table></div>


<p>
  With 400 apartments the metrics on training and new data almost coincide; with four they differ by a factor of several. For linear regression people sometimes compute the adjusted <span class="math-inline" data-tex="R^2"></span>, which penalizes the number of features <span class="math-inline" data-tex="p"></span>: <span class="math-inline" data-tex="1 - (1 - R^2)\frac{n - 1}{n - p - 1}"></span>. Ours is <span class="math-inline" data-tex="1 - 0.053 \cdot 3/1 = 0.84"></span>. This is a correction, not a replacement for a check: the honest <span class="math-inline" data-tex="R^2"></span> here is negative.
</p>


## Part 6. Relative errors: MAPE and WAPE

<p>
  A miss of 1 million feels different for an apartment that costs 1 million and one that costs 6 million. A relative error divides the absolute residual by the true answer:
</p>

<div class="math-display" data-tex="\text{MAPE} = \frac{1}{n}\sum_i \frac{|y_i - \hat y_i|}{|y_i|}"></div>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Price</th><th><span class="math-inline" data-tex="|e|"></span>, trained</th><th><span class="math-inline" data-tex="|e| / y"></span></th><th><span class="math-inline" data-tex="|e|"></span>, starting</th><th><span class="math-inline" data-tex="|e| / y"></span></th></tr>
  <tr><td>1</td><td>5</td><td>0.522</td><td>10.4 %</td><td>1</td><td>20.0 %</td></tr>
  <tr><td>2</td><td>5</td><td>0.652</td><td>13.0 %</td><td>1</td><td>20.0 %</td></tr>
  <tr class="hl"><td>3</td><td>1</td><td>0.130</td><td>13.0 %</td><td>1</td><td>100.0 %</td></tr>
  <tr><td>4</td><td>6</td><td>0.261</td><td>4.3 %</td><td>1</td><td>16.7 %</td></tr>
  <tr><td><b>MAPE</b></td><td></td><td></td><td><b>10.2 %</b></td><td></td><td><b>39.2 %</b></td></tr>
  <tr><td><b>WAPE</b></td><td>17</td><td>1.565</td><td><b>9.2 %</b></td><td>4</td><td><b>23.5 %</b></td></tr>
</table></div>


<p>
  The trained regression has a MAPE of 10.2 %. With the starting weights every miss is 1 million, but MAPE is 39.2 %: the third apartment, which costs 1 million and got a prediction of 0, gives 100 %, the others 17–20 % each. MAPE has three well-known problems.
</p>

<ul>
  <li><b>Zeros in the answers.</b> If a price is missing and recorded as 0, MAPE becomes infinite. In this case <code>mean_absolute_percentage_error</code> in sklearn divides by a very small number and returns a huge value.</li>
  <li><b>The weight of cheap objects.</b> MAPE treats an apartment that costs 1 million as six times more important than one that costs 6 million. The best constant prediction for our prices by MAPE is 1 million, the price of the cheapest apartment: the other three misses cost less in percent than a miss on that one. You can see this in the interactive in Part 7.</li>
  <li><b>Asymmetry.</b> An underestimate cannot cost more than 100 % (a prediction of 0), while an overestimate has no limit. So a model trained on MAPE predicts too low.</li>
</ul>

<p>
  WAPE (weighted absolute percentage error) divides the sum of absolute errors by the sum of the answers: <span class="math-inline" data-tex="\text{WAPE} = \sum |e_i| / \sum |y_i| = 1.565 / 17 = 9.2\,\%"></span>. This is MAE divided by the mean price. It can be computed when some answers are zero, and the contribution of each apartment is proportional to its miss in rubles. WAPE is usually chosen when a report needs a percentage: by how many percent the estimate is off in total.
</p>


## Part 7. When underestimates and overestimates cost differently

<p>
  MAE and RMSE penalize misses up and down equally. Sometimes one side costs more. A bank values an apartment as collateral: if the estimate is above the true price, selling the collateral will not return the money; if it is below, the client gets a smaller loan. Here an overestimate is much more expensive.
</p>

<p>
  The quantile loss (pinball loss) with a parameter <span class="math-inline" data-tex="\tau"></span> between 0 and 1 is made for this:
</p>

<div class="math-display" data-tex="L_\tau(e) = \begin{cases} \tau \cdot e, &amp; e \ge 0 \ \text{(underestimate)} \\ (\tau - 1) \cdot e, &amp; e &lt; 0 \ \text{(overestimate)} \end{cases}"></div>

<p>
  With <span class="math-inline" data-tex="\tau = 0.1"></span> a million of overestimate costs <span class="math-inline" data-tex="0.9"></span>, and a million of underestimate costs <span class="math-inline" data-tex="0.1"></span>, nine times less. The best constant becomes the 10th percentile of the prices: for our four apartments that is 1 million. With <span class="math-inline" data-tex="\tau = 0.75"></span> it is any number from 5 to 6, with <span class="math-inline" data-tex="\tau = 0.9"></span> it is 6. With <span class="math-inline" data-tex="\tau = 0.5"></span> the loss is half the absolute error, and we get the median.
</p>

<p>
  A model trained on the quantile loss does not predict the mean price. It predicts the price below which a share <span class="math-inline" data-tex="\tau"></span> of similar apartments falls. Two such models, with <span class="math-inline" data-tex="\tau = 0.1"></span> and <span class="math-inline" data-tex="\tau = 0.9"></span>, give an interval that contains 80 % of the prices. In sklearn these are <code>QuantileRegressor</code> and <code>GradientBoostingRegressor</code> with the parameters <code>loss="quantile"</code> and <code>alpha=0.9</code>, and such models are evaluated with the <code>mean_pinball_loss</code> function.
</p>


<div class="dt-live" id="qLive">
  <div class="dt-live-head"><strong>Interactive: MAPE and the pinball loss move the best prediction</strong>
    <p>Move the constant c, one prediction for all four apartments. The curve shows the metric for every c, and the blue point marks its minimum.</p></div>
  <div class="thr-fig"><svg id="qLiveSvg" viewBox="0 0 600 330" role="img" aria-label="The metric of a constant prediction as a function of c"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="rm-modes"><button type="button" data-m="mae" aria-pressed="false">MAE</button><button type="button" data-m="mape" aria-pressed="true">MAPE</button><button type="button" data-m="q" aria-pressed="false">pinball</button></div>
      <div class="dt-control" data-qbox><label for="qLiveQ"><span>quantile τ</span><output id="qLiveQv">0.90</output></label>
        <input id="qLiveQ" type="range" min="0.05" max="0.95" step="0.05" value="0.9"></div>
      <div class="dt-control"><label for="qLiveC"><span>constant c, million</span><output id="qLiveCv">3</output></label>
        <input id="qLiveC" type="range" min="0" max="8" step="0.05" value="3"></div>
      <div class="dt-presets"><button type="button" data-alt="0" aria-pressed="true">prices as they are</button><button type="button" data-alt="1" aria-pressed="false">apt 3 price missing: 0</button></div>
    </div>
    <div class="dt-metrics" style="grid-column: span 2">
      <div class="dt-metric"><span id="qLiveName">—</span><strong id="qLiveVal">—</strong></div>
      <div class="dt-metric"><span>best c</span><strong id="qLiveBest">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>mean and median of the prices</span><strong id="qLiveMm">—</strong></div>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('qLiveSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var Y0 = [5, 5, 1, 6], ALT = [2, 0];
  var mode = 'mape', useAlt = false, tau = 0.9;
  var C = document.getElementById('qLiveC'), QR = document.getElementById('qLiveQ');
  var NAMES = {mse: 'MSE', mae: 'MAE', mape: 'MAPE', q: 'pinball loss'};
  function ys() { var y = Y0.slice(); if (useAlt) y[ALT[0]] = ALT[1]; return y; }
  function metric(y, c) {
    var s = 0;
    for (var i = 0; i < y.length; i++) {
      var e = y[i] - c;
      if (mode === 'mse') s += e * e;
      else if (mode === 'mae') s += Math.abs(e);
      else if (mode === 'mape') { if (y[i] === 0) return Infinity; s += Math.abs(e) / y[i]; }
      else s += Math.max(tau * e, (tau - 1) * e);
    }
    return s / y.length;
  }
  function fmtv(v) { return mode === 'mape' ? fmt(v * 100, 1) + ' %' : fmt(v, 3); }
  function update() {
    var y = ys(), top = Math.max(8, Math.ceil(Math.max.apply(null, y) + 2));
    C.max = top; var c = Math.min(+C.value, top);
    var sx = function (v) { return 50 + v * 520 / top; };
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 600, height: 330, fill: '#FFFFFF'}));
    svg.appendChild(el('line', {x1: sx(0), y1: 60, x2: sx(top), y2: 60, stroke: '#D8D4C8', 'stroke-width': 1.4}));
    var stepT = top <= 10 ? 1 : 10;
    for (var t = 0; t <= top; t += stepT) {
      svg.appendChild(el('text', {x: sx(t), y: 316, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, String(t)));
      svg.appendChild(el('line', {x1: sx(t), y1: 296, x2: sx(t), y2: 302, stroke: '#5E5850'}));
    }
    svg.appendChild(el('text', {x: sx(top), y: 30, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'apartment prices, million'));
    var vals = [], best = Infinity, K = Math.round(top * 100);
    for (var k = 0; k <= K; k++) { var v = metric(y, k * top / K); vals.push(v); if (v < best) best = v; }
    var finite = isFinite(best), lo = null, hi = null;
    if (finite) vals.forEach(function (v, k) { if (v <= best + 1e-9 * Math.max(1, best)) { if (lo === null) lo = k * top / K; hi = k * top / K; } });
    if (finite) {
      var vmax = Math.max.apply(null, vals), py = function (v) { return 296 - v / vmax * 190; };
      svg.appendChild(el('path', {d: vals.map(function (v, k) { return (k ? 'L' : 'M') + sx(k * top / K).toFixed(1) + ' ' + py(v).toFixed(1); }).join(' '), fill: 'none', stroke: '#C29E08', 'stroke-width': 3}));
      svg.appendChild(el('line', {x1: sx(lo), y1: py(best), x2: sx(hi), y2: py(best), stroke: '#2A5E9B', 'stroke-width': 5}));
      svg.appendChild(el('circle', {cx: sx((lo + hi) / 2), cy: py(best), r: 6, fill: '#2A5E9B', stroke: '#FFFFFF', 'stroke-width': 2}));
      svg.appendChild(el('line', {x1: sx(c), y1: py(metric(y, c)), x2: sx(c), y2: 296, stroke: '#C29E08', 'stroke-dasharray': '3 3'}));
      svg.appendChild(el('circle', {cx: sx(c), cy: py(metric(y, c)), r: 6, fill: '#8F7406', stroke: '#FFFFFF', 'stroke-width': 2}));
    } else {
      svg.appendChild(el('text', {x: 300, y: 190, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: '#9C0908'}, 'MAPE is undefined: one of the prices is zero'));
    }
    svg.appendChild(el('line', {x1: sx(c), y1: 40, x2: sx(c), y2: 80, stroke: '#C29E08', 'stroke-width': 3}));
    var seen = {};
    y.forEach(function (v, i) {
      var dy = (seen[v] = (seen[v] || 0) + 1) > 1 ? -18 : 0;
      svg.appendChild(el('circle', {cx: sx(v), cy: 60 + dy, r: 9, fill: '#3F3A33', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: sx(v), y: 64 + dy, 'text-anchor': 'middle', 'font-size': 10, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
    var srt = y.slice().sort(function (a, b) { return a - b; });
    var mean = y.reduce(function (s, v) { return s + v; }, 0) / y.length, med = (srt[1] + srt[2]) / 2;
    document.getElementById('qLiveCv').textContent = fmt(c, 2);
    document.getElementById('qLiveName').textContent = NAMES[mode] + ' at this c';
    document.getElementById('qLiveVal').textContent = finite ? fmtv(metric(y, c)) : '∞';
    document.getElementById('qLiveBest').textContent = !finite ? '—' : (hi - lo < 0.05 ? fmt((lo + hi) / 2, 2) : 'from ' + fmt(lo, 2) + ' to ' + fmt(hi, 2));
    document.getElementById('qLiveMm').textContent = 'mean ' + fmt(mean, 2) + ', median ' + fmt(med, 2);
    var qb = document.querySelector('#qLive [data-qbox]'); if (qb) qb.style.display = mode === 'q' ? '' : 'none';
  }
  C.addEventListener('input', update);
  if (QR) QR.addEventListener('input', function () { tau = +QR.value; document.getElementById('qLiveQv').textContent = fmt(tau, 2); update(); });
  document.querySelectorAll('#qLive [data-m]').forEach(function (b) {
    b.addEventListener('click', function () { mode = b.getAttribute('data-m');
      document.querySelectorAll('#qLive [data-m]').forEach(function (o) { o.setAttribute('aria-pressed', String(o === b)); }); update(); });
  });
  document.querySelectorAll('#qLive [data-alt]').forEach(function (b) {
    b.addEventListener('click', function () { useAlt = b.getAttribute('data-alt') === '1';
      document.querySelectorAll('#qLive [data-alt]').forEach(function (o) { o.setAttribute('aria-pressed', String(o === b)); }); update(); });
  });
  update();
})();
</script>


<p>
  In MAPE mode the best constant is 1 million, the price of the cheapest apartment. The “price missing” button sets the third apartment to 0: MAPE no longer exists, while MAE and the pinball loss are computed as usual.
</p>


## Part 8. Residual plots

<p>
  A single number does not show where the model is wrong. Take synthetic apartments from 20 to 100 m². Their price does not depend on area along a straight line: small studios and large apartments cost more than a line would predict. The noise is 0.8 million, so no model can get an RMSE much below 0.8. Both regressions are trained on 300 apartments and tested on 20 000.
</p>


<div class="cm-fig"><svg viewBox="0 0 760 330" role="img" aria-label="Residuals of linear regression as a function of area"><rect x="0" y="0" width="760" height="330" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/><rect x="70" y="50" width="300" height="200" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="70" y="36" font-size="14" fill="#111111" text-anchor="start" font-weight="700">area and age</text><text x="370" y="36" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">MAE 1.18, R² 0.71</text><line x1="70" y1="150" x2="370" y2="150" stroke="#5E5850" stroke-width="1.2"/><circle cx="193.0" cy="189.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="125.1" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="209.9" cy="147.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="281.1" cy="146.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="263.5" cy="144.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="108.2" cy="75.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="359.9" cy="91.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="285.6" cy="207.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="247.4" cy="201.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="344.1" cy="102.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="344.5" cy="102.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="159.2" cy="174.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="165.6" cy="183.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="313.4" cy="122.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="297.2" cy="147.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="119.5" cy="128.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="350.9" cy="85.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="255.6" cy="157.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="171.6" cy="180.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="161.9" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="321.6" cy="160.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="119.1" cy="101.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="224.9" cy="177.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="157.4" cy="156.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="325.0" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="289.0" cy="175.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="184.8" cy="162.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="114.6" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="125.1" cy="133.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="344.5" cy="85.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="331.0" cy="110.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="219.6" cy="168.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="148.4" cy="168.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="116.9" cy="124.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="276.6" cy="185.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="199.8" cy="183.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="157.0" cy="194.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="256.8" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="287.5" cy="196.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="305.5" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="255.6" cy="149.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="320.1" cy="105.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="201.2" cy="179.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="302.9" cy="137.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="309.6" cy="131.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="286.8" cy="129.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="175.0" cy="170.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="200.5" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="132.6" cy="152.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="148.8" cy="135.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="170.9" cy="182.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="310.8" cy="97.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="332.9" cy="110.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="101.9" cy="96.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="249.6" cy="169.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="365.9" cy="67.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="254.5" cy="158.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="301.4" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="359.5" cy="101.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="124.4" cy="101.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="144.2" cy="164.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="212.9" cy="164.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="117.6" cy="133.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="252.6" cy="195.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="201.6" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="328.4" cy="113.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="240.2" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="172.0" cy="142.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="106.8" cy="130.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="303.6" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="167.1" cy="153.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="193.8" cy="172.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="205.4" cy="186.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="334.0" cy="126.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="107.5" cy="120.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="184.8" cy="189.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="279.2" cy="171.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="240.2" cy="180.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="109.4" cy="127.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="224.1" cy="183.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="266.9" cy="153.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="166.0" cy="182.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="338.1" cy="134.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="137.1" cy="160.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="304.0" cy="170.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="247.4" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="85.0" cy="95.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="214.8" cy="166.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="140.9" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="157.0" cy="197.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="92.9" cy="103.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="251.9" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="115.4" cy="187.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="196.4" cy="165.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="115.8" cy="153.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="188.1" cy="183.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="209.5" cy="206.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="159.2" cy="139.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="83.1" cy="99.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="155.5" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="219.6" cy="179.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="146.5" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="238.4" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="87.6" cy="63.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="266.1" cy="200.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="221.5" cy="144.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="276.6" cy="138.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="280.4" cy="185.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="101.5" cy="124.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="348.6" cy="141.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="126.2" cy="146.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="286.4" cy="136.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="82.0" cy="88.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="95.5" cy="112.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="239.9" cy="179.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="249.6" cy="186.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="202.8" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="302.5" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="151.0" cy="172.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="94.8" cy="107.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="311.1" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="178.8" cy="123.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="285.6" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="129.2" cy="144.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="350.9" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="325.0" cy="106.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="175.4" cy="187.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="221.1" cy="188.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="289.4" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="348.2" cy="79.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="184.4" cy="162.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="161.5" cy="168.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="297.6" cy="147.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="191.5" cy="178.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="332.9" cy="119.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="234.2" cy="189.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="201.2" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="216.6" cy="169.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="113.5" cy="138.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="244.8" cy="193.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="340.8" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="303.2" cy="158.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="225.2" cy="186.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="208.4" cy="180.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="221.5" cy="161.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="251.1" cy="192.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="237.6" cy="187.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="143.9" cy="146.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="263.5" cy="183.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="218.1" cy="177.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="131.5" cy="150.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="353.9" cy="91.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="173.9" cy="195.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="330.6" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="191.5" cy="150.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="239.5" cy="177.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="156.2" cy="176.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="270.6" cy="159.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="320.9" cy="137.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="282.2" cy="157.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="307.8" cy="147.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="361.4" cy="84.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="114.2" cy="174.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="141.6" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="108.6" cy="74.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="321.2" cy="171.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="120.6" cy="108.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="170.1" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="316.8" cy="111.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="161.5" cy="181.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="336.6" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="99.2" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="205.4" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="286.4" cy="170.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="112.4" cy="97.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="95.5" cy="117.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="102.6" cy="69.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="294.6" cy="165.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="163.4" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="199.8" cy="137.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="338.9" cy="102.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="130.4" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="84.2" cy="77.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="276.2" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="272.1" cy="170.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="354.6" cy="131.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="352.4" cy="97.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="367.0" cy="79.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="73.0" cy="59.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="107.1" cy="114.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="176.5" cy="179.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="84.2" cy="109.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="76.8" cy="94.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="149.5" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="122.5" cy="122.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="302.1" cy="180.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="316.4" cy="94.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="355.4" cy="92.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="174.6" cy="164.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="255.3" cy="202.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="88.4" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="254.5" cy="189.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="110.5" cy="97.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="262.4" cy="172.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="294.6" cy="127.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="335.5" cy="129.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="243.2" cy="169.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="190.0" cy="171.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="180.6" cy="170.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="113.5" cy="134.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="102.2" cy="76.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="97.8" cy="126.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="105.6" cy="113.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="320.9" cy="112.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="289.4" cy="173.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="140.1" cy="127.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="213.2" cy="149.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="93.6" cy="116.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="250.8" cy="187.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="240.6" cy="170.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="301.0" cy="156.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="259.0" cy="185.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="348.6" cy="85.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="313.8" cy="134.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="88.0" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="122.1" cy="116.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="127.8" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="283.4" cy="191.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="334.0" cy="134.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="181.0" cy="191.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="71.1" cy="90.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="106.8" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="160.8" cy="173.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="204.6" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="331.4" cy="129.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="166.8" cy="160.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="354.2" cy="84.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="89.1" cy="87.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="70.4" cy="78.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="82.8" cy="90.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="237.6" cy="194.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="254.5" cy="146.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="242.5" cy="183.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="131.1" cy="131.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="190.8" cy="166.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="96.6" cy="89.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="74.1" cy="109.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="273.2" cy="151.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="238.8" cy="174.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="227.1" cy="185.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="284.1" cy="173.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="263.5" cy="155.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="102.6" cy="108.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="135.6" cy="131.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="159.6" cy="173.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="290.9" cy="182.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="118.8" cy="146.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="301.8" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="158.9" cy="159.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><path d="M79.4 91.1 L98.1 111.4 L116.9 131.8 L135.6 146.1 L154.4 160.4 L173.1 169.0 L191.9 175.3 L210.6 178.6 L229.4 179.3 L248.1 175.9 L266.9 169.0 L285.6 160.4 L304.4 146.7 L323.1 130.6 L341.9 113.2 L360.6 90.9" fill="none" stroke="#3576C0" stroke-width="3.2"/><text x="64" y="254" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−4</text><text x="64" y="204" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−2</text><text x="64" y="154" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="64" y="104" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">2</text><text x="64" y="54" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">4</text><text x="70" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><text x="145" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="220" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">60</text><text x="295" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">80</text><text x="370" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><text x="220" y="286" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">area, m²</text><rect x="440" y="50" width="300" height="200" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="440" y="36" font-size="14" fill="#111111" text-anchor="start" font-weight="700">plus area²</text><text x="740" y="36" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">MAE 0.64, R² 0.91</text><line x1="440" y1="150" x2="740" y2="150" stroke="#5E5850" stroke-width="1.2"/><circle cx="563.0" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="495.1" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="579.9" cy="120.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="651.1" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="633.5" cy="125.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="478.2" cy="99.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="729.9" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="655.6" cy="197.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="617.4" cy="177.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="714.1" cy="138.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="714.5" cy="138.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="529.2" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="535.6" cy="168.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="683.4" cy="131.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="667.2" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="489.5" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="720.9" cy="128.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="625.6" cy="134.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="541.6" cy="162.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="531.9" cy="130.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="691.6" cy="175.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="489.1" cy="116.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="594.9" cy="150.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="527.4" cy="146.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="695.0" cy="166.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="659.0" cy="167.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="554.8" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="484.6" cy="177.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="495.1" cy="143.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="714.5" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="701.0" cy="133.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="589.6" cy="141.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="518.4" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="486.9" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="646.6" cy="170.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="569.8" cy="158.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="527.0" cy="183.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="626.8" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="657.5" cy="187.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="675.5" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="625.6" cy="127.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="690.1" cy="119.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="571.2" cy="153.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="672.9" cy="138.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="679.6" cy="136.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="656.8" cy="120.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="545.0" cy="151.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="570.5" cy="118.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="502.6" cy="156.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="518.8" cy="130.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="540.9" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="680.8" cy="104.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="702.9" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="471.9" cy="126.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="619.6" cy="146.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="735.9" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="624.5" cy="136.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="671.4" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="729.5" cy="153.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="494.4" cy="111.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="514.2" cy="160.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="582.9" cy="137.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="487.6" cy="148.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="622.6" cy="172.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="571.6" cy="139.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="698.4" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="610.2" cy="140.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="542.0" cy="125.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="476.8" cy="155.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="673.6" cy="149.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="537.1" cy="137.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="563.8" cy="148.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="575.4" cy="161.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="704.0" cy="152.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="477.5" cy="145.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="554.8" cy="168.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="649.2" cy="158.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="610.2" cy="154.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="479.4" cy="150.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="594.1" cy="156.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="636.9" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="536.0" cy="166.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="708.1" cy="164.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="507.1" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="674.0" cy="171.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="617.4" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="455.0" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="584.8" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="510.9" cy="141.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="527.0" cy="186.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="462.9" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="621.9" cy="120.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="485.4" cy="204.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="566.4" cy="140.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="485.8" cy="170.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="558.1" cy="160.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="579.5" cy="180.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="529.2" cy="128.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="453.1" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="525.5" cy="125.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="589.6" cy="152.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="516.5" cy="139.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="608.4" cy="140.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="457.6" cy="107.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="636.1" cy="182.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="591.5" cy="116.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="646.6" cy="124.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="650.4" cy="173.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="471.5" cy="155.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="718.6" cy="181.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="496.2" cy="154.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="656.4" cy="127.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="452.0" cy="138.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="465.5" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="609.9" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="619.6" cy="162.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="572.8" cy="143.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="672.5" cy="165.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="521.0" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="464.8" cy="144.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="681.1" cy="132.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="548.8" cy="103.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="655.6" cy="134.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="499.2" cy="151.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="720.9" cy="167.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="695.0" cy="124.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="545.4" cy="167.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="591.1" cy="161.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="659.4" cy="171.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="718.2" cy="119.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="554.4" cy="140.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="531.5" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="667.6" cy="144.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="561.5" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="702.9" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="604.2" cy="162.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="571.2" cy="117.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="586.6" cy="141.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="483.5" cy="158.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="614.8" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="710.8" cy="187.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="673.2" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="595.2" cy="159.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="578.4" cy="153.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="591.5" cy="133.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="621.1" cy="170.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="607.6" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="513.9" cy="143.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="633.5" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="588.1" cy="149.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="501.5" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="723.9" cy="137.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="543.9" cy="176.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="700.6" cy="157.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="561.5" cy="126.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="609.5" cy="151.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="526.2" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="640.6" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="690.9" cy="151.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="652.2" cy="146.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="677.8" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="731.4" cy="138.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="484.2" cy="193.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="511.6" cy="175.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="478.6" cy="97.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="691.2" cy="187.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="490.6" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="540.1" cy="126.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="686.8" cy="122.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="531.5" cy="168.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="706.6" cy="149.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="469.2" cy="153.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="575.4" cy="152.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="656.4" cy="161.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="482.4" cy="118.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="465.5" cy="152.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="472.6" cy="98.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="664.6" cy="162.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="533.4" cy="129.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="569.8" cy="112.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="708.9" cy="132.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="500.4" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="454.2" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="646.2" cy="155.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="642.1" cy="154.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="724.6" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="722.4" cy="141.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="737.0" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="443.0" cy="121.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="477.1" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="546.5" cy="160.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="454.2" cy="157.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="738.5" cy="103.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="446.8" cy="150.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="519.5" cy="132.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="492.5" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="672.1" cy="180.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="686.4" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="725.4" cy="140.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="544.6" cy="146.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="625.2" cy="180.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="458.4" cy="149.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="624.5" cy="166.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="480.5" cy="119.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="632.4" cy="152.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="664.6" cy="122.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="705.5" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="613.2" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="560.0" cy="148.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="550.6" cy="150.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="483.5" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="472.2" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="467.8" cy="159.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="475.6" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="690.9" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="659.4" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="510.1" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="583.2" cy="122.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="463.6" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="620.8" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="610.6" cy="145.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="671.0" cy="156.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="629.0" cy="164.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="718.6" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="683.8" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="458.0" cy="165.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="492.1" cy="128.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="497.8" cy="134.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="653.4" cy="181.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="704.0" cy="160.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="551.0" cy="169.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="441.1" cy="153.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="476.8" cy="130.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="530.8" cy="160.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="574.6" cy="137.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="701.4" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="536.8" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="724.2" cy="130.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="459.1" cy="130.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="440.4" cy="142.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="452.8" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="607.6" cy="169.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="624.5" cy="123.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="612.5" cy="157.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="501.1" cy="135.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="560.8" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="466.6" cy="124.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="444.1" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="643.2" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="608.8" cy="148.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="597.1" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="654.1" cy="162.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="633.5" cy="136.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="472.6" cy="137.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="505.6" cy="133.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="529.6" cy="161.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="660.9" cy="176.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="488.8" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="671.8" cy="167.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="528.9" cy="147.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><path d="M449.4 144.9 L468.1 145.1 L486.9 148.3 L505.6 148.4 L524.4 151.1 L543.1 151.1 L561.9 151.7 L580.6 152.1 L599.4 152.7 L618.1 152.2 L636.9 150.9 L655.6 150.8 L674.4 148.7 L693.1 146.8 L711.9 146.6 L730.6 144.2" fill="none" stroke="#C29E08" stroke-width="3.2"/><text x="434" y="254" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−4</text><text x="434" y="204" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−2</text><text x="434" y="154" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="434" y="104" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">2</text><text x="434" y="54" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">4</text><text x="440" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><text x="515" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="590" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">60</text><text x="665" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">80</text><text x="740" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><text x="590" y="286" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">area, m²</text><text x="22" y="150" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 22 150)">residual, million</text><text x="380" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">Gray points: single apartments. Line: the mean residual at a given area.</text></svg></div>


<p>
  An ordinary regression on area and age gives <span class="math-inline" data-tex="R^2 = 0.705"></span>, which does not look like a failure. The plot of residuals against area shows what this number misses. The mean residual follows an arc: for studios it is about <span class="math-inline" data-tex="+2.4"></span> million (the model underestimates them), around 60 m² about <span class="math-inline" data-tex="-1.2"></span> (it overestimates), and for large apartments <span class="math-inline" data-tex="+2.4"></span> again. A straight line cannot bend, so it misses systematically.
</p>

<p>
  If we add the feature “area squared”, the regression stays linear in its weights but can now describe the arc. The mean residual settles near zero, MAE falls from 1.18 to 0.64, <span class="math-inline" data-tex="R^2"></span> rises to 0.91, and an RMSE of 0.805 is down at the noise level.
</p>

<p>
  In a model without systematic errors the mean residual stays near zero for any value of a feature. If you see a pattern, it can be added to the model. The same plot is worth making against the prediction (residual versus <span class="math-inline" data-tex="\hat y"></span>): if the spread grows with the prediction, expensive apartments are estimated less accurately, and a single RMSE over the whole sample mixes accurate and inaccurate regions.
</p>


## Part 9. Outliers: the metric and the loss function

<p>
  Back to the typo from Part 2, but now it is in the training data. In the synthetic listings about 5 % of the prices are recorded with an extra zero. We train three linear regressions on 400 apartments; they differ only in what they minimize: the squared error, the absolute error or Huber (square for small residuals, absolute value for large ones). The test is on 20 000 apartments, 4.8 % of them with a typo. The true weights are 0.9 per 10 m² and <span class="math-inline" data-tex="-0.7"></span> per 10 years.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>What the model minimizes</th><th>Area and age weights</th><th>MAE, all</th><th>RMSE, all</th><th>MAE, no typos</th><th>RMSE, no typos</th></tr>
  <tr><td>square (ordinary linear regression)</td><td>1.88; −0.97</td><td>4.70</td><td>9.84</td><td>3.06</td><td>3.72</td></tr>
  <tr><td>Huber</td><td>0.94; −0.59</td><td>2.54</td><td>9.89</td><td>0.65</td><td>0.82</td></tr>
  <tr><td>absolute value (median regression)</td><td>0.93; −0.56</td><td>2.54</td><td>9.90</td><td>0.65</td><td>0.82</td></tr>
</table></div>


<p>
  The ordinary regression adapts to the typos: its area weight grew to 1.88, twice the true one. On apartments with correct prices it is off by 3.06 million on average, while Huber and median regression are off by 0.65, almost at the noise level.
</p>

<p>
  But by RMSE on all apartments the ordinary regression is formally the best: 9.84 against 9.89 and 9.90. On dirty data RMSE mostly measures the typos, and their squares were fitted by exactly the model that minimized squares. By MAE on all apartments the median regression wins. Each model wins on the metric it minimized.
</p>

<p>
  Two conclusions follow. It is better to train a model on the same loss it will later be evaluated with. And before choosing a metric you need to decide what to do with the junk: clean the data, use a robust loss or compute the metrics separately on clean objects.
</p>


## Part 10. How to choose a metric


<div class="dt-table"><table class="shape-table">
  <tr><th>Situation</th><th>What to look at</th></tr>
  <tr><td>every ruble of error costs the same, and you need a clear answer to “how far off on average”</td><td>MAE</td></tr>
  <tr><td>a large miss is much worse than several small ones: valuing collateral, planning a budget</td><td>RMSE</td></tr>
  <tr><td>the data contain typos and outliers that should not decide the score</td><td>MAE; Huber or absolute error for training</td></tr>
  <tr><td>you need to compare problems with different units or explain the share of the spread</td><td><span class="math-inline" data-tex="R^2"></span> next to MAE or RMSE</td></tr>
  <tr><td>the answers are of the same scale and have no zeros, and the relative error matters</td><td>MAPE, otherwise WAPE</td></tr>
  <tr><td>underestimates and overestimates cost differently, or you need an interval</td><td>pinball loss</td></tr>
  <tr><td>the worst case matters</td><td>maximum error</td></tr>
</table></div>


<p>
  The general rules are the same as for classification: compute metrics on data the model has not seen, and report the value of a simple model next to them. For regression the simple model is a constant: the mean price for RMSE and <span class="math-inline" data-tex="R^2"></span>, the median for MAE.
</p>


## Part 11. Code: the metrics from scratch and in sklearn

### The metrics in plain Python


```python
from math import sqrt

# four apartments: area (tens of m²), building age (tens of years), price (million)
X = [[2, 1], [3, 1], [1, 3], [4, 2]]
y = [5, 5, 1, 6]
w, b = [27 / 23, -25 / 23], 74 / 23                    # weights from the normal equations
pred = [w[0] * a + w[1] * g + b for a, g in X]
e = [t - p for t, p in zip(y, pred)]                    # residuals y - ŷ
n = len(y)


def mae(e):
    return sum(abs(v) for v in e) / len(e)


def mse(e):
    return sum(v * v for v in e) / len(e)


def r2(y, e):
    mean = sum(y) / len(y)
    sst = sum((t - mean) ** 2 for t in y)               # spread of the prices around the mean
    return 1 - sum(v * v for v in e) / sst


def mape(y, e):
    return sum(abs(v) / t for v, t in zip(e, y)) / len(y)   # fails if there is a zero price


def wape(y, e):
    return sum(abs(v) for v in e) / sum(abs(t) for t in y)


print('residuals × 23:', [round(v * 23) for v in e])
print('bias', round(sum(e) / n, 12) + 0.0)
print('MAE', round(mae(e), 4), ' MSE', round(mse(e), 4), ' RMSE', round(sqrt(mse(e)), 4))
print('R2', round(r2(y, e), 4), ' MAPE', round(mape(y, e), 4), ' WAPE', round(wape(y, e), 4))
```

```text
residuals × 23: [12, -15, -3, 6]
bias 0.0
MAE 0.3913  MSE 0.1957  RMSE 0.4423
R2 0.9469  MAPE 0.1022  WAPE 0.0921
```



### The same in sklearn

<p>
  <code>root_mean_squared_error</code> appeared in sklearn 1.4; before that people wrote <code>mean_squared_error(..., squared=False)</code>. In <code>scoring</code> for <code>cross_val_score</code> and <code>GridSearchCV</code> the error metrics have a minus sign (<code>neg_mean_absolute_error</code>, <code>neg_root_mean_squared_error</code>), because the search always looks for a maximum. Remove the sign before reporting.
</p>


```python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.metrics import (mean_absolute_error, mean_squared_error, root_mean_squared_error, r2_score,
                             mean_absolute_percentage_error, max_error)
from sklearn.model_selection import cross_val_predict, cross_val_score, LeaveOneOut

X = np.array([[2, 1], [3, 1], [1, 3], [4, 2]])
y = np.array([5, 5, 1, 6])

model = LinearRegression().fit(X, y)
pred = model.predict(X)
print(np.round(model.coef_ * 23, 6), round(model.intercept_ * 23, 6))
print(round(mean_absolute_error(y, pred), 4), round(mean_squared_error(y, pred), 4), round(root_mean_squared_error(y, pred), 4))
print(round(r2_score(y, pred), 4), round(mean_absolute_percentage_error(y, pred), 4), round(max_error(y, pred), 4))

# honest check: each apartment is predicted by a model trained on the other three
loo = cross_val_predict(LinearRegression(), X, y, cv=LeaveOneOut())
print(loo, round(mean_absolute_error(y, loo), 4), round(r2_score(y, loo), 4))

# in scoring the error metrics have a minus sign: the search always looks for a maximum
s = cross_val_score(LinearRegression(), X, y, cv=LeaveOneOut(), scoring='neg_mean_absolute_error')
print(s, -s.mean())
```

```text
[ 27. -25.] 74.0
0.3913 0.1957 0.4423
0.9469 0.1022 0.6522
[3.5 6.2 7.  3. ] 2.925 -2.301
[-1.5 -1.2 -6.  -3. ] 2.925
```



### Typos and the loss function

<p>
  The experiment from Part 9.
</p>


```python
import numpy as np
from sklearn.linear_model import LinearRegression, HuberRegressor, QuantileRegressor
from sklearn.metrics import mean_absolute_error, root_mean_squared_error


def flats(n, rng, typo=0.05):
    """Synthetic apartments; in about 5 % of the listings the price has an extra zero."""
    area = rng.uniform(2, 10, n)                # tens of m²
    age = rng.uniform(0.5, 5, n)                # tens of years
    y = 1 + 0.9 * area - 0.7 * age + rng.normal(0, 0.8, n)
    bad = rng.uniform(size=n) < typo
    y[bad] *= 10
    return np.c_[area, age], y, bad


rng = np.random.default_rng(1)
X_train, y_train, _ = flats(400, rng)
X_test, y_test, bad = flats(20000, rng)
ok = ~bad

models = {'square (MSE)': LinearRegression(),
          'Huber': HuberRegressor(epsilon=1.35, max_iter=2000),
          'absolute (MAE)': QuantileRegressor(quantile=0.5, alpha=0, solver='highs')}
for name, model in models.items():
    p = model.fit(X_train, y_train).predict(X_test)
    print(f'{name:14s} weights {np.round(model.coef_, 2)}  all: MAE {mean_absolute_error(y_test, p):.2f}'
          f'  RMSE {root_mean_squared_error(y_test, p):.2f} | no typos: MAE {mean_absolute_error(y_test[ok], p[ok]):.2f}'
          f'  RMSE {root_mean_squared_error(y_test[ok], p[ok]):.2f}')
```

```text
square (MSE)   weights [ 1.88 -0.97]  all: MAE 4.70  RMSE 9.84 | no typos: MAE 3.06  RMSE 3.72
Huber          weights [ 0.94 -0.59]  all: MAE 2.54  RMSE 9.89 | no typos: MAE 0.65  RMSE 0.82
absolute (MAE) weights [ 0.93 -0.56]  all: MAE 2.54  RMSE 9.90 | no typos: MAE 0.65  RMSE 0.82
```


## Part 12. Summary


<div class="dt-table"><table class="shape-table">
  <tr><th>Metric</th><th>What it measures</th><th>For the regression on four apartments</th></tr>
  <tr><td>bias</td><td>mean signed residual</td><td>0</td></tr>
  <tr><td>MAE</td><td>mean absolute residual</td><td><span class="math-inline" data-tex="9/23 \approx 0.391"></span> million</td></tr>
  <tr><td>MSE</td><td>mean squared residual</td><td><span class="math-inline" data-tex="9/46 \approx 0.196"></span> million²</td></tr>
  <tr><td>RMSE</td><td>square root of the mean square</td><td>0.442 million</td></tr>
  <tr><td><span class="math-inline" data-tex="R^2"></span></td><td>the share of the squared spread that the model removed</td><td>0.947 on training data, −2.30 honestly</td></tr>
  <tr><td>MAPE</td><td>mean relative miss</td><td>10.2 %</td></tr>
  <tr><td>WAPE</td><td>sum of the misses over the sum of the answers</td><td>9.2 %</td></tr>
  <tr><td>maximum error</td><td>the worst miss</td><td>0.652 million</td></tr>
</table></div>


### What you should be able to reproduce from memory

<ul>
  <li>The residual is <span class="math-inline" data-tex="e = y - \hat y"></span>; the mean of the residuals is the bias. For a linear regression with an intercept it is zero on the training data.</li>
  <li><span class="math-inline" data-tex="\text{MAE} = \frac{1}{n}\sum|e_i|"></span>, <span class="math-inline" data-tex="\text{RMSE} = \sqrt{\frac{1}{n}\sum e_i^2}"></span>; both are in the units of the answer, <span class="math-inline" data-tex="\text{RMSE}^2 = \text{MAE}^2 + \text{Var}(|e|)"></span>, so <span class="math-inline" data-tex="\text{RMSE} \ge \text{MAE}"></span>.</li>
  <li><span class="math-inline" data-tex="\text{MSE} = \bar e^{\,2} + \text{Var}(e)"></span>: the bias enters the MSE squared.</li>
  <li>The mean minimizes the squared error, the median minimizes the absolute error, and the <span class="math-inline" data-tex="\tau"></span>-quantile minimizes the pinball loss with <span class="math-inline" data-tex="\tau"></span>.</li>
  <li><span class="math-inline" data-tex="R^2 = 1 - \text{SSE}/\text{SST} = 1 - \text{MSE}/\text{Var}(y)"></span>; on new data it can be negative, and it depends on the spread of the answers.</li>
  <li>Metrics on the training data are more optimistic when there are fewer objects per parameter.</li>
  <li>MAPE is undefined when an answer is zero and pulls the prediction down; WAPE <span class="math-inline" data-tex="= \sum|e_i| / \sum|y_i|"></span> does not have these problems.</li>
  <li>Plots of the residuals against the features and against the prediction show systematic errors that a single number hides.</li>
  <li>A model is trained on the loss it will be evaluated with.</li>
</ul>

<p class="tiny">
  Sources: R. Hyndman, A. Koehler, “Another look at measures of forecast accuracy”, International Journal of Forecasting, 2006; T. Gneiting, “Making and Evaluating Point Forecasts”, Journal of the American Statistical Association, 2011; R. Koenker, G. Bassett, “Regression Quantiles”, Econometrica, 1978; P. Huber, “Robust Estimation of a Location Parameter”, Annals of Mathematical Statistics, 1964; scikit-learn documentation, section “Regression metrics”.
</p>

