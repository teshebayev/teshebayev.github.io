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
  Рекуррентті желі сол баяғы толық байланысқан қабаттан тұрады, тек оған екінші кіріс берілген: алдыңғы қадамдағы өз нәтижесі. Жад та, уақыт бойынша жайылу да, күрделірек кері өту де осы бір ғана қосымшадан шығады.
</p>

<p>
  Алдымен тізбектің қалай сандарға айналатынын көреміз, таныс сызықтық қабаттан RNN ұяшығын құрастырамыз, бүкіл тізбектегі қатені есептейміз және жайылған графта backpropagation through time әдісін талдаймыз. Содан кейін градиенттің неге өшетінін қараймыз, тензор пішіндері мен конкатенация тәсілін жинақтаймыз және сол желіні кодпен жазамыз. Әр белгілеу керек болатын жерінің дәл алдында енгізіледі.
</p>


<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>деректер мен құрылым</span> <span><i style="background:#C29E08"></i>амал мен параметр</span> <span><i style="background:#73B222"></i>тура өтудің нәтижесі</span> <span><i style="background:#C30B0A"></i>қате мен градиент</span>
</div>


<div class="callout-blue">
  <strong>Интерактивтерді қалай қолдану керек:</strong> мақалада олардың екі түрі бар. «Келесі» батырмасы бар қадамдық көріністер бір схеманы көрсетіп, керек бөліктен басқасын күңгірттейді: суреттің жарық бөлігіне қараңыз. Жүгірткілер мен ауыстырғыштар бір санды өзгертіп, нәтижені бірден қайта есептейді: оларда әртүрлі мәндерді байқап көріңіз. Көрініс фокуста тұрғанда пернетақтадағы ← → пернелері жұмыс істейді.
</div>

## 1-бөлім. Тізбек: уақыт осі бар деректер

<p>
  Толық байланысқан желі объектіні тұтас қабылдайды: белгілердің бір жолы, бір жауап. Бірақ мәтіннің, сөйлеудің, датчик көрсеткіштерінің немесе акция бағасының кестеде жоқ бір қасиеті бар: <strong>рет</strong>. «Ит адамды қапты» және «адам итті қапты» сөйлемдері бірдей сөздерден тұрады, бірақ мағыналары әртүрлі. Демек, модель белгілер салынған қапты емес, тізбекті көруі керек.
</p>

<p>
  Алдымен мәтін сандарға айналдырылады. Оны <strong>токендерге</strong> бөледі (қарапайым болуы үшін бір токен бір сөзге тең дейік), сөздік әр токенге нөмір береді, ал нөмір векторға жайылады. Ең қарапайым жағдайда бұл <strong>one-hot</strong>: ұзындығы <code>V</code> болатын вектор, керек токеннің орнында бір, қалған орындарда нөл тұрады.
</p>

<div class="math-display" data-tex="\langle \mathrm{BOS}\rangle\ \text{you will pass} \;\longrightarrow\; (1,2,3) \;\longrightarrow\; X \in \mathbb{R}^{T \times V}"></div>

<p>
  Қызметтік <code>&lt;BOS&gt;</code> (begin of sentence) және <code>&lt;EOS&gt;</code> (end of sentence) токендері сөйлемнің басы мен соңын белгілейді: бірінші қадам бірдеңеден басталуы керек, ал модель «мен аяқтадым» дей алуы керек. Әрі қарай керек болатын белгілеулерді бірден бекітіп алған дұрыс.
</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Мағынасы</th><th>Біздің мысалда</th></tr>
  <tr><td><code>B</code></td><td>batch size: бірден неше тізбек өңдейміз</td><td>1</td></tr>
  <tr><td><code>T</code></td><td>тізбектің ұзындығы: уақыт бойынша неше қадам</td><td>3</td></tr>
  <tr><td><code>E</code></td><td>embedding size: бір токен векторының өлшемі</td><td>4</td></tr>
  <tr><td><code>H</code></td><td>hidden size: жасырын күйдің (жадтың) өлшемі</td><td>2</td></tr>
  <tr><td><code>O</code></td><td>output size: бір қадамдағы шығыстың өлшемі</td><td>4</td></tr>
  <tr><td><code>t</code></td><td>уақыт қадамының нөмірі, <code>t = 1 … T</code></td><td>1, 2, 3</td></tr>
</table>

<p>
  Сөйлемнің желіге беруге болатын тензорға қалай айналатынын қадамдап қарайық.
</p>

<div class="stage" id="stageSeq" tabindex="0">
  <div class="stage-figure">
<svg id="sq" viewBox="0 0 960 470" role="img" aria-label="Схема: сөйлем, сөздік, one-hot матрицасы және t қадамындағы ұяшық кірісі">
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
    <text x="40" y="34" class="cap">бір тізбек, реттің мағынасы бар</text>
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
    <text x="640" y="103" class="cap">T = 4 қадам</text>
  </g>

  <g data-key="vocab">
    <text x="40" y="168" class="cap">сөздік: токен → id</text>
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
    <text x="40" y="392" class="cap">сөздік өлшемі V = 4</text>
  </g>

  <g data-key="onehot">
    <text x="300" y="168" class="cap">one-hot: id → ұзындығы V жол</text>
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
    <foreignObject x="322.7" y="371.3" width="371" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span>бүкіл сөйлем: пішіні <span data-tex="[T, V]"></span> болатын <span data-tex="X"></span> матрицасы</span></div></foreignObject>
  </g>

  <g data-key="slice" data-only="1">
    <rect x="404" y="232" width="208" height="40" class="cellon" fill="none"/>
    <line x1="628" y1="252" x2="686" y2="252" class="edge" marker-end="url(#sq-arw)"/>
    <text x="508" y="418" class="capy" text-anchor="middle">t қадамында ұяшық дәл бір жол алады</text>
  </g>

  <g data-key="xt">
    <text x="700" y="168" class="cap">t қадамындағы ұяшық кірісі</text>
    <rect x="700" y="228" width="220" height="48" rx="8" class="boxb"/>
    <foreignObject x="708.4" y="231.9" width="203" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x_2"></div></foreignObject>
    <foreignObject x="713.4" y="279.3" width="193" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span>пішіні <span data-tex="[B, E]"></span></span></div></foreignObject>
  </g>

  <g data-key="batch">
    <rect x="716" y="344" width="196" height="44" rx="7" class="box"/>
    <rect x="708" y="336" width="196" height="44" rx="7" class="box"/>
    <rect x="700" y="328" width="196" height="44" rx="7" class="boxg"/>
    <text x="798" y="357" class="lblg" text-anchor="middle">[B, T, E]</text>
    <text x="810" y="410" class="cap" text-anchor="middle">батч = тізбектер бумасы</text>
  </g>

  <text x="40" y="452" class="legend">көк: деректер · сары: ағымдағы қадамда таңдалатыны · жасыл: қорытынды тензор</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="sent" data-focus="sent">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Бір объект жолдар тізбегіне тең</h4>
      <p>
        Толық байланысқан желіде бір объект сандардың бір жолын алады. Мұнда бір объект <code>T</code> элементтен тұратын тұтас тізбекті алады, әр элементтің <code>t</code> қадам нөмірі бар. Элементтердің орнын ауыстыруға болмайды: онда басқа объект шығады.
      </p>
      <p>
        <code>&lt;BOS&gt;</code> токені бірінші тұрады: алғашқы нағыз сөздің өзін болжау керек кезде <code>t = 1</code> қадамының қандай да бір кірісі болуы қажет.
      </p>
    </div>
    <div class="step-panel" data-on="sent vocab" data-focus="vocab">
      <div class="step-kicker">2-қадам · сөздік</div>
      <h4>Токен нөмірге айналады</h4>
      <p>
        Сөздік «мәтін → бүтін сан» сәйкестік кестесін сақтайды. Ол оқыту корпусы бойынша бір рет құрылады және оқыту кезінде өзгермейді. Нағыз модельдерде сөздік өлшемі <code>V</code> ондаған мыңға жетеді; бізде бәрі экранға сыюы үшін дәл төрт.
      </p>
      <div class="callout-blue">
        <strong>Неге нөмірдің өзін бермейміз?</strong> Тіл тұрғысынан 3 саны 2 санынан «бір жарым есе үлкен» емес. Реттік нөмір модельге сөздер арасындағы жалған арифметиканы таңар еді, сондықтан нөмірді векторға жаяды.
      </div>
    </div>
    <div class="step-panel" data-on="vocab onehot" data-focus="onehot">
      <div class="step-kicker">3-қадам · кодтау</div>
      <h4>One-hot: бір саны өз орнында</h4>
      <p>
        Нөмірі <code>k</code> болатын токен ұзындығы <code>V</code> векторға айналады: оның <code>k</code>-координатасы бірге, қалғандары нөлге тең. Бұл кезде ешбір токен екіншісіне «жақынырақ» болмайды: барлық вектор өзара перпендикуляр.
      </p>
      <div class="math-display" data-tex="x_t \in \{0,1\}^{V},\qquad \sum_{k=1}^{V} x_t^k = 1"></div>
      <p>
        Мұнда эмбеддинг өлшемі сөздік өлшемімен бірдей: <code>E = V = 4</code>. Нағыз желілерде one-hot бірден дерлік үйретілетін эмбеддинг кестесімен ауыстырылады, бірақ механиканы түсіну үшін бұдан ештеңе өзгермейді.
      </p>
    </div>
    <div class="step-panel" data-on="onehot mat" data-focus="mat">
      <div class="step-kicker">4-қадам · тензор</div>
      <h4>Бүкіл тізбек матрица құрайды</h4>
      <p>
        Жолдарды бірінің астына бірін қойып, пішіні <code>[T, V]</code> болатын <code>X</code> матрицасын аламыз. <code>t</code> нөмірлі жолда <code>t</code> қадамында берілген токен жазылған. Біздің мысалда ол кездейсоқ бірлік матрица болып шықты: әр сөз дәл бір рет кездеседі.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бүкіл жолда сол бір деректер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="\langle\mathrm{BOS}\rangle\ \text{you will pass}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтиже</span>
            <div class="math-display worked-math" data-tex="X=\begin{pmatrix}1&amp;0&amp;0&amp;0\\0&amp;1&amp;0&amp;0\\0&amp;0&amp;1&amp;0\\0&amp;0&amp;0&amp;1\end{pmatrix}\in\mathbb R^{4\times4}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> жолдар уақытты, бағандар сөздікті білдіреді. Бірінші жол «1-қадамда 1-токен келді» дегенді көрсетеді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="onehot mat slice xt" data-focus="slice xt">
      <div class="step-kicker">5-қадам · бір қадамның кірісі</div>
      <h4>Ұяшық бір уақытта бір жолмен жұмыс істейді</h4><div class="math-display" data-tex="x_2=(0,\,1,\,0,\,0),\qquad [B,E]=[1,4]"></div>
      <p>
        Толық байланысқан желіден айырмашылығы осында. RNN <code>X</code> матрицасын тұтас көрмейді: ол <code>t = 1</code> жолын алып өңдейді, содан кейін <code>t = 2</code> жолын алады, әрі қарай осылай жалғасады. Бір қадамдағы кірістің пішіні <code>[B, E]</code>, кәдімгі сызықтық қабаттағыдай.
      </p>
      <div class="callout-blue">
        <strong>Бүкіл құрылым осыдан шығады:</strong> қадамдар кезекпен өңделетіндіктен, олардың арасында бірдеңе беріп отыру керек, әйтпесе <code>t = 2</code> қадамы <code>t = 1</code> қадамында не болғанын білмейді. Осы үшін жасырын күй қолданылады.
      </div>
    </div>
    <div class="step-panel" data-on="xt batch" data-focus="batch">
      <div class="step-kicker">6-қадам · батч</div>
      <h4>Батч үшінші осьті қосады, логика бұрынғыша қалады</h4>
      <p>
        Оқыту кезінде бірден <code>B</code> тізбек өңделеді. Тензор <code>[B, T, E]</code> болады, бірақ <code>T</code> осі бұрынғыдай циклмен жайылады, ал <code>B</code> осі әр матрицалық көбейтуге қосымша жолдар береді.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бүкіл жолда сол бір деректер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="B=1,\quad T=3,\quad E=4"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтиже</span>
            <div class="math-display worked-math" data-tex="X\in\mathbb R^{1\times3\times4},\quad x_t\in\mathbb R^{1\times4}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> мақалада әрі қарай үш қадаммен жұмыс істейміз: кірістер <code>&lt;BOS&gt;</code>, <code>you</code>, <code>will</code>, ал нысаналар <code>you</code>, <code>will</code>, <code>pass</code>.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### t тактісінде ұяшыққа нақты не түседі

<p>
  <code>X</code> матрицасы сөйлемді тұтас сақтайды, бірақ ұяшық оны ешқашан тұтас көрмейді: <code>t</code> тактісінде оған дәл бір жол тиеді. Қадамды ауыстырып, кіріске қандай вектор баратынын және модель қандай токенді болжауы керек екенін қараңыз.
</p>

<div class="slider-stage" id="stageTimeStep" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnSeq" viewBox="0 0 680 392" role="img" aria-label="Уақыттың үш тактісі: токен, оның one-hot векторы және нысана токен">
<defs>
<marker id="rnSeqArrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M0,0 L10,5 L0,10 Z" fill="#5E5850"></path>
</marker>
</defs>
<text x="36" y="30" class="rn-title">Бір сөйлем, үш такт</text>
<foreignObject x="120.8" y="45.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\text{кіріс}\ x_{t}"></div></foreignObject>
<text x="362" y="66" text-anchor="middle" class="rn-cap">X жолы, V = 4</text>
<foreignObject x="525.8" y="45.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\text{нысана}\ y_{t}"></div></foreignObject>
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
<text x="36" y="370" font-size="13" fill="#5E5850">күңгірт жолдар басқа тактілерге тиесілі: желі оларға кезегімен жетеді</text>
</svg>
</div>
<div class="slider-panel">
<div class="range-label">Уақыт тактісі</div>
<div class="toggle-row" role="group" aria-label="Уақыт тактісі">
<button type="button" data-seq-step="1" class="active" aria-pressed="true">t = 1</button>
<button type="button" data-seq-step="2" aria-pressed="false">t = 2</button>
<button type="button" data-seq-step="3" aria-pressed="false">t = 3</button>
</div>
<div id="rnSeqVec" class="live-number small">(1, 0, 0, 0)</div>
<div class="live-caption">ұяшық алатын <code>x_t</code> векторы</div>
<div id="rnSeqTarget" class="live-number small" style="color:#5A8C1C">you</div>
<div class="live-caption">ұяшық болжауы керек токен</div>
</div>
</div>
</div>
<p class="stage-hint">Схема қайта салынбайды: уақыт бойынша цикл ішіндегідей, тек белсенді жол өзгереді.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> тізбек кәдімгі матрицалармен және желі қадам-қадаммен жүретін уақыт осімен беріледі. RNN-дегі қалған нәрсе «көрші қадамдардың арасында не беріледі» деген сұраққа жауап береді.
</div>

---

## 2-бөлім. RNN ұяшығы: есте сақтайтын толық байланысқан қабат

<p>
  Уақыттың бір қадамын алып, рекурренттілікті әзірге қоя тұрайық. Кіріске ұзындығы <code>E</code> болатын <code>x<sub>t</sub></code> векторы келді. Оны кәдімгі сызықтық қабат пен активациядан өткізіп, ұзындығы <code>H</code> болатын вектор аламыз. Толық байланысқан желінің бірінші қабаты да осыны істейді.
</p>

<div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + b_h\right)"></div>

<p>
  Мұндай желі біраз нәрсеге қабілетті, бірақ тізбектер үшін оның үлкен кемшілігі бар: <code>t</code> қадамындағы нәтиже тек <code>t</code> нөмірлі токенге тәуелді. «bank» сөзі «river bank» (өзен жағасы) және «bank account» (банк шоты) тіркестерінде мүлде бірдей жауап берер еді. Бір қадам келесі қадамға бірдеңе бере алатын арна керек.
</p>

<p>
  Шешімі қарапайым: қабат алдыңғы қадамда шығарған <strong>дәл сол <code>h</code> векторын</strong> алып, <code>x<sub>t</sub></code>-мен бірге өзінің <code>W<sub>hh</sub></code> салмақ матрицасы арқылы кіріске береміз. <code>h<sub>t</sub></code> векторы <strong>жасырын күй</strong> деп аталады: ол қабаттың әрі шығысы, әрі жады.
</p>

<div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + h_{t-1} W_{hh} + b_h\right), \qquad h_0 = 0"></div>

<p>
  Жасырын күйдің үстіне тағы бір сызықтық қабат қойылады: ол өлшемі <code>H</code> жадты өлшемі <code>O</code> жауапқа аударады. «Келесі токенді болжа» есебінде <code>O = V</code>, одан кейін softmax келеді.
</p>

<div class="math-display" data-tex="y_t = \mathrm{softmax}\left(h_t W_{hy} + b_y\right)"></div>

<div class="callout-blue">
  <strong>Неге әдетте tanh алынады.</strong> Жасырын күй қайта-қайта өзіне беріледі, сондықтан оны ақылға қонымды шекте ұстау керек: шектеу болмаса, мәндер он шақты қадамда шексіз өсіп кетеді. <code>tanh</code> функциясы күйді <code>(−1, 1)</code> аралығына қысады, нөлге қатысты симметриялы, ал туындысының ең үлкен мәні 1-ге тең. Туынды градиент үшін керек болады, оған кері өту туралы бөлімде ораламыз.
</div>

<p>
  Предактивацияны жылжытып көріңіз. Жасыл қисық күйдің өзін, сары қисық <span class="math-inline" data-tex="1-h^2"></span> шамасын, яғни <code>tanh</code> туындысын көрсетеді. Ол төртінші бөлімде керек болады: уақыт бойынша артқа жасалған әр қадамда градиент дәл осыған көбейтіледі. Оның ешқашан бірден аспайтынына назар аударыңыз.
</p>

<div class="slider-stage" id="stageTanh" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnTanh" viewBox="0 0 680 420" role="img" aria-label="Гиперболалық тангенс пен оның туындысының интерактивті графигі">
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
<div class="live-caption">токен үлесі, жад үлесі және ығысу қосындысы</div>
<div id="rnTanhH" class="live-number" style="color:#5A8C1C">0.5370</div>
<div class="live-caption">күй <code>h = tanh a</code></div>
<div id="rnTanhD" class="live-number" style="color:#8C7106">0.7116</div>
<div class="live-caption">градиентке арналған <code>1 − h²</code> көбейткіші</div>
</div>
</div>
</div>
<p class="stage-hint">0.6 мәні мақаладағы мысалдан алынған: бұл <code>a₁</code> предактивациясының бірінші координатасы, сондықтан графиктегі бастапқы күй 0.5370-ке тең.</p>

<div class="callout-yellow">
  <strong>Сары қисық такт градиенттің қандай үлесін өткізетінін көрсетеді.</strong> Күй нөлге жақын болса, артқа жасалған қадам градиентті әлсіретпейді дерлік. Бірақ <code>h</code> ±1-ге жақындаса, көбейткіш нөлге дейін дерлік түседі: қаныққан ұяшықтың шығысы кіріске жауап бермейді дерлік, артқа градиент те өтпейді дерлік.
</div>

<p>
  Ұяшықты бөлшектеп талдайық: алдымен оны кәдімгі қабат ретінде құрастырамыз, сосын не жетпейтінін көріп, жетпегенін қосамыз.
</p>

<div class="stage" id="stageCell" tabindex="0">
  <div class="stage-figure">
<svg id="cl" viewBox="0 0 960 660" role="img" aria-label="RNN ұяшығының толық схемасы: кірістер, салмақ матрицалары, жасырын күй, шығыс және рекуррентті байланыс">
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

  <text x="205" y="32" class="legend">E: токен векторының өлшемі</text>
  <text x="205" y="52" class="legend">H: жасырын күй өлшемі</text>
  <text x="205" y="72" class="legend">O: бір қадам шығысының өлшемі</text>
  <text x="205" y="92" class="legend">t: уақыт қадамының нөмірі</text>

  <g data-key="xin">
    <text x="62" y="34" class="cap" text-anchor="middle">t-қадамның кірісі</text>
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
    <text x="350" y="530" class="cap" text-anchor="middle">қосынды + активация</text>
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
    <text x="470" y="196" class="cap" text-anchor="middle">жасырын күй</text>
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
    <text x="783" y="62" class="cap" text-anchor="middle">t-қадамның шығысы</text>
  </g>

  <g data-key="hprev">
    <circle cx="62" cy="370" r="27" class="varh"/>
    <foreignObject x="26.8" y="353.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{1}_{t-1}"></div></foreignObject>
    <circle cx="62" cy="452" r="27" class="varh"/>
    <foreignObject x="26.8" y="435.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{2}_{t-1}"></div></foreignObject>
    <text x="62" y="518" class="dots" text-anchor="middle">⋮</text>
    <circle cx="62" cy="566" r="27" class="varh"/>
    <foreignObject x="26.8" y="549.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{H}_{t-1}"></div></foreignObject>
    <text x="95" y="596" class="cap">алдыңғы қадам жады</text>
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
    <text x="530" y="500" class="capr">шығыс тек ағымдағы токенге тәуелді</text>
    <foreignObject x="530.0" y="504.6" width="377" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C30B0A;font-weight:400"><span><span data-tex="t = 2"></span> қадамы <span data-tex="t = 1"></span> қадамы туралы білмейді</span></div></foreignObject>
  </g>

  

  <g data-key="loop" data-only="1">
    <path d="M 470 487 L 470 612 L 62 612 L 62 596" class="loop" marker-end="url(#cl-arwy)"/>
    <foreignObject x="342.9" y="581.3" width="314" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span><span data-tex="h_t"></span> келесі қадамда <span data-tex="h_{t-1}"></span> болады</span></div></foreignObject>
  </g>

  <text x="40" y="648" class="legend">дөңгелек: шама немесе амал · сары: параметрлер мен жад · жасыл: тура өтудің шығысы</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="xin" data-focus="xin">
      <div class="step-kicker">1-қадам · кіріс</div>
      <h4>Кіріске бір токен келеді</h4>
      <p>
        <code>x<sub>t</sub></code> векторы <code>E</code> саннан тұрады. Бұл бірінші бөлімдегі one-hot не үйретілетін эмбеддинг болуы мүмкін: ұяшық үшін айырмашылық жоқ, ол ұзындығы тұрақты векторды көреді.
      </p>
      <div class="math-display" data-tex="x_t = \left(x_t^1,\; x_t^2,\; \dots,\; x_t^E\right)"></div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hsum hout" data-focus="wxh hsum">
      <div class="step-kicker">2-қадам · таныс сызықтық қабат</div>
      <h4><span class="math-inline" data-tex="W_{xh}"></span>: кәдімгі салмақ матрицасы</h4>
      <p>
        Әр кіріс әр қосқышпен байланысқан, сондықтан салмақ саны дәл <code>E × H</code>. Қосқыш салмақталған кірістерді қосады, ығысуды қосады және нәтижені активациядан өткізеді. Әзірге бұл схемада рекуррентті ештеңе жоқ: бұл толық байланысқан желінің бірінші қабаты.
      </p>
      <div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + b_h\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бүкіл жолда сол бір деректер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="x_1=(1,0,0,0),\quad W_{xh}=\begin{pmatrix}0.5&amp;-0.4\\0.2&amp;0.9\\-0.6&amp;0.3\\0.7&amp;0.1\end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтиже</span>
            <div class="math-display worked-math" data-tex="x_1 W_{xh} = (0.5,\; -0.4)"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> one-hot векторды матрицаға көбейту одан 1-жолды суырып алады. Сондықтан one-hot кірісте <code>W<sub>xh</sub></code> эмбеддинг кестесі сияқты жұмыс істейді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="hout ehy why ysum yout" data-focus="why ysum yout">
      <div class="step-kicker">3-қадам · шығыс қабаты</div>
      <h4>Өлшемі H жадтан өлшемі O жауапқа</h4>
      <p>
        Жасырын күй ішкі көрініс қызметін атқарады, оның <code>H</code> өлшемін инженер таңдайды. Жауапты керек форматта алу үшін үстіне пішіні <code>[H, O]</code> болатын тағы бір <code>W<sub>hy</sub></code> матрицасы қойылады. Тілдік модельде <code>O</code> сөздік өлшеміне тең, ал үстіне softmax қосылады.
      </p>
      <div class="math-display" data-tex="y_t = f\left(h_t W_{hy} + b_y\right)"></div>
      <p>
        <code>W<sub>hy</sub></code> тек <code>h<sub>t</sub></code>-ге қарайды. Тізбектің бүкіл тарихы осы <code>H</code> санға алдын ала жиналып қоюы керек.
      </p>
    </div>
    <div class="step-panel" data-on="xin hout yout prob" data-focus="prob">
      <div class="step-kicker">4-қадам · не жетпейді</div>
      <h4>Мұндай желінің жады жоқ</h4>
      <p>
        Осы схемаға токендерді кезекпен берсек, <code>T</code> тәуелсіз болжам шығады. Бірдей кіріс оған дейін не болғанына қарамастан әрдайым бірдей шығыс береді.
      </p>
      <div class="callout-red">
        <strong>Не бұзылады:</strong> сөйлем басындағы «he» мен «she» соңындағы етістікті таңдауға әсер етпейді; жабылатын жақша ашылған жақша туралы білмейді; «емес» болымсыздығы өзінен бұрын қандай сөз тұрғанын білмейді. Жады жоқ желі мұндай есептерді шеше алмайды.
      </div>
    </div>
    <div class="step-panel" data-on="xin hout hprev" data-focus="hprev">
      <div class="step-kicker">5-қадам · кірістердің екінші қатары</div>
      <h4>Алдыңғы күй тағы бір кіріс ретінде беріледі</h4>
      <p>
        Сол жаққа екінші баған қосамыз: осы ұяшықтың өзі алдыңғы қадамда шығарған <code>h<sub>t−1</sub></code> векторы. Оның ұзындығы <code>H</code>, өйткені бұл ұяшықтың өзінің өткен шығысы.
      </p>
      <p>
        Ең бірінші қадамда алдыңғы күй әлі жоқ, сондықтан <code>h<sub>0</sub> = 0</code> деп алады. Кейде оны үйретілетін параметр етеді, бірақ әдетте нөлдік вектор алынады.
      </p>
    </div>
    <div class="step-panel" data-on="xin hprev ehh whh hsum hout" data-focus="whh ehh">
      <div class="step-kicker">6-қадам · жад салмақтары</div>
      <h4><span class="math-inline" data-tex="W_{hh}"></span> нені есте сақтауды шешеді</h4>
      <p>
        Кірістердің екінші қатарының пішіні <code>[H, H]</code> болатын өз <code>W<sub>hh</sub></code> салмақ матрицасы бар: ол <code>H</code> сан қабылдап, сол қосқыштарға <code>H</code> сан береді. Ескі күйдің жаңа ақпаратпен қалай араласатынын осы матрица анықтайды.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бүкіл жолда сол бір деректер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="h_1=(0.537,\,-0.462),\quad W_{hh}=\begin{pmatrix}0.4&amp;-0.2\\0.1&amp;0.5\end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтиже</span>
            <div class="math-display worked-math" data-tex="h_1 W_{hh} = (0.1686,\; -0.3385)"></div>
          </div>
        </div>
        <div class="worked-trace">
          <div class="worked-trace-title">Көбейтуді ашып жазамыз</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">1-шығыс</div>
            <div class="math-display worked-trace-math" data-tex="0.537\cdot0.4 + (-0.462)\cdot0.1 = 0.1686"></div>
            <div class="worked-trace-note">W<sub>hh</sub> матрицасының бірінші бағаны бүкіл күйді бір санға жинайды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">2-шығыс</div>
            <div class="math-display worked-trace-math" data-tex="0.537\cdot(-0.2) + (-0.462)\cdot0.5 = -0.3385"></div>
            <div class="worked-trace-note">екінші баған сол сандардың өз, тәуелсіз комбинациясын береді</div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> жад көшірілмейді, қайта есептеледі: жаңа күйдің әр координатасы ескі күйдің барлық координатасына тәуелді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hprev ehh whh hsum hout ehy why ysum yout" data-focus="hsum">
      <div class="step-kicker">7-қадам · ұяшық формуласы</div>
      <h4>Екі кіріс бір қосқышта түйіседі</h4>
      <p>
        Қосқыш қосылғыштың қайдан келгенін ажыратпайды. Ол ағымдағы токеннің үлесін, алдыңғы күйдің үлесін және ығысуды қосып, содан кейін активацияны қолданады. Vanilla RNN ұяшығы толығымен осылай құрылған.
      </p>
      <div class="math-display" data-tex="h_t = \tanh\left(x_t W_{xh} + h_{t-1} W_{hh} + b_h\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бүкіл жолда сол бір деректер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="x_2 W_{xh}=(0.2,\,0.9),\;\; h_1 W_{hh}=(0.1686,\,-0.3385),\;\; b_h=(0.1,\,-0.1)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтиже</span>
            <div class="math-display worked-math" data-tex="\begin{gathered}h_2=\tanh(0.4686,\;0.4615)\\=(0.4371,\;0.4313)\end{gathered}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <code>h₂</code> күйінде екі токен де, <code>&lt;BOS&gt;</code> пен <code>you</code>, араласып тұр. Жад деген осы.</p>
      </div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hprev ehh whh hsum hout ehy why ysum yout loop" data-focus="loop">
      <div class="step-kicker">8-қадам · циклді тұйықтау</div>
      <h4>Қадамның шығысы келесі қадамның кірісіне айналады</h4><div class="math-display" data-tex="\begin{gathered}[B,H]=[B,E]\,[E,H]+[B,H]\,[H,H]+[B,H]\\{}[B,O]=[B,H]\,[H,O]+[B,O]\end{gathered}"></div>
      <p>
        Бұл схеманы екі толық байланысқан қабаттан тек үзік көрсеткі ерекшелейді. <code>h<sub>t</sub></code> мәні қадамнан кейін тасталмайды, <code>h<sub>t−1</sub></code> рөлінде сол ұяшыққа қайтады.
      </p>
      <p>
        Барлық тензордың пішіні кәдімгі желідегідей қалады: екі салмақ матрицасы да <code>[B, H]</code> нәтижесін береді, сондықтан көбейтінділерді тікелей қосуға болады.
      </p>
      <table class="shape-table">
        <tr><th>Объект</th><th>Пішіні</th><th>Мысалда</th></tr>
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
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> RNN ұяшығы бір емес, екі кірісі бар сызықтық қабатқа тең. Ондағы нейрон кәдімгідей, ал екінші кіріс қызметін қабаттың алдыңғы қадамдағы өз шығысы атқарады.
</div>

---



### Толық байланысқан қабаттан рекуррентті ұяшыққа

<p>
  Сол идея бір схемада: кәдімгі толық байланысқан қабат, кірісіне алдыңғы тактінің жады қосылған RNN ұяшығы және мақаладағы мысалдың үш тактісіне жайылған сол ұяшық.
</p>

<div class="stage-figure" style="margin-bottom:1.4em"><svg id="fig-cell" class="rnn-svg" viewBox="0 0 960 410" role="img" aria-label="Толық байланысқан қабат, жад ілмегі бар RNN ұяшығы және оның үш тактіге жайылуы"><style>#fig-cell text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fa-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="fa-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="fa-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker><marker id="fa-R" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="10" refY="7" orient="auto"><path d="M0,0 L14,7 L0,14 Z" fill="#C30B0A"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">Толық байланысқан қабаттан RNN ұяшығына және оның жайылуына</text><text x="30" y="56" text-anchor="start" class="v-small">Көк: деректер, сары: үйретілетін амал, жасыл: шығыс. Үзік сызық: келесі тактіге өтетін жад.</text><path d="M232 84 V352" class="thin" stroke-dasharray="3 4"/><path d="M502 84 V352" class="thin" stroke-dasharray="3 4"/><text x="30" y="96" text-anchor="start" class="v-small" font-weight="700">1 · толық байланысқан қабат</text><text x="250" y="96" text-anchor="start" class="v-small" font-weight="700">2 · RNN ұяшығы</text><text x="520" y="96" text-anchor="start" class="v-small" font-weight="700">3 · сол ұяшық үш тактіде</text><rect x="82" y="118" width="90" height="36" rx="10" class="box-green"/><foreignObject x="82" y="119" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="y"></div></foreignObject><path d="M127 208 L127 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="57" y="208" width="140" height="70" rx="10" class="box-yellow"/><foreignObject x="57" y="210" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="W,\ b"></div></foreignObject><foreignObject x="57" y="240" width="140" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="xW+b"></div></foreignObject><path d="M127 316 L127 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="82" y="316" width="90" height="34" rx="10" class="box-blue"/><foreignObject x="82" y="316" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:400" data-tex="x"></div></foreignObject><rect x="305" y="118" width="90" height="36" rx="10" class="box-green"/><foreignObject x="305" y="119" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="y_t"></div></foreignObject><path d="M350 208 L350 157" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="354" y="164" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{hy},\ b_y"></div></foreignObject><rect x="275" y="208" width="150" height="70" rx="10" class="box-yellow"/><foreignObject x="275" y="210" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="275" y="240" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_t"></div></foreignObject><path d="M425 226 H462 V262 H429" fill="none" stroke="#C29E08" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#fa-y)"/><foreignObject x="442" y="278" width="64" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#8C7106;font-weight:400" data-tex="h_t\to h_{t-1}"></div></foreignObject><path d="M350 316 L350 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="305" y="316" width="90" height="34" rx="10" class="box-blue"/><foreignObject x="305" y="316" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:400" data-tex="x_t"></div></foreignObject><rect x="555" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="555" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_1"></div></foreignObject><path d="M590 208 L590 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="540" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="590" y="228" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="540" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M590 316 L590 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="535" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="535" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><rect x="695" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="695" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_2"></div></foreignObject><path d="M730 208 L730 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="680" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="730" y="228" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="680" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M730 316 L730 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="675" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="675" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><rect x="835" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="835" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_3"></div></foreignObject><path d="M870 208 L870 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="820" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="870" y="228" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="820" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M870 316 L870 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="815" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="815" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M512 243 L538 243" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="506" y="210" width="34" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M640 243 L678 243" class="edge-green" marker-end="url(#fa-g)"/><path d="M780 243 L818 243" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="651" y="210" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><foreignObject x="791" y="210" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><foreignObject x="30" y="368" width="194" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y=f\left(xW+b\right)"></div></foreignObject><foreignObject x="240" y="368" width="256" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right)"></div></foreignObject><foreignObject x="512" y="368" width="430" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:400"><span>барлық тактіде бірдей <span data-tex="W_{xh},\ W_{hh},\ b_h,\ W_{hy},\ b_y"></span></span></div></foreignObject></svg></div>

<p>
  Толық байланысқан қабаттың жады жоқ: <span class="math-inline" data-tex="x"></span> кірісі келді, қабат <span class="math-inline" data-tex="y=f(xW+b)"></span> есептеді, содан кейін бұл кіріс туралы ештеңе есінде қалмайды. RNN ұяшығының кірісі екеу: <span class="math-inline" data-tex="x_t"></span> токені және алдыңғы тактінің <span class="math-inline" data-tex="h_{t-1}"></span> күйі. Олардан ұяшық жаңа <span class="math-inline" data-tex="h_t"></span> күйін құрайды, ал <span class="math-inline" data-tex="W_{hy},\ b_y"></span> параметрлері бар шығыс қабаты <span class="math-inline" data-tex="h_t"></span> күйін <span class="math-inline" data-tex="y_t"></span> шығысына айналдырады. Екінші панельдегі үзік ілмек <span class="math-inline" data-tex="h_t"></span> келесі тактіде <span class="math-inline" data-tex="h_{t-1}"></span> болатынын көрсетеді.
</p>

<p>
  Үшінші панельде уақыт бойынша жайылған сол ілмек бейнеленген. Бірінші тактіде ұяшық <span class="math-inline" data-tex="x_1"></span> (&lt;BOS&gt; токені) мен <span class="math-inline" data-tex="h_0=0"></span> алады, екіншісінде <span class="math-inline" data-tex="x_2"></span> (you) мен <span class="math-inline" data-tex="h_1"></span>, үшіншісінде <span class="math-inline" data-tex="x_3"></span> (will) мен <span class="math-inline" data-tex="h_2"></span>. Сондықтан <span class="math-inline" data-tex="h_3"></span> үш токеннің бәріне тәуелді: <span class="math-inline" data-tex="x_3"></span> кірісіне тікелей, <span class="math-inline" data-tex="x_2"></span> кірісіне <span class="math-inline" data-tex="h_2"></span> арқылы, <span class="math-inline" data-tex="x_1"></span> кірісіне <span class="math-inline" data-tex="h_1\to h_2\to h_3"></span> тізбегі арқылы.
</p>

<p>
  Бұл кезде матрицалар көбейген жоқ: барлық тактіде сол бір <span class="math-inline" data-tex="W_{xh}"></span>, <span class="math-inline" data-tex="W_{hh}"></span>, <span class="math-inline" data-tex="b_h"></span>, <span class="math-inline" data-tex="W_{hy}"></span>, <span class="math-inline" data-tex="b_y"></span> жұмыс істейді. Жайылған схема үш түрлі қабатты емес, <code>for t in range(T)</code> циклін бейнелейді. Оқыту үшін бұдан мынадай салдар шығады: әр параметр <span class="math-inline" data-tex="T"></span> рет қолданылған, сондықтан оның градиенті <span class="math-inline" data-tex="T"></span> үлестің қосындысы болады.
</p>

### Рекуррентті желілердің түрлері: кіріс қайда, жауап қайда

<p>
  Бір ұяшық әртүрлі есепті шешеді. Тек қай тактілерде кіріс берілетіні және қай тактілерде жауап алынатыны өзгереді. Қатенің қай жерде есептелетіні осыған байланысты, сондықтан 3-бөлімге дейін бес схеманы талдап, мақаладағы мысал қолданатын схеманы таңдаймыз.
</p>

<div class="stage" id="stageRnnTypes" tabindex="0" aria-label="Рекуррентті желінің бес схемасы">
  <div class="stage-figure"><svg id="fig-types" class="rnn-svg" viewBox="0 0 960 520" role="img" aria-label="Рекуррентті желінің бес схемасы: кіріс қайда және жауап қай тактілерде алынады"><style>#fig-types text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ty-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="ty-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="ty-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">Кіріс қайда, жауап қайда: рекуррентті желінің бес схемасы</text><text x="30" y="56" text-anchor="start" class="v-small">Көк: кіріс, сары: ұяшық, жасыл: шығыс, қызыл: қате. Үзік сызықты кіріс: желі өзінің алдыңғы жауабын алады.</text><text x="24" y="154" text-anchor="start" class="v-small">қате</text><text x="24" y="218" text-anchor="start" class="v-small">шығыс</text><text x="24" y="310" text-anchor="start" class="v-small">ұяшық</text><text x="24" y="414" text-anchor="start" class="v-small">кіріс</text><rect x="30" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="182" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="334" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="486" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="638" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="790" y="72" width="140" height="30" rx="15" class="formula-bg"/><g data-key="c1" data-only="1"><rect x="30" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c2" data-only="1"><rect x="182" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c3" data-only="1"><rect x="334" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c4" data-only="1"><rect x="486" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c5" data-only="1"><rect x="638" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c6" data-only="1"><rect x="790" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><text x="100.0" y="92" text-anchor="middle" class="v-lbl13">one-to-one</text><text x="252.0" y="92" text-anchor="middle" class="v-lbl13">many-to-one</text><text x="404.0" y="92" text-anchor="middle" class="v-lbl13">one-to-many</text><text x="556.0" y="92" text-anchor="middle" class="v-lbl13">many-to-many</text><text x="708.0" y="92" text-anchor="middle" class="v-lbl13">seq2seq</text><text x="860.0" y="92" text-anchor="middle" class="v-lbl13">біздің мысал</text><g data-key="t1" data-only="1"><rect x="405.0" y="392" width="150" height="34" rx="10" class="box-blue"/><foreignObject x="405.0" y="392" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x"></span> · фото</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="270" width="150" height="70" rx="10" class="box-yellow"/><foreignObject x="405.0" y="288" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="W,\ b"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="196" width="150" height="34" rx="10" class="box-green"/><foreignObject x="405.0" y="196" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y"></span> · мысық</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="132" width="150" height="34" rx="10" class="box-red"/><foreignObject x="405.0" y="132" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Мысал: фото → класс. Бір кіріс, бір жауап, бір қате. Жад жоқ: бұл кәдімгі толық байланысқан желі.</span></div></foreignObject></g><g data-key="t2" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · фильм</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><text x="300" y="218" text-anchor="middle" class="v-small">шығыс алынбайды</text><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · өте</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><text x="480" y="218" text-anchor="middle" class="v-small">шығыс алынбайды</text><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · жақсы</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y"></span> · позитив</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Мысал: «фильм өте жақсы» пікірі → позитив. Жауап біреу, соңғы <span data-tex="h_3"></span> күйінен алынады.</span></div></foreignObject></g><g data-key="t3" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x"></span> · фото</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · мысық</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="\hat y_1"></span></span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · ұйқыда</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="\hat y_2"></span></span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · &lt;EOS&gt;</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Мысал: фото → «мысық ұйқыда» деген жазу. Шығарылған әр сөз келесі тактінің кірісіне барады.</span></div></foreignObject></g><g data-key="t4" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · мысық</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · зат ес.</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · кеше</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · үстеу</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · ұйықтады</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · етістік</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Мысал: сөз таптарын белгілеу. Әр кіріс токенінің өз жауабы мен өз қатесі бар.</span></div></foreignObject></g><g data-key="t5" data-only="1"><rect x="113.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="113.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · мен</span></div></foreignObject><path d="M165 392 L165 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="113.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="165" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="113.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><text x="165" y="218" text-anchor="middle" class="v-small">шығыс алынбайды</text><rect x="239.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="239.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · мысықты</span></div></foreignObject><path d="M291 392 L291 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="239.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="291" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="239.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><text x="291" y="218" text-anchor="middle" class="v-small">шығыс алынбайды</text><rect x="365.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="365.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · сүйемін</span></div></foreignObject><path d="M417 392 L417 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="365.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="417" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="365.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><text x="417" y="218" text-anchor="middle" class="v-small">шығыс алынбайды</text><rect x="491.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="491.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>&lt;BOS&gt;</span></div></foreignObject><path d="M543 392 L543 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="543" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="491.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_1"></div></foreignObject><path d="M543 270 L543 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="491.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · I</span></div></foreignObject><path d="M543 196 L543 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="491.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="617.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="617.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>I</span></div></foreignObject><path d="M669 392 L669 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="669" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="617.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_2"></div></foreignObject><path d="M669 270 L669 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="617.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · love</span></div></foreignObject><path d="M669 196 L669 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="617.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="743.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="743.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>love</span></div></foreignObject><path d="M795 392 L795 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="795" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="743.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_3"></div></foreignObject><path d="M795 270 L795 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="743.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · cats</span></div></foreignObject><path d="M795 196 L795 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="743.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M69.0 305 L111.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="67.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M217.0 305 L237.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M343.0 305 L363.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M469.0 305 L489.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M595.0 305 L615.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M721.0 305 L741.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M113 446 H459" class="thin"/><path d="M491 446 H847" class="thin"/><text x="286" y="464" text-anchor="middle" class="v-small">энкодер сөйлемді оқиды</text><text x="669" y="464" text-anchor="middle" class="v-small">декодер аударманы жазады</text><foreignObject x="440.0" y="236" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:400" data-tex="s_0=h_3"></div></foreignObject><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Мысал: «мен мысықты сүйемін» → «I love cats» аудармасы. Кіріс пен шығыстың ұзындығы әртүрлі бола алады.</span></div></foreignObject></g><g data-key="t6" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · you</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · will</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · pass</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Біздің мысал: әр тактіде келесі токенді болжаймыз, <span data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></span>.</span></div></foreignObject></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="c1 t1" data-focus="c1"><div class="step-kicker">1-қадам · one-to-one</div><h4>Бір → бір: бастапқы нүкте</h4><p>Алдыңғы мақалалардағы кәдімгі толық байланысқан желі: бір кіріс <span class="math-inline" data-tex="x"></span>, бір жауап <span class="math-inline" data-tex="\hat y"></span>, бір қате. Кірісте рет жоқ, сондықтан жасырын күй керек емес. Қалған схемалардың одан екі айырмашылығы бар: желі кірісті неше такт оқиды және жауап қай тактілерде алынады.</p><div class="math-display" data-tex="\hat y=\operatorname{softmax}(xW+b),\qquad \mathcal L=-\ln\hat y[\text{нысана}]"></div></div>
    <div class="step-panel" data-on="c2 t2" data-focus="c2"><div class="step-kicker">2-қадам · many-to-one</div><h4>Көп → бір: бәрін оқып, бір рет жауап беру</h4><p>Ұяшық пікірді токен-токенімен оқиды, алғашқы тактілердің шығыстары қолданылмайды. Жауап тек бүкіл пікірді көрген соңғы <span class="math-inline" data-tex="h_T"></span> күйінен құрылады. Мәтінді классификациялау осылай шешіледі: тональдік, спам.</p><div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right),\ \ t=1,\dots,T"></div><div class="math-display" data-tex="\hat y=\operatorname{softmax}\left(h_TW_{hy}+b_y\right),\qquad \mathcal L=-\ln\hat y[\text{нысана}]"></div><p>Қате біреу, ол соңғы тактіде. Бірінші токендегі салмақтарға жету үшін оның градиенті барлық <span class="math-inline" data-tex="T"></span> ұяшық арқылы артқа өтеді.</p></div>
    <div class="step-panel" data-on="c3 t3" data-focus="c3"><div class="step-kicker">3-қадам · one-to-many</div><h4>Бір → көп: бір вектордан тізбекке</h4><p>Кіріс біреу: мысалы, бірінші тактіде сурет белгілерінің векторы беріледі. Әрі қарай желі суреттің жазуын құрайды: әр тактіде бір сөз шығарады, ал бұл сөз келесі тактінің кірісіне айналады (үзік сызықты блоктар). Генерация &lt;EOS&gt; токенінде тоқтайды. Оқыту кезінде кіріске әдетте желі шығарған сөз емес, дұрыс алдыңғы сөз беріледі: сонда бір тактінің қатесі кейінгілердің бәрін бұзбайды.</p><div class="math-display" data-tex="x_t=\hat y_{t-1}\ \ (t\ge 2),\qquad \mathcal L=\frac1T\sum_{t=1}^{T}\mathcal L_t"></div></div>
    <div class="step-panel" data-on="c4 t4" data-focus="c4"><div class="step-kicker">4-қадам · many-to-many</div><h4>Көп → көп: әр тактіде жауап</h4><p>Әр кіріс токені бірден өз жауабын алады: сөз табы, атаулы мәннің түрі. <span class="math-inline" data-tex="t"></span> тактісіндегі жауап <span class="math-inline" data-tex="h_t"></span> күйінен құрылады, ал <span class="math-inline" data-tex="h_t"></span> тек біріншіден <span class="math-inline" data-tex="t"></span>-ге дейінгі токендерді көрген. Әр тактіде өз қатесі бар, қорытынды олардың орташасына тең.</p><div class="math-display" data-tex="\hat y_t=\operatorname{softmax}\left(h_tW_{hy}+b_y\right),\qquad \mathcal L=\frac1T\sum_{t=1}^{T}\left(-\ln\hat y_t[\text{нысана}_t]\right)"></div></div>
    <div class="step-panel" data-on="c5 t5" data-focus="c5"><div class="step-kicker">5-қадам · seq2seq</div><h4>Энкодер және декодер</h4><p>Қатарынан екі RNN. Энкодер бүкіл сөйлемді шығыссыз оқиды, бұл «көп → бір» схемасындағыдай. Оның соңғы күйі декодердің бастапқы жадына айналады. Декодер &lt;BOS&gt; токенінен бастап, «бір → көп» схемасындағыдай аударманы сөзбе-сөз жазып шығады. Қателер тек декодер тактілерінде болады, кіріс пен шығыстың ұзындығы әртүрлі бола алады: кірісте үш сөз, шығыста қанша болса да. Екі желінің салмақтары әдетте бөлек.</p><div class="math-display" data-tex="s_0=h_T^{\text{enc}},\qquad \mathcal L=\frac1{T'}\sum_{t=1}^{T'}\mathcal L_t"></div></div>
    <div class="step-panel" data-on="c6 t6" data-focus="c6"><div class="step-kicker">6-қадам · біздің мысал</div><h4>Әрі қарай «көп → көп» схемасын есептейміз</h4><p>Мақаладағы мысал тілдік модель сияқты құрылған: кіріске &lt;BOS&gt; you will беріледі, ал нысаналар бір такт алға жылжыған: you will pass. Бұл 4-қадамдағы схема: әр тактіде жауап пен қате бар, қорытынды үш қатенің орташасына тең.</p><div class="math-display" data-tex="\text{нысана}_t=x_{t+1}\ \ (\text{нысана}_3=\text{pass}),\qquad \mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></div><p>Осының салдарынан 4-бөлімде әр <span class="math-inline" data-tex="h_t"></span> күйінің градиенті екі көзден келеді: өзінің <span class="math-inline" data-tex="\mathcal L_t"></span> қатесінен және келесі тактіден. Ал оқытылған модель мәтін генерациялағанда, шығарылған токен 3-қадамдағыдай келесі тактінің кірісіне беріледі.</p></div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

---

## 3-бөлім. Тізбектегі қате

<p>
  Толық байланысқан желіде loss бір рет есептелетін: бір болжам, бір қате. RNN-де болжам саны <code>T</code> болуы мүмкін, олардың нешеуі шығын функциясына кіретініне есептің бүкіл түрі байланысты.
</p>

<p>
  Біз many-to-many схемасын талдаймыз (жоғарыдағы көріністің соңғы қадамы): әр қадамда шығыс бар, нысана келесі токен болады. Қадамның қатесі стандартты кросс-энтропиямен есептеледі, ал <code>y<sub>t</sub></code> one-hot вектор болғандықтан, скаляр көбейтінді болжамнан керек координатаны таңдап алады.
</p>

<div class="math-display" data-tex="\mathcal{L}\left(\hat{y}_1,\dots,\hat{y}_T\right) = -\frac{1}{B}\sum_{n=1}^{B}\Big(\log\left(y_1 \cdot \hat{y}_1\right) + \dots + \log\left(y_T \cdot \hat{y}_T\right)\Big)"></div>

<p>
  <code>B</code>-ға (көбіне <code>T</code>-ға да) бөлу мынаған керек: онсыз градиенттің шамасы батч өлшеміне тәуелді болып, таңдалған learning rate батч өлшемі өзгергенде жарамай қалар еді.
</p>

<p>
  Бір қадамның ішінде бұл классификациядағы кросс-энтропияның дәл өзі: бүкіл үлестірімнен дұрыс токеннің ықтималдығы алынады, одан минус логарифм есептеледі. Осы ықтималдықты жылжытып, қадам қатесі мен бүкіл тізбек қатесінің қалай өзгеретінін қараңыз.
</p>

<div class="slider-stage" id="stageCE" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnCE" viewBox="0 0 680 420" role="img" aria-label="Дұрыс токен ықтималдығының минус логарифмінің қисығы">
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
<text x="648" y="410" text-anchor="end" class="rn-cap">дұрыс токеннің ықтималдығы</text>
<text x="92" y="46" class="rn-cap">қадам қатесі</text>
<path id="rnCECurve" fill="none" stroke="#C30B0A" stroke-width="4" stroke-linecap="round"></path>
<line id="rnCEGuide" x1="355" y1="360" x2="355" y2="210" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"></line>
<circle id="rnCEDot" cx="355" cy="210" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"></circle>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnCERange">1-қадамдағы нысана ықтималдығы</label>
<input id="rnCERange" type="range" min="0.02" max="0.98" step="0.005" value="0.145">
<div id="rnCEP" class="live-number">0.145</div>
<div class="live-caption">модель дұрыс токенге қанша бергені</div>
<div id="rnCEStep" class="live-number" style="color:#A30908">1.931</div>
<div class="live-caption">қадам қатесі <code>L_1 = −log p</code></div>
<div id="rnCETotal" class="live-number small" style="color:#A30908">1.521</div>
<div class="live-caption">тізбек қатесі; 2 және 3-қадамдар мысалдағыдай қалдырылған</div>
</div>
</div>
</div>
<p class="stage-hint">Сенімді түрде қателескен жалғыз қадам бүкіл сөйлемнің орташасын көтереді, сондықтан бір нашар такт ұзын тізбектің loss мәнінде де байқалады.</p>

<div class="callout-red">
  <strong>Айыппұлдың асимметриясы.</strong> 0.9 бен 0.7 арасындағы айырма шамамен 0.25 тұрады, ал 0.1 мен 0.02 арасындағысы бір жарымнан асады. Кросс-энтропия дұрыс жауапқа деген қосымша сенімді марапаттамайды дерлік, бірақ қате жауапқа деген сенімді қатты жазалайды.
</div>

<div class="callout-yellow">
  <strong>Padding туралы.</strong> Батчтағы тізбектердің ұзындығы әдетте әртүрлі, қысқалары қызметтік <code>&lt;PAD&gt;</code> токенімен толтырылады. Бұл позициялардағы қатені маскамен нөлге айналдыру керек, әйтпесе модель толтырғышты болжауды үйренеді. PyTorch-та бұл үшін <code>CrossEntropyLoss</code> ішінде <code>ignore_index</code> бар.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> RNN-нің loss мәні қадамдар бойынша кәдімгі loss мәндерінің қосындысына тең: кросс-энтропия әр қадамда бөлек есептеліп, нәтижелер қосылады. RNN-нің ерекшелігі тек осы қосындының градиенті уақыт бойынша артқа қалай өтетінінде.
</div>

---

### Forward-ты қолмен есептеу: бүкіл сөйлем сандармен

<p>
  Осыған дейін ұяшық, жайылған желі және loss тек схема түрінде болды. Енді мақаладағы мысалды толық өткіземіз: алдымен әр амал жалпы түрде, содан кейін сол тізбек матрица элементтері бойынша (бір жол бір тактіге сәйкес), соңында <span class="math-inline" data-tex="\mathcal L = 1{,}5192"></span> мәніне дейін нақты сандармен.
</p>

### Қолмен есептеуге болатын желі

<p>
  Мысалды еске түсірейік. Сөздікте төрт токен бар: &lt;BOS&gt;, you, will, pass. Әр токен ұзындығы 4 болатын one-hot жолымен жазылған. Кіріске &lt;BOS&gt; you will сөйлемін беріп, әр тактіде келесі токенді болжауды сұраймыз: you, will, pass. Бір тактіде төрт амал бар: ұяшық токен үлесі мен жад үлесін қосып, қосындыны tanh арқылы қысады, шығыс қабаты күйді төрт логитке айналдырады, softmax логиттерді ықтималдықтарға айналдырады, ал cross-entropy тактінің қатесін береді. Үш тактінің қателері орташаланады.
</p>
<div class="math-display" data-tex="h_0=0\;\xrightarrow{\;x_1\;}\;h_1\;\xrightarrow{\;x_2\;}\;h_2\;\xrightarrow{\;x_3\;}\;h_3,\qquad h_t\;\xrightarrow{\;W_{hy},\,b_y\;}\;z_t\in\mathbb{R}^{4}\;\to\;\hat y_t,\ \mathcal L_t\;\to\;\mathcal L"></div>

<div class="stage" id="stageArch" tabindex="0" aria-label="Шағын рекуррентті желінің архитектурасы">
  <div class="stage-figure">
<svg id="ar-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Жайылған RNN: бір блоктың үш тактісі">
<style>#ar-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ar-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Бір блок, үш қолдану: параметрлер тек сарыда</text>
<text x="30" y="56" text-anchor="start" class="v-small">Көк: деректер, сары: үйретілетін амал, жасыл: ықтималдықтар, қызыл: қате.</text>
<g data-key="ar-x"><text x="24" y="482" text-anchor="start" class="v-small">кіріс</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="164.6" y="460.0" width="111" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS></span></div></foreignObject><path d="M220 460 L220 425" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="423.3" y="460.0" width="93" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M470 460 L470 425" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="668.9" y="460.0" width="102" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M720 460 L720 425" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-c"><text x="24" y="350" text-anchor="start" class="v-small">ұяшық</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="134.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="155.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="384.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="405.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="634.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="655.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject></g>
<g data-key="ar-h"><path d="M40 379 L133 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="49.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M305 379 L383 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="323.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1}"></div></foreignObject><path d="M555 379 L633 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="573.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2}"></div></foreignObject><path d="M805 379 L900 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="831.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<g data-key="ar-w"><rect x="140" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><foreignObject x="24.0" y="509.3" width="733" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8C7106;font-weight:400" data-tex="\text{барлық тактіде бірдей}\ W_{xh},\ W_{hh},\ b_{h}\ \text{және}\ W_{hy},\ b_{y}\text{:}\ 26\ \text{параметр, ұзындық кез келген}\ T"></div></foreignObject></g>
<g data-key="ar-f"><text x="24" y="291" text-anchor="start" class="v-small">шығыс</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="139.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><path d="M220 336 L220 309" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="389.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><path d="M470 336 L470 309" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="639.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><path d="M720 336 L720 309" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="143.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><path d="M220 266 L220 241" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="393.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><path d="M470 266 L470 241" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="643.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><path d="M720 266 L720 241" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-l"><text x="24" y="164" text-anchor="start" class="v-small">қате</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · нысана you</span></div></foreignObject><path d="M220 204 L220 179" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · нысана will</span></div></foreignObject><path d="M470 204 L470 179" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · нысана pass</span></div></foreignObject><path d="M720 204 L720 179" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-L"><text x="24" y="101" text-anchor="start" class="v-small">нәтиже</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="375.5" y="79.0" width="189" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M220 142 L410 116" class="thin"/><path d="M470 142 L470 116" class="thin"/><path d="M720 142 L530 116" class="thin"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ar-x" data-focus="ar-x"><div class="step-kicker">1-қадам · кіріс</div><h4>Үш токен, үш one-hot жолы</h4><p>Кірісте &lt;BOS&gt; you will сөйлемі тұр. Әр токен ұзындығы 4 болатын <span class="math-inline" data-tex="x_t"></span> жолына айналады, сөздіктегі нөмірінің орнында бір тұрады. Басқа деректер жоқ: қалғанын желі осы жолдар мен өз салмақтарынан есептейді.</p></div>
    <div class="step-panel" data-on="ar-x ar-c" data-focus="ar-c"><div class="step-kicker">2-қадам · ұяшық</div><h4>Қосқыш және tanh</h4><div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right),\qquad h_0=0"></div><p>Ұяшық <span class="math-inline" data-tex="x_tW_{xh}"></span> токен үлесін, <span class="math-inline" data-tex="h_{t-1}W_{hh}"></span> жад үлесін және <span class="math-inline" data-tex="b_h"></span> ығысуын қосады, содан кейін қосындыны tanh арқылы қысады. Шығыстағы <span class="math-inline" data-tex="h_t"></span> небәрі екі сан. Блокта 14 параметр бар: <span class="math-inline" data-tex="W_{xh}"></span> 4×2, <span class="math-inline" data-tex="W_{hh}"></span> 2×2 және <span class="math-inline" data-tex="b_h"></span>.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-h ar-w" data-focus="ar-h ar-w"><div class="step-kicker">3-қадам · жайылу</div><h4>Бір блок, үш қолдану</h4><p>Көлденең көрсеткілер күйді әрі қарай береді: <span class="math-inline" data-tex="h_{t-1}"></span> есептелмейінше, <span class="math-inline" data-tex="h_t"></span> мәнін есептеу мүмкін емес. Үш сары тіктөртбұрыш үш рет салынған бір блокты көрсетеді; үзік сызық ортақ салмақтарды белгілейді.</p></div>
    <div class="step-panel" data-on="ar-c ar-h ar-w ar-f" data-focus="ar-f"><div class="step-kicker">4-қадам · шығыс қабаты</div><h4>Жадтың екі саны → төрт логит</h4><p>Әр тактіде <span class="math-inline" data-tex="z_t=h_tW_{hy}+b_y"></span>. Шығыс қабаты уақыт туралы да, тарих туралы да білмейді: ол тек <span class="math-inline" data-tex="h_t"></span> күйін көреді. Мұнда тағы 12 параметр бар, олар да барлық тактіге ортақ.</p></div>
    <div class="step-panel" data-on="ar-f ar-s" data-focus="ar-s"><div class="step-kicker">5-қадам · softmax</div><h4>Логиттер → сөздік бойынша үлестірім</h4><div class="math-display" data-tex="\hat y_t=\operatorname{softmax}(z_t)"></div><p>Экспонента мен нормалау төрт логитті <span class="math-inline" data-tex="\hat y_t"></span> ықтималдықтарына айналдырады. Дұрыс токендердің, яғни you, will, pass, нөмірлері нөлден санағанда 1, 2, 3.</p></div>
    <div class="step-panel" data-on="ar-s ar-l" data-focus="ar-l"><div class="step-kicker">6-қадам · тактінің қатесі</div><h4>Әр тактіде өз cross-entropy мәні бар</h4><div class="math-display" data-tex="\mathcal L_t=-\ln\hat y_t[\text{нысана}_t]"></div><p><span class="math-inline" data-tex="\mathcal L_t"></span> қатесі <span class="math-inline" data-tex="\hat y_t"></span> ішіндегі бір ғана санға қарайды: дұрыс токенге берілген ықтималдыққа.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-h ar-w ar-f ar-s ar-l ar-L" data-focus="ar-L"><div class="step-kicker">7-қадам · жалпы қате</div><h4>Бүкіл жайылған желі бір санға келеді</h4><div class="math-display" data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></div><p>Үш қате <span class="math-inline" data-tex="\mathcal L"></span> скалярына орташаланады. Барлық 26 параметр бойынша туындылар осы саннан алынады, әр параметр <span class="math-inline" data-tex="\mathcal L"></span> ішіне үш рет, әр тактіде бір реттен кіреді.</p></div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, көрсеткі пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Жиырма алты параметр, үш қолдану.</strong> Ұяшықта 14 параметр, шығыс қабатында 12 параметр бар; tanh, softmax және cross-entropy оқытылмайды. Ұзындығы 3 не 300 болатын сөйлемді жайсаңыз да, параметр саны сол күйі қалады. Әрі қарай сөйлемді бүкіл тізбектен өткізіп, градиентті уақыт бойынша кері қайтарамыз.
</div>


### Формулалардағы forward

<p>
  Алдымен әр амалдың сансыз жалпы түрі. Ұяшық екі кіріске сызықтық амал жасап, tanh қолданады; шығыс қабаты матрицалық көбейту жасайды; softmax пен cross-entropy әр тактінің тізбегін аяқтайды; орташалау тактілерді бір санға келтіреді. Мұнда барлық вектор жол түрінде жазылған, сондықтан салмақ матрицалары оң жақта тұрады.
</p>

<div class="stage" id="stageFF" tabindex="0" aria-label="Формулалардағы рекуррентті желінің forward өтуі">
  <div class="stage-figure">
<svg id="ff-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Жайылған RNN: бір блоктың үш тактісі">
<style>#ff-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ff-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Forward: жайылған желідегі әр түйіннің формуласы</text>
<g data-key="ff-x"><text x="24" y="482" text-anchor="start" class="v-small">кіріс</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="164.6" y="460.0" width="111" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS></span></div></foreignObject><path d="M220 460 L220 425" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="423.3" y="460.0" width="93" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M470 460 L470 425" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="668.9" y="460.0" width="102" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M720 460 L720 425" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-c"><text x="24" y="350" text-anchor="start" class="v-small">ұяшық</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="134.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="155.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="384.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="405.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="634.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="655.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject></g>
<g data-key="ff-h"><path d="M40 379 L133 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="49.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M305 379 L383 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="323.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1}"></div></foreignObject><path d="M555 379 L633 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="573.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2}"></div></foreignObject><path d="M805 379 L900 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="831.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<g data-key="ff-w"><rect x="140" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><text x="24" y="530" text-anchor="start" class="v-capy">үзік сызық: ортақ параметрлер, әр тактіде сол бір матрица</text></g>
<g data-key="ff-f"><text x="24" y="291" text-anchor="start" class="v-small">шығыс</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="139.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><path d="M220 336 L220 309" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="389.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><path d="M470 336 L470 309" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="639.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><path d="M720 336 L720 309" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="143.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><path d="M220 266 L220 241" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="393.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><path d="M470 266 L470 241" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="643.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><path d="M720 266 L720 241" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-l"><text x="24" y="164" text-anchor="start" class="v-small">қате</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · нысана you</span></div></foreignObject><path d="M220 204 L220 179" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · нысана will</span></div></foreignObject><path d="M470 204 L470 179" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · нысана pass</span></div></foreignObject><path d="M720 204 L720 179" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-L"><text x="24" y="101" text-anchor="start" class="v-small">нәтиже</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="375.5" y="79.0" width="189" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M220 142 L410 116" class="thin"/><path d="M470 142 L470 116" class="thin"/><path d="M720 142 L530 116" class="thin"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ff-x" data-focus="ff-x"><div class="step-kicker">1-қадам · кіріс пен параметрлер</div><h4>Бір forward кезінде не өзгермейді</h4><div class="math-display" data-fwdf-tex="fx"></div><p>Үш one-hot жолы <span class="math-inline" data-tex="x_t"></span> және параметрлердің бес тензоры. Параметрлер тактінің ішінде де, тактілер арасында да өзгермейді.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-w" data-focus="ff-c"><div class="step-kicker">2-қадам · предактивация</div><h4>Токен үлесі плюс жад үлесі</h4><div class="math-display" data-fwdf-tex="fa"></div><p>One-hot жолын <span class="math-inline" data-tex="W_{xh}"></span> матрицасына көбейту матрицаның нөмірі токенмен бірдей жолын таңдап алады. Бірінші тактіде жад үлесі нөлге тең.</p></div>
    <div class="step-panel" data-on="ff-c ff-h" data-focus="ff-h"><div class="step-kicker">3-қадам · күй</div><h4>tanh және көлденең беру</h4><div class="math-display" data-fwdf-tex="fh"></div><p><span class="math-inline" data-tex="h_t"></span> күйі екі жерге кетеді: жоғары, шығыс қабатына, және оңға, келесі тактінің предактивациясына. tanh функциясының туындысы оның шығысының өзі арқылы өрнектеледі, бұл backward-та керек болады.</p></div>
    <div class="step-panel" data-on="ff-h ff-f" data-focus="ff-f"><div class="step-kicker">4-қадам · шығыс қабаты</div><h4>Күй → логиттер</h4><div class="math-display" data-fwdf-tex="fz"></div><p>Әр тактіде сол бір <span class="math-inline" data-tex="W_{hy},\,b_y"></span> жұбы; екі саннан тұратын <span class="math-inline" data-tex="h_t"></span> жолы төрт логиттен тұратын жолға айналады.</p></div>
    <div class="step-panel" data-on="ff-f ff-s" data-focus="ff-s"><div class="step-kicker">5-қадам · softmax</div><h4>Логиттер → ықтималдықтар</h4><div class="math-display" data-fwdf-tex="fs"></div><p>Тұрақтылық үшін максимумды шегереміз де, экспоненталарды әр тактінің жолында бөлек нормалаймыз.</p></div>
    <div class="step-panel" data-on="ff-s ff-l" data-focus="ff-l"><div class="step-kicker">6-қадам · тактінің қатесі</div><h4>Дұрыс ықтималдықтың логарифмі, минус таңбасымен</h4><div class="math-display" data-fwdf-tex="fl"></div><p>Нысаналар дегеніміз бір позицияға жылжыған сол токендер. Нысананың ықтималдығы бірге неғұрлым жақын болса, тактінің қатесі соғұрлым аз.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-h ff-w ff-f ff-s ff-l ff-L" data-focus="ff-L"><div class="step-kicker">7-қадам · loss</div><h4>Тактілер бойынша орташа</h4><div class="math-display" data-fwdf-tex="fL"></div><p>Орташалау градиент шамасын сөйлем ұзындығынан тәуелсіз етеді: 3 токендік және 300 токендік тізбектер масштабы бірдей қателер береді.</p></div>
  </div>
</div>
<p class="stage-hint">Формулалар жалпы түрде берілген; төменде сол қадамдар нақты сандармен өтеді.</p>

<div class="callout">
  <strong>Тура өту бес формуламен жазылған.</strong> Ұяшық пен шығыс қабатында параметрлері бар сызықтық амалдар бар; tanh, softmax және cross-entropy параметрсіз, өзгермейтін бейсызықтықтар. Backward осы жайылған желіні жоғарыдан төмен және оңнан солға қарай өтеді.
</div>

### Сол forward матрица элементтері бойынша

<p>Сол толық өту, бірақ элементтер бойынша: сандардың орнына <span class="math-inline" data-tex="x_{t,j}"></span>. Барлық такт матрицаларға жиналған, ондағы t жолы блоктың бір қолданылуына сәйкес. Жоғарыда ағымдағы қадам көрінеді; «Келесі» басылғанда келесі матрица қосылады.</p>

<div class="stage" id="stageSF" tabindex="0" aria-label="Сол forward матрица элементтері бойынша">
  <div class="stage-figure">
<svg id="sf-svg" class="rnn-svg" viewBox="0 0 960 510" role="img" aria-label="Элементтер бойынша forward: бүкіл жайылған желі">
<style>#sf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sf-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker><marker id="sf-ary" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C29E08"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="85.7" y="36" text-anchor="middle" font-size="12" fill="#5E5850">X кірісі</text><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="217.1" y="36" text-anchor="middle" font-size="12" fill="#5E5850">A предактивациясы</text><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="348.6" y="36" text-anchor="middle" font-size="12" fill="#5E5850">H күйі</text><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">Z логиттері</text><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="565.9" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="softmax\ \hat Y"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="697.4" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathcal L_t"></span> қателері</span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="840.0" y="16.7" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><foreignObject x="211.3" y="42.7" width="537" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>элементтер бойынша бүкіл тізбек: <span data-tex="X\to A\to H\to Z\to\hat Y\to\mathcal L_t\to\mathcal L"></span>; жол = такт</span></div></foreignObject>
<g data-key="sf-m0" data-only="1"><rect x="40" y="100" width="160" height="114" fill="#3576C0" fill-opacity="0.1"/><line x1="80" y1="100" x2="80" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="120" y1="100" x2="120" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="160" y1="100" x2="160" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="200" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="200" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 201 95 L 207 95 L 207 219 L 201 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="31.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="71.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="111.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,3}"></div></foreignObject><foreignObject x="151.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,4}"></div></foreignObject><foreignObject x="31.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="71.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="111.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,3}"></div></foreignObject><foreignObject x="151.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,4}"></div></foreignObject><foreignObject x="31.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="71.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><foreignObject x="111.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,3}"></div></foreignObject><foreignObject x="151.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,4}"></div></foreignObject><text x="120.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="77.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><text x="28" y="123" text-anchor="end" font-size="12" fill="#5E5850">t=1</text><text x="28" y="161" text-anchor="end" font-size="12" fill="#5E5850">t=2</text><text x="28" y="199" text-anchor="end" font-size="12" fill="#5E5850">t=3</text></g>
<g data-key="sf-a1" data-only="1"><path d="M208 157 L254 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m1" data-only="1"><rect x="262" y="100" width="112" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="318" y1="100" x2="318" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="262" y1="138" x2="374" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="262" y1="176" x2="374" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 261 95 L 255 95 L 255 219 L 261 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 375 95 L 381 95 L 381 219 L 375 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="261.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{1,1}"></div></foreignObject><foreignObject x="317.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{1,2}"></div></foreignObject><foreignObject x="261.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{2,1}"></div></foreignObject><foreignObject x="317.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{2,2}"></div></foreignObject><foreignObject x="261.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{3,1}"></div></foreignObject><foreignObject x="317.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{3,2}"></div></foreignObject><text x="318.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="275.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="A"></span> · 3×2</span></div></foreignObject></g>
<g data-key="sf-a2" data-only="1"><path d="M382 157 L428 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m2" data-only="1"><rect x="436" y="100" width="112" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="492" y1="100" x2="492" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="436" y1="138" x2="548" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="436" y1="176" x2="548" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 435 95 L 429 95 L 429 219 L 435 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 549 95 L 555 95 L 555 219 L 549 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="435.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1,1}"></div></foreignObject><foreignObject x="491.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1,2}"></div></foreignObject><foreignObject x="435.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2,1}"></div></foreignObject><foreignObject x="491.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2,2}"></div></foreignObject><foreignObject x="435.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3,1}"></div></foreignObject><foreignObject x="491.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3,2}"></div></foreignObject><text x="492.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="432.3" y="214.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="H"></div></foreignObject></g>
<g data-key="sf-fb" data-only="1"><path d="M492 246 L492 264 L318 264 L318 249" stroke="#C29E08" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#sf-ary)"/><foreignObject x="251.6" y="264.7" width="307" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.901;font-size:12px;color:#8C7106;font-weight:400"><span><span data-tex="H"></span>: t−1 жолы <span data-tex="W_{hh}"></span> арқылы <span data-tex="A"></span> матрицасының t жолына барады</span></div></foreignObject></g>
<g data-key="sf-a3" data-only="1"><path d="M556 157 L602 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m3" data-only="1"><rect x="610" y="100" width="200" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="660" y1="100" x2="660" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="710" y1="100" x2="710" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="100" x2="760" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="610" y1="138" x2="810" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="610" y1="176" x2="810" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 609 95 L 603 95 L 603 219 L 609 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 811 95 L 817 95 L 817 219 L 811 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="606.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,1}"></div></foreignObject><foreignObject x="656.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,2}"></div></foreignObject><foreignObject x="706.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,3}"></div></foreignObject><foreignObject x="756.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,4}"></div></foreignObject><foreignObject x="606.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,1}"></div></foreignObject><foreignObject x="656.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,2}"></div></foreignObject><foreignObject x="706.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,3}"></div></foreignObject><foreignObject x="756.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,4}"></div></foreignObject><foreignObject x="606.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,1}"></div></foreignObject><foreignObject x="656.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,2}"></div></foreignObject><foreignObject x="706.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,3}"></div></foreignObject><foreignObject x="756.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,4}"></div></foreignObject><text x="710.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="632.9" y="214.0" width="154" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="Z"></div></foreignObject></g>
<g data-key="sf-c1" data-only="1"><path d="M818 157 L912 157 L912 304 L20 304 L20 407 L50 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m4" data-only="1"><rect x="60" y="350" width="200" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="110" y1="350" x2="110" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="160" y1="350" x2="160" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="210" y1="350" x2="210" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="388" x2="260" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="426" x2="260" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 261 345 L 267 345 L 267 469 L 261 469" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="56.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,1}"></div></foreignObject><foreignObject x="106.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,2}"></div></foreignObject><foreignObject x="156.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,3}"></div></foreignObject><foreignObject x="206.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,4}"></div></foreignObject><foreignObject x="56.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,1}"></div></foreignObject><foreignObject x="106.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,2}"></div></foreignObject><foreignObject x="156.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,3}"></div></foreignObject><foreignObject x="206.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,4}"></div></foreignObject><foreignObject x="56.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,1}"></div></foreignObject><foreignObject x="106.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,2}"></div></foreignObject><foreignObject x="156.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,3}"></div></foreignObject><foreignObject x="206.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,4}"></div></foreignObject><text x="160.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="87.2" y="464.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\hat Y"></div></foreignObject></g>
<g data-key="sf-a5" data-only="1"><path d="M268 407 L316 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m5" data-only="1"><rect x="324" y="350" width="64" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="324" y1="388" x2="388" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="324" y1="426" x2="388" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 323 345 L 317 345 L 317 469 L 323 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 389 345 L 395 345 L 395 469 L 389 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="335.3" y="351.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{1}"></div></foreignObject><foreignObject x="335.3" y="389.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{2}"></div></foreignObject><foreignObject x="335.3" y="427.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{3}"></div></foreignObject><text x="356.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 1</text><foreignObject x="335.3" y="464.0" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L_{t}"></div></foreignObject></g>
<g data-key="sf-a6" data-only="1"><path d="M396 407 L444 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m6" data-only="1"><rect x="452" y="385" width="80" height="44" fill="#C30B0A" fill-opacity="0.12"/><path d="M 451 380 L 445 380 L 445 434 L 451 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 533 380 L 539 380 L 539 434 L 533 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="472.0" y="385.5" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111;font-weight:400" data-tex="\mathcal L"></div></foreignObject><text x="492.0" y="371" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">орташа</text><foreignObject x="472.0" y="429.0" width="40" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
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
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sf-m0 sf-tab0 sf-f0" data-focus="sf-f0"><div class="step-kicker">1-қадам · кіріс</div><h4>X матрицасы (символдармен)</h4><p>Өлшемі 3×4 болатын <span class="math-inline" data-tex="X"></span> матрицасына жиналған үш one-hot жолы. t жолында t тактісінің кірісі тұр; бір саны өз токенінің бағанында орналасқан.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-tab1 sf-f1" data-focus="sf-f1"><div class="step-kicker">2-қадам · предактивация</div><h4>X → A</h4><p><span class="math-inline" data-tex="a_{t,i}=\sum_j x_{t,j}W^{xh}_{j,i}+\sum_k h_{t-1,k}W^{hh}_{k,i}+b_{h,i}"></span>. A матрицасының t жолы X матрицасының t жолына және H матрицасының t−1 жолына тәуелді.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-tab2 sf-f2" data-focus="sf-f2"><div class="step-kicker">3-қадам · күй</div><h4>A → H</h4><p>Элемент бойынша <span class="math-inline" data-tex="h_{t,i}=\tanh(a_{t,i})"></span>, пішін өзгермейді. Үзік сызық рекурренттілікті көрсетеді: H матрицасының t−1 жолы A матрицасының t жолына қайтады, сондықтан жолдар қатаң түрде жоғарыдан төмен есептеледі.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-tab3 sf-f3" data-focus="sf-f3"><div class="step-kicker">4-қадам · шығыс қабаты</div><h4>H → Z</h4><p><span class="math-inline" data-tex="z_{t,k}=\sum_i h_{t,i}W^{hy}_{i,k}+b_{y,k}"></span>: H жолын <span class="math-inline" data-tex="W_{hy}"></span> бағанына көбейтеміз. Мұнда жолдар бір-бірінен тәуелсіз.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-tab4 sf-f4" data-focus="sf-f4"><div class="step-kicker">5-қадам · softmax</div><h4><span class="math-inline" data-tex="Z\to\hat Y"></span></h4><p><span class="math-inline" data-tex="\hat y_{t,k}=\dfrac{e^{z_{t,k}}}{\sum_j e^{z_{t,j}}}"></span>. Жолдар бойынша есептейміз: <span class="math-inline" data-tex="\hat Y"></span> матрицасының әр жолы сөздік бойынша үлестірім береді.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-a5 sf-m5 sf-tab5 sf-f5" data-focus="sf-f5"><div class="step-kicker">6-қадам · тактілердің қателері</div><h4><span class="math-inline" data-tex="\hat Y\to\mathcal L_t"></span></h4><p><span class="math-inline" data-tex="\mathcal L_t=-\log \hat y_{t,c_t}"></span>. Әр жолдан бір сан, нысананың ықтималдығын аламыз.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-a5 sf-m5 sf-a6 sf-m6 sf-tab6 sf-f6" data-focus="sf-f6"><div class="step-kicker">7-қадам · loss</div><h4><span class="math-inline" data-tex="\mathcal L_t\to\mathcal L"></span></h4><p><span class="math-inline" data-tex="\mathcal L=\tfrac13(\mathcal L_1+\mathcal L_2+\mathcal L_3)"></span>. Бүкіл жайылған желі бір санға келтірілді.</p></div>
  </div>
</div>
<p class="stage-hint">Жайылған желінің толық forward өтуі: X → A → H → Z → Ŷ → ℒₜ → ℒ; матрицаның бір жолы бір тактіге сәйкес.</p>


### Сандармен forward

<p>
  Енді сол амалдарды өз сөйлемімізге қолданамыз. Параметрлер кішкентай, қолмен берілген, модель әлі оқытылмаған. Жадтың жұмысы <span class="math-inline" data-tex="A"></span> матрицасында көрінеді: бірінші тактіде жад жоқ, <span class="math-inline" data-tex="a_1"></span> мәні <span class="math-inline" data-tex="W_{xh}"></span> матрицасының бірінші жолы мен ығысудың қосындысына тең, ал екінші тактіден бастап таңдалған жолға <span class="math-inline" data-tex="h_{t-1}W_{hh}"></span> қосылады. <span class="math-inline" data-tex="\hat Y"></span> матрицасында дұрыс токендердің ықтималдықтары жасылмен белгіленген: loss-қа тек солар кіреді.
</p>

<div class="stage numeric-stage" id="stageFN" tabindex="0" aria-label="Тура өтудің сандары">
  <div class="stage-figure">
<svg id="fn-svg" class="rnn-svg" viewBox="0 0 960 510" role="img" aria-label="Тура өтудің тактілер бойынша сандары">
<style>#fn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="fn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker><marker id="fn-ary" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C29E08"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="85.7" y="36" text-anchor="middle" font-size="12" fill="#5E5850">X кірісі</text><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="217.1" y="36" text-anchor="middle" font-size="12" fill="#5E5850">A предактивациясы</text><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="348.6" y="36" text-anchor="middle" font-size="12" fill="#5E5850">H күйі</text><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">Z логиттері</text><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="565.9" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="softmax\ \hat Y"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="697.4" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathcal L_t"></span> қателері</span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="840.0" y="16.7" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><text x="480" y="62" text-anchor="middle" font-size="12" fill="#5E5850">әр қадам матрица қосады; матрица жолы: бір такт, үзік сызық: жад</text>
<g data-key="fn-m0" data-only="1"><rect x="40" y="100" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="138" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="176" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 201 95 L 207 95 L 207 219 L 201 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><text x="60.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="100.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="140.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="180.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="60.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="100.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="140.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="180.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="60.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="100.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="140.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="180.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="120.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="77.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><text x="28" y="123" text-anchor="end" font-size="12" fill="#5E5850">t=1</text><text x="28" y="161" text-anchor="end" font-size="12" fill="#5E5850">t=2</text><text x="28" y="199" text-anchor="end" font-size="12" fill="#5E5850">t=3</text></g>
<g data-key="fn-a1" data-only="1"><path d="M208 157 L254 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m1" data-only="1"><rect x="262" y="100" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="100" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="262" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="262" y="176" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="176" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 261 95 L 255 95 L 255 219 L 261 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 375 95 L 381 95 L 381 219 L 375 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="318.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="275.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="A"></span> · 3×2</span></div></foreignObject></g>
<g data-key="fn-a2" data-only="1"><path d="M382 157 L428 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m2" data-only="1"><rect x="436" y="100" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="100" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="436" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="436" y="176" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="176" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 435 95 L 429 95 L 429 219 L 435 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 549 95 L 555 95 L 555 219 L 549 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="492.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="432.3" y="214.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="H"></div></foreignObject></g>
<g data-key="fn-fb" data-only="1"><path d="M492 246 L492 264 L318 264 L318 249" stroke="#C29E08" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#fn-ary)"/><foreignObject x="251.6" y="264.7" width="307" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.901;font-size:12px;color:#8C7106;font-weight:400"><span><span data-tex="H"></span>: t−1 жолы <span data-tex="W_{hh}"></span> арқылы <span data-tex="A"></span> матрицасының t жолына барады</span></div></foreignObject></g>
<g data-key="fn-a3" data-only="1"><path d="M556 157 L602 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m3" data-only="1"><rect x="610" y="100" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="100" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="100" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="100" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="610" y="138" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="610" y="176" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="176" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="176" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="176" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 609 95 L 603 95 L 603 219 L 609 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 811 95 L 817 95 L 817 219 L 811 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="710.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="632.9" y="214.0" width="154" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="Z"></div></foreignObject></g>
<g data-key="fn-c1" data-only="1"><path d="M818 157 L912 157 L912 304 L20 304 L20 407 L50 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m4" data-only="1"><rect x="60" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="350" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="388" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="426" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 261 345 L 267 345 L 267 469 L 261 469" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="160.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="87.2" y="464.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\hat Y"></div></foreignObject></g>
<g data-key="fn-a5" data-only="1"><path d="M268 407 L316 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m5" data-only="1"><rect x="324" y="350" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="324" y="388" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="324" y="426" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 323 345 L 317 345 L 317 469 L 323 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 389 345 L 395 345 L 395 469 L 389 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="356.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 1</text><foreignObject x="335.3" y="464.0" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L_{t}"></div></foreignObject></g>
<g data-key="fn-a6" data-only="1"><path d="M396 407 L444 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m6" data-only="1"><rect x="452" y="385" width="80" height="44" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 451 380 L 445 380 L 445 434 L 451 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 533 380 L 539 380 L 539 434 L 533 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="492.0" y="371" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">орташа</text><foreignObject x="472.0" y="429.0" width="40" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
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
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fn-m0 fn-tab0 fn-f0" data-focus="fn-f0"><div class="step-kicker">1-қадам · кіріс</div><h4>Үш one-hot жолы</h4><div class="math-display" data-fwdn-tex="fx"></div><div class="math-display" data-fwdn-tex="fw"></div><p>One-hot жолға көбейту <span class="math-inline" data-tex="W_{xh}"></span> матрицасының жолын таңдайды: <span class="math-inline" data-tex="x_tW_{xh}"></span> нөмірі токенмен бірдей жолға тең.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-tab1 fn-f1" data-focus="fn-f1"><div class="step-kicker">2-қадам · предактивация</div><h4>Жад екінші тактіден бастап қосылады</h4><div class="math-display" data-fwdn-tex="fa"></div><p><span class="math-inline" data-tex="a_1=(0{,}5;\,-0{,}4)+(0{,}1;\,-0{,}1)"></span>: жад үлесі жоқ. Екінші жолда <span class="math-inline" data-tex="W_{xh}"></span> матрицасынан таңдалған жолға <span class="math-inline" data-tex="h_1W_{hh}"></span> қосылады.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-tab2 fn-f2" data-focus="fn-f2"><div class="step-kicker">3-қадам · күй</div><h4>tanh бәрін (−1, 1) аралығына қысады</h4><div class="math-display" data-fwdn-tex="fh"></div><p>Күйдің таңбалары тактіден тактіге өзгереді: h₁ координаталарының таңбалары әртүрлі, h₂ оң, h₃ таңбалары қайтадан әртүрлі. Жад жиналмайды, қайта жазылады.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-tab3 fn-f3" data-focus="fn-f3"><div class="step-kicker">4-қадам · шығыс қабаты</div><h4>Екі сан → төрт логит</h4><div class="math-display" data-fwdn-tex="fz"></div><p>Z матрицасының әр жолында сөздіктегі төрт токеннің өз тактісіндегі бағалары жазылған.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-tab4 fn-f4" data-focus="fn-f4"><div class="step-kicker">5-қадам · softmax</div><h4>Токендердің ықтималдықтары</h4><div class="math-display" data-fwdn-tex="fs"></div><p>Жасылмен дұрыс токендердің ықтималдықтары белгіленген: 0,146, 0,269 және 0,267. Бірінші тактіде модель you нысанасына ең аз ықтималдық берді.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-a5 fn-m5 fn-tab5 fn-f5" data-focus="fn-f5"><div class="step-kicker">6-қадам · тактілердің қателері</div><h4>Үш сан</h4><div class="math-display" data-fwdn-tex="fl"></div><p>Ең үлкен қате бірінші тактіде: онда дұрыс you токеніне жолдағы ең кіші ықтималдық тиген.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-a5 fn-m5 fn-a6 fn-m6 fn-tab6 fn-f6" data-focus="fn-f6"><div class="step-kicker">7-қадам · loss</div><h4>Бір сан</h4><div class="math-display" data-fwdn-tex="fL"></div><p>Төрт токендік сөздікте кездейсоқ модель <span class="math-inline" data-tex="\log 4\approx1{,}386"></span> берер еді. Оқытылмаған салмақтар әзірге кездейсоқ болжаудан нашар.</p></div>
  </div>
</div>
<p class="stage-hint">Матрицалар мен формулалардағы сандар сәйкес: екеуі де бір скриптпен есептелген, дөңгелектеу тек шығару кезінде жасалады.</p>

<div class="callout">
  <strong>Он екі ықтималдықтың үшеуі ғана loss-қа кіреді.</strong> <span class="math-inline" data-tex="\mathcal L"></span> құрамына тек <span class="math-inline" data-tex="\hat y_{1,\text{you}}"></span>, <span class="math-inline" data-tex="\hat y_{2,\text{will}}"></span> және <span class="math-inline" data-tex="\hat y_{3,\text{pass}}"></span> кіреді, бірақ softmax нормалауы арқылы <span class="math-inline" data-tex="\hat Y"></span> матрицасының әр ұяшығы градиент алады. Ал <span class="math-inline" data-tex="W_{xh}"></span> матрицасының pass токеніне арналған жолы ешбір тактіге қатысқан жоқ: pass бірде-бір рет кіріс болмаған.
</div>


### Forward нені есте сақтауы керек

<p>
  Backward тізбектік ережені жайылған желіге жоғарыдан төмен және оңнан солға қарай қолданады. Әр түйіннің жергілікті туындысын есептеу үшін forward кезінде есептелген шамалар керек. Олар кәдімгі желідегіден көп: бәрі әр такт үшін сақталады.
</p>

<table class="shape-table">
  <thead><tr><th>Нені сақтаймыз</th><th>Пішіні</th><th>Backward-та не үшін керек</th></tr></thead>
  <tbody>
    <tr><td><code>X</code> (one-hot кірістер)</td><td><code>3×4</code></td><td><code>dW_xh = Xᵀ·Δ</code> үшін; сонымен бірге <code>W_xh</code> матрицасының қай жолдары градиент алатынын көрсетеді</td></tr>
    <tr><td><code>h₀, h₁, h₂, h₃</code> күйлері</td><td><code>4×2</code></td><td><code>h_(t−1)</code> мәні <code>dW_hh</code> үшін, <code>h_t</code> мәні <code>dW_hy</code> және tanh туындысы <code>1 − h_t²</code> үшін</td></tr>
    <tr><td><code>Ŷ</code> (softmax)</td><td><code>3×4</code></td><td><code>dZ = (Ŷ − Y)/T</code> үшін</td></tr>
    <tr><td><code>c_t</code> нысана нөмірлері</td><td><code>3</code></td><td>сол бастау үшін one-hot <code>Y</code> құрады</td></tr>
    <tr><td><code>W_hy</code>, <code>W_hh</code> матрицаларының өздері</td><td><code>2×4</code>, <code>2×2</code></td><td>градиентті кері қайтарады: <code>dZ·W_hyᵀ</code> және <code>δ_(t+1)·W_hhᵀ</code></td></tr>
  </tbody>
</table>

<div class="math-display" data-tex="\delta_t=\bigl(dz_t\,W_{hy}^{\top}+\delta_{t+1}W_{hh}^{\top}\bigr)\odot\left(1-h_t^{2}\right),\qquad \frac{\partial \mathcal L}{\partial W_{hh}}=\sum_t h_{t-1}^{\top}\delta_t,\qquad \frac{\partial \mathcal L}{\partial W_{xh}}=\sum_t x_t^{\top}\delta_t"></div>

<div class="callout-blue">
  <strong>Жад тактілер санымен бірге өседі.</strong> Параметрлер санынан өзгеше, сақталатын деректің көлемі сөйлем ұзындығына сызықтық түрде өседі: backward-та барлық күй, барлық болжам және барлық кіріс керек. <span class="math-inline" data-tex="a_t"></span> предактивацияларын сақтау міндетті емес: tanh туындысы <span class="math-inline" data-tex="h_t"></span> арқылы өрнектеледі.
</div>

---

## 4-бөлім. Backpropagation through time: жайылған граф және қатенің кері жолы

<p>
  Тура өтуде жұмыс істейтін параметрлердің өзін оқыту керек: <span class="math-inline" data-tex="W_{xh}"></span>, <span class="math-inline" data-tex="W_{hh}"></span>, <span class="math-inline" data-tex="W_{hy}"></span> матрицалары мен <span class="math-inline" data-tex="b_h"></span>, <span class="math-inline" data-tex="b_y"></span> ығысулары. Олардың әрқайсысы үшін «осы санды сәл қозғасақ, қате қаншаға өзгереді» деген сұраққа жауап беру керек. Жауап тізбектік ережемен жиналады, бірақ тізбекте жаңа өлшем пайда болады: уақыт. Төмендегі көрініс 3-бөлімдегі жайылған желіні қайталап, оны кері бағытта өтеді: жоғарыдан төмен, жалпы қатеден салмақтарға, және оңнан солға, үшінші тактіден біріншіге.
</p>

<div class="stage" id="stageBptt" tabindex="0" aria-label="Жайылған RNN бойынша қадамдап кері өту">
  <div class="stage-figure"><svg id="fig-bptt" class="rnn-svg" viewBox="0 0 960 552" role="img" aria-label="Жайылған RNN бойынша қадамдап кері өту: қатеден салмақтарға және үшінші тактіден біріншіге"><style>#fig-bptt text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fb-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="fb-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="fb-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker><marker id="fb-R" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="10" refY="7" orient="auto"><path d="M0,0 L14,7 L0,14 Z" fill="#C30B0A"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">Сол граф, кері өту: градиент жоғарыдан төмен және оңнан солға жүреді</text><text x="30" y="56" text-anchor="start" class="v-small">Блоктар 3-бөлімдегідей. Әр қадамда келесі градиент қосылады, формулалар мен сандар сипаттамада.</text><text x="24" y="101" text-anchor="start" class="v-small">нәтиже</text><text x="24" y="164" text-anchor="start" class="v-small">қате</text><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><text x="24" y="291" text-anchor="start" class="v-small">шығыс</text><text x="24" y="384" text-anchor="start" class="v-small">ұяшық</text><text x="24" y="482" text-anchor="start" class="v-small">кіріс</text><rect x="410" y="78" width="220" height="36" rx="10" class="box-red"/><foreignObject x="410" y="79" width="220" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><rect x="165" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="165" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · нысана you</span></div></foreignObject><rect x="165" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="165" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><rect x="165" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="165" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><rect x="165" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="250" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="165" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="165" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M250 460 L250 424" class="thin"/><rect x="180" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="180" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><rect x="435" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="435" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · нысана will</span></div></foreignObject><rect x="435" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="435" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><rect x="435" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="435" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><rect x="435" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="520" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="435" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="435" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M520 460 L520 424" class="thin"/><rect x="450" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="450" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><rect x="705" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="705" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · нысана pass</span></div></foreignObject><rect x="705" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="705" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><rect x="705" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="705" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><rect x="705" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="790" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="705" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="705" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M790 460 L790 424" class="thin"/><rect x="720" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="720" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><foreignObject x="24" y="512" width="900" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>Әр <span data-tex="\delta_t"></span> градиентті өз қатесінен және болашақ тактілерден жинайды, сондықтан <span data-tex="t=3"></span> тактісінен <span data-tex="t=1"></span> тактісіне қарай есептейміз.</span></div></foreignObject><g data-key="gL" data-only="1"><path d="M460 114 L250 140" class="edge-red" marker-end="url(#fb-r)"/><path d="M520 114 L520 140" class="edge-red" marker-end="url(#fb-r)"/><path d="M580 114 L790 140" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="320" y="100" width="40" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject><foreignObject x="526" y="112" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject><foreignObject x="680" y="100" width="40" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject></g><g data-key="gz" data-only="1"><path d="M250 176 L250 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M250 238 L250 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="260" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_1"></div></foreignObject><path d="M520 176 L520 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M520 238 L520 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="530" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_2"></div></foreignObject><path d="M790 176 L790 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M790 238 L790 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="800" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_3"></div></foreignObject></g><g data-key="gout" data-only="1"><path d="M250 306 L250 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="260" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_1"></div></foreignObject><path d="M520 306 L520 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="530" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_2"></div></foreignObject><path d="M790 306 L790 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="800" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_3"></div></foreignObject></g><g data-key="gwhy" data-only="1"><foreignObject x="338" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_1^{\top}dz_1"></div></foreignObject><foreignObject x="608" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_2^{\top}dz_2"></div></foreignObject><foreignObject x="878" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_3^{\top}dz_3"></div></foreignObject></g><g data-key="g3" data-only="1"><foreignObject x="796" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_3"></div></foreignObject><foreignObject x="883" y="384" width="60" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\delta_4=0"></div></foreignObject></g><g data-key="f3" data-only="1"><rect x="699" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="g2" data-only="1"><path d="M705 400 L607 400" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="607.0" y="364" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\delta_3W_{hh}^{\top}"></div></foreignObject><foreignObject x="526" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_2"></div></foreignObject></g><g data-key="f2" data-only="1"><rect x="429" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="g1" data-only="1"><path d="M435 400 L337 400" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="337.0" y="364" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\delta_2W_{hh}^{\top}"></div></foreignObject><foreignObject x="256" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_1"></div></foreignObject></g><g data-key="f1" data-only="1"><rect x="159" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="gw" data-only="1"><foreignObject x="166" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_1^{\top}\delta_1"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="73" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_0^{\top}\delta_1"></div></foreignObject></g><foreignObject x="436" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_2^{\top}\delta_2"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="343" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_1^{\top}\delta_2"></div></foreignObject></g><foreignObject x="706" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_3^{\top}\delta_3"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="613" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_2^{\top}\delta_3"></div></foreignObject></g></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gL" data-focus="gL"><div class="step-kicker">1-қадам · бастау</div><h4>Жалпы қате тактілерге тең бөлінеді</h4><p>Тура өту жасалды: сөйлем үш тактіден өтті, <span class="math-inline" data-tex="\mathcal L=1{,}5192"></span>. Бұл қатенің бес параметрдің әрқайсысынан (<span class="math-inline" data-tex="W_{xh},\ W_{hh},\ b_h,\ W_{hy},\ b_y"></span>) қалай өзгеретінін білу керек. Жоғарыдан бастаймыз. Жалпы қате үш такт қатесінің орташасына тең, ал орташаның әр қосылғыш бойынша туындысы <span class="math-inline" data-tex="1/3"></span>: <span class="math-inline" data-tex="\mathcal L_2"></span> 0,3-ке өссе, <span class="math-inline" data-tex="\mathcal L"></span> 0,1-ге өседі.</p><div class="math-display" data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right),\qquad \frac{\partial\mathcal L}{\partial\mathcal L_t}=\frac13"></div></div>
    <div class="step-panel" data-on="gL gz" data-focus="gz"><div class="step-kicker">2-қадам · softmax және логиттер</div><h4>Болжам минус шындық</h4><p>Cross-entropy мен softmax туындыларын бірге алады, сонда <span class="math-inline" data-tex="z_t"></span> логиттері бойынша градиент <span class="math-inline" data-tex="\hat y_t"></span> ықтималдықтары мен нысананың one-hot жолы <span class="math-inline" data-tex="y_t"></span> айырмасына келеді. Бөлшек бөліміндегі үш саны 1-қадамдағы орташалаудан шыққан.</p><div class="math-display" data-tex="dz_t=\frac{\partial\mathcal L}{\partial z_t}=\frac{\hat y_t-y_t}{3}"></div><p>Бірінші тактіде нысана you, бұл сөздіктің екінші токені, сондықтан <span class="math-inline" data-tex="y_1=(0,\,1,\,0,\,0)"></span>:</p><div class="math-display" data-tex="\begin{gathered}dz_1=\tfrac13\bigl[(0{,}3698;\ 0{,}1458;\ 0{,}2736;\ 0{,}2108)-(0;\ 1;\ 0;\ 0)\bigr]\\=(0{,}1233;\ -0{,}2847;\ 0{,}0912;\ 0{,}0703)\end{gathered}"></div><p>Тек дұрыс токеннің координатасы теріс: оқыту қадамы оның логитін көтеріп, қалғандарын төмендетеді.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy" data-focus="gout gwhy"><div class="step-kicker">3-қадам · шығыс қабаты</div><h4>Градиент күйге қайтады</h4><p>Логиттер <span class="math-inline" data-tex="z_t=h_tW_{hy}+b_y"></span> түрінде есептеледі. Осыдан градиент екі жаққа кетеді. <span class="math-inline" data-tex="h_t"></span> күйіне ол транспонирленген матрица арқылы қайтады (төмен қараған қызыл көрсеткілер). Шығыс қабатының параметрлеріне әр такт өз <span class="math-inline" data-tex="h_t^{\top}dz_t"></span> үлесін қосады (сары жазулар), бұл үлестер қосылады, өйткені үш тактінің бәрінде сол бір <span class="math-inline" data-tex="W_{hy}"></span> тұр.</p><div class="math-display" data-tex="dh_t^{\text{out}}=dz_t\,W_{hy}^{\top},\qquad dW_{hy}=\sum_t h_t^{\top}dz_t,\qquad db_y=\sum_t dz_t"></div><div class="math-display" data-tex="\begin{gathered}dh_1^{\text{out}}=(0{,}2664;\ -0{,}2199)\\dh_2^{\text{out}}=(-0{,}1995;\ 0{,}0215)\\dh_3^{\text{out}}=(-0{,}0491;\ -0{,}0587)\end{gathered}"></div><p>Мысалы, <span class="math-inline" data-tex="0{,}2664=0{,}1233\cdot0{,}3+(-0{,}2847)(-0{,}5)+0{,}0912\cdot0{,}8+0{,}0703\cdot0{,}2"></span>: <span class="math-inline" data-tex="dz_1"></span> жолы <span class="math-inline" data-tex="W_{hy}"></span> матрицасының бірінші жолына көбейтілген.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 f3" data-focus="g3 f3"><div class="step-kicker">4-қадам · үшінші такт</div><h4>Соңғы тактінің болашағы жоқ</h4><p><span class="math-inline" data-tex="h_t"></span> күйі екі рет қолданылған: өзінің <span class="math-inline" data-tex="z_t"></span> шығысында және келесі ұяшықта. Сондықтан <span class="math-inline" data-tex="h_t"></span> бойынша градиент екі бөліктен қосылады. Үшінші тактіден кейін такт жоқ, екінші бөлік нөлге тең, сондықтан <span class="math-inline" data-tex="dh_3"></span> мен <span class="math-inline" data-tex="dh_3^{\text{out}}"></span> бірдей.</p><div class="math-display" data-tex="\begin{gathered}dh_t=dh_t^{\text{out}}+\delta_{t+1}W_{hh}^{\top}\\\delta_4=0\ \Rightarrow\ dh_3=dh_3^{\text{out}}=(-0{,}0491;\ -0{,}0587)\end{gathered}"></div><p>Одан кейін tanh. Күй <span class="math-inline" data-tex="h_t=\tanh(a_t)"></span>, tanh туындысы <span class="math-inline" data-tex="1-h_t^2"></span>, әр координата өз көбейткішіне көбейтіледі. <span class="math-inline" data-tex="\delta_t"></span> нәтижесі <span class="math-inline" data-tex="a_t"></span> предактивациясы бойынша градиентті білдіреді.</p><div class="math-display" data-tex="\begin{gathered}\delta_3=dh_3\odot\left(1-h_3^{2}\right)=(-0{,}0491;\ -0{,}0587)\odot(0{,}9245;\ 0{,}8995)\\=(-0{,}0454;\ -0{,}0528)\end{gathered}"></div></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 f2" data-focus="g2 f2"><div class="step-kicker">5-қадам · екінші такт</div><h4>Градиент болашақтан келеді</h4><p>Енді екінші бөлік нөл емес. <span class="math-inline" data-tex="h_2"></span> үшінші ұяшыққа <span class="math-inline" data-tex="W_{hh}"></span> арқылы кірген, сондықтан <span class="math-inline" data-tex="\delta_3"></span> кері қарай <span class="math-inline" data-tex="W_{hh}^{\top}"></span> арқылы қайтып (көлденең көрсеткі), өз шығысынан келген градиентке қосылады.</p><div class="math-display" data-tex="\begin{gathered}\delta_3W_{hh}^{\top}=\bigl(-0{,}0454\cdot0{,}4+(-0{,}0528)(-0{,}2);\\-0{,}0454\cdot0{,}1+(-0{,}0528)\cdot0{,}5\bigr)\\=(-0{,}0076;\ -0{,}0309)\end{gathered}"></div><div class="math-display" data-tex="\begin{gathered}dh_2=dh_2^{\text{out}}+\delta_3W_{hh}^{\top}\\=(-0{,}1995;\ 0{,}0215)+(-0{,}0076;\ -0{,}0309)\\=(-0{,}2071;\ -0{,}0095)\end{gathered}"></div><div class="math-display" data-tex="\delta_2=dh_2\odot(0{,}8090;\ 0{,}8140)=(-0{,}1676;\ -0{,}0077)"></div></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 g1 f1" data-focus="g1 f1"><div class="step-kicker">6-қадам · бірінші такт</div><h4>Сол қадам тағы бір рет</h4><p>Ереже сол: шығыстан келген градиент плюс екінші тактіден келгені. <span class="math-inline" data-tex="\delta_1"></span> үшін <span class="math-inline" data-tex="\delta_2"></span> керек, <span class="math-inline" data-tex="\delta_2"></span> үшін <span class="math-inline" data-tex="\delta_3"></span> керек, сондықтан есептеу реті тура өтуге кері.</p><div class="math-display" data-tex="\begin{gathered}\delta_2W_{hh}^{\top}=(-0{,}0655;\ -0{,}0206)\\dh_1=(0{,}2664;\ -0{,}2199)+(-0{,}0655;\ -0{,}0206)\\=(0{,}2009;\ -0{,}2405)\end{gathered}"></div><div class="math-display" data-tex="\delta_1=dh_1\odot(0{,}7116;\ 0{,}7864)=(0{,}1429;\ -0{,}1891)"></div><p>Мұнда болашақтан келген үлес өз үлесінен аз: бірінші координата <span class="math-inline" data-tex="-0{,}0655"></span>, ал өзінікі <span class="math-inline" data-tex="0{,}2664"></span>.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 g1 gw" data-focus="gw"><div class="step-kicker">7-қадам · ұяшық салмақтары</div><h4>Үш такт үлесінің қосындысы</h4><p>Предактивация <span class="math-inline" data-tex="a_t=x_tW_{xh}+h_{t-1}W_{hh}+b_h"></span>. Әр такт әр матрицаның градиентіне өз үлесін қосады (сары жазулар), үлестер қосылады. <span class="math-inline" data-tex="x_t"></span> кірісі one-hot, сондықтан <span class="math-inline" data-tex="x_t^{\top}\delta_t"></span> көбейтіндісі <span class="math-inline" data-tex="\delta_t"></span> мәнін <span class="math-inline" data-tex="W_{xh}"></span> матрицасындағы өз токенінің жолына қояды. <span class="math-inline" data-tex="h_0=0"></span> болғандықтан, оның <span class="math-inline" data-tex="dW_{hh}"></span> градиентіне үлесі нөл.</p><div class="math-display" data-tex="dW_{xh}=\sum_t x_t^{\top}\delta_t,\qquad dW_{hh}=\sum_t h_{t-1}^{\top}\delta_t,\qquad db_h=\sum_t\delta_t"></div><div class="math-display" data-tex="dW_{xh}=\begin{bmatrix}0{,}1429&amp;-0{,}1891\\-0{,}1676&amp;-0{,}0077\\-0{,}0454&amp;-0{,}0528\\0&amp;0\end{bmatrix}\begin{matrix}\leftarrow \langle\text{BOS}\rangle\\ \leftarrow \text{you}\\ \leftarrow \text{will}\\ \leftarrow \text{pass}\end{matrix}"></div><div class="math-display" data-tex="db_h=\delta_1+\delta_2+\delta_3=(-0{,}0700;\ -0{,}2496)"></div><p>pass жолы нөлдік: бұл токен бірде-бір рет кірісте болмаған.</p></div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Рекурсияны ашып жазсақ, <span class="math-inline" data-tex="\delta_1"></span> ішінде үш қосылғыш болады: <span class="math-inline" data-tex="\mathcal L_1"></span> қатесінен тікелей, <span class="math-inline" data-tex="\mathcal L_2"></span> қатесінен <span class="math-inline" data-tex="h_2"></span> арқылы, <span class="math-inline" data-tex="\mathcal L_3"></span> қатесінен <span class="math-inline" data-tex="h_3"></span> және <span class="math-inline" data-tex="h_2"></span> арқылы. Көлденең көрсеткі бойымен артқа жасалған әр қадам үлесті <span class="math-inline" data-tex="W_{hh}^{\top}"></span> матрицасына және <span class="math-inline" data-tex="1-h^2"></span> мәніне көбейтеді. Бұл көбейтіндіге 5-бөлімде, өшетін градиентті талдағанда ораламыз.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> BPTT деген жайылған графтағы кәдімгі backpropagation. Айырмашылығы біреу: параметр <code>T</code> рет қолданылған, сондықтан оның градиенті <code>T</code> үлестің қосындысына тең, ал алыс қадамның үлесі <code>∂hᵗ/∂hᵗ⁻¹</code> көбейткіштерінің көбейтіндісінен өтеді.
</div>

---

### BPTT-ді қолмен есептеу: формулалар, сандар және оқыту қадамы

<p>
  Жайылған граф градиенттің қайда ағатынын көрсетті. Енді бұл жолды тура өтудегі сөйлемде жүріп өтеміз: әр жергілікті туындының жалпы формуласы, содан кейін элементтер бойынша градиент матрицалары, одан соң <span class="math-inline" data-tex="dW_{xh}"></span>, <span class="math-inline" data-tex="dW_{hh}"></span>, <span class="math-inline" data-tex="dW_{hy}"></span> мәндеріне дейінгі сандар. Соңында нәтижені сандық градиентпен салыстырып, оқытудың бір қадамын жасаймыз.
</p>

### Формулалардағы backward

<p>
  Жоғарыдан төмен және оңнан солға жүреміз. Softmax пен cross-entropy таныс «болжам минус шындық» бастауын береді, тек ол орташалауға байланысты T-ге бөлінген. Одан кейін шығыс қабаты, содан соң кәдімгі желіден басты айырмашылық: <span class="math-inline" data-tex="dh_t"></span> ішінде екі ағын түйіседі, бірі өз шығысынан, екіншісі болашақ тактіден. Сосын tanh және соңында барлық тактінің үлесін жинайтын ортақ салмақтар.
</p>

<div class="stage" id="stageBF" tabindex="0" aria-label="Формулалардағы рекуррентті желінің backward өтуі">
  <div class="stage-figure">
<svg id="bf-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Жайылған RNN бойынша кері өту">
<style>#bf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bf-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#C30B0A"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Backward: әр түйіннің жергілікті туындысы</text>
<text x="30" y="56" text-anchor="start" class="v-small">Қызыл көрсеткілер жоғарыдан төмен және оңнан солға жүреді: градиент сақталған жайылған желімен кері қайтады.</text>
<g data-key="bf-L"><text x="24" y="101" text-anchor="start" class="v-small">нәтиже</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="388.6" y="79.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\partial\mathcal L/\partial\mathcal L_t"></div></foreignObject><path d="M410 116 L220 139" class="edge-red" marker-end="url(#bf-arrow)"/><path d="M470 116 L470 139" class="edge-red" marker-end="url(#bf-arrow)"/><path d="M530 116 L720 139" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-l"><text x="24" y="164" text-anchor="start" class="v-small">қате</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · нысана you</span></div></foreignObject><path d="M220 176 L220 201" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · нысана will</span></div></foreignObject><path d="M470 176 L470 201" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · нысана pass</span></div></foreignObject><path d="M720 176 L720 201" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="139.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_1"></div></foreignObject><path d="M220 238 L220 263" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="389.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_2"></div></foreignObject><path d="M470 238 L470 263" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="639.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_3"></div></foreignObject><path d="M720 238 L720 263" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-f"><text x="24" y="291" text-anchor="start" class="v-small">шығыс</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="143.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="dW_{hy}"></span> үлесі</span></div></foreignObject><path d="M220 306 L220 333" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="393.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="dW_{hy}"></span> үлесі</span></div></foreignObject><path d="M470 306 L470 333" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="643.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="dW_{hy}"></span> үлесі</span></div></foreignObject><path d="M720 306 L720 333" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-h"><path d="M133 379 L40 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="41.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="dh_0"></span></span></div></foreignObject><path d="M383 379 L307 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="299.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="1"></span>-тактіге</span></div></foreignObject><path d="M633 379 L557 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="549.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="2"></span>-тактіге</span></div></foreignObject><path d="M900 379 L807 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="815.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>4-такт жоқ</span></div></foreignObject></g>
<g data-key="bf-c"><text x="24" y="350" text-anchor="start" class="v-small">ұяшық</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="121.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_1"></div></foreignObject><foreignObject x="127.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dW_{xh},\ dW_{hh}\ \text{үлесі}"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="371.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_2"></div></foreignObject><foreignObject x="377.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dW_{xh},\ dW_{hh}\ \text{үлесі}"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="621.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_3"></div></foreignObject><foreignObject x="627.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dW_{xh},\ dW_{hh}\ \text{үлесі}"></div></foreignObject></g>
<g data-key="bf-w"><rect x="140" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><text x="24" y="530" text-anchor="start" class="v-capy">үзік сызық: ортақ параметрлер, олардың градиенті үш тактінің қосындысынан жиналады</text></g>
<g data-key="bf-x"><text x="24" y="482" text-anchor="start" class="v-small">кіріс</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="147.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_1"></div></foreignObject><path d="M220 423 L220 457" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="397.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_2"></div></foreignObject><path d="M470 423 L470 457" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="647.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_3"></div></foreignObject><path d="M720 423 L720 457" class="edge-red" marker-end="url(#bf-arrow)"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bf-L bf-l bf-s" data-focus="bf-s"><div class="step-kicker">1-қадам · softmax + CE</div><h4>T-ге бөлінген болжам минус шындық</h4><div class="math-display" data-bwdf-tex="bs"></div><p>Кез келген классификациядағыдай бастау, әр тактіде өзінікі. 1/T көбейткіші тактілердің қателерін орташалаудан шыққан.</p></div>
    <div class="step-panel" data-on="bf-s bf-f" data-focus="bf-f"><div class="step-kicker">2-қадам · шығыс қабаты</div><h4>Бір вектордан үш туынды</h4><div class="math-display" data-bwdf-tex="bf"></div><p><span class="math-inline" data-tex="dW_{hy}"></span> тактілер бойынша сыртқы көбейтінділердің қосындысына, <span class="math-inline" data-tex="db_y"></span> сол <span class="math-inline" data-tex="dz_t"></span> векторларының қосындысына тең, ал <span class="math-inline" data-tex="dh_t^{\text{out}}"></span> төмен, ұяшыққа кетеді.</p></div>
    <div class="step-panel" data-on="bf-f bf-h" data-focus="bf-h"><div class="step-kicker">3-қадам · уақыт арқылы</div><h4><span class="math-inline" data-tex="dh_t"></span> ішінде екі ағын түйіседі</h4><div class="math-display" data-bwdf-tex="bh"></div><p><span class="math-inline" data-tex="h_t"></span> күйі екі рет қолданылған: шығыс қабатында және келесі тактіде. Сондықтан градиент те екі бөліктен қосылады. Оңнан солға қарай есептеуге тура келеді: <span class="math-inline" data-tex="\delta_{t+1}"></span> мәні <span class="math-inline" data-tex="\delta_t"></span> мәнінен бұрын дайын болуы керек.</p></div>
    <div class="step-panel" data-on="bf-h bf-c" data-focus="bf-c"><div class="step-kicker">4-қадам · tanh</div><h4>tanh туындысына көбейтеміз</h4><div class="math-display" data-bwdf-tex="bc"></div><p><span class="math-inline" data-tex="1-h_t^2"></span> көбейткіші ешқашан бірден аспайды: әр тактіде tanh сигналды сәл бәсеңдетеді, ұзын сөйлемдерде градиенттің өшуі осыдан шығады.</p></div>
    <div class="step-panel" data-on="bf-c bf-w" data-focus="bf-w"><div class="step-kicker">5-қадам · ортақ салмақтар</div><h4>Ортақ салмақ үшін барлық тактінің үлесі қосылады</h4><div class="math-display" data-bwdf-tex="bw"></div><p>Сол бір <span class="math-inline" data-tex="W_{hh}"></span> жайылған желінің үш жерінде тұрған, сондықтан оның градиенті үш үлестің қосындысына тең. Атауы осыдан: backpropagation through time.</p></div>
    <div class="step-panel" data-on="bf-w bf-x" data-focus="bf-x"><div class="step-kicker">6-қадам · кіріс бойынша градиент</div><h4>Төменде тағы қабаттар болса</h4><div class="math-display" data-bwdf-tex="bx"></div><p>Кіріс үйретілетін эмбеддинг болса, <span class="math-inline" data-tex="dx_t"></span> керек; бастапқы күй басқа желіден, мысалы, энкодерден келсе, <span class="math-inline" data-tex="dh_0"></span> керек.</p></div>
  </div>
</div>
<p class="stage-hint">Әр қадам бір жергілікті туынды береді; төменде сол қадамдар біздің сөйлемнің сандарымен өтеді.</p>

<div class="callout">
  <strong>Backward сол жайылған желіні кері бағытта өтеді.</strong> <span class="math-inline" data-tex="\hat y_t-y_t"></span> айырмасы әр тактіде градиентті бастайды, ал рекуррентті байланыс оны солға апарады: <span class="math-inline" data-tex="\delta_t"></span> мәні <span class="math-inline" data-tex="\delta_{t+1}"></span> мәніне тәуелді. Сондықтан уақыт бойынша кері өту де тура өту сияқты қадамдарды кезекпен орындайды.
</div>

### Сол градиенттер матрица элементтері бойынша

<p>Элементтер бойынша толық кері өту. Бір жол бір тактіге сәйкес; жоғарыда ағымдағы қадам көрсетілген; «Келесі» басылғанда келесі градиент матрицасы қосылады.</p>

<div class="stage" id="stageSB" tabindex="0" aria-label="Сол градиенттер матрица элементтері бойынша">
  <div class="stage-figure">
<svg id="sb-svg" class="rnn-svg" viewBox="0 0 960 545" role="img" aria-label="Элементтер бойынша backward: бүкіл жайылған желі">
<style>#sb-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sb-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker><marker id="sb-arb" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="112.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dZ (шығыс)</text><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="296.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dHᵒᵘᵗ (шығыс қабаты)</text><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dH (+ болашақ)</text><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="622.2" y="16.7" width="84" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\Delta\ (tanh)"></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="848.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dW, db</text><foreignObject x="125.8" y="42.7" width="708" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>элементтер бойынша бүкіл backward: <span data-tex="dZ\to dH^{\text{out}}\to dH\to\Delta\to dW"></span>; <span data-tex="\Delta\to dH"></span> ілмегі градиентті уақыт бойынша жеткізеді</span></div></foreignObject>
<g data-key="sb-m0" data-only="1"><rect x="40" y="100" width="200" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="90" y1="100" x2="90" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="140" y1="100" x2="140" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="190" y1="100" x2="190" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="240" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="240" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 219 L 241 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="34.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,1}"></div></foreignObject><foreignObject x="84.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,2}"></div></foreignObject><foreignObject x="134.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,3}"></div></foreignObject><foreignObject x="184.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,4}"></div></foreignObject><foreignObject x="34.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,1}"></div></foreignObject><foreignObject x="84.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,2}"></div></foreignObject><foreignObject x="134.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,3}"></div></foreignObject><foreignObject x="184.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,4}"></div></foreignObject><foreignObject x="34.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,1}"></div></foreignObject><foreignObject x="84.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,2}"></div></foreignObject><foreignObject x="134.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,3}"></div></foreignObject><foreignObject x="184.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,4}"></div></foreignObject><text x="140.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="67.2" y="214.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dZ"></div></foreignObject></g>
<g data-key="sb-a1" data-only="1"><path d="M248 157 L296 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m1" data-only="1"><rect x="304" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="360" y1="100" x2="360" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="304" y1="138" x2="416" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="304" y1="176" x2="416" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 303 95 L 297 95 L 297 219 L 303 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 417 95 L 423 95 L 423 219 L 417 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="297.7" y="104.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{1,1}"></div></foreignObject><foreignObject x="353.7" y="104.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{1,2}"></div></foreignObject><foreignObject x="297.7" y="142.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{2,1}"></div></foreignObject><foreignObject x="353.7" y="142.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{2,2}"></div></foreignObject><foreignObject x="297.7" y="180.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{3,1}"></div></foreignObject><foreignObject x="353.7" y="180.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{3,2}"></div></foreignObject><text x="360.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="278.6" y="214.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dH^{\text{out}}"></div></foreignObject></g>
<g data-key="sb-a2" data-only="1"><path d="M424 157 L472 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m2" data-only="1"><rect x="480" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="536" y1="100" x2="536" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="480" y1="138" x2="592" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="480" y1="176" x2="592" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 479 95 L 473 95 L 473 219 L 479 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 593 95 L 599 95 L 599 219 L 593 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="477.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{1,1}"></div></foreignObject><foreignObject x="533.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{1,2}"></div></foreignObject><foreignObject x="477.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{2,1}"></div></foreignObject><foreignObject x="533.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{2,2}"></div></foreignObject><foreignObject x="477.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{3,1}"></div></foreignObject><foreignObject x="533.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{3,2}"></div></foreignObject><text x="536.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><text x="536.0" y="236" text-anchor="middle" font-size="14" font-weight="700" fill="#111">dH</text></g>
<g data-key="sb-fb" data-only="1"><path d="M712 246 L712 264 L536 264 L536 249" stroke="#C30B0A" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#sb-ar)"/><foreignObject x="463.2" y="264.7" width="322" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.923;font-size:12px;color:#A30908;font-weight:400"><span><span data-tex="\Delta"></span>: t+1 жолы <span data-tex="W_{hh}^{\top}"></span> арқылы <span data-tex="dH"></span> матрицасының t жолына барады</span></div></foreignObject></g>
<g data-key="sb-a3" data-only="1"><path d="M600 157 L648 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m3" data-only="1"><rect x="656" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="712" y1="100" x2="712" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="656" y1="138" x2="768" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="656" y1="176" x2="768" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 655 95 L 649 95 L 649 219 L 655 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 769 95 L 775 95 L 775 219 L 769 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="657.1" y="104.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{1,1}"></div></foreignObject><foreignObject x="713.1" y="104.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{1,2}"></div></foreignObject><foreignObject x="657.1" y="142.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{2,1}"></div></foreignObject><foreignObject x="713.1" y="142.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{2,2}"></div></foreignObject><foreignObject x="657.1" y="180.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{3,1}"></div></foreignObject><foreignObject x="713.1" y="180.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{3,2}"></div></foreignObject><text x="712.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="626.2" y="214.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\Delta"></div></foreignObject></g>
<g data-key="sb-c1" data-only="1"><path d="M776 157 L912 157 L912 304 L20 304 L20 426 L50 426" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m4" data-only="1"><rect x="60" y="350" width="112" height="152" fill="#C30B0A" fill-opacity="0.12"/><line x1="116" y1="350" x2="116" y2="502" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="388" x2="172" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="426" x2="172" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="464" x2="172" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 507 L 59 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 173 345 L 179 345 L 179 507 L 173 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="57.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="113.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="57.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="113.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><foreignObject x="57.4" y="430.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{3,1}"></div></foreignObject><foreignObject x="113.4" y="430.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{3,2}"></div></foreignObject><foreignObject x="57.4" y="468.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{4,1}"></div></foreignObject><foreignObject x="113.4" y="468.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{4,2}"></div></foreignObject><text x="116.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="56.3" y="502.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><rect x="290" y="350" width="160" height="114" fill="#3576C0" fill-opacity="0.1"/><line x1="330" y1="350" x2="330" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="370" y1="350" x2="370" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="410" y1="350" x2="410" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="290" y1="388" x2="450" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="290" y1="426" x2="450" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 289 345 L 283 345 L 283 469 L 289 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 451 345 L 457 345 L 457 469 L 451 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="281.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="321.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="361.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,3}"></div></foreignObject><foreignObject x="401.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,4}"></div></foreignObject><foreignObject x="281.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="321.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="361.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,3}"></div></foreignObject><foreignObject x="401.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,4}"></div></foreignObject><foreignObject x="281.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="321.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><foreignObject x="361.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,3}"></div></foreignObject><foreignObject x="401.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,4}"></div></foreignObject><text x="370.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="327.6" y="464.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><path d="M280 407 L232 407" stroke="#3576C0" stroke-width="2.2" fill="none" marker-end="url(#sb-arb)"/><foreignObject x="231.1" y="378.7" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\cdot \Delta"></div></foreignObject><text x="186" y="373" font-size="12" fill="#5E5850">&lt;BOS&gt;</text><text x="186" y="411" font-size="12" fill="#5E5850">you</text><text x="186" y="449" font-size="12" fill="#5E5850">will</text><text x="186" y="487" font-size="12" fill="#5E5850">pass</text><rect x="500" y="350" width="112" height="76" fill="#C30B0A" fill-opacity="0.12"/><line x1="556" y1="350" x2="556" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="500" y1="388" x2="612" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 613 345 L 619 345 L 619 431 L 613 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="497.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="553.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="497.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="553.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text x="556.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 2</text><foreignObject x="470.2" y="426.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hh}"></div></foreignObject><rect x="660" y="350" width="200" height="76" fill="#C30B0A" fill-opacity="0.12"/><line x1="710" y1="350" x2="710" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="350" x2="760" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="810" y1="350" x2="810" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="660" y1="388" x2="860" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 659 345 L 653 345 L 653 431 L 659 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 431 L 861 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="654.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="704.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="754.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,3}"></div></foreignObject><foreignObject x="804.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,4}"></div></foreignObject><foreignObject x="654.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="704.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><foreignObject x="754.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,3}"></div></foreignObject><foreignObject x="804.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,4}"></div></foreignObject><text x="760.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 4</text><foreignObject x="678.6" y="426.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hy}"></div></foreignObject><foreignObject x="500.0" y="465.3" width="258" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_h"></span>: <span data-tex="\Delta"></span> жолдарының қосындысы</span></div></foreignObject><foreignObject x="500.0" y="487.3" width="274" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_y"></span>: <span data-tex="dZ"></span> жолдарының қосындысы</span></div></foreignObject></g>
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
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sb-m0 sb-tab0 sb-f0" data-focus="sb-f0"><div class="step-kicker">1-қадам · шығыс</div><h4>dZ</h4><p>Әр жол: <span class="math-inline" data-tex="dz_t=(\hat y_t-y_t)/T"></span>. Барлық такт бір-бірінен тәуелсіз басталады.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-tab1 sb-f1" data-focus="sb-f1"><div class="step-kicker">2-қадам · шығыс қабаты</div><h4><span class="math-inline" data-tex="dZ\to dH^{\text{out}}"></span></h4><p><span class="math-inline" data-tex="dh^{\text{out}}_{t,i}=\sum_k dz_{t,k}W^{hy}_{i,k}"></span>: dZ жолын <span class="math-inline" data-tex="W_{hy}"></span> жолына көбейтеміз. Төрт сан екі санға жиналады.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-tab2 sb-f2" data-focus="sb-f2"><div class="step-kicker">3-қадам · уақыт арқылы</div><h4><span class="math-inline" data-tex="dH^{\text{out}}\to dH"></span></h4><p><span class="math-inline" data-tex="dh_{t,i}=dh^{\text{out}}_{t,i}+\sum_k \delta_{t+1,k}W^{hh}_{i,k}"></span>. Үзік сызық болашақ тактінің үлесін көрсетеді: ол келесі қадамда пайда болатын Δ матрицасының t+1 жолынан келеді. Сондықтан жолдар төменнен жоғары есептеледі: t = 3, 2, 1.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-a3 sb-m3 sb-tab3 sb-f3" data-focus="sb-f3"><div class="step-kicker">4-қадам · tanh</div><h4><span class="math-inline" data-tex="dH\to\Delta"></span></h4><p>Элемент бойынша <span class="math-inline" data-tex="\delta_{t,i}=dh_{t,i}\,(1-h_{t,i}^2)"></span>. Енді ілмек тұйықталды: Δ матрицасының t жолы dH матрицасының t−1 жолына қайтады.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-a3 sb-m3 sb-c1 sb-m4 sb-tab4 sb-f4" data-focus="sb-f4"><div class="step-kicker">5-қадам · ортақ салмақтар</div><h4><span class="math-inline" data-tex="\Delta\to dW,\ db"></span></h4><p><span class="math-inline" data-tex="dW^{xh}_{j,i}=\sum_t x_{t,j}\,\delta_{t,i}"></span>: X бағандарын Δ матрицасына көбейтеміз. Дәл солай <span class="math-inline" data-tex="dW_{hh}=\sum_t h_{t-1}^{\top}\delta_t"></span>, <span class="math-inline" data-tex="dW_{hy}=\sum_t h_t^{\top}dz_t"></span>, ал ығысулардың градиенттері жолдардың қосындысына тең.</p></div>
  </div>
</div>
<p class="stage-hint">Толық backward: dZ → dHᵒᵘᵗ → dH → Δ → dW, ал Δ → dH ілмегі градиентті уақыт бойынша жеткізеді.</p>


### Сандармен backward

<p>
  Енді сол тізбек сандармен. <span class="math-inline" data-tex="dZ=(\hat Y-Y)/3"></span> мәнінен бастаймыз: әр жолда бір теріс ұяшық (дұрыс токен) және үш оң ұяшық бар. Үзік ілмек болашақтың үлесін <span class="math-inline" data-tex="dH"></span> матрицасының алғашқы екі жолына ғана қосады: соңғы тактінің болашағы жоқ. Ал <span class="math-inline" data-tex="dW_{xh}"></span> матрицасында тұтас нөлдік жол пайда болады: pass токені кірісте жоқ, сондықтан оның салмақтар жолы бірде-бір үлес алмайды.
</p>

<div class="stage numeric-stage" id="stageBN" tabindex="0" aria-label="Кері өтудің сандары">
  <div class="stage-figure">
<svg id="bn-svg" class="rnn-svg" viewBox="0 0 960 545" role="img" aria-label="Кері өтудің тактілер бойынша сандары">
<style>#bn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker><marker id="bn-arb" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="112.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dZ (шығыс)</text><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="296.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dHᵒᵘᵗ (шығыс қабаты)</text><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dH (+ болашақ)</text><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="622.2" y="16.7" width="84" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\Delta\ (tanh)"></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="848.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dW, db</text><text x="480" y="62" text-anchor="middle" font-size="12" fill="#5E5850">градиент қабаттар бойынша төмен, такт жолдары бойынша жоғары жүреді</text>
<g data-key="bn-m0" data-only="1"><rect x="40" y="100" width="50" height="38" fill="rgb(255,204,204)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="100" width="50" height="38" fill="rgb(255,150,150)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="100" width="50" height="38" fill="rgb(255,215,215)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="100" width="50" height="38" fill="rgb(255,222,222)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="138" width="50" height="38" fill="rgb(255,224,224)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="138" width="50" height="38" fill="rgb(255,217,217)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="138" width="50" height="38" fill="rgb(255,164,164)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="138" width="50" height="38" fill="rgb(255,213,213)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="176" width="50" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="176" width="50" height="38" fill="rgb(255,203,203)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="176" width="50" height="38" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="176" width="50" height="38" fill="rgb(255,164,164)" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 219 L 241 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="140.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="67.2" y="214.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dZ"></div></foreignObject></g>
<g data-key="bn-a1" data-only="1"><path d="M248 157 L296 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m1" data-only="1"><rect x="304" y="100" width="56" height="38" fill="rgb(255,156,156)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="100" width="56" height="38" fill="rgb(255,172,172)" stroke="#C9C2B8" stroke-width="1"/><rect x="304" y="138" width="56" height="38" fill="rgb(255,178,178)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="138" width="56" height="38" fill="rgb(255,238,238)" stroke="#C9C2B8" stroke-width="1"/><rect x="304" y="176" width="56" height="38" fill="rgb(255,229,229)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="176" width="56" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><path d="M 303 95 L 297 95 L 297 219 L 303 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 417 95 L 423 95 L 423 219 L 417 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="360.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="278.6" y="214.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dH^{\text{out}}"></div></foreignObject></g>
<g data-key="bn-a2" data-only="1"><path d="M424 157 L472 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m2" data-only="1"><rect x="480" y="100" width="56" height="38" fill="rgb(255,178,178)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="100" width="56" height="38" fill="rgb(255,165,165)" stroke="#C9C2B8" stroke-width="1"/><rect x="480" y="138" width="56" height="38" fill="rgb(255,176,176)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="138" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="480" y="176" width="56" height="38" fill="rgb(255,229,229)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="176" width="56" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><path d="M 479 95 L 473 95 L 473 219 L 479 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 593 95 L 599 95 L 599 219 L 593 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="536.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><text x="536.0" y="236" text-anchor="middle" font-size="14" font-weight="700" fill="#111">dH</text></g>
<g data-key="bn-fb" data-only="1"><path d="M712 246 L712 264 L536 264 L536 249" stroke="#C30B0A" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#bn-ar)"/><foreignObject x="463.2" y="264.7" width="322" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.923;font-size:12px;color:#A30908;font-weight:400"><span><span data-tex="\Delta"></span>: t+1 жолы <span data-tex="W_{hh}^{\top}"></span> арқылы <span data-tex="dH"></span> матрицасының t жолына барады</span></div></foreignObject></g>
<g data-key="bn-a3" data-only="1"><path d="M600 157 L648 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m3" data-only="1"><rect x="656" y="100" width="56" height="38" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="100" width="56" height="38" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="656" y="138" width="56" height="38" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="138" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="656" y="176" width="56" height="38" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="176" width="56" height="38" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><path d="M 655 95 L 649 95 L 649 219 L 655 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 769 95 L 775 95 L 775 219 L 769 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="712.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="626.2" y="214.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\Delta"></div></foreignObject></g>
<g data-key="bn-c1" data-only="1"><path d="M776 157 L912 157 L912 304 L20 304 L20 426 L50 426" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m4" data-only="1"><rect x="60" y="350" width="56" height="38" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="350" width="56" height="38" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="388" width="56" height="38" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="388" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="426" width="56" height="38" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="426" width="56" height="38" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="464" width="56" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="464" width="56" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 507 L 59 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 173 345 L 179 345 L 179 507 L 173 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="116.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="56.3" y="502.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><rect x="290" y="350" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="290" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="388" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="290" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="426" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><path d="M 289 345 L 283 345 L 283 469 L 289 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 451 345 L 457 345 L 457 469 L 451 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><text x="310.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="350.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="390.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="430.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="310.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="350.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="390.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="430.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="310.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="350.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="390.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="430.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="370.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="327.6" y="464.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><path d="M280 407 L232 407" stroke="#3576C0" stroke-width="2.2" fill="none" marker-end="url(#bn-arb)"/><foreignObject x="231.1" y="378.7" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\cdot \Delta"></div></foreignObject><text x="186" y="373" font-size="12" fill="#5E5850">&lt;BOS&gt;</text><text x="186" y="411" font-size="12" fill="#5E5850">you</text><text x="186" y="449" font-size="12" fill="#5E5850">will</text><text x="186" y="487" font-size="12" fill="#5E5850">pass</text><rect x="500" y="350" width="56" height="38" fill="rgb(255,208,208)" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="350" width="56" height="38" fill="rgb(255,236,236)" stroke="#C9C2B8" stroke-width="1"/><rect x="500" y="388" width="56" height="38" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="388" width="56" height="38" fill="rgb(255,239,239)" stroke="#C9C2B8" stroke-width="1"/><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 613 345 L 619 345 L 619 431 L 613 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="556.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 2</text><foreignObject x="470.2" y="426.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hh}"></div></foreignObject><rect x="660" y="350" width="50" height="38" fill="rgb(255,219,219)" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="350" width="50" height="38" fill="rgb(255,195,195)" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="350" width="50" height="38" fill="rgb(255,221,221)" stroke="#C9C2B8" stroke-width="1"/><rect x="810" y="350" width="50" height="38" fill="rgb(255,196,196)" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="388" width="50" height="38" fill="rgb(255,241,241)" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="388" width="50" height="38" fill="rgb(255,175,175)" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="388" width="50" height="38" fill="rgb(255,202,202)" stroke="#C9C2B8" stroke-width="1"/><rect x="810" y="388" width="50" height="38" fill="rgb(255,222,222)" stroke="#C9C2B8" stroke-width="1"/><path d="M 659 345 L 653 345 L 653 431 L 659 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 431 L 861 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="760.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 4</text><foreignObject x="678.6" y="426.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hy}"></div></foreignObject><foreignObject x="500.0" y="465.3" width="274" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_h"></span>: <span data-tex="\Delta"></span> жолдарының қосындысы</span></div></foreignObject><foreignObject x="500.0" y="487.3" width="403" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_y"></span>: <span data-tex="dZ"></span> жолдарының қосындысы</span></div></foreignObject></g>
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
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bn-m0 bn-tab0 bn-f0" data-focus="bn-f0"><div class="step-kicker">1-қадам · dZ</div><h4>Болжам минус шындық</h4><div class="math-display" data-bwdn-tex="bz"></div><p>Модель токендерді ажыратпайды дерлік, сондықтан түзетулер шағын. Бірақ әр жолда дәл бір теріс ұяшық бар, ол дұрыс токендікі: оның ықтималдығын көтеру, қалғандарын төмендету керек.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-tab1 bn-f1" data-focus="bn-f1"><div class="step-kicker">2-қадам · dHᵒᵘᵗ</div><h4>Шығыс қабаты градиентті таратады</h4><div class="math-display" data-bwdn-tex="bo"></div><p>Әр жол <span class="math-inline" data-tex="dz_t"></span> векторын <span class="math-inline" data-tex="W_{hy}^{\top}"></span> матрицасына көбейтуден шыққан: төрт сан екі санға жиналады, жадтың әр координатасына бір саннан.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-tab2 bn-f2" data-focus="bn-f2"><div class="step-kicker">3-қадам · dH</div><h4>Болашақ қазіргіге қосылады</h4><div class="math-display" data-bwdn-tex="bh"></div><p>Үшінші жол өзгермейді: <span class="math-inline" data-tex="\delta_4=0"></span>. Бірінші жолда болашақтың −0,065 үлесі бірінші координатаны айтарлықтай жылжытады: <span class="math-inline" data-tex="h_1"></span> өз шығысына да, кейінгі екі тактіге де жауап береді.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-a3 bn-m3 bn-tab3 bn-f3" data-focus="bn-f3"><div class="step-kicker">4-қадам · Δ</div><h4>tanh сигналды әлсіретеді</h4><div class="math-display" data-bwdn-tex="bd"></div><p>Барлық <span class="math-inline" data-tex="1-h^2"></span> көбейткіштері бірден кіші. Ең қатты бәсеңдейтіні бірінші тактінің бірінші координатасы (0,712), онда <span class="math-inline" data-tex="|h|"></span> ең үлкен.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-a3 bn-m3 bn-c1 bn-m4 bn-tab4 bn-f4" data-focus="bn-f4"><div class="step-kicker">5-қадам · dW және db</div><h4>Тактілер бойынша қосынды</h4><div class="math-display" data-bwdn-tex="bw"></div><div class="math-display" data-bwdn-tex="bw2"></div><p><span class="math-inline" data-tex="dW_{xh}"></span> матрицасының pass жолы нөлдерден тұрады: бұл токен бірде-бір рет кіріс болмаған. Қалған үш жол Δ жолдарын қайталайды, өйткені X жолдары one-hot түрінде жазылған.</p></div>
  </div>
</div>
<p class="stage-hint">dW_xh матрицасының нөлдік жолы one-hot кірістен тікелей шығады: Xᵀ Δ жолдарын таңдап алады, ал pass жолына таңдайтын ештеңе жоқ.</p>

<div class="callout-red">
  <strong>Уақыт бойынша градиент тез әлсірейді.</strong> Бір такт артқа жылжығанның өзінде болашақтың <span class="math-inline" data-tex="dh_1"></span> градиентіндегі үлесі өз үлесінен айтарлықтай аз: <span class="math-inline" data-tex="-0{,}065\ \text{және}\ 0{,}266"></span>. Артқа қарай әр келесі такт сигналды қайтадан <span class="math-inline" data-tex="W_{hh}^{\top}"></span> матрицасына және <span class="math-inline" data-tex="1-h^2\le1"></span> мәніне көбейтеді. Үш сөзден тұратын сөйлемде бұл байқалмайды, ал үш жүз сөзде алғашқы токендер сигнал алмайды дерлік. Бұл өшетін градиент, қарапайым RNN-нің басты әлсіздігі.
</div>


### Градиентті тексеру және оқыту қадамы

<p>
  Аналитикалық градиентті сандық градиентпен салыстыру оңай: бір параметрді екі жаққа кішкентай <span class="math-inline" data-tex="\varepsilon"></span> мәніне жылжытып, loss айырмасын <span class="math-inline" data-tex="2\varepsilon"></span> мәніне бөлеміз. Оныншы таңбаға дейін сәйкес келсе, қорытып шығаруда қате жоқ.
</p>

<div class="worked-example">
  <div class="worked-label">Орталық айырмалармен тексеру · ε = 10⁻⁶</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>dW_xh және dW_hh бойынша ең үлкен айырма</span>
      <div class="math-display worked-math" data-tex="\max|dW-dW_{\text{сан}}|\approx8{,}3\cdot10^{-11}"></div>
    </div>
    <div class="worked-cell">
      <span>db_h және db_y бойынша</span>
      <div class="math-display worked-math" data-tex="\max|db-db_{\text{сан}}|\approx1{,}2\cdot10^{-10}"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>dW_hy бойынша</span>
      <div class="math-display worked-math" data-tex="\max|dW_{hy}-dW_{hy,\text{сан}}|\approx2{,}2\cdot10^{-10}"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="10^{-10}"></span> шамасындағы айырмалар дөңгелектеуден туады. Тактілер бойынша қосынды мен болашақтың үлесін қоса алғанда, аналитикалық BPTT дұрыс.</p>
</div>

<p>
  Градиенттік түсудің бір қадамы қалды. Әр параметрден <span class="math-inline" data-tex="\eta\cdot\text{градиент}"></span> көбейтіндісін шегеріп, сол сөйлемде loss мәнін қайта есептейміз.
</p>

<div class="math-display" data-tex="W_{xh}\leftarrow W_{xh}-\eta\,dW_{xh},\quad W_{hh}\leftarrow W_{hh}-\eta\,dW_{hh},\quad W_{hy}\leftarrow W_{hy}-\eta\,dW_{hy},\quad b_h\leftarrow b_h-\eta\,db_h,\quad b_y\leftarrow b_y-\eta\,db_y"></div>

<div class="worked-example">
  <div class="worked-label">Бір қадам · η = 0,5</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Қадамға дейінгі loss</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 1{,}5192"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Қадамнан кейінгі loss</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 1{,}3478"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> дұрыс градиентпен жасалған бір қадам қатені <span class="math-inline" data-tex="\log 4\approx1{,}386"></span> мәнінен төмен түсірді: бұл сөйлемде желі енді кездейсоқ болжаудан жақсы.</p>
</div>

### W<sub>xh</sub> үшін бір қадам қандай болады

<p>
  Ереже қарапайым: әр салмақтан оқыту жылдамдығы мен оның градиентінің көбейтіндісін шегереміз. Төменде <span class="math-inline" data-tex="W_{xh}"></span> кіріс матрицасы үшін сол амал сандармен көрсетілген; екінші қадамда pass токенінің жолы ерекшеленген: ондағы градиент нөл, салмақтар өзгермейді.
</p>

<div class="stage numeric-stage" id="stageGD" tabindex="0" aria-label="Кіріс матрицасы үшін градиенттік түсудің бір қадамы">
  <div class="stage-figure">
<svg id="gd-svg" class="rnn-svg" viewBox="0 0 960 420" role="img" aria-label="Кіріс матрицасы үшін градиенттік түсудің бір қадамы">
<style>#gd-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="gd-arrow2" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs><foreignObject x="30.0" y="5.2" width="566" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111;font-weight:700"><span><span data-tex="W_{xh}"></span> үшін градиенттік түсу қадамы</span></div></foreignObject>
<foreignObject x="30.0" y="35.3" width="709" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_{xh}"></span> көрсетілген; қалған параметрлер де осылай жаңарады.</span></div></foreignObject>
<g data-key="gd-base"><rect x="150" y="110" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="110" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="146" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="146" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="182" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="182" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="218" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="218" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><path d="M 149 105 L 143 105 L 143 259 L 149 259" fill="none" stroke="#C29E08" stroke-width="1.8"/><path d="M 279 105 L 285 105 L 285 259 L 279 259" fill="none" stroke="#C29E08" stroke-width="1.8"/><text x="214.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="154.3" y="254.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="W_{xh}\ (\text{бұрын)}"></div></foreignObject><text x="138" y="132" text-anchor="end" font-size="13" fill="#5E5850">&lt;BOS&gt;</text><text x="138" y="168" text-anchor="end" font-size="13" fill="#5E5850">you</text><text x="138" y="204" text-anchor="end" font-size="13" fill="#5E5850">will</text><text x="138" y="240" text-anchor="end" font-size="13" fill="#5E5850">pass</text><text x="334" y="187" text-anchor="middle" font-size="18" fill="#111">− 0,5 ×</text><rect x="390" y="110" width="64" height="36" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="110" width="64" height="36" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="146" width="64" height="36" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="146" width="64" height="36" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="182" width="64" height="36" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="182" width="64" height="36" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="218" width="64" height="36" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="218" width="64" height="36" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><path d="M 389 105 L 383 105 L 383 259 L 389 259" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 519 105 L 525 105 L 525 259 L 519 259" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="454.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="420.3" y="254.0" width="67" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><text x="579" y="187" text-anchor="middle" font-size="20" fill="#111">=</text><rect x="640" y="110" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="110" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="146" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="146" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="182" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="182" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="218" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="218" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 639 105 L 633 105 L 633 259 L 639 259" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 769 105 L 775 105 L 775 259 L 769 259" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="704.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="639.9" y="254.0" width="128" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="W_{xh}\ (\text{кейін)}"></div></foreignObject><text x="782" y="132" font-size="13" fill="#5E5850">&lt;BOS&gt;</text><text x="782" y="168" font-size="13" fill="#5E5850">you</text><text x="782" y="204" font-size="13" fill="#5E5850">will</text><text x="782" y="240" font-size="13" fill="#5E5850">pass</text><rect x="60" y="310" width="360" height="90" rx="12" class="formula-bg"/><text x="240" y="342" text-anchor="middle" class="v-small">Қадамға дейінгі loss</text><foreignObject x="166.0" y="341.8" width="148" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#C30B0A;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M430 355 L470 355" class="edge-green" marker-end="url(#gd-arrow2)"/><rect x="500" y="310" width="360" height="90" rx="12" class="formula-bg"/><text x="680" y="342" text-anchor="middle" class="v-small">Қадамнан кейінгі loss (сол сөйлем)</text><foreignObject x="606.0" y="341.8" width="148" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#73B222;font-weight:400" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="gd-hl" data-only="1"><rect x="150" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="390" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="640" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gd-base" data-focus="gd-base"><div class="step-kicker">1-қадам · бүкіл матрица</div><h4><span class="math-inline" data-tex="W_{xh}\leftarrow W_{xh}-\eta\,dW_{xh}"></span></h4><div class="math-display" data-tex="\begin{gathered}W_{xh}-0{,}5\cdot dW_{xh}=\begin{bmatrix}0{,}50&amp;-0{,}40\\0{,}20&amp;0{,}90\\-0{,}60&amp;0{,}30\\0{,}70&amp;0{,}10\end{bmatrix}-0{,}5\cdot\begin{bmatrix}0{,}143&amp;-0{,}189\\-0{,}168&amp;-0{,}008\\-0{,}045&amp;-0{,}053\\0&amp;0\end{bmatrix}\\=\begin{bmatrix}0{,}429&amp;-0{,}305\\0{,}284&amp;0{,}904\\-0{,}577&amp;0{,}326\\0{,}700&amp;0{,}100\end{bmatrix}\\\mathcal L:\ 1{,}5192\ \to\ 1{,}3478\end{gathered}"></div><p>Сегіз ұяшықтың әрқайсысы бөлек жаңарады: ескі салмақтан градиенттің <span class="math-inline" data-tex="\eta=0{,}5"></span> бөлігі шегеріледі. Сол сөйлемдегі loss 1,5192-ден 1,3478-ге төмендейді.</p></div>
    <div class="step-panel" data-on="gd-base gd-hl" data-focus="gd-hl"><div class="step-kicker">2-қадам · бір жол</div><h4>pass жолы жылжымады</h4><p><span class="math-inline" data-tex="W_{xh}"></span> матрицасының pass ұяшықтары: <span class="math-inline" data-tex="0{,}7-0{,}5\cdot0=0{,}7"></span> және <span class="math-inline" data-tex="0{,}1-0{,}5\cdot0=0{,}1"></span>. Forward кезінде сигнал өткен салмақтар ғана өзгереді: алғашқы үш жолда жылжу дәл <span class="math-inline" data-tex="-\eta\,\delta_t"></span>.</p></div>
  </div>
</div>
<p class="stage-hint">W_hh, W_hy, b_h және b_y дәл солай жаңарады: η мен олардың градиентінің көбейтіндісі шегеріледі.</p>

<div class="callout">
  <strong>Градиент дұрыс, қадам жұмыс істейді.</strong> Сөйлемді loss-қа дейін алға өткіздік, туындыны уақыт бойынша әр салмаққа дейін кері қайтардық, оны сандық туындымен салыстырдық және оқыту қадамын жасадық. Кез келген рекуррентті желіні оқыту осындай циклдерден тұрады, тек онда жасырын күй жүздеген есе кең, ал сөйлемдер миллиондап саналады.
</div>

---

## 5-бөлім. Өшетін градиент және клиппинг

<p>
  Төртінші бөлімде алыс қадамның үлесі <code>∂h<sup>t</sup>/∂h<sup>t−1</sup></code> көбейткіштерінің тізбегінен, яғни якобиандар көбейтіндісінен өтті. Ол геометриялық прогрессия сияқты өзгереді. Оны жоғарыдан шамалап бағалайық: <code>tanh</code> туындысы бірден аспайды, сондықтан бәрі <code>W<sub>hh</sub></code> матрицасының спектрлік нормасына тіреледі.
</p>

<div class="math-display" data-tex="\left\| \frac{\partial h_T}{\partial h_k} \right\| \;\le\; \left(\left\| W_{hh}\right\|\right)^{T-k}"></div>

<p>
  Норма бірден кіші болса, градиент экспоненциалды түрде өшеді, желі тек қысқа тәуелділіктерді үйренеді. Үлкен болса, градиент жарылады, бір батч жинақталған барлық салмақты бүлдіруі мүмкін. Өшу loss мәнінен байқалмайды, ал жарылу loss ішіндегі <code>NaN</code> арқылы бірден көрінеді.
</p>

<p>
  Бір тактінің күшейтуін, яғни бір якобианның нормасын <span class="math-inline" data-tex="\gamma"></span> деп белгілейік. Сонда <code>k</code> қадам артқа өткенде градиент шамамен <span class="math-inline" data-tex="\gamma^{k}"></span> мәніне көбейтіледі. <span class="math-inline" data-tex="\gamma"></span> мәнін жылжытып, бұл көбейткіштің қалай өзгеретінін қараңыз: тік шкала логарифмдік, әр торкөз шаманың үш ретіне сәйкес.
</p>

<div class="slider-stage" id="stageDecay" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnDecay" viewBox="0 0 680 420" role="img" aria-label="Артқа жасалған қадамдар санына байланысты градиенттің жинақталған көбейткіші">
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
<text x="648" y="400" text-anchor="end" class="rn-cap">уақыт бойынша артқа қадам саны</text>
<text x="96" y="252" font-size="13" fill="#A30908">осы жолақтан төмен градиентті нөлден ажырату мүмкін емес дерлік</text>
<path id="rnDecayCurve" fill="none" stroke="#C30B0A" stroke-width="4" stroke-linecap="round"></path>
<circle id="rnDecayDot" cx="648" cy="234" r="8" fill="#C30B0A" stroke="#fff" stroke-width="3"></circle>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnDecayRange">Тактінің күшейтуі γ</label>
<input id="rnDecayRange" type="range" min="0.3" max="1.4" step="0.01" value="0.49">
<div id="rnDecayG" class="live-number">0.49</div>
<div class="live-caption">бір якобианның нормасы; біздің мысалда ≈ 0.49</div>
<div id="rnDecayM" class="live-number small" style="color:#A30908">8·10⁻⁷</div>
<div class="live-caption">20 тактіден кейінгі көбейткіш</div>
<div id="rnDecayK" class="live-number small">20</div>
<div class="live-caption">осынша тактіден кейін сигнал 10⁻⁶-дан төмен түседі</div>
</div>
</div>
</div>
<p class="stage-hint">«Үйренеді» мен «үйренбейді» арасындағы шекара өте тар: γ = 0.9 сигналды он бес шақты такт бойы ұстайды, ал γ = 1.1 сол уақытта оны жеті есеге жуық күшейтеді.</p>

<div class="callout-red">
  <strong>Неге γ = 1 деп қоя салуға болмайды.</strong> Күшейту салмақтарға да, күйге де тәуелді: <code>1 − h²</code> көбейткіші әр тактіде және әр координатада өзгереді. Дәл бірді ұстап тұру мүмкін емес, ал кез келген тұрақты ауытқу экспоненциалды түрде жиналады. Қақпалы ұяшықтар мұны басқаша шешеді: олар күйді матрицаға көбейтпей, қосу арқылы тасымалдайтын жол енгізеді.
</div>

### Нағыз оқытудағы өшу

<p>
  Үш сөзден тұратын сөйлемде өшу көрінбейді: такт тым аз. Жауабы тек алыстағы токенге тәуелді есепті алайық. Ұзындығы <code>T</code> болатын тізбек A немесе B-ден басталады, одан кейін <code>T − 1</code> кездейсоқ x және y токені келеді, ал соңғы тактіде желі бірінші токенді атауы керек. <code>H = 8</code> болатын RNN Adam-мен 3000 қадам, клиппингпен, әр ұзындыққа бес реттен оқытылды. <code>T</code> = 10, 20 және 30 болғанда есепті бес іске қосудың бәрі шешеді, <code>T = 50</code> болғанда бірде-біреуі шешпейді: дәлдік кездейсоқ болжаудағыдай 50 % шамасында қалады.
</p>

<p>
  Төменде ұзындық 50 болғанда әр тактіге градиенттің қаншасы жететіні көрсетілген. Оқытуға дейін бірінші токенге соңғы такт градиентінің 5,3·10<sup>−14</sup> бөлігі, оқытудан кейін 9,4·10<sup>−9</sup> бөлігі жетеді. Желі жауап пен бірінші токеннің байланысын үйрене алмайды: ол байланыстан салмақтарға градиент жетпейді дерлік.
</p>

<div class="stage-figure"><svg viewBox="0 0 680 420" role="img" aria-label="Ұзындығы 50 жад есебіндегі RNN градиентінің тактілер бойынша нормасы" style="display:block;width:100%;max-width:680px;margin:0 auto"><line x1="70" y1="360.0" x2="650" y2="360.0" class="rn-grid"/><text x="62" y="364.0" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−14</tspan></text><line x1="70" y1="314.3" x2="650" y2="314.3" class="rn-grid"/><text x="62" y="318.3" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−12</tspan></text><line x1="70" y1="268.6" x2="650" y2="268.6" class="rn-grid"/><text x="62" y="272.6" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−10</tspan></text><line x1="70" y1="222.9" x2="650" y2="222.9" class="rn-grid"/><text x="62" y="226.9" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−8</tspan></text><line x1="70" y1="177.1" x2="650" y2="177.1" class="rn-grid"/><text x="62" y="181.1" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−6</tspan></text><line x1="70" y1="131.4" x2="650" y2="131.4" class="rn-grid"/><text x="62" y="135.4" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−4</tspan></text><line x1="70" y1="85.7" x2="650" y2="85.7" class="rn-grid"/><text x="62" y="89.7" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−2</tspan></text><line x1="70" y1="40.0" x2="650" y2="40.0" class="rn-grid"/><text x="62" y="44.0" text-anchor="end" class="rn-tick">1</text><text x="70.0" y="380" text-anchor="middle" class="rn-tick">1</text><text x="176.5" y="380" text-anchor="middle" class="rn-tick">10</text><text x="294.9" y="380" text-anchor="middle" class="rn-tick">20</text><text x="413.3" y="380" text-anchor="middle" class="rn-tick">30</text><text x="531.6" y="380" text-anchor="middle" class="rn-tick">40</text><text x="650.0" y="380" text-anchor="middle" class="rn-tick">50</text><line x1="70" y1="360" x2="650" y2="360" class="rn-axis"/><line x1="70" y1="40" x2="70" y2="360" class="rn-axis"/><text x="650" y="404" text-anchor="end" class="rn-cap">такт нөмірі (1 = бірінші токен, 50 = жауап)</text><text x="70" y="26" class="rn-cap">тактідегі h бойынша градиент нормасы, соңғы тактіге қатысты үлес</text><path d="M70.0 343.5 L81.8 336.4 L93.7 329.6 L105.5 324.3 L117.3 319.9 L129.2 316.4 L141.0 312.0 L152.9 304.5 L164.7 295.7 L176.5 287.2 L188.4 279.9 L200.2 273.7 L212.0 268.7 L223.9 264.8 L235.7 261.5 L247.6 256.2 L259.4 247.7 L271.2 238.6 L283.1 230.5 L294.9 223.6 L306.7 217.7 L318.6 213.0 L330.4 209.5 L342.2 206.2 L354.1 200.1 L365.9 190.9 L377.8 181.8 L389.6 174.1 L401.4 167.3 L413.3 161.7 L425.1 157.4 L436.9 154.1 L448.8 150.7 L460.6 143.5 L472.4 134.0 L484.3 125.2 L496.1 117.7 L508.0 111.2 L519.8 106.0 L531.6 102.0 L543.5 99.2 L555.3 95.3 L567.1 86.6 L579.0 76.9 L590.8 68.3 L602.7 61.4 L614.5 55.1 L626.3 51.4 L638.2 44.2 L650.0 40.0" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-dasharray="8 6" stroke-linejoin="round"/><line x1="110" y1="250" x2="140" y2="250" stroke="#C30B0A" stroke-width="3.2" stroke-dasharray="8 6"/><text x="150" y="255" font-size="14" fill="#111" font-family="Helvetica, Arial, sans-serif">оқытуға дейін</text><path d="M70.0 223.5 L81.8 218.4 L93.7 214.4 L105.5 210.6 L117.3 206.8 L129.2 203.0 L141.0 199.2 L152.9 195.4 L164.7 191.6 L176.5 187.7 L188.4 183.9 L200.2 180.1 L212.0 176.3 L223.9 172.5 L235.7 168.7 L247.6 164.9 L259.4 161.1 L271.2 157.3 L283.1 153.5 L294.9 149.7 L306.7 145.9 L318.6 142.1 L330.4 138.2 L342.2 134.4 L354.1 130.6 L365.9 126.8 L377.8 123.0 L389.6 119.2 L401.4 115.4 L413.3 111.6 L425.1 107.8 L436.9 104.0 L448.8 100.2 L460.6 96.4 L472.4 92.7 L484.3 88.9 L496.1 85.1 L508.0 81.3 L519.8 77.6 L531.6 73.9 L543.5 70.2 L555.3 66.4 L567.1 62.7 L579.0 59.2 L590.8 55.8 L602.7 52.2 L614.5 48.6 L626.3 45.4 L638.2 43.2 L650.0 40.0" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-linejoin="round"/><line x1="110" y1="274" x2="140" y2="274" stroke="#C30B0A" stroke-width="3.2"/><text x="150" y="279" font-size="14" fill="#111" font-family="Helvetica, Arial, sans-serif">3000 қадамнан кейін</text></svg></div>

<p class="stage-hint">Шкала логарифмдік. Әр қисық 256 тізбек бойынша орташаланған.</p>

<table class="shape-table">
  <tr><th>Мәселе</th><th>Белгісі</th><th>Стандартты шешімі</th></tr>
  <tr><td>Градиенттің жарылуы</td><td>loss секіреді немесе <code>NaN</code> болады</td><td>норма бойынша gradient clipping</td></tr>
  <tr><td>Градиенттің өшуі</td><td>loss төмендеп барып тоқтап қалады; ұзын контекст ескерілмейді</td><td>LSTM / GRU, қалдық (residual) байланыстар</td></tr>
  <tr><td>Ұзын тізбек</td><td>кері өту жадқа сыймайды</td><td>truncated BPTT</td></tr>
</table>

<div class="callout-yellow">
  <strong>Бір жолдық gradient clipping.</strong> Градиенттің нормасы шектен асса, оптимизатор қадамының алдында оны масштабтайды: <code>torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)</code>. Бағыты сақталады, ұзындығы шектеледі. Бұл арзан және RNN оқытқанда әрдайым дерлік қосулы тұрады.
</div>

### Truncated BPTT

<p>
  Ондаған мың қадамнан тұратын тізбек үшін барлық <code>h<sub>t</sub></code> күйін сақтау да, графты толық жаю да мүмкін емес. Сондықтан қысқартылған кері өту қолданылады: forward үзіліссіз жүреді, ал backward <code>k</code> қадамдық тереземен шектеледі. Күй терезелер арасында беріледі, бірақ графтан ажыратылады (<code>h = h.detach()</code>).
</p>

<div class="callout-blue">
  <strong>Нақты не жоғалады.</strong> Қысқарту желіге тура өтуде алыс контексті <em>қолдануға</em> кедергі жасамайды: <code>h</code> ақпаратты тасымалдай береді. Ол терезеден ұзын тәуелділіктерді <em>үйренуге</em> кедергі жасайды: градиент терезе шекарасынан өтпейді. Дегенмен өшудің салдарынан ол бәрібір өтпейді дерлік.
</div>


---

## 6-бөлім. Тензор пішіндері және конкатенация тәсілі

<p>
  Кодқа көшпес бұрын барлық тензордың пішіндерін бір жерге жинайық: кез келген іске асыруды солар арқылы тексеру ең оңай. Уақыттың бір қадамында ұяшық екі кіріс алады: пішіні <span class="math-inline" data-tex="[B,E]"></span> болатын ағымдағы <span class="math-inline" data-tex="\mathbf x_t"></span> векторы және пішіні <span class="math-inline" data-tex="[B,H]"></span> болатын алдыңғы <span class="math-inline" data-tex="\mathbf h_{t-1}"></span> жасырын күйі. Мұнда <span class="math-inline" data-tex="B"></span> батч өлшемін, <span class="math-inline" data-tex="E"></span> кіріс векторының енін, <span class="math-inline" data-tex="H"></span> жад өлшемін, ал <span class="math-inline" data-tex="O"></span> шығыс өлшемін білдіреді.
</p>

<div class="callout-blue">
  <strong>Схемадағы сандар туралы.</strong> Мақаладағы мысалды қолданамыз: <span class="math-inline" data-tex="B=1,\;E=4,\;H=2,\;O=4"></span>. Әріптік пішін жалпы ережені, ал әр тензордың астындағы сандық пішін сол ереженің біздің мысалда қандай болатынын көрсетеді.
</div>

<p>
  Екі көбейтінді де бірдей <span class="math-inline" data-tex="[B,H]"></span> пішінімен аяқталуы керек, өйткені әрі қарай олар элемент бойынша қосылады. Bias пішіні <span class="math-inline" data-tex="[1,H]"></span>, ол батч жолдарына автоматты түрде таралады. <span class="math-inline" data-tex="\tanh"></span> қолданылғаннан кейін пішін өзгермейді.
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

<div class="stage" id="stageRnnDims" tabindex="0" aria-label="RNN тензорларының өлшемдері және конкатенация">
  <div class="stage-figure">
    <svg id="rnDims" viewBox="0 0 960 1112" role="img" aria-label="RNN тензорларының өлшемдері: екі бөлек көбейту, қосу, конкатенация, шығыс қабаты және уақыт осі">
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
<text x="36" y="34" class="ttl">RNN: бір қадамның өлшемдері және конкатенация тәсілі</text>
<text x="36" y="56" class="sub">Матрицаның үстінде бағандар саны, сол жағында жолдар саны. Атауының астында B=1, E=4, H=2, O=4 үшін сандық пішін.</text>
<g transform="translate(0,-92)"><text x="36" y="181" class="cap">RNN-нің бір қадамы · пішіні бірдей екі тәуелсіз үлес</text><g data-key="rd-xpath"><rect x="60" y="238" width="88" height="22" rx="0" fill="#73B222"></rect><line x1="82" y1="238" x2="82" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="104" y1="238" x2="104" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="126" y1="238" x2="126" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="104.0" y="228" text-anchor="middle" class="dim">E</text><text x="44" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="82.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#4C7A16;font-weight:700" data-tex="x_{t}"></div></foreignObject><foreignObject x="60.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><text x="169" y="239" text-anchor="middle" class="op">·</text><rect x="194" y="205" width="44" height="88" rx="0" fill="#7B4AB5"></rect><line x1="216" y1="205" x2="216" y2="293" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="227" x2="238" y2="227" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="249" x2="238" y2="249" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="271" x2="238" y2="271" stroke="#FFFFFF" stroke-width="1.6"></line><text x="216.0" y="195" text-anchor="middle" class="dim">H</text><text x="178" y="254.0" text-anchor="middle" class="dim">E</text><foreignObject x="190.1" y="278.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{xh}"></div></foreignObject><foreignObject x="172.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[4,2]"></div></foreignObject><text x="270" y="239" text-anchor="middle" class="op">=</text><rect x="302" y="238" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="324" y1="238" x2="324" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="324.0" y="228" text-anchor="middle" class="dim">H</text><text x="286" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="302.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="u_{t}"></div></foreignObject><foreignObject x="280.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="324" y="277" text-anchor="middle" class="note">токен үлесі</text></g><g data-key="rd-hpath"><rect x="450" y="238" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="472" y1="238" x2="472" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="472.0" y="228" text-anchor="middle" class="dim">H</text><text x="434" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="441.4" y="278.6" width="61" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="428.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="510" y="239" text-anchor="middle" class="op">·</text><rect x="542" y="227" width="44" height="44" rx="0" fill="#7B4AB5"></rect><line x1="564" y1="227" x2="564" y2="271" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="542" y1="249" x2="586" y2="249" stroke="#FFFFFF" stroke-width="1.6"></line><text x="564.0" y="217" text-anchor="middle" class="dim">H</text><text x="526" y="254.0" text-anchor="middle" class="dim">H</text><foreignObject x="538.0" y="278.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{hh}"></div></foreignObject><foreignObject x="520.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[2,2]"></div></foreignObject><text x="616" y="239" text-anchor="middle" class="op">=</text><rect x="648" y="238" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="670" y1="238" x2="670" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="670.0" y="228" text-anchor="middle" class="dim">H</text><text x="632" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="648.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="r_{t}"></div></foreignObject><foreignObject x="626.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="670" y="277" text-anchor="middle" class="note">жад үлесі</text></g><text x="36" y="367" class="cap">Қосу · bias батч бойынша таралады · tanh пішінді өзгертпейді</text><g data-key="rd-sum"><rect x="60" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="82" y1="405" x2="82" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="82.0" y="395" text-anchor="middle" class="dim">H</text><text x="44" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="60.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="u_{t}"></div></foreignObject><foreignObject x="38.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="126" y="424" text-anchor="middle" class="op">+</text><rect x="158" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="180" y1="405" x2="180" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="180.0" y="395" text-anchor="middle" class="dim">H</text><text x="142" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="158.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="r_{t}"></div></foreignObject><foreignObject x="136.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="224" y="424" text-anchor="middle" class="op">+</text><rect x="256" y="405" width="44" height="22" rx="0" fill="#7B4AB5"></rect><line x1="278" y1="405" x2="278" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="278.0" y="395" text-anchor="middle" class="dim">H</text><text x="240" y="421.0" text-anchor="middle" class="dim">1</text><foreignObject x="256.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{h}"></div></foreignObject><foreignObject x="234.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="322" y="424" text-anchor="middle" class="op">=</text><rect x="354" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="376" y1="405" x2="376" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="376.0" y="395" text-anchor="middle" class="dim">H</text><text x="338" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="354.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="a_{t}"></div></foreignObject><foreignObject x="332.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><path d="M408 416 L492 416" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="450" y="404" text-anchor="middle" class="arw">tanh</text><rect x="516" y="405" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="538" y1="405" x2="538" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="538.0" y="395" text-anchor="middle" class="dim">H</text><text x="500" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="516.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="494.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="590" y="420" class="note">пішін [B,H] болып қалады</text></g><text x="36" y="518" class="cap">Конкатенация · белгілерді қоспаймыз, жалғаймыз</text><g data-key="rd-concat"><rect x="60" y="600" width="88" height="22" fill="#73B222"></rect><rect x="148" y="600" width="44" height="22" fill="#1B9BC2"></rect><line x1="82" y1="600" x2="82" y2="622" class="split"></line><line x1="104" y1="600" x2="104" y2="622" class="split"></line><line x1="126" y1="600" x2="126" y2="622" class="split"></line><line x1="148" y1="600" x2="148" y2="622" class="split"></line><line x1="170" y1="600" x2="170" y2="622" class="split"></line><text x="126" y="590" text-anchor="middle" class="dim">E + H</text><text x="44" y="617" text-anchor="middle" class="dim">B</text><foreignObject x="39.6" y="651.6" width="173" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700" data-tex="c_t"></div></foreignObject><foreignObject x="82" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,6]"></div></foreignObject><text x="104" y="642" text-anchor="middle" class="note" fill="#4C7A16">E</text><text x="170" y="642" text-anchor="middle" class="note" fill="#147B9A">H</text><text x="222" y="619" text-anchor="middle" class="op">·</text><rect x="260" y="545" width="44" height="88" rx="0" fill="#7B4AB5"></rect><line x1="282" y1="545" x2="282" y2="633" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="567" x2="304" y2="567" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="589" x2="304" y2="589" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="611" x2="304" y2="611" stroke="#FFFFFF" stroke-width="1.6"></line><rect x="260" y="633" width="44" height="44" rx="0" fill="#9B6BC7"></rect><line x1="282" y1="633" x2="282" y2="677" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="655" x2="304" y2="655" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="633" x2="304" y2="633" stroke="#FFFFFF" stroke-width="3"></line><text x="282" y="535" text-anchor="middle" class="dim">H</text><text x="243" y="616" text-anchor="middle" class="dim">E + H</text><foreignObject x="314.0" y="572.0" width="47" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400" data-tex="W_{xh}"></div></foreignObject><foreignObject x="314.0" y="639.0" width="47" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400" data-tex="W_{hh}"></div></foreignObject><foreignObject x="260.7" y="669.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{c}"></div></foreignObject><foreignObject x="238" y="701" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[6,2]"></div></foreignObject></g><g data-key="rd-fused"><text x="368" y="619" text-anchor="middle" class="op">+</text><rect x="400" y="600" width="44" height="22" rx="0" fill="#7B4AB5"></rect><line x1="422" y1="600" x2="422" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="422.0" y="590" text-anchor="middle" class="dim">H</text><text x="384" y="616.0" text-anchor="middle" class="dim">1</text><foreignObject x="400.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{h}"></div></foreignObject><foreignObject x="378.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="466" y="619" text-anchor="middle" class="op">=</text><rect x="498" y="600" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="520" y1="600" x2="520" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="520.0" y="590" text-anchor="middle" class="dim">H</text><text x="482" y="616.0" text-anchor="middle" class="dim">B</text><foreignObject x="498.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="a_{t}"></div></foreignObject><foreignObject x="476.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><path d="M552 611 L636 611" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="594" y="599" text-anchor="middle" class="arw">tanh</text><rect x="660" y="600" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="682" y1="600" x2="682" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="682.0" y="590" text-anchor="middle" class="dim">H</text><text x="644" y="616.0" text-anchor="middle" class="dim">B</text><foreignObject x="660.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="638.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="760" y="605" class="note">екі көбейтінді</text><text x="760" y="624" class="note">қосындысының орнына</text><text x="760" y="643" class="note">бір матрицалық көбейту</text></g><text x="36" y="758" class="cap">Шығыс қабаты · жасырын күйді кәдімгі сызықтық түрлендіру</text><g data-key="rd-output"><rect x="60" y="810" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="82" y1="810" x2="82" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="82.0" y="800" text-anchor="middle" class="dim">H</text><text x="44" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="60.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="38.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="126" y="829" text-anchor="middle" class="op">·</text><rect x="160" y="799" width="88" height="44" rx="0" fill="#7B4AB5"></rect><line x1="182" y1="799" x2="182" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="204" y1="799" x2="204" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="226" y1="799" x2="226" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="160" y1="821" x2="248" y2="821" stroke="#FFFFFF" stroke-width="1.6"></line><text x="204.0" y="789" text-anchor="middle" class="dim">O</text><text x="144" y="826.0" text-anchor="middle" class="dim">H</text><foreignObject x="178.1" y="860.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{hy}"></div></foreignObject><foreignObject x="160.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[2,4]"></div></foreignObject><text x="270" y="829" text-anchor="middle" class="op">+</text><rect x="302" y="810" width="88" height="22" rx="0" fill="#7B4AB5"></rect><line x1="324" y1="810" x2="324" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="346" y1="810" x2="346" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="368" y1="810" x2="368" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="346.0" y="800" text-anchor="middle" class="dim">O</text><text x="286" y="826.0" text-anchor="middle" class="dim">1</text><foreignObject x="324.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{y}"></div></foreignObject><foreignObject x="302.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><text x="412" y="829" text-anchor="middle" class="op">=</text><rect x="444" y="810" width="88" height="22" rx="0" fill="#C29E08"></rect><line x1="466" y1="810" x2="466" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="488" y1="810" x2="488" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="510" y1="810" x2="510" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="488.0" y="800" text-anchor="middle" class="dim">O</text><text x="428" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="466.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="z_{t}"></div></foreignObject><foreignObject x="444.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><path d="M542 821 L626 821" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="584" y="809" text-anchor="middle" class="arw">softmax</text><rect x="650" y="810" width="88" height="22" rx="0" fill="#3576C0"></rect><line x1="672" y1="810" x2="672" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="694" y1="810" x2="694" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="716" y1="810" x2="716" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="694.0" y="800" text-anchor="middle" class="dim">O</text><text x="634" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="672.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700" data-tex="p_{t}"></div></foreignObject><foreignObject x="650.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject></g><text x="36" y="968" class="cap">Толық тізбек · уақыт осі ұяшықтың сыртында сақталады</text><g data-key="rd-seq"><rect x="76" y="1018" width="88" height="66" rx="0" fill="#73B222"></rect><line x1="98" y1="1018" x2="98" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="120" y1="1018" x2="120" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="142" y1="1018" x2="142" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="76" y1="1040" x2="164" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="76" y1="1062" x2="164" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="120" y="1008" text-anchor="middle" class="dim">E</text><text x="58" y="1055" text-anchor="middle" class="dim">T·B</text><text x="120" y="1108" text-anchor="middle" class="nm" fill="#4C7A16">X</text><foreignObject x="76" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,4]"></div></foreignObject><text x="182" y="1037" class="note">t = 1</text><text x="182" y="1059" class="note">t = 2</text><text x="182" y="1081" class="note">t = 3</text><path d="M240 1051 L330 1051" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="285" y="1038" text-anchor="middle" class="arw">t бойынша RNN</text><rect x="366" y="1018" width="44" height="66" rx="0" fill="#1B9BC2"></rect><line x1="388" y1="1018" x2="388" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="366" y1="1040" x2="410" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="366" y1="1062" x2="410" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="388" y="1008" text-anchor="middle" class="dim">H</text><text x="348" y="1055" text-anchor="middle" class="dim">T·B</text><text x="388" y="1108" text-anchor="middle" class="nm" fill="#147B9A">H</text><foreignObject x="344" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,2]"></div></foreignObject><path d="M448 1051 L538 1051" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><foreignObject x="468.9" y="1017.3" width="48" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_{hy}"></div></foreignObject><rect x="574" y="1018" width="88" height="66" rx="0" fill="#3576C0"></rect><line x1="596" y1="1018" x2="596" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="618" y1="1018" x2="618" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="640" y1="1018" x2="640" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="574" y1="1040" x2="662" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="574" y1="1062" x2="662" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="618" y="1008" text-anchor="middle" class="dim">O</text><text x="556" y="1055" text-anchor="middle" class="dim">T·B</text><text x="618" y="1108" text-anchor="middle" class="nm" fill="#3576C0">P</text><foreignObject x="574" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,4]"></div></foreignObject><text x="708" y="1035" class="note">Әр қадамда ұяшық тек</text><foreignObject x="708.0" y="1035.0" width="194" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400"><span><span data-tex="x_t"></span> қимасын көреді: <span data-tex="[B,E]"></span>.</span></div></foreignObject><text x="708" y="1075" class="note">Барлық қадамды қайта</text><text x="708" y="1095" class="note">жинағанда T осі пайда болады.</text></g><text x="36" y="1186" class="leg"><tspan fill="#73B222">кіріс деректер</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#1B9BC2">жасырын күй</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#7B4AB5">параметрлер</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#C29E08">сызықтық қосындылар</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#3576C0">ықтималдықтар</tspan></text></g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="rd-xpath" data-focus="rd-xpath">
      <div class="step-kicker">1-қадам · осьтерді бекітеміз</div>
      <h4>Кіріс E-ні, жад H-ты береді</h4>
      <div class="math-display" data-tex="\mathbf x_t:[B,E],\qquad \mathbf h_{t-1}:[B,H],\qquad \mathbf W_{xh}:[E,H]"></div>
      <p>Бір жол батчтың бір объектісіне сәйкес. <span class="math-inline" data-tex="\mathbf x_t"></span> жолында <span class="math-inline" data-tex="E"></span> кіріс саны, жасырын күй жолында <span class="math-inline" data-tex="H"></span> жад саны бар. <span class="math-inline" data-tex="\mathbf W_{xh}"></span> матрицасы <span class="math-inline" data-tex="E"></span> осін қабылдап, <span class="math-inline" data-tex="H"></span> осін ашуы керек.</p>
    </div>
    <div class="step-panel" data-on="rd-xpath" data-focus="rd-xpath">
      <div class="step-kicker">2-қадам · ағымдағы кірістің үлесі</div>
      <h4>Көбейтуден кейін E осі жоғалып, H сан қалады</h4>
      <div class="math-display" data-tex="\underbrace{[B,E]}_{\mathbf x_t}\underbrace{[E,H]}_{\mathbf W_{xh}}\longrightarrow\underbrace{[B,H]}_{\mathbf u_t},\qquad [1,4][4,2]\to[1,2]"></div>
      <p>Ішкі <span class="math-inline" data-tex="E"></span> өлшемдері сәйкес келіп, жоғалады. Сыртқа әрқайсысында <span class="math-inline" data-tex="H"></span> саны бар <span class="math-inline" data-tex="B"></span> жол шығады: бұл ағымдағы токеннің жаңа күйге қосқан үлесі.</p>
    </div>
    <div class="step-panel" data-on="rd-hpath" data-focus="rd-hpath">
      <div class="step-kicker">3-қадам · жад үлесі</div>
      <h4>Wₕₕ міндетті түрде квадрат</h4>
      <div class="math-display" data-tex="\underbrace{[B,H]}_{\mathbf h_{t-1}}\underbrace{[H,H]}_{\mathbf W_{hh}}\longrightarrow\underbrace{[B,H]}_{\mathbf r_t},\qquad [1,2][2,2]\to[1,2]"></div>
      <p>Түрлендіруден кейін күйдің ені қайтадан <span class="math-inline" data-tex="H"></span> болуы керек, әйтпесе оны келесі қадамда сол ұяшыққа қайтару мүмкін болмас еді. Сондықтан рекуррентті матрицаның пішіні <span class="math-inline" data-tex="[H,H]"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-xpath rd-hpath rd-sum" data-focus="rd-sum">
      <div class="step-kicker">4-қадам · қосу және tanh</div>
      <h4>Тек пішіні бірдей тензорларды қосуға болады</h4>
      <div class="math-display" data-tex="\mathbf a_t=\mathbf u_t+\mathbf r_t+\mathbf b_h:[B,H],\qquad \mathbf h_t=\tanh(\mathbf a_t):[B,H]"></div>
      <p>Екі көбейтінді де <span class="math-inline" data-tex="[B,H]"></span> берді. Bias бір <span class="math-inline" data-tex="[1,H]"></span> жолы түрінде сақталады және логикалық түрде батчтың әр жолына көшіріледі. <span class="math-inline" data-tex="\tanh"></span> элемент бойынша қолданылады, сондықтан мәндерді өзгертеді, пішінді өзгертпейді.</p>
    </div>
    <div class="step-panel" data-on="rd-concat" data-focus="rd-concat">
      <div class="step-kicker">5-қадам · конкатенация</div>
      <h4>Кірістер соңғы ось бойынша, салмақтар жолдар бойынша жалғанады</h4>
      <div class="math-display" data-tex="\mathbf c_t=[\mathbf x_t\mid\mathbf h_{t-1}]:[B,E+H],\qquad \mathbf W_c=\begin{bmatrix}\mathbf W_{xh}\\\mathbf W_{hh}\end{bmatrix}:[E+H,H]"></div>
      <p>Конкатенация сандарды қоспайды. Ол кірістің <span class="math-inline" data-tex="E"></span> координатасының оң жағына жадтың <span class="math-inline" data-tex="H"></span> координатасын тіркейді. Сондықтан <span class="math-inline" data-tex="[1,4]"></span> мен <span class="math-inline" data-tex="[1,2]"></span> бірігіп <span class="math-inline" data-tex="[1,6]"></span> болады. Салмақ матрицалары тігінен қойылады: <span class="math-inline" data-tex="[2,2]"></span> үстіне <span class="math-inline" data-tex="[4,2]"></span> қойылса, <span class="math-inline" data-tex="[6,2]"></span> шығады.</p>
    </div>
    <div class="step-panel" data-on="rd-concat rd-fused" data-focus="rd-fused">
      <div class="step-kicker">6-қадам · біріктірілген бір көбейту</div>
      <h4>Блоктық көбейту екі үлестің қосындысына қайта жіктеледі</h4>
      <div class="math-display" data-tex="[\mathbf x_t\mid\mathbf h_{t-1}]\begin{bmatrix}\mathbf W_{xh}\\\mathbf W_{hh}\end{bmatrix}=\mathbf x_t\mathbf W_{xh}+\mathbf h_{t-1}\mathbf W_{hh}"></div>
      <p>Пішіндер бойынша бұл <span class="math-inline" data-tex="[B,E+H][E+H,H]\to[B,H]"></span>, сандармен <span class="math-inline" data-tex="[1,6][6,2]\to[1,2]"></span>. Бұл сол математика, тек екі кіріс пен екі матрица бір үлкен кіріс және бір үлкен матрица түрінде жазылған.</p>
      <div class="callout-blue"><strong>Кітапханалар туралы ескерту.</strong> Конкатенация пішіндердің баламалы екенін көруге көмектеседі. Нақты іске асырулар <span class="math-inline" data-tex="W_{ih}"></span> мен <span class="math-inline" data-tex="W_{hh}"></span> матрицаларын бөлек сақтап, есептеуді оңтайландырылған ядроның ішінде біріктіруі мүмкін.</div>
    </div>
    <div class="step-panel" data-on="rd-output" data-focus="rd-output">
      <div class="step-kicker">7-қадам · шығыс қабаты</div>
      <h4>Рекурренттілік аяқталды: әрі қарай кәдімгі сызықтық қабат</h4>
      <div class="math-display" data-tex="\underbrace{[B,H]}_{\mathbf h_t}\underbrace{[H,O]}_{\mathbf W_{hy}}+\underbrace{[1,O]}_{\mathbf b_y}\longrightarrow\underbrace{[B,O]}_{\mathbf z_t}\xrightarrow{softmax}\underbrace{[B,O]}_{\mathbf p_t}"></div>
      <p><span class="math-inline" data-tex="\mathbf W_{hy}"></span> матрицасы ені <span class="math-inline" data-tex="H"></span> болатын жадты <span class="math-inline" data-tex="O"></span> логитке аударады. Softmax әр жолды бөлек нормалайды және пішінді өзгертпейді.</p>
    </div>
    <div class="step-panel" data-on="rd-seq" data-focus="rd-seq">
      <div class="step-kicker">8-қадам · бір қадамнан тізбекке</div>
      <h4>T осі бір көбейтуге қатыспайды, ол циклмен өтіледі</h4>
      <div class="math-display" data-tex="\mathbf X:[T,B,E],\qquad \mathbf H:[T,B,H],\qquad \mathbf P:[T,B,O]"></div>
      <p>Мақаланың NumPy кодында кіріс <span class="math-inline" data-tex="[T,B,E]"></span> түрінде сақталады. <span class="math-inline" data-tex="t"></span> қадамында <span class="math-inline" data-tex="\mathbf X[t]:[B,E]"></span> қимасы алынып, ұяшықтан өтеді, содан кейін барлық қадамның нәтижелері уақыт осі бойымен қайта жиналады. <span class="math-inline" data-tex="T=3"></span> үшін <span class="math-inline" data-tex="[3,1,4]\to[3,1,2]\to[3,1,4]"></span> аламыз.</p>
      <p><strong>Негізгі тексеру:</strong> көбейту кезінде көрші өлшемдер сәйкес келеді, қосу кезінде барлық қосылғыштың пішіні бірдей, ал элемент бойынша қолданылатын функциялар пішінді өзгертпейді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Қадамдарды батырмалармен немесе пернетақта көрсеткілерімен ауыстырыңыз. Әр тензордың астында B=1, E=4, H=2, O=4 үшін сандық пішін көрсетілген.</p>

### Бір қадамның пішіндері бойынша қысқаша анықтамалық

<div class="rnn-shape-strip">
  <div class="rnn-shape-card">
    <span>Екі үлес</span>
    <div class="math-display" data-tex="[B,E][E,H]+[B,H][H,H]\to[B,H]"></div>
  </div>
  <div class="rnn-shape-card">
    <span>Конкатенациядан кейін</span>
    <div class="math-display" data-tex="[B,E+H][E+H,H]\to[B,H]"></div>
  </div>
  <div class="rnn-shape-card">
    <span>Шығыс қабаты</span>
    <div class="math-display" data-tex="[B,H][H,O]+[1,O]\to[B,O]"></div>
  </div>
</div>
<p class="rnn-shape-note">Алғашқы екі карточкада нәтиже бірдей: тек есептеудің жазылу түрі өзгереді. Конкатенация белгілер осьтерін біріктіреді, бірақ салмақтардың жеке блоктарының мағынасын өзгертпейді.</p>

### Үлкен жадтың құны қандай

<p>
  Үш матрицаның ішінде тек <code>W<sub>hh</sub></code> квадрат, бұл арифметиканы өзгертеді. Қалған екеуі <code>H</code> бойынша сызықтық өседі, ал жад матрицасы <code>H²</code> сияқты өседі. Жасырын күйдің өлшемін жылжытып, рекуррентті матрица ұяшықтың барлық дерлік параметрін қай сәттен бастап алатынын қараңыз.
</p>

<div class="math-display" data-tex="\#\text{params} = \underbrace{E H}_{W_{xh}} + \underbrace{H^2}_{W_{hh}} + \underbrace{H O}_{W_{hy}} + \underbrace{H + O}_{b_h,\; b_y}"></div>

<div class="slider-stage" id="stageParams" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnParams" viewBox="0 0 680 372" role="img" aria-label="Жасырын күй өлшеміне байланысты RNN ұяшығының параметрлер саны">
<text x="36" y="32" class="rn-title">Параметрлер неден құралады</text>
<text x="36" y="54" class="rn-cap">E = 4, O = 4 бекітілген</text>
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
<text x="36" y="352" font-size="13" fill="#5E5850">жолақ ұзындығы: ағымдағы H кезіндегі ең үлкен шамаға қатысты үлес</text>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnParamsRange">Жад өлшемі H</label>
<input id="rnParamsRange" type="range" min="1" max="32" step="1" value="2">
<div id="rnParamsH" class="live-number">2</div>
<div class="live-caption">жасырын күйдің ұзындығы</div>
<div id="rnParamsTotal" class="live-number" style="color:#8C7106">26</div>
<div class="live-caption">ұяшықтағы барлық үйретілетін сандар</div>
<div id="rnParamsShare" class="live-number small" style="color:#8C7106">15%</div>
<div class="live-caption">осы сандағы <code>W_hh</code> үлесі</div>
</div>
</div>
</div>
<p class="stage-hint">Біздің мысалдағы <code>H = 2</code> кезінде рекуррентті матрица байқалмайды дерлік; <code>H = 32</code> кезінде ол қалғандарының бәрін қосқаннан да үлкен.</p>

<div class="callout-blue">
  <strong>Бұл ұзын тәуелділіктер үшін неге маңызды.</strong> Жадқа көбірек контекст сыюы үшін <code>H</code> мәнін үлкейткіміз келеді, бірақ құны квадрат бойынша өседі, онымен бірге бесінші бөлімдегі якобиандар көбейтіндісі де өседі. Бұл ымыраны кейін қақпалы ұяшықтар шешеді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> <code>W<sub>hh</sub></code> квадрат, <code>[H × H]</code>, өйткені күй әр қадамда өлшемі сондай күйге қайтуы керек; сондықтан бүкіл тарих саны тұрақты <code>H</code> санға сығылады.
</div>

---

## 7-бөлім. Код: мәтін тізбегінен PyTorch-қа дейін, бір RNN-нің үш нұсқасы

<p>
  Енді forward пен BPTT-ді логистикалық регрессияда қолданылған құрылыммен кодқа жинаймыз. Кестелік белгілердің орнында <code>«мысық жұмсақ кілемде жатыр»</code> тізбегі бар. Кіріске алғашқы үш токен беріледі, ал әр тактіде желі келесі токенді болжауды үйренеді: <code>мысық → жұмсақ</code>, <code>жұмсақ → кілемде</code>, <code>кілемде → жатыр</code>.
</p>

### Деректер: жол → токендер → сөздік → one-hot

<p>
  Сөздер алдымен бүтін сан идентификаторларға, содан кейін кіріс one-hot векторларына айналдырылады. Сондықтан енді бір объектінің пішіні <code>(P,)</code> емес, <code>(T, V)</code>: тізбек ұзындығы × сөздік өлшемі.
</p>

### 1-нұсқа. NumPy функциялары: forward пен BPTT қолмен

<p>
  Бұл нұсқада мақаланың барлық есептеуі көрінеді. Forward жасырын күйді солдан оңға тасымалдайды, ал <code>backward</code> сақталған күйлермен кері ретпен жүреді. <code>W<sub>hh</sub></code> матрицасы барлық тактіде бір, сондықтан оның градиенті кері цикл ішінде жиналады.
</p>
<pre><code class="language-python">import numpy as np

# Мәтін тізбегі: әр тактіде келесі сөзді болжаймыз.
tokens = &quot;мысық жұмсақ кілемде жатыр&quot;.split()
vocab = sorted(set(tokens))
to_id = {word: i for i, word in enumerate(vocab)}

x_ids = np.array([to_id[word] for word in tokens[:-1]])   # мысық, жұмсақ, кілемде
y_ids = np.array([to_id[word] for word in tokens[1:]])    # жұмсақ, кілемде, жатыр

T = len(x_ids)                  # 3 такт
V = len(vocab)                  # сөздік өлшемі
H = 8                           # жасырын күй өлшемі
X = np.eye(V)[x_ids]            # one-hot, пішіні (T, V)

rng = np.random.default_rng(7)
Wxh = rng.normal(0, 0.2, (V, H)) # кіріс xᵗ -&gt; hᵗ
Whh = rng.normal(0, 0.2, (H, H)) # жад hᵗ⁻¹ -&gt; hᵗ
Why = rng.normal(0, 0.2, (H, V)) # күй hᵗ -&gt; логиттер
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
    # Логиттер бойынша softmax + cross-entropy туындысы.
    dlogits = probs.copy()
    dlogits[np.arange(T), targets] -= 1
    dlogits /= T

    dWxh = np.zeros_like(Wxh)
    dWhh = np.zeros_like(Whh)
    dWhy = hs[1:].T @ dlogits
    dbh = np.zeros_like(bh)
    dby = dlogits.sum(axis=0)
    dh_next = np.zeros(H)

    # BPTT: соңғы тактіден біріншіге қарай жүреміз.
    for t in range(T - 1, -1, -1):
        dh = dlogits[t] @ Why.T + dh_next
        dz = dh * (1 - hs[t + 1] ** 2)       # tanh туындысы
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
print(predicted)                              # [&#x27;жұмсақ&#x27;, &#x27;кілемде&#x27;, &#x27;жатыр&#x27;]</code></pre>

<div class="callout-blue">
  <strong>Неге барлық h сақталады.</strong> BPTT үшін әр тактінің аралық күйлері керек: <code>t</code> қадамындағы <code>tanh</code> туындысы <code>h<sup>t</sup></code> арқылы есептеледі, ал рекуррентті градиент әрі қарай <code>h<sup>t−1</sup></code> күйіне беріледі.
</div>

### 2-нұсқа. Сол есептеулер NumPy класының ішінде

<p>
  Математика өзгермейді: параметрлер объектінің өрістеріне айналады, <code>forward</code> күйлер мен ықтималдықтарды қайтарады, ал <code>train_step</code> бір толық forward → loss → BPTT → clipping → update циклін орындайды.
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

### 3-нұсқа. nn.Module класынан мұралау арқылы PyTorch

<p>
  PyTorch-та рекуррентті қабат пен шығыс басы кластың бөлек объектілері болып қалады, мұнда <code>Sequential</code> қолданылмайды. <code>nn.RNN</code> сол <code>h¹, …, hᵀ</code> күйлерін құрады, ал <code>loss.backward()</code> жайылған есептеу графы бойынша BPTT-ді автоматты түрде іске қосады.
</p>
<pre><code class="language-python">import torch
import torch.nn as nn

torch.manual_seed(7)

# Сол one-hot кіріс: (batch=1, time=T, vocab=V).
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
    )                                  # барлық такт бойынша LOSS
    loss.backward()                    # BPTT-ді autograd құрады
    nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    optimizer.step()                   # UPDATE

pred_ids = logits.argmax(dim=-1)[0].tolist()
print([vocab[i] for i in pred_ids])    # [&#x27;жұмсақ&#x27;, &#x27;кілемде&#x27;, &#x27;жатыр&#x27;]</code></pre>

<p>
  Үш нұсқаның бәрінде нәтиже бір: <code>«мысық»</code> токенінен кейін желі <code>«жұмсақ»</code>, содан кейін <code>«кілемде»</code> және <code>«жатыр»</code> шығарады. Айырмашылығы туындыларды кім іске асыратынында ғана: NumPy-да уақыт бойынша кері циклді өзіміз жазамыз, ал PyTorch амалдар графын сақтап, градиенттерді autograd арқылы есептейді.
</p>

<div class="callout-yellow">
  <strong>Бұл тілдік модель емес, оқу мысалы.</strong> Бір қысқа мәтін пішіндер мен BPTT-ді тексеруге мүмкіндік береді, бірақ модель тізбекті жай ғана жаттап алады. Нағыз оқытуға көп сөйлем, батчтар, padding/mask және әдетте one-hot орнына embedding керек.
</div>


### Әрі қарай бұл қайда апарады

<p>
  Vanilla RNN өндірісте дәл осы якобиандар көбейтіндісінің кесірінен қолданылмайды дерлік. LSTM мен GRU мәселені былай шешеді: тізбекке күй <em>матрицаға көбейтілмей дерлік</em> өтетін жол енгізеді: LSTM-де бұл <code>c<sub>t</sub></code> жад ұяшығы, ол қосу арқылы жаңарады, ал нені сақтауды ұмыту қақпасы шешеді. Трансформерлер рекурсияны толық алып тастап, оны зейінмен алмастырды. Бұл уақыт бойынша параллель есептеу мүмкіндігін де қайтарды.
</p>

<div class="callout-blue">
  <strong>Онда RNN-ді талдаудың не керегі бар.</strong> Жасырын күй, ортақ салмақтар, желіні жаю, уақыт арқылы өтетін градиент және өшу LSTM, GRU және state-space модельдеріне өзгеріссіз көшеді. Оларды қақпалары әлі жоқ ең қарапайым ұяшықта түсіну оңайырақ.
</div>

---



## RNN-нің өзгертілген түрі: LSTM және басқарылатын жад

<p>
  LSTM ұяшыққа күйдің екінші векторын, ұзындығы сондай <code>H</code> болатын <span class="math-inline" data-tex="c_t"></span> жадын, және <span class="math-inline" data-tex="f_t, i_t, o_t"></span> сигмоидалы үш қақпа қабатын қосады. Олар ұяшық алатын кірістің өзін алады: <span class="math-inline" data-tex="x_t"></span> және <span class="math-inline" data-tex="h_{t-1}"></span>. RNN ұяшығының өзі іште жазуға үміткер ретінде қалады: <span class="math-inline" data-tex="g_t=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)"></span>. Жад тек элемент бойынша өзгереді: ұмыту қақпасы әр координатаның қандай үлесін қалдыруды, кіріс қақпасы үміткерден қаншасын жазуды, ал шығыс қақпасы жадтың қай бөлігін сыртқа беруді шешеді.
</p>

<div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+i_t\odot g_t,\qquad h_t=o_t\odot\tanh(c_t)"></div>

<p>
  Бірінші формуладан кері өтуде <span class="math-inline" data-tex="dc_{t-1}=dc_t\odot f_t+\ldots"></span> шығады: жад сызығы бойымен градиент <span class="math-inline" data-tex="W_{hh}^{\top}"></span> матрицасына да, <code>tanh</code> туындысына да көбейтілмейді, тек ұмыту қақпасының мәндеріне көбейтіледі. Желі керек координатада <span class="math-inline" data-tex="f\approx1"></span> ұстаса, градиент алыс тактілерге жетеді. Мұның төлемі бір қабаттың орнына төрт қабат: бір тактідегі параметрлер мен көбейтулер төрт есе көп.
</p>

<div class="callout-blue">
  <strong>Толық талдау</strong> <a href="article.html?slug=lstm-from-zero">«Нөлден LSTM»</a> мақаласында бар. Онда ұяшық осы RNN-нен бір-бір бөлшектеп жиналады, үміткер дәл осы <span class="math-inline" data-tex="W_{xh}, W_{hh}, b_h"></span> параметрлерін қолданады, ал тура және кері өту сол ⟨BOS⟩ you will pass сөйлемінде қолмен есептелген. Сонда RNN мен LSTM токенді 50 тактіден кейін еске түсіруді үйренетін тәжірибе және кодтың үш нұсқасы да бар.
</div>

## 8-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>RNN екі кірісі бар сызықтық қабат ретінде:</strong> ағымдағы токен және алдыңғы қадамдағы өз күйі.</li>
  <li><strong>Жасырын күй</strong> <code>h<sub>t</sub> = tanh(x<sub>t</sub>W<sub>xh</sub> + h<sub>t−1</sub>W<sub>hh</sub> + b<sub>h</sub>)</code> әрі шығыс, әрі жад қызметін атқарады.</li>
  <li><strong>W<sub>hh</sub> міндетті түрде квадрат</strong>, <code>[H, H]</code>: күй өлшемі сондай күйге қайтады, сондықтан бүкіл тарих <code>H</code> санға сығылған.</li>
  <li><strong>Тізбектің қатесі</strong> қадамдар бойынша кәдімгі loss мәндерінің қосындысына (немесе орташасына) тең; padding-ті маскалау керек.</li>
  <li><strong><code>W<sub>hy</sub></code> және <code>b<sub>y</sub></code> бойынша градиенттер</strong> жергілікті: уақыт бойынша рекурсия жоқ.</li>
  <li><strong><code>W<sub>xh</sub></code> және <code>W<sub>hh</sub></code> бойынша градиенттер рекурсивті ашылады:</strong> ортақ параметр әр тактіден үлес алады, ал алыс тактіден келетін жол <code>∂h<sup>t</sup>/∂h<sup>t−1</sup></code> арқылы өтеді.</li>
  <li><strong>Іс жүзіндегі BPTT</strong> бір кері рекурсияға келеді: <code>δ<sub>t</sub> = (1 − h<sub>t</sub><sup>2</sup>) ⊙ (dz<sub>t</sub>W<sub>hy</sub><sup>⊤</sup> + δ<sub>t+1</sub>W<sub>hh</sub><sup>⊤</sup>)</code>.</li>
  <li><strong>Өшу мен жарылу</strong> <code>T − k</code> бірдей якобианның көбейтіндісінен шығады; емі клиппинг, қысқарту және қақпалы ұяшықтар.</li>
  <li><strong>Forward барлық тактіні есте сақтайды:</strong> кірістер, <code>h<sub>0</sub>…h<sub>T</sub></code> күйлері және болжамдар. Жад <code>T</code> бойынша сызықтық өседі, ал <code>W<sub>xh</sub></code> матрицасының бірде-бір рет кіріс болмаған токенге арналған жолы нөлдік градиент алады.</li>
  <li>Орталық айырмалармен <strong>градиентті тексеру</strong> қорытып шығарудағы қатені табады: айырма <code>10<sup>−10</sup></code> шамасында болуы керек.</li>
  <li>Пішіндер әрқашан сәйкес келеді: параметр бойынша градиенттің пішіні параметрдің өзінікіндей. Кез келген қорытып шығаруды осы белгі арқылы ең тез тексеруге болады.</li>
</ol>

<p>
  <strong>Мәндер уақыт бойынша алға, градиенттер сол күйлер арқылы артқа ағады</strong>, әр артық такт градиентке сол матрицаға тағы бір көбейту қосады. Клиппинг, қысқарту және қақпалар осы көбейту градиентті өшіріп те, жарып та жібермеуі үшін керек.
</p>

<p class="tiny">
  Мақаладағы сандық мәндер анық берілген <code>W<sub>xh</sub>, W<sub>hh</sub>, W<sub>hy</sub></code> матрицаларынан алынған және аналитикалық градиенттерді сандық градиенттермен салыстыру арқылы тексерілген (орталық айырмалар, ε = 10⁻⁶, айырма ≈ 10⁻¹⁰); η = 0,5 болатын бір қадам сөйлемдегі loss мәнін 1,5192-ден 1,3478-ге түсіреді. Мәндер төрт таңбаға дейін, көріністерде әдетте үш таңбаға дейін дөңгелектелген.
</p>

<script>
(function () {
  'use strict';
  // Строки формул для сцен. Заполняются до renderProseMath шелла.
  var FWDF = {"fx": "\\begin{gathered}x_t\\in\\mathbb{R}^{1\\times4},\\quad h_t\\in\\mathbb{R}^{1\\times2}\\\\W_{xh}\\in\\mathbb{R}^{4\\times2},\\ W_{hh}\\in\\mathbb{R}^{2\\times2},\\ b_h\\in\\mathbb{R}^{2}\\\\W_{hy}\\in\\mathbb{R}^{2\\times4},\\ b_y\\in\\mathbb{R}^{4}\\end{gathered}", "fa": "a_t=x_tW_{xh}+h_{t-1}W_{hh}+b_h,\\qquad h_0=0\\quad\\Rightarrow\\quad a_t\\in\\mathbb{R}^{1\\times2}", "fh": "h_t=\\tanh(a_t)\\ (\\text{элемент бойынша}),\\qquad \\tanh^{\\prime}(a_t)=1-h_t^{2}", "fz": "z_t=h_tW_{hy}+b_y\\in\\mathbb{R}^{1\\times4}", "fs": "\\hat y_{t,k}=\\dfrac{e^{z_{t,k}}}{\\sum_j e^{z_{t,j}}}", "fl": "\\mathcal L_t=-\\log \\hat y_{t,c_t},\\qquad (c_1,c_2,c_3)=(\\text{you},\\,\\text{will},\\,\\text{pass})", "fL": "\\mathcal L=\\frac{1}{T}\\sum_{t=1}^{T}\\mathcal L_t,\\qquad T=3"};
  var FWDN = {"fx": "X=\\begin{bmatrix}1&0&0&0\\\\0&1&0&0\\\\0&0&1&0\\end{bmatrix}\\begin{matrix}\\leftarrow \\langle\\text{BOS}\\rangle\\\\ \\leftarrow \\text{you}\\\\ \\leftarrow \\text{will}\\end{matrix}", "fw": "W_{xh}=\\begin{bmatrix}0{,}5&-0{,}4\\\\0{,}2&0{,}9\\\\-0{,}6&0{,}3\\\\0{,}7&0{,}1\\end{bmatrix},\\quad W_{hh}=\\begin{bmatrix}0{,}4&-0{,}2\\\\0{,}1&0{,}5\\end{bmatrix},\\quad b_h=\\left(0{,}1;\\ -0{,}1\\right)", "fa": "\\begin{gathered}A=\\begin{bmatrix}0{,}6000&-0{,}5000\\\\0{,}4686&0{,}4615\\\\-0{,}2820&0{,}3283\\end{bmatrix}\\\\a_2=\\underbrace{\\left(0{,}2;\\ 0{,}9\\right)}_{x_2W_{xh}}+\\underbrace{\\left(0{,}1686;\\ -0{,}3385\\right)}_{h_1W_{hh}}+\\left(0{,}1;\\ -0{,}1\\right)\\end{gathered}", "fh": "H=\\tanh(A)=\\begin{bmatrix}0{,}5370&-0{,}4621\\\\0{,}4371&0{,}4313\\\\-0{,}2748&0{,}3169\\end{bmatrix}", "fz": "\\begin{gathered}W_{hy}=\\begin{bmatrix}0{,}3&-0{,}5&0{,}8&0{,}2\\\\-0{,}7&0{,}6&0{,}1&0{,}4\\end{bmatrix},\\ \\ b_y=\\left(0;\\ 0{,}1;\\ -0{,}2;\\ 0\\right)\\\\Z=\\begin{bmatrix}0{,}4846&-0{,}4458&0{,}1834&-0{,}0774\\\\-0{,}1708&0{,}1403&0{,}1928&0{,}2599\\\\-0{,}3043&0{,}4276&-0{,}3881&0{,}0718\\end{bmatrix}\\end{gathered}", "fs": "\\begin{gathered}\\hat Y=\\begin{bmatrix}0{,}3698&0{,}1458&0{,}2736&0{,}2108\\\\0{,}1872&0{,}2555&0{,}2693&0{,}2880\\\\0{,}1833&0{,}3811&0{,}1686&0{,}2670\\end{bmatrix}\\\\\\text{әр жолдың қосындысы}=1\\end{gathered}", "fl": "\\begin{gathered}\\mathcal L_t=\\bigl(-\\log 0{,}1458;\\ -\\log 0{,}2693;\\ -\\log 0{,}2670\\bigr)\\\\=\\left(1{,}9253;\\ 1{,}3120;\\ 1{,}3204\\right)\\end{gathered}", "fL": "\\mathcal L=\\tfrac13\\left(1{,}9253+1{,}3120+1{,}3204\\right)=1{,}5192"};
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

        counter.textContent = (cur + 1) + ' / ' + panels.length;
        prev.disabled = cur === 0;
        next.textContent = cur === panels.length - 1 ? 'Басынан ↺' : 'Келесі →';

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
        kLabel.textContent = 'ешқашан';
      } else {
        kLabel.textContent = 'ешқашан';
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
      counter.textContent = (cur + 1) + ' / ' + steps.length;
      prev.disabled = cur === 0;
      next.textContent = cur === steps.length - 1 ? 'Басынан ↺' : 'Келесі →';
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
