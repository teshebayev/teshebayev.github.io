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

.prose .stage-figure svg text[text-anchor="start"] { text-anchor: start !important; } .prose .stage-figure svg text[text-anchor="end"] { text-anchor: end !important; }
</style>

<p class="lead">Он екі сөйлемнен тұратын шағын корпус мақаланың барлық формуласынан өтеді: эмбеддингтер кестесі мен one-hot-тан бастап бірге кездесу матрицасына, PPMI-ге және қысқартылған жіктеуге дейін. Соңында он бір сөздің есептелген векторлары шығады, оларда cat сөзі mat-тың емес, dog-тың қасында тұрады.</p>

<p>Компьютер <code>cat</code> пен <code>dog</code> ұқсас, ал <code>cat</code> пен <code>table</code> ұқсас емес екенін білмейді. Модель үшін бұлар жай ғана әртүрлі токендер. Біздің міндетіміз: әр токенді қысқа сандық векторға айналдыру, сонда мағынасы мен контексі ұқсас сөздердің векторлары бір-біріне жақын болуы керек.</p>

<p>Біз градиентпен ештеңе оқытпайтын әдістерді қарастырамыз: векторлар корпус статистикасынан <strong>есептеледі</strong>. Алдымен қай сөз қай сөзбен қатар тұрғанын санаймыз, содан кейін сөздердің байланысын жай жиіліктен бөліп аламыз, соңында нәтижені жіктеу арқылы қысамыз. Әр қадамда матрицалардың пішіні жазылып, сандар қойылады.</p>

<div class="callout-blue"><strong>Мақаланың шегі:</strong> оқытылатын векторлар (word2vec, CBOW, skip-gram, negative sampling, GloVe) <a href="article.html?slug=word2vec-from-zero">келесі мақалада</a> талданған. Мұнда соларға дейін болған және солар сүйенетін нәрсенің бәрі бар: lookup, one-hot, дистрибутивтік гипотеза, бірге кездесу, PPMI, SVD, LSA және аналогиялар геометриясы. Код пен барлық сандар <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">Colab ноутбугінде</a>.</div>

### Ортақ корпус

<p>Мақаладағы барлық сан осы он екі сөйлем бойынша есептелген. Корпус әдейі шағын алынған: 11 × 11 матрица экранға толық сыяды, әр санды қолмен тексеруге болады.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>№</th><th>Сөйлем</th><th>№</th><th>Сөйлем</th></tr></thead><tbody>
<tr><td>1</td><td><code>the cat ate the fish</code></td><td>7</td><td><code>a cat sat on a sofa</code></td></tr>
<tr><td>2</td><td><code>the dog ate the fish</code></td><td>8</td><td><code>a dog sat on a sofa</code></td></tr>
<tr><td>3</td><td><code>a cat ate a bone</code></td><td>9</td><td><code>the cat ate the bone</code></td></tr>
<tr><td>4</td><td><code>a dog ate a bone</code></td><td>10</td><td><code>the dog sat on the sofa</code></td></tr>
<tr><td>5</td><td><code>the cat sat on the mat</code></td><td>11</td><td><code>a cat sat on a mat</code></td></tr>
<tr><td>6</td><td><code>the dog sat on the mat</code></td><td>12</td><td><code>a dog ate a fish</code></td></tr>
</tbody></table></div>

<p>Барлығы 66 токен және <strong>11 түрлі сөз</strong> бар: <code>a, ate, bone, cat, dog, fish, mat, on, sat, sofa, the</code>. Жиіліктері: <code>a</code> мен <code>the</code> 12 реттен, <code>ate, cat, dog, on, sat</code> 6 реттен, <code>bone, fish, mat, sofa</code> 3 реттен кездеседі.</p>

<div aria-label="Түстердің мәні" class="semantic-key">
<span><i style="background:#3576C0"></i> кіріс, токендер мен параметрлер</span> <span><i style="background:#73B222"></i> тура өту және пайдалы сигнал</span> <span><i style="background:#C30B0A"></i> қате және теріс сигнал</span> <span><i style="background:#C29E08"></i> ағымдағы операция және контекст</span>
</div>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> қадамдық сызбаларда «Келесі» батырмасын басып, қадамның сызба астындағы сипаттамасын оқыңыз. ← → пернелері сызба фокуста тұрғанда жұмыс істейді.
</div>

---

## 1-бөлім. Мәтіннен векторға: сөздік, индекс және embedding lookup

<p>Мақаладағы барлық әдіске ортақ түрлендіруден бастайық. Бізде <code>the cat sat on the mat</code> деген сөйлем бар делік. Токенизациядан кейін токендер тізбегі шығады. Әр токеннің сөздікте өз нөмірі бар: мысалы, <code>cat → 1</code>, <code>sat → 2</code>.</p>

<p>Одан әрі бұл нөмір <strong>embedding matrix</strong> деп аталатын кестедегі жолдың адресі ретінде қолданылады. Сөздікте <code>V</code> сөз болып, вектордың өлшемі <code>D</code>-ға тең болса, кестенің пішіні <code>V × D</code> болады. Сөздің индексіне сәйкес жол оның ағымдағы векторы болады.</p>

<div class="callout-blue"><strong>Маңызды:</strong> lookup ештеңе есептемейді: токен индексі бойынша матрицаның бір жолын таңдаймыз. Кейін оқытылатыны дәл осы жолдағы мәндер.</div>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Нысан</th><th>Не сақтайды</th><th>Пішіні</th></tr></thead><tbody><tr><td>сөздік</td><td>token → index сәйкестігі</td><td><code>V</code> жазба</td></tr><tr><td>E матрицасы</td><td>барлық сөздің векторлары</td><td><code>V × D</code></td></tr><tr><td>E[index(cat)]</td><td>cat сөзінің векторы</td><td><code>1 × D</code></td></tr></tbody></table></div>

<p>Өлшемдерді өз корпусымызда бекітейік. Сөздікте <code>|V| = 11</code> сөз бар, вектордың өлшемін <code>D = 3</code> деп аламыз: сонда бүкіл кесте экранға сыяды. Индекстерді әліпби ретімен береміз: <code>a → 0</code>, <code>ate → 1</code>, <code>bone → 2</code>, <code>cat → 3</code>, … , <code>the → 10</code>.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Нысан</th><th>Не сақтайды</th><th>Пішіні</th><th>Неше сан</th></tr></thead><tbody>
<tr><td>сөздік</td><td>token → index сәйкестігі</td><td><code>11</code> жазба</td><td>—</td></tr>
<tr><td><code>E</code> кестесі</td><td>барлық сөздің векторлары</td><td><code>11 × 3</code></td><td>33</td></tr>
<tr><td><code>E[3]</code></td><td><code>cat</code> сөзінің векторы</td><td><code>1 × 3</code></td><td>3</td></tr>
<tr><td>6 токеннен тұратын сөйлем</td><td>ондағы барлық сөздің векторлары</td><td><code>6 × 3</code></td><td>18</td></tr>
<tr><td>сол кесте, <code>|V| = 50 000</code>, <code>D = 300</code> болғанда</td><td>нақты сөздіктің векторлары</td><td><code>50 000 × 300</code></td><td>15 000 000</td></tr>
</tbody></table></div>

<p>Эмбеддингтер туралы <code>V × D</code> пішінін есте сақтау жеткілікті: жолдар саны сөздер санына тең, ал вектордың ұзындығы кестенің еніне тең және сөздік өлшеміне тәуелді емес.</p>

<div class="stage" id="stageC00" tabindex="0">
  <div class="stage-figure">
<svg id="wordReprViz" data-part="" viewBox="0 156 960 423" role="img" aria-label="Қадамдық визуализация: мәтін сөз векторларына қалай айналады"><style>
#wordReprViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#wordReprViz .title { font-size:24px; font-weight:800; fill:#111111; }
#wordReprViz .subtitle { font-size:15px; fill:#5E5850; }
#wordReprViz .tok { fill:#ffffff; stroke:#3576C0; stroke-width:1.4; }
#wordReprViz .tok-sel { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
#wordReprViz .tok-bad { fill:#FFF2F2; stroke:#C30B0A; stroke-width:2; }
#wordReprViz .tok-label { font-family:'Courier New', Courier, monospace; font-size:16px; fill:#111111;
text-anchor:middle; dominant-baseline:central; }
#wordReprViz .idx { font-size:18px; fill:#9a958d; text-anchor:middle; dominant-baseline:central; }
#wordReprViz .idx-sel { font-size:18px; fill:#4d7a14; font-weight:700; text-anchor:middle; dominant-baseline:central; }
#wordReprViz .vec { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#wordReprViz .algo { fill:#F4F4F2; stroke:#5E5850; stroke-width:1.4; }
#wordReprViz .matrix { fill:#ffffff; stroke:#73B222; stroke-width:1.6; }
#wordReprViz .matrix-line { stroke:#9fd06a; stroke-width:1; }
#wordReprViz .matrix-hi { fill:#CDE9A6; }
#wordReprViz .dimarrow { stroke:#5E5850; stroke-width:1.3; }
#wordReprViz .redarrow { stroke:#C30B0A; stroke-width:2; fill:none; }
#wordReprViz .lbl-muted  { fill:#8a857d; font-size:15px; }
#wordReprViz .lbl-active { fill:#111111; font-size:16px; font-weight:700; }
#wordReprViz .lbl-green  { fill:#5E8F1A; font-size:15px; }
#wordReprViz .lbl-green-active { fill:#4d7a14; font-size:16px; font-weight:700; }
#wordReprViz .note { fill:#5E5850; font-size:15px; }
#wordReprViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#wordReprViz .caption-red { fill:#C30B0A; font-size:15px; }
#wordReprViz .dimtext { fill:#5E5850; font-size:14px; }
#wordReprViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#wordReprViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#wordReprViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#wordReprViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="lvGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="lvGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
<marker id="lvRed" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#C30B0A"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text><text x="500" y="492" class="lbl-active">Мәтін: бастапқы деректер</text>
<text x="500" y="232" class="note">Нейрожелі таңбалармен емес,</text>
<text x="500" y="254" class="note">сандармен жұмыс істейді. Сондықтан</text>
<text x="500" y="276" class="note">әр сөзді сандық векторға айналдыру керек.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect>
<text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect>
<text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect>
<text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect>
<text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect>
<text x="344" y="405" class="tok-label">.</text><text x="500" y="492" class="lbl-muted">Мәтін: бастапқы деректер</text>
<text x="500" y="406" class="lbl-active">Токендер тізбегі</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect>
<text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect>
<text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect>
<text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect>
<text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect>
<text x="344" y="405" class="tok-label">.</text>
<line x1="163" y1="386" x2="163" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="211" y1="386" x2="211" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="257" y1="386" x2="257" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="301" y1="386" x2="301" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="344" y1="386" x2="344" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<rect x="152" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="200" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="246" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="290" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect><text x="500" y="492" class="lbl-muted">Мәтін: бастапқы деректер</text>
<text x="500" y="406" class="lbl-muted">Токендер тізбегі</text>
<text x="500" y="316" class="lbl-green-active">Сөздің көрінісі: вектор</text>
<text x="500" y="338" class="lbl-green">(модель алатын нәрсе)</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect>
<text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect>
<text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect>
<text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect>
<text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect>
<text x="344" y="405" class="tok-label">.</text>
<line x1="163" y1="386" x2="163" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="211" y1="386" x2="211" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="257" y1="386" x2="257" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="301" y1="386" x2="301" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="344" y1="386" x2="344" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<rect x="152" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="200" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="246" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="290" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect>
<line x1="163" y1="288" x2="163" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="211" y1="288" x2="211" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="257" y1="288" x2="257" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="301" y1="288" x2="301" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="344" y1="288" x2="344" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<rect x="146" y="196" width="216" height="54" rx="12" class="algo"></rect>
<text x="254" y="216" class="tok-label" font-size="15">Сіздің моделіңіз</text>
<text x="254" y="236" class="tok-label" font-size="14" fill="#5E5850">(мысалы, нейрожелі)</text><text x="500" y="492" class="lbl-muted">Мәтін: бастапқы деректер</text>
<text x="500" y="406" class="lbl-muted">Токендер тізбегі</text>
<text x="500" y="324" class="lbl-green">Сөздің көрінісі: вектор</text>
<text x="500" y="223" class="lbl-active">Есепті шешетін алгоритм</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Токеннің сөздіктегі</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">индексі</text><text x="103" y="362" class="idx-sel">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok-sel"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok"></rect><text x="302" y="437" class="tok-label">.</text><rect x="560" y="392" width="320" height="78" rx="12" fill="#FAFAFA" stroke="#E2DFDA" stroke-width="1.2"></rect>
<text x="582" y="422" class="note">Әр токенге бір бүтін сан</text>
<text x="582" y="446" class="note">сәйкес келеді: оның бекітілген</text>
<text x="582" y="468" class="note">сөздіктегі орны.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Токеннің сөздіктегі</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">индексі</text><text x="103" y="362" class="idx-sel">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok-sel"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok"></rect><text x="302" y="437" class="tok-label">.</text><rect x="600" y="300" width="180" height="180" rx="4" class="matrix"></rect><line x1="600" y1="318" x2="780" y2="318" class="matrix-line"></line><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><line x1="600" y1="372" x2="780" y2="372" class="matrix-line"></line><line x1="600" y1="390" x2="780" y2="390" class="matrix-line"></line><line x1="600" y1="408" x2="780" y2="408" class="matrix-line"></line><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><line x1="600" y1="462" x2="780" y2="462" class="matrix-line"></line><rect x="601" y="336" width="178" height="18" class="matrix-hi"></rect><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><text x="590" y="345" class="idx-sel" text-anchor="end">39</text><line x1="602" y1="288" x2="778" y2="288" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="690" y="280" class="dimtext" text-anchor="middle">Эмбеддинг өлшемі</text><line x1="802" y1="302" x2="802" y2="478" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="814" y="385" class="dimtext">Сөздік</text><text x="814" y="403" class="dimtext">өлшемі</text><text x="430" y="540" class="note" text-anchor="middle">Әр сөзге бір жол: әр жол сол сөздің векторын сақтайды.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Токеннің сөздіктегі</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">индексі</text><text x="103" y="362" class="idx">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx-sel">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok-sel"></rect><text x="302" y="437" class="tok-label">.</text><rect x="600" y="300" width="180" height="180" rx="4" class="matrix"></rect><line x1="600" y1="318" x2="780" y2="318" class="matrix-line"></line><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><line x1="600" y1="372" x2="780" y2="372" class="matrix-line"></line><line x1="600" y1="390" x2="780" y2="390" class="matrix-line"></line><line x1="600" y1="408" x2="780" y2="408" class="matrix-line"></line><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><line x1="600" y1="462" x2="780" y2="462" class="matrix-line"></line><rect x="601" y="426" width="178" height="18" class="matrix-hi"></rect><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><text x="590" y="435" class="idx-sel" text-anchor="end">5</text><line x1="602" y1="288" x2="778" y2="288" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="690" y="280" class="dimtext" text-anchor="middle">Эмбеддинг өлшемі</text><line x1="802" y1="302" x2="802" y2="478" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="814" y="385" class="dimtext">Сөздік</text><text x="814" y="403" class="dimtext">өлшемі</text><path d="M 302,374 C 360,478 510,478 596,438" class="redarrow" marker-end="url(#lvRed)"></path>
<text x="430" y="560" class="caption-red" text-anchor="middle">Индекс жолды таңдайды, сол жол токен векторы болады</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><rect x="110" y="420" width="34" height="34" rx="5" class="tok"></rect>
<text x="127" y="437" class="tok-label">I</text>
<rect x="152" y="420" width="52" height="34" rx="5" class="tok"></rect>
<text x="178" y="437" class="tok-label">saw</text>
<rect x="214" y="420" width="30" height="34" rx="5" class="tok"></rect>
<text x="229" y="437" class="tok-label">a</text>
<rect x="254" y="420" width="58" height="34" rx="5" class="tok-bad"></rect>
<text x="283" y="437" class="tok-label">&amp;%!</text>
<rect x="322" y="420" width="28" height="34" rx="5" class="tok"></rect>
<text x="336" y="437" class="tok-label">.</text><line x1="127" y1="418" x2="127" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="178" y1="418" x2="178" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="229" y1="418" x2="229" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="283" y1="418" x2="283" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="336" y1="418" x2="336" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="110" y="300" width="34" height="34" rx="5" class="tok"></rect>
<text x="127" y="317" class="tok-label">I</text>
<rect x="152" y="300" width="52" height="34" rx="5" class="tok"></rect>
<text x="178" y="317" class="tok-label">saw</text>
<rect x="214" y="300" width="30" height="34" rx="5" class="tok"></rect>
<text x="229" y="317" class="tok-label">a</text>
<rect x="252" y="300" width="62" height="34" rx="5" class="tok-sel"></rect>
<text x="283" y="317" class="tok-label">UNK</text>
<rect x="322" y="300" width="28" height="34" rx="5" class="tok"></rect>
<text x="336" y="317" class="tok-label">.</text><path d="M 460,440 L 318,438" class="redarrow" marker-end="url(#lvRed)"></path>
<text x="470" y="443" class="caption-red">токен сөздікте жоқ</text><text x="560" y="306" class="note">Сөздік алдын ала бекітіледі,</text>
<text x="560" y="346" class="note">сондықтан кей токендер белгісіз болады.</text>
<text x="560" y="382" class="note">Ондай токендерді арнайы UNK</text>
<text x="560" y="404" class="note-em">токеніне <tspan class="note" fill="#5E5850">ауыстырамыз.</tspan></text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Мәтін кіріске беріледі</h4>
      <p>Модель әріптермен емес, сандармен жұмыс істейді</p><p class="stage-context">Сызба lookup қалай жұмыс істейтінін көрсетеді; астындағы сандар мақаланың ортақ корпусынан алынған.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Мәтінді токендерге бөлеміз</h4>
      <p>Мәтін токендер тізбегіне айналады</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Әр токен → вектор</h4>
      <p>Бұл вектор сөздің көрінісі болады</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Векторларды модельге береміз</h4>
      <p>Модельдің кірісіне дайын векторлар түседі</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>Токен → индекс</h4>
      <p>Әр токеннің сөздікте индексі бар</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>Эмбеддингтер кестесі</h4>
      <p>Эмбеддингтер матрицасы: сөздік өлшемі × вектор өлшемі</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Керек векторды аламыз</h4>
      <p>Индекс жолды таңдайды, сол жол токен векторы болады</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">8-қадам · сызба</div>
      <h4>Белгісіз токендер (UNK)</h4>
      <p>Сөздікте жоқ токендер арнайы UNK токеніне ауыстырылады</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Сызбадағы өлшемдер шартты; мақаланың сандарында барлық жерде <code>|V| = 11</code> және <code>D = 3</code>.</p>

<p>Енді нақты сандарды қояйық. Төмендегі векторлар ойдан алынбаған: бұл 5-бөлімнің соңында PPMI матрицасын жіктегенде шығатын <code>11 × 3</code> кестенің өзі. Әзірге кестеден жолдың қалай алынатынына ғана қараймыз.</p>

<p>Ортақ корпустың бір сөйлемін алып, оны қадамдап сандар матрицасына дейін жеткізейік.</p>

<div class="stage" id="stageC01" tabindex="0">
  <div class="stage-figure">
<svg id="lookupViz" data-part="" viewBox="0 100 960 471" role="img" aria-label="Қадамдық визуализация: сөйлем векторлар матрицасына айналады"><style>
#lookupViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#lookupViz .title { font-size:24px; font-weight:800; fill:#111111; }
#lookupViz .subtitle { font-size:15px; fill:#5E5850; }
#lookupViz .note { fill:#5E5850; font-size:15px; }
#lookupViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#lookupViz .caption-red { fill:#C30B0A; font-size:15px; }
#lookupViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#lookupViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#lookupViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#lookupViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#lookupViz .idx { font-family:'Courier New', Courier, monospace; font-size:13px; fill:#8a857d; text-anchor:middle; }
#lookupViz .tok { fill:#ffffff; stroke:#3576C0; stroke-width:1.4; }
#lookupViz .tok-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
#lookupViz .cell { fill:#F0F6FC; stroke:#3576C0; stroke-width:1.1; }
#lookupViz .cell-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#lookupViz .cell-off { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1; }
#lookupViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#lookupViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#lookupViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#lookupViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#lookupViz .arw { stroke:#73B222; stroke-width:1.6; fill:none; }
#lookupViz .arw-gray { stroke:#8a857d; stroke-width:1.2; fill:none; }
#lookupViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#lookupViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#lookupViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#lookupViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="lkGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8"><path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path></marker>
<marker id="lkGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8"><path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path></marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><rect x="90" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="166" class="mono" text-anchor="middle">the</text><rect x="220" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="166" class="mono" text-anchor="middle">cat</text><rect x="350" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="166" class="mono" text-anchor="middle">sat</text><rect x="480" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="166" class="mono" text-anchor="middle">on</text><rect x="610" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="166" class="mono" text-anchor="middle">the</text><rect x="740" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="166" class="mono" text-anchor="middle">mat</text><rect x="90" y="240" width="780" height="150" rx="12" class="box"></rect>
<text x="118" y="284" class="lbl-b">Алты токен, бес түрлі сөз</text>
<text x="118" y="322" class="note">the сөзі екі рет кездеседі және екеуінде де бірдей вектор алады.</text>
<text x="118" y="356" class="note">Модель бұл сөздер туралы әзірге ештеңе білмейді: ол үшін бұлар жай таңбалар тізбегі.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="90" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="166" class="mono" text-anchor="middle">the</text><rect x="220" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="166" class="mono" text-anchor="middle">cat</text><rect x="350" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="166" class="mono" text-anchor="middle">sat</text><rect x="480" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="166" class="mono" text-anchor="middle">on</text><rect x="610" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="166" class="mono" text-anchor="middle">the</text><rect x="740" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="166" class="mono" text-anchor="middle">mat</text><text x="45" y="240" class="hdr">СӨЗДІК: 11 ЖАЗБА, ИНДЕКСТЕР ӘЛІПБИ РЕТІМЕН</text><rect x="45" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="82" y="278" class="val">a</text><text x="82" y="298" class="idx">0</text><rect x="125" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="162" y="278" class="val">ate</text><text x="162" y="298" class="idx">1</text><rect x="205" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="242" y="278" class="val">bone</text><text x="242" y="298" class="idx">2</text><rect x="285" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="322" y="278" class="val">cat</text><text x="322" y="298" class="idx">3</text><rect x="365" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="402" y="278" class="val">dog</text><text x="402" y="298" class="idx">4</text><rect x="445" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="482" y="278" class="val">fish</text><text x="482" y="298" class="idx">5</text><rect x="525" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="562" y="278" class="val">mat</text><text x="562" y="298" class="idx">6</text><rect x="605" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="642" y="278" class="val">on</text><text x="642" y="298" class="idx">7</text><rect x="685" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="722" y="278" class="val">sat</text><text x="722" y="298" class="idx">8</text><rect x="765" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="802" y="278" class="val">sofa</text><text x="802" y="298" class="idx">9</text><rect x="845" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="882" y="278" class="val">the</text><text x="882" y="298" class="idx">10</text><text x="45" y="360" class="note">Сөздік тек «сөз → нөмір» сәйкестігін сақтайды. Онда мағына туралы сан жоқ.</text>
<text x="45" y="392" class="note">Сөйлемімізде кездескен бес сөз жасылмен белгіленген.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="90" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="156" class="mono" text-anchor="middle">the</text><line x1="150" y1="174" x2="150" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="120" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="150" y="218" class="val">10</text><rect x="220" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="156" class="mono" text-anchor="middle">cat</text><line x1="280" y1="174" x2="280" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="250" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="280" y="218" class="val">3</text><rect x="350" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="156" class="mono" text-anchor="middle">sat</text><line x1="410" y1="174" x2="410" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="380" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="410" y="218" class="val">8</text><rect x="480" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="156" class="mono" text-anchor="middle">on</text><line x1="540" y1="174" x2="540" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="510" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="540" y="218" class="val">7</text><rect x="610" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="156" class="mono" text-anchor="middle">the</text><line x1="670" y1="174" x2="670" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="640" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="670" y="218" class="val">10</text><rect x="740" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="156" class="mono" text-anchor="middle">mat</text><line x1="800" y1="174" x2="800" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="770" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="800" y="218" class="val">6</text><text x="45" y="240" class="hdr">СӨЗДІК: 11 ЖАЗБА, ИНДЕКСТЕР ӘЛІПБИ РЕТІМЕН</text><rect x="45" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="82" y="278" class="val">a</text><text x="82" y="298" class="idx">0</text><rect x="125" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="162" y="278" class="val">ate</text><text x="162" y="298" class="idx">1</text><rect x="205" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="242" y="278" class="val">bone</text><text x="242" y="298" class="idx">2</text><rect x="285" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="322" y="278" class="val">cat</text><text x="322" y="298" class="idx">3</text><rect x="365" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="402" y="278" class="val">dog</text><text x="402" y="298" class="idx">4</text><rect x="445" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="482" y="278" class="val">fish</text><text x="482" y="298" class="idx">5</text><rect x="525" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="562" y="278" class="val">mat</text><text x="562" y="298" class="idx">6</text><rect x="605" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="642" y="278" class="val">on</text><text x="642" y="298" class="idx">7</text><rect x="685" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="722" y="278" class="val">sat</text><text x="722" y="298" class="idx">8</text><rect x="765" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="802" y="278" class="val">sofa</text><text x="802" y="298" class="idx">9</text><rect x="845" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="882" y="278" class="val">the</text><text x="882" y="298" class="idx">10</text><text x="45" y="360" class="note">Екі бірдей сөз екі бірдей индекс берді, сондықтан векторлары да бірдей.</text>
<text x="45" y="392" class="note-em">Мәтін осы жерде аяқталады: әрі қарай тек нөмірлер қолданылады.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="520" y="128" class="hdr">E КЕСТЕСІ: 11 × 3</text>
<text x="640" y="152" class="idx">d₁</text>
<text x="720" y="152" class="idx">d₂</text>
<text x="800" y="152" class="idx">d₃</text>
<line x1="520" y1="160" x2="850" y2="160" class="rowline"></line><text x="520" y="186" class="val" text-anchor="start">a</text><text x="597" y="186" class="idx">0</text><text x="640" y="186" class="val" fill="#b9b5ae">−1,4052</text><text x="720" y="186" class="val" fill="#b9b5ae">−0,9765</text><text x="800" y="186" class="val" fill="#b9b5ae">0,1186</text><line x1="520" y1="194" x2="850" y2="194" class="rowline"></line><text x="520" y="214" class="val" text-anchor="start">ate</text><text x="597" y="214" class="idx">1</text><text x="640" y="214" class="val" fill="#b9b5ae">−1,8507</text><text x="720" y="214" class="val" fill="#b9b5ae">−0,3529</text><text x="800" y="214" class="val" fill="#b9b5ae">1,3248</text><line x1="520" y1="222" x2="850" y2="222" class="rowline"></line><text x="520" y="242" class="val" text-anchor="start">bone</text><text x="597" y="242" class="idx">2</text><text x="640" y="242" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="242" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="242" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="250" x2="850" y2="250" class="rowline"></line><rect x="514" y="251" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="270" class="val" text-anchor="start" font-weight="700">cat</text><text x="597" y="270" class="idx">3</text><text x="640" y="270" class="val">−0,8711</text><text x="720" y="270" class="val">0,5549</text><text x="800" y="270" class="val">−0,0594</text><line x1="520" y1="278" x2="850" y2="278" class="rowline"></line><text x="520" y="298" class="val" text-anchor="start">dog</text><text x="597" y="298" class="idx">4</text><text x="640" y="298" class="val" fill="#b9b5ae">−0,8711</text><text x="720" y="298" class="val" fill="#b9b5ae">0,5549</text><text x="800" y="298" class="val" fill="#b9b5ae">−0,0594</text><line x1="520" y1="306" x2="850" y2="306" class="rowline"></line><text x="520" y="326" class="val" text-anchor="start">fish</text><text x="597" y="326" class="idx">5</text><text x="640" y="326" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="326" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="326" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="334" x2="850" y2="334" class="rowline"></line><rect x="514" y="335" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="354" class="val" text-anchor="start" font-weight="700">mat</text><text x="597" y="354" class="idx">6</text><text x="640" y="354" class="val">−1,0857</text><text x="720" y="354" class="val">1,4859</text><text x="800" y="354" class="val">−1,0508</text><line x1="520" y1="362" x2="850" y2="362" class="rowline"></line><rect x="514" y="363" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="382" class="val" text-anchor="start" font-weight="700">on</text><text x="597" y="382" class="idx">7</text><text x="640" y="382" class="val">−1,4410</text><text x="720" y="382" class="val">−2,0457</text><text x="800" y="382" class="val">−1,6177</text><line x1="520" y1="390" x2="850" y2="390" class="rowline"></line><rect x="514" y="391" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="410" class="val" text-anchor="start" font-weight="700">sat</text><text x="597" y="410" class="idx">8</text><text x="640" y="410" class="val">−0,9714</text><text x="720" y="410" class="val">0,8235</text><text x="800" y="410" class="val">−0,5114</text><line x1="520" y1="418" x2="850" y2="418" class="rowline"></line><text x="520" y="438" class="val" text-anchor="start">sofa</text><text x="597" y="438" class="idx">9</text><text x="640" y="438" class="val" fill="#b9b5ae">−1,0857</text><text x="720" y="438" class="val" fill="#b9b5ae">1,4859</text><text x="800" y="438" class="val" fill="#b9b5ae">−1,0508</text><line x1="520" y1="446" x2="850" y2="446" class="rowline"></line><rect x="514" y="447" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="466" class="val" text-anchor="start" font-weight="700">the</text><text x="597" y="466" class="idx">10</text><text x="640" y="466" class="val">−1,4052</text><text x="720" y="466" class="val">−0,9765</text><text x="800" y="466" class="val">0,1186</text><line x1="520" y1="474" x2="850" y2="474" class="rowline"></line><text x="60" y="150" class="lbl-b">Сөйлем индекстері</text><text x="60" y="190" class="mono">the → 10</text><text x="60" y="220" class="mono">cat → 3</text><text x="60" y="250" class="mono">sat → 8</text><text x="60" y="280" class="mono">on → 7</text><text x="60" y="310" class="mono">the → 10</text><text x="60" y="340" class="mono">mat → 6</text><text x="60" y="400" class="note">Жол нөмірі</text>
<text x="60" y="426" class="note">сөз индексіне тең.</text>
<text x="60" y="466" class="note">Кестедегі сандарды</text>
<text x="60" y="492" class="note">әзірге дайын аламыз:</text>
<text x="60" y="518" class="note">олар 5-бөлімде есептеледі.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="520" y="128" class="hdr">E КЕСТЕСІ: 11 × 3</text>
<text x="640" y="152" class="idx">d₁</text>
<text x="720" y="152" class="idx">d₂</text>
<text x="800" y="152" class="idx">d₃</text>
<line x1="520" y1="160" x2="850" y2="160" class="rowline"></line><text x="520" y="186" class="val" text-anchor="start">a</text><text x="597" y="186" class="idx">0</text><text x="640" y="186" class="val" fill="#b9b5ae">−1,4052</text><text x="720" y="186" class="val" fill="#b9b5ae">−0,9765</text><text x="800" y="186" class="val" fill="#b9b5ae">0,1186</text><line x1="520" y1="194" x2="850" y2="194" class="rowline"></line><text x="520" y="214" class="val" text-anchor="start">ate</text><text x="597" y="214" class="idx">1</text><text x="640" y="214" class="val" fill="#b9b5ae">−1,8507</text><text x="720" y="214" class="val" fill="#b9b5ae">−0,3529</text><text x="800" y="214" class="val" fill="#b9b5ae">1,3248</text><line x1="520" y1="222" x2="850" y2="222" class="rowline"></line><text x="520" y="242" class="val" text-anchor="start">bone</text><text x="597" y="242" class="idx">2</text><text x="640" y="242" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="242" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="242" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="250" x2="850" y2="250" class="rowline"></line><rect x="514" y="251" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="270" class="val" text-anchor="start" font-weight="700">cat</text><text x="597" y="270" class="idx">3</text><text x="640" y="270" class="val">−0,8711</text><text x="720" y="270" class="val">0,5549</text><text x="800" y="270" class="val">−0,0594</text><line x1="520" y1="278" x2="850" y2="278" class="rowline"></line><text x="520" y="298" class="val" text-anchor="start">dog</text><text x="597" y="298" class="idx">4</text><text x="640" y="298" class="val" fill="#b9b5ae">−0,8711</text><text x="720" y="298" class="val" fill="#b9b5ae">0,5549</text><text x="800" y="298" class="val" fill="#b9b5ae">−0,0594</text><line x1="520" y1="306" x2="850" y2="306" class="rowline"></line><text x="520" y="326" class="val" text-anchor="start">fish</text><text x="597" y="326" class="idx">5</text><text x="640" y="326" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="326" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="326" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="334" x2="850" y2="334" class="rowline"></line><text x="520" y="354" class="val" text-anchor="start">mat</text><text x="597" y="354" class="idx">6</text><text x="640" y="354" class="val" fill="#b9b5ae">−1,0857</text><text x="720" y="354" class="val" fill="#b9b5ae">1,4859</text><text x="800" y="354" class="val" fill="#b9b5ae">−1,0508</text><line x1="520" y1="362" x2="850" y2="362" class="rowline"></line><text x="520" y="382" class="val" text-anchor="start">on</text><text x="597" y="382" class="idx">7</text><text x="640" y="382" class="val" fill="#b9b5ae">−1,4410</text><text x="720" y="382" class="val" fill="#b9b5ae">−2,0457</text><text x="800" y="382" class="val" fill="#b9b5ae">−1,6177</text><line x1="520" y1="390" x2="850" y2="390" class="rowline"></line><text x="520" y="410" class="val" text-anchor="start">sat</text><text x="597" y="410" class="idx">8</text><text x="640" y="410" class="val" fill="#b9b5ae">−0,9714</text><text x="720" y="410" class="val" fill="#b9b5ae">0,8235</text><text x="800" y="410" class="val" fill="#b9b5ae">−0,5114</text><line x1="520" y1="418" x2="850" y2="418" class="rowline"></line><text x="520" y="438" class="val" text-anchor="start">sofa</text><text x="597" y="438" class="idx">9</text><text x="640" y="438" class="val" fill="#b9b5ae">−1,0857</text><text x="720" y="438" class="val" fill="#b9b5ae">1,4859</text><text x="800" y="438" class="val" fill="#b9b5ae">−1,0508</text><line x1="520" y1="446" x2="850" y2="446" class="rowline"></line><text x="520" y="466" class="val" text-anchor="start">the</text><text x="597" y="466" class="idx">10</text><text x="640" y="466" class="val" fill="#b9b5ae">−1,4052</text><text x="720" y="466" class="val" fill="#b9b5ae">−0,9765</text><text x="800" y="466" class="val" fill="#b9b5ae">0,1186</text><line x1="520" y1="474" x2="850" y2="474" class="rowline"></line><text x="60" y="150" class="lbl-b">index(cat) = 3</text><rect x="60" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="119" y="205" class="val">−0,8711</text><rect x="186" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="245" y="205" class="val">0,5549</text><rect x="312" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="371" y="205" class="val">−0,0594</text><text x="60" y="256" class="note">Нәтиже пішіні: 1 × 3.</text>
<text x="60" y="292" class="lbl-b">index(mat) = 6</text><rect x="60" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="119" y="347" class="val">−1,0857</text><rect x="186" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="245" y="347" class="val">1,4859</text><rect x="312" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="371" y="347" class="val">−1,0508</text><text x="60" y="398" class="note">Пішіні сол, сандары басқа.</text>
<text x="60" y="440" class="note-em">Жолдағы сандар өзгерсе,</text>
<text x="60" y="466" class="note-em">сөздің көрінісі де өзгереді.</text>
<text x="60" y="492" class="note-em">Ал индекс 3 болып қалады.</text>
<path d="M 200 236 C 320 236, 380 210, 508 200" class="arw" marker-end="url(#lkGreen)"></path></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><rect x="90" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="146" class="mono" text-anchor="middle">the</text><line x1="150" y1="164" x2="150" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="120" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="150" y="208" class="val">10</text><rect x="220" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="146" class="mono" text-anchor="middle">cat</text><line x1="280" y1="164" x2="280" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="250" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="280" y="208" class="val">3</text><rect x="350" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="146" class="mono" text-anchor="middle">sat</text><line x1="410" y1="164" x2="410" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="380" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="410" y="208" class="val">8</text><rect x="480" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="146" class="mono" text-anchor="middle">on</text><line x1="540" y1="164" x2="540" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="510" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="540" y="208" class="val">7</text><rect x="610" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="146" class="mono" text-anchor="middle">the</text><line x1="670" y1="164" x2="670" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="640" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="670" y="208" class="val">10</text><rect x="740" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="146" class="mono" text-anchor="middle">mat</text><line x1="800" y1="164" x2="800" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="770" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="800" y="208" class="val">6</text><text x="330" y="266" class="hdr">СӨЙЛЕМ МАТРИЦАСЫ: 6 × 3</text><text x="320" y="305" class="val" text-anchor="end">the</text><rect x="362" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="305" class="val">−1,4052</text><rect x="474" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="305" class="val">−0,9765</text><rect x="586" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="305" class="val">0,1186</text><text x="320" y="347" class="val" text-anchor="end">cat</text><rect x="362" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="347" class="val">−0,8711</text><rect x="474" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="347" class="val">0,5549</text><rect x="586" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="347" class="val">−0,0594</text><text x="320" y="389" class="val" text-anchor="end">sat</text><rect x="362" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="389" class="val">−0,9714</text><rect x="474" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="389" class="val">0,8235</text><rect x="586" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="389" class="val">−0,5114</text><text x="320" y="431" class="val" text-anchor="end">on</text><rect x="362" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="431" class="val">−1,4410</text><rect x="474" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="431" class="val">−2,0457</text><rect x="586" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="431" class="val">−1,6177</text><text x="320" y="473" class="val" text-anchor="end">the</text><rect x="362" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="473" class="val">−1,4052</text><rect x="474" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="473" class="val">−0,9765</text><rect x="586" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="473" class="val">0,1186</text><text x="320" y="515" class="val" text-anchor="end">mat</text><rect x="362" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="515" class="val">−1,0857</text><rect x="474" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="515" class="val">1,4859</text><rect x="586" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="515" class="val">−1,0508</text><text x="60" y="320" class="lbl-b">Не шықты</text>
<text x="60" y="358" class="note">6 токен × 3 сан</text>
<text x="60" y="386" class="note">= 18 сан.</text>
<text x="60" y="428" class="note">Бірінші және бесінші</text>
<text x="60" y="456" class="note">жолдар бірдей: екеуі де</text>
<text x="60" y="484" class="note">the сөзі.</text>
<text x="60" y="526" class="note-em">Кез келген модель кірісіне</text>
<text x="60" y="552" class="note-em">осындай матрица алады.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="60" y="150" class="hdr">cat СӨЗІНІҢ ONE-HOT-Ы: 1 × 11</text><rect x="60" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="96" y="195" class="val">0</text>
<text x="96" y="226" class="idx">0</text><rect x="138" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="174" y="195" class="val">0</text>
<text x="174" y="226" class="idx">1</text><rect x="216" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="195" class="val">0</text>
<text x="252" y="226" class="idx">2</text><rect x="294" y="170" width="72" height="38" rx="6" class="cell-hot"></rect>
<text x="330" y="195" class="val">1</text>
<text x="330" y="226" class="idx">3</text><rect x="372" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="408" y="195" class="val">0</text>
<text x="408" y="226" class="idx">4</text><rect x="450" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="486" y="195" class="val">0</text>
<text x="486" y="226" class="idx">5</text><rect x="528" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="564" y="195" class="val">0</text>
<text x="564" y="226" class="idx">6</text><rect x="606" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="642" y="195" class="val">0</text>
<text x="642" y="226" class="idx">7</text><rect x="684" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="720" y="195" class="val">0</text>
<text x="720" y="226" class="idx">8</text><rect x="762" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="798" y="195" class="val">0</text>
<text x="798" y="226" class="idx">9</text><rect x="840" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="876" y="195" class="val">0</text>
<text x="876" y="226" class="idx">10</text><rect x="60" y="270" width="380" height="230" rx="12" class="box-yel"></rect>
<text x="88" y="312" class="lbl-b">(1 × 11) · (11 × 3) = 1 × 3</text>
<text x="88" y="352" class="note">Әр шығыс: 11 көбейтіндінің қосындысы,</text>
<text x="88" y="380" class="note">бірақ оның 10-ы нөлге көбейтіледі.</text>
<text x="88" y="420" class="note">3 сан үшін 33 көбейту жасалады,</text>
<text x="88" y="448" class="note">ал олар 3-жолда дайын тұр.</text>
<text x="88" y="484" class="note-em">Сондықтан іс жүзінде lookup жасайды.</text>
<rect x="480" y="270" width="420" height="230" rx="12" class="box-grn"></rect>
<text x="508" y="312" class="lbl-b">Нәтиже кесте жолымен бірдей</text><rect x="508" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="567" y="365" class="val">−0,8711</text><rect x="634" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="693" y="365" class="val">0,5549</text><rect x="760" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="819" y="365" class="val">−0,0594</text><text x="508" y="424" class="note">Бүкіл сөйлем де осылай есептеледі:</text>
<text x="508" y="452" class="note">(6 × 11) · (11 × 3) = 6 × 3.</text>
<text x="508" y="484" class="note">One-hot еш жерде сақталмайды: ол тек</text>
<text x="508" y="512" class="note">lookup не істейтінін түсіндіруге керек.</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">НЫСАН</text>
<text x="440" y="150" class="hdr">БІЗДІҢ КОРПУС</text>
<text x="680" y="150" class="hdr">|V| = 50 000, D = 300</text>
<line x1="70" y1="162" x2="900" y2="162" class="rowline"></line><text x="70" y="202" class="note">E кестесі</text>
<text x="440" y="202" class="val" text-anchor="start">11 × 3 = 33</text>
<text x="680" y="202" class="val" text-anchor="start">50 000 × 300 = 15 000 000</text>
<line x1="70" y1="220" x2="900" y2="220" class="rowline"></line><text x="70" y="256" class="note">бір сөздің векторы</text>
<text x="440" y="256" class="val" text-anchor="start">1 × 3</text>
<text x="680" y="256" class="val" text-anchor="start">1 × 300</text>
<line x1="70" y1="274" x2="900" y2="274" class="rowline"></line><text x="70" y="310" class="note">6 токеннен тұратын сөйлем</text>
<text x="440" y="310" class="val" text-anchor="start">6 × 3 = 18</text>
<text x="680" y="310" class="val" text-anchor="start">6 × 300 = 1800</text>
<line x1="70" y1="328" x2="900" y2="328" class="rowline"></line><text x="70" y="364" class="note">сол сөйлемнің one-hot-ы</text>
<text x="440" y="364" class="val" text-anchor="start">6 × 11 = 66</text>
<text x="680" y="364" class="val" text-anchor="start">6 × 50 000 = 300 000</text>
<line x1="70" y1="382" x2="900" y2="382" class="rowline"></line><text x="70" y="450" class="note-em">Сөздік кестенің биіктігіне ғана әсер етеді. D ені бөлек таңдалады,</text>
<text x="70" y="478" class="note-em">модель әр сөзден неше сан көретінін сол анықтайды.</text>
<text x="70" y="524" class="note">Кестені толық жазып шығу үшін мақалада әрі қарай D = 3.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Корпустағы сөйлем</h4>
      <p>Бесінші сөйлемді аламыз: the cat sat on the mat</p><p class="stage-context">E кестесіндегі сандар нақты: бұл 5-бөлімде PPMI матрицасын жіктегеннен кейін шығатын векторлар.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Сөздік сөздерді нөмірлерге айналдырады</h4>
      <p>Корпустың он бір сөзі, индекстер әліпби ретімен берілген</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Токендер индекстерге айналады</h4>
      <p>the cat sat on the mat → 10, 3, 8, 7, 10, 6</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>E кестесі: әр сөзге бір жол</h4>
      <p>11 жол және 3 баған, барлығы 33 сан</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>E[3] жолы: cat сөзінің векторы</h4>
      <p>Модель кестенің 33 санынан дәл үшеуін алады</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>Бүкіл сөйлем: 6 × 3 матрица</h4>
      <p>Алты индекс алты жол береді; 66 санның орнына 18 сан</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Дәл сол нәрсе матрицаларды көбейту түрінде</h4>
      <p>1 × 11 one-hot-ты 11 × 3 E-ге көбейтсек, сол жолдың өзі шығады</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">8-қадам · сызба</div>
      <h4>Нақты сөздікте бұл қалай көрінеді</h4>
      <p>Жолдар саны өседі, ал вектордың ұзындығы сол күйі қалады</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Индекстер тек ыңғайлы болу үшін әліпби ретімен берілген: кез келген басқа нөмірлеу де дәл солай жұмыс істер еді.</p>

---

## 2-бөлім. One-hot: жақсы идентификатор, нашар геометрия

<p>Оқытылатын эмбеддингтерге дейінгі ең айқын нұсқа: әр сөзге өз координатасын беру. 11 сөзден тұратын сөздігімізде <code>cat</code> индексі 3, сондықтан оның векторы <code>[0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0]</code>. Мұндай көріністі <span class="term">one-hot</span> деп атайды.</p>

<p>Мұндай көрініс «бұл қай сөз?» деген сұраққа жауап береді, бірақ «ол неге ұқсайды?» деген сұраққа жауап бермейді. Кез келген екі түрлі one-hot векторы ортогонал: скаляр көбейтіндісі нөлге тең, ал арасындағы евклидтік қашықтық әрқашан бірдей.</p>

<div class="callout-red"><strong>Мәселе:</strong> сөздікте 50 000 сөз болса, әр векторда 50 000 координата бар, бірақ соның біреуі ғана пайдалы. Оның үстіне <code>cat ↔ dog</code> қашықтығының <code>cat ↔ table</code> қашықтығынан ешқандай айырмасы жоқ.</div>

<p>11 сөзден тұратын сөздігімізде <code>cat</code> бірді 3-позицияда, ал <code>dog</code> 4-позицияда алады. Вектордың ұзындығы сөздік өлшеміне тең, бірінші мәселе де осы: көріністің пішіні тілмен бірге өседі.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Нысан</th><th><code>|V| = 11</code> болғандағы пішін</th><th><code>|V| = 50 000</code> болғандағы пішін</th><th>Пайдалы сандар</th></tr></thead><tbody>
<tr><td>бір сөздің one-hot-ы</td><td><code>1 × 11</code></td><td><code>1 × 50 000</code></td><td>1</td></tr>
<tr><td>6 токеннен тұратын сөйлем</td><td><code>6 × 11</code> = 66 ұяшық</td><td><code>6 × 50 000</code> = 300 000</td><td>6</td></tr>
<tr><td>1000 токендік батч</td><td><code>1000 × 11</code></td><td><code>1000 × 50 000</code> = 50 млн</td><td>1000</td></tr>
<tr><td>тығыз векторлар, <code>D = 300</code></td><td><code>1000 × 3</code></td><td><code>1000 × 300</code> = 300 000</td><td>бәрі</td></tr>
</tbody></table></div>

<div class="stage" id="stageC02" tabindex="0">
  <div class="stage-figure">
<svg id="oneHotViz" data-part="" viewBox="0 156 960 380" role="img" aria-label="Қадамдық визуализация: one-hot векторлары және олардың мәселелері"><style>
#oneHotViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#oneHotViz .title { font-size:24px; font-weight:800; fill:#111111; }
#oneHotViz .subtitle { font-size:15px; fill:#5E5850; }
#oneHotViz .tok { fill:#ffffff; stroke:#3576C0; stroke-width:1.4; }
#oneHotViz .tok-label { font-family:'Courier New', Courier, monospace; font-size:16px; fill:#111111;
text-anchor:middle; dominant-baseline:central; }
#oneHotViz .vec { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#oneHotViz .algo { fill:#F4F4F2; stroke:#5E5850; stroke-width:1.4; }
#oneHotViz .word { font-family:'Courier New', Courier, monospace; font-size:18px; fill:#111111;
text-anchor:end; dominant-baseline:central; }
#oneHotViz .ohbox { fill:none; stroke:#73B222; stroke-width:1.5; }
#oneHotViz .cell { fill:#ffffff; stroke:#E2E0DC; stroke-width:0.8; }
#oneHotViz .cell-hot { fill:#CDE9A6; stroke:#73B222; stroke-width:1; }
#oneHotViz .bit { font-size:13px; fill:#9a958d; text-anchor:middle; dominant-baseline:central; }
#oneHotViz .bit-hot { font-size:14px; font-weight:700; fill:#3d6310; text-anchor:middle; dominant-baseline:central; }
#oneHotViz .dimarrow { stroke:#5E5850; stroke-width:1.3; }
#oneHotViz .dimtext { fill:#5E5850; font-size:14px; text-anchor:middle; }
#oneHotViz .redarrow { stroke:#C30B0A; stroke-width:2; fill:none; }
#oneHotViz .grayedge { stroke:#5E5850; stroke-width:1.4; }
#oneHotViz .lbl-muted  { fill:#9a958d; font-size:16px; }
#oneHotViz .head { fill:#111111; font-size:18px; font-weight:700; }
#oneHotViz .item { fill:#111111; font-size:16px; }
#oneHotViz .item-muted { fill:#9a958d; font-size:16px; }
#oneHotViz .note { fill:#5E5850; font-size:15px; }
#oneHotViz .note-green { fill:#5E8F1A; font-size:15px; }
#oneHotViz .caption-red { fill:#C30B0A; font-size:16px; }
#oneHotViz .cap { fill:#5E5850; font-size:14px; text-anchor:middle; }
#oneHotViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#oneHotViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#oneHotViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#oneHotViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="ohGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="ohGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
<marker id="ohRed" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#C30B0A"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect><text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect><text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect><text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect><text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect><text x="344" y="405" class="tok-label">.</text>
<line x1="163" y1="386" x2="163" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="211" y1="386" x2="211" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="257" y1="386" x2="257" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="301" y1="386" x2="301" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="344" y1="386" x2="344" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<rect x="152" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="200" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="246" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="290" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect>
<line x1="163" y1="288" x2="163" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="211" y1="288" x2="211" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="257" y1="288" x2="257" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="301" y1="288" x2="301" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="344" y1="288" x2="344" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<rect x="146" y="196" width="216" height="54" rx="12" class="algo"></rect>
<text x="254" y="216" class="tok-label" font-size="15">Сіздің моделіңіз</text>
<text x="254" y="236" class="tok-label" font-size="14" fill="#5E5850">(мысалы, нейрожелі)</text><text x="540" y="240" class="head">Басты сұрақ</text>
<line x1="540" y1="250" x2="724" y2="250" stroke="#111111" stroke-width="1"></line>
<text x="540" y="312" class="caption-red">Сөздердің пайдалы көрінісін қалай аламыз?</text>
<line x1="528" y1="322" x2="372" y2="322" class="redarrow" marker-end="url(#ohRed)"></line></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="128" y="345" class="word">dog</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell"></rect><text x="202" y="345" class="bit">0</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell-hot"></rect><text x="242" y="345" class="bit-hot">1</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><line x1="242" y1="262" x2="242" y2="326" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<text x="242" y="250" class="cap">Бір позиция 1-ге тең, қалғандары 0</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><line x1="242" y1="222" x2="242" y2="284" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<text x="242" y="210" class="cap">Бір позиция 1-ге тең, қалғандары 0</text>
<text x="560" y="312" class="note">Әр сөздің өз бірегей позициясы бар.</text>
<text x="560" y="334" class="note">Векторлардың ортақ координатасы жоқ,</text>
<text x="560" y="356" class="note">сондықтан бұлар тек белгілер, дискрет нөмірлер.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text>
<line x1="152" y1="416" x2="372" y2="416" class="dimarrow" marker-start="url(#ohGray)" marker-end="url(#ohGray)"></line>
<text x="262" y="436" class="dimtext">Вектор өлшемі =</text>
<text x="262" y="454" class="dimtext">сөздік өлшемі</text><text x="560" y="320" class="note">Сөздікке бір сөз қоссақ,</text>
<text x="560" y="342" class="note">әр one-hot векторы тағы</text>
<text x="560" y="364" class="note">бір координатаға ұзарады.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><text x="540" y="240" class="head">Мәселелер</text>
<line x1="540" y1="250" x2="660" y2="250" stroke="#111111" stroke-width="1"></line>
<circle cx="548" cy="300" r="2.5" fill="#111"></circle>
<text x="562" y="305" class="item">Вектор тым үлкен</text>
<text x="562" y="346" class="note">Нақты сөздікте ондаған мың</text>
<text x="562" y="368" class="note">сөз бар (жиі 50 мың және одан көп),</text>
<text x="562" y="390" class="note">сондықтан әр вектор өте үлкен</text>
<text x="562" y="412" class="note">және түгелге жуық нөлдерден тұрады.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><text x="540" y="232" class="head">Мәселелер</text>
<line x1="540" y1="242" x2="660" y2="242" stroke="#111111" stroke-width="1"></line>
<circle cx="548" cy="284" r="2.5" fill="#9a958d"></circle>
<text x="562" y="289" class="item-muted">Вектор тым үлкен</text>
<circle cx="548" cy="320" r="2.5" fill="#111"></circle>
<text x="562" y="325" class="item">Векторлар <tspan fill="#C30B0A">мағына</tspan> туралы ештеңе білмейді</text>
<text x="562" y="356" class="note"><tspan font-family="'Courier New',monospace" fill="#111">cat</tspan> сөзі <tspan font-family="'Courier New',monospace" fill="#111">dog</tspan> сөзіне де,</text>
<text x="562" y="378" class="note"><tspan font-family="'Courier New',monospace" fill="#111">table</tspan> сөзіне де бірдей жақын.</text>
<line x1="600" y1="432" x2="555" y2="500" class="grayedge"></line>
<line x1="600" y1="432" x2="700" y2="498" class="grayedge"></line>
<line x1="555" y1="500" x2="700" y2="498" class="grayedge"></line>
<circle cx="600" cy="432" r="6" fill="#73B222"></circle>
<circle cx="555" cy="500" r="6" fill="#73B222"></circle>
<circle cx="700" cy="498" r="6" fill="#73B222"></circle>
<text x="600" y="420" class="cap" font-family="'Courier New',monospace" fill="#111">dog</text>
<text x="540" y="516" class="cap" font-family="'Courier New',monospace" fill="#111">cat</text>
<text x="716" y="514" class="cap" font-family="'Courier New',monospace" fill="#111">table</text>
<text x="562" y="533" class="cap" fill="#5E5850" text-anchor="start">Кез келген жұптың қашықтығы бірдей (√2).</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="90" y="252" class="cap" text-anchor="start">One-hot: ұзын, сирек</text><rect x="87" y="284" width="204" height="32" rx="3" class="ohbox"></rect><rect x="90" y="287" width="18" height="26" class="cell"></rect><text x="99" y="300" class="bit">0</text><rect x="108" y="287" width="18" height="26" class="cell"></rect><text x="117" y="300" class="bit">0</text><rect x="126" y="287" width="18" height="26" class="cell"></rect><text x="135" y="300" class="bit">0</text><rect x="144" y="287" width="18" height="26" class="cell"></rect><text x="153" y="300" class="bit">0</text><rect x="162" y="287" width="18" height="26" class="cell"></rect><text x="171" y="300" class="bit">0</text><rect x="180" y="287" width="18" height="26" class="cell-hot"></rect><text x="189" y="300" class="bit-hot">1</text><rect x="198" y="287" width="18" height="26" class="cell"></rect><text x="207" y="300" class="bit">0</text><rect x="216" y="287" width="18" height="26" class="cell"></rect><text x="225" y="300" class="bit">0</text><rect x="234" y="287" width="18" height="26" class="cell"></rect><text x="243" y="300" class="bit">0</text><rect x="252" y="287" width="18" height="26" class="cell"></rect><text x="261" y="300" class="bit">0</text><rect x="270" y="287" width="18" height="26" class="cell"></rect><text x="279" y="300" class="bit">0</text><line x1="312" y1="300" x2="356" y2="300" stroke="#73B222" stroke-width="2" marker-end="url(#ohGreen)"></line>
<text x="334" y="286" class="cap">оқыту</text>
<text x="370" y="252" class="cap" text-anchor="start">Эмбеддинг: қысқа, тығыз</text>
<rect x="368" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="388" y="300" class="bit" fill="#3d6310" font-size="13">0.71</text>
<rect x="410" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="430" y="300" class="bit" fill="#3d6310" font-size="13">-0.4</text>
<rect x="452" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="472" y="300" class="bit" fill="#3d6310" font-size="13">0.93</text>
<rect x="494" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="514" y="300" class="bit" fill="#3d6310" font-size="13">0.18</text>
<text x="448" y="346" class="cap">(шартты мәндер)</text>
<text x="600" y="240" class="head">Әрі қарай</text>
<line x1="600" y1="250" x2="724" y2="250" stroke="#111111" stroke-width="1"></line>
<circle cx="608" cy="292" r="2.5" fill="#111"></circle><text x="622" y="297" class="item">Дистрибутивтік семантика</text>
<circle cx="608" cy="324" r="2.5" fill="#111"></circle><text x="622" y="329" class="item">Count-based әдістер</text>
<circle cx="608" cy="356" r="2.5" fill="#111"></circle><text x="622" y="361" class="item">PPMI және жіктеу</text>
<circle cx="608" cy="388" r="2.5" fill="#111"></circle><text x="622" y="393" class="item">LSA және tf-idf</text>
<text x="600" y="436" class="note-green">Бұл әдістердің бәрі тығыз векторлар құрады,</text>
<text x="600" y="458" class="note-green">оларда ұқсас сөздер қатар тұрады.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Пайплайн енді түсінікті…</h4>
      <p>…бірақ сөз векторлары қайдан шығады?</p><p class="stage-context">Сызба астындағы сандар ортақ корпустың 11 сөзден тұратын сөздігі бойынша есептелген.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>One-hot идеясы</h4>
      <p>Біреуінен басқа барлық координата 0-ге тең, ал ол біреуі бірге тең</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Бір сөз, бір позиция</h4>
      <p>Әр сөз өз позициясын алады: әзірге бұлар тек идентификаторлар</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Ұзындық = сөздік өлшемі</h4>
      <p>Әр вектордың ұзындығы сөздіктегі сөздер санына тең</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>1-мәселе: вектор тым үлкен</h4>
      <p>Нақты сөздіктер өте үлкен, сондықтан one-hot векторлары ұзын әрі сирек</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>2-мәселе: мағына туралы ақпарат жоқ</h4>
      <p>Кез келген әртүрлі one-hot векторлары бір-бірінен бірдей қашықтықта, сөздердің ұқсастығы оларда көрінбейді</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Бізге қандай вектор керек</h4>
      <p>Ұқсас сөздер қатар тұратын қысқа тығыз векторлар керек</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">One-hot ұқсастық өлшемі емес, сөздің идентификаторы ретінде ойластырылған, сондықтан ортогоналдық оның анықтамасында бар.</p>

<div class="stage" id="stageC03" tabindex="0">
  <div class="stage-figure">
<svg id="onehotNumViz" data-part="" viewBox="0 102 960 424" role="img" aria-label="Қадамдық сандық мысал: one-hot геометриясы"><style>
#onehotNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#onehotNumViz .note { fill:#5E5850; font-size:15px; }
#onehotNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#onehotNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#onehotNumViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#onehotNumViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#onehotNumViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#onehotNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#onehotNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#onehotNumViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#onehotNumViz .cell-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#onehotNumViz .cell-off { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1; }
#onehotNumViz .cell-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.6; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">ПОЗИЦИЯ</text><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">dog</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="462" y="235" class="val">1</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="235" class="val">0</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="296" class="val" text-anchor="start">mat</text><rect x="150" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="295" class="val">0</text><rect x="220" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="295" class="val">0</text><rect x="290" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="295" class="val">0</text><rect x="360" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="295" class="val">0</text><rect x="430" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="295" class="val">0</text><rect x="500" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="295" class="val">0</text><rect x="570" y="270" width="64" height="38" rx="6" class="cell-hot"></rect><text x="602" y="295" class="val">1</text><rect x="640" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="295" class="val">0</text><rect x="710" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="295" class="val">0</text><rect x="780" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="295" class="val">0</text><rect x="850" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="295" class="val">0</text><text x="60" y="350" class="note">Бір саны cat-та 3-позицияда, dog-та 4-те, mat-та 6-да тұр.</text>
<text x="60" y="382" class="note">Әр вектордағы қалған 10 санның бәрі нөлге тең.</text>
<text x="60" y="426" class="note-em">«Бұл қай сөз» деген сұрақ шешілді. Енді «ол неге ұқсайды» дегенді тексереміз.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">dog</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="462" y="235" class="val">1</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="235" class="val">0</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="300" class="hdr">ЭЛЕМЕНТТЕП КӨБЕЙТУ</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="182" y="341" class="val" fill="#b9b5ae">0</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="341" class="val" fill="#b9b5ae">0</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="392" y="341" class="val" fill="#b9b5ae">0</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="602" y="341" class="val" fill="#b9b5ae">0</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="672" y="341" class="val" fill="#b9b5ae">0</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="742" y="341" class="val" fill="#b9b5ae">0</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="882" y="341" class="val" fill="#b9b5ae">0</text><rect x="60" y="400" width="840" height="110" rx="12" class="box-red"></rect>
<text x="88" y="442" class="lbl-b">cat · dog = 0 + 0 + … + 0 = 0</text>
<text x="88" y="482" class="note">Бірлер әртүрлі позицияда тұр, сондықтан кез келген жұптың көбейтіндісі нөл.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">mat</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="235" class="val">0</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="602" y="235" class="val">1</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="300" class="hdr">cat − mat АЙЫРМАСЫ</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="182" y="341" class="val" fill="#b9b5ae">0</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="341" class="val" fill="#b9b5ae">0</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-red"></rect>
<text x="392" y="341" class="val">+1</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-red"></rect>
<text x="602" y="341" class="val">−1</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="672" y="341" class="val" fill="#b9b5ae">0</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="742" y="341" class="val" fill="#b9b5ae">0</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="882" y="341" class="val" fill="#b9b5ae">0</text><rect x="60" y="400" width="400" height="110" rx="12" class="box"></rect>
<text x="88" y="442" class="lbl-b">‖cat − mat‖ = √(1 + 1) = 1,4142</text>
<text x="88" y="480" class="note">cat − dog үшін де, кез келген жұп үшін де солай</text>
<rect x="500" y="400" width="400" height="110" rx="12" class="box-red"></rect>
<text x="528" y="442" class="lbl-b">Барлық сөздің арасы бірдей</text>
<text x="528" y="480" class="note">Мысық үшін ит кілемшеден жақын емес.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="240" y="150" class="hdr">cat</text><text x="380" y="150" class="hdr">dog</text><text x="520" y="150" class="hdr">mat</text><text x="120" y="206" class="val" text-anchor="start">cat</text><rect x="210" y="180" width="120" height="40" rx="6" class="cell-hot"></rect>
<text x="270" y="206" class="val">1,0000</text><rect x="350" y="180" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="410" y="206" class="val">0,0000</text><rect x="490" y="180" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="550" y="206" class="val">0,0000</text><text x="120" y="266" class="val" text-anchor="start">dog</text><rect x="210" y="240" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="270" y="266" class="val">0,0000</text><rect x="350" y="240" width="120" height="40" rx="6" class="cell-hot"></rect>
<text x="410" y="266" class="val">1,0000</text><rect x="490" y="240" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="550" y="266" class="val">0,0000</text><text x="120" y="326" class="val" text-anchor="start">mat</text><rect x="210" y="300" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="270" y="326" class="val">0,0000</text><rect x="350" y="300" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="410" y="326" class="val">0,0000</text><rect x="490" y="300" width="120" height="40" rx="6" class="cell-hot"></rect>
<text x="550" y="326" class="val">1,0000</text><text x="620" y="220" class="note">Ұқсастық матрицасы</text>
<text x="620" y="248" class="note">бірлік матрица болды:</text>
<text x="620" y="276" class="note">«сөз өзіне ұқсайды»</text>
<text x="620" y="304" class="note">дегеннен басқа</text>
<text x="620" y="332" class="note">ақпарат жоқ.</text>
<text x="120" y="420" class="note">Косинус скаляр көбейтіндіні нормаларға бөлгенге тең: 0 / (1 · 1) = 0.</text>
<text x="120" y="452" class="note-em">Мәселе ұқсастық формуласында емес, вектордың мазмұнында.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="150" class="hdr">ЖҰП</text><text x="400" y="150" class="hdr">ONE-HOT</text><text x="640" y="150" class="hdr">КОНТЕКСТ САНАҚТАРЫ (3-БӨЛІМ)</text>
<line x1="90" y1="162" x2="900" y2="162" class="rowline"></line><text x="90" y="206" class="val" text-anchor="start">cat–dog</text>
<text x="400" y="206" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<text x="640" y="206" class="val" text-anchor="start" fill="#4d7a14">0,9853</text>
<line x1="90" y1="224" x2="900" y2="224" class="rowline"></line><text x="90" y="260" class="val" text-anchor="start">cat–mat</text>
<text x="400" y="260" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<text x="640" y="260" class="val" text-anchor="start" fill="#4d7a14">0,7454</text>
<line x1="90" y1="278" x2="900" y2="278" class="rowline"></line><text x="90" y="314" class="val" text-anchor="start">cat–the</text>
<text x="400" y="314" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<text x="640" y="314" class="val" text-anchor="start" fill="#4d7a14">0,4750</text>
<line x1="90" y1="332" x2="900" y2="332" class="rowline"></line><text x="90" y="400" class="note">Косинус формуласы сол күйі. Тек координаталарда жазылған нәрсе өзгереді:</text>
<text x="90" y="432" class="note">«мен 3-сөзбін» деудің орнына «қасымда 5 рет the, 3 рет sat тұрды» деп жазылады.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="150" class="hdr">НЕ САҚТАЙМЫЗ</text><text x="480" y="150" class="hdr">ONE-HOT</text><text x="700" y="150" class="hdr">ТЫҒЫЗ ВЕКТОРЛАР</text>
<line x1="90" y1="162" x2="900" y2="162" class="rowline"></line><text x="90" y="200" class="note">біздің корпус, 6 токен</text>
<text x="480" y="200" class="val" text-anchor="start" fill="#C30B0A">6 × 11 = 66</text>
<text x="700" y="200" class="val" text-anchor="start" fill="#4d7a14">6 × 3 = 18</text>
<line x1="90" y1="218" x2="900" y2="218" class="rowline"></line><text x="90" y="252" class="note">сөздік 50 000, 6 токен</text>
<text x="480" y="252" class="val" text-anchor="start" fill="#C30B0A">6 × 50 000 = 300 000</text>
<text x="700" y="252" class="val" text-anchor="start" fill="#4d7a14">6 × 300 = 1800</text>
<line x1="90" y1="270" x2="900" y2="270" class="rowline"></line><text x="90" y="304" class="note">1000 токендік батч</text>
<text x="480" y="304" class="val" text-anchor="start" fill="#C30B0A">50 000 000 ұяшық</text>
<text x="700" y="304" class="val" text-anchor="start" fill="#4d7a14">300 000 сан</text>
<line x1="90" y1="322" x2="900" y2="322" class="rowline"></line><text x="90" y="356" class="note">батчтағы пайдалы сандар</text>
<text x="480" y="356" class="val" text-anchor="start" fill="#C30B0A">1000 бір</text>
<text x="700" y="356" class="val" text-anchor="start" fill="#4d7a14">барлық 300 000</text>
<line x1="90" y1="374" x2="900" y2="374" class="rowline"></line><text x="90" y="450" class="note-em">Жады 166,7 есе аз жұмсалады, оның үстіне әр санның мәні бар.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сандық мысал</div>
      <h4>One-hot кодтауындағы үш сөз</h4>
      <p>Вектордың ұзындығы сөздік өлшеміне тең: 11 сан, тек біреуі нөл емес</p><p class="stage-context">Барлық мән дәл: one-hot-та әртүрлі сөздердің скаляр көбейтіндісі құрылысы бойынша нөлге тең.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сандық мысал</div>
      <h4>Скаляр көбейтінді</h4>
      <p>cat · dog: элементтеп көбейтіп, қосамыз</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сандық мысал</div>
      <h4>Сөздердің арасындағы қашықтық</h4>
      <p>Екі one-hot айырмасында нөл емес координата дәл екеу</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сандық мысал</div>
      <h4>Косинустар матрицасы</h4>
      <p>Диагональда бір, қалған ұяшықтарда нөл, барлық 55 жұпта осылай</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сандық мысал</div>
      <h4>Мақаланың келесі қадамы не береді</h4>
      <p>Сол жұптар, бірақ вектор идентификатормен емес, контекст санақтарымен толтырылған</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сандық мысал</div>
      <h4>Бұл қанша жады алады</h4>
      <p>One-hot алатын орынның бәріне жуығы нөлдерге кетеді</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">One-hot ортогоналдығы кодтаудың анықтамасында бар: ол идентификатор ретінде ойластырылған.</p>

---

## 3-бөлім. Дистрибутивтік гипотеза: мағынаны контекстен іздейміз

<p>Сандар мағынаны көрсетуі үшін не істеу керек? «Мысыққа тән», «жануарға тән» немесе «затқа тән» қасиеттерді қолмен сипаттамаймыз. Оның орнына <strong>сөздің қандай ортада кездесетініне</strong> қараймыз.</p>

<p>Дистрибутивтік гипотеза былай дейді: ұқсас контекстерде кездесетін сөздердің мағынасы да әдетте ұқсас болады. Егер екі сөз бірдей көршілермен жиі қатар тұрса, олардың контекстер матрицасындағы жолдары да ұқсас болуы керек.</p>

<p>Енді біз сөздің атын кодтамаймыз. Біз <strong>оның корпустағы қолданысын</strong> кодтаймыз. Сондықтан мағына туралы мәлімет сөздіктен емес, қолданыс статистикасынан алынады.</p>

<p>Гипотезаны санаққа айналдырайық. <code>±2</code> терезесін аламыз: сөйлем ішінде сөздің сол жағындағы екі сөз бен оң жағындағы екі сөзді оның көршілері деп санаймыз. Сонда <strong>сөздің профилі</strong> ұзындығы <code>|V| = 11</code> болатын жол болады, онда басқа әр сөздің неше рет көрші болғаны жазылады.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th><th>қосынды</th></tr></thead><tbody><tr><th>cat</th><td>4</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>5</td><td><strong>18</strong></td></tr><tr><th>dog</th><td>5</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>4</td><td><strong>18</strong></td></tr><tr><th>mat</th><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td><strong>6</strong></td></tr><tr><th>the</th><td style="color:#b9b5ae">0</td><td>6</td><td>1</td><td>5</td><td>4</td><td>2</td><td>2</td><td>3</td><td>6</td><td>1</td><td style="color:#b9b5ae">0</td><td><strong>30</strong></td></tr></tbody></table></div>

<p><code>cat</code> пен <code>dog</code> жолдары бірдей дерлік: екі сөз де артикль мен етістіктің арасында тұрады. <code>mat</code> жолы басқаша: оның қасында <code>sat</code> емес, <code>on</code> тұр. «Көршілері ұқсас сөздердің мағынасы да ұқсас» деген сөйлем сандармен осылай жазылады.</p>

<div class="stage" id="stageC04" tabindex="0">
  <div class="stage-figure">
<svg id="distHypViz" data-part="" viewBox="0 131 960 391" role="img" aria-label="Қадамдық визуализация: дистрибутивтік гипотеза"><style>
#distHypViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#distHypViz .title { font-size:24px; font-weight:800; fill:#111111; }
#distHypViz .subtitle { font-size:15px; fill:#5E5850; }
#distHypViz .lead { fill:#5E5850; font-size:16px; }
#distHypViz .story { fill:#111111; font-size:18px; }
#distHypViz .bigq { fill:#C30B0A; font-size:22px; }
#distHypViz .tz-red { fill:#C30B0A; }
#distHypViz .tz-grn { fill:#5E8F1A; }
#distHypViz .smallgray { fill:#8a857d; font-size:15px; }
#distHypViz .result-grn { fill:#5E8F1A; font-size:17px; }
#distHypViz .note { fill:#5E5850; font-size:15px; }
#distHypViz .head { fill:#111111; font-size:18px; font-weight:700; }
#distHypViz .boxlabel { fill:#111111; font-size:18px; }
#distHypViz .gbox { fill:none; stroke:#73B222; stroke-width:1.6; }
#distHypViz .hl-bg { fill:#F2F8E8; }
#distHypViz .hl-bar { fill:#73B222; }
#distHypViz .ctx-faded { font-family:'Courier New', monospace; font-size:13px; fill:#b3afa9; }
#distHypViz .blank { font-family:'Courier New', monospace; font-size:18px; fill:#111111; }
#distHypViz .tword { font-family:'Courier New', monospace; font-size:16px; fill:#111111;
text-anchor:end; dominant-baseline:central; }
#distHypViz .tval  { font-family:'Courier New', monospace; font-size:17px; fill:#111111;
text-anchor:middle; dominant-baseline:central; }
#distHypViz .thead { font-family:'Courier New', monospace; font-size:15px; fill:#5E5850;
text-anchor:middle; }
#distHypViz .ann { fill:#8a857d; font-size:14px; }
#distHypViz .grnarrow { stroke:#73B222; stroke-width:3; fill:none; }
#distHypViz .grayarrow { stroke:#8a857d; stroke-width:1.3; fill:none; }
#distHypViz .uline { stroke:#111111; stroke-width:1; }
#distHypViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#distHypViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#distHypViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#distHypViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="dhGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="dhGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="250" class="story"><tspan class="tz-red">tezgüino</tspan> деген сөздің мағынасын білесіз бе?</text>
<text x="180" y="300" class="smallgray">(білмейсіз делік)</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="80" y="186" class="lead">Енді бұл сөз қандай сөйлемдерде кездесетінін көрейік:</text>
<text x="110" y="244" class="story">Үстелде бір бөтелке <tspan class="tz-red">tezgüino</tspan> тұр.</text>
<text x="110" y="282" class="story"><tspan class="tz-red">Tezgüino</tspan> бәріне ұнайды.</text>
<text x="110" y="320" class="story"><tspan class="tz-red">Tezgüino</tspan> ішсе, мас болуға болады.</text>
<text x="110" y="358" class="story">Біз жүгеріден <tspan class="tz-red">tezgüino</tspan> жасаймыз.</text>
<text x="80" y="430" class="story" font-size="20">Енді <tspan class="tz-red">tezgüino</tspan> не екенін болжай аласыз ба?</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="100" y="232" class="story">Үстелде бір бөтелке <tspan class="tz-grn">tezgüino</tspan> тұр.</text>
<text x="100" y="268" class="story"><tspan class="tz-grn">Tezgüino</tspan> бәріне ұнайды.</text>
<text x="100" y="304" class="story"><tspan class="tz-grn">Tezgüino</tspan> ішсе, мас болуға болады.</text>
<text x="100" y="340" class="story">Біз жүгеріден <tspan class="tz-grn">tezgüino</tspan> жасаймыз.</text>
<line x1="470" y1="285" x2="525" y2="285" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="545" y="278" class="result-grn"><tspan class="tz-grn" font-weight="700">tezgüino</tspan> жүгеріден жасалған</text>
<text x="545" y="300" class="result-grn">алкогольді сусынға ұқсайды</text>
<rect x="100" y="430" width="500" height="42" rx="5" class="gbox"></rect>
<text x="120" y="456" class="boxlabel" fill="#5E8F1A">Контекст мағынаны қалпына келтіруге көмектеседі!</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M842,398 Q850,407 858,398" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="820" y2="416" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="880" y2="416" stroke="#7e8a91" stroke-width="2"></line></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="430" y="360" text-anchor="middle" class="bigq">Мұны қалай істедік?</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="100" y="214" class="blank">(1) Үстелде бір бөтелке _______ тұр.</text>
<text x="100" y="258" class="blank">(2) _______ бәріне ұнайды.</text>
<text x="100" y="302" class="blank">(3) _______ ішсе, мас болуға болады.</text>
<text x="100" y="346" class="blank">(4) Біз жүгеріден _______ жасаймыз.</text>
<text x="600" y="250" class="note" font-size="17">Бұл контекстерге тағы</text>
<text x="600" y="276" class="note" font-size="17">қандай сөздер келеді?</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) Үстелде бір бөтелке _______ тұр.</text>
<text x="90" y="180" class="ctx-faded">(2) _______ бәріне ұнайды.</text>
<text x="90" y="202" class="ctx-faded">(3) _______ ішсе, мас болуға болады.</text>
<text x="90" y="224" class="ctx-faded">(4) Біз жүгеріден _______ жасаймыз.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">дауыстап</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">мотор майы</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">тортилья</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><text x="216" y="444" class="tword">шарап</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><line x1="455" y1="291" x2="420" y2="291" class="grayarrow" marker-end="url(#dhGray)"></line>
<text x="462" y="296" class="ann">төрт контекст</text>
<line x1="455" y1="372" x2="418" y2="384" class="grayarrow" marker-end="url(#dhGray)"></line>
<text x="462" y="356" class="ann">әр жол сөздің қай жерде</text>
<text x="462" y="376" class="ann">кездесе алатынын көрсетеді:</text>
<text x="462" y="396" class="ann">1 = келеді, 0 = келмейді</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) Үстелде бір бөтелке _______ тұр.</text>
<text x="90" y="180" class="ctx-faded">(2) _______ бәріне ұнайды.</text>
<text x="90" y="202" class="ctx-faded">(3) _______ ішсе, мас болуға болады.</text>
<text x="90" y="224" class="ctx-faded">(4) Біз жүгеріден _______ жасаймыз.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><rect x="232" y="310" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">дауыстап</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">мотор майы</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">тортилья</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><rect x="232" y="430" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="444" class="tword">шарап</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><text x="560" y="392" class="boxlabel">Бұл жолдар <tspan font-weight="700">бірдей дерлік</tspan></text>
<line x1="560" y1="400" x2="612" y2="400" class="uline"></line>
<text x="560" y="430" class="note">tezgüino = 1 1 1 1, шарап = 1 1 1 0</text>
<text x="560" y="462" class="note">Ал <tspan font-family="'Courier New',monospace">дауыстап</tspan> сөзі = 0 0 0 0: профилі мүлде басқа.</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) Үстелде бір бөтелке _______ тұр.</text>
<text x="90" y="180" class="ctx-faded">(2) _______ бәріне ұнайды.</text>
<text x="90" y="202" class="ctx-faded">(3) _______ ішсе, мас болуға болады.</text>
<text x="90" y="224" class="ctx-faded">(4) Біз жүгеріден _______ жасаймыз.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><rect x="232" y="310" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">дауыстап</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">мотор майы</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">тортилья</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><rect x="232" y="430" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="444" class="tword">шарап</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><rect x="460" y="294" width="448" height="46" rx="6" class="gbox"></rect>
<text x="478" y="323" class="boxlabel">Бұл <tspan font-weight="700">дистрибутивтік гипотеза</tspan></text>
<line x1="640" y1="340" x2="640" y2="418" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="470" y="432" class="note">жолдар</text>
<line x1="470" y1="439" x2="512" y2="439" class="uline"></line>
<text x="470" y="454" class="note">ұқсас</text>
<line x1="548" y1="444" x2="612" y2="444" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="630" y="432" class="note">сөз мағыналары</text>
<line x1="630" y1="439" x2="700" y2="439" class="uline"></line>
<text x="630" y="454" class="note">да ұқсас</text>
<text x="560" y="492" class="result-grn" font-style="italic">Бұл идея жұмыс істей ме?</text></g>
</g><g data-key="s8" data-only="1">
<g id="scene"><rect x="120" y="232" width="6" height="52" class="hl-bar"></rect>
<rect x="126" y="232" width="714" height="52" class="hl-bg"></rect>
<text x="150" y="264" class="boxlabel"><tspan font-weight="700">Ұқсас контекстердегі</tspan> сөздердің <tspan font-weight="700">мағынасы да ұқсас</tspan> болады.</text>
<text x="150" y="306" class="smallgray">(Harris 1954, Firth 1957)</text>
<text x="120" y="368" class="head">Негізгі идея</text>
<line x1="120" y1="376" x2="208" y2="376" class="uline"></line>
<rect x="120" y="388" width="6" height="40" class="hl-bar"></rect>
<rect x="126" y="388" width="600" height="40" class="hl-bg"></rect>
<text x="150" y="413" class="boxlabel">Сөздің контекстері туралы ақпаратты оның векторына жинау.</text>
<text x="120" y="476" class="note" font-size="16">Мұның жолын әрі қарай талдаймыз: контекст санақтары, PPMI және жіктеу.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Бейтаныс сөз</h4>
      <p>Мүлде жаңа сөз кездескенше сөздердің мағынасы айқын сияқты көрінеді</p><p class="stage-context">Профильдер мен косинустар ортақ корпуста ±2 терезесімен есептелген.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Контекске қараймыз</h4>
      <p>Бір бейтаныс сөз бірнеше түрлі сөйлемде кездеседі</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Мағынасы айқындала бастайды</h4>
      <p>Анықтама болмаса да, көршілеріне қарап мағынаны шамалап табуға болады</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Мұны қайдан білдік?</h4>
      <p>Анықтама болған жоқ, мағына контекстерден шықты</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>Контекстерді үлгілерге айналдырамыз</h4>
      <p>Сөзді алып тастайық: оның орнында басқа қандай сөздер тұра алар еді?</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>Контекстер кестесін құрамыз</h4>
      <p>Әр сөзге белгі қоямыз: контекске келсе 1, келмесе 0</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Ұқсас сөздер ұқсас жолдар береді</h4>
      <p>tezgüino мен «шарап» сөзінің контекст профилі бірдей дерлік</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">8-қадам · сызба</div>
      <h4>Басты қорытынды</h4>
      <p>Егер сөздер бірдей контекстерге келсе, олардың мағынасы ұқсас болуы мүмкін</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">9-қадам · сызба</div>
      <h4>Дистрибутивтік гипотеза</h4>
      <p>Сөздердің қазіргі векторлық көріністері осы идеяға негізделген</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Терезе ені әдістің бірінші баптауы. Тар терезе синтаксисті, кең терезе тақырыпты ұстайды.</p>

<div class="stage" id="stageC05" tabindex="0">
  <div class="stage-figure">
<svg id="cosineViz" data-part="" viewBox="0 102 960 414" role="img" aria-label="Қадамдық сандық мысал: контекст профильдерінің косинусы"><style>
#cosineViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#cosineViz .note { fill:#5E5850; font-size:15px; }
#cosineViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#cosineViz .caption-red { fill:#C30B0A; font-size:15px; }
#cosineViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#cosineViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#cosineViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#cosineViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#cosineViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#cosineViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#cosineViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#cosineViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#cosineViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#cosineViz .cell { fill:#F0F6FC; stroke:#3576C0; stroke-width:1.1; }
#cosineViz .cell-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#cosineViz .cell-off { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">КӨРШІ</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="923" y="174" class="val" text-anchor="start">= 18</text><text x="60" y="234" class="val" text-anchor="start">dog</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">5</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">3</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">3</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">4</text><text x="923" y="234" class="val" text-anchor="start">= 18</text><text x="60" y="294" class="val" text-anchor="start">mat</text><rect x="150" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="293" class="val">1</text><rect x="220" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="293" class="val" fill="#b9b5ae">0</text><rect x="290" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="293" class="val" fill="#b9b5ae">0</text><rect x="360" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="293" class="val" fill="#b9b5ae">0</text><rect x="430" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="293" class="val" fill="#b9b5ae">0</text><rect x="500" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="293" class="val" fill="#b9b5ae">0</text><rect x="570" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="293" class="val" fill="#b9b5ae">0</text><rect x="640" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="293" class="val">3</text><rect x="710" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="293" class="val" fill="#b9b5ae">0</text><rect x="780" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="293" class="val" fill="#b9b5ae">0</text><rect x="850" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="293" class="val">2</text><text x="923" y="294" class="val" text-anchor="start">= 6</text><text x="60" y="360" class="note">Оң жақта жол қосындысы: сөз барлығы неше көрші жинады.</text>
<text x="60" y="392" class="note">cat пен dog-та 18-ден, mat-та небәрі 6, көршісі үш есе аз.</text>
<text x="60" y="436" class="note-em">cat пен dog жолдары екі жерде ғана өзгеше: a-да 4/5, the-де 5/4.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">КӨРШІ</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">dog</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">5</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">3</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">3</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">4</text><text x="60" y="300" class="hdr">КӨБЕЙТІНДІЛЕР</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="182" y="341" class="val">20</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="252" y="341" class="val">9</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="392" y="341" class="val" fill="#b9b5ae">0</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="602" y="341" class="val" fill="#b9b5ae">0</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="672" y="341" class="val">9</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="742" y="341" class="val">9</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="882" y="341" class="val">20</text><rect x="60" y="400" width="840" height="100" rx="12" class="box-grn"></rect>
<text x="88" y="442" class="lbl-b">cat · dog = 20 + 9 + 9 + 9 + 20 = 67</text>
<text x="88" y="478" class="note">a көршісінде 4·5 = 20, ate, on және sat-та 3·3 = 9, the-де 5·4 = 20.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="88" y="182" class="lbl-b">‖cat‖</text>
<text x="88" y="222" class="mono">4² + 3² + 3² + 3² + 5² = 68</text>
<text x="88" y="258" class="mono">√68 = 8,2462</text>
<text x="88" y="298" class="note">dog-та да солай: 25 + 9 + 9 + 9 + 16 = 68</text>
<rect x="500" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="528" y="182" class="lbl-b">‖mat‖</text>
<text x="528" y="222" class="mono">1² + 3² + 2² = 14</text>
<text x="528" y="258" class="mono">√14 = 3,7417</text>
<text x="528" y="298" class="note">‖the‖ = √132 = 11,4891, ең ұзыны</text>
<text x="60" y="380" class="note">Нормаларға бөлмесек, кез келген жиі сөз бәріне «ұқсас» болып шығар еді:</text>
<text x="60" y="412" class="note">оның санақтары жай ғана үлкенірек.</text>
<text x="60" y="456" class="note-em">Косинус профильдің ұзындығына емес, бағытына қарайды.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="60" y="150" width="840" height="140" rx="12" class="box-grn"></rect>
<text x="88" y="196" class="lbl-b">cos(cat, dog) = 67 / (8,2462 · 8,2462) = 67 / 68 = 0,9853</text>
<text x="88" y="240" class="note">Бөлімі дәл 68, өйткені екі норма бірдей: квадраттар қосындысы тең.</text>
<text x="88" y="272" class="note">Мән бірге жақын: профильдердің бағыты бірдей дерлік.</text>
<text x="60" y="340" class="note">cat пен dog-тың көршілері бір, пропорциялары да бірдей дерлік.</text>
<text x="60" y="372" class="note">Екі сөз де артикльден кейін, етістіктен бұрын тұрады, корпус оларды ажыратуға</text>
<text x="60" y="404" class="note">негіз бермейді, тек a мен the үлесі сәл бөлек.</text>
<text x="60" y="456" class="note-em">Әдіс «жануар» немесе «зат есім» деген сөздерді білген жоқ, тек көршілік санақтарын білді.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">КӨРШІ</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">mat</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">1</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="233" class="val" fill="#b9b5ae">0</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="233" class="val" fill="#b9b5ae">0</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">2</text><text x="60" y="300" class="hdr">КӨБЕЙТІНДІЛЕР</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="182" y="341" class="val">4</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="341" class="val" fill="#b9b5ae">0</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="392" y="341" class="val" fill="#b9b5ae">0</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="602" y="341" class="val" fill="#b9b5ae">0</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="672" y="341" class="val">9</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="742" y="341" class="val" fill="#b9b5ae">0</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="882" y="341" class="val">10</text><rect x="60" y="400" width="840" height="100" rx="12" class="box"></rect>
<text x="88" y="442" class="lbl-b">cat · mat = 4 + 9 + 10 = 23 → 23 / (8,2462 · 3,7417) = 0,7454</text>
<text x="88" y="478" class="note">Ортақ көршілер бар: a, on, the, бірақ ate пен sat етістіктері mat қасында мүлде кездеспейді.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">КӨРШІ</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">the</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="233" class="val" fill="#b9b5ae">0</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">6</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="322" y="233" class="val">1</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="392" y="233" class="val">5</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="462" y="233" class="val">4</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="532" y="233" class="val">2</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="602" y="233" class="val">2</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">6</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="812" y="233" class="val">1</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="233" class="val" fill="#b9b5ae">0</text><text x="923" y="234" class="val" text-anchor="start">= 30</text><rect x="60" y="290" width="400" height="120" rx="12" class="box-red"></rect>
<text x="88" y="332" class="lbl-b">cat · the = 45</text>
<text x="88" y="372" class="mono">45 / (8,2462 · 11,4891) = 0,4750</text>
<rect x="500" y="290" width="400" height="120" rx="12" class="box"></rect>
<text x="528" y="332" class="lbl-b">Қайдан шықты</text>
<text x="528" y="372" class="note">the 30 көрші жинады, бұл ең көбі.</text>
<text x="60" y="452" class="caption-red">Жиі сөз бәрінің дерлік қасында тұрады, сондықтан кез келген профильмен ортақ координатасы бар.</text>
<text x="60" y="484" class="note-em">Бұл 5-бөлімде түзеледі: PMI бірге кездесу жиілігін кездейсоқ күтілетін жиілікпен салыстырады.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ЖҰП</text><text x="360" y="160" class="hdr">СКАЛЯР КӨБ.</text><text x="560" y="160" class="hdr">КОСИНУС</text><text x="740" y="160" class="hdr">БАҒАСЫ</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="216" class="val" text-anchor="start">cat–dog</text>
<text x="360" y="216" class="val" text-anchor="start">67</text>
<text x="560" y="216" class="val" text-anchor="start">0,9853</text>
<text x="740" y="216" class="note" fill="#4d7a14">дұрыс</text>
<line x1="90" y1="236" x2="900" y2="236" class="rowline"></line><text x="90" y="272" class="val" text-anchor="start">cat–mat</text>
<text x="360" y="272" class="val" text-anchor="start">23</text>
<text x="560" y="272" class="val" text-anchor="start">0,7454</text>
<text x="740" y="272" class="note" fill="#4d7a14">дұрыс</text>
<line x1="90" y1="292" x2="900" y2="292" class="rowline"></line><text x="90" y="328" class="val" text-anchor="start">cat–the</text>
<text x="360" y="328" class="val" text-anchor="start">45</text>
<text x="560" y="328" class="val" text-anchor="start">0,4750</text>
<text x="740" y="328" class="note" fill="#C30B0A">қоқыс</text>
<line x1="90" y1="348" x2="900" y2="348" class="rowline"></line><text x="90" y="420" class="note">Екінші және үшінші жолға қараңыз: cat–the жұбының скаляр көбейтіндісі</text>
<text x="90" y="452" class="note">cat–mat жұбынан үлкен, жағдайды the-нің ұзын нормасына бөлу ғана түзейді.</text>
<text x="90" y="496" class="note-em">Демек, салмақты соңында емес, матрица ұяшығының өзінде беру керек.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сандық мысал</div>
      <h4>Сөз профилі: 11 санақтан тұратын жол</h4>
      <p>±2 терезесінде әр сөз неше рет көрші болды</p><p class="stage-context">Барлық санақ ортақ корпустың ±2 терезесімен құрылған бірге кездесу матрицасынан алынған.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сандық мысал</div>
      <h4>Профильдерді элементтеп көбейтеміз</h4>
      <p>Нөл емес үлесті тек ортақ көршілер береді</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сандық мысал</div>
      <h4>Векторлардың ұзындығын есептейміз</h4>
      <p>Норма сөздің жиілігі ұқсастық болып көрінбеуі үшін керек</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сандық мысал</div>
      <h4>cat–dog жұбының косинусы</h4>
      <p>67 / (8,2462 · 8,2462) = 0,9853</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сандық мысал</div>
      <h4>Салыстыру үшін cat–mat жұбы</h4>
      <p>Ортақ көршілер азырақ: 0,9853 орнына 0,7454</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сандық мысал</div>
      <h4>Күмәнді cat–the жұбы</h4>
      <p>0,4750: еш ұқсастығы жоқ сөздер үшін тым көп</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сандық мысал</div>
      <h4>Үш жұптың қорытындысы</h4>
      <p>Реті дұрыс, бірақ мәндерді жиілік бұрмалаған</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Терезе ені әдістің бірінші баптауы. Тар терезе синтаксисті, кең терезе тақырыпты ұстайды.</p>

<p>Профильдің пішіні <code>1 × |V|</code>, яғни 50 000 сөзден тұратын нақты сөздікте вектор қайтадан елу мың координаталы болады. One-hot-тан айырмасы: енді онда нөл емес сандар көп және олар сөздің қолданысына байланысты, сондықтан мұндай жолды қысудың мәні бар.</p>

---

## 4-бөлім. Сөз × контекст матрицасы: векторларды жинаудың бірінші тәсілі

<p>Бұл идеяны іске асырудың бірінші тәсілі: нейрожеліні оқытпай, <strong>сөз × контекст</strong> кестесін тікелей құру. Жол мақсатты сөзге, баған ықтимал контекске сәйкес келеді, ал ұяшық олардың арасындағы байланыстың күшін көрсетеді.</p>

<p>Контекст көп болса, жол қайтадан өте ұзын болып шығады. Сондықтан матрицаны құрғаннан кейін оны қысқартылған SVD арқылы <code>D</code> жасырын бағытқа дейін қысуға болады. Нәтижесінде мыңдаған контекст координатасының орнына бірнеше жүз тығыз сан қалады.</p>

<div class="callout-yellow"><strong>Әдістің екі баптауы бар:</strong> (1) нені контекст деп санау керек; (2) ұяшыққа қандай сан жазу керек. PPMI мен LSA дәл осы шешімдерімен ерекшеленеді.</div>

<p>Он бір сөздің профилін бір кестеге жинайық. Жол: мақсатты сөз, баған: контекст, ұяшық: олар неше рет бір терезеде болды. Матрицаның пішіні <code>|V| × |C|</code>, бізде <code>11 × 11</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0</td><td>6</td><td>2</td><td>4</td><td>5</td><td>1</td><td>1</td><td>3</td><td>6</td><td>2</td><td style="color:#b9b5ae">0</td></tr><tr><th>ate</th><td>6</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td></tr><tr><th>bone</th><td>2</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td></tr><tr><th>cat</th><td>4</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">5</td></tr><tr><th>dog</th><td>5</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>4</td></tr><tr><th>fish</th><td>1</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td></tr><tr><th>mat</th><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td></tr><tr><th>on</th><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">3</td><td style="color:#b9b5ae">0</td><td>6</td><td>3</td><td>3</td></tr><tr><th>sat</th><td>6</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td></tr><tr><th>sofa</th><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td></tr><tr><th>the</th><td style="color:#b9b5ae">0</td><td>6</td><td>1</td><td style="background:#F0FAF0;font-weight:700">5</td><td>4</td><td>2</td><td>2</td><td>3</td><td>6</td><td>1</td><td style="color:#b9b5ae">0</td></tr></tbody></table></div>

<p>Матрицада 121 ұяшық бар, оның 63-і нөл, жартысынан көп. Барлық ұяшықтың қосындысы 192: 66 токендік корпус осынша реттелген «сөз, көрші» жұбын берді. Матрица симметриялы, өйткені терезе симметриялы: <code>cat</code> сөзі <code>the</code> сөзінің көршісі болса, керісінше де солай.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Қадам</th><th>Біздегі пішіні</th><th><code>|V| = 50 000</code> болғандағы пішін</th></tr></thead><tbody>
<tr><td>бірге кездесу матрицасы <code>M</code></td><td><code>11 × 11</code> = 121</td><td><code>50 000 × 50 000</code> = 2,5 млрд ұяшық</td></tr>
<tr><td>жіктеу <code>M = U · Σ · Vᵀ</code></td><td><code>11×11</code> · <code>11×11</code> · <code>11×11</code></td><td>тек қысқартылған түрде есептеледі</td></tr>
<tr><td><code>d</code> бағытты қалдырамыз</td><td><code>11 × 3</code> = 33 сан</td><td><code>50 000 × 300</code> = 15 млн</td></tr>
</tbody></table></div>

<p>Яғни бүкіл әдіс екі баптау мен бір қысудан тұрады: ұяшықты немен толтыру, нені контекст деп санау және нәтижені неше бағытқа дейін қысу.</p>

<div class="stage" id="stageC06" tabindex="0">
  <div class="stage-figure">
<svg id="countBasedViz" data-part="" viewBox="0 131 960 405" role="img" aria-label="Қадамдық визуализация: count-based әдістер"><style>
#countBasedViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#countBasedViz .title { font-size:24px; font-weight:800; fill:#111111; }
#countBasedViz .subtitle { font-size:15px; fill:#5E5850; }
#countBasedViz .lead { fill:#5E5850; font-size:16px; }
#countBasedViz .body { fill:#111111; font-size:18px; }
#countBasedViz .note { fill:#5E5850; font-size:15px; }
#countBasedViz .head { fill:#111111; font-size:18px; font-weight:700; }
#countBasedViz .item { fill:#111111; font-size:17px; }
#countBasedViz .hl-bar { fill:#73B222; }
#countBasedViz .hl-bg  { fill:#F2F8E8; }
#countBasedViz .uline  { stroke:#111111; stroke-width:1; }
#countBasedViz .mat   { fill:#ededed; stroke:#cccccc; stroke-width:1; }
#countBasedViz .band  { fill:#DCEFC0; }
#countBasedViz .cross { fill:#9fd06a; }
#countBasedViz .vblock { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#countBasedViz .vstripe { stroke:#73B222; stroke-width:3; }
#countBasedViz .ublock { fill:#dedede; stroke:#aaaaaa; stroke-width:1.2; }
#countBasedViz .ustripe { stroke:#8a857d; stroke-width:3; }
#countBasedViz .sigma { fill:#ffffff; stroke:#9a958d; stroke-width:1.2; }
#countBasedViz .diag  { stroke:#73B222; stroke-width:2.4; }
#countBasedViz .grn { fill:#5E8F1A; }
#countBasedViz .gry { fill:#5E5850; }
#countBasedViz .lblg { fill:#5E8F1A; font-size:15px; text-anchor:middle; }
#countBasedViz .lblk { fill:#5E5850; font-size:15px; text-anchor:middle; }
#countBasedViz .mlabel { font-style:italic; font-size:16px; text-anchor:middle; fill:#111; }
#countBasedViz .approx { font-size:24px; fill:#111; text-anchor:middle; }
#countBasedViz .grnarrow { stroke:#73B222; stroke-width:1.5; fill:none; }
#countBasedViz .gryarrow { stroke:#8a857d; stroke-width:1.3; fill:none; }
#countBasedViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#countBasedViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#countBasedViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#countBasedViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="cbGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="cbGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="226" class="lead">Негізгі идеяны еске түсірейік:</text>
<rect x="100" y="246" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="246" width="660" height="44" class="hl-bg"></rect>
<text x="128" y="274" class="body">Сөздің контекстері туралы ақпаратты оның векторына жинау.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="90" y="186" class="lead">Негізгі идеяны еске түсірейік:</text>
<rect x="100" y="204" width="6" height="42" class="hl-bar"></rect>
<rect x="106" y="204" width="660" height="42" class="hl-bg"></rect>
<text x="128" y="231" class="body">Сөздің контекстері туралы ақпаратты оның векторына жинау.</text>
<text x="90" y="320" class="lead" font-size="17">Count-based әдістер бұл идеяны тура мағынасында қолданады:</text>
<rect x="100" y="344" width="6" height="42" class="hl-bar"></rect>
<rect x="106" y="344" width="700" height="42" class="hl-bg"></rect>
<text x="128" y="371" class="body"><tspan font-weight="700">Қалай:</tspan> векторларды корпус статистикасынан <tspan font-weight="700">тікелей</tspan> толтыру.</text>
<line x1="128" y1="375" x2="172" y2="375" class="uline"></line></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">жолдар</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">дегені</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">сөздер</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">бағандар: ықтимал</text>
<text x="134" y="177" class="lblk">контекстер</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line><text x="600" y="250" class="note">Әр сөзге бір жол беріледі.</text>
<text x="600" y="276" class="note">Әр ықтимал контекске</text>
<text x="600" y="298" class="note">бір баған беріледі.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">жолдар</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">дегені</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">сөздер</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">бағандар: ықтимал</text>
<text x="134" y="177" class="lblk">контекстер</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">әр ұяшық байланыс</text>
<text x="134" y="371" class="lblk">күшін көрсетеді:</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">контекст</tspan></text><text x="260" y="244" class="note">Бір жолды толық оқысақ,</text>
<text x="260" y="266" class="note"><tspan class="grn" font-weight="700">сөз векторы</tspan> шығады: оның</text>
<text x="260" y="288" class="note">барлық контекст бойынша профилі.</text>
<text x="260" y="324" class="note">Бірақ қанша контекст болса,</text>
<text x="260" y="346" class="note">сонша баған бар: вектор өте үлкен,</text>
<text x="260" y="368" class="note">бәрі дерлік нөл: тағы one-hot мәселесі.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">жолдар</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">дегені</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">сөздер</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">бағандар: ықтимал</text>
<text x="134" y="177" class="lblk">контекстер</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">әр ұяшық байланыс</text>
<text x="134" y="371" class="lblk">күшін көрсетеді:</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">контекст</tspan></text>
<text x="216" y="278" class="approx">≈</text>
<!-- V_d : векторы слов -->
<rect x="242" y="205" width="32" height="128" class="vblock"></rect>
<line x1="244" y1="226" x2="272" y2="226" class="vstripe"></line>
<line x1="244" y1="252" x2="272" y2="252" class="vstripe"></line>
<line x1="244" y1="288" x2="272" y2="288" class="vstripe"></line>
<line x1="244" y1="312" x2="272" y2="312" class="vstripe"></line>
<text x="258" y="170" class="lblg">сөз</text>
<text x="258" y="187" class="lblg">векторлары</text>
<line x1="258" y1="192" x2="252" y2="222" class="grnarrow" marker-end="url(#cbGreen)"></line>
<line x1="258" y1="192" x2="258" y2="248" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="258" y="354" class="mlabel">V <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="290" y="278" class="approx" font-size="20">×</text>
<!-- Sigma_d -->
<rect x="306" y="251" width="36" height="36" class="sigma"></rect>
<line x1="307" y1="252" x2="341" y2="286" class="diag"></line>
<text x="324" y="308" class="mlabel">Σ <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="356" y="278" class="approx" font-size="20">×</text>
<!-- U_d^T : контекстные слов -->
<rect x="372" y="251" width="132" height="36" class="ublock"></rect>
<line x1="400" y1="253" x2="400" y2="285" class="ustripe"></line>
<line x1="426" y1="253" x2="426" y2="285" class="ustripe"></line>
<line x1="460" y1="253" x2="460" y2="285" class="ustripe"></line>
<line x1="486" y1="253" x2="486" y2="285" class="ustripe"></line>
<text x="438" y="170" class="lblk">контекст сөздердің</text>
<text x="438" y="187" class="lblk">векторлары</text>
<line x1="438" y1="192" x2="408" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<line x1="438" y1="192" x2="470" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="438" y="308" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="300" y="412" class="lblk" font-size="14">Өлшемді азайтамыз: қысқартылған SVD</text><text x="300" y="448" class="note" text-anchor="middle">Басты <tspan font-weight="700">d</tspan> өлшемді қалдырамыз: қысқа <tspan class="grn" font-weight="700">сөз векторлары</tspan> шығады.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">жолдар</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">дегені</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">сөздер</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">бағандар: ықтимал</text>
<text x="134" y="177" class="lblk">контекстер</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">әр ұяшық байланыс</text>
<text x="134" y="371" class="lblk">күшін көрсетеді:</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">контекст</tspan></text>
<text x="216" y="278" class="approx">≈</text>
<!-- V_d : векторы слов -->
<rect x="242" y="205" width="32" height="128" class="vblock"></rect>
<line x1="244" y1="226" x2="272" y2="226" class="vstripe"></line>
<line x1="244" y1="252" x2="272" y2="252" class="vstripe"></line>
<line x1="244" y1="288" x2="272" y2="288" class="vstripe"></line>
<line x1="244" y1="312" x2="272" y2="312" class="vstripe"></line>
<text x="258" y="170" class="lblg">сөз</text>
<text x="258" y="187" class="lblg">векторлары</text>
<line x1="258" y1="192" x2="252" y2="222" class="grnarrow" marker-end="url(#cbGreen)"></line>
<line x1="258" y1="192" x2="258" y2="248" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="258" y="354" class="mlabel">V <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="290" y="278" class="approx" font-size="20">×</text>
<!-- Sigma_d -->
<rect x="306" y="251" width="36" height="36" class="sigma"></rect>
<line x1="307" y1="252" x2="341" y2="286" class="diag"></line>
<text x="324" y="308" class="mlabel">Σ <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="356" y="278" class="approx" font-size="20">×</text>
<!-- U_d^T : контекстные слов -->
<rect x="372" y="251" width="132" height="36" class="ublock"></rect>
<line x1="400" y1="253" x2="400" y2="285" class="ustripe"></line>
<line x1="426" y1="253" x2="426" y2="285" class="ustripe"></line>
<line x1="460" y1="253" x2="460" y2="285" class="ustripe"></line>
<line x1="486" y1="253" x2="486" y2="285" class="ustripe"></line>
<text x="438" y="170" class="lblk">контекст сөздердің</text>
<text x="438" y="187" class="lblk">векторлары</text>
<line x1="438" y1="192" x2="408" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<line x1="438" y1="192" x2="470" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="438" y="308" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="300" y="412" class="lblk" font-size="14">Өлшемді азайтамыз: қысқартылған SVD</text>
<line x1="540" y1="150" x2="540" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<text x="568" y="206" class="head">Анықтау керек</text>
<line x1="568" y1="214" x2="720" y2="214" class="uline"></line>
<circle cx="576" cy="268" r="2.5" fill="#111"></circle>
<text x="590" y="273" class="item">нені контекст деп санаймыз</text>
<circle cx="576" cy="320" r="2.5" fill="#111"></circle>
<text x="590" y="325" class="item">матрицаның әр ұяшығын</text>
<text x="590" y="350" class="item">қалай бағалаймыз</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Мақсатты еске түсіреміз</h4>
      <p>Дистрибутивтік гипотеза нені сақтау керегін айтып қойды</p><p class="stage-context">Сызба астындағы 11 × 11 матрица нақты, ол ортақ корпуста есептелген.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Count-based әдістер контекстерді тікелей санайды</h4>
      <p>Көріністерді корпус статистикасымен тікелей толтырамыз</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>«Сөз × контекст» матрицасы</h4>
      <p>Жолдар сөздерге, бағандар ықтимал контекстерге сәйкес келеді</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Әр ұяшық = байланыс күші</h4>
      <p>Тұтас жолдың өзі сөз векторы бола алады, әзірге ол өте үлкен әрі сирек</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>Матрицаны SVD арқылы қысамыз</h4>
      <p>Матрицаны жіктейміз: V жолдары қысқа тығыз векторларға айналады</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>Екі шешім қалды</h4>
      <p>Жалпы схема дайын, бірақ екі таңдау қалды</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Шикі санақтар жеткіліксіз: оларға ең мазмұнды сөздер емес, ең жиі сөздер көбірек әсер етеді.</p>

<div class="stage" id="stageC07" tabindex="0">
  <div class="stage-figure">
<svg id="matrixNumViz" data-part="" viewBox="0 117 960 408" role="img" aria-label="Қадамдық сандық мысал: бірге кездесу матрицасы және косинустар матрицасы"><style>
#matrixNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#matrixNumViz .note { fill:#5E5850; font-size:15px; }
#matrixNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#matrixNumViz .caption-red { fill:#C30B0A; font-size:15px; }
#matrixNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#matrixNumViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#matrixNumViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#matrixNumViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#matrixNumViz .cellv { font-family:'Courier New', Courier, monospace; font-size:11px; fill:#111111; text-anchor:middle; }
#matrixNumViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#matrixNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#matrixNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#matrixNumViz .cellbox { stroke:#ffffff; stroke-width:1.1; }
#matrixNumViz .rowline { stroke:#ECE9E0; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="770" y="170" class="val">30</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="770" y="202" class="val">24</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="770" y="234" class="val">6</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="729" y="266" class="cellv">5</text><text x="770" y="266" class="val">18</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="770" y="298" class="val">18</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="770" y="330" class="val">6</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="770" y="362" class="val">6</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="770" y="394" class="val">24</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="770" y="426" class="val">24</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="770" y="458" class="val">6</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><text x="770" y="490" class="val">30</text><text x="770" y="142" class="tick">N(w)</text><text x="60" y="180" class="lbl-b">Жол: сөз</text>
<text x="60" y="208" class="lbl-b">Баған: көрші</text>
<text x="60" y="252" class="note">Оң жақта жол қосындысы:</text>
<text x="60" y="280" class="note">сөз барлығы неше</text>
<text x="60" y="308" class="note">көрші жинады.</text>
<text x="60" y="352" class="note">a мен the-де 30-дан,</text>
<text x="60" y="380" class="note">bone, fish, mat,</text>
<text x="60" y="408" class="note">sofa-да 6-дан.</text>
<text x="60" y="452" class="note-em">Бұл қосындылар бізге</text>
<text x="60" y="480" class="note-em">5-бөлімде N(w) үшін керек.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)" stroke="#C30B0A" stroke-width="2"></rect><text x="729" y="266" class="cellv">5</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)" stroke="#C30B0A" stroke-width="2"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><text x="60" y="200" class="mono">M[cat][the] = 5</text>
<text x="60" y="236" class="mono">M[the][cat] = 5</text>
<text x="60" y="292" class="note">the сөзі cat терезесінде</text>
<text x="60" y="320" class="note">тұрса, cat те the</text>
<text x="60" y="348" class="note">терезесінде тұрады.</text>
<text x="60" y="404" class="note">Терезе симметриясыз болса</text>
<text x="60" y="432" class="note">(тек сол жақ көрші),</text>
<text x="60" y="460" class="note">бұл теңдік бұзылар еді.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="729" y="266" class="cellv">5</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><rect x="50" y="170" width="236" height="130" rx="12" class="box"></rect>
<text x="74" y="212" class="lbl-b">Біздің корпус</text>
<text x="74" y="248" class="mono" style="font-size:14px">121 ұяшық</text>
<text x="74" y="280" class="mono" style="font-size:14px">63 нөл (52 %)</text>
<rect x="50" y="330" width="236" height="150" rx="12" class="box-red"></rect>
<text x="74" y="372" class="lbl-b">|V| = 50 000</text>
<text x="74" y="408" class="mono" style="font-size:14px">2 500 000 000</text>
<text x="74" y="440" class="note">ұяшық, соның толғаны</text>
<text x="74" y="468" class="note">бір пайызға да жетпейді</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="349" y="170" class="cellv">1,00</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="170" class="cellv">0,30</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="170" class="cellv">0,42</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="170" class="cellv">0,47</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="170" class="cellv">0,47</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="170" class="cellv">0,42</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="170" class="cellv">0,21</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="170" class="cellv">0,66</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="170" class="cellv">0,35</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="170" class="cellv">0,21</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="729" y="170" class="cellv">0,98</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="349" y="202" class="cellv">0,30</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="387" y="202" class="cellv">1,00</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="425" y="202" class="cellv">0,46</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="463" y="202" class="cellv">0,63</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="501" y="202" class="cellv">0,63</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="539" y="202" class="cellv">0,46</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="577" y="202" class="cellv">0,46</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="615" y="202" class="cellv">0,55</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="653" y="202" class="cellv">0,77</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="691" y="202" class="cellv">0,46</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="729" y="202" class="cellv">0,30</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="234" class="cellv">0,42</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="234" class="cellv">0,46</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="425" y="234" class="cellv">1,00</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="234" class="cellv">0,71</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="234" class="cellv">0,75</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="539" y="234" class="cellv">0,93</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="577" y="234" class="cellv">0,29</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="234" class="cellv">0,25</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="234" class="cellv">0,43</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="691" y="234" class="cellv">0,36</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="234" class="cellv">0,42</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="266" class="cellv">0,47</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="266" class="cellv">0,63</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="425" y="266" class="cellv">0,71</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="463" y="266" class="cellv">1,00</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="501" y="266" class="cellv">0,99</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="539" y="266" class="cellv">0,75</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="577" y="266" class="cellv">0,75</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="266" class="cellv">0,58</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="266" class="cellv">0,78</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="691" y="266" class="cellv">0,71</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="266" class="cellv">0,47</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="298" class="cellv">0,47</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="298" class="cellv">0,63</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="425" y="298" class="cellv">0,75</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="463" y="298" class="cellv">0,99</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="501" y="298" class="cellv">1,00</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="539" y="298" class="cellv">0,71</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="577" y="298" class="cellv">0,71</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="298" class="cellv">0,58</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="298" class="cellv">0,78</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="691" y="298" class="cellv">0,75</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="298" class="cellv">0,47</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="330" class="cellv">0,42</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="330" class="cellv">0,46</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="425" y="330" class="cellv">0,93</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="330" class="cellv">0,75</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="330" class="cellv">0,71</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="539" y="330" class="cellv">1,00</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="577" y="330" class="cellv">0,36</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="330" class="cellv">0,25</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="330" class="cellv">0,43</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="691" y="330" class="cellv">0,29</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="330" class="cellv">0,42</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="362" class="cellv">0,21</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="362" class="cellv">0,46</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="425" y="362" class="cellv">0,29</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="362" class="cellv">0,75</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="362" class="cellv">0,71</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="539" y="362" class="cellv">0,36</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="577" y="362" class="cellv">1,00</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="362" class="cellv">0,25</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="362" class="cellv">0,86</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="691" y="362" class="cellv">0,93</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="362" class="cellv">0,21</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="349" y="394" class="cellv">0,66</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="387" y="394" class="cellv">0,55</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="425" y="394" class="cellv">0,25</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="463" y="394" class="cellv">0,58</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="501" y="394" class="cellv">0,58</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="539" y="394" class="cellv">0,25</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="577" y="394" class="cellv">0,25</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="615" y="394" class="cellv">1,00</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="653" y="394" class="cellv">0,51</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="691" y="394" class="cellv">0,25</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="729" y="394" class="cellv">0,66</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="349" y="426" class="cellv">0,35</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="387" y="426" class="cellv">0,77</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="425" y="426" class="cellv">0,43</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="463" y="426" class="cellv">0,78</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="501" y="426" class="cellv">0,78</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="539" y="426" class="cellv">0,43</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="577" y="426" class="cellv">0,86</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="615" y="426" class="cellv">0,51</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="653" y="426" class="cellv">1,00</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="691" y="426" class="cellv">0,86</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="729" y="426" class="cellv">0,35</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="458" class="cellv">0,21</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="458" class="cellv">0,46</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="425" y="458" class="cellv">0,36</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="458" class="cellv">0,71</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="458" class="cellv">0,75</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="539" y="458" class="cellv">0,29</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="577" y="458" class="cellv">0,93</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="458" class="cellv">0,25</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="458" class="cellv">0,86</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="691" y="458" class="cellv">1,00</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="458" class="cellv">0,21</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="349" y="490" class="cellv">0,98</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="490" class="cellv">0,30</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="490" class="cellv">0,42</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="490" class="cellv">0,47</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="490" class="cellv">0,47</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="490" class="cellv">0,42</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="490" class="cellv">0,21</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="490" class="cellv">0,66</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="490" class="cellv">0,35</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="490" class="cellv">0,21</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="729" y="490" class="cellv">1,00</text><text x="60" y="190" class="note">Есептеу тәсілі дәл</text>
<text x="60" y="218" class="note">3-бөлімдегідей, бірақ</text>
<text x="60" y="246" class="note">55 жұптың бәріне бірден.</text>
<text x="60" y="300" class="note">Қою ұяшықтар:</text>
<text x="60" y="328" class="note">ұқсас сөздер.</text>
<text x="60" y="382" class="note-em">Ешқандай белгілеу жоқ:</text>
<text x="60" y="410" class="note-em">топтар тек санақтардан</text>
<text x="60" y="438" class="note-em">пайда болды.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ЖҰП</text><text x="380" y="160" class="hdr">КОСИНУС</text><text x="580" y="160" class="hdr">БҰЛ ҚАНДАЙ ТОП</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start" fill="#4d7a14">0,9853</text>
<text x="580" y="212" class="note">жануарлар</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">the–a</text>
<text x="380" y="262" class="val" text-anchor="start" fill="#4d7a14">0,9773</text>
<text x="580" y="262" class="note">артикльдер</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="312" class="val" text-anchor="start" fill="#4d7a14">0,9286</text>
<text x="580" y="312" class="note">жиһаз</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="362" class="val" text-anchor="start" fill="#4d7a14">0,9286</text>
<text x="580" y="362" class="note">тамақ</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">sat–sofa</text>
<text x="380" y="412" class="val" text-anchor="start" fill="#8a857d">0,8571</text>
<text x="580" y="412" class="note">топтары бөлек, бірақ ортақ көршісі on</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="470" class="note">Соңғы жол әдістің шегін көрсетеді: бір жиі сөзбен көршілес болу</text>
<text x="90" y="502" class="note">косинусты 0,9-ға дейін дерлік көтереді, ал sat пен sofa бір топта емес.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="349" y="170" class="cellv">1,00</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="170" class="cellv">0,30</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="170" class="cellv">0,42</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="170" class="cellv">0,47</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="170" class="cellv">0,47</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="170" class="cellv">0,42</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="170" class="cellv">0,21</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="170" class="cellv">0,66</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="170" class="cellv">0,35</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="170" class="cellv">0,21</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="729" y="170" class="cellv">0,98</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="349" y="202" class="cellv">0,30</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="387" y="202" class="cellv">1,00</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="425" y="202" class="cellv">0,46</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="463" y="202" class="cellv">0,63</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="501" y="202" class="cellv">0,63</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="539" y="202" class="cellv">0,46</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="577" y="202" class="cellv">0,46</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="615" y="202" class="cellv">0,55</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="653" y="202" class="cellv">0,77</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="691" y="202" class="cellv">0,46</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="729" y="202" class="cellv">0,30</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="234" class="cellv">0,42</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="234" class="cellv">0,46</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="425" y="234" class="cellv">1,00</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="234" class="cellv">0,71</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="234" class="cellv">0,75</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="539" y="234" class="cellv">0,93</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="577" y="234" class="cellv">0,29</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="234" class="cellv">0,25</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="234" class="cellv">0,43</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="691" y="234" class="cellv">0,36</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="234" class="cellv">0,42</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="266" class="cellv">0,47</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="266" class="cellv">0,63</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="425" y="266" class="cellv">0,71</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="463" y="266" class="cellv">1,00</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="501" y="266" class="cellv">0,99</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="539" y="266" class="cellv">0,75</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="577" y="266" class="cellv">0,75</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="266" class="cellv">0,58</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="266" class="cellv">0,78</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="691" y="266" class="cellv">0,71</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="729" y="266" class="cellv">0,47</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="298" class="cellv">0,47</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="298" class="cellv">0,63</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="425" y="298" class="cellv">0,75</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="463" y="298" class="cellv">0,99</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="501" y="298" class="cellv">1,00</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="539" y="298" class="cellv">0,71</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="577" y="298" class="cellv">0,71</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="298" class="cellv">0,58</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="298" class="cellv">0,78</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="691" y="298" class="cellv">0,75</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="298" class="cellv">0,47</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="330" class="cellv">0,42</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="330" class="cellv">0,46</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="425" y="330" class="cellv">0,93</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="330" class="cellv">0,75</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="330" class="cellv">0,71</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="539" y="330" class="cellv">1,00</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="577" y="330" class="cellv">0,36</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="330" class="cellv">0,25</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="330" class="cellv">0,43</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="691" y="330" class="cellv">0,29</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="330" class="cellv">0,42</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="362" class="cellv">0,21</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="362" class="cellv">0,46</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="425" y="362" class="cellv">0,29</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="362" class="cellv">0,75</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="362" class="cellv">0,71</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="539" y="362" class="cellv">0,36</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="577" y="362" class="cellv">1,00</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="362" class="cellv">0,25</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="362" class="cellv">0,86</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="691" y="362" class="cellv">0,93</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="362" class="cellv">0,21</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="349" y="394" class="cellv">0,66</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="387" y="394" class="cellv">0,55</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="425" y="394" class="cellv">0,25</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="463" y="394" class="cellv">0,58</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="501" y="394" class="cellv">0,58</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="539" y="394" class="cellv">0,25</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="577" y="394" class="cellv">0,25</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="615" y="394" class="cellv">1,00</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="653" y="394" class="cellv">0,51</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="691" y="394" class="cellv">0,25</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="729" y="394" class="cellv">0,66</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="349" y="426" class="cellv">0,35</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="387" y="426" class="cellv">0,77</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="425" y="426" class="cellv">0,43</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="463" y="426" class="cellv">0,78</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="501" y="426" class="cellv">0,78</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="539" y="426" class="cellv">0,43</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="577" y="426" class="cellv">0,86</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="615" y="426" class="cellv">0,51</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="653" y="426" class="cellv">1,00</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="691" y="426" class="cellv">0,86</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="729" y="426" class="cellv">0,35</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="458" class="cellv">0,21</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="458" class="cellv">0,46</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="425" y="458" class="cellv">0,36</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="458" class="cellv">0,71</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="458" class="cellv">0,75</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="539" y="458" class="cellv">0,29</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="577" y="458" class="cellv">0,93</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="458" class="cellv">0,25</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="458" class="cellv">0,86</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="691" y="458" class="cellv">1,00</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="458" class="cellv">0,21</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="349" y="490" class="cellv">0,98</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="490" class="cellv">0,30</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="490" class="cellv">0,42</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="463" y="490" class="cellv">0,47</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="501" y="490" class="cellv">0,47</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)" stroke="#C30B0A" stroke-width="2"></rect><text x="539" y="490" class="cellv">0,42</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)" stroke="#C30B0A" stroke-width="2"></rect><text x="577" y="490" class="cellv">0,21</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="490" class="cellv">0,66</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="490" class="cellv">0,35</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="490" class="cellv">0,21</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="729" y="490" class="cellv">1,00</text><text x="60" y="200" class="caption-red">the сөзінің бәрімен</text>
<text x="60" y="228" class="caption-red">ұқсастығы нөл емес:</text>
<text x="60" y="256" class="mono" style="font-size:13px">the–cat 0,47</text>
<text x="60" y="284" class="mono" style="font-size:13px">the–on&nbsp;&nbsp;0,66</text>
<text x="60" y="340" class="note">Себебі мағынада емес:</text>
<text x="60" y="368" class="note">the сөзі бәрінің</text>
<text x="60" y="396" class="note">қасында тұра береді.</text>
<text x="60" y="450" class="note-em">Демек, ұяшыққа санақты</text>
<text x="60" y="478" class="note-em">емес, байланыс өлшемін</text>
<text x="60" y="506" class="note-em">жазу керек.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сандық мысал</div>
      <h4>Барлық профиль бір кестеде</h4>
      <p>11 жол × 11 баған, барлық ұяшықтың қосындысы 192 жұп</p><p class="stage-context">Екі кесте де ортақ корпуста ±2 терезесімен есептелген; косинустар үтірден кейін екі таңбаға дейін дөңгелектелген.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сандық мысал</div>
      <h4>Матрица симметриялы</h4>
      <p>(cat, the) ұяшығы (the, cat) ұяшығына тең: терезе екі жаққа да қарайды</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сандық мысал</div>
      <h4>Кестенің жартысы нөлдер</h4>
      <p>121 ұяшықтың 63-і бос; нақты сөздікте нөлдердің үлесі одан да жоғары</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сандық мысал</div>
      <h4>Жолдар арасындағы косинустар матрицасы</h4>
      <p>Әр сөз жұбын профильдері бойынша салыстырдық, сонда блоктар көрінді</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сандық мысал</div>
      <h4>Өздігінен не табылды</h4>
      <p>Косинусы 0,9-дан жоғары төрт жұп дайын сөз кластарын құрайды</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сандық мысал</div>
      <h4>Шикі санақтар неге жеткіліксіз</h4>
      <p>the жолында бірде-бір нөл жоқ: жиілік ұқсастық болып көрінеді</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Шикі санақтар жеткіліксіз: оларға ең мазмұнды сөздер емес, ең жиі сөздер көбірек әсер етеді.</p>

---

## 5-бөлім. Co-occurrence және PPMI: байланысты жай жиіліктен бөлеміз

<p>PPMI-де контекст ретінде әдетте терезедегі көрші сөздер алынады. Терезе ±2-ге тең болса, ортаңғы сөздің сол жағынан екі, оң жағынан екі сөз аламыз. Содан кейін бүкіл корпус бойынша әр <code>(word, context)</code> жұбының неше рет бірге кездескенін санаймыз.</p>

<p>Бірақ жай санақ жеткіліксіз. <code>the</code> сөзі өте жиі, сондықтан ол бәрінің дерлік көршісі болады. PMI бақыланған бірге кездесу жиілігін сөздер тәуелсіз болғанда күтілетін жиілікпен салыстырады. Жұп кездейсоқтан жиірек кездессе, PMI оң болады.</p>

<p>
  PMI-ді есептемес бұрын жиі сөздерді реттеудің екі дөрекі тәсілін көрейік. Оларды төрт техникалық есептің тақырыбынан тұратын басқа шағын корпуста көрсетеміз, онда жиі сөздің рөлін <code>for</code> атқарады.
</p>

<div class="stage" id="stage-s10" tabindex="0"><div class="stage-figure"><svg aria-label="Стоп-сөздер: алып тастау немесе шектеу" class="sd" id="s10" role="img" style="max-width:501px;margin:0 auto" viewbox="8 138 464 224">
<style>#s10 { font-family: Helvetica, Arial, sans-serif; } #s10 text { fill: #111111; }</style>
<defs><marker id="s10-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="t0" data-only="1"><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>for</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>1</td><td>...</td><td>2</td></tr><tr><th>for</th><td>1</td><td>1</td><td>1</td><td>0</td><td>...</td><td>0</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>0</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
<g data-key="t1" data-only="1" style=""><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>...</td><td>2</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
<g data-key="t2" data-only="1" style=""><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>for</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>x</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>x</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>x</td><td>...</td><td>2</td></tr><tr><th>for</th><td>x</td><td>x</td><td>x</td><td>x</td><td>...</td><td>x</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>x</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="t0 b1" data-on="t0 b1"><div class="step-kicker">1-қадам, барлығы 3</div><h4>Стоп-сөздер санақтарды үлкейтіп жібереді</h4><div class="slide-points"><p><b>Кейбір (түзетуге болатын) мәселелер</b></p><ul><li>Стоп-сөздер (a, the, for және т. б.) өте жиі → олардың санақтары өте үлкен болады</li></ul></div><p>for бағанында сөздердің бәрінде дерлік бір тұр. Нақты корпуста for, the, a кез келген сөздің қасында кездеседі, сондықтан әр вектордың ұзындығы мен бағытын негізінен солардың бағандары анықтайды.</p></div>
<div class="step-panel" data-focus="t1 b2" data-on="b1 t1 b2"><div class="step-kicker">2-қадам, барлығы 3</div><h4>1-шешім: алып тастау</h4><div class="slide-points"><ul><li>1-шешім: өте жиі сөздерді елемеу</li></ul></div><p>for жолы мен бағаны кестеден жоғалды. Бұл ең дөрекі тәсіл: шумен бірге жиі сөздер бере алатын ақпарат та жоғалады.</p></div>
<div class="step-panel" data-focus="t2 b3" data-on="b1 b2 t2 b3"><div class="step-kicker">3-қадам, барлығы 3</div><h4>2-шешім: жоғарыдан шектеу</h4><div class="slide-points"><ul><li>2-шешім: t шегін қолдану (мысалы, t = 100)</li></ul><div class="math-display" data-tex="X_{ij} = min(count(w_i, c_j), t),"></div><p>мұнда <span class="math-inline" data-tex="w"></span> сөзді, <span class="math-inline" data-tex="c"></span> контексті білдіреді.</p></div><p>for жолы мен бағаны қайтып келді, бірақ мәндері x-ке ауыстырылды: әр санақ <span class="math-inline" data-tex="t"></span> шегімен қиылады. Жиі сөз қалады, тек басқаларын басып кетпейді.</p></div>
</div>
</div>

<p>
  Екі тәсіл де жұмыс істейді, бірақ дөрекі: сөз тұтас алынып тасталады немесе <span class="math-inline" data-tex="t"></span> шегі қолмен қойылады. PMI дәлірек: ол әр ұяшықты кездейсоқ күтілетін кездесу санымен салыстырады.
</p>

<div class="notation-ledger"><div class="notation-card"><strong>PMI</strong><div class="eq">PMI(w,c) = log₂( P(w,c) / (P(w)·P(c)) )</div><p>Оң сан «кездейсоқ күтілгеннен жиірек бірге кездеседі» дегенді білдіреді.</p></div><div class="notation-card"><strong>PPMI</strong><div class="eq">PPMI(w,c) = max(0, PMI(w,c))</div><p>Теріс мәндерді нөлге айналдырамыз: бізге байланыстың оң сигналы маңызды.</p></div></div>

<p>Өз сандарымызды қояйық. Жұптардың жалпы саны <code>N = 192</code>, жол қосындылары <code>N(w)</code>, баған қосындылары <code>N(c)</code> береді. Ықтималдықтарды үлес ретінде бағалаймыз: <code>P(w, c) = N(w, c) / N</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>1,093</td><td>0,508</td><td>0,830</td><td>0,093</td><td>0,093</td><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>1,093</td><td style="color:#b9b5ae">0,000</td></tr><tr><th>ate</th><td>0,678</td><td style="color:#b9b5ae">0,000</td><td>2,000</td><td>0,415</td><td>0,415</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,678</td></tr><tr><th>bone</th><td>1,093</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,093</td></tr><tr><th>cat</th><td>0,508</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="background:#F0FAF0;font-weight:700">0,830</td></tr><tr><th>dog</th><td>0,830</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td>0,508</td></tr><tr><th>fish</th><td>0,093</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>1,093</td></tr><tr><th>mat</th><td>0,093</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="background:#F0FAF0;font-weight:700">2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>1,093</td></tr><tr><th>on</th><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="background:#F0FAF0;font-weight:700">2,000</td><td style="color:#b9b5ae">0,000</td><td>1,000</td><td>2,000</td><td style="color:#b9b5ae">0,000</td></tr><tr><th>sat</th><td>0,678</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>1,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,678</td></tr><tr><th>sofa</th><td>1,093</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,093</td></tr><tr><th>the</th><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>0,093</td><td style="background:#F0FAF0;font-weight:700">0,830</td><td>0,508</td><td>1,093</td><td>1,093</td><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>0,093</td><td style="color:#b9b5ae">0,000</td></tr></tbody></table></div>

<p>Теріс мәндерді қиғаннан кейін 121 ұяшықтың 67-сі нөл болды: матрица сирегірек болды, бірақ қалған әр сан енді жай ғана «бұл жұп жиі» дегенді емес, «бұл жұп кездейсоқтан жиірек кездеседі» дегенді білдіреді.</p>

<div class="stage" id="stageC08" tabindex="0">
  <div class="stage-figure">
<svg id="ppmiViz" data-part="" viewBox="0 85 960 428" role="img" aria-label="Қадамдық визуализация: бірге кездесу санақтары және PPMI"><style>
#ppmiViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#ppmiViz .title { font-size:24px; font-weight:800; fill:#111111; }
#ppmiViz .subtitle { font-size:15px; fill:#5E5850; }
#ppmiViz .lead { fill:#5E5850; font-size:16px; }
#ppmiViz .body { fill:#111111; font-size:18px; }
#ppmiViz .note { fill:#5E5850; font-size:15px; }
#ppmiViz .head { fill:#111111; font-size:18px; }
#ppmiViz .item { fill:#111111; font-size:17px; }
#ppmiViz .formula { fill:#111111; font-size:18px; }
#ppmiViz .caption-red { fill:#C30B0A; font-size:16px; }
#ppmiViz .w { fill:#5E8F1A; }
#ppmiViz .c { fill:#8a857d; }
#ppmiViz .sent { font-family:'Courier New', Courier, monospace; font-size:18px; fill:#111;
text-anchor:middle; dominant-baseline:central; }
#ppmiViz .ctxbox  { fill:#e6e6e6; stroke:none; }
#ppmiViz .tgtbox  { fill:#CDE9A6; stroke:none; }
#ppmiViz .bracket { stroke:#8a857d; stroke-width:1.4; fill:none; }
#ppmiViz .winlbl  { fill:#5E5850; font-size:16px; text-anchor:middle; }
#ppmiViz .ctxlbl  { fill:#8a857d; font-size:16px; text-anchor:middle; }
#ppmiViz .thinarrow { stroke:#8a857d; stroke-width:1.1; fill:none; }
#ppmiViz .hl-bar { fill:#73B222; }
#ppmiViz .hl-bg  { fill:#F2F8E8; }
#ppmiViz .uline  { stroke:#111111; stroke-width:1; }
#ppmiViz .fbar   { stroke:#111111; stroke-width:1.2; }
#ppmiViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#ppmiViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#ppmiViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#ppmiViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="ppGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="196" class="lead">Жалпы схемада екі ашық сұрақ қалған еді:</text>
<rect x="100" y="222" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="222" width="560" height="44" class="hl-bg"></rect>
<text x="128" y="250" class="body">1.&nbsp;&nbsp;Нені <tspan class="c" font-weight="700">контекст</tspan> деп санаймыз?</text>
<rect x="100" y="296" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="296" width="560" height="44" class="hl-bg"></rect>
<text x="128" y="324" class="body">2.&nbsp;&nbsp;Матрицаның әр ұяшығын қалай бағалаймыз?</text>
<text x="90" y="404" class="lead" font-size="17">Келесі қадамдар бір нақты рецепт береді.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl"><tspan class="w">cat</tspan> айналасындағы L=2 терезесі</text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl"><tspan class="w">cat</tspan> сөзінің контекстері</text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">өлшемі L терезедегі</text>
<text x="94" y="409" class="item">көрші сөздер</text><text x="440" y="378" class="note"><tspan class="w" font-weight="700">cat</tspan> үшін L=2 терезесі төрт контекст</text>
<text x="440" y="402" class="note">сөзін береді: cute, grey, playing, in.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl"><tspan class="w">cat</tspan> айналасындағы L=2 терезесі</text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl"><tspan class="w">cat</tspan> сөзінің контекстері</text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">өлшемі L терезедегі</text>
<text x="94" y="409" class="item">көрші сөздер</text>
<text x="440" y="330" class="head">Матрица ұяшығы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><circle cx="450" cy="378" r="2.5" fill="#111"></circle>
<text x="464" y="383" class="formula">N(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = неше рет</text>
<text x="464" y="410" class="note"><tspan class="w" font-weight="700">w сөзі</tspan> <tspan class="c" font-weight="700">c контексінің</tspan> қасында кездесті</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl"><tspan class="w">cat</tspan> айналасындағы L=2 терезесі</text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl"><tspan class="w">cat</tspan> сөзінің контекстері</text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">өлшемі L терезедегі</text>
<text x="94" y="409" class="item">көрші сөздер</text>
<text x="440" y="330" class="head">Матрица ұяшығы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="440" y="378" class="note"><tspan font-family="'Courier New',monospace">the</tspan> сияқты сөз бәрінің дерлік</text>
<text x="440" y="401" class="note">қасында кездеседі, сондықтан жиілігі</text>
<text x="440" y="424" class="note">өте үлкен, бірақ мағына туралы айтпайды.</text>
<text x="440" y="458" class="caption-red">Жай санамай, кездейсоқ күтілетін</text>
<text x="440" y="480" class="caption-red">жиілікпен салыстыру керек.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl"><tspan class="w">cat</tspan> айналасындағы L=2 терезесі</text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl"><tspan class="w">cat</tspan> сөзінің контекстері</text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">өлшемі L терезедегі</text>
<text x="94" y="409" class="item">көрші сөздер</text>
<text x="440" y="330" class="head">Матрица ұяшығы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="450" y="380" class="formula">PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = log</text>
<text x="650" y="364" class="formula" text-anchor="middle">P(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>)</text>
<line x1="600" y1="378" x2="700" y2="378" class="fbar"></line>
<text x="650" y="398" class="formula" text-anchor="middle">P(<tspan class="w">w</tspan>) · P(<tspan class="c">c</tspan>)</text>
<text x="440" y="456" class="caption-red">PMI жұптың кездейсоқтан қанша жиі екенін көрсетеді.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl"><tspan class="w">cat</tspan> айналасындағы L=2 терезесі</text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl"><tspan class="w">cat</tspan> сөзінің контекстері</text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">өлшемі L терезедегі</text>
<text x="94" y="409" class="item">көрші сөздер</text>
<text x="440" y="330" class="head">Матрица ұяшығы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="450" y="372" class="formula">PPMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = max ( 0,&nbsp;PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) )</text>
<text x="450" y="422" class="formula">PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = log</text>
<text x="700" y="406" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) · |(<tspan class="w">w</tspan>,<tspan class="c">c</tspan>)|</text>
<line x1="618" y1="420" x2="782" y2="420" class="fbar"></line>
<text x="700" y="440" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>) · N(<tspan class="c">c</tspan>)</text>
<text x="440" y="472" class="note">Теріс PMI-ді мазмұнсыз деп санаймыз:</text>
<text x="440" y="494" class="note">PPMI оны 0-ге дейін қияды.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Қабылданатын екі шешім</h4>
      <p>Жалпы схемада екі сұрақ қалған еді, енді соларға жауап береміз</p><p class="stage-context">Барлық PMI, косинустар мен сингуляр сандар ортақ корпуста есептелген; N = 192 жұп.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Контекст = көрші сөздер терезесі</h4>
      <p>Сөздің контексі: өлшемі L терезе ішіндегі көршілері</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Ең қарапайым баға: бірге кездесу саны</h4>
      <p>Ұяшық сөздің контекст қасында неше рет кездескенін санайды</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Жай санақтар неге алдайды</h4>
      <p>Жиі сөздер бәрімен дерлік кездеседі және пайдалы сигналды аз береді</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>PMI: кездейсоқтан күшті байланыс</h4>
      <p>w мен c кездейсоқ күтілгеннен қанша жиі бірге кездеседі?</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>PPMI: тек оң сигналды қалдырамыз</h4>
      <p>PMI-ді жиіліктер бойынша есептеп, теріс мәндерді нөлге айналдырамыз</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">PPMI теріс мәндерді қияды: бізге «кездейсоқтан сирек бірге» емес, «кездейсоқтан жиі бірге» деген сигнал керек.</p>

<div class="stage" id="stageC09" tabindex="0">
  <div class="stage-figure">
<svg id="pmiNumViz" data-part="" viewBox="0 124 960 407" role="img" aria-label="Қадамдық сандық мысал: PMI мен PPMI-ді есептеу"><style>
#pmiNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#pmiNumViz .note { fill:#5E5850; font-size:15px; }
#pmiNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#pmiNumViz .caption-red { fill:#C30B0A; font-size:15px; }
#pmiNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#pmiNumViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#pmiNumViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#pmiNumViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#pmiNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#pmiNumViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#pmiNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#pmiNumViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#pmiNumViz .rowline { stroke:#ECE9E0; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="250" rx="12" class="box"></rect>
<text x="86" y="182" class="lbl-b">mat–on жұбы</text><text x="86" y="222" class="mono" style="font-size:15px">N(mat, on) = 3, қатар тұрды</text><text x="86" y="254" class="mono" style="font-size:15px">N(mat) = 6, mat-тың барлық көршісі</text><text x="86" y="286" class="mono" style="font-size:15px">N(on) = 24, on-ның барлық көршісі</text><text x="86" y="318" class="mono" style="font-size:15px">N = 192, корпустағы барлық жұп</text><rect x="500" y="140" width="400" height="250" rx="12" class="box"></rect>
<text x="526" y="182" class="lbl-b">cat–the жұбы</text><text x="526" y="222" class="mono" style="font-size:15px">N(cat, the) = 5, қатар тұрды</text><text x="526" y="254" class="mono" style="font-size:15px">N(cat) = 18</text><text x="526" y="286" class="mono" style="font-size:15px">N(the) = 30</text><text x="526" y="318" class="mono" style="font-size:15px">N = 192</text><text x="60" y="440" class="note">N(w) мен N(c) 4-бөлімдегі матрицаның жол және баған қосындыларына тең.</text>
<text x="60" y="472" class="note-em">Шикі санақ бойынша cat–the жұбы күштірек көрінеді: 3 кездесуге қарсы 5.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="210" rx="12" class="box-grn"></rect>
<text x="86" y="182" class="lbl-b">mat–on</text><text x="86" y="222" class="mono" style="font-size:15px">6 · 24 / 192 = 0,75</text><text x="86" y="254" class="mono" style="font-size:15px">шын мәнінде 3</text><text x="86" y="286" class="mono" style="font-size:15px">бұл 4,0000 есе көп</text><rect x="500" y="140" width="400" height="210" rx="12" class="box-yel"></rect>
<text x="526" y="182" class="lbl-b">cat–the</text><text x="526" y="222" class="mono" style="font-size:15px">18 · 30 / 192 = 2,8125</text><text x="526" y="254" class="mono" style="font-size:15px">шын мәнінде 5</text><text x="526" y="286" class="mono" style="font-size:15px">бұл 1,7778 есе көп</text><text x="60" y="410" class="note">Сөздер неғұрлым жиі болса, күтілетін сан соғұрлым үлкен: the-де ол on-нан үш есеге жуық көп.</text>
<text x="60" y="442" class="note">Сондықтан жиі сөзбен бес кездесу күтілетін нәрсе дерлік, ал сирек сөзбен үш кездесу олай емес.</text>
<text x="60" y="490" class="note-em">Біз өлшегіміз келетіні осы «шын / күтілетін» қатынасы.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="120" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">PMI(w, c) = log₂ [ N(w, c) · N / (N(w) · N(c)) ]</text>
<text x="88" y="228" class="note">логарифм ішінде сол шын санның күтілетін санға қатынасы</text><rect x="60" y="290" width="400" height="170" rx="12" class="box-grn"></rect>
<text x="86" y="332" class="lbl-b">mat–on</text><text x="86" y="372" class="mono" style="font-size:15px">log₂ 4,0000 = 2,0000</text><text x="86" y="404" class="mono" style="font-size:15px">байланыс кездейсоқтан төрт есе күшті</text><rect x="500" y="290" width="400" height="170" rx="12" class="box-yel"></rect>
<text x="526" y="332" class="lbl-b">cat–the</text><text x="526" y="372" class="mono" style="font-size:15px">log₂ 1,7778 = 0,8301</text><text x="526" y="404" class="mono" style="font-size:15px">кездесу көп, бірақ байланыс әлсіз</text><text x="60" y="510" class="note-em">Үш кездесу бес кездесуден екі есе мазмұнды болып шықты: санақтың өзі жеткіліксіз.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="210" rx="12" class="box-red"></rect>
<text x="86" y="182" class="lbl-b">the–on</text><text x="86" y="222" class="mono" style="font-size:15px">30 · 24 / 192 = 3,75 күтілді</text><text x="86" y="254" class="mono" style="font-size:15px">шын мәнінде 3</text><text x="86" y="286" class="mono" style="font-size:15px">log₂ 0,8000 = −0,3219</text><rect x="500" y="140" width="400" height="210" rx="12" class="box"></rect>
<text x="526" y="182" class="lbl-b">Минус нені білдіреді</text><text x="526" y="222" class="note" style="font-size:15px">сөздер кездейсоқтан</text><text x="526" y="254" class="note" style="font-size:15px">сирек қатар тұрады,</text><text x="526" y="286" class="note" style="font-size:15px">бірақ сирек жұпта бұл шу</text><rect x="60" y="390" width="840" height="120" rx="12" class="box-grn"></rect>
<text x="88" y="436" class="lbl-b">PPMI(w, c) = max(0, PMI(w, c))</text>
<text x="88" y="478" class="note">Теріс мәндерді нөлге айналдырамыз: «бұл сөздер бір-бірінен қашады» деп сенімді айту үшін</text>
<text x="88" y="504" class="note">біздікінен әлдеқайда үлкен корпус керек.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ЖҰП</text><text x="330" y="160" class="hdr">САНАҚ</text><text x="500" y="160" class="hdr">PMI</text><text x="660" y="160" class="hdr">PPMI</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">mat–on</text>
<text x="330" y="212" class="val" text-anchor="start">3</text>
<text x="500" y="212" class="val" text-anchor="start">2,0000</text>
<text x="660" y="212" class="val" text-anchor="start">2,0000</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">ate–fish</text>
<text x="330" y="262" class="val" text-anchor="start">3</text>
<text x="500" y="262" class="val" text-anchor="start">2,0000</text>
<text x="660" y="262" class="val" text-anchor="start">2,0000</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">a–bone</text>
<text x="330" y="312" class="val" text-anchor="start">2</text>
<text x="500" y="312" class="val" text-anchor="start">1,0931</text>
<text x="660" y="312" class="val" text-anchor="start">1,0931</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">cat–the</text>
<text x="330" y="362" class="val" text-anchor="start">5</text>
<text x="500" y="362" class="val" text-anchor="start">0,8301</text>
<text x="660" y="362" class="val" text-anchor="start">0,8301</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">the–on</text>
<text x="330" y="412" class="val" text-anchor="start">3</text>
<text x="500" y="412" class="val" text-anchor="start" fill="#C30B0A">−0,3219</text>
<text x="660" y="412" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="472" class="note">Матрицада 121 ұяшықтың 63-і емес, 67-сі нөл болды: төрт ұяшықты қию нөлге айналдырды.</text>
<text x="90" y="504" class="note-em">Алғашқы екі жолға қараңыз: үш кездесу бүкіл матрицадағы ең үлкен мәнді берді.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ЖҰП</text><text x="380" y="160" class="hdr">САНАҚ БОЙЫНША</text><text x="620" y="160" class="hdr">PPMI БОЙЫНША</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start">0,9853</text>
<text x="620" y="212" class="val" text-anchor="start" fill="#4d7a14">0,9292</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="262" class="val" text-anchor="start">0,9286</text>
<text x="620" y="262" class="val" text-anchor="start" fill="#4d7a14">0,8078</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="312" class="val" text-anchor="start">0,9286</text>
<text x="620" y="312" class="val" text-anchor="start" fill="#4d7a14">0,8078</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">cat–the</text>
<text x="380" y="362" class="val" text-anchor="start">0,4750</text>
<text x="620" y="362" class="val" text-anchor="start" fill="#4d7a14">0,2250</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">the–a</text>
<text x="380" y="412" class="val" text-anchor="start">0,9773</text>
<text x="620" y="412" class="val" text-anchor="start" fill="#C30B0A">0,5078</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="480" class="caption-red">Соңғы жол әдістің құнын көрсетеді: артикльдердің мәні де төмендеді.</text>
<text x="90" y="512" class="note">PMI сирек жұптарға қарай ауытқиды, шағын корпуста бұл ең қатты байқалады.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сандық мысал</div>
      <h4>Матрицадан не аламыз</h4>
      <p>Әр сөз жұбына үш сан және жалпы қосынды N = 192</p><p class="stage-context">Барлық санақ ортақ корпустың бірге кездесу матрицасынан алынған; N = 192 жұп.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сандық мысал</div>
      <h4>Кездейсоқ болса, неше кездесу күтілер еді</h4>
      <p>N(w) · N(c) / N: сөздер тәуелсіз болған жағдайдағы баға</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сандық мысал</div>
      <h4>Қатынастың логарифмін PMI деп атайды</h4>
      <p>Логарифм «екі есе жиі» мен «екі есе сирек» симметриялы болуы үшін керек</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сандық мысал</div>
      <h4>Теріс мәндер</h4>
      <p>the–on жұбы күтілгеннен сирек кездеседі</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сандық мысал</div>
      <h4>Матрица қалай өзгерді</h4>
      <p>Нөлдер көбейді, бірақ қалған әр сан енді байланысты білдіреді</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сандық мысал</div>
      <h4>Косинустар қалай өзгерді</h4>
      <p>Ұқсас сөздердің косинусы жоғары күйі қалды, cat–the жұбында екі есе төмендеді</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">PPMI теріс мәндерді қияды: бізге «кездейсоқтан сирек бірге» емес, «кездейсоқтан жиі бірге» деген сигнал керек.</p>

### Қысу: 11 бағаннан 3 бағытқа дейін

<p>
  Салыстырудан бастайық. Түс сегіз битпен кодталған, ал бізге тек төртеуін қалдыруға рұқсат делік. Қайсысын қалдырамыз?
</p>

<div class="stage" id="stage-s17" tabindex="0"><div class="stage-figure"><svg aria-label="Түстермен ұқсас мысал: 8 бит → 4 бит" class="sd" id="s17" role="img" style="max-width:540px;margin:0 auto" viewbox="30 8 500 480"><style>#s17 { font-family: Helvetica, Arial, sans-serif; } #s17 text { fill: #111111; }</style><defs><marker id="s17-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs><rect fill="#CFEBBF" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="42"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="124">very light</text><rect fill="#9FD87F" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="146"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="228">light</text><rect fill="#4E9A33" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="250"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="332">dark</text><rect fill="#24561A" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="354"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="436">very dark</text><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="238" y="26">реңк</text><text fill="#4E7F12" font-size="12.5" font-weight="700" text-anchor="middle" x="432" y="26">түс</text><g data-key="full" data-only="1"><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="388">1</text><text fill="#6B665E" font-size="12.5" font-style="italic" font-weight="400" text-anchor="middle" x="292" y="466">сегіз бит: төрт жасылдың кодтары әртүрлі</text></g><g data-key="fad" data-only="1"><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="76">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="76">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="180">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="180">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="180">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="180">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="180">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="180">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="180">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="180">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="284">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="284">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="284">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="284">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="284">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="284">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="284">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="284">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="388">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="388">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="388">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="388">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="388">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="388">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="388">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="388">1</text><rect fill="#EDF6E3" height="20.150000000000002" rx="10.14" stroke="none" stroke-width="0" width="332.0" x="126.0" y="453.65"></rect><text fill="#4E7F12" font-size="13" font-weight="600" text-anchor="middle" x="292" y="466.65">4 бит қалды: бәрінде 1011, «жасыл»</text></g></svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="full b1" data-on="full b1 b2 b3"><div class="step-kicker">1-қадам, барлығы 2</div><h4>Бір түске сегіз бит</h4><div class="slide-points"><ul><li>Мысал үшін түстер 8 битпен кодталсын</li></ul></div><p>Әр түстің коды екі жартыдан тұрады: сол жақтағы 4 бит реңкті (very light … very dark), оң жақтағы 4 бит green түсінің өзін береді.</p><div class="slide-points"><ul><li>Өте ашық, ашық, қою және өте қою жасылдың көріністері әртүрлі болады</li></ul></div><p>Сегіз биттік кодтарды тұтас салыстырсақ, төрт жасыл бір-бірінен сегіз биттің екеуінде ғана ерекшеленеді: мысалы, соңғы биттері ұқсас ашық жасыл мен ашық қызыл да дәл сондай ерекшеленер еді.</p><div class="slide-points"><ul><li>Ал оларды 4 битке дейін қысу керек болса ше? (<span class="math-inline" data-tex="m \times m"></span> мәнді <span class="math-inline" data-tex="m + m + 1"></span> мәнге дейін қысуға ұқсас)</li></ul></div><p>Бұл сұрақ SVD-ге де қатысты: бізге берілген сандар бюджеті бастапқыдан аз, нені сақтау керегін шешу қажет.</p></div>
<div class="step-panel" data-focus="fad b4" data-on="b1 b2 b3 fad b4 b5"><div class="step-kicker">2-қадам, барлығы 2</div><h4>Маңыздысын қалдырамыз, сонда ұқсастық көрінеді</h4><div class="slide-points"><ul><li>Ең маңызды 4 битті қалдырайық, сонда бұрын (сәл) жасырын болған түстер ұқсастығы айқын көрінеді</li></ul></div><p>Сол жақ жартылары өшті: реңк маңызы аздау деп танылды. Төрт код та бірдей болды: 1011, «жасыл». Сегіз битке шашыраған ұқсастық енді бірден көрінеді.</p><div class="slide-points"><ul><li>SVD осыған ұқсас нәрсеге кепілдік береді (ең маңызды ақпаратты сақтап, сөздердің жасырын ұқсастығын табу)</li></ul></div><p>Бұл мысалдан айырмасы: SVD дайын биттерді таңдамайды, жаңа осьтер құрады. Олар бастапқы бағандардың маңыздылығы бойынша реттелген сызықтық комбинациялары.</p></div>
</div>
</div>

<p>PPMI матрицасын қысқартылған SVD арқылы жіктейміз: <code>PPMI ≈ U<sub>d</sub> · Σ<sub>d</sub> · V<sub>d</sub>ᵀ</code>, ал сөз векторы ретінде <code>U<sub>d</sub> · Σ<sub>d</sub></code> матрицасының пішіні <code>1 × d</code> болатын жолын аламыз. Қадамдап талдайық: үш көбейткіштің пішіндері, сингуляр сандар және қалпына келтіргенде жеке ұяшықтарға не болатыны.</p>

<div class="stage" id="stageC10" tabindex="0">
  <div class="stage-figure">
<svg id="svdViz" data-part="" viewBox="0 117 960 465" role="img" aria-label="Қадамдық визуализация: PPMI матрицасының қысқартылған жіктелуі"><style>
#svdViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#svdViz .title { font-size:24px; font-weight:800; fill:#111111; }
#svdViz .subtitle { font-size:15px; fill:#5E5850; }
#svdViz .note { fill:#5E5850; font-size:15px; }
#svdViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#svdViz .caption-red { fill:#C30B0A; font-size:15px; }
#svdViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#svdViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#svdViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#svdViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#svdViz .cellv { font-family:'Courier New', Courier, monospace; font-size:11px; fill:#111111; text-anchor:middle; }
#svdViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#svdViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#svdViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#svdViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#svdViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#svdViz .blk { fill:#F0F6FC; stroke:#3576C0; stroke-width:1.5; }
#svdViz .blk-off { fill:#FAFAFA; stroke:#D8D4CD; stroke-width:1.2; }
#svdViz .keep { fill:#D6EEB4; stroke:#5A8C1C; stroke-width:1.6; }
#svdViz .drop { fill:#F6DEDE; stroke:#C30B0A; stroke-width:1.2; }
#svdViz .cellbox { stroke:#ffffff; stroke-width:1.1; }
#svdViz .bar { fill:#A9CDEE; stroke:#3576C0; stroke-width:1.2; }
#svdViz .bar-keep { fill:#D6EEB4; stroke:#5A8C1C; stroke-width:1.4; }
#svdViz .bar-zero { fill:#F2F1EE; stroke:#D8D4CD; stroke-width:1.2; }
#svdViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#svdViz .axis { stroke:#5E5850; stroke-width:1.6; }
#svdViz .op { font-size:22px; font-weight:800; fill:#5E5850; text-anchor:middle; }
#svdViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#svdViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#svdViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#svdViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="380" y="142" class="tick">a</text><text x="420" y="142" class="tick">ate</text><text x="460" y="142" class="tick">bon</text><text x="500" y="142" class="tick">cat</text><text x="540" y="142" class="tick">dog</text><text x="580" y="142" class="tick">fis</text><text x="620" y="142" class="tick">mat</text><text x="660" y="142" class="tick">on</text><text x="700" y="142" class="tick">sat</text><text x="740" y="142" class="tick">sof</text><text x="780" y="142" class="tick">the</text><text x="352" y="171" class="tick" text-anchor="end">a</text><rect x="360" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="171" class="cellv" fill="#c9c5be">·</text><rect x="400" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="420" y="171" class="cellv">0,68</text><rect x="440" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="460" y="171" class="cellv">1,09</text><rect x="480" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="500" y="171" class="cellv">0,51</text><rect x="520" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="540" y="171" class="cellv">0,83</text><rect x="560" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="580" y="171" class="cellv">0,09</text><rect x="600" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="620" y="171" class="cellv">0,09</text><rect x="640" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="171" class="cellv" fill="#c9c5be">·</text><rect x="680" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="700" y="171" class="cellv">0,68</text><rect x="720" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="740" y="171" class="cellv">1,09</text><rect x="760" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="171" class="cellv" fill="#c9c5be">·</text><text x="352" y="205" class="tick" text-anchor="end">ate</text><rect x="360" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="380" y="205" class="cellv">0,68</text><rect x="400" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="205" class="cellv" fill="#c9c5be">·</text><rect x="440" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="460" y="205" class="cellv">2,00</text><rect x="480" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="205" class="cellv">0,41</text><rect x="520" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="205" class="cellv">0,41</text><rect x="560" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="580" y="205" class="cellv">2,00</text><rect x="600" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="205" class="cellv" fill="#c9c5be">·</text><rect x="640" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="205" class="cellv" fill="#c9c5be">·</text><rect x="680" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="205" class="cellv" fill="#c9c5be">·</text><rect x="720" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="205" class="cellv" fill="#c9c5be">·</text><rect x="760" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="780" y="205" class="cellv">0,68</text><text x="352" y="239" class="tick" text-anchor="end">bone</text><rect x="360" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="380" y="239" class="cellv">1,09</text><rect x="400" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="420" y="239" class="cellv">2,00</text><rect x="440" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="239" class="cellv" fill="#c9c5be">·</text><rect x="480" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="239" class="cellv" fill="#c9c5be">·</text><rect x="520" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="239" class="cellv" fill="#c9c5be">·</text><rect x="560" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="239" class="cellv" fill="#c9c5be">·</text><rect x="600" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="239" class="cellv" fill="#c9c5be">·</text><rect x="640" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="239" class="cellv" fill="#c9c5be">·</text><rect x="680" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="239" class="cellv" fill="#c9c5be">·</text><rect x="720" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="239" class="cellv" fill="#c9c5be">·</text><rect x="760" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="780" y="239" class="cellv">0,09</text><text x="352" y="273" class="tick" text-anchor="end">cat</text><rect x="360" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="380" y="273" class="cellv">0,51</text><rect x="400" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="420" y="273" class="cellv">0,41</text><rect x="440" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="273" class="cellv" fill="#c9c5be">·</text><rect x="480" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="273" class="cellv" fill="#c9c5be">·</text><rect x="520" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="273" class="cellv" fill="#c9c5be">·</text><rect x="560" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="273" class="cellv" fill="#c9c5be">·</text><rect x="600" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="273" class="cellv" fill="#c9c5be">·</text><rect x="640" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="660" y="273" class="cellv">0,41</text><rect x="680" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="700" y="273" class="cellv">0,41</text><rect x="720" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="273" class="cellv" fill="#c9c5be">·</text><rect x="760" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="780" y="273" class="cellv">0,83</text><text x="352" y="307" class="tick" text-anchor="end">dog</text><rect x="360" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="380" y="307" class="cellv">0,83</text><rect x="400" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="420" y="307" class="cellv">0,41</text><rect x="440" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="307" class="cellv" fill="#c9c5be">·</text><rect x="480" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="307" class="cellv" fill="#c9c5be">·</text><rect x="520" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="307" class="cellv" fill="#c9c5be">·</text><rect x="560" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="307" class="cellv" fill="#c9c5be">·</text><rect x="600" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="307" class="cellv" fill="#c9c5be">·</text><rect x="640" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="660" y="307" class="cellv">0,41</text><rect x="680" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="700" y="307" class="cellv">0,41</text><rect x="720" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="307" class="cellv" fill="#c9c5be">·</text><rect x="760" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="780" y="307" class="cellv">0,51</text><text x="352" y="341" class="tick" text-anchor="end">fish</text><rect x="360" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="380" y="341" class="cellv">0,09</text><rect x="400" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="420" y="341" class="cellv">2,00</text><rect x="440" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="341" class="cellv" fill="#c9c5be">·</text><rect x="480" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="341" class="cellv" fill="#c9c5be">·</text><rect x="520" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="341" class="cellv" fill="#c9c5be">·</text><rect x="560" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="341" class="cellv" fill="#c9c5be">·</text><rect x="600" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="341" class="cellv" fill="#c9c5be">·</text><rect x="640" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="341" class="cellv" fill="#c9c5be">·</text><rect x="680" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="341" class="cellv" fill="#c9c5be">·</text><rect x="720" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="341" class="cellv" fill="#c9c5be">·</text><rect x="760" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="780" y="341" class="cellv">1,09</text><text x="352" y="375" class="tick" text-anchor="end">mat</text><rect x="360" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="380" y="375" class="cellv">0,09</text><rect x="400" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="375" class="cellv" fill="#c9c5be">·</text><rect x="440" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="375" class="cellv" fill="#c9c5be">·</text><rect x="480" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="375" class="cellv" fill="#c9c5be">·</text><rect x="520" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="375" class="cellv" fill="#c9c5be">·</text><rect x="560" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="375" class="cellv" fill="#c9c5be">·</text><rect x="600" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="375" class="cellv" fill="#c9c5be">·</text><rect x="640" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="660" y="375" class="cellv">2,00</text><rect x="680" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="375" class="cellv" fill="#c9c5be">·</text><rect x="720" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="375" class="cellv" fill="#c9c5be">·</text><rect x="760" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="780" y="375" class="cellv">1,09</text><text x="352" y="409" class="tick" text-anchor="end">on</text><rect x="360" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="409" class="cellv" fill="#c9c5be">·</text><rect x="400" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="409" class="cellv" fill="#c9c5be">·</text><rect x="440" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="409" class="cellv" fill="#c9c5be">·</text><rect x="480" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="409" class="cellv">0,41</text><rect x="520" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="409" class="cellv">0,41</text><rect x="560" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="409" class="cellv" fill="#c9c5be">·</text><rect x="600" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="620" y="409" class="cellv">2,00</text><rect x="640" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="409" class="cellv" fill="#c9c5be">·</text><rect x="680" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.53)"></rect><text x="700" y="409" class="cellv">1,00</text><rect x="720" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="740" y="409" class="cellv">2,00</text><rect x="760" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="409" class="cellv" fill="#c9c5be">·</text><text x="352" y="443" class="tick" text-anchor="end">sat</text><rect x="360" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="380" y="443" class="cellv">0,68</text><rect x="400" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="443" class="cellv" fill="#c9c5be">·</text><rect x="440" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="443" class="cellv" fill="#c9c5be">·</text><rect x="480" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="443" class="cellv">0,41</text><rect x="520" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="443" class="cellv">0,41</text><rect x="560" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="443" class="cellv" fill="#c9c5be">·</text><rect x="600" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="443" class="cellv" fill="#c9c5be">·</text><rect x="640" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.53)"></rect><text x="660" y="443" class="cellv">1,00</text><rect x="680" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="443" class="cellv" fill="#c9c5be">·</text><rect x="720" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="443" class="cellv" fill="#c9c5be">·</text><rect x="760" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="780" y="443" class="cellv">0,68</text><text x="352" y="477" class="tick" text-anchor="end">sofa</text><rect x="360" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="380" y="477" class="cellv">1,09</text><rect x="400" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="477" class="cellv" fill="#c9c5be">·</text><rect x="440" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="477" class="cellv" fill="#c9c5be">·</text><rect x="480" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="477" class="cellv" fill="#c9c5be">·</text><rect x="520" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="477" class="cellv" fill="#c9c5be">·</text><rect x="560" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="477" class="cellv" fill="#c9c5be">·</text><rect x="600" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="477" class="cellv" fill="#c9c5be">·</text><rect x="640" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="660" y="477" class="cellv">2,00</text><rect x="680" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="477" class="cellv" fill="#c9c5be">·</text><rect x="720" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="477" class="cellv" fill="#c9c5be">·</text><rect x="760" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="780" y="477" class="cellv">0,09</text><text x="352" y="511" class="tick" text-anchor="end">the</text><rect x="360" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="511" class="cellv" fill="#c9c5be">·</text><rect x="400" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="420" y="511" class="cellv">0,68</text><rect x="440" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="460" y="511" class="cellv">0,09</text><rect x="480" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="500" y="511" class="cellv">0,83</text><rect x="520" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="540" y="511" class="cellv">0,51</text><rect x="560" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="580" y="511" class="cellv">1,09</text><rect x="600" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="620" y="511" class="cellv">1,09</text><rect x="640" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="511" class="cellv" fill="#c9c5be">·</text><rect x="680" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="700" y="511" class="cellv">0,68</text><rect x="720" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="740" y="511" class="cellv">0,09</text><rect x="760" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="511" class="cellv" fill="#c9c5be">·</text><text x="60" y="170" class="lbl-b">Жол: сөз,</text>
<text x="60" y="196" class="lbl-b">баған: контекст</text>
<text x="60" y="240" class="note">Ұяшықтың қоюлығы:</text>
<text x="60" y="266" class="note">PPMI шамасы: 0-ден (сұр)</text>
<text x="60" y="292" class="note">2,00-ге дейін (қою жасыл).</text>
<text x="60" y="336" class="note">Нүкте: нөл, жұп</text>
<text x="60" y="362" class="note">кездейсоқтан жиі</text>
<text x="60" y="388" class="note">кездеспейді.</text>
<text x="60" y="432" class="note-em">Әр сөз он бір санмен</text>
<text x="60" y="458" class="note-em">сипатталған, кестедегі</text>
<text x="60" y="484" class="note-em">сандардың жартысынан көбі</text>
<text x="60" y="510" class="note-em">нөл. Соны қысамыз.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="70" y="200" width="150" height="150" rx="6" class="blk"></rect><text x="145" y="281" class="lbl-b" text-anchor="middle">PPMI</text><text x="145" y="376" class="val">11 × 11</text><rect x="300" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="375" y="281" class="lbl-b" text-anchor="middle">U</text><text x="375" y="376" class="val">11 × 11</text><rect x="500" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="575" y="281" class="lbl-b" text-anchor="middle">Σ</text><text x="575" y="376" class="val">11 × 11</text><rect x="700" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="775" y="281" class="lbl-b" text-anchor="middle">Vᵀ</text><text x="775" y="376" class="val">11 × 11</text><text x="260" y="282" class="op">=</text><text x="475" y="282" class="op">·</text><text x="675" y="282" class="op">·</text><text x="70" y="150" class="note">U: жолдардың жаңа бағыттары, Vᵀ: бағандардікі, Σ: маңыздылық диагоналі.</text>
<rect x="70" y="410" width="380" height="150" rx="12" class="box"></rect>
<text x="96" y="450" class="lbl-b">Әзірге ештеңе ұтқан жоқпыз</text>
<text x="96" y="486" class="note">Бір матрицаның орнына үш 11 × 11:</text>
<text x="96" y="514" class="note">121 санға қарсы 363 сан.</text>
<text x="96" y="542" class="note">Пайдасы 4-қадамда көрінеді.</text>
<rect x="480" y="410" width="420" height="150" rx="12" class="box-yel"></rect>
<text x="506" y="450" class="lbl-b">Матрицамыз симметриялы</text>
<text x="506" y="486" class="note">Сөз бен контекст бір сөздіктен,</text>
<text x="506" y="514" class="note">сондықтан V мен U тек таңбасымен</text>
<text x="506" y="542" class="note">ерекшеленеді: U-ға қарау жеткілікті.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="70" y1="480" x2="900" y2="480" class="axis"></line><rect x="78" y="280" width="60" height="200" rx="4" class="bar"></rect><text x="108" y="270" class="tick">4,190</text><text x="108" y="500" class="tick">1</text><text x="108" y="522" class="tick" fill="#8a857d">33,02</text><rect x="152" y="311.3435329498532" width="60" height="168.65646705014677" rx="4" class="bar"></rect><text x="182" y="301.3435329498532" class="tick">3,533</text><text x="182" y="500" class="tick">2</text><text x="182" y="522" class="tick" fill="#8a857d">56,50</text><rect x="226" y="339.4171420388095" width="60" height="140.5828579611905" rx="4" class="bar"></rect><text x="256" y="329.4171420388095" class="tick">2,945</text><text x="256" y="500" class="tick">3</text><text x="256" y="522" class="tick" fill="#8a857d">72,81</text><rect x="300" y="342.5104422751033" width="60" height="137.48955772489674" rx="4" class="bar"></rect><text x="330" y="332.5104422751033" class="tick">2,880</text><text x="330" y="500" class="tick">4</text><text x="330" y="522" class="tick" fill="#8a857d">88,42</text><rect x="374" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="404" y="400.76353915554813" class="tick">1,450</text><text x="404" y="500" class="tick">5</text><text x="404" y="522" class="tick" fill="#8a857d">92,37</text><rect x="448" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="478" y="400.76353915554813" class="tick">1,450</text><text x="478" y="500" class="tick">6</text><text x="478" y="522" class="tick" fill="#8a857d">96,33</text><rect x="522" y="431.0752559849154" width="60" height="48.924744015084606" rx="4" class="bar"></rect><text x="552" y="421.0752559849154" class="tick">1,025</text><text x="552" y="500" class="tick">7</text><text x="552" y="522" class="tick" fill="#8a857d">98,31</text><rect x="596" y="441.553333174213" width="60" height="38.44666682578705" rx="4" class="bar"></rect><text x="626" y="431.553333174213" class="tick">0,805</text><text x="626" y="500" class="tick">8</text><text x="626" y="522" class="tick" fill="#8a857d">99,53</text><rect x="670" y="456.0412440031506" width="60" height="23.958755996849415" rx="4" class="bar"></rect><text x="700" y="446.0412440031506" class="tick">0,502</text><text x="700" y="500" class="tick">9</text><text x="700" y="522" class="tick" fill="#8a857d">100,00</text><rect x="744" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="774" y="470" class="tick">0,000</text><text x="774" y="500" class="tick">10</text><text x="774" y="522" class="tick" fill="#8a857d">100,00</text><rect x="818" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="848" y="470" class="tick">0,000</text><text x="848" y="500" class="tick">11</text><text x="848" y="522" class="tick" fill="#8a857d">100,00</text><text x="70" y="548" class="note">бағыт нөмірі (жоғарыда сингуляр сан, төменде дисперсияның жинақталған үлесі, %)</text><text x="70" y="150" class="note">Бағыттар маңыздылығы бойынша реттелген. Үлес санның квадратымен есептеледі:</text>
<text x="70" y="180" class="note">4,1897² / (квадраттар қосындысы) = 33,02 %: бірінші бағыттың өзі осыншаны түсіндіреді.</text>
<text x="70" y="212" class="caption-red">Соңғы екі сан нөлге тең: матрицаның рангі 11 емес, 9.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="70" y="200" width="150" height="150" rx="6" class="blk"></rect><text x="145" y="281" class="lbl-b" text-anchor="middle">PPMI</text><text x="145" y="376" class="val">11 × 11</text><rect x="300" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="375" y="281" class="lbl-b" text-anchor="middle">U</text><text x="375" y="376" class="val">11 × 3</text><rect x="500" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="575" y="281" class="lbl-b" text-anchor="middle">Σ</text><text x="575" y="376" class="val">3 × 3</text><rect x="700" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="775" y="281" class="lbl-b" text-anchor="middle">Vᵀ</text><text x="775" y="376" class="val">3 × 11</text><text x="260" y="282" class="op">=</text><text x="475" y="282" class="op">·</text><text x="675" y="282" class="op">·</text><rect x="300" y="200" width="40.90909090909091" height="150" class="keep"></rect><text x="320.45454545454544" y="280" class="val">U₃</text><rect x="500" y="200" width="40.90909090909091" height="40.90909090909091" class="keep"></rect><rect x="700" y="200" width="150" height="40.90909090909091" class="keep"></rect><text x="775" y="225.45454545454544" class="val">V₃ᵀ</text><text x="70" y="150" class="note">Жасылын қалдырып, қалғанын алып тастаймыз.</text>
<rect x="70" y="410" width="380" height="150" rx="12" class="box-grn"></rect>
<text x="96" y="450" class="lbl-b">Сақтау</text>
<text x="96" y="486" class="note">33 + 3 + 33 = 69 сан,</text>
<text x="96" y="514" class="note">бастапқы матрицада 121,</text>
<text x="96" y="542" class="note">бұл |V| небәрі 11 болғанда.</text>
<rect x="480" y="410" width="420" height="150" rx="12" class="box"></rect>
<text x="506" y="450" class="lbl-b">|V| = 50 000 болғанда</text>
<text x="506" y="486" class="note">2,5 млрд ұяшыққа қарсы 15 млн</text>
<text x="506" y="514" class="note">(D = 300): 166,7 есе аз,</text>
<text x="506" y="542" class="note">қысқарту сол үшін керек.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">cat СӨЗІНІҢ U₃ ЖОЛЫ</text><rect x="70" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="138" y="199" class="val">−0,2079</text><rect x="220" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="288" y="199" class="val">0,1571</text><rect x="370" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="438" y="199" class="val">−0,0202</text><text x="70" y="266" class="hdr">СИНГУЛЯР САНДАР Σ₃</text><rect x="70" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="138" y="315" class="val">4,1897</text><rect x="220" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="288" y="315" class="val">3,5331</text><rect x="370" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="438" y="315" class="val">2,9450</text><text x="70" y="382" class="hdr">ЭЛЕМЕНТТЕП КӨБЕЙТУ: cat СӨЗІНІҢ ВЕКТОРЫ</text><rect x="70" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="138" y="431" class="val">−0,8711</text><rect x="220" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="288" y="431" class="val">0,5549</text><rect x="370" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="438" y="431" class="val">−0,0594</text><text x="70" y="486" class="note">−0,2079 · 4,1897 = −0,8711, үш координатаның әрқайсысында осылай.</text>
<text x="70" y="516" class="note">Σ көбейткіші маңызды бағыттың салмағы қосалқысынан үлкен болуы үшін керек.</text>
<text x="70" y="552" class="note-em">1-бөлімдегі E кестесінде дәл осы үш сан тұрған.</text>
<rect x="560" y="150" width="340" height="300" rx="12" class="box"></rect>
<text x="586" y="192" class="lbl-b">Толық формула</text>
<text x="586" y="234" class="mono" style="font-size:14px">E = U₃ · Σ₃</text>
<text x="586" y="272" class="note">пішіні (11 × 3) · (3 × 3) = 11 × 3</text>
<text x="586" y="320" class="note">Бұл матрицаның i-жолы:</text>
<text x="586" y="348" class="note">сөздіктегі i-сөздің векторы.</text>
<text x="586" y="396" class="note">Бағандар енді «контекст» емес,</text>
<text x="586" y="424" class="note">жеке атауы жоқ</text>
<text x="586" y="452" class="note">жасырын бағыттар.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">ҰЯШЫҚ</text>
<text x="300" y="150" class="hdr">PPMI-ДЕ БОЛҒАНЫ</text>
<text x="480" y="150" class="hdr">d = 3-ТЕН КЕЙІН</text>
<text x="700" y="150" class="hdr">НЕ БОЛДЫ</text>
<line x1="70" y1="162" x2="900" y2="162" class="rowline"></line><text x="70" y="202" class="val" text-anchor="start">mat–on</text>
<text x="300" y="202" class="val" text-anchor="start">2,0000</text>
<text x="480" y="202" class="val" text-anchor="start">1,8110</text>
<text x="700" y="202" class="note">сақталды</text>
<line x1="70" y1="218" x2="900" y2="218" class="rowline"></line><text x="70" y="248" class="val" text-anchor="start">cat–the</text>
<text x="300" y="248" class="val" text-anchor="start">0,8301</text>
<text x="480" y="248" class="val" text-anchor="start">0,4431</text>
<text x="700" y="248" class="note">әлсіреді</text>
<line x1="70" y1="264" x2="900" y2="264" class="rowline"></line><text x="70" y="294" class="val" text-anchor="start">cat–sat</text>
<text x="300" y="294" class="val" text-anchor="start">0,4150</text>
<text x="480" y="294" class="val" text-anchor="start">0,0830</text>
<text x="700" y="294" class="note">жоғалды дерлік</text>
<line x1="70" y1="310" x2="900" y2="310" class="rowline"></line><text x="70" y="340" class="val" text-anchor="start">fish–bone</text>
<text x="300" y="340" class="val" text-anchor="start">0,0000</text>
<text x="480" y="340" class="val" text-anchor="start">0,6179</text>
<text x="700" y="340" class="note" fill="#4d7a14">пайда болды</text>
<line x1="70" y1="356" x2="900" y2="356" class="rowline"></line><text x="70" y="386" class="val" text-anchor="start">cat–dog</text>
<text x="300" y="386" class="val" text-anchor="start">0,0000</text>
<text x="480" y="386" class="val" text-anchor="start">0,0952</text>
<text x="700" y="386" class="note" fill="#4d7a14">пайда болды</text>
<line x1="70" y1="402" x2="900" y2="402" class="rowline"></line><rect x="70" y="420" width="830" height="140" rx="12" class="box-grn"></rect>
<text x="96" y="462" class="lbl-b">Соңғы екі жолға қараңыз</text>
<text x="96" y="500" class="note">fish пен bone бір терезеде бірде-бір рет тұрған жоқ, ұяшығы дәл нөл еді.</text>
<text x="96" y="530" class="note">Жіктеу оны ортақ көршілер арқылы 0,6179 етіп қалпына келтірді (екеуі де ate-тен кейін тұрады).</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><rect x="70" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="96" y="182" class="lbl-b">Қалпына келтіру қатесі</text>
<text x="96" y="224" class="mono">‖PPMI − U₃Σ₃V₃ᵀ‖² = 14,4537</text>
<text x="96" y="258" class="mono">‖PPMI‖² = 53,1627</text>
<text x="96" y="296" class="note-em">72,81 % сақталды</text>
<rect x="500" y="140" width="400" height="180" rx="12" class="box-yel"></rect>
<text x="526" y="182" class="lbl-b">Бұл неге шығын емес</text>
<text x="526" y="222" class="note">Сирек кездейсоқ жұптар</text>
<text x="526" y="250" class="note">ерекшеленетін бағыттар алынды.</text>
<text x="526" y="288" class="note">Сөз кластарын ажырататындары қалды.</text><text x="70" y="368" class="hdr">ЖҰП</text>
<text x="330" y="368" class="hdr">cos, PPMI БОЙЫНША (11 сан)</text>
<text x="640" y="368" class="hdr">cos, ВЕКТОР БОЙЫНША (3 сан)</text>
<line x1="70" y1="380" x2="900" y2="380" class="rowline"></line><text x="70" y="412" class="val" text-anchor="start">cat–dog</text>
<text x="330" y="412" class="val" text-anchor="start">0,9292</text>
<text x="640" y="412" class="val" text-anchor="start" fill="#4d7a14" font-weight="700">1,0000</text><text x="70" y="442" class="val" text-anchor="start">fish–bone</text>
<text x="330" y="442" class="val" text-anchor="start">0,8078</text>
<text x="640" y="442" class="val" text-anchor="start" fill="#4d7a14" font-weight="700">1,0000</text><text x="70" y="472" class="val" text-anchor="start">mat–sofa</text>
<text x="330" y="472" class="val" text-anchor="start">0,8078</text>
<text x="640" y="472" class="val" text-anchor="start" fill="#4d7a14" font-weight="700">1,0000</text><text x="70" y="502" class="val" text-anchor="start">cat–mat</text>
<text x="330" y="502" class="val" text-anchor="start">0,6466</text>
<text x="640" y="502" class="val" text-anchor="start">0,8360</text><text x="70" y="532" class="val" text-anchor="start">ate–sat</text>
<text x="330" y="532" class="val" text-anchor="start">0,2760</text>
<text x="640" y="532" class="val" text-anchor="start">0,2625</text><text x="70" y="562" class="val" text-anchor="start">cat–the</text>
<text x="330" y="562" class="val" text-anchor="start">0,2250</text>
<text x="640" y="562" class="val" text-anchor="start">0,3805</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><line x1="70" y1="480" x2="900" y2="480" class="axis"></line><rect x="78" y="280" width="60" height="200" rx="4" class="bar-keep"></rect><text x="108" y="270" class="tick">4,190</text><text x="108" y="500" class="tick">1</text><text x="108" y="522" class="tick" fill="#8a857d">33,02</text><rect x="152" y="311.3435329498532" width="60" height="168.65646705014677" rx="4" class="bar-keep"></rect><text x="182" y="301.3435329498532" class="tick">3,533</text><text x="182" y="500" class="tick">2</text><text x="182" y="522" class="tick" fill="#8a857d">56,50</text><rect x="226" y="339.4171420388095" width="60" height="140.5828579611905" rx="4" class="bar-keep"></rect><text x="256" y="329.4171420388095" class="tick">2,945</text><text x="256" y="500" class="tick">3</text><text x="256" y="522" class="tick" fill="#8a857d">72,81</text><rect x="300" y="342.5104422751033" width="60" height="137.48955772489674" rx="4" class="bar"></rect><text x="330" y="332.5104422751033" class="tick">2,880</text><text x="330" y="500" class="tick">4</text><text x="330" y="522" class="tick" fill="#8a857d">88,42</text><rect x="374" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="404" y="400.76353915554813" class="tick">1,450</text><text x="404" y="500" class="tick">5</text><text x="404" y="522" class="tick" fill="#8a857d">92,37</text><rect x="448" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="478" y="400.76353915554813" class="tick">1,450</text><text x="478" y="500" class="tick">6</text><text x="478" y="522" class="tick" fill="#8a857d">96,33</text><rect x="522" y="431.0752559849154" width="60" height="48.924744015084606" rx="4" class="bar"></rect><text x="552" y="421.0752559849154" class="tick">1,025</text><text x="552" y="500" class="tick">7</text><text x="552" y="522" class="tick" fill="#8a857d">98,31</text><rect x="596" y="441.553333174213" width="60" height="38.44666682578705" rx="4" class="bar"></rect><text x="626" y="431.553333174213" class="tick">0,805</text><text x="626" y="500" class="tick">8</text><text x="626" y="522" class="tick" fill="#8a857d">99,53</text><rect x="670" y="456.0412440031506" width="60" height="23.958755996849415" rx="4" class="bar"></rect><text x="700" y="446.0412440031506" class="tick">0,502</text><text x="700" y="500" class="tick">9</text><text x="700" y="522" class="tick" fill="#8a857d">100,00</text><rect x="744" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="774" y="470" class="tick">0,000</text><text x="774" y="500" class="tick">10</text><text x="774" y="522" class="tick" fill="#8a857d">100,00</text><rect x="818" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="848" y="470" class="tick">0,000</text><text x="848" y="500" class="tick">11</text><text x="848" y="522" class="tick" fill="#8a857d">100,00</text><text x="70" y="548" class="note">бағыт нөмірі (жоғарыда сингуляр сан, төменде дисперсияның жинақталған үлесі, %)</text><text x="70" y="150" class="note">Жасылмен қалдырылған үш бағыт белгіленген: дисперсияның 72,81 %-ы.</text>
<text x="70" y="182" class="note">Төртіншісі тағы 15,61 % қосып, қосындыны 88,42 %-ға жеткізер еді.</text>
<text x="70" y="214" class="caption-red">d тым үлкен болса, санақтардың шуы қайтады, тым кіші болса, әртүрлі сөздер қосылып кетеді.</text></g>
</g><g data-key="s8" data-only="1">
<g id="scene"><rect x="70" y="140" width="830" height="170" rx="12" class="box-red"></rect>
<text x="96" y="182" class="lbl-b">Қысқартқаннан кейінгі бірдей жолдар</text>
<text x="96" y="222" class="mono" style="font-size:14px">cat = dog = (−0,8711;  0,5549; −0,0594)</text>
<text x="96" y="252" class="mono" style="font-size:14px">fish = bone,  mat = sofa,  the = a</text>
<text x="96" y="288" class="note">Олардың косинусы дәл 1,0000: ешқандай айырма қалмады.</text>
<rect x="70" y="350" width="400" height="210" rx="12" class="box"></rect>
<text x="96" y="392" class="lbl-b">Неге бұлай болды</text>
<text x="96" y="430" class="note">Корпус тым біркелкі: cat пен dog</text>
<text x="96" y="458" class="note">қай артикльмен жиірек тұратынымен</text>
<text x="96" y="486" class="note">ғана ерекшеленетін. Бұл айырма</text>
<text x="96" y="514" class="note">түгелімен алып тасталған</text>
<text x="96" y="542" class="note">бағыттарға кетті.</text>
<rect x="500" y="350" width="400" height="210" rx="12" class="box-grn"></rect>
<text x="526" y="392" class="lbl-b">Бұдан не шығады</text>
<text x="526" y="430" class="note">Қай айырманы шу деп</text>
<text x="526" y="458" class="note">санауды қысқарту шешеді.</text>
<text x="526" y="496" class="note">Нақты корпуста мұндай дәл</text>
<text x="526" y="524" class="note">сәйкестік болмайды, бірақ</text>
<text x="526" y="552" class="note">механизм дәл осындай.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Нені жіктейміз</h4>
      <p>11 × 11 PPMI матрицасы: 121 ұяшық, оның 67-сі нөл</p><p class="stage-context">Сингуляр сандар, қалпына келтірілген ұяшықтар, қате және косинустар ортақ корпустың PPMI матрицасында numpy арқылы есептелген.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Үш көбейткішке жіктеу</h4>
      <p>PPMI = U · Σ · Vᵀ: әзірге қысусыз, дәл теңдік</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Сингуляр сандар: әр бағыттың салмағы қанша</h4>
      <p>Алғашқы төртеуі дисперсияның 88,42 %-ын береді, соңғы екеуі нөлге тең</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Үш бағытты қалдырамыз</h4>
      <p>U₃ 11 × 3, Σ₃ 3 × 3, V₃ᵀ 3 × 11: 121 санның орнына 69 жеткілікті</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>Сөз векторы: Σ₃ бойынша созылған U₃ жолы</h4>
      <p>U жолын сингуляр сандарға көбейтіп, сол үш санды аламыз</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>Бастапқы матрица қалай өзгерді</h4>
      <p>U₃ · Σ₃ · V₃ᵀ жуықтау береді: байланыстардың бірі әлсіреді, бірі пайда болды</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Жуықтау қаншалықты дәл</h4>
      <p>72,81 % сақталды, ал жоғалғаны пайдалы болып шықты</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">8-қадам · сызба</div>
      <h4>Бағыттар санын қалай таңдайды</h4>
      <p>Жинақталған дисперсия қисығы қай жерде тік өсуін тоқтататынына қарайды</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">9-қадам · сызба</div>
      <h4>Біздің корпус туралы ескерту</h4>
      <p>d = 3 болғанда кейбір сөздерді ажырату мүмкін болмай қалды</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Жіктеу дәл; нәтиже 4-қадамда бағыттарды алып тастағаннан кейін ғана жуықтауға айналады.</p>

<p>Төменде сол сандар кесте түрінде берілген: оқу кезінде салыстыруға ыңғайлы.</p>

<div class="eq" style="margin:16px 0">4,1897  3,5331  2,9450  2,8802  1,4504  1,4504  1,0249  0,8054  0,5019  0  0</div>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th><code>d</code></th><th>Кесте пішіні</th><th>Дисперсия үлесі</th><th>Қалпына келтіру қатесі</th><th>cos(cat, dog)</th><th>cos(fish, bone)</th><th>cos(ate, sat)</th></tr></thead><tbody>
<tr><td>11 (қысусыз)</td><td><code>11 × 11</code></td><td>100 %</td><td>0</td><td>0,9292</td><td>0,8078</td><td>0,2760</td></tr>
<tr><td>4</td><td><code>11 × 4</code></td><td>88,42 %</td><td>6,1584</td><td>1,0000</td><td>1,0000</td><td>0,3149</td></tr>
<tr><td>3</td><td><code>11 × 3</code></td><td>72,81 %</td><td>14,4537</td><td>1,0000</td><td>1,0000</td><td>0,2625</td></tr>
<tr><td>2</td><td><code>11 × 2</code></td><td>56,50 %</td><td>23,1266</td><td>1,0000</td><td>1,0000</td><td>0,6282</td></tr>
</tbody></table></div>

<p>Бұл мысалда қысу сигналды күшейтеді: <code>fish</code> пен <code>bone</code> бір терезеде бірде-бір рет кездескен жоқ, жолдарының косинусы 0,8078 еді, ал жіктеуден кейін 1,0000 болды. Ортақ көршілер тікелей бірге кездесуден маңыздырақ болып шықты, жіктеу сол үшін жасалады.</p>

### Векторлардың қорытынды кестесі

<p>Міне, 1-бөлімде қолданған <code>11 × 3</code> кестенің өзі. Енді оның қайдан шыққаны көрініп тұр.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th>сөз</th><th>индекс</th><th>d₁</th><th>d₂</th><th>d₃</th></tr></thead><tbody><tr><th>a</th><td>0</td><td>−1,4052</td><td>−0,9765</td><td>0,1186</td></tr><tr><th>ate</th><td>1</td><td>−1,8507</td><td>−0,3529</td><td>1,3248</td></tr><tr><th>bone</th><td>2</td><td>−1,2813</td><td>0,5276</td><td>0,9475</td></tr><tr><th>cat</th><td>3</td><td>−0,8711</td><td>0,5549</td><td>−0,0594</td></tr><tr><th>dog</th><td>4</td><td>−0,8711</td><td>0,5549</td><td>−0,0594</td></tr><tr><th>fish</th><td>5</td><td>−1,2813</td><td>0,5276</td><td>0,9475</td></tr><tr><th>mat</th><td>6</td><td>−1,0857</td><td>1,4859</td><td>−1,0508</td></tr><tr><th>on</th><td>7</td><td>−1,4410</td><td>−2,0457</td><td>−1,6177</td></tr><tr><th>sat</th><td>8</td><td>−0,9714</td><td>0,8235</td><td>−0,5114</td></tr><tr><th>sofa</th><td>9</td><td>−1,0857</td><td>1,4859</td><td>−1,0508</td></tr><tr><th>the</th><td>10</td><td>−1,4052</td><td>−0,9765</td><td>0,1186</td></tr></tbody></table></div>

<div class="callout-red"><strong>Ескерту:</strong> <code>d = 3</code> болғанда <code>cat</code> пен <code>dog</code> жолдары бірдей шықты, <code>fish/bone</code>, <code>mat/sofa</code>, <code>the/a</code> жұптарында да солай болды. Корпус тым симметриялы: бұл сөздерді ажырататын жалғыз айырма алып тасталған компоненттерге кетті. Нақты мәтінде бұлай болмайды, бірақ онда да қай айырманы шу деп санауды қысқарту шешеді.</div>

---

## 6-бөлім. LSA және tf-idf: контекст құжат болғанда

<p>LSA контекстің анықтамасын өзгертеді: енді баған көрші сөзге емес, тұтас құжатқа сәйкес келеді. <strong>Термин × құжат</strong> матрицасы шығады. Жиі көмекші сөздер басым болмауы үшін ұяшықтарды <span class="term">tf-idf</span> мәнімен толтырады.</p>

<p><code>tf</code> «сөз осы құжат ішінде қанша жиі кездеседі?» деген сұраққа, ал <code>idf</code> «бұл сөз бүкіл жинақта қанша сирек?» деген сұраққа жауап береді. Бір ғана құжатта жиі кездесетін сөз үлкен салмақ алады; барлық жерде дерлік бар сөздің салмағы нөлге жақындайды.</p>

<p>Содан кейін қысқартылған SVD құжат координаталарын шағын жасырын кеңістікке қысады. LSA да count-based әдістерге жатады, тек мұнда контекст терезеден әлдеқайда кең.</p>

<p>Контекстің анықтамасын өзгертейік. Баған көрші сөз емес, тұтас бір сөйлем-құжат болсын: сонда матрицаның пішіні <code>|V| × |D|</code>, бізде <code>11 × 12</code>. Ұяшықта сөздің құжатта неше рет кездескені <code>idf</code> салмағымен жазылады.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>10</th><th>11</th><th>12</th><th>df</th><th>idf</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td>6</td><td>0,6931</td></tr><tr><th>ate</th><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>6</td><td>0,6931</td></tr><tr><th>bone</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>1,3863</td></tr><tr><th>cat</th><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr><tr><th>dog</th><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>6</td><td>0,6931</td></tr><tr><th>fish</th><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>3</td><td>1,3863</td></tr><tr><th>mat</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>3</td><td>1,3863</td></tr><tr><th>on</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr><tr><th>sat</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr><tr><th>sofa</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>1,3863</td></tr><tr><th>the</th><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr></tbody></table></div>

<p>Алты құжатта кездесетін сөз <code>idf = ln(12/6) = 0,6931</code>, үш құжатта кездесетін сөз <code>ln(12/3) = 1,3863</code> алады, бұл дәл екі есе көп. Егер сөз он екі құжаттың бәрінде кездессе, салмағы нөл болар еді: <code>ln(12/12) = 0</code>.</p>

<div class="stage" id="stageC11" tabindex="0">
  <div class="stage-figure">
<svg id="lsaViz" data-part="" viewBox="0 90 960 441" role="img" aria-label="Қадамдық визуализация: Latent Semantic Analysis және tf-idf"><style>
#lsaViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#lsaViz .title { font-size:24px; font-weight:800; fill:#111111; }
#lsaViz .subtitle { font-size:15px; fill:#5E5850; }
#lsaViz .lead { fill:#5E5850; font-size:16px; }
#lsaViz .body { fill:#111111; font-size:18px; }
#lsaViz .note { fill:#5E5850; font-size:15px; }
#lsaViz .head { fill:#111111; font-size:18px; }
#lsaViz .item { fill:#111111; font-size:17px; }
#lsaViz .formula { fill:#111111; font-size:18px; }
#lsaViz .w { fill:#5E8F1A; }
#lsaViz .c { fill:#8a857d; }
#lsaViz .grn { fill:#5E8F1A; }
#lsaViz .mat   { fill:#ededed; stroke:#cccccc; stroke-width:1; }
#lsaViz .band  { fill:#DCEFC0; }
#lsaViz .cross { fill:#9fd06a; }
#lsaViz .lblk  { fill:#8a857d; font-size:16px; text-anchor:middle; }
#lsaViz .vblock { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#lsaViz .vstripe { stroke:#73B222; stroke-width:3; }
#lsaViz .ublock { fill:#dedede; stroke:#aaaaaa; stroke-width:1.2; }
#lsaViz .ustripe { stroke:#8a857d; stroke-width:3; }
#lsaViz .sigma { fill:#ffffff; stroke:#9a958d; stroke-width:1.2; }
#lsaViz .diag  { stroke:#73B222; stroke-width:2.4; }
#lsaViz .mlabel { font-style:italic; font-size:16px; text-anchor:middle; fill:#111; }
#lsaViz .approx { font-size:24px; fill:#111; text-anchor:middle; }
#lsaViz .lblg { fill:#5E8F1A; font-size:15px; text-anchor:middle; }
#lsaViz .hl-bar { fill:#73B222; }
#lsaViz .hl-bg  { fill:#F2F8E8; }
#lsaViz .uline  { stroke:#111111; stroke-width:1; }
#lsaViz .fbar   { stroke:#111111; stroke-width:1.2; }
#lsaViz .grnarrow { stroke:#73B222; stroke-width:1.5; fill:none; }
#lsaViz .gryarrow { stroke:#8a857d; stroke-width:1.3; fill:none; }
#lsaViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#lsaViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#lsaViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#lsaViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="lsaGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="lsaGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="190" class="lead">Count-based әдістердің идеясын еске түсірейік:</text>
<rect x="100" y="210" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="210" width="700" height="44" class="hl-bg"></rect>
<text x="128" y="238" class="body">Контекстер туралы ақпаратты статистика арқылы векторларға жазу.</text>
<text x="90" y="312" class="lead" font-size="17">Екі нәрсені таңдау керек: нені контекст деп санау және ұяшықты қалай бағалау.</text>
<rect x="100" y="340" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="340" width="700" height="44" class="hl-bg"></rect>
<text x="128" y="368" class="body">LSA-да контекст: тұтас <tspan class="grn" font-weight="700">құжат</tspan>, ал байланыс бағасы: <tspan class="grn" font-weight="700">tf-idf</tspan>.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">құжаттар</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">сөздер</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">әр ұяшық байланыс</text>
<text x="735" y="344" class="lblk">күшін көрсетеді:</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">құжат</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item"><tspan class="c">D</tspan> жинағындағы <tspan class="c">d</tspan> құжаты</text><text x="60" y="300" class="note">LSA-да шағын терезе жоқ:</text>
<text x="60" y="323" class="note">әр <tspan class="c" font-weight="700">d</tspan> құжаты тұтасымен</text>
<text x="60" y="346" class="note"><tspan class="c" font-weight="700">D</tspan> жинағындағы бір контекст.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">құжаттар</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">сөздер</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">әр ұяшық байланыс</text>
<text x="735" y="344" class="lblk">күшін көрсетеді:</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">құжат</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item"><tspan class="c">D</tspan> жинағындағы <tspan class="c">d</tspan> құжаты</text><text x="60" y="300" class="note">Әр сөзге бір жол, әр құжатқа</text>
<text x="60" y="323" class="note">бір баған. Жол сөздің бүкіл</text>
<text x="60" y="346" class="note">жинақ бойынша профилін көрсетеді.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">құжаттар</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">сөздер</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">әр ұяшық байланыс</text>
<text x="735" y="344" class="lblk">күшін көрсетеді:</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">құжат</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item"><tspan class="c">D</tspan> жинағындағы <tspan class="c">d</tspan> құжаты</text>
<text x="60" y="306" class="head">Матрица ұяшығы</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text><text x="86" y="430" class="note">Құжаттағы <tspan class="w" font-weight="700">сөз жиілігі</tspan> мен</text>
<text x="86" y="453" class="note"><tspan font-weight="700">кері құжат жиілігінің</tspan> көбейтіндісі.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">құжаттар</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">сөздер</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">әр ұяшық байланыс</text>
<text x="735" y="344" class="lblk">күшін көрсетеді:</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">құжат</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item"><tspan class="c">D</tspan> жинағындағы <tspan class="c">d</tspan> құжаты</text>
<text x="60" y="306" class="head">Матрица ұяшығы</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text>
<line x1="300" y1="366" x2="252" y2="402" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="252" y="424" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>)</text>
<text x="252" y="450" class="note" text-anchor="middle">сөз жиілігі</text><text x="60" y="492" class="note"><tspan class="w" font-weight="700">w</tspan> сөзі <tspan class="c" font-weight="700">d</tspan> ішінде неғұрлым жиі кездессе, tf соғұрлым үлкен.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">құжаттар</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">сөздер</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">әр ұяшық байланыс</text>
<text x="735" y="344" class="lblk">күшін көрсетеді:</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">сөз</tspan> бен <tspan fill="#111" font-weight="700">құжат</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item"><tspan class="c">D</tspan> жинағындағы <tspan class="c">d</tspan> құжаты</text>
<text x="60" y="306" class="head">Матрица ұяшығы</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text>
<line x1="300" y1="366" x2="252" y2="402" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="252" y="424" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>)</text>
<text x="252" y="450" class="note" text-anchor="middle">сөз жиілігі</text>
<line x1="452" y1="366" x2="492" y2="400" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="412" y="424" class="formula">log</text>
<text x="510" y="410" class="formula" text-anchor="middle">|<tspan class="c">D</tspan>|</text>
<line x1="446" y1="424" x2="578" y2="424" class="fbar"></line>
<text x="512" y="443" class="formula" text-anchor="middle">|{ <tspan class="c">d</tspan> ∈ <tspan class="c">D</tspan> : <tspan class="w">w</tspan> ∈ <tspan class="c">d</tspan> }|</text>
<text x="512" y="470" class="note" text-anchor="middle">кері құжат жиілігі</text><text x="60" y="512" class="note"><tspan class="w" font-weight="700">w</tspan> сөзі <tspan class="c" font-weight="700">d</tspan> ішінде жиі, ал бүкіл <tspan class="c" font-weight="700">D</tspan> жинағында сирек болса, tf-idf үлкен.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><rect x="120" y="240" width="110" height="110" class="mat"></rect>
<rect x="170" y="240" width="13" height="110" class="band"></rect>
<rect x="120" y="284" width="110" height="13" class="band"></rect>
<rect x="170" y="284" width="13" height="13" class="cross"></rect>
<text x="175" y="370" class="lblk" font-size="14">tf-idf матрицасы</text>
<text x="252" y="302" class="approx">≈</text>
<rect x="278" y="240" width="30" height="110" class="vblock"></rect>
<line x1="280" y1="262" x2="306" y2="262" class="vstripe"></line>
<line x1="280" y1="288" x2="306" y2="288" class="vstripe"></line>
<line x1="280" y1="320" x2="306" y2="320" class="vstripe"></line>
<text x="293" y="212" class="lblg">сөз</text>
<text x="293" y="229" class="lblg">векторлары</text>
<line x1="293" y1="233" x2="293" y2="282" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="293" y="370" class="mlabel">V <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="324" y="302" class="approx" font-size="20">×</text>
<rect x="340" y="280" width="34" height="34" class="sigma"></rect>
<line x1="341" y1="281" x2="373" y2="313" class="diag"></line>
<text x="357" y="334" class="mlabel">Σ <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="390" y="302" class="approx" font-size="20">×</text>
<rect x="406" y="280" width="130" height="34" class="ublock"></rect>
<line x1="434" y1="282" x2="434" y2="312" class="ustripe"></line>
<line x1="462" y1="282" x2="462" y2="312" class="ustripe"></line>
<line x1="496" y1="282" x2="496" y2="312" class="ustripe"></line>
<text x="471" y="246" class="lblk">құжат векторлары</text>
<line x1="471" y1="252" x2="471" y2="278" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="471" y="334" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="120" y="430" class="note">Тек <tspan font-weight="700">d</tspan> басты өлшемді қалдырамыз. Бұл <tspan class="grn" font-weight="700">жасырын</tspan> осьтер мағынаның</text>
<text x="120" y="453" class="note">қысылған кеңістігін береді, Latent Semantic Analysis атауы осыдан шыққан.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>LSA count-based әдістерге жатады</h4>
      <p>Схема сол, бірақ LSA контексті өзінше анықтайды</p><p class="stage-context">11 × 12 кесте, idf салмақтары және сингуляр сандар ортақ корпустың он екі сөйлемі бойынша есептелген.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Контекст = тұтас құжат</h4>
      <p>Сөздің контексі: жинақтағы сол сөз кездесетін құжат</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>«Сөз × құжат» матрицасы</h4>
      <p>Жолдар: сөздер, бағандар: құжаттар; ұяшық олардың байланысын көрсетеді</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Ұяшықтың мәні = tf-idf</h4>
      <p>Баға екі идеяны біріктіреді: сөз қанша жиі және қанша ерекше</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>tf: сөздің құжаттағы жиілігі</h4>
      <p>Сөз нақты бір құжат ішінде неше рет кездеседі</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>idf: сөздің жинақтағы сиректігі</h4>
      <p>Барлық жерде дерлік кездесетін сөздер аз салмақ алады</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Жіктеу: LSA атауындағы «latent» қайдан шыққан</h4>
      <p>Қысқартылған SVD tf-idf матрицасын сөздер мен құжаттардың тығыз векторларына айналдырады</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Термин × құжат және сөз × контекст матрицалары бір тәсілмен құрылады, тек бағанның анықтамасы бөлек.</p>

<div class="stage" id="stageC12" tabindex="0">
  <div class="stage-figure">
<svg id="tfidfViz" data-part="" viewBox="0 122 960 424" role="img" aria-label="Қадамдық сандық мысал: tf-idf және термин × құжат матрицасы"><style>
#tfidfViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#tfidfViz .note { fill:#5E5850; font-size:15px; }
#tfidfViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#tfidfViz .caption-red { fill:#C30B0A; font-size:15px; }
#tfidfViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#tfidfViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#tfidfViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#tfidfViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#tfidfViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#tfidfViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#tfidfViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#tfidfViz .rowline { stroke:#ECE9E0; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="130" rx="12" class="box-grn"></rect>
<text x="88" y="188" class="lbl-b">1-құжат: the cat ate the fish</text>
<text x="88" y="232" class="note">Бес токен, төрт түрлі сөз: the екі рет кездеседі.</text>
<text x="60" y="330" class="note">4-бөлімде матрица бағаны көрші сөз болды, көршілері бірдей сөздер</text>
<text x="60" y="362" class="note">ұқсас шықты. Енді баған құжатқа сәйкес келеді, сондықтан бір сөйлемдерде</text>
<text x="60" y="394" class="note">кездесетін сөздер ұқсас болады.</text>
<text x="60" y="446" class="note-em">Тәсіл сол, тек бағанның анықтамасы өзгереді.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СӨЗ</text><text x="330" y="150" class="hdr">tf, 1-ҚҰЖАТ</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><text x="110" y="410" class="note">Сөздіктің қалған жеті сөзі бұл құжатта кездеспеді, оларда tf = 0.</text>
<text x="110" y="442" class="note">Құжат бағаны: ұзындығы 11 вектор, ондағы сандардың жартысынан көбі нөл.</text>
<text x="110" y="490" class="caption-red">Мәселе 3-бөлімдегідей: tf бойынша the ең маңызды сөз болып көрінеді.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СӨЗ</text><text x="330" y="150" class="hdr">tf, 1-ҚҰЖАТ</text><text x="470" y="150" class="hdr">df</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><text x="110" y="410" class="note">the 12 құжаттың 6-ында, fish тек 3-інде кездеседі.</text>
<text x="110" y="442" class="note">Сөз неғұрлым көп құжатта болса, нақты бір құжат туралы соғұрлым аз айтады.</text>
<text x="110" y="490" class="note-em">12 құжаттың бәрінде бар сөз оларды мүлде ажыратпайды.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СӨЗ</text><text x="330" y="150" class="hdr">tf, 1-ҚҰЖАТ</text><text x="470" y="150" class="hdr">df</text><text x="610" y="150" class="hdr">idf</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><text x="610" y="202" class="val" text-anchor="start">0,6931</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><text x="610" y="250" class="val" text-anchor="start">0,6931</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><text x="610" y="298" class="val" text-anchor="start">0,6931</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><text x="610" y="346" class="val" text-anchor="start">1,3863</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><rect x="110" y="400" width="380" height="130" rx="12" class="box"></rect>
<text x="136" y="442" class="mono">ln(12 / 6) = 0,6931</text>
<text x="136" y="478" class="mono">ln(12 / 3) = 1,3863</text>
<text x="136" y="514" class="mono">ln(12 / 12) = 0</text>
<rect x="520" y="400" width="380" height="130" rx="12" class="box-yel"></rect>
<text x="546" y="442" class="lbl-b">Көбейткіштің мәні</text>
<text x="546" y="480" class="note">Барлық жерде бар сөз</text>
<text x="546" y="512" class="note">автоматты түрде нөл салмақ алады.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СӨЗ</text><text x="330" y="150" class="hdr">tf, 1-ҚҰЖАТ</text><text x="470" y="150" class="hdr">df</text><text x="610" y="150" class="hdr">idf</text><text x="780" y="150" class="hdr">tf · idf</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><text x="610" y="202" class="val" text-anchor="start">0,6931</text><text x="780" y="202" class="val" text-anchor="start" fill="#4d7a14">1,3863</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><text x="610" y="250" class="val" text-anchor="start">0,6931</text><text x="780" y="250" class="val" text-anchor="start" fill="#111">0,6931</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><text x="610" y="298" class="val" text-anchor="start">0,6931</text><text x="780" y="298" class="val" text-anchor="start" fill="#111">0,6931</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><text x="610" y="346" class="val" text-anchor="start">1,3863</text><text x="780" y="346" class="val" text-anchor="start" fill="#4d7a14">1,3863</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><rect x="110" y="400" width="380" height="130" rx="12" class="box"></rect>
<text x="136" y="442" class="lbl-b">the: 2 · 0,6931</text>
<text x="136" y="480" class="note">салмақ құжат ішіндегі</text>
<text x="136" y="512" class="note">қайталаудан жиналды</text>
<rect x="520" y="400" width="380" height="130" rx="12" class="box-grn"></rect>
<text x="546" y="442" class="lbl-b">fish: 1 · 1,3863</text>
<text x="546" y="480" class="note">салмақ бүкіл жинақтағы</text>
<text x="546" y="512" class="note">сиректіктен жиналды</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ЖҰП</text><text x="380" y="160" class="hdr">±2 ТЕРЕЗЕ, PPMI</text><text x="650" y="160" class="hdr">ҚҰЖАТ, LSA-2</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start">0,9292</text>
<text x="650" y="212" class="val" text-anchor="start">1,0000</text>
<line x1="90" y1="228" x2="900" y2="228" class="rowline"></line><text x="90" y="258" class="val" text-anchor="start">ate–sat</text>
<text x="380" y="258" class="val" text-anchor="start">0,2760</text>
<text x="650" y="258" class="val" text-anchor="start">1,0000</text>
<line x1="90" y1="274" x2="900" y2="274" class="rowline"></line><text x="90" y="304" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="304" class="val" text-anchor="start">0,8078</text>
<text x="650" y="304" class="val" text-anchor="start" fill="#C30B0A">0,6012</text>
<line x1="90" y1="320" x2="900" y2="320" class="rowline"></line><text x="90" y="350" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="350" class="val" text-anchor="start">0,8078</text>
<text x="650" y="350" class="val" text-anchor="start" fill="#C30B0A">0,4593</text>
<line x1="90" y1="366" x2="900" y2="366" class="rowline"></line><text x="90" y="396" class="val" text-anchor="start">the–a</text>
<text x="380" y="396" class="val" text-anchor="start">0,5078</text>
<text x="650" y="396" class="val" text-anchor="start" fill="#C30B0A">0,0236</text>
<line x1="90" y1="412" x2="900" y2="412" class="rowline"></line><text x="90" y="448" class="note">ate пен sat құрылысы бірдей сөйлемдерде тұр, құжат контексі оларды біріктірді,</text>
<text x="90" y="480" class="note">ал терезе контексі ажыратты: sat-тан кейін on, ate-тен кейін артикль тұрады.</text>
<text x="90" y="516" class="caption-red">Бес сөздік сөйлемдерде құжат статистикасы терезеден әлсіз: LSA-ға ұзындық керек.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сандық мысал</div>
      <h4>Терезенің орнына құжат</h4>
      <p>Контекст енді корпустың тұтас бір сөйлемі болады</p><p class="stage-context">Сандар ортақ корпустың он екі сөйлемі бойынша есептелген; idf натурал логарифммен алынады.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сандық мысал</div>
      <h4>tf: сөздің құжат ішіндегі жиілігі</h4>
      <p>Қарапайым санақ: сөз дәл осы жерде неше рет кездесті</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сандық мысал</div>
      <h4>df: сөз жалпы неше құжатта кездеседі</h4>
      <p>Бұл бір құжаттың емес, бүкіл жинақтың қасиеті</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сандық мысал</div>
      <h4>idf: сиректіктің салмағы</h4>
      <p>idf = ln(12 / df): сирек сөздің салмағы екі есе үлкен</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сандық мысал</div>
      <h4>Көбейтіп, құжат бағанын аламыз</h4>
      <p>the мен fish бірдей 1,3863 алды, бірақ себептері әртүрлі</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сандық мысал</div>
      <h4>Құжат контексі не береді</h4>
      <p>11 × 12 матрица, жіктеу және ұқсастықтың басқаша түсінігі</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Термин × құжат және сөз × контекст матрицалары бір тәсілмен құрылады, тек бағанның анықтамасы бөлек.</p>

<p>Әрі қарай 5-бөлімдегідей қысқартылған жіктеу жасалады, тек енді <code>11 × 12</code> матрица жіктеледі. Сингуляр сандар: 4,9645, 3,5511, 3,1539, 2,5110, 2,1648, 1,5307, әрі қарай нөлдер, яғни матрицаның рангі 6-ға тең. Екі бағытты қалдырсақ, дисперсияның 61,54 %-ы сақталып, <code>11 × 2</code> кесте шығады.</p>

<div class="callout-red"><strong>Әдіс біздің корпуста неде ақсайды:</strong> бес сөзден тұратын құжаттар тым қысқа. <code>the</code> мен <code>a</code> косинусы 0,0236-ға дейін түсті, өйткені әр сөйлемде артикльдің не біреуі, не екіншісі ғана кездеседі. LSA бір құжатта бір тақырыптың жүздеген сөзі кездесетін ұзын мәтіндерге арналған; қысқа сөйлемдерде 5-бөлімдегі терезе статистикасы айтарлықтай жақсы жұмыс істейді.</div>

---

## 7-бөлім. Мағына геометриясы: king − man + woman ≈ queen

<p>Векторлар есептелгеннен кейін жеке координаталар емес, <strong>сөздердің арасындағы бағыттар</strong> маңызды болады. Егер «ер адам → әйел» қатынасы әр жұпта ұқсас жылжу болып көрінсе, бұл қатынасты арифметикамен көшіруге болады.</p>

<div class="notation-ledger"><div class="notation-card"><strong>Жылжу әдісі</strong><div class="eq">y = x<sub>b</sub> − x<sub>a</sub> + x<sub>c</sub><br/>жауап = argmax<sub>w</sub> cos(x<sub>w</sub>, y)</div><p>Пішіндер: барлық вектор <code>1 × D</code>, іздеу <code>|V| × D</code> кестесі бойынша жүреді, яғни <code>|V|</code> косинус есептеледі.</p></div><div class="notation-card"><strong>Бұл нені білдіреді</strong><div class="eq">king − man + woman ≈ queen</div><p><code>man</code> сөзінен <code>woman</code> сөзіне қарай бағытты алып, оны <code>king</code> сөзіне көшіреміз де, ең жақын векторды іздейміз. Модель монархия туралы ештеңе білмейді, ол корпустағы заңдылықты сақтайды.</p></div></div>

<p>Мұны жеке мысалдармен емес, «a мен b қатынасы c мен ? қатынасындай» түріндегі аналогиялар жинағымен тексереді. 2013 жылы мұндай тексеру алғаш рет 8000 синтаксистік сұрақтан тұратын үлкен жинақта жүргізілді, онда матрицаны жіктеуден шыққан векторлар нейрондық тілдік модельдің векторларымен салыстырылды.</p>

<div class="callout-yellow"><strong>Ескерту:</strong> төмендегі интерактивтегі түрлі түсті «мағына осьтері» оқу иллюстрациясы ғана, ондағы сандар дәл сәйкес келетіндей етіп таңдалған. Нақты көріністе жеке координатаның әдетте түсінікті атауы болмайды, мағына көп өлшемге бөлінген, ал жауап косинус бойынша ең жақын сөз болып қана шығады.</div>

<div class="stage" id="stageC13" tabindex="0">
  <div class="stage-figure">
<svg id="w2vKMWQ" data-part="" viewBox="0 101 960 499" role="img" aria-label="king минус man плюс woman шамамен queen: түсінікті осьтерде"><style>
#w2vKMWQ { background:#fff; font-family:Helvetica, Arial, sans-serif; }
#w2vKMWQ .title { font-size:24px; font-weight:800; fill:#111; }
#w2vKMWQ .subtitle { font-size:15px; fill:#5E5850; }
#w2vKMWQ .body { font-size:16px; fill:#111; }
#w2vKMWQ .note { font-size:14px; fill:#5E5850; }
#w2vKMWQ .small { font-size:13px; fill:#5E5850; }
#w2vKMWQ .wtitle { font-size:17px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .dimlab { font-size:14px; font-weight:700; }
#w2vKMWQ .cellnum { font-size:13px; font-weight:700; fill:#3a352d; }
#w2vKMWQ .track { fill:#f1efe9; }
#w2vKMWQ .op { font-size:26px; font-weight:800; fill:#5E5850; text-anchor:middle; dominant-baseline:middle; }
#w2vKMWQ .eqdim { font-size:15px; font-weight:700; }
#w2vKMWQ .eqnum { font-size:16px; fill:#111; font-family:'Courier New',monospace; }
#w2vKMWQ .eqres { font-size:16px; font-weight:800; font-family:'Courier New',monospace; }
#w2vKMWQ .gloss { font-size:14px; fill:#5E5850; font-style:italic; }
#w2vKMWQ .hl-bar { fill:#73B222; }
#w2vKMWQ .hl-bg  { fill:#F2F8E8; }
#w2vKMWQ .good { fill:#5E8F1A; font-weight:800; }
#w2vKMWQ .foot { fill:#bdb9b2; font-size:12px; }
#w2vKMWQ .pword { font-size:16px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .glabel { font-size:13px; font-weight:700; }
#w2vKMWQ .axisln { stroke:#9a958d; stroke-width:1.3; }
#w2vKMWQ .tick { font-size:11px; fill:#9a958d; }
#w2vKMWQ .pcaArrow { stroke:#bdb9b2; stroke-width:1.2; stroke-dasharray:4,3; fill:none; }
#w2vKMWQ .pcaPt { fill:#C0504D; }
#w2vKMWQ .pcaCountry { font-size:12px; fill:#111; }
#w2vKMWQ .pcaCapital { font-size:12px; fill:#111; }
#w2vKMWQ .axdash { stroke:#d7d2c9; stroke-width:1.2; stroke-dasharray:5,4; }
#w2vKMWQ .vfaint { stroke:#cfccc6; stroke-width:1.5; }
#w2vKMWQ .vop { stroke:#6C3FC5; stroke-width:3.4; }
#w2vKMWQ .vghost { stroke:#6C3FC5; stroke-width:2.2; stroke-dasharray:5,4; opacity:0.4; }
#w2vKMWQ .vmove { stroke:#b9b3aa; stroke-width:1.2; stroke-dasharray:3,3; }
#w2vKMWQ .vadd { stroke:#4C8316; stroke-width:3.4; }
#w2vKMWQ .wdotlab { font-size:13px; font-weight:700; fill:#111; }
#w2vKMWQ .veclab { font-size:14px; font-weight:800; }
#w2vKMWQ .subbtn { fill:#fff; stroke:#1b1d26; stroke-width:1.3; rx:8; cursor:pointer; }
#w2vKMWQ .subbtn-d { fill:#f3f3f3; stroke:#cfccc6; stroke-width:1.3; rx:8; }
#w2vKMWQ .subbtn-t { font-size:14px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .subbtn-t.dim { fill:#cfccc6; }
#w2vKMWQ .subcap { font-size:14px; fill:#5E5850; text-anchor:middle; font-weight:700; }
#w2vKMWQ .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#w2vKMWQ .btn-secondary { fill:#fff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#w2vKMWQ .btn-text { font-size:18px; font-weight:800; fill:#fff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="kmGender" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#3576C0"></path></marker>
<marker id="kmRoyal" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#C0504D"></path></marker>
<marker id="kmPca" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#bdb9b2"></path></marker>
<marker id="kmOp" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#6C3FC5"></path></marker>
<marker id="kmAdd" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#4C8316"></path></marker>
<marker id="kmFaint" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#cfccc6"></path></marker>
<marker id="kmKing" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#2B5F9E"></path></marker>
<marker id="kmMan" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#C29E08"></path></marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="60" y="165" class="dimlab" fill="#7E57C2">Тектілік</text><text x="60" y="211" class="dimlab" fill="#3576C0">Еркектік</text><text x="60" y="257" class="dimlab" fill="#D81B7A">Әйелдік</text><text x="60" y="303" class="dimlab" fill="#8a857d">Жасы</text><text x="400" y="134" class="wtitle" fill="#4C8316">king</text><rect x="360" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="447" y="165" class="cellnum">0.99</text><rect x="360" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="191" width="79.2" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="447" y="211" class="cellnum">0.99</text><rect x="360" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="237" width="4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="447" y="257" class="cellnum">0.05</text><rect x="360" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="283" width="56" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="447" y="303" class="cellnum">0.7</text><text x="660" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="620" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="707" y="165" class="cellnum">0.99</text><rect x="620" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="707" y="211" class="cellnum">0.05</text><rect x="620" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="707" y="257" class="cellnum">0.93</text><rect x="620" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="707" y="303" class="cellnum">0.6</text><text x="60" y="380" class="body">«king» сөзінде тектілік пен еркектік, «queen» сөзінде тектілік пен әйелдік жоғары.</text>
<text x="60" y="408" class="note">Шын мәнінде өлшемдердің атауы жоқ, бірақ бұлай түсіну оңайырақ.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="50" y="165" class="dimlab" fill="#7E57C2">Тектілік</text><text x="50" y="211" class="dimlab" fill="#3576C0">Еркектік</text><text x="50" y="257" class="dimlab" fill="#D81B7A">Әйелдік</text><text x="50" y="303" class="dimlab" fill="#8a857d">Жасы</text><text x="260" y="134" class="wtitle" fill="#111">man</text><rect x="220" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="145" width="1.6" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="307" y="165" class="cellnum">0.02</text><rect x="220" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="191" width="76" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="307" y="211" class="cellnum">0.95</text><rect x="220" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="237" width="8.8" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="307" y="257" class="cellnum">0.11</text><rect x="220" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="307" y="303" class="cellnum">0.6</text><text x="440" y="134" class="wtitle" fill="#111">woman</text><rect x="400" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="145" width="1.6" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="487" y="165" class="cellnum">0.02</text><rect x="400" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="191" width="0.8" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="487" y="211" class="cellnum">0.01</text><rect x="400" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="237" width="79.2" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="487" y="257" class="cellnum">0.99</text><rect x="400" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="283" width="40" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="487" y="303" class="cellnum">0.5</text><text x="620" y="134" class="wtitle" fill="#4C8316">king</text><rect x="580" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="667" y="165" class="cellnum">0.99</text><rect x="580" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="191" width="79.2" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="667" y="211" class="cellnum">0.99</text><rect x="580" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="237" width="4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="667" y="257" class="cellnum">0.05</text><rect x="580" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="283" width="56" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="667" y="303" class="cellnum">0.7</text><text x="800" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="760" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="847" y="165" class="cellnum">0.99</text><rect x="760" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="847" y="211" class="cellnum">0.05</text><rect x="760" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="847" y="257" class="cellnum">0.93</text><rect x="760" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="847" y="303" class="cellnum">0.6</text><text x="50" y="380" class="note">king мен man еркек; queen мен woman әйел; king мен queen текті.</text>
<text x="50" y="406" class="body">Демек, «тектілік» пен «жыныс» бөлек осьтерде жатыр, оларды жеке-жеке өзгертуге болады.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="60" y="170" class="body"><tspan font-weight="800" fill="#4C8316">king</tspan> векторын алып, оған жылжу қолданайық:</text>
<rect x="60" y="200" width="6" height="120" class="hl-bar"></rect><rect x="66" y="200" width="800" height="120" class="hl-bg"></rect>
<text x="86" y="234" class="body">− <tspan font-weight="800">man</tspan> &nbsp;→&nbsp; «еркектікті» аламыз (патшаның тектілігі қалады);</text>
<text x="86" y="268" class="body">+ <tspan font-weight="800">woman</tspan> &nbsp;→&nbsp; «әйелдікті» қосамыз.</text>
<text x="86" y="302" class="note">Күтілетіні: тектілік сақталады, жыныс ауысады → «патшайымға» ұқсас нәрсе шығуы керек.</text>
<text x="60" y="372" class="body" font-weight="800">Мұны әр ось бойынша сандармен тексерейік →</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="60" y="170" class="eqdim" fill="#7E57C2">Тектілік</text><text x="320" y="170" class="eqnum">0.99 − 0.02 + 0.02 =</text><text x="560" y="170" class="eqres" fill="#7E57C2">0.99</text><text x="630" y="170" class="gloss">тектілік сақталады</text><text x="60" y="228" class="eqdim" fill="#3576C0">Еркектік</text><text x="320" y="228" class="eqnum">0.99 − 0.95 + 0.01 =</text><text x="560" y="228" class="eqres" fill="#3576C0">0.05</text><text x="630" y="228" class="gloss">еркектікті алдық</text><text x="60" y="286" class="eqdim" fill="#D81B7A">Әйелдік</text><text x="320" y="286" class="eqnum">0.05 − 0.11 + 0.99 =</text><text x="560" y="286" class="eqres" fill="#D81B7A">0.93</text><text x="630" y="286" class="gloss">әйелдікті қостық</text><text x="60" y="344" class="eqdim" fill="#8a857d">Жасы</text><text x="320" y="344" class="eqnum">0.7 − 0.6 + 0.5 =</text><text x="560" y="344" class="eqres" fill="#8a857d">0.6</text><text x="630" y="344" class="gloss">жасы сол дерлік</text><text x="60" y="408" class="note">Патша мен патшайымның тектілігі бірдей: азайту мен қосу оны өзгертпейді.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="70" y="165" class="dimlab" fill="#7E57C2">Тектілік</text><text x="70" y="211" class="dimlab" fill="#3576C0">Еркектік</text><text x="70" y="257" class="dimlab" fill="#D81B7A">Әйелдік</text><text x="70" y="303" class="dimlab" fill="#8a857d">Жасы</text><text x="420" y="134" class="wtitle" fill="#B07A0B">king − man + woman</text><rect x="380" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="467" y="165" class="cellnum">0.99</text><rect x="380" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="467" y="211" class="cellnum">0.05</text><rect x="380" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="467" y="257" class="cellnum">0.93</text><rect x="380" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="467" y="303" class="cellnum">0.6</text><text x="680" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="640" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="727" y="165" class="cellnum">0.99</text><rect x="640" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="727" y="211" class="cellnum">0.05</text><rect x="640" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="727" y="257" class="cellnum">0.93</text><rect x="640" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="727" y="303" class="cellnum">0.6</text><text x="510" y="134" class="op">≈</text>
<text x="70" y="378" class="body">Әр ұяшық сәйкес келді: 0.99 / 0.05 / 0.93 / 0.6. <tspan class="good">✓</tspan></text>
<text x="70" y="406" class="note">Сондықтан «king − man + woman» үшін мағынасы ең жақын сөз: «queen».</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Осьтердің мағынасы бар деп елестетейік</h4>
      <p>Вектордың әр саны түсінікті бір қасиетке сәйкес келетіндей: тектілік, жыныс, жас</p><p class="stage-context">Соңғы интерактив эмбеддингтерге қолданылған сызықтық амалдар сөздер арасындағы қатынасты неге білдіре алатынын көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Төрт сөз, осьтері бірдей</h4>
      <p>Жолдарды салыстырыңыз: сөздердің несі ұқсас, несі бөлек екені көрінеді</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Идея: «еркекті» алып, «әйелді» қосу</h4>
      <p>king − man + woman: не шығуы керек?</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Әр ось бойынша есептейміз</h4>
      <p>Бір амал тектілік, жыныс және жас үшін бөлек орындалады</p><div class="worked-example"><div class="worked-label">Сандық мысал · интерактивтің оқу координаталарындағы арифметика</div><div class="worked-grid"><div class="worked-cell"><span>Векторлар</span><div class="eq">king = [0.99, 0.99, 0.05, 0.70]<br>man = [0.02, 0.95, 0.11, 0.60]<br>woman = [0.02, 0.01, 0.99, 0.50]</div></div><div class="worked-cell worked-result"><span>Амал</span><div class="eq">king − man + woman<br>= [0.99, 0.05, 0.93, 0.60]<br>= queen</div></div></div><p class="worked-reading">Мұнда сәйкестік түсіндіру үшін әдейі дәл жасалған. Нақты модельдерде нәтиже әдетте cosine similarity бойынша керек сөзге жақын болып қана шығады.</p></div>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>Нәтиже ≈ queen</h4>
      <p>Шыққан вектор барлық ось бойынша нақты «queen» векторымен сәйкес келді (косинус ≈ 1.00)</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Енді сол төрт сөзді координаталар басынан шыққан бағыттамалар түрінде көрейік. Осьтер бойынша арифметика бағыттамаларды «ұшына ұш жалғап» қосуға айналады.
</p>

<div class="stage" id="stageC13b" tabindex="0">
  <div class="stage-figure">
<svg id="w2vKMWQ" data-part="b" viewBox="0 96 960 504" role="img" aria-label="king минус man плюс woman шамамен queen: түсінікті осьтерде"><style>
#w2vKMWQ { background:#fff; font-family:Helvetica, Arial, sans-serif; }
#w2vKMWQ .title { font-size:24px; font-weight:800; fill:#111; }
#w2vKMWQ .subtitle { font-size:15px; fill:#5E5850; }
#w2vKMWQ .body { font-size:16px; fill:#111; }
#w2vKMWQ .note { font-size:14px; fill:#5E5850; }
#w2vKMWQ .small { font-size:13px; fill:#5E5850; }
#w2vKMWQ .wtitle { font-size:17px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .dimlab { font-size:14px; font-weight:700; }
#w2vKMWQ .cellnum { font-size:13px; font-weight:700; fill:#3a352d; }
#w2vKMWQ .track { fill:#f1efe9; }
#w2vKMWQ .op { font-size:26px; font-weight:800; fill:#5E5850; text-anchor:middle; dominant-baseline:middle; }
#w2vKMWQ .eqdim { font-size:15px; font-weight:700; }
#w2vKMWQ .eqnum { font-size:16px; fill:#111; font-family:'Courier New',monospace; }
#w2vKMWQ .eqres { font-size:16px; font-weight:800; font-family:'Courier New',monospace; }
#w2vKMWQ .gloss { font-size:14px; fill:#5E5850; font-style:italic; }
#w2vKMWQ .hl-bar { fill:#73B222; }
#w2vKMWQ .hl-bg  { fill:#F2F8E8; }
#w2vKMWQ .good { fill:#5E8F1A; font-weight:800; }
#w2vKMWQ .foot { fill:#bdb9b2; font-size:12px; }
#w2vKMWQ .pword { font-size:16px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .glabel { font-size:13px; font-weight:700; }
#w2vKMWQ .axisln { stroke:#9a958d; stroke-width:1.3; }
#w2vKMWQ .tick { font-size:11px; fill:#9a958d; }
#w2vKMWQ .pcaArrow { stroke:#bdb9b2; stroke-width:1.2; stroke-dasharray:4,3; fill:none; }
#w2vKMWQ .pcaPt { fill:#C0504D; }
#w2vKMWQ .pcaCountry { font-size:12px; fill:#111; }
#w2vKMWQ .pcaCapital { font-size:12px; fill:#111; }
#w2vKMWQ .axdash { stroke:#d7d2c9; stroke-width:1.2; stroke-dasharray:5,4; }
#w2vKMWQ .vfaint { stroke:#cfccc6; stroke-width:1.5; }
#w2vKMWQ .vop { stroke:#6C3FC5; stroke-width:3.4; }
#w2vKMWQ .vghost { stroke:#6C3FC5; stroke-width:2.2; stroke-dasharray:5,4; opacity:0.4; }
#w2vKMWQ .vmove { stroke:#b9b3aa; stroke-width:1.2; stroke-dasharray:3,3; }
#w2vKMWQ .vadd { stroke:#4C8316; stroke-width:3.4; }
#w2vKMWQ .wdotlab { font-size:13px; font-weight:700; fill:#111; }
#w2vKMWQ .veclab { font-size:14px; font-weight:800; }
#w2vKMWQ .subbtn { fill:#fff; stroke:#1b1d26; stroke-width:1.3; rx:8; cursor:pointer; }
#w2vKMWQ .subbtn-d { fill:#f3f3f3; stroke:#cfccc6; stroke-width:1.3; rx:8; }
#w2vKMWQ .subbtn-t { font-size:14px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .subbtn-t.dim { fill:#cfccc6; }
#w2vKMWQ .subcap { font-size:14px; fill:#5E5850; text-anchor:middle; font-weight:700; }
#w2vKMWQ .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#w2vKMWQ .btn-secondary { fill:#fff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#w2vKMWQ .btn-text { font-size:18px; font-weight:800; fill:#fff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="kmGender" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#3576C0"></path></marker>
<marker id="kmRoyal" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#C0504D"></path></marker>
<marker id="kmPca" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#bdb9b2"></path></marker>
<marker id="kmOp" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#6C3FC5"></path></marker>
<marker id="kmAdd" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#4C8316"></path></marker>
<marker id="kmFaint" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#cfccc6"></path></marker>
<marker id="kmKing" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#2B5F9E"></path></marker>
<marker id="kmMan" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#C29E08"></path></marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vop" marker-end="url(#kmOp)"></line><text x="452" y="296" class="veclab" fill="#6C3FC5">king − man</text><line x1="227.5" y1="390" x2="287.5" y2="240" class="vop" marker-end="url(#kmOp)"></line><text x="118" y="250" class="veclab" fill="#6C3FC5">queen − woman</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="287.5" cy="240" r="3.2" fill="#111"></circle><text x="279.5" y="236" class="wdotlab" text-anchor="end">queen</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Екі айырма тең және параллель → бір «тектілік бағыты».</text><text x="60" y="538" class="body">king мен man қатынасы queen мен woman қатынасындай.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="3.2" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="3.2" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="3.2" marker-end="url(#kmAdd)"></line><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Үш сөз вектор түрінде: king (көк), man (қызғылт сары), woman (жасыл).</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vop" marker-end="url(#kmOp)"></line><text x="452" y="300" class="veclab" fill="#6C3FC5">king − man</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">king − man айырмасы: man-нан king-ке бағытталған бағыттама.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vghost" marker-end="url(#kmOp)"></line><line x1="362.5" y1="397.5" x2="340" y2="330" class="vmove"></line><line x1="422.5" y1="247.5" x2="400" y2="180" class="vmove"></line><text x="452" y="300" class="veclab" fill="#6C3FC5" opacity="0.45">king − man</text><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Сол векторды координаталар басына көшіреміз (ұзындығы мен бағыты өзгермейді).</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><line x1="400" y1="180" x2="287.5" y2="240" class="vadd" marker-end="url(#kmAdd)"></line><text x="313.75" y="200" class="veclab" fill="#4C8316">+ woman</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Оның ұшына woman векторын қосамыз (жасыл бағыттама).</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><line x1="400" y1="180" x2="287.5" y2="240" class="vadd" marker-end="url(#kmAdd)"></line><text x="313.75" y="200" class="veclab" fill="#4C8316">+ woman</text><circle cx="287.5" cy="240" r="9" fill="none" stroke="#6C3FC5" stroke-width="2.4"></circle><circle cx="287.5" cy="240" r="3.2" fill="#111"></circle><text x="275.5" y="234" class="veclab" fill="#5E8F1A">queen ✓</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Тізбектің ұшы дәл queen нүктесіне түседі → king − man + woman ≈ queen.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><line x1="344" y1="430" x2="616" y2="430" stroke="#3576C0" stroke-width="3" marker-end="url(#kmGender)"></line><line x1="384" y1="200" x2="656" y2="200" stroke="#3576C0" stroke-width="3" marker-end="url(#kmGender)"></line><line x1="306" y1="408" x2="362" y2="222" stroke="#C0504D" stroke-width="3" marker-end="url(#kmRoyal)"></line><line x1="654" y1="408" x2="678" y2="222" stroke="#C0504D" stroke-width="3" marker-end="url(#kmRoyal)"></line><text x="300" y="436" class="pword" fill="#111">man</text><text x="660" y="436" class="pword" fill="#111">woman</text><text x="340" y="206" class="pword" fill="#4C8316">king</text><text x="700" y="206" class="pword" fill="#4C8316">queen</text><text x="480" y="455" class="glabel" fill="#3576C0" text-anchor="middle">− еркек + әйел (жынысы ауысады)</text><text x="230" y="315" class="glabel" fill="#C0504D" text-anchor="middle">тектілік</text><text x="60" y="510" class="body">king + (woman − man) = queen: «жыныс» жылжуының өзі king-тен queen-ге апарады.</text><text x="60" y="538" class="note">Басқа аналогиялар да осындай: көпше түр (king→kings ∥ queen→queens), астаналар, етістік шақтары.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><line x1="190" y1="118" x2="190" y2="440" class="axisln"></line><line x1="190" y1="440" x2="790" y2="440" class="axisln"></line><line x1="190" y1="440" x2="190" y2="445" class="axisln"></line><text x="190" y="458" class="tick" text-anchor="middle">-2</text><line x1="185" y1="440" x2="190" y2="440" class="axisln"></line><text x="181" y="444" class="tick" text-anchor="end">-2</text><line x1="340" y1="440" x2="340" y2="445" class="axisln"></line><text x="340" y="458" class="tick" text-anchor="middle">-1</text><line x1="185" y1="359.5" x2="190" y2="359.5" class="axisln"></line><text x="181" y="363.5" class="tick" text-anchor="end">-1</text><line x1="490" y1="440" x2="490" y2="445" class="axisln"></line><text x="490" y="458" class="tick" text-anchor="middle">0</text><line x1="185" y1="279" x2="190" y2="279" class="axisln"></line><text x="181" y="283" class="tick" text-anchor="end">0</text><line x1="640" y1="440" x2="640" y2="445" class="axisln"></line><text x="640" y="458" class="tick" text-anchor="middle">1</text><line x1="185" y1="198.5" x2="190" y2="198.5" class="axisln"></line><text x="181" y="202.5" class="tick" text-anchor="end">1</text><line x1="790" y1="440" x2="790" y2="445" class="axisln"></line><text x="790" y="458" class="tick" text-anchor="middle">2</text><line x1="185" y1="118" x2="190" y2="118" class="axisln"></line><text x="181" y="122" class="tick" text-anchor="end">2</text><path d="M374,134.1 L649,142.15" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="370" cy="134.1" r="2.6" class="pcaPt"></circle><circle cx="655" cy="142.15" r="2.6" class="pcaPt"></circle><text x="364" y="138.1" class="pcaCountry" text-anchor="end">Қытай</text><text x="661" y="146.15" class="pcaCapital" text-anchor="start">Пекин</text><path d="M359,158.25 L664,190.45" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="355" cy="158.25" r="2.6" class="pcaPt"></circle><circle cx="670" cy="190.45" r="2.6" class="pcaPt"></circle><text x="349" y="162.25" class="pcaCountry" text-anchor="end">Ресей</text><text x="676" y="194.45" class="pcaCapital" text-anchor="start">Мәскеу</text><path d="M299,279 L649,311.2" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="295" cy="279" r="2.6" class="pcaPt"></circle><circle cx="655" cy="311.2" r="2.6" class="pcaPt"></circle><text x="289" y="283" class="pcaCountry" text-anchor="end">Германия</text><text x="661" y="315.2" class="pcaCapital" text-anchor="start">Берлин</text><path d="M284,287.05 L649,319.25" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="280" cy="287.05" r="2.6" class="pcaPt"></circle><circle cx="655" cy="319.25" r="2.6" class="pcaPt"></circle><text x="274" y="291.05" class="pcaCountry" text-anchor="end">Франция</text><text x="661" y="323.25" class="pcaCapital" text-anchor="start">Париж</text><path d="M254,355.475 L634,391.7" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="250" cy="355.475" r="2.6" class="pcaPt"></circle><circle cx="640" cy="391.7" r="2.6" class="pcaPt"></circle><text x="244" y="359.475" class="pcaCountry" text-anchor="end">Испания</text><text x="646" y="395.7" class="pcaCapital" text-anchor="start">Мадрид</text><path d="M239,391.7 L626.5,399.75" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="235" cy="391.7" r="2.6" class="pcaPt"></circle><circle cx="632.5" cy="399.75" r="2.6" class="pcaPt"></circle><text x="229" y="395.7" class="pcaCountry" text-anchor="end">Португалия</text><text x="638.5" y="403.75" class="pcaCapital" text-anchor="start">Лиссабон</text><text x="60" y="498" class="note">Ел → астана бағыттамалары параллель дерлік: «астанасы» жылжуы бәрінде бірдей.</text><text x="60" y="526" class="body">Қорытынды: сөз мағынасы геометриямен жазылған, жақындық пен аналогия векторлардан көрінеді.</text><text x="120" y="582" class="foot">осьтер иллюстрация үшін («The Illustrated Word2Vec» бойынша); нақты өлшемдердің атауы жоқ</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сызба</div>
      <h4>Сол сөздер координаталар басынан шыққан бағыттамалар түрінде</h4>
      <p>king − man айырмасы queen − woman айырмасымен бірдей</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сызба</div>
      <h4>Бағыттамаларды қосамыз: king − man + woman → queen (1/5 кадр)</h4>
      <p>«Ұшына ұш жалғау»</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сызба</div>
      <h4>Бағыттамаларды қосамыз: king − man + woman → queen (2/5 кадр)</h4>
      <p>«Ұшына ұш жалғау»</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сызба</div>
      <h4>Бағыттамаларды қосамыз: king − man + woman → queen (3/5 кадр)</h4>
      <p>«Ұшына ұш жалғау»</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сызба</div>
      <h4>Бағыттамаларды қосамыз: king − man + woman → queen (4/5 кадр)</h4>
      <p>«Ұшына ұш жалғау»</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · сызба</div>
      <h4>Бағыттамаларды қосамыз: king − man + woman → queen (5/5 кадр)</h4>
      <p>«Ұшына ұш жалғау»</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · сызба</div>
      <h4>Бұл неге жұмыс істейді: параллель бағыттамалар</h4>
      <p>«− еркек + әйел»: кез келген жұпқа бірдей жылжу; аналогия = параллелограмм</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">8-қадам · сызба</div>
      <h4>Тұтас бір сөз класына ортақ жылжу</h4>
      <p>Ел → астана: барлық жұпта бағыт бірдей (PCA проекциясы)</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Сызба жылжу идеясын шартты осьтерде түсіндіреді; векторлардың нақты өлшемдерінің атауы жоқ.</p>

<div class="stage" id="stageC14" tabindex="0">
  <div class="stage-figure">
<svg id="analogyNumViz" data-part="" viewBox="0 121 960 428" role="img" aria-label="Қадамдық сандық мысал: аналогияларды қалай тексереді"><style>
#analogyNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#analogyNumViz .note { fill:#5E5850; font-size:15px; }
#analogyNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#analogyNumViz .caption-red { fill:#C30B0A; font-size:15px; }
#analogyNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#analogyNumViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#analogyNumViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#analogyNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#analogyNumViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#analogyNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#analogyNumViz .bar { fill:#A9CDEE; stroke:#3576C0; stroke-width:1.2; }
#analogyNumViz .bar-keep { fill:#D6EEB4; stroke:#5A8C1C; stroke-width:1.4; }
</style><g data-key="s0" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="180" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">Жинақтағы сұрақ мысалдары</text>
<text x="88" y="228" class="mono">good : better = rough : ?</text>
<text x="88" y="264" class="mono">see : saw = return : ?</text>
<text x="88" y="300" class="mono">Switzerland : Swiss = Cambodia : ?</text>
<text x="60" y="376" class="note">Дұрыс жауап алдын ала белгілі, сондықтан метрика қарапайым: косинус бойынша</text>
<text x="60" y="408" class="note">ең жақын сөз дәл керек сөз болып шыққан сұрақтардың үлесі.</text>
<text x="60" y="456" class="note-em">Модельге ешқандай грамматика ережесі берілмеді, тек корпустан алынған векторлар.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="200" rx="12" class="box-grn"></rect>
<text x="88" y="186" class="lbl-b">y = x(b) − x(a) + x(c)</text>
<text x="88" y="230" class="note">пішіндер: барлық вектор 1 × D</text>
<text x="88" y="266" class="note">азайту бағытты береді,</text>
<text x="88" y="302" class="note">қосу оны c-ге көшіреді</text>
<rect x="500" y="140" width="400" height="200" rx="12" class="box"></rect>
<text x="528" y="186" class="lbl-b">жауап = argmax cos(x(w), y)</text>
<text x="528" y="230" class="note">бүкіл |V| × D кестесін қараймыз</text>
<text x="528" y="266" class="note">да, ең жақын сөзді аламыз,</text>
<text x="528" y="302" class="note">a, b және c есепке кірмейді</text>
<text x="60" y="400" class="note">Сөздікте 82 000 сөз болса, бір сұраққа 82 000 косинус керек, бірақ ол лезде есептеледі:</text>
<text x="60" y="432" class="note">матрицаны векторға бір рет көбейту.</text>
<text x="60" y="480" class="note-em">Мұнда оқытылатын бөлік жоқ: дайын векторлардың геометриясы тексеріледі.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="90" y1="460" x2="900" y2="460" style="stroke:#5E5850;stroke-width:1.6"></line><rect x="110" y="370.4" width="80" height="89.60000000000001" rx="4" class="bar"></rect><text x="150" y="360.4" class="tick">12,8 %</text><text x="150" y="482" class="tick">LSA-80</text><rect x="220" y="344.5" width="80" height="115.5" rx="4" class="bar"></rect><text x="260" y="334.5" class="tick">16,5 %</text><text x="260" y="482" class="tick">LSA-320</text><rect x="330" y="380.9" width="80" height="79.10000000000001" rx="4" class="bar"></rect><text x="370" y="370.9" class="tick">11,3 %</text><text x="370" y="482" class="tick">LSA-640</text><text x="90" y="150" class="note">Үш модель бір корпуста оқытылған, тек бағыттар саны бөлек.</text>
<text x="90" y="182" class="caption-red">80-нен 640-қа өсіру көмектеспейді: 640-та нәтиже 80-дегіден де нашар.</text>
<text x="90" y="530" class="note">Жинақтың синтаксистік бөлігіндегі дұрыс жауаптардың үлесі, 8000 сұрақ.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="90" y1="460" x2="900" y2="460" style="stroke:#5E5850;stroke-width:1.6"></line><rect x="110" y="370.4" width="80" height="89.60000000000001" rx="4" class="bar"></rect><text x="150" y="360.4" class="tick">12,8 %</text><text x="150" y="482" class="tick">LSA-80</text><rect x="220" y="344.5" width="80" height="115.5" rx="4" class="bar"></rect><text x="260" y="334.5" class="tick">16,5 %</text><text x="260" y="482" class="tick">LSA-320</text><rect x="330" y="380.9" width="80" height="79.10000000000001" rx="4" class="bar"></rect><text x="370" y="370.9" class="tick">11,3 %</text><text x="370" y="482" class="tick">LSA-640</text><rect x="440" y="346.6" width="80" height="113.39999999999999" rx="4" class="bar-keep"></rect><text x="480" y="336.6" class="tick">16,2 %</text><text x="480" y="482" class="tick">RNN-80</text><rect x="550" y="260.5" width="80" height="199.5" rx="4" class="bar-keep"></rect><text x="590" y="250.5" class="tick">28,5 %</text><text x="590" y="482" class="tick">RNN-320</text><rect x="660" y="217.1" width="80" height="242.9" rx="4" class="bar-keep"></rect><text x="700" y="207.1" class="tick">34,7 %</text><text x="700" y="482" class="tick">RNN-640</text><rect x="770" y="182.8" width="80" height="277.2" rx="4" class="bar-keep"></rect><text x="810" y="172.8" class="tick">39,6 %</text><text x="810" y="482" class="tick">RNN-1600</text><text x="90" y="150" class="note">Сол корпус, сол сұрақтар жинағы, косинуспен сол тексеру.</text>
<text x="90" y="182" class="note-em">Айырмасы тек тәсілде: бірі статистиканы санайды, бірі болжау арқылы оқытылады.</text>
<text x="90" y="530" class="note">Мәндер Миколов, Йих және Цвейг жұмысынан алынған (2013).</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="200" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">Не жұмыс істейді</text>
<text x="88" y="228" class="note">Бірдей жылжумен</text>
<text x="88" y="264" class="note">берілетін қатынастар:</text>
<text x="88" y="300" class="note">сөз формалары, ел мен тіл.</text>
<rect x="500" y="140" width="400" height="200" rx="12" class="box-red"></rect>
<text x="528" y="186" class="lbl-b">Не жұмыс істемейді</text>
<text x="528" y="228" class="note">Сирек сөздер, көпмағыналылық,</text>
<text x="528" y="264" class="note">корпуста әртүрлі</text>
<text x="528" y="300" class="note">берілген қатынастар.</text>
<rect x="60" y="380" width="840" height="140" rx="12" class="box-grn"></rect>
<text x="88" y="424" class="lbl-b">Бұл мақаланың шегі</text>
<text x="88" y="464" class="note">Біз есептегеннің бәрі бірге кездесу матрицасынан бірде-бір оқыту қадамынсыз шықты.</text>
<text x="88" y="496" class="note">Графиктің оң жартысы басқа әдіске жатады: онда сандар градиентпен оқытылады.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · сандық мысал</div>
      <h4>Аналогияларды қалай тексереді</h4>
      <p>«a мен b қатынасы c мен ? қатынасындай» түріндегі 8000 сұрақтан тұратын жинақ</p><p class="stage-context">Дұрыс жауаптардың үлесі 2013 жылғы жұмыстан алынған; оқыту корпусы 320 млн сөз, сөздігі 82 мың.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · сандық мысал</div>
      <h4>Есептеудің өзі</h4>
      <p>Үш вектор қосылады, содан кейін бүкіл сөздік қаралады</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · сандық мысал</div>
      <h4>Матрицаны жіктеудің нәтижесі</h4>
      <p>320 млн сөздегі LSA: әртүрлі өлшемде 12,8 %, 16,5 %, 11,3 %</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · сандық мысал</div>
      <h4>Салыстыру үшін: оқытылатын векторлар</h4>
      <p>Тілдік модель векторларына өлшемнің өсуі көмектеседі: 16,2 → 39,6 %</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · сандық мысал</div>
      <h4>Бұдан не шығады</h4>
      <p>Аналогиялар корпустағы заңдылықтардан шығады</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p class="stage-hint">Косинуспен тексеру ештеңені оқытпайды: ол дайын векторлардың геометриясын өлшейді.</p>

<p>Бағандардың екі тобы да бір мәтіннен алынған векторларды көрсетеді; тек алу тәсілі бөлек. Мақаламыздың шегі осы жерде: әрі қарай векторларды статистикадан есептемей, градиентпен оқытатын әдістер басталады.</p>

<div class="callout"><strong>Бөлімнің қорытындысы:</strong> аналогия векторлар кеңістігіндегі параллелограмға сәйкес келеді. Қатынас корпуста қаншалықты бірдей жылжумен берілсе, ол соншалықты жұмыс істейді; «king мен man қатынасы queen мен woman қатынасындай» деген ережені біз еш жерде берген жоқпыз.</div>

---

## 8-бөлім. Сызбалардан кодқа

<p>
  Мақаладағы барлық қадам NumPy кодының бірнеше жолына сыяды. Толық нұсқасы <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">Colab ноутбугінде</a>; төмендегі шығыс нақты және 3–6-бөлімдердің кестелерімен сәйкес келеді. Бірінші бөлік ±2 терезесімен «сөз × контекст» матрицасын құрады.
</p>

```python
X = np.zeros((len(V), len(V)), int)
for s in CORPUS:
    t = s.split()
    for i, w in enumerate(t):
        for j in range(max(0, i - 2), min(len(t), i + 3)):
            if j != i:
                X[ix[w], ix[t[j]]] += 1
print("қосынды", X.sum(), " нөл", (X == 0).sum(), "/", X.size)
print("cat:", X[ix["cat"]])

def cos(a, b):
    return a @ b / np.linalg.norm(a) / np.linalg.norm(b)
print("cos(cat, dog) =", round(cos(X[ix["cat"]], X[ix["dog"]]), 4), " cos(cat, mat) =", round(cos(X[ix["cat"]], X[ix["mat"]]), 4))

# шығыс:
# қосынды 192  нөл 63 / 121
# cat: [4 3 0 0 0 0 0 3 3 0 5]
# cos(cat, dog) = 0.9853  cos(cat, mat) = 0.7454
```

<p>
  Екінші бөлік санақтарды PPMI-ге айналдырады (5-бөлім).
</p>

```python
N = X.sum()
Nw = X.sum(axis=1)                                          # N(w) = N(c): матрица симметриялы
with np.errstate(divide="ignore"):
    PMI = np.log2(X * N / np.outer(Nw, Nw))                 # log2(шын / күтілетін)
PPMI = np.where(X > 0, np.maximum(PMI, 0), 0)
print("PPMI(mat, on) =", PPMI[ix["mat"], ix["on"]].round(4), " PPMI(cat, the) =", PPMI[ix["cat"], ix["the"]].round(4))
print("қиғаннан кейінгі нөлдер:", (PPMI == 0).sum())

# шығыс:
# PPMI(mat, on) = 2.0  PPMI(cat, the) = 0.8301
# қиғаннан кейінгі нөлдер: 67
```

<p>
  Үшінші бөлік PPMI-ді жіктеп, үш бағытты қалдырады. fish пен bone косинусы 5-бөлім кестесіндегідей 0,8078-ден 1,0000-ге дейін өседі.
</p>

```python
U, S, Vt = np.linalg.svd(PPMI)
print("сингуляр сандар:", S.round(4))
d = 3
W = U[:, :d] * S[:d]                                        # сөз векторы = U_d · Σ_d жолы
print("алғашқы үшеуінің үлесі (квадраттар қосындысы):", (S[:d] ** 2).sum() / (S ** 2).sum())
for a, b in [("cat", "dog"), ("fish", "bone"), ("ate", "sat")]:
    print(f"cos({a}, {b}): PPMI {cos(PPMI[ix[a]], PPMI[ix[b]]):.4f} -> d = 3: {cos(W[ix[a]], W[ix[b]]):.4f}")

# шығыс:
# сингуляр сандар: [4.1897 3.5331 2.945  2.8802 1.4504 1.4504 1.0249 0.8054 0.5019 0.     0.    ]
# алғашқы үшеуінің үлесі (квадраттар қосындысы): 0.7281231889295613
# cos(cat, dog): PPMI 0.9292 -> d = 3: 1.0000
# cos(fish, bone): PPMI 0.8078 -> d = 3: 1.0000
# cos(ate, sat): PPMI 0.2760 -> d = 3: 0.2625
```

<p>
  Төртінші бөлік контексті құжатқа ауыстырып, tf-idf салмағын береді: бұл 6-бөлімдегі LSA.
</p>

```python
T = np.array([[s.split().count(w) for s in CORPUS] for w in V])   # 11 сөз × 12 құжат
df = (T > 0).sum(axis=1)
idf = np.log(len(CORPUS) / df)
A = T * idf[:, None]
print("idf:", {w: round(float(x), 4) for w, x in zip(V, idf)})
Ua, Sa, _ = np.linalg.svd(A)
Wl = Ua[:, :3] * Sa[:3]
print("LSA сингуляр сандары:", Sa.round(4))
print("LSA-дағы cos(cat, dog):", round(cos(Wl[ix["cat"]], Wl[ix["dog"]]), 4))

# шығыс:
# idf: {'a': 0.6931, 'ate': 0.6931, 'bone': 1.3863, 'cat': 0.6931, 'dog': 0.6931, 'fish': 1.3863, 'mat': 1.3863, 'on': 0.6931, 'sat': 0.6931, 'sofa': 1.3863, 'the': 0.6931}
# LSA сингуляр сандары: [4.9645 3.5511 3.1539 2.511  2.1648 1.5307 0.     0.     0.     0.     0.    ]
# LSA-дағы cos(cat, dog): 1.0
```

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> санақ векторлары оқытусыз құрылады: терезедегі көршілерді санау, ұяшықтарға PPMI немесе tf-idf салмағын беру және <span class="math-inline" data-tex="U_d\Sigma_d"></span> жолдарын қалдырып, матрицаны <code>np.linalg.svd</code> арқылы қысу.
</div>

---

## 9-бөлім. Жатқа қалпына келтіре алу керек

<p>Мұнда сөз векторы есептелген статистикадан шығады. Біз он екі сөйлемдік бір корпуста бүкіл жолды жүріп өттік: <code>11 × 3</code> кесте мен сирек one-hot-тан бастап <code>11 × 11</code> бірге кездесу матрицасына, оған салмақ беруге және оны қайтадан <code>11 × 3</code> пішініне қысуға дейін.</p>

<ul class="end-list">
<li><strong>Lookup</strong> <code>V × D</code> кестесінен бір жолды таңдайды; бұл <code>1 × V</code> one-hot-ты <code>V × D</code> матрицасына көбейтумен бірдей, тек нөлге 30 көбейту жасалмайды.</li>
<li><strong>One-hot</strong> идентификатор сақтайды: кез келген екі түрлі сөздің скаляр көбейтіндісі 0-ге тең, қашықтығы әрқашан √2 = 1,4142.</li>
<li><strong>Дистрибутивтік гипотеза</strong> көршілерді сандарға айналдырады: <code>1 × 11</code> профиль cos(cat, dog) = 0,9853 береді, ал cos(cat, mat) = 0,7454.</li>
<li><strong>Сөз × контекст матрицасы</strong> барлық профильді бірге жинайды: 121 ұяшық, оның 63-і нөл, 192 жұп; сөздік 50 000 болса, дәл осы матрицада 2,5 млрд ұяшық болар еді.</li>
<li><strong>PMI мен PPMI</strong> байланысты жиіліктен бөледі: үш кездесуде PMI(mat, on) = 2,0000, ал бес кездесуде PMI(cat, the) = 0,8301; cat–the жұбының жалған ұқсастығы 0,4750-ден 0,2250-ге түседі.</li>
<li><strong>Қысқартылған жіктеу</strong> <code>11 × 11</code> матрицаны <code>11 × 3</code> пішініне қысып, дисперсияның 72,81 %-ын сақтайды және сигналды күшейтеді: fish пен bone бірде-бір рет көрші болған жоқ, бірақ ортақ көршілері арқылы 1,0000 косинус алады.</li>
<li><strong>LSA және tf-idf</strong>: терезенің орнына құжат алатын сол тәсіл, <code>11 × 12</code> матрица, idf = ln(12/df) және соңында ұқсастықтың басқа анықтамасы.</li>
<li><strong>Аналогия</strong> шыққан кеңістіктегі параллелограмға сәйкес келеді: қатынас корпуста қаншалықты бірдей жылжумен берілсе, ол соншалықты жұмыс істейді.</li>
</ul>

<div class="callout">
  <strong>Келесі қадам:</strong> статистиканы санаудан бас тартып, контексті болжау есебін шеше отырып, сол сандарды градиентпен оқыту. word2vec, CBOW, skip-gram, negative sampling және GloVe <a href="article.html?slug=word2vec-from-zero">word2vec туралы мақалада</a> талданған; оқыту сол PMI матрицасына келетіні де сонда көрсетілген.
</div>

<p class="tiny">
  Он екі сөйлемдік корпус мысал үшін ойдан құрастырылған; мақаланың барлық саны сол бойынша есептелген және <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">ноутбукте</a> қайталанады. Түстер мен техникалық есеп тақырыптары бар мысал шартты. LSA: S. Deerwester және т. б., 1990; PPMI және SVD: J. Bullinaria, J. Levy, 2007.
</p>
