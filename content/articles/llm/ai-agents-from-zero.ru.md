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
  AI-агент устроен как программа, которая вызывает языковую модель в цикле: модель пишет, какой инструмент вызвать, программа его вызывает,
  результат возвращается модели, и так до ответа. На одной задаче (за сколько дней в репозитории закрывают баги про авторизацию) разберём
  по шагам, из чего состоит агент, как он вызывает инструменты, где хранит память, чем ReAct отличается от Plan-Execute и почему агенту нужны лимиты.
</p>

<p>
  В <a href="article.html?slug=language-models-intro">вводной статье о языковых моделях</a>, <a href="article.html?slug=gpt-pretraining-finetuning">статье про GPT</a> и <a href="article.html?slug=decoding-strategies">статье про декодирование</a> модель была генератором текста: по контексту она выдаёт распределение следующего токена, а декодер собирает из него ответ.
  Здесь ничего не меняется внутри модели. Меняется то, что вокруг: модель вызывают много раз, и часть её ответов программа исполняет как команды.
  Пойдём по порядку: от того, зачем вокруг LLM строят систему,
  до агентного цикла и условий выхода из него.
</p>

<p>
  Сквозной пример: агент изучает открытый репозиторий openclaw и отвечает, за сколько в среднем закрывают баги про авторизацию.
  Агент в статье нигде не запускается. Даты issues, имена меток и размеры контекста условные; каждое число при этом посчитано скриптом,
  а код в части 11 исполняется на тех же данных.
</p>

<div class="semantic-key">
  <span><i class="sk-blue"></i>действия и вызовы</span>
  <span><i class="sk-yellow"></i>наблюдения и данные</span>
  <span><i class="sk-red"></i>сбой, лимит, неверный ответ</span>
  <span><i class="sk-green"></i>модель, мысль, успех</span>
</div>

<div class="callout-blue">
  <strong>Цвета:</strong> зелёным в схемах обозначена модель и её мысли, синим действия и вызовы инструментов, жёлтым наблюдения
  (то, что вернули инструменты и среда), серым программа вокруг модели и системные сообщения, красным сбои, лимиты и неверные ответы.
</div>

<div class="callout-blue">
  <strong>Как работать с интерактивами:</strong> нажимайте «Далее» и смотрите на яркую часть схемы. Под схемой описание шага с числами.
  Стрелки ← → на клавиатуре работают, когда сцена в фокусе. В живых блоках нажимайте кнопки и двигайте ползунки.
</div>

---


## Часть 1. От промпта к задаче

<p>
  Сначала с LLM работали так: человек пишет запрос, модель пишет ответ. Модель обучена на большом корпусе текстов и хорошо делает атомарные вещи:
  понимает написанное, выделяет главное, пишет SQL-запрос или код на любом языке, объясняет то же другими словами. За несколько лет модели научились
  рассуждать по шагам, работать с картинками и звуком и вызывать инструменты.
</p>

<p>
  Но у одного вызова модели есть пределы, и их не снимает никакое качество модели. Знания заморожены датой обучения. Доступа к сети, к API и к закрытому контуру
  компании нет: модель умеет только писать текст. Прошлых разговоров она не помнит. Поэтому вокруг LLM начали строить систему:
  инструменты для атомарных действий, поиск по данным компании, память. Посмотрим пошагово, как из модели получается такая система.
</p>


<div class="stage" id="stageSystem" tabindex="0">
  <div class="stage-figure">
<svg id="sys" viewBox="0 0 960 480" role="img" aria-label="Вокруг LLM строят систему: инструменты, данные и память превращают модель в агента"><style>#sys { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="sys-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="sys-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="sys-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="sys-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="sys-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame" data-only="1"><rect x="140" y="16" width="680" height="396" rx="16" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="7 5"/><text x="160" y="42" font-size="14" fill="#5E5850" text-anchor="start" font-weight="700" letter-spacing="2">АГЕНТ</text></g><g data-key="io"><line x1="172" y1="217" x2="376" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#sys-arw)"/><line x1="584" y1="217" x2="786" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#sys-arw)"/></g><g data-key="io-a" data-only="1"><rect x="20" y="197" width="150" height="40" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="95" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Промпт</text><rect x="790" y="197" width="150" height="40" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="865" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Ответ</text></g><g data-key="io-b" data-only="1"><rect x="20" y="197" width="150" height="40" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="95" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Задача</text><rect x="790" y="197" width="150" height="40" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="865" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Решение</text></g><g data-key="llm"><rect x="380" y="175" width="200" height="84" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="480" y="214" font-size="22" fill="#111111" text-anchor="middle" font-weight="700">LLM</text><text x="480" y="235" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">знания до даты выхода</text></g><g data-key="links"><line x1="480" y1="98" x2="480" y2="171" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/><line x1="300" y1="328" x2="420" y2="262" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/><line x1="660" y1="328" x2="540" y2="262" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/></g><g data-key="lim" data-only="1"><circle cx="480" cy="135" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="475" y1="130" x2="485" y2="140" stroke="#C30B0A" stroke-width="2.2"/><line x1="475" y1="140" x2="485" y2="130" stroke="#C30B0A" stroke-width="2.2"/><text x="500" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">нет сети и API</text><circle cx="360" cy="295" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="355" y1="290" x2="365" y2="300" stroke="#C30B0A" stroke-width="2.2"/><line x1="355" y1="300" x2="365" y2="290" stroke="#C30B0A" stroke-width="2.2"/><text x="340" y="300" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">нет данных компании</text><circle cx="600" cy="295" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="595" y1="290" x2="605" y2="300" stroke="#C30B0A" stroke-width="2.2"/><line x1="595" y1="300" x2="605" y2="290" stroke="#C30B0A" stroke-width="2.2"/><text x="620" y="300" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">не помнит прошлое</text></g><g data-key="tools"><rect x="380" y="32" width="200" height="64" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="480" y="61" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Инструменты</text><text x="480" y="82" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">поиск, API, код</text><line x1="480" y1="98" x2="480" y2="171" stroke="#3576C0" stroke-width="1.8" marker-end="url(#sys-arb)"/></g><g data-key="data"><rect x="160" y="330" width="220" height="64" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="270" y="359" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Данные (RAG)</text><text x="270" y="380" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">документы компании</text><line x1="300" y1="328" x2="418" y2="263" stroke="#8F7406" stroke-width="1.8" marker-end="url(#sys-ary)"/></g><g data-key="mem"><rect x="580" y="330" width="220" height="64" rx="10" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.5"/><text x="690" y="359" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Память</text><text x="690" y="380" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">прошлые шаги и выводы</text><line x1="660" y1="328" x2="542" y2="263" stroke="#C30B0A" stroke-width="1.8" marker-end="url(#sys-arr)"/></g><g data-key="cap1" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">запрос и ответ на естественном языке, один вызов модели</text></g><g data-key="cap2" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">модель знает только то, что было в обучающих текстах</text></g><g data-key="cap3" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">модель пишет текст вызова, программа его исполняет</text></g><g data-key="cap4" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">нужные документы находятся поиском и кладутся в промпт</text></g><g data-key="cap5" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">краткосрочная: текущая задача; долгосрочная: прошлый опыт</text></g><g data-key="cap6" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">задача на входе, система из модели и обвязки, решение на выходе</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="io io-a llm cap1" data-focus="llm">
      <div class="step-kicker">Шаг 1 · промпт</div>
      <h4>Как всё началось: промпт, модель, ответ</h4>
      <p>Первый способ работы с LLM: запрос на естественном языке и ответ на нём же. Модель упаковала знания из большого корпуса текстов и хорошо решает атомарные задачи: понять написанное, выделить главное, написать SQL-запрос или код, объяснить то же другими словами.</p><p>Один вызов модели, текст на входе, текст на выходе. Всё, что модель знает о вопросе, лежит либо в её параметрах, либо в промпте.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm links lim cap2" data-focus="lim">
      <div class="step-kicker">Шаг 2 · пределы</div>
      <h4>Чего модель не может сама</h4>
      <p>Знания модели заморожены датой обучения: про вчерашний коммит она не знает. Она не ходит в сеть и не вызывает API, потому что умеет только писать текст. Она не видит закрытый контур компании: базы, документы, тикеты. И она не помнит прошлые разговоры, если их не положить в промпт.</p><p>Три красных креста стоят там, где к модели подключат недостающее.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools cap3" data-focus="tools">
      <div class="step-kicker">Шаг 3 · инструменты</div>
      <h4>Инструменты дают модели руки</h4>
      <p>Модель обучили писать, кроме ответа, ещё и запрос на действие: «вызови поиск с такими параметрами». Программа вокруг модели находит такой запрос, выполняет его и возвращает результат текстом. Так модель достаёт свежие данные и меняет что-то во внешнем мире, оставаясь генератором текста.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools data cap4" data-focus="data">
      <div class="step-kicker">Шаг 4 · данные</div>
      <h4>Данные компании приходят через поиск</h4>
      <p>Документы компании не помещаются в промпт целиком. Их режут на куски, по вопросу находят несколько подходящих и вставляют в промпт перед вопросом. Этот приём называют RAG (retrieval-augmented generation): ответ опирается на найденный текст, а не только на память модели.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools data mem cap5" data-focus="mem">
      <div class="step-kicker">Шаг 5 · память</div>
      <h4>Память связывает шаги и сессии</h4>
      <p>Краткосрочная память держит текущую задачу: что уже сделано, что вернули инструменты. Долгосрочная хранит то, что пригодится в другой раз: предпочтения пользователя, выводы прошлых запусков. Обе в итоге попадают в промпт, другого входа у модели нет.</p>
    </div>
    <div class="step-panel" data-on="frame io io-b llm tools data mem cap6" data-focus="frame io-b">
      <div class="step-kicker">Шаг 6 · агент</div>
      <h4>Задача, агент, решение</h4>
      <p>Вместе получается система, которой дают не промпт, а задачу, и получают не ответ, а решение. Внутри та же LLM, но она вызывается много раз: решает, какой инструмент нужен, читает результат, решает снова.</p><p>Задачу разбивают на атомарные куски, каждый из которых модель уже умеет: найти, прочитать, посчитать, написать. Дальше разберём, когда такая система называется агентом.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> один вызов LLM превращает промпт в ответ и знает только то, что было в обучающих текстах. Инструменты, поиск по данным (RAG) и память
  подключают к модели внешний мир, и тогда на вход системе можно дать задачу, а на выходе получить решение. Внутри по-прежнему генератор текста,
  который вызывается много раз.
</div>

---


## Часть 2. Что такое агент

<p>
  Слово «агент» старше LLM. В 1990-х так называли автономные программы, которые сами решают свою задачу, и определяли их тремя частями:
  восприятие (агент наблюдает среду), рассуждение (принимает решение) и действие (меняет среду). Определение подходит и сегодня:
  у LLM-агента наблюдения приходят текстом, решение пишет модель, действия выполняют инструменты.
</p>

<p>
  Рядом с агентами живёт RPA (robotic process automation): скриптовая автоматизация без рассуждения. Разницу хорошо видно на отоплении с уличным датчиком.
  RPA работает по правилу: температура опустилась, подняли мощность; дошли до максимума, держим максимум. Агент учитывает больше одного входа
  и может поменять поведение, когда видит то, чего правило не предусмотрело.
</p>



### Считаем руками: правило RPA

<p>
  Пусть котельная получает температуру с уличного датчика <span class="math-inline" data-tex="T"></span> (в градусах) и выставляет мощность отопления <span class="math-inline" data-tex="P"></span> в процентах по правилу:
  база 30 %, плюс 3 % за каждый градус мороза, но не больше 100 %. Правило пишут один раз, дальше оно работает само.
</p>


<div class="worked-example">
<div class="worked-label">Мощность по правилу на трёх замерах</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="P = \min(100,\ 30 - 3T)"></div><div class="worked-trace-note">минус перед <span class="math-inline" data-tex="3T"></span>: при морозе <span class="math-inline" data-tex="T &lt; 0"></span>, и <span class="math-inline" data-tex="-3T"></span> положительно</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -5</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-5) = 30 + 15 = 45"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -8</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-8) = 30 + 24 = 54"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -12</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-12) = 30 + 36 = 66"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">предел</div><div class="math-display worked-trace-math" data-tex="30 - 3T = 100 \;\Rightarrow\; T = -\tfrac{70}{3} \approx -23{,}3"></div><div class="worked-trace-note">с этого мороза правило всегда выдаёт максимум</div></div>
</div>
<p class="worked-reading">Правило не знает, что открыто окно, что ночью обещают −20 или что в доме никого нет. Оно отвечает на один вход одной формулой.</p>
</div>

<p>
  Агент на месте правила получил бы прогноз погоды, датчики в комнатах и расписание жильцов и сам решал бы, что делать: протопить заранее перед ночным морозом
  или убавить отопление в пустом доме. Рассуждение нужно там, где одной формулы мало.
</p>

<p>
  Строгой границы между «агентом» и «не агентом» нет, поэтому удобнее шкала агентности: от статичного ответа модели (уровень 0) до автономной системы (уровень 3).
  Посмотрим пошагово, как одна и та же задача про баги авторизации выглядит на каждом уровне.
</p>


<div class="stage" id="stageLevels" tabindex="0">
  <div class="stage-figure">
<svg id="lvl" viewBox="0 0 960 490" role="img" aria-label="Шкала агентности: каждый уровень на своём шаге, в конце все четыре рядом с метрикой"><style>#lvl { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lvl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lvl-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lvl-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="lvl-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="lvl-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="v0" data-only="1"><g data-key="v0f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="110" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="129" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">вопрос</text><line x1="107" y1="139" x2="107" y2="170" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="172" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="191" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="201" x2="107" y2="232" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="234" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="253" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ответ</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">уровень 0</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Статичный ответ</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НА НАШЕЙ ЗАДАЧЕ</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Репозиторий не видит:</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">назовёт правдоподобное</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">число или откажется</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">шагов без человека</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">нет шагов</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="70" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">0</text><text x="60" y="486" font-size="12.5" fill="#111111" text-anchor="start" font-weight="700">Статичный ответ</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Инструменты</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Цикл рассуждений</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Автономная система</text></g><g data-key="v1" data-only="1"><g data-key="v1f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">вопрос</text><line x1="107" y1="125" x2="107" y2="134" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="136" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="155" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="165" x2="107" y2="174" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="176" width="160" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="107" y="195" font-size="12.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues</text><line x1="107" y1="205" x2="107" y2="214" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="216" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="235" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="245" x2="107" y2="254" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="256" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="275" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ответ</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">уровень 1</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Инструменты</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НА НАШЕЙ ЗАДАЧЕ</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Один поиск, один ответ.</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Ошиблась с меткой:</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">ответ неверный</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">шагов без человека</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1 вызов</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Статичный ответ</text><circle cx="343.3" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="343.3" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="343.3" y="486" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">Инструменты</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Цикл рассуждений</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Автономная система</text></g><g data-key="v2" data-only="1"><g data-key="v2f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">вопрос</text><line x1="107" y1="125" x2="107" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="17" y="150" width="180" height="106" rx="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><rect x="37" y="162" width="140" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="181" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">мысль</text><rect x="37" y="214" width="140" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="107" y="233" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">действие</text><line x1="77" y1="191" x2="77" y2="211" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><line x1="137" y1="213" x2="137" y2="193" stroke="#3576C0" stroke-width="1.4" marker-end="url(#lvl-arb)"/><text x="191" y="205" font-size="13" fill="#3576C0" text-anchor="end" font-weight="700">×N</text><line x1="107" y1="257" x2="107" y2="278" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="282" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="301" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ответ</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">уровень 2</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Цикл рассуждений</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НА НАШЕЙ ЗАДАЧЕ</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Ищет, читает результат,</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">меняет запрос, считает,</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">сам решает, когда хватит</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">шагов без человека</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3–10 шагов</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Статичный ответ</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Инструменты</text><circle cx="616.6" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="616.6" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="616.6" y="486" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">Цикл рассуждений</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Автономная система</text></g><g data-key="v3" data-only="1"><g data-key="v3f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">расписание</text><line x1="107" y1="125" x2="107" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="150" width="160" height="46" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><text x="107" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">агент уровня 2</text><line x1="107" y1="197" x2="107" y2="218" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="222" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="241" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">отчёт, тикеты</text><line x1="107" y1="251" x2="107" y2="272" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="276" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="295" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">следующий запуск</text><path d="M 189 290 C 211 250, 211 150, 189 110" fill="none" stroke="#3576C0" stroke-width="1.5" marker-end="url(#lvl-arb)"/></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">уровень 3</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Автономная система</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НА НАШЕЙ ЗАДАЧЕ</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Работает по расписанию:</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">раз в неделю считает</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">метрики и пишет отчёт</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">шагов без человека</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">сотни шагов</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Статичный ответ</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Инструменты</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Цикл рассуждений</text><circle cx="889.9" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="889.9" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="899.9" y="486" font-size="12.5" fill="#111111" text-anchor="end" font-weight="700">Автономная система</text></g><g data-key="all" data-only="1"><rect x="26" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="133" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">уровень 0</text><text x="133" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Статичный ответ</text><rect x="53" y="110" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="133" y="129" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">вопрос</text><line x1="133" y1="139" x2="133" y2="170" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="53" y="172" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="133" y="191" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="133" y1="201" x2="133" y2="232" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="53" y="234" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="133" y="253" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ответ</text><text x="42" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Репозиторий не видит:</text><text x="42" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">назовёт правдоподобное</text><text x="42" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">число или откажется</text><rect x="250" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="357" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">уровень 1</text><text x="357" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Инструменты</text><rect x="277" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="357" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">вопрос</text><line x1="357" y1="125" x2="357" y2="134" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="136" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="357" y="155" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="357" y1="165" x2="357" y2="174" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="176" width="160" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="357" y="195" font-size="12.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues</text><line x1="357" y1="205" x2="357" y2="214" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="216" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="357" y="235" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="357" y1="245" x2="357" y2="254" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="256" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="357" y="275" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ответ</text><text x="266" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Один поиск, один ответ.</text><text x="266" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Ошиблась с меткой:</text><text x="266" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">ответ неверный</text><rect x="474" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="581" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">уровень 2</text><text x="581" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Цикл рассуждений</text><rect x="501" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="581" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">вопрос</text><line x1="581" y1="125" x2="581" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="491" y="150" width="180" height="106" rx="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><rect x="511" y="162" width="140" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="581" y="181" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">мысль</text><rect x="511" y="214" width="140" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="581" y="233" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">действие</text><line x1="551" y1="191" x2="551" y2="211" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><line x1="611" y1="213" x2="611" y2="193" stroke="#3576C0" stroke-width="1.4" marker-end="url(#lvl-arb)"/><text x="665" y="205" font-size="13" fill="#3576C0" text-anchor="end" font-weight="700">×N</text><line x1="581" y1="257" x2="581" y2="278" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="501" y="282" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="581" y="301" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">ответ</text><text x="490" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Ищет, читает результат,</text><text x="490" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">меняет запрос, считает,</text><text x="490" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">сам решает, когда хватит</text><rect x="698" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="805" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">уровень 3</text><text x="805" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Автономная система</text><rect x="725" y="96" width="160" height="28" rx="7" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="805" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">расписание</text><line x1="805" y1="125" x2="805" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="150" width="160" height="46" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><text x="805" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">агент уровня 2</text><line x1="805" y1="197" x2="805" y2="218" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="222" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="805" y="241" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">отчёт, тикеты</text><line x1="805" y1="251" x2="805" y2="272" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="276" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="805" y="295" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">следующий запуск</text><path d="M 887 290 C 909 250, 909 150, 887 110" fill="none" stroke="#3576C0" stroke-width="1.5" marker-end="url(#lvl-arb)"/><text x="714" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Работает по расписанию:</text><text x="714" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">раз в неделю считает</text><text x="714" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">метрики и пишет отчёт</text><g data-key="met"><rect x="26" y="438" width="886" height="40" rx="9" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="133" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">нет шагов</text><text x="357" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">1 вызов</text><text x="581" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">3–10 шагов</text><text x="805" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">сотни шагов</text></g></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="v0 v0f" data-focus="v0f">
      <div class="step-kicker">Шаг 1 · уровень 0</div>
      <h4>Статичный ответ LLM</h4>
      <p>Дадим всем уровням одну задачу: за сколько дней в openclaw закрывают баги про авторизацию. Уровень 0 это модель без обвязки. Репозитория она не видит, поэтому либо честно откажется, либо назовёт правдоподобное число, которое ни на чём не основано.</p>
    </div>
    <div class="step-panel" data-on="v1 v1f" data-focus="v1f">
      <div class="step-kicker">Шаг 2 · уровень 1</div>
      <h4>Один вызов инструмента</h4>
      <p>Модели дали поиск по issues. Она пишет один вызов <code>search_issues</code>, получает список и отвечает по нему. Это уже полезно, но путь жёсткий: если модель угадала метку неверно и поиск вернул пустой список, ответ будет «багов нет», исправить запрос некому.</p>
    </div>
    <div class="step-panel" data-on="v2 v2f" data-focus="v2f">
      <div class="step-kicker">Шаг 3 · уровень 2</div>
      <h4>Цикл мыслей и действий</h4>
      <p>Модель вызывается в цикле: подумала, вызвала инструмент, прочитала результат, подумала снова. Пустой список становится поводом проверить метки и повторить поиск. Сколько будет шагов, заранее неизвестно: модель сама решает, когда данных хватает для ответа. Такой цикл подробно разобран в части 8.</p>
    </div>
    <div class="step-panel" data-on="v3 v3f" data-focus="v3f">
      <div class="step-kicker">Шаг 4 · уровень 3</div>
      <h4>Автономная система</h4>
      <p>Цикл уровня 2 запускается без человека: по расписанию или по событию. Раз в неделю агент считает метрики репозитория, пишет отчёт, открывает тикеты на подозрительные баги. Человек читает результат, но не сидит рядом с каждым шагом.</p>
    </div>
    <div class="step-panel" data-on="all met" data-focus="met">
      <div class="step-kicker">Шаг 5 · все уровни</div>
      <h4>Сколько шагов система делает без человека</h4>
      <p>Уровни удобно сравнивать одной метрикой: сколько шагов (или сколько времени) система работает сама до вмешательства человека. У уровня 0 шагов нет, у уровня 1 один вызов, у уровня 2 столько, сколько нужно задаче, у уровня 3 сотни между проверками человека.</p><p>Числа в нижней строке ориентировочные: метрика описывает тип системы, а не точное значение.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Спорить, какой уровень считать агентом, бесполезно: на практике это никого не волнует. Полезнее другой вопрос: какой уровень нужен
  вашей задаче. Ему посвящена следующая часть.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> агент воспринимает среду, рассуждает и действует; RPA действует по жёсткому правилу вроде <span class="math-inline" data-tex="P = \min(100,\ 30 - 3T)"></span> и не рассуждает.
  Агентность измеряют числом шагов, которые система делает без человека: 0 у статичного ответа, 1 вызов у модели с инструментом, столько, сколько нужно задаче,
  у цикла рассуждений, сотни у автономной системы.
</div>

---


## Часть 3. Агент, workflow или pipeline

<p>
  В реальных проектах LLM чаще встраивают не в агента, а в workflow. Workflow подходит, когда известно и что мы хотим получить, и как: шаги нарисованы заранее
  графом, LLM стоит в отдельных узлах (классифицировать заявку, написать ответ). Агент нужен, когда что хотим известно, а как, заранее не всегда понятно.
  Четыре типа систем различаются тем, кто выбирает следующий шаг и когда всё заканчивается:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>тип</th><th>кто выбирает следующий шаг</th><th>когда останавливается</th></tr>
  <tr><td>чатбот</td><td>пользователь</td><td>конец сессии</td></tr>
  <tr><td>pipeline</td><td>никто: фиксированный список шагов</td><td>конец списка</td></tr>
  <tr><td>workflow</td><td>условие в узле графа</td><td>конец графа</td></tr>
  <tr><td>agent</td><td>LLM на каждом шаге</td><td>правила: бюджет, качество</td></tr>
</table></div>

<p>
  Отсюда три вопроса, по которым решают, нужен ли агент. Можно ли заранее описать порядок шагов? Если да, агент не нужен: хватит pipeline или workflow.
  Зависит ли следующий шаг непредсказуемо от результата предыдущего? Если да, это задача для агента. Есть ли понятное условие остановки? Без него агент
  будет работать, пока не кончится бюджет.
</p>


<div class="sv-live" id="decLive">
  <div class="sv-live-head"><strong>Интерактив: агент или нет?</strong>
    <p>Выберите задачу или ответьте на три вопроса сами. Рамкой отмечен вопрос, который решил дело, синим строка таблицы с подходящим типом системы.</p></div>
  <div class="sv-btns" id="decTasks" style="margin-top:14px"></div>
  <div id="decQs" style="margin-top:10px"><div class="ag-q" data-q="0"><span>1. Можно ли заранее описать порядок шагов?</span><span class="ag-seg"><button type="button" data-v="1">да</button><button type="button" data-v="0">нет</button></span></div><div class="ag-q" data-q="1"><span>2. Зависит ли следующий шаг непредсказуемо от результата предыдущего?</span><span class="ag-seg"><button type="button" data-v="1">да</button><button type="button" data-v="0">нет</button></span></div><div class="ag-q" data-q="2"><span>3. Есть ли понятное условие остановки?</span><span class="ag-seg"><button type="button" data-v="1">да</button><button type="button" data-v="0">нет</button></span></div></div>
  <div class="ag-verdict" id="decVerdict"></div>
  <div class="dt-table" style="margin:0"><table class="ag-tab"><tr><th>тип</th><th>принцип работы</th><th>когда останавливается</th></tr><tr data-t="chat"><td>Чатбот</td><td>Поток ведёт пользователь</td><td>Конец сессии</td></tr><tr data-t="pipe"><td>Pipeline</td><td>Фиксированный список шагов</td><td>Конец списка</td></tr><tr data-t="flow"><td>Workflow</td><td>Граф с условиями</td><td>Конец графа</td></tr><tr data-t="agent"><td>Agent</td><td>LLM выбирает действие на каждом шаге</td><td>Правила: бюджет, качество</td></tr></table></div>
</div>
<script>
(function () {
  var root = document.getElementById('decLive'); if (!root) return;
  var T = [["Ответить студенту на вопрос по лекции", [1, 0, 1], "chat", "Один вопрос, один ответ; следующий вопрос задаёт человек."], ["Каждое утро выгрузить продажи и отправить отчёт в чат", [1, 0, 1], "pipe", "Шаги всегда одни и те же и идут подряд: выгрузить, посчитать, отправить."], ["Разобрать входящую заявку: определить тип и передать в нужный отдел", [1, 0, 1], "flow", "Порядок известен, но есть ветвления: тип заявки выбирает ветку графа. LLM можно поставить в узел «определить тип»."], ["Найти, почему падает тест в репозитории", [0, 1, 1], "agent", "Что читать дальше, зависит от того, что нашлось в прошлом файле. Остановка понятна: тест проходит."], ["Разобраться в репозитории openclaw: частые проблемы и время закрытия багов авторизации", [0, 1, 1], "agent", "Сквозная задача статьи: что искать, становится ясно по ходу, остановка наступает, когда есть оба числа."], ["Улучшать код, пока он не станет идеальным", [0, 1, 0], "bad", "«Идеальный» нельзя проверить кодом или тестом."]];
  var cur = 4, ans = T[4][1].slice();
  var tasks = document.getElementById('decTasks');
  T.forEach(function (x, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = x[0];
    b.addEventListener('click', function () { cur = i; ans = x[1].slice(); draw(); }); tasks.appendChild(b); });
  root.querySelectorAll('.ag-q').forEach(function (row) { var q = +row.getAttribute('data-q');
    row.querySelectorAll('button').forEach(function (b) { b.addEventListener('click', function () { ans[q] = +b.getAttribute('data-v'); cur = -1; draw(); }); }); });
  function decide(a) {
    if (a[0]) return ['no', 0, null, 'Не агент', 'Порядок шагов известен заранее. Хватит фиксированного списка (pipeline) или графа с условиями (workflow); LLM можно поставить внутрь отдельных шагов.'];
    if (!a[1]) return ['no', 1, 'chat', 'Скорее не агент', 'Шаги заранее не расписать, но и от результатов они не зависят. Обычно это значит, что поток ведёт человек: хватит чатбота.'];
    if (!a[2]) return ['bad', 2, null, 'Агент без условия остановки', 'Шаги зависят от результатов, но непонятно, когда закончить. Такой цикл крутится до бюджета. Сначала сформулируйте проверку успеха.'];
    return ['ok', 2, 'agent', 'Агент', 'Шаги нельзя расписать заранее, каждый зависит от предыдущего результата, а момент остановки проверяется. Это задача для агентного цикла.'];
  }
  var NAME = {chat: 'Не агент: чатбот', pipe: 'Не агент: pipeline', flow: 'Не агент: workflow'};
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
  <strong>Главная мысль части:</strong> агент оправдан, когда порядок шагов заранее не описать, следующий шаг зависит от результата предыдущего и есть проверяемое условие остановки.
  Если порядок известен, надёжнее и дешевле pipeline или workflow с LLM внутри узлов.
</div>

---


## Часть 4. Анатомия агента

<p>
  Агент устроен как система из нескольких частей вокруг модели. Такую схему называют эталонным агентом: LLM в центре, инструменты, память и действия,
  включая планирование. Снаружи у агента среда, с которой он взаимодействует. Посмотрим пошагово, как части собираются в схему и как они выглядят на нашей задаче.
</p>


<div class="stage" id="stageAnatomy" tabindex="0">
  <div class="stage-figure">
<svg id="ana" viewBox="0 0 960 430" role="img" aria-label="Эталонный агент: LLM, инструменты, память, действия и среда"><style>#ana { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ana-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ana-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ana-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ana-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ana-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="20" y="20" width="620" height="385" rx="14" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="6 5"/><text x="40" y="46" font-size="14" fill="#5E5850" text-anchor="start" font-weight="700" letter-spacing="2">АГЕНТ</text></g><g data-key="llm"><rect x="220" y="50" width="220" height="70" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="330" y="82" font-size="22" fill="#111111" text-anchor="middle" font-weight="700">LLM</text><text x="330" y="103" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">читает текст, пишет текст</text></g><g data-key="tools"><path d="M 262 122 L 182 166" stroke="#5E5850" stroke-width="1.6" marker-start="url(#ana-arw)" marker-end="url(#ana-arw)"/><rect x="40" y="170" width="250" height="120" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="165" y="196" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Инструменты</text><g data-key="tools-gen" data-only="1"><text x="165" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">веб-поиск, база данных</text><text x="165" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">наш API, чужой API</text><text x="165" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">консоль, файлы, код</text></g><g data-key="tools-ex" data-only="1"><text x="165" y="228" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">list_labels()</text><text x="165" y="254" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(…)</text><text x="165" y="280" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(код)</text></g></g><g data-key="mem"><path d="M 398 122 L 478 166" stroke="#5E5850" stroke-width="1.6" marker-start="url(#ana-arw)" marker-end="url(#ana-arw)"/><rect x="370" y="170" width="250" height="120" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="495" y="196" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Память</text><g data-key="mem-gen" data-only="1"><text x="495" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">краткосрочная: контекст</text><text x="495" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">долгосрочная: знания,</text><text x="495" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">предпочтения, опыт</text></g><g data-key="mem-ex" data-only="1"><text x="495" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">история шагов задачи</text><text x="495" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">заметка с прошлого раза:</text><text x="495" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">метка «authentication»</text></g></g><g data-key="act"><line x1="330" y1="122" x2="330" y2="316" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ana-arw)"/><rect x="220" y="320" width="220" height="70" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="330" y="348" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Действия</text><g data-key="act-gen" data-only="1"><text x="330" y="372" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">план, решение, адаптация</text></g><g data-key="act-ex" data-only="1"><text x="330" y="372" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">запрос к GitHub, расчёт</text></g></g><g data-key="env"><rect x="700" y="50" width="240" height="340" rx="12" fill="#FBFAF7" stroke="#8A8A95" stroke-width="1.3" stroke-dasharray="5 4"/><text x="820" y="80" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Среда</text><line x1="698" y1="85" x2="444" y2="85" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ana-arb)"/><text x="570" y="76" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="400">наблюдение</text><line x1="442" y1="355" x2="696" y2="355" stroke="#C30B0A" stroke-width="1.8" marker-end="url(#ana-arr)"/><text x="570" y="346" font-size="13" fill="#C30B0A" text-anchor="middle" font-weight="400">действие</text><g data-key="env-gen" data-only="1"><text x="820" y="130" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">всё, с чем работает</text><text x="820" y="154" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">агент: файлы, сайты,</text><text x="820" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">базы, люди</text><text x="820" y="300" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">обратная связь:</text><text x="820" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">стало ли ближе</text><text x="820" y="344" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">к цели</text></g><g data-key="env-ex" data-only="1"><text x="820" y="130" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">репозиторий openclaw:</text><text x="820" y="154" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">issues, метки, даты</text><text x="820" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">открытия и закрытия</text><text x="820" y="300" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">обратная связь:</text><text x="820" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">5 issues нашлись,</text><text x="820" y="344" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">число посчитано</text></g></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame llm tools-gen mem-gen act-gen env-gen" data-focus="llm">
      <div class="step-kicker">Шаг 1 · ядро</div>
      <h4>LLM читает текст и пишет текст</h4>
      <p>В центре агента та же модель, что в статьях про GPT и декодирование: по контексту она выдаёт следующий токен. Сама по себе она не видит файлов, не ходит в интернет и не помнит прошлый разговор. Всё, что она знает о задаче, должно лежать в её контексте.</p><p>Остальные четыре части схемы нужны, чтобы этот текст на входе и на выходе превратился в работу с внешним миром.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools tools-gen mem-gen act-gen env-gen" data-focus="tools">
      <div class="step-kicker">Шаг 2 · инструменты</div>
      <h4>Инструменты: функции, которые модель просит вызвать</h4>
      <p>Инструмент описывается именем, назначением и параметрами. Модель пишет текст вида «вызови search_issues с меткой X», программа вокруг модели выполняет вызов и возвращает результат текстом. Инструментом может быть что угодно с понятным входом и выходом: веб-поиск, запрос к базе, своё или чужое API, консоль в изолированном окружении.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem tools-gen mem-gen act-gen env-gen" data-focus="mem">
      <div class="step-kicker">Шаг 3 · память</div>
      <h4>Память: краткосрочная в контексте, долгосрочная снаружи</h4>
      <p>Краткосрочная память равна контексту: задача, прошлые шаги, результаты инструментов. Окно контекста конечно, и длинная задача рано или поздно в него не влезет (часть 6). Долгосрочная память лежит вне модели, в файле или базе, и подгружается в контекст поиском.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act tools-gen mem-gen act-gen env-gen" data-focus="act">
      <div class="step-kicker">Шаг 4 · действия</div>
      <h4>Действия: план, решение, исполнение, адаптация</h4>
      <p>На каждом шаге модель решает, что делать дальше: составить или поправить план, вызвать инструмент, ответить пользователю. Адаптация означает смену действий после обратной связи: инструмент вернул пустой список, значит, запрос надо переписать.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act env tools-gen mem-gen act-gen env-gen" data-focus="env">
      <div class="step-kicker">Шаг 5 · среда</div>
      <h4>Среда отвечает на действия наблюдениями</h4>
      <p>Среда включает всё, с чем работает агент. Агент совершает действие, среда меняется или отвечает, ответ приходит в контекст как наблюдение, и по нему видно, стало ли ближе к цели.</p><p>В обучении с подкреплением эти три вещи называют observation, action и reward. У LLM-агента reward обычно не число, а проверка: тесты прошли, ответ найден.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act env tools-ex mem-ex act-ex env-ex" data-focus="tools-ex mem-ex act-ex env-ex">
      <div class="step-kicker">Шаг 6 · на задаче</div>
      <h4>Те же пять частей на вопросе про баги авторизации</h4>
      <p>Задача: за сколько дней в среднем в openclaw закрывают баги про авторизацию. Инструменты: <code>list_labels</code>, <code>search_issues</code>, <code>python</code>. Среда: репозиторий с issues и датами. Память: история шагов этой задачи и заметка с прошлого запуска о том, как называется метка.</p><p>Подписи внутри прямоугольников сменились, а схема осталась той же. Это и называют эталонным агентом: набор частей не зависит от задачи, меняется только их наполнение.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> агент состоит из LLM, инструментов, памяти и действий и взаимодействует со средой циклом «наблюдение, действие, обратная связь».
  Набор частей одинаков для любой задачи: у нас инструменты <code>list_labels</code>, <code>search_issues</code>, <code>python</code>, среда это репозиторий, память хранит историю шагов и имя метки.
</div>

---


## Часть 5. Как модель вызывает инструмент

<p>
  Самое загадочное в агенте для новичка: как генератор текста отправляет HTTP-запрос. Никак. Модель пишет текст, который описывает вызов, а исполняет его
  обычная программа вокруг модели. Посмотрим пошагово один вызов <code>search_issues</code>: кто что пишет и что в итоге оказывается в контексте модели.
</p>


<div class="stage" id="stageCall" tabindex="0">
  <div class="stage-figure">
<svg id="cal" viewBox="0 0 960 520" role="img" aria-label="Один вызов инструмента: модель пишет текст вызова, программа проверяет и исполняет его, результат возвращается в контекст"><style>#cal { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="cal-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cal-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cal-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="cal-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="cal-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="lanes"><rect x="50" y="16" width="200" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="150" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Модель</text><text x="150" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM</text><line x1="150" y1="74" x2="150" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="lanes"><rect x="380" y="16" width="200" height="56" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="480" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Программа</text><text x="480" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">harness</text><line x1="480" y1="74" x2="480" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="lanes"><rect x="710" y="16" width="200" height="56" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="810" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">GitHub API</text><text x="810" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">среда</text><line x1="810" y1="74" x2="810" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="a1"><line x1="476" y1="98" x2="154" y2="98" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="315" y="90" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">описания инструментов и задача</text></g><g data-key="a2"><line x1="154" y1="140" x2="476" y2="140" stroke="#3576C0" stroke-width="1.8" marker-end="url(#cal-arb)"/><text x="315" y="132" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">текст с вызовом</text></g><g data-key="a3"><line x1="484" y1="182" x2="806" y2="182" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="645" y="174" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">HTTP-запрос</text></g><g data-key="a4"><line x1="806" y1="224" x2="484" y2="224" stroke="#8F7406" stroke-width="1.8" marker-end="url(#cal-ary)"/><text x="645" y="216" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">JSON: 5 issues</text></g><g data-key="a5"><line x1="476" y1="266" x2="154" y2="266" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="315" y="258" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">сообщение tool в контексте</text></g><g data-key="panel"><rect x="30" y="316" width="900" height="190" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОПИСАНИЕ ИНСТРУМЕНТА В СИСТЕМНОМ СООБЩЕНИИ</text><text x="50" y="374" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;search_issues&quot;,</text><text x="50" y="400" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;description&quot;: &quot;Поиск issues репозитория по метке&quot;,</text><text x="50" y="426" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;parameters&quot;: {&quot;label&quot;: &quot;строка: имя метки&quot;,</text><text x="50" y="452" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">                &quot;state&quot;: &quot;open или closed&quot;}}</text></g><g data-key="p2" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОТВЕТ МОДЕЛИ</text><text x="50" y="374" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;tool&quot;: &quot;search_issues&quot;,</text><text x="50" y="400" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;args&quot;: {&quot;label&quot;: &quot;authentication&quot;,</text><text x="50" y="426" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">          &quot;state&quot;: &quot;closed&quot;}}</text><text x="560" y="374" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">Обычный текст, который модель</text><text x="560" y="398" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">сгенерировала токен за токеном,</text><text x="560" y="422" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">как любой другой ответ.</text></g><g data-key="p3" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПРОВЕРКА И ИСПОЛНЕНИЕ</text><text x="50" y="374" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ инструмент search_issues есть в списке</text><text x="50" y="399" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ label: строка</text><text x="50" y="424" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ state: одно из open, closed</text><text x="50" y="470" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">GET /repos/openclaw/openclaw/issues?labels=authentication&amp;state=closed</text></g><g data-key="p4" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОТВЕТ GITHUB (СОКРАЩЁН)</text><text x="50" y="374" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">[{&quot;number&quot;: 101, &quot;created_at&quot;: &quot;2026-03-03&quot;, &quot;closed_at&quot;: &quot;2026-03-05&quot;, …},</text><text x="50" y="400" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> {&quot;number&quot;: 118, &quot;created_at&quot;: &quot;2026-03-10&quot;, &quot;closed_at&quot;: &quot;2026-03-19&quot;, …},</text><text x="50" y="426" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> … ещё 3 issues …]</text><text x="50" y="470" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">Полный ответ API в десятки раз длиннее: тексты, авторы, ссылки. Программа оставляет нужные поля.</text></g><g data-key="p5" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КОНТЕКСТ ПЕРЕД СЛЕДУЮЩИМ ВЫЗОВОМ МОДЕЛИ</text><text x="50" y="374" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">system:    роль, описания инструментов</text><text x="50" y="400" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">user:      задача</text><text x="50" y="426" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, …}</text><text x="50" y="452" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool:      5 issues: номер, открыт, закрыт</text></g><g data-key="p6" data-only="1"><text x="50" y="342" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ОШИБКА ТОЖЕ НАБЛЮДЕНИЕ</text><text x="50" y="374" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, &quot;args&quot;: {&quot;label&quot;: &quot;auth&quot;, &quot;state&quot;: &quot;done&quot;}}</text><text x="50" y="404" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool:      ошибка: state должен быть open или closed</text><text x="50" y="434" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, &quot;args&quot;: {&quot;label&quot;: &quot;auth&quot;, &quot;state&quot;: &quot;closed&quot;}}</text><text x="50" y="478" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">Программа не падает, а возвращает текст ошибки модели. На следующем шаге модель исправляет вызов.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lanes a1 panel p1" data-focus="a1">
      <div class="step-kicker">Шаг 1 · описание</div>
      <h4>Программа рассказывает модели об инструментах</h4>
      <p>Участников трое: модель, программа вокруг неё (её называют harness, обвязка) и внешняя система, здесь GitHub API. Модель общается только с программой.</p><p>Перед первым вызовом программа кладёт в системное сообщение описание каждого инструмента: имя, что он делает и какие у него параметры. Формат описания JSON: текст из пар «ключ: значение» в фигурных скобках. По этому описанию модель узнаёт, что такой инструмент существует.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 panel p2" data-focus="a2">
      <div class="step-kicker">Шаг 2 · вызов</div>
      <h4>Модель отвечает текстом вызова</h4>
      <p>Модель не умеет нажимать кнопки и отправлять запросы. Она пишет ответ, и этот ответ оказывается JSON с именем инструмента и аргументами. Современные модели специально дообучают писать такие вызовы, а API провайдеров отдаёт их отдельным полем, но по сути это всё ещё сгенерированный текст.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 panel p3" data-focus="a3">
      <div class="step-kicker">Шаг 3 · исполнение</div>
      <h4>Программа проверяет вызов и исполняет его</h4>
      <p>Программа разбирает JSON, проверяет, что инструмент существует и аргументы правильного типа, и только потом выполняет настоящий HTTP-запрос к GitHub. В этом месте живут права доступа: программа решает, что модели можно вызывать, а что нельзя (например, удалять репозитории).</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 panel p4" data-focus="a4">
      <div class="step-kicker">Шаг 4 · результат</div>
      <h4>Внешняя система отвечает</h4>
      <p>GitHub возвращает JSON со списком issues. Каждый issue в ответе API занимает килобайты: заголовок, текст, автор, ссылки. Хороший инструмент отдаёт модели только нужные поля, иначе пять issues съедят тысячи токенов контекста.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 a5 panel p5" data-focus="a5">
      <div class="step-kicker">Шаг 5 · в контекст</div>
      <h4>Результат становится сообщением в контексте</h4>
      <p>Программа дописывает результат в контекст сообщением с ролью <code>tool</code> и снова вызывает модель. Модель прочитает весь контекст заново, включая собственный вызов и его результат, и решит, что делать дальше.</p><p>Так замыкается один шаг агента: текст вызова от модели, исполнение программой, текст результата обратно.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 a5 panel p6" data-focus="p6">
      <div class="step-kicker">Шаг 6 · ошибка</div>
      <h4>Ошибочный вызов не ломает агента</h4>
      <p>Модель может ошибиться: перепутать параметр, выдумать значение. Если программа на такую ошибку упадёт, агент остановится. Поэтому ошибку возвращают модели тем же сообщением <code>tool</code>: «state должен быть open или closed». Модель читает его и на следующем шаге пишет исправленный вызов.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Сведём роли в таблицу: из четырёх полей модель пишет только одно.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>поле</th><th>кто пишет</th><th>что это</th></tr>
  <tr><td><code>name</code>, <code>description</code>, <code>parameters</code></td><td>разработчик</td><td>описание инструмента: имя, назначение, параметры с типами; лежит в системном сообщении</td></tr>
  <tr><td><code>tool</code>, <code>args</code></td><td>модель</td><td>текст вызова: какой инструмент и с какими значениями параметров</td></tr>
  <tr><td>проверка, HTTP-запрос</td><td>программа</td><td>разбирает вызов, проверяет типы и права, выполняет настоящий запрос</td></tr>
  <tr><td>сообщение <code>tool</code></td><td>программа</td><td>результат или текст ошибки, дописанный в контекст для следующего вызова модели</td></tr>
</table></div>

<div class="callout-blue">
<p><b>Справка: JSON и API</b></p>
<p>JSON (JavaScript Object Notation) записывает данные текстом: пары <code>"ключ": значение</code> в фигурных скобках, списки в квадратных.
  Его одинаково легко пишет модель и читает программа, поэтому и описания инструментов, и вызовы, и ответы GitHub записаны в JSON.
  API (application programming interface) это набор запросов, которые программа может отправить сервису: у GitHub есть запрос «дай issues репозитория с такой меткой».</p>
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> инструмент описан именем, назначением и параметрами в системном сообщении; модель пишет JSON с именем и аргументами; программа проверяет
  вызов, исполняет его и дописывает результат в контекст сообщением <code>tool</code>. Ошибку тоже возвращают модели текстом, и на следующем шаге она исправляет вызов.
</div>

---


## Часть 6. Память

<p>
  Памяти у модели в привычном смысле нет: между вызовами она ничего не хранит. Всё, что агент «помнит», лежит в двух местах. Краткосрочная память равна контексту:
  системное сообщение, задача, все прошлые мысли, вызовы и наблюдения. Программа отправляет их модели целиком при каждом вызове. Долгосрочная память лежит снаружи,
  в файле или базе: знания о проекте, предпочтения пользователя, выводы прошлых запусков. В контекст она попадает, когда программа её туда положит.
</p>

<p>
  У краткосрочной памяти есть предел: окно контекста модели. Каждый шаг агента его заполняет, и длинная задача рано или поздно в окно не влезет.
  Посмотрим пошагово, как контекст заполняется, что делать, когда окно кончилось, и где живёт долгосрочная память.
</p>


<div class="stage" id="stageMemory" tabindex="0">
  <div class="stage-figure">
<svg id="mem" viewBox="0 0 960 470" role="img" aria-label="Контекст агента как полоса токенов: рост по шагам, переполнение окна и три способа его разгрузить"><style>#mem { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="mem-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="mem-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="mem-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="mem-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="mem-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="axis"><line x1="40" y1="138" x2="852" y2="138" stroke="#B8B2A6" stroke-width="1"/><line x1="40" y1="134" x2="40" y2="142" stroke="#5E5850" stroke-width="1"/><text x="40" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="230" y1="134" x2="230" y2="142" stroke="#5E5850" stroke-width="1"/><text x="230" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">2 000</text><line x1="420" y1="134" x2="420" y2="142" stroke="#5E5850" stroke-width="1"/><text x="420" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">4 000</text><line x1="610" y1="134" x2="610" y2="142" stroke="#5E5850" stroke-width="1"/><text x="610" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">6 000</text><line x1="800" y1="134" x2="800" y2="142" stroke="#5E5850" stroke-width="1"/><text x="800" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">8 000</text><line x1="800" y1="52" x2="800" y2="142" stroke="#111111" stroke-width="2" stroke-dasharray="6 4"/><text x="800" y="46" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">окно 8 000 токенов</text><text x="40" y="46" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">контекст, который модель читает на этом шаге</text></g><g data-key="b1" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="133.5" y="74" width="666.5" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="466.75" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">свободно</text></g><g data-key="b2" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="600.95" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="499.52" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">свободно</text></g><g data-key="b3" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="789" y="74" width="11" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/></g><g data-key="b4" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="789" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="797.55" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="826.05" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="800" y="70" width="56.55" height="64" rx="4" fill="none" stroke="#C30B0A" stroke-width="2.4"/><text x="862.55" y="107" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">не влезает</text></g><g data-key="b5" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="789" y="74" width="11" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="852" y="176" font-size="12.5" fill="#9C0908" text-anchor="end" font-weight="700">шаг 1 выброшен</text></g><g data-key="b6" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="133.5" y="74" width="12.75" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="141.75" y="176" font-size="12" fill="#5F9420" text-anchor="middle" font-weight="700">конспект</text><rect x="147.75" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="156.3" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="184.8" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="213.3" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="221.85" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="250.35" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="278.85" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="287.4" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="315.9" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="344.4" y="74" width="455.6" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="572.2" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">свободно</text></g><g data-key="b7" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">система</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.3"/><text x="129.5" y="176" font-size="12" fill="#9C0908" text-anchor="middle" font-weight="700">заметка</text><rect x="133.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="137.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">задача</text><rect x="141.5" y="74" width="658.5" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="470.75" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">свободно</text></g><g data-key="formula"><rect x="40" y="214" width="270" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="58" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КРАТКОСРОЧНАЯ ПАМЯТЬ</text><foreignObject x="50" y="252" width="250" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span></span></div></foreignObject><rect x="58" y="305" width="18" height="18" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="86" y="319" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">система: роль, инструменты</text><rect x="58" y="335" width="18" height="18" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="86" y="349" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">задача пользователя</text><rect x="58" y="365" width="18" height="18" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="86" y="379" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">мысль и вызов</text><rect x="58" y="395" width="18" height="18" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="86" y="409" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">наблюдение (номер шага)</text></g><g data-key="opts"><rect x="330" y="214" width="300" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="348" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">КОГДА ОКНО КОНЧИЛОСЬ</text></g><g data-key="opt1"><text x="348" y="270" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">1. ничего не делать</text><text x="366" y="291" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">запрос длиннее окна,</text><text x="366" y="309" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">API вернёт ошибку</text></g><g data-key="opt2"><text x="348" y="330" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">2. выбросить старые шаги</text><text x="366" y="351" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">система и задача</text><text x="366" y="369" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">закреплены</text></g><g data-key="opt3"><text x="348" y="390" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">3. сжать в конспект</text><text x="366" y="411" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">факты старых шагов</text><text x="366" y="429" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">в нескольких строках</text></g><g data-key="ltm"><rect x="650" y="214" width="270" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="668" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ДОЛГОСРОЧНАЯ ПАМЯТЬ</text><rect x="668" y="258" width="234" height="96" rx="8" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><text x="682" y="280" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">notes.md</text><text x="682" y="306" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">метка багов авторизации:</text><text x="682" y="326" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">authentication</text><text x="668" y="386" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">файл вне модели; при новом</text><text x="668" y="405" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">запуске его текст кладут</text><text x="668" y="424" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">в системное сообщение</text></g><g data-key="ltm-up" data-only="1"><path d="M 890 256 L 890 172 L 162 172" fill="none" stroke="#C30B0A" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#mem-arr)"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axis b1 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">Шаг 1 · старт</div>
      <h4>Перед первым шагом в окне система и задача</h4>
      <p>Полоса показывает всё, что модель прочитает при следующем вызове, в токенах. Перед первым шагом там системное сообщение (роль и описания инструментов, 900 токенов) и задача (60). Вместе <span class="math-inline" data-tex="c_0 = 900 + 60 = 960"></span> токенов из 8 000: окно почти пустое.</p><p>Нижние панели пока приглушены: формула роста, способы разгрузки и долгосрочная память понадобятся на следующих шагах.</p>
    </div>
    <div class="step-panel" data-on="axis b2 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">Шаг 2 · один шаг</div>
      <h4>Каждый шаг дописывает мысль и наблюдение</h4>
      <p>Шаг агента оставляет в контексте два куска: мысль с вызовом инструмента (90 токенов, зелёный) и наблюдение (600, жёлтый). Вместе <span class="math-inline" data-tex="\Delta = 90 + 600 = 690"></span>. После первого шага <span class="math-inline" data-tex="c_1 = 960 + 690 = 1 650"></span>.</p><p>Ничего не удаляется само: модель на втором шаге снова прочитает систему, задачу и первый шаг целиком.</p>
    </div>
    <div class="step-panel" data-on="axis b3 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">Шаг 3 · 10 шагов</div>
      <h4>Десять шагов ещё помещаются</h4>
      <p>По формуле <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>: <span class="math-inline" data-tex="c_{10} = 960 + 10\cdot690 = 7 860"></span>. До границы окна осталось 140 токенов, меньше одного шага.</p>
    </div>
    <div class="step-panel" data-on="axis b4 formula opts opt1 opt2 opt3 ltm" data-focus="opt1">
      <div class="step-kicker">Шаг 4 · переполнение</div>
      <h4>Одиннадцатый шаг не влезает</h4>
      <p><span class="math-inline" data-tex="c_{11} = 960 + 11\cdot690 = 8 550 > 8 000"></span>. Красная рамка выходит за пунктир окна. Если ничего не делать, API не примет такой запрос, и агент остановится с ошибкой на середине задачи. Значит, часть контекста придётся убрать.</p>
    </div>
    <div class="step-panel" data-on="axis b5 formula opts opt1 opt2 opt3 ltm" data-focus="opt2">
      <div class="step-kicker">Шаг 5 · выбросить</div>
      <h4>Выбросить самый старый шаг, задачу оставить</h4>
      <p>Первый способ: закрепить системное сообщение и задачу и выбрасывать самые старые шаги. Без шага 1 в окне снова 7 860 токенов.</p><p>Закреплять начало обязательно. Если резать подряд с начала, первыми уйдут описания инструментов, а за ними задача: агент продолжит работать, не зная, что делает. Это видно в виджете ниже на варианте «отрезать самое старое».</p>
    </div>
    <div class="step-panel" data-on="axis b6 formula opts opt1 opt2 opt3 ltm" data-focus="opt3">
      <div class="step-kicker">Шаг 6 · сжать</div>
      <h4>Сжать старые шаги в конспект</h4>
      <p>Второй способ: попросить модель пересказать шаги 1–8 коротко и заменить их конспектом из 150 токенов: «найдено 5 issues, метка authentication, даты такие-то». В окне остаются система, задача, конспект и три последних шага: <span class="math-inline" data-tex="960 + 150 + 3\cdot690 = 3 180"></span>.</p><p>Подробности старых шагов теряются, поэтому в конспект просят записать то, что понадобится дальше: найденные факты, принятые решения, открытые вопросы.</p>
    </div>
    <div class="step-panel" data-on="axis b7 formula opts opt1 opt2 opt3 ltm ltm-up" data-focus="ltm ltm-up">
      <div class="step-kicker">Шаг 7 · новый запуск</div>
      <h4>Долгосрочная память живёт вне окна</h4>
      <p>Когда задача решена, контекст выбрасывают целиком. Чтобы следующий запуск не искал метку заново, обвязка сохраняет вывод в файл заметок, а при новом запуске кладёт его текст в системное сообщение. Заметка занимает около 40 токенов и экономит агенту шаг со списком меток.</p><p>Так устроены файлы правил у агентов для программирования: короткий текст о проекте, который агент читает в начале каждого сеанса.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>


### Считаем руками: когда кончится окно

<p>
  Возьмём размеры из части 8: системное сообщение и задача занимают <span class="math-inline" data-tex="c_0 = 960"></span> токенов, каждый шаг агента дописывает мысль с вызовом (90) и наблюдение (600),
  всего <span class="math-inline" data-tex="\Delta = 690"></span>. Окно модели пусть будет <span class="math-inline" data-tex="W = 8 000"></span> токенов: у настоящих моделей оно в десятки раз больше, но и наблюдения у них длиннее.
</p>


<div class="worked-example">
<div class="worked-label">Длина контекста после k шагов</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="c_k = c_0 + k\,\Delta"></div><div class="worked-trace-note">каждый шаг прибавляет одно и то же число токенов</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="c_k = 960 + 690\,k"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 10</div><div class="math-display worked-trace-math" data-tex="c_{10} = 960 + 690\cdot 10 = 7\,860 \le 8\,000"></div><div class="worked-trace-note">ещё помещается</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 11</div><div class="math-display worked-trace-math" data-tex="c_{11} = 960 + 690\cdot 11 = 8\,550 > 8\,000"></div><div class="worked-trace-note">не помещается</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">граница</div><div class="math-display worked-trace-math" data-tex="k \le \frac{W - c_0}{\Delta} = \frac{8\,000 - 960}{690} = \frac{7\,040}{690} \approx 10{,}2"></div><div class="worked-trace-note">целых шагов помещается 10</div></div>
</div>
<p class="worked-reading">На 11-м шаге надо что-то выбросить. Виджет ниже показывает три способа и что каждый из них ломает.</p>
</div>

<div class="sv-live" id="winLive">
  <div class="sv-live-head"><strong>Интерактив: окно контекста</strong>
    <p>Агент делает шаги, каждый дописывает в контекст мысль с вызовом (90 токенов) и наблюдение (600). Окно модели 8 000 токенов. Выберите, что делать, когда контекст перестаёт помещаться.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="winSvg" viewBox="0 0 720 150" role="img" aria-label="Состав контекста агента и граница окна"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="winK"><span>шагов агента</span> <output id="winKOut"></output></label><input id="winK" type="range" min="0" max="20" value="8" step="1"></div>
      <div class="sv-btns" id="winMode" style="grid-column: span 2"></div>
      <div class="sv-metrics">
        <div class="sv-metric"><span>токенов в контексте</span><strong id="winLen">—</strong></div>
        <div class="sv-metric"><span>шагов целиком</span><strong id="winSteps">—</strong></div>
        <div class="sv-metric"><span>шагов потеряно</span><strong id="winGone">—</strong></div>
        <div class="sv-metric"><span>инструменты видны</span><strong id="winSys">—</strong></div>
        <div class="sv-metric"><span>задача видна</span><strong id="winTask">—</strong></div>
        <div class="sv-metric"><span>вызов модели</span><strong id="winOk">—</strong></div>
      </div>
      <p class="sv-note" id="winNote"></p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('winSvg'); if (!svg) return;
  var WIN = 8000, SYS = 900, TASK = 60, TH = 90, OB = 600, SUM = 150, KEEP = 3;
  var MODES = [['none', 'ничего не делать'], ['cut', 'отрезать самое старое'], ['pin', 'отрезать старые шаги, задачу оставить'], ['sum', 'сжимать старые шаги в конспект']];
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
      var lab = s.t === 'sys' ? 'система' : s.t === 'task' ? '' : s.t === 'sum' ? 'конспект' : (w > 22 ? String(s.i) : '');
      if (lab && w > 18) svg.appendChild(el('text', {x: x + w / 2, y: 68, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#111111'}, lab));
      x += w; });
    var wx = 40 + WIN * scale, over = tot > WIN;
    svg.appendChild(el('line', {x1: wx, y1: 26, x2: wx, y2: 100, stroke: over ? '#C30B0A' : '#111111', 'stroke-width': 2, 'stroke-dasharray': '5 3'}));
    svg.appendChild(el('text', {x: wx, y: 18, 'font-size': 12.5, 'text-anchor': wx > 640 ? 'end' : 'middle', fill: over ? '#C30B0A' : '#111111'}, 'окно ' + th(WIN)));
    svg.appendChild(el('text', {x: 40, y: 122, 'font-size': 12.5, fill: '#5E5850'}, 'серый: система и инструменты · синий: задача · жёлтые: шаги (номер внутри) · зелёный: конспект'));
    var steps = r.seg.filter(function (s) { return s.t === 'step'; }).length;
    var hasSys = r.seg.some(function (s) { return s.t === 'sys'; }), hasTask = r.seg.some(function (s) { return s.t === 'task'; });
    document.getElementById('winLen').textContent = th(tot);
    document.getElementById('winSteps').textContent = steps + ' из ' + n;
    document.getElementById('winGone').textContent = mode === 'sum' ? r.sums + ' (в конспекте)' : String(r.gone);
    document.getElementById('winSys').textContent = hasSys ? 'да' : 'нет';
    document.getElementById('winTask').textContent = hasTask ? 'да' : 'нет';
    document.getElementById('winOk').textContent = over ? 'ошибка' : 'проходит';
    var note = over ? 'Контекст длиннее окна: API не примет такой запрос, агент остановится с ошибкой.' :
      !hasSys ? 'Отрезано начало: модель больше не видит описаний инструментов' + (hasTask ? '' : ' и самой задачи') + '. Шаги идут дальше, но агент работает вслепую.' :
      mode === 'sum' && r.sums ? 'Старые шаги заменены коротким конспектом: факты из них сохранены в ' + SUM + ' токенах, подробности потеряны.' :
      r.gone ? 'Задача и инструменты на месте, самые старые шаги выброшены целиком.' : 'Всё помещается: контекст растёт на ' + (TH + OB) + ' токенов за шаг.';
    document.getElementById('winNote').textContent = note;
  }
  draw();
})();
</script>

<p>
  Подвигайте ползунок до 11 шагов и сравните способы. Если ничего не делать, запрос не пройдёт. Если отрезать самое старое, первыми уйдут описания инструментов,
  а за ними задача, и агент продолжит работать, не зная, что делает. Поэтому системное сообщение и задачу закрепляют, а выбрасывают старые шаги.
  Сжатие в конспект сохраняет главное из старых шагов (найдено 5 issues, метка называется authentication) в нескольких сотнях токенов.
</p>

<p>
  Долгосрочная память решает другую задачу: перенести знание между запусками. Если в прошлый раз агент выяснил, что метка называется <code>authentication</code>,
  а не <code>auth</code>, эту строку можно записать в файл заметок и класть в системное сообщение при следующем запуске. Так работают файлы правил у агентов
  для программирования (часть 11): короткий текст о проекте, который агент читает в начале каждой сессии.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> краткосрочная память агента равна контексту, и он растёт на каждом шаге: <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>, у нас <span class="math-inline" data-tex="c_k = 960 + 690\,k"></span>, и окно
  в 8 000 токенов кончается на 11-м шаге. Тогда выбрасывают или сжимают старые шаги, но не системное сообщение и не задачу. Долгосрочная память хранится вне модели
  и попадает в контекст текстом.
</div>

---


## Часть 7. Harness: всё, что вокруг модели

<p>
  Демонстрации агентов обещают, что агент решит любую задачу и напишет любой код. На практике он справляется не всегда и не с любой задачей, и многое приходится
  дорабатывать. Дорабатывают обычно не модель, а обвязку вокруг неё. В англоязычных текстах её называют harness (agentic harness), буквально «упряжь»:
  то, через что сила модели передаётся в полезную работу.
</p>

<p>
  Формула короткая: агент равен модели плюс обвязке. Модель решает, что делать; обвязка собирает окно, отправляет его модели, исполняет вызовы инструментов
  и решает, когда цикл закончен. Посмотрим пошагово, как они работают вместе, чего обвязка не умеет по умолчанию и как эти пробелы закрывают.
</p>


<div class="stage" id="stageHarness" tabindex="0">
  <div class="stage-figure">
<svg id="har" viewBox="0 0 960 500" role="img" aria-label="Агент как модель плюс обвязка: цикл вызовов инструментов, выход по ответу без вызова и пробелы обвязки"><style>#har { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="har-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="har-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="har-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="har-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="har-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="170" y="40" width="570" height="384" rx="4" fill="none" stroke="#111111" stroke-width="1.5" stroke-dasharray="6 4"/><rect x="186" y="30" width="252" height="22" rx="3" fill="#111111" stroke="#111111" stroke-width="0"/><text x="312" y="46" font-size="12.5" fill="#FFFFFF" text-anchor="middle" font-weight="700">АГЕНТ = МОДЕЛЬ + ОБВЯЗКА</text></g><g data-key="you"><circle cx="80" cy="200" r="34" fill="#FFFFFF" stroke="#111111" stroke-width="2"/><text x="80" y="206" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">вы</text></g><g data-key="h"><rect x="230" y="150" width="210" height="100" rx="10" fill="#EFEDE5" stroke="#111111" stroke-width="1.5"/><text x="335" y="197" font-size="19" fill="#111111" text-anchor="middle" font-weight="700">Обвязка</text><text x="335" y="218" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">harness</text></g><g data-key="m"><circle cx="625" cy="200" r="66" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="625" y="198" font-size="19" fill="#111111" text-anchor="middle" font-weight="700">Модель</text><text x="625" y="220" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM</text></g><g data-key="tool"><rect x="240" y="330" width="190" height="60" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="335" y="365.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">инструмент</text></g><g data-key="ans"><rect x="785" y="166" width="155" height="68" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="862.5" y="197" font-size="18" fill="#111111" text-anchor="middle" font-weight="700">Ответ</text><text x="862.5" y="218" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">текст без вызова</text><rect x="822" y="246" width="82" height="24" rx="3" fill="#111111" stroke="#111111" stroke-width="0"/><text x="863" y="263" font-size="12.5" fill="#FFFFFF" text-anchor="middle" font-weight="700">ВЫХОД</text></g><g data-key="a1"><line x1="116" y1="200" x2="226" y2="200" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="126" y="172" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="135" y="186" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="150" y="186" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">задача</text></g><g data-key="a2"><line x1="442" y1="172" x2="557" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="448" y="146" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="457" y="160" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="472" y="160" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">всё окно</text></g><g data-key="a3"><line x1="557" y1="230" x2="444" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="448" y="238" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="457" y="252" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="472" y="252" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">вызов</text><rect x="452" y="260" width="140" height="24" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1"/><text x="522" y="277" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(…)</text></g><g data-key="a4"><line x1="290" y1="252" x2="290" y2="326" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="252" y="282" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="261" y="296" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">4</text><text x="246" y="292" font-size="13" fill="#111111" text-anchor="end" font-weight="400">запускает</text></g><g data-key="a5"><line x1="380" y1="326" x2="380" y2="254" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="390" y="304" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="399" y="318" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">5</text><text x="414" y="314" font-size="13" fill="#111111" text-anchor="start" font-weight="400">результат в окно</text></g><g data-key="loop"><rect x="470" y="380" width="250" height="26" rx="4" fill="#F3E8B8" stroke="#8F7406" stroke-width="1"/><text x="595" y="398" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">↻ повтор, пока модель вызывает</text></g><g data-key="a6"><line x1="692" y1="200" x2="782" y2="200" stroke="#73B222" stroke-width="2" marker-end="url(#har-arg)"/><rect x="702" y="172" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="711" y="186" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">6</text></g><g data-key="gap" data-only="1"><circle cx="430" cy="330" r="12" fill="#C30B0A"/><text x="430" y="335" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="290" cy="286" r="12" fill="#C30B0A"/><text x="290" y="291" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="940" cy="166" r="12" fill="#C30B0A"/><text x="940" y="171" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text></g><g data-key="fix" data-only="1"><circle cx="430" cy="330" r="12" fill="#73B222"/><text x="430" y="335" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="290" cy="286" r="12" fill="#73B222"/><text x="290" y="291" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="940" cy="166" r="12" fill="#73B222"/><text x="940" y="171" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text></g><g data-key="cap1" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">вы пишете задачу; обвязка собирает окно: роль, описания инструментов, задача</text></g><g data-key="cap2" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">обвязка отправляет модели всё окно целиком; другой памяти у модели нет</text></g><g data-key="cap3" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">модель отвечает текстом вызова; сама она ничего не запускает</text></g><g data-key="cap4" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">обвязка запускает инструмент и дописывает результат в окно, затем снова шаг 2</text></g><g data-key="cap5" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">ответ без вызова инструмента означает конец цикла</text></g><g data-key="band-gap" data-only="1"><rect x="20" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="40" cy="466" r="12" fill="#C30B0A"/><text x="40" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="60" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">нет инструмента</text><text x="60" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">вызов API пишется по памяти</text><rect x="332" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="352" cy="466" r="12" fill="#C30B0A"/><text x="352" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="372" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">авторежим</text><text x="372" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">рискованная команда проходит</text><rect x="644" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="664" cy="466" r="12" fill="#C30B0A"/><text x="664" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="684" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">нет проверки</text><text x="684" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">стоп, когда «кажется, готово»</text></g><g data-key="band-fix" data-only="1"><rect x="20" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="40" cy="466" r="12" fill="#73B222"/><text x="40" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="60" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">инструменты</text><text x="60" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">search_issues с нужными полями</text><rect x="332" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="352" cy="466" r="12" fill="#73B222"/><text x="352" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="372" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">права</text><text x="372" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">читать можно, закрывать нельзя</text><rect x="644" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="664" cy="466" r="12" fill="#73B222"/><text x="664" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="684" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">проверки</text><text x="684" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">в ответе число и список issues</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame you h m tool ans a1 cap1" data-focus="a1 h">
      <div class="step-kicker">Шаг 1 · задача</div>
      <h4>Вы пишете задачу, обвязка собирает окно</h4>
      <p>Схема агента сводится к двум частям: модель и обвязка вокруг неё (harness). Такая обвязка встроена в каждый агент для программирования, например Claude Code или Codex. Вы пишете задачу, обвязка добавляет к ней системное сообщение с ролью и описаниями инструментов. Всё вместе называют окном: это контекст, который увидит модель.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 cap2" data-focus="a2 m">
      <div class="step-kicker">Шаг 2 · окно</div>
      <h4>Модели отправляется всё окно</h4>
      <p>Обвязка отправляет модели окно целиком. Модель не помнит прошлых вызовов, поэтому всё, что ей нужно знать о задаче, должно быть в окне: задача, прошлые шаги, результаты инструментов.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 cap3" data-focus="a3">
      <div class="step-kicker">Шаг 3 · вызов</div>
      <h4>Модель отвечает вызовом инструмента</h4>
      <p>Ответ модели оказывается не текстом для человека, а вызовом: «вызови <code>search_issues</code> с меткой authentication». Это всё ещё текст, который модель сгенерировала; запустить что-то она не может. Как устроен такой вызов по полям, разобрано в части 5.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop cap4" data-focus="a4 a5 tool loop">
      <div class="step-kicker">Шаг 4 · исполнение</div>
      <h4>Обвязка запускает инструмент и возвращает результат</h4>
      <p>Обвязка находит вызов в ответе, запускает инструмент и дописывает результат в окно. Затем снова шаг 2: модели уходит всё окно, уже с результатом. Шаги 2–5 повторяются, пока модель отвечает вызовами. Этот повтор и есть агентный цикл.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 cap5" data-focus="a6 ans">
      <div class="step-kicker">Шаг 5 · выход</div>
      <h4>Ответ без вызова заканчивает цикл</h4>
      <p>Когда модель отвечает обычным текстом без вызова инструмента, обвязка считает задачу решённой и отдаёт ответ вам. В нашей задаче это случилось на третьем вызове модели (часть 8).</p><p>Разделение труда такое: модель решает, что делать, обвязка превращает её решения в надёжные действия.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 gap band-gap" data-focus="gap band-gap">
      <div class="step-kicker">Шаг 6 · пробелы</div>
      <h4>Чего обвязка по умолчанию не умеет</h4>
      <p>Готовая обвязка не знает вашего проекта. Если для нужной системы нет инструмента, агент пишет вызов её API по памяти и угадывает адреса и параметры (метка 1). В автоматическом режиме команды одобряет не человек, а правило или другая модель, и рискованная команда может пройти (метка 2). Результат никто не проверяет, поэтому агент останавливается, когда ему кажется, что всё готово (метка 3).</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 fix band-fix" data-focus="fix band-fix">
      <div class="step-kicker">Шаг 7 · harness engineering</div>
      <h4>Пробелы закрывают инструментами, правами и проверками</h4>
      <p>Работа над обвязкой (harness engineering) закрывает эти пробелы. Инструмент под систему: <code>search_issues</code> отдаёт номер и даты, и угадывать API не нужно. Права: читать issues можно, закрывать и удалять нельзя, сколько бы модель ни просила. Проверка результата: ответ принимается, только если в нём есть число и список issues, по которым оно посчитано.</p><p>Ни одна из трёх правок не меняет модель. Поэтому слабые места агента чаще ищут в обвязке, чем в модели.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Части обвязки и то, как они выглядят в нашей задаче:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>часть обвязки</th><th>что делает</th><th>в нашей задаче</th></tr>
  <tr><td>системный промпт</td><td>роль, правила, формат ответа</td><td>«ты анализируешь репозиторий, отвечай числами с источником»</td></tr>
  <tr><td>описания инструментов</td><td>что модель может вызвать</td><td><code>list_labels</code>, <code>search_issues</code>, <code>python</code></td></tr>
  <tr><td>цикл</td><td>вызывает модель снова, пока не готово</td><td>ReAct из части 8 или Plan-Execute из части 9</td></tr>
  <tr><td>исполнитель вызовов</td><td>проверка аргументов, права, песочница</td><td>читать issues можно, закрывать нельзя</td></tr>
  <tr><td>память</td><td>что хранить между шагами и запусками</td><td>история шагов, заметка о метке <code>authentication</code></td></tr>
  <tr><td>стоп-контроллер</td><td>лимиты и проверка прогресса</td><td>часть 10: шаги, токены, время, повторы</td></tr>
  <tr><td>проверки результата</td><td>тесты, сверка, валидация ответа</td><td>в ответе есть число и список issues, по которым оно посчитано</td></tr>
</table></div>

<p>
  Между моделью и обвязкой есть обмен: чем умнее модель, тем тоньше может быть обвязка, и наоборот. Слабой модели нужен жёсткий workflow с проверкой каждого шага
  и узкими инструментами. Сильной хватает цикла, инструментов и лимитов: план и проверки она пишет сама.
</p>

<p>
  Ещё одно условие стоит выделить отдельно: у модели должна быть возможность решить задачу. Для этого нужны три вещи. Доступ к данным: без
  <code>search_issues</code> никакая модель не узнает даты закрытия. Достаточно сильная модель для сложных задач. И погружение в специфику: знание,
  что в этом репозитории метка называется <code>authentication</code>, что баги авторизации бывают и без метки <code>bug</code>.
  Агенты стали работать в последние годы по двум причинам: модели поумнели, и оказалось, что множество задач можно описать так, чтобы модель их решала.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> агент равен модели плюс обвязке: промпт, описания инструментов, цикл, исполнитель вызовов с правами, память, стоп-контроллер и проверки результата.
  Сильная модель позволяет тонкую обвязку, слабая требует толстой. Без доступа к данным и знания специфики не помогает ни то, ни другое.
</div>

---


## Часть 8. ReAct: думай, действуй, смотри

<p>
  Есть два основных подхода к тому, как агент выбирает действия. ReAct решает следующий шаг в моменте, Plan-Execute сначала планирует, потом делает.
  Начнём с ReAct. Каждая итерация состоит из мысли, действия и наблюдения, после наблюдения снова мысль. Планирование онлайн: на каждом шаге модель
  решает только, что делать сейчас. Состояние нигде отдельно не хранится, оно закодировано в контексте. Управляют таким агентом лимитами: <code>max_steps</code>
  и правилами остановки.
</p>

<p>
  Посмотрим пошагово, как ReAct-агент отвечает на вопрос про баги авторизации и что на каждом шаге лежит в его контексте.
</p>


<div class="stage" id="stageReact" tabindex="0">
  <div class="stage-figure">
<svg id="rea" viewBox="0 0 960 490" role="img" aria-label="Цикл ReAct на задаче про баги авторизации и растущий контекст модели"><style>#rea { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="rea-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="rea-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="rea-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="rea-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="rea-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="th"><rect x="135" y="24" width="190" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="230" y="49" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Мысль</text><text x="230" y="69" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">thought</text></g><g data-key="ac"><line x1="300" y1="82" x2="338" y2="142" stroke="#5E5850" stroke-width="1.8" marker-end="url(#rea-arw)"/><rect x="250" y="146" width="180" height="56" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="340" y="171" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Действие</text><text x="340" y="191" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">action</text></g><g data-key="ob"><line x1="248" y1="174" x2="214" y2="174" stroke="#5E5850" stroke-width="1.8" marker-end="url(#rea-arw)"/><rect x="30" y="146" width="180" height="56" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="120" y="171" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Наблюдение</text><text x="120" y="191" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">observation</text></g><g data-key="back"><line x1="118" y1="144" x2="158" y2="84" stroke="#3576C0" stroke-width="2" marker-end="url(#rea-arb)"/><text x="104" y="108" font-size="12.5" fill="#3576C0" text-anchor="end" font-weight="400">снова думать</text></g><g data-key="stop"><circle cx="232" cy="128" r="24" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.5"/><text x="232" y="133" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">стоп?</text></g><g data-key="box"><rect x="30" y="232" width="400" height="238" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="b1" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЗАДАЧА ОТ ПОЛЬЗОВАТЕЛЯ</text><text x="50" y="300" font-size="17" fill="#111111" text-anchor="start" font-weight="400">За сколько дней в среднем</text><text x="50" y="326" font-size="17" fill="#111111" text-anchor="start" font-weight="400">в openclaw закрывают баги</text><text x="50" y="352" font-size="17" fill="#111111" text-anchor="start" font-weight="400">про авторизацию?</text><text x="50" y="414" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">Агенту доступны инструменты</text><text x="50" y="438" font-size="13.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues, python</text></g><g data-key="b2" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МЫСЛЬ 1</text><text x="50" y="290" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Нужны закрытые issues с меткой</text><text x="50" y="312" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">про авторизацию и их даты.</text><text x="50" y="356" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ДЕЙСТВИЕ 1</text><text x="50" y="384" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(</text><text x="50" y="406" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  label=&quot;authentication&quot;,</text><text x="50" y="428" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  state=&quot;closed&quot;)</text></g><g data-key="b3" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НАБЛЮДЕНИЕ 1</text><text x="50" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">issue</text><text x="160" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">открыт</text><text x="285" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">закрыт</text><text x="50" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#101</text><text x="160" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">3 марта</text><text x="285" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">5 марта</text><text x="50" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#118</text><text x="160" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">10 марта</text><text x="285" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">19 марта</text><text x="50" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#124</text><text x="160" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">12 марта</text><text x="285" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">16 марта</text><text x="50" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#131</text><text x="160" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">20 марта</text><text x="285" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">21 марта</text><text x="50" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#140</text><text x="160" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">22 марта</text><text x="285" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">5 апреля</text></g><g data-key="b4" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МЫСЛЬ 2</text><text x="50" y="290" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Посчитаю дни между датами,</text><text x="50" y="312" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">затем среднее и медиану.</text><text x="50" y="356" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ДЕЙСТВИЕ 2</text><text x="50" y="384" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(</text><text x="50" y="406" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  d = [закрыт − открыт для 5 issues]</text><text x="50" y="428" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  mean(d), median(d))</text></g><g data-key="b5" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НАБЛЮДЕНИЕ 2</text><text x="50" y="300" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">дни до закрытия</text><text x="50" y="332" font-size="21" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">2, 9, 4, 1, 14</text><text x="50" y="382" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">среднее</text><text x="200" y="382" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">медиана</text><text x="50" y="420" font-size="27" fill="#111111" text-anchor="start" font-weight="700">6,0</text><text x="200" y="420" font-size="27" fill="#111111" text-anchor="start" font-weight="700">4</text></g><g data-key="b6" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПРОВЕРКА ОСТАНОВКИ</text><text x="50" y="292" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Задача решена? Да: есть число</text><text x="50" y="314" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">и данные, на которых оно стоит.</text><text x="50" y="358" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОТВЕТ</text><text x="50" y="386" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">В среднем 6 дней (5 багов).</text><text x="50" y="410" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Половина закрыта за 4 дня</text><text x="50" y="434" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">и быстрее, #140 висел 14 дней.</text></g><g data-key="ctx"><rect x="460" y="24" width="475" height="446" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="52" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">Контекст модели</text><text x="610" y="52" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">перечитывается на каждом шаге</text></g><g data-key="c0"><rect x="480" y="66" width="435" height="40" rx="7" fill="#EFEDE5" stroke="none" stroke-width="0"/><text x="494" y="91" font-size="14" fill="#111111" text-anchor="start" font-weight="400">система: роль и описания инструментов</text><text x="901" y="91" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">900</text></g><g data-key="c1"><rect x="480" y="112" width="435" height="40" rx="7" fill="#EFEDE5" stroke="none" stroke-width="0"/><text x="494" y="137" font-size="14" fill="#111111" text-anchor="start" font-weight="400">пользователь: задача</text><text x="901" y="137" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">60</text></g><g data-key="c2"><rect x="480" y="158" width="435" height="40" rx="7" fill="#E6F2D8" stroke="none" stroke-width="0"/><text x="494" y="183" font-size="14" fill="#111111" text-anchor="start" font-weight="400">мысль 1 и действие 1</text><text x="901" y="183" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">90</text></g><g data-key="c3"><rect x="480" y="204" width="435" height="40" rx="7" fill="#F3E8B8" stroke="none" stroke-width="0"/><text x="494" y="229" font-size="14" fill="#111111" text-anchor="start" font-weight="400">наблюдение 1: 5 issues с датами</text><text x="901" y="229" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">600</text></g><g data-key="c4"><rect x="480" y="250" width="435" height="40" rx="7" fill="#E6F2D8" stroke="none" stroke-width="0"/><text x="494" y="275" font-size="14" fill="#111111" text-anchor="start" font-weight="400">мысль 2 и действие 2</text><text x="901" y="275" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">110</text></g><g data-key="c5"><rect x="480" y="296" width="435" height="40" rx="7" fill="#F3E8B8" stroke="none" stroke-width="0"/><text x="494" y="321" font-size="14" fill="#111111" text-anchor="start" font-weight="400">наблюдение 2: дни, среднее, медиана</text><text x="901" y="321" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">60</text></g><g data-key="c6"><rect x="480" y="342" width="435" height="40" rx="7" fill="#E6EEF8" stroke="none" stroke-width="0"/><text x="494" y="367" font-size="14" fill="#111111" text-anchor="start" font-weight="400">ответ пользователю</text><text x="901" y="367" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">40</text></g><g data-key="t1" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">в контексте ≈ 960 токенов</text></g><g data-key="t2" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">в контексте ≈ 1 050 токенов</text></g><g data-key="t3" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">в контексте ≈ 1 650 токенов</text></g><g data-key="t4" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">в контексте ≈ 1 760 токенов</text></g><g data-key="t5" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">в контексте ≈ 1 820 токенов</text></g><g data-key="t6" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">в контексте ≈ 1 860 токенов</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="th ac ob back box ctx b1 t1 c0 c1" data-focus="c1">
      <div class="step-kicker">Шаг 1 · вход</div>
      <h4>В контексте только инструменты и задача</h4>
      <p>ReAct (reasoning + acting, Yao и др., 2022) устроен как цикл из трёх шагов: мысль, действие, наблюдение. Перед первым шагом модель видит два сообщения: системное (кто она и какие у неё инструменты) и задачу пользователя.</p><p>Справа у каждого сообщения стоит условный размер в токенах, внизу сумма: 900 + 60 = 960. Цикл слева ещё не запущен, поэтому он приглушён.</p>
    </div>
    <div class="step-panel" data-on="th ac box ctx b2 t2 c0 c1 c2" data-focus="th ac">
      <div class="step-kicker">Шаг 2 · мысль и действие</div>
      <h4>Модель пишет рассуждение и вызов инструмента</h4>
      <p>Мысль и действие модель пишет одним ответом: сначала текст «нужны закрытые issues с меткой про авторизацию», потом вызов <code>search_issues</code> с параметрами. Мысль нужна не программе, а самой модели: следующий токен пишется по контексту, и рассуждение, записанное перед вызовом, делает вызов точнее.</p><p>Ответ модели дописывается в контекст: 960 + 90 = 1 050 токенов.</p>
    </div>
    <div class="step-panel" data-on="th ac ob box ctx b3 t3 c0 c1 c2 c3" data-focus="ob">
      <div class="step-kicker">Шаг 3 · наблюдение</div>
      <h4>Результат вызова возвращается в контекст</h4>
      <p>Программа выполнила вызов, GitHub вернул пять закрытых issues с датами. Этот ответ дописывается в контекст сообщением <code>tool</code>, и на следующем шаге модель его прочитает.</p><p>Наблюдение оказалось самым большим куском: 1 050 + 600 = 1 650 токенов. Так почти всегда: результаты инструментов длиннее мыслей модели.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back box ctx b4 t4 c0 c1 c2 c3 c4" data-focus="th back">
      <div class="step-kicker">Шаг 4 · второй круг</div>
      <h4>Модель перечитывает всё и выбирает следующее действие</h4>
      <p>Второй вызов модели получает весь контекст: систему, задачу, первую мысль, первый вызов и пять issues. Других знаний о прошлом у неё нет: состояние ReAct-агента целиком закодировано в тексте контекста.</p><p>Даты есть, значит, следующий шаг посчитать: модель пишет код и вызывает <code>python</code>. Контекст: 1 650 + 110 = 1 760.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back box ctx b5 t5 c0 c1 c2 c3 c4 c5" data-focus="ob">
      <div class="step-kicker">Шаг 5 · наблюдение 2</div>
      <h4>Дни до закрытия, среднее и медиана</h4>
      <p>Python вернул дни до закрытия 2, 9, 4, 1, 14, среднее 6 и медиану 4. Ниже этот же расчёт руками.</p><p>Контекст: 1 760 + 60 = 1 820 токенов.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back stop box ctx b6 t6 c0 c1 c2 c3 c4 c5 c6" data-focus="stop c6">
      <div class="step-kicker">Шаг 6 · выход</div>
      <h4>Задача решена, цикл останавливается</h4>
      <p>После каждого наблюдения агент проверяет, не пора ли остановиться. Ответ есть, и он опирается на данные, поэтому модель пишет ответ пользователю вместо нового вызова.</p><p>Путь занял два вызова инструментов и три вызова модели. Модель прочитала контекст трижды: 960 + 1 650 + 1 820 = 4 430 токенов, хотя в итоговом контексте 1 860. Почему так и чем это грозит длинным задачам, разобрано в части 10.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>


### Считаем руками: среднее и медиана

<p>
  Дни до закрытия равны разнице дат. Для первых четырёх issues обе даты в марте, и хватает вычитания чисел месяца. У #140 даты в разных месяцах:
  с 22 по 31 марта проходит 9 дней, ещё 5 дней до 5 апреля, всего 14.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>issue</th><th>открыт</th><th>закрыт</th><th>дней</th></tr>
  <tr><td>#101</td><td>2026-03-03</td><td>2026-03-05</td><td>2</td></tr>
  <tr><td>#118</td><td>2026-03-10</td><td>2026-03-19</td><td>9</td></tr>
  <tr><td>#124</td><td>2026-03-12</td><td>2026-03-16</td><td>4</td></tr>
  <tr><td>#131</td><td>2026-03-20</td><td>2026-03-21</td><td>1</td></tr>
  <tr><td>#140</td><td>2026-03-22</td><td>2026-04-05</td><td>14</td></tr>
</table></div>

<div class="worked-example">
<div class="worked-label">Среднее и медиана пяти чисел</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">среднее</div><div class="math-display worked-trace-math" data-tex="\bar d = \frac{1}{n}\sum_{i=1}^{n} d_i"></div><div class="worked-trace-note">сумма, делённая на количество</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="\bar d = \frac{2 + 9 + 4 + 1 + 14}{5} = \frac{30}{5} = 6"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">медиана</div><div class="math-display worked-trace-math" data-tex="\operatorname{med} = d_{(3)}\ \text{из 5 упорядоченных}"></div><div class="worked-trace-note">середина списка после сортировки</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="1, 2,\ \mathbf{4},\ 9, 14 \;\Rightarrow\; \operatorname{med} = 4"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">без #140</div><div class="math-display worked-trace-math" data-tex="\frac{2 + 9 + 4 + 1}{4} = \frac{16}{4} = 4"></div><div class="worked-trace-note">один долгий баг сдвигает среднее на 2 дня</div></div>
</div>
<p class="worked-reading">Среднее больше медианы из-за одного долгого бага. Хороший ответ агента называет оба числа: так видно, что «типичный» баг закрывают за 4 дня, а не за 6.</p>
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> ReAct повторяет «мысль, действие, наблюдение», пока модель не решит, что задача решена. Всё состояние живёт в контексте, и модель перечитывает его
  перед каждым шагом: на нашей задаче три вызова модели прочитали 4 430 токенов при итоговом контексте 1 860. Ответ: в среднем <span class="math-inline" data-tex="\bar d = 30/5 = 6"></span> дней, медиана 4.
</div>

---


## Часть 9. Plan-Execute и перепланирование

<p>
  Второй подход разделяет роли. Планировщик (LLM) сначала пишет весь план, исполнитель проходит его шаг за шагом. Состояние явное: план, прогресс,
  текущий шаг лежат в переменных программы. Исполнение детерминированное: исполнитель не рассуждает, а делает следующий шаг плана. При ошибке план
  возвращают планировщику, и он переписывает оставшиеся шаги (replan).
</p>

<p>
  Главная слабость подхода в том, что он перестаёт работать, когда план плохой. А план, написанный до первого наблюдения, плохим бывает часто: планировщик
  ещё не видел среды. Посмотрим пошагово на той же задаче.
</p>


<div class="stage" id="stagePlan" tabindex="0">
  <div class="stage-figure">
<svg id="pex" viewBox="0 0 960 480" role="img" aria-label="Plan-Execute: планировщик, исполнитель, таблица плана, пустой шаг и перепланирование"><style>#pex { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pex-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pex-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pex-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pex-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pex-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="pl"><rect x="30" y="40" width="220" height="66" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="140" y="70" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Планировщик</text><text x="140" y="91" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM пишет план целиком</text><line x1="110" y1="108" x2="110" y2="246" stroke="#5E5850" stroke-width="1.8" marker-end="url(#pex-arw)"/><text x="98" y="182" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">план</text></g><g data-key="ex"><rect x="30" y="250" width="220" height="66" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="140" y="280" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Исполнитель</text><text x="140" y="301" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">делает шаги по одному</text></g><g data-key="rp"><line x1="172" y1="246" x2="172" y2="110" stroke="#3576C0" stroke-width="2" marker-end="url(#pex-arb)"/><text x="184" y="170" font-size="13" fill="#3576C0" text-anchor="start" font-weight="400">прогресс</text><text x="184" y="188" font-size="13" fill="#3576C0" text-anchor="start" font-weight="400">и наблюдение</text></g><g data-key="state"><rect x="30" y="340" width="220" height="126" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/><text x="46" y="364" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЯВНОЕ СОСТОЯНИЕ</text></g><g data-key="st1" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 0 из 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 1</text></g><g data-key="st2" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 1 из 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 2</text></g><g data-key="st3" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 2 из 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 3</text></g><g data-key="st4" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 4 из 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = конец</text></g><g data-key="st5" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v2</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 1 из 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 2</text></g><g data-key="st6" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v2</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 4 из 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = конец</text></g><g data-key="tab"><text x="300" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">№</text><text x="336" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ШАГ ПЛАНА</text><text x="812" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">СТАТУС</text><rect x="290" y="70" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="101" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">1</text><rect x="290" y="128" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="159" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">2</text><rect x="290" y="186" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="217" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">3</text><rect x="290" y="244" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="275" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">4</text><text x="336" y="101" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Получить список меток репозитория</text><text x="336" y="217" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Посчитать дни до закрытия каждого</text><text x="336" y="275" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Посчитать среднее и ответить</text></g><g data-key="pa" data-only="1"><text x="336" y="159" font-size="15" fill="#111111">Найти закрытые issues с меткой <tspan font-family="Menlo, Consolas, monospace" style="white-space:pre" fill="#1F47B0">auth</tspan></text></g><g data-key="pb" data-only="1"><rect x="290" y="128" width="640" height="52" rx="7" fill="none" stroke="#3576C0" stroke-width="2"/><text x="336" y="159" font-size="15" fill="#111111">Найти закрытые issues с меткой <tspan font-family="Menlo, Consolas, monospace" style="white-space:pre" fill="#1F47B0">authentication</tspan></text></g><g data-key="s1" data-only="1"><text x="812" y="101" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="159" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text></g><g data-key="s2" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text><text x="812" y="159" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text></g><g data-key="s3" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text><text x="812" y="159" font-size="13.5" fill="#8F7406" text-anchor="start" font-weight="700">пусто: 0</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text></g><g data-key="s4" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text><text x="812" y="159" font-size="13.5" fill="#8F7406" text-anchor="start" font-weight="700">пусто: 0</text><text x="812" y="217" font-size="13.5" fill="#9C0908" text-anchor="start" font-weight="700">✓ по пустому</text><text x="812" y="275" font-size="13.5" fill="#9C0908" text-anchor="start" font-weight="700">✓ по пустому</text></g><g data-key="s5" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text><text x="812" y="159" font-size="13.5" fill="#3576C0" text-anchor="start" font-weight="700">новый</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">ждёт</text></g><g data-key="s6" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text><text x="812" y="159" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ 5 issues</text><text x="812" y="217" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text><text x="812" y="275" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ готово</text></g><g data-key="obs"><rect x="290" y="320" width="640" height="146" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="o1" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЧТО ИЗВЕСТНО</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">План написан до первого обращения к репозиторию.</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Имя метки «auth» планировщик угадал по задаче,</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">в репозиторий он ещё не смотрел.</text></g><g data-key="o2" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НАБЛЮДЕНИЕ ШАГА 1</text><text x="310" y="380" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">list_labels()</text><text x="310" y="412" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">→ bug, authentication, ui, docs, question</text><text x="310" y="440" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">метки «auth» в списке нет, но план уже написан</text></g><g data-key="o3" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НАБЛЮДЕНИЕ ШАГА 2</text><text x="310" y="380" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(label=&quot;auth&quot;, state=&quot;closed&quot;)</text><text x="310" y="412" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">→ 0 issues</text><text x="310" y="440" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">ошибки нет: инструмент честно вернул пустой список</text></g><g data-key="o4" data-only="1"><rect x="290" y="320" width="640" height="146" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><text x="310" y="348" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">БЕЗ ПЕРЕПЛАНИРОВАНИЯ</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Шаги 3 и 4 идут по пустому списку.</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Ответ: «закрытых багов про авторизацию нет»</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">все шаги отмечены как выполненные, ответ неверен</text></g><g data-key="o5" data-only="1"><text x="310" y="348" font-size="12.5" fill="#3576C0" text-anchor="start" font-weight="400" letter-spacing="1">ПЕРЕПЛАНИРОВАНИЕ</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Планировщику отдают прогресс (1 из 4) и наблюдение</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">шага 1. Он меняет только шаг 2: метка authentication.</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">шаг 1 не повторяется, он уже в состоянии</text></g><g data-key="o6" data-only="1"><rect x="290" y="320" width="640" height="146" rx="10" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><text x="310" y="348" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">ПЛАН v2 ВЫПОЛНЕН</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">5 issues → дни 2, 9, 4, 1, 14</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Ответ: в среднем 6 дней</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">то же число, что у ReAct в части 8</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pl ex state tab obs st1 pa s1 o1" data-focus="pl">
      <div class="step-kicker">Шаг 1 · план</div>
      <h4>Планировщик пишет весь план до первого действия</h4>
      <p>В Plan-Execute роли разделены. Планировщик (вызов LLM) один раз читает задачу и выдаёт список шагов. Исполнитель проходит шаги по порядку и записывает, где он: план, прогресс, текущий шаг. Это состояние хранится явно, в переменных программы, а не только в тексте контекста, как у ReAct.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st2 pa s2 o2" data-focus="ex">
      <div class="step-kicker">Шаг 2 · шаг 1</div>
      <h4>Шаг 1 выполнен: метки получены</h4>
      <p>Исполнитель вызывает <code>list_labels()</code> и получает пять меток. Среди них <code>authentication</code>, а метки <code>auth</code> нет. Исполнитель план не обсуждает: его дело выполнить шаг и отметить прогресс 1 из 4.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st3 pa s3 o3" data-focus="ex">
      <div class="step-kicker">Шаг 3 · шаг 2</div>
      <h4>Шаг 2 по старому плану возвращает ноль issues</h4>
      <p>Поиск по метке <code>auth</code> отработал без ошибки и вернул пустой список. Для программы это нормальный ответ: исключения нет, код 200. Понять, что ноль подозрителен, может только тот, кто сверит его с задачей.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st4 pa s4 o4" data-focus="obs">
      <div class="step-kicker">Шаг 4 · антипаттерн</div>
      <h4>Без перепланирования агент уверенно отвечает неправду</h4>
      <p>Если исполнитель просто идёт дальше, шаг 3 считает дни для пустого списка, шаг 4 сообщает, что багов нет. Все четыре шага отмечены как выполненные, а ответ неверен.</p><p>План устарел после первого же наблюдения: метки <code>auth</code> нет, а пересмотреть план было некому.</p>
    </div>
    <div class="step-panel" data-on="pl ex rp state tab obs st5 pb s5 o5" data-focus="rp pb">
      <div class="step-kicker">Шаг 5 · replan</div>
      <h4>Планировщик получает прогресс и переписывает хвост плана</h4>
      <p>Правило перепланирования: если шаг вернул пустой или неожиданный результат, управление возвращается планировщику вместе с явным состоянием. Он видит, что шаг 1 выполнен и что метка называется <code>authentication</code>, и меняет только шаг 2. План получает версию v2.</p>
    </div>
    <div class="step-panel" data-on="pl ex rp state tab obs st6 pb s6 o6" data-focus="obs">
      <div class="step-kicker">Шаг 6 · итог</div>
      <h4>План v2 выполнен, ответ совпал с ReAct</h4>
      <p>Шаг 2 находит пять issues, шаг 3 считает дни 2, 9, 4, 1, 14, шаг 4 даёт среднее 30 / 5 = 6 дней. Ответ тот же, что в части 8, а путь другой: ReAct выбирал следующий шаг на ходу, Plan-Execute исполнил план и один раз его поправил.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Защита от плохого плана такая: периодически проверять план против наблюдений (каждый пустой или неожиданный результат возвращает план планировщику)
  и ставить на планирование сильную модель. Когда какой подход брать:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>подход</th><th>когда подходит</th><th>антипаттерн</th></tr>
  <tr><td>ReAct</td><td>исследование, отладка, незнакомая среда</td><td>без стоп-контроллера: бесконечная петля</td></tr>
  <tr><td>Plan-Execute</td><td>задача раскладывается на шаги, структура известна</td><td>без replan: план устаревает после первого шага</td></tr>
  <tr><td>+ REPL</td><td>нужно написать и запустить код под задачу</td><td>исполнение кода без песочницы</td></tr>
</table></div>

<p>
  REPL (read-eval-print loop) здесь означает, что агент получает интерпретатор, например Python, и решает часть задачи кодом: в части 8 так считались
  среднее и медиана. Этот инструмент сочетается с обоими подходами.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> Plan-Execute делит работу между планировщиком и исполнителем и хранит план, прогресс и шаг явно. План, написанный до наблюдений, устаревает:
  поиск по угаданной метке <code>auth</code> вернул 0 issues, и без перепланирования агент ответил «багов нет». С replan планировщик поменял один шаг и получил те же 6 дней, что ReAct.
</div>

---


## Часть 10. Агентный цикл и условия выхода

<p>
  И ReAct, и Plan-Execute живут внутри одного агентного цикла. Словами он выглядит так: разобрать запрос пользователя, порассуждать о решении,
  вызвать инструменты, проконтролировать поток данных (что вернулось, что положить в контекст), адаптироваться к результату, сформировать ответ.
  Схемой: вход, «подумать», действия, и обратно к «подумать».
</p>

<p>
  Главный вопрос цикла: когда из него выходить. Условий выхода шесть:
</p>

<ul>
  <li><b>Success:</b> задача решена, модель пишет ответ вместо вызова;</li>
  <li><b>User feedback:</b> человек остановил агента или ответил на его вопрос;</li>
  <li><b>Max iterations:</b> кончились разрешённые шаги;</li>
  <li><b>Max tokens:</b> кончился бюджет токенов, то есть денег;</li>
  <li><b>Max time:</b> вышло время;</li>
  <li><b>No progress:</b> агент повторяет одно и то же действие с тем же результатом.</li>
</ul>

<p>
  Первые два условия задают успех и человека, остальные четыре составляют стоп-контроллер: они срабатывают, когда агент сам остановиться не может.
  Посмотрим пошагово, через какую дверь выходит цикл на трёх сценариях; те же сценарии потом можно подвигать в виджете.
</p>



<div class="stage" id="stageExits" tabindex="0">
  <div class="stage-figure">
<svg id="ext" viewBox="0 0 960 480" role="img" aria-label="Агентный цикл и шесть условий выхода на трёх сценариях"><style>#ext { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ext-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ext-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ext-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ext-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ext-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="in"><rect x="24" y="150" width="120" height="56" rx="10" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.5"/><text x="84" y="175" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Вход</text><text x="84" y="196" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">задача</text><line x1="146" y1="170" x2="208" y2="118" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/></g><g data-key="th"><rect x="210" y="70" width="160" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="290" y="95" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Подумать</text><text x="290" y="116" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">вызов модели</text></g><g data-key="ac"><rect x="210" y="250" width="160" height="56" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="290" y="275" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Действие</text><text x="290" y="296" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">инструмент</text><line x1="260" y1="128" x2="260" y2="246" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/></g><g data-key="back"><line x1="330" y1="246" x2="330" y2="130" stroke="#8F7406" stroke-width="1.8" marker-end="url(#ext-ary)"/><text x="342" y="192" font-size="13" fill="#8F7406" text-anchor="start" font-weight="400">наблюдение</text></g><g data-key="chk"><rect x="420" y="160" width="130" height="56" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="485" y="185" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Проверка</text><text x="485" y="206" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">после шага</text><line x1="372" y1="268" x2="440" y2="218" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/><line x1="440" y1="158" x2="372" y2="112" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/><text x="452" y="146" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">дальше</text></g><g data-key="doors"><line x1="552" y1="188" x2="618" y2="50" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="26" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="638" y="47" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Success</text><text x="638" y="65" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">задача решена</text><line x1="552" y1="188" x2="618" y2="112" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="88" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="638" y="109" font-size="15" fill="#111111" text-anchor="start" font-weight="700">User feedback</text><text x="638" y="127" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">вмешался человек</text><line x1="552" y1="188" x2="618" y2="174" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="150" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="171" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max iterations</text><text x="638" y="189" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">кончились шаги</text><line x1="552" y1="188" x2="618" y2="236" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="212" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="233" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max tokens</text><text x="638" y="251" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">кончился бюджет</text><line x1="552" y1="188" x2="618" y2="298" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="274" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="295" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max time</text><text x="638" y="313" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">вышло время</text><line x1="552" y1="188" x2="618" y2="360" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="336" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="357" font-size="15" fill="#111111" text-anchor="start" font-weight="700">No progress</text><text x="638" y="375" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">повтор без изменений</text></g><g data-key="hit0" data-only="1"><rect x="620" y="26" width="316" height="48" rx="8" fill="#E6F2D8" stroke="#73B222" stroke-width="3"/><text x="638" y="47" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Success</text><text x="638" y="65" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">задача решена</text><text x="924" y="56" font-size="13" fill="#73B222" text-anchor="end" font-weight="700">← выход</text></g><g data-key="hit1" data-only="1"><rect x="620" y="88" width="316" height="48" rx="8" fill="#E6F2D8" stroke="#73B222" stroke-width="3"/><text x="638" y="109" font-size="15" fill="#111111" text-anchor="start" font-weight="700">User feedback</text><text x="638" y="127" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">вмешался человек</text><text x="924" y="118" font-size="13" fill="#73B222" text-anchor="end" font-weight="700">← выход</text></g><g data-key="hit2" data-only="1"><rect x="620" y="150" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="171" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max iterations</text><text x="638" y="189" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">кончились шаги</text><text x="924" y="180" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← выход</text></g><g data-key="hit3" data-only="1"><rect x="620" y="212" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="233" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max tokens</text><text x="638" y="251" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">кончился бюджет</text><text x="924" y="242" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← выход</text></g><g data-key="hit4" data-only="1"><rect x="620" y="274" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="295" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max time</text><text x="638" y="313" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">вышло время</text><text x="924" y="304" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← выход</text></g><g data-key="hit5" data-only="1"><rect x="620" y="336" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="357" font-size="15" fill="#111111" text-anchor="start" font-weight="700">No progress</text><text x="638" y="375" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">повтор без изменений</text><text x="924" y="366" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← выход</text></g><g data-key="off" data-only="1"><line x1="570" y1="40" x2="600" y2="390" stroke="#C30B0A" stroke-width="3"/><line x1="600" y1="40" x2="570" y2="390" stroke="#C30B0A" stroke-width="3"/><rect x="616" y="402" width="324" height="50" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><text x="778" y="433" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">стоп-контроллер выключен</text></g><g data-key="panel"><rect x="24" y="336" width="560" height="130" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1" data-only="1"><text x="44" y="362" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЦИКЛ</text><text x="44" y="398" font-size="15" fill="#111111" text-anchor="start" font-weight="400">вход → подумать → действие → наблюдение → подумать …</text><text x="44" y="424" font-size="15" fill="#111111" text-anchor="start" font-weight="400">один вызов модели и один вызов инструмента на шаг</text></g><g data-key="p2" data-only="1"><text x="44" y="362" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПРОВЕРКА</text><text x="44" y="398" font-size="15" fill="#111111" text-anchor="start" font-weight="400">после каждого шага по порядку: успех, токены,</text><text x="44" y="424" font-size="15" fill="#111111" text-anchor="start" font-weight="400">время, повторы, число шагов</text></g><g data-key="p3" data-only="1"><text x="44" y="362" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">СЦЕНАРИЙ: БАГИ АВТОРИЗАЦИИ</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">шагов</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токенов</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">5 760</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">время</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">18 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">повторов подряд</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p4" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">СЦЕНАРИЙ: ПЕТЛЯ, МЕТКА «AUTH»</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">шагов</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токенов</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">4 740</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">время</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">12 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">повторов подряд</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text></g><g data-key="p5" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">СЦЕНАРИЙ: ЧТЕНИЕ КОДА, ЛИМИТ 50 000</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">шагов</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">5</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токенов</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">68 250</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">время</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">40 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">повторов подряд</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p6" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ЧТЕНИЕ КОДА, ЛИМИТ 500 000</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">шагов</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">10</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токенов</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">290 250</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">время</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">80 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">повторов подряд</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p7" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ПЕТЛЯ БЕЗ ЛИМИТОВ</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">шагов</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">60+</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">токенов</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">488 100</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">время</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">240 с</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">повторов подряд</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">60</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="in th ac back panel p1" data-focus="th ac back">
      <div class="step-kicker">Шаг 1 · цикл</div>
      <h4>Подумать, действовать, снова подумать</h4>
      <p>Схема агентного цикла: вход, «подумать» (вызов модели), действие (вызов инструмента), наблюдение и снова «подумать». ReAct и Plan-Execute живут внутри этого цикла и различаются только тем, как модель выбирает следующее действие.</p><p>Сам по себе цикл не знает, когда остановиться. Справа шесть выходов, они пока приглушены.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors p2" data-focus="chk doors">
      <div class="step-kicker">Шаг 2 · выходы</div>
      <h4>После каждого шага шесть проверок</h4>
      <p>После каждого шага обвязка проверяет условия выхода. Два зелёных означают нормальный конец: модель ответила без вызова (success) или вмешался человек (user feedback). Четыре красных составляют стоп-контроллер: они останавливают агента, который сам не останавливается.</p><p>Проверки идут по порядку: успех, токены, время, повторы, число шагов. В сценариях ниже лимиты такие: 10 шагов, 50 000 токенов, 120 секунд, 3 одинаковых шага подряд.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit0 p3" data-focus="hit0">
      <div class="step-kicker">Шаг 3 · success</div>
      <h4>Баги авторизации: ответ на 3-м шаге</h4>
      <p>Поиск, расчёт в Python, ответ: на шаге 3 модель пишет текст без вызова, и цикл выходит через success. Модель прочитала и написала 5 760 токенов за 18 секунд; ни один лимит не приблизился.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit5 p4" data-focus="hit5">
      <div class="step-kicker">Шаг 4 · no progress</div>
      <h4>Петля: три одинаковых шага подряд</h4>
      <p>Модель ищет по несуществующей метке <code>auth</code>, получает 0 issues и повторяет тот же вызов. Третий одинаковый шаг с тем же результатом срабатывает на проверке повторов: выход no progress на шаге 3, потрачено 4 740 токенов. Без этой проверки агент дошёл бы до лимита шагов.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit3 p5" data-focus="hit3">
      <div class="step-kicker">Шаг 5 · max tokens</div>
      <h4>Чтение кода: бюджет токенов кончился на 5-м шаге</h4>
      <p>Каждый шаг читает файл в 6000 токенов, и контекст растёт на 6150 за шаг. За 5 шагов модель прочитала и написала 68 250 токенов при лимите 50 000: выход max tokens.</p><p>Ответа агент не дал. Расчёт этой суммы ниже, в блоке «Считаем руками».</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit2 p6" data-focus="hit2">
      <div class="step-kicker">Шаг 6 · max iterations</div>
      <h4>Подняли бюджет: теперь кончились шаги</h4>
      <p>С лимитом 500 000 токенов тот же сценарий упирается в 10 шагов: выход max iterations, 290 250 токенов. Ответ лежит на 12-м шаге, и до него агент дойдёт, только если поднять оба лимита. Лимиты подбирают под задачу вместе, а не по одному.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors off p7" data-focus="off">
      <div class="step-kicker">Шаг 7 · антипаттерн</div>
      <h4>Без стоп-контроллера петля не кончается</h4>
      <p>Выключим все четыре лимита. Сценарий с меткой <code>auth</code> никогда не дойдёт до success: модель повторяет один и тот же поиск. За 60 шагов он прочитает 488 100 токенов и будет продолжать, пока его не остановит человек или не кончатся деньги на счёте.</p><p>Это первый антипаттерн: ReAct без стоп-контроллера. В виджете ниже его можно включить флажком.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Самый неочевидный из лимитов токенный. На каждом шаге модель читает весь контекст заново, а контекст растёт с каждым шагом, поэтому сумма растёт быстрее числа шагов.
</p>



### Считаем руками: сколько токенов съедает цикл

<p>
  Возьмём сценарий «чтение большого кода» из виджета. Перед первым шагом в контексте <span class="math-inline" data-tex="c_0 = 1 200"></span> токенов. На каждом шаге модель читает весь контекст и пишет ответ
  из 150 токенов, потом в контекст добавляются этот ответ и прочитанный файл (6000). Значит, контекст растёт на <span class="math-inline" data-tex="\Delta = 150 + 6000 = 6 150"></span> за шаг.
</p>


<div class="worked-example">
<div class="worked-label">Токены за n шагов</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">контекст</div><div class="math-display worked-trace-math" data-tex="c_k = c_0 + (k-1)\,\Delta = 1\,200 + (k-1)\cdot 6\,150"></div><div class="worked-trace-note">на шаге <span class="math-inline" data-tex="k"></span> модель читает <span class="math-inline" data-tex="c_k"></span> токенов</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сумма</div><div class="math-display worked-trace-math" data-tex="S_n = \sum_{k=1}^{n}(c_k + 150) = n\,(c_0 + 150) + \Delta\,\frac{n(n-1)}{2}"></div><div class="worked-trace-note">арифметическая прогрессия: <span class="math-inline" data-tex="\sum_{k=1}^{n}(k-1) = \frac{n(n-1)}{2}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 4</div><div class="math-display worked-trace-math" data-tex="S_4 = 4\cdot 1\,350 + 6\,150\cdot\frac{4\cdot 3}{2} = 5\,400 + 36\,900 = 42\,300"></div><div class="worked-trace-note">меньше лимита 50 000</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 5</div><div class="math-display worked-trace-math" data-tex="S_5 = 5\cdot 1\,350 + 6\,150\cdot\frac{5\cdot 4}{2} = 6\,750 + 61\,500 = 68\,250"></div><div class="worked-trace-note">больше 50 000: стоп по токенам</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 12</div><div class="math-display worked-trace-math" data-tex="S_{12} = 12\cdot 1\,350 + 6\,150\cdot 66 = 422\,100"></div><div class="worked-trace-note">столько стоил бы путь до ответа</div></div>
</div>
<p class="worked-reading">Последний контекст при <span class="math-inline" data-tex="n = 12"></span> равен 69 000 токенам, а прочитано за весь путь 422 100: в шесть раз больше. Слагаемое <span class="math-inline" data-tex="\Delta\,n(n-1)/2"></span> растёт как квадрат числа шагов.</p>
</div>

<div class="sv-live" id="loopLive">
  <div class="sv-live-head"><strong>Интерактив: агентный цикл и условия выхода</strong>
    <p>Три сценария и четыре лимита. После каждого шага цикл проверяет условия по порядку: успех, токены, время, повторы, число шагов. Счётчик токенов складывает всё, что модель прочитала и написала.</p></div>
  <div class="sv-btns" id="loopScen" style="margin-top:14px"></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-controls" style="grid-template-columns: repeat(2, minmax(0, 1fr))">
      <div class="sv-control"><label for="lIter"><span>max iterations</span> <output id="lIterOut"></output></label><input id="lIter" type="range" min="1" max="30" value="10" step="1"></div>
      <div class="sv-control"><label for="lTok"><span>max tokens, тысяч</span> <output id="lTokOut"></output></label><input id="lTok" type="range" min="5" max="500" value="50" step="5"></div>
      <div class="sv-control"><label for="lTime"><span>max time, секунд</span> <output id="lTimeOut"></output></label><input id="lTime" type="range" min="10" max="300" value="120" step="10"></div>
      <div class="sv-control"><label for="lRep"><span>нет прогресса: одно действие подряд</span> <output id="lRepOut"></output></label><input id="lRep" type="range" min="2" max="6" value="3" step="1"></div>
      <label class="ag-check" style="grid-column: 1 / -1"><input type="checkbox" id="lOff"> выключить все лимиты (ReAct без стоп-контроллера)</label>
      <div class="sv-btns" style="grid-column: 1 / -1"><button type="button" id="lPlay">проиграть по шагам</button><button type="button" id="lReset">лимиты по умолчанию</button></div>
    </div>
  </div>
  <div class="ag-verdict" id="lVerdict"></div>
  <div class="ag-cells" id="lCells"></div>
  <div class="ag-meter"><div><span>токенов прочитано и написано</span><span id="lMTok"></span></div><div class="ag-track"><div class="ag-fill" id="lFTok"></div></div></div>
  <div class="ag-meter"><div><span>время</span><span id="lMTime"></span></div><div class="ag-track"><div class="ag-fill" id="lFTime"></div></div></div>
  <div class="ag-log"><table class="ag-tab"><thead><tr><th>шаг</th><th>действие → наблюдение</th><th>прочитал</th><th>всего</th></tr></thead><tbody id="lLog"></tbody></table></div>
</div>
<script>
(function () {
  var root = document.getElementById('loopLive'); if (!root) return;
  var OUT = 150;
  var S = {
    A: {name: 'баги авторизации', c0: 1200, sec: 6, step: function (k) {
      if (k === 1) return ['search_issues(label="authentication")', '5 issues с датами', 600, false];
      if (k === 2) return ['python: дни, среднее', 'среднее 6,0', 60, false];
      return ['ответ пользователю', 'готово', 0, true]; }},
    B: {name: 'петля: метка угадана неверно', c0: 1200, sec: 4, step: function () { return ['search_issues(label="auth")', '0 issues', 80, false]; }},
    C: {name: 'чтение большого кода', c0: 1200, sec: 8, step: function (k) {
      if (k === 12) return ['ответ пользователю', 'причина найдена', 0, true];
      return ['read_file(файл ' + k + ')', 'текст файла', 6000, false]; }}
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
  var MSG = {win: ['ok', 'Success', 'Агент дошёл до ответа раньше любого лимита.'], tok: ['bad', 'Max tokens', 'Бюджет токенов кончился раньше, чем агент дошёл до ответа.'],
    time: ['bad', 'Max time', 'Время вышло раньше, чем агент дошёл до ответа.'], rep: ['bad', 'No progress', 'Агент повторил одно и то же действие с тем же результатом; ждать дальше нечего.'],
    iter: ['bad', 'Max iterations', 'Кончились разрешённые шаги.'], cap: ['bad', 'Не остановился', 'Лимитов нет, агент крутится дальше. Симуляция оборвана на 60-м шаге; настоящий агент тратил бы деньги, пока его не остановит человек.']};
  function draw(upto) {
    var r = run(), n = upto == null ? r.rows.length : upto, rows = r.rows.slice(0, n), done = n === r.rows.length, last = rows[rows.length - 1];
    document.getElementById('lIterOut').textContent = el.lIter.value;
    document.getElementById('lTokOut').textContent = th(+el.lTok.value * 1000);
    document.getElementById('lTimeOut').textContent = el.lTime.value + ' с';
    document.getElementById('lRepOut').textContent = el.lRep.value + ' раза';
    ids.forEach(function (i) { el[i].disabled = r.no; });
    Array.prototype.forEach.call(sc.children, function (b) { b.classList.toggle('is-on', b.dataset.k === cur); });
    var v = document.getElementById('lVerdict');
    if (done) { var m = MSG[r.why]; v.className = 'ag-verdict ' + m[0]; v.innerHTML = '<b>' + m[1] + ' на шаге ' + last.k + '</b>' + m[2]; }
    else { v.className = 'ag-verdict no'; v.innerHTML = '<b>Шаг ' + last.k + '</b>цикл идёт, условия выхода пока не сработали'; }
    var h = '';
    rows.slice(0, 40).forEach(function (x, i) { var c = 'ag-cell' + (x.rep > 1 ? ' rep' : '') + (x.win ? ' win' : '') + (done && i === rows.length - 1 && !x.win ? ' stop' : '');
      h += '<span class="' + c + '" title="шаг ' + x.k + ': ' + x.act + '">' + x.k + '</span>'; });
    if (rows.length > 40) h += '<span class="ag-cell more">… ещё ' + (rows.length - 40) + '</span>';
    document.getElementById('lCells').innerHTML = h;
    var tc = r.no ? last.tot : r.L.tok, mc = r.no ? last.t : r.L.tm;
    document.getElementById('lMTok').textContent = th(last.tot) + (r.no ? '' : ' из ' + th(r.L.tok));
    document.getElementById('lMTime').textContent = last.t + ' с' + (r.no ? '' : ' из ' + r.L.tm + ' с');
    var ft = document.getElementById('lFTok'), fm = document.getElementById('lFTime');
    ft.style.width = Math.min(100, 100 * last.tot / tc) + '%'; ft.classList.toggle('over', !r.no && last.tot > r.L.tok);
    fm.style.width = Math.min(100, 100 * last.t / mc) + '%'; fm.classList.toggle('over', !r.no && last.t > r.L.tm);
    var lg = '';
    rows.forEach(function (x) { lg += '<tr><td>' + x.k + '</td><td><code>' + x.act + '</code> → ' + x.obs + (x.rep > 1 ? ' (повтор ' + x.rep + ')' : '') + '</td><td>' + th(x.read) + '</td><td>' + th(x.tot) + '</td></tr>'; });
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
  Проверьте в виджете три вещи. Сценарий «петля» останавливается проверкой повторов на 3-м шаге, а если разрешить больше повторов, то позже. С выключенными лимитами
  он крутится бесконечно: это антипаттерн «ReAct без стоп-контроллера», в лимите 60 шагов он прочитал бы 488 100 токенов, так и не ответив. Сценарий «чтение большого кода» упирается в токены на 5-м шаге; если поднять токены до 500 000, он упрётся в
  10 шагов, и только когда поднять и шаги, дойдёт до ответа на 12-м. Сценарий с багами авторизации заканчивается успехом на 3-м шаге при любых разумных лимитах.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> агентный цикл выходит по успеху, по слову человека или по стоп-контроллеру: шаги, токены, время, отсутствие прогресса. Токены за <span class="math-inline" data-tex="n"></span> шагов
  <span class="math-inline" data-tex="S_n = n(c_0 + 150)"></span> <span class="math-inline" data-tex="+\ \Delta\,n(n-1)/2"></span> растут как квадрат <span class="math-inline" data-tex="n"></span>: в сценарии чтения кода 68 250 за 5 шагов и 422 100 за 12.
</div>

---


## Часть 11. От схемы к коду

<p>
  Ниже агентный цикл в несколько десятков строк на Python. Настоящую модель заменяет заглушка <code>ScriptedLLM</code>, которая отдаёт заранее записанные ответы:
  так код запускается без ключей API и показывает именно цикл, а не качество модели. Среда тоже игрушечная: шесть issues в списке.
  Первый блок повторяет ReAct из части 8: два вызова инструментов и ответ.
</p>


```python
import json
from datetime import date

# Среда (часть 4): закрытые issues репозитория. Даты условные, как в части 8.
ISSUES = [
    {"number": 101, "labels": ["bug", "authentication"], "opened": "2026-03-03", "closed": "2026-03-05"},
    {"number": 118, "labels": ["bug", "authentication"], "opened": "2026-03-10", "closed": "2026-03-19"},
    {"number": 120, "labels": ["docs"], "opened": "2026-03-11", "closed": "2026-03-12"},
    {"number": 124, "labels": ["bug", "authentication"], "opened": "2026-03-12", "closed": "2026-03-16"},
    {"number": 131, "labels": ["authentication"], "opened": "2026-03-20", "closed": "2026-03-21"},
    {"number": 140, "labels": ["bug", "authentication"], "opened": "2026-03-22", "closed": "2026-04-05"},
]


# Инструменты (часть 5): обычные функции с понятным входом и выходом.
def search_issues(label):
    return [{"number": i["number"], "opened": i["opened"], "closed": i["closed"]}
            for i in ISSUES if label in i["labels"]]


def python(code):
    # настоящий агент исполняет код модели в изолированном окружении, здесь хватит exec
    env = {"date": date}
    exec(code, env)
    return env["result"]


TOOLS = {"search_issues": search_issues, "python": python}


class ScriptedLLM:
    """Заглушка вместо модели: отдаёт заранее записанные ответы по очереди."""
    def __init__(self, replies):
        self.replies = list(replies)

    def __call__(self, messages):
        return self.replies.pop(0)


def short(x):
    return f"{len(x)} issues" if isinstance(x, list) else x


def run_agent(llm, task, max_steps=10):
    messages = [{"role": "system", "content": "Ты агент. Инструменты: " + ", ".join(TOOLS)},
                {"role": "user", "content": task}]
    for step in range(1, max_steps + 1):
        reply = llm(messages)                                   # мысль и действие (часть 8)
        messages.append({"role": "assistant", "content": json.dumps(reply, ensure_ascii=False)})
        if "answer" in reply:                                   # выход: успех (часть 10)
            print(f"шаг {step}: ответ")
            return reply["answer"], messages
        try:
            result = TOOLS[reply["tool"]](**reply["args"])      # вызов исполняет программа (часть 5)
        except Exception as e:
            result = f"ошибка: {e}"                             # ошибка тоже наблюдение
        print(f"шаг {step}: {reply['tool']} -> {short(result)}")
        messages.append({"role": "tool", "content": json.dumps(result, ensure_ascii=False)})
    return "остановлен: max_steps", messages


CODE = """
pairs = [("2026-03-03", "2026-03-05"), ("2026-03-10", "2026-03-19"), ("2026-03-12", "2026-03-16"),
         ("2026-03-20", "2026-03-21"), ("2026-03-22", "2026-04-05")]
d = [(date.fromisoformat(c) - date.fromisoformat(o)).days for o, c in pairs]
result = {"days": d, "mean": sum(d) / len(d), "median": sorted(d)[len(d) // 2]}
"""
llm = ScriptedLLM([
    {"thought": "Нужны закрытые issues про авторизацию", "tool": "search_issues", "args": {"label": "authentication"}},
    {"thought": "Посчитаю дни между датами", "tool": "python", "args": {"code": CODE}},
    {"answer": "В среднем 6 дней (5 багов), медиана 4 дня"},
])
answer, messages = run_agent(llm, "За сколько дней в среднем закрывают баги про авторизацию?")
print(messages[-2]["content"])
print(answer)
print("сообщений в контексте:", len(messages))

# вывод:
# шаг 1: search_issues -> 5 issues
# шаг 2: python -> {'days': [2, 9, 4, 1, 14], 'mean': 6.0, 'median': 4}
# шаг 3: ответ
# {"days": [2, 9, 4, 1, 14], "mean": 6.0, "median": 4}
# В среднем 6 дней (5 багов), медиана 4 дня
# сообщений в контексте: 7
```


<p>
  Во втором блоке цикл обёрнут в класс с лимитами из части 10. Заглушка каждый раз ищет по несуществующей метке <code>auth</code>, как в сценарии «петля».
  С проверкой повторов агент останавливается на 3-м шаге, без неё доходит до <code>max_steps</code>.
</p>


```python
import json, time


class Agent:
    """Агентный цикл части 10: инструменты, лимиты и проверка прогресса."""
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
                return f"Success на шаге {step}: {reply['answer']}"
            result = self.tools[reply["tool"]](**reply["args"])
            messages.append({"role": "tool", "content": json.dumps(result, ensure_ascii=False)})
            sig = json.dumps([reply["tool"], reply["args"], result], ensure_ascii=False)
            repeats = repeats + 1 if sig == prev else 1           # то же действие с тем же результатом
            prev = sig
            print(f"  шаг {step}: {reply['tool']}{reply['args']} -> {result} (подряд: {repeats})")
            if time.time() - start > self.max_seconds:
                return f"Max time на шаге {step}"
            if repeats >= self.max_repeats:
                return f"No progress на шаге {step}"
        return f"Max iterations: {self.max_steps} шагов"


class Stubborn:
    """Заглушка модели, которая каждый раз ищет по метке auth (сценарий «петля» из части 10)."""
    def __call__(self, messages):
        return {"thought": "Поищу ещё раз", "tool": "search_issues", "args": {"label": "auth"}}


tools = {"search_issues": lambda label: [] if label == "auth" else [101, 118, 124, 131, 140]}
print("max_repeats = 3")
print(Agent(Stubborn(), tools).run("Баги авторизации?"))
print("max_repeats выключен, max_steps = 5")
print(Agent(Stubborn(), tools, max_steps=5, max_repeats=10**9).run("Баги авторизации?"))

# вывод:
# max_repeats = 3
#   шаг 1: search_issues{'label': 'auth'} -> [] (подряд: 1)
#   шаг 2: search_issues{'label': 'auth'} -> [] (подряд: 2)
#   шаг 3: search_issues{'label': 'auth'} -> [] (подряд: 3)
# No progress на шаге 3
# max_repeats выключен, max_steps = 5
#   шаг 1: search_issues{'label': 'auth'} -> [] (подряд: 1)
#   шаг 2: search_issues{'label': 'auth'} -> [] (подряд: 2)
#   шаг 3: search_issues{'label': 'auth'} -> [] (подряд: 3)
#   шаг 4: search_issues{'label': 'auth'} -> [] (подряд: 4)
#   шаг 5: search_issues{'label': 'auth'} -> [] (подряд: 5)
# Max iterations: 5 шагов
```


<p>
  Третий блок повторяет Plan-Execute из части 9. Планировщик тоже заглушка: первый план с меткой <code>auth</code> он пишет вслепую, при перепланировании берёт метку
  из наблюдения шага 1. Без replan агент отвечает «багов нет», с replan находит 6 дней.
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
    "answer": lambda prev: f"в среднем {sum(prev) / len(prev)} дней" if prev else "закрытых багов про авторизацию нет",
}


def planner(task, state=None):
    """Заглушка LLM-планировщика. Первый план пишется до наблюдений, метка угадана по задаче."""
    if state is None:
        return [("list_labels", {}), ("search_issues", {"label": "auth"}), ("days", {}), ("answer", {})]
    labels = state["observations"][0]                     # наблюдение шага 1
    label = next(l for l in labels if l.startswith("auth"))
    return state["plan"][:1] + [("search_issues", {"label": label}), ("days", {}), ("answer", {})]


def plan_execute(task, replan=True):
    state = {"version": 1, "plan": planner(task), "progress": 0, "observations": []}
    while state["progress"] < len(state["plan"]):         # явное состояние: plan, progress, step
        tool, args = state["plan"][state["progress"]]
        prev = state["observations"][-1] if state["observations"] else None
        result = TOOLS[tool](prev, **args)
        print(f"  v{state['version']} шаг {state['progress'] + 1}: {tool}{args} -> {result}")
        if result == [] and replan:                        # пустой результат: вернуть план планировщику
            state["plan"] = planner(task, state)
            state["version"] += 1
            continue
        state["observations"].append(result)
        state["progress"] += 1
    return state["observations"][-1]


print("без replan:", plan_execute("Баги авторизации?", replan=False))
print("с replan:", plan_execute("Баги авторизации?"))

# вывод:
#   v1 шаг 1: list_labels{} -> ['bug', 'authentication', 'ui', 'docs', 'question']
#   v1 шаг 2: search_issues{'label': 'auth'} -> []
#   v1 шаг 3: days{} -> []
#   v1 шаг 4: answer{} -> закрытых багов про авторизацию нет
# без replan: закрытых багов про авторизацию нет
#   v1 шаг 1: list_labels{} -> ['bug', 'authentication', 'ui', 'docs', 'question']
#   v1 шаг 2: search_issues{'label': 'auth'} -> []
#   v2 шаг 2: search_issues{'label': 'authentication'} -> [('2026-03-03', '2026-03-05'), ('2026-03-10', '2026-03-19'), ('2026-03-12', '2026-03-16'), ('2026-03-20', '2026-03-21'), ('2026-03-22', '2026-04-05')]
#   v2 шаг 3: days{} -> [2, 9, 4, 1, 14]
#   v2 шаг 4: answer{} -> в среднем 6.0 дней
# с replan: в среднем 6.0 дней
```


<p>
  Те же части есть у настоящих агентов для программирования, например Claude Code и Cursor в режиме агента. Модель там настоящая, инструменты читают и правят файлы,
  ищут по коду и запускают команды в терминале, а цикл крутится, пока задача не решена или человек не вмешался.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>часть агента</th><th>код статьи</th><th>Claude Code</th><th>Cursor (режим агента)</th></tr>
  <tr><td>LLM</td><td><code>ScriptedLLM</code> (заглушка)</td><td>модель Claude</td><td>выбранная модель</td></tr>
  <tr><td>инструменты</td><td><code>TOOLS</code>: функции</td><td>чтение и правка файлов, поиск, терминал</td><td>чтение и правка файлов, поиск, терминал</td></tr>
  <tr><td>цикл</td><td><code>run_agent</code>, <code>Agent.run</code></td><td>агентный цикл до ответа</td><td>агентный цикл до ответа</td></tr>
  <tr><td>долгосрочная память</td><td>нет</td><td>файл <code>CLAUDE.md</code> в проекте</td><td>правила проекта (<code>.cursor/rules</code>)</td></tr>
  <tr><td>сжатие контекста</td><td>нет</td><td>команда <code>/compact</code> и автосжатие</td><td>суммаризация длинного чата</td></tr>
  <tr><td>права</td><td>список <code>TOOLS</code></td><td>запрос подтверждения перед командами</td><td>запрос подтверждения перед командами</td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> агентный цикл в коде занимает десяток строк: вызвать модель, если в ответе вызов, исполнить его и дописать результат в контекст, проверить лимиты, повторить.
  Всё остальное (какие инструменты, какие права, как хранить память, когда остановиться) решает обвязка, и именно её пишут разработчики агентов.
</div>

---


## Часть 12. Что важно уметь восстановить по памяти

<div class="end-list">
  <ol>
    <li>Один вызов LLM превращает промпт в ответ; знания заморожены датой обучения, доступа к сети и данным компании нет. Инструменты, RAG и память превращают модель в систему, которой дают задачу.</li>
    <li>Агент = восприятие + рассуждение + действие. RPA действует по правилу без рассуждения. Агентность меряют числом шагов без человека: уровни 0–3.</li>
    <li>Агент нужен, если порядок шагов нельзя описать заранее, следующий шаг зависит от результата предыдущего и есть условие остановки. Иначе pipeline или workflow.</li>
    <li>Эталонный агент: LLM, инструменты, память, действия; снаружи среда, цикл «наблюдение, действие, обратная связь».</li>
    <li>Вызов инструмента: описание в системном сообщении, модель пишет JSON с именем и аргументами, программа проверяет и исполняет, результат или ошибка возвращаются сообщением <code>tool</code>.</li>
    <li>Краткосрочная память равна контексту: <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>. При переполнении сжимают или выбрасывают старые шаги, но не задачу. Долгосрочная память лежит снаружи и кладётся в контекст текстом.</li>
    <li>Harness: промпт, инструменты, цикл, права, память, стоп-контроллер, проверки. Чем сильнее модель, тем тоньше обвязка.</li>
    <li>ReAct: мысль → действие → наблюдение, состояние в контексте, лимит <code>max_steps</code>. Подходит для исследования и незнакомой среды.</li>
    <li>Plan-Execute: планировщик и исполнитель, явные plan / progress / step, replan при неожиданном результате. Без replan план устаревает после первого шага.</li>
    <li>Выход из цикла: success, user feedback, max iterations, max tokens, max time, no progress. Прочитанные токены <span class="math-inline" data-tex="S_n = n(c_0 + 150)"></span> <span class="math-inline" data-tex="+\ \Delta\,n(n-1)/2"></span> растут квадратично.</li>
  </ol>
</div>

<p>
  Модель в агенте та же, что в статьях про GPT и декодирование: она по-прежнему пишет следующий токен по контексту. Агентом её делают программа, которая часть
  этого текста исполняет, и цикл, который возвращает результат обратно в контекст. Поэтому, когда агент ошибается, причину ищут в двух местах: что модель увидела
  в контексте и что программа разрешила ей сделать.
</p>

<p class="tiny">
  Все числа статьи условные: даты пяти issues (2, 9, 4, 1 и 14 дней до закрытия), имена меток, размеры сообщений в токенах (система 900, наблюдение 600),
  окно в 8 000 токенов, время шагов и сценарии виджета придуманы для иллюстрации. Агент не запускался, к GitHub не было ни одного запроса;
  номера issues не относятся к настоящему репозиторию openclaw. Все производные числа (среднее, медиана, длина контекста, суммы токенов, остановки виджета) посчитаны скриптом,
  код части 11 исполнен на тех же данных. ReAct: S. Yao и др., «ReAct: Synergizing Reasoning
  and Acting in Language Models», 2022. Plan-Execute: L. Wang и др., «Plan-and-Solve Prompting», 2023.
</p>

