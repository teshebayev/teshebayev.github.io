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

<p class="lead">
  Шешім ағашы жауапты «белгі шектен аспай ма?» деген сияқты сұрақтар тізбегімен болжайды. Он студенттің мысалында мұндай ағаштың қалай жауап беретінін, сұрақтарды қалай таңдайтынын және жалғыз ағаштың неге оңай шамадан тыс үйренетінін талдаймыз.
</p>

<p>
  Есеп логистикалық регрессия туралы мақаладағыдай: дайындық сағаты мен босатқан сабақ саны бойынша студент емтиханды тапсыра ма, жоқ па, соны болжау керек. Логистикалық регрессия белгілер жазықтығына бір түзу жүргізіп, ықтималдықты сол түзуге дейінгі қашықтық бойынша есептеген. Ағаш сол жазықтықты тіктөртбұрыштарға бөледі, әр тіктөртбұрышта жауап оған түскен оқыту студенттерінің көпшілігі бойынша алынады.
</p>

<p>
  Мақаладағы барлық санды қолмен есептеп шығуға болады: студент он, белгі екеу, ал математикадан тек негізі 2 болатын логарифм керек. Реті мынадай: алдымен дайын ағаш және оның қалай жауап беретіні, содан кейін ағаш сұрақ таңдайтын энтропия мен ақпарат өсімі, одан соң рекурсивті құру және Gini индексі. Бұдан кейін жалғыз ағаштың екі әлсіздігі, яғни шамадан тыс үйрену мен тұрақсыздық, ал соңында нөлден және <code>sklearn</code>-де жазылған код беріледі.
</p>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> қадамдық сызбаларда «Келесі» батырмасын басып, жарық бөлікке қараңыз, қалғаны күңгірттелген. Әр қадам сызбаның астындағы мәтінде түсіндірілген. Пернетақтадағы ← → пернелері сызба фокуста тұрғанда жұмыс істейді. Үш интерактив блокта (энтропия, шектерді энтропия бойынша және Gini бойынша іріктеу) сандар әр басқан сайын қайта есептеледі.
</div>

## 1-бөлім. Ағаш жазықтықты қалай бөледі

<p>
  Деректер мынау. Сағат пен босатқан сабақ масштабтаусыз, сол күйінде жазылған: ағаш әр белгіні тек сол белгінің өз шегімен салыстырады, сондықтан өлшем бірлігі нәтижеге әсер етпейді. Сағатты 10-ға бөлсек, «13 сағат» шегі «1,3»-ке айналады, ал ағаш өзгермейді.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Дайындық сағаты</th><th>Босатқан сабақ</th><th>Тапсырды</th></tr>
  <tr><td>1</td><td>2</td><td>3</td><td>0</td></tr>
  <tr><td>2</td><td>4</td><td>7</td><td>0</td></tr>
  <tr><td>3</td><td>6</td><td>4</td><td>0</td></tr>
  <tr><td>4</td><td>8</td><td>1</td><td>1</td></tr>
  <tr><td>5</td><td>10</td><td>8</td><td>0</td></tr>
  <tr><td>6</td><td>12</td><td>5</td><td>0</td></tr>
  <tr><td>7</td><td>14</td><td>2</td><td>1</td></tr>
  <tr><td>8</td><td>16</td><td>6</td><td>1</td></tr>
  <tr><td>9</td><td>18</td><td>3</td><td>1</td></tr>
  <tr><td>10</td><td>20</td><td>4</td><td>1</td></tr>
</table></div>

<p>
  Он студенттің бесеуі тапсырды. Жалпы алғанда, сағат көп болған сайын тапсырғандар да көбейеді, бірақ ерекше жағдайлар бар: 4-студент небәрі 8 сағат дайындалып тапсырған, 6-студент 12 сағат дайындалып тапсырмаған. Ағаш бұл жағдайларды қалай шешетінін көрейік.
</p>

<div class="stage" id="stageBuild" tabindex="0">
  <div class="stage-figure">
<svg id="dtBuild" viewBox="0 0 960 500" role="img" aria-label="Он студент бойынша шешім ағашын құру: екі шек жазықтықты үш тіктөртбұрышқа бөледі"><style>#dtBuild { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">студенттер жазықтықта</text><text x="575" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">шығатын ағаш</text>
<g data-key="ax"><rect x="70" y="60" width="462" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="154" y1="420" x2="154" y2="425" stroke="#5E5850" stroke-width="1"/><text x="154" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="238" y1="420" x2="238" y2="425" stroke="#5E5850" stroke-width="1"/><text x="238" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="322" y1="420" x2="322" y2="425" stroke="#5E5850" stroke-width="1"/><text x="322" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="406" y1="420" x2="406" y2="425" stroke="#5E5850" stroke-width="1"/><text x="406" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="490" y1="420" x2="490" y2="425" stroke="#5E5850" stroke-width="1"/><text x="490" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="301" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">дайындық сағаты</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240.0)">босатқан сабақ</text></g>
<g data-key="reg3" data-only="1"><rect x="343" y="60" width="189" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="516" cy="76" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="516" y="80.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">3</text></g>
<g data-key="reg12" data-only="1"><rect x="70" y="348" width="273" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="327" cy="364" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="327" y="368.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">1</text><rect x="70" y="60" width="273" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><circle cx="327" cy="76" r="11" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="327" y="80.5" font-size="12" fill="#C30B0A" text-anchor="middle" font-weight="700">2</text></g>
<g data-key="v1" data-only="1"><line x1="343" y1="60" x2="343" y2="420" stroke="#C29E08" stroke-width="2.4"/><text x="343" y="54" font-size="12" fill="#8F7406" text-anchor="middle" font-weight="700">сағат = 13</text></g>
<g data-key="cnt" data-only="1"><text x="206.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">солда 6: тапсырды 1, тапсырмады 5</text><text x="437.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">оңда 4: тапсырды 4</text></g>
<g data-key="h2" data-only="1"><line x1="70" y1="348" x2="343" y2="348" stroke="#C29E08" stroke-width="2.4"/><text x="337" y="341" font-size="12" fill="#8F7406" text-anchor="end" font-weight="700">босатқан = 2</text></g>
<g data-key="pts"><circle cx="112" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="112" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="154" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="154" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="196" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="196" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="238" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="238" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="280" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="280" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="322" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="322" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="364" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="364" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="406" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="406" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="448" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="448" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="490" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="490" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="ring4" data-only="1"><circle cx="238" cy="384" r="17" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/><text x="260" y="370" font-size="12" fill="#9C0908" text-anchor="start" font-weight="700">4-студент</text></g>
<g data-key="bnd" data-only="1"><path d="M 343 60 L 343 348 L 70 348" fill="none" stroke="#111111" stroke-width="3.4" stroke-linejoin="round"/><text x="351" y="120" font-size="12" fill="#111111" text-anchor="start" font-weight="700">шекара:</text><text x="351" y="138" font-size="12" fill="#111111" text-anchor="start" font-weight="400">тек тік және</text><text x="351" y="156" font-size="12" fill="#111111" text-anchor="start" font-weight="400">көлденең кесінділер</text></g>
<g data-key="root0" data-only="1"><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">барлық 10 студент</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/></g>
<g data-key="root1" data-only="1"><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13 ?</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/></g>
<g data-key="e1" data-only="1"><line x1="760" y1="126" x2="680" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="704" y="169" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="760" y1="126" x2="883" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="837.5" y="169" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text></g>
<g data-key="L0" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">6 студент</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/></g>
<g data-key="R0" data-only="1"><rect x="827" y="204" width="112" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="883" y="229" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">4 студент</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/></g>
<g data-key="R1" data-only="1"><rect x="827" y="204" width="112" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="883" y="229" font-size="12.12" fill="#5F9420" text-anchor="middle" font-weight="700">3-жап. тапсырды</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/></g>
<g data-key="L1" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2 ?</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/></g>
<g data-key="e2" data-only="1"><line x1="680" y1="266" x2="612" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="630" y="307.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="680" y1="266" x2="754" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="733" y="307.5" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text></g>
<g data-key="lv" data-only="1"><rect x="552" y="341" width="120" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="612" y="366" font-size="13.06" fill="#5F9420" text-anchor="middle" font-weight="700">1-жап. тапсырды</text><circle cx="612" cy="386" r="5" fill="#73B222"/><rect x="684" y="341" width="140" height="62" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="754" y="366" font-size="13.35" fill="#9C0908" text-anchor="middle" font-weight="700">2-жап. тапсырмады</text><circle cx="728" cy="386" r="5" fill="#C30B0A"/><circle cx="741" cy="386" r="5" fill="#C30B0A"/><circle cx="754" cy="386" r="5" fill="#C30B0A"/><circle cx="767" cy="386" r="5" fill="#C30B0A"/><circle cx="780" cy="386" r="5" fill="#C30B0A"/></g>
<g data-key="ok" data-only="1"><rect x="645" y="432" width="230" height="34" rx="17" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/><text x="760" y="454" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">10-нан 10 дұрыс</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">жасыл нүктелер: тапсырғандар · қызыл: тапсырмағандар · сары сызықтар мен сұрақтар: ағаш таңдаған шектер</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax pts root0" data-focus="pts">
      <div class="step-kicker">1-қадам · жазықтықтағы деректер</div>
      <h4>Он студент, екі ось</h4>
      <p>Кестедегі әр студент нүктемен салынған: көлденең осьте дайындық сағаты, тік осьте босатқан сабақ саны. Түс емтихан нәтижесін көрсетеді: жасылдар тапсырды, қызылдар тапсырмады. Нүктедегі нөмір кесте жолының нөмірімен бірдей.</p>
<p>Оң жақта болашақ ағаш. Әзірге онда бір ғана түйін бар, барлық он студент сонда: 5 жасыл және 5 қызыл. Осы жерде тоқтасақ, кез келген жаңа студентке жауапты кездейсоқ беруге тура келеді.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L0 R0 v1 cnt" data-focus="v1 root1 cnt">
      <div class="step-kicker">2-қадам · бірінші сұрақ</div>
      <h4>Студенттерді бір шекпен бөлеміз</h4>
      <p>Ағаш бір белгі туралы сұрақ қояды: «дайындығы 13 сағаттан аспай ма?». Жазықтықта бұл сұрақ 13 белгісіндегі тік сызық болып көрінеді. Сызықтың сол жағындағылардың бәрі «иә», оң жағындағылардың бәрі «жоқ» деп жауап береді.</p>
<p>Сол жақта 6 студент қалды, олардың біреуі ғана тапсырған. Оң жақта 4 студент бар, бәрі тапсырған. Шек неге дәл 13 екенін, сұрақ неге сағат туралы екенін 4-бөлімде талдаймыз: ағаш барлық нұсқаны тексеріп, топтарды ең біртекті ететінін алады.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L0 R1 v1 reg3 ring4" data-focus="R1 reg3 ring4">
      <div class="step-kicker">3-қадам · оң топ дайын</div>
      <h4>Біртекті топ жапыраққа айналады</h4>
      <p>Сызықтың оң жағындағы төрт студенттің бәрі тапсырған. Оларға жаңа сұрақ қоюдың қажеті жоқ: түйін <strong>жапыраққа</strong> айналады, оның жауабы «тапсырды». Жазықтықтың оң бөлігі жасылға боялған: 13 сағаттан көп дайындалған кез келген студентке ағаш осылай жауап береді.</p>
<p>Сол жақтағы топ аралас. Бәріне «тапсырмады» деп жауап берсек, дәл бір қате шығады: 4-студент 8 сағат дайындалған, бірақ тапсырған. Оның босатқан сабағы өте аз, біреу-ақ.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L1 R1 e2 lv v1 h2 reg3 reg12" data-focus="h2 L1 lv reg12">
      <div class="step-kicker">4-қадам · екінші сұрақ</div>
      <h4>Сол жақ топты босатқан сабақ бойынша бөлеміз</h4>
      <p>Сол жақ түйінге ағаш бөлек сұрақ қояды: «босатқан сабағы екіден аспай ма?». Жазықтықта бұл көлденең сызық, бірақ ол тек сол бөлікте жүреді: оң бөлікке тимейді, өйткені бұл студенттер онда бармайды.</p>
<p>Сызықтың астында тек 4-студент қалды, ол тапсырған. Үстінде бес студент бар, ешқайсысы тапсырмаған. Екі топ та біртекті, екі түйін де жапыраққа айналады.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L1 R1 e2 lv v1 h2 reg3 reg12 ok" data-focus="lv R1 reg3 reg12 ok">
      <div class="step-kicker">5-қадам · дайын ағаш</div>
      <h4>Үш жапырақ және үш тіктөртбұрыш</h4>
      <p>Ағашта екі сұрақ және үш жапырақ бар. Әр жапыраққа жазықтықтағы нөмірі бірдей тіктөртбұрыш сәйкес келеді: 1-жапырақ сол жақ төменгі бұрыш, 2-жапырақ сол жақтың жоғарғы бөлігі, 3-жапырақ бүкіл оң жақ.</p>
<p>Барлық он студент өз түсіндегі жапыраққа түсті, оқыту деректерінде қате жоқ. Ағаштың тереңдігі, яғни түбірден жапыраққа дейінгі жолдағы ең көп сұрақ саны, екіге тең.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L1 R1 e2 lv reg3 reg12 bnd" data-focus="bnd">
      <div class="step-kicker">6-қадам · шешім шекарасы</div>
      <h4>Шекара баспалдақтардан құралады</h4>
      <p>Қара сызық «тапсырады» аймағын «тапсырмайды» аймағынан бөледі. Ағаштың әр сұрағы бір белгіні шекпен салыстырады, сондықтан шекараның әр кесіндісі осьтердің біріне параллель: тік кесінді сағат туралы сұрақтан, көлденең кесінді босатқан сабақ туралы сұрақтан шықты.</p>
<p>Логистикалық регрессия сол осьтерде бір көлбеу түзу жүргізер еді: <span class="math-inline" data-tex="w_1 x_1 + w_2 x_2 + b = 0"></span>. Ағаш көлбеу сызық жүргізе алмайды, оны баспалдақтармен жуықтайды; сұрақ көп болған сайын баспалдақтар ұсақтала береді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Сонымен, оқытылған ағаш екі нәрсені сақтайды: ішкі түйіндердегі сұрақтарды (қай белгі және қандай шек) және жапырақтардағы жауаптарды. Сұрақтар оқыту кезінде таңдалады, олар регрессиядағы <span class="math-inline" data-tex="w"></span> салмақтары сияқты модельдің параметрлері. Бірақ олар градиенттік түсумен емес, барлық нұсқаны тексеру арқылы табылады: шекті көрші студенттердің аралығында жылжытқанда бөліну мүлде өзгермейді, сондықтан шек бойынша туынды барлық жерде дерлік нөлге тең және бағыт көрсете алмайды.
</p>

## 2-бөлім. Ағаш жаңа студентке қалай жауап береді

<p>
  Болжам алу үшін жаңа объект ағаш бойымен түбірден жапыраққа дейін түсіріледі. Әр түйінде объект бір сұраққа жауап беріп, сол жақ бұтаққа («иә») немесе оң жақ бұтаққа («жоқ») кетеді. Сұрақ саны ағаштың тереңдігінен аспайды, біздің ағашта ең көбі екеу.
</p>

<div class="stage" id="stagePredict" tabindex="0">
  <div class="stage-figure">
<svg id="dtPredict" viewBox="0 0 960 500" role="img" aria-label="Жаңа студент ағаш бойымен түседі: әр түйінде бір белгі шекпен салыстырылады"><style>#dtPredict { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">студенттер жазықтықта</text><text x="575" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">шығатын ағаш</text>
<g data-key="ax"><rect x="70" y="60" width="462" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="154" y1="420" x2="154" y2="425" stroke="#5E5850" stroke-width="1"/><text x="154" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="238" y1="420" x2="238" y2="425" stroke="#5E5850" stroke-width="1"/><text x="238" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="322" y1="420" x2="322" y2="425" stroke="#5E5850" stroke-width="1"/><text x="322" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="406" y1="420" x2="406" y2="425" stroke="#5E5850" stroke-width="1"/><text x="406" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="490" y1="420" x2="490" y2="425" stroke="#5E5850" stroke-width="1"/><text x="490" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="301" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">дайындық сағаты</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240.0)">босатқан сабақ</text></g>
<g data-key="map"><rect x="343" y="60" width="189" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="516" cy="76" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="516" y="80.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">3</text><rect x="70" y="348" width="273" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="327" cy="364" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="327" y="368.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">1</text><rect x="70" y="60" width="273" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><circle cx="327" cy="76" r="11" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="327" y="80.5" font-size="12" fill="#C30B0A" text-anchor="middle" font-weight="700">2</text><line x1="343" y1="60" x2="343" y2="420" stroke="#C29E08" stroke-width="2"/><line x1="70" y1="348" x2="343" y2="348" stroke="#C29E08" stroke-width="2"/></g>
<g data-key="pts"><circle cx="112" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="112" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="154" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="154" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="196" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="196" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="238" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="238" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="280" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="280" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="322" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="322" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="364" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="364" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="406" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="406" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="448" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="448" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="490" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="490" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="tree"><line x1="760" y1="126" x2="680" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="704" y="169" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="760" y1="126" x2="883" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="837.5" y="169" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="680" y1="266" x2="612" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="630" y="307.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="680" y1="266" x2="754" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="733" y="307.5" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13 ?</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2 ?</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/><rect x="827" y="204" width="112" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="883" y="229" font-size="12.12" fill="#5F9420" text-anchor="middle" font-weight="700">3-жап. тапсырды</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/><rect x="552" y="341" width="120" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="612" y="366" font-size="13.06" fill="#5F9420" text-anchor="middle" font-weight="700">1-жап. тапсырды</text><circle cx="612" cy="386" r="5" fill="#73B222"/><rect x="684" y="341" width="140" height="62" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="754" y="366" font-size="13.35" fill="#9C0908" text-anchor="middle" font-weight="700">2-жап. тапсырмады</text><circle cx="728" cy="386" r="5" fill="#C30B0A"/><circle cx="741" cy="386" r="5" fill="#C30B0A"/><circle cx="754" cy="386" r="5" fill="#C30B0A"/><circle cx="767" cy="386" r="5" fill="#C30B0A"/><circle cx="780" cy="386" r="5" fill="#C30B0A"/></g>
<g data-key="a1" data-only="1"><line x1="301" y1="60" x2="301" y2="420" stroke="#3576C0" stroke-width="1.6" stroke-dasharray="5 4"/><rect x="645" y="59" width="230" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><line x1="760" y1="126" x2="680" y2="204" stroke="#3576C0" stroke-width="4.2" stroke-linecap="round"/><text x="575" y="448" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">А: сағат 11 ≤ 13 → иә, солға кетеміз</text></g>
<g data-key="a2" data-only="1"><line x1="70" y1="384" x2="343" y2="384" stroke="#3576C0" stroke-width="1.6" stroke-dasharray="5 4"/><rect x="580" y="199" width="200" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><line x1="680" y1="266" x2="612" y2="341" stroke="#3576C0" stroke-width="4.2" stroke-linecap="round"/><rect x="547" y="336" width="130" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><rect x="70" y="348" width="273" height="72" rx="0" fill="none" stroke="#3576C0" stroke-width="2.6"/><text x="575" y="470" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">босатқан 1 ≤ 2 → иә → 1-жапырақ: тапсырады</text></g>
<g data-key="b1" data-only="1"><line x1="385" y1="60" x2="385" y2="420" stroke="#3576C0" stroke-width="1.6" stroke-dasharray="5 4"/><rect x="645" y="59" width="230" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><line x1="760" y1="126" x2="883" y2="204" stroke="#3576C0" stroke-width="4.2" stroke-linecap="round"/><rect x="822" y="199" width="122" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><rect x="343" y="60" width="189" height="360" rx="0" fill="none" stroke="#3576C0" stroke-width="2.6"/><text x="575" y="448" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">Б: сағат 15 > 13 → жоқ → 3-жапырақ: тапсырады</text><text x="575" y="470" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">ағаш босатқан сабақты (7) сұрамады</text></g>
<g data-key="A" data-only="1"><circle cx="301" cy="384" r="12.5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.8"/><text x="301" y="389" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">А</text></g>
<g data-key="B" data-only="1"><circle cx="385" cy="168" r="12.5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.8"/><text x="385" y="173" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">Б</text></g>
<g data-key="lf" data-only="1"><rect x="550" y="408" width="124" height="28" rx="14" fill="#FFFFFF" stroke="#73B222" stroke-width="1.4"/><text x="612" y="427" font-size="13" fill="#5F9420" text-anchor="middle" font-weight="700">1-ден 1 тапсырды</text><rect x="698" y="408" width="124" height="28" rx="14" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.4"/><text x="760" y="427" font-size="13" fill="#9C0908" text-anchor="middle" font-weight="700">5-тен 0 тапсырды</text><rect x="821" y="303" width="124" height="28" rx="14" fill="#FFFFFF" stroke="#73B222" stroke-width="1.4"/><text x="883" y="322" font-size="13" fill="#5F9420" text-anchor="middle" font-weight="700">4-тен 4 тапсырды</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">көк дөңгелектер: деректерде болмаған жаңа студенттер · көк сызықтар: олардың ағаштағы жолы</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax map pts tree A" data-focus="A">
      <div class="step-kicker">1-қадам · жаңа студент</div>
      <h4>А студенті: 11 сағат, 1 босатқан сабақ</h4>
      <p>Ағаш құрылды, енді оны қолдануға болады. Деректерде болмаған А студенті келді делік: ол 11 сағат дайындалып, бір сабақ босатқан. Оның емтиханды тапсыратын-тапсырмайтынын болжау керек.</p>
<p>Жазықтықта жауап бірден көрінеді: көк дөңгелек жасыл тіктөртбұрышқа түсті. Бірақ модель суретті көрмейді, онда тек ағаш бар. Ағаш бойымен бағдарлама қалай жүрсе, солай жүріп өтейік.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A a1" data-focus="a1">
      <div class="step-kicker">2-қадам · түбірдің сұрағы</div>
      <h4>Түбір сағат туралы сұрайды</h4>
      <p>Түбір студенттің сағатын шекпен салыстырады: <span class="math-inline" data-tex="11 \le 13"></span>, жауап «иә», демек, сол жақ бұтақпен жүреміз. Жазықтықта бұл нүктенің сары тік сызықтың сол жағында тұрғанын білдіреді.</p>
<p>Түбір босатқан сабаққа мүлде қарамайды. Әр түйін бір белгі туралы дәл бір сұрақ қояды.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A a1 a2" data-focus="a2">
      <div class="step-kicker">3-қадам · екінші түйіннің сұрағы</div>
      <h4>Екінші сұрақ жапыраққа апарады</h4>
      <p>Сол жақ түйін босатқан сабақты салыстырады: <span class="math-inline" data-tex="1 \le 2"></span>, тағы да «иә», сөйтіп 1-жапыраққа келдік. Сұрақ қалмады, жапырақ өз жауабын береді: «тапсырады».</p>
<p>Жазықтықта ағаштағы жол аймақты қадам сайын тарылтады: алдымен бүкіл сол бөлік, содан кейін оның төменгі жолағы ғана. 1-жапырақ дегеніміз осы жолақ.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A B b1" data-focus="b1 B">
      <div class="step-kicker">4-қадам · екінші студент</div>
      <h4>Б студентіне бір сұрақ жеткілікті</h4>
      <p>Б студенті 15 сағат дайындалып, 7 сабақ босатқан. Түбір: <span class="math-inline" data-tex="15 > 13"></span>, жауап «жоқ», оң жақ бұтақ, ал ол бірден «тапсырады» деген жауабы бар 3-жапырақ.</p>
<p>Жеті босатқан сабақ, кестедегі тапсырған студенттердің кез келгенінен көп болса да, жауапқа әсер етпеді: оң жақ бұтақта ағаш босатқан сабақ туралы сұрамайды. Себебі 13 сағаттан көп дайындалған төрт студентіміздің бәрі тапсырған, оларды әрі қарай бөлу қажет болмаған.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A B lf" data-focus="lf">
      <div class="step-kicker">5-қадам · жапырақ нені сақтайды</div>
      <h4>Жапырақ оқыту кезінде өзіне кім түскенін есте сақтайды</h4>
      <p>Әр жапырақта оған қанша оқыту студенті түскені және олардың қаншасы тапсырғаны жазылған. Жапырақтың жауабы көпшілік бойынша алынады. Тапсырғандардың үлесі ықтималдықтың бағасы болады:</p>
<div class="math-display" data-tex="\hat p = \frac{\text{жапырақтағы тапсырғандар}}{\text{жапырақтағы барлық студент}}"></div>
<p>3-жапырақ үшін бұл <span class="math-inline" data-tex="4/4 = 1"></span>, 1-жапырақ үшін де <span class="math-inline" data-tex="1/1 = 1"></span>. Бірақ 1-жапырақ бір студентке, ал 3-жапырақ төрт студентке сүйенеді. Ағаш екі жауапқа бірдей сенімді, ал олардың артындағы деректер көлемі әртүрлі. Бұған шамадан тыс үйрену туралы 7-бөлімде ораламыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Болжамға не керек:</strong> тек сандарды салыстыру, көбейту де, активация функциялары да керек емес. Сондықтан ағашты оқу оңай: 1-жапыраққа дейінгі жол «сағат 13-тен аспаса және босатқан сабақ 2-ден аспаса, тапсырады» деген ережемен жазылады.
</div>

## 3-бөлім. Түйін қаншалықты біртекті: энтропия

<p>
  Сұрақ таңдау үшін түйіндегі кластардың қаншалықты араласқанын көрсететін өлшем керек. Оған үш талап қойылады. Түйіндегі барлық студент бір кластан болса, өлшем нөлге тең. Кластар тең бөлінгенде ол ең үлкен мәнін қабылдайды. Кластардың үлестері бір-біріне жақын болған сайын, өлшем үлкейе береді.
</p>

<p>
  Мұндай өлшем ақпарат теориясында бар, ол Шеннон энтропиясы. Ықтималдығы <span class="math-inline" data-tex="q"></span> болатын нәтиже <span class="math-inline" data-tex="-\log_2 q"></span> бит ақпарат береді: тиын лақтырғанда елтаңбаның түсуі (ықтималдығы 1/2) 1 бит, ықтималдығы 1/4 болатын оқиға 2 бит береді, ал ықтималдығы 1 болатын нәтиже ештеңе бермейді, өйткені ол алдын ала белгілі. Түйіннің энтропиясы сол түйіндегі кездейсоқ студенттің нәтижесін білгенде алатын биттердің орташа санына тең:
</p>

<div class="math-display" data-tex="H = -\sum_k p_k \log_2 p_k = -p\log_2 p - (1-p)\log_2(1-p)"></div>

<p>
  Мұнда <span class="math-inline" data-tex="p_k"></span> түйіндегі <span class="math-inline" data-tex="k"></span> класының үлесі; бізде екі класс бар, сондықтан оң жақта тек тапсырғандардың үлесі <span class="math-inline" data-tex="p"></span> арқылы жазылған нұсқа тұр. Минус таңбасының себебі: үлестің логарифмі нөлден кіші, ал энтропияны оң сан ретінде қарау ыңғайлы.
</p>

<div class="dt-live" id="entLive">
  <div class="dt-live-head"><strong>Интерактив: бір түйіннің энтропиясы</strong>
    <p>Студенттерді қосып не алып тастап, қисықтағы нүктені бақылаңыз. Төмендегі батырмалар біздің түйіндердің құрамын қояды.</p></div>
  <div class="dt-live-grid">
    <div><svg id="entSvg" viewBox="0 0 560 330" role="img" aria-label="Түйіндегі студенттер және энтропия қисығы"></svg></div>
    <div class="dt-controls">
      <div class="dt-counter"><span>тапсырды</span><button type="button" data-d="p-">−</button><output id="entP">5</output><button type="button" data-d="p+">+</button></div>
      <div class="dt-counter"><span>тапсырмады</span><button type="button" data-d="f-">−</button><output id="entF">5</output><button type="button" data-d="f+">+</button></div>
      <div class="dt-presets">
        <button type="button" data-preset="5,5">түбір: 5 және 5</button>
        <button type="button" data-preset="1,5">сол түйін: 1 және 5</button>
        <button type="button" data-preset="4,0">жапырақ: 4 және 0</button>
        <button type="button" data-preset="1,9">1 және 9</button>
      </div>
      <div class="dt-metrics">
        <div class="dt-metric"><span>тапсырғандар үлесі p</span><strong id="entShare">—</strong></div>
        <div class="dt-metric"><span>энтропия H</span><strong id="entH">—</strong></div>
      </div>
    </div>
  </div>
  <div class="dt-formula" id="entFormula"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('entSvg');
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
  var st = {p: 5, f: 5};
  var C = {l: 60, r: 540, t: 140, b: 296};
  function cx(p) { return C.l + p * (C.r - C.l); }
  function cy(v) { return C.b - v * (C.b - C.t); }
  function draw() {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 560, height: 330, fill: '#FFFFFF'}));
    svg.appendChild(el('rect', {x: 20, y: 14, width: 520, height: 78, rx: 12, fill: '#FAFAF7', stroke: '#D8D4C8'}));
    var n = st.p + st.f, step = Math.min(26, 480 / Math.max(n, 1));
    var x0 = 280 - (n - 1) * step / 2;
    for (var i = 0; i < n; i++) {
      svg.appendChild(el('circle', {cx: x0 + i * step, cy: 53, r: Math.min(10, step / 2 - 1), fill: i < st.p ? '#73B222' : '#C30B0A',
                                    stroke: '#FFFFFF', 'stroke-width': 1.5}));
    }
    if (n === 0) svg.appendChild(el('text', {x: 280, y: 58, 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850'}, 'түйін бос'));
    svg.appendChild(el('rect', {x: C.l, y: C.t, width: C.r - C.l, height: C.b - C.t, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    [0, 0.25, 0.5, 0.75, 1].forEach(function (v) {
      svg.appendChild(el('text', {x: cx(v), y: C.b + 18, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, fmt(v, 2).replace(/[,.]?0+$/, '') || '0'));
    });
    [0, 0.5, 1].forEach(function (v) {
      svg.appendChild(el('text', {x: C.l - 8, y: cy(v) + 4, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, v === 0.5 ? '0,5' : String(v)));
    });
    svg.appendChild(el('text', {x: C.r, y: C.b + 32, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'тапсырғандар үлесі p'));
    svg.appendChild(el('text', {x: C.l, y: C.t - 10, 'font-size': 12, fill: '#5E5850'}, 'H энтропиясы'));
    var d = [];
    for (var t = 0; t <= 200; t++) d.push((t ? 'L' : 'M') + cx(t / 200) + ' ' + cy(H(t, 200)));
    svg.appendChild(el('path', {d: d.join(' '), fill: 'none', stroke: '#3576C0', 'stroke-width': 3}));
    if (n > 0) {
      var p = st.p / n, h = H(st.p, n);
      svg.appendChild(el('line', {x1: cx(p), y1: C.b, x2: cx(p), y2: cy(h), stroke: '#2A5E9B', 'stroke-dasharray': '4 3'}));
      svg.appendChild(el('circle', {cx: cx(p), cy: cy(h), r: 7, fill: '#2A5E9B', stroke: '#FFFFFF', 'stroke-width': 2}));
      var right = cx(p) > 420;
      svg.appendChild(el('text', {x: cx(p) + (right ? -12 : 12), y: cy(h) - 10, 'text-anchor': right ? 'end' : 'start',
                                  'font-size': 14, 'font-weight': 700, fill: '#2A5E9B'}, 'H = ' + fmt(h, 3)));
    }
  }
  function frac(k, n) { return '\\tfrac{' + k + '}{' + n + '}'; }
  function update() {
    var n = st.p + st.f;
    document.getElementById('entP').textContent = st.p;
    document.getElementById('entF').textContent = st.f;
    document.getElementById('entShare').textContent = n ? st.p + '/' + n + ' = ' + fmt(st.p / n, 3) : '—';
    document.getElementById('entH').textContent = n ? fmt(H(st.p, n), 3) : '—';
    var node = document.getElementById('entFormula');
    if (!n) { node.textContent = 'Бос түйінде энтропия анықталмаған.'; draw(); return; }
    var terms = [];
    if (st.p > 0) terms.push(frac(st.p, n) + '\\log_2' + frac(st.p, n));
    if (st.f > 0) terms.push(frac(st.f, n) + '\\log_2' + frac(st.f, n));
    var src = 'H = -\\left(' + terms.join(' + ') + '\\right) = ' + fmt(H(st.p, n), 3).replace(',', '{,}');
    tex(node, src, 'H = ' + fmt(H(st.p, n), 3));
    draw();
  }
  document.querySelectorAll('#entLive [data-d]').forEach(function (b) {
    b.addEventListener('click', function () {
      var k = b.getAttribute('data-d'), key = k[0], dv = k[1] === '+' ? 1 : -1;
      st[key] = Math.max(0, Math.min(12, st[key] + dv));
      update();
    });
  });
  document.querySelectorAll('#entLive [data-preset]').forEach(function (b) {
    b.addEventListener('click', function () {
      var v = b.getAttribute('data-preset').split(',');
      st.p = +v[0]; st.f = +v[1];
      update();
    });
  });
  update();
})();
</script>

<p>
  Біздің ағаш түйіндерінің мәндері:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>Түйін</th><th>Тапсырды</th><th>p үлесі</th><th>H энтропиясы</th></tr>
  <tr><td>түбір</td><td>10-нан 5</td><td>1/2</td><td>1</td></tr>
  <tr><td>«сағат ≤ 13» сұрағынан кейінгі сол жақ түйін</td><td>6-дан 1</td><td>1/6</td><td>0,650</td></tr>
  <tr><td>кез келген жапырақ</td><td>бәрі немесе ешкім</td><td>1 немесе 0</td><td>0</td></tr>
  <tr><td>салыстыру үшін</td><td>10-нан 1</td><td>1/10</td><td>0,469</td></tr>
</table></div>

<div class="callout-blue">
  <strong>Таза түйінде неге нөл шығады:</strong> бір қосылғыш <span class="math-inline" data-tex="1 \cdot \log_2 1 = 0"></span>, екіншісінің түрі <span class="math-inline" data-tex="0 \cdot \log_2 0"></span>. Нөлдің логарифмі жоқ, бірақ <span class="math-inline" data-tex="q \to 0"></span> болғанда <span class="math-inline" data-tex="q\log_2 q"></span> көбейтіндісі нөлге ұмтылады, сондықтан мұндай қосылғыш нөл деп есептеледі. Кодта мұны <code>if q > 0</code> шарты орындайды.
</div>

## 4-бөлім. Сұрақ қалай таңдалады: ақпарат өсімі

<p>
  Сұрақ түйінді екі топқа бөледі. Топтарда кластар ата түйіндегіден азырақ араласқан болса, сұрақ пайдалы. Қаншалықты пайдалы екенін ақпарат өсімі (information gain) көрсетеді: ата түйіннің энтропиясынан бала түйіндердің өлшемі бойынша салмақталған орташа энтропиясын шегереміз.
</p>

<div class="math-display" data-tex="IG = H(\text{ата түйін}) - \frac{n_L}{n}H_L - \frac{n_R}{n}H_R"></div>

<p>
  Оны ағаш түбірде таңдаған сұрақ үшін есептейік.
</p>

<div class="stage" id="stageGain" tabindex="0">
  <div class="stage-figure">
<svg id="dtGain" viewBox="0 0 960 500" role="img" aria-label="Сағат 13-тен аспайды деген шектің ақпарат өсімі, қадамдап есептелген"><style>#dtGain { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">студенттер жазықтықта</text>
<text x="565" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ақпарат өсімін есептейміз</text>
<g data-key="ax"><rect x="70" y="60" width="462" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="154" y1="420" x2="154" y2="425" stroke="#5E5850" stroke-width="1"/><text x="154" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="238" y1="420" x2="238" y2="425" stroke="#5E5850" stroke-width="1"/><text x="238" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="322" y1="420" x2="322" y2="425" stroke="#5E5850" stroke-width="1"/><text x="322" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="406" y1="420" x2="406" y2="425" stroke="#5E5850" stroke-width="1"/><text x="406" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="490" y1="420" x2="490" y2="425" stroke="#5E5850" stroke-width="1"/><text x="490" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="301" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">дайындық сағаты</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240.0)">босатқан сабақ</text></g>
<g data-key="v13" data-only="1"><rect x="343" y="60" width="189" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="343" y1="60" x2="343" y2="420" stroke="#C29E08" stroke-width="2.4"/><text x="347" y="54" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">сағат = 13</text></g>
<g data-key="c13" data-only="1"><text x="206.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">солда 6: тапсырды 1</text><text x="437.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">оңда 4: тапсырды 4</text></g>
<g data-key="v11" data-only="1"><line x1="301" y1="60" x2="301" y2="420" stroke="#C29E08" stroke-width="2.4" stroke-dasharray="6 4"/><text x="297" y="54" font-size="12" fill="#8F7406" text-anchor="end" font-weight="700">сағат = 11</text></g>
<g data-key="pts"><circle cx="112" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="112" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="154" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="154" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="196" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="196" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="238" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="238" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="280" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="280" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="322" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="322" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="364" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="364" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="406" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="406" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="448" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="448" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="490" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="490" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="r1" data-only="1"><text x="572" y="72" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ата түйін: 10 студент, тапсырды 5</text><foreignObject x="565" y="81" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H = -\left(\tfrac{5}{10}\log_2\tfrac{5}{10} + \tfrac{5}{10}\log_2\tfrac{5}{10}\right) = 1"></div></foreignObject></g>
<g data-key="r2" data-only="1"><text x="572" y="142" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">сол топ: 6 студент, тапсырды 1</text><foreignObject x="565" y="151" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H_L = -\left(\tfrac{1}{6}\log_2\tfrac{1}{6} + \tfrac{5}{6}\log_2\tfrac{5}{6}\right) = 0{,}650"></div></foreignObject></g>
<g data-key="r3" data-only="1"><text x="572" y="212" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">оң топ: 4 студент, тапсырды 4</text><foreignObject x="565" y="221" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H_R = -\tfrac{4}{4}\log_2\tfrac{4}{4} = 0"></div></foreignObject></g>
<g data-key="r4" data-only="1"><text x="572" y="282" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">топ өлшемі бойынша салмақтаймыз</text><foreignObject x="565" y="291" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\tfrac{6}{10}\cdot 0{,}650 + \tfrac{4}{10}\cdot 0 = 0{,}390"></div></foreignObject></g>
<g data-key="r5" data-only="1"><rect x="560" y="338" width="380" height="74" rx="12" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/><text x="572" y="360" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ақпарат өсімі</text><foreignObject x="565" y="369" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5F9420;font-weight:400" data-tex="IG = 1 - 0{,}390 = 0{,}610"></div></foreignObject></g>
<g data-key="r6" data-only="1"><rect x="560" y="426" width="380" height="74" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/><text x="572" y="448" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">«сағат ≤ 11»: тапсырды солда 5-тен 1, оңда 5-тен 4</text><foreignObject x="565" y="457" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H_L = H_R = 0{,}722,\quad IG = 1 - 0{,}722 = 0{,}278"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax pts r1" data-focus="r1">
      <div class="step-kicker">1-қадам · ата түйіннің энтропиясы</div>
      <h4>Бөлуге дейін белгісіздік ең үлкен</h4>
      <p>Түбірде 10 студент бар, дәл жартысы тапсырған. Үлестер тең, сондықтан энтропия бірге тең: бұл екі класс үшін ең үлкен мән.</p>
<p>Біз осы шаманы азайтамыз. Жақсы сұрақ студенттерді әрқайсысының энтропиясы төменірек топтарға бөледі.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 c13 r2 r3" data-focus="v13 c13 r2 r3">
      <div class="step-kicker">2-қадам · бала түйіндердің энтропиясы</div>
      <h4>Әр топтың энтропиясын бөлек есептейміз</h4>
      <p>«Сағат ≤ 13» шегі студенттерді екі топқа бөледі. Сол жақ топта алтау, біреуі тапсырған: тапсырғандар үлесі <span class="math-inline" data-tex="1/6"></span>, энтропия 0,650. Оң жақ топта төртеуі де тапсырған: үлес бірге, энтропия нөлге тең.</p>
<p>Формуладағы <span class="math-inline" data-tex="0 \cdot \log_2 0"></span> қосылғышы нөлге тең деп алынады: <span class="math-inline" data-tex="q \to 0"></span> болғанда <span class="math-inline" data-tex="q\log_2 q"></span> көбейтіндісі нөлге ұмтылады. Сондықтан таза топ үшін бір ғана қосылғыш қалады: <span class="math-inline" data-tex="1 \cdot \log_2 1 = 0"></span>.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 c13 r2 r3 r4" data-focus="r4">
      <div class="step-kicker">3-қадам · салмақталған орташа</div>
      <h4>Үлкен топтың салмағы үлкенірек</h4>
      <p>Екі топтың энтропиясын студенттер үлесіне тең салмақтармен қосамыз: сол жақ топта 10 студенттің 6-сы, оң жақ топта 10 студенттің 4-і.</p>
<div class="math-display" data-tex="H_{\text{балалар}} = \frac{n_L}{n}H_L + \frac{n_R}{n}H_R = 0{,}6 \cdot 0{,}650 + 0{,}4 \cdot 0 = 0{,}390"></div>
<p>Салмақсыз есептесек, бір студентті таза топқа бөліп алатын шек жақсы болып көрінер еді: екі энтропияның бірі нөл. Салмақпен мұндай топ ештеңе бермейді десе де болады, өйткені оның салмағы 1/10.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 c13 r2 r3 r4 r5" data-focus="r5">
      <div class="step-kicker">4-қадам · өсім</div>
      <h4>Ақпарат өсімі: энтропия қаншаға төмендеді</h4>
      <p>Ақпарат өсімі ата түйіннің энтропиясынан бала түйіндердің салмақталған энтропиясын шегергенге тең:</p>
<div class="math-display" data-tex="IG = H - \frac{n_L}{n}H_L - \frac{n_R}{n}H_R = 1 - 0{,}390 = 0{,}610"></div>
<p>«Сағат ≤ 13» сұрағы түбірдегі белгісіздіктің 61 %-ын жойды. Шек осы санмен бағаланады: өсім үлкен болған сайын, сұрақ жақсырақ.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 r2 r3 r4 r5 v11 r6" data-focus="v11 r6">
      <div class="step-kicker">5-қадам · басқа шек</div>
      <h4>«Сағат ≤ 11» шегі азырақ береді</h4>
      <p>Шекті бір студентке солға жылжытайық: 6-студент (12 сағат, тапсырмады) оң жақ топқа өтеді. Енді екі топта да бес студенттен, әрқайсысында басқа кластан бір студент бар: <span class="math-inline" data-tex="H_L = H_R = 0{,}722"></span>.</p>
<p>Салмақталған энтропия 0,722, өсім 0,278: 13 шегіндегі 0,610-ның жартысынан аз. Ағаш барлық мүмкін шекті осылай салыстырып, өсімі ең үлкенін алады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Қандай шектерді тексеру керегін шешу қалды. 12 және 14 сағаттық студенттердің арасындағы кез келген шек, 12,1 болсын, 13,9 болсын, студенттерді бірдей бөледі. Сондықтан көрші әртүрлі мәндердің әр аралығынан бір шек алу жеткілікті; әдетте аралықтың ортасы алынады, <code>sklearn</code> де солай істейді. Сағаттың әртүрлі мәні 10, аралығы 9. Босатқан сабақтың әртүрлі мәні 8 (үш пен төрт екі реттен кездеседі), аралығы 7. Барлығы 16 үміткер шек.
</p>

<div class="dt-live" id="splitLive">
  <div class="dt-live-head"><strong>Интерактив: түбірдегі барлық шекті тексеру</strong>
    <p>Белгіні таңдап, шекті жылжытыңыз. Төмендегі бағандар барлық 16 үміткердің өсімін көрсетеді, бағанды басуға болады.</p></div>
  <div class="dt-live-grid">
    <div><svg id="splitSvg" viewBox="0 0 520 450" role="img" aria-label="Жазықтықтағы студенттер және ағымдағы шек"></svg></div>
    <div class="dt-controls">
      <div class="dt-seg"><button type="button" data-f="0" aria-pressed="true">сағат</button><button type="button" data-f="1" aria-pressed="false">босатқан сабақ</button></div>
      <div class="dt-control"><label for="splitR"><span>шек</span><output id="splitT">—</output></label>
        <input id="splitR" type="range" min="0" max="8" step="1" value="5"></div>
      <div class="dt-metrics">
        <div class="dt-metric"><span id="splitLcap">сол топ</span><strong class="two" id="splitL">—</strong></div>
        <div class="dt-metric"><span id="splitRcap">оң топ</span><strong class="two" id="splitRt">—</strong></div>
        <div class="dt-metric"><span>балалардың салмақталған H</span><strong id="splitW">—</strong></div>
        <div class="dt-metric"><span>түбір энтропиясы</span><strong>1,000</strong></div>
        <div class="dt-metric is-main"><span>ақпарат өсімі IG</span><strong id="splitG">—</strong></div>
      </div>
    </div>
  </div>
  <div class="dt-bars"><svg id="splitBars" viewBox="0 0 900 200" role="img" aria-label="Барлық 16 шектің ақпарат өсімі"></svg></div>
  <div class="dt-formula" id="splitFormula"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('splitSvg');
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
  var D = [[2, 3, 0], [4, 7, 0], [6, 4, 0], [8, 1, 1], [10, 8, 0], [12, 5, 0], [14, 2, 1], [16, 6, 1], [18, 3, 1], [20, 4, 1]];
  var NAMES = ['сағат', 'босатқан сабақ'];
  var cands = [];
  [0, 1].forEach(function (f) {
    var vals = Array.from(new Set(D.map(function (r) { return r[f]; }))).sort(function (a, b) { return a - b; });
    for (var i = 0; i + 1 < vals.length; i++) {
      var t = (vals[i] + vals[i + 1]) / 2;
      var L = D.filter(function (r) { return r[f] <= t; }), R = D.filter(function (r) { return r[f] > t; });
      var kL = L.filter(function (r) { return r[2]; }).length, kR = R.filter(function (r) { return r[2]; }).length;
      var hL = H(kL, L.length), hR = H(kR, R.length);
      var w = (L.length * hL + R.length * hR) / D.length;
      cands.push({f: f, t: t, nL: L.length, kL: kL, nR: R.length, kR: kR, hL: hL, hR: hR, w: w, g: 1 - w});
    }
  });
  var best = cands.reduce(function (a, c) { return c.g > a.g ? c : a; });
  var st = {f: 0, i: 5};
  var P = {x0: 60, y0: 390, kx: 20, ky: 32};
  function X(h) { return P.x0 + h * P.kx; }
  function Y(a) { return P.y0 - a * P.ky; }
  function num(v) { return String(v).replace('.', ','); }
  function list() { return cands.filter(function (c) { return c.f === st.f; }); }
  function drawPlane(c) {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 520, height: 450, fill: '#FFFFFF'}));
    var W = 22 * P.kx, Hh = 10 * P.ky;
    svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Hh, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    var tint = function (k, n) { return n === 0 ? '#FFFFFF' : (k === n ? '#EEF6E2' : (k === 0 ? '#FCE9E9' : '#F7F4EC')); };
    if (c.f === 0) {
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: X(c.t) - P.x0, height: Hh, fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: X(c.t), y: Y(10), width: X(22) - X(c.t), height: Hh, fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: X(c.t), y1: Y(10), x2: X(c.t), y2: P.y0, stroke: '#C29E08', 'stroke-width': 3}));
    } else {
      svg.appendChild(el('rect', {x: P.x0, y: Y(c.t), width: W, height: P.y0 - Y(c.t), fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Y(c.t) - Y(10), fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: P.x0, y1: Y(c.t), x2: X(22), y2: Y(c.t), stroke: '#C29E08', 'stroke-width': 3}));
    }
    for (var h = 0; h <= 20; h += 4) svg.appendChild(el('text', {x: X(h), y: P.y0 + 20, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850'}, String(h)));
    for (var a = 0; a <= 10; a += 2) svg.appendChild(el('text', {x: P.x0 - 9, y: Y(a) + 5, 'text-anchor': 'end', 'font-size': 13, fill: '#5E5850'}, String(a)));
    svg.appendChild(el('text', {x: X(11), y: P.y0 + 42, 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850'}, 'дайындық сағаты'));
    var lab = el('text', {x: 22, y: Y(5), 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850', transform: 'rotate(-90 22 ' + Y(5) + ')'}, 'босатқан сабақ');
    svg.appendChild(lab);
    D.forEach(function (r, i) {
      svg.appendChild(el('circle', {cx: X(r[0]), cy: Y(r[1]), r: 11.5, fill: r[2] ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: X(r[0]), y: Y(r[1]) + 4.5, 'text-anchor': 'middle', 'font-size': 12, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
    var lbl = NAMES[c.f] + ' = ' + num(c.t);
    if (c.f === 0) svg.appendChild(el('text', {x: X(c.t), y: Y(10) - 8, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, lbl));
    else svg.appendChild(el('text', {x: X(22) - 6, y: Y(c.t) - 7, 'text-anchor': 'end', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, lbl));
  }
  var bars = document.getElementById('splitBars');
  function drawBars(c) {
    while (bars.firstChild) bars.removeChild(bars.firstChild);
    bars.appendChild(el('rect', {x: 0, y: 0, width: 900, height: 200, fill: '#FFFFFF'}));
    var base = 150, k = 175;
    bars.appendChild(el('line', {x1: 30, y1: base, x2: 890, y2: base, stroke: '#D8D4C8'}));
    cands.forEach(function (q, j) {
      var x = q.f === 0 ? 50 + j * 50 : 50 + 9 * 50 + 40 + (j - 9) * 50;
      var on = q === c, isBest = q === best;
      var r = el('rect', {x: x, y: base - q.g * k - 1, width: 34, height: q.g * k + 1, rx: 3, 'class': 'bar',
                          fill: on ? '#C29E08' : (isBest ? '#E2CF84' : '#D9D4C9')});
      r.addEventListener('click', function () { st.f = q.f; st.i = list().indexOf(q); sync(); });
      bars.appendChild(r);
      bars.appendChild(el('text', {x: x + 17, y: base - q.g * k - 7, 'text-anchor': 'middle', 'font-size': 11,
                                   'font-weight': on ? 700 : 400, fill: on ? '#8F7406' : '#5E5850'}, fmt(q.g, 3)));
      bars.appendChild(el('text', {x: x + 17, y: base + 16, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, num(q.t)));
    });
    bars.appendChild(el('text', {x: 50 + 4 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'сағат бойынша шектер'));
    bars.appendChild(el('text', {x: 540 + 3 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'босатқан сабақ бойынша шектер'));
    bars.appendChild(el('text', {x: 30, y: 18, 'font-size': 13, fill: '#5E5850'}, 'ақпарат өсімі; бозғылт сары баған: ең жақсы шек'));
  }
  function sync() {
    var L = list();
    var range = document.getElementById('splitR');
    range.max = L.length - 1;
    st.i = Math.max(0, Math.min(L.length - 1, st.i));
    range.value = st.i;
    document.querySelectorAll('#splitLive [data-f]').forEach(function (b) { b.setAttribute('aria-pressed', String(+b.getAttribute('data-f') === st.f)); });
    var c = L[st.i];
    document.getElementById('splitT').textContent = NAMES[c.f] + ' ≤ ' + num(c.t);
    document.getElementById('splitL').textContent = c.kL + ' / ' + c.nL + '\nH = ' + fmt(c.hL, 3);
    document.getElementById('splitRt').textContent = c.kR + ' / ' + c.nR + '\nH = ' + fmt(c.hR, 3);
    document.getElementById('splitLcap').textContent = 'солда (≤): тапсырды';
    document.getElementById('splitRcap').textContent = 'оңда (>): тапсырды';
    document.getElementById('splitW').textContent = fmt(c.w, 3);
    document.getElementById('splitG').textContent = fmt(c.g, 3) + (c === best ? '  ★ ең жақсы' : '');
    var src = 'IG = 1 - \\tfrac{' + c.nL + '}{10}\\cdot ' + fmt(c.hL, 3).replace(',', '{,}') + ' - \\tfrac{' + c.nR + '}{10}\\cdot '
            + fmt(c.hR, 3).replace(',', '{,}') + ' = ' + fmt(c.g, 3).replace(',', '{,}');
    tex(document.getElementById('splitFormula'), src, 'IG = ' + fmt(c.g, 3));
    drawPlane(c);
    drawBars(c);
  }
  document.getElementById('splitR').addEventListener('input', function (ev) { st.i = +ev.target.value; sync(); });
  document.querySelectorAll('#splitLive [data-f]').forEach(function (b) {
    b.addEventListener('click', function () { var f = +b.getAttribute('data-f'); if (f !== st.f) { st.f = f; st.i = 0; } sync(); });
  });
  sync();
})();
</script>

<p>
  Бағандардан сағат бойынша шектердің жалпы алғанда босатқан сабақ бойынша шектерден күштірек екені көрінеді, ең жақсысы «сағат ≤ 13». Екінші орынды өсімі 0,396 болатын «сағат ≤ 7» мен «сағат ≤ 15» бөліседі: біріншісі сол жақтан тапсырмаған үш студентті, екіншісі оң жақтан тапсырған үш студентті бөліп алады. Ең әлсізі «босатқан ≤ 5,5», өсімі 0,035: оның екі жағында да кластар түбірдегідей дерлік араласқан.
</p>

## 5-бөлім. Ағаш рекурсивті өседі

<p>
  Түбірдегі сұрақ таңдалғаннан кейін студенттер екі бұтаққа бөлінеді, әр бұтақ сол түрдегі жаңа есепке айналады: студенттер тобы бар, оған ең жақсы сұрақты табу керек. Бұл рекурсия, ол бөлетін ештеңе қалмағанда немесе бөлудің қажеті болмағанда тоқтайды.
</p>

<div class="stage" id="stageGrow" tabindex="0">
  <div class="stage-figure">
<svg id="dtGrow" viewBox="0 0 960 500" role="img" aria-label="Рекурсивті құру: шектер түбірде, содан кейін сол жақ түйінде тексеріледі, соңында тоқтау"><style>#dtGrow { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="40" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">түйіндегі әр шектің өсімі</text>
<text x="575" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ағаш</text>
<g data-key="bars0" data-only="1"><text x="40" y="52" font-size="13" fill="#111111" text-anchor="start" font-weight="400">түбір: 10 студент, 16 шек</text><text x="150" y="83" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 3</text><rect x="160" y="71" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="83" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,108</text><text x="150" y="105" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 5</text><rect x="160" y="93" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="105" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,236</text><text x="150" y="127" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 7</text><rect x="160" y="115" width="189.99" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="355.99" y="127" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,396</text><text x="150" y="149" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 9</text><rect x="160" y="137" width="59.77" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="225.77" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,125</text><text x="150" y="171" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 11</text><rect x="160" y="159" width="133.47" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="299.47" y="171" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,278</text><text x="150" y="193" font-size="13" fill="#111111" text-anchor="end" font-weight="700">сағат ≤ 13</text><rect x="160" y="181" width="292.79" height="14" rx="2" fill="#C29E08" stroke="none" stroke-width="0"/><text x="458.79" y="193" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">0,610</text><text x="150" y="215" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 15</text><rect x="160" y="203" width="189.99" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="355.99" y="215" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,396</text><text x="150" y="237" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 17</text><rect x="160" y="225" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="237" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,236</text><text x="150" y="259" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 19</text><rect x="160" y="247" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="259" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,108</text><text x="150" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 1,5</text><rect x="160" y="269" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="281" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,108</text><text x="150" y="303" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 2,5</text><rect x="160" y="291" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="303" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,236</text><text x="150" y="325" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 3,5</text><rect x="160" y="313" width="59.77" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="225.77" y="325" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,125</text><text x="150" y="347" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 4,5</text><rect x="160" y="335" width="59.77" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="225.77" y="347" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,125</text><text x="150" y="369" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 5,5</text><rect x="160" y="357" width="16.73" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="182.73" y="369" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,035</text><text x="150" y="391" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 6,5</text><rect x="160" y="379" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="391" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,236</text><text x="150" y="413" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 7,5</text><rect x="160" y="401" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="413" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,108</text></g>
<g data-key="bars1" data-only="1"><text x="40" y="52" font-size="13" fill="#111111" text-anchor="start" font-weight="400">сол түйін: 6 студент, 10 шек</text><text x="150" y="83" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 3</text><rect x="160" y="71" width="23.24" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="189.24" y="83" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,048</text><text x="150" y="105" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 5</text><rect x="160" y="93" width="52.4" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="218.4" y="105" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,109</text><text x="150" y="127" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 7</text><rect x="160" y="115" width="91.62" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="257.62" y="127" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,191</text><text x="150" y="149" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 9</text><rect x="160" y="137" width="52.4" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="218.4" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,109</text><text x="150" y="171" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">сағат ≤ 11</text><rect x="160" y="159" width="23.24" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="189.24" y="171" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,048</text><text x="150" y="193" font-size="13" fill="#111111" text-anchor="end" font-weight="700">босатқан ≤ 2</text><rect x="160" y="181" width="312.01" height="14" rx="2" fill="#C29E08" stroke="none" stroke-width="0"/><text x="478.01" y="193" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">0,650</text><text x="150" y="215" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 3,5</text><rect x="160" y="203" width="152.01" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="318.01" y="215" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,317</text><text x="150" y="237" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 4,5</text><rect x="160" y="225" width="91.62" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="257.62" y="237" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,191</text><text x="150" y="259" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 6</text><rect x="160" y="247" width="52.4" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="218.4" y="259" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,109</text><text x="150" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">босатқан ≤ 7,5</text><rect x="160" y="269" width="23.24" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="189.24" y="281" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0,048</text></g>
<g data-key="rules" data-only="1"><rect x="40" y="80" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="110" font-size="15" fill="#111111" text-anchor="start" font-weight="700">түйін таза: энтропия нөлге тең</text><text x="58" y="134" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">бөлетін ештеңе жоқ</text><rect x="40" y="172" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="202" font-size="15" fill="#111111" text-anchor="start" font-weight="700">max_depth тереңдігіне жетті</text><text x="58" y="226" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">ағаш одан төмен өспейді</text><rect x="40" y="264" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="294" font-size="15" fill="#111111" text-anchor="start" font-weight="700">түйінде min_samples_split-тен аз</text><text x="58" y="318" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">сұрақ қоюға объект тым аз</text><rect x="40" y="356" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="386" font-size="15" fill="#111111" text-anchor="start" font-weight="700">өсім min_impurity_decrease-тен аз</text><text x="58" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">ең жақсы сұрақтың өзі дерлік ештеңе бермейді</text></g>
<g data-key="root"><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13 ?</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/><text x="642" y="100" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">H = 1</text></g>
<g data-key="e1" data-only="1"><line x1="760" y1="126" x2="680" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="704" y="169" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="760" y1="126" x2="883" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="837.5" y="169" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text></g>
<g data-key="R1" data-only="1"><rect x="827" y="204" width="112" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="883" y="229" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">тапсырды</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/><text x="883" y="285" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">H = 0</text></g>
<g data-key="L0" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">6 студент</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/><text x="577" y="240" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">H = 0,650</text></g>
<g data-key="L1" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2 ?</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/><text x="577" y="240" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">H = 0,650</text></g>
<g data-key="e2" data-only="1"><line x1="680" y1="266" x2="612" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="630" y="307.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="680" y1="266" x2="754" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="733" y="307.5" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text></g>
<g data-key="lv" data-only="1"><rect x="552" y="341" width="120" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="612" y="366" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">тапсырды</text><circle cx="612" cy="386" r="5" fill="#73B222"/><rect x="684" y="341" width="140" height="62" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="754" y="366" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">тапсырмады</text><circle cx="728" cy="386" r="5" fill="#C30B0A"/><circle cx="741" cy="386" r="5" fill="#C30B0A"/><circle cx="754" cy="386" r="5" fill="#C30B0A"/><circle cx="767" cy="386" r="5" fill="#C30B0A"/><circle cx="780" cy="386" r="5" fill="#C30B0A"/><text x="612" y="422" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">H = 0</text><text x="754" y="422" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">H = 0</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">сары жолақ: түйіндегі ең жақсы шек · сұр: қалған үміткерлер</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bars0 root" data-focus="bars0 root">
      <div class="step-kicker">1-қадам · түбір</div>
      <h4>Түбірде барлық 16 шекті тексереміз</h4>
      <p>Сол жақта әр үміткер шектің өсімі көрсетілген: сағат бойынша 9 шек және босатқан сабақ бойынша 7 шек. Бұл жоғарыдағы интерактивтегі сандар. Ең жақсысы өсімі 0,610 болатын «сағат ≤ 13», одан кейінгі «сағат ≤ 7» мен «сағат ≤ 15» әрқайсысы 0,396 береді.</p>
<p>Түбір жеңген сұрақты алады, студенттер екі бұтаққа бөлінеді, әрі қарай әр бұтақпен түбірдегідей жұмыс істейміз.</p>
    </div>
    <div class="step-panel" data-on="root e1 L0 R1" data-focus="R1">
      <div class="step-kicker">2-қадам · оң жақ бұтақ</div>
      <h4>Таза түйін бірден жапыраққа айналады</h4>
      <p>Оң жақ бұтаққа төртеу түсті, бәрі тапсырған. Энтропия нөлге тең, оны ешқандай сұрақ бұдан әрі азайта алмайды: мұнда кез келген шектің өсімі нөл.</p>
<p>Түйін «тапсырды» деген жауабы бар жапыраққа айналады. Бұл тоқтаудың бірінші шарты: түйін таза.</p>
    </div>
    <div class="step-panel" data-on="bars1 root e1 L1 R1" data-focus="bars1 L1">
      <div class="step-kicker">3-қадам · сол жақ бұтақ</div>
      <h4>Сол жақ түйін: алты студентке де осы процедура</h4>
      <p>Сол жақ бұтақта алтау, энтропиясы 0,650. Шектерді қайтадан, бірақ тек осы студенттер бойынша тексереміз: сағат бойынша 5 үміткер, босатқан сабақ бойынша да 5.</p>
<p>Өсімі 0,650 болатын «босатқан ≤ 2» жеңді, бұл түйіннің бүкіл энтропиясына тең: шыққан екі топ та таза. Сағат бойынша шектер мұнда 0,191-ден артық бермейді: 8 сағаты бар 4-студент тапсырмағандардың ортасында тұр, тік сызық оны бөліп ала алмайды.</p>
    </div>
    <div class="step-panel" data-on="root e1 L1 R1 e2 lv" data-focus="lv">
      <div class="step-kicker">4-қадам · жапырақтар</div>
      <h4>Барлық жапырақ таза, өсу аяқталды</h4>
      <p>Екі жаңа топ та таза, энтропиясы нөлге тең, олар жапыраққа айналады. Рекурсия аяқталды: ешбір түйінде бөлетін ештеңе қалмады.</p>
<p>Бүкіл алгоритм үш жолға сияды: барлық шекті тексеріп, ең жақсысын табу, студенттерді бөлу, әр жартысы үшін қайталау. Ол ашкөз (greedy) алгоритм: әр түйінде бүкіл ағашқа емес, осы түйінге ең жақсы сұрақ таңдалады. Мүмкін ағаштардың бәрін тұтас тексеріп шығу тым ұзаққа созылар еді.</p>
    </div>
    <div class="step-panel" data-on="root e1 L1 R1 e2 lv rules" data-focus="rules">
      <div class="step-kicker">5-қадам · қашан тоқтау керек</div>
      <h4>Түйіннің тазалығы жалғыз шарт емес</h4>
      <p>Барлық жапырақ таза болғанша күтсек, ағаш жапырақтарда бір студенттен қалғанша өсуі мүмкін. Сондықтан кітапханаларда тоқтаудың басқа да шарттары бар, олар гиперпараметр ретінде алдын ала беріледі.</p>
<p>Сол жақтағы атаулар <code>sklearn</code>-нен алынған. Онда әдепкі мәндер <code>max_depth=None</code> және <code>min_samples_split=2</code>, яғни ағаш жапырақтар таза болғанша өседі. Мұны не үшін шектеу керегін 7-бөлім көрсетеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Сөзбен жазғанда алгоритм мынадай. Әр сұрақ екі бұтақ беретін тәсіл CART деп аталады, оны <code>sklearn</code> жүзеге асырады. Одан бұрынғы ID3 категориялық белгілерге арналған, ол түйінді бірден белгінің қанша мәні болса, сонша бұтаққа бөледі.
</p>

<ol>
  <li>Түйін таза болса немесе тоқтаудың басқа шарты орындалса, оны көпшілік бойынша жауап беретін жапырақ ету.</li>
  <li>Әйтпесе әр белгінің әр үміткер шегі үшін ақпарат өсімін есептеу.</li>
  <li>Өсімі ең үлкен шекті алып, объектілерді екі топқа бөлу.</li>
  <li>Әр топ үшін бәрін 1-қадамнан бастап қайталау.</li>
</ol>

<p>
  Мұның құнын бағалайық. <span class="math-inline" data-tex="n"></span> объектісі және <span class="math-inline" data-tex="d"></span> белгісі бар түйінде шек саны <span class="math-inline" data-tex="d(n-1)"></span>-ден аспайды. Объектілерді әр белгі бойынша алдын ала сұрыптап қойсақ, бір белгінің барлық шегі бір өтуде тексеріледі: шек бір орынға жылжығанда бір объект оң жақ топтан сол жақ топқа өтіп, кластардың санағыштары бір бірлікке өзгереді.
</p>

## 6-бөлім. Энтропияның орнына Gini индексі

<p>
  Энтропия біртексіздіктің жалғыз өлшемі емес. <code>sklearn</code>-де әдепкі бойынша Gini индексі тұр, оның формуласы қарапайымырақ.
</p>

<div class="stage" id="stageGini" tabindex="0">
  <div class="stage-figure">
<svg id="dtGini" viewBox="0 0 960 500" role="img" aria-label="Энтропия және Gini индексі түйіндегі тапсырғандар үлесінің функциясы ретінде"><style>#dtGini { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="40" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">түйін біртексіздігінің тапсырғандар үлесіне тәуелділігі</text>
<g data-key="ax"><rect x="80" y="90" width="420" height="320" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="80" y1="410" x2="80" y2="415" stroke="#5E5850" stroke-width="1"/><text x="80" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="185" y1="410" x2="185" y2="415" stroke="#5E5850" stroke-width="1"/><text x="185" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0,25</text><line x1="290" y1="410" x2="290" y2="415" stroke="#5E5850" stroke-width="1"/><text x="290" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0,5</text><line x1="395" y1="410" x2="395" y2="415" stroke="#5E5850" stroke-width="1"/><text x="395" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0,75</text><line x1="500" y1="410" x2="500" y2="415" stroke="#5E5850" stroke-width="1"/><text x="500" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="75" y1="410" x2="80" y2="410" stroke="#5E5850" stroke-width="1"/><text x="71" y="415" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="75" y1="330" x2="80" y2="330" stroke="#5E5850" stroke-width="1"/><text x="71" y="335" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0,25</text><line x1="75" y1="250" x2="80" y2="250" stroke="#5E5850" stroke-width="1"/><text x="71" y="255" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0,5</text><line x1="75" y1="170" x2="80" y2="170" stroke="#5E5850" stroke-width="1"/><text x="71" y="175" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0,75</text><line x1="75" y1="90" x2="80" y2="90" stroke="#5E5850" stroke-width="1"/><text x="71" y="95" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="290" y="454" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">түйіндегі тапсырғандар үлесі p</text></g>
<g data-key="cH"><path d="M 80 410 L 82.1 395.47 L 84.2 384.15 L 86.3 374.04 L 88.4 364.74 L 90.5 356.03 L 92.6 347.79 L 94.7 339.96 L 96.8 332.47 L 98.9 325.28 L 101 318.35 L 103.1 311.67 L 105.2 305.22 L 107.3 298.97 L 109.4 292.9 L 111.5 287.02 L 113.6 281.3 L 115.7 275.74 L 117.8 270.33 L 119.9 265.06 L 122 259.92 L 124.1 254.91 L 126.2 250.03 L 128.3 245.26 L 130.4 240.6 L 132.5 236.06 L 134.6 231.62 L 136.7 227.28 L 138.8 223.04 L 140.9 218.9 L 143 214.85 L 145.1 210.89 L 147.2 207.02 L 149.3 203.24 L 151.4 199.53 L 153.5 195.91 L 155.6 192.38 L 157.7 188.91 L 159.8 185.53 L 161.9 182.22 L 164 178.98 L 166.1 175.82 L 168.2 172.73 L 170.3 169.7 L 172.4 166.75 L 174.5 163.86 L 176.6 161.04 L 178.7 158.28 L 180.8 155.59 L 182.9 152.96 L 185 150.39 L 187.1 147.89 L 189.2 145.44 L 191.3 143.06 L 193.4 140.73 L 195.5 138.46 L 197.6 136.26 L 199.7 134.1 L 201.8 132.01 L 203.9 129.97 L 206 127.99 L 208.1 126.06 L 210.2 124.18 L 212.3 122.36 L 214.4 120.6 L 216.5 118.88 L 218.6 117.22 L 220.7 115.61 L 222.8 114.06 L 224.9 112.55 L 227 111.1 L 229.1 109.69 L 231.2 108.34 L 233.3 107.04 L 235.4 105.78 L 237.5 104.58 L 239.6 103.43 L 241.7 102.32 L 243.8 101.26 L 245.9 100.26 L 248 99.3 L 250.1 98.38 L 252.2 97.52 L 254.3 96.7 L 256.4 95.93 L 258.5 95.21 L 260.6 94.54 L 262.7 93.91 L 264.8 93.33 L 266.9 92.8 L 269 92.31 L 271.1 91.87 L 273.2 91.48 L 275.3 91.13 L 277.4 90.83 L 279.5 90.58 L 281.6 90.37 L 283.7 90.21 L 285.8 90.09 L 287.9 90.02 L 290 90 L 292.1 90.02 L 294.2 90.09 L 296.3 90.21 L 298.4 90.37 L 300.5 90.58 L 302.6 90.83 L 304.7 91.13 L 306.8 91.48 L 308.9 91.87 L 311 92.31 L 313.1 92.8 L 315.2 93.33 L 317.3 93.91 L 319.4 94.54 L 321.5 95.21 L 323.6 95.93 L 325.7 96.7 L 327.8 97.52 L 329.9 98.38 L 332 99.3 L 334.1 100.26 L 336.2 101.26 L 338.3 102.32 L 340.4 103.43 L 342.5 104.58 L 344.6 105.78 L 346.7 107.04 L 348.8 108.34 L 350.9 109.69 L 353 111.1 L 355.1 112.55 L 357.2 114.06 L 359.3 115.61 L 361.4 117.22 L 363.5 118.88 L 365.6 120.6 L 367.7 122.36 L 369.8 124.18 L 371.9 126.06 L 374 127.99 L 376.1 129.97 L 378.2 132.01 L 380.3 134.1 L 382.4 136.26 L 384.5 138.46 L 386.6 140.73 L 388.7 143.06 L 390.8 145.44 L 392.9 147.89 L 395 150.39 L 397.1 152.96 L 399.2 155.59 L 401.3 158.28 L 403.4 161.04 L 405.5 163.86 L 407.6 166.75 L 409.7 169.7 L 411.8 172.73 L 413.9 175.82 L 416 178.98 L 418.1 182.22 L 420.2 185.53 L 422.3 188.91 L 424.4 192.38 L 426.5 195.91 L 428.6 199.53 L 430.7 203.24 L 432.8 207.02 L 434.9 210.89 L 437 214.85 L 439.1 218.9 L 441.2 223.04 L 443.3 227.28 L 445.4 231.62 L 447.5 236.06 L 449.6 240.6 L 451.7 245.26 L 453.8 250.03 L 455.9 254.91 L 458 259.92 L 460.1 265.06 L 462.2 270.33 L 464.3 275.74 L 466.4 281.3 L 468.5 287.02 L 470.6 292.9 L 472.7 298.97 L 474.8 305.22 L 476.9 311.67 L 479 318.35 L 481.1 325.28 L 483.2 332.47 L 485.3 339.96 L 487.4 347.79 L 489.5 356.03 L 491.6 364.74 L 493.7 374.04 L 495.8 384.15 L 497.9 395.47 L 500 410" fill="none" stroke="#3576C0" stroke-width="3"/><circle cx="150" cy="201.99" r="6" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="290" cy="90" r="6" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="500" cy="410" r="6" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.5"/><foreignObject x="250" y="58" width="80" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:700" data-tex="H(p)"></div></foreignObject><text x="140" y="191.99" font-size="13" fill="#2A5E9B" text-anchor="end" font-weight="700">0,650</text></g>
<g data-key="cG" data-only="1"><path d="M 80 410 L 82.1 406.82 L 84.2 403.66 L 86.3 400.54 L 88.4 397.46 L 90.5 394.4 L 92.6 391.38 L 94.7 388.38 L 96.8 385.42 L 98.9 382.5 L 101 379.6 L 103.1 376.74 L 105.2 373.9 L 107.3 371.1 L 109.4 368.34 L 111.5 365.6 L 113.6 362.9 L 115.7 360.22 L 117.8 357.58 L 119.9 354.98 L 122 352.4 L 124.1 349.86 L 126.2 347.34 L 128.3 344.86 L 130.4 342.42 L 132.5 340 L 134.6 337.62 L 136.7 335.26 L 138.8 332.94 L 140.9 330.66 L 143 328.4 L 145.1 326.18 L 147.2 323.98 L 149.3 321.82 L 151.4 319.7 L 153.5 317.6 L 155.6 315.54 L 157.7 313.5 L 159.8 311.5 L 161.9 309.54 L 164 307.6 L 166.1 305.7 L 168.2 303.82 L 170.3 301.98 L 172.4 300.18 L 174.5 298.4 L 176.6 296.66 L 178.7 294.94 L 180.8 293.26 L 182.9 291.62 L 185 290 L 187.1 288.42 L 189.2 286.86 L 191.3 285.34 L 193.4 283.86 L 195.5 282.4 L 197.6 280.98 L 199.7 279.58 L 201.8 278.22 L 203.9 276.9 L 206 275.6 L 208.1 274.34 L 210.2 273.1 L 212.3 271.9 L 214.4 270.74 L 216.5 269.6 L 218.6 268.5 L 220.7 267.42 L 222.8 266.38 L 224.9 265.38 L 227 264.4 L 229.1 263.46 L 231.2 262.54 L 233.3 261.66 L 235.4 260.82 L 237.5 260 L 239.6 259.22 L 241.7 258.46 L 243.8 257.74 L 245.9 257.06 L 248 256.4 L 250.1 255.78 L 252.2 255.18 L 254.3 254.62 L 256.4 254.1 L 258.5 253.6 L 260.6 253.14 L 262.7 252.7 L 264.8 252.3 L 266.9 251.94 L 269 251.6 L 271.1 251.3 L 273.2 251.02 L 275.3 250.78 L 277.4 250.58 L 279.5 250.4 L 281.6 250.26 L 283.7 250.14 L 285.8 250.06 L 287.9 250.02 L 290 250 L 292.1 250.02 L 294.2 250.06 L 296.3 250.14 L 298.4 250.26 L 300.5 250.4 L 302.6 250.58 L 304.7 250.78 L 306.8 251.02 L 308.9 251.3 L 311 251.6 L 313.1 251.94 L 315.2 252.3 L 317.3 252.7 L 319.4 253.14 L 321.5 253.6 L 323.6 254.1 L 325.7 254.62 L 327.8 255.18 L 329.9 255.78 L 332 256.4 L 334.1 257.06 L 336.2 257.74 L 338.3 258.46 L 340.4 259.22 L 342.5 260 L 344.6 260.82 L 346.7 261.66 L 348.8 262.54 L 350.9 263.46 L 353 264.4 L 355.1 265.38 L 357.2 266.38 L 359.3 267.42 L 361.4 268.5 L 363.5 269.6 L 365.6 270.74 L 367.7 271.9 L 369.8 273.1 L 371.9 274.34 L 374 275.6 L 376.1 276.9 L 378.2 278.22 L 380.3 279.58 L 382.4 280.98 L 384.5 282.4 L 386.6 283.86 L 388.7 285.34 L 390.8 286.86 L 392.9 288.42 L 395 290 L 397.1 291.62 L 399.2 293.26 L 401.3 294.94 L 403.4 296.66 L 405.5 298.4 L 407.6 300.18 L 409.7 301.98 L 411.8 303.82 L 413.9 305.7 L 416 307.6 L 418.1 309.54 L 420.2 311.5 L 422.3 313.5 L 424.4 315.54 L 426.5 317.6 L 428.6 319.7 L 430.7 321.82 L 432.8 323.98 L 434.9 326.18 L 437 328.4 L 439.1 330.66 L 441.2 332.94 L 443.3 335.26 L 445.4 337.62 L 447.5 340 L 449.6 342.42 L 451.7 344.86 L 453.8 347.34 L 455.9 349.86 L 458 352.4 L 460.1 354.98 L 462.2 357.58 L 464.3 360.22 L 466.4 362.9 L 468.5 365.6 L 470.6 368.34 L 472.7 371.1 L 474.8 373.9 L 476.9 376.74 L 479 379.6 L 481.1 382.5 L 483.2 385.42 L 485.3 388.38 L 487.4 391.38 L 489.5 394.4 L 491.6 397.46 L 493.7 400.54 L 495.8 403.66 L 497.9 406.82 L 500 410" fill="none" stroke="#8F7406" stroke-width="3"/><circle cx="150" cy="321.11" r="6" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="290" cy="250" r="6" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="500" cy="410" r="6" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.5"/><foreignObject x="250" y="258" width="80" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8F7406;font-weight:700" data-tex="G(p)"></div></foreignObject><text x="162" y="339.11" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">0,278</text></g>
<g data-key="c2G" data-only="1"><path d="M 80 410 L 82.1 403.63 L 84.2 397.33 L 86.3 391.09 L 88.4 384.91 L 90.5 378.8 L 92.6 372.75 L 94.7 366.77 L 96.8 360.85 L 98.9 354.99 L 101 349.2 L 103.1 343.47 L 105.2 337.81 L 107.3 332.21 L 109.4 326.67 L 111.5 321.2 L 113.6 315.79 L 115.7 310.45 L 117.8 305.17 L 119.9 299.95 L 122 294.8 L 124.1 289.71 L 126.2 284.69 L 128.3 279.73 L 130.4 274.83 L 132.5 270 L 134.6 265.23 L 136.7 260.53 L 138.8 255.89 L 140.9 251.31 L 143 246.8 L 145.1 242.35 L 147.2 237.97 L 149.3 233.65 L 151.4 229.39 L 153.5 225.2 L 155.6 221.07 L 157.7 217.01 L 159.8 213.01 L 161.9 209.07 L 164 205.2 L 166.1 201.39 L 168.2 197.65 L 170.3 193.97 L 172.4 190.35 L 174.5 186.8 L 176.6 183.31 L 178.7 179.89 L 180.8 176.53 L 182.9 173.23 L 185 170 L 187.1 166.83 L 189.2 163.73 L 191.3 160.69 L 193.4 157.71 L 195.5 154.8 L 197.6 151.95 L 199.7 149.17 L 201.8 146.45 L 203.9 143.79 L 206 141.2 L 208.1 138.67 L 210.2 136.21 L 212.3 133.81 L 214.4 131.47 L 216.5 129.2 L 218.6 126.99 L 220.7 124.85 L 222.8 122.77 L 224.9 120.75 L 227 118.8 L 229.1 116.91 L 231.2 115.09 L 233.3 113.33 L 235.4 111.63 L 237.5 110 L 239.6 108.43 L 241.7 106.93 L 243.8 105.49 L 245.9 104.11 L 248 102.8 L 250.1 101.55 L 252.2 100.37 L 254.3 99.25 L 256.4 98.19 L 258.5 97.2 L 260.6 96.27 L 262.7 95.41 L 264.8 94.61 L 266.9 93.87 L 269 93.2 L 271.1 92.59 L 273.2 92.05 L 275.3 91.57 L 277.4 91.15 L 279.5 90.8 L 281.6 90.51 L 283.7 90.29 L 285.8 90.13 L 287.9 90.03 L 290 90 L 292.1 90.03 L 294.2 90.13 L 296.3 90.29 L 298.4 90.51 L 300.5 90.8 L 302.6 91.15 L 304.7 91.57 L 306.8 92.05 L 308.9 92.59 L 311 93.2 L 313.1 93.87 L 315.2 94.61 L 317.3 95.41 L 319.4 96.27 L 321.5 97.2 L 323.6 98.19 L 325.7 99.25 L 327.8 100.37 L 329.9 101.55 L 332 102.8 L 334.1 104.11 L 336.2 105.49 L 338.3 106.93 L 340.4 108.43 L 342.5 110 L 344.6 111.63 L 346.7 113.33 L 348.8 115.09 L 350.9 116.91 L 353 118.8 L 355.1 120.75 L 357.2 122.77 L 359.3 124.85 L 361.4 126.99 L 363.5 129.2 L 365.6 131.47 L 367.7 133.81 L 369.8 136.21 L 371.9 138.67 L 374 141.2 L 376.1 143.79 L 378.2 146.45 L 380.3 149.17 L 382.4 151.95 L 384.5 154.8 L 386.6 157.71 L 388.7 160.69 L 390.8 163.73 L 392.9 166.83 L 395 170 L 397.1 173.23 L 399.2 176.53 L 401.3 179.89 L 403.4 183.31 L 405.5 186.8 L 407.6 190.35 L 409.7 193.97 L 411.8 197.65 L 413.9 201.39 L 416 205.2 L 418.1 209.07 L 420.2 213.01 L 422.3 217.01 L 424.4 221.07 L 426.5 225.2 L 428.6 229.39 L 430.7 233.65 L 432.8 237.97 L 434.9 242.35 L 437 246.8 L 439.1 251.31 L 441.2 255.89 L 443.3 260.53 L 445.4 265.23 L 447.5 270 L 449.6 274.83 L 451.7 279.73 L 453.8 284.69 L 455.9 289.71 L 458 294.8 L 460.1 299.95 L 462.2 305.17 L 464.3 310.45 L 466.4 315.79 L 468.5 321.2 L 470.6 326.67 L 472.7 332.21 L 474.8 337.81 L 476.9 343.47 L 479 349.2 L 481.1 354.99 L 483.2 360.85 L 485.3 366.77 L 487.4 372.75 L 489.5 378.8 L 491.6 384.91 L 493.7 391.09 L 495.8 397.33 L 497.9 403.63 L 500 410" fill="none" stroke="#8F7406" stroke-width="2.2" stroke-dasharray="7 5"/><text x="441.2" y="243.89" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">2·G(p)</text></g>
<g data-key="tab" data-only="1"><text x="560" y="98" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">түбірдегі шек</text><text x="800" y="98" font-size="13" fill="#2A5E9B" text-anchor="end" font-weight="700">IG</text><text x="910" y="98" font-size="13" fill="#8F7406" text-anchor="end" font-weight="700">Gini бойынша</text><line x1="560" y1="108" x2="920" y2="108" stroke="#D8D4C8" stroke-width="1"/><text x="560" y="134" font-size="14" fill="#111111" text-anchor="start" font-weight="700">сағат ≤ 13</text><text x="800" y="134" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="700">0,610</text><text x="910" y="134" font-size="14" fill="#8F7406" text-anchor="end" font-weight="700">0,333</text><text x="560" y="164" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 7</text><text x="800" y="164" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0,396</text><text x="910" y="164" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0,214</text><text x="560" y="194" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 15</text><text x="800" y="194" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0,396</text><text x="910" y="194" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0,214</text><text x="560" y="224" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 11</text><text x="800" y="224" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0,278</text><text x="910" y="224" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0,180</text><text x="560" y="254" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 5</text><text x="800" y="254" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0,236</text><text x="910" y="254" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0,125</text><text x="560" y="284" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 17</text><text x="800" y="284" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0,236</text><text x="910" y="284" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0,125</text><text x="560" y="318" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">және тағы 10 шек, реті сол қалпында</text><rect x="555" y="345" width="370" height="60" rx="12" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/><text x="740" y="370" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">екі өлшем де</text><text x="740" y="392" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">бір ағашты таңдайды</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">көк қисық: энтропия · сары: Gini · нүктелер: біздің түйіндердегі тапсырғандар үлесі 1/6, 1/2 және 1</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax cH" data-focus="cH">
      <div class="step-kicker">1-қадам · энтропия</div>
      <h4>Энтропия үлестің функциясы ретінде</h4>
      <p>Екі класс үшін энтропия бір санға, тапсырғандардың <span class="math-inline" data-tex="p"></span> үлесіне ғана тәуелді. Шеттерінде, <span class="math-inline" data-tex="p = 0"></span> және <span class="math-inline" data-tex="p = 1"></span> болғанда, ол нөлге тең, ортасында бірге жетеді.</p>
<p>Нүктелер біздің түйіндерді белгілейді: үлесі 1 жапырақ, үлесі 1/2 түбір және үлесі 1/6 сол жақ түйін, мұнда энтропия 0,650.</p>
    </div>
    <div class="step-panel" data-on="ax cH cG" data-focus="cG">
      <div class="step-kicker">2-қадам · Gini индексі</div>
      <h4>Gini логарифмсіз есептеледі</h4>
      <p>Түйіннен кездейсоқ бір студентті алып, оған сол түйіндегі басқа кездейсоқ студенттің белгілемесін берейік. Gini индексі осындайда қателесу ықтималдығына тең:</p>
<div class="math-display" data-tex="G = 1 - \sum_k p_k^2 = 1 - p^2 - (1-p)^2"></div>
<p>Сол жақ түйін үшін <span class="math-inline" data-tex="G = 1 - (1/6)^2 - (5/6)^2 = 10/36 \approx 0{,}278"></span>. Қисықтың пішіні энтропиядағыдай, тек максимумы 1 емес, 0,5.</p>
    </div>
    <div class="step-panel" data-on="ax cH cG c2G" data-focus="c2G">
      <div class="step-kicker">3-қадам · пішіндерді салыстырамыз</div>
      <h4>Екі еселенген Gini энтропиямен дерлік бірдей</h4>
      <p>Үзік сызық <span class="math-inline" data-tex="2G"></span> мәнін көрсетеді. Шеттерінде және ортасында ол энтропиямен дәл сәйкес келеді, аралықтарда айырмасы 0,11-ден аспайды (энтропияның бүйірлері тігірек).</p>
<p>Сондықтан екі өлшем шектерді әрдайым дерлік бірдей реттейді. Олар негізінен екі шектің өсімі онсыз да дерлік тең болғанда ғана алшақтайды.</p>
    </div>
    <div class="step-panel" data-on="ax cH cG tab" data-focus="tab">
      <div class="step-kicker">4-қадам · шекті таңдау</div>
      <h4>Біздің деректерде жеңімпаз бірдей</h4>
      <p>Оң жақта түбірдегі энтропия өсімі бойынша ең жақсы алты шек және Gini арқылы есептелген өсім берілген. Сандар басқа, реті бірдей: «сағат ≤ 13» екі өлшем бойынша да ең жақсы, өсімі 0,610 және 1/3.</p>
<p>Сол жақ түйінде де нәтиже бірдей, «босатқан ≤ 2», сондықтан ағаш та бірдей шығады. <code>sklearn</code>-де әдепкі бойынша <code>criterion="gini"</code> тұр: осылайша логарифм есептеудің қажеті жоқ.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Формуланың қайдан шығатынын квадраттан көру оңай. Түйіннен кездейсоқ бір студентті алып, орнына қайтарып, тағы біреуін аламыз. Екеуінің де тапсырған болу ықтималдығы <span class="math-inline" data-tex="p^2"></span>, екеуінің де тапсырмаған болу ықтималдығы <span class="math-inline" data-tex="(1-p)^2"></span>, ал нәтижелердің әртүрлі болу ықтималдығы <span class="math-inline" data-tex="2p(1-p)"></span>. Қабырғасы 1 квадрат салып, екі қабырғасын да <span class="math-inline" data-tex="p"></span> нүктесінде бөлсек, бұл үш ықтималдық аудандарға айналады: жасыл бұрыш, қызыл бұрыш және екі сары тіктөртбұрыш. Gini индексі сары ауданға тең:
</p>

<div class="math-display" data-tex="G = 1 - p^2 - (1-p)^2 = 2p(1-p)"></div>

<p>
  «Сағат ≤ 13» сұрағынан кейінгі сол жақ түйінде тапсырғандар үлесі <span class="math-inline" data-tex="1/6"></span> және <span class="math-inline" data-tex="G = 2 \cdot \tfrac{1}{6} \cdot \tfrac{5}{6} = \tfrac{10}{36}"></span>. Таза түйінде қабырға кесінділерінің бірінің ұзындығы нөл, сары тіктөртбұрыштар жоқ, <span class="math-inline" data-tex="G = 0"></span>. Ең үлкен мән 0,5 <span class="math-inline" data-tex="p = 1/2"></span> болғанда, квадрат төрт тең бөлікке бөлінгенде шығады.
</p>

<p>
  Gini бойынша өсім ақпарат өсімімен бірдей тәртіппен есептеледі, тек <span class="math-inline" data-tex="H"></span> орнына <span class="math-inline" data-tex="G"></span> қойылады:
</p>

<div class="math-display" data-tex="\Delta G = G(\text{ата түйін}) - \frac{n_L}{n}G_L - \frac{n_R}{n}G_R = 0{,}5 - \frac{6}{10}\cdot\frac{10}{36} - \frac{4}{10}\cdot 0 = \frac{1}{3}"></div>

<p>
  Төменде 4-бөлімдегі шектерді тексеру қайталанады, бірақ екі топ үшін де Gini толық есептеледі. Мынаны байқап көріңіз: «сағат ≤ 13» шегінде оң жақ квадрат тұтас жасыл, ал сол жақ квадратта ауданы 10/36 болатын жіңішке сары жолақ бар. «Сағат ≤ 11» шегінде екі топта да бес студент, әрқайсысында басқа кластан бір студент бар, квадраттар айнадағыдай симметриялы, <span class="math-inline" data-tex="G_L = G_R = 8/25 = 0{,}32"></span>, ал өсім 0,180-ге дейін түседі. Ең әлсіз шек «босатқан ≤ 5,5» 0,024 береді: екі топтың квадраттары да түбірдің квадратынан айырмасы аз.
</p>

<div class="dt-live" id="giniLive">
  <div class="dt-live-head"><strong>Интерактив: шектерді Gini индексі бойынша тексеру</strong>
    <p>Сол 16 шек тексеріледі, бірақ біртексіздік Gini арқылы есептеледі. Әр топ үшін студенттер жұптарының квадраты көрсетілген: оның сары бөлігі Gini индексіне тең. Төменде Gini бойынша өсім энтропия өсімінің қасында тұр.</p></div>
  <div class="dt-live-grid">
    <div><svg id="giniPlane" viewBox="0 0 520 450" role="img" aria-label="Жазықтықтағы студенттер және ағымдағы шек"></svg></div>
    <div class="dt-controls">
      <div class="dt-seg"><button type="button" data-gf="0" aria-pressed="true">сағат</button><button type="button" data-gf="1" aria-pressed="false">босатқан сабақ</button></div>
      <div class="dt-control"><label for="giniR"><span>шек</span><output id="giniT">—</output></label>
        <input id="giniR" type="range" min="0" max="8" step="1" value="5"></div>
      <div class="dt-metrics">
        <div class="dt-metric"><span>түбірдің Gini индексі</span><strong>0,500</strong></div>
        <div class="dt-metric"><span>балалардың салмақталған Gini</span><strong id="giniW">—</strong></div>
        <div class="dt-metric is-main"><span>Gini бойынша өсім ΔG</span><strong id="giniG">—</strong></div>
        <div class="dt-metric"><span>энтропия өсімі IG</span><strong id="giniIG">—</strong></div>
        <div class="dt-metric"><span>16 шек арасындағы орны</span><strong id="giniRank">—</strong></div>
      </div>
    </div>
  </div>
  <div class="dt-groups">
    <div class="dt-group"><svg id="giniSqL" viewBox="0 0 420 240" role="img" aria-label="Сол жақ топтың жұптар квадраты"></svg><div class="dt-formula" id="giniFL"></div></div>
    <div class="dt-group"><svg id="giniSqR" viewBox="0 0 420 240" role="img" aria-label="Оң жақ топтың жұптар квадраты"></svg><div class="dt-formula" id="giniFR"></div></div>
  </div>
  <div class="dt-formula" id="giniFW"></div>
  <div class="dt-bars"><svg id="giniBars" viewBox="0 0 900 220" role="img" aria-label="Барлық 16 шектің Gini бойынша өсімі және энтропия өсімі"></svg></div>
</div>
<script>
(function () {
  var svg = document.getElementById('giniPlane');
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
  function G(k, n) { if (n === 0) return 0; var p = k / n; return 1 - p * p - (1 - p) * (1 - p); }
  var D = [[2, 3, 0], [4, 7, 0], [6, 4, 0], [8, 1, 1], [10, 8, 0], [12, 5, 0], [14, 2, 1], [16, 6, 1], [18, 3, 1], [20, 4, 1]];
  var NAMES = ['сағат', 'босатқан сабақ'];
  var cands = [];
  [0, 1].forEach(function (f) {
    var vals = Array.from(new Set(D.map(function (r) { return r[f]; }))).sort(function (a, b) { return a - b; });
    for (var i = 0; i + 1 < vals.length; i++) {
      var t = (vals[i] + vals[i + 1]) / 2;
      var L = D.filter(function (r) { return r[f] <= t; }), R = D.filter(function (r) { return r[f] > t; });
      var kL = L.filter(function (r) { return r[2]; }).length, kR = R.filter(function (r) { return r[2]; }).length;
      var gL = G(kL, L.length), gR = G(kR, R.length), w = (L.length * gL + R.length * gR) / D.length;
      var ig = 1 - (L.length * H(kL, L.length) + R.length * H(kR, R.length)) / D.length;
      cands.push({f: f, t: t, nL: L.length, kL: kL, nR: R.length, kR: kR, gL: gL, gR: gR, w: w, g: 0.5 - w, ig: ig});
    }
  });
  var sorted = cands.slice().sort(function (a, b) { return b.g - a.g; });
  function rank(c) { return sorted.filter(function (q) { return q.g > c.g + 1e-9; }).length + 1; }
  var best = sorted[0];
  var st = {f: 0, i: 5};
  var P = {x0: 60, y0: 390, kx: 20, ky: 32};
  function X(h) { return P.x0 + h * P.kx; }
  function Y(a) { return P.y0 - a * P.ky; }
  function num(v) { return String(v).replace('.', ','); }
  function list() { return cands.filter(function (c) { return c.f === st.f; }); }
  function clear(s, w, h) { while (s.firstChild) s.removeChild(s.firstChild); s.appendChild(el('rect', {x: 0, y: 0, width: w, height: h, fill: '#FFFFFF'})); }
  function drawPlane(c) {
    clear(svg, 520, 450);
    var W = 22 * P.kx, Hh = 10 * P.ky;
    var tint = function (k, n) { return k === n ? '#EEF6E2' : (k === 0 ? '#FCE9E9' : '#F7F4EC'); };
    svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Hh, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    if (c.f === 0) {
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: X(c.t) - P.x0, height: Hh, fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: X(c.t), y: Y(10), width: X(22) - X(c.t), height: Hh, fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: X(c.t), y1: Y(10), x2: X(c.t), y2: P.y0, stroke: '#C29E08', 'stroke-width': 3}));
      svg.appendChild(el('text', {x: X(c.t), y: Y(10) - 8, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, 'сағат = ' + num(c.t)));
    } else {
      svg.appendChild(el('rect', {x: P.x0, y: Y(c.t), width: W, height: P.y0 - Y(c.t), fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Y(c.t) - Y(10), fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: P.x0, y1: Y(c.t), x2: X(22), y2: Y(c.t), stroke: '#C29E08', 'stroke-width': 3}));
      svg.appendChild(el('text', {x: X(22) - 6, y: Y(c.t) - 7, 'text-anchor': 'end', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, 'босатқан = ' + num(c.t)));
    }
    for (var h = 0; h <= 20; h += 4) svg.appendChild(el('text', {x: X(h), y: P.y0 + 20, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850'}, String(h)));
    for (var a = 0; a <= 10; a += 2) svg.appendChild(el('text', {x: P.x0 - 9, y: Y(a) + 5, 'text-anchor': 'end', 'font-size': 13, fill: '#5E5850'}, String(a)));
    svg.appendChild(el('text', {x: X(11), y: P.y0 + 42, 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850'}, 'дайындық сағаты'));
    svg.appendChild(el('text', {x: 22, y: Y(5), 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850', transform: 'rotate(-90 22 ' + Y(5) + ')'}, 'босатқан сабақ'));
    D.forEach(function (r, i) {
      svg.appendChild(el('circle', {cx: X(r[0]), cy: Y(r[1]), r: 11.5, fill: r[2] ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: X(r[0]), y: Y(r[1]) + 4.5, 'text-anchor': 'middle', 'font-size': 12, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
  }
  function drawSquare(s, title, k, n) {
    clear(s, 420, 240);
    var p = k / n, S = 160, x0 = 26, y0 = 60;
    s.appendChild(el('text', {x: 6, y: 20, 'font-size': 17, 'font-weight': 700, fill: '#111111'}, title + ': ' + n + ' студент, тапсырды ' + k));
    var step = Math.min(14, 300 / n);
    for (var i = 0; i < n; i++) s.appendChild(el('circle', {cx: 16 + i * step + 5, cy: 38, r: Math.min(5.5, step / 2 - 0.5), fill: i < k ? '#73B222' : '#C30B0A'}));
    var a = p * S;
    var cells = [[0, 0, a, a, '#CFE6B0'], [a, a, S - a, S - a, '#F5C4C4'], [a, 0, S - a, a, '#F1DE8E'], [0, a, a, S - a, '#F1DE8E']];
    cells.forEach(function (q) { if (q[2] > 0 && q[3] > 0) s.appendChild(el('rect', {x: x0 + q[0], y: y0 + q[1], width: q[2], height: q[3], fill: q[4], stroke: '#FFFFFF', 'stroke-width': 1.5})); });
    s.appendChild(el('rect', {x: x0, y: y0, width: S, height: S, fill: 'none', stroke: '#A8A296'}));
    if (a > 14) s.appendChild(el('text', {x: x0 + a / 2, y: y0 - 4, 'text-anchor': 'middle', 'font-size': 13, fill: '#5F9420'}, 'өтті'));
    if (S - a > 14) s.appendChild(el('text', {x: x0 + a + (S - a) / 2, y: y0 - 4, 'text-anchor': 'middle', 'font-size': 13, fill: '#9C0908'}, 'өтпеді'));
    s.appendChild(el('text', {x: x0 + S / 2, y: y0 + S + 18, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850'}, 'бірінші студент'));
    s.appendChild(el('text', {x: x0 - 10, y: y0 + S / 2, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850', transform: 'rotate(-90 ' + (x0 - 10) + ' ' + (y0 + S / 2) + ')'}, 'екінші студент'));
    var lx = 208, rows = [
      ['#CFE6B0', 'екеуі де тапсырды', 'p²', p * p],
      ['#F5C4C4', 'екеуі де тапсырмады', '(1−p)²', (1 - p) * (1 - p)],
      ['#F1DE8E', 'нәтижелер әртүрлі', '2p(1−p) = G', 2 * p * (1 - p)]];
    rows.forEach(function (r, j) {
      var y = 82 + j * 50;
      s.appendChild(el('rect', {x: lx, y: y - 14, width: 18, height: 18, fill: r[0], stroke: '#A8A296'}));
      s.appendChild(el('text', {x: lx + 26, y: y, 'font-size': 15, fill: '#111111', 'font-weight': j === 2 ? 700 : 400}, r[1]));
      s.appendChild(el('text', {x: lx + 26, y: y + 20, 'font-size': 15, fill: j === 2 ? '#8F7406' : '#5E5850', 'font-weight': j === 2 ? 700 : 400}, r[2] + ' = ' + fmt(r[3], 3)));
    });
  }
  function gtex(name, k, n) {
    var f = function (a) { return '\\left(\\tfrac{' + a + '}{' + n + '}\\right)^2'; };
    if (k === 0 || k === n) return name + ' = 1 - ' + f(k) + ' - ' + f(n - k) + ' = 0';
    return name + ' = 1 - ' + f(k) + ' - ' + f(n - k) + ' = \\tfrac{' + (2 * k * (n - k)) + '}{' + (n * n) + '} \\approx ' + fmt(G(k, n), 3).replace(',', '{,}');
  }
  var bars = document.getElementById('giniBars');
  function drawBars(c) {
    clear(bars, 900, 220);
    var base = 165, k = 200;
    bars.appendChild(el('line', {x1: 30, y1: base, x2: 890, y2: base, stroke: '#D8D4C8'}));
    bars.appendChild(el('rect', {x: 30, y: 8, width: 12, height: 12, fill: '#C29E08'}));
    bars.appendChild(el('text', {x: 48, y: 19, 'font-size': 13, fill: '#5E5850'}, 'Gini өсімі'));
    bars.appendChild(el('rect', {x: 170, y: 8, width: 12, height: 12, fill: '#3576C0'}));
    bars.appendChild(el('text', {x: 188, y: 19, 'font-size': 13, fill: '#5E5850'}, 'энтропия өсімі (салыстыру үшін, шкаласы бірдей)'));
    cands.forEach(function (q, j) {
      var x = q.f === 0 ? 50 + j * 50 : 50 + 9 * 50 + 40 + (j - 9) * 50;
      var on = q === c;
      [[q.g, on ? '#C29E08' : '#E6D9A4', 0], [q.ig, on ? '#3576C0' : '#BFD2EA', 17]].forEach(function (b) {
        var r = el('rect', {x: x + b[2], y: base - b[0] * k - 1, width: 16, height: b[0] * k + 1, rx: 2, 'class': 'bar', fill: b[1]});
        r.addEventListener('click', function () { st.f = q.f; st.i = list().indexOf(q); sync(); });
        bars.appendChild(r);
      });
      if (on) {
        bars.appendChild(el('text', {x: x + 15, y: base - q.g * k - 6, 'text-anchor': 'end', 'font-size': 11, 'font-weight': 700, fill: '#8F7406'}, fmt(q.g, 3)));
        bars.appendChild(el('text', {x: x + 18, y: base - q.ig * k - 6, 'text-anchor': 'start', 'font-size': 11, 'font-weight': 700, fill: '#2A5E9B'}, fmt(q.ig, 3)));
      }
      bars.appendChild(el('text', {x: x + 17, y: base + 16, 'text-anchor': 'middle', 'font-size': 12, fill: on ? '#111111' : '#5E5850', 'font-weight': on ? 700 : 400}, num(q.t)));
    });
    bars.appendChild(el('text', {x: 50 + 4 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'сағат бойынша шектер'));
    bars.appendChild(el('text', {x: 540 + 3 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'босатқан сабақ бойынша шектер'));
  }
  function sync() {
    var L = list(), range = document.getElementById('giniR');
    range.max = L.length - 1;
    st.i = Math.max(0, Math.min(L.length - 1, st.i));
    range.value = st.i;
    document.querySelectorAll('#giniLive [data-gf]').forEach(function (b) { b.setAttribute('aria-pressed', String(+b.getAttribute('data-gf') === st.f)); });
    var c = L[st.i];
    document.getElementById('giniT').textContent = NAMES[c.f] + ' ≤ ' + num(c.t);
    document.getElementById('giniW').textContent = fmt(c.w, 3);
    document.getElementById('giniG').textContent = fmt(c.g, 3) + (c === best ? '  ★ ең жақсы' : '');
    document.getElementById('giniIG').textContent = fmt(c.ig, 3);
    document.getElementById('giniRank').textContent = rank(c) + '-орын';
    drawPlane(c);
    drawSquare(document.getElementById('giniSqL'), 'солда (≤)', c.kL, c.nL);
    drawSquare(document.getElementById('giniSqR'), 'оңда (>)', c.kR, c.nR);
    tex(document.getElementById('giniFL'), gtex('G_L', c.kL, c.nL), 'G_L = ' + fmt(c.gL, 3));
    tex(document.getElementById('giniFR'), gtex('G_R', c.kR, c.nR), 'G_R = ' + fmt(c.gR, 3));
    var src = '\\Delta G = 0{,}5 - \\tfrac{' + c.nL + '}{10}\\cdot ' + fmt(c.gL, 3).replace(',', '{,}') + ' - \\tfrac{' + c.nR + '}{10}\\cdot '
            + fmt(c.gR, 3).replace(',', '{,}') + ' = ' + fmt(c.g, 3).replace(',', '{,}');
    tex(document.getElementById('giniFW'), src, 'ΔG = ' + fmt(c.g, 3));
    drawBars(c);
  }
  document.getElementById('giniR').addEventListener('input', function (ev) { st.i = +ev.target.value; sync(); });
  document.querySelectorAll('#giniLive [data-gf]').forEach(function (b) {
    b.addEventListener('click', function () { var f = +b.getAttribute('data-gf'); if (f !== st.f) { st.f = f; st.i = 0; } sync(); });
  });
  sync();
})();
</script>

<p>
  Сары бағандар көк бағандардан шамамен екі есе аласа, бірақ олармен бірге өсіп, бірге кемиді: әр шектің Gini бойынша орны энтропия бойынша орнымен бірдей, орындар тең болған жағдайларда да солай. Мысалы, «сағат ≤ 7» мен «сағат ≤ 15» екі рейтингте де екінші орынды бөліседі. Бұл <span class="math-inline" data-tex="2G(p)"></span> қисығының <span class="math-inline" data-tex="H(p)"></span> қисығын дерлік қайталайтынынан шығады, жоғарыдағы сызбаның соңғы қадамын қараңыз.
</p>

<p>
  Іс жүзінде өлшемді таңдау көбіне сапаға айтарлықтай әсер етпейді. Gini сәл жылдамырақ, өйткені онда логарифмнің орнына квадраттар бар. Энтропия кластардың бірінің үлесі аз түйіндерге қаттырақ айып салады (қисықтың бүйірлері тігірек), сондықтан теңгерілмеген деректерде кейде соны таңдайды.
</p>

## 7-бөлім. Шамадан тыс үйрену: ағаш шуды жаттап алады

<p>
  Шектеусіз ағаш барлық жапырақ таза болғанша өседі. Біздің он студентте бұған екі сұрақ жетті. Деректерде нәтижесін белгілермен түсіндіруге болмайтын студент болса не болатынын көрейік.
</p>

<div class="stage" id="stageOverfit" tabindex="0">
  <div class="stage-figure">
<svg id="dtOverfit" viewBox="0 0 960 500" role="img" aria-label="Шамадан тыс үйрену: толық ағаш бір студент үшін бұрыш қиып алады, тереңдігі 2 ағаш оны елемейді"><style>#dtOverfit { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">студенттер жазықтықта</text>
<text x="515" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ағаш</text>
<g data-key="ax"><rect x="70" y="60" width="418" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="146" y1="420" x2="146" y2="425" stroke="#5E5850" stroke-width="1"/><text x="146" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="222" y1="420" x2="222" y2="425" stroke="#5E5850" stroke-width="1"/><text x="222" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="298" y1="420" x2="298" y2="425" stroke="#5E5850" stroke-width="1"/><text x="298" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="374" y1="420" x2="374" y2="425" stroke="#5E5850" stroke-width="1"/><text x="374" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="450" y1="420" x2="450" y2="425" stroke="#5E5850" stroke-width="1"/><text x="450" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="279" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">дайындық сағаты</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240)">босатқан сабақ</text></g>
<g data-key="reg0" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="60" width="247" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regF" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="150" width="247" height="198" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="70" y="60" width="142.5" height="90" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="212.5" y="60" width="104.5" height="90" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="212.5" y1="60" x2="212.5" y2="150" stroke="#C29E08" stroke-width="2.2"/><line x1="70" y1="150" x2="317" y2="150" stroke="#C29E08" stroke-width="2.2"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regM" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="60" width="247" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="box" data-only="1"><rect x="70" y="60" width="142.5" height="90" rx="0" fill="none" stroke="#3576C0" stroke-width="2.6"/><text x="218.5" y="78" font-size="11.59" fill="#2A5E9B" text-anchor="start" font-weight="700">бір студенті бар</text><text x="218.5" y="94" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">жапырақ</text></g>
<g data-key="pts"><circle cx="108" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="108" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="146" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="146" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="184" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="184" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="222" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="222" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="260" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="298" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="298" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="336" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="336" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="374" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="374" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="412" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="412" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="450" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="450" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="s11" data-only="1"><circle cx="165" cy="132" r="12.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="165" y="136.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">11</text><text x="183" y="162" font-size="12" fill="#5F9420" text-anchor="start" font-weight="700">11-студент</text></g>
<g data-key="r11" data-only="1"><circle cx="165" cy="132" r="19" fill="none" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="4 3"/></g>
<g data-key="test" data-only="1"><rect x="117" y="86" width="20" height="20" rx="3" fill="#C30B0A" stroke="#3576C0" stroke-width="2.4"/><rect x="193" y="86" width="20" height="20" rx="3" fill="#C30B0A" stroke="#3576C0" stroke-width="2.4"/><rect x="250" y="374" width="20" height="20" rx="3" fill="#73B222" stroke="#3576C0" stroke-width="2.4"/><rect x="383" y="266" width="20" height="20" rx="3" fill="#73B222" stroke="#3576C0" stroke-width="2.4"/><rect x="269" y="266" width="20" height="20" rx="3" fill="#C30B0A" stroke="#3576C0" stroke-width="2.4"/><rect x="402" y="158" width="20" height="20" rx="3" fill="#73B222" stroke="#3576C0" stroke-width="2.4"/></g>
<g data-key="errF" data-only="1"><circle cx="127" cy="96" r="17" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/><circle cx="203" cy="96" r="17" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/></g>
<g data-key="errM" data-only="1"><circle cx="165" cy="132" r="19" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/></g>
<g data-key="tO" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="588.33" cy="354" r="5" fill="#73B222"/><rect x="690" y="313" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="709" cy="354" r="5" fill="#C30B0A"/><circle cx="722" cy="354" r="5" fill="#C30B0A"/><circle cx="735" cy="354" r="5" fill="#C30B0A"/><circle cx="748" cy="354" r="5" fill="#C30B0A"/><circle cx="761" cy="354" r="5" fill="#C30B0A"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2</text><circle cx="629.17" cy="224" r="5" fill="#73B222"/><circle cx="642.17" cy="224" r="5" fill="#C30B0A"/><circle cx="655.17" cy="224" r="5" fill="#C30B0A"/><circle cx="668.17" cy="224" r="5" fill="#C30B0A"/><circle cx="681.17" cy="224" r="5" fill="#C30B0A"/><circle cx="694.17" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="862.17" cy="224" r="5" fill="#73B222"/><circle cx="875.17" cy="224" r="5" fill="#73B222"/><circle cx="888.17" cy="224" r="5" fill="#73B222"/><circle cx="901.17" cy="224" r="5" fill="#73B222"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="713.17" cy="94" r="5" fill="#73B222"/><circle cx="726.17" cy="94" r="5" fill="#73B222"/><circle cx="739.17" cy="94" r="5" fill="#73B222"/><circle cx="752.17" cy="94" r="5" fill="#73B222"/><circle cx="765.17" cy="94" r="5" fill="#73B222"/><circle cx="778.17" cy="94" r="5" fill="#C30B0A"/><circle cx="791.17" cy="94" r="5" fill="#C30B0A"/><circle cx="804.17" cy="94" r="5" fill="#C30B0A"/><circle cx="817.17" cy="94" r="5" fill="#C30B0A"/><circle cx="830.17" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="tF" data-only="1"><line x1="773.5" y1="97" x2="636" y2="137" stroke="#A8A296" stroke-width="1.6"/><text x="688.75" y="121" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="636" y1="187" x2="559" y2="227" stroke="#A8A296" stroke-width="1.6"/><text x="581.5" y="211" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="636" y1="187" x2="713" y2="227" stroke="#A8A296" stroke-width="1.6"/><text x="690.5" y="211" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="713" y1="277" x2="647" y2="317" stroke="#A8A296" stroke-width="1.6"/><text x="664" y="301" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="713" y1="277" x2="779" y2="317" stroke="#A8A296" stroke-width="1.6"/><text x="762" y="301" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="779" y1="367" x2="735" y2="407" stroke="#A8A296" stroke-width="1.6"/><text x="741" y="391" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="779" y1="367" x2="823" y2="407" stroke="#A8A296" stroke-width="1.6"/><text x="817" y="391" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="773.5" y1="97" x2="911" y2="137" stroke="#A8A296" stroke-width="1.6"/><text x="858.25" y="121" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="519" y="227" width="80" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="559" y="246" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="559" cy="266" r="5" fill="#73B222"/><rect x="607" y="317" width="80" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="647" y="336" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="627.5" cy="356" r="5" fill="#C30B0A"/><circle cx="640.5" cy="356" r="5" fill="#C30B0A"/><circle cx="653.5" cy="356" r="5" fill="#C30B0A"/><circle cx="666.5" cy="356" r="5" fill="#C30B0A"/><rect x="695" y="407" width="80" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="735" y="426" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="735" cy="446" r="5" fill="#73B222"/><rect x="783" y="407" width="80" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="823" y="426" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="823" cy="446" r="5" fill="#C30B0A"/><rect x="717" y="317" width="124" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="779" y="336" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 7,5</text><circle cx="772.5" cy="356" r="5" fill="#73B222"/><circle cx="785.5" cy="356" r="5" fill="#C30B0A"/><rect x="651" y="227" width="124" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="713" y="246" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 7,5</text><circle cx="680.5" cy="266" r="5" fill="#73B222"/><circle cx="693.5" cy="266" r="5" fill="#C30B0A"/><circle cx="706.5" cy="266" r="5" fill="#C30B0A"/><circle cx="719.5" cy="266" r="5" fill="#C30B0A"/><circle cx="732.5" cy="266" r="5" fill="#C30B0A"/><circle cx="745.5" cy="266" r="5" fill="#C30B0A"/><rect x="574" y="137" width="124" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="636" y="156" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2</text><circle cx="597" cy="176" r="5" fill="#73B222"/><circle cx="610" cy="176" r="5" fill="#73B222"/><circle cx="623" cy="176" r="5" fill="#C30B0A"/><circle cx="636" cy="176" r="5" fill="#C30B0A"/><circle cx="649" cy="176" r="5" fill="#C30B0A"/><circle cx="662" cy="176" r="5" fill="#C30B0A"/><circle cx="675" cy="176" r="5" fill="#C30B0A"/><rect x="871" y="137" width="80" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="911" y="156" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="891.5" cy="176" r="5" fill="#73B222"/><circle cx="904.5" cy="176" r="5" fill="#73B222"/><circle cx="917.5" cy="176" r="5" fill="#73B222"/><circle cx="930.5" cy="176" r="5" fill="#73B222"/><rect x="698.5" y="47" width="150" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="773.5" y="66" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="708.5" cy="86" r="5" fill="#73B222"/><circle cx="721.5" cy="86" r="5" fill="#73B222"/><circle cx="734.5" cy="86" r="5" fill="#73B222"/><circle cx="747.5" cy="86" r="5" fill="#73B222"/><circle cx="760.5" cy="86" r="5" fill="#73B222"/><circle cx="773.5" cy="86" r="5" fill="#73B222"/><circle cx="786.5" cy="86" r="5" fill="#C30B0A"/><circle cx="799.5" cy="86" r="5" fill="#C30B0A"/><circle cx="812.5" cy="86" r="5" fill="#C30B0A"/><circle cx="825.5" cy="86" r="5" fill="#C30B0A"/><circle cx="838.5" cy="86" r="5" fill="#C30B0A"/></g>
<g data-key="tM" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="588.33" cy="354" r="5" fill="#73B222"/><rect x="688" y="313" width="94" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="702.5" cy="354" r="5" fill="#73B222"/><circle cx="715.5" cy="354" r="5" fill="#C30B0A"/><circle cx="728.5" cy="354" r="5" fill="#C30B0A"/><circle cx="741.5" cy="354" r="5" fill="#C30B0A"/><circle cx="754.5" cy="354" r="5" fill="#C30B0A"/><circle cx="767.5" cy="354" r="5" fill="#C30B0A"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2</text><circle cx="622.67" cy="224" r="5" fill="#73B222"/><circle cx="635.67" cy="224" r="5" fill="#73B222"/><circle cx="648.67" cy="224" r="5" fill="#C30B0A"/><circle cx="661.67" cy="224" r="5" fill="#C30B0A"/><circle cx="674.67" cy="224" r="5" fill="#C30B0A"/><circle cx="687.67" cy="224" r="5" fill="#C30B0A"/><circle cx="700.67" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="862.17" cy="224" r="5" fill="#73B222"/><circle cx="875.17" cy="224" r="5" fill="#73B222"/><circle cx="888.17" cy="224" r="5" fill="#73B222"/><circle cx="901.17" cy="224" r="5" fill="#73B222"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="706.67" cy="94" r="5" fill="#73B222"/><circle cx="719.67" cy="94" r="5" fill="#73B222"/><circle cx="732.67" cy="94" r="5" fill="#73B222"/><circle cx="745.67" cy="94" r="5" fill="#73B222"/><circle cx="758.67" cy="94" r="5" fill="#73B222"/><circle cx="771.67" cy="94" r="5" fill="#73B222"/><circle cx="784.67" cy="94" r="5" fill="#C30B0A"/><circle cx="797.67" cy="94" r="5" fill="#C30B0A"/><circle cx="810.67" cy="94" r="5" fill="#C30B0A"/><circle cx="823.67" cy="94" r="5" fill="#C30B0A"/><circle cx="836.67" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="sF0" data-only="1"><text x="955" y="30" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">оқытуда дұрыс: 11-ден 11</text></g>
<g data-key="sF" data-only="1"><text x="955" y="30" font-size="13" fill="#9C0908" text-anchor="end" font-weight="700">оқыту: 11-ден 11 · жаңа: 6-дан 4</text></g>
<g data-key="sM" data-only="1"><text x="955" y="30" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">оқыту: 11-ден 10 · жаңа: 6-дан 6</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">дөңгелектер: оқыту студенттері · шаршылар: жаңа студенттер, түсі шынайы нәтижесін көрсетеді</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax reg0 pts s11 r11 tO" data-focus="s11 r11">
      <div class="step-kicker">1-қадам · деректердегі жаңа студент</div>
      <h4>11-студент: 5 сағат, 8 босатқан сабақ, тапсырды</h4>
      <p>Оқыту деректеріне он бірінші студентті қосайық. Ол аз дайындалған, сабақтардың бәрін дерлік босатқан, бірақ емтиханды тапсырған. Мұндай жағдайлар болады: білетін билеті түскен, көшіріп алған, оқытушының көңіл күйі жақсы болған. Белгілер мұны түсіндірмейді, модель үшін бұл шу.</p>
<p>Ескі ағаш ол туралы «тапсырмайды» деп жауап берер еді: нүкте қызыл аймақта жатыр. Ағашты барлық 11 студентте қайта оқытайық.</p>
    </div>
    <div class="step-panel" data-on="ax regF pts s11 tF box sF0" data-focus="tF box">
      <div class="step-kicker">2-қадам · толық ағаш</div>
      <h4>Ағаш бір студент үшін бұрыш қиып алды</h4>
      <p>Шектеусіз ағаш барлық жапырақ таза болғанша өседі. Алғашқы екі сұрақ бұрынғыдай. Содан кейін 11-студент тапсырмаған бес студенттің арасында жалғыз тұрған сол жақ жоғарғы түйін тағы екі рет бөлінеді: «босатқан ≤ 7,5», одан кейін «сағат ≤ 7,5».</p>
<p>Тереңдік 4 және бес жапырақ шықты. Көк жақтау тек 11-студент тұрған жапырақты көрсетеді: осы жапырақ бойынша сағаты 7,5-тен аспайтын және босатқан сабағы 7,5-тен көп кез келген студент «тапсырады» деген жауап алады. Оқыту деректерінде қате жоқ, 11-ден 11.</p>
    </div>
    <div class="step-panel" data-on="ax regF pts s11 tF box test errF sF" data-focus="test errF sF">
      <div class="step-kicker">3-қадам · жаңаларда тексеру</div>
      <h4>Жаңа студенттерде бұрыш екі қате береді</h4>
      <p>Оқытуда болмаған алты жаңа студентті алайық; шаршылар олардың шынайы нәтижесіне қарай боялған. Екеуі 3 және 7 сағат дайындалған, әрқайсысы 9 сабақ босатқан және тапсырмаған. Екеуі де қиып алынған бұрышқа түсті, ағаш оларға «тапсырады» деп жауап берді.</p>
<p>Нәтиже: оқытуда 11-ден 11, жаңаларда 6-дан 4. Ағаш бір студенттің кездейсоқтығын жаттап алып, оны маңайына түскендердің бәріне таратады. Бұл шамадан тыс үйрену деп аталады.</p>
    </div>
    <div class="step-panel" data-on="ax regM pts s11 tM test errM sM" data-focus="tM errM sM">
      <div class="step-kicker">4-қадам · тереңдік 2</div>
      <h4>Тереңдікті шектеу бұрышты жояды</h4>
      <p>Ағашты <code>max_depth=2</code> мәнімен оқытайық. Екі сұрақтан кейін өсу тоқтайды, сол жақ жоғарғы жапырақ аралас болып қалады: онда 6 студент бар, 1-і тапсырған. Жапырақтың көпшілік бойынша жауабы «тапсырмады», ал 1/6 үлесі бұл жапырақта ерекше жағдайлар болатынын көрсетеді.</p>
<p>Енді 11-студент қате жіктеледі, оқытуда 11-ден 10. Есесіне жаңаларда 6-дан 6. Оқытудағы шағын қате мұнда модельдің жауаптарын бір кездейсоқ нүктеге икемдемегенін білдіреді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Белгілері бірдей, белгілемесі әртүрлі екі объект болмаса, толық ағаштың оқыту деректеріндегі қатесі әрдайым нөлге тең. Сондықтан ағаштың сапасын бұл қате бойынша бағалауға болмайды: оны ағаш көрмеген деректерде бағалау керек. Жоғарыдағы сызбадағы алты жаңа студент осындай бөлек қалдырылған жиынды құрайды.
</p>

<p>
  Ағаштың өсуі гиперпараметрлермен шектеледі. <code>sklearn</code>-де ең жиі қолданылатындары:
</p>

<ul>
  <li><code>max_depth</code>: түбірден жапыраққа дейінгі ең көп сұрақ саны;</li>
  <li><code>min_samples_leaf</code>: әр жапырақта қанша объект қалуы керек; мәні 2 болса, жалғыз 11-студенттен тұратын жапыраққа тыйым салынады, бірақ жалғыз 4-студенттен тұратын жапыраққа да тыйым салынады, мұның немен аяқталатыны 9-бөлімде көрінеді;</li>
  <li><code>min_samples_split</code>: түйінді бөлуге болуы үшін онда қанша объект болуы керек;</li>
  <li><code>ccp_alpha</code>: дайын ағашты бұтау (pruning). Бұтақ жапырақтардың жиынтық біртексіздігін әр қосылған жапыраққа шаққанда кемінде <code>ccp_alpha</code> шамасына азайтса ғана қалдырылады.</li>
</ul>

<p>
  Мәндер бөлек қалдырылған жиындағы сапа бойынша немесе кросс-валидациямен таңдалады: ағаш әртүрлі <code>max_depth</code> мәндерімен оқытылып, көрмеген деректердегі қатесі азы алынады.
</p>

## 8-бөлім. Тұрақсыздық: бір белгілеме бүкіл ағашты өзгертеді

<p>
  Жалғыз ағаштың екінші әлсіздігі де бар. Түбірдегі сұрақ ашкөз түрде, өсімнің максимумы бойынша таңдалады, екі шектің өсімі жақын болса, деректердің аздап өзгеруі жеңімпазды ауыстырады. Ал түбірдегі басқа сұрақ төмендегі барлық бұтақта басқа топтар береді.
</p>

<div class="stage" id="stageUnstable" tabindex="0">
  <div class="stage-figure">
<svg id="dtUnstable" viewBox="0 0 960 500" role="img" aria-label="Ағаштың тұрақсыздығы: бір белгілеменің өзгеруі түбірді өзгертеді, үш ағаш дауыс береді"><style>#dtUnstable { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">студенттер жазықтықта</text>
<text x="515" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">ағаш</text>
<g data-key="ax"><rect x="70" y="60" width="418" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="146" y1="420" x2="146" y2="425" stroke="#5E5850" stroke-width="1"/><text x="146" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="222" y1="420" x2="222" y2="425" stroke="#5E5850" stroke-width="1"/><text x="222" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="298" y1="420" x2="298" y2="425" stroke="#5E5850" stroke-width="1"/><text x="298" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="374" y1="420" x2="374" y2="425" stroke="#5E5850" stroke-width="1"/><text x="374" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="450" y1="420" x2="450" y2="425" stroke="#5E5850" stroke-width="1"/><text x="450" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="279" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">дайындық сағаты</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240)">босатқан сабақ</text></g>
<g data-key="reg0" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="60" width="247" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regX" data-only="1"><rect x="70" y="258" width="133" height="162" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="203" y="258" width="285" height="162" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="203" y1="258" x2="203" y2="420" stroke="#C29E08" stroke-width="2.2"/><rect x="70" y="60" width="418" height="198" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="258" x2="488" y2="258" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regN" data-only="1"><rect x="70" y="60" width="247" height="360" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="pts"><circle cx="108" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="108" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="146" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="146" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="184" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="184" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="260" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="298" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="298" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="336" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="336" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="412" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="412" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="450" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="450" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="p8g" data-only="1"><circle cx="374" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="374" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text></g>
<g data-key="p8r" data-only="1"><circle cx="374" cy="204" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="374" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text></g>
<g data-key="p4" data-only="1"><circle cx="222" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="222" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g>
<g data-key="r8" data-only="1"><circle cx="374" cy="204" r="19" fill="none" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="4 3"/><text x="374" y="178" font-size="12" fill="#2A5E9B" text-anchor="middle" font-weight="700">8-студент</text></g>
<g data-key="r4" data-only="1"><circle cx="222" cy="384" r="19" fill="none" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="4 3"/><text x="246" y="389" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">4-студент алынды</text></g>
<g data-key="tO" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="588.33" cy="354" r="5" fill="#73B222"/><rect x="690" y="313" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="709" cy="354" r="5" fill="#C30B0A"/><circle cx="722" cy="354" r="5" fill="#C30B0A"/><circle cx="735" cy="354" r="5" fill="#C30B0A"/><circle cx="748" cy="354" r="5" fill="#C30B0A"/><circle cx="761" cy="354" r="5" fill="#C30B0A"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2</text><circle cx="629.17" cy="224" r="5" fill="#73B222"/><circle cx="642.17" cy="224" r="5" fill="#C30B0A"/><circle cx="655.17" cy="224" r="5" fill="#C30B0A"/><circle cx="668.17" cy="224" r="5" fill="#C30B0A"/><circle cx="681.17" cy="224" r="5" fill="#C30B0A"/><circle cx="694.17" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="862.17" cy="224" r="5" fill="#73B222"/><circle cx="875.17" cy="224" r="5" fill="#73B222"/><circle cx="888.17" cy="224" r="5" fill="#73B222"/><circle cx="901.17" cy="224" r="5" fill="#73B222"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="713.17" cy="94" r="5" fill="#73B222"/><circle cx="726.17" cy="94" r="5" fill="#73B222"/><circle cx="739.17" cy="94" r="5" fill="#73B222"/><circle cx="752.17" cy="94" r="5" fill="#73B222"/><circle cx="765.17" cy="94" r="5" fill="#73B222"/><circle cx="778.17" cy="94" r="5" fill="#C30B0A"/><circle cx="791.17" cy="94" r="5" fill="#C30B0A"/><circle cx="804.17" cy="94" r="5" fill="#C30B0A"/><circle cx="817.17" cy="94" r="5" fill="#C30B0A"/><circle cx="830.17" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="tX" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="581.83" cy="354" r="5" fill="#C30B0A"/><circle cx="594.83" cy="354" r="5" fill="#C30B0A"/><rect x="690" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="715.5" cy="354" r="5" fill="#73B222"/><circle cx="728.5" cy="354" r="5" fill="#73B222"/><circle cx="741.5" cy="354" r="5" fill="#73B222"/><circle cx="754.5" cy="354" r="5" fill="#73B222"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 7</text><circle cx="629.17" cy="224" r="5" fill="#73B222"/><circle cx="642.17" cy="224" r="5" fill="#73B222"/><circle cx="655.17" cy="224" r="5" fill="#73B222"/><circle cx="668.17" cy="224" r="5" fill="#73B222"/><circle cx="681.17" cy="224" r="5" fill="#C30B0A"/><circle cx="694.17" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="862.17" cy="224" r="5" fill="#C30B0A"/><circle cx="875.17" cy="224" r="5" fill="#C30B0A"/><circle cx="888.17" cy="224" r="5" fill="#C30B0A"/><circle cx="901.17" cy="224" r="5" fill="#C30B0A"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 4,5</text><circle cx="713.17" cy="94" r="5" fill="#73B222"/><circle cx="726.17" cy="94" r="5" fill="#73B222"/><circle cx="739.17" cy="94" r="5" fill="#73B222"/><circle cx="752.17" cy="94" r="5" fill="#73B222"/><circle cx="765.17" cy="94" r="5" fill="#C30B0A"/><circle cx="778.17" cy="94" r="5" fill="#C30B0A"/><circle cx="791.17" cy="94" r="5" fill="#C30B0A"/><circle cx="804.17" cy="94" r="5" fill="#C30B0A"/><circle cx="817.17" cy="94" r="5" fill="#C30B0A"/><circle cx="830.17" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="tN" data-only="1"><line x1="735" y1="107" x2="625" y2="203" stroke="#A8A296" stroke-width="1.6"/><text x="664" y="159" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="735" y1="107" x2="845" y2="203" stroke="#A8A296" stroke-width="1.6"/><text x="806" y="159" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="570" y="203" width="110" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="625" y="224" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="599" cy="244" r="5" fill="#C30B0A"/><circle cx="612" cy="244" r="5" fill="#C30B0A"/><circle cx="625" cy="244" r="5" fill="#C30B0A"/><circle cx="638" cy="244" r="5" fill="#C30B0A"/><circle cx="651" cy="244" r="5" fill="#C30B0A"/><rect x="790" y="203" width="110" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="845" y="224" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="825.5" cy="244" r="5" fill="#73B222"/><circle cx="838.5" cy="244" r="5" fill="#73B222"/><circle cx="851.5" cy="244" r="5" fill="#73B222"/><circle cx="864.5" cy="244" r="5" fill="#73B222"/><rect x="660" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="735" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="683" cy="94" r="5" fill="#73B222"/><circle cx="696" cy="94" r="5" fill="#73B222"/><circle cx="709" cy="94" r="5" fill="#73B222"/><circle cx="722" cy="94" r="5" fill="#73B222"/><circle cx="735" cy="94" r="5" fill="#C30B0A"/><circle cx="748" cy="94" r="5" fill="#C30B0A"/><circle cx="761" cy="94" r="5" fill="#C30B0A"/><circle cx="774" cy="94" r="5" fill="#C30B0A"/><circle cx="787" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="gtab" data-only="1"><text x="525" y="84" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">түбірдегі өсім</text><text x="820" y="84" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">бұрын</text><text x="930" y="84" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">енді</text><line x1="525" y1="94" x2="935" y2="94" stroke="#D8D4C8" stroke-width="1"/><text x="525" y="124" font-size="14" fill="#111111" text-anchor="start" font-weight="700">сағат ≤ 13</text><text x="820" y="124" font-size="14" fill="#8F7406" text-anchor="end" font-weight="700">0,610</text><text x="930" y="124" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,256</text><text x="525" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="700">босатқан ≤ 4,5</text><text x="820" y="156" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,125</text><text x="930" y="156" font-size="14" fill="#8F7406" text-anchor="end" font-weight="700">0,420</text><text x="525" y="188" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 17</text><text x="820" y="188" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,236</text><text x="930" y="188" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,322</text><text x="525" y="220" font-size="14" fill="#111111" text-anchor="start" font-weight="400">босатқан ≤ 2,5</text><text x="820" y="220" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,236</text><text x="930" y="220" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,322</text><text x="525" y="252" font-size="14" fill="#111111" text-anchor="start" font-weight="400">сағат ≤ 7</text><text x="820" y="252" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,396</text><text x="930" y="252" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0,281</text><text x="525" y="300" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">бұрынғы және қазіргі жеңімпаз сарымен белгіленген</text></g>
<g data-key="B" data-only="1"><circle cx="355" cy="168" r="12.5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.8"/><text x="355" y="173" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">Б</text></g>
<g data-key="vX" data-only="1"><text x="525" y="470" font-size="13.09" fill="#2A5E9B" text-anchor="start" font-weight="700">Б (15 сағ, 7 босатқан): бұрын «тапсырады», енді «тапсырмайды»</text></g>
<g data-key="forest" data-only="1"><rect x="0" y="0" width="960" height="500" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/><rect x="14" y="52" width="302" height="380" rx="12" fill="#FAFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="165" y="78" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">бастапқы деректер</text><line x1="189.17" y1="135" x2="116.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="136.92" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="116.67" y1="255" x2="68.33" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="76.5" y="294" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="116.67" y1="255" x2="165" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="156.83" y="294" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="189.17" y1="135" x2="261.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="241.42" y="174" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="26.33" y="325" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="68.33" y="344" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="68.33" cy="364" r="5" fill="#73B222"/><rect x="123" y="325" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="165" y="344" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="139" cy="364" r="5" fill="#C30B0A"/><circle cx="152" cy="364" r="5" fill="#C30B0A"/><circle cx="165" cy="364" r="5" fill="#C30B0A"/><circle cx="178" cy="364" r="5" fill="#C30B0A"/><circle cx="191" cy="364" r="5" fill="#C30B0A"/><rect x="56.67" y="205" width="120" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="116.67" y="224" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 2</text><circle cx="84.17" cy="244" r="5" fill="#73B222"/><circle cx="97.17" cy="244" r="5" fill="#C30B0A"/><circle cx="110.17" cy="244" r="5" fill="#C30B0A"/><circle cx="123.17" cy="244" r="5" fill="#C30B0A"/><circle cx="136.17" cy="244" r="5" fill="#C30B0A"/><circle cx="149.17" cy="244" r="5" fill="#C30B0A"/><rect x="219.67" y="205" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="261.67" y="224" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="242.17" cy="244" r="5" fill="#73B222"/><circle cx="255.17" cy="244" r="5" fill="#73B222"/><circle cx="268.17" cy="244" r="5" fill="#73B222"/><circle cx="281.17" cy="244" r="5" fill="#73B222"/><rect x="120.17" y="85" width="138" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="189.17" y="104" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="130.67" cy="124" r="5" fill="#73B222"/><circle cx="143.67" cy="124" r="5" fill="#73B222"/><circle cx="156.67" cy="124" r="5" fill="#73B222"/><circle cx="169.67" cy="124" r="5" fill="#73B222"/><circle cx="182.67" cy="124" r="5" fill="#73B222"/><circle cx="195.67" cy="124" r="5" fill="#C30B0A"/><circle cx="208.67" cy="124" r="5" fill="#C30B0A"/><circle cx="221.67" cy="124" r="5" fill="#C30B0A"/><circle cx="234.67" cy="124" r="5" fill="#C30B0A"/><circle cx="247.67" cy="124" r="5" fill="#C30B0A"/><rect x="85" y="392" width="160" height="30" rx="15" fill="#EEF6E2" stroke="#73B222" stroke-width="1.5"/><text x="165" y="412" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">Б: өтеді</text><rect x="329" y="52" width="302" height="380" rx="12" fill="#FAFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="480" y="78" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">8-студенттің белгілемесі басқа</text><line x1="504.17" y1="135" x2="431.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="451.92" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="431.67" y1="255" x2="383.33" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="391.5" y="294" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="431.67" y1="255" x2="480" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="471.83" y="294" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><line x1="504.17" y1="135" x2="576.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="556.42" y="174" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="341.33" y="325" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="383.33" y="344" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="376.83" cy="364" r="5" fill="#C30B0A"/><circle cx="389.83" cy="364" r="5" fill="#C30B0A"/><rect x="438" y="325" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="480" y="344" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="460.5" cy="364" r="5" fill="#73B222"/><circle cx="473.5" cy="364" r="5" fill="#73B222"/><circle cx="486.5" cy="364" r="5" fill="#73B222"/><circle cx="499.5" cy="364" r="5" fill="#73B222"/><rect x="371.67" y="205" width="120" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="431.67" y="224" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 7</text><circle cx="399.17" cy="244" r="5" fill="#73B222"/><circle cx="412.17" cy="244" r="5" fill="#73B222"/><circle cx="425.17" cy="244" r="5" fill="#73B222"/><circle cx="438.17" cy="244" r="5" fill="#73B222"/><circle cx="451.17" cy="244" r="5" fill="#C30B0A"/><circle cx="464.17" cy="244" r="5" fill="#C30B0A"/><rect x="534.67" y="205" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="576.67" y="224" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="557.17" cy="244" r="5" fill="#C30B0A"/><circle cx="570.17" cy="244" r="5" fill="#C30B0A"/><circle cx="583.17" cy="244" r="5" fill="#C30B0A"/><circle cx="596.17" cy="244" r="5" fill="#C30B0A"/><rect x="435.17" y="85" width="138" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="504.17" y="104" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">босатқан ≤ 4,5</text><circle cx="445.67" cy="124" r="5" fill="#73B222"/><circle cx="458.67" cy="124" r="5" fill="#73B222"/><circle cx="471.67" cy="124" r="5" fill="#73B222"/><circle cx="484.67" cy="124" r="5" fill="#73B222"/><circle cx="497.67" cy="124" r="5" fill="#C30B0A"/><circle cx="510.67" cy="124" r="5" fill="#C30B0A"/><circle cx="523.67" cy="124" r="5" fill="#C30B0A"/><circle cx="536.67" cy="124" r="5" fill="#C30B0A"/><circle cx="549.67" cy="124" r="5" fill="#C30B0A"/><circle cx="562.67" cy="124" r="5" fill="#C30B0A"/><rect x="400" y="392" width="160" height="30" rx="15" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.5"/><text x="480" y="412" font-size="14" fill="#9C0908" text-anchor="middle" font-weight="700">Б: өтпейді</text><rect x="644" y="52" width="302" height="380" rx="12" fill="#FAFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="795" y="78" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">4-студентсіз</text><line x1="795" y1="135" x2="722.5" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="742.75" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">иә</text><line x1="795" y1="135" x2="867.5" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="847.25" y="174" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">жоқ</text><rect x="680.5" y="205" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="722.5" y="224" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">өтпеді</text><circle cx="696.5" cy="244" r="5" fill="#C30B0A"/><circle cx="709.5" cy="244" r="5" fill="#C30B0A"/><circle cx="722.5" cy="244" r="5" fill="#C30B0A"/><circle cx="735.5" cy="244" r="5" fill="#C30B0A"/><circle cx="748.5" cy="244" r="5" fill="#C30B0A"/><rect x="825.5" y="205" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="867.5" y="224" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">өтті</text><circle cx="848" cy="244" r="5" fill="#73B222"/><circle cx="861" cy="244" r="5" fill="#73B222"/><circle cx="874" cy="244" r="5" fill="#73B222"/><circle cx="887" cy="244" r="5" fill="#73B222"/><rect x="732" y="85" width="126" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="795" y="104" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">сағат ≤ 13</text><circle cx="743" cy="124" r="5" fill="#73B222"/><circle cx="756" cy="124" r="5" fill="#73B222"/><circle cx="769" cy="124" r="5" fill="#73B222"/><circle cx="782" cy="124" r="5" fill="#73B222"/><circle cx="795" cy="124" r="5" fill="#C30B0A"/><circle cx="808" cy="124" r="5" fill="#C30B0A"/><circle cx="821" cy="124" r="5" fill="#C30B0A"/><circle cx="834" cy="124" r="5" fill="#C30B0A"/><circle cx="847" cy="124" r="5" fill="#C30B0A"/><rect x="715" y="392" width="160" height="30" rx="15" fill="#EEF6E2" stroke="#73B222" stroke-width="1.5"/><text x="795" y="412" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">Б: өтеді</text><text x="480" y="30" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="700">сәл өзгеше үш жиында оқытылған үш ағаш</text><text x="480" y="466" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Б студенті үшін дауыс беру: 2-ге қарсы 1, жауап «тапсырады»</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">бір белгілеменің өзгеруі немесе бір студентті алу бүкіл ағашты өзгертеді</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax reg0 pts p8g p4 tO r8" data-focus="r8">
      <div class="step-kicker">1-қадам · бастапқы ағаш</div>
      <h4>Ағашымызды және 8-студентті алайық</h4>
      <p>Бұл алғашқы бөлімдердегі ағаш: түбірде «сағат ≤ 13», сол жақта босатқан сабақ туралы сұрақ. 8-студент 16 сағат дайындалып, 6 сабақ босатып, тапсырған.</p>
<p>Емтихан ведомосінде қате бар, шынында 8-студент тапсырмаған делік. Он белгілеменің біреуі өзгереді, нүктелер орнында қалады.</p>
    </div>
    <div class="step-panel" data-on="ax reg0 pts p8r p4 r8 gtab" data-focus="p8r gtab">
      <div class="step-kicker">2-қадам · өсімдерді қайта есептеу</div>
      <h4>Бір белгілеме түбірдегі жеңімпазды ауыстырады</h4>
      <p>Түбірдегі өсімді қайта есептейік. «Сағат ≤ 13» шегінде оң жақ топ енді таза емес: онда 4 студенттің 3-еуі ғана тапсырған, өсім 0,610-нан 0,256-ға түсті.</p>
<p>Есесіне «босатқан ≤ 4,5» өсімі 0,125-тен 0,420-ға көтерілді: бес және одан көп сабақ босатқан студенттердің бәрі енді тапсырмаған. Жаңа түбір осы болады.</p>
    </div>
    <div class="step-panel" data-on="ax regX pts p8r p4 tX" data-focus="tX regX">
      <div class="step-kicker">3-қадам · жаңа ағаш</div>
      <h4>Ағаш тұтас қайта құрылды</h4>
      <p>Жаңа ағаш алдымен босатқан сабақ туралы, содан кейін ғана сағат туралы сұрайды: «босатқан ≤ 4,5», одан кейін «сағат ≤ 7». Жазықтықта шекара бұрылды: бұрын негізгі сызық тік еді, енді көлденең.</p>
<p>Бір белгілеменің өзгеруі бүкіл рекурсиядан өтті. Түбірдегі басқа сұрақ бұтақтарда басқа топтар береді, ал ол топтарда жеңетін шектер де басқа.</p>
    </div>
    <div class="step-panel" data-on="ax regX pts p8r p4 tX B vX" data-focus="B vX">
      <div class="step-kicker">4-қадам · басқа жауаптар</div>
      <h4>Б студенті басқа жауап алады</h4>
      <p>2-бөлімдегі Б студенті (15 сағат, 7 босатқан сабақ) ескі ағаш бойынша «тапсырады», жаңа ағаш бойынша «тапсырмайды»: оның босатқан сабағы 4,5-тен көп, ал бұл бірден жапырақ.</p>
<p>Бір жаңа студент туралы жауап он ескі студенттің бірінің нәтижесі қалай жазылғанына байланысты болып тұр. Жалғыз ағаштың бұл қасиеті жоғары дисперсия деп аталады: оқыту жиыны сәл өзгерсе, модель қатты өзгереді.</p>
    </div>
    <div class="step-panel" data-on="ax regN pts p8g tN r4" data-focus="tN regN r4">
      <div class="step-kicker">5-қадам · бір студентсіз</div>
      <h4>4-студентті алып тастаймыз, екінші сұрақ жоғалады</h4>
      <p>8-студенттің белгілемесін қайтарып, деректерден 4-студентті (8 сағат, 1 босатқан сабақ, тапсырды) алып тастайық. Онсыз екі топтың да таза болуына «сағат ≤ 13» деген бір шек жеткілікті.</p>
<p>Ағаш бір сұраққа дейін қысқарады, босатқан сабақ жауапқа мүлде әсер етпейтін болады. Сол жақ төменгі бұрыштағы «тапсырады» аймағы жоғалды.</p>
    </div>
    <div class="step-panel" data-on="forest" data-focus="forest">
      <div class="step-kicker">6-қадам · шешімі: көп ағаш</div>
      <h4>Әртүрлі жиындарда оқытылған ағаштар дауыс береді</h4>
      <p>Мұнда жоғарыда деректердің сәл өзгеше үш нұсқасында алынған үш ағаш тұр. Б студенті үшін олардың екеуі «тапсырады», біреуі «тапсырмайды» деп жауап береді. Көпшіліктің жауабын алсақ, бір белгілемедегі қате қорытындыға енді әсер етпейді.</p>
<p>Кездейсоқ орман осыған негізделген: жүздеген ағаш объектілердің кездейсоқ ішкі жиындарында оқытылады, әр түйінде шекті белгілердің кездейсоқ бөлігінен ғана таңдауға рұқсат беріледі, ал жауаптар орташаланады. Әр ағаш бұрынғыдай тұрақсыз, бірақ бір белгілеме өзгергенде көп ағаштың орташасы әлдеқайда аз өзгереді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Тереңдікті шектеу бұл мәселені шешпейді: белгілемесі өзгерген деректердегі тереңдігі 2 ағаш үшінші қадамдағы жаңа ағаштың дәл өзі. Тұрақсыздық көп ағашты орташалаумен азайтылады. Бэггинг пен кездейсоқ орманда ағаштар әртүрлі кездейсоқ таңдамаларда бір-бірінен тәуелсіз оқытылып, дауыс береді. Градиенттік бустингте таяз ағаштар бірінен соң бірі құрылады, әрқайсысы алдыңғылар қосындысының қателерін түзетеді. Бұлар жеке мақалалардың тақырыбы.
</p>

## 9-бөлім. Код: нөлден жазылған ағаш және sklearn-мен тексеру

### Таза Python-дағы ағаш

<p>
  Ең қысқа нұсқадан бастайық: жоғарыда талданғанның бәрі төрт функцияға сияды. <code>entropy</code> топтың энтропиясын есептейді, <code>best_split</code> екі белгінің де аралық орталарындағы шектерді тексереді, <code>build</code> ағашты рекурсивті құрып, оны кірістірілген сөздіктерде сақтайды, <code>predict</code> объектіні түбірден жапыраққа түсіреді.
</p>

```python
from math import log2

# дайындық сағаты, босатқан сабақ, тапсырды (1) немесе жоқ (0)
data = [(2, 3, 0), (4, 7, 0), (6, 4, 0), (8, 1, 1), (10, 8, 0),
        (12, 5, 0), (14, 2, 1), (16, 6, 1), (18, 3, 1), (20, 4, 1)]
names = ["сағат", "босатқан"]


def entropy(rows):
    p = sum(r[2] for r in rows) / len(rows)          # тапсырғандар үлесі
    return -sum(q * log2(q) for q in (p, 1 - p) if q > 0)


def best_split(rows):
    """Екі белгінің барлық шегін тексеріп, ең жақсысын қайтарамыз."""
    best = None
    for f in (0, 1):
        values = sorted({r[f] for r in rows})
        for a, b in zip(values, values[1:]):
            t = (a + b) / 2                            # көрші мәндердің ортасындағы шек
            left = [r for r in rows if r[f] <= t]
            right = [r for r in rows if r[f] > t]
            child = (len(left) * entropy(left) + len(right) * entropy(right)) / len(rows)
            gain = entropy(rows) - child
            if best is None or gain > best[0]:
                best = (gain, f, t, left, right)
    return best


def build(rows, depth=0, max_depth=None):
    passed = sum(r[2] for r in rows)
    split = best_split(rows)
    if entropy(rows) == 0 or depth == max_depth or split is None:
        return {"leaf": int(passed * 2 > len(rows)), "passed": passed, "n": len(rows)}
    gain, f, t, left, right = split
    return {"feature": f, "threshold": t, "gain": gain,
            "left": build(left, depth + 1, max_depth),
            "right": build(right, depth + 1, max_depth)}


def predict(node, x):
    while "leaf" not in node:
        node = node["left"] if x[node["feature"]] <= node["threshold"] else node["right"]
    return node["leaf"]


def show(node, indent=""):
    if "leaf" in node:
        answer = "тапсырды" if node["leaf"] else "тапсырмады"
        print(f"{indent}жапырақ: {answer} ({node['passed']} / {node['n']})")
        return
    print(f"{indent}{names[node['feature']]} <= {node['threshold']:g}  (өсім {node['gain']:.3f})")
    show(node["left"], indent + "  ")
    show(node["right"], indent + "  ")


tree = build(data)
show(tree)
print("А студенті (11 сағ, 1 босатқан):", predict(tree, (11, 1)))
print("Б студенті (15 сағ, 7 босатқан):", predict(tree, (15, 7)))
```

<p>Шығыс 1-бөлімдегі ағашпен және 4 және 5-бөлімдердегі сандармен сәйкес келеді:</p>

```text
сағат <= 13  (өсім 0.610)
  босатқан <= 2  (өсім 0.650)
    жапырақ: тапсырды (1 / 1)
    жапырақ: тапсырмады (0 / 5)
  жапырақ: тапсырды (4 / 4)
А студенті (11 сағ, 1 босатқан): 1
Б студенті (15 сағ, 7 босатқан): 1
```

### Сол ағаш класс түрінде

<p>
  Алгоритм сол күйі, тек оның жазылуы өзгереді. Түйін <code>Node</code> объектісіне айналады: онда сұрақ (белгінің нөмірі мен шек), оқыту объектілерінің санағыштары және екі бұтақ сақталады; жапырақтың ішкі түйіннен айырмасы: онда сұрақ жоқ. Модель интерфейсі <code>sklearn</code>-дегідей класқа айналады: гиперпараметрлер конструкторда беріледі, оқыту <code>fit</code>-те, болжам <code>predict</code> және <code>predict_proba</code>-да.
</p>

<p>
  Функциялармен салыстырғанда үш нәрсе қосылды. Біртексіздік өлшемін <code>criterion</code> параметрімен таңдауға болады, өйткені <code>_best_split</code> оны <code>self.impurity</code> арқылы шақырады және қайсысы таңдалғанына тәуелді емес. <code>min_samples_leaf</code> параметрі шектерді тексеру кезінде бірден ескеріледі: топтардың бірінде тым аз объект қалдыратын шек өткізіп жіберіледі. <code>score</code> әдісі дұрыс жауаптардың үлесін есептейді.
</p>

```python
from dataclasses import dataclass
from math import log2


def entropy(labels):
    p = sum(labels) / len(labels)
    return -sum(q * log2(q) for q in (p, 1 - p) if q > 0)


def gini(labels):
    p = sum(labels) / len(labels)
    return 1 - p ** 2 - (1 - p) ** 2


@dataclass
class Node:
    n: int                            # түйінге қанша оқыту объектісі жетті
    passed: int                       # олардың қаншасы 1-кластан
    feature: int | None = None        # түйіннің сұрағы: белгінің нөмірі
    threshold: float | None = None    # және шек
    gain: float = 0.0                 # сұрақ жеңген өсім
    left: "Node | None" = None        # «иә» бұтағы:  x[feature] <= threshold
    right: "Node | None" = None       # «жоқ» бұтағы: x[feature] >  threshold

    @property
    def is_leaf(self):
        return self.feature is None

    @property
    def proba(self):                  # 1-кластың үлесі: жапырақ беретін ықтималдық
        return self.passed / self.n


class DecisionTreeScratch:
    def __init__(self, criterion="entropy", max_depth=None, min_samples_leaf=1):
        self.impurity = {"entropy": entropy, "gini": gini}[criterion]
        self.max_depth = max_depth
        self.min_samples_leaf = min_samples_leaf
        self.root = None

    # ---------- оқыту
    def fit(self, X, y):
        self.root = self._grow(list(X), list(y), depth=0)
        return self

    def _grow(self, X, y, depth):
        node = Node(n=len(y), passed=sum(y))
        if self.impurity(y) == 0 or depth == self.max_depth:
            return node                                   # таза түйін немесе тереңдік шегі
        split = self._best_split(X, y)
        if split is None:
            return node                                   # жарамды шек жоқ
        node.feature, node.threshold, node.gain = split
        yes = [x[node.feature] <= node.threshold for x in X]
        node.left = self._grow([x for x, s in zip(X, yes) if s], [t for t, s in zip(y, yes) if s], depth + 1)
        node.right = self._grow([x for x, s in zip(X, yes) if not s], [t for t, s in zip(y, yes) if not s], depth + 1)
        return node

    def _best_split(self, X, y):
        parent, best = self.impurity(y), None
        for f in range(len(X[0])):
            values = sorted({x[f] for x in X})
            for a, b in zip(values, values[1:]):
                t = (a + b) / 2
                left = [yi for x, yi in zip(X, y) if x[f] <= t]
                right = [yi for x, yi in zip(X, y) if x[f] > t]
                if min(len(left), len(right)) < self.min_samples_leaf:
                    continue                              # мұндай жапыраққа гиперпараметр тыйым салады
                child = (len(left) * self.impurity(left) + len(right) * self.impurity(right)) / len(y)
                if best is None or parent - child > best[2]:
                    best = (f, t, parent - child)
        return best

    # ---------- болжам
    def _leaf(self, x):
        node = self.root
        while not node.is_leaf:
            node = node.left if x[node.feature] <= node.threshold else node.right
        return node

    def predict_proba(self, X):
        return [self._leaf(x).proba for x in X]

    def predict(self, X):
        return [int(p > 0.5) for p in self.predict_proba(X)]

    def score(self, X, y):
        return sum(p == t for p, t in zip(self.predict(X), y)) / len(y)

    # ---------- басып шығару
    def show(self, names, node=None, indent=""):
        node = node or self.root
        if node.is_leaf:
            answer = "тапсырды" if node.proba > 0.5 else "тапсырмады"
            print(f"{indent}жапырақ: {answer} ({node.passed} / {node.n})")
            return
        print(f"{indent}{names[node.feature]} <= {node.threshold:g}  (өсім {node.gain:.3f})")
        self.show(names, node.left, indent + "  ")
        self.show(names, node.right, indent + "  ")


if __name__ == "__main__":
    # дайындық сағаты, босатқан сабақ, тапсырды
    data = [(2, 3, 0), (4, 7, 0), (6, 4, 0), (8, 1, 1), (10, 8, 0),
            (12, 5, 0), (14, 2, 1), (16, 6, 1), (18, 3, 1), (20, 4, 1)]
    names = ["сағат", "босатқан"]
    X = [(h, a) for h, a, _ in data]
    y = [s for _, _, s in data]

    tree = DecisionTreeScratch(criterion="entropy").fit(X, y)
    tree.show(names)
    print(tree.predict([(11, 1), (15, 7)]), tree.predict_proba([(11, 1)]))

    DecisionTreeScratch(criterion="gini").fit(X, y).show(names)

    # шамадан тыс үйрену: 11-студент және 7-бөлімдегі алты жаңа студент
    X11, y11 = X + [(5, 8)], y + [1]
    X_new = [(3, 9), (7, 9), (10, 1), (17, 4), (11, 4), (18, 7)]
    y_new = [0, 0, 1, 1, 0, 1]
    for params in ({}, {"max_depth": 2}, {"min_samples_leaf": 2}):
        model = DecisionTreeScratch(**params).fit(X11, y11)
        print(f"{str(params):24} оқыту {model.score(X11, y11):.2f}  жаңа {model.score(X_new, y_new):.2f}")
```

```text
сағат <= 13  (өсім 0.610)
  босатқан <= 2  (өсім 0.650)
    жапырақ: тапсырды (1 / 1)
    жапырақ: тапсырмады (0 / 5)
  жапырақ: тапсырды (4 / 4)
[1, 1] [1.0]
сағат <= 13  (өсім 0.333)
  босатқан <= 2  (өсім 0.278)
    жапырақ: тапсырды (1 / 1)
    жапырақ: тапсырмады (0 / 5)
  жапырақ: тапсырды (4 / 4)
{}                       оқыту 1.00  жаңа 0.67
{'max_depth': 2}         оқыту 0.91  жаңа 1.00
{'min_samples_leaf': 2}  оқыту 0.91  жаңа 0.67
```

<p>
  Алғашқы екі ағаш 1 және 6-бөлімдерді қайталайды: энтропиямен де, Gini-мен де сұрақтар бірдей, тек өсімдері басқа, түбірде 0,610 және 1/3. Соңғы үш жол 7-бөлімді қайталайды: шектеусіз оқытуда 11-ден 11 және жаңаларда 6-дан 4, <code>max_depth=2</code> мәнімен 11-ден 10 және 6-дан 6.
</p>

<p>
  <code>min_samples_leaf=2</code> мәнімен жаңа студенттердегі нәтиже жақсармады. Бұл параметр жалғыз 11-студенттен тұратын жапыраққа тыйым салады, бірақ ағаш босатқан сабақ туралы сұрауына себеп болған жалғыз 4-студенттен тұратын жапыраққа да тыйым салады. Сондықтан босатқан сабақ туралы сұрақ жоғалып, ағаш сол жақ бұтақты тек сағат бойынша бөледі: «сағат ≤ 4,5», одан кейін «сағат ≤ 9». Осы екі шектің арасындағы жапыраққа 3, 4 және 11-студенттер түседі, ол көпшілік бойынша, 3 студенттің 2-еуі тапсырғандықтан, «тапсырды» деп жауап береді. Жаңа студенттер (7 сағ, 9 босатқан) және (10 сағ, 1 босатқан) қате жауап алады, тағы да 6-дан 4. Деректерге қандай шектеу сай келетіні алдын ала белгісіз: ол бөлек қалдырылған жиындағы сапа бойынша таңдалады.
</p>

### sklearn-де дәл сол

<p>
  <code>criterion="entropy"</code> берілген <code>DecisionTreeClassifier</code> дәл сол ағашты құрады. <code>export_text</code> функциясы оны түйіндер бойынша басып шығарады, ал <code>show_weights=True</code> жапырақтағы әр класс объектілерінің санын қосады: бірінші сан 0-класқа («тапсырмады»), екіншісі 1-класқа қатысты.
</p>

```python
import numpy as np
from sklearn.tree import DecisionTreeClassifier, export_text
from tree_scratch import data, names

X = np.array([r[:2] for r in data])
y = np.array([r[2] for r in data])

clf = DecisionTreeClassifier(criterion="entropy", random_state=0)
clf.fit(X, y)
print(export_text(clf, feature_names=names, show_weights=True))
print(clf.predict([[11, 1], [15, 7]]))
print(clf.predict_proba([[11, 1]]))
```

```text
|--- сағат <= 13.00
|   |--- босатқан <= 2.00
|   |   |--- weights: [0.00, 1.00] class: 1
|   |--- босатқан >  2.00
|   |   |--- weights: [5.00, 0.00] class: 0
|--- сағат >  13.00
|   |--- weights: [0.00, 4.00] class: 1

[1 1]
[[0. 1.]]
```

<p>
  А студенті үшін <code>predict_proba</code> <span class="math-inline" data-tex="[0;\ 1]"></span> қайтарады: бұл оның жапырағындағы кластардың үлестері, онда бір студент бар, ол тапсырған. 2-бөлімде айтылған бір объектіге сүйенген сенімділік дәл осы. 11-студент қосылған деректерде кітапхана класымыздың нәтижелерін де қайталайды: шектеусіз тереңдік 4 және 5 жапырақ, <code>max_depth=2</code> мәнімен оқытуда 11-ден 10 және жаңаларда 6-дан 6, ал <code>min_samples_leaf=2</code> мәнімен тек сағат туралы сұрақтардан тұратын сол ағаш.
</p>

## 10-бөлім. Қорытынды

<p>
  Ағашты дәл сол белгілерде оқытылған логистикалық регрессиямен салыстырайық.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th></th><th>Логистикалық регрессия</th><th>Шешім ағашы</th></tr>
  <tr><td>Кластар шекарасы</td><td>бір түзу</td><td>осьтерге параллель кесінділерден тұратын баспалдақ</td></tr>
  <tr><td>Не үйренеді</td><td>салмақтар мен ығысу</td><td>әр түйіндегі белгі мен шек, жапырақтардағы класс үлестері</td></tr>
  <tr><td>Қалай оқытылады</td><td>log loss бойынша градиенттік түсу</td><td>шектерді ақпарат өсімі бойынша ашкөз іріктеу</td></tr>
  <tr><td>Белгілердің масштабы</td><td>оқытуға әсер етеді</td><td>әсер етпейді</td></tr>
  <tr><td>Ықтималдық</td><td>сызықтық комбинацияның сигмоидасы</td><td>жапырақтағы класс үлесі</td></tr>
  <tr><td>Әлсіз жері</td><td>шекара тек түзу бола алады</td><td>шамадан тыс үйрену және тұрақсыздық</td></tr>
</table></div>

### Жатқа қалпына келтіре алу керек

<ul>
  <li>Ағаштың болжамы: түбірден жапыраққа дейін түсу, әр түйінде «белгі ≤ шек» деген бір салыстыру.</li>
  <li>Жапырақтың жауабы ондағы оқыту объектілерінің көпшілігі бойынша алынады, ықтималдық кластың үлесіне тең.</li>
  <li>Энтропия <span class="math-inline" data-tex="H = -\sum_k p_k\log_2 p_k"></span>: таза түйін үшін нөл, тең бөлінген екі класс үшін бір.</li>
  <li>Ақпарат өсімі <span class="math-inline" data-tex="IG = H - \frac{n_L}{n}H_L - \frac{n_R}{n}H_R"></span>; ағашымыздың түбірінде ол 0,610-ға тең.</li>
  <li>Үміткер шектер: белгінің көрші әртүрлі мәндерінің ортасы.</li>
  <li>Ағаш ашкөз әрі рекурсивті құрылады, өсу түйін тазарғанда немесе гиперпараметрлер бойынша тоқтайды.</li>
  <li>Gini <span class="math-inline" data-tex="G = 1 - \sum_k p_k^2"></span> шектерді энтропиямен дерлік бірдей реттейді.</li>
  <li>Шектеусіз ағаш жапырақтарды жеке нүктелерге икемдейді; <code>max_depth</code> пен <code>min_samples_leaf</code> мұның алдын алады.</li>
  <li>Бір өзгерген белгілеме түбірдегі сұрақты, онымен бірге бүкіл ағашты өзгерте алады; сондықтан іс жүзінде ағаштар ансамбльге біріктіріледі.</li>
</ul>

<p>
  Мақалаға регрессия ағаштары (жапырақта мақсатты айнымалының орташа мәні сақталады, ал энтропияның орнына дисперсия алынады), категориялық белгілер және деректердегі бос мәндер кірмеді.
</p>

<p class="tiny">
  MLU-Explain-нің <a href="https://mlu-explain.github.io/decision-tree/">Decision Trees</a> интерактивті мақаласының желісімен жазылды (Jared Wilber, Lucía Santamaría). Дереккөздер: C. Shannon, «A Mathematical Theory of Communication», 1948; L. Breiman, J. Friedman, R. Olshen, C. Stone, «Classification and Regression Trees», 1984; J. R. Quinlan, «Induction of Decision Trees», 1986.
</p>
