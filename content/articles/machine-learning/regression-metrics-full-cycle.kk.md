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
  Модель санды болжайды, мысалы, пәтердің бағасын. Ол қаншалықты жақсы болжайды? Төрт пәтердің мысалында регрессия үшін қандай метрикалар есептелетінін, әрқайсысы нені өлшейтінін және қай болжамды ең жақсы деп санайтынын талдаймыз.
</p>

<p>
  Бұл <a href="article.html?slug=classification-metrics-full-cycle">классификация метрикалары туралы мақаланың</a> жалғасы. Онда модельдің жауабы класс болатын, қатені тек санауға болатын еді: дұрыс немесе бұрыс. Мұнда жауап ретінде сан шығады, сондықтан модельдің қаншаға қателескені маңызды.
</p>

<p>
  Деректер мен модель <a href="article.html?slug=linear-regression-by-shapes">матрица пішіндері арқылы түсіндірілген сызықтық регрессия мақаласынан</a> алынған: төрт пәтер, ауданы ондаған шаршы метрмен, үйдің жасы ондаған жылмен, бағасы миллионмен берілген. Онда нормаль теңдеулерден <span class="math-inline" data-tex="w = (27, -25)/23"></span> және <span class="math-inline" data-tex="b = 74/23"></span> салмақтары шыққан. Барлық болжам мен қалдық бөлімі 23 болатын бөлшекпен жазылады, сондықтан әр метриканы қолмен тексеруге болады.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Ауданы, м²</th><th>Үйдің жасы, жыл</th><th>Бағасы <span class="math-inline" data-tex="y"></span>, млн</th><th>Болжам <span class="math-inline" data-tex="\hat y"></span></th><th>Қалдық <span class="math-inline" data-tex="e = y - \hat y"></span></th></tr>
  <tr><td>1</td><td>20</td><td>10</td><td>5</td><td><span class="math-inline" data-tex="\tfrac{103}{23} \approx 4{,}478"></span></td><td><span class="math-inline" data-tex="\tfrac{12}{23} \approx 0{,}522"></span></td></tr>
  <tr><td>2</td><td>30</td><td>10</td><td>5</td><td><span class="math-inline" data-tex="\tfrac{130}{23} \approx 5{,}652"></span></td><td><span class="math-inline" data-tex="\tfrac{-15}{23} \approx -0{,}652"></span></td></tr>
  <tr><td>3</td><td>10</td><td>30</td><td>1</td><td><span class="math-inline" data-tex="\tfrac{26}{23} \approx 1{,}130"></span></td><td><span class="math-inline" data-tex="\tfrac{-3}{23} \approx -0{,}130"></span></td></tr>
  <tr><td>4</td><td>40</td><td>20</td><td>6</td><td><span class="math-inline" data-tex="\tfrac{132}{23} \approx 5{,}739"></span></td><td><span class="math-inline" data-tex="\tfrac{6}{23} \approx 0{,}261"></span></td></tr>
</table></div>


<p>
  Метрикаларды есептемес бұрын модельдің салмақтарын жылжытып көріңіз: түзулер қалай бұрылып, жылжитынын, қалдықтар мен график астындағы сандар қалай өзгеретінін бақылаңыз. «Бастапқы салмақтар» батырмасы <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span> мәндерін қояды, пішіндер туралы мақалада градиенттік түсу осы мәндерден басталған. «Оқытылған модель» батырмасы нормаль теңдеулерден шыққан салмақтарды қояды.
</p>


<div class="dt-live" id="fitLive">
  <div class="dt-live-head"><strong>Интерактив: модельдің салмақтарын жылжытып, қатені бақылаңыз</strong>
    <p>Модель: <span class="math-inline" data-tex="\hat y = w_1 \cdot \text{аудан} + w_2 \cdot \text{жас} + b"></span>. Үйдің әр жасына өз түзуі сәйкес келеді; нүктенің түсі үйдің жасын көрсетеді. Қызыл үзік сызық қалдықты, сұр үзік түзулер оқытылған модельді көрсетеді.</p></div>
  <div class="thr-fig"><svg id="fitSvg" viewBox="0 0 600 380" role="img" aria-label="Пәтерлердің бағалары, модельдің болжамдары және қалдықтар"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="fitW1"><span>ауданның салмағы <span class="math-inline" data-tex="w_1"></span></span><output id="fitW1v">2,00</output></label>
        <input id="fitW1" type="range" min="-1" max="3" step="any" value="2"></div>
      <div class="dt-control"><label for="fitW2"><span>жастың салмағы <span class="math-inline" data-tex="w_2"></span></span><output id="fitW2v">−1,00</output></label>
        <input id="fitW2" type="range" min="-3" max="1" step="any" value="-1"></div>
      <div class="dt-control"><label for="fitB"><span>бос мүше <span class="math-inline" data-tex="b"></span></span><output id="fitBv">1,00</output></label>
        <input id="fitB" type="range" min="-2" max="7" step="any" value="1"></div>
    </div>
      <div class="dt-presets" style="align-content: start">
        <button type="button" data-w="2,-1,1">бастапқы салмақтар</button>
        <button type="button" data-w="1.173913,-1.086957,3.217391">оқытылған модель</button>
        <button type="button" data-w="0,0,4.25">орташа баға</button>
      </div>
      <div class="dt-metrics">
        <div class="dt-metric is-main"><span>MSE (L шығыны)</span><strong id="fitMse">—</strong></div>
        <div class="dt-metric"><span>RMSE</span><strong id="fitRmse">—</strong></div>
        <div class="dt-metric"><span>MAE</span><strong id="fitMae">—</strong></div>
        <div class="dt-metric"><span>R²</span><strong id="fitR2">—</strong></div>
        <div class="dt-metric"><span>орташа қалдық</span><strong id="fitBias">—</strong></div>
      </div>
  </div>
  <div class="dt-formula" id="fitF"></div>
  <p class="dt-note">Осы төрт пәтерде қол жеткізуге болатын ең жақсы нәтиже: <span class="math-inline" data-tex="w = (27, -25)/23 \approx (1{,}17;\ -1{,}09)"></span>, <span class="math-inline" data-tex="b = 74/23 \approx 3{,}22"></span>, MSE = 9/46 ≈ 0,1957. Жүгірткілердің ешбір орны бұдан кіші MSE бермейді.</p>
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
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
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
    svg.appendChild(el('text', {x: 510, y: sy(0) + 40, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'ауданы, м²'));
    svg.appendChild(el('text', {x: 64, y: 30, 'font-size': 12, fill: '#5E5850'}, 'бағасы, млн'));
    [1, 2, 3].forEach(function (age) {
      var g0 = seg(TH[0], TH[1], TH[2], age, 8.3, -0.3);
      if (g0) svg.appendChild(el('line', {x1: sx(g0[0]), y1: sy(g0[1]), x2: sx(g0[2]), y2: sy(g0[3]), stroke: '#C9C3B6', 'stroke-width': 1.6, 'stroke-dasharray': '6 4'}));
    });
    [1, 2, 3].forEach(function (age) {
      var s0 = seg(w1, w2, b, age, 8.3, -0.3);
      if (!s0) return;
      svg.appendChild(el('line', {x1: sx(s0[0]), y1: sy(s0[1]), x2: sx(s0[2]), y2: sy(s0[3]), stroke: AC[age], 'stroke-width': 3}));
      svg.appendChild(el('text', {x: sx(s0[2]) + 6, y: sy(s0[3]) + 4, 'font-size': 12, 'font-weight': 700, fill: AC[age]}, (s0[2] >= 4.49 ? 'жасы ' : '') + age * 10 + ' ж.'));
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
    var c = function (v) { return fmt(Math.abs(v), 2).replace(',', '{,}'); };
    tex(document.getElementById('fitF'),
        '\\hat y = ' + (w1 < 0 ? '-' : '') + c(w1) + ' \\cdot \\text{аудан} ' + (w2 < 0 ? '- ' : '+ ') + c(w2) + ' \\cdot \\text{жас} ' + (b < 0 ? '- ' : '+ ') + c(b) +
        ',\\qquad \\text{MSE} = \\tfrac{1}{4}\\sum e_i^2 = ' + fmt(mse, 4).replace(',', '{,}'), 'MSE ' + fmt(mse, 4));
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
  Оқытылған модельдің MSE мәні мүмкін болатынның ең кішісі, 0,1957, ал орташа қалдығы дәл нөлге тең. Бірақ нөлдік орташа қалдықты нашар модельмен де оңай алуға болады: «орташа баға» батырмасы да нөл береді, бірақ MSE 3,69 болады. Орташа қалдық тек бір жаққа ауытқуды көрсетеді, қателердің шамасын MAE, MSE және RMSE өлшейді.
</p>

<p>
  1–4-бөлімдерде метрикалар модель оқытылған пәтерлердің өзінде есептеледі, пішіндер туралы мақалада да солай болған. Формулаларды осылай талдау ыңғайлырақ. Модельді бағалау үшін мұның неге жеткіліксіз екені 5-бөлімде көрінеді.
</p>


## 1-бөлім. Қалдықтар, MAE, MSE және RMSE

<p>
  Регрессияның барлық метрикасы қалдықтардан, яғни нақты жауап пен болжамның айырмаларынан басталады. Содан кейін оларды бір санға жинақтау керек, ал қай қателердің маңыздырақ болатынын жинақтау тәсілі анықтайды.
</p>


<div class="stage" id="stageResid" tabindex="0">
  <div class="stage-figure">
<svg id="residSvg" viewBox="0 0 960 620" role="img" aria-label="Төрт пәтердің бағалары, сызықтық регрессия түзулері және қалдықтар"><style>#residSvg { font-family: Helvetica, Arial, sans-serif; }</style>
<rect x="0" y="0" width="960" height="620" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/>
<g data-key="axes"><line x1="120" y1="500" x2="790" y2="500" stroke="#5E5850" stroke-width="1.2"/><line x1="120" y1="500" x2="120" y2="38" stroke="#5E5850" stroke-width="1.2"/><text x="112" y="504" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="112" y="438" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><line x1="120" y1="434" x2="790" y2="434" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="372" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="120" y1="368" x2="790" y2="368" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="306" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">3</text><line x1="120" y1="302" x2="790" y2="302" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="240" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="120" y1="236" x2="790" y2="236" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">5</text><line x1="120" y1="170" x2="790" y2="170" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="108" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="120" y1="104" x2="790" y2="104" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="42" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">7</text><line x1="120" y1="38" x2="790" y2="38" stroke="#F1EEE6" stroke-width="1"/><line x1="203.75" y1="500" x2="203.75" y2="505" stroke="#5E5850" stroke-width="1"/><text x="203.75" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><line x1="371.25" y1="500" x2="371.25" y2="505" stroke="#5E5850" stroke-width="1"/><text x="371.25" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="538.75" y1="500" x2="538.75" y2="505" stroke="#5E5850" stroke-width="1"/><text x="538.75" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><line x1="706.25" y1="500" x2="706.25" y2="505" stroke="#5E5850" stroke-width="1"/><text x="706.25" y="520" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="790" y="538" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">ауданы, м²</text><text x="114" y="26" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">бағасы, млн</text></g>
<g data-key="sq" data-only="1"><rect x="371.25" y="170" width="34.43" height="34.43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="411.68" y="192.22" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,272</text><rect x="538.75" y="126.96" width="43.04" height="43.04" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="587.79" y="153.48" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,425</text><rect x="203.75" y="425.39" width="8.61" height="8.61" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="218.36" y="434.7" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,017</text><rect x="706.25" y="104" width="17.22" height="17.22" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="729.47" y="117.61" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,068</text></g>
<g data-key="lines"><line x1="120" y1="320.65" x2="790" y2="10.74" stroke="#3576C0" stroke-width="3"/><text x="798" y="15.74" font-size="13" fill="#2A5E9B" text-anchor="start" font-weight="700">жасы 10 жыл</text><line x1="120" y1="392.39" x2="790" y2="82.48" stroke="#73B222" stroke-width="3"/><text x="798" y="87.48" font-size="13" fill="#5F9420" text-anchor="start" font-weight="700">жасы 20 жыл</text><line x1="120" y1="464.13" x2="790" y2="154.22" stroke="#8F7406" stroke-width="3"/><text x="798" y="159.22" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">жасы 30 жыл</text></g>
<g data-key="seg" data-only="1"><line x1="371.25" y1="204.43" x2="371.25" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="126.96" x2="538.75" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="425.39" x2="203.75" y2="434" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="121.22" x2="706.25" y2="104" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="lab" data-only="1"><line x1="371.25" y1="204.43" x2="371.25" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="126.96" x2="538.75" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="425.39" x2="203.75" y2="434" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="121.22" x2="706.25" y2="104" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><text x="355.25" y="192.22" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">+0,52</text><text x="522.75" y="153.48" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">−0,65</text><text x="187.75" y="434.7" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">−0,13</text><text x="690.25" y="117.61" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">+0,26</text></g>
<g data-key="labs" data-only="1"><line x1="371.25" y1="204.43" x2="371.25" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="126.96" x2="538.75" y2="170" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="425.39" x2="203.75" y2="434" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="121.22" x2="706.25" y2="104" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><text x="355.25" y="192.22" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0,52</text><text x="522.75" y="153.48" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0,65</text><text x="187.75" y="434.7" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0,13</text><text x="690.25" y="117.61" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">0,26</text></g>
<g data-key="marks"><circle cx="371.2" cy="204.4" r="5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.4"/><circle cx="538.8" cy="127.0" r="5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.4"/><circle cx="203.8" cy="425.4" r="5" fill="#FFFFFF" stroke="#8F7406" stroke-width="2.4"/><circle cx="706.2" cy="121.2" r="5" fill="#FFFFFF" stroke="#73B222" stroke-width="2.4"/></g>
<g data-key="dots"><circle cx="371.2" cy="170.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="371.25" y="174.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="538.8" cy="170.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="538.75" y="174.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="203.8" cy="434.0" r="11" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.6"/><text x="203.75" y="438.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="706.2" cy="104.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.6"/><text x="706.25" y="108.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g>
<g data-key="f_pred" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\hat y = \tfrac{1}{23}\,(27 \cdot \text{аудан} - 25 \cdot \text{жас} + 74)"></div></foreignObject></g>
<g data-key="f_bias" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\bar e = \tfrac14 \cdot \tfrac{12 - 15 - 3 + 6}{23} = 0"></div></foreignObject></g>
<g data-key="f_mae" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{MAE} = \tfrac14 \cdot \tfrac{12 + 15 + 3 + 6}{23} = \tfrac{9}{23} \approx 0{,}391\ \text{млн}"></div></foreignObject></g>
<g data-key="f_mse" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{MSE} = \tfrac14 \cdot \tfrac{144 + 225 + 9 + 36}{529} = \tfrac{9}{46} \approx 0{,}196\ \text{млн}^2"></div></foreignObject></g>
<g data-key="f_rmse" data-only="1"><foreignObject x="40" y="542" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{RMSE} = \sqrt{0{,}196} \approx 0{,}442\ \text{млн} \;\ge\; \text{MAE} \approx 0{,}391"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axes dots" data-focus="dots">
      <div class="step-kicker">1-қадам · бағалар</div>
      <h4>Төрт пәтер</h4>
      <p>Көлденең осьте аудан, тік осьте миллионмен берілген баға. Нүктенің түсі үйдің жасын көрсетеді: екі көк пәтер 10 жылдық үйлерде, жасылы 20 жылдық үйде, қоңыры 30 жылдық үйде.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks f_pred" data-focus="lines f_pred">
      <div class="step-kicker">2-қадам · модель</div>
      <h4>Модель: үш параллель түзу</h4>
      <p>Модельдің екі белгісі бар, сондықтан үйдің әр жасына өз түзуі сәйкес келеді. Көлбеулігі бәрінде бірдей: әр 10 м² үшін <span class="math-inline" data-tex="27/23 \approx 1{,}17"></span> млн. Жастың әр 10 жылы түзуді <span class="math-inline" data-tex="25/23 \approx 1{,}09"></span> млн-ға төмен түсіреді.</p>
<p>Пәтердің болжамы өз түсіндегі түзудің бойында жатады (ақ дөңгелек). Бірінші пәтер үшін: <span class="math-inline" data-tex="(27 \cdot 2 - 25 \cdot 1 + 74)/23 = 103/23 \approx 4{,}48"></span> млн, ал нақты бағасы 5.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks seg lab" data-focus="seg lab">
      <div class="step-kicker">3-қадам · қалдықтар</div>
      <h4>Қалдық: нақты мәннен болжамды азайту</h4>
      <p>Нүктеден түзуіне дейінгі қызыл үзік сызық <span class="math-inline" data-tex="e_i = y_i - \hat y_i"></span> қалдығын көрсетеді. Нүкте түзуден жоғары болса, қалдық оң: модель пәтерді кем бағалаған; төмен болса, қалдық теріс: артық бағалаған. Төрт қалдықтың бәрі бөлімі 23 болатын бөлшекпен жазылады: <span class="math-inline" data-tex="(12,\ -15,\ -3,\ 6)/23"></span>.</p>
<p>Пішіндер туралы мақалада қалдық керісінше жазылған: <span class="math-inline" data-tex="R = \hat Y - Y"></span>. Таңба MAE, MSE және RMSE мәндеріне әсер етпейді, ығысуға әсер етеді.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks seg lab f_bias" data-focus="f_bias">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4>Қалдықтардың орташасы дәл нөлге тең</h4>
      <p><span class="math-inline" data-tex="12 - 15 - 3 + 6 = 0"></span>: түзулерден жоғары және төмен нүктелер бірін-бірі теңестіреді. Бұл кездейсоқ сәйкестік емес. Бос мүшесі бар ең кіші квадраттар әдісінде оқыту деректеріндегі қалдықтардың қосындысы әрқашан нөл болады: бұл пішіндер туралы мақаланың 7-бөліміндегі <span class="math-inline" data-tex="\tilde X^\top R = 0"></span> шартының бірлер бағанына арналған жағдайы.</p>
<p>Сондықтан оқытылған регрессияның ығысуын тек жаңа деректерде тексереді. Қателердің шамасы туралы ол бәрібір ештеңе айтпайды: оң және теріс қалдықтар бірін-бірі жояды.</p>
    </div>
    <div class="step-panel" data-on="axes dots lines marks seg labs f_mae" data-focus="labs f_mae">
      <div class="step-kicker">5-қадам · MAE</div>
      <h4>MAE: үзік сызықтардың орташа ұзындығы</h4>
      <p>Таңбаны алып тастап, қызыл кесінділердің ұзындығын орташалаймыз: MAE <span class="math-inline" data-tex="= 9/23 \approx 0{,}391"></span> млн. Модель орта есеппен 391 мыңға қателеседі.</p>
<p>MAE бағалармен бірдей бірлікте өлшенеді, оны қайта есептемей-ақ оқуға болады. Қатенің әр рублінің салмағы бірдей.</p>
    </div>
    <div class="step-panel" data-on="axes sq dots lines marks seg f_mse" data-focus="sq f_mse">
      <div class="step-kicker">6-қадам · MSE</div>
      <h4>MSE: квадраттардың орташа ауданы</h4>
      <p>Әр қалдыққа қабырғасы <span class="math-inline" data-tex="|e_i|"></span> болатын квадрат саламыз: қасындағы сан оның ауданына тең. Қатесі 0,65 болатын екінші пәтер 0,425 береді, қатесі 0,13 болатын үшінші пәтер небәрі 0,017 береді.</p>
<p>Аудандардың орташасы: MSE <span class="math-inline" data-tex="= 9/46 \approx 0{,}196"></span>. Бұл пішіндер туралы мақаладағы <span class="math-inline" data-tex="L^* = 0{,}1957"></span> мәнімен дәл сәйкес келеді. Ең кіші квадраттар әдісінің аты да осыдан шыққан: ол түзулерді осы квадраттардың жалпы ауданы ең кіші болатындай етіп орналастырады.</p>
    </div>
    <div class="step-panel" data-on="axes sq dots lines marks seg f_rmse" data-focus="f_rmse">
      <div class="step-kicker">7-қадам · RMSE</div>
      <h4>RMSE қайтадан миллионмен өлшенеді</h4>
      <p>MSE-ден алынған түбір қайтадан миллионмен өлшенеді: RMSE <span class="math-inline" data-tex="\approx 0{,}442"></span>. Бұл ауданы төрт квадраттың орташа ауданына тең квадраттың қабырғасы.</p>
<p>RMSE ешқашан MAE-ден кіші болмайды. Қателердің шамасы бір-бірінен неғұрлым көп ерекшеленсе, айырма соғұрлым үлкен; бұл төменде егжей-тегжейлі талданады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


<p>
  Әрі қарай әр қадам жеке талданады: нақты не есептеледі, метрика жеке қателерге қалай жауап береді және метрикалар өзара қалай байланысқан.
</p>

### Қалдық және оның таңбасы

<p>
  <span class="math-inline" data-tex="i"></span>-пәтердің қалдығы нақты баға мен болжамның айырмасына тең:
</p>

<div class="math-display" data-tex="e_i = y_i - \hat y_i"></div>

<p>
  Таңба қатенің бағытын көрсетеді. Оң қалдық модельдің пәтерді кем бағалағанын білдіреді: біріншісі 5 млн тұрады, ал регрессия <span class="math-inline" data-tex="103/23 \approx 4{,}478"></span> берді, қалдық <span class="math-inline" data-tex="+0{,}522"></span>. Теріс қалдық артық бағалағанын білдіреді: бағасы 5 болатын екінші пәтерді модель <span class="math-inline" data-tex="130/23 \approx 5{,}652"></span> деп бағалады, қалдық <span class="math-inline" data-tex="-0{,}652"></span>.
</p>

<p>
  Пішіндер туралы мақалада қалдық қарама-қарсы таңбамен жазылған, <span class="math-inline" data-tex="R = \hat Y - Y"></span>: градиентті осылай шығару ыңғайлырақ. Метрикаларда көбіне <span class="math-inline" data-tex="y - \hat y"></span> деп жазады. Таңба MAE, MSE және RMSE мәндеріне әсер етпейді, ығысуға әсер етеді.
</p>

<p>
  Статистикада қалдық пен қатені ажыратады. Қате деп бізге белгісіз нақты заңдылықтан ауытқуды атайды. Қалдық деп модельдің болжамынан ауытқуды атайды, оны есептеуге болады. Метрикалардың атауында error сөзі тұрса да, олар қалдықтармен жұмыс істейді.
</p>

<p>
  Барлық қалдық және олардан шығатын мәндер бір кестеде:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th><span class="math-inline" data-tex="y"></span></th><th><span class="math-inline" data-tex="\hat y"></span></th><th><span class="math-inline" data-tex="e = y - \hat y"></span></th><th><span class="math-inline" data-tex="|e|"></span></th><th><span class="math-inline" data-tex="e^2"></span></th></tr>
  <tr><td>1</td><td>5</td><td>4,478</td><td>+0,522 &nbsp;(12/23)</td><td>0,522</td><td>0,272 &nbsp;(144/529)</td></tr>
  <tr class="hl"><td>2</td><td>5</td><td>5,652</td><td>−0,652 &nbsp;(-15/23)</td><td>0,652</td><td>0,425 &nbsp;(225/529)</td></tr>
  <tr><td>3</td><td>1</td><td>1,130</td><td>−0,130 &nbsp;(-3/23)</td><td>0,130</td><td>0,017 &nbsp;(9/529)</td></tr>
  <tr><td>4</td><td>6</td><td>5,739</td><td>+0,261 &nbsp;(6/23)</td><td>0,261</td><td>0,068 &nbsp;(36/529)</td></tr>
  <tr><td><b>қосынды</b></td><td><b>17</b></td><td><b>17</b></td><td><b>0</b></td><td><b>1,565</b> (36/23)</td><td><b>0,783</b> (414/529)</td></tr>
  <tr><td><b>орташа</b></td><td><b>4,25</b></td><td></td><td><b>0</b> (ығысу)</td><td><b>0,391</b> (MAE)</td><td><b>0,196</b> (MSE)</td></tr>
</table></div>


### Ығысу

<p>
  Таңбасы ескерілген қалдықтардың орташасы ығысу (bias) деп аталады:
</p>

<div class="math-display" data-tex="\bar e = \frac{1}{n}\sum_i e_i = \frac{1}{4}\cdot\frac{12 - 15 - 3 + 6}{23} = 0"></div>

<p>
  Мұндағы нөл кездейсоқ емес. Ең кіші квадраттар әдісі салмақтарды қалдықтар векторы <span class="math-inline" data-tex="\tilde X"></span> матрицасының әр бағанына, соның ішінде <span class="math-inline" data-tex="b"></span> бос мүшесіне жауап беретін бірлер бағанына да перпендикуляр болатындай етіп таңдайды. Бірлер бағанына перпендикуляр болу <span class="math-inline" data-tex="\sum_i e_i = 0"></span> дегенді білдіреді: бұл пішіндер туралы мақаланың 7-бөліміндегі <span class="math-inline" data-tex="\tilde X^\top R = 0"></span> шарты. Бос мүшесі бар кез келген сызықтық регрессияның оқыту деректеріндегі ығысуы нөлге тең, сондықтан оны тек жаңа деректерде тексерудің мәні бар.
</p>

<p>
  Ығысу MSE-мен дәл формула арқылы байланысқан: қалдықтар квадратының орташасы олардың орташасының квадраты мен дисперсиясының қосындысына тең.
</p>

<div class="math-display" data-tex="\text{MSE} = \bar e^{\,2} + \text{Var}(e)"></div>

<p>
  Бұл кері бағытта оқылған <span class="math-inline" data-tex="\text{Var}(x) = \overline{x^2} - \bar x^{\,2}"></span> формуласының өзі. Оқытылған регрессияда <span class="math-inline" data-tex="\bar e = 0"></span>, сондықтан MSE түгелімен қалдықтардың шашырауынан тұрады: <span class="math-inline" data-tex="0{,}196 = 0 + 0{,}196"></span>. Барлық болжамға 0,5 млн қоссақ, қалдықтар <span class="math-inline" data-tex="-0{,}5"></span> шамасына ығысады, шашырау өзгермейді, ал MSE-ге ығысудың квадраты қосылады: <span class="math-inline" data-tex="0{,}25 + 0{,}196 = 0{,}446"></span>. Сондықтан оқытылған регрессияның барлық болжамын бір санға жылжыту оны тек нашарлатады.
</p>

### MAE: модульдің орташасы

<div class="math-display" data-tex="\text{MAE} = \frac{1}{n}\sum_i |e_i| = \frac{1}{4}\cdot\frac{12 + 15 + 3 + 6}{23} = \frac{9}{23} \approx 0{,}391"></div>

<p>
  MAE болжам мен бағаның орташа қашықтығын миллионмен көрсетеді: модель орта есеппен 391 мыңға қателеседі. Салыстыру үшін: бағалар 1 мен 6 млн аралығында жатыр, олардың стандартты ауытқуы 1,92 млн.
</p>

<p>
  MAE-нің басты қасиеті: қатенің әр рублінің құны бірдей. Болжамды бағаға 0,1 млн жақындатсақ, қатесі 0,13 болсын, 0,65 болсын, кез келген пәтерде MAE <span class="math-inline" data-tex="0{,}1/4 = 0{,}025"></span> шамасына кемиді. MAE-ні минимумдайтын модель ірі қателерге ұсақ қателерге қарағанда көбірек күш жұмсамайды. Мұның неге әкелетіні 3-бөлімде көрінеді: MAE бойынша ең жақсы тұрақты болжам медиана болады.
</p>

<p>
  MAE-мен қатар максималды қатені (max error) де қараған пайдалы: біздің регрессияда ол екінші пәтерде 0,652 млн. Ол орташа жағдай емес, ең нашар жағдай маңызды болатын жерде керек.
</p>

### MSE: квадраттың орташасы

<div class="math-display" data-tex="\text{MSE} = \frac{1}{n}\sum_i e_i^2 = \frac{1}{4}\cdot\frac{144 + 225 + 9 + 36}{529} = \frac{9}{46} \approx 0{,}196"></div>

<p>
  Квадраттау қателердің салмағын өзгертеді. Екінші пәтер модульдер қосындысының 42 %-ын (<span class="math-inline" data-tex="15/36"></span>), ал квадраттар қосындысының 54 %-ын (<span class="math-inline" data-tex="225/414"></span>) береді. Үшіншісі модульдердің 8 %-ын, квадраттардың небәрі 2 %-ын береді. Қате неғұрлым ірі болса, оның MSE-дегі үлесі соғұрлым үлкен.
</p>

<p>
  Бұл бір болжам түзетілгенде MSE-нің қалай өзгеретінінен де көрінеді. Болжамды бағаға 0,1 млн жақындатайық:
</p>

<ul>
  <li>екінші пәтерде квадрат <span class="math-inline" data-tex="0{,}652^2 = 0{,}425"></span> мәнінен <span class="math-inline" data-tex="0{,}552^2 = 0{,}305"></span> мәніне түседі, MSE 0,030-ға кемиді;</li>
  <li>үшіншісінде <span class="math-inline" data-tex="0{,}130^2 = 0{,}017"></span> мәнінен <span class="math-inline" data-tex="0{,}030^2 = 0{,}001"></span> мәніне түседі, MSE 0,004-ке кемиді.</li>
</ul>

<p>
  Екі жағдайда да MAE бірдей 0,025-ке кемір еді. MSE дәл сондай қадамда екінші пәтерді түзеткені үшін 7,5 есе көп ұтыс береді: ұтыс қатенің шамасына пропорционал, <span class="math-inline" data-tex="(e^2 - (e - \delta)^2)/n \approx 2e\delta/n"></span>. Сондықтан MSE бойынша оқытылатын модель алдымен ірі қателермен күреседі.
</p>

<p>
  Сызықтық регрессия дәл осы MSE-ні минимумдайды: <span class="math-inline" data-tex="9/46"></span> мәні пішіндер туралы мақаладағы <span class="math-inline" data-tex="L^* = 0{,}1957"></span> мәнімен бірдей. Градиенттік түсу осы минимумға жинақталады, нормаль теңдеулер де оны бір формуламен береді. Осы төрт пәтерде басқа ешбір салмақ бұдан кіші MSE бермейді. MAE үшін олай емес: басқа салмақтар 0,391-ден кіші MAE беруі мүмкін еді, өйткені регрессия MAE бойынша оқытылған жоқ.
</p>

<p>
  MSE-нің бірлігі ыңғайсыз: миллионның квадраты. Есесіне ол дисперсиямен байланысты: орташа бағаға тең тұрақты болжамның MSE мәні бағалардың дисперсиясына, 3,6875-ке тең. 4-бөлімдегі <span class="math-inline" data-tex="R^2"></span> осыған негізделген.
</p>

### RMSE: MSE-нің түбірі

<div class="math-display" data-tex="\text{RMSE} = \sqrt{\text{MSE}} = \sqrt{0{,}196} \approx 0{,}442"></div>

<p>
  Түбір миллионды қайтарады, сондықтан RMSE-ні MAE-мен қатар қоюға болады. Бұл қалдық модульдерінің орташа квадраттық мәні: ауданы сахнадағы төрт квадраттың орташа ауданына тең квадраттың қабырғасы.
</p>

<p>
  RMSE ешқашан MAE-ден кіші болмайды. Сол «квадраттың орташасы = орташаның квадраты + дисперсия» формуласын қалдықтардың модульдеріне қолданайық:
</p>

<div class="math-display" data-tex="\text{RMSE}^2 = \text{MAE}^2 + \text{Var}(|e|) = 0{,}391^2 + 0{,}043 = 0{,}153 + 0{,}043 = 0{,}196"></div>

<p>
  Дисперсия теріс болмайды, сондықтан <span class="math-inline" data-tex="\text{RMSE} \ge \text{MAE}"></span>. Теңдік тек <span class="math-inline" data-tex="\text{Var}(|e|) = 0"></span> болғанда, яғни барлық қатенің шамасы бірдей болғанда орындалады. Пішіндер туралы мақаладағы <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span> бастапқы салмақтарында дәл осылай болған: төрт қатенің бәрі тура 1 млн, MAE, MSE және RMSE 1-ге тең.
</p>

<p>
  RMSE жоғарыдан да шектелген: <span class="math-inline" data-tex="\text{RMSE} \le \sqrt{n}\cdot\text{MAE}"></span>. Барлық қате бір пәтерге келгенде RMSE осы шекке жетеді. Төрт пәтер үшін RMSE/MAE қатынасы 1 мен <span class="math-inline" data-tex="\sqrt{4} = 2"></span> аралығында жатады; оқытылған регрессияда ол 1,13. Қатынас жоғарғы шекке неғұрлым жақын болса, қателер соғұрлым аз объектіге шоғырланған.
</p>

<p>
  Сондықтан RMSE-ні «әдеттегі қате» деп оқуға болмайды. Ол әдеттегі қателерді де, олардың арасында ірілерінің қаншалықты ерекшеленетінін де көрсетеді.
</p>

<p>
  Интерактивте болжам жылжыған сайын осы формулалардың бәрі қайта есептеледі. «Бастапқы салмақтар» батырмасы барлық қатені 1-ге, ал RMSE-ні MAE-ге теңестіреді. «Барлық болжамға +0,5» ығысудың MSE-ге қалай қосылатынын көрсетеді. «Қате тек 3-пәтерде» RMSE/MAE қатынасын 2-ге жеткізеді.
</p>


<div class="dt-live" id="resLive">
  <div class="dt-live-head"><strong>Интерактив: болжамдарды жылжытып, метрикаларды бақылаңыз</strong>
    <p>Кез келген пәтердің көк сызықшасын жоғары не төмен сүйреңіз немесе пәтерді батырмамен таңдап, жүгірткіні жылжытыңыз. Оң жақтағы батырмалар дайын болжамдар жинағын қояды.</p></div>
  <div class="thr-fig"><svg id="resSvg" viewBox="0 0 640 330" role="img" aria-label="Төрт пәтердің бағалары, болжамдары және қалдықтары" style="touch-action: pan-y; cursor: ns-resize; user-select: none; -webkit-user-select: none"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="rm-modes" id="resPick"><button type="button" data-k="0" aria-pressed="false">1-пәтер</button><button type="button" data-k="1" aria-pressed="true">2-пәтер</button><button type="button" data-k="2" aria-pressed="false">3-пәтер</button><button type="button" data-k="3" aria-pressed="false">4-пәтер</button></div>
      <div class="dt-control"><label for="resR"><span id="resLab">болжам, пәтер 2</span><output id="resV">—</output></label>
        <input id="resR" type="range" min="0" max="8" step="0.05" value="5.65"></div>
      <div class="dt-seg"><button type="button" id="resSq" aria-pressed="false">квадраттарды көрсету</button></div>
    </div>
    <div class="dt-presets" style="align-content: start">
      <button type="button" data-preset="fit">оқытылған регрессия</button>
      <button type="button" data-preset="start">бастапқы салмақтар: барлық қате 1-ге тең</button>
      <button type="button" data-preset="shift">барлық болжамға +0,5</button>
      <button type="button" data-preset="one">қате тек 3-пәтерде</button>
    </div>
    <div class="dt-metrics">
      <div class="dt-metric"><span>ығысу</span><strong id="resB">—</strong></div>
      <div class="dt-metric"><span>MAE</span><strong id="resMae">—</strong></div>
      <div class="dt-metric"><span>MSE</span><strong id="resMse">—</strong></div>
      <div class="dt-metric"><span>RMSE</span><strong id="resRmse">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>RMSE / MAE (1 мен √4 = 2 аралығы)</span><strong id="resRatio">—</strong></div>
    </div>
  </div>
  <div class="dt-table"><table class="shape-table" id="resTab"><tr><th></th><th>1-пәтер</th><th>2-пәтер</th><th>3-пәтер</th><th>4-пәтер</th><th>қосынды</th></tr></table></div>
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
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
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
    svg.appendChild(el('text', {x: 52, y: 32, 'font-size': 11, fill: '#5E5850'}, 'бағасы, млн'));
    for (var i = 0; i < n; i++) {
      var s = Math.abs(e[i]) * 30, top = Math.min(sy(D.y[i]), sy(p[i]));
      if (squares && s > 0.5) svg.appendChild(el('rect', {x: cx(i), y: top, width: s, height: s, fill: '#FCE9E9', 'fill-opacity': 0.75, stroke: '#C30B0A', 'stroke-width': 1}));
    }
    for (var j = 0; j < n; j++) {
      svg.appendChild(el('line', {x1: cx(j), y1: sy(p[j]), x2: cx(j), y2: sy(D.y[j]), stroke: '#C30B0A', 'stroke-width': 2.6, 'stroke-dasharray': '5 4'}));
      svg.appendChild(el('circle', {cx: cx(j), cy: sy(D.y[j]), r: 12, fill: AC[AGE[j]], stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: cx(j), y: sy(D.y[j]) + 4, 'text-anchor': 'middle', 'font-size': 11, 'font-weight': 700, fill: '#FFFFFF'}, String(j + 1)));
      svg.appendChild(el('line', {x1: cx(j) - 24, y1: sy(p[j]), x2: cx(j) + 24, y2: sy(p[j]), stroke: j === sel ? '#2A5E9B' : '#3576C0', 'stroke-width': j === sel ? 6 : 4}));
      svg.appendChild(el('text', {x: cx(j), y: 310, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, AREA[j] * 10 + ' м²'));
      svg.appendChild(el('text', {x: cx(j) - 30, y: (sy(p[j]) + sy(D.y[j])) / 2 + 4, 'text-anchor': 'end', 'font-size': 12, 'font-weight': 700, fill: '#9C0908'}, (e[j] > 0 ? '+' : '') + f3(e[j])));
    }
    svg.appendChild(el('text', {x: 630, y: 328, 'text-anchor': 'end', 'font-size': 11, fill: '#5E5850'}, 'аудан; қызыл үзік сызық: қалдық e = y − ŷ'));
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
    document.getElementById('resLab').textContent = 'болжам, пәтер ' + (sel + 1);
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
    var c = function (v) { return fmt(v, 3).replace(',', '{,}'); };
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
    squares = !squares; this.setAttribute('aria-pressed', String(squares)); this.textContent = squares ? 'квадраттарды жасыру' : 'квадраттарды көрсету'; update();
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

## 2-бөлім. MAE мен RMSE: бір шектен тыс мән

<p>
  Регрессия оқытылып қойған, ал дерекқорда төртінші пәтердің бағасына бір нөл артық жазылған делік: 6 емес, 60 млн. Болжам өзгермейді, <span class="math-inline" data-tex="5{,}739"></span>, ал қалдық <span class="math-inline" data-tex="+0{,}26"></span> орнына <span class="math-inline" data-tex="+54{,}26"></span> болады.
</p>


<div class="dt-live" id="outLive">
  <div class="dt-live-head"><strong>Интерактив: бір пәтердің бағасындағы теру қатесі</strong>
    <p>Регрессияның болжамдары өзгермейді, тек 4-пәтердің жазылған бағасы өзгереді. Жоғарыда қалдықтардың модульдері, төменде олардың квадраттары.</p></div>
  <div class="thr-fig"><svg id="outSvg" viewBox="0 0 600 360" role="img" aria-label="Төрт пәтердің қалдықтарының модульдері мен квадраттары"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="outR"><span>4-пәтердің бағасы, млн</span><output id="outV">6</output></label>
        <input id="outR" type="range" min="0" max="60" step="0.5" value="6"></div>
      <div class="dt-presets"><button type="button" data-v="6">6, бұрынғыдай</button><button type="button" data-v="60">артық нөл: 60</button></div>
    </div>
    <div class="dt-metrics">
      <div class="dt-metric"><span>MAE</span><strong id="outMae">—</strong></div>
      <div class="dt-metric"><span>RMSE</span><strong id="outRmse">—</strong></div>
    </div>
    <div class="dt-metrics">
      <div class="dt-metric"><span>RMSE / MAE</span><strong id="outRatio">—</strong></div>
      <div class="dt-metric"><span>квадраттар қосындысындағы 4-пәтердің үлесі</span><strong id="outShare">—</strong></div>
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
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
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
    [[P1, '|e|, млн', a, '#C29E08', '#F6EFD0', maeV, 'MAE '], [P2, 'e², млн²', q, '#3576C0', '#DCE8F5', sq / 4, 'MSE ']].forEach(function (r) {
      var P = r[0], vals = r[2], base = P.top + P.h;
      svg.appendChild(el('line', {x1: 40, y1: base, x2: 590, y2: base, stroke: '#D8D4C8'}));
      svg.appendChild(el('text', {x: 40, y: P.top - 14, 'font-size': 13, 'font-weight': 700, fill: '#111111'}, r[1] + ' (шкала шегі ' + lab(P.max) + ')'));
      vals.forEach(function (v, i) {
        var h = v / P.max * P.h;
        svg.appendChild(el('rect', {x: cx(i) - 30, y: base - h, width: 60, height: h, fill: r[4], stroke: r[3], 'stroke-width': 1.4}));
        svg.appendChild(el('text', {x: cx(i), y: base - h - 5, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, lab(v)));
        svg.appendChild(el('text', {x: cx(i), y: base + 15, 'text-anchor': 'middle', 'font-size': 11, 'font-weight': 700, fill: i === 3 ? '#2A5E9B' : '#5E5850'}, 'пәтер ' + (i + 1)));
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
    var c = function (v, d) { return fmt(v, d).replace(',', '{,}'); };
    tex(document.getElementById('outF1'), '\\text{MAE} = \\dfrac{' + c(sa - a[3], 3) + ' + ' + c(a[3], 3) + '}{4} = ' + c(maeV, 3), 'MAE ' + fmt(maeV, 3));
    tex(document.getElementById('outF2'), '\\text{RMSE} = \\sqrt{\\dfrac{' + c(sq - q[3], 3) + ' + ' + c(q[3], q[3] >= 100 ? 1 : 3) + '}{4}} = ' + c(rmseV, 3), 'RMSE ' + fmt(rmseV, 3));
  }
  R.addEventListener('input', update);
  document.querySelectorAll('#outLive [data-v]').forEach(function (b) { b.addEventListener('click', function () { R.value = b.getAttribute('data-v'); update(); }); });
  update();
})();
</script>


<p>
  MAE 0,391-ден 13,89-ға дейін, 35 есе өсті. RMSE 0,442-ден 27,13-ке дейін, 61 есе өсті. Квадраттар қосындысының 99,98 %-ын төртінші пәтер береді, RMSE/MAE қатынасы жоғарғы шекке, 2-ге жақындайды: қатенің барлығы дерлік бір объектіге келеді. Мұндай RMSE бір ғана теру қатесін өлшейді, модель туралы ештеңе айтпайды.
</p>

<ul>
  <li>Бір ірі қате қосындысы сондай бірнеше ұсақ қатеден шынымен нашар болса, RMSE қолайлы. Пәтерді кепіл ретінде бағалайтын банк 200 мыңдық көп қатені көтере алады, ал 5 млн-дық бір қате қайтарылмайтын несиені білдіреді.</li>
  <li>Қатенің әр рублінің құны бірдей болса, MAE қолайлы. Деректерде теру қатесі сияқты, бағалауға әсер етпеуі керек қоқыс болғанда да MAE қолайлы.</li>
</ul>

<p>
  RMSE күрт өсіп, MAE өзгермесе дерлік, деректерді қарап шыққан жөн: көбіне модель нашар емес, деректе теру қатесі болады.
</p>


## 3-бөлім. Әр метрика үшін қай болжам ең жақсы

<p>
  Модель белгілерге қарамай, барлық пәтерге бір ғана <span class="math-inline" data-tex="c"></span> санын айтады делік. Қай <span class="math-inline" data-tex="c"></span> жақсы? Жауап метрикаға байланысты: квадраттардың қосындысын орташа мән, модульдердің қосындысын медиана минимумдайды.
</p>


<div class="dt-live" id="cLive">
  <div class="dt-live-head"><strong>Интерактив: MSE және MAE үшін ең жақсы тұрақты болжам</strong>
    <p>c тұрақтысын, яғни төрт пәтерге ортақ болжамды жылжытыңыз. Қисық әр c үшін метриканы көрсетеді, көк нүкте оның минимумын белгілейді.</p></div>
  <div class="thr-fig"><svg id="cLiveSvg" viewBox="0 0 600 330" role="img" aria-label="Тұрақты болжам метрикасының c мәніне тәуелділігі"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="rm-modes"><button type="button" data-m="mse" aria-pressed="true">MSE</button><button type="button" data-m="mae" aria-pressed="false">MAE</button></div>
      <div class="dt-control"><label for="cLiveC"><span>c тұрақтысы, млн</span><output id="cLiveCv">3</output></label>
        <input id="cLiveC" type="range" min="0" max="8" step="0.05" value="3"></div>
      <div class="dt-presets"><button type="button" data-alt="0" aria-pressed="true">бағалар сол күйінде</button><button type="button" data-alt="1" aria-pressed="false">4-пәтерде артық нөл: 60</button></div>
    </div>
    <div class="dt-metrics" style="grid-column: span 2">
      <div class="dt-metric"><span id="cLiveName">—</span><strong id="cLiveVal">—</strong></div>
      <div class="dt-metric"><span>ең жақсы c</span><strong id="cLiveBest">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>бағалардың орташасы мен медианасы</span><strong id="cLiveMm">—</strong></div>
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
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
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
  var NAMES = {mse: 'MSE', mae: 'MAE', mape: 'MAPE', q: 'квантиль шығыны'};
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
    svg.appendChild(el('text', {x: sx(top), y: 30, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'пәтер бағалары, млн'));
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
      svg.appendChild(el('text', {x: 300, y: 190, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: '#9C0908'}, 'MAPE анықталмаған: бағалардың бірі нөл'));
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
    document.getElementById('cLiveName').textContent = NAMES[mode] + ' осы c мәнінде';
    document.getElementById('cLiveVal').textContent = finite ? fmtv(metric(y, c)) : '∞';
    document.getElementById('cLiveBest').textContent = !finite ? '—' : (hi - lo < 0.05 ? fmt((lo + hi) / 2, 2) : 'аралығы ' + fmt(lo, 2) + ' – ' + fmt(hi, 2));
    document.getElementById('cLiveMm').textContent = 'орташа ' + fmt(mean, 2) + ', медиана ' + fmt(med, 2);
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
  MSE <span class="math-inline" data-tex="c = 4{,}25"></span> болғанда, яғни орташа бағада ең кіші: MSE 3,6875, RMSE 1,92. MAE <span class="math-inline" data-tex="c = 5"></span> болғанда, яғни 1, 5, 5, 6 бағаларының медианасында ең кіші: MAE 1,25. Орташа мән медианадан төмен, өйткені оны арзан үшінші пәтер төмен тартады. Модуль бойынша орташа баға медианадан көбірек қателеседі (1,625, медианада 1,25), ал квадрат бойынша ол жақсырақ.
</p>

<p>
  «Артық нөл» батырмасы шектен тыс мән болғанда не болатынын көрсетеді. Орташа мән 4,25-тен 17,75-ке секіреді: мұндай болжам ешбір пәтерге келмейді. Медиана 5 болып қалады.
</p>

<p>
  Нақты модельдерде де солай. Қатенің квадраты бойынша оқытылған регрессия ауданы мен жасы сондай пәтерлердің орташа бағасын, ал модуль бойынша оқытылған регрессия медианалық бағасын болжайды. MSE бойынша оқытып, MAE бойынша бағаласақ, модель бір нәрсені көздейді, ал оны басқа нәрсе үшін бағалайды. Симметриялы деректерде айырма аз, шектен тыс мәндері бар деректерде ол байқалады, бұл туралы 9-бөлімде айтылады.
</p>


## 4-бөлім. Базалық модель және R²

<p>
  MAE 0,391 млн деген санның өзі нәтиженің жақсы не жаман екенін айтпайды. Салыстыратын эталон керек. Ең қарапайым эталон белгілерге мүлде қарамайтын модель болады.
</p>


<div class="stage" id="stageR2" tabindex="0">
  <div class="stage-figure">
<svg id="r2Svg" viewBox="0 0 960 440" role="img" aria-label="Орташа бағадан және модель түзулерінен есептелген квадраттар қосындылары"><style>#r2Svg { font-family: Helvetica, Arial, sans-serif; }</style>
<rect x="0" y="0" width="960" height="440" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/>
<g data-key="axes"><line x1="120" y1="340" x2="790" y2="340" stroke="#5E5850" stroke-width="1.2"/><line x1="120" y1="340" x2="120" y2="39" stroke="#5E5850" stroke-width="1.2"/><text x="112" y="344" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="112" y="301" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><line x1="120" y1="297" x2="790" y2="297" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="258" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="120" y1="254" x2="790" y2="254" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="215" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">3</text><line x1="120" y1="211" x2="790" y2="211" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="172" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="120" y1="168" x2="790" y2="168" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="129" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">5</text><line x1="120" y1="125" x2="790" y2="125" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="86" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="120" y1="82" x2="790" y2="82" stroke="#F1EEE6" stroke-width="1"/><text x="112" y="43" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">7</text><line x1="120" y1="39" x2="790" y2="39" stroke="#F1EEE6" stroke-width="1"/><line x1="203.75" y1="340" x2="203.75" y2="345" stroke="#5E5850" stroke-width="1"/><text x="203.75" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><line x1="371.25" y1="340" x2="371.25" y2="345" stroke="#5E5850" stroke-width="1"/><text x="371.25" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="538.75" y1="340" x2="538.75" y2="345" stroke="#5E5850" stroke-width="1"/><text x="538.75" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><line x1="706.25" y1="340" x2="706.25" y2="345" stroke="#5E5850" stroke-width="1"/><text x="706.25" y="360" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="790" y="378" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">ауданы, м²</text><text x="114" y="27" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">бағасы, млн</text></g>
<g data-key="sq_m" data-only="1"><rect x="371.25" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="409.5" y="146.12" font-size="13" fill="#111111" text-anchor="start" font-weight="700">0,562</text><rect x="538.75" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="577" y="146.12" font-size="13" fill="#111111" text-anchor="start" font-weight="700">0,562</text><rect x="203.75" y="157.25" width="139.75" height="139.75" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="273.62" y="232.12" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">10,56</text><rect x="706.25" y="82" width="75.25" height="75.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="743.88" y="124.62" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">3,06</text></g>
<g data-key="sq_t" data-only="1"><rect x="371.25" y="125" width="22.43" height="22.43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="399.68" y="141.22" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,272</text><rect x="538.75" y="96.96" width="28.04" height="28.04" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="572.79" y="115.98" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,425</text><rect x="203.75" y="291.39" width="5.61" height="5.61" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="215.36" y="299.2" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,017</text><rect x="706.25" y="82" width="11.22" height="11.22" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="723.47" y="92.61" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">0,068</text></g>
<g data-key="sq_s" data-only="1"><rect x="371.25" y="125" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="420.25" y="151.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1,00</text><rect x="538.75" y="82" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="587.75" y="108.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1,00</text><rect x="203.75" y="297" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="252.75" y="323.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1,00</text><rect x="706.25" y="39" width="43" height="43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><text x="755.25" y="65.5" font-size="13" fill="#9C0908" text-anchor="start" font-weight="700">1,00</text></g>
<g data-key="sq_o" data-only="1"><rect x="371.25" y="125" width="43" height="43" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="420.25" y="151.5" font-size="13" fill="#111111" text-anchor="start" font-weight="700">1,00</text><rect x="538.75" y="125" width="43" height="43" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="587.75" y="151.5" font-size="13" fill="#111111" text-anchor="start" font-weight="700">1,00</text><rect x="203.75" y="110.67" width="186.33" height="186.33" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="296.92" y="208.83" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">18,78</text><rect x="706.25" y="82" width="100.33" height="100.33" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><text x="756.42" y="137.17" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">5,44</text></g>
<g data-key="sq_m0" data-only="1"><rect x="371.25" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><rect x="538.75" y="125" width="32.25" height="32.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><rect x="203.75" y="157.25" width="139.75" height="139.75" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/><rect x="706.25" y="82" width="75.25" height="75.25" rx="0" fill="#ECEAE4" stroke="#5E5850" stroke-width="1.3" fill-opacity="0.75"/></g>
<g data-key="sq_t0" data-only="1"><rect x="371.25" y="125" width="22.43" height="22.43" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><rect x="538.75" y="96.96" width="28.04" height="28.04" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><rect x="203.75" y="291.39" width="5.61" height="5.61" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/><rect x="706.25" y="82" width="11.22" height="11.22" rx="0" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.3" fill-opacity="0.75"/></g>
<g data-key="mline" data-only="1"><line x1="120" y1="157.25" x2="790" y2="157.25" stroke="#5E5850" stroke-width="2.4" stroke-dasharray="8 5"/><text x="798" y="162.25" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">орташа 4,25</text></g>
<g data-key="l_t" data-only="1"><line x1="120" y1="223.15" x2="790" y2="21.24" stroke="#3576C0" stroke-width="3"/><text x="798" y="26.24" font-size="13" fill="#2A5E9B" text-anchor="start" font-weight="700">жасы 10 жыл</text><line x1="120" y1="269.89" x2="790" y2="67.98" stroke="#73B222" stroke-width="3"/><text x="798" y="72.98" font-size="13" fill="#5F9420" text-anchor="start" font-weight="700">жасы 20 жыл</text><line x1="120" y1="316.63" x2="790" y2="114.72" stroke="#8F7406" stroke-width="3"/><text x="798" y="119.72" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">жасы 30 жыл</text></g>
<g data-key="l_s" data-only="1"><line x1="120" y1="297" x2="664.38" y2="17.5" stroke="#3576C0" stroke-width="2.6" stroke-dasharray="8 5"/><text x="670.38" y="21.5" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">10 жыл</text><line x1="120" y1="340" x2="748.12" y2="17.5" stroke="#73B222" stroke-width="2.6" stroke-dasharray="8 5"/><text x="754.12" y="21.5" font-size="12" fill="#5F9420" text-anchor="start" font-weight="700">20 жыл</text><line x1="120" y1="383" x2="790" y2="39" stroke="#8F7406" stroke-width="2.6" stroke-dasharray="8 5"/><text x="798" y="44" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">жасы 30 жыл</text></g>
<g data-key="p_o" data-only="1"><line x1="351.25" y1="168" x2="391.25" y2="168" stroke="#5E5850" stroke-width="4"/><line x1="518.75" y1="168" x2="558.75" y2="168" stroke="#5E5850" stroke-width="4"/><line x1="183.75" y1="110.67" x2="223.75" y2="110.67" stroke="#5E5850" stroke-width="4"/><line x1="686.25" y1="182.33" x2="726.25" y2="182.33" stroke="#5E5850" stroke-width="4"/></g>
<g data-key="s_m" data-only="1"><line x1="371.25" y1="157.25" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="157.25" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="157.25" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="157.25" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="s_t" data-only="1"><line x1="371.25" y1="147.43" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="96.96" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="291.39" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="93.22" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="s_s" data-only="1"><line x1="371.25" y1="168" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="82" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="340" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="39" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="s_o" data-only="1"><line x1="371.25" y1="168" x2="371.25" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="538.75" y1="168" x2="538.75" y2="125" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="203.75" y1="110.67" x2="203.75" y2="297" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/><line x1="706.25" y1="182.33" x2="706.25" y2="82" stroke="#C30B0A" stroke-width="2.6" stroke-dasharray="5 4"/></g>
<g data-key="dots"><circle cx="371.2" cy="125.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="371.25" y="129.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="538.8" cy="125.0" r="11" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.6"/><text x="538.75" y="129.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="203.8" cy="297.0" r="11" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.6"/><text x="203.75" y="301.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="706.2" cy="82.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.6"/><text x="706.25" y="86.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g>
<g data-key="f_sst" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{SST} = 0{,}75^2 + 0{,}75^2 + 3{,}25^2 + 1{,}75^2 = 14{,}75 \qquad \text{тұрақтының MSE} = 3{,}6875"></div></foreignObject></g>
<g data-key="f_sse" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\text{SSE} = \tfrac{144 + 225 + 9 + 36}{529} = \tfrac{18}{23} \approx 0{,}783"></div></foreignObject></g>
<g data-key="f_r2" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="R^2 = 1 - \dfrac{\text{SSE}}{\text{SST}} = 1 - \dfrac{0{,}783}{14{,}75} = 0{,}947"></div></foreignObject></g>
<g data-key="f_s" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="R^2_{\text{бастапқы}} = 1 - \dfrac{4}{14{,}75} = 0{,}729"></div></foreignObject></g>
<g data-key="f_o" data-only="1"><foreignObject x="40" y="382" width="880" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="R^2_{\text{қалғандар орташасы}} = 1 - \dfrac{26{,}22}{14{,}75} = -0{,}778"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axes dots mline s_m sq_m f_sst" data-focus="sq_m f_sst">
      <div class="step-kicker">1-қадам · база</div>
      <h4>Алдымен белгілерсіз модель</h4>
      <p>Ең қарапайым модель ауданға да, жасқа да қарамайды, бәріне орташа бағамен жауап береді: 4,25 млн деңгейіндегі көлденең түзу. Сұр квадраттар одан ауытқуларға салынған, олардың қосындысы SST (total sum of squares) <span class="math-inline" data-tex="= 14{,}75"></span>.</p>
<p>Қосындының төрттен үшіне жуығын үшінші пәтер береді: ол 1 млн тұрады, орташадан 3,25-ке арзан. Мұндай тұрақтының MSE мәні <span class="math-inline" data-tex="3{,}6875"></span> бағалардың дисперсиясына тең.</p>
    </div>
    <div class="step-panel" data-on="axes dots l_t s_t sq_t f_sse" data-focus="sq_t f_sse">
      <div class="step-kicker">2-қадам · регрессия</div>
      <h4>Регрессия қалдықтарының квадраттары</h4>
      <p>Оқытылған регрессия түзулеріне салынған сондай квадраттар, олардың қосындысы SSE <span class="math-inline" data-tex="= 18/23 \approx 0{,}783"></span>. Сұр квадраттардың қасында олар әрең көрінеді.</p>
    </div>
    <div class="step-panel" data-on="axes dots mline sq_m0 l_t sq_t0 f_r2" data-focus="f_r2">
      <div class="step-kicker">3-қадам · R²</div>
      <h4>R²: модель шашыраудың қандай үлесін жойды</h4>
      <p>Регрессия квадраттардың жалпы ауданының <span class="math-inline" data-tex="0{,}783 / 14{,}75 = 5{,}3\,\%"></span> бөлігін қалдырды, демек, <span class="math-inline" data-tex="94{,}7\,\%"></span> бөлігін жойды. Бұл <span class="math-inline" data-tex="R^2"></span> детерминация коэффициенті.</p>
<p><span class="math-inline" data-tex="R^2"></span> өлшем бірлігіне тәуелді емес: миллионмен де, рубльмен де бірдей сан шығады. <span class="math-inline" data-tex="R^2 = 0"></span> болса, модель «орташа бағадан артық емес», <span class="math-inline" data-tex="R^2 = 1"></span> болса, түзулер барлық нүкте арқылы өтеді. Қатенің рубльмен қаншалықты үлкен екенін <span class="math-inline" data-tex="R^2"></span> көрсетпейді.</p>
    </div>
    <div class="step-panel" data-on="axes dots l_s s_s sq_s f_s" data-focus="l_s sq_s f_s">
      <div class="step-kicker">4-қадам · бастапқы</div>
      <h4>Бастапқы салмақтары бар түзулер</h4>
      <p>Үзік түзулер <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span> бастапқы салмақтары бар модельді көрсетеді, пішіндер туралы мақалада градиенттік түсу осылардан басталған. Олар оқытылған түзулерден тігірек, әр нүкте өз түзуінен дәл 1 млн қашықтықта: төрт бірлік квадрат, SSE <span class="math-inline" data-tex="= 4"></span>.</p>
<p><span class="math-inline" data-tex="R^2 = 0{,}729"></span>, пішіндер туралы мақаладағы санның өзі: тіпті осы салмақтар да шашыраудың төрттен үшіне жуығын жояды. Оқытудан кейін <span class="math-inline" data-tex="R^2"></span> 0,947-ге дейін өсті.</p>
    </div>
    <div class="step-panel" data-on="axes dots mline p_o s_o sq_o f_o" data-focus="sq_o f_o">
      <div class="step-kicker">5-қадам · нөлден төмен</div>
      <h4>R² теріс те болады</h4>
      <p>Сұр сызықшалар пәтердің өзін көрсетпеген «орташа баға моделін» білдіреді: ол әр пәтерге қалған үшеуінің орташасымен жауап береді. Үшінші пәтерге <span class="math-inline" data-tex="(5 + 5 + 6)/3 = 5{,}33"></span> дейді, ал ол 1 тұрады. Болжам әр пәтерден алшақтай түседі, сондықтан квадраттар бірінші қадамдағы сұр квадраттардан үлкен болады: <span class="math-inline" data-tex="26{,}22"></span>.</p>
<p><span class="math-inline" data-tex="R^2 = -0{,}778"></span>. Жаңа деректерде модель сол деректердің орташасынан нашар болуы мүмкін: эталон ретінде модель біле алмайтын орташа мән алынады. Регрессияның өзінде де солай болады, бұл туралы 5-бөлімде айтылады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


<p>
  Барлық модель бір кестеде. Қалған үшеуінің орташа бағасы мен бастапқы салмақтар сол пәтерлердің өзінде есептелген:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Модель</th><th>MAE</th><th>RMSE</th><th><span class="math-inline" data-tex="R^2"></span></th></tr>
  <tr><td>қалған үшеуінің орташа бағасы</td><td>2,167</td><td>2,560</td><td>−0,778</td></tr>
  <tr><td>бастапқы салмақтар <span class="math-inline" data-tex="w = (2, -1)"></span>, <span class="math-inline" data-tex="b = 1"></span></td><td>1,000</td><td>1,000</td><td>0,729</td></tr>
  <tr><td>оқытылған регрессия</td><td>0,391</td><td>0,442</td><td>0,947</td></tr>
</table></div>


<p>
  <span class="math-inline" data-tex="R^2"></span> формуласын MSE арқылы жазуға болады: <span class="math-inline" data-tex="R^2 = 1 - \text{MSE} / \text{Var}(y)"></span>, мұндағы <span class="math-inline" data-tex="\text{Var}(y)"></span> есептеу жүргізілетін деректердегі нақты жауаптардың шашырауын білдіреді. Осыдан мынадай қиындық шығады: бір модель бірдей MSE-мен әртүрлі деректерде әртүрлі <span class="math-inline" data-tex="R^2"></span> алады. MSE 0,196, бағалардың дисперсиясы 3,69 болғанда 0,947 шығады. Таңдамадағы бағалар азырақ шашырап, дисперсия 0,5 болса, дәл сол MSE 0,61 берер еді. Сондықтан <span class="math-inline" data-tex="R^2"></span> мәндерін тек бірдей деректерде салыстырады.
</p>

<p>
  sklearn-де <code>r2_score(y_true, y_pred)</code> симметриялы емес: алдымен нақты жауаптар, содан кейін болжам беріледі. Ретін шатастырсаңыз, эталон болжамдардың орташасы болып кетеді де, басқа сан шығады.
</p>


## 5-бөлім. Әділ тексеру

<p>
  Жоғарыдағы барлық сан регрессия салмақтарын таңдаған төрт пәтердің өзінде есептелген. Оны классификация метрикалары туралы мақаладағыдай әділ тексерейік: әр пәтерді қалған үшеуінде оқытылған регрессия болжайды (leave-one-out).
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Қалған үшеуі арқылы өтетін жазықтық (<span class="math-inline" data-tex="a"></span>: аудан, <span class="math-inline" data-tex="g"></span>: жас)</th><th>Бағасы</th><th>Онсыз алынған болжам</th><th>Қалдық</th><th>Оны көргендегі болжам</th></tr>
  <tr><td>1</td><td><span class="math-inline" data-tex="1{,}5 \cdot a - 0{,}5 \cdot g + 1"></span></td><td>5</td><td>3,5</td><td>+1,5</td><td>4,478</td></tr>
  <tr><td>2</td><td><span class="math-inline" data-tex="1{,}2 \cdot a - 1{,}4 \cdot g + 4"></span></td><td>5</td><td>6,2</td><td>−1,2</td><td>5,652</td></tr>
  <tr class="hl"><td>3</td><td><span class="math-inline" data-tex="0 \cdot a + 1 \cdot g + 4"></span></td><td>1</td><td>7,0</td><td>−6,0</td><td>1,130</td></tr>
  <tr><td>4</td><td><span class="math-inline" data-tex="0 \cdot a - 2 \cdot g + 7"></span></td><td>6</td><td>3,0</td><td>+3,0</td><td>5,739</td></tr>
</table></div>


<p>
  Модельдің үш параметрі бар: екі салмақ және бос мүше. Жазықтық үш нүкте арқылы дәл өтеді, сондықтан кестедегі әр регрессия өзінің үш пәтерінде бір рубльге де қателеспейді. Төртіншісінде қате пайда болады. Ескі үйдегі жалғыз үшінші пәтерді алып тастасақ, қалған үйлердің бәрі жаңарақ, олардан «үй неғұрлым ескі болса, соғұрлым қымбат» деген қорытынды шығады: он жылға <span class="math-inline" data-tex="+1"></span> млн. Мұндай жазықтық бағасы 1 болатын үшінші пәтерге 7 млн береді.
</p>

<p>
  Әділ метрикалар: MAE 2,925, RMSE 3,49, <span class="math-inline" data-tex="R^2 = -2{,}30"></span>. Бұл қалған үшеуінің орташа бағасынан да нашар (<span class="math-inline" data-tex="R^2 = -0{,}78"></span>). Оқыту деректерінде <span class="math-inline" data-tex="R^2 = 0{,}947"></span> болған. Айырма жазықтықтың бесінші пәтерді қалай болжайтынын емес, осы төрт нүктеге қаншалықты жақсы түскенін көрсетеді.
</p>

<p>
  Төрт пәтер шеткі жағдай, бірақ оқыту деректері мен жаңа деректердің арасында айырма әрқашан болады, бір параметрге келетін объект неғұрлым аз болса, ол соғұрлым үлкен. Біздің пәтерлер сияқты құрылған синтетикалық пәтерлер, оған қоса 0,8 млн шу; 200 қайталаудың орташасы:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Оқытудағы пәтер саны</th><th><span class="math-inline" data-tex="R^2"></span>, сол пәтерлерде</th><th><span class="math-inline" data-tex="R^2"></span>, жаңаларында</th><th>MAE, сол пәтерлерде</th><th>MAE, жаңаларында</th></tr>
  <tr><td>4</td><td>0,932</td><td>0,495</td><td>0,284</td><td>1,205</td></tr>
  <tr><td>10</td><td>0,907</td><td>0,844</td><td>0,527</td><td>0,754</td></tr>
  <tr><td>40</td><td>0,894</td><td>0,881</td><td>0,610</td><td>0,662</td></tr>
  <tr><td>400</td><td>0,890</td><td>0,889</td><td>0,635</td><td>0,641</td></tr>
</table></div>


<p>
  400 пәтерде оқыту және жаңа деректердегі метрикалар бірдей дерлік, төрт пәтерде олар бірнеше есе ерекшеленеді. Сызықтық регрессия үшін кейде белгілер саны <span class="math-inline" data-tex="p"></span> үшін айып салатын түзетілген <span class="math-inline" data-tex="R^2"></span> есептеледі: <span class="math-inline" data-tex="1 - (1 - R^2)\frac{n - 1}{n - p - 1}"></span>. Бізде <span class="math-inline" data-tex="1 - 0{,}053 \cdot 3/1 = 0{,}84"></span>. Бұл түзету ғана, ол тексерудің орнын баспайды: әділ <span class="math-inline" data-tex="R^2"></span> мұнда теріс.
</p>


## 6-бөлім. Салыстырмалы қателер: MAPE және WAPE

<p>
  1 млн-дық қате 1 млн тұратын пәтер мен 6 млн тұратын пәтер үшін әртүрлі сезіледі. Салыстырмалы қате қалдықтың модулін нақты жауапқа бөледі:
</p>

<div class="math-display" data-tex="\text{MAPE} = \frac{1}{n}\sum_i \frac{|y_i - \hat y_i|}{|y_i|}"></div>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Бағасы</th><th><span class="math-inline" data-tex="|e|"></span>, оқытылған</th><th><span class="math-inline" data-tex="|e| / y"></span></th><th><span class="math-inline" data-tex="|e|"></span>, бастапқы</th><th><span class="math-inline" data-tex="|e| / y"></span></th></tr>
  <tr><td>1</td><td>5</td><td>0,522</td><td>10,4 %</td><td>1</td><td>20,0 %</td></tr>
  <tr><td>2</td><td>5</td><td>0,652</td><td>13,0 %</td><td>1</td><td>20,0 %</td></tr>
  <tr class="hl"><td>3</td><td>1</td><td>0,130</td><td>13,0 %</td><td>1</td><td>100,0 %</td></tr>
  <tr><td>4</td><td>6</td><td>0,261</td><td>4,3 %</td><td>1</td><td>16,7 %</td></tr>
  <tr><td><b>MAPE</b></td><td></td><td></td><td><b>10,2 %</b></td><td></td><td><b>39,2 %</b></td></tr>
  <tr><td><b>WAPE</b></td><td>17</td><td>1,565</td><td><b>9,2 %</b></td><td>4</td><td><b>23,5 %</b></td></tr>
</table></div>


<p>
  Оқытылған регрессияның MAPE мәні 10,2 %. Бастапқы салмақтарда барлық қате 1 млн, бірақ MAPE 39,2 %: 1 млн тұратын, болжамы 0 болған үшінші пәтер 100 % береді, қалғандары 17–20 %-дан. MAPE-нің белгілі үш кемшілігі бар.
</p>

<ul>
  <li><b>Жауаптардағы нөл.</b> Баға көрсетілмей, 0 деп жазылса, MAPE шексіз болады. Бұл жағдайда sklearn-дегі <code>mean_absolute_percentage_error</code> өте кіші санға бөліп, орасан үлкен мән қайтарады.</li>
  <li><b>Арзан объектілердің салмағы.</b> MAPE 1 млн-дық пәтерді 6 млн-дық пәтерден алты есе маңызды деп санайды. Біздің бағаларда MAPE бойынша ең жақсы тұрақты болжам 1 млн, яғни ең арзан пәтердің бағасы: қалған үш пәтердегі қате пайызбен есептегенде осы пәтердегі қатеден арзанға түседі. Мұны 7-бөлімдегі интерактивтен көруге болады.</li>
  <li><b>Симметриялы еместігі.</b> Кем бағалаудың құны 100 %-дан аспайды (болжам 0), ал артық бағалау шектелмеген. Сондықтан MAPE бойынша оқытылған модель болжамдарды төмендетеді.</li>
</ul>

<p>
  WAPE (weighted absolute percentage error) қателер модульдерінің қосындысын жауаптардың қосындысына бөледі: <span class="math-inline" data-tex="\text{WAPE} = \sum |e_i| / \sum |y_i| = 1{,}565 / 17 = 9{,}2\,\%"></span>. Бұл орташа бағаға бөлінген MAE. Оны нөлдік жауаптар болғанда да есептеуге болады, әр пәтердің үлесі рубльмен алынған қатеге пропорционал. WAPE-ні әдетте есепке пайыз керек болғанда алады: бағалау жалпы алғанда неше пайызға қателеседі.
</p>


## 7-бөлім. Кем бағалау мен артық бағалаудың құны әртүрлі болғанда

<p>
  MAE мен RMSE жоғары және төмен қателерге бірдей айып салады. Кейде бір жағы қымбатырақ. Банк пәтерді кепіл ретінде бағалайды: баға нақты құннан жоғары болса, кепілді сатқанда ақша қайтпайды, ал төмен болса, клиент кішірек несие алады. Мұнда артық бағалау әлдеқайда қымбат.
</p>

<p>
  Бұл үшін 0 мен 1 аралығындағы <span class="math-inline" data-tex="\tau"></span> параметрі бар квантиль шығыны (pinball loss) қолданылады:
</p>

<div class="math-display" data-tex="L_\tau(e) = \begin{cases} \tau \cdot e, &amp; e \ge 0 \ \text{(кем бағалау)} \\ (\tau - 1) \cdot e, &amp; e &lt; 0 \ \text{(артық бағалау)} \end{cases}"></div>

<p>
  <span class="math-inline" data-tex="\tau = 0{,}1"></span> болғанда артық бағаланған миллионның құны <span class="math-inline" data-tex="0{,}9"></span>, ал кем бағаланған миллионның құны <span class="math-inline" data-tex="0{,}1"></span>, тоғыз есе арзан. Ең жақсы тұрақты бағалардың 10-процентилі болады: біздің төрт пәтерде бұл 1 млн. <span class="math-inline" data-tex="\tau = 0{,}75"></span> болғанда 5-тен 6-ға дейінгі кез келген сан, <span class="math-inline" data-tex="\tau = 0{,}9"></span> болғанда 6. <span class="math-inline" data-tex="\tau = 0{,}5"></span> болғанда шығын модульдің жартысына тең, сондықтан медиана шығады.
</p>

<p>
  Квантиль шығыны бойынша оқытылған модель орташа бағаны емес, ұқсас пәтерлердің <span class="math-inline" data-tex="\tau"></span> үлесі одан төмен болатын бағаны болжайды. <span class="math-inline" data-tex="\tau = 0{,}1"></span> және <span class="math-inline" data-tex="\tau = 0{,}9"></span> мәндері бар осындай екі модель бағалардың 80 %-ы түсетін аралықты береді. sklearn-де бұл <code>QuantileRegressor</code> және <code>loss="quantile"</code>, <code>alpha=0.9</code> параметрлері бар <code>GradientBoostingRegressor</code>, ал мұндай модельдерді <code>mean_pinball_loss</code> функциясымен бағалайды.
</p>


<div class="dt-live" id="qLive">
  <div class="dt-live-head"><strong>Интерактив: MAPE мен квантиль шығыны ең жақсы болжамды жылжытады</strong>
    <p>c тұрақтысын, яғни төрт пәтерге ортақ болжамды жылжытыңыз. Қисық әр c үшін метриканы көрсетеді, көк нүкте оның минимумын белгілейді.</p></div>
  <div class="thr-fig"><svg id="qLiveSvg" viewBox="0 0 600 330" role="img" aria-label="Тұрақты болжам метрикасының c мәніне тәуелділігі"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="rm-modes"><button type="button" data-m="mae" aria-pressed="false">MAE</button><button type="button" data-m="mape" aria-pressed="true">MAPE</button><button type="button" data-m="q" aria-pressed="false">квантиль</button></div>
      <div class="dt-control" data-qbox><label for="qLiveQ"><span>τ квантилі</span><output id="qLiveQv">0,90</output></label>
        <input id="qLiveQ" type="range" min="0.05" max="0.95" step="0.05" value="0.9"></div>
      <div class="dt-control"><label for="qLiveC"><span>c тұрақтысы, млн</span><output id="qLiveCv">3</output></label>
        <input id="qLiveC" type="range" min="0" max="8" step="0.05" value="3"></div>
      <div class="dt-presets"><button type="button" data-alt="0" aria-pressed="true">бағалар сол күйінде</button><button type="button" data-alt="1" aria-pressed="false">3-пәтердің бағасы жоқ: 0</button></div>
    </div>
    <div class="dt-metrics" style="grid-column: span 2">
      <div class="dt-metric"><span id="qLiveName">—</span><strong id="qLiveVal">—</strong></div>
      <div class="dt-metric"><span>ең жақсы c</span><strong id="qLiveBest">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>бағалардың орташасы мен медианасы</span><strong id="qLiveMm">—</strong></div>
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
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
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
  var NAMES = {mse: 'MSE', mae: 'MAE', mape: 'MAPE', q: 'квантиль шығыны'};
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
    svg.appendChild(el('text', {x: sx(top), y: 30, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'пәтер бағалары, млн'));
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
      svg.appendChild(el('text', {x: 300, y: 190, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: '#9C0908'}, 'MAPE анықталмаған: бағалардың бірі нөл'));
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
    document.getElementById('qLiveName').textContent = NAMES[mode] + ' осы c мәнінде';
    document.getElementById('qLiveVal').textContent = finite ? fmtv(metric(y, c)) : '∞';
    document.getElementById('qLiveBest').textContent = !finite ? '—' : (hi - lo < 0.05 ? fmt((lo + hi) / 2, 2) : 'аралығы ' + fmt(lo, 2) + ' – ' + fmt(hi, 2));
    document.getElementById('qLiveMm').textContent = 'орташа ' + fmt(mean, 2) + ', медиана ' + fmt(med, 2);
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
  MAPE режимінде ең жақсы тұрақты 1 млн, яғни ең арзан пәтердің бағасы. «Бағасы жоқ» батырмасы үшінші пәтерге 0 қояды: MAPE анықталмай қалады, ал MAE мен квантиль шығыны әдеттегідей есептеледі.
</p>


## 8-бөлім. Қалдықтар графиктері

<p>
  Бір сан модельдің қай жерде қателесетінін көрсетпейді. 20-дан 100 м²-ге дейінгі синтетикалық пәтерлерді алайық. Оларда баға ауданға түзу сызықпен тәуелді емес: шағын студиялар мен үлкен пәтерлер түзу болжайтын бағадан қымбатырақ. Шу 0,8 млн, сондықтан ешбір модель шамамен 0,8-ден төмен RMSE ала алмайды. Екі регрессия да 300 пәтерде оқытылып, 20 000 пәтерде тексерілген.
</p>


<div class="cm-fig"><svg viewBox="0 0 760 330" role="img" aria-label="Сызықтық регрессия қалдықтарының ауданға тәуелділігі"><rect x="0" y="0" width="760" height="330" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/><rect x="70" y="50" width="300" height="200" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="70" y="36" font-size="14" fill="#111111" text-anchor="start" font-weight="700">аудан мен жас</text><text x="370" y="36" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">MAE 1,18, R² 0,71</text><line x1="70" y1="150" x2="370" y2="150" stroke="#5E5850" stroke-width="1.2"/><circle cx="193.0" cy="189.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="125.1" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="209.9" cy="147.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="281.1" cy="146.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="263.5" cy="144.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="108.2" cy="75.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="359.9" cy="91.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="285.6" cy="207.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="247.4" cy="201.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="344.1" cy="102.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="344.5" cy="102.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="159.2" cy="174.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="165.6" cy="183.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="313.4" cy="122.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="297.2" cy="147.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="119.5" cy="128.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="350.9" cy="85.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="255.6" cy="157.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="171.6" cy="180.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="161.9" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="321.6" cy="160.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="119.1" cy="101.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="224.9" cy="177.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="157.4" cy="156.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="325.0" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="289.0" cy="175.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="184.8" cy="162.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="114.6" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="125.1" cy="133.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="344.5" cy="85.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="331.0" cy="110.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="219.6" cy="168.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="148.4" cy="168.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="116.9" cy="124.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="276.6" cy="185.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="199.8" cy="183.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="157.0" cy="194.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="256.8" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="287.5" cy="196.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="305.5" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="255.6" cy="149.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="320.1" cy="105.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="201.2" cy="179.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="302.9" cy="137.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="309.6" cy="131.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="286.8" cy="129.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="175.0" cy="170.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="200.5" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="132.6" cy="152.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="148.8" cy="135.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="170.9" cy="182.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="310.8" cy="97.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="332.9" cy="110.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="101.9" cy="96.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="249.6" cy="169.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="365.9" cy="67.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="254.5" cy="158.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="301.4" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="359.5" cy="101.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="124.4" cy="101.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="144.2" cy="164.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="212.9" cy="164.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="117.6" cy="133.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="252.6" cy="195.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="201.6" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="328.4" cy="113.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="240.2" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="172.0" cy="142.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="106.8" cy="130.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="303.6" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="167.1" cy="153.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="193.8" cy="172.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="205.4" cy="186.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="334.0" cy="126.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="107.5" cy="120.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="184.8" cy="189.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="279.2" cy="171.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="240.2" cy="180.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="109.4" cy="127.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="224.1" cy="183.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="266.9" cy="153.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="166.0" cy="182.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="338.1" cy="134.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="137.1" cy="160.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="304.0" cy="170.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="247.4" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="85.0" cy="95.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="214.8" cy="166.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="140.9" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="157.0" cy="197.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="92.9" cy="103.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="251.9" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="115.4" cy="187.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="196.4" cy="165.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="115.8" cy="153.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="188.1" cy="183.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="209.5" cy="206.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="159.2" cy="139.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="83.1" cy="99.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="155.5" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="219.6" cy="179.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="146.5" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="238.4" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="87.6" cy="63.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="266.1" cy="200.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="221.5" cy="144.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="276.6" cy="138.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="280.4" cy="185.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="101.5" cy="124.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="348.6" cy="141.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="126.2" cy="146.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="286.4" cy="136.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="82.0" cy="88.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="95.5" cy="112.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="239.9" cy="179.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="249.6" cy="186.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="202.8" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="302.5" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="151.0" cy="172.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="94.8" cy="107.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="311.1" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="178.8" cy="123.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="285.6" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="129.2" cy="144.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="350.9" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="325.0" cy="106.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="175.4" cy="187.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="221.1" cy="188.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="289.4" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="348.2" cy="79.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="184.4" cy="162.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="161.5" cy="168.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="297.6" cy="147.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="191.5" cy="178.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="332.9" cy="119.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="234.2" cy="189.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="201.2" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="216.6" cy="169.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="113.5" cy="138.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="244.8" cy="193.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="340.8" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="303.2" cy="158.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="225.2" cy="186.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="208.4" cy="180.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="221.5" cy="161.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="251.1" cy="192.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="237.6" cy="187.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="143.9" cy="146.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="263.5" cy="183.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="218.1" cy="177.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="131.5" cy="150.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="353.9" cy="91.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="173.9" cy="195.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="330.6" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="191.5" cy="150.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="239.5" cy="177.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="156.2" cy="176.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="270.6" cy="159.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="320.9" cy="137.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="282.2" cy="157.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="307.8" cy="147.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="361.4" cy="84.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="114.2" cy="174.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="141.6" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="108.6" cy="74.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="321.2" cy="171.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="120.6" cy="108.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="170.1" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="316.8" cy="111.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="161.5" cy="181.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="336.6" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="99.2" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="205.4" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="286.4" cy="170.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="112.4" cy="97.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="95.5" cy="117.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="102.6" cy="69.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="294.6" cy="165.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="163.4" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="199.8" cy="137.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="338.9" cy="102.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="130.4" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="84.2" cy="77.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="276.2" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="272.1" cy="170.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="354.6" cy="131.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="352.4" cy="97.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="367.0" cy="79.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="73.0" cy="59.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="107.1" cy="114.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="176.5" cy="179.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="84.2" cy="109.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="76.8" cy="94.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="149.5" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="122.5" cy="122.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="302.1" cy="180.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="316.4" cy="94.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="355.4" cy="92.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="174.6" cy="164.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="255.3" cy="202.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="88.4" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="254.5" cy="189.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="110.5" cy="97.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="262.4" cy="172.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="294.6" cy="127.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="335.5" cy="129.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="243.2" cy="169.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="190.0" cy="171.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="180.6" cy="170.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="113.5" cy="134.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="102.2" cy="76.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="97.8" cy="126.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="105.6" cy="113.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="320.9" cy="112.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="289.4" cy="173.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="140.1" cy="127.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="213.2" cy="149.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="93.6" cy="116.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="250.8" cy="187.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="240.6" cy="170.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="301.0" cy="156.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="259.0" cy="185.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="348.6" cy="85.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="313.8" cy="134.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="88.0" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="122.1" cy="116.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="127.8" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="283.4" cy="191.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="334.0" cy="134.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="181.0" cy="191.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="71.1" cy="90.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="106.8" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="160.8" cy="173.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="204.6" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="331.4" cy="129.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="166.8" cy="160.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="354.2" cy="84.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="89.1" cy="87.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="70.4" cy="78.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="82.8" cy="90.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="237.6" cy="194.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="254.5" cy="146.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="242.5" cy="183.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="131.1" cy="131.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="190.8" cy="166.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="96.6" cy="89.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="74.1" cy="109.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="273.2" cy="151.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="238.8" cy="174.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="227.1" cy="185.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="284.1" cy="173.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="263.5" cy="155.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="102.6" cy="108.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="135.6" cy="131.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="159.6" cy="173.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="290.9" cy="182.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="118.8" cy="146.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="301.8" cy="166.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="158.9" cy="159.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><path d="M79.4 91.1 L98.1 111.4 L116.9 131.8 L135.6 146.1 L154.4 160.4 L173.1 169.0 L191.9 175.3 L210.6 178.6 L229.4 179.3 L248.1 175.9 L266.9 169.0 L285.6 160.4 L304.4 146.7 L323.1 130.6 L341.9 113.2 L360.6 90.9" fill="none" stroke="#3576C0" stroke-width="3.2"/><text x="64" y="254" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−4</text><text x="64" y="204" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−2</text><text x="64" y="154" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="64" y="104" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">2</text><text x="64" y="54" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">4</text><text x="70" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><text x="145" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="220" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">60</text><text x="295" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">80</text><text x="370" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><text x="220" y="286" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">ауданы, м²</text><rect x="440" y="50" width="300" height="200" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="440" y="36" font-size="14" fill="#111111" text-anchor="start" font-weight="700">оған қоса аудан²</text><text x="740" y="36" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">MAE 0,64, R² 0,91</text><line x1="440" y1="150" x2="740" y2="150" stroke="#5E5850" stroke-width="1.2"/><circle cx="563.0" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="495.1" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="579.9" cy="120.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="651.1" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="633.5" cy="125.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="478.2" cy="99.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="729.9" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="655.6" cy="197.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="617.4" cy="177.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="714.1" cy="138.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="714.5" cy="138.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="529.2" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="535.6" cy="168.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="683.4" cy="131.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="667.2" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="489.5" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="720.9" cy="128.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="625.6" cy="134.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="541.6" cy="162.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="531.9" cy="130.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="691.6" cy="175.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="489.1" cy="116.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="594.9" cy="150.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="527.4" cy="146.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="695.0" cy="166.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="659.0" cy="167.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="554.8" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="484.6" cy="177.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="495.1" cy="143.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="714.5" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="701.0" cy="133.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="589.6" cy="141.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="518.4" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="486.9" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="646.6" cy="170.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="569.8" cy="158.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="527.0" cy="183.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="626.8" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="657.5" cy="187.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="675.5" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="625.6" cy="127.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="690.1" cy="119.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="571.2" cy="153.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="672.9" cy="138.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="679.6" cy="136.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="656.8" cy="120.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="545.0" cy="151.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="570.5" cy="118.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="502.6" cy="156.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="518.8" cy="130.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="540.9" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="680.8" cy="104.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="702.9" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="471.9" cy="126.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="619.6" cy="146.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="735.9" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="624.5" cy="136.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="671.4" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="729.5" cy="153.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="494.4" cy="111.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="514.2" cy="160.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="582.9" cy="137.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="487.6" cy="148.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="622.6" cy="172.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="571.6" cy="139.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="698.4" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="610.2" cy="140.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="542.0" cy="125.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="476.8" cy="155.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="673.6" cy="149.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="537.1" cy="137.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="563.8" cy="148.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="575.4" cy="161.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="704.0" cy="152.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="477.5" cy="145.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="554.8" cy="168.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="649.2" cy="158.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="610.2" cy="154.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="479.4" cy="150.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="594.1" cy="156.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="636.9" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="536.0" cy="166.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="708.1" cy="164.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="507.1" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="674.0" cy="171.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="617.4" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="455.0" cy="143.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="584.8" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="510.9" cy="141.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="527.0" cy="186.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="462.9" cy="143.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="621.9" cy="120.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="485.4" cy="204.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="566.4" cy="140.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="485.8" cy="170.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="558.1" cy="160.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="579.5" cy="180.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="529.2" cy="128.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="453.1" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="525.5" cy="125.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="589.6" cy="152.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="516.5" cy="139.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="608.4" cy="140.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="457.6" cy="107.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="636.1" cy="182.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="591.5" cy="116.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="646.6" cy="124.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="650.4" cy="173.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="471.5" cy="155.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="718.6" cy="181.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="496.2" cy="154.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="656.4" cy="127.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="452.0" cy="138.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="465.5" cy="148.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="609.9" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="619.6" cy="162.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="572.8" cy="143.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="672.5" cy="165.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="521.0" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="464.8" cy="144.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="681.1" cy="132.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="548.8" cy="103.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="655.6" cy="134.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="499.2" cy="151.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="720.9" cy="167.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="695.0" cy="124.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="545.4" cy="167.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="591.1" cy="161.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="659.4" cy="171.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="718.2" cy="119.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="554.4" cy="140.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="531.5" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="667.6" cy="144.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="561.5" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="702.9" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="604.2" cy="162.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="571.2" cy="117.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="586.6" cy="141.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="483.5" cy="158.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="614.8" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="710.8" cy="187.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="673.2" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="595.2" cy="159.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="578.4" cy="153.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="591.5" cy="133.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="621.1" cy="170.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="607.6" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="513.9" cy="143.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="633.5" cy="163.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="588.1" cy="149.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="501.5" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="723.9" cy="137.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="543.9" cy="176.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="700.6" cy="157.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="561.5" cy="126.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="609.5" cy="151.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="526.2" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="640.6" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="690.9" cy="151.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="652.2" cy="146.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="677.8" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="731.4" cy="138.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="484.2" cy="193.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="511.6" cy="175.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="478.6" cy="97.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="691.2" cy="187.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="490.6" cy="121.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="540.1" cy="126.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="686.8" cy="122.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="531.5" cy="168.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="706.6" cy="149.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="469.2" cy="153.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="575.4" cy="152.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="656.4" cy="161.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="482.4" cy="118.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="465.5" cy="152.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="472.6" cy="98.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="664.6" cy="162.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="533.4" cy="129.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="569.8" cy="112.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="708.9" cy="132.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="500.4" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="454.2" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="646.2" cy="155.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="642.1" cy="154.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="724.6" cy="178.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="722.4" cy="141.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="737.0" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="443.0" cy="121.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="477.1" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="546.5" cy="160.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="454.2" cy="157.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="738.5" cy="103.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="446.8" cy="150.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="519.5" cy="132.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="492.5" cy="134.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="672.1" cy="180.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="686.4" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="725.4" cy="140.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="544.6" cy="146.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="625.2" cy="180.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="458.4" cy="149.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="624.5" cy="166.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="480.5" cy="119.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="632.4" cy="152.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="664.6" cy="122.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="705.5" cy="155.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="613.2" cy="144.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="560.0" cy="148.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="550.6" cy="150.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="483.5" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="472.2" cy="105.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="467.8" cy="159.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="475.6" cy="140.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="690.9" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="659.4" cy="165.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="510.1" cy="126.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="583.2" cy="122.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="463.6" cy="154.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="620.8" cy="164.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="610.6" cy="145.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="671.0" cy="156.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="629.0" cy="164.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="718.6" cy="125.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="683.8" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="458.0" cy="165.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="492.1" cy="128.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="497.8" cy="134.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="653.4" cy="181.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="704.0" cy="160.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="551.0" cy="169.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="441.1" cy="153.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="476.8" cy="130.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="530.8" cy="160.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="574.6" cy="137.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="701.4" cy="151.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="536.8" cy="144.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="724.2" cy="130.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="459.1" cy="130.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="440.4" cy="142.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="452.8" cy="139.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="607.6" cy="169.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="624.5" cy="123.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="612.5" cy="157.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="501.1" cy="135.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="560.8" cy="142.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="466.6" cy="124.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="444.1" cy="169.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="643.2" cy="135.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="608.8" cy="148.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="597.1" cy="159.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="654.1" cy="162.2" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="633.5" cy="136.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="472.6" cy="137.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="505.6" cy="133.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="529.6" cy="161.8" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="660.9" cy="176.0" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="488.8" cy="161.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="671.8" cy="167.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><circle cx="528.9" cy="147.5" r="2.2" fill="#A8A296" fill-opacity="0.55"/><path d="M449.4 144.9 L468.1 145.1 L486.9 148.3 L505.6 148.4 L524.4 151.1 L543.1 151.1 L561.9 151.7 L580.6 152.1 L599.4 152.7 L618.1 152.2 L636.9 150.9 L655.6 150.8 L674.4 148.7 L693.1 146.8 L711.9 146.6 L730.6 144.2" fill="none" stroke="#C29E08" stroke-width="3.2"/><text x="434" y="254" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−4</text><text x="434" y="204" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">−2</text><text x="434" y="154" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">0</text><text x="434" y="104" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">2</text><text x="434" y="54" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">4</text><text x="440" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><text x="515" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">40</text><text x="590" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">60</text><text x="665" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">80</text><text x="740" y="266" font-size="11" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><text x="590" y="286" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">ауданы, м²</text><text x="22" y="150" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 22 150)">қалдық, млн</text><text x="380" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">Сұр нүктелер жеке пәтерлерді, сызық сол аудандағы орташа қалдықты көрсетеді.</text></svg></div>


<p>
  Аудан мен жас бойынша кәдімгі регрессия <span class="math-inline" data-tex="R^2 = 0{,}705"></span> береді, бұл сәтсіздікке ұқсамайды. Қалдықтардың ауданға тәуелділік графигі осы саннан көрінбейтін нәрсені көрсетеді. Орташа қалдық доға бойымен өзгереді: студияларда шамамен <span class="math-inline" data-tex="+2{,}4"></span> млн (модель оларды кем бағалайды), 60 м² маңында шамамен <span class="math-inline" data-tex="-1{,}2"></span> (артық бағалайды), үлкен пәтерлерде қайтадан <span class="math-inline" data-tex="+2{,}4"></span>. Түзу иіле алмайды, сондықтан жүйелі түрде қателеседі.
</p>

<p>
  «Аудан квадраты» белгісін қоссақ, регрессия салмақтарға қатысты сызықтық болып қалады, бірақ доғаны сипаттай алады. Орташа қалдық нөлге жақындайды, MAE 1,18-ден 0,64-ке түседі, <span class="math-inline" data-tex="R^2"></span> 0,91-ге дейін өседі, ал RMSE 0,805-ке түсіп, шу деңгейіне тіреледі.
</p>

<p>
  Жүйелі қатесі жоқ модельде орташа қалдық белгінің кез келген мәнінде нөлге жақын тұрады. Графикте заңдылық көрінсе, оны модельге қосуға болады. Осындай графикті болжам бойынша да салған жөн (қалдық пен <span class="math-inline" data-tex="\hat y"></span>): болжам өскен сайын шашырау да өссе, қымбат пәтерлер төменірек дәлдікпен бағаланады, ал бүкіл таңдамаға есептелген бір RMSE дәл және дәл емес аймақтарды араластырып жібереді.
</p>


## 9-бөлім. Шектен тыс мәндер: метрика және шығын функциясы

<p>
  2-бөлімдегі теру қатесіне қайта оралайық, бірақ енді ол оқыту деректерінде. Синтетикалық хабарландырулардағы бағалардың шамамен 5 %-ында бір нөл артық жазылған. 400 пәтерде үш сызықтық регрессияны оқытамыз, олардың айырмашылығы нені минимумдайтынында ғана: қатенің квадраты, модулі немесе Huber (кіші қалдықтарға квадрат, үлкендеріне модуль). Тексеру 20 000 пәтерде жүреді, олардың 4,8 %-ында теру қатесі бар. Нақты салмақтар: 10 м² үшін 0,9 және 10 жыл үшін <span class="math-inline" data-tex="-0{,}7"></span>.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Модель нені минимумдайды</th><th>Аудан мен жас салмақтары</th><th>MAE, барлығы</th><th>RMSE, барлығы</th><th>MAE, теру қатесіз</th><th>RMSE, теру қатесіз</th></tr>
  <tr><td>квадрат (кәдімгі сызықтық регрессия)</td><td>1,88; −0,97</td><td>4,70</td><td>9,84</td><td>3,06</td><td>3,72</td></tr>
  <tr><td>Huber</td><td>0,94; −0,59</td><td>2,54</td><td>9,89</td><td>0,65</td><td>0,82</td></tr>
  <tr><td>модуль (медианалық регрессия)</td><td>0,93; −0,56</td><td>2,54</td><td>9,90</td><td>0,65</td><td>0,82</td></tr>
</table></div>


<p>
  Кәдімгі регрессия теру қателеріне бейімделеді: ауданның салмағы 1,88-ге дейін өсті, бұл нақты салмақтан екі есе үлкен. Бағасы дұрыс пәтерлерде ол орта есеппен 3,06 млн-ға, ал Huber мен медианалық регрессия 0,65-ке қателеседі, бұл шу деңгейіне жақын.
</p>

<p>
  Бірақ барлық пәтердегі RMSE бойынша формалды түрде кәдімгі регрессия ең жақсы: 9,84, қалғандарында 9,89 және 9,90. Лас деректерде RMSE негізінен теру қателерін өлшейді, ал олардың квадраттарына дәл квадраттарды минимумдаған модель бейімделген. Барлық пәтердегі MAE бойынша медианалық регрессия жеңеді. Әр модель өзі минимумдаған метрика бойынша жеңеді.
</p>

<p>
  Осыдан екі қорытынды шығады. Модель кейін қандай шығынмен бағаланса, оны сол шығынмен оқытқан дұрыс. Метриканы таңдамас бұрын қоқыс деректермен не істейтінін шешу керек: деректерді тазалау, төзімді шығын функциясын алу немесе метрикаларды таза объектілерде бөлек есептеу.
</p>


## 10-бөлім. Метриканы қалай таңдау керек


<div class="dt-table"><table class="shape-table">
  <tr><th>Жағдай</th><th>Неге қарау керек</th></tr>
  <tr><td>қатенің әр рублінің құны бірдей, «орта есеппен қаншаға» деген түсінікті жауап керек</td><td>MAE</td></tr>
  <tr><td>бір ірі қате бірнеше ұсақ қатеден әлдеқайда нашар: кепілді бағалау, бюджетті жоспарлау</td><td>RMSE</td></tr>
  <tr><td>деректерде бағалауға әсер етпеуі керек теру қателері мен шектен тыс мәндер бар</td><td>MAE; оқытуда Huber немесе модуль</td></tr>
  <tr><td>бірліктері әртүрлі есептерді салыстыру немесе шашыраудың үлесін түсіндіру керек</td><td>MAE не RMSE қасында <span class="math-inline" data-tex="R^2"></span></td></tr>
  <tr><td>жауаптардың масштабы бірдей, нөл жоқ, салыстырмалы қате маңызды</td><td>MAPE, болмаса WAPE</td></tr>
  <tr><td>кем және артық бағалаудың құны әртүрлі, аралық керек</td><td>квантиль шығыны</td></tr>
  <tr><td>ең нашар жағдай маңызды</td><td>максималды қате</td></tr>
</table></div>


<p>
  Жалпы ережелер классификациядағыдай: метрикаларды модель көрмеген деректерде есептеу және қасына қарапайым модельдің мәнін жазу. Регрессияда қарапайым модель тұрақты сан болады: RMSE мен <span class="math-inline" data-tex="R^2"></span> үшін орташа баға, MAE үшін медиана.
</p>


## 11-бөлім. Код: метрикалар нөлден және sklearn-де

### Таза Python-дағы метрикалар


```python
from math import sqrt

# төрт пәтер: ауданы (ондаған м²), үйдің жасы (ондаған жыл), бағасы (млн)
X = [[2, 1], [3, 1], [1, 3], [4, 2]]
y = [5, 5, 1, 6]
w, b = [27 / 23, -25 / 23], 74 / 23                    # нормаль теңдеулерден шыққан салмақтар
pred = [w[0] * a + w[1] * g + b for a, g in X]
e = [t - p for t, p in zip(y, pred)]                    # қалдықтар y - ŷ
n = len(y)


def mae(e):
    return sum(abs(v) for v in e) / len(e)


def mse(e):
    return sum(v * v for v in e) / len(e)


def r2(y, e):
    mean = sum(y) / len(y)
    sst = sum((t - mean) ** 2 for t in y)               # бағалардың орташадан шашырауы
    return 1 - sum(v * v for v in e) / sst


def mape(y, e):
    return sum(abs(v) / t for v, t in zip(e, y)) / len(y)   # нөлдік баға болса, қате шығады


def wape(y, e):
    return sum(abs(v) for v in e) / sum(abs(t) for t in y)


print('қалдықтар × 23:', [round(v * 23) for v in e])
print('ығысу', round(sum(e) / n, 12) + 0.0)
print('MAE', round(mae(e), 4), ' MSE', round(mse(e), 4), ' RMSE', round(sqrt(mse(e)), 4))
print('R2', round(r2(y, e), 4), ' MAPE', round(mape(y, e), 4), ' WAPE', round(wape(y, e), 4))
```

```text
қалдықтар × 23: [12, -15, -3, 6]
ығысу 0.0
MAE 0.3913  MSE 0.1957  RMSE 0.4423
R2 0.9469  MAPE 0.1022  WAPE 0.0921
```



### Дәл сол есеп sklearn-де

<p>
  <code>root_mean_squared_error</code> sklearn 1.4 нұсқасында пайда болды, бұрын <code>mean_squared_error(..., squared=False)</code> деп жазатын. <code>cross_val_score</code> мен <code>GridSearchCV</code> үшін <code>scoring</code> параметрінде қате метрикалары минус таңбасымен берілген (<code>neg_mean_absolute_error</code>, <code>neg_root_mean_squared_error</code>), өйткені таңдау әрқашан максимумды іздейді. Есеп берер алдында таңбаны алып тастайды.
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

# әділ тексеру: әр пәтерді қалған үшеуінде оқытылған модель болжайды
loo = cross_val_predict(LinearRegression(), X, y, cv=LeaveOneOut())
print(loo, round(mean_absolute_error(y, loo), 4), round(r2_score(y, loo), 4))

# scoring ішінде қате метрикалары минус таңбасымен берілген: таңдау әрқашан максимумды іздейді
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



### Теру қателері және шығын функциясы

<p>
  9-бөлімдегі эксперимент.
</p>


```python
import numpy as np
from sklearn.linear_model import LinearRegression, HuberRegressor, QuantileRegressor
from sklearn.metrics import mean_absolute_error, root_mean_squared_error


def flats(n, rng, typo=0.05):
    """Синтетикалық пәтерлер; хабарландырулардың шамамен 5 %-ында бағаға бір нөл артық жазылған."""
    area = rng.uniform(2, 10, n)                # ондаған м²
    age = rng.uniform(0.5, 5, n)                # ондаған жыл
    y = 1 + 0.9 * area - 0.7 * age + rng.normal(0, 0.8, n)
    bad = rng.uniform(size=n) < typo
    y[bad] *= 10
    return np.c_[area, age], y, bad


rng = np.random.default_rng(1)
X_train, y_train, _ = flats(400, rng)
X_test, y_test, bad = flats(20000, rng)
ok = ~bad

models = {'квадрат (MSE)': LinearRegression(),
          'Huber': HuberRegressor(epsilon=1.35, max_iter=2000),
          'модуль (MAE)': QuantileRegressor(quantile=0.5, alpha=0, solver='highs')}
for name, model in models.items():
    p = model.fit(X_train, y_train).predict(X_test)
    print(f'{name:14s} салмақтар {np.round(model.coef_, 2)}  барлығы: MAE {mean_absolute_error(y_test, p):.2f}'
          f'  RMSE {root_mean_squared_error(y_test, p):.2f} | теру қатесіз: MAE {mean_absolute_error(y_test[ok], p[ok]):.2f}'
          f'  RMSE {root_mean_squared_error(y_test[ok], p[ok]):.2f}')
```

```text
квадрат (MSE)  салмақтар [ 1.88 -0.97]  барлығы: MAE 4.70  RMSE 9.84 | теру қатесіз: MAE 3.06  RMSE 3.72
Huber          салмақтар [ 0.94 -0.59]  барлығы: MAE 2.54  RMSE 9.89 | теру қатесіз: MAE 0.65  RMSE 0.82
модуль (MAE)   салмақтар [ 0.93 -0.56]  барлығы: MAE 2.54  RMSE 9.90 | теру қатесіз: MAE 0.65  RMSE 0.82
```


## 12-бөлім. Қорытынды


<div class="dt-table"><table class="shape-table">
  <tr><th>Метрика</th><th>Нені өлшейді</th><th>Төрт пәтердегі регрессияда</th></tr>
  <tr><td>ығысу</td><td>таңбасы ескерілген орташа қалдық</td><td>0</td></tr>
  <tr><td>MAE</td><td>қалдық модулінің орташасы</td><td><span class="math-inline" data-tex="9/23 \approx 0{,}391"></span> млн</td></tr>
  <tr><td>MSE</td><td>қалдық квадратының орташасы</td><td><span class="math-inline" data-tex="9/46 \approx 0{,}196"></span> млн²</td></tr>
  <tr><td>RMSE</td><td>квадраттар орташасының түбірі</td><td>0,442 млн</td></tr>
  <tr><td><span class="math-inline" data-tex="R^2"></span></td><td>квадраттық шашыраудың модель жойған үлесі</td><td>оқытуда 0,947, әділ тексеруде −2,30</td></tr>
  <tr><td>MAPE</td><td>орташа салыстырмалы қате</td><td>10,2 %</td></tr>
  <tr><td>WAPE</td><td>қателер қосындысының жауаптар қосындысына қатынасы</td><td>9,2 %</td></tr>
  <tr><td>максималды қате</td><td>ең үлкен қате</td><td>0,652 млн</td></tr>
</table></div>


### Жатқа қалпына келтіре алу керек

<ul>
  <li>Қалдық: <span class="math-inline" data-tex="e = y - \hat y"></span>; қалдықтардың орташасы ығысу деп аталады. Бос мүшесі бар сызықтық регрессияда ол оқыту деректерінде нөлге тең.</li>
  <li><span class="math-inline" data-tex="\text{MAE} = \frac{1}{n}\sum|e_i|"></span>, <span class="math-inline" data-tex="\text{RMSE} = \sqrt{\frac{1}{n}\sum e_i^2}"></span>; екеуі де жауаптың бірлігімен өлшенеді, <span class="math-inline" data-tex="\text{RMSE}^2 = \text{MAE}^2 + \text{Var}(|e|)"></span>, сондықтан <span class="math-inline" data-tex="\text{RMSE} \ge \text{MAE}"></span>.</li>
  <li><span class="math-inline" data-tex="\text{MSE} = \bar e^{\,2} + \text{Var}(e)"></span>: ығысу MSE-ге квадратымен қосылады.</li>
  <li>Қатенің квадратын орташа мән, модулін медиана, <span class="math-inline" data-tex="\tau"></span> параметрлі квантиль шығынын <span class="math-inline" data-tex="\tau"></span>-квантиль минимумдайды.</li>
  <li><span class="math-inline" data-tex="R^2 = 1 - \text{SSE}/\text{SST} = 1 - \text{MSE}/\text{Var}(y)"></span>; жаңа деректерде теріс болуы мүмкін және жауаптардың шашырауына тәуелді.</li>
  <li>Бір параметрге келетін объект неғұрлым аз болса, оқыту деректеріндегі метрикалар соғұрлым оптимистік болады.</li>
  <li>MAPE нөлдік жауаптарда анықталмаған және болжамды төмен тартады; WAPE <span class="math-inline" data-tex="= \sum|e_i| / \sum|y_i|"></span> мәнінде мұндай кемшіліктер жоқ.</li>
  <li>Қалдықтардың белгілерге және болжамға тәуелділік графиктері бір саннан көрінбейтін жүйелі қателерді көрсетеді.</li>
  <li>Модель қандай шығынмен бағаланса, сол шығынмен оқытылады.</li>
</ul>

<p class="tiny">
  Дереккөздер: R. Hyndman, A. Koehler, «Another look at measures of forecast accuracy», International Journal of Forecasting, 2006; T. Gneiting, «Making and Evaluating Point Forecasts», Journal of the American Statistical Association, 2011; R. Koenker, G. Bassett, «Regression Quantiles», Econometrica, 1978; P. Huber, «Robust Estimation of a Location Parameter», Annals of Mathematical Statistics, 1964; scikit-learn құжаттамасы, «Regression metrics» бөлімі.
</p>

