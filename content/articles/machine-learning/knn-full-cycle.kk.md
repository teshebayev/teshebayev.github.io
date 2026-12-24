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
  .prose .dt-table, .prose .cm-fig, .prose .dt-formula, .prose .math-display, .prose pre { position: relative; }
  .prose .dt-table tr.hl td { background: #EEF4FB; }
  .prose .stage-figure .katex svg { height: inherit; }
  .prose .rm-modes { display: flex; flex-wrap: wrap; gap: 6px; }
  .prose .rm-modes button { flex: 1 1 auto; }
  .prose .knn-list { font-size: 13px; color: #5E5850; line-height: 1.6; font-variant-numeric: tabular-nums; }
  .prose .knn-list b.p { color: #5F9420; } .prose .knn-list b.f { color: #9C0908; }
</style>

<p class="lead">
  Жақын көршілер әдісі (kNN) жаңа объект туралы сұраққа былай жауап береді: деректерден оған ең ұқсас объектілерді тауып, олардың жауаптары қандай болғанын қарайды. Әдісті сол баяғы он студентте талдаймыз: қашықтықтар, дауыс беру, k таңдау, белгілердің масштабы, регрессия және белгілер көп болғанда әдістің неге нашар жұмыс істейтіні.
</p>

<p>
  Студенттер <a href="article.html?slug=decision-tree-full-cycle">шешім ағашы туралы мақаладағы</a> және <a href="article.html?slug=random-forest-full-cycle">кездейсоқ орман туралы мақаладағы</a> студенттермен бірдей: дайындық сағаттары, босатқан сабақтары және емтихан нәтижесі. Балдар <a href="article.html?slug=regression-tree-full-cycle">регрессия ағашы туралы мақаладан</a> алынды. Жаңа А және Б студенттері де сол жақтан: орман екеуіне де «тапсырады» деп жауап берген.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Дайындық сағаты</th><th>Босатқан сабақ</th><th>Тапсырды</th><th>Балл</th></tr>
  <tr><td>1</td><td>2</td><td>3</td><td>жоқ</td><td>30</td></tr>
  <tr><td>2</td><td>4</td><td>7</td><td>жоқ</td><td>22</td></tr>
  <tr><td>3</td><td>6</td><td>4</td><td>жоқ</td><td>41</td></tr>
  <tr><td>4</td><td>8</td><td>1</td><td>иә</td><td>58</td></tr>
  <tr><td>5</td><td>10</td><td>8</td><td>жоқ</td><td>35</td></tr>
  <tr><td>6</td><td>12</td><td>5</td><td>жоқ</td><td>47</td></tr>
  <tr><td>7</td><td>14</td><td>2</td><td>иә</td><td>72</td></tr>
  <tr><td>8</td><td>16</td><td>6</td><td>иә</td><td>61</td></tr>
  <tr><td>9</td><td>18</td><td>3</td><td>иә</td><td>80</td></tr>
  <tr><td>10</td><td>20</td><td>4</td><td>иә</td><td>84</td></tr>
  <tr><td>А</td><td>11</td><td>1</td><td>?</td><td>?</td></tr>
  <tr><td>Б</td><td>15</td><td>7</td><td>?</td><td>?</td></tr>
</table></div>

## 1-бөлім. Идея: ұқсастардан сұрау


<div class="stage" id="stageIdea" tabindex="0">
  <div class="stage-figure">
<svg id="knnIdea" viewBox="0 0 960 420" role="img" aria-label="Сағат пен босатқан сабақ жазықтығындағы студенттер және жаңа студенттің көршілері"><style>#knnIdea { font-family: Helvetica, Arial, sans-serif; }</style>
<rect x="0" y="0" width="960" height="420" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/>
<defs><clipPath id="ideaClip"><rect x="64.0" y="97.0" width="561.0" height="255.0"/></clipPath></defs>
<g data-key="plane"><rect x="64" y="97" width="561" height="255" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="64" y1="352" x2="64" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="64" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="115" y1="352" x2="115" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="115" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><line x1="166" y1="352" x2="166" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="166" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="217" y1="352" x2="217" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="217" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><line x1="268" y1="352" x2="268" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="268" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="319" y1="352" x2="319" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="319" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><line x1="370" y1="352" x2="370" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="370" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="421" y1="352" x2="421" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="421" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">14</text><line x1="472" y1="352" x2="472" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="472" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="523" y1="352" x2="523" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="523" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">18</text><line x1="574" y1="352" x2="574" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="574" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="625" y1="352" x2="625" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="625" y="370" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">22</text><line x1="64" y1="352" x2="625" y2="352" stroke="#F1EEE6" stroke-width="1"/><text x="56" y="356" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="64" y1="301" x2="625" y2="301" stroke="#F1EEE6" stroke-width="1"/><text x="56" y="305" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="64" y1="250" x2="625" y2="250" stroke="#F1EEE6" stroke-width="1"/><text x="56" y="254" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="64" y1="199" x2="625" y2="199" stroke="#F1EEE6" stroke-width="1"/><text x="56" y="203" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="64" y1="148" x2="625" y2="148" stroke="#F1EEE6" stroke-width="1"/><text x="56" y="152" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="64" y1="97" x2="625" y2="97" stroke="#F1EEE6" stroke-width="1"/><text x="56" y="101" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="625" y="390" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">дайындық сағаты</text><text x="30" y="224.5" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 30.0 224.5)">босатқан сабақ</text></g>
<g data-key="c1" data-only="1"><circle cx="344.5" cy="326.5" r="76.5" fill="#3576C0" fill-opacity="0.06" stroke="#3576C0" stroke-width="2" stroke-dasharray="6 4" clip-path="url(#ideaClip)"/></g>
<g data-key="c3" data-only="1"><circle cx="344.5" cy="326.5" r="105.1" fill="#3576C0" fill-opacity="0.06" stroke="#3576C0" stroke-width="2" stroke-dasharray="6 4" clip-path="url(#ideaClip)"/></g>
<g data-key="c7" data-only="1"><circle cx="344.5" cy="326.5" r="185.6" fill="#3576C0" fill-opacity="0.06" stroke="#3576C0" stroke-width="2" stroke-dasharray="6 4" clip-path="url(#ideaClip)"/></g>
<g data-key="cb" data-only="1"><circle cx="446.5" cy="173.5" r="127.5" fill="#3576C0" fill-opacity="0.06" stroke="#3576C0" stroke-width="2" stroke-dasharray="6 4" clip-path="url(#ideaClip)"/></g>
<g data-key="spA" data-only="1"><line x1="344.5" y1="326.5" x2="115" y2="275.5" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="166" y2="173.5" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="217" y2="250" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="268" y2="326.5" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="319" y2="148" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="370" y2="224.5" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="421" y2="301" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="472" y2="199" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="523" y2="275.5" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/><line x1="344.5" y1="326.5" x2="574" y2="250" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="4 4"/></g>
<g data-key="s1" data-only="1"><line x1="344.5" y1="326.5" x2="268" y2="326.5" stroke="#3576C0" stroke-width="2.4"/></g>
<g data-key="s3" data-only="1"><line x1="344.5" y1="326.5" x2="268" y2="326.5" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="421" y2="301" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="370" y2="224.5" stroke="#3576C0" stroke-width="2.4"/></g>
<g data-key="s7" data-only="1"><line x1="344.5" y1="326.5" x2="268" y2="326.5" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="421" y2="301" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="370" y2="224.5" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="217" y2="250" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="319" y2="148" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="472" y2="199" stroke="#3576C0" stroke-width="2.4"/><line x1="344.5" y1="326.5" x2="523" y2="275.5" stroke="#3576C0" stroke-width="2.4"/></g>
<g data-key="sb" data-only="1"><line x1="446.5" y1="173.5" x2="472" y2="199" stroke="#3576C0" stroke-width="2.4"/><line x1="446.5" y1="173.5" x2="370" y2="224.5" stroke="#3576C0" stroke-width="2.4"/><line x1="446.5" y1="173.5" x2="523" y2="275.5" stroke="#3576C0" stroke-width="2.4"/></g>
<g data-key="st"><circle cx="115.0" cy="275.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="115" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="166.0" cy="173.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="166" y="178" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="217.0" cy="250.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="217" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="268.0" cy="326.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="268" y="331" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="319.0" cy="148.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="319" y="152.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="370.0" cy="224.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="370" y="229" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="421.0" cy="301.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="421" y="305.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="472.0" cy="199.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="472" y="203.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="523.0" cy="275.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="523" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="574.0" cy="250.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="574" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="h1" data-only="1"><circle cx="115.0" cy="275.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="115" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="166.0" cy="173.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="166" y="178" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="217.0" cy="250.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="217" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="268.0" cy="326.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="268.0" cy="326.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="268" y="331" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="319.0" cy="148.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="319" y="152.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="370.0" cy="224.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="370" y="229" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="421.0" cy="301.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="421" y="305.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="472.0" cy="199.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="472" y="203.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="523.0" cy="275.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="523" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="574.0" cy="250.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="574" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="h3" data-only="1"><circle cx="115.0" cy="275.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="115" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="166.0" cy="173.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="166" y="178" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="217.0" cy="250.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="217" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="268.0" cy="326.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="268.0" cy="326.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="268" y="331" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="319.0" cy="148.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="319" y="152.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="370.0" cy="224.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="370.0" cy="224.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="370" y="229" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="421.0" cy="301.0" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="421.0" cy="301.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="421" y="305.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="472.0" cy="199.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="472" y="203.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="523.0" cy="275.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="523" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="574.0" cy="250.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="574" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="h7" data-only="1"><circle cx="115.0" cy="275.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="115" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="166.0" cy="173.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="166" y="178" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="217.0" cy="250.0" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="217.0" cy="250.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="217" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="268.0" cy="326.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="268.0" cy="326.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="268" y="331" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="319.0" cy="148.0" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="319.0" cy="148.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="319" y="152.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="370.0" cy="224.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="370.0" cy="224.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="370" y="229" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="421.0" cy="301.0" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="421.0" cy="301.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="421" y="305.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="472.0" cy="199.0" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="472.0" cy="199.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="472" y="203.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="523.0" cy="275.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="523.0" cy="275.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="523" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="574.0" cy="250.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="574" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="hb" data-only="1"><circle cx="115.0" cy="275.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="115" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="166.0" cy="173.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="166" y="178" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="217.0" cy="250.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="217" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="268.0" cy="326.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="268" y="331" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="319.0" cy="148.0" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="319" y="152.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="370.0" cy="224.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="370.0" cy="224.5" r="11" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="370" y="229" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="421.0" cy="301.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="421" y="305.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="472.0" cy="199.0" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="472.0" cy="199.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="472" y="203.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="523.0" cy="275.5" r="16" fill="none" stroke="#3576C0" stroke-width="2.6"/><circle cx="523.0" cy="275.5" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="523" y="280" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="574.0" cy="250.0" r="11" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="574" y="254.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="A"><circle cx="344.5" cy="326.5" r="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="3"/><text x="344.5" y="331.5" font-size="13" fill="#2A5E9B" text-anchor="middle" font-weight="700">А</text></g>
<g data-key="B" data-only="1"><circle cx="446.5" cy="173.5" r="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="3"/><text x="446.5" y="178.5" font-size="13" fill="#2A5E9B" text-anchor="middle" font-weight="700">Б</text></g>
<g data-key="tA" data-only="1"><text x="652" y="48" font-size="14" fill="#111111" text-anchor="start" font-weight="700">А студентіне дейінгі қашықтық</text><text x="652" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">#</text><text x="692" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">қашықтық</text><text x="802" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">нәтиже</text><circle cx="660" cy="85" r="9" fill="#73B222"/><text x="660" y="89" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><text x="692" y="90" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,00</text><text x="802" y="90" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="110" r="9" fill="#73B222"/><text x="660" y="114" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><text x="692" y="115" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,16</text><text x="802" y="115" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="135" r="9" fill="#C30B0A"/><text x="660" y="139" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><text x="692" y="140" font-size="14" fill="#111111" text-anchor="start" font-weight="400">4,12</text><text x="802" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="160" r="9" fill="#C30B0A"/><text x="660" y="164" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="692" y="165" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,83</text><text x="802" y="165" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="185" r="9" fill="#C30B0A"/><text x="660" y="189" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><text x="692" y="190" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="190" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="210" r="9" fill="#73B222"/><text x="660" y="214" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><text x="692" y="215" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="215" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="235" r="9" fill="#73B222"/><text x="660" y="239" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><text x="692" y="240" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,28</text><text x="802" y="240" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="260" r="9" fill="#C30B0A"/><text x="660" y="264" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="692" y="265" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="265" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="285" r="9" fill="#C30B0A"/><text x="660" y="289" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="692" y="290" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="290" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="310" r="9" fill="#73B222"/><text x="660" y="314" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><text x="692" y="315" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,49</text><text x="802" y="315" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text></g>
<g data-key="tA1" data-only="1"><text x="652" y="48" font-size="14" fill="#111111" text-anchor="start" font-weight="700">А студентіне дейінгі қашықтық</text><text x="652" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">#</text><text x="692" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">қашықтық</text><text x="802" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">нәтиже</text><rect x="644" y="74" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="85" r="9" fill="#73B222"/><text x="660" y="89" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><text x="692" y="90" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,00</text><text x="802" y="90" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="110" r="9" fill="#73B222"/><text x="660" y="114" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><text x="692" y="115" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,16</text><text x="802" y="115" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="135" r="9" fill="#C30B0A"/><text x="660" y="139" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><text x="692" y="140" font-size="14" fill="#111111" text-anchor="start" font-weight="400">4,12</text><text x="802" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="160" r="9" fill="#C30B0A"/><text x="660" y="164" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="692" y="165" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,83</text><text x="802" y="165" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="185" r="9" fill="#C30B0A"/><text x="660" y="189" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><text x="692" y="190" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="190" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="210" r="9" fill="#73B222"/><text x="660" y="214" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><text x="692" y="215" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="215" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="235" r="9" fill="#73B222"/><text x="660" y="239" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><text x="692" y="240" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,28</text><text x="802" y="240" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="260" r="9" fill="#C30B0A"/><text x="660" y="264" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="692" y="265" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="265" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="285" r="9" fill="#C30B0A"/><text x="660" y="289" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="692" y="290" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="290" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="310" r="9" fill="#73B222"/><text x="660" y="314" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><text x="692" y="315" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,49</text><text x="802" y="315" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text></g>
<g data-key="tA3" data-only="1"><text x="652" y="48" font-size="14" fill="#111111" text-anchor="start" font-weight="700">А студентіне дейінгі қашықтық</text><text x="652" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">#</text><text x="692" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">қашықтық</text><text x="802" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">нәтиже</text><rect x="644" y="74" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="85" r="9" fill="#73B222"/><text x="660" y="89" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><text x="692" y="90" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,00</text><text x="802" y="90" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><rect x="644" y="99" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="110" r="9" fill="#73B222"/><text x="660" y="114" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><text x="692" y="115" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,16</text><text x="802" y="115" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><rect x="644" y="124" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="135" r="9" fill="#C30B0A"/><text x="660" y="139" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><text x="692" y="140" font-size="14" fill="#111111" text-anchor="start" font-weight="400">4,12</text><text x="802" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="160" r="9" fill="#C30B0A"/><text x="660" y="164" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="692" y="165" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,83</text><text x="802" y="165" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="185" r="9" fill="#C30B0A"/><text x="660" y="189" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><text x="692" y="190" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="190" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="210" r="9" fill="#73B222"/><text x="660" y="214" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><text x="692" y="215" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="215" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="235" r="9" fill="#73B222"/><text x="660" y="239" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><text x="692" y="240" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,28</text><text x="802" y="240" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="260" r="9" fill="#C30B0A"/><text x="660" y="264" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="692" y="265" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="265" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="285" r="9" fill="#C30B0A"/><text x="660" y="289" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="692" y="290" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="290" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="310" r="9" fill="#73B222"/><text x="660" y="314" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><text x="692" y="315" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,49</text><text x="802" y="315" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text></g>
<g data-key="tA7" data-only="1"><text x="652" y="48" font-size="14" fill="#111111" text-anchor="start" font-weight="700">А студентіне дейінгі қашықтық</text><text x="652" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">#</text><text x="692" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">қашықтық</text><text x="802" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">нәтиже</text><rect x="644" y="74" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="85" r="9" fill="#73B222"/><text x="660" y="89" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><text x="692" y="90" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,00</text><text x="802" y="90" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><rect x="644" y="99" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="110" r="9" fill="#73B222"/><text x="660" y="114" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><text x="692" y="115" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,16</text><text x="802" y="115" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><rect x="644" y="124" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="135" r="9" fill="#C30B0A"/><text x="660" y="139" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><text x="692" y="140" font-size="14" fill="#111111" text-anchor="start" font-weight="400">4,12</text><text x="802" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><rect x="644" y="149" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="160" r="9" fill="#C30B0A"/><text x="660" y="164" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="692" y="165" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,83</text><text x="802" y="165" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><rect x="644" y="174" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="185" r="9" fill="#C30B0A"/><text x="660" y="189" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><text x="692" y="190" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="190" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><rect x="644" y="199" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="210" r="9" fill="#73B222"/><text x="660" y="214" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><text x="692" y="215" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,07</text><text x="802" y="215" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><rect x="644" y="224" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="235" r="9" fill="#73B222"/><text x="660" y="239" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><text x="692" y="240" font-size="14" fill="#111111" text-anchor="start" font-weight="400">7,28</text><text x="802" y="240" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="260" r="9" fill="#C30B0A"/><text x="660" y="264" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="692" y="265" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="265" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="285" r="9" fill="#C30B0A"/><text x="660" y="289" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="692" y="290" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="290" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="310" r="9" fill="#73B222"/><text x="660" y="314" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><text x="692" y="315" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,49</text><text x="802" y="315" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text></g>
<g data-key="tB3" data-only="1"><text x="652" y="48" font-size="14" fill="#111111" text-anchor="start" font-weight="700">Б студентіне дейінгі қашықтық</text><text x="652" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">#</text><text x="692" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">қашықтық</text><text x="802" y="68" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">нәтиже</text><rect x="644" y="74" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="85" r="9" fill="#73B222"/><text x="660" y="89" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><text x="692" y="90" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1,41</text><text x="802" y="90" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><rect x="644" y="99" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="110" r="9" fill="#C30B0A"/><text x="660" y="114" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><text x="692" y="115" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3,61</text><text x="802" y="115" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><rect x="644" y="124" width="290" height="23" rx="4" fill="#EEF4FB" stroke="none" stroke-width="0"/><circle cx="660" cy="135" r="9" fill="#73B222"/><text x="660" y="139" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><text x="692" y="140" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,00</text><text x="802" y="140" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="160" r="9" fill="#C30B0A"/><text x="660" y="164" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><text x="692" y="165" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,10</text><text x="802" y="165" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="185" r="9" fill="#73B222"/><text x="660" y="189" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><text x="692" y="190" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,10</text><text x="802" y="190" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="210" r="9" fill="#73B222"/><text x="660" y="214" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text><text x="692" y="215" font-size="14" fill="#111111" text-anchor="start" font-weight="400">5,83</text><text x="802" y="215" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="235" r="9" fill="#73B222"/><text x="660" y="239" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><text x="692" y="240" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,22</text><text x="802" y="240" font-size="14" fill="#5F9420" text-anchor="start" font-weight="400">тапсырды</text><circle cx="660" cy="260" r="9" fill="#C30B0A"/><text x="660" y="264" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="692" y="265" font-size="14" fill="#111111" text-anchor="start" font-weight="400">9,49</text><text x="802" y="265" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="285" r="9" fill="#C30B0A"/><text x="660" y="289" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="692" y="290" font-size="14" fill="#111111" text-anchor="start" font-weight="400">11,00</text><text x="802" y="290" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text><circle cx="660" cy="310" r="9" fill="#C30B0A"/><text x="660" y="314" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="692" y="315" font-size="14" fill="#111111" text-anchor="start" font-weight="400">13,60</text><text x="802" y="315" font-size="14" fill="#9C0908" text-anchor="start" font-weight="400">тапсырмады</text></g>
<g data-key="v1" data-only="1"><text x="344.5" y="83" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">k = 1: ең жақыны тапсырды → «тапсырады»</text></g>
<g data-key="v3" data-only="1"><text x="344.5" y="83" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">k = 3: үштен екеуі тапсырды → «тапсырады»</text></g>
<g data-key="v7" data-only="1"><text x="344.5" y="83" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">k = 7: жетіден төртеуі тапсырды → «тапсырады»</text></g>
<g data-key="vb" data-only="1"><text x="344.5" y="83" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">Б, k = 3: үштен екеуі тапсырды → «тапсырады»</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="plane st A" data-focus="A">
      <div class="step-kicker">1-қадам · жаңа студент</div>
      <h4>А студенті деген кім</h4>
      <p>Алдыңғы мақалалардағы он студент: көлденең осьте дайындық сағаты, тік осьте босатқан сабақ саны, жасылдар тапсырды, қызылдар тапсырмады. Ақ дөңгелекпен жаңа А студенті белгіленген: 11 сағат дайындық, 1 босатқан сабақ.</p>
<p>Шешім ағашы мұндай студент туралы сұрақтар қоятын. Жақын көршілер әдісі (k nearest neighbors, kNN) оңайырақ жұмыс істейді: оған ең ұқсас студенттерді тауып, олардың тапсырған-тапсырмағанын қарайды.</p>
    </div>
    <div class="step-panel" data-on="plane spA st A tA" data-focus="spA tA">
      <div class="step-kicker">2-қадам · қашықтықтар</div>
      <h4>Ұқсастық қашықтықпен өлшенеді</h4>
      <p>Ұқсастық осы жазықтықтағы қашықтықпен өлшенеді. 4-студентке дейін (8 сағат, 1 босатқан сабақ): <span class="math-inline" data-tex="\sqrt{(11 - 8)^2 + (1 - 1)^2} = 3"></span>. 7-студентке дейін (14 сағат, 2 босатқан сабақ): <span class="math-inline" data-tex="\sqrt{3^2 + 1^2} \approx 3{,}16"></span>.</p>
<p>Оң жақта барлық он қашықтық өсу ретімен берілген. Жазықтықтың екі осі бірдей масштабта салынған, сондықтан суреттегі қашықтық формуладағы қашықтықпен сәйкес келеді.</p>
    </div>
    <div class="step-panel" data-on="plane c1 s1 st h1 A tA1 v1" data-focus="c1 h1 tA1 v1">
      <div class="step-kicker">3-қадам · k = 1</div>
      <h4>Бір ең жақын көрші</h4>
      <p><span class="math-inline" data-tex="k = 1"></span> болғанда жауап ең ұқсас студенттен алынады. Ол 4-студент: 8 сағат дайындалып, бір сабақ босатып, емтиханды тапсырған. Демек, жауап «тапсырады».</p>
<p>Үзік сызықты шеңбер ең жақын көрші арқылы өтеді: оның ішінде басқа ешкім жоқ.</p>
    </div>
    <div class="step-panel" data-on="plane c3 s3 st h3 A tA3 v3" data-focus="c3 h3 tA3 v3">
      <div class="step-kicker">4-қадам · k = 3</div>
      <h4>Үш көрші дауыс береді</h4>
      <p><span class="math-inline" data-tex="k = 3"></span> болғанда шеңбер үшінші көршіге дейін кеңейеді. Ішінде тапсырған 4 және 7-студенттер және тапсырмаған 6-студент бар: ол 12 сағат дайындалған, бірақ 5 сабақ босатқан. Екі дауыс бір дауысқа қарсы: «тапсырады».</p>
<p>Бір көрші кездейсоқ ерекше жағдай болып шығуы мүмкін. Бірнеше көрші ондай кездейсоқтықты тегістейді.</p>
    </div>
    <div class="step-panel" data-on="plane c7 s7 st h7 A tA7 v7" data-focus="c7 h7 tA7 v7">
      <div class="step-kicker">5-қадам · k = 7</div>
      <h4>Жеті көрші</h4>
      <p><span class="math-inline" data-tex="k = 7"></span> болғанда шеңберге 3 және 9-студенттер де кіреді. Олар 6 және 18 сағат дайындалған, А-ға мүлде ұқсамайды. Есеп 4 : 3, жауап әлі де «тапсырады», бірақ басымдық жоғалуға жақын.</p>
<p>Бесінші және алтыншы орынды 5 және 8-студенттер бөліседі: екеуі де <span class="math-inline" data-tex="\sqrt{50} \approx 7{,}07"></span> қашықтықта. <span class="math-inline" data-tex="k = 5"></span> болса, екеуінің бірін таңдауға тура келер еді, ал олар әртүрлі кластан, сондықтан жауап осы таңдауға байланысты. sklearn қайсысын алатыны көршілерді іздеу алгоритміне байланысты: қашықтықтар тең болғанда реттілікке кепілдік жоқ.</p>
    </div>
    <div class="step-panel" data-on="plane cb sb st hb B tB3 vb" data-focus="cb hb tB3 vb">
      <div class="step-kicker">6-қадам · Б студенті</div>
      <h4>Екінші жаңа студент</h4>
      <p>Б студенті: 15 сағат және 7 босатқан сабақ. Ең жақыны 8-студент (16 сағат, 6 босатқан сабақ, тапсырды), одан кейін 6 (тапсырмады) және 9 (тапсырды). <span class="math-inline" data-tex="k = 3"></span> болғанда жауап «тапсырады».</p>
<p>Алдыңғы мақаладағы орман да екеуіне «тапсырады» деген: 100 дауыстың 70-і және 66-сы. Мұнда жауаптар оқытусыз алынды: модель он студенттің өзінен және дауыс беру ережесінен тұрады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


<p>
  kNN-де әдеттегі мағынадағы оқыту жоқ: модель салмақ таңдамайды, ағаш та құрмайды, тек барлық студентті сақтайды. Бүкіл жұмыс болжам кезінде орындалады: қашықтықтарды есептеу, ең жақын k көршіні таңдау, дауыстарды санау. Сондықтан kNN жалқау әдіс деп аталады.
</p>


## 2-бөлім. Қашықтық

<p>
  Екі студенттің ұқсастығы олардың нүктелерінің арақашықтығымен өлшенеді. Кәдімгі евклидтік қашықтық Пифагор теоремасы бойынша кесіндінің ұзындығына тең:
</p>

<div class="math-display" data-tex="d(p, q) = \sqrt{(p_1 - q_1)^2 + (p_2 - q_2)^2}"></div>

<p>
  Манхэттендік қашықтық осьтер бойынша айырмаларды квадраттамай қосады, қала кварталдарымен жүрген жол сияқты: <span class="math-inline" data-tex="|p_1 - q_1| + |p_2 - q_2|"></span>. А-дан барлық он студентке дейінгі қашықтықтар:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Сағат</th><th>Босатқан сабақ</th><th>А-ға дейінгі евклидтік қашықтық</th><th>Манхэттендік</th><th>Тапсырды</th></tr>
  <tr class="hl"><td>4</td><td>8</td><td>1</td><td><span class="math-inline" data-tex="\sqrt{9 + 0} = 3{,}00"></span></td><td>3</td><td>иә</td></tr>
  <tr class="hl"><td>7</td><td>14</td><td>2</td><td><span class="math-inline" data-tex="\sqrt{9 + 1} = 3{,}16"></span></td><td>4</td><td>иә</td></tr>
  <tr class="hl"><td>6</td><td>12</td><td>5</td><td><span class="math-inline" data-tex="\sqrt{1 + 16} = 4{,}12"></span></td><td>5</td><td>жоқ</td></tr>
  <tr><td>3</td><td>6</td><td>4</td><td><span class="math-inline" data-tex="\sqrt{25 + 9} = 5{,}83"></span></td><td>8</td><td>жоқ</td></tr>
  <tr><td>5</td><td>10</td><td>8</td><td><span class="math-inline" data-tex="\sqrt{1 + 49} = 7{,}07"></span></td><td>8</td><td>жоқ</td></tr>
  <tr><td>8</td><td>16</td><td>6</td><td><span class="math-inline" data-tex="\sqrt{25 + 25} = 7{,}07"></span></td><td>10</td><td>иә</td></tr>
  <tr><td>9</td><td>18</td><td>3</td><td><span class="math-inline" data-tex="\sqrt{49 + 4} = 7{,}28"></span></td><td>9</td><td>иә</td></tr>
  <tr><td>1</td><td>2</td><td>3</td><td><span class="math-inline" data-tex="\sqrt{81 + 4} = 9{,}22"></span></td><td>11</td><td>жоқ</td></tr>
  <tr><td>2</td><td>4</td><td>7</td><td><span class="math-inline" data-tex="\sqrt{49 + 36} = 9{,}22"></span></td><td>13</td><td>жоқ</td></tr>
  <tr><td>10</td><td>20</td><td>4</td><td><span class="math-inline" data-tex="\sqrt{81 + 9} = 9{,}49"></span></td><td>12</td><td>иә</td></tr>
</table></div>


<p>
  Екі қашықтықта да ең жақын үштік бірдей: 4, 7, 6. Әрі қарай реті өзгереді: Манхэттен бойынша 3 және 5-студенттер тең, Евклид бойынша 3-студент айтарлықтай жақын. Б студентінде айырма жауаптың өзінен көрінеді: Манхэттен бойынша үшінші орынды 5 және 7-студенттер бөліседі, екеуі де 6 қашықтықта, жауап үштікке қайсысы кіретініне байланысты. Әдепкі баптаулармен sklearn тапсырмаған 5-студентті алып, <span class="math-inline" data-tex="k = 3"></span> болғанда «тапсырмайды» деп жауап береді; <code>algorithm="brute"</code> параметрімен 7-студентті алып, «тапсырады» дейді. Евклид бойынша 9-студент екеуінен де жақын, сондықтан жауап әрқашан «тапсырады». Басқа да өлшемдер бар: мәтіндер үшін косинустық, «иә немесе жоқ» белгілері үшін Хэмминг және Жаккар өлшемдері. Олар <a href="article.html?slug=similarity-measures">«Ұқсастық өлшемдері» мақаласында</a> талданған.
</p>

<p>
  Интерактивте жаңа студентті кез келген нүктеге қоюға болады. Фон жазықтықтың әр нүктесіндегі студентке модель қандай жауап беретінін көрсетеді: осылайша kNN «тапсырады» мен «тапсырмайды» арасына жүргізетін шекара көрінеді. Масштаб батырмалары 4-бөлімде керек болады.
</p>


<div class="dt-live" id="knnLive">
  <div class="dt-live-head"><strong>Интерактив: жаңа студенттің көршілері</strong>
    <p>Жаңа студентті қою үшін жазықтықты басыңыз немесе нүктені сүйреңіз. Фон модельдің әр нүктедегі студентке беретін жауабын көрсетеді: жасыл «тапсырады», қызыл «тапсырмайды».</p></div>
  <div class="thr-fig"><svg id="knnSvg" viewBox="0 0 620 330" role="img" aria-label="Сағат пен босатқан сабақ жазықтығы, жаңа студенттің көршілері" style="touch-action: pan-y; cursor: crosshair; user-select: none; -webkit-user-select: none"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="knnK"><span>көршілер саны k</span><output id="knnKv">3</output></label>
        <input id="knnK" type="range" min="1" max="9" step="1" value="3"></div>
      <div class="rm-modes" data-group="kind"><button type="button" data-kind="euclid" aria-pressed="true">евклидтік</button><button type="button" data-kind="manh" aria-pressed="false">манхэттендік</button></div>
      <div class="rm-modes" data-group="scale"><button type="button" data-scale="raw" aria-pressed="true">сағат</button><button type="button" data-scale="min" aria-pressed="false">минут</button><button type="button" data-scale="std" aria-pressed="false">стандарттау</button></div>
      <div class="dt-presets"><button type="button" data-q="11,1">А студенті</button><button type="button" data-q="15,7">Б студенті</button></div>
    </div>
    <div class="dt-metrics" style="grid-column: span 2">
      <div class="dt-metric is-main"><span>жауап</span><strong id="knnAns">—</strong></div>
      <div class="dt-metric"><span>«тапсырады» дауыстары</span><strong id="knnVotes">—</strong></div>
      <div class="dt-metric"><span>1/қашықтық салмағымен</span><strong id="knnW">—</strong></div>
      <div class="dt-metric" style="grid-column: 1 / -1"><span>көршілер ретімен</span><div class="knn-list" id="knnList">—</div></div>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('knnSvg');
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
  var OX = 50, OY = 290, U = 25;
  function px(h) { return OX + h * U; }
  function py(a) { return OY - a * U; }
  function plane(svg) {
    svg.appendChild(el('rect', {x: px(0), y: py(10), width: 22 * U, height: 10 * U, fill: 'none', stroke: '#D8D4C8', 'stroke-width': 1.2}));
    for (var h = 0; h <= 22; h += 2) svg.appendChild(el('text', {x: px(h), y: py(0) + 17, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, String(h)));
    for (var a = 0; a <= 10; a += 2) svg.appendChild(el('text', {x: px(0) - 7, y: py(a) + 4, 'text-anchor': 'end', 'font-size': 11, fill: '#5E5850'}, String(a)));
    svg.appendChild(el('text', {x: px(22), y: py(0) + 34, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'дайындық сағаты'));
    svg.appendChild(el('text', {x: px(0), y: py(10) - 8, 'font-size': 12, fill: '#5E5850'}, 'босатқан сабақ'));
  }
  var D = {"X": [[2, 3], [4, 7], [6, 4], [8, 1], [10, 8], [12, 5], [14, 2], [16, 6], [18, 3], [20, 4]], "y": [0, 0, 0, 1, 0, 0, 1, 1, 1, 1]};
  var q = [11, 1], k = 3, kind = 'euclid', scale = 'raw', drag = false;
  var SC = {raw: [1, 1], min: [60, 1], std: [1 / 5.7446, 1 / 2.1]};
  function dist(a, b) {
    var s = SC[scale], dx = (a[0] - b[0]) * s[0], dy = (a[1] - b[1]) * s[1];
    return kind === 'euclid' ? Math.sqrt(dx * dx + dy * dy) : Math.abs(dx) + Math.abs(dy);
  }
  function neigh(p) {
    var o = D.X.map(function (x, i) { return [Math.round(dist(x, p) * 1e9) / 1e9, i]; });
    o.sort(function (a, b) { return a[0] - b[0] || a[1] - b[1]; });
    return o.slice(0, k);
  }
  function vote(nb) { var s = 0; nb.forEach(function (n) { s += D.y[n[1]]; }); return s; }
  function update() {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 620, height: 330, fill: '#FFFFFF'}));
    for (var gx = 0; gx < 44; gx++) for (var gy = 0; gy < 20; gy++) {
      var c = [gx * 0.5 + 0.25, gy * 0.5 + 0.25], v = vote(neigh(c));
      var fill = 2 * v > k ? '#E3F0D2' : (2 * v < k ? '#F8DCDC' : '#ECEAE4');
      svg.appendChild(el('rect', {x: px(gx * 0.5), y: py(gy * 0.5 + 0.5), width: U * 0.5 + 0.4, height: U * 0.5 + 0.4, fill: fill}));
    }
    plane(svg);
    var nb = neigh(q), r = nb[nb.length - 1][0], s = SC[scale];
    var rx = r / s[0] * U, ry = r / s[1] * U;
    var shape = kind === 'euclid'
      ? el('ellipse', {cx: px(q[0]), cy: py(q[1]), rx: rx, ry: ry})
      : el('polygon', {points: [[px(q[0]) - rx, py(q[1])], [px(q[0]), py(q[1]) - ry], [px(q[0]) + rx, py(q[1])], [px(q[0]), py(q[1]) + ry]].map(function (p) { return p.join(','); }).join(' ')});
    shape.setAttribute('fill', '#3576C0'); shape.setAttribute('fill-opacity', '0.07'); shape.setAttribute('stroke', '#3576C0');
    shape.setAttribute('stroke-width', '2'); shape.setAttribute('stroke-dasharray', '6 4');
    var clip = el('clipPath', {id: 'knnClip'}); clip.appendChild(el('rect', {x: px(0), y: py(10), width: 22 * U, height: 10 * U}));
    svg.appendChild(clip); var gg = el('g', {'clip-path': 'url(#knnClip)'}); gg.appendChild(shape); svg.appendChild(gg);
    nb.forEach(function (n) { var x = D.X[n[1]]; svg.appendChild(el('line', {x1: px(q[0]), y1: py(q[1]), x2: px(x[0]), y2: py(x[1]), stroke: '#2A5E9B', 'stroke-width': 2})); });
    D.X.forEach(function (x, i) {
      if (nb.some(function (n) { return n[1] === i; })) svg.appendChild(el('circle', {cx: px(x[0]), cy: py(x[1]), r: 15, fill: 'none', stroke: '#2A5E9B', 'stroke-width': 2.4}));
      svg.appendChild(el('circle', {cx: px(x[0]), cy: py(x[1]), r: 10.5, fill: D.y[i] ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: px(x[0]), y: py(x[1]) + 4, 'text-anchor': 'middle', 'font-size': 11, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
    svg.appendChild(el('circle', {cx: px(q[0]), cy: py(q[1]), r: 9, fill: '#FFFFFF', stroke: '#3576C0', 'stroke-width': 3}));
    var v = vote(nb), wp = 0, wt = 0, exact = nb.filter(function (n) { return n[0] === 0; });
    (exact.length ? exact : nb).forEach(function (n) { var w = exact.length ? 1 : 1 / n[0]; wt += w; wp += w * D.y[n[1]]; });
    document.getElementById('knnKv').textContent = k;
    var ans = 2 * v > k ? 'тапсырады' : (2 * v < k ? 'тапсырмайды' : 'тең түсті');
    document.getElementById('knnAns').textContent = ans + (ans === 'тең түсті' ? ' (sklearn: «тапсырмайды»)' : '');
    document.getElementById('knnVotes').textContent = v + ' / ' + k + ' = ' + fmt(v / k, 2);
    document.getElementById('knnW').textContent = 'P(тапсырады) = ' + fmt(wp / wt, 2);
    document.getElementById('knnList').innerHTML = nb.map(function (n) {
      return 'студент ' + (n[1] + 1) + ' · ' + fmt(n[0], scale === 'min' ? 1 : 2) + ' · ' + (D.y[n[1]] ? '<b class="p">тапсырды</b>' : '<b class="f">тапсырмады</b>');
    }).join('<br>') + '<br>жаңа студент: ' + fmt(q[0], 1) + ' сағ, ' + fmt(q[1], 1) + ' босатқан сабақ';
  }
  function fromEvent(ev) {
    var r = svg.getBoundingClientRect(), x = (ev.clientX - r.left) * 620 / r.width, y = (ev.clientY - r.top) * 330 / r.height;
    q = [Math.max(0, Math.min(22, Math.round((x - OX) / U * 2) / 2)), Math.max(0, Math.min(10, Math.round((OY - y) / U * 2) / 2))];
    update();
  }
  svg.addEventListener('pointerdown', function (ev) { drag = true; svg.setPointerCapture(ev.pointerId); fromEvent(ev); });
  svg.addEventListener('pointermove', function (ev) { if (drag) fromEvent(ev); });
  svg.addEventListener('pointerup', function () { drag = false; });
  svg.addEventListener('pointercancel', function () { drag = false; });
  document.getElementById('knnK').addEventListener('input', function () { k = +this.value; update(); });
  function seg(attr, set) {
    document.querySelectorAll('#knnLive [data-' + attr + ']').forEach(function (b) {
      b.addEventListener('click', function () { set(b.getAttribute('data-' + attr));
        document.querySelectorAll('#knnLive [data-' + attr + ']').forEach(function (o) { o.setAttribute('aria-pressed', String(o === b)); }); update(); });
    });
  }
  seg('kind', function (v) { kind = v; }); seg('scale', function (v) { scale = v; });
  document.querySelectorAll('#knnLive [data-q]').forEach(function (b) { b.addEventListener('click', function () { q = b.getAttribute('data-q').split(',').map(Number); update(); }); });
  update();
})();
</script>


<p>
  <span class="math-inline" data-tex="k = 1"></span> болғанда шекара әртүрлі кластағы көрші студенттердің дәл ортасынан өтеді: жазықтықтың әр нүктесі ең жақын студенттің жауабын алады, ал жазықтық он студенттің әрқайсысының айналасындағы аймақтарға бөлінеді (Вороной диаграммасы). Манхэттендік қашықтықта жаңа студенттің маңайы ромб, евклидтік қашықтықта дөңгелек пішінді болады.
</p>


## 3-бөлім. Дауыс беру, тең түсу және ықтималдық

<p>
  kNN жауабы k көрші дауысының көпшілігімен анықталады. Дауыстардың үлесі ықтималдықтың бағасы болады: А үшін <span class="math-inline" data-tex="k = 3"></span> болғанда үш көршінің екеуі тапсырған, <span class="math-inline" data-tex="P(\text{тапсырады}) = 2/3"></span>. sklearn-де <code>predict_proba</code> осы санды қайтарады.
</p>

<p>
  <b>Жұп k дауыстарды тең түсіруі мүмкін.</b> <span class="math-inline" data-tex="k = 2"></span> немесе <span class="math-inline" data-tex="k = 4"></span> болғанда дауыстар тең бөлініп қалуы мүмкін. Мұндайда sklearn белгісі кіші класты таңдайды, бізде ол «тапсырмады». Сондықтан екі класс үшін әдетте тақ k алынады.
</p>

<p>
  <b>Қашықтық бойынша салмақтар.</b> А-ға ең жақын 4 және 7-студенттер 3 және 3,16 қашықтықта, ал 6-студент 4,12 қашықтықта тұр. Жақындарға көбірек сенген орынды. Әр көршіге <span class="math-inline" data-tex="1/d"></span> салмағын берсек, «тапсырады» үлесі мынадай болады:
</p>

<div class="math-display" data-tex="P(\text{тапсырады}) = \frac{1/3 + 1/3{,}16}{1/3 + 1/3{,}16 + 1/4{,}12} = \frac{0{,}650}{0{,}892} \approx 0{,}728"></div>

<p>
  Б-ға ең жақын 8-студент тіпті қасында, 1,41 қашықтықта тұр, салмақтармен «тапсырады» үлесі 0,667-ден 0,766-ға өседі. sklearn-де бұл <code>weights="distance"</code>. Салмақтау дауыстардың тең түсуін де дерлік жояды.
</p>


## 4-бөлім. Белгілердің масштабы

<p>
  Қашықтық әртүрлі белгілер бойынша айырмаларды бір бірлікпен өлшенгендей қосады. Дайындықты сағаттың орнына минутпен жазайық. Модель де, деректер де сол күйі, бірақ 3 сағаттық айырма 180 минутқа айналады, ал 4 босатқан сабақтық айырма төрт болып қала береді. Босатқан сабақтар қашықтыққа әсер етпейді десе де болады.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Белгілер қалай жазылған</th><th>А-ға ең жақын үшеуі</th><th>«Тапсырады» дауыстары</th><th>Жауап</th></tr>
  <tr><td>сағат пен босатқан сабақ</td><td>4, 7, 6</td><td>3-тен 2</td><td>тапсырады</td></tr>
  <tr><td>минут пен босатқан сабақ</td><td>6, 5, 4</td><td>3-тен 1</td><td>тапсырмайды</td></tr>
  <tr><td>стандарттаудан кейінгі минут пен босатқан сабақ</td><td>4, 7, 9</td><td>3-тен 3</td><td>тапсырады</td></tr>
</table></div>


<p>
  Минутпен жазғанда А-ға ең жақындары 6 және 5-студенттер болады: олардың дайындығы 12 және 10 сағат, А-мен дерлік бірдей, бірақ 5 және 8 сабақ босатқан. Екеуі де тапсырмаған, жауап «тапсырмайды» болып өзгереді. 2-бөлімдегі интерактивте «минут» батырмасын басыңыз: шеңбер жіңішке тік эллипске созылады, ал шекара тік жолақтарға айналады, өйткені модель тек сағатқа қарайды.
</p>

<p>
  Мұны стандарттау түзетеді: әр белгіден орташа мәні шегеріліп, стандартты ауытқуға бөлінеді,
</p>

<div class="math-display" data-tex="z = \frac{x - \bar x}{s}"></div>

<p>
  Біздің студенттерде сағаттың орташасы 11, ауытқуы 5,74, босатқан сабақтікі 4,3 және 2,1. Стандарттаудан кейін өлшем бірлігі маңызды емес: сағат та, минут та бірдей нәтиже береді. А-ға ең жақыны 4, 7 және 9-студенттер, үшеуі де тапсырған. Синтетикалық студенттерде <span class="math-inline" data-tex="k = 15"></span> болғанда минутпен дәлдік стандарттаусыз 0,81, стандарттаумен 0,867, сағатпен жазғандағыдай.
</p>

<p>
  sklearn-де стандарттау модельдің алдына тізбекке қойылады: <code>make_pipeline(StandardScaler(), KNeighborsClassifier())</code>. Сонда орташа мән мен ауытқу тек оқыту деректері бойынша есептеліп, жаңа студенттерге де дәл солай қолданылады.
</p>


## 5-бөлім. k қалай таңдалады

<p>
  Он студентте әділ тексерейік: әрқайсысын қалған тоғызы бойынша болжаймыз (leave-one-out). <span class="math-inline" data-tex="k = 1"></span>, 3 және 5 болғанда 10 жауаптың 8-і дұрыс. <span class="math-inline" data-tex="k = 1"></span> болғанда 4 және 7-студенттерден, үлкенірек k-да 4 және 6-студенттерден қателеседі: 4-студент айналасындағылардың көбі тапсырмаса да тапсырған, ал 6-студент тапсырғандардың ортасында тұрып тапсырмаған.
</p>

<p>
  <span class="math-inline" data-tex="k = 9"></span> болғанда 10-нан 0 шығады. Тексерілетін студентсіз тоғызы қалады: төртеуі оның класынан, бесеуі басқа кластан. Тоғыз көрші қалғандардың бәрін қамтиды, сондықтан көпшілік әрқашан басқа класта. Тым үлкен k кезінде kNN «көпшілік қалай болса, солай» деп жауап береді, ал мұнда жауап оның үстіне керісінше шығады.
</p>

<p>
  Он студентпен қисық сызу мүмкін емес, сондықтан біздікіндей етіп жасалған жүз синтетикалық студент алып, бес мың жаңа студентте тексереміз.
</p>


<div class="dt-live" id="bndLive">
  <div class="dt-live-head"><strong>Интерактив: көршілер саны және шешім шекарасы</strong>
    <p>Біздікіндей етіп жасалған жүз синтетикалық студент. k мәнін жылжытыңыз: фон модель жауаптарын, картаның астындағы график оқыту студенттеріндегі және жаңа студенттердегі дәлдікті көрсетеді.</p></div>
  <div class="thr-fig"><svg id="bndSvg" viewBox="0 0 620 330" role="img" aria-label="Синтетикалық студенттердегі kNN шешім шекарасы"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="bndK"><span>көршілер саны k</span><output id="bndKv">15</output></label>
        <input id="bndK" type="range" min="0" max="12" step="1" value="6"></div>
      <div class="dt-presets"><button type="button" data-i="0">k = 1</button><button type="button" data-i="6">k = 15</button><button type="button" data-i="12">k = 99</button></div>
      <div class="dt-metrics">
        <div class="dt-metric"><span>оқытуда</span><strong id="bndTr">—</strong></div>
        <div class="dt-metric is-main"><span>жаңаларда</span><strong id="bndTe">—</strong></div>
      </div>
    </div>
    <div style="grid-column: span 2"><div><svg id="bndCurve" viewBox="0 0 300 200" role="img" aria-label="k-ға байланысты дәлдік"></svg></div>
      <p class="dt-note">Дәлдік 100 студенттен тұратын 30 оқыту жиыны бойынша орташаланған, 5000 жаңа студентте тексерілген. Карта бір жиын үшін салынған. Белгілер стандартталған.</p></div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('bndSvg'), cv = document.getElementById('bndCurve');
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
  var OX = 50, OY = 290, U = 25;
  function px(h) { return OX + h * U; }
  function py(a) { return OY - a * U; }
  function plane(svg) {
    svg.appendChild(el('rect', {x: px(0), y: py(10), width: 22 * U, height: 10 * U, fill: 'none', stroke: '#D8D4C8', 'stroke-width': 1.2}));
    for (var h = 0; h <= 22; h += 2) svg.appendChild(el('text', {x: px(h), y: py(0) + 17, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, String(h)));
    for (var a = 0; a <= 10; a += 2) svg.appendChild(el('text', {x: px(0) - 7, y: py(a) + 4, 'text-anchor': 'end', 'font-size': 11, fill: '#5E5850'}, String(a)));
    svg.appendChild(el('text', {x: px(22), y: py(0) + 34, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'дайындық сағаты'));
    svg.appendChild(el('text', {x: px(0), y: py(10) - 8, 'font-size': 12, fill: '#5E5850'}, 'босатқан сабақ'));
  }
  var D = {"X": [[14.01, 4.8], [5.94, 2.32], [0.9, 8.02], [0.36, 9.24], [17.89, 2.66], [20.08, 5.39], [13.35, 4.43], [16.05, 9.31], [11.96, 0.41], [20.57, 7.32], [17.95, 6.14], [0.06, 0.28], [18.86, 7.19], [0.74, 0.16], [16.05, 7.58], [3.86, 5.13], [18.99, 9.29], [11.91, 0.66], [6.59, 8.41], [9.3, 0.67], [0.62, 3.44], [2.73, 4.3], [14.75, 9.66], [14.24, 5.62], [13.54, 2.59], [8.44, 2.42], [21.94, 8.88], [21.58, 2.26], [15.08, 1.25], [14.31, 2.88], [15.15, 5.86], [8.56, 5.54], [2.97, 8.1], [15.87, 5.6], [11.56, 2.88], [6.83, 4.13], [10.69, 8.18], [19.57, 6.27], [20.55, 9.59], [7.87, 3.69], [12.57, 5.53], [7.08, 5.94], [13.07, 8.48], [7.43, 1.45], [8.62, 4.07], [19.59, 9.1], [5.0, 0.43], [13.71, 8.23], [1.85, 4.15], [18.32, 8.3], [17.32, 0.1], [5.27, 3.65], [19.28, 0.79], [1.29, 6.53], [7.39, 2.74], [3.31, 7.03], [9.91, 9.44], [17.52, 1.27], [5.07, 8.65], [1.14, 0.59], [8.9, 3.81], [4.37, 4.3], [2.0, 4.89], [12.77, 9.76], [6.57, 7.76], [14.78, 3.09], [4.39, 2.7], [20.73, 8.63], [8.03, 8.81], [2.32, 5.11], [13.84, 3.44], [20.4, 9.95], [9.69, 3.16], [21.0, 1.83], [11.0, 8.8], [9.36, 8.12], [13.64, 6.68], [21.89, 9.58], [20.88, 9.26], [10.12, 7.48], [16.67, 8.61], [10.94, 2.47], [11.64, 1.41], [17.29, 6.7], [9.12, 7.15], [16.16, 1.67], [15.65, 3.96], [20.51, 9.1], [2.53, 5.61], [16.04, 5.78], [20.4, 1.94], [21.29, 5.26], [0.32, 5.23], [19.0, 0.89], [21.59, 9.82], [21.06, 5.71], [3.27, 0.06], [21.4, 7.73], [19.58, 9.78], [18.09, 5.9]], "y": [1, 1, 0, 0, 1, 1, 0, 1, 1, 1, 1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 1, 0, 1, 1, 0, 1, 1, 0, 0, 0, 1, 0, 0, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1], "curve": [[1, 1.0, 0.828], [3, 0.921, 0.851], [5, 0.904, 0.86], [7, 0.894, 0.864], [9, 0.894, 0.865], [11, 0.894, 0.866], [15, 0.89, 0.867], [21, 0.887, 0.867], [31, 0.881, 0.862], [41, 0.875, 0.86], [51, 0.87, 0.854], [71, 0.844, 0.82], [99, 0.569, 0.531]], "bayes": 0.8822, "lr": 0.8751599999999998};
  var n = D.X.length, mh = 0, ma = 0, sh = 0, sa = 0;
  D.X.forEach(function (x) { mh += x[0] / n; ma += x[1] / n; });
  D.X.forEach(function (x) { sh += (x[0] - mh) * (x[0] - mh) / n; sa += (x[1] - ma) * (x[1] - ma) / n; });
  sh = Math.sqrt(sh); sa = Math.sqrt(sa);
  var KS = D.curve.map(function (c) { return c[0]; }), R = document.getElementById('bndK');
  function pred(p, k) {
    var d = D.X.map(function (x, i) { var dx = (x[0] - p[0]) / sh, dy = (x[1] - p[1]) / sa; return [dx * dx + dy * dy, i]; });
    d.sort(function (a, b) { return a[0] - b[0] || a[1] - b[1]; });
    var v = 0; for (var j = 0; j < k; j++) v += D.y[d[j][1]];
    return v / k;
  }
  function curve(ix) {
    while (cv.firstChild) cv.removeChild(cv.firstChild);
    var L = 40, Rr = 290, T = 14, B = 170, ymin = 0.5, ymax = 1.0;
    function cx(i) { return L + i / (KS.length - 1) * (Rr - L); }
    function cy(v) { return B - (v - ymin) / (ymax - ymin) * (B - T); }
    cv.appendChild(el('rect', {x: 0, y: 0, width: 300, height: 200, fill: '#FFFFFF'}));
    [0.5, 0.75, 1].forEach(function (v) {
      cv.appendChild(el('line', {x1: L, y1: cy(v), x2: Rr, y2: cy(v), stroke: '#F1EEE6'}));
      cv.appendChild(el('text', {x: L - 5, y: cy(v) + 4, 'text-anchor': 'end', 'font-size': 10, fill: '#5E5850'}, fmt(v, 2)));
    });
    cv.appendChild(el('line', {x1: L, y1: cy(D.bayes), x2: Rr, y2: cy(D.bayes), stroke: '#8A8478', 'stroke-dasharray': '4 3'}));
    cv.appendChild(el('text', {x: Rr, y: cy(D.bayes) - 4, 'text-anchor': 'end', 'font-size': 9, fill: '#8A8478'}, 'шек ' + fmt(D.bayes, 3)));
    [[1, '#A8A296', 'оқыту'], [2, '#3576C0', 'жаңалар']].forEach(function (s) {
      cv.appendChild(el('path', {d: D.curve.map(function (c, i) { return (i ? 'L' : 'M') + cx(i) + ' ' + cy(c[s[0]]); }).join(' '), fill: 'none', stroke: s[1], 'stroke-width': 2.4}));
    });
    cv.appendChild(el('text', {x: cx(0) + 4, y: cy(1) + 12, 'font-size': 10, fill: '#8A8478'}, 'оқыту'));
    cv.appendChild(el('text', {x: cx(4), y: cy(D.curve[4][2]) + 16, 'font-size': 10, fill: '#2A5E9B', 'font-weight': 700}, 'жаңа студенттер'));
    cv.appendChild(el('line', {x1: cx(ix), y1: T, x2: cx(ix), y2: B, stroke: '#C29E08', 'stroke-width': 2}));
    [1, 2].forEach(function (s) { cv.appendChild(el('circle', {cx: cx(ix), cy: cy(D.curve[ix][s]), r: 4.5, fill: s === 1 ? '#A8A296' : '#2A5E9B'})); });
    KS.forEach(function (k, i) { if ([1, 5, 15, 51, 99].indexOf(k) >= 0) cv.appendChild(el('text', {x: cx(i), y: B + 14, 'text-anchor': 'middle', 'font-size': 10, fill: '#5E5850'}, String(k))); });
    cv.appendChild(el('text', {x: Rr, y: B + 28, 'text-anchor': 'end', 'font-size': 10, fill: '#5E5850'}, 'k'));
  }
  function update() {
    var ix = +R.value, k = KS[ix];
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 620, height: 330, fill: '#FFFFFF'}));
    for (var gx = 0; gx < 44; gx++) for (var gy = 0; gy < 20; gy++) {
      var p = pred([gx * 0.5 + 0.25, gy * 0.5 + 0.25], k);
      svg.appendChild(el('rect', {x: px(gx * 0.5), y: py(gy * 0.5 + 0.5), width: U * 0.5 + 0.4, height: U * 0.5 + 0.4, fill: p > 0.5 ? '#E3F0D2' : (p < 0.5 ? '#F8DCDC' : '#ECEAE4')}));
    }
    plane(svg);
    D.X.forEach(function (x, i) { svg.appendChild(el('circle', {cx: px(x[0]), cy: py(x[1]), r: 4.2, fill: D.y[i] ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1})); });
    document.getElementById('bndKv').textContent = k;
    document.getElementById('bndTr').textContent = fmt(D.curve[ix][1], 3);
    document.getElementById('bndTe').textContent = fmt(D.curve[ix][2], 3);
    curve(ix);
  }
  R.addEventListener('input', update);
  document.querySelectorAll('#bndLive [data-i]').forEach(function (b) { b.addEventListener('click', function () { R.value = b.getAttribute('data-i'); update(); }); });
  update();
})();
</script>


<p>
  <span class="math-inline" data-tex="k = 1"></span> болғанда оқыту студенттеріндегі дәлдік 1,000: әр студенттің ең жақын көршісі өзі болады. Жаңа студенттерде 0,828, бұл шамадан тыс үйрену: карта жеке студенттердің, соның ішінде кездейсоқ ерекшеліктердің айналасындағы аралшықтарға толы. k өскен сайын аралшықтар жоғалып, шекара тегістеледі, жаңалардағы дәлдік <span class="math-inline" data-tex="k"></span> 15-тен 21-ге дейін болғанда 0,867-ге жетеді. Одан әрі шекара тым дөрекі болады: <span class="math-inline" data-tex="k = 99"></span> болғанда модель барлығына дерлік бірдей жауап береді, дәлдік 0,531.
</p>

<p>
  Салыстыру үшін: логистикалық регрессия сол жиындарда 0,875 береді, ал бұл деректер үшін теориялық шек 0,882. Деректердегі шекара түзу сызық, сондықтан түзуді өзі жүргізетін модель мұнда kNN-нен сәл дәлірек.
</p>

<p>
  Іс жүзінде k ағаш тереңдігі сияқты кросс-валидациямен таңдалады. Жүз студентте нәтиже шулы: бір жиында <code>GridSearchCV</code> <span class="math-inline" data-tex="k = 51"></span> мәнін таңдап, жаңа студенттерде 0,851 шықты. k-ның 9-дан 31-ге дейінгі кең аралығы бірдей дерлік дәлдік береді, сондықтан нақты мәннен гөрі k-ның 1-ге де, n-ге де жақын болмағаны маңыздырақ.
</p>


## 6-бөлім. Регрессияға арналған kNN

<p>
  «Тапсырды ма, жоқ па» орнына балл керек болса, көршілердің балдары орташаланады. А-ның ең жақын үш көршісі балдары 58, 72 және 47 болатын 4, 7 және 6-студенттер, болжам <span class="math-inline" data-tex="(58 + 72 + 47)/3 = 59"></span>. Б үшін олар 8, 6 және 9-студенттер: <span class="math-inline" data-tex="(61 + 47 + 80)/3 \approx 62{,}7"></span>.
</p>

<p>
  Болжамды сызықпен салу үшін бір ғана белгіні, сағатты қалдырамыз. Сонда кез келген сағат саны үшін болжам сағаты ең жақын k студент балының орташасына тең.
</p>


<div class="dt-live" id="kregLive">
  <div class="dt-live-head"><strong>Интерактив: kNN балды болжайды</strong>
    <p>Дайындық сағатына байланысты емтихан балдары. Көк сызық сағаты кез келген студентке арналған kNN болжамын көрсетеді: сағаты ең жақын k студент балының орташасы. Қызыл үзік сызықпен қалдықтар белгіленген.</p></div>
  <div class="thr-fig"><svg id="kregSvg" viewBox="0 0 620 330" role="img" aria-label="Сағатқа байланысты балдар және kNN болжамы"></svg></div>
  <div class="thr-panel">
    <div class="dt-controls">
      <div class="dt-control"><label for="kregK"><span>көршілер саны k</span><output id="kregKv">3</output></label>
        <input id="kregK" type="range" min="1" max="10" step="1" value="3"></div>
      <div class="dt-presets"><button type="button" data-k="1">k = 1</button><button type="button" data-k="3">k = 3</button><button type="button" data-k="10">k = 10</button></div>
    </div>
    <div class="dt-metrics" style="grid-column: span 2">
      <div class="dt-metric"><span>сол студенттердегі MAE</span><strong id="kregTr">—</strong></div>
      <div class="dt-metric is-main"><span>әділ MAE (әрқайсысы өзінсіз)</span><strong id="kregTe">—</strong></div>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('kregSvg');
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
  var D = {"h": [2, 4, 6, 8, 10, 12, 14, 16, 18, 20], "s": [30, 22, 41, 58, 35, 47, 72, 61, 80, 84]};
  var R = document.getElementById('kregK');
  function sx(h) { return 60 + h / 22 * 520; }
  function sy(v) { return 290 - v / 100 * 260; }
  function predict(h, k, skip) {
    var o = [];
    D.h.forEach(function (x, i) { if (i !== skip) o.push([Math.round(Math.abs(x - h) * 1e9) / 1e9, i]); });
    o.sort(function (a, b) { return a[0] - b[0] || a[1] - b[1]; });
    if (o.length < k) return null;
    var s = 0; for (var j = 0; j < k; j++) s += D.s[o[j][1]];
    return s / k;
  }
  function update() {
    var k = +R.value;
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 620, height: 330, fill: '#FFFFFF'}));
    for (var v = 0; v <= 100; v += 20) {
      svg.appendChild(el('line', {x1: 60, y1: sy(v), x2: 580, y2: sy(v), stroke: v ? '#F1EEE6' : '#5E5850', 'stroke-width': v ? 1 : 1.2}));
      svg.appendChild(el('text', {x: 52, y: sy(v) + 4, 'text-anchor': 'end', 'font-size': 11, fill: '#5E5850'}, String(v)));
    }
    svg.appendChild(el('line', {x1: 60, y1: sy(0), x2: 60, y2: sy(100), stroke: '#5E5850', 'stroke-width': 1.2}));
    for (var h = 0; h <= 22; h += 2) svg.appendChild(el('text', {x: sx(h), y: sy(0) + 17, 'text-anchor': 'middle', 'font-size': 11, fill: '#5E5850'}, String(h)));
    svg.appendChild(el('text', {x: 580, y: sy(0) + 34, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'дайындық сағаты'));
    svg.appendChild(el('text', {x: 56, y: sy(100) - 10, 'font-size': 12, fill: '#5E5850'}, 'балл'));
    var pts = [];
    for (var x = 0; x <= 22.0001; x += 0.05) pts.push([x, predict(x, k, -1)]);
    svg.appendChild(el('path', {d: pts.map(function (p, i) { return (i ? 'L' : 'M') + sx(p[0]).toFixed(1) + ' ' + sy(p[1]).toFixed(1); }).join(' '), fill: 'none', stroke: '#3576C0', 'stroke-width': 3}));
    var tr = 0, te = 0, ok = true;
    D.h.forEach(function (h, i) {
      var p = predict(h, k, -1), l = predict(h, k, i);
      tr += Math.abs(D.s[i] - p) / 10;
      if (l === null) ok = false; else te += Math.abs(D.s[i] - l) / 10;
      svg.appendChild(el('line', {x1: sx(h), y1: sy(D.s[i]), x2: sx(h), y2: sy(p), stroke: '#C30B0A', 'stroke-width': 2.2, 'stroke-dasharray': '4 3'}));
      svg.appendChild(el('circle', {cx: sx(h), cy: sy(D.s[i]), r: 6.5, fill: '#C29E08', stroke: '#FFFFFF', 'stroke-width': 1.3}));
    });
    document.getElementById('kregKv').textContent = k;
    document.getElementById('kregTr').textContent = fmt(tr, 2);
    document.getElementById('kregTe').textContent = ok ? fmt(te, 2) : 'көбірек студент керек';
  }
  R.addEventListener('input', update);
  document.querySelectorAll('#kregLive [data-k]').forEach(function (b) { b.addEventListener('click', function () { R.value = b.getAttribute('data-k'); update(); }); });
  update();
})();
</script>


<p>
  <span class="math-inline" data-tex="k = 1"></span> болғанда сызық әр нүктеден баспалдақ болып өтеді, сол студенттердегі қате нөлге тең, бірақ әділ MAE 14,6 балл. Ең жақсы әділ қате <span class="math-inline" data-tex="k = 2"></span> болғанда: 11,4. <span class="math-inline" data-tex="k = 10"></span> болғанда барлық студент көрші болады, сызық 53 орташа балл деңгейіндегі көлденең түзуге айналады.
</p>

<p>
  kNN сызығы баспалдақтардан тұрады: болжам көршілер жиыны өзгергенде ғана өзгереді. kNN трендті деректердің шегінен әрі жалғастыра алмайды: 30 сағат дайындалған студентке ол сағаты ең көп үш студенттің орташа балын береді, түзу сызық сияқты одан жоғары балл бермейді.
</p>

<p>
  Екі белгімен, сағат және босатқан сабақпен, <span class="math-inline" data-tex="k = 3"></span> болғанда әділ MAE 7,9 балл, ал тек сағатпен 13,3: босатқан сабақтар балға айтарлықтай әсер етеді. sklearn-де көршілер регрессиясын <code>KNeighborsRegressor</code> орындайды.
</p>


## 7-бөлім. Белгілер көп болғанда

<p>
  kNN толығымен қашықтыққа сүйенеді: барлық белгі оған бірдей салмақпен кіреді. Сағат пен босатқан сабаққа емтиханға әсер етпейтін белгілерді, мысалы кездейсоқ сандарды қосайық. Ондай әр белгі қашықтыққа шу қосады, ең жақын көршілер сағаты мен босатқан сабағы емес, шуы ұқсас студенттер болып шығады. Жүз синтетикалық студент, стандарттау, <span class="math-inline" data-tex="k = 15"></span>:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Пайдасыз белгілер</th><th>0</th><th>2</th><th>5</th><th>10</th><th>20</th><th>50</th></tr>
  <tr><td>Жаңалардағы дәлдік, k = 15</td><td>0,867</td><td>0,840</td><td>0,807</td><td>0,774</td><td>0,733</td><td>0,663</td></tr>
</table></div>


<p>
  Елу артық белгі дәлдікті 0,867-ден 0,663-ке түсіреді. Ағаш мұндай белгілерді байқамайды десе де болады: ол сұрақтарды таңдайды, пайдасыз белгі туралы жай ғана сұрамайды. kNN таңдай алмайды.
</p>

<p>
  Екінші қиындық өлшемділік қарғысы (curse of dimensionality) деп аталады. Көпөлшемді кеңістікте қашықтықтар теңеседі: ең жақын нүкте ең алыс нүктемен дерлік бірдей алыста болып шығады. Бірлік кубтағы бес жүз кездейсоқ нүкте және бір сұрау нүктесі:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>Өлшем саны</th><th>Ең жақын нүкте</th><th>Ең алыс</th><th>Неше есе алыс</th></tr>
  <tr><td>2</td><td>0,030</td><td>1,272</td><td>41,73</td></tr>
  <tr><td>10</td><td>0,272</td><td>1,817</td><td>6,68</td></tr>
  <tr><td>100</td><td>3,277</td><td>4,609</td><td>1,41</td></tr>
  <tr><td>1000</td><td>12,077</td><td>13,505</td><td>1,12</td></tr>
</table></div>


<p>
  Жазықтықта ең алыс нүкте ең жақынынан 42 есе алыс, сондықтан «ең жақын көрші» көп нәрсені білдіреді. Мың өлшемде ол небәрі 1,12 есе алыс: барлық нүкте дерлік бірдей алыста, «ең жақын» деген сөз мағынасын жоғалтады. Сондықтан белгілер көп болса, kNN алдында маңызды белгілер іріктеледі немесе олар сығылады, мысалы бас компоненттер әдісімен.
</p>


## 8-бөлім. Жылдамдық және жад

<p>
  kNN-ді оқыту бір сәтте бітеді, есесіне болжам қымбат: бір студент туралы жауап беру үшін барлық <span class="math-inline" data-tex="n"></span> студентке дейінгі қашықтықты барлық <span class="math-inline" data-tex="d"></span> белгі бойынша есептеу керек, бұл <span class="math-inline" data-tex="n \cdot d"></span> амал. Жүз белгісі бар миллион объект үшін әр болжамға жүз миллион амал шығады. Модель де деректер қанша орын алса, сонша орын алады: бәрін сақтау керек.
</p>

<p>
  Іздеуді арнайы құрылымдар жылдамдатады: KD-ағаш пен ball tree кеңістікті аймақтарға бөліп, алыс екені белгілі нүктелерді тексермейді. sklearn-де оларды <code>algorithm</code> параметрі таңдайды; әдепкі <code>"auto"</code> мәні өзі шешеді. Белгілер көп болғанда бұл ағаштар 7-бөлімдегі себеппен көмектеспейді десе де болады, онда көршілерді жуықтап іздеу қолданылады (FAISS, Annoy, HNSW кітапханалары): ол кейде шынайы көршіні өткізіп алады, бірақ жүздеген есе жылдам жұмыс істейді. Ұсыным жүйелерінде және мәтінді мағынасы бойынша іздеуде ұқсас векторлар осылай ізделеді.
</p>


## 9-бөлім. Код: нөлден жазылған kNN және sklearn

### Нөлден


```python
from math import sqrt

# дайындық сағаты, босатқан сабақ, тапсырды (1) немесе жоқ (0); емтихан балдары
data = [(2, 3, 0), (4, 7, 0), (6, 4, 0), (8, 1, 1), (10, 8, 0),
        (12, 5, 0), (14, 2, 1), (16, 6, 1), (18, 3, 1), (20, 4, 1)]
scores = [30, 22, 41, 58, 35, 47, 72, 61, 80, 84]


def distance(p, q):
    return sqrt((p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2)


def neighbours(q, k):
    """Ең жақын k студенттің нөмірлері; қашықтық тең болса, деректерде бұрын тұрғаны бірінші."""
    order = sorted(range(len(data)), key=lambda i: (distance(data[i], q), i))
    return order[:k]


def classify(q, k, weighted=False):
    idx = neighbours(q, k)
    w = [1 / distance(data[i], q) if weighted else 1 for i in idx]
    p = sum(wi * data[i][2] for wi, i in zip(w, idx)) / sum(w)       # «тапсырды» дауыстарының үлесі
    return p, int(p > 0.5)


def regress(q, k):
    return sum(scores[i] for i in neighbours(q, k)) / k


for name, q in (('А', (11, 1)), ('Б', (15, 7))):
    print(name, 'көршілер', [i + 1 for i in neighbours(q, 3)],
          '«тапсырды» үлесі', round(classify(q, 3)[0], 3),
          'салмақпен', round(classify(q, 3, weighted=True)[0], 3),
          'балл', round(regress(q, 3), 1))

# әділ тексеру: әр студентті оның өзінсіз болжаймыз
for k in (1, 3, 5, 9):
    right = 0
    for j, (h, a, y) in enumerate(data):
        rest = data[:j] + data[j + 1:]
        idx = sorted(range(9), key=lambda i: (distance(rest[i], (h, a)), i))[:k]
        right += int(sum(rest[i][2] for i in idx) * 2 > k) == y
    print('k =', k, 'дұрыс', right, '/ 10')
```

```text
А көршілер [4, 7, 6] «тапсырды» үлесі 0.667 салмақпен 0.728 балл 59.0
Б көршілер [8, 6, 9] «тапсырды» үлесі 0.667 салмақпен 0.766 балл 62.7
k = 1 дұрыс 8 / 10
k = 3 дұрыс 8 / 10
k = 5 дұрыс 8 / 10
k = 9 дұрыс 0 / 10
```



### sklearn-де дәл сол

<p>
  Көршілер, дауыс үлестері және балл болжамы жоғарыдағы кодпен сәйкес. Ортадағы екі жол сағатты минутпен көрсетеді: масштабтаусыз көршілер 6, 5, 4, <code>StandardScaler</code> бар тізбекте қайтадан 4, 7, 9. Соңғы жол жүз синтетикалық студентте k-ны кросс-валидациямен таңдауды көрсетеді.
</p>


```python
import numpy as np
from sklearn.neighbors import KNeighborsClassifier, KNeighborsRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.model_selection import GridSearchCV

X = np.array([[2, 3], [4, 7], [6, 4], [8, 1], [10, 8], [12, 5], [14, 2], [16, 6], [18, 3], [20, 4]])
y = np.array([0, 0, 0, 1, 0, 0, 1, 1, 1, 1])
scores = np.array([30, 22, 41, 58, 35, 47, 72, 61, 80, 84])
new = np.array([[11, 1], [15, 7]])

knn = KNeighborsClassifier(n_neighbors=3).fit(X, y)
dist, idx = knn.kneighbors(new)
print(idx + 1, np.round(dist, 2))
print(knn.predict_proba(new)[:, 1].round(3), knn.predict(new))
print(KNeighborsClassifier(3, weights='distance').fit(X, y).predict_proba(new)[:, 1].round(3))
print(KNeighborsRegressor(3).fit(X, scores).predict(new).round(1))

# сағат минутпен: масштабтаусыз көршілер өзгереді, стандарттаумен өзгермейді
Xm, newm = X * [60, 1], new * [60, 1]
print(KNeighborsClassifier(3).fit(Xm, y).kneighbors(newm[:1])[1] + 1)
print(make_pipeline(StandardScaler(), KNeighborsClassifier(3)).fit(Xm, y)[-1].kneighbors(
    StandardScaler().fit(Xm).transform(newm[:1]))[1] + 1)


def stream(n, rng):
    h, a = rng.uniform(0, 22, n), rng.uniform(0, 10, n)
    p = 1 / (1 + np.exp(-(0.55 * (h - 11) - 0.7 * (a - 4.5))))
    return np.c_[h, a], (rng.uniform(size=n) < p).astype(int)


X_train, y_train = stream(100, np.random.default_rng(0))
X_test, y_test = stream(5000, np.random.default_rng(999))
search = GridSearchCV(make_pipeline(StandardScaler(), KNeighborsClassifier()),
                      {'kneighborsclassifier__n_neighbors': [1, 3, 5, 9, 15, 21, 31, 51]}, cv=5)
search.fit(X_train, y_train)
print(search.best_params_, round(search.best_score_, 3), round(search.score(X_test, y_test), 3))
```

```text
[[4 7 6]
 [8 6 9]] [[3.   3.16 4.12]
 [1.41 3.61 5.  ]]
[0.667 0.667] [1 1]
[0.728 0.766]
[59.  62.7]
[[6 5 4]]
[[4 7 9]]
{'kneighborsclassifier__n_neighbors': 51} 0.89 0.851
```


## 10-бөлім. Қорытынды


<div class="dt-table"><table class="shape-table">
  <tr><th></th><th>kNN</th><th>Шешім ағашы</th><th>Логистикалық регрессия</th></tr>
  <tr><td>Оқыту</td><td>жоқ: деректердің өзі модель болады</td><td>сұрақтарды іріктеу</td><td>градиенттік түсу</td></tr>
  <tr><td>Бір объектіге болжам</td><td>барлық объектіге дейінгі қашықтық</td><td>бірнеше сұрақ</td><td>бір формула</td></tr>
  <tr><td>Белгілерді масштабтау керек пе</td><td>міндетті</td><td>жоқ</td><td>жөн</td></tr>
  <tr><td>Шекараның пішіні</td><td>кез келген, k өскен сайын тегістеледі</td><td>баспалдақ</td><td>түзу</td></tr>
  <tr><td>Негізгі баптау</td><td>k және қашықтық</td><td>тереңдік</td><td>регуляризация</td></tr>
  <tr><td>Нашар көтереді</td><td>көп белгі, артық белгілер</td><td>деректердің аздап өзгеруі</td><td>сызықтық емес шекаралар</td></tr>
</table></div>


### Жатқа қалпына келтіре алу керек

<ul>
  <li>kNN оқытылмайды: болжам ең жақын k объект дауысының көпшілігіне (немесе жауаптарының орташасына) тең.</li>
  <li>Қашықтық: евклидтік <span class="math-inline" data-tex="\sqrt{\sum (p_j - q_j)^2}"></span> немесе манхэттендік <span class="math-inline" data-tex="\sum |p_j - q_j|"></span>.</li>
  <li>Белгілерді міндетті түрде бір масштабқа келтіреді: <span class="math-inline" data-tex="z = (x - \bar x)/s"></span>, әйтпесе сандары үлкен белгі шешеді.</li>
  <li><span class="math-inline" data-tex="k = 1"></span>: оқытуда нөл қате және шамадан тыс үйрену; k мәні n-ге жақын: «көпшілік қалай болса, солай» деген жауап. k кросс-валидациямен таңдалады.</li>
  <li>Дауыстардың үлесі ықтималдықты бағалайды; <span class="math-inline" data-tex="1/d"></span> салмақтары жақын көршілерге көбірек дауыс береді.</li>
  <li>Екі класс үшін дауыстар тең түспесін деп k тақ алынады.</li>
  <li>Артық белгілер мен үлкен өлшемділік қашықтықтарды бұзады; бір болжам <span class="math-inline" data-tex="n \cdot d"></span> амал тұрады.</li>
</ul>

<p class="tiny">
  Дереккөздер: T. Cover, P. Hart, «Nearest neighbor pattern classification», IEEE Transactions on Information Theory, 1967; T. Hastie, R. Tibshirani, J. Friedman, «The Elements of Statistical Learning», 2.3 және 13.3-бөлімдер, 2009; K. Beyer және т.б., «When Is “Nearest Neighbor” Meaningful?», ICDT 1999; scikit-learn құжаттамасы, «Nearest Neighbors» бөлімі.
</p>

