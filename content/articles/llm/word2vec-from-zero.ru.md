<style>
.prose .notation-ledger{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin:20px 0 24px;max-width:930px}
.prose .worked-grid, .prose .notation-ledger{grid-template-columns:1fr}
.prose .notation-card{background:#fff;border:1px solid #E4E1D7;border-radius:12px;padding:15px 16px}
.prose .notation-card strong{display:block;margin-bottom:7px}
.prose .notation-card p{font-size:14.5px;color:var(--muted);margin:7px 0 0;line-height:1.5}
.prose .notation-card .eq{font-size:14px}
.prose .matrix-wrap{overflow-x:auto;margin:22px 0;max-width:930px}
.prose .matrix-wrap .shape-table{margin:0;min-width:640px}
.prose .matrix-table th, .prose .matrix-table td{padding:5px 7px;font-size:13px;text-align:right;font-family:"Courier New",Courier,monospace}
.prose .matrix-table thead th{background:#F4F8FD;color:#244f81;text-align:right}
.prose .matrix-table tbody th{text-align:left;background:#FAFAF7;color:#111;font-weight:700}
.prose .eq{font-family:"Courier New",Courier,monospace;font-size:15px;line-height:1.75;overflow-x:auto;white-space:normal}
.prose .eq strong{font-family:Helvetica,Arial,sans-serif}
.prose .notation-card p{color:#5E5850}
@media (max-width:760px){.prose .notation-ledger{grid-template-columns:1fr}}
.prose .stage-context{font-size:14px;color:#5E5850}
.prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
.prose .tbl-scroll, .prose .matrix-wrap, .prose .eq { overflow-x: auto; width: 0; min-width: 100%; margin: 18px 0; } .prose .tbl-scroll > table { margin: 0; }
.prose .step-panel { min-width: 0; } .prose .step-panel .math-display, .prose .step-panel .slide-points, .prose .step-panel .worked-example { max-width: 100%; overflow-x: auto; }
.stage-figure table.cm { border-collapse: separate; border-spacing: 0; font-family: Helvetica, Arial, sans-serif; box-shadow: 0 1px 0 rgba(0,0,0,.03); }
  .stage-figure table.cm th, .stage-figure table.cm td { border-left: none !important; border-top: none !important; border-bottom: none !important; border-right: none !important; padding: 3px 9px !important; }
  .stage-figure table.cm tr:first-child th { background: #EAF2FB; color: #244F81; font-weight: 700; border-bottom: 1.5px solid #3576C0 !important; }
  .stage-figure table.cm tr th:first-child { background: #F6F4EE; font-weight: 700; }
  .stage-figure table.cm tr:nth-child(even) td { background: #FBFAF6; }
  .stage-figure table.cm td { border-bottom: 1px solid #EFECE4 !important; }
  .stage-figure table.cm tr.hr th, .stage-figure table.cm tr.hr td { background: #FBE9E8 !important; }
  .stage-figure .sl.blk { background: #F7F5FF; box-shadow: 0 2px 10px rgba(43,47,158,.12); }
  .stage-figure .sl .blk-t { background: #E6E6F7; }
  .stage-figure .sl mark.g { background: #D9F0C2; border-radius: 4px; }
  .stage-figure .sl mark.r { background: #FBD9D7; border-radius: 4px; }
  .stage-figure .sl { font-family: Helvetica, Arial, sans-serif; color: #111; font-size: 16.5px; line-height: 1.32; }
  .stage-figure .sl p { margin: 0 0 8px; }
  .stage-figure .sl ul { margin: 0 0 6px; padding-left: 24px; list-style: none; }
  .stage-figure .sl li { position: relative; margin: 0 0 8px; font-size: 16.5px; }
  .stage-figure .sl li::before { content: ""; position: absolute; left: -19px; top: .42em; width: 9px; height: 9px; border-radius: 50%;
      background: radial-gradient(circle at 35% 35%, #A7ACEF, #2A2F9A 70%); }
  .stage-figure .sl .math-display { margin: 4px 0 10px; font-size: 15.5px; overflow: visible; }
  .stage-figure .sl .math-display .katex { font-size: 1.05em; }
  .stage-figure .sl .math-display .katex-display { margin: 0; }
  .stage-figure .sl .left .katex-display { text-align: left; padding-left: 18px; }
  .stage-figure .sl .left .katex-display > .katex { text-align: left; }
  .stage-figure .sl .math-inline .katex { font-size: 1em; }
  .stage-figure .sl .h { font-weight: 700; font-size: 18px; margin: 0 0 6px; }
  .stage-figure .sl .ttl { font-weight: 700; font-size: 18px; text-align: center; margin: 0 0 8px; }
  .stage-figure .sl .small, .stage-figure .sl .small li { font-size: 14px; }
  .stage-figure .sl .cap { text-align: center; font-size: 15px; margin-top: 10px; }
  .stage-figure .sl.blk { background: #EBEBF7; border-radius: 8px; box-shadow: 3px 4px 6px rgba(0,0,0,.28); padding: 12px 18px 8px; margin: 6px 10px 12px 4px; }
  .stage-figure .sl .blk-t { background: #D6D6F0; color: #2B2F9E; margin: -12px -18px 10px; padding: 7px 18px; border-radius: 8px 8px 0 0; }
  .stage-figure .sl .red, .stage-figure .sl .red .katex { color: #F01010; }
  .stage-figure .sl mark.g { background: #22EE22; padding: 1px 4px; }
  .stage-figure .sl mark.r { background: #FF7A7A; padding: 1px 4px; }
  .stage-figure .sl .story { font-style: italic; font-size: 15px; line-height: 1.45; text-align: justify; }
  .stage-figure table.cm { border-collapse: collapse; margin: 0 auto; font-family: Helvetica, Arial, sans-serif; }
  .stage-figure table.cm th, .stage-figure table.cm td { padding: 1px 7px; text-align: center; border-left: 1px solid #111; line-height: 1.15; }
  .stage-figure table.cm tr:first-child th { border-top: 1px solid #111; border-bottom: 1px solid #111; }
  .stage-figure table.cm tr:last-child th, .stage-figure table.cm tr:last-child td { border-bottom: 1px solid #111; }
  .stage-figure table.cm td:last-child, .stage-figure table.cm th:last-child { border-right: 1px solid #111; }
  .stage-figure table.cm tr.hr th, .stage-figure table.cm tr.hr td { background: #FF8080; }
  .stage-figure table.cases td { padding: 2px 8px; vertical-align: middle; }
  .stage-figure .svg-math { color: #111; }
  .step-panel h4 .katex { font-size: 1em; }
  .stage-figure .katex svg { width: 100%; height: inherit; min-width: 0; display: block; overflow: visible; }

</style>

<style>
  .prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .prose .sv-wide-tab th, .prose .sv-wide-tab td { padding: 6px 5px; font-size: 14px; text-align: center; white-space: nowrap; }
  .prose .sv-wide-tab td:first-child, .prose .sv-wide-tab th:first-child { text-align: left; }
  .prose .dt-table { overflow-x: auto; width: 0; min-width: 100%; margin: 1.5em 0; }
  .prose .dt-table table { margin: 0; }
  .prose .math-display { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .worked-example, .prose .stage, .prose .sv-live { min-width: 0; max-width: 100%; box-sizing: border-box; }
  .prose .sv-live { border: 1px solid #E0DDD3; border-radius: 16px; padding: 20px 22px; margin: 26px 0; background: #FFFFFF; }
  .prose .sv-live-head strong { font-size: 17px; }
  .prose .sv-live-head p { margin: 6px 0 0; font-size: 14px; color: #5E5850; }
  .prose .sv-live-grid { display: grid; grid-template-columns: minmax(0, 1.7fr) minmax(220px, 1fr); gap: 22px; margin-top: 16px; align-items: start; }
  .prose .sv-live-figure svg { width: 100%; display: block; }
  .prose .sv-controls { display: flex; flex-direction: column; gap: 13px; }
  .prose .sv-control label { display: flex; justify-content: space-between; font-size: 13px; color: #5E5850; margin-bottom: 5px; }
  .prose .sv-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: #111111; }
  .prose .sv-control input[type=range] { width: 100%; accent-color: #3576C0; }
  .prose .sv-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; }
  .prose .sv-metric { border: 1px solid #E0DDD3; border-radius: 10px; padding: 7px 10px; }
  .prose .sv-metric span { display: block; font-size: 12px; color: #5E5850; }
  .prose .sv-metric strong { font-size: 16px; font-variant-numeric: tabular-nums; }
  .prose .sv-btns { display: flex; flex-wrap: wrap; gap: 8px; }
  .prose .sv-btns button { font: inherit; font-size: 13px; padding: 6px 10px; border-radius: 8px; border: 1px solid #D8D4C8; background: #FFFFFF; cursor: pointer; }
  .prose .sv-btns button:hover { border-color: #3576C0; }
  .prose .sv-note { font-size: 13px; color: #5E5850; margin: 0; line-height: 1.5; }
  .prose .sv-stack { grid-template-columns: 1fr; }
  .prose .sv-stack .sv-controls { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px 20px; }
  .prose .sv-stack .sv-metrics { grid-column: 1 / -1; grid-template-columns: repeat(6, minmax(0, 1fr)); }
  .prose .sv-stack .sv-btns, .prose .sv-stack .sv-note { grid-column: 1 / -1; }
  @media (max-width: 820px) { .prose .sv-live-grid { grid-template-columns: 1fr; }
    .prose .sv-stack .sv-controls { grid-template-columns: 1fr; } .prose .sv-stack .sv-metrics { grid-template-columns: 1fr 1fr; } }
  .prose .worked-trace-math { overflow-x: auto; overflow-y: hidden; }
  .prose .stage-figure .svg-math.sm-wrap { white-space: normal; line-height: 1.3; }
  .prose .dt-table { position: relative; }
  .prose .math-display { position: relative; }
  .prose .sv-btns button.is-on { border-color: #3576C0; background: rgba(53, 118, 192, .12); font-weight: 700; }
  .prose .tv-words { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 12px; }
  .prose .tv-words button { font: 13px/1.2 Menlo, Consolas, monospace; padding: 4px 8px; border-radius: 6px; border: 1px solid #D8D4C8; background: #FFFFFF; color: #111111; cursor: pointer; }
  .prose .tv-words button.is-on { border-color: #8F7406; background: #F3E8B8; font-weight: 700; }
  .prose .tv-rows { display: grid; gap: 3px; margin-top: 12px; }
  .prose .tv-row { display: grid; grid-template-columns: 128px minmax(0, 1fr) 52px; gap: 8px; align-items: center; font-size: 13px; }
  .prose .tv-row span:first-child { color: #5E5850; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .prose .tv-row b { font-weight: 400; text-align: right; font-variant-numeric: tabular-nums; }
  .prose .tv-row.ok span:first-child { color: #5F9420; font-weight: 700; }
  .prose .tv-bar { height: 16px; border-radius: 4px; background: #F1EEE7; position: relative; overflow: hidden; }
  .prose .tv-bar i { position: absolute; left: 0; top: 0; bottom: 0; background: #3576C0; border-radius: 4px; }
  .prose .tv-row.ok .tv-bar i { background: #73B222; }
  .prose .tv-two { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 18px; margin-top: 10px; }
  @media (max-width: 640px) { .prose .tv-two { grid-template-columns: 1fr; } .prose .tv-row { grid-template-columns: 104px minmax(0, 1fr) 48px; } }
  .prose .tv-two h5 { margin: 0 0 4px; font-size: 13.5px; }
  .prose .tv-sel { width: 100%; max-width: 100%; font-size: 14px; padding: 6px 8px; border-radius: 6px; border: 1px solid #D8D4C8; margin-top: 12px; background: #FFFFFF; color: #111111; }
</style>

<p class="lead">
  Счётные методы получают вектор слова, подсчитывая соседей и сжимая таблицу.
  word2vec не считает ничего: он объявляет вектор обучаемым параметром маленькой
  сети, заставляет её угадывать соседей по тексту и забирает параметры себе.
  Все привычные свойства эмбеддингов — близость синонимов, аналогия
  «король − мужчина + женщина» — оказываются побочным эффектом этой подгонки.
</p>

<p>
  Это продолжение <a href="article.html?slug=word-vectors-count-based">статьи про счётные векторы слов</a>: там вектор строился из матрицы «слово × контекст», PPMI и усечённого SVD. Здесь вторая половина сюжета, предсказательные модели: skip-gram и CBOW насквозь с настоящими числами, функция потерь, градиент, negative sampling, геометрия аналогий, GloVe и то, как обучение возвращается к той же матрице PMI. В конце шаг к векторам целых текстов: контекстные модели и эмбеддеры, с которых начинается векторный поиск. Код в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">ноутбуке для Colab</a>.
</p>

<div aria-label="Цветовые обозначения статьи" class="semantic-key">
<span><i style="background:#3576C0"></i>данные и структура</span>
<span><i style="background:#C29E08"></i>операция и параметр</span>
<span><i style="background:#73B222"></i>результат</span>
<span><i style="background:#C30B0A"></i>ошибка и градиент</span>
</div>

<div class="callout-blue">
<strong>Как работать с интерактивами:</strong> нажимайте «Далее» и смотрите не
  на всю схему сразу, а только на яркую часть. Положение объектов остаётся
  постоянным, поэтому меняется именно смысл шага, а не карта перед глазами.
  Клавиши со стрелками работают, когда сцена в фокусе.
</div>

## Часть 1. Разметка, которой никто не размечал

<p>
  Счётный подход и предсказательный решают одну задачу и опираются на одну и ту же
  дистрибутивную гипотезу: слово характеризуется тем, среди каких слов оно
  встречается. Разница в том, что делают дальше. Счётный метод строит таблицу
  совстречаемости, взвешивает её и сжимает разложением. word2vec эту таблицу
  никогда не строит. Он превращает текст в поток крошечных задач вида «вот
  центральное слово — угадай соседа» и обучает на них модель, у которой векторы
  слов и есть веса.
</p>

<p>
  Первое, что нужно увидеть: <strong>обучающие примеры берутся из самого текста</strong>.
  По корпусу едет окно ширины <code>m</code>; слово в середине окна называется
  <strong>центральным</strong>, остальные — <strong>контекстом</strong>. Каждое
  положение окна даёт готовые пары «вход → цель». Никакой ручной разметки не
  нужно, поэтому корпус может быть каким угодно большим — это и есть главный
  практический козырь метода.
</p>

<p>
  Возьмём одну фразу и будем таскать её через всю статью:
  <em>the man who passes the sentence should swing the sword</em>. Десять токенов,
  восемь разных слов, окно <code>m = 1</code>.
</p>

<p>Посмотрим пошагово, как из неё получается набор данных.</p>

<div class="stage" id="stageWn" tabindex="0">
<div class="stage-figure">
<svg aria-label="Скользящее окно превращает текст в пары центр-контекст" id="wn" role="img" viewbox="0 0 960 620">
<style>
    #wn { font-family: Helvetica, Arial, sans-serif; }
    #wn .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #wn .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #wn .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #wn .tok { font-size: 15px; fill: #111111; text-anchor: middle; }
    #wn .lbl { font-size: 16px; fill: #111111; }
    #wn .cap { font-size: 13px; fill: #5E5850; }
    #wn .cape{ font-size: 13px; fill: #5E5850; text-anchor: end; }
    #wn .capm{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #wn .pair{ font-size: 15px; fill: #111111; text-anchor: middle; }
    #wn .row { font-size: 14px; fill: #111111; }
    #wn .win { fill: none; stroke: #3576C0; stroke-width: 2; stroke-dasharray: 6 4; }
    #wn .win2{ fill: none; stroke: #5E5850; stroke-width: 1.6; stroke-dasharray: 3 4; }
    #wn .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="sent">
<text class="cap" x="30" y="26">корпус — 10 токенов, читаем слева направо</text>
<rect class="bx" height="42" rx="7" width="82" x="30" y="48"></rect><text class="tok" x="71" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="120" y="48"></rect><text class="tok" x="161" y="75">man</text>
<rect class="bx" height="42" rx="7" width="82" x="210" y="48"></rect><text class="tok" x="251" y="75">who</text>
<rect class="bx" height="42" rx="7" width="82" x="300" y="48"></rect><text class="tok" x="341" y="75">passes</text>
<rect class="bx" height="42" rx="7" width="82" x="390" y="48"></rect><text class="tok" x="431" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="480" y="48"></rect><text class="tok" x="521" y="75">sentence</text>
<rect class="bx" height="42" rx="7" width="82" x="570" y="48"></rect><text class="tok" x="611" y="75">should</text>
<rect class="bx" height="42" rx="7" width="82" x="660" y="48"></rect><text class="tok" x="701" y="75">swing</text>
<rect class="bx" height="42" rx="7" width="82" x="750" y="48"></rect><text class="tok" x="791" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="840" y="48"></rect><text class="tok" x="881" y="75">sword</text>
</g>
<g data-key="win">
<rect class="win" height="58" rx="9" width="274" x="204" y="40"></rect>
<text class="cape" text-anchor="end" x="922" y="26">окно m = 1</text>
</g>
<g data-key="roles">
<rect fill="none" height="48" rx="9" stroke="#73B222" stroke-width="2.6" width="88" x="297" y="45"></rect>
<text class="capm" x="251" y="116">контекст</text>
<text class="capm" x="341" y="116">центр</text>
<text class="capm" x="431" y="116">контекст</text>
</g>
<g data-key="slide">
<rect class="win2" height="58" rx="9" width="274" x="384" y="40"></rect>
<text class="capm" x="521" y="140">следующее положение окна: центр «sentence»</text>
</g>
<g data-key="pairs">
<text class="cap" x="30" y="176">одно положение окна превращается в обучающие примеры</text>
<rect class="by" height="34" rx="7" width="250" x="30" y="188"></rect>
<text class="pair" x="155" y="210">passes  →  who</text>
<rect class="by" height="34" rx="7" width="250" x="30" y="230"></rect>
<text class="pair" x="155" y="252">passes  →  the</text>
<text class="cap" x="320" y="206">контекстных слов два — значит, и пар две:</text>
<text class="cap" x="320" y="228">центр повторяется, цель меняется</text>
</g>
<g data-key="vocab">
<text class="lbl" x="30" y="300">словарь V = 8:  man · passes · sentence · should · swing · sword · the · who</text>
<text class="cap" x="30" y="324">слово «the» встречается 3 раза, остальные — по одному</text>
</g>
<g data-key="table">
<text class="cap" x="30" y="360">окно проезжает все десять позиций и оставляет за собой 18 пар</text>
<text class="row" x="40" y="392">1.  the → man</text>
<text class="row" x="40" y="420">2.  man → the</text>
<text class="row" x="40" y="448">3.  man → who</text>
<text class="row" x="40" y="476">4.  who → man</text>
<text class="row" x="40" y="504">5.  who → passes</text>
<text class="row" x="40" y="532">6.  passes → who</text>
<text class="row" x="350" y="392">7.  passes → the</text>
<text class="row" x="350" y="420">8.  the → passes</text>
<text class="row" x="350" y="448">9.  the → sentence</text>
<text class="row" x="350" y="476">10. sentence → the</text>
<text class="row" x="350" y="504">11. sentence → should</text>
<text class="row" x="350" y="532">12. should → sentence</text>
<text class="row" x="660" y="392">13. should → swing</text>
<text class="row" x="660" y="420">14. swing → should</text>
<text class="row" x="660" y="448">15. swing → the</text>
<text class="row" x="660" y="476">16. the → swing</text>
<text class="row" x="660" y="504">17. the → sword</text>
<text class="row" x="660" y="532">18. sword → the</text>
</g>
<g data-key="count">
<rect class="bg" height="52" rx="9" width="890" x="30" y="552"></rect>
<text class="lbl" x="46" y="574">18 обучающих пар · 8 слов в словаре · 0 примеров, размеченных человеком</text>
<text class="cap" x="46" y="594">метки дал сам порядок слов, поэтому корпус может быть какого угодно размера</text>
</g>
<text class="legend" x="30" y="616">синий — данные · жёлтый — обучающая пара · зелёный — центр окна и итог</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="sent" data-on="sent">
<div class="step-kicker">Шаг 1 · данные</div>
<h4>Весь корпус — одна фраза</h4>
<p>Десять токенов подряд. Больше у модели ничего нет: ни словарных
      определений, ни частей речи, ни разметки. Только порядок слов.</p>
</div>
<div class="step-panel" data-focus="win" data-on="sent win">
<div class="step-kicker">Шаг 2 · окно</div>
<h4>Окно ширины m = 1 встаёт на четвёртое слово</h4>
<p>Окно захватывает три токена: <code>who passes the</code>. Ширина —
      гиперпараметр. Маленькое окно ловит синтаксическую близость, большое —
      тематическую.</p>
</div>
<div class="step-panel" data-focus="roles" data-on="sent win roles">
<div class="step-kicker">Шаг 3 · роли</div>
<h4>Одно слово — центр, остальные — контекст</h4>
<p>Роли назначены положением, а не смыслом. На следующем шаге окна
      центром станет «the», а «passes» перейдёт в контекст: каждое слово
      побывает и тем, и другим.</p>
</div>
<div class="step-panel" data-focus="pairs" data-on="sent win roles pairs">
<div class="step-kicker">Шаг 4 · пары</div>
<h4>Положение окна превращается в обучающие примеры</h4>
<p>Контекстных слов два, значит и пар две. Skip-gram будет читать эту
      запись как «вход passes, цель who» и «вход passes, цель the».</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · пара, которую мы будем считать до конца статьи</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Центр</span>
<div class="math-display worked-math" data-tex="w_t = \text{passes}"></div>
</div>
<div class="worked-cell worked-result">
<span>Контекст</span>
<div class="math-display worked-math" data-tex="\{\text{who},\ \text{the}\}"></div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> именно эта
        пара пройдёт через прямой проход, функцию потерь, градиент и шаг
        обновления в частях 2–4.</p>
</div>
</div>
<div class="step-panel" data-focus="slide" data-on="sent win roles pairs slide">
<div class="step-kicker">Шаг 5 · движение</div>
<h4>Окно сдвигается на один токен</h4>
<p>Новый центр — «sentence», новый контекст — «the» и «should». У краёв
      корпуса окно обрезается, поэтому первое и последнее слово дают по одной
      паре, а не по две.</p>
</div>
<div class="step-panel" data-focus="table" data-on="sent slide vocab table">
<div class="step-kicker">Шаг 6 · весь набор</div>
<h4>Десять позиций окна дают 18 пар</h4>
<p>Это полный обучающий набор. Обратите внимание на асимметрию: слово
      «the» стоит слева в пяти парах, потому что встречается трижды. Частотные
      слова автоматически получают больше обновлений — к этому мы вернёмся в
      части 8.</p>
</div>
<div class="step-panel" data-focus="count" data-on="sent vocab table count">
<div class="step-kicker">Шаг 7 · вывод</div>
<h4>Разметка бесплатна, потому что она уже в тексте</h4>
<p>Метод, которому не нужен размеченный корпус, называют
      самообучением с учителем: учитель есть, но роль правильного ответа
      играет соседнее слово. Отсюда и масштаб — обучать можно на всём, что
      удалось скачать.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<p>
  Одно положение окна разобрано. Теперь важно увидеть само движение: окно не
  выбирает «интересные» места, оно просто едет по строке и на каждом шаге
  назначает роли заново. Слово, которое только что было центром, на следующем
  шаге становится контекстом — и наоборот.
</p>

<div class="stage" id="stageSw" tabindex="0">
<div class="stage-figure">
<svg aria-label="Окно едет по тексту: на каждом положении центр и контекст меняются местами" id="sw" role="img" viewbox="0 0 960 400">
<style>
    #sw { font-family: Helvetica, Arial, sans-serif; }
    #sw .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sw .bz  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sw .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #sw .tok { font-size: 15px; fill: #111111; text-anchor: middle; }
    #sw .cap { font-size: 13px; fill: #5E5850; }
    #sw .capm{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #sw .cape{ font-size: 13px; fill: #5E5850; text-anchor: end; }
    #sw .grnm{ font-size: 13px; fill: #5E8F1A; text-anchor: middle; }
    #sw .lbl { font-size: 15px; fill: #111111; }
    #sw .win { fill: none; stroke: #3576C0; stroke-width: 2; stroke-dasharray: 6 4; }
    #sw .ctr { fill: none; stroke: #73B222; stroke-width: 2.6; }
    #sw .arc { fill: none; stroke: #5E5850; stroke-width: 1.3; }
    #sw .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="sw-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="sent">
<text class="cap" x="30" y="128">окно шириной m = 1 едет по тексту слева направо; на каждом положении центр меняется</text>
<rect class="bx" height="42" rx="7" width="82" x="30" y="48"></rect>
<text class="tok" x="71" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="120" y="48"></rect>
<text class="tok" x="161" y="75">man</text>
<rect class="bx" height="42" rx="7" width="82" x="210" y="48"></rect>
<text class="tok" x="251" y="75">who</text>
<rect class="bx" height="42" rx="7" width="82" x="300" y="48"></rect>
<text class="tok" x="341" y="75">passes</text>
<rect class="bx" height="42" rx="7" width="82" x="390" y="48"></rect>
<text class="tok" x="431" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="480" y="48"></rect>
<text class="tok" x="521" y="75">sentence</text>
<rect class="bx" height="42" rx="7" width="82" x="570" y="48"></rect>
<text class="tok" x="611" y="75">should</text>
<rect class="bx" height="42" rx="7" width="82" x="660" y="48"></rect>
<text class="tok" x="701" y="75">swing</text>
<rect class="bx" height="42" rx="7" width="82" x="750" y="48"></rect>
<text class="tok" x="791" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="840" y="48"></rect>
<text class="tok" x="881" y="75">sword</text>
</g>
<g data-key="p0" data-only="1">
<rect class="win" height="58" rx="9" width="184" x="24" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="27" y="45"></rect>
<text class="grnm" x="71" y="112">центр</text>
<text class="capm" x="161" y="112">контекст</text>
<path class="arc" d="M 71 44 Q 116 12 161 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 1 из 10 · центр «the»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">the  →  man</text>
<text class="cap" x="320" y="216">пар накоплено: 1</text>
</g>
<g data-key="p1" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="24" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="117" y="45"></rect>
<text class="grnm" x="161" y="112">центр</text>
<text class="capm" x="71" y="112">контекст</text>
<path class="arc" d="M 161 44 Q 116 12 71 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="251" y="112">контекст</text>
<path class="arc" d="M 161 44 Q 206 12 251 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 2 из 10 · центр «man»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">man  →  the</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">man  →  who</text>
<text class="cap" x="320" y="216">пар накоплено: 3</text>
</g>
<g data-key="p2" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="114" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="207" y="45"></rect>
<text class="grnm" x="251" y="112">центр</text>
<text class="capm" x="161" y="112">контекст</text>
<path class="arc" d="M 251 44 Q 206 12 161 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="341" y="112">контекст</text>
<path class="arc" d="M 251 44 Q 296 12 341 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 3 из 10 · центр «who»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">who  →  man</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">who  →  passes</text>
<text class="cap" x="320" y="216">пар накоплено: 5</text>
</g>
<g data-key="p3" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="204" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="297" y="45"></rect>
<text class="grnm" x="341" y="112">центр</text>
<text class="capm" x="251" y="112">контекст</text>
<path class="arc" d="M 341 44 Q 296 12 251 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="431" y="112">контекст</text>
<path class="arc" d="M 341 44 Q 386 12 431 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 4 из 10 · центр «passes»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">passes  →  who</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">passes  →  the</text>
<text class="cap" x="320" y="216">пар накоплено: 7</text>
</g>
<g data-key="p4" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="294" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="387" y="45"></rect>
<text class="grnm" x="431" y="112">центр</text>
<text class="capm" x="341" y="112">контекст</text>
<path class="arc" d="M 431 44 Q 386 12 341 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="521" y="112">контекст</text>
<path class="arc" d="M 431 44 Q 476 12 521 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 5 из 10 · центр «the»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">the  →  passes</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">the  →  sentence</text>
<text class="cap" x="320" y="216">пар накоплено: 9</text>
</g>
<g data-key="p5" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="384" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="477" y="45"></rect>
<text class="grnm" x="521" y="112">центр</text>
<text class="capm" x="431" y="112">контекст</text>
<path class="arc" d="M 521 44 Q 476 12 431 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="611" y="112">контекст</text>
<path class="arc" d="M 521 44 Q 566 12 611 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 6 из 10 · центр «sentence»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">sentence  →  the</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">sentence  →  should</text>
<text class="cap" x="320" y="216">пар накоплено: 11</text>
</g>
<g data-key="p6" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="474" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="567" y="45"></rect>
<text class="grnm" x="611" y="112">центр</text>
<text class="capm" x="521" y="112">контекст</text>
<path class="arc" d="M 611 44 Q 566 12 521 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="701" y="112">контекст</text>
<path class="arc" d="M 611 44 Q 656 12 701 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">положение 7 из 10 · центр «should»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">should  →  sentence</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">should  →  swing</text>
<text class="cap" x="320" y="216">пар накоплено: 13</text>
</g>
<g data-key="edge" data-only="1">
<text class="cap" x="320" y="240">у самого края окно обрезано, поэтому пара только одна</text>
</g>
<g data-key="total">
<text class="cap" x="30" y="180">оставшиеся три положения — «swing», «the», «sword» — дают ещё 5 пар</text>
<rect class="bg" height="76" rx="9" width="890" x="30" y="196"></rect>
<text class="lbl" x="46" y="224">всего 18 обучающих пар из десяти токенов</text>
<text class="cap" x="46" y="250">каждое слово успело побывать и центром, и контекстом; «the» — пять раз центром, потому что встречается трижды</text>
</g>
<text class="legend" x="30" y="384">синий — окно и токены · зелёный — центр текущего положения · жёлтый — пары, которые оставило это положение</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="p0" data-on="sent p0 edge">
<div class="step-kicker">Шаг 1 · положение 1</div>
<h4>окно упирается в начало строки</h4>
<p>Центром становится первое слово. Слева от него ничего нет, поэтому окно обрезано и контекст всего один — «man». Первая пара готова.</p>
</div>
<div class="step-panel" data-focus="p1" data-on="sent p1">
<div class="step-kicker">Шаг 2 · положение 2</div>
<h4>окно сдвинулось на один токен</h4>
<p>Теперь центр — «man», а «the», который только что был центром, перешёл в контекст. Роли назначает положение окна, и они меняются на каждом шаге.</p>
</div>
<div class="step-panel" data-focus="p2" data-on="sent p2">
<div class="step-kicker">Шаг 3 · положение 3</div>
<h4>полное окно даёт две пары</h4>
<p>У «who» есть сосед слева и сосед справа. Дальше так будет у всех слов, кроме двух крайних.</p>
</div>
<div class="step-panel" data-focus="p3" data-on="sent p3">
<div class="step-kicker">Шаг 4 · положение 4</div>
<h4>то самое положение, которое мы считаем в статье</h4>
<p>Центр «passes», контекст «who» и «the». Именно эта пара пройдёт через прямой проход, потерю и градиент в частях 2–4.</p>
</div>
<div class="step-panel" data-focus="p4" data-on="sent p4">
<div class="step-kicker">Шаг 5 · положение 5</div>
<h4>частотное слово попадает в центр снова</h4>
<p>«the» встречается в корпусе трижды, поэтому и центром оно станет трижды. Из-за этого его вектор получит втрое больше обновлений, чем вектор «sword».</p>
</div>
<div class="step-panel" data-focus="p5" data-on="sent p5">
<div class="step-kicker">Шаг 6 · положение 6</div>
<h4>контекст у «sentence»</h4>
<p>Слева «the», справа «should». Обратите внимание: пара «sentence → the» появляется наряду с уже виденной «the → sentence» — окно порождает обе стороны каждой связи.</p>
</div>
<div class="step-panel" data-focus="p6" data-on="sent p6">
<div class="step-kicker">Шаг 7 · положение 7</div>
<h4>и так до конца строки</h4>
<p>После седьмого положения накоплено 13 пар. Процедура полностью механическая: ни одного решения человека в ней нет.</p>
</div>
<div class="step-panel" data-focus="total" data-on="sent total">
<div class="step-kicker">Шаг 8 · итог</div>
<h4>Десять положений окна — восемнадцать пар</h4>
<p>Это весь обучающий набор. Он получен из одной строки текста, без словарей,
      без разметки и без единого решения человека — и ровно так же он получается из
      корпуса в миллиард токенов.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout">
<strong>Главная мысль части:</strong> word2vec не строит таблицу совстречаемости,
  а превращает её в поток пар «центр → контекст», где правильный ответ даёт сам
  порядок слов в тексте.
</div>

---

## Часть 2. Прямой проход skip-gram и два вектора у слова

<p>
<strong>Skip-gram</strong> решает задачу «по центральному слову угадай соседей».
  Формально это классификатор на <code>V</code> классов: вход — одно слово, выход —
  распределение вероятностей по всему словарю, и мы хотим, чтобы вероятность
  настоящего соседа была большой.
</p>

<p>
  Сеть состоит из двух матриц и не содержит ни одной нелинейности до самого
  softmax. Первая матрица <code>W_in</code> имеет форму <code>V × N</code>: строка
  <em>i</em> — это вектор <em>i</em>-го слова. Вторая матрица <code>U</code> имеет
  ровно ту же форму, но используется по-другому.
</p>

<div class="math-display" data-tex="h = x\,W_{in} = v_c, \qquad z_w = u_w^{\top} h, \qquad \hat{y} = \mathrm{softmax}(z)"></div>

<p>
  Здесь и дальше <span class="math-inline" data-tex="v_c"></span> — вектор слова
  в роли центра (строка <code>W_in</code>), а
  <span class="math-inline" data-tex="u_w"></span> — вектор слова в роли контекста
  (строка <code>U</code>). У каждого слова словаря есть и то, и другое.
</p>

<div class="callout-blue">
<strong>Зачем слову два вектора.</strong> Если оставить один набор, то в
  знаменателе softmax появится член
  <span class="math-inline" data-tex="\exp(v_c^{\top} v_c) = \exp(\lVert v_c \rVert^2)"></span>,
  который растёт вместе с длиной вектора и который нечем уравновесить: слово
  почти никогда не стоит рядом с самим собой, поэтому модель вынуждена делать
  <span class="math-inline" data-tex="v_c^{\top} v_c"></span> маленьким, то есть
  прижимать все векторы к нулю. С двумя наборами эта величина —
  <span class="math-inline" data-tex="u_c^{\top} v_c"></span> — становится обычным
  свободным параметром. После обучения на нашем корпусе
  <span class="math-inline" data-tex="\cos(v_{the}, u_{the}) = -0{,}9751"></span>:
  два вектора одного и того же слова смотрят почти в противоположные стороны,
  и это правильно — «the» никогда не встречается рядом с «the».
</div>

<p>Посмотрим пошагово, что происходит с парой <code>passes → who, the</code>.</p>

<div class="stage" id="stageFw" tabindex="0">
<div class="stage-figure">
<svg aria-label="Прямой проход skip-gram: one-hot, lookup, логиты и softmax" id="fw" role="img" viewbox="0 0 960 660">
<style>
    #fw { font-family: Helvetica, Arial, sans-serif; }
    #fw .cell { fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #fw .cellb{ fill: #F0F6FC; stroke: #3576C0; stroke-width: 1; }
    #fw .celly{ fill: #FFFBEB; stroke: #C29E08; stroke-width: 1; }
    #fw .cellg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1; }
    #fw .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #fw .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #fw .hdr  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #fw .cap  { font-size: 13px; fill: #5E5850; }
    #fw .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #fw .big  { font-size: 15px; fill: #111111; }
    #fw .grn  { font-size: 13px; fill: #5E8F1A; }
    #fw .pick { fill: none; stroke: #73B222; stroke-width: 2.4; }
    #fw .bar  { fill: #3576C0; }
    #fw .edge { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #fw .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="fw-arw" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="wl">
<text class="cap" x="30" y="30">1 · поиск строки: умножение на one-hot ничего не складывает, оно выбирает</text>
<text class="hdr" x="88" y="52">слово</text>
<text class="wlbl" x="88" y="78">man</text>
<text class="wlbl" x="88" y="104">passes</text>
<text class="wlbl" x="88" y="130">sentence</text>
<text class="wlbl" x="88" y="156">should</text>
<text class="wlbl" x="88" y="182">swing</text>
<text class="wlbl" x="88" y="208">sword</text>
<text class="wlbl" x="88" y="234">the</text>
<text class="wlbl" x="88" y="260">who</text>
</g>
<g data-key="xo">
<text class="hdr" x="114" y="52">x</text>
<rect class="cell" height="26" width="36" x="96" y="60"></rect>
<text class="num" x="114" y="78">0</text>
<rect class="cellb" height="26" width="36" x="96" y="86"></rect>
<text class="num" x="114" y="104">1</text>
<rect class="cell" height="26" width="36" x="96" y="112"></rect>
<text class="num" x="114" y="130">0</text>
<rect class="cell" height="26" width="36" x="96" y="138"></rect>
<text class="num" x="114" y="156">0</text>
<rect class="cell" height="26" width="36" x="96" y="164"></rect>
<text class="num" x="114" y="182">0</text>
<rect class="cell" height="26" width="36" x="96" y="190"></rect>
<text class="num" x="114" y="208">0</text>
<rect class="cell" height="26" width="36" x="96" y="216"></rect>
<text class="num" x="114" y="234">0</text>
<rect class="cell" height="26" width="36" x="96" y="242"></rect>
<text class="num" x="114" y="260">0</text>
</g>
<g data-key="wi">
<text class="hdr" x="229" y="52">W_in  (8 × 3)</text>
<rect class="cell" height="26" width="58" x="142" y="60"></rect>
<text class="num" x="171" y="78">−0,078</text>
<rect class="cell" height="26" width="58" x="200" y="60"></rect>
<text class="num" x="229" y="78">0,018</text>
<rect class="cell" height="26" width="58" x="258" y="60"></rect>
<text class="num" x="287" y="78">0,033</text>
<rect class="cell" height="26" width="58" x="142" y="86"></rect>
<text class="num" x="171" y="104">0,068</text>
<rect class="cell" height="26" width="58" x="200" y="86"></rect>
<text class="num" x="229" y="104">0,170</text>
<rect class="cell" height="26" width="58" x="258" y="86"></rect>
<text class="num" x="287" y="104">−0,109</text>
<rect class="cell" height="26" width="58" x="142" y="112"></rect>
<text class="num" x="171" y="130">−0,158</text>
<rect class="cell" height="26" width="58" x="200" y="112"></rect>
<text class="num" x="229" y="130">−0,081</text>
<rect class="cell" height="26" width="58" x="258" y="112"></rect>
<text class="num" x="287" y="130">−0,151</text>
<rect class="cell" height="26" width="58" x="142" y="138"></rect>
<text class="num" x="171" y="156">0,150</text>
<rect class="cell" height="26" width="58" x="200" y="138"></rect>
<text class="num" x="229" y="156">0,064</text>
<rect class="cell" height="26" width="58" x="258" y="138"></rect>
<text class="num" x="287" y="156">0,145</text>
<rect class="cell" height="26" width="58" x="142" y="164"></rect>
<text class="num" x="171" y="182">−0,097</text>
<rect class="cell" height="26" width="58" x="200" y="164"></rect>
<text class="num" x="229" y="182">−0,055</text>
<rect class="cell" height="26" width="58" x="258" y="164"></rect>
<text class="num" x="287" y="182">0,188</text>
<rect class="cell" height="26" width="58" x="142" y="190"></rect>
<text class="num" x="171" y="208">0,036</text>
<rect class="cell" height="26" width="58" x="200" y="190"></rect>
<text class="num" x="229" y="208">0,071</text>
<rect class="cell" height="26" width="58" x="258" y="190"></rect>
<text class="num" x="287" y="208">0,059</text>
<rect class="cell" height="26" width="58" x="142" y="216"></rect>
<text class="num" x="171" y="234">0,168</text>
<rect class="cell" height="26" width="58" x="200" y="216"></rect>
<text class="num" x="229" y="234">−0,060</text>
<rect class="cell" height="26" width="58" x="258" y="216"></rect>
<text class="num" x="287" y="234">−0,058</text>
<rect class="cell" height="26" width="58" x="142" y="242"></rect>
<text class="num" x="171" y="260">0,098</text>
<rect class="cell" height="26" width="58" x="200" y="242"></rect>
<text class="num" x="229" y="260">0,015</text>
<rect class="cell" height="26" width="58" x="258" y="242"></rect>
<text class="num" x="287" y="260">0,096</text>
<text class="capm" x="229" y="292">строка = вектор слова-центра</text>
</g>
<g data-key="pick" data-only="1">
<rect class="pick" height="30" rx="4" width="224" x="94" y="84"></rect>
<line class="edge" marker-end="url(#fw-arw)" x1="326" x2="418" y1="99" y2="99"></line>
<text class="grn" x="620" y="78">единица стоит во второй позиции —</text>
<text class="grn" x="620" y="98">значит, берём вторую строку</text>
</g>
<g data-key="hh">
<text class="hdr" x="517" y="78">h  (1 × 3)</text>
<rect class="celly" height="26" width="58" x="430" y="86"></rect>
<text class="num" x="459" y="104">0,068</text>
<rect class="celly" height="26" width="58" x="488" y="86"></rect>
<text class="num" x="517" y="104">0,170</text>
<rect class="celly" height="26" width="58" x="546" y="86"></rect>
<text class="num" x="575" y="104">−0,109</text>
<text class="cap" x="430" y="140">это и есть вектор слова «passes»</text>
</g>
<g data-key="flook">
<foreignobject height="46" width="310" x="620" y="170">
<div class="svg-math svg-math-md" data-tex="h = x\,W_{in} = v_{c}" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="620" y="234">никакого сложения не происходит:</text>
<text class="cap" x="620" y="254">семь слагаемых умножены на ноль</text>
</g>
<g data-key="ub">
<text class="cap" x="30" y="332">2 · оценки: h встречается с каждым словом словаря — но уже другим набором векторов</text>
<text class="hdr" x="88" y="352">слово</text>
<text class="hdr" x="183" y="352">U  (8 × 3)</text>
<text class="wlbl" x="88" y="378">man</text>
<rect class="cell" height="26" width="58" x="96" y="360"></rect>
<text class="num" x="125" y="378">0,192</text>
<rect class="cell" height="26" width="58" x="154" y="360"></rect>
<text class="num" x="183" y="378">0,176</text>
<rect class="cell" height="26" width="58" x="212" y="360"></rect>
<text class="num" x="241" y="378">0,012</text>
<text class="wlbl" x="88" y="404">passes</text>
<rect class="cell" height="26" width="58" x="96" y="386"></rect>
<text class="num" x="125" y="404">0,070</text>
<rect class="cell" height="26" width="58" x="154" y="386"></rect>
<text class="num" x="183" y="404">0,061</text>
<rect class="cell" height="26" width="58" x="212" y="386"></rect>
<text class="num" x="241" y="404">−0,046</text>
<text class="wlbl" x="88" y="430">sentence</text>
<rect class="cell" height="26" width="58" x="96" y="412"></rect>
<text class="num" x="125" y="430">−0,066</text>
<rect class="cell" height="26" width="58" x="154" y="412"></rect>
<text class="num" x="183" y="430">0,117</text>
<rect class="cell" height="26" width="58" x="212" y="412"></rect>
<text class="num" x="241" y="430">0,083</text>
<text class="wlbl" x="88" y="456">should</text>
<rect class="cell" height="26" width="58" x="96" y="438"></rect>
<text class="num" x="125" y="456">0,014</text>
<rect class="cell" height="26" width="58" x="154" y="438"></rect>
<text class="num" x="183" y="456">0,006</text>
<rect class="cell" height="26" width="58" x="212" y="438"></rect>
<text class="num" x="241" y="456">−0,044</text>
<text class="wlbl" x="88" y="482">swing</text>
<rect class="cell" height="26" width="58" x="96" y="464"></rect>
<text class="num" x="125" y="482">−0,012</text>
<rect class="cell" height="26" width="58" x="154" y="464"></rect>
<text class="num" x="183" y="482">0,067</text>
<rect class="cell" height="26" width="58" x="212" y="464"></rect>
<text class="num" x="241" y="482">0,147</text>
<text class="wlbl" x="88" y="508">sword</text>
<rect class="cell" height="26" width="58" x="96" y="490"></rect>
<text class="num" x="125" y="508">0,013</text>
<rect class="cell" height="26" width="58" x="154" y="490"></rect>
<text class="num" x="183" y="508">0,111</text>
<rect class="cell" height="26" width="58" x="212" y="490"></rect>
<text class="num" x="241" y="508">−0,097</text>
<text class="wlbl" x="88" y="534">the</text>
<rect class="cell" height="26" width="58" x="96" y="516"></rect>
<text class="num" x="125" y="534">0,016</text>
<rect class="cell" height="26" width="58" x="154" y="516"></rect>
<text class="num" x="183" y="534">0,175</text>
<rect class="cell" height="26" width="58" x="212" y="516"></rect>
<text class="num" x="241" y="534">−0,198</text>
<text class="wlbl" x="88" y="560">who</text>
<rect class="cell" height="26" width="58" x="96" y="542"></rect>
<text class="num" x="125" y="560">−0,028</text>
<rect class="cell" height="26" width="58" x="154" y="542"></rect>
<text class="num" x="183" y="560">−0,016</text>
<rect class="cell" height="26" width="58" x="212" y="542"></rect>
<text class="num" x="241" y="560">0,148</text>
<text class="capm" x="183" y="592">строка = вектор слова, когда оно контекстное</text>
</g>
<g data-key="lg">
<text class="hdr" x="338" y="352">u · h</text>
<rect class="celly" height="26" width="76" x="300" y="360"></rect>
<text class="num" x="338" y="378">0,0417</text>
<rect class="celly" height="26" width="76" x="300" y="386"></rect>
<text class="num" x="338" y="404">0,0201</text>
<rect class="celly" height="26" width="76" x="300" y="412"></rect>
<text class="num" x="338" y="430">0,0064</text>
<rect class="celly" height="26" width="76" x="300" y="438"></rect>
<text class="num" x="338" y="456">0,0068</text>
<rect class="celly" height="26" width="76" x="300" y="464"></rect>
<text class="num" x="338" y="482">−0,0054</text>
<rect class="celly" height="26" width="76" x="300" y="490"></rect>
<text class="num" x="338" y="508">0,0303</text>
<rect class="celly" height="26" width="76" x="300" y="516"></rect>
<text class="num" x="338" y="534">0,0524</text>
<rect class="celly" height="26" width="76" x="300" y="542"></rect>
<text class="num" x="338" y="560">−0,0208</text>
</g>
<g data-key="ex">
<text class="hdr" x="428" y="352">exp</text>
<rect class="cell" height="26" width="76" x="390" y="360"></rect>
<text class="num" x="428" y="378">1,0425</text>
<rect class="cell" height="26" width="76" x="390" y="386"></rect>
<text class="num" x="428" y="404">1,0203</text>
<rect class="cell" height="26" width="76" x="390" y="412"></rect>
<text class="num" x="428" y="430">1,0064</text>
<rect class="cell" height="26" width="76" x="390" y="438"></rect>
<text class="num" x="428" y="456">1,0068</text>
<rect class="cell" height="26" width="76" x="390" y="464"></rect>
<text class="num" x="428" y="482">0,9946</text>
<rect class="cell" height="26" width="76" x="390" y="490"></rect>
<text class="num" x="428" y="508">1,0308</text>
<rect class="cell" height="26" width="76" x="390" y="516"></rect>
<text class="num" x="428" y="534">1,0538</text>
<rect class="cell" height="26" width="76" x="390" y="542"></rect>
<text class="num" x="428" y="560">0,9795</text>
<text class="cap" x="390" y="592">Σ = 8,1347</text>
</g>
<g data-key="fsm">
<foreignobject height="46" width="500" x="420" y="276">
<div class="svg-math svg-math-md" data-tex="P(o \mid c) = \frac{\exp(u_o^{\top} v_c)}{\sum_{w=1}^{V} \exp(u_w^{\top} v_c)}" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="pp">
<text class="hdr" x="518" y="352">p</text>
<text class="cap" x="580" y="352">распределение по словарю</text>
<rect class="cellg" height="26" width="76" x="480" y="360"></rect>
<text class="num" x="518" y="378">0,1282</text>
<rect class="bar" height="12" width="231" x="580" y="367"></rect>
<rect class="cellg" height="26" width="76" x="480" y="386"></rect>
<text class="num" x="518" y="404">0,1254</text>
<rect class="bar" height="12" width="226" x="580" y="393"></rect>
<rect class="cellg" height="26" width="76" x="480" y="412"></rect>
<text class="num" x="518" y="430">0,1237</text>
<rect class="bar" height="12" width="223" x="580" y="419"></rect>
<rect class="cellg" height="26" width="76" x="480" y="438"></rect>
<text class="num" x="518" y="456">0,1238</text>
<rect class="bar" height="12" width="223" x="580" y="445"></rect>
<rect class="cellg" height="26" width="76" x="480" y="464"></rect>
<text class="num" x="518" y="482">0,1223</text>
<rect class="bar" height="12" width="220" x="580" y="471"></rect>
<rect class="cellg" height="26" width="76" x="480" y="490"></rect>
<text class="num" x="518" y="508">0,1267</text>
<rect class="bar" height="12" width="228" x="580" y="497"></rect>
<rect class="cellg" height="26" width="76" x="480" y="516"></rect>
<text class="num" x="518" y="534">0,1295</text>
<rect class="bar" height="12" width="233" x="580" y="523"></rect>
<rect class="cellg" height="26" width="76" x="480" y="542"></rect>
<text class="num" x="518" y="560">0,1204</text>
<rect class="bar" height="12" width="217" x="580" y="549"></rect>
<text class="cap" x="580" y="592">сумма всех восьми = 1,0000</text>
</g>
<g data-key="tgt" data-only="1">
<rect class="pick" height="56" rx="4" width="80" x="478" y="514"></rect>
<text class="grn" x="30" y="622">в рамке — настоящие контексты: «the» получил 0,1295 (максимум из восьми), «who» — 0,1204 (минимум)</text>
</g>
<text class="legend" x="30" y="648">белый — данные · жёлтый — промежуточный результат · зелёный — вероятности · рамка — то, что выбрано</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="xo" data-on="wl xo wi">
<div class="step-kicker">Шаг 1 · вход</div>
<h4>Слово на входе — это столбик из семи нулей и одной единицы</h4>
<p>Никакой информации о смысле в <code>x</code> нет: это просто номер
      слова, записанный неудобным способом. Вся информация о слове живёт
      в матрице <code>W_in</code>.</p>
</div>
<div class="step-panel" data-focus="pick" data-on="wl xo wi pick">
<div class="step-kicker">Шаг 2 · операция</div>
<h4>Умножение на one-hot — это индексирование</h4>
<p>В произведении <code>x·W_in</code> семь строк умножаются на ноль и
      выпадают. Остаётся одна строка — та, у которой в <code>x</code> стоит
      единица. В коде эту операцию так и пишут: <code>W_in[idx]</code>.</p>
</div>
<div class="step-panel" data-focus="hh" data-on="wl xo wi pick hh flook">
<div class="step-kicker">Шаг 3 · скрытый слой</div>
<h4>Скрытый слой равен вектору слова</h4>
<p>Между входом и <code>h</code> нет нелинейности — это буквально
      строка матрицы. Поэтому «эмбеддинг слова» и «скрытое состояние сети»
      здесь одно и то же, и обучение весов есть обучение векторов.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · V = 8, N = 3</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Подставляем</span>
<div class="math-display worked-math" data-tex="x = (0{,}1{,}0{,}0{,}0{,}0{,}0{,}0)"></div>
</div>
<div class="worked-cell worked-result">
<span>Получаем</span>
<div class="math-display worked-math" data-tex="h = v_{passes} = (0{,}068,\ 0{,}170,\ -0{,}109)"></div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> формы
        <code>(1×8)·(8×3) = (1×3)</code>, но фактической арифметики ноль —
        произошёл поиск по таблице.</p>
</div>
</div>
<div class="step-panel" data-focus="ub" data-on="wl xo wi pick hh flook ub">
<div class="step-kicker">Шаг 4 · второй набор</div>
<h4>У каждого слова есть второй вектор</h4>
<p>Матрица <code>U</code> той же формы, что и <code>W_in</code>, но
      живёт отдельно. Строка <code>u_w</code> используется, когда слово
      <em>w</em> проверяется в роли контекста. Почему нельзя обойтись одним
      набором — разберём в конце части.</p>
</div>
<div class="step-panel" data-focus="lg" data-on="wl xo wi pick hh flook ub lg">
<div class="step-kicker">Шаг 5 · оценки</div>
<h4>Восемь скалярных произведений</h4>
<p>Каждое <code>u_w · h</code> — это одно число, оценка того, насколько
      слово <em>w</em> подходит на роль соседа. Единственное, что связывает
      слова между собой, — угол между их векторами.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · логит для «the»</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">u_the · h</div>
<div class="math-display worked-trace-math" data-tex="0{,}016\cdot0{,}068 + 0{,}175\cdot0{,}170 + (-0{,}198)\cdot(-0{,}109) = 0{,}0524"></div>
<div class="worked-trace-note">самый большой логит из восьми</div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> все восемь
        логитов лежат между −0,0208 и 0,0524 — веса инициализированы малыми
        числами, поэтому оценки почти неразличимы.</p>
</div>
</div>
<div class="step-panel" data-focus="ex" data-on="wl xo wi pick hh flook ub lg ex fsm">
<div class="step-kicker">Шаг 6 · нормировка</div>
<h4>Экспонента и деление на сумму</h4>
<p>Экспонента делает все числа положительными, деление на сумму —
      суммирующимися в единицу. Знаменатель пробегает весь словарь: именно
      он позже окажется главной проблемой метода.</p>
</div>
<div class="step-panel" data-focus="pp" data-on="wl xo wi pick hh flook ub lg ex fsm pp">
<div class="step-kicker">Шаг 7 · распределение</div>
<h4>Модель не знает ничего — и говорит об этом честно</h4>
<p>Все вероятности лежат в узкой полосе 0,1204…0,1295, то есть около
      1/8 = 0,125. Столбики почти одинаковой длины — это портрет
      необученной модели.</p>
</div>
<div class="step-panel" data-focus="tgt" data-on="wl xo wi ub lg ex pp tgt">
<div class="step-kicker">Шаг 8 · что не так</div>
<h4>Настоящий контекст ничем не выделен</h4>
<p>Правильные ответы — «who» и «the». Первый получил самую низкую
      вероятность из восьми, второй — самую высокую, и то и другое
      случайно. Задача обучения: сделать эти два столбика длинными, а
      остальные шесть — короткими.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<p>
  Обратите внимание на форму. Матрица <code>W_in</code> — это <code>8 × 3 = 24</code>
  числа, матрица <code>U</code> — ещё 24. Всего 48 параметров, и все они векторы
  слов; никаких «весов сети» отдельно от эмбеддингов в модели нет.
</p>

<div class="tbl-scroll"><table class="shape-table">
<tr><th>Объект</th><th>Форма</th><th>В нашем примере</th><th>Смысл</th></tr>
<tr><td><code>x</code></td><td>(1, V)</td><td>(1, 8)</td><td>номер центрального слова</td></tr>
<tr><td><code>W_in</code></td><td>(V, N)</td><td>(8, 3)</td><td>векторы слов как центров</td></tr>
<tr><td><code>h = v_c</code></td><td>(1, N)</td><td>(1, 3)</td><td>вектор центрального слова</td></tr>
<tr><td><code>U</code></td><td>(V, N)</td><td>(8, 3)</td><td>векторы слов как контекстов</td></tr>
<tr><td><code>z</code></td><td>(1, V)</td><td>(1, 8)</td><td>логиты, по одному на слово словаря</td></tr>
<tr><td><code>ŷ</code></td><td>(1, V)</td><td>(1, 8)</td><td>вероятности, сумма равна 1</td></tr>
</table></div>

<div class="callout">
<strong>Главная мысль части:</strong> skip-gram — это линейный классификатор,
  у которого и вход, и веса последнего слоя являются векторами слов, а скрытый
  слой равен вектору центрального слова без всяких преобразований.
</div>

---

## Часть 3. Что именно минимизируется

<p>
  Модель выдаёт вероятность. Значит, у нас есть естественная мера качества:
  <strong>правдоподобие</strong> — вероятность, которую модель приписывает всему
  тому, что действительно случилось в корпусе. Для одной пары это
  <span class="math-inline" data-tex="P(o \mid c)"></span>, для всего корпуса —
  произведение по всем позициям окна.
</p>

<div class="math-display" data-tex="L(\theta) = \prod_{t=1}^{T} \ \prod_{-m \le j \le m,\ j \ne 0} P(w_{t+j} \mid w_t;\ \theta)"></div>

<p>
  Произведение восемнадцати чисел меньше единицы — величина неудобная: она
  мгновенно уходит в машинный ноль и её нельзя дифференцировать по частям.
  Логарифм превращает произведение в сумму, минус превращает максимизацию в
  минимизацию, деление на число пар делает величину сравнимой между корпусами.
  Получается <strong>средний отрицательный логарифм правдоподобия</strong>.
</p>

<div class="math-display" data-tex="J(\theta) = -\frac{1}{T}\sum_{t=1}^{T} \ \sum_{-m \le j \le m,\ j \ne 0} \log P(w_{t+j} \mid w_t;\ \theta)"></div>

<p>
  Обратите внимание: <span class="math-inline" data-tex="\theta"></span> — это
  все векторы разом, обе матрицы, <code>2VN</code> чисел. Других параметров у
  модели нет.
</p>

<p>Посмотрим пошагово, откуда берётся эта формула и какие у неё ориентиры.</p>

<div class="stage" id="stageLs" tabindex="0">
<div class="stage-figure">
<svg aria-label="От правдоподобия к среднему отрицательному логарифму и шкала значений J" id="ls" role="img" viewbox="0 0 960 520">
<style>
    #ls { font-family: Helvetica, Arial, sans-serif; }
    #ls .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ls .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ls .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ls .cap { font-size: 13px; fill: #5E5850; }
    #ls .lbl { font-size: 14px; fill: #111111; }
    #ls .red { font-size: 13px; fill: #C30B0A; }
    #ls .grn { font-size: 13px; fill: #5E8F1A; }
    #ls .ax  { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #ls .tick{ font-size: 13px; fill: #5E5850; text-anchor: end; }
    #ls .mrk { stroke: #C30B0A; stroke-width: 2; }
    #ls .mrkg{ stroke: #73B222; stroke-width: 2; }
    #ls .lead{ stroke: #5E5850; stroke-width: 1; fill: none; }
    #ls .bad { fill: #FFF2F2; }
    #ls .hdr { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #ls .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="goal">
<text class="cap" x="40" y="42">чего мы хотим</text>
<rect class="bx" height="62" rx="8" width="530" x="40" y="56"></rect>
<foreignobject height="42" width="506" x="52" y="66">
<div class="svg-math svg-math-md" data-tex="\max\ P(\text{who} \mid \text{passes}) \cdot P(\text{the} \mid \text{passes})" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="lik">
<rect class="bx" height="62" rx="8" width="530" x="40" y="132"></rect>
<foreignobject height="42" width="506" x="52" y="142">
<div class="svg-math svg-math-sm" data-tex="L(\theta) = \prod_{t=1}^{T}\ \prod_{-m \le j \le m,\ j \ne 0} P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="lg2">
<rect class="by" height="62" rx="8" width="530" x="40" y="208"></rect>
<foreignobject height="42" width="506" x="52" y="218">
<div class="svg-math svg-math-sm" data-tex="\log L(\theta) = \sum_{t}\ \sum_{j \ne 0} \log P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="jform">
<rect class="by" height="62" rx="8" width="530" x="40" y="284"></rect>
<foreignobject height="42" width="506" x="52" y="294">
<div class="svg-math svg-math-sm" data-tex="J(\theta) = -\frac{1}{T}\sum_{t}\ \sum_{j \ne 0} \log P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="nums">
<rect class="bg" height="86" rx="8" width="530" x="40" y="360"></rect>
<foreignobject height="42" width="506" x="52" y="368">
<div class="svg-math svg-math-sm" data-tex="-\log 0{,}1204 - \log 0{,}1295 = 2{,}1169 + 2{,}0437 = 4{,}1606" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="lbl" x="52" y="432">на пару приходится 2,0803 — почти ровно ln 8</text>
</g>
<g data-key="scale">
<text class="hdr" x="650" y="44">J</text>
<line class="ax" x1="650" x2="650" y1="56" y2="444"></line>
<line class="ax" x1="644" x2="656" y1="440" y2="440"></line>
<line class="ax" x1="644" x2="656" y1="345" y2="345"></line>
<line class="ax" x1="644" x2="656" y1="250" y2="250"></line>
<line class="ax" x1="644" x2="656" y1="155" y2="155"></line>
<line class="ax" x1="644" x2="656" y1="60" y2="60"></line>
<text class="tick" x="638" y="444">0,6</text>
<text class="tick" x="638" y="349">1,0</text>
<text class="tick" x="638" y="254">1,4</text>
<text class="tick" x="638" y="159">1,8</text>
<text class="tick" x="638" y="64">2,2</text>
</g>
<g data-key="marks">
<rect class="bad" height="73" width="60" x="644" y="367"></rect>
<line class="mrk" x1="644" x2="712" y1="89" y2="89"></line>
<text class="red" x="720" y="84">случайные веса: ln 8 = 2,0794</text>
<text class="cap" x="720" y="104">наша пара дала 2,0803</text>
<line class="mrkg" x1="644" x2="712" y1="364" y2="364"></line>
<text class="grn" x="720" y="352">после обучения: 0,9187</text>
<line class="lead" x1="644" x2="704" y1="367" y2="367"></line>
<line class="lead" x1="704" x2="716" y1="367" y2="392"></line>
<text class="lbl" x="720" y="396">предел: 0,9092</text>
<text class="cap" x="720" y="416">ниже не опустится никакая</text>
<text class="cap" x="720" y="436">модель — розовая зона закрыта</text>
</g>
<text class="legend" x="40" y="506">синий — постановка · жёлтый — преобразование · зелёный — числа и достигнутый результат · красный — ориентир</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="goal" data-on="goal">
<div class="step-kicker">Шаг 1 · постановка</div>
<h4>Хотим, чтобы настоящие соседи получали высокую вероятность</h4>
<p>Оба контекстных слова должны стать вероятными одновременно, поэтому
      их вероятности перемножаются. Пока это желание, а не формула для
      оптимизации.</p>
</div>
<div class="step-panel" data-focus="lik" data-on="goal lik">
<div class="step-kicker">Шаг 2 · весь корпус</div>
<h4>Правдоподобие — произведение по всем окнам</h4>
<p>Внешнее произведение бежит по позициям центра, внутреннее — по словам
      окна. У нас 18 сомножителей, у настоящего корпуса — миллиарды.</p>
</div>
<div class="step-panel" data-focus="lg2" data-on="goal lik lg2">
<div class="step-kicker">Шаг 3 · логарифм</div>
<h4>Произведение становится суммой</h4>
<p>Логарифм монотонен, поэтому максимум не сдвигается. Зато сумма не
      обнуляется численно и разбирается на независимые слагаемые — а значит,
      её можно оптимизировать по одной паре за раз.</p>
</div>
<div class="step-panel" data-focus="jform" data-on="goal lik lg2 jform">
<div class="step-kicker">Шаг 4 · функция потерь</div>
<h4>Минус и среднее</h4>
<p>Минус переворачивает задачу в минимизацию, деление на число пар делает
      значение независимым от размера корпуса. Полученная величина — это
      кросс-энтропия между предсказанием и one-hot правильного ответа.</p>
</div>
<div class="step-panel" data-focus="nums" data-on="goal lik lg2 jform nums">
<div class="step-kicker">Шаг 5 · числа</div>
<h4>Считаем потерю нашей пары</h4>
<p>Из части 2: вероятность «who» равна 0,1204, вероятность «the» — 0,1295.
      Логарифмы отрицательные, минус делает их положительными.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · пара passes → who, the</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">who</div>
<div class="math-display worked-trace-math" data-tex="-\log 0{,}1204 = 2{,}1169"></div>
<div class="worked-trace-note">чуть хуже случайного угадывания</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name">the</div>
<div class="math-display worked-trace-math" data-tex="-\log 0{,}1295 = 2{,}0437"></div>
<div class="worked-trace-note">чуть лучше случайного</div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> сумма 4,1606
        на две пары — это 2,0803 на пару, а <code>ln 8 = 2,0794</code>. Модель
        ровно настолько же полезна, как честная монетка с восемью гранями.</p>
</div>
</div>
<div class="step-panel" data-focus="marks" data-on="nums scale marks">
<div class="step-kicker">Шаг 6 · ориентиры</div>
<h4>У шкалы J есть верх и низ</h4>
<p>Сверху — <code>ln V</code>: столько теряет модель, которая ничего не
      знает. Снизу — условная энтропия настоящего распределения контекстов,
      0,9092 для нашего корпуса: даже идеально обученная модель не может
      предсказать, какое именно из пяти соседей «the» встретится. Разрыв между
      этими числами и есть всё, что можно выучить.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout">
<strong>Главная мысль части:</strong> обучение word2vec — это минимизация
  кросс-энтропии между предсказанным распределением соседей и тем, что реально
  встречается в тексте; значение <code>ln V</code> отмечает полное незнание, а
  условная энтропия корпуса — предел, ниже которого опускаться нечестно.
</div>

---

## Часть 4. Градиент, который равен «предсказание минус правда»

<p>
  Потеря одной пары — это <span class="math-inline" data-tex="-\log \hat{y}_o"></span>,
  где <em>o</em> — индекс настоящего контекстного слова. Если продифференцировать
  её по логитам, экспоненты сокращаются, и остаётся одно из самых приятных
  выражений в машинном обучении:
</p>

<div class="math-display" data-tex="\frac{\partial J}{\partial z} = \hat{y} - y"></div>

<p>
  Дальше всё разворачивается механически. Логит — это
  <span class="math-inline" data-tex="z_w = u_w^{\top} h"></span>, поэтому
</p>

<div class="math-display" data-tex="\frac{\partial J}{\partial u_w} = e_w\, h, \qquad \frac{\partial J}{\partial h} = \sum_{w=1}^{V} e_w\, u_w = U^{\top} e"></div>

<p>
  Когда контекстных слов несколько, потери складываются, а значит складываются и
  ошибки: <span class="math-inline" data-tex="e = \sum_{c} (\hat{y} - y_c)"></span>.
  Именно эту сумму мы и подставим.
</p>

<p>Посмотрим пошагово, как сигнал доходит до весов.</p>

<div class="stage" id="stageBp" tabindex="0">
<div class="stage-figure">
<svg aria-label="Обратный проход skip-gram: ошибка, внешнее произведение и шаг обновления" id="bp" role="img" viewbox="0 0 960 600">
<style>
    #bp { font-family: Helvetica, Arial, sans-serif; }
    #bp .cell { fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #bp .cellg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1; }
    #bp .cellr{ fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1; }
    #bp .celly{ fill: #FFFBEB; stroke: #C29E08; stroke-width: 1; }
    #bp .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #bp .neg  { font-size: 13px; fill: #C30B0A; text-anchor: middle; }
    #bp .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #bp .hdr  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #bp .cap  { font-size: 13px; fill: #5E5850; }
    #bp .lbl  { font-size: 14px; fill: #111111; }
    #bp .red  { font-size: 13px; fill: #C30B0A; }
    #bp .bg   { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #bp .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="wl">
<text class="cap" x="30" y="34">обратный проход: та же карта, читается справа налево — от предсказания к весам</text>
<text class="wlbl" x="76" y="122">man</text>
<text class="wlbl" x="76" y="148">passes</text>
<text class="wlbl" x="76" y="174">sentence</text>
<text class="wlbl" x="76" y="200">should</text>
<text class="wlbl" x="76" y="226">swing</text>
<text class="wlbl" x="76" y="252">sword</text>
<text class="wlbl" x="76" y="278">the</text>
<text class="wlbl" x="76" y="304">who</text>
</g>
<g data-key="pv">
<text class="hdr" x="115" y="96">ŷ</text>
<rect class="cell" height="26" width="62" x="84" y="104"></rect>
<text class="num" x="115" y="122">0,1282</text>
<rect class="cell" height="26" width="62" x="84" y="130"></rect>
<text class="num" x="115" y="148">0,1254</text>
<rect class="cell" height="26" width="62" x="84" y="156"></rect>
<text class="num" x="115" y="174">0,1237</text>
<rect class="cell" height="26" width="62" x="84" y="182"></rect>
<text class="num" x="115" y="200">0,1238</text>
<rect class="cell" height="26" width="62" x="84" y="208"></rect>
<text class="num" x="115" y="226">0,1223</text>
<rect class="cell" height="26" width="62" x="84" y="234"></rect>
<text class="num" x="115" y="252">0,1267</text>
<rect class="cell" height="26" width="62" x="84" y="260"></rect>
<text class="num" x="115" y="278">0,1295</text>
<rect class="cell" height="26" width="62" x="84" y="286"></rect>
<text class="num" x="115" y="304">0,1204</text>
</g>
<g data-key="ywho">
<text class="hdr" x="176" y="96">y(who)</text>
<rect class="cell" height="26" width="48" x="152" y="104"></rect>
<text class="num" x="176" y="122">0</text>
<rect class="cell" height="26" width="48" x="152" y="130"></rect>
<text class="num" x="176" y="148">0</text>
<rect class="cell" height="26" width="48" x="152" y="156"></rect>
<text class="num" x="176" y="174">0</text>
<rect class="cell" height="26" width="48" x="152" y="182"></rect>
<text class="num" x="176" y="200">0</text>
<rect class="cell" height="26" width="48" x="152" y="208"></rect>
<text class="num" x="176" y="226">0</text>
<rect class="cell" height="26" width="48" x="152" y="234"></rect>
<text class="num" x="176" y="252">0</text>
<rect class="cell" height="26" width="48" x="152" y="260"></rect>
<text class="num" x="176" y="278">0</text>
<rect class="cellg" height="26" width="48" x="152" y="286"></rect>
<text class="num" x="176" y="304">1</text>
</g>
<g data-key="ewho">
<text class="hdr" x="244" y="96">ŷ − y</text>
<rect class="cell" height="26" width="72" x="208" y="104"></rect>
<text class="num" x="244" y="122">0,1282</text>
<rect class="cell" height="26" width="72" x="208" y="130"></rect>
<text class="num" x="244" y="148">0,1254</text>
<rect class="cell" height="26" width="72" x="208" y="156"></rect>
<text class="num" x="244" y="174">0,1237</text>
<rect class="cell" height="26" width="72" x="208" y="182"></rect>
<text class="num" x="244" y="200">0,1238</text>
<rect class="cell" height="26" width="72" x="208" y="208"></rect>
<text class="num" x="244" y="226">0,1223</text>
<rect class="cell" height="26" width="72" x="208" y="234"></rect>
<text class="num" x="244" y="252">0,1267</text>
<rect class="cell" height="26" width="72" x="208" y="260"></rect>
<text class="num" x="244" y="278">0,1295</text>
<rect class="cellr" height="26" width="72" x="208" y="286"></rect>
<text class="neg" x="244" y="304">−0,8796</text>
</g>
<g data-key="ythe">
<text class="hdr" x="312" y="96">y(the)</text>
<rect class="cell" height="26" width="48" x="288" y="104"></rect>
<text class="num" x="312" y="122">0</text>
<rect class="cell" height="26" width="48" x="288" y="130"></rect>
<text class="num" x="312" y="148">0</text>
<rect class="cell" height="26" width="48" x="288" y="156"></rect>
<text class="num" x="312" y="174">0</text>
<rect class="cell" height="26" width="48" x="288" y="182"></rect>
<text class="num" x="312" y="200">0</text>
<rect class="cell" height="26" width="48" x="288" y="208"></rect>
<text class="num" x="312" y="226">0</text>
<rect class="cell" height="26" width="48" x="288" y="234"></rect>
<text class="num" x="312" y="252">0</text>
<rect class="cellg" height="26" width="48" x="288" y="260"></rect>
<text class="num" x="312" y="278">1</text>
<rect class="cell" height="26" width="48" x="288" y="286"></rect>
<text class="num" x="312" y="304">0</text>
</g>
<g data-key="ethe">
<text class="hdr" x="380" y="96">ŷ − y</text>
<rect class="cell" height="26" width="72" x="344" y="104"></rect>
<text class="num" x="380" y="122">0,1282</text>
<rect class="cell" height="26" width="72" x="344" y="130"></rect>
<text class="num" x="380" y="148">0,1254</text>
<rect class="cell" height="26" width="72" x="344" y="156"></rect>
<text class="num" x="380" y="174">0,1237</text>
<rect class="cell" height="26" width="72" x="344" y="182"></rect>
<text class="num" x="380" y="200">0,1238</text>
<rect class="cell" height="26" width="72" x="344" y="208"></rect>
<text class="num" x="380" y="226">0,1223</text>
<rect class="cell" height="26" width="72" x="344" y="234"></rect>
<text class="num" x="380" y="252">0,1267</text>
<rect class="cellr" height="26" width="72" x="344" y="260"></rect>
<text class="neg" x="380" y="278">−0,8705</text>
<rect class="cell" height="26" width="72" x="344" y="286"></rect>
<text class="num" x="380" y="304">0,1204</text>
</g>
<g data-key="esum">
<text class="hdr" x="466" y="96">Σ e</text>
<rect class="cell" height="26" width="76" x="428" y="104"></rect>
<text class="num" x="466" y="122">0,2563</text>
<rect class="cell" height="26" width="76" x="428" y="130"></rect>
<text class="num" x="466" y="148">0,2509</text>
<rect class="cell" height="26" width="76" x="428" y="156"></rect>
<text class="num" x="466" y="174">0,2474</text>
<rect class="cell" height="26" width="76" x="428" y="182"></rect>
<text class="num" x="466" y="200">0,2475</text>
<rect class="cell" height="26" width="76" x="428" y="208"></rect>
<text class="num" x="466" y="226">0,2445</text>
<rect class="cell" height="26" width="76" x="428" y="234"></rect>
<text class="num" x="466" y="252">0,2534</text>
<rect class="cellr" height="26" width="76" x="428" y="260"></rect>
<text class="neg" x="466" y="278">−0,7409</text>
<rect class="cellr" height="26" width="76" x="428" y="286"></rect>
<text class="neg" x="466" y="304">−0,7592</text>
</g>
<g data-key="hrow">
<text class="hdr" x="653" y="52">h  (1 × 3)</text>
<rect class="celly" height="26" width="62" x="560" y="60"></rect>
<text class="num" x="591" y="78">0,068</text>
<rect class="celly" height="26" width="62" x="622" y="60"></rect>
<text class="num" x="653" y="78">0,170</text>
<rect class="celly" height="26" width="62" x="684" y="60"></rect>
<text class="num" x="715" y="78">−0,109</text>
</g>
<g data-key="gu">
<text class="hdr" x="653" y="96">grad U = Σe ⊗ h   (8 × 3)</text>
<rect class="cell" height="26" width="62" x="560" y="104"></rect>
<text class="num" x="591" y="122">0,0174</text>
<rect class="cell" height="26" width="62" x="622" y="104"></rect>
<text class="num" x="653" y="122">0,0436</text>
<rect class="cellr" height="26" width="62" x="684" y="104"></rect>
<text class="neg" x="715" y="122">−0,0279</text>
<rect class="cell" height="26" width="62" x="560" y="130"></rect>
<text class="num" x="591" y="148">0,0171</text>
<rect class="cell" height="26" width="62" x="622" y="130"></rect>
<text class="num" x="653" y="148">0,0426</text>
<rect class="cellr" height="26" width="62" x="684" y="130"></rect>
<text class="neg" x="715" y="148">−0,0273</text>
<rect class="cell" height="26" width="62" x="560" y="156"></rect>
<text class="num" x="591" y="174">0,0168</text>
<rect class="cell" height="26" width="62" x="622" y="156"></rect>
<text class="num" x="653" y="174">0,0421</text>
<rect class="cellr" height="26" width="62" x="684" y="156"></rect>
<text class="neg" x="715" y="174">−0,0270</text>
<rect class="cell" height="26" width="62" x="560" y="182"></rect>
<text class="num" x="591" y="200">0,0168</text>
<rect class="cell" height="26" width="62" x="622" y="182"></rect>
<text class="num" x="653" y="200">0,0421</text>
<rect class="cellr" height="26" width="62" x="684" y="182"></rect>
<text class="neg" x="715" y="200">−0,0270</text>
<rect class="cell" height="26" width="62" x="560" y="208"></rect>
<text class="num" x="591" y="226">0,0166</text>
<rect class="cell" height="26" width="62" x="622" y="208"></rect>
<text class="num" x="653" y="226">0,0416</text>
<rect class="cellr" height="26" width="62" x="684" y="208"></rect>
<text class="neg" x="715" y="226">−0,0267</text>
<rect class="cell" height="26" width="62" x="560" y="234"></rect>
<text class="num" x="591" y="252">0,0172</text>
<rect class="cell" height="26" width="62" x="622" y="234"></rect>
<text class="num" x="653" y="252">0,0431</text>
<rect class="cellr" height="26" width="62" x="684" y="234"></rect>
<text class="neg" x="715" y="252">−0,0276</text>
<rect class="cellr" height="26" width="62" x="560" y="260"></rect>
<text class="neg" x="591" y="278">−0,0504</text>
<rect class="cellr" height="26" width="62" x="622" y="260"></rect>
<text class="neg" x="653" y="278">−0,1260</text>
<rect class="cell" height="26" width="62" x="684" y="260"></rect>
<text class="num" x="715" y="278">0,0808</text>
<rect class="cellr" height="26" width="62" x="560" y="286"></rect>
<text class="neg" x="591" y="304">−0,0516</text>
<rect class="cellr" height="26" width="62" x="622" y="286"></rect>
<text class="neg" x="653" y="304">−0,1291</text>
<rect class="cell" height="26" width="62" x="684" y="286"></rect>
<text class="num" x="715" y="304">0,0828</text>
</g>
<g data-key="eh">
<text class="cap" x="560" y="334">Uᵀ Σe  — сигнал, который дойдёт до вектора центра</text>
<rect class="cellr" height="26" width="62" x="560" y="340"></rect>
<text class="num" x="591" y="358">0,0637</text>
<rect class="cellr" height="26" width="62" x="622" y="340"></rect>
<text class="num" x="653" y="358">0,0179</text>
<rect class="cellr" height="26" width="62" x="684" y="340"></rect>
<text class="num" x="715" y="358">0,0469</text>
</g>
<g data-key="upd">
<rect class="bg" height="118" rx="8" width="480" x="40" y="378"></rect>
<foreignobject height="40" width="456" x="52" y="388">
<div class="svg-math svg-math-sm" data-tex="v_{passes} \leftarrow v_{passes} - 0{,}05 \cdot (0{,}0637,\ 0{,}0179,\ 0{,}0469)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<foreignobject height="40" width="456" x="52" y="430">
<div class="svg-math svg-math-sm" data-tex="= (0{,}0648,\ 0{,}1691,\ -0{,}1113)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="52" y="486">меняется одна строка W_in из восьми — та, что была на входе</text>
</g>
<g data-key="note" data-only="1">
<text class="red" x="40" y="524">а вот в U меняются все восемь строк сразу: шесть неправильных слов отталкиваются от h,</text>
<text class="red" x="40" y="544">два правильных к нему притягиваются. Это и есть цена полного softmax.</text>
</g>
<text class="legend" x="30" y="584">белый — числа · зелёный — правильный ответ и итог шага · красный — отрицательная компонента градиента · жёлтый — вход</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="pv" data-on="wl pv">
<div class="step-kicker">Шаг 1 · что было предсказано</div>
<h4>Начинаем с того, чем закончился прямой проход</h4>
<p>Восемь вероятностей, почти одинаковых. Дальше мы сравним их с правдой
      и получим сигнал, который расползётся по обеим матрицам.</p>
</div>
<div class="step-panel" data-focus="ewho" data-on="wl pv ywho ewho">
<div class="step-kicker">Шаг 2 · ошибка по первому контексту</div>
<h4>Правда — это one-hot, ошибка — просто разность</h4>
<p>Для softmax с кросс-энтропией производная по логитам равна
      <code>ŷ − y</code>. Ни экспонент, ни дробей: вся нелинейность
      сократилась. У правильного слова компонента отрицательная
      (−0,8796), у остальных — маленькая положительная.</p>
</div>
<div class="step-panel" data-focus="ethe" data-on="wl pv ywho ewho ythe ethe">
<div class="step-kicker">Шаг 3 · ошибка по второму контексту</div>
<h4>Каждое контекстное слово даёт свой вектор ошибки</h4>
<p>Предсказание <code>ŷ</code> одно и то же — модель ведь не знает, какого
      именно соседа у неё спрашивают. Отличаются только правильные ответы,
      поэтому отрицательная компонента переезжает в другую строку.</p>
</div>
<div class="step-panel" data-focus="esum" data-on="wl pv ewho ethe esum">
<div class="step-kicker">Шаг 4 · сумма</div>
<h4>Ошибки складываются</h4>
<p>Потеря окна — сумма потерь по контекстным словам, поэтому и градиенты
      складываются. В сумме два отрицательных числа (у «the» и «who») и шесть
      положительных, а всего она даёт ноль.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · строка «the» в сумме ошибок</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">the</div>
<div class="math-display worked-trace-math" data-tex="0{,}1295 + (0{,}1295 - 1) = -0{,}7409"></div>
<div class="worked-trace-note">в одной паре это ответ, в другой — помеха</div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> слово,
        которое одновременно правильное и неправильное, получает не полную
        единицу тяги, а разницу. Частотные слова так и живут: их всё время
        тянут в обе стороны.</p>
</div>
</div>
<div class="step-panel" data-focus="gu" data-on="wl esum hrow gu">
<div class="step-kicker">Шаг 5 · градиент по U</div>
<h4>Внешнее произведение ошибки и h</h4>
<p>Логит слова <em>w</em> равен <code>u_w · h</code>, значит производная по
      <code>u_w</code> — это <code>e_w · h</code>. Собранные вместе, восемь таких
      строк дают матрицу <code>8 × 3</code>: каждая строка — вектор <code>h</code>,
      умноженный на свой скаляр ошибки.</p>
</div>
<div class="step-panel" data-focus="eh" data-on="wl esum hrow gu eh">
<div class="step-kicker">Шаг 6 · градиент по вектору центра</div>
<h4>Обратно в h приходит взвешенная сумма всех u</h4>
<p><code>Uᵀ Σe</code> — это сумма всех восьми векторов <code>u_w</code> с
      весами-ошибками. Вектор центра одним шагом узнаёт про весь словарь:
      он подтягивается к своим соседям и отталкивается от всех остальных.</p>
</div>
<div class="step-panel" data-focus="upd" data-on="wl gu eh upd note">
<div class="step-kicker">Шаг 7 · шаг обучения</div>
<h4>Обычный градиентный спуск с шагом 0,05</h4>
<p>Строка «passes» в <code>W_in</code> сдвинулась на четвёртом знаке —
      обновления крошечные, но их будут миллиарды. Остальные семь строк
      <code>W_in</code> не изменились вовсе: их градиент равен нулю, потому что
      на входе стоял ноль.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · один шаг</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Было</span>
<div class="math-display worked-math" data-tex="v_{passes} = (0{,}0680,\ 0{,}1700,\ -0{,}1090)"></div>
</div>
<div class="worked-cell worked-result">
<span>Стало</span>
<div class="math-display worked-math" data-tex="v_{passes} = (0{,}0648,\ 0{,}1691,\ -0{,}1113)"></div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> аналитический
        градиент сверен с центральными разностями — расхождение 1,4·10⁻¹⁰, то есть
        выкладка выше действительно верна, а не просто правдоподобна.</p>
</div>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout-red">
<strong>Что здесь дорого.</strong> Матрица <code>grad U</code> плотная: на каждой
  паре меняются все <code>V</code> строк, потому что знаменатель softmax зависит
  от всех векторов сразу. Для словаря в сто тысяч слов и <code>N = 300</code> это
  тридцать миллионов обновлённых чисел на одну пару из миллиардов. Именно этот
  факт, а не какая-то теоретическая тонкость, убил полный softmax на практике.
</div>

<div class="callout">
<strong>Главная мысль части:</strong> градиент word2vec — это разность
  «предсказание минус правда», умноженная на противоположный вектор: ошибка,
  пришедшая от слова, толкает его контекстный вектор в сторону вектора центра
  и наоборот.
</div>

---

## Часть 5. CBOW: та же схема, вывернутая наизнанку

<p>
  В оригинальной работе 2013 года было предложено две архитектуры. Skip-gram
  предсказывает контекст по центру. <strong>CBOW</strong> — наоборот, центр по
  контексту. Матрицы те же, softmax тот же, различается ровно один шаг:
  входных слов теперь несколько, и их векторы усредняются.
</p>

<div class="math-display" data-tex="h = \frac{1}{C}\sum_{c \in \text{ctx}} v_c, \qquad \hat{y} = \mathrm{softmax}(U h), \qquad e = \hat{y} - y_{\text{центр}}"></div>

<p>
  Усреднение — не косметическая деталь. Оно означает, что модель видит контекст
  как <em>мешок</em>: «who the» и «the who» дают один и тот же вход. Порядок слов
  внутри окна теряется полностью, и это осознанный размен — за счёт него модель
  остаётся линейной и обучается на порядки быстрее полноценной языковой модели.
</p>

<p>Посмотрим пошагово на тот же пример, прочитанный в обратную сторону.</p>

<div class="stage" id="stageCb" tabindex="0">
<div class="stage-figure">
<svg aria-label="CBOW: усреднение векторов контекста и предсказание центрального слова" id="cb" role="img" viewbox="0 0 960 560">
<style>
    #cb { font-family: Helvetica, Arial, sans-serif; }
    #cb .cell { fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #cb .cellb{ fill: #F0F6FC; stroke: #3576C0; stroke-width: 1; }
    #cb .celly{ fill: #FFFBEB; stroke: #C29E08; stroke-width: 1; }
    #cb .cellg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1; }
    #cb .cellr{ fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1; }
    #cb .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #cb .neg  { font-size: 13px; fill: #C30B0A; text-anchor: middle; }
    #cb .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #cb .hdr  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #cb .cap  { font-size: 13px; fill: #5E5850; }
    #cb .lbl  { font-size: 14px; fill: #111111; }
    #cb .bg   { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #cb .bx   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #cb .pick { fill: none; stroke: #73B222; stroke-width: 2.4; }
    #cb .edge { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #cb .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="cb-arw" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="ctx">
<text class="cap" x="30" y="34">CBOW: на входе весь контекст сразу, на выходе — одно центральное слово</text>
<text class="wlbl" x="112" y="88">v_who</text>
<rect class="cellb" height="26" width="62" x="124" y="70"></rect>
<text class="num" x="155" y="88">0,098</text>
<rect class="cellb" height="26" width="62" x="186" y="70"></rect>
<text class="num" x="217" y="88">0,015</text>
<rect class="cellb" height="26" width="62" x="248" y="70"></rect>
<text class="num" x="279" y="88">0,096</text>
<text class="wlbl" x="112" y="124">v_the</text>
<rect class="cellb" height="26" width="62" x="124" y="106"></rect>
<text class="num" x="155" y="124">0,168</text>
<rect class="cellb" height="26" width="62" x="186" y="106"></rect>
<text class="num" x="217" y="124">−0,060</text>
<rect class="cellb" height="26" width="62" x="248" y="106"></rect>
<text class="num" x="279" y="124">−0,058</text>
</g>
<g data-key="mean">
<text class="cap" x="124" y="152">складываем и делим на C = 2</text>
<line class="edge" marker-end="url(#cb-arw)" x1="217" x2="217" y1="158" y2="164"></line>
</g>
<g data-key="hh">
<text class="wlbl" x="112" y="188">h</text>
<rect class="celly" height="26" width="62" x="124" y="170"></rect>
<text class="num" x="155" y="188">0,1330</text>
<rect class="celly" height="26" width="62" x="186" y="170"></rect>
<text class="num" x="217" y="188">−0,0225</text>
<rect class="celly" height="26" width="62" x="248" y="170"></rect>
<text class="num" x="279" y="188">0,0190</text>
<text class="cap" x="124" y="216">контекст схлопнулся в одну точку</text>
<line class="edge" marker-end="url(#cb-arw)" x1="320" x2="410" y1="183" y2="183"></line>
</g>
<g data-key="ub">
<text class="hdr" x="560" y="62">U  (8 × 3)</text>
<text class="wlbl" x="468" y="88">man</text>
<rect class="cell" height="26" width="56" x="476" y="70"></rect>
<text class="num" x="504" y="88">0,192</text>
<rect class="cell" height="26" width="56" x="532" y="70"></rect>
<text class="num" x="560" y="88">0,176</text>
<rect class="cell" height="26" width="56" x="588" y="70"></rect>
<text class="num" x="616" y="88">0,012</text>
<text class="wlbl" x="468" y="114">passes</text>
<rect class="cell" height="26" width="56" x="476" y="96"></rect>
<text class="num" x="504" y="114">0,070</text>
<rect class="cell" height="26" width="56" x="532" y="96"></rect>
<text class="num" x="560" y="114">0,061</text>
<rect class="cell" height="26" width="56" x="588" y="96"></rect>
<text class="num" x="616" y="114">−0,046</text>
<text class="wlbl" x="468" y="140">sentence</text>
<rect class="cell" height="26" width="56" x="476" y="122"></rect>
<text class="num" x="504" y="140">−0,066</text>
<rect class="cell" height="26" width="56" x="532" y="122"></rect>
<text class="num" x="560" y="140">0,117</text>
<rect class="cell" height="26" width="56" x="588" y="122"></rect>
<text class="num" x="616" y="140">0,083</text>
<text class="wlbl" x="468" y="166">should</text>
<rect class="cell" height="26" width="56" x="476" y="148"></rect>
<text class="num" x="504" y="166">0,014</text>
<rect class="cell" height="26" width="56" x="532" y="148"></rect>
<text class="num" x="560" y="166">0,006</text>
<rect class="cell" height="26" width="56" x="588" y="148"></rect>
<text class="num" x="616" y="166">−0,044</text>
<text class="wlbl" x="468" y="192">swing</text>
<rect class="cell" height="26" width="56" x="476" y="174"></rect>
<text class="num" x="504" y="192">−0,012</text>
<rect class="cell" height="26" width="56" x="532" y="174"></rect>
<text class="num" x="560" y="192">0,067</text>
<rect class="cell" height="26" width="56" x="588" y="174"></rect>
<text class="num" x="616" y="192">0,147</text>
<text class="wlbl" x="468" y="218">sword</text>
<rect class="cell" height="26" width="56" x="476" y="200"></rect>
<text class="num" x="504" y="218">0,013</text>
<rect class="cell" height="26" width="56" x="532" y="200"></rect>
<text class="num" x="560" y="218">0,111</text>
<rect class="cell" height="26" width="56" x="588" y="200"></rect>
<text class="num" x="616" y="218">−0,097</text>
<text class="wlbl" x="468" y="244">the</text>
<rect class="cell" height="26" width="56" x="476" y="226"></rect>
<text class="num" x="504" y="244">0,016</text>
<rect class="cell" height="26" width="56" x="532" y="226"></rect>
<text class="num" x="560" y="244">0,175</text>
<rect class="cell" height="26" width="56" x="588" y="226"></rect>
<text class="num" x="616" y="244">−0,198</text>
<text class="wlbl" x="468" y="270">who</text>
<rect class="cell" height="26" width="56" x="476" y="252"></rect>
<text class="num" x="504" y="270">−0,028</text>
<rect class="cell" height="26" width="56" x="532" y="252"></rect>
<text class="num" x="560" y="270">−0,016</text>
<rect class="cell" height="26" width="56" x="588" y="252"></rect>
<text class="num" x="616" y="270">0,148</text>
</g>
<g data-key="pp">
<text class="hdr" x="697" y="62">ŷ</text>
<rect class="cellg" height="26" width="70" x="662" y="70"></rect>
<text class="num" x="697" y="88">0,1276</text>
<rect class="cellg" height="26" width="70" x="662" y="96"></rect>
<text class="num" x="697" y="114">0,1257</text>
<rect class="cellg" height="26" width="70" x="662" y="122"></rect>
<text class="num" x="697" y="140">0,1236</text>
<rect class="cellg" height="26" width="70" x="662" y="148"></rect>
<text class="num" x="697" y="166">0,1249</text>
<rect class="cellg" height="26" width="70" x="662" y="174"></rect>
<text class="num" x="697" y="192">0,1248</text>
<rect class="cellg" height="26" width="70" x="662" y="200"></rect>
<text class="num" x="697" y="218">0,1245</text>
<rect class="cellg" height="26" width="70" x="662" y="226"></rect>
<text class="num" x="697" y="244">0,1241</text>
<rect class="cellg" height="26" width="70" x="662" y="252"></rect>
<text class="num" x="697" y="270">0,1248</text>
</g>
<g data-key="yy">
<text class="hdr" x="766" y="62">y</text>
<rect class="cell" height="26" width="48" x="742" y="70"></rect>
<text class="num" x="766" y="88">0</text>
<rect class="cellg" height="26" width="48" x="742" y="96"></rect>
<text class="num" x="766" y="114">1</text>
<rect class="cell" height="26" width="48" x="742" y="122"></rect>
<text class="num" x="766" y="140">0</text>
<rect class="cell" height="26" width="48" x="742" y="148"></rect>
<text class="num" x="766" y="166">0</text>
<rect class="cell" height="26" width="48" x="742" y="174"></rect>
<text class="num" x="766" y="192">0</text>
<rect class="cell" height="26" width="48" x="742" y="200"></rect>
<text class="num" x="766" y="218">0</text>
<rect class="cell" height="26" width="48" x="742" y="226"></rect>
<text class="num" x="766" y="244">0</text>
<rect class="cell" height="26" width="48" x="742" y="252"></rect>
<text class="num" x="766" y="270">0</text>
</g>
<g data-key="err">
<text class="hdr" x="836" y="62">e = ŷ − y</text>
<rect class="cell" height="26" width="76" x="798" y="70"></rect>
<text class="num" x="836" y="88">0,1276</text>
<rect class="cellr" height="26" width="76" x="798" y="96"></rect>
<text class="neg" x="836" y="114">−0,8743</text>
<rect class="cell" height="26" width="76" x="798" y="122"></rect>
<text class="num" x="836" y="140">0,1236</text>
<rect class="cell" height="26" width="76" x="798" y="148"></rect>
<text class="num" x="836" y="166">0,1249</text>
<rect class="cell" height="26" width="76" x="798" y="174"></rect>
<text class="num" x="836" y="192">0,1248</text>
<rect class="cell" height="26" width="76" x="798" y="200"></rect>
<text class="num" x="836" y="218">0,1245</text>
<rect class="cell" height="26" width="76" x="798" y="226"></rect>
<text class="num" x="836" y="244">0,1241</text>
<rect class="cell" height="26" width="76" x="798" y="252"></rect>
<text class="num" x="836" y="270">0,1248</text>
<text class="cap" x="662" y="296">ошибка одна: цель ровно одна</text>
</g>
<g data-key="fh">
<rect class="bx" height="70" rx="8" width="470" x="40" y="310"></rect>
<foreignobject height="46" width="446" x="52" y="320">
<div class="svg-math svg-math-md" data-tex="h = \frac{1}{C}\sum_{c \in \text{ctx}} v_c" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="fg">
<rect class="bg" height="118" rx="8" width="470" x="40" y="392"></rect>
<foreignobject height="46" width="446" x="52" y="400">
<div class="svg-math svg-math-md" data-tex="\frac{\partial J}{\partial v_c} = \frac{1}{C}\,U^{\top} e = (-0{,}0223,\ 0{,}0131,\ 0{,}0233)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="52" y="470">одна и та же поправка приходит в каждую строку контекста:</text>
<text class="lbl" x="52" y="492">v_who: 0,0980 → 0,0991      v_the: 0,1680 → 0,1691</text>
</g>
<g data-key="cmp">
<rect class="bx" height="200" rx="8" width="390" x="540" y="310"></rect>
<text class="lbl" x="556" y="336">skip-gram против CBOW</text>
<text class="cap" x="556" y="364">skip-gram: 1 вход → C целей, C ошибок,</text>
<text class="cap" x="556" y="384">меняется строка центра</text>
<text class="cap" x="556" y="412">CBOW: C входов → 1 цель, 1 ошибка,</text>
<text class="cap" x="556" y="432">меняются C строк контекста</text>
<text class="cap" x="556" y="464">одно окно даёт skip-gram больше обновлений,</text>
<text class="cap" x="556" y="484">поэтому он лучше на редких словах</text>
</g>
<text class="legend" x="30" y="545">синий — вход · жёлтый — скрытый слой · зелёный — предсказание и правильный ответ · красный — отрицательная компонента ошибки</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="ctx" data-on="ctx">
<div class="step-kicker">Шаг 1 · вход</div>
<h4>На входе строки всех контекстных слов</h4>
<p>То же окно, что и раньше: центр «passes», контекст «who» и «the».
      Только теперь контекст — это вход, а центр станет целью.</p>
</div>
<div class="step-panel" data-focus="hh" data-on="ctx mean hh">
<div class="step-kicker">Шаг 2 · усреднение</div>
<h4>Bag-of-words: порядок слов теряется</h4>
<p>Складываем векторы контекста и делим на их число. Слово «continuous
      bag-of-words» в названии означает ровно это: мешок, из которого выпал
      порядок. Поменяйте «who» и «the» местами — <code>h</code> не изменится.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · первая координата</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">h₁</div>
<div class="math-display worked-trace-math" data-tex="\tfrac{1}{2}\,(0{,}098 + 0{,}168) = 0{,}1330"></div>
<div class="worked-trace-note">среднее двух строк W_in</div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> скрытый слой
        по-прежнему имеет форму (1×3) независимо от того, два в окне слова или
        двадцать — размер входа на архитектуру не влияет.</p>
</div>
</div>
<div class="step-panel" data-focus="ub" data-on="ctx mean hh ub">
<div class="step-kicker">Шаг 3 · второй слой</div>
<h4>Дальше всё в точности как в skip-gram</h4>
<p>Та же матрица <code>U</code>, те же скалярные произведения, тот же
      softmax по всему словарю. Разница между двумя архитектурами вся
      уместилась в одном предыдущем шаге.</p>
</div>
<div class="step-panel" data-focus="pp" data-on="ctx hh ub pp">
<div class="step-kicker">Шаг 4 · предсказание</div>
<h4>Распределение по словарю</h4>
<p>Снова почти равномерное — веса те же самые, необученные. Потеря этого
      примера равна −log 0,1257 = 2,0738.</p>
</div>
<div class="step-panel" data-focus="err" data-on="ctx hh ub pp yy err">
<div class="step-kicker">Шаг 5 · ошибка</div>
<h4>Одна цель — один вектор ошибки</h4>
<p>В skip-gram ошибок было две и они складывались. Здесь цель одна, и
      суммировать нечего. Отрицательная компонента стоит в строке «passes».</p>
</div>
<div class="step-panel" data-focus="fg" data-on="hh err fh fg">
<div class="step-kicker">Шаг 6 · градиент</div>
<h4>Поправка делится между словами контекста</h4>
<p>Так как <code>h</code> — среднее, производная по каждому
      <code>v_c</code> получает множитель <code>1/C</code>. Один и тот же
      вектор поправки уходит во все строки контекста; строка центра при этом
      не трогается вообще.</p>
</div>
<div class="step-panel" data-focus="cmp" data-on="fh fg cmp">
<div class="step-kicker">Шаг 7 · сравнение</div>
<h4>Что выбирать на практике</h4>
<p>CBOW усредняет контекст и потому сглаживает шум — он быстрее и лучше
      работает на частых словах. Skip-gram делает из одного окна несколько
      независимых примеров и потому вытягивает редкие слова; на больших
      корпусах чаще берут именно его.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout-yellow">
<strong>Деталь реализации.</strong> Делить на <code>C</code> или просто
  складывать — вопрос не только масштаба. При сумме длина <code>h</code> растёт
  вместе с размером окна, и логиты у широких окон становятся больше, а
  распределение — острее. Оригинальная реализация усредняет; если в чужом коде
  вы видите сумму, проверьте, не компенсирован ли этот эффект где-то ещё в
  скорости обучения.
</div>

<div class="callout">
<strong>Главная мысль части:</strong> CBOW и skip-gram — это одна и та же
  двухматричная модель, отличающаяся только тем, с какой стороны окна стоит
  вход; из-за этого в CBOW обновляются векторы контекста, а в skip-gram —
  вектор центра.
</div>

---

## Часть 6. Две архитектуры рядом: задача и размерности

<p>
  Мы прошли обе модели по отдельности. Теперь стоит поставить их рядом и
  разобраться, чем они на самом деле различаются, — потому что различие меньше,
  чем кажется по картинкам в статьях.
</p>

<p>
  Обе архитектуры — это одна и та же цепочка: слой длиной со словарь, узкое
  место шириной <code>N</code>, снова слой длиной со словарь. Нелинейности нет
  нигде, кроме финального softmax. Различается только одно: на какой стороне
  окна стоит одиночное слово, а на какой — все остальные.
</p>

<p>Посмотрим пошагово, какую задачу решает каждая из них.</p>

<div class="stage" id="stageAr" tabindex="0">
<div class="stage-figure">
<svg aria-label="CBOW и skip-gram рядом: какие задачи решает каждая архитектура" id="ar" role="img" viewbox="0 0 960 520">
<style>
    #ar { font-family: Helvetica, Arial, sans-serif; }
    #ar .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ar .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ar .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ar .hdr { font-size: 13px; fill: #5E5850; text-anchor: middle; letter-spacing: .08em; }
    #ar .lbl { font-size: 14px; fill: #111111; }
    #ar .lble{ font-size: 14px; fill: #111111; text-anchor: end; }
    #ar .lblm{ font-size: 14px; fill: #111111; text-anchor: middle; }
    #ar .ttl { font-size: 18px; fill: #111111; font-weight: bold; text-anchor: middle; }
    #ar .cap { font-size: 13px; fill: #5E5850; }
    #ar .capm{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #ar .edge{ stroke: #5E5850; stroke-width: 1.3; fill: none; }
    #ar .sep { stroke: #E0DDD3; stroke-width: 1.4; }
    #ar .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="ar-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="hdr">
<line class="sep" x1="480" x2="480" y1="30" y2="430"></line>
<text class="hdr" x="122" y="42">ВХОД</text>
<text class="hdr" x="262" y="42">ПРОЕКЦИЯ</text>
<text class="hdr" x="392" y="42">ВЫХОД</text>
<text class="hdr" x="562" y="42">ВХОД</text>
<text class="hdr" x="692" y="42">ПРОЕКЦИЯ</text>
<text class="hdr" x="822" y="42">ВЫХОД</text>
<text class="ttl" x="245" y="424">CBOW</text>
<text class="ttl" x="715" y="424">Skip-gram</text>
</g>
<g data-key="cbin">
<rect class="bx" height="56" rx="5" width="44" x="100" y="70"></rect>
<text class="lble" x="92" y="104">w(t−2)</text>
<rect class="bx" height="56" rx="5" width="44" x="100" y="150"></rect>
<text class="lble" x="92" y="184">w(t−1)</text>
<rect class="bx" height="56" rx="5" width="44" x="100" y="250"></rect>
<text class="lble" x="92" y="284">w(t+1)</text>
<rect class="bx" height="56" rx="5" width="44" x="100" y="330"></rect>
<text class="lble" x="92" y="364">w(t+2)</text>
<text class="capm" x="122" y="404">C слов контекста</text>
</g>
<g data-key="cbsum">
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="98" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="178" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="278" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="358" y2="228"></line>
<rect class="by" height="56" rx="5" width="44" x="240" y="200"></rect>
<text class="capm" x="262" y="192">СУММА</text>
<text class="capm" x="262" y="278">одна точка</text>
</g>
<g data-key="cbout">
<line class="edge" marker-end="url(#ar-arw)" x1="286" x2="364" y1="228" y2="228"></line>
<rect class="bg" height="56" rx="5" width="44" x="370" y="200"></rect>
<text class="lbl" x="422" y="232">w(t)</text>
<text class="capm" x="392" y="278">один центр</text>
</g>
<g data-key="sgin">
<rect class="bx" height="56" rx="5" width="44" x="540" y="200"></rect>
<text class="lble" x="532" y="232">w(t)</text>
<text class="capm" x="562" y="278">один центр</text>
</g>
<g data-key="sgproj">
<line class="edge" marker-end="url(#ar-arw)" x1="586" x2="664" y1="228" y2="228"></line>
<rect class="by" height="56" rx="5" width="44" x="670" y="200"></rect>
<text class="capm" x="692" y="278">его же вектор</text>
</g>
<g data-key="sgout">
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="98"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="70"></rect>
<text class="lbl" x="852" y="104">w(t−2)</text>
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="178"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="150"></rect>
<text class="lbl" x="852" y="184">w(t−1)</text>
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="278"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="250"></rect>
<text class="lbl" x="852" y="284">w(t+1)</text>
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="358"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="330"></rect>
<text class="lbl" x="852" y="364">w(t+2)</text>
<text class="capm" x="822" y="404">C позиций контекста</text>
</g>
<g data-key="ftask">
<foreignobject height="44" width="430" x="30" y="440">
<div class="svg-math svg-math-sm" data-tex="P(w_t \mid w_{t-2}, w_{t-1}, w_{t+1}, w_{t+2})" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<foreignobject height="44" width="430" x="500" y="440">
<div class="svg-math svg-math-sm" data-tex="\prod_{j \ne 0} P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<text class="legend" x="30" y="508">синий — то, что подаётся на вход · жёлтый — проекция (скрытый слой) · зелёный — то, что предсказывается</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="cbin" data-on="hdr cbin">
<div class="step-kicker">Шаг 1 · CBOW, вход</div>
<h4>Слева на входе стоит всё окно сразу</h4>
<p>Четыре соседних слова подаются одновременно. Центрального слова среди
      них нет — оно как раз и есть то, что нужно угадать.</p>
</div>
<div class="step-panel" data-focus="cbsum" data-on="hdr cbin cbsum">
<div class="step-kicker">Шаг 2 · CBOW, проекция</div>
<h4>Все входы схлопываются в одну точку</h4>
<p>Векторы контекста складываются (в оригинальной реализации —
      усредняются) в один вектор длины N. Порядок слов при этом теряется
      безвозвратно: отсюда «bag of words» в названии.</p>
</div>
<div class="step-panel" data-focus="cbout" data-on="hdr cbin cbsum cbout">
<div class="step-kicker">Шаг 3 · CBOW, выход</div>
<h4>Выход один: распределение по словарю для центра</h4>
<p>Одно окно даёт CBOW ровно один обучающий пример, каким бы широким оно
      ни было. Ошибка тоже одна, и градиент от неё делится между всеми словами
      контекста.</p>
</div>
<div class="step-panel" data-focus="sgin" data-on="hdr cbin cbsum cbout sgin">
<div class="step-kicker">Шаг 4 · skip-gram, вход</div>
<h4>Справа всё зеркально: на входе одно слово</h4>
<p>Skip-gram получает центральное слово и должен восстановить окружение.
      Никакого суммирования на входе нет, потому что суммировать нечего.</p>
</div>
<div class="step-panel" data-focus="sgproj" data-on="hdr cbin cbsum cbout sgin sgproj">
<div class="step-kicker">Шаг 5 · skip-gram, проекция</div>
<h4>Проекция — это просто строка матрицы</h4>
<p>Тот же скрытый слой длины N, но здесь он равен вектору одного
      конкретного слова, а не среднему нескольких. Именно этот вектор потом и
      используют как эмбеддинг.</p>
</div>
<div class="step-panel" data-focus="sgout" data-on="hdr cbin cbsum cbout sgin sgproj sgout">
<div class="step-kicker">Шаг 6 · skip-gram, выход</div>
<h4>Выходов столько, сколько позиций в окне</h4>
<p>Важная тонкость: все C выходов используют одну и ту же матрицу и дают
      одно и то же распределение. Модель не различает позиции — она просто
      сравнивает один и тот же прогноз с C разными правильными ответами. Значит,
      одно окно даёт C обучающих примеров вместо одного.</p>
</div>
<div class="step-panel" data-focus="ftask" data-on="hdr cbin cbout sgin sgout ftask">
<div class="step-kicker">Шаг 7 · две задачи</div>
<h4>Одно окно — два разных вопроса к нему</h4>
<p>CBOW спрашивает «какое слово пропущено в середине», skip-gram —
      «что стоит вокруг этого слова». Обе задачи решаются одной и той же
      двухматричной сетью; различие целиком в том, с какой стороны окна
      находится вход.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout-blue">
<strong>Чего нет на классической картинке.</strong> В схеме skip-gram обычно
  рисуют <code>C</code> отдельных выходных слоёв, и это вводит в заблуждение:
  выглядит так, будто модель предсказывает разные распределения для разных
  позиций. На самом деле выходной слой один, матрица одна и распределение одно —
  просто его сравнивают с <code>C</code> правильными ответами по очереди.
  Skip-gram не знает, слева или справа стоял сосед, и с окном шириной 5 выдаёт
  для позиции <em>t−2</em> ровно то же самое, что для <em>t+1</em>.
</div>

### Теперь то же самое, но в размерностях

<p>
  Второй способ смотреть на эти схемы — через формы тензоров. Он полезнее для
  реализации: когда пишешь код, важно не то, «сколько стрелок», а какая матрица
  на какую умножается и что получится на выходе.
</p>

<div class="tbl-scroll"><table class="shape-table">
<tr><th>Объект</th><th>Форма</th><th>В нашем примере</th><th>Что меняется между архитектурами</th></tr>
<tr><td><code>W_in</code></td><td>(V, N)</td><td>(8, 3)</td><td>ничего</td></tr>
<tr><td><code>U</code></td><td>(V, N)</td><td>(8, 3)</td><td>ничего</td></tr>
<tr><td><code>h</code></td><td>(1, N)</td><td>(1, 3)</td><td>строка или среднее C строк</td></tr>
<tr><td><code>ŷ</code></td><td>(1, V)</td><td>(1, 8)</td><td>ничего</td></tr>
<tr><td>входов</td><td>—</td><td>1 или 2</td><td>skip-gram 1, CBOW C</td></tr>
<tr><td>целей</td><td>—</td><td>2 или 1</td><td>skip-gram C, CBOW 1</td></tr>
</table></div>

<p>Посмотрим пошагово, где какая форма живёт.</p>

<div class="stage" id="stageDm" tabindex="0">
<div class="stage-figure">
<svg aria-label="Размерности слоёв и матриц в skip-gram и CBOW" id="dm" role="img" viewbox="0 0 960 600">
<style>
    #dm { font-family: Helvetica, Arial, sans-serif; }
    #dm .lay  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #dm .layg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #dm .layy { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #dm .node { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1; }
    #dm .mat  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #dm .lblm { font-size: 15px; fill: #111111; text-anchor: middle; }
    #dm .shp  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #dm .cap  { font-size: 13px; fill: #5E5850; }
    #dm .lbl  { font-size: 14px; fill: #111111; }
    #dm .ttl  { font-size: 16px; fill: #111111; font-weight: bold; }
    #dm .edge { stroke: #5E5850; stroke-width: 1.3; fill: none; }
    #dm .sep  { stroke: #E0DDD3; stroke-width: 1.4; }
    #dm .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="dm-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="sgin">
<text class="ttl" x="30" y="52">skip-gram: один вход, C целей</text>
<rect class="lay" height="120" rx="4" width="28" x="180" y="80"></rect>
<circle class="node" cx="194" cy="88" r="4"></circle>
<circle class="node" cx="194" cy="102" r="4"></circle>
<circle class="node" cx="194" cy="118" r="4"></circle>
<circle class="node" cx="194" cy="132" r="4"></circle>
<circle class="node" cx="194" cy="148" r="4"></circle>
<circle class="node" cx="194" cy="162" r="4"></circle>
<circle class="node" cx="194" cy="178" r="4"></circle>
<circle class="node" cx="194" cy="192" r="4"></circle>
<text class="lblm" x="194" y="72">x</text>
<text class="shp" x="194" y="216">(1 × 8)</text>
<text class="cap" text-anchor="middle" x="194" y="236">one-hot</text>
</g>
<g data-key="sgw">
<polygon class="mat" points="208,80 320,110 320,170 208,200"></polygon>
<text class="lblm" x="264" y="134">W_in</text>
<text class="shp" x="264" y="154">(8 × 3)</text>
</g>
<g data-key="sgh">
<rect class="layy" height="60" rx="4" width="28" x="320" y="110"></rect>
<circle class="node" cx="334" cy="120" r="4"></circle>
<circle class="node" cx="334" cy="140" r="4"></circle>
<circle class="node" cx="334" cy="160" r="4"></circle>
<text class="lblm" x="334" y="102">h</text>
<text class="shp" x="334" y="192">(1 × 3)</text>
</g>
<g data-key="sgu">
<polygon class="mat" points="348,110 460,80 460,200 348,170"></polygon>
<text class="lblm" x="404" y="134">Uᵀ</text>
<text class="shp" x="404" y="154">(3 × 8)</text>
</g>
<g data-key="sgy">
<rect class="layg" height="120" rx="4" width="28" x="460" y="80"></rect>
<circle class="node" cx="474" cy="88" r="4"></circle>
<circle class="node" cx="474" cy="102" r="4"></circle>
<circle class="node" cx="474" cy="118" r="4"></circle>
<circle class="node" cx="474" cy="132" r="4"></circle>
<circle class="node" cx="474" cy="148" r="4"></circle>
<circle class="node" cx="474" cy="162" r="4"></circle>
<circle class="node" cx="474" cy="178" r="4"></circle>
<circle class="node" cx="474" cy="192" r="4"></circle>
<text class="lblm" x="474" y="72">ŷ</text>
<text class="shp" x="474" y="216">(1 × 8)</text>
</g>
<g data-key="sgt">
<line class="edge" marker-end="url(#dm-arw)" x1="490" x2="552" y1="120" y2="104"></line>
<line class="edge" marker-end="url(#dm-arw)" x1="490" x2="552" y1="160" y2="176"></line>
<rect class="lay" height="52" rx="4" width="28" x="556" y="78"></rect>
<circle class="node" cx="570" cy="81" r="4"></circle>
<circle class="node" cx="570" cy="88" r="4"></circle>
<circle class="node" cx="570" cy="94" r="4"></circle>
<circle class="node" cx="570" cy="101" r="4"></circle>
<circle class="node" cx="570" cy="107" r="4"></circle>
<circle class="node" cx="570" cy="114" r="4"></circle>
<circle class="node" cx="570" cy="120" r="4"></circle>
<circle class="node" cx="570" cy="127" r="4"></circle>
<rect class="lay" height="52" rx="4" width="28" x="556" y="150"></rect>
<circle class="node" cx="570" cy="153" r="4"></circle>
<circle class="node" cx="570" cy="160" r="4"></circle>
<circle class="node" cx="570" cy="166" r="4"></circle>
<circle class="node" cx="570" cy="173" r="4"></circle>
<circle class="node" cx="570" cy="179" r="4"></circle>
<circle class="node" cx="570" cy="186" r="4"></circle>
<circle class="node" cx="570" cy="192" r="4"></circle>
<circle class="node" cx="570" cy="199" r="4"></circle>
<text class="lbl" x="592" y="108">y для «who»</text>
<text class="lbl" x="592" y="180">y для «the»</text>
<text class="cap" x="592" y="212">C = 2 цели, ошибки складываются</text>
</g>
<g data-key="sgtbl">
<text class="cap" x="30" y="90">x       (1 × V)</text>
<text class="cap" x="30" y="112">W_in    (V × N)</text>
<text class="cap" x="30" y="134">h       (1 × N)</text>
<text class="cap" x="30" y="156">Uᵀ      (N × V)</text>
<text class="cap" x="30" y="178">ŷ       (1 × V)</text>
<text class="cap" x="30" y="200">целей   C</text>
</g>
<line class="sep" x1="30" x2="930" y1="270" y2="270"></line>
<g data-key="cbin">
<text class="ttl" x="30" y="302">CBOW: C входов, одна цель</text>
<rect class="lay" height="90" rx="4" width="28" x="60" y="330"></rect>
<circle class="node" cx="74" cy="336" r="4"></circle>
<circle class="node" cx="74" cy="347" r="4"></circle>
<circle class="node" cx="74" cy="358" r="4"></circle>
<circle class="node" cx="74" cy="369" r="4"></circle>
<circle class="node" cx="74" cy="381" r="4"></circle>
<circle class="node" cx="74" cy="392" r="4"></circle>
<circle class="node" cx="74" cy="403" r="4"></circle>
<circle class="node" cx="74" cy="414" r="4"></circle>
<rect class="lay" height="90" rx="4" width="28" x="60" y="450"></rect>
<circle class="node" cx="74" cy="456" r="4"></circle>
<circle class="node" cx="74" cy="467" r="4"></circle>
<circle class="node" cx="74" cy="478" r="4"></circle>
<circle class="node" cx="74" cy="489" r="4"></circle>
<circle class="node" cx="74" cy="501" r="4"></circle>
<circle class="node" cx="74" cy="512" r="4"></circle>
<circle class="node" cx="74" cy="523" r="4"></circle>
<circle class="node" cx="74" cy="534" r="4"></circle>
<text class="lblm" x="74" y="322">x для «who»</text>
<text class="lblm" x="74" y="442">x для «the»</text>
</g>
<g data-key="cbavg">
<line class="edge" marker-end="url(#dm-arw)" x1="88" x2="128" y1="375" y2="424"></line>
<line class="edge" marker-end="url(#dm-arw)" x1="88" x2="128" y1="495" y2="446"></line>
<circle class="layy" cx="150" cy="435" r="20"></circle>
<text class="lblm" x="150" y="440">Σ/C</text>
<line class="edge" marker-end="url(#dm-arw)" x1="170" x2="196" y1="435" y2="435"></line>
<rect class="lay" height="120" rx="4" width="28" x="200" y="375"></rect>
<circle class="node" cx="214" cy="382" r="4"></circle>
<circle class="node" cx="214" cy="398" r="4"></circle>
<circle class="node" cx="214" cy="412" r="4"></circle>
<circle class="node" cx="214" cy="428" r="4"></circle>
<circle class="node" cx="214" cy="442" r="4"></circle>
<circle class="node" cx="214" cy="458" r="4"></circle>
<circle class="node" cx="214" cy="472" r="4"></circle>
<circle class="node" cx="214" cy="488" r="4"></circle>
<text class="lblm" x="214" y="367">усреднённый вход</text>
<text class="shp" x="214" y="511">(1 × 8)</text>
</g>
<g data-key="cbw">
<polygon class="mat" points="228,375 340,405 340,465 228,495"></polygon>
<text class="lblm" x="284" y="429">W_in</text>
<text class="shp" x="284" y="449">(8 × 3)</text>
<rect class="layy" height="60" rx="4" width="28" x="340" y="405"></rect>
<circle class="node" cx="354" cy="415" r="4"></circle>
<circle class="node" cx="354" cy="435" r="4"></circle>
<circle class="node" cx="354" cy="455" r="4"></circle>
<text class="lblm" x="354" y="397">h</text>
<text class="shp" x="354" y="487">(1 × 3)</text>
</g>
<g data-key="cby">
<polygon class="mat" points="368,405 480,375 480,495 368,465"></polygon>
<text class="lblm" x="424" y="429">Uᵀ</text>
<text class="shp" x="424" y="449">(3 × 8)</text>
<rect class="layg" height="120" rx="4" width="28" x="480" y="375"></rect>
<circle class="node" cx="494" cy="382" r="4"></circle>
<circle class="node" cx="494" cy="398" r="4"></circle>
<circle class="node" cx="494" cy="412" r="4"></circle>
<circle class="node" cx="494" cy="428" r="4"></circle>
<circle class="node" cx="494" cy="442" r="4"></circle>
<circle class="node" cx="494" cy="458" r="4"></circle>
<circle class="node" cx="494" cy="472" r="4"></circle>
<circle class="node" cx="494" cy="488" r="4"></circle>
<text class="lblm" x="494" y="367">ŷ</text>
<text class="shp" x="494" y="511">(1 × 8)</text>
<line class="edge" marker-end="url(#dm-arw)" x1="510" x2="552" y1="435" y2="435"></line>
<rect class="lay" height="60" rx="4" width="28" x="556" y="405"></rect>
<circle class="node" cx="570" cy="409" r="4"></circle>
<circle class="node" cx="570" cy="416" r="4"></circle>
<circle class="node" cx="570" cy="424" r="4"></circle>
<circle class="node" cx="570" cy="431" r="4"></circle>
<circle class="node" cx="570" cy="439" r="4"></circle>
<circle class="node" cx="570" cy="446" r="4"></circle>
<circle class="node" cx="570" cy="454" r="4"></circle>
<circle class="node" cx="570" cy="461" r="4"></circle>
<text class="lbl" x="592" y="440">y для «passes»</text>
<text class="cap" x="592" y="466">цель одна</text>
</g>
<g data-key="cbtbl">
<text class="cap" x="720" y="330">формы те же самые:</text>
<text class="cap" x="720" y="356">W_in (V × N), Uᵀ (N × V)</text>
<text class="cap" x="720" y="376">h (1 × N), ŷ (1 × V)</text>
<text class="cap" x="720" y="404">различие только в счётчиках:</text>
<text class="cap" x="720" y="428">skip-gram — 1 вход, C целей</text>
<text class="cap" x="720" y="450">CBOW — C входов, 1 цель</text>
<text class="cap" x="720" y="478">размер окна на формы не влияет:</text>
<text class="cap" x="720" y="498">C схлопывается ещё до матриц</text>
</g>
<text class="legend" x="30" y="580">синий — данные (вход и правильные ответы) · жёлтый — параметры и скрытый слой · зелёный — предсказание</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="sgin" data-on="sgin sgtbl">
<div class="step-kicker">Шаг 1 · вход</div>
<h4>Слой входа имеет длину словаря</h4>
<p>Восемь кружков — восемь слов словаря, из них горит один. В настоящей
      модели этот столбик был бы длиной в сто тысяч, и именно поэтому его
      никогда не создают в памяти: вместо умножения делают обращение по
      индексу.</p>
</div>
<div class="step-panel" data-focus="sgw" data-on="sgin sgw sgtbl">
<div class="step-kicker">Шаг 2 · первая матрица</div>
<h4>W_in сужает V до N</h4>
<p>Трапеция нарисована сужающейся не для красоты: матрица формы
      <code>(V × N)</code> переводит длинный разрежённый вектор в короткий
      плотный. Все векторы слов хранятся здесь, по строке на слово.</p>
</div>
<div class="step-panel" data-focus="sgh" data-on="sgin sgw sgh sgtbl">
<div class="step-kicker">Шаг 3 · скрытый слой</div>
<h4>Узкое место шириной N</h4>
<p>Три числа — это всё, что модель знает о слове. Ширина N задаётся
      руками и определяет, сколько независимых признаков поместится: в части 8
      мы увидим, что при N = 3 двум разным направлениям уже тесно.</p>
</div>
<div class="step-panel" data-focus="sgu" data-on="sgin sgw sgh sgu sgtbl">
<div class="step-kicker">Шаг 4 · вторая матрица</div>
<h4>Uᵀ разворачивает N обратно в V</h4>
<p>Форма зеркальна первой матрице, но это не транспонированная копия, а
      независимый набор параметров — второй вектор каждого слова. Именно
      здесь возникает вся вычислительная стоимость метода.</p>
</div>
<div class="step-panel" data-focus="sgy" data-on="sgin sgw sgh sgu sgy sgtbl">
<div class="step-kicker">Шаг 5 · выход</div>
<h4>Снова длина словаря, но уже вероятности</h4>
<p>Форма та же, что у входа, содержание противоположное: на входе был
      один единичный элемент и семь нулей, на выходе — восемь чисел, дающих в
      сумме единицу.</p>
</div>
<div class="step-panel" data-focus="sgt" data-on="sgin sgw sgh sgu sgy sgt sgtbl">
<div class="step-kicker">Шаг 6 · сколько целей</div>
<h4>Один прогноз сравнивается с C правильными ответами</h4>
<p>Второго прогноза не появляется: одно и то же <code>ŷ</code>
      сопоставляется отдельно с «who» и с «the», а ошибки складываются.
      Именно поэтому skip-gram извлекает из одного окна C примеров.</p>
</div>
<div class="step-panel" data-focus="cbavg" data-on="cbin cbavg cbw cby cbtbl">
<div class="step-kicker">Шаг 7 · CBOW снизу</div>
<h4>Формы не изменились ни одна</h4>
<p>C входов усредняются <em>до</em> первой матрицы, поэтому дальше по
      цепочке всё те же <code>(1 × V) → (V × N) → (1 × N) → (N × V) → (1 × V)</code>.
      Ширина окна не входит ни в одну форму — она влияет только на то, сколько
      строк получит поправку.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout-yellow">
<strong>Практическое следствие.</strong> Раз ширина окна не входит ни в одну
  форму, менять её можно без единой правки в коде модели — это параметр
  генератора данных, а не сети. То же и с размером корпуса. Единственное число,
  которое действительно меняет архитектуру, — <code>N</code>, и его выбирают
  между 100 и 300 по причинам, к которым мы вернёмся в части 9.
</div>

<div class="callout">
<strong>Главная мысль части:</strong> CBOW и skip-gram — не две модели, а два
  способа задать вопрос одной и той же сети; формы всех тензоров у них
  совпадают, а различаются только счётчики — сколько слов на входе и сколько
  правильных ответов на выходе.
</div>

---

## Часть 7. Что происходит за тысячи шагов

<p>
  Один шаг мы посчитали вручную. Теперь запустим их много: возьмём те же
  18 пар, будем проходить по ним в случайном порядке со скоростью обучения
  0,05 и посмотрим, куда придёт функция потерь.
</p>

<p>
  У этого эксперимента есть заранее известный ответ, и его полезно посчитать до
  запуска. Модель предсказывает распределение соседей; лучшее, что она может
  сделать, — воспроизвести настоящее распределение соседей в корпусе. Средняя
  потеря такого идеального предсказателя равна условной энтропии
</p>

<div class="math-display" data-tex="H(\text{контекст} \mid \text{центр}) = -\sum_{c} P(c) \sum_{o} P(o \mid c)\log P(o \mid c) = 0{,}9092"></div>

<p>
  Это дно. Никакая скорость обучения и никакое число эпох не опустят
  <code>J</code> ниже — если, конечно, у модели не хватит ёмкости запомнить корпус
  наизусть, чего при <code>N = 3</code> не случится.
</p>

<p>Посмотрим пошагово, как выглядит обучение и что осталось внутри векторов.</p>

<div class="stage" id="stageTr" tabindex="0">
<div class="stage-figure">
<svg aria-label="Кривая обучения на корпусе из десяти слов и сравнение выученного распределения с эмпирическим" id="tr" role="img" viewbox="0 0 960 500">
<style>
    #tr { font-family: Helvetica, Arial, sans-serif; }
    #tr .ax   { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #tr .tick { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #tr .tickc{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #tr .cap  { font-size: 13px; fill: #5E5850; }
    #tr .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #tr .lbl  { font-size: 14px; fill: #111111; }
    #tr .red  { font-size: 13px; fill: #C30B0A; }
    #tr .grn  { font-size: 13px; fill: #5E8F1A; }
    #tr .curve{ fill: none; stroke: #C30B0A; stroke-width: 2.4; }
    #tr .dot  { fill: #C30B0A; }
    #tr .dash { stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 6 5; fill: none; }
    #tr .dashg{ stroke: #73B222; stroke-width: 1.8; stroke-dasharray: 6 5; fill: none; }
    #tr .band { fill: none; stroke: #C29E08; stroke-width: 1.8; stroke-dasharray: 4 4; }
    #tr .barm { fill: #3576C0; }
    #tr .bare { fill: #73B222; }
    #tr .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #tr .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="axes">
<text class="cap" x="30" y="34">обучение skip-gram на корпусе из 18 пар, шаг 0,05, полный softmax</text>
<line class="ax" x1="90" x2="90" y1="60" y2="410"></line>
<line class="ax" x1="90" x2="550" y1="400" y2="400"></line>
<line class="ax" x1="84" x2="90" y1="400" y2="400"></line>
<text class="tick" x="78" y="404">0,8</text>
<line class="ax" x1="84" x2="90" y1="354" y2="354"></line>
<text class="tick" x="78" y="358">1,0</text>
<line class="ax" x1="84" x2="90" y1="263" y2="263"></line>
<text class="tick" x="78" y="267">1,4</text>
<line class="ax" x1="84" x2="90" y1="171" y2="171"></line>
<text class="tick" x="78" y="175">1,8</text>
<line class="ax" x1="84" x2="90" y1="80" y2="80"></line>
<text class="tick" x="78" y="84">2,2</text>
<line class="ax" x1="90" x2="90" y1="400" y2="406"></line>
<text class="tickc" x="90" y="422">0</text>
<line class="ax" x1="219" x2="219" y1="400" y2="406"></line>
<text class="tickc" x="219" y="422">10</text>
<line class="ax" x1="338" x2="338" y1="400" y2="406"></line>
<text class="tickc" x="338" y="422">100</text>
<line class="ax" x1="461" x2="461" y1="400" y2="406"></line>
<text class="tickc" x="461" y="422">1000</text>
<line class="ax" x1="520" x2="520" y1="400" y2="406"></line>
<text class="tickc" x="520" y="422">3000</text>
<text class="capm" x="315" y="446">эпоха, логарифмическая шкала</text>
<text class="capm" x="90" y="50">J</text>
</g>
<g data-key="start">
<line class="dash" x1="90" x2="550" y1="108" y2="108"></line>
<text class="cap" x="300" y="100">ln 8 = 2,0794 — модель, которая ничего не знает</text>
<circle class="dot" cx="90" cy="108" r="5"></circle>
<text class="red" x="100" y="130">старт: 2,0782</text>
</g>
<g data-key="curve">
<polyline class="curve" points="90,108 127,108 186,111 219,119 265,237 301,339 338,368 387,372 424,372 461,373 520,373"></polyline>
<circle class="dot" cx="90" cy="108" r="3.5"></circle>
<circle class="dot" cx="127" cy="108" r="3.5"></circle>
<circle class="dot" cx="186" cy="111" r="3.5"></circle>
<circle class="dot" cx="219" cy="119" r="3.5"></circle>
<circle class="dot" cx="265" cy="237" r="3.5"></circle>
<circle class="dot" cx="301" cy="339" r="3.5"></circle>
<circle class="dot" cx="338" cy="368" r="3.5"></circle>
<circle class="dot" cx="387" cy="372" r="3.5"></circle>
<circle class="dot" cx="424" cy="372" r="3.5"></circle>
<circle class="dot" cx="461" cy="373" r="3.5"></circle>
<circle class="dot" cx="520" cy="373" r="3.5"></circle>
<text class="red" x="228" y="200">эпохи 10–50: почти вся работа</text>
</g>
<g data-key="plateau">
<rect class="band" height="26" rx="6" width="228" x="326" y="356"></rect>
<text class="cap" x="326" y="348">полка: J = 0,9187 после 3000 эпох</text>
</g>
<g data-key="limit">
<line class="dashg" x1="90" x2="550" y1="375" y2="375"></line>
<text class="grn" x="100" y="394">условная энтропия корпуса 0,9092 — абсолютный предел</text>
</g>
<g data-key="bars">
<text class="lbl" x="610" y="56">что модель выучила про слово «the»</text>
<text class="cap" x="610" y="78">синий — модель, зелёный — доля в корпусе</text>
<text class="wlbl" x="676" y="114">man</text>
<rect class="barm" height="13" width="172" x="684" y="100"></rect>
<rect class="bare" height="13" width="180" x="684" y="114"></rect>
<text class="wlbl" x="676" y="150">passes</text>
<rect class="barm" height="13" width="170" x="684" y="136"></rect>
<rect class="bare" height="13" width="180" x="684" y="150"></rect>
<text class="wlbl" x="676" y="186">sentence</text>
<rect class="barm" height="13" width="189" x="684" y="172"></rect>
<rect class="bare" height="13" width="180" x="684" y="186"></rect>
<text class="wlbl" x="676" y="222">should</text>
<rect class="barm" height="13" width="2" x="684" y="208"></rect>
<rect class="bare" height="13" width="1" x="684" y="222"></rect>
<text class="wlbl" x="676" y="258">swing</text>
<rect class="barm" height="13" width="191" x="684" y="244"></rect>
<rect class="bare" height="13" width="180" x="684" y="258"></rect>
<text class="wlbl" x="676" y="294">sword</text>
<rect class="barm" height="13" width="175" x="684" y="280"></rect>
<rect class="bare" height="13" width="180" x="684" y="294"></rect>
<text class="wlbl" x="676" y="330">the</text>
<rect class="barm" height="13" width="1" x="684" y="316"></rect>
<rect class="bare" height="13" width="1" x="684" y="330"></rect>
<text class="wlbl" x="676" y="366">who</text>
<rect class="barm" height="13" width="1" x="684" y="352"></rect>
<rect class="bare" height="13" width="1" x="684" y="366"></rect>
<text class="cap" x="610" y="418">пять настоящих соседей получили по 0,19–0,21,</text>
<text class="cap" x="610" y="438">три остальных слова — от 0,0003 до 0,0099</text>
</g>
<g data-key="note" data-only="1">
<text class="red" x="30" y="470">побочный эффект: у «man» и «passes» множества соседей совпадают — {the, who} — и косинус их векторов стал 1,000000</text>
</g>
<text class="legend" x="30" y="490">красный — кривая потерь · зелёный — теоретический предел и эмпирика · синий — предсказание обученной модели</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="axes" data-on="axes">
<div class="step-kicker">Шаг 1 · что мерим</div>
<h4>По вертикали — средняя потеря на пару</h4>
<p>Одна эпоха — это один проход по всем 18 парам в случайном порядке.
      Горизонтальная ось логарифмическая, иначе интересная часть графика
      сжимается в левый край.</p>
</div>
<div class="step-panel" data-focus="start" data-on="axes start">
<div class="step-kicker">Шаг 2 · старт</div>
<h4>Необученная модель стоит ровно на ln V</h4>
<p>2,0782 против 2,0794 — совпадение до третьего знака. Так и должно
      быть: маленькие случайные веса дают почти нулевые логиты, а softmax от
      нулей — это равномерное распределение.</p>
</div>
<div class="step-panel" data-focus="curve" data-on="axes start curve">
<div class="step-kicker">Шаг 3 · падение</div>
<h4>Основное обучение происходит между 10-й и 50-й эпохой</h4>
<p>До десятой эпохи кривая почти горизонтальна: градиенты пропорциональны
      самим векторам, а те пока крошечные. Как только длины подрастают,
      обучение резко ускоряется.</p>
</div>
<div class="step-panel" data-focus="plateau" data-on="axes curve plateau">
<div class="step-kicker">Шаг 4 · полка</div>
<h4>После сотой эпохи почти ничего не меняется</h4>
<p>С 250-й по 3000-ю эпоху потеря падает с 0,9222 до 0,9182 — четыре
      тысячных за 2750 проходов. Модель упёрлась во что-то, и это «что-то»
      не связано ни с шагом обучения, ни с числом эпох.</p>
</div>
<div class="step-panel" data-focus="limit" data-on="axes curve plateau limit">
<div class="step-kicker">Шаг 5 · предел</div>
<h4>Упёрлась она в неопределённость самого языка</h4>
<p>У слова «the» в нашем корпусе пять разных соседей, каждый по одному
      разу. Лучшее, что может сделать модель, — раздать им по 1/5. Средняя
      потеря такого идеального предсказателя равна условной энтропии
      0,9092, и наши 0,9187 от неё почти неотличимы.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · сколько осталось недобрано</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Было в начале</span>
<div class="math-display worked-math" data-tex="J = 2{,}0782"></div>
</div>
<div class="worked-cell worked-result">
<span>Стало</span>
<div class="math-display worked-math" data-tex="J = 0{,}9187 \ \ (\text{предел } 0{,}9092)"></div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> из
        1,1690 доступного запаса модель забрала 1,1595 — 99,2 %. На таком
        крошечном корпусе три числа на слово легко описывают всё, что там
        есть.</p>
</div>
</div>
<div class="step-panel" data-focus="bars" data-on="axes curve limit bars">
<div class="step-kicker">Шаг 6 · что именно выучилось</div>
<h4>Модель воспроизвела эмпирические частоты</h4>
<p>Пять слов, действительно стоявших рядом с «the», получили примерно по
      0,2 — ровно их долю в корпусе. Слова «should», «the» и «who» рядом с
      «the» не встречались, и им досталось около нуля. Никакого «понимания»
      здесь нет, есть подгонка условного распределения.</p>
</div>
<div class="step-panel" data-focus="note" data-on="bars note">
<div class="step-kicker">Шаг 7 · вывод</div>
<h4>Одинаковые соседи дают одинаковые векторы</h4>
<p>Это и есть дистрибутивная гипотеза, доведённая до предела. Модель не
      различает слова иначе как по их распределению соседей, поэтому два
      слова с буквально совпадающими контекстами становятся неотличимы. На
      настоящем корпусе полного совпадения не бывает, и косинус получается
      высоким, но не единичным.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<p>
  Из последнего наблюдения стоит вытащить общее правило. Модель видит слово
  исключительно через множество его соседей, поэтому расстояние между векторами
  отражает похожесть контекстов, а не похожесть смыслов. Обычно это одно и то же,
  но не всегда: у слов «хороший» и «ужасный» контексты почти совпадают, и
  косинус между ними на реальных корпусах оказывается высоким. Антонимы —
  известная слабость дистрибутивных векторов, и она не лечится ни размером
  корпуса, ни размерностью.
</p>

<div class="callout">
<strong>Главная мысль части:</strong> обучение сходится не к «пониманию», а к
  условному распределению соседей, и его качество упирается в энтропию самого
  языка; всё, что попадает в векторы, — это информация о том, кто с кем стоит
  рядом.
</div>

---

## Часть 8. Почему softmax пришлось выбросить

<p>
  Всё, что мы считали до сих пор, работает — и не масштабируется. Проблема в
  знаменателе: чтобы получить одну вероятность, нужно пройти по всему словарю, а
  чтобы сделать один шаг обучения — обновить все <code>V</code> строк матрицы
  <code>U</code>. Для игрушечного словаря из восьми слов это восемь скалярных
  произведений, для настоящего — сто тысяч, и так на каждой из миллиардов пар.
</p>

<p>
  Решение, предложенное во второй статье 2013 года, состоит в замене задачи.
  Вместо «какое из <code>V</code> слов стоит рядом» модель учат отвечать на
  вопрос «эта пара слов настоящая или подделанная». Это уже бинарная
  классификация, и никакой нормировки по словарю она не требует.
</p>

<div class="math-display" data-tex="J_{ns} = -\log \sigma(u_o^{\top} v_c) \; - \sum_{n=1}^{k} \log \sigma(-u_n^{\top} v_c)"></div>

<p>
  Первое слагаемое тянет вверх скалярное произведение с настоящим соседом,
  остальные <code>k</code> — тянут вниз произведения со случайно выбранными
  словами. Обновляются только <code>k + 1</code> строк <code>U</code> вместо
  <code>V</code>. Обычно берут <code>k = 5…20</code> на маленьких корпусах и
  <code>k = 2…5</code> на больших.
</p>

<p>Посмотрим пошагово, во что это обходится и как выбираются «подделки».</p>

<div class="stage" id="stageNg" tabindex="0">
<div class="stage-figure">
<svg aria-label="Полный softmax против negative sampling: стоимость обновления и распределение отрицательных примеров" id="ng" role="img" viewbox="0 0 960 560">
<style>
    #ng { font-family: Helvetica, Arial, sans-serif; }
    #ng .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ng .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ng .rowr{ fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.4; }
    #ng .rowg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ng .rowu{ fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #ng .cap  { font-size: 13px; fill: #5E5850; }
    #ng .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #ng .lbl  { font-size: 15px; fill: #111111; }
    #ng .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #ng .numb { font-size: 13px; fill: #3576C0; text-anchor: middle; }
    #ng .red  { font-size: 13px; fill: #C30B0A; }
    #ng .grn  { font-size: 13px; fill: #5E8F1A; }
    #ng .ttl  { font-size: 16px; fill: #111111; font-weight: bold; }
    #ng .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #ng .edge { stroke: #C30B0A; stroke-width: 1.4; fill: none; }
    #ng .sep  { stroke: #E0DDD3; stroke-width: 1.2; }
    #ng .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="ng-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"></path>
</marker>
</defs>
<g data-key="soft">
<rect class="bx" height="248" rx="9" width="410" x="40" y="60"></rect>
<text class="ttl" x="56" y="88">полный softmax</text>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="106"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="115" y2="115"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="128"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="137" y2="137"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="150"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="159" y2="159"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="172"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="181" y2="181"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="194"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="203" y2="203"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="216"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="225" y2="225"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="238"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="247" y2="247"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="260"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="269" y2="269"></line>
<text class="cap" x="66" y="119">u для man</text>
<text class="cap" x="66" y="273">u для who</text>
<text class="red" x="256" y="150">все V строк</text>
<text class="red" x="256" y="170">пересчитываются</text>
<text class="red" x="256" y="190">на каждой паре</text>
<text class="cap" x="60" y="298">знаменатель требует V скалярных произведений</text>
</g>
<g data-key="ns">
<rect class="bx" height="248" rx="9" width="430" x="490" y="60"></rect>
<text class="ttl" x="506" y="88">negative sampling, k = 2</text>
<text class="cap" x="506" y="108">задача заменена: отличить настоящую пару от подделки</text>
</g>
<g data-key="pos">
<rect class="rowg" height="34" rx="6" width="170" x="510" y="122"></rect>
<text class="lbl" x="522" y="144">who — настоящий</text>
<text class="grn" x="694" y="138">σ(u·v) = 0,4948</text>
<text class="cap" x="694" y="156">хотим ближе к 1</text>
</g>
<g data-key="neg">
<rect class="rowr" height="34" rx="6" width="170" x="510" y="172"></rect>
<text class="lbl" x="522" y="194">sword — шум</text>
<text class="red" x="694" y="188">σ(−u·v) = 0,4924</text>
<rect class="rowr" height="34" rx="6" width="170" x="510" y="216"></rect>
<text class="lbl" x="522" y="238">man — шум</text>
<text class="red" x="694" y="232">σ(−u·v) = 0,4896</text>
<text class="cap" x="694" y="250">хотим ближе к 1</text>
</g>
<g data-key="jns">
<text class="lbl" x="506" y="278">J = 0,7036 + 0,7084 + 0,7142 = 2,1262</text>
<text class="cap" x="506" y="298">меняются 12 чисел вместо 27</text>
</g>
<g data-key="uni">
<text class="cap" x="30" y="342">откуда берутся подделки: слова тянут не по частоте, а по частоте в степени 3/4 (после нормировки на сумму)</text>
<line class="sep" x1="40" x2="920" y1="352" y2="352"></line>
<text class="wlbl" x="140" y="374">слово</text>
<text class="wlbl" x="140" y="404">доля в корпусе</text>
<text class="wlbl" x="140" y="434">доля⁰′⁷⁵</text>
<text class="num" x="197" y="374">man</text>
<text class="num" x="197" y="404">0,1000</text>
<text class="num" x="197" y="434">0,1078</text>
<text class="num" x="292" y="374">passes</text>
<text class="num" x="292" y="404">0,1000</text>
<text class="num" x="292" y="434">0,1078</text>
<text class="num" x="387" y="374">sentence</text>
<text class="num" x="387" y="404">0,1000</text>
<text class="num" x="387" y="434">0,1078</text>
<text class="num" x="482" y="374">should</text>
<text class="num" x="482" y="404">0,1000</text>
<text class="num" x="482" y="434">0,1078</text>
<text class="num" x="577" y="374">swing</text>
<text class="num" x="577" y="404">0,1000</text>
<text class="num" x="577" y="434">0,1078</text>
<text class="num" x="672" y="374">sword</text>
<text class="num" x="672" y="404">0,1000</text>
<text class="num" x="672" y="434">0,1078</text>
<text class="num" x="767" y="374">the</text>
<text class="num" x="767" y="404">0,3000</text>
<text class="numb" x="767" y="434">0,2456</text>
<text class="num" x="862" y="374">who</text>
<text class="num" x="862" y="404">0,1000</text>
<text class="num" x="862" y="434">0,1078</text>
</g>
<g data-key="cost">
<rect class="by" height="80" rx="9" width="880" x="40" y="450"></rect>
<text class="lbl" x="56" y="474">замер на одном ядре, V = 100 000, N = 300, один шаг по одной паре</text>
<text class="cap" x="56" y="496">полный softmax — 33 571 мкс   ·   negative sampling при k = 5 — 13,2 мкс   ·   разница в 2541 раз</text>
<text class="cap" x="56" y="518">миллиард пар: 388 суток против 3,7 часа</text>
</g>
<text class="legend" x="30" y="550">зелёный — настоящая пара · красный — отрицательный пример и стоимость · синий — сглаженная доля частотного слова</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="soft" data-on="soft">
<div class="step-kicker">Шаг 1 · проблема</div>
<h4>Знаменатель softmax зависит от всего словаря</h4>
<p>Чтобы посчитать вероятность одного слова, нужно сложить экспоненты по
      всем <code>V</code>. Из-за этого и в прямом, и в обратном проходе
      участвуют все строки <code>U</code> — даже те, что не имеют к паре
      никакого отношения.</p>
</div>
<div class="step-panel" data-focus="cost" data-on="soft cost">
<div class="step-kicker">Шаг 2 · сколько это стоит</div>
<h4>Тридцать три миллисекунды на одну пару</h4>
<p>На словаре в сто тысяч слов и <code>N = 300</code> один шаг полного
      softmax занимает 33,6 мс. Корпус в миллиард пар — обычный размер для
      word2vec — потребовал бы больше года непрерывного счёта. Метод в таком
      виде просто неприменим.</p>
</div>
<div class="step-panel" data-focus="ns" data-on="soft ns">
<div class="step-kicker">Шаг 3 · подмена задачи</div>
<h4>Вместо «кто из V» спрашиваем «настоящая пара или нет»</h4>
<p>Многоклассовая задача заменяется набором бинарных. Модель больше не
      выдаёт распределение — она отвечает на вопрос «встречались ли эти два
      слова рядом», и вместо softmax используется сигмоида.</p>
</div>
<div class="step-panel" data-focus="pos" data-on="soft ns pos">
<div class="step-kicker">Шаг 4 · положительный пример</div>
<h4>Настоящую пару тянем к единице</h4>
<p>Для пары <code>(passes, who)</code> считаем
      <code>σ(u_who · v_passes)</code>. Сейчас это 0,4948 — модель не отличает
      её от случайной. Потеря <code>−log 0,4948 = 0,7036</code>.</p>
</div>
<div class="step-panel" data-focus="neg" data-on="soft ns pos neg">
<div class="step-kicker">Шаг 5 · отрицательные примеры</div>
<h4>k случайных слов объявляем неправильными соседями</h4>
<p>Взяли «sword» и «man» и потребовали <code>σ(−u·v)</code> близко к
      единице, то есть скалярное произведение — отрицательным. Ни один из них
      действительно не стоял рядом с «passes», но проверять это никто не
      будет: при большом словаре случайное слово почти наверняка не сосед.</p>
</div>
<div class="step-panel" data-focus="jns" data-on="soft ns pos neg jns">
<div class="step-kicker">Шаг 6 · потеря и градиент</div>
<h4>Три слагаемых вместо суммы по словарю</h4>
<p>Градиент по вектору центра —
      <code>(σ(u_o·v) − 1)·u_o + Σ σ(u_n·v)·u_n</code>: те же притяжение и
      отталкивание, что и в softmax, но всего от трёх слов, а не от восьми
      тысяч.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · та же пара passes → who</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Полный softmax</span>
<div class="math-display worked-math" data-tex="-\log \hat{y}_{who} = 2{,}1169"></div>
</div>
<div class="worked-cell worked-result">
<span>Negative sampling</span>
<div class="math-display worked-math" data-tex="J_{ns} = 2{,}1262"></div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> числа почти
        совпали, но это совпадение — при случайной инициализации все сигмоиды
        около 0,5, а <code>3·(−log 0,5) = 2,079</code>. Считаются эти величины
        принципиально по-разному, и оптимум у них тоже разный.</p>
</div>
</div>
<div class="step-panel" data-focus="uni" data-on="soft uni cost">
<div class="step-kicker">Шаг 7 · откуда брать подделки</div>
<h4>Частота в степени 3/4</h4>
<p>Если тянуть слова равномерно, редкие слова получат слишком много
      внимания; если по частоте — почти все отрицательные примеры окажутся
      предлогами. Степень 3/4 — эмпирический компромисс авторов: в нашем
      корпусе доля слова «the» падает с 0,3000 до 0,2456, а у каждого
      редкого слова растёт с 0,1000 до 0,1078.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout-yellow">
<strong>Второй приём про частоты — подвыборка.</strong> Слово «the» не только
  портит выбор отрицательных примеров, оно ещё и попадает в положительные пары
  чаще всех, почти ничего при этом не сообщая. Поэтому частые слова выбрасывают
  из корпуса с вероятностью
  <span class="math-inline" data-tex="1 - \sqrt{t/f(w)}"></span>. При стандартном
  <span class="math-inline" data-tex="t = 10^{-3}"></span> и доле «the» в нашем
  корпусе 0,3 это даёт 0,9423: девять из десяти вхождений просто не попадут в
  обучение. Редкие слова с
  <span class="math-inline" data-tex="f(w) &lt; t"></span> не выбрасываются никогда.
</div>

<div class="callout-red">
<strong>Чем за это заплачено.</strong> Negative sampling оптимизирует не ту же
  функцию, что softmax. Его оптимум, как показали Леви и Голдберг, соответствует
  матрице PMI со сдвигом на <code>log k</code>, а не исходному условному
  распределению — то есть модель перестаёт быть вероятностной. На практике это
  никого не смущает, потому что векторы всё равно нужны не для предсказания
  слов, а для их сравнения. Но говорить «word2vec оценивает
  <span class="math-inline" data-tex="P(o \mid c)"></span>» после перехода на
  negative sampling уже неверно.
</div>

### Ещё два способа обойти softmax

<p>
  Negative sampling не единственный выход. Ещё раньше Коллобер и Уэстон (2008) предложили вообще не считать вероятностей: сеть ставит окну текста оценку, и настоящее окно должно получить оценку выше испорченного, где центральное слово заменено случайным.
</p>

<div class="stage" id="stage-s50" tabindex="0"><div class="stage-figure"><svg aria-label="Контрастивная оценка" class="sd" id="s50" role="img" style="max-width:1030px;margin:0 auto" viewbox="8 -4 954 292">
<style>#s50 { font-family: Helvetica, Arial, sans-serif; } #s50 text { fill: #111111; }</style>
<defs><marker id="s50-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="ttl" data-only="1"><foreignobject height="40" width="440" x="20" y="8"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Позитивный:</b> <i>He sat <span style="color:#2020E0">on</span> a chair</i></p></div></foreignobject><foreignobject height="40" width="460" x="490" y="8"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Негативный:</b> <i>He sat <span style="color:#F01010">abracadabra</span> a chair</i></p></div></foreignobject></g>
<g data-key="nets" data-only="1" style=""><line marker-end="url(#s50-a)" stroke="#5E5850" stroke-width="2" x1="240" x2="240" y1="128" y2="82"></line><foreignobject height="26" width="36" x="222" y="52"><div class="svg-math svg-math-md svg-math-center" data-tex="s" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="110" x="244" y="94"><div class="svg-math svg-math-sm" data-tex="W_{out}\in\mathbb{R}^{h\times|1|}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EAF2FB" height="26" rx="5" stroke="#3576C0" stroke-width="1" width="260" x="110" y="128"></rect><line stroke="#fff" stroke-width="1" x1="138.9" x2="138.9" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="167.8" x2="167.8" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="196.7" x2="196.7" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="225.6" x2="225.6" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="254.4" x2="254.4" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="283.3" x2="283.3" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="312.2" x2="312.2" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="341.1" x2="341.1" y1="128" y2="154"></line><text font-size="15" text-anchor="middle" x="124.4" y="146.0">.</text><text font-size="15" text-anchor="middle" x="153.3" y="146.0">.</text><text font-size="15" text-anchor="middle" x="182.2" y="146.0">.</text><text font-size="15" text-anchor="middle" x="211.1" y="146.0">.</text><text font-size="15" text-anchor="middle" x="240.0" y="146.0">.</text><text font-size="15" text-anchor="middle" x="268.9" y="146.0">.</text><text font-size="15" text-anchor="middle" x="297.8" y="146.0">.</text><text font-size="15" text-anchor="middle" x="326.7" y="146.0">.</text><text font-size="15" text-anchor="middle" x="355.6" y="146.0">.</text><line stroke="#3576C0" stroke-width="1.2" x1="110" x2="140" y1="154" y2="226"></line><line stroke="#3576C0" stroke-width="1.2" x1="370" x2="340" y1="154" y2="226"></line><foreignobject height="22" width="100" x="190" y="158"><div class="svg-math svg-math-sm svg-math-center" data-tex="W_h\;\in" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="100" x="190" y="178"><div class="svg-math svg-math-sm svg-math-center" data-tex="\mathbb{R}^{2d\times h}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="165" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="265" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_w" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="22" rx="5" stroke="#5E5850" stroke-width="1" width="200" x="140" y="226"></rect><line stroke="#5E5850" stroke-width="1" x1="240.0" x2="240.0" y1="226" y2="248"></line><text font-size="15" text-anchor="middle" x="190.0" y="242.0"></text><text font-size="15" text-anchor="middle" x="290.0" y="242.0"></text><text font-size="17" font-style="italic" text-anchor="middle" x="190" y="272">sat</text><text font-size="17" font-style="italic" text-anchor="middle" x="290" y="272">on</text><line marker-end="url(#s50-a)" stroke="#5E5850" stroke-width="2" x1="720" x2="720" y1="128" y2="82"></line><foreignobject height="26" width="36" x="702" y="52"><div class="svg-math svg-math-md svg-math-center" data-tex="s_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="110" x="724" y="94"><div class="svg-math svg-math-sm" data-tex="W_{out}\in\mathbb{R}^{h\times|1|}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EAF2FB" height="26" rx="5" stroke="#3576C0" stroke-width="1" width="260" x="590" y="128"></rect><line stroke="#fff" stroke-width="1" x1="618.9" x2="618.9" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="647.8" x2="647.8" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="676.7" x2="676.7" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="705.6" x2="705.6" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="734.4" x2="734.4" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="763.3" x2="763.3" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="792.2" x2="792.2" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="821.1" x2="821.1" y1="128" y2="154"></line><text font-size="15" text-anchor="middle" x="604.4" y="146.0">.</text><text font-size="15" text-anchor="middle" x="633.3" y="146.0">.</text><text font-size="15" text-anchor="middle" x="662.2" y="146.0">.</text><text font-size="15" text-anchor="middle" x="691.1" y="146.0">.</text><text font-size="15" text-anchor="middle" x="720.0" y="146.0">.</text><text font-size="15" text-anchor="middle" x="748.9" y="146.0">.</text><text font-size="15" text-anchor="middle" x="777.8" y="146.0">.</text><text font-size="15" text-anchor="middle" x="806.7" y="146.0">.</text><text font-size="15" text-anchor="middle" x="835.6" y="146.0">.</text><line stroke="#3576C0" stroke-width="1.2" x1="590" x2="620" y1="154" y2="226"></line><line stroke="#3576C0" stroke-width="1.2" x1="850" x2="820" y1="154" y2="226"></line><foreignobject height="22" width="100" x="670" y="158"><div class="svg-math svg-math-sm svg-math-center" data-tex="W_h\;\in" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="100" x="670" y="178"><div class="svg-math svg-math-sm svg-math-center" data-tex="\mathbb{R}^{2d\times h}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="645" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="745" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_w" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="22" rx="5" stroke="#5E5850" stroke-width="1" width="200" x="620" y="226"></rect><line stroke="#5E5850" stroke-width="1" x1="720.0" x2="720.0" y1="226" y2="248"></line><text font-size="15" text-anchor="middle" x="670.0" y="242.0"></text><text font-size="15" text-anchor="middle" x="770.0" y="242.0"></text><text font-size="17" font-style="italic" text-anchor="middle" x="670" y="272">sat</text><text font-size="17" font-style="italic" text-anchor="middle" x="770" y="272">abracadabra</text></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="ttl" data-on="ttl"><div class="step-kicker">Шаг 1 из 2</div><h4>Позитивное и испорченное окно</h4><p>Идея Коллобера и Уэстона (2008): возьмём настоящее окно текста и то же окно, где центральное слово заменено случайным.</p></div>
<div class="step-panel" data-focus="nets" data-on="ttl nets b1 b2 b3 b4 b5 b6"><div class="step-kicker">Шаг 2 из 2</div><h4>Сеть выдаёт одно число — оценку</h4><p>Над каждым окном одна и та же сеть: конкатенация векторов <span class="math-inline" data-tex="v_c"></span> и <span class="math-inline" data-tex="v_w"></span> (отсюда <span class="math-inline" data-tex="2d"></span> на входе), скрытый слой, линейный выход в одно число. Слева оценка настоящего окна <span class="math-inline" data-tex="s"></span>, справа испорченного <span class="math-inline" data-tex="s_c"></span>. Никакого softmax нет вообще.</p><div class="slide-points"><ul><li>Мы хотим, чтобы <span class="math-inline" data-tex="s"></span> был больше <span class="math-inline" data-tex="s_c"></span></li></ul></div><p>Настоящее окно должно оцениваться выше испорченного.</p><div class="slide-points"><ul><li>Хорошо, попробуем максимизировать <span class="math-inline" data-tex="s - s_c"></span></li></ul></div><p>Максимизировать разность — но её можно раздувать бесконечно, просто увеличивая масштаб весов.</p><div class="slide-points"><ul><li>Но хотелось бы, чтобы разница была не меньше <span class="math-inline" data-tex="m"></span></li></ul></div><p>Хватит, если настоящее окно лучше испорченного хотя бы на <span class="math-inline" data-tex="m"></span>.</p><div class="slide-points"><ul><li>Тогда можно максимизировать <span class="math-inline" data-tex="s - (s_c + m)"></span></li></ul></div><p>Слагаемое <span class="math-inline" data-tex="m"></span> сдвигает цель.</p><p>Тогда пример ничему не учит.</p><div class="slide-points"><ul><li>А если <span class="math-inline" data-tex="s &gt; s_c + m"></span>? <i>(ничего не делать)</i></li></ul></div><p>Пары, которые уже разделены с запасом, не должны давать градиент.</p><div class="slide-points"><div class="math-display" data-tex="\min \;\; \max(0,\, m-(s-s_c))"></div></div><p>Поэтому минимизируют <span class="math-inline" data-tex="\max(0,\, m-(s-s_c))"></span>: штраф есть, пока разрыв меньше <span class="math-inline" data-tex="m"></span>, и пропадает, когда он достигнут.</p></div>
</div>
</div>

<p>
  Третий способ сохраняет честное распределение по словарю, но считает его быстрее. Слова кладут в листья бинарного дерева, и вероятность слова равна произведению вероятностей поворотов на пути от корня. Путь длины <span class="math-inline" data-tex="\log_2 |V|"></span> вместо суммы по всем <span class="math-inline" data-tex="|V|"></span> словам: для словаря в 100 000 слов около 17 сигмоид.
</p>

<div class="stage" id="stage-s53" tabindex="0"><div class="stage-figure"><svg aria-label="Иерархический softmax: дерево и путь" class="sd" id="s53" role="img" style="max-width:570px;margin:0 auto" viewbox="-2 18 528 493">
<style>#s53 { font-family: Helvetica, Arial, sans-serif; } #s53 text { fill: #111111; }</style>
<defs><marker id="s53-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="redout" data-only="1"><rect fill="#FCEBEA" height="28" rx="5" stroke="#C30B0A" stroke-width="1" width="400" x="79" y="226"></rect><line stroke="#fff" stroke-width="1" x1="112.3" x2="112.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="145.7" x2="145.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="179.0" x2="179.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="212.3" x2="212.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="245.7" x2="245.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="279.0" x2="279.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="312.3" x2="312.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="345.7" x2="345.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="379.0" x2="379.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="412.3" x2="412.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="445.7" x2="445.7" y1="226" y2="254"></line><text font-size="16" text-anchor="middle" x="95.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="129.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="162.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="195.7" y="245.0">1</text><text font-size="16" text-anchor="middle" x="229.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="262.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="295.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="329.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="362.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="395.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="429.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="462.3" y="245.0">.</text><text font-size="15" font-style="italic" style="fill:#FF8080" text-anchor="middle" x="196" y="272">on</text><line stroke="#C30B0A" stroke-width="1.2" x1="79" x2="120" y1="254" y2="330"></line><line stroke="#C30B0A" stroke-width="1.2" x1="479" x2="440" y1="254" y2="330"></line><rect fill="#EAF2FB" height="28" rx="5" stroke="#3576C0" stroke-width="1" width="320" x="120" y="330"></rect><line stroke="#fff" stroke-width="1" x1="152.0" x2="152.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="184.0" x2="184.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="216.0" x2="216.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="248.0" x2="248.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="280.0" x2="280.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="312.0" x2="312.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="344.0" x2="344.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="376.0" x2="376.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="408.0" x2="408.0" y1="330" y2="358"></line><text font-size="15" text-anchor="middle" x="136.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="168.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="200.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="232.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="264.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="296.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="328.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="360.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="392.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="424.0" y="349.0">.</text><foreignobject height="24" width="70" x="444" y="332"><div class="svg-math svg-math-sm" data-tex="h = v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><line stroke="#3576C0" stroke-width="1.2" x1="120" x2="150" y1="358" y2="440"></line><line stroke="#3576C0" stroke-width="1.2" x1="440" x2="410" y1="358" y2="440"></line><rect fill="#fff" height="26" rx="5" stroke="#5E5850" stroke-width="1" width="259.98" x="150" y="440"></rect><line stroke="#5E5850" stroke-width="1" x1="187.14" x2="187.14" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="224.28" x2="224.28" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="261.42" x2="261.42" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="298.56" x2="298.56" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="335.7" x2="335.7" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="372.84000000000003" x2="372.84000000000003" y1="440" y2="466"></line><text font-size="15" text-anchor="middle" x="168.57" y="458.0">0</text><text font-size="15" text-anchor="middle" x="205.71" y="458.0">1</text><text font-size="15" text-anchor="middle" x="242.85" y="458.0">0</text><text font-size="15" text-anchor="middle" x="279.99" y="458.0">...</text><text font-size="15" text-anchor="middle" x="317.13" y="458.0">0</text><text font-size="15" text-anchor="middle" x="354.27" y="458.0">0</text><text font-size="15" text-anchor="middle" x="391.40999999999997" y="458.0">0</text><text font-size="18" font-style="italic" text-anchor="middle" x="280" y="494">sat</text><foreignobject height="50" width="260" x="200" y="170"><div class="svg-math svg-math-md svg-math-center" data-tex="max\,\dfrac{e^{v_c^Tu_w}}{\sum_{|V|}e^{v_c^Tu_w}}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="tree" data-only="1" style=""><rect fill="#F1EEE6" height="28" rx="5" stroke="#DDD8CC" stroke-width="1" width="400" x="79" y="226"></rect><line stroke="#fff" stroke-width="1" x1="112.3" x2="112.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="145.7" x2="145.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="179.0" x2="179.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="212.3" x2="212.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="245.7" x2="245.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="279.0" x2="279.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="312.3" x2="312.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="345.7" x2="345.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="379.0" x2="379.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="412.3" x2="412.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="445.7" x2="445.7" y1="226" y2="254"></line><text font-size="16" text-anchor="middle" x="95.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="129.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="162.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="195.7" y="245.0">1</text><text font-size="16" text-anchor="middle" x="229.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="262.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="295.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="329.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="362.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="395.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="429.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="462.3" y="245.0">.</text><text font-size="15" font-style="italic" style="fill:#FF8080" text-anchor="middle" x="196" y="272">on</text><line stroke="#C30B0A" stroke-width="1.2" x1="79" x2="120" y1="254" y2="330"></line><line stroke="#C30B0A" stroke-width="1.2" x1="479" x2="440" y1="254" y2="330"></line><rect fill="#EAF2FB" height="28" rx="5" stroke="#3576C0" stroke-width="1" width="320" x="120" y="330"></rect><line stroke="#fff" stroke-width="1" x1="152.0" x2="152.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="184.0" x2="184.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="216.0" x2="216.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="248.0" x2="248.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="280.0" x2="280.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="312.0" x2="312.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="344.0" x2="344.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="376.0" x2="376.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="408.0" x2="408.0" y1="330" y2="358"></line><text font-size="15" text-anchor="middle" x="136.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="168.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="200.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="232.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="264.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="296.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="328.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="360.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="392.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="424.0" y="349.0">.</text><foreignobject height="24" width="70" x="444" y="332"><div class="svg-math svg-math-sm" data-tex="h = v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><line stroke="#3576C0" stroke-width="1.2" x1="120" x2="150" y1="358" y2="440"></line><line stroke="#3576C0" stroke-width="1.2" x1="440" x2="410" y1="358" y2="440"></line><rect fill="#fff" height="26" rx="5" stroke="#5E5850" stroke-width="1" width="259.98" x="150" y="440"></rect><line stroke="#5E5850" stroke-width="1" x1="187.14" x2="187.14" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="224.28" x2="224.28" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="261.42" x2="261.42" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="298.56" x2="298.56" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="335.7" x2="335.7" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="372.84000000000003" x2="372.84000000000003" y1="440" y2="466"></line><text font-size="15" text-anchor="middle" x="168.57" y="458.0">0</text><text font-size="15" text-anchor="middle" x="205.71" y="458.0">1</text><text font-size="15" text-anchor="middle" x="242.85" y="458.0">0</text><text font-size="15" text-anchor="middle" x="279.99" y="458.0">...</text><text font-size="15" text-anchor="middle" x="317.13" y="458.0">0</text><text font-size="15" text-anchor="middle" x="354.27" y="458.0">0</text><text font-size="15" text-anchor="middle" x="391.40999999999997" y="458.0">0</text><text font-size="18" font-style="italic" text-anchor="middle" x="280" y="494">sat</text><line stroke="#5E5850" stroke-width="1.5" x1="278" x2="139" y1="42" y2="103"></line><line stroke="#5E5850" stroke-width="1.5" x1="278" x2="414" y1="42" y2="103"></line><line stroke="#5E5850" stroke-width="1.5" x1="139" x2="106" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="139" x2="176" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="414" x2="380" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="414" x2="451" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="106" x2="87" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="106" x2="123" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="176" x2="159" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="176" x2="193" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="380" x2="360" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="380" x2="397" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="451" x2="433" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="451" x2="470" y1="159" y2="196"></line><circle cx="278" cy="42" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="139" cy="103" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="414" cy="103" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="106" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="176" cy="159" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="380" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="451" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="87" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="123" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="159" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="193" cy="206" fill="#FCEBEA" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="360" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="397" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="433" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="470" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><text font-size="18" text-anchor="middle" x="275" y="210">.     .     .     .</text></g>
<g data-key="pi" data-only="1" style=""><foreignobject height="22" width="120" x="150" y="32"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_1 = 1" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="120" x="10" y="93"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_2 = 0" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="120" x="190" y="149"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_3 = 0" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="u" data-only="1" style=""><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="40" x="300" y="36"></rect><foreignobject height="22" width="30" x="342" y="30"><div class="svg-math svg-math-sm" data-tex="u_1" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="40" x="160" y="97"></rect><foreignobject height="22" width="30" x="202" y="91"><div class="svg-math svg-math-sm" data-tex="u_2" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="34" x="466" y="164"></rect><foreignobject height="22" width="30" x="466" y="174"><div class="svg-math svg-math-sm" data-tex="u_V" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="redout b1" data-on="redout b1"><div class="step-kicker">Шаг 1 из 4</div><h4>Отправная точка — обычный softmax</h4><div class="slide-points"><ul><li>Построим бинарное дерево, у которого <span class="math-inline" data-tex="|V|"></span> листьев, по одному на каждое слово словаря</li></ul></div><p>Внизу знакомая сеть: sat → скрытый слой <span class="math-inline" data-tex="h = v_c"></span> → красный выход по всему словарю, где правильное слово on отмечено единицей. Формула над выходом — тот самый дорогой softmax. Заменим этот выход деревом.</p></div>
<div class="step-panel" data-focus="tree" data-on="b1 tree b2 b3"><div class="step-kicker">Шаг 2 из 4</div><h4>Вместо выходного слоя — дерево</h4><p>Выходной слой посерел: он больше не вычисляется. Над ним бинарное дерево, листья — слова словаря (красные кружки), закрашенный лист — on.</p><div class="slide-points"><ul><li>От корня к каждому листу ведёт единственный путь</li></ul></div><p>В дереве путь от корня к листу единственный, поэтому выбрать слово — то же, что выбрать путь.</p><div class="slide-points"><ul><li>Пусть <span class="math-inline" data-tex="l(w_1), l(w_2), \dots, l(w_p)"></span> — узлы на пути от корня к <span class="math-inline" data-tex="w"></span></li></ul></div><p>Для on это три синих закрашенных узла: корень, его левый потомок и правый потомок того.</p></div>
<div class="step-panel" data-focus="pi" data-on="b1 tree b2 b3 pi"><div class="step-kicker">Шаг 3 из 4</div><h4>Код пути — вектор поворотов</h4><div class="slide-points"><ul><li>Пусть <span class="math-inline" data-tex="\pi(w)"></span> — бинарный вектор такой, что:</li></ul><div><table class="cases"><tbody><tr><td><span class="math-inline" data-tex="\pi(w)_k = 1"></span></td><td>путь поворачивает налево в узле <span class="math-inline" data-tex="l(w_k)"></span></td></tr><tr><td><span class="math-inline" data-tex="\phantom{\pi(w)_k} = 0"></span></td><td><i>иначе</i></td></tr></tbody></table></div></div><p>Слева от узлов подписан код пути к on: сначала налево (1), затем направо (0), ещё раз направо (0). Длина вектора равна глубине листа.</p></div>
<div class="step-panel" data-focus="u" data-on="b1 tree b2 b3 pi u b6"><div class="step-kicker">Шаг 4 из 4</div><h4>Векторы внутренних узлов</h4><div class="slide-points"><ul><li>Наконец, каждому внутреннему узлу сопоставлен вектор <span class="math-inline" data-tex="u_i"></span></li></ul></div><p>Серые полоски <span class="math-inline" data-tex="u_1"></span>, <span class="math-inline" data-tex="u_2"></span>, …, <span class="math-inline" data-tex="u_V"></span> — обучаемые векторы узлов. Они заменяют векторы выходных слов.</p><div class="slide-points"><ul><li>Итак, параметры модели — <span class="math-inline" data-tex="\mathbf{W}_{context}"></span> и <span class="math-inline" data-tex="u_1, u_2, \dots, u_v"></span> (по сути, параметров столько же, сколько раньше)</li></ul></div><p>У бинарного дерева с <span class="math-inline" data-tex="|V|"></span> листьями ровно <span class="math-inline" data-tex="|V|-1"></span> внутренних узлов, так что векторов узлов почти столько же, сколько было векторов слов в <span class="math-inline" data-tex="W_{word}"></span>. Меняется только стоимость вычисления.</p></div>
</div>
</div>

<div class="callout">
<strong>Главная мысль части:</strong> negative sampling меняет задачу
  «предскажи одно слово из ста тысяч» на «отличи настоящую пару от нескольких
  случайных», и именно эта подмена, а не какая-то новая математика, сделала
  word2vec обучаемым на корпусах интернет-масштаба.
</div>

---

## Часть 9. Откуда берётся «король − мужчина + женщина»

<p>
  Самый известный факт про word2vec — что векторы поддерживают арифметику
  аналогий. Никто не закладывал это свойство в функцию потерь: там речь только о
  предсказании соседей. Тем не менее оно возникает, и понятно, почему.
</p>

<p>
  Пусть у нас есть два признака, каждый из которых меняет распределение соседей
  предсказуемым образом: «знатность» добавляет к контексту слова про трон и
  страну, «женский род» — местоимение «она» и женские окончания глаголов. Если
  эти два изменения независимы, то и сдвиги векторов оказываются примерно
  независимыми, а четыре слова выстраиваются в параллелограмм. Аналогия — это
  просто утверждение, что четвёртая вершина достраивается по трём известным.
</p>

<div class="math-display" data-tex="v_{\text{король}} - v_{\text{мужчина}} \approx v_{\text{королева}} - v_{\text{женщина}} \quad \Longrightarrow \quad q = v_{\text{король}} - v_{\text{мужчина}} + v_{\text{женщина}} \approx v_{\text{королева}}"></div>

<p>
  Проверим это на втором, специально построенном корпусе. Двенадцать коротких
  предложений вроде <em>он король правит страной</em> и <em>она женщина идёт на
  работу</em>: 48 токенов, 19 слов, окно <code>m = 2</code>, эмбеддинг
  <code>N = 5</code>. Корпус устроен так, что «король» и «мужчина» отличаются
  только «знатными» соседями, а «мужчина» и «женщина» — только местоимением.
  Обучим ту же самую модель на 200 эпох и посмотрим на результат.
</p>

<div class="callout-blue">
<strong>Про картинку ниже.</strong> Это не PCA. Мы взяли ровно две оси —
  направление <code>король − мужчина</code> и ортогональную ему часть
  направления <code>женщина − мужчина</code> — и спроецировали пятимерные
  векторы на эту плоскость. Так честнее: у PCA первые две компоненты держат
  всего 33 % и 22 % дисперсии, и картинка в них была бы почти случайной.
  Четыре наших слова в выбранной плоскости лежат почти целиком: у «королевы»
  вне плоскости остаётся 0,136 длины из 2,465.
</div>

<div class="stage" id="stageAn" tabindex="0">
<div class="stage-figure">
<svg aria-label="Параллелограмм аналогии король-мужчина-женщина-королева в плоскости двух направлений" id="an" role="img" viewbox="0 0 960 560">
<style>
    #an { font-family: Helvetica, Arial, sans-serif; }
    #an .ax   { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #an .cap  { font-size: 13px; fill: #5E5850; }
    #an .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #an .lbl  { font-size: 15px; fill: #111111; }
    #an .lblm { font-size: 15px; fill: #111111; text-anchor: middle; }
    #an .lble { font-size: 15px; fill: #111111; text-anchor: end; }
    #an .ttl  { font-size: 16px; fill: #111111; font-weight: bold; }
    #an .grn  { font-size: 13px; fill: #5E8F1A; }
    #an .red  { font-size: 13px; fill: #C30B0A; }
    #an .pt   { fill: #3576C0; }
    #an .ptg  { fill: #73B222; }
    #an .arb  { stroke: #3576C0; stroke-width: 2.2; fill: none; }
    #an .ary  { stroke: #C29E08; stroke-width: 2.2; fill: none; }
    #an .lead { stroke: #5E5850; stroke-width: 1; fill: none; }
    #an .circ { fill: none; stroke: #73B222; stroke-width: 1.8; stroke-dasharray: 5 4; }
    #an .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="an-arb" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"></path>
</marker>
<marker id="an-ary" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"></path>
</marker>
<marker id="an-axm" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="plane">
<text class="cap" x="30" y="34">корпус B: 12 предложений, 48 токенов, 19 слов, N = 5, обучение 200 эпох</text>
<line class="ax" marker-end="url(#an-axm)" x1="200" x2="566" y1="420" y2="420"></line>
<line class="ax" marker-end="url(#an-axm)" x1="200" x2="200" y1="420" y2="112"></line>
<text class="cap" x="300" y="480">ось 1: направление «знатность» (король − мужчина)</text>
<text class="cap" x="216" y="112">ось 2: направление «женский род»</text>
</g>
<g data-key="four">
<circle class="pt" cx="200" cy="420" r="6"></circle>
<text class="lblm" x="200" y="448">мужчина</text>
<circle class="pt" cx="470" cy="420" r="6"></circle>
<text class="lblm" x="470" y="448">король</text>
<circle class="pt" cx="193" cy="138" r="6"></circle>
<text class="lble" x="180" y="143">женщина</text>
<circle class="pt" cx="488" cy="144" r="6"></circle>
<text class="lbl" x="508" y="170">королева</text>
</g>
<g data-key="shift1">
<line class="arb" marker-end="url(#an-arb)" x1="208" x2="462" y1="420" y2="420"></line>
<text class="capm" x="335" y="410">+ знатность, длина 2,4578</text>
</g>
<g data-key="shift2">
<line class="arb" marker-end="url(#an-arb)" x1="201" x2="480" y1="138" y2="143"></line>
<text class="capm" x="340" y="130">тот же сдвиг, длина 2,6910</text>
</g>
<g data-key="qq">
<line class="ary" marker-end="url(#an-ary)" x1="200" x2="194" y1="412" y2="146"></line>
<text class="lble" x="150" y="290">+ женский род</text>
<line class="ary" marker-end="url(#an-ary)" x1="470" x2="464" y1="412" y2="146"></line>
<text class="lbl" x="490" y="290">+ женский род</text>
<circle class="ptg" cx="463" cy="138" r="6"></circle>
<text class="lbl" x="200" y="96">q = король − мужчина + женщина</text>
<line class="lead" x1="447" x2="462" y1="100" y2="128"></line>
</g>
<g data-key="near">
<circle class="circ" cx="463" cy="138" r="32"></circle>
<text class="ttl" x="620" y="90">числа после обучения</text>
<text class="grn" x="620" y="124">cos(q, королева) = 0,9944</text>
<text class="cap" x="620" y="146">и это ближайшее слово из девятнадцати,</text>
<text class="cap" x="620" y="166">даже без исключения входных слов</text>
<text class="lbl" x="620" y="206">cos(король − мужчина,</text>
<text class="lbl" x="640" y="228">королева − женщина) = 0,9985</text>
<text class="lbl" x="620" y="266">cos(она − он,</text>
<text class="lbl" x="640" y="288">женщина − мужчина) = 0,9927</text>
<text class="cap" x="620" y="328">расстояние от q до «королевы» — 0,272</text>
<text class="cap" x="620" y="348">при длине самого вектора 2,4649</text>
</g>
<g data-key="caveat" data-only="1">
<text class="red" x="30" y="504">при N = 3 аналогия срабатывает лишь в 5 запусках из 10, при N = 5 и N = 8 — в 10 из 10</text>
<text class="red" x="30" y="524">корпус построен специально: он крошечный, синтетический и симметричный по роду</text>
</g>
<text class="legend" x="30" y="548">синий — векторы слов и сдвиг «знатность» · жёлтый — сдвиг «женский род» · зелёный — результат сложения</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Назад</button>
<button data-nav="next" type="button">Далее →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="plane" data-on="plane">
<div class="step-kicker">Шаг 1 · система координат</div>
<h4>Две оси выбраны руками, а не найдены методом</h4>
<p>Горизонталь — направление от «мужчины» к «королю». Вертикаль — то, что
      осталось от направления к «женщине» после вычитания горизонтальной
      составляющей. Начало координат совпадает с вектором слова «мужчина».</p>
</div>
<div class="step-panel" data-focus="four" data-on="plane four">
<div class="step-kicker">Шаг 2 · четыре слова</div>
<h4>Они уже стоят по углам прямоугольника</h4>
<p>Мы этого не требовали: обучение видело только пары соседей.
      Координаты — (0; 0), (2,458; 0), (−0,066; 2,564) и (2,621; 2,508).
      Отклонение «королевы» от идеального угла — меньше десятой доли длины
      стороны.</p>
</div>
<div class="step-panel" data-focus="shift1" data-on="plane four shift1">
<div class="step-kicker">Шаг 3 · первый сдвиг</div>
<h4>Разность двух векторов — это признак «знатность»</h4>
<p>«Король» отличается от «мужчины» тем, что рядом с ним стоят «правит»,
      «страной», «троне» вместо «пашет», «поле», «работу». Модель обязана
      развести их логиты, и делает это, сдвигая вектор в одну определённую
      сторону.</p>
</div>
<div class="step-panel" data-focus="shift2" data-on="plane four shift1 shift2">
<div class="step-kicker">Шаг 4 · тот же сдвиг у другой пары</div>
<h4>Ключевое свойство: сдвиг не зависит от того, к чему его прибавляют</h4>
<p>Пара «женщина → королева» даёт почти тот же вектор, что и «мужчина →
      король»: косинус между ними 0,9985. Длины отличаются на 9 %, направление —
      практически нет. Ровно поэтому фигура и получается параллелограммом.</p>
<div class="worked-example">
<div class="worked-label">Числовой пример · три параллельных направления</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">знатность</div>
<div class="math-display worked-trace-math" data-tex="\cos(\text{король}-\text{мужчина},\ \text{королева}-\text{женщина}) = 0{,}9985"></div>
<div class="worked-trace-note">две пары, один сдвиг</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name">род</div>
<div class="math-display worked-trace-math" data-tex="\cos(\text{она}-\text{он},\ \text{женщина}-\text{мужчина}) = 0{,}9927"></div>
<div class="worked-trace-note">тот же признак у местоимений</div>
</div>
</div>
<p class="worked-reading"><strong>Как это прочитать:</strong> признак
        «женский род» оказался одним и тем же направлением и для пары
        существительных, и для пары местоимений — хотя связывает их только то,
        что они встречаются в одинаковых позициях предложения.</p>
</div>
</div>
<div class="step-panel" data-focus="qq" data-on="plane four shift1 shift2 qq">
<div class="step-kicker">Шаг 5 · сложение</div>
<h4>Отнимаем мужское, прибавляем женское</h4>
<p>Вычесть «мужчину» из «короля» — значит остаться с одной знатностью.
      Прибавить «женщину» — значит поставить эту знатность на женскую
      позицию. Геометрически: идём из «короля» по тому же жёлтому вектору,
      что ведёт из «мужчины» в «женщину».</p>
</div>
<div class="step-panel" data-focus="near" data-on="four qq near">
<div class="step-kicker">Шаг 6 · попадание</div>
<h4>В полученной точке действительно стоит «королева»</h4>
<p>Ближайшее к <code>q</code> слово по косинусу — «королева», 0,9944, и это
      верно даже без обычного трюка с исключением трёх входных слов из списка
      кандидатов. Следующий кандидат, «троне», отстаёт заметно: 0,6201.</p>
</div>
<div class="step-panel" data-focus="caveat" data-on="four qq near caveat">
<div class="step-kicker">Шаг 7 · честная оговорка</div>
<h4>Этот корпус построен так, чтобы фокус удался</h4>
<p>Двенадцать предложений с идеально симметричной структурой — это
      лабораторные условия. При <code>N = 3</code> места для двух независимых
      направлений уже не хватает, и аналогия ломается в половине запусков. На
      настоящих корпусах ситуация похожая: аналогии работают на частых словах и
      сильных признаках и рассыпаются на остальном.</p>
</div>
</div>
</div>

<p class="stage-hint">Наведите фокус на сцену и используйте стрелки ← → для навигации.</p>

<div class="callout-red">
<strong>Про знаменитый пример.</strong> В стандартной процедуре проверки
  аналогий три входных слова исключают из списка кандидатов. Это существенно:
  без исключения ближайшим к <code>q</code> на реальных моделях очень часто
  оказывается сам «король», потому что вычитание и прибавление сдвигают вектор
  меньше, чем расстояние до соседей. Наш игрушечный корпус — редкий случай,
  когда правильный ответ выигрывает и без подпорок. Помните об этом, когда
  видите демонстрацию «король − мужчина + женщина = королева»: половина эффекта
  там обеспечена правилами подсчёта.
</div>

<div class="callout">
<strong>Главная мысль части:</strong> аналогии — не заложенное свойство, а
  следствие того, что признак, одинаково меняющий контекст у многих слов,
  превращается в одинаковый сдвиг вектора; арифметика работает ровно настолько,
  насколько этот сдвиг постоянен.
</div>

## Часть 10. GloVe: счётчики и обучение вместе

<p>
  Счётные методы смотрят на всю матрицу сразу, но раскладывают её жёстко, SVD. word2vec учится гибко, но видит корпус окно за окном и не знает, сколько раз пара встретилась всего. GloVe (Пеннингтон, Сочер, Маннинг, 2014) берёт лучшее от обоих: цель из глобальной матрицы счётчиков, а векторы учит спуском.
</p>
<p>
  Возьмём матрицу совместной встречаемости из <a href="article.html?slug=word-vectors-count-based">статьи про счётчики</a>: 11 слов, окно ±2, 192 пары.
</p>

<div class="stage" id="stageGlove" tabindex="0">
  <div class="stage-figure">
<svg id="glv" viewBox="0 0 960 470" role="img" aria-label="GloVe: клетка матрицы совместной встречаемости, логарифм, вес клетки, подгонка и честная оговорка про маленький корпус"><style>#glv { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="glv-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="glv-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="glv-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="glv-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="glv-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="mat"><rect x="16" y="14" width="380" height="420" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МАТРИЦА X ИЗ СТАТЬИ ПРО СЧЁТЧИКИ, ОКНО ±2</text><text x="109" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">a</text><text x="135" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">ate</text><text x="161" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">bone</text><text x="187" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">cat</text><text x="213" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">dog</text><text x="239" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">fish</text><text x="265" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">mat</text><text x="291" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">on</text><text x="317" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">sat</text><text x="343" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">sofa</text><text x="369" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">the</text><text x="90" y="99.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">a</text><rect x="96" y="82" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="122" y="82" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="148" y="82" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="174" y="82" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="200" y="82" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="226" y="82" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="252" y="82" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="278" y="82" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="82" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="82" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="356" y="82" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><text x="90" y="125.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">ate</text><rect x="96" y="108" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="125.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="122" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="174" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="252" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="108" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="125.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><text x="90" y="151.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">bone</text><rect x="96" y="134" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="122" y="134" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="134" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="90" y="177.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">cat</text><rect x="96" y="160" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="177.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="122" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="160" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="177.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><text x="90" y="203.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">dog</text><rect x="96" y="186" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="203.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="122" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="186" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="203.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><text x="90" y="229.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">fish</text><rect x="96" y="212" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="122" y="212" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="212" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="90" y="255.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">mat</text><rect x="96" y="238" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="122" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="238" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="238" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="90" y="281.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">on</text><rect x="96" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="122" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="278" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="264" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="281.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="356" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="90" y="307.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">sat</text><rect x="96" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="122" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="290" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="307.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="290" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="307.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="304" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><text x="90" y="333.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">sofa</text><rect x="96" y="316" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="122" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="316" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="316" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="90" y="359.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">the</text><rect x="96" y="342" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="122" y="342" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="148" y="342" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="174" y="342" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="200" y="342" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="226" y="342" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="252" y="342" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="278" y="342" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="342" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="342" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="356" y="342" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="277" y="159" width="27" height="27" rx="3" fill="none" stroke="#8F7406" stroke-width="2.4"/><rect x="277" y="237" width="27" height="27" rx="3" fill="none" stroke="#73B222" stroke-width="2.4"/><text x="32" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">ненулевых клеток 58 из 121</text></g><g data-key="rp"><rect x="412" y="14" width="532" height="420" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="r1" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЦЕЛЬ ДЛЯ ОДНОЙ КЛЕТКИ</text><text x="428" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">X(cat, on) = 3: cat стоял рядом с on 3 раза</text><text x="428" y="105" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="130" font-size="15" fill="#111111" text-anchor="start" font-weight="400">GloVe хочет, чтобы скалярное произведение</text><text x="428" y="155" font-size="15" fill="#111111" text-anchor="start" font-weight="400">векторов повторило логарифм счётчика:</text><foreignObject x="428" y="189" width="500" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\mathbf w_{\text{cat}}\cdot\tilde{\mathbf w}_{\text{on}} + b_{\text{cat}} + \tilde b_{\text{on}} \approx \ln X_{\text{cat},\,\text{on}}"></div></foreignObject><foreignObject x="528" y="251" width="300" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\ln 3 = 1{,}099"></div></foreignObject><text x="428" y="330" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">у слова два вектора, как у word2vec: w (слово)</text><text x="428" y="352" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">и w̃ (контекст), и по одному сдвигу b, b̃</text></g><g data-key="r2" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВЕС КЛЕТКИ f(X): РЕДКИЕ ПАРЫ ВЕСЯТ МЕНЬШЕ</text><line x1="470" y1="300" x2="890" y2="300" stroke="#5E5850" stroke-width="1.2"/><line x1="470" y1="90" x2="470" y2="300" stroke="#5E5850" stroke-width="1.2"/><path d="M473.0,292.9 L476.0,288.0 L479.0,283.7 L482.0,279.8 L485.0,276.1 L488.0,272.6 L491.0,269.3 L494.0,266.1 L497.0,262.9 L500.0,259.9 L503.0,256.9 L506.0,254.0 L509.0,251.1 L512.0,248.3 L515.0,245.6 L518.0,242.9 L521.0,240.2 L524.0,237.6 L527.0,235.1 L530.0,232.5 L533.0,230.0 L536.0,227.5 L539.0,225.0 L542.0,222.6 L545.0,220.2 L548.0,217.8 L551.0,215.5 L554.0,213.1 L557.0,210.8 L560.0,208.5 L563.0,206.2 L566.0,204.0 L569.0,201.7 L572.0,199.5 L575.0,197.3 L578.0,195.1 L581.0,192.9 L584.0,190.8 L587.0,188.6 L590.0,186.5 L593.0,184.4 L596.0,182.3 L599.0,180.2 L602.0,178.1 L605.0,176.0 L608.0,173.9 L611.0,171.9 L614.0,169.9 L617.0,167.8 L620.0,165.8 L623.0,163.8 L626.0,161.8 L629.0,159.8 L632.0,157.8 L635.0,155.9 L638.0,153.9 L641.0,151.9 L644.0,150.0 L647.0,148.1 L650.0,146.1 L653.0,144.2 L656.0,142.3 L659.0,140.4 L662.0,138.5 L665.0,136.6 L668.0,134.7 L671.0,132.9 L674.0,131.0 L677.0,129.1 L680.0,127.3 L683.0,125.4 L686.0,123.6 L689.0,121.8 L692.0,119.9 L695.0,118.1 L698.0,116.3 L701.0,114.5 L704.0,112.7 L707.0,110.9 L710.0,109.1 L713.0,109.1 L716.0,109.1 L719.0,109.1 L722.0,109.1 L725.0,109.1 L728.0,109.1 L731.0,109.1 L734.0,109.1 L737.0,109.1 L740.0,109.1 L743.0,109.1 L746.0,109.1 L749.0,109.1 L752.0,109.1 L755.0,109.1 L758.0,109.1 L761.0,109.1 L764.0,109.1 L767.0,109.1 L770.0,109.1 L773.0,109.1 L776.0,109.1 L779.0,109.1 L782.0,109.1 L785.0,109.1 L788.0,109.1 L791.0,109.1 L794.0,109.1 L797.0,109.1 L800.0,109.1 L803.0,109.1 L806.0,109.1 L809.0,109.1 L812.0,109.1 L815.0,109.1 L818.0,109.1 L821.0,109.1 L824.0,109.1 L827.0,109.1 L830.0,109.1 L833.0,109.1 L836.0,109.1 L839.0,109.1 L842.0,109.1 L845.0,109.1 L848.0,109.1 L851.0,109.1 L854.0,109.1 L857.0,109.1 L860.0,109.1 L863.0,109.1 L866.0,109.1 L869.0,109.1 L872.0,109.1 L875.0,109.1 L878.0,109.1 L881.0,109.1 L884.0,109.1 L887.0,109.1 L890.0,109.1" fill="none" stroke="#3576C0" stroke-width="2.6"/><line x1="710" y1="90" x2="710" y2="300" stroke="#C30B0A" stroke-width="1.2" stroke-dasharray="4 3"/><text x="716" y="290" font-size="12" fill="#9C0908" text-anchor="start" font-weight="400">x_max = 4</text><circle cx="530.0" cy="232.5" r="5" fill="#3576C0"/><text x="530" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><text x="530" y="222.5" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0,35</text><circle cx="590.0" cy="186.5" r="5" fill="#3576C0"/><text x="590" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><text x="590" y="176.48" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0,59</text><circle cx="650.0" cy="146.1" r="5" fill="#73B222"/><text x="650" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><text x="650" y="136.14" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0,81</text><circle cx="710.0" cy="109.1" r="5" fill="#3576C0"/><text x="710" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><text x="710" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1,00</text><circle cx="770.0" cy="109.1" r="5" fill="#3576C0"/><text x="770" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">5</text><text x="770" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1,00</text><circle cx="830.0" cy="109.1" r="5" fill="#3576C0"/><text x="830" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><text x="830" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1,00</text><text x="890" y="336" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">X (сколько раз пара встретилась)</text><text x="462" y="113.09" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="428" y="380" font-size="14" fill="#111111" text-anchor="start" font-weight="400">f(X) = min(1, (X / 4)^0,75): у X = 3 вес 0,806</text><text x="428" y="402" font-size="14" fill="#111111" text-anchor="start" font-weight="400">частые пары не перевешивают: выше x_max вес 1</text></g><g data-key="r3" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПОСЛЕ ОБУЧЕНИЯ: КЛЕТКА CAT–ON</text><text x="428" y="82" font-size="16" fill="#111111" text-anchor="start" font-weight="400">w_cat · w̃_on = 0,270</text><text x="428" y="109" font-size="16" fill="#111111" text-anchor="start" font-weight="400">b_cat = 0,518</text><text x="428" y="136" font-size="16" fill="#111111" text-anchor="start" font-weight="400">b̃_on = 0,319</text><text x="428" y="163" font-size="16" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="190" font-size="16" fill="#111111" text-anchor="start" font-weight="400">сумма = 1,107</text><text x="428" y="217" font-size="16" fill="#111111" text-anchor="start" font-weight="400">цель ln 3 = 1,099</text><text x="428" y="244" font-size="16" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="271" font-size="16" fill="#111111" text-anchor="start" font-weight="400">клетка mat–on: X = 3, цель ln 3 = 1,099,</text><text x="428" y="298" font-size="16" fill="#111111" text-anchor="start" font-weight="400">модель даёт 1,099</text></g><g data-key="r4" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПОТЕРЯ J ПО ШАГАМ СПУСКА (ЛОГАРИФМИЧЕСКИЕ ОСИ)</text><line x1="480" y1="330" x2="880" y2="330" stroke="#5E5850" stroke-width="1.2"/><line x1="480" y1="80" x2="480" y2="330" stroke="#5E5850" stroke-width="1.2"/><path d="M480.0,80.0 L599.8,155.6 L651.6,180.3 L710.6,216.0 L765.1,250.2 L825.1,296.1 L880.0,330.0" fill="none" stroke="#C30B0A" stroke-width="2.6"/><circle cx="480.0" cy="80.0" r="4" fill="#C30B0A"/><text x="486" y="72" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">76,1</text><text x="480" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><circle cx="599.8" cy="155.6" r="4" fill="#C30B0A"/><text x="605.79" y="147.61" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">3,0</text><text x="599.79" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><circle cx="651.6" cy="180.3" r="4" fill="#C30B0A"/><text x="657.56" y="172.27" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">1,1</text><text x="651.56" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><circle cx="710.6" cy="216.0" r="4" fill="#C30B0A"/><text x="716.56" y="207.96" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,229</text><text x="710.56" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><circle cx="765.1" cy="250.2" r="4" fill="#C30B0A"/><text x="771.12" y="242.16" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,053</text><text x="765.12" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">300</text><circle cx="825.1" cy="296.1" r="4" fill="#C30B0A"/><text x="831.15" y="288.13" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,007</text><text x="825.15" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">1000</text><circle cx="880.0" cy="330.0" r="4" fill="#C30B0A"/><text x="886" y="322" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,002</text><text x="880" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">3000</text><text x="880" y="366" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">шаг (AdaGrad, скорость 0,1)</text><text x="428" y="390" font-size="14" fill="#111111" text-anchor="start" font-weight="400">J = Σ f(X) · (w·w̃ + b + b̃ − ln X)² по 58 ненулевым клеткам</text></g><g data-key="r5" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЧЕСТНАЯ ОГОВОРКА: КОРПУС МАЛ</text><text x="428" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">уравнений 58 (ненулевые клетки),</text><text x="428" y="104" font-size="15" fill="#111111" text-anchor="start" font-weight="400">параметров 11·3 + 11·3 + 11 + 11 = 88</text><text x="428" y="128" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="152" font-size="15" fill="#111111" text-anchor="start" font-weight="400">таблица подгоняется почти точно многими</text><text x="428" y="176" font-size="15" fill="#111111" text-anchor="start" font-weight="400">наборами векторов; косинусы зависят от старта:</text><text x="428" y="200" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="224" font-size="15" fill="#111111" text-anchor="start" font-weight="400">cos(cat, dog) при 4 разных стартах: 0,79 … 0,995</text><text x="428" y="248" font-size="15" fill="#111111" text-anchor="start" font-weight="400">cos(fish, bone): −0,97 … 0,89</text><text x="428" y="272" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="296" font-size="15" fill="#111111" text-anchor="start" font-weight="400">на настоящем корпусе клеток миллиарды,</text><text x="428" y="320" font-size="15" fill="#111111" text-anchor="start" font-weight="400">и векторы определяются данными</text></g><g data-key="legend"><text x="480" y="456" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">жёлтая рамка: клетка cat–on · зелёная: mat–on · синее: больше счётчик · справа: что считается на этом шаге</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mat rp legend r1" data-focus="mat r1">
      <div class="step-kicker">Шаг 1 · цель</div>
      <h4>Скалярное произведение должно повторить логарифм счётчика</h4>
      <p>GloVe (2014) берёт ту же матрицу совместной встречаемости, что SVD в статье про счётчики, но не раскладывает её, а учит векторы спуском. Для каждой ненулевой клетки цель одна: <span class="math-inline" data-tex="\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \ln X_{ij}"></span>.</p><p>Клетка cat–on: пара встретилась 3 раза, <span class="math-inline" data-tex="\ln 3 \approx 1{,}099"></span>. Логарифм нужен потому, что отношение счётчиков превращается в разность логарифмов, а разность скалярных произведений линейна по векторам.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r2" data-focus="r2">
      <div class="step-kicker">Шаг 2 · вес</div>
      <h4>Вес клетки f(X)</h4>
      <p>Не все клетки одинаково надёжны: пара, встреченная один раз, может быть случайной. Поэтому ошибка каждой клетки умножается на вес <span class="math-inline" data-tex="f(X) = \min\bigl(1, (X/x_{\max})^{0{,}75}\bigr)"></span>. Мы берём <span class="math-inline" data-tex="x_{\max} = 4"></span> под наш маленький корпус; в настоящем GloVe <span class="math-inline" data-tex="x_{\max} = 100"></span>.</p><p>Для <span class="math-inline" data-tex="X = 3"></span>: <span class="math-inline" data-tex="(3/4)^{0{,}75} \approx 0{,}806"></span>. Клетки с нулём в потерю не входят совсем: <span class="math-inline" data-tex="\ln 0"></span> не определён.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r3" data-focus="r3">
      <div class="step-kicker">Шаг 3 · подгонка</div>
      <h4>Клетка cat–on после обучения: 1,107 при цели 1,099</h4>
      <p>Обучим векторы длины 3 спуском AdaGrad, 3000 шагов. Для клетки cat–on скалярное произведение 0,270 и два сдвига 0,518 и 0,319 дают в сумме 1,107, а цель <span class="math-inline" data-tex="\ln 3 = 1{,}099"></span>.</p><p>Сдвиги <span class="math-inline" data-tex="b_i"></span> и <span class="math-inline" data-tex="\tilde b_j"></span> забирают на себя частоту слова: частое слово получает большой сдвиг, и векторам остаётся описывать только связь пары.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r4" data-focus="r4">
      <div class="step-kicker">Шаг 4 · потеря</div>
      <h4>Потеря падает с 76,1 до 0,002</h4>
      <p>Потеря GloVe складывает взвешенные квадраты ошибок по всем ненулевым клеткам: <span class="math-inline" data-tex="J = \sum_{i,j} f(X_{ij})\,(\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j - \ln X_{ij})^2"></span>. Это взвешенная регрессия по клеткам матрицы, без softmax и без отрицательных примеров.</p><p>За 3000 шагов потеря упала с 76,1 до 0,002. Итоговый вектор слова в GloVe принято брать как сумму <span class="math-inline" data-tex="\mathbf w + \tilde{\mathbf w}"></span>.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r5" data-focus="r5">
      <div class="step-kicker">Шаг 5 · оговорка</div>
      <h4>На маленьком корпусе векторы не определены</h4>
      <p>Потеря почти ноль, но это не успех. Уравнений 58, а параметров 88: таблицу можно подогнать точно многими разными наборами векторов. Мы запустили обучение с четырёх разных стартов: cos(cat, dog) получался от 0,79 до 0,995, а cos(fish, bone) от −0,97 до 0,89.</p><p>Поэтому числа векторов GloVe здесь не обсуждаем: на корпусе в миллиарды слов клеток гораздо больше, чем параметров, и векторы задают данные, а не случайный старт. Для механики метода хватает и нашей таблицы.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> GloVe учит <span class="math-inline" data-tex="\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \ln X_{ij}"></span> по ненулевым клеткам с весом <span class="math-inline" data-tex="f(X)"></span>: это взвешенная регрессия логарифмов счётчиков, На нашем корпусе потеря падает до 0,0018, но 58 клеток мало для 88 параметров, и векторы зависят от старта.
</div>

---

## Часть 11. word2vec раскладывает ту же матрицу PMI

<p>
  В части 8 мы оговорились: negative sampling оптимизирует не вероятности, его оптимум связан с PMI. Проверим это числами. Возьмём корпус из статьи про счётчики, где PMI уже посчитан, и обучим на нём skip-gram с <span class="math-inline" data-tex="k = 2"></span> негативными примерами.
</p>

<div class="stage" id="stagePmi" tabindex="0">
  <div class="stage-figure">
<svg id="pmi" viewBox="0 0 960 480" role="img" aria-label="Скалярные произведения векторов skip-gram с негативными примерами против PMI минус логарифм k"><style>#pmi { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pmi-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pmi-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pmi-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pmi-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pmi-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="fr"><rect x="16" y="14" width="500" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><line x1="80" y1="410" x2="480" y2="410" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="414" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−1,5</text><text x="80" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−1,5</text><line x1="80" y1="338" x2="480" y2="338" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="342" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−1,0</text><text x="160" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−1,0</text><line x1="80" y1="266" x2="480" y2="266" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="270" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−0,5</text><text x="240" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−0,5</text><line x1="80" y1="194" x2="480" y2="194" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="198" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">0,0</text><text x="320" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,0</text><line x1="80" y1="122" x2="480" y2="122" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="126" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">0,5</text><text x="400" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,5</text><line x1="80" y1="50" x2="480" y2="50" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="54" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">1,0</text><text x="480" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">1,0</text><line x1="80" y1="410" x2="480" y2="410" stroke="#5E5850" stroke-width="1.2"/><line x1="80" y1="50" x2="80" y2="410" stroke="#5E5850" stroke-width="1.2"/><text x="280" y="448" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">PMI(w, c) − ln k  (цель из счётчиков)</text><text x="28" y="34" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">v_w · u_c  (обученные векторы)</text></g><g data-key="diag"><line x1="80" y1="410" x2="480" y2="50" stroke="#111111" stroke-width="1.3" stroke-dasharray="5 4"/><text x="474" y="66" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">v·u = PMI − ln k</text></g><g data-key="p11" data-only="1"><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="320.0" cy="194.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="320.0" cy="194.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/></g><g data-key="p3" data-only="1"><circle cx="284.3" cy="289.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="338.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="230.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="168.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="92.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="246.6" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="246.6" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="92.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="168.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="99.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="249.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="284.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="249.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="284.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="99.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="336.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.9" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="320.0" cy="263.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.9" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="336.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="211.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="283.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="283.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="320.0" cy="263.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="211.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="289.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="338.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="230.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/></g><g data-key="m11" data-only="1"><circle cx="430.9" cy="94.2" r="9" fill="none" stroke="#8F7406" stroke-width="2.4"/><text x="442.9" y="98.2" font-size="13" fill="#111111" text-anchor="start" font-weight="700">mat–on</text><circle cx="301.2" cy="211.0" r="9" fill="none" stroke="#8F7406" stroke-width="2.4"/><text x="313.15" y="214.96" font-size="13" fill="#111111" text-anchor="start" font-weight="700">cat–the</text></g><g data-key="rp"><rect x="532" y="14" width="412" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="t1" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЦЕЛЬ ИЗ СЧЁТЧИКОВ, k = 2</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">mat–on: стояли рядом 3 раза, N(mat) = 6,</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">N(on) = 24, всего пар N = 192</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI = ln(3·192 / (6·24)) = ln 4 = 1,386</text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">минус ln 2 = 0,693:  цель 0,693</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cat–the: 5 раз, N(cat) = 18, N(the) = 30</text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI = ln(5·192 / (18·30)) = 0,575</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">цель −0,118</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="292" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">всего пар с X > 0: 58</text></g><g data-key="t2" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВЕКТОРЫ ДЛИНЫ 11: ВСЕ ТОЧКИ НА ПРЯМОЙ</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">обучаем skip-gram с k = 2 негативными</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">примерами, векторы длины 11 (как словарь)</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">mat–on: v·u = 0,693</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cat–the: v·u = −0,118</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">наибольшее отклонение от цели: 0,00013</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">точки легли на диагональ: скалярное</text><text x="548" y="292" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">произведение равно PMI − ln k</text></g><g data-key="t3" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВЕКТОРЫ ДЛИНЫ 3: ОБЛАКО</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">те же счётчики, но в векторе 3 числа:</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">58 клеток нельзя повторить точно</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">корреляция с целью 0,557</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">наибольшее отклонение 1,144</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">это сжатие, как усечённый SVD</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">в статье про счётчики: 11 направлений</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">урезаны до 3</text></g><g data-key="t4" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ДВА ПУТИ К ОДНОЙ МАТРИЦЕ</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">счётчики: посчитать PPMI и разложить SVD</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">word2vec: учить v·u спуском по парам</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">в оптимуме обучение повторяет</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">матрицу PMI, сдвинутую на ln k</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">различия: SVD обнуляет отрицательные PMI,</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">word2vec взвешивает клетки частотой</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">и не хранит матрицу целиком</text></g><g data-key="legend"><text x="480" y="468" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">точка: пара слов, встретившаяся хоть раз · зелёные: векторы длины 11 · красные: длины 3 · пунктир: точное равенство</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fr diag rp legend t1" data-focus="t1">
      <div class="step-kicker">Шаг 1 · цель</div>
      <h4>Что должно получиться в оптимуме</h4>
      <p>Леви и Голдберг (2014) посчитали, к чему сходится skip-gram с негативными примерами. Для пары слов <span class="math-inline" data-tex="w"></span> и <span class="math-inline" data-tex="c"></span> потеря тянет <span class="math-inline" data-tex="\mathbf v_w\cdot\mathbf u_c"></span> вверх столько раз, сколько пара встретилась, и вниз столько раз, сколько её ожидаемо выберут как негативную: <span class="math-inline" data-tex="k\,N(w)\,N(c)/N"></span>. В равновесии</p><p><div class="math-display" data-tex="\mathbf v_w\cdot\mathbf u_c = \ln\frac{X_{wc}\,N}{N(w)\,N(c)} - \ln k = \mathrm{PMI}(w,c) - \ln k."></div></p><p>Посчитаем цель на корпусе из статьи про счётчики. Для mat–on <span class="math-inline" data-tex="\mathrm{PMI} = \ln 4"></span>, в статье про счётчики это было <span class="math-inline" data-tex="\log_2 4 = 2"></span>; здесь логарифм натуральный. Минус <span class="math-inline" data-tex="\ln 2"></span> даёт цель 0,693.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p11 m11 t2" data-focus="p11 t2">
      <div class="step-kicker">Шаг 2 · обучение</div>
      <h4>Векторы длины 11 повторяют PMI − ln k</h4>
      <p>Обучим skip-gram на тех же 192 парах с <span class="math-inline" data-tex="k = 2"></span>, взяв векторы длины 11, по числу слов: так у модели хватает чисел, чтобы повторить любую матрицу. Каждая из 58 пар легла на диагональ, наибольшее отклонение 0,00013.</p><p>mat–on: <span class="math-inline" data-tex="\mathbf v\cdot\mathbf u = 0{,}693"></span> при цели 0,693. Никакой матрицы модель не строила: она видела только пары.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p3 t3" data-focus="p3 t3">
      <div class="step-kicker">Шаг 3 · сжатие</div>
      <h4>Векторы длины 3: корреляция 0,557</h4>
      <p>Настоящие векторы короче словаря: 300 чисел на сто тысяч слов. Возьмём длину 3, как в статье про счётчики. Точки разошлись облаком, корреляция с целью 0,557.</p><p>Модель ищет лучшее приближение матрицы PMI − ln k векторами длины 3. Это то же, что делал усечённый SVD, только с другими весами клеток.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p11 p3 t4" data-focus="t4">
      <div class="step-kicker">Шаг 4 · вывод</div>
      <h4>Счётчики и обучение ищут одно и то же</h4>
      <p>Две статьи сходятся в одной формуле. Счётный путь строит PPMI и раскладывает её SVD. word2vec не строит матрицу, но в оптимуме его скалярные произведения повторяют ту же PMI, сдвинутую на <span class="math-inline" data-tex="\ln k"></span>.</p><p>Отличия в деталях: SVD обнуляет отрицательные PMI и считает все клетки одинаково важными, word2vec взвешивает пары частотой и учится потоком, не храня матрицу <span class="math-inline" data-tex="|V|\times|V|"></span>.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> в оптимуме skip-gram с <span class="math-inline" data-tex="k"></span> негативными примерами <span class="math-inline" data-tex="\mathbf v_w\cdot\mathbf u_c = \mathrm{PMI}(w,c) - \ln k"></span>: с векторами длины 11 все 58 пар легли на эту прямую с отклонением меньше 0,0002. Счётный путь (PPMI и SVD) и обучение сжимают одну и ту же матрицу, только по-разному взвешивают клетки.
</div>

---

## Часть 12. Как проверяют векторы слов

<p>
  Векторов теперь много разных: счётные, word2vec, GloVe. Чтобы сравнить их, нужны тесты, где правильный ответ известен заранее. Обычно берут три вида задач.
</p>

<div class="stage" id="stage-s64" tabindex="0"><div class="stage-figure"><svg aria-label="Семантическая близость" class="sd" id="s64" role="img" style="max-width:501px;margin:0 auto" viewbox="8 178 464 134">
<style>#s64 { font-family: Helvetica, Arial, sans-serif; } #s64 text { fill: #111111; }</style>
<defs><marker id="s64-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="hum" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="190"><div class="svg-math svg-math-md" data-tex="S_{human}(cat, dog) = 0.8" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="mod" data-only="1" style=""><foreignobject height="60" width="440" x="20" y="240"><div class="svg-math svg-math-md" data-tex="S_{model}(cat, dog) = \dfrac{v_{cat}^Tv_{dog}}{\parallel v_{cat}\parallel\parallel v_{dog}\parallel} = 0.7" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="hum" data-on="b1 hum"><div class="step-kicker">Шаг 1 из 2</div><h4>Первый тест</h4><div class="slide-points"><p class="ttl">Семантическая близость</p></div><p>Название теста.</p><div class="slide-points"><ul><li>Попросить людей оценить близость пары слов</li></ul></div><p>Слева пример: люди поставили паре cat–dog близость 0,8. Такие наборы — WordSim-353, SimLex-999, MEN — содержат сотни и тысячи пар.</p></div>
<div class="step-panel" data-focus="mod" data-on="b1 hum mod b3 b4"><div class="step-kicker">Шаг 2 из 2</div><h4>Оценка модели</h4><div class="slide-points"><ul><li>Посчитать косинусное сходство соответствующих векторов слов, выученных моделью</li></ul></div><p>Модель даёт для той же пары косинус векторов, здесь 0,7.</p><div class="slide-points"><ul><li>Для большого числа таких пар слов посчитать корреляцию между <span class="math-inline" data-tex="S_{model}"></span> и <span class="math-inline" data-tex="S_{human}"></span> и сравнить разные модели</li></ul></div><p>Абсолютные значения несопоставимы (шкала людей и косинуса разная), поэтому считают корреляцию, обычно ранговую — Спирмена.</p><div class="slide-points"><ul><li>Модель 1 лучше модели 2, если</li></ul><div class="math-display" data-tex="\begin{aligned}&amp;correlation(S_{model1}, S_{human})\\ &amp;&gt; correlation(S_{model2}, S_{human})\end{aligned}"></div></div><p>Лучше та модель, чья корреляция с людьми выше.</p></div>
</div>
</div>

<p>
  Первый тест сравнивает модель с людьми. Абсолютные числа не сравнивают: люди ставят оценки по своей шкале, а косинус живёт на своей. Поэтому считают ранговую корреляцию Спирмена: совпадает ли порядок пар.
</p>

<div class="stage" id="stage-s65" tabindex="0"><div class="stage-figure"><svg aria-label="Поиск синонимов" class="sd" id="s65" role="img" style="max-width:501px;margin:0 auto" viewbox="8 118 464 218">
<style>#s65 { font-family: Helvetica, Arial, sans-serif; } #s65 text { fill: #111111; }</style>
<defs><marker id="s65-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="c" data-only="1" style=""><foreignobject height="110" width="440" x="20" y="130"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Термин</b>: levied</p><p><b>Кандидаты</b>: {imposed, believed, requested, correlated}</p></div></foreignobject></g>
<g data-key="s" data-only="1" style=""><foreignobject height="44" width="440" x="20" y="280"><div class="svg-math svg-math-md" data-tex="\textbf{Synonym} := \underset{c\in C}{argmax}\; cosine(v_{term}, v_c)" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="c" data-on="b1 c"><div class="step-kicker">Шаг 1 из 2</div><h4>Второй тест</h4><div class="slide-points"><p class="ttl">Поиск синонимов</p></div><p>Название теста.</p><div class="slide-points"><ul><li>Дано: термин и четыре кандидата в синонимы</li></ul></div><p>Формат теста TOEFL: слово levied и четыре варианта. Правильный ответ: imposed.</p></div>
<div class="step-panel" data-focus="s" data-on="b1 c s b4"><div class="step-kicker">Шаг 2 из 2</div><h4>Ответ модели</h4><div class="slide-points"><ul><li>Выбрать кандидата с наибольшим косинусным сходством с термином</li></ul></div><p>Модель выбирает кандидата, чей вектор ближе всего к вектору термина. </p><div class="slide-points"><ul><li>Посчитать точность разных моделей и сравнить</li></ul></div><p>Для набора из 80 заданий TOEFL случайный выбор даёт 25%.</p></div>
</div>
</div>

<div class="stage" id="stage-s66" tabindex="0"><div class="stage-figure"><svg aria-label="Аналогии" class="sd" id="s66" role="img" style="max-width:501px;margin:0 auto" viewbox="8 148 464 94">
<style>#s66 { font-family: Helvetica, Arial, sans-serif; } #s66 text { fill: #111111; }</style>
<defs><marker id="s66-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="a1" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="160"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p>brother : sister :: grandson : ?</p></div></foreignobject></g>
<g data-key="a2" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="196"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p>work : works :: speak : ?</p></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="a1" data-on="b1 a1"><div class="step-kicker">Шаг 1 из 2</div><h4>Третий тест</h4><div class="slide-points"><p class="ttl">Аналогии</p></div><p>Название теста.</p><div class="slide-points"><ul><li>Семантическая аналогия: найти ближайшего соседа <span class="math-inline" data-tex="v_{sister} - v_{brother} + v_{grandson}"></span></li></ul></div><p>«brother относится к sister, как grandson к ?». Разность <span class="math-inline" data-tex="v_{sister} - v_{brother}"></span> несёт направление «мужское → женское»; прибавив его к grandson, ищем ближайший вектор (сами слова вопроса из поиска исключают). Ожидаемый ответ — granddaughter.</p></div>
<div class="step-panel" data-focus="a2" data-on="b1 a1 a2"><div class="step-kicker">Шаг 2 из 2</div><h4>Синтаксическая аналогия</h4><div class="slide-points"><ul><li>Синтаксическая аналогия: найти ближайшего соседа <span class="math-inline" data-tex="v_{works} - v_{work} + v_{speak}"></span></li></ul></div><p>Тот же приём для грамматики: направление «глагол → третье лицо ед. числа» из work/works, прибавленное к speak, должно дать speaks. Такие вопросы собраны в тестовом наборе Миколова (около 19,5 тысячи аналогий).</p></div>
</div>
</div>

<p>
  Третий тест мы уже делали в части 9 на корпусе с королями. На больших корпусах счётные и обучаемые векторы сравнимы, если одинаково настроить окно, веса и сдвиги: Леви, Голдберг и Даган (2015) показали, что разрыв в основном даёт настройка, а не сам способ.
</p>

<div class="callout">
  <strong>Главная мысль части:</strong> векторы слов проверяют тремя тестами с известным ответом: корреляция косинуса с оценками людей (WordSim-353, SimLex-999), выбор синонима из четырёх (TOEFL, случайный выбор даёт 25 %) и аналогии вида <span class="math-inline" data-tex="\mathbf x_b - \mathbf x_a + \mathbf x_c"></span>.
</div>

---

## Часть 13. От слова к тексту: контекстные векторы

<p>
  Если из всей статьи оставить одну картину, пусть это будет вторая сцена:
  вектор слова лежит строкой в матрице, встречается со всеми остальными
  векторами через скалярное произведение, и от того, насколько удачно он это
  делает, зависит, куда его подвинут на следующем шаге. Всё остальное —
  правдоподобие, negative sampling, параллелограммы — надстройки над этой одной
  операцией. И ровно поэтому у word2vec есть жёсткий потолок: одно слово — один
  вектор, а значит «swing» в нашей фразе про меч и «swing» из джазовой пластинки
  обречены делить одну строку на двоих. Снять это ограничение получилось только
  у контекстных моделей, которые считают вектор слова заново для каждого
  предложения.
</p>

<p>
  Посмотрим, как это выглядит у современной модели. Возьмём Qwen3-Embedding-0.6B: трансформер из 28 слоёв, который выдаёт векторы длины 1024. Дальше в статье он понадобится для поиска по смыслу, а пока проследим за одним словом с двумя значениями.
</p>

<div class="stage" id="stageCtx" tabindex="0">
  <div class="stage-figure">
<svg id="ctx" viewBox="0 0 960 480" role="img" aria-label="Вектор слова «салон» в трёх фразах по слоям модели: в начале одинаковый, к концу зависит от контекста"><style>#ctx { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ctx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ctx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ctx-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ctx-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ctx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="left"><rect x="16" y="14" width="420" height="400" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТРИ ФРАЗЫ СО СЛОВОМ «САЛОН»</text><text x="32" y="64" font-size="14" fill="#73B222" text-anchor="start" font-weight="700">А</text><text x="56" y="64" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Сумку до 7 кг берут с собой в салон</text><text x="32" y="110" font-size="14" fill="#73B222" text-anchor="start" font-weight="700">Б</text><text x="56" y="110" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Пассажиры прошли по трапу в салон</text><text x="32" y="156" font-size="14" fill="#C30B0A" text-anchor="start" font-weight="700">В</text><text x="56" y="156" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Маникюр сделали в новом салоне</text></g><g data-key="tok" data-only="1"><text x="32" y="222" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">СЛОВО ДЛЯ МОДЕЛИ: ТРИ ТОКЕНА</text><rect x="32" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="49.15" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·с</text><rect x="74.3" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="91.45" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">ал</text><rect x="116.6" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="133.75" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">он</text><text x="32" y="296" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">берём вектор последнего токена «он»:</text><text x="32" y="318" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">он уже знает всё слово и всё, что слева</text><text x="32" y="340" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="32" y="362" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">слой 0: таблица векторов токенов,</text><text x="32" y="384" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">одинаковая строка в любой фразе</text></g><g data-key="caus" data-only="1"><text x="32" y="222" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ФРАЗЫ НАЧИНАЮТСЯ ОДИНАКОВО</text><text x="32" y="254" font-size="14" fill="#111111" text-anchor="start" font-weight="400">В салон самолёта нельзя брать ножи</text><text x="32" y="280" font-size="14" fill="#111111" text-anchor="start" font-weight="400">В салоне красоты сделали стрижку</text><rect x="30" y="238" width="106" height="50" rx="6" fill="none" stroke="#8F7406" stroke-width="2.2"/><text x="32" y="318" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">cos векторов «салон» = 1,000</text><text x="32" y="340" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">модель Qwen читает слева направо:</text><text x="32" y="362" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">на слове «салон» она ещё не видела</text><text x="32" y="384" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">«самолёта» и «красоты»</text></g><g data-key="plot"><rect x="452" y="14" width="492" height="400" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="468" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">COS ВЕКТОРОВ «САЛОН» ПОСЛЕ КАЖДОГО СЛОЯ</text><line x1="500" y1="360" x2="920" y2="360" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="364" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,4</text><line x1="500" y1="260" x2="920" y2="260" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="264" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,6</text><line x1="500" y1="160" x2="920" y2="160" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="164" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,8</text><line x1="500" y1="60" x2="920" y2="60" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="64" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="500" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><text x="605" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">7</text><text x="710" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">14</text><text x="815" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">21</text><text x="920" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">28</text><line x1="500" y1="60" x2="500" y2="360" stroke="#5E5850" stroke-width="1.2"/><line x1="500" y1="360" x2="920" y2="360" stroke="#5E5850" stroke-width="1.2"/><text x="710" y="398" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">номер слоя (0: вход, 28: выход модели)</text></g><g data-key="p0"><circle cx="500.0" cy="60.0" r="6" fill="#111111"/><text x="512" y="54" font-size="12.5" fill="#111111" text-anchor="start" font-weight="700">слой 0: cos = 1 у всех пар</text></g><g data-key="ps"><path d="M500.0,60.0 L515.0,60.8 L530.0,61.1 L545.0,62.1 L560.0,63.7 L575.0,65.4 L590.0,66.7 L605.0,70.9 L620.0,74.6 L635.0,77.3 L650.0,77.0 L665.0,82.5 L680.0,79.6 L695.0,81.2 L710.0,86.2 L725.0,86.8 L740.0,89.6 L755.0,91.3 L770.0,87.9 L785.0,84.9 L800.0,84.8 L815.0,84.1 L830.0,81.6 L845.0,83.9 L860.0,84.0 L875.0,82.5 L890.0,82.9 L905.0,79.7 L920.0,107.3" fill="none" stroke="#73B222" stroke-width="2.6"/><text x="916" y="95.28" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">А и Б: 0,905</text></g><g data-key="pd"><path d="M500.0,60.0 L515.0,61.6 L530.0,62.7 L545.0,65.3 L560.0,69.8 L575.0,73.9 L590.0,76.9 L605.0,101.8 L620.0,137.6 L635.0,164.1 L650.0,193.1 L665.0,205.0 L680.0,187.2 L695.0,189.8 L710.0,194.6 L725.0,198.8 L740.0,198.9 L755.0,191.5 L770.0,200.9 L785.0,217.5 L800.0,198.3 L815.0,213.3 L830.0,208.0 L845.0,217.5 L860.0,235.7 L875.0,209.4 L890.0,215.4 L905.0,174.1 L920.0,346.7" fill="none" stroke="#C30B0A" stroke-width="2.6"/><text x="916" y="350.73" font-size="13" fill="#9C0908" text-anchor="end" font-weight="700">А и В: 0,427</text><text x="626" y="159.55" font-size="12.5" fill="#9C0908" text-anchor="start" font-weight="400">расходятся с 7–8 слоя</text></g><g data-key="legend"><text x="480" y="462" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">зелёные: салон самолёта · красный: салон красоты · линии: косинус векторов одного слова в двух фразах</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="left plot legend tok p0" data-focus="tok p0">
      <div class="step-kicker">Шаг 1 · слой 0</div>
      <h4>Одно слово: один вектор из таблицы</h4>
      <p>У word2vec у слова один вектор на все случаи. Но «салон» в «берут с собой в салон» и «маникюр сделали в салоне» значит разное. Посмотрим, что с этим делает Qwen3-Embedding. Модель режет слово на токены, «салон» на три: «с», «ал», «он».</p><p>На входе, в слое 0, каждый токен берёт свою строку из таблицы векторов токенов. Строка одна и та же в любой фразе, поэтому косинус векторов «салон» во всех трёх фразах равен 1.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok p0 ps" data-focus="ps">
      <div class="step-kicker">Шаг 2 · слои</div>
      <h4>Слои подмешивают контекст</h4>
      <p>Дальше вектор проходит 28 слоёв трансформера. В каждом слое внимание добавляет к вектору токена информацию из токенов слева, как в <a href="article.html?slug=self-attention">статье про self-attention</a>. К выходу вектор описывает уже не токен, а токен в этой фразе.</p><p>Фразы А и Б про салон самолёта. Косинус их векторов «салон» почти не падает: 0,948 на 14-м слое и 0,905 на выходе.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok p0 ps pd" data-focus="pd">
      <div class="step-kicker">Шаг 3 · смысл</div>
      <h4>Разный смысл: векторы расходятся</h4>
      <p>Фраза В про салон красоты. До 7-го слоя её вектор «салон» почти такой же, как во фразе А (0,966), потом расходится: 0,734 на 10-м слое и 0,427 на выходе. Пара Б и В на выходе: 0,474.</p><p>Слово одно, векторы разные. Такие векторы называют контекстными: они зависят от фразы.</p>
    </div>
    <div class="step-panel" data-on="left plot legend caus p0 ps pd" data-focus="caus">
      <div class="step-kicker">Шаг 4 · слева направо</div>
      <h4>Qwen видит только то, что слева</h4>
      <p>Ещё две фразы: «В салон самолёта нельзя брать ножи» и «В салоне красоты сделали стрижку». Косинус векторов «салон» в них равен 1,000: векторы совпали.</p><p>Qwen3 устроена как GPT: каждый токен видит только токены слева, а «самолёта» и «красоты» стоят справа от «салона». Модели вроде BERT видят фразу в обе стороны и такого не делают. Для Qwen из этого следует важное: всю фразу видит только последний токен. Это пригодится в части 14.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok ps pd" data-focus="ps pd">
      <div class="step-kicker">Шаг 5 · итог</div>
      <h4>Выход модели: по вектору на токен</h4>
      <p>На выходе у модели не один вектор, а по вектору из 1 024 чисел на каждый токен. Абзац №7 «Животное до 8 кг летит в салоне в переноске.» модель режет на 23 токенов, значит, на выходе матрица 23 × 1 024.</p><p>Для поиска нужен один вектор на весь текст. Как его получить из матрицы, разберём дальше.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> трансформер выдаёт по вектору на токен, и вектор зависит от фразы, Вектор «салон» во фразах про самолёт и про маникюр на входе одинаковый (cos 1), а на выходе 28-го слоя cos 0,427. Qwen читает слева направо: весь текст видит только последний токен.
</div>

---

## Часть 14. Один вектор на текст: пулинг

<p>
  Для поиска нужен один вектор на целый текст, а модель выдаёт матрицу: по строке на токен. Проверять будем на справочнике путешественника: 12 коротких абзацев про ручную кладь, багаж, возврат билета, погоду в Астане, и 27 вопросов к ним, написанных так, как спрашивают люди. Для каждого вопроса известен верный абзац.
</p>

<div class="stage" id="stagePool" tabindex="0">
  <div class="stage-figure">
<svg id="pol" viewBox="0 0 960 470" role="img" aria-label="Пулинг: среднее, первый токен и последний токен из матрицы векторов токенов"><style>#pol { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pol-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pol-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pol-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pol-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pol-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="mat"><rect x="16" y="14" width="420" height="230" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВЫХОД МОДЕЛИ: 4 ТОКЕНА × 3 ЧИСЛА</text><text x="188" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">число 1</text><text x="264" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">число 2</text><text x="340" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">число 3</text><text x="138" y="94" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Ручная</text><rect x="152" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,2</text><rect x="228" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,9</text><rect x="304" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−0,1</text><text x="138" y="132" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·кладь</text><rect x="152" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,6</text><rect x="228" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,3</text><rect x="304" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,4</text><text x="138" y="170" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">:</text><rect x="152" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,1</text><rect x="228" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−0,2</text><rect x="304" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,8</text><text x="138" y="208" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">конец</text><rect x="152" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="228" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,4</text><rect x="304" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,6</text></g><g data-key="hlf" data-only="1"><rect x="150" y="70" width="228" height="38" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="hll" data-only="1"><rect x="150" y="184" width="228" height="38" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="hlm" data-only="1"><rect x="150" y="70" width="228" height="152" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="mask"><rect x="16" y="256" width="420" height="160" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="280" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КОГО ВИДИТ ТОКЕН (ЧИТАЕТ СЛЕВА НАПРАВО)</text><text x="140" y="296" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Ручная</text><rect x="152" y="280" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="212" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="242" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="324" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·кладь</text><rect x="152" y="308" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="308" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="308" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="242" y="308" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="352" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">:</text><rect x="152" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="242" y="336" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="380" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">конец</text><rect x="152" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="242" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><text x="290" y="300" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">строка: токен</text><text x="290" y="320" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">зелёное: кого он видит</text><text x="290" y="340" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400"></text><text x="290" y="360" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">первый видит себя,</text><text x="290" y="380" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">последний видит всех</text></g><g data-key="mrow0" data-only="1"><rect x="150" y="278" width="124" height="28" rx="4" fill="none" stroke="#C30B0A" stroke-width="2.4"/></g><g data-key="mrow3" data-only="1"><rect x="150" y="362" width="124" height="28" rx="4" fill="none" stroke="#73B222" stroke-width="2.6"/></g><g data-key="rp"><rect x="452" y="14" width="492" height="402" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="v0" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НУЖЕН ОДИН ВЕКТОР НА ТЕКСТ</text><text x="472" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">из матрицы T × d сделать вектор длины d</text><text x="472" y="106" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="132" font-size="15" fill="#111111" text-anchor="start" font-weight="400">три способа:</text><text x="472" y="158" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· среднее по всем токенам (mean)</text><text x="472" y="184" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· вектор первого токена (CLS)</text><text x="472" y="210" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· вектор последнего токена (last token)</text><text x="472" y="236" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="262" font-size="15" fill="#111111" text-anchor="start" font-weight="400">здесь T = 4, d = 3; у Qwen3-Embedding</text><text x="472" y="288" font-size="15" fill="#111111" text-anchor="start" font-weight="400">T зависит от текста, d = 1 024</text></g><g data-key="vm" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">MEAN: СРЕДНЕЕ ПО СТОЛБЦАМ</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">среднее</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,35</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,35</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,425</text><text x="472" y="150" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">каждый столбец: сумма делённая на 4</text><text x="472" y="174" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="198" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">все токены вклад одинаковый,</text><text x="472" y="222" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">включая служебные</text></g><g data-key="vf" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПЕРВЫЙ ТОКЕН (CLS)</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">первый</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,2</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,9</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">-0,1</text><text x="472" y="150" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">в BERT первый токен [CLS] видит всю фразу</text><text x="472" y="174" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">и обучен её описывать</text><text x="472" y="198" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="222" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">в Qwen первый токен видит только себя:</text><text x="472" y="246" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">фразы с одинаковым началом</text><text x="472" y="270" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">получат один и тот же вектор</text></g><g data-key="vl" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПОСЛЕДНИЙ ТОКЕН</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">последний</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,5</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,4</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,6</text><text x="472" y="150" font-size="14" fill="#111111" text-anchor="start" font-weight="700">длина 1</text><rect x="640" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="682" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,57</text><rect x="730" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="772" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,456</text><rect x="820" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="862" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,684</text><text x="472" y="210" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">длина вектора: 0,877</text><text x="472" y="234" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">делим каждое число на длину</text><text x="472" y="258" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="282" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">токен «конец» добавляет токенизатор;</text><text x="472" y="306" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">он видит весь текст: так берёт</text><text x="472" y="330" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Qwen3-Embedding</text></g><g data-key="vr" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПОИСК ПО 27 ВОПРОСАМ: ВЕРНЫЙ АБЗАЦ ПЕРВЫМ</text><text x="560" y="106" font-size="15" fill="#111111" text-anchor="end" font-weight="700">последний</text><rect x="576" y="80" width="244.44" height="38" rx="5" fill="#73B222" stroke="#73B222" stroke-width="1"/><text x="828.44" y="106" font-size="15" fill="#111111" text-anchor="start" font-weight="700">22 из 27</text><text x="560" y="170" font-size="15" fill="#111111" text-anchor="end" font-weight="700">среднее</text><rect x="576" y="144" width="122.22" height="38" rx="5" fill="#3576C0" stroke="#3576C0" stroke-width="1"/><text x="706.22" y="170" font-size="15" fill="#111111" text-anchor="start" font-weight="700">11 из 27</text><text x="560" y="234" font-size="15" fill="#111111" text-anchor="end" font-weight="700">первый</text><rect x="576" y="208" width="33.33" height="38" rx="5" fill="#C30B0A" stroke="#C30B0A" stroke-width="1"/><text x="617.33" y="234" font-size="15" fill="#111111" text-anchor="start" font-weight="700">3 из 27</text><text x="472" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400">одна и та же модель, меняется только</text><text x="472" y="323" font-size="14" fill="#111111" text-anchor="start" font-weight="400">способ свернуть матрицу в вектор</text><text x="472" y="346" font-size="14" fill="#111111" text-anchor="start" font-weight="400">у всех вопросов первый токен «In»:</text><text x="472" y="369" font-size="14" fill="#111111" text-anchor="start" font-weight="400">cos любых двух вопросов = 1,000</text></g><g data-key="legend"><text x="480" y="452" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">числа матрицы условные (3 вместо 1024) · результат поиска справа: настоящий, Qwen3-Embedding-0.6B на 27 вопросах</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mat mask rp legend v0" data-focus="mat">
      <div class="step-kicker">Шаг 1 · задача</div>
      <h4>Из матрицы сделать один вектор</h4>
      <p>Модель вернула по вектору на токен. Для поиска нужен один вектор на текст: его сравнивают с вектором вопроса. Операцию, которая сворачивает матрицу в вектор, называют пулингом (pooling).</p><p>Разберём три способа на маленькой матрице: 4 токена, по 3 числа в векторе. Числа условные; настоящий результат каждого способа в последнем шаге.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vm hlm" data-focus="vm hlm">
      <div class="step-kicker">Шаг 2 · среднее</div>
      <h4>Mean pooling: среднее по токенам</h4>
      <p>Самый простой способ: сложить векторы всех токенов и разделить на их число. Первое число: <span class="math-inline" data-tex="(0{,}2 + 0{,}6 + 0{,}1 + 0{,}5)/4 = 0{,}35"></span>. Так же второе и третье: 0,35 и 0,425.</p><p>Все токены входят с одинаковым весом. Mean pooling берут модели, обученные с ним, например многие модели sentence-transformers, построенные на BERT.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vf hlf mrow0" data-focus="vf hlf mrow0">
      <div class="step-kicker">Шаг 3 · первый</div>
      <h4>Первый токен: в BERT работает, в Qwen нет</h4>
      <p>В BERT первый токен служебный, [CLS]. BERT видит фразу в обе стороны, и [CLS] при обучении учится описывать всю фразу. Его вектор и берут как вектор текста.</p><p>В Qwen первый токен видит только себя: внизу слева первая строка маски. Его вектор зависит от одного первого токена фразы.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vl hll mrow3" data-focus="vl hll mrow3">
      <div class="step-kicker">Шаг 4 · последний</div>
      <h4>Последний токен видит весь текст</h4>
      <p>Токенизатор Qwen3-Embedding дописывает в конец текста служебный токен «&lt;|endoftext|&gt;». Он последний и видит все токены слева: нижняя строка маски. Его вектор и есть вектор текста: так модель обучали, в её настройках стоит <code>pooling_mode_lasttoken: true</code>.</p><p>Потом вектор делят на его длину: <span class="math-inline" data-tex="\sqrt{0{,}5^2 + 0{,}4^2 + 0{,}6^2} = 0{,}877"></span>. У всех векторов длина 1, и косинус равен простому скалярному произведению.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vr" data-focus="vr">
      <div class="step-kicker">Шаг 5 · проверка</div>
      <h4>Последний токен: 22 из 27, первый: 3</h4>
      <p>Возьмём настоящую Qwen3-Embedding и 27 вопросов к справочнику. Последний токен нашёл верный абзац в 22 вопросах, среднее в 11, первый токен в 3.</p><p>С первым токеном всё объяснимо: каждый вопрос начинается с инструкции «Instruct: …», первый токен у всех «In», и векторы всех вопросов совпали (косинус 1,000). Вывод: пулинг берут тот, с которым модель обучали.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="worked-example">
<div class="worked-label">Пулинг на матрице 4 × 3</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">число 1</div><div class="math-display worked-trace-math" data-tex="\dfrac{0{,}2 + 0{,}6 + 0{,}1 + 0{,}5}{4} = 0{,}35"></div><div class="worked-trace-note">среднее столбца</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">число 2</div><div class="math-display worked-trace-math" data-tex="\dfrac{0{,}9 + 0{,}3 + -0{,}2 + 0{,}4}{4} = 0{,}35"></div><div class="worked-trace-note">среднее столбца</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">число 3</div><div class="math-display worked-trace-math" data-tex="\dfrac{-0{,}1 + 0{,}4 + 0{,}8 + 0{,}6}{4} = 0{,}425"></div><div class="worked-trace-note">среднее столбца</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">длина</div><div class="math-display worked-trace-math" data-tex="|\mathbf h_4| = \sqrt{0{,}5^2 + 0{,}4^2 + 0{,}6^2} = \sqrt{0{,}77} = 0{,}877"></div><div class="worked-trace-note">последний токен</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">норма</div><div class="math-display worked-trace-math" data-tex="\dfrac{\mathbf h_4}{|\mathbf h_4|} = (0{,}57,\ 0{,}456,\ 0{,}684)"></div><div class="worked-trace-note">длина стала 1</div></div>
</div>
<p class="worked-reading">После нормировки косинус двух векторов равен их скалярному произведению: делить на длины 1 не нужно. Поэтому базы векторов часто считают просто скалярное произведение.</p>
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> пулинг сворачивает матрицу векторов токенов в один вектор: среднее, первый токен или последний. Брать надо тот, с которым модель обучали. Qwen3-Embedding обучена с последним токеном и нормировкой до длины 1: так она находит 22 вопросов из 27, со средним 11, с первым токеном 3.
</div>

---

## Часть 15. Языковая модель и модель эмбеддингов

<p>
  Раз трансформер даёт хорошие векторы токенов, может быть, годится любая языковая модель? Проверим на Qwen3-0.6B: у неё та же архитектура и тот же размер, что у Qwen3-Embedding-0.6B. Обучение эмбеддера устроено как negative sampling из части 8, только парами служат вопрос и подходящий текст.
</p>

<div class="stage" id="stageLm" tabindex="0">
  <div class="stage-figure">
<svg id="lme" viewBox="0 0 960 500" role="img" aria-label="Языковая модель и модель эмбеддингов одного размера: косинусы, вероятности и контрастная потеря"><style>#lme { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lme-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lme-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lme-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="lme-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="lme-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frL"><rect x="16" y="14" width="456" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3-0.6B: ЯЗЫКОВАЯ МОДЕЛЬ</text></g><g data-key="spL" data-only="1"><text x="36" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">28 слоёв, вектор 1024 числа</text><text x="36" y="101" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">0,6 млрд параметров</text><text x="36" y="126" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="36" y="151" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">обучена угадывать следующий токен</text><text x="36" y="176" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">вектор: последний токен</text><text x="36" y="201" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="36" y="226" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">та же архитектура, что справа</text></g><g data-key="hmL" data-only="1"><text x="196" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№7</text><text x="296" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№8</text><text x="396" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№9</text><text x="136" y="102" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">кошка</text><rect x="148" y="76" width="96" height="40" rx="5" fill="#94B6DE" stroke="#73B222" stroke-width="2.2"/><text x="196" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0,977</text><rect x="248" y="76" width="96" height="40" rx="5" fill="#CCDCEF" stroke="#FFFFFF" stroke-width="1"/><text x="296" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,963</text><rect x="348" y="76" width="96" height="40" rx="5" fill="#B4CCE8" stroke="#FFFFFF" stroke-width="1"/><text x="396" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,969</text><text x="136" y="146" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">погода</text><rect x="148" y="120" width="96" height="40" rx="5" fill="#8AB0DB" stroke="#FFFFFF" stroke-width="1"/><text x="196" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0,979</text><rect x="248" y="120" width="96" height="40" rx="5" fill="#B2CBE7" stroke="#73B222" stroke-width="2.2"/><text x="296" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0,969</text><rect x="348" y="120" width="96" height="40" rx="5" fill="#A3C1E2" stroke="#FFFFFF" stroke-width="1"/><text x="396" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,973</text><text x="136" y="190" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">аэропорт</text><rect x="148" y="164" width="96" height="40" rx="5" fill="#8FB3DC" stroke="#FFFFFF" stroke-width="1"/><text x="196" y="190" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0,978</text><rect x="248" y="164" width="96" height="40" rx="5" fill="#CCDCEF" stroke="#FFFFFF" stroke-width="1"/><text x="296" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,963</text><rect x="348" y="164" width="96" height="40" rx="5" fill="#AFC9E6" stroke="#73B222" stroke-width="2.2"/><text x="396" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0,970</text><text x="36" y="232" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">cos(вопрос, абзац); диагональ: верные пары</text></g><g data-key="pL"><text x="36" y="266" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">SOFTMAX СТРОКИ ПРИ τ = 0,05 И ПОТЕРЯ</text><text x="136" y="296" font-size="13" fill="#111111" text-anchor="end" font-weight="700">кошка</text><text x="196" y="296" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,383</text><text x="276" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,290</text><text x="356" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,326</text><text x="436" y="296" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,959</text><text x="136" y="322" font-size="13" fill="#111111" text-anchor="end" font-weight="700">погода</text><text x="196" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,369</text><text x="276" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,304</text><text x="356" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,327</text><text x="436" y="322" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">1,191</text><text x="136" y="348" font-size="13" fill="#111111" text-anchor="end" font-weight="700">аэропорт</text><text x="196" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,386</text><text x="276" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,286</text><text x="356" y="348" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,329</text><text x="436" y="348" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">1,112</text><text x="436" y="270" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">потеря</text><text x="36" y="386" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">средняя потеря L = 1,088</text></g><g data-key="sumL"><text x="36" y="424" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">27 вопросов: верно 4, все cos от 0,932 до 0,981</text></g><g data-key="frR"><rect x="488" y="14" width="456" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="504" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3-EMBEDDING-0.6B: ЭМБЕДДЕР</text></g><g data-key="spR" data-only="1"><text x="508" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">28 слоёв, вектор 1024 числа</text><text x="508" y="101" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">0,6 млрд параметров</text><text x="508" y="126" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="508" y="151" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">дообучена сближать вопрос</text><text x="508" y="176" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">и подходящий ответ</text><text x="508" y="201" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="508" y="226" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">вектор: последний токен</text></g><g data-key="hmR" data-only="1"><text x="668" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№7</text><text x="768" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№8</text><text x="868" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№9</text><text x="608" y="102" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">кошка</text><rect x="620" y="76" width="96" height="40" rx="5" fill="#90B4DC" stroke="#73B222" stroke-width="2.2"/><text x="668" y="102" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0,440</text><rect x="720" y="76" width="96" height="40" rx="5" fill="#CFDEF0" stroke="#FFFFFF" stroke-width="1"/><text x="768" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,191</text><rect x="820" y="76" width="96" height="40" rx="5" fill="#B3CCE7" stroke="#FFFFFF" stroke-width="1"/><text x="868" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,299</text><text x="608" y="146" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">погода</text><rect x="620" y="120" width="96" height="40" rx="5" fill="#D9E5F3" stroke="#FFFFFF" stroke-width="1"/><text x="668" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,152</text><rect x="720" y="120" width="96" height="40" rx="5" fill="#3878C1" stroke="#73B222" stroke-width="2.2"/><text x="768" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0,787</text><rect x="820" y="120" width="96" height="40" rx="5" fill="#85ADD9" stroke="#FFFFFF" stroke-width="1"/><text x="868" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0,482</text><text x="608" y="190" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">аэропорт</text><rect x="620" y="164" width="96" height="40" rx="5" fill="#B5CDE8" stroke="#FFFFFF" stroke-width="1"/><text x="668" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,291</text><rect x="720" y="164" width="96" height="40" rx="5" fill="#C1D5EC" stroke="#FFFFFF" stroke-width="1"/><text x="768" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,246</text><rect x="820" y="164" width="96" height="40" rx="5" fill="#719FD3" stroke="#73B222" stroke-width="2.2"/><text x="868" y="190" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0,563</text><text x="508" y="232" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">cos(вопрос, абзац); диагональ: верные пары</text></g><g data-key="pR"><text x="508" y="266" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">SOFTMAX СТРОКИ ПРИ τ = 0,05 И ПОТЕРЯ</text><text x="608" y="296" font-size="13" fill="#111111" text-anchor="end" font-weight="700">кошка</text><text x="668" y="296" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,938</text><text x="748" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,006</text><text x="828" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,056</text><text x="908" y="296" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,064</text><text x="608" y="322" font-size="13" fill="#111111" text-anchor="end" font-weight="700">погода</text><text x="668" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,000</text><text x="748" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,998</text><text x="828" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,002</text><text x="908" y="322" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,002</text><text x="608" y="348" font-size="13" fill="#111111" text-anchor="end" font-weight="700">аэропорт</text><text x="668" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,004</text><text x="748" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,002</text><text x="828" y="348" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,994</text><text x="908" y="348" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,006</text><text x="908" y="270" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">потеря</text><text x="508" y="386" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">средняя потеря L = 0,024</text></g><g data-key="sumR"><text x="508" y="424" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">27 вопросов: верно 22, cos от 0,083 до 0,787</text></g><g data-key="legend"><text x="480" y="482" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">строки: вопросы про кошку, погоду, аэропорт · столбцы: их верные абзацы · синее: больше косинус (у каждой модели своя шкала)</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frL frR legend spL spR" data-focus="frL frR">
      <div class="step-kicker">Шаг 1 · две модели</div>
      <h4>Одинаковые сети, разное обучение</h4>
      <p>Слева Qwen3-0.6B, языковая модель из прошлых статей серии. Справа Qwen3-Embedding-0.6B. Устроены они одинаково: 28 слоёв трансформера, вектор токена из 1024 чисел, около 600 млн параметров. Эмбеддер получили из языковой модели того же семейства дообучением.</p><p>Разница только в задаче обучения. Языковую модель учили угадывать следующий токен. Эмбеддер учили, чтобы вектор вопроса был близок к вектору подходящего ответа.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR" data-focus="hmL">
      <div class="step-kicker">Шаг 2 · языковая модель</div>
      <h4>Языковая модель: всё похоже на всё</h4>
      <p>Возьмём у языковой модели вектор последнего токена так же, как у эмбеддера, и сравним три вопроса с тремя абзацами. Все девять косинусов между 0,963 и 0,979.</p><p>Векторы языковой модели смотрят почти в одну сторону: это известное свойство, анизотропия. Последний токен такой модели готовится предсказать следующее слово, а не описать смысл текста.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR sumL" data-focus="sumL">
      <div class="step-kicker">Шаг 3 · весь справочник</div>
      <h4>Языковая модель: 4 из 27</h4>
      <p>На всех 27 вопросах языковая модель нашла верный абзац в 4 случаях, хуже, чем TF-IDF (10). Все её косинусы лежат между 0,932 и 0,981.</p><p>Значит, просто взять большую модель мало: её надо научить делать векторы.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR sumL pL" data-focus="pL">
      <div class="step-kicker">Шаг 4 · контрастная потеря</div>
      <h4>Как учат эмбеддер: верный ответ против чужих</h4>
      <p>Эмбеддер учат на парах «вопрос, подходящий абзац». В пачке из нескольких пар для каждого вопроса верный абзац свой, а абзацы других пар служат неверными. Строку косинусов делят на температуру <span class="math-inline" data-tex="\tau"></span> и пропускают через softmax, как в <a href="article.html?slug=softmax-regression-full-cycle">softmax-регрессии</a>: получается вероятность каждого абзаца. Потеря равна <span class="math-inline" data-tex="-\ln"></span> вероятности верного.</p><p>У языковой модели вероятности почти равные, около 1/3, потеря 1,088, это почти <span class="math-inline" data-tex="\ln 3 \approx 1{,}099"></span>: модель не отличает верный абзац от чужих.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL hmR sumL pL pR" data-focus="hmR pR">
      <div class="step-kicker">Шаг 5 · эмбеддер</div>
      <h4>Эмбеддер: потеря 0,024</h4>
      <p>У эмбеддера на диагонали 0,440, 0,787 и 0,563, а вне диагонали меньше. После деления на <span class="math-inline" data-tex="\tau = 0{,}05"></span> разница растёт в 20 раз, и вероятности верных абзацев 0,938, 0,998, 0,994. Потеря 0,024.</p><p>Такое обучение называют контрастным: оно сближает векторы верных пар и раздвигает чужие. В настоящем обучении таких пар миллионы.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL hmR pL pR sumL sumR" data-focus="sumR">
      <div class="step-kicker">Шаг 6 · итог</div>
      <h4>Эмбеддер: 22 из 27</h4>
      <p>На всех 27 вопросах эмбеддер нашёл верный абзац в 22 случаях. Косинусы разбросаны от 0,083 до 0,787: у модели появилась шкала «близко, далеко».</p><p>Энкодер в широком смысле переводит текст в векторы токенов. Эмбеддер равен энкодеру, пулингу и нормировке, обученным вместе на задаче сходства. Модели для поиска берут только такие.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>


### Считаем руками: контрастная потеря для вопроса про кошку

<p>
  Строку косинусов <span class="math-inline" data-tex="\mathbf s"></span> делим на температуру <span class="math-inline" data-tex="\tau"></span>, превращаем в вероятности softmax и берём минус логарифм вероятности верного абзаца:
  <span class="math-inline" data-tex="\ell = -\ln \frac{e^{s_{\text{верн}}/\tau}}{\sum_j e^{s_j/\tau}}"></span>. Такую потерю называют InfoNCE. Маленькая <span class="math-inline" data-tex="\tau"></span> растягивает разницу косинусов: 0,1 превращается в 2.
</p>


<div class="worked-example">
<div class="worked-label">Эмбеддер</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">эмбеддер</div><div class="math-display worked-trace-math" data-tex="\mathbf s = (0{,}44,\ 0{,}191,\ 0{,}299)"></div><div class="worked-trace-note">кошка: №7, №8, №9</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">делим</div><div class="math-display worked-trace-math" data-tex="\mathbf s / \tau = (8{,}81,\ 3{,}83,\ 5{,}99)"></div><div class="worked-trace-note">τ = 0,05</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">softmax</div><div class="math-display worked-trace-math" data-tex="p_7 = \dfrac{e^{8{,}81}}{e^{8{,}81} + e^{3{,}83} + e^{5{,}99}} = \dfrac{1}{1 + e^{-4{,}98} + e^{-2{,}82}} = 0{,}938"></div><div class="worked-trace-note">делим верх и низ на первую экспоненту</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">потеря</div><div class="math-display worked-trace-math" data-tex="\ell = -\ln 0{,}938 = 0{,}064"></div><div class="worked-trace-note">для первого вопроса</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Языковая модель</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">языковая</div><div class="math-display worked-trace-math" data-tex="\mathbf s = (0{,}977,\ 0{,}963,\ 0{,}969)"></div><div class="worked-trace-note">кошка: №7, №8, №9</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">делим</div><div class="math-display worked-trace-math" data-tex="\mathbf s / \tau = (19{,}53,\ 19{,}25,\ 19{,}37)"></div><div class="worked-trace-note">τ = 0,05</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">softmax</div><div class="math-display worked-trace-math" data-tex="p_7 = \dfrac{e^{19{,}53}}{e^{19{,}53} + e^{19{,}25} + e^{19{,}37}} = \dfrac{1}{1 + e^{-0{,}28} + e^{-0{,}16}} = 0{,}383"></div><div class="worked-trace-note">делим верх и низ на первую экспоненту</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">потеря</div><div class="math-display worked-trace-math" data-tex="\ell = -\ln 0{,}383 = 0{,}959"></div><div class="worked-trace-note">для первого вопроса</div></div>
</div>
<p class="worked-reading">У языковой модели косинусы отличаются в третьем знаке, и даже после деления на τ вероятность верного абзаца 0,383, почти 1/3. Средняя потеря по трём вопросам: эмбеддер 0,024, языковая модель 1,088. Обучение эмбеддера и есть спуск по этой потере.</p>
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> языковая модель и эмбеддер одного размера дают совсем разные векторы: 4 и 22 верных из 27. Эмбеддер дообучают контрастной потерей: вектор вопроса тянут к своему тексту и отталкивают от чужих, как центр и контекст в word2vec.
</div>

---

## Часть 16. Справочник в векторах

<p>
  Соберём всё вместе. Qwen3-Embedding переводит каждый абзац в вектор из 1024 чисел длины 1, к вопросу дописывается инструкция «найди абзацы, которые отвечают на запрос», близость считается скалярным произведением. Для сравнения тот же поиск через TF-IDF из <a href="article.html?slug=word-vectors-count-based">статьи про счётчики</a>: вектор абзаца из весов слов.
</p>

<div class="stage" id="stageMap" tabindex="0">
  <div class="stage-figure">
<svg id="map" viewBox="0 0 960 520" role="img" aria-label="Абзацы справочника на карте и ближайшие абзацы к четырём вопросам"><style>#map { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="map-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="map-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="map-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="map-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="map-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="fr"><rect x="16" y="14" width="584" height="470" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КАРТА АБЗАЦЕВ: 1024 ЧИСЛА → 2 (PCA)</text><circle cx="60.0" cy="110.3" r="7" fill="#3576C0"/><text x="54" y="94.25" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№1 ручная кладь</text><circle cx="150.5" cy="161.0" r="7" fill="#3576C0"/><text x="162.49" y="165.98" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№2 багаж</text><circle cx="296.2" cy="407.0" r="7" fill="#8F7406"/><text x="308.21" y="411.98" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№3 возврат билета</text><circle cx="286.6" cy="378.8" r="7" fill="#8F7406"/><text x="298.6" y="383.8" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№4 регистрация</text><circle cx="326.4" cy="440.0" r="7" fill="#8F7406"/><text x="338.44" y="445" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№5 опоздание</text><circle cx="103.0" cy="113.2" r="7" fill="#3576C0"/><text x="116.96" y="116.18" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№6 жидкости</text><circle cx="115.2" cy="129.8" r="7" fill="#3576C0"/><text x="111.18" y="155.83" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№7 животные</text><circle cx="555.7" cy="60.0" r="7" fill="#73B222"/><text x="543.66" y="65" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№8 погода</text><circle cx="531.9" cy="175.3" r="7" fill="#73B222"/><text x="519.92" y="180.32" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№9 такси</text><circle cx="536.3" cy="103.3" r="7" fill="#73B222"/><text x="524.31" y="108.3" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№10 Байтерек</text><circle cx="560.0" cy="219.4" r="7" fill="#73B222"/><text x="548" y="224.44" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№11 гостиница</text><circle cx="183.3" cy="203.5" r="7" fill="#3576C0"/><text x="195.3" y="208.53" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№12 пауэрбанк</text></g><g data-key="rp"><rect x="616" y="14" width="328" height="470" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="intro" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КАК ЧИТАТЬ КАРТУ</text><text x="632" y="72" font-size="15" fill="#111111" text-anchor="start" font-weight="400">каждый абзац: 1024 числа</text><text x="632" y="97" font-size="15" fill="#111111" text-anchor="start" font-weight="400">на карте только два: PCA</text><text x="632" y="122" font-size="15" fill="#111111" text-anchor="start" font-weight="400">сохраняет 38 % разброса</text><text x="632" y="147" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="632" y="172" font-size="15" fill="#111111" text-anchor="start" font-weight="400">синие: что брать в самолёт</text><text x="632" y="197" font-size="15" fill="#111111" text-anchor="start" font-weight="400">жёлтые: билет и рейс</text><text x="632" y="222" font-size="15" fill="#111111" text-anchor="start" font-weight="400">зелёные: Астана</text><text x="632" y="247" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="632" y="272" font-size="15" fill="#111111" text-anchor="start" font-weight="400">косинус считаем во всех</text><text x="632" y="297" font-size="15" fill="#111111" text-anchor="start" font-weight="400">1024 числах, не по карте</text></g><g data-key="q1" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВОПРОС 15</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Сколько стоит перевезти</text><text x="632" y="92" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">кошку?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: БЛИЖАЙШИЕ</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. №7 животные</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,440</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №2 багаж</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,343</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №9 такси</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,299</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: БЛИЖАЙШИЕ</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">все 12 косинусов равны 0</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">верный абзац: №7 животные</text></g><g data-key="q1r" data-only="1"><circle cx="115.2" cy="129.8" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="150.5" cy="161.0" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="531.9" cy="175.3" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q2" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВОПРОС 17</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Какая погода в Астане зимой?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: БЛИЖАЙШИЕ</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. №8 погода</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,787</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №11 гостиница</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,518</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №10 Байтерек</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,514</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: БЛИЖАЙШИЕ</text><text x="632" y="288" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1. №9 такси</text><text x="928" y="288" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,306</text><text x="632" y="312" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №11 гостиница</text><text x="928" y="312" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,291</text><text x="632" y="336" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №10 Байтерек</text><text x="928" y="336" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,273</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">верный абзац: №8 погода</text></g><g data-key="q2r" data-only="1"><circle cx="555.7" cy="60.0" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="560.0" cy="219.4" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="536.3" cy="103.3" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q3" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВОПРОС 24</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Где переночевать?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: БЛИЖАЙШИЕ</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. №11 гостиница</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,381</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №5 опоздание</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,314</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №7 животные</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,293</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: БЛИЖАЙШИЕ</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">все 12 косинусов равны 0</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">верный абзац: №11 гостиница</text><text x="632" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">одно слово, и ни одного</text><text x="632" y="430" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">общего с абзацем</text></g><g data-key="q3r" data-only="1"><circle cx="560.0" cy="219.4" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="326.4" cy="440.0" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="115.2" cy="129.8" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q4" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВОПРОС 12</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Можно ли взять в самолёт</text><text x="632" y="92" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">шампунь?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: БЛИЖАЙШИЕ</text><text x="632" y="168" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1. №12 пауэрбанк</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,428</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №7 животные</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,363</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №3 возврат билета</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,361</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: БЛИЖАЙШИЕ</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">все 12 косинусов равны 0</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">верный абзац: №6 жидкости</text><text x="632" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">шампунь: жидкость, но вектор</text><text x="632" y="430" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">выбрал соседа по теме</text></g><g data-key="q4r" data-only="1"><circle cx="183.3" cy="203.5" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="115.2" cy="129.8" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="296.2" cy="407.0" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="sum" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВСЕ 27 ВОПРОСОВ</text><text x="632" y="76" font-size="16" fill="#5F9420" text-anchor="start" font-weight="700">Qwen3: верно 22 из 27</text><text x="632" y="102" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">TF-IDF: верно 10 из 27</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОШИБКИ QWEN3: ВОПРОС → ВЫБРАЛ</text><text x="632" y="168" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Сколько килограммов вещей можно…</text><text x="648" y="186" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №7 животные (нужен №1)</text><text x="632" y="212" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Что разрешено пронести на борт?</text><text x="648" y="230" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №12 пауэрбанк (нужен №1)</text><text x="632" y="256" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Можно ли сдать билет?</text><text x="648" y="274" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №5 опоздание (нужен №3)</text><text x="632" y="300" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Можно ли взять в самолёт шампунь?</text><text x="648" y="318" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №12 пауэрбанк (нужен №6)</text><text x="632" y="344" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Можно ли везти духи в салоне?</text><text x="648" y="362" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №12 пауэрбанк (нужен №6)</text></g><g data-key="legend"><text x="480" y="506" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">кольца: три ближайших абзаца по Qwen3 (зелёное первое, синее второе, серое третье) · справа: то же списком и TF-IDF для сравнения</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fr rp legend intro" data-focus="fr">
      <div class="step-kicker">Шаг 1 · карта</div>
      <h4>Двенадцать абзацев как точки</h4>
      <p>Переведём все 12 абзацев в векторы Qwen3-Embedding. Чтобы их увидеть, сожмём 1024 числа до двух <a href="article.html?slug=pca-full-cycle">методом главных компонент</a>. Карта сохраняет 38 % разброса, поэтому она грубая, но группы видны: что брать в самолёт слева, Астана справа, билеты и рейсы внизу.</p><p>Никто не говорил модели про темы: группы сложились сами, из смысла текстов.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q1 q1r" data-focus="q1 q1r">
      <div class="step-kicker">Шаг 2 · кошка</div>
      <h4>Вопрос про кошку</h4>
      <p>Вопрос про перевозку кошки. Ближайший абзац №7 про животных (0,440), дальше №2 про багаж и №9 про такси. У TF-IDF на этот вопрос нет ни одного ненулевого косинуса.</p><p>Кольца показывают три ближайших абзаца. Близость посчитана во всех 1024 числах: положение на карте только подсказка.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q2 q2r" data-focus="q2 q2r">
      <div class="step-kicker">Шаг 3 · погода</div>
      <h4>Вопрос про погоду</h4>
      <p>«Какая погода в Астане зимой?» Qwen3 уверенно выбирает №8 про мороз: 0,787, второй абзац отстаёт на 0,269. TF-IDF выбрал абзац про такси из-за слова «Астана».</p><p>Модель связала «зимой» с «в декабре» и «погода» с «мороз» и «ветер», хотя общих слов нет.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q3 q3r" data-focus="q3 q3r">
      <div class="step-kicker">Шаг 4 · переночевать</div>
      <h4>Одно слово в вопросе</h4>
      <p>«Где переночевать?» После подготовки в вопросе одно слово, и его нет в справочнике. Qwen3 выбрал №11 про гостиницу: 0,381.</p><p>Косинус невысокий, но для поиска важно только то, что верный абзац выше остальных.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q4 q4r" data-focus="q4 q4r">
      <div class="step-kicker">Шаг 5 · ошибка</div>
      <h4>Где эмбеддинг ошибается</h4>
      <p>«Можно ли взять в самолёт шампунь?» Нужен №6 про жидкости до 100 мл. Qwen3 поставил первым №12 про пауэрбанк (0,428), №6 только 5-й (0,337).</p><p>Вектор поймал тему «что можно взять в салон», но не то, что шампунь это жидкость. Такие ошибки исправляют в следующих статьях: гибридным поиском со словами и переранжированием.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend sum" data-focus="sum">
      <div class="step-kicker">Шаг 6 · итог</div>
      <h4>Итог: 22 против 10</h4>
      <p>На всех 27 вопросах Qwen3 нашёл верный абзац первым в 22, TF-IDF в 10. Все пять ошибок Qwen3 внутри одной темы: вопросы про ручную кладь и жидкости ушли к соседним абзацам про салон, «сдать билет» ушёл к опозданию на рейс.</p><p>Ошибки TF-IDF другие: нет общих слов или совпало не то слово. Методы ошибаются по-разному, поэтому в поиске их часто складывают.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Теперь все вопросы. Сравните, где ошибаются методы: TF-IDF там, где нет общих слов, эмбеддинг там, где рядом абзац той же темы.
</p>

<div class="sv-live" id="cmpLive">
  <div class="sv-live-head"><strong>Интерактив: TF-IDF против эмбеддингов на 27 вопросах</strong>
    <p>Выберите вопрос. Слева косинусы TF-IDF, справа косинусы Qwen3-Embedding-0.6B; зелёным верный абзац. Числа посчитаны заранее теми же моделями, что в статье.
    Шкалы у методов разные, сравнивайте порядок абзацев, а не величину.</p></div>
  <select class="tv-sel" id="cmpQ"></select>
  <div class="sv-btns" id="cmpPre" style="margin-top:10px"></div>
  <div class="tv-two"><div><h5>TF-IDF</h5><div class="tv-rows" id="cmpTf"></div></div><div><h5>Qwen3-Embedding</h5><div class="tv-rows" id="cmpEm"></div></div></div>
  <div class="sv-metrics" style="margin-top:12px"><div class="sv-metric"><span>TF-IDF: место верного</span><strong id="cmpTfR">—</strong></div><div class="sv-metric"><span>Qwen3: место верного</span><strong id="cmpEmR">—</strong></div></div>
  <p class="sv-note" id="cmpNote"></p>
</div>
<script>
(function () {
  var root = document.getElementById('cmpLive'); if (!root) return;
  var DATA = {"q": ["Сколько килограммов вещей можно взять с собой в самолёт?", "Что разрешено пронести на борт?", "Какую сумку пустят в салон?", "Сколько весит чемодан, который сдают?", "Сколько килограммов можно сдать в багаж?", "Можно ли сдать билет?", "Верните деньги за билет", "Хочу отказаться от поездки, вернут ли деньги?", "Когда нужно быть в аэропорту?", "До какого времени можно зарегистрироваться?", "Я опоздал на самолёт, что делать?", "Можно ли взять в самолёт шампунь?", "Сколько воды можно пронести?", "Можно ли везти духи в салоне?", "Сколько стоит перевезти кошку?", "Можно ли лететь с собакой?", "Какая погода в Астане зимой?", "Нужна ли тёплая куртка?", "Холодно ли там в декабре?", "Как добраться из аэропорта в город?", "Сколько ехать до центра?", "Где посмотреть на город сверху?", "Что посмотреть в Астане?", "Где переночевать?", "Когда бронировать отель?", "Можно ли сдать в багаж зарядку для телефона?", "Куда положить внешний аккумулятор?"], "t": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3, 4, 5, 5, 5, 6, 6, 7, 7, 7, 8, 8, 9, 9, 10, 10, 11, 11], "tf": [[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.553548, 0.0, 0.0, 0.0, 0.0, 0.186983, 0.190696, 0.0, 0.0, 0.0, 0.0, 0.172456], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.0, 0.3375, 0.0, 0.30974, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.518019, 0.0, 0.201802, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.277883, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.302512, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.449976, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.360661, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.175357, 0.0, 0.0, 0.0, 0.0, 0.186983, 0.190696, 0.0, 0.0, 0.0, 0.0, 0.544392], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.497568, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.267834, 0.306405, 0.273443, 0.291315, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.393333, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.449976, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.593143, 0.224692, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.267834, 0.306405, 0.273443, 0.291315, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.427817, 0.0], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]], "em": [[0.529673, 0.497613, 0.405726, 0.305817, 0.216547, 0.324305, 0.534721, 0.1275, 0.259161, 0.135586, 0.197981, 0.374327], [0.366024, 0.386888, 0.371125, 0.277422, 0.291975, 0.298255, 0.456635, 0.144714, 0.238347, 0.168024, 0.21619, 0.477509], [0.563409, 0.337857, 0.228785, 0.243327, 0.216955, 0.53385, 0.329096, 0.165463, 0.167009, 0.156244, 0.129611, 0.429054], [0.538876, 0.618966, 0.31135, 0.160637, 0.203797, 0.207444, 0.41436, 0.179584, 0.228518, 0.182271, 0.150584, 0.367195], [0.494112, 0.657338, 0.370218, 0.266931, 0.2253, 0.314843, 0.527276, 0.138171, 0.241733, 0.15688, 0.184435, 0.437581], [0.22286, 0.34513, 0.4735, 0.326499, 0.485168, 0.15901, 0.249636, 0.148048, 0.238604, 0.263885, 0.252371, 0.395462], [0.181803, 0.254033, 0.594605, 0.315471, 0.584762, 0.092612, 0.159423, 0.112619, 0.26373, 0.239867, 0.25367, 0.257643], [0.256499, 0.318051, 0.535802, 0.312584, 0.435045, 0.146801, 0.203534, 0.197645, 0.256688, 0.203638, 0.302302, 0.363533], [0.245019, 0.307103, 0.426349, 0.488947, 0.349348, 0.207137, 0.269104, 0.270828, 0.45034, 0.281408, 0.445972, 0.419555], [0.165518, 0.276337, 0.241368, 0.504597, 0.225506, 0.199944, 0.200834, 0.188725, 0.18165, 0.168103, 0.243863, 0.122781], [0.218123, 0.237097, 0.477197, 0.437106, 0.5119, 0.147877, 0.257446, 0.13228, 0.3334, 0.125679, 0.307116, 0.30742], [0.337193, 0.267466, 0.36129, 0.298348, 0.273223, 0.337122, 0.363361, 0.170347, 0.285473, 0.176331, 0.238819, 0.427728], [0.366969, 0.28126, 0.191288, 0.180455, 0.102269, 0.456147, 0.410433, 0.146908, 0.224534, 0.115937, 0.154755, 0.252309], [0.360648, 0.238625, 0.230394, 0.207543, 0.166798, 0.386744, 0.372223, 0.177422, 0.181156, 0.149514, 0.205697, 0.404167], [0.297953, 0.342955, 0.251437, 0.126502, 0.192588, 0.178683, 0.440385, 0.191401, 0.299448, 0.208042, 0.21879, 0.236507], [0.146451, 0.218631, 0.348408, 0.270719, 0.229534, 0.12324, 0.468962, 0.227552, 0.291257, 0.204242, 0.217686, 0.336902], [0.121782, 0.186931, 0.120779, 0.107887, 0.094461, 0.127442, 0.151548, 0.786872, 0.481518, 0.514269, 0.517979, 0.148248], [0.2093, 0.138918, 0.133434, 0.14176, 0.196451, 0.147446, 0.177915, 0.244637, 0.118399, 0.16342, 0.221408, 0.232001], [0.119732, 0.152436, 0.116366, 0.139524, 0.09232, 0.165628, 0.157727, 0.643568, 0.139421, 0.180884, 0.181973, 0.188573], [0.207915, 0.21796, 0.366637, 0.321908, 0.274384, 0.165962, 0.291399, 0.246196, 0.563138, 0.28419, 0.347938, 0.322394], [0.299915, 0.277318, 0.276428, 0.356204, 0.228617, 0.246075, 0.323556, 0.20677, 0.621746, 0.35928, 0.277733, 0.293343], [0.140763, 0.12859, 0.163511, 0.137731, 0.166308, 0.130158, 0.23525, 0.191048, 0.256053, 0.404437, 0.207908, 0.189741], [0.126143, 0.144994, 0.126113, 0.083, 0.120661, 0.113126, 0.133165, 0.520801, 0.4888, 0.644472, 0.529867, 0.170099], [0.149072, 0.175632, 0.284789, 0.206149, 0.313914, 0.181355, 0.293269, 0.272133, 0.233921, 0.279499, 0.380918, 0.284256], [0.167759, 0.199596, 0.319633, 0.35352, 0.317835, 0.126139, 0.17702, 0.20891, 0.236157, 0.201228, 0.539744, 0.280431], [0.359689, 0.42374, 0.326594, 0.212673, 0.260336, 0.242369, 0.390636, 0.138719, 0.242222, 0.157627, 0.233971, 0.432414], [0.30868, 0.243226, 0.145437, 0.127502, 0.159057, 0.238229, 0.18695, 0.137487, 0.164694, 0.164138, 0.168962, 0.318834]]}, SHORT = ["ручная кладь", "багаж", "возврат билета", "регистрация", "опоздание", "жидкости", "животные", "погода", "такси", "Байтерек", "гостиница", "пауэрбанк"];
  function rows(el, scores, target, mx) {
    var h = '';
    scores.forEach(function (s, i) {
      h += '<div class="tv-row' + (i === target ? ' ok' : '') + '"><span>№' + (i + 1) + ' ' + SHORT[i] + '</span><div class="tv-bar"><i style="width:' + (mx > 0 ? 100 * Math.max(s, 0) / mx : 0) + '%"></i></div><b>' + s.toFixed(3).replace('.', ',') + '</b></div>';
    });
    el.innerHTML = h;
  }
  var s = document.getElementById('cmpQ'), pb = document.getElementById('cmpPre');
  DATA.q.forEach(function (q, i) { var o = document.createElement('option'); o.value = i; o.textContent = (i + 1) + '. ' + q; s.appendChild(o); });
  [[14, 'кошка'], [16, 'погода'], [23, 'переночевать'], [11, 'шампунь'], [5, 'сдать билет']].forEach(function (p) {
    var b = document.createElement('button'); b.type = 'button'; b.textContent = p[1]; b.addEventListener('click', function () { s.value = p[0]; draw(); }); pb.appendChild(b); });
  s.addEventListener('change', draw);
  function rank(sc, t) { if (Math.max.apply(null, sc) <= 0) return 0; var r = 1; sc.forEach(function (x, i) { if (i !== t && x > sc[t]) r++; }); return r; }
  function draw() {
    var i = +s.value, t = DATA.t[i], a = DATA.tf[i], b = DATA.em[i];
    rows(document.getElementById('cmpTf'), a, t, Math.max.apply(null, a));
    rows(document.getElementById('cmpEm'), b, t, Math.max.apply(null, b));
    var ra = rank(a, t), rb = rank(b, t);
    document.getElementById('cmpTfR').textContent = ra ? ra + ' из 12' : 'все нули';
    document.getElementById('cmpEmR').textContent = rb + ' из 12';
    var note;
    if (!ra) note = 'У вопроса нет ни одного слова из словаря справочника: TF-IDF не может выбрать ничего. Эмбеддинг ' + (rb === 1 ? 'нашёл верный абзац по смыслу.' : 'тоже ошибся, верный абзац у него ' + rb + '-й.');
    else if (ra === 1 && rb === 1) note = 'Оба метода нашли верный абзац: у вопроса есть общие с ним слова, и смысл тот же.';
    else if (rb === 1) note = 'TF-IDF зацепился не за то слово, эмбеддинг нашёл верный абзац по смыслу.';
    else if (ra === 1) note = 'Здесь общее слово помогло TF-IDF, а эмбеддинг ушёл к соседнему абзацу той же темы.';
    else note = 'Ошиблись оба. Посмотрите, куда ушёл эмбеддинг: обычно в абзац той же темы.';
    document.getElementById('cmpNote').textContent = note;
  }
  s.value = 14; draw();
})();
</script>

<p>
  Модель эмбеддингов выбирают по рейтингу MTEB и проверяют на своих вопросах: двадцати или тридцати размеченных вопросов, как у нас, хватает, чтобы увидеть разницу.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>что смотреть</th><th>что это</th><th>у Qwen3-Embedding-0.6B</th></tr>
  <tr><td>размерность</td><td>сколько чисел в векторе: память и скорость поиска</td><td>1 024; можно обрезать до 32–1024</td></tr>
  <tr><td>длина текста</td><td>сколько токенов модель прочитает</td><td>32 768 токенов</td></tr>
  <tr><td>языки</td><td>на чём обучали пары</td><td>больше 100 языков</td></tr>
  <tr><td>инструкция</td><td>нужен ли префикс к вопросу</td><td>«Instruct: … Query:» для вопросов</td></tr>
  <tr><td>пулинг</td><td>как сворачивать матрицу</td><td>последний токен, длина 1</td></tr>
  <tr><td>качество</td><td>рейтинг MTEB на похожей задаче</td><td>проверять на своих данных</td></tr>
</table></div>

<p>
  Размерность стоит денег: вектор из 1024 чисел по 4 байта занимает 4 КБ, миллион абзацев займёт 4 ГБ. Qwen3-Embedding обучена так, что первые числа вектора важнее последних (Matryoshka Representation Learning): вектор можно обрезать и снова нормировать. На наших вопросах:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>чисел в векторе</th><th>32</th><th>64</th><th>128</th><th>256</th><th>512</th><th>1024</th></tr>
  <tr><td>верно из 27</td><td>14</td><td>15</td><td>20</td><td>19</td><td>21</td><td>22</td></tr>
</table></div>

<p>
  Со 128 числами найдено 20 вопросов, со всеми 1024 числами 22. Как искать ближайшие векторы среди миллионов и где их хранить, следующая статья маршрута.
</p>

<div class="callout">
  <strong>Главная мысль части:</strong> эмбеддинги Qwen3 нашли верный абзац в 22 вопросах из 27, TF-IDF в 10. Эмбеддинг справляется с синонимами и перефразировкой, а ошибается внутри темы: «шампунь» ушёл к абзацу про пауэрбанк. Методы ошибаются по-разному, поэтому в поиске их складывают.
</div>

---

## Часть 17. От схем к коду

<p>
  Весь код статьи в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">ноутбуке для Colab</a>. Первый кусок повторяет прямой проход части 2 на тех же весах: вероятности 0,1204 и 0,1295 и потеря 2,0803 на пару.
</p>

```python
W_in = np.array([[-0.078, 0.018, 0.033], [0.068, 0.170, -0.109], [-0.158, -0.081, -0.151], [0.150, 0.064, 0.145],
                 [-0.097, -0.055, 0.188], [0.036, 0.071, 0.059], [0.168, -0.060, -0.058], [0.098, 0.015, 0.096]])   # веса из части 2
U = np.array([[0.192, 0.176, 0.012], [0.070, 0.061, -0.046], [-0.066, 0.117, 0.083], [0.014, 0.006, -0.044],
              [-0.012, 0.067, 0.147], [0.013, 0.111, -0.097], [0.016, 0.175, -0.198], [-0.028, -0.016, 0.148]])

def softmax(z):
    e = np.exp(z - z.max())
    return e / e.sum()

h = W_in[ix["passes"]]                         # умножение на one-hot = взять строку
p = softmax(U @ h)
print("p:", {w: round(float(x), 4) for w, x in zip(vocab, p)})
loss = -np.log(p[ix["who"]]) - np.log(p[ix["the"]])
print("потеря двух пар:", loss.round(4), " на пару:", (loss / 2).round(4), " ln 8 =", np.log(8).round(4))

# вывод:
# p: {'man': 0.1282, 'passes': 0.1254, 'sentence': 0.1237, 'should': 0.1238, 'swing': 0.1223, 'sword': 0.1267, 'the': 0.1295, 'who': 0.1204}
# потеря двух пар: 4.1606  на пару: 2.0803  ln 8 = 2.0794
```

<p>
  Второй считает ошибку «предсказание минус правда» и делает шаг 0,05 (часть 4).
</p>

```python
e = 2 * p.copy()                               # два контекстных слова: сумма двух векторов ошибки
e[ix["who"]] -= 1
e[ix["the"]] -= 1
grad_U = np.outer(e, h)
grad_h = U.T @ e
print("e =", e.round(4))
print("grad h =", grad_h.round(4))
W2, U2 = W_in.copy(), U - 0.05 * grad_U
W2[ix["passes"]] -= 0.05 * grad_h
p2 = softmax(U2 @ W2[ix["passes"]])
print("после шага 0,05: p(who) =", p2[ix["who"]].round(4), " p(the) =", p2[ix["the"]].round(4))

# вывод:
# e = [ 0.2563  0.2509  0.2474  0.2475  0.2445  0.2534 -0.7409 -0.7592]
# grad h = [0.0637 0.0179 0.0469]
# после шага 0,05: p(who) = 0.1206  p(the) = 0.1298
```

<p>
  Третий проверяет часть 11: спуск по ожидаемой потере skip-gram с <span class="math-inline" data-tex="k = 2"></span> приводит скалярные произведения к PMI − ln k.
</p>

```python
CORPUS = ["the cat ate the fish", "the dog ate the fish", "a cat ate a bone", "a dog ate a bone",
          "the cat sat on the mat", "the dog sat on the mat", "a cat sat on a sofa", "a dog sat on a sofa",
          "the cat ate the bone", "the dog sat on the sofa", "a cat sat on a mat", "a dog ate a fish"]   # корпус статьи про счётчики
V = sorted({w for s in CORPUS for w in s.split()})
jx = {w: i for i, w in enumerate(V)}
X = np.zeros((11, 11))
for s in CORPUS:
    t = s.split()
    for i, w in enumerate(t):
        for j in range(max(0, i - 2), min(len(t), i + 3)):
            if j != i:
                X[jx[w], jx[t[j]]] += 1
N, Nw, k = X.sum(), X.sum(1), 2
EXP = k * np.outer(Nw, Nw) / N                 # сколько раз пару ожидаемо возьмут как негативную
sig = lambda z: 1 / (1 + np.exp(-z))

def sgns(d, steps=60000, lr=0.05, seed=0):
    """спуск по ожидаемой потере skip-gram с k негативными примерами"""
    rng = np.random.default_rng(seed)
    Wv, Cu = rng.normal(0, 0.1, (11, d)), rng.normal(0, 0.1, (11, d))
    for _ in range(steps):
        S = Wv @ Cu.T
        G = X * (1 - sig(S)) - EXP * sig(S)
        Wv, Cu = Wv + lr * G @ Cu / N * 11, Cu + lr * G.T @ Wv / N * 11
    return Wv @ Cu.T

mask = X > 0
target = np.log(np.where(mask, X, 1) * N / np.outer(Nw, Nw)) - np.log(k)     # PMI − ln k
for d in (11, 3):
    S = sgns(d)
    print(f"d = {d:2d}: mat–on v·u = {S[jx['mat'], jx['on']]:.4f} (цель {target[jx['mat'], jx['on']]:.4f}),",
          f"max отклонение {np.abs(S - target)[mask].max():.5f}, корреляция {np.corrcoef(S[mask], target[mask])[0, 1]:.3f}")

# вывод:
# d = 11: mat–on v·u = 0.6931 (цель 0.6931), max отклонение 0.00013, корреляция 1.000
# d =  3: mat–on v·u = -0.4503 (цель 0.6931), max отклонение 1.14365, корреляция 0.557
```

<p>
  Четвёртый ищет по справочнику эмбеддингами через sentence-transformers (часть 16), пятый разбирает, что внутри: последний токен и нормировка (часть 14).
</p>

```python
from sentence_transformers import SentenceTransformer

emb = SentenceTransformer("Qwen/Qwen3-Embedding-0.6B", model_kwargs={"dtype": torch.float32})
D = emb.encode(DOCS)                                          # длина каждого вектора 1
Q = emb.encode([q for q, _ in QUERIES], prompt_name="query")  # к вопросу дописывается инструкция
S_em = Q @ D.T
hits = sum(S_em[i].argmax() == t for i, (_, t) in enumerate(QUERIES))
print(D.shape, "длина вектора:", np.linalg.norm(D[6]).round(4))
print(f"Qwen3: верный абзац первым в {hits} из {len(QUERIES)}")
i = 14
print(QUERIES[i][0], "→ №", S_em[i].argmax() + 1, S_em[i].round(3))

# вывод:
# (12, 1024) длина вектора: 1.0
# Qwen3: верный абзац первым в 22 из 27
# Сколько стоит перевезти кошку? → № 7 [0.298 0.343 0.251 0.127 0.193 0.179 0.44  0.191 0.299 0.208 0.219 0.237]
```

```python
from transformers import AutoTokenizer, AutoModel

tok = AutoTokenizer.from_pretrained("Qwen/Qwen3-Embedding-0.6B", padding_side="left")
model = AutoModel.from_pretrained("Qwen/Qwen3-Embedding-0.6B", dtype=torch.float32).eval()

def embed(texts, pool="last"):
    batch = tok(texts, padding=True, return_tensors="pt")    # токенизатор сам дописывает <|endoftext|>
    with torch.no_grad():
        H = model(**batch).last_hidden_state                  # (тексты, токены, 1024)
    mask = batch["attention_mask"]
    if pool == "last":                                        # паддинг слева: последний токен у всех на месте -1
        v = H[:, -1]
    elif pool == "mean":
        v = (H * mask[..., None]).sum(1) / mask.sum(1, keepdim=True)
    else:                                                     # первый настоящий токен
        v = H[torch.arange(len(texts)), mask.argmax(1)]
    return torch.nn.functional.normalize(v, dim=-1).numpy()

print(tok.convert_ids_to_tokens(tok("Ручная кладь")["input_ids"])[-1])
print("разница с sentence-transformers:", np.abs(embed(DOCS) - D).max())
prompt = emb.prompts["query"]
for pool in ["last", "mean", "first"]:
    s = embed([prompt + q for q, _ in QUERIES], pool) @ embed(DOCS, pool).T
    print(pool, "верно:", sum(s[i].argmax() == t for i, (_, t) in enumerate(QUERIES)))

# вывод:
# <|endoftext|>
# разница с sentence-transformers: 2.6635826e-07
# last верно: 22
# mean верно: 11
# first верно: 3
```

<div class="callout">
  <strong>Главная мысль части:</strong> skip-gram помещается в десяток строк NumPy: строка матрицы, softmax, ошибка <span class="math-inline" data-tex="\hat{\mathbf y} - \mathbf y"></span> и два внешних произведения. Эмбеддер для текстов вызывается одной строкой <code>encode</code>, а внутри у него те же векторы токенов, последний токен и деление на длину.
</div>

---

## Часть 18. Что важно уметь восстановить по памяти

<div class="end-list"><ol>
<li><strong>Данные берутся из текста.</strong> Скользящее окно превращает
  корпус в пары «центр → контекст». Разметка не нужна, поэтому корпус может быть
  любого размера.</li>
<li><strong>Модель — две матрицы <code>V × N</code>.</strong> Строка
  <code>W_in</code> — вектор слова как центра, строка <code>U</code> — как
  контекста. Скрытый слой равен строке <code>W_in</code>: умножение на one-hot —
  это индексирование.</li>
<li><strong>У слова два вектора не случайно.</strong> С одним набором член
  <span class="math-inline" data-tex="\exp(\lVert v \rVert^2)"></span> в знаменателе
  прижимал бы все векторы к нулю. После обучения косинус между двумя векторами
  одного слова оказался −0,9751.</li>
<li><strong>Потеря — средний отрицательный логарифм правдоподобия.</strong>
  Верхний ориентир <code>ln V</code> (полное незнание), нижний — условная
  энтропия корпуса. В нашем примере путь от 2,0782 до 0,9092, пройдено 99,2 %.</li>
<li><strong>Градиент равен <code>ŷ − y</code>.</strong> Отсюда
  <code>grad U = e ⊗ h</code> и <code>grad v_c = Uᵀ e</code>. Правильные слова
  притягиваются к вектору центра, все остальные отталкиваются.</li>
<li><strong>Skip-gram и CBOW различаются одним шагом.</strong> В CBOW векторы
  контекста усредняются и поправка делится на <code>C</code>; в skip-gram
  ошибки по контекстным словам складываются, а меняется строка центра.</li>
<li><strong>Полный softmax неприменим.</strong> 33,6 мс на пару при
  <code>V = 100 000</code> против 13,2 мкс у negative sampling — разница в 2541 раз.</li>
<li><strong>Negative sampling меняет задачу.</strong> Бинарная классификация
  «настоящая пара или подделка», <code>k</code> отрицательных примеров тянутся из
  распределения частот в степени 3/4, вероятностной интерпретации у результата
  больше нет.</li>
<li><strong>Близость векторов — это близость контекстов.</strong> Слова с
  одинаковыми соседями получают одинаковые векторы; отсюда же и главная слабость
  метода — антонимы оказываются похожими.</li>
<li><strong>Аналогии — побочный эффект.</strong> Признак, одинаково меняющий
  контекст, даёт одинаковый сдвиг вектора, и четыре слова становятся вершинами
  параллелограмма.</li>
<li>GloVe учит скалярное произведение повторять логарифм счётчика с весом клетки; на маленьком корпусе векторы не определены.</li><li>В оптимуме skip-gram с k негативными примерами v·u = PMI − ln k: счётный и обучаемый пути сжимают одну матрицу.</li><li>Векторы слов проверяют корреляцией с оценками людей, выбором синонима и аналогиями.</li><li>Трансформер даёт контекстные векторы; один вектор на текст получают пулингом, у Qwen3-Embedding это последний токен.</li><li>Эмбеддер дообучают контрастной потерей на парах «вопрос, текст»; языковая модель того же размера без этого даёт плохие векторы (4 из 27 против 22).</li></ol></div>

<p>
  Следующая статья маршрута о том, как искать ближайшие векторы среди миллионов: точный перебор, приближённый поиск и векторные базы.
</p>

<p class="tiny">
  Все числа в статье получены прогоном на NumPy и округлены до четырёх знаков.
  Начальные веса корпуса A совпадают с приложенным разбором размерностей;
  аналитические градиенты сверены с центральными разностями (расхождение
  1,4·10⁻¹⁰ для skip-gram и 1,6·10⁻¹⁰ для negative sampling). Корпус A — фраза
  из десяти токенов, корпус B — двенадцать синтетических предложений, собранных
  специально для демонстрации аналогии; в обоих случаях данные учебные, а не
  взятые из реального текста. Замеры скорости сделаны на одном ядре и зависят от
  машины: важна не абсолютная величина, а отношение.
 Справочник путешественника и вопросы к нему придуманы для примера; векторы текстов посчитаны моделями Qwen3-Embedding-0.6B и Qwen3-0.6B на процессоре, код в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">ноутбуке</a>. GloVe: J. Pennington и др., 2014; word2vec и PMI: O. Levy, Y. Goldberg, 2014.</p>
