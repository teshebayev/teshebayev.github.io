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
  .prose .stage-figure .is-dim { display: none; }
  .prose .dt-table { position: relative; }
  .prose .sv-btns button[disabled] { opacity: .45; cursor: default; }
  .prose .sv-btns button.is-on { border-color: #3576C0; background: rgba(53, 118, 192, .12); font-weight: 700; }
  .prose .ag-q { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: 12px; align-items: center; padding: 9px 12px; border: 1px solid #E0DDD3; border-radius: 9px; margin: 8px 0; font-size: 14.5px; }
  .prose .ag-q.is-dec { border-color: #111111; }
  .prose .ag-seg { display: inline-flex; border: 1px solid #D8D4C8; border-radius: 8px; overflow: hidden; }
  .prose .ag-seg button { font: inherit; font-size: 13.5px; padding: 5px 13px; border: 0; background: #FFFFFF; color: #5E5850; cursor: pointer; }
  .prose .ag-seg button + button { border-left: 1px solid #D8D4C8; }
  .prose .ag-seg button.is-on { background: #111111; color: #FFFFFF; font-weight: 700; }
  .prose .ag-verdict { border-left: 4px solid; border-radius: 0 9px 9px 0; padding: 10px 14px; margin: 12px 0; font-size: 15px; }
  .prose .ag-verdict b { display: block; font-size: 17px; }
  .prose .ag-verdict.ok { background: rgba(115, 178, 34, .10); border-color: #73B222; }
  .prose .ag-verdict.no { background: rgba(53, 118, 192, .10); border-color: #3576C0; }
  .prose .ag-verdict.bad { background: rgba(195, 11, 10, .08); border-color: #C30B0A; }
  .prose .ag-tab { width: 100%; border-collapse: collapse; font-size: 14px; margin: 0; }
  .prose .ag-tab th, .prose .ag-tab td { text-align: left; padding: 6px 9px; border-bottom: 1px solid #EFEDE5; }
  .prose .ag-tab th { font-size: 12px; color: #5E5850; font-weight: 600; }
  .prose .ag-tab tr.is-hit td { background: rgba(53, 118, 192, .10); font-weight: 700; }
  .prose .ag-cells { display: flex; flex-wrap: wrap; gap: 5px; margin: 4px 0 12px; }
  .prose .ag-cell { width: 30px; height: 30px; border-radius: 6px; display: grid; place-items: center; font-size: 12px; font-weight: 700; background: rgba(53, 118, 192, .12); border: 1px solid transparent; font-variant-numeric: tabular-nums; }
  .prose .ag-cell.rep { background: rgba(194, 158, 8, .16); }
  .prose .ag-cell.win { background: rgba(115, 178, 34, .16); border-color: #73B222; }
  .prose .ag-cell.stop { border: 2px solid #C30B0A; }
  .prose .ag-cell.more { width: auto; padding: 0 5px; background: none; color: #5E5850; font-weight: 400; }
  .prose .ag-meter { margin: 8px 0; }
  .prose .ag-meter div:first-child { display: flex; justify-content: space-between; font-size: 13px; color: #5E5850; font-variant-numeric: tabular-nums; }
  .prose .ag-track { height: 10px; border-radius: 5px; background: #EFEDE5; overflow: hidden; }
  .prose .ag-fill { height: 100%; background: #3576C0; border-radius: 5px; }
  .prose .ag-fill.over { background: #C30B0A; }
  .prose .ag-log { width: 0; min-width: 100%; box-sizing: border-box; max-height: 250px; overflow: auto; border: 1px solid #EFEDE5; border-radius: 8px; margin-top: 10px; }
  .prose .ag-log td { font-size: 12.5px; font-variant-numeric: tabular-nums; }
  .prose .ag-log code { white-space: normal; overflow-wrap: anywhere; }
  .prose .ag-check { display: flex; gap: 8px; align-items: center; font-size: 14px; }
</style>

<p class="lead">
  AI-агент деген тілдік модельді циклде шақыратын бағдарлама: модель қай құралды шақыру керегін жазады, бағдарлама оны шақырады, нәтиже модельге қайтады, жауап шыққанша осылай қайталанады. Бір тапсырма арқылы (репозиторийде авторизация туралы багтар неше күнде жабылады) агент неден тұратынын, құралдарды қалай шақыратынын, жадты қайда сақтайтынын, ReAct пен Plan-Execute айырмасын және агентке лимиттер не үшін керегін қадам-қадаммен талдаймыз.
</p>

<p>
  <a href="article.html?slug=language-models-intro">Тілдік модельдер туралы кіріспе мақалада</a>, <a href="article.html?slug=gpt-pretraining-finetuning">GPT туралы мақалада</a> және <a href="article.html?slug=decoding-strategies">декодтау туралы мақалада</a> модель мәтін генераторы болды: ол контекст бойынша келесі токеннің үлестірімін береді, ал декодер содан жауап құрайды. Мұнда модельдің ішінде ештеңе өзгермейді, оның айналасындағы бағдарлама өзгереді: модель көп рет шақырылады, ал оның кейбір жауаптарын бағдарлама команда ретінде орындайды. Ретімен жүреміз: LLM айналасына жүйе не үшін құрылатынынан бастап агенттік циклге және одан шығу шарттарына дейін.
</p>

<p>
  Ортақ мысал: агент openclaw ашық репозиторийін зерттеп, авторизация туралы багтар орташа есеппен неше күнде жабылады деген сұраққа жауап береді. Мақалада агент еш жерде іске қосылмайды. Issue күндері, белгілеме атаулары және контекст өлшемдері шартты; олардан шыққан әр санды скрипт есептеген, ал 11-бөлімдегі код сол деректерде орындалады.
</p>

<div class="semantic-key">
  <span><i class="sk-blue"></i>әрекеттер мен шақырулар</span> <span><i class="sk-yellow"></i>бақылаулар мен деректер</span> <span><i class="sk-red"></i>ақау, лимит, қате жауап</span> <span><i class="sk-green"></i>модель, ой, сәттілік</span>
</div>

<div class="callout-blue">
  <strong>Түстер:</strong> схемаларда жасыл түспен модель мен оның ойлары, көкпен әрекеттер мен құрал шақырулары, сарымен бақылаулар (құралдар мен орта қайтарған нәрсе), сұрмен модель айналасындағы бағдарлама мен жүйелік хабарламалар, қызылмен ақаулар, лимиттер және қате жауаптар белгіленген.
</div>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, схеманың жарық бөлігіне қараңыз. Схеманың астында қадамның сандармен сипаттамасы бар. Сахна фокуста тұрғанда пернетақтадағы ← → көрсеткілері жұмыс істейді. Тірі блоктарда батырмаларды басып, жүгірткілерді жылжытыңыз.
</div>

---


## 1-бөлім. Промпттан тапсырмаға дейін

<p>
  Басында LLM-мен былай жұмыс істейтін: адам сұрау жазады, модель жауап жазады. Модель үлкен мәтін корпусында оқытылған және атомар істерді жақсы орындайды: жазылғанды түсінеді, ең маңыздысын бөліп алады, кез келген тілде SQL-сұрау немесе код жазады, сол ойды басқа сөзбен түсіндіреді. Бірнеше жылда модельдер қадам-қадаммен пайымдауды, сурет пен дыбыспен жұмыс істеуді және құралдарды шақыруды үйренді.
</p>

<p>
  Бірақ модельді бір рет шақырудың шектеулері бар, оларды модельдің ешқандай сапасы жоймайды. Білімі оқытылған күнінде қатып қалған. Желіге, API-ге және компанияның жабық жүйелеріне қолы жетпейді: модель тек мәтін жаза алады. Өткен әңгімелерді есте сақтамайды. Сондықтан LLM айналасына жүйе құра бастады: атомар әрекеттерге арналған құралдар, компания деректерінен іздеу, жад. Модельден мұндай жүйе қалай шығатынын қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageSystem" tabindex="0">
  <div class="stage-figure">
<svg id="sys" viewBox="0 0 960 480" role="img" aria-label="LLM айналасына жүйе құрылады: құралдар, деректер және жад модельді агентке айналдырады"><style>#sys { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="sys-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="sys-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="sys-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="sys-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="sys-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame" data-only="1"><rect x="140" y="16" width="680" height="396" rx="16" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="7 5"/><text x="160" y="42" font-size="14" fill="#5E5850" text-anchor="start" font-weight="700" letter-spacing="2">АГЕНТ</text></g><g data-key="io"><line x1="172" y1="217" x2="376" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#sys-arw)"/><line x1="584" y1="217" x2="786" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#sys-arw)"/></g><g data-key="io-a" data-only="1"><rect x="20" y="197" width="150" height="40" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="95" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Промпт</text><rect x="790" y="197" width="150" height="40" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="865" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Жауап</text></g><g data-key="io-b" data-only="1"><rect x="20" y="197" width="150" height="40" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="95" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Тапсырма</text><rect x="790" y="197" width="150" height="40" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="865" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Шешім</text></g><g data-key="llm"><rect x="380" y="175" width="200" height="84" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="480" y="214" font-size="22" fill="#111111" text-anchor="middle" font-weight="700">LLM</text><text x="480" y="235" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">білімі шыққан күнге дейін</text></g><g data-key="links"><line x1="480" y1="98" x2="480" y2="171" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/><line x1="300" y1="328" x2="420" y2="262" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/><line x1="660" y1="328" x2="540" y2="262" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/></g><g data-key="lim" data-only="1"><circle cx="480" cy="135" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="475" y1="130" x2="485" y2="140" stroke="#C30B0A" stroke-width="2.2"/><line x1="475" y1="140" x2="485" y2="130" stroke="#C30B0A" stroke-width="2.2"/><text x="500" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">желі мен API жоқ</text><circle cx="360" cy="295" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="355" y1="290" x2="365" y2="300" stroke="#C30B0A" stroke-width="2.2"/><line x1="355" y1="300" x2="365" y2="290" stroke="#C30B0A" stroke-width="2.2"/><text x="340" y="300" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">компания дерегі жоқ</text><circle cx="600" cy="295" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="595" y1="290" x2="605" y2="300" stroke="#C30B0A" stroke-width="2.2"/><line x1="595" y1="300" x2="605" y2="290" stroke="#C30B0A" stroke-width="2.2"/><text x="620" y="300" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">өткенді білмейді</text></g><g data-key="tools"><rect x="380" y="32" width="200" height="64" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="480" y="61" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Құралдар</text><text x="480" y="82" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">іздеу, API, код</text><line x1="480" y1="98" x2="480" y2="171" stroke="#3576C0" stroke-width="1.8" marker-end="url(#sys-arb)"/></g><g data-key="data"><rect x="160" y="330" width="220" height="64" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="270" y="359" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Деректер (RAG)</text><text x="270" y="380" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">компания құжаттары</text><line x1="300" y1="328" x2="418" y2="263" stroke="#8F7406" stroke-width="1.8" marker-end="url(#sys-ary)"/></g><g data-key="mem"><rect x="580" y="330" width="220" height="64" rx="10" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.5"/><text x="690" y="359" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Жад</text><text x="690" y="380" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">өткен қадам, тұжырым</text><line x1="660" y1="328" x2="542" y2="263" stroke="#C30B0A" stroke-width="1.8" marker-end="url(#sys-arr)"/></g><g data-key="cap1" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">табиғи тілдегі сұрау мен жауап, модель бір рет шақырылады</text></g><g data-key="cap2" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">модель тек оқыту мәтіндерінде болғанды біледі</text></g><g data-key="cap3" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">модель шақыру мәтінін жазады, бағдарлама оны орындайды</text></g><g data-key="cap4" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">керекті құжаттар іздеумен табылып, промптқа салынады</text></g><g data-key="cap5" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">қысқа мерзімді: ағымдағы тапсырма; ұзақ мерзімді: өткен тәжірибе</text></g><g data-key="cap6" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">кірісте тапсырма, ортада модель мен қаптама, шығыста шешім</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="io io-a llm cap1" data-focus="llm">
      <div class="step-kicker">1-қадам · промпт</div>
      <h4>Бәрі қалай басталды: промпт, модель, жауап</h4>
      <p>LLM-мен жұмыс істеудің алғашқы тәсілі: табиғи тілдегі сұрау және сол тілдегі жауап. Модель үлкен мәтін корпусындағы білімді жинақтаған және атомар тапсырмаларды жақсы шешеді: жазылғанды түсіну, ең маңыздысын бөліп алу, SQL-сұрау немесе код жазу, сол ойды басқа сөзбен түсіндіру.</p><p>Модель бір рет шақырылады, кірісте мәтін, шығыста мәтін. Модельдің сұрақ туралы білетінінің бәрі не параметрлерінде, не промптта жатыр.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm links lim cap2" data-focus="lim">
      <div class="step-kicker">2-қадам · шектеулер</div>
      <h4>Модель өзі не істей алмайды</h4>
      <p>Модельдің білімі оқытылған күнінде қатып қалған: кешегі коммит туралы ол білмейді. Ол желіге шықпайды және API шақырмайды, өйткені тек мәтін жаза алады. Компанияның жабық жүйелерін көрмейді: дерекқорларды, құжаттарды, тикеттерді. Өткен әңгімелерді де промптқа салынбаса, есте сақтамайды.</p><p>Үш қызыл крест модельге жетіспейтін бөліктер қосылатын жерлерде тұр.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools cap3" data-focus="tools">
      <div class="step-kicker">3-қадам · құралдар</div>
      <h4>Модель құралды шақыруды сұрайды, бағдарлама орындайды</h4>
      <p>Модельді жауаптан бөлек әрекетке сұрау жазуға да үйреткен: «мына параметрлермен іздеуді шақыр». Модель айналасындағы бағдарлама мұндай сұрауды тауып, орындайды да, нәтижесін мәтін түрінде қайтарады. Осылай модель жаңа деректерді алады және сыртқы әлемде бірдеңені өзгертеді, бірақ өзі мәтін генераторы болып қала береді.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools data cap4" data-focus="data">
      <div class="step-kicker">4-қадам · деректер</div>
      <h4>Компания деректері іздеу арқылы келеді</h4>
      <p>Компания құжаттары промптқа толық сыймайды. Оларды бөліктерге кеседі, сұрақ бойынша сәйкес келетін бірнешеуін табады да, промптқа сұрақтың алдына қояды. Бұл тәсіл RAG (retrieval-augmented generation) деп аталады: жауап модельдің жадына ғана емес, табылған мәтінге де сүйенеді.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools data mem cap5" data-focus="mem">
      <div class="step-kicker">5-қадам · жад</div>
      <h4>Жад қадамдар мен сессияларды байланыстырады</h4>
      <p>Қысқа мерзімді жад ағымдағы тапсырманы ұстайды: не істелді, құралдар не қайтарды. Ұзақ мерзімді жад басқа жолы керек болатынды сақтайды: пайдаланушының қалаулары, өткен іске қосулардың тұжырымдары. Екеуі де соңында промптқа түседі, модельдің басқа кірісі жоқ.</p>
    </div>
    <div class="step-panel" data-on="frame io io-b llm tools data mem cap6" data-focus="frame io-b">
      <div class="step-kicker">6-қадам · агент</div>
      <h4>Тапсырма, агент, шешім</h4>
      <p>Бәрі бірге мынадай жүйе болады: оған промпт емес, тапсырма беріледі, одан жауап емес, шешім алынады. Ішінде сол баяғы LLM, бірақ ол көп рет шақырылады: қай құрал керегін шешеді, нәтижесін оқиды, қайта шешеді.</p><p>Тапсырма атомар бөліктерге бөлінеді, олардың әрқайсысын модель бұрыннан біледі: табу, оқу, есептеу, жазу. Әрі қарай мұндай жүйе қашан агент деп аталатынын талдаймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> LLM-ді бір рет шақыру промптты жауапқа айналдырады және тек оқыту мәтіндерінде болғанды біледі. Құралдар, деректерден іздеу (RAG) және жад модельге сыртқы әлемді қосады, сонда жүйенің кірісіне тапсырма беріп, шығысынан шешім алуға болады. Ішінде бұрынғыдай көп рет шақырылатын мәтін генераторы тұр.
</div>

---


## 2-бөлім. Агент деген не

<p>
  «Агент» сөзі LLM-нен бұрын пайда болған. 1990-жылдары өз тапсырмасын өзі шешетін автономды бағдарламаларды осылай атап, оларды үш бөлікпен анықтаған: қабылдау (агент ортаны бақылайды), пайымдау (шешім қабылдайды) және әрекет (ортаны өзгертеді). Бұл анықтама бүгін де жарайды: LLM-агентке бақылаулар мәтін түрінде келеді, шешімді модель жазады, әрекеттерді құралдар орындайды.
</p>

<p>
  Жақын ұғым: RPA (robotic process automation), пайымдаусыз скриптік автоматтандыру. Айырма сырттағы датчигі бар жылыту жүйесінен жақсы көрінеді. RPA ережемен жұмыс істейді: температура төмендесе, қуатты көтереді; ең үлкен мәнге жетсе, сонда ұстап тұрады. Агент бірнеше кірісті ескереді және ереже қарастырмаған нәрсені көрсе, әрекетін өзгерте алады.
</p>



### Қолмен есептейік: RPA ережесі

<p>
  Қазандық сырттағы датчиктен <span class="math-inline" data-tex="T"></span> температурасын (градуспен) алып, жылытудың <span class="math-inline" data-tex="P"></span> қуатын пайызбен мына ереже бойынша қойсын: негізі 30 %, аяздың әр градусына 3 % қосылады, бірақ 100 %-дан аспайды. Ереже бір рет жазылады, әрі қарай өзі жұмыс істейді.
</p>


<div class="worked-example">
<div class="worked-label">Үш өлшемдегі ереже бойынша қуат</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="P = \min(100,\ 30 - 3T)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="3T"></span> алдындағы минус: аязда <span class="math-inline" data-tex="T &lt; 0"></span>, сондықтан <span class="math-inline" data-tex="-3T"></span> оң сан</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -5</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-5) = 30 + 15 = 45"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -8</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-8) = 30 + 24 = 54"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -12</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-12) = 30 + 36 = 66"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">шек</div><div class="math-display worked-trace-math" data-tex="30 - 3T = 100 \;\Rightarrow\; T = -\tfrac{70}{3} \approx -23{,}3"></div><div class="worked-trace-note">осы аяздан бастап ереже әрқашан ең үлкен мәнді береді</div></div>
</div>
<p class="worked-reading">Ереже терезенің ашық екенін, түнде −20 болатынын немесе үйде ешкім жоғын білмейді. Ол бір кіріске бір формуламен жауап береді.</p>
</div>

<p>
  Ереженің орнындағы агент ауа райы болжамын, бөлмелердегі датчиктерді және тұрғындардың кестесін алып, не істеу керегін өзі шешер еді: түнгі аяз алдында үйді алдын ала жылыту немесе бос үйде жылытуды азайту. Пайымдау бір формула жетпейтін жерде керек.
</p>

<p>
  «Агент» пен «агент емес» арасында қатаң шекара жоқ, сондықтан агенттік деңгейлер шкаласы ыңғайлырақ: модельдің статикалық жауабынан (0-деңгей) автономды жүйеге (3-деңгей) дейін. Авторизация багтары туралы бір тапсырма әр деңгейде қандай болатынын қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageLevels" tabindex="0">
  <div class="stage-figure">
<svg id="lvl" viewBox="0 0 960 490" role="img" aria-label="Агенттік деңгейлер шкаласы: әр деңгей өз қадамында, соңында төртеуі де метрикамен қатар тұрады"><style>#lvl { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lvl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lvl-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lvl-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="lvl-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="lvl-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="v0" data-only="1"><g data-key="v0f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="110" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="129" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сұрақ</text><line x1="107" y1="139" x2="107" y2="170" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="172" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="191" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="201" x2="107" y2="232" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="234" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="253" font-size="12.57" fill="#111111" text-anchor="middle" font-weight="400">жауап</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">0-деңгей</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Статикалық жауап</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІЗДІҢ ТАПСЫРМАДА</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Репозиторийді көрмейді:</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">шындыққа ұқсас сан</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">айтады не бас тартады</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">адамсыз қадамдар</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">қадам жоқ</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="70" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">0</text><text x="60" y="486" font-size="12.5" fill="#111111" text-anchor="start" font-weight="700">Статикалық жауап</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Құралдар</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Пайымдау циклі</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Автономды жүйе</text></g><g data-key="v1" data-only="1"><g data-key="v1f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сұрақ</text><line x1="107" y1="125" x2="107" y2="134" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="136" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="155" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="165" x2="107" y2="174" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="176" width="160" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="107" y="195" font-size="12.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues</text><line x1="107" y1="205" x2="107" y2="214" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="216" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="235" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="245" x2="107" y2="254" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="256" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="275" font-size="12.57" fill="#111111" text-anchor="middle" font-weight="400">жауап</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">1-деңгей</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Құралдар</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІЗДІҢ ТАПСЫРМАДА</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Бір іздеу, бір жауап.</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Белгілемеден қателесті:</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">жауап қате</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">адамсыз қадамдар</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1 шақыру</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Статикалық жауап</text><circle cx="343.3" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="343.3" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="343.3" y="486" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">Құралдар</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Пайымдау циклі</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Автономды жүйе</text></g><g data-key="v2" data-only="1"><g data-key="v2f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сұрақ</text><line x1="107" y1="125" x2="107" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="17" y="150" width="180" height="106" rx="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><rect x="37" y="162" width="140" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="181" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ой</text><rect x="37" y="214" width="140" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="107" y="233" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">әрекет</text><line x1="77" y1="191" x2="77" y2="211" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><line x1="137" y1="213" x2="137" y2="193" stroke="#3576C0" stroke-width="1.4" marker-end="url(#lvl-arb)"/><text x="191" y="205" font-size="13" fill="#3576C0" text-anchor="end" font-weight="700">×N</text><line x1="107" y1="257" x2="107" y2="278" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="282" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="301" font-size="12.57" fill="#111111" text-anchor="middle" font-weight="400">жауап</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">2-деңгей</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Пайымдау циклі</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІЗДІҢ ТАПСЫРМАДА</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Іздейді, нәтижені оқиды,</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">сұрауды өзгертеді, санайды,</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">қашан жететінін өзі шешеді</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">адамсыз қадамдар</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3–10 қадам</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Статикалық жауап</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Құралдар</text><circle cx="616.6" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="616.6" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="616.6" y="486" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">Пайымдау циклі</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Автономды жүйе</text></g><g data-key="v3" data-only="1"><g data-key="v3f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">кесте</text><line x1="107" y1="125" x2="107" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="150" width="160" height="46" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><text x="107" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">2-деңгей агенті</text><line x1="107" y1="197" x2="107" y2="218" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="222" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="241" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">есеп, тикеттер</text><line x1="107" y1="251" x2="107" y2="272" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="276" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="295" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">келесі іске қосу</text><path d="M 189 290 C 211 250, 211 150, 189 110" fill="none" stroke="#3576C0" stroke-width="1.5" marker-end="url(#lvl-arb)"/></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">3-деңгей</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Автономды жүйе</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІЗДІҢ ТАПСЫРМАДА</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Кесте бойынша істейді:</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">аптасына бір рет метрика</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">есептеп, есеп жазады</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">адамсыз қадамдар</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">жүздеген қадам</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Статикалық жауап</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Құралдар</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Пайымдау циклі</text><circle cx="889.9" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="889.9" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="899.9" y="486" font-size="12.5" fill="#111111" text-anchor="end" font-weight="700">Автономды жүйе</text></g><g data-key="all" data-only="1"><rect x="26" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="133" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">0-деңгей</text><text x="133" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Статикалық жауап</text><rect x="53" y="110" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="133" y="129" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сұрақ</text><line x1="133" y1="139" x2="133" y2="170" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="53" y="172" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="133" y="191" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="133" y1="201" x2="133" y2="232" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="53" y="234" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="133" y="253" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">жауап</text><text x="42" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Репозиторийді көрмейді:</text><text x="42" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">шындыққа ұқсас сан</text><text x="42" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">айтады не бас тартады</text><rect x="250" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="357" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">1-деңгей</text><text x="357" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Құралдар</text><rect x="277" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="357" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сұрақ</text><line x1="357" y1="125" x2="357" y2="134" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="136" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="357" y="155" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="357" y1="165" x2="357" y2="174" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="176" width="160" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="357" y="195" font-size="12.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues</text><line x1="357" y1="205" x2="357" y2="214" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="216" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="357" y="235" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="357" y1="245" x2="357" y2="254" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="256" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="357" y="275" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">жауап</text><text x="266" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Бір іздеу, бір жауап.</text><text x="266" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Белгілемеден қателесті:</text><text x="266" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">жауап қате</text><rect x="474" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="581" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">2-деңгей</text><text x="581" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Пайымдау циклі</text><rect x="501" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="581" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сұрақ</text><line x1="581" y1="125" x2="581" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="491" y="150" width="180" height="106" rx="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><rect x="511" y="162" width="140" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="581" y="181" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ой</text><rect x="511" y="214" width="140" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="581" y="233" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">әрекет</text><line x1="551" y1="191" x2="551" y2="211" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><line x1="611" y1="213" x2="611" y2="193" stroke="#3576C0" stroke-width="1.4" marker-end="url(#lvl-arb)"/><text x="665" y="205" font-size="13" fill="#3576C0" text-anchor="end" font-weight="700">×N</text><line x1="581" y1="257" x2="581" y2="278" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="501" y="282" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="581" y="301" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">жауап</text><text x="490" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Іздейді, нәтижені оқиды,</text><text x="490" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">сұрауды өзгертеді, санайды,</text><text x="490" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">қашан жететінін өзі шешеді</text><rect x="698" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="805" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">3-деңгей</text><text x="805" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Автономды жүйе</text><rect x="725" y="96" width="160" height="28" rx="7" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="805" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">кесте</text><line x1="805" y1="125" x2="805" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="150" width="160" height="46" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><text x="805" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">2-деңгей агенті</text><line x1="805" y1="197" x2="805" y2="218" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="222" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="805" y="241" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">есеп, тикеттер</text><line x1="805" y1="251" x2="805" y2="272" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="276" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="805" y="295" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">келесі іске қосу</text><path d="M 887 290 C 909 250, 909 150, 887 110" fill="none" stroke="#3576C0" stroke-width="1.5" marker-end="url(#lvl-arb)"/><text x="714" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Кесте бойынша істейді:</text><text x="714" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">аптасына бір рет метрика</text><text x="714" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">есептеп, есеп жазады</text><g data-key="met"><rect x="26" y="438" width="886" height="40" rx="9" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="133" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">қадам жоқ</text><text x="357" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">1 шақыру</text><text x="581" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">3–10 қадам</text><text x="805" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">жүздеген қадам</text></g></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="v0 v0f" data-focus="v0f">
      <div class="step-kicker">1-қадам · 0-деңгей</div>
      <h4>LLM-нің статикалық жауабы</h4>
      <p>Барлық деңгейге бір тапсырма береміз: openclaw-да авторизация туралы багтар неше күнде жабылады. 0-деңгей: қаптамасыз модель. Ол репозиторийді көрмейді, сондықтан не адал бас тартады, не ештеңеге негізделмеген, шындыққа ұқсас сан айтады.</p>
    </div>
    <div class="step-panel" data-on="v1 v1f" data-focus="v1f">
      <div class="step-kicker">2-қадам · 1-деңгей</div>
      <h4>Құралды бір рет шақыру</h4>
      <p>Модельге issue іздеу құралы берілді. Ол <code>search_issues</code> шақыруын бір рет жазады, тізім алады да, соған қарап жауап береді. Мұның пайдасы бар, бірақ жолы қатаң: модель белгілемені қате болжап, іздеу бос тізім қайтарса, жауап «баг жоқ» болады, сұрауды түзететін ешкім жоқ.</p>
    </div>
    <div class="step-panel" data-on="v2 v2f" data-focus="v2f">
      <div class="step-kicker">3-қадам · 2-деңгей</div>
      <h4>Ойлар мен әрекеттер циклі</h4>
      <p>Модель циклде шақырылады: ойлады, құралды шақырды, нәтижесін оқыды, қайта ойлады. Бос тізім белгілемелерді тексеріп, іздеуді қайталауға себеп болады. Неше қадам болатыны алдын ала белгісіз: жауапқа дерек қашан жететінін модель өзі шешеді. Мұндай цикл 8-бөлімде толық талданған.</p>
    </div>
    <div class="step-panel" data-on="v3 v3f" data-focus="v3f">
      <div class="step-kicker">4-қадам · 3-деңгей</div>
      <h4>Автономды жүйе</h4>
      <p>2-деңгей циклі адамсыз іске қосылады: кесте немесе оқиға бойынша. Аптасына бір рет агент репозиторий метрикаларын есептейді, есеп жазады, күдікті багтарға тикет ашады. Адам нәтижесін оқиды, бірақ әр қадамның жанында отырмайды.</p>
    </div>
    <div class="step-panel" data-on="all met" data-focus="met">
      <div class="step-kicker">5-қадам · барлық деңгейлер</div>
      <h4>Жүйе адамсыз неше қадам жасайды</h4>
      <p>Деңгейлерді бір метрикамен салыстыру ыңғайлы: адам араласқанға дейін жүйе өзі неше қадам (немесе қанша уақыт) жұмыс істейді. 0-деңгейде қадам жоқ, 1-деңгейде бір шақыру, 2-деңгейде тапсырмаға қанша керек болса, сонша, 3-деңгейде адамның екі тексеруінің арасында жүздеген қадам.</p><p>Төменгі жолдағы сандар шамамен алынған: метрика жүйенің түрін сипаттайды, дәл мән емес.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Жүйені қай деңгейден бастап агент деп атау керегі іс жүзінде маңызды емес. Тапсырмаңызға қай деңгей керек деген сұрақ пайдалырақ. Келесі бөлім осы сұрақ туралы.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> агент ортаны қабылдайды, пайымдайды және әрекет етеді; RPA <span class="math-inline" data-tex="P = \min(100,\ 30 - 3T)"></span> сияқты қатаң ережемен әрекет етеді, пайымдамайды. Агенттік деңгей жүйенің адамсыз жасайтын қадамдар санымен өлшенеді: статикалық жауапта 0, құралы бар модельде 1 шақыру, пайымдау циклінде тапсырмаға қанша керек болса, сонша, автономды жүйеде жүздеген.
</div>

---


## 3-бөлім. Агент, workflow немесе pipeline

<p>
  Нақты жобаларда LLM-ді агентке қарағанда workflow ішіне жиірек кіріктіреді. Workflow не алғымыз келетіні де, оны қалай алатынымыз да белгілі болғанда жарайды: қадамдар алдын ала граф түрінде сызылған, LLM жеке түйіндерде тұрады (өтінімді жіктеу, жауап жазу). Агент не алғымыз келетіні белгілі, ал оны қалай істеу алдын ала әрдайым түсінікті бола бермегенде керек. Жүйенің төрт түрі келесі қадамды кім таңдайтынымен және бәрі қашан аяқталатынымен ерекшеленеді:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>түрі</th><th>келесі қадамды кім таңдайды</th><th>қашан тоқтайды</th></tr>
  <tr><td>чатбот</td><td>пайдаланушы</td><td>сессияның соңы</td></tr>
  <tr><td>pipeline</td><td>ешкім: қадамдардың тұрақты тізімі</td><td>тізімнің соңы</td></tr>
  <tr><td>workflow</td><td>граф түйініндегі шарт</td><td>графтың соңы</td></tr>
  <tr><td>agent</td><td>әр қадамда LLM</td><td>ережелер: бюджет, сапа</td></tr>
</table></div>

<p>
  Осыдан агент керек пе, жоқ па дегенді шешетін үш сұрақ шығады. Қадамдардың ретін алдын ала сипаттауға бола ма? Болса, агент керек емес: pipeline немесе workflow жетеді. Келесі қадам алдыңғысының нәтижесіне болжап болмайтындай тәуелді ме? Тәуелді болса, бұл агентке арналған тапсырма. Түсінікті тоқтау шарты бар ма? Ол болмаса, агент бюджет біткенше жұмыс істей береді.
</p>


<div class="sv-live" id="decLive">
  <div class="sv-live-head"><strong>Интерактив: агент пе, жоқ па?</strong>
    <p>Тапсырманы таңдаңыз немесе үш сұраққа өзіңіз жауап беріңіз. Мәселені шешкен сұрақ жақтаумен, сәйкес жүйе түрі бар кесте жолы көкпен белгіленеді.</p></div>
  <div class="sv-btns" id="decTasks" style="margin-top:14px"></div>
  <div id="decQs" style="margin-top:10px"><div class="ag-q" data-q="0"><span>1. Қадамдардың ретін алдын ала сипаттауға бола ма?</span><span class="ag-seg"><button type="button" data-v="1">иә</button><button type="button" data-v="0">жоқ</button></span></div><div class="ag-q" data-q="1"><span>2. Келесі қадам алдыңғысының нәтижесіне болжап болмайтындай тәуелді ме?</span><span class="ag-seg"><button type="button" data-v="1">иә</button><button type="button" data-v="0">жоқ</button></span></div><div class="ag-q" data-q="2"><span>3. Түсінікті тоқтау шарты бар ма?</span><span class="ag-seg"><button type="button" data-v="1">иә</button><button type="button" data-v="0">жоқ</button></span></div></div>
  <div class="ag-verdict" id="decVerdict"></div>
  <div class="dt-table" style="margin:0"><table class="ag-tab"><tr><th>түрі</th><th>жұмыс принципі</th><th>қашан тоқтайды</th></tr><tr data-t="chat"><td>Чатбот</td><td>Ағынды пайдаланушы жүргізеді</td><td>Сессияның соңы</td></tr><tr data-t="pipe"><td>Pipeline</td><td>Қадамдардың тұрақты тізімі</td><td>Тізімнің соңы</td></tr><tr data-t="flow"><td>Workflow</td><td>Шарттары бар граф</td><td>Графтың соңы</td></tr><tr data-t="agent"><td>Agent</td><td>Әр қадамда әрекетті LLM таңдайды</td><td>Ережелер: бюджет, сапа</td></tr></table></div>
</div>
<script>
(function () {
  var root = document.getElementById('decLive'); if (!root) return;
  var T = [["Студенттің лекция бойынша сұрағына жауап беру", [1, 0, 1], "chat", "Бір сұрақ, бір жауап; келесі сұрақты адам қояды."], ["Күн сайын таңертең сатылымды шығарып, чатқа есеп жіберу", [1, 0, 1], "pipe", "Қадамдар әрқашан бірдей және бірінен соң бірі жүреді: шығару, есептеу, жіберу."], ["Келген өтінімді өңдеу: түрін анықтап, керекті бөлімге беру", [1, 0, 1], "flow", "Реті белгілі, бірақ тармақтары бар: өтінімнің түрі графтың тармағын таңдайды. «Түрін анықтау» түйініне LLM қоюға болады."], ["Репозиторийдегі тест неге құлайтынын табу", [0, 1, 1], "agent", "Әрі қарай нені оқу керегі алдыңғы файлдан не табылғанына байланысты. Тоқтау сәті түсінікті: тест өтеді."], ["openclaw репозиторийін зерттеу: жиі кездесетін мәселелер және авторизация багтарының жабылу уақыты", [0, 1, 1], "agent", "Мақаланың ортақ тапсырмасы: нені іздеу керегі жолда анықталады, екі сан да табылғанда тоқтайды."], ["Код мінсіз болғанша оны жақсарта беру", [0, 1, 0], "bad", "«Мінсіз» дегенді кодпен немесе тестпен тексеруге болмайды."]];
  var cur = 4, ans = T[4][1].slice();
  var tasks = document.getElementById('decTasks');
  T.forEach(function (x, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = x[0];
    b.addEventListener('click', function () { cur = i; ans = x[1].slice(); draw(); }); tasks.appendChild(b); });
  root.querySelectorAll('.ag-q').forEach(function (row) { var q = +row.getAttribute('data-q');
    row.querySelectorAll('button').forEach(function (b) { b.addEventListener('click', function () { ans[q] = +b.getAttribute('data-v'); cur = -1; draw(); }); }); });
  function decide(a) {
    if (a[0]) return ['no', 0, null, 'Агент емес', 'Қадамдардың реті алдын ала белгілі. Тұрақты тізім (pipeline) немесе шарттары бар граф (workflow) жетеді; LLM-ді жеке қадамдардың ішіне қоюға болады.'];
    if (!a[1]) return ['no', 1, 'chat', 'Агент емес болуы ықтимал', 'Қадамдарды алдын ала жазып шығу мүмкін емес, бірақ олар нәтижелерге де тәуелді емес. Әдетте бұл ағынды адам жүргізеді дегенді білдіреді: чатбот жетеді.'];
    if (!a[2]) return ['bad', 2, null, 'Тоқтау шарты жоқ агент', 'Қадамдар нәтижелерге тәуелді, бірақ қашан аяқтау керегі түсініксіз. Мұндай цикл бюджет біткенше айналады. Алдымен сәттілікті қалай тексеретініңізді тұжырымдаңыз.'];
    return ['ok', 2, 'agent', 'Агент', 'Қадамдарды алдын ала жазып шығу мүмкін емес, әрқайсысы алдыңғы нәтижеге тәуелді, ал тоқтау сәті тексеріледі. Бұл агенттік циклге арналған тапсырма.'];
  }
  var NAME = {chat: 'Агент емес: чатбот', pipe: 'Агент емес: pipeline', flow: 'Агент емес: workflow'};
  function draw() {
    Array.prototype.forEach.call(tasks.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    var d = decide(ans);
    root.querySelectorAll('.ag-q').forEach(function (row, i) { row.classList.toggle('is-dec', i === d[1]);
      row.querySelectorAll('button').forEach(function (b) { b.classList.toggle('is-on', +b.getAttribute('data-v') === ans[i]); }); });
    var type = cur >= 0 ? T[cur][2] : d[2];
    var title = (cur >= 0 && NAME[type]) ? NAME[type] : d[3];
    var v = document.getElementById('decVerdict'); v.className = 'ag-verdict ' + d[0];
    v.innerHTML = '<b>' + title + '</b>' + d[4] + (cur >= 0 ? ' ' + T[cur][3] : '');
    root.querySelectorAll('tr[data-t]').forEach(function (tr) { tr.classList.toggle('is-hit', tr.getAttribute('data-t') === type); });
  }
  draw();
})();
</script>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қадамдардың ретін алдын ала сипаттау мүмкін болмаса, келесі қадам алдыңғысының нәтижесіне тәуелді болса және тексерілетін тоқтау шарты болса, агентті қолдану орынды. Реті белгілі болса, түйіндерінде LLM тұрған pipeline немесе workflow сенімдірек әрі арзанырақ.
</div>

---


## 4-бөлім. Агент анатомиясы

<p>
  Агент модель айналасындағы бірнеше бөліктен тұратын жүйе болып құрылған. Мұндай схема эталон агент деп аталады: ортада LLM, құралдар, жад және жоспарлауды қамтитын әрекеттер. Агенттің сыртында ол әрекеттесетін орта бар. Бөліктер схемаға қалай жиналатынын және біздің тапсырмада қандай болатынын қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageAnatomy" tabindex="0">
  <div class="stage-figure">
<svg id="ana" viewBox="0 0 960 430" role="img" aria-label="Эталон агент: LLM, құралдар, жад, әрекеттер және орта"><style>#ana { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ana-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ana-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ana-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ana-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ana-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="20" y="20" width="620" height="385" rx="14" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="6 5"/><text x="40" y="46" font-size="14" fill="#5E5850" text-anchor="start" font-weight="700" letter-spacing="2">АГЕНТ</text></g><g data-key="llm"><rect x="220" y="50" width="220" height="70" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="330" y="82" font-size="22" fill="#111111" text-anchor="middle" font-weight="700">LLM</text><text x="330" y="103" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">мәтін оқиды, мәтін жазады</text></g><g data-key="tools"><path d="M 262 122 L 182 166" stroke="#5E5850" stroke-width="1.6" marker-start="url(#ana-arw)" marker-end="url(#ana-arw)"/><rect x="40" y="170" width="250" height="120" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="165" y="196" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Құралдар</text><g data-key="tools-gen" data-only="1"><text x="165" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">веб-іздеу, дерекқор</text><text x="165" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">өз API, бөтен API</text><text x="165" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">консоль, файлдар, код</text></g><g data-key="tools-ex" data-only="1"><text x="165" y="228" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">list_labels()</text><text x="165" y="254" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(…)</text><text x="165" y="280" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(код)</text></g></g><g data-key="mem"><path d="M 398 122 L 478 166" stroke="#5E5850" stroke-width="1.6" marker-start="url(#ana-arw)" marker-end="url(#ana-arw)"/><rect x="370" y="170" width="250" height="120" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="495" y="196" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Жад</text><g data-key="mem-gen" data-only="1"><text x="495" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">қысқа мерзімді: контекст</text><text x="495" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ұзақ мерзімді: білім,</text><text x="495" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">қалаулар, тәжірибе</text></g><g data-key="mem-ex" data-only="1"><text x="495" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">тапсырма қадамдары</text><text x="495" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">өткен жолғы жазба:</text><text x="495" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">«authentication» белгілемесі</text></g></g><g data-key="act"><line x1="330" y1="122" x2="330" y2="316" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ana-arw)"/><rect x="220" y="320" width="220" height="70" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="330" y="348" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Әрекеттер</text><g data-key="act-gen" data-only="1"><text x="330" y="372" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">жоспар, шешім, бейімделу</text></g><g data-key="act-ex" data-only="1"><text x="330" y="372" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">GitHub-қа сұрау, есептеу</text></g></g><g data-key="env"><rect x="700" y="50" width="240" height="340" rx="12" fill="#FBFAF7" stroke="#8A8A95" stroke-width="1.3" stroke-dasharray="5 4"/><text x="820" y="80" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Орта</text><line x1="698" y1="85" x2="444" y2="85" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ana-arb)"/><text x="570" y="76" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="400">бақылау</text><line x1="442" y1="355" x2="696" y2="355" stroke="#C30B0A" stroke-width="1.8" marker-end="url(#ana-arr)"/><text x="570" y="346" font-size="13" fill="#C30B0A" text-anchor="middle" font-weight="400">әрекет</text><g data-key="env-gen" data-only="1"><text x="820" y="130" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">агент жұмыс істейтін</text><text x="820" y="154" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">нәрсенің бәрі: файл,</text><text x="820" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">сайт, дерекқор, адам</text><text x="820" y="300" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">кері байланыс:</text><text x="820" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">мақсатқа</text><text x="820" y="344" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">жақындадық па</text></g><g data-key="env-ex" data-only="1"><text x="820" y="130" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">openclaw репозиторийі:</text><text x="820" y="154" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">issue, белгілеме, ашылу</text><text x="820" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">және жабылу күндері</text><text x="820" y="300" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">кері байланыс:</text><text x="820" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">5 issue табылды,</text><text x="820" y="344" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">сан есептелді</text></g></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame llm tools-gen mem-gen act-gen env-gen" data-focus="llm">
      <div class="step-kicker">1-қадам · өзек</div>
      <h4>LLM мәтін оқиды және мәтін жазады</h4>
      <p>Агенттің ортасында GPT мен декодтау туралы мақалалардағы сол модель тұр: контекст бойынша келесі токенді береді. Өздігінен ол файлдарды көрмейді, интернетке шықпайды және өткен әңгімені есте сақтамайды. Тапсырма туралы білетінінің бәрі контекстінде жатуы керек.</p><p>Схеманың қалған төрт бөлігі кірістегі және шығыстағы осы мәтін сыртқы әлеммен жұмысқа айналуы үшін керек.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools tools-gen mem-gen act-gen env-gen" data-focus="tools">
      <div class="step-kicker">2-қадам · құралдар</div>
      <h4>Құралдар: модель шақыруды сұрайтын функциялар</h4>
      <p>Құрал атымен, мақсатымен және параметрлерімен сипатталады. Модель «search_issues құралын X белгілемесімен шақыр» деген сияқты мәтін жазады, модель айналасындағы бағдарлама шақыруды орындап, нәтижесін мәтін түрінде қайтарады. Кірісі мен шығысы түсінікті кез келген нәрсе құрал бола алады: веб-іздеу, дерекқорға сұрау, өз немесе бөтен API, оқшауланған ортадағы консоль.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem tools-gen mem-gen act-gen env-gen" data-focus="mem">
      <div class="step-kicker">3-қадам · жад</div>
      <h4>Жад: қысқа мерзімдісі контексте, ұзақ мерзімдісі сыртта</h4>
      <p>Қысқа мерзімді жад контекстке тең: тапсырма, өткен қадамдар, құралдардың нәтижелері. Контекст терезесі шектеулі, ұзақ тапсырма ерте ме, кеш пе оған сыймай қалады (6-бөлім). Ұзақ мерзімді жад модельден тыс, файлда немесе дерекқорда жатады және контекстке іздеу арқылы жүктеледі.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act tools-gen mem-gen act-gen env-gen" data-focus="act">
      <div class="step-kicker">4-қадам · әрекеттер</div>
      <h4>Әрекеттер: жоспар, шешім, орындау, бейімделу</h4>
      <p>Әр қадамда модель әрі қарай не істеу керегін шешеді: жоспар құру немесе түзету, құралды шақыру, пайдаланушыға жауап беру. Бейімделу деген кері байланыстан кейін әрекетті өзгерту: құрал бос тізім қайтарса, сұрауды қайта жазу керек.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act env tools-gen mem-gen act-gen env-gen" data-focus="env">
      <div class="step-kicker">5-қадам · орта</div>
      <h4>Орта әрекеттерге бақылаулармен жауап береді</h4>
      <p>Ортаға агент жұмыс істейтін нәрсенің бәрі кіреді. Агент әрекет жасайды, орта өзгереді немесе жауап береді, жауап контекстке бақылау болып келеді, содан мақсатқа жақындаған-жақындамағаны көрінеді.</p><p>Нығайту арқылы оқытуда (reinforcement learning) бұл үшеуі observation, action және reward деп аталады. LLM-агентте reward әдетте сан емес, тексеру: тесттер өтті, жауап табылды.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act env tools-ex mem-ex act-ex env-ex" data-focus="tools-ex mem-ex act-ex env-ex">
      <div class="step-kicker">6-қадам · тапсырмада</div>
      <h4>Авторизация багтары туралы сұрақтағы сол бес бөлік</h4>
      <p>Тапсырма: openclaw-да авторизация туралы багтар орташа есеппен неше күнде жабылады. Құралдар: <code>list_labels</code>, <code>search_issues</code>, <code>python</code>. Орта: issue-лары мен күндері бар репозиторий. Жад: осы тапсырма қадамдарының тарихы және белгілеме қалай аталатыны туралы өткен іске қосудан қалған жазба.</p><p>Тіктөртбұрыштардың ішіндегі жазулар ауысты, ал схема сол күйі қалды. Эталон агент деген осы: бөліктер жиыны тапсырмаға тәуелді емес, тек олардың мазмұны өзгереді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> агент LLM-нен, құралдардан, жадтан және әрекеттерден тұрады және ортамен «бақылау, әрекет, кері байланыс» циклімен әрекеттеседі. Бөліктер жиыны кез келген тапсырмада бірдей: бізде құралдар <code>list_labels</code>, <code>search_issues</code>, <code>python</code>, орта репозиторий, жад қадамдар тарихы мен белгілеменің атын сақтайды.
</div>

---


## 5-бөлім. Модель құралды қалай шақырады

<p>
  Мәтін генераторы HTTP-сұрауды қалай жібереді деген сұрақ жаңадан бастаушыны әдетте шатастырады. Ол оны өзі жібермейді: модель шақыруды сипаттайтын мәтін жазады, ал шақыруды модель айналасындағы кәдімгі бағдарлама орындайды. <code>search_issues</code> құралын бір рет шақыруды қадам-қадаммен қарайық: кім не жазады және соңында модельдің контекстінде не болады.
</p>


<div class="stage" id="stageCall" tabindex="0">
  <div class="stage-figure">
<svg id="cal" viewBox="0 0 960 520" role="img" aria-label="Құралды бір рет шақыру: модель шақыру мәтінін жазады, бағдарлама оны тексеріп, орындайды, нәтиже контекстке қайтады"><style>#cal { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="cal-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cal-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cal-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="cal-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="cal-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="lanes"><rect x="50" y="16" width="200" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="150" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Модель</text><text x="150" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM</text><line x1="150" y1="74" x2="150" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="lanes"><rect x="380" y="16" width="200" height="56" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="480" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Бағдарлама</text><text x="480" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">harness</text><line x1="480" y1="74" x2="480" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="lanes"><rect x="710" y="16" width="200" height="56" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="810" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">GitHub API</text><text x="810" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">орта</text><line x1="810" y1="74" x2="810" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="a1"><line x1="476" y1="98" x2="154" y2="98" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="315" y="90" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">құрал сипаттамалары мен тапсырма</text></g><g data-key="a2"><line x1="154" y1="140" x2="476" y2="140" stroke="#3576C0" stroke-width="1.8" marker-end="url(#cal-arb)"/><text x="315" y="132" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">шақыруы бар мәтін</text></g><g data-key="a3"><line x1="484" y1="182" x2="806" y2="182" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="645" y="174" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">HTTP-сұрау</text></g><g data-key="a4"><line x1="806" y1="224" x2="484" y2="224" stroke="#8F7406" stroke-width="1.8" marker-end="url(#cal-ary)"/><text x="645" y="216" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">JSON: 5 issues</text></g><g data-key="a5"><line x1="476" y1="266" x2="154" y2="266" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="315" y="258" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">контекстегі tool хабарламасы</text></g><g data-key="panel"><rect x="30" y="316" width="900" height="190" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЖҮЙЕЛІК ХАБАРЛАМАДАҒЫ ҚҰРАЛ СИПАТТАМАСЫ</text><text x="50" y="374" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;search_issues&quot;,</text><text x="50" y="400" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;description&quot;: &quot;Белгілеме бойынша issue іздеу&quot;,</text><text x="50" y="426" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;parameters&quot;: {&quot;label&quot;: &quot;жол: белгілеме аты&quot;,</text><text x="50" y="452" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">                &quot;state&quot;: &quot;open немесе closed&quot;}}</text></g><g data-key="p2" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ЖАУАБЫ</text><text x="50" y="374" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;tool&quot;: &quot;search_issues&quot;,</text><text x="50" y="400" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;args&quot;: {&quot;label&quot;: &quot;authentication&quot;,</text><text x="50" y="426" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">          &quot;state&quot;: &quot;closed&quot;}}</text><text x="560" y="374" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">Кәдімгі мәтін, оны модель</text><text x="560" y="398" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">кез келген басқа жауап сияқты</text><text x="560" y="422" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">токен-токенмен жазды.</text></g><g data-key="p3" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТЕКСЕРУ ЖӘНЕ ОРЫНДАУ</text><text x="50" y="374" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ search_issues құралы тізімде бар</text><text x="50" y="399" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ label: жол</text><text x="50" y="424" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ state: open, closed мәндерінің бірі</text><text x="50" y="470" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">GET /repos/openclaw/openclaw/issues?labels=authentication&amp;state=closed</text></g><g data-key="p4" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">GITHUB ЖАУАБЫ (ҚЫСҚАРТЫЛҒАН)</text><text x="50" y="374" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">[{&quot;number&quot;: 101, &quot;created_at&quot;: &quot;2026-03-03&quot;, &quot;closed_at&quot;: &quot;2026-03-05&quot;, …},</text><text x="50" y="400" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> {&quot;number&quot;: 118, &quot;created_at&quot;: &quot;2026-03-10&quot;, &quot;closed_at&quot;: &quot;2026-03-19&quot;, …},</text><text x="50" y="426" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> … тағы 3 issue …]</text><text x="50" y="470" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">API-дің толық жауабы ондаған есе ұзын: мәтін, автор, сілтеме. Бағдарлама керекті өрістерді қалдырады.</text></g><g data-key="p5" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬДІ КЕЛЕСІ ШАҚЫРУ АЛДЫНДАҒЫ КОНТЕКСТ</text><text x="50" y="374" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">system:    рөл, құрал сипаттамалары</text><text x="50" y="400" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">user:      тапсырма</text><text x="50" y="426" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, …}</text><text x="50" y="452" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool:      5 issue: нөмірі, ашылды, жабылды</text></g><g data-key="p6" data-only="1"><text x="50" y="342" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ҚАТЕ ДЕ БАҚЫЛАУ</text><text x="50" y="374" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, &quot;args&quot;: {&quot;label&quot;: &quot;auth&quot;, &quot;state&quot;: &quot;done&quot;}}</text><text x="50" y="404" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool:      қате: state мәні open немесе closed болуы керек</text><text x="50" y="434" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, &quot;args&quot;: {&quot;label&quot;: &quot;auth&quot;, &quot;state&quot;: &quot;closed&quot;}}</text><text x="50" y="478" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">Бағдарлама құламайды, қатенің мәтінін модельге қайтарады. Келесі қадамда модель шақыруды түзетеді.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lanes a1 panel p1" data-focus="a1">
      <div class="step-kicker">1-қадам · сипаттама</div>
      <h4>Бағдарлама модельге құралдар туралы айтады</h4>
      <p>Қатысушы үшеу: модель, оның айналасындағы бағдарлама (оны қаптама, harness деп атайды) және сыртқы жүйе, мұнда GitHub API. Модель тек бағдарламамен сөйлеседі.</p><p>Бірінші шақыру алдында бағдарлама жүйелік хабарламаға әр құралдың сипаттамасын салады: аты, не істейтіні және қандай параметрлері бар. Сипаттама форматы JSON: жүйелі жақшадағы «кілт: мән» жұптарынан тұратын мәтін. Модель мұндай құрал бар екенін осы сипаттамадан біледі.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 panel p2" data-focus="a2">
      <div class="step-kicker">2-қадам · шақыру</div>
      <h4>Модель шақыру мәтінімен жауап береді</h4>
      <p>Модель батырма баса алмайды және сұрау жібере алмайды. Ол жауап жазады, ал бұл жауап құралдың аты мен аргументтері бар JSON болып шығады. Қазіргі модельдерді мұндай шақыруларды жазуға арнайы қосымша оқытады, ал провайдерлердің API-і оларды бөлек өрісте береді, бірақ бұл бәрібір генерацияланған мәтін.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 panel p3" data-focus="a3">
      <div class="step-kicker">3-қадам · орындау</div>
      <h4>Бағдарлама шақыруды тексеріп, орындайды</h4>
      <p>Бағдарлама JSON-ды талдайды, құралдың бар екенін және аргументтердің түрі дұрыс екенін тексереді, содан кейін ғана GitHub-қа нақты HTTP-сұрау жібереді. Рұқсаттар да осы жерде тексеріледі: модельге нені шақыруға болатынын, нені болмайтынын (мысалы, репозиторийлерді жоюға) бағдарлама шешеді.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 panel p4" data-focus="a4">
      <div class="step-kicker">4-қадам · нәтиже</div>
      <h4>Сыртқы жүйе жауап береді</h4>
      <p>GitHub issue-лар тізімі бар JSON қайтарады. API жауабында әр issue бірнеше килобайт алады: тақырып, мәтін, автор, сілтемелер. Жақсы құрал модельге тек керекті өрістерді береді, әйтпесе бес issue контекстің мыңдаған токенін жеп қояды.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 a5 panel p5" data-focus="a5">
      <div class="step-kicker">5-қадам · контекстке</div>
      <h4>Нәтиже контекстегі хабарламаға айналады</h4>
      <p>Бағдарлама нәтижені контекстке <code>tool</code> рөлі бар хабарлама етіп қосып жазады да, модельді қайта шақырады. Модель бүкіл контексті, соның ішінде өз шақыруы мен оның нәтижесін қайтадан оқып, әрі қарай не істеу керегін шешеді.</p><p>Агенттің бір қадамы осылай тұйықталады: модельден шақыру мәтіні, бағдарламаның орындауы, кері қарай нәтиже мәтіні.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 a5 panel p6" data-focus="p6">
      <div class="step-kicker">6-қадам · қате</div>
      <h4>Қате шақыру агентті бұзбайды</h4>
      <p>Модель қателесуі мүмкін: параметрді шатастырады, жоқ мән ойлап табады. Бағдарлама мұндай қатеден құласа, агент тоқтап қалады. Сондықтан қате модельге сол <code>tool</code> хабарламасымен қайтарылады: «state мәні open немесе closed болуы керек». Модель оны оқып, келесі қадамда түзетілген шақыруды жазады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Рөлдерді кестеге жинайық: төрт өрістің тек біреуін модель жазады.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>өріс</th><th>кім жазады</th><th>бұл не</th></tr>
  <tr><td><code>name</code>, <code>description</code>, <code>parameters</code></td><td>әзірлеуші</td><td>құрал сипаттамасы: аты, мақсаты, түрлері көрсетілген параметрлері; жүйелік хабарламада жатады</td></tr>
  <tr><td><code>tool</code>, <code>args</code></td><td>модель</td><td>шақыру мәтіні: қай құрал және параметрлердің қандай мәндерімен</td></tr>
  <tr><td>тексеру, HTTP-сұрау</td><td>бағдарлама</td><td>шақыруды талдайды, түрлері мен рұқсаттарын тексереді, нақты сұрауды орындайды</td></tr>
  <tr><td><code>tool</code> хабарламасы</td><td>бағдарлама</td><td>модельді келесі шақыру үшін контекстке қосып жазылған нәтиже немесе қате мәтіні</td></tr>
</table></div>

<div class="callout-blue">
<p><b>Анықтама: JSON және API</b></p>
<p>JSON (JavaScript Object Notation) деректерді мәтінмен жазады: жүйелі жақшада <code>"кілт": мән</code> жұптары, квадрат жақшада тізімдер. Оны модель жазуға да, бағдарлама оқуға да бірдей оңай, сондықтан құрал сипаттамалары, шақырулар және GitHub жауаптары JSON-мен жазылған. API (application programming interface) деген бағдарлама сервиске жібере алатын сұраулар жиыны: GitHub-та «репозиторийдің мына белгілемесі бар issue-ларын бер» деген сұрау бар.</p>
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> құрал жүйелік хабарламада атымен, мақсатымен және параметрлерімен сипатталған; модель аты мен аргументтері бар JSON жазады; бағдарлама шақыруды тексеріп, орындайды да, нәтижесін контекстке <code>tool</code> хабарламасымен қосып жазады. Қате де модельге мәтін болып қайтады, келесі қадамда ол шақыруды түзетеді.
</div>

---


## 6-бөлім. Жад

<p>
  Модельде әдеттегі мағынадағы жад жоқ: шақырулар арасында ол ештеңе сақтамайды. Агенттің «есінде» тұрғанның бәрі екі жерде жатыр. Қысқа мерзімді жад контекстке тең: жүйелік хабарлама, тапсырма, барлық өткен ойлар, шақырулар және бақылаулар. Бағдарлама оларды әр шақыруда модельге толық жібереді. Ұзақ мерзімді жад сыртта, файлда немесе дерекқорда жатады: жоба туралы білім, пайдаланушының қалаулары, өткен іске қосулардың тұжырымдары. Ол контекстке бағдарлама салғанда ғана түседі.
</p>

<p>
  Қысқа мерзімді жадтың шегі бар: модельдің контекст терезесі. Агенттің әр қадамы оны толтырады, ұзақ тапсырма ерте ме, кеш пе терезеге сыймай қалады. Контекст қалай толатынын, терезе біткенде не істеу керегін және ұзақ мерзімді жад қайда сақталатынын қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageMemory" tabindex="0">
  <div class="stage-figure">
<svg id="mem" viewBox="0 0 960 470" role="img" aria-label="Агент контексті токендер жолағы ретінде: қадамдар бойынша өсуі, терезенің толып кетуі және оны босатудың үш тәсілі"><style>#mem { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="mem-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="mem-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="mem-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="mem-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="mem-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="axis"><line x1="40" y1="138" x2="852" y2="138" stroke="#B8B2A6" stroke-width="1"/><line x1="40" y1="134" x2="40" y2="142" stroke="#5E5850" stroke-width="1"/><text x="40" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="230" y1="134" x2="230" y2="142" stroke="#5E5850" stroke-width="1"/><text x="230" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">2 000</text><line x1="420" y1="134" x2="420" y2="142" stroke="#5E5850" stroke-width="1"/><text x="420" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">4 000</text><line x1="610" y1="134" x2="610" y2="142" stroke="#5E5850" stroke-width="1"/><text x="610" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">6 000</text><line x1="800" y1="134" x2="800" y2="142" stroke="#5E5850" stroke-width="1"/><text x="800" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">8 000</text><line x1="800" y1="52" x2="800" y2="142" stroke="#111111" stroke-width="2" stroke-dasharray="6 4"/><text x="800" y="46" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">терезе 8 000 токен</text><text x="40" y="46" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">модель осы қадамда оқитын контекст</text></g><g data-key="b1" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="133.5" y="74" width="666.5" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="466.75" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">бос орын</text></g><g data-key="b2" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="600.95" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="499.52" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">бос орын</text></g><g data-key="b3" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="789" y="74" width="11" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/></g><g data-key="b4" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="789" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="797.55" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="826.05" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="800" y="70" width="56.55" height="64" rx="4" fill="none" stroke="#C30B0A" stroke-width="2.4"/><text x="862.55" y="107" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">сыймайды</text></g><g data-key="b5" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="789" y="74" width="11" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="852" y="176" font-size="12.5" fill="#9C0908" text-anchor="end" font-weight="700">1-қадам тасталды</text></g><g data-key="b6" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="133.5" y="74" width="12.75" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="141.75" y="176" font-size="12" fill="#5F9420" text-anchor="middle" font-weight="700">конспект</text><rect x="147.75" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="156.3" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="184.8" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="213.3" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="221.85" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="250.35" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="278.85" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="287.4" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="315.9" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="344.4" y="74" width="455.6" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="572.2" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">бос орын</text></g><g data-key="b7" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жүйе</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.3"/><text x="129.5" y="176" font-size="12" fill="#9C0908" text-anchor="middle" font-weight="700">жазба</text><rect x="133.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="137.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">тапсырма</text><rect x="141.5" y="74" width="658.5" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="470.75" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">бос орын</text></g><g data-key="formula"><rect x="40" y="214" width="270" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="58" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҚЫСҚА МЕРЗІМДІ ЖАД</text><foreignObject x="50" y="252" width="250" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span></span></div></foreignObject><rect x="58" y="305" width="18" height="18" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="86" y="319" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">жүйе: рөл, құралдар</text><rect x="58" y="335" width="18" height="18" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="86" y="349" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">пайдаланушы тапсырмасы</text><rect x="58" y="365" width="18" height="18" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="86" y="379" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">ой мен шақыру</text><rect x="58" y="395" width="18" height="18" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="86" y="409" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">бақылау (қадам нөмірі)</text></g><g data-key="opts"><rect x="330" y="214" width="300" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="348" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТЕРЕЗЕ БІТКЕНДЕ</text></g><g data-key="opt1"><text x="348" y="270" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">1. ештеңе істемеу</text><text x="366" y="291" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">сұрау терезеден ұзын,</text><text x="366" y="309" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">API қате қайтарады</text></g><g data-key="opt2"><text x="348" y="330" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">2. ескі қадамды алып тастау</text><text x="366" y="351" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">жүйе мен тапсырма</text><text x="366" y="369" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">бекітілген</text></g><g data-key="opt3"><text x="348" y="390" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">3. конспектке сығу</text><text x="366" y="411" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">ескі қадам фактілері</text><text x="366" y="429" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">бірнеше жолда</text></g><g data-key="ltm"><rect x="650" y="214" width="270" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="668" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҰЗАҚ МЕРЗІМДІ ЖАД</text><rect x="668" y="258" width="234" height="96" rx="8" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><text x="682" y="280" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">notes.md</text><text x="682" y="306" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">авторизация белгілемесі:</text><text x="682" y="326" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">authentication</text><text x="668" y="386" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">модельден тыс файл; жаңа</text><text x="668" y="405" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">іске қосуда мәтіні жүйелік</text><text x="668" y="424" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">хабарламаға салынады</text></g><g data-key="ltm-up" data-only="1"><path d="M 890 256 L 890 172 L 162 172" fill="none" stroke="#C30B0A" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#mem-arr)"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axis b1 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">1-қадам · бастау</div>
      <h4>Бірінші қадам алдында терезеде жүйе мен тапсырма бар</h4>
      <p>Жолақ модель келесі шақыруда оқитын нәрсенің бәрін токенмен көрсетеді. Бірінші қадам алдында онда жүйелік хабарлама (рөл және құрал сипаттамалары, 900 токен) мен тапсырма (60) тұр. Бірге <span class="math-inline" data-tex="c_0 = 900 + 60 = 960"></span> токен, терезе 8 000: ол бос дерлік.</p><p>Төменгі панельдер әзірге күңгірт: өсу формуласы, босату тәсілдері және ұзақ мерзімді жад келесі қадамдарда керек болады.</p>
    </div>
    <div class="step-panel" data-on="axis b2 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">2-қадам · бір қадам</div>
      <h4>Әр қадам ой мен бақылауды қосып жазады</h4>
      <p>Агент қадамы контексте екі бөлік қалдырады: құралды шақыруы бар ой (90 токен, жасыл) және бақылау (600, сары). Бірге <span class="math-inline" data-tex="\Delta = 90 + 600 = 690"></span>. Бірінші қадамнан кейін <span class="math-inline" data-tex="c_1 = 960 + 690 = 1 650"></span>.</p><p>Ештеңе өздігінен жойылмайды: екінші қадамда модель жүйені, тапсырманы және бірінші қадамды қайтадан толық оқиды.</p>
    </div>
    <div class="step-panel" data-on="axis b3 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">3-қадам · 10 қадам</div>
      <h4>Он қадам әлі сыяды</h4>
      <p><span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span> формуласы бойынша: <span class="math-inline" data-tex="c_{10} = 960 + 10\cdot690 = 7 860"></span>. Терезенің шегіне дейін 140 токен қалды, бұл бір қадамнан аз.</p>
    </div>
    <div class="step-panel" data-on="axis b4 formula opts opt1 opt2 opt3 ltm" data-focus="opt1">
      <div class="step-kicker">4-қадам · толып кету</div>
      <h4>Он бірінші қадам сыймайды</h4>
      <p><span class="math-inline" data-tex="c_{11} = 960 + 11\cdot690 = 8 550 > 8 000"></span>. Қызыл жақтау терезенің үзік сызығынан шығып тұр. Ештеңе істемесек, API мұндай сұрауды қабылдамайды, агент тапсырманың ортасында қатемен тоқтайды. Демек, контекстің бір бөлігін алып тастауға тура келеді.</p>
    </div>
    <div class="step-panel" data-on="axis b5 formula opts opt1 opt2 opt3 ltm" data-focus="opt2">
      <div class="step-kicker">5-қадам · алып тастау</div>
      <h4>Ең ескі қадамды алып тастау, тапсырманы қалдыру</h4>
      <p>Бірінші тәсіл: жүйелік хабарлама мен тапсырманы бекітіп, ең ескі қадамдарды алып тастау. 1-қадамсыз терезеде қайтадан 7 860 токен.</p><p>Басын міндетті түрде бекіту керек. Басынан бастап қатарынан кесе берсе, алдымен құрал сипаттамалары, содан кейін тапсырма кетеді: агент не істеп жатқанын білмей жұмысын жалғастыра береді. Мұны төмендегі виджеттің «ең ескісін кесу» нұсқасынан көресіз.</p>
    </div>
    <div class="step-panel" data-on="axis b6 formula opts opt1 opt2 opt3 ltm" data-focus="opt3">
      <div class="step-kicker">6-қадам · сығу</div>
      <h4>Ескі қадамдарды конспектке сығу</h4>
      <p>Екінші тәсіл: модельден 1–8-қадамдарды қысқаша баяндауды сұрап, оларды 150 токендік конспектпен алмастыру: «5 issue табылды, белгілемесі authentication, күндері мынадай». Терезеде жүйе, тапсырма, конспект және соңғы үш қадам қалады: <span class="math-inline" data-tex="960 + 150 + 3\cdot690 = 3 180"></span>.</p><p>Ескі қадамдардың егжей-тегжейі жоғалады, сондықтан конспектке әрі қарай керек болатынды жазуды сұрайды: табылған фактілер, қабылданған шешімдер, ашық сұрақтар.</p>
    </div>
    <div class="step-panel" data-on="axis b7 formula opts opt1 opt2 opt3 ltm ltm-up" data-focus="ltm ltm-up">
      <div class="step-kicker">7-қадам · жаңа іске қосу</div>
      <h4>Ұзақ мерзімді жад терезеден тыс сақталады</h4>
      <p>Тапсырма шешілгенде контекст толық тасталады. Келесі іске қосу белгілемені қайтадан іздемеуі үшін қаптама тұжырымды жазбалар файлына сақтайды, ал жаңа іске қосуда оның мәтінін жүйелік хабарламаға салады. Жазба шамамен 40 токен алады және агентке белгілемелер тізімін алатын қадамды үнемдейді.</p><p>Бағдарламалауға арналған агенттердің ережелер файлдары осылай жұмыс істейді: жоба туралы қысқа мәтін, оны агент әр сеанстың басында оқиды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


### Қолмен есептейік: терезе қашан бітеді

<p>
  Өлшемдерді 8-бөлімнен аламыз: жүйелік хабарлама мен тапсырма <span class="math-inline" data-tex="c_0 = 960"></span> токен алады, агенттің әр қадамы шақыруы бар ойды (90) және бақылауды (600) қосып жазады, барлығы <span class="math-inline" data-tex="\Delta = 690"></span>. Модель терезесі <span class="math-inline" data-tex="W = 8 000"></span> токен болсын: нақты модельдерде ол ондаған есе үлкен, бірақ бақылаулары да ұзынырақ.
</p>


<div class="worked-example">
<div class="worked-label">k қадамнан кейінгі контекст ұзындығы</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="c_k = c_0 + k\,\Delta"></div><div class="worked-trace-note">әр қадам бірдей токен санын қосады</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="c_k = 960 + 690\,k"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 10</div><div class="math-display worked-trace-math" data-tex="c_{10} = 960 + 690\cdot 10 = 7\,860 \le 8\,000"></div><div class="worked-trace-note">әлі сыяды</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 11</div><div class="math-display worked-trace-math" data-tex="c_{11} = 960 + 690\cdot 11 = 8\,550 > 8\,000"></div><div class="worked-trace-note">сыймайды</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">шек</div><div class="math-display worked-trace-math" data-tex="k \le \frac{W - c_0}{\Delta} = \frac{8\,000 - 960}{690} = \frac{7\,040}{690} \approx 10{,}2"></div><div class="worked-trace-note">10 бүтін қадам сыяды</div></div>
</div>
<p class="worked-reading">11-қадамда бірдеңені алып тастау керек. Төмендегі виджет үш тәсілді және олардың әрқайсысы нені бұзатынын көрсетеді.</p>
</div>

<div class="sv-live" id="winLive">
  <div class="sv-live-head"><strong>Интерактив: контекст терезесі</strong>
    <p>Агент қадам жасайды, әр қадам контекстке шақыруы бар ойды (90 токен) және бақылауды (600) қосып жазады. Модель терезесі 8 000 токен. Контекст сыймай қалғанда не істеу керегін таңдаңыз.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="winSvg" viewBox="0 0 720 150" role="img" aria-label="Агент контекстінің құрамы және терезенің шегі"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="winK"><span>агент қадамдары</span> <output id="winKOut"></output></label><input id="winK" type="range" min="0" max="20" value="8" step="1"></div>
      <div class="sv-btns" id="winMode" style="grid-column: span 2"></div>
      <div class="sv-metrics">
        <div class="sv-metric"><span>контекстегі токендер</span><strong id="winLen">—</strong></div>
        <div class="sv-metric"><span>толық қалған қадамдар</span><strong id="winSteps">—</strong></div>
        <div class="sv-metric"><span>жоғалған қадамдар</span><strong id="winGone">—</strong></div>
        <div class="sv-metric"><span>құралдар көріне ме</span><strong id="winSys">—</strong></div>
        <div class="sv-metric"><span>тапсырма көріне ме</span><strong id="winTask">—</strong></div>
        <div class="sv-metric"><span>модельді шақыру</span><strong id="winOk">—</strong></div>
      </div>
      <p class="sv-note" id="winNote"></p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('winSvg'); if (!svg) return;
  var WIN = 8000, SYS = 900, TASK = 60, TH = 90, OB = 600, SUM = 150, KEEP = 3;
  var MODES = [['none', 'ештеңе істемеу'], ['cut', 'ең ескісін кесу'], ['pin', 'ескі қадамдарды кесіп, тапсырманы қалдыру'], ['sum', 'ескі қадамдарды конспектке сығу']];
  var mode = 'pin', k = document.getElementById('winK'), out = document.getElementById('winKOut');
  var mb = document.getElementById('winMode');
  MODES.forEach(function (m) { var b = document.createElement('button'); b.type = 'button'; b.textContent = m[1]; b.dataset.m = m[0];
    b.addEventListener('click', function () { mode = m[0]; draw(); }); mb.appendChild(b); });
  k.addEventListener('input', draw);
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var q in a) e.setAttribute(q, a[q]); if (t !== undefined) e.textContent = t; return e; }
  function th(n) { return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, '\u00a0'); }
  function build(n) {
    var seg = [{t: 'sys', n: SYS}, {t: 'task', n: TASK}], gone = 0, sums = 0;
    for (var i = 1; i <= n; i++) {
      seg.push({t: 'step', n: TH + OB, i: i});
      var tot = seg.reduce(function (s, x) { return s + x.n; }, 0);
      if (tot <= WIN || mode === 'none') continue;
      if (mode === 'cut') { while (tot > WIN) { var x = seg.shift(); tot -= x.n; if (x.t === 'step') gone++; } }
      if (mode === 'pin') { while (tot > WIN) { var j = seg.findIndex(function (x) { return x.t === 'step'; }); tot -= seg[j].n; seg.splice(j, 1); gone++; } }
      if (mode === 'sum') {
        var steps = seg.filter(function (x) { return x.t === 'step'; }), old = steps.slice(0, steps.length - KEEP);
        sums += old.length;
        seg = seg.filter(function (x) { return x.t !== 'step' && x.t !== 'sum' || (x.t === 'step' && old.indexOf(x) < 0); });
        seg.splice(2, 0, {t: 'sum', n: SUM, c: sums});
      }
    }
    return {seg: seg, gone: gone, sums: sums};
  }
  var COL = {sys: ['#EFEDE5', '#B8B2A6'], task: ['#E6EEF8', '#3576C0'], step: ['#F3E8B8', '#C29E08'], sum: ['#E6F2D8', '#73B222']};
  function draw() {
    var n = +k.value; out.textContent = n;
    Array.prototype.forEach.call(mb.children, function (b) { b.classList.toggle('is-on', b.dataset.m === mode); });
    var r = build(n), tot = r.seg.reduce(function (s, x) { return s + x.n; }, 0);
    var scale = 640 / Math.max(WIN, tot), x = 40;
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 150, fill: '#FFFFFF'}));
    r.seg.forEach(function (s) { var w = s.n * scale;
      svg.appendChild(el('rect', {x: x, y: 40, width: Math.max(w - 1.5, 1), height: 46, fill: COL[s.t][0], stroke: COL[s.t][1], 'stroke-width': 1.2, rx: 3}));
      var lab = s.t === 'sys' ? 'жүйе' : s.t === 'task' ? '' : s.t === 'sum' ? 'конспект' : (w > 22 ? String(s.i) : '');
      if (lab && w > 18) svg.appendChild(el('text', {x: x + w / 2, y: 68, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#111111'}, lab));
      x += w; });
    var wx = 40 + WIN * scale, over = tot > WIN;
    svg.appendChild(el('line', {x1: wx, y1: 26, x2: wx, y2: 100, stroke: over ? '#C30B0A' : '#111111', 'stroke-width': 2, 'stroke-dasharray': '5 3'}));
    svg.appendChild(el('text', {x: wx, y: 18, 'font-size': 12.5, 'text-anchor': wx > 640 ? 'end' : 'middle', fill: over ? '#C30B0A' : '#111111'}, 'терезе ' + th(WIN)));
    svg.appendChild(el('text', {x: 40, y: 122, 'font-size': 12.5, fill: '#5E5850'}, 'сұр: жүйе мен құралдар · көк: тапсырма · сары: қадамдар (ішінде нөмірі) · жасыл: конспект'));
    var steps = r.seg.filter(function (s) { return s.t === 'step'; }).length;
    var hasSys = r.seg.some(function (s) { return s.t === 'sys'; }), hasTask = r.seg.some(function (s) { return s.t === 'task'; });
    document.getElementById('winLen').textContent = th(tot);
    document.getElementById('winSteps').textContent = steps + ' / ' + n;
    document.getElementById('winGone').textContent = mode === 'sum' ? r.sums + ' (конспектте)' : String(r.gone);
    document.getElementById('winSys').textContent = hasSys ? 'иә' : 'жоқ';
    document.getElementById('winTask').textContent = hasTask ? 'иә' : 'жоқ';
    document.getElementById('winOk').textContent = over ? 'қате' : 'өтеді';
    var note = over ? 'Контекст терезеден ұзын: API мұндай сұрауды қабылдамайды, агент қатемен тоқтайды.' :
      !hasSys ? 'Басы кесілді, модель енді мынаны көрмейді: құрал сипаттамалары' + (hasTask ? '' : ' және тапсырманың өзі') + '. Қадамдар жалғаса береді, бірақ агент соқыр жұмыс істейді.' :
      mode === 'sum' && r.sums ? 'Ескі қадамдардың орнында қысқа конспект тұр: олардың фактілері ' + SUM + ' токенде сақталған, егжей-тегжейі жоғалды.' :
      r.gone ? 'Тапсырма мен құралдар орнында, ең ескі қадамдар толық алып тасталды.' : 'Бәрі сыяды: контекст әр қадамда ' + (TH + OB) + ' токенге өседі.';
    document.getElementById('winNote').textContent = note;
  }
  draw();
})();
</script>

<p>
  Жүгірткіні 11 қадамға дейін жылжытып, тәсілдерді салыстырыңыз. Ештеңе істемесе, сұрау өтпейді. Ең ескісін кессе, алдымен құрал сипаттамалары, содан кейін тапсырма кетеді, агент не істеп жатқанын білмей жұмысын жалғастыра береді. Сондықтан жүйелік хабарлама мен тапсырманы бекітеді, ал ескі қадамдарды алып тастайды. Конспектке сығу ескі қадамдардағы ең маңыздысын (5 issue табылды, белгілеме authentication деп аталады) бірнеше жүз токенде сақтайды.
</p>

<p>
  Ұзақ мерзімді жад басқа мәселені шешеді: білімді бір іске қосудан екіншісіне жеткізу. Өткен жолы агент белгілеменің <code>auth</code> емес, <code>authentication</code> деп аталатынын анықтаса, осы жолды жазбалар файлына жазып, келесі іске қосуда жүйелік хабарламаға салуға болады. Бағдарламалауға арналған агенттердің ережелер файлдары осылай жұмыс істейді (11-бөлім): жоба туралы қысқа мәтін, оны агент әр сессияның басында оқиды.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> агенттің қысқа мерзімді жады контекстке тең, ол әр қадамда өседі: <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>, бізде <span class="math-inline" data-tex="c_k = 960 + 690\,k"></span>, ал 8 000 токендік терезе 11-қадамда бітеді. Сонда ескі қадамдарды алып тастайды немесе сығады, бірақ жүйелік хабарлама мен тапсырмаға тимейді. Ұзақ мерзімді жад модельден тыс сақталады және контекстке мәтін болып түседі.
</div>

---


## 7-бөлім. Harness: модель айналасындағының бәрі

<p>
  Агенттердің демонстрациялары агент кез келген тапсырманы шешеді және кез келген код жазады деп уәде береді. Іс жүзінде ол әрдайым және кез келген тапсырманы шеше бермейді, көп нәрсені жетілдіруге тура келеді. Әдетте модельді емес, оның айналасындағы қаптаманы жетілдіреді. Ағылшын тіліндегі мәтіндерде ол harness (agentic harness) деп аталады, сөзбе-сөз аударғанда «ат әбзелі».
</p>

<p>
  Агент модель мен қаптаманың қосындысына тең. Не істеу керегін модель шешеді; қаптама терезені жинайды, оны модельге жібереді, құрал шақыруларын орындайды және цикл қашан бітетінін шешеді. Олар бірге қалай жұмыс істейтінін, қаптама әдепкіде не істей алмайтынын және бұл олқылықтар қалай жабылатынын қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageHarness" tabindex="0">
  <div class="stage-figure">
<svg id="har" viewBox="0 0 960 500" role="img" aria-label="Агент модель мен қаптама ретінде: құрал шақырулары циклі, шақырусыз жауап бойынша шығу және қаптаманың олқылықтары"><style>#har { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="har-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="har-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="har-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="har-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="har-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="170" y="40" width="570" height="384" rx="4" fill="none" stroke="#111111" stroke-width="1.5" stroke-dasharray="6 4"/><rect x="186" y="30" width="252" height="22" rx="3" fill="#111111" stroke="#111111" stroke-width="0"/><text x="312" y="46" font-size="12.5" fill="#FFFFFF" text-anchor="middle" font-weight="700">АГЕНТ = МОДЕЛЬ + ҚАПТАМА</text></g><g data-key="you"><circle cx="80" cy="200" r="34" fill="#FFFFFF" stroke="#111111" stroke-width="2"/><text x="80" y="206" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">сіз</text></g><g data-key="h"><rect x="230" y="150" width="210" height="100" rx="10" fill="#EFEDE5" stroke="#111111" stroke-width="1.5"/><text x="335" y="197" font-size="19" fill="#111111" text-anchor="middle" font-weight="700">Қаптама</text><text x="335" y="218" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">harness</text></g><g data-key="m"><circle cx="625" cy="200" r="66" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="625" y="198" font-size="19" fill="#111111" text-anchor="middle" font-weight="700">Модель</text><text x="625" y="220" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM</text></g><g data-key="tool"><rect x="240" y="330" width="190" height="60" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="335" y="365.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">құрал</text></g><g data-key="ans"><rect x="785" y="166" width="155" height="68" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="862.5" y="197" font-size="18" fill="#111111" text-anchor="middle" font-weight="700">Жауап</text><text x="862.5" y="218" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">шақырусыз мәтін</text><rect x="822" y="246" width="82" height="24" rx="3" fill="#111111" stroke="#111111" stroke-width="0"/><text x="863" y="263" font-size="12.5" fill="#FFFFFF" text-anchor="middle" font-weight="700">ШЫҒУ</text></g><g data-key="a1"><line x1="116" y1="200" x2="226" y2="200" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="126" y="172" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="135" y="186" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="150" y="186" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">тапсырма</text></g><g data-key="a2"><line x1="442" y1="172" x2="557" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="448" y="146" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="457" y="160" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="472" y="160" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">бүкіл терезе</text></g><g data-key="a3"><line x1="557" y1="230" x2="444" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="448" y="238" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="457" y="252" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="472" y="252" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">шақыру</text><rect x="452" y="260" width="140" height="24" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1"/><text x="522" y="277" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(…)</text></g><g data-key="a4"><line x1="290" y1="252" x2="290" y2="326" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="252" y="282" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="261" y="296" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">4</text><text x="246" y="292" font-size="13" fill="#111111" text-anchor="end" font-weight="400">іске қосу</text></g><g data-key="a5"><line x1="380" y1="326" x2="380" y2="254" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="390" y="304" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="399" y="318" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">5</text><text x="414" y="314" font-size="13" fill="#111111" text-anchor="start" font-weight="400">нәтиже терезеге</text></g><g data-key="loop"><rect x="470" y="380" width="250" height="26" rx="4" fill="#F3E8B8" stroke="#8F7406" stroke-width="1"/><text x="595" y="398" font-size="12.04" fill="#111111" text-anchor="middle" font-weight="700">↻ модель шақырып тұрғанша қайталау</text></g><g data-key="a6"><line x1="692" y1="200" x2="782" y2="200" stroke="#73B222" stroke-width="2" marker-end="url(#har-arg)"/><rect x="702" y="172" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="711" y="186" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">6</text></g><g data-key="gap" data-only="1"><circle cx="430" cy="330" r="12" fill="#C30B0A"/><text x="430" y="335" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="290" cy="286" r="12" fill="#C30B0A"/><text x="290" y="291" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="940" cy="166" r="12" fill="#C30B0A"/><text x="940" y="171" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text></g><g data-key="fix" data-only="1"><circle cx="430" cy="330" r="12" fill="#73B222"/><text x="430" y="335" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="290" cy="286" r="12" fill="#73B222"/><text x="290" y="291" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="940" cy="166" r="12" fill="#73B222"/><text x="940" y="171" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text></g><g data-key="cap1" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">сіз тапсырма жазасыз; қаптама терезені жинайды: рөл, құрал сипаттамалары, тапсырма</text></g><g data-key="cap2" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">қаптама модельге бүкіл терезені жібереді; модельдің басқа жады жоқ</text></g><g data-key="cap3" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">модель шақыру мәтінімен жауап береді; өзі ештеңені іске қоспайды</text></g><g data-key="cap4" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">қаптама құралды іске қосады, нәтижесін терезеге қосып жазады, содан кейін қайтадан 2-қадам</text></g><g data-key="cap5" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">құралды шақырмайтын жауап циклдің соңын білдіреді</text></g><g data-key="band-gap" data-only="1"><rect x="20" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="40" cy="466" r="12" fill="#C30B0A"/><text x="40" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="60" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">құрал жоқ</text><text x="60" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">API шақыруы жатқа жазылады</text><rect x="332" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="352" cy="466" r="12" fill="#C30B0A"/><text x="352" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="372" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">авторежим</text><text x="372" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қауіпті команда өтіп кетеді</text><rect x="644" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="664" cy="466" r="12" fill="#C30B0A"/><text x="664" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="684" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">тексеру жоқ</text><text x="684" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">«дайын сияқты» болса, тоқтайды</text></g><g data-key="band-fix" data-only="1"><rect x="20" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="40" cy="466" r="12" fill="#73B222"/><text x="40" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="60" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">құралдар</text><text x="60" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">керекті өрістері бар search_issues</text><rect x="332" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="352" cy="466" r="12" fill="#73B222"/><text x="352" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="372" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">рұқсаттар</text><text x="372" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">оқуға болады, жабуға болмайды</text><rect x="644" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="664" cy="466" r="12" fill="#73B222"/><text x="664" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="684" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">тексерулер</text><text x="684" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">жауапта сан мен issue тізімі бар</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame you h m tool ans a1 cap1" data-focus="a1 h">
      <div class="step-kicker">1-қадам · тапсырма</div>
      <h4>Сіз тапсырма жазасыз, қаптама терезені жинайды</h4>
      <p>Агент схемасы екі бөлікке келіп тіреледі: модель және оның айналасындағы қаптама (harness). Мұндай қаптама бағдарламалауға арналған әр агентте бар, мысалы Claude Code пен Codex-те. Сіз тапсырма жазасыз, қаптама оған рөл мен құрал сипаттамалары бар жүйелік хабарламаны қосады. Бәрі бірге терезе деп аталады: бұл модель көретін контекст.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 cap2" data-focus="a2 m">
      <div class="step-kicker">2-қадам · терезе</div>
      <h4>Модельге бүкіл терезе жіберіледі</h4>
      <p>Қаптама модельге терезені толық жібереді. Модель өткен шақыруларды есте сақтамайды, сондықтан тапсырма туралы білуі керек нәрсенің бәрі терезеде болуы тиіс: тапсырма, өткен қадамдар, құралдардың нәтижелері.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 cap3" data-focus="a3">
      <div class="step-kicker">3-қадам · шақыру</div>
      <h4>Модель құралды шақырумен жауап береді</h4>
      <p>Модельдің жауабы адамға арналған мәтін емес, шақыру болып шығады: «<code>search_issues</code> құралын authentication белгілемесімен шақыр». Бұл да модель генерациялаған мәтін; ол ештеңені іске қоса алмайды. Мұндай шақырудың өрістері 5-бөлімде талданған.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop cap4" data-focus="a4 a5 tool loop">
      <div class="step-kicker">4-қадам · орындау</div>
      <h4>Қаптама құралды іске қосып, нәтижесін қайтарады</h4>
      <p>Қаптама жауаптан шақыруды табады, құралды іске қосады да, нәтижесін терезеге қосып жазады. Содан кейін қайтадан 2-қадам: модельге енді нәтижесі бар бүкіл терезе кетеді. Модель шақырумен жауап беріп тұрғанша 2–5-қадамдар қайталанады. Осы қайталау агенттік цикл деп аталады.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 cap5" data-focus="a6 ans">
      <div class="step-kicker">5-қадам · шығу</div>
      <h4>Шақырусыз жауап циклді аяқтайды</h4>
      <p>Модель құралды шақырмай, кәдімгі мәтінмен жауап берсе, қаптама тапсырманы шешілді деп есептеп, жауапты сізге береді. Біздің тапсырмада бұл модельді үшінші шақыруда болды (8-бөлім).</p><p>Не істеу керегін модель шешеді, қаптама оның шешімдерін орындайды.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 gap band-gap" data-focus="gap band-gap">
      <div class="step-kicker">6-қадам · олқылықтар</div>
      <h4>Қаптама әдепкіде не істей алмайды</h4>
      <p>Дайын қаптама сіздің жобаңызды білмейді. Керекті жүйеге құрал болмаса, агент оның API шақыруын жатқа жазады, адрестері мен параметрлерін болжайды (1-белгі). Автоматты режимде командаларды адам емес, ереже немесе басқа модель мақұлдайды, сондықтан қауіпті команда өтіп кетуі мүмкін (2-белгі). Нәтижені ешкім тексермейді, сондықтан агент бәрі дайын сияқты көрінгенде тоқтайды (3-белгі).</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 fix band-fix" data-focus="fix band-fix">
      <div class="step-kicker">7-қадам · harness engineering</div>
      <h4>Олқылықтар құралдармен, рұқсаттармен және тексерулермен жабылады</h4>
      <p>Қаптамамен жұмыс (harness engineering) осы олқылықтарды жабады. Жүйеге арналған құрал: <code>search_issues</code> нөмірі мен күндерін береді, API-ді болжаудың керегі жоқ. Рұқсаттар: issue-ларды оқуға болады, жабуға және жоюға болмайды, модель қанша сұраса да. Нәтижені тексеру: жауапта сан және ол есептелген issue-лар тізімі болса ғана қабылданады.</p><p>Үш түзетудің ешқайсысы модельді өзгертпейді. Сондықтан агенттің әлсіз жерін модельден гөрі қаптамадан жиірек іздейді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Қаптаманың бөліктері және олар біздің тапсырмада қандай:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>қаптама бөлігі</th><th>не істейді</th><th>біздің тапсырмада</th></tr>
  <tr><td>жүйелік промпт</td><td>рөл, ережелер, жауап форматы</td><td>«сен репозиторийді талдайсың, сандармен және дереккөзімен жауап бер»</td></tr>
  <tr><td>құрал сипаттамалары</td><td>модель нені шақыра алады</td><td><code>list_labels</code>, <code>search_issues</code>, <code>python</code></td></tr>
  <tr><td>цикл</td><td>дайын болғанша модельді қайта шақырады</td><td>8-бөлімдегі ReAct немесе 9-бөлімдегі Plan-Execute</td></tr>
  <tr><td>шақыруларды орындаушы</td><td>аргументтерді тексеру, рұқсаттар, құмсалғыш (sandbox)</td><td>issue-ларды оқуға болады, жабуға болмайды</td></tr>
  <tr><td>жад</td><td>қадамдар мен іске қосулар арасында нені сақтау керек</td><td>қадамдар тарихы, <code>authentication</code> белгілемесі туралы жазба</td></tr>
  <tr><td>тоқтату контроллері</td><td>лимиттер және ілгерілеуді тексеру</td><td>10-бөлім: қадамдар, токендер, уақыт, қайталаулар</td></tr>
  <tr><td>нәтижені тексеру</td><td>тесттер, салыстыру, жауапты валидациялау</td><td>жауапта сан және ол есептелген issue-лар тізімі бар</td></tr>
</table></div>

<p>
  Модель неғұрлым ақылды болса, қаптама соғұрлым жұқа бола алады, және керісінше. Әлсіз модельге әр қадамы тексерілетін қатаң workflow және тар құралдар керек. Күштісіне цикл, құралдар және лимиттер жетеді: жоспар мен тексерулерді ол өзі жазады.
</p>

<p>
  Қаптамадан бөлек, модельдің тапсырманы шешуге мүмкіндігі болуы керек. Ол үшін үш нәрсе қажет. Деректерге қолжетімділік: <code>search_issues</code> болмаса, ешқандай модель жабылу күндерін біле алмайды. Күрделі тапсырмаларға жететіндей күшті модель. Және саланың ерекшелігін білу: бұл репозиторийде белгілеме <code>authentication</code> деп аталады, авторизация багтары <code>bug</code> белгілемесінсіз де кездеседі. Соңғы жылдары агенттер екі себептен жұмыс істей бастады: модельдер ақылдырақ болды және көптеген тапсырманы модель шеше алатындай сипаттауға болатыны анықталды.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> агент модель мен қаптаманың қосындысына тең: промпт, құрал сипаттамалары, цикл, рұқсаттары бар шақыру орындаушысы, жад, тоқтату контроллері және нәтижені тексеру. Күшті модельге жұқа қаптама жетеді, әлсізіне қалыңы керек. Деректерге қолжетімділік пен саланың ерекшелігін білу болмаса, екеуі де көмектеспейді.
</div>

---


## 8-бөлім. ReAct: ойла, әрекет ет, қара

<p>
  Агент әрекеттерді қалай таңдайтынының екі негізгі тәсілі бар. ReAct келесі қадамды сол сәтте шешеді, Plan-Execute алдымен жоспарлап, содан кейін істейді. ReAct-тан бастайық. Әр итерация ойдан, әрекеттен және бақылаудан тұрады, бақылаудан кейін қайтадан ой келеді. Жоспарлау онлайн: әр қадамда модель тек қазір не істеу керегін шешеді. Күй еш жерде бөлек сақталмайды, ол контекстке кодталған. Мұндай агентті лимиттермен басқарады: <code>max_steps</code> және тоқтау ережелері.
</p>

<p>
  ReAct-агент авторизация багтары туралы сұраққа қалай жауап беретінін және әр қадамда контекстінде не жататынын қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageReact" tabindex="0">
  <div class="stage-figure">
<svg id="rea" viewBox="0 0 960 490" role="img" aria-label="Авторизация багтары туралы тапсырмадағы ReAct циклі және модельдің өсіп отыратын контексті"><style>#rea { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="rea-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="rea-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="rea-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="rea-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="rea-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="th"><rect x="135" y="24" width="190" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="230" y="49" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Ой</text><text x="230" y="69" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">thought</text></g><g data-key="ac"><line x1="300" y1="82" x2="338" y2="142" stroke="#5E5850" stroke-width="1.8" marker-end="url(#rea-arw)"/><rect x="250" y="146" width="180" height="56" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="340" y="171" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Әрекет</text><text x="340" y="191" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">action</text></g><g data-key="ob"><line x1="248" y1="174" x2="214" y2="174" stroke="#5E5850" stroke-width="1.8" marker-end="url(#rea-arw)"/><rect x="30" y="146" width="180" height="56" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="120" y="171" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Бақылау</text><text x="120" y="191" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">observation</text></g><g data-key="back"><line x1="118" y1="144" x2="158" y2="84" stroke="#3576C0" stroke-width="2" marker-end="url(#rea-arb)"/><text x="104" y="108" font-size="12.5" fill="#3576C0" text-anchor="end" font-weight="400">қайта ойлау</text></g><g data-key="stop"><circle cx="232" cy="128" r="24" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.5"/><text x="232" y="133" font-size="10.29" fill="#111111" text-anchor="middle" font-weight="700">тоқтау?</text></g><g data-key="box"><rect x="30" y="232" width="400" height="238" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="b1" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПАЙДАЛАНУШЫ ТАПСЫРМАСЫ</text><text x="50" y="300" font-size="17" fill="#111111" text-anchor="start" font-weight="400">openclaw-да авторизация</text><text x="50" y="326" font-size="17" fill="#111111" text-anchor="start" font-weight="400">туралы багтар орташа есеппен</text><text x="50" y="352" font-size="17" fill="#111111" text-anchor="start" font-weight="400">неше күнде жабылады?</text><text x="50" y="414" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">Агентке қолжетімді құралдар</text><text x="50" y="438" font-size="13.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues, python</text></g><g data-key="b2" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">1-ОЙ</text><text x="50" y="290" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Авторизация белгілемесі бар жабық</text><text x="50" y="312" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">issue-лар мен күндері керек.</text><text x="50" y="356" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">1-ӘРЕКЕТ</text><text x="50" y="384" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(</text><text x="50" y="406" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  label=&quot;authentication&quot;,</text><text x="50" y="428" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  state=&quot;closed&quot;)</text></g><g data-key="b3" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">1-БАҚЫЛАУ</text><text x="50" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">issue</text><text x="160" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ашылды</text><text x="285" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">жабылды</text><text x="50" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#101</text><text x="160" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">3 наурыз</text><text x="285" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">5 наурыз</text><text x="50" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#118</text><text x="160" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">10 наурыз</text><text x="285" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">19 наурыз</text><text x="50" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#124</text><text x="160" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">12 наурыз</text><text x="285" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">16 наурыз</text><text x="50" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#131</text><text x="160" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">20 наурыз</text><text x="285" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">21 наурыз</text><text x="50" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#140</text><text x="160" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">22 наурыз</text><text x="285" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">5 сәуір</text></g><g data-key="b4" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">2-ОЙ</text><text x="50" y="290" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Күндер арасын санаймын, содан</text><text x="50" y="312" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">кейін орташа мен медиананы.</text><text x="50" y="356" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">2-ӘРЕКЕТ</text><text x="50" y="384" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(</text><text x="50" y="406" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  d = [жабылды − ашылды, 5 issue]</text><text x="50" y="428" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  mean(d), median(d))</text></g><g data-key="b5" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">2-БАҚЫЛАУ</text><text x="50" y="300" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">жабылғанша өткен күн</text><text x="50" y="332" font-size="21" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">2, 9, 4, 1, 14</text><text x="50" y="382" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">орташа</text><text x="200" y="382" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">медиана</text><text x="50" y="420" font-size="27" fill="#111111" text-anchor="start" font-weight="700">6,0</text><text x="200" y="420" font-size="27" fill="#111111" text-anchor="start" font-weight="700">4</text></g><g data-key="b6" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТОҚТАУДЫ ТЕКСЕРУ</text><text x="50" y="292" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Тапсырма шешілді ме? Иә: сан да,</text><text x="50" y="314" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">ол сүйенетін деректер де бар.</text><text x="50" y="358" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЖАУАП</text><text x="50" y="386" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Орташа 6 күн (5 баг).</text><text x="50" y="410" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Жартысы 4 күнде не тезірек</text><text x="50" y="434" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">жабылған, #140 14 күн тұрған.</text></g><g data-key="ctx"><rect x="460" y="24" width="475" height="446" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="52" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">Модель контексті</text><text x="610" y="52" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">әр қадамда қайта оқылады</text></g><g data-key="c0"><rect x="480" y="66" width="435" height="40" rx="7" fill="#EFEDE5" stroke="none" stroke-width="0"/><text x="494" y="91" font-size="14" fill="#111111" text-anchor="start" font-weight="400">жүйе: рөл мен құрал сипаттамалары</text><text x="901" y="91" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">900</text></g><g data-key="c1"><rect x="480" y="112" width="435" height="40" rx="7" fill="#EFEDE5" stroke="none" stroke-width="0"/><text x="494" y="137" font-size="14" fill="#111111" text-anchor="start" font-weight="400">пайдаланушы: тапсырма</text><text x="901" y="137" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">60</text></g><g data-key="c2"><rect x="480" y="158" width="435" height="40" rx="7" fill="#E6F2D8" stroke="none" stroke-width="0"/><text x="494" y="183" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1-ой және 1-әрекет</text><text x="901" y="183" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">90</text></g><g data-key="c3"><rect x="480" y="204" width="435" height="40" rx="7" fill="#F3E8B8" stroke="none" stroke-width="0"/><text x="494" y="229" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1-бақылау: күндері бар 5 issue</text><text x="901" y="229" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">600</text></g><g data-key="c4"><rect x="480" y="250" width="435" height="40" rx="7" fill="#E6F2D8" stroke="none" stroke-width="0"/><text x="494" y="275" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2-ой және 2-әрекет</text><text x="901" y="275" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">110</text></g><g data-key="c5"><rect x="480" y="296" width="435" height="40" rx="7" fill="#F3E8B8" stroke="none" stroke-width="0"/><text x="494" y="321" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2-бақылау: күн, орташа, медиана</text><text x="901" y="321" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">60</text></g><g data-key="c6"><rect x="480" y="342" width="435" height="40" rx="7" fill="#E6EEF8" stroke="none" stroke-width="0"/><text x="494" y="367" font-size="14" fill="#111111" text-anchor="start" font-weight="400">пайдаланушыға жауап</text><text x="901" y="367" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">40</text></g><g data-key="t1" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">контексте ≈ 960 токен</text></g><g data-key="t2" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">контексте ≈ 1 050 токен</text></g><g data-key="t3" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">контексте ≈ 1 650 токен</text></g><g data-key="t4" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">контексте ≈ 1 760 токен</text></g><g data-key="t5" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">контексте ≈ 1 820 токен</text></g><g data-key="t6" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">контексте ≈ 1 860 токен</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="th ac ob back box ctx b1 t1 c0 c1" data-focus="c1">
      <div class="step-kicker">1-қадам · кіріс</div>
      <h4>Контексте тек құралдар мен тапсырма бар</h4>
      <p>ReAct (reasoning + acting, Yao және т.б., 2022) үш қадамдық цикл болып құрылған: ой, әрекет, бақылау. Бірінші қадам алдында модель екі хабарламаны көреді: жүйелік хабарлама (оның кім екені және қандай құралдары бар екені) және пайдаланушы тапсырмасы.</p><p>Оң жақта әр хабарламаның тұсында токенмен берілген шартты өлшемі, төменде қосындысы тұр: 900 + 60 = 960. Сол жақтағы цикл әлі іске қосылмаған, сондықтан күңгірт.</p>
    </div>
    <div class="step-panel" data-on="th ac box ctx b2 t2 c0 c1 c2" data-focus="th ac">
      <div class="step-kicker">2-қадам · ой және әрекет</div>
      <h4>Модель пайымдауын және құралды шақыруды жазады</h4>
      <p>Ой мен әрекетті модель бір жауапта жазады: алдымен «авторизация белгілемесі бар жабық issue-лар керек» деген мәтін, содан кейін параметрлерімен <code>search_issues</code> шақыруы. Ой бағдарламаға емес, модельдің өзіне керек: келесі токен контекст бойынша жазылады, сондықтан шақыру алдында жазылған пайымдау шақыруды дәлірек етеді.</p><p>Модельдің жауабы контекстке қосылып жазылады: 960 + 90 = 1 050 токен.</p>
    </div>
    <div class="step-panel" data-on="th ac ob box ctx b3 t3 c0 c1 c2 c3" data-focus="ob">
      <div class="step-kicker">3-қадам · бақылау</div>
      <h4>Шақырудың нәтижесі контекстке қайтады</h4>
      <p>Бағдарлама шақыруды орындады, GitHub күндері бар бес жабық issue қайтарды. Бұл жауап контекстке <code>tool</code> хабарламасымен қосылып жазылады, келесі қадамда модель оны оқиды.</p><p>Бақылау ең үлкен бөлік болып шықты: 1 050 + 600 = 1 650 токен. Әрдайым дерлік осылай: құралдардың нәтижелері модельдің ойларынан ұзын.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back box ctx b4 t4 c0 c1 c2 c3 c4" data-focus="th back">
      <div class="step-kicker">4-қадам · екінші айналым</div>
      <h4>Модель бәрін қайта оқып, келесі әрекетті таңдайды</h4>
      <p>Модельді екінші шақыруға бүкіл контекст беріледі: жүйе, тапсырма, бірінші ой, бірінші шақыру және бес issue. Өткен туралы басқа білімі жоқ: ReAct-агенттің күйі толығымен контекст мәтініне кодталған.</p><p>Күндер бар, демек келесі қадам есептеу: модель код жазып, <code>python</code> құралын шақырады. Контекст: 1 650 + 110 = 1 760.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back box ctx b5 t5 c0 c1 c2 c3 c4 c5" data-focus="ob">
      <div class="step-kicker">5-қадам · 2-бақылау</div>
      <h4>Жабылғанша өткен күндер, орташа және медиана</h4>
      <p>Python жабылғанша өткен 2, 9, 4, 1, 14 күнді, орташа 6-ны және медиана 4-ті қайтарды. Төменде осы есеп қолмен жасалған.</p><p>Контекст: 1 760 + 60 = 1 820 токен.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back stop box ctx b6 t6 c0 c1 c2 c3 c4 c5 c6" data-focus="stop c6">
      <div class="step-kicker">6-қадам · шығу</div>
      <h4>Тапсырма шешілді, цикл тоқтайды</h4>
      <p>Әр бақылаудан кейін агент тоқтайтын уақыт болған-болмағанын тексереді. Жауап бар және ол деректерге сүйенеді, сондықтан модель жаңа шақырудың орнына пайдаланушыға жауап жазады.</p><p>Бұл жолда құрал екі рет, модель үш рет шақырылды. Модель контексті үш рет оқыды: 960 + 1 650 + 1 820 = 4 430 токен, ал соңғы контексте 1 860. Неге бұлай болатыны және ұзақ тапсырмаларға оның қандай қаупі бары 10-бөлімде талданған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


### Қолмен есептейік: орташа және медиана

<p>
  Жабылғанша өткен күн саны екі күннің айырмасына тең. Алғашқы төрт issue-да екі күн де наурызда, сондықтан ай күндерін азайту жетеді. #140-та күндер әртүрлі айда: 22 наурыздан 31 наурызға дейін 9 күн, 5 сәуірге дейін тағы 5 күн, барлығы 14.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>issue</th><th>ашылды</th><th>жабылды</th><th>күн</th></tr>
  <tr><td>#101</td><td>2026-03-03</td><td>2026-03-05</td><td>2</td></tr>
  <tr><td>#118</td><td>2026-03-10</td><td>2026-03-19</td><td>9</td></tr>
  <tr><td>#124</td><td>2026-03-12</td><td>2026-03-16</td><td>4</td></tr>
  <tr><td>#131</td><td>2026-03-20</td><td>2026-03-21</td><td>1</td></tr>
  <tr><td>#140</td><td>2026-03-22</td><td>2026-04-05</td><td>14</td></tr>
</table></div>

<div class="worked-example">
<div class="worked-label">Бес санның орташасы мен медианасы</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">орташа</div><div class="math-display worked-trace-math" data-tex="\bar d = \frac{1}{n}\sum_{i=1}^{n} d_i"></div><div class="worked-trace-note">қосындыны санына бөлу</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="\bar d = \frac{2 + 9 + 4 + 1 + 14}{5} = \frac{30}{5} = 6"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">медиана</div><div class="math-display worked-trace-math" data-tex="\operatorname{med} = d_{(3)}\ \text{(реттелген 5 саннан)}"></div><div class="worked-trace-note">сұрыпталған тізімнің ортасы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="1, 2,\ \mathbf{4},\ 9, 14 \;\Rightarrow\; \operatorname{med} = 4"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">#140-сыз</div><div class="math-display worked-trace-math" data-tex="\frac{2 + 9 + 4 + 1}{4} = \frac{16}{4} = 4"></div><div class="worked-trace-note">ұзаққа созылған бір баг орташаны 2 күнге жылжытады</div></div>
</div>
<p class="worked-reading">Ұзаққа созылған бір багтың кесірінен орташа медианадан үлкен. Агенттің жақсы жауабы екі санды да атайды: «әдеттегі» баг 6 күнде емес, 4 күнде жабылатыны осылай көрінеді.</p>
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> ReAct модель тапсырма шешілді деп тапқанша «ой, әрекет, бақылау» қадамдарын қайталайды. Бүкіл күй контексте сақталады, модель оны әр қадам алдында қайта оқиды: біздің тапсырмада модельді үш шақыру 4 430 токен оқыды, ал соңғы контекст 1 860. Жауап: орташа <span class="math-inline" data-tex="\bar d = 30/5 = 6"></span> күн, медиана 4.
</div>

---


## 9-бөлім. Plan-Execute және қайта жоспарлау

<p>
  Екінші тәсіл рөлдерді бөледі. Жоспарлаушы (LLM) алдымен бүкіл жоспарды жазады, орындаушы оны қадам-қадаммен өтеді. Күй айқын: жоспар, ілгерілеу, ағымдағы қадам бағдарламаның айнымалыларында жатады. Орындау детерминделген: орындаушы пайымдамайды, жоспардың келесі қадамын жасайды. Қате шықса, жоспар жоспарлаушыға қайтады, ол қалған қадамдарды қайта жазады (replan).
</p>

<p>
  Тәсілдің басты әлсіздігі: жоспар нашар болса, ол жұмыс істемей қалады. Ал бірінші бақылауға дейін жазылған жоспар жиі нашар болады: жоспарлаушы ортаны әлі көрмеген. Сол тапсырмада қадам-қадаммен қарайық.
</p>


<div class="stage" id="stagePlan" tabindex="0">
  <div class="stage-figure">
<svg id="pex" viewBox="0 0 960 480" role="img" aria-label="Plan-Execute: жоспарлаушы, орындаушы, жоспар кестесі, бос қадам және қайта жоспарлау"><style>#pex { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pex-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pex-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pex-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pex-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pex-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="pl"><rect x="30" y="40" width="220" height="66" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="140" y="70" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Жоспарлаушы</text><text x="140" y="91" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM жоспарды толық жазады</text><line x1="110" y1="108" x2="110" y2="246" stroke="#5E5850" stroke-width="1.8" marker-end="url(#pex-arw)"/><text x="98" y="182" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">жоспар</text></g><g data-key="ex"><rect x="30" y="250" width="220" height="66" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="140" y="280" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Орындаушы</text><text x="140" y="301" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">қадамдарды ретімен жасайды</text></g><g data-key="rp"><line x1="172" y1="246" x2="172" y2="110" stroke="#3576C0" stroke-width="2" marker-end="url(#pex-arb)"/><text x="184" y="170" font-size="13" fill="#3576C0" text-anchor="start" font-weight="400">ілгерілеу</text><text x="184" y="188" font-size="13" fill="#3576C0" text-anchor="start" font-weight="400">мен бақылау</text></g><g data-key="state"><rect x="30" y="340" width="220" height="126" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/><text x="46" y="364" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">АЙҚЫН КҮЙ</text></g><g data-key="st1" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 0 / 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 1</text></g><g data-key="st2" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 1 / 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 2</text></g><g data-key="st3" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 2 / 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 3</text></g><g data-key="st4" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 4 / 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = соңы</text></g><g data-key="st5" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v2</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 1 / 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 2</text></g><g data-key="st6" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v2</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 4 / 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = соңы</text></g><g data-key="tab"><text x="300" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">№</text><text x="336" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЖОСПАР ҚАДАМЫ</text><text x="812" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КҮЙІ</text><rect x="290" y="70" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="101" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">1</text><rect x="290" y="128" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="159" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">2</text><rect x="290" y="186" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="217" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">3</text><rect x="290" y="244" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="275" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">4</text><text x="336" y="101" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Репозиторий белгілемелерінің тізімін алу</text><text x="336" y="217" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Әрқайсысы жабылғанша өткен күнді санау</text><text x="336" y="275" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Орташаны есептеп, жауап беру</text></g><g data-key="pa" data-only="1"><text x="336" y="159" font-size="15" fill="#111111">Белгілемесі <tspan font-family="Menlo, Consolas, monospace" style="white-space:pre" fill="#1F47B0">auth</tspan> жабық issue-ларды табу</text></g><g data-key="pb" data-only="1"><rect x="290" y="128" width="640" height="52" rx="7" fill="none" stroke="#3576C0" stroke-width="2"/><text x="336" y="159" font-size="15" fill="#111111">Белгілемесі <tspan font-family="Menlo, Consolas, monospace" style="white-space:pre" fill="#1F47B0">authentication</tspan> жабық issue-ларды табу</text></g><g data-key="s1" data-only="1"><text x="812" y="101" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="159" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text></g><g data-key="s2" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text><text x="812" y="159" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text></g><g data-key="s3" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text><text x="812" y="159" font-size="13.5" fill="#8F7406" text-anchor="start" font-weight="700">бос: 0</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text></g><g data-key="s4" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text><text x="812" y="159" font-size="13.5" fill="#8F7406" text-anchor="start" font-weight="700">бос: 0</text><text x="812" y="217" font-size="13.5" fill="#9C0908" text-anchor="start" font-weight="700">✓ бос тізіммен</text><text x="812" y="275" font-size="13.5" fill="#9C0908" text-anchor="start" font-weight="700">✓ бос тізіммен</text></g><g data-key="s5" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text><text x="812" y="159" font-size="13.5" fill="#3576C0" text-anchor="start" font-weight="700">жаңа</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">күтуде</text></g><g data-key="s6" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text><text x="812" y="159" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ 5 issues</text><text x="812" y="217" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text><text x="812" y="275" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ дайын</text></g><g data-key="obs"><rect x="290" y="320" width="640" height="146" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="o1" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НЕ БЕЛГІЛІ</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Жоспар репозиторийге бірінші рет қарағанға дейін жазылған.</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">«auth» белгілемесін жоспарлаушы тапсырмаға қарап болжаған,</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">репозиторийге әлі қарамаған.</text></g><g data-key="o2" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">1-ҚАДАМНЫҢ БАҚЫЛАУЫ</text><text x="310" y="380" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">list_labels()</text><text x="310" y="412" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">→ bug, authentication, ui, docs, question</text><text x="310" y="440" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">тізімде «auth» белгілемесі жоқ, бірақ жоспар жазылып қойған</text></g><g data-key="o3" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">2-ҚАДАМНЫҢ БАҚЫЛАУЫ</text><text x="310" y="380" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(label=&quot;auth&quot;, state=&quot;closed&quot;)</text><text x="310" y="412" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">→ 0 issues</text><text x="310" y="440" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">қате жоқ: құрал адал түрде бос тізім қайтарды</text></g><g data-key="o4" data-only="1"><rect x="290" y="320" width="640" height="146" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><text x="310" y="348" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ҚАЙТА ЖОСПАРЛАУСЫЗ</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">3 және 4-қадамдар бос тізіммен жүреді.</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Жауап: «авторизация туралы жабық баг жоқ»</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">барлық қадам орындалды деп белгіленген, жауап қате</text></g><g data-key="o5" data-only="1"><text x="310" y="348" font-size="12.5" fill="#3576C0" text-anchor="start" font-weight="400" letter-spacing="1">ҚАЙТА ЖОСПАРЛАУ</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Жоспарлаушыға ілгерілеу (1 / 4) мен 1-қадам бақылауы</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">беріледі. Ол тек 2-қадамды өзгертеді: authentication.</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">1-қадам қайталанбайды, ол күйде сақталған</text></g><g data-key="o6" data-only="1"><rect x="290" y="320" width="640" height="146" rx="10" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><text x="310" y="348" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">v2 ЖОСПАРЫ ОРЫНДАЛДЫ</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">5 issue → 2, 9, 4, 1, 14 күн</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Жауап: орташа 6 күн</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">8-бөлімдегі ReAct берген санмен бірдей</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pl ex state tab obs st1 pa s1 o1" data-focus="pl">
      <div class="step-kicker">1-қадам · жоспар</div>
      <h4>Жоспарлаушы бүкіл жоспарды бірінші әрекетке дейін жазады</h4>
      <p>Plan-Execute-те рөлдер бөлінген. Жоспарлаушы (LLM шақыруы) тапсырманы бір рет оқып, қадамдар тізімін береді. Орындаушы қадамдарды ретімен өтеді және қай жерде екенін жазып отырады: жоспар, ілгерілеу, ағымдағы қадам. Бұл күй ReAct-тағыдай тек контекст мәтінінде емес, бағдарламаның айнымалыларында айқын сақталады.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st2 pa s2 o2" data-focus="ex">
      <div class="step-kicker">2-қадам · 1-қадам</div>
      <h4>1-қадам орындалды: белгілемелер алынды</h4>
      <p>Орындаушы <code>list_labels()</code> шақырып, бес белгілеме алады. Олардың ішінде <code>authentication</code> бар, ал <code>auth</code> белгілемесі жоқ. Орындаушы жоспарды талқыламайды: оның ісі қадамды орындап, 1 / 4 ілгерілеуін белгілеу.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st3 pa s3 o3" data-focus="ex">
      <div class="step-kicker">3-қадам · 2-қадам</div>
      <h4>Ескі жоспардың 2-қадамы нөл issue қайтарады</h4>
      <p><code>auth</code> белгілемесі бойынша іздеу қатесіз жұмыс істеп, бос тізім қайтарды. Бағдарлама үшін бұл қалыпты жауап: ерекше жағдай (exception) жоқ, код 200. Нөлдің күдікті екенін оны тапсырмамен салыстырған ғана түсінеді.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st4 pa s4 o4" data-focus="obs">
      <div class="step-kicker">4-қадам · антипаттерн</div>
      <h4>Қайта жоспарлаусыз агент қате жауап береді</h4>
      <p>Орындаушы жай әрі қарай жүре берсе, 3-қадам бос тізімнің күндерін санайды, 4-қадам баг жоқ деп хабарлайды. Төрт қадамның бәрі орындалды деп белгіленген, ал жауап қате.</p><p>Жоспар бірінші бақылаудан кейін-ақ ескірді: <code>auth</code> белгілемесі жоқ, ал жоспарды қайта қарайтын ешкім болмады.</p>
    </div>
    <div class="step-panel" data-on="pl ex rp state tab obs st5 pb s5 o5" data-focus="rp pb">
      <div class="step-kicker">5-қадам · replan</div>
      <h4>Жоспарлаушы ілгерілеуді алып, жоспардың соңын қайта жазады</h4>
      <p>Қайта жоспарлау ережесі: қадам бос немесе күтпеген нәтиже қайтарса, басқару айқын күймен бірге жоспарлаушыға қайтады. Ол 1-қадамның орындалғанын және белгілеменің <code>authentication</code> деп аталатынын көріп, тек 2-қадамды өзгертеді. Жоспар v2 нұсқасын алады.</p>
    </div>
    <div class="step-panel" data-on="pl ex rp state tab obs st6 pb s6 o6" data-focus="obs">
      <div class="step-kicker">6-қадам · қорытынды</div>
      <h4>v2 жоспары орындалды, жауап ReAct-пен бірдей шықты</h4>
      <p>2-қадам бес issue табады, 3-қадам 2, 9, 4, 1, 14 күнді санайды, 4-қадам 30 / 5 = 6 күн орташасын береді. Жауап 8-бөлімдегідей, ал жолы басқа: ReAct келесі қадамды жолда таңдады, Plan-Execute жоспарды орындап, оны бір рет түзетті.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Нашар жоспардан былай қорғанады: жоспарды бақылаулармен мезгіл-мезгіл салыстыру (әр бос немесе күтпеген нәтиже жоспарды жоспарлаушыға қайтарады) және жоспарлауға күшті модель қою. Қай тәсілді қашан алу керек:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>тәсіл</th><th>қашан жарайды</th><th>антипаттерн</th></tr>
  <tr><td>ReAct</td><td>зерттеу, қате іздеу (debugging), бейтаныс орта</td><td>тоқтату контроллерінсіз: шексіз айналым</td></tr>
  <tr><td>Plan-Execute</td><td>тапсырма қадамдарға бөлінеді, құрылымы белгілі</td><td>replan-сыз: жоспар бірінші қадамнан кейін ескіреді</td></tr>
  <tr><td>+ REPL</td><td>тапсырмаға код жазып, іске қосу керек</td><td>кодты құмсалғышсыз (sandbox) орындау</td></tr>
</table></div>

<p>
  REPL (read-eval-print loop) мұнда агент интерпретатор, мысалы Python, алып, тапсырманың бір бөлігін кодпен шешетінін білдіреді: 8-бөлімде орташа мен медиана осылай есептелген. Бұл құрал екі тәсілмен де үйлеседі.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> Plan-Execute жұмысты жоспарлаушы мен орындаушыға бөледі, жоспарды, ілгерілеуді және қадамды айқын сақтайды. Бақылауларға дейін жазылған жоспар ескіреді: болжап алынған <code>auth</code> белгілемесі бойынша іздеу 0 issue қайтарды, қайта жоспарлаусыз агент «баг жоқ» деп жауап берді. Replan болғанда жоспарлаушы бір қадамды өзгертіп, ReAct сияқты сол 6 күнді алды.
</div>

---


## 10-бөлім. Агенттік цикл және шығу шарттары

<p>
  ReAct те, Plan-Execute те бір агенттік циклдің ішінде жұмыс істейді. Сөзбен ол былай: пайдаланушы сұрауын талдау, шешімі туралы пайымдау, құралдарды шақыру, деректер ағынын бақылау (не қайтты, контекстке нені салу керек), нәтижеге бейімделу, жауап құрау. Схемамен: кіріс, «ойлау», әрекеттер және қайтадан «ойлау».
</p>

<p>
  Циклдің басты сұрағы: одан қашан шығу керек. Шығу шарты алтау:
</p>

<ul>
  <li><b>Success:</b> тапсырма шешілді, модель шақырудың орнына жауап жазады;</li>
  <li><b>User feedback:</b> адам агентті тоқтатты немесе оның сұрағына жауап берді;</li>
  <li><b>Max iterations:</b> рұқсат етілген қадамдар бітті;</li>
  <li><b>Max tokens:</b> токен бюджеті, яғни ақша бітті;</li>
  <li><b>Max time:</b> уақыт бітті;</li>
  <li><b>No progress:</b> агент бір әрекетті сол нәтижемен қайталай береді.</li>
</ul>

<p>
  Алғашқы екі шарт сәттілік пен адамға қатысты, қалған төртеуі тоқтату контроллерін құрайды: олар агент өзі тоқтай алмағанда іске қосылады. Цикл үш сценарийде қай есіктен шығатынын қадам-қадаммен қарайық; сол сценарийлерді кейін виджетте өзгертіп көруге болады.
</p>



<div class="stage" id="stageExits" tabindex="0">
  <div class="stage-figure">
<svg id="ext" viewBox="0 0 960 480" role="img" aria-label="Үш сценарийдегі агенттік цикл және алты шығу шарты"><style>#ext { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ext-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ext-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ext-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ext-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ext-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="in"><rect x="24" y="150" width="120" height="56" rx="10" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.5"/><text x="84" y="175" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Кіріс</text><text x="84" y="196" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">тапсырма</text><line x1="146" y1="170" x2="208" y2="118" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/></g><g data-key="th"><rect x="210" y="70" width="160" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="290" y="95" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Ойлау</text><text x="290" y="116" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">модельді шақыру</text></g><g data-key="ac"><rect x="210" y="250" width="160" height="56" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="290" y="275" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Әрекет</text><text x="290" y="296" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">құрал</text><line x1="260" y1="128" x2="260" y2="246" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/></g><g data-key="back"><line x1="330" y1="246" x2="330" y2="130" stroke="#8F7406" stroke-width="1.8" marker-end="url(#ext-ary)"/><text x="342" y="192" font-size="13" fill="#8F7406" text-anchor="start" font-weight="400">бақылау</text></g><g data-key="chk"><rect x="420" y="160" width="130" height="56" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="485" y="185" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Тексеру</text><text x="485" y="206" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">қадамнан кейін</text><line x1="372" y1="268" x2="440" y2="218" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/><line x1="440" y1="158" x2="372" y2="112" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/><text x="452" y="146" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">әрі қарай</text></g><g data-key="doors"><line x1="552" y1="188" x2="618" y2="50" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="26" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="638" y="47" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Success</text><text x="638" y="65" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">тапсырма шешілді</text><line x1="552" y1="188" x2="618" y2="112" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="88" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="638" y="109" font-size="15" fill="#111111" text-anchor="start" font-weight="700">User feedback</text><text x="638" y="127" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">адам араласты</text><line x1="552" y1="188" x2="618" y2="174" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="150" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="171" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max iterations</text><text x="638" y="189" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">қадамдар бітті</text><line x1="552" y1="188" x2="618" y2="236" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="212" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="233" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max tokens</text><text x="638" y="251" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">бюджет бітті</text><line x1="552" y1="188" x2="618" y2="298" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="274" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="295" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max time</text><text x="638" y="313" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">уақыт бітті</text><line x1="552" y1="188" x2="618" y2="360" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="336" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="357" font-size="15" fill="#111111" text-anchor="start" font-weight="700">No progress</text><text x="638" y="375" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">өзгеріссіз қайталау</text></g><g data-key="hit0" data-only="1"><rect x="620" y="26" width="316" height="48" rx="8" fill="#E6F2D8" stroke="#73B222" stroke-width="3"/><text x="638" y="47" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Success</text><text x="638" y="65" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">тапсырма шешілді</text><text x="924" y="56" font-size="13" fill="#73B222" text-anchor="end" font-weight="700">← шығу</text></g><g data-key="hit1" data-only="1"><rect x="620" y="88" width="316" height="48" rx="8" fill="#E6F2D8" stroke="#73B222" stroke-width="3"/><text x="638" y="109" font-size="15" fill="#111111" text-anchor="start" font-weight="700">User feedback</text><text x="638" y="127" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">адам араласты</text><text x="924" y="118" font-size="13" fill="#73B222" text-anchor="end" font-weight="700">← шығу</text></g><g data-key="hit2" data-only="1"><rect x="620" y="150" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="171" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max iterations</text><text x="638" y="189" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">қадамдар бітті</text><text x="924" y="180" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← шығу</text></g><g data-key="hit3" data-only="1"><rect x="620" y="212" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="233" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max tokens</text><text x="638" y="251" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">бюджет бітті</text><text x="924" y="242" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← шығу</text></g><g data-key="hit4" data-only="1"><rect x="620" y="274" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="295" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max time</text><text x="638" y="313" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">уақыт бітті</text><text x="924" y="304" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← шығу</text></g><g data-key="hit5" data-only="1"><rect x="620" y="336" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="357" font-size="15" fill="#111111" text-anchor="start" font-weight="700">No progress</text><text x="638" y="375" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">өзгеріссіз қайталау</text><text x="924" y="366" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← шығу</text></g><g data-key="off" data-only="1"><line x1="570" y1="40" x2="600" y2="390" stroke="#C30B0A" stroke-width="3"/><line x1="600" y1="40" x2="570" y2="390" stroke="#C30B0A" stroke-width="3"/><rect x="616" y="402" width="324" height="50" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><text x="778" y="433" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">тоқтату контроллері өшірулі</text></g><g data-key="panel"><rect x="24" y="336" width="560" height="130" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1" data-only="1"><text x="44" y="362" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЦИКЛ</text><text x="44" y="398" font-size="15" fill="#111111" text-anchor="start" font-weight="400">кіріс → ойлау → әрекет → бақылау → ойлау …</text><text x="44" y="424" font-size="15" fill="#111111" text-anchor="start" font-weight="400">әр қадамда модель бір рет, құрал бір рет шақырылады</text></g><g data-key="p2" data-only="1"><text x="44" y="362" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТЕКСЕРУ</text><text x="44" y="398" font-size="15" fill="#111111" text-anchor="start" font-weight="400">әр қадамнан кейін ретімен: сәттілік, токендер,</text><text x="44" y="424" font-size="15" fill="#111111" text-anchor="start" font-weight="400">уақыт, қайталаулар, қадамдар саны</text></g><g data-key="p3" data-only="1"><text x="44" y="362" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">СЦЕНАРИЙ: АВТОРИЗАЦИЯ БАГТАРЫ</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қадам</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токен</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">5 760</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">уақыт</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">18 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қатарынан қайталау</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p4" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">СЦЕНАРИЙ: ТҰЙЫҚ АЙНАЛЫМ, «AUTH»</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қадам</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токен</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">4 740</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">уақыт</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">12 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қатарынан қайталау</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text></g><g data-key="p5" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">СЦЕНАРИЙ: КОД ОҚУ, ЛИМИТ 50 000</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қадам</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">5</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токен</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">68 250</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">уақыт</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">40 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қатарынан қайталау</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p6" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">КОД ОҚУ, ЛИМИТ 500 000</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қадам</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">10</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токен</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">290 250</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">уақыт</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">80 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қатарынан қайталау</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p7" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ЛИМИТСІЗ ТҰЙЫҚ АЙНАЛЫМ</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қадам</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">60+</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токен</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">488 100</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">уақыт</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">240 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">қатарынан қайталау</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">60</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="in th ac back panel p1" data-focus="th ac back">
      <div class="step-kicker">1-қадам · цикл</div>
      <h4>Ойлау, әрекет ету, қайта ойлау</h4>
      <p>Агенттік цикл схемасы: кіріс, «ойлау» (модельді шақыру), әрекет (құралды шақыру), бақылау және қайтадан «ойлау». ReAct пен Plan-Execute осы циклдің ішінде жұмыс істейді, олардың айырмасы тек модель келесі әрекетті қалай таңдайтынында.</p><p>Циклдің өзі қашан тоқтау керегін білмейді. Оң жақта алты шығу жолы бар, олар әзірге күңгірт.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors p2" data-focus="chk doors">
      <div class="step-kicker">2-қадам · шығу жолдары</div>
      <h4>Әр қадамнан кейін алты тексеру</h4>
      <p>Әр қадамнан кейін қаптама шығу шарттарын тексереді. Екі жасылы қалыпты аяқталуды білдіреді: модель шақырусыз жауап берді (success) немесе адам араласты (user feedback). Төрт қызылы тоқтату контроллерін құрайды: олар өзі тоқтамайтын агентті тоқтатады.</p><p>Тексерулер ретімен жүреді: сәттілік, токендер, уақыт, қайталаулар, қадамдар саны. Төмендегі сценарийлерде лимиттер мынадай: 10 қадам, 50 000 токен, 120 секунд, қатарынан 3 бірдей қадам.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit0 p3" data-focus="hit0">
      <div class="step-kicker">3-қадам · success</div>
      <h4>Авторизация багтары: жауап 3-қадамда</h4>
      <p>Іздеу, Python-да есептеу, жауап: 3-қадамда модель шақырусыз мәтін жазады, цикл success арқылы шығады. Модель 18 секундта 5 760 токен оқып, жазды; бірде-бір лимитке жақындаған жоқ.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit5 p4" data-focus="hit5">
      <div class="step-kicker">4-қадам · no progress</div>
      <h4>Тұйық айналым: қатарынан үш бірдей қадам</h4>
      <p>Модель жоқ <code>auth</code> белгілемесі бойынша іздеп, 0 issue алады да, сол шақыруды қайталайды. Нәтижесі де бірдей үшінші қадамды қайталауды тексеру ұстайды: 3-қадамда no progress арқылы шығу, 4 740 токен жұмсалды. Бұл тексеру болмаса, агент қадамдар лимитіне дейін барар еді.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit3 p5" data-focus="hit3">
      <div class="step-kicker">5-қадам · max tokens</div>
      <h4>Код оқу: токен бюджеті 5-қадамда бітті</h4>
      <p>Әр қадам 6000 токендік файл оқиды, контекст әр қадамда 6150-ге өседі. 5 қадамда модель 68 250 токен оқып, жазды, ал лимит 50 000: max tokens арқылы шығу.</p><p>Агент жауап бермеді. Бұл қосындының есебі төменде, «Қолмен есептейік» блогында.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit2 p6" data-focus="hit2">
      <div class="step-kicker">6-қадам · max iterations</div>
      <h4>Бюджетті көтердік: енді қадамдар бітті</h4>
      <p>Лимит 500 000 токен болғанда сол сценарий 10 қадамға тіреледі: max iterations арқылы шығу, 290 250 токен. Жауап 12-қадамда жатыр, агент оған екі лимитті де көтергенде ғана жетеді. Лимиттерді бір-бірлеп емес, тапсырмаға қарай бірге таңдайды.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors off p7" data-focus="off">
      <div class="step-kicker">7-қадам · антипаттерн</div>
      <h4>Тоқтату контроллерінсіз тұйық айналым бітпейді</h4>
      <p>Төрт лимитті де өшірейік. <code>auth</code> белгілемесі бар сценарий success-ке ешқашан жетпейді: модель бір іздеуді қайталай береді. 60 қадамда агент 488 100 токен оқып, жазады, оны адам тоқтатқанша немесе шоттағы ақша біткенше жалғастыра береді.</p><p>Бұл бірінші антипаттерн: тоқтату контроллері жоқ ReAct. Төмендегі виджетте оны құсбелгімен қосуға болады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Лимиттердің ішінде ең байқалмайтыны токен лимиті. Әр қадамда модель бүкіл контексті қайтадан оқиды, ал контекст әр қадам сайын өседі, сондықтан қосынды қадамдар санынан тезірек өседі.
</p>



### Қолмен есептейік: цикл қанша токен жейді

<p>
  Виджеттегі «үлкен кодты оқу» сценарийін алайық. Бірінші қадам алдында контексте <span class="math-inline" data-tex="c_0 = 1 200"></span> токен бар. Әр қадамда модель бүкіл контексті оқып, 150 токендік жауап жазады, содан кейін контекстке осы жауап пен оқылған файл (6000) қосылады. Демек, контекст әр қадамда <span class="math-inline" data-tex="\Delta = 150 + 6000 = 6 150"></span> токенге өседі.
</p>


<div class="worked-example">
<div class="worked-label">n қадамдағы токендер</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">контекст</div><div class="math-display worked-trace-math" data-tex="c_k = c_0 + (k-1)\,\Delta = 1\,200 + (k-1)\cdot 6\,150"></div><div class="worked-trace-note"><span class="math-inline" data-tex="k"></span>-қадамда модель <span class="math-inline" data-tex="c_k"></span> токен оқиды</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="S_n = \sum_{k=1}^{n}(c_k + 150) = n\,(c_0 + 150) + \Delta\,\frac{n(n-1)}{2}"></div><div class="worked-trace-note">арифметикалық прогрессия: <span class="math-inline" data-tex="\sum_{k=1}^{n}(k-1) = \frac{n(n-1)}{2}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 4</div><div class="math-display worked-trace-math" data-tex="S_4 = 4\cdot 1\,350 + 6\,150\cdot\frac{4\cdot 3}{2} = 5\,400 + 36\,900 = 42\,300"></div><div class="worked-trace-note">50 000 лимитінен аз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 5</div><div class="math-display worked-trace-math" data-tex="S_5 = 5\cdot 1\,350 + 6\,150\cdot\frac{5\cdot 4}{2} = 6\,750 + 61\,500 = 68\,250"></div><div class="worked-trace-note">50 000-нан көп: токен бойынша тоқтау</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 12</div><div class="math-display worked-trace-math" data-tex="S_{12} = 12\cdot 1\,350 + 6\,150\cdot 66 = 422\,100"></div><div class="worked-trace-note">жауапқа дейінгі жол осынша тұрар еді</div></div>
</div>
<p class="worked-reading"><span class="math-inline" data-tex="n = 12"></span> болғанда соңғы контекст 69 000 токенге тең, ал бүкіл жолда 422 100 токен оқылып, жазылған: алты есе көп. <span class="math-inline" data-tex="\Delta\,n(n-1)/2"></span> қосылғышы қадамдар санының квадратындай өседі.</p>
</div>

<div class="sv-live" id="loopLive">
  <div class="sv-live-head"><strong>Интерактив: агенттік цикл және шығу шарттары</strong>
    <p>Үш сценарий және төрт лимит. Әр қадамнан кейін цикл шарттарды ретімен тексереді: сәттілік, токендер, уақыт, қайталаулар, қадамдар саны. Токен есептегіші модель оқыған және жазған нәрсенің бәрін қосады.</p></div>
  <div class="sv-btns" id="loopScen" style="margin-top:14px"></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-controls" style="grid-template-columns: repeat(2, minmax(0, 1fr))">
      <div class="sv-control"><label for="lIter"><span>max iterations</span> <output id="lIterOut"></output></label><input id="lIter" type="range" min="1" max="30" value="10" step="1"></div>
      <div class="sv-control"><label for="lTok"><span>max tokens, мың</span> <output id="lTokOut"></output></label><input id="lTok" type="range" min="5" max="500" value="50" step="5"></div>
      <div class="sv-control"><label for="lTime"><span>max time, секунд</span> <output id="lTimeOut"></output></label><input id="lTime" type="range" min="10" max="300" value="120" step="10"></div>
      <div class="sv-control"><label for="lRep"><span>ілгерілеу жоқ: қатарынан бір әрекет</span> <output id="lRepOut"></output></label><input id="lRep" type="range" min="2" max="6" value="3" step="1"></div>
      <label class="ag-check" style="grid-column: 1 / -1"><input type="checkbox" id="lOff"> барлық лимитті өшіру (тоқтату контроллері жоқ ReAct)</label>
      <div class="sv-btns" style="grid-column: 1 / -1"><button type="button" id="lPlay">қадамдап көрсету</button><button type="button" id="lReset">әдепкі лимиттер</button></div>
    </div>
  </div>
  <div class="ag-verdict" id="lVerdict"></div>
  <div class="ag-cells" id="lCells"></div>
  <div class="ag-meter"><div><span>оқылған және жазылған токендер</span><span id="lMTok"></span></div><div class="ag-track"><div class="ag-fill" id="lFTok"></div></div></div>
  <div class="ag-meter"><div><span>уақыт</span><span id="lMTime"></span></div><div class="ag-track"><div class="ag-fill" id="lFTime"></div></div></div>
  <div class="ag-log"><table class="ag-tab"><thead><tr><th>қадам</th><th>әрекет → бақылау</th><th>оқыды</th><th>барлығы</th></tr></thead><tbody id="lLog"></tbody></table></div>
</div>
<script>
(function () {
  var root = document.getElementById('loopLive'); if (!root) return;
  var OUT = 150;
  var S = {
    A: {name: 'авторизация багтары', c0: 1200, sec: 6, step: function (k) {
      if (k === 1) return ['search_issues(label="authentication")', 'күндері бар 5 issue', 600, false];
      if (k === 2) return ['python: күн, орташа', 'орташа 6,0', 60, false];
      return ['пайдаланушыға жауап', 'дайын', 0, true]; }},
    B: {name: 'тұйық айналым: белгілеме қате болжанған', c0: 1200, sec: 4, step: function () { return ['search_issues(label="auth")', '0 issues', 80, false]; }},
    C: {name: 'үлкен кодты оқу', c0: 1200, sec: 8, step: function (k) {
      if (k === 12) return ['пайдаланушыға жауап', 'себебі табылды', 0, true];
      return ['read_file(файл ' + k + ')', 'файл мәтіні', 6000, false]; }}
  };
  var cur = 'C', timer = null, ids = ['lIter', 'lTok', 'lTime', 'lRep'], el = {};
  ids.forEach(function (i) { el[i] = document.getElementById(i); el[i].addEventListener('input', function () { stop(); draw(); }); });
  var off = document.getElementById('lOff'); off.addEventListener('change', function () { stop(); draw(); });
  var sc = document.getElementById('loopScen');
  Object.keys(S).forEach(function (k) { var b = document.createElement('button'); b.type = 'button'; b.textContent = S[k].name; b.dataset.k = k;
    b.addEventListener('click', function () { cur = k; stop(); draw(); }); sc.appendChild(b); });
  function th(n) { return String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, '\u00a0'); }
  function run() {
    var s = S[cur], L = {it: +el.lIter.value, tok: +el.lTok.value * 1000, tm: +el.lTime.value, rep: +el.lRep.value}, no = off.checked;
    var ctx = s.c0, tot = 0, t = 0, r = 0, prev = null, rows = [], why = 'cap';
    for (var k = 1; k <= 60; k++) {
      var st = s.step(k), read = ctx; tot += read + OUT; t += s.sec;
      var sig = st[0] + '|' + st[1]; r = sig === prev ? r + 1 : 1; prev = sig;
      rows.push({k: k, act: st[0], obs: st[1], read: read, tot: tot, t: t, rep: r, win: st[3]});
      ctx += OUT + st[2];
      if (st[3]) { why = 'win'; break; }
      if (no) continue;
      if (tot > L.tok) { why = 'tok'; break; }
      if (t > L.tm) { why = 'time'; break; }
      if (r >= L.rep) { why = 'rep'; break; }
      if (k >= L.it) { why = 'iter'; break; }
    }
    return {rows: rows, why: why, L: L, no: no};
  }
  var MSG = {win: ['ok', 'Success', 'Агент жауапқа лимиттердің бәрінен бұрын жетті.'], tok: ['bad', 'Max tokens', 'Агент жауапқа жеткенше токен бюджеті бітті.'],
    time: ['bad', 'Max time', 'Агент жауапқа жеткенше уақыт бітті.'], rep: ['bad', 'No progress', 'Агент бір әрекетті сол нәтижемен қайталады; әрі қарай күтетін ештеңе жоқ.'],
    iter: ['bad', 'Max iterations', 'Рұқсат етілген қадамдар бітті.'], cap: ['bad', 'Тоқтамады', 'Лимит жоқ, агент әрі қарай айнала береді. Симуляция 60-қадамда үзілді; нақты агент адам тоқтатқанша ақша жұмсай берер еді.']};
  function draw(upto) {
    var r = run(), n = upto == null ? r.rows.length : upto, rows = r.rows.slice(0, n), done = n === r.rows.length, last = rows[rows.length - 1];
    document.getElementById('lIterOut').textContent = el.lIter.value;
    document.getElementById('lTokOut').textContent = th(+el.lTok.value * 1000);
    document.getElementById('lTimeOut').textContent = el.lTime.value + ' с';
    document.getElementById('lRepOut').textContent = el.lRep.value + ' рет';
    ids.forEach(function (i) { el[i].disabled = r.no; });
    Array.prototype.forEach.call(sc.children, function (b) { b.classList.toggle('is-on', b.dataset.k === cur); });
    var v = document.getElementById('lVerdict');
    if (done) { var m = MSG[r.why]; v.className = 'ag-verdict ' + m[0]; v.innerHTML = '<b>' + m[1] + ' · қадам ' + last.k + '</b>' + m[2]; }
    else { v.className = 'ag-verdict no'; v.innerHTML = '<b>Қадам ' + last.k + '</b>цикл жүріп жатыр, шығу шарттары әзірге орындалған жоқ'; }
    var h = '';
    rows.slice(0, 40).forEach(function (x, i) { var c = 'ag-cell' + (x.rep > 1 ? ' rep' : '') + (x.win ? ' win' : '') + (done && i === rows.length - 1 && !x.win ? ' stop' : '');
      h += '<span class="' + c + '" title="қадам ' + x.k + ': ' + x.act + '">' + x.k + '</span>'; });
    if (rows.length > 40) h += '<span class="ag-cell more">… тағы ' + (rows.length - 40) + '</span>';
    document.getElementById('lCells').innerHTML = h;
    var tc = r.no ? last.tot : r.L.tok, mc = r.no ? last.t : r.L.tm;
    document.getElementById('lMTok').textContent = th(last.tot) + (r.no ? '' : ' / ' + th(r.L.tok));
    document.getElementById('lMTime').textContent = last.t + ' с' + (r.no ? '' : ' / ' + r.L.tm + ' с');
    var ft = document.getElementById('lFTok'), fm = document.getElementById('lFTime');
    ft.style.width = Math.min(100, 100 * last.tot / tc) + '%'; ft.classList.toggle('over', !r.no && last.tot > r.L.tok);
    fm.style.width = Math.min(100, 100 * last.t / mc) + '%'; fm.classList.toggle('over', !r.no && last.t > r.L.tm);
    var lg = '';
    rows.forEach(function (x) { lg += '<tr><td>' + x.k + '</td><td><code>' + x.act + '</code> → ' + x.obs + (x.rep > 1 ? ' (қайталау ' + x.rep + ')' : '') + '</td><td>' + th(x.read) + '</td><td>' + th(x.tot) + '</td></tr>'; });
    document.getElementById('lLog').innerHTML = lg;
  }
  function stop() { if (timer) { clearInterval(timer); timer = null; } }
  document.getElementById('lPlay').addEventListener('click', function () { stop(); var total = run().rows.length, i = 1; draw(i);
    timer = setInterval(function () { i++; if (i >= total) { stop(); draw(); } else draw(i); }, 260); });
  document.getElementById('lReset').addEventListener('click', function () { stop(); el.lIter.value = 10; el.lTok.value = 50; el.lTime.value = 120; el.lRep.value = 3; off.checked = false; draw(); });
  draw();
})();
</script>

<p>
  Виджетте үш нәрсені тексеріңіз. «Тұйық айналым» сценарийін қайталауды тексеру 3-қадамда тоқтатады, ал көбірек қайталауға рұқсат берсеңіз, кейінірек тоқтатады. Лимиттер өшірулі болса, ол шексіз айналады: бұл «тоқтату контроллері жоқ ReAct» антипаттерні, 60 қадамда ол 488 100 токен оқып, жазар еді, бірақ жауап бермес еді. «Үлкен кодты оқу» сценарийі 5-қадамда токендерге тіреледі; токенді 500 000-ға дейін көтерсеңіз, 10 қадамға тіреледі, қадамдарды да көтергенде ғана 12-қадамда жауапқа жетеді. Авторизация багтары сценарийі кез келген ақылға қонымды лимитте 3-қадамда сәтті аяқталады.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> агенттік циклден сәттілікпен, адамның сөзімен немесе тоқтату контроллерімен шығады: қадамдар, токендер, уақыт, ілгерілеудің болмауы. <span class="math-inline" data-tex="n"></span> қадамдағы токендер <span class="math-inline" data-tex="S_n = n(c_0 + 150)"></span> <span class="math-inline" data-tex="+\ \Delta\,n(n-1)/2"></span> түрінде, <span class="math-inline" data-tex="n"></span> квадратындай өседі: код оқу сценарийінде 5 қадамда 68 250, 12 қадамда 422 100.
</div>

---


## 11-бөлім. Схемадан кодқа

<p>
  Төменде Python-да жазылған бірнеше ондаған жолдық агенттік цикл бар. Нақты модельдің орнында алдын ала жазылған жауаптарды беретін <code>ScriptedLLM</code> жалған моделі (stub) тұр: осылай код API кілттерінсіз іске қосылады және модельдің сапасын емес, циклдің өзін көрсетеді. Орта да ойыншық: тізімде алты issue. Бірінші блок 8-бөлімдегі ReAct-ты қайталайды: құралды екі рет шақыру және жауап.
</p>


```python
import json
from datetime import date

# Орта (4-бөлім): репозиторийдің жабық issue-лары. Күндер 8-бөлімдегідей шартты.
ISSUES = [
    {"number": 101, "labels": ["bug", "authentication"], "opened": "2026-03-03", "closed": "2026-03-05"},
    {"number": 118, "labels": ["bug", "authentication"], "opened": "2026-03-10", "closed": "2026-03-19"},
    {"number": 120, "labels": ["docs"], "opened": "2026-03-11", "closed": "2026-03-12"},
    {"number": 124, "labels": ["bug", "authentication"], "opened": "2026-03-12", "closed": "2026-03-16"},
    {"number": 131, "labels": ["authentication"], "opened": "2026-03-20", "closed": "2026-03-21"},
    {"number": 140, "labels": ["bug", "authentication"], "opened": "2026-03-22", "closed": "2026-04-05"},
]


# Құралдар (5-бөлім): кірісі мен шығысы түсінікті кәдімгі функциялар.
def search_issues(label):
    return [{"number": i["number"], "opened": i["opened"], "closed": i["closed"]}
            for i in ISSUES if label in i["labels"]]


def python(code):
    # нақты агент модель кодын оқшауланған ортада орындайды, мұнда exec жетеді
    env = {"date": date}
    exec(code, env)
    return env["result"]


TOOLS = {"search_issues": search_issues, "python": python}


class ScriptedLLM:
    """Модельдің орнындағы жалған модель: алдын ала жазылған жауаптарды кезекпен береді."""
    def __init__(self, replies):
        self.replies = list(replies)

    def __call__(self, messages):
        return self.replies.pop(0)


def short(x):
    return f"{len(x)} issues" if isinstance(x, list) else x


def run_agent(llm, task, max_steps=10):
    messages = [{"role": "system", "content": "Сен агентсің. Құралдар: " + ", ".join(TOOLS)},
                {"role": "user", "content": task}]
    for step in range(1, max_steps + 1):
        reply = llm(messages)                                   # ой және әрекет (8-бөлім)
        messages.append({"role": "assistant", "content": json.dumps(reply, ensure_ascii=False)})
        if "answer" in reply:                                   # шығу: сәттілік (10-бөлім)
            print(f"{step}-қадам: жауап")
            return reply["answer"], messages
        try:
            result = TOOLS[reply["tool"]](**reply["args"])      # шақыруды бағдарлама орындайды (5-бөлім)
        except Exception as e:
            result = f"қате: {e}"                               # қате де бақылау
        print(f"{step}-қадам: {reply['tool']} -> {short(result)}")
        messages.append({"role": "tool", "content": json.dumps(result, ensure_ascii=False)})
    return "тоқтатылды: max_steps", messages


CODE = """
pairs = [("2026-03-03", "2026-03-05"), ("2026-03-10", "2026-03-19"), ("2026-03-12", "2026-03-16"),
         ("2026-03-20", "2026-03-21"), ("2026-03-22", "2026-04-05")]
d = [(date.fromisoformat(c) - date.fromisoformat(o)).days for o, c in pairs]
result = {"days": d, "mean": sum(d) / len(d), "median": sorted(d)[len(d) // 2]}
"""
llm = ScriptedLLM([
    {"thought": "Авторизация туралы жабық issue-лар керек", "tool": "search_issues", "args": {"label": "authentication"}},
    {"thought": "Күндер арасын санаймын", "tool": "python", "args": {"code": CODE}},
    {"answer": "Орташа 6 күн (5 баг), медиана 4 күн"},
])
answer, messages = run_agent(llm, "Авторизация туралы багтар орташа есеппен неше күнде жабылады?")
print(messages[-2]["content"])
print(answer)
print("контекстегі хабарламалар:", len(messages))

# шығысы:
# 1-қадам: search_issues -> 5 issues
# 2-қадам: python -> {'days': [2, 9, 4, 1, 14], 'mean': 6.0, 'median': 4}
# 3-қадам: жауап
# {"days": [2, 9, 4, 1, 14], "mean": 6.0, "median": 4}
# Орташа 6 күн (5 баг), медиана 4 күн
# контекстегі хабарламалар: 7
```


<p>
  Екінші блокта цикл 10-бөлімдегі лимиттері бар класқа оралған. Жалған модель «тұйық айналым» сценарийіндегідей әр жолы жоқ <code>auth</code> белгілемесі бойынша іздейді. Қайталау тексерілсе, агент 3-қадамда тоқтайды, тексерілмесе, <code>max_steps</code>-ке дейін барады.
</p>


```python
import json, time


class Agent:
    """10-бөлімнің агенттік циклі: құралдар, лимиттер және ілгерілеуді тексеру."""
    def __init__(self, llm, tools, max_steps=10, max_seconds=120, max_repeats=3):
        self.llm, self.tools = llm, tools
        self.max_steps, self.max_seconds, self.max_repeats = max_steps, max_seconds, max_repeats

    def run(self, task):
        messages = [{"role": "user", "content": task}]
        start, prev, repeats = time.time(), None, 0
        for step in range(1, self.max_steps + 1):
            reply = self.llm(messages)
            messages.append({"role": "assistant", "content": json.dumps(reply, ensure_ascii=False)})
            if "answer" in reply:
                return f"Success, {step}-қадам: {reply['answer']}"
            result = self.tools[reply["tool"]](**reply["args"])
            messages.append({"role": "tool", "content": json.dumps(result, ensure_ascii=False)})
            sig = json.dumps([reply["tool"], reply["args"], result], ensure_ascii=False)
            repeats = repeats + 1 if sig == prev else 1           # сол әрекет, сол нәтиже
            prev = sig
            print(f"  {step}-қадам: {reply['tool']}{reply['args']} -> {result} (қатарынан: {repeats})")
            if time.time() - start > self.max_seconds:
                return f"Max time, {step}-қадам"
            if repeats >= self.max_repeats:
                return f"No progress, {step}-қадам"
        return f"Max iterations: {self.max_steps} қадам"


class Stubborn:
    """Әр жолы auth белгілемесі бойынша іздейтін жалған модель (10-бөлімдегі «тұйық айналым» сценарийі)."""
    def __call__(self, messages):
        return {"thought": "Тағы бір рет іздеймін", "tool": "search_issues", "args": {"label": "auth"}}


tools = {"search_issues": lambda label: [] if label == "auth" else [101, 118, 124, 131, 140]}
print("max_repeats = 3")
print(Agent(Stubborn(), tools).run("Авторизация багтары?"))
print("max_repeats өшірулі, max_steps = 5")
print(Agent(Stubborn(), tools, max_steps=5, max_repeats=10**9).run("Авторизация багтары?"))

# шығысы:
# max_repeats = 3
#   1-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 1)
#   2-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 2)
#   3-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 3)
# No progress, 3-қадам
# max_repeats өшірулі, max_steps = 5
#   1-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 1)
#   2-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 2)
#   3-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 3)
#   4-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 4)
#   5-қадам: search_issues{'label': 'auth'} -> [] (қатарынан: 5)
# Max iterations: 5 қадам
```


<p>
  Үшінші блок 9-бөлімдегі Plan-Execute-ті қайталайды. Жоспарлаушы да жалған модель: <code>auth</code> белгілемесі бар бірінші жоспарды ол көрмей жазады, қайта жоспарлағанда белгілемені 1-қадамның бақылауынан алады. Replan-сыз агент «баг жоқ» деп жауап береді, replan-мен 6 күнді табады.
</p>


```python
from datetime import date

LABELS = ["bug", "authentication", "ui", "docs", "question"]
DATES = {101: ("2026-03-03", "2026-03-05"), 118: ("2026-03-10", "2026-03-19"), 124: ("2026-03-12", "2026-03-16"),
         131: ("2026-03-20", "2026-03-21"), 140: ("2026-03-22", "2026-04-05")}

TOOLS = {
    "list_labels": lambda prev: LABELS,
    "search_issues": lambda prev, label: [DATES[n] for n in DATES] if label == "authentication" else [],
    "days": lambda prev: [(date.fromisoformat(c) - date.fromisoformat(o)).days for o, c in prev],
    "answer": lambda prev: f"орташа {sum(prev) / len(prev)} күн" if prev else "авторизация туралы жабық баг жоқ",
}


def planner(task, state=None):
    """LLM-жоспарлаушының жалған моделі. Бірінші жоспар бақылауларға дейін жазылады, белгілеме тапсырмадан болжанған."""
    if state is None:
        return [("list_labels", {}), ("search_issues", {"label": "auth"}), ("days", {}), ("answer", {})]
    labels = state["observations"][0]                     # 1-қадамның бақылауы
    label = next(l for l in labels if l.startswith("auth"))
    return state["plan"][:1] + [("search_issues", {"label": label}), ("days", {}), ("answer", {})]


def plan_execute(task, replan=True):
    state = {"version": 1, "plan": planner(task), "progress": 0, "observations": []}
    while state["progress"] < len(state["plan"]):         # айқын күй: plan, progress, step
        tool, args = state["plan"][state["progress"]]
        prev = state["observations"][-1] if state["observations"] else None
        result = TOOLS[tool](prev, **args)
        print(f"  v{state['version']} {state['progress'] + 1}-қадам: {tool}{args} -> {result}")
        if result == [] and replan:                        # бос нәтиже: жоспарды жоспарлаушыға қайтару
            state["plan"] = planner(task, state)
            state["version"] += 1
            continue
        state["observations"].append(result)
        state["progress"] += 1
    return state["observations"][-1]


print("replan-сыз:", plan_execute("Авторизация багтары?", replan=False))
print("replan-мен:", plan_execute("Авторизация багтары?"))

# шығысы:
#   v1 1-қадам: list_labels{} -> ['bug', 'authentication', 'ui', 'docs', 'question']
#   v1 2-қадам: search_issues{'label': 'auth'} -> []
#   v1 3-қадам: days{} -> []
#   v1 4-қадам: answer{} -> авторизация туралы жабық баг жоқ
# replan-сыз: авторизация туралы жабық баг жоқ
#   v1 1-қадам: list_labels{} -> ['bug', 'authentication', 'ui', 'docs', 'question']
#   v1 2-қадам: search_issues{'label': 'auth'} -> []
#   v2 2-қадам: search_issues{'label': 'authentication'} -> [('2026-03-03', '2026-03-05'), ('2026-03-10', '2026-03-19'), ('2026-03-12', '2026-03-16'), ('2026-03-20', '2026-03-21'), ('2026-03-22', '2026-04-05')]
#   v2 3-қадам: days{} -> [2, 9, 4, 1, 14]
#   v2 4-қадам: answer{} -> орташа 6.0 күн
# replan-мен: орташа 6.0 күн
```


<p>
  Бағдарламалауға арналған нақты агенттерде де, мысалы Claude Code пен агент режиміндегі Cursor-да, сол бөліктер бар. Ондағы модель нақты, құралдар файлдарды оқиды және түзетеді, код ішінен іздейді, терминалда команда іске қосады, ал цикл тапсырма шешілгенше немесе адам араласқанша айналады.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>агент бөлігі</th><th>мақала коды</th><th>Claude Code</th><th>Cursor (агент режимі)</th></tr>
  <tr><td>LLM</td><td><code>ScriptedLLM</code> (жалған модель)</td><td>Claude моделі</td><td>таңдалған модель</td></tr>
  <tr><td>құралдар</td><td><code>TOOLS</code>: функциялар</td><td>файлдарды оқу және түзету, іздеу, терминал</td><td>файлдарды оқу және түзету, іздеу, терминал</td></tr>
  <tr><td>цикл</td><td><code>run_agent</code>, <code>Agent.run</code></td><td>жауапқа дейінгі агенттік цикл</td><td>жауапқа дейінгі агенттік цикл</td></tr>
  <tr><td>ұзақ мерзімді жад</td><td>жоқ</td><td>жобадағы <code>CLAUDE.md</code> файлы</td><td>жоба ережелері (<code>.cursor/rules</code>)</td></tr>
  <tr><td>контексті сығу</td><td>жоқ</td><td><code>/compact</code> командасы және автоматты сығу</td><td>ұзақ чатты қысқаша баяндау</td></tr>
  <tr><td>рұқсаттар</td><td><code>TOOLS</code> тізімі</td><td>команда алдында рұқсат сұрау</td><td>команда алдында рұқсат сұрау</td></tr>
</table></div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кодта агенттік цикл он шақты жол алады: модельді шақыру, жауапта шақыру болса, оны орындап, нәтижесін контекстке қосып жазу, лимиттерді тексеру, қайталау. Қалғанының бәрін (қандай құралдар, қандай рұқсаттар, жадты қалай сақтау, қашан тоқтау) қаптама шешеді, агент әзірлеушілер дәл соны жазады.
</div>

---


## 12-бөлім. Жатқа қалпына келтіре алу керек

<div class="end-list">
  <ol>
    <li>LLM-ді бір рет шақыру промптты жауапқа айналдырады; білімі оқытылған күнінде қатып қалған, желіге және компания деректеріне қолы жетпейді. Құралдар, RAG және жад модельді тапсырма берілетін жүйеге айналдырады.</li>
    <li>Агент = қабылдау + пайымдау + әрекет. RPA пайымдаусыз, ережемен әрекет етеді. Агенттік деңгей адамсыз жасалатын қадамдар санымен өлшенеді: 0–3-деңгейлер.</li>
    <li>Қадамдардың ретін алдын ала сипаттауға болмаса, келесі қадам алдыңғысының нәтижесіне тәуелді болса және тоқтау шарты бар болса, агент керек. Әйтпесе pipeline немесе workflow.</li>
    <li>Эталон агент: LLM, құралдар, жад, әрекеттер; сыртында орта, «бақылау, әрекет, кері байланыс» циклі.</li>
    <li>Құралды шақыру: жүйелік хабарламадағы сипаттама, модель аты мен аргументтері бар JSON жазады, бағдарлама тексеріп, орындайды, нәтиже немесе қате <code>tool</code> хабарламасымен қайтады.</li>
    <li>Қысқа мерзімді жад контекстке тең: <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>. Толып кеткенде ескі қадамдарды сығады немесе алып тастайды, бірақ тапсырмаға тимейді. Ұзақ мерзімді жад сыртта жатады және контекстке мәтін болып салынады.</li>
    <li>Harness: промпт, құралдар, цикл, рұқсаттар, жад, тоқтату контроллері, тексерулер. Модель неғұрлым күшті болса, қаптама соғұрлым жұқа.</li>
    <li>ReAct: ой → әрекет → бақылау, күй контексте, лимит <code>max_steps</code>. Зерттеуге және бейтаныс ортаға жарайды.</li>
    <li>Plan-Execute: жоспарлаушы мен орындаушы, айқын plan / progress / step, күтпеген нәтижеде replan. Replan-сыз жоспар бірінші қадамнан кейін ескіреді.</li>
    <li>Циклден шығу: success, user feedback, max iterations, max tokens, max time, no progress. Оқылған және жазылған токендер <span class="math-inline" data-tex="S_n = n(c_0 + 150)"></span> <span class="math-inline" data-tex="+\ \Delta\,n(n-1)/2"></span> квадраттық түрде өседі.</li>
  </ol>
</div>

<p>
  Агенттегі модель GPT мен декодтау туралы мақалалардағыдай: ол бұрынғыша контекст бойынша келесі токенді жазады. Оны агент ететін екі нәрсе: осы мәтіннің бір бөлігін орындайтын бағдарлама және нәтижені контекстке қайтаратын цикл. Сондықтан агент қателескенде себебін екі жерден іздейді: модель контексте не көрді және бағдарлама оған не істеуге рұқсат берді.
</p>

<p class="tiny">
  Мақаладағы барлық сан шартты: бес issue-дың күндері (жабылғанша 2, 9, 4, 1 және 14 күн), белгілеме атаулары, хабарламалардың токенмен өлшемі (жүйе 900, бақылау 600), 8 000 токендік терезе, қадамдардың уақыты және виджет сценарийлері түсіндіру үшін ойдан алынған. Агент іске қосылған жоқ, GitHub-қа бірде-бір сұрау жіберілген жоқ; issue нөмірлері нақты openclaw репозиторийіне қатысты емес. Олардан шыққан барлық санды (орташа, медиана, контекст ұзындығы, токендер қосындысы, виджеттің тоқтаулары) скрипт есептеген, 11-бөлімнің коды сол деректерде орындалған. ReAct: S. Yao және т.б., «ReAct: Synergizing Reasoning and Acting in Language Models», 2022. Plan-Execute: L. Wang және т.б., «Plan-and-Solve Prompting», 2023.
</p>

