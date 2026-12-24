Біз «жасанды интеллект» деген сөзді жиі қолданамыз, бірақ бұл терминнің ішінде бірнеше ұғым араласып жүр: адам интеллекті, ережелерді бағдарламалау, машиналық оқыту, терең нейрондық желілер, компьютерлік көру және үлкен тілдік модельдер. Бұл мақалада бәрін біртіндеп талдаймыз: қарапайым түсініктен бастап, модельдің деректерден қалай үйренетініне және LLM-дердің неге мәтін жаза алатынына дейін.

## Адам интеллекті

Досымызды дауысынан танығанда, мәтіннің астарлы мағынасын түсінгенде, көлік жүргізгенде немесе бұрын кездеспеген есепті алғаш шешкенде біз интеллектіні қолданамыз. Қарапайым тілмен айтқанда, интеллект деп тәжірибеден үйрену, заңдылықтарды көру және нұсқаулығы алдын ала жазылмаған жағдайда шешім қабылдау қабілетін айтады.

Бізге бәрін дайын ережелер арқылы үйретпейді. Балаға «мысықты қалай тану керек» деген нұсқаулық жазып бермейміз. Ол бірнеше мысықты көреді, қайталанатын белгілерді байқайды және біртіндеп мысықты иттен, ойыншықтан немесе суреттегі кездейсоқ дақтан ажырата бастайды.

## Интеллект неге жасанды деп аталады?

Мұндай интеллектіні табиғат емес, адам жасаған. Бұл машинада ақылды мінез-құлықты қайталау әрекеті: көру, есту, сөйлеу, пайымдау, әрекет таңдау және жаңа ақпаратқа бейімделу.

«Жасанды» сөзі «жалған» дегенді білдірмейді. Ол «адам қолымен жасалған» деген мағына береді: «жасанды жер серігі» немесе «жасанды материал» дегендегідей. Жүйенің әрекеті ақылды көрінуі мүмкін, бірақ оның шығу көзі басқа: биологиялық эволюция емес, математика, деректер, инженерия және есептеу ресурстары.

<style>
  .ai-live { margin: 26px 0 30px; }
  .ai-live-controls {
    display: flex; flex-wrap: wrap; align-items: flex-end; gap: 14px 24px;
    margin-top: 14px; padding-top: 14px; border-top: 1px solid var(--border-soft);
  }
  .ai-live-btns { display: flex; flex-wrap: wrap; gap: 8px; }
  .ai-live-btns button {
    font-family: inherit; font-size: 14px; font-weight: 700; color: var(--text);
    background: var(--bg-elev); border: 1px solid var(--accent); border-radius: 9px;
    padding: 7px 14px; cursor: pointer;
  }
  .ai-live-btns button:hover,
  .ai-live-btns button[aria-pressed="true"] { background: var(--accent); color: var(--bg-elev); }
  .ai-live-btns button[disabled] { opacity: 0.35; cursor: default; }
  .ai-slider { flex: 1 1 170px; min-width: 160px; }
  .ai-slider label { display: flex; justify-content: space-between; font-size: 13px; color: var(--text-muted); margin-bottom: 4px; }
  .ai-slider output { font-variant-numeric: tabular-nums; font-weight: 700; color: var(--text); }
  .ai-slider input[type=range] { width: 100%; accent-color: #3576C0; }
  .ai-live .stage-notes { min-height: 0; }
</style>

<div class="stage" id="stageAiArtificial" tabindex="0">
  <div class="stage-figure">
<svg id="aiArtificial" viewBox="0 0 900 400" role="img" aria-label="Жасанды деген сөз адам жасаған дегенді білдіреді: машинаның алты қабілеті, Ай мен Жер орбитасындағы жасанды серік, қабілеттердің екі көзі">
  <style>
    .aa-panel { fill: #ffffff; stroke: #3576C0; stroke-width: 1.3; stroke-opacity: 0.25; }
    .aa-title { font: 800 20px Helvetica, Arial, sans-serif; fill: #111111; }
    .aa-big { font: 800 34px Helvetica, Arial, sans-serif; fill: #111111; }
    .aa-bold { font: 800 16px Helvetica, Arial, sans-serif; fill: #111111; }
    .aa-text { font: 15px Helvetica, Arial, sans-serif; fill: #111111; }
    .aa-small { font: 13px Helvetica, Arial, sans-serif; fill: #111111; opacity: 0.75; }
    .aa-c { text-anchor: middle; dominant-baseline: middle; }
    .aa-grey { fill: #F7F5EF; stroke: #8E8A82; stroke-width: 1.4; }
    .aa-blue { fill: #ffffff; stroke: #3576C0; stroke-width: 1.6; }
    .aa-yellow { fill: #ffffff; stroke: #C29E08; stroke-width: 1.6; }
    .aa-link { stroke: #3576C0; stroke-width: 1.4; stroke-opacity: 0.45; fill: none; }
    .aa-arrow { stroke: #3576C0; stroke-width: 2.2; fill: none; marker-end: url(#aaArrow); }
    .aa-arrow-grey { stroke: #8E8A82; stroke-width: 2.2; fill: none; marker-end: url(#aaArrowGrey); }
    .aa-orbit { fill: none; stroke: #8E8A82; stroke-width: 1.2; stroke-dasharray: 5 5; }
    .aa-hl { fill: none; stroke: #C30B0A; stroke-width: 2.3; stroke-dasharray: 8 5; }
    .aa-strike { stroke: #C30B0A; stroke-width: 2.4; }
  </style>
  <defs>
    <marker id="aaArrow" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#3576C0" />
    </marker>
    <marker id="aaArrowGrey" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#8E8A82" />
    </marker>
  </defs>
  <rect x="30" y="16" width="840" height="368" rx="18" class="aa-panel" />

  <g data-key="who" data-only="1">
    <text x="450" y="62" class="aa-title aa-c">Интеллектіні кім жасады?</text>
    <rect x="110" y="110" width="250" height="78" rx="12" class="aa-grey" />
    <text x="235" y="140" class="aa-bold aa-c">Табиғат</text>
    <text x="235" y="165" class="aa-small aa-c">миллион жылдық эволюция</text>
    <path d="M235 196 L235 238" class="aa-arrow-grey" />
    <rect x="110" y="248" width="250" height="70" rx="12" class="aa-grey" />
    <text x="235" y="283" class="aa-bold aa-c">Адам интеллекті</text>
    <rect x="540" y="110" width="250" height="78" rx="12" class="aa-blue" />
    <text x="665" y="140" class="aa-bold aa-c">Адам</text>
    <text x="665" y="165" class="aa-small aa-c">инженерлер мен бағдарламашылар</text>
    <path d="M665 196 L665 238" class="aa-arrow" />
    <rect x="540" y="248" width="250" height="70" rx="12" class="aa-yellow" />
    <text x="665" y="283" class="aa-bold aa-c">Жасанды интеллект</text>
    <text x="450" y="352" class="aa-text aa-c">ЖИ-ді адамдар жасады: бұл машинада ақылды мінез-құлықты қайталау әрекеті.</text>
  </g>

  <g data-key="skills" data-only="1">
    <text x="450" y="62" class="aa-title aa-c">«Ақылды мінез-құлық» деген не</text>
    <path d="M300 130 L380 200 M300 200 L380 200 M300 270 L380 200 M600 130 L520 200 M600 200 L520 200 M600 270 L520 200" class="aa-link" />
    <rect x="380" y="160" width="140" height="80" rx="12" class="aa-yellow" />
    <text x="450" y="200" class="aa-bold aa-c">Машина</text>
    <rect x="130" y="110" width="170" height="40" rx="9" class="aa-blue" /><text x="215" y="130" class="aa-text aa-c">көру</text>
    <rect x="130" y="180" width="170" height="40" rx="9" class="aa-blue" /><text x="215" y="200" class="aa-text aa-c">есту</text>
    <rect x="130" y="250" width="170" height="40" rx="9" class="aa-blue" /><text x="215" y="270" class="aa-text aa-c">сөйлеу</text>
    <rect x="600" y="110" width="170" height="40" rx="9" class="aa-blue" /><text x="685" y="130" class="aa-text aa-c">пайымдау</text>
    <rect x="600" y="180" width="170" height="40" rx="9" class="aa-blue" /><text x="685" y="200" class="aa-text aa-c">әрекет таңдау</text>
    <rect x="600" y="250" width="170" height="40" rx="9" class="aa-blue" /><text x="685" y="270" class="aa-text aa-c">бейімделу</text>
    <text x="450" y="340" class="aa-text aa-c">Алты қабілеттің әрқайсысын нақты есеппен тексеруге болады:</text>
    <text x="450" y="362" class="aa-text aa-c">машина фотодағы объектіні таныды ма, сөйлемді түсінді ме, дұрыс жүріс жасады ма.</text>
  </g>

  <g data-key="orbit" data-only="1">
    <circle cx="240" cy="200" r="130" class="aa-orbit" />
    <circle cx="240" cy="200" r="72" class="aa-orbit" />
    <circle cx="240" cy="200" r="34" fill="#3576C0" fill-opacity="0.85" />
    <text x="240" y="201" class="aa-small aa-c" style="fill:#ffffff;opacity:1">Жер</text>
    <g>
      <animateTransform attributeName="transform" type="rotate" from="0 240 200" to="360 240 200" dur="16s" repeatCount="indefinite" />
      <circle cx="370" cy="200" r="13" fill="#BDB8AE" stroke="#8E8A82" stroke-width="1.2" />
    </g>
    <g>
      <animateTransform attributeName="transform" type="rotate" from="0 240 200" to="360 240 200" dur="5s" repeatCount="indefinite" />
      <rect x="306" y="195" width="12" height="10" fill="#C29E08" />
      <rect x="292" y="198" width="12" height="4" fill="#3576C0" />
      <rect x="320" y="198" width="12" height="4" fill="#3576C0" />
    </g>
    <text x="440" y="62" class="aa-title">«Жасанды» = адам қолымен жасалған</text>
    <circle cx="452" cy="116" r="9" fill="#BDB8AE" stroke="#8E8A82" stroke-width="1.2" />
    <text x="472" y="121" class="aa-text"><tspan font-weight="800">Ай</tspan>: оны табиғат жаратқан</text>
    <rect x="445" y="152" width="14" height="11" fill="#C29E08" />
    <text x="472" y="163" class="aa-text"><tspan font-weight="800">Серік</tspan>: оны адамдар жасаған</text>
    <text x="440" y="214" class="aa-text">Екі дене де орбитада бірдей тартылыс</text>
    <text x="440" y="236" class="aa-text">заңдарымен қозғалады. Серік шынайы: ол</text>
    <text x="440" y="258" class="aa-text">сигнал таратады әрі Жерді түсіреді.</text>
    <text x="440" y="314" class="aa-bold">жасанды</text>
    <text x="568" y="314" class="aa-text">≠</text>
    <text x="592" y="314" class="aa-bold" textLength="88" lengthAdjust="spacingAndGlyphs">жалған</text>
    <line x1="589" y1="309" x2="683" y2="309" class="aa-strike" />
    <text x="440" y="346" class="aa-small">ЖИ де солай: мінез-құлқы шынайы, шығу тегі басқа.</text>
  </g>

  <g data-key="cols" data-only="1">
    <text x="450" y="58" class="aa-title aa-c">Қабілеттер қайдан алынады</text>
    <rect x="100" y="86" width="300" height="222" rx="14" class="aa-grey" />
    <text x="250" y="118" class="aa-bold aa-c">Адам</text>
    <rect x="135" y="146" width="230" height="44" rx="9" fill="#ffffff" stroke="#8E8A82" stroke-width="1.1" />
    <text x="250" y="168" class="aa-text aa-c">биологиялық эволюция</text>
    <rect x="135" y="204" width="230" height="44" rx="9" fill="#ffffff" stroke="#8E8A82" stroke-width="1.1" />
    <text x="250" y="226" class="aa-text aa-c">жеке тәжірибе</text>
    <rect x="500" y="86" width="300" height="222" rx="14" style="fill:#F0F5FB" class="aa-blue" />
    <text x="650" y="118" style="fill:#3576C0" class="aa-bold aa-c">Жасанды интеллект</text>
    <rect x="525" y="140" width="120" height="40" rx="9" class="aa-blue" /><text x="585" y="160" class="aa-text aa-c">математика</text>
    <rect x="655" y="140" width="120" height="40" rx="9" class="aa-blue" /><text x="715" y="160" class="aa-text aa-c">деректер</text>
    <rect x="525" y="194" width="120" height="40" rx="9" class="aa-blue" /><text x="585" y="214" class="aa-text aa-c">инженерия</text>
    <rect x="655" y="194" width="120" height="40" rx="9" class="aa-blue" /><text x="715" y="214" class="aa-text aa-c">есептеулер</text>
    <text x="650" y="270" class="aa-small aa-c">видеокарталар, дата-орталықтар</text>
  </g>
  <g data-key="colsNote" data-only="1">
    <text x="450" y="346" class="aa-text aa-c">Қабілеттер бірдей болуы мүмкін: екеуі де фотодан мысықты таниды. Көзі басқа.</text>
  </g>
  <g data-key="hlRight" data-only="1">
    <rect x="490" y="76" width="320" height="242" rx="18" class="aa-hl" />
    <text x="450" y="346" class="aa-bold aa-c">Мақалада әрі қарай: машина қандай сандарды,</text>
    <text x="450" y="368" class="aa-bold aa-c">қандай формуламен есептейді, параметрін қалай таңдайды.</text>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="who" data-focus="who">
      <div class="step-kicker">1-қадам · кім жасады</div>
      <h4>Адам интеллектін табиғат қалыптастырды, ЖИ-ді адамдар жасады</h4>
      <p>Адам интеллекті миллиондаған жылдық эволюцияда қалыптасты. Жасанды интеллектіні инженерлер мен бағдарламашылар жобалайды: бұл машинада ақылды мінез-құлықты қайталау әрекеті.</p>
    </div>
    <div class="step-panel" data-on="skills" data-focus="skills">
      <div class="step-kicker">2-қадам · алты қабілет</div>
      <h4>Ақылды мінез-құлық жеке қабілеттерге бөлінеді</h4>
      <p>Машина көруі, естуі, сөйлеуі, пайымдауы, әрекет таңдауы және жаңа ақпаратқа бейімделуі керек. Әр қабілет нақты есеппен тексеріледі: фотодағы объектіні тану, сөйлемді түсіну, ойында жүріс таңдау.</p>
    </div>
    <div class="step-panel" data-on="orbit" data-focus="orbit">
      <div class="step-kicker">3-қадам · жасанды серік</div>
      <h4>«Жасанды» деген «адам қолымен жасалған» дегенді білдіреді</h4>
      <p>Ай мен серік Жерді бірдей тартылыс заңдары бойынша айналады. Айды табиғат жаратқан, серікті адамдар жасаған. Соған қарамастан серік шынайы: ол сигнал таратады және Жерді суретке түсіреді. ЖИ де солай: «жасанды» сөзі мінез-құлықтың жалған екенін емес, оның шығу тегін білдіреді.</p>
    </div>
    <div class="step-panel" data-on="cols colsNote" data-focus="cols">
      <div class="step-kicker">4-қадам · қабілеттердің көзі</div>
      <h4>Айырмашылық мінез-құлықтың шығу көзінде</h4>
      <p>Адамның қабілеттері биологиялық эволюция мен жеке тәжірибеден қалыптасқан. ЖИ-де олар математикадан, деректерден, инженериядан және есептеу қуатынан алынады.</p>
    </div>
    <div class="step-panel" data-on="cols hlRight" data-focus="hlRight">
      <div class="step-kicker">5-қадам · әрі қарай не болады</div>
      <h4>Оң жақ бағанды талдаймыз</h4>
      <p>Мақалада әрі қарай «математика» мен «деректер» деген сөздердің артында не тұрғанын ашамыз: машина қандай сандарды қандай формулалармен есептейді және өз параметрлерін қалай таңдайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

## ЖИ салалары және неге қазір бәрі машиналық оқыту туралы айтады

ЖИ әртүрлі тәсілдерді біріктіреді. Бұрынғы жүйелерде бағдарламашылар ережелерді қолмен сипаттайтын: «егер объектінің төрт аяғы мен құйрығы болса және ол үрсе, онда бұл ит». Мұндай жүйелер эксперттік немесе rule-based жүйелер деп аталады.

Бірақ нақты есептердің көбі қолмен сипаттау үшін тым күрделі. Адам беттерінің, дауыстардың, жол жағдайларының, жазу стильдерінің немесе мысық фотоларының барлық нұсқасын тізіп шығу мүмкін емес. Сондықтан қазіргі ЖИ көбіне машиналық оқытуға сүйенеді: біз барлық ережені өзіміз жазбаймыз, машинаға деректерді көрсетеміз, ал ол заңдылықтарды өзі табады.

Машиналық оқытудың ішінде көпқабатты нейрондық желілерді қолданатын терең оқыту бар. Үлкен тілдік модельдер, компьютерлік көру, сөйлеуді тану және көптеген заманауи ұсыным жүйелері соған негізделген.

<div class="stage" id="stageAiHierarchy" tabindex="0">
  <div class="stage-figure">
<svg id="aiHier" viewBox="0 90 900 390" role="img" aria-label="Бірінің ішіне бірі салынған тіктөртбұрыштар: жасанды интеллект машиналық оқытуды, ал ол терең оқыту мен заманауи модельдерді қамтиды">
  <style>
    svg {
      background: #ffffff;
      font-family: Helvetica, Arial, sans-serif;
    }
    .title {
      font-size: 20px;
      font-weight: 800;
      fill: #111111;
    }
    .subtitle {
      font-size: 14px;
      fill: #111111;
      opacity: 0.72;
    }
    .step-pill {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      rx: 14;
    }
    .step-top {
      font-size: 14px;
      font-weight: 800;
      fill: #3576C0;
    }
    .step-bottom {
      font-size: 13px;
      font-weight: 700;
      fill: #111111;
    }
    .scene-panel {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      stroke-opacity: 0.25;
      rx: 18;
    }
    .ai-box {
      fill: #F7F5EF;
      stroke: #8E8A82;
      stroke-width: 1.3;
      rx: 18;
    }
    .ml-box {
      fill: #F0EEFF;
      stroke: #3576C0;
      stroke-width: 1.45;
      rx: 16;
    }
    .dl-box {
      fill: #EAF8F3;
      stroke: #73B222;
      stroke-width: 1.45;
      rx: 14;
    }
    .mini-box {
      fill: #ffffff;
      stroke: #73B222;
      stroke-width: 1.25;
      rx: 9;
    }
    .side-box {
      fill: #ffffff;
      stroke: #8E8A82;
      stroke-width: 1.15;
      rx: 10;
    }
    .box-title-ai {
      font-size: 17px;
      font-weight: 800;
      fill: #4F4A44;
    }
    .box-sub-ai {
      font-size: 13px;
      fill: #5E5850;
    }
    .box-title-ml {
      font-size: 17px;
      font-weight: 800;
      fill: #3576C0;
    }
    .box-sub-ml {
      font-size: 13px;
      fill: #3576C0;
      opacity: 0.88;
    }
    .box-title-dl {
      font-size: 17px;
      font-weight: 800;
      fill: #145F53;
    }
    .box-sub-dl {
      font-size: 13px;
      fill: #145F53;
      opacity: 0.85;
    }
    .mini-title {
      font-size: 16px;
      font-weight: 800;
      fill: #145F53;
    }
    .mini-sub {
      font-size: 12px;
      fill: #145F53;
      opacity: 0.85;
    }
    .side-title {
      font-size: 15px;
      font-weight: 800;
      fill: #4F4A44;
    }
    .explain {
      font-size: 17px;
      font-weight: 800;
      fill: #111111;
    }
    .explain-small {
      font-size: 14px;
      fill: #111111;
      opacity: 0.76;
    }
    .highlight-ai {
      fill: none;
      stroke: #C30B0A;
      stroke-width: 2.3;
      rx: 18;
      stroke-dasharray: 8 5;
    }
    .highlight-ml {
      fill: none;
      stroke: #C30B0A;
      stroke-width: 2.3;
      rx: 16;
      stroke-dasharray: 8 5;
    }
    .highlight-dl {
      fill: none;
      stroke: #C30B0A;
      stroke-width: 2.3;
      rx: 14;
      stroke-dasharray: 8 5;
    }
    .center {
      text-anchor: middle;
      dominant-baseline: middle;
    }
  </style>
  <rect x="40" y="112" width="830" height="340" class="scene-panel" />
  <g id="sceneContent">
    <g data-key="boxAI" data-only="1">
      <rect x="95" y="128" width="710" height="252" class="ai-box" />
      <text x="125" y="163" class="box-title-ai">Жасанды интеллект</text>
      <text x="125" y="186" class="box-sub-ai">Әртүрлі тәсілдердің ортақ «қолшатыры»</text>
    </g>
    <g data-key="boxML" data-only="1">
      <rect x="150" y="194" width="470" height="182" class="ml-box" />
      <text x="180" y="229" class="box-title-ml">Машиналық оқыту</text>
      <text x="180" y="252" class="box-sub-ml">Ережеден емес, деректен үйренеді</text>
    </g>
    <g data-key="boxDL" data-only="1">
      <rect x="202" y="258" width="370" height="105" class="dl-box" />
      <text x="232" y="286" class="box-title-dl">Терең оқыту</text>
      <text x="232" y="307" class="box-sub-dl">Көпқабатты нейрондық желілер</text>
    </g>
    <g data-key="boxMini" data-only="1">
      <rect x="225" y="317" width="96" height="42" class="mini-box" />
      <text x="273" y="334" class="mini-title center">LLM</text>
      <text x="273" y="350" class="mini-sub center">мәтін</text>
      <rect x="340" y="317" width="96" height="42" class="mini-box" />
      <text x="388" y="334" class="mini-title center">CNN</text>
      <text x="388" y="350" class="mini-sub center">көру</text>
      <rect x="455" y="317" width="96" height="42" class="mini-box" />
      <text x="503" y="334" class="mini-title center">Сөйлеу</text>
      <text x="503" y="350" class="mini-sub center">аудио</text>
    </g>
    <g data-key="boxSide" data-only="1">
      <rect x="645" y="174" width="135" height="52" class="side-box" />
      <text x="712.5" y="194" class="side-title center">Эксперттік</text>
      <text x="712.5" y="215" class="side-title center">жүйелер</text>
      <rect x="645" y="246" width="135" height="52" class="side-box" />
      <text x="712.5" y="266" class="side-title center">Логикалық</text>
      <text x="712.5" y="287" class="side-title center">ережелер</text>
      <rect x="645" y="318" width="135" height="52" class="side-box" />
      <text x="712.5" y="338" class="side-title center">Іздеу,</text>
      <text x="712.5" y="359" class="side-title center">жоспарлау</text>
    </g>
    <g data-key="hlAI" data-only="1">
      <rect x="95" y="128" width="710" height="252" class="highlight-ai" />
    </g>
    <g data-key="hlML" data-only="1">
      <rect x="150" y="194" width="470" height="182" class="highlight-ml" />
    </g>
    <g data-key="hlDL" data-only="1">
      <rect x="202" y="258" width="370" height="105" class="highlight-dl" />
    </g>
    <g data-key="hlSide" data-only="1">
      <rect x="635" y="168" width="155" height="212" class="highlight-ai" />
    </g>
    <g data-key="exp1" data-only="1">
      <text x="450" y="398" class="explain center">ЖИ: ең кең деңгей.</text>
      <text x="450" y="416" class="explain-small center">Бұған жүйеге интеллектуалдық есептерді шешкізудің әртүрлі тәсілі кіреді.</text>
    </g>
    <g data-key="exp2" data-only="1">
      <text x="450" y="398" class="explain center">Машиналық оқыту ЖИ құрамына кіреді.</text>
      <text x="450" y="416" class="explain-small center">Модель қолмен жазылған ереженің орнына деректерден заңдылық іздейді.</text>
    </g>
    <g data-key="exp3" data-only="1">
      <text x="450" y="398" class="explain center">Терең оқыту машиналық оқытудың құрамына кіреді.</text>
      <text x="450" y="416" class="explain-small center">Ол қабаттары көп нейрондық желілерді қолданады.</text>
    </g>
    <g data-key="exp4" data-only="1">
      <text x="450" y="398" class="explain center">Әр модель өз есебін шешеді.</text>
      <text x="450" y="416" class="explain-small center">Мәтінге LLM, көруге CNN, аудиоға сөйлеу модельдері.</text>
    </g>
    <g data-key="exp5" data-only="1">
      <text x="450" y="398" class="explain center">ЖИ-дің бәрі бірдей деректерден үйренбейді.</text>
      <text x="450" y="416" class="explain-small center">Эксперттік жүйелер алдын ала берілген ережемен жұмыс істей алады.</text>
    </g>
    <g data-key="exp6" data-only="1">
      <text x="450" y="392" class="explain center">ЖИ ⊃ Машиналық оқыту ⊃ Терең оқыту ⊃ LLM / CNN / сөйлеу</text>
      <text x="450" y="414" class="explain-small center">LLM бүкіл ЖИ емес, терең оқытудың бір тармағы ғана.</text>
    </g>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="boxAI hlAI exp1" data-focus="boxAI">
      <div class="step-kicker">1-қадам · жасанды интеллект</div>
      <h4>ЖИ: ең кең деңгей</h4>
      <p>Ақылды мінез-құлыққа еліктейтін жүйелердің жалпы класы жасанды интеллект деп аталады. Бұған жүйеге интеллектуалдық есептерді шешкізудің әртүрлі тәсілі кіреді: қолмен жазылған ережелерден бастап деректерден үйренуге дейін.</p>
    </div>
    <div class="step-panel" data-on="boxAI boxML hlML exp2" data-focus="boxML">
      <div class="step-kicker">2-қадам · машиналық оқыту</div>
      <h4>ЖИ ішінде машиналық оқыту пайда болады</h4>
      <p>ЖИ-дің жүйе алдын ала жазылған ережелерден емес, деректерден үйренетін бөлігі машиналық оқыту деп аталады: қолмен жазылған нұсқаулардың орнына модель заңдылықтарды өзі іздейді.</p>
    </div>
    <div class="step-panel" data-on="boxAI boxML boxDL hlDL exp3" data-focus="boxDL">
      <div class="step-kicker">3-қадам · терең оқыту</div>
      <h4>ML ішінде терең оқыту бар</h4>
      <p>Терең оқыту машиналық оқытудың құрамына кіреді және көпқабатты нейрондық желілерге негізделеді: қабат неғұрлым көп болса, модель соғұрлым күрделі заңдылықтарды таба алады.</p>
    </div>
    <div class="step-panel" data-on="boxAI boxML boxDL boxMini exp4" data-focus="boxMini">
      <div class="step-kicker">4-қадам · әртүрлі модельдер</div>
      <h4>Deep learning ішінде әртүрлі модельдер бар</h4>
      <p>Әр архитектура өз есебін шешеді: LLM мәтінмен, CNN суреттермен, ал жеке модельдер сөйлеумен және аудиомен жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="boxAI boxML boxDL boxMini boxSide hlSide exp5" data-focus="boxSide">
      <div class="step-kicker">5-қадам · тек ML емес</div>
      <h4>ЖИ машиналық оқытумен шектелмейді</h4>
      <p>ЖИ-ге ережеге негізделген жүйелер, іздеу және жоспарлау да кіреді. ЖИ-дің бәрі бірдей деректерден үйренбейді: эксперттік жүйелер алдын ала берілген логикалық ережелермен жұмыс істей алады.</p>
    </div>
    <div class="step-panel" data-on="boxAI boxML boxDL boxMini boxSide exp6" data-focus="">
      <div class="step-kicker">6-қадам · қорытынды</div>
      <h4>Толық иерархия</h4>
      <p>Толық тізбек мынадай: ЖИ ⊃ машиналық оқыту ⊃ терең оқыту ⊃ LLM / CNN / сөйлеу. LLM бүкіл ЖИ емес, терең оқытудың ішіндегі бір тармақ қана.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

## Айқын бағдарламалау және машиналық оқыту

Айырмашылықты қарапайым есептен түсіну оңай. Автомобиль жүрген қашықтықты табу керек делік. Жылдамдық пен уақыт белгілі. Мұның мектептен таныс классикалық формуласы бар:

$$S = v \cdot t$$

Мұнда кірістер мен шығыстың байланысы толық белгілі. Бағдарламаны бірден жаза салуға болады:

```python
def distance(velocity, time):
    return velocity * time
```

Бұл айқын бағдарламалау: адам ережені біледі және оны кодқа жазады. Машинаға үйренудің қажеті жоқ, өйткені бүкіл логиканы бағдарламашы беріп қойған.

Енді басқа есеп: фотода мысық па, әлде ит пе, соны анықтау керек. Бұған формула жоқ. `if pixel[3][5] == "мұрт": return "cat"` сияқты сенімді ереже жазу мүмкін емес. Суреттер тым әртүрлі: жарық, поза, фон, ракурс, объектінің өлшемі және камера сапасы өзгеріп отырады.

<div class="ai-live" id="aiPixel">
  <div class="stage-figure">
<svg id="aiPixelSvg" viewBox="0 0 900 400" role="img" aria-label="16-ға 16 пиксельдік мысық: жарық өзгергенде және мысық жылжығанда бір пиксельдің мәні өзгеріп, пиксельге негізделген ереже іске қосылмай қалады">
  <g data-pix="cat"></g>
  <g data-pix="side"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-live-btns" role="group" aria-label="Мысықтың суреті">
      <button type="button" data-preset="0" aria-pressed="true">Қалыпты жарық</button>
      <button type="button" data-preset="1" aria-pressed="false">Көлеңкеде</button>
      <button type="button" data-preset="2" aria-pressed="false">Мысық жылжыды</button>
    </div>
    <div class="ai-slider"><label for="aiPixLight">Жарық <output id="aiPixLightOut">100 %</output></label>
      <input id="aiPixLight" type="range" min="0.2" max="1.3" step="0.05" value="1"></div>
    <div class="ai-slider"><label for="aiPixDx">Оңға жылжу <output id="aiPixDxOut">0</output></label>
      <input id="aiPixDx" type="range" min="-3" max="3" step="1" value="0"></div>
    <div class="ai-slider"><label for="aiPixDy">Төмен жылжу <output id="aiPixDyOut">0</output></label>
      <input id="aiPixDy" type="range" min="-3" max="3" step="1" value="0"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Бір пиксель · үш сурет</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('aiPixel');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var PAL = {
    '.': [172, 203, 236], d: [58, 42, 34], o: [232, 142, 44], p: [238, 150, 162], w: [246, 244, 238],
    g: [96, 172, 64], k: [90, 90, 90], r: [195, 11, 10], y: [240, 200, 40]
  };
  var CAT = [
    '................', '..d..........d..', '..dd........dd..', '..dpd......dpd..',
    '..dppddddddppd..', '.dooooooooooood.', '.dooooooooooood.', '.doogdoooodgood.',
    '.doodgoooogdood.', '.dooooooooooood.', 'kdwwwwwppwwwwwdk', 'kdwwwwdwwdwwwwdk',
    '..dwwwwddwwwwd..', '...dddddddddd...', '....rrrrrrrr....', '....rrryyrrr....'
  ];
  var N = 16, CELL = 20, X0 = 50, Y0 = 34, R0 = 7, C0 = 4, RULE = 137;
  var PRESETS = [[1, 0, 0], [0.45, 0, 0], [1, 3, 2]];

  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function gray(c) { return Math.round(0.299 * c[0] + 0.587 * c[1] + 0.114 * c[2]); }
  function hex(c) { return 'rgb(' + c[0] + ',' + c[1] + ',' + c[2] + ')'; }

  // кадр: сдвиг (фон заполняет освободившиеся клетки), затем множитель освещения
  function frame(light, dx, dy) {
    var out = [];
    for (var r = 0; r < N; r++) {
      var row = [];
      for (var c = 0; c < N; c++) {
        var sr = r - dy, sc = c - dx;
        var base = (sr >= 0 && sr < N && sc >= 0 && sc < N) ? PAL[CAT[sr][sc]] : PAL['.'];
        row.push(base.map(function (v) { return Math.min(255, Math.max(0, Math.round(v * light))); }));
      }
      out.push(row);
    }
    return out;
  }

  var gCat = svg.querySelector('[data-pix="cat"]');
  var gSide = svg.querySelector('[data-pix="side"]');
  var cells = [];
  for (var r = 0; r < N; r++) {
    cells.push([]);
    for (var c = 0; c < N; c++) {
      var rc = el('rect', { x: X0 + c * CELL, y: Y0 + r * CELL, width: CELL, height: CELL, stroke: '#ffffff', 'stroke-width': 0.6 }, gCat);
      rc.dataset.r = r; rc.dataset.c = c;
      cells[r].push(rc);
    }
  }
  el('rect', { x: X0 + C0 * CELL - 1.5, y: Y0 + R0 * CELL - 1.5, width: CELL + 3, height: CELL + 3,
               fill: 'none', stroke: '#C30B0A', 'stroke-width': 3.2 }, gCat);
  var hoverBox = el('rect', { width: CELL, height: CELL, fill: 'none', stroke: '#111111', 'stroke-width': 2, visibility: 'hidden' }, gCat);
  var hoverText = el('text', { x: X0, y: Y0 + N * CELL + 26, 'font-size': 13, fill: '#5E5850', 'font-family': 'Helvetica, Arial, sans-serif' }, gCat,
                     'Сандарын көру үшін курсорды пиксельге апарыңыз');

  var F = 'Helvetica, Arial, sans-serif', MONO = 'Menlo, Consolas, "Courier New", monospace';
  el('text', { x: 430, y: 60, 'font-size': 18, 'font-weight': 800, fill: '#111111', 'font-family': F }, gSide, 'Пиксель (7, 4): 7-жол, 4-баған');
  var zoom = el('rect', { x: 430, y: 84, width: 96, height: 96, rx: 6, stroke: '#C30B0A', 'stroke-width': 3 }, gSide);
  var bigNum = el('text', { x: 552, y: 146, 'font-size': 54, 'font-weight': 800, fill: '#111111', 'font-family': F }, gSide, '137');
  el('text', { x: 552, y: 172, 'font-size': 13, fill: '#5E5850', 'font-family': F }, gSide, 'жарықтық: 0 қара, 255 ақ');
  var rgbText = el('text', { x: 430, y: 206, 'font-size': 14, fill: '#111111', 'font-family': MONO }, gSide, '');
  el('rect', { x: 430, y: 226, width: 420, height: 72, rx: 10, fill: '#ffffff', stroke: '#3576C0', 'stroke-width': 1.6 }, gSide);
  el('text', { x: 448, y: 256, 'font-size': 16, fill: '#3576C0', 'font-family': MONO }, gSide, 'if pixel[7][4] == 137:');
  el('text', { x: 448, y: 282, 'font-size': 16, fill: '#3576C0', 'font-family': MONO }, gSide, '    return "мысық"');
  var verdict = el('text', { x: 430, y: 330, 'font-size': 17, 'font-weight': 800, 'font-family': F }, gSide, '');
  var verdict2 = el('text', { x: 430, y: 356, 'font-size': 14, fill: '#5E5850', 'font-family': F }, gSide, '');

  var lightIn = document.getElementById('aiPixLight');
  var dxIn = document.getElementById('aiPixDx');
  var dyIn = document.getElementById('aiPixDy');
  var presetBtns = Array.prototype.slice.call(root.querySelectorAll('[data-preset]'));
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');
  var img = frame(1, 0, 0);

  function describe(light, dx, dy, v) {
    var hit = v === RULE;
    if (dx === 0 && dy === 0 && light === 1) {
      return ['Бұл суретте ереже іске қосылды',
        '(7, 4) пикселі жасыл көзге түсті, оның жарықтығы 137. Бағдарламашы осы санды көріп, «егер 137 болса, онда мысық» деген ереже жазады.'];
    }
    if (dx === 0 && dy === 0) {
      return [hit ? 'Ереже әзірге жұмыс істеп тұр' : 'Мысық сол, сан басқа',
        'Жарық ' + Math.round(light * 100) + ' %: R, G, B каналдарының көбейткіші ' + light.toFixed(2) +
        ', көз пикселінің жаңа мәні ' + v + '. Мысық та, көз де орнында, ал ереже нақты санды тексереді.'];
    }
    var moves = [];
    if (dx) moves.push(' ' + Math.abs(dx) + ' ' + (Math.abs(dx) === 1 ? 'пиксельге' : 'пиксельге') + (dx > 0 ? ' оңға' : ' солға'));
    if (dy) moves.push(' ' + Math.abs(dy) + ' ' + (Math.abs(dy) === 1 ? 'пиксельге' : 'пиксельге') + (dy > 0 ? ' төмен' : ' жоғары'));
    return [hit ? 'Сан кездейсоқ сәйкес келді' : 'Мысық жылжыды, көздің орнында басқа бөлік тұр',
      'Мысық ' + moves.join(' және ') + ' жылжыды. Енді (7, 4) ұяшығына суреттің басқа бөлігі түседі, оның жарықтығы ' + v +
      '. Нақты фотоларда бұған қоса поза, фон, ракурс, өлшем және камера өзгереді, солармен бірге барлық сан да бірден өзгереді.'];
  }

  function update() {
    var light = +lightIn.value, dx = +dxIn.value, dy = +dyIn.value;
    document.getElementById('aiPixLightOut').textContent = Math.round(light * 100) + ' %';
    document.getElementById('aiPixDxOut').textContent = dx;
    document.getElementById('aiPixDyOut').textContent = dy;
    img = frame(light, dx, dy);
    for (var r = 0; r < N; r++) for (var c = 0; c < N; c++) cells[r][c].setAttribute('fill', hex(img[r][c]));
    var px = img[R0][C0], v = gray(px), hit = v === RULE;
    zoom.setAttribute('fill', hex(px));
    bigNum.textContent = v;
    rgbText.textContent = 'R ' + px[0] + '   G ' + px[1] + '   B ' + px[2];
    verdict.textContent = hit ? '✓ ереже іске қосылды: «мысық»' : '✗ ереже іске қосылмады: ' + v + ' ≠ 137';
    verdict.setAttribute('fill', hit ? '#4E8A12' : '#C30B0A');
    verdict2.textContent = hit ? 'Бұл суретте сан сәйкес келді.' : 'Суретте бәрібір мысық тұр.';
    presetBtns.forEach(function (b, i) {
      var p = PRESETS[i];
      b.setAttribute('aria-pressed', String(p[0] === light && p[1] === dx && p[2] === dy));
    });
    var d = describe(light, dx, dy, v);
    titleEl.textContent = d[0];
    textEl.textContent = d[1];
  }

  function showHover(r, c) {
    var px = img[r][c];
    hoverBox.setAttribute('x', X0 + c * CELL); hoverBox.setAttribute('y', Y0 + r * CELL);
    hoverBox.setAttribute('visibility', 'visible');
    hoverText.textContent = 'пиксель (' + r + ', ' + c + '): R ' + px[0] + ', G ' + px[1] + ', B ' + px[2] + ' → жарықтығы ' + gray(px);
  }
  gCat.addEventListener('mouseover', function (e) {
    var t = e.target;
    if (t.dataset && t.dataset.r !== undefined) showHover(+t.dataset.r, +t.dataset.c);
  });
  gCat.addEventListener('click', function (e) {
    var t = e.target;
    if (t.dataset && t.dataset.r !== undefined) showHover(+t.dataset.r, +t.dataset.c);
  });
  gCat.addEventListener('mouseleave', function () { hoverBox.setAttribute('visibility', 'hidden'); });

  presetBtns.forEach(function (b, i) {
    b.addEventListener('click', function () {
      lightIn.value = PRESETS[i][0]; dxIn.value = PRESETS[i][1]; dyIn.value = PRESETS[i][2];
      update();
    });
  });
  [lightIn, dxIn, dyIn].forEach(function (inp) { inp.addEventListener('input', update); });
  update();
})();
</script>

Машиналық оқыту осы жерден басталады. Біз модельге «кіріс → дұрыс жауап» түріндегі көп мысал көрсетеміз, ал ол жаңа ұқсас мысалдарда дұрыс жауап беретіндей етіп ішкі параметрлерін таңдайды.

<div class="stage" id="stageExplicitVsML" tabindex="0">
  <div class="stage-figure">
<svg id="explicitMl" viewBox="262 70 638 390" role="img" aria-label="Айқын бағдарламалау мен машиналық оқытуды жол уақытын есептеу мысалында салыстыру">
  <style>
    svg {
      background: #ffffff;
      font-family: Helvetica, Arial, sans-serif;
    }
    .title {
      font-size: 21px;
      font-weight: 800;
      fill: #111111;
    }
    .subtitle {
      font-size: 14px;
      fill: #111111;
      opacity: 0.75;
    }
    .scene-panel {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      stroke-opacity: 0.28;
      rx: 16;
    }
    .scene-title {
      font-size: 16px;
      font-weight: 800;
      fill: #111111;
    }
    .node-blue {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-yellow {
      fill: #ffffff;
      stroke: #C29E08;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-green {
      fill: #ffffff;
      stroke: #73B222;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-red {
      fill: #ffffff;
      stroke: #C30B0A;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-bold {
      font-size: 15px;
      font-weight: 800;
      fill: #111111;
    }
    .left-text {
      font-size: 15px;
      fill: #111111;
    }
    .small {
      font-size: 12px;
      fill: #111111;
      opacity: 0.78;
    }
    .formula {
      font-size: 24px;
      font-weight: 800;
      fill: #111111;
    }
    .formula-small {
      font-size: 18px;
      font-weight: 800;
      fill: #111111;
    }
    .center {
      text-anchor: middle;
      dominant-baseline: middle;
    }
    .arrow {
      stroke: #3576C0;
      stroke-width: 2.2;
      fill: none;
      marker-end: url(#arrowHeadBlueEM);
    }
    .arrow-red {
      stroke: #C30B0A;
      stroke-width: 2;
      fill: none;
      marker-end: url(#arrowHeadRedEM);
    }
    .route {
      stroke: #3576C0;
      stroke-width: 3.3;
      fill: none;
      stroke-linecap: round;
    }
    .dot {
      fill: #3576C0;
    }
    .code-box {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.6;
      rx: 10;
    }
    .code-title {
      font-size: 14px;
      font-weight: 800;
      fill: #3576C0;
    }
    .code {
      font-family: "Courier New", Courier, monospace;
      font-size: 14px;
      fill: #3576C0;
    }
    .table-box {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      rx: 8;
    }
    .table-line {
      stroke: #3576C0;
      stroke-width: 1.1;
      stroke-opacity: 0.35;
    }
    .table-head {
      font-size: 14px;
      font-weight: 800;
      fill: #3576C0;
      text-anchor: middle;
      dominant-baseline: middle;
    }
    .table-cell {
      font-size: 14px;
      fill: #111111;
      text-anchor: middle;
      dominant-baseline: middle;
    }
  </style>
  <defs>
    <marker id="arrowHeadBlueEM" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#3576C0" />
    </marker>
    <marker id="arrowHeadRedEM" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#C30B0A" />
    </marker>
  </defs>
  <rect x="292" y="90" width="584" height="350" class="scene-panel" />
  <g id="sceneContent">
    <g data-key="step1" data-only="1">
      <text x="328" y="130" class="scene-title">Мінсіз жағдай</text>
      <text x="328" y="154" class="small">Жылдамдық тұрақты. Жол қарапайым.</text>
      <circle cx="350" cy="250" r="6" class="dot" />
      <path d="M350 250 C400 250, 430 214, 480 238 C535 263, 575 208, 628 238 C680 266, 725 250, 820 250" class="route" />
      <circle cx="820" cy="250" r="6" class="dot" />
      <text x="335" y="276" class="small">start</text>
      <text x="797" y="276" class="small">finish</text>
      <line x1="350" y1="318" x2="820" y2="318" stroke="#3576C0" stroke-width="1.5" stroke-opacity="0.7" />
      <line x1="350" y1="311" x2="350" y2="325" stroke="#3576C0" stroke-width="1.5" />
      <line x1="820" y1="311" x2="820" y2="325" stroke="#3576C0" stroke-width="1.5" />
      <text x="585" y="342" class="formula-small center">S = 10 км</text>
    </g>
    <g data-key="step2" data-only="1">
      <text x="328" y="130" class="scene-title">Explicit programming сызбасы</text>
      <rect x="328" y="205" width="112" height="66" class="node-blue" />
      <text x="384" y="230" class="node-bold center">Деректер</text>
      <text x="384" y="252" class="small center">S, v</text>
      <path d="M452 238 L502 238" class="arrow" />
      <rect x="514" y="205" width="136" height="66" class="node-yellow" />
      <text x="582" y="230" class="node-bold center">Ереже</text>
      <text x="582" y="252" class="small center">t = S / v</text>
      <path d="M662 238 L712 238" class="arrow" />
      <rect x="724" y="205" width="96" height="66" class="node-green" />
      <text x="772" y="230" class="node-bold center">Жауап</text>
      <text x="772" y="252" class="small center">t</text>
      <text x="584" y="345" class="formula-small center">Деректер + ереже → жауап</text>
    </g>
    <g data-key="step3" data-only="1">
      <text x="328" y="130" class="scene-title">Бағдарламаның ішінде не болады?</text>
      <rect x="328" y="226" width="118" height="74" class="node-blue" />
      <text x="387" y="252" class="node-bold center">Деректер</text>
      <text x="387" y="276" class="small center">S = 10, v = 1</text>
      <path d="M456 263 L486 263" class="arrow" />
      <rect x="532" y="158" width="160" height="42" class="node-yellow" />
      <text x="612" y="179" class="node-bold center">Компьютер</text>
      <rect x="498" y="218" width="250" height="122" class="code-box" />
      <text x="520" y="246" class="code-title">Python</text>
      <text x="520" y="280" class="code">def travel_time(S, v):</text>
      <text x="548" y="310" class="code">return S / v</text>
      <path d="M760 263 L790 263" class="arrow" />
      <rect x="802" y="226" width="58" height="74" class="node-green" />
      <text x="831" y="252" class="node-bold center">Жауап</text>
      <text x="831" y="278" class="formula-small center" style="font-size:93%">10 сағ</text>
      <text x="584" y="388" class="left-text center">Мұнда оқыту жоқ. Компьютер адам алдын ала жазған</text>
      <text x="584" y="418" class="left-text center">функцияны ғана орындайды.</text>
    </g>
    <g data-key="step4" data-only="1">
      <text x="584" y="195" class="title center">Компьютерді қалай үйретуге болады?</text>
      <text x="584" y="250" class="formula-small center">Ол ережені өзі таба ала ма?</text>
      <text x="584" y="292" class="formula-small center">Мысалы: t мәні S пен v-ға тәуелді</text>
    </g>
    <g data-key="step5" data-only="1">
      <text x="584" y="195" class="title center">Компьютерге мысалдар берейік</text>
      <text x="584" y="250" class="formula-small center">Ол кіріс деректер мен дұрыс жауаптарды көреді.</text>
      <text x="584" y="292" class="formula-small center">Содан кейін заңдылықты табуға тырысады.</text>
    </g>
    <g data-key="step6" data-only="1">
      <text x="328" y="130" class="scene-title">Оқыту деректері</text>
      <rect x="410" y="164" width="300" height="198" class="table-box" />
      <line x1="410" y1="206" x2="710" y2="206" class="table-line" />
      <line x1="410" y1="245" x2="710" y2="245" class="table-line" />
      <line x1="410" y1="284" x2="710" y2="284" class="table-line" />
      <line x1="410" y1="323" x2="710" y2="323" class="table-line" />
      <line x1="510" y1="164" x2="510" y2="362" class="table-line" />
      <line x1="610" y1="164" x2="610" y2="362" class="table-line" />
      <text x="460" y="186" class="table-head">S</text>
      <text x="560" y="186" class="table-head">v</text>
      <text x="660" y="186" class="table-head">t</text>
      <text x="460" y="226" class="table-cell">100</text>
      <text x="560" y="226" class="table-cell">5</text>
      <text x="660" y="226" class="table-cell">20</text>
      <text x="460" y="265" class="table-cell">10</text>
      <text x="560" y="265" class="table-cell">2</text>
      <text x="660" y="265" class="table-cell">5</text>
      <text x="460" y="304" class="table-cell">5</text>
      <text x="560" y="304" class="table-cell">1</text>
      <text x="660" y="304" class="table-cell">5</text>
      <text x="460" y="343" class="table-cell">20</text>
      <text x="560" y="343" class="table-cell">4</text>
      <text x="660" y="343" class="table-cell">5</text>
      <path d="M760 226 L715 226" class="arrow-red" />
      <text x="772" y="230" class="small">жауап</text>
      <path d="M760 343 L715 343" class="arrow-red" />
      <text x="772" y="347" class="small">жауап</text>
    </g>
    <g data-key="step7" data-only="1">
      <rect x="328" y="156" width="170" height="178" class="node-blue" />
      <text x="413" y="180" class="node-bold center">Деректер</text>
      <rect x="350" y="198" width="126" height="108" class="table-box" />
      <line x1="350" y1="225" x2="476" y2="225" class="table-line" />
      <line x1="350" y1="252" x2="476" y2="252" class="table-line" />
      <line x1="350" y1="279" x2="476" y2="279" class="table-line" />
      <line x1="392" y1="198" x2="392" y2="306" class="table-line" />
      <line x1="434" y1="198" x2="434" y2="306" class="table-line" />
      <text x="371" y="212" class="table-head">S</text>
      <text x="413" y="212" class="table-head">v</text>
      <text x="455" y="212" class="table-head">t</text>
      <text x="371" y="238" class="table-cell">100</text>
      <text x="413" y="238" class="table-cell">5</text>
      <text x="455" y="238" class="table-cell">20</text>
      <text x="371" y="265" class="table-cell">10</text>
      <text x="413" y="265" class="table-cell">2</text>
      <text x="455" y="265" class="table-cell">5</text>
      <text x="371" y="292" class="table-cell">20</text>
      <text x="413" y="292" class="table-cell">4</text>
      <text x="455" y="292" class="table-cell">5</text>
      <path d="M510 245 L560 245" class="arrow" />
      <rect x="572" y="196" width="130" height="98" class="node-yellow" />
      <text x="637" y="223" class="node-bold center">Модель</text>
      <text x="637" y="253" class="small center">байланыс іздейді</text>
      <path d="M714 245 L760 245" class="arrow" />
      <rect x="772" y="196" width="44" height="98" class="node-green" />
      <text x="794" y="223" class="node-bold center">t</text>
      <text x="794" y="253" class="small center">жауап</text>
      <text x="584" y="380" class="formula-small center">Оқытудан кейін модель шамамен мынаны біледі:</text>
      <text x="584" y="410" class="formula center">t = f(S, v)</text>
    </g>
    <g data-key="step8" data-only="1">
      <text x="328" y="130" class="scene-title">Жаңа мысал</text>
      <rect x="328" y="208" width="130" height="72" class="node-blue" />
      <text x="393" y="232" class="node-bold center">Жаңа деректер</text>
      <text x="393" y="256" class="small center">S = 10, v = 1</text>
      <path d="M470 244 L528 244" class="arrow" />
      <rect x="540" y="200" width="144" height="88" class="node-yellow" />
      <text x="612" y="228" class="node-bold center">Модель</text>
      <text x="612" y="252" class="small center">оқытылған</text>
      <path d="M696 244 L750 244" class="arrow" />
      <rect x="762" y="208" width="60" height="72" class="node-green" />
      <text x="792" y="232" class="node-bold center">t</text>
      <text x="792" y="256" class="small center">?</text>
      <text x="584" y="370" class="formula-small center">Модель уақытты болжауы керек.</text>
      <text x="584" y="406" class="formula center">t ≈ 10 сағ</text>
    </g>
    <g data-key="step9" data-only="1">
      <text x="430" y="146" class="scene-title center">Explicit programming</text>
      <rect x="332" y="172" width="196" height="112" class="node-blue" />
      <text x="430" y="206" class="formula-small center">Деректер + ереже</text>
      <text x="430" y="236" class="formula-small center">→</text>
      <text x="430" y="264" class="formula-small center">Жауап</text>
      <text x="430" y="330" class="small center">Ережені адам алдын ала жазады.</text>
      <line x1="584" y1="146" x2="584" y2="340" stroke="#3576C0" stroke-width="1.2" stroke-opacity="0.28" />
      <text x="738" y="146" class="scene-title center">Machine learning</text>
      <rect x="640" y="172" width="196" height="112" class="node-yellow" />
      <text x="738" y="206" class="formula-small center">Деректер + жауаптар</text>
      <text x="738" y="236" class="formula-small center">→</text>
      <text x="738" y="264" class="formula-small center">Модель</text>
      <text x="738" y="330" class="small center">Модель ережені мысалдардан үйренеді.</text>
    </g>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · есептің шарты</div>
      <h4>Қарапайым есеп</h4>
      <p>Қашықтық S = 10 км және жылдамдық v = 1 км/сағ болғанда қозғалыс уақытын табу керек. Бұл тәуелділікті екі жолмен алуға болатынын көрейік: дайын формуламен немесе оқыту арқылы.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · айқын бағдарламалау</div>
      <h4>Ереже белгілі: формуланы жаза саламыз</h4>
      <p>Кіріс пен шығыстың байланысы алдын ала белгілі болса, адам оны ереже түрінде өзі жазады: деректер мен ереже бірге жауап береді.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · кодты орындау</div>
      <h4>Компьютер дайын формуланы орындайды</h4>
      <p>Компьютер адам алдын ала жазған <code>t = S / v</code> функциясына S = 10 және v = 1 сандарын қойып, t = 10 сағ деген жауап алады. Мұнда оқыту жоқ, тек дайын формуламен есептеу бар.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · сұрақ</div>
      <h4>Ал компьютер ережені өзі таба ала ма?</h4>
      <p>Дайын формуладан басқа идеяға көшеміз: S, v және t арасындағы тәуелділікті тікелей айтып бермесек те, компьютер оны өзі таба алады.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · оқыту идеясы</div>
      <h4>Формуланың орнына көп мысал көрсетеміз</h4>
      <p>Формуланы қолмен жазбаймыз. Оның орнына компьютерге «кіріс → жауап» түріндегі көп дайын мысал көрсетеміз, ал ол солардан заңдылықты өзі табуға тырысады.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · оқыту деректері</div>
      <h4>Кестенің әр жолы бір мысалды сипаттайды</h4>
      <p>Енді бізде бір есеп емес, мысалдар жиыны бар: әртүрлі S пен v үшін дұрыс жауап t белгілі. Модель дәл осындай жұптардан үйренеді.</p>
    </div>
    <div class="step-panel" data-on="step7" data-focus="step7">
      <div class="step-kicker">7-қадам · модель заңдылық іздейді</div>
      <h4>Модель S, v және t арасындағы байланысты іздейді</h4>
      <p>Модель оқыту мысалдарына қарап, жасырын ережені табуға тырысады. Оқытудан кейін ол мынаны шамамен біледі: t = f(S, v).</p>
    </div>
    <div class="step-panel" data-on="step8" data-focus="step8">
      <div class="step-kicker">8-қадам · болжау</div>
      <h4>Оқытылған модель жаңа мысал алады</h4>
      <p>Оқытудан кейін модельге дайын жауабы жоқ деректерді беруге болады (S = 10, v = 1). Ол t = S / v формуласын айқын түрде білмей-ақ нәтижені болжайды: t ≈ 10 сағ.</p>
    </div>
    <div class="step-panel" data-on="step9" data-focus="step9">
      <div class="step-kicker">9-қадам · салыстыру</div>
      <h4>Екі тәсілдің басты айырмашылығы</h4>
      <p>Explicit programming тәсілінде адам ережені алдын ала жазады, деректер мен ереже жауап береді. Machine learning тәсілінде деректер мен жауаптар алдын ала белгілі, ал ереже (модель) оқыту нәтижесінде шығады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

## Бір формула неге көбіне жеткіліксіз

Тіпті сапар туралы есеп те шын өмірде көрінгеннен күрделірек. Қозғалыс уақытын формуламен бағалауға болады:

$$t = \frac{S}{v}$$

Бірақ шын өмірде уақыт қашықтық пен орташа жылдамдыққа ғана тәуелді емес. Кептеліс, ауа райы, аялдаулар, жол сапасы, бағдаршамдар, жүргізушінің жүру мәнері және басқа да көптеген факторлар бар. Формалды түрде былай жазар едік:

$$t = f(S, v, \text{кептеліс}, \text{ауа райы}, \text{аялдаулар}, \ldots)$$

`f` функциясын қолмен жазу әдетте қиын. Бірақ көптеген нақты сапарды жинап, модельге осы тәуелділікті өзі жуықтауға мүмкіндік беруге болады.

<div class="stage" id="stageRealFactorsQuestion" tabindex="0">
  <div class="stage-figure">
<svg id="realFactors" viewBox="0 80 900 320" role="img" aria-label="Сұрақ: t = S / v формуласы жеткілікті ме, сондай-ақ жол уақытына шын мәнінде әсер ететін факторлар тізімі">
  <style>
    svg {
      background: #ffffff;
      font-family: Helvetica, Arial, sans-serif;
    }
    .title {
      font-size: 24px;
      font-weight: 700;
      fill: #111111;
    }
    .scene-panel {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      stroke-opacity: 0.28;
      rx: 16;
    }
    .node-red {
      fill: #ffffff;
      stroke: #C30B0A;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-bold {
      font-size: 15px;
      font-weight: 700;
      fill: #111111;
    }
    .text {
      font-size: 16px;
      fill: #111111;
    }
    .formula {
      font-size: 22px;
      font-weight: 700;
      fill: #111111;
    }
    .center {
      text-anchor: middle;
      dominant-baseline: middle;
    }
  </style>
  <rect x="32" y="100" width="826" height="280" class="scene-panel" />
  <g id="sceneContent">
    <g data-key="step1" data-only="1">
      <text x="445" y="215" class="title center">Бірақ қозғалыс мінсіз бе?</text>
      <text x="445" y="265" class="text center">Тек t = S / v формуласы жеткілікті ме?</text>
    </g>
    <g data-key="step2" data-only="1">
      <text x="445" y="145" class="title center">Жоқ, шын өмірде бәрі күрделірек</text>
      <text x="445" y="190" class="text center">Уақыт қашықтық пен жылдамдыққа ғана тәуелді емес.</text>
      <rect x="120" y="230" width="120" height="54" class="node-red" />
      <text x="180" y="257" class="node-bold center">Кептеліс</text>
      <rect x="280" y="230" width="120" height="54" class="node-red" />
      <text x="340" y="257" class="node-bold center">Ауа райы</text>
      <rect x="440" y="230" width="120" height="54" class="node-red" />
      <text x="500" y="257" class="node-bold center">Аялдау</text>
      <rect x="600" y="230" width="120" height="54" class="node-red" />
      <text x="660" y="257" class="node-bold center">Жол</text>
      <text x="445" y="335" class="formula center">t = f(S, v, кептеліс, ауа райы, ...)</text>
    </g>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · сұрақ</div>
      <h4>Бірақ қозғалыс мінсіз бе?</h4>
      <p>t = S / v формуласы жылдамдық тұрақты, жол қарапайым деп есептейді. Нақты сапар үшін бұл жеткілікті ме?</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · жауап</div>
      <h4>Жоқ, шын өмірде бәрі күрделірек</h4>
      <p>Уақыт қашықтық пен жылдамдыққа ғана тәуелді емес: кептеліс, ауа райы, аялдаулар және жол сапасы бар. Формалды түрде мұны t = f(S, v, кептеліс, ауа райы, ...) деп жазуға болады, бірақ мұндай функцияны қолмен жазу қиын.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

## Машина қалай үйренеді?

Машина толық мағынасында адамша үйренбейді. Дегенмен мұндағы «оқыту» сөзінің математикалық мағынасы бар: модель параметрлерін оқыту мысалдарындағы қате азаятындай етіп таңдау.

Модельдің «бапталатын тұтқалары» бар, олар параметрлер деп аталады. Басында олар кездейсоқ болуы мүмкін. Модель болжам жасайды, біз оны дұрыс жауаппен салыстырып, қатені есептейміз және параметрлерді қате азаятын бағытқа қарай аздап өзгертеміз. Содан кейін мұны қайта-қайта қайталаймыз.

Қарапайым түрде цикл былай көрінеді:

1. модельге деректер беру;
2. болжам алу;
3. қатені есептеу;
4. параметрлерді жаңарту;
5. көп рет қайталау.

Мыңдаған, миллиондаған немесе миллиардтаған осындай қадамнан кейін модель деректердегі заңдылықтарды жақсырақ жалпылай бастайды.

<div class="stage" id="stageTrainingLoop" tabindex="0">
  <div class="stage-figure">
<svg id="trainLoop" viewBox="262 70 638 390" role="img" aria-label="Модель сапар мысалын алады, болжам жасайды, оны нақты жауаппен салыстырады және параметрлерін жаңартады">
  <style>
    svg {
      background: #ffffff;
      font-family: Helvetica, Arial, sans-serif;
    }
    .title {
      font-size: 21px;
      font-weight: 800;
      fill: #111111;
    }
    .scene-panel {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      stroke-opacity: 0.28;
      rx: 16;
    }
    .scene-title {
      font-size: 16px;
      font-weight: 800;
      fill: #111111;
    }
    .node-blue {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-yellow {
      fill: #ffffff;
      stroke: #C29E08;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-green {
      fill: #ffffff;
      stroke: #73B222;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-red {
      fill: #ffffff;
      stroke: #C30B0A;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-bold {
      font-size: 15px;
      font-weight: 800;
      fill: #111111;
    }
    .small {
      font-size: 12px;
      fill: #111111;
      opacity: 0.78;
    }
    .left-text {
      font-size: 15px;
      fill: #111111;
    }
    .formula {
      font-size: 24px;
      font-weight: 800;
      fill: #111111;
    }
    .formula-small {
      font-size: 18px;
      font-weight: 800;
      fill: #111111;
    }
    .center {
      text-anchor: middle;
      dominant-baseline: middle;
    }
    .arrow {
      stroke: #3576C0;
      stroke-width: 2.2;
      fill: none;
      marker-end: url(#arrowHeadBlueTL);
    }
    .arrow-red {
      stroke: #C30B0A;
      stroke-width: 2;
      fill: none;
      marker-end: url(#arrowHeadRedTL);
    }
    .table-box {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      rx: 8;
    }
    .table-line {
      stroke: #3576C0;
      stroke-width: 1.1;
      stroke-opacity: 0.35;
    }
    .table-head {
      font-size: 13px;
      font-weight: 800;
      fill: #3576C0;
      text-anchor: middle;
      dominant-baseline: middle;
    }
    .table-cell {
      font-size: 13px;
      fill: #111111;
      text-anchor: middle;
      dominant-baseline: middle;
    }
  </style>
  <defs>
    <marker id="arrowHeadBlueTL" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#3576C0" />
    </marker>
    <marker id="arrowHeadRedTL" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#C30B0A" />
    </marker>
  </defs>
  <rect x="292" y="90" width="584" height="350" class="scene-panel" />
  <g id="sceneContent">
    <g data-key="step1" data-only="1">
      <text x="328" y="130" class="scene-title">Оқыту деректері</text>
      <rect x="340" y="165" width="490" height="190" class="table-box" />
      <line x1="340" y1="205" x2="830" y2="205" class="table-line" />
      <line x1="340" y1="245" x2="830" y2="245" class="table-line" />
      <line x1="340" y1="285" x2="830" y2="285" class="table-line" />
      <line x1="340" y1="325" x2="830" y2="325" class="table-line" />
      <line x1="420" y1="165" x2="420" y2="355" class="table-line" />
      <line x1="500" y1="165" x2="500" y2="355" class="table-line" />
      <line x1="600" y1="165" x2="600" y2="355" class="table-line" />
      <line x1="710" y1="165" x2="710" y2="355" class="table-line" />
      <text x="380" y="185" class="table-head">S</text>
      <text x="460" y="185" class="table-head">v</text>
      <text x="550" y="185" class="table-head">кептеліс</text>
      <text x="655" y="185" class="table-head">ауа райы</text>
      <text x="770" y="185" class="table-head">нақты t</text>
      <text x="380" y="225" class="table-cell">10</text>
      <text x="460" y="225" class="table-cell">1</text>
      <text x="550" y="225" class="table-cell">жоқ</text>
      <text x="655" y="225" class="table-cell">ашық</text>
      <text x="770" y="225" class="table-cell">10</text>
      <text x="380" y="265" class="table-cell">10</text>
      <text x="460" y="265" class="table-cell">1</text>
      <text x="550" y="265" class="table-cell">иә</text>
      <text x="655" y="265" class="table-cell">ашық</text>
      <text x="770" y="265" class="table-cell">12</text>
      <text x="380" y="305" class="table-cell">10</text>
      <text x="460" y="305" class="table-cell">1</text>
      <text x="550" y="305" class="table-cell">иә</text>
      <text x="655" y="305" class="table-cell">жаңбыр</text>
      <text x="770" y="305" class="table-cell">14</text>
      <text x="380" y="345" class="table-cell">8</text>
      <text x="460" y="345" class="table-cell">1</text>
      <text x="550" y="345" class="table-cell">жоқ</text>
      <text x="655" y="345" class="table-cell">жаңбыр</text>
      <text x="770" y="345" class="table-cell">9</text>
      <text x="584" y="405" class="left-text center">Әр жолда бір мысал: сапар шарттары және дұрыс жауап.</text>
    </g>
    <g data-key="step2" data-only="1">
      <text x="328" y="130" class="scene-title">Кестеден бір мысал аламыз</text>
      <rect x="330" y="185" width="170" height="90" class="node-blue" />
      <text x="415" y="213" class="node-bold center">Мысал</text>
      <text x="415" y="238" class="small center">S=10, v=1</text>
      <text x="415" y="258" class="small center">кептеліс + жаңбыр</text>
      <path d="M512 230 L565 230" class="arrow" />
      <rect x="578" y="180" width="150" height="100" class="node-yellow" />
      <text x="653" y="210" class="node-bold center">Модель</text>
      <text x="653" y="238" class="small center">байланысты</text>
      <text x="653" y="258" class="small center">әлі білмейді</text>
      <path d="M740 230 L790 230" class="arrow" />
      <rect x="802" y="185" width="50" height="90" class="node-green" />
      <text x="827" y="213" class="node-bold center">t</text>
      <text x="827" y="240" class="small center">?</text>
      <text x="584" y="360" class="formula-small center">Алғашқы болжам дәл болмауы мүмкін</text>
      <text x="584" y="400" class="left-text center">Мысалы, модель t ≈ 11 дейді, ал дұрыс жауап 14.</text>
    </g>
    <g data-key="step3" data-only="1">
      <text x="328" y="130" class="scene-title">Модель жауап беріп көреді</text>
      <rect x="330" y="205" width="145" height="76" class="node-blue" />
      <text x="402.5" y="233" class="node-bold center">Факторлар</text>
      <text x="402.5" y="258" class="small center">S, v, кептеліс, жаңбыр</text>
      <path d="M488 243 L545 243" class="arrow" />
      <rect x="558" y="198" width="140" height="90" class="node-yellow" />
      <text x="628" y="230" class="node-bold center">Модель</text>
      <text x="628" y="258" class="small center">болжам жасайды</text>
      <path d="M710 243 L760 243" class="arrow" />
      <rect x="772" y="205" width="80" height="76" class="node-green" />
      <text x="812" y="233" class="node-bold center">Болжам</text>
      <text x="812" y="260" class="formula-small center">11</text>
      <text x="584" y="358" class="formula-small center">Модельдің болжамы: 11</text>
      <text x="584" y="398" class="left-text center">Бірақ оқыту деректерінде бұл жолдың дұрыс жауабы: 14.</text>
    </g>
    <g data-key="step4" data-only="1">
      <text x="328" y="130" class="scene-title">Болжам мен дұрыс жауапты салыстыру</text>
      <rect x="350" y="195" width="170" height="90" class="node-green" />
      <text x="435" y="225" class="node-bold center">Болжам</text>
      <text x="435" y="255" class="formula-small center">11</text>
      <rect x="635" y="195" width="185" height="90" class="node-blue" />
      <text x="727.5" y="220" class="node-bold center">Дұрыс</text>
      <text x="727.5" y="242" class="node-bold center">жауап</text>
      <text x="727.5" y="267" class="formula-small center">14</text>
      <path d="M535 240 L620 240" class="arrow-red" />
      <text x="584" y="345" class="formula-small center">Қате: болжам нақты жауаптан төмен</text>
      <text x="584" y="390" class="left-text center">Модель бағытты түсінеді: мұндай жағдайда уақытты арттыру керек.</text>
    </g>
    <g data-key="step5" data-only="1">
      <text x="328" y="130" class="scene-title">Қатеден кейін модель ережесін жаңартады</text>
      <rect x="330" y="200" width="145" height="86" class="node-red" />
      <text x="402.5" y="228" class="node-bold center">Қате</text>
      <text x="402.5" y="255" class="small center">болжам аз</text>
      <path d="M488 243 L545 243" class="arrow-red" />
      <rect x="558" y="190" width="150" height="106" class="node-yellow" />
      <text x="633" y="220" class="node-bold center">Модель</text>
      <text x="633" y="248" class="small center">ережесін</text>
      <text x="633" y="270" class="small center">сәл өзгертеді</text>
      <path d="M720 243 L775 243" class="arrow" />
      <rect x="788" y="200" width="64" height="86" class="node-green" />
      <text x="820" y="228" class="node-bold center" style="font-size:83%">Дәлірек</text>
      <text x="820" y="255" class="small center">болжам</text>
      <text x="584" y="365" class="formula-small center">Бұрын: t ≈ 11 → қазір: t ≈ 12</text>
      <text x="584" y="405" class="left-text center">Бұл әлі мінсіз емес, бірақ қате азайды.</text>
    </g>
    <g data-key="step6" data-only="1">
      <text x="328" y="130" class="scene-title">Оқыту: бір циклді қайталау</text>
      <rect x="330" y="200" width="120" height="70" class="node-blue" />
      <text x="390" y="226" class="node-bold center">Мысал</text>
      <text x="390" y="250" class="small center">деректерден</text>
      <path d="M462 235 L510 235" class="arrow" />
      <rect x="522" y="200" width="120" height="70" class="node-yellow" />
      <text x="582" y="226" class="node-bold center">Болжам</text>
      <text x="582" y="250" class="small center">модельден</text>
      <path d="M654 235 L702 235" class="arrow" />
      <rect x="714" y="200" width="120" height="70" class="node-red" />
      <text x="774" y="226" class="node-bold center">Қате</text>
      <text x="774" y="250" class="small center">салыстыру</text>
      <path d="M774 285 C750 330, 410 330, 390 285" class="arrow" />
      <text x="584" y="370" class="formula-small center">Мысал → болжам → қате → түзету</text>
      <text x="584" y="410" class="left-text center">Жақсы мысал көп болса, модель заңдылықты жақсырақ табады.</text>
    </g>
    <g data-key="step7" data-only="1">
      <text x="328" y="130" class="scene-title">Модель шамамен нені түсінді?</text>
      <rect x="330" y="190" width="140" height="72" class="node-blue" />
      <text x="400" y="218" class="node-bold center">S және v</text>
      <text x="400" y="242" class="small center">негізгі уақыт</text>
      <rect x="510" y="190" width="140" height="72" class="node-red" />
      <text x="580" y="218" class="node-bold center">Кептеліс</text>
      <text x="580" y="242" class="small center">t-ны арттырады</text>
      <rect x="690" y="190" width="140" height="72" class="node-red" />
      <text x="760" y="218" class="node-bold center">Жаңбыр</text>
      <text x="760" y="242" class="small center">да әсер етеді</text>
      <text x="584" y="330" class="formula-small center">Модель бір формуланы емес, тәуелділікті үйренді</text>
      <text x="584" y="375" class="left-text center">Ол шамамен біледі: кептеліс пен жаңбырда уақыт әдетте көбірек.</text>
      <text x="584" y="405" class="left-text center">Бұл білім қолмен жазылған if-else-тен емес, деректерден шықты.</text>
    </g>
    <g data-key="step8" data-only="1">
      <text x="328" y="130" class="scene-title">Оқытылған модельді қолданамыз</text>
      <rect x="320" y="205" width="155" height="82" class="node-blue" />
      <text x="397.5" y="232" class="node-bold center">Жаңа сапар</text>
      <text x="397.5" y="257" class="small center">S, v, факторлар</text>
      <path d="M488 246 L545 246" class="arrow" />
      <rect x="558" y="198" width="145" height="96" class="node-yellow" />
      <text x="630.5" y="228" class="node-bold center">Оқытылған</text>
      <text x="630.5" y="253" class="node-bold center">модель</text>
      <path d="M716 246 L775 246" class="arrow" />
      <rect x="788" y="205" width="64" height="82" class="node-green" />
      <text x="820" y="232" class="node-bold center">t</text>
      <text x="820" y="257" class="small center">болжам</text>
      <text x="584" y="360" class="formula-small center">Жаңа деректер + оқытылған модель → болжам</text>
      <text x="584" y="405" class="left-text center">Осылайша ML қолмен жазылатын көп ережені алмастырады.</text>
    </g>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Модельдің мысалдары бар</h4>
      <p>Модель дұрыс жауабы белгілі сапарлардан үйренеді: факторлары (S, v, кептеліс, ауа райы) және нақты уақыты t бар көп жол. Әр жол «кіріс → дұрыс жауап» мысалы болады.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · алғашқы жорамал</div>
      <h4>Басында модель ережені білмейді</h4>
      <p>Деректердің бір жолын аламыз: S = 10, v = 1, кептеліс пен жаңбыр, дұрыс жауап t = 14. Модель әлі оқытылмаған, сондықтан дөрекі жорамалдан бастайды.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · болжам</div>
      <h4>Модель болжам жасайды</h4>
      <p>Ол таңдалған жолдың жауабын болжап көреді: t ≈ 11 шығады. Бірақ оқыту деректерінде бұл жолдың дұрыс жауабы 14-ке тең.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · қате</div>
      <h4>Модель қатені көреді</h4>
      <p>Ол болжамды (11) дұрыс жауаппен (14) салыстырып, болжамның нақты мәннен төмен екенін көреді. Модель бағытты түсінеді: мұндай жағдайда уақытты арттыру керек.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · жаңарту</div>
      <h4>Модель сәл түзетіледі</h4>
      <p>Ол келесі жолы азырақ қателесетіндей етіп ережесін өзгертеді: болжам 11-ден 12-ге жылжиды. Бұл әлі мінсіз емес, бірақ қате азайды.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · қайталау</div>
      <h4>Бұл көп рет қайталанады</h4>
      <p>Модель көптеген мысалдан өтеді: мысал → болжам → қате → түзету. Жақсы мысал неғұрлым көп болса, модель заңдылықты соғұрлым жақсы табады.</p>
    </div>
    <div class="step-panel" data-on="step7" data-focus="step7">
      <div class="step-kicker">7-қадам · оқытылған модель</div>
      <h4>Оқытудан кейін модель байланысты түсінеді</h4>
      <p>Мінсіз болмаса да, жаңа жағдайларға пайдалы: модель бір формуланы емес, тәуелділікті үйренді. Кептеліс пен жаңбыр болғанда уақыт әдетте көбірек. Бұл білім қолмен жазылған if-else-тен емес, деректерден шықты.</p>
    </div>
    <div class="step-panel" data-on="step8" data-focus="step8">
      <div class="step-kicker">8-қадам · қолдану</div>
      <h4>Енді болжам жасауға болады</h4>
      <p>Жаңа сапардың дұрыс жауабы алдын ала белгісіз. Оқытылған модель жаңа факторларды алып, уақыт болжамын шығарады: жаңа деректер + оқытылған модель → болжам. Осылайша ML қолмен жазылатын көп ережені алмастырады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

Ең қарапайым мысал: сызықтық регрессия. Графикте нүктелер бар, ал модель солардың арасынан түзу жүргізуге тырысады. Түзу екі параметрмен беріледі: көлбеулік және ығысу.

$$\hat y = w \cdot x + b$$

Басында түзу кездейсоқ дерлік орналасады, сондықтан қате үлкен. Кейін модель `w` мен `b`-ны өзгертеді, түзу біртіндеп бұрылып, нүктелерге жақындайды. Бұл оқытудың ең қарапайым түрі.

<div class="ai-live" id="aiLinreg">
  <div class="stage-figure">
<svg id="aiLinregSvg" viewBox="0 0 900 400" role="img" aria-label="Жиырма нүкте және y = w x + b түзуі: w мен b тұтқалары түзуді жылжытады, қызыл кесінділер қателерді көрсетеді, градиенттік түсу w мен b-ны өзі таңдайды">
  <defs>
    <clipPath id="aiLrClip"><rect x="60" y="24" width="500" height="326" /></clipPath>
  </defs>
  <g data-lr="axes"></g>
  <g data-lr="plot" clip-path="url(#aiLrClip)"></g>
  <g data-lr="side"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-slider"><label for="aiLrW">w тұтқасы (көлбеулік) <output id="aiLrWOut">−0.40</output></label>
      <input id="aiLrW" type="range" min="-1.5" max="2.5" step="0.01" value="-0.4"></div>
    <div class="ai-slider"><label for="aiLrB">b тұтқасы (ығысу) <output id="aiLrBOut">7.00</output></label>
      <input id="aiLrB" type="range" min="-3" max="9" step="0.01" value="7"></div>
    <div class="ai-live-btns">
      <button type="button" data-lr-act="step">Түсудің 1 қадамы</button>
      <button type="button" data-lr-act="run">Оқыту: 1500 қадам</button>
      <button type="button" data-lr-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Оқыту · екі параметрді таңдау</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('aiLinreg');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var X = [0.758, 1.134, 1.657, 1.668, 1.742, 1.831, 2.978, 3.821, 4.994, 5.103,
           5.106, 5.442, 5.907, 6.098, 6.473, 6.532, 7.594, 7.851, 8.849, 9.033];
  var Y = [1.501, 1.348, 3.103, 2.362, 1.546, 2.396, 3.552, 3.719, 4.453, 5.611,
           6.222, 5.689, 5.713, 6.648, 7.172, 6.521, 7.964, 8.509, 8.436, 8.164];
  var W0 = -0.4, B0 = 7, LR = 0.02, STEPS = 1500, W_BEST = 0.907, B_BEST = 0.740;
  var P = { l: 60, r: 560, t: 24, b: 350, x0: 0, x1: 10, y0: -1, y1: 11 };
  function sx(v) { return P.l + (v - P.x0) / (P.x1 - P.x0) * (P.r - P.l); }
  function sy(v) { return P.b - (v - P.y0) / (P.y1 - P.y0) * (P.b - P.t); }
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function f2(v) { return (v < 0 ? '−' : '') + Math.abs(v).toFixed(2); }
  function mse(w, b) {
    var s = 0;
    for (var i = 0; i < X.length; i++) { var r = w * X[i] + b - Y[i]; s += r * r; }
    return s / X.length;
  }
  function gradStep(w, b) {
    var gw = 0, gb = 0;
    for (var i = 0; i < X.length; i++) { var r = w * X[i] + b - Y[i]; gw += r * X[i]; gb += r; }
    return [w - LR * 2 * gw / X.length, b - LR * 2 * gb / X.length];
  }

  // оси и сетка
  var axes = svg.querySelector('[data-lr="axes"]');
  for (var gx = 0; gx <= 10; gx += 2) {
    el('line', { x1: sx(gx), y1: P.t, x2: sx(gx), y2: P.b, stroke: '#ECECEC' }, axes);
    el('text', { x: sx(gx), y: P.b + 18, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, axes, gx);
  }
  for (var gy = 0; gy <= 10; gy += 2) {
    el('line', { x1: P.l, y1: sy(gy), x2: P.r, y2: sy(gy), stroke: '#ECECEC' }, axes);
    el('text', { x: P.l - 8, y: sy(gy) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, gy);
  }
  el('line', { x1: P.l, y1: sy(0), x2: P.r, y2: sy(0), stroke: '#8E8A82', 'stroke-width': 1.2 }, axes);
  el('line', { x1: sx(0), y1: P.t, x2: sx(0), y2: P.b, stroke: '#8E8A82', 'stroke-width': 1.2 }, axes);
  el('text', { x: P.r, y: P.b + 40, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, 'x');
  el('text', { x: P.l + 6, y: P.t + 12, 'font-size': 13, fill: '#5E5850', 'font-family': F }, axes, 'y');

  var plot = svg.querySelector('[data-lr="plot"]');
  var best = el('line', { stroke: '#8E8A82', 'stroke-width': 1.6, 'stroke-dasharray': '6 5', visibility: 'hidden' }, plot);
  best.setAttribute('x1', sx(P.x0)); best.setAttribute('y1', sy(W_BEST * P.x0 + B_BEST));
  best.setAttribute('x2', sx(P.x1)); best.setAttribute('y2', sy(W_BEST * P.x1 + B_BEST));
  var resid = X.map(function () { return el('line', { stroke: '#C30B0A', 'stroke-width': 1.8, opacity: 0.85 }, plot); });
  var line = el('line', { stroke: '#73B222', 'stroke-width': 3.2 }, plot);
  X.forEach(function (x, i) {
    el('circle', { cx: sx(x), cy: sy(Y[i]), r: 5.5, fill: '#3576C0', stroke: '#ffffff', 'stroke-width': 1.3 }, plot);
  });

  // правая колонка: формула, ошибка, кривая обучения
  var side = svg.querySelector('[data-lr="side"]');
  var formula = el('text', { x: 600, y: 52, 'font-size': 21, 'font-weight': 800, fill: '#111111', 'font-family': F }, side, '');
  el('text', { x: 600, y: 90, 'font-size': 13, fill: '#5E5850', 'font-family': F }, side, 'қатенің орташа квадраты (MSE)');
  var mseText = el('text', { x: 600, y: 130, 'font-size': 38, 'font-weight': 800, fill: '#C30B0A', 'font-family': F }, side, '');
  var stepText = el('text', { x: 600, y: 160, 'font-size': 14, fill: '#5E5850', 'font-family': F }, side, '');
  var C = { l: 610, r: 860, t: 200, b: 330 };
  el('rect', { x: C.l, y: C.t, width: C.r - C.l, height: C.b - C.t, fill: '#FAFAF7', stroke: '#E0DDD3', rx: 6 }, side);
  el('text', { x: C.l, y: C.t - 10, 'font-size': 13, fill: '#5E5850', 'font-family': F }, side, 'түсу қадамдары бойынша MSE');
  el('text', { x: C.l, y: C.b + 18, 'font-size': 12, fill: '#5E5850', 'font-family': F }, side, '0');
  el('text', { x: C.r, y: C.b + 18, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, side, '1500');
  var curve = el('path', { fill: 'none', stroke: '#C30B0A', 'stroke-width': 2.2 }, side);
  var bestNote = el('text', { x: 600, y: 376, 'font-size': 13, fill: '#5E5850', 'font-family': F, visibility: 'hidden' }, side,
                    'үзік сызық: дәл ЕКӘ, w = 0.91, b = 0.74');

  var wIn = document.getElementById('aiLrW');
  var bIn = document.getElementById('aiLrB');
  var runBtn = root.querySelector('[data-lr-act="run"]');
  var stepBtn = root.querySelector('[data-lr-act="step"]');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');

  var w = W0, b = B0, step = 0, hist = [], timer = null, manual = false;
  var M0 = mse(W0, B0);

  function drawCurve() {
    if (!hist.length) { curve.setAttribute('d', ''); return; }
    var top = Math.log(Math.max(hist[0], 0.3)), bot = Math.log(0.2);
    var d = hist.map(function (m, i) {
      var cx = C.l + i / STEPS * (C.r - C.l);
      var cy = C.t + (top - Math.log(Math.max(m, 0.2))) / (top - bot) * (C.b - C.t);
      return (i ? 'L' : 'M') + cx.toFixed(1) + ' ' + Math.max(C.t, cy).toFixed(1);
    });
    curve.setAttribute('d', d.join(' '));
  }

  function note() {
    var m = mse(w, b);
    if (manual) {
      return ['Тұтқаларды өзіңіз бұрап тұрсыз',
        'Тұтқалардың әр орны өз түзуі мен өз қатесін береді: қазір MSE = ' + m.toFixed(2) +
        '. Оны қолмен 0.30-дан төмен түсіріп көріңіз, содан кейін «Оқыту» түймесін басыңыз: түсу сіздің түзуіңізден жалғасады.'];
    }
    if (step === 0) {
      return ['Басында түзу кездейсоқ дерлік тұр',
        'w = −0.4, b = 7: түзу төмен қарай түседі, ал нүктелер жоғары өседі. Қызыл кесінділер әр нүктедегі қатені көрсетеді, ' +
        'олардың орташа квадраты ' + M0.toFixed(1) + '.'];
    }
    if (step < STEPS) {
      return ['Түсу қадамы екі тұтқаны да жылжытады',
        'Әр қадамда w мен b қатенің орташа квадраты азаятын жаққа сәл жылжиды. ' + step +
        ' қадамнан кейін w = ' + f2(w) + ', b = ' + f2(b) + ', MSE = ' + m.toFixed(2) + '.'];
    }
    return ['Түзу табылды',
      '1500 қадамнан кейін w = ' + f2(w) + ', b = ' + f2(b) + ', MSE = ' + m.toFixed(2) +
      '. Ең кіші квадраттар әдісінің (ЕКӘ) дәл формуласы да осы түзуді береді (үзік сызық). Нейрондық желі де дәл осылай оқытылады, тек оның тұтқалары миллиондап, миллиардтап саналады.'];
  }

  function render() {
    line.setAttribute('x1', sx(P.x0)); line.setAttribute('y1', sy(w * P.x0 + b));
    line.setAttribute('x2', sx(P.x1)); line.setAttribute('y2', sy(w * P.x1 + b));
    X.forEach(function (x, i) {
      resid[i].setAttribute('x1', sx(x)); resid[i].setAttribute('x2', sx(x));
      resid[i].setAttribute('y1', sy(Y[i])); resid[i].setAttribute('y2', sy(w * x + b));
    });
    var m = mse(w, b);
    formula.textContent = 'ŷ = ' + f2(w) + '·x ' + (b < 0 ? '− ' : '+ ') + Math.abs(b).toFixed(2);
    mseText.textContent = m.toFixed(2);
    mseText.setAttribute('fill', m < 0.3 ? '#4E8A12' : '#C30B0A');
    stepText.textContent = manual ? 'тұтқалар қолмен қойылған' : 'түсу қадамдары: ' + step;
    var done = step >= STEPS;
    best.setAttribute('visibility', done ? 'visible' : 'hidden');
    bestNote.setAttribute('visibility', done ? 'visible' : 'hidden');
    wIn.value = w; bIn.value = b;
    document.getElementById('aiLrWOut').textContent = f2(w);
    document.getElementById('aiLrBOut').textContent = f2(b);
    runBtn.disabled = done; stepBtn.disabled = done;
    drawCurve();
    var n = note();
    titleEl.textContent = n[0];
    textEl.textContent = n[1];
  }

  function stop() { if (timer) { cancelAnimationFrame(timer); timer = null; } }
  function doStep() {
    if (manual) { manual = false; step = 0; hist = [mse(w, b)]; }
    if (!hist.length) hist.push(mse(w, b));
    var nb = gradStep(w, b); w = nb[0]; b = nb[1]; step += 1;
    hist.push(mse(w, b));
  }
  function run() {
    stop();
    function frame() {
      var k = Math.max(1, Math.floor(step / 25));
      for (var i = 0; i < k && step < STEPS; i++) doStep();
      render();
      if (step < STEPS) timer = requestAnimationFrame(frame); else timer = null;
    }
    timer = requestAnimationFrame(frame);
  }

  stepBtn.addEventListener('click', function () { stop(); if (step < STEPS) doStep(); render(); });
  runBtn.addEventListener('click', run);
  root.querySelector('[data-lr-act="reset"]').addEventListener('click', function () {
    stop(); w = W0; b = B0; step = 0; hist = []; manual = false; render();
  });
  [wIn, bIn].forEach(function (inp) {
    inp.addEventListener('input', function () {
      stop(); w = +wIn.value; b = +bIn.value; manual = true; step = 0; hist = []; render();
    });
  });
  render();
})();
</script>

<div class="stage" id="stageWhyMlNeeded" tabindex="0">
  <div class="stage-figure">
<svg id="whyMl" viewBox="262 70 638 390" role="img" aria-label="Көптеген фактор мен көбейе беретін if-else ережелерінен тарихи деректерге және солардан үйренетін модельге дейін">
  <style>
    svg {
      background: #ffffff;
      font-family: Helvetica, Arial, sans-serif;
    }
    .title {
      font-size: 21px;
      font-weight: 800;
      fill: #111111;
    }
    .scene-panel {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      stroke-opacity: 0.28;
      rx: 16;
    }
    .scene-title {
      font-size: 16px;
      font-weight: 800;
      fill: #111111;
    }
    .node-blue {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-yellow {
      fill: #ffffff;
      stroke: #C29E08;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-green {
      fill: #ffffff;
      stroke: #73B222;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-red {
      fill: #ffffff;
      stroke: #C30B0A;
      stroke-width: 1.6;
      rx: 10;
    }
    .node-bold {
      font-size: 15px;
      font-weight: 800;
      fill: #111111;
    }
    .small {
      font-size: 12px;
      fill: #111111;
      opacity: 0.78;
    }
    .left-text {
      font-size: 15px;
      fill: #111111;
    }
    .formula-small {
      font-size: 18px;
      font-weight: 800;
      fill: #111111;
    }
    .center {
      text-anchor: middle;
      dominant-baseline: middle;
    }
    .arrow {
      stroke: #3576C0;
      stroke-width: 2.2;
      fill: none;
      marker-end: url(#arrowHeadBlueWM);
    }
    .arrow-red {
      stroke: #C30B0A;
      stroke-width: 2;
      fill: none;
      marker-end: url(#arrowHeadRedWM);
    }
    .table-box {
      fill: #ffffff;
      stroke: #3576C0;
      stroke-width: 1.3;
      rx: 8;
    }
    .table-line {
      stroke: #3576C0;
      stroke-width: 1.1;
      stroke-opacity: 0.35;
    }
    .table-head {
      font-size: 13px;
      font-weight: 800;
      fill: #3576C0;
      text-anchor: middle;
      dominant-baseline: middle;
    }
    .table-cell {
      font-size: 13px;
      fill: #111111;
      text-anchor: middle;
      dominant-baseline: middle;
    }
  </style>
  <defs>
    <marker id="arrowHeadBlueWM" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#3576C0" />
    </marker>
    <marker id="arrowHeadRedWM" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#C30B0A" />
    </marker>
  </defs>
  <rect x="292" y="90" width="584" height="350" class="scene-panel" />
  <g id="sceneContent">
    <g data-key="step1" data-only="1">
      <text x="328" y="130" class="scene-title">Шын өмірде t = S / v формуласы жеткіліксіз</text>
      <rect x="340" y="190" width="110" height="54" class="node-blue" />
      <text x="395" y="217" class="node-bold center">S, v</text>
      <rect x="480" y="190" width="110" height="54" class="node-red" />
      <text x="535" y="217" class="node-bold center">Кептеліс</text>
      <rect x="620" y="190" width="110" height="54" class="node-red" />
      <text x="675" y="217" class="node-bold center">Ауа райы</text>
      <rect x="760" y="190" width="90" height="54" class="node-red" />
      <text x="805" y="217" class="node-bold center">Жол</text>
      <text x="584" y="310" class="formula-small center">t = f(S, v, кептеліс, ауа райы, жол, ...)</text>
      <text x="584" y="360" class="left-text center">Фактор көбейген сайын барлық жағдайды қолмен сипаттау қиындайды.</text>
    </g>
    <g data-key="step2" data-only="1">
      <text x="328" y="130" class="scene-title">Explicit programming арқылы шешіп көрейік</text>
      <rect x="350" y="175" width="460" height="170" class="node-blue" />
      <text x="380" y="215" class="small">егер кептеліс қатты болса → 40 минут қосу</text>
      <text x="380" y="245" class="small">егер жаңбыр жауса → 15 минут қосу</text>
      <text x="380" y="275" class="small">егер жол нашар болса → 20 минут қосу</text>
      <text x="380" y="305" class="small">егер қарбалас уақыт пен жаңбыр болса → тағы қосу ...</text>
      <text x="584" y="390" class="formula-small center">Ережелер көбейе береді</text>
    </g>
    <g data-key="step3" data-only="1">
      <text x="328" y="130" class="scene-title">Мәселе факторлардың санында ғана емес</text>
      <rect x="330" y="185" width="130" height="58" class="node-red" />
      <text x="395" y="214" class="node-bold center">Жаңбыр</text>
      <rect x="515" y="185" width="130" height="58" class="node-red" />
      <text x="580" y="214" class="node-bold center">Қарбалас</text>
      <rect x="700" y="185" width="130" height="58" class="node-red" />
      <text x="765" y="214" class="node-bold center">Жөндеу</text>
      <path d="M462 214 L503 214" class="arrow-red" />
      <path d="M647 214 L688 214" class="arrow-red" />
      <text x="584" y="310" class="left-text center">Факторлар жеке-жеке емес, бірге әсер етеді.</text>
      <text x="584" y="345" class="left-text center">Мысалы, жаңбыр + қарбалас уақыт сапарды әр фактордың</text>
      <text x="584" y="380" class="left-text center">жеке әсерінен де көбірек ұзартуы мүмкін.</text>
    </g>
    <g data-key="step4" data-only="1">
      <text x="328" y="130" class="scene-title">Нақты мысалдарды жинаймыз</text>
      <rect x="340" y="165" width="480" height="190" class="table-box" />
      <line x1="340" y1="205" x2="820" y2="205" class="table-line" />
      <line x1="340" y1="245" x2="820" y2="245" class="table-line" />
      <line x1="340" y1="285" x2="820" y2="285" class="table-line" />
      <line x1="340" y1="325" x2="820" y2="325" class="table-line" />
      <line x1="430" y1="165" x2="430" y2="355" class="table-line" />
      <line x1="520" y1="165" x2="520" y2="355" class="table-line" />
      <line x1="620" y1="165" x2="620" y2="355" class="table-line" />
      <line x1="720" y1="165" x2="720" y2="355" class="table-line" />
      <text x="385" y="185" class="table-head">S</text>
      <text x="475" y="185" class="table-head">v</text>
      <text x="570" y="185" class="table-head">кептеліс</text>
      <text x="670" y="185" class="table-head">ауа райы</text>
      <text x="770" y="185" class="table-head">t</text>
      <text x="385" y="225" class="table-cell">10</text>
      <text x="475" y="225" class="table-cell">1</text>
      <text x="570" y="225" class="table-cell">жоқ</text>
      <text x="670" y="225" class="table-cell">ашық</text>
      <text x="770" y="225" class="table-cell">10</text>
      <text x="385" y="265" class="table-cell">10</text>
      <text x="475" y="265" class="table-cell">1</text>
      <text x="570" y="265" class="table-cell">иә</text>
      <text x="670" y="265" class="table-cell">ашық</text>
      <text x="770" y="265" class="table-cell">12</text>
      <text x="385" y="305" class="table-cell">10</text>
      <text x="475" y="305" class="table-cell">1</text>
      <text x="570" y="305" class="table-cell">иә</text>
      <text x="670" y="305" class="table-cell">жаңбыр</text>
      <text x="770" y="305" class="table-cell">14</text>
      <text x="385" y="345" class="table-cell">8</text>
      <text x="475" y="345" class="table-cell">1</text>
      <text x="570" y="345" class="table-cell">жоқ</text>
      <text x="670" y="345" class="table-cell">жаңбыр</text>
      <text x="770" y="345" class="table-cell">9</text>
      <text x="584" y="400" class="left-text center">Енді жауап қолмен жазылған ережеден емес, нақты тәжірибеден алынады.</text>
    </g>
    <g data-key="step5" data-only="1">
      <text x="328" y="130" class="scene-title">Модель тарихи деректерден үйренеді</text>
      <rect x="330" y="210" width="150" height="76" class="node-blue" />
      <text x="405" y="238" class="node-bold center">Деректер</text>
      <text x="405" y="264" class="small center">S, v, факторлар, t</text>
      <path d="M492 248 L550 248" class="arrow" />
      <rect x="562" y="200" width="150" height="96" class="node-yellow" />
      <text x="637" y="230" class="node-bold center">Модель</text>
      <text x="637" y="258" class="small center">байланыс іздейді</text>
      <text x="637" y="278" class="small center">факторлар арасынан</text>
      <path d="M724 248 L780 248" class="arrow" />
      <rect x="792" y="210" width="60" height="76" class="node-green" />
      <text x="822" y="238" class="node-bold center">t</text>
      <text x="822" y="264" class="small center">жауап</text>
      <text x="584" y="360" class="formula-small center">ML: деректер + жауаптар → модель</text>
      <text x="584" y="400" class="left-text center">Модель тәуелділікті мысалдардан өзі табады.</text>
    </g>
    <g data-key="step6" data-only="1">
      <text x="328" y="130" class="scene-title">Модельді жаңа жағдайда қолданамыз</text>
      <rect x="320" y="210" width="160" height="76" class="node-blue" />
      <text x="400" y="238" class="node-bold center">Жаңа деректер</text>
      <text x="400" y="264" class="small center">S, v, факторлар</text>
      <path d="M492 248 L550 248" class="arrow" />
      <rect x="562" y="200" width="150" height="96" class="node-yellow" />
      <text x="637" y="230" class="node-bold center">Модель</text>
      <text x="637" y="258" class="small center">оқытылған</text>
      <path d="M724 248 L780 248" class="arrow" />
      <rect x="792" y="210" width="60" height="76" class="node-green" />
      <text x="822" y="238" class="node-bold center">t</text>
      <text x="822" y="264" class="small center">болжам</text>
      <text x="584" y="360" class="formula-small center">Жаңа деректер + модель → болжам</text>
      <text x="584" y="400" class="left-text center">Модель болашақты білмейді, оны өткен тәжірибе бойынша бағалайды.</text>
    </g>
    <g data-key="step7" data-only="1">
      <text x="328" y="130" class="scene-title">ML қолмен жазылған ережеден қашан тиімдірек?</text>
      <rect x="330" y="180" width="150" height="70" class="node-red" />
      <text x="405" y="210" class="node-bold center">Фактор</text>
      <text x="405" y="233" class="small center">көп</text>
      <rect x="505" y="180" width="150" height="70" class="node-yellow" />
      <text x="580" y="210" class="node-bold center">Тәуелділік</text>
      <text x="580" y="233" class="small center">күрделі</text>
      <rect x="680" y="180" width="150" height="70" class="node-green" />
      <text x="755" y="210" class="node-bold center">Деректер</text>
      <text x="755" y="233" class="small center">тарихы бар</text>
      <text x="584" y="320" class="formula-small center">Ережені қолмен жазу қиын, бірақ</text>
      <text x="584" y="360" class="formula-small center">көп мысал көрсетуге болса, ML керек.</text>
      <text x="584" y="410" class="left-text center">Модель өткеннен үйреніп, жаңа жағдайларға болжам жасайды.</text>
    </g>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · қосымша факторлар</div>
      <h4>Нақты есеп күрделірек</h4>
      <p>Уақыт қашықтық пен жылдамдыққа тәуелді (S = 10 км, v = 1 км/сағ), бірақ оған қоса кептеліс, ауа райы және жол бар. Фактор көбейген сайын барлық жағдайды қолмен сипаттау қиындайды.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · көп if-else</div>
      <h4>Ережелерді қолмен жазуға болады</h4>
      <p>Бірақ шарттардың саны тез өседі: егер кептеліс болса → 40 минут қосу, жаңбыр болса → 15, жол нашар болса → 20, әр жаңа тіркесім үшін осылай жалғаса береді.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · күрделі тіркесімдер</div>
      <h4>Ережелер бір-біріне қайшы келе бастайды</h4>
      <p>Мәселе факторлардың санында ғана емес: олар жеке-жеке емес, бірге әсер етеді. Жаңбыр мен қарбалас уақыт бірге келгенде сапарды әр фактордың жеке әсерінен де көбірек ұзартуы мүмкін: бір фактор екіншісін күшейтеді.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · тарихи деректер</div>
      <h4>Ереженің орнына деректер жинауға болады</h4>
      <p>Әр сапар оқыту мысалына айналады: сапардың факторлары мен нақты уақыты t белгілі. Енді жауап қолмен жазылған ережеден емес, нақты тәжірибеден алынады.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · оқыту</div>
      <h4>Модель заңдылықтарды іздейді</h4>
      <p>Ол дұрыс жауабы белгілі мысалдардан үйренеді және факторлар мен уақыт арасындағы тәуелділікті өзі табады: деректер мен жауаптардан модель шығады.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · болжау</div>
      <h4>Содан кейін модель болжам жасайды</h4>
      <p>Жаңа сапардың дұрыс жауабы алдын ала белгісіз. Модель болашақты білмейді, оны өткен тәжірибе бойынша бағалайды: жаңа деректер мен модель бірге болжам береді.</p>
    </div>
    <div class="step-panel" data-on="step7" data-focus="step7">
      <div class="step-kicker">7-қадам · қорытынды</div>
      <h4>Мұнда ML не үшін керек</h4>
      <p>Фактор көп, олардың байланысы күрделі, бірақ деректер тарихы бар кезде ML пайдалы. Ондайда барлық ережені қолмен жазғаннан гөрі модельге мысалдар көрсету оңайырақ.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

## Компьютер әлемді қалай көреді?

Компьютерде адамдағыдай көз жоқ. Ол үшін сурет сандар кестесі түрінде сақталады. Ақ-қара суретте әр пиксельді бір санмен көрсетуге болады: 0 қараны, 255 ақты білдіреді, ал аралық мәндер сұрдың әртүрлі реңктерін береді.

Түрлі түсті суретте әдетте үш канал болады: R, G және B. Яғни әр пиксель үш сан сақтайды: онда қанша қызыл, жасыл және көк түс бар екенін.

Компьютер «мысықты» бірден көрмейді. Оның кірісінде тек сандар торы бар. Компьютерлік көру модельді осы тордан мағыналы объектілерге сәйкес келетін пиксель тіркесімдерін табуға үйретеді: беттер, көліктер, әріптер, медициналық суреттер немесе мысықтар.

Мұны айқын бағдарламалау туралы бөлімдегі сол 16 × 16 мысықпен талдайық: онда бір пиксельге негізделген ереже істен шыққан еді.

<div class="stage" id="stageComputerVision" tabindex="0">
  <div class="stage-figure">
<svg id="cvPipeline" viewBox="0 0 900 400" role="img" aria-label="Сол 16-ға 16 пиксельдік мысық: пиксельдердің жарықтығы, көз маңындағы сандар, үш RGB каналы, 3-ке 3 терезе жиектер картасын салады, мысықтың бөліктері және кластардың ықтималдығы">
  <style>
    .cv-panel { fill: #ffffff; stroke: #3576C0; stroke-width: 1.3; stroke-opacity: 0.25; }
    .cv-title { font: 800 19px Helvetica, Arial, sans-serif; fill: #111111; }
    .cv-bold { font: 800 15px Helvetica, Arial, sans-serif; fill: #111111; }
    .cv-text { font: 15px Helvetica, Arial, sans-serif; fill: #111111; }
    .cv-small { font: 13px Helvetica, Arial, sans-serif; fill: #111111; opacity: 0.75; }
    .cv-big { font: 800 30px Helvetica, Arial, sans-serif; fill: #111111; }
    .cv-c { text-anchor: middle; dominant-baseline: middle; }
    .cv-frame { fill: none; stroke: #C30B0A; stroke-width: 3; }
    .cv-link { stroke: #C30B0A; stroke-width: 1.3; stroke-opacity: 0.6; }
    .cv-arrow { stroke: #3576C0; stroke-width: 2.2; fill: none; marker-end: url(#cvArrow); }
  </style>
  <defs>
    <marker id="cvArrow" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#3576C0" />
    </marker>
    <linearGradient id="cvGrayScale" x1="0" x2="1" y1="0" y2="0">
      <stop offset="0" stop-color="#000000" />
      <stop offset="1" stop-color="#ffffff" />
    </linearGradient>
  </defs>
  <rect x="30" y="16" width="840" height="368" rx="18" class="cv-panel" />

  <!-- 1. тот же кот -->
  <g data-key="s1" data-only="1">
    <g data-cv="color"></g>
    <rect x="144" y="181" width="19" height="19" class="cv-frame" />
    <text x="430" y="72" class="cv-title">Компьютер үшін сурет: сандар кестесі</text>
    <text x="430" y="116" class="cv-text">Бұл жоғарыдағы сол 16 × 16 мысық:</text>
    <text x="430" y="140" class="cv-text">онда pixel[7][4] == 137 ережесі бұзылған.</text>
    <text x="430" y="184" class="cv-text">16 жол × 16 баған = 256 пиксель.</text>
    <text x="430" y="208" class="cv-text">Қызыл жақтау: (7, 4) пикселі, жасыл көз.</text>
    <text x="430" y="252" class="cv-text">Құлақ, көз, мұртты адам көреді.</text>
    <text x="430" y="276" class="cv-text">Компьютер жадында тек сандар жатыр.</text>
  </g>

  <!-- 2. яркость -->
  <g data-key="s2" data-only="1">
    <g data-cv="gray"></g>
    <rect x="144" y="181" width="19" height="19" class="cv-frame" />
    <text x="430" y="72" class="cv-title">Ақ-қара сурет: әр пиксельге бір сан</text>
    <rect x="430" y="130" width="400" height="34" rx="4" fill="url(#cvGrayScale)" stroke="#8E8A82" />
    <text x="430" y="186" class="cv-small">0 · қара</text>
    <text x="830" y="186" class="cv-small" text-anchor="end">255 · ақ</text>
    <path d="M502 124 L502 112" stroke="#111111" />
    <text x="502" y="104" class="cv-small cv-c">46 · контур</text>
    <path d="M678 124 L678 112" stroke="#111111" />
    <text x="678" y="104" class="cv-small cv-c">158 · жүн</text>
    <path d="M645 170 L645 214" stroke="#C30B0A" stroke-width="2" />
    <text x="645" y="232" class="cv-bold cv-c" style="fill:#C30B0A">137 · көз (7, 4)</text>
    <text x="430" y="290" class="cv-text">Пиксель түсі 0-ден 255-ке дейінгі бір санмен беріледі:</text>
    <text x="430" y="314" class="cv-text">нүкте неғұрлым ашық болса, сан соғұрлым үлкен.</text>
  </g>

  <!-- 3. числа у глаза -->
  <g data-key="s3" data-only="1">
    <g data-cv="gray2"></g>
    <rect x="87" y="143" width="114" height="95" class="cv-frame" />
    <line x1="201" y1="143" x2="470" y2="52" class="cv-link" />
    <line x1="201" y1="238" x2="470" y2="322" class="cv-link" />
    <g data-cv="zoom"></g>
    <text x="626" y="356" class="cv-text cv-c">5–9-жолдар, 1–6-бағандар. «Көз» деген сөз жоқ: тек 46, 158, 137.</text>
  </g>

  <!-- 4. RGB одного пикселя -->
  <g data-key="s4" data-only="1">
    <g data-cv="color2"></g>
    <rect x="161.5" y="312.5" width="22" height="22" class="cv-frame" style="stroke:#111111;stroke-width:3.5" />
    <text x="430" y="72" class="cv-title">Түрлі түсті пиксель үш сан сақтайды</text>
    <rect x="430" y="98" width="96" height="96" rx="6" style="fill:#C30B0A" stroke="#111111" stroke-width="3" />
    <text x="546" y="132" class="cv-bold">(14, 5) пикселі: қарғыбау</text>
    <text x="546" y="160" class="cv-text">[195, 11, 10]</text>
    <text x="430" y="238" class="cv-bold">R</text>
    <rect x="456" y="224" width="306" height="20" rx="4" fill="#C30B0A" /><text x="772" y="239" class="cv-bold">195</text>
    <text x="430" y="274" class="cv-bold">G</text>
    <rect x="456" y="260" width="17" height="20" rx="4" fill="#73B222" /><text x="483" y="275" class="cv-bold">11</text>
    <text x="430" y="310" class="cv-bold">B</text>
    <rect x="456" y="296" width="16" height="20" rx="4" fill="#3576C0" /><text x="482" y="311" class="cv-bold">10</text>
    <text x="430" y="352" class="cv-text">Қызыл көп, жасыл мен көк жоққа жақын.</text>
  </g>

  <!-- 5. три канала -->
  <g data-key="s5" data-only="1">
    <text x="450" y="56" class="cv-title cv-c">Сурет = үш кесте: R, G және B</text>
    <g data-cv="channels"></g>
    <text x="207" y="160" class="cv-big cv-c">=</text>
    <text x="388" y="160" class="cv-big cv-c">+</text>
    <text x="569" y="160" class="cv-big cv-c">+</text>
    <text x="117" y="256" class="cv-small cv-c">сурет</text>
    <text x="298" y="256" class="cv-small cv-c">R: қызыл мөлшері</text>
    <text x="479" y="256" class="cv-small cv-c">G: жасыл мөлшері</text>
    <text x="660" y="256" class="cv-small cv-c">B: көк мөлшері</text>
    <text x="450" y="306" class="cv-bold cv-c">Модельдің кірісінде 16 × 16 × 3 = 768 сан</text>
    <text x="450" y="336" class="cv-text cv-c">4000 × 3000 пиксельдік фотода мұндай сан 4000 × 3000 × 3 = 36 млн.</text>
  </g>

  <!-- 6. окно бежит по коту -->
  <g data-key="s6" data-only="1">
    <text x="196" y="44" class="cv-small cv-c">жарықтық</text>
    <text x="616" y="44" class="cv-small cv-c">жиектер картасы</text>
    <g data-cv="scanGray"></g>
    <g data-cv="scanEdge"></g>
    <path d="M350 192 L462 192" class="cv-arrow" />
    <text x="406" y="178" class="cv-small cv-c">3 × 3 терезе</text>
    <text x="196" y="354" class="cv-text cv-c" data-cv="readout"></text>
    <text x="616" y="354" class="cv-small cv-c">күңгірт ұяшық: жарықтық күрт өзгереді</text>
  </g>

  <!-- 7. части -->
  <g data-key="s7" data-only="1">
    <g data-cv="edgeParts"></g>
    <rect x="77" y="73" width="85" height="68" fill="none" stroke="#3576C0" stroke-width="3" />
    <rect x="94" y="158" width="85" height="68" fill="none" stroke="#73B222" stroke-width="3" />
    <rect x="60" y="209" width="102" height="68" fill="none" stroke="#C29E08" stroke-width="3" stroke-dasharray="7 4" />
    <text x="400" y="72" class="cv-title">Жиектерден бөліктер құралады</text>
    <rect x="400" y="102" width="16" height="16" fill="none" stroke="#3576C0" stroke-width="3" />
    <text x="428" y="115" class="cv-text"><tspan font-weight="800">құлақ</tspan>: екі көлбеу жиек бұрышта түйіседі</text>
    <rect x="400" y="140" width="16" height="16" fill="none" stroke="#73B222" stroke-width="3" />
    <text x="428" y="153" class="cv-text"><tspan font-weight="800">көз</tspan>: жиектермен қоршалған кішкентай дақ</text>
    <rect x="400" y="178" width="16" height="16" fill="none" stroke="#C29E08" stroke-width="3" stroke-dasharray="5 3" />
    <text x="428" y="191" class="cv-text"><tspan font-weight="800">мұрт</tspan>: тұмсық жанындағы қысқа жиектер</text>
    <text x="400" y="250" class="cv-text">Жиек, сызық, бұрыштардан пішіндер, пішіндерден</text>
    <text x="400" y="274" class="cv-text">бөліктер құралады. Бұл тіркесімдерді ешкім белгілемейді:</text>
    <text x="400" y="298" class="cv-text">терең қабаттар оларды оқыту кезінде өзі табады.</text>
  </g>

  <!-- 8. классы -->
  <g data-key="s8" data-only="1">
    <g data-cv="color3"></g>
    <path d="M276 196 L330 196" class="cv-arrow" />
    <text x="360" y="72" class="cv-title">Соңғы қабат кластардың ықтималдығын береді</text>
    <text x="440" y="130" class="cv-bold" text-anchor="end">мысық</text>
    <rect x="452" y="114" width="335" height="24" rx="5" fill="#73B222" /><text x="797" y="131" class="cv-bold">0.93</text>
    <text x="440" y="176" class="cv-bold" text-anchor="end">ит</text>
    <rect x="452" y="160" width="14" height="24" rx="5" fill="#3576C0" /><text x="476" y="177" class="cv-bold">0.04</text>
    <text x="440" y="222" class="cv-bold" text-anchor="end">түлкі</text>
    <rect x="452" y="206" width="7" height="24" rx="5" fill="#C29E08" /><text x="469" y="223" class="cv-bold">0.02</text>
    <text x="440" y="268" class="cv-bold" text-anchor="end">басқа</text>
    <rect x="452" y="252" width="4" height="24" rx="2" fill="#8E8A82" /><text x="466" y="269" class="cv-bold">0.01</text>
    <text x="360" y="330" class="cv-text">Жауап: ықтималдығы ең үлкен класс, «мысық».</text>
  </g>

  <!-- 9. вся цепочка -->
  <g data-key="s9" data-only="1">
    <text x="450" y="60" class="cv-title cv-c">Сандардан «мысыққа» дейін</text>
    <g data-cv="chain"></g>
    <path d="M160 176 L192 176 M330 176 L362 176 M500 176 L532 176 M670 176 L702 176" class="cv-arrow" />
    <rect x="712" y="132" width="130" height="88" rx="12" style="fill:#EEF6E4" stroke="#73B222" stroke-width="1.8" />
    <text x="777" y="164" class="cv-bold cv-c">мысық</text>
    <text x="777" y="192" class="cv-big cv-c">0.93</text>
    <text x="96" y="256" class="cv-small cv-c">пиксель</text>
    <text x="266" y="256" class="cv-small cv-c">жарықтық</text>
    <text x="436" y="256" class="cv-small cv-c">жиек</text>
    <text x="606" y="256" class="cv-small cv-c">бөлік</text>
    <text x="777" y="256" class="cv-small cv-c">жауап</text>
    <text x="450" y="310" class="cv-bold cv-c">пиксельдер → жиектер → пішіндер мен бөліктер → объект</text>
    <text x="450" y="340" class="cv-text cv-c">Әр кезең алдыңғысынан сол суреттің күрделірек сипаттамасын құрады.</text>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">1-қадам · сурет</div>
      <h4>Сол мысық, енді компьютердің көзімен</h4>
      <p>Айқын бағдарламалау туралы бөлімдегі 16 × 16 мысықты алайық. Онда «егер (7, 4) пикселі 137-ге тең болса, онда мысық» деген ереже көлеңке мен жылжудан бұзылған еді. Енді модель бұл суретпен не істейтінін көрейік. Компьютер үшін мысық 256 пиксельден тұратын кесте түрінде сақталады.</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">2-қадам · жарықтық</div>
      <h4>Ақ-қара суретте пиксель бір санға тең</h4>
      <p>0 қараны, 255 ақты білдіреді, аралық мәндер сұр реңктерді береді. Мысықтың күңгірт контуры 46-ға, жирен жүні 158-ге, (7, 4) ұяшығындағы жасыл көзі 137-ге тең.</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">3-қадам · көз маңындағы сандар</div>
      <h4>Компьютер шын мәнінде мынаны алады</h4>
      <p>Сол жақ көздің маңындағы 5 × 6 бөлікті үлкейтейік. Ұяшықтарда тек сандар бар: контурда 46, жүнде 158, көзде 137. Кестеде «бұл көз» деген белгі жоқ, оны модель әлі табуы керек.</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">4-қадам · RGB</div>
      <h4>Түрлі түсті пиксель үш сан сақтайды</h4>
      <p>Түрлі түсті суреттің үш каналы бар: R, G және B. Әр пиксель өзінде қанша қызыл, жасыл және көк бар екенін сақтайды. Қарғыбаудың пикселі [195, 11, 10] мәніне тең: қызыл көп, жасыл мен көк жоққа жақын.</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">5-қадам · үш канал</div>
      <h4>Сурет үш кестеге жіктеледі</h4>
      <p>Әр канал бөлек 16 × 16 матрица түрінде сақталады. Бірге алғанда 16 × 16 × 3 = 768 сан шығады, модельдің кірісіне дәл осы сандар беріледі. 4000 × 3000 пиксельдік фотода мұндай сан 36 миллион.</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">6-қадам · жиектер</div>
      <h4>Алғашқы қабаттар жиектерді іздейді</h4>
      <p>3 × 3 терезе бүкіл суреттен өтіп, әр нүктеде сол жақ пен оң жақтың, жоғары мен төменнің жарықтығын салыстырады. Жарықтық күрт өзгеретін жерде картада күңгірт ұяшық пайда болады. Сол жақ құлақтағы (3, 2) ұяшығында жарықтық 197-ден 46-ға өзгереді, сондықтан терезе күшті жиек береді. Мұнда терезе қолмен берілген (Собель фильтрі); нақты желіде мұндай терезелердің сандары оқыту кезінде таңдалады.</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">7-қадам · пішіндер мен бөліктер</div>
      <h4>Жиектерден объектінің бөліктері құралады</h4>
      <p>Келесі қабаттар жиектерден пішіндерді, пішіндерден бөліктерді құрайды: бұрышта түйісетін екі көлбеу жиек құлақты, жиектермен қоршалған кішкентай дақ көзді, тұмсықтың екі жағындағы қысқа жиектер мұртты береді. Модельге ешкім «мынау құлақ» деп қолмен айтпайды: мұндай белгілерді ол оқыту кезінде өзі табады.</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">8-қадам · жіктеу</div>
      <h4>Объектінің бөліктері ортақ жауап береді</h4>
      <p>Соңғы қабат суретте не бейнеленгенін бағалайды: мысық 0.93, ит 0.04, түлкі 0.02, басқа 0.01. Модель ықтималдығы ең үлкен класты таңдайды.</p>
    </div>
    <div class="step-panel" data-on="s9" data-focus="s9">
      <div class="step-kicker">9-қадам · бүкіл тізбек</div>
      <h4>Сандардан «мысыққа» дейін</h4>
      <p>Пиксельдер → жиектер → пішіндер мен бөліктер → объект. Кірісте 768 сан, шығыста «мысық» ықтималдығы 0.93. Бір пиксельге қолмен жазылған ереже көлеңке мен жылжудан бұзылған еді. Модель жиектер мен бөліктердің тіркесіміне сүйенеді: көлеңкеде жарықтық әлсіздеу өзгереді, бірақ шекаралар сол күйінде қалады, ал жылжығаннан кейін де құлақ құлақ болып қалады, тек суреттің басқа жерінде тұрады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageComputerVision');
  if (!stage) return;
  var svg = stage.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var PAL = {
    '.': [172, 203, 236], d: [58, 42, 34], o: [232, 142, 44], p: [238, 150, 162], w: [246, 244, 238],
    g: [96, 172, 64], k: [90, 90, 90], r: [195, 11, 10], y: [240, 200, 40]
  };
  var CAT = [
    '................', '..d..........d..', '..dd........dd..', '..dpd......dpd..',
    '..dppddddddppd..', '.dooooooooooood.', '.dooooooooooood.', '.doogdoooodgood.',
    '.doodgoooogdood.', '.dooooooooooood.', 'kdwwwwwppwwwwwdk', 'kdwwwwdwwdwwwwdk',
    '..dwwwwddwwwwd..', '...dddddddddd...', '....rrrrrrrr....', '....rrryyrrr....'
  ];
  var N = 16;
  var RGB = CAT.map(function (row) { return row.split('').map(function (ch) { return PAL[ch]; }); });
  var GRAY = RGB.map(function (row) {
    return row.map(function (c) { return Math.round(0.299 * c[0] + 0.587 * c[1] + 0.114 * c[2]); });
  });
  // фильтр Собеля по яркости, края дополняются соседним значением (как в видео)
  function g(r, c) { return GRAY[Math.min(N - 1, Math.max(0, r))][Math.min(N - 1, Math.max(0, c))]; }
  var MAG = [], MAX = 0;
  for (var r = 0; r < N; r++) {
    MAG.push([]);
    for (var c = 0; c < N; c++) {
      var gx = -g(r - 1, c - 1) + g(r - 1, c + 1) - 2 * g(r, c - 1) + 2 * g(r, c + 1) - g(r + 1, c - 1) + g(r + 1, c + 1);
      var gy = -g(r - 1, c - 1) - 2 * g(r - 1, c) - g(r - 1, c + 1) + g(r + 1, c - 1) + 2 * g(r + 1, c) + g(r + 1, c + 1);
      var m = Math.sqrt(gx * gx + gy * gy);
      MAG[r].push(m);
      if (m > MAX) MAX = m;
    }
  }

  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function rgb(c) { return 'rgb(' + c[0] + ',' + c[1] + ',' + c[2] + ')'; }
  function gray(v) { return rgb([v, v, v]); }
  function edge(m) { var v = Math.round(255 - 225 * m / MAX); return gray(v); }
  function slot(name) { return svg.querySelector('[data-cv="' + name + '"]'); }
  function grid(parent, x, y, cell, fill, line) {
    var cells = [];
    for (var r = 0; r < N; r++) {
      cells.push([]);
      for (var c = 0; c < N; c++) {
        cells[r].push(el('rect', { x: x + c * cell, y: y + r * cell, width: cell, height: cell, fill: fill(r, c),
                                   stroke: '#ffffff', 'stroke-width': line === undefined ? 0.6 : line }, parent));
      }
    }
    return cells;
  }
  var colorAt = function (r, c) { return rgb(RGB[r][c]); };
  var grayAt = function (r, c) { return gray(GRAY[r][c]); };
  var edgeAt = function (r, c) { return edge(MAG[r][c]); };

  // большие коты: левый верхний угол (68, 48), клетка 19
  grid(slot('color'), 68, 48, 19, colorAt);
  grid(slot('gray'), 68, 48, 19, grayAt);
  grid(slot('gray2'), 68, 48, 19, grayAt);
  grid(slot('color2'), 68, 48, 19, colorAt);

  // увеличенный кусок у глаза: строки 5–9, столбцы 1–6
  var zoom = slot('zoom'), Z = 52;
  for (var zr = 5; zr <= 9; zr++) {
    for (var zc = 1; zc <= 6; zc++) {
      var v = GRAY[zr][zc], zx = 470 + (zc - 1) * Z, zy = 52 + (zr - 5) * Z;
      var eye = zr === 7 && zc === 4;
      el('rect', { x: zx, y: zy, width: Z, height: Z, fill: gray(v), stroke: eye ? '#C30B0A' : '#ffffff', 'stroke-width': eye ? 3 : 1 }, zoom);
      el('text', { x: zx + Z / 2, y: zy + Z / 2 + 6, 'text-anchor': 'middle', 'font-size': 17, 'font-weight': 800,
                   'font-family': 'Helvetica, Arial, sans-serif', fill: v < 110 ? '#ffffff' : '#111111' }, zoom, v);
    }
  }

  // три канала, клетка 9
  var ch = slot('channels');
  grid(ch, 45, 88, 9, colorAt, 0);
  grid(ch, 226, 88, 9, function (r, c) { return rgb([RGB[r][c][0], 0, 0]); }, 0);
  grid(ch, 407, 88, 9, function (r, c) { return rgb([0, RGB[r][c][1], 0]); }, 0);
  grid(ch, 588, 88, 9, function (r, c) { return rgb([0, 0, RGB[r][c][2]]); }, 0);

  // части на карте краёв, клетка 17
  grid(slot('edgeParts'), 60, 56, 17, edgeAt, 0.5);
  grid(slot('color3'), 70, 100, 12, colorAt, 0.4);

  // цепочка: пиксели, яркость, края, части; клетка 7
  var chain = slot('chain');
  grid(chain, 40, 120, 7, colorAt, 0);
  grid(chain, 210, 120, 7, grayAt, 0);
  grid(chain, 380, 120, 7, edgeAt, 0);
  grid(chain, 550, 120, 7, edgeAt, 0);
  [[1, 4, 1, 5, '#3576C0'], [6, 9, 2, 6, '#73B222'], [9, 12, 0, 5, '#C29E08']].forEach(function (p) {
    el('rect', { x: 550 + p[2] * 7, y: 120 + p[0] * 7, width: (p[3] - p[2] + 1) * 7, height: (p[1] - p[0] + 1) * 7,
                 fill: 'none', stroke: p[4], 'stroke-width': 2 }, chain);
  });

  // шаг 6: окно 3 × 3 бежит по коту и дорисовывает карту краёв
  var S = 17, GX = 60, GY = 56, EX = 480;
  var scanGray = slot('scanGray'), scanEdge = slot('scanEdge'), readout = slot('readout');
  grid(scanGray, GX, GY, S, grayAt, 0.5);
  var edgeCells = grid(scanEdge, EX, GY, S, function () { return '#ffffff'; }, 0.5);
  el('rect', { x: EX, y: GY, width: N * S, height: N * S, fill: 'none', stroke: '#E0DDD3' }, scanEdge);
  var win = el('rect', { width: 3 * S, height: 3 * S, fill: 'none', stroke: '#C30B0A', 'stroke-width': 3 }, scanGray);
  var mark = el('rect', { width: S, height: S, fill: 'none', stroke: '#C30B0A', 'stroke-width': 2.5 }, scanEdge);
  var group = svg.querySelector('[data-key="s6"]');
  var still = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var k = 0, shown = false;

  function place(i) {
    var r = Math.floor(i / N), c = i % N;
    win.setAttribute('x', GX + (c - 1) * S); win.setAttribute('y', GY + (r - 1) * S);
    mark.setAttribute('x', EX + c * S); mark.setAttribute('y', GY + r * S);
    edgeCells[r][c].setAttribute('fill', edgeAt(r, c));
    readout.textContent = 'терезе (' + r + ', ' + c + '): жиек күші ' + Math.round(MAG[r][c]);
  }
  function reset() {
    for (var r = 0; r < N; r++) for (var c = 0; c < N; c++) edgeCells[r][c].setAttribute('fill', '#ffffff');
    k = 0;
  }
  function finish() {
    for (var i = 0; i < N * N; i++) place(i);
    place(3 * N + 2);
    k = N * N;
  }
  setInterval(function () {
    var visible = !group.classList.contains('is-hidden');
    if (!visible) { shown = false; return; }
    if (!shown) { shown = true; reset(); if (still) { finish(); return; } }
    if (k < N * N) { place(k); k += 1; if (k === N * N) place(3 * N + 2); }
  }, 32);
})();
</script>

## Компьютер мәтінді қалай жазады?

Модель үшін мәтін де сандарға айналады. Алдымен сөйлем токендерге бөлінеді: сөздер, сөз бөліктері, тыныс белгілері немесе жеке таңбалар. Содан кейін әр токенге сандық идентификатор беріледі.

Үлкен тілдік модель өте көп мәтінде оқытылады. Оның негізгі оқу есебі өте қарапайым: алдыңғы токендер бойынша келесі токенді болжау.

Мысалы, модель мына сөйлемнің басын көрсе:

> Мысық орындық үстінде ...

ол келесі токеннің қайсысы ықтималырақ екенін бағалауы керек: «отыр», «жатыр», «тұр», «ойнайды» және т.б.

Мұны миллиардтаған рет қайталай отырып, модель грамматиканы, стильді, фактілерді, типтік пайымдауларды және тілдің құрылымын үйренеді. Одан жауап жазуды сұрағанда, ол сол процесті жалғастырады: келесі токендердің ықтималдықтарын бағалап, мәтінді қадам-қадаммен генерациялайды. Келесі токен міндетті түрде ең ықтималы бола бермейді: көбіне оны модель есептеген ықтималдықтармен кездейсоқ таңдайды. Сондықтан бір сұраққа модель әртүрлі жауап бере алады.

LLM іздеу жүйесі сияқты дерекқордан дайын жауап алып шықпайды. Ол мәтіннің жалғасын ықтималдықтар бойынша құрады. Сондықтан мұндай модельдер сенімді естілгенімен, кейде қателеседі. Оларды тексеру керек, әсіресе фактілерде, сандарда, заңдарда, медицинада және техникалық мәліметтерде.

<div class="stage" id="stageLlmGeneration" tabindex="0">
  <div class="stage-figure">
<svg id="llmGen" viewBox="0 0 900 400" role="img" aria-label="LLM мәтінді нөмірленген токендерге бөледі, келесі токенді табуға үйренеді, жалғастардың ықтималдықтарын бағалайды, мәтінді токен-токенмен генерациялайды және токендерді осы ықтималдықтармен кездейсоқ таңдайды">
  <style>
    .lg-panel { fill: #ffffff; stroke: #3576C0; stroke-width: 1.3; stroke-opacity: 0.25; }
    .lg-title { font: 800 20px Helvetica, Arial, sans-serif; fill: #111111; }
    .lg-bold { font: 800 16px Helvetica, Arial, sans-serif; fill: #111111; }
    .lg-big { font: 800 24px Helvetica, Arial, sans-serif; fill: #111111; }
    .lg-text { font: 15px Helvetica, Arial, sans-serif; fill: #111111; }
    .lg-small { font: 13px Helvetica, Arial, sans-serif; fill: #111111; opacity: 0.75; }
    .lg-id { font: 700 15px Menlo, Consolas, "Courier New", monospace; fill: #3576C0; }
    .lg-c { text-anchor: middle; dominant-baseline: middle; }
    .lg-tok { fill: #ffffff; stroke: #3576C0; stroke-width: 1.6; }
    .lg-tok-y { fill: #ffffff; stroke: #C29E08; stroke-width: 1.6; }
    .lg-tok-r { fill: #ffffff; stroke: #C30B0A; stroke-width: 1.8; }
    .lg-tok-g { fill: #EEF6E4; stroke: #73B222; stroke-width: 1.8; }
    .lg-grey { fill: #F7F5EF; stroke: #8E8A82; stroke-width: 1.4; }
    .lg-arrow { stroke: #3576C0; stroke-width: 2.2; fill: none; marker-end: url(#lgArrow); }
    .lg-arc { stroke: #C30B0A; stroke-width: 1.8; fill: none; marker-end: url(#lgArrowRed); }
  </style>
  <defs>
    <marker id="lgArrow" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#3576C0" />
    </marker>
    <marker id="lgArrowRed" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L8,3 z" fill="#C30B0A" />
    </marker>
  </defs>
  <rect x="30" y="16" width="840" height="368" rx="18" class="lg-panel" />

  <!-- заголовки шагов -->
  <g data-key="t1" data-only="1"><text x="450" y="58" class="lg-title lg-c">Модель мәтіннің басын алады</text></g>
  <g data-key="t2" data-only="1"><text x="450" y="58" class="lg-title lg-c">Мәтін → токендер</text></g>
  <g data-key="t3" data-only="1"><text x="450" y="58" class="lg-title lg-c">Токендер → нөмірлер</text></g>
  <g data-key="t5" data-only="1"><text x="450" y="58" class="lg-title lg-c">Модель барлық алдыңғы токенге қарайды</text></g>
  <g data-key="t7" data-only="1"><text x="450" y="58" class="lg-title lg-c">Таңдалған токен мәтінге қосылады</text></g>

  <!-- 1. фраза целиком -->
  <g data-key="phrase" data-only="1">
    <rect x="230" y="140" width="440" height="80" rx="14" class="lg-tok-y" />
    <text x="450" y="180" class="lg-big lg-c">Мысық орындық үстінде …</text>
    <text x="450" y="290" class="lg-text lg-c">Әзірге бұл таңбалар тізбегі ғана. Модель тек сандармен есептейді,</text>
    <text x="450" y="314" class="lg-text lg-c">сондықтан мәтінді алдымен бөліп, нөмірлеу керек.</text>
  </g>

  <!-- 2–3, 5, 7. ряд токенов -->
  <g data-key="tokens" data-only="1">
    <rect x="170" y="130" width="90" height="54" rx="9" class="lg-tok" /><text x="215" y="157" class="lg-bold lg-c">Мыс</text>
    <rect x="270" y="130" width="70" height="54" rx="9" class="lg-tok" /><text x="305" y="157" class="lg-bold lg-c">ық</text>
    <rect x="350" y="130" width="110" height="54" rx="9" class="lg-tok" /><text x="405" y="157" class="lg-bold lg-c">орындық</text>
    <rect x="470" y="130" width="70" height="54" rx="9" class="lg-tok" /><text x="505" y="157" class="lg-bold lg-c">үстінде</text>
  </g>
  <g data-key="tokNote" data-only="1">
    <text x="450" y="270" class="lg-text lg-c">Токен: сөз, сөздің бөлігі немесе тыныс белгісі.</text>
    <text x="450" y="296" class="lg-text lg-c">Сөз бөліктерге бөлінуі мүмкін: «Мысық» → «Мыс» + «ық».</text>
  </g>
  <g data-key="ids" data-only="1">
    <text x="215" y="212" class="lg-id lg-c">48213</text>
    <text x="305" y="212" class="lg-id lg-c">1023</text>
    <text x="405" y="212" class="lg-id lg-c">27591</text>
    <text x="505" y="212" class="lg-id lg-c">1186</text>
    <text x="580" y="212" class="lg-small">← сөздіктегі нөмірі</text>
    <text x="450" y="280" class="lg-text lg-c">Модель сөздігінде әр токеннің өз нөмірі бар. Мұндағы нөмірлер шартты:</text>
    <text x="450" y="306" class="lg-text lg-c">нақты модельдің сөздігінде ондаған не жүздеген мың токен болады.</text>
  </g>

  <!-- 4. учебные задачи из одной фразы -->
  <g data-key="tasks" data-only="1">
    <text x="450" y="50" class="lg-title lg-c">Оқу есебі: келесі токенді табу</text>
    <text x="450" y="78" class="lg-small lg-c">оқыту мәтініндегі жол: «Мысық орындық үстінде отыр»</text>
    <rect x="150" y="98" width="330" height="40" rx="8" class="lg-tok" /><text x="166" y="118" class="lg-text" dominant-baseline="middle">Мыс</text>
    <path d="M492 118 L560 118" class="lg-arrow" />
    <rect x="572" y="98" width="130" height="40" rx="8" class="lg-tok-g" /><text x="637" y="118" class="lg-bold lg-c">ық</text>
    <rect x="150" y="148" width="330" height="40" rx="8" class="lg-tok" /><text x="166" y="168" class="lg-text" dominant-baseline="middle">Мыс | ық</text>
    <path d="M492 168 L560 168" class="lg-arrow" />
    <rect x="572" y="148" width="130" height="40" rx="8" class="lg-tok-g" /><text x="637" y="168" class="lg-bold lg-c" style="font-size:82%">орындық</text>
    <rect x="150" y="198" width="330" height="40" rx="8" class="lg-tok" /><text x="166" y="218" class="lg-text" dominant-baseline="middle">Мыс | ық | орындық</text>
    <path d="M492 218 L560 218" class="lg-arrow" />
    <rect x="572" y="198" width="130" height="40" rx="8" class="lg-tok-g" /><text x="637" y="218" class="lg-bold lg-c">үстінде</text>
    <rect x="150" y="248" width="330" height="40" rx="8" class="lg-tok" /><text x="166" y="268" class="lg-text" dominant-baseline="middle">Мыс | ық | орындық | үстінде</text>
    <path d="M492 268 L560 268" class="lg-arrow" />
    <rect x="572" y="248" width="130" height="40" rx="8" class="lg-tok-g" /><text x="637" y="268" class="lg-bold lg-c">отыр</text>
    <text x="315" y="312" class="lg-small lg-c">модель не көреді</text>
    <text x="637" y="312" class="lg-small lg-c">дұрыс жауап</text>
    <text x="450" y="352" class="lg-text lg-c">Бір жолдан бірден төрт есеп шығады. Жауап мәтіннің өзінде тұр.</text>
  </g>

  <!-- 5. контекст -->
  <g data-key="ask" data-only="1">
    <rect x="600" y="124" width="120" height="66" rx="10" class="lg-tok-r" />
    <text x="660" y="157" style="fill:#C30B0A" class="lg-big lg-c">?</text>
  </g>
  <g data-key="arcs" data-only="1">
    <path d="M215 186 Q430 300 640 194" class="lg-arc" />
    <path d="M305 186 Q470 280 650 194" class="lg-arc" />
    <path d="M405 186 Q530 262 658 194" class="lg-arc" />
    <path d="M505 186 Q580 240 666 194" class="lg-arc" />
    <text x="450" y="318" class="lg-text lg-c">Жалғасын таңдау үшін модель соңғы «үстінде» сөзін ғана емес,</text>
    <text x="450" y="344" class="lg-text lg-c">сол жақтағы барлық токенді ескереді.</text>
  </g>

  <!-- 6. вероятности -->
  <g data-key="probs" data-only="1">
    <text x="450" y="54" class="lg-title lg-c">Модель жалғас нұсқаларын бағалайды</text>
    <text x="450" y="86" class="lg-text lg-c">«Мысық орындық үстінде …»</text>
    <text x="250" y="132" class="lg-bold" text-anchor="end">отыр</text>
    <rect x="265" y="114" width="300" height="26" rx="5" fill="#73B222" fill-opacity="0.85" />
    <text x="575" y="132" class="lg-bold">0.45</text>
    <text x="250" y="178" class="lg-bold" text-anchor="end">жатыр</text>
    <rect x="265" y="160" width="200" height="26" rx="5" fill="#3576C0" fill-opacity="0.85" />
    <text x="475" y="178" class="lg-bold">0.30</text>
    <text x="250" y="224" class="lg-bold" text-anchor="end">тұр</text>
    <rect x="265" y="206" width="113" height="26" rx="5" fill="#C29E08" fill-opacity="0.85" />
    <text x="388" y="224" class="lg-bold">0.17</text>
    <text x="250" y="270" class="lg-bold" text-anchor="end">ойнайды</text>
    <rect x="265" y="252" width="53" height="26" rx="5" fill="#8E8A82" fill-opacity="0.85" />
    <text x="328" y="270" class="lg-bold">0.08</text>
    <text x="450" y="330" class="lg-text lg-c">Модель сөздіктегі әр токенге ықтималдық береді. Мұнда ең</text>
    <text x="450" y="354" class="lg-text lg-c">ықтимал төртеуі көрсетілген, олардың қосындысы 1.</text>
  </g>

  <!-- 7. выбор -->
  <g data-key="picked" data-only="1">
    <rect x="550" y="130" width="100" height="54" rx="9" class="lg-tok-g" />
    <text x="600" y="157" class="lg-bold lg-c">отыр</text>
    <rect x="660" y="130" width="60" height="54" rx="9" class="lg-tok-r" />
    <text x="690" y="157" style="fill:#C30B0A" class="lg-bold lg-c">?</text>
    <text x="450" y="252" class="lg-text lg-c">Жаңа кіріс: «Мысық орындық үстінде отыр».</text>
    <text x="450" y="280" class="lg-text lg-c">Модель енді келесі токен үшін ықтималдықтарды қайта есептейді.</text>
  </g>

  <!-- 8. цикл -->
  <g data-key="loop" data-only="1">
    <text x="450" y="54" class="lg-title lg-c">Жауап бір-бір токеннен өседі</text>
    <rect x="130" y="80" width="640" height="200" rx="12" class="lg-tok-y" />
    <text x="160" y="116" class="lg-small">1-қадам</text>
    <text x="240" y="116" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#4E8A12">отыр</tspan></text>
    <text x="160" y="160" class="lg-small">2-қадам</text>
    <text x="240" y="160" class="lg-text">Мысық орындық үстінде отыр<tspan font-weight="800" fill="#4E8A12">,</tspan></text>
    <text x="160" y="204" class="lg-small">3-қадам</text>
    <text x="240" y="204" class="lg-text">Мысық орындық үстінде отыр, <tspan font-weight="800" fill="#4E8A12">мүлгіп</tspan></text>
    <text x="160" y="248" class="lg-small">4-қадам</text>
    <text x="240" y="248" class="lg-text">Мысық орындық үстінде отыр, мүлгіп<tspan font-weight="800" fill="#4E8A12">.</tspan></text>
    <text x="620" y="248" class="lg-small">нүкте: жауаптың соңы</text>
    <text x="450" y="322" class="lg-bold lg-c">болжау → қосу → қайталау</text>
    <text x="450" y="350" class="lg-text lg-c">Модель бүкіл жауапты бірден жазбайды: әр токенге жаңа өту керек.</text>
  </g>

  <!-- 9. сэмплирование -->
  <g data-key="sample" data-only="1">
    <text x="450" y="54" class="lg-title lg-c">Бір бастаудан алты рет іске қосу</text>
    <text x="110" y="100" class="lg-small">1-сынақ</text><text x="190" y="100" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#4E8A12">отыр</tspan></text>
    <text x="110" y="134" class="lg-small">2-сынақ</text><text x="190" y="134" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#4E8A12">отыр</tspan></text>
    <text x="110" y="168" class="lg-small">3-сынақ</text><text x="190" y="168" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#A38404">тұр</tspan></text>
    <text x="110" y="202" class="lg-small">4-сынақ</text><text x="190" y="202" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#4E8A12">отыр</tspan></text>
    <text x="110" y="236" class="lg-small">5-сынақ</text><text x="190" y="236" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#3576C0">жатыр</tspan></text>
    <text x="110" y="270" class="lg-small">6-сынақ</text><text x="190" y="270" class="lg-text">Мысық орындық үстінде <tspan font-weight="800" fill="#3576C0">жатыр</tspan></text>
    <line x1="470" y1="82" x2="470" y2="282" stroke="#3576C0" stroke-opacity="0.25" />
    <text x="500" y="100" class="lg-small">сөз</text><text x="640" y="100" class="lg-small">рет</text><text x="740" y="100" class="lg-small">ықтималдық</text>
    <text x="500" y="140" class="lg-bold">отыр</text><rect x="590" y="126" width="45" height="20" rx="4" fill="#73B222" /><text x="645" y="141" class="lg-bold">3</text><text x="740" y="140" class="lg-text">0.45</text>
    <text x="500" y="180" class="lg-bold">жатыр</text><rect x="590" y="166" width="30" height="20" rx="4" fill="#3576C0" /><text x="630" y="181" class="lg-bold">2</text><text x="740" y="180" class="lg-text">0.30</text>
    <text x="500" y="220" class="lg-bold">тұр</text><rect x="590" y="206" width="15" height="20" rx="4" fill="#C29E08" /><text x="615" y="221" class="lg-bold">1</text><text x="740" y="220" class="lg-text">0.17</text>
    <text x="500" y="260" class="lg-bold">ойнайды</text><text x="600" y="261" class="lg-bold">0</text><text x="740" y="260" class="lg-text">0.08</text>
    <text x="450" y="326" class="lg-text lg-c">Токен модель берген ықтималдықпен кездейсоқ таңдалады: «отыр» шамамен</text>
    <text x="450" y="350" class="lg-text lg-c">100 сынақтың 45-інде, «ойнайды» 8-інде түседі. Сондықтан жауаптар әртүрлі.</text>
  </g>

  <!-- 10. поисковик и LLM -->
  <g data-key="search" data-only="1">
    <text x="450" y="50" class="lg-title lg-c">Іздеу жүйесі мен LLM әртүрлі жұмыс істейді</text>
    <rect x="80" y="76" width="350" height="200" rx="14" class="lg-grey" />
    <text x="255" y="104" class="lg-bold lg-c">Іздеу жүйесі</text>
    <text x="255" y="140" class="lg-text lg-c">сұрау</text>
    <path d="M255 152 L255 172" class="lg-arrow" />
    <text x="255" y="190" class="lg-text lg-c">дайын беттер индексі</text>
    <path d="M255 202 L255 222" class="lg-arrow" />
    <text x="255" y="242" class="lg-text lg-c">адам жазған бет,</text>
    <text x="255" y="262" class="lg-small lg-c">дереккөзіне сілтемесімен</text>
    <rect x="470" y="76" width="350" height="200" rx="14" style="fill:#F0F5FB" class="lg-tok" />
    <text x="645" y="104" style="fill:#3576C0" class="lg-bold lg-c">LLM</text>
    <text x="645" y="140" class="lg-text lg-c">мәтіннің басы</text>
    <path d="M645 152 L645 172" class="lg-arrow" />
    <text x="645" y="190" class="lg-text lg-c">келесі токеннің ықтималдықтары</text>
    <path d="M645 202 L645 222" class="lg-arrow" />
    <text x="645" y="242" class="lg-text lg-c">токен-токенмен құрылған жаңа мәтін;</text>
    <text x="645" y="262" class="lg-small lg-c">базада дайын жауап жоқ</text>
    <rect x="80" y="300" width="740" height="62" rx="12" fill="#FBEDEC" stroke="#C30B0A" stroke-width="1.4" />
    <text x="450" y="322" style="fill:#C30B0A" class="lg-bold lg-c">Ықтимал мәтін сенімді естіліп, ішінде қате болуы мүмкін.</text>
    <text x="450" y="346" class="lg-text lg-c">Фактілерді, сандарды, заңдарды, медицинаны, техникалық мәліметті тексеріңіз.</text>
  </g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="t1 phrase" data-focus="phrase">
      <div class="step-kicker">1-қадам · мәтіннің басы</div>
      <h4>Модель «Мысық орындық үстінде …» деген сөйлемді алады</h4>
      <p>Оны жалғастыру керек. Бірақ модель тек сандармен жұмыс істейді, сондықтан таңбалар тізбегін алдымен сандарға айналдыру керек.</p>
    </div>
    <div class="step-panel" data-on="t2 tokens tokNote" data-focus="tokens">
      <div class="step-kicker">2-қадам · токендер</div>
      <h4>Сөйлем токендерге бөлінеді</h4>
      <p>Токен сөз, сөздің бөлігі немесе тыныс белгісі бола алады. Мұнда «Мысық» «Мыс» және «ық» деген екі бөлікке бөлінді, ал «орындық» пен «үстінде» бүтін сөз күйінде қалды.</p>
    </div>
    <div class="step-panel" data-on="t3 tokens ids" data-focus="ids">
      <div class="step-kicker">3-қадам · нөмірлер</div>
      <h4>Әр токенге нөмір беріледі</h4>
      <p>Нөмір модельдің сөздігінен алынады: «Мыс» → 48213, «ық» → 1023, «орындық» → 27591, «үстінде» → 1186. Нөмірлер шартты, нақты модельде олар ондаған немесе жүздеген мың токені бар сөздігіне байланысты. Әрі қарай модель осы сандармен жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="tasks" data-focus="tasks">
      <div class="step-kicker">4-қадам · оқу есебі</div>
      <h4>Алдыңғы токендер бойынша келесі токенді болжау</h4>
      <p>Модель өте көп мәтінде оқытылады. Әр жол есептер жиынына айналады: «Мыс» бойынша «ық» токенін, «Мыс ық» бойынша «орындық» токенін табу және т.с.с. Дұрыс жауап әрқашан сол мәтіннің келесі токені болады, сондықтан деректерді қолмен белгілеудің қажеті жоқ.</p>
    </div>
    <div class="step-panel" data-on="t5 tokens ask arcs" data-focus="arcs">
      <div class="step-kicker">5-қадам · контекст</div>
      <h4>Модель барлық алдыңғы токенге қарайды</h4>
      <p>Келесі токенді бағалау үшін модель сол жақтағы бүкіл контексті ескереді. «Үстінде» сөзінен кейін кез келген сөз келуі мүмкін еді, ал «Мысық орындық үстінде» таңдауды мысықтың орындықта істейтін әрекеттеріне дейін тарылтады.</p>
    </div>
    <div class="step-panel" data-on="probs" data-focus="probs">
      <div class="step-kicker">6-қадам · ықтималдықтар</div>
      <h4>Модель жалғас нұсқаларын бағалайды</h4>
      <p>Шығысында ол сөздіктегі әр токенге ықтималдық береді: «отыр» 0.45, «жатыр» 0.30, «тұр» 0.17, «ойнайды» 0.08. Модель 4-қадамда дәл осы ықтималдықтарды үйренген: мәтіндегі дұрыс жауап жоғары ықтималдық алуы керек.</p>
    </div>
    <div class="step-panel" data-on="t7 tokens picked" data-focus="picked">
      <div class="step-kicker">7-қадам · токенді таңдау</div>
      <h4>Мәтінге бір токен қосылады</h4>
      <p>Нұсқалардан біреуі, мысалы «отыр», таңдалып, сөйлемнің соңына қойылады. Енді кіріс «Мысық орындық үстінде отыр», ал модель келесі токеннің ықтималдықтарын қайта бағалайды.</p>
    </div>
    <div class="step-panel" data-on="loop" data-focus="loop">
      <div class="step-kicker">8-қадам · генерация</div>
      <h4>Жауап токен-токенмен құралады</h4>
      <p>Болжау, қосу, қайталау: үтір, «мүлгіп» және нүкте осылай пайда болады. Модель жауаптың соңын білдіретін токенді шығарғанша цикл жүре береді. Әр жаңа токен үшін бүкіл мәтіннен қайта өту керек.</p>
    </div>
    <div class="step-panel" data-on="sample" data-focus="sample">
      <div class="step-kicker">9-қадам · кездейсоқ таңдау</div>
      <h4>Бір сұрақ, әртүрлі жауап</h4>
      <p>Әр жолы ең ықтимал токенді алу міндетті емес. Көбіне токенді модель берген ықтималдықтармен кездейсоқ таңдайды. Бір бастаудан алты рет іске қосқанда мынадай нәтиже шықты: «отыр» 3 рет, «жатыр» 2 рет, «тұр» 1 рет. Сондықтан бірдей сұраққа модель әртүрлі жауап беруі мүмкін.</p>
    </div>
    <div class="step-panel" data-on="search" data-focus="search">
      <div class="step-kicker">10-қадам · іздеу жүйесі емес</div>
      <h4>LLM мәтінді базадан алмайды, өзі құрады</h4>
      <p>Іздеу жүйесі біреу жазып қойған бетті табады және дереккөзін көрсетеді. LLM жаңа мәтінді токендердің ықтималдықтары бойынша құрастырады. Ықтимал жалғас сенімді естілсе де, ішінде қате болуы мүмкін, сондықтан фактілерді, сандарды, заңдарды, медицинаны және техникалық мәліметтерді тексеру керек.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

## Оқыту неге терең деп аталады?

«Тереңдік» мұнда тура мағынасына жақын: бұл нейрондық желідегі қабаттардың саны. Қарапайым желіде бір немесе бірнеше қабат болуы мүмкін. Терең желіде ондаған, жүздеген, кейде одан да көп есептеу блогы болады.

Әр қабат деректерді жаңа көрініске (representation) айналдырады. Компьютерлік көруде алғашқы қабаттар қарапайым элементтерге жауап беруі мүмкін: шекараларға, бұрыштарға, түсті дақтарға. Келесі қабаттар олардан пішіндер құрайды. Тереңірек қабаттар объектілердің бөліктерін таниды. Жоғары деңгейлі көрініс шығысқа жақындағанда ғана пайда болады: «мысыққа ұқсайды», «көлікке ұқсайды», «бетке ұқсайды».

Мәтінде де идея ұқсас: алғашқы деңгейлер токендермен және жергілікті байланыстармен жұмыс істейді, ал тереңірек блоктар модельге сөздер, тіркестер және мәтіннің мағыналық бөліктері арасындағы күрделірек тәуелділіктерді құруға көмектеседі.

Осындай көріністер иерархиясының арқасында белгілерді толығымен қолмен берудің қажеті жоқ: модель оларды қарапайымнан абстрактілісіне қарай біртіндеп өзі құрады.

## Қорытынды

Барлығын жинақтасақ:

- жасанды интеллект: машинада ақылды мінез-құлықты қайталау әрекеті;
- машиналық оқыту: ЖИ ішіндегі заманауи тәсіл, мұнда машина қолмен тізілген ережелердің орнына деректерден үйренеді;
- терең оқыту: машиналық оқытудың көпқабатты нейрондық желілерге негізделген бөлігі;
- компьютерлік көру модельді суреттерді сандық матрицалар ретінде түсінуге үйретеді;
- үлкен тілдік модельдер мәтінмен токендер тізбегі ретінде жұмыс істейді және келесі токенді болжауға үйренеді.

Қазіргі ЖИ көбіне бағдарламашы алдын ала жазған ережелермен жұмыс істемейді: модель деректерден күрделі заңдылықтарды тауып, оларды жаңа жағдайларға қолданады.
