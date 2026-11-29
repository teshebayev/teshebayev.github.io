<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .rnn-svg text { font-family: Helvetica, Arial, sans-serif; }
  .rnn-svg .v-title { font-size: 19px; font-weight: 700; fill: #111; }
  .rnn-svg .v-small { font-size: 13px; fill: #5E5850; }
  .rnn-svg .v-lbl13 { font-size: 13px; fill: #111; }
  .rnn-svg .v-lblb { font-size: 14px; fill: #2A5E9B; }
  .rnn-svg .v-lblr { font-size: 14px; fill: #A30908; }
  .rnn-svg .v-tlbl { font-size: 13px; fill: #C29E08; }
  .rnn-svg .v-wlbl { font-size: 14px; font-weight: 700; fill: #8C7106; }
  .rnn-svg .v-capy { font-size: 13px; fill: #8C7106; }
  .rnn-svg .tensor-name { font-size: 13px; font-style: italic; fill: #111; }
  .rnn-svg .box-blue   { fill:#EAF2FA; stroke:#3576C0; stroke-width:2; }
  .rnn-svg .box-yellow { fill:#FFF8D9; stroke:#C29E08; stroke-width:2; }
  .rnn-svg .box-green  { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
  .rnn-svg .box-red    { fill:#FDECEC; stroke:#C30B0A; stroke-width:2; }
  .rnn-svg .edge-green { stroke:#73B222; stroke-width:2; fill:none; }
  .rnn-svg .edge-red   { stroke:#C30B0A; stroke-width:2; fill:none; }
  .rnn-svg .thin       { stroke:#9A948C; stroke-width:1.4; fill:none; }
  .rnn-svg .dash-y     { fill:none; stroke:#C29E08; stroke-width:1.5; stroke-dasharray:6 4; }
  .rnn-svg .formula-bg { fill:#FAFAF8; stroke:#E4E1D7; stroke-width:1.5; }
</style>

<style>
/* ===== Добавленные PDF-интерактивы: стили из референсов, локально по id ===== */
#stage-pdf .svg-title, #stage-bptt .svg-title { font-size:28px; font-weight:400; fill:#111; font-family:Georgia,'Times New Roman',serif; }
#stage-pdf .svg-word, #stage-bptt .svg-word { font-size:18px; fill:#111; }
#stage-pdf .svg-small, #stage-bptt .svg-small { font-size:15px; fill:#555; }
#stage-pdf .svg-form, #stage-bptt .svg-form { font-size:18px; fill:#111; font-style:italic; }
#stage-pdf .svg-form-sm, #stage-bptt .svg-form-sm { font-size:20px; fill:#111; }
#stage-pdf .svg-big, #stage-bptt .svg-big { font-size:26px; fill:#111; font-style:italic; }
#stage-pdf .node-in { fill:#f6d89f; stroke:#b18f57; stroke-width:1.3; }
#stage-pdf .node-h { fill:#e7b7b7; stroke:#ad7d7d; stroke-width:1.3; }
#stage-pdf .node-y { fill:#f0d9a8; stroke:#b89655; stroke-width:1.3; }
#stage-pdf .connect { stroke:#8a8a8a; stroke-width:1.3; opacity:.95; }
#stage-pdf .layer-1 { fill:#F0F6FC; stroke:#3576C0; stroke-width:2.2; }
#stage-pdf .layer-2 { fill:#FFFBEB; stroke:#C29E08; stroke-width:2.2; }
#stage-pdf .layer-n { fill:#F0FAF0; stroke:#73B222; stroke-width:2.2; }
#stage-pdf .layer-fc { fill:#FFF4F4; stroke:#C30B0A; stroke-width:2.2; }
#stage-pdf .input-box { fill:#fff; stroke:#3576C0; stroke-width:1.8; }
#stage-pdf .output-chip { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#stage-pdf .param-box { fill:#FFFBEB; stroke:#C29E08; stroke-width:2; }
#stage-pdf .memory-box { fill:#F0F6FC; stroke:#3576C0; stroke-width:2; }
#stage-pdf .flow-gray, #stage-bptt .flow-gray { stroke:#5E5850; stroke-width:2.2; fill:none; }
#stage-pdf .flow-blue, #stage-bptt .flow-blue { stroke:#3576C0; stroke-width:2.4; fill:none; }
#stage-pdf .flow-yellow, #stage-bptt .flow-yellow { stroke:#C29E08; stroke-width:2.4; fill:none; }
#stage-pdf .flow-green, #stage-bptt .flow-green { stroke:#73B222; stroke-width:2.4; fill:none; }
#stage-pdf .flow-red, #stage-bptt .flow-red { stroke:#C30B0A; stroke-width:2.4; fill:none; }
#stage-pdf .flow-dashed { stroke-dasharray:7 6; }
#stage-pdf .formula-panel, #stage-bptt .formula-panel {
  width:100%; height:100%; display:flex; flex-direction:column; justify-content:center;
  padding:20px 24px; border:1.5px solid #D9E4F0; border-radius:14px;
  background:#F8FBFE; color:#111; font-family:Georgia,'Times New Roman',serif;
}
#stage-pdf .formula-panel .formula-caption, #stage-bptt .formula-panel .formula-caption {
  margin-bottom:14px; color:#5E5850; font-family:Helvetica,Arial,sans-serif; font-size:17px; line-height:1.35;
}
#stage-pdf .formula-grid { display:grid; grid-template-columns:max-content 22px minmax(0,1fr); align-items:baseline; column-gap:8px; row-gap:16px; font-size:25px; line-height:1.25; font-style:italic; }
#stage-pdf .formula-grid .lhs { text-align:right; white-space:nowrap; }
#stage-pdf .formula-grid .eq { text-align:center; font-style:normal; }
#stage-pdf .formula-grid .rhs { white-space:nowrap; }
#stage-pdf .formula-grid sub, #stage-pdf .formula-grid sup { font-size:.68em; line-height:0; }
#stage-pdf .time-axis-label { font-size:15px; fill:#5E5850; font-weight:700; letter-spacing:.03em; }
#stage-pdf .time-tick { font-size:14px; fill:#5E5850; }
#stage-pdf .layer-caption, #stage-bptt .layer-caption { font-size:14px; font-weight:700; letter-spacing:.04em; }
#stage-pdf .layer-caption.l1, #stage-bptt .layer-caption.l1 { fill:#2A5E9B; }
#stage-pdf .layer-caption.l2, #stage-bptt .layer-caption.l2 { fill:#8C7106; }
#stage-pdf .layer-caption.ln, #stage-bptt .layer-caption.ln { fill:#5A8C1C; }
#stage-pdf .state-label, #stage-bptt .state-label { font-size:19px; fill:#111; font-style:italic; }
#stage-pdf .output-label, #stage-bptt .output-label { font-size:17px; font-style:italic; }
#stage-pdf .output-label.l1, #stage-bptt .output-label.l1 { fill:#2A5E9B; }
#stage-pdf .output-label.l2, #stage-bptt .output-label.l2 { fill:#8C7106; }
#stage-pdf .output-label.ln, #stage-bptt .output-label.ln { fill:#5A8C1C; }
#stage-pdf .row-focus { fill:#F8FBFE; stroke:#D9E4F0; stroke-width:1.2; rx:12; }
#stage-pdf .row-focus-2 { fill:#FCFAF0; stroke:#E9DFA8; stroke-width:1.2; rx:12; }
#stage-pdf .row-focus-all { fill:#F6FAF2; stroke:#D7E9C1; stroke-width:1.2; rx:12; }
#stage-pdf .stage-figure svg text, #stage-bptt .stage-figure svg text { dominant-baseline:alphabetic; }

#stage-bptt .grad-arrow { stroke:#C30B0A; stroke-width:3.2; fill:none; }
#stage-bptt .grad-arrow-soft { stroke:#C30B0A; stroke-width:2.4; fill:none; stroke-dasharray:7 5; }
#stage-bptt .time-arrow { stroke:#5E5850; stroke-width:2.1; fill:none; }
#stage-bptt .state-t1 { fill:#F0F6FC; stroke:#3576C0; stroke-width:2.2; }
#stage-bptt .state-t2 { fill:#FFFBEB; stroke:#C29E08; stroke-width:2.2; }
#stage-bptt .state-t3 { fill:#F0FAF0; stroke:#73B222; stroke-width:2.2; }
#stage-bptt .state-t0 { fill:#F4F1EA; stroke:#8B857B; stroke-width:2; }
#stage-bptt .head-box, #stage-bptt .loss-box, #stage-bptt .layer-two, #stage-bptt .loss-chip { fill:#FFF4F4; stroke:#C30B0A; stroke-width:2; }
#stage-bptt .input-vector { fill:#fff; stroke:#3576C0; stroke-width:1.8; }
#stage-bptt .output-box { fill:#F0FAF0; stroke:#73B222; stroke-width:1.8; }
#stage-bptt .grad-label { fill:#A30908; font-size:16px; font-style:italic; font-family:Georgia,'Times New Roman',serif; }
#stage-bptt .axis-title { fill:#5E5850; font-size:15px; font-weight:800; letter-spacing:.05em; text-transform:uppercase; }
#stage-bptt .step-tag { fill:#5E5850; font-size:14px; font-weight:700; }
#stage-bptt .svg-note { fill:#5E5850; font-size:16px; }
#stage-bptt .svg-note-strong { fill:#111; font-size:17px; font-weight:750; }
#stage-bptt .formula-panel.bptt { justify-content:flex-start; padding:18px 22px; overflow:hidden; }
#stage-bptt .formula-panel.bptt .formula-caption { margin-bottom:10px; }
#stage-bptt .eqblock { display:flex; flex-direction:column; gap:13px; font-family:Georgia,'Times New Roman',serif; font-size:23px; line-height:1.25; font-style:italic; }
#stage-bptt .eqrow { display:flex; align-items:center; flex-wrap:wrap; gap:.34em; min-height:34px; }
#stage-bptt .eqrow.center { justify-content:center; }
#stage-bptt .eqrow.small { font-size:20px; }
#stage-bptt .eqrow.big { font-size:27px; }
#stage-bptt .eqrow .op { font-style:normal; }
#stage-bptt .frac { display:inline-flex; flex-direction:column; align-items:center; justify-content:center; vertical-align:middle; line-height:1.02; white-space:nowrap; }
#stage-bptt .frac > .num { padding:0 .15em .08em; border-bottom:1.55px solid currentColor; }
#stage-bptt .frac > .den { padding:.08em .15em 0; }
#stage-bptt .formula-card-red { border:1.5px solid #E9B9B9; background:#FFF7F7; border-radius:10px; padding:12px 14px; }
#stage-bptt .formula-card-blue { border:1.5px solid #D9E4F0; background:#F8FBFE; border-radius:10px; padding:12px 14px; }
#stage-bptt .formula-card-yellow { border:1.5px solid #E9DFA8; background:#FFFCF1; border-radius:10px; padding:12px 14px; }
#stage-bptt .formula-highlight { display:inline-flex; padding:.08em .18em; border:2px solid #C30B0A; border-radius:4px; color:#A30908; }
#stage-bptt .formula-explain { font-family:Helvetica,Arial,sans-serif; font-size:15px; line-height:1.42; font-style:normal; color:#5E5850; margin-top:4px; }
#stage-bptt .path-legend { display:flex; flex-wrap:wrap; gap:10px; margin-top:8px; font:14px/1.35 Helvetica,Arial,sans-serif; color:#5E5850; }
#stage-bptt .path-legend span { display:inline-flex; align-items:center; gap:6px; }
#stage-bptt .path-legend i { width:18px; height:3px; display:inline-block; border-radius:2px; }
#stage-bptt .sum-symbol { font-size:1.55em; line-height:.8; font-style:normal; }
#stage-bptt .loss-column { display:grid; grid-template-columns:max-content 26px minmax(0,1fr); gap:10px 7px; align-items:center; }
#stage-bptt .loss-column .eq { text-align:center; font-style:normal; }
#stage-bptt .stage-notes { min-height:330px; }
</style>


<style>
  .stage-figure #rc, .stage-figure #bp { display: block; width: 100%; max-width: 760px; margin: 0 auto; }

  .slider-stage { padding-bottom: 20px; }
  .slider-grid { display: grid; grid-template-columns: minmax(0, 1fr) 252px; gap: 20px; align-items: stretch; }
  .slider-panel { border-left: 1px solid #ECE9E0; padding: 10px 2px 10px 20px; display: flex; flex-direction: column; justify-content: center; }
  .range-label { font-size: 13px; color: #5E5850; text-transform: uppercase; letter-spacing: .06em; font-weight: 800; }
  input[type="range"] { width: 100%; accent-color: #3576C0; min-height: 44px; cursor: pointer; }
  .live-number { font-size: 34px; line-height: 1; font-weight: 800; margin: 10px 0 4px; color: #3576C0; }
  .live-number.small { font-size: 23px; }
  .live-caption { color: #5E5850; font-size: 14px; line-height: 1.45; }
  .live-caption code { font-size: 13px; }
  .toggle-row { display: flex; gap: 8px; margin: 12px 0 10px; flex-wrap: wrap; }
  .toggle-row button { min-height: 44px; padding: 8px 13px; border-radius: 9px; border: 1px solid #C9C2B8; background: #fff; font: inherit; font-weight: 750; cursor: pointer; }
  .toggle-row button.active { color: #fff; background: #1b1d26; border-color: #1b1d26; }
  .formula-strip { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 22px 0; }
  .formula-card { min-width: 0; background: #fff; border: 1px solid #E4E1D7; border-radius: 11px; padding: 13px 14px; }
  .formula-card span { display: block; font-size: 11px; color: #5E5850; font-weight: 800; text-transform: uppercase; letter-spacing: .06em; }
  .formula-card .math-display { margin: 8px 0 2px; font-size: 14px; }
  .numeric-stage { margin-top: 22px; }
  .numeric-stage .stage-notes { min-height: 240px; }
  .numeric-stage .step-panel .math-display { margin: 14px 0; }
  .rn-axis { stroke: #C9C2B8; stroke-width: 1.5; }
  .rn-grid { stroke: #ECE9E0; stroke-width: 1.4; }
  .rn-tick { font-size: 13px; fill: #5E5850; }
  .rn-cap { font-size: 13px; fill: #5E5850; letter-spacing: .04em; text-transform: uppercase; }
  .rn-title { font-size: 18px; fill: #111111; font-weight: 800; }
  .rn-node { fill: #ffffff; stroke: #C9C2B8; stroke-width: 1.6; }
  .rn-blue { fill: #F0F6FC; stroke: #3576C0; stroke-width: 2.2; }
  .rn-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 2.2; }
  .rn-green { fill: #F0FAF0; stroke: #73B222; stroke-width: 2.2; }
  .rn-red { fill: #FFF4F4; stroke: #C30B0A; stroke-width: 2.2; }
  .rn-mono { font: 600 16px/1.2 "Courier New", monospace; fill: #111111; }
  .rn-flow { fill: none; stroke: #5E5850; stroke-width: 2.2; }
  @media (max-width: 760px) {
    .slider-grid { grid-template-columns: 1fr; }
    .slider-panel { border-left: 0; border-top: 1px solid #ECE9E0; padding: 16px 4px 2px; }
    .slider-stage .stage-figure svg { min-width: 0; }
    .formula-strip { grid-template-columns: 1fr; }
    .numeric-stage .stage-notes { min-height: 0; }
    .numeric-stage .step-panel .math-display { font-size: 12.5px; overflow-x: auto; overflow-y: hidden; }
  }
</style>



<p class="lead">
  Рекуррентная сеть — это не новый тип нейрона. Это тот же полносвязный слой,
  которому дали второй вход: собственный результат с предыдущего шага. Из этой
  одной добавки вырастают и память, и развёртка во времени, и вся сложность
  обратного прохода.
</p>

<p>
  Мы начнём с того, как последовательность вообще превращается в числа, соберём
  ячейку RNN из уже знакомого линейного слоя, посчитаем ошибку на всей
  последовательности и разберём backpropagation through time на развёрнутом
  графе. Затем посмотрим, почему градиент затухает, соберём формы тензоров и трюк
  с конкатенацией и напишем ту же сеть в коде. Все обозначения вводятся ровно
  перед тем местом, где они нужны.
</p>


<div class="semantic-key" aria-label="Цветовые обозначения статьи">
  <span><i style="background:#3576C0"></i>данные и структура</span>
  <span><i style="background:#C29E08"></i>операция и параметр</span>
  <span><i style="background:#73B222"></i>результат прямого хода</span>
  <span><i style="background:#C30B0A"></i>ошибка и градиент</span>
</div>


<div class="callout-blue">
  <strong>Как работать с интерактивами:</strong> в статье их два вида. Пошаговые
  сцены с кнопкой «Далее» показывают одну и ту же схему, гася всё, кроме нужной
  части, — смотрите не на всю картинку, а на яркую. Ползунки и переключатели
  меняют одно число и сразу пересчитывают результат: ими стоит поиграть, а не
  просто пролистать. Кнопки ← → на клавиатуре работают, когда сцена в фокусе.
</div>

## Часть 1. Последовательность — это данные с осью времени

<p>
  Полносвязная сеть принимает объект целиком: одна строка признаков — один ответ.
  Но у текста, речи, показаний датчика или цен акции есть свойство, которого нет
  у таблицы: <strong>порядок</strong>. «Собака укусила человека» и «человек укусил
  собаку» состоят из одних и тех же слов, а означают разное. Значит, модель должна
  видеть не мешок признаков, а последовательность.
</p>

<p>
  Первый шаг — превратить текст в числа. Текст режется на <strong>токены</strong>
  (для простоты будем считать, что токен — это слово), каждому токену словарь
  назначает номер, а номер разворачивается в вектор. В самом простом случае это
  <strong>one-hot</strong>: вектор длины <code>V</code>, где на месте нужного
  токена стоит единица, а на остальных нули.
</p>

<div class="math-display" data-tex="\langle \mathrm{BOS}\rangle\ \text{you will pass} \;\longrightarrow\; (1,2,3) \;\longrightarrow\; X \in \mathbb{R}^{T \times V}"></div>

<p>
  Служебные токены <code>&lt;BOS&gt;</code> (begin of sentence) и
  <code>&lt;EOS&gt;</code> (end of sentence) отмечают начало и конец фразы: первому
  шагу нужно с чего-то стартовать, а модель должна уметь сказать «я закончила».
  Обозначения, которые понадобятся дальше, лучше зафиксировать сразу.
</p>

<table class="shape-table">
  <tr><th>Обозначение</th><th>Смысл</th><th>В нашем примере</th></tr>
  <tr><td><code>B</code></td><td>batch size — сколько последовательностей обрабатываем сразу</td><td>1</td></tr>
  <tr><td><code>T</code></td><td>длина последовательности — сколько шагов времени</td><td>3</td></tr>
  <tr><td><code>E</code></td><td>embedding size — размер вектора одного токена</td><td>4</td></tr>
  <tr><td><code>H</code></td><td>hidden size — размер скрытого состояния (памяти)</td><td>2</td></tr>
  <tr><td><code>O</code></td><td>output size — размер выхода на одном шаге</td><td>4</td></tr>
  <tr><td><code>t</code></td><td>номер шага времени, <code>t = 1 … T</code></td><td>1, 2, 3</td></tr>
</table>

<p>
  Посмотрим пошагово, как фраза превращается в тензор, который можно скормить сети.
</p>

<div class="stage" id="stageSeq" tabindex="0">
  <div class="stage-figure">
<svg id="sq" viewBox="0 0 960 470" role="img" aria-label="Схема: предложение, словарь, one-hot матрица и вход ячейки на шаге t">
  <style>
    #sq { font-family: Helvetica, Arial, sans-serif; }
    #sq .tok  { fill: #ffffff; stroke: #3576C0; stroke-width: 1.6; }
    #sq .cell { fill: #ffffff; stroke: #5E5850; stroke-width: 1.1; }
    #sq .cellon { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sq .box  { fill: #ffffff; stroke: #5E5850; stroke-width: 1.3; }
    #sq .boxg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #sq .boxb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sq .lbl  { font-size: 17px; fill: #111111; }
    #sq .lblb { font-size: 17px; fill: #3576C0; }
    #sq .lblg { font-size: 17px; fill: #73B222; }
    #sq .num  { font-size: 15px; fill: #111111; }
    #sq .numy { font-size: 15px; fill: #C29E08; font-weight: 700; }
    #sq .cap  { font-size: 14px; fill: #5E5850; }
    #sq .capy { font-size: 14px; fill: #C29E08; }
    #sq .tax  { font-size: 14px; fill: #C29E08; }
    #sq .edge { stroke: #5E5850; stroke-width: 1.2; fill: none; }
    #sq .bra  { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #sq .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="sq-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="sent">
    <text x="40" y="34" class="cap">одна последовательность, порядок несёт смысл</text>
    <text x="102" y="62" class="tax" text-anchor="middle">t = 1</text>
    <text x="252" y="62" class="tax" text-anchor="middle">t = 2</text>
    <text x="402" y="62" class="tax" text-anchor="middle">t = 3</text>
    <text x="552" y="62" class="tax" text-anchor="middle">t = 4</text>
    <rect x="40"  y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="102" y="103" class="lblb" text-anchor="middle">&lt;BOS&gt;</text>
    <rect x="190" y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="252" y="103" class="lblb" text-anchor="middle">you</text>
    <rect x="340" y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="402" y="103" class="lblb" text-anchor="middle">will</text>
    <rect x="490" y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="552" y="103" class="lblb" text-anchor="middle">pass</text>
    <text x="640" y="103" class="cap">T = 4 шага</text>
  </g>

  <g data-key="vocab">
    <text x="40" y="168" class="cap">словарь: токен → id</text>
    <rect x="40" y="182" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="207" class="lbl">&lt;BOS&gt;</text>
    <text x="234" y="207" class="lbl" text-anchor="end">1</text>
    <rect x="40" y="230" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="255" class="lbl">you</text>
    <text x="234" y="255" class="lbl" text-anchor="end">2</text>
    <rect x="40" y="278" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="303" class="lbl">will</text>
    <text x="234" y="303" class="lbl" text-anchor="end">3</text>
    <rect x="40" y="326" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="351" class="lbl">pass</text>
    <text x="234" y="351" class="lbl" text-anchor="end">4</text>
    <text x="40" y="392" class="cap">размер словаря V = 4</text>
  </g>

  <g data-key="onehot">
    <text x="300" y="168" class="cap">one-hot: id → строка длины V</text>
    <path d="M 398 186 q -10 0 -10 10 L 388 348 q 0 10 10 10" class="bra"/>
    <path d="M 618 186 q 10 0 10 10 L 628 348 q 0 10 -10 10" class="bra"/>
    <rect x="404" y="192" width="52" height="40" class="cell"/>
    <rect x="456" y="192" width="52" height="40" class="cell"/>
    <rect x="508" y="192" width="52" height="40" class="cell"/>
    <rect x="560" y="192" width="52" height="40" class="cell"/>
    <rect x="404" y="232" width="52" height="40" class="cell"/>
    <rect x="456" y="232" width="52" height="40" class="cell"/>
    <rect x="508" y="232" width="52" height="40" class="cell"/>
    <rect x="560" y="232" width="52" height="40" class="cell"/>
    <rect x="404" y="272" width="52" height="40" class="cell"/>
    <rect x="456" y="272" width="52" height="40" class="cell"/>
    <rect x="508" y="272" width="52" height="40" class="cell"/>
    <rect x="560" y="272" width="52" height="40" class="cell"/>
    <rect x="404" y="312" width="52" height="40" class="cell"/>
    <rect x="456" y="312" width="52" height="40" class="cell"/>
    <rect x="508" y="312" width="52" height="40" class="cell"/>
    <rect x="560" y="312" width="52" height="40" class="cell"/>
    <text x="430" y="218" class="num" text-anchor="middle">1</text>
    <text x="482" y="218" class="num" text-anchor="middle">0</text>
    <text x="534" y="218" class="num" text-anchor="middle">0</text>
    <text x="586" y="218" class="num" text-anchor="middle">0</text>
    <text x="430" y="258" class="num" text-anchor="middle">0</text>
    <text x="482" y="258" class="num" text-anchor="middle">1</text>
    <text x="534" y="258" class="num" text-anchor="middle">0</text>
    <text x="586" y="258" class="num" text-anchor="middle">0</text>
    <text x="430" y="298" class="num" text-anchor="middle">0</text>
    <text x="482" y="298" class="num" text-anchor="middle">0</text>
    <text x="534" y="298" class="num" text-anchor="middle">1</text>
    <text x="586" y="298" class="num" text-anchor="middle">0</text>
    <text x="430" y="338" class="num" text-anchor="middle">0</text>
    <text x="482" y="338" class="num" text-anchor="middle">0</text>
    <text x="534" y="338" class="num" text-anchor="middle">0</text>
    <text x="586" y="338" class="num" text-anchor="middle">1</text>
    <text x="380" y="218" class="cap" text-anchor="end">&lt;BOS&gt;</text>
    <text x="380" y="258" class="cap" text-anchor="end">you</text>
    <text x="380" y="298" class="cap" text-anchor="end">will</text>
    <text x="380" y="338" class="cap" text-anchor="end">pass</text>
  </g>

  <g data-key="mat">
    <foreignObject x="322.7" y="371.3" width="371" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span>вся фраза: матрица <span data-tex="X"></span> формы <span data-tex="[T, V]"></span></span></div></foreignObject>
  </g>

  <g data-key="slice" data-only="1">
    <rect x="404" y="232" width="208" height="40" class="cellon" fill="none"/>
    <line x1="628" y1="252" x2="686" y2="252" class="edge" marker-end="url(#sq-arw)"/>
    <text x="508" y="418" class="capy" text-anchor="middle">на шаге t ячейка получает ровно одну строку</text>
  </g>

  <g data-key="xt">
    <text x="700" y="168" class="cap">вход ячейки на шаге t</text>
    <rect x="700" y="228" width="220" height="48" rx="8" class="boxb"/>
    <foreignObject x="708.4" y="231.9" width="203" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x_2"></div></foreignObject>
    <foreignObject x="713.4" y="279.3" width="193" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span>форма <span data-tex="[B, E]"></span></span></div></foreignObject>
  </g>

  <g data-key="batch">
    <rect x="716" y="344" width="196" height="44" rx="7" class="box"/>
    <rect x="708" y="336" width="196" height="44" rx="7" class="box"/>
    <rect x="700" y="328" width="196" height="44" rx="7" class="boxg"/>
    <text x="798" y="357" class="lblg" text-anchor="middle">[B, T, E]</text>
    <text x="810" y="410" class="cap" text-anchor="middle">батч = стопка последовательностей</text>
  </g>

  <text x="40" y="452" class="legend">синий — данные · жёлтый — то, что выбирается на текущем шаге · зелёный — итоговый тензор</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="sent" data-focus="sent">
      <div class="step-kicker">Шаг 1 · данные</div>
      <h4>Объект — это не строка, а цепочка</h4>
      <p>
        В полносвязной сети один объект — одна строка чисел. Здесь один объект —
        целая последовательность из <code>T</code> элементов, и у каждого элемента
        есть номер шага <code>t</code>. Переставить элементы нельзя: это будет
        другой объект.
      </p>
      <p>
        Токен <code>&lt;BOS&gt;</code> стоит первым, чтобы у шага <code>t = 1</code>
        был хоть какой-то вход, когда предсказывать нужно уже первое настоящее слово.
      </p>
    </div>
    <div class="step-panel" data-on="sent vocab" data-focus="vocab">
      <div class="step-kicker">Шаг 2 · словарь</div>
      <h4>Токен превращается в номер</h4>
      <p>
        Словарь — это просто таблица соответствия «текст → целое число». Его строят
        один раз по обучающему корпусу, и он не меняется во время обучения. Размер
        словаря <code>V</code> у настоящих моделей — десятки тысяч; у нас, чтобы
        всё поместилось на экране, ровно четыре.
      </p>
      <div class="callout-blue">
        <strong>Почему не подать сам номер?</strong> Число 3 не «в полтора раза
        больше» числа 2 в смысле языка. Порядковый номер навязал бы модели ложную
        арифметику между словами, поэтому номер разворачивают в вектор.
      </div>
    </div>
    <div class="step-panel" data-on="vocab onehot" data-focus="onehot">
      <div class="step-kicker">Шаг 3 · кодирование</div>
      <h4>One-hot: единица на своём месте</h4>
      <p>
        Токен с номером <code>k</code> становится вектором длины <code>V</code>, у
        которого <code>k</code>-я координата равна единице, а все остальные — нулю.
        Никакой токен при этом не «ближе» к другому: все векторы одинаково
        перпендикулярны друг другу.
      </p>
      <div class="math-display" data-tex="x_t \in \{0,1\}^{V},\qquad \sum_{k=1}^{V} x_t^k = 1"></div>
      <p>
        Здесь размер эмбеддинга совпадает с размером словаря: <code>E = V = 4</code>.
        В настоящих сетях one-hot почти сразу заменяют на обучаемую таблицу
        эмбеддингов, но для понимания механики это ничего не меняет.
      </p>
    </div>
    <div class="step-panel" data-on="onehot mat" data-focus="mat">
      <div class="step-kicker">Шаг 4 · тензор</div>
      <h4>Последовательность целиком — матрица</h4>
      <p>
        Сложив строки одну под другой, получаем матрицу <code>X</code> формы
        <code>[T, V]</code>. Строка номер <code>t</code> — это токен, поданный на
        шаге <code>t</code>. В нашем примере она случайно оказалась единичной
        матрицей: каждое слово встречается ровно один раз.
      </p>
      <div class="worked-example">
        <div class="worked-label">Числовой пример · те же данные на всём пути</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Подставляем</span>
            <div class="math-display worked-math" data-tex="\langle\mathrm{BOS}\rangle\ \text{you will pass}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Получаем</span>
            <div class="math-display worked-math" data-tex="X=\begin{pmatrix}1&amp;0&amp;0&amp;0\\0&amp;1&amp;0&amp;0\\0&amp;0&amp;1&amp;0\\0&amp;0&amp;0&amp;1\end{pmatrix}\in\mathbb R^{4\times4}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Как это прочитать:</strong> строки — время, столбцы — словарь. Первая строка означает «на шаге 1 пришёл токен номер 1».</p>
      </div>
    </div>
    <div class="step-panel" data-on="onehot mat slice xt" data-focus="slice xt">
      <div class="step-kicker">Шаг 5 · вход одного шага</div>
      <h4>Ячейка работает с одной строкой за раз</h4><div class="math-display" data-tex="x_2=(0,\,1,\,0,\,0),\qquad [B,E]=[1,4]"></div>
      <p>
        Это ключевое отличие от полносвязной сети. RNN не видит матрицу
        <code>X</code> целиком: она берёт строку <code>t = 1</code>, что-то с ней
        делает, потом берёт строку <code>t = 2</code>, и так далее. Форма входа на
        одном шаге — <code>[B, E]</code>, ровно как у обычного линейного слоя.
      </p>
      <div class="callout-blue">
        <strong>Отсюда и вся конструкция:</strong> раз шаги обрабатываются по
        очереди, между ними нужно что-то передавать, иначе шаг <code>t = 2</code>
        не будет знать, что было на шаге <code>t = 1</code>. Это «что-то» и есть
        скрытое состояние.
      </div>
    </div>
    <div class="step-panel" data-on="xt batch" data-focus="batch">
      <div class="step-kicker">Шаг 6 · батч</div>
      <h4>Батч добавляет третью ось, а не новую логику</h4>
      <p>
        В обучении сразу обрабатывают <code>B</code> последовательностей. Тензор
        становится <code>[B, T, E]</code>, но ось <code>T</code> по-прежнему
        разворачивается циклом, а ось <code>B</code> — просто дополнительные строки
        в каждом матричном умножении.
      </p>
      <div class="worked-example">
        <div class="worked-label">Числовой пример · те же данные на всём пути</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Подставляем</span>
            <div class="math-display worked-math" data-tex="B=1,\quad T=3,\quad E=4"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Получаем</span>
            <div class="math-display worked-math" data-tex="X\in\mathbb R^{1\times3\times4},\quad x_t\in\mathbb R^{1\times4}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Как это прочитать:</strong> дальше в статье мы работаем с тремя шагами — входы <code>&lt;BOS&gt;</code>, <code>you</code>, <code>will</code>, а целями будут <code>you</code>, <code>will</code>, <code>pass</code>.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и используйте ← → для навигации.</p>

### Что именно попадает в ячейку на такте t

<p>
  Матрица <code>X</code> хранит фразу целиком, но ячейка никогда не видит её
  целиком: на такте <code>t</code> ей достаётся ровно одна строка. Переключите
  шаг и посмотрите, какой вектор идёт на вход и какой токен модель обязана
  предсказать.
</p>

<div class="slider-stage" id="stageTimeStep" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnSeq" viewBox="0 0 680 392" role="img" aria-label="Три такта времени: токен, его one-hot вектор и целевой токен">
<defs>
<marker id="rnSeqArrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M0,0 L10,5 L0,10 Z" fill="#5E5850"></path>
</marker>
</defs>
<text x="36" y="30" class="rn-title">Одна фраза — три такта</text>
<foreignObject x="120.8" y="45.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\text{вход}\ x_{t}"></div></foreignObject>
<text x="362" y="66" text-anchor="middle" class="rn-cap">строка X, V = 4</text>
<foreignObject x="525.8" y="45.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\text{цель}\ y_{t}"></div></foreignObject>
<text x="293" y="90" text-anchor="middle" font-size="12" fill="#5E5850">&lt;BOS&gt;</text>
<text x="339" y="90" text-anchor="middle" font-size="12" fill="#5E5850">you</text>
<text x="385" y="90" text-anchor="middle" font-size="12" fill="#5E5850">will</text>
<text x="431" y="90" text-anchor="middle" font-size="12" fill="#5E5850">pass</text>
<g data-row="1">
<text x="66" y="133" text-anchor="middle" class="rn-cap">t = 1</text>
<rect x="100" y="100" width="130" height="52" rx="9" class="rn-blue"></rect>
<text x="165" y="133" text-anchor="middle" font-size="17" font-weight="700" fill="#3576C0">&lt;BOS&gt;</text>
<rect x="270" y="100" width="46" height="52" class="rn-node"></rect>
<rect x="316" y="100" width="46" height="52" class="rn-node"></rect>
<rect x="362" y="100" width="46" height="52" class="rn-node"></rect>
<rect x="408" y="100" width="46" height="52" class="rn-node"></rect>
<text x="293" y="133" text-anchor="middle" class="rn-mono">1</text>
<text x="339" y="133" text-anchor="middle" class="rn-mono">0</text>
<text x="385" y="133" text-anchor="middle" class="rn-mono">0</text>
<text x="431" y="133" text-anchor="middle" class="rn-mono">0</text>
<path d="M 466 126 L 496 126" class="rn-flow" marker-end="url(#rnSeqArrow)"></path>
<rect x="505" y="100" width="130" height="52" rx="9" class="rn-green"></rect>
<text x="570" y="133" text-anchor="middle" font-size="17" font-weight="700" fill="#5A8C1C">you</text>
</g>
<g data-row="2">
<text x="66" y="225" text-anchor="middle" class="rn-cap">t = 2</text>
<rect x="100" y="192" width="130" height="52" rx="9" class="rn-blue"></rect>
<text x="165" y="225" text-anchor="middle" font-size="17" font-weight="700" fill="#3576C0">you</text>
<rect x="270" y="192" width="46" height="52" class="rn-node"></rect>
<rect x="316" y="192" width="46" height="52" class="rn-node"></rect>
<rect x="362" y="192" width="46" height="52" class="rn-node"></rect>
<rect x="408" y="192" width="46" height="52" class="rn-node"></rect>
<text x="293" y="225" text-anchor="middle" class="rn-mono">0</text>
<text x="339" y="225" text-anchor="middle" class="rn-mono">1</text>
<text x="385" y="225" text-anchor="middle" class="rn-mono">0</text>
<text x="431" y="225" text-anchor="middle" class="rn-mono">0</text>
<path d="M 466 218 L 496 218" class="rn-flow" marker-end="url(#rnSeqArrow)"></path>
<rect x="505" y="192" width="130" height="52" rx="9" class="rn-green"></rect>
<text x="570" y="225" text-anchor="middle" font-size="17" font-weight="700" fill="#5A8C1C">will</text>
</g>
<g data-row="3">
<text x="66" y="317" text-anchor="middle" class="rn-cap">t = 3</text>
<rect x="100" y="284" width="130" height="52" rx="9" class="rn-blue"></rect>
<text x="165" y="317" text-anchor="middle" font-size="17" font-weight="700" fill="#3576C0">will</text>
<rect x="270" y="284" width="46" height="52" class="rn-node"></rect>
<rect x="316" y="284" width="46" height="52" class="rn-node"></rect>
<rect x="362" y="284" width="46" height="52" class="rn-node"></rect>
<rect x="408" y="284" width="46" height="52" class="rn-node"></rect>
<text x="293" y="317" text-anchor="middle" class="rn-mono">0</text>
<text x="339" y="317" text-anchor="middle" class="rn-mono">0</text>
<text x="385" y="317" text-anchor="middle" class="rn-mono">1</text>
<text x="431" y="317" text-anchor="middle" class="rn-mono">0</text>
<path d="M 466 310 L 496 310" class="rn-flow" marker-end="url(#rnSeqArrow)"></path>
<rect x="505" y="284" width="130" height="52" rx="9" class="rn-green"></rect>
<text x="570" y="317" text-anchor="middle" font-size="17" font-weight="700" fill="#5A8C1C">pass</text>
</g>
<text x="36" y="370" font-size="13" fill="#5E5850">погашенные строки — это другие такты: сеть дойдёт до них по очереди, а не увидит сразу</text>
</svg>
</div>
<div class="slider-panel">
<div class="range-label">Такт времени</div>
<div class="toggle-row" role="group" aria-label="Такт времени">
<button type="button" data-seq-step="1" class="active" aria-pressed="true">t = 1</button>
<button type="button" data-seq-step="2" aria-pressed="false">t = 2</button>
<button type="button" data-seq-step="3" aria-pressed="false">t = 3</button>
</div>
<div id="rnSeqVec" class="live-number small">(1, 0, 0, 0)</div>
<div class="live-caption">вектор <code>x_t</code>, который получает ячейка</div>
<div id="rnSeqTarget" class="live-number small" style="color:#5A8C1C">you</div>
<div class="live-caption">токен, который она обязана предсказать</div>
</div>
</div>
</div>
<p class="stage-hint">Схема не перерисовывается: меняется только активная строка — ровно то, что происходит внутри цикла по времени.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> последовательность — это обычные матрицы
  плюс ось времени, по которой сеть идёт шаг за шагом. Всё остальное в RNN — ответ
  на вопрос «что передавать между соседними шагами».
</div>

---

## Часть 2. Ячейка RNN — полносвязный слой, который помнит

<p>
  Возьмём один шаг времени и забудем на минуту про рекуррентность. На вход пришёл
  вектор <code>x<sub>t</sub></code> длины <code>E</code>. Пропустим его через
  обычный линейный слой и активацию — получим вектор длины <code>H</code>.
  Это буквально то же самое, что делает первый слой полносвязной сети.
</p>

<div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + b_h\right)"></div>

<p>
  Такая сеть уже что-то умеет, но у неё есть фатальный для последовательностей
  недостаток: результат на шаге <code>t</code> зависит только от токена номер
  <code>t</code>. Слово «bank» в «river bank» и в «bank account» дало бы
  абсолютно одинаковый ответ. Нужен канал, по которому шаг может передать
  что-то следующему шагу.
</p>

<p>
  Решение простое до неприличия: возьмём <strong>тот же самый вектор
  <code>h</code></strong>, который слой выдал на прошлом шаге, и подадим его на
  вход вместе с <code>x<sub>t</sub></code> — через свою матрицу весов
  <code>W<sub>hh</sub></code>. Вектор <code>h<sub>t</sub></code> называют
  <strong>скрытым состоянием</strong>: это и выход слоя, и его память.
</p>

<div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + h_{t-1} W_{hh} + b_h\right), \qquad h_0 = 0"></div>

<p>
  Поверх скрытого состояния ставится ещё один линейный слой — он переводит память
  размера <code>H</code> в ответ размера <code>O</code>. Для задачи «предскажи
  следующий токен» <code>O = V</code>, а после него идёт softmax.
</p>

<div class="math-display" data-tex="y_t = \mathrm{softmax}\left(h_t W_{hy} + b_y\right)"></div>

<div class="callout-blue">
  <strong>Почему обычно берут tanh.</strong> Скрытое состояние подаётся само в
  себя раз за разом, поэтому его нужно удерживать в разумных пределах: без
  ограничения значения расходятся за десяток шагов. Функция <code>tanh</code>
  зажимает состояние в <code>(−1, 1)</code>, симметрична относительно нуля и имеет
  максимум производной, равный 1, — это важно для градиента, к которому мы
  вернёмся в части про обратный проход.
</div>

<p>
  Подвигайте предактивацию. Зелёная кривая — само состояние, жёлтая — величина
  <span class="math-inline" data-tex="1-h^2"></span>, производная
  <code>tanh</code>. Она понадобится в четвёртой части: именно на неё умножается
  градиент при каждом шаге назад во времени. Обратите внимание, что она никогда
  не бывает больше единицы.
</p>

<div class="slider-stage" id="stageTanh" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnTanh" viewBox="0 0 680 420" role="img" aria-label="Интерактивный график гиперболического тангенса и его производной">
<line x1="70" y1="210" x2="648" y2="210" class="rn-axis"></line>
<line x1="355" y1="52" x2="355" y2="370" class="rn-grid"></line>
<line x1="70" y1="70" x2="648" y2="70" class="rn-grid" stroke-dasharray="6 6"></line>
<text x="60" y="75" text-anchor="end" class="rn-tick">1</text>
<text x="60" y="215" text-anchor="end" class="rn-tick">0</text>
<text x="60" y="355" text-anchor="end" class="rn-tick">−1</text>
<text x="70" y="390" text-anchor="middle" class="rn-tick">−3</text>
<text x="355" y="390" text-anchor="middle" class="rn-tick">0</text>
<text x="640" y="390" text-anchor="middle" class="rn-tick">3</text>
<text x="648" y="412" text-anchor="end" class="rn-cap">предактивация a</text>
<path id="rnTanhCurve" fill="none" stroke="#73B222" stroke-width="4" stroke-linecap="round"></path>
<path id="rnTanhDeriv" fill="none" stroke="#C29E08" stroke-width="3.5" stroke-linecap="round" stroke-dasharray="9 5"></path>
<line id="rnTanhGuide" x1="355" y1="210" x2="355" y2="210" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"></line>
<circle id="rnTanhDot" cx="355" cy="210" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"></circle>
<circle id="rnTanhDotD" cx="355" cy="70" r="7" fill="#C29E08" stroke="#fff" stroke-width="3"></circle>
<foreignObject x="482.0" y="96.6" width="117" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#5A8C1C;font-weight:800" data-tex="h=\tanh a"></div></foreignObject>
<foreignObject x="482.0" y="121.6" width="80" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#8C7106;font-weight:800" data-tex="1-h^2"></div></foreignObject>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnTanhRange">Предактивация a</label>
<input id="rnTanhRange" type="range" min="-3" max="3" step="0.05" value="0.6">
<div id="rnTanhA" class="live-number">0.60</div>
<div class="live-caption">сумма вклада токена, памяти и сдвига</div>
<div id="rnTanhH" class="live-number" style="color:#5A8C1C">0.5370</div>
<div class="live-caption">состояние <code>h = tanh a</code></div>
<div id="rnTanhD" class="live-number" style="color:#8C7106">0.7116</div>
<div class="live-caption">множитель <code>1 − h²</code> для градиента</div>
</div>
</div>
</div>
<p class="stage-hint">Значение 0.6 — это первая координата предактивации <code>a₁</code> из сквозного примера, поэтому стартовое состояние на графике равно 0.5370.</p>

<div class="callout-yellow">
  <strong>Жёлтая кривая — это пропускная способность такта.</strong> Пока
  состояние близко к нулю, шаг назад почти не ослабляет градиент. Но стоит
  <code>h</code> уйти к ±1, как множитель падает почти до нуля: насыщенная ячейка
  перестаёт передавать не только сигнал вперёд, но и обучение назад.
</div>

<p>
  Разберём ячейку по деталям: сначала соберём её как обычный слой, потом увидим,
  чего ей не хватает, и достроим недостающее.
</p>

<div class="stage" id="stageCell" tabindex="0">
  <div class="stage-figure">
<svg id="cl" viewBox="0 0 960 660" role="img" aria-label="Развёрнутая схема ячейки RNN: входы, матрицы весов, скрытое состояние, выход и рекуррентная связь">
  <style>
    #cl { font-family: Helvetica, Arial, sans-serif; }
    #cl .var  { fill: #ffffff; stroke: #3576C0; stroke-width: 1.6; }
    #cl .varh { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #cl .varo { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #cl .op   { fill: #ffffff; stroke: #C29E08; stroke-width: 1.7; }
    #cl .wbox { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #cl .lblb { font-size: 17px; fill: #3576C0; }
    #cl .lbly { font-size: 17px; fill: #8C7106; }
    #cl .lblg { font-size: 17px; fill: #5A8C1C; }
    #cl .wlbl { font-size: 16px; fill: #8C7106; font-weight: 700; }
    #cl .cap  { font-size: 14px; fill: #5E5850; }
    #cl .capr { font-size: 15px; fill: #C30B0A; }
    #cl .dots { font-size: 20px; fill: #5E5850; }
    #cl .edge { stroke: #9A948C; stroke-width: 0.9; fill: none; }
    #cl .edge2{ stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #cl .curve{ stroke: #C30B0A; stroke-width: 2; fill: none; }
    #cl .divl { stroke: #C29E08; stroke-width: 1.2; }
    #cl .loop { stroke: #C29E08; stroke-width: 2; fill: none; stroke-dasharray: 7 5; }
    #cl .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="cl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="cl-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text x="205" y="32" class="legend">E — размер вектора токена</text>
  <text x="205" y="52" class="legend">H — размер скрытого состояния</text>
  <text x="205" y="72" class="legend">O — размер выхода одного шага</text>
  <text x="205" y="92" class="legend">t — номер шага времени</text>

  <g data-key="xin">
    <text x="62" y="34" class="cap" text-anchor="middle">вход шага t</text>
    <circle cx="62" cy="90"  r="26" class="var"/>
    <foreignObject x="39.5" y="70.9" width="45" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x^{1}"></div></foreignObject>
    <circle cx="62" cy="168" r="26" class="var"/>
    <foreignObject x="39.5" y="148.9" width="45" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x^{2}"></div></foreignObject>
    <text x="62" y="222" class="dots" text-anchor="middle">⋮</text>
    <circle cx="62" cy="262" r="26" class="var"/>
    <foreignObject x="39.5" y="242.9" width="45" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x^{E}"></div></foreignObject>
  </g>

  <g data-key="exh">
    <line x1="88" y1="90"  x2="314" y2="240" class="edge"/>
    <line x1="88" y1="90"  x2="314" y2="340" class="edge"/>
    <line x1="88" y1="90"  x2="314" y2="460" class="edge"/>
    <line x1="88" y1="168" x2="314" y2="240" class="edge"/>
    <line x1="88" y1="168" x2="314" y2="340" class="edge"/>
    <line x1="88" y1="168" x2="314" y2="460" class="edge"/>
    <line x1="88" y1="262" x2="314" y2="240" class="edge"/>
    <line x1="88" y1="262" x2="314" y2="340" class="edge"/>
    <line x1="88" y1="262" x2="314" y2="460" class="edge"/>
  </g>

  <g data-key="wxh">
    <rect x="110" y="286" width="80" height="36" rx="6" class="wbox"/>
    <foreignObject x="123.1" y="286.2" width="54" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106;font-weight:700" data-tex="W_{xh}"></div></foreignObject>
  </g>

  <g data-key="hsum">
    <circle cx="350" cy="240" r="36" class="op"/>
    <line x1="350" y1="205" x2="350" y2="275" class="divl"/>
    <foreignObject x="312.0" y="213.4" width="40" height="54"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="358,258 364,255 370,246 376,234 382,225 388,222" class="curve"/>
    <circle cx="350" cy="340" r="36" class="op"/>
    <line x1="350" y1="305" x2="350" y2="375" class="divl"/>
    <foreignObject x="312.0" y="313.4" width="40" height="54"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="358,358 364,355 370,346 376,334 382,325 388,322" class="curve"/>
    <circle cx="350" cy="460" r="36" class="op"/>
    <line x1="350" y1="425" x2="350" y2="495" class="divl"/>
    <foreignObject x="312.0" y="433.4" width="40" height="54"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="358,478 364,475 370,466 376,454 382,445 388,442" class="curve"/>
    <text x="350" y="530" class="cap" text-anchor="middle">сумма + активация</text>
  </g>

  <g data-key="hout">
    <line x1="386" y1="240" x2="437" y2="240" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="386" y1="340" x2="437" y2="340" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="386" y1="460" x2="437" y2="460" class="edge2" marker-end="url(#cl-arw)"/>
    <circle cx="470" cy="240" r="27" class="varh"/>
    <foreignObject x="442.2" y="220.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106;font-weight:400" data-tex="h^{1}_{t}"></div></foreignObject>
    <circle cx="470" cy="340" r="27" class="varh"/>
    <foreignObject x="442.2" y="320.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106;font-weight:400" data-tex="h^{2}_{t}"></div></foreignObject>
    <text x="470" y="408" class="dots" text-anchor="middle">⋮</text>
    <circle cx="470" cy="460" r="27" class="varh"/>
    <foreignObject x="442.2" y="440.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106;font-weight:400" data-tex="h^{H}_{t}"></div></foreignObject>
    <text x="470" y="196" class="cap" text-anchor="middle">скрытое состояние</text>
  </g>

  <g data-key="ehy">
    <line x1="497" y1="240" x2="626" y2="110" class="edge"/>
    <line x1="497" y1="240" x2="626" y2="220" class="edge"/>
    <line x1="497" y1="240" x2="626" y2="340" class="edge"/>
    <line x1="497" y1="340" x2="626" y2="110" class="edge"/>
    <line x1="497" y1="340" x2="626" y2="220" class="edge"/>
    <line x1="497" y1="340" x2="626" y2="340" class="edge"/>
    <line x1="497" y1="460" x2="626" y2="110" class="edge"/>
    <line x1="497" y1="460" x2="626" y2="220" class="edge"/>
    <line x1="497" y1="460" x2="626" y2="340" class="edge"/>
  </g>

  <g data-key="why">
    <rect x="556" y="150" width="80" height="36" rx="6" class="wbox"/>
    <foreignObject x="567.1" y="150.2" width="54" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106;font-weight:700" data-tex="W_{hy}"></div></foreignObject>
  </g>

  <g data-key="ysum">
    <circle cx="660" cy="110" r="34" class="op"/>
    <line x1="660" y1="77" x2="660" y2="143" class="divl"/>
    <foreignObject x="623.0" y="86.1" width="40" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:22px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="667,127 673,124 679,116 685,105 691,96 696,93" class="curve"/>
    <circle cx="660" cy="220" r="34" class="op"/>
    <line x1="660" y1="187" x2="660" y2="253" class="divl"/>
    <foreignObject x="623.0" y="196.1" width="40" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:22px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="667,237 673,234 679,226 685,215 691,206 696,203" class="curve"/>
    <circle cx="660" cy="340" r="34" class="op"/>
    <line x1="660" y1="307" x2="660" y2="373" class="divl"/>
    <foreignObject x="623.0" y="316.1" width="40" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:22px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="667,357 673,354 679,346 685,335 691,326 696,323" class="curve"/>
  </g>

  <g data-key="yout">
    <line x1="694" y1="110" x2="750" y2="110" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="694" y1="220" x2="750" y2="220" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="694" y1="340" x2="750" y2="340" class="edge2" marker-end="url(#cl-arw)"/>
    <circle cx="783" cy="110" r="27" class="varo"/>
    <foreignObject x="755.2" y="90.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C;font-weight:400" data-tex="y^{1}_{t}"></div></foreignObject>
    <circle cx="783" cy="220" r="27" class="varo"/>
    <foreignObject x="755.2" y="200.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C;font-weight:400" data-tex="y^{2}_{t}"></div></foreignObject>
    <text x="783" y="292" class="dots" text-anchor="middle">⋮</text>
    <circle cx="783" cy="340" r="27" class="varo"/>
    <foreignObject x="755.2" y="320.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C;font-weight:400" data-tex="y^{O}_{t}"></div></foreignObject>
    <text x="783" y="62" class="cap" text-anchor="middle">выход шага t</text>
  </g>

  <g data-key="hprev">
    <circle cx="62" cy="370" r="27" class="varh"/>
    <foreignObject x="26.8" y="353.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{1}_{t-1}"></div></foreignObject>
    <circle cx="62" cy="452" r="27" class="varh"/>
    <foreignObject x="26.8" y="435.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{2}_{t-1}"></div></foreignObject>
    <text x="62" y="518" class="dots" text-anchor="middle">⋮</text>
    <circle cx="62" cy="566" r="27" class="varh"/>
    <foreignObject x="26.8" y="549.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{H}_{t-1}"></div></foreignObject>
    <text x="95" y="596" class="cap">память прошлого шага</text>
  </g>

  <g data-key="ehh">
    <line x1="89" y1="370" x2="314" y2="240" class="edge"/>
    <line x1="89" y1="370" x2="314" y2="340" class="edge"/>
    <line x1="89" y1="370" x2="314" y2="460" class="edge"/>
    <line x1="89" y1="452" x2="314" y2="240" class="edge"/>
    <line x1="89" y1="452" x2="314" y2="340" class="edge"/>
    <line x1="89" y1="452" x2="314" y2="460" class="edge"/>
    <line x1="89" y1="566" x2="314" y2="240" class="edge"/>
    <line x1="89" y1="566" x2="314" y2="340" class="edge"/>
    <line x1="89" y1="566" x2="314" y2="460" class="edge"/>
  </g>

  <g data-key="whh">
    <rect x="110" y="430" width="80" height="36" rx="6" class="wbox"/>
    <foreignObject x="123.1" y="430.2" width="54" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106;font-weight:700" data-tex="W_{hh}"></div></foreignObject>
  </g>

  

  

  

  <g data-key="prob" data-only="1">
    <text x="530" y="500" class="capr">выход зависит только от текущего токена</text>
    <foreignObject x="530.0" y="504.6" width="377" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C30B0A;font-weight:400"><span>шаг <span data-tex="t = 2"></span> ничего не знает о шаге <span data-tex="t = 1"></span></span></div></foreignObject>
  </g>

  

  <g data-key="loop" data-only="1">
    <path d="M 470 487 L 470 612 L 62 612 L 62 596" class="loop" marker-end="url(#cl-arwy)"/>
    <foreignObject x="342.9" y="581.3" width="314" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span><span data-tex="h_t"></span> становится <span data-tex="h_{t-1}"></span> на следующем шаге</span></div></foreignObject>
  </g>

  <text x="40" y="648" class="legend">круг — величина или операция · жёлтый — параметры и память · зелёный — выход прямого хода</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="xin" data-focus="xin">
      <div class="step-kicker">Шаг 1 · вход</div>
      <h4>На вход приходит один токен</h4>
      <p>
        Вектор <code>x<sub>t</sub></code> состоит из <code>E</code> чисел. Это
        может быть one-hot из первой части или обучаемый эмбеддинг — для ячейки
        разницы нет, она видит просто вектор фиксированной длины.
      </p>
      <div class="math-display" data-tex="x_t = \left(x_t^1,\; x_t^2,\; \dots,\; x_t^E\right)"></div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hsum hout" data-focus="wxh hsum">
      <div class="step-kicker">Шаг 2 · знакомый линейный слой</div>
      <h4><span class="math-inline" data-tex="W_{xh}"></span> — это обычная матрица весов</h4>
      <p>
        Каждый вход соединён с каждым сумматором, весов ровно <code>E × H</code>.
        Сумматор складывает взвешенные входы, добавляет сдвиг и пропускает
        результат через активацию. Пока в этой схеме нет ничего рекуррентного —
        это первый слой полносвязной сети.
      </p>
      <div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + b_h\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Числовой пример · те же данные на всём пути</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Подставляем</span>
            <div class="math-display worked-math" data-tex="x_1=(1,0,0,0),\quad W_{xh}=\begin{pmatrix}0.5&amp;-0.4\\0.2&amp;0.9\\-0.6&amp;0.3\\0.7&amp;0.1\end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Получаем</span>
            <div class="math-display worked-math" data-tex="x_1 W_{xh} = (0.5,\; -0.4)"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Как это прочитать:</strong> умножение one-hot вектора на матрицу просто вынимает из неё строку номер 1. Именно поэтому <code>W<sub>xh</sub></code> при one-hot входе работает как таблица эмбеддингов.</p>
      </div>
    </div>
    <div class="step-panel" data-on="hout ehy why ysum yout" data-focus="why ysum yout">
      <div class="step-kicker">Шаг 3 · выходной слой</div>
      <h4>Из памяти размера H — в ответ размера O</h4>
      <p>
        Скрытое состояние — это внутреннее представление, его размер
        <code>H</code> выбирает инженер. Чтобы получить ответ в нужном формате,
        поверх ставится ещё одна матрица <code>W<sub>hy</sub></code> формы
        <code>[H, O]</code>. Для языковой модели <code>O</code> равно размеру
        словаря, и сверху добавляется softmax.
      </p>
      <div class="math-display" data-tex="y_t = f\left(h_t W_{hy} + b_y\right)"></div>
      <p>
        Обратите внимание: <code>W<sub>hy</sub></code> смотрит только на
        <code>h<sub>t</sub></code>. Вся история последовательности должна быть уже
        упакована в эти <code>H</code> чисел.
      </p>
    </div>
    <div class="step-panel" data-on="xin hout yout prob" data-focus="prob">
      <div class="step-kicker">Шаг 4 · чего не хватает</div>
      <h4>У такой сети нет памяти</h4>
      <p>
        Если подать ту же схему на каждый токен по очереди, получится <code>T</code>
        независимых предсказаний. Одинаковый вход всегда даст одинаковый выход,
        независимо от того, что было до него.
      </p>
      <div class="callout-red">
        <strong>Что ломается:</strong> «he» и «she» в начале предложения не влияют
        на выбор глагола в конце; закрывающая скобка не знает про открывающую;
        отрицание «не» не меняет смысл следующего слова. Задача просто не решается.
      </div>
    </div>
    <div class="step-panel" data-on="xin hout hprev" data-focus="hprev">
      <div class="step-kicker">Шаг 5 · вторая линия входов</div>
      <h4>Прошлое состояние подаётся как ещё один вход</h4>
      <p>
        Добавим слева вторую колонку: вектор <code>h<sub>t−1</sub></code> — тот
        самый, который эта же ячейка выдала на предыдущем шаге. Его длина
        <code>H</code>, потому что это буквально её собственный прошлый выход.
      </p>
      <p>
        На самом первом шаге предыдущего состояния ещё нет, поэтому берут
        <code>h<sub>0</sub> = 0</code>. Иногда его делают обучаемым параметром, но
        нулевой вектор — стандартный выбор.
      </p>
    </div>
    <div class="step-panel" data-on="xin hprev ehh whh hsum hout" data-focus="whh ehh">
      <div class="step-kicker">Шаг 6 · веса памяти</div>
      <h4><span class="math-inline" data-tex="W_{hh}"></span> решает, что помнить</h4>
      <p>
        У второй линии входов своя матрица весов <code>W<sub>hh</sub></code> формы
        <code>[H, H]</code>: она принимает <code>H</code> чисел и отдаёт
        <code>H</code> чисел в те же сумматоры. Именно эта матрица определяет, как
        старое состояние смешивается с новой информацией.
      </p>
      <div class="worked-example">
        <div class="worked-label">Числовой пример · те же данные на всём пути</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Подставляем</span>
            <div class="math-display worked-math" data-tex="h_1=(0.537,\,-0.462),\quad W_{hh}=\begin{pmatrix}0.4&amp;-0.2\\0.1&amp;0.5\end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Получаем</span>
            <div class="math-display worked-math" data-tex="h_1 W_{hh} = (0.1686,\; -0.3385)"></div>
          </div>
        </div>
        <div class="worked-trace">
          <div class="worked-trace-title">Раскрываем умножение</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">выход 1</div>
            <div class="math-display worked-trace-math" data-tex="0.537\cdot0.4 + (-0.462)\cdot0.1 = 0.1686"></div>
            <div class="worked-trace-note">первый столбец W<sub>hh</sub> собирает всё состояние в одно число</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">выход 2</div>
            <div class="math-display worked-trace-math" data-tex="0.537\cdot(-0.2) + (-0.462)\cdot0.5 = -0.3385"></div>
            <div class="worked-trace-note">второй столбец — своя, независимая комбинация тех же чисел</div>
          </div>
        </div>
        <p class="worked-reading"><strong>Как это прочитать:</strong> память не копируется, а пересчитывается: каждая координата нового состояния видит все координаты старого.</p>
      </div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hprev ehh whh hsum hout ehy why ysum yout" data-focus="hsum">
      <div class="step-kicker">Шаг 7 · формула ячейки</div>
      <h4>Два входа сходятся в одном сумматоре</h4>
      <p>
        Сумматор не различает, откуда пришло слагаемое. Он складывает вклад
        текущего токена, вклад прошлого состояния и сдвиг — и применяет активацию.
        Это и есть вся ячейка Vanilla RNN.
      </p>
      <div class="math-display" data-tex="h_t = \tanh\left(x_t W_{xh} + h_{t-1} W_{hh} + b_h\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Числовой пример · те же данные на всём пути</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Подставляем</span>
            <div class="math-display worked-math" data-tex="x_2 W_{xh}=(0.2,\,0.9),\;\; h_1 W_{hh}=(0.1686,\,-0.3385),\;\; b_h=(0.1,\,-0.1)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Получаем</span>
            <div class="math-display worked-math" data-tex="\begin{gathered}h_2=\tanh(0.4686,\;0.4615)\\=(0.4371,\;0.4313)\end{gathered}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Как это прочитать:</strong> в состоянии <code>h₂</code> уже смешаны оба токена — <code>&lt;BOS&gt;</code> и <code>you</code>. Это и есть память.</p>
      </div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hprev ehh whh hsum hout ehy why ysum yout loop" data-focus="loop">
      <div class="step-kicker">Шаг 8 · замыкание цикла</div>
      <h4>Выход шага становится входом следующего</h4><div class="math-display" data-tex="\begin{gathered}[B,H]=[B,E]\,[E,H]+[B,H]\,[H,H]+[B,H]\\{}[B,O]=[B,H]\,[H,O]+[B,O]\end{gathered}"></div>
      <p>
        Пунктирная стрелка — единственное, что отличает эту схему от двух
        полносвязных слоёв. Значение <code>h<sub>t</sub></code> не выбрасывается
        после шага, а возвращается в ту же ячейку в роли
        <code>h<sub>t−1</sub></code>.
      </p>
      <p>
        Формы всех тензоров при этом остаются такими же, как в обычной сети: обе
        матрицы весов дают результат <code>[B, H]</code>, поэтому их можно просто
        сложить.
      </p>
      <table class="shape-table">
        <tr><th>Объект</th><th>Форма</th><th>В примере</th></tr>
        <tr><td><code>x<sub>t</sub></code></td><td>[B, E]</td><td>[1, 4]</td></tr>
        <tr><td><code>W<sub>xh</sub></code></td><td>[E, H]</td><td>[4, 2]</td></tr>
        <tr><td><code>h<sub>t−1</sub></code>, <code>h<sub>t</sub></code></td><td>[B, H]</td><td>[1, 2]</td></tr>
        <tr><td><code>W<sub>hh</sub></code></td><td>[H, H]</td><td>[2, 2]</td></tr>
        <tr><td><code>W<sub>hy</sub></code></td><td>[H, O]</td><td>[2, 4]</td></tr>
        <tr><td><code>y<sub>t</sub></code></td><td>[B, O]</td><td>[1, 4]</td></tr>
      </table>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и используйте ← → для навигации.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> ячейка RNN — это линейный слой с двумя
  входами вместо одного. Новизна не в нейроне, а в том, что второй вход — это
  собственный выход слоя с предыдущего шага.
</div>

---



### От полносвязного слоя к рекуррентной ячейке

<p>
  Та же идея одной схемой: обычный полносвязный слой, ячейка RNN, у которой к входу добавилась
  память прошлого такта, и та же ячейка, развёрнутая на три такта сквозного примера.
</p>

<div class="stage-figure" style="margin-bottom:1.4em"><svg id="fig-cell" class="rnn-svg" viewBox="0 0 960 410" role="img" aria-label="Полносвязный слой, ячейка RNN с петлёй памяти и её развёртка на три такта"><style>#fig-cell text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fa-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="fa-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="fa-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker><marker id="fa-R" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="10" refY="7" orient="auto"><path d="M0,0 L14,7 L0,14 Z" fill="#C30B0A"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">От полносвязного слоя к ячейке RNN и её развёртке</text><text x="30" y="56" text-anchor="start" class="v-small">Синий: данные, жёлтый: обучаемая операция, зелёный: выход. Пунктир: память, которая уходит на следующий такт.</text><path d="M232 84 V352" class="thin" stroke-dasharray="3 4"/><path d="M502 84 V352" class="thin" stroke-dasharray="3 4"/><text x="30" y="96" text-anchor="start" class="v-small" font-weight="700">1 · полносвязный слой</text><text x="250" y="96" text-anchor="start" class="v-small" font-weight="700">2 · ячейка RNN</text><text x="520" y="96" text-anchor="start" class="v-small" font-weight="700">3 · та же ячейка на трёх тактах</text><rect x="82" y="118" width="90" height="36" rx="10" class="box-green"/><foreignObject x="82" y="119" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="y"></div></foreignObject><path d="M127 208 L127 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="57" y="208" width="140" height="70" rx="10" class="box-yellow"/><foreignObject x="57" y="210" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="W,\ b"></div></foreignObject><foreignObject x="57" y="240" width="140" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="xW+b"></div></foreignObject><path d="M127 316 L127 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="82" y="316" width="90" height="34" rx="10" class="box-blue"/><foreignObject x="82" y="316" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:400" data-tex="x"></div></foreignObject><rect x="305" y="118" width="90" height="36" rx="10" class="box-green"/><foreignObject x="305" y="119" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="y_t"></div></foreignObject><path d="M350 208 L350 157" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="354" y="164" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{hy},\ b_y"></div></foreignObject><rect x="275" y="208" width="150" height="70" rx="10" class="box-yellow"/><foreignObject x="275" y="210" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="275" y="240" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_t"></div></foreignObject><path d="M425 226 H462 V262 H429" fill="none" stroke="#C29E08" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#fa-y)"/><foreignObject x="442" y="278" width="64" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#8C7106;font-weight:400" data-tex="h_t\to h_{t-1}"></div></foreignObject><path d="M350 316 L350 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="305" y="316" width="90" height="34" rx="10" class="box-blue"/><foreignObject x="305" y="316" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:400" data-tex="x_t"></div></foreignObject><rect x="555" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="555" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_1"></div></foreignObject><path d="M590 208 L590 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="540" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="590" y="228" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="540" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M590 316 L590 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="535" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="535" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><rect x="695" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="695" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_2"></div></foreignObject><path d="M730 208 L730 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="680" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="730" y="228" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="680" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M730 316 L730 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="675" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="675" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><rect x="835" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="835" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_3"></div></foreignObject><path d="M870 208 L870 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="820" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="870" y="228" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="820" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M870 316 L870 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="815" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="815" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M512 243 L538 243" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="506" y="210" width="34" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M640 243 L678 243" class="edge-green" marker-end="url(#fa-g)"/><path d="M780 243 L818 243" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="651" y="210" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><foreignObject x="791" y="210" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><foreignObject x="30" y="368" width="194" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y=f\left(xW+b\right)"></div></foreignObject><foreignObject x="240" y="368" width="256" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right)"></div></foreignObject><foreignObject x="512" y="368" width="430" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:400"><span>одни и те же <span data-tex="W_{xh},\ W_{hh},\ b_h,\ W_{hy},\ b_y"></span> на всех тактах</span></div></foreignObject></svg></div>

<p>
  У полносвязного слоя памяти нет: пришёл вход <span class="math-inline" data-tex="x"></span>, слой посчитал <span class="math-inline" data-tex="y=f(xW+b)"></span> и больше
  об этом входе не помнит. У ячейки RNN входов два: токен <span class="math-inline" data-tex="x_t"></span> и состояние прошлого такта
  <span class="math-inline" data-tex="h_{t-1}"></span>. Из них она собирает новое состояние <span class="math-inline" data-tex="h_t"></span>, а выходной слой с <span class="math-inline" data-tex="W_{hy},\ b_y"></span>
  превращает <span class="math-inline" data-tex="h_t"></span> в выход <span class="math-inline" data-tex="y_t"></span>. Пунктирная петля во второй панели показывает, что
  <span class="math-inline" data-tex="h_t"></span> на следующем такте становится <span class="math-inline" data-tex="h_{t-1}"></span>.
</p>

<p>
  Третья панель изображает ту же петлю, развёрнутую по времени. На первом такте ячейка получает
  <span class="math-inline" data-tex="x_1"></span> (токен &lt;BOS&gt;) и <span class="math-inline" data-tex="h_0=0"></span>, на втором <span class="math-inline" data-tex="x_2"></span> (you) и <span class="math-inline" data-tex="h_1"></span>, на третьем
  <span class="math-inline" data-tex="x_3"></span> (will) и <span class="math-inline" data-tex="h_2"></span>. Поэтому <span class="math-inline" data-tex="h_3"></span> зависит от всех трёх токенов: от <span class="math-inline" data-tex="x_3"></span> напрямую,
  от <span class="math-inline" data-tex="x_2"></span> через <span class="math-inline" data-tex="h_2"></span>, от <span class="math-inline" data-tex="x_1"></span> через цепочку <span class="math-inline" data-tex="h_1\to h_2\to h_3"></span>.
</p>

<p>
  Матриц при этом не стало больше: на всех тактах работают одни и те же <span class="math-inline" data-tex="W_{xh}"></span>, <span class="math-inline" data-tex="W_{hh}"></span>,
  <span class="math-inline" data-tex="b_h"></span>, <span class="math-inline" data-tex="W_{hy}"></span>, <span class="math-inline" data-tex="b_y"></span>. Развёртка рисует цикл <code>for t in range(T)</code>, а не три
  разных слоя. Отсюда главное следствие для обучения: каждый параметр использован <span class="math-inline" data-tex="T"></span> раз, и его
  градиент будет суммой <span class="math-inline" data-tex="T"></span> вкладов.
</p>

### Типы рекуррентных сетей: где вход и где ответ

<p>
  Одна и та же ячейка решает разные задачи. Меняется только то, на каких тактах в неё подают вход и на каких
  снимают ответ. От этого зависит, где считается ошибка, поэтому до части 3 разберём пять схем и выберем ту,
  с которой работает весь сквозной пример.
</p>

<div class="stage" id="stageRnnTypes" tabindex="0" aria-label="Пять схем рекуррентной сети">
  <div class="stage-figure"><svg id="fig-types" class="rnn-svg" viewBox="0 0 960 520" role="img" aria-label="Пять схем рекуррентной сети: где вход и на каких тактах берётся ответ"><style>#fig-types text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ty-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="ty-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="ty-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">Где вход и где ответ: пять схем рекуррентной сети</text><text x="30" y="56" text-anchor="start" class="v-small">Синий: вход, жёлтый: ячейка, зелёный: выход, красный: ошибка. Пунктирный вход: сеть получает свой прошлый ответ.</text><text x="24" y="154" text-anchor="start" class="v-small">ошибка</text><text x="24" y="218" text-anchor="start" class="v-small">выход</text><text x="24" y="310" text-anchor="start" class="v-small">ячейка</text><text x="24" y="414" text-anchor="start" class="v-small">вход</text><rect x="30" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="182" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="334" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="486" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="638" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="790" y="72" width="140" height="30" rx="15" class="formula-bg"/><g data-key="c1" data-only="1"><rect x="30" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c2" data-only="1"><rect x="182" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c3" data-only="1"><rect x="334" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c4" data-only="1"><rect x="486" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c5" data-only="1"><rect x="638" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c6" data-only="1"><rect x="790" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><text x="100.0" y="92" text-anchor="middle" class="v-lbl13">one-to-one</text><text x="252.0" y="92" text-anchor="middle" class="v-lbl13">many-to-one</text><text x="404.0" y="92" text-anchor="middle" class="v-lbl13">one-to-many</text><text x="556.0" y="92" text-anchor="middle" class="v-lbl13">many-to-many</text><text x="708.0" y="92" text-anchor="middle" class="v-lbl13">seq2seq</text><text x="860.0" y="92" text-anchor="middle" class="v-lbl13">наш пример</text><g data-key="t1" data-only="1"><rect x="405.0" y="392" width="150" height="34" rx="10" class="box-blue"/><foreignObject x="405.0" y="392" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x"></span> · фото</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="270" width="150" height="70" rx="10" class="box-yellow"/><foreignObject x="405.0" y="288" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="W,\ b"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="196" width="150" height="34" rx="10" class="box-green"/><foreignObject x="405.0" y="196" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y"></span> · кошка</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="132" width="150" height="34" rx="10" class="box-red"/><foreignObject x="405.0" y="132" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Пример: фото → класс. Один вход, один ответ, одна ошибка. Памяти нет: это обычная полносвязная сеть.</span></div></foreignObject></g><g data-key="t2" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · фильм</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><text x="300" y="218" text-anchor="middle" class="v-small">выход не берём</text><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · был</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><text x="480" y="218" text-anchor="middle" class="v-small">выход не берём</text><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · отличный</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y"></span> · позитив</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Пример: отзыв «фильм был отличный» → позитив. Ответ один, из последнего состояния <span data-tex="h_3"></span>.</span></div></foreignObject></g><g data-key="t3" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x"></span> · фото</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · кошка</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="\hat y_1"></span></span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · спит</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="\hat y_2"></span></span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · &lt;EOS&gt;</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Пример: фото → подпись «кошка спит». Каждое выданное слово идёт на вход следующему такту.</span></div></foreignObject></g><g data-key="t4" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · кошка</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · сущ.</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · спит</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · глаг.</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · дома</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · нареч.</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Пример: разметка частей речи. На каждый входной токен свой ответ и своя ошибка.</span></div></foreignObject></g><g data-key="t5" data-only="1"><rect x="113.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="113.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · я</span></div></foreignObject><path d="M165 392 L165 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="113.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="165" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="113.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><text x="165" y="218" text-anchor="middle" class="v-small">выход не берём</text><rect x="239.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="239.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · люблю</span></div></foreignObject><path d="M291 392 L291 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="239.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="291" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="239.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><text x="291" y="218" text-anchor="middle" class="v-small">выход не берём</text><rect x="365.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="365.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · кошек</span></div></foreignObject><path d="M417 392 L417 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="365.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="417" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="365.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><text x="417" y="218" text-anchor="middle" class="v-small">выход не берём</text><rect x="491.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="491.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>&lt;BOS&gt;</span></div></foreignObject><path d="M543 392 L543 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="543" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="491.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_1"></div></foreignObject><path d="M543 270 L543 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="491.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · I</span></div></foreignObject><path d="M543 196 L543 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="491.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="617.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="617.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>I</span></div></foreignObject><path d="M669 392 L669 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="669" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="617.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_2"></div></foreignObject><path d="M669 270 L669 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="617.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · love</span></div></foreignObject><path d="M669 196 L669 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="617.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="743.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="743.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>love</span></div></foreignObject><path d="M795 392 L795 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="795" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="743.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_3"></div></foreignObject><path d="M795 270 L795 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="743.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · cats</span></div></foreignObject><path d="M795 196 L795 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="743.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M69.0 305 L111.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="67.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M217.0 305 L237.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M343.0 305 L363.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M469.0 305 L489.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M595.0 305 L615.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M721.0 305 L741.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M113 446 H459" class="thin"/><path d="M491 446 H847" class="thin"/><text x="286" y="464" text-anchor="middle" class="v-small">кодировщик читает фразу</text><text x="669" y="464" text-anchor="middle" class="v-small">декодировщик пишет перевод</text><foreignObject x="440.0" y="236" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:400" data-tex="s_0=h_3"></div></foreignObject><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Пример: перевод «я люблю кошек» → «I love cats». Длины входа и выхода могут различаться.</span></div></foreignObject></g><g data-key="t6" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · you</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · will</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · pass</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Наш пример: на каждом такте предсказываем следующий токен, <span data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></span>.</span></div></foreignObject></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="c1 t1" data-focus="c1"><div class="step-kicker">Шаг 1 · one-to-one</div><h4>Один к одному: точка отсчёта</h4><p>Обычная полносвязная сеть из прошлых статей: один вход <span class="math-inline" data-tex="x"></span>, один ответ <span class="math-inline" data-tex="\hat y"></span>, одна ошибка. Порядка во входе нет, поэтому скрытое состояние не нужно. Остальные схемы отличаются от неё двумя вещами: сколько тактов сеть читает вход и на каких тактах снимают ответ.</p><div class="math-display" data-tex="\hat y=\operatorname{softmax}(xW+b),\qquad \mathcal L=-\ln\hat y[\text{цель}]"></div></div>
    <div class="step-panel" data-on="c2 t2" data-focus="c2"><div class="step-kicker">Шаг 2 · many-to-one</div><h4>Много к одному: прочитать всё, ответить один раз</h4><p>Ячейка читает отзыв токен за токеном, выходы первых тактов не используются. Ответ строится только из последнего состояния <span class="math-inline" data-tex="h_T"></span>, которое видело весь отзыв. Так решают классификацию текста: тональность, спам.</p><div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right),\ \ t=1,\dots,T"></div><div class="math-display" data-tex="\hat y=\operatorname{softmax}\left(h_TW_{hy}+b_y\right),\qquad \mathcal L=-\ln\hat y[\text{цель}]"></div><p>Ошибка одна, на последнем такте. Чтобы дойти до весов на первом токене, её градиент проходит назад через все <span class="math-inline" data-tex="T"></span> ячеек.</p></div>
    <div class="step-panel" data-on="c3 t3" data-focus="c3"><div class="step-kicker">Шаг 3 · one-to-many</div><h4>Один ко многим: из одного вектора в последовательность</h4><p>Вход один: например, вектор признаков картинки на первом такте. Дальше сеть пишет подпись: на каждом такте выдаёт слово, и это слово становится входом следующего такта (пунктирные блоки). Генерация останавливается на токене &lt;EOS&gt;. При обучении на вход обычно подают правильное прошлое слово, а не выданное сетью: так ошибка одного такта не сбивает все следующие.</p><div class="math-display" data-tex="x_t=\hat y_{t-1}\ \ (t\ge 2),\qquad \mathcal L=\frac1T\sum_{t=1}^{T}\mathcal L_t"></div></div>
    <div class="step-panel" data-on="c4 t4" data-focus="c4"><div class="step-kicker">Шаг 4 · many-to-many</div><h4>Много ко многим: ответ на каждом такте</h4><p>Каждый входной токен сразу получает свой ответ: часть речи, тип именованной сущности. Ответ на такте <span class="math-inline" data-tex="t"></span> строится из <span class="math-inline" data-tex="h_t"></span>, а <span class="math-inline" data-tex="h_t"></span> видело только токены с первого по <span class="math-inline" data-tex="t"></span>-й. Ошибка своя на каждом такте, итог равен их среднему.</p><div class="math-display" data-tex="\hat y_t=\operatorname{softmax}\left(h_tW_{hy}+b_y\right),\qquad \mathcal L=\frac1T\sum_{t=1}^{T}\left(-\ln\hat y_t[\text{цель}_t]\right)"></div></div>
    <div class="step-panel" data-on="c5 t5" data-focus="c5"><div class="step-kicker">Шаг 5 · seq2seq</div><h4>Кодировщик и декодировщик</h4><p>Две RNN подряд. Кодировщик читает всю фразу без выходов, как в схеме «много к одному». Его последнее состояние становится начальной памятью декодировщика. Декодировщик пишет перевод слово за словом, как в схеме «один ко многим», начиная с &lt;BOS&gt;. Ошибки есть только на тактах декодировщика, и длины входа и выхода могут различаться: три слова на входе, сколько угодно на выходе. Веса у двух сетей обычно свои.</p><div class="math-display" data-tex="s_0=h_T^{\text{enc}},\qquad \mathcal L=\frac1{T'}\sum_{t=1}^{T'}\mathcal L_t"></div></div>
    <div class="step-panel" data-on="c6 t6" data-focus="c6"><div class="step-kicker">Шаг 6 · наш пример</div><h4>Дальше считаем схему «много ко многим»</h4><p>Сквозной пример статьи устроен как языковая модель: на вход идёт &lt;BOS&gt; you will, а цели сдвинуты на один такт вперёд: you will pass. Это схема из шага 4: ответ и ошибка на каждом такте, итог равен среднему трёх ошибок.</p><div class="math-display" data-tex="\text{цель}_t=x_{t+1}\ \ (\text{цель}_3=\text{pass}),\qquad \mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></div><p>Из-за этого в части 4 у каждого состояния <span class="math-inline" data-tex="h_t"></span> будет два источника градиента: собственная ошибка <span class="math-inline" data-tex="\mathcal L_t"></span> и следующий такт. А когда обученная модель генерирует текст, выданный токен подают на вход следующему такту, как в шаге 3.</p></div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и используйте ← → для навигации.</p>

---

## Часть 3. Ошибка на последовательности

<p>
  У полносвязной сети loss считался один раз: одно предсказание — одна ошибка. У
  RNN предсказаний может быть <code>T</code>, и от того, сколько из них попадает в
  функцию потерь, зависит вся форма задачи.
</p>

<p>
  Мы разбираем many-to-many (последний шаг сцены выше): выход есть на каждом шаге, и цель — следующий токен.
  Ошибка шага — стандартная кросс-энтропия, а поскольку <code>y<sub>t</sub></code>
  является one-hot вектором, скалярное произведение просто выбирает нужную
  координату.
</p>

<div class="math-display" data-tex="\mathcal{L}\left(\hat{y}_1,\dots,\hat{y}_T\right) = -\frac{1}{B}\sum_{n=1}^{B}\Big(\log\left(y_1 \cdot \hat{y}_1\right) + \dots + \log\left(y_T \cdot \hat{y}_T\right)\Big)"></div>

<p>
  Деление на <code>B</code> (а часто и на <code>T</code>) — не косметика.
  Без него величина градиента зависела бы от размера батча, и подобранный
  learning rate переставал бы работать при его изменении.
</p>

<p>
  Внутри одного шага это ровно та же кросс-энтропия, что и в классификации: из
  всего распределения берётся вероятность правильного токена, и от неё берётся
  минус логарифм. Подвигайте эту вероятность и посмотрите, как реагируют ошибка
  шага и ошибка всей последовательности.
</p>

<div class="slider-stage" id="stageCE" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnCE" viewBox="0 0 680 420" role="img" aria-label="Кривая минус логарифма вероятности правильного токена">
<line x1="75" y1="360" x2="648" y2="360" class="rn-axis"></line>
<line x1="75" y1="50" x2="75" y2="360" class="rn-axis"></line>
<line x1="75" y1="285" x2="648" y2="285" class="rn-grid"></line>
<line x1="75" y1="210" x2="648" y2="210" class="rn-grid"></line>
<line x1="75" y1="135" x2="648" y2="135" class="rn-grid"></line>
<line x1="75" y1="60" x2="648" y2="60" class="rn-grid"></line>
<text x="65" y="365" text-anchor="end" class="rn-tick">0</text>
<text x="65" y="290" text-anchor="end" class="rn-tick">1</text>
<text x="65" y="215" text-anchor="end" class="rn-tick">2</text>
<text x="65" y="140" text-anchor="end" class="rn-tick">3</text>
<text x="65" y="65" text-anchor="end" class="rn-tick">4</text>
<text x="75" y="386" text-anchor="middle" class="rn-tick">0</text>
<text x="355" y="386" text-anchor="middle" class="rn-tick">0.5</text>
<text x="635" y="386" text-anchor="middle" class="rn-tick">1</text>
<text x="648" y="410" text-anchor="end" class="rn-cap">вероятность правильного токена</text>
<text x="92" y="46" class="rn-cap">ошибка шага</text>
<path id="rnCECurve" fill="none" stroke="#C30B0A" stroke-width="4" stroke-linecap="round"></path>
<line id="rnCEGuide" x1="355" y1="360" x2="355" y2="210" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"></line>
<circle id="rnCEDot" cx="355" cy="210" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"></circle>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnCERange">Вероятность цели на шаге 1</label>
<input id="rnCERange" type="range" min="0.02" max="0.98" step="0.005" value="0.145">
<div id="rnCEP" class="live-number">0.145</div>
<div class="live-caption">сколько модель дала правильному токену</div>
<div id="rnCEStep" class="live-number" style="color:#A30908">1.931</div>
<div class="live-caption">ошибка шага <code>L_1 = −log p</code></div>
<div id="rnCETotal" class="live-number small" style="color:#A30908">1.521</div>
<div class="live-caption">ошибка последовательности; шаги 2 и 3 оставлены как в примере</div>
</div>
</div>
</div>
<p class="stage-hint">Единственный шаг с уверенной ошибкой поднимает среднее по всей фразе — поэтому один плохой такт заметен в loss даже на длинной последовательности.</p>

<div class="callout-red">
  <strong>Асимметрия штрафа.</strong> Разница между 0.9 и 0.7 стоит около 0.25, а
  между 0.1 и 0.02 — уже больше полутора. Кросс-энтропия почти не награждает за
  дополнительную уверенность в правильном ответе, но резко наказывает за
  уверенность в неправильном.
</div>

<div class="callout-yellow">
  <strong>Про padding.</strong> В батче последовательности обычно разной длины, и
  короткие дополняются служебным токеном <code>&lt;PAD&gt;</code>. Ошибку на этих
  позициях нужно занулять маской, иначе модель будет старательно учиться
  предсказывать пустоту. В PyTorch для этого есть
  <code>ignore_index</code> у <code>CrossEntropyLoss</code>.
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> loss у RNN — это сумма обычных loss'ов по
  шагам: кросс-энтропия считается на каждом шаге отдельно, и результаты
  складываются. Особенность RNN появляется только в том, как градиент этой суммы
  проходит назад сквозь время.
</div>

---

### Forward руками: вся фраза на числах

<p>
  До сих пор ячейка, развёртка и loss были схемами. Теперь проведём сквозной
  пример целиком: сначала каждая операция в общем виде, затем та же цепочка по
  элементам матриц, где строка — один такт, и наконец на конкретных числах до
  <span class="math-inline" data-tex="\mathcal L = 1{,}5192"></span>.
</p>

### Сеть, которую можно посчитать руками

<p>
  Напомним сквозной пример. Словарь — четыре токена: &lt;BOS&gt;, you, will, pass. Каждый токен — строка
  one-hot длины 4. На вход подаём фразу &lt;BOS&gt; you will и на каждом такте
  просим предсказать следующий токен: you, will, pass. Внутри такта четыре
  операции: ячейка складывает вклад токена и вклад памяти и сжимает сумму tanh,
  выходной слой превращает состояние в четыре логита, softmax — в вероятности,
  cross-entropy — в ошибку такта. Ошибки трёх тактов усредняются.
</p>
<div class="math-display" data-tex="h_0=0\;\xrightarrow{\;x_1\;}\;h_1\;\xrightarrow{\;x_2\;}\;h_2\;\xrightarrow{\;x_3\;}\;h_3,\qquad h_t\;\xrightarrow{\;W_{hy},\,b_y\;}\;z_t\in\mathbb{R}^{4}\;\to\;\hat y_t,\ \mathcal L_t\;\to\;\mathcal L"></div>

<div class="stage" id="stageArch" tabindex="0" aria-label="Архитектура маленькой рекуррентной сети">
  <div class="stage-figure">
<svg id="ar-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Развёрнутая RNN: три такта одного блока">
<style>#ar-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ar-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Один блок, три применения: параметры только в жёлтом</text>
<text x="30" y="56" text-anchor="start" class="v-small">Синий — данные, жёлтый — обучаемая операция, зелёный — вероятности, красный — ошибка.</text>
<g data-key="ar-x"><text x="24" y="482" text-anchor="start" class="v-small">вход</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="164.6" y="460.0" width="111" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS></span></div></foreignObject><path d="M220 460 L220 425" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="423.3" y="460.0" width="93" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M470 460 L470 425" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="668.9" y="460.0" width="102" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M720 460 L720 425" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-c"><text x="24" y="350" text-anchor="start" class="v-small">ячейка</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="134.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="155.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="384.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="405.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="634.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="655.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject></g>
<g data-key="ar-h"><path d="M40 379 L133 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="49.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M305 379 L383 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="323.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1}"></div></foreignObject><path d="M555 379 L633 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="573.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2}"></div></foreignObject><path d="M805 379 L900 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="831.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<g data-key="ar-w"><rect x="140" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><foreignObject x="24.0" y="509.3" width="733" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8C7106;font-weight:400" data-tex="\text{одни и те же}\ W_{xh},\ W_{hh},\ b_{h}\ \text{и}\ W_{hy},\ b_{y}\ \text{на всех тактах:}\ 26\ \text{параметров при любой длине}\ T"></div></foreignObject></g>
<g data-key="ar-f"><text x="24" y="291" text-anchor="start" class="v-small">выход</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="139.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><path d="M220 336 L220 309" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="389.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><path d="M470 336 L470 309" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="639.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><path d="M720 336 L720 309" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="143.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><path d="M220 266 L220 241" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="393.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><path d="M470 266 L470 241" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="643.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><path d="M720 266 L720 241" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-l"><text x="24" y="164" text-anchor="start" class="v-small">ошибка</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · цель you</span></div></foreignObject><path d="M220 204 L220 179" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · цель will</span></div></foreignObject><path d="M470 204 L470 179" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · цель pass</span></div></foreignObject><path d="M720 204 L720 179" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-L"><text x="24" y="101" text-anchor="start" class="v-small">итог</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="375.5" y="79.0" width="189" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M220 142 L410 116" class="thin"/><path d="M470 142 L470 116" class="thin"/><path d="M720 142 L530 116" class="thin"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ar-x" data-focus="ar-x"><div class="step-kicker">Шаг 1 · вход</div><h4>Три токена — три one-hot строки</h4><p>Вход — фраза &lt;BOS&gt; you will. Каждый токен становится строкой <span class="math-inline" data-tex="x_t"></span> длины 4 с единицей на месте своего номера в словаре. Это единственные данные; всё остальное сеть вычислит из них и своих весов.</p></div>
    <div class="step-panel" data-on="ar-x ar-c" data-focus="ar-c"><div class="step-kicker">Шаг 2 · ячейка</div><h4>Сумматор и tanh</h4><div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right),\qquad h_0=0"></div><p>Ячейка складывает вклад токена <span class="math-inline" data-tex="x_tW_{xh}"></span>, вклад памяти <span class="math-inline" data-tex="h_{t-1}W_{hh}"></span> и сдвиг <span class="math-inline" data-tex="b_h"></span>, затем сжимает сумму tanh. Выход <span class="math-inline" data-tex="h_t"></span> — всего два числа. В блоке 14 параметров: <span class="math-inline" data-tex="W_{xh}"></span> 4×2, <span class="math-inline" data-tex="W_{hh}"></span> 2×2 и <span class="math-inline" data-tex="b_h"></span>.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-h ar-w" data-focus="ar-h ar-w"><div class="step-kicker">Шаг 3 · развёртка</div><h4>Один блок, три применения</h4><p>Горизонтальные стрелки передают состояние дальше: <span class="math-inline" data-tex="h_t"></span> нельзя посчитать, пока не посчитано <span class="math-inline" data-tex="h_{t-1}"></span>. Три жёлтых прямоугольника — не три слоя, а один и тот же блок, нарисованный трижды; пунктир отмечает общие веса.</p></div>
    <div class="step-panel" data-on="ar-c ar-h ar-w ar-f" data-focus="ar-f"><div class="step-kicker">Шаг 4 · выходной слой</div><h4>Два числа памяти → четыре логита</h4><p>На каждом такте <span class="math-inline" data-tex="z_t=h_tW_{hy}+b_y"></span>. Выходной слой не знает ни про время, ни про историю: он видит только <span class="math-inline" data-tex="h_t"></span>. Здесь ещё 12 параметров, и они тоже общие для всех тактов.</p></div>
    <div class="step-panel" data-on="ar-f ar-s" data-focus="ar-s"><div class="step-kicker">Шаг 5 · softmax</div><h4>Логиты → распределение по словарю</h4><div class="math-display" data-tex="\hat y_t=\operatorname{softmax}(z_t)"></div><p>Экспонента и нормировка превращают четыре логита в вероятности <span class="math-inline" data-tex="\hat y_t"></span>. Правильные токены — you, will, pass: номера 1, 2, 3 при нумерации с нуля.</p></div>
    <div class="step-panel" data-on="ar-s ar-l" data-focus="ar-l"><div class="step-kicker">Шаг 6 · ошибка такта</div><h4>Своя cross-entropy на каждом такте</h4><div class="math-display" data-tex="\mathcal L_t=-\ln\hat y_t[\text{цель}_t]"></div><p>Ошибка <span class="math-inline" data-tex="\mathcal L_t"></span> смотрит только на одно число из <span class="math-inline" data-tex="\hat y_t"></span> — вероятность, назначенную правильному токену.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-h ar-w ar-f ar-s ar-l ar-L" data-focus="ar-L"><div class="step-kicker">Шаг 7 · общая ошибка</div><h4>Вся развёртка — одно число</h4><div class="math-display" data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></div><p>Три ошибки усредняются в скаляр <span class="math-inline" data-tex="\mathcal L"></span>. Именно по нему берутся производные всех 26 параметров — и каждый параметр входит в <span class="math-inline" data-tex="\mathcal L"></span> трижды, по разу на такт.</p></div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и используйте стрелки для навигации.</p>

<div class="callout">
  <strong>Двадцать шесть параметров, три применения.</strong> Ячейка хранит 14 весов,
  выходной слой — 12; tanh, softmax и cross-entropy не обучаются. Развернуть фразу
  длиной 3 или 300 — параметров останется столько же. Дальше мы проведём фразу через
  всю цепочку и вернём градиент обратно по времени.
</div>


### Forward в формулах

<p>
  Сначала общий вид каждой операции — без чисел. Ячейка — линейная операция над
  двумя входами плюс tanh; выходной слой — матричное умножение; softmax и
  cross-entropy закрывают цепочку каждого такта; усреднение сводит такты в одно
  число. Все векторы здесь — строки, поэтому матрицы весов стоят справа.
</p>

<div class="stage" id="stageFF" tabindex="0" aria-label="Forward рекуррентной сети в формулах">
  <div class="stage-figure">
<svg id="ff-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Развёрнутая RNN: три такта одного блока">
<style>#ff-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ff-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Forward: формула каждого узла развёртки</text>
<g data-key="ff-x"><text x="24" y="482" text-anchor="start" class="v-small">вход</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="164.6" y="460.0" width="111" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS></span></div></foreignObject><path d="M220 460 L220 425" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="423.3" y="460.0" width="93" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M470 460 L470 425" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="668.9" y="460.0" width="102" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M720 460 L720 425" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-c"><text x="24" y="350" text-anchor="start" class="v-small">ячейка</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="134.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="155.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="384.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="405.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="634.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="655.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject></g>
<g data-key="ff-h"><path d="M40 379 L133 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="49.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M305 379 L383 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="323.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1}"></div></foreignObject><path d="M555 379 L633 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="573.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2}"></div></foreignObject><path d="M805 379 L900 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="831.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<g data-key="ff-w"><rect x="140" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><text x="24" y="530" text-anchor="start" class="v-capy">пунктир — общие параметры: одна и та же матрица на каждом такте</text></g>
<g data-key="ff-f"><text x="24" y="291" text-anchor="start" class="v-small">выход</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="139.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><path d="M220 336 L220 309" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="389.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><path d="M470 336 L470 309" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="639.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><path d="M720 336 L720 309" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="143.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><path d="M220 266 L220 241" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="393.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><path d="M470 266 L470 241" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="643.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><path d="M720 266 L720 241" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-l"><text x="24" y="164" text-anchor="start" class="v-small">ошибка</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · цель you</span></div></foreignObject><path d="M220 204 L220 179" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · цель will</span></div></foreignObject><path d="M470 204 L470 179" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · цель pass</span></div></foreignObject><path d="M720 204 L720 179" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-L"><text x="24" y="101" text-anchor="start" class="v-small">итог</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="375.5" y="79.0" width="189" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M220 142 L410 116" class="thin"/><path d="M470 142 L470 116" class="thin"/><path d="M720 142 L530 116" class="thin"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ff-x" data-focus="ff-x"><div class="step-kicker">Шаг 1 · вход и параметры</div><h4>Что фиксировано на один forward</h4><div class="math-display" data-fwdf-tex="fx"></div><p>Три one-hot строки <span class="math-inline" data-tex="x_t"></span> и пять тензоров параметров. Параметры не меняются ни внутри такта, ни между тактами.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-w" data-focus="ff-c"><div class="step-kicker">Шаг 2 · предактивация</div><h4>Вклад токена плюс вклад памяти</h4><div class="math-display" data-fwdf-tex="fa"></div><p>Умножение one-hot строки на <span class="math-inline" data-tex="W_{xh}"></span> просто выбирает строку матрицы с номером токена. На первом такте вклад памяти равен нулю.</p></div>
    <div class="step-panel" data-on="ff-c ff-h" data-focus="ff-h"><div class="step-kicker">Шаг 3 · состояние</div><h4>tanh и передача по горизонтали</h4><div class="math-display" data-fwdf-tex="fh"></div><p>Состояние <span class="math-inline" data-tex="h_t"></span> уходит в два места: вверх, к выходному слою, и вправо, в предактивацию следующего такта. Производная tanh выражается через сам выход — это понадобится в backward.</p></div>
    <div class="step-panel" data-on="ff-h ff-f" data-focus="ff-f"><div class="step-kicker">Шаг 4 · выходной слой</div><h4>Состояние → логиты</h4><div class="math-display" data-fwdf-tex="fz"></div><p>Одна и та же пара <span class="math-inline" data-tex="W_{hy},\,b_y"></span> на каждом такте; строка <span class="math-inline" data-tex="h_t"></span> из двух чисел становится строкой из четырёх логитов.</p></div>
    <div class="step-panel" data-on="ff-f ff-s" data-focus="ff-s"><div class="step-kicker">Шаг 5 · softmax</div><h4>Логиты → вероятности</h4><div class="math-display" data-fwdf-tex="fs"></div><p>Вычитаем максимум для устойчивости и нормируем экспоненты — по строке каждого такта отдельно.</p></div>
    <div class="step-panel" data-on="ff-s ff-l" data-focus="ff-l"><div class="step-kicker">Шаг 6 · ошибка такта</div><h4>Минус логарифм правильной вероятности</h4><div class="math-display" data-fwdf-tex="fl"></div><p>Цели — те же токены, сдвинутые на одну позицию. Ошибка такта тем меньше, чем ближе вероятность цели к единице.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-h ff-w ff-f ff-s ff-l ff-L" data-focus="ff-L"><div class="step-kicker">Шаг 7 · loss</div><h4>Среднее по тактам</h4><div class="math-display" data-fwdf-tex="fL"></div><p>Усреднение делает величину градиента независимой от длины фразы: последовательность из 3 и из 300 токенов даёт ошибки одного масштаба.</p></div>
  </div>
</div>
<p class="stage-hint">Формулы даны в общем виде; ниже те же шаги проходят на конкретных числах.</p>

<div class="callout">
  <strong>Пять формул — весь прямой проход.</strong> Ячейка и выходной слой —
  линейные операции с параметрами; tanh, softmax и cross-entropy — фиксированные
  нелинейности. Backward будет этой же развёрткой, пройденной сверху вниз и справа
  налево.
</div>

### Тот же forward по элементам матриц

<p>Тот же полный прогон, но по элементам: <span class="math-inline" data-tex="x_{t,j}"></span> вместо чисел. Все такты собраны в матрицы, где строка t — одно применение блока. Сверху виден текущий шаг; при «Далее» добавляется следующая матрица.</p>

<div class="stage" id="stageSF" tabindex="0" aria-label="Тот же forward по элементам матриц">
  <div class="stage-figure">
<svg id="sf-svg" class="rnn-svg" viewBox="0 0 960 510" role="img" aria-label="Forward по элементам: вся развёртка">
<style>#sf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sf-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker><marker id="sf-ary" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C29E08"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="85.7" y="36" text-anchor="middle" font-size="12" fill="#5E5850">вход X</text><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="217.1" y="36" text-anchor="middle" font-size="12" fill="#5E5850">предактивация A</text><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="348.6" y="36" text-anchor="middle" font-size="12" fill="#5E5850">состояние H</text><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">логиты Z</text><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="565.9" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="softmax\ \hat Y"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="697.4" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>ошибки <span data-tex="\mathcal L_t"></span></span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="840.0" y="16.7" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><foreignObject x="211.3" y="42.7" width="537" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>вся развёртка по элементам: <span data-tex="X\to A\to H\to Z\to\hat Y\to\mathcal L_t\to\mathcal L"></span>; строка = такт</span></div></foreignObject>
<g data-key="sf-m0" data-only="1"><rect x="40" y="100" width="160" height="114" fill="#3576C0" fill-opacity="0.1"/><line x1="80" y1="100" x2="80" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="120" y1="100" x2="120" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="160" y1="100" x2="160" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="200" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="200" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 201 95 L 207 95 L 207 219 L 201 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="31.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="71.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="111.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,3}"></div></foreignObject><foreignObject x="151.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,4}"></div></foreignObject><foreignObject x="31.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="71.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="111.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,3}"></div></foreignObject><foreignObject x="151.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,4}"></div></foreignObject><foreignObject x="31.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="71.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><foreignObject x="111.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,3}"></div></foreignObject><foreignObject x="151.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,4}"></div></foreignObject><text x="120.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="77.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><text x="28" y="123" text-anchor="end" font-size="12" fill="#5E5850">t=1</text><text x="28" y="161" text-anchor="end" font-size="12" fill="#5E5850">t=2</text><text x="28" y="199" text-anchor="end" font-size="12" fill="#5E5850">t=3</text></g>
<g data-key="sf-a1" data-only="1"><path d="M208 157 L254 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m1" data-only="1"><rect x="262" y="100" width="112" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="318" y1="100" x2="318" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="262" y1="138" x2="374" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="262" y1="176" x2="374" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 261 95 L 255 95 L 255 219 L 261 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 375 95 L 381 95 L 381 219 L 375 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="261.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{1,1}"></div></foreignObject><foreignObject x="317.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{1,2}"></div></foreignObject><foreignObject x="261.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{2,1}"></div></foreignObject><foreignObject x="317.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{2,2}"></div></foreignObject><foreignObject x="261.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{3,1}"></div></foreignObject><foreignObject x="317.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{3,2}"></div></foreignObject><text x="318.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="275.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="A"></span> · 3×2</span></div></foreignObject></g>
<g data-key="sf-a2" data-only="1"><path d="M382 157 L428 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m2" data-only="1"><rect x="436" y="100" width="112" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="492" y1="100" x2="492" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="436" y1="138" x2="548" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="436" y1="176" x2="548" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 435 95 L 429 95 L 429 219 L 435 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 549 95 L 555 95 L 555 219 L 549 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="435.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1,1}"></div></foreignObject><foreignObject x="491.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1,2}"></div></foreignObject><foreignObject x="435.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2,1}"></div></foreignObject><foreignObject x="491.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2,2}"></div></foreignObject><foreignObject x="435.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3,1}"></div></foreignObject><foreignObject x="491.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3,2}"></div></foreignObject><text x="492.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="432.3" y="214.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="H"></div></foreignObject></g>
<g data-key="sf-fb" data-only="1"><path d="M492 246 L492 264 L318 264 L318 249" stroke="#C29E08" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#sf-ary)"/><foreignObject x="251.6" y="264.7" width="307" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#8C7106;font-weight:400"><span>строка t−1 из <span data-tex="H"></span> идёт в строку t матрицы <span data-tex="A"></span> через <span data-tex="W_{hh}"></span></span></div></foreignObject></g>
<g data-key="sf-a3" data-only="1"><path d="M556 157 L602 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m3" data-only="1"><rect x="610" y="100" width="200" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="660" y1="100" x2="660" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="710" y1="100" x2="710" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="100" x2="760" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="610" y1="138" x2="810" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="610" y1="176" x2="810" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 609 95 L 603 95 L 603 219 L 609 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 811 95 L 817 95 L 817 219 L 811 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="606.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,1}"></div></foreignObject><foreignObject x="656.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,2}"></div></foreignObject><foreignObject x="706.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,3}"></div></foreignObject><foreignObject x="756.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,4}"></div></foreignObject><foreignObject x="606.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,1}"></div></foreignObject><foreignObject x="656.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,2}"></div></foreignObject><foreignObject x="706.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,3}"></div></foreignObject><foreignObject x="756.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,4}"></div></foreignObject><foreignObject x="606.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,1}"></div></foreignObject><foreignObject x="656.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,2}"></div></foreignObject><foreignObject x="706.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,3}"></div></foreignObject><foreignObject x="756.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,4}"></div></foreignObject><text x="710.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="632.9" y="214.0" width="154" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="Z"></div></foreignObject></g>
<g data-key="sf-c1" data-only="1"><path d="M818 157 L912 157 L912 304 L20 304 L20 407 L50 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m4" data-only="1"><rect x="60" y="350" width="200" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="110" y1="350" x2="110" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="160" y1="350" x2="160" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="210" y1="350" x2="210" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="388" x2="260" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="426" x2="260" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 261 345 L 267 345 L 267 469 L 261 469" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="56.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,1}"></div></foreignObject><foreignObject x="106.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,2}"></div></foreignObject><foreignObject x="156.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,3}"></div></foreignObject><foreignObject x="206.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,4}"></div></foreignObject><foreignObject x="56.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,1}"></div></foreignObject><foreignObject x="106.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,2}"></div></foreignObject><foreignObject x="156.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,3}"></div></foreignObject><foreignObject x="206.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,4}"></div></foreignObject><foreignObject x="56.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,1}"></div></foreignObject><foreignObject x="106.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,2}"></div></foreignObject><foreignObject x="156.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,3}"></div></foreignObject><foreignObject x="206.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,4}"></div></foreignObject><text x="160.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="87.2" y="464.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\hat Y"></div></foreignObject></g>
<g data-key="sf-a5" data-only="1"><path d="M268 407 L316 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m5" data-only="1"><rect x="324" y="350" width="64" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="324" y1="388" x2="388" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="324" y1="426" x2="388" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 323 345 L 317 345 L 317 469 L 323 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 389 345 L 395 345 L 395 469 L 389 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="335.3" y="351.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{1}"></div></foreignObject><foreignObject x="335.3" y="389.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{2}"></div></foreignObject><foreignObject x="335.3" y="427.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{3}"></div></foreignObject><text x="356.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 1</text><foreignObject x="335.3" y="464.0" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L_{t}"></div></foreignObject></g>
<g data-key="sf-a6" data-only="1"><path d="M396 407 L444 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m6" data-only="1"><rect x="452" y="385" width="80" height="44" fill="#C30B0A" fill-opacity="0.12"/><path d="M 451 380 L 445 380 L 445 434 L 451 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 533 380 L 539 380 L 539 434 L 533 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="472.0" y="385.5" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111;font-weight:400" data-tex="\mathcal L"></div></foreignObject><text x="492.0" y="371" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">среднее</text><foreignObject x="472.0" y="429.0" width="40" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="sf-tab0" data-only="1"><rect x="22.0" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab1" data-only="1"><rect x="153.4" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab2" data-only="1"><rect x="284.9" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab3" data-only="1"><rect x="416.3" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab4" data-only="1"><rect x="547.7" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab5" data-only="1"><rect x="679.1" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab6" data-only="1"><rect x="810.6" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-f0" data-only="1"><rect x="34" y="94" width="172" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f1" data-only="1"><rect x="256" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f2" data-only="1"><rect x="430" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f3" data-only="1"><rect x="604" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f4" data-only="1"><rect x="54" y="344" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f5" data-only="1"><rect x="318" y="344" width="76" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f6" data-only="1"><rect x="446" y="379" width="92" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sf-m0 sf-tab0 sf-f0" data-focus="sf-f0"><div class="step-kicker">Шаг 1 · вход</div><h4>Матрица X (символьно)</h4><p>Три one-hot строки, собранные в <span class="math-inline" data-tex="X"></span> размера 3×4. Строка t — вход такта t; единица стоит в столбце своего токена.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-tab1 sf-f1" data-focus="sf-f1"><div class="step-kicker">Шаг 2 · предактивация</div><h4>X → A</h4><p><span class="math-inline" data-tex="a_{t,i}=\sum_j x_{t,j}W^{xh}_{j,i}+\sum_k h_{t-1,k}W^{hh}_{k,i}+b_{h,i}"></span>. Строка t матрицы A зависит от строки t матрицы X и строки t−1 матрицы H.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-tab2 sf-f2" data-focus="sf-f2"><div class="step-kicker">Шаг 3 · состояние</div><h4>A → H</h4><p>Поэлементно <span class="math-inline" data-tex="h_{t,i}=\tanh(a_{t,i})"></span>, форма не меняется. Пунктир — рекуррентность: строка t−1 матрицы H возвращается в строку t матрицы A, поэтому строки считаются строго сверху вниз.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-tab3 sf-f3" data-focus="sf-f3"><div class="step-kicker">Шаг 4 · выходной слой</div><h4>H → Z</h4><p><span class="math-inline" data-tex="z_{t,k}=\sum_i h_{t,i}W^{hy}_{i,k}+b_{y,k}"></span> — строка H на столбец <span class="math-inline" data-tex="W_{hy}"></span>. Здесь строки уже независимы друг от друга.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-tab4 sf-f4" data-focus="sf-f4"><div class="step-kicker">Шаг 5 · softmax</div><h4><span class="math-inline" data-tex="Z\to\hat Y"></span></h4><p><span class="math-inline" data-tex="\hat y_{t,k}=\dfrac{e^{z_{t,k}}}{\sum_j e^{z_{t,j}}}"></span> — по строкам: каждая строка <span class="math-inline" data-tex="\hat Y"></span> — распределение по словарю.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-a5 sf-m5 sf-tab5 sf-f5" data-focus="sf-f5"><div class="step-kicker">Шаг 6 · ошибки тактов</div><h4><span class="math-inline" data-tex="\hat Y\to\mathcal L_t"></span></h4><p><span class="math-inline" data-tex="\mathcal L_t=-\log \hat y_{t,c_t}"></span> — из каждой строки берём одно число, вероятность цели.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-a5 sf-m5 sf-a6 sf-m6 sf-tab6 sf-f6" data-focus="sf-f6"><div class="step-kicker">Шаг 7 · loss</div><h4><span class="math-inline" data-tex="\mathcal L_t\to\mathcal L"></span></h4><p><span class="math-inline" data-tex="\mathcal L=\tfrac13(\mathcal L_1+\mathcal L_2+\mathcal L_3)"></span>. Вся развёртка — одно число.</p></div>
  </div>
</div>
<p class="stage-hint">Полный forward развёртки: X → A → H → Z → Ŷ → ℒₜ → ℒ; строка матрицы — один такт.</p>


### Forward на числах

<p>
  Теперь те же операции на нашей фразе. Параметры маленькие и заданы вручную, модель
  пока не обучена. Главное видно в матрице <span class="math-inline" data-tex="A"></span>: на первом такте памяти нет, и
  <span class="math-inline" data-tex="a_1"></span> — просто первая строка <span class="math-inline" data-tex="W_{xh}"></span> плюс сдвиг, а начиная со второго
  такта к выбранной строке добавляется <span class="math-inline" data-tex="h_{t-1}W_{hh}"></span>. В матрице <span class="math-inline" data-tex="\hat Y"></span>
  зелёным подсвечены вероятности правильных токенов — только они попадут в loss.
</p>

<div class="stage numeric-stage" id="stageFN" tabindex="0" aria-label="Числа прямого прохода">
  <div class="stage-figure">
<svg id="fn-svg" class="rnn-svg" viewBox="0 0 960 510" role="img" aria-label="Числа прямого прохода по тактам">
<style>#fn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="fn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker><marker id="fn-ary" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C29E08"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="85.7" y="36" text-anchor="middle" font-size="12" fill="#5E5850">вход X</text><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="217.1" y="36" text-anchor="middle" font-size="12" fill="#5E5850">предактивация A</text><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="348.6" y="36" text-anchor="middle" font-size="12" fill="#5E5850">состояние H</text><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">логиты Z</text><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="565.9" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="softmax\ \hat Y"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="697.4" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>ошибки <span data-tex="\mathcal L_t"></span></span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="840.0" y="16.7" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><text x="480" y="62" text-anchor="middle" font-size="12" fill="#5E5850">каждый шаг добавляет матрицу; строка матрицы — один такт, пунктир — память</text>
<g data-key="fn-m0" data-only="1"><rect x="40" y="100" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="138" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="176" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 201 95 L 207 95 L 207 219 L 201 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><text x="60.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="100.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="140.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="180.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="60.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="100.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="140.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="180.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="60.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="100.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="140.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="180.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="120.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="77.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><text x="28" y="123" text-anchor="end" font-size="12" fill="#5E5850">t=1</text><text x="28" y="161" text-anchor="end" font-size="12" fill="#5E5850">t=2</text><text x="28" y="199" text-anchor="end" font-size="12" fill="#5E5850">t=3</text></g>
<g data-key="fn-a1" data-only="1"><path d="M208 157 L254 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m1" data-only="1"><rect x="262" y="100" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="100" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="262" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="262" y="176" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="176" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 261 95 L 255 95 L 255 219 L 261 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 375 95 L 381 95 L 381 219 L 375 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="318.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="275.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="A"></span> · 3×2</span></div></foreignObject></g>
<g data-key="fn-a2" data-only="1"><path d="M382 157 L428 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m2" data-only="1"><rect x="436" y="100" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="100" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="436" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="436" y="176" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="176" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 435 95 L 429 95 L 429 219 L 435 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 549 95 L 555 95 L 555 219 L 549 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="492.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="432.3" y="214.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="H"></div></foreignObject></g>
<g data-key="fn-fb" data-only="1"><path d="M492 246 L492 264 L318 264 L318 249" stroke="#C29E08" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#fn-ary)"/><foreignObject x="251.6" y="264.7" width="307" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#8C7106;font-weight:400"><span>строка t−1 из <span data-tex="H"></span> идёт в строку t матрицы <span data-tex="A"></span> через <span data-tex="W_{hh}"></span></span></div></foreignObject></g>
<g data-key="fn-a3" data-only="1"><path d="M556 157 L602 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m3" data-only="1"><rect x="610" y="100" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="100" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="100" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="100" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="610" y="138" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="610" y="176" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="176" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="176" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="176" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 609 95 L 603 95 L 603 219 L 609 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 811 95 L 817 95 L 817 219 L 811 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="710.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="632.9" y="214.0" width="154" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="Z"></div></foreignObject></g>
<g data-key="fn-c1" data-only="1"><path d="M818 157 L912 157 L912 304 L20 304 L20 407 L50 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m4" data-only="1"><rect x="60" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="350" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="388" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="426" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 261 345 L 267 345 L 267 469 L 261 469" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="160.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="87.2" y="464.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\hat Y"></div></foreignObject></g>
<g data-key="fn-a5" data-only="1"><path d="M268 407 L316 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m5" data-only="1"><rect x="324" y="350" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="324" y="388" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="324" y="426" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 323 345 L 317 345 L 317 469 L 323 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 389 345 L 395 345 L 395 469 L 389 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="356.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 1</text><foreignObject x="335.3" y="464.0" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L_{t}"></div></foreignObject></g>
<g data-key="fn-a6" data-only="1"><path d="M396 407 L444 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m6" data-only="1"><rect x="452" y="385" width="80" height="44" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 451 380 L 445 380 L 445 434 L 451 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 533 380 L 539 380 L 539 434 L 533 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="492.0" y="371" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">среднее</text><foreignObject x="472.0" y="429.0" width="40" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="fn-tab0" data-only="1"><rect x="22.0" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab1" data-only="1"><rect x="153.4" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab2" data-only="1"><rect x="284.9" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab3" data-only="1"><rect x="416.3" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab4" data-only="1"><rect x="547.7" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab5" data-only="1"><rect x="679.1" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab6" data-only="1"><rect x="810.6" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-f0" data-only="1"><rect x="34" y="94" width="172" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f1" data-only="1"><rect x="256" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f2" data-only="1"><rect x="430" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f3" data-only="1"><rect x="604" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f4" data-only="1"><rect x="54" y="344" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f5" data-only="1"><rect x="318" y="344" width="76" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f6" data-only="1"><rect x="446" y="379" width="92" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fn-m0 fn-tab0 fn-f0" data-focus="fn-f0"><div class="step-kicker">Шаг 1 · вход</div><h4>Три one-hot строки</h4><div class="math-display" data-fwdn-tex="fx"></div><div class="math-display" data-fwdn-tex="fw"></div><p>Умножение на one-hot строку ничего не считает — оно выбирает строку <span class="math-inline" data-tex="W_{xh}"></span>: <span class="math-inline" data-tex="x_tW_{xh}"></span> равно строке с номером токена.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-tab1 fn-f1" data-focus="fn-f1"><div class="step-kicker">Шаг 2 · предактивация</div><h4>Память включается со второго такта</h4><div class="math-display" data-fwdn-tex="fa"></div><p><span class="math-inline" data-tex="a_1=(0{,}5;\,-0{,}4)+(0{,}1;\,-0{,}1)"></span> — вклада памяти нет. Во второй строке к выбранной строке <span class="math-inline" data-tex="W_{xh}"></span> добавляется <span class="math-inline" data-tex="h_1W_{hh}"></span>.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-tab2 fn-f2" data-focus="fn-f2"><div class="step-kicker">Шаг 3 · состояние</div><h4>tanh зажимает всё в (−1, 1)</h4><div class="math-display" data-fwdn-tex="fh"></div><p>Знаки состояния меняются от такта к такту: h₁ разнознаковое, h₂ положительное, h₃ снова разнознаковое. Память перезаписывается, а не накапливается.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-tab3 fn-f3" data-focus="fn-f3"><div class="step-kicker">Шаг 4 · выходной слой</div><h4>Два числа → четыре логита</h4><div class="math-display" data-fwdn-tex="fz"></div><p>Каждая строка Z — оценки всех четырёх токенов словаря на своём такте.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-tab4 fn-f4" data-focus="fn-f4"><div class="step-kicker">Шаг 5 · softmax</div><h4>Вероятности токенов</h4><div class="math-display" data-fwdn-tex="fs"></div><p>Зелёным — вероятности правильных токенов: 0,146, 0,269 и 0,267. На первом такте модель дала цели you меньше всех.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-a5 fn-m5 fn-tab5 fn-f5" data-focus="fn-f5"><div class="step-kicker">Шаг 6 · ошибки тактов</div><h4>Три числа</h4><div class="math-display" data-fwdn-tex="fl"></div><p>Самая большая ошибка — на первом такте, где правильному you досталась самая маленькая вероятность в строке.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-a5 fn-m5 fn-a6 fn-m6 fn-tab6 fn-f6" data-focus="fn-f6"><div class="step-kicker">Шаг 7 · loss</div><h4>Одно число</h4><div class="math-display" data-fwdn-tex="fL"></div><p>Случайная модель на словаре из четырёх токенов дала бы <span class="math-inline" data-tex="\log 4\approx1{,}386"></span>. Необученные веса пока хуже случайного угадывания — есть что оптимизировать.</p></div>
  </div>
</div>
<p class="stage-hint">Числа в матрицах и формулах согласованы: и то, и другое посчитано одним скриптом, округление — только при выводе.</p>

<div class="callout">
  <strong>Из двенадцати вероятностей в loss попадают три.</strong> Только
  <span class="math-inline" data-tex="\hat y_{1,\text{you}}"></span>, <span class="math-inline" data-tex="\hat y_{2,\text{will}}"></span> и
  <span class="math-inline" data-tex="\hat y_{3,\text{pass}}"></span> входят в <span class="math-inline" data-tex="\mathcal L"></span>, но градиент получит каждая
  клетка <span class="math-inline" data-tex="\hat Y"></span> — через нормировку softmax. А строка <span class="math-inline" data-tex="W_{xh}"></span> для токена
  pass не участвовала ни в одном такте: pass ни разу не был входом.
</div>


### Что forward обязан запомнить

<p>
  Backward — это цепное правило, применённое по развёртке сверху вниз и справа
  налево. Чтобы посчитать локальную производную каждого узла, нужны величины,
  вычисленные в forward. Их больше, чем у обычной сети: всё хранится для каждого
  такта.
</p>

<table class="shape-table">
  <thead><tr><th>Что помним</th><th>Форма</th><th>Зачем в backward</th></tr></thead>
  <tbody>
    <tr><td><code>X</code> (one-hot входы)</td><td><code>3×4</code></td><td>для <code>dW_xh = Xᵀ·Δ</code>; заодно показывает, какие строки <code>W_xh</code> вообще получат градиент</td></tr>
    <tr><td>состояния <code>h₀, h₁, h₂, h₃</code></td><td><code>4×2</code></td><td><code>h_(t−1)</code> — для <code>dW_hh</code>, <code>h_t</code> — для <code>dW_hy</code> и производной tanh <code>1 − h_t²</code></td></tr>
    <tr><td><code>Ŷ</code> (softmax)</td><td><code>3×4</code></td><td>для <code>dZ = (Ŷ − Y)/T</code></td></tr>
    <tr><td>номера целей <code>c_t</code></td><td><code>3</code></td><td>строят one-hot <code>Y</code> для того же старта</td></tr>
    <tr><td>сами <code>W_hy</code>, <code>W_hh</code></td><td><code>2×4</code>, <code>2×2</code></td><td>разворачивают градиент: <code>dZ·W_hyᵀ</code> и <code>δ_(t+1)·W_hhᵀ</code></td></tr>
  </tbody>
</table>

<div class="math-display" data-tex="\delta_t=\bigl(dz_t\,W_{hy}^{\top}+\delta_{t+1}W_{hh}^{\top}\bigr)\odot\left(1-h_t^{2}\right),\qquad \frac{\partial \mathcal L}{\partial W_{hh}}=\sum_t h_{t-1}^{\top}\delta_t,\qquad \frac{\partial \mathcal L}{\partial W_{xh}}=\sum_t x_t^{\top}\delta_t"></div>

<div class="callout-blue">
  <strong>Память — плата за время.</strong> В отличие от числа параметров, объём
  сохранённого растёт линейно с длиной фразы: все состояния, все предсказания и все
  входы нужны в backward. Предактивации <span class="math-inline" data-tex="a_t"></span> хранить не обязательно —
  производная tanh выражается через <span class="math-inline" data-tex="h_t"></span>.
</div>

---

## Часть 4. Backpropagation through time: развёрнутый граф и обратный путь ошибки

<p>
  Обучать нужно те же параметры, что работают в прямом проходе: матрицы <span class="math-inline" data-tex="W_{xh}"></span>, <span class="math-inline" data-tex="W_{hh}"></span>,
  <span class="math-inline" data-tex="W_{hy}"></span> и сдвиги <span class="math-inline" data-tex="b_h"></span>, <span class="math-inline" data-tex="b_y"></span>. Для каждого надо ответить на вопрос «на сколько
  изменится ошибка, если чуть шевельнуть это число». Ответ собирается цепным правилом, но у цепочки
  появляется новое измерение: время. Сцена ниже повторяет развёртку из части 3 и проходит её в обратную
  сторону: сверху вниз, от общей ошибки к весам, и справа налево, от третьего такта к первому.
</p>

<div class="stage" id="stageBptt" tabindex="0" aria-label="Обратный проход по развёрнутой RNN по шагам">
  <div class="stage-figure"><svg id="fig-bptt" class="rnn-svg" viewBox="0 0 960 552" role="img" aria-label="Обратный проход по развёрнутой RNN по шагам: от ошибки к весам и от третьего такта к первому"><style>#fig-bptt text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fb-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="fb-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="fb-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker><marker id="fb-R" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="10" refY="7" orient="auto"><path d="M0,0 L14,7 L0,14 Z" fill="#C30B0A"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">Тот же граф, обратный ход: градиент идёт сверху вниз и справа налево</text><text x="30" y="56" text-anchor="start" class="v-small">Блоки те же, что в развёртке части 3. На каждом шаге добавляется следующий градиент, формулы и числа в описании.</text><text x="24" y="101" text-anchor="start" class="v-small">итог</text><text x="24" y="164" text-anchor="start" class="v-small">ошибка</text><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><text x="24" y="291" text-anchor="start" class="v-small">выход</text><text x="24" y="384" text-anchor="start" class="v-small">ячейка</text><text x="24" y="482" text-anchor="start" class="v-small">вход</text><rect x="410" y="78" width="220" height="36" rx="10" class="box-red"/><foreignObject x="410" y="79" width="220" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><rect x="165" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="165" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · цель you</span></div></foreignObject><rect x="165" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="165" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><rect x="165" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="165" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><rect x="165" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="250" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="165" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="165" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M250 460 L250 424" class="thin"/><rect x="180" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="180" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><rect x="435" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="435" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · цель will</span></div></foreignObject><rect x="435" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="435" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><rect x="435" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="435" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><rect x="435" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="520" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="435" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="435" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M520 460 L520 424" class="thin"/><rect x="450" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="450" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><rect x="705" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="705" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · цель pass</span></div></foreignObject><rect x="705" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="705" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><rect x="705" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="705" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><rect x="705" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="790" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="705" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="705" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M790 460 L790 424" class="thin"/><rect x="720" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="720" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><foreignObject x="24" y="512" width="900" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>Каждая <span data-tex="\delta_t"></span> собирает градиент от своей ошибки и от будущих тактов, поэтому счёт идёт от <span data-tex="t=3"></span> к <span data-tex="t=1"></span>.</span></div></foreignObject><g data-key="gL" data-only="1"><path d="M460 114 L250 140" class="edge-red" marker-end="url(#fb-r)"/><path d="M520 114 L520 140" class="edge-red" marker-end="url(#fb-r)"/><path d="M580 114 L790 140" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="320" y="100" width="40" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject><foreignObject x="526" y="112" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject><foreignObject x="680" y="100" width="40" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject></g><g data-key="gz" data-only="1"><path d="M250 176 L250 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M250 238 L250 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="260" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_1"></div></foreignObject><path d="M520 176 L520 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M520 238 L520 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="530" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_2"></div></foreignObject><path d="M790 176 L790 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M790 238 L790 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="800" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_3"></div></foreignObject></g><g data-key="gout" data-only="1"><path d="M250 306 L250 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="260" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_1"></div></foreignObject><path d="M520 306 L520 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="530" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_2"></div></foreignObject><path d="M790 306 L790 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="800" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_3"></div></foreignObject></g><g data-key="gwhy" data-only="1"><foreignObject x="338" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_1^{\top}dz_1"></div></foreignObject><foreignObject x="608" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_2^{\top}dz_2"></div></foreignObject><foreignObject x="878" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_3^{\top}dz_3"></div></foreignObject></g><g data-key="g3" data-only="1"><foreignObject x="796" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_3"></div></foreignObject><foreignObject x="883" y="384" width="60" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\delta_4=0"></div></foreignObject></g><g data-key="f3" data-only="1"><rect x="699" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="g2" data-only="1"><path d="M705 400 L607 400" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="607.0" y="364" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\delta_3W_{hh}^{\top}"></div></foreignObject><foreignObject x="526" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_2"></div></foreignObject></g><g data-key="f2" data-only="1"><rect x="429" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="g1" data-only="1"><path d="M435 400 L337 400" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="337.0" y="364" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\delta_2W_{hh}^{\top}"></div></foreignObject><foreignObject x="256" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_1"></div></foreignObject></g><g data-key="f1" data-only="1"><rect x="159" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="gw" data-only="1"><foreignObject x="166" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_1^{\top}\delta_1"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="73" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_0^{\top}\delta_1"></div></foreignObject></g><foreignObject x="436" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_2^{\top}\delta_2"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="343" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_1^{\top}\delta_2"></div></foreignObject></g><foreignObject x="706" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_3^{\top}\delta_3"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="613" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_2^{\top}\delta_3"></div></foreignObject></g></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gL" data-focus="gL"><div class="step-kicker">Шаг 1 · старт</div><h4>Общая ошибка делится поровну между тактами</h4><p>Прямой проход сделан: фраза прошла три такта, и <span class="math-inline" data-tex="\mathcal L=1{,}5192"></span>. Нужно узнать, как эта ошибка изменится от каждого из пяти параметров <span class="math-inline" data-tex="W_{xh},\ W_{hh},\ b_h,\ W_{hy},\ b_y"></span>. Начинаем сверху. Общая ошибка равна среднему трёх ошибок тактов, а производная среднего по каждому слагаемому равна <span class="math-inline" data-tex="1/3"></span>: если <span class="math-inline" data-tex="\mathcal L_2"></span> вырастет на 0,3, то <span class="math-inline" data-tex="\mathcal L"></span> вырастет на 0,1.</p><div class="math-display" data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right),\qquad \frac{\partial\mathcal L}{\partial\mathcal L_t}=\frac13"></div></div>
    <div class="step-panel" data-on="gL gz" data-focus="gz"><div class="step-kicker">Шаг 2 · softmax и логиты</div><h4>Предсказание минус правда</h4><p>Производные cross-entropy и softmax берут вместе, тогда градиент по логитам <span class="math-inline" data-tex="z_t"></span> сводится к разности вероятностей <span class="math-inline" data-tex="\hat y_t"></span> и one-hot строки цели <span class="math-inline" data-tex="y_t"></span>. Тройка в знаменателе пришла из усреднения на шаге 1.</p><div class="math-display" data-tex="dz_t=\frac{\partial\mathcal L}{\partial z_t}=\frac{\hat y_t-y_t}{3}"></div><p>На первом такте цель you, это второй токен словаря, поэтому <span class="math-inline" data-tex="y_1=(0,\,1,\,0,\,0)"></span>:</p><div class="math-display" data-tex="\begin{gathered}dz_1=\tfrac13\bigl[(0{,}3698;\ 0{,}1458;\ 0{,}2736;\ 0{,}2108)-(0;\ 1;\ 0;\ 0)\bigr]\\=(0{,}1233;\ -0{,}2847;\ 0{,}0912;\ 0{,}0703)\end{gathered}"></div><p>Отрицательна только координата правильного токена: шаг обучения поднимет его логит и опустит остальные.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy" data-focus="gout gwhy"><div class="step-kicker">Шаг 3 · выходной слой</div><h4>Градиент возвращается в состояние</h4><p>Логиты считаются как <span class="math-inline" data-tex="z_t=h_tW_{hy}+b_y"></span>. Отсюда градиент идёт в две стороны. В состояние <span class="math-inline" data-tex="h_t"></span> он возвращается через транспонированную матрицу (красные стрелки вниз). В параметры выходного слоя каждый такт добавляет свой вклад <span class="math-inline" data-tex="h_t^{\top}dz_t"></span> (жёлтые подписи), и вклады складываются, потому что одна и та же <span class="math-inline" data-tex="W_{hy}"></span> стоит на всех трёх тактах.</p><div class="math-display" data-tex="dh_t^{\text{out}}=dz_t\,W_{hy}^{\top},\qquad dW_{hy}=\sum_t h_t^{\top}dz_t,\qquad db_y=\sum_t dz_t"></div><div class="math-display" data-tex="\begin{gathered}dh_1^{\text{out}}=(0{,}2664;\ -0{,}2199)\\dh_2^{\text{out}}=(-0{,}1995;\ 0{,}0215)\\dh_3^{\text{out}}=(-0{,}0491;\ -0{,}0587)\end{gathered}"></div><p>Например, <span class="math-inline" data-tex="0{,}2664=0{,}1233\cdot0{,}3+(-0{,}2847)(-0{,}5)+0{,}0912\cdot0{,}8+0{,}0703\cdot0{,}2"></span>: строка <span class="math-inline" data-tex="dz_1"></span> умножена на первую строку <span class="math-inline" data-tex="W_{hy}"></span>.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 f3" data-focus="g3 f3"><div class="step-kicker">Шаг 4 · третий такт</div><h4>У последнего такта будущего нет</h4><p>Состояние <span class="math-inline" data-tex="h_t"></span> использовано дважды: в своём выходе <span class="math-inline" data-tex="z_t"></span> и в следующей ячейке. Поэтому градиент по <span class="math-inline" data-tex="h_t"></span> складывается из двух частей. У третьего такта следующего нет, вторая часть равна нулю, и <span class="math-inline" data-tex="dh_3"></span> совпадает с <span class="math-inline" data-tex="dh_3^{\text{out}}"></span>.</p><div class="math-display" data-tex="\begin{gathered}dh_t=dh_t^{\text{out}}+\delta_{t+1}W_{hh}^{\top}\\\delta_4=0\ \Rightarrow\ dh_3=dh_3^{\text{out}}=(-0{,}0491;\ -0{,}0587)\end{gathered}"></div><p>Дальше tanh. Состояние <span class="math-inline" data-tex="h_t=\tanh(a_t)"></span>, производная tanh равна <span class="math-inline" data-tex="1-h_t^2"></span>, и каждая координата умножается на свой множитель. Результат <span class="math-inline" data-tex="\delta_t"></span> означает градиент по предактивации <span class="math-inline" data-tex="a_t"></span>.</p><div class="math-display" data-tex="\begin{gathered}\delta_3=dh_3\odot\left(1-h_3^{2}\right)=(-0{,}0491;\ -0{,}0587)\odot(0{,}9245;\ 0{,}8995)\\=(-0{,}0454;\ -0{,}0528)\end{gathered}"></div></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 f2" data-focus="g2 f2"><div class="step-kicker">Шаг 5 · второй такт</div><h4>Градиент приходит из будущего</h4><p>Теперь вторая часть не нуль. <span class="math-inline" data-tex="h_2"></span> входило в третью ячейку через <span class="math-inline" data-tex="W_{hh}"></span>, поэтому <span class="math-inline" data-tex="\delta_3"></span> возвращается назад через <span class="math-inline" data-tex="W_{hh}^{\top}"></span> (горизонтальная стрелка) и прибавляется к градиенту от собственного выхода.</p><div class="math-display" data-tex="\begin{gathered}\delta_3W_{hh}^{\top}=\bigl(-0{,}0454\cdot0{,}4+(-0{,}0528)(-0{,}2);\\-0{,}0454\cdot0{,}1+(-0{,}0528)\cdot0{,}5\bigr)\\=(-0{,}0076;\ -0{,}0309)\end{gathered}"></div><div class="math-display" data-tex="\begin{gathered}dh_2=dh_2^{\text{out}}+\delta_3W_{hh}^{\top}\\=(-0{,}1995;\ 0{,}0215)+(-0{,}0076;\ -0{,}0309)\\=(-0{,}2071;\ -0{,}0095)\end{gathered}"></div><div class="math-display" data-tex="\delta_2=dh_2\odot(0{,}8090;\ 0{,}8140)=(-0{,}1676;\ -0{,}0077)"></div></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 g1 f1" data-focus="g1 f1"><div class="step-kicker">Шаг 6 · первый такт</div><h4>Тот же шаг ещё раз</h4><p>Правило то же: градиент от выхода плюс то, что пришло со второго такта. Для <span class="math-inline" data-tex="\delta_1"></span> нужна <span class="math-inline" data-tex="\delta_2"></span>, для <span class="math-inline" data-tex="\delta_2"></span> нужна <span class="math-inline" data-tex="\delta_3"></span>, поэтому порядок счёта обратный прямому проходу.</p><div class="math-display" data-tex="\begin{gathered}\delta_2W_{hh}^{\top}=(-0{,}0655;\ -0{,}0206)\\dh_1=(0{,}2664;\ -0{,}2199)+(-0{,}0655;\ -0{,}0206)\\=(0{,}2009;\ -0{,}2405)\end{gathered}"></div><div class="math-display" data-tex="\delta_1=dh_1\odot(0{,}7116;\ 0{,}7864)=(0{,}1429;\ -0{,}1891)"></div><p>Вклад из будущего здесь меньше собственного: первая координата <span class="math-inline" data-tex="-0{,}0655"></span> против <span class="math-inline" data-tex="0{,}2664"></span>.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 g1 gw" data-focus="gw"><div class="step-kicker">Шаг 7 · веса ячейки</div><h4>Сумма вкладов трёх тактов</h4><p>Предактивация <span class="math-inline" data-tex="a_t=x_tW_{xh}+h_{t-1}W_{hh}+b_h"></span>. Каждый такт добавляет свой вклад в градиент каждой матрицы (жёлтые подписи), и вклады складываются. Вход <span class="math-inline" data-tex="x_t"></span> one-hot, поэтому <span class="math-inline" data-tex="x_t^{\top}\delta_t"></span> кладёт <span class="math-inline" data-tex="\delta_t"></span> в строку <span class="math-inline" data-tex="W_{xh}"></span> своего токена. У <span class="math-inline" data-tex="h_0=0"></span> вклад в <span class="math-inline" data-tex="dW_{hh}"></span> нулевой.</p><div class="math-display" data-tex="dW_{xh}=\sum_t x_t^{\top}\delta_t,\qquad dW_{hh}=\sum_t h_{t-1}^{\top}\delta_t,\qquad db_h=\sum_t\delta_t"></div><div class="math-display" data-tex="dW_{xh}=\begin{bmatrix}0{,}1429&amp;-0{,}1891\\-0{,}1676&amp;-0{,}0077\\-0{,}0454&amp;-0{,}0528\\0&amp;0\end{bmatrix}\begin{matrix}\leftarrow \langle\text{BOS}\rangle\\ \leftarrow \text{you}\\ \leftarrow \text{will}\\ \leftarrow \text{pass}\end{matrix}"></div><div class="math-display" data-tex="db_h=\delta_1+\delta_2+\delta_3=(-0{,}0700;\ -0{,}2496)"></div><p>Строка pass нулевая: этот токен ни разу не был на входе.</p></div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и используйте ← → для навигации.</p>

<p>
  Если раскрыть рекурсию, в <span class="math-inline" data-tex="\delta_1"></span> окажутся три слагаемых: от <span class="math-inline" data-tex="\mathcal L_1"></span> напрямую, от
  <span class="math-inline" data-tex="\mathcal L_2"></span> через <span class="math-inline" data-tex="h_2"></span> и от <span class="math-inline" data-tex="\mathcal L_3"></span> через <span class="math-inline" data-tex="h_3"></span> и <span class="math-inline" data-tex="h_2"></span>. Каждый шаг
  назад по горизонтальной стрелке умножает вклад на <span class="math-inline" data-tex="W_{hh}^{\top}"></span> и на <span class="math-inline" data-tex="1-h^2"></span>. К этому
  произведению мы вернёмся в части 5, когда будем разбирать затухающий градиент.
</p>

<div class="callout">
  <strong>Главная мысль части:</strong> BPTT — это обычный backpropagation по
  развёрнутому графу. Единственное отличие: параметр использован <code>T</code>
  раз, поэтому его градиент — сумма <code>T</code> вкладов, а вклад далёкого шага
  проходит через произведение множителей <code>∂hᵗ/∂hᵗ⁻¹</code>.
</div>

---

### BPTT руками: формулы, числа и шаг обучения

<p>
  Развёрнутый граф показал, куда течёт градиент. Теперь пройдём этот путь на той
  же фразе, что и в прямом проходе: общая формула каждой локальной производной,
  затем матрицы градиентов по элементам, затем числа — до
  <span class="math-inline" data-tex="dW_{xh}"></span>, <span class="math-inline" data-tex="dW_{hh}"></span>,
  <span class="math-inline" data-tex="dW_{hy}"></span>. В конце сверим результат с численным градиентом и
  сделаем один шаг обучения.
</p>

### Backward в формулах

<p>
  Идём сверху вниз и справа налево. Softmax с cross-entropy дают знакомый старт —
  «предсказание минус правда», только поделённое на T из-за усреднения. Дальше
  выходной слой, затем главное отличие от обычной сети: в <span class="math-inline" data-tex="dh_t"></span> сходятся два
  потока — от собственного выхода и из будущего такта. Потом tanh и, наконец, общие
  веса, которые собирают вклады всех тактов.
</p>

<div class="stage" id="stageBF" tabindex="0" aria-label="Backward рекуррентной сети в формулах">
  <div class="stage-figure">
<svg id="bf-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Обратный проход по развёрнутой RNN">
<style>#bf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bf-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#C30B0A"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Backward: локальная производная каждого узла</text>
<text x="30" y="56" text-anchor="start" class="v-small">Красные стрелки идут сверху вниз и справа налево: градиент разворачивается по сохранённой развёртке.</text>
<g data-key="bf-L"><text x="24" y="101" text-anchor="start" class="v-small">итог</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="388.6" y="79.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\partial\mathcal L/\partial\mathcal L_t"></div></foreignObject><path d="M410 116 L220 139" class="edge-red" marker-end="url(#bf-arrow)"/><path d="M470 116 L470 139" class="edge-red" marker-end="url(#bf-arrow)"/><path d="M530 116 L720 139" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-l"><text x="24" y="164" text-anchor="start" class="v-small">ошибка</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · цель you</span></div></foreignObject><path d="M220 176 L220 201" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · цель will</span></div></foreignObject><path d="M470 176 L470 201" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · цель pass</span></div></foreignObject><path d="M720 176 L720 201" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="139.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_1"></div></foreignObject><path d="M220 238 L220 263" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="389.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_2"></div></foreignObject><path d="M470 238 L470 263" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="639.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_3"></div></foreignObject><path d="M720 238 L720 263" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-f"><text x="24" y="291" text-anchor="start" class="v-small">выход</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="143.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>вклад в <span data-tex="dW_{hy}"></span></span></div></foreignObject><path d="M220 306 L220 333" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="393.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>вклад в <span data-tex="dW_{hy}"></span></span></div></foreignObject><path d="M470 306 L470 333" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="643.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>вклад в <span data-tex="dW_{hy}"></span></span></div></foreignObject><path d="M720 306 L720 333" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-h"><path d="M133 379 L40 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="41.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="dh_0"></span></span></div></foreignObject><path d="M383 379 L307 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="299.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>в такт <span data-tex="1"></span></span></div></foreignObject><path d="M633 379 L557 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="549.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>в такт <span data-tex="2"></span></span></div></foreignObject><path d="M900 379 L807 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="815.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>такта 4 нет</span></div></foreignObject></g>
<g data-key="bf-c"><text x="24" y="350" text-anchor="start" class="v-small">ячейка</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="121.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_1"></div></foreignObject><foreignObject x="127.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\text{вклад в}\ dW_{xh},\ dW_{hh}"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="371.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_2"></div></foreignObject><foreignObject x="377.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\text{вклад в}\ dW_{xh},\ dW_{hh}"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="621.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_3"></div></foreignObject><foreignObject x="627.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\text{вклад в}\ dW_{xh},\ dW_{hh}"></div></foreignObject></g>
<g data-key="bf-w"><rect x="140" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><text x="24" y="530" text-anchor="start" class="v-capy">пунктир — общие параметры: их градиент собирается суммой по всем трём тактам</text></g>
<g data-key="bf-x"><text x="24" y="482" text-anchor="start" class="v-small">вход</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="147.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_1"></div></foreignObject><path d="M220 423 L220 457" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="397.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_2"></div></foreignObject><path d="M470 423 L470 457" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="647.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_3"></div></foreignObject><path d="M720 423 L720 457" class="edge-red" marker-end="url(#bf-arrow)"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bf-L bf-l bf-s" data-focus="bf-s"><div class="step-kicker">Шаг 1 · softmax + CE</div><h4>Предсказание минус правда, делённое на T</h4><div class="math-display" data-bwdf-tex="bs"></div><p>Тот же старт, что в любой классификации, — на каждом такте свой. Множитель 1/T пришёл из усреднения ошибок тактов.</p></div>
    <div class="step-panel" data-on="bf-s bf-f" data-focus="bf-f"><div class="step-kicker">Шаг 2 · выходной слой</div><h4>Три производные из одного вектора</h4><div class="math-display" data-bwdf-tex="bf"></div><p><span class="math-inline" data-tex="dW_{hy}"></span> — сумма внешних произведений по тактам, <span class="math-inline" data-tex="db_y"></span> — сумма самих <span class="math-inline" data-tex="dz_t"></span>, а <span class="math-inline" data-tex="dh_t^{\text{out}}"></span> уходит вниз, в ячейку.</p></div>
    <div class="step-panel" data-on="bf-f bf-h" data-focus="bf-h"><div class="step-kicker">Шаг 3 · через время</div><h4>В <span class="math-inline" data-tex="dh_t"></span> сходятся два потока</h4><div class="math-display" data-bwdf-tex="bh"></div><p>Состояние <span class="math-inline" data-tex="h_t"></span> использовалось дважды: выходным слоем и следующим тактом. Поэтому и градиент складывается из двух частей. Считать приходится справа налево: <span class="math-inline" data-tex="\delta_{t+1}"></span> должен быть готов раньше <span class="math-inline" data-tex="\delta_t"></span>.</p></div>
    <div class="step-panel" data-on="bf-h bf-c" data-focus="bf-c"><div class="step-kicker">Шаг 4 · tanh</div><h4>Умножаем на производную tanh</h4><div class="math-display" data-bwdf-tex="bc"></div><p>Множитель <span class="math-inline" data-tex="1-h_t^2"></span> не бывает больше единицы: на каждом такте tanh немного гасит сигнал — отсюда затухание градиента на длинных фразах.</p></div>
    <div class="step-panel" data-on="bf-c bf-w" data-focus="bf-w"><div class="step-kicker">Шаг 5 · общие веса</div><h4>Общий вес — сумма по всем тактам</h4><div class="math-display" data-bwdf-tex="bw"></div><p>Один и тот же <span class="math-inline" data-tex="W_{hh}"></span> стоял в трёх местах развёртки, поэтому его градиент — сумма трёх вкладов. Это и есть backpropagation through time.</p></div>
    <div class="step-panel" data-on="bf-w bf-x" data-focus="bf-x"><div class="step-kicker">Шаг 6 · градиент по входу</div><h4>Если ниже есть ещё слои</h4><div class="math-display" data-bwdf-tex="bx"></div><p><span class="math-inline" data-tex="dx_t"></span> нужен, если вход — обучаемый эмбеддинг; <span class="math-inline" data-tex="dh_0"></span> — если начальное состояние приходит из другой сети, например из энкодера.</p></div>
  </div>
</div>
<p class="stage-hint">Каждый шаг — одна локальная производная; ниже те же шаги проходят на числах нашей фразы.</p>

<div class="callout">
  <strong>Backward — та же развёртка, пройденная наоборот.</strong> Разность
  <span class="math-inline" data-tex="\hat y_t-y_t"></span> стартует градиент на каждом такте, а рекуррентная связь несёт
  его влево: <span class="math-inline" data-tex="\delta_t"></span> зависит от <span class="math-inline" data-tex="\delta_{t+1}"></span>. Поэтому обратный проход
  по времени так же последователен, как прямой.
</div>

### Те же градиенты по элементам матриц

<p>Полный обратный проход по элементам. Строка — такт; сверху — текущий шаг; при «Далее» добавляется следующая матрица градиента.</p>

<div class="stage" id="stageSB" tabindex="0" aria-label="Те же градиенты по элементам матриц">
  <div class="stage-figure">
<svg id="sb-svg" class="rnn-svg" viewBox="0 0 960 545" role="img" aria-label="Backward по элементам: вся развёртка">
<style>#sb-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sb-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker><marker id="sb-arb" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="112.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dZ (выход)</text><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="296.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dHᵒᵘᵗ (выходной слой)</text><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dH (+ будущее)</text><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="622.2" y="16.7" width="84" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\Delta\ (tanh)"></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="848.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dW, db</text><foreignObject x="125.8" y="42.7" width="708" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>весь backward по элементам: <span data-tex="dZ\to dH^{\text{out}}\to dH\to\Delta\to dW"></span>; петля <span data-tex="\Delta\to dH"></span> несёт градиент по времени</span></div></foreignObject>
<g data-key="sb-m0" data-only="1"><rect x="40" y="100" width="200" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="90" y1="100" x2="90" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="140" y1="100" x2="140" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="190" y1="100" x2="190" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="240" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="240" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 219 L 241 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="34.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,1}"></div></foreignObject><foreignObject x="84.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,2}"></div></foreignObject><foreignObject x="134.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,3}"></div></foreignObject><foreignObject x="184.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,4}"></div></foreignObject><foreignObject x="34.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,1}"></div></foreignObject><foreignObject x="84.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,2}"></div></foreignObject><foreignObject x="134.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,3}"></div></foreignObject><foreignObject x="184.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,4}"></div></foreignObject><foreignObject x="34.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,1}"></div></foreignObject><foreignObject x="84.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,2}"></div></foreignObject><foreignObject x="134.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,3}"></div></foreignObject><foreignObject x="184.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,4}"></div></foreignObject><text x="140.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="67.2" y="214.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dZ"></div></foreignObject></g>
<g data-key="sb-a1" data-only="1"><path d="M248 157 L296 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m1" data-only="1"><rect x="304" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="360" y1="100" x2="360" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="304" y1="138" x2="416" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="304" y1="176" x2="416" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 303 95 L 297 95 L 297 219 L 303 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 417 95 L 423 95 L 423 219 L 417 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="297.7" y="104.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{1,1}"></div></foreignObject><foreignObject x="353.7" y="104.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{1,2}"></div></foreignObject><foreignObject x="297.7" y="142.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{2,1}"></div></foreignObject><foreignObject x="353.7" y="142.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{2,2}"></div></foreignObject><foreignObject x="297.7" y="180.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{3,1}"></div></foreignObject><foreignObject x="353.7" y="180.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{3,2}"></div></foreignObject><text x="360.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="278.6" y="214.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dH^{\text{out}}"></div></foreignObject></g>
<g data-key="sb-a2" data-only="1"><path d="M424 157 L472 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m2" data-only="1"><rect x="480" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="536" y1="100" x2="536" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="480" y1="138" x2="592" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="480" y1="176" x2="592" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 479 95 L 473 95 L 473 219 L 479 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 593 95 L 599 95 L 599 219 L 593 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="477.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{1,1}"></div></foreignObject><foreignObject x="533.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{1,2}"></div></foreignObject><foreignObject x="477.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{2,1}"></div></foreignObject><foreignObject x="533.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{2,2}"></div></foreignObject><foreignObject x="477.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{3,1}"></div></foreignObject><foreignObject x="533.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{3,2}"></div></foreignObject><text x="536.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><text x="536.0" y="236" text-anchor="middle" font-size="14" font-weight="700" fill="#111">dH</text></g>
<g data-key="sb-fb" data-only="1"><path d="M712 246 L712 264 L536 264 L536 249" stroke="#C30B0A" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#sb-ar)"/><foreignObject x="463.2" y="264.7" width="322" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#A30908;font-weight:400"><span>строка t+1 из <span data-tex="\Delta"></span> идёт в строку t матрицы <span data-tex="dH"></span> через <span data-tex="W_{hh}^{\top}"></span></span></div></foreignObject></g>
<g data-key="sb-a3" data-only="1"><path d="M600 157 L648 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m3" data-only="1"><rect x="656" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="712" y1="100" x2="712" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="656" y1="138" x2="768" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="656" y1="176" x2="768" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 655 95 L 649 95 L 649 219 L 655 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 769 95 L 775 95 L 775 219 L 769 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="657.1" y="104.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{1,1}"></div></foreignObject><foreignObject x="713.1" y="104.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{1,2}"></div></foreignObject><foreignObject x="657.1" y="142.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{2,1}"></div></foreignObject><foreignObject x="713.1" y="142.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{2,2}"></div></foreignObject><foreignObject x="657.1" y="180.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{3,1}"></div></foreignObject><foreignObject x="713.1" y="180.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{3,2}"></div></foreignObject><text x="712.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="626.2" y="214.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\Delta"></div></foreignObject></g>
<g data-key="sb-c1" data-only="1"><path d="M776 157 L912 157 L912 304 L20 304 L20 426 L50 426" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m4" data-only="1"><rect x="60" y="350" width="112" height="152" fill="#C30B0A" fill-opacity="0.12"/><line x1="116" y1="350" x2="116" y2="502" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="388" x2="172" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="426" x2="172" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="464" x2="172" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 507 L 59 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 173 345 L 179 345 L 179 507 L 173 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="57.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="113.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="57.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="113.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><foreignObject x="57.4" y="430.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{3,1}"></div></foreignObject><foreignObject x="113.4" y="430.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{3,2}"></div></foreignObject><foreignObject x="57.4" y="468.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{4,1}"></div></foreignObject><foreignObject x="113.4" y="468.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{4,2}"></div></foreignObject><text x="116.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="56.3" y="502.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><rect x="290" y="350" width="160" height="114" fill="#3576C0" fill-opacity="0.1"/><line x1="330" y1="350" x2="330" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="370" y1="350" x2="370" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="410" y1="350" x2="410" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="290" y1="388" x2="450" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="290" y1="426" x2="450" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 289 345 L 283 345 L 283 469 L 289 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 451 345 L 457 345 L 457 469 L 451 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="281.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="321.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="361.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,3}"></div></foreignObject><foreignObject x="401.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,4}"></div></foreignObject><foreignObject x="281.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="321.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="361.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,3}"></div></foreignObject><foreignObject x="401.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,4}"></div></foreignObject><foreignObject x="281.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="321.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><foreignObject x="361.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,3}"></div></foreignObject><foreignObject x="401.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,4}"></div></foreignObject><text x="370.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="327.6" y="464.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><path d="M280 407 L232 407" stroke="#3576C0" stroke-width="2.2" fill="none" marker-end="url(#sb-arb)"/><foreignObject x="231.1" y="378.7" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\cdot \Delta"></div></foreignObject><text x="186" y="373" font-size="12" fill="#5E5850">&lt;BOS&gt;</text><text x="186" y="411" font-size="12" fill="#5E5850">you</text><text x="186" y="449" font-size="12" fill="#5E5850">will</text><text x="186" y="487" font-size="12" fill="#5E5850">pass</text><rect x="500" y="350" width="112" height="76" fill="#C30B0A" fill-opacity="0.12"/><line x1="556" y1="350" x2="556" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="500" y1="388" x2="612" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 613 345 L 619 345 L 619 431 L 613 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="497.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="553.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="497.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="553.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text x="556.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 2</text><foreignObject x="470.2" y="426.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hh}"></div></foreignObject><rect x="660" y="350" width="200" height="76" fill="#C30B0A" fill-opacity="0.12"/><line x1="710" y1="350" x2="710" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="350" x2="760" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="810" y1="350" x2="810" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="660" y1="388" x2="860" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 659 345 L 653 345 L 653 431 L 659 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 431 L 861 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="654.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="704.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="754.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,3}"></div></foreignObject><foreignObject x="804.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,4}"></div></foreignObject><foreignObject x="654.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="704.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><foreignObject x="754.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,3}"></div></foreignObject><foreignObject x="804.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,4}"></div></foreignObject><text x="760.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 4</text><foreignObject x="678.6" y="426.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hy}"></div></foreignObject><foreignObject x="500.0" y="465.3" width="258" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_h"></span>: сумма строк <span data-tex="\Delta"></span></span></div></foreignObject><foreignObject x="500.0" y="487.3" width="274" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_y"></span>: сумма строк <span data-tex="dZ"></span></span></div></foreignObject></g>
<g data-key="sb-tab0" data-only="1"><rect x="22.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab1" data-only="1"><rect x="206.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab2" data-only="1"><rect x="390.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab3" data-only="1"><rect x="574.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab4" data-only="1"><rect x="758.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-f0" data-only="1"><rect x="34" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f1" data-only="1"><rect x="298" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f2" data-only="1"><rect x="474" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f3" data-only="1"><rect x="650" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f4" data-only="1"><rect x="54" y="344" width="124" height="164" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sb-m0 sb-tab0 sb-f0" data-focus="sb-f0"><div class="step-kicker">Шаг 1 · выход</div><h4>dZ</h4><p>Каждая строка: <span class="math-inline" data-tex="dz_t=(\hat y_t-y_t)/T"></span>. Все такты стартуют независимо друг от друга.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-tab1 sb-f1" data-focus="sb-f1"><div class="step-kicker">Шаг 2 · выходной слой</div><h4><span class="math-inline" data-tex="dZ\to dH^{\text{out}}"></span></h4><p><span class="math-inline" data-tex="dh^{\text{out}}_{t,i}=\sum_k dz_{t,k}W^{hy}_{i,k}"></span> — строка dZ на строку <span class="math-inline" data-tex="W_{hy}"></span>. Четыре числа сворачиваются в два.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-tab2 sb-f2" data-focus="sb-f2"><div class="step-kicker">Шаг 3 · через время</div><h4><span class="math-inline" data-tex="dH^{\text{out}}\to dH"></span></h4><p><span class="math-inline" data-tex="dh_{t,i}=dh^{\text{out}}_{t,i}+\sum_k \delta_{t+1,k}W^{hh}_{i,k}"></span>. Пунктир — вклад будущего такта: он придёт из строки t+1 матрицы Δ, которая появится на следующем шаге. Поэтому строки считаются снизу вверх: t = 3, 2, 1.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-a3 sb-m3 sb-tab3 sb-f3" data-focus="sb-f3"><div class="step-kicker">Шаг 4 · tanh</div><h4><span class="math-inline" data-tex="dH\to\Delta"></span></h4><p>Поэлементно <span class="math-inline" data-tex="\delta_{t,i}=dh_{t,i}\,(1-h_{t,i}^2)"></span>. Теперь петля замкнута: строка t матрицы Δ возвращается в строку t−1 матрицы dH.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-a3 sb-m3 sb-c1 sb-m4 sb-tab4 sb-f4" data-focus="sb-f4"><div class="step-kicker">Шаг 5 · общие веса</div><h4><span class="math-inline" data-tex="\Delta\to dW,\ db"></span></h4><p><span class="math-inline" data-tex="dW^{xh}_{j,i}=\sum_t x_{t,j}\,\delta_{t,i}"></span> — столбцы X на Δ. Так же <span class="math-inline" data-tex="dW_{hh}=\sum_t h_{t-1}^{\top}\delta_t"></span>, <span class="math-inline" data-tex="dW_{hy}=\sum_t h_t^{\top}dz_t"></span>, а сдвиги — суммы строк.</p></div>
  </div>
</div>
<p class="stage-hint">Полный backward: dZ → dHᵒᵘᵗ → dH → Δ → dW, а петля Δ → dH несёт градиент по времени.</p>


### Backward на числах

<p>
  Теперь та же цепочка на числах. Старт — <span class="math-inline" data-tex="dZ=(\hat Y-Y)/3"></span>: в каждой строке
  одна отрицательная клетка (правильный токен) и три положительные. Пунктирная петля
  добавляет вклад будущего только в первые две строки <span class="math-inline" data-tex="dH"></span> — у последнего такта
  будущего нет. А в <span class="math-inline" data-tex="dW_{xh}"></span> появляется целая нулевая строка: токена pass нет на
  входе, и его строка весов не получает ни одного вклада.
</p>

<div class="stage numeric-stage" id="stageBN" tabindex="0" aria-label="Числа обратного прохода">
  <div class="stage-figure">
<svg id="bn-svg" class="rnn-svg" viewBox="0 0 960 545" role="img" aria-label="Числа обратного прохода по тактам">
<style>#bn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker><marker id="bn-arb" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="112.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dZ (выход)</text><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="296.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dHᵒᵘᵗ (выходной слой)</text><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dH (+ будущее)</text><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="622.2" y="16.7" width="84" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\Delta\ (tanh)"></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="848.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dW, db</text><text x="480" y="62" text-anchor="middle" font-size="12" fill="#5E5850">градиент идёт сверху вниз по слоям и снизу вверх по строкам-тактам</text>
<g data-key="bn-m0" data-only="1"><rect x="40" y="100" width="50" height="38" fill="rgb(255,204,204)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="100" width="50" height="38" fill="rgb(255,150,150)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="100" width="50" height="38" fill="rgb(255,215,215)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="100" width="50" height="38" fill="rgb(255,222,222)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="138" width="50" height="38" fill="rgb(255,224,224)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="138" width="50" height="38" fill="rgb(255,217,217)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="138" width="50" height="38" fill="rgb(255,164,164)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="138" width="50" height="38" fill="rgb(255,213,213)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="176" width="50" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="176" width="50" height="38" fill="rgb(255,203,203)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="176" width="50" height="38" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="176" width="50" height="38" fill="rgb(255,164,164)" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 219 L 241 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="140.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="67.2" y="214.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dZ"></div></foreignObject></g>
<g data-key="bn-a1" data-only="1"><path d="M248 157 L296 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m1" data-only="1"><rect x="304" y="100" width="56" height="38" fill="rgb(255,156,156)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="100" width="56" height="38" fill="rgb(255,172,172)" stroke="#C9C2B8" stroke-width="1"/><rect x="304" y="138" width="56" height="38" fill="rgb(255,178,178)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="138" width="56" height="38" fill="rgb(255,238,238)" stroke="#C9C2B8" stroke-width="1"/><rect x="304" y="176" width="56" height="38" fill="rgb(255,229,229)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="176" width="56" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><path d="M 303 95 L 297 95 L 297 219 L 303 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 417 95 L 423 95 L 423 219 L 417 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="360.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="278.6" y="214.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dH^{\text{out}}"></div></foreignObject></g>
<g data-key="bn-a2" data-only="1"><path d="M424 157 L472 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m2" data-only="1"><rect x="480" y="100" width="56" height="38" fill="rgb(255,178,178)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="100" width="56" height="38" fill="rgb(255,165,165)" stroke="#C9C2B8" stroke-width="1"/><rect x="480" y="138" width="56" height="38" fill="rgb(255,176,176)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="138" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="480" y="176" width="56" height="38" fill="rgb(255,229,229)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="176" width="56" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><path d="M 479 95 L 473 95 L 473 219 L 479 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 593 95 L 599 95 L 599 219 L 593 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="536.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><text x="536.0" y="236" text-anchor="middle" font-size="14" font-weight="700" fill="#111">dH</text></g>
<g data-key="bn-fb" data-only="1"><path d="M712 246 L712 264 L536 264 L536 249" stroke="#C30B0A" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#bn-ar)"/><foreignObject x="463.2" y="264.7" width="322" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#A30908;font-weight:400"><span>строка t+1 из <span data-tex="\Delta"></span> идёт в строку t матрицы <span data-tex="dH"></span> через <span data-tex="W_{hh}^{\top}"></span></span></div></foreignObject></g>
<g data-key="bn-a3" data-only="1"><path d="M600 157 L648 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m3" data-only="1"><rect x="656" y="100" width="56" height="38" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="100" width="56" height="38" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="656" y="138" width="56" height="38" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="138" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="656" y="176" width="56" height="38" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="176" width="56" height="38" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><path d="M 655 95 L 649 95 L 649 219 L 655 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 769 95 L 775 95 L 775 219 L 769 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="712.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="626.2" y="214.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\Delta"></div></foreignObject></g>
<g data-key="bn-c1" data-only="1"><path d="M776 157 L912 157 L912 304 L20 304 L20 426 L50 426" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m4" data-only="1"><rect x="60" y="350" width="56" height="38" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="350" width="56" height="38" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="388" width="56" height="38" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="388" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="426" width="56" height="38" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="426" width="56" height="38" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="464" width="56" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="464" width="56" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 507 L 59 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 173 345 L 179 345 L 179 507 L 173 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="116.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="56.3" y="502.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><rect x="290" y="350" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="290" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="388" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="290" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="426" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><path d="M 289 345 L 283 345 L 283 469 L 289 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 451 345 L 457 345 L 457 469 L 451 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><text x="310.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="350.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="390.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="430.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="310.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="350.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="390.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="430.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="310.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="350.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="390.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="430.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="370.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="327.6" y="464.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><path d="M280 407 L232 407" stroke="#3576C0" stroke-width="2.2" fill="none" marker-end="url(#bn-arb)"/><foreignObject x="231.1" y="378.7" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\cdot \Delta"></div></foreignObject><text x="186" y="373" font-size="12" fill="#5E5850">&lt;BOS&gt;</text><text x="186" y="411" font-size="12" fill="#5E5850">you</text><text x="186" y="449" font-size="12" fill="#5E5850">will</text><text x="186" y="487" font-size="12" fill="#5E5850">pass</text><rect x="500" y="350" width="56" height="38" fill="rgb(255,208,208)" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="350" width="56" height="38" fill="rgb(255,236,236)" stroke="#C9C2B8" stroke-width="1"/><rect x="500" y="388" width="56" height="38" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="388" width="56" height="38" fill="rgb(255,239,239)" stroke="#C9C2B8" stroke-width="1"/><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 613 345 L 619 345 L 619 431 L 613 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="556.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 2</text><foreignObject x="470.2" y="426.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hh}"></div></foreignObject><rect x="660" y="350" width="50" height="38" fill="rgb(255,219,219)" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="350" width="50" height="38" fill="rgb(255,195,195)" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="350" width="50" height="38" fill="rgb(255,221,221)" stroke="#C9C2B8" stroke-width="1"/><rect x="810" y="350" width="50" height="38" fill="rgb(255,196,196)" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="388" width="50" height="38" fill="rgb(255,241,241)" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="388" width="50" height="38" fill="rgb(255,175,175)" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="388" width="50" height="38" fill="rgb(255,202,202)" stroke="#C9C2B8" stroke-width="1"/><rect x="810" y="388" width="50" height="38" fill="rgb(255,222,222)" stroke="#C9C2B8" stroke-width="1"/><path d="M 659 345 L 653 345 L 653 431 L 659 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 431 L 861 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="760.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 4</text><foreignObject x="678.6" y="426.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hy}"></div></foreignObject><foreignObject x="500.0" y="465.3" width="274" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_h"></span>: сумма строк <span data-tex="\Delta"></span></span></div></foreignObject><foreignObject x="500.0" y="487.3" width="403" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_y"></span>: сумма строк <span data-tex="dZ"></span></span></div></foreignObject></g>
<g data-key="bn-tab0" data-only="1"><rect x="22.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab1" data-only="1"><rect x="206.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab2" data-only="1"><rect x="390.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab3" data-only="1"><rect x="574.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab4" data-only="1"><rect x="758.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-f0" data-only="1"><rect x="34" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f1" data-only="1"><rect x="298" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f2" data-only="1"><rect x="474" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f3" data-only="1"><rect x="650" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f4" data-only="1"><rect x="54" y="344" width="124" height="164" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bn-m0 bn-tab0 bn-f0" data-focus="bn-f0"><div class="step-kicker">Шаг 1 · dZ</div><h4>Предсказание минус правда</h4><div class="math-display" data-bwdn-tex="bz"></div><p>Модель почти не различает токены, поэтому правки небольшие. Но в каждой строке ровно одна отрицательная клетка — у правильного токена: его вероятность нужно поднять, остальные опустить.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-tab1 bn-f1" data-focus="bn-f1"><div class="step-kicker">Шаг 2 · dHᵒᵘᵗ</div><h4>Выходной слой раздаёт градиент</h4><div class="math-display" data-bwdn-tex="bo"></div><p>Каждая строка — это <span class="math-inline" data-tex="dz_t"></span>, пропущенная через <span class="math-inline" data-tex="W_{hy}^{\top}"></span>: четыре числа сворачиваются в два — по одному на координату памяти.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-tab2 bn-f2" data-focus="bn-f2"><div class="step-kicker">Шаг 3 · dH</div><h4>Будущее добавляется к настоящему</h4><div class="math-display" data-bwdn-tex="bh"></div><p>Третья строка не меняется: <span class="math-inline" data-tex="\delta_4=0"></span>. В первой строке вклад будущего −0,065 заметно сдвигает первую координату: <span class="math-inline" data-tex="h_1"></span> отвечает и за свой выход, и за оба следующих такта.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-a3 bn-m3 bn-tab3 bn-f3" data-focus="bn-f3"><div class="step-kicker">Шаг 4 · Δ</div><h4>tanh ослабляет сигнал</h4><div class="math-display" data-bwdn-tex="bd"></div><p>Все множители <span class="math-inline" data-tex="1-h^2"></span> меньше единицы. Сильнее всего гасится первая координата первого такта (0,712), где <span class="math-inline" data-tex="|h|"></span> больше всего.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-a3 bn-m3 bn-c1 bn-m4 bn-tab4 bn-f4" data-focus="bn-f4"><div class="step-kicker">Шаг 5 · dW и db</div><h4>Сумма по тактам</h4><div class="math-display" data-bwdn-tex="bw"></div><div class="math-display" data-bwdn-tex="bw2"></div><p>Строка <span class="math-inline" data-tex="dW_{xh}"></span> для pass — нули: этот токен ни разу не был входом. Остальные три строки просто повторяют строки Δ, потому что X — one-hot.</p></div>
  </div>
</div>
<p class="stage-hint">Нулевая строка dW_xh — прямое следствие one-hot входа: Xᵀ выбирает строки Δ, и строке pass выбирать нечего.</p>

<div class="callout-red">
  <strong>Градиент по времени быстро слабеет.</strong> Уже на один такт назад вклад
  будущего в <span class="math-inline" data-tex="dh_1"></span> заметно меньше собственного: <span class="math-inline" data-tex="-0{,}065\ \text{против}\ 0{,}266"></span>.
  Каждый следующий такт назад снова умножает сигнал на <span class="math-inline" data-tex="W_{hh}^{\top}"></span> и на
  <span class="math-inline" data-tex="1-h^2\le1"></span>. На фразе из трёх слов это незаметно, на трёхстах первые токены
  почти не получают сигнала. Это и есть затухающий градиент — главная слабость
  простой RNN.
</div>


### Проверка градиента и шаг обучения

<p>
  Аналитический градиент легко сверить с численным: сдвинуть один параметр на
  маленькое <span class="math-inline" data-tex="\varepsilon"></span> в обе стороны и поделить разность loss на
  <span class="math-inline" data-tex="2\varepsilon"></span>. Совпадение до десятого знака означает, что в выкладке нет ошибки.
</p>

<div class="worked-example">
  <div class="worked-label">Сверка центральными разностями · ε = 10⁻⁶</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Максимум расхождения по dW_xh и dW_hh</span>
      <div class="math-display worked-math" data-tex="\max|dW-dW_{\text{числ}}|\approx8{,}3\cdot10^{-11}"></div>
    </div>
    <div class="worked-cell">
      <span>По db_h и db_y</span>
      <div class="math-display worked-math" data-tex="\max|db-db_{\text{числ}}|\approx1{,}2\cdot10^{-10}"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>По dW_hy</span>
      <div class="math-display worked-math" data-tex="\max|dW_{hy}-dW_{hy,\text{числ}}|\approx2{,}2\cdot10^{-10}"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Как это прочитать:</strong> расхождения порядка <span class="math-inline" data-tex="10^{-10}"></span> — это шум округления, а не ошибка. Аналитический BPTT, включая сумму по тактам и вклад будущего, верен.</p>
</div>

<p>
  Остаётся один шаг градиентного спуска. Вычитаем
  <span class="math-inline" data-tex="\eta\cdot\text{градиент}"></span> из каждого параметра и снова считаем loss на той же фразе.
</p>

<div class="math-display" data-tex="W_{xh}\leftarrow W_{xh}-\eta\,dW_{xh},\quad W_{hh}\leftarrow W_{hh}-\eta\,dW_{hh},\quad W_{hy}\leftarrow W_{hy}-\eta\,dW_{hy},\quad b_h\leftarrow b_h-\eta\,db_h,\quad b_y\leftarrow b_y-\eta\,db_y"></div>

<div class="worked-example">
  <div class="worked-label">Один шаг · η = 0,5</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Loss до шага</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 1{,}5192"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Loss после шага</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 1{,}3478"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Как это прочитать:</strong> один шаг по верному градиенту опустил ошибку ниже <span class="math-inline" data-tex="\log 4\approx1{,}386"></span> — сеть уже лучше случайного угадывания на этой фразе.</p>
</div>

### Как выглядит один шаг для W<sub>xh</sub>

<p>
  Правило простое: из каждого веса вычитаем скорость обучения, умноженную на его
  градиент. Ниже — та же операция для входной матрицы <span class="math-inline" data-tex="W_{xh}"></span> на числах; на
  втором шаге подсвечена строка токена pass: градиент там нулевой, и веса не меняются.
</p>

<div class="stage numeric-stage" id="stageGD" tabindex="0" aria-label="Один шаг градиентного спуска для входной матрицы">
  <div class="stage-figure">
<svg id="gd-svg" class="rnn-svg" viewBox="0 0 960 420" role="img" aria-label="Один шаг градиентного спуска для входной матрицы">
<style>#gd-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="gd-arrow2" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs><foreignObject x="30.0" y="5.2" width="566" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111;font-weight:700"><span>Шаг градиентного спуска для <span data-tex="W_{xh}"></span></span></div></foreignObject>
<foreignObject x="30.0" y="35.3" width="709" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>Показана <span data-tex="W_{xh}"></span>; остальные параметры обновляются так же.</span></div></foreignObject>
<g data-key="gd-base"><rect x="150" y="110" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="110" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="146" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="146" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="182" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="182" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="218" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="218" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><path d="M 149 105 L 143 105 L 143 259 L 149 259" fill="none" stroke="#C29E08" stroke-width="1.8"/><path d="M 279 105 L 285 105 L 285 259 L 279 259" fill="none" stroke="#C29E08" stroke-width="1.8"/><text x="214.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="154.3" y="254.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="W_{xh}\ (\text{было)}"></div></foreignObject><text x="138" y="132" text-anchor="end" font-size="13" fill="#5E5850">&lt;BOS&gt;</text><text x="138" y="168" text-anchor="end" font-size="13" fill="#5E5850">you</text><text x="138" y="204" text-anchor="end" font-size="13" fill="#5E5850">will</text><text x="138" y="240" text-anchor="end" font-size="13" fill="#5E5850">pass</text><text x="334" y="187" text-anchor="middle" font-size="18" fill="#111">− 0,5 ×</text><rect x="390" y="110" width="64" height="36" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="110" width="64" height="36" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="146" width="64" height="36" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="146" width="64" height="36" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="182" width="64" height="36" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="182" width="64" height="36" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="218" width="64" height="36" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="218" width="64" height="36" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><path d="M 389 105 L 383 105 L 383 259 L 389 259" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 519 105 L 525 105 L 525 259 L 519 259" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="454.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="420.3" y="254.0" width="67" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><text x="579" y="187" text-anchor="middle" font-size="20" fill="#111">=</text><rect x="640" y="110" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="110" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="146" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="146" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="182" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="182" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="218" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="218" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 639 105 L 633 105 L 633 259 L 639 259" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 769 105 L 775 105 L 775 259 L 769 259" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="704.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="639.9" y="254.0" width="128" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="W_{xh}\ (\text{стало)}"></div></foreignObject><text x="782" y="132" font-size="13" fill="#5E5850">&lt;BOS&gt;</text><text x="782" y="168" font-size="13" fill="#5E5850">you</text><text x="782" y="204" font-size="13" fill="#5E5850">will</text><text x="782" y="240" font-size="13" fill="#5E5850">pass</text><rect x="60" y="310" width="360" height="90" rx="12" class="formula-bg"/><text x="240" y="342" text-anchor="middle" class="v-small">Loss до шага</text><foreignObject x="166.0" y="341.8" width="148" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#C30B0A;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M430 355 L470 355" class="edge-green" marker-end="url(#gd-arrow2)"/><rect x="500" y="310" width="360" height="90" rx="12" class="formula-bg"/><text x="680" y="342" text-anchor="middle" class="v-small">Loss после шага (та же фраза)</text><foreignObject x="606.0" y="341.8" width="148" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#73B222;font-weight:400" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="gd-hl" data-only="1"><rect x="150" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="390" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="640" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Назад</button><button type="button" data-nav="next">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gd-base" data-focus="gd-base"><div class="step-kicker">Шаг 1 · вся матрица</div><h4><span class="math-inline" data-tex="W_{xh}\leftarrow W_{xh}-\eta\,dW_{xh}"></span></h4><div class="math-display" data-tex="\begin{gathered}W_{xh}-0{,}5\cdot dW_{xh}=\begin{bmatrix}0{,}50&amp;-0{,}40\\0{,}20&amp;0{,}90\\-0{,}60&amp;0{,}30\\0{,}70&amp;0{,}10\end{bmatrix}-0{,}5\cdot\begin{bmatrix}0{,}143&amp;-0{,}189\\-0{,}168&amp;-0{,}008\\-0{,}045&amp;-0{,}053\\0&amp;0\end{bmatrix}\\=\begin{bmatrix}0{,}429&amp;-0{,}305\\0{,}284&amp;0{,}904\\-0{,}577&amp;0{,}326\\0{,}700&amp;0{,}100\end{bmatrix}\\\mathcal L:\ 1{,}5192\ \to\ 1{,}3478\end{gathered}"></div><p>Каждая из восьми клеток обновляется независимо: из старого веса вычитается <span class="math-inline" data-tex="\eta=0{,}5"></span> градиента. Loss на той же фразе падает с 1,5192 до 1,3478.</p></div>
    <div class="step-panel" data-on="gd-base gd-hl" data-focus="gd-hl"><div class="step-kicker">Шаг 2 · одна строка</div><h4>Строка pass не сдвинулась</h4><p>Клетки <span class="math-inline" data-tex="W_{xh}"></span> для pass: <span class="math-inline" data-tex="0{,}7-0{,}5\cdot0=0{,}7"></span> и <span class="math-inline" data-tex="0{,}1-0{,}5\cdot0=0{,}1"></span>. Меняются только веса, через которые прошёл сигнал в forward: у первых трёх строк сдвиг ровно <span class="math-inline" data-tex="-\eta\,\delta_t"></span>.</p></div>
  </div>
</div>
<p class="stage-hint">W_hh, W_hy, b_h и b_y обновляются точно так же — вычитанием η, умноженного на их градиент.</p>

<div class="callout">
  <strong>Градиент верен, шаг работает.</strong> Мы провели фразу вперёд до loss,
  вернули производную назад по времени до каждого веса, сверили её с численной и
  сделали шаг обучения. Это полный цикл, из которого состоит обучение любой
  рекуррентной сети — только скрытое состояние там в сотни раз шире, а фраз миллионы.
</div>

---

## Часть 5. Затухающий градиент и клиппинг

<p>
  В четвёртой части вклад далёкого шага проходил через цепочку множителей
  <code>∂h<sup>t</sup>/∂h<sup>t−1</sup></code> — произведение якобианов. Оно ведёт
  себя как геометрическая прогрессия. Оценим его
  грубо сверху: производная <code>tanh</code> не больше единицы, поэтому всё
  упирается в спектральную норму <code>W<sub>hh</sub></code>.
</p>

<div class="math-display" data-tex="\left\| \frac{\partial h_T}{\partial h_k} \right\| \;\le\; \left(\left\| W_{hh}\right\|\right)^{T-k}"></div>

<p>
  Если норма меньше единицы, градиент затухает экспоненциально — сеть учит только
  короткие зависимости. Если больше — взрывается, и один батч может разрушить
  все накопленные веса. Заметьте асимметрию: затухание портит обучение тихо, а
  взрыв виден сразу по <code>NaN</code> в loss.
</p>

<p>
  Обозначим через <span class="math-inline" data-tex="\gamma"></span> усиление
  одного такта — норму одного якобиана. Тогда через <code>k</code> шагов назад
  градиент умножается примерно на
  <span class="math-inline" data-tex="\gamma^{k}"></span>. Подвигайте
  <span class="math-inline" data-tex="\gamma"></span> и посмотрите, что
  происходит с этим множителем: шкала по вертикали логарифмическая, каждая
  клетка — три порядка.
</p>

<div class="slider-stage" id="stageDecay" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnDecay" viewBox="0 0 680 420" role="img" aria-label="Накопленный множитель градиента в зависимости от числа шагов назад">
<rect x="80" y="234" width="568" height="116" fill="#FFF4F4"></rect>
<line x1="80" y1="350" x2="648" y2="350" class="rn-axis"></line>
<line x1="80" y1="50" x2="80" y2="350" class="rn-axis"></line>
<line x1="80" y1="118" x2="648" y2="118" stroke="#5E5850" stroke-width="1.5" stroke-dasharray="7 5"></line>
<line x1="80" y1="176" x2="648" y2="176" class="rn-grid"></line>
<line x1="80" y1="234" x2="648" y2="234" class="rn-grid"></line>
<line x1="80" y1="292" x2="648" y2="292" class="rn-grid"></line>
<foreignObject x="21.8" y="44.3" width="48" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{3}"></div></foreignObject>
<text x="70" y="123" text-anchor="end" class="rn-tick">1</text>
<foreignObject x="13.8" y="160.3" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-3}"></div></foreignObject>
<foreignObject x="13.8" y="218.3" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-6}"></div></foreignObject>
<foreignObject x="13.8" y="276.3" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-9}"></div></foreignObject>
<foreignObject x="5.7" y="334.3" width="64" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-12}"></div></foreignObject>
<text x="80" y="376" text-anchor="middle" class="rn-tick">1</text>
<text x="364" y="376" text-anchor="middle" class="rn-tick">10</text>
<text x="648" y="376" text-anchor="middle" class="rn-tick">20</text>
<text x="648" y="400" text-anchor="end" class="rn-cap">шагов назад во времени</text>
<text x="96" y="252" font-size="13" fill="#A30908">ниже этой полосы градиент практически не отличим от нуля</text>
<path id="rnDecayCurve" fill="none" stroke="#C30B0A" stroke-width="4" stroke-linecap="round"></path>
<circle id="rnDecayDot" cx="648" cy="234" r="8" fill="#C30B0A" stroke="#fff" stroke-width="3"></circle>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnDecayRange">Усиление такта γ</label>
<input id="rnDecayRange" type="range" min="0.3" max="1.4" step="0.01" value="0.49">
<div id="rnDecayG" class="live-number">0.49</div>
<div class="live-caption">норма одного якобиана; в нашем примере ≈ 0.49</div>
<div id="rnDecayM" class="live-number small" style="color:#A30908">8·10⁻⁷</div>
<div class="live-caption">множитель через 20 тактов</div>
<div id="rnDecayK" class="live-number small">20</div>
<div class="live-caption">через столько тактов сигнал падает ниже 10⁻⁶</div>
</div>
</div>
</div>
<p class="stage-hint">Граница между «учится» и «не учится» очень узкая: γ = 0.9 держит сигнал полтора десятка тактов, γ = 1.1 за то же время усиливает его почти в семь раз.</p>

<div class="callout-red">
  <strong>Почему нельзя просто выставить γ = 1.</strong> Усиление зависит не
  только от весов, но и от состояния: множитель <code>1 − h²</code> меняется на
  каждом такте и на каждой координате. Ровная единица недостижима, а любое
  устойчивое отклонение экспоненциально накапливается. Воротные ячейки решают
  это иначе — они добавляют путь, где состояние переносится сложением, без
  умножения на матрицу.
</div>

### Затухание в настоящем обучении

<p>
  На фразе из трёх слов затухание не видно: тактов слишком мало. Возьмём задачу, где ответ зависит только от далёкого
  токена. Последовательность длины <code>T</code> начинается с A или B, дальше идут <code>T − 1</code> случайных токенов
  x и y, и на последнем такте сеть должна назвать первый. RNN с <code>H = 8</code> обучали Adam'ом
  3000 шагов, с клиппингом, по пять запусков на каждую длину. При <code>T</code> = 10, 20 и 30 задачу решают
  все пять запусков, при <code>T = 50</code> ни один: точность остаётся около 50 %, как при угадывании.
</p>

<p>
  Ниже показано, сколько градиента доходит до каждого такта на длине 50. До обучения до первого токена доходит
  5,3·10<sup>−14</sup> от градиента последнего такта, после обучения 9,4·10<sup>−9</sup>. Связь ответа
  с первым токеном сеть выучить не может: градиент от неё до весов почти не доходит.
</p>

<div class="stage-figure"><svg viewBox="0 0 680 420" role="img" aria-label="Норма градиента по тактам у RNN на задаче с памятью длины 50" style="display:block;width:100%;max-width:680px;margin:0 auto"><line x1="70" y1="360.0" x2="650" y2="360.0" class="rn-grid"/><text x="62" y="364.0" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−14</tspan></text><line x1="70" y1="314.3" x2="650" y2="314.3" class="rn-grid"/><text x="62" y="318.3" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−12</tspan></text><line x1="70" y1="268.6" x2="650" y2="268.6" class="rn-grid"/><text x="62" y="272.6" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−10</tspan></text><line x1="70" y1="222.9" x2="650" y2="222.9" class="rn-grid"/><text x="62" y="226.9" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−8</tspan></text><line x1="70" y1="177.1" x2="650" y2="177.1" class="rn-grid"/><text x="62" y="181.1" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−6</tspan></text><line x1="70" y1="131.4" x2="650" y2="131.4" class="rn-grid"/><text x="62" y="135.4" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−4</tspan></text><line x1="70" y1="85.7" x2="650" y2="85.7" class="rn-grid"/><text x="62" y="89.7" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−2</tspan></text><line x1="70" y1="40.0" x2="650" y2="40.0" class="rn-grid"/><text x="62" y="44.0" text-anchor="end" class="rn-tick">1</text><text x="70.0" y="380" text-anchor="middle" class="rn-tick">1</text><text x="176.5" y="380" text-anchor="middle" class="rn-tick">10</text><text x="294.9" y="380" text-anchor="middle" class="rn-tick">20</text><text x="413.3" y="380" text-anchor="middle" class="rn-tick">30</text><text x="531.6" y="380" text-anchor="middle" class="rn-tick">40</text><text x="650.0" y="380" text-anchor="middle" class="rn-tick">50</text><line x1="70" y1="360" x2="650" y2="360" class="rn-axis"/><line x1="70" y1="40" x2="70" y2="360" class="rn-axis"/><text x="650" y="404" text-anchor="end" class="rn-cap">номер такта (1 = первый токен, 50 = ответ)</text><text x="70" y="26" class="rn-cap">норма градиента по h на такте, доля от последнего такта</text><path d="M70.0 343.5 L81.8 336.4 L93.7 329.6 L105.5 324.3 L117.3 319.9 L129.2 316.4 L141.0 312.0 L152.9 304.5 L164.7 295.7 L176.5 287.2 L188.4 279.9 L200.2 273.7 L212.0 268.7 L223.9 264.8 L235.7 261.5 L247.6 256.2 L259.4 247.7 L271.2 238.6 L283.1 230.5 L294.9 223.6 L306.7 217.7 L318.6 213.0 L330.4 209.5 L342.2 206.2 L354.1 200.1 L365.9 190.9 L377.8 181.8 L389.6 174.1 L401.4 167.3 L413.3 161.7 L425.1 157.4 L436.9 154.1 L448.8 150.7 L460.6 143.5 L472.4 134.0 L484.3 125.2 L496.1 117.7 L508.0 111.2 L519.8 106.0 L531.6 102.0 L543.5 99.2 L555.3 95.3 L567.1 86.6 L579.0 76.9 L590.8 68.3 L602.7 61.4 L614.5 55.1 L626.3 51.4 L638.2 44.2 L650.0 40.0" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-dasharray="8 6" stroke-linejoin="round"/><line x1="110" y1="250" x2="140" y2="250" stroke="#C30B0A" stroke-width="3.2" stroke-dasharray="8 6"/><text x="150" y="255" font-size="14" fill="#111" font-family="Helvetica, Arial, sans-serif">до обучения</text><path d="M70.0 223.5 L81.8 218.4 L93.7 214.4 L105.5 210.6 L117.3 206.8 L129.2 203.0 L141.0 199.2 L152.9 195.4 L164.7 191.6 L176.5 187.7 L188.4 183.9 L200.2 180.1 L212.0 176.3 L223.9 172.5 L235.7 168.7 L247.6 164.9 L259.4 161.1 L271.2 157.3 L283.1 153.5 L294.9 149.7 L306.7 145.9 L318.6 142.1 L330.4 138.2 L342.2 134.4 L354.1 130.6 L365.9 126.8 L377.8 123.0 L389.6 119.2 L401.4 115.4 L413.3 111.6 L425.1 107.8 L436.9 104.0 L448.8 100.2 L460.6 96.4 L472.4 92.7 L484.3 88.9 L496.1 85.1 L508.0 81.3 L519.8 77.6 L531.6 73.9 L543.5 70.2 L555.3 66.4 L567.1 62.7 L579.0 59.2 L590.8 55.8 L602.7 52.2 L614.5 48.6 L626.3 45.4 L638.2 43.2 L650.0 40.0" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-linejoin="round"/><line x1="110" y1="274" x2="140" y2="274" stroke="#C30B0A" stroke-width="3.2"/><text x="150" y="279" font-size="14" fill="#111" font-family="Helvetica, Arial, sans-serif">после 3000 шагов</text></svg></div>

<p class="stage-hint">Шкала логарифмическая. Каждая кривая усреднена по 256 последовательностям.</p>

<table class="shape-table">
  <tr><th>Проблема</th><th>Симптом</th><th>Стандартное лечение</th></tr>
  <tr><td>Взрыв градиента</td><td>loss скачет или становится <code>NaN</code></td><td>gradient clipping по норме</td></tr>
  <tr><td>Затухание градиента</td><td>loss падает и застревает; длинный контекст игнорируется</td><td>LSTM / GRU, residual-связи</td></tr>
  <tr><td>Длинная последовательность</td><td>обратный ход не помещается в память</td><td>truncated BPTT</td></tr>
</table>

<div class="callout-yellow">
  <strong>Gradient clipping в одну строку.</strong> Перед шагом оптимизатора
  градиент масштабируют, если его норма превысила порог:
  <code>torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)</code>.
  Направление сохраняется, длина ограничивается — это дёшево и почти всегда
  включено при обучении RNN.
</div>

### Truncated BPTT

<p>
  Для последовательности из десятков тысяч шагов нельзя ни хранить все
  <code>h<sub>t</sub></code>, ни разворачивать граф целиком. Решение —
  усечённый обратный ход: forward идёт непрерывно, а backward ограничивается
  окном в <code>k</code> шагов. Состояние между окнами передаётся, но отвязывается
  от графа (<code>h = h.detach()</code>).
</p>

<div class="callout-blue">
  <strong>Что именно теряется.</strong> Усечение не мешает сети <em>использовать</em>
  далёкий контекст на прямом ходе — <code>h</code> продолжает нести информацию.
  Оно мешает <em>научиться</em> зависимостям длиннее окна: градиент за границу
  окна не проходит. Впрочем, из-за затухания он всё равно почти не проходил.
</div>


---

## Часть 6. Формы тензоров и трюк с конкатенацией

<p>
  Прежде чем переходить к коду, соберём в одном месте формы всех тензоров — по
  ним проще всего проверять любую реализацию. На одном шаге времени ячейка получает два входа: текущий вектор
  <span class="math-inline" data-tex="\mathbf x_t"></span> формы
  <span class="math-inline" data-tex="[B,E]"></span> и прошлое скрытое состояние
  <span class="math-inline" data-tex="\mathbf h_{t-1}"></span> формы
  <span class="math-inline" data-tex="[B,H]"></span>. Здесь
  <span class="math-inline" data-tex="B"></span> — размер батча,
  <span class="math-inline" data-tex="E"></span> — ширина входного вектора,
  <span class="math-inline" data-tex="H"></span> — размер памяти, а
  <span class="math-inline" data-tex="O"></span> — размер выхода.
</p>

<div class="callout-blue">
  <strong>Про числа на схеме.</strong> Используем сквозной пример статьи:
  <span class="math-inline" data-tex="B=1,\;E=4,\;H=2,\;O=4"></span>.
  Буквенная форма показывает общее правило, а числовая под каждым тензором —
  как это правило выглядит именно в нашем примере.
</div>

<p>
  Два произведения обязаны закончиться одной формой
  <span class="math-inline" data-tex="[B,H]"></span>, потому что дальше они
  складываются поэлементно. Bias имеет форму
  <span class="math-inline" data-tex="[1,H]"></span> и автоматически
  распространяется по строкам батча. После <span class="math-inline" data-tex="\tanh"></span>
  форма не меняется.
</p>

<div class="math-display" data-tex="\mathbf h_t=\tanh\!\left(\mathbf x_t\mathbf W_{xh}+\mathbf h_{t-1}\mathbf W_{hh}+\mathbf b_h\right)"></div>

<style>
  .rnn-shape-strip { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; margin:22px 0; }
  .rnn-shape-card { min-width:0; background:#fff; border:1px solid #E4E1D7; border-radius:11px; padding:13px 14px; }
  .rnn-shape-card > span { display:block; font-size:11px; color:#5E5850; font-weight:800; text-transform:uppercase; letter-spacing:.06em; }
  .rnn-shape-card .math-display { margin:8px 0 2px; font-size:14px; }
  .rnn-shape-note { color:#5E5850; font-size:14px; line-height:1.5; }
  @media (max-width:760px) { .rnn-shape-strip { grid-template-columns:1fr; } }
</style>

<div class="stage" id="stageRnnDims" tabindex="0" aria-label="Размерности тензоров RNN и конкатенация">
  <div class="stage-figure">
    <svg id="rnDims" viewBox="0 0 960 1112" role="img" aria-label="Размерности тензоров RNN: два отдельных умножения, сложение, конкатенация, выходной слой и ось времени">
<style>
  #rnDims text { font-family: Helvetica, Arial, sans-serif; }
  #rnDims .ttl { font-size: 19px; font-weight: 800; fill: #111111; letter-spacing: -0.01em; }
  #rnDims .sub { font-size: 13px; fill: #5E5850; }
  #rnDims .cap { font-size: 13px; font-weight: 700; fill: #5E5850; letter-spacing: .06em; text-transform: uppercase; }
  #rnDims .dim { font-size: 13px; fill: #5E5850; }
  #rnDims .nm  { font-size: 15px; font-weight: 700; }
  #rnDims .op  { font-size: 20px; fill: #5E5850; }
  #rnDims .arw { font-size: 13px; fill: #5E5850; }
  #rnDims .note { font-size: 12.5px; fill: #5E5850; }
  #rnDims .leg { font-size: 13px; }
  #rnDims .split { stroke: #FFFFFF; stroke-width: 2.2; }
  #rnDims .dash { stroke: #8B8175; stroke-width: 1.4; stroke-dasharray: 5 4; }
</style>
<defs>
  <marker id="rnd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
    <path d="M0,0 L10,5 L0,10 Z" fill="#5E5850"></path>
  </marker>
</defs>
<text x="36" y="34" class="ttl">RNN: размерности одного шага и трюк с конкатенацией</text>
<text x="36" y="56" class="sub">Сверху у матрицы — число столбцов, слева — число строк. Под именем — числовая форма для B=1, E=4, H=2, O=4.</text>
<g transform="translate(0,-92)"><text x="36" y="181" class="cap">Один шаг RNN · два независимых вклада одинаковой формы</text><g data-key="rd-xpath"><rect x="60" y="238" width="88" height="22" rx="0" fill="#73B222"></rect><line x1="82" y1="238" x2="82" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="104" y1="238" x2="104" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="126" y1="238" x2="126" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="104.0" y="228" text-anchor="middle" class="dim">E</text><text x="44" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="82.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#4C7A16;font-weight:700" data-tex="x_{t}"></div></foreignObject><foreignObject x="60.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><text x="169" y="239" text-anchor="middle" class="op">·</text><rect x="194" y="205" width="44" height="88" rx="0" fill="#7B4AB5"></rect><line x1="216" y1="205" x2="216" y2="293" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="227" x2="238" y2="227" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="249" x2="238" y2="249" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="271" x2="238" y2="271" stroke="#FFFFFF" stroke-width="1.6"></line><text x="216.0" y="195" text-anchor="middle" class="dim">H</text><text x="178" y="254.0" text-anchor="middle" class="dim">E</text><foreignObject x="190.1" y="278.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{xh}"></div></foreignObject><foreignObject x="172.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[4,2]"></div></foreignObject><text x="270" y="239" text-anchor="middle" class="op">=</text><rect x="302" y="238" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="324" y1="238" x2="324" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="324.0" y="228" text-anchor="middle" class="dim">H</text><text x="286" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="302.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="u_{t}"></div></foreignObject><foreignObject x="280.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="324" y="277" text-anchor="middle" class="note">вклад токена</text></g><g data-key="rd-hpath"><rect x="450" y="238" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="472" y1="238" x2="472" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="472.0" y="228" text-anchor="middle" class="dim">H</text><text x="434" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="441.4" y="278.6" width="61" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="428.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="510" y="239" text-anchor="middle" class="op">·</text><rect x="542" y="227" width="44" height="44" rx="0" fill="#7B4AB5"></rect><line x1="564" y1="227" x2="564" y2="271" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="542" y1="249" x2="586" y2="249" stroke="#FFFFFF" stroke-width="1.6"></line><text x="564.0" y="217" text-anchor="middle" class="dim">H</text><text x="526" y="254.0" text-anchor="middle" class="dim">H</text><foreignObject x="538.0" y="278.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{hh}"></div></foreignObject><foreignObject x="520.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[2,2]"></div></foreignObject><text x="616" y="239" text-anchor="middle" class="op">=</text><rect x="648" y="238" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="670" y1="238" x2="670" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="670.0" y="228" text-anchor="middle" class="dim">H</text><text x="632" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="648.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="r_{t}"></div></foreignObject><foreignObject x="626.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="670" y="277" text-anchor="middle" class="note">вклад памяти</text></g><text x="36" y="367" class="cap">Сложение · bias броадкастится по батчу · tanh не меняет форму</text><g data-key="rd-sum"><rect x="60" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="82" y1="405" x2="82" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="82.0" y="395" text-anchor="middle" class="dim">H</text><text x="44" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="60.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="u_{t}"></div></foreignObject><foreignObject x="38.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="126" y="424" text-anchor="middle" class="op">+</text><rect x="158" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="180" y1="405" x2="180" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="180.0" y="395" text-anchor="middle" class="dim">H</text><text x="142" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="158.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="r_{t}"></div></foreignObject><foreignObject x="136.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="224" y="424" text-anchor="middle" class="op">+</text><rect x="256" y="405" width="44" height="22" rx="0" fill="#7B4AB5"></rect><line x1="278" y1="405" x2="278" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="278.0" y="395" text-anchor="middle" class="dim">H</text><text x="240" y="421.0" text-anchor="middle" class="dim">1</text><foreignObject x="256.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{h}"></div></foreignObject><foreignObject x="234.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="322" y="424" text-anchor="middle" class="op">=</text><rect x="354" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="376" y1="405" x2="376" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="376.0" y="395" text-anchor="middle" class="dim">H</text><text x="338" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="354.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="a_{t}"></div></foreignObject><foreignObject x="332.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><path d="M408 416 L492 416" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="450" y="404" text-anchor="middle" class="arw">tanh</text><rect x="516" y="405" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="538" y1="405" x2="538" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="538.0" y="395" text-anchor="middle" class="dim">H</text><text x="500" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="516.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="494.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="590" y="420" class="note">форма остаётся [B,H]</text></g><text x="36" y="518" class="cap">Конкатенация · склеиваем признаки, а не складываем их</text><g data-key="rd-concat"><rect x="60" y="600" width="88" height="22" fill="#73B222"></rect><rect x="148" y="600" width="44" height="22" fill="#1B9BC2"></rect><line x1="82" y1="600" x2="82" y2="622" class="split"></line><line x1="104" y1="600" x2="104" y2="622" class="split"></line><line x1="126" y1="600" x2="126" y2="622" class="split"></line><line x1="148" y1="600" x2="148" y2="622" class="split"></line><line x1="170" y1="600" x2="170" y2="622" class="split"></line><text x="126" y="590" text-anchor="middle" class="dim">E + H</text><text x="44" y="617" text-anchor="middle" class="dim">B</text><foreignObject x="39.6" y="651.6" width="173" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700" data-tex="c_t"></div></foreignObject><foreignObject x="82" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,6]"></div></foreignObject><text x="104" y="642" text-anchor="middle" class="note" fill="#4C7A16">E</text><text x="170" y="642" text-anchor="middle" class="note" fill="#147B9A">H</text><text x="222" y="619" text-anchor="middle" class="op">·</text><rect x="260" y="545" width="44" height="88" rx="0" fill="#7B4AB5"></rect><line x1="282" y1="545" x2="282" y2="633" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="567" x2="304" y2="567" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="589" x2="304" y2="589" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="611" x2="304" y2="611" stroke="#FFFFFF" stroke-width="1.6"></line><rect x="260" y="633" width="44" height="44" rx="0" fill="#9B6BC7"></rect><line x1="282" y1="633" x2="282" y2="677" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="655" x2="304" y2="655" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="633" x2="304" y2="633" stroke="#FFFFFF" stroke-width="3"></line><text x="282" y="535" text-anchor="middle" class="dim">H</text><text x="243" y="616" text-anchor="middle" class="dim">E + H</text><foreignObject x="314.0" y="572.0" width="47" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400" data-tex="W_{xh}"></div></foreignObject><foreignObject x="314.0" y="639.0" width="47" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400" data-tex="W_{hh}"></div></foreignObject><foreignObject x="260.7" y="669.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{c}"></div></foreignObject><foreignObject x="238" y="701" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[6,2]"></div></foreignObject></g><g data-key="rd-fused"><text x="368" y="619" text-anchor="middle" class="op">+</text><rect x="400" y="600" width="44" height="22" rx="0" fill="#7B4AB5"></rect><line x1="422" y1="600" x2="422" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="422.0" y="590" text-anchor="middle" class="dim">H</text><text x="384" y="616.0" text-anchor="middle" class="dim">1</text><foreignObject x="400.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{h}"></div></foreignObject><foreignObject x="378.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="466" y="619" text-anchor="middle" class="op">=</text><rect x="498" y="600" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="520" y1="600" x2="520" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="520.0" y="590" text-anchor="middle" class="dim">H</text><text x="482" y="616.0" text-anchor="middle" class="dim">B</text><foreignObject x="498.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="a_{t}"></div></foreignObject><foreignObject x="476.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><path d="M552 611 L636 611" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="594" y="599" text-anchor="middle" class="arw">tanh</text><rect x="660" y="600" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="682" y1="600" x2="682" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="682.0" y="590" text-anchor="middle" class="dim">H</text><text x="644" y="616.0" text-anchor="middle" class="dim">B</text><foreignObject x="660.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="638.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="760" y="605" class="note">одно матричное</text><text x="760" y="624" class="note">умножение вместо</text><text x="760" y="643" class="note">суммы двух произведений</text></g><text x="36" y="758" class="cap">Выходной слой · обычное линейное преобразование скрытого состояния</text><g data-key="rd-output"><rect x="60" y="810" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="82" y1="810" x2="82" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="82.0" y="800" text-anchor="middle" class="dim">H</text><text x="44" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="60.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="38.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="126" y="829" text-anchor="middle" class="op">·</text><rect x="160" y="799" width="88" height="44" rx="0" fill="#7B4AB5"></rect><line x1="182" y1="799" x2="182" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="204" y1="799" x2="204" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="226" y1="799" x2="226" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="160" y1="821" x2="248" y2="821" stroke="#FFFFFF" stroke-width="1.6"></line><text x="204.0" y="789" text-anchor="middle" class="dim">O</text><text x="144" y="826.0" text-anchor="middle" class="dim">H</text><foreignObject x="178.1" y="860.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{hy}"></div></foreignObject><foreignObject x="160.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[2,4]"></div></foreignObject><text x="270" y="829" text-anchor="middle" class="op">+</text><rect x="302" y="810" width="88" height="22" rx="0" fill="#7B4AB5"></rect><line x1="324" y1="810" x2="324" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="346" y1="810" x2="346" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="368" y1="810" x2="368" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="346.0" y="800" text-anchor="middle" class="dim">O</text><text x="286" y="826.0" text-anchor="middle" class="dim">1</text><foreignObject x="324.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{y}"></div></foreignObject><foreignObject x="302.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><text x="412" y="829" text-anchor="middle" class="op">=</text><rect x="444" y="810" width="88" height="22" rx="0" fill="#C29E08"></rect><line x1="466" y1="810" x2="466" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="488" y1="810" x2="488" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="510" y1="810" x2="510" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="488.0" y="800" text-anchor="middle" class="dim">O</text><text x="428" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="466.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="z_{t}"></div></foreignObject><foreignObject x="444.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><path d="M542 821 L626 821" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="584" y="809" text-anchor="middle" class="arw">softmax</text><rect x="650" y="810" width="88" height="22" rx="0" fill="#3576C0"></rect><line x1="672" y1="810" x2="672" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="694" y1="810" x2="694" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="716" y1="810" x2="716" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="694.0" y="800" text-anchor="middle" class="dim">O</text><text x="634" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="672.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700" data-tex="p_{t}"></div></foreignObject><foreignObject x="650.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject></g><text x="36" y="968" class="cap">Полная последовательность · ось времени хранится снаружи ячейки</text><g data-key="rd-seq"><rect x="76" y="1018" width="88" height="66" rx="0" fill="#73B222"></rect><line x1="98" y1="1018" x2="98" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="120" y1="1018" x2="120" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="142" y1="1018" x2="142" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="76" y1="1040" x2="164" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="76" y1="1062" x2="164" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="120" y="1008" text-anchor="middle" class="dim">E</text><text x="58" y="1055" text-anchor="middle" class="dim">T·B</text><text x="120" y="1108" text-anchor="middle" class="nm" fill="#4C7A16">X</text><foreignObject x="76" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,4]"></div></foreignObject><text x="182" y="1037" class="note">t = 1</text><text x="182" y="1059" class="note">t = 2</text><text x="182" y="1081" class="note">t = 3</text><path d="M240 1051 L330 1051" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="285" y="1038" text-anchor="middle" class="arw">RNN по t</text><rect x="366" y="1018" width="44" height="66" rx="0" fill="#1B9BC2"></rect><line x1="388" y1="1018" x2="388" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="366" y1="1040" x2="410" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="366" y1="1062" x2="410" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="388" y="1008" text-anchor="middle" class="dim">H</text><text x="348" y="1055" text-anchor="middle" class="dim">T·B</text><text x="388" y="1108" text-anchor="middle" class="nm" fill="#147B9A">H</text><foreignObject x="344" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,2]"></div></foreignObject><path d="M448 1051 L538 1051" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><foreignObject x="468.9" y="1017.3" width="48" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_{hy}"></div></foreignObject><rect x="574" y="1018" width="88" height="66" rx="0" fill="#3576C0"></rect><line x1="596" y1="1018" x2="596" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="618" y1="1018" x2="618" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="640" y1="1018" x2="640" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="574" y1="1040" x2="662" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="574" y1="1062" x2="662" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="618" y="1008" text-anchor="middle" class="dim">O</text><text x="556" y="1055" text-anchor="middle" class="dim">T·B</text><text x="618" y="1108" text-anchor="middle" class="nm" fill="#3576C0">P</text><foreignObject x="574" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,4]"></div></foreignObject><text x="708" y="1035" class="note">На каждом шаге ячейка видит</text><foreignObject x="708.0" y="1035.0" width="194" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400"><span>только срез <span data-tex="x_t"></span>: <span data-tex="[B,E]"></span>.</span></div></foreignObject><text x="708" y="1075" class="note">Ось T появляется, когда</text><text x="708" y="1095" class="note">складываем все шаги обратно.</text></g><text x="36" y="1186" class="leg"><tspan fill="#73B222">входные данные</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#1B9BC2">скрытое состояние</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#7B4AB5">параметры</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#C29E08">линейные суммы</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#3576C0">вероятности</tspan></text></g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="rd-xpath" data-focus="rd-xpath">
      <div class="step-kicker">Шаг 1 · фиксируем оси</div>
      <h4>Вход задаёт E, память задаёт H</h4>
      <div class="math-display" data-tex="\mathbf x_t:[B,E],\qquad \mathbf h_{t-1}:[B,H],\qquad \mathbf W_{xh}:[E,H]"></div>
      <p>Строка — один объект батча. У <span class="math-inline" data-tex="\mathbf x_t"></span> по <span class="math-inline" data-tex="E"></span> входных чисел, а у скрытого состояния — по <span class="math-inline" data-tex="H"></span> чисел памяти. Матрица <span class="math-inline" data-tex="\mathbf W_{xh}"></span> должна принять ось <span class="math-inline" data-tex="E"></span> и открыть ось <span class="math-inline" data-tex="H"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-xpath" data-focus="rd-xpath">
      <div class="step-kicker">Шаг 2 · вклад текущего входа</div>
      <h4>Умножение съедает E и возвращает H чисел</h4>
      <div class="math-display" data-tex="\underbrace{[B,E]}_{\mathbf x_t}\underbrace{[E,H]}_{\mathbf W_{xh}}\longrightarrow\underbrace{[B,H]}_{\mathbf u_t},\qquad [1,4][4,2]\to[1,2]"></div>
      <p>Внутренние размерности <span class="math-inline" data-tex="E"></span> совпадают и исчезают. Наружу выходят <span class="math-inline" data-tex="B"></span> строк по <span class="math-inline" data-tex="H"></span> чисел — вклад текущего токена в новое состояние.</p>
    </div>
    <div class="step-panel" data-on="rd-hpath" data-focus="rd-hpath">
      <div class="step-kicker">Шаг 3 · вклад памяти</div>
      <h4>Wₕₕ обязана быть квадратной</h4>
      <div class="math-display" data-tex="\underbrace{[B,H]}_{\mathbf h_{t-1}}\underbrace{[H,H]}_{\mathbf W_{hh}}\longrightarrow\underbrace{[B,H]}_{\mathbf r_t},\qquad [1,2][2,2]\to[1,2]"></div>
      <p>Состояние после преобразования снова должно иметь ширину <span class="math-inline" data-tex="H"></span>, иначе его нельзя было бы вернуть в ту же ячейку на следующем шаге. Поэтому рекуррентная матрица имеет форму <span class="math-inline" data-tex="[H,H]"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-xpath rd-hpath rd-sum" data-focus="rd-sum">
      <div class="step-kicker">Шаг 4 · сложение и tanh</div>
      <h4>Складывать можно только тензоры одной формы</h4>
      <div class="math-display" data-tex="\mathbf a_t=\mathbf u_t+\mathbf r_t+\mathbf b_h:[B,H],\qquad \mathbf h_t=\tanh(\mathbf a_t):[B,H]"></div>
      <p>Оба произведения дали <span class="math-inline" data-tex="[B,H]"></span>. Bias хранится как одна строка <span class="math-inline" data-tex="[1,H]"></span> и копируется логически для каждой строки батча. <span class="math-inline" data-tex="\tanh"></span> применяется поэлементно, поэтому меняет значения, но не форму.</p>
    </div>
    <div class="step-panel" data-on="rd-concat" data-focus="rd-concat">
      <div class="step-kicker">Шаг 5 · конкатенация</div>
      <h4>Входы склеиваются по последней оси, веса — по строкам</h4>
      <div class="math-display" data-tex="\mathbf c_t=[\mathbf x_t\mid\mathbf h_{t-1}]:[B,E+H],\qquad \mathbf W_c=\begin{bmatrix}\mathbf W_{xh}\\\mathbf W_{hh}\end{bmatrix}:[E+H,H]"></div>
      <p>Конкатенация не складывает числа. Она просто приписывает <span class="math-inline" data-tex="H"></span> координат памяти справа к <span class="math-inline" data-tex="E"></span> координатам входа. Поэтому <span class="math-inline" data-tex="[1,4]"></span> и <span class="math-inline" data-tex="[1,2]"></span> превращаются в <span class="math-inline" data-tex="[1,6]"></span>. Матрицы весов ставятся вертикально: <span class="math-inline" data-tex="[4,2]"></span> над <span class="math-inline" data-tex="[2,2]"></span> дают <span class="math-inline" data-tex="[6,2]"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-concat rd-fused" data-focus="rd-fused">
      <div class="step-kicker">Шаг 6 · одно объединённое умножение</div>
      <h4>Блочное умножение раскрывается обратно в сумму двух вкладов</h4>
      <div class="math-display" data-tex="[\mathbf x_t\mid\mathbf h_{t-1}]\begin{bmatrix}\mathbf W_{xh}\\\mathbf W_{hh}\end{bmatrix}=\mathbf x_t\mathbf W_{xh}+\mathbf h_{t-1}\mathbf W_{hh}"></div>
      <p>По формам это <span class="math-inline" data-tex="[B,E+H][E+H,H]\to[B,H]"></span>; в числах — <span class="math-inline" data-tex="[1,6][6,2]\to[1,2]"></span>. Это та же математика, только два входа и две матрицы представлены как один большой вход и одна большая матрица.</p>
      <div class="callout-blue"><strong>Важно про библиотеки.</strong> Конкатенация — удобный способ увидеть эквивалентность форм. Реальные реализации могут хранить <span class="math-inline" data-tex="W_{ih}"></span> и <span class="math-inline" data-tex="W_{hh}"></span> отдельно и объединять вычисления внутри оптимизированного ядра.</div>
    </div>
    <div class="step-panel" data-on="rd-output" data-focus="rd-output">
      <div class="step-kicker">Шаг 7 · выходной слой</div>
      <h4>Рекуррентность закончилась: дальше обычный линейный слой</h4>
      <div class="math-display" data-tex="\underbrace{[B,H]}_{\mathbf h_t}\underbrace{[H,O]}_{\mathbf W_{hy}}+\underbrace{[1,O]}_{\mathbf b_y}\longrightarrow\underbrace{[B,O]}_{\mathbf z_t}\xrightarrow{softmax}\underbrace{[B,O]}_{\mathbf p_t}"></div>
      <p>Матрица <span class="math-inline" data-tex="\mathbf W_{hy}"></span> переводит память ширины <span class="math-inline" data-tex="H"></span> в <span class="math-inline" data-tex="O"></span> логитов. Softmax нормирует каждую строку отдельно и форму не меняет.</p>
    </div>
    <div class="step-panel" data-on="rd-seq" data-focus="rd-seq">
      <div class="step-kicker">Шаг 8 · от шага к последовательности</div>
      <h4>Ось T не участвует в одном умножении — она перебирается циклом</h4>
      <div class="math-display" data-tex="\mathbf X:[T,B,E],\qquad \mathbf H:[T,B,H],\qquad \mathbf P:[T,B,O]"></div>
      <p>В NumPy-коде статьи вход хранится как <span class="math-inline" data-tex="[T,B,E]"></span>. На шаге <span class="math-inline" data-tex="t"></span> берётся срез <span class="math-inline" data-tex="\mathbf X[t]:[B,E]"></span>, проходит через ячейку, а результаты всех шагов затем складываются обратно вдоль оси времени. Для <span class="math-inline" data-tex="T=3"></span> получаем <span class="math-inline" data-tex="[3,1,4]\to[3,1,2]\to[3,1,4]"></span>.</p>
      <p><strong>Главная проверка:</strong> соседние размерности при умножении совпадают, все слагаемые при сложении имеют одну форму, а поэлементные функции форму не меняют.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Переключайте шаги кнопками или стрелками клавиатуры. Под каждым тензором показана числовая форма для B=1, E=4, H=2, O=4.</p>

### Шпаргалка по формам одного шага

<div class="rnn-shape-strip">
  <div class="rnn-shape-card">
    <span>Два вклада</span>
    <div class="math-display" data-tex="[B,E][E,H]+[B,H][H,H]\to[B,H]"></div>
  </div>
  <div class="rnn-shape-card">
    <span>После конкатенации</span>
    <div class="math-display" data-tex="[B,E+H][E+H,H]\to[B,H]"></div>
  </div>
  <div class="rnn-shape-card">
    <span>Выходной слой</span>
    <div class="math-display" data-tex="[B,H][H,O]+[1,O]\to[B,O]"></div>
  </div>
</div>
<p class="rnn-shape-note">В первых двух карточках результат один и тот же: меняется только способ записи вычисления. Конкатенация объединяет оси признаков, но не меняет смысл отдельных блоков весов.</p>

### Чем приходится платить за большую память

<p>
  Из трёх матриц только <code>W<sub>hh</sub></code> квадратная, и это меняет
  арифметику. Две другие растут по <code>H</code> линейно, а память — как
  <code>H²</code>. Подвигайте размер скрытого состояния и посмотрите, с какого
  момента рекуррентная матрица начинает съедать почти все параметры ячейки.
</p>

<div class="math-display" data-tex="\#\text{params} = \underbrace{E H}_{W_{xh}} + \underbrace{H^2}_{W_{hh}} + \underbrace{H O}_{W_{hy}} + \underbrace{H + O}_{b_h,\; b_y}"></div>

<div class="slider-stage" id="stageParams" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnParams" viewBox="0 0 680 372" role="img" aria-label="Число параметров ячейки RNN в зависимости от размера скрытого состояния">
<text x="36" y="32" class="rn-title">Из чего складываются параметры</text>
<text x="36" y="54" class="rn-cap">E = 4, O = 4 зафиксированы</text>
<text x="196" y="106" text-anchor="end" class="rn-tick">Wxh · [E, H]</text>
<rect id="rnBarXh" x="210" y="86" width="10" height="28" rx="5" fill="#E7D48A"></rect>
<text id="rnValXh" x="230" y="106" class="rn-mono">8</text>
<text x="196" y="170" text-anchor="end" class="rn-tick">Whh · [H, H]</text>
<rect id="rnBarHh" x="210" y="150" width="10" height="28" rx="5" fill="#C29E08"></rect>
<text id="rnValHh" x="230" y="170" class="rn-mono">4</text>
<text x="196" y="234" text-anchor="end" class="rn-tick">Why · [H, O]</text>
<rect id="rnBarHy" x="210" y="214" width="10" height="28" rx="5" fill="#E7D48A"></rect>
<text id="rnValHy" x="230" y="234" class="rn-mono">8</text>
<text x="196" y="298" text-anchor="end" class="rn-tick">bh, by</text>
<rect id="rnBarB" x="210" y="278" width="10" height="28" rx="5" fill="#D9D4C8"></rect>
<text id="rnValB" x="230" y="298" class="rn-mono">6</text>
<line x1="210" y1="70" x2="210" y2="318" class="rn-grid"></line>
<text x="36" y="352" font-size="13" fill="#5E5850">длина полосы — доля от самой большой величины на текущем H</text>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnParamsRange">Размер памяти H</label>
<input id="rnParamsRange" type="range" min="1" max="32" step="1" value="2">
<div id="rnParamsH" class="live-number">2</div>
<div class="live-caption">длина скрытого состояния</div>
<div id="rnParamsTotal" class="live-number" style="color:#8C7106">26</div>
<div class="live-caption">всего обучаемых чисел в ячейке</div>
<div id="rnParamsShare" class="live-number small" style="color:#8C7106">15%</div>
<div class="live-caption">доля <code>W_hh</code> в этом количестве</div>
</div>
</div>
</div>
<p class="stage-hint">На <code>H = 2</code> из нашего примера рекуррентная матрица почти незаметна; на <code>H = 32</code> она уже больше всего остального вместе взятого.</p>

<div class="callout-blue">
  <strong>Почему это важно для длинных зависимостей.</strong> Хочется увеличить
  <code>H</code>, чтобы в память влезало больше контекста, — но цена растёт
  квадратично, и вместе с ней растёт то самое произведение якобианов из пятой
  части. Именно этот компромисс позже и решают воротные ячейки.
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> <code>W<sub>hh</sub></code> квадратная,
  <code>[H × H]</code>, потому что состояние на каждом шаге должно возвращаться в
  себя того же размера; поэтому вся история сжимается в фиксированные
  <code>H</code> чисел.
</div>

---

## Часть 7. Код: от текстовой последовательности к PyTorch — три версии одной RNN

<p>
  Теперь соберём forward и BPTT в коде по той же структуре, что использовалась для
  логистической регрессии. Вместо табличных признаков здесь есть последовательность
  <code>«кот сидит на коврике»</code>. На вход подаются первые три токена, а на каждом
  такте сеть учится предсказывать следующий: <code>кот → сидит</code>,
  <code>сидит → на</code>, <code>на → коврике</code>.
</p>

### Данные: строка → токены → словарь → one-hot

<p>
  Слова переводятся в целочисленные идентификаторы, затем во входные one-hot-векторы.
  Поэтому один объект теперь имеет не форму <code>(P,)</code>, а форму
  <code>(T, V)</code>: длина последовательности × размер словаря.
</p>

### Версия 1. Функции на NumPy: forward и BPTT вручную

<p>
  В этой версии видны все вычисления статьи. Forward переносит скрытое состояние слева
  направо, а <code>backward</code> идёт по сохранённым состояниям в обратном порядке.
  Матрица <code>W<sub>hh</sub></code> одна и та же на всех тактах, поэтому её градиент
  накапливается внутри обратного цикла.
</p>
<pre><code class="language-python">import numpy as np

# Текстовая последовательность: на каждом такте предсказываем следующее слово.
tokens = &quot;кот сидит на коврике&quot;.split()
vocab = sorted(set(tokens))
to_id = {word: i for i, word in enumerate(vocab)}

x_ids = np.array([to_id[word] for word in tokens[:-1]])   # кот, сидит, на
y_ids = np.array([to_id[word] for word in tokens[1:]])    # сидит, на, коврике

T = len(x_ids)                  # 3 такта
V = len(vocab)                  # размер словаря
H = 8                           # размер скрытого состояния
X = np.eye(V)[x_ids]            # one-hot, форма (T, V)

rng = np.random.default_rng(7)
Wxh = rng.normal(0, 0.2, (V, H)) # вход xᵗ -&gt; hᵗ
Whh = rng.normal(0, 0.2, (H, H)) # память hᵗ⁻¹ -&gt; hᵗ
Why = rng.normal(0, 0.2, (H, V)) # состояние hᵗ -&gt; логиты
bh = np.zeros(H)
by = np.zeros(V)

def softmax(z):
    z = z - z.max(axis=-1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=-1, keepdims=True)

def forward(X):
    hs = [np.zeros(H)]
    probs = []
    for xt in X:
        ht = np.tanh(xt @ Wxh + hs[-1] @ Whh + bh)
        pt = softmax(ht @ Why + by)
        hs.append(ht)
        probs.append(pt)
    return np.array(hs), np.array(probs)

def cross_entropy(probs, targets):
    return -np.log(probs[np.arange(len(targets)), targets] + 1e-9).mean()

def backward(X, targets, hs, probs):
    # Производная softmax + cross-entropy по логитам.
    dlogits = probs.copy()
    dlogits[np.arange(T), targets] -= 1
    dlogits /= T

    dWxh = np.zeros_like(Wxh)
    dWhh = np.zeros_like(Whh)
    dWhy = hs[1:].T @ dlogits
    dbh = np.zeros_like(bh)
    dby = dlogits.sum(axis=0)
    dh_next = np.zeros(H)

    # BPTT: идём от последнего такта к первому.
    for t in range(T - 1, -1, -1):
        dh = dlogits[t] @ Why.T + dh_next
        dz = dh * (1 - hs[t + 1] ** 2)       # производная tanh
        dWxh += np.outer(X[t], dz)
        dWhh += np.outer(hs[t], dz)
        dbh += dz
        dh_next = dz @ Whh.T

    return dWxh, dWhh, dWhy, dbh, dby

lr = 0.2
for epoch in range(1200):
    hs, probs = forward(X)                    # FORWARD
    grads = backward(X, y_ids, hs, probs)    # BACKWARD THROUGH TIME
    for grad in grads:
        np.clip(grad, -1.0, 1.0, out=grad)   # gradient clipping
    Wxh -= lr * grads[0]                     # UPDATE
    Whh -= lr * grads[1]
    Why -= lr * grads[2]
    bh  -= lr * grads[3]
    by  -= lr * grads[4]

hs, probs = forward(X)
predicted = [vocab[i] for i in probs.argmax(axis=1)]
print(predicted)                              # [&#x27;сидит&#x27;, &#x27;на&#x27;, &#x27;коврике&#x27;]</code></pre>

<div class="callout-blue">
  <strong>Почему сохраняются все h.</strong> Для BPTT нужны промежуточные состояния каждого
  такта: производная <code>tanh</code> на шаге <code>t</code> вычисляется через
  <code>h<sup>t</sup></code>, а рекуррентный градиент передаётся дальше к
  <code>h<sup>t−1</sup></code>.
</div>

### Версия 2. Те же вычисления внутри NumPy-класса

<p>
  Математика не меняется: параметры становятся полями объекта, <code>forward</code>
  возвращает состояния и вероятности, а <code>train_step</code> выполняет один полный
  цикл forward → loss → BPTT → clipping → update.
</p>
<pre><code class="language-python">class SimpleRNNNumPy:
    def __init__(self, vocab_size, hidden_size, seed=7):
        rng = np.random.default_rng(seed)
        self.V = vocab_size
        self.H = hidden_size
        self.Wxh = rng.normal(0, 0.2, (self.V, self.H))
        self.Whh = rng.normal(0, 0.2, (self.H, self.H))
        self.Why = rng.normal(0, 0.2, (self.H, self.V))
        self.bh = np.zeros(self.H)
        self.by = np.zeros(self.V)

    def forward(self, X):
        hs = [np.zeros(self.H)]
        probs = []
        for xt in X:
            ht = np.tanh(xt @ self.Wxh + hs[-1] @ self.Whh + self.bh)
            pt = softmax(ht @ self.Why + self.by)
            hs.append(ht)
            probs.append(pt)
        return np.array(hs), np.array(probs)

    def train_step(self, X, targets, lr=0.2):
        T = len(targets)
        hs, probs = self.forward(X)

        dlogits = probs.copy()
        dlogits[np.arange(T), targets] -= 1
        dlogits /= T

        dWxh = np.zeros_like(self.Wxh)
        dWhh = np.zeros_like(self.Whh)
        dWhy = hs[1:].T @ dlogits
        dbh = np.zeros_like(self.bh)
        dby = dlogits.sum(axis=0)
        dh_next = np.zeros(self.H)

        for t in range(T - 1, -1, -1):
            dh = dlogits[t] @ self.Why.T + dh_next
            dz = dh * (1 - hs[t + 1] ** 2)
            dWxh += np.outer(X[t], dz)
            dWhh += np.outer(hs[t], dz)
            dbh += dz
            dh_next = dz @ self.Whh.T

        grads = [dWxh, dWhh, dWhy, dbh, dby]
        for grad in grads:
            np.clip(grad, -1.0, 1.0, out=grad)

        self.Wxh -= lr * dWxh
        self.Whh -= lr * dWhh
        self.Why -= lr * dWhy
        self.bh  -= lr * dbh
        self.by  -= lr * dby
        return cross_entropy(probs, targets)

model = SimpleRNNNumPy(vocab_size=V, hidden_size=H)
for epoch in range(1200):
    loss = model.train_step(X, y_ids)

_, probs = model.forward(X)
print([vocab[i] for i in probs.argmax(axis=1)])</code></pre>

### Версия 3. PyTorch через наследование от nn.Module

<p>
  В PyTorch рекуррентный слой и выходная голова остаются отдельными объектами класса —
  <code>Sequential</code> здесь не используется. <code>nn.RNN</code> строит те же состояния
  <code>h¹, …, hᵀ</code>, а <code>loss.backward()</code> автоматически запускает BPTT по
  развёрнутому вычислительному графу.
</p>
<pre><code class="language-python">import torch
import torch.nn as nn

torch.manual_seed(7)

# Тот же one-hot вход: (batch=1, time=T, vocab=V).
Xt = torch.tensor(X[None, :, :], dtype=torch.float32)
yt = torch.tensor(y_ids[None, :], dtype=torch.long)

class TinyRNN(nn.Module):
    def __init__(self, vocab_size, hidden_size):
        super().__init__()
        self.rnn = nn.RNN(
            input_size=vocab_size,
            hidden_size=hidden_size,
            batch_first=True,
        )
        self.head = nn.Linear(hidden_size, vocab_size)

    def forward(self, x, h0=None):
        states, hT = self.rnn(x, h0)   # states: (B, T, H)
        logits = self.head(states)     # logits: (B, T, V)
        return logits, hT

model = TinyRNN(vocab_size=V, hidden_size=H)
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.05)

for epoch in range(500):
    optimizer.zero_grad()
    logits, hT = model(Xt)             # FORWARD
    loss = loss_fn(
        logits.reshape(-1, V),
        yt.reshape(-1),
    )                                  # LOSS по всем тактам
    loss.backward()                    # BPTT строит autograd
    nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    optimizer.step()                   # UPDATE

pred_ids = logits.argmax(dim=-1)[0].tolist()
print([vocab[i] for i in pred_ids])    # [&#x27;сидит&#x27;, &#x27;на&#x27;, &#x27;коврике&#x27;]</code></pre>

<p>
  Во всех трёх вариантах результат один: после токена <code>«кот»</code> сеть выдаёт
  <code>«сидит»</code>, затем <code>«на»</code> и <code>«коврике»</code>. Разница только в том,
  кто реализует производные: в NumPy мы явно пишем обратный цикл по времени, а PyTorch
  сохраняет граф операций и вычисляет градиенты через autograd.
</p>

<div class="callout-yellow">
  <strong>Это учебный пример, а не языковая модель.</strong> Один короткий текст позволяет
  проверить формы и BPTT, но модель просто запоминает последовательность. Для реального
  обучения нужны много предложений, батчи, padding/mask и обычно embedding вместо one-hot.
</div>


### Куда это ведёт дальше

<p>
  Vanilla RNN почти не используют в продакшене — и именно из-за произведения
  якобианов. LSTM и GRU решают проблему тем, что добавляют в цепочку путь, по
  которому состояние переносится <em>почти без умножения на матрицу</em>:
  в LSTM это ячейка памяти <code>c<sub>t</sub></code>, обновляемая сложением, а
  затвор забывания сам решает, что сохранить. Трансформеры пошли дальше и убрали
  рекурсию совсем, заменив её вниманием — что заодно вернуло возможность
  параллельного вычисления по времени.
</p>

<div class="callout-blue">
  <strong>Зачем тогда разбирать RNN.</strong> Все ключевые идеи — скрытое
  состояние, общие веса, развёртка, градиент через время, затухание — переходят в
  LSTM, GRU и state-space модели без изменений. Понять их проще всего на самой
  простой ячейке, где ничего не спрятано за затворами.
</div>

---



## Модификация RNN: LSTM и управляемая память

<p>
  LSTM добавляет к ячейке второй вектор состояния, память <span class="math-inline" data-tex="c_t"></span> той же длины
  <code>H</code>, и три сигмоидных слоя-ворот <span class="math-inline" data-tex="f_t, i_t, o_t"></span>, которые получают
  тот же вход, что и ячейка: <span class="math-inline" data-tex="x_t"></span> и <span class="math-inline" data-tex="h_{t-1}"></span>.
  Сама ячейка RNN остаётся внутри как кандидат на запись
  <span class="math-inline" data-tex="g_t=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)"></span>. Память меняется только
  поэлементно: ворота забывания решают, какую долю каждой координаты оставить, ворота входа решают, сколько записать из кандидата,
  а ворота выхода выбирают, какую часть памяти выдать наружу.
</p>

<div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+i_t\odot g_t,\qquad h_t=o_t\odot\tanh(c_t)"></div>

<p>
  Из первой формулы на обратном проходе получается
  <span class="math-inline" data-tex="dc_{t-1}=dc_t\odot f_t+\ldots"></span>: по линии памяти градиент умножается только
  на значения ворот забывания, без <span class="math-inline" data-tex="W_{hh}^{\top}"></span> и без производной
  <code>tanh</code>. Если сеть держит <span class="math-inline" data-tex="f\approx1"></span> на нужной координате, градиент
  доходит до далёких тактов. За это приходится платить четырьмя слоями вместо одного: параметров и умножений на такт вчетверо больше.
</p>

<div class="callout-blue">
  <strong>Подробный разбор</strong> есть в статье <a href="article.html?slug=lstm-from-zero">«LSTM с нуля»</a>. Там ячейка
  собирается из этой RNN по одной детали, кандидат использует ровно эти
  <span class="math-inline" data-tex="W_{xh}, W_{hh}, b_h"></span>, а прямой и обратный проход посчитаны руками на той же
  фразе ⟨BOS⟩ you will pass. Там же опыт, где RNN и LSTM учатся помнить токен через 50 тактов, и три версии кода.
</div>

## Часть 8. Что важно уметь восстановить по памяти

<ol class="end-list">
  <li><strong>RNN — линейный слой с двумя входами:</strong> текущий токен и собственное состояние с прошлого шага.</li>
  <li><strong>Скрытое состояние</strong> <code>h<sub>t</sub> = tanh(x<sub>t</sub>W<sub>xh</sub> + h<sub>t−1</sub>W<sub>hh</sub> + b<sub>h</sub>)</code> — это и выход, и память.</li>
  <li><strong>W<sub>hh</sub> обязана быть квадратной</strong> <code>[H, H]</code>: состояние возвращается в себя того же размера, поэтому вся история сжата в <code>H</code> чисел.</li>
  <li><strong>Ошибка последовательности</strong> — сумма (или среднее) обычных loss'ов по шагам; padding нужно маскировать.</li>
  <li><strong>Градиенты по <code>W<sub>hy</sub></code> и <code>b<sub>y</sub></code></strong> — локальные: рекурсии по времени нет.</li>
  <li><strong>Градиенты по <code>W<sub>xh</sub></code> и <code>W<sub>hh</sub></code> раскрываются рекурсивно:</strong> общий параметр получает вклад от каждого такта, а путь от далёкого такта проходит через <code>∂h<sup>t</sup>/∂h<sup>t−1</sup></code>.</li>
  <li><strong>BPTT на практике</strong> — одна обратная рекурсия: <code>δ<sub>t</sub> = (1 − h<sub>t</sub><sup>2</sup>) ⊙ (dz<sub>t</sub>W<sub>hy</sub><sup>⊤</sup> + δ<sub>t+1</sub>W<sub>hh</sub><sup>⊤</sup>)</code>.</li>
  <li><strong>Затухание и взрыв</strong> — следствие произведения <code>T − k</code> одинаковых якобианов; лечатся клиппингом, усечением и воротными ячейками.</li>
  <li><strong>Forward запоминает все такты:</strong> входы, состояния <code>h<sub>0</sub>…h<sub>T</sub></code> и предсказания — память растёт линейно по <code>T</code>, а строка <code>W<sub>xh</sub></code> для токена, ни разу не бывшего входом, получает нулевой градиент.</li>
  <li><strong>Проверка градиента</strong> центральными разностями ловит ошибку в выкладке: расхождение должно быть порядка <code>10<sup>−10</sup></code>.</li>
  <li>Формы всегда сходятся: градиент по параметру имеет ту же форму, что и параметр. Это самая быстрая проверка любой выкладки.</li>
</ol>

<p>
  Если держать в голове одну картину, пусть это будет не формула, а стрелка,
  идущая вправо по времени, и вторая — красная, идущая обратно через все те же
  состояния. <strong>Значения текут вперёд, градиенты — назад по той же цепочке</strong>,
  и каждый лишний такт добавляет к градиенту ещё одно умножение на ту же матрицу.
  Всё остальное в рекуррентных сетях — попытки сделать это умножение безопасным.
</p>

<p class="tiny">
  Числовые значения в статье получены из явно заданных матриц
  <code>W<sub>xh</sub>, W<sub>hh</sub>, W<sub>hy</sub></code> и проверены
  сравнением аналитических градиентов с численными (центральные разности,
  ε = 10⁻⁶, расхождение ≈ 10⁻¹⁰); один шаг с η = 0,5 снижает loss на фразе
  с 1,5192 до 1,3478. Значения округлены до четырёх знаков, в сценах обычно до трёх.
</p>

<script>
(function () {
  'use strict';
  // Строки формул для сцен. Заполняются до renderProseMath шелла.
  var FWDF = {"fx": "\\begin{gathered}x_t\\in\\mathbb{R}^{1\\times4},\\quad h_t\\in\\mathbb{R}^{1\\times2}\\\\W_{xh}\\in\\mathbb{R}^{4\\times2},\\ W_{hh}\\in\\mathbb{R}^{2\\times2},\\ b_h\\in\\mathbb{R}^{2}\\\\W_{hy}\\in\\mathbb{R}^{2\\times4},\\ b_y\\in\\mathbb{R}^{4}\\end{gathered}", "fa": "a_t=x_tW_{xh}+h_{t-1}W_{hh}+b_h,\\qquad h_0=0\\quad\\Rightarrow\\quad a_t\\in\\mathbb{R}^{1\\times2}", "fh": "h_t=\\tanh(a_t)\\ (\\text{поэлементно}),\\qquad \\tanh^{\\prime}(a_t)=1-h_t^{2}", "fz": "z_t=h_tW_{hy}+b_y\\in\\mathbb{R}^{1\\times4}", "fs": "\\hat y_{t,k}=\\dfrac{e^{z_{t,k}}}{\\sum_j e^{z_{t,j}}}", "fl": "\\mathcal L_t=-\\log \\hat y_{t,c_t},\\qquad (c_1,c_2,c_3)=(\\text{you},\\,\\text{will},\\,\\text{pass})", "fL": "\\mathcal L=\\frac{1}{T}\\sum_{t=1}^{T}\\mathcal L_t,\\qquad T=3"};
  var FWDN = {"fx": "X=\\begin{bmatrix}1&0&0&0\\\\0&1&0&0\\\\0&0&1&0\\end{bmatrix}\\begin{matrix}\\leftarrow \\langle\\text{BOS}\\rangle\\\\ \\leftarrow \\text{you}\\\\ \\leftarrow \\text{will}\\end{matrix}", "fw": "W_{xh}=\\begin{bmatrix}0{,}5&-0{,}4\\\\0{,}2&0{,}9\\\\-0{,}6&0{,}3\\\\0{,}7&0{,}1\\end{bmatrix},\\quad W_{hh}=\\begin{bmatrix}0{,}4&-0{,}2\\\\0{,}1&0{,}5\\end{bmatrix},\\quad b_h=\\left(0{,}1;\\ -0{,}1\\right)", "fa": "\\begin{gathered}A=\\begin{bmatrix}0{,}6000&-0{,}5000\\\\0{,}4686&0{,}4615\\\\-0{,}2820&0{,}3283\\end{bmatrix}\\\\a_2=\\underbrace{\\left(0{,}2;\\ 0{,}9\\right)}_{x_2W_{xh}}+\\underbrace{\\left(0{,}1686;\\ -0{,}3385\\right)}_{h_1W_{hh}}+\\left(0{,}1;\\ -0{,}1\\right)\\end{gathered}", "fh": "H=\\tanh(A)=\\begin{bmatrix}0{,}5370&-0{,}4621\\\\0{,}4371&0{,}4313\\\\-0{,}2748&0{,}3169\\end{bmatrix}", "fz": "\\begin{gathered}W_{hy}=\\begin{bmatrix}0{,}3&-0{,}5&0{,}8&0{,}2\\\\-0{,}7&0{,}6&0{,}1&0{,}4\\end{bmatrix},\\ \\ b_y=\\left(0;\\ 0{,}1;\\ -0{,}2;\\ 0\\right)\\\\Z=\\begin{bmatrix}0{,}4846&-0{,}4458&0{,}1834&-0{,}0774\\\\-0{,}1708&0{,}1403&0{,}1928&0{,}2599\\\\-0{,}3043&0{,}4276&-0{,}3881&0{,}0718\\end{bmatrix}\\end{gathered}", "fs": "\\begin{gathered}\\hat Y=\\begin{bmatrix}0{,}3698&0{,}1458&0{,}2736&0{,}2108\\\\0{,}1872&0{,}2555&0{,}2693&0{,}2880\\\\0{,}1833&0{,}3811&0{,}1686&0{,}2670\\end{bmatrix}\\\\\\text{сумма каждой строки}=1\\end{gathered}", "fl": "\\begin{gathered}\\mathcal L_t=\\bigl(-\\log 0{,}1458;\\ -\\log 0{,}2693;\\ -\\log 0{,}2670\\bigr)\\\\=\\left(1{,}9253;\\ 1{,}3120;\\ 1{,}3204\\right)\\end{gathered}", "fL": "\\mathcal L=\\tfrac13\\left(1{,}9253+1{,}3120+1{,}3204\\right)=1{,}5192"};
  var BWDF = {"bs": "dz_t=\\dfrac{\\partial \\mathcal L}{\\partial z_t}=\\dfrac{\\hat y_t-y_t}{T}", "bf": "dW_{hy}=\\sum_t h_t^{\\top}dz_t,\\quad db_y=\\sum_t dz_t,\\quad dh_t^{\\text{out}}=dz_t\\,W_{hy}^{\\top}", "bh": "dh_t=dh_t^{\\text{out}}+\\delta_{t+1}W_{hh}^{\\top},\\qquad \\delta_{T+1}=0", "bc": "\\delta_t=dh_t\\odot\\left(1-h_t^{2}\\right)", "bw": "dW_{hh}=\\sum_{t}h_{t-1}^{\\top}\\delta_t,\\quad dW_{xh}=\\sum_{t}x_t^{\\top}\\delta_t,\\quad db_h=\\sum_t\\delta_t", "bx": "dx_t=\\delta_t\\,W_{xh}^{\\top},\\qquad dh_0=\\delta_1W_{hh}^{\\top}"};
  var BWDN = {"bz": "dZ=\\frac{\\hat Y-Y}{3}=\\begin{bmatrix}0{,}1233&-0{,}2847&0{,}0912&0{,}0703\\\\0{,}0624&0{,}0852&-0{,}2436&0{,}0960\\\\0{,}0611&0{,}1270&0{,}0562&-0{,}2443\\end{bmatrix}", "bo": "dH^{\\text{out}}=dZ\\,W_{hy}^{\\top}=\\begin{bmatrix}0{,}2664&-0{,}2199\\\\-0{,}1995&0{,}0215\\\\-0{,}0491&-0{,}0587\\end{bmatrix}", "bh": "dH=dH^{\\text{out}}+\\underbrace{\\begin{bmatrix}-0{,}0655&-0{,}0206\\\\-0{,}0076&-0{,}0309\\\\0&0\\end{bmatrix}}_{\\delta_{t+1}W_{hh}^{\\top}}=\\begin{bmatrix}0{,}2009&-0{,}2405\\\\-0{,}2071&-0{,}0095\\\\-0{,}0491&-0{,}0587\\end{bmatrix}", "bd": "\\begin{gathered}1-H^2=\\begin{bmatrix}0{,}7116&0{,}7864\\\\0{,}8090&0{,}8140\\\\0{,}9245&0{,}8995\\end{bmatrix}\\\\\\Delta=dH\\odot(1-H^2)=\\begin{bmatrix}0{,}1429&-0{,}1891\\\\-0{,}1676&-0{,}0077\\\\-0{,}0454&-0{,}0528\\end{bmatrix}\\end{gathered}", "bw": "\\begin{gathered}dW_{xh}=X^{\\top}\\Delta=\\begin{bmatrix}0{,}1429&-0{,}1891\\\\-0{,}1676&-0{,}0077\\\\-0{,}0454&-0{,}0528\\\\0&0\\end{bmatrix}\\\\dW_{hh}=\\begin{bmatrix}-0{,}1098&-0{,}0272\\\\0{,}0579&-0{,}0192\\end{bmatrix},\\quad db_h=\\left(-0{,}0700;\\ -0{,}2496\\right)\\end{gathered}", "bw2": "\\begin{gathered}dW_{hy}=\\begin{bmatrix}0{,}0767&-0{,}1506&-0{,}0729&0{,}1468\\\\-0{,}0107&0{,}2086&-0{,}1294&-0{,}0685\\end{bmatrix}\\\\db_y=\\left(0{,}2468;\\ -0{,}0725;\\ -0{,}0962;\\ -0{,}0781\\right)\\end{gathered}"};
  function fill(attr, table) {
    document.querySelectorAll('[' + attr + ']').forEach(function (node) {
      var key = node.getAttribute(attr);
      if (table[key]) node.setAttribute('data-tex', table[key]);
    });
  }
  fill('data-fwdf-tex', FWDF);
  fill('data-fwdn-tex', FWDN);
  fill('data-bwdf-tex', BWDF);
  fill('data-bwdn-tex', BWDN);
})();
</script>

<script>
(function () {
  'use strict';

  function initStages() {
    document.querySelectorAll('.stage').forEach(function (stage) {
      if (stage.dataset.ready === '1') return;
      var svg = stage.querySelector('.stage-figure svg');
      var figure = stage.querySelector('.stage-figure');
      var panels = Array.prototype.slice.call(stage.querySelectorAll('.step-panel'));
      var groups = svg ? Array.prototype.slice.call(svg.querySelectorAll('[data-key]')) : [];
      var prev = stage.querySelector('[data-nav="prev"]');
      var next = stage.querySelector('[data-nav="next"]');
      var counter = stage.querySelector('.stage-counter');
      var progress = stage.querySelector('.stage-progress');
      if (!svg || !panels.length || !prev || !next || !counter || !progress) return;

      var cur = 0;
      panels.forEach(function () { progress.appendChild(document.createElement('i')); });
      var ticks = Array.prototype.slice.call(progress.querySelectorAll('i'));

      function render() {
        var panel = panels[cur];
        var on = (panel.getAttribute('data-on') || '').split(/\s+/).filter(Boolean);
        var focus = (panel.getAttribute('data-focus') || '').split(/\s+/).filter(Boolean);

        groups.forEach(function (group) {
          var key = group.getAttribute('data-key');
          var active = on.indexOf(key) !== -1;
          var only = group.hasAttribute('data-only');
          group.classList.toggle('is-hidden', only && !active);
          group.classList.toggle('is-dim', !active && !only);
          group.classList.toggle('is-focus', focus.indexOf(key) !== -1);
        });

        panels.forEach(function (panelNode, index) {
          panelNode.classList.toggle('active', index === cur);
        });
        ticks.forEach(function (tick, index) {
          tick.classList.toggle('done', index <= cur);
        });

        counter.textContent = (cur + 1) + ' из ' + panels.length;
        prev.disabled = cur === 0;
        next.textContent = cur === panels.length - 1 ? 'Сначала ↺' : 'Далее →';

        requestAnimationFrame(function () {
          if (!figure || figure.scrollWidth <= figure.clientWidth) return;
          var focused = groups.filter(function (group) {
            return focus.indexOf(group.getAttribute('data-key')) !== -1 &&
              !group.classList.contains('is-hidden');
          });
          if (!focused.length) { figure.scrollLeft = 0; return; }
          var wrapRect = figure.getBoundingClientRect();
          var left = Infinity;
          var right = -Infinity;
          focused.forEach(function (group) {
            var rect = group.getBoundingClientRect();
            left = Math.min(left, rect.left - wrapRect.left + figure.scrollLeft);
            right = Math.max(right, rect.right - wrapRect.left + figure.scrollLeft);
          });
          var target = (left + right) / 2 - figure.clientWidth / 2;
          figure.scrollLeft = Math.max(0, Math.min(target, figure.scrollWidth - figure.clientWidth));
        });
      }

      function move(delta) {
        var target = cur + delta;
        if (target < 0) return;
        if (target >= panels.length) target = 0;
        cur = target;
        render();
      }

      prev.addEventListener('click', function () { move(-1); });
      next.addEventListener('click', function () { move(1); });
      stage.addEventListener('keydown', function (event) {
        if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
        if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
      });
      stage.dataset.ready = '1';
      render();
    });
  }

  /* ---------------- сквозной числовой пример ---------------- */

  var Wxh = [[0.5, -0.4], [0.2, 0.9], [-0.6, 0.3], [0.7, 0.1]];
  var Whh = [[0.4, -0.2], [0.1, 0.5]];
  var Why = [[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]];
  var bh = [0.1, -0.1];
  var by = [0, 0.1, -0.2, 0];
  var Xseq = [[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0]];
  var targets = [1, 2, 3];
  var vocab = ['<BOS>', 'you', 'will', 'pass'];
  var TSTEPS = 3;

  function vm(v, M) {
    var cols = M[0].length, out = [], j, i, s;
    for (j = 0; j < cols; j += 1) { s = 0; for (i = 0; i < v.length; i += 1) s += v[i] * M[i][j]; out.push(s); }
    return out;
  }
  function vmT(v, M) {
    return M.map(function (row) { return row.reduce(function (s, x, j) { return s + x * v[j]; }, 0); });
  }
  function addV(a, b) { return a.map(function (x, i) { return x + b[i]; }); }
  function mulV(a, b) { return a.map(function (x, i) { return x * b[i]; }); }
  function outer(a, b) { return a.map(function (x) { return b.map(function (y) { return x * y; }); }); }
  function addM(A, B) { return A.map(function (row, i) { return row.map(function (x, j) { return x + B[i][j]; }); }); }
  function zerosM(n, m) {
    var out = [], i, j, row;
    for (i = 0; i < n; i += 1) { row = []; for (j = 0; j < m; j += 1) row.push(0); out.push(row); }
    return out;
  }
  function softmax(v) {
    var mx = Math.max.apply(null, v);
    var e = v.map(function (x) { return Math.exp(x - mx); });
    var s = e.reduce(function (a, b) { return a + b; }, 0);
    return e.map(function (x) { return x / s; });
  }
  function mm2(A, B) {
    return [
      [A[0][0] * B[0][0] + A[0][1] * B[1][0], A[0][0] * B[0][1] + A[0][1] * B[1][1]],
      [A[1][0] * B[0][0] + A[1][1] * B[1][0], A[1][0] * B[0][1] + A[1][1] * B[1][1]]
    ];
  }
  function spectral2(M) {
    var a = M[0][0], b = M[0][1], c = M[1][0], d = M[1][1];
    var p = a * a + c * c, q = a * b + c * d, r = b * b + d * d;
    var tr = p + r, det = p * r - q * q;
    var disc = Math.max(tr * tr - 4 * det, 0);
    return Math.sqrt((tr + Math.sqrt(disc)) / 2);
  }

  var EX = (function () {
    var hs = [[0, 0]], as = [], zs = [], ps = [], Ls = [], hW = [], xW = [], t;
    for (t = 0; t < TSTEPS; t += 1) {
      var xw = vm(Xseq[t], Wxh);
      var hw = vm(hs[t], Whh);
      var a = addV(addV(xw, hw), bh);
      var h = a.map(Math.tanh);
      var z = addV(vm(h, Why), by);
      var p = softmax(z);
      xW.push(xw); hW.push(hw); as.push(a); hs.push(h); zs.push(z); ps.push(p);
      Ls.push(-Math.log(p[targets[t]]));
    }
    var L = (Ls[0] + Ls[1] + Ls[2]) / TSTEPS;

    var dWhy = zerosM(2, 4), dWhh = zerosM(2, 2), dWxh = zerosM(4, 2);
    var dbh = [0, 0], dby = [0, 0, 0, 0];
    var dz = [], dhOut = [], dhFut = [], dh = [], delta = [], tanhD = [];
    var nextDelta = [0, 0];
    for (t = TSTEPS - 1; t >= 0; t -= 1) {
      var g = ps[t].map(function (v, i) { return (v - (i === targets[t] ? 1 : 0)) / TSTEPS; });
      dz[t] = g;
      dWhy = addM(dWhy, outer(hs[t + 1], g));
      dby = addV(dby, g);
      var own = vmT(g, Why);
      var future = vmT(nextDelta, Whh);
      var dhT = addV(own, future);
      var td = hs[t + 1].map(function (v) { return 1 - v * v; });
      var de = mulV(dhT, td);
      dhOut[t] = own; dhFut[t] = future; dh[t] = dhT; tanhD[t] = td; delta[t] = de;
      dWhh = addM(dWhh, outer(hs[t], de));
      dWxh = addM(dWxh, outer(Xseq[t], de));
      dbh = addV(dbh, de);
      nextDelta = de;
    }

    function jacobian(h) {
      return [
        [(1 - h[0] * h[0]) * Whh[0][0], (1 - h[0] * h[0]) * Whh[1][0]],
        [(1 - h[1] * h[1]) * Whh[0][1], (1 - h[1] * h[1]) * Whh[1][1]]
      ];
    }
    var J3 = jacobian(hs[3]), J2 = jacobian(hs[2]);

    return {
      hs: hs, as: as, zs: zs, ps: ps, Ls: Ls, L: L, xW: xW, hW: hW,
      dz: dz, dhOut: dhOut, dhFut: dhFut, dh: dh, delta: delta, tanhD: tanhD,
      dWhy: dWhy, dWhh: dWhh, dWxh: dWxh, dbh: dbh, dby: dby,
      n3: spectral2(J3), n2: spectral2(J2), nProd: spectral2(mm2(J3, J2))
    };
  }());

  /* ---------------- форматирование ---------------- */

  function fx(value, digits) {
    var s = Number(value).toFixed(digits);
    if (Number(s) === 0) s = Math.abs(Number(s)).toFixed(digits);
    return s;
  }
  function rowTex(v, digits) {
    return '\\left(' + v.map(function (x) { return fx(x, digits); }).join(',\\;') + '\\right)';
  }
  function matTex(M, digits) {
    return '\\begin{pmatrix}' + M.map(function (row) {
      return row.map(function (x) { return fx(x, digits); }).join('&');
    }).join('\\\\') + '\\end{pmatrix}';
  }
  function applyTex(attribute, table) {
    document.querySelectorAll('[' + attribute + ']').forEach(function (node) {
      var key = node.getAttribute(attribute);
      if (Object.prototype.hasOwnProperty.call(table, key)) node.setAttribute('data-tex', table[key]);
    });
  }
  var SUP = { '0': '\u2070', '1': '\u00b9', '2': '\u00b2', '3': '\u00b3', '4': '\u2074', '5': '\u2075', '6': '\u2076', '7': '\u2077', '8': '\u2078', '9': '\u2079', '-': '\u207b' };
  function powerFmt(value) {
    if (value >= 0.01 && value < 10000) {
      return value >= 100 ? String(Math.round(value)) : String(Number(value.toPrecision(3)));
    }
    var parts = value.toExponential(1).split('e');
    var exponent = String(Number(parts[1])).split('').map(function (ch) { return SUP[ch] || ch; }).join('');
    return parts[0] + '\u00b710' + exponent;
  }
  function minus(text) { return String(text).replace(/-/g, '\u2212'); }

  /* ---------------- числовые сцены ---------------- */

  function initForwardNumeric() {
    var table = {
      params: '\\begin{aligned}W_{xh}&=' + matTex(Wxh, 1) + ',\\qquad W_{hh}=' + matTex(Whh, 1) +
        ',\\qquad W_{hy}=' + matTex(Why, 1) + ',\\\\[6pt]b_h&=' + rowTex(bh, 1) +
        ',\\qquad b_y=' + rowTex(by, 1) + ',\\qquad h_0=\\left(0,\\;0\\right),\\qquad T=3.\\end{aligned}',
      a1: '\\begin{aligned}a_1&=x_1W_{xh}+h_0W_{hh}+b_h\\\\&=' + rowTex(EX.xW[0], 1) + '+\\left(0,\\;0\\right)+' +
        rowTex(bh, 1) + '=' + rowTex(EX.as[0], 4) + '.\\end{aligned}',
      h1: 'h_1=\\tanh' + rowTex(EX.as[0], 4) + '=' + rowTex(EX.hs[1], 4) + '.',
      z1: '\\begin{aligned}z_1&=h_1W_{hy}+b_y\\\\&=' + rowTex(EX.hs[1], 4) + matTex(Why, 1) + '+' + rowTex(by, 1) +
        '=' + rowTex(EX.zs[0], 4) + '.\\end{aligned}',
      l1: '\\begin{aligned}\\hat y_1&=\\mathrm{softmax}' + rowTex(EX.zs[0], 4) + '=' + rowTex(EX.ps[0], 4) +
        ',\\\\[4pt]\\mathcal{L}_1&=-\\log ' + fx(EX.ps[0][1], 4) + '=' + fx(EX.Ls[0], 4) + '.\\end{aligned}',
      t2: '\\begin{aligned}a_2&=' + rowTex(EX.xW[1], 1) + '+' + rowTex(EX.hW[1], 4) + '+' + rowTex(bh, 1) +
        '=' + rowTex(EX.as[1], 4) + ',\\\\h_2&=\\tanh a_2=' + rowTex(EX.hs[2], 4) +
        ',\\\\\\hat y_2&=' + rowTex(EX.ps[1], 4) + ',\\qquad \\mathcal{L}_2=' + fx(EX.Ls[1], 4) + '.\\end{aligned}',
      t3: '\\begin{aligned}a_3&=' + rowTex(EX.xW[2], 1) + '+' + rowTex(EX.hW[2], 4) + '+' + rowTex(bh, 1) +
        '=' + rowTex(EX.as[2], 4) + ',\\\\h_3&=\\tanh a_3=' + rowTex(EX.hs[3], 4) +
        ',\\\\\\hat y_3&=' + rowTex(EX.ps[2], 4) + ',\\qquad \\mathcal{L}_3=' + fx(EX.Ls[2], 4) + '.\\end{aligned}',
      total: '\\mathcal{L}=\\frac{\\mathcal{L}_1+\\mathcal{L}_2+\\mathcal{L}_3}{3}=\\frac{' +
        fx(EX.Ls[0], 4) + '+' + fx(EX.Ls[1], 4) + '+' + fx(EX.Ls[2], 4) + '}{3}=' + fx(EX.L, 4) + '.',
      save: '\\begin{aligned}h_1&=' + rowTex(EX.hs[1], 4) + ',\\quad h_2=' + rowTex(EX.hs[2], 4) +
        ',\\quad h_3=' + rowTex(EX.hs[3], 4) + ',\\\\[4pt]\\hat Y&=' + matTex(EX.ps, 4) +
        ',\\qquad X=' + matTex(Xseq, 0) + '.\\end{aligned}'
    };
    applyTex('data-fw-tex', table);
  }

  function initBpttNumeric() {
    var table = {
      start: '\\begin{aligned}\\delta_4&=\\left(0,\\;0\\right),\\\\[4pt]\\frac{\\partial\\mathcal{L}}{\\partial W_{xh}}&=0,\\qquad' +
        '\\frac{\\partial\\mathcal{L}}{\\partial W_{hh}}=0,\\qquad\\frac{\\partial\\mathcal{L}}{\\partial W_{hy}}=0.\\end{aligned}',
      dz3: '\\begin{aligned}dz_3&=\\frac{\\hat y_3-y_3}{T}=\\frac{' + rowTex(EX.ps[2], 4) +
        '-\\left(0,\\;0,\\;0,\\;1\\right)}{3}\\\\[4pt]&=' + rowTex(EX.dz[2], 4) + '.\\end{aligned}',
      dh3: '\\begin{aligned}dh_3&=dz_3W_{hy}^{\\top}+\\delta_4W_{hh}^{\\top}\\\\&=' + rowTex(EX.dhOut[2], 4) +
        '+' + rowTex(EX.dhFut[2], 4) + '=' + rowTex(EX.dh[2], 4) + '.\\end{aligned}',
      d3: '\\begin{aligned}1-h_3^2&=' + rowTex(EX.tanhD[2], 4) + ',\\\\[4pt]\\delta_3&=dh_3\\odot\\left(1-h_3^2\\right)=' +
        rowTex(EX.delta[2], 4) + '.\\end{aligned}',
      t2: '\\begin{aligned}dz_2&=' + rowTex(EX.dz[1], 4) + ',\\\\dh_2&=' + rowTex(EX.dhOut[1], 4) + '+' +
        rowTex(EX.dhFut[1], 4) + '=' + rowTex(EX.dh[1], 4) + ',\\\\\\delta_2&=dh_2\\odot' + rowTex(EX.tanhD[1], 4) +
        '=' + rowTex(EX.delta[1], 4) + '.\\end{aligned}',
      t1: '\\begin{aligned}dz_1&=' + rowTex(EX.dz[0], 4) + ',\\\\dh_1&=' + rowTex(EX.dhOut[0], 4) + '+' +
        rowTex(EX.dhFut[0], 4) + '=' + rowTex(EX.dh[0], 4) + ',\\\\\\delta_1&=dh_1\\odot' + rowTex(EX.tanhD[0], 4) +
        '=' + rowTex(EX.delta[0], 4) + '.\\end{aligned}',
      why: '\\frac{\\partial\\mathcal{L}}{\\partial W_{hy}}=\\sum_{t=1}^{3}h_t^{\\top}dz_t=' + matTex(EX.dWhy, 4) + '.',
      whh: '\\begin{aligned}\\frac{\\partial\\mathcal{L}}{\\partial W_{hh}}&=' + matTex(EX.dWhh, 4) +
        ',\\qquad\\frac{\\partial\\mathcal{L}}{\\partial W_{xh}}=' + matTex(EX.dWxh, 4) +
        ',\\\\[4pt]\\frac{\\partial\\mathcal{L}}{\\partial b_h}&=' + rowTex(EX.dbh, 4) +
        ',\\qquad\\frac{\\partial\\mathcal{L}}{\\partial b_y}=' + rowTex(EX.dby, 4) + '.\\end{aligned}',
      check: '\\begin{aligned}\\left\\|\\frac{\\partial h_3}{\\partial h_2}\\right\\|&=' + fx(EX.n3, 3) +
        ',\\qquad\\left\\|\\frac{\\partial h_2}{\\partial h_1}\\right\\|=' + fx(EX.n2, 3) +
        ',\\\\[4pt]\\left\\|\\frac{\\partial h_3}{\\partial h_1}\\right\\|&=' + fx(EX.nProd, 3) +
        '\\;\\le\\;' + fx(EX.n3, 3) + '\\cdot' + fx(EX.n2, 3) + '.\\end{aligned}'
    };
    applyTex('data-bn-tex', table);
  }

  /* ---------------- интерактив: такт времени ---------------- */

  function initTimeStep() {
    var svg = document.getElementById('rnSeq');
    if (!svg) return;
    var rows = [1, 2, 3].map(function (index) { return svg.querySelector('[data-row="' + index + '"]'); });
    var buttons = Array.prototype.slice.call(document.querySelectorAll('[data-seq-step]'));
    var vecLabel = document.getElementById('rnSeqVec');
    var targetLabel = document.getElementById('rnSeqTarget');
    var current = 1;
    function update() {
      rows.forEach(function (row, index) { if (row) row.style.opacity = index + 1 === current ? '1' : '.16'; });
      buttons.forEach(function (button) {
        var on = Number(button.getAttribute('data-seq-step')) === current;
        button.classList.toggle('active', on);
        button.setAttribute('aria-pressed', on ? 'true' : 'false');
      });
      vecLabel.textContent = '(' + Xseq[current - 1].join(', ') + ')';
      targetLabel.textContent = vocab[targets[current - 1]];
    }
    buttons.forEach(function (button) {
      button.addEventListener('click', function () {
        current = Number(button.getAttribute('data-seq-step'));
        update();
      });
    });
    update();
  }

  /* ---------------- интерактив: tanh ---------------- */

  function initTanh() {
    var range = document.getElementById('rnTanhRange');
    if (!range) return;
    var curve = document.getElementById('rnTanhCurve');
    var deriv = document.getElementById('rnTanhDeriv');
    var guide = document.getElementById('rnTanhGuide');
    var dot = document.getElementById('rnTanhDot');
    var dotD = document.getElementById('rnTanhDotD');
    var aLabel = document.getElementById('rnTanhA');
    var hLabel = document.getElementById('rnTanhH');
    var dLabel = document.getElementById('rnTanhD');
    function sx(a) { return 70 + (a + 3) / 6 * 570; }
    function sy(v) { return 210 - v * 140; }
    var pathTanh = '', pathDeriv = '', i, a;
    for (i = 0; i <= 180; i += 1) {
      a = -3 + 6 * i / 180;
      pathTanh += (i ? ' L' : 'M') + sx(a).toFixed(2) + ' ' + sy(Math.tanh(a)).toFixed(2);
      pathDeriv += (i ? ' L' : 'M') + sx(a).toFixed(2) + ' ' + sy(1 - Math.tanh(a) * Math.tanh(a)).toFixed(2);
    }
    curve.setAttribute('d', pathTanh);
    deriv.setAttribute('d', pathDeriv);
    function update() {
      var value = Number(range.value);
      var h = Math.tanh(value);
      var d = 1 - h * h;
      var x = sx(value);
      dot.setAttribute('cx', x); dot.setAttribute('cy', sy(h));
      dotD.setAttribute('cx', x); dotD.setAttribute('cy', sy(d));
      guide.setAttribute('x1', x); guide.setAttribute('x2', x);
      guide.setAttribute('y1', sy(Math.min(0, h))); guide.setAttribute('y2', sy(d));
      aLabel.textContent = minus(value.toFixed(2));
      hLabel.textContent = minus(h.toFixed(4));
      dLabel.textContent = d.toFixed(4);
    }
    range.addEventListener('input', update);
    update();
  }

  /* ---------------- интерактив: число параметров ---------------- */

  function initParams() {
    var range = document.getElementById('rnParamsRange');
    if (!range) return;
    var E = 4, O = 4;
    var bars = {
      xh: [document.getElementById('rnBarXh'), document.getElementById('rnValXh')],
      hh: [document.getElementById('rnBarHh'), document.getElementById('rnValHh')],
      hy: [document.getElementById('rnBarHy'), document.getElementById('rnValHy')],
      b: [document.getElementById('rnBarB'), document.getElementById('rnValB')]
    };
    function setBar(pair, value, max) {
      var width = Math.max(8, value / max * 400);
      pair[0].setAttribute('width', width.toFixed(1));
      pair[1].setAttribute('x', (210 + width + 12).toFixed(1));
      pair[1].textContent = value;
    }
    function update() {
      var H = Number(range.value);
      var pXh = E * H, pHh = H * H, pHy = H * O, pB = H + O;
      var total = pXh + pHh + pHy + pB;
      var max = Math.max(pXh, pHh, pHy, pB);
      setBar(bars.xh, pXh, max);
      setBar(bars.hh, pHh, max);
      setBar(bars.hy, pHy, max);
      setBar(bars.b, pB, max);
      document.getElementById('rnParamsH').textContent = H;
      document.getElementById('rnParamsTotal').textContent = total;
      document.getElementById('rnParamsShare').textContent = Math.round(pHh / total * 100) + '%';
    }
    range.addEventListener('input', update);
    update();
  }

  /* ---------------- интерактив: кросс-энтропия шага ---------------- */

  function initCrossEntropy() {
    var range = document.getElementById('rnCERange');
    if (!range) return;
    var curve = document.getElementById('rnCECurve');
    var guide = document.getElementById('rnCEGuide');
    var dot = document.getElementById('rnCEDot');
    var pLabel = document.getElementById('rnCEP');
    var stepLabel = document.getElementById('rnCEStep');
    var totalLabel = document.getElementById('rnCETotal');
    function sx(p) { return 75 + p * 560; }
    function sy(loss) { return 360 - Math.min(loss, 4) / 4 * 300; }
    var path = '', i, p;
    for (i = 0; i <= 200; i += 1) {
      p = 0.018 + (1 - 0.018) * i / 200;
      path += (i ? ' L' : 'M') + sx(p).toFixed(2) + ' ' + sy(-Math.log(p)).toFixed(2);
    }
    curve.setAttribute('d', path);
    function update() {
      var value = Number(range.value);
      var loss = -Math.log(value);
      var x = sx(value), y = sy(loss);
      dot.setAttribute('cx', x); dot.setAttribute('cy', y);
      guide.setAttribute('x1', x); guide.setAttribute('x2', x); guide.setAttribute('y2', y);
      pLabel.textContent = value.toFixed(3);
      stepLabel.textContent = loss.toFixed(3);
      totalLabel.textContent = ((loss + EX.Ls[1] + EX.Ls[2]) / 3).toFixed(3);
    }
    range.addEventListener('input', update);
    update();
  }

  /* ---------------- интерактив: затухание и взрыв ---------------- */

  function initDecay() {
    var range = document.getElementById('rnDecayRange');
    if (!range) return;
    var curve = document.getElementById('rnDecayCurve');
    var dot = document.getElementById('rnDecayDot');
    var gLabel = document.getElementById('rnDecayG');
    var mLabel = document.getElementById('rnDecayM');
    var kLabel = document.getElementById('rnDecayK');
    function sx(k) { return 80 + (k - 1) / 19 * 568; }
    function sy(m) {
      var lg = Math.log(m) / Math.LN10;
      if (lg > 3) lg = 3;
      if (lg < -12) lg = -12;
      return 350 - (lg + 12) / 15 * 290;
    }
    function update() {
      var gamma = Number(range.value);
      var path = '', k, m;
      for (k = 1; k <= 20; k += 1) {
        m = Math.pow(gamma, k);
        path += (k === 1 ? 'M' : ' L') + sx(k).toFixed(2) + ' ' + sy(m).toFixed(2);
      }
      curve.setAttribute('d', path);
      var last = Math.pow(gamma, 20);
      dot.setAttribute('cx', sx(20)); dot.setAttribute('cy', sy(last));
      gLabel.textContent = gamma.toFixed(2);
      mLabel.textContent = powerFmt(last);
      if (gamma < 1) {
        kLabel.textContent = Math.ceil(-6 / (Math.log(gamma) / Math.LN10));
      } else if (gamma > 1) {
        kLabel.textContent = 'никогда';
      } else {
        kLabel.textContent = 'никогда';
      }
    }
    range.addEventListener('input', update);
    update();
  }

  function boot() {
    initForwardNumeric();
    initBpttNumeric();
    initStages();
    initTimeStep();
    initTanh();
    initParams();
    initCrossEntropy();
    initDecay();
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', boot);
  else boot();
})();
</script>


<script>
(function () {
  'use strict';

  function initLegacyPdfStage(id) {
    var stage = document.getElementById(id);
    if (!stage || stage.dataset.legacyReady === '1') return;
    var steps = Array.prototype.slice.call(stage.querySelectorAll('.step-panel'));
    var prev = stage.querySelector('[data-prev]');
    var next = stage.querySelector('[data-next]');
    var counter = stage.querySelector('.stage-counter');
    var progress = stage.querySelector('.stage-progress');
    var groups = Array.prototype.slice.call(stage.querySelectorAll('svg [data-key]'));
    if (!steps.length || !prev || !next || !counter || !progress) return;

    var ticks = steps.map(function () {
      var tick = document.createElement('i');
      progress.appendChild(tick);
      return tick;
    });
    var cur = 0;

    function render() {
      steps.forEach(function (panel, index) {
        panel.classList.toggle('active', index === cur);
      });
      var visible = (steps[cur].getAttribute('data-show') || '').split(/\s+/).filter(Boolean);
      groups.forEach(function (group) {
        group.setAttribute('opacity', visible.indexOf(group.getAttribute('data-key')) !== -1 ? '1' : '0');
      });
      ticks.forEach(function (tick, index) {
        tick.classList.toggle('done', index <= cur);
      });
      counter.textContent = (cur + 1) + ' из ' + steps.length;
      prev.disabled = cur === 0;
      next.textContent = cur === steps.length - 1 ? 'Сначала ↺' : 'Далее →';
    }

    prev.addEventListener('click', function () {
      if (cur > 0) { cur -= 1; render(); }
    });
    next.addEventListener('click', function () {
      cur = cur === steps.length - 1 ? 0 : cur + 1;
      render();
    });
    stage.addEventListener('keydown', function (event) {
      if (event.key === 'ArrowRight') {
        event.preventDefault();
        cur = cur === steps.length - 1 ? 0 : cur + 1;
        render();
      }
      if (event.key === 'ArrowLeft') {
        event.preventDefault();
        if (cur > 0) { cur -= 1; render(); }
      }
    });

    stage.dataset.legacyReady = '1';
    render();
  }

  initLegacyPdfStage('stage-pdf');
  initLegacyPdfStage('stage-bptt');
})();
</script>
