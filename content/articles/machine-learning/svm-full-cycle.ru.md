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
</style>

<p class="lead">
  Метод опорных векторов (SVM) проводит между двумя классами самую широкую полосу. Разберём его целиком
  на тех же студентах, что в статье про логистическую регрессию: от геометрии полосы до кода и ядер,
  с каждым числом, посчитанным на калькуляторе.
</p>

<p>
  Статья самодостаточна: расстояние до прямой, производные и двойственная задача выводятся здесь же.
  Из математики нужны производная сложной функции и умножение матриц. Каждая формула сначала
  записана буквами, а потом посчитана на числах сквозного примера.
</p>

<p>
  Порядок такой. Сначала студенты на плоскости и вопрос, какую из разделяющих прямых выбрать. Потом
  геометрия полосы, hinge loss и прямая, которую можно подвигать руками. Затем модель как один нейрон, её
  матричная запись, прямой и обратный проход в формах и в числах, шаг спуска и код на NumPy и PyTorch
  со сверкой по sklearn. В конце опорные векторы и параметр C, двойственная задача, ядра и анатомия обучения.
</p>

<div class="semantic-key">
  <span>данные: признаки и метки</span>
  <span>параметры и операции</span>
  <span>то, что модель посчитала</span>
  <span>потеря и градиенты</span>
</div>

<div class="callout-blue">
  <strong>Если вы читали статью про логистическую регрессию,</strong> части 3–12 покажутся знакомыми: схемы те же, и меняются в них
  две вещи. Вместо сигмоиды и log loss стоит hinge loss, а к потере добавлен штраф на длину весов. Всё, что от этого
  меняется в формулах и числах, разобрано по шагам.
</div>

<div class="callout-blue">
  <strong>Как работать с интерактивами:</strong> нажимайте «Далее» и смотрите только на яркую часть схемы.
  Расположение блоков от шага к шагу не меняется. Каждый шаг разобран в панели под схемой.
  Стрелки ← → на клавиатуре работают, когда сцена в фокусе.
</div>

---


## Часть 1. Какая задача перед нами

<p>
  Задача та же, что в логистической регрессии: для каждого студента известно, сколько часов он готовился
  и сколько занятий пропустил, и чем кончился экзамен. По этим двум числам хотим предсказывать исход для новых студентов.
</p>

<p>
  Логистическая регрессия отвечала вероятностью. Метод опорных векторов отвечает сразу классом: он ищет
  прямую, которая отделяет сдавших от несдавших, и смотрит, по какую сторону от неё оказался студент.
  Вопрос в том, какую прямую выбрать, если подходящих много.
</p>

<p>Начнём с двенадцати студентов, которых можно разделить прямой без ошибок. Посмотрим пошагово.</p>


<div class="stage" id="stageTK" tabindex="0">
  <div class="stage-figure">
<svg id="svmTK" viewBox="0 0 960 384" role="img" aria-label="Двенадцать студентов на плоскости, разделяющие прямые и самая широкая полоса"><style>#svmTK { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmTK-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmTK-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmTK-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmTK-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmTK-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">часы и пропуски одного студента — точка; цвет — сдал или нет</text><clipPath id="svmTK-clip"><rect x="95" y="96" width="825" height="217.5"/></clipPath><rect x="95" y="96" width="825" height="217.5" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="170" y1="96" x2="170" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="170" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="320" y1="96" x2="320" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="320" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><line x1="470" y1="96" x2="470" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="470" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><line x1="620" y1="96" x2="620" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="620" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="770" y1="96" x2="770" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="770" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">5</text><line x1="920" y1="96" x2="920" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="920" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><line x1="95" y1="295.5" x2="920" y2="295.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="299.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="95" y1="220.5" x2="920" y2="220.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="224.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,5</text><line x1="95" y1="145.5" x2="920" y2="145.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="149.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="920" y="347.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">часы подготовки, десятки часов</text><text x="95" y="88" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">пропуски, десятки</text><g data-key="l1"><line x1="-1098.25" y1="6207.52" x2="2007.58" y2="-5383.59" stroke="#8A847B" stroke-width="2.2" stroke-dasharray="7 5" clip-path="url(#svmTK-clip)"/><circle cx="536" cy="108.43" r="10" fill="#FFFFFF" stroke="#8A847B" stroke-width="1.8"/><text x="536" y="112.93" font-size="12" fill="#8A847B" text-anchor="middle" font-weight="700">1</text></g><g data-key="l2"><line x1="-3578.19" y1="5108.71" x2="4135.27" y2="-4083.83" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="7 5" clip-path="url(#svmTK-clip)"/><circle cx="620" cy="105.5" r="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.8"/><text x="620" y="110" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">2</text></g><g data-key="l3"><line x1="-5271.56" y1="3128.78" x2="5461.56" y2="-2237.78" stroke="#111111" stroke-width="2.6" clip-path="url(#svmTK-clip)"/><circle cx="770" cy="108" r="10" fill="#FFFFFF" stroke="#111111" stroke-width="1.8"/><text x="770" y="112.5" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">3</text></g><g data-key="band"><polygon points="-5286.56,3098.78 5446.56,-2267.78 5476.56,-2207.78 -5256.56,3158.78" fill="#F3E8B8" fill-opacity="0.7" stroke="none" clip-path="url(#svmTK-clip)"/><line x1="-5256.56" y1="3158.78" x2="5476.56" y2="-2207.78" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmTK-clip)"/><line x1="-5286.56" y1="3098.78" x2="5446.56" y2="-2267.78" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmTK-clip)"/></g><g data-key="halves"><polygon points="-5271.56,3128.78 5461.56,-2237.78 9486.49,5812.06 -1246.64,11178.63" fill="#EEF6E2" fill-opacity="0.75" stroke="none" clip-path="url(#svmTK-clip)"/><polygon points="-5271.56,3128.78 5461.56,-2237.78 1436.64,-10287.63 -9296.49,-4921.06" fill="#FCE9E9" fill-opacity="0.75" stroke="none" clip-path="url(#svmTK-clip)"/></g><g data-key="gaps"><line x1="500" y1="205.5" x2="509.32" y2="208" stroke="#8A847B" stroke-width="2.4"/><line x1="500" y1="280.5" x2="484.25" y2="267.28" stroke="#3576C0" stroke-width="2.4"/><line x1="380" y1="265.5" x2="395" y2="295.5" stroke="#111111" stroke-width="2.4"/></g><g data-key="pts"><circle cx="170" cy="250.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="170" y="254.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="260" cy="160.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="164.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="290" cy="220.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="290" y="224.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="350" cy="115.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="350" y="119.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="380" cy="265.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="380" y="269.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="500" cy="280.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="500" y="284.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="500" cy="205.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="500" y="209.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="590" cy="295.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="590" y="299.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="620" cy="250.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="620" y="254.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="680" cy="235.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="680" y="239.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><circle cx="740" cy="190.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="740" y="194.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">11</text><circle cx="860" cy="115.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="860" y="119.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">12</text></g><g data-key="sv"><circle cx="380" cy="265.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="280.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="out" data-only="1"><circle cx="320" cy="205.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="320" y="209.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">13</text><circle cx="320" cy="205.5" r="17" fill="none" stroke="#C30B0A" stroke-width="2.4" stroke-dasharray="4 3"/></g><text x="40" y="372" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">зелёные: сдали · красные: не сдали · жёлтая полоса: зазор · синие кольца: опорные векторы</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pts mm0" data-focus="pts">
      <div class="step-kicker">Шаг 1 · данные</div>
      <h4>Двенадцать студентов и два признака</h4>
      <p>Каждый студент описан двумя числами: часы подготовки и пропущенные занятия, оба в десятках, как в статье про логистическую регрессию. По горизонтали часы, по вертикали пропуски. Цвет показывает, сдал ли студент экзамен.</p><p>Масштаб по осям одинаковый: одна клетка по горизонтали равна одной клетке по вертикали. Метод опорных векторов работает с расстояниями, а расстояния на сжатом по одной оси графике врут.</p><div class="dt-table"><table class="shape-table sv-wide-tab">
  <tr><th>№</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>10</th><th>11</th><th>12</th></tr>
  <tr><td>часы</td><td>1,0</td><td>1,6</td><td>1,8</td><td>2,2</td><td>2,4</td><td>3,2</td><td>3,2</td><td>3,8</td><td>4,0</td><td>4,4</td><td>4,8</td><td>5,6</td></tr>
  <tr><td>пропуски</td><td>0,3</td><td>0,9</td><td>0,5</td><td>1,2</td><td>0,2</td><td>0,1</td><td>0,6</td><td>0,0</td><td>0,3</td><td>0,4</td><td>0,7</td><td>1,2</td></tr>
  <tr><td>сдал</td><td>нет</td><td>нет</td><td>нет</td><td>нет</td><td>нет</td><td>да</td><td>нет</td><td>да</td><td>да</td><td>да</td><td>да</td><td>да</td></tr>
</table></div>
    </div>
    <div class="step-panel" data-on="pts l1" data-focus="l1">
      <div class="step-kicker">Шаг 2 · одна прямая</div>
      <h4>Классы можно разделить прямой</h4>
      <p>Справа внизу сдавшие: много часов, мало пропусков. Слева и сверху несдавшие. Между ними можно провести прямую так, чтобы все зелёные точки оказались с одной стороны, а все красные с другой.</p><p>Такие данные называют <b>линейно разделимыми</b>. Модель, которая отвечает «по какую сторону прямой лежит студент», ошибётся на них ноль раз.</p>
    </div>
    <div class="step-panel" data-on="pts l1 l2 l3" data-focus="l1 l2 l3">
      <div class="step-kicker">Шаг 3 · много прямых</div>
      <h4>Подходящих прямых бесконечно много</h4>
      <p>Прямые 1, 2 и 3 разделяют классы одинаково хорошо: ошибок ноль у каждой. Чуть повернув или сдвинув любую из них, получим ещё одну такую же.</p><p>Потеря «число ошибок» между ними не выбирает. Нужно другое правило: какая из разделяющих прямых лучше для новых студентов, которых в данных нет.</p>
    </div>
    <div class="step-panel" data-on="pts l1 l2 l3 gaps" data-focus="gaps">
      <div class="step-kicker">Шаг 4 · зазор</div>
      <h4>Насколько близко прямая подходит к студентам</h4>
      <p>У каждой прямой найдём ближайшего студента и расстояние до него. Отрезки на графике перпендикулярны прямым.</p><p>Прямая 1 проходит в 0,064 от студента 7, прямая 2 в 0,137 от студента 6, прямая 3 в 0,224 сразу от трёх студентов. Чем больше зазор, тем сильнее должен отличаться новый студент от старых, чтобы попасть не на ту сторону.</p><div class="dt-table"><table class="shape-table">
  <tr><th>прямая</th><th>ближайший студент</th><th>расстояние</th></tr>
  <tr><td>1</td><td>7</td><td>0,064</td></tr>
  <tr><td>2</td><td>6</td><td>0,137</td></tr>
  <tr><td>3</td><td>5, 6 и 7</td><td>0,224</td></tr>
</table></div>
    </div>
    <div class="step-panel" data-on="pts l3 band" data-focus="band">
      <div class="step-kicker">Шаг 5 · полоса</div>
      <h4>Метод опорных векторов выбирает самую широкую полосу</h4>
      <p>Раздвинем вокруг прямой 3 полосу в обе стороны, пока края не упрутся в точки. Внутри полосы студентов нет. Ширина полосы 0,447: это вдвое больше зазора 0,224 из прошлого шага.</p><p>Среди всех прямых, разделяющих эти данные, у прямой 3 полоса самая широкая. Это и есть ответ метода опорных векторов (SVM, support vector machine). Как её найти, разберём в части 2.</p>
    </div>
    <div class="step-panel" data-on="pts l3 band sv" data-focus="sv">
      <div class="step-kicker">Шаг 6 · опорные векторы</div>
      <h4>Прямую держат три студента</h4>
      <p>На краях полосы лежат студенты 5, 6 и 7. Их называют <b>опорными векторами</b>: «вектор», потому что студент это строка чисел, «опорный», потому что полоса упирается в них.</p><p>Остальные девять студентов на ответ не влияют: их можно сдвинуть, не заходя в полосу, или убрать. Уберите студента 1, и решение не изменится ни в одном знаке: это проверено расчётом.</p>
    </div>
    <div class="step-panel" data-on="pts l3 band out" data-focus="out">
      <div class="step-kicker">Шаг 7 · реальные данные</div>
      <h4>Обычно классы перекрываются</h4>
      <p>Добавим студента 13: 20 часов подготовки, 6 пропусков, экзамен сдал. Он стоит среди несдавших, и никакая прямая больше не отделит зелёные точки от красных без ошибки.</p><p>В настоящих данных так почти всегда. Поэтому полосе разрешают пропускать студентов внутрь и даже на чужую сторону, но каждое нарушение штрафуют. Этот штраф и будет функцией потерь.</p>
    </div>
    <div class="step-panel" data-on="pts l3 halves mm1 mm2" data-focus="halves">
      <div class="step-kicker">Шаг 8 · как принято обозначать</div>
      <h4>Метки $+1$ и $-1$ вместо 1 и 0</h4>
      <p>В логистической регрессии метки были 1 и 0. Здесь удобнее <span class="math-inline" data-tex="y = +1"></span> у сдавших и <span class="math-inline" data-tex="y = -1"></span> у несдавших: тогда «верная сторона» записывается одним условием на знак произведения, это появится в части 2.</p><p>Модель та же линейная: <span class="math-inline" data-tex="z = w_1x_1 + w_2x_2 + b"></span>. Знак <span class="math-inline" data-tex="z"></span> даёт ответ: <span class="math-inline" data-tex="\hat y = \operatorname{sign}(w_1x_1 + w_2x_2 + b)"></span>. Зелёная половина плоскости это <span class="math-inline" data-tex="z > 0"></span>, красная <span class="math-inline" data-tex="z &lt; 0"></span>. Обучаются три числа <span class="math-inline" data-tex="w_1"></span>, <span class="math-inline" data-tex="w_2"></span> и <span class="math-inline" data-tex="b"></span>.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> из всех прямых, разделяющих классы, метод опорных векторов берёт ту, у которой
  до ближайших студентов дальше всего. Эту прямую определяют только ближайшие студенты, опорные векторы.
  Когда классы перекрываются, полоса пропускает часть студентов внутрь, и за каждого такого студента начисляется штраф.
</div>

---


## Часть 2. Отступ, полоса и hinge loss

<p>
  В части 1 «самая широкая полоса» была картинкой. Чтобы её искать, нужны формулы: расстояние от студента до прямой,
  ширина полосы через веса и потеря, которая штрафует студентов внутри полосы. Выведем их по очереди.
</p>

<p>Посмотрим пошагово, как веса задают прямую, полосу и её ширину.</p>


<div class="stage" id="stageGEO" tabindex="0">
  <div class="stage-figure">
<svg id="svmGEO" viewBox="0 0 960 384" role="img" aria-label="Прямая z = 0, вектор весов, расстояние до прямой, края полосы z = ±1 и её ширина"><style>#svmGEO { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmGEO-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmGEO-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmGEO-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmGEO-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmGEO-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<foreignObject x="80" y="52" width="800" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>прямая 3 из части 1: <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span>, <span class="math-inline" data-tex="b = -5"></span></span></div></foreignObject><clipPath id="svmGEO-clip"><rect x="95" y="96" width="825" height="217.5"/></clipPath><rect x="95" y="96" width="825" height="217.5" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="170" y1="96" x2="170" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="170" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="320" y1="96" x2="320" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="320" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><line x1="470" y1="96" x2="470" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="470" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><line x1="620" y1="96" x2="620" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="620" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="770" y1="96" x2="770" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="770" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">5</text><line x1="920" y1="96" x2="920" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="920" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><line x1="95" y1="295.5" x2="920" y2="295.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="299.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="95" y1="220.5" x2="920" y2="220.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="224.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,5</text><line x1="95" y1="145.5" x2="920" y2="145.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="149.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="920" y="347.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">часы подготовки, десятки часов</text><text x="95" y="88" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">пропуски, десятки</text><g data-key="halves"><polygon points="-5271.56,3128.78 5461.56,-2237.78 9486.49,5812.06 -1246.64,11178.63" fill="#EEF6E2" fill-opacity="0.75" stroke="none" clip-path="url(#svmGEO-clip)"/><polygon points="-5271.56,3128.78 5461.56,-2237.78 1436.64,-10287.63 -9296.49,-4921.06" fill="#FCE9E9" fill-opacity="0.75" stroke="none" clip-path="url(#svmGEO-clip)"/></g><g data-key="band"><polygon points="-5286.56,3098.78 5446.56,-2267.78 5476.56,-2207.78 -5256.56,3158.78" fill="#F3E8B8" fill-opacity="0.7" stroke="none" clip-path="url(#svmGEO-clip)"/></g><g data-key="edges"><line x1="-5256.56" y1="3158.78" x2="5476.56" y2="-2207.78" stroke="#8F7406" stroke-width="2" stroke-dasharray="6 4" clip-path="url(#svmGEO-clip)"/><line x1="-5286.56" y1="3098.78" x2="5446.56" y2="-2267.78" stroke="#8F7406" stroke-width="2" stroke-dasharray="6 4" clip-path="url(#svmGEO-clip)"/><foreignObject x="489" y="292" width="56" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#8F7406;font-weight:700" data-tex="z = +1"></div></foreignObject><foreignObject x="339" y="292" width="56" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#8F7406;font-weight:700" data-tex="z = -1"></div></foreignObject></g><g data-key="line"><line x1="-5271.56" y1="3128.78" x2="5461.56" y2="-2237.78" stroke="#111111" stroke-width="2.6" clip-path="url(#svmGEO-clip)"/><foreignObject x="414" y="292" width="48" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:700" data-tex="z = 0"></div></foreignObject></g><g data-key="wvec"><line x1="359" y1="313.5" x2="387.17" y2="369.85" stroke="#3576C0" stroke-width="2.6" marker-end="url(#svmGEO-arb)"/><polyline points="367.05,309.48 371.07,317.52 363.02,321.55" fill="none" stroke="#3576C0" stroke-width="1.5"/><foreignObject x="389.17" y="360.85" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#3576C0;font-weight:400" data-tex="\mathbf{w}"></div></foreignObject></g><g data-key="dist"><line x1="620" y1="250.5" x2="593" y2="196.5" stroke="#C30B0A" stroke-width="2.6"/><foreignObject x="615.5" y="209.5" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#C30B0A;font-weight:400" data-tex="d_9"></div></foreignObject></g><g data-key="width"><line x1="500" y1="205.5" x2="530" y2="265.5" stroke="#2A5E9B" stroke-width="2.4" marker-end="url(#svmGEO-arb)"/><line x1="530" y1="265.5" x2="500" y2="205.5" stroke="#2A5E9B" stroke-width="2.4" marker-end="url(#svmGEO-arb)"/><foreignObject x="522" y="219.5" width="90" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="2/\lVert\mathbf w\rVert"></div></foreignObject></g><g data-key="pts"><circle cx="170" cy="250.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="170" y="254.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="260" cy="160.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="164.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="290" cy="220.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="290" y="224.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="350" cy="115.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="350" y="119.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="380" cy="265.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="380" y="269.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="500" cy="280.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="500" y="284.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="500" cy="205.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="500" y="209.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="590" cy="295.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="590" y="299.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="620" cy="250.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="620" y="254.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="680" cy="235.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="680" y="239.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><circle cx="740" cy="190.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="740" y="194.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">11</text><circle cx="860" cy="115.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="860" y="119.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">12</text></g><g data-key="sv"><circle cx="380" cy="265.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="280.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="mlab" data-only="1"><foreignObject x="378" y="237.5" width="64" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="m=1"></div></foreignObject><foreignObject x="498" y="252.5" width="64" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5F9420;font-weight:400" data-tex="m=1"></div></foreignObject><foreignObject x="498" y="177.5" width="64" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="m=1"></div></foreignObject><foreignObject x="618" y="222.5" width="64" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5F9420;font-weight:400" data-tex="m=1{,}8"></div></foreignObject></g><foreignObject x="40" y="355" width="880" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>чёрная прямая: <span class="math-inline" data-tex="z = 0"></span> · жёлтые пунктиры: края полосы <span class="math-inline" data-tex="z = \pm 1"></span> · синяя стрелка: вектор весов <span class="math-inline" data-tex="\mathbf w"></span></span></div></foreignObject>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pts line halves mm1 mm2" data-focus="line halves">
      <div class="step-kicker">Шаг 1 · прямая как уравнение</div>
      <h4>Модель считает одно число $z$</h4>
      <p>Прямая 3 из части 1 задаётся весами <span class="math-inline" data-tex="w_1 = 2"></span>, <span class="math-inline" data-tex="w_2 = -4"></span> и сдвигом <span class="math-inline" data-tex="b = -5"></span>. Для любого студента модель считает<div class="math-display" data-tex="z = w_1x_1 + w_2x_2 + b"></div>С нашими весами это <span class="math-inline" data-tex="z = 2x_1 - 4x_2 - 5"></span>. Точки, где <span class="math-inline" data-tex="z = 0"></span>, и образуют прямую. По зелёную сторону <span class="math-inline" data-tex="z > 0"></span> (ответ «сдаст»), по красную <span class="math-inline" data-tex="z &lt; 0"></span>.</p><p>Студент 9 с <span class="math-inline" data-tex="x_1 = 4{,}0"></span> и <span class="math-inline" data-tex="x_2 = 0{,}3"></span> получает <span class="math-inline" data-tex="z = 2\cdot 4{,}0 - 4\cdot 0{,}3 - 5 = 1{,}8"></span>: зелёная сторона, ответ «сдаст».</p>
    </div>
    <div class="step-panel" data-on="pts line wvec" data-focus="wvec">
      <div class="step-kicker">Шаг 2 · вектор весов</div>
      <h4>Веса задают направление поперёк прямой</h4>
      <p>Если двигаться вдоль прямой, <span class="math-inline" data-tex="z"></span> не меняется: на ней везде ноль. Быстрее всего <span class="math-inline" data-tex="z"></span> растёт в направлении вектора <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span>, и это направление перпендикулярно прямой. Стрелка смотрит в сторону роста <span class="math-inline" data-tex="z"></span>, то есть к сдавшим.</p><p>Почему перпендикулярно: возьмём две точки прямой <span class="math-inline" data-tex="\mathbf p"></span> и <span class="math-inline" data-tex="\mathbf q"></span>. У обеих <span class="math-inline" data-tex="z = 0"></span>, поэтому <span class="math-inline" data-tex="\mathbf w\cdot\mathbf p + b = \mathbf w\cdot\mathbf q + b"></span>, откуда <span class="math-inline" data-tex="\mathbf w\cdot(\mathbf p - \mathbf q) = 0"></span>. Скалярное произведение равно нулю ровно у перпендикулярных векторов.</p>
    </div>
    <div class="step-panel" data-on="pts line dist" data-focus="dist">
      <div class="step-kicker">Шаг 3 · расстояние</div>
      <h4>Расстояние до прямой: $|z|$, делённое на длину $\mathbf w$</h4>
      <p>Сдвинемся от прямой на расстояние <span class="math-inline" data-tex="d"></span> в направлении <span class="math-inline" data-tex="\mathbf w"></span>. Шагу длины 1 вдоль единичного вектора <span class="math-inline" data-tex="\mathbf w/\lVert\mathbf w\rVert"></span> соответствует прирост <span class="math-inline" data-tex="z"></span> на <span class="math-inline" data-tex="\mathbf w\cdot\mathbf w/\lVert\mathbf w\rVert = \lVert\mathbf w\rVert"></span>. Значит, <span class="math-inline" data-tex="z = d\,\lVert\mathbf w\rVert"></span>, и<div class="math-display" data-tex="d = \frac{|z|}{\lVert\mathbf w\rVert}"></div></p><p>Здесь <span class="math-inline" data-tex="\lVert\mathbf w\rVert = \sqrt{w_1^2 + w_2^2}"></span> — длина вектора весов. У студента 9: <span class="math-inline" data-tex="z = 1{,}8"></span> и <span class="math-inline" data-tex="d_9 = 1{,}8/\sqrt{20} = 1{,}8/4{,}472 = 0{,}4025"></span>.</p>
    </div>
    <div class="step-panel" data-on="pts line mlab mm3" data-focus="mlab">
      <div class="step-kicker">Шаг 4 · отступ</div>
      <h4>Отступ $m = y\,z$: знак говорит, верен ли ответ</h4>
      <p>Умножим <span class="math-inline" data-tex="z"></span> на метку. Если студент на своей стороне, знаки <span class="math-inline" data-tex="y"></span> и <span class="math-inline" data-tex="z"></span> совпадают и <span class="math-inline" data-tex="m = yz > 0"></span>. Если на чужой, <span class="math-inline" data-tex="m &lt; 0"></span>. Одно число заменяет два случая.</p><p>У всех двенадцати студентов отступ не меньше 1, а у студентов 5, 6 и 7 он ровно 1. Например, у студента 7 <span class="math-inline" data-tex="z = 2\cdot 3{,}2 - 4\cdot 0{,}6 - 5 = -1"></span> и <span class="math-inline" data-tex="m = (-1)\cdot(-1) = 1"></span>.</p><div class="dt-table"><table class="shape-table sv-wide-tab">
  <tr><th>№</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>10</th><th>11</th><th>12</th></tr>
  <tr><td><span class="math-inline" data-tex="z"></span></td><td>−4,2</td><td>−5,4</td><td>−3,4</td><td>−5,4</td><td>−1,0</td><td>1,0</td><td>−1,0</td><td>2,6</td><td>1,8</td><td>2,2</td><td>1,8</td><td>1,4</td></tr>
  <tr><td><span class="math-inline" data-tex="y"></span></td><td>−1</td><td>−1</td><td>−1</td><td>−1</td><td>−1</td><td>+1</td><td>−1</td><td>+1</td><td>+1</td><td>+1</td><td>+1</td><td>+1</td></tr>
  <tr><td><span class="math-inline" data-tex="m = yz"></span></td><td>4,2</td><td>5,4</td><td>3,4</td><td>5,4</td><td><b>1,0</b></td><td><b>1,0</b></td><td><b>1,0</b></td><td>2,6</td><td>1,8</td><td>2,2</td><td>1,8</td><td>1,4</td></tr>
</table></div>
    </div>
    <div class="step-panel" data-on="pts line band edges sv" data-focus="edges">
      <div class="step-kicker">Шаг 5 · края полосы</div>
      <h4>Края полосы там, где $z = \pm 1$</h4>
      <p>Если умножить <span class="math-inline" data-tex="w_1"></span>, <span class="math-inline" data-tex="w_2"></span> и <span class="math-inline" data-tex="b"></span> на 10, прямая <span class="math-inline" data-tex="z = 0"></span> останется на месте, а все <span class="math-inline" data-tex="z"></span> вырастут вдесятеро. Одну и ту же прямую задаёт бесконечно много наборов весов.</p><p>Из них выбирают тот, у которого ближайшие к прямой студенты получают ровно <span class="math-inline" data-tex="m = 1"></span>. Тогда края полосы проходят по линиям <span class="math-inline" data-tex="z = +1"></span> и <span class="math-inline" data-tex="z = -1"></span>, и на них лежат опорные векторы 5, 6 и 7.</p>
    </div>
    <div class="step-panel" data-on="pts line band edges width" data-focus="width">
      <div class="step-kicker">Шаг 6 · ширина</div>
      <h4>Ширина полосы равна $2/\lVert\mathbf w\rVert$</h4>
      <p>От края <span class="math-inline" data-tex="z = -1"></span> до края <span class="math-inline" data-tex="z = +1"></span> значение <span class="math-inline" data-tex="z"></span> меняется на 2, а растёт <span class="math-inline" data-tex="z"></span> со скоростью <span class="math-inline" data-tex="\lVert\mathbf w\rVert"></span> на единицу пути (шаг 3). Значит, расстояние, на котором <span class="math-inline" data-tex="z"></span> меняется на 2, равно <span class="math-inline" data-tex="2/\lVert\mathbf w\rVert"></span>.</p><p><div class="math-display" data-tex="\text{ширина} = \frac{2}{\lVert\mathbf w\rVert} = \frac{2}{\sqrt{2^2 + 4^2}} = \frac{2}{4{,}472} = 0{,}4472"></div>Чем короче вектор весов, тем шире полоса.</p>
    </div>
    <div class="step-panel" data-on="pts line band edges sv" data-focus="band">
      <div class="step-kicker">Шаг 7 · задача</div>
      <h4>Широкая полоса = короткий вектор весов</h4>
      <p>Получилась задача оптимизации с ограничениями:<div class="math-display" data-tex="\min_{\mathbf w,\,b}\ \tfrac12\lVert\mathbf w\rVert^2 \quad\text{при}\quad y_n(\mathbf w\cdot\mathbf x_n + b) \ge 1,\ \ n = 1,\dots,N"></div>Квадрат вместо самой длины и множитель ½ ничего не меняют в ответе, но упрощают производную: она равна <span class="math-inline" data-tex="\mathbf w"></span>.</p><p>Решение для двенадцати студентов: <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span>, <span class="math-inline" data-tex="b = -5"></span>. Его дал <code>sklearn.svm.SVC</code>, а в части 14 мы проверим его руками.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout-blue">
<p><b>Справка: длина вектора.</b></p>
<p>Вектор <span class="math-inline" data-tex="\mathbf w = (w_1;\ w_2)"></span> можно нарисовать стрелкой из начала координат в точку <span class="math-inline" data-tex="(w_1;\ w_2)"></span>. Её длина по теореме Пифагора: <span class="math-inline" data-tex="\lVert\mathbf w\rVert = \sqrt{w_1^2 + w_2^2}"></span>. Для <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span> это <span class="math-inline" data-tex="\sqrt{4 + 16} = \sqrt{20} \approx 4{,}472"></span>. Квадрат длины <span class="math-inline" data-tex="\lVert\mathbf w\rVert^2 = w_1^2 + w_2^2"></span> обходится без корня, поэтому в формулах потерь стоит именно он.</p>
</div>
<div class="callout-blue">
<p><b>Справка: скалярное произведение.</b></p>
<p><span class="math-inline" data-tex="\mathbf w\cdot\mathbf x = w_1x_1 + w_2x_2"></span>: перемножить координаты с одинаковыми номерами и сложить. Поэтому <span class="math-inline" data-tex="z = \mathbf w\cdot\mathbf x + b"></span> это та же запись, что <span class="math-inline" data-tex="w_1x_1 + w_2x_2 + b"></span>. Скалярное произведение двух векторов равно нулю, когда они перпендикулярны: например, <span class="math-inline" data-tex="(2;\ -4)\cdot(4;\ 2) = 8 - 8 = 0"></span>.</p>
</div>
### Считаем руками: расстояние, отступ и ширина полосы

<p>Прямая <span class="math-inline" data-tex="z = 2x_1 - 4x_2 - 5"></span>. Посчитаем всё, что было на схеме, для студента 9 <span class="math-inline" data-tex="(4{,}0;\ 0{,}3)"></span> и опорного студента 7 <span class="math-inline" data-tex="(3{,}2;\ 0{,}6)"></span>.</p>
<div class="worked-example">
<div class="worked-label">Студент 9 и студент 7</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">выход</div><div class="math-display worked-trace-math" data-tex="z = w_1x_1 + w_2x_2 + b"></div><div class="worked-trace-note">сначала формула</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">студент 9</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}z_9 &amp;= 2\cdot 4{,}0 + (-4)\cdot 0{,}3 - 5\\ &amp;= 8 - 1{,}2 - 5 = 1{,}8\end{aligned}"></div><div class="worked-trace-note">положительный: зелёная сторона</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">длина w</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\lVert\mathbf w\rVert &amp;= \sqrt{2^2 + (-4)^2}\\ &amp;= \sqrt{4 + 16} = \sqrt{20} = 4{,}472\end{aligned}"></div><div class="worked-trace-note">теорема Пифагора</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">расстояние</div><div class="math-display worked-trace-math" data-tex="d_9 = \frac{|z_9|}{\lVert\mathbf w\rVert} = \frac{1{,}8}{4{,}472} = 0{,}4025"></div><div class="worked-trace-note">в тех же единицах, что признаки: десятки</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">отступ 9</div><div class="math-display worked-trace-math" data-tex="m_9 = y_9\,z_9 = (+1)\cdot 1{,}8 = 1{,}8"></div><div class="worked-trace-note">больше 1: за краем полосы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">студент 7</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}z_7 &amp;= 2\cdot 3{,}2 + (-4)\cdot 0{,}6 - 5\\ &amp;= 6{,}4 - 2{,}4 - 5 = -1\end{aligned}"></div><div class="worked-trace-note">ровно на краю <span class="math-inline" data-tex="z = -1"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">отступ 7</div><div class="math-display worked-trace-math" data-tex="m_7 = y_7\,z_7 = (-1)\cdot(-1) = 1"></div><div class="worked-trace-note">опорный вектор: <span class="math-inline" data-tex="m = 1"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">ширина</div><div class="math-display worked-trace-math" data-tex="\frac{2}{\lVert\mathbf w\rVert} = \frac{2}{4{,}472} = 0{,}4472"></div><div class="worked-trace-note">это удвоенное расстояние от прямой до студента 7: <span class="math-inline" data-tex="2\cdot 1/4{,}472"></span></div></div>
</div>
<p class="worked-reading">Проверка: расстояние от студента 7 до прямой <span class="math-inline" data-tex="|z_7|/\lVert\mathbf w\rVert = 1/4{,}472 = 0{,}2236"></span>, ровно половина ширины. Так и должно быть: опорный вектор лежит на краю полосы.</p>
</div>

### Мягкий зазор: hinge loss

<p>
  Жёсткое условие <span class="math-inline" data-tex="m_n \ge 1"></span> для всех студентов выполнимо, только если классы разделяются прямой. Студент 13 из части 1
  это условие ломает. Поэтому условие заменяют штрафом: студент с <span class="math-inline" data-tex="m \ge 1"></span> ничего не стоит, студент с <span class="math-inline" data-tex="m &lt; 1"></span>
  платит <span class="math-inline" data-tex="1 - m"></span>. Посмотрим, как этот штраф выглядит рядом с другими потерями.
</p>


<div class="stage" id="stageHL" tabindex="0">
  <div class="stage-figure">
<svg id="svmHL" viewBox="0 0 960 486" role="img" aria-label="Функции потерь как функции отступа: 0/1, hinge и log loss"><style>#svmHL { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmHL-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmHL-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmHL-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmHL-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmHL-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">потеря одного студента как функция его отступа m</text><g data-key="ax"><rect x="70" y="92" width="490" height="308" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="92" x2="70" y2="400" stroke="#F0EEE8" stroke-width="1"/><text x="70" y="418" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">−2</text><line x1="168" y1="92" x2="168" y2="400" stroke="#F0EEE8" stroke-width="1"/><text x="168" y="418" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">−1</text><line x1="266" y1="92" x2="266" y2="400" stroke="#F0EEE8" stroke-width="1"/><text x="266" y="418" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="364" y1="92" x2="364" y2="400" stroke="#F0EEE8" stroke-width="1"/><text x="364" y="418" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="462" y1="92" x2="462" y2="400" stroke="#F0EEE8" stroke-width="1"/><text x="462" y="418" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><line x1="560" y1="92" x2="560" y2="400" stroke="#F0EEE8" stroke-width="1"/><text x="560" y="418" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><line x1="70" y1="303.75" x2="560" y2="303.75" stroke="#F0EEE8" stroke-width="1"/><text x="62" y="307.75" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><line x1="70" y1="207.5" x2="560" y2="207.5" stroke="#F0EEE8" stroke-width="1"/><text x="62" y="211.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="70" y1="111.25" x2="560" y2="111.25" stroke="#F0EEE8" stroke-width="1"/><text x="62" y="115.25" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">3</text><text x="62" y="404" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><foreignObject x="495" y="425" width="90" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="m = y\,z"></div></foreignObject><text x="70" y="82" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">потеря одного студента</text></g><g data-key="zones"><rect x="70" y="92" width="196" height="308" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="266" y="92" width="98" height="308" rx="0" fill="#F3E8B8" stroke="none" stroke-width="0"/><rect x="364" y="92" width="196" height="308" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><text x="168" y="110" font-size="12" fill="#9C0908" text-anchor="middle" font-weight="700">чужая сторона</text><text x="315" y="110" font-size="12" fill="#8F7406" text-anchor="middle" font-weight="700">в полосе</text><text x="462" y="110" font-size="12" fill="#5F9420" text-anchor="middle" font-weight="700">за краем полосы</text></g><g data-key="zo"><polyline points="70,303.75 266,303.75" fill="none" stroke="#5E5850" stroke-width="3"/><polyline points="266,400 560,400" fill="none" stroke="#5E5850" stroke-width="3"/><circle cx="266" cy="303.75" r="4" fill="#FFFFFF" stroke="#5E5850" stroke-width="2"/><text x="109.2" y="295.75" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">0/1</text></g><g data-key="lg"><polyline points="70,195.28 72.45,197.4 74.9,199.51 77.35,201.61 79.8,203.71 82.25,205.8 84.7,207.88 87.15,209.96 89.6,212.03 92.05,214.09 94.5,216.14 96.95,218.19 99.4,220.23 101.85,222.26 104.3,224.28 106.75,226.29 109.2,228.3 111.65,230.3 114.1,232.29 116.55,234.27 119,236.24 121.45,238.2 123.9,240.16 126.35,242.1 128.8,244.03 131.25,245.96 133.7,247.88 136.15,249.78 138.6,251.68 141.05,253.56 143.5,255.44 145.95,257.3 148.4,259.16 150.85,261 153.3,262.84 155.75,264.66 158.2,266.47 160.65,268.27 163.1,270.06 165.55,271.83 168,273.6 170.45,275.35 172.9,277.09 175.35,278.82 177.8,280.54 180.25,282.24 182.7,283.94 185.15,285.61 187.6,287.28 190.05,288.94 192.5,290.58 194.95,292.2 197.4,293.82 199.85,295.42 202.3,297.01 204.75,298.58 207.2,300.14 209.65,301.69 212.1,303.22 214.55,304.74 217,306.25 219.45,307.74 221.9,309.21 224.35,310.67 226.8,312.12 229.25,313.56 231.7,314.97 234.15,316.38 236.6,317.77 239.05,319.14 241.5,320.5 243.95,321.85 246.4,323.18 248.85,324.49 251.3,325.8 253.75,327.08 256.2,328.35 258.65,329.61 261.1,330.85 263.55,332.07 266,333.28 268.45,334.48 270.9,335.66 273.35,336.83 275.8,337.98 278.25,339.11 280.7,340.23 283.15,341.34 285.6,342.43 288.05,343.5 290.5,344.57 292.95,345.61 295.4,346.64 297.85,347.66 300.3,348.66 302.75,349.65 305.2,350.62 307.65,351.58 310.1,352.52 312.55,353.45 315,354.37 317.45,355.27 319.9,356.16 322.35,357.03 324.8,357.89 327.25,358.74 329.7,359.57 332.15,360.39 334.6,361.19 337.05,361.99 339.5,362.76 341.95,363.53 344.4,364.28 346.85,365.02 349.3,365.75 351.75,366.46 354.2,367.16 356.65,367.85 359.1,368.53 361.55,369.2 364,369.85 366.45,370.49 368.9,371.12 371.35,371.74 373.8,372.34 376.25,372.94 378.7,373.52 381.15,374.1 383.6,374.66 386.05,375.21 388.5,375.75 390.95,376.28 393.4,376.8 395.85,377.31 398.3,377.81 400.75,378.3 403.2,378.78 405.65,379.26 408.1,379.72 410.55,380.17 413,380.61 415.45,381.05 417.9,381.47 420.35,381.89 422.8,382.3 425.25,382.7 427.7,383.09 430.15,383.47 432.6,383.85 435.05,384.22 437.5,384.58 439.95,384.93 442.4,385.28 444.85,385.61 447.3,385.94 449.75,386.27 452.2,386.58 454.65,386.89 457.1,387.2 459.55,387.49 462,387.78 464.45,388.07 466.9,388.34 469.35,388.62 471.8,388.88 474.25,389.14 476.7,389.39 479.15,389.64 481.6,389.89 484.05,390.12 486.5,390.36 488.95,390.58 491.4,390.8 493.85,391.02 496.3,391.23 498.75,391.44 501.2,391.64 503.65,391.84 506.1,392.03 508.55,392.22 511,392.41 513.45,392.59 515.9,392.76 518.35,392.94 520.8,393.1 523.25,393.27 525.7,393.43 528.15,393.59 530.6,393.74 533.05,393.89 535.5,394.04 537.95,394.18 540.4,394.32 542.85,394.45 545.3,394.59 547.75,394.72 550.2,394.84 552.65,394.97 555.1,395.09 557.55,395.21 560,395.32" fill="none" stroke="#3576C0" stroke-width="2.6" stroke-dasharray="7 4"/><text x="153.3" y="232.84" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">log loss</text></g><g data-key="hinge"><polyline points="70,111.25 72.45,113.66 74.9,116.06 77.35,118.47 79.8,120.88 82.25,123.28 84.7,125.69 87.15,128.09 89.6,130.5 92.05,132.91 94.5,135.31 96.95,137.72 99.4,140.12 101.85,142.53 104.3,144.94 106.75,147.34 109.2,149.75 111.65,152.16 114.1,154.56 116.55,156.97 119,159.38 121.45,161.78 123.9,164.19 126.35,166.59 128.8,169 131.25,171.41 133.7,173.81 136.15,176.22 138.6,178.63 141.05,181.03 143.5,183.44 145.95,185.84 148.4,188.25 150.85,190.66 153.3,193.06 155.75,195.47 158.2,197.88 160.65,200.28 163.1,202.69 165.55,205.09 168,207.5 170.45,209.91 172.9,212.31 175.35,214.72 177.8,217.13 180.25,219.53 182.7,221.94 185.15,224.34 187.6,226.75 190.05,229.16 192.5,231.56 194.95,233.97 197.4,236.38 199.85,238.78 202.3,241.19 204.75,243.59 207.2,246 209.65,248.41 212.1,250.81 214.55,253.22 217,255.62 219.45,258.03 221.9,260.44 224.35,262.84 226.8,265.25 229.25,267.66 231.7,270.06 234.15,272.47 236.6,274.88 239.05,277.28 241.5,279.69 243.95,282.09 246.4,284.5 248.85,286.91 251.3,289.31 253.75,291.72 256.2,294.12 258.65,296.53 261.1,298.94 263.55,301.34 266,303.75 268.45,306.16 270.9,308.56 273.35,310.97 275.8,313.38 278.25,315.78 280.7,318.19 283.15,320.59 285.6,323 288.05,325.41 290.5,327.81 292.95,330.22 295.4,332.62 297.85,335.03 300.3,337.44 302.75,339.84 305.2,342.25 307.65,344.66 310.1,347.06 312.55,349.47 315,351.88 317.45,354.28 319.9,356.69 322.35,359.09 324.8,361.5 327.25,363.91 329.7,366.31 332.15,368.72 334.6,371.12 337.05,373.53 339.5,375.94 341.95,378.34 344.4,380.75 346.85,383.16 349.3,385.56 351.75,387.97 354.2,390.38 356.65,392.78 359.1,395.19 361.55,397.59 364,400 366.45,400 368.9,400 371.35,400 373.8,400 376.25,400 378.7,400 381.15,400 383.6,400 386.05,400 388.5,400 390.95,400 393.4,400 395.85,400 398.3,400 400.75,400 403.2,400 405.65,400 408.1,400 410.55,400 413,400 415.45,400 417.9,400 420.35,400 422.8,400 425.25,400 427.7,400 430.15,400 432.6,400 435.05,400 437.5,400 439.95,400 442.4,400 444.85,400 447.3,400 449.75,400 452.2,400 454.65,400 457.1,400 459.55,400 462,400 464.45,400 466.9,400 469.35,400 471.8,400 474.25,400 476.7,400 479.15,400 481.6,400 484.05,400 486.5,400 488.95,400 491.4,400 493.85,400 496.3,400 498.75,400 501.2,400 503.65,400 506.1,400 508.55,400 511,400 513.45,400 515.9,400 518.35,400 520.8,400 523.25,400 525.7,400 528.15,400 530.6,400 533.05,400 535.5,400 537.95,400 540.4,400 542.85,400 545.3,400 547.75,400 550.2,400 552.65,400 555.1,400 557.55,400 560,400" fill="none" stroke="#C30B0A" stroke-width="3.4"/><text x="94.5" y="123.31" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">hinge</text></g><g data-key="slope" data-only="1"><text x="177.8" y="249.13" font-size="13" fill="#9C0908" text-anchor="middle" font-weight="700">наклон −1</text><text x="462" y="390" font-size="13" fill="#5F9420" text-anchor="middle" font-weight="700">наклон 0</text><circle cx="364" cy="400" r="6" fill="none" stroke="#111111" stroke-width="2"/><text x="374" y="388" font-size="12" fill="#111111" text-anchor="start" font-weight="700">излом</text></g><g data-key="bp" data-only="1"><circle cx="344.4" cy="380.75" r="10" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="344.4" y="384.75" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="373.8" cy="400" r="10" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="373.8" y="404" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="315" cy="351.88" r="10" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="315" y="355.88" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="148.4" cy="188.25" r="10" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="148.4" y="192.25" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g><g data-key="n0" data-only="1"><rect x="590" y="92" width="340" height="308" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="606" y="118" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Потеря «0/1»</text><foreignObject x="606" y="130" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>1 за ошибку, 0 за верный ответ</span></div></foreignObject><foreignObject x="606" y="156" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>именно её мы хотим уменьшить</span></div></foreignObject><foreignObject x="606" y="182" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>но её график состоит из ступенек:</span></div></foreignObject><foreignObject x="606" y="208" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>производная равна нулю везде,</span></div></foreignObject><foreignObject x="606" y="234" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>кроме <span class="math-inline" data-tex="m = 0"></span>, где её нет</span></div></foreignObject><foreignObject x="606" y="260" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>спуску не за что ухватиться</span></div></foreignObject></g><g data-key="n1" data-only="1"><rect x="590" y="92" width="340" height="308" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="606" y="118" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Hinge loss</text><foreignObject x="606" y="130" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>излом в точке <span class="math-inline" data-tex="m = 1"></span></span></div></foreignObject><foreignObject x="606" y="156" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>ноль, пока студент за краем</span></div></foreignObject><foreignObject x="606" y="182" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>полосы на своей стороне</span></div></foreignObject><foreignObject x="606" y="208" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>дальше растёт линейно</span></div></foreignObject><foreignObject x="606" y="234" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>всюду выше ступеньки 0/1:</span></div></foreignObject><foreignObject x="606" y="260" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>кто ошибся, платит не меньше 1</span></div></foreignObject></g><g data-key="n2" data-only="1"><rect x="590" y="92" width="340" height="308" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="606" y="118" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Три зоны</text><foreignObject x="606" y="130" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="m \ge 1"></span>: <span class="math-inline" data-tex="\ell = 0"></span>, студент не влияет</span></div></foreignObject><foreignObject x="606" y="156" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="0 &lt; m &lt; 1"></span>: ответ верный,</span></div></foreignObject><foreignObject x="606" y="182" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>но студент зашёл в полосу</span></div></foreignObject><foreignObject x="606" y="208" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="m &lt; 0"></span>: ответ неверный,</span></div></foreignObject><foreignObject x="606" y="234" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>штраф больше 1</span></div></foreignObject><foreignObject x="606" y="260" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>граница зон — края полосы</span></div></foreignObject></g><g data-key="btab" data-only="1"><rect x="590" y="92" width="340" height="308" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="606" y="118" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Четыре студента из части 7</text><text x="620" y="146" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">№</text><foreignObject x="670" y="131" width="60" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="m"></div></foreignObject><foreignObject x="770" y="131" width="60" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\ell"></div></foreignObject><text x="880" y="146" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">где</text><text x="620" y="176" font-size="14" fill="#9C0908" text-anchor="middle" font-weight="700">1</text><text x="700" y="176" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,8</text><text x="800" y="176" font-size="14" fill="#C30B0A" text-anchor="middle" font-weight="700">0,2</text><text x="880" y="176" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">в полосе</text><text x="620" y="210" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">2</text><text x="700" y="210" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">1,1</text><text x="800" y="210" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="700">0,0</text><text x="880" y="210" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">за краем</text><text x="620" y="244" font-size="14" fill="#9C0908" text-anchor="middle" font-weight="700">3</text><text x="700" y="244" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><text x="800" y="244" font-size="14" fill="#C30B0A" text-anchor="middle" font-weight="700">0,5</text><text x="880" y="244" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">в полосе</text><text x="620" y="278" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">4</text><text x="700" y="278" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−1,2</text><text x="800" y="278" font-size="14" fill="#C30B0A" text-anchor="middle" font-weight="700">2,2</text><text x="880" y="278" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">чужая</text><foreignObject x="606" y="318" width="310" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span>среднее: <span class="math-inline" data-tex="(0{,}2 + 0 + 0{,}5 + 2{,}2)/4 = 0{,}725"></span></span></div></foreignObject><foreignObject x="606" y="346" width="310" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>веса: <span class="math-inline" data-tex="\mathbf w = (0{,}8;\ -1{,}0)"></span>, <span class="math-inline" data-tex="b = -1{,}9"></span></span></div></foreignObject></g><g data-key="n4" data-only="1"><rect x="590" y="92" width="340" height="308" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="606" y="118" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Сравнение с log loss</text><foreignObject x="606" y="130" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\ln(1 + e^{-m})"></span> — та же log loss</span></div></foreignObject><foreignObject x="606" y="156" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>логистической регрессии,</span></div></foreignObject><foreignObject x="606" y="182" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>записанная через отступ</span></div></foreignObject><foreignObject x="606" y="208" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>она нигде не равна нулю:</span></div></foreignObject><foreignObject x="606" y="234" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>тянет даже далёких студентов</span></div></foreignObject><foreignObject x="606" y="260" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>hinge их отпускает</span></div></foreignObject></g><g data-key="n5" data-only="1"><rect x="590" y="92" width="340" height="308" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="606" y="118" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Производная hinge</text><foreignObject x="606" y="130" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\partial\ell/\partial m = -1"></span> при <span class="math-inline" data-tex="m &lt; 1"></span></span></div></foreignObject><foreignObject x="606" y="156" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\partial\ell/\partial m = 0"></span> при <span class="math-inline" data-tex="m > 1"></span></span></div></foreignObject><foreignObject x="606" y="182" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>в точке <span class="math-inline" data-tex="m = 1"></span> излом:</span></div></foreignObject><foreignObject x="606" y="208" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>производной нет, берут 0</span></div></foreignObject><foreignObject x="606" y="234" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>или −1, это субградиент</span></div></foreignObject><foreignObject x="606" y="260" width="308" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>на обучение это не влияет</span></div></foreignObject></g><text x="40" y="474" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">серая ступенька: 0/1 · красная: hinge · синий пунктир: log loss · фон: зоны отступа</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax zo n0 mm4" data-focus="zo n0">
      <div class="step-kicker">Шаг 1 · число ошибок</div>
      <h4>Число ошибок учить нельзя</h4>
      <p>Самая честная потеря одного студента: 1, если модель ошиблась (<span class="math-inline" data-tex="m &lt; 0"></span>), и 0, если нет. Её среднее по студентам равно доле ошибок.</p><p>Но у ступеньки производная равна нулю всюду, кроме одной точки, где её нет вовсе. Градиентный спуск по такой потере не сдвинется: небольшое изменение весов не меняет число ошибок.</p>
    </div>
    <div class="step-panel" data-on="ax zo hinge n1 mm4" data-focus="hinge n1">
      <div class="step-kicker">Шаг 2 · hinge</div>
      <h4>Hinge loss: штраф растёт линейно</h4>
      <p>Метод опорных векторов использует <b>hinge loss</b> (по-русски кусочно-линейную потерю, от английского hinge, «шарнир»):<div class="math-display" data-tex="\ell = \max(0,\ 1 - m)"></div>Пока студент стоит за краем своей полосы (<span class="math-inline" data-tex="m \ge 1"></span>), потеря ноль. Как только заходит внутрь, растёт на единицу за каждую единицу отступа.</p><p>График hinge всюду не ниже ступеньки, поэтому средний hinge не меньше доли ошибок. Уменьшая hinge, мы прижимаем сверху и число ошибок.</p>
    </div>
    <div class="step-panel" data-on="ax hinge zones n2 mm3 mm4" data-focus="zones n2">
      <div class="step-kicker">Шаг 3 · три зоны</div>
      <h4>Студенты делятся на три группы</h4>
      <p>По отступу студент попадает в одну из трёх зон. За краем полосы на своей стороне (<span class="math-inline" data-tex="m \ge 1"></span>) он ничего не стоит. В полосе на своей стороне (<span class="math-inline" data-tex="0 &lt; m &lt; 1"></span>) он платит меньше 1, хотя ответ верный. На чужой стороне (<span class="math-inline" data-tex="m &lt; 0"></span>) платит больше 1.</p><p>Студенты первой зоны дают нулевой вклад и в потерю, и в градиент. Это то же свойство, что в части 1: решение держат только те, кто у полосы или внутри неё.</p>
    </div>
    <div class="step-panel" data-on="ax hinge zones bp btab mm4" data-focus="bp btab">
      <div class="step-kicker">Шаг 4 · числа</div>
      <h4>Четыре студента на графике</h4>
      <p>Те же четыре студента, что в логистической регрессии, при весах <span class="math-inline" data-tex="\mathbf w = (0{,}8;\ -1{,}0)"></span> и <span class="math-inline" data-tex="b = -1{,}9"></span>. У студента 1 отступ 0,8: он в полосе и платит <span class="math-inline" data-tex="1 - 0{,}8 = 0{,}2"></span>. Студент 2 за краем, платит 0. Студент 4 на чужой стороне, платит <span class="math-inline" data-tex="1 - (-1{,}2) = 2{,}2"></span>.</p><p>Среднее <span class="math-inline" data-tex="(0{,}2 + 0 + 0{,}5 + 2{,}2)/4 = 0{,}725"></span>. Подробный расчёт будет в части 7.</p>
    </div>
    <div class="step-panel" data-on="ax hinge lg n4" data-focus="lg n4">
      <div class="step-kicker">Шаг 5 · сравнение</div>
      <h4>Log loss никого не отпускает</h4>
      <p>Log loss из логистической регрессии тоже можно записать через отступ: при метках <span class="math-inline" data-tex="\pm 1"></span> она равна <span class="math-inline" data-tex="\ln(1 + e^{-m})"></span>. Форма похожа на hinge, но кривая нигде не доходит до нуля.</p><p>Поэтому логистическая регрессия учитывает всех студентов, даже уверенно угаданных, а метод опорных векторов только тех, у кого <span class="math-inline" data-tex="m &lt; 1"></span>. Отсюда и разница в ответах: в части 12 сравним обе модели на 150 студентах.</p>
    </div>
    <div class="step-panel" data-on="ax hinge slope n5 mm5" data-focus="slope n5">
      <div class="step-kicker">Шаг 6 · производная</div>
      <h4>Наклон $-1$ или $0$</h4>
      <p>Для обратного прохода понадобится производная hinge по отступу. Слева от <span class="math-inline" data-tex="m = 1"></span> график это прямая <span class="math-inline" data-tex="1 - m"></span> с наклоном <span class="math-inline" data-tex="-1"></span>, справа горизонталь с наклоном 0.</p><p>В самой точке <span class="math-inline" data-tex="m = 1"></span> излом, и обычной производной там нет. Подойдёт любое число между <span class="math-inline" data-tex="-1"></span> и <span class="math-inline" data-tex="0"></span>, такое число называют <b>субградиентом</b>. В коде берут 0: условие <code>m &lt; 1</code> не включает границу.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

### Считаем руками: hinge выброса

<p>Добавим студента 13 <span class="math-inline" data-tex="(2{,}0;\ 0{,}6)"></span>, сдал, и посчитаем, сколько он стоит прямой <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span>, <span class="math-inline" data-tex="b = -5"></span>.</p>
<div class="worked-example">
<div class="worked-label">Студент 13</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="\ell = \max\bigl(0,\ 1 - y(\mathbf w\cdot\mathbf x + b)\bigr)"></div><div class="worked-trace-note">сначала выход, потом отступ, потом штраф</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">выход</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}z_{13} &amp;= 2\cdot 2{,}0 - 4\cdot 0{,}6 - 5\\ &amp;= 4 - 2{,}4 - 5 = -3{,}4\end{aligned}"></div><div class="worked-trace-note">красная сторона</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">отступ</div><div class="math-display worked-trace-math" data-tex="m_{13} = (+1)\cdot(-3{,}4) = -3{,}4"></div><div class="worked-trace-note">отрицательный: ошибка</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">hinge</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\ell_{13} &amp;= \max(0;\ 1 - (-3{,}4))\\ &amp;= \max(0;\ 4{,}4) = 4{,}4\end{aligned}"></div><div class="worked-trace-note">больше 1, как у всех ошибок</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">среднее</div><div class="math-display worked-trace-math" data-tex="\overline{\ell} = \frac{0 + \dots + 0 + 4{,}4}{13} = 0{,}3385"></div><div class="worked-trace-note">остальные 12 студентов стоят за краями: у них 0</div></div>
</div>
<p class="worked-reading">Это число стоит в виджете ниже сразу после загрузки. Студент 13 один делает весь средний hinge.</p>
</div>

### Зачем штраф на длину весов

<p>
  Hinge сам по себе ширину полосы не учитывает. Умножим веса прямой из части 1 на два: <span class="math-inline" data-tex="\mathbf w = (4;\ -8)"></span>, <span class="math-inline" data-tex="b = -10"></span>.
  Прямая <span class="math-inline" data-tex="z = 0"></span> не сдвинется, а отступы всех студентов удвоятся. Средний hinge на двенадцати студентах был нулём и останется нулём,
  а ширина полосы упадёт вдвое, с 0,447 до 0,224. Для hinge эти два решения одинаково хороши.
</p>

<p>
  Чтобы предпочесть широкую полосу, к потере добавляют <span class="math-inline" data-tex="\frac{\lambda}{2}\lVert\mathbf w\rVert^2"></span>. У <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span> при <span class="math-inline" data-tex="\lambda = 0{,}1"></span>
  это <span class="math-inline" data-tex="0{,}05\cdot 20 = 1"></span>, у удвоенных весов <span class="math-inline" data-tex="0{,}05\cdot 80 = 4"></span>. Полная потеря метода опорных векторов:
</p>

<div class="math-display" data-tex="L(\mathbf w, b) = \frac{\lambda}{2}\lVert\mathbf w\rVert^2 + \frac{1}{N}\sum_{n=1}^{N}\max\bigl(0,\ 1 - y_n(\mathbf w\cdot\mathbf x_n + b)\bigr)"></div>

<p>
  Первое слагаемое тянет к широкой полосе, второе к тому, чтобы студенты стояли за её краями на своей стороне. <span class="math-inline" data-tex="\lambda"></span> решает,
  что важнее. Попробуйте сами: в виджете ниже тринадцать студентов вместе с выбросом.
</p>


<div class="sv-live" id="lineLive">
  <div class="sv-live-head"><strong>Интерактив: двигайте прямую и следите за полосой</strong>
    <p>Тринадцать студентов из части 1, вместе с выбросом 13. Красные пунктиры идут от студента до края его полосы: их длина, умноженная на ‖w‖, и есть hinge этого студента.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="lineSvg" viewBox="0 0 640 226" role="img" aria-label="Студенты, прямая, полоса и нарушения"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="lw1"><span>вес часов <span class="math-inline" data-tex="w_1"></span></span> <output id="lw1Out"></output></label><input id="lw1" type="range" min="-1" max="5" value="2" step="0.05"></div>
      <div class="sv-control"><label for="lw2"><span>вес пропусков <span class="math-inline" data-tex="w_2"></span></span> <output id="lw2Out"></output></label><input id="lw2" type="range" min="-9" max="1" value="-4" step="0.05"></div>
      <div class="sv-control"><label for="lb"><span>сдвиг <span class="math-inline" data-tex="b"></span></span> <output id="lbOut"></output></label><input id="lb" type="range" min="-11" max="2" value="-5" step="0.05"></div>
      <div class="sv-metrics">
        <div class="sv-metric"><span>средний hinge</span><strong id="lHinge">—</strong></div>
        <div class="sv-metric"><span>штраф λ/2·‖w‖², λ = 0,1</span><strong id="lReg">—</strong></div>
        <div class="sv-metric"><span>потеря L</span><strong id="lL">—</strong></div>
        <div class="sv-metric"><span>ширина полосы</span><strong id="lWidth">—</strong></div>
        <div class="sv-metric"><span>верных ответов</span><strong id="lAcc">—</strong></div>
        <div class="sv-metric"><span>нарушают полосу</span><strong id="lIn">—</strong></div>
      </div>
      <div class="sv-btns"><button type="button" data-set="2,-4,-5">решение для 12 студентов</button><button type="button" data-set="0.8748,-0.4999,-2.3246">минимум L для 13</button><button type="button" data-set="4,-8,-10">веса ×2</button></div>
      <p class="sv-note">Минимум потери на этих 13 студентах: <span class="math-inline" data-tex="L = 0{,}3816"></span> при <span class="math-inline" data-tex="\mathbf w = (0{,}875;\ −0{,}5)"></span>, <span class="math-inline" data-tex="b = −2{,}325"></span>. Посчитано sklearn с <span class="math-inline" data-tex="C = 1/(\lambda N)"></span>.</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('lineSvg'); if (!svg) return;
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function fmt(v, d) { var s = v.toFixed(d); if (/^-0[.,]?0*$/.test(s)) s = s.slice(1); return s.replace('.', ',').replace('-', '\u2212'); }
  function plane(svg, P, xl, yl) {
    svg.appendChild(el('rect', {x: 0, y: 0, width: P.W, height: P.H, fill: '#FFFFFF'}));
    svg.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    for (var i = Math.ceil(P.xmin); i <= P.xmax; i++) { svg.appendChild(el('line', {x1: P.sx(i), y1: P.t, x2: P.sx(i), y2: P.b, stroke: '#F0EEE8'})); svg.appendChild(el('text', {x: P.sx(i), y: P.b + 16, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle'}, String(i).replace('-', '\u2212'))); }
    for (var j = Math.ceil(P.ymin * 2) / 2; j <= P.ymax; j += P.ystep) { svg.appendChild(el('line', {x1: P.l, y1: P.sy(j), x2: P.r, y2: P.sy(j), stroke: '#F0EEE8'})); svg.appendChild(el('text', {x: P.l - 6, y: P.sy(j) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end'}, fmt(j, P.ystep < 1 ? 1 : 0))); }
    if (xl) svg.appendChild(el('text', {x: P.r, y: P.b + 32, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end'}, xl));
    if (yl) svg.appendChild(el('text', {x: P.l, y: P.t - 8, 'font-size': 12, fill: '#5E5850'}, yl));
  }
  function mkP(W, H, l, r, t, b, xmin, xmax, ymin, ymax, ystep) {
    var P = {W: W, H: H, l: l, r: r, t: t, b: b, xmin: xmin, xmax: xmax, ymin: ymin, ymax: ymax, ystep: ystep};
    P.sx = function (v) { return l + (v - xmin) / (xmax - xmin) * (r - l); };
    P.sy = function (v) { return b - (v - ymin) / (ymax - ymin) * (b - t); };
    return P;
  }
  function seg(P, w, b, c) {
    var pts = [], xs = [P.xmin, P.xmax], ys = [P.ymin, P.ymax];
    if (Math.abs(w[1]) > 1e-9) xs.forEach(function (x) { var y = (c - b - w[0] * x) / w[1]; if (y >= P.ymin - 1e-9 && y <= P.ymax + 1e-9) pts.push([x, y]); });
    if (Math.abs(w[0]) > 1e-9) ys.forEach(function (y) { var x = (c - b - w[1] * y) / w[0]; if (x >= P.xmin - 1e-9 && x <= P.xmax + 1e-9) pts.push([x, y]); });
    return pts.length >= 2 ? [pts[0], pts[pts.length - 1]] : null;
  }
  function band(svg, P, w, b, cid) {
    var big = 60, n = Math.hypot(w[0], w[1]); if (n < 1e-9) return;
    var d = [-w[1] / n, w[0] / n];
    function p0(c) { return [w[0] * (c - b) / (n * n), w[1] * (c - b) / (n * n)]; }
    var a = p0(-1), c = p0(1);
    var q = [[a[0] - big * d[0], a[1] - big * d[1]], [a[0] + big * d[0], a[1] + big * d[1]], [c[0] + big * d[0], c[1] + big * d[1]], [c[0] - big * d[0], c[1] - big * d[1]]];
    svg.appendChild(el('polygon', {points: q.map(function (p) { return P.sx(p[0]) + ',' + P.sy(p[1]); }).join(' '), fill: '#F3E8B8', 'fill-opacity': 0.7, 'clip-path': 'url(#' + cid + ')'}));
    [-1, 1, 0].forEach(function (cc) {
      var s = seg(P, w, b, cc); if (!s) return;
      svg.appendChild(el('line', {x1: P.sx(s[0][0]), y1: P.sy(s[0][1]), x2: P.sx(s[1][0]), y2: P.sy(s[1][1]), stroke: cc === 0 ? '#111111' : '#8F7406', 'stroke-width': cc === 0 ? 2.6 : 1.8, 'stroke-dasharray': cc === 0 ? '' : '6 4'}));
    });
  }
  function clip(svg, P, cid) {
    var d = el('defs'), c = el('clipPath', {id: cid}); c.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t})); d.appendChild(c); svg.appendChild(d);
  }
  function dot(svg, P, p, y, r, label) {
    svg.appendChild(el('circle', {cx: P.sx(p[0]), cy: P.sy(p[1]), r: r, fill: y > 0 ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.3}));
    if (label) svg.appendChild(el('text', {x: P.sx(p[0]), y: P.sy(p[1]) + 4, 'font-size': 10.5, fill: '#FFFFFF', 'text-anchor': 'middle', 'font-weight': 700}, label));
  }
  function ring(svg, P, p, r) { svg.appendChild(el('circle', {cx: P.sx(p[0]), cy: P.sy(p[1]), r: r, fill: 'none', stroke: '#3576C0', 'stroke-width': 2, 'stroke-dasharray': '3 2'})); }
  var X = [[1.0, 0.3], [1.6, 0.9], [1.8, 0.5], [2.2, 1.2], [2.4, 0.2], [3.2, 0.1], [3.2, 0.6], [3.8, 0.0], [4.0, 0.3], [4.4, 0.4], [4.8, 0.7], [5.6, 1.2], [2.0, 0.6]], Y = [-1, -1, -1, -1, -1, 1, -1, 1, 1, 1, 1, 1, 1], lam = 0.1;
  var P = mkP(640, 226, 46, 623.5, 30, 182.25, 0.5, 6.0, -0.12, 1.33, 0.5);
  var S = {w1: document.getElementById('lw1'), w2: document.getElementById('lw2'), b: document.getElementById('lb')};
  function draw() {
    var w = [+S.w1.value, +S.w2.value], b = +S.b.value, n = Math.hypot(w[0], w[1]);
    document.getElementById('lw1Out').textContent = fmt(w[0], 2); document.getElementById('lw2Out').textContent = fmt(w[1], 2); document.getElementById('lbOut').textContent = fmt(b, 2);
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    plane(svg, P, 'часы, десятки', 'пропуски, десятки'); clip(svg, P, 'lineClip');
    band(svg, P, w, b, 'lineClip');
    var h = 0, ok = 0, inside = 0;
    X.forEach(function (p, i) {
      var z = w[0] * p[0] + w[1] * p[1] + b, m = Y[i] * z;
      h += Math.max(0, 1 - m); if (m > 0) ok++; if (m < 1) inside++;
      if (m < 1 && n > 1e-9) {
        var t = (Y[i] - z) / (n * n), q = [p[0] + t * w[0], p[1] + t * w[1]];
        svg.appendChild(el('line', {x1: P.sx(p[0]), y1: P.sy(p[1]), x2: P.sx(q[0]), y2: P.sy(q[1]), stroke: '#C30B0A', 'stroke-width': 2, 'stroke-dasharray': '4 3'}));
      }
    });
    X.forEach(function (p, i) { dot(svg, P, p, Y[i], 9, String(i + 1)); });
    h /= X.length; var reg = lam / 2 * (w[0] * w[0] + w[1] * w[1]);
    document.getElementById('lHinge').textContent = fmt(h, 4); document.getElementById('lReg').textContent = fmt(reg, 4);
    document.getElementById('lL').textContent = fmt(h + reg, 4); document.getElementById('lWidth').textContent = n > 1e-9 ? fmt(2 / n, 3) : '∞';
    document.getElementById('lAcc').textContent = ok + ' из 13'; document.getElementById('lIn').textContent = String(inside);
  }
  [S.w1, S.w2, S.b].forEach(function (s) { s.addEventListener('input', draw); });
  document.querySelectorAll('#lineLive [data-set]').forEach(function (bt) {
    bt.addEventListener('click', function () { var v = bt.dataset.set.split(','); S.w1.value = v[0]; S.w2.value = v[1]; S.b.value = v[2]; draw(); });
  });
  draw();
})();
</script>

<p>
  Кнопка «веса ×2» показывает расчёт выше на тринадцати студентах: прямая на месте, у двенадцати студентов hinge как был нулём, так и остался,
  у студента 13 вырос с 4,4 до 7,8, а штраф на веса вырос вчетверо, с 1 до 4. Кнопка «минимум L для 13» ставит решение, найденное sklearn: прямая повернулась, полоса стала шире,
  и ошибок две вместо одной, но потеря меньше в три с половиной раза.
</p>

### Как принято обозначать параметры

<p>
  Веса <span class="math-inline" data-tex="\mathbf w"></span> и сдвиг <span class="math-inline" data-tex="b"></span> те же, что в регрессиях. Метки <span class="math-inline" data-tex="y \in \{-1, +1\}"></span>. Силу штрафа в этой статье задаёт <span class="math-inline" data-tex="\lambda"></span>, как в нейросетях,
  где такой штраф называют weight decay. В библиотеках SVM вместо <span class="math-inline" data-tex="\lambda"></span> пишут <span class="math-inline" data-tex="C"></span>, и это обратная величина: <span class="math-inline" data-tex="C = 1/(\lambda N)"></span>.
  Связь выведем в части 13.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> расстояние от студента до прямой равно <span class="math-inline" data-tex="|z|/\lVert\mathbf w\rVert"></span>, ширина полосы <span class="math-inline" data-tex="2/\lVert\mathbf w\rVert"></span>.
  Поэтому широкая полоса означает короткий вектор весов, и в потерю входит <span class="math-inline" data-tex="\frac{\lambda}{2}\lVert\mathbf w\rVert^2"></span>. Студентов внутри полосы и на чужой
  стороне штрафует hinge <span class="math-inline" data-tex="\max(0, 1 - m)"></span>, а студенты за краями полосы не дают в потерю ничего.
</div>

---


## Часть 3. Модель как один нейрон

<p>
  Модель та же линейная, что в обеих регрессиях: два признака с весами и сдвиг. У неё три параметра, и обучение
  подбирает их так, чтобы потеря из части 2 была как можно меньше.
</p>

<p>
  Нарисуем её как один нейрон: два входа, у каждого свой вес, всё сходится в сумматор, снизу подмешивается сдвиг.
  Дальше схема расходится. Для ответа берётся знак <span class="math-inline" data-tex="z"></span>, для обучения <span class="math-inline" data-tex="z"></span> умножается на метку и идёт в hinge.
</p>

<div class="callout-blue">
  <strong>Что означает знак веса:</strong> положительный вес двигает студента к стороне «сдаст», отрицательный к стороне «не сдаст».
  У пропусков вес будет отрицательным, модель обнаружит это сама.
</div>

<p>Посмотрим пошагово, что происходит с одним студентом внутри модели.</p>


<div class="stage" id="stageNN" tabindex="0">
  <div class="stage-figure">
<svg id="svmNN" viewBox="0 0 960 442" role="img" aria-label="Модель как один нейрон: два входа, веса, сдвиг, выход z, отступ и hinge loss"><style>#svmNN { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmNN-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmNN-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmNN-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmNN-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmNN-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">один студент проходит модель слева направо</text><g data-key="inp"><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="35" y="155" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>часы</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="35" y="272" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>пропуски</span></div></foreignObject></g><g data-key="wts"><line x1="128.1" y1="131.1" x2="320.1" y2="221" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmNN-arw)"/><line x1="131" y1="235" x2="317" y2="235" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmNN-arw)"/><foreignObject x="191" y="150" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject></g><g data-key="bias"><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="35" y="389" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>сдвиг</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmNN-arw)"/><foreignObject x="212" y="295" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject></g><g data-key="z"><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="285" y="180" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>выход</span></div></foreignObject></g><g data-key="dec"><line x1="376" y1="220" x2="545" y2="135" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmNN-arw)"/><foreignObject x="402" y="145" width="100" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8F7406;font-weight:400" data-tex="\operatorname{sign}(\cdot)"></div></foreignObject><circle cx="570" cy="118" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><text x="612" y="114" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">ответ:</text><text x="612" y="132" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">+1 или −1</text></g><g data-key="yv"><circle cx="570" cy="352" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="540" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="495" y="389" width="150" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>настоящая метка</span></div></foreignObject><line x1="570" y1="321" x2="570" y2="268" stroke="#3576C0" stroke-width="1.8" marker-end="url(#svmNN-arb)"/></g><g data-key="mar"><line x1="381" y1="235" x2="537" y2="235" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmNN-arw)"/><foreignObject x="429" y="208" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\times\, y"></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="m"></div></foreignObject><foreignObject x="505" y="180" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>отступ</span></div></foreignObject></g><g data-key="hl"><line x1="601" y1="235" x2="757" y2="235" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmNN-arw)"/><foreignObject x="625" y="197" width="130" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\max(0,\,1-m)"></div></foreignObject><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><text x="830" y="240" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">потеря</text></g><g data-key="cmp" data-only="1"><rect x="640" y="300" width="290" height="104" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="656" y="324" font-size="13" fill="#111111" text-anchor="start" font-weight="700">отличие от логистической регрессии</text><foreignObject x="656" y="334" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span>нет сигмоиды: <span class="math-inline" data-tex="z"></span> сразу идёт в потерю</span></div></foreignObject><foreignObject x="656" y="360" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span>log loss заменена на hinge</span></div></foreignObject></g><text x="40" y="428" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">синее: данные · жёлтое: обучаемые числа · зелёное: то, что модель посчитала · красное: потеря</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="inp mm0" data-focus="inp">
      <div class="step-kicker">Шаг 1 · вход</div>
      <h4>Студент: два числа</h4>
      <p><b>1) <span class="math-inline" data-tex="x_1,\ x_2"></span>: вход.</b> Часы подготовки в десятках часов и пропущенные занятия в десятках. Больше модель о студенте ничего не знает.</p><p>Эти два числа приходят из данных и при обучении не меняются.</p>
    </div>
    <div class="step-panel" data-on="inp wts mm1" data-focus="wts">
      <div class="step-kicker">Шаг 2 · веса</div>
      <h4>У каждого входа свой множитель</h4>
      <p><b>2) <span class="math-inline" data-tex="w_1,\ w_2"></span>: веса.</b> По одному на признак. Положительный вес тянет <span class="math-inline" data-tex="z"></span> вверх, к ответу «сдаст», отрицательный вниз.</p><p>Это первые два из трёх чисел, которые модель будет подбирать.</p>
    </div>
    <div class="step-panel" data-on="inp wts z mm1 mm2" data-focus="z">
      <div class="step-kicker">Шаг 3 · взвешенная сумма</div>
      <h4>Складываем произведения</h4>
      <p><b>3) <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span>.</b> Та же линейная комбинация, что в линейной и логистической регрессии.<div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2 + b"></div></p><p>Геометрически <span class="math-inline" data-tex="z"></span> показывает, по какую сторону прямой <span class="math-inline" data-tex="z = 0"></span> стоит студент и насколько далеко: расстояние равно <span class="math-inline" data-tex="|z|/\lVert\mathbf w\rVert"></span>.</p>
    </div>
    <div class="step-panel" data-on="inp wts z bias mm1 mm2" data-focus="bias">
      <div class="step-kicker">Шаг 4 · сдвиг</div>
      <h4>Одно число, не привязанное ни к какому признаку</h4>
      <p><b>… + <span class="math-inline" data-tex="b"></span>.</b> Сдвиг двигает прямую параллельно самой себе, не поворачивая её.</p><p>Без него прямая <span class="math-inline" data-tex="z = 0"></span> обязана проходить через начало координат, то есть через студента с нулём часов и нулём пропусков.</p>
    </div>
    <div class="step-panel" data-on="z dec mm2" data-focus="dec">
      <div class="step-kicker">Шаг 5 · ответ</div>
      <h4>Знак $z$ и есть ответ</h4>
      <p><b>4) <span class="math-inline" data-tex="\hat y = \operatorname{sign}(z)"></span>.</b> Если <span class="math-inline" data-tex="z > 0"></span>, модель говорит «сдаст» (<span class="math-inline" data-tex="+1"></span>), если <span class="math-inline" data-tex="z &lt; 0"></span>, «не сдаст» (<span class="math-inline" data-tex="-1"></span>).</p><p>Вероятности здесь нет: метод опорных векторов отвечает только классом. Величина <span class="math-inline" data-tex="z"></span> говорит, насколько студент далеко от границы, но в вероятность она не переводится.</p>
    </div>
    <div class="step-panel" data-on="z yv mar mm3" data-focus="mar yv">
      <div class="step-kicker">Шаг 6 · отступ</div>
      <h4>Умножаем выход на метку</h4>
      <p><b>5) <span class="math-inline" data-tex="m = y\,z"></span>.</b> При обучении настоящая метка известна. Произведение положительно, если ответ верный, и отрицательно, если нет.<div class="math-display" data-tex="m = y\,z"></div></p><p>Чем больше <span class="math-inline" data-tex="m"></span>, тем дальше студент от прямой на своей стороне.</p>
    </div>
    <div class="step-panel" data-on="mar hl mm4" data-focus="hl">
      <div class="step-kicker">Шаг 7 · потеря</div>
      <h4>Штраф за отступ меньше единицы</h4>
      <p><b>6) <span class="math-inline" data-tex="\ell = \max(0,\ 1 - m)"></span>.</b> Hinge loss из части 2. Студент за краем полосы платит 0, в полосе меньше 1, на чужой стороне больше 1.<div class="math-display" data-tex="\ell = \max(0,\ 1 - m)"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias mar hl cmp" data-focus="cmp">
      <div class="step-kicker">Шаг 8 · сравнение</div>
      <h4>Чем это отличается от логистической регрессии</h4>
      <p>Слева от <span class="math-inline" data-tex="z"></span> схема та же, что в логистической регрессии. Справа нет сигмоиды: выход сразу умножается на метку и идёт в hinge.</p><p>Обучаются те же три числа <span class="math-inline" data-tex="w_1"></span>, <span class="math-inline" data-tex="w_2"></span> и <span class="math-inline" data-tex="b"></span>. К потере добавится ещё штраф на длину весов, он работает для всего батча сразу, поэтому появится в части 6.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> до выхода <span class="math-inline" data-tex="z"></span> метод опорных векторов устроен как логистическая регрессия. После него нет сигмоиды:
  ответ даёт знак <span class="math-inline" data-tex="z"></span>, а потеря считается по отступу <span class="math-inline" data-tex="m = yz"></span> через hinge. Обучаются те же три числа.
</div>

---


## Часть 4. Переходим к матричной записи

<p>
  Запись <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span> удобна для двух признаков. Для сотни признаков и тысячи студентов нужна запись,
  которая не растёт. Её даёт умножение матриц, и вся дальнейшая статья написана в ней.
</p>

<div class="callout-blue">
  <strong>Правило форм:</strong> произведение матриц <span class="math-inline" data-tex="[a\times b]\cdot[b\times c]"></span> определено, когда внутренние размеры совпадают, и даёт <span class="math-inline" data-tex="[a\times c]"></span>.
  Поэлементное произведение <span class="math-inline" data-tex="\odot"></span> требует одинаковых форм и форму не меняет.
</div>

<p>Посмотрим пошагово, как сумма произведений становится умножением матриц.</p>


<div class="stage" id="stageMX" tabindex="0">
  <div class="stage-figure">
<svg id="svmMX" viewBox="0 0 960 400" role="img" aria-label="Матричная запись: строка признаков, столбец весов, батч и отступы"><style>#svmMX { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmMX-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmMX-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmMX-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmMX-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmMX-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">та же сумма, записанная так, чтобы не удлиняться с ростом числа признаков</text><g data-key="nrn"><circle cx="60" cy="120" r="20" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="40" y="100" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="60" cy="190" r="20" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="40" y="170" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="60" cy="260" r="20" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="40" y="240" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><line x1="80" y1="126" x2="160" y2="182" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmMX-arw)"/><line x1="81" y1="190" x2="158" y2="190" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmMX-arw)"/><line x1="80" y1="254" x2="160" y2="198" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmMX-arw)"/><circle cx="180" cy="190" r="20" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="160" y="170" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><text x="120" y="300" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">запись по индексам</text></g><g data-key="row"><foreignObject x="249" y="86" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times P = 1\times 2"></div></foreignObject><rect x="250" y="110" width="44" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="250" y="110" width="44" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><rect x="294" y="110" width="44" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="294" y="110" width="44" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><foreignObject x="250" y="144" width="88" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf x"></div></foreignObject><text x="298" y="176" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">признаки в строку</text></g><g data-key="col"><foreignObject x="342" y="110" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><foreignObject x="359" y="72" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1 = 2\times 1"></div></foreignObject><rect x="382" y="96" width="44" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="382" y="96" width="44" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><rect x="382" y="126" width="44" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="382" y="126" width="44" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="364" y="160" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w"></div></foreignObject></g><g data-key="mul"><foreignObject x="426" y="110" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="464" y="110" width="44" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="464" y="110" width="44" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="446" y="144" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="b"></div></foreignObject><foreignObject x="506" y="110" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="523" y="86" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="546" y="110" width="44" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="546" y="110" width="44" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="528" y="144" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="z"></div></foreignObject></g><g data-key="bat"><foreignObject x="249" y="206" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times P = 4\times 2"></div></foreignObject><rect x="250" y="230" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="250" y="230" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><rect x="294" y="230" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="294" y="230" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><rect x="250" y="256" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="250" y="256" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><rect x="294" y="256" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="294" y="256" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><rect x="250" y="282" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="250" y="282" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><rect x="294" y="282" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="294" y="282" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><rect x="250" y="308" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="250" y="308" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><rect x="294" y="308" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="294" y="308" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="250" y="338" width="88" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X"></div></foreignObject><foreignObject x="342" y="267" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><rect x="382" y="256" width="44" height="26" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="382" y="256" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><rect x="382" y="282" width="44" height="26" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="382" y="282" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="364" y="312" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w"></div></foreignObject><foreignObject x="426" y="267" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="464" y="269" width="44" height="26" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="464" y="269" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="446" y="299" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="b"></div></foreignObject><foreignObject x="506" y="267" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="523" y="206" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="546" y="230" width="44" height="26" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="546" y="230" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><rect x="546" y="256" width="44" height="26" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="546" y="256" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><rect x="546" y="282" width="44" height="26" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="546" y="282" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="z_{3}"></div></foreignObject><rect x="546" y="308" width="44" height="26" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="546" y="308" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="z_{4}"></div></foreignObject><foreignObject x="528" y="338" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf z"></div></foreignObject></g><g data-key="mar"><foreignObject x="592" y="267" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\odot"></div></foreignObject><foreignObject x="609" y="206" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="632" y="230" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="632" y="230" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><rect x="632" y="256" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="632" y="256" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><rect x="632" y="282" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="632" y="282" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><rect x="632" y="308" width="44" height="26" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="632" y="308" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject><foreignObject x="614" y="338" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf y"></div></foreignObject><foreignObject x="678" y="267" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="695" y="206" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="718" y="230" width="44" height="26" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="718" y="230" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="m_{1}"></div></foreignObject><rect x="718" y="256" width="44" height="26" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="718" y="256" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="m_{2}"></div></foreignObject><rect x="718" y="282" width="44" height="26" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="718" y="282" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="m_{3}"></div></foreignObject><rect x="718" y="308" width="44" height="26" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="718" y="308" width="44" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.92px;color:#111111;font-weight:400" data-tex="m_{4}"></div></foreignObject><foreignObject x="700" y="338" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf m"></div></foreignObject><text x="845" y="270" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">отступы</text><text x="845" y="290" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">всего батча</text></g><g data-key="code" data-only="1"><rect x="620" y="92" width="300" height="80" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="636" y="116" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">в коде одна строка</text><text x="636" y="148" font-size="16" fill="#111111" text-anchor="start" font-weight="700" font-family="monospace">m = y * (X @ w + b)</text></g><text x="40" y="386" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">синее: данные · тёмно-жёлтое: обучаемые числа · зелёное: результат</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="nrn" data-focus="nrn">
      <div class="step-kicker">Шаг 1 · запись по индексам</div>
      <h4>Она растёт вместе с числом признаков</h4>
      <p>Запись <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span> честная, но при ста признаках в ней будет сто слагаемых. Матричная запись делает то же самое и не удлиняется.</p><div class="math-display" data-tex="z = \sum_{p=1}^{P} x_p w_p + b"></div>
    </div>
    <div class="step-panel" data-on="nrn row mm0" data-focus="row">
      <div class="step-kicker">Шаг 2 · строка</div>
      <h4>Один объект: строка из $P$ чисел</h4>
      <p>Признаки студента кладём в строку: сначала часы, потом пропуски. Её форма <span class="math-inline" data-tex="1\times P"></span>, в примере <span class="math-inline" data-tex="1\times 2"></span>.</p><div class="math-display" data-tex="\mathbf x \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div>
    </div>
    <div class="step-panel" data-on="row col mm1" data-focus="col">
      <div class="step-kicker">Шаг 3 · столбец</div>
      <h4>Веса в столбец, в том же порядке</h4>
      <p>В первой строке столбца стоит вес часов, во второй вес пропусков. Совпадающий порядок превращает сумму произведений в умножение строки на столбец.</p><div class="math-display" data-tex="\mathbf w \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div>
    </div>
    <div class="step-panel" data-on="row col mul mm1 mm2" data-focus="mul">
      <div class="step-kicker">Шаг 4 · строка на столбец</div>
      <h4>Внутренние размеры совпали</h4>
      <p>Строка проходит по столбцу: элементы с одинаковым номером перемножаются, результаты складываются, к сумме прибавляется сдвиг.<div class="math-display" data-tex="z = \mathbf x\mathbf w + b \qquad [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="bat mm2" data-focus="bat">
      <div class="step-kicker">Шаг 5 · батч</div>
      <h4>Студенты складываются друг под друга</h4>
      <p>Если поставить студентов строками в матрицу <span class="math-inline" data-tex="X"></span>, та же операция посчитает <span class="math-inline" data-tex="z"></span> для всех сразу. Столбец весов один на всех.<div class="math-display" data-tex="\mathbf z = X\mathbf w + b \qquad [N\times P]\cdot[P\times 1] \rightarrow [N\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="bat mar mm3" data-focus="mar">
      <div class="step-kicker">Шаг 6 · отступы</div>
      <h4>Отступ считается поклеточно</h4>
      <p>Метки лежат столбцом той же высоты. Отступ каждого студента это произведение двух клеток с одним номером. Такое умножение называют поэлементным и обозначают <span class="math-inline" data-tex="\odot"></span>.<div class="math-display" data-tex="\mathbf m = \mathbf y \odot (X\mathbf w + b) \qquad [N\times 1]\odot[N\times 1] \rightarrow [N\times 1]"></div></p><p>Форма не меняется, клетки разных студентов не смешиваются.</p>
    </div>
    <div class="step-panel" data-on="bat mar code mm3" data-focus="code">
      <div class="step-kicker">Шаг 7 · код</div>
      <h4>Одна строка вместо цикла</h4>
      <p>В NumPy это <code>m = y * (X @ w + b)</code>: <code>@</code> умножает матрицы, <code>*</code> перемножает поклеточно. Ни одного цикла по студентам.</p><p>Дальше все формулы прямого и обратного прохода записаны в этой форме.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> матричная запись считает ту же сумму <span class="math-inline" data-tex="x_1w_1 + x_2w_2 + b"></span>, но для всех студентов сразу и при любом числе признаков.
  Отступы всего батча получаются одной строкой <code>y * (X @ w + b)</code>.
</div>

---


## Часть 5. Прямой проход одного объекта

<p>
  Дальше две части без единого числа: пока в клетках стоят символы, видно устройство операций. Числа подставим в части 7
  по той же схеме и в том же порядке.
</p>

<p>Начнём с одного студента. Посмотрим пошагово, как строка признаков превращается в штраф.</p>


<div class="stage" id="stageF1" tabindex="0">
  <div class="stage-figure">
<svg id="svmF1" viewBox="0 0 960 300" role="img" aria-label="Прямой проход: признаки, веса, выход, отступ, hinge и потеря"><style>#svmF1 { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmF1-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmF1-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmF1-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmF1-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmF1-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">одна строка признаков превращается в одно число потери</text><g data-key="X"><foreignObject x="30" y="110" width="112" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times P"></div></foreignObject><foreignObject x="30" y="128" width="112" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="1\times 2"></div></foreignObject><rect x="30" y="150" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="30" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><rect x="86" y="150" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="86" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><foreignObject x="30" y="184" width="112" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf x"></div></foreignObject></g><g data-key="w"><foreignObject x="135" y="150" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><foreignObject x="153" y="95" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><foreignObject x="153" y="113" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject><rect x="170" y="135" width="56" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="170" y="135" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><rect x="170" y="165" width="56" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="170" y="165" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="158" y="199" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w"></div></foreignObject></g><g data-key="bb"><foreignObject x="220" y="150" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="254" y="150" width="56" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="254" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="242" y="184" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="b"></div></foreignObject></g><g data-key="zc"><foreignObject x="304" y="150" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="321" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="338" y="150" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="338" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="326" y="184" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="z"></div></foreignObject></g><g data-key="y"><foreignObject x="387" y="150" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><foreignObject x="403" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="420" y="150" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="420" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="408" y="184" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="y"></div></foreignObject></g><g data-key="mc"><foreignObject x="470" y="150" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="487" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="504" y="150" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="504" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m"></div></foreignObject><foreignObject x="492" y="184" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="m"></div></foreignObject></g><g data-key="hc"><line x1="566" y1="165" x2="598" y2="165" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmF1-arw)"/><foreignObject x="527" y="174" width="110" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\max(0{,}1-\cdot)"></div></foreignObject><foreignObject x="587" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="604" y="150" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="604" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="592" y="184" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\ell"></div></foreignObject></g><g data-key="shp" data-only="1"><rect x="620" y="226" width="300" height="44" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><foreignObject x="632" y="234" width="280" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span>один студент → одно число <span class="math-inline" data-tex="\ell"></span></span></div></foreignObject></g><text x="40" y="286" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">синее: данные · жёлтое: обучаемые числа · зелёное: то, что модель посчитала · красное: потеря</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">Шаг 1 · один объект</div>
      <h4>Строка из двух чисел</h4>
      <p>Один студент лежит строкой: сначала часы, потом пропуски. Форма <span class="math-inline" data-tex="1\times P"></span>, в примере <span class="math-inline" data-tex="1\times 2"></span>.<div class="math-display" data-tex="\mathbf x \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="X w mm1" data-focus="w">
      <div class="step-kicker">Шаг 2 · веса</div>
      <h4>Столбец той же длины</h4>
      <p>Веса одни и те же для всех студентов и меняются только при обучении. Тёмная заливка на схемах отмечает именно такие числа.<div class="math-display" data-tex="\mathbf w \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb zc mm2" data-focus="bb zc">
      <div class="step-kicker">Шаг 3 · выход</div>
      <h4>Строка на столбец плюс сдвиг</h4>
      <p>Внутренние размеры <span class="math-inline" data-tex="P = 2"></span> сокращаются, остаётся одна клетка. К ней прибавляется сдвиг.<div class="math-display" data-tex="z = \mathbf x\mathbf w + b = x_1w_1 + x_2w_2 + b \qquad [1\times 2]\cdot[2\times 1] \rightarrow [1\times 1]"></div></p><p>В логистической регрессии это число шло в сигмоиду. Здесь оно и есть выход модели.</p>
    </div>
    <div class="step-panel" data-on="zc y mc mm3" data-focus="y mc">
      <div class="step-kicker">Шаг 4 · отступ</div>
      <h4>Выход умножается на метку</h4>
      <p>Метка тоже одно число, <span class="math-inline" data-tex="+1"></span> или <span class="math-inline" data-tex="-1"></span>. Произведение двух клеток даёт отступ.<div class="math-display" data-tex="m = y\,z \qquad [1\times 1]\cdot[1\times 1] \rightarrow [1\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="mc hc mm4" data-focus="hc">
      <div class="step-kicker">Шаг 5 · потеря</div>
      <h4>Отступ превращается в штраф</h4>
      <p>Функция <span class="math-inline" data-tex="\max(0,\ 1 - m)"></span> берёт одно число и возвращает одно число.<div class="math-display" data-tex="\ell = \max(0,\ 1 - m)"></div></p><p>Если студент за краем полосы, здесь получается ноль, и дальше этот студент в обучении не участвует.</p>
    </div>
    <div class="step-panel" data-on="X w zc mc hc shp" data-focus="shp">
      <div class="step-kicker">Шаг 6 · что отсюда следует</div>
      <h4>Форма ответа не зависит от числа признаков</h4>
      <p>Сколько бы столбцов ни было у строки, произведение на столбец весов даёт одну клетку, и дальше всё работает с одним числом. Одна и та же строка кода подойдёт и для двух признаков, и для тысячи.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>Обозначение</th><th>Что это</th><th>Форма</th><th>В примере</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf x"></span></td><td>признаки одного студента</td><td><span class="math-inline" data-tex="1\times P"></span></td><td><span class="math-inline" data-tex="1\times 2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf w"></span></td><td>по одному весу на признак</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>сдвиг</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="z = \mathbf x\mathbf w + b"></span></td><td>выход</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="m = yz"></span></td><td>отступ</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\ell = \max(0, 1 - m)"></span></td><td>hinge</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> строка признаков, умноженная на столбец весов, даёт одно число <span class="math-inline" data-tex="z"></span>, и дальше вся цепочка работает с одним числом:
  отступ, затем hinge. Число признаков влияет только на длину строки и столбца.
</div>

---


## Часть 6. Прямой проход батча

<p>
  Те же операции выполняются для всех студентов сразу. Матрица <span class="math-inline" data-tex="X"></span> складывает студентов друг под друга, веса остаются теми же,
  и на выходе получается столбец штрафов. В конце добавим штраф на веса и свернём всё в одно число.
</p>

<div class="callout-blue">
  <strong>Где формы не совпадают буквально:</strong> сдвиг один, а прибавляем его к столбцу <span class="math-inline" data-tex="N\times 1"></span>. Формально это <span class="math-inline" data-tex="b\mathbf 1_N"></span>, столбец из <span class="math-inline" data-tex="N"></span>
  одинаковых чисел, а в NumPy это делает broadcasting. На обратном проходе размножение превратится в сумму.
</div>

<p>Посмотрим пошагово, как батч превращается в потерю.</p>


<div class="stage" id="stageFB" tabindex="0">
  <div class="stage-figure">
<svg id="svmFB" viewBox="0 0 960 360" role="img" aria-label="Прямой проход: признаки, веса, выход, отступ, hinge и потеря"><style>#svmFB { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmFB-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmFB-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmFB-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmFB-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmFB-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">батч из четырёх студентов: те же операции, ось объектов проходит насквозь</text><g data-key="X"><foreignObject x="30" y="110" width="112" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times P"></div></foreignObject><foreignObject x="30" y="128" width="112" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject><rect x="30" y="150" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="30" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><rect x="86" y="150" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="86" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><rect x="30" y="180" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="30" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><rect x="86" y="180" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="86" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><rect x="30" y="210" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="30" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><rect x="86" y="210" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="86" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><rect x="30" y="240" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="30" y="240" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><rect x="86" y="240" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="86" y="240" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="30" y="274" width="112" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X"></div></foreignObject></g><g data-key="w"><foreignObject x="135" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><foreignObject x="153" y="140" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><foreignObject x="153" y="158" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject><rect x="170" y="180" width="56" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="170" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><rect x="170" y="210" width="56" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="170" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="158" y="244" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w"></div></foreignObject></g><g data-key="bb"><foreignObject x="220" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="254" y="195" width="56" height="30" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><foreignObject x="254" y="195" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="242" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="b"></div></foreignObject></g><g data-key="zc"><foreignObject x="304" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="321" y="110" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><foreignObject x="321" y="128" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject><rect x="338" y="150" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="338" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><rect x="338" y="180" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="338" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><rect x="338" y="210" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="338" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="z_{3}"></div></foreignObject><rect x="338" y="240" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><foreignObject x="338" y="240" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="z_{4}"></div></foreignObject><foreignObject x="326" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf z"></div></foreignObject></g><g data-key="y"><foreignObject x="387" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\odot"></div></foreignObject><foreignObject x="403" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="420" y="150" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="420" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><rect x="420" y="180" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="420" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><rect x="420" y="210" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="420" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><rect x="420" y="240" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="420" y="240" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject><foreignObject x="408" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf y"></div></foreignObject></g><g data-key="mc"><foreignObject x="470" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="487" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="504" y="150" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="504" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{1}"></div></foreignObject><rect x="504" y="180" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="504" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{2}"></div></foreignObject><rect x="504" y="210" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="504" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{3}"></div></foreignObject><rect x="504" y="240" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="504" y="240" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{4}"></div></foreignObject><foreignObject x="492" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf m"></div></foreignObject></g><g data-key="hc"><line x1="566" y1="210" x2="598" y2="210" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmFB-arw)"/><foreignObject x="527" y="219" width="110" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\max(0{,}1-\cdot)"></div></foreignObject><foreignObject x="587" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="604" y="150" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="604" y="150" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\ell_{1}"></div></foreignObject><rect x="604" y="180" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="604" y="180" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\ell_{2}"></div></foreignObject><rect x="604" y="210" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="604" y="210" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\ell_{3}"></div></foreignObject><rect x="604" y="240" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="604" y="240" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\ell_{4}"></div></foreignObject><foreignObject x="592" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\boldsymbol\ell"></div></foreignObject></g><g data-key="Lh"><line x1="666" y1="210" x2="706" y2="210" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmFB-arw)"/><text x="686" y="198" font-size="12" fill="#111111" text-anchor="middle" font-weight="400">среднее</text><foreignObject x="695" y="171" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="712" y="195" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="712" y="195" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\overline{\ell}"></div></foreignObject><foreignObject x="700" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\overline{\ell}"></div></foreignObject></g><g data-key="reg"><foreignObject x="762" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><foreignObject x="779" y="171" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="796" y="195" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="784" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\tfrac{\lambda}{2}\lVert\mathbf w\rVert^2"></div></foreignObject></g><g data-key="L"><foreignObject x="858" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="875" y="171" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="892" y="195" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="892" y="195" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="L"></div></foreignObject><foreignObject x="880" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject></g><text x="40" y="346" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">синее: данные · жёлтое: обучаемые числа · зелёное: то, что модель посчитала · красное: потеря</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">Шаг 1 · батч</div>
      <h4>Студенты складываются друг под друга</h4>
      <p>Строк столько, сколько студентов, столбцов столько, сколько признаков.<div class="math-display" data-tex="X \in \mathbb{R}^{N\times P}\quad(4\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="X w mm1" data-focus="w">
      <div class="step-kicker">Шаг 2 · веса</div>
      <h4>Столбец весов один на весь батч</h4>
      <p>Веса не размножаются по строкам. Модель одна для всех студентов, и обучение на батче ищет общую закономерность.</p>
    </div>
    <div class="step-panel" data-on="X w bb zc mm2" data-focus="zc bb">
      <div class="step-kicker">Шаг 3 · выходы</div>
      <h4>Каждая строка даёт свою клетку $\mathbf z$</h4>
      <p>Тот же расчёт, что для одного студента, повторённый четыре раза. Сдвиг одно число, оно прибавляется ко всем строкам.<div class="math-display" data-tex="\mathbf z = X\mathbf w + b \qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]"></div></p><p>В NumPy размножение <span class="math-inline" data-tex="b"></span> по строкам делает broadcasting. На обратном проходе оно обернётся суммой.</p>
    </div>
    <div class="step-panel" data-on="zc y mc mm3" data-focus="y mc">
      <div class="step-kicker">Шаг 4 · отступы</div>
      <h4>Метки и выходы перемножаются поклеточно</h4>
      <p>Столбец меток той же высоты, что столбец выходов. Каждая клетка отступа зависит только от своего студента.<div class="math-display" data-tex="\mathbf m = \mathbf y \odot \mathbf z \qquad [4\times 1]\odot[4\times 1] \rightarrow [4\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="mc hc mm4" data-focus="hc">
      <div class="step-kicker">Шаг 5 · hinge</div>
      <h4>Штраф каждого студента</h4>
      <p>Функция <span class="math-inline" data-tex="\max(0,\ 1 - m)"></span> применяется к каждой клетке отдельно, форма сохраняется.<div class="math-display" data-tex="\boldsymbol\ell = \max(0,\ 1 - \mathbf m) \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="hc Lh mm4" data-focus="Lh">
      <div class="step-kicker">Шаг 6 · среднее</div>
      <h4>Столбец схлопывается в скаляр</h4>
      <p>Усредняем штрафы по батчу. Деление на <span class="math-inline" data-tex="N"></span> делает число сравнимым между батчами разного размера.<div class="math-display" data-tex="\overline{\ell} = \frac{1}{N}\sum_{n=1}^{N}\max(0,\ 1 - m_n) \qquad [4\times 1] \rightarrow [1\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="w Lh reg mm4" data-focus="reg">
      <div class="step-kicker">Шаг 7 · штраф на веса</div>
      <h4>Второе слагаемое зависит только от весов</h4>
      <p>Средний hinge можно уменьшить, просто умножив веса на большое число: все отступы вырастут, и студенты выйдут за края полосы. Но полоса при этом сузится. Чтобы она оставалась широкой, добавляют штраф на длину весов:<div class="math-display" data-tex="\frac{\lambda}{2}\lVert\mathbf w\rVert^2 = \frac{\lambda}{2}(w_1^2 + w_2^2)"></div></p><p>Сдвиг в штраф не входит: он двигает прямую и на ширину полосы не влияет. Множитель <span class="math-inline" data-tex="\lambda"></span> задаёт, что важнее: широкая полоса или мало нарушений.</p>
    </div>
    <div class="step-panel" data-on="Lh reg L mm4" data-focus="L">
      <div class="step-kicker">Шаг 8 · потеря</div>
      <h4>Потеря метода опорных векторов</h4>
      <p>Складываем оба слагаемых:<div class="math-display" data-tex="L = \frac{\lambda}{2}\lVert\mathbf w\rVert^2 + \frac{1}{N}\sum_{n=1}^{N}\max\bigl(0,\ 1 - y_n(\mathbf x_n\mathbf w + b)\bigr)"></div></p><p>Это и есть та величина, которую будем уменьшать спуском. В части 13 покажем, что она эквивалентна классической записи SVM с параметром <span class="math-inline" data-tex="C"></span>.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>Обозначение</th><th>Что это</th><th>Форма</th><th>В примере</th></tr>
  <tr><td><span class="math-inline" data-tex="X"></span></td><td>признаки батча</td><td><span class="math-inline" data-tex="N\times P"></span></td><td><span class="math-inline" data-tex="4\times 2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf w"></span></td><td>веса</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>сдвиг, размножается по строкам</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z,\ \mathbf y,\ \mathbf m"></span></td><td>выходы, метки, отступы</td><td><span class="math-inline" data-tex="N\times 1"></span></td><td><span class="math-inline" data-tex="4\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\boldsymbol\ell"></span></td><td>hinge каждого студента</td><td><span class="math-inline" data-tex="N\times 1"></span></td><td><span class="math-inline" data-tex="4\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="L"></span></td><td>потеря</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> батч добавляет только ось студентов: четыре строки на входе, четыре отступа и четыре штрафа, и лишь среднее сворачивает их в число.
  Штраф на веса считается один раз на весь батч, потому что веса у всех студентов одни.
</div>

---


## Часть 7. Подставляем числа

<p>
  Схема та же, что в части 6. Вместо символов в клетках стоят числа четырёх студентов, и каждый шаг можно пересчитать на калькуляторе.
</p>

```python
def forward(X, w, b, y, lam):
    z = X @ w + b                          # [4,2]·[2] → [4]
    m = y * z                              # отступы, поклеточно
    L = lam / 2 * w @ w + np.maximum(0, 1 - m).mean()
    return z, m, L
```

<p>Посмотрим пошагово, что за числа получаются на прямом проходе.</p>


<div class="stage" id="stageFX" tabindex="0">
  <div class="stage-figure">
<svg id="svmFX" viewBox="0 0 960 360" role="img" aria-label="Прямой проход: признаки, веса, выход, отступ, hinge и потеря"><style>#svmFX { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmFX-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmFX-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmFX-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmFX-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmFX-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">та же схема, что в части 6: каждое число можно пересчитать на калькуляторе</text><g data-key="X"><foreignObject x="30" y="110" width="112" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times P"></div></foreignObject><foreignObject x="30" y="128" width="112" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject><rect x="30" y="150" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="58" y="170" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2,0</text><rect x="86" y="150" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="114" y="170" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="30" y="180" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="58" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4,0</text><rect x="86" y="180" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="114" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,2</text><rect x="30" y="210" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="58" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3,0</text><rect x="86" y="210" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="114" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,0</text><rect x="30" y="240" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="58" y="260" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2,0</text><rect x="86" y="240" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="114" y="260" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,9</text><foreignObject x="30" y="274" width="112" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X"></div></foreignObject></g><g data-key="w"><foreignObject x="135" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><foreignObject x="153" y="140" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><foreignObject x="153" y="158" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject><rect x="170" y="180" width="56" height="30" rx="0" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="198" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,8</text><rect x="170" y="210" width="56" height="30" rx="0" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="198" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">−1,0</text><foreignObject x="158" y="244" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w"></div></foreignObject></g><g data-key="bb"><foreignObject x="220" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="254" y="195" width="56" height="30" rx="0" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="282" y="215" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">−1,9</text><foreignObject x="242" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="b"></div></foreignObject></g><g data-key="zc"><foreignObject x="304" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="321" y="110" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><foreignObject x="321" y="128" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject><rect x="338" y="150" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="366" y="170" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−0,8</text><rect x="338" y="180" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="366" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,1</text><rect x="338" y="210" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="366" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−0,5</text><rect x="338" y="240" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="366" y="260" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1,2</text><foreignObject x="326" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf z"></div></foreignObject></g><g data-key="y"><foreignObject x="387" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\odot"></div></foreignObject><foreignObject x="403" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="420" y="150" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="448" y="170" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1</text><rect x="420" y="180" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="448" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">+1</text><rect x="420" y="210" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="448" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1</text><rect x="420" y="240" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="448" y="260" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">+1</text><foreignObject x="408" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf y"></div></foreignObject></g><g data-key="mc"><foreignObject x="470" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="487" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="504" y="150" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="532" y="170" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,8</text><rect x="504" y="180" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="532" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,1</text><rect x="504" y="210" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="532" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="504" y="240" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="532" y="260" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1,2</text><foreignObject x="492" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf m"></div></foreignObject></g><g data-key="hc"><line x1="566" y1="210" x2="598" y2="210" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmFX-arw)"/><foreignObject x="527" y="219" width="110" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\max(0{,}1-\cdot)"></div></foreignObject><foreignObject x="587" y="126" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="604" y="150" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="632" y="170" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,2</text><rect x="604" y="180" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="632" y="200" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,0</text><rect x="604" y="210" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="632" y="230" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="604" y="240" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="632" y="260" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2,2</text><foreignObject x="592" y="274" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\boldsymbol\ell"></div></foreignObject></g><g data-key="Lh"><line x1="666" y1="210" x2="706" y2="210" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmFX-arw)"/><text x="686" y="198" font-size="12" fill="#111111" text-anchor="middle" font-weight="400">среднее</text><foreignObject x="695" y="171" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="712" y="195" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="740" y="215" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,725</text><foreignObject x="700" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\overline{\ell}"></div></foreignObject></g><g data-key="reg"><foreignObject x="762" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><foreignObject x="779" y="171" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="796" y="195" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="824" y="215" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,082</text><foreignObject x="784" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\tfrac{\lambda}{2}\lVert\mathbf w\rVert^2"></div></foreignObject></g><g data-key="L"><foreignObject x="858" y="195" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="875" y="171" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="1\times 1"></div></foreignObject><rect x="892" y="195" width="56" height="30" rx="0" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.2"/><text x="920" y="215" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,807</text><foreignObject x="880" y="229" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject></g><text x="40" y="346" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">синее: данные · жёлтое: обучаемые числа · зелёное: то, что модель посчитала · красное: потеря</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">Шаг 1 · данные</div>
      <h4>Четыре студента и два признака</h4>
      <p><b>Дано.</b> Те же четыре студента, что в логистической регрессии: 20 часов и 5 пропусков, 40 часов и 2 пропуска, 30 часов и 10 пропусков, 20 часов и 9 пропусков. Метки: не сдал, сдал, не сдал, сдал.<div class="math-display" data-tex="X = \begin{bmatrix}2{,}0 &amp; 0{,}5\\4{,}0 &amp; 0{,}2\\3{,}0 &amp; 1{,}0\\2{,}0 &amp; 0{,}9\end{bmatrix},\qquad \mathbf y = \begin{bmatrix}-1\\+1\\-1\\+1\end{bmatrix}"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb mm1" data-focus="w bb">
      <div class="step-kicker">Шаг 2 · параметры</div>
      <h4>Стартовые веса и сдвиг</h4>
      <p><b>Текущие параметры.</b> Разумная догадка: часы тянут к «сдаст», пропуски от него. Сдвиг на 0,1 больше, чем в логистической регрессии, чтобы ни один студент не оказался ровно на краю полосы, где у hinge излом.<div class="math-display" data-tex="\mathbf w = (0{,}8;\ -1{,}0)^\top,\qquad b = -1{,}9,\qquad \lambda = 0{,}1"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb zc mm2" data-focus="zc">
      <div class="step-kicker">Шаг 3 · выходы</div>
      <h4>Строка на столбец плюс сдвиг</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="z_n = x_{n1}w_1 + x_{n2}w_2 + b"></span>. Первый студент:<div class="math-display" data-tex="z_1 = 2{,}0\cdot 0{,}8 + 0{,}5\cdot(-1{,}0) + (-1{,}9) = 1{,}6 - 0{,}5 - 1{,}9 = -0{,}8"></div>Остальные так же: <span class="math-inline" data-tex="z_2 = 3{,}2 - 0{,}2 - 1{,}9 = 1{,}1"></span>, <span class="math-inline" data-tex="z_3 = 2{,}4 - 1{,}0 - 1{,}9 = -0{,}5"></span>, <span class="math-inline" data-tex="z_4 = 1{,}6 - 0{,}9 - 1{,}9 = -1{,}2"></span>.</p>
    </div>
    <div class="step-panel" data-on="zc y mc mm3" data-focus="mc y">
      <div class="step-kicker">Шаг 4 · отступы</div>
      <h4>Знак отступа показывает ошибку</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="m_n = y_n z_n"></span>.<div class="math-display" data-tex="\begin{gathered}m_1 = (-1)(-0{,}8) = 0{,}8,\quad m_2 = (+1)(1{,}1) = 1{,}1,\\ m_3 = (-1)(-0{,}5) = 0{,}5,\quad m_4 = (+1)(-1{,}2) = -1{,}2\end{gathered}"></div></p><p>Студенты 1, 2, 3 на своей стороне, студент 4 на чужой: он сдал, а модель говорит «не сдаст».</p>
    </div>
    <div class="step-panel" data-on="mc hc mm4" data-focus="hc">
      <div class="step-kicker">Шаг 5 · hinge</div>
      <h4>Штраф каждого студента</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="\ell_n = \max(0,\ 1 - m_n)"></span>.<div class="math-display" data-tex="\begin{gathered}\ell_1 = \max(0;\ 0{,}2) = 0{,}2,\quad \ell_2 = \max(0;\ -0{,}1) = 0,\\ \ell_3 = \max(0;\ 0{,}5) = 0{,}5,\quad \ell_4 = \max(0;\ 2{,}2) = 2{,}2\end{gathered}"></div></p><p>Студент 2 стоит за краем полосы (<span class="math-inline" data-tex="m_2 = 1{,}1 > 1"></span>) и ничего не стоит.</p>
    </div>
    <div class="step-panel" data-on="hc Lh mm4" data-focus="Lh">
      <div class="step-kicker">Шаг 6 · среднее</div>
      <h4>Средний hinge</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="\overline{\ell} = \frac{1}{N}\sum_n \ell_n"></span>.<div class="math-display" data-tex="\overline{\ell} = \frac{0{,}2 + 0 + 0{,}5 + 2{,}2}{4} = \frac{2{,}9}{4} = 0{,}725"></div></p><p>Больше трёх четвертей суммы даёт студент 4: ошибка на чужой стороне стоит дороже всего.</p>
    </div>
    <div class="step-panel" data-on="w reg mm4" data-focus="reg w">
      <div class="step-kicker">Шаг 7 · штраф на веса</div>
      <h4>Квадрат длины весов</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="\frac{\lambda}{2}(w_1^2 + w_2^2)"></span>.<div class="math-display" data-tex="\frac{0{,}1}{2}\bigl(0{,}8^2 + (-1{,}0)^2\bigr) = 0{,}05\cdot(0{,}64 + 1{,}00) = 0{,}05\cdot 1{,}64 = 0{,}082"></div></p><p>Сдвиг <span class="math-inline" data-tex="b = -1{,}9"></span> в штраф не входит.</p>
    </div>
    <div class="step-panel" data-on="Lh reg L mm4" data-focus="L">
      <div class="step-kicker">Шаг 8 · потеря</div>
      <h4>Потеря на батче</h4>
      <div class="math-display" data-tex="L = 0{,}082 + 0{,}725 = 0{,}807"></div><p>Это стартовая точка. Дальше обратный проход скажет, в какую сторону двигать <span class="math-inline" data-tex="w_1"></span>, <span class="math-inline" data-tex="w_2"></span> и <span class="math-inline" data-tex="b"></span>, чтобы <span class="math-inline" data-tex="L"></span> уменьшилась.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

### Считаем руками: прямой проход

<p>Все четыре студента одной таблицей. Каждая строка считается по одной и той же цепочке: <span class="math-inline" data-tex="z \to m \to \ell"></span>.</p>
<div class="dt-table"><table class="shape-table">
  <tr><th>студент</th><th><span class="math-inline" data-tex="x_1"></span></th><th><span class="math-inline" data-tex="x_2"></span></th><th><span class="math-inline" data-tex="y"></span></th><th><span class="math-inline" data-tex="z = 0{,}8x_1 - 1{,}0x_2 - 1{,}9"></span></th><th><span class="math-inline" data-tex="m = yz"></span></th><th><span class="math-inline" data-tex="\ell = \max(0, 1 - m)"></span></th></tr>
  <tr><td>1</td><td><span class="math-inline" data-tex="2"></span></td><td><span class="math-inline" data-tex="0{,}5"></span></td><td>−1</td><td><span class="math-inline" data-tex="-0{,}8"></span></td><td><span class="math-inline" data-tex="0{,}8"></span></td><td><span class="math-inline" data-tex="0{,}2"></span></td></tr>
  <tr><td>2</td><td><span class="math-inline" data-tex="4"></span></td><td><span class="math-inline" data-tex="0{,}2"></span></td><td>+1</td><td><span class="math-inline" data-tex="1{,}1"></span></td><td><span class="math-inline" data-tex="1{,}1"></span></td><td><span class="math-inline" data-tex="0"></span></td></tr>
  <tr><td>3</td><td><span class="math-inline" data-tex="3"></span></td><td><span class="math-inline" data-tex="1"></span></td><td>−1</td><td><span class="math-inline" data-tex="-0{,}5"></span></td><td><span class="math-inline" data-tex="0{,}5"></span></td><td><span class="math-inline" data-tex="0{,}5"></span></td></tr>
  <tr><td>4</td><td><span class="math-inline" data-tex="2"></span></td><td><span class="math-inline" data-tex="0{,}9"></span></td><td>+1</td><td><span class="math-inline" data-tex="-1{,}2"></span></td><td><span class="math-inline" data-tex="-1{,}2"></span></td><td><span class="math-inline" data-tex="2{,}2"></span></td></tr>
</table></div>
<div class="worked-example">
<div class="worked-label">Потеря батча</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="L = \frac{\lambda}{2}(w_1^2 + w_2^2) + \frac{1}{N}\sum_{n=1}^{N}\ell_n"></div><div class="worked-trace-note">штраф на веса плюс средний hinge</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">штраф</div><div class="math-display worked-trace-math" data-tex="\frac{0{,}1}{2}\bigl(0{,}8^2 + (-1{,}0)^2\bigr) = 0{,}05\cdot 1{,}64 = 0{,}082"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">hinge</div><div class="math-display worked-trace-math" data-tex="\frac{0{,}2 + 0 + 0{,}5 + 2{,}2}{4} = \frac{2{,}9}{4} = 0{,}725"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">итог</div><div class="math-display worked-trace-math" data-tex="L = 0{,}082 + 0{,}725 = 0{,}807"></div><div class="worked-trace-note"></div></div>
</div>
<p class="worked-reading">Проверка: если бы все четверо стояли за краями полосы, средний hinge был бы 0, и потеря свелась бы к штрафу 0,082.</p>
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> из четырёх студентов в потерю вносят вклад трое. Студент 2 стоит за краем полосы (<span class="math-inline" data-tex="m = 1{,}1"></span>) и стоит 0,
  студент 4 на чужой стороне и даёт 2,2 из 2,9. Потеря батча <span class="math-inline" data-tex="0{,}807"></span>: штраф на веса <span class="math-inline" data-tex="0{,}082"></span> плюс средний hinge <span class="math-inline" data-tex="0{,}725"></span>.
</div>

---


## Часть 8. Обратный проход на графе: цепное правило

<p>
  Прямой проход ответил, что предсказывает модель и сколько это стоит. Обратный отвечает, как изменится потеря, если чуть
  сдвинуть каждый из трёх параметров. Ответ даёт производная, и берётся она по звеньям графа.
</p>

<p>
  В этом графе есть два новых места по сравнению с логистической регрессией. Первое: у hinge излом, и в точке <span class="math-inline" data-tex="m = 1"></span> производной нет.
  Второе: веса входят в потерю двумя путями, через данные и через штраф.
</p>


<div class="callout-blue">
<p><b>Справка: производная и излом.</b></p>
<p>Производная показывает, во сколько раз быстрее функции меняется её аргумент: у прямой <span class="math-inline" data-tex="1 - m"></span> она равна <span class="math-inline" data-tex="-1"></span>, у константы 0. У hinge в точке <span class="math-inline" data-tex="m = 1"></span> слева наклон <span class="math-inline" data-tex="-1"></span>, справа 0, и одного числа «наклон в точке» нет. Любое число между ними называют <b>субградиентом</b>: прямая с таким наклоном касается графика снизу. Для спуска этого достаточно, а попасть ровно в излом при вещественных числах почти невозможно.</p>
</div>
<div class="callout-blue">
<p><b>Справка: индикатор.</b></p>
<p><span class="math-inline" data-tex="\mathbb 1[\text{условие}]"></span> равно 1, если условие верно, и 0, если нет. <span class="math-inline" data-tex="\mathbb 1[0{,}8 &lt; 1] = 1"></span>, <span class="math-inline" data-tex="\mathbb 1[1{,}1 &lt; 1] = 0"></span>. В NumPy это сравнение, приведённое к числам: <code>(m &lt; 1).astype(float)</code>.</p>
</div>

<p>Посмотрим пошагово, как производная идёт от потери до весов.</p>


<div class="stage" id="stageBG" tabindex="0">
  <div class="stage-figure">
<svg id="svmBG" viewBox="0 0 960 540" role="img" aria-label="Граф вычислений метода опорных векторов: прямые стрелки вперёд, красные назад с локальными производными"><style>#svmBG { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmBG-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmBG-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmBG-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmBG-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmBG-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">вперёд считаются числа, назад производные</text><g data-key="fwd"><circle cx="90" cy="120" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="60" y="90" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="25" y="155" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>часы</span></div></foreignObject><circle cx="90" cy="230" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="60" y="200" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="25" y="265" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>пропуски</span></div></foreignObject><circle cx="90" cy="340" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="60" y="310" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="25" y="375" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>сдвиг</span></div></foreignObject><circle cx="300" cy="230" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="270" y="200" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="235" y="175" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>выход</span></div></foreignObject><circle cx="500" cy="100" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="470" y="70" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><text x="536" y="104" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">метка</text><circle cx="500" cy="230" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="470" y="200" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="m"></div></foreignObject><foreignObject x="435" y="175" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>отступ</span></div></foreignObject><circle cx="690" cy="230" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="660" y="200" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="625" y="175" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>hinge</span></div></foreignObject><circle cx="870" cy="230" r="30" fill="#FFF7F7" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="840" y="200" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="L"></div></foreignObject><foreignObject x="805" y="175" width="130" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>потеря</span></div></foreignObject><circle cx="300" cy="395" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="270" y="365" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\mathbf w"></div></foreignObject><text x="300" y="446" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">те же веса, что на стрелках</text><circle cx="690" cy="395" r="30" fill="#FFF7F7" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="660" y="365" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="R"></div></foreignObject><text x="730" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">штраф</text><line x1="118" y1="133" x2="272" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><line x1="121" y1="230" x2="268" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><line x1="118" y1="327" x2="272" y2="243" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><foreignObject x="150" y="149" width="70" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\,w_1"></div></foreignObject><foreignObject x="160" y="205" width="70" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\,w_2"></div></foreignObject><foreignObject x="175" y="291" width="30" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><line x1="331" y1="230" x2="468" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><foreignObject x="370" y="205" width="60" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\times y"></div></foreignObject><line x1="500" y1="131" x2="500" y2="198" stroke="#3576C0" stroke-width="1.8" marker-end="url(#svmBG-arb)"/><line x1="531" y1="230" x2="658" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><foreignObject x="534" y="199" width="120" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\max(0{,}1-m)"></div></foreignObject><line x1="721" y1="230" x2="838" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><text x="780" y="222" font-size="12" fill="#111111" text-anchor="middle" font-weight="400">среднее</text><line x1="331" y1="395" x2="658" y2="395" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><foreignObject x="435" y="367" width="120" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\tfrac{\lambda}{2}\lVert\mathbf w\rVert^2"></div></foreignObject><line x1="715" y1="377" x2="848" y2="252" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBG-arw)"/><text x="800" y="330" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">+</text></g><g data-key="bL"><line x1="838" y1="246" x2="721" y2="246" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="755" y="248" width="50" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\tfrac{1}{N}"></div></foreignObject></g><g data-key="b1"><line x1="658" y1="246" x2="531" y2="246" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="534" y="252" width="120" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="-\mathbb 1[m&lt;1]"></div></foreignObject></g><g data-key="b2"><line x1="468" y1="246" x2="331" y2="246" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="380" y="250" width="40" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#C30B0A;font-weight:400" data-tex="y"></div></foreignObject></g><g data-key="b3"><line x1="276" y1="205" x2="126" y2="126" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><line x1="270" y1="214" x2="124" y2="214" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="156" y="109" width="40" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="130" y="189" width="40" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_2"></div></foreignObject></g><g data-key="bb"><line x1="272" y1="258" x2="122" y2="336" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="155" y="311" width="30" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject></g><g data-key="breg"><line x1="852" y1="266" x2="724" y2="386" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="805" y="334" width="30" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><line x1="658" y1="410" x2="331" y2="410" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#svmBG-arr)"/><foreignObject x="465" y="414" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#C30B0A;font-weight:400" data-tex="\lambda\mathbf w"></div></foreignObject></g><g data-key="q" data-only="1"><rect x="560" y="300" width="110" height="50" rx="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="561" y="302" width="108" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_1} = ?"></div></foreignObject></g><g data-key="f1" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="L = \tfrac{\lambda}{2}\lVert\mathbf w\rVert^2 + \tfrac{1}{N}\textstyle\sum_n \max\bigl(0,\ 1 - y_n(x_{n1}w_1 + x_{n2}w_2 + b)\bigr)"></div></foreignObject></g><g data-key="f2" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\text{хотим: } \tfrac{\partial L}{\partial w_1},\ \tfrac{\partial L}{\partial w_2},\ \tfrac{\partial L}{\partial b}"></div></foreignObject></g><g data-key="f3" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\tfrac{\partial L}{\partial \ell} = \tfrac1N,\quad \tfrac{\partial \ell}{\partial m} = -\mathbb 1[m&lt;1],\quad \tfrac{\partial m}{\partial z} = y,\quad \tfrac{\partial z}{\partial w_p} = x_p,\quad \tfrac{\partial z}{\partial b} = 1,\quad \tfrac{\partial R}{\partial \mathbf w} = \lambda\mathbf w"></div></foreignObject></g><g data-key="f4" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\text{студент 1: } m_1 = 0{,}8 &lt; 1 \ \Rightarrow\ \tfrac{\partial \ell_1}{\partial m_1} = -1;\qquad \text{студент 2: } m_2 = 1{,}1 \ \Rightarrow\ 0"></div></foreignObject></g><g data-key="f5" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\tfrac{\partial \ell}{\partial z} = \tfrac{\partial \ell}{\partial m}\cdot y = -y\,\mathbb 1[m&lt;1];\qquad \text{студент 1: } (-1)\cdot(-1) = +1"></div></foreignObject></g><g data-key="f6" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\tfrac{\partial \ell_1}{\partial w_1} = 1\cdot x_{11} = 2{,}0,\quad \tfrac{\partial \ell_1}{\partial w_2} = 1\cdot x_{12} = 0{,}5,\quad \tfrac{\partial \ell_1}{\partial b} = 1\cdot 1 = 1"></div></foreignObject></g><g data-key="f7" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\tfrac{\partial R}{\partial \mathbf w} = \lambda\mathbf w = 0{,}1\cdot(0{,}8;\ -1{,}0) = (0{,}08;\ -0{,}1)"></div></foreignObject></g><g data-key="f8" data-only="1"><rect x="40" y="452" width="880" height="50" rx="10" fill="#FFF7F7" stroke="#F2C9C9" stroke-width="1.2"/><foreignObject x="50" y="452" width="860" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\text{на батче из части 7: } \nabla_{\mathbf w}L = (0{,}83;\ 0{,}05),\qquad \tfrac{\partial L}{\partial b} = 0{,}25"></div></foreignObject></g><text x="40" y="526" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">серые стрелки: прямой проход · красные стрелки и подписи: обратный, на них локальные производные</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fwd f1 mm4" data-focus="fwd">
      <div class="step-kicker">Шаг 1 · граф</div>
      <h4>Сначала запишем, что от чего зависит</h4>
      <p>Слева признаки и сдвиг, на стрелках от признаков веса. Выход <span class="math-inline" data-tex="z"></span> умножается на метку, отступ идёт в hinge, hinge усредняется. Снизу второй путь: те же веса идут в штраф <span class="math-inline" data-tex="R = \frac{\lambda}{2}\lVert\mathbf w\rVert^2"></span>, и он прибавляется к потере.</p><p>Новое по сравнению с логистической регрессией: к весам ведут <b>два</b> пути, через данные и через штраф.</p>
    </div>
    <div class="step-panel" data-on="fwd q f2 mm5" data-focus="q">
      <div class="step-kicker">Шаг 2 · вопрос</div>
      <h4>Насколько потеря чувствительна к каждому параметру</h4>
      <p>Производная <span class="math-inline" data-tex="\partial L/\partial w_1"></span> отвечает: если чуть увеличить <span class="math-inline" data-tex="w_1"></span>, потеря вырастет или упадёт, и во сколько раз быстрее.</p><p>Брать её сразу от всей формулы не нужно. Граф разбирают по звеньям и перемножают производные звеньев: это правило цепочки.</p>
    </div>
    <div class="step-panel" data-on="fwd bL b1 b2 b3 bb breg f3 mm5" data-focus="bL b1 b2 b3 bb breg">
      <div class="step-kicker">Шаг 3 · локальные производные</div>
      <h4>У каждой стрелки своя производная</h4>
      <p>Локальная производная зависит только от операции на стрелке. Умножение на <span class="math-inline" data-tex="y"></span> даёт <span class="math-inline" data-tex="y"></span>, умножение признака на вес даёт признак, сложение со сдвигом даёт 1, среднее по <span class="math-inline" data-tex="N"></span> студентам даёт <span class="math-inline" data-tex="1/N"></span>, штраф <span class="math-inline" data-tex="\frac{\lambda}{2}(w_1^2 + w_2^2)"></span> даёт <span class="math-inline" data-tex="\lambda w_p"></span>.</p><p>Единственная непривычная: производная hinge по отступу. Из части 2 она равна <span class="math-inline" data-tex="-1"></span> при <span class="math-inline" data-tex="m &lt; 1"></span> и <span class="math-inline" data-tex="0"></span> при <span class="math-inline" data-tex="m > 1"></span>. Обозначение <span class="math-inline" data-tex="\mathbb 1[m&lt;1]"></span> читается «единица, если <span class="math-inline" data-tex="m &lt; 1"></span>, иначе ноль».</p>
    </div>
    <div class="step-panel" data-on="fwd bL b1 f4 mm5" data-focus="b1 bL">
      <div class="step-kicker">Шаг 4 · через hinge</div>
      <h4>Студенты за краем полосы выключаются</h4>
      <p>Обратный проход начинается справа. Среднее умножает сигнал на <span class="math-inline" data-tex="1/N"></span>, затем hinge умножает на <span class="math-inline" data-tex="-1"></span> или на <span class="math-inline" data-tex="0"></span>.</p><p>У студента 1 отступ <span class="math-inline" data-tex="0{,}8 &lt; 1"></span>, сюда приходит <span class="math-inline" data-tex="-1"></span>. У студента 2 отступ <span class="math-inline" data-tex="1{,}1"></span>, приходит 0, и дальше по его пути назад идут одни нули: на градиент он не влияет. Это то же самое, что «полосу держат только опорные векторы», только в производных.</p>
    </div>
    <div class="step-panel" data-on="fwd bL b1 b2 f5 mm5" data-focus="b2">
      <div class="step-kicker">Шаг 5 · через метку</div>
      <h4>Умножение на метку задаёт направление</h4>
      <p>Отступ <span class="math-inline" data-tex="m = yz"></span>, поэтому <span class="math-inline" data-tex="\partial m/\partial z = y"></span>. Сигнал, пришедший в <span class="math-inline" data-tex="z"></span>:<div class="math-display" data-tex="\frac{\partial \ell}{\partial z} = -y\,\mathbb 1[m&lt;1]"></div>У студента 1 метка <span class="math-inline" data-tex="-1"></span>, и в <span class="math-inline" data-tex="z"></span> приходит <span class="math-inline" data-tex="+1"></span>: увеличение <span class="math-inline" data-tex="z"></span> увеличивает потерю, значит, <span class="math-inline" data-tex="z"></span> этого студента надо уменьшать, отодвигая его вглубь красной стороны.</p>
    </div>
    <div class="step-panel" data-on="fwd bL b1 b2 b3 bb f6 mm5" data-focus="b3 bb">
      <div class="step-kicker">Шаг 6 · в веса и сдвиг</div>
      <h4>Домножаем на признак</h4>
      <p>К весу часов сигнал приходит домноженным на часы, к весу пропусков домноженным на пропуски, к сдвигу на 1.<div class="math-display" data-tex="\frac{\partial \ell}{\partial w_p} = -y\,\mathbb 1[m&lt;1]\,x_p,\qquad \frac{\partial \ell}{\partial b} = -y\,\mathbb 1[m&lt;1]"></div></p><p>У студента 1: <span class="math-inline" data-tex="(2{,}0;\ 0{,}5)"></span> и <span class="math-inline" data-tex="1"></span>. С множителем <span class="math-inline" data-tex="1/N = 1/4"></span> его вклад в градиент равен <span class="math-inline" data-tex="(0{,}5;\ 0{,}125)"></span> и <span class="math-inline" data-tex="0{,}25"></span>.</p>
    </div>
    <div class="step-panel" data-on="fwd breg f7 mm5" data-focus="breg">
      <div class="step-kicker">Шаг 7 · через штраф</div>
      <h4>Второй путь к весам</h4>
      <p>Производная <span class="math-inline" data-tex="\frac{\lambda}{2}(w_1^2 + w_2^2)"></span> по <span class="math-inline" data-tex="w_1"></span> равна <span class="math-inline" data-tex="\lambda w_1"></span>: двойка из квадрата сокращается с половиной. Сдвига в штрафе нет, поэтому у <span class="math-inline" data-tex="b"></span> этого пути нет.</p><p>Штраф всегда тянет веса к нулю: его вклад в градиент имеет тот же знак, что сам вес, а шаг спуска идёт против градиента.</p>
    </div>
    <div class="step-panel" data-on="fwd bL b1 b2 b3 bb breg f8 mm5" data-focus="bL b1 b2 b3 bb breg">
      <div class="step-kicker">Шаг 8 · сумма путей</div>
      <h4>Вклады путей складываются</h4>
      <p>Если к параметру ведут несколько путей, производные по путям складываются. Путей через данные <span class="math-inline" data-tex="N"></span> штук, по одному на студента, и ещё один через штраф.<div class="math-display" data-tex="\frac{\partial L}{\partial w_p} = \frac{1}{N}\sum_{n=1}^{N}\bigl(-y_n\,\mathbb 1[m_n&lt;1]\bigr)\,x_{np} + \lambda w_p"></div></p><p>Сравните с логистической регрессией: там вместо <span class="math-inline" data-tex="-y\,\mathbb 1[m&lt;1]"></span> стояла разность <span class="math-inline" data-tex="\hat y - y"></span>, и штрафа не было.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> производная hinge по отступу равна <span class="math-inline" data-tex="-1"></span> или <span class="math-inline" data-tex="0"></span>, поэтому сигнал ошибки студента это <span class="math-inline" data-tex="-y"></span> или ноль.
  Студенты за краем полосы в градиент не входят вовсе. К градиенту весов прибавляется <span class="math-inline" data-tex="\lambda\mathbf w"></span> из штрафа, а у сдвига этого слагаемого нет.
</div>

---


## Часть 9. Обратный проход в матричной форме

<p>
  Формулы из части 8 записаны для одного студента. Вес <span class="math-inline" data-tex="w_p"></span> влияет на всех <span class="math-inline" data-tex="N"></span> студентов сразу, поэтому вклады складываются:
</p>

<div class="math-display" data-tex="\frac{\partial L}{\partial w_p} = \sum_{n=1}^{N}\frac{\partial L}{\partial z_n}\cdot\frac{\partial z_n}{\partial w_p} + \lambda w_p = \sum_{n=1}^{N} g_n\,x_{np} + \lambda w_p,\qquad g_n = -\frac{1}{N}\,y_n\,\mathbb 1[m_n &lt; 1]"></div>

<p>
  Сумма произведений по номеру студента это одна клетка произведения <span class="math-inline" data-tex="X^\top\mathbf g"></span>. Отсюда обе итоговые формулы:
</p>

<div class="math-display" data-tex="\nabla_{\mathbf w}L = X^\top\mathbf g + \lambda\mathbf w \in \mathbb{R}^{P\times 1},\qquad \frac{\partial L}{\partial b} = \sum_{n=1}^{N} g_n"></div>

<div class="callout-blue">
  <strong>Откуда в градиенте сдвига сумма:</strong> на прямом проходе <span class="math-inline" data-tex="b"></span> размножился по всем строкам батча. Каждая копия получила
  свою производную, а число одно, поэтому производные копий складываются. Это общее правило для broadcasting.
</div>

<p>Посмотрим пошагово, как это выглядит на матрицах.</p>


<div class="stage" id="stageBM" tabindex="0">
  <div class="stage-figure">
<svg id="svmBM" viewBox="0 0 960 420" role="img" aria-label="Обратный проход в матрицах: маска, сигнал ошибки, транспонированная X, градиенты"><style>#svmBM { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmBM-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmBM-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmBM-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmBM-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmBM-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">назад: от отступов к градиентам весов и сдвига</text><g data-key="mc"><foreignObject x="23" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="40" y="118" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="40" y="118" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{1}"></div></foreignObject><rect x="40" y="148" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="40" y="148" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{2}"></div></foreignObject><rect x="40" y="178" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="40" y="178" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{3}"></div></foreignObject><rect x="40" y="208" width="56" height="30" rx="0" fill="#A9D47E" stroke="#73B222" stroke-width="1.2"/><foreignObject x="40" y="208" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="m_{4}"></div></foreignObject><foreignObject x="28" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf m"></div></foreignObject></g><g data-key="act"><line x1="102" y1="178" x2="142" y2="178" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBM-arw)"/><foreignObject x="77" y="189" width="90" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\mathbb 1[m&lt;1]"></div></foreignObject><foreignObject x="131" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="148" y="118" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><foreignObject x="148" y="118" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="a_{1}"></div></foreignObject><rect x="148" y="148" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><foreignObject x="148" y="148" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="a_{2}"></div></foreignObject><rect x="148" y="178" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><foreignObject x="148" y="178" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="a_{3}"></div></foreignObject><rect x="148" y="208" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><foreignObject x="148" y="208" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="a_{4}"></div></foreignObject><foreignObject x="136" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf a"></div></foreignObject></g><g data-key="yc"><foreignObject x="199" y="163" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\odot"></div></foreignObject><foreignObject x="219" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="236" y="118" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="236" y="118" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><rect x="236" y="148" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="236" y="148" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><rect x="236" y="178" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="236" y="178" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><rect x="236" y="208" width="56" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="236" y="208" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject><foreignObject x="224" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf y"></div></foreignObject></g><g data-key="g"><line x1="298" y1="178" x2="344" y2="178" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBM-arw)"/><foreignObject x="276" y="190" width="90" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\times(-\tfrac1N)"></div></foreignObject><foreignObject x="333" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="350" y="118" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="350" y="118" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{1}"></div></foreignObject><rect x="350" y="148" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="350" y="148" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{2}"></div></foreignObject><rect x="350" y="178" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="350" y="178" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{3}"></div></foreignObject><rect x="350" y="208" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="350" y="208" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{4}"></div></foreignObject><foreignObject x="338" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf g"></div></foreignObject></g><g data-key="XT"><foreignObject x="470" y="124" width="200" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times N = 2\times 4"></div></foreignObject><rect x="470" y="148" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="470" y="148" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><rect x="520" y="148" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="520" y="148" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><rect x="570" y="148" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="570" y="148" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><rect x="620" y="148" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="620" y="148" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><rect x="470" y="178" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="470" y="178" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><rect x="520" y="178" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="520" y="178" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><rect x="570" y="178" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="570" y="178" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><rect x="620" y="178" width="50" height="30" rx="0" fill="#AFC8E8" stroke="#3576C0" stroke-width="1.2"/><foreignObject x="620" y="178" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="470" y="212" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X^\top"></div></foreignObject></g><g data-key="g2"><foreignObject x="663" y="163" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><rect x="700" y="118" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="700" y="118" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{1}"></div></foreignObject><rect x="700" y="148" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="700" y="148" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{2}"></div></foreignObject><rect x="700" y="178" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="700" y="178" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{3}"></div></foreignObject><rect x="700" y="208" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="700" y="208" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="g_{4}"></div></foreignObject><foreignObject x="688" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf g"></div></foreignObject></g><g data-key="Xtg"><foreignObject x="751" y="163" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="771" y="124" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="788" y="148" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="788" y="148" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="(X^\top\mathbf g)_{1}"></div></foreignObject><rect x="788" y="178" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="788" y="178" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="(X^\top\mathbf g)_{2}"></div></foreignObject><foreignObject x="776" y="212" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X^\top\mathbf g"></div></foreignObject></g><g data-key="lw"><rect x="470" y="300" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="470" y="300" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="(X^\top\mathbf g)_{1}"></div></foreignObject><rect x="470" y="330" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="470" y="330" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="(X^\top\mathbf g)_{2}"></div></foreignObject><foreignObject x="458" y="364" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X^\top\mathbf g"></div></foreignObject><foreignObject x="525" y="315" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="562" y="300" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="562" y="300" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\lambda w_{1}"></div></foreignObject><rect x="562" y="330" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="562" y="330" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\lambda w_{2}"></div></foreignObject><foreignObject x="550" y="364" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\lambda\mathbf w"></div></foreignObject></g><g data-key="dw"><foreignObject x="617" y="315" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="637" y="276" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="654" y="300" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="654" y="300" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{1}}"></div></foreignObject><rect x="654" y="330" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="654" y="330" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{2}}"></div></foreignObject><foreignObject x="642" y="364" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\nabla_{\mathbf w}L"></div></foreignObject></g><g data-key="db"><text x="828" y="296" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">сумма столбца g</text><rect x="800" y="315" width="56" height="30" rx="0" fill="#EBA6A6" stroke="#C30B0A" stroke-width="1.2"/><foreignObject x="800" y="315" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial b}"></div></foreignObject><foreignObject x="788" y="349" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\partial L/\partial b"></div></foreignObject></g><g data-key="chk" data-only="1"><rect x="40" y="294" width="380" height="84" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="56" y="318" font-size="13" fill="#111111" text-anchor="start" font-weight="700">проверка форм</text><foreignObject x="56" y="328" width="350" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\nabla_{\mathbf w}L"></span>: <span class="math-inline" data-tex="2\times 1"></span>, как <span class="math-inline" data-tex="\mathbf w"></span></span></div></foreignObject><foreignObject x="56" y="350" width="350" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\partial L/\partial b"></span>: <span class="math-inline" data-tex="1\times 1"></span>, как <span class="math-inline" data-tex="b"></span></span></div></foreignObject></g><text x="40" y="406" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">зелёное: из прямого прохода · белое: маска · синее: данные · красное: сигналы и градиенты</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mc mm3" data-focus="mc">
      <div class="step-kicker">Шаг 1 · из прямого прохода</div>
      <h4>Всё начинается с отступов</h4>
      <p>Прямой проход уже посчитал столбец отступов. Ни сами штрафы, ни потеря для градиента не нужны: достаточно знать, у кого <span class="math-inline" data-tex="m &lt; 1"></span>.<div class="math-display" data-tex="\mathbf m \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="mc act mm5" data-focus="act">
      <div class="step-kicker">Шаг 2 · маска</div>
      <h4>Кто влияет на градиент</h4>
      <p>Маска <span class="math-inline" data-tex="\mathbf a"></span> ставит 1 тем студентам, у кого <span class="math-inline" data-tex="m &lt; 1"></span>, и 0 остальным. В NumPy это <code>(m &lt; 1)</code>.<div class="math-display" data-tex="a_n = \mathbb 1[m_n &lt; 1]"></div></p><p>Студенты с нулём в маске выпадают из всего, что ниже.</p>
    </div>
    <div class="step-panel" data-on="act yc g mm5" data-focus="g">
      <div class="step-kicker">Шаг 3 · сигнал ошибки</div>
      <h4>Сигнал ошибки: $-y$ там, где маска 1</h4>
      <p>Перемножаем маску с метками поклеточно, меняем знак и делим на <span class="math-inline" data-tex="N"></span> из-за усреднения.<div class="math-display" data-tex="\mathbf g = \frac{\partial L}{\partial \mathbf z} = -\frac{1}{N}\,\mathbf y \odot \mathbf a \in \mathbb{R}^{N\times 1}"></div></p><p>В логистической регрессии на этом месте стояло <span class="math-inline" data-tex="\frac1N(\hat{\mathbf y} - \mathbf y)"></span>.</p>
    </div>
    <div class="step-panel" data-on="XT g mm5" data-focus="XT">
      <div class="step-kicker">Шаг 4 · транспонирование</div>
      <h4>Нужно свернуть ось объектов</h4>
      <p>У сигнала высота <span class="math-inline" data-tex="N"></span>, по числу студентов. У градиента весов должна быть высота <span class="math-inline" data-tex="P"></span>, по числу признаков. Значит, ось студентов надо свернуть суммой, и делает это <span class="math-inline" data-tex="X^\top"></span>: её строка это один признак у всех студентов.<div class="math-display" data-tex="X^\top \in \mathbb{R}^{P\times N}\quad(2\times 4)"></div></p>
    </div>
    <div class="step-panel" data-on="XT g2 Xtg mm5" data-focus="Xtg g2">
      <div class="step-kicker">Шаг 5 · произведение</div>
      <h4>Формы сходятся</h4>
      <p>Каждая клетка результата равна сумме по студентам: признак, умноженный на сигнал этого студента. Ровно сумма путей из части 8.<div class="math-display" data-tex="X^\top\mathbf g \qquad [P\times N]\cdot[N\times 1] \rightarrow [P\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="Xtg lw dw mm5" data-focus="lw dw">
      <div class="step-kicker">Шаг 6 · плюс штраф</div>
      <h4>Второй путь прибавляется клетка в клетку</h4>
      <p>Градиент штрафа <span class="math-inline" data-tex="\lambda\mathbf w"></span> той же формы <span class="math-inline" data-tex="P\times 1"></span>, поэтому просто складываем.<div class="math-display" data-tex="\nabla_{\mathbf w}L = X^\top\mathbf g + \lambda\mathbf w"></div></p>
    </div>
    <div class="step-panel" data-on="g db dw chk mm5" data-focus="db chk">
      <div class="step-kicker">Шаг 7 · сдвиг</div>
      <h4>Сдвиг: сумма сигнала</h4>
      <p>Сдвиг входит во все строки с коэффициентом 1 и не входит в штраф. Размножение по строкам на прямом проходе оборачивается суммой на обратном.<div class="math-display" data-tex="\frac{\partial L}{\partial b} = \sum_{n=1}^{N} g_n"></div></p><p>Проверка форм: градиент всегда той же формы, что параметр.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>Обозначение</th><th>Что это</th><th>Форма</th><th>В примере</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf a = \mathbb 1[\mathbf m &lt; 1]"></span></td><td>маска студентов у полосы и внутри</td><td><span class="math-inline" data-tex="N\times 1"></span></td><td><span class="math-inline" data-tex="4\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf g"></span></td><td>сигнал ошибки</td><td><span class="math-inline" data-tex="N\times 1"></span></td><td><span class="math-inline" data-tex="4\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="X^\top"></span></td><td>признаки на боку</td><td><span class="math-inline" data-tex="P\times N"></span></td><td><span class="math-inline" data-tex="2\times 4"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\nabla_{\mathbf w}L"></span></td><td>градиент весов</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2\times 1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial b"></span></td><td>градиент сдвига</td><td><span class="math-inline" data-tex="1\times 1"></span></td><td><span class="math-inline" data-tex="1\times 1"></span></td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> весь обратный проход сводится к маске <span class="math-inline" data-tex="m &lt; 1"></span>, одному поэлементному умножению на <span class="math-inline" data-tex="-\mathbf y/N"></span>, одному произведению <span class="math-inline" data-tex="X^\top\mathbf g"></span> и
  одной сумме. Градиент имеет ту же форму, что параметр, и это самая дешёвая проверка выкладок.
</div>

---


## Часть 10. Подставляем числа в обратный проход

<p>
  Отступы уже посчитаны в части 7, матрица признаков не менялась. Обратный проход берёт их готовыми.
</p>

```python
def backward(X, y, m, w, lam):
    a  = (m < 1).astype(float)     # маска, [4]
    g  = -y * a / len(y)           # сигнал ошибки, [4]
    dw = X.T @ g + lam * w         # [2,4]·[4] + [2] → [2]
    db = g.sum()                   # одно число
    return dw, db
```

<p>Посмотрим пошагово, что за числа получаются назад.</p>


<div class="stage" id="stageBX" tabindex="0">
  <div class="stage-figure">
<svg id="svmBX" viewBox="0 0 960 420" role="img" aria-label="Обратный проход в матрицах: маска, сигнал ошибки, транспонированная X, градиенты"><style>#svmBX { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmBX-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmBX-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmBX-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmBX-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmBX-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">назад: от отступов к градиентам весов и сдвига</text><g data-key="mc"><foreignObject x="23" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="40" y="118" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="68" y="138" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,8</text><rect x="40" y="148" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="68" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,1</text><rect x="40" y="178" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="68" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="40" y="208" width="56" height="30" rx="0" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="68" y="228" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1,2</text><foreignObject x="28" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf m"></div></foreignObject></g><g data-key="act"><line x1="102" y1="178" x2="142" y2="178" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBX-arw)"/><foreignObject x="77" y="189" width="90" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\mathbb 1[m&lt;1]"></div></foreignObject><foreignObject x="131" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="148" y="118" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><text x="176" y="138" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="148" y="148" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><text x="176" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><rect x="148" y="178" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><text x="176" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="148" y="208" width="56" height="30" rx="0" fill="#FFFFFF" stroke="#111111" stroke-width="1.2"/><text x="176" y="228" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><foreignObject x="136" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf a"></div></foreignObject></g><g data-key="yc"><foreignObject x="199" y="163" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\odot"></div></foreignObject><foreignObject x="219" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="236" y="118" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="264" y="138" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1</text><rect x="236" y="148" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="264" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">+1</text><rect x="236" y="178" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="264" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1</text><rect x="236" y="208" width="56" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="264" y="228" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">+1</text><foreignObject x="224" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf y"></div></foreignObject></g><g data-key="g"><line x1="298" y1="178" x2="344" y2="178" stroke="#5E5850" stroke-width="1.8" marker-end="url(#svmBX-arw)"/><foreignObject x="276" y="190" width="90" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\times(-\tfrac1N)"></div></foreignObject><foreignObject x="333" y="94" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="N\times 1"></div></foreignObject><rect x="350" y="118" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="378" y="138" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,25</text><rect x="350" y="148" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="378" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,00</text><rect x="350" y="178" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="378" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,25</text><rect x="350" y="208" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="378" y="228" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−0,25</text><foreignObject x="338" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf g"></div></foreignObject></g><g data-key="XT"><foreignObject x="470" y="124" width="200" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times N = 2\times 4"></div></foreignObject><rect x="470" y="148" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="495" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2,0</text><rect x="520" y="148" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="545" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4,0</text><rect x="570" y="148" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="595" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3,0</text><rect x="620" y="148" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="645" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2,0</text><rect x="470" y="178" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="495" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,5</text><rect x="520" y="178" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="545" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,2</text><rect x="570" y="178" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="595" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,0</text><rect x="620" y="178" width="50" height="30" rx="0" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="645" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,9</text><foreignObject x="470" y="212" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X^\top"></div></foreignObject></g><g data-key="g2"><foreignObject x="663" y="163" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="\cdot"></div></foreignObject><rect x="700" y="118" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="728" y="138" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,25</text><rect x="700" y="148" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="728" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,00</text><rect x="700" y="178" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="728" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,25</text><rect x="700" y="208" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="728" y="228" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−0,25</text><foreignObject x="688" y="242" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf g"></div></foreignObject></g><g data-key="Xtg"><foreignObject x="751" y="163" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="771" y="124" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="788" y="148" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="816" y="168" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,75</text><rect x="788" y="178" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="816" y="198" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,15</text><foreignObject x="776" y="212" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X^\top\mathbf g"></div></foreignObject></g><g data-key="lw"><rect x="470" y="300" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="498" y="320" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,75</text><rect x="470" y="330" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="498" y="350" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,15</text><foreignObject x="458" y="364" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="X^\top\mathbf g"></div></foreignObject><foreignObject x="525" y="315" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="+"></div></foreignObject><rect x="562" y="300" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="590" y="320" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,08</text><rect x="562" y="330" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="590" y="350" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−0,10</text><foreignObject x="550" y="364" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\lambda\mathbf w"></div></foreignObject></g><g data-key="dw"><foreignObject x="617" y="315" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="637" y="276" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="654" y="300" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="682" y="320" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,83</text><rect x="654" y="330" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="682" y="350" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,05</text><foreignObject x="642" y="364" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\nabla_{\mathbf w}L"></div></foreignObject></g><g data-key="db"><text x="828" y="296" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">сумма столбца g</text><rect x="800" y="315" width="56" height="30" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="828" y="335" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,25</text><foreignObject x="788" y="349" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\partial L/\partial b"></div></foreignObject></g><g data-key="chk" data-only="1"><rect x="40" y="294" width="380" height="84" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="56" y="318" font-size="13" fill="#111111" text-anchor="start" font-weight="700">проверка форм</text><foreignObject x="56" y="328" width="350" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\nabla_{\mathbf w}L"></span>: <span class="math-inline" data-tex="2\times 1"></span>, как <span class="math-inline" data-tex="\mathbf w"></span></span></div></foreignObject><foreignObject x="56" y="350" width="350" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\partial L/\partial b"></span>: <span class="math-inline" data-tex="1\times 1"></span>, как <span class="math-inline" data-tex="b"></span></span></div></foreignObject></g><text x="40" y="406" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">зелёное: из прямого прохода · белое: маска · синее: данные · красное: сигналы и градиенты</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mc mm3" data-focus="mc">
      <div class="step-kicker">Шаг 1 · отступы</div>
      <h4>Отступы из части 7</h4>
      <p>Берём готовый столбец: <span class="math-inline" data-tex="\mathbf m = (0{,}8;\ 1{,}1;\ 0{,}5;\ -1{,}2)^\top"></span>. Пересчитывать прямой проход не нужно.</p>
    </div>
    <div class="step-panel" data-on="mc act mm5" data-focus="act">
      <div class="step-kicker">Шаг 2 · маска</div>
      <h4>Три студента из четырёх</h4>
      <p><span class="math-inline" data-tex="0{,}8 &lt; 1"></span>, <span class="math-inline" data-tex="1{,}1 > 1"></span>, <span class="math-inline" data-tex="0{,}5 &lt; 1"></span>, <span class="math-inline" data-tex="-1{,}2 &lt; 1"></span>. Маска <span class="math-inline" data-tex="\mathbf a = (1;\ 0;\ 1;\ 1)^\top"></span>: студент 2 за краем полосы и из градиента выпадает.</p>
    </div>
    <div class="step-panel" data-on="act yc g mm5" data-focus="g">
      <div class="step-kicker">Шаг 3 · сигнал</div>
      <h4>Сигнал ошибки</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="g_n = -\frac{1}{N}\,y_n a_n"></span>.<div class="math-display" data-tex="\begin{gathered}g_1 = -\tfrac14\cdot(-1)\cdot 1 = 0{,}25,\quad g_2 = -\tfrac14\cdot(+1)\cdot 0 = 0,\\ g_3 = -\tfrac14\cdot(-1)\cdot 1 = 0{,}25,\quad g_4 = -\tfrac14\cdot(+1)\cdot 1 = -0{,}25\end{gathered}"></div></p><p>Положительный сигнал у несдавших 1 и 3 (их <span class="math-inline" data-tex="z"></span> надо уменьшать), отрицательный у сдавшего 4 (его <span class="math-inline" data-tex="z"></span> надо увеличивать).</p>
    </div>
    <div class="step-panel" data-on="XT g mm5" data-focus="XT">
      <div class="step-kicker">Шаг 4 · транспонирование</div>
      <h4>Признаки на боку</h4>
      <p>Первая строка <span class="math-inline" data-tex="X^\top"></span> это часы всех четырёх студентов, вторая пропуски.<div class="math-display" data-tex="X^\top = \begin{bmatrix}2{,}0 &amp; 4{,}0 &amp; 3{,}0 &amp; 2{,}0\\0{,}5 &amp; 0{,}2 &amp; 1{,}0 &amp; 0{,}9\end{bmatrix}"></div></p>
    </div>
    <div class="step-panel" data-on="XT g2 Xtg mm5" data-focus="Xtg g2">
      <div class="step-kicker">Шаг 5 · произведение</div>
      <h4>Строка на столбец, дважды</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="(X^\top\mathbf g)_p = \sum_n x_{np}\,g_n"></span>.<div class="math-display" data-tex="\begin{aligned}(X^\top\mathbf g)_1 &amp;= 2{,}0\cdot 0{,}25 + 4{,}0\cdot 0 + 3{,}0\cdot 0{,}25 + 2{,}0\cdot(-0{,}25)\\ &amp;= 0{,}5 + 0 + 0{,}75 - 0{,}5 = 0{,}75\\(X^\top\mathbf g)_2 &amp;= 0{,}5\cdot 0{,}25 + 0{,}2\cdot 0 + 1{,}0\cdot 0{,}25 + 0{,}9\cdot(-0{,}25)\\ &amp;= 0{,}125 + 0 + 0{,}25 - 0{,}225 = 0{,}15\end{aligned}"></div></p>
    </div>
    <div class="step-panel" data-on="Xtg lw dw mm5" data-focus="lw dw">
      <div class="step-kicker">Шаг 6 · плюс штраф</div>
      <h4>Градиент весов</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="\nabla_{\mathbf w}L = X^\top\mathbf g + \lambda\mathbf w"></span>, где <span class="math-inline" data-tex="\lambda\mathbf w = 0{,}1\cdot(0{,}8;\ -1{,}0) = (0{,}08;\ -0{,}1)"></span>.<div class="math-display" data-tex="\nabla_{\mathbf w}L = (0{,}75 + 0{,}08;\ \ 0{,}15 - 0{,}1) = (0{,}83;\ 0{,}05)"></div></p><p>Положительный градиент у <span class="math-inline" data-tex="w_1"></span> значит: потеря растёт с весом часов, и спуск его уменьшит. На этом батче двое из трёх студентов в полосе не сдали при многих часах.</p>
    </div>
    <div class="step-panel" data-on="g db dw chk mm5" data-focus="db chk">
      <div class="step-kicker">Шаг 7 · сдвиг</div>
      <h4>Градиент сдвига</h4>
      <p><b>Формула:</b> <span class="math-inline" data-tex="\partial L/\partial b = \sum_n g_n"></span>.<div class="math-display" data-tex="\frac{\partial L}{\partial b} = 0{,}25 + 0 + 0{,}25 - 0{,}25 = 0{,}25"></div></p><p>Итог обратного прохода: <span class="math-inline" data-tex="\nabla_{\mathbf w}L = (0{,}83;\ 0{,}05)"></span>, <span class="math-inline" data-tex="\partial L/\partial b = 0{,}25"></span>. Численная проверка ниже даёт те же числа.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

### Считаем руками: проверка производной по определению

<p>Производная это предел отношения приращений. Сдвинем <span class="math-inline" data-tex="w_1"></span> на <span class="math-inline" data-tex="\varepsilon = 0{,}001"></span> в обе стороны и посмотрим, насколько изменится потеря.</p>
<div class="worked-example">
<div class="worked-label">Производная по w₁ численно</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="\frac{\partial L}{\partial w_1} \approx \frac{L(w_1 + \varepsilon) - L(w_1 - \varepsilon)}{2\varepsilon}"></div><div class="worked-trace-note">центральная разность</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">w₁ = 0,801</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}&amp;\ell = (0{,}202;\ 0;\ 0{,}503;\ 2{,}198)\\ &amp;L = 0{,}08208 + \tfrac{2{,}903}{4} = 0{,}80783\end{aligned}"></div><div class="worked-trace-note">штраф <span class="math-inline" data-tex="0{,}05\cdot(0{,}801^2 + 1)"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">w₁ = 0,799</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}&amp;\ell = (0{,}198;\ 0;\ 0{,}497;\ 2{,}202)\\ &amp;L = 0{,}08192 + \tfrac{2{,}897}{4} = 0{,}80617\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">разность</div><div class="math-display worked-trace-math" data-tex="\frac{0{,}80783 - 0{,}80617}{0{,}002} = \frac{0{,}00166}{0{,}002} = 0{,}83"></div><div class="worked-trace-note">совпало с формулой</div></div>
</div>
<p class="worked-reading">Видно, откуда берётся 0,83: hinge студентов 1 и 4 вырос или упал на <span class="math-inline" data-tex="\pm 0{,}002"></span>, студента 3 на <span class="math-inline" data-tex="\pm 0{,}003"></span>, студент 2 не изменился. Это и есть <span class="math-inline" data-tex="x_{n1}"></span>, умноженные на знак <span class="math-inline" data-tex="-y_n"></span>: <span class="math-inline" data-tex="(2{,}0 + 3{,}0 - 2{,}0)/4 = 0{,}75"></span>, плюс <span class="math-inline" data-tex="\lambda w_1 = 0{,}08"></span>.</p>
</div>

<div class="callout">
  <strong>Главная мысль части:</strong> градиент на батче <span class="math-inline" data-tex="\nabla_{\mathbf w}L = (0{,}83;\ 0{,}05)"></span>, <span class="math-inline" data-tex="\partial L/\partial b = 0{,}25"></span>. Студент 2 вклада не дал, у остальных троих вклад равен
  признаку со знаком <span class="math-inline" data-tex="-y"></span>, делённому на 4. Численная производная по определению даёт те же числа.
</div>

---


## Часть 11. Получили градиент, придумываем спуск

<p>
  На руках три числа: 0,83; 0,05 и 0,25. Знак говорит, в какую сторону потеря растёт, значит, двигаться надо в противоположную.
  Осталось решить, насколько далеко.
</p>

<p>
  Производная описывает поведение потери только при малом смещении. У hinge «малое» значит особенно мало: стоит одному студенту пересечь
  край полосы, и наклон потери меняется скачком. Поэтому градиент умножают на небольшую скорость обучения <span class="math-inline" data-tex="\eta"></span>.
</p>

<div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div>

<p>Посмотрим пошагово, что даёт один шаг из точки, где мы стоим.</p>


<div class="stage" id="stageGD" tabindex="0">
  <div class="stage-figure">
<svg id="svmGD" viewBox="0 0 960 420" role="img" aria-label="Шаг градиентного спуска и потеря после шага в зависимости от его длины"><style>#svmGD { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmGD-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmGD-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmGD-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmGD-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmGD-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<foreignObject x="80" y="52" width="800" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>градиент даёт направление, <span class="math-inline" data-tex="\eta"></span> длину шага</span></div></foreignObject><g data-key="w"><foreignObject x="37" y="106" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="50" y="130" width="64" height="32" rx="0" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="82" y="151" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,8</text><rect x="50" y="162" width="64" height="32" rx="0" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="82" y="183" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">−1,0</text><foreignObject x="42" y="198" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w"></div></foreignObject></g><g data-key="dw"><foreignObject x="115" y="147" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-\ \eta\,\cdot"></div></foreignObject><foreignObject x="177" y="106" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="190" y="130" width="64" height="32" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="222" y="151" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,83</text><rect x="190" y="162" width="64" height="32" rx="0" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.2"/><text x="222" y="183" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,05</text><foreignObject x="182" y="198" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\nabla_{\mathbf w}L"></div></foreignObject></g><g data-key="wn"><foreignObject x="256" y="147" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="="></div></foreignObject><foreignObject x="283" y="106" width="90" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:700" data-tex="P\times 1"></div></foreignObject><rect x="296" y="130" width="64" height="32" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><text x="328" y="151" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">0,717</text><rect x="296" y="162" width="64" height="32" rx="0" fill="#D7B731" stroke="#8F7406" stroke-width="1.2"/><text x="328" y="183" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">−1,005</text><foreignObject x="253" y="198" width="150" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\mathbf w\ \text{после шага}"></div></foreignObject></g><g data-key="sgn" data-only="1"><rect x="40" y="250" width="360" height="70" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><foreignObject x="54" y="258" width="340" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span>градиент <span class="math-inline" data-tex="> 0"></span>: параметр уменьшаем</span></div></foreignObject><foreignObject x="54" y="284" width="340" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:400"><span>градиент <span class="math-inline" data-tex="&lt; 0"></span>: параметр увеличиваем</span></div></foreignObject></g><g data-key="bcard" data-only="1"><rect x="40" y="250" width="360" height="70" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><text x="54" y="272" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">СДВИГ ОБНОВЛЯЕТСЯ ТАК ЖЕ</text><foreignObject x="54" y="282" width="340" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>у <span class="math-inline" data-tex="b"></span> своя производная, <span class="math-inline" data-tex="\eta"></span> та же</span></div></foreignObject></g><g data-key="rule" data-only="1"><rect x="40" y="250" width="360" height="70" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="54" y="272" font-size="12" fill="#5E5850" text-anchor="start" font-weight="700">ДЛИНА ШАГА</text><foreignObject x="54" y="282" width="340" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\eta = 0{,}1"></span> выбрана руками</span></div></foreignObject></g><g data-key="plot"><rect x="445" y="72" width="490" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><text x="460" y="94" font-size="13" fill="#111111" text-anchor="start" font-weight="700">потеря батча после одного шага</text><line x1="470" y1="330" x2="920" y2="330" stroke="#5E5850" stroke-width="1.2"/><text x="470" y="348" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0,0</text><text x="620" y="348" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0,1</text><text x="770" y="348" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0,2</text><text x="920" y="348" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0,3</text><foreignObject x="895" y="354" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta"></div></foreignObject><line x1="470" y1="272.51" x2="920" y2="272.51" stroke="#5E5850" stroke-width="1" stroke-dasharray="4 3"/><text x="474" y="266.51" font-size="12" fill="#111111" text-anchor="start" font-weight="700">было 0,807</text><polyline points="470,272.51 477.5,278.41 485,284.16 492.5,290.07 500,295.97 507.5,301.72 515,304.67 522.5,303.58 530,302.5 537.5,301.41 545,300.32 552.5,299.08 560,297.99 567.5,296.9 575,295.82 582.5,294.57 590,293.48 597.5,292.4 605,291.15 612.5,290.07 620,288.82 627.5,286.49 635,281.52 642.5,276.7 650,271.73 657.5,266.91 665,261.94 672.5,256.97 680,252 687.5,247.18 695,242.21 702.5,237.24 710,232.26 717.5,227.45 725,222.47 732.5,217.5 740,211.75 747.5,201.34 755,190.93 762.5,180.52 770,170.11 777.5,159.85 785,149.44 792.5,139.03 800,128.62" fill="none" stroke="#3576C0" stroke-width="2.4"/></g><g data-key="p1" data-only="1"><circle cx="620" cy="288.82" r="6" fill="#73B222"/><foreignObject x="625" y="294.82" width="110" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:700" data-tex="\eta = 0{,}1 \to 0{,}7965"></div></foreignObject></g><g data-key="p2" data-only="1"><line x1="511.85" y1="138" x2="511.85" y2="330" stroke="#C30B0A" stroke-width="1" stroke-dasharray="3 3"/><text x="511.85" y="122" font-size="11" fill="#9C0908" text-anchor="middle" font-weight="700">студент 2 вошёл</text><line x1="625.1" y1="138" x2="625.1" y2="330" stroke="#C30B0A" stroke-width="1" stroke-dasharray="3 3"/><text x="625.1" y="122" font-size="11" fill="#9C0908" text-anchor="middle" font-weight="700">1 вышел</text><line x1="738.8" y1="138" x2="738.8" y2="330" stroke="#C30B0A" stroke-width="1" stroke-dasharray="3 3"/><text x="738.8" y="122" font-size="11" fill="#9C0908" text-anchor="middle" font-weight="700">3 вышел</text><circle cx="512" cy="305.14" r="6" fill="#73B222"/><text x="520" y="323.14" font-size="12" fill="#111111" text-anchor="start" font-weight="700">минимум 0,786</text></g><foreignObject x="40" y="389" width="880" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>жёлтое: веса · красное: градиент · синяя кривая: потеря после шага длины <span class="math-inline" data-tex="\eta"></span></span></div></foreignObject>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="w dw rule mm1 mm5" data-focus="w dw">
      <div class="step-kicker">Шаг 1 · формы</div>
      <h4>Веса и градиент одной формы</h4>
      <p>После обратного прохода у нас два столбца <span class="math-inline" data-tex="2\times 1"></span>: веса и их градиент. Шаг делается поклеточно.<div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p><p>Скорость обучения <span class="math-inline" data-tex="\eta"></span> единственное число цикла, которое выбирают руками.</p>
    </div>
    <div class="step-panel" data-on="w dw sgn mm5" data-focus="sgn">
      <div class="step-kicker">Шаг 2 · направление</div>
      <h4>Против градиента</h4>
      <p>Градиент показывает, куда потеря растёт. Поэтому его вычитают. <span class="math-inline" data-tex="\partial L/\partial w_1 = 0{,}83 > 0"></span>: вес часов уменьшится. <span class="math-inline" data-tex="\partial L/\partial w_2 = 0{,}05"></span>: вес пропусков тоже чуть уменьшится, то есть станет ещё отрицательнее.</p>
    </div>
    <div class="step-panel" data-on="w dw wn rule mm1 mm5" data-focus="wn">
      <div class="step-kicker">Шаг 3 · числа</div>
      <h4>Каждая клетка меняется независимо</h4>
      <p>Возьмём <span class="math-inline" data-tex="\eta = 0{,}1"></span>.<div class="math-display" data-tex="w_1 = 0{,}8 - 0{,}1\cdot 0{,}83 = 0{,}717,\qquad w_2 = -1{,}0 - 0{,}1\cdot 0{,}05 = -1{,}005"></div></p>
    </div>
    <div class="step-panel" data-on="w dw wn bcard mm1 mm5" data-focus="bcard">
      <div class="step-kicker">Шаг 4 · сдвиг</div>
      <h4>$b$ обновляется той же строкой</h4>
      <p><div class="math-display" data-tex="b = -1{,}9 - 0{,}1\cdot 0{,}25 = -1{,}925"></div>Особого правила для сдвига нет.</p>
    </div>
    <div class="step-panel" data-on="wn rule plot p1 mm4" data-focus="plot p1">
      <div class="step-kicker">Шаг 5 · результат</div>
      <h4>Потеря упала</h4>
      <p>Прямой проход с новыми параметрами даёт <span class="math-inline" data-tex="L = 0{,}7965"></span> вместо <span class="math-inline" data-tex="0{,}807"></span>. Отступы стали <span class="math-inline" data-tex="\mathbf m = (0{,}9935;\ 0{,}742;\ 0{,}779;\ -1{,}3955)^\top"></span>: студенты 1 и 3 отодвинулись от прямой вглубь своей стороны, студент 2 зашёл в полосу, студент 4 ушёл глубже на чужую сторону.</p>
    </div>
    <div class="step-panel" data-on="rule plot p2 mm4" data-focus="p2">
      <div class="step-kicker">Шаг 6 · длина шага</div>
      <h4>У hinge потеря вдоль шага ломаная</h4>
      <p>В логистической регрессии шаг <span class="math-inline" data-tex="\eta = 0{,}5"></span> уменьшал потерю. Здесь он увеличил бы её до 1,28. Причина в форме hinge: она кусочно-линейная, и производная верна только до тех пор, пока ни один студент не пересёк край полосы.</p><p>Студент 2 входит в полосу уже при <span class="math-inline" data-tex="\eta = 0{,}028"></span>, и наклон меняет знак. Лучший шаг на этом батче 0,028, при <span class="math-inline" data-tex="\eta"></span> больше 0,12 потеря хуже стартовой. Поэтому для hinge шаг берут маленьким, а в длинном обучении ещё и уменьшают со временем.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout-blue">
  <strong>Потеря и точность могут расходиться.</strong> После шага <span class="math-inline" data-tex="\eta = 0{,}1"></span> потеря батча упала с 0,807 до 0,7965, а верных ответов
  осталось три из четырёх: студент 4 так и стоит на чужой стороне, причём ещё глубже. Потеря уменьшилась за счёт студентов 1 и 3,
  которые отодвинулись от прямой.
</div>

<p>
  Дальше цикл повторяется: новый прямой проход, новые отступы, новый градиент. На всех 150 студентах при <span class="math-inline" data-tex="\lambda = 0{,}01"></span> и <span class="math-inline" data-tex="\eta = 0{,}1"></span>
  потеря со старта <span class="math-inline" data-tex="0{,}3226"></span> за первый шаг падает до <span class="math-inline" data-tex="0{,}3170"></span>, к тридцатому шагу до <span class="math-inline" data-tex="0{,}3095"></span>, к трёхсотому до <span class="math-inline" data-tex="0{,}2901"></span>,
  а к трёхтысячному до <span class="math-inline" data-tex="0{,}2852"></span>. Параметры приходят к <span class="math-inline" data-tex="\mathbf w = (1{,}28;\ -1{,}5145)^\top"></span> и <span class="math-inline" data-tex="b = -3{,}1167"></span>, верных ответов 137 из 150.
</p>

<p>
  Логистическая регрессия на тех же 150 студентах угадывает 136. Её граница почти параллельна: отношение весов <span class="math-inline" data-tex="w_2/w_1"></span> у неё <span class="math-inline" data-tex="-1{,}13"></span>,
  у метода опорных векторов <span class="math-inline" data-tex="-1{,}18"></span>. Разница в том, кто определяет прямую: у логистической регрессии все 150 студентов, у SVM 46 опорных векторов.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> направление даёт обратный проход, длину выбираете вы. У hinge потеря вдоль шага ломаная: она падает, пока ни один студент
  не пересёк край полосы, поэтому шаг берут короче, чем для гладких потерь. На батче лучший шаг 0,028, а <span class="math-inline" data-tex="\eta = 0{,}1"></span> всё ещё уменьшает потерю.
</div>

---


## Часть 12. От таблицы к коду: три версии одного и того же

<p>
  Соберём математику в код. Данные в настоящих проектах читают из CSV или базы. Здесь оставим их в коде, чтобы путь от таблицы
  до обученной модели проследить по шагам.
</p>

### Данные: список → pandas → NumPy

<p>
  Единственное отличие от логистической регрессии: метки переводятся из 1 и 0 в <span class="math-inline" data-tex="+1"></span> и <span class="math-inline" data-tex="-1"></span>.
</p>


```python
import numpy as np
import pandas as pd

# Шаг 1. Сырые данные — как выгрузка из ведомости, те же студенты, что в логистической регрессии.
records = [
    {"name": "Аружан", "hours": 20, "missed": 5,  "passed": 0},
    {"name": "Данияр", "hours": 40, "missed": 2,  "passed": 1},
    {"name": "Мария",  "hours": 30, "missed": 10, "passed": 0},
    {"name": "Тимур",  "hours": 20, "missed": 9,  "passed": 1},
    # ... всего 150 строк
]

# Шаг 2. Таблица pandas.
df = pd.DataFrame(records)

# Шаг 3. Признаки в десятках, метки +1 / -1 вместо 1 / 0.
X = df[["hours", "missed"]].to_numpy(dtype=float) / 10.0     # (n, 2)
y = np.where(df["passed"] == 1, 1.0, -1.0)                    # (n,)
print(X[:4], y[:4])
# [[2.  0.5] [4.  0.2] [3.  1. ] [2.  0.9]] [-1.  1. -1.  1.]
```


<div class="callout-blue">
  <strong>Масштаб признаков для SVM важнее, чем для регрессий.</strong> Метод работает с расстояниями до прямой. Если оставить часы в часах,
  а пропуски в десятках, ось часов растянется в десять раз, и полоса будет считаться шириной в основном по пропускам.
  Здесь оба признака в десятках, а в общем случае признаки стандартизуют: вычитают среднее и делят на стандартное отклонение.
</div>

### Версия 1. Просто функции на NumPy

<p>
  Это математика из частей 6–11: выход это умножение матрицы на столбец, потеря это штраф на веса плюс средний hinge,
  обучение это цикл forward, backward и шаг.
</p>


```python
def forward(X, w, b):                       # FORWARD: z = X · w + b
    return X @ w + b                        # [n,2]·[2] → [n]

def svm_loss(z, y, w, lam):                 # LOSS: штраф на веса + средний hinge
    m = y * z                               # отступы
    return lam / 2 * w @ w + np.maximum(0, 1 - m).mean()

def gradients(X, y, z, w, lam):             # BACKWARD: выведено в части 9
    a = (y * z < 1).astype(float)           # маска: кто в полосе или на чужой стороне
    g = -y * a / len(y)                     # сигнал ошибки
    return X.T @ g + lam * w, g.sum()       # ∂L/∂w — [2], ∂L/∂b — число

w = np.array([0.8, -1.0])                   # стартовая догадка из части 7
b = -1.9
lam, eta = 0.01, 0.1                        # штраф на веса и длина шага

for step in range(3000):                    # тот же цикл из четырёх действий
    z = forward(X, w, b)
    dw, db = gradients(X, y, z, w, lam)
    w -= eta * dw                           # UPDATE: θ ← θ − η · ∂L/∂θ
    b -= eta * db

z = forward(X, w, b)
print(np.round(w, 4), round(b, 4))
# [ 1.28   -1.5145] -3.1167
print("L =", round(svm_loss(z, y, w, lam), 4), "  верно:", int((np.sign(z) == y).sum()), "из", len(y))
# L = 0.2852   верно: 137 из 150
```


### Проверка градиента без формул

<p>
  Прежде чем доверять выведенному backward, его сверяют с численной производной на батче из части 7. Приём работает для любой модели.
</p>


```python
Xb = np.array([[2.0, 0.5], [4.0, 0.2], [3.0, 1.0], [2.0, 0.9]])   # батч из части 7
yb = np.array([-1.0, 1.0, -1.0, 1.0])
wb, bb, lam_b, eps = np.array([0.8, -1.0]), -1.9, 0.1, 1e-6

L = lambda w_, b_: svm_loss(forward(Xb, w_, b_), yb, w_, lam_b)
num_w = [(L(wb + e, bb) - L(wb - e, bb)) / (2 * eps) for e in np.eye(2) * eps]
num_b = (L(wb, bb + eps) - L(wb, bb - eps)) / (2 * eps)
dw_b, db_b = gradients(Xb, yb, forward(Xb, wb, bb), wb, lam_b)
print("формулы: ", np.round(dw_b, 6), round(db_b, 6))
# формулы:  [0.83 0.05] 0.25
print("численно:", np.round(num_w, 6), round(num_b, 6))
# численно: [0.83 0.05] 0.25
```


### Сверка с sklearn

<p>
  <code>sklearn.svm.SVC</code> решает ту же задачу другим способом: не спуском, а через двойственную задачу из части 14 (библиотека libsvm).
  Параметр <span class="math-inline" data-tex="C"></span> пересчитываем из нашей <span class="math-inline" data-tex="\lambda"></span> по формуле из части 13.
</p>


```python
from sklearn.svm import SVC
from sklearn.linear_model import LogisticRegression

C = 1 / (lam * len(y))                      # та же задача в записи с C
svc = SVC(kernel="linear", C=C).fit(X, y)
w_sk, b_sk = svc.coef_[0], svc.intercept_[0]
print("C =", round(C, 4))
# C = 0.6667
print("sklearn:", np.round(w_sk, 4), round(b_sk, 4), " L =", round(svm_loss(forward(X, w_sk, b_sk), y, w_sk, lam), 4))
# sklearn: [ 1.2902 -1.5059] -3.1498  L = 0.2852
print("опорных векторов:", len(svc.support_), "  верно:", int((svc.predict(X) == y).sum()), "из", len(y))
# опорных векторов: 46   верно: 137 из 150

logreg = LogisticRegression(C=1e6).fit(X, y)  # почти без штрафа, как в той статье
print("логистическая регрессия: верно", int((logreg.predict(X) == y).sum()), "из", len(y))
# логистическая регрессия: верно 136 из 150
```


<p>
  Потери совпали до четырёх знаков: 0,2852. Веса отличаются во втором знаке, <span class="math-inline" data-tex="(1{,}28;\ -1{,}5145)"></span> против <span class="math-inline" data-tex="(1{,}2902;\ -1{,}5059)"></span>, и это не ошибка.
  Около минимума потеря почти не меняется при небольшом повороте прямой: hinge кусочно-линейный, и его дно плоское вдоль некоторых направлений.
  Верных ответов у обеих моделей по 137 из 150.
</p>

### Почему здесь нет формулы, как у наименьших квадратов

<p>
  У линейной регрессии минимум находится одной формулой <span class="math-inline" data-tex="\mathbf w = (X^\top X)^{-1}X^\top\mathbf y"></span>, потому что её потеря квадратична по весам.
  У SVM внутри потери стоит <span class="math-inline" data-tex="\max(0,\ 1 - m)"></span>, и градиент кусочно-постоянный: он зависит от того, какие студенты сейчас внутри полосы.
  Чтобы записать уравнение «градиент равен нулю», этот набор надо знать заранее, а он и есть часть ответа. Поэтому SVM решают итерационно: спуском, как здесь, или
  методами квадратичного программирования для двойственной задачи.
</p>

### Версия 2. Тот же код, но в объектном виде

<p>
  Код из версии 1 в виде класса с привычным интерфейсом <code>fit</code> и <code>predict</code>. Метод <code>decision_function</code>
  возвращает <span class="math-inline" data-tex="z"></span>, как одноимённый метод sklearn.
</p>


```python
class LinearSVM:
    """Линейный SVM, обученный градиентным спуском по hinge loss."""

    def __init__(self, lam=0.01, eta=0.1, steps=3000):
        self.lam, self.eta, self.steps = lam, eta, steps

    def decision_function(self, X):          # z = X · w + b
        return X @ self.w + self.b

    def predict(self, X):                    # знак z: +1 или -1
        return np.where(self.decision_function(X) > 0, 1.0, -1.0)

    def loss(self, X, y):
        m = y * self.decision_function(X)
        return self.lam / 2 * self.w @ self.w + np.maximum(0, 1 - m).mean()

    def fit(self, X, y):
        self.w, self.b = np.array([0.8, -1.0]), -1.9
        for _ in range(self.steps):
            a = (y * self.decision_function(X) < 1).astype(float)
            g = -y * a / len(y)
            self.w -= self.eta * (X.T @ g + self.lam * self.w)
            self.b -= self.eta * g.sum()
        return self

model = LinearSVM().fit(X, y)
print(np.round(model.w, 4), round(model.b, 4), round(model.loss(X, y), 4))
# [ 1.28   -1.5145] -3.1167 0.2852
print("опорные векторы (m ≤ 1):", int((y * model.decision_function(X) <= 1).sum()))
# опорные векторы (m ≤ 1): 45
```


<p>
  Студентов с <span class="math-inline" data-tex="m \le 1"></span> здесь 45, у sklearn 46 опорных векторов: один студент лежит почти на краю полосы, и при чуть другом повороте прямой
  оказывается с другой стороны от единицы.
</p>

### Версия 3. PyTorch и autograd

<p>
  В PyTorch backward выводить не нужно: библиотека сама строит граф из части 8 и считает производные. Hinge записывается как
  <code>relu(1 - m)</code>: это та же функция <span class="math-inline" data-tex="\max(0, 1 - m)"></span>.
</p>


```python
import torch

Xt = torch.tensor(X, dtype=torch.float64)
yt = torch.tensor(y, dtype=torch.float64)
w = torch.tensor([0.8, -1.0], dtype=torch.float64, requires_grad=True)
b = torch.tensor(-1.9, dtype=torch.float64, requires_grad=True)
opt = torch.optim.SGD([w, b], lr=0.1)

for step in range(3000):
    z = Xt @ w + b                                       # forward
    loss = 0.01 / 2 * (w @ w) + torch.relu(1 - yt * z).mean()   # hinge = relu(1 - m)
    opt.zero_grad()
    loss.backward()                                      # backward: autograd
    opt.step()                                           # update

print(w.detach().numpy().round(4), round(b.item(), 4), round(loss.item(), 4))
# [ 1.28   -1.5145] -3.1167 0.2852
```


<p>
  Числа совпали с NumPy во всех четырёх знаках. Autograd в изломе hinge берёт производную <code>relu</code> в нуле равной нулю, то есть то же правило
  <code>m &lt; 1</code>, что и наш код.
</p>

### Итоговая карта одного шага обучения


<div class="dt-table"><table class="shape-table">
  <tr><th>Действие</th><th>Формула</th><th>NumPy</th><th>PyTorch</th></tr>
  <tr><td>forward</td><td><span class="math-inline" data-tex="\mathbf z = X\mathbf w + b"></span></td><td><code>X @ w + b</code></td><td><code>Xt @ w + b</code></td></tr>
  <tr><td>loss</td><td><span class="math-inline" data-tex="L = \frac{\lambda}{2}\lVert\mathbf w\rVert^2 + \frac1N\sum\max(0, 1 - m)"></span></td><td><code>svm_loss(z, y, w, lam)</code></td><td><code>... + relu(1 - yt * z).mean()</code></td></tr>
  <tr><td>backward</td><td><span class="math-inline" data-tex="\nabla_{\mathbf w}L = X^\top\mathbf g + \lambda\mathbf w"></span></td><td><code>X.T @ g + lam * w</code></td><td><code>loss.backward()</code></td></tr>
  <tr><td>update</td><td><span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span></td><td><code>w -= eta * dw</code></td><td><code>opt.step()</code></td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> между формулами статьи и строчками PyTorch разрыва нет: autograd считает те же производные, что мы вывели в частях 8–10.
  sklearn решает ту же задачу через двойственную форму и приходит к той же потере 0,2852.
</div>

---


## Часть 13. Опорные векторы и параметр C

<p>
  В части 8 мы увидели, что студенты с <span class="math-inline" data-tex="m > 1"></span> дают нулевой вклад в градиент. Значит, в точке минимума решение определяют только студенты
  с <span class="math-inline" data-tex="m \le 1"></span>. Их и называют опорными векторами. Вернёмся к двенадцати студентам из части 1 и посмотрим, что из этого следует.
</p>


<div class="stage" id="stageSV" tabindex="0">
  <div class="stage-figure">
<svg id="svmSV" viewBox="0 0 960 500" role="img" aria-label="Опорные векторы, выброс и мягкий зазор при разных C"><style>#svmSV { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmSV-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmSV-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmSV-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmSV-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmSV-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">двенадцать студентов из части 1 и студент 13</text><clipPath id="svmSV-clip"><rect x="95" y="96" width="825" height="217.5"/></clipPath><rect x="95" y="96" width="825" height="217.5" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="170" y1="96" x2="170" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="170" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="320" y1="96" x2="320" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="320" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><line x1="470" y1="96" x2="470" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="470" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><line x1="620" y1="96" x2="620" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="620" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="770" y1="96" x2="770" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="770" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">5</text><line x1="920" y1="96" x2="920" y2="313.5" stroke="#F0EEE8" stroke-width="1"/><text x="920" y="330.5" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><line x1="95" y1="295.5" x2="920" y2="295.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="299.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="95" y1="220.5" x2="920" y2="220.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="224.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0,5</text><line x1="95" y1="145.5" x2="920" y2="145.5" stroke="#F0EEE8" stroke-width="1"/><text x="88" y="149.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="920" y="347.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">часы подготовки, десятки часов</text><text x="95" y="88" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">пропуски, десятки</text><g data-key="hm" data-only="1"><polygon points="-5286.56,3098.78 5446.56,-2267.78 5476.56,-2207.78 -5256.56,3158.78" fill="#F3E8B8" fill-opacity="0.7" stroke="none" clip-path="url(#svmSV-clip)"/><line x1="-5256.56" y1="3158.78" x2="5476.56" y2="-2207.78" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-5286.56" y1="3098.78" x2="5446.56" y2="-2267.78" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-5271.56" y1="3128.78" x2="5461.56" y2="-2237.78" stroke="#111111" stroke-width="2.6" clip-path="url(#svmSV-clip)"/></g><g data-key="c10" data-only="1"><polygon points="-5175.76,3296.93 5281.58,-2588.99 5373.79,-2425.16 -5083.55,3460.76" fill="#F3E8B8" fill-opacity="0.7" stroke="none" clip-path="url(#svmSV-clip)"/><line x1="-5083.55" y1="3460.76" x2="5373.79" y2="-2425.16" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-5175.76" y1="3296.93" x2="5281.58" y2="-2588.99" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-5129.65" y1="3378.85" x2="5327.69" y2="-2507.07" stroke="#111111" stroke-width="2.6" clip-path="url(#svmSV-clip)"/></g><g data-key="c1" data-only="1"><polygon points="-2786.08,5602.55 3168.48,-4815.85 3426.92,-4668.15 -2527.65,5750.26" fill="#F3E8B8" fill-opacity="0.7" stroke="none" clip-path="url(#svmSV-clip)"/><line x1="-2527.65" y1="5750.26" x2="3426.92" y2="-4668.15" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-2786.08" y1="5602.55" x2="3168.48" y2="-4815.85" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-2656.86" y1="5676.4" x2="3297.7" y2="-4742" stroke="#111111" stroke-width="2.6" clip-path="url(#svmSV-clip)"/></g><g data-key="c01" data-only="1"><polygon points="-1662.05,6057.35 2021.98,-5363.15 2460.25,-5221.77 -1223.78,6198.73" fill="#F3E8B8" fill-opacity="0.7" stroke="none" clip-path="url(#svmSV-clip)"/><line x1="-1223.78" y1="6198.73" x2="2460.25" y2="-5221.77" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-1662.05" y1="6057.35" x2="2021.98" y2="-5363.15" stroke="#8F7406" stroke-width="1.8" stroke-dasharray="6 4" clip-path="url(#svmSV-clip)"/><line x1="-1442.92" y1="6128.04" x2="2241.12" y2="-5292.46" stroke="#111111" stroke-width="2.6" clip-path="url(#svmSV-clip)"/></g><g data-key="pts"><circle cx="170" cy="250.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="170" y="254.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="260" cy="160.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="164.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="290" cy="220.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="290" y="224.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="350" cy="115.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="350" y="119.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="380" cy="265.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="380" y="269.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="500" cy="280.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="500" y="284.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="500" cy="205.5" r="10.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="500" y="209.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="590" cy="295.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="590" y="299.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="620" cy="250.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="620" y="254.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="680" cy="235.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="680" y="239.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><circle cx="740" cy="190.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="740" y="194.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">11</text><circle cx="860" cy="115.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="860" y="119.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">12</text></g><g data-key="rm1" data-only="1"><circle cx="170" cy="250.5" r="13" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.5" stroke-dasharray="3 3"/><line x1="161" y1="241.5" x2="179" y2="259.5" stroke="#5E5850" stroke-width="2"/><line x1="161" y1="259.5" x2="179" y2="241.5" stroke="#5E5850" stroke-width="2"/></g><g data-key="sv" data-only="1"><circle cx="380" cy="265.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="280.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="out"><circle cx="320" cy="205.5" r="10.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="320" y="209.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">13</text><circle cx="320" cy="205.5" r="17" fill="none" stroke="#C30B0A" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="s10" data-only="1"><circle cx="290" cy="220.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="380" cy="265.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="280.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="620" cy="250.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="860" cy="115.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="320" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="s1" data-only="1"><circle cx="290" cy="220.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="350" cy="115.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="380" cy="265.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="280.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="590" cy="295.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="320" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="s01" data-only="1"><circle cx="260" cy="160.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="290" cy="220.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="350" cy="115.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="380" cy="265.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="500" cy="280.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="590" cy="295.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="620" cy="250.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="680" cy="235.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/><circle cx="320" cy="205.5" r="17" fill="none" stroke="#3576C0" stroke-width="2.4" stroke-dasharray="4 3"/></g><g data-key="tab"><rect x="95" y="352" width="825" height="120" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><rect x="95" y="352" width="825" height="24" rx="6" fill="#F4F2EC" stroke="none" stroke-width="0"/><text x="210" y="369" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">решение</text><text x="405" y="369" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">ширина полосы</text><text x="585" y="369" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">опорных векторов</text><text x="802.5" y="369" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">верных ответов</text><line x1="95" y1="376" x2="920" y2="376" stroke="#EFECE4" stroke-width="1"/><text x="210" y="393" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">жёсткий, без 13</text><text x="405" y="393" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0,447</text><text x="585" y="393" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="802.5" y="393" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">12 из 12</text><line x1="95" y1="400" x2="920" y2="400" stroke="#EFECE4" stroke-width="1"/><foreignObject x="95" y="402" width="230" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="C = 10"></div></foreignObject><text x="405" y="417" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,253</text><text x="585" y="417" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><text x="802.5" y="417" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">12 из 13</text><line x1="95" y1="424" x2="920" y2="424" stroke="#EFECE4" stroke-width="1"/><foreignObject x="95" y="426" width="230" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="C = 1"></div></foreignObject><text x="405" y="441" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1,985</text><text x="585" y="441" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><text x="802.5" y="441" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11 из 13</text><line x1="95" y1="448" x2="920" y2="448" stroke="#EFECE4" stroke-width="1"/><foreignObject x="95" y="450" width="230" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="C = 0{,}1"></div></foreignObject><text x="405" y="465" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3,070</text><text x="585" y="465" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><text x="802.5" y="465" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11 из 13</text></g><g data-key="hl0" data-only="1"><rect x="97" y="377" width="821" height="22" rx="4" fill="none" stroke="#3576C0" stroke-width="2"/></g><g data-key="hl1" data-only="1"><rect x="97" y="401" width="821" height="22" rx="4" fill="none" stroke="#3576C0" stroke-width="2"/></g><g data-key="hl2" data-only="1"><rect x="97" y="425" width="821" height="22" rx="4" fill="none" stroke="#3576C0" stroke-width="2"/></g><g data-key="hl3" data-only="1"><rect x="97" y="449" width="821" height="22" rx="4" fill="none" stroke="#3576C0" stroke-width="2"/></g><text x="40" y="488" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">полоса и прямая: решение при выбранном C · синие кольца: опорные векторы · красное кольцо: выброс</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pts hm sv tab hl0 mm1" data-focus="hm sv hl0">
      <div class="step-kicker">Шаг 1 · жёсткий зазор</div>
      <h4>Решение держат три студента</h4>
      <p>Решение из части 2 для двенадцати студентов: <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span>, <span class="math-inline" data-tex="b = -5"></span>, ширина полосы 0,447. На краях лежат студенты 5, 6 и 7, у всех остальных отступ больше 1.</p><p>По обратному проходу из части 8 видно, почему остальные не важны: у студента с <span class="math-inline" data-tex="m > 1"></span> в градиент приходит ноль.</p>
    </div>
    <div class="step-panel" data-on="pts hm sv rm1 tab hl0" data-focus="rm1">
      <div class="step-kicker">Шаг 2 · убираем студента</div>
      <h4>Без студента 1 ответ тот же</h4>
      <p>Уберём студента 1 и обучим заново. Веса и сдвиг совпадают до всех знаков, которые печатает sklearn: <span class="math-inline" data-tex="(1{,}9995;\ -4{,}0000)"></span> и <span class="math-inline" data-tex="-4{,}9986"></span>, как и с ним.</p><p>То же верно для любого студента, который не лежит на краю полосы. А вот если убрать опорный вектор, полоса расширится и повернётся.</p>
    </div>
    <div class="step-panel" data-on="pts out tab" data-focus="out">
      <div class="step-kicker">Шаг 3 · выброс</div>
      <h4>Жёсткий зазор больше не существует</h4>
      <p>Добавим студента 13 из части 1: <span class="math-inline" data-tex="(2{,}0;\ 0{,}6)"></span>, сдал. Условие <span class="math-inline" data-tex="y_n(\mathbf w\cdot\mathbf x_n + b) \ge 1"></span> для всех тринадцати выполнить нельзя: студент 13 окружён несдавшими, и прямая, отделяющая его, обязана ошибиться на ком-то ещё.</p><p>Здесь и нужна потеря из части 6: hinge разрешает нарушения и берёт за каждое плату.</p>
    </div>
    <div class="step-panel" data-on="pts out c10 s10 tab hl1" data-focus="c10 s10 hl1">
      <div class="step-kicker">Шаг 4 · C = 10</div>
      <h4>Большое C: нарушения дорогие</h4>
      <p>В библиотеках SVM записывают через параметр <span class="math-inline" data-tex="C"></span>:<div class="math-display" data-tex="\min_{\mathbf w,\,b}\ \tfrac12\lVert\mathbf w\rVert^2 + C\sum_{n=1}^{N}\max\bigl(0,\ 1 - y_n(\mathbf w\cdot\mathbf x_n + b)\bigr)"></div>При <span class="math-inline" data-tex="C = 10"></span> полоса сужается до 1,253, чтобы нарушений было мало. Ошибка одна: сам студент 13.</p>
    </div>
    <div class="step-panel" data-on="pts out c1 s1 tab hl2" data-focus="c1 s1 hl2">
      <div class="step-kicker">Шаг 5 · C = 1</div>
      <h4>Среднее C: компромисс</h4>
      <p>При <span class="math-inline" data-tex="C = 1"></span> ширина 1,985, опорных векторов 7. Полоса проходит через нескольких студентов: им дешевле заплатить небольшой hinge, чем сжать полосу.</p>
    </div>
    <div class="step-panel" data-on="pts out c01 s01 tab hl3" data-focus="c01 s01 hl3">
      <div class="step-kicker">Шаг 6 · C = 0,1</div>
      <h4>Маленькое C: широкая полоса</h4>
      <p>При <span class="math-inline" data-tex="C = 0{,}1"></span> ширина 3,070, внутри полосы 10 студентов из 13, и все они опорные. Прямая почти не реагирует на отдельных студентов: она усредняет большую группу.</p><p>Большое <span class="math-inline" data-tex="C"></span> подстраивается под каждого студента и рискует переобучиться на выбросе, маленькое <span class="math-inline" data-tex="C"></span> рискует недообучиться. Подбирают его по качеству на отложенных данных.</p>
    </div>
    <div class="step-panel" data-on="pts out c1 s1 tab" data-focus="c1">
      <div class="step-kicker">Шаг 7 · связь с λ</div>
      <h4>$C$ и $\lambda$ задают одно и то же</h4>
      <p>Разделим запись с <span class="math-inline" data-tex="C"></span> на <span class="math-inline" data-tex="CN"></span>:<div class="math-display" data-tex="\frac{1}{CN}\cdot\tfrac12\lVert\mathbf w\rVert^2 + \frac1N\sum_n \max(0,\ 1 - m_n)"></div>Это наша потеря <span class="math-inline" data-tex="L"></span> с <span class="math-inline" data-tex="\lambda = 1/(CN)"></span>. Умножение на положительное число не меняет точку минимума, поэтому решения совпадают.</p><p>Большое <span class="math-inline" data-tex="C"></span> значит маленькое <span class="math-inline" data-tex="\lambda"></span>: слабый штраф на веса, узкая полоса.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="sv-live" id="cLive">
  <div class="sv-live-head"><strong>Интерактив: параметр C на 150 студентах</strong>
    <p>Двигайте C и следите за шириной полосы и числом опорных векторов (синие кольца). Решения посчитаны sklearn для 18 значений C от 0,01 до 100.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="cSvg" viewBox="0 0 640 254" role="img" aria-label="150 студентов, полоса линейного SVM и опорные векторы"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="cK"><span>параметр <span class="math-inline" data-tex="C"></span></span> <output id="cKOut"></output></label><input id="cK" type="range" min="0" max="17" value="8" step="1"></div>
      <div class="sv-btns"><button type="button" data-k="0">C = 0,01</button><button type="button" data-k="8">C = 0,667, как в части 12</button><button type="button" data-k="17">C = 100</button></div>
      <div class="sv-metrics">
        <div class="sv-metric"><span>λ = 1/(C·N)</span><strong id="cLam">—</strong></div>
        <div class="sv-metric"><span>ширина полосы</span><strong id="cWidth">—</strong></div>
        <div class="sv-metric"><span>опорных векторов</span><strong id="cSV">—</strong></div>
        <div class="sv-metric"><span>верных ответов</span><strong id="cAcc">—</strong></div>
      </div>
      <p class="sv-note">При C = 0,01 опорных 98 из 150, полоса шириной 3,3. С ростом C полоса сужается и опорных становится меньше. После C ≈ 10 решение перестаёт меняться: штраф на веса становится мал по сравнению с суммой hinge, и прямая останавливается в минимуме самой суммы hinge.</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('cSvg'); if (!svg) return;
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function fmt(v, d) { var s = v.toFixed(d); if (/^-0[.,]?0*$/.test(s)) s = s.slice(1); return s.replace('.', ',').replace('-', '\u2212'); }
  function plane(svg, P, xl, yl) {
    svg.appendChild(el('rect', {x: 0, y: 0, width: P.W, height: P.H, fill: '#FFFFFF'}));
    svg.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    for (var i = Math.ceil(P.xmin); i <= P.xmax; i++) { svg.appendChild(el('line', {x1: P.sx(i), y1: P.t, x2: P.sx(i), y2: P.b, stroke: '#F0EEE8'})); svg.appendChild(el('text', {x: P.sx(i), y: P.b + 16, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle'}, String(i).replace('-', '\u2212'))); }
    for (var j = Math.ceil(P.ymin * 2) / 2; j <= P.ymax; j += P.ystep) { svg.appendChild(el('line', {x1: P.l, y1: P.sy(j), x2: P.r, y2: P.sy(j), stroke: '#F0EEE8'})); svg.appendChild(el('text', {x: P.l - 6, y: P.sy(j) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end'}, fmt(j, P.ystep < 1 ? 1 : 0))); }
    if (xl) svg.appendChild(el('text', {x: P.r, y: P.b + 32, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end'}, xl));
    if (yl) svg.appendChild(el('text', {x: P.l, y: P.t - 8, 'font-size': 12, fill: '#5E5850'}, yl));
  }
  function mkP(W, H, l, r, t, b, xmin, xmax, ymin, ymax, ystep) {
    var P = {W: W, H: H, l: l, r: r, t: t, b: b, xmin: xmin, xmax: xmax, ymin: ymin, ymax: ymax, ystep: ystep};
    P.sx = function (v) { return l + (v - xmin) / (xmax - xmin) * (r - l); };
    P.sy = function (v) { return b - (v - ymin) / (ymax - ymin) * (b - t); };
    return P;
  }
  function seg(P, w, b, c) {
    var pts = [], xs = [P.xmin, P.xmax], ys = [P.ymin, P.ymax];
    if (Math.abs(w[1]) > 1e-9) xs.forEach(function (x) { var y = (c - b - w[0] * x) / w[1]; if (y >= P.ymin - 1e-9 && y <= P.ymax + 1e-9) pts.push([x, y]); });
    if (Math.abs(w[0]) > 1e-9) ys.forEach(function (y) { var x = (c - b - w[1] * y) / w[0]; if (x >= P.xmin - 1e-9 && x <= P.xmax + 1e-9) pts.push([x, y]); });
    return pts.length >= 2 ? [pts[0], pts[pts.length - 1]] : null;
  }
  function band(svg, P, w, b, cid) {
    var big = 60, n = Math.hypot(w[0], w[1]); if (n < 1e-9) return;
    var d = [-w[1] / n, w[0] / n];
    function p0(c) { return [w[0] * (c - b) / (n * n), w[1] * (c - b) / (n * n)]; }
    var a = p0(-1), c = p0(1);
    var q = [[a[0] - big * d[0], a[1] - big * d[1]], [a[0] + big * d[0], a[1] + big * d[1]], [c[0] + big * d[0], c[1] + big * d[1]], [c[0] - big * d[0], c[1] - big * d[1]]];
    svg.appendChild(el('polygon', {points: q.map(function (p) { return P.sx(p[0]) + ',' + P.sy(p[1]); }).join(' '), fill: '#F3E8B8', 'fill-opacity': 0.7, 'clip-path': 'url(#' + cid + ')'}));
    [-1, 1, 0].forEach(function (cc) {
      var s = seg(P, w, b, cc); if (!s) return;
      svg.appendChild(el('line', {x1: P.sx(s[0][0]), y1: P.sy(s[0][1]), x2: P.sx(s[1][0]), y2: P.sy(s[1][1]), stroke: cc === 0 ? '#111111' : '#8F7406', 'stroke-width': cc === 0 ? 2.6 : 1.8, 'stroke-dasharray': cc === 0 ? '' : '6 4'}));
    });
  }
  function clip(svg, P, cid) {
    var d = el('defs'), c = el('clipPath', {id: cid}); c.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t})); d.appendChild(c); svg.appendChild(d);
  }
  function dot(svg, P, p, y, r, label) {
    svg.appendChild(el('circle', {cx: P.sx(p[0]), cy: P.sy(p[1]), r: r, fill: y > 0 ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.3}));
    if (label) svg.appendChild(el('text', {x: P.sx(p[0]), y: P.sy(p[1]) + 4, 'font-size': 10.5, fill: '#FFFFFF', 'text-anchor': 'middle', 'font-weight': 700}, label));
  }
  function ring(svg, P, p, r) { svg.appendChild(el('circle', {cx: P.sx(p[0]), cy: P.sy(p[1]), r: r, fill: 'none', stroke: '#3576C0', 'stroke-width': 2, 'stroke-dasharray': '3 2'})); }
  var X = [[2.0, 0.5], [4.0, 0.2], [3.0, 1.0], [2.0, 0.9], [2.2, 0.3], [5.3, 0.3], [0.6, 0.7], [5.0, 0.1], [4.9, 0.3], [3.1, 0.9], [2.2, 0.6], [2.1, 0.7], [2.0, 0.5], [3.0, 0.2], [3.3, 0.4], [3.6, 0.5], [6.0, 0.4], [4.9, 0.4], [4.0, 0.5], [5.9, 0.8], [1.8, 0.3], [1.5, 1.0], [3.9, 0.5], [0.8, 0.9], [0.8, 1.0], [3.4, 1.3], [3.1, 0.9], [5.6, 0.9], [4.0, 1.3], [3.4, 0.1], [3.3, 0.2], [1.9, 0.9], [0.7, 0.1], [1.6, 0.5], [4.3, 0.5], [1.7, 0.1], [2.6, 0.2], [0.6, 0.7], [5.1, 0.7], [1.4, 0.3], [2.0, 0.3], [5.4, 0.3], [3.4, 0.7], [5.2, 0.2], [4.1, 0.5], [4.6, 0.1], [1.1, 0.9], [3.5, 0.6], [3.3, 1.1], [5.3, 0.1], [2.6, 0.1], [3.8, 0.3], [0.9, 1.2], [2.7, 0.2], [2.3, 1.1], [1.4, 0.5], [5.0, 0.5], [2.6, 0.8], [5.9, 0.2], [3.8, 0.3], [3.9, 0.2], [4.0, 0.5], [4.3, 1.5], [1.4, 0.4], [3.0, 0.7], [1.9, 0.6], [2.8, 0.6], [1.1, 0.4], [5.8, 1.1], [1.8, 0.5], [4.2, 0.3], [2.2, 1.0], [5.3, 0.8], [4.2, 0.6], [1.3, 0.4], [5.2, 1.3], [5.7, 0.5], [5.5, 0.3], [3.7, 0.7], [1.4, 0.4], [1.6, 0.5], [5.6, 0.4], [3.6, 0.4], [1.6, 0.1], [5.4, 0.3], [4.1, 0.3], [3.7, 0.4], [2.6, 0.6], [2.8, 0.2], [1.9, 1.6], [0.8, 0.4], [5.3, 0.7], [3.1, 0.2], [3.6, 0.2], [2.3, 1.3], [4.7, 0.8], [0.7, 0.5], [2.6, 0.2], [0.8, 1.3], [1.3, 0.2], [5.8, 0.4], [4.2, 0.4], [2.9, 0.6], [3.4, 0.5], [5.3, 0.5], [2.5, 1.6], [3.8, 0.5], [4.3, 0.7], [2.5, 0.1], [3.4, 0.8], [4.7, 0.1], [5.5, 0.3], [1.4, 1.6], [5.6, 0.3], [0.6, 0.5], [4.7, 0.2], [5.0, 0.2], [1.3, 1.0], [2.9, 0.4], [5.0, 0.5], [0.7, 0.4], [4.0, 0.1], [4.9, 0.5], [3.4, 1.0], [4.5, 0.3], [1.8, 0.7], [1.7, 1.0], [2.6, 0.2], [1.6, 0.9], [2.5, 0.1], [5.7, 0.8], [3.7, 0.4], [2.4, 0.2], [2.1, 0.5], [5.7, 0.3], [3.0, 0.1], [5.9, 1.0], [3.4, 1.0], [3.4, 0.2], [5.4, 0.4], [4.6, 0.3], [3.7, 0.4], [2.9, 0.2], [5.3, 0.9], [2.8, 0.5], [5.6, 0.2], [1.0, 0.3], [2.9, 0.3], [3.4, 0.4], [5.7, 0.8]], Y = [-1, 1, -1, 1, -1, 1, -1, 1, 1, -1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, -1, 1, -1, -1, -1, -1, 1, 1, 1, -1, -1, -1, -1, 1, -1, -1, -1, 1, -1, -1, 1, 1, 1, 1, 1, -1, 1, -1, 1, 1, 1, -1, -1, -1, -1, 1, -1, 1, 1, 1, 1, 1, -1, 1, -1, -1, -1, 1, -1, 1, -1, 1, 1, -1, 1, 1, 1, 1, -1, -1, 1, -1, -1, 1, 1, 1, -1, 1, -1, -1, 1, 1, 1, -1, 1, -1, 1, -1, 1, 1, 1, -1, 1, 1, -1, 1, 1, 1, -1, 1, 1, -1, 1, -1, 1, 1, -1, -1, 1, -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, 1, 1, -1, -1, 1, 1, 1, -1, 1, 1, 1, 1, -1, 1, 1, 1, -1, 1, 1, 1], R = [{"C": 0.01, "w": [0.593, -0.1078], "b": -1.7763, "sv": [0, 2, 4, 9, 10, 11, 14, 20, 21, 25, 26, 30, 31, 33, 35, 36, 39, 40, 48, 53, 54, 55, 57, 63, 65, 66, 69, 71, 79, 80, 82, 83, 87, 89, 94, 102, 105, 109, 118, 123, 125, 126, 127, 128, 129, 132, 133, 137, 142, 1, 3, 12, 13, 15, 18, 22, 28, 29, 34, 42, 44, 45, 47, 50, 51, 59, 60, 61, 62, 64, 70, 73, 78, 85, 86, 88, 92, 93, 95, 97, 99, 101, 103, 106, 107, 108, 110, 115, 121, 124, 131, 135, 138, 140, 141, 144, 147, 148], "width": 3.3183, "acc": 0.8667}, {"C": 0.0178, "w": [0.7378, -0.1636], "b": -2.0905, "sv": [0, 2, 4, 9, 10, 11, 14, 20, 25, 26, 30, 31, 33, 35, 36, 40, 48, 53, 54, 57, 65, 66, 69, 71, 80, 82, 83, 87, 89, 94, 102, 105, 109, 118, 123, 125, 126, 127, 129, 132, 133, 137, 142, 1, 3, 12, 13, 15, 18, 22, 28, 29, 34, 42, 44, 47, 50, 51, 59, 60, 61, 62, 64, 70, 73, 78, 85, 86, 88, 92, 93, 97, 99, 101, 103, 106, 107, 108, 121, 131, 135, 138, 141, 144, 147, 148], "width": 2.6466, "acc": 0.8667}, {"C": 0.0316, "w": [0.85, -0.2433], "b": -2.386, "sv": [0, 2, 4, 9, 10, 11, 14, 20, 25, 26, 30, 31, 35, 36, 40, 48, 53, 54, 57, 65, 66, 69, 71, 82, 87, 94, 102, 105, 109, 118, 123, 127, 129, 132, 133, 137, 142, 1, 3, 12, 13, 15, 18, 22, 28, 29, 42, 44, 47, 50, 51, 59, 60, 61, 62, 64, 78, 86, 88, 92, 93, 97, 99, 103, 106, 108, 121, 131, 135, 138, 141, 144, 147, 148], "width": 2.262, "acc": 0.8667}, {"C": 0.0562, "w": [0.9435, -0.3781], "b": -2.5848, "sv": [0, 2, 4, 9, 10, 11, 14, 20, 25, 26, 30, 36, 40, 48, 53, 54, 57, 66, 71, 82, 87, 94, 102, 105, 109, 118, 123, 127, 129, 132, 133, 137, 142, 3, 12, 13, 15, 18, 22, 28, 29, 42, 47, 50, 51, 59, 61, 62, 64, 78, 86, 88, 92, 93, 97, 99, 103, 106, 108, 131, 135, 138, 141, 144, 147, 148], "width": 1.9677, "acc": 0.8733}, {"C": 0.1, "w": [1.0577, -0.4805], "b": -2.8752, "sv": [0, 2, 4, 9, 10, 11, 14, 25, 26, 30, 36, 40, 48, 53, 54, 57, 66, 82, 87, 102, 105, 109, 118, 123, 127, 129, 132, 133, 137, 142, 3, 12, 13, 15, 28, 29, 42, 47, 50, 59, 62, 64, 78, 86, 88, 92, 93, 97, 99, 103, 106, 108, 131, 135, 138, 141, 144, 147, 148], "width": 1.7215, "acc": 0.88}, {"C": 0.1778, "w": [1.1359, -0.6116], "b": -2.9665, "sv": [0, 2, 4, 9, 10, 14, 25, 26, 30, 36, 40, 48, 53, 57, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 133, 137, 142, 3, 12, 13, 15, 28, 29, 42, 47, 50, 62, 64, 78, 86, 88, 92, 93, 97, 99, 103, 108, 131, 135, 138, 141, 144, 147, 148], "width": 1.5503, "acc": 0.8733}, {"C": 0.3162, "w": [1.2211, -0.8416], "b": -3.1815, "sv": [2, 4, 9, 10, 14, 25, 26, 30, 36, 40, 48, 53, 57, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 29, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 131, 135, 138, 141, 144, 147, 148], "width": 1.3486, "acc": 0.8933}, {"C": 0.5623, "w": [1.2523, -1.2891], "b": -3.1179, "sv": [2, 4, 9, 14, 25, 26, 30, 36, 40, 48, 53, 57, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 106, 108, 135, 138, 141, 144, 147, 148], "width": 1.1128, "acc": 0.9133}, {"C": 0.6667, "w": [1.2902, -1.5059], "b": -3.1497, "sv": [2, 4, 9, 14, 25, 26, 30, 36, 48, 53, 57, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 106, 108, 135, 138, 144, 147, 148], "width": 1.0086, "acc": 0.9133}, {"C": 1.0, "w": [1.3047, -1.7424], "b": -3.087, "sv": [2, 4, 9, 14, 25, 26, 30, 36, 40, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 106, 108, 135, 138, 144, 147, 148], "width": 0.9188, "acc": 0.9067}, {"C": 1.7783, "w": [1.363, -1.8174], "b": -3.2714, "sv": [2, 4, 9, 14, 25, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 106, 108, 135, 144, 147, 148], "width": 0.8804, "acc": 0.9067}, {"C": 3.1623, "w": [1.5773, -2.1057], "b": -3.6258, "sv": [2, 4, 9, 14, 25, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.7602, "acc": 0.8867}, {"C": 5.6234, "w": [1.687, -2.2494], "b": -3.9486, "sv": [4, 9, 14, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 15, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.7113, "acc": 0.9}, {"C": 10.0, "w": [1.8293, -2.5366], "b": -4.2342, "sv": [4, 9, 14, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.6395, "acc": 0.8933}, {"C": 17.7828, "w": [1.818, -2.5457], "b": -4.1993, "sv": [4, 9, 14, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.6393, "acc": 0.8933}, {"C": 31.6228, "w": [1.8183, -2.5455], "b": -4.2005, "sv": [4, 9, 14, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.6393, "acc": 0.8933}, {"C": 56.2341, "w": [1.8177, -2.5445], "b": -4.1992, "sv": [4, 9, 14, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.6396, "acc": 0.8933}, {"C": 100.0, "w": [1.818, -2.5447], "b": -4.1999, "sv": [4, 9, 14, 26, 30, 36, 48, 53, 66, 82, 87, 102, 109, 118, 123, 127, 129, 132, 137, 142, 3, 12, 13, 28, 42, 47, 50, 62, 64, 78, 88, 92, 97, 99, 103, 108, 135, 144, 147, 148], "width": 0.6395, "acc": 0.8933}];
  var P = mkP(640, 254, 46, 626, 30, 211.25, 0.5, 6.1, -0.1, 1.65, 0.5);
  var S = document.getElementById('cK');
  function draw() {
    var r = R[+S.value];
    document.getElementById('cKOut').textContent = fmt(r.C, r.C < 0.1 ? 3 : (r.C < 10 ? 2 : 0));
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    plane(svg, P, 'часы, десятки', 'пропуски, десятки'); clip(svg, P, 'cClip');
    band(svg, P, r.w, r.b, 'cClip');
    var ok = 0;
    X.forEach(function (p, i) { dot(svg, P, p, Y[i], 4.6); if (Y[i] * (r.w[0] * p[0] + r.w[1] * p[1] + r.b) > 0) ok++; });
    r.sv.forEach(function (i) { ring(svg, P, X[i], 7.5); });
    document.getElementById('cLam').textContent = fmt(1 / (r.C * X.length), 4);
    document.getElementById('cWidth').textContent = fmt(r.width, 3);
    document.getElementById('cSV').textContent = r.sv.length + ' из 150';
    document.getElementById('cAcc').textContent = ok + ' из 150';
  }
  S.addEventListener('input', draw);
  document.querySelectorAll('#cLive [data-k]').forEach(function (bt) { bt.addEventListener('click', function () { S.value = bt.dataset.k; draw(); }); });
  draw();
})();
</script>

<p>
  На всех 150 студентах то же самое видно в виджете. При <span class="math-inline" data-tex="C = 0{,}667"></span>, то есть <span class="math-inline" data-tex="\lambda = 0{,}01"></span> из части 12, опорных векторов 46,
  ширина полосы 1,009, верных ответов 137. При <span class="math-inline" data-tex="C = 0{,}01"></span> опорных 98, полоса шириной 3,32, верных 130.
  При <span class="math-inline" data-tex="C"></span> от 10 и выше решение замирает: ширина 0,64, опорных 40, верных 134.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> решение метода опорных векторов зависит только от студентов на краях полосы и внутри неё. Параметр <span class="math-inline" data-tex="C = 1/(\lambda N)"></span>
  задаёт цену нарушений: большое <span class="math-inline" data-tex="C"></span> сужает полосу под отдельных студентов, маленькое <span class="math-inline" data-tex="C"></span> расширяет её и делает опорными большую часть данных.
</div>

---


## Часть 14. Двойственная задача и ядра

<p>
  До сих пор граница была прямой. Если классы разделяются кривой, прямая не поможет, сколько её ни поворачивай. Метод опорных векторов
  справляется с этим без изменения алгоритма, через ядра. Чтобы увидеть, откуда они берутся, нужна двойственная задача.
  Начнём с наблюдения на двенадцати студентах.
</p>


### Считаем руками: веса по трём опорным векторам

<p>Если известно, кто опорный, решение находится из системы уравнений: у каждого опорного вектора отступ равен ровно 1, то есть <span class="math-inline" data-tex="\mathbf w\cdot\mathbf x + b = y"></span>.</p>
<div class="worked-example">
<div class="worked-label">Студенты 5, 6, 7</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">студент 5</div><div class="math-display worked-trace-math" data-tex="2{,}4w_1 + 0{,}2w_2 + b = -1"></div><div class="worked-trace-note"><span class="math-inline" data-tex="(2{,}4;\ 0{,}2)"></span>, не сдал</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">студент 6</div><div class="math-display worked-trace-math" data-tex="3{,}2w_1 + 0{,}1w_2 + b = +1"></div><div class="worked-trace-note"><span class="math-inline" data-tex="(3{,}2;\ 0{,}1)"></span>, сдал</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">студент 7</div><div class="math-display worked-trace-math" data-tex="3{,}2w_1 + 0{,}6w_2 + b = -1"></div><div class="worked-trace-note"><span class="math-inline" data-tex="(3{,}2;\ 0{,}6)"></span>, не сдал</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">6 минус 7</div><div class="math-display worked-trace-math" data-tex="-0{,}5w_2 = 2 \ \Rightarrow\ w_2 = -4"></div><div class="worked-trace-note"><span class="math-inline" data-tex="w_1"></span> и <span class="math-inline" data-tex="b"></span> сократились</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">6 минус 5</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}&amp;0{,}8w_1 - 0{,}1w_2 = 2\\ &amp;0{,}8w_1 + 0{,}4 = 2 \ \Rightarrow\ w_1 = 2\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сдвиг</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}b &amp;= 1 - 3{,}2\cdot 2 - 0{,}1\cdot(-4)\\ &amp;= 1 - 6{,}4 + 0{,}4 = -5\end{aligned}"></div><div class="worked-trace-note">из уравнения студента 6</div></div>
</div>
<p class="worked-reading">Получилось <span class="math-inline" data-tex="\mathbf w = (2;\ -4)"></span>, <span class="math-inline" data-tex="b = -5"></span>, как у sklearn. Но откуда заранее знать, кто опорный? Это и решает двойственная задача.</p>
</div>

<div class="callout-blue">
<p><b>Справка: множители Лагранжа.</b></p>
<p>Как искать минимум функции при ограничениях? Каждое ограничение <span class="math-inline" data-tex="c_n \ge 0"></span> умножают на свой множитель <span class="math-inline" data-tex="\alpha_n \ge 0"></span> и вычитают из функции. В точке решения производные этой суммы по исходным переменным равны нулю, и у каждого ограничения выполнено одно из двух: либо оно не натянуто (<span class="math-inline" data-tex="c_n > 0"></span>) и тогда <span class="math-inline" data-tex="\alpha_n = 0"></span>, либо натянуто (<span class="math-inline" data-tex="c_n = 0"></span>) и <span class="math-inline" data-tex="\alpha_n"></span> может быть больше нуля. Это условие называют дополняющей нежёсткостью, и в SVM оно означает: <span class="math-inline" data-tex="\alpha_n > 0"></span> только у опорных векторов.</p>
</div>
### Двойственная задача

<p>Задача жёсткого зазора из части 2: минимизировать <span class="math-inline" data-tex="\tfrac12\lVert\mathbf w\rVert^2"></span> при <span class="math-inline" data-tex="y_n(\mathbf w\cdot\mathbf x_n + b) - 1 \ge 0"></span>. Составим функцию Лагранжа:</p>

<div class="math-display" data-tex="\mathcal L(\mathbf w, b, \boldsymbol\alpha) = \tfrac12\lVert\mathbf w\rVert^2 - \sum_{n=1}^{N}\alpha_n\bigl[y_n(\mathbf w\cdot\mathbf x_n + b) - 1\bigr],\qquad \alpha_n \ge 0"></div>

<p>Приравняем к нулю производные по <span class="math-inline" data-tex="\mathbf w"></span> и по <span class="math-inline" data-tex="b"></span>:</p>

<div class="math-display" data-tex="\frac{\partial\mathcal L}{\partial\mathbf w} = \mathbf w - \sum_n \alpha_n y_n\mathbf x_n = 0 \ \Rightarrow\ \mathbf w = \sum_n \alpha_n y_n \mathbf x_n,\qquad \frac{\partial\mathcal L}{\partial b} = -\sum_n\alpha_n y_n = 0"></div>

<p>Первое равенство говорит, что веса это взвешенная сумма студентов. Подставим его обратно в <span class="math-inline" data-tex="\mathcal L"></span>. Слагаемое с <span class="math-inline" data-tex="b"></span> исчезает из-за второго равенства, '
'а <span class="math-inline" data-tex="\lVert\mathbf w\rVert^2 = \mathbf w\cdot\mathbf w = \sum_i\sum_j \alpha_i\alpha_j y_i y_j\,\mathbf x_i\cdot\mathbf x_j"></span>. Остаётся функция одних <span class="math-inline" data-tex="\alpha"></span>:</p>

<div class="math-display" data-tex="W(\boldsymbol\alpha) = \sum_n \alpha_n - \frac12\sum_i\sum_j \alpha_i\alpha_j\,y_iy_j\,(\mathbf x_i\cdot\mathbf x_j) \ \to\ \max,\qquad \alpha_n \ge 0,\quad \sum_n\alpha_n y_n = 0"></div>

<p>Это и есть двойственная задача. Её решают специальные алгоритмы (в sklearn libsvm), и у двенадцати студентов ненулевые <span class="math-inline" data-tex="\alpha"></span> получаются только у трёх: '
'<span class="math-inline" data-tex="\alpha_5 = 2{,}5"></span>, <span class="math-inline" data-tex="\alpha_6 = 10"></span>, <span class="math-inline" data-tex="\alpha_7 = 7{,}5"></span>. Проверим их руками.</p>
<div class="worked-example">
<div class="worked-label">Проверка α</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">баланс</div><div class="math-display worked-trace-math" data-tex="\sum_n \alpha_n y_n = -2{,}5 + 10 - 7{,}5 = 0"></div><div class="worked-trace-note">второе равенство выполнено</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">w₁</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}w_1 &amp;= \textstyle\sum_n \alpha_n y_n x_{n1}\\ &amp;= -2{,}5\cdot 2{,}4 + 10\cdot 3{,}2 - 7{,}5\cdot 3{,}2\\ &amp;= -6 + 32 - 24 = 2\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">w₂</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}w_2 &amp;= \textstyle\sum_n \alpha_n y_n x_{n2}\\ &amp;= -2{,}5\cdot 0{,}2 + 10\cdot 0{,}1 - 7{,}5\cdot 0{,}6\\ &amp;= -0{,}5 + 1 - 4{,}5 = -4\end{aligned}"></div><div class="worked-trace-note">те же веса, что в прямой задаче</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">W(α)</div><div class="math-display worked-trace-math" data-tex="W = \sum_n\alpha_n - \tfrac12\lVert\mathbf w\rVert^2 = 20 - \tfrac12\cdot 20 = 10"></div><div class="worked-trace-note">двойная сумма свернулась в <span class="math-inline" data-tex="\lVert\mathbf w\rVert^2"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">прямая</div><div class="math-display worked-trace-math" data-tex="\tfrac12\lVert\mathbf w\rVert^2 = \tfrac12\cdot 20 = 10"></div><div class="worked-trace-note">значения двух задач совпали</div></div>
</div>
<p class="worked-reading">Совпадение значений прямой и двойственной задач (10 и 10) это признак того, что найден настоящий оптимум.</p>
</div>
<p>Откуда взялись сами числа 2,5; 10 и 7,5: зная опорных студентов, из <span class="math-inline" data-tex="\mathbf w = \sum\alpha_n y_n\mathbf x_n"></span> и <span class="math-inline" data-tex="\sum\alpha_n y_n = 0"></span> получаем три уравнения:</p>
<div class="worked-example">
<div class="worked-label">Три уравнения на α</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">баланс</div><div class="math-display worked-trace-math" data-tex="\alpha_6 = \alpha_5 + \alpha_7"></div><div class="worked-trace-note">сдавший один, несдавших двое</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">по w₁</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}&amp;3{,}2\alpha_6 - 2{,}4\alpha_5 - 3{,}2\alpha_7 = 2\\ &amp;3{,}2(\alpha_5 + \alpha_7) - 2{,}4\alpha_5 - 3{,}2\alpha_7 = 2\\ &amp;0{,}8\alpha_5 = 2\end{aligned}"></div><div class="worked-trace-note"><span class="math-inline" data-tex="\alpha_5 = 2{,}5"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">по w₂</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}&amp;0{,}1\alpha_6 - 0{,}2\alpha_5 - 0{,}6\alpha_7 = -4\\ &amp;-0{,}1\alpha_5 - 0{,}5\alpha_7 = -4\end{aligned}"></div><div class="worked-trace-note"><span class="math-inline" data-tex="-0{,}25 - 0{,}5\alpha_7 = -4"></span>, <span class="math-inline" data-tex="\alpha_7 = 7{,}5"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">итог</div><div class="math-display worked-trace-math" data-tex="\alpha_6 = 2{,}5 + 7{,}5 = 10"></div><div class="worked-trace-note">все три положительны, как и требуется</div></div>
</div>
</div>

<p>То же самое в sklearn: <code>dual_coef_</code> хранит произведения <span class="math-inline" data-tex="\alpha_n y_n"></span> опорных векторов, <code>support_vectors_</code> их признаки.</p>


```python
from sklearn.svm import SVC

Xs = np.array([[1.0, 0.3], [1.6, 0.9], [1.8, 0.5], [2.2, 1.2], [2.4, 0.2], [3.2, 0.1],
               [3.2, 0.6], [3.8, 0.0], [4.0, 0.3], [4.4, 0.4], [4.8, 0.7], [5.6, 1.2]])
ys = np.array([-1, -1, -1, -1, -1, 1, -1, 1, 1, 1, 1, 1.0])
svc = SVC(kernel="linear", C=1e6).fit(Xs, ys)  # огромное C: почти жёсткий зазор

print("опорные векторы:", svc.support_ + 1)     # номера студентов с 1
# опорные векторы: [5 7 6]
print("alpha * y:", svc.dual_coef_.round(3))
# alpha * y: [[-2.499 -7.5   10.   ]]
w = svc.dual_coef_ @ svc.support_vectors_       # w = сумма alpha_i y_i x_i
print("w =", w.round(3), " b =", svc.intercept_.round(3))
# w = [[ 2. -4.]]  b = [-4.999]

x_new = np.array([4.0, 0.5])
K = svc.support_vectors_ @ x_new                # скалярные произведения с опорными
print("z =", round((svc.dual_coef_ @ K + svc.intercept_).item(), 3))
# z = 0.999
```


<p>
  Важное следствие: в двойственной задаче и в ответе модели студенты встречаются только через скалярные произведения
  <span class="math-inline" data-tex="\mathbf x_i\cdot\mathbf x_j"></span>. Если заменить их чем-то другим, алгоритм не изменится ни в одной строке. Посмотрим пошагово, что это даёт.
</p>


<div class="stage" id="stageKR" tabindex="0">
  <div class="stage-figure">
<svg id="svmKR" viewBox="0 0 960 416" role="img" aria-label="Подъём точек прямой на параболу: одна горизонтальная прямая делит то, что на прямой делили два порога"><style>#svmKR { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="svmKR-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="svmKR-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="svmKR-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="svmKR-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="svmKR-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="35" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>студенты → <span class="math-inline" data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span class="math-inline" data-tex="\mathbf{w},\ b"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>выход <span class="math-inline" data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>отступ <span class="math-inline" data-tex="m"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>потеря <span class="math-inline" data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="16" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>градиент и шаг</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="64" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">точки одного признака; класс зависит от того, далеко ли точка от нуля</text><g data-key="ax"><rect x="60" y="76" width="450" height="300" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="66.5" y1="330" x2="503.5" y2="330" stroke="#5E5850" stroke-width="1.4"/><line x1="95" y1="326" x2="95" y2="334" stroke="#5E5850" stroke-width="1"/><text x="95" y="350" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">−2</text><line x1="190" y1="326" x2="190" y2="334" stroke="#5E5850" stroke-width="1"/><text x="190" y="350" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">−1</text><line x1="285" y1="326" x2="285" y2="334" stroke="#5E5850" stroke-width="1"/><text x="285" y="350" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="380" y1="326" x2="380" y2="334" stroke="#5E5850" stroke-width="1"/><text x="380" y="350" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="475" y1="326" x2="475" y2="334" stroke="#5E5850" stroke-width="1"/><text x="475" y="350" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><foreignObject x="474.25" y="356" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="x"></div></foreignObject></g><g data-key="yax"><line x1="285" y1="330" x2="285" y2="88" stroke="#5E5850" stroke-width="1.2"/><line x1="281" y1="275" x2="289" y2="275" stroke="#5E5850" stroke-width="1"/><text x="277" y="279" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">1</text><line x1="281" y1="220" x2="289" y2="220" stroke="#5E5850" stroke-width="1"/><text x="277" y="224" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="281" y1="165" x2="289" y2="165" stroke="#5E5850" stroke-width="1"/><text x="277" y="169" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">3</text><line x1="281" y1="110" x2="289" y2="110" stroke="#5E5850" stroke-width="1"/><text x="277" y="114" font-size="11" fill="#5E5850" text-anchor="end" font-weight="400">4</text><foreignObject x="287" y="83.5" width="40" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="x^2"></div></foreignObject><polyline points="85.5,87.45 90.25,98.86 95,110 99.75,120.86 104.5,131.45 109.25,141.76 114,151.8 118.75,161.56 123.5,171.05 128.25,180.26 133,189.2 137.75,197.86 142.5,206.25 147.25,214.36 152,222.2 156.75,229.76 161.5,237.05 166.25,244.06 171,250.8 175.75,257.26 180.5,263.45 185.25,269.36 190,275 194.75,280.36 199.5,285.45 204.25,290.26 209,294.8 213.75,299.06 218.5,303.05 223.25,306.76 228,310.2 232.75,313.36 237.5,316.25 242.25,318.86 247,321.2 251.75,323.26 256.5,325.05 261.25,326.56 266,327.8 270.75,328.76 275.5,329.45 280.25,329.86 285,330 289.75,329.86 294.5,329.45 299.25,328.76 304,327.8 308.75,326.56 313.5,325.05 318.25,323.26 323,321.2 327.75,318.86 332.5,316.25 337.25,313.36 342,310.2 346.75,306.76 351.5,303.05 356.25,299.06 361,294.8 365.75,290.26 370.5,285.45 375.25,280.36 380,275 384.75,269.36 389.5,263.45 394.25,257.26 399,250.8 403.75,244.06 408.5,237.05 413.25,229.76 418,222.2 422.75,214.36 427.5,206.25 432.25,197.86 437,189.2 441.75,180.26 446.5,171.05 451.25,161.56 456,151.8 460.75,141.76 465.5,131.45 470.25,120.86 475,110 479.75,98.86 484.5,87.45" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="4 3"/></g><g data-key="p1d" data-only="1"><circle cx="95" cy="330" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="142.5" cy="330" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="190" cy="330" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="237.5" cy="330" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="285" cy="330" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="332.5" cy="330" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="380" cy="330" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="427.5" cy="330" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="475" cy="330" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/></g><g data-key="p2d"><circle cx="95" cy="110" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="142.5" cy="206.25" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="190" cy="275" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="237.5" cy="316.25" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="285" cy="330" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="332.5" cy="316.25" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="380" cy="275" r="9" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="427.5" cy="206.25" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="475" cy="110" r="9" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><line x1="95" y1="330" x2="95" y2="119" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="142.5" y1="330" x2="142.5" y2="215.25" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="190" y1="330" x2="190" y2="284" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="237.5" y1="330" x2="237.5" y2="325.25" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="285" y1="330" x2="285" y2="339" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="332.5" y1="330" x2="332.5" y2="325.25" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="380" y1="330" x2="380" y2="284" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="427.5" y1="330" x2="427.5" y2="215.25" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/><line x1="475" y1="330" x2="475" y2="119" stroke="#D8D4C8" stroke-width="1" stroke-dasharray="2 3"/></g><g data-key="hline" data-only="1"><rect x="66.5" y="206.25" width="437" height="68.75" fill="#F3E8B8" fill-opacity="0.6"/><line x1="66.5" y1="240.62" x2="503.5" y2="240.62" stroke="#111111" stroke-width="2.4"/><foreignObject x="410.75" y="218.62" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="x^2 = 1{,}625"></div></foreignObject></g><g data-key="thr" data-only="1"><line x1="163.9" y1="304" x2="163.9" y2="338" stroke="#111111" stroke-width="2.4"/><line x1="406.1" y1="304" x2="406.1" y2="338" stroke="#111111" stroke-width="2.4"/><text x="163.9" y="298" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">−1,27</text><text x="406.1" y="298" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">1,27</text></g><g data-key="n1" data-only="1"><rect x="540" y="76" width="380" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="556" y="102" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Один признак, три участка</text><foreignObject x="556" y="114" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>зелёные точки при <span class="math-inline" data-tex="|x| \le 1"></span>, красные дальше</span></div></foreignObject><foreignObject x="556" y="140" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>один порог на прямой делит её надвое:</span></div></foreignObject><foreignObject x="556" y="166" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>слева одно, справа другое</span></div></foreignObject><foreignObject x="556" y="192" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>а здесь красные с обеих сторон</span></div></foreignObject><foreignObject x="556" y="218" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>линейная модель <span class="math-inline" data-tex="z = wx + b"></span></span></div></foreignObject><foreignObject x="556" y="244" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>с такой задачей не справится</span></div></foreignObject><foreignObject x="556" y="270" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>ей нужен один порог, а нужно два</span></div></foreignObject></g><g data-key="n2" data-only="1"><rect x="540" y="76" width="380" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><foreignObject x="556" y="85" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>Добавим признак <span class="math-inline" data-tex="x^2"></span></span></div></foreignObject><foreignObject x="556" y="114" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>каждую точку поднимаем на высоту <span class="math-inline" data-tex="x^2"></span></span></div></foreignObject><foreignObject x="556" y="140" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>теперь у неё два признака: <span class="math-inline" data-tex="(x;\ x^2)"></span></span></div></foreignObject><foreignObject x="556" y="166" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>дальние от нуля точки поднялись выше</span></div></foreignObject><foreignObject x="556" y="192" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>это новое отображение признаков</span></div></foreignObject><foreignObject x="556" y="218" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\varphi(x) = (x;\ x^2)"></span></span></div></foreignObject><foreignObject x="556" y="244" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>модель останется линейной,</span></div></foreignObject><foreignObject x="556" y="270" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>но в новых признаках</span></div></foreignObject></g><g data-key="n3" data-only="1"><rect x="540" y="76" width="380" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="556" y="102" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Прямая в новых признаках</text><foreignObject x="556" y="114" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>обычный линейный SVM на <span class="math-inline" data-tex="(x;\ x^2)"></span>:</span></div></foreignObject><foreignObject x="556" y="140" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\mathbf w = (0;\ -1{,}6)"></span>, <span class="math-inline" data-tex="b = 2{,}6"></span></span></div></foreignObject><foreignObject x="556" y="166" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>вес признака <span class="math-inline" data-tex="x"></span> равен нулю,</span></div></foreignObject><foreignObject x="556" y="192" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>поэтому граница это</span></div></foreignObject><foreignObject x="556" y="218" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>горизонтальная прямая между</span></div></foreignObject><foreignObject x="556" y="244" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>уровнями 1 и 2,25</span></div></foreignObject><foreignObject x="556" y="270" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>опорные: <span class="math-inline" data-tex="x = \pm 1"></span> и <span class="math-inline" data-tex="x = \pm 1{,}5"></span></span></div></foreignObject></g><g data-key="n4" data-only="1"><rect x="540" y="76" width="380" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="556" y="102" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Назад на исходную прямую</text><foreignObject x="556" y="114" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="x^2 = 1{,}625"></span> это два порога:</span></div></foreignObject><foreignObject x="556" y="140" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="x = \pm\sqrt{1{,}625} = \pm 1{,}27"></span></span></div></foreignObject><foreignObject x="556" y="166" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>прямая в новых признаках</span></div></foreignObject><foreignObject x="556" y="192" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>стала двумя порогами в старых</span></div></foreignObject><foreignObject x="556" y="218" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>граница в исходных признаках</span></div></foreignObject><foreignObject x="556" y="244" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>нелинейная, а обучали</span></div></foreignObject><foreignObject x="556" y="270" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>обычный линейный SVM</span></div></foreignObject></g><g data-key="n5" data-only="1"><rect x="540" y="76" width="380" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="556" y="102" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Ядро вместо новых признаков</text><foreignObject x="556" y="114" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>в двойственной задаче точки входят</span></div></foreignObject><foreignObject x="556" y="140" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>только через скалярные произведения</span></div></foreignObject><foreignObject x="556" y="166" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\mathbf x_i\cdot\mathbf x_j"></span></span></div></foreignObject><foreignObject x="556" y="192" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>заменим их функцией <span class="math-inline" data-tex="K(\mathbf x_i, \mathbf x_j)"></span>,</span></div></foreignObject><foreignObject x="556" y="218" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>которая равна <span class="math-inline" data-tex="\varphi(\mathbf x_i)\cdot\varphi(\mathbf x_j)"></span></span></div></foreignObject><foreignObject x="556" y="244" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>тогда новые признаки</span></div></foreignObject><foreignObject x="556" y="270" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>не нужно даже выписывать</span></div></foreignObject></g><g data-key="n6" data-only="1"><rect x="540" y="76" width="380" height="300" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/><text x="556" y="102" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Ядро RBF</text><foreignObject x="556" y="114" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>экспонента от квадрата расстояния</span></div></foreignObject><foreignObject x="556" y="140" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>близкие точки: <span class="math-inline" data-tex="K"></span> около 1</span></div></foreignObject><foreignObject x="556" y="166" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>далёкие точки: <span class="math-inline" data-tex="K"></span> около 0</span></div></foreignObject><foreignObject x="556" y="192" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>ему соответствует бесконечно много</span></div></foreignObject><foreignObject x="556" y="218" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>признаков, но считается оно</span></div></foreignObject><foreignObject x="556" y="244" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>за одну экспоненту</span></div></foreignObject><foreignObject x="556" y="270" width="348" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="\gamma"></span> задаёт, что считать «близко»</span></div></foreignObject></g><foreignObject x="40" y="385" width="880" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>зелёные: класс <span class="math-inline" data-tex="+1"></span> · красные: класс <span class="math-inline" data-tex="-1"></span> · пунктир: парабола <span class="math-inline" data-tex="x^2"></span> · жёлтая полоса: зазор в новых признаках</span></div></foreignObject>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax p1d n1" data-focus="p1d n1">
      <div class="step-kicker">Шаг 1 · одна ось</div>
      <h4>Классы не делятся одним порогом</h4>
      <p>Девять точек с одним признаком <span class="math-inline" data-tex="x"></span> от <span class="math-inline" data-tex="-2"></span> до <span class="math-inline" data-tex="2"></span>. Класс <span class="math-inline" data-tex="+1"></span> у тех, кто ближе к нулю (<span class="math-inline" data-tex="|x| \le 1"></span>), класс <span class="math-inline" data-tex="-1"></span> у дальних.</p><p>Линейная модель с одним признаком проводит один порог: всё слева одного класса, всё справа другого. Здесь красные точки с обеих сторон, и любой порог ошибётся минимум на двух.</p>
    </div>
    <div class="step-panel" data-on="ax yax p2d n2" data-focus="p2d n2">
      <div class="step-kicker">Шаг 2 · новый признак</div>
      <h4>Поднимаем точки на высоту $x^2$</h4>
      <p>Добавим второй признак <span class="math-inline" data-tex="x^2"></span>. Точка <span class="math-inline" data-tex="x = 1{,}5"></span> становится <span class="math-inline" data-tex="(1{,}5;\ 2{,}25)"></span>, точка <span class="math-inline" data-tex="x = -1"></span> становится <span class="math-inline" data-tex="(-1;\ 1)"></span>.</p><p>Близкие к нулю точки остались внизу параболы, дальние поднялись. Теперь классы различаются по высоте.</p>
    </div>
    <div class="step-panel" data-on="ax yax p2d hline n3" data-focus="hline n3">
      <div class="step-kicker">Шаг 3 · линейный SVM</div>
      <h4>В новых признаках хватает прямой</h4>
      <p>Обучим обычный линейный SVM на двух признаках <span class="math-inline" data-tex="(x;\ x^2)"></span>. Он находит горизонтальную прямую посередине между уровнем 1 (зелёные <span class="math-inline" data-tex="x = \pm1"></span>) и уровнем 2,25 (красные <span class="math-inline" data-tex="x = \pm 1{,}5"></span>):<div class="math-display" data-tex="z = 0\cdot x - 1{,}6\,x^2 + 2{,}6 = 0 \quad\Rightarrow\quad x^2 = \frac{2{,}6}{1{,}6} = 1{,}625"></div></p><p>Проверка: <span class="math-inline" data-tex="1{,}625"></span> ровно посередине между <span class="math-inline" data-tex="1"></span> и <span class="math-inline" data-tex="2{,}25"></span>.</p>
    </div>
    <div class="step-panel" data-on="ax p1d thr n4" data-focus="thr n4">
      <div class="step-kicker">Шаг 4 · обратно</div>
      <h4>Прямая наверху это два порога внизу</h4>
      <p>Условие <span class="math-inline" data-tex="x^2 &lt; 1{,}625"></span> на исходной оси означает <span class="math-inline" data-tex="-1{,}27 &lt; x &lt; 1{,}27"></span>. Граница превратилась в два порога, и классы разделены без ошибок.</p><p>Модель осталась линейной по признакам <span class="math-inline" data-tex="\varphi(x) = (x;\ x^2)"></span>, но по исходному <span class="math-inline" data-tex="x"></span> граница нелинейная. Весь метод ядер построен на этом приёме.</p>
    </div>
    <div class="step-panel" data-on="ax yax p2d hline n5" data-focus="n5">
      <div class="step-kicker">Шаг 5 · ядро</div>
      <h4>Произведения вместо признаков</h4>
      <p>Новых признаков бывает очень много: для всех попарных произведений сотни признаков их уже тысячи. Но в двойственной задаче (вывод ниже) студенты встречаются только парами, через скалярные произведения <span class="math-inline" data-tex="\mathbf x_i\cdot\mathbf x_j"></span>.</p><p>Функцию, которая сразу выдаёт <span class="math-inline" data-tex="\varphi(\mathbf x_i)\cdot\varphi(\mathbf x_j)"></span> по исходным <span class="math-inline" data-tex="\mathbf x_i"></span> и <span class="math-inline" data-tex="\mathbf x_j"></span>, называют <b>ядром</b>. С ним новые признаки вообще не выписываются.</p>
    </div>
    <div class="step-panel" data-on="ax yax p2d hline n6" data-focus="n6">
      <div class="step-kicker">Шаг 6 · RBF</div>
      <h4>Ядро, похожее на близость</h4>
      <p>Самое популярное ядро в SVM:<div class="math-display" data-tex="K(\mathbf a, \mathbf c) = \exp\bigl(-\gamma\lVert\mathbf a - \mathbf c\rVert^2\bigr)"></div>Оно равно 1 для совпадающих точек и падает к нулю с расстоянием. Ответ модели становится взвешенной суммой близостей нового объекта к опорным векторам.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

### Считаем руками: ответ через скалярные произведения

<p>Подставим <span class="math-inline" data-tex="\mathbf w = \sum\alpha_n y_n\mathbf x_n"></span> в <span class="math-inline" data-tex="z = \mathbf w\cdot\mathbf x + b"></span>. Новый студент <span class="math-inline" data-tex="\mathbf x = (4{,}0;\ 0{,}5)"></span> встречается только в скалярных произведениях с опорными векторами:</p><div class="math-display" data-tex="z(\mathbf x) = \sum_n \alpha_n y_n\,(\mathbf x_n\cdot\mathbf x) + b"></div>
<div class="worked-example">
<div class="worked-label">Новый студент (4,0; 0,5)</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">с 5</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\mathbf x_5\cdot\mathbf x &amp;= 2{,}4\cdot 4{,}0 + 0{,}2\cdot 0{,}5\\ &amp;= 9{,}6 + 0{,}1 = 9{,}7\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">с 6</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\mathbf x_6\cdot\mathbf x &amp;= 3{,}2\cdot 4{,}0 + 0{,}1\cdot 0{,}5\\ &amp;= 12{,}8 + 0{,}05 = 12{,}85\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">с 7</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\mathbf x_7\cdot\mathbf x &amp;= 3{,}2\cdot 4{,}0 + 0{,}6\cdot 0{,}5\\ &amp;= 12{,}8 + 0{,}3 = 13{,}1\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сумма</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}z &amp;= -2{,}5\cdot 9{,}7 + 10\cdot 12{,}85 - 7{,}5\cdot 13{,}1 - 5\\ &amp;= -24{,}25 + 128{,}5 - 98{,}25 - 5\\ &amp;= 1\end{aligned}"></div><div class="worked-trace-note">знаки <span class="math-inline" data-tex="y_n"></span> уже внутри: <span class="math-inline" data-tex="-"></span> у несдавших</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">напрямую</div><div class="math-display worked-trace-math" data-tex="z = 2\cdot 4{,}0 - 4\cdot 0{,}5 - 5 = 1"></div><div class="worked-trace-note">то же число через веса</div></div>
</div>
<p class="worked-reading">Ответ 1: студент лежит ровно на краю полосы со стороны сдавших. Веса не понадобились: хватило трёх скалярных произведений.</p>
</div>
### Считаем руками: ядро вместо новых признаков

<p>Возьмём отображение <span class="math-inline" data-tex="\varphi(\mathbf x) = (x_1^2;\ \sqrt2\,x_1x_2;\ x_2^2)"></span>: три новых признака из двух старых. Сравним скалярное произведение в новых признаках с квадратом обычного для <span class="math-inline" data-tex="\mathbf a = (1;\ 2)"></span> и <span class="math-inline" data-tex="\mathbf c = (3;\ 1)"></span>.</p>
<div class="worked-example">
<div class="worked-label">Полиномиальное ядро</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">φ(a)</div><div class="math-display worked-trace-math" data-tex="\varphi(\mathbf a) = (1^2;\ \sqrt2\cdot 1\cdot 2;\ 2^2) = (1;\ 2\sqrt2;\ 4)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">φ(c)</div><div class="math-display worked-trace-math" data-tex="\varphi(\mathbf c) = (3^2;\ \sqrt2\cdot 3\cdot 1;\ 1^2) = (9;\ 3\sqrt2;\ 1)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">в новых</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\varphi(\mathbf a)\cdot\varphi(\mathbf c) &amp;= 1\cdot 9 + 2\sqrt2\cdot 3\sqrt2 + 4\cdot 1\\ &amp;= 9 + 12 + 4 = 25\end{aligned}"></div><div class="worked-trace-note">три умножения в трёхмерном пространстве</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">ядро</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}K(\mathbf a, \mathbf c) &amp;= (\mathbf a\cdot\mathbf c)^2\\ &amp;= (1\cdot 3 + 2\cdot 1)^2 = 5^2 = 25\end{aligned}"></div><div class="worked-trace-note">два умножения и квадрат в исходном</div></div>
</div>
<p class="worked-reading">Числа совпали. Ядро <span class="math-inline" data-tex="(\mathbf a\cdot\mathbf c)^2"></span> считает скалярное произведение в пространстве всех попарных произведений признаков, ни разу его не выписав.</p>
</div>
<div class="callout-blue">
<p><b>Справка: экспонента.</b></p>
<p><span class="math-inline" data-tex="e^{t}"></span> при <span class="math-inline" data-tex="t = 0"></span> равна 1, при отрицательных <span class="math-inline" data-tex="t"></span> быстро падает к нулю: <span class="math-inline" data-tex="e^{-1} \approx 0{,}368"></span>, <span class="math-inline" data-tex="e^{-2} \approx 0{,}135"></span>, <span class="math-inline" data-tex="e^{-4} \approx 0{,}018"></span>. Поэтому <span class="math-inline" data-tex="e^{-\gamma d^2}"></span> ведёт себя как «близость»: 1 при нулевом расстоянии и почти 0 вдали.</p>
</div>
### Считаем руками: ядро RBF

<p>Две точки из виджета ниже: <span class="math-inline" data-tex="\mathbf a = (0{,}54;\ 0{,}32)"></span> из центра и <span class="math-inline" data-tex="\mathbf c = (-1{,}45;\ 0{,}70)"></span> с кольца.</p>
<div class="worked-example">
<div class="worked-label">RBF для одной пары</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="K(\mathbf a, \mathbf c) = \exp\bigl(-\gamma\lVert\mathbf a - \mathbf c\rVert^2\bigr)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">квадрат расстояния</div><div class="math-display worked-trace-math" data-tex="\begin{aligned}\lVert\mathbf a - \mathbf c\rVert^2 &amp;= (0{,}54 + 1{,}45)^2 + (0{,}32 - 0{,}70)^2\\ &amp;= 1{,}99^2 + 0{,}38^2\\ &amp;= 3{,}9601 + 0{,}1444 = 4{,}1045\end{aligned}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">γ = 1</div><div class="math-display worked-trace-math" data-tex="K = e^{-4{,}1045} = 0{,}0165"></div><div class="worked-trace-note">точки почти не влияют друг на друга</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">γ = 0,3</div><div class="math-display worked-trace-math" data-tex="K = e^{-0{,}3\cdot 4{,}1045} = e^{-1{,}2314} = 0{,}2919"></div><div class="worked-trace-note">при малом γ «близко» значит дальше</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">a с собой</div><div class="math-display worked-trace-math" data-tex="K(\mathbf a, \mathbf a) = e^{0} = 1"></div><div class="worked-trace-note">максимум ядра</div></div>
</div>
<p class="worked-reading">Чем больше γ, тем быстрее близость падает с расстоянием, и тем более извилистой может быть граница: каждая точка влияет только на свою окрестность.</p>
</div>

<p>
  С ядром формула ответа остаётся той же, только скалярное произведение заменено на <span class="math-inline" data-tex="K"></span>:
</p>

<div class="math-display" data-tex="z(\mathbf x) = \sum_{n\,\in\,\text{опорные}} \alpha_n y_n\,K(\mathbf x_n, \mathbf x) + b"></div>

<p>
  В двойственной задаче <span class="math-inline" data-tex="\mathbf x_i\cdot\mathbf x_j"></span> тоже заменяется на <span class="math-inline" data-tex="K(\mathbf x_i, \mathbf x_j)"></span>, а для мягкого зазора к условиям добавляется
  <span class="math-inline" data-tex="\alpha_n \le C"></span>. Других изменений нет. В sklearn это <code>SVC(kernel="rbf", C=1, gamma=1)</code>.
</p>


<div class="sv-live" id="kerLive">
  <div class="sv-live-head"><strong>Интерактив: ядро RBF на кольце</strong>
    <p>Класс +1 в центре, класс −1 вокруг, плюс два «перепутанных» объекта. Прямая здесь угадывает 57,4 % точек. Фон показывает знак ответа модели, синие кольца опорные векторы.</p></div>
  <div class="sv-live-grid">
    <div class="sv-live-figure"><svg id="kerSvg" viewBox="0 0 420 420" role="img" aria-label="Точки на кольце и граница SVM с ядром RBF"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="kC"><span>параметр <span class="math-inline" data-tex="C"></span></span> <output id="kCOut"></output></label><input id="kC" type="range" min="0" max="3" value="1" step="1"></div>
      <div class="sv-control"><label for="kG"><span>ширина ядра <span class="math-inline" data-tex="\gamma"></span></span> <output id="kGOut"></output></label><input id="kG" type="range" min="0" max="4" value="2" step="1"></div>
      <div class="sv-metrics">
        <div class="sv-metric"><span>опорных векторов</span><strong id="kSV">—</strong></div>
        <div class="sv-metric"><span>верно на обучении</span><strong id="kAcc">—</strong></div>
      </div>
      <p class="sv-note">Ответ модели: <span class="math-inline" data-tex="z(\mathbf x) = \sum_i \alpha_i y_i\,e^{-\gamma\lVert\mathbf x_i - \mathbf x\rVert^2} + b"></span>, сумма только по опорным векторам. Маленькое γ даёт плавную границу, большое обводит каждую точку отдельно и при большом C подгоняется под оба перепутанных объекта.</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('kerSvg'); if (!svg) return;
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function fmt(v, d) { var s = v.toFixed(d); if (/^-0[.,]?0*$/.test(s)) s = s.slice(1); return s.replace('.', ',').replace('-', '\u2212'); }
  function plane(svg, P, xl, yl) {
    svg.appendChild(el('rect', {x: 0, y: 0, width: P.W, height: P.H, fill: '#FFFFFF'}));
    svg.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    for (var i = Math.ceil(P.xmin); i <= P.xmax; i++) { svg.appendChild(el('line', {x1: P.sx(i), y1: P.t, x2: P.sx(i), y2: P.b, stroke: '#F0EEE8'})); svg.appendChild(el('text', {x: P.sx(i), y: P.b + 16, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle'}, String(i).replace('-', '\u2212'))); }
    for (var j = Math.ceil(P.ymin * 2) / 2; j <= P.ymax; j += P.ystep) { svg.appendChild(el('line', {x1: P.l, y1: P.sy(j), x2: P.r, y2: P.sy(j), stroke: '#F0EEE8'})); svg.appendChild(el('text', {x: P.l - 6, y: P.sy(j) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end'}, fmt(j, P.ystep < 1 ? 1 : 0))); }
    if (xl) svg.appendChild(el('text', {x: P.r, y: P.b + 32, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end'}, xl));
    if (yl) svg.appendChild(el('text', {x: P.l, y: P.t - 8, 'font-size': 12, fill: '#5E5850'}, yl));
  }
  function mkP(W, H, l, r, t, b, xmin, xmax, ymin, ymax, ystep) {
    var P = {W: W, H: H, l: l, r: r, t: t, b: b, xmin: xmin, xmax: xmax, ymin: ymin, ymax: ymax, ystep: ystep};
    P.sx = function (v) { return l + (v - xmin) / (xmax - xmin) * (r - l); };
    P.sy = function (v) { return b - (v - ymin) / (ymax - ymin) * (b - t); };
    return P;
  }
  function seg(P, w, b, c) {
    var pts = [], xs = [P.xmin, P.xmax], ys = [P.ymin, P.ymax];
    if (Math.abs(w[1]) > 1e-9) xs.forEach(function (x) { var y = (c - b - w[0] * x) / w[1]; if (y >= P.ymin - 1e-9 && y <= P.ymax + 1e-9) pts.push([x, y]); });
    if (Math.abs(w[0]) > 1e-9) ys.forEach(function (y) { var x = (c - b - w[1] * y) / w[0]; if (x >= P.xmin - 1e-9 && x <= P.xmax + 1e-9) pts.push([x, y]); });
    return pts.length >= 2 ? [pts[0], pts[pts.length - 1]] : null;
  }
  function band(svg, P, w, b, cid) {
    var big = 60, n = Math.hypot(w[0], w[1]); if (n < 1e-9) return;
    var d = [-w[1] / n, w[0] / n];
    function p0(c) { return [w[0] * (c - b) / (n * n), w[1] * (c - b) / (n * n)]; }
    var a = p0(-1), c = p0(1);
    var q = [[a[0] - big * d[0], a[1] - big * d[1]], [a[0] + big * d[0], a[1] + big * d[1]], [c[0] + big * d[0], c[1] + big * d[1]], [c[0] - big * d[0], c[1] - big * d[1]]];
    svg.appendChild(el('polygon', {points: q.map(function (p) { return P.sx(p[0]) + ',' + P.sy(p[1]); }).join(' '), fill: '#F3E8B8', 'fill-opacity': 0.7, 'clip-path': 'url(#' + cid + ')'}));
    [-1, 1, 0].forEach(function (cc) {
      var s = seg(P, w, b, cc); if (!s) return;
      svg.appendChild(el('line', {x1: P.sx(s[0][0]), y1: P.sy(s[0][1]), x2: P.sx(s[1][0]), y2: P.sy(s[1][1]), stroke: cc === 0 ? '#111111' : '#8F7406', 'stroke-width': cc === 0 ? 2.6 : 1.8, 'stroke-dasharray': cc === 0 ? '' : '6 4'}));
    });
  }
  function clip(svg, P, cid) {
    var d = el('defs'), c = el('clipPath', {id: cid}); c.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t})); d.appendChild(c); svg.appendChild(d);
  }
  function dot(svg, P, p, y, r, label) {
    svg.appendChild(el('circle', {cx: P.sx(p[0]), cy: P.sy(p[1]), r: r, fill: y > 0 ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.3}));
    if (label) svg.appendChild(el('text', {x: P.sx(p[0]), y: P.sy(p[1]) + 4, 'font-size': 10.5, fill: '#FFFFFF', 'text-anchor': 'middle', 'font-weight': 700}, label));
  }
  function ring(svg, P, p, r) { svg.appendChild(el('circle', {cx: P.sx(p[0]), cy: P.sy(p[1]), r: r, fill: 'none', stroke: '#3576C0', 'stroke-width': 2, 'stroke-dasharray': '3 2'})); }
  var X = [[0.54, 0.32], [0.05, 0.64], [0.34, -1.03], [-0.77, -0.43], [0.66, 0.44], [-0.92, 0.41], [-0.2, 0.03], [0.52, 0.82], [-0.07, -0.7], [0.26, 0.23], [-0.72, 0.59], [-1.1, -0.12], [-0.47, 0.22], [-0.78, -0.47], [-0.05, -0.63], [0.95, -0.27], [-0.21, 0.95], [-0.32, -0.43], [-0.35, -0.99], [-0.25, 0.9], [0.95, 0.01], [1.03, -0.17], [-1.45, 0.7], [0.11, -1.93], [1.18, -1.13], [1.4, 1.05], [1.04, -1.44], [-1.93, 1.52], [-1.67, 0.21], [1.13, 1.48], [-0.66, -1.96], [-0.64, 2.36], [1.77, -1.86], [-0.36, 2.26], [-1.64, -0.67], [-1.71, 1.25], [-1.74, -1.49], [0.53, 1.52], [0.96, 2.05], [-0.04, -1.94], [0.03, -2.17], [-2.06, -0.92], [1.98, -1.07], [0.58, 2.02], [1.26, -1.72], [0.86, 1.54], [2.02, -0.46], [-1.2, -1.18], [-1.61, -1.28], [2.08, -0.39], [0.54, -2.3], [0.49, -1.9], [1.35, 0.55], [-0.3, -1.65]], Y = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, 1], F = {"0.1_0.1": {"sv": [22, 23, 24, 25, 26, 27, 28, 29, 30, 33, 34, 35, 37, 39, 41, 43, 44, 45, 46, 47, 48, 49, 51, 52, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 53], "a": [-0.1, -0.1, -0.1, -0.1, -0.1, -0.07267, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.02733, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1], "b": -1.18542, "acc": 0.5741}, "0.1_0.3": {"sv": [22, 23, 24, 25, 26, 27, 28, 29, 30, 33, 34, 35, 37, 39, 41, 43, 44, 45, 46, 47, 48, 49, 51, 52, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 53], "a": [-0.1, -0.1, -0.1, -0.1, -0.1, -0.07619, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.09722, -0.1, -0.02659, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, -0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1], "b": -0.96975, "acc": 0.6111}, "0.1_1": {"sv": [22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 37, 39, 40, 41, 43, 45, 46, 47, 48, 49, 51, 52, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 53], "a": [-0.1, -0.1, -0.1, -0.1, -0.1, -0.08318, -0.1, -0.07176, -0.1, -0.1, -0.0876, -0.1, -0.1, -0.1, -0.1, -0.1, -0.0084, -0.05426, -0.02301, -0.1, -0.1, -0.1, -0.1, -0.1, -0.0718, -0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1], "b": -0.79264, "acc": 0.7037}, "0.1_3": {"sv": [22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 41, 42, 43, 44, 46, 47, 49, 50, 51, 52, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 53], "a": [-0.1, -0.058, -0.1, -0.1, -0.06184, -0.1, -0.1, -0.05041, -0.1, -0.09719, -0.1, -0.0841, -0.1, -0.06011, -0.09597, -0.1, -0.08832, -0.1, -0.07862, -0.09439, -0.0455, -0.02649, -0.03782, -0.1, -0.1, -0.1, -0.02124, -0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1], "b": -0.83751, "acc": 0.5741}, "0.1_10": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 53], "a": [-0.09644, -0.08222, -0.08724, -0.05259, -0.07823, -0.09684, -0.07614, -0.1, -0.07124, -0.09543, -0.0712, -0.09035, -0.07489, -0.07651, -0.08286, -0.07843, -0.0928, -0.04068, -0.08976, -0.099, -0.07398, -0.07712, -0.02855, -0.04084, -0.09178, -0.03843, -0.06232, -0.08224, -0.07625, -0.09563, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1], "b": -0.89938, "acc": 0.5741}, "1_0.1": {"sv": [22, 23, 24, 25, 26, 27, 28, 29, 30, 34, 35, 37, 39, 41, 43, 45, 46, 47, 48, 51, 52, 0, 1, 2, 3, 4, 5, 7, 8, 10, 11, 13, 14, 15, 16, 18, 19, 20, 21, 53], "a": [-1.0, -1.0, -1.0, -1.0, -1.0, -0.23558, -1.0, -1.0, -0.42558, -1.0, -1.0, -1.0, -1.0, -0.02979, -0.78713, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0, 1.0, 0.47808, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0], "b": -2.39471, "acc": 0.963}, "1_0.3": {"sv": [22, 23, 24, 25, 26, 28, 34, 37, 39, 45, 46, 47, 52, 2, 5, 7, 10, 11, 13, 15, 16, 18, 19, 20, 21, 53], "a": [-1.0, -0.64791, -1.0, -0.9717, -1.0, -1.0, -1.0, -1.0, -1.0, -0.29004, -0.27096, -1.0, -1.0, 1.0, 1.0, 1.0, 0.09965, 1.0, 0.98676, 1.0, 1.0, 1.0, 0.09419, 1.0, 1.0, 1.0], "b": -1.25693, "acc": 0.9815}, "1_1": {"sv": [22, 23, 24, 25, 26, 27, 28, 30, 31, 33, 34, 37, 39, 45, 46, 47, 52, 2, 5, 7, 10, 11, 13, 15, 16, 18, 20, 21, 53], "a": [-1.0, -0.46838, -1.0, -0.12855, -0.1782, -0.01052, -0.80695, -0.34516, -0.39374, -0.01808, -0.37267, -1.0, -1.0, -0.00087, -0.50579, -1.0, -1.0, 1.0, 1.0, 1.0, 0.03072, 1.0, 0.3974, 0.48089, 1.0, 0.85187, 0.46802, 1.0, 1.0], "b": -0.58858, "acc": 0.9815}, "1_3": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 36, 37, 38, 39, 41, 42, 47, 49, 50, 51, 52, 2, 4, 5, 6, 7, 9, 10, 11, 13, 14, 15, 16, 18, 20, 21, 53], "a": [-0.73055, -0.51551, -0.11499, -0.23683, -0.5275, -0.67147, -0.20542, -0.78992, -0.34298, -0.46829, -0.30605, -0.4568, -0.28416, -0.72584, -0.32844, -0.91197, -0.23198, -0.31145, -0.5249, -0.51896, -0.26761, -0.16542, -0.95686, 1.0, 0.47361, 1.0, 0.69719, 1.0, 0.21885, 0.17972, 0.97389, 0.58744, 0.2864, 0.19262, 1.0, 0.70662, 0.27757, 1.0, 1.0], "b": -0.42179, "acc": 0.9815}, "1_10": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 0, 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 53], "a": [-0.68523, -0.57916, -0.61672, -0.37372, -0.55418, -0.68934, -0.53871, -0.79988, -0.50415, -0.6781, -0.5045, -0.64247, -0.53055, -0.54323, -0.59073, -0.55514, -0.73771, -0.24858, -0.63587, -0.69945, -0.52491, -0.54768, -0.20089, -0.3016, -0.6502, -0.26919, -0.42887, -0.58381, -0.5375, -0.67878, 0.08505, 0.83785, 1.0, 0.0597, 0.84115, 0.82541, 0.84172, 1.0, 0.94873, 0.74973, 1.0, 0.79037, 1.0, 0.88203, 0.91541, 0.91361, 0.73419, 1.0, 0.1967, 0.8092, 1.0], "b": -0.28771, "acc": 1.0}, "10_0.1": {"sv": [22, 24, 26, 28, 37, 39, 47, 52, 2, 5, 7, 11, 15, 16, 21, 53], "a": [-10.0, -10.0, -4.07663, -5.51127, -10.0, -3.0077, -10.0, -10.0, 1.77255, 10.0, 10.0, 10.0, 7.22951, 3.59354, 10.0, 10.0], "b": -4.7911, "acc": 0.9815}, "10_0.3": {"sv": [22, 24, 37, 39, 47, 52, 7, 11, 21, 53], "a": [-4.63127, -5.4323, -0.44537, -5.08594, -8.15134, -7.96284, 3.3487, 8.36036, 10.0, 10.0], "b": -2.30634, "acc": 0.9815}, "10_1": {"sv": [22, 24, 28, 30, 31, 37, 39, 46, 47, 52, 5, 7, 11, 16, 21, 53], "a": [-0.90864, -1.1344, -1.66936, -2.86997, -0.02831, -1.76548, -6.37677, -0.22455, -2.42955, -2.65073, 0.87403, 2.99544, 2.97593, 0.36275, 2.84961, 10.0], "b": -0.84964, "acc": 1.0}, "10_3": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 36, 37, 38, 39, 41, 42, 47, 49, 50, 52, 2, 4, 5, 6, 7, 9, 10, 11, 13, 14, 15, 16, 17, 20, 21, 53], "a": [-0.75676, -0.48105, -0.13017, -0.31729, -0.54448, -0.66535, -0.21016, -1.67735, -0.35451, -0.48038, -0.31547, -0.45713, -0.28198, -0.77835, -0.33367, -2.46444, -0.24832, -0.32509, -0.5465, -0.5345, -0.08477, -0.96754, 1.05152, 0.29918, 1.07545, 0.59231, 1.18165, 0.25999, 0.12453, 0.87683, 0.72227, 0.47802, 0.09172, 1.01084, 0.06691, 0.38047, 1.01638, 3.7272], "b": -0.40298, "acc": 1.0}, "10_10": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 0, 1, 2, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 53], "a": [-0.70983, -0.60042, -0.63884, -0.38735, -0.57496, -0.71535, -0.55917, -0.87931, -0.52273, -0.70241, -0.52218, -0.66664, -0.54999, -0.56308, -0.61294, -0.57553, -0.91727, -0.18359, -0.65876, -0.7252, -0.54393, -0.56816, -0.20793, -0.31383, -0.67461, -0.27916, -0.44383, -0.60981, -0.55249, -0.70316, 0.08874, 0.81766, 1.2155, 0.81276, 0.8023, 0.82508, 1.01836, 0.92826, 0.73769, 1.12172, 0.77395, 1.03858, 0.83952, 0.89596, 0.89388, 0.72248, 1.09684, 0.19426, 0.79367, 1.54525], "b": -0.26147, "acc": 1.0}, "100_0.1": {"sv": [22, 24, 39, 47, 52, 11, 21, 53], "a": [-7.47412, -26.67615, -55.95942, -51.85474, -20.96557, 24.38035, 38.54965, 100.0], "b": -7.6551, "acc": 1.0}, "100_0.3": {"sv": [22, 24, 37, 39, 47, 52, 7, 11, 53], "a": [-1.65942, -0.03155, -0.8785, -44.42912, -21.48585, -1.78038, 3.29034, 7.59591, 59.37857], "b": -3.24637, "acc": 1.0}, "100_1": {"sv": [22, 24, 28, 30, 31, 37, 39, 46, 47, 52, 5, 7, 11, 16, 21, 53], "a": [-0.92052, -1.12481, -1.61395, -3.59473, -0.00545, -1.75479, -7.79623, -0.20041, -2.73694, -2.62027, 0.85253, 2.99287, 3.00298, 0.38667, 2.82512, 12.30793], "b": -0.87618, "acc": 1.0}, "100_3": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 36, 37, 38, 39, 41, 42, 47, 49, 50, 52, 2, 4, 5, 6, 7, 9, 10, 11, 13, 14, 15, 16, 17, 20, 21, 53], "a": [-0.75676, -0.48105, -0.13017, -0.31729, -0.54448, -0.66535, -0.21016, -1.67735, -0.35451, -0.48038, -0.31547, -0.45713, -0.28198, -0.77835, -0.33367, -2.46444, -0.24832, -0.32509, -0.5465, -0.5345, -0.08477, -0.96754, 1.05152, 0.29918, 1.07545, 0.59231, 1.18165, 0.25999, 0.12453, 0.87683, 0.72227, 0.47802, 0.09172, 1.01084, 0.06691, 0.38047, 1.01638, 3.7272], "b": -0.40298, "acc": 1.0}, "100_10": {"sv": [22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 0, 1, 2, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 53], "a": [-0.70983, -0.60042, -0.63884, -0.38735, -0.57496, -0.71535, -0.55917, -0.87931, -0.52273, -0.70241, -0.52218, -0.66664, -0.54999, -0.56308, -0.61294, -0.57553, -0.91727, -0.18359, -0.65876, -0.7252, -0.54393, -0.56816, -0.20793, -0.31383, -0.67461, -0.27916, -0.44383, -0.60981, -0.55249, -0.70316, 0.08874, 0.81766, 1.2155, 0.81276, 0.8023, 0.82508, 1.01836, 0.92826, 0.73769, 1.12172, 0.77395, 1.03858, 0.83952, 0.89596, 0.89388, 0.72248, 1.09684, 0.19426, 0.79367, 1.54525], "b": -0.26147, "acc": 1.0}}, Cs = [0.1, 1, 10, 100], Gs = [0.1, 0.3, 1, 3, 10];
  var P = mkP(420, 420, 20, 400, 20, 400, -2.9, 2.9, -2.9, 2.9, 1);
  var SC = document.getElementById('kC'), SG = document.getElementById('kG'), n = 54;
  function draw() {
    var C = Cs[+SC.value], gm = Gs[+SG.value], f = F[String(C) + '_' + String(gm)];
    document.getElementById('kCOut').textContent = fmt(C, C < 1 ? 1 : 0); document.getElementById('kGOut').textContent = fmt(gm, gm < 1 ? 1 : 0);
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 420, height: 420, fill: '#FFFFFF'}));
    var step = (P.xmax - P.xmin) / n, cw = (P.r - P.l) / n, Z = [];
    for (var i = 0; i < n; i++) { Z.push([]); for (var j = 0; j < n; j++) {
      var x = P.xmin + (i + 0.5) * step, y = P.ymax - (j + 0.5) * step, z = f.b;
      f.sv.forEach(function (s, k) { var dx = X[s][0] - x, dy = X[s][1] - y; z += f.a[k] * Math.exp(-gm * (dx * dx + dy * dy)); });
      Z[i].push(z);
      var t = Math.min(1, Math.abs(z)) * 0.55 + 0.12;
      svg.appendChild(el('rect', {x: P.l + i * cw, y: P.t + j * cw, width: cw + 0.4, height: cw + 0.4, fill: z > 0 ? '#73B222' : '#C30B0A', 'fill-opacity': (t * 0.5).toFixed(3)}));
    } }
    for (var i2 = 0; i2 < n; i2++) for (var j2 = 0; j2 < n; j2++) {
      if (i2 + 1 < n && (Z[i2][j2] > 0) !== (Z[i2 + 1][j2] > 0)) svg.appendChild(el('line', {x1: P.l + (i2 + 1) * cw, y1: P.t + j2 * cw, x2: P.l + (i2 + 1) * cw, y2: P.t + (j2 + 1) * cw, stroke: '#111111', 'stroke-width': 1.6}));
      if (j2 + 1 < n && (Z[i2][j2] > 0) !== (Z[i2][j2 + 1] > 0)) svg.appendChild(el('line', {x1: P.l + i2 * cw, y1: P.t + (j2 + 1) * cw, x2: P.l + (i2 + 1) * cw, y2: P.t + (j2 + 1) * cw, stroke: '#111111', 'stroke-width': 1.6}));
    }
    svg.appendChild(el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t, fill: 'none', stroke: '#D8D4C8'}));
    X.forEach(function (p, i) { dot(svg, P, p, Y[i], 6); });
    f.sv.forEach(function (s) { ring(svg, P, X[s], 9.5); });
    document.getElementById('kSV').textContent = f.sv.length + ' из ' + X.length;
    document.getElementById('kAcc').textContent = fmt(f.acc * 100, 1) + ' %';
  }
  [SC, SG].forEach(function (s) { s.addEventListener('input', draw); });
  draw();
})();
</script>

<p>
  При <span class="math-inline" data-tex="C = 1"></span> и <span class="math-inline" data-tex="\gamma = 1"></span> модель с ядром угадывает 98,1 % точек кольца, у прямой было 57,4 %. При <span class="math-inline" data-tex="C = 100"></span> и <span class="math-inline" data-tex="\gamma = 10"></span> на обучении получается 100 %:
  граница обводит оба перепутанных объекта, и опорными становятся 50 точек из 54. Такая модель запомнила обучающие данные,
  и на новых точках у границы она будет ошибаться. <span class="math-inline" data-tex="C"></span> и <span class="math-inline" data-tex="\gamma"></span> подбирают по качеству на отложенной выборке.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> веса метода опорных векторов это сумма опорных векторов с коэффициентами <span class="math-inline" data-tex="\alpha_n y_n"></span>, поэтому и обучение,
  и ответ используют только скалярные произведения студентов. Заменив их ядром <span class="math-inline" data-tex="K"></span>, получаем нелинейную границу, а алгоритм не меняется.
  RBF-ядро <span class="math-inline" data-tex="e^{-\gamma\lVert\mathbf a - \mathbf c\rVert^2}"></span> превращает ответ во взвешенную сумму близостей к опорным векторам.
</div>

---


## Часть 15. Анатомия обучения: так устроены все модели

<p>
  Метод опорных векторов выглядит особняком: полоса, опорные векторы, двойственная задача, ядра. Но в первичной форме он обучался по тому же
  каркасу, что регрессии и нейросети. Посмотрим на этот каркас целиком.
</p>

<p>Посмотрим пошагово, из каких блоков состоит обучение.</p>


<div class="stage" id="stageCY" tabindex="0">
  <div class="stage-figure">
<svg id="cy" viewBox="0 0 960 522" role="img" aria-label="Анатомия обучения: Task, Data, Model, Loss и цикл между ними">
  <style>
    #cy { font-family: Helvetica, Arial, sans-serif; }
    #cy .lbl { font-size: 16px; fill: #111111; }
    #cy .cap { font-size: 13px; fill: #5E5850; }
    #cy .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #cy .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #cy .val { font-size: 14px; fill: #111111; }
    #cy .mm  { font-size: 12px; fill: #5E5850; }
    #cy .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="cy-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="cy-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="cy-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="cy-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker>
    <marker id="cy-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<text x="480" y="34" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">Task · Data · Model · Loss: один и тот же каркас для всех моделей</text>
<rect x="30" y="54" width="376" height="432" rx="14" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/>
<text x="54" y="92" font-size="20" fill="#111111" font-weight="800" text-anchor="start">Анатомия обучения</text>
<text x="54" y="124" font-size="15" fill="#111111" font-weight="400" text-anchor="start">У любой модели, от метода опорных векторов</text>
<text x="54" y="146" font-size="15" fill="#111111" font-weight="400" text-anchor="start">до GPT, обучение устроено одинаково.</text>
<text x="54" y="186" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Четыре блока</text>
<text x="54" y="214" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Task</text>
<foreignObject x="122" y="191" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>что мы вообще делаем</span></div></foreignObject>
<text x="54" y="242" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Data</text>
<foreignObject x="122" y="219" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>примеры <span data-tex="(x,\  y)"></span></span></div></foreignObject>
<text x="54" y="270" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Model</text>
<foreignObject x="122" y="247" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>то, что обучаем</span></div></foreignObject>
<text x="54" y="298" font-size="15" fill="#C30B0A" font-weight="700" text-anchor="start">Loss</text>
<foreignObject x="122" y="275" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>насколько ошибается</span></div></foreignObject>
<text x="54" y="346" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Один цикл, тысячи повторений</text>
<foreignObject x="54" y="361" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject>
<text x="192" y="381" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">модель предсказывает</text>
<foreignObject x="54" y="393" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject>
<text x="192" y="413" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">потеря считает ошибку</text>
<foreignObject x="54" y="425" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject>
<text x="192" y="445" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">модель обновляется</text>
<g data-key="task"><rect x="620" y="54" width="240" height="62" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="80" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Task</text><text x="740" y="102" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">определяет вид потери</text><line x1="740" y1="118" x2="740" y2="146" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/></g>
<g data-key="loss"><rect x="620" y="150" width="240" height="92" rx="14" fill="#FFF7F7" stroke="#C30B0A" stroke-width="1.6"/><text x="740" y="176" font-size="17" fill="#C30B0A" font-weight="700" text-anchor="middle">Loss</text><foreignObject x="630" y="186" width="220" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject><text x="740" y="228" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">промах модели одним числом</text></g>
<g data-key="data"><rect x="424" y="264" width="122" height="110" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="485" y="294" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Data</text><foreignObject x="430" y="306" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="(x,\ y)"></div></foreignObject><text x="485" y="348" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">вход и правда</text><line x1="548" y1="290" x2="616" y2="212" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><line x1="548" y1="348" x2="616" y2="426" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><foreignObject x="551" y="224" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="551" y="390" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="x"></div></foreignObject></g>
<g data-key="model"><rect x="620" y="396" width="240" height="80" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="424" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Model</text><foreignObject x="630" y="436" width="220" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject></g>
<g data-key="cycle" data-only="1"><path d="M 680 394 C 628 358 628 280 680 244" fill="none" stroke="#8F7406" stroke-width="2.8" marker-end="url(#cy-ary)"/><path d="M 800 244 C 852 280 852 358 800 394" fill="none" stroke="#C30B0A" stroke-width="2.8" stroke-dasharray="7 5" marker-end="url(#cy-arr)"/><rect x="658" y="292" width="164" height="54" rx="27" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><text x="740" y="311" font-size="12" fill="#5E5850" font-weight="400" text-anchor="middle">один шаг обучения</text><foreignObject x="660" y="317" width="160" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject><foreignObject x="576" y="293" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#8F7406;font-weight:400;justify-content:flex-end" data-tex="\hat y"></div></foreignObject><text x="626" y="338" font-size="12.5" fill="#8F7406" font-weight="700" text-anchor="end">вперёд</text><foreignObject x="854" y="293" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\nabla_\theta L"></div></foreignObject><text x="854" y="338" font-size="12.5" fill="#9C0908" font-weight="700" text-anchor="start">назад</text></g>
<text x="40" y="508" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">синие блоки: что задаёт задача · красный: то, что измеряет промах и порождает градиенты</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="task loss data model" data-focus="task loss data model">
      <div class="step-kicker">Шаг 1 · четыре блока</div>
      <h4>Каркас, который не меняется</h4>
      <p>У любой задачи машинного обучения есть Task, Data, Model и Loss. Всё остальное относится к деталям: какая модель внутри и как считается градиент.</p><p>Метод опорных векторов на вид устроен иначе, чем регрессии: полоса, опорные векторы, ядра. Но обучение в первичной форме шло по тому же кругу.</p>
    </div>
    <div class="step-panel" data-on="task" data-focus="task">
      <div class="step-kicker">Шаг 2 · Task</div>
      <h4>Задача определяет всё остальное</h4>
      <p>Мы предсказываем класс: сдаст или нет. Та же задача, что у логистической регрессии, но SVM не оценивает вероятность, а ищет широкую полосу. Отсюда другая потеря: hinge вместо log loss.</p>
    </div>
    <div class="step-panel" data-on="data" data-focus="data">
      <div class="step-kicker">Шаг 3 · Data</div>
      <h4>Пары «вход и правильный ответ»</h4>
      <p>150 студентов: матрица <span class="math-inline" data-tex="X"></span> и столбец меток <span class="math-inline" data-tex="\pm 1"></span>. Метод работает с расстояниями, поэтому масштаб признаков важен так же, как в kNN: признак в мелких единицах растягивает плоскость вдоль себя и меняет, кто окажется ближе к прямой.</p>
    </div>
    <div class="step-panel" data-on="model" data-focus="model">
      <div class="step-kicker">Шаг 4 · Model</div>
      <h4>Те же три числа</h4>
      <p>Здесь это <span class="math-inline" data-tex="\hat y = \operatorname{sign}(X\mathbf w + b)"></span>: та же линейная часть, что в обеих регрессиях. С ядром модель становится суммой по опорным векторам, но параметров у неё по-прежнему конечное число: по одному <span class="math-inline" data-tex="\alpha"></span> на студента и сдвиг.</p>
    </div>
    <div class="step-panel" data-on="loss" data-focus="loss">
      <div class="step-kicker">Шаг 5 · Loss</div>
      <h4>Штраф за полосу и за нарушения</h4>
      <p><span class="math-inline" data-tex="L = \frac{\lambda}{2}\lVert\mathbf w\rVert^2 + \frac1N\sum_n\max(0,\ 1 - m_n)"></span>. Первое слагаемое отвечает за ширину полосы, второе за студентов, которые в неё зашли. У потери есть производная почти всюду, а в изломах берут субградиент: этого достаточно для спуска.</p>
    </div>
    <div class="step-panel" data-on="task loss data model cycle" data-focus="cycle">
      <div class="step-kicker">Шаг 6 · цикл</div>
      <h4>Предсказание вперёд, градиенты назад</h4>
      <p>Модель отдаёт <span class="math-inline" data-tex="z"></span> в Loss, Loss возвращает градиенты, параметры сдвигаются против градиента. Этот круг мы прошли по частям: вперёд в частях 5–7, назад в частях 8–10, шаг в части 11.</p><p>Классические решатели SVM (в sklearn это libsvm) обходят спуск и решают двойственную задачу из части 14 напрямую. Ответ получается тот же: в части 12 спуск и sklearn совпали по потере до четырёх знаков.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>Блок</th><th>Линейная регрессия</th><th>Логистическая регрессия</th><th>Метод опорных векторов</th></tr>
  <tr><td>Прямой проход</td><td><span class="math-inline" data-tex="X\mathbf w + b"></span></td><td><span class="math-inline" data-tex="\sigma(X\mathbf w + b)"></span></td><td><span class="math-inline" data-tex="X\mathbf w + b"></span>, ответ <span class="math-inline" data-tex="\operatorname{sign}(z)"></span></td></tr>
  <tr><td>Потеря</td><td>MSE</td><td>log loss</td><td>hinge + <span class="math-inline" data-tex="\frac{\lambda}{2}\lVert\mathbf w\rVert^2"></span></td></tr>
  <tr><td>Сигнал ошибки</td><td><span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf y} - \mathbf y)"></span></td><td><span class="math-inline" data-tex="\frac{1}{N}(\hat{\mathbf y} - \mathbf y)"></span></td><td><span class="math-inline" data-tex="-\frac{1}{N}\,\mathbf y\odot\mathbb 1[\mathbf m &lt; 1]"></span></td></tr>
  <tr><td>Градиент весов</td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал}"></span></td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал}"></span></td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал} + \lambda\mathbf w"></span></td></tr>
  <tr><td>Кто влияет на решение</td><td>все объекты</td><td>все объекты</td><td>только опорные векторы</td></tr>
  <tr><td>Шаг</td><td><span class="math-inline" data-tex="\theta\leftarrow\theta-\eta\nabla_\theta L"></span></td><td>то же</td><td>то же</td></tr>
</table></div>

<p>
  Строка «градиент весов» одинакова у всех трёх моделей: транспонированная матрица входов, умноженная на сигнал ошибки, работает для любого
  линейного слоя. Различаются сигналы. У регрессий он есть у каждого объекта, у SVM он равен нулю у всех, кто стоит за краем полосы.
</p>

<p>Весь цикл обучения на NumPy умещается в шесть строк, и каждая уже разобрана:</p>

```python
for step in range(3000):
    z  = X @ w + b                        # выходы, часть 5
    a  = (y * z < 1).astype(float)        # маска отступов, часть 9
    g  = -y * a / len(y)                  # сигнал ошибки, часть 9
    w -= eta * (X.T @ g + lam * w)        # градиент весов и шаг, части 9 и 11
    b -= eta * g.sum()                    # градиент сдвига и шаг
```

### Что важно уметь восстановить по памяти

<div class="end-list">
  <ol>
    <li>Данные: <span class="math-inline" data-tex="X \in \mathbb{R}^{N\times P}"></span> и метки <span class="math-inline" data-tex="y_n \in \{-1, +1\}"></span>. Модель: <span class="math-inline" data-tex="z = \mathbf w\cdot\mathbf x + b"></span>, ответ <span class="math-inline" data-tex="\operatorname{sign}(z)"></span>.</li>
    <li>Расстояние от точки до прямой <span class="math-inline" data-tex="|z|/\lVert\mathbf w\rVert"></span>; вектор <span class="math-inline" data-tex="\mathbf w"></span> перпендикулярен прямой.</li>
    <li>Отступ <span class="math-inline" data-tex="m = yz"></span>: положительный у верных ответов. Края полосы <span class="math-inline" data-tex="z = \pm 1"></span>, ширина <span class="math-inline" data-tex="2/\lVert\mathbf w\rVert"></span>.</li>
    <li>Жёсткий зазор: <span class="math-inline" data-tex="\min \tfrac12\lVert\mathbf w\rVert^2"></span> при <span class="math-inline" data-tex="m_n \ge 1"></span>. Мягкий: <span class="math-inline" data-tex="L = \frac{\lambda}{2}\lVert\mathbf w\rVert^2 + \frac1N\sum\max(0, 1 - m_n)"></span>, <span class="math-inline" data-tex="C = 1/(\lambda N)"></span>.</li>
    <li>Hinge равен нулю при <span class="math-inline" data-tex="m \ge 1"></span>, его производная по <span class="math-inline" data-tex="m"></span> равна <span class="math-inline" data-tex="-1"></span> при <span class="math-inline" data-tex="m &lt; 1"></span> и 0 при <span class="math-inline" data-tex="m > 1"></span>; в изломе берут субградиент.</li>
    <li>Градиент: <span class="math-inline" data-tex="\mathbf g = -\frac1N\mathbf y\odot\mathbb 1[\mathbf m &lt; 1]"></span>, <span class="math-inline" data-tex="\nabla_{\mathbf w}L = X^\top\mathbf g + \lambda\mathbf w"></span>, <span class="math-inline" data-tex="\partial L/\partial b = \sum g_n"></span>.</li>
    <li>Студенты за краем полосы не входят в градиент; решение держат опорные векторы.</li>
    <li>У hinge потеря вдоль шага ломаная, шаг берут маленьким; формулы в закрытом виде нет.</li>
    <li>Двойственная задача: <span class="math-inline" data-tex="\mathbf w = \sum\alpha_n y_n\mathbf x_n"></span>, <span class="math-inline" data-tex="\sum\alpha_n y_n = 0"></span>, <span class="math-inline" data-tex="\alpha_n > 0"></span> только у опорных векторов.</li>
    <li>Ответ через скалярные произведения: <span class="math-inline" data-tex="z(\mathbf x) = \sum\alpha_n y_n(\mathbf x_n\cdot\mathbf x) + b"></span>. Замена на ядро <span class="math-inline" data-tex="K"></span> даёт нелинейную границу; RBF: <span class="math-inline" data-tex="K = e^{-\gamma\lVert\mathbf a - \mathbf c\rVert^2}"></span>.</li>
  </ol>
</div>

<p>
  Метод опорных векторов и логистическая регрессия ищут одну и ту же линейную границу и отличаются потерей. Hinge перестаёт учитывать студентов,
  которые уже за краем полосы, а log loss учитывает всех, хотя и с убывающим весом. Через ядра SVM получает нелинейную границу,
  оставаясь выпуклой задачей с единственным минимумом.
</p>

