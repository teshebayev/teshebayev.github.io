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
  Санақ әдістері сөз векторын көршілерді санап, кестені қысу арқылы алады. word2vec ештеңе санамайды: ол векторды шағын желінің оқытылатын параметрі деп жариялайды, желіге мәтіндегі көршілерді тапқызады да, параметрлерді өзіне қалдырады. Эмбеддингтердің үйреншікті қасиеттері (синонимдердің жақындығы, «king − man + woman» аналогиясы) осы бейімдеудің жанама нәтижесі болып шығады.
</p>

<p>
  Бұл <a href="article.html?slug=word-vectors-count-based">санақ векторлары туралы мақаланың</a> жалғасы: онда вектор «сөз × контекст» матрицасынан, PPMI мен қысқартылған SVD-ден құрылды. Мұнда әңгіменің екінші жартысы, болжаушы модельдер: басынан аяғына дейін нақты сандармен skip-gram мен CBOW, шығын функциясы, градиент, negative sampling, аналогиялар геометриясы, GloVe және оқытудың сол PMI матрицасына қалай қайтып келетіні. Соңында тұтас мәтіндердің векторларына көшеміз: контекстік модельдер және векторлық іздеу басталатын эмбеддерлер. Код <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">Colab ноутбугінде</a>.
</p>

<div aria-label="Мақаладағы түстердің мәні" class="semantic-key">
<span><i style="background:#3576C0"></i>деректер мен құрылым</span> <span><i style="background:#C29E08"></i>операция мен параметр</span> <span><i style="background:#73B222"></i>нәтиже</span> <span><i style="background:#C30B0A"></i>қате мен градиент</span>
</div>

<div class="callout-blue">
<strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, схеманың тек жарық бөлігіне қараңыз. Объектілер орнында қалады, қадам сайын есептелетін нәрсе ғана өзгереді. Көрініс таңдалып тұрғанда бағыттама пернелері жұмыс істейді.
</div>

## 1-бөлім. Ешкім белгілемеген белгілемелер

<p>
  Санақ тәсілі мен болжау тәсілі бір есепті шешеді және бір дистрибутивтік гипотезаға сүйенеді: сөзді оның қандай сөздердің арасында кездесетіні сипаттайды. Айырмашылық әрі қарай не істейтінінде. Санақ әдісі бірге кездесу кестесін құрып, оны салмақтайды да, жіктеу арқылы қысады. word2vec бұл кестені ешқашан құрмайды. Ол мәтінді «міне орталық сөз, көршісін тап» түріндегі ұсақ тапсырмалар ағынына айналдырады және солармен салмақтары сөз векторлары болатын модельді оқытады.
</p>

<p>
  Алдымен мынаны көру керек: <strong>оқыту мысалдары мәтіннің өзінен алынады</strong>. Корпус бойымен ені <code>m</code> терезе жылжиды; терезенің ортасындағы сөз <strong>орталық</strong> сөз деп, терезедегі қалған сөздер <strong>контекст</strong> деп аталады. Терезенің әр орны дайын «кіріс → нысана» жұптарын береді. Қолмен белгілеудің керегі жоқ, сондықтан корпус қалағанша үлкен бола алады: бұл әдістің басты практикалық артықшылығы.
</p>

<p>
  Бір сөйлемді алып, оны бүкіл мақала бойы қолданамыз: <em>the man who passes the sentence should swing the sword</em>. Он токен, сегіз түрлі сөз, терезе <code>m = 1</code>.
</p>

<p>Одан деректер жиыны қалай шығатынын қадамдап көрейік.</p>

<div class="stage" id="stageWn" tabindex="0">
<div class="stage-figure">
<svg aria-label="Жылжымалы терезе мәтінді орталық-контекст жұптарына айналдырады" id="wn" role="img" viewbox="0 0 960 620">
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
<text class="cap" x="30" y="26">корпус: 10 токен, солдан оңға қарай оқимыз</text>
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
<text class="cape" text-anchor="end" x="922" y="26">терезе m = 1</text>
</g>
<g data-key="roles">
<rect fill="none" height="48" rx="9" stroke="#73B222" stroke-width="2.6" width="88" x="297" y="45"></rect>
<text class="capm" x="251" y="116">контекст</text>
<text class="capm" x="341" y="116">орталық</text>
<text class="capm" x="431" y="116">контекст</text>
</g>
<g data-key="slide">
<rect class="win2" height="58" rx="9" width="274" x="384" y="40"></rect>
<text class="capm" x="521" y="140">терезенің келесі орны: орталық «sentence»</text>
</g>
<g data-key="pairs">
<text class="cap" x="30" y="176">терезенің бір орны оқыту мысалдарына айналады</text>
<rect class="by" height="34" rx="7" width="250" x="30" y="188"></rect>
<text class="pair" x="155" y="210">passes  →  who</text>
<rect class="by" height="34" rx="7" width="250" x="30" y="230"></rect>
<text class="pair" x="155" y="252">passes  →  the</text>
<text class="cap" x="320" y="206">контекст сөзі екеу, демек, жұп та екеу:</text>
<text class="cap" x="320" y="228">орталық қайталанады, нысана өзгереді</text>
</g>
<g data-key="vocab">
<text class="lbl" x="30" y="300">сөздік V = 8:  man · passes · sentence · should · swing · sword · the · who</text>
<text class="cap" x="30" y="324">«the» сөзі 3 рет кездеседі, қалғандары бір реттен</text>
</g>
<g data-key="table">
<text class="cap" x="30" y="360">терезе он орынның бәрінен өтіп, артында 18 жұп қалдырады</text>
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
<text class="lbl" x="46" y="574">18 оқыту жұбы · сөздікте 8 сөз · адам белгілеген 0 мысал</text>
<text class="cap" x="46" y="594">белгілемені сөз тәртібінің өзі берді, сондықтан корпус қандай көлемде болса да жарайды</text>
</g>
<text class="legend" x="30" y="616">көк: деректер · сары: оқыту жұбы · жасыл: терезе орталығы мен қорытынды</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="sent" data-on="sent">
<div class="step-kicker">1-қадам · деректер</div>
<h4>Бүкіл корпус бір сөйлемнен тұрады</h4>
<p>Қатарынан он токен. Модельде бұдан басқа ештеңе жоқ: сөздік анықтамалар да, сөз таптары да, белгілеме де жоқ.</p>
</div>
<div class="step-panel" data-focus="win" data-on="sent win">
<div class="step-kicker">2-қадам · терезе</div>
<h4>Ені m = 1 терезе төртінші сөзге тұрады</h4>
<p>Терезе үш токенді қамтиды: <code>who passes the</code>. Терезенің ені гиперпараметр болып саналады. Кіші терезе синтаксистік жақындықты, үлкен терезе тақырыптық жақындықты ұстайды.</p>
</div>
<div class="step-panel" data-focus="roles" data-on="sent win roles">
<div class="step-kicker">3-қадам · рөлдер</div>
<h4>Бір сөз орталық, қалғандары контекст</h4>
<p>Рөлдерді терезедегі орын белгілейді. Терезенің келесі қадамында «the» орталық болады, ал «passes» контекстке өтеді: әр сөз екі рөлде де болып шығады.</p>
</div>
<div class="step-panel" data-focus="pairs" data-on="sent win roles pairs">
<div class="step-kicker">4-қадам · жұптар</div>
<h4>Терезенің орны оқыту мысалдарына айналады</h4>
<p>Контекст сөзі екеу, демек, жұп та екеу. Skip-gram бұл жазбаны «кіріс passes, нысана who» және «кіріс passes, нысана the» деп оқиды.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · мақаланың соңына дейін есептейтін жұбымыз</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Орталық</span>
<div class="math-display worked-math" data-tex="w_t = \text{passes}"></div>
</div>
<div class="worked-cell worked-result">
<span>Контекст</span>
<div class="math-display worked-math" data-tex="\{\text{who},\ \text{the}\}"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> 2–4-бөлімдерде тура өтуден, шығын функциясынан, градиенттен және жаңарту қадамынан дәл осы жұп өтеді.</p>
</div>
</div>
<div class="step-panel" data-focus="slide" data-on="sent win roles pairs slide">
<div class="step-kicker">5-қадам · қозғалыс</div>
<h4>Терезе бір токенге жылжиды</h4>
<p>Жаңа орталық «sentence», жаңа контекст «the» пен «should». Корпустың шеттерінде терезе қиылады, сондықтан бірінші және соңғы сөз екі жұптың орнына бір жұптан береді.</p>
</div>
<div class="step-panel" data-focus="table" data-on="sent slide vocab table">
<div class="step-kicker">6-қадам · бүкіл жиын</div>
<h4>Терезенің он орны 18 жұп береді</h4>
<p>Бұл толық оқыту жиыны. Ол біркелкі емес: «the» сөзі үш рет кездескендіктен, бес жұптың сол жағында тұр. Жиі сөздер өздігінен көбірек жаңартылады, бұған 8-бөлімде қайта ораламыз.</p>
</div>
<div class="step-panel" data-focus="count" data-on="sent vocab table count">
<div class="step-kicker">7-қадам · қорытынды</div>
<h4>Белгілеме тегін, өйткені ол мәтіннің өзінде бар</h4>
<p>Белгіленген корпусты қажет етпейтін мұндай әдіс өзін-өзі оқыту (self-supervised) деп аталады: мұғалім бар, бірақ дұрыс жауаптың рөлін көрші сөз атқарады. Сондықтан жүктеп алынған мәтіннің бәрінде оқытуға болады.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Терезенің бір орнын талдадық. Енді қозғалыстың өзіне қарайық: терезе «қызық» жерлерді таңдамайды, ол жол бойымен жылжып, әр қадамда рөлдерді қайта бөледі. Жаңа ғана орталық болған сөз келесі қадамда контекстке айналады және керісінше.
</p>

<div class="stage" id="stageSw" tabindex="0">
<div class="stage-figure">
<svg aria-label="Терезе мәтін бойымен жылжиды: әр орында орталық пен контекст ауысып отырады" id="sw" role="img" viewbox="0 0 960 400">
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
<text class="cap" x="30" y="128">ені m = 1 терезе мәтін бойымен солдан оңға жылжиды; әр орында орталық өзгереді</text>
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
<text class="grnm" x="71" y="112">орталық</text>
<text class="capm" x="161" y="112">контекст</text>
<path class="arc" d="M 71 44 Q 116 12 161 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">1-орын (барлығы 10) · орталық «the»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">the  →  man</text>
<text class="cap" x="320" y="216">жиналған жұп: 1</text>
</g>
<g data-key="p1" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="24" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="117" y="45"></rect>
<text class="grnm" x="161" y="112">орталық</text>
<text class="capm" x="71" y="112">контекст</text>
<path class="arc" d="M 161 44 Q 116 12 71 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="251" y="112">контекст</text>
<path class="arc" d="M 161 44 Q 206 12 251 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">2-орын (барлығы 10) · орталық «man»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">man  →  the</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">man  →  who</text>
<text class="cap" x="320" y="216">жиналған жұп: 3</text>
</g>
<g data-key="p2" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="114" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="207" y="45"></rect>
<text class="grnm" x="251" y="112">орталық</text>
<text class="capm" x="161" y="112">контекст</text>
<path class="arc" d="M 251 44 Q 206 12 161 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="341" y="112">контекст</text>
<path class="arc" d="M 251 44 Q 296 12 341 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">3-орын (барлығы 10) · орталық «who»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">who  →  man</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">who  →  passes</text>
<text class="cap" x="320" y="216">жиналған жұп: 5</text>
</g>
<g data-key="p3" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="204" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="297" y="45"></rect>
<text class="grnm" x="341" y="112">орталық</text>
<text class="capm" x="251" y="112">контекст</text>
<path class="arc" d="M 341 44 Q 296 12 251 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="431" y="112">контекст</text>
<path class="arc" d="M 341 44 Q 386 12 431 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">4-орын (барлығы 10) · орталық «passes»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">passes  →  who</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">passes  →  the</text>
<text class="cap" x="320" y="216">жиналған жұп: 7</text>
</g>
<g data-key="p4" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="294" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="387" y="45"></rect>
<text class="grnm" x="431" y="112">орталық</text>
<text class="capm" x="341" y="112">контекст</text>
<path class="arc" d="M 431 44 Q 386 12 341 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="521" y="112">контекст</text>
<path class="arc" d="M 431 44 Q 476 12 521 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">5-орын (барлығы 10) · орталық «the»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">the  →  passes</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">the  →  sentence</text>
<text class="cap" x="320" y="216">жиналған жұп: 9</text>
</g>
<g data-key="p5" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="384" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="477" y="45"></rect>
<text class="grnm" x="521" y="112">орталық</text>
<text class="capm" x="431" y="112">контекст</text>
<path class="arc" d="M 521 44 Q 476 12 431 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="611" y="112">контекст</text>
<path class="arc" d="M 521 44 Q 566 12 611 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">6-орын (барлығы 10) · орталық «sentence»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">sentence  →  the</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">sentence  →  should</text>
<text class="cap" x="320" y="216">жиналған жұп: 11</text>
</g>
<g data-key="p6" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="474" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="567" y="45"></rect>
<text class="grnm" x="611" y="112">орталық</text>
<text class="capm" x="521" y="112">контекст</text>
<path class="arc" d="M 611 44 Q 566 12 521 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="701" y="112">контекст</text>
<path class="arc" d="M 611 44 Q 656 12 701 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">7-орын (барлығы 10) · орталық «should»</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">should  →  sentence</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">should  →  swing</text>
<text class="cap" x="320" y="216">жиналған жұп: 13</text>
</g>
<g data-key="edge" data-only="1">
<text class="cap" x="320" y="240">терезе ең шетте қиылған, сондықтан жұп біреу ғана</text>
</g>
<g data-key="total">
<text class="cap" x="30" y="180">қалған үш орын («swing», «the», «sword») тағы 5 жұп береді</text>
<rect class="bg" height="76" rx="9" width="890" x="30" y="196"></rect>
<text class="lbl" x="46" y="224">он токеннен барлығы 18 оқыту жұбы</text>
<text class="cap" x="46" y="250">әр сөз орталық та, контекст те болып үлгерді; «the» үш рет кездескендіктен, бес жұпта орталық болып тұр</text>
</g>
<text class="legend" x="30" y="384">көк: терезе мен токендер · жасыл: ағымдағы орынның орталығы · сары: осы орын қалдырған жұптар</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="p0" data-on="sent p0 edge">
<div class="step-kicker">1-қадам · 1-орын</div>
<h4>терезе жолдың басына тіреледі</h4>
<p>Бірінші сөз орталық болады. Оның сол жағында ештеңе жоқ, сондықтан терезе қиылған, контексте бір ғана сөз бар: «man». Бірінші жұп дайын.</p>
</div>
<div class="step-panel" data-focus="p1" data-on="sent p1">
<div class="step-kicker">2-қадам · 2-орын</div>
<h4>терезе бір токенге жылжыды</h4>
<p>Енді орталық «man», ал жаңа ғана орталық болған «the» контекстке өтті. Рөлдерді терезенің орны белгілейді, олар әр қадамда өзгереді.</p>
</div>
<div class="step-panel" data-focus="p2" data-on="sent p2">
<div class="step-kicker">3-қадам · 3-орын</div>
<h4>толық терезе екі жұп береді</h4>
<p>«who» сөзінің сол жағында да, оң жағында да көршісі бар. Әрі қарай екі шеткі сөзден басқа барлық сөзде осылай болады.</p>
</div>
<div class="step-panel" data-focus="p3" data-on="sent p3">
<div class="step-kicker">4-қадам · 4-орын</div>
<h4>мақалада есептеп отырған орнымыз</h4>
<p>Орталық «passes», контекст «who» мен «the». 2–4-бөлімдерде тура өтуден, шығыннан және градиенттен дәл осы жұп өтеді.</p>
</div>
<div class="step-panel" data-focus="p4" data-on="sent p4">
<div class="step-kicker">5-қадам · 5-орын</div>
<h4>жиі сөз қайтадан орталыққа түседі</h4>
<p>«the» корпуста үш рет кездеседі, сондықтан орталық та үш рет болады. Осының салдарынан оның векторы «sword» векторынан үш есе көп жаңартылады.</p>
</div>
<div class="step-panel" data-focus="p5" data-on="sent p5">
<div class="step-kicker">6-қадам · 6-орын</div>
<h4>«sentence» сөзінің контексі</h4>
<p>Сол жақта «the», оң жақта «should». «sentence → the» жұбы бұған дейін көрген «the → sentence» жұбымен қатар пайда болады: терезе әр байланыстың екі жағын да шығарады.</p>
</div>
<div class="step-panel" data-focus="p6" data-on="sent p6">
<div class="step-kicker">7-қадам · 7-орын</div>
<h4>жолдың соңына дейін осылай</h4>
<p>Жетінші орыннан кейін 13 жұп жиналды. Процедура толығымен механикалық.</p>
</div>
<div class="step-panel" data-focus="total" data-on="sent total">
<div class="step-kicker">8-қадам · қорытынды</div>
<h4>Терезенің он орны он сегіз жұп береді</h4>
<p>Бұл бүкіл оқыту жиыны. Ол мәтіннің бір жолынан сөздіксіз, белгілемесіз және адамның бірде-бір шешімінсіз алынды. Миллиард токендік корпустан да ол дәл осылай алынады.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> word2vec бірге кездесу кестесін құрмайды, оны «орталық → контекст» жұптарының ағынына айналдырады. Дұрыс жауапты мәтіндегі сөздердің тәртібі береді.
</div>

---

## 2-бөлім. Skip-gram-ның тура өтуі және сөздің екі векторы

<p>
<strong>Skip-gram</strong> «орталық сөз бойынша көршілерін тап» есебін шешеді. Ресми түрде бұл <code>V</code> класы бар классификатор: кірісте бір сөз, шығыста бүкіл сөздік бойынша ықтималдықтар үлестірімі тұрады, ал біз нағыз көршінің ықтималдығы үлкен болғанын қалаймыз.
</p>

<p>
  Желі екі матрицадан тұрады және softmax-қа дейін бірде-бір бейсызықтылығы жоқ. Бірінші <code>W_in</code> матрицасының пішіні <code>V × N</code>: <em>i</em>-жолда <em>i</em>-сөздің векторы тұр. Екінші <code>U</code> матрицасының пішіні дәл сондай, бірақ ол басқаша қолданылады.
</p>

<div class="math-display" data-tex="h = x\,W_{in} = v_c, \qquad z_w = u_w^{\top} h, \qquad \hat{y} = \mathrm{softmax}(z)"></div>

<p>
  Осы жерден бастап <span class="math-inline" data-tex="v_c"></span> сөздің орталық рөліндегі векторын (<code>W_in</code> жолы), ал <span class="math-inline" data-tex="u_w"></span> сөздің контекст рөліндегі векторын (<code>U</code> жолы) білдіреді. Сөздіктегі әр сөзде екеуі де бар.
</p>

<div class="callout-blue">
<strong>Сөзге екі вектор не үшін керек.</strong> Бір ғана жиын қалдырсақ, softmax бөлімінде <span class="math-inline" data-tex="\exp(v_c^{\top} v_c) = \exp(\lVert v_c \rVert^2)"></span> мүшесі пайда болады. Ол вектор ұзындығымен бірге өседі, ал оны теңестіретін ештеңе жоқ: сөз өзінің қасында ешқашан дерлік тұрмайды, сондықтан модель <span class="math-inline" data-tex="v_c^{\top} v_c"></span> мәнін кішірейтуге, яғни барлық векторды нөлге жақындатуға мәжбүр болады. Екі жиын болса, бұл шама <span class="math-inline" data-tex="u_c^{\top} v_c"></span> болып өзгереді, ал ол кәдімгі еркін параметр. Біздің корпуста оқытқаннан кейін <span class="math-inline" data-tex="\cos(v_{the}, u_{the}) = -0{,}9751"></span>: бір сөздің екі векторы қарама-қарсы дерлік бағытқа қарайды, бұл дұрыс, өйткені «the» ешқашан «the» қасында кездеспейді.
</div>

<p><code>passes → who, the</code> жұбымен не болатынын қадамдап көрейік.</p>

<div class="stage" id="stageFw" tabindex="0">
<div class="stage-figure">
<svg aria-label="Skip-gram-ның тура өтуі: one-hot, lookup, логиттер және softmax" id="fw" role="img" viewbox="0 0 960 660">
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
<text class="cap" x="30" y="30">1 · жолды іздеу: one-hot-қа көбейту ештеңені қоспайды, ол таңдайды</text>
<text class="hdr" x="88" y="52">сөз</text>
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
<text class="capm" x="229" y="292">жол = орталық сөздің векторы</text>
</g>
<g data-key="pick" data-only="1">
<rect class="pick" height="30" rx="4" width="224" x="94" y="84"></rect>
<line class="edge" marker-end="url(#fw-arw)" x1="326" x2="418" y1="99" y2="99"></line>
<text class="grn" x="620" y="78">бір саны екінші позицияда тұр,</text>
<text class="grn" x="620" y="98">демек, екінші жолды аламыз</text>
</g>
<g data-key="hh">
<text class="hdr" x="517" y="78">h  (1 × 3)</text>
<rect class="celly" height="26" width="58" x="430" y="86"></rect>
<text class="num" x="459" y="104">0,068</text>
<rect class="celly" height="26" width="58" x="488" y="86"></rect>
<text class="num" x="517" y="104">0,170</text>
<rect class="celly" height="26" width="58" x="546" y="86"></rect>
<text class="num" x="575" y="104">−0,109</text>
<text class="cap" x="430" y="140">бұл «passes» сөзінің векторы</text>
</g>
<g data-key="flook">
<foreignobject height="46" width="310" x="620" y="170">
<div class="svg-math svg-math-md" data-tex="h = x\,W_{in} = v_{c}" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="620" y="234">ешқандай қосу болмайды:</text>
<text class="cap" x="620" y="254">жеті қосылғыш нөлге көбейтілген</text>
</g>
<g data-key="ub">
<text class="cap" x="30" y="332">2 · бағалар: h сөздіктің әр сөзімен кездеседі, бірақ енді векторлардың басқа жиынымен</text>
<text class="hdr" x="88" y="352">сөз</text>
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
<text class="capm" x="183" y="592">жол = контекст рөліндегі сөздің векторы</text>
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
<text class="cap" x="580" y="352">сөздік бойынша үлестірім</text>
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
<text class="cap" x="580" y="592">сегізінің қосындысы = 1,0000</text>
</g>
<g data-key="tgt" data-only="1">
<rect class="pick" height="56" rx="4" width="80" x="478" y="514"></rect>
<text class="grn" x="30" y="622">жақтауда нағыз контекстер: «the» 0,1295 алды (сегізінің ең үлкені), «who» 0,1204 (ең кішісі)</text>
</g>
<text class="legend" x="30" y="648">ақ: деректер · сары: аралық нәтиже · жасыл: ықтималдықтар · жақтау: таңдалғаны</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="xo" data-on="wl xo wi">
<div class="step-kicker">1-қадам · кіріс</div>
<h4>Кірістегі сөз жеті нөл мен бір бірден тұратын баған болады</h4>
<p><code>x</code> ішінде мағына туралы ақпарат жоқ: бұл ыңғайсыз түрде жазылған сөз нөмірі. Сөз туралы бүкіл ақпарат <code>W_in</code> матрицасында сақталады.</p>
</div>
<div class="step-panel" data-focus="pick" data-on="wl xo wi pick">
<div class="step-kicker">2-қадам · операция</div>
<h4>One-hot-қа көбейту индекс бойынша алуды білдіреді</h4>
<p><code>x·W_in</code> көбейтіндісінде жеті жол нөлге көбейтіліп, түсіп қалады. Бір жол қалады: <code>x</code> ішінде бір саны тұрған жол. Кодта бұл операция дәл осылай жазылады: <code>W_in[idx]</code>.</p>
</div>
<div class="step-panel" data-focus="hh" data-on="wl xo wi pick hh flook">
<div class="step-kicker">3-қадам · жасырын қабат</div>
<h4>Жасырын қабат сөз векторына тең</h4>
<p>Кіріс пен <code>h</code> арасында бейсызықтылық жоқ: ол матрицаның дәл бір жолы. Сондықтан мұнда «сөз эмбеддингі» мен «желінің жасырын күйі» бір нәрсе, ал салмақтарды оқыту векторларды оқытуды білдіреді.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · V = 8, N = 3</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Орнына қоямыз</span>
<div class="math-display worked-math" data-tex="x = (0{,}1{,}0{,}0{,}0{,}0{,}0{,}0)"></div>
</div>
<div class="worked-cell worked-result">
<span>Нәтижесі</span>
<div class="math-display worked-math" data-tex="h = v_{passes} = (0{,}068,\ 0{,}170,\ -0{,}109)"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> пішіндері <code>(1×8)·(8×3) = (1×3)</code>, бірақ нақты арифметика жоқ: кестеден іздеу ғана болды.</p>
</div>
</div>
<div class="step-panel" data-focus="ub" data-on="wl xo wi pick hh flook ub">
<div class="step-kicker">4-қадам · екінші жиын</div>
<h4>Әр сөздің екінші векторы бар</h4>
<p><code>U</code> матрицасының пішіні <code>W_in</code> матрицасынікіндей, бірақ ол бөлек сақталады. <code>u_w</code> жолы <em>w</em> сөзі контекст рөлінде тексерілгенде қолданылады. Неге бір жиын жеткіліксіз екені жоғарыда, схеманың алдында айтылған.</p>
</div>
<div class="step-panel" data-focus="lg" data-on="wl xo wi pick hh flook ub lg">
<div class="step-kicker">5-қадам · бағалар</div>
<h4>Сегіз скаляр көбейтінді</h4>
<p>Әр <code>u_w · h</code> бір сан береді: <em>w</em> сөзі көрші рөліне қаншалықты келетінінің бағасы. Сөздер бір-бірімен тек векторларының скаляр көбейтінділері арқылы байланысады.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · «the» логиті</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">u_the · h</div>
<div class="math-display worked-trace-math" data-tex="0{,}016\cdot0{,}068 + 0{,}175\cdot0{,}170 + (-0{,}198)\cdot(-0{,}109) = 0{,}0524"></div>
<div class="worked-trace-note">сегіз логиттің ең үлкені</div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> сегіз логиттің бәрі −0,0208 мен 0,0524 арасында жатыр: салмақтар басында кіші сандармен берілген, сондықтан бағалардың айырмасы білінбейді дерлік.</p>
</div>
</div>
<div class="step-panel" data-focus="ex" data-on="wl xo wi pick hh flook ub lg ex fsm">
<div class="step-kicker">6-қадам · нормалау</div>
<h4>Экспонента және қосындыға бөлу</h4>
<p>Экспонента барлық санды оң етеді, қосындыға бөлгеннен кейін олардың қосындысы бірге тең болады. Бөлім бүкіл сөздікті қамтиды: осының кесірінен кейін softmax-тан бас тартуға тура келеді.</p>
</div>
<div class="step-panel" data-focus="pp" data-on="wl xo wi pick hh flook ub lg ex fsm pp">
<div class="step-kicker">7-қадам · үлестірім</div>
<h4>Модель әзірге ештеңе білмейді</h4>
<p>Барлық ықтималдық тар аралықта жатыр: 0,1204…0,1295, яғни 1/8 = 0,125 шамасында. Бағандардың ұзындығы бірдей дерлік, оқытылмаған модель осындай болады.</p>
</div>
<div class="step-panel" data-focus="tgt" data-on="wl xo wi ub lg ex pp tgt">
<div class="step-kicker">8-қадам · не дұрыс емес</div>
<h4>Нағыз контекст ештеңемен ерекшеленбейді</h4>
<p>Дұрыс жауаптар «who» мен «the». Біріншісі сегіз ықтималдықтың ең кішісін, екіншісі ең үлкенін алды, екеуі де кездейсоқ. Оқытудың міндеті: осы екі бағанды ұзын, қалған алтауын қысқа ету.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Параметрлерді санайық. <code>W_in</code> матрицасында олар <code>8 × 3 = 24</code>, <code>U</code> матрицасында тағы 24. Барлығы 48 параметр, бәрі сөз векторлары; модельде эмбеддингтерден бөлек «желі салмақтары» жоқ.
</p>

<div class="tbl-scroll"><table class="shape-table">
<tr><th>Объект</th><th>Пішін</th><th>Біздің мысалда</th><th>Мағынасы</th></tr>
<tr><td><code>x</code></td><td>(1, V)</td><td>(1, 8)</td><td>орталық сөздің нөмірі</td></tr>
<tr><td><code>W_in</code></td><td>(V, N)</td><td>(8, 3)</td><td>орталық рөліндегі сөз векторлары</td></tr>
<tr><td><code>h = v_c</code></td><td>(1, N)</td><td>(1, 3)</td><td>орталық сөздің векторы</td></tr>
<tr><td><code>U</code></td><td>(V, N)</td><td>(8, 3)</td><td>контекст рөліндегі сөз векторлары</td></tr>
<tr><td><code>z</code></td><td>(1, V)</td><td>(1, 8)</td><td>логиттер, сөздіктің әр сөзіне бір-бірден</td></tr>
<tr><td><code>ŷ</code></td><td>(1, V)</td><td>(1, 8)</td><td>ықтималдықтар, қосындысы 1-ге тең</td></tr>
</table></div>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> skip-gram сызықтық классификатор болып табылады, оның кірісі де, соңғы қабатының салмақтары да сөз векторлары, ал жасырын қабаты ешқандай түрлендірусіз орталық сөздің векторына тең.
</div>

---

## 3-бөлім. Нақты нені минималдаймыз

<p>
  Модель ықтималдық береді. Демек, сапаның табиғи өлшемі бар: <strong>шындыққа ұқсастық (likelihood)</strong>, яғни модельдің корпуста шынымен болған нәрсенің бәріне беретін ықтималдығы. Бір жұп үшін ол <span class="math-inline" data-tex="P(o \mid c)"></span>, бүкіл корпус үшін терезенің барлық орны бойынша көбейтінді.
</p>

<div class="math-display" data-tex="L(\theta) = \prod_{t=1}^{T} \ \prod_{-m \le j \le m,\ j \ne 0} P(w_{t+j} \mid w_t;\ \theta)"></div>

<p>
  Бірден кіші он сегіз санның көбейтіндісі ыңғайсыз: үлкен корпуста ол машиналық нөлге айналады, әрі оны бөлік-бөлігімен дифференциалдауға болмайды. Логарифм көбейтіндіні қосындыға айналдырады, минус максимумды іздеуді минимумды іздеуге ауыстырады, жұптар санына бөлу корпустарды салыстыруға мүмкіндік береді. Нәтижесінде <strong>шындыққа ұқсастықтың орташа теріс логарифмі</strong> шығады.
</p>

<div class="math-display" data-tex="J(\theta) = -\frac{1}{T}\sum_{t=1}^{T} \ \sum_{-m \le j \le m,\ j \ne 0} \log P(w_{t+j} \mid w_t;\ \theta)"></div>

<p>
  Мұндағы <span class="math-inline" data-tex="\theta"></span> барлық векторды бірге, екі матрицаны да білдіреді: <code>2VN</code> сан. Модельде басқа параметр жоқ.
</p>

<p>Бұл формула қайдан шығатынын және оның қандай бағдарлары бар екенін қадамдап көрейік.</p>

<div class="stage" id="stageLs" tabindex="0">
<div class="stage-figure">
<svg aria-label="Шындыққа ұқсастықтан орташа теріс логарифмге дейін және J мәндерінің шкаласы" id="ls" role="img" viewbox="0 0 960 520">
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
<text class="cap" x="40" y="42">не қалаймыз</text>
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
<text class="lbl" x="52" y="432">бір жұпқа 2,0803 келеді, дәл ln 8 дерлік</text>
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
<text class="red" x="720" y="84">кездейсоқ салмақтар: ln 8 = 2,0794</text>
<text class="cap" x="720" y="104">біздің жұп 2,0803 берді</text>
<line class="mrkg" x1="644" x2="712" y1="364" y2="364"></line>
<text class="grn" x="720" y="352">оқытқаннан кейін: 0,9187</text>
<line class="lead" x1="644" x2="704" y1="367" y2="367"></line>
<line class="lead" x1="704" x2="716" y1="367" y2="392"></line>
<text class="lbl" x="720" y="396">шек: 0,9092</text>
<text class="cap" x="720" y="416">ешбір модель төмен</text>
<text class="cap" x="720" y="436">түспейді: қызғылт аймақ жабық</text>
</g>
<text class="legend" x="40" y="506">көк: қойылым · сары: түрлендіру · жасыл: сандар мен жеткен нәтиже · қызыл: бағдар</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="goal" data-on="goal">
<div class="step-kicker">1-қадам · қойылым</div>
<h4>Нағыз көршілер жоғары ықтималдық алғанын қалаймыз</h4>
<p>Контекстің екі сөзі де бір мезгілде ықтимал болуы керек, сондықтан олардың ықтималдықтары көбейтіледі. Әзірге бұл тілек қана, оңтайландыруға арналған формула емес.</p>
</div>
<div class="step-panel" data-focus="lik" data-on="goal lik">
<div class="step-kicker">2-қадам · бүкіл корпус</div>
<h4>Шындыққа ұқсастық: барлық терезе бойынша көбейтінді</h4>
<p>Сыртқы көбейтінді орталықтың орындарымен, ішкісі терезедегі сөздермен жүреді. Бізде 18 көбейткіш, нақты корпуста миллиардтаған.</p>
</div>
<div class="step-panel" data-focus="lg2" data-on="goal lik lg2">
<div class="step-kicker">3-қадам · логарифм</div>
<h4>Көбейтінді қосындыға айналады</h4>
<p>Логарифм монотонды, сондықтан максимум орнынан жылжымайды. Есесіне қосынды машиналық нөлге айналмайды және тәуелсіз қосылғыштарға бөлінеді, демек, оны бір-бір жұптан оңтайландыруға болады.</p>
</div>
<div class="step-panel" data-focus="jform" data-on="goal lik lg2 jform">
<div class="step-kicker">4-қадам · шығын функциясы</div>
<h4>Минус және орташа мән</h4>
<p>Минус есепті минимумды іздеуге айналдырады, жұптар санына бөлгенде мән корпус көлеміне тәуелсіз болады. Шыққан шама болжам мен дұрыс жауаптың one-hot векторы арасындағы кросс-энтропияға тең.</p>
</div>
<div class="step-panel" data-focus="nums" data-on="goal lik lg2 jform nums">
<div class="step-kicker">5-қадам · сандар</div>
<h4>Жұбымыздың шығынын есептейміз</h4>
<p>2-бөлімнен: «who» ықтималдығы 0,1204-ке, «the» ықтималдығы 0,1295-ке тең. Логарифмдер теріс, минус оларды оң етеді.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · passes → who, the жұбы</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">who</div>
<div class="math-display worked-trace-math" data-tex="-\log 0{,}1204 = 2{,}1169"></div>
<div class="worked-trace-note">кездейсоқ табудан сәл нашар</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name">the</div>
<div class="math-display worked-trace-math" data-tex="-\log 0{,}1295 = 2{,}0437"></div>
<div class="worked-trace-note">кездейсоқтан сәл жақсы</div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> екі жұптың қосындысы 4,1606, яғни бір жұпқа 2,0803, ал <code>ln 8 = 2,0794</code>. Модель сегіз қырлы әділ сүйекті лақтырғаннан артық таппайды.</p>
</div>
</div>
<div class="step-panel" data-focus="marks" data-on="nums scale marks">
<div class="step-kicker">6-қадам · бағдарлар</div>
<h4>J шкаласының жоғарғы және төменгі шегі бар</h4>
<p>Жоғарыда <code>ln V</code>: ештеңе білмейтін модельдің шығыны осындай. Төменде контекстердің шын үлестірімінің шартты энтропиясы, біздің корпуста 0,9092: мінсіз оқытылған модель де «the» сөзінің бес көршісінің нақты қайсысы кездесетінін болжай алмайды. Үйренуге болатынның бәрі осы екі санның арасында.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> word2vec-ті оқыту көршілердің болжанған үлестірімі мен мәтінде шынымен кездесетін көршілер арасындағы кросс-энтропияны минималдайды; <code>ln V</code> мәні ештеңе білмейтін күйді, ал корпустың шартты энтропиясы шығын одан төмен түспейтін шекті көрсетеді.
</div>

---

## 4-бөлім. «Болжам минус шындық» болатын градиент

<p>
  Бір жұптың шығыны <span class="math-inline" data-tex="-\log \hat{y}_o"></span> мәніне тең, мұндағы <em>o</em> нағыз контекст сөзінің индексі. Оны логиттер бойынша дифференциалдасақ, экспоненталар қысқарып, қысқа өрнек қалады:
</p>

<div class="math-display" data-tex="\frac{\partial J}{\partial z} = \hat{y} - y"></div>

<p>
  Әрі қарай бәрі механикалық түрде шығады. Логит <span class="math-inline" data-tex="z_w = u_w^{\top} h"></span> болғандықтан,
</p>

<div class="math-display" data-tex="\frac{\partial J}{\partial u_w} = e_w\, h, \qquad \frac{\partial J}{\partial h} = \sum_{w=1}^{V} e_w\, u_w = U^{\top} e"></div>

<p>
  Контекст сөздері бірнешеу болса, шығындар қосылады, демек, қателер де қосылады: <span class="math-inline" data-tex="e = \sum_{c} (\hat{y} - y_c)"></span>. Біз дәл осы қосындыны қоямыз.
</p>

<p>Сигнал салмақтарға қалай жететінін қадамдап көрейік.</p>

<div class="stage" id="stageBp" tabindex="0">
<div class="stage-figure">
<svg aria-label="Skip-gram-ның кері өтуі: қате, сыртқы көбейтінді және жаңарту қадамы" id="bp" role="img" viewbox="0 0 960 600">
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
<text class="cap" x="30" y="34">кері өту: сол карта, оңнан солға, болжамнан салмақтарға қарай оқылады</text>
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
<text class="cap" x="560" y="334">Uᵀ Σe : орталық векторына жететін сигнал</text>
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
<text class="cap" x="52" y="486">W_in-нің сегіз жолының біреуі ғана өзгереді, кірісте тұрғаны</text>
</g>
<g data-key="note" data-only="1">
<text class="red" x="40" y="524">ал U-да сегіз жолдың бәрі бірден өзгереді: алты бөтен сөз h-тан тебіледі,</text>
<text class="red" x="40" y="544">екі дұрыс сөз оған тартылады. Толық softmax-тың бағасы осы.</text>
</g>
<text class="legend" x="30" y="584">ақ: сандар · жасыл: дұрыс жауап пен қадам нәтижесі · қызыл: градиенттің теріс компоненті · сары: кіріс</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="pv" data-on="wl pv">
<div class="step-kicker">1-қадам · не болжанды</div>
<h4>Тура өту аяқталған жерден бастаймыз</h4>
<p>Бірдей дерлік сегіз ықтималдық. Енді оларды шындықпен салыстырып, екі матрицаға да баратын сигнал аламыз.</p>
</div>
<div class="step-panel" data-focus="ewho" data-on="wl pv ywho ewho">
<div class="step-kicker">2-қадам · бірінші контекст бойынша қате</div>
<h4>Шындық one-hot түрінде, қате айырмаға тең</h4>
<p>Кросс-энтропиясы бар softmax үшін логиттер бойынша туынды <code>ŷ − y</code>-ке тең. Экспонента да, бөлшек те жоқ: бүкіл бейсызықтылық қысқарып кетті. Дұрыс сөздің компоненті теріс (−0,8796), қалғандарынікі кішкентай оң сан.</p>
</div>
<div class="step-panel" data-focus="ethe" data-on="wl pv ywho ewho ythe ethe">
<div class="step-kicker">3-қадам · екінші контекст бойынша қате</div>
<h4>Контекстің әр сөзі өз қате векторын береді</h4>
<p><code>ŷ</code> болжамы өзгермейді: модель одан нақты қай көрші сұралып отырғанын білмейді. Тек дұрыс жауаптар басқа, сондықтан теріс компонент басқа жолға ауысады.</p>
</div>
<div class="step-panel" data-focus="esum" data-on="wl pv ewho ethe esum">
<div class="step-kicker">4-қадам · қосынды</div>
<h4>Қателер қосылады</h4>
<p>Терезенің шығыны контекст сөздері бойынша шығындардың қосындысына тең, сондықтан градиенттер де қосылады. Қосындыда екі теріс сан («the» мен «who») және алты оң сан бар, ал бәрі бірге нөл береді.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · қателер қосындысындағы «the» жолы</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">the</div>
<div class="math-display worked-trace-math" data-tex="0{,}1295 + (0{,}1295 - 1) = -0{,}7409"></div>
<div class="worked-trace-note">бір жұпта бұл жауап, екіншісінде кедергі</div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бір мезгілде дұрыс та, бұрыс та болған сөз толық бірлік тартудың орнына айырманы алады. Жиі сөздерде бұл үнемі болады: олар ылғи екі жаққа тартылады.</p>
</div>
</div>
<div class="step-panel" data-focus="gu" data-on="wl esum hrow gu">
<div class="step-kicker">5-қадам · U бойынша градиент</div>
<h4>Қате мен h-тың сыртқы көбейтіндісі</h4>
<p><em>w</em> сөзінің логиті <code>u_w · h</code>-қа тең, демек, <code>u_w</code> бойынша туынды <code>e_w · h</code>-қа тең. Осындай сегіз жол бірге <code>8 × 3</code> матрицасын құрайды: әр жол өз қате санына көбейтілген <code>h</code> векторы.</p>
</div>
<div class="step-panel" data-focus="eh" data-on="wl esum hrow gu eh">
<div class="step-kicker">6-қадам · орталық векторы бойынша градиент</div>
<h4>h-қа барлық u-дың салмақталған қосындысы қайтып келеді</h4>
<p><code>Uᵀ Σe</code> дегеніміз сегіз <code>u_w</code> векторының қателермен салмақталған қосындысы. Бір қадамда орталық векторына бүкіл сөздік әсер етеді: вектор өз көршілеріне тартылып, қалғандарының бәрінен тебіледі.</p>
</div>
<div class="step-panel" data-focus="upd" data-on="wl gu eh upd note">
<div class="step-kicker">7-қадам · оқыту қадамы</div>
<h4>Қадамы 0,05 кәдімгі градиенттік түсу</h4>
<p><code>W_in</code> ішіндегі «passes» жолы төртінші таңбада ғана жылжыды: жаңартулар өте кішкентай, бірақ олар миллиардтап болады. <code>W_in</code>-нің қалған жеті жолы өзгерген жоқ: кірісте нөл тұрғандықтан, олардың градиенті нөлге тең.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · бір қадам</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Болғаны</span>
<div class="math-display worked-math" data-tex="v_{passes} = (0{,}0680,\ 0{,}1700,\ -0{,}1090)"></div>
</div>
<div class="worked-cell worked-result">
<span>Енді</span>
<div class="math-display worked-math" data-tex="v_{passes} = (0{,}0648,\ 0{,}1691,\ -0{,}1113)"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> аналитикалық градиент орталық айырмалармен тексерілді, айырмасы 1,4·10⁻¹⁰. Демек, жоғарыдағы қорытып шығару дұрыс.</p>
</div>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
<strong>Мұнда не қымбат.</strong> <code>grad U</code> матрицасы тығыз: әр жұпта <code>V</code> жолдың бәрі өзгереді, өйткені softmax-тың бөлімі барлық векторға бірден тәуелді. Жүз мың сөзі бар сөздік пен <code>N = 300</code> үшін бұл отыз миллион жаңартылған сан, оның бәрі миллиардтаған жұптың біреуіне ғана кетеді. Сондықтан толық softmax іс жүзінде қолданылмайды.
</div>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> word2vec градиенті «болжам минус шындық» айырмасын қарсы векторға көбейткенге тең: сөзден келген қате оның контекст векторын орталық векторына қарай итереді және керісінше.
</div>

---

## 5-бөлім. CBOW: сол схема кері бағытта

<p>
  2013 жылғы алғашқы жұмыста екі архитектура ұсынылған. Skip-gram орталық бойынша контексті болжайды. <strong>CBOW</strong> керісінше, контекст бойынша орталықты болжайды. Матрицалары да, softmax та сол, тек бір қадам өзгеше: енді кіріс сөздері бірнешеу, олардың векторлары орташаланады.
</p>

<div class="math-display" data-tex="h = \frac{1}{C}\sum_{c \in \text{ctx}} v_c, \qquad \hat{y} = \mathrm{softmax}(U h), \qquad e = \hat{y} - y_{\text{орталық}}"></div>

<p>
  Орташалау салдарынан модель контексті <em>қап</em> ретінде көреді: «who the» мен «the who» бірдей кіріс береді. Терезе ішіндегі сөз тәртібі толық жоғалады, бұл саналы түрде жасалған айырбас: соның есебінен модель сызықтық болып қалады және толыққанды тілдік модельден ондаған, жүздеген есе жылдам оқытылады.
</p>

<p>Кері бағытта оқылған сол мысалды қадамдап көрейік.</p>

<div class="stage" id="stageCb" tabindex="0">
<div class="stage-figure">
<svg aria-label="CBOW: контекст векторларын орташалау және орталық сөзді болжау" id="cb" role="img" viewbox="0 0 960 560">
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
<text class="cap" x="30" y="34">CBOW: кірісте бүкіл контекст бірден, шығыста бір орталық сөз</text>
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
<text class="cap" x="124" y="152">қосып, C = 2-ге бөлеміз</text>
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
<text class="cap" x="124" y="216">контекст бір нүктеге жиылды</text>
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
<text class="cap" x="662" y="296">қате біреу: нысана да біреу</text>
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
<text class="cap" x="52" y="470">контекстің әр жолына бірдей түзету келеді:</text>
<text class="lbl" x="52" y="492">v_who: 0,0980 → 0,0991      v_the: 0,1680 → 0,1691</text>
</g>
<g data-key="cmp">
<rect class="bx" height="200" rx="8" width="390" x="540" y="310"></rect>
<text class="lbl" x="556" y="336">skip-gram мен CBOW</text>
<text class="cap" x="556" y="364">skip-gram: 1 кіріс → C нысана, C қате,</text>
<text class="cap" x="556" y="384">орталық жолы өзгереді</text>
<text class="cap" x="556" y="412">CBOW: C кіріс → 1 нысана, 1 қате,</text>
<text class="cap" x="556" y="432">контекстің C жолы өзгереді</text>
<text class="cap" x="556" y="464">бір терезе skip-gram-ға көбірек жаңарту береді,</text>
<text class="cap" x="556" y="484">сондықтан ол сирек сөздерде жақсырақ</text>
</g>
<text class="legend" x="30" y="545">көк: кіріс · сары: жасырын қабат · жасыл: болжам мен дұрыс жауап · қызыл: қатенің теріс компоненті</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="ctx" data-on="ctx">
<div class="step-kicker">1-қадам · кіріс</div>
<h4>Кірісте контекстің барлық сөзінің жолдары</h4>
<p>Бұрынғы терезенің өзі: орталық «passes», контекст «who» мен «the». Тек енді контекст кірісте тұр, ал орталық нысана болады.</p>
</div>
<div class="step-panel" data-focus="hh" data-on="ctx mean hh">
<div class="step-kicker">2-қадам · орташалау</div>
<h4>Bag-of-words: сөз тәртібі жоғалады</h4>
<p>Контекст векторларын қосып, олардың санына бөлеміз. Атаудағы «continuous bag-of-words» сөздері дәл осыны білдіреді: тәртіп сақталмайтын қап. «who» мен «the» орнын ауыстырсаңыз, <code>h</code> өзгермейді.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · бірінші координата</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">h₁</div>
<div class="math-display worked-trace-math" data-tex="\tfrac{1}{2}\,(0{,}098 + 0{,}168) = 0{,}1330"></div>
<div class="worked-trace-note">W_in-нің екі жолының орташасы</div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> терезеде екі сөз болсын, жиырма сөз болсын, жасырын қабаттың пішіні бұрынғыдай (1×3): кіріс көлемі архитектураға әсер етпейді.</p>
</div>
</div>
<div class="step-panel" data-focus="ub" data-on="ctx mean hh ub">
<div class="step-kicker">3-қадам · екінші қабат</div>
<h4>Әрі қарай бәрі дәл skip-gram-дағыдай</h4>
<p>Сол <code>U</code> матрицасы, сол скаляр көбейтінділер, бүкіл сөздік бойынша сол softmax. Архитектуралар тек алдыңғы қадаммен ерекшеленеді.</p>
</div>
<div class="step-panel" data-focus="pp" data-on="ctx hh ub pp">
<div class="step-kicker">4-қадам · болжам</div>
<h4>Сөздік бойынша үлестірім</h4>
<p>Тағы да біркелкі дерлік: салмақтар сол қалпы, оқытылмаған. Бұл мысалдың шығыны −log 0,1257 = 2,0738.</p>
</div>
<div class="step-panel" data-focus="err" data-on="ctx hh ub pp yy err">
<div class="step-kicker">5-қадам · қате</div>
<h4>Бір нысана, бір қате векторы</h4>
<p>Skip-gram-да қате екеу болып, олар қосылған еді. Мұнда нысана біреу, қосатын ештеңе жоқ. Теріс компонент «passes» жолында тұр.</p>
</div>
<div class="step-panel" data-focus="fg" data-on="hh err fh fg">
<div class="step-kicker">6-қадам · градиент</div>
<h4>Түзету контекст сөздерінің арасында бөлінеді</h4>
<p><code>h</code> орташа мән болғандықтан, әр <code>v_c</code> бойынша туынды <code>1/C</code> көбейткішін алады. Контекстің барлық жолына бірдей түзету векторы кетеді; орталық жолы мүлде қозғалмайды.</p>
</div>
<div class="step-panel" data-focus="cmp" data-on="fh fg cmp">
<div class="step-kicker">7-қадам · салыстыру</div>
<h4>Іс жүзінде қайсысын таңдау керек</h4>
<p>CBOW контексті орташалап, шуды тегістейді: ол жылдамырақ және жиі сөздерде жақсырақ жұмыс істейді. Skip-gram бір терезеден бірнеше тәуелсіз мысал жасайды, сондықтан сирек сөздердің векторларын жақсырақ оқытады; үлкен корпустарда көбіне соны алады.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
<strong>Іске асырудың бір жайты.</strong> <code>C</code>-ға бөлеміз бе, жай қосамыз ба: бұл таңдау масштабтан басқаға да әсер етеді. Қосқанда <code>h</code> ұзындығы терезе көлемімен бірге өседі, кең терезелерде логиттер үлкейіп, үлестірім үшкірленеді. Бастапқы іске асыруда орташаланады; біреудің кодынан қосындыны көрсеңіз, бұл әсер оқыту жылдамдығында өтелмеген бе, тексеріңіз.
</div>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> CBOW мен skip-gram екі матрицалы бір модель болып табылады, олар кірістің терезенің қай жағында тұрғанымен ғана ерекшеленеді; осыдан CBOW-да контекст векторлары, ал skip-gram-да орталық векторы жаңартылады.
</div>

---

## 6-бөлім. Екі архитектура қатар: есебі мен өлшемдері

<p>
  Екі модельді бөлек-бөлек қарап шықтық. Енді оларды қатар қойып, айырмасын көрейік: ол мақалалардағы суреттерден көрінгеннен аз.
</p>

<p>
  Екі архитектура да бір тізбек болып құрылған: ұзындығы сөздіктей қабат, ені <code>N</code> тар жер, қайтадан ұзындығы сөздіктей қабат. Соңғы softmax-тан басқа еш жерде бейсызықтылық жоқ. Бір ғана айырма бар: терезенің қай жағында жалғыз сөз, қай жағында қалғандары тұр.
</p>

<p>Әрқайсысы қандай есеп шешетінін қадамдап көрейік.</p>

<div class="stage" id="stageAr" tabindex="0">
<div class="stage-figure">
<svg aria-label="CBOW мен skip-gram қатар: әр архитектура қандай есеп шешеді" id="ar" role="img" viewbox="0 0 960 520">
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
<text class="hdr" x="122" y="42">КІРІС</text>
<text class="hdr" x="262" y="42">ПРОЕКЦИЯ</text>
<text class="hdr" x="392" y="42">ШЫҒЫС</text>
<text class="hdr" x="562" y="42">КІРІС</text>
<text class="hdr" x="692" y="42">ПРОЕКЦИЯ</text>
<text class="hdr" x="822" y="42">ШЫҒЫС</text>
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
<text class="capm" x="122" y="404">C контекст сөзі</text>
</g>
<g data-key="cbsum">
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="98" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="178" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="278" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="358" y2="228"></line>
<rect class="by" height="56" rx="5" width="44" x="240" y="200"></rect>
<text class="capm" x="262" y="192">ҚОСЫНДЫ</text>
<text class="capm" x="262" y="278">бір нүкте</text>
</g>
<g data-key="cbout">
<line class="edge" marker-end="url(#ar-arw)" x1="286" x2="364" y1="228" y2="228"></line>
<rect class="bg" height="56" rx="5" width="44" x="370" y="200"></rect>
<text class="lbl" x="422" y="232">w(t)</text>
<text class="capm" x="392" y="278">бір орталық</text>
</g>
<g data-key="sgin">
<rect class="bx" height="56" rx="5" width="44" x="540" y="200"></rect>
<text class="lble" x="532" y="232">w(t)</text>
<text class="capm" x="562" y="278">бір орталық</text>
</g>
<g data-key="sgproj">
<line class="edge" marker-end="url(#ar-arw)" x1="586" x2="664" y1="228" y2="228"></line>
<rect class="by" height="56" rx="5" width="44" x="670" y="200"></rect>
<text class="capm" x="692" y="278">соның векторы</text>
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
<text class="capm" x="822" y="404">C контекст орны</text>
</g>
<g data-key="ftask">
<foreignobject height="44" width="430" x="30" y="440">
<div class="svg-math svg-math-sm" data-tex="P(w_t \mid w_{t-2}, w_{t-1}, w_{t+1}, w_{t+2})" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<foreignobject height="44" width="430" x="500" y="440">
<div class="svg-math svg-math-sm" data-tex="\prod_{j \ne 0} P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<text class="legend" x="30" y="508">көк: кіріске берілетіні · сары: проекция (жасырын қабат) · жасыл: болжанатыны</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="cbin" data-on="hdr cbin">
<div class="step-kicker">1-қадам · CBOW, кіріс</div>
<h4>Сол жақта кірісте бүкіл терезе бірден тұр</h4>
<p>Төрт көрші сөз бір мезгілде беріледі. Олардың арасында орталық сөз жоқ, табу керегі де сол.</p>
</div>
<div class="step-panel" data-focus="cbsum" data-on="hdr cbin cbsum">
<div class="step-kicker">2-қадам · CBOW, проекция</div>
<h4>Барлық кіріс бір нүктеге жиылады</h4>
<p>Контекст векторлары қосылып (бастапқы іске асыруда орташаланып), ұзындығы N бір векторға айналады. Сөз тәртібі бұл кезде жоғалады: атаудағы «bag of words» осыдан шыққан.</p>
</div>
<div class="step-panel" data-focus="cbout" data-on="hdr cbin cbsum cbout">
<div class="step-kicker">3-қадам · CBOW, шығыс</div>
<h4>Шығыс біреу: орталық үшін сөздік бойынша үлестірім</h4>
<p>Терезе қанша кең болса да, CBOW одан тура бір оқыту мысалын алады. Қате де біреу, оның градиенті контекстің барлық сөзіне бөлінеді.</p>
</div>
<div class="step-panel" data-focus="sgin" data-on="hdr cbin cbsum cbout sgin">
<div class="step-kicker">4-қадам · skip-gram, кіріс</div>
<h4>Оң жақта бәрі айнадағыдай: кірісте бір сөз</h4>
<p>Skip-gram орталық сөзді алады да, айналасын қалпына келтіруі керек. Кірісте қосатын ештеңе жоқ.</p>
</div>
<div class="step-panel" data-focus="sgproj" data-on="hdr cbin cbsum cbout sgin sgproj">
<div class="step-kicker">5-қадам · skip-gram, проекция</div>
<h4>Проекция матрица жолына тең</h4>
<p>Ұзындығы N сол жасырын қабат, бірақ мұнда ол бірнеше вектордың орташасына емес, нақты бір сөздің векторына тең. Кейін эмбеддинг ретінде дәл осы вектор қолданылады.</p>
</div>
<div class="step-panel" data-focus="sgout" data-on="hdr cbin cbsum cbout sgin sgproj sgout">
<div class="step-kicker">6-қадам · skip-gram, шығыс</div>
<h4>Терезеде қанша орын болса, сонша шығыс</h4>
<p>C шығыстың бәрі бір матрицаны қолданады және бірдей үлестірім береді. Модель орындарды ажыратпайды: ол бір болжамды C түрлі дұрыс жауаппен салыстырады. Демек, бір терезе бір мысалдың орнына C оқыту мысалын береді.</p>
</div>
<div class="step-panel" data-focus="ftask" data-on="hdr cbin cbout sgin sgout ftask">
<div class="step-kicker">7-қадам · екі есеп</div>
<h4>Бір терезеге қойылатын екі түрлі сұрақ</h4>
<p>CBOW «ортада қай сөз түсіп қалған?» деп, skip-gram «бұл сөздің айналасында не тұр?» деп сұрайды. Екі есепті де екі матрицалы бір желі шешеді; бүкіл айырма кірістің терезенің қай жағында тұрғанында.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
<strong>Классикалық суретте не көрінбейді.</strong> Skip-gram схемасында әдетте <code>C</code> бөлек шығыс қабатын салады, бұл жаңылыстырады: модель әртүрлі орын үшін әртүрлі үлестірім болжайтындай көрінеді. Шын мәнінде шығыс қабаты біреу, матрица біреу, үлестірім де біреу, ол <code>C</code> дұрыс жауаппен кезекпен салыстырылады. Skip-gram көршінің сол не оң жақта тұрғанын білмейді, ені 5 терезеде <em>t−2</em> орны үшін де, <em>t+1</em> орны үшін де дәл бірдей нәтиже береді.
</div>

### Енді соның өзі, бірақ өлшемдер арқылы

<p>
  Бұл схемаларға қараудың екінші жолы: тензорлардың пішіндері. Іске асыруға осы пайдалырақ: код жазғанда қай матрица қайсысына көбейтілетінін және шығыста не болатынын білу керек.
</p>

<div class="tbl-scroll"><table class="shape-table">
<tr><th>Объект</th><th>Пішін</th><th>Біздің мысалда</th><th>Архитектуралар арасында не өзгереді</th></tr>
<tr><td><code>W_in</code></td><td>(V, N)</td><td>(8, 3)</td><td>ештеңе</td></tr>
<tr><td><code>U</code></td><td>(V, N)</td><td>(8, 3)</td><td>ештеңе</td></tr>
<tr><td><code>h</code></td><td>(1, N)</td><td>(1, 3)</td><td>бір жол немесе C жолдың орташасы</td></tr>
<tr><td><code>ŷ</code></td><td>(1, V)</td><td>(1, 8)</td><td>ештеңе</td></tr>
<tr><td>кіріс саны</td><td>—</td><td>1 немесе 2</td><td>skip-gram 1, CBOW C</td></tr>
<tr><td>нысана саны</td><td>—</td><td>2 немесе 1</td><td>skip-gram C, CBOW 1</td></tr>
</table></div>

<p>Қай пішін қай жерде тұратынын қадамдап көрейік.</p>

<div class="stage" id="stageDm" tabindex="0">
<div class="stage-figure">
<svg aria-label="Skip-gram мен CBOW қабаттары мен матрицаларының өлшемдері" id="dm" role="img" viewbox="0 0 960 600">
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
<text class="ttl" x="30" y="52">skip-gram: бір кіріс, C нысана</text>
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
<text class="lbl" x="592" y="108">«who» үшін y</text>
<text class="lbl" x="592" y="180">«the» үшін y</text>
<text class="cap" x="592" y="212">C = 2 нысана, қателер қосылады</text>
</g>
<g data-key="sgtbl">
<text class="cap" x="30" y="90">x       (1 × V)</text>
<text class="cap" x="30" y="112">W_in    (V × N)</text>
<text class="cap" x="30" y="134">h       (1 × N)</text>
<text class="cap" x="30" y="156">Uᵀ      (N × V)</text>
<text class="cap" x="30" y="178">ŷ       (1 × V)</text>
<text class="cap" x="30" y="200">нысана   C</text>
</g>
<line class="sep" x1="30" x2="930" y1="270" y2="270"></line>
<g data-key="cbin">
<text class="ttl" x="30" y="302">CBOW: C кіріс, бір нысана</text>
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
<text class="lblm" x="74" y="322">«who» үшін x</text>
<text class="lblm" x="74" y="442">«the» үшін x</text>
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
<text class="lblm" x="214" y="367">орташаланған кіріс</text>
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
<text class="lbl" x="592" y="440">«passes» үшін y</text>
<text class="cap" x="592" y="466">нысана біреу</text>
</g>
<g data-key="cbtbl">
<text class="cap" x="720" y="330">пішіндер сол қалпы:</text>
<text class="cap" x="720" y="356">W_in (V × N), Uᵀ (N × V)</text>
<text class="cap" x="720" y="376">h (1 × N), ŷ (1 × V)</text>
<text class="cap" x="720" y="404">айырма тек санауыштарда:</text>
<text class="cap" x="720" y="428">skip-gram: 1 кіріс, C нысана</text>
<text class="cap" x="720" y="450">CBOW: C кіріс, 1 нысана</text>
<text class="cap" x="720" y="478">терезе көлемі пішінге әсер етпейді:</text>
<text class="cap" x="720" y="498">C матрицаларға дейін жиылады</text>
</g>
<text class="legend" x="30" y="580">көк: деректер (кіріс пен дұрыс жауаптар) · сары: параметрлер мен жасырын қабат · жасыл: болжам</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="sgin" data-on="sgin sgtbl">
<div class="step-kicker">1-қадам · кіріс</div>
<h4>Кіріс қабатының ұзындығы сөздікке тең</h4>
<p>Сегіз дөңгелек сөздіктің сегіз сөзіне сәйкес келеді, соның біреуі ғана жанып тұр. Нақты модельде бұл бағанның ұзындығы жүз мың болар еді, сондықтан оны жадта ешқашан құрмайды: көбейтудің орнына индекс бойынша алады.</p>
</div>
<div class="step-panel" data-focus="sgw" data-on="sgin sgw sgtbl">
<div class="step-kicker">2-қадам · бірінші матрица</div>
<h4>W_in V-ны N-ге дейін тарылтады</h4>
<p>Трапеция тарылып салынған, өйткені пішіні <code>(V × N)</code> матрица ұзын сирек векторды қысқа тығыз векторға айналдырады. Барлық сөз векторы осында сақталады, әр сөзге бір жол.</p>
</div>
<div class="step-panel" data-focus="sgh" data-on="sgin sgw sgh sgtbl">
<div class="step-kicker">3-қадам · жасырын қабат</div>
<h4>Ені N тар жер</h4>
<p>Модельдің сөз туралы білетіні осы үш сан ғана. N ені қолмен беріледі және қанша тәуелсіз белгі сыятынын анықтайды: N = 3 болғанда екі түрлі бағыттың өзіне орын тар екенін 9-бөлімде көреміз.</p>
</div>
<div class="step-panel" data-focus="sgu" data-on="sgin sgw sgh sgu sgtbl">
<div class="step-kicker">4-қадам · екінші матрица</div>
<h4>Uᵀ N-ді қайтадан V-ға жаяды</h4>
<p>Пішіні бірінші матрицаның айнадағы бейнесіндей, бірақ бұл транспонирленген көшірме емес, параметрлердің тәуелсіз жиыны, әр сөздің екінші векторы. Әдістің есептеу шығынының бәрі дерлік осы жерде пайда болады.</p>
</div>
<div class="step-panel" data-focus="sgy" data-on="sgin sgw sgh sgu sgy sgtbl">
<div class="step-kicker">5-қадам · шығыс</div>
<h4>Тағы да сөздік ұзындығы, бірақ енді ықтималдықтар</h4>
<p>Пішіні кірістегідей, мазмұны басқа: кірісте бір бірлік элемент пен жеті нөл болған, шығыста қосындысы бірге тең сегіз сан тұр.</p>
</div>
<div class="step-panel" data-focus="sgt" data-on="sgin sgw sgh sgu sgy sgt sgtbl">
<div class="step-kicker">6-қадам · нысана нешеу</div>
<h4>Бір болжам C дұрыс жауаппен салыстырылады</h4>
<p>Екінші болжам пайда болмайды: бір <code>ŷ</code> «who» сөзімен де, «the» сөзімен де бөлек салыстырылады, ал қателер қосылады. Сондықтан skip-gram бір терезеден C мысал алады.</p>
</div>
<div class="step-panel" data-focus="cbavg" data-on="cbin cbavg cbw cby cbtbl">
<div class="step-kicker">7-қадам · төменде CBOW</div>
<h4>Бірде-бір пішін өзгерген жоқ</h4>
<p>C кіріс бірінші матрицаға <em>дейін</em> орташаланады, сондықтан тізбектің әрі қарайғы бөлігі сол қалпы: <code>(1 × V) → (V × N) → (1 × N) → (N × V) → (1 × V)</code>. Терезенің ені бірде-бір пішінге кірмейді, ол тек қанша жол түзету алатынына әсер етеді.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
<strong>Практикалық салдары.</strong> Терезенің ені бірде-бір пішінге кірмейтіндіктен, оны модель кодына ешбір түзетусіз өзгертуге болады: бұл деректер генераторының параметрі. Корпус көлемі де солай. Архитектураны шынымен өзгертетін жалғыз сан <code>N</code>, оны 100 мен 300 арасында таңдайды, себептеріне 9-бөлімде қайта ораламыз.
</div>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> CBOW мен skip-gram бір желіге әртүрлі сұрақ қояды; барлық тензордың пішіндері бірдей, тек санауыштар басқа: кірісте неше сөз, шығыста неше дұрыс жауап бар.
</div>

---

## 7-бөлім. Мыңдаған қадамда не болады

<p>
  Бір қадамды қолмен есептедік. Енді оларды көп рет іске қосамыз: сол 18 жұпты алып, 0,05 оқыту жылдамдығымен кездейсоқ ретпен қайта-қайта өтеміз де, шығын функциясы қайда келетінін көреміз.
</p>

<p>
  Бұл эксперименттің жауабы алдын ала белгілі, оны іске қоспай тұрып есептейік. Модель көршілердің үлестірімін болжайды; оның қолынан келетін ең жақсысы: корпустағы көршілердің шын үлестірімін қайталау. Осындай мінсіз болжаушының орташа шығыны шартты энтропияға тең
</p>

<div class="math-display" data-tex="H(\text{контекст} \mid \text{орталық}) = -\sum_{c} P(c) \sum_{o} P(o \mid c)\log P(o \mid c) = 0{,}9092"></div>

<p>
  Бұл ең төменгі шек. Ешқандай оқыту жылдамдығы да, ешқандай дәуір саны да <code>J</code>-ді одан төмен түсірмейді. Модельдің сыйымдылығы корпусты жаттап алуға жетсе ғана басқаша болар еді, ал <code>N = 3</code> болғанда ол жетпейді.
</p>

<p>Оқыту қалай жүретінін және векторлардың ішінде не қалғанын қадамдап көрейік.</p>

<div class="stage" id="stageTr" tabindex="0">
<div class="stage-figure">
<svg aria-label="Он сөздік корпустағы оқыту қисығы және үйренген үлестірімді эмпирикалық үлестіріммен салыстыру" id="tr" role="img" viewbox="0 0 960 500">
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
<text class="cap" x="30" y="34">18 жұптық корпуста skip-gram оқыту, қадам 0,05, толық softmax</text>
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
<text class="capm" x="315" y="446">дәуір, логарифмдік шкала</text>
<text class="capm" x="90" y="50">J</text>
</g>
<g data-key="start">
<line class="dash" x1="90" x2="550" y1="108" y2="108"></line>
<text class="cap" x="300" y="100">ln 8 = 2,0794: ештеңе білмейтін модель</text>
<circle class="dot" cx="90" cy="108" r="5"></circle>
<text class="red" x="100" y="130">басы: 2,0782</text>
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
<text class="red" x="228" y="200">10–50-дәуірлер: жұмыстың бәрі дерлік</text>
</g>
<g data-key="plateau">
<rect class="band" height="26" rx="6" width="228" x="326" y="356"></rect>
<text class="cap" x="326" y="348">тегіс бөлік: 3000 дәуірден кейін J = 0,9187</text>
</g>
<g data-key="limit">
<line class="dashg" x1="90" x2="550" y1="375" y2="375"></line>
<text class="grn" x="100" y="394">корпустың шартты энтропиясы 0,9092: абсолют шек</text>
</g>
<g data-key="bars">
<text class="lbl" x="610" y="56">модель «the» сөзі туралы не үйренді</text>
<text class="cap" x="610" y="78">көк: модель, жасыл: корпустағы үлес</text>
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
<text class="cap" x="610" y="418">нағыз бес көрші 0,19–0,21-ден алды,</text>
<text class="cap" x="610" y="438">қалған үш сөз 0,0003-тен 0,0099-ға дейін</text>
</g>
<g data-key="note" data-only="1">
<text class="red" x="30" y="470">жанама нәтиже: «man» мен «passes» көршілер жиыны бірдей, {the, who}, олардың векторларының косинусы 1,000000 болды</text>
</g>
<text class="legend" x="30" y="490">қызыл: шығын қисығы · жасыл: теориялық шек пен эмпирикалық үлес · көк: оқытылған модельдің болжамы</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="axes" data-on="axes">
<div class="step-kicker">1-қадам · нені өлшейміз</div>
<h4>Тік осьте бір жұпқа келетін орташа шығын</h4>
<p>Бір дәуір 18 жұптың бәрінен кездейсоқ ретпен бір рет өтуді білдіреді. Көлденең ось логарифмдік, әйтпесе графиктің қызық бөлігі сол жақ шетке жиылып қалады.</p>
</div>
<div class="step-panel" data-focus="start" data-on="axes start">
<div class="step-kicker">2-қадам · басы</div>
<h4>Оқытылмаған модель дәл ln V деңгейінде тұр</h4>
<p>2,0782 мен 2,0794: үшінші таңбаға дейін сәйкес келеді. Солай болуы керек те: кіші кездейсоқ салмақтар нөлге жақын логиттер береді, ал нөлдерден алынған softmax біркелкі үлестірім береді.</p>
</div>
<div class="step-panel" data-focus="curve" data-on="axes start curve">
<div class="step-kicker">3-қадам · төмендеу</div>
<h4>Негізгі оқыту 10-дәуір мен 50-дәуірдің арасында өтеді</h4>
<p>Оныншы дәуірге дейін қисық көлденең дерлік: градиенттер векторлардың өзіне пропорционал, ал олар әзірге өте кішкентай. Ұзындықтар өсе бастағанда оқыту күрт жылдамдайды.</p>
</div>
<div class="step-panel" data-focus="plateau" data-on="axes curve plateau">
<div class="step-kicker">4-қадам · тегіс бөлік</div>
<h4>Жүзінші дәуірден кейін ештеңе өзгермейді дерлік</h4>
<p>250-дәуірден 3000-дәуірге дейін шығын 0,9222-ден 0,9182-ге түседі, бұл 2750 өтуде мыңнан төрт. Тоқтаудың себебі оқыту қадамына да, дәуірлер санына да байланысты емес.</p>
</div>
<div class="step-panel" data-focus="limit" data-on="axes curve plateau limit">
<div class="step-kicker">5-қадам · шек</div>
<h4>Модель тілдің өзіндегі белгісіздікке тірелді</h4>
<p>Біздің корпуста «the» сөзінің бес түрлі көршісі бар, әрқайсысы бір реттен кездеседі. Модельдің қолынан келетін ең жақсысы: оларға 1/5-ден үлестіру. Осындай мінсіз болжаушының орташа шығыны 0,9092 шартты энтропиясына тең, біздің 0,9187 одан ерекшеленбейді дерлік.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · қаншасы алынбай қалды</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Басында</span>
<div class="math-display worked-math" data-tex="J = 2{,}0782"></div>
</div>
<div class="worked-cell worked-result">
<span>Енді</span>
<div class="math-display worked-math" data-tex="J = 0{,}9187 \ \ (\text{шек } 0{,}9092)"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> қолжетімді 1,1690 қордың 1,1595-ін модель алды, яғни 99,2 %. Мұндай кішкентай корпуста сөзге үш сан ондағының бәрін оңай сипаттайды.</p>
</div>
</div>
<div class="step-panel" data-focus="bars" data-on="axes curve limit bars">
<div class="step-kicker">6-қадам · нақты не үйренілді</div>
<h4>Модель эмпирикалық жиіліктерді қайталады</h4>
<p>«the» қасында шынымен тұрған бес сөз шамамен 0,2-ден алды, бұл олардың корпустағы үлесі. «should», «the» және «who» сөздері «the» қасында кездеспеген, сондықтан оларға нөлге жуық мән тиді. Модель шартты үлестірімге бейімделді, мұнда «түсіну» жоқ.</p>
</div>
<div class="step-panel" data-focus="note" data-on="bars note">
<div class="step-kicker">7-қадам · қорытынды</div>
<h4>Бірдей көршілер бірдей вектор береді</h4>
<p>Бұл дистрибутивтік гипотезаның шекті жағдайы. Модель сөздерді тек көршілерінің үлестірімі бойынша ажыратады, сондықтан контекстері дәл бірдей екі сөзді айыру мүмкін болмай қалады. Нақты корпуста толық сәйкестік болмайды, косинус жоғары шығады, бірақ бірге тең болмайды.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Бұдан жалпы ереже шығады. Модель сөзді тек көршілерінің жиыны арқылы көреді, сондықтан векторлар арасындағы қашықтық мағыналардың емес, контекстердің ұқсастығын көрсетеді. Әдетте бұл екеуі бір нәрсе, бірақ әрдайым емес: «жақсы» мен «сұмдық» сөздерінің контекстері бірдей дерлік, сондықтан нақты корпустарда олардың косинусы жоғары болады. Антонимдер дистрибутивтік векторлардың белгілі әлсіз жері болып қала береді, оны корпус көлемі де, өлшемділік те түзетпейді.
</p>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> оқыту көршілердің шартты үлестіріміне жинақталады, ал оның сапасы тілдің өз энтропиясымен шектеледі; векторларға тек кімнің кіммен қатар тұратыны туралы ақпарат түседі.
</div>

---

## 8-бөлім. Неге softmax-тан бас тартуға тура келді

<p>
  Осы уақытқа дейін есептегеннің бәрі жұмыс істейді, бірақ масштабталмайды. Мәселе бөлімде: бір ықтималдықты алу үшін бүкіл сөздіктен өту керек, ал бір оқыту қадамын жасау үшін <code>U</code> матрицасының барлық <code>V</code> жолын жаңарту керек. Сегіз сөзі бар шағын сөздікте бұл сегіз скаляр көбейтінді, нақты сөздікте жүз мың, әрі миллиардтаған жұптың әрқайсысында осылай.
</p>

<p>
  2013 жылғы екінші мақалада ұсынылған шешім есепті ауыстыруға негізделген. «<code>V</code> сөздің қайсысы қатар тұр?» деген сұрақтың орнына модель «бұл сөздер жұбы шынайы ма, жалған ба?» деген сұраққа жауап беруге оқытылады. Бұл енді бинарлық классификация, оған сөздік бойынша нормалау керек емес.
</p>

<div class="math-display" data-tex="J_{ns} = -\log \sigma(u_o^{\top} v_c) \; - \sum_{n=1}^{k} \log \sigma(-u_n^{\top} v_c)"></div>

<p>
  Бірінші қосылғыш нағыз көршімен скаляр көбейтіндіні жоғары тартады, қалған <code>k</code> қосылғыш кездейсоқ таңдалған сөздермен көбейтінділерді төмен тартады. <code>U</code>-дың <code>V</code> жолының орнына тек <code>k + 1</code> жолы жаңартылады. Әдетте кіші корпустарда <code>k = 5…20</code>, үлкендерінде <code>k = 2…5</code> алынады.
</p>

<p>Бұл қаншаға түсетінін және «жалған» сөздер қалай таңдалатынын қадамдап көрейік.</p>

<div class="stage" id="stageNg" tabindex="0">
<div class="stage-figure">
<svg aria-label="Толық softmax пен negative sampling: жаңартудың құны және теріс мысалдардың үлестірімі" id="ng" role="img" viewbox="0 0 960 560">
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
<text class="ttl" x="56" y="88">толық softmax</text>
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
<text class="cap" x="66" y="119">man үшін u</text>
<text class="cap" x="66" y="273">who үшін u</text>
<text class="red" x="256" y="150">барлық V жол</text>
<text class="red" x="256" y="170">әр жұпта</text>
<text class="red" x="256" y="190">қайта есептеледі</text>
<text class="cap" x="60" y="298">бөлімге V скаляр көбейтінді керек</text>
</g>
<g data-key="ns">
<rect class="bx" height="248" rx="9" width="430" x="490" y="60"></rect>
<text class="ttl" x="506" y="88">negative sampling, k = 2</text>
<text class="cap" x="506" y="108">есеп ауысты: шынайы жұпты жалғаннан ажырату</text>
</g>
<g data-key="pos">
<rect class="rowg" height="34" rx="6" width="170" x="510" y="122"></rect>
<text class="lbl" x="522" y="144">who: шынайы</text>
<text class="grn" x="694" y="138">σ(u·v) = 0,4948</text>
<text class="cap" x="694" y="156">1-ге жақын болсын</text>
</g>
<g data-key="neg">
<rect class="rowr" height="34" rx="6" width="170" x="510" y="172"></rect>
<text class="lbl" x="522" y="194">sword: шу</text>
<text class="red" x="694" y="188">σ(−u·v) = 0,4924</text>
<rect class="rowr" height="34" rx="6" width="170" x="510" y="216"></rect>
<text class="lbl" x="522" y="238">man: шу</text>
<text class="red" x="694" y="232">σ(−u·v) = 0,4896</text>
<text class="cap" x="694" y="250">1-ге жақын болсын</text>
</g>
<g data-key="jns">
<text class="lbl" x="506" y="278">J = 0,7036 + 0,7084 + 0,7142 = 2,1262</text>
<text class="cap" x="506" y="298">27 санның орнына 12 сан өзгереді</text>
</g>
<g data-key="uni">
<text class="cap" x="30" y="342">жалған сөздер қайдан алынады: жиілік бойынша емес, 3/4 дәрежесіндегі жиілік бойынша (қосындыға нормаланған)</text>
<line class="sep" x1="40" x2="920" y1="352" y2="352"></line>
<text class="wlbl" x="140" y="374">сөз</text>
<text class="wlbl" x="140" y="404">корпустағы үлес</text>
<text class="wlbl" x="140" y="434">үлес⁰′⁷⁵</text>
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
<text class="lbl" x="56" y="474">бір ядрода өлшенген, V = 100 000, N = 300, бір жұп бойынша бір қадам</text>
<text class="cap" x="56" y="496">толық softmax: 33 571 мкс   ·   negative sampling, k = 5: 13,2 мкс   ·   айырмасы 2541 есе</text>
<text class="cap" x="56" y="518">миллиард жұп: 388 тәулік және 3,7 сағат</text>
</g>
<text class="legend" x="30" y="550">жасыл: шынайы жұп · қызыл: теріс мысал мен құны · көк: жиі сөздің тегістелген үлесі</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="soft" data-on="soft">
<div class="step-kicker">1-қадам · мәселе</div>
<h4>Softmax-тың бөлімі бүкіл сөздікке тәуелді</h4>
<p>Бір сөздің ықтималдығын есептеу үшін барлық <code>V</code> бойынша экспоненталарды қосу керек. Сондықтан тура өтуге де, кері өтуге де <code>U</code>-дың барлық жолы қатысады, тіпті жұпқа еш қатысы жоқтары да.</p>
</div>
<div class="step-panel" data-focus="cost" data-on="soft cost">
<div class="step-kicker">2-қадам · қаншаға түседі</div>
<h4>Бір жұпқа отыз үш миллисекунд</h4>
<p>Жүз мың сөзі бар сөздікте <code>N = 300</code> болғанда толық softmax-тың бір қадамы 33,6 мс алады. Миллиард жұптық корпус, word2vec үшін әдеттегі көлем, бір жылдан астам үзіліссіз есептеуді қажет етер еді. Әдісті бұл түрінде қолдануға болмайды.</p>
</div>
<div class="step-panel" data-focus="ns" data-on="soft ns">
<div class="step-kicker">3-қадам · есепті ауыстыру</div>
<h4>«V ішінен қайсысы?» орнына «жұп шынайы ма, жоқ па?» деп сұраймыз</h4>
<p>Көп кластық есеп бинарлық есептер жиынымен ауыстырылады. Модель енді үлестірім бермейді, ол «бұл екі сөз қатар кездесті ме?» деген сұраққа жауап береді, softmax орнына сигмоида қолданылады.</p>
</div>
<div class="step-panel" data-focus="pos" data-on="soft ns pos">
<div class="step-kicker">4-қадам · оң мысал</div>
<h4>Шынайы жұпты бірге қарай тартамыз</h4>
<p><code>(passes, who)</code> жұбы үшін <code>σ(u_who · v_passes)</code> мәнін есептейміз. Қазір ол 0,4948: модель бұл жұпты кездейсоқ жұптан ажыратпайды. Шығыны <code>−log 0,4948 = 0,7036</code>.</p>
</div>
<div class="step-panel" data-focus="neg" data-on="soft ns pos neg">
<div class="step-kicker">5-қадам · теріс мысалдар</div>
<h4>k кездейсоқ сөзді бөтен көршілер деп жариялаймыз</h4>
<p>«sword» пен «man» сөздерін алып, <code>σ(−u·v)</code> бірге жақын болуын, яғни скаляр көбейтінді теріс болуын талап еттік. Бұл сөздердің ешқайсысы шынымен «passes» қасында тұрмаған, бірақ мұны ешкім тексермейді: үлкен сөздікте кездейсоқ сөз көрші болмайды деуге болады.</p>
</div>
<div class="step-panel" data-focus="jns" data-on="soft ns pos neg jns">
<div class="step-kicker">6-қадам · шығын мен градиент</div>
<h4>Сөздік бойынша қосындының орнына үш қосылғыш</h4>
<p>Орталық векторы бойынша градиент <code>(σ(u_o·v) − 1)·u_o + Σ σ(u_n·v)·u_n</code>-ге тең: softmax-тағыдай тартылу мен тебілу, бірақ сегіз мың сөзден емес, үш сөзден ғана.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · сол passes → who жұбы</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Толық softmax</span>
<div class="math-display worked-math" data-tex="-\log \hat{y}_{who} = 2{,}1169"></div>
</div>
<div class="worked-cell worked-result">
<span>Negative sampling</span>
<div class="math-display worked-math" data-tex="J_{ns} = 2{,}1262"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> сандар бірдей дерлік, бірақ бұл кездейсоқ сәйкестік: кездейсоқ инициализацияда сигмоидалардың бәрі 0,5 шамасында, ал <code>3·(−log 0,5) = 2,079</code>. Бұл шамалар әртүрлі есептеледі, олардың оптимумы да әртүрлі.</p>
</div>
</div>
<div class="step-panel" data-focus="uni" data-on="soft uni cost">
<div class="step-kicker">7-қадам · жалған сөздер қайдан алынады</div>
<h4>3/4 дәрежесіндегі жиілік</h4>
<p>Сөздерді біркелкі алсақ, сирек сөздерге тым көп көңіл бөлінеді; жиілік бойынша алсақ, теріс мысалдардың бәрі дерлік көмекші сөздер болып шығады. 3/4 дәрежесін авторлар тәжірибе арқылы таңдаған: біздің корпуста «the» сөзінің үлесі 0,3000-нан 0,2456-ға түседі, ал әр сирек сөздің үлесі 0,1000-нан 0,1078-ге өседі.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
<strong>Жиілікке қатысты екінші тәсіл: ішінара іріктеу (subsampling).</strong> «the» сөзі теріс мысалдар таңдауын бұзып қана қоймайды, ол оң жұптарға да бәрінен жиі түседі, бірақ ештеңе хабарламайды дерлік. Сондықтан жиі сөздер корпустан <span class="math-inline" data-tex="1 - \sqrt{t/f(w)}"></span> ықтималдығымен алып тасталады. Әдеттегі <span class="math-inline" data-tex="t = 10^{-3}"></span> және біздің корпустағы «the» үлесі 0,3 болғанда бұл 0,9423 береді: он кездесудің тоғызы оқытуға түспейді. <span class="math-inline" data-tex="f(w) &lt; t"></span> болатын сирек сөздер ешқашан алып тасталмайды.
</div>

<div class="callout-red">
<strong>Бұл үшін не төледік.</strong> Negative sampling softmax оңтайландыратын функцияны емес, басқасын оңтайландырады. Леви мен Голдберг көрсеткендей, оның оптимумы бастапқы шартты үлестірімге емес, <code>log k</code>-ға жылжытылған PMI матрицасына сәйкес келеді, яғни модель ықтималдықтық болудан қалады. Іс жүзінде бұл кедергі емес, өйткені векторлар сөздерді болжау үшін емес, салыстыру үшін керек. Бірақ negative sampling-ке көшкеннен кейін «word2vec <span class="math-inline" data-tex="P(o \mid c)"></span> мәнін бағалайды» деу енді дұрыс емес.
</div>

### Softmax-ты айналып өтудің тағы екі тәсілі

<p>
  Negative sampling жалғыз шешім емес. Одан да бұрын Коллобер мен Уэстон (2008) ықтималдықтарды мүлде есептемеуді ұсынған: желі мәтін терезесіне баға қояды, ал нағыз терезе орталық сөзі кездейсоқ сөзбен ауыстырылған бүлінген терезеден жоғары баға алуы керек.
</p>

<div class="stage" id="stage-s50" tabindex="0"><div class="stage-figure"><svg aria-label="Контрастты бағалау" class="sd" id="s50" role="img" style="max-width:1030px;margin:0 auto" viewbox="8 -4 954 292">
<style>#s50 { font-family: Helvetica, Arial, sans-serif; } #s50 text { fill: #111111; }</style>
<defs><marker id="s50-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="ttl" data-only="1"><foreignobject height="40" width="440" x="20" y="8"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Оң:</b> <i>He sat <span style="color:#2020E0">on</span> a chair</i></p></div></foreignobject><foreignobject height="40" width="460" x="490" y="8"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Теріс:</b> <i>He sat <span style="color:#F01010">abracadabra</span> a chair</i></p></div></foreignobject></g>
<g data-key="nets" data-only="1" style=""><line marker-end="url(#s50-a)" stroke="#5E5850" stroke-width="2" x1="240" x2="240" y1="128" y2="82"></line><foreignobject height="26" width="36" x="222" y="52"><div class="svg-math svg-math-md svg-math-center" data-tex="s" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="110" x="244" y="94"><div class="svg-math svg-math-sm" data-tex="W_{out}\in\mathbb{R}^{h\times|1|}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EAF2FB" height="26" rx="5" stroke="#3576C0" stroke-width="1" width="260" x="110" y="128"></rect><line stroke="#fff" stroke-width="1" x1="138.9" x2="138.9" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="167.8" x2="167.8" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="196.7" x2="196.7" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="225.6" x2="225.6" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="254.4" x2="254.4" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="283.3" x2="283.3" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="312.2" x2="312.2" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="341.1" x2="341.1" y1="128" y2="154"></line><text font-size="15" text-anchor="middle" x="124.4" y="146.0">.</text><text font-size="15" text-anchor="middle" x="153.3" y="146.0">.</text><text font-size="15" text-anchor="middle" x="182.2" y="146.0">.</text><text font-size="15" text-anchor="middle" x="211.1" y="146.0">.</text><text font-size="15" text-anchor="middle" x="240.0" y="146.0">.</text><text font-size="15" text-anchor="middle" x="268.9" y="146.0">.</text><text font-size="15" text-anchor="middle" x="297.8" y="146.0">.</text><text font-size="15" text-anchor="middle" x="326.7" y="146.0">.</text><text font-size="15" text-anchor="middle" x="355.6" y="146.0">.</text><line stroke="#3576C0" stroke-width="1.2" x1="110" x2="140" y1="154" y2="226"></line><line stroke="#3576C0" stroke-width="1.2" x1="370" x2="340" y1="154" y2="226"></line><foreignobject height="22" width="100" x="190" y="158"><div class="svg-math svg-math-sm svg-math-center" data-tex="W_h\;\in" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="100" x="190" y="178"><div class="svg-math svg-math-sm svg-math-center" data-tex="\mathbb{R}^{2d\times h}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="165" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="265" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_w" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="22" rx="5" stroke="#5E5850" stroke-width="1" width="200" x="140" y="226"></rect><line stroke="#5E5850" stroke-width="1" x1="240.0" x2="240.0" y1="226" y2="248"></line><text font-size="15" text-anchor="middle" x="190.0" y="242.0"></text><text font-size="15" text-anchor="middle" x="290.0" y="242.0"></text><text font-size="17" font-style="italic" text-anchor="middle" x="190" y="272">sat</text><text font-size="17" font-style="italic" text-anchor="middle" x="290" y="272">on</text><line marker-end="url(#s50-a)" stroke="#5E5850" stroke-width="2" x1="720" x2="720" y1="128" y2="82"></line><foreignobject height="26" width="36" x="702" y="52"><div class="svg-math svg-math-md svg-math-center" data-tex="s_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="110" x="724" y="94"><div class="svg-math svg-math-sm" data-tex="W_{out}\in\mathbb{R}^{h\times|1|}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EAF2FB" height="26" rx="5" stroke="#3576C0" stroke-width="1" width="260" x="590" y="128"></rect><line stroke="#fff" stroke-width="1" x1="618.9" x2="618.9" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="647.8" x2="647.8" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="676.7" x2="676.7" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="705.6" x2="705.6" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="734.4" x2="734.4" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="763.3" x2="763.3" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="792.2" x2="792.2" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="821.1" x2="821.1" y1="128" y2="154"></line><text font-size="15" text-anchor="middle" x="604.4" y="146.0">.</text><text font-size="15" text-anchor="middle" x="633.3" y="146.0">.</text><text font-size="15" text-anchor="middle" x="662.2" y="146.0">.</text><text font-size="15" text-anchor="middle" x="691.1" y="146.0">.</text><text font-size="15" text-anchor="middle" x="720.0" y="146.0">.</text><text font-size="15" text-anchor="middle" x="748.9" y="146.0">.</text><text font-size="15" text-anchor="middle" x="777.8" y="146.0">.</text><text font-size="15" text-anchor="middle" x="806.7" y="146.0">.</text><text font-size="15" text-anchor="middle" x="835.6" y="146.0">.</text><line stroke="#3576C0" stroke-width="1.2" x1="590" x2="620" y1="154" y2="226"></line><line stroke="#3576C0" stroke-width="1.2" x1="850" x2="820" y1="154" y2="226"></line><foreignobject height="22" width="100" x="670" y="158"><div class="svg-math svg-math-sm svg-math-center" data-tex="W_h\;\in" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="100" x="670" y="178"><div class="svg-math svg-math-sm svg-math-center" data-tex="\mathbb{R}^{2d\times h}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="645" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="745" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_w" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="22" rx="5" stroke="#5E5850" stroke-width="1" width="200" x="620" y="226"></rect><line stroke="#5E5850" stroke-width="1" x1="720.0" x2="720.0" y1="226" y2="248"></line><text font-size="15" text-anchor="middle" x="670.0" y="242.0"></text><text font-size="15" text-anchor="middle" x="770.0" y="242.0"></text><text font-size="17" font-style="italic" text-anchor="middle" x="670" y="272">sat</text><text font-size="17" font-style="italic" text-anchor="middle" x="770" y="272">abracadabra</text></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="ttl" data-on="ttl"><div class="step-kicker">1-қадам (барлығы 2)</div><h4>Оң терезе және бүлінген терезе</h4><p>Коллобер мен Уэстонның (2008) идеясы: мәтіннің нағыз терезесін және орталық сөзі кездейсоқ сөзбен ауыстырылған сол терезені аламыз.</p></div>
<div class="step-panel" data-focus="nets" data-on="ttl nets b1 b2 b3 b4 b5 b6"><div class="step-kicker">2-қадам (барлығы 2)</div><h4>Желі бір сан, яғни баға береді</h4><p>Әр терезенің үстінде бір желі тұр: <span class="math-inline" data-tex="v_c"></span> мен <span class="math-inline" data-tex="v_w"></span> векторларының конкатенациясы (кірістегі <span class="math-inline" data-tex="2d"></span> осыдан), жасырын қабат, бір санға сызықтық шығыс. Сол жақта нағыз терезенің бағасы <span class="math-inline" data-tex="s"></span>, оң жақта бүлінгенінікі <span class="math-inline" data-tex="s_c"></span>. Мұнда softmax жоқ.</p><div class="slide-points"><ul><li>Біз <span class="math-inline" data-tex="s"></span> мәнінің <span class="math-inline" data-tex="s_c"></span> мәнінен үлкен болғанын қалаймыз</li></ul></div><p>Нағыз терезе бүлінгенінен жоғары бағалануы керек.</p><div class="slide-points"><ul><li>Жақсы, <span class="math-inline" data-tex="s - s_c"></span> мәнін максималдап көрейік</li></ul></div><p>Айырманы максималдауға болады, бірақ салмақтардың масштабын үлкейту арқылы оны шексіз өсіре беруге болады.</p><div class="slide-points"><ul><li>Бірақ айырма <span class="math-inline" data-tex="m"></span> мәнінен кем болмағаны жақсы болар еді</li></ul></div><p>Нағыз терезе бүлінгенінен кем дегенде <span class="math-inline" data-tex="m"></span> мәніне жақсы болса жетеді.</p><div class="slide-points"><ul><li>Онда <span class="math-inline" data-tex="s - (s_c + m)"></span> мәнін максималдауға болады</li></ul></div><p><span class="math-inline" data-tex="m"></span> қосылғышы мақсатты жылжытады.</p><p>Онда мысал ештеңе үйретпейді.</p><div class="slide-points"><ul><li>Ал егер <span class="math-inline" data-tex="s &gt; s_c + m"></span> болса ше? <i>(ештеңе істемеу)</i></li></ul></div><p>Қормен ажыратылып қойған жұптар градиент бермеуі керек.</p><div class="slide-points"><div class="math-display" data-tex="\min \;\; \max(0,\, m-(s-s_c))"></div></div><p>Сондықтан <span class="math-inline" data-tex="\max(0,\, m-(s-s_c))"></span> мәнін минималдайды: айырма <span class="math-inline" data-tex="m"></span> мәнінен кіші болғанша айыппұл бар, оған жеткенде ол жоғалады.</p></div>
</div>
</div>

<p>
  Үшінші тәсіл сөздік бойынша нағыз үлестірімді сақтайды, бірақ оны жылдамырақ есептейді. Сөздер бинарлық ағаштың жапырақтарына орналастырылады, ал сөздің ықтималдығы тамырдан басталатын жолдағы бұрылыстар ықтималдықтарының көбейтіндісіне тең. Барлық <span class="math-inline" data-tex="|V|"></span> сөз бойынша қосындының орнына ұзындығы <span class="math-inline" data-tex="\log_2 |V|"></span> жол: 100 000 сөзі бар сөздікте шамамен 17 сигмоида.
</p>

<div class="stage" id="stage-s53" tabindex="0"><div class="stage-figure"><svg aria-label="Иерархиялық softmax: ағаш пен жол" class="sd" id="s53" role="img" style="max-width:570px;margin:0 auto" viewbox="-2 18 528 493">
<style>#s53 { font-family: Helvetica, Arial, sans-serif; } #s53 text { fill: #111111; }</style>
<defs><marker id="s53-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="redout" data-only="1"><rect fill="#FCEBEA" height="28" rx="5" stroke="#C30B0A" stroke-width="1" width="400" x="79" y="226"></rect><line stroke="#fff" stroke-width="1" x1="112.3" x2="112.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="145.7" x2="145.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="179.0" x2="179.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="212.3" x2="212.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="245.7" x2="245.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="279.0" x2="279.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="312.3" x2="312.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="345.7" x2="345.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="379.0" x2="379.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="412.3" x2="412.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="445.7" x2="445.7" y1="226" y2="254"></line><text font-size="16" text-anchor="middle" x="95.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="129.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="162.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="195.7" y="245.0">1</text><text font-size="16" text-anchor="middle" x="229.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="262.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="295.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="329.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="362.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="395.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="429.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="462.3" y="245.0">.</text><text font-size="15" font-style="italic" style="fill:#FF8080" text-anchor="middle" x="196" y="272">on</text><line stroke="#C30B0A" stroke-width="1.2" x1="79" x2="120" y1="254" y2="330"></line><line stroke="#C30B0A" stroke-width="1.2" x1="479" x2="440" y1="254" y2="330"></line><rect fill="#EAF2FB" height="28" rx="5" stroke="#3576C0" stroke-width="1" width="320" x="120" y="330"></rect><line stroke="#fff" stroke-width="1" x1="152.0" x2="152.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="184.0" x2="184.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="216.0" x2="216.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="248.0" x2="248.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="280.0" x2="280.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="312.0" x2="312.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="344.0" x2="344.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="376.0" x2="376.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="408.0" x2="408.0" y1="330" y2="358"></line><text font-size="15" text-anchor="middle" x="136.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="168.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="200.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="232.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="264.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="296.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="328.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="360.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="392.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="424.0" y="349.0">.</text><foreignobject height="24" width="70" x="444" y="332"><div class="svg-math svg-math-sm" data-tex="h = v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><line stroke="#3576C0" stroke-width="1.2" x1="120" x2="150" y1="358" y2="440"></line><line stroke="#3576C0" stroke-width="1.2" x1="440" x2="410" y1="358" y2="440"></line><rect fill="#fff" height="26" rx="5" stroke="#5E5850" stroke-width="1" width="259.98" x="150" y="440"></rect><line stroke="#5E5850" stroke-width="1" x1="187.14" x2="187.14" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="224.28" x2="224.28" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="261.42" x2="261.42" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="298.56" x2="298.56" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="335.7" x2="335.7" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="372.84000000000003" x2="372.84000000000003" y1="440" y2="466"></line><text font-size="15" text-anchor="middle" x="168.57" y="458.0">0</text><text font-size="15" text-anchor="middle" x="205.71" y="458.0">1</text><text font-size="15" text-anchor="middle" x="242.85" y="458.0">0</text><text font-size="15" text-anchor="middle" x="279.99" y="458.0">...</text><text font-size="15" text-anchor="middle" x="317.13" y="458.0">0</text><text font-size="15" text-anchor="middle" x="354.27" y="458.0">0</text><text font-size="15" text-anchor="middle" x="391.40999999999997" y="458.0">0</text><text font-size="18" font-style="italic" text-anchor="middle" x="280" y="494">sat</text><foreignobject height="50" width="260" x="200" y="170"><div class="svg-math svg-math-md svg-math-center" data-tex="max\,\dfrac{e^{v_c^Tu_w}}{\sum_{|V|}e^{v_c^Tu_w}}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="tree" data-only="1" style=""><rect fill="#F1EEE6" height="28" rx="5" stroke="#DDD8CC" stroke-width="1" width="400" x="79" y="226"></rect><line stroke="#fff" stroke-width="1" x1="112.3" x2="112.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="145.7" x2="145.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="179.0" x2="179.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="212.3" x2="212.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="245.7" x2="245.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="279.0" x2="279.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="312.3" x2="312.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="345.7" x2="345.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="379.0" x2="379.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="412.3" x2="412.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="445.7" x2="445.7" y1="226" y2="254"></line><text font-size="16" text-anchor="middle" x="95.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="129.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="162.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="195.7" y="245.0">1</text><text font-size="16" text-anchor="middle" x="229.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="262.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="295.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="329.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="362.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="395.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="429.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="462.3" y="245.0">.</text><text font-size="15" font-style="italic" style="fill:#FF8080" text-anchor="middle" x="196" y="272">on</text><line stroke="#C30B0A" stroke-width="1.2" x1="79" x2="120" y1="254" y2="330"></line><line stroke="#C30B0A" stroke-width="1.2" x1="479" x2="440" y1="254" y2="330"></line><rect fill="#EAF2FB" height="28" rx="5" stroke="#3576C0" stroke-width="1" width="320" x="120" y="330"></rect><line stroke="#fff" stroke-width="1" x1="152.0" x2="152.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="184.0" x2="184.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="216.0" x2="216.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="248.0" x2="248.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="280.0" x2="280.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="312.0" x2="312.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="344.0" x2="344.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="376.0" x2="376.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="408.0" x2="408.0" y1="330" y2="358"></line><text font-size="15" text-anchor="middle" x="136.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="168.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="200.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="232.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="264.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="296.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="328.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="360.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="392.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="424.0" y="349.0">.</text><foreignobject height="24" width="70" x="444" y="332"><div class="svg-math svg-math-sm" data-tex="h = v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><line stroke="#3576C0" stroke-width="1.2" x1="120" x2="150" y1="358" y2="440"></line><line stroke="#3576C0" stroke-width="1.2" x1="440" x2="410" y1="358" y2="440"></line><rect fill="#fff" height="26" rx="5" stroke="#5E5850" stroke-width="1" width="259.98" x="150" y="440"></rect><line stroke="#5E5850" stroke-width="1" x1="187.14" x2="187.14" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="224.28" x2="224.28" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="261.42" x2="261.42" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="298.56" x2="298.56" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="335.7" x2="335.7" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="372.84000000000003" x2="372.84000000000003" y1="440" y2="466"></line><text font-size="15" text-anchor="middle" x="168.57" y="458.0">0</text><text font-size="15" text-anchor="middle" x="205.71" y="458.0">1</text><text font-size="15" text-anchor="middle" x="242.85" y="458.0">0</text><text font-size="15" text-anchor="middle" x="279.99" y="458.0">...</text><text font-size="15" text-anchor="middle" x="317.13" y="458.0">0</text><text font-size="15" text-anchor="middle" x="354.27" y="458.0">0</text><text font-size="15" text-anchor="middle" x="391.40999999999997" y="458.0">0</text><text font-size="18" font-style="italic" text-anchor="middle" x="280" y="494">sat</text><line stroke="#5E5850" stroke-width="1.5" x1="278" x2="139" y1="42" y2="103"></line><line stroke="#5E5850" stroke-width="1.5" x1="278" x2="414" y1="42" y2="103"></line><line stroke="#5E5850" stroke-width="1.5" x1="139" x2="106" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="139" x2="176" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="414" x2="380" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="414" x2="451" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="106" x2="87" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="106" x2="123" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="176" x2="159" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="176" x2="193" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="380" x2="360" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="380" x2="397" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="451" x2="433" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="451" x2="470" y1="159" y2="196"></line><circle cx="278" cy="42" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="139" cy="103" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="414" cy="103" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="106" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="176" cy="159" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="380" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="451" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="87" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="123" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="159" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="193" cy="206" fill="#FCEBEA" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="360" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="397" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="433" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="470" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><text font-size="18" text-anchor="middle" x="275" y="210">.     .     .     .</text></g>
<g data-key="pi" data-only="1" style=""><foreignobject height="22" width="120" x="150" y="32"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_1 = 1" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="120" x="10" y="93"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_2 = 0" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="120" x="190" y="149"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_3 = 0" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="u" data-only="1" style=""><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="40" x="300" y="36"></rect><foreignobject height="22" width="30" x="342" y="30"><div class="svg-math svg-math-sm" data-tex="u_1" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="40" x="160" y="97"></rect><foreignobject height="22" width="30" x="202" y="91"><div class="svg-math svg-math-sm" data-tex="u_2" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="34" x="466" y="164"></rect><foreignobject height="22" width="30" x="466" y="174"><div class="svg-math svg-math-sm" data-tex="u_V" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="redout b1" data-on="redout b1"><div class="step-kicker">1-қадам (барлығы 4)</div><h4>Бастапқы нүкте: кәдімгі softmax</h4><div class="slide-points"><ul><li><span class="math-inline" data-tex="|V|"></span> жапырағы бар бинарлық ағаш құрамыз, сөздіктің әр сөзіне бір жапырақ</li></ul></div><p>Төменде таныс желі: sat → <span class="math-inline" data-tex="h = v_c"></span> жасырын қабаты → бүкіл сөздік бойынша қызыл шығыс, онда дұрыс on сөзі бірмен белгіленген. Шығыстың үстіндегі формула сол қымбат softmax. Бұл шығысты ағашпен ауыстырамыз.</p></div>
<div class="step-panel" data-focus="tree" data-on="b1 tree b2 b3"><div class="step-kicker">2-қадам (барлығы 4)</div><h4>Шығыс қабатының орнына ағаш</h4><p>Шығыс қабаты сұр түске боялды: ол енді есептелмейді. Оның үстінде бинарлық ағаш, жапырақтары сөздіктің сөздеріне сәйкес келеді (қызыл дөңгелектер), боялған жапырақ on сөзі.</p><div class="slide-points"><ul><li>Тамырдан әр жапыраққа жалғыз жол апарады</li></ul></div><p>Ағашта тамырдан жапыраққа апаратын жол біреу ғана, сондықтан сөзді таңдау жолды таңдаумен бірдей.</p><div class="slide-points"><ul><li><span class="math-inline" data-tex="l(w_1), l(w_2), \dots, l(w_p)"></span> тамырдан <span class="math-inline" data-tex="w"></span> сөзіне дейінгі жолдағы түйіндер болсын</li></ul></div><p>on үшін бұл боялған үш көк түйін: тамыр, оның сол жақ баласы және соның оң жақ баласы.</p></div>
<div class="step-panel" data-focus="pi" data-on="b1 tree b2 b3 pi"><div class="step-kicker">3-қадам (барлығы 4)</div><h4>Жол коды: бұрылыстар векторы</h4><div class="slide-points"><ul><li><span class="math-inline" data-tex="\pi(w)"></span> мынадай бинарлық вектор болсын:</li></ul><div><table class="cases"><tbody><tr><td><span class="math-inline" data-tex="\pi(w)_k = 1"></span></td><td>жол <span class="math-inline" data-tex="l(w_k)"></span> түйінінде солға бұрылады</td></tr><tr><td><span class="math-inline" data-tex="\phantom{\pi(w)_k} = 0"></span></td><td><i>әйтпесе</i></td></tr></tbody></table></div></div><p>Түйіндердің сол жағында on сөзіне апаратын жолдың коды жазылған: алдымен солға (1), содан кейін оңға (0), тағы бір рет оңға (0). Вектордың ұзындығы жапырақтың тереңдігіне тең.</p></div>
<div class="step-panel" data-focus="u" data-on="b1 tree b2 b3 pi u b6"><div class="step-kicker">4-қадам (барлығы 4)</div><h4>Ішкі түйіндердің векторлары</h4><div class="slide-points"><ul><li>Соңында әр ішкі түйінге <span class="math-inline" data-tex="u_i"></span> векторы сәйкес қойылады</li></ul></div><p>Сұр жолақтар <span class="math-inline" data-tex="u_1"></span>, <span class="math-inline" data-tex="u_2"></span>, …, <span class="math-inline" data-tex="u_V"></span> түйіндердің оқытылатын векторлары. Олар шығыс сөздерінің векторларын алмастырады.</p><div class="slide-points"><ul><li>Сонымен, модель параметрлері: <span class="math-inline" data-tex="\mathbf{W}_{context}"></span> және <span class="math-inline" data-tex="u_1, u_2, \dots, u_v"></span> (іс жүзінде параметр саны бұрынғыдай)</li></ul></div><p><span class="math-inline" data-tex="|V|"></span> жапырағы бар бинарлық ағаштың дәл <span class="math-inline" data-tex="|V|-1"></span> ішкі түйіні болады, сондықтан түйін векторларының саны <span class="math-inline" data-tex="W_{word}"></span> ішіндегі сөз векторларының санымен бірдей дерлік. Тек есептеу құны өзгереді.</p></div>
</div>
</div>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> negative sampling «жүз мың сөздің ішінен бір сөзді болжа» есебін «шынайы жұпты бірнеше кездейсоқ жұптан ажырат» есебіне ауыстырады, осы ауыстыру word2vec-ті интернет көлеміндегі корпустарда оқытуға мүмкіндік берді.
</div>

---

## 9-бөлім. «king − man + woman» қайдан шығады

<p>
  word2vec туралы ең белгілі дерек: векторлар аналогиялар арифметикасын қолдайды. Бұл қасиетті шығын функциясына ешкім енгізген жоқ, онда тек көршілерді болжау туралы айтылады. Ол өздігінен пайда болады, себебін бақылап шығуға болады.
</p>

<p>
  Екі белгіміз бар делік, әрқайсысы көршілердің үлестірімін болжауға болатындай өзгертеді: «тектілік» контекстке тақ пен ел туралы сөздерді қосады, «әйелдік» she есімдігін (ал орыс тілі сияқты тілдерде етістіктің әйел тегіндегі жалғауларын да) қосады. Осы екі өзгеріс тәуелсіз болса, векторлардың жылжулары да шамамен тәуелсіз болып шығады, ал төрт сөз параллелограмм құрайды. Аналогия төртінші төбені белгілі үш төбе бойынша салуға болады деп тұжырымдайды.
</p>

<div class="math-display" data-tex="v_{\text{king}} - v_{\text{man}} \approx v_{\text{queen}} - v_{\text{woman}} \quad \Longrightarrow \quad q = v_{\text{king}} - v_{\text{man}} + v_{\text{woman}} \approx v_{\text{queen}}"></div>

<p>
  Мұны арнайы құрылған екінші корпуста тексерейік. Он екі қысқа сөйлем, мысалы <em>he king rules country</em> және <em>she woman goes on work</em>: 48 токен, 19 сөз, терезе <code>m = 2</code>, эмбеддинг <code>N = 5</code>. Сөздер ағылшынша алынған, өйткені қазақша he мен she екеуі де «ол» болып, бір токенге бірігіп кетер еді; грамматикасы әдейі ықшамдалған. Негізгі сөздер: king (патша), queen (патшайым), man (ер адам), woman (әйел). Корпус «king» мен «man» тек «текті» көршілерімен, ал «man» мен «woman» тек есімдігімен ерекшеленетіндей құрылған. Сол модельді 200 дәуір оқытып, нәтижесін көрейік.
</p>

<div class="callout-blue">
<strong>Төмендегі сурет туралы.</strong> Бұл PCA емес. Біз тура екі ось алдық: <code>king − man</code> бағыты және <code>woman − man</code> бағытының оған ортогонал бөлігі, содан кейін бес өлшемді векторларды осы жазықтыққа проекцияладық. Осылай әділірек: PCA-ның алғашқы екі компоненті дисперсияның небәрі 33 % және 22 % бөлігін ұстайды, олардағы сурет кездейсоқ дерлік болар еді. Төрт сөзіміз таңдалған жазықтықта толық дерлік жатыр: «queen» векторының 2,465 ұзындығынан жазықтықтан тыс 0,136 қалады.
</div>

<div class="stage" id="stageAn" tabindex="0">
<div class="stage-figure">
<svg aria-label="king-man-woman-queen аналогиясының екі бағыт жазықтығындағы параллелограмы" id="an" role="img" viewbox="0 0 960 560">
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
<text class="cap" x="30" y="34">B корпусы: 12 сөйлем, 48 токен, 19 сөз, N = 5, 200 дәуір оқытылған</text>
<line class="ax" marker-end="url(#an-axm)" x1="200" x2="566" y1="420" y2="420"></line>
<line class="ax" marker-end="url(#an-axm)" x1="200" x2="200" y1="420" y2="112"></line>
<text class="cap" x="300" y="480">1-ось: «тектілік» бағыты (king − man)</text>
<text class="cap" x="216" y="112">2-ось: «әйелдік» бағыты</text>
</g>
<g data-key="four">
<circle class="pt" cx="200" cy="420" r="6"></circle>
<text class="lblm" x="200" y="448">man</text>
<circle class="pt" cx="470" cy="420" r="6"></circle>
<text class="lblm" x="470" y="448">king</text>
<circle class="pt" cx="193" cy="138" r="6"></circle>
<text class="lble" x="180" y="143">woman</text>
<circle class="pt" cx="488" cy="144" r="6"></circle>
<text class="lbl" x="508" y="170">queen</text>
</g>
<g data-key="shift1">
<line class="arb" marker-end="url(#an-arb)" x1="208" x2="462" y1="420" y2="420"></line>
<text class="capm" x="335" y="410">+ тектілік, ұзындығы 2,4578</text>
</g>
<g data-key="shift2">
<line class="arb" marker-end="url(#an-arb)" x1="201" x2="480" y1="138" y2="143"></line>
<text class="capm" x="340" y="130">сол жылжу, ұзындығы 2,6910</text>
</g>
<g data-key="qq">
<line class="ary" marker-end="url(#an-ary)" x1="200" x2="194" y1="412" y2="146"></line>
<text class="lble" x="150" y="290">+ әйелдік</text>
<line class="ary" marker-end="url(#an-ary)" x1="470" x2="464" y1="412" y2="146"></line>
<text class="lbl" x="490" y="290">+ әйелдік</text>
<circle class="ptg" cx="463" cy="138" r="6"></circle>
<text class="lbl" x="200" y="96">q = king − man + woman</text>
<line class="lead" x1="447" x2="462" y1="100" y2="128"></line>
</g>
<g data-key="near">
<circle class="circ" cx="463" cy="138" r="32"></circle>
<text class="ttl" x="620" y="90">оқытқаннан кейінгі сандар</text>
<text class="grn" x="620" y="124">cos(q, queen) = 0,9944</text>
<text class="cap" x="620" y="146">он тоғыз сөздің ішінде ең жақыны осы,</text>
<text class="cap" x="620" y="166">кіріс сөздерін алып тастамаса да</text>
<text class="lbl" x="620" y="206">cos(king − man,</text>
<text class="lbl" x="640" y="228">queen − woman) = 0,9985</text>
<text class="lbl" x="620" y="266">cos(she − he,</text>
<text class="lbl" x="640" y="288">woman − man) = 0,9927</text>
<text class="cap" x="620" y="328">q-дан «queen» сөзіне дейін: 0,272</text>
<text class="cap" x="620" y="348">вектордың өз ұзындығы 2,4649</text>
</g>
<g data-key="caveat" data-only="1">
<text class="red" x="30" y="504">N = 3 болғанда аналогия 10 іске қосудың 5-еуінде ғана шығады, N = 5 және N = 8 болғанда 10-нан 10</text>
<text class="red" x="30" y="524">корпус әдейі құрылған: ол кішкентай, жасанды және жыныс бойынша симметриялы</text>
</g>
<text class="legend" x="30" y="548">көк: сөз векторлары мен «тектілік» жылжуы · сары: «әйелдік» жылжуы · жасыл: қосу нәтижесі</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Артқа</button>
<button data-nav="next" type="button">Келесі →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="plane" data-on="plane">
<div class="step-kicker">1-қадам · координаталар жүйесі</div>
<h4>Екі осьті әдіс таппаған, оларды қолмен таңдадық</h4>
<p>Көлденеңі: «man» сөзінен «king» сөзіне қарай бағыт. Тігі: «woman» сөзіне қарай бағыттан көлденең құраушыны азайтқанда қалатыны. Координаталар басы «man» сөзінің векторымен сәйкес келеді.</p>
</div>
<div class="step-panel" data-focus="four" data-on="plane four">
<div class="step-kicker">2-қадам · төрт сөз</div>
<h4>Олар тіктөртбұрыштың бұрыштарында тұр</h4>
<p>Біз мұны талап еткен жоқпыз: оқыту тек көршілер жұбын көрді. Координаталары: (0; 0), (2,458; 0), (−0,066; 2,564) және (2,621; 2,508). «queen» сөзінің мінсіз бұрыштан ауытқуы қабырға ұзындығының оннан бірінен аз.</p>
</div>
<div class="step-panel" data-focus="shift1" data-on="plane four shift1">
<div class="step-kicker">3-қадам · бірінші жылжу</div>
<h4>Екі вектордың айырмасы «тектілік» белгісін береді</h4>
<p>«king» сөзінің «man» сөзінен айырмасы: оның қасында «plows», «field», «work» орнына «rules», «country», «throne» тұрады. Модель олардың логиттерін ажыратуға міндетті, мұны ол векторды белгілі бір жаққа жылжыту арқылы жасайды.</p>
</div>
<div class="step-panel" data-focus="shift2" data-on="plane four shift1 shift2">
<div class="step-kicker">4-қадам · басқа жұптағы сол жылжу</div>
<h4>Жылжу оның неге қосылатынына байланысты емес</h4>
<p>«woman → queen» жұбы «man → king» жұбымен бірдей дерлік вектор береді: олардың косинусы 0,9985. Ұзындықтары 9 % ерекшеленеді, бағыты ерекшеленбейді дерлік. Сондықтан фигура параллелограмм болып шығады.</p>
<div class="worked-example">
<div class="worked-label">Сандық мысал · үш параллель бағыт</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">тектілік</div>
<div class="math-display worked-trace-math" data-tex="\cos(\text{king}-\text{man},\ \text{queen}-\text{woman}) = 0{,}9985"></div>
<div class="worked-trace-note">екі жұп, бір жылжу</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name">жыныс</div>
<div class="math-display worked-trace-math" data-tex="\cos(\text{she}-\text{he},\ \text{woman}-\text{man}) = 0{,}9927"></div>
<div class="worked-trace-note">есімдіктердегі сол белгі</div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> «әйелдік» белгісі зат есімдер жұбы үшін де, есімдіктер жұбы үшін де бір бағыт болып шықты, ал оларды байланыстыратыны тек сөйлемнің бірдей орындарында кездесетіні.</p>
</div>
</div>
<div class="step-panel" data-focus="qq" data-on="plane four shift1 shift2 qq">
<div class="step-kicker">5-қадам · қосу</div>
<h4>Еркектікті азайтып, әйелдікті қосамыз</h4>
<p>«king» сөзінен «man» сөзін азайтсақ, тек тектілік қалады. «woman» сөзін қоссақ, бұл тектілік әйелдік орынға ауысады. Геометриялық түрде: «king» сөзінен «man» сөзінен «woman» сөзіне апаратын сары вектормен жүреміз.</p>
</div>
<div class="step-panel" data-focus="near" data-on="four qq near">
<div class="step-kicker">6-қадам · дәл тию</div>
<h4>Шыққан нүктеде «queen» тұр</h4>
<p>Косинус бойынша <code>q</code>-ға ең жақын сөз «queen», 0,9944, бұл кіріске алынған үш сөзді кандидаттар тізімінен шығаратын әдеттегі тәсілсіз де дұрыс. Келесі кандидат «throne» едәуір артта: 0,6201.</p>
</div>
<div class="step-panel" data-focus="caveat" data-on="four qq near caveat">
<div class="step-kicker">7-қадам · ескерту</div>
<h4>Бұл корпус аналогия шығатындай етіп құрылған</h4>
<p>Құрылымы мінсіз симметриялы он екі сөйлем зертханалық жағдай болып табылады. <code>N = 3</code> болғанда екі тәуелсіз бағытқа орын жетпейді, аналогия іске қосудың жартысында бұзылады. Нақты корпустарда да жағдай ұқсас: аналогиялар жиі сөздер мен күшті белгілерде жұмыс істейді, қалғанында бұзылады.</p>
</div>
</div>
</div>

<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
<strong>Белгілі мысал туралы.</strong> Аналогияларды тексерудің стандартты процедурасында кіріске алынған үш сөз кандидаттар тізімінен шығарылады. Бұл маңызды: шығармаса, нақты модельдерде <code>q</code>-ға ең жақын сөз көбіне «king» сөзінің өзі болады, өйткені азайту мен қосу векторды көршілеріне дейінгі қашықтықтан аз жылжытады. Біздің шағын корпус дұрыс жауап сөздерді шығармай-ақ жеңетін сирек жағдай. «king − man + woman = queen» көрсетілімін көргенде осыны есте сақтаңыз: ондағы әсердің жартысын есептеу ережелері береді.
</div>

<div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> аналогия қасиетін модельге ешкім енгізген жоқ, ол мынадан шығады: көп сөздің контексін бірдей өзгертетін белгі вектордың бірдей жылжуына айналады; арифметика осы жылжу қаншалықты тұрақты болса, соншалықты жұмыс істейді.
</div>

## 10-бөлім. GloVe: санақ пен оқыту бірге

<p>
  Санақ әдістері бүкіл матрицаға бірден қарайды, бірақ оны қатаң түрде, SVD арқылы жіктейді. word2vec икемді үйренеді, бірақ корпусты терезе-терезесімен көреді және жұптың барлығы неше рет кездескенін білмейді. GloVe (Пеннингтон, Сочер, Маннинг, 2014) екі тәсілді біріктіреді: нысананы санақтың жалпы матрицасынан алады, ал векторларды градиенттік түсумен оқытады.
</p>
<p>
  <a href="article.html?slug=word-vectors-count-based">Санақ туралы мақаладағы</a> бірге кездесу матрицасын алайық: 11 сөз, терезе ±2, 192 жұп.
</p>

<div class="stage" id="stageGlove" tabindex="0">
  <div class="stage-figure">
<svg id="glv" viewBox="0 0 960 470" role="img" aria-label="GloVe: бірге кездесу матрицасының ұяшығы, логарифм, ұяшық салмағы, жуықтау және кіші корпус туралы ескерту"><style>#glv { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="glv-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="glv-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="glv-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="glv-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="glv-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="mat"><rect x="16" y="14" width="380" height="420" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="40" font-size="11.64" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">САНАҚ МАҚАЛАСЫНДАҒЫ X МАТРИЦАСЫ, ТЕРЕЗЕ ±2</text><text x="109" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">a</text><text x="135" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">ate</text><text x="161" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">bone</text><text x="187" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">cat</text><text x="213" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">dog</text><text x="239" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">fish</text><text x="265" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">mat</text><text x="291" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">on</text><text x="317" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">sat</text><text x="343" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">sofa</text><text x="369" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">the</text><text x="90" y="99.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">a</text><rect x="96" y="82" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="122" y="82" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="148" y="82" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="174" y="82" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="200" y="82" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="226" y="82" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="252" y="82" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="278" y="82" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="82" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="82" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="356" y="82" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><text x="90" y="125.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">ate</text><rect x="96" y="108" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="125.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="122" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="174" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="252" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="108" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="125.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><text x="90" y="151.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">bone</text><rect x="96" y="134" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="122" y="134" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="134" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="90" y="177.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">cat</text><rect x="96" y="160" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="177.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="122" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="160" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="177.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><text x="90" y="203.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">dog</text><rect x="96" y="186" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="203.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="122" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="186" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="203.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><text x="90" y="229.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">fish</text><rect x="96" y="212" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="122" y="212" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="212" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="90" y="255.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">mat</text><rect x="96" y="238" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="122" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="238" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="238" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="90" y="281.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">on</text><rect x="96" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="122" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="278" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="264" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="281.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="356" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="90" y="307.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">sat</text><rect x="96" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="122" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="290" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="307.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="290" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="307.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="304" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><text x="90" y="333.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">sofa</text><rect x="96" y="316" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="122" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="316" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="316" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="90" y="359.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">the</text><rect x="96" y="342" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="122" y="342" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="148" y="342" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="174" y="342" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="200" y="342" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="226" y="342" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="252" y="342" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="278" y="342" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="342" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="342" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="356" y="342" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="277" y="159" width="27" height="27" rx="3" fill="none" stroke="#8F7406" stroke-width="2.4"/><rect x="277" y="237" width="27" height="27" rx="3" fill="none" stroke="#73B222" stroke-width="2.4"/><text x="32" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">нөл емес ұяшық: 121-ден 58</text></g><g data-key="rp"><rect x="412" y="14" width="532" height="420" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="r1" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІР ҰЯШЫҚТЫҢ НЫСАНАСЫ</text><text x="428" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">X(cat, on) = 3: cat пен on 3 рет қатар тұрды</text><text x="428" y="105" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="130" font-size="15" fill="#111111" text-anchor="start" font-weight="400">GloVe векторлардың скаляр көбейтіндісі</text><text x="428" y="155" font-size="15" fill="#111111" text-anchor="start" font-weight="400">санақ логарифмін қайталағанын қалайды:</text><foreignObject x="428" y="189" width="500" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\mathbf w_{\text{cat}}\cdot\tilde{\mathbf w}_{\text{on}} + b_{\text{cat}} + \tilde b_{\text{on}} \approx \ln X_{\text{cat},\,\text{on}}"></div></foreignObject><foreignObject x="528" y="251" width="300" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\ln 3 = 1{,}099"></div></foreignObject><text x="428" y="330" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">word2vec-тегідей сөзде екі вектор: w (сөз)</text><text x="428" y="352" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">және w̃ (контекст), бір-бірден b, b̃ ығысуы</text></g><g data-key="r2" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҰЯШЫҚ САЛМАҒЫ f(X): СИРЕК ЖҰП ЖЕҢІЛІРЕК</text><line x1="470" y1="300" x2="890" y2="300" stroke="#5E5850" stroke-width="1.2"/><line x1="470" y1="90" x2="470" y2="300" stroke="#5E5850" stroke-width="1.2"/><path d="M473.0,292.9 L476.0,288.0 L479.0,283.7 L482.0,279.8 L485.0,276.1 L488.0,272.6 L491.0,269.3 L494.0,266.1 L497.0,262.9 L500.0,259.9 L503.0,256.9 L506.0,254.0 L509.0,251.1 L512.0,248.3 L515.0,245.6 L518.0,242.9 L521.0,240.2 L524.0,237.6 L527.0,235.1 L530.0,232.5 L533.0,230.0 L536.0,227.5 L539.0,225.0 L542.0,222.6 L545.0,220.2 L548.0,217.8 L551.0,215.5 L554.0,213.1 L557.0,210.8 L560.0,208.5 L563.0,206.2 L566.0,204.0 L569.0,201.7 L572.0,199.5 L575.0,197.3 L578.0,195.1 L581.0,192.9 L584.0,190.8 L587.0,188.6 L590.0,186.5 L593.0,184.4 L596.0,182.3 L599.0,180.2 L602.0,178.1 L605.0,176.0 L608.0,173.9 L611.0,171.9 L614.0,169.9 L617.0,167.8 L620.0,165.8 L623.0,163.8 L626.0,161.8 L629.0,159.8 L632.0,157.8 L635.0,155.9 L638.0,153.9 L641.0,151.9 L644.0,150.0 L647.0,148.1 L650.0,146.1 L653.0,144.2 L656.0,142.3 L659.0,140.4 L662.0,138.5 L665.0,136.6 L668.0,134.7 L671.0,132.9 L674.0,131.0 L677.0,129.1 L680.0,127.3 L683.0,125.4 L686.0,123.6 L689.0,121.8 L692.0,119.9 L695.0,118.1 L698.0,116.3 L701.0,114.5 L704.0,112.7 L707.0,110.9 L710.0,109.1 L713.0,109.1 L716.0,109.1 L719.0,109.1 L722.0,109.1 L725.0,109.1 L728.0,109.1 L731.0,109.1 L734.0,109.1 L737.0,109.1 L740.0,109.1 L743.0,109.1 L746.0,109.1 L749.0,109.1 L752.0,109.1 L755.0,109.1 L758.0,109.1 L761.0,109.1 L764.0,109.1 L767.0,109.1 L770.0,109.1 L773.0,109.1 L776.0,109.1 L779.0,109.1 L782.0,109.1 L785.0,109.1 L788.0,109.1 L791.0,109.1 L794.0,109.1 L797.0,109.1 L800.0,109.1 L803.0,109.1 L806.0,109.1 L809.0,109.1 L812.0,109.1 L815.0,109.1 L818.0,109.1 L821.0,109.1 L824.0,109.1 L827.0,109.1 L830.0,109.1 L833.0,109.1 L836.0,109.1 L839.0,109.1 L842.0,109.1 L845.0,109.1 L848.0,109.1 L851.0,109.1 L854.0,109.1 L857.0,109.1 L860.0,109.1 L863.0,109.1 L866.0,109.1 L869.0,109.1 L872.0,109.1 L875.0,109.1 L878.0,109.1 L881.0,109.1 L884.0,109.1 L887.0,109.1 L890.0,109.1" fill="none" stroke="#3576C0" stroke-width="2.6"/><line x1="710" y1="90" x2="710" y2="300" stroke="#C30B0A" stroke-width="1.2" stroke-dasharray="4 3"/><text x="716" y="290" font-size="12" fill="#9C0908" text-anchor="start" font-weight="400">x_max = 4</text><circle cx="530.0" cy="232.5" r="5" fill="#3576C0"/><text x="530" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><text x="530" y="222.5" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0,35</text><circle cx="590.0" cy="186.5" r="5" fill="#3576C0"/><text x="590" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><text x="590" y="176.48" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0,59</text><circle cx="650.0" cy="146.1" r="5" fill="#73B222"/><text x="650" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><text x="650" y="136.14" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0,81</text><circle cx="710.0" cy="109.1" r="5" fill="#3576C0"/><text x="710" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><text x="710" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1,00</text><circle cx="770.0" cy="109.1" r="5" fill="#3576C0"/><text x="770" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">5</text><text x="770" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1,00</text><circle cx="830.0" cy="109.1" r="5" fill="#3576C0"/><text x="830" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><text x="830" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1,00</text><text x="890" y="336" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">X (жұп неше рет кездесті)</text><text x="462" y="113.09" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="428" y="380" font-size="14" fill="#111111" text-anchor="start" font-weight="400">f(X) = min(1, (X / 4)^0,75): X = 3 болса, салмақ 0,806</text><text x="428" y="402" font-size="14" fill="#111111" text-anchor="start" font-weight="400">жиі жұптар басып кетпейді: x_max-тан жоғары салмақ 1</text></g><g data-key="r3" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОҚЫТҚАННАН КЕЙІН: CAT–ON ҰЯШЫҒЫ</text><text x="428" y="82" font-size="16" fill="#111111" text-anchor="start" font-weight="400">w_cat · w̃_on = 0,270</text><text x="428" y="109" font-size="16" fill="#111111" text-anchor="start" font-weight="400">b_cat = 0,518</text><text x="428" y="136" font-size="16" fill="#111111" text-anchor="start" font-weight="400">b̃_on = 0,319</text><text x="428" y="163" font-size="16" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="190" font-size="16" fill="#111111" text-anchor="start" font-weight="400">қосынды = 1,107</text><text x="428" y="217" font-size="16" fill="#111111" text-anchor="start" font-weight="400">нысана ln 3 = 1,099</text><text x="428" y="244" font-size="16" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="271" font-size="16" fill="#111111" text-anchor="start" font-weight="400">mat–on ұяшығы: X = 3, нысана ln 3 = 1,099,</text><text x="428" y="298" font-size="16" fill="#111111" text-anchor="start" font-weight="400">модель 1,099 береді</text></g><g data-key="r4" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТҮСУ ҚАДАМДАРЫНДАҒЫ J ШЫҒЫНЫ (ЛОГАРИФМДІК ОСЬТЕР)</text><line x1="480" y1="330" x2="880" y2="330" stroke="#5E5850" stroke-width="1.2"/><line x1="480" y1="80" x2="480" y2="330" stroke="#5E5850" stroke-width="1.2"/><path d="M480.0,80.0 L599.8,155.6 L651.6,180.3 L710.6,216.0 L765.1,250.2 L825.1,296.1 L880.0,330.0" fill="none" stroke="#C30B0A" stroke-width="2.6"/><circle cx="480.0" cy="80.0" r="4" fill="#C30B0A"/><text x="486" y="72" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">76,1</text><text x="480" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><circle cx="599.8" cy="155.6" r="4" fill="#C30B0A"/><text x="605.79" y="147.61" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">3,0</text><text x="599.79" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><circle cx="651.6" cy="180.3" r="4" fill="#C30B0A"/><text x="657.56" y="172.27" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">1,1</text><text x="651.56" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><circle cx="710.6" cy="216.0" r="4" fill="#C30B0A"/><text x="716.56" y="207.96" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,229</text><text x="710.56" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><circle cx="765.1" cy="250.2" r="4" fill="#C30B0A"/><text x="771.12" y="242.16" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,053</text><text x="765.12" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">300</text><circle cx="825.1" cy="296.1" r="4" fill="#C30B0A"/><text x="831.15" y="288.13" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,007</text><text x="825.15" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">1000</text><circle cx="880.0" cy="330.0" r="4" fill="#C30B0A"/><text x="886" y="322" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0,002</text><text x="880" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">3000</text><text x="880" y="366" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">қадам (AdaGrad, жылдамдығы 0,1)</text><text x="428" y="390" font-size="14" fill="#111111" text-anchor="start" font-weight="400">J = Σ f(X) · (w·w̃ + b + b̃ − ln X)², нөл емес 58 ұяшық бойынша</text></g><g data-key="r5" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЕСКЕРТУ: КОРПУС КІШІ</text><text x="428" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">теңдеу 58 (нөл емес ұяшықтар),</text><text x="428" y="104" font-size="15" fill="#111111" text-anchor="start" font-weight="400">параметр 11·3 + 11·3 + 11 + 11 = 88</text><text x="428" y="128" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="152" font-size="15" fill="#111111" text-anchor="start" font-weight="400">кестеге көптеген вектор жиыны дәл</text><text x="428" y="176" font-size="15" fill="#111111" text-anchor="start" font-weight="400">келеді дерлік; косинустар басына тәуелді:</text><text x="428" y="200" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="224" font-size="15" fill="#111111" text-anchor="start" font-weight="400">4 түрлі бастауда cos(cat, dog): 0,79 … 0,995</text><text x="428" y="248" font-size="15" fill="#111111" text-anchor="start" font-weight="400">cos(fish, bone): −0,97 … 0,89</text><text x="428" y="272" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="296" font-size="15" fill="#111111" text-anchor="start" font-weight="400">нақты корпуста ұяшық миллиардтап саналады,</text><text x="428" y="320" font-size="15" fill="#111111" text-anchor="start" font-weight="400">векторларды деректер анықтайды</text></g><g data-key="legend"><text x="480" y="456" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">сары жиек: cat–on ұяшығы · жасыл: mat–on · көк: санақ үлкенірек · оң жақта: осы қадамда не есептеледі</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mat rp legend r1" data-focus="mat r1">
      <div class="step-kicker">1-қадам · нысана</div>
      <h4>Скаляр көбейтінді санақ логарифмін қайталауы керек</h4>
      <p>GloVe (2014) санақ туралы мақаладағы SVD алатын бірге кездесу матрицасының өзін алады, бірақ оны жіктемей, векторларды градиенттік түсумен оқытады. Нөл емес әр ұяшықтың нысанасы бір: <span class="math-inline" data-tex="\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \ln X_{ij}"></span>.</p><p>cat–on ұяшығы: жұп 3 рет кездесті, <span class="math-inline" data-tex="\ln 3 \approx 1{,}099"></span>. Логарифм мына себеппен керек: санақтардың қатынасы логарифмдердің айырмасына айналады, ал скаляр көбейтінділердің айырмасы векторлар бойынша сызықтық.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r2" data-focus="r2">
      <div class="step-kicker">2-қадам · салмақ</div>
      <h4>Ұяшық салмағы f(X)</h4>
      <p>Ұяшықтардың бәрі бірдей сенімді емес: бір рет кездескен жұп кездейсоқ болуы мүмкін. Сондықтан әр ұяшықтың қатесі <span class="math-inline" data-tex="f(X) = \min\bigl(1, (X/x_{\max})^{0{,}75}\bigr)"></span> салмағына көбейтіледі. Кіші корпусымызға <span class="math-inline" data-tex="x_{\max} = 4"></span> аламыз; нағыз GloVe-та <span class="math-inline" data-tex="x_{\max} = 100"></span>.</p><p><span class="math-inline" data-tex="X = 3"></span> үшін: <span class="math-inline" data-tex="(3/4)^{0{,}75} \approx 0{,}806"></span>. Нөл тұрған ұяшықтар шығынға мүлде кірмейді: <span class="math-inline" data-tex="\ln 0"></span> анықталмаған.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r3" data-focus="r3">
      <div class="step-kicker">3-қадам · жуықтау</div>
      <h4>Оқытқаннан кейінгі cat–on ұяшығы: нысана 1,099, шыққаны 1,107</h4>
      <p>Ұзындығы 3 векторларды AdaGrad түсуімен 3000 қадам оқытамыз. cat–on ұяшығында скаляр көбейтінді 0,270, екі ығысу 0,518 және 0,319, қосындысы 1,107 береді, ал нысана <span class="math-inline" data-tex="\ln 3 = 1{,}099"></span>.</p><p><span class="math-inline" data-tex="b_i"></span> мен <span class="math-inline" data-tex="\tilde b_j"></span> ығысулары сөздің жиілігін өзіне алады: жиі сөздің ығысуы үлкен болады, ал векторларға тек жұптың байланысын сипаттау қалады.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r4" data-focus="r4">
      <div class="step-kicker">4-қадам · шығын</div>
      <h4>Шығын 76,1-ден 0,002-ге түседі</h4>
      <p>GloVe шығыны нөл емес барлық ұяшық бойынша қателердің салмақталған квадраттарын қосады: <span class="math-inline" data-tex="J = \sum_{i,j} f(X_{ij})\,(\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j - \ln X_{ij})^2"></span>. Бұл softmax-сыз және теріс мысалсыз, матрица ұяшықтары бойынша салмақталған регрессия.</p><p>3000 қадамда шығын 76,1-ден 0,002-ге түсті. GloVe-та сөздің соңғы векторы ретінде <span class="math-inline" data-tex="\mathbf w + \tilde{\mathbf w}"></span> қосындысын алу қалыптасқан.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r5" data-focus="r5">
      <div class="step-kicker">5-қадам · ескерту</div>
      <h4>Кіші корпуста векторлар бірмәнді анықталмайды</h4>
      <p>Шығын нөлге жақын, бірақ бұл табыс емес. Теңдеу 58, ал параметр 88: кестеге векторлардың көптеген жиынын дәл келтіруге болады. Оқытуды төрт түрлі бастаудан іске қостық: cos(cat, dog) 0,79 бен 0,995 аралығында, ал cos(fish, bone) −0,97 мен 0,89 аралығында шықты.</p><p>Сондықтан GloVe векторларының сандарын мұнда талқыламаймыз: миллиардтаған сөздік корпуста ұяшық параметрден әлдеқайда көп, векторларды кездейсоқ бастау емес, деректер анықтайды. Әдістің қалай жұмыс істейтінін көрсетуге біздің кесте де жетеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> GloVe нөл емес ұяшықтар бойынша <span class="math-inline" data-tex="f(X)"></span> салмағымен <span class="math-inline" data-tex="\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \ln X_{ij}"></span> теңдігін үйретеді: бұл санақ логарифмдерінің салмақталған регрессиясы. Біздің корпуста шығын 0,0018-ге дейін түседі, бірақ 88 параметрге 58 ұяшық аз, сондықтан векторлар бастауға тәуелді.
</div>

---

## 11-бөлім. word2vec сол PMI матрицасын жіктейді

<p>
  8-бөлімде negative sampling ықтималдықтарды оңтайландырмайтынын, оның оптимумы PMI-мен байланысты екенін айттық. Мұны сандармен тексерейік. PMI есептеліп қойған санақ мақаласының корпусын алып, онда <span class="math-inline" data-tex="k = 2"></span> теріс мысалы бар skip-gram оқытамыз.
</p>

<div class="stage" id="stagePmi" tabindex="0">
  <div class="stage-figure">
<svg id="pmi" viewBox="0 0 960 480" role="img" aria-label="Теріс мысалдары бар skip-gram векторларының скаляр көбейтінділері мен PMI минус k логарифмі"><style>#pmi { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pmi-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pmi-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pmi-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pmi-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pmi-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="fr"><rect x="16" y="14" width="500" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><line x1="80" y1="410" x2="480" y2="410" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="414" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−1,5</text><text x="80" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−1,5</text><line x1="80" y1="338" x2="480" y2="338" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="342" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−1,0</text><text x="160" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−1,0</text><line x1="80" y1="266" x2="480" y2="266" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="270" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−0,5</text><text x="240" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−0,5</text><line x1="80" y1="194" x2="480" y2="194" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="198" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">0,0</text><text x="320" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,0</text><line x1="80" y1="122" x2="480" y2="122" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="126" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">0,5</text><text x="400" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,5</text><line x1="80" y1="50" x2="480" y2="50" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="54" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">1,0</text><text x="480" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">1,0</text><line x1="80" y1="410" x2="480" y2="410" stroke="#5E5850" stroke-width="1.2"/><line x1="80" y1="50" x2="80" y2="410" stroke="#5E5850" stroke-width="1.2"/><text x="280" y="448" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">PMI(w, c) − ln k  (санақтан алынған нысана)</text><text x="28" y="34" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">v_w · u_c  (оқытылған векторлар)</text></g><g data-key="diag"><line x1="80" y1="410" x2="480" y2="50" stroke="#111111" stroke-width="1.3" stroke-dasharray="5 4"/><text x="474" y="66" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">v·u = PMI − ln k</text></g><g data-key="p11" data-only="1"><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="320.0" cy="194.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="320.0" cy="194.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/></g><g data-key="p3" data-only="1"><circle cx="284.3" cy="289.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="338.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="230.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="168.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="92.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="246.6" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="246.6" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="92.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="168.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="99.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="249.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="284.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="249.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="284.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="99.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="336.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.9" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="320.0" cy="263.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.9" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="336.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="211.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="283.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="283.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="320.0" cy="263.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="211.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="289.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="338.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="230.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/></g><g data-key="m11" data-only="1"><circle cx="430.9" cy="94.2" r="9" fill="none" stroke="#8F7406" stroke-width="2.4"/><text x="442.9" y="98.2" font-size="13" fill="#111111" text-anchor="start" font-weight="700">mat–on</text><circle cx="301.2" cy="211.0" r="9" fill="none" stroke="#8F7406" stroke-width="2.4"/><text x="313.15" y="214.96" font-size="13" fill="#111111" text-anchor="start" font-weight="700">cat–the</text></g><g data-key="rp"><rect x="532" y="14" width="412" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="t1" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">САНАҚТАН АЛЫНҒАН НЫСАНА, k = 2</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">mat–on: 3 рет қатар тұрды, N(mat) = 6,</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">N(on) = 24, барлық жұп N = 192</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI = ln(3·192 / (6·24)) = ln 4 = 1,386</text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">минус ln 2 = 0,693:  нысана 0,693</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cat–the: 5 рет, N(cat) = 18, N(the) = 30</text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI = ln(5·192 / (18·30)) = 0,575</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">нысана −0,118</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="292" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">X > 0 болатын барлық жұп: 58</text></g><g data-key="t2" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҰЗЫНДЫҒЫ 11 ВЕКТОРЛАР: БӘРІ ТҮЗУДЕ</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">k = 2 теріс мысалмен skip-gram</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">оқытамыз, вектор ұзындығы 11 (сөздіктей)</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">mat–on: v·u = 0,693</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cat–the: v·u = −0,118</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">нысанадан ең үлкен ауытқу: 0,00013</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">нүктелер диагональға түсті: скаляр</text><text x="548" y="292" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">көбейтінді PMI − ln k-ға тең</text></g><g data-key="t3" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҰЗЫНДЫҒЫ 3 ВЕКТОРЛАР: БҰЛТ</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">санақтар сол, бірақ векторда 3 сан:</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">58 ұяшықты дәл қайталау мүмкін емес</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">нысанамен корреляция 0,557</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">ең үлкен ауытқу 1,144</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">бұл қысқартылған SVD сияқты қысу</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">санақ мақаласында: 11 бағыт</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">3-ке дейін қысқартылған</text></g><g data-key="t4" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІР МАТРИЦАҒА ЕКІ ЖОЛ</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">санақ: PPMI есептеп, SVD-мен жіктеу</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">word2vec: v·u-ды жұптар бойынша оқыту</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">оптимумда оқыту ln k-ға жылжытылған</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI матрицасын қайталайды</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">айырмасы: SVD теріс PMI-ді нөлге айналдырады,</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">word2vec ұяшықтарды жиілікпен салмақтайды</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">және матрицаны тұтас сақтамайды</text></g><g data-key="legend"><text x="480" y="468" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">нүкте: кемінде бір рет кездескен сөздер жұбы · жасыл: ұзындығы 11 векторлар · қызыл: ұзындығы 3 · үзік сызық: дәл теңдік</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fr diag rp legend t1" data-focus="t1">
      <div class="step-kicker">1-қадам · нысана</div>
      <h4>Оптимумда не шығуы керек</h4>
      <p>Леви мен Голдберг (2014) теріс мысалдары бар skip-gram неге жинақталатынын есептеді. <span class="math-inline" data-tex="w"></span> және <span class="math-inline" data-tex="c"></span> сөздер жұбы үшін шығын <span class="math-inline" data-tex="\mathbf v_w\cdot\mathbf u_c"></span> мәнін жұп неше рет кездессе, сонша рет жоғары, ал оның теріс мысал ретінде неше рет таңдалуы күтілсе, сонша рет төмен тартады: <span class="math-inline" data-tex="k\,N(w)\,N(c)/N"></span>. Тепе-теңдікте</p><p><div class="math-display" data-tex="\mathbf v_w\cdot\mathbf u_c = \ln\frac{X_{wc}\,N}{N(w)\,N(c)} - \ln k = \mathrm{PMI}(w,c) - \ln k."></div></p><p>Санақ мақаласының корпусында нысананы есептейік. mat–on үшін <span class="math-inline" data-tex="\mathrm{PMI} = \ln 4"></span>, санақ мақаласында бұл <span class="math-inline" data-tex="\log_2 4 = 2"></span> болған; мұнда логарифм натурал. <span class="math-inline" data-tex="\ln 2"></span> азайтсақ, нысана 0,693 шығады.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p11 m11 t2" data-focus="p11 t2">
      <div class="step-kicker">2-қадам · оқыту</div>
      <h4>Ұзындығы 11 векторлар PMI − ln k-ны қайталайды</h4>
      <p>Skip-gram-ды сол 192 жұпта <span class="math-inline" data-tex="k = 2"></span> мәнімен оқытамыз, вектор ұзындығын сөздер санына тең, 11 деп аламыз: модельге кез келген матрицаны қайталауға сан жетеді. 58 жұптың әрқайсысы диагональға түсті, ең үлкен ауытқу 0,00013.</p><p>mat–on: <span class="math-inline" data-tex="\mathbf v\cdot\mathbf u = 0{,}693"></span>, нысана 0,693. Модель ешқандай матрица құрған жоқ: ол тек жұптарды көрді.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p3 t3" data-focus="p3 t3">
      <div class="step-kicker">3-қадам · қысу</div>
      <h4>Ұзындығы 3 векторлар: корреляция 0,557</h4>
      <p>Нақты векторлар сөздіктен қысқа: жүз мың сөзге 300 сан. Санақ мақаласындағыдай 3 ұзындығын алайық. Нүктелер бұлт болып шашырады, нысанамен корреляция 0,557.</p><p>Модель PMI − ln k матрицасының ұзындығы 3 векторлармен ең жақсы жуықтауын іздейді. Қысқартылған SVD де осыны істеген, тек ұяшық салмақтары басқа.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p11 p3 t4" data-focus="t4">
      <div class="step-kicker">4-қадам · қорытынды</div>
      <h4>Санақ та, оқыту да бір нәрсені іздейді</h4>
      <p>Екі мақала бір формулада түйіседі. Санақ жолы PPMI құрып, оны SVD-мен жіктейді. word2vec матрица құрмайды, бірақ оптимумда оның скаляр көбейтінділері <span class="math-inline" data-tex="\ln k"></span>-ға жылжытылған сол PMI-ді қайталайды.</p><p>Айырмашылық егжей-тегжейде: SVD теріс PMI-ді нөлге айналдырып, барлық ұяшықты бірдей маңызды деп санайды, ал word2vec жұптарды жиілікпен салмақтайды және <span class="math-inline" data-tex="|V|\times|V|"></span> матрицасын сақтамай, ағыннан үйренеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> <span class="math-inline" data-tex="k"></span> теріс мысалы бар skip-gram-ның оптимумында <span class="math-inline" data-tex="\mathbf v_w\cdot\mathbf u_c = \mathrm{PMI}(w,c) - \ln k"></span>: ұзындығы 11 векторларда 58 жұптың бәрі осы түзуге 0,0002-ден аз ауытқумен түсті. Санақ жолы (PPMI мен SVD) және оқыту бір матрицаны қысады, тек ұяшықтарды әртүрлі салмақтайды.
</div>

---

## 12-бөлім. Сөз векторлары қалай тексеріледі

<p>
  Енді векторлардың түрі көп: санақ векторлары, word2vec, GloVe. Оларды салыстыру үшін дұрыс жауабы алдын ала белгілі тесттер керек. Әдетте есептің үш түрі алынады.
</p>

<div class="stage" id="stage-s64" tabindex="0"><div class="stage-figure"><svg aria-label="Семантикалық жақындық" class="sd" id="s64" role="img" style="max-width:501px;margin:0 auto" viewbox="8 178 464 134">
<style>#s64 { font-family: Helvetica, Arial, sans-serif; } #s64 text { fill: #111111; }</style>
<defs><marker id="s64-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="hum" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="190"><div class="svg-math svg-math-md" data-tex="S_{human}(cat, dog) = 0.8" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="mod" data-only="1" style=""><foreignobject height="60" width="440" x="20" y="240"><div class="svg-math svg-math-md" data-tex="S_{model}(cat, dog) = \dfrac{v_{cat}^Tv_{dog}}{\parallel v_{cat}\parallel\parallel v_{dog}\parallel} = 0.7" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="hum" data-on="b1 hum"><div class="step-kicker">1-қадам (барлығы 2)</div><h4>Бірінші тест</h4><div class="slide-points"><p class="ttl">Семантикалық жақындық</p></div><p>Тесттің атауы.</p><div class="slide-points"><ul><li>Адамдардан сөздер жұбының жақындығын бағалауды сұрау</li></ul></div><p>Схемада мысал: адамдар cat–dog жұбының жақындығына 0,8 қойды. Мұндай жинақтарда (WordSim-353, SimLex-999, MEN) жүздеген, мыңдаған жұп бар.</p></div>
<div class="step-panel" data-focus="mod" data-on="b1 hum mod b3 b4"><div class="step-kicker">2-қадам (барлығы 2)</div><h4>Модельдің бағасы</h4><div class="slide-points"><ul><li>Модель үйренген сәйкес сөз векторларының косинустық ұқсастығын есептеу</li></ul></div><p>Модель сол жұп үшін векторлардың косинусын береді, мұнда 0,7.</p><div class="slide-points"><ul><li>Осындай сөз жұптарының үлкен саны үшін <span class="math-inline" data-tex="S_{model}"></span> мен <span class="math-inline" data-tex="S_{human}"></span> арасындағы корреляцияны есептеп, әртүрлі модельдерді салыстыру</li></ul></div><p>Абсолют мәндерді салыстыруға болмайды (адамдар мен косинустың шкаласы әртүрлі), сондықтан корреляция есептеледі, әдетте Спирменнің рангтік корреляциясы.</p><div class="slide-points"><ul><li>1-модель 2-модельден жақсы, егер</li></ul><div class="math-display" data-tex="\begin{aligned}&amp;correlation(S_{model1}, S_{human})\\ &amp;&gt; correlation(S_{model2}, S_{human})\end{aligned}"></div></div><p>Адамдармен корреляциясы жоғары модель жақсырақ.</p></div>
</div>
</div>

<p>
  Бірінші тест модельді адамдармен салыстырады. Абсолют сандар салыстырылмайды: адамдардың баға шкаласы бөлек, косинустікі бөлек. Сондықтан Спирменнің рангтік корреляциясы есептеледі: жұптардың реті сәйкес келе ме.
</p>

<div class="stage" id="stage-s65" tabindex="0"><div class="stage-figure"><svg aria-label="Синонимдерді іздеу" class="sd" id="s65" role="img" style="max-width:501px;margin:0 auto" viewbox="8 118 464 218">
<style>#s65 { font-family: Helvetica, Arial, sans-serif; } #s65 text { fill: #111111; }</style>
<defs><marker id="s65-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="c" data-only="1" style=""><foreignobject height="110" width="440" x="20" y="130"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Термин</b>: levied</p><p><b>Кандидаттар</b>: {imposed, believed, requested, correlated}</p></div></foreignobject></g>
<g data-key="s" data-only="1" style=""><foreignobject height="44" width="440" x="20" y="280"><div class="svg-math svg-math-md" data-tex="\textbf{Synonym} := \underset{c\in C}{argmax}\; cosine(v_{term}, v_c)" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="c" data-on="b1 c"><div class="step-kicker">1-қадам (барлығы 2)</div><h4>Екінші тест</h4><div class="slide-points"><p class="ttl">Синонимдерді іздеу</p></div><p>Тесттің атауы.</p><div class="slide-points"><ul><li>Берілгені: термин және синонимге төрт кандидат</li></ul></div><p>TOEFL тестінің форматы: levied сөзі және төрт нұсқа. Дұрыс жауап: imposed.</p></div>
<div class="step-panel" data-focus="s" data-on="b1 c s b4"><div class="step-kicker">2-қадам (барлығы 2)</div><h4>Модельдің жауабы</h4><div class="slide-points"><ul><li>Терминмен косинустық ұқсастығы ең үлкен кандидатты таңдау</li></ul></div><p>Модель векторы термин векторына ең жақын кандидатты таңдайды. </p><div class="slide-points"><ul><li>Әртүрлі модельдердің дәлдігін есептеп, салыстыру</li></ul></div><p>TOEFL-дің 80 тапсырмалық жинағында кездейсоқ таңдау 25% береді.</p></div>
</div>
</div>

<div class="stage" id="stage-s66" tabindex="0"><div class="stage-figure"><svg aria-label="Аналогиялар" class="sd" id="s66" role="img" style="max-width:501px;margin:0 auto" viewbox="8 148 464 94">
<style>#s66 { font-family: Helvetica, Arial, sans-serif; } #s66 text { fill: #111111; }</style>
<defs><marker id="s66-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="a1" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="160"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p>brother : sister :: grandson : ?</p></div></foreignobject></g>
<g data-key="a2" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="196"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p>work : works :: speak : ?</p></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="a1" data-on="b1 a1"><div class="step-kicker">1-қадам (барлығы 2)</div><h4>Үшінші тест</h4><div class="slide-points"><p class="ttl">Аналогиялар</p></div><p>Тесттің атауы.</p><div class="slide-points"><ul><li>Семантикалық аналогия: <span class="math-inline" data-tex="v_{sister} - v_{brother} + v_{grandson}"></span> векторының ең жақын көршісін табу</li></ul></div><p>«brother мен sister қатынасы grandson мен ? қатынасындай». <span class="math-inline" data-tex="v_{sister} - v_{brother}"></span> айырмасында «еркек → әйел» бағыты бар; оны grandson векторына қосып, ең жақын векторды іздейміз (сұрақтағы сөздердің өзі іздеуден шығарылады). Күтілетін жауап: granddaughter.</p></div>
<div class="step-panel" data-focus="a2" data-on="b1 a1 a2"><div class="step-kicker">2-қадам (барлығы 2)</div><h4>Синтаксистік аналогия</h4><div class="slide-points"><ul><li>Синтаксистік аналогия: <span class="math-inline" data-tex="v_{works} - v_{work} + v_{speak}"></span> векторының ең жақын көршісін табу</li></ul></div><p>Грамматикаға арналған сол тәсіл: work/works жұбынан алынған «етістік → жекеше үшінші жақ» бағытын speak векторына қосса, speaks шығуы керек. Мұндай сұрақтар Миколовтың тест жинағында жиналған (шамамен 19,5 мың аналогия).</p></div>
</div>
</div>

<p>
  Үшінші тестті 9-бөлімде king пен queen корпусында жасап көрдік. Терезені, салмақтарды және жылжуларды бірдей баптаса, үлкен корпустарда санақ векторлары мен оқытылатын векторлар шамалас: Леви, Голдберг және Даган (2015) айырманың көбін әдістің өзі емес, баптау беретінін көрсетті.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> сөз векторлары жауабы белгілі үш тестпен тексеріледі: косинустың адамдар бағасымен корреляциясы (WordSim-353, SimLex-999), төрт нұсқадан синоним таңдау (TOEFL, кездейсоқ таңдау 25 % береді) және <span class="math-inline" data-tex="\mathbf x_b - \mathbf x_a + \mathbf x_c"></span> түріндегі аналогиялар.
</div>

---

## 13-бөлім. Сөзден мәтінге: контекстік векторлар

<p>
  Сөз векторы матрицаның бір жолы болып тұрады және қалған векторлардың бәрімен скаляр көбейтінді арқылы кездеседі; келесі қадамда оның қайда жылжитыны нағыз көршілер қандай ықтималдық алғанына байланысты. Шындыққа ұқсастық, negative sampling және параллелограмдар осы бір операцияның үстіне құрылған. Сондықтан word2vec-тің қатаң шегі бар: бір сөзге бір вектор, демек, семсер туралы сөйлеміміздегі «swing» пен джаз күйтабағындағы «swing» бір жолды бөліседі. Бұл шектеуді тек контекстік модельдер алып тастады, олар сөз векторын әр сөйлем үшін қайта есептейді.
</p>

<p>
  Мұның заманауи модельде қалай көрінетініне қарайық. Qwen3-Embedding-0.6B моделін аламыз: ұзындығы 1024 векторлар беретін 28 қабатты трансформер. Кейінірек ол мағына бойынша іздеуге керек болады, ал әзірге екі мағынасы бар бір сөзді бақылайық. Бұл орысша «салон» сөзі: ұшақ салоны және сұлулық салоны. Сөйлемдер орысша қалдырылды, өйткені косинустар дәл осы мәтіндерде есептелген.
</p>

<div class="stage" id="stageCtx" tabindex="0">
  <div class="stage-figure">
<svg id="ctx" viewBox="0 0 960 480" role="img" aria-label="Үш сөйлемдегі «салон» сөзінің векторы модель қабаттары бойынша: басында бірдей, соңында контекстке тәуелді"><style>#ctx { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ctx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ctx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ctx-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ctx-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ctx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="left"><rect x="16" y="14" width="420" height="400" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">«САЛОН» СӨЗІ БАР ҮШ СӨЙЛЕМ</text><text x="32" y="64" font-size="14" fill="#73B222" text-anchor="start" font-weight="700">A</text><text x="56" y="64" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Сумку до 7 кг берут с собой в салон</text><text x="56" y="81" font-size="12.5" fill="#8A8A95" text-anchor="start">7 кг-ға дейінгі сөмкені салонға алып кіреді</text><text x="32" y="110" font-size="14" fill="#73B222" text-anchor="start" font-weight="700">B</text><text x="56" y="110" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Пассажиры прошли по трапу в салон</text><text x="56" y="127" font-size="12.5" fill="#8A8A95" text-anchor="start">жолаушылар трап арқылы салонға өтті</text><text x="32" y="156" font-size="14" fill="#C30B0A" text-anchor="start" font-weight="700">C</text><text x="56" y="156" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Маникюр сделали в новом салоне</text><text x="56" y="173" font-size="12.5" fill="#8A8A95" text-anchor="start">маникюрді жаңа салонда жасады</text></g><g data-key="tok" data-only="1"><text x="32" y="222" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ҮШІН СӨЗ: ҮШ ТОКЕН</text><rect x="32" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="49.15" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·с</text><rect x="74.3" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="91.45" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">ал</text><rect x="116.6" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="133.75" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">он</text><text x="32" y="296" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">соңғы «он» токенінің векторын аламыз:</text><text x="32" y="318" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">ол сөзді түгел және сол жағын біледі</text><text x="32" y="340" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="32" y="362" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">0-қабат: токен векторларының кестесі,</text><text x="32" y="384" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">кез келген сөйлемде бірдей жол</text></g><g data-key="caus" data-only="1"><text x="32" y="222" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">СӨЙЛЕМДЕР БІРДЕЙ БАСТАЛАДЫ</text><text x="32" y="254" font-size="14" fill="#111111" text-anchor="start" font-weight="400">В салон самолёта нельзя брать ножи</text><text x="32" y="280" font-size="14" fill="#111111" text-anchor="start" font-weight="400">В салоне красоты сделали стрижку</text><rect x="30" y="238" width="106" height="50" rx="6" fill="none" stroke="#8F7406" stroke-width="2.2"/><text x="32" y="318" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">«салон» векторларының cos = 1,000</text><text x="32" y="340" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Qwen моделі солдан оңға оқиды:</text><text x="32" y="362" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">«салон» сөзінде ол әлі көрмеген:</text><text x="32" y="384" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">«самолёта» және «красоты»</text></g><g data-key="plot"><rect x="452" y="14" width="492" height="400" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="468" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ӘР ҚАБАТТАН КЕЙІНГІ «САЛОН» ВЕКТОРЛАРЫНЫҢ COS МӘНІ</text><line x1="500" y1="360" x2="920" y2="360" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="364" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,4</text><line x1="500" y1="260" x2="920" y2="260" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="264" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,6</text><line x1="500" y1="160" x2="920" y2="160" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="164" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,8</text><line x1="500" y1="60" x2="920" y2="60" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="64" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="500" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><text x="605" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">7</text><text x="710" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">14</text><text x="815" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">21</text><text x="920" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">28</text><line x1="500" y1="60" x2="500" y2="360" stroke="#5E5850" stroke-width="1.2"/><line x1="500" y1="360" x2="920" y2="360" stroke="#5E5850" stroke-width="1.2"/><text x="710" y="398" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">қабат нөмірі (0: кіріс, 28: модель шығысы)</text></g><g data-key="p0"><circle cx="500.0" cy="60.0" r="6" fill="#111111"/><text x="512" y="54" font-size="12.5" fill="#111111" text-anchor="start" font-weight="700">0-қабат: барлық жұпта cos = 1</text></g><g data-key="ps"><path d="M500.0,60.0 L515.0,60.8 L530.0,61.1 L545.0,62.1 L560.0,63.7 L575.0,65.4 L590.0,66.7 L605.0,70.9 L620.0,74.6 L635.0,77.3 L650.0,77.0 L665.0,82.5 L680.0,79.6 L695.0,81.2 L710.0,86.2 L725.0,86.8 L740.0,89.6 L755.0,91.3 L770.0,87.9 L785.0,84.9 L800.0,84.8 L815.0,84.1 L830.0,81.6 L845.0,83.9 L860.0,84.0 L875.0,82.5 L890.0,82.9 L905.0,79.7 L920.0,107.3" fill="none" stroke="#73B222" stroke-width="2.6"/><text x="916" y="95.28" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">A мен B: 0,905</text></g><g data-key="pd"><path d="M500.0,60.0 L515.0,61.6 L530.0,62.7 L545.0,65.3 L560.0,69.8 L575.0,73.9 L590.0,76.9 L605.0,101.8 L620.0,137.6 L635.0,164.1 L650.0,193.1 L665.0,205.0 L680.0,187.2 L695.0,189.8 L710.0,194.6 L725.0,198.8 L740.0,198.9 L755.0,191.5 L770.0,200.9 L785.0,217.5 L800.0,198.3 L815.0,213.3 L830.0,208.0 L845.0,217.5 L860.0,235.7 L875.0,209.4 L890.0,215.4 L905.0,174.1 L920.0,346.7" fill="none" stroke="#C30B0A" stroke-width="2.6"/><text x="916" y="350.73" font-size="13" fill="#9C0908" text-anchor="end" font-weight="700">A мен C: 0,427</text><text x="626" y="159.55" font-size="12.5" fill="#9C0908" text-anchor="start" font-weight="400">7–8-қабаттан бастап алшақтайды</text></g><g data-key="legend"><text x="480" y="462" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">жасыл: ұшақ салоны · қызыл: сұлулық салоны · сызықтар: екі сөйлемдегі бір сөз векторларының косинусы</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="left plot legend tok p0" data-focus="tok p0">
      <div class="step-kicker">1-қадам · 0-қабат</div>
      <h4>Бір сөз: кестеден бір вектор</h4>
      <p>word2vec-те сөзге барлық жағдайда бір вектор беріледі. Бірақ «берут с собой в салон» (ұшақ салонына алып кіреді) және «маникюр сделали в салоне» (маникюрді салонда жасады) тіркестерінде «салон» сөзінің мағынасы әртүрлі. Qwen3-Embedding мұнымен не істейтінін көрейік. Модель сөзді токендерге бөледі, «салон» үшеуге бөлінеді: «с», «ал», «он».</p><p>Кірісте, 0-қабатта, әр токен өз жолын токен векторларының кестесінен алады. Кез келген сөйлемде жол бірдей, сондықтан үш сөйлемдегі «салон» векторларының косинусы 1-ге тең.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok p0 ps" data-focus="ps">
      <div class="step-kicker">2-қадам · қабаттар</div>
      <h4>Қабаттар контексті қосады</h4>
      <p>Әрі қарай вектор трансформердің 28 қабатынан өтеді. Әр қабатта зейін токен векторына сол жақтағы токендерден ақпарат қосады, <a href="article.html?slug=self-attention">self-attention туралы мақаладағыдай</a>. Шығысқа жеткенде вектор жай токенді емес, осы сөйлемдегі токенді сипаттайды.</p><p>A («7 кг-ға дейінгі сөмкені салонға алып кіреді») және B («жолаушылар трап арқылы салонға өтті») сөйлемдері ұшақ салоны туралы. Олардың «салон» векторларының косинусы төмендемейді дерлік: 14-қабатта 0,948, шығыста 0,905.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok p0 ps pd" data-focus="pd">
      <div class="step-kicker">3-қадам · мағына</div>
      <h4>Мағына әртүрлі: векторлар алшақтайды</h4>
      <p>C сөйлемі («маникюрді жаңа салонда жасады») сұлулық салоны туралы. 7-қабатқа дейін оның «салон» векторы A сөйлеміндегімен бірдей дерлік (0,966), содан кейін алшақтайды: 10-қабатта 0,734, шығыста 0,427. B мен C жұбы шығыста: 0,474.</p><p>Сөз біреу, векторлары әртүрлі. Мұндай векторлар контекстік деп аталады: олар сөйлемге тәуелді.</p>
    </div>
    <div class="step-panel" data-on="left plot legend caus p0 ps pd" data-focus="caus">
      <div class="step-kicker">4-қадам · солдан оңға</div>
      <h4>Qwen тек сол жақтағыны көреді</h4>
      <p>Тағы екі сөйлем: «В салон самолёта нельзя брать ножи» (ұшақ салонына пышақ алуға болмайды) және «В салоне красоты сделали стрижку» (сұлулық салонында шаш қиды). Олардағы «салон» векторларының косинусы 1,000: векторлар бірдей.</p><p>Qwen3 GPT сияқты құрылған: әр токен тек сол жақтағы токендерді көреді, ал «самолёта» (ұшақтың) мен «красоты» (сұлулық) «салон» сөзінің оң жағында тұр. BERT сияқты модельдер сөйлемді екі бағытта көреді, оларда мұндай сәйкестік болмайды. Qwen үшін бұдан мынау шығады: бүкіл сөйлемді тек соңғы токен көреді. Бұл 14-бөлімде керек болады.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok ps pd" data-focus="ps pd">
      <div class="step-kicker">5-қадам · қорытынды</div>
      <h4>Модель шығысы: әр токенге бір вектор</h4>
      <p>Модельдің шығысында бір вектор емес, әр токенге 1 024 саннан тұратын бір вектор болады. №7 абзацты, «Животное до 8 кг летит в салоне в переноске.» (8 кг-ға дейінгі жануар салонда тасымал қорабында ұшады), модель 23 токенге бөледі, демек, шығыста 23 × 1 024 матрицасы тұр.</p><p>Іздеуге бүкіл мәтінге бір вектор керек. Оны матрицадан қалай алуға болатынын әрі қарай қараймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> трансформер әр токенге бір вектор береді, ал вектор сөйлемге тәуелді. Ұшақ пен маникюр туралы сөйлемдердегі «салон» векторы кірісте бірдей (cos 1), ал 28-қабаттың шығысында cos 0,427. Qwen солдан оңға оқиды: бүкіл мәтінді тек соңғы токен көреді.
</div>

---

## 14-бөлім. Мәтінге бір вектор: пулинг

<p>
  Іздеуге тұтас мәтінге бір вектор керек, ал модель әр токенге бір жолдан матрица береді. Саяхатшы анықтамалығында тексереміз: қол жүгі, багаж, билет қайтару, Астанадағы ауа райы туралы 12 қысқа абзац және оларға адамдар сұрайтындай етіп жазылған 27 сұрақ. Әр сұрақтың дұрыс абзацы белгілі. Анықтамалық пен сұрақтар орысша жазылған; мұнда олар аудармада берілген, ал барлық сан орысша түпнұсқа бойынша есептелген.
</p>

<div class="stage" id="stagePool" tabindex="0">
  <div class="stage-figure">
<svg id="pol" viewBox="0 0 960 470" role="img" aria-label="Пулинг: токен векторларының матрицасынан орташа, бірінші токен және соңғы токен"><style>#pol { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pol-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pol-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pol-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pol-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pol-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="mat"><rect x="16" y="14" width="420" height="230" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ШЫҒЫСЫ: 4 ТОКЕН × 3 САН</text><text x="188" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1-сан</text><text x="264" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2-сан</text><text x="340" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3-сан</text><text x="138" y="94" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Қол</text><rect x="152" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,2</text><rect x="228" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,9</text><rect x="304" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−0,1</text><text x="138" y="132" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·жүгі</text><rect x="152" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,6</text><rect x="228" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,3</text><rect x="304" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,4</text><text x="138" y="170" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">:</text><rect x="152" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,1</text><rect x="228" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−0,2</text><rect x="304" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,8</text><text x="138" y="208" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">соңы</text><rect x="152" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="228" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,4</text><rect x="304" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,6</text></g><g data-key="hlf" data-only="1"><rect x="150" y="70" width="228" height="38" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="hll" data-only="1"><rect x="150" y="184" width="228" height="38" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="hlm" data-only="1"><rect x="150" y="70" width="228" height="152" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="mask"><rect x="16" y="256" width="420" height="160" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="280" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТОКЕН КІМДІ КӨРЕДІ (СОЛДАН ОҢҒА ОҚИДЫ)</text><text x="140" y="296" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Қол</text><rect x="152" y="280" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="212" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="242" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="324" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·жүгі</text><rect x="152" y="308" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="308" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="308" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="242" y="308" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="352" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">:</text><rect x="152" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="242" y="336" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="380" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">соңы</text><rect x="152" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="242" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><text x="290" y="300" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">жол: токен</text><text x="290" y="320" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">жасыл: ол кімді көреді</text><text x="290" y="340" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400"></text><text x="290" y="360" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">біріншісі өзін көреді,</text><text x="290" y="380" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">соңғысы бәрін көреді</text></g><g data-key="mrow0" data-only="1"><rect x="150" y="278" width="124" height="28" rx="4" fill="none" stroke="#C30B0A" stroke-width="2.4"/></g><g data-key="mrow3" data-only="1"><rect x="150" y="362" width="124" height="28" rx="4" fill="none" stroke="#73B222" stroke-width="2.6"/></g><g data-key="rp"><rect x="452" y="14" width="492" height="402" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="v0" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МӘТІНГЕ БІР ВЕКТОР КЕРЕК</text><text x="472" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">T × d матрицасынан ұзындығы d вектор жасау</text><text x="472" y="106" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="132" font-size="15" fill="#111111" text-anchor="start" font-weight="400">үш тәсіл:</text><text x="472" y="158" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· барлық токеннің орташасы (mean)</text><text x="472" y="184" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· бірінші токеннің векторы (CLS)</text><text x="472" y="210" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· соңғы токеннің векторы (last token)</text><text x="472" y="236" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="262" font-size="15" fill="#111111" text-anchor="start" font-weight="400">мұнда T = 4, d = 3; Qwen3-Embedding-де</text><text x="472" y="288" font-size="15" fill="#111111" text-anchor="start" font-weight="400">T мәтінге байланысты, d = 1 024</text></g><g data-key="vm" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">MEAN: БАҒАНДАР БОЙЫНША ОРТАША</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">орташа</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,35</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,35</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,425</text><text x="472" y="150" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">әр баған: қосынды 4-ке бөлінген</text><text x="472" y="174" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="198" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">барлық токеннің үлесі бірдей,</text><text x="472" y="222" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">қызметтік токендердікі де</text></g><g data-key="vf" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІРІНШІ ТОКЕН (CLS)</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">бірінші</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,2</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,9</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">-0,1</text><text x="472" y="150" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">BERT-те бірінші [CLS] токені бәрін көреді</text><text x="472" y="174" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">және мәтінді сипаттауға оқытылған</text><text x="472" y="198" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="222" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Qwen-де бірінші токен тек өзін көреді:</text><text x="472" y="246" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">басы бірдей мәтіндер</text><text x="472" y="270" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">бірдей вектор алады</text></g><g data-key="vl" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">СОҢҒЫ ТОКЕН</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">соңғы</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,5</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,4</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,6</text><text x="472" y="150" font-size="14" fill="#111111" text-anchor="start" font-weight="700">ұзындығы 1</text><rect x="640" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="682" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,57</text><rect x="730" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="772" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,456</text><rect x="820" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="862" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0,684</text><text x="472" y="210" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">вектор ұзындығы: 0,877</text><text x="472" y="234" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">әр санды ұзындыққа бөлеміз</text><text x="472" y="258" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="282" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">«соңы» токенін токенизатор қосады;</text><text x="472" y="306" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">ол бүкіл мәтінді көреді: осылай алады</text><text x="472" y="330" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Qwen3-Embedding</text></g><g data-key="vr" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">27 СҰРАҚПЕН ІЗДЕУ: ДҰРЫС АБЗАЦ БІРІНШІ</text><text x="560" y="106" font-size="15" fill="#111111" text-anchor="end" font-weight="700">соңғы</text><rect x="576" y="80" width="244.44" height="38" rx="5" fill="#73B222" stroke="#73B222" stroke-width="1"/><text x="828.44" y="106" font-size="15" fill="#111111" text-anchor="start" font-weight="700">27-ден 22</text><text x="560" y="170" font-size="15" fill="#111111" text-anchor="end" font-weight="700">орташа</text><rect x="576" y="144" width="122.22" height="38" rx="5" fill="#3576C0" stroke="#3576C0" stroke-width="1"/><text x="706.22" y="170" font-size="15" fill="#111111" text-anchor="start" font-weight="700">27-ден 11</text><text x="560" y="234" font-size="15" fill="#111111" text-anchor="end" font-weight="700">бірінші</text><rect x="576" y="208" width="33.33" height="38" rx="5" fill="#C30B0A" stroke="#C30B0A" stroke-width="1"/><text x="617.33" y="234" font-size="15" fill="#111111" text-anchor="start" font-weight="700">27-ден 3</text><text x="472" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400">модель сол, матрицаны векторға</text><text x="472" y="323" font-size="14" fill="#111111" text-anchor="start" font-weight="400">жинау тәсілі ғана өзгереді</text><text x="472" y="346" font-size="14" fill="#111111" text-anchor="start" font-weight="400">барлық сұрақтың бірінші токені «In»:</text><text x="472" y="369" font-size="14" fill="#111111" text-anchor="start" font-weight="400">кез келген екі сұрақтың cos = 1,000</text></g><g data-key="legend"><text x="480" y="452" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">матрица сандары шартты (1024 орнына 3) · оң жақтағы іздеу нәтижесі нақты: Qwen3-Embedding-0.6B, 27 сұрақ</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mat mask rp legend v0" data-focus="mat">
      <div class="step-kicker">1-қадам · есеп</div>
      <h4>Матрицадан бір вектор жасау</h4>
      <p>Модель әр токенге бір вектор қайтарды. Іздеуге мәтінге бір вектор керек: оны сұрақ векторымен салыстырады. Матрицаны векторға жинайтын операция пулинг (pooling) деп аталады.</p><p>Үш тәсілді шағын матрицада қарайық: 4 токен, векторда 3 саннан. Сандар шартты; әр тәсілдің нақты нәтижесі соңғы қадамда.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vm hlm" data-focus="vm hlm">
      <div class="step-kicker">2-қадам · орташа</div>
      <h4>Mean pooling: токендер бойынша орташа</h4>
      <p>Ең қарапайым тәсіл: барлық токеннің векторларын қосып, олардың санына бөлу. Бірінші сан: <span class="math-inline" data-tex="(0{,}2 + 0{,}6 + 0{,}1 + 0{,}5)/4 = 0{,}35"></span>. Екіншісі мен үшіншісі де солай: 0,35 және 0,425.</p><p>Барлық токен бірдей салмақпен кіреді. Mean pooling-ті сонымен оқытылған модельдер қолданады, мысалы, BERT негізінде құрылған көптеген sentence-transformers модельдері.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vf hlf mrow0" data-focus="vf hlf mrow0">
      <div class="step-kicker">3-қадам · бірінші</div>
      <h4>Бірінші токен: BERT-те жұмыс істейді, Qwen-де жоқ</h4>
      <p>BERT-те бірінші токен қызметтік, [CLS]. BERT мәтінді екі бағытта көреді, [CLS] оқыту кезінде бүкіл мәтінді сипаттауды үйренеді. Мәтін векторы ретінде соның векторы алынады.</p><p>Qwen-де бірінші токен тек өзін көреді: сол жақта төменде масканың бірінші жолы. Оның векторы мәтіннің бірінші токеніне ғана тәуелді.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vl hll mrow3" data-focus="vl hll mrow3">
      <div class="step-kicker">4-қадам · соңғы</div>
      <h4>Соңғы токен бүкіл мәтінді көреді</h4>
      <p>Qwen3-Embedding токенизаторы мәтіннің соңына қызметтік «&lt;|endoftext|&gt;» токенін қосады. Ол соңғы болып тұр және сол жақтағы барлық токенді көреді: масканың төменгі жолы. Мәтін векторы дегеніміз соның векторы: модель солай оқытылған, баптауларында <code>pooling_mode_lasttoken: true</code> тұр.</p><p>Содан кейін вектор ұзындығына бөлінеді: <span class="math-inline" data-tex="\sqrt{0{,}5^2 + 0{,}4^2 + 0{,}6^2} = 0{,}877"></span>. Барлық вектордың ұзындығы 1, косинус жай скаляр көбейтіндіге тең.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vr" data-focus="vr">
      <div class="step-kicker">5-қадам · тексеру</div>
      <h4>Соңғы токен: 27-ден 22, бірінші токен: 3</h4>
      <p>Нағыз Qwen3-Embedding пен анықтамалыққа қойылған 27 сұрақты алайық. Соңғы токен 22 сұрақта, орташа 11 сұрақта, бірінші токен 3 сұрақта дұрыс абзацты тапты.</p><p>Бірінші токеннің нәтижесі түсінікті: әр сұрақ «Instruct: …» нұсқаулығынан басталады, бәрінің бірінші токені «In», сондықтан барлық сұрақтың векторлары бірдей шықты (косинус 1,000). Қорытынды: модель қай пулингпен оқытылса, соны алу керек.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="worked-example">
<div class="worked-label">4 × 3 матрицасындағы пулинг</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">1-сан</div><div class="math-display worked-trace-math" data-tex="\dfrac{0{,}2 + 0{,}6 + 0{,}1 + 0{,}5}{4} = 0{,}35"></div><div class="worked-trace-note">баған орташасы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">2-сан</div><div class="math-display worked-trace-math" data-tex="\dfrac{0{,}9 + 0{,}3 + -0{,}2 + 0{,}4}{4} = 0{,}35"></div><div class="worked-trace-note">баған орташасы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">3-сан</div><div class="math-display worked-trace-math" data-tex="\dfrac{-0{,}1 + 0{,}4 + 0{,}8 + 0{,}6}{4} = 0{,}425"></div><div class="worked-trace-note">баған орташасы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">ұзындық</div><div class="math-display worked-trace-math" data-tex="|\mathbf h_4| = \sqrt{0{,}5^2 + 0{,}4^2 + 0{,}6^2} = \sqrt{0{,}77} = 0{,}877"></div><div class="worked-trace-note">соңғы токен</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">норма</div><div class="math-display worked-trace-math" data-tex="\dfrac{\mathbf h_4}{|\mathbf h_4|} = (0{,}57,\ 0{,}456,\ 0{,}684)"></div><div class="worked-trace-note">ұзындық 1 болды</div></div>
</div>
<p class="worked-reading">Нормалаудан кейін екі вектордың косинусы олардың скаляр көбейтіндісіне тең: 1-ге тең ұзындықтарға бөлудің керегі жоқ. Сондықтан вектор базалары көбіне жай скаляр көбейтіндіні есептейді.</p>
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> пулинг токен векторларының матрицасын бір векторға жинайды: орташа, бірінші токен немесе соңғы токен. Модель қайсысымен оқытылса, соны алу керек. Qwen3-Embedding соңғы токенмен және 1 ұзындығына нормалаумен оқытылған: осылай ол 27 сұрақтың 22-сіне, орташамен 11-іне, бірінші токенмен 3-еуіне жауап табады.
</div>

---

## 15-бөлім. Тілдік модель және эмбеддинг моделі

<p>
  Трансформер жақсы токен векторларын берсе, кез келген тілдік модель жарай ма? Qwen3-0.6B моделінде тексерейік: оның архитектурасы да, көлемі де Qwen3-Embedding-0.6B моделінікіндей. Эмбеддерді оқыту 8-бөлімдегі negative sampling сияқты құрылған, тек жұп ретінде сұрақ пен оған сай мәтін алынады.
</p>

<div class="stage" id="stageLm" tabindex="0">
  <div class="stage-figure">
<svg id="lme" viewBox="0 0 960 500" role="img" aria-label="Көлемі бірдей тілдік модель мен эмбеддинг моделі: косинустар, ықтималдықтар және контрастты шығын"><style>#lme { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lme-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lme-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lme-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="lme-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="lme-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frL"><rect x="16" y="14" width="456" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3-0.6B: ТІЛДІК МОДЕЛЬ</text></g><g data-key="spL" data-only="1"><text x="36" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">28 қабат, вектор 1024 сан</text><text x="36" y="101" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">0,6 млрд параметр</text><text x="36" y="126" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="36" y="151" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">келесі токенді табуға оқытылған</text><text x="36" y="176" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">вектор: соңғы токен</text><text x="36" y="201" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="36" y="226" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">архитектурасы оң жақтағыдай</text></g><g data-key="hmL" data-only="1"><text x="196" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№7</text><text x="296" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№8</text><text x="396" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№9</text><text x="136" y="102" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">мысық</text><rect x="148" y="76" width="96" height="40" rx="5" fill="#94B6DE" stroke="#73B222" stroke-width="2.2"/><text x="196" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0,977</text><rect x="248" y="76" width="96" height="40" rx="5" fill="#CCDCEF" stroke="#FFFFFF" stroke-width="1"/><text x="296" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,963</text><rect x="348" y="76" width="96" height="40" rx="5" fill="#B4CCE8" stroke="#FFFFFF" stroke-width="1"/><text x="396" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,969</text><text x="136" y="146" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">ауа райы</text><rect x="148" y="120" width="96" height="40" rx="5" fill="#8AB0DB" stroke="#FFFFFF" stroke-width="1"/><text x="196" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0,979</text><rect x="248" y="120" width="96" height="40" rx="5" fill="#B2CBE7" stroke="#73B222" stroke-width="2.2"/><text x="296" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0,969</text><rect x="348" y="120" width="96" height="40" rx="5" fill="#A3C1E2" stroke="#FFFFFF" stroke-width="1"/><text x="396" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,973</text><text x="136" y="190" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">әуежай</text><rect x="148" y="164" width="96" height="40" rx="5" fill="#8FB3DC" stroke="#FFFFFF" stroke-width="1"/><text x="196" y="190" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0,978</text><rect x="248" y="164" width="96" height="40" rx="5" fill="#CCDCEF" stroke="#FFFFFF" stroke-width="1"/><text x="296" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,963</text><rect x="348" y="164" width="96" height="40" rx="5" fill="#AFC9E6" stroke="#73B222" stroke-width="2.2"/><text x="396" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0,970</text><text x="36" y="232" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">cos(сұрақ, абзац); диагональ: дұрыс жұп</text></g><g data-key="pL"><text x="36" y="266" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">τ = 0,05: ЖОЛ SOFTMAX-Ы, ШЫҒЫН</text><text x="136" y="296" font-size="13" fill="#111111" text-anchor="end" font-weight="700">мысық</text><text x="196" y="296" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,383</text><text x="276" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,290</text><text x="356" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,326</text><text x="436" y="296" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,959</text><text x="136" y="322" font-size="13" fill="#111111" text-anchor="end" font-weight="700">ауа райы</text><text x="196" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,369</text><text x="276" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,304</text><text x="356" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,327</text><text x="436" y="322" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">1,191</text><text x="136" y="348" font-size="13" fill="#111111" text-anchor="end" font-weight="700">әуежай</text><text x="196" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,386</text><text x="276" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,286</text><text x="356" y="348" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,329</text><text x="436" y="348" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">1,112</text><text x="436" y="270" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">шығын</text><text x="36" y="386" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">орташа шығын L = 1,088</text></g><g data-key="sumL"><text x="36" y="424" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">27 сұрақ: 4 дұрыс, барлық cos 0,932–0,981</text></g><g data-key="frR"><rect x="488" y="14" width="456" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="504" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3-EMBEDDING-0.6B: ЭМБЕДДЕР</text></g><g data-key="spR" data-only="1"><text x="508" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">28 қабат, вектор 1024 сан</text><text x="508" y="101" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">0,6 млрд параметр</text><text x="508" y="126" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="508" y="151" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">сұрақ пен оған сай жауапты</text><text x="508" y="176" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">жақындатуға қосымша оқытылған</text><text x="508" y="201" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="508" y="226" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">вектор: соңғы токен</text></g><g data-key="hmR" data-only="1"><text x="668" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№7</text><text x="768" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№8</text><text x="868" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№9</text><text x="608" y="102" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">мысық</text><rect x="620" y="76" width="96" height="40" rx="5" fill="#90B4DC" stroke="#73B222" stroke-width="2.2"/><text x="668" y="102" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0,440</text><rect x="720" y="76" width="96" height="40" rx="5" fill="#CFDEF0" stroke="#FFFFFF" stroke-width="1"/><text x="768" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,191</text><rect x="820" y="76" width="96" height="40" rx="5" fill="#B3CCE7" stroke="#FFFFFF" stroke-width="1"/><text x="868" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,299</text><text x="608" y="146" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">ауа райы</text><rect x="620" y="120" width="96" height="40" rx="5" fill="#D9E5F3" stroke="#FFFFFF" stroke-width="1"/><text x="668" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,152</text><rect x="720" y="120" width="96" height="40" rx="5" fill="#3878C1" stroke="#73B222" stroke-width="2.2"/><text x="768" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0,787</text><rect x="820" y="120" width="96" height="40" rx="5" fill="#85ADD9" stroke="#FFFFFF" stroke-width="1"/><text x="868" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0,482</text><text x="608" y="190" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">әуежай</text><rect x="620" y="164" width="96" height="40" rx="5" fill="#B5CDE8" stroke="#FFFFFF" stroke-width="1"/><text x="668" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,291</text><rect x="720" y="164" width="96" height="40" rx="5" fill="#C1D5EC" stroke="#FFFFFF" stroke-width="1"/><text x="768" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,246</text><rect x="820" y="164" width="96" height="40" rx="5" fill="#719FD3" stroke="#73B222" stroke-width="2.2"/><text x="868" y="190" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0,563</text><text x="508" y="232" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">cos(сұрақ, абзац); диагональ: дұрыс жұп</text></g><g data-key="pR"><text x="508" y="266" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">τ = 0,05: ЖОЛ SOFTMAX-Ы, ШЫҒЫН</text><text x="608" y="296" font-size="13" fill="#111111" text-anchor="end" font-weight="700">мысық</text><text x="668" y="296" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,938</text><text x="748" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,006</text><text x="828" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,056</text><text x="908" y="296" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,064</text><text x="608" y="322" font-size="13" fill="#111111" text-anchor="end" font-weight="700">ауа райы</text><text x="668" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,000</text><text x="748" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,998</text><text x="828" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,002</text><text x="908" y="322" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,002</text><text x="608" y="348" font-size="13" fill="#111111" text-anchor="end" font-weight="700">әуежай</text><text x="668" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,004</text><text x="748" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0,002</text><text x="828" y="348" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0,994</text><text x="908" y="348" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0,006</text><text x="908" y="270" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">шығын</text><text x="508" y="386" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">орташа шығын L = 0,024</text></g><g data-key="sumR"><text x="508" y="424" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">27 сұрақ: 22 дұрыс, cos 0,083–0,787</text></g><g data-key="legend"><text x="480" y="482" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">жолдар: мысық, ауа райы, әуежай туралы сұрақтар · бағандар: олардың дұрыс абзацтары · көк: косинус үлкенірек (әр модельдің шкаласы бөлек)</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frL frR legend spL spR" data-focus="frL frR">
      <div class="step-kicker">1-қадам · екі модель</div>
      <h4>Желілері бірдей, оқытуы әртүрлі</h4>
      <p>Сол жақта Qwen3-0.6B, серияның бұрынғы мақалаларындағы тілдік модель. Оң жақта Qwen3-Embedding-0.6B. Олардың құрылысы бірдей: трансформердің 28 қабаты, 1024 саннан тұратын токен векторы, шамамен 600 млн параметр. Эмбеддер сол тұқымдас тілдік модельді қосымша оқыту арқылы алынған.</p><p>Айырма тек оқыту есебінде. Тілдік модель келесі токенді табуға оқытылған. Эмбеддер сұрақ векторы сай жауаптың векторына жақын болатындай етіп оқытылған.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR" data-focus="hmL">
      <div class="step-kicker">2-қадам · тілдік модель</div>
      <h4>Тілдік модель: бәрі бәріне ұқсас</h4>
      <p>Тілдік модельден де эмбеддердегідей соңғы токеннің векторын алып, үш сұрақты үш абзацпен салыстырайық. Тоғыз косинустың бәрі 0,963 пен 0,979 арасында.</p><p>Тілдік модельдің векторлары бір жаққа қарайды дерлік: бұл анизотропия деп аталатын белгілі қасиет. Мұндай модельдің соңғы токені мәтін мағынасын сипаттауға емес, келесі сөзді болжауға дайындалады.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR sumL" data-focus="sumL">
      <div class="step-kicker">3-қадам · бүкіл анықтамалық</div>
      <h4>Тілдік модель: 27-ден 4</h4>
      <p>27 сұрақтың бәрінде тілдік модель дұрыс абзацты 4 рет тапты, бұл TF-IDF-тен (10) нашар. Оның барлық косинусы 0,932 мен 0,981 арасында жатыр.</p><p>Демек, үлкен модельді сол күйінде алу жеткіліксіз: оны вектор жасауға үйрету керек.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR sumL pL" data-focus="pL">
      <div class="step-kicker">4-қадам · контрастты шығын</div>
      <h4>Эмбеддер қалай оқытылады: дұрыс жауап пен бөтен жауаптар</h4>
      <p>Эмбеддер «сұрақ, сай абзац» жұптарында оқытылады. Бірнеше жұптан тұратын батчта әр сұрақтың өз дұрыс абзацы бар, ал басқа жұптардың абзацтары бұрыс жауап болады. Косинустар жолы <span class="math-inline" data-tex="\tau"></span> температурасына бөлініп, <a href="article.html?slug=softmax-regression-full-cycle">softmax-регрессиядағыдай</a> softmax-тан өткізіледі: әр абзацтың ықтималдығы шығады. Шығын дұрыс абзац ықтималдығының <span class="math-inline" data-tex="-\ln"></span> мәніне тең.</p><p>Тілдік модельде ықтималдықтар тең дерлік, 1/3 шамасында, шығыны 1,088, бұл <span class="math-inline" data-tex="\ln 3 \approx 1{,}099"></span> мәніне жақын: модель дұрыс абзацты бөтендерден ажыратпайды.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL hmR sumL pL pR" data-focus="hmR pR">
      <div class="step-kicker">5-қадам · эмбеддер</div>
      <h4>Эмбеддер: шығын 0,024</h4>
      <p>Эмбеддерде диагональда 0,440, 0,787 және 0,563, ал диагональдан тыс мәндер кішірек. <span class="math-inline" data-tex="\tau = 0{,}05"></span> мәніне бөлгеннен кейін айырма 20 есе өседі, дұрыс абзацтардың ықтималдықтары 0,938, 0,998, 0,994 болады. Шығын 0,024.</p><p>Мұндай оқыту контрастты деп аталады: ол дұрыс жұптардың векторларын жақындатып, бөтендерін алшақтатады. Нақты оқытуда мұндай жұп миллиондап алынады.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL hmR pL pR sumL sumR" data-focus="sumR">
      <div class="step-kicker">6-қадам · қорытынды</div>
      <h4>Эмбеддер: 27-ден 22</h4>
      <p>27 сұрақтың бәрінде эмбеддер дұрыс абзацты 22 рет тапты. Косинустар 0,083-тен 0,787-ге дейін шашыраған: модельде «жақын, алыс» шкаласы пайда болды.</p><p>Кең мағынада энкодер мәтінді токен векторларына айналдырады. Эмбеддер ұқсастық есебінде бірге оқытылған энкодерден, пулингтен және нормалаудан тұрады. Іздеуге тек осындай модельдер алынады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


### Қолмен есептейік: мысық туралы сұрақтың контрастты шығыны

<p>
  Косинустар жолын <span class="math-inline" data-tex="\mathbf s"></span> температураға <span class="math-inline" data-tex="\tau"></span> бөлеміз, softmax арқылы ықтималдықтарға айналдырамыз және дұрыс абзац ықтималдығының минус логарифмін аламыз: <span class="math-inline" data-tex="\ell = -\ln \frac{e^{s_{\text{дұрыс}}/\tau}}{\sum_j e^{s_j/\tau}}"></span>. Мұндай шығын InfoNCE деп аталады. Кіші <span class="math-inline" data-tex="\tau"></span> косинустардың айырмасын созады: 0,1 саны 2-ге айналады.
</p>


<div class="worked-example">
<div class="worked-label">Эмбеддер</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">эмбеддер</div><div class="math-display worked-trace-math" data-tex="\mathbf s = (0{,}44,\ 0{,}191,\ 0{,}299)"></div><div class="worked-trace-note">мысық: №7, №8, №9</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">бөлеміз</div><div class="math-display worked-trace-math" data-tex="\mathbf s / \tau = (8{,}81,\ 3{,}83,\ 5{,}99)"></div><div class="worked-trace-note">τ = 0,05</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">softmax</div><div class="math-display worked-trace-math" data-tex="p_7 = \dfrac{e^{8{,}81}}{e^{8{,}81} + e^{3{,}83} + e^{5{,}99}} = \dfrac{1}{1 + e^{-4{,}98} + e^{-2{,}82}} = 0{,}938"></div><div class="worked-trace-note">алымы мен бөлімін бірінші экспонентаға бөлеміз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">шығын</div><div class="math-display worked-trace-math" data-tex="\ell = -\ln 0{,}938 = 0{,}064"></div><div class="worked-trace-note">бірінші сұрақ үшін</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Тілдік модель</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">тілдік</div><div class="math-display worked-trace-math" data-tex="\mathbf s = (0{,}977,\ 0{,}963,\ 0{,}969)"></div><div class="worked-trace-note">мысық: №7, №8, №9</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">бөлеміз</div><div class="math-display worked-trace-math" data-tex="\mathbf s / \tau = (19{,}53,\ 19{,}25,\ 19{,}37)"></div><div class="worked-trace-note">τ = 0,05</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">softmax</div><div class="math-display worked-trace-math" data-tex="p_7 = \dfrac{e^{19{,}53}}{e^{19{,}53} + e^{19{,}25} + e^{19{,}37}} = \dfrac{1}{1 + e^{-0{,}28} + e^{-0{,}16}} = 0{,}383"></div><div class="worked-trace-note">алымы мен бөлімін бірінші экспонентаға бөлеміз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">шығын</div><div class="math-display worked-trace-math" data-tex="\ell = -\ln 0{,}383 = 0{,}959"></div><div class="worked-trace-note">бірінші сұрақ үшін</div></div>
</div>
<p class="worked-reading">Тілдік модельдің косинустары үшінші таңбада ғана ерекшеленеді, τ-ға бөлгеннен кейін де дұрыс абзацтың ықтималдығы 0,383, 1/3 дерлік. Үш сұрақ бойынша орташа шығын: эмбеддер 0,024, тілдік модель 1,088. Эмбеддерді оқыту осы шығын бойынша төмен түсуді білдіреді.</p>
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> көлемі бірдей тілдік модель мен эмбеддер мүлде әртүрлі вектор береді: 27-ден 4 және 22 дұрыс жауап. Эмбеддер контрастты шығынмен қосымша оқытылады: word2vec-тегі орталық пен контекст сияқты, сұрақ векторы өз мәтініне тартылады, бөтендерінен тебіледі.
</div>

---

## 16-бөлім. Анықтамалық вектор түрінде

<p>
  Бәрін біріктірейік. Qwen3-Embedding әр абзацты ұзындығы 1, 1024 саннан тұратын векторға айналдырады, сұраққа «сұрауға жауап беретін абзацтарды тап» нұсқаулығы қосылады, жақындық скаляр көбейтіндімен есептеледі. Салыстыру үшін сол іздеуді <a href="article.html?slug=word-vectors-count-based">санақ туралы мақаладағы</a> TF-IDF арқылы да жасаймыз: абзац векторы сөз салмақтарынан тұрады.
</p>

<div class="stage" id="stageMap" tabindex="0">
  <div class="stage-figure">
<svg id="map" viewBox="0 0 960 520" role="img" aria-label="Анықтамалық абзацтары картада және төрт сұраққа ең жақын абзацтар"><style>#map { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="map-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="map-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="map-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="map-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="map-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="fr"><rect x="16" y="14" width="584" height="470" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">АБЗАЦТАР КАРТАСЫ: 1024 САН → 2 (PCA)</text><circle cx="60.0" cy="110.3" r="7" fill="#3576C0"/><text x="54" y="94.25" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№1 қол жүгі</text><circle cx="150.5" cy="161.0" r="7" fill="#3576C0"/><text x="162.49" y="165.98" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№2 багаж</text><circle cx="296.2" cy="407.0" r="7" fill="#8F7406"/><text x="308.21" y="411.98" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№3 билет қайтару</text><circle cx="286.6" cy="378.8" r="7" fill="#8F7406"/><text x="298.6" y="383.8" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№4 тіркелу</text><circle cx="326.4" cy="440.0" r="7" fill="#8F7406"/><text x="338.44" y="445" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№5 кешігу</text><circle cx="103.0" cy="113.2" r="7" fill="#3576C0"/><text x="116.96" y="116.18" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№6 сұйықтық</text><circle cx="115.2" cy="129.8" r="7" fill="#3576C0"/><text x="111.18" y="155.83" font-size="12.30" fill="#111111" text-anchor="end" font-weight="400">№7 жануарлар</text><circle cx="555.7" cy="60.0" r="7" fill="#73B222"/><text x="543.66" y="65" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№8 ауа райы</text><circle cx="531.9" cy="175.3" r="7" fill="#73B222"/><text x="519.92" y="180.32" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№9 такси</text><circle cx="536.3" cy="103.3" r="7" fill="#73B222"/><text x="524.31" y="108.3" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№10 Бәйтерек</text><circle cx="560.0" cy="219.4" r="7" fill="#73B222"/><text x="548" y="224.44" font-size="13" fill="#111111" text-anchor="end" font-weight="400">№11 қонақүй</text><circle cx="183.3" cy="203.5" r="7" fill="#3576C0"/><text x="195.3" y="208.53" font-size="13" fill="#111111" text-anchor="start" font-weight="400">№12 пауэрбанк</text></g><g data-key="rp"><rect x="616" y="14" width="328" height="470" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="intro" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КАРТАНЫ ҚАЛАЙ ОҚУ КЕРЕК</text><text x="632" y="72" font-size="15" fill="#111111" text-anchor="start" font-weight="400">әр абзац: 1024 сан</text><text x="632" y="97" font-size="15" fill="#111111" text-anchor="start" font-weight="400">картада тек екеуі: PCA</text><text x="632" y="122" font-size="15" fill="#111111" text-anchor="start" font-weight="400">шашыраудың 38 %-ын сақтайды</text><text x="632" y="147" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="632" y="172" font-size="15" fill="#111111" text-anchor="start" font-weight="400">көк: ұшаққа не алуға болады</text><text x="632" y="197" font-size="15" fill="#111111" text-anchor="start" font-weight="400">сары: билет пен рейс</text><text x="632" y="222" font-size="15" fill="#111111" text-anchor="start" font-weight="400">жасыл: Астана</text><text x="632" y="247" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="632" y="272" font-size="15" fill="#111111" text-anchor="start" font-weight="400">косинус карта бойынша емес,</text><text x="632" y="297" font-size="15" fill="#111111" text-anchor="start" font-weight="400">1024 санның бәрінде есептеледі</text></g><g data-key="q1" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">15-СҰРАҚ</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Мысықты алып өту</text><text x="632" y="92" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">қанша тұрады?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. №7 жануарлар</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,440</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №2 багаж</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,343</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №9 такси</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,299</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">12 косинустың бәрі 0-ге тең</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">дұрыс абзац: №7 жануарлар</text></g><g data-key="q1r" data-only="1"><circle cx="115.2" cy="129.8" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="150.5" cy="161.0" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="531.9" cy="175.3" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q2" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">17-СҰРАҚ</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Астанада қыста ауа райы қандай?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. №8 ауа райы</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,787</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №11 қонақүй</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,518</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №10 Бәйтерек</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,514</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="288" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1. №9 такси</text><text x="928" y="288" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,306</text><text x="632" y="312" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №11 қонақүй</text><text x="928" y="312" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,291</text><text x="632" y="336" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №10 Бәйтерек</text><text x="928" y="336" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,273</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">дұрыс абзац: №8 ауа райы</text></g><g data-key="q2r" data-only="1"><circle cx="555.7" cy="60.0" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="560.0" cy="219.4" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="536.3" cy="103.3" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q3" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">24-СҰРАҚ</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Қайда түнеуге болады?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. №11 қонақүй</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,381</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №5 кешігу</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,314</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №7 жануарлар</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,293</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">12 косинустың бәрі 0-ге тең</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">дұрыс абзац: №11 қонақүй</text><text x="632" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">бір ғана сөз, абзацпен</text><text x="632" y="430" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">ортақ сөз жоқ</text></g><g data-key="q3r" data-only="1"><circle cx="560.0" cy="219.4" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="326.4" cy="440.0" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="115.2" cy="129.8" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q4" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">12-СҰРАҚ</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">«Ұшаққа сусабын</text><text x="632" y="92" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">алуға бола ма?»</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="168" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1. №12 пауэрбанк</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,428</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. №7 жануарлар</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,363</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. №3 билет қайтару</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0,361</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: ЕҢ ЖАҚЫНДАРЫ</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">12 косинустың бәрі 0-ге тең</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">дұрыс абзац: №6 сұйықтық</text><text x="632" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">сусабын: сұйықтық, бірақ вектор</text><text x="632" y="430" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">тақырыптас көршіні таңдады</text></g><g data-key="q4r" data-only="1"><circle cx="183.3" cy="203.5" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="115.2" cy="129.8" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="296.2" cy="407.0" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="sum" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">27 СҰРАҚТЫҢ БӘРІ</text><text x="632" y="76" font-size="16" fill="#5F9420" text-anchor="start" font-weight="700">Qwen3: 27-ден 22 дұрыс</text><text x="632" y="102" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">TF-IDF: 27-ден 10 дұрыс</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3 ҚАТЕЛЕРІ: СҰРАҚ → ТАҢДАУЫ</text><text x="632" y="168" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Ұшаққа өзіммен неше килограмм…</text><text x="648" y="186" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №7 жануарлар (керегі №1)</text><text x="632" y="212" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Ұшаққа не алып кіруге рұқсат?</text><text x="648" y="230" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №12 пауэрбанк (керегі №1)</text><text x="632" y="256" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Билетті қайтаруға бола ма?</text><text x="648" y="274" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №5 кешігу (керегі №3)</text><text x="632" y="300" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Ұшаққа сусабын алуға бола ма?</text><text x="648" y="318" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №12 пауэрбанк (керегі №6)</text><text x="632" y="344" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Салонда иіссу алып жүруге бола ма?</text><text x="648" y="362" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ №12 пауэрбанк (керегі №6)</text></g><g data-key="legend"><text x="480" y="506" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">шеңберлер: Qwen3 бойынша ең жақын үш абзац (жасыл бірінші, көк екінші, сұр үшінші) · оң жақта: соның тізімі және салыстыруға TF-IDF</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fr rp legend intro" data-focus="fr">
      <div class="step-kicker">1-қадам · карта</div>
      <h4>Он екі абзац нүкте түрінде</h4>
      <p>12 абзацтың бәрін Qwen3-Embedding векторларына айналдырайық. Оларды көру үшін 1024 санды <a href="article.html?slug=pca-full-cycle">бас компоненттер әдісімен</a> екіге дейін қысамыз. Карта шашыраудың 38 %-ын сақтайды, сондықтан ол дөрекі, бірақ топтар көрінеді: ұшаққа не алуға болатыны сол жақта, Астана оң жақта, билеттер мен рейстер төменде.</p><p>Модельге тақырыптар туралы ешкім айтқан жоқ: топтар мәтіндердің мағынасынан құралды.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q1 q1r" data-focus="q1 q1r">
      <div class="step-kicker">2-қадам · мысық</div>
      <h4>Мысық туралы сұрақ</h4>
      <p>Мысықты алып өту туралы сұрақ. Ең жақыны жануарлар туралы №7 абзац (0,440), одан кейін багаж туралы №2 және такси туралы №9. TF-IDF-те бұл сұраққа нөл емес бірде-бір косинус жоқ.</p><p>Шеңберлер ең жақын үш абзацты көрсетеді. Жақындық 1024 санның бәрінде есептелген: картадағы орын тек бағдар береді.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q2 q2r" data-focus="q2 q2r">
      <div class="step-kicker">3-қадам · ауа райы</div>
      <h4>Ауа райы туралы сұрақ</h4>
      <p>«Астанада қыста ауа райы қандай?» Qwen3 аяз туралы №8 абзацты сенімді таңдайды: 0,787, екінші абзац 0,269-ға артта. TF-IDF «Астана» сөзіне бола такси туралы абзацты таңдады.</p><p>Ортақ сөз болмаса да, модель «қыста» дегенді «желтоқсанда» дегенмен, «ауа райын» «аяз» және «жел» сөздерімен байланыстырды.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q3 q3r" data-focus="q3 q3r">
      <div class="step-kicker">4-қадам · түнеу</div>
      <h4>Сұрақта бір сөз</h4>
      <p>«Қайда түнеуге болады?» Дайындаудан кейін орысша сұрақта бір сөз қалады, «переночевать» (түнеу), ол анықтамалықта жоқ. Qwen3 қонақүй туралы №11 абзацты таңдады: 0,381.</p><p>Косинус жоғары емес, бірақ іздеуге дұрыс абзацтың қалғандарынан жоғары тұрғаны ғана маңызды.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q4 q4r" data-focus="q4 q4r">
      <div class="step-kicker">5-қадам · қате</div>
      <h4>Эмбеддинг қай жерде қателеседі</h4>
      <p>«Ұшаққа сусабын алуға бола ма?» Керегі 100 мл-ге дейінгі сұйықтық туралы №6. Qwen3 бірінші орынға пауэрбанк туралы №12 абзацты қойды (0,428), ал №6 тек 5-орында (0,337).</p><p>Вектор «салонға не алуға болады» тақырыбын дұрыс тапты, бірақ сусабынның сұйықтық екенін ескермеді. Мұндай қателер келесі мақалаларда түзетіледі: сөздерді қосатын гибридті іздеумен және қайта ранжирлеумен.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend sum" data-focus="sum">
      <div class="step-kicker">6-қадам · қорытынды</div>
      <h4>Қорытынды: 22 мен 10</h4>
      <p>27 сұрақтың бәрінде Qwen3 дұрыс абзацты 22 рет, TF-IDF 10 рет бірінші қойды. Qwen3-тің бес қатесі де бір тақырыптың ішінде: қол жүгі мен сұйықтық туралы сұрақтар салон туралы көрші абзацтарға, «билетті қайтару» рейске кешігуге кетті.</p><p>TF-IDF қателері басқаша: ортақ сөз жоқ немесе керек емес сөз сәйкес келген. Әдістер әртүрлі қателеседі, сондықтан іздеуде оларды жиі біріктіреді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Енді барлық сұрақ. Әдістердің қай жерде қателесетінін салыстырыңыз: TF-IDF ортақ сөз жоқ жерде, эмбеддинг тақырыбы бірдей абзац жақын тұрған жерде.
</p>

<div class="sv-live" id="cmpLive">
  <div class="sv-live-head"><strong>Интерактив: 27 сұрақта TF-IDF пен эмбеддингтер</strong>
    <p>Сұрақты таңдаңыз (олар аударылған, сандар орысша мәтіндер бойынша есептелген). Сол жақта TF-IDF косинустары, оң жақта Qwen3-Embedding-0.6B косинустары; дұрыс абзац жасыл түспен көрсетілген. Сандар мақаладағы модельдермен алдын ала есептелген. Әдістердің шкаласы әртүрлі, сондықтан шамасын емес, абзацтардың ретін салыстырыңыз.</p></div>
  <select class="tv-sel" id="cmpQ"></select>
  <div class="sv-btns" id="cmpPre" style="margin-top:10px"></div>
  <div class="tv-two"><div><h5>TF-IDF</h5><div class="tv-rows" id="cmpTf"></div></div><div><h5>Qwen3-Embedding</h5><div class="tv-rows" id="cmpEm"></div></div></div>
  <div class="sv-metrics" style="margin-top:12px"><div class="sv-metric"><span>TF-IDF: дұрыс абзацтың орны</span><strong id="cmpTfR">—</strong></div><div class="sv-metric"><span>Qwen3: дұрыс абзацтың орны</span><strong id="cmpEmR">—</strong></div></div>
  <p class="sv-note" id="cmpNote"></p>
</div>
<script>
(function () {
  var root = document.getElementById('cmpLive'); if (!root) return;
  var DATA = {"q": ["Ұшаққа өзіммен неше килограмм зат ала аламын?", "Ұшаққа не алып кіруге рұқсат?", "Салонға қандай сөмке жіберіледі?", "Багажға тапсырылатын шабаданның салмағы қанша?", "Багажға неше килограмм тапсыруға болады?", "Билетті қайтаруға бола ма?", "Билеттің ақшасын қайтарыңыздар", "Сапардан бас тартқым келеді, ақшаны қайтара ма?", "Әуежайда қашан болу керек?", "Қай уақытқа дейін тіркелуге болады?", "Ұшаққа кешігіп қалдым, не істеймін?", "Ұшаққа сусабын алуға бола ма?", "Қанша су алып кіруге болады?", "Салонда иіссу алып жүруге бола ма?", "Мысықты алып өту қанша тұрады?", "Итпен ұшуға бола ма?", "Астанада қыста ауа райы қандай?", "Жылы күрте керек пе?", "Желтоқсанда ол жақ суық па?", "Әуежайдан қалаға қалай жетуге болады?", "Орталыққа дейін қанша жүреді?", "Қалаға жоғарыдан қайдан қарауға болады?", "Астанада не көруге болады?", "Қайда түнеуге болады?", "Қонақүйді қашан брондау керек?", "Телефон қуаттағышын багажға тапсыруға бола ма?", "Сыртқы аккумуляторды қайда салу керек?"], "t": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3, 4, 5, 5, 5, 6, 6, 7, 7, 7, 8, 8, 9, 9, 10, 10, 11, 11], "tf": [[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.553548, 0.0, 0.0, 0.0, 0.0, 0.186983, 0.190696, 0.0, 0.0, 0.0, 0.0, 0.172456], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.0, 0.3375, 0.0, 0.30974, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.518019, 0.0, 0.201802, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.277883, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.302512, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.449976, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.360661, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.175357, 0.0, 0.0, 0.0, 0.0, 0.186983, 0.190696, 0.0, 0.0, 0.0, 0.0, 0.544392], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.497568, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.267834, 0.306405, 0.273443, 0.291315, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.393333, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.449976, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.593143, 0.224692, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.267834, 0.306405, 0.273443, 0.291315, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.427817, 0.0], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]], "em": [[0.529673, 0.497613, 0.405726, 0.305817, 0.216547, 0.324305, 0.534721, 0.1275, 0.259161, 0.135586, 0.197981, 0.374327], [0.366024, 0.386888, 0.371125, 0.277422, 0.291975, 0.298255, 0.456635, 0.144714, 0.238347, 0.168024, 0.21619, 0.477509], [0.563409, 0.337857, 0.228785, 0.243327, 0.216955, 0.53385, 0.329096, 0.165463, 0.167009, 0.156244, 0.129611, 0.429054], [0.538876, 0.618966, 0.31135, 0.160637, 0.203797, 0.207444, 0.41436, 0.179584, 0.228518, 0.182271, 0.150584, 0.367195], [0.494112, 0.657338, 0.370218, 0.266931, 0.2253, 0.314843, 0.527276, 0.138171, 0.241733, 0.15688, 0.184435, 0.437581], [0.22286, 0.34513, 0.4735, 0.326499, 0.485168, 0.15901, 0.249636, 0.148048, 0.238604, 0.263885, 0.252371, 0.395462], [0.181803, 0.254033, 0.594605, 0.315471, 0.584762, 0.092612, 0.159423, 0.112619, 0.26373, 0.239867, 0.25367, 0.257643], [0.256499, 0.318051, 0.535802, 0.312584, 0.435045, 0.146801, 0.203534, 0.197645, 0.256688, 0.203638, 0.302302, 0.363533], [0.245019, 0.307103, 0.426349, 0.488947, 0.349348, 0.207137, 0.269104, 0.270828, 0.45034, 0.281408, 0.445972, 0.419555], [0.165518, 0.276337, 0.241368, 0.504597, 0.225506, 0.199944, 0.200834, 0.188725, 0.18165, 0.168103, 0.243863, 0.122781], [0.218123, 0.237097, 0.477197, 0.437106, 0.5119, 0.147877, 0.257446, 0.13228, 0.3334, 0.125679, 0.307116, 0.30742], [0.337193, 0.267466, 0.36129, 0.298348, 0.273223, 0.337122, 0.363361, 0.170347, 0.285473, 0.176331, 0.238819, 0.427728], [0.366969, 0.28126, 0.191288, 0.180455, 0.102269, 0.456147, 0.410433, 0.146908, 0.224534, 0.115937, 0.154755, 0.252309], [0.360648, 0.238625, 0.230394, 0.207543, 0.166798, 0.386744, 0.372223, 0.177422, 0.181156, 0.149514, 0.205697, 0.404167], [0.297953, 0.342955, 0.251437, 0.126502, 0.192588, 0.178683, 0.440385, 0.191401, 0.299448, 0.208042, 0.21879, 0.236507], [0.146451, 0.218631, 0.348408, 0.270719, 0.229534, 0.12324, 0.468962, 0.227552, 0.291257, 0.204242, 0.217686, 0.336902], [0.121782, 0.186931, 0.120779, 0.107887, 0.094461, 0.127442, 0.151548, 0.786872, 0.481518, 0.514269, 0.517979, 0.148248], [0.2093, 0.138918, 0.133434, 0.14176, 0.196451, 0.147446, 0.177915, 0.244637, 0.118399, 0.16342, 0.221408, 0.232001], [0.119732, 0.152436, 0.116366, 0.139524, 0.09232, 0.165628, 0.157727, 0.643568, 0.139421, 0.180884, 0.181973, 0.188573], [0.207915, 0.21796, 0.366637, 0.321908, 0.274384, 0.165962, 0.291399, 0.246196, 0.563138, 0.28419, 0.347938, 0.322394], [0.299915, 0.277318, 0.276428, 0.356204, 0.228617, 0.246075, 0.323556, 0.20677, 0.621746, 0.35928, 0.277733, 0.293343], [0.140763, 0.12859, 0.163511, 0.137731, 0.166308, 0.130158, 0.23525, 0.191048, 0.256053, 0.404437, 0.207908, 0.189741], [0.126143, 0.144994, 0.126113, 0.083, 0.120661, 0.113126, 0.133165, 0.520801, 0.4888, 0.644472, 0.529867, 0.170099], [0.149072, 0.175632, 0.284789, 0.206149, 0.313914, 0.181355, 0.293269, 0.272133, 0.233921, 0.279499, 0.380918, 0.284256], [0.167759, 0.199596, 0.319633, 0.35352, 0.317835, 0.126139, 0.17702, 0.20891, 0.236157, 0.201228, 0.539744, 0.280431], [0.359689, 0.42374, 0.326594, 0.212673, 0.260336, 0.242369, 0.390636, 0.138719, 0.242222, 0.157627, 0.233971, 0.432414], [0.30868, 0.243226, 0.145437, 0.127502, 0.159057, 0.238229, 0.18695, 0.137487, 0.164694, 0.164138, 0.168962, 0.318834]]}, SHORT = ["қол жүгі", "багаж", "билет қайтару", "тіркелу", "кешігу", "сұйықтық", "жануарлар", "ауа райы", "такси", "Бәйтерек", "қонақүй", "пауэрбанк"];
  function rows(el, scores, target, mx) {
    var h = '';
    scores.forEach(function (s, i) {
      h += '<div class="tv-row' + (i === target ? ' ok' : '') + '"><span>№' + (i + 1) + ' ' + SHORT[i] + '</span><div class="tv-bar"><i style="width:' + (mx > 0 ? 100 * Math.max(s, 0) / mx : 0) + '%"></i></div><b>' + s.toFixed(3).replace('.', ',') + '</b></div>';
    });
    el.innerHTML = h;
  }
  var s = document.getElementById('cmpQ'), pb = document.getElementById('cmpPre');
  DATA.q.forEach(function (q, i) { var o = document.createElement('option'); o.value = i; o.textContent = (i + 1) + '. ' + q; s.appendChild(o); });
  [[14, 'мысық'], [16, 'ауа райы'], [23, 'түнеу'], [11, 'сусабын'], [5, 'билетті қайтару']].forEach(function (p) {
    var b = document.createElement('button'); b.type = 'button'; b.textContent = p[1]; b.addEventListener('click', function () { s.value = p[0]; draw(); }); pb.appendChild(b); });
  s.addEventListener('change', draw);
  function rank(sc, t) { if (Math.max.apply(null, sc) <= 0) return 0; var r = 1; sc.forEach(function (x, i) { if (i !== t && x > sc[t]) r++; }); return r; }
  function draw() {
    var i = +s.value, t = DATA.t[i], a = DATA.tf[i], b = DATA.em[i];
    rows(document.getElementById('cmpTf'), a, t, Math.max.apply(null, a));
    rows(document.getElementById('cmpEm'), b, t, Math.max.apply(null, b));
    var ra = rank(a, t), rb = rank(b, t);
    document.getElementById('cmpTfR').textContent = ra ? ra + ' / 12' : 'бәрі нөл';
    document.getElementById('cmpEmR').textContent = rb + ' / 12';
    var note;
    if (!ra) note = 'Сұрақта анықтамалық сөздігіндегі бірде-бір сөз жоқ: TF-IDF ештеңе таңдай алмайды. Эмбеддинг ' + (rb === 1 ? 'дұрыс абзацты мағынасы бойынша тапты.' : 'де қателесті, оның тізімінде дұрыс абзацтың орны: ' + rb + '.');
    else if (ra === 1 && rb === 1) note = 'Екі әдіс те дұрыс абзацты тапты: сұрақтың онымен ортақ сөздері бар, мағынасы да сол.';
    else if (rb === 1) note = 'TF-IDF керек емес сөзге ілінді, эмбеддинг дұрыс абзацты мағынасы бойынша тапты.';
    else if (ra === 1) note = 'Мұнда ортақ сөз TF-IDF-ке көмектесті, ал эмбеддинг тақырыбы бірдей көрші абзацқа кетті.';
    else note = 'Екеуі де қателесті. Эмбеддинг қайда кеткенін қараңыз: әдетте тақырыбы бірдей абзацқа кетеді.';
    document.getElementById('cmpNote').textContent = note;
  }
  s.value = 14; draw();
})();
</script>

<p>
  Эмбеддинг моделін MTEB рейтингі бойынша таңдап, өз сұрақтарыңызда тексереді: айырманы көруге біздегідей белгіленген жиырма-отыз сұрақ жетеді.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>неге қарау керек</th><th>бұл не</th><th>Qwen3-Embedding-0.6B-де</th></tr>
  <tr><td>өлшемділік</td><td>векторда неше сан бар: жад пен іздеу жылдамдығы</td><td>1 024; 32–1024-ке дейін қысқартуға болады</td></tr>
  <tr><td>мәтін ұзындығы</td><td>модель неше токен оқиды</td><td>32 768 токен</td></tr>
  <tr><td>тілдер</td><td>жұптар қай тілдерде оқытылған</td><td>100-ден астам тіл</td></tr>
  <tr><td>нұсқаулық</td><td>сұраққа префикс керек пе</td><td>сұрақтарға «Instruct: … Query:»</td></tr>
  <tr><td>пулинг</td><td>матрицаны қалай жинау керек</td><td>соңғы токен, ұзындығы 1</td></tr>
  <tr><td>сапа</td><td>ұқсас есептегі MTEB рейтингі</td><td>өз деректеріңізде тексеріңіз</td></tr>
</table></div>

<p>
  Жад көлемі өлшемділікке байланысты: 4 байттан 1024 саны бар вектор 4 КБ, миллион абзац 4 ГБ орын алады. Qwen3-Embedding вектордың алғашқы сандары соңғыларынан маңыздырақ болатындай оқытылған (Matryoshka Representation Learning): векторды қысқартып, қайта нормалауға болады. Біздің сұрақтарда:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>вектордағы сан</th><th>32</th><th>64</th><th>128</th><th>256</th><th>512</th><th>1024</th></tr>
  <tr><td>27-ден дұрысы</td><td>14</td><td>15</td><td>20</td><td>19</td><td>21</td><td>22</td></tr>
</table></div>

<p>
  128 санмен дұрыс абзац 20 сұрақта, барлық 1024 санмен 22 сұрақта табылады. Миллиондаған вектордың ішінен ең жақындарын қалай іздеу және оларды қайда сақтау туралы серияның келесі мақаласында айтылады.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> Qwen3 эмбеддингтері дұрыс абзацты 27 сұрақтың 22-сінде, TF-IDF 10-ында тапты. Эмбеддинг синонимдер мен басқаша айтылған сұрақтарды түсінеді, бірақ тақырып ішінде қателеседі: «сусабын» пауэрбанк туралы абзацқа кетті. Әдістер әртүрлі қателеседі, сондықтан іздеуде оларды біріктіреді.
</div>

---

## 17-бөлім. Схемалардан кодқа

<p>
  Мақаланың бүкіл коды <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">Colab ноутбугінде</a>. Бірінші бөлік 2-бөлімдегі тура өтуді сол салмақтармен қайталайды: ықтималдықтар 0,1204 және 0,1295, бір жұпқа шығын 2,0803.
</p>

```python
W_in = np.array([[-0.078, 0.018, 0.033], [0.068, 0.170, -0.109], [-0.158, -0.081, -0.151], [0.150, 0.064, 0.145],
                 [-0.097, -0.055, 0.188], [0.036, 0.071, 0.059], [0.168, -0.060, -0.058], [0.098, 0.015, 0.096]])   # 2-бөлімдегі салмақтар
U = np.array([[0.192, 0.176, 0.012], [0.070, 0.061, -0.046], [-0.066, 0.117, 0.083], [0.014, 0.006, -0.044],
              [-0.012, 0.067, 0.147], [0.013, 0.111, -0.097], [0.016, 0.175, -0.198], [-0.028, -0.016, 0.148]])

def softmax(z):
    e = np.exp(z - z.max())
    return e / e.sum()

h = W_in[ix["passes"]]                         # one-hot-қа көбейту = жолды алу
p = softmax(U @ h)
print("p:", {w: round(float(x), 4) for w, x in zip(vocab, p)})
loss = -np.log(p[ix["who"]]) - np.log(p[ix["the"]])
print("екі жұптың шығыны:", loss.round(4), " бір жұпқа:", (loss / 2).round(4), " ln 8 =", np.log(8).round(4))

# шығыс:
# p: {'man': 0.1282, 'passes': 0.1254, 'sentence': 0.1237, 'should': 0.1238, 'swing': 0.1223, 'sword': 0.1267, 'the': 0.1295, 'who': 0.1204}
# екі жұптың шығыны: 4.1606  бір жұпқа: 2.0803  ln 8 = 2.0794
```

<p>
  Екіншісі «болжам минус шындық» қатесін есептеп, 0,05 қадам жасайды (4-бөлім).
</p>

```python
e = 2 * p.copy()                               # екі контекст сөзі: екі қате векторының қосындысы
e[ix["who"]] -= 1
e[ix["the"]] -= 1
grad_U = np.outer(e, h)
grad_h = U.T @ e
print("e =", e.round(4))
print("grad h =", grad_h.round(4))
W2, U2 = W_in.copy(), U - 0.05 * grad_U
W2[ix["passes"]] -= 0.05 * grad_h
p2 = softmax(U2 @ W2[ix["passes"]])
print("0,05 қадамнан кейін: p(who) =", p2[ix["who"]].round(4), " p(the) =", p2[ix["the"]].round(4))

# шығыс:
# e = [ 0.2563  0.2509  0.2474  0.2475  0.2445  0.2534 -0.7409 -0.7592]
# grad h = [0.0637 0.0179 0.0469]
# 0,05 қадамнан кейін: p(who) = 0.1206  p(the) = 0.1298
```

<p>
  Үшіншісі 11-бөлімді тексереді: <span class="math-inline" data-tex="k = 2"></span> болатын skip-gram-ның күтілетін шығыны бойынша түсу скаляр көбейтінділерді PMI − ln k-ға әкеледі.
</p>

```python
CORPUS = ["the cat ate the fish", "the dog ate the fish", "a cat ate a bone", "a dog ate a bone",
          "the cat sat on the mat", "the dog sat on the mat", "a cat sat on a sofa", "a dog sat on a sofa",
          "the cat ate the bone", "the dog sat on the sofa", "a cat sat on a mat", "a dog ate a fish"]   # санақ мақаласының корпусы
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
EXP = k * np.outer(Nw, Nw) / N                 # жұптың теріс мысал болып неше рет алынуы күтіледі
sig = lambda z: 1 / (1 + np.exp(-z))

def sgns(d, steps=60000, lr=0.05, seed=0):
    """k теріс мысалы бар skip-gram-ның күтілетін шығыны бойынша түсу"""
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
    print(f"d = {d:2d}: mat–on v·u = {S[jx['mat'], jx['on']]:.4f} (нысана {target[jx['mat'], jx['on']]:.4f}),",
          f"max ауытқу {np.abs(S - target)[mask].max():.5f}, корреляция {np.corrcoef(S[mask], target[mask])[0, 1]:.3f}")

# шығыс:
# d = 11: mat–on v·u = 0.6931 (нысана 0.6931), max ауытқу 0.00013, корреляция 1.000
# d =  3: mat–on v·u = -0.4503 (нысана 0.6931), max ауытқу 1.14365, корреляция 0.557
```

<p>
  Төртіншісі sentence-transformers эмбеддингтерімен анықтамалықтан іздейді (16-бөлім), бесіншісі оның ішінде не бар екенін ашады: соңғы токен және нормалау (14-бөлім). Ноутбуктегі анықтамалық пен сұрақтар орысша.
</p>

```python
from sentence_transformers import SentenceTransformer

emb = SentenceTransformer("Qwen/Qwen3-Embedding-0.6B", model_kwargs={"dtype": torch.float32})
D = emb.encode(DOCS)                                          # әр вектордың ұзындығы 1
Q = emb.encode([q for q, _ in QUERIES], prompt_name="query")  # сұраққа нұсқаулық қосылады
S_em = Q @ D.T
hits = sum(S_em[i].argmax() == t for i, (_, t) in enumerate(QUERIES))
print(D.shape, "вектор ұзындығы:", np.linalg.norm(D[6]).round(4))
print(f"Qwen3: дұрыс абзац бірінші: {hits} / {len(QUERIES)}")
i = 14
print(QUERIES[i][0], "→ №", S_em[i].argmax() + 1, S_em[i].round(3))

# шығыс:
# (12, 1024) вектор ұзындығы: 1.0
# Qwen3: дұрыс абзац бірінші: 22 / 27
# Сколько стоит перевезти кошку? → № 7 [0.298 0.343 0.251 0.127 0.193 0.179 0.44  0.191 0.299 0.208 0.219 0.237]
```

```python
from transformers import AutoTokenizer, AutoModel

tok = AutoTokenizer.from_pretrained("Qwen/Qwen3-Embedding-0.6B", padding_side="left")
model = AutoModel.from_pretrained("Qwen/Qwen3-Embedding-0.6B", dtype=torch.float32).eval()

def embed(texts, pool="last"):
    batch = tok(texts, padding=True, return_tensors="pt")    # токенизатор <|endoftext|> токенін өзі қосады
    with torch.no_grad():
        H = model(**batch).last_hidden_state                  # (мәтіндер, токендер, 1024)
    mask = batch["attention_mask"]
    if pool == "last":                                        # паддинг сол жақта: соңғы токен бәрінде -1 орнында
        v = H[:, -1]
    elif pool == "mean":
        v = (H * mask[..., None]).sum(1) / mask.sum(1, keepdim=True)
    else:                                                     # бірінші нағыз токен
        v = H[torch.arange(len(texts)), mask.argmax(1)]
    return torch.nn.functional.normalize(v, dim=-1).numpy()

print(tok.convert_ids_to_tokens(tok("Ручная кладь")["input_ids"])[-1])
print("sentence-transformers-мен айырма:", np.abs(embed(DOCS) - D).max())
prompt = emb.prompts["query"]
for pool in ["last", "mean", "first"]:
    s = embed([prompt + q for q, _ in QUERIES], pool) @ embed(DOCS, pool).T
    print(pool, "дұрыс:", sum(s[i].argmax() == t for i, (_, t) in enumerate(QUERIES)))

# шығыс:
# <|endoftext|>
# sentence-transformers-мен айырма: 2.6635826e-07
# last дұрыс: 22
# mean дұрыс: 11
# first дұрыс: 3
```

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> skip-gram NumPy-дың оншақты жолына сыяды: матрица жолы, softmax, <span class="math-inline" data-tex="\hat{\mathbf y} - \mathbf y"></span> қатесі және екі сыртқы көбейтінді. Мәтін эмбеддері бір <code>encode</code> жолымен шақырылады, ал ішінде сол токен векторлары, соңғы токен және ұзындыққа бөлу бар.
</div>

---

## 18-бөлім. Жатқа қалпына келтіре алу керек

<div class="end-list"><ol>
<li><strong>Деректер мәтіннен алынады.</strong> Жылжымалы терезе корпусты «орталық → контекст» жұптарына айналдырады. Белгілеу керек емес, сондықтан корпус кез келген көлемде бола алады.</li>
<li><strong>Модель екі <code>V × N</code> матрицасынан тұрады.</strong> <code>W_in</code> жолы сөздің орталық рөліндегі, <code>U</code> жолы контекст рөліндегі векторын сақтайды. Жасырын қабат <code>W_in</code> жолына тең: one-hot-қа көбейту индекс бойынша алуды білдіреді.</li>
<li><strong>Сөзде екі вектордың болуы кездейсоқ емес.</strong> Бір жиын болса, бөлімдегі <span class="math-inline" data-tex="\exp(\lVert v \rVert^2)"></span> мүшесі барлық векторды нөлге жақындатар еді. Оқытқаннан кейін бір сөздің екі векторының косинусы −0,9751 болып шықты.</li>
<li><strong>Шығын шындыққа ұқсастықтың орташа теріс логарифміне тең.</strong> Жоғарғы бағдар <code>ln V</code> (ештеңе білмеу), төменгісі корпустың шартты энтропиясы. Біздің мысалда 2,0782-ден 0,9092-ге дейінгі жолдың 99,2 %-ы өтілді.</li>
<li><strong>Градиент <code>ŷ − y</code>-ке тең.</strong> Осыдан <code>grad U = e ⊗ h</code> және <code>grad v_c = Uᵀ e</code>. Дұрыс сөздер орталық векторына тартылады, қалғандарының бәрі тебіледі.</li>
<li><strong>Skip-gram мен CBOW бір қадаммен ерекшеленеді.</strong> CBOW-да контекст векторлары орташаланып, түзету <code>C</code>-ға бөлінеді; skip-gram-да контекст сөздері бойынша қателер қосылып, орталық жолы өзгереді.</li>
<li><strong>Толық softmax-ты қолдануға болмайды.</strong> <code>V = 100 000</code> болғанда бір жұпқа 33,6 мс, negative sampling-те 13,2 мкс: айырмасы 2541 есе.</li>
<li><strong>Negative sampling есепті өзгертеді.</strong> «Шынайы жұп па, жалған ба» бинарлық классификациясы, <code>k</code> теріс мысал 3/4 дәрежесіндегі жиіліктер үлестірімінен алынады, нәтиженің ықтималдықтық мағынасы енді жоқ.</li>
<li><strong>Векторлардың жақындығы контекстердің жақындығын білдіреді.</strong> Көршілері бірдей сөздер бірдей вектор алады; әдістің басты әлсіз жері де осыдан: антонимдер ұқсас болып шығады.</li>
<li><strong>Аналогиялар жанама нәтиже ретінде пайда болады.</strong> Контексті бірдей өзгертетін белгі вектордың бірдей жылжуын береді, төрт сөз параллелограмның төбелеріне айналады.</li>
<li>GloVe скаляр көбейтіндіні ұяшық салмағымен санақ логарифмін қайталауға үйретеді; кіші корпуста векторлар бірмәнді анықталмайды.</li><li>k теріс мысалы бар skip-gram-ның оптимумында v·u = PMI − ln k: санақ жолы мен оқыту жолы бір матрицаны қысады.</li><li>Сөз векторлары адамдар бағасымен корреляция, синоним таңдау және аналогиялар арқылы тексеріледі.</li><li>Трансформер контекстік векторлар береді; мәтінге бір вектор пулинг арқылы алынады, Qwen3-Embedding-де бұл соңғы токен.</li><li>Эмбеддер «сұрақ, мәтін» жұптарында контрастты шығынмен қосымша оқытылады; онсыз көлемі сондай тілдік модель нашар вектор береді (27-ден 4, эмбеддерде 22).</li></ol></div>

<p>
  Серияның келесі мақаласы миллиондаған вектордың ішінен ең жақындарын қалай іздеу туралы: дәл іздеу, жуық іздеу және вектор базалары.
</p>

<p class="tiny">
  Мақаладағы барлық сан NumPy-де есептеліп, төрт таңбаға дейін дөңгелектелген. A корпусының бастапқы салмақтары қоса берілген өлшемдер талдауымен бірдей; аналитикалық градиенттер орталық айырмалармен тексерілген (айырмасы skip-gram үшін 1,4·10⁻¹⁰, negative sampling үшін 1,6·10⁻¹⁰). A корпусы: он токендік сөйлем; B корпусы: аналогияны көрсету үшін арнайы жазылған он екі жасанды сөйлем; екеуінде де деректер оқу мақсатында алынған. Жылдамдық бір ядрода өлшенген және машинаға байланысты: абсолют шаманы емес, қатынасты салыстырыңыз. Саяхатшы анықтамалығы мен оған қойылған сұрақтар мысал үшін ойдан шығарылған; мәтін векторлары Qwen3-Embedding-0.6B және Qwen3-0.6B модельдерімен процессорда есептелген, коды <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">ноутбукте</a>. GloVe: J. Pennington және т. б., 2014; word2vec және PMI: O. Levy, Y. Goldberg, 2014.</p>
