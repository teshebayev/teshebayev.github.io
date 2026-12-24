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

<p class="lead">Один игрушечный корпус из двенадцати предложений пройдёт через все формулы статьи: от таблицы эмбеддингов и one-hot до матрицы совстречаемости, PPMI и усечённого разложения. К концу у одиннадцати слов будут посчитанные векторы, в которых cat окажется рядом с dog, а не с mat.</p>

<p>Компьютер не знает, что <code>cat</code> и <code>dog</code> похожи, а <code>cat</code> и <code>table</code> нет. Для модели это просто разные токены. Наша задача: превратить каждый токен в короткий числовой вектор так, чтобы у слов с похожим смыслом и контекстом векторы были близки.</p>

<p>Мы разберём линию, которая ничего не обучает градиентом: векторы <strong>вычисляются</strong> из статистики корпуса. Сначала считаем, кто с кем стоит рядом, потом отделяем связь слов от простой частоты, потом сжимаем результат разложением. У каждого шага будут выписаны размерности матриц и подставлены числа.</p>

<div class="callout-blue"><strong>Границы разбора:</strong> обучаемые векторы (word2vec, CBOW, skip-gram, negative sampling, GloVe) разобраны в <a href="article.html?slug=word2vec-from-zero">следующей статье</a>. Здесь всё, что было до них и на чём они стоят: lookup, one-hot, дистрибутивная гипотеза, совместная встречаемость, PPMI, SVD, LSA и геометрия аналогий. Код и все числа в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">ноутбуке для Colab</a>.</div>

### Сквозной корпус

<p>Все числа в статье посчитаны на этих двенадцати предложениях. Корпус нарочно маленький: матрицу 11 × 11 видно целиком, и каждую цифру можно проверить руками.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>№</th><th>Предложение</th><th>№</th><th>Предложение</th></tr></thead><tbody>
<tr><td>1</td><td><code>the cat ate the fish</code></td><td>7</td><td><code>a cat sat on a sofa</code></td></tr>
<tr><td>2</td><td><code>the dog ate the fish</code></td><td>8</td><td><code>a dog sat on a sofa</code></td></tr>
<tr><td>3</td><td><code>a cat ate a bone</code></td><td>9</td><td><code>the cat ate the bone</code></td></tr>
<tr><td>4</td><td><code>a dog ate a bone</code></td><td>10</td><td><code>the dog sat on the sofa</code></td></tr>
<tr><td>5</td><td><code>the cat sat on the mat</code></td><td>11</td><td><code>a cat sat on a mat</code></td></tr>
<tr><td>6</td><td><code>the dog sat on the mat</code></td><td>12</td><td><code>a dog ate a fish</code></td></tr>
</tbody></table></div>

<p>Всего 66 токенов и <strong>11 разных слов</strong>: <code>a, ate, bone, cat, dog, fish, mat, on, sat, sofa, the</code>. Частоты: <code>a</code> и <code>the</code> по 12, <code>ate, cat, dog, on, sat</code> по 6, <code>bone, fish, mat, sofa</code> по 3.</p>

<div aria-label="Цветовые обозначения" class="semantic-key">
<span><i style="background:#3576C0"></i> вход, токены и параметры</span>
<span><i style="background:#73B222"></i> прямой проход и полезный сигнал</span>
<span><i style="background:#C30B0A"></i> ошибка и отрицательный сигнал</span>
<span><i style="background:#C29E08"></i> текущая операция и контекст</span>
</div>

<div class="callout-blue">
  <strong>Как работать с интерактивами:</strong> в пошаговых схемах нажимайте «Далее» и читайте описание шага под схемой.
  Стрелки ← → работают, когда схема в фокусе.
</div>

---

## Часть 1. От текста к вектору: словарь, индекс и embedding lookup

<p>Начнём с преобразования, общего для всех методов статьи. Пусть у нас есть предложение <code>the cat sat on the mat</code>. После токенизации мы получаем последовательность токенов. У каждого токена есть номер в словаре: например, <code>cat → 1</code>, <code>sat → 2</code>.</p>

<p>Дальше номер используется как адрес строки в таблице <strong>embedding matrix</strong>. Если в словаре <code>V</code> слов, а размерность вектора равна <code>D</code>, то таблица имеет форму <code>V × D</code>. Строка с индексом слова и служит его текущим вектором.</p>

<div class="callout-blue"><strong>Важно:</strong> lookup ничего не вычисляет: мы выбираем одну строку матрицы по индексу токена. Именно значения этой строки потом будут обучаться.</div>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Объект</th><th>Что хранит</th><th>Форма</th></tr></thead><tbody><tr><td>словарь</td><td>соответствие token → index</td><td><code>V</code> записей</td></tr><tr><td>матрица E</td><td>все векторы слов</td><td><code>V × D</code></td></tr><tr><td>E[index(cat)]</td><td>вектор слова cat</td><td><code>1 × D</code></td></tr></tbody></table></div>

<p>Зафиксируем размеры на нашем корпусе. В словаре <code>|V| = 11</code> слов, размерность вектора возьмём <code>D = 3</code>: этого хватит, чтобы вся таблица помещалась на экран. Индексы раздаём по алфавиту: <code>a → 0</code>, <code>ate → 1</code>, <code>bone → 2</code>, <code>cat → 3</code>, … , <code>the → 10</code>.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Объект</th><th>Что хранит</th><th>Форма</th><th>Сколько чисел</th></tr></thead><tbody>
<tr><td>словарь</td><td>соответствие token → index</td><td><code>11</code> записей</td><td>—</td></tr>
<tr><td>таблица <code>E</code></td><td>все векторы слов</td><td><code>11 × 3</code></td><td>33</td></tr>
<tr><td><code>E[3]</code></td><td>вектор слова <code>cat</code></td><td><code>1 × 3</code></td><td>3</td></tr>
<tr><td>предложение из 6 токенов</td><td>векторы всех его слов</td><td><code>6 × 3</code></td><td>18</td></tr>
<tr><td>та же таблица при <code>|V| = 50 000</code>, <code>D = 300</code></td><td>векторы настоящего словаря</td><td><code>50 000 × 300</code></td><td>15 000 000</td></tr>
</tbody></table></div>

<p>Про эмбеддинги достаточно запомнить форму <code>V × D</code>: строк столько же, сколько слов, а длина вектора равна ширине таблицы и не зависит от размера словаря.</p>

<div class="stage" id="stageC00" tabindex="0">
  <div class="stage-figure">
<svg id="wordReprViz" data-part="" viewBox="0 156 960 423" role="img" aria-label="Пошаговая визуализация: как текст превращается в векторы слов"><style>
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
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text><text x="500" y="492" class="lbl-active">Текст: исходные данные</text>
<text x="500" y="232" class="note">Нейросеть работает с числами,</text>
<text x="500" y="254" class="note">а не с исходными символами. Поэтому</text>
<text x="500" y="276" class="note">каждое слово надо превратить в числовой вектор.</text></g>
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
<text x="344" y="405" class="tok-label">.</text><text x="500" y="492" class="lbl-muted">Текст: исходные данные</text>
<text x="500" y="406" class="lbl-active">Последовательность токенов</text></g>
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
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect><text x="500" y="492" class="lbl-muted">Текст: исходные данные</text>
<text x="500" y="406" class="lbl-muted">Последовательность токенов</text>
<text x="500" y="316" class="lbl-green-active">Представление слова: вектор</text>
<text x="500" y="338" class="lbl-green">(то, что получает модель)</text></g>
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
<text x="254" y="216" class="tok-label" font-size="15">Ваша модель</text>
<text x="254" y="236" class="tok-label" font-size="14" fill="#5E5850">(например, нейросеть)</text><text x="500" y="492" class="lbl-muted">Текст: исходные данные</text>
<text x="500" y="406" class="lbl-muted">Последовательность токенов</text>
<text x="500" y="324" class="lbl-green">Представление слова: вектор</text>
<text x="500" y="223" class="lbl-active">Алгоритм, который решает задачу</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Индекс токена</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">в словаре</text><text x="103" y="362" class="idx-sel">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok-sel"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok"></rect><text x="302" y="437" class="tok-label">.</text><rect x="560" y="392" width="320" height="78" rx="12" fill="#FAFAFA" stroke="#E2DFDA" stroke-width="1.2"></rect>
<text x="582" y="422" class="note">Каждому токену соответствует одно</text>
<text x="582" y="446" class="note">целое число: его позиция</text>
<text x="582" y="468" class="note">в фиксированном словаре.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Индекс токена</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">в словаре</text><text x="103" y="362" class="idx-sel">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok-sel"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok"></rect><text x="302" y="437" class="tok-label">.</text><rect x="600" y="300" width="180" height="180" rx="4" class="matrix"></rect><line x1="600" y1="318" x2="780" y2="318" class="matrix-line"></line><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><line x1="600" y1="372" x2="780" y2="372" class="matrix-line"></line><line x1="600" y1="390" x2="780" y2="390" class="matrix-line"></line><line x1="600" y1="408" x2="780" y2="408" class="matrix-line"></line><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><line x1="600" y1="462" x2="780" y2="462" class="matrix-line"></line><rect x="601" y="336" width="178" height="18" class="matrix-hi"></rect><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><text x="590" y="345" class="idx-sel" text-anchor="end">39</text><line x1="602" y1="288" x2="778" y2="288" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="690" y="280" class="dimtext" text-anchor="middle">Размерность эмбеддинга</text><line x1="802" y1="302" x2="802" y2="478" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="814" y="385" class="dimtext">Размер</text><text x="814" y="403" class="dimtext">словаря</text><text x="430" y="540" class="note" text-anchor="middle">Одна строка на слово: каждая строка хранит его вектор.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Индекс токена</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">в словаре</text><text x="103" y="362" class="idx">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx-sel">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok-sel"></rect><text x="302" y="437" class="tok-label">.</text><rect x="600" y="300" width="180" height="180" rx="4" class="matrix"></rect><line x1="600" y1="318" x2="780" y2="318" class="matrix-line"></line><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><line x1="600" y1="372" x2="780" y2="372" class="matrix-line"></line><line x1="600" y1="390" x2="780" y2="390" class="matrix-line"></line><line x1="600" y1="408" x2="780" y2="408" class="matrix-line"></line><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><line x1="600" y1="462" x2="780" y2="462" class="matrix-line"></line><rect x="601" y="426" width="178" height="18" class="matrix-hi"></rect><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><text x="590" y="435" class="idx-sel" text-anchor="end">5</text><line x1="602" y1="288" x2="778" y2="288" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="690" y="280" class="dimtext" text-anchor="middle">Размерность эмбеддинга</text><line x1="802" y1="302" x2="802" y2="478" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="814" y="385" class="dimtext">Размер</text><text x="814" y="403" class="dimtext">словаря</text><path d="M 302,374 C 360,478 510,478 596,438" class="redarrow" marker-end="url(#lvRed)"></path>
<text x="430" y="560" class="caption-red" text-anchor="middle">Индекс выбирает строку, она и служит вектором токена</text></g>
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
<text x="470" y="443" class="caption-red">токена нет в словаре</text><text x="560" y="306" class="note">Словарь фиксируется заранее,</text>
<text x="560" y="346" class="note">поэтому часть токенов окажется неизвестной.</text>
<text x="560" y="382" class="note">Такие токены заменяем специальным</text>
<text x="560" y="404" class="note-em">UNK <tspan class="note" fill="#5E5850">токеном.</tspan></text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Текст подаётся на вход</h4>
      <p>Модель работает не с буквами, а с числами</p><p class="stage-context">Схема показывает механику lookup; числа под ней взяты из сквозного корпуса статьи.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Разбиваем текст на токены</h4>
      <p>Текст превращается в последовательность токенов</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Каждый токен → вектор</h4>
      <p>Этот вектор и есть представление слова</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Передаём векторы модели</h4>
      <p>На вход модели поступают уже векторы</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Токен → индекс</h4>
      <p>У каждого токена есть индекс в словаре</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Таблица эмбеддингов</h4>
      <p>Матрица эмбеддингов: размер словаря × размерность вектора</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>Достаём нужный вектор</h4>
      <p>Индекс выбирает строку, эта строка и есть вектор токена</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Шаг 8 · схема</div>
      <h4>Неизвестные токены (UNK)</h4>
      <p>Токены вне словаря заменяются специальным UNK</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Размерности на схеме условные; в числах статьи всюду <code>|V| = 11</code> и <code>D = 3</code>.</p>

<p>Подставим настоящие числа. Векторы ниже не выдуманы: это те самые <code>11 × 3</code>, которые мы получим в конце части 5, разложив матрицу PPMI. Пока смотрим только на то, как из таблицы достаётся строка.</p>

<p>Возьмём одно предложение сквозного корпуса и по шагам доведём его до матрицы чисел.</p>

<div class="stage" id="stageC01" tabindex="0">
  <div class="stage-figure">
<svg id="lookupViz" data-part="" viewBox="0 100 960 471" role="img" aria-label="Пошаговая визуализация: предложение превращается в матрицу векторов"><style>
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
<text x="118" y="284" class="lbl-b">Шесть токенов, пять разных слов</text>
<text x="118" y="322" class="note">Слово the встречается дважды, и оба раза получит один и тот же вектор.</text>
<text x="118" y="356" class="note">Модель пока не знает про эти слова ничего: для неё это просто строки символов.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="90" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="166" class="mono" text-anchor="middle">the</text><rect x="220" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="166" class="mono" text-anchor="middle">cat</text><rect x="350" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="166" class="mono" text-anchor="middle">sat</text><rect x="480" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="166" class="mono" text-anchor="middle">on</text><rect x="610" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="166" class="mono" text-anchor="middle">the</text><rect x="740" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="166" class="mono" text-anchor="middle">mat</text><text x="45" y="240" class="hdr">СЛОВАРЬ: 11 ЗАПИСЕЙ, ИНДЕКСЫ ПО АЛФАВИТУ</text><rect x="45" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="82" y="278" class="val">a</text><text x="82" y="298" class="idx">0</text><rect x="125" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="162" y="278" class="val">ate</text><text x="162" y="298" class="idx">1</text><rect x="205" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="242" y="278" class="val">bone</text><text x="242" y="298" class="idx">2</text><rect x="285" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="322" y="278" class="val">cat</text><text x="322" y="298" class="idx">3</text><rect x="365" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="402" y="278" class="val">dog</text><text x="402" y="298" class="idx">4</text><rect x="445" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="482" y="278" class="val">fish</text><text x="482" y="298" class="idx">5</text><rect x="525" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="562" y="278" class="val">mat</text><text x="562" y="298" class="idx">6</text><rect x="605" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="642" y="278" class="val">on</text><text x="642" y="298" class="idx">7</text><rect x="685" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="722" y="278" class="val">sat</text><text x="722" y="298" class="idx">8</text><rect x="765" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="802" y="278" class="val">sofa</text><text x="802" y="298" class="idx">9</text><rect x="845" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="882" y="278" class="val">the</text><text x="882" y="298" class="idx">10</text><text x="45" y="360" class="note">Словарь хранит только соответствие «строка → номер». Чисел о смысле в нём нет.</text>
<text x="45" y="392" class="note">Зелёным подсвечены те пять слов, которые встретились в нашем предложении.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="90" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="156" class="mono" text-anchor="middle">the</text><line x1="150" y1="174" x2="150" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="120" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="150" y="218" class="val">10</text><rect x="220" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="156" class="mono" text-anchor="middle">cat</text><line x1="280" y1="174" x2="280" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="250" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="280" y="218" class="val">3</text><rect x="350" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="156" class="mono" text-anchor="middle">sat</text><line x1="410" y1="174" x2="410" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="380" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="410" y="218" class="val">8</text><rect x="480" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="156" class="mono" text-anchor="middle">on</text><line x1="540" y1="174" x2="540" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="510" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="540" y="218" class="val">7</text><rect x="610" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="156" class="mono" text-anchor="middle">the</text><line x1="670" y1="174" x2="670" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="640" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="670" y="218" class="val">10</text><rect x="740" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="156" class="mono" text-anchor="middle">mat</text><line x1="800" y1="174" x2="800" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="770" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="800" y="218" class="val">6</text><text x="45" y="240" class="hdr">СЛОВАРЬ: 11 ЗАПИСЕЙ, ИНДЕКСЫ ПО АЛФАВИТУ</text><rect x="45" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="82" y="278" class="val">a</text><text x="82" y="298" class="idx">0</text><rect x="125" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="162" y="278" class="val">ate</text><text x="162" y="298" class="idx">1</text><rect x="205" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="242" y="278" class="val">bone</text><text x="242" y="298" class="idx">2</text><rect x="285" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="322" y="278" class="val">cat</text><text x="322" y="298" class="idx">3</text><rect x="365" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="402" y="278" class="val">dog</text><text x="402" y="298" class="idx">4</text><rect x="445" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="482" y="278" class="val">fish</text><text x="482" y="298" class="idx">5</text><rect x="525" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="562" y="278" class="val">mat</text><text x="562" y="298" class="idx">6</text><rect x="605" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="642" y="278" class="val">on</text><text x="642" y="298" class="idx">7</text><rect x="685" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="722" y="278" class="val">sat</text><text x="722" y="298" class="idx">8</text><rect x="765" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="802" y="278" class="val">sofa</text><text x="802" y="298" class="idx">9</text><rect x="845" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="882" y="278" class="val">the</text><text x="882" y="298" class="idx">10</text><text x="45" y="360" class="note">Два одинаковых слова дали два одинаковых индекса, поэтому и векторы у них одинаковы.</text>
<text x="45" y="392" class="note-em">На этом текст кончается: дальше работают только номера.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="520" y="128" class="hdr">ТАБЛИЦА E: 11 × 3</text>
<text x="640" y="152" class="idx">d₁</text>
<text x="720" y="152" class="idx">d₂</text>
<text x="800" y="152" class="idx">d₃</text>
<line x1="520" y1="160" x2="850" y2="160" class="rowline"></line><text x="520" y="186" class="val" text-anchor="start">a</text><text x="597" y="186" class="idx">0</text><text x="640" y="186" class="val" fill="#b9b5ae">−1,4052</text><text x="720" y="186" class="val" fill="#b9b5ae">−0,9765</text><text x="800" y="186" class="val" fill="#b9b5ae">0,1186</text><line x1="520" y1="194" x2="850" y2="194" class="rowline"></line><text x="520" y="214" class="val" text-anchor="start">ate</text><text x="597" y="214" class="idx">1</text><text x="640" y="214" class="val" fill="#b9b5ae">−1,8507</text><text x="720" y="214" class="val" fill="#b9b5ae">−0,3529</text><text x="800" y="214" class="val" fill="#b9b5ae">1,3248</text><line x1="520" y1="222" x2="850" y2="222" class="rowline"></line><text x="520" y="242" class="val" text-anchor="start">bone</text><text x="597" y="242" class="idx">2</text><text x="640" y="242" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="242" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="242" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="250" x2="850" y2="250" class="rowline"></line><rect x="514" y="251" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="270" class="val" text-anchor="start" font-weight="700">cat</text><text x="597" y="270" class="idx">3</text><text x="640" y="270" class="val">−0,8711</text><text x="720" y="270" class="val">0,5549</text><text x="800" y="270" class="val">−0,0594</text><line x1="520" y1="278" x2="850" y2="278" class="rowline"></line><text x="520" y="298" class="val" text-anchor="start">dog</text><text x="597" y="298" class="idx">4</text><text x="640" y="298" class="val" fill="#b9b5ae">−0,8711</text><text x="720" y="298" class="val" fill="#b9b5ae">0,5549</text><text x="800" y="298" class="val" fill="#b9b5ae">−0,0594</text><line x1="520" y1="306" x2="850" y2="306" class="rowline"></line><text x="520" y="326" class="val" text-anchor="start">fish</text><text x="597" y="326" class="idx">5</text><text x="640" y="326" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="326" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="326" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="334" x2="850" y2="334" class="rowline"></line><rect x="514" y="335" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="354" class="val" text-anchor="start" font-weight="700">mat</text><text x="597" y="354" class="idx">6</text><text x="640" y="354" class="val">−1,0857</text><text x="720" y="354" class="val">1,4859</text><text x="800" y="354" class="val">−1,0508</text><line x1="520" y1="362" x2="850" y2="362" class="rowline"></line><rect x="514" y="363" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="382" class="val" text-anchor="start" font-weight="700">on</text><text x="597" y="382" class="idx">7</text><text x="640" y="382" class="val">−1,4410</text><text x="720" y="382" class="val">−2,0457</text><text x="800" y="382" class="val">−1,6177</text><line x1="520" y1="390" x2="850" y2="390" class="rowline"></line><rect x="514" y="391" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="410" class="val" text-anchor="start" font-weight="700">sat</text><text x="597" y="410" class="idx">8</text><text x="640" y="410" class="val">−0,9714</text><text x="720" y="410" class="val">0,8235</text><text x="800" y="410" class="val">−0,5114</text><line x1="520" y1="418" x2="850" y2="418" class="rowline"></line><text x="520" y="438" class="val" text-anchor="start">sofa</text><text x="597" y="438" class="idx">9</text><text x="640" y="438" class="val" fill="#b9b5ae">−1,0857</text><text x="720" y="438" class="val" fill="#b9b5ae">1,4859</text><text x="800" y="438" class="val" fill="#b9b5ae">−1,0508</text><line x1="520" y1="446" x2="850" y2="446" class="rowline"></line><rect x="514" y="447" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="466" class="val" text-anchor="start" font-weight="700">the</text><text x="597" y="466" class="idx">10</text><text x="640" y="466" class="val">−1,4052</text><text x="720" y="466" class="val">−0,9765</text><text x="800" y="466" class="val">0,1186</text><line x1="520" y1="474" x2="850" y2="474" class="rowline"></line><text x="60" y="150" class="lbl-b">Индексы предложения</text><text x="60" y="190" class="mono">the → 10</text><text x="60" y="220" class="mono">cat → 3</text><text x="60" y="250" class="mono">sat → 8</text><text x="60" y="280" class="mono">on → 7</text><text x="60" y="310" class="mono">the → 10</text><text x="60" y="340" class="mono">mat → 6</text><text x="60" y="400" class="note">Номер строки</text>
<text x="60" y="426" class="note">равен индексу слова.</text>
<text x="60" y="466" class="note">Числа в таблице пока</text>
<text x="60" y="492" class="note">возьмём готовыми:</text>
<text x="60" y="518" class="note">они посчитаны в части 5.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="520" y="128" class="hdr">ТАБЛИЦА E: 11 × 3</text>
<text x="640" y="152" class="idx">d₁</text>
<text x="720" y="152" class="idx">d₂</text>
<text x="800" y="152" class="idx">d₃</text>
<line x1="520" y1="160" x2="850" y2="160" class="rowline"></line><text x="520" y="186" class="val" text-anchor="start">a</text><text x="597" y="186" class="idx">0</text><text x="640" y="186" class="val" fill="#b9b5ae">−1,4052</text><text x="720" y="186" class="val" fill="#b9b5ae">−0,9765</text><text x="800" y="186" class="val" fill="#b9b5ae">0,1186</text><line x1="520" y1="194" x2="850" y2="194" class="rowline"></line><text x="520" y="214" class="val" text-anchor="start">ate</text><text x="597" y="214" class="idx">1</text><text x="640" y="214" class="val" fill="#b9b5ae">−1,8507</text><text x="720" y="214" class="val" fill="#b9b5ae">−0,3529</text><text x="800" y="214" class="val" fill="#b9b5ae">1,3248</text><line x1="520" y1="222" x2="850" y2="222" class="rowline"></line><text x="520" y="242" class="val" text-anchor="start">bone</text><text x="597" y="242" class="idx">2</text><text x="640" y="242" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="242" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="242" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="250" x2="850" y2="250" class="rowline"></line><rect x="514" y="251" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="270" class="val" text-anchor="start" font-weight="700">cat</text><text x="597" y="270" class="idx">3</text><text x="640" y="270" class="val">−0,8711</text><text x="720" y="270" class="val">0,5549</text><text x="800" y="270" class="val">−0,0594</text><line x1="520" y1="278" x2="850" y2="278" class="rowline"></line><text x="520" y="298" class="val" text-anchor="start">dog</text><text x="597" y="298" class="idx">4</text><text x="640" y="298" class="val" fill="#b9b5ae">−0,8711</text><text x="720" y="298" class="val" fill="#b9b5ae">0,5549</text><text x="800" y="298" class="val" fill="#b9b5ae">−0,0594</text><line x1="520" y1="306" x2="850" y2="306" class="rowline"></line><text x="520" y="326" class="val" text-anchor="start">fish</text><text x="597" y="326" class="idx">5</text><text x="640" y="326" class="val" fill="#b9b5ae">−1,2813</text><text x="720" y="326" class="val" fill="#b9b5ae">0,5276</text><text x="800" y="326" class="val" fill="#b9b5ae">0,9475</text><line x1="520" y1="334" x2="850" y2="334" class="rowline"></line><text x="520" y="354" class="val" text-anchor="start">mat</text><text x="597" y="354" class="idx">6</text><text x="640" y="354" class="val" fill="#b9b5ae">−1,0857</text><text x="720" y="354" class="val" fill="#b9b5ae">1,4859</text><text x="800" y="354" class="val" fill="#b9b5ae">−1,0508</text><line x1="520" y1="362" x2="850" y2="362" class="rowline"></line><text x="520" y="382" class="val" text-anchor="start">on</text><text x="597" y="382" class="idx">7</text><text x="640" y="382" class="val" fill="#b9b5ae">−1,4410</text><text x="720" y="382" class="val" fill="#b9b5ae">−2,0457</text><text x="800" y="382" class="val" fill="#b9b5ae">−1,6177</text><line x1="520" y1="390" x2="850" y2="390" class="rowline"></line><text x="520" y="410" class="val" text-anchor="start">sat</text><text x="597" y="410" class="idx">8</text><text x="640" y="410" class="val" fill="#b9b5ae">−0,9714</text><text x="720" y="410" class="val" fill="#b9b5ae">0,8235</text><text x="800" y="410" class="val" fill="#b9b5ae">−0,5114</text><line x1="520" y1="418" x2="850" y2="418" class="rowline"></line><text x="520" y="438" class="val" text-anchor="start">sofa</text><text x="597" y="438" class="idx">9</text><text x="640" y="438" class="val" fill="#b9b5ae">−1,0857</text><text x="720" y="438" class="val" fill="#b9b5ae">1,4859</text><text x="800" y="438" class="val" fill="#b9b5ae">−1,0508</text><line x1="520" y1="446" x2="850" y2="446" class="rowline"></line><text x="520" y="466" class="val" text-anchor="start">the</text><text x="597" y="466" class="idx">10</text><text x="640" y="466" class="val" fill="#b9b5ae">−1,4052</text><text x="720" y="466" class="val" fill="#b9b5ae">−0,9765</text><text x="800" y="466" class="val" fill="#b9b5ae">0,1186</text><line x1="520" y1="474" x2="850" y2="474" class="rowline"></line><text x="60" y="150" class="lbl-b">index(cat) = 3</text><rect x="60" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="119" y="205" class="val">−0,8711</text><rect x="186" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="245" y="205" class="val">0,5549</text><rect x="312" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="371" y="205" class="val">−0,0594</text><text x="60" y="256" class="note">Форма результата: 1 × 3.</text>
<text x="60" y="292" class="lbl-b">index(mat) = 6</text><rect x="60" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="119" y="347" class="val">−1,0857</text><rect x="186" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="245" y="347" class="val">1,4859</text><rect x="312" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="371" y="347" class="val">−1,0508</text><text x="60" y="398" class="note">Форма та же, числа другие.</text>
<text x="60" y="440" class="note-em">Поменяются числа в строке,</text>
<text x="60" y="466" class="note-em">поменяется представление слова.</text>
<text x="60" y="492" class="note-em">Индекс при этом останется 3.</text>
<path d="M 200 236 C 320 236, 380 210, 508 200" class="arw" marker-end="url(#lkGreen)"></path></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><rect x="90" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="146" class="mono" text-anchor="middle">the</text><line x1="150" y1="164" x2="150" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="120" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="150" y="208" class="val">10</text><rect x="220" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="146" class="mono" text-anchor="middle">cat</text><line x1="280" y1="164" x2="280" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="250" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="280" y="208" class="val">3</text><rect x="350" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="146" class="mono" text-anchor="middle">sat</text><line x1="410" y1="164" x2="410" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="380" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="410" y="208" class="val">8</text><rect x="480" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="146" class="mono" text-anchor="middle">on</text><line x1="540" y1="164" x2="540" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="510" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="540" y="208" class="val">7</text><rect x="610" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="146" class="mono" text-anchor="middle">the</text><line x1="670" y1="164" x2="670" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="640" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="670" y="208" class="val">10</text><rect x="740" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="146" class="mono" text-anchor="middle">mat</text><line x1="800" y1="164" x2="800" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="770" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="800" y="208" class="val">6</text><text x="330" y="266" class="hdr">МАТРИЦА ПРЕДЛОЖЕНИЯ: 6 × 3</text><text x="320" y="305" class="val" text-anchor="end">the</text><rect x="362" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="305" class="val">−1,4052</text><rect x="474" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="305" class="val">−0,9765</text><rect x="586" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="305" class="val">0,1186</text><text x="320" y="347" class="val" text-anchor="end">cat</text><rect x="362" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="347" class="val">−0,8711</text><rect x="474" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="347" class="val">0,5549</text><rect x="586" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="347" class="val">−0,0594</text><text x="320" y="389" class="val" text-anchor="end">sat</text><rect x="362" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="389" class="val">−0,9714</text><rect x="474" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="389" class="val">0,8235</text><rect x="586" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="389" class="val">−0,5114</text><text x="320" y="431" class="val" text-anchor="end">on</text><rect x="362" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="431" class="val">−1,4410</text><rect x="474" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="431" class="val">−2,0457</text><rect x="586" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="431" class="val">−1,6177</text><text x="320" y="473" class="val" text-anchor="end">the</text><rect x="362" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="473" class="val">−1,4052</text><rect x="474" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="473" class="val">−0,9765</text><rect x="586" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="473" class="val">0,1186</text><text x="320" y="515" class="val" text-anchor="end">mat</text><rect x="362" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="515" class="val">−1,0857</text><rect x="474" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="515" class="val">1,4859</text><rect x="586" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="515" class="val">−1,0508</text><text x="60" y="320" class="lbl-b">Что получилось</text>
<text x="60" y="358" class="note">6 токенов × 3 числа</text>
<text x="60" y="386" class="note">= 18 чисел.</text>
<text x="60" y="428" class="note">Первая и пятая строки</text>
<text x="60" y="456" class="note">совпадают: это одно</text>
<text x="60" y="484" class="note">и то же слово the.</text>
<text x="60" y="526" class="note-em">Такую матрицу и получает</text>
<text x="60" y="552" class="note-em">на вход любая модель.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="60" y="150" class="hdr">ONE-HOT СЛОВА cat: 1 × 11</text><rect x="60" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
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
<text x="88" y="352" class="note">Каждый выход: сумма 11 произведений,</text>
<text x="88" y="380" class="note">но 10 слагаемых умножаются на ноль.</text>
<text x="88" y="420" class="note">Всего 33 умножения ради 3 чисел,</text>
<text x="88" y="448" class="note">которые и так лежат в строке 3.</text>
<text x="88" y="484" class="note-em">Поэтому на практике делают lookup.</text>
<rect x="480" y="270" width="420" height="230" rx="12" class="box-grn"></rect>
<text x="508" y="312" class="lbl-b">Результат совпадает со строкой</text><rect x="508" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="567" y="365" class="val">−0,8711</text><rect x="634" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="693" y="365" class="val">0,5549</text><rect x="760" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="819" y="365" class="val">−0,0594</text><text x="508" y="424" class="note">Целое предложение считается так же:</text>
<text x="508" y="452" class="note">(6 × 11) · (11 × 3) = 6 × 3.</text>
<text x="508" y="484" class="note">One-hot нигде не хранится: он нужен только,</text>
<text x="508" y="512" class="note">чтобы объяснить, что делает lookup.</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">ОБЪЕКТ</text>
<text x="440" y="150" class="hdr">НАШ КОРПУС</text>
<text x="680" y="150" class="hdr">|V| = 50 000, D = 300</text>
<line x1="70" y1="162" x2="900" y2="162" class="rowline"></line><text x="70" y="202" class="note">таблица E</text>
<text x="440" y="202" class="val" text-anchor="start">11 × 3 = 33</text>
<text x="680" y="202" class="val" text-anchor="start">50 000 × 300 = 15 000 000</text>
<line x1="70" y1="220" x2="900" y2="220" class="rowline"></line><text x="70" y="256" class="note">вектор одного слова</text>
<text x="440" y="256" class="val" text-anchor="start">1 × 3</text>
<text x="680" y="256" class="val" text-anchor="start">1 × 300</text>
<line x1="70" y1="274" x2="900" y2="274" class="rowline"></line><text x="70" y="310" class="note">предложение из 6 токенов</text>
<text x="440" y="310" class="val" text-anchor="start">6 × 3 = 18</text>
<text x="680" y="310" class="val" text-anchor="start">6 × 300 = 1800</text>
<line x1="70" y1="328" x2="900" y2="328" class="rowline"></line><text x="70" y="364" class="note">one-hot того же предложения</text>
<text x="440" y="364" class="val" text-anchor="start">6 × 11 = 66</text>
<text x="680" y="364" class="val" text-anchor="start">6 × 50 000 = 300 000</text>
<line x1="70" y1="382" x2="900" y2="382" class="rowline"></line><text x="70" y="450" class="note-em">Словарь влияет только на высоту таблицы. Ширина D настраивается отдельно,</text>
<text x="70" y="478" class="note-em">и она определяет, сколько чисел увидит модель на каждом слове.</text>
<text x="70" y="524" class="note">Дальше по статье D = 3, чтобы всю таблицу можно было выписать целиком.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Предложение из корпуса</h4>
      <p>Берём пятое предложение: the cat sat on the mat</p><p class="stage-context">Числа в таблице E настоящие: это векторы, которые получатся в части 5 после разложения матрицы PPMI.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Словарь превращает слова в номера</h4>
      <p>Одиннадцать слов корпуса, индексы розданы по алфавиту</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Токены становятся индексами</h4>
      <p>the cat sat on the mat → 10, 3, 8, 7, 10, 6</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Таблица E: одна строка на слово</h4>
      <p>11 строк и 3 столбца, всего 33 числа</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Строка E[3]: вектор слова cat</h4>
      <p>Из 33 чисел таблицы модель берёт ровно три</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Всё предложение: матрица 6 × 3</h4>
      <p>Шесть индексов дают шесть строк; 18 чисел вместо 66</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>То же самое как умножение матриц</h4>
      <p>One-hot 1 × 11, умноженный на E 11 × 3, даёт ту же строку</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Шаг 8 · схема</div>
      <h4>Как это выглядит на настоящем словаре</h4>
      <p>Растёт число строк, а длина вектора остаётся прежней</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Индексы раздаются по алфавиту только для удобства: любая другая нумерация работала бы так же.</p>

---

## Часть 2. One-hot: правильный идентификатор, плохая геометрия

<p>До обучаемых эмбеддингов есть очевидный вариант: дать каждому слову свою координату. В нашем словаре из 11 слов у <code>cat</code> индекс 3, поэтому его вектор равен <code>[0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0]</code>. Такое представление называют <span class="term">one-hot</span>.</p>

<p>Такое представление отвечает на вопрос «какое это слово?», но не отвечает на вопрос «на что оно похоже?». Любые два разных one-hot-вектора ортогональны: скалярное произведение равно нулю, а евклидово расстояние между ними всегда одинаково.</p>

<div class="callout-red"><strong>Проблема:</strong> при словаре из 50 000 слов каждый вектор имеет 50 000 координат, но полезна только одна. К тому же расстояние <code>cat ↔ dog</code> ничем не отличается от <code>cat ↔ table</code>.</div>

<p>В нашем словаре из 11 слов <code>cat</code> получает единицу на позиции 3, а <code>dog</code> на позиции 4. Длина вектора равна размеру словаря, и это первая проблема: форма представления растёт вместе с языком.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Объект</th><th>Форма при <code>|V| = 11</code></th><th>Форма при <code>|V| = 50 000</code></th><th>Полезных чисел</th></tr></thead><tbody>
<tr><td>one-hot одного слова</td><td><code>1 × 11</code></td><td><code>1 × 50 000</code></td><td>1</td></tr>
<tr><td>предложение из 6 токенов</td><td><code>6 × 11</code> = 66 ячеек</td><td><code>6 × 50 000</code> = 300 000</td><td>6</td></tr>
<tr><td>батч из 1000 токенов</td><td><code>1000 × 11</code></td><td><code>1000 × 50 000</code> = 50 млн</td><td>1000</td></tr>
<tr><td>плотные векторы, <code>D = 300</code></td><td><code>1000 × 3</code></td><td><code>1000 × 300</code> = 300 000</td><td>все</td></tr>
</tbody></table></div>

<div class="stage" id="stageC02" tabindex="0">
  <div class="stage-figure">
<svg id="oneHotViz" data-part="" viewBox="0 156 960 380" role="img" aria-label="Пошаговая визуализация: one-hot векторы и их проблемы"><style>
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
<text x="254" y="216" class="tok-label" font-size="15">Ваша модель</text>
<text x="254" y="236" class="tok-label" font-size="14" fill="#5E5850">(например, нейросеть)</text><text x="540" y="240" class="head">Главный вопрос</text>
<line x1="540" y1="250" x2="724" y2="250" stroke="#111111" stroke-width="1"></line>
<text x="540" y="312" class="caption-red">Как получить полезные представления слов?</text>
<line x1="528" y1="322" x2="372" y2="322" class="redarrow" marker-end="url(#ohRed)"></line></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="128" y="345" class="word">dog</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell"></rect><text x="202" y="345" class="bit">0</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell-hot"></rect><text x="242" y="345" class="bit-hot">1</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><line x1="242" y1="262" x2="242" y2="326" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<text x="242" y="250" class="cap">Одна позиция равна 1, остальные 0</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><line x1="242" y1="222" x2="242" y2="284" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<text x="242" y="210" class="cap">Одна позиция равна 1, остальные 0</text>
<text x="560" y="312" class="note">У каждого слова своя уникальная позиция.</text>
<text x="560" y="334" class="note">Векторы не делят общие координаты, поэтому</text>
<text x="560" y="356" class="note">это лишь метки, дискретные номера.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text>
<line x1="152" y1="416" x2="372" y2="416" class="dimarrow" marker-start="url(#ohGray)" marker-end="url(#ohGray)"></line>
<text x="262" y="436" class="dimtext">Размерность вектора =</text>
<text x="262" y="454" class="dimtext">размер словаря</text><text x="560" y="320" class="note">Добавим слово в словарь, и</text>
<text x="560" y="342" class="note">каждый one-hot вектор станет</text>
<text x="560" y="364" class="note">длиннее ещё на одну координату.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><text x="540" y="240" class="head">Проблемы</text>
<line x1="540" y1="250" x2="660" y2="250" stroke="#111111" stroke-width="1"></line>
<circle cx="548" cy="300" r="2.5" fill="#111"></circle>
<text x="562" y="305" class="item">Вектор слишком большой</text>
<text x="562" y="346" class="note">В реальном словаре десятки</text>
<text x="562" y="368" class="note">тысяч слов (часто 50 тыс. и больше),</text>
<text x="562" y="390" class="note">поэтому каждый вектор огромен</text>
<text x="562" y="412" class="note">и почти полностью состоит из нулей.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><text x="540" y="232" class="head">Проблемы</text>
<line x1="540" y1="242" x2="660" y2="242" stroke="#111111" stroke-width="1"></line>
<circle cx="548" cy="284" r="2.5" fill="#9a958d"></circle>
<text x="562" y="289" class="item-muted">Вектор слишком большой</text>
<circle cx="548" cy="320" r="2.5" fill="#111"></circle>
<text x="562" y="325" class="item">Векторы ничего не знают о <tspan fill="#C30B0A">смысле</tspan></text>
<text x="562" y="356" class="note"><tspan font-family="'Courier New',monospace" fill="#111">cat</tspan> так же близко к <tspan font-family="'Courier New',monospace" fill="#111">dog</tspan></text>
<text x="562" y="378" class="note">как и к <tspan font-family="'Courier New',monospace" fill="#111">table</tspan>.</text>
<line x1="600" y1="432" x2="555" y2="500" class="grayedge"></line>
<line x1="600" y1="432" x2="700" y2="498" class="grayedge"></line>
<line x1="555" y1="500" x2="700" y2="498" class="grayedge"></line>
<circle cx="600" cy="432" r="6" fill="#73B222"></circle>
<circle cx="555" cy="500" r="6" fill="#73B222"></circle>
<circle cx="700" cy="498" r="6" fill="#73B222"></circle>
<text x="600" y="420" class="cap" font-family="'Courier New',monospace" fill="#111">dog</text>
<text x="540" y="516" class="cap" font-family="'Courier New',monospace" fill="#111">cat</text>
<text x="716" y="514" class="cap" font-family="'Courier New',monospace" fill="#111">table</text>
<text x="562" y="533" class="cap" fill="#5E5850" text-anchor="start">Расстояние между любой парой одинаково (√2).</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="90" y="252" class="cap" text-anchor="start">One-hot: длинный, разреженный</text><rect x="87" y="284" width="204" height="32" rx="3" class="ohbox"></rect><rect x="90" y="287" width="18" height="26" class="cell"></rect><text x="99" y="300" class="bit">0</text><rect x="108" y="287" width="18" height="26" class="cell"></rect><text x="117" y="300" class="bit">0</text><rect x="126" y="287" width="18" height="26" class="cell"></rect><text x="135" y="300" class="bit">0</text><rect x="144" y="287" width="18" height="26" class="cell"></rect><text x="153" y="300" class="bit">0</text><rect x="162" y="287" width="18" height="26" class="cell"></rect><text x="171" y="300" class="bit">0</text><rect x="180" y="287" width="18" height="26" class="cell-hot"></rect><text x="189" y="300" class="bit-hot">1</text><rect x="198" y="287" width="18" height="26" class="cell"></rect><text x="207" y="300" class="bit">0</text><rect x="216" y="287" width="18" height="26" class="cell"></rect><text x="225" y="300" class="bit">0</text><rect x="234" y="287" width="18" height="26" class="cell"></rect><text x="243" y="300" class="bit">0</text><rect x="252" y="287" width="18" height="26" class="cell"></rect><text x="261" y="300" class="bit">0</text><rect x="270" y="287" width="18" height="26" class="cell"></rect><text x="279" y="300" class="bit">0</text><line x1="312" y1="300" x2="356" y2="300" stroke="#73B222" stroke-width="2" marker-end="url(#ohGreen)"></line>
<text x="334" y="286" class="cap">обучаем</text>
<text x="370" y="252" class="cap" text-anchor="start">Эмбеддинг: короткий, плотный</text>
<rect x="368" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="388" y="300" class="bit" fill="#3d6310" font-size="13">0.71</text>
<rect x="410" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="430" y="300" class="bit" fill="#3d6310" font-size="13">-0.4</text>
<rect x="452" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="472" y="300" class="bit" fill="#3d6310" font-size="13">0.93</text>
<rect x="494" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="514" y="300" class="bit" fill="#3d6310" font-size="13">0.18</text>
<text x="448" y="346" class="cap">(условные значения)</text>
<text x="600" y="240" class="head">Дальше</text>
<line x1="600" y1="250" x2="724" y2="250" stroke="#111111" stroke-width="1"></line>
<circle cx="608" cy="292" r="2.5" fill="#111"></circle><text x="622" y="297" class="item">Дистрибутивная семантика</text>
<circle cx="608" cy="324" r="2.5" fill="#111"></circle><text x="622" y="329" class="item">Count-based методы</text>
<circle cx="608" cy="356" r="2.5" fill="#111"></circle><text x="622" y="361" class="item">PPMI и разложение</text>
<circle cx="608" cy="388" r="2.5" fill="#111"></circle><text x="622" y="393" class="item">LSA и tf-idf</text>
<text x="600" y="436" class="note-green">Все эти методы строят плотные векторы,</text>
<text x="600" y="458" class="note-green">в которых похожие слова оказываются рядом.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Пайплайн уже понятен…</h4>
      <p>…но откуда вообще берутся векторы слов?</p><p class="stage-context">Числа под схемой посчитаны на словаре из 11 слов сквозного корпуса.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Идея one-hot</h4>
      <p>Все координаты равны 0, кроме одной единицы</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Одно слово, одна позиция</h4>
      <p>Каждое слово получает свою позицию: пока это только идентификаторы</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Длина = размер словаря</h4>
      <p>Длина каждого вектора равна числу слов в словаре</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Проблема 1: слишком большой вектор</h4>
      <p>Реальные словари огромны, поэтому one-hot векторы длинные и разреженные</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Проблема 2: нет информации о смысле</h4>
      <p>Любые разные one-hot векторы равноудалены, сходство слов в них не отражается</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>Какой вектор нам нужен</h4>
      <p>Нужны короткие плотные векторы, где похожие слова находятся рядом</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">One-hot задуман как идентификатор слова, а не как мера похожести, поэтому ортогональность заложена в нём по определению.</p>

<div class="stage" id="stageC03" tabindex="0">
  <div class="stage-figure">
<svg id="onehotNumViz" data-part="" viewBox="0 102 960 424" role="img" aria-label="Пошаговый числовой пример: геометрия one-hot"><style>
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
<g id="scene"><text x="60" y="130" class="hdr">ПОЗИЦИЯ</text><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">dog</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="462" y="235" class="val">1</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="235" class="val">0</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="296" class="val" text-anchor="start">mat</text><rect x="150" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="295" class="val">0</text><rect x="220" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="295" class="val">0</text><rect x="290" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="295" class="val">0</text><rect x="360" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="295" class="val">0</text><rect x="430" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="295" class="val">0</text><rect x="500" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="295" class="val">0</text><rect x="570" y="270" width="64" height="38" rx="6" class="cell-hot"></rect><text x="602" y="295" class="val">1</text><rect x="640" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="295" class="val">0</text><rect x="710" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="295" class="val">0</text><rect x="780" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="295" class="val">0</text><rect x="850" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="295" class="val">0</text><text x="60" y="350" class="note">У cat единица на позиции 3, у dog на 4, у mat на 6.</text>
<text x="60" y="382" class="note">Все остальные 10 чисел в каждом векторе равны нулю.</text>
<text x="60" y="426" class="note-em">Вопрос «какое это слово» решён. Дальше проверим вопрос «на что оно похоже».</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">dog</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="462" y="235" class="val">1</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="235" class="val">0</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="300" class="hdr">ПОЭЛЕМЕНТНОЕ ПРОИЗВЕДЕНИЕ</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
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
<text x="88" y="482" class="note">Единицы стоят на разных позициях, поэтому произведение любой пары слов нулевое.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">mat</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="235" class="val">0</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="602" y="235" class="val">1</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="300" class="hdr">РАЗНОСТЬ cat − mat</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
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
<text x="88" y="480" class="note">то же и для cat − dog, и для любой пары</text>
<rect x="500" y="400" width="400" height="110" rx="12" class="box-red"></rect>
<text x="528" y="442" class="lbl-b">Все слова равноудалены</text>
<text x="528" y="480" class="note">Кошка к собаке не ближе, чем к коврику.</text></g>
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
<text x="550" y="326" class="val">1,0000</text><text x="620" y="220" class="note">Матрица похожести</text>
<text x="620" y="248" class="note">получилась единичной:</text>
<text x="620" y="276" class="note">кроме «слово похоже</text>
<text x="620" y="304" class="note">само на себя»,</text>
<text x="620" y="332" class="note">информации нет.</text>
<text x="120" y="420" class="note">Косинус равен скалярному произведению, делённому на нормы: 0 / (1 · 1) = 0.</text>
<text x="120" y="452" class="note-em">Проблема не в формуле похожести, а в содержимом вектора.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="150" class="hdr">ПАРА</text><text x="400" y="150" class="hdr">ONE-HOT</text><text x="640" y="150" class="hdr">СЧЁТЧИКИ КОНТЕКСТА (ЧАСТЬ 3)</text>
<line x1="90" y1="162" x2="900" y2="162" class="rowline"></line><text x="90" y="206" class="val" text-anchor="start">cat–dog</text>
<text x="400" y="206" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<text x="640" y="206" class="val" text-anchor="start" fill="#4d7a14">0,9853</text>
<line x1="90" y1="224" x2="900" y2="224" class="rowline"></line><text x="90" y="260" class="val" text-anchor="start">cat–mat</text>
<text x="400" y="260" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<text x="640" y="260" class="val" text-anchor="start" fill="#4d7a14">0,7454</text>
<line x1="90" y1="278" x2="900" y2="278" class="rowline"></line><text x="90" y="314" class="val" text-anchor="start">cat–the</text>
<text x="400" y="314" class="val" text-anchor="start" fill="#C30B0A">0,0000</text>
<text x="640" y="314" class="val" text-anchor="start" fill="#4d7a14">0,4750</text>
<line x1="90" y1="332" x2="900" y2="332" class="rowline"></line><text x="90" y="400" class="note">Формула косинуса та же самая. Изменится только то, что записано в координатах:</text>
<text x="90" y="432" class="note">вместо «я слово номер 3» там «рядом со мной 5 раз стояло the и 3 раза sat».</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="150" class="hdr">ЧТО ХРАНИМ</text><text x="480" y="150" class="hdr">ONE-HOT</text><text x="700" y="150" class="hdr">ПЛОТНЫЕ ВЕКТОРЫ</text>
<line x1="90" y1="162" x2="900" y2="162" class="rowline"></line><text x="90" y="200" class="note">наш корпус, 6 токенов</text>
<text x="480" y="200" class="val" text-anchor="start" fill="#C30B0A">6 × 11 = 66</text>
<text x="700" y="200" class="val" text-anchor="start" fill="#4d7a14">6 × 3 = 18</text>
<line x1="90" y1="218" x2="900" y2="218" class="rowline"></line><text x="90" y="252" class="note">словарь 50 000, 6 токенов</text>
<text x="480" y="252" class="val" text-anchor="start" fill="#C30B0A">6 × 50 000 = 300 000</text>
<text x="700" y="252" class="val" text-anchor="start" fill="#4d7a14">6 × 300 = 1800</text>
<line x1="90" y1="270" x2="900" y2="270" class="rowline"></line><text x="90" y="304" class="note">батч 1000 токенов</text>
<text x="480" y="304" class="val" text-anchor="start" fill="#C30B0A">50 000 000 ячеек</text>
<text x="700" y="304" class="val" text-anchor="start" fill="#4d7a14">300 000 чисел</text>
<line x1="90" y1="322" x2="900" y2="322" class="rowline"></line><text x="90" y="356" class="note">полезных чисел в батче</text>
<text x="480" y="356" class="val" text-anchor="start" fill="#C30B0A">1000 единиц</text>
<text x="700" y="356" class="val" text-anchor="start" fill="#4d7a14">все 300 000</text>
<line x1="90" y1="374" x2="900" y2="374" class="rowline"></line><text x="90" y="450" class="note-em">В 166,7 раза меньше памяти, и при этом каждое число что-то означает.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · числовой пример</div>
      <h4>Три слова в кодировке one-hot</h4>
      <p>Длина вектора равна размеру словаря: 11 чисел, одна единица</p><p class="stage-context">Все значения точные: у one-hot скалярное произведение разных слов равно нулю по построению.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · числовой пример</div>
      <h4>Скалярное произведение</h4>
      <p>cat · dog: перемножаем поэлементно и складываем</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · числовой пример</div>
      <h4>Расстояние между словами</h4>
      <p>Разность двух one-hot имеет ровно две ненулевые координаты</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · числовой пример</div>
      <h4>Матрица косинусов</h4>
      <p>Единица на диагонали, ноль в остальных клетках, и так для всех 55 пар</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · числовой пример</div>
      <h4>Что даст следующий шаг статьи</h4>
      <p>Те же пары, но вектор заполнен счётчиками контекста, а не идентификатором</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · числовой пример</div>
      <h4>Сколько это стоит по памяти</h4>
      <p>Почти всё место, которое занимает one-hot, уходит на нули</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Ортогональность one-hot заложена в определении кодировки: она задумана как идентификатор.</p>

---

## Часть 3. Дистрибутивная гипотеза: смысл ищем в контексте

<p>Как заставить числа отражать смысл? Не будем вручную описывать «кошачесть», «животность» или «предметность». Вместо этого посмотрим, <strong>в каких окружениях появляется слово</strong>.</p>

<p>Дистрибутивная гипотеза говорит: слова, встречающиеся в похожих контекстах, обычно имеют похожие значения. Если два слова часто стоят рядом с одинаковыми соседями, их строки в матрице контекстов должны стать похожими.</p>

<p>Мы больше не кодируем само имя слова. Мы кодируем <strong>его поведение в корпусе</strong>. Поэтому сведения о смысле берутся не из словаря, а из статистики употребления.</p>

<p>Переведём гипотезу в счёт. Возьмём окно <code>±2</code>: соседями слова считаем два слова слева и два справа внутри предложения. Тогда <strong>профилем слова</strong> становится строка длины <code>|V| = 11</code>, в которой записано, сколько раз каждое другое слово оказалось его соседом.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th><th>сумма</th></tr></thead><tbody><tr><th>cat</th><td>4</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>5</td><td><strong>18</strong></td></tr><tr><th>dog</th><td>5</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>4</td><td><strong>18</strong></td></tr><tr><th>mat</th><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td><strong>6</strong></td></tr><tr><th>the</th><td style="color:#b9b5ae">0</td><td>6</td><td>1</td><td>5</td><td>4</td><td>2</td><td>2</td><td>3</td><td>6</td><td>1</td><td style="color:#b9b5ae">0</td><td><strong>30</strong></td></tr></tbody></table></div>

<p>Строки <code>cat</code> и <code>dog</code> почти совпадают: оба слова стоят между артиклем и глаголом. Строка <code>mat</code> устроена иначе: рядом с ней <code>on</code>, а не <code>sat</code>. Так фраза «слова с похожими соседями похожи по смыслу» записывается числами.</p>

<div class="stage" id="stageC04" tabindex="0">
  <div class="stage-figure">
<svg id="distHypViz" data-part="" viewBox="0 131 960 391" role="img" aria-label="Пошаговая визуализация: дистрибутивная гипотеза"><style>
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
<g id="scene"><text x="90" y="250" class="story">Знаете, что означает слово <tspan class="tz-red">tezgüino</tspan>?</text>
<text x="180" y="300" class="smallgray">(предположим, что нет)</text>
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
<g id="scene"><text x="80" y="186" class="lead">Теперь посмотрим, в каких фразах встречается это слово:</text>
<text x="110" y="244" class="story">Бутылка <tspan class="tz-red">tezgüino</tspan> стоит на столе.</text>
<text x="110" y="282" class="story">Всем нравится <tspan class="tz-red">tezgüino</tspan>.</text>
<text x="110" y="320" class="story">От <tspan class="tz-red">tezgüino</tspan> можно опьянеть.</text>
<text x="110" y="358" class="story">Мы делаем <tspan class="tz-red">tezgüino</tspan> из кукурузы.</text>
<text x="80" y="430" class="story" font-size="20">Теперь можно догадаться, что означает <tspan class="tz-red">tezgüino</tspan>?</text>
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
<g id="scene"><text x="100" y="232" class="story">Бутылка <tspan class="tz-grn">tezgüino</tspan> стоит на столе.</text>
<text x="100" y="268" class="story">Всем нравится <tspan class="tz-grn">tezgüino</tspan>.</text>
<text x="100" y="304" class="story">От <tspan class="tz-grn">tezgüino</tspan> можно опьянеть.</text>
<text x="100" y="340" class="story">Мы делаем <tspan class="tz-grn">tezgüino</tspan> из кукурузы.</text>
<line x1="470" y1="285" x2="525" y2="285" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="545" y="278" class="result-grn"><tspan class="tz-grn" font-weight="700">tezgüino</tspan> похоже на</text>
<text x="545" y="300" class="result-grn">алкогольный напиток из кукурузы</text>
<rect x="100" y="430" width="500" height="42" rx="5" class="gbox"></rect>
<text x="120" y="456" class="boxlabel" fill="#5E8F1A">Контекст помогает восстановить значение!</text>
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
<g id="scene"><text x="430" y="360" text-anchor="middle" class="bigq">Как мы это сделали?</text>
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
<g id="scene"><text x="100" y="214" class="blank">(1) Бутылка _______ стоит на столе.</text>
<text x="100" y="258" class="blank">(2) Всем нравится _______.</text>
<text x="100" y="302" class="blank">(3) От _______ можно опьянеть.</text>
<text x="100" y="346" class="blank">(4) Мы делаем _______ из кукурузы.</text>
<text x="600" y="250" class="note" font-size="17">Какие другие слова</text>
<text x="600" y="276" class="note" font-size="17">подходят к этим контекстам?</text>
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
<text x="90" y="158" class="ctx-faded">(1) Бутылка _______ стоит на столе.</text>
<text x="90" y="180" class="ctx-faded">(2) Всем нравится _______.</text>
<text x="90" y="202" class="ctx-faded">(3) От _______ можно опьянеть.</text>
<text x="90" y="224" class="ctx-faded">(4) Мы делаем _______ из кукурузы.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">громко</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">моторное масло</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">тортильи</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><text x="216" y="444" class="tword">вино</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><line x1="455" y1="291" x2="420" y2="291" class="grayarrow" marker-end="url(#dhGray)"></line>
<text x="462" y="296" class="ann">четыре контекста</text>
<line x1="455" y1="372" x2="418" y2="384" class="grayarrow" marker-end="url(#dhGray)"></line>
<text x="462" y="356" class="ann">каждая строка показывает,</text>
<text x="462" y="376" class="ann">где слово может встречаться:</text>
<text x="462" y="396" class="ann">1 = подходит, 0 = не подходит</text>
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
<text x="90" y="158" class="ctx-faded">(1) Бутылка _______ стоит на столе.</text>
<text x="90" y="180" class="ctx-faded">(2) Всем нравится _______.</text>
<text x="90" y="202" class="ctx-faded">(3) От _______ можно опьянеть.</text>
<text x="90" y="224" class="ctx-faded">(4) Мы делаем _______ из кукурузы.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><rect x="232" y="310" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">громко</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">моторное масло</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">тортильи</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><rect x="232" y="430" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="444" class="tword">вино</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><text x="560" y="392" class="boxlabel">Эти строки <tspan font-weight="700">почти одинаковы</tspan></text>
<line x1="560" y1="400" x2="612" y2="400" class="uline"></line>
<text x="560" y="430" class="note">tezgüino = 1 1 1 1, вино = 1 1 1 0</text>
<text x="560" y="462" class="note">А слово <tspan font-family="'Courier New',monospace">громко</tspan> = 0 0 0 0: профиль совсем другой.</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) Бутылка _______ стоит на столе.</text>
<text x="90" y="180" class="ctx-faded">(2) Всем нравится _______.</text>
<text x="90" y="202" class="ctx-faded">(3) От _______ можно опьянеть.</text>
<text x="90" y="224" class="ctx-faded">(4) Мы делаем _______ из кукурузы.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><rect x="232" y="310" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">громко</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">моторное масло</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">тортильи</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><rect x="232" y="430" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="444" class="tword">вино</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><rect x="460" y="294" width="448" height="46" rx="6" class="gbox"></rect>
<text x="478" y="323" class="boxlabel">Это <tspan font-weight="700">дистрибутивная гипотеза</tspan></text>
<line x1="640" y1="340" x2="640" y2="418" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="470" y="432" class="note">строки</text>
<line x1="470" y1="439" x2="512" y2="439" class="uline"></line>
<text x="470" y="454" class="note">похожи</text>
<line x1="548" y1="444" x2="612" y2="444" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="630" y="432" class="note">значения слов</text>
<line x1="630" y1="439" x2="700" y2="439" class="uline"></line>
<text x="630" y="454" class="note">тоже похожи</text>
<text x="560" y="492" class="result-grn" font-style="italic">Работает ли эта идея?</text></g>
</g><g data-key="s8" data-only="1">
<g id="scene"><rect x="120" y="232" width="6" height="52" class="hl-bar"></rect>
<rect x="126" y="232" width="714" height="52" class="hl-bg"></rect>
<text x="150" y="264" class="boxlabel">Слова в <tspan font-weight="700">похожих контекстах</tspan> обычно имеют <tspan font-weight="700">похожие значения</tspan>.</text>
<text x="150" y="306" class="smallgray">(Harris 1954, Firth 1957)</text>
<text x="120" y="368" class="head">Главная идея</text>
<line x1="120" y1="376" x2="208" y2="376" class="uline"></line>
<rect x="120" y="388" width="6" height="40" class="hl-bar"></rect>
<rect x="126" y="388" width="600" height="40" class="hl-bg"></rect>
<text x="150" y="413" class="boxlabel">Упаковать информацию о контекстах слова в его вектор.</text>
<text x="120" y="476" class="note" font-size="16">Дальше разберём, как это сделать: счётчики контекстов, PPMI и разложение.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Незнакомое слово</h4>
      <p>Смысл слов кажется очевидным, пока не встретится совершенно новое слово</p><p class="stage-context">Профили и косинусы посчитаны на сквозном корпусе с окном ±2.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Смотрим на контекст</h4>
      <p>Одно незнакомое слово встречается в нескольких разных фразах</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Значение становится понятнее</h4>
      <p>Даже без определения по соседям можно приблизительно восстановить смысл</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Откуда мы это поняли?</h4>
      <p>Определения не было, значение восстановилось из контекстов</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Превращаем контексты в шаблоны</h4>
      <p>Уберём слово: какие другие слова могли бы стоять на его месте?</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Строим таблицу контекстов</h4>
      <p>Для каждого слова отмечаем: 1, если подходит к контексту, 0, если не подходит</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>Похожие слова дают похожие строки</h4>
      <p>tezgüino и «вино» имеют почти одинаковый контекстный профиль</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Шаг 8 · схема</div>
      <h4>Главный переход</h4>
      <p>Если слова подходят к одинаковым контекстам, их значения могут быть похожи</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">Шаг 9 · схема</div>
      <h4>Дистрибутивная гипотеза</h4>
      <p>Эта идея лежит в основе современных векторных представлений слов</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Ширина окна: первая настройка метода. Узкое окно ловит синтаксис, широкое ловит тему.</p>

<div class="stage" id="stageC05" tabindex="0">
  <div class="stage-figure">
<svg id="cosineViz" data-part="" viewBox="0 102 960 414" role="img" aria-label="Пошаговый числовой пример: косинус между контекстными профилями"><style>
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
<g id="scene"><text x="60" y="130" class="hdr">СОСЕД</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="923" y="174" class="val" text-anchor="start">= 18</text><text x="60" y="234" class="val" text-anchor="start">dog</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">5</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">3</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">3</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">4</text><text x="923" y="234" class="val" text-anchor="start">= 18</text><text x="60" y="294" class="val" text-anchor="start">mat</text><rect x="150" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="293" class="val">1</text><rect x="220" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="293" class="val" fill="#b9b5ae">0</text><rect x="290" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="293" class="val" fill="#b9b5ae">0</text><rect x="360" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="293" class="val" fill="#b9b5ae">0</text><rect x="430" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="293" class="val" fill="#b9b5ae">0</text><rect x="500" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="293" class="val" fill="#b9b5ae">0</text><rect x="570" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="293" class="val" fill="#b9b5ae">0</text><rect x="640" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="293" class="val">3</text><rect x="710" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="293" class="val" fill="#b9b5ae">0</text><rect x="780" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="293" class="val" fill="#b9b5ae">0</text><rect x="850" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="293" class="val">2</text><text x="923" y="294" class="val" text-anchor="start">= 6</text><text x="60" y="360" class="note">Справа сумма строки: сколько всего соседей набрало слово.</text>
<text x="60" y="392" class="note">У cat и dog по 18, у mat всего 6, втрое меньше соседей.</text>
<text x="60" y="436" class="note-em">Строки cat и dog различаются только в двух местах: 4/5 у a и 5/4 у the.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">СОСЕД</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">dog</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">5</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">3</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">3</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">4</text><text x="60" y="300" class="hdr">ПРОИЗВЕДЕНИЯ</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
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
<text x="88" y="478" class="note">4·5 = 20 у соседа a, 3·3 = 9 у ate, on и sat, 5·4 = 20 у the.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="88" y="182" class="lbl-b">‖cat‖</text>
<text x="88" y="222" class="mono">4² + 3² + 3² + 3² + 5² = 68</text>
<text x="88" y="258" class="mono">√68 = 8,2462</text>
<text x="88" y="298" class="note">то же и у dog: 25 + 9 + 9 + 9 + 16 = 68</text>
<rect x="500" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="528" y="182" class="lbl-b">‖mat‖</text>
<text x="528" y="222" class="mono">1² + 3² + 2² = 14</text>
<text x="528" y="258" class="mono">√14 = 3,7417</text>
<text x="528" y="298" class="note">‖the‖ = √132 = 11,4891, самое длинное</text>
<text x="60" y="380" class="note">Без деления на нормы любое частое слово оказывалось бы «похожим» на всё подряд:</text>
<text x="60" y="412" class="note">у него просто больше счётчиков.</text>
<text x="60" y="456" class="note-em">Косинус смотрит на направление профиля, а не на его длину.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="60" y="150" width="840" height="140" rx="12" class="box-grn"></rect>
<text x="88" y="196" class="lbl-b">cos(cat, dog) = 67 / (8,2462 · 8,2462) = 67 / 68 = 0,9853</text>
<text x="88" y="240" class="note">Знаменатель здесь ровно 68, потому что обе нормы одинаковы: у слов совпали суммы квадратов.</text>
<text x="88" y="272" class="note">Значение близко к единице: направления профилей почти совпадают.</text>
<text x="60" y="340" class="note">У cat и dog одни и те же соседи в почти одинаковых пропорциях.</text>
<text x="60" y="372" class="note">Оба слова стоят после артикля и перед глаголом, корпус не даёт повода их различать,</text>
<text x="60" y="404" class="note">кроме мелкого перекоса между a и the.</text>
<text x="60" y="456" class="note-em">Метод не знал слов «животное» или «существительное», только счётчики соседства.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">СОСЕД</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">mat</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">1</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="233" class="val" fill="#b9b5ae">0</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="233" class="val" fill="#b9b5ae">0</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">2</text><text x="60" y="300" class="hdr">ПРОИЗВЕДЕНИЯ</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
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
<text x="88" y="478" class="note">Общие соседи есть: a, on, the, но глаголы ate и sat у mat не встречаются вовсе.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">СОСЕД</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">the</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="233" class="val" fill="#b9b5ae">0</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">6</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="322" y="233" class="val">1</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="392" y="233" class="val">5</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="462" y="233" class="val">4</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="532" y="233" class="val">2</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="602" y="233" class="val">2</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">6</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="812" y="233" class="val">1</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="233" class="val" fill="#b9b5ae">0</text><text x="923" y="234" class="val" text-anchor="start">= 30</text><rect x="60" y="290" width="400" height="120" rx="12" class="box-red"></rect>
<text x="88" y="332" class="lbl-b">cat · the = 45</text>
<text x="88" y="372" class="mono">45 / (8,2462 · 11,4891) = 0,4750</text>
<rect x="500" y="290" width="400" height="120" rx="12" class="box"></rect>
<text x="528" y="332" class="lbl-b">Откуда взялось</text>
<text x="528" y="372" class="note">the набрало 30 соседей, это максимум.</text>
<text x="60" y="452" class="caption-red">Частое слово стоит рядом почти со всем, и любой профиль имеет с ним общие координаты.</text>
<text x="60" y="484" class="note-em">Лечится это в части 5: PMI сравнивает совместную частоту с ожидаемой случайной.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ПАРА</text><text x="360" y="160" class="hdr">СКАЛЯРНОЕ</text><text x="560" y="160" class="hdr">КОСИНУС</text><text x="740" y="160" class="hdr">ВЕРДИКТ</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="216" class="val" text-anchor="start">cat–dog</text>
<text x="360" y="216" class="val" text-anchor="start">67</text>
<text x="560" y="216" class="val" text-anchor="start">0,9853</text>
<text x="740" y="216" class="note" fill="#4d7a14">верно</text>
<line x1="90" y1="236" x2="900" y2="236" class="rowline"></line><text x="90" y="272" class="val" text-anchor="start">cat–mat</text>
<text x="360" y="272" class="val" text-anchor="start">23</text>
<text x="560" y="272" class="val" text-anchor="start">0,7454</text>
<text x="740" y="272" class="note" fill="#4d7a14">верно</text>
<line x1="90" y1="292" x2="900" y2="292" class="rowline"></line><text x="90" y="328" class="val" text-anchor="start">cat–the</text>
<text x="360" y="328" class="val" text-anchor="start">45</text>
<text x="560" y="328" class="val" text-anchor="start">0,4750</text>
<text x="740" y="328" class="note" fill="#C30B0A">мусор</text>
<line x1="90" y1="348" x2="900" y2="348" class="rowline"></line><text x="90" y="420" class="note">Посмотрите на вторую и третью строки: у пары cat–the скалярное произведение больше,</text>
<text x="90" y="452" class="note">чем у пары cat–mat, и спасает положение только деление на длинную норму the.</text>
<text x="90" y="496" class="note-em">Значит, взвешивать надо не в конце, а в самой ячейке матрицы.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · числовой пример</div>
      <h4>Профиль слова: строка из 11 счётчиков</h4>
      <p>Сколько раз каждое слово оказалось соседом при окне ±2</p><p class="stage-context">Все счётчики взяты из матрицы совстречаемости сквозного корпуса при окне ±2.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · числовой пример</div>
      <h4>Перемножаем профили поэлементно</h4>
      <p>Ненулевой вклад дают только общие соседи</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · числовой пример</div>
      <h4>Считаем длины векторов</h4>
      <p>Норма нужна, чтобы частота слова не подменяла собой похожесть</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · числовой пример</div>
      <h4>Косинус для пары cat–dog</h4>
      <p>67 / (8,2462 · 8,2462) = 0,9853</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · числовой пример</div>
      <h4>Пара cat–mat для сравнения</h4>
      <p>Общих соседей меньше: 0,7454 вместо 0,9853</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · числовой пример</div>
      <h4>Подозрительная пара cat–the</h4>
      <p>0,4750: слишком много для слов, которые ничем не похожи</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · числовой пример</div>
      <h4>Итог по трём парам</h4>
      <p>Порядок правильный, но значения искажены частотой</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Ширина окна: первая настройка метода. Узкое окно ловит синтаксис, широкое ловит тему.</p>

<p>Форма профиля <code>1 × |V|</code>, то есть при настоящем словаре в 50 000 слов вектор снова становится пятидесятитысячным. Разница с one-hot в том, что теперь в нём много ненулевых чисел и они связаны с употреблением слова: сжимать такую строку уже осмысленно.</p>

---

## Часть 4. Матрица слово × контекст: первый способ собрать векторы

<p>Первый способ реализовать эту идею: ничего не обучать нейросетью, а прямо построить таблицу <strong>слово × контекст</strong>. Строка отвечает целевому слову, столбец возможному контексту, а ячейка показывает силу связи между ними.</p>

<p>Если контекстов много, строка снова получается огромной. Поэтому после построения матрицу можно сжать до <code>D</code> скрытых направлений с помощью усечённого SVD. В результате вместо тысяч контекстных координат остаётся несколько сотен плотных чисел.</p>

<div class="callout-yellow"><strong>Две настройки метода:</strong> (1) что считать контекстом; (2) каким числом заполнить ячейку. PPMI и LSA отличаются именно этими решениями.</div>

<p>Соберём профили всех одиннадцати слов в одну таблицу. Строка: целевое слово, столбец: контекст, ячейка: сколько раз они оказались в одном окне. Форма матрицы <code>|V| × |C|</code>, у нас <code>11 × 11</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0</td><td>6</td><td>2</td><td>4</td><td>5</td><td>1</td><td>1</td><td>3</td><td>6</td><td>2</td><td style="color:#b9b5ae">0</td></tr><tr><th>ate</th><td>6</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td></tr><tr><th>bone</th><td>2</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td></tr><tr><th>cat</th><td>4</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">5</td></tr><tr><th>dog</th><td>5</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>4</td></tr><tr><th>fish</th><td>1</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td></tr><tr><th>mat</th><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td></tr><tr><th>on</th><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">3</td><td style="color:#b9b5ae">0</td><td>6</td><td>3</td><td>3</td></tr><tr><th>sat</th><td>6</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td></tr><tr><th>sofa</th><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td></tr><tr><th>the</th><td style="color:#b9b5ae">0</td><td>6</td><td>1</td><td style="background:#F0FAF0;font-weight:700">5</td><td>4</td><td>2</td><td>2</td><td>3</td><td>6</td><td>1</td><td style="color:#b9b5ae">0</td></tr></tbody></table></div>

<p>В матрице 121 ячейка, из них 63 нуля, больше половины. Сумма всех ячеек равна 192: столько упорядоченных пар «слово, сосед» дал корпус из 66 токенов. Матрица симметрична, потому что окно симметрично: если <code>cat</code> сосед <code>the</code>, то и наоборот.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Шаг</th><th>Форма у нас</th><th>Форма при <code>|V| = 50 000</code></th></tr></thead><tbody>
<tr><td>матрица совстречаемости <code>M</code></td><td><code>11 × 11</code> = 121</td><td><code>50 000 × 50 000</code> = 2,5 млрд ячеек</td></tr>
<tr><td>разложение <code>M = U · Σ · Vᵀ</code></td><td><code>11×11</code> · <code>11×11</code> · <code>11×11</code></td><td>считается только усечённо</td></tr>
<tr><td>оставляем <code>d</code> направлений</td><td><code>11 × 3</code> = 33 числа</td><td><code>50 000 × 300</code> = 15 млн</td></tr>
</tbody></table></div>

<p>То есть весь метод сводится к двум настройкам и одному сжатию: чем заполнять ячейку, что считать контекстом и до скольких направлений ужимать результат.</p>

<div class="stage" id="stageC06" tabindex="0">
  <div class="stage-figure">
<svg id="countBasedViz" data-part="" viewBox="0 131 960 405" role="img" aria-label="Пошаговая визуализация: count-based методы"><style>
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
<g id="scene"><text x="90" y="226" class="lead">Вспомним главную идею:</text>
<rect x="100" y="246" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="246" width="660" height="44" class="hl-bg"></rect>
<text x="128" y="274" class="body">Упаковать информацию о контекстах слова в его вектор.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="90" y="186" class="lead">Вспомним главную идею:</text>
<rect x="100" y="204" width="6" height="42" class="hl-bar"></rect>
<rect x="106" y="204" width="660" height="42" class="hl-bg"></rect>
<text x="128" y="231" class="body">Упаковать информацию о контекстах слова в его вектор.</text>
<text x="90" y="320" class="lead" font-size="17">Count-based методы понимают эту идею буквально:</text>
<rect x="100" y="344" width="6" height="42" class="hl-bar"></rect>
<rect x="106" y="344" width="700" height="42" class="hl-bg"></rect>
<text x="128" y="371" class="body"><tspan font-weight="700">Как:</tspan> заполнить векторы <tspan font-weight="700">напрямую</tspan> из статистики корпуса.</text>
<line x1="128" y1="375" x2="172" y2="375" class="uline"></line></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">строки</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">задают</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">слова</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">столбцы:</text>
<text x="134" y="177" class="lblk">возможные контексты</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line><text x="600" y="250" class="note">Каждому слову своя строка.</text>
<text x="600" y="276" class="note">Каждый возможный контекст</text>
<text x="600" y="298" class="note">получает свой столбец.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">строки</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">задают</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">слова</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">столбцы:</text>
<text x="134" y="177" class="lblk">возможные контексты</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">каждая ячейка оценивает</text>
<text x="134" y="371" class="lblk">связь между</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">контекстом</tspan></text><text x="260" y="244" class="note">Прочитаем одну строку целиком и</text>
<text x="260" y="266" class="note">получим <tspan class="grn" font-weight="700">вектор слова</tspan>: его профиль</text>
<text x="260" y="288" class="note">по всем контекстам.</text>
<text x="260" y="324" class="note">Но столбцов столько же, сколько</text>
<text x="260" y="346" class="note">контекстов, поэтому вектор огромный</text>
<text x="260" y="368" class="note">и почти весь из нулей: снова проблема one-hot.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">строки</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">задают</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">слова</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">столбцы:</text>
<text x="134" y="177" class="lblk">возможные контексты</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">каждая ячейка оценивает</text>
<text x="134" y="371" class="lblk">связь между</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">контекстом</tspan></text>
<text x="216" y="278" class="approx">≈</text>
<!-- V_d : векторы слов -->
<rect x="242" y="205" width="32" height="128" class="vblock"></rect>
<line x1="244" y1="226" x2="272" y2="226" class="vstripe"></line>
<line x1="244" y1="252" x2="272" y2="252" class="vstripe"></line>
<line x1="244" y1="288" x2="272" y2="288" class="vstripe"></line>
<line x1="244" y1="312" x2="272" y2="312" class="vstripe"></line>
<text x="258" y="170" class="lblg">векторы</text>
<text x="258" y="187" class="lblg">слов</text>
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
<text x="438" y="170" class="lblk">векторы контекстных</text>
<text x="438" y="187" class="lblk">слов</text>
<line x1="438" y1="192" x2="408" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<line x1="438" y1="192" x2="470" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="438" y="308" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="300" y="412" class="lblk" font-size="14">Уменьшаем размерность: усечённый SVD</text><text x="300" y="448" class="note" text-anchor="middle">Оставляем <tspan font-weight="700">d</tspan> главных измерений: получаем короткие <tspan class="grn" font-weight="700">векторы слов</tspan>.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">строки</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">задают</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">слова</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">столбцы:</text>
<text x="134" y="177" class="lblk">возможные контексты</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">каждая ячейка оценивает</text>
<text x="134" y="371" class="lblk">связь между</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">контекстом</tspan></text>
<text x="216" y="278" class="approx">≈</text>
<!-- V_d : векторы слов -->
<rect x="242" y="205" width="32" height="128" class="vblock"></rect>
<line x1="244" y1="226" x2="272" y2="226" class="vstripe"></line>
<line x1="244" y1="252" x2="272" y2="252" class="vstripe"></line>
<line x1="244" y1="288" x2="272" y2="288" class="vstripe"></line>
<line x1="244" y1="312" x2="272" y2="312" class="vstripe"></line>
<text x="258" y="170" class="lblg">векторы</text>
<text x="258" y="187" class="lblg">слов</text>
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
<text x="438" y="170" class="lblk">векторы контекстных</text>
<text x="438" y="187" class="lblk">слов</text>
<line x1="438" y1="192" x2="408" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<line x1="438" y1="192" x2="470" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="438" y="308" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="300" y="412" class="lblk" font-size="14">Уменьшаем размерность: усечённый SVD</text>
<line x1="540" y1="150" x2="540" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<text x="568" y="206" class="head">Нужно определить</text>
<line x1="568" y1="214" x2="720" y2="214" class="uline"></line>
<circle cx="576" cy="268" r="2.5" fill="#111"></circle>
<text x="590" y="273" class="item">что считать контекстом</text>
<circle cx="576" cy="320" r="2.5" fill="#111"></circle>
<text x="590" y="325" class="item">как оценивать каждую</text>
<text x="590" y="350" class="item">ячейку матрицы</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Вспоминаем цель</h4>
      <p>Дистрибутивная гипотеза уже подсказала, что нужно сохранить</p><p class="stage-context">Матрица 11 × 11 под схемой настоящая, посчитанная на сквозном корпусе.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Count-based методы считают контексты напрямую</h4>
      <p>Заполняем представления напрямую статистикой корпуса</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Матрица «слово × контекст»</h4>
      <p>Строки соответствуют словам, столбцы возможным контекстам</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Каждая ячейка = сила связи</h4>
      <p>Целая строка уже служит вектором слова, пока огромным и разреженным</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Сжимаем матрицу через SVD</h4>
      <p>Раскладываем матрицу: строки V становятся короткими плотными векторами</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Остаются два решения</h4>
      <p>Общая схема готова, но остаются два выбора</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Сырых счётчиков мало: сильнее всего на них влияют самые частые слова, а не самые информативные.</p>

<div class="stage" id="stageC07" tabindex="0">
  <div class="stage-figure">
<svg id="matrixNumViz" data-part="" viewBox="0 117 960 408" role="img" aria-label="Пошаговый числовой пример: матрица совстречаемости и матрица косинусов"><style>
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
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="770" y="170" class="val">30</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="770" y="202" class="val">24</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="770" y="234" class="val">6</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="729" y="266" class="cellv">5</text><text x="770" y="266" class="val">18</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="770" y="298" class="val">18</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="770" y="330" class="val">6</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="770" y="362" class="val">6</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="770" y="394" class="val">24</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="770" y="426" class="val">24</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="770" y="458" class="val">6</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><text x="770" y="490" class="val">30</text><text x="770" y="142" class="tick">N(w)</text><text x="60" y="180" class="lbl-b">Строка: слово</text>
<text x="60" y="208" class="lbl-b">Столбец: сосед</text>
<text x="60" y="252" class="note">Справа сумма строки:</text>
<text x="60" y="280" class="note">сколько всего соседей</text>
<text x="60" y="308" class="note">набрало слово.</text>
<text x="60" y="352" class="note">У a и the по 30,</text>
<text x="60" y="380" class="note">у bone, fish, mat,</text>
<text x="60" y="408" class="note">sofa по 6.</text>
<text x="60" y="452" class="note-em">Эти суммы понадобятся</text>
<text x="60" y="480" class="note-em">в части 5 как N(w).</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)" stroke="#C30B0A" stroke-width="2"></rect><text x="729" y="266" class="cellv">5</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)" stroke="#C30B0A" stroke-width="2"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><text x="60" y="200" class="mono">M[cat][the] = 5</text>
<text x="60" y="236" class="mono">M[the][cat] = 5</text>
<text x="60" y="292" class="note">Если the стоит в окне</text>
<text x="60" y="320" class="note">слова cat, то и cat стоит</text>
<text x="60" y="348" class="note">в окне слова the.</text>
<text x="60" y="404" class="note">При несимметричном окне</text>
<text x="60" y="432" class="note">(только левый сосед)</text>
<text x="60" y="460" class="note">равенство пропало бы.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="729" y="266" class="cellv">5</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><rect x="50" y="170" width="236" height="130" rx="12" class="box"></rect>
<text x="74" y="212" class="lbl-b">Наш корпус</text>
<text x="74" y="248" class="mono" style="font-size:14px">121 ячейка</text>
<text x="74" y="280" class="mono" style="font-size:14px">63 нуля (52 %)</text>
<rect x="50" y="330" width="236" height="150" rx="12" class="box-red"></rect>
<text x="74" y="372" class="lbl-b">|V| = 50 000</text>
<text x="74" y="408" class="mono" style="font-size:14px">2 500 000 000</text>
<text x="74" y="440" class="note">ячеек, из них заполнены</text>
<text x="74" y="468" class="note">доли процента</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="349" y="170" class="cellv">1,00</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="170" class="cellv">0,30</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="170" class="cellv">0,42</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="170" class="cellv">0,47</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="170" class="cellv">0,47</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="170" class="cellv">0,42</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="170" class="cellv">0,21</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="170" class="cellv">0,66</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="170" class="cellv">0,35</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="170" class="cellv">0,21</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="729" y="170" class="cellv">0,98</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="349" y="202" class="cellv">0,30</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="387" y="202" class="cellv">1,00</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="425" y="202" class="cellv">0,46</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="463" y="202" class="cellv">0,63</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="501" y="202" class="cellv">0,63</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="539" y="202" class="cellv">0,46</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="577" y="202" class="cellv">0,46</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="615" y="202" class="cellv">0,55</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="653" y="202" class="cellv">0,77</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="691" y="202" class="cellv">0,46</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="729" y="202" class="cellv">0,30</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="234" class="cellv">0,42</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="234" class="cellv">0,46</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="425" y="234" class="cellv">1,00</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="234" class="cellv">0,71</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="234" class="cellv">0,75</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="539" y="234" class="cellv">0,93</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="577" y="234" class="cellv">0,29</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="234" class="cellv">0,25</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="234" class="cellv">0,43</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="691" y="234" class="cellv">0,36</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="234" class="cellv">0,42</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="266" class="cellv">0,47</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="266" class="cellv">0,63</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="425" y="266" class="cellv">0,71</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="463" y="266" class="cellv">1,00</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="501" y="266" class="cellv">0,99</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="539" y="266" class="cellv">0,75</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="577" y="266" class="cellv">0,75</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="266" class="cellv">0,58</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="266" class="cellv">0,78</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="691" y="266" class="cellv">0,71</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="266" class="cellv">0,47</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="298" class="cellv">0,47</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="298" class="cellv">0,63</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="425" y="298" class="cellv">0,75</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="463" y="298" class="cellv">0,99</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="501" y="298" class="cellv">1,00</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="539" y="298" class="cellv">0,71</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="577" y="298" class="cellv">0,71</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="298" class="cellv">0,58</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="298" class="cellv">0,78</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="691" y="298" class="cellv">0,75</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="298" class="cellv">0,47</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="330" class="cellv">0,42</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="330" class="cellv">0,46</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="425" y="330" class="cellv">0,93</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="330" class="cellv">0,75</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="330" class="cellv">0,71</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="539" y="330" class="cellv">1,00</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="577" y="330" class="cellv">0,36</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="330" class="cellv">0,25</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="330" class="cellv">0,43</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="691" y="330" class="cellv">0,29</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="330" class="cellv">0,42</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="362" class="cellv">0,21</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="362" class="cellv">0,46</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="425" y="362" class="cellv">0,29</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="362" class="cellv">0,75</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="362" class="cellv">0,71</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="539" y="362" class="cellv">0,36</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="577" y="362" class="cellv">1,00</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="362" class="cellv">0,25</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="362" class="cellv">0,86</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="691" y="362" class="cellv">0,93</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="362" class="cellv">0,21</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="349" y="394" class="cellv">0,66</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="387" y="394" class="cellv">0,55</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="425" y="394" class="cellv">0,25</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="463" y="394" class="cellv">0,58</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="501" y="394" class="cellv">0,58</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="539" y="394" class="cellv">0,25</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="577" y="394" class="cellv">0,25</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="615" y="394" class="cellv">1,00</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="653" y="394" class="cellv">0,51</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="691" y="394" class="cellv">0,25</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="729" y="394" class="cellv">0,66</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="349" y="426" class="cellv">0,35</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="387" y="426" class="cellv">0,77</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="425" y="426" class="cellv">0,43</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="463" y="426" class="cellv">0,78</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="501" y="426" class="cellv">0,78</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="539" y="426" class="cellv">0,43</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="577" y="426" class="cellv">0,86</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="615" y="426" class="cellv">0,51</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="653" y="426" class="cellv">1,00</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="691" y="426" class="cellv">0,86</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="729" y="426" class="cellv">0,35</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="458" class="cellv">0,21</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="458" class="cellv">0,46</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="425" y="458" class="cellv">0,36</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="458" class="cellv">0,71</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="458" class="cellv">0,75</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="539" y="458" class="cellv">0,29</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="577" y="458" class="cellv">0,93</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="458" class="cellv">0,25</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="458" class="cellv">0,86</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="691" y="458" class="cellv">1,00</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="458" class="cellv">0,21</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="349" y="490" class="cellv">0,98</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="490" class="cellv">0,30</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="490" class="cellv">0,42</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="490" class="cellv">0,47</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="490" class="cellv">0,47</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="490" class="cellv">0,42</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="490" class="cellv">0,21</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="490" class="cellv">0,66</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="490" class="cellv">0,35</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="490" class="cellv">0,21</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="729" y="490" class="cellv">1,00</text><text x="60" y="190" class="note">Тот же расчёт, что</text>
<text x="60" y="218" class="note">в части 3, но сразу</text>
<text x="60" y="246" class="note">для всех 55 пар.</text>
<text x="60" y="300" class="note">Тёмные клетки:</text>
<text x="60" y="328" class="note">похожие слова.</text>
<text x="60" y="382" class="note-em">Никакой разметки:</text>
<text x="60" y="410" class="note-em">группы возникли</text>
<text x="60" y="438" class="note-em">из одних счётчиков.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ПАРА</text><text x="380" y="160" class="hdr">КОСИНУС</text><text x="580" y="160" class="hdr">ЧТО ЭТО ЗА ГРУППА</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start" fill="#4d7a14">0,9853</text>
<text x="580" y="212" class="note">животные</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">the–a</text>
<text x="380" y="262" class="val" text-anchor="start" fill="#4d7a14">0,9773</text>
<text x="580" y="262" class="note">артикли</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="312" class="val" text-anchor="start" fill="#4d7a14">0,9286</text>
<text x="580" y="312" class="note">мебель</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="362" class="val" text-anchor="start" fill="#4d7a14">0,9286</text>
<text x="580" y="362" class="note">еда</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">sat–sofa</text>
<text x="380" y="412" class="val" text-anchor="start" fill="#8a857d">0,8571</text>
<text x="580" y="412" class="note">разные группы, но общий сосед on</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="470" class="note">Последняя строка показывает границу метода: соседство по одному частому слову</text>
<text x="90" y="502" class="note">уже поднимает косинус почти до 0,9, хотя sat и sofa не из одной группы.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="349" y="170" class="cellv">1,00</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="170" class="cellv">0,30</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="170" class="cellv">0,42</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="170" class="cellv">0,47</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="170" class="cellv">0,47</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="170" class="cellv">0,42</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="170" class="cellv">0,21</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="170" class="cellv">0,66</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="170" class="cellv">0,35</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="170" class="cellv">0,21</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="729" y="170" class="cellv">0,98</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="349" y="202" class="cellv">0,30</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="387" y="202" class="cellv">1,00</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="425" y="202" class="cellv">0,46</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="463" y="202" class="cellv">0,63</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="501" y="202" class="cellv">0,63</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="539" y="202" class="cellv">0,46</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="577" y="202" class="cellv">0,46</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="615" y="202" class="cellv">0,55</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="653" y="202" class="cellv">0,77</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="691" y="202" class="cellv">0,46</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="729" y="202" class="cellv">0,30</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="234" class="cellv">0,42</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="234" class="cellv">0,46</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="425" y="234" class="cellv">1,00</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="234" class="cellv">0,71</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="234" class="cellv">0,75</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="539" y="234" class="cellv">0,93</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="577" y="234" class="cellv">0,29</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="234" class="cellv">0,25</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="234" class="cellv">0,43</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="691" y="234" class="cellv">0,36</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="234" class="cellv">0,42</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="266" class="cellv">0,47</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="266" class="cellv">0,63</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="425" y="266" class="cellv">0,71</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="463" y="266" class="cellv">1,00</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="501" y="266" class="cellv">0,99</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="539" y="266" class="cellv">0,75</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="577" y="266" class="cellv">0,75</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="266" class="cellv">0,58</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="266" class="cellv">0,78</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="691" y="266" class="cellv">0,71</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="729" y="266" class="cellv">0,47</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="298" class="cellv">0,47</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="298" class="cellv">0,63</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="425" y="298" class="cellv">0,75</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="463" y="298" class="cellv">0,99</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="501" y="298" class="cellv">1,00</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="539" y="298" class="cellv">0,71</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="577" y="298" class="cellv">0,71</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="298" class="cellv">0,58</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="298" class="cellv">0,78</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="691" y="298" class="cellv">0,75</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="298" class="cellv">0,47</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="330" class="cellv">0,42</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="330" class="cellv">0,46</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="425" y="330" class="cellv">0,93</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="330" class="cellv">0,75</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="330" class="cellv">0,71</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="539" y="330" class="cellv">1,00</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="577" y="330" class="cellv">0,36</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="330" class="cellv">0,25</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="330" class="cellv">0,43</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="691" y="330" class="cellv">0,29</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="330" class="cellv">0,42</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="362" class="cellv">0,21</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="362" class="cellv">0,46</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="425" y="362" class="cellv">0,29</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="362" class="cellv">0,75</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="362" class="cellv">0,71</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="539" y="362" class="cellv">0,36</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="577" y="362" class="cellv">1,00</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="362" class="cellv">0,25</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="362" class="cellv">0,86</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="691" y="362" class="cellv">0,93</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="362" class="cellv">0,21</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="349" y="394" class="cellv">0,66</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="387" y="394" class="cellv">0,55</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="425" y="394" class="cellv">0,25</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="463" y="394" class="cellv">0,58</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="501" y="394" class="cellv">0,58</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="539" y="394" class="cellv">0,25</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="577" y="394" class="cellv">0,25</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="615" y="394" class="cellv">1,00</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="653" y="394" class="cellv">0,51</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="691" y="394" class="cellv">0,25</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="729" y="394" class="cellv">0,66</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="349" y="426" class="cellv">0,35</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="387" y="426" class="cellv">0,77</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="425" y="426" class="cellv">0,43</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="463" y="426" class="cellv">0,78</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="501" y="426" class="cellv">0,78</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="539" y="426" class="cellv">0,43</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="577" y="426" class="cellv">0,86</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="615" y="426" class="cellv">0,51</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="653" y="426" class="cellv">1,00</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="691" y="426" class="cellv">0,86</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="729" y="426" class="cellv">0,35</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="458" class="cellv">0,21</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="458" class="cellv">0,46</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="425" y="458" class="cellv">0,36</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="458" class="cellv">0,71</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="458" class="cellv">0,75</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="539" y="458" class="cellv">0,29</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="577" y="458" class="cellv">0,93</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="458" class="cellv">0,25</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="458" class="cellv">0,86</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="691" y="458" class="cellv">1,00</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="458" class="cellv">0,21</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="349" y="490" class="cellv">0,98</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="490" class="cellv">0,30</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="490" class="cellv">0,42</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="463" y="490" class="cellv">0,47</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="501" y="490" class="cellv">0,47</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)" stroke="#C30B0A" stroke-width="2"></rect><text x="539" y="490" class="cellv">0,42</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)" stroke="#C30B0A" stroke-width="2"></rect><text x="577" y="490" class="cellv">0,21</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="490" class="cellv">0,66</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="490" class="cellv">0,35</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="490" class="cellv">0,21</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="729" y="490" class="cellv">1,00</text><text x="60" y="200" class="caption-red">У the ненулевая</text>
<text x="60" y="228" class="caption-red">похожесть со всеми:</text>
<text x="60" y="256" class="mono" style="font-size:13px">the–cat 0,47</text>
<text x="60" y="284" class="mono" style="font-size:13px">the–on&nbsp;&nbsp;0,66</text>
<text x="60" y="340" class="note">Причина не в смысле,</text>
<text x="60" y="368" class="note">а в том, что the стоит</text>
<text x="60" y="396" class="note">рядом со всем подряд.</text>
<text x="60" y="450" class="note-em">Значит, ячейку надо</text>
<text x="60" y="478" class="note-em">заполнять не счётчиком,</text>
<text x="60" y="506" class="note-em">а мерой связи.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · числовой пример</div>
      <h4>Все профили в одной таблице</h4>
      <p>11 строк × 11 столбцов, сумма всех ячеек 192 пары</p><p class="stage-context">Обе таблицы посчитаны на сквозном корпусе при окне ±2; косинусы округлены до двух знаков.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · числовой пример</div>
      <h4>Матрица симметрична</h4>
      <p>Ячейка (cat, the) равна ячейке (the, cat): окно смотрит в обе стороны</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · числовой пример</div>
      <h4>Половина таблицы состоит из нулей</h4>
      <p>63 пустые ячейки из 121; на настоящем словаре доля нулей ещё выше</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · числовой пример</div>
      <h4>Матрица косинусов между строками</h4>
      <p>Каждую пару слов сравнили по их профилям, и проступили блоки</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · числовой пример</div>
      <h4>Что нашлось само</h4>
      <p>Четыре пары с косинусом выше 0,9 образуют готовые классы слов</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · числовой пример</div>
      <h4>Почему сырых счётчиков мало</h4>
      <p>В строке the нет ни одного нуля: частота выглядит как похожесть</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Сырых счётчиков мало: сильнее всего на них влияют самые частые слова, а не самые информативные.</p>

---

## Часть 5. Co-occurrence и PPMI: отделяем связь от простой частоты

<p>В PPMI контекстом обычно служат соседние слова в окне. Если окно равно ±2, то для центра берём два слова слева и два справа. Затем по всему корпусу считаем, сколько раз пары <code>(word, context)</code> встретились вместе.</p>

<p>Но голого count недостаточно. Слово <code>the</code> очень частое и поэтому будет соседом почти всего. PMI сравнивает наблюдаемую совместную частоту с той, которую мы ожидали бы при независимости. Если пара встречается чаще случайного, PMI положителен.</p>

<p>
  Прежде чем считать PMI, два грубых способа справиться с частыми словами. Покажем их на другом маленьком корпусе из четырёх заголовков технических отчётов, где роль частого слова играет <code>for</code>.
</p>

<div class="stage" id="stage-s10" tabindex="0"><div class="stage-figure"><svg aria-label="Стоп-слова: удалить или ограничить" class="sd" id="s10" role="img" style="max-width:501px;margin:0 auto" viewbox="8 138 464 224">
<style>#s10 { font-family: Helvetica, Arial, sans-serif; } #s10 text { fill: #111111; }</style>
<defs><marker id="s10-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="t0" data-only="1"><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>for</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>1</td><td>...</td><td>2</td></tr><tr><th>for</th><td>1</td><td>1</td><td>1</td><td>0</td><td>...</td><td>0</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>0</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
<g data-key="t1" data-only="1" style=""><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>...</td><td>2</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
<g data-key="t2" data-only="1" style=""><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>for</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>x</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>x</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>x</td><td>...</td><td>2</td></tr><tr><th>for</th><td>x</td><td>x</td><td>x</td><td>x</td><td>...</td><td>x</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>x</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="t0 b1" data-on="t0 b1"><div class="step-kicker">Шаг 1 из 3</div><h4>Стоп-слова раздувают счётчики</h4><div class="slide-points"><p><b>Некоторые (исправимые) проблемы</b></p><ul><li>Стоп-слова (a, the, for и т. п.) очень частые → их счётчики будут очень большими</li></ul></div><p>В столбце for стоят единицы почти у всех слов. В реальном корпусе for, the, a окажутся рядом практически с любым словом, и их столбцы будут доминировать в длине и направлении каждого вектора.</p></div>
<div class="step-panel" data-focus="t1 b2" data-on="b1 t1 b2"><div class="step-kicker">Шаг 2 из 3</div><h4>Решение 1: выбросить</h4><div class="slide-points"><ul><li>Решение 1: игнорировать очень частые слова</li></ul></div><p>Строка и столбец for исчезли из таблицы. Это самый грубый способ: вместе с шумом теряется и та информация, которую частые слова всё-таки несут.</p></div>
<div class="step-panel" data-focus="t2 b3" data-on="b1 b2 t2 b3"><div class="step-kicker">Шаг 3 из 3</div><h4>Решение 2: ограничить сверху</h4><div class="slide-points"><ul><li>Решение 2: использовать порог t (скажем, t = 100)</li></ul><div class="math-display" data-tex="X_{ij} = min(count(w_i, c_j), t),"></div><p>где <span class="math-inline" data-tex="w"></span> обозначает слово, <span class="math-inline" data-tex="c"></span> контекст.</p></div><p>Строка и столбец for вернулись, но значения заменены на x: каждый счётчик обрезается порогом <span class="math-inline" data-tex="t"></span>. Частое слово остаётся, просто перестаёт заглушать остальные.</p></div>
</div>
</div>

<p>
  Оба способа работают, но грубо: слово выбрасывают целиком или задают порог <span class="math-inline" data-tex="t"></span> руками. PMI действует точнее: сравнивает каждую клетку с тем, сколько встреч ожидалось бы случайно.
</p>

<div class="notation-ledger"><div class="notation-card"><strong>PMI</strong><div class="eq">PMI(w,c) = log₂( P(w,c) / (P(w)·P(c)) )</div><p>Положительное число означает «вместе чаще, чем ожидалось случайно».</p></div><div class="notation-card"><strong>PPMI</strong><div class="eq">PPMI(w,c) = max(0, PMI(w,c))</div><p>Отрицательные значения обнуляем: нам важен положительный сигнал связи.</p></div></div>

<p>Подставим наши числа. Общее число пар <code>N = 192</code>, суммы по строкам дают <code>N(w)</code>, суммы по столбцам дают <code>N(c)</code>. Вероятности оцениваем долями: <code>P(w, c) = N(w, c) / N</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>1,093</td><td>0,508</td><td>0,830</td><td>0,093</td><td>0,093</td><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>1,093</td><td style="color:#b9b5ae">0,000</td></tr><tr><th>ate</th><td>0,678</td><td style="color:#b9b5ae">0,000</td><td>2,000</td><td>0,415</td><td>0,415</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,678</td></tr><tr><th>bone</th><td>1,093</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,093</td></tr><tr><th>cat</th><td>0,508</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="background:#F0FAF0;font-weight:700">0,830</td></tr><tr><th>dog</th><td>0,830</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td>0,508</td></tr><tr><th>fish</th><td>0,093</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>1,093</td></tr><tr><th>mat</th><td>0,093</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="background:#F0FAF0;font-weight:700">2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>1,093</td></tr><tr><th>on</th><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="background:#F0FAF0;font-weight:700">2,000</td><td style="color:#b9b5ae">0,000</td><td>1,000</td><td>2,000</td><td style="color:#b9b5ae">0,000</td></tr><tr><th>sat</th><td>0,678</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,415</td><td>0,415</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>1,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,678</td></tr><tr><th>sofa</th><td>1,093</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>2,000</td><td style="color:#b9b5ae">0,000</td><td style="color:#b9b5ae">0,000</td><td>0,093</td></tr><tr><th>the</th><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>0,093</td><td style="background:#F0FAF0;font-weight:700">0,830</td><td>0,508</td><td>1,093</td><td>1,093</td><td style="color:#b9b5ae">0,000</td><td>0,678</td><td>0,093</td><td style="color:#b9b5ae">0,000</td></tr></tbody></table></div>

<p>После обрезки отрицательных значений нулей стало 67 из 121: матрица разредилась, но каждое оставшееся число теперь означает «эта пара встречается чаще случайного», а не просто «эта пара частая».</p>

<div class="stage" id="stageC08" tabindex="0">
  <div class="stage-figure">
<svg id="ppmiViz" data-part="" viewBox="0 85 960 428" role="img" aria-label="Пошаговая визуализация: счётчики совстречаемости и PPMI"><style>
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
<g id="scene"><text x="90" y="196" class="lead">В общей схеме оставались два открытых вопроса:</text>
<rect x="100" y="222" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="222" width="560" height="44" class="hl-bg"></rect>
<text x="128" y="250" class="body">1.&nbsp;&nbsp;Что считать <tspan class="c" font-weight="700">контекстом</tspan>?</text>
<rect x="100" y="296" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="296" width="560" height="44" class="hl-bg"></rect>
<text x="128" y="324" class="body">2.&nbsp;&nbsp;Как оценивать каждую ячейку матрицы?</text>
<text x="90" y="404" class="lead" font-size="17">Следующие шаги дадут один конкретный рецепт.</text></g>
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
<text x="371" y="115" class="winlbl">Окно L=2 вокруг <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">контексты слова <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">соседние слова</text>
<text x="94" y="409" class="item">в окне размера L</text><text x="440" y="378" class="note">Для <tspan class="w" font-weight="700">cat</tspan> окно L=2 даёт четыре</text>
<text x="440" y="402" class="note">контекстных слова: cute, grey, playing, in.</text></g>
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
<text x="371" y="115" class="winlbl">Окно L=2 вокруг <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">контексты слова <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">соседние слова</text>
<text x="94" y="409" class="item">в окне размера L</text>
<text x="440" y="330" class="head">Ячейка матрицы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><circle cx="450" cy="378" r="2.5" fill="#111"></circle>
<text x="464" y="383" class="formula">N(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = число раз, когда</text>
<text x="464" y="410" class="note"><tspan class="w" font-weight="700">слово w</tspan> встречается рядом с <tspan class="c" font-weight="700">контекстом c</tspan></text></g>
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
<text x="371" y="115" class="winlbl">Окно L=2 вокруг <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">контексты слова <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">соседние слова</text>
<text x="94" y="409" class="item">в окне размера L</text>
<text x="440" y="330" class="head">Ячейка матрицы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="440" y="378" class="note">Слово вроде <tspan font-family="'Courier New',monospace">the</tspan> встречается рядом</text>
<text x="440" y="401" class="note">почти со всем и поэтому набирает</text>
<text x="440" y="424" class="note">огромные частоты, не сообщая о близости смысла.</text>
<text x="440" y="458" class="caption-red">Нужно сравнивать с ожидаемой случайной</text>
<text x="440" y="480" class="caption-red">частотой, а не только считать.</text></g>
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
<text x="371" y="115" class="winlbl">Окно L=2 вокруг <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">контексты слова <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">соседние слова</text>
<text x="94" y="409" class="item">в окне размера L</text>
<text x="440" y="330" class="head">Ячейка матрицы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="450" y="380" class="formula">PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = log</text>
<text x="650" y="364" class="formula" text-anchor="middle">P(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>)</text>
<line x1="600" y1="378" x2="700" y2="378" class="fbar"></line>
<text x="650" y="398" class="formula" text-anchor="middle">P(<tspan class="w">w</tspan>) · P(<tspan class="c">c</tspan>)</text>
<text x="440" y="456" class="caption-red">PMI показывает, насколько пара чаще случайной.</text></g>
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
<text x="371" y="115" class="winlbl">Окно L=2 вокруг <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">контексты слова <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Контекст</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">соседние слова</text>
<text x="94" y="409" class="item">в окне размера L</text>
<text x="440" y="330" class="head">Ячейка матрицы</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="450" y="372" class="formula">PPMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = max ( 0,&nbsp;PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) )</text>
<text x="450" y="422" class="formula">PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = log</text>
<text x="700" y="406" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) · |(<tspan class="w">w</tspan>,<tspan class="c">c</tspan>)|</text>
<line x1="618" y1="420" x2="782" y2="420" class="fbar"></line>
<text x="700" y="440" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>) · N(<tspan class="c">c</tspan>)</text>
<text x="440" y="472" class="note">Отрицательный PMI считаем неинформативным:</text>
<text x="440" y="494" class="note">PPMI обрезает его до 0.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Два решения, которые надо принять</h4>
      <p>В общей схеме оставались два вопроса, теперь отвечаем на них</p><p class="stage-context">Все PMI, косинусы и сингулярные числа посчитаны на сквозном корпусе; N = 192 пары.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Контекст = окно соседних слов</h4>
      <p>Контекст слова: его соседи внутри окна размера L</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Самая простая оценка: число совместных встреч</h4>
      <p>Ячейка считает, сколько раз слово встретилось рядом с контекстом</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Почему простые счётчики обманывают</h4>
      <p>Частые слова встречаются почти со всем и дают мало полезного сигнала</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>PMI: связь сильнее случайной</h4>
      <p>Насколько чаще w и c встречаются вместе, чем ожидалось бы случайно?</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>PPMI: оставляем только положительный сигнал</h4>
      <p>Считаем PMI по частотам и обнуляем отрицательные значения</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">PPMI обрезает отрицательные значения: нам нужен сигнал «вместе чаще случайного», а не «вместе реже случайного».</p>

<div class="stage" id="stageC09" tabindex="0">
  <div class="stage-figure">
<svg id="pmiNumViz" data-part="" viewBox="0 124 960 407" role="img" aria-label="Пошаговый числовой пример: расчёт PMI и PPMI"><style>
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
<text x="86" y="182" class="lbl-b">Пара mat–on</text><text x="86" y="222" class="mono" style="font-size:15px">N(mat, on) = 3, стояли рядом</text><text x="86" y="254" class="mono" style="font-size:15px">N(mat) = 6, все соседи mat</text><text x="86" y="286" class="mono" style="font-size:15px">N(on) = 24, все соседи on</text><text x="86" y="318" class="mono" style="font-size:15px">N = 192, всего пар в корпусе</text><rect x="500" y="140" width="400" height="250" rx="12" class="box"></rect>
<text x="526" y="182" class="lbl-b">Пара cat–the</text><text x="526" y="222" class="mono" style="font-size:15px">N(cat, the) = 5, стояли рядом</text><text x="526" y="254" class="mono" style="font-size:15px">N(cat) = 18</text><text x="526" y="286" class="mono" style="font-size:15px">N(the) = 30</text><text x="526" y="318" class="mono" style="font-size:15px">N = 192</text><text x="60" y="440" class="note">N(w) и N(c) равны суммам строки и столбца матрицы из части 4.</text>
<text x="60" y="472" class="note-em">По сырым счётчикам пара cat–the выглядит сильнее: 5 встреч против 3.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="210" rx="12" class="box-grn"></rect>
<text x="86" y="182" class="lbl-b">mat–on</text><text x="86" y="222" class="mono" style="font-size:15px">6 · 24 / 192 = 0,75</text><text x="86" y="254" class="mono" style="font-size:15px">фактически 3</text><text x="86" y="286" class="mono" style="font-size:15px">это в 4,0000 раза больше</text><rect x="500" y="140" width="400" height="210" rx="12" class="box-yel"></rect>
<text x="526" y="182" class="lbl-b">cat–the</text><text x="526" y="222" class="mono" style="font-size:15px">18 · 30 / 192 = 2,8125</text><text x="526" y="254" class="mono" style="font-size:15px">фактически 5</text><text x="526" y="286" class="mono" style="font-size:15px">это в 1,7778 раза больше</text><text x="60" y="410" class="note">Ожидание тем больше, чем чаще сами слова: у the оно почти втрое выше, чем у on.</text>
<text x="60" y="442" class="note">Поэтому пять встреч с частым словом почти ожидаемы, а три встречи с редким нет.</text>
<text x="60" y="490" class="note-em">Отношение «факт / ожидание» мы и хотим измерить.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="120" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">PMI(w, c) = log₂ [ N(w, c) · N / (N(w) · N(c)) ]</text>
<text x="88" y="228" class="note">внутри логарифма то самое отношение факта к ожиданию</text><rect x="60" y="290" width="400" height="170" rx="12" class="box-grn"></rect>
<text x="86" y="332" class="lbl-b">mat–on</text><text x="86" y="372" class="mono" style="font-size:15px">log₂ 4,0000 = 2,0000</text><text x="86" y="404" class="mono" style="font-size:15px">связь вчетверо сильнее случайной</text><rect x="500" y="290" width="400" height="170" rx="12" class="box-yel"></rect>
<text x="526" y="332" class="lbl-b">cat–the</text><text x="526" y="372" class="mono" style="font-size:15px">log₂ 1,7778 = 0,8301</text><text x="526" y="404" class="mono" style="font-size:15px">связь слабая, хотя встреч больше</text><text x="60" y="510" class="note-em">Три встречи оказались вдвое информативнее пяти: одного счётчика мало.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="210" rx="12" class="box-red"></rect>
<text x="86" y="182" class="lbl-b">the–on</text><text x="86" y="222" class="mono" style="font-size:15px">30 · 24 / 192 = 3,75 ожидалось</text><text x="86" y="254" class="mono" style="font-size:15px">фактически 3</text><text x="86" y="286" class="mono" style="font-size:15px">log₂ 0,8000 = −0,3219</text><rect x="500" y="140" width="400" height="210" rx="12" class="box"></rect>
<text x="526" y="182" class="lbl-b">Что значит минус</text><text x="526" y="222" class="note" style="font-size:15px">слова стоят рядом</text><text x="526" y="254" class="note" style="font-size:15px">реже, чем случайно,</text><text x="526" y="286" class="note" style="font-size:15px">но на редких парах это шум</text><rect x="60" y="390" width="840" height="120" rx="12" class="box-grn"></rect>
<text x="88" y="436" class="lbl-b">PPMI(w, c) = max(0, PMI(w, c))</text>
<text x="88" y="478" class="note">Отрицательные значения обнуляем: чтобы уверенно утверждать «эти слова избегают друг друга»,</text>
<text x="88" y="504" class="note">нужен корпус на порядки больше нашего.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ПАРА</text><text x="330" y="160" class="hdr">СЧЁТЧИК</text><text x="500" y="160" class="hdr">PMI</text><text x="660" y="160" class="hdr">PPMI</text>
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
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="472" class="note">Нулей в матрице стало 67 из 121 вместо 63: четыре ячейки обнулила обрезка.</text>
<text x="90" y="504" class="note-em">Посмотрите на первые две строки: три встречи дали максимум по всей матрице.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ПАРА</text><text x="380" y="160" class="hdr">ПО СЧЁТЧИКАМ</text><text x="620" y="160" class="hdr">ПО PPMI</text>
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
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="480" class="caption-red">Последняя строка показывает цену метода: артикли тоже просели.</text>
<text x="90" y="512" class="note">PMI смещён в пользу редких пар, и на маленьком корпусе это заметно сильнее всего.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · числовой пример</div>
      <h4>Что берём из матрицы</h4>
      <p>Три числа на пару слов плюс общий итог N = 192</p><p class="stage-context">Все счётчики взяты из матрицы совстречаемости сквозного корпуса; N = 192 пары.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · числовой пример</div>
      <h4>Сколько встреч ожидалось бы случайно</h4>
      <p>N(w) · N(c) / N: оценка для случая, когда слова независимы</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · числовой пример</div>
      <h4>Логарифм отношения и называют PMI</h4>
      <p>Логарифм нужен, чтобы «вдвое чаще» и «вдвое реже» были симметричны</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · числовой пример</div>
      <h4>Отрицательные значения</h4>
      <p>Пара the–on встречается реже, чем можно было бы ожидать</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · числовой пример</div>
      <h4>Что стало с матрицей</h4>
      <p>Нулей стало больше, но каждое оставшееся число теперь означает связь</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · числовой пример</div>
      <h4>Как изменились косинусы</h4>
      <p>Косинус похожих слов остался высоким, у пары cat–the упал вдвое</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">PPMI обрезает отрицательные значения: нам нужен сигнал «вместе чаще случайного», а не «вместе реже случайного».</p>

### Сжатие: от 11 столбцов к 3 направлениям

<p>
  Начнём с аналогии. Представим, что цвет закодирован восемью битами, а нам разрешено оставить только четыре. Какие оставить?
</p>

<div class="stage" id="stage-s17" tabindex="0"><div class="stage-figure"><svg aria-label="Аналогия с цветами: 8 бит → 4 бита" class="sd" id="s17" role="img" style="max-width:540px;margin:0 auto" viewbox="30 8 500 480"><style>#s17 { font-family: Helvetica, Arial, sans-serif; } #s17 text { fill: #111111; }</style><defs><marker id="s17-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs><rect fill="#CFEBBF" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="42"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="124">very light</text><rect fill="#9FD87F" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="146"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="228">light</text><rect fill="#4E9A33" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="250"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="332">dark</text><rect fill="#24561A" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="354"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="436">very dark</text><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="238" y="26">оттенок</text><text fill="#4E7F12" font-size="12.5" font-weight="700" text-anchor="middle" x="432" y="26">цвет</text><g data-key="full" data-only="1"><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="388">1</text><text fill="#6B665E" font-size="12.5" font-style="italic" font-weight="400" text-anchor="middle" x="292" y="466">восемь бит: коды четырёх зелёных различаются</text></g><g data-key="fad" data-only="1"><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="76">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="76">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="180">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="180">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="180">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="180">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="180">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="180">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="180">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="180">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="284">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="284">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="284">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="284">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="284">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="284">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="284">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="284">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="388">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="388">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="388">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="388">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="388">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="388">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="388">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="388">1</text><rect fill="#EDF6E3" height="20.150000000000002" rx="10.14" stroke="none" stroke-width="0" width="332.0" x="126.0" y="453.65"></rect><text fill="#4E7F12" font-size="13" font-weight="600" text-anchor="middle" x="292" y="466.65">остались 4 бита: у всех 1011, «зелёный»</text></g></svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Назад</button><button data-nav="next" type="button">Далее →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="full b1" data-on="full b1 b2 b3"><div class="step-kicker">Шаг 1 из 2</div><h4>Восемь бит на цвет</h4><div class="slide-points"><ul><li>Для аналогии пусть цвета кодируются 8 битами</li></ul></div><p>Код каждого цвета состоит из двух половин: левые 4 бита задают оттенок (very light … very dark), правые 4 бита сам цвет green.</p><div class="slide-points"><ul><li>Представления очень светлого, светлого, тёмного и очень тёмного зелёного будут выглядеть по-разному</li></ul></div><p>Если сравнивать восьмибитные коды целиком, четыре зелёных отличаются друг от друга в двух битах из восьми: так же, как отличались бы, например, светло-зелёный и светло-красный с похожим хвостом.</p><div class="slide-points"><ul><li>А что, если нужно сжать их до 4 бит? (аналог сжатия <span class="math-inline" data-tex="m \times m"></span> значений в <span class="math-inline" data-tex="m + m + 1"></span> значение)</li></ul></div><p>Вопрос переносится на SVD: у нас есть бюджет чисел меньше исходного, и надо решить, что сохранить.</p></div>
<div class="step-panel" data-focus="fad b4" data-on="b1 b2 b3 fad b4 b5"><div class="step-kicker">Шаг 2 из 2</div><h4>Оставляем важное, и сходство проявляется</h4><div class="slide-points"><ul><li>Оставим 4 самых важных бита, и прежде (слегка) скрытое сходство цветов станет очевидным</li></ul></div><p>Левые половины погасли: оттенок признан менее важным. Все четыре кода стали одинаковыми: 1011, «зелёный». Сходство, которое было размазано по восьми битам, теперь видно сразу.</p><div class="slide-points"><ul><li>Нечто подобное гарантирует SVD (сохранить самую важную информацию и обнаружить латентное сходство слов)</li></ul></div><p>Разница с аналогией в том, что SVD не выбирает готовые биты, а строит новые оси: линейные комбинации исходных столбцов, упорядоченные по важности.</p></div>
</div>
</div>

<p>Матрицу PPMI раскладываем усечённым SVD: <code>PPMI ≈ U<sub>d</sub> · Σ<sub>d</sub> · V<sub>d</sub>ᵀ</code>, а вектором слова берём строку <code>U<sub>d</sub> · Σ<sub>d</sub></code> формы <code>1 × d</code>. Разберём по шагам: формы всех трёх множителей, сингулярные числа и что происходит с отдельными ячейками при восстановлении.</p>

<div class="stage" id="stageC10" tabindex="0">
  <div class="stage-figure">
<svg id="svdViz" data-part="" viewBox="0 117 960 465" role="img" aria-label="Пошаговая визуализация: усечённое разложение матрицы PPMI"><style>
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
<g id="scene"><text x="380" y="142" class="tick">a</text><text x="420" y="142" class="tick">ate</text><text x="460" y="142" class="tick">bon</text><text x="500" y="142" class="tick">cat</text><text x="540" y="142" class="tick">dog</text><text x="580" y="142" class="tick">fis</text><text x="620" y="142" class="tick">mat</text><text x="660" y="142" class="tick">on</text><text x="700" y="142" class="tick">sat</text><text x="740" y="142" class="tick">sof</text><text x="780" y="142" class="tick">the</text><text x="352" y="171" class="tick" text-anchor="end">a</text><rect x="360" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="171" class="cellv" fill="#c9c5be">·</text><rect x="400" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="420" y="171" class="cellv">0,68</text><rect x="440" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="460" y="171" class="cellv">1,09</text><rect x="480" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="500" y="171" class="cellv">0,51</text><rect x="520" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="540" y="171" class="cellv">0,83</text><rect x="560" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="580" y="171" class="cellv">0,09</text><rect x="600" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="620" y="171" class="cellv">0,09</text><rect x="640" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="171" class="cellv" fill="#c9c5be">·</text><rect x="680" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="700" y="171" class="cellv">0,68</text><rect x="720" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="740" y="171" class="cellv">1,09</text><rect x="760" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="171" class="cellv" fill="#c9c5be">·</text><text x="352" y="205" class="tick" text-anchor="end">ate</text><rect x="360" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="380" y="205" class="cellv">0,68</text><rect x="400" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="205" class="cellv" fill="#c9c5be">·</text><rect x="440" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="460" y="205" class="cellv">2,00</text><rect x="480" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="205" class="cellv">0,41</text><rect x="520" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="205" class="cellv">0,41</text><rect x="560" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="580" y="205" class="cellv">2,00</text><rect x="600" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="205" class="cellv" fill="#c9c5be">·</text><rect x="640" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="205" class="cellv" fill="#c9c5be">·</text><rect x="680" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="205" class="cellv" fill="#c9c5be">·</text><rect x="720" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="205" class="cellv" fill="#c9c5be">·</text><rect x="760" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="780" y="205" class="cellv">0,68</text><text x="352" y="239" class="tick" text-anchor="end">bone</text><rect x="360" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="380" y="239" class="cellv">1,09</text><rect x="400" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="420" y="239" class="cellv">2,00</text><rect x="440" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="239" class="cellv" fill="#c9c5be">·</text><rect x="480" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="239" class="cellv" fill="#c9c5be">·</text><rect x="520" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="239" class="cellv" fill="#c9c5be">·</text><rect x="560" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="239" class="cellv" fill="#c9c5be">·</text><rect x="600" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="239" class="cellv" fill="#c9c5be">·</text><rect x="640" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="239" class="cellv" fill="#c9c5be">·</text><rect x="680" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="239" class="cellv" fill="#c9c5be">·</text><rect x="720" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="239" class="cellv" fill="#c9c5be">·</text><rect x="760" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="780" y="239" class="cellv">0,09</text><text x="352" y="273" class="tick" text-anchor="end">cat</text><rect x="360" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="380" y="273" class="cellv">0,51</text><rect x="400" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="420" y="273" class="cellv">0,41</text><rect x="440" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="273" class="cellv" fill="#c9c5be">·</text><rect x="480" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="273" class="cellv" fill="#c9c5be">·</text><rect x="520" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="273" class="cellv" fill="#c9c5be">·</text><rect x="560" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="273" class="cellv" fill="#c9c5be">·</text><rect x="600" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="273" class="cellv" fill="#c9c5be">·</text><rect x="640" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="660" y="273" class="cellv">0,41</text><rect x="680" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="700" y="273" class="cellv">0,41</text><rect x="720" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="273" class="cellv" fill="#c9c5be">·</text><rect x="760" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="780" y="273" class="cellv">0,83</text><text x="352" y="307" class="tick" text-anchor="end">dog</text><rect x="360" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="380" y="307" class="cellv">0,83</text><rect x="400" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="420" y="307" class="cellv">0,41</text><rect x="440" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="307" class="cellv" fill="#c9c5be">·</text><rect x="480" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="307" class="cellv" fill="#c9c5be">·</text><rect x="520" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="307" class="cellv" fill="#c9c5be">·</text><rect x="560" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="307" class="cellv" fill="#c9c5be">·</text><rect x="600" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="307" class="cellv" fill="#c9c5be">·</text><rect x="640" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="660" y="307" class="cellv">0,41</text><rect x="680" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="700" y="307" class="cellv">0,41</text><rect x="720" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="307" class="cellv" fill="#c9c5be">·</text><rect x="760" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="780" y="307" class="cellv">0,51</text><text x="352" y="341" class="tick" text-anchor="end">fish</text><rect x="360" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="380" y="341" class="cellv">0,09</text><rect x="400" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="420" y="341" class="cellv">2,00</text><rect x="440" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="341" class="cellv" fill="#c9c5be">·</text><rect x="480" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="341" class="cellv" fill="#c9c5be">·</text><rect x="520" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="341" class="cellv" fill="#c9c5be">·</text><rect x="560" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="341" class="cellv" fill="#c9c5be">·</text><rect x="600" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="341" class="cellv" fill="#c9c5be">·</text><rect x="640" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="341" class="cellv" fill="#c9c5be">·</text><rect x="680" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="341" class="cellv" fill="#c9c5be">·</text><rect x="720" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="341" class="cellv" fill="#c9c5be">·</text><rect x="760" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="780" y="341" class="cellv">1,09</text><text x="352" y="375" class="tick" text-anchor="end">mat</text><rect x="360" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="380" y="375" class="cellv">0,09</text><rect x="400" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="375" class="cellv" fill="#c9c5be">·</text><rect x="440" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="375" class="cellv" fill="#c9c5be">·</text><rect x="480" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="375" class="cellv" fill="#c9c5be">·</text><rect x="520" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="375" class="cellv" fill="#c9c5be">·</text><rect x="560" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="375" class="cellv" fill="#c9c5be">·</text><rect x="600" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="375" class="cellv" fill="#c9c5be">·</text><rect x="640" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="660" y="375" class="cellv">2,00</text><rect x="680" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="375" class="cellv" fill="#c9c5be">·</text><rect x="720" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="375" class="cellv" fill="#c9c5be">·</text><rect x="760" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="780" y="375" class="cellv">1,09</text><text x="352" y="409" class="tick" text-anchor="end">on</text><rect x="360" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="409" class="cellv" fill="#c9c5be">·</text><rect x="400" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="409" class="cellv" fill="#c9c5be">·</text><rect x="440" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="409" class="cellv" fill="#c9c5be">·</text><rect x="480" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="409" class="cellv">0,41</text><rect x="520" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="409" class="cellv">0,41</text><rect x="560" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="409" class="cellv" fill="#c9c5be">·</text><rect x="600" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="620" y="409" class="cellv">2,00</text><rect x="640" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="409" class="cellv" fill="#c9c5be">·</text><rect x="680" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.53)"></rect><text x="700" y="409" class="cellv">1,00</text><rect x="720" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="740" y="409" class="cellv">2,00</text><rect x="760" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="409" class="cellv" fill="#c9c5be">·</text><text x="352" y="443" class="tick" text-anchor="end">sat</text><rect x="360" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="380" y="443" class="cellv">0,68</text><rect x="400" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="443" class="cellv" fill="#c9c5be">·</text><rect x="440" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="443" class="cellv" fill="#c9c5be">·</text><rect x="480" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="443" class="cellv">0,41</text><rect x="520" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="443" class="cellv">0,41</text><rect x="560" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="443" class="cellv" fill="#c9c5be">·</text><rect x="600" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="443" class="cellv" fill="#c9c5be">·</text><rect x="640" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.53)"></rect><text x="660" y="443" class="cellv">1,00</text><rect x="680" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="443" class="cellv" fill="#c9c5be">·</text><rect x="720" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="443" class="cellv" fill="#c9c5be">·</text><rect x="760" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="780" y="443" class="cellv">0,68</text><text x="352" y="477" class="tick" text-anchor="end">sofa</text><rect x="360" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="380" y="477" class="cellv">1,09</text><rect x="400" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="477" class="cellv" fill="#c9c5be">·</text><rect x="440" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="477" class="cellv" fill="#c9c5be">·</text><rect x="480" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="477" class="cellv" fill="#c9c5be">·</text><rect x="520" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="477" class="cellv" fill="#c9c5be">·</text><rect x="560" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="477" class="cellv" fill="#c9c5be">·</text><rect x="600" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="477" class="cellv" fill="#c9c5be">·</text><rect x="640" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="660" y="477" class="cellv">2,00</text><rect x="680" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="477" class="cellv" fill="#c9c5be">·</text><rect x="720" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="477" class="cellv" fill="#c9c5be">·</text><rect x="760" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="780" y="477" class="cellv">0,09</text><text x="352" y="511" class="tick" text-anchor="end">the</text><rect x="360" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="511" class="cellv" fill="#c9c5be">·</text><rect x="400" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="420" y="511" class="cellv">0,68</text><rect x="440" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="460" y="511" class="cellv">0,09</text><rect x="480" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="500" y="511" class="cellv">0,83</text><rect x="520" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="540" y="511" class="cellv">0,51</text><rect x="560" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="580" y="511" class="cellv">1,09</text><rect x="600" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="620" y="511" class="cellv">1,09</text><rect x="640" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="511" class="cellv" fill="#c9c5be">·</text><rect x="680" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="700" y="511" class="cellv">0,68</text><rect x="720" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="740" y="511" class="cellv">0,09</text><rect x="760" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="511" class="cellv" fill="#c9c5be">·</text><text x="60" y="170" class="lbl-b">Строка: слово,</text>
<text x="60" y="196" class="lbl-b">столбец: контекст</text>
<text x="60" y="240" class="note">Насыщенность клетки:</text>
<text x="60" y="266" class="note">величина PPMI: от 0 (серое)</text>
<text x="60" y="292" class="note">до 2,00 (тёмно-зелёное).</text>
<text x="60" y="336" class="note">Точка: ноль, пара</text>
<text x="60" y="362" class="note">встречается не чаще,</text>
<text x="60" y="388" class="note">чем случайно.</text>
<text x="60" y="432" class="note-em">Каждое слово описано</text>
<text x="60" y="458" class="note-em">одиннадцатью числами,</text>
<text x="60" y="484" class="note-em">и больше половины чисел</text>
<text x="60" y="510" class="note-em">в таблице нули. Её и сожмём.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="70" y="200" width="150" height="150" rx="6" class="blk"></rect><text x="145" y="281" class="lbl-b" text-anchor="middle">PPMI</text><text x="145" y="376" class="val">11 × 11</text><rect x="300" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="375" y="281" class="lbl-b" text-anchor="middle">U</text><text x="375" y="376" class="val">11 × 11</text><rect x="500" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="575" y="281" class="lbl-b" text-anchor="middle">Σ</text><text x="575" y="376" class="val">11 × 11</text><rect x="700" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="775" y="281" class="lbl-b" text-anchor="middle">Vᵀ</text><text x="775" y="376" class="val">11 × 11</text><text x="260" y="282" class="op">=</text><text x="475" y="282" class="op">·</text><text x="675" y="282" class="op">·</text><text x="70" y="150" class="note">U: новые направления для строк, Vᵀ: для столбцов, Σ: диагональ важностей.</text>
<rect x="70" y="410" width="380" height="150" rx="12" class="box"></rect>
<text x="96" y="450" class="lbl-b">Пока ничего не выиграли</text>
<text x="96" y="486" class="note">Три матрицы 11 × 11 вместо одной:</text>
<text x="96" y="514" class="note">363 числа против 121.</text>
<text x="96" y="542" class="note">Смысл появится на шаге 4.</text>
<rect x="480" y="410" width="420" height="150" rx="12" class="box-yel"></rect>
<text x="506" y="450" class="lbl-b">Наша матрица симметрична</text>
<text x="506" y="486" class="note">Слово и контекст из одного словаря,</text>
<text x="506" y="514" class="note">поэтому V совпадает с U с точностью</text>
<text x="506" y="542" class="note">до знака: достаточно смотреть на U.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="70" y1="480" x2="900" y2="480" class="axis"></line><rect x="78" y="280" width="60" height="200" rx="4" class="bar"></rect><text x="108" y="270" class="tick">4,190</text><text x="108" y="500" class="tick">1</text><text x="108" y="522" class="tick" fill="#8a857d">33,02</text><rect x="152" y="311.3435329498532" width="60" height="168.65646705014677" rx="4" class="bar"></rect><text x="182" y="301.3435329498532" class="tick">3,533</text><text x="182" y="500" class="tick">2</text><text x="182" y="522" class="tick" fill="#8a857d">56,50</text><rect x="226" y="339.4171420388095" width="60" height="140.5828579611905" rx="4" class="bar"></rect><text x="256" y="329.4171420388095" class="tick">2,945</text><text x="256" y="500" class="tick">3</text><text x="256" y="522" class="tick" fill="#8a857d">72,81</text><rect x="300" y="342.5104422751033" width="60" height="137.48955772489674" rx="4" class="bar"></rect><text x="330" y="332.5104422751033" class="tick">2,880</text><text x="330" y="500" class="tick">4</text><text x="330" y="522" class="tick" fill="#8a857d">88,42</text><rect x="374" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="404" y="400.76353915554813" class="tick">1,450</text><text x="404" y="500" class="tick">5</text><text x="404" y="522" class="tick" fill="#8a857d">92,37</text><rect x="448" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="478" y="400.76353915554813" class="tick">1,450</text><text x="478" y="500" class="tick">6</text><text x="478" y="522" class="tick" fill="#8a857d">96,33</text><rect x="522" y="431.0752559849154" width="60" height="48.924744015084606" rx="4" class="bar"></rect><text x="552" y="421.0752559849154" class="tick">1,025</text><text x="552" y="500" class="tick">7</text><text x="552" y="522" class="tick" fill="#8a857d">98,31</text><rect x="596" y="441.553333174213" width="60" height="38.44666682578705" rx="4" class="bar"></rect><text x="626" y="431.553333174213" class="tick">0,805</text><text x="626" y="500" class="tick">8</text><text x="626" y="522" class="tick" fill="#8a857d">99,53</text><rect x="670" y="456.0412440031506" width="60" height="23.958755996849415" rx="4" class="bar"></rect><text x="700" y="446.0412440031506" class="tick">0,502</text><text x="700" y="500" class="tick">9</text><text x="700" y="522" class="tick" fill="#8a857d">100,00</text><rect x="744" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="774" y="470" class="tick">0,000</text><text x="774" y="500" class="tick">10</text><text x="774" y="522" class="tick" fill="#8a857d">100,00</text><rect x="818" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="848" y="470" class="tick">0,000</text><text x="848" y="500" class="tick">11</text><text x="848" y="522" class="tick" fill="#8a857d">100,00</text><text x="70" y="548" class="note">номер направления (сверху сингулярное число, снизу накопленная доля дисперсии, %)</text><text x="70" y="150" class="note">Направления отсортированы по важности. Вклад считается по квадрату числа:</text>
<text x="70" y="180" class="note">4,1897² / (сумма квадратов) = 33,02 %: столько объясняет одно первое направление.</text>
<text x="70" y="212" class="caption-red">Два последних числа равны нулю: ранг матрицы 9, а не 11.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="70" y="200" width="150" height="150" rx="6" class="blk"></rect><text x="145" y="281" class="lbl-b" text-anchor="middle">PPMI</text><text x="145" y="376" class="val">11 × 11</text><rect x="300" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="375" y="281" class="lbl-b" text-anchor="middle">U</text><text x="375" y="376" class="val">11 × 3</text><rect x="500" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="575" y="281" class="lbl-b" text-anchor="middle">Σ</text><text x="575" y="376" class="val">3 × 3</text><rect x="700" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="775" y="281" class="lbl-b" text-anchor="middle">Vᵀ</text><text x="775" y="376" class="val">3 × 11</text><text x="260" y="282" class="op">=</text><text x="475" y="282" class="op">·</text><text x="675" y="282" class="op">·</text><rect x="300" y="200" width="40.90909090909091" height="150" class="keep"></rect><text x="320.45454545454544" y="280" class="val">U₃</text><rect x="500" y="200" width="40.90909090909091" height="40.90909090909091" class="keep"></rect><rect x="700" y="200" width="150" height="40.90909090909091" class="keep"></rect><text x="775" y="225.45454545454544" class="val">V₃ᵀ</text><text x="70" y="150" class="note">Зелёное оставляем, всё остальное отбрасываем.</text>
<rect x="70" y="410" width="380" height="150" rx="12" class="box-grn"></rect>
<text x="96" y="450" class="lbl-b">Хранение</text>
<text x="96" y="486" class="note">33 + 3 + 33 = 69 чисел</text>
<text x="96" y="514" class="note">против 121 в исходной матрице,</text>
<text x="96" y="542" class="note">и это при |V| всего 11.</text>
<rect x="480" y="410" width="420" height="150" rx="12" class="box"></rect>
<text x="506" y="450" class="lbl-b">При |V| = 50 000</text>
<text x="506" y="486" class="note">2,5 млрд ячеек против 15 млн</text>
<text x="506" y="514" class="note">при D = 300: в 166,7 раза меньше,</text>
<text x="506" y="542" class="note">ради этого и усекают.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">СТРОКА U₃ ДЛЯ СЛОВА cat</text><rect x="70" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="138" y="199" class="val">−0,2079</text><rect x="220" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="288" y="199" class="val">0,1571</text><rect x="370" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="438" y="199" class="val">−0,0202</text><text x="70" y="266" class="hdr">СИНГУЛЯРНЫЕ ЧИСЛА Σ₃</text><rect x="70" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="138" y="315" class="val">4,1897</text><rect x="220" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="288" y="315" class="val">3,5331</text><rect x="370" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="438" y="315" class="val">2,9450</text><text x="70" y="382" class="hdr">ПОЭЛЕМЕНТНОЕ ПРОИЗВЕДЕНИЕ: ВЕКТОР СЛОВА cat</text><rect x="70" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="138" y="431" class="val">−0,8711</text><rect x="220" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="288" y="431" class="val">0,5549</text><rect x="370" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="438" y="431" class="val">−0,0594</text><text x="70" y="486" class="note">−0,2079 · 4,1897 = −0,8711, и так по каждой из трёх координат.</text>
<text x="70" y="516" class="note">Множитель Σ нужен, чтобы важное направление весило больше второстепенного.</text>
<text x="70" y="552" class="note-em">Ровно эти три числа лежали в таблице E из части 1.</text>
<rect x="560" y="150" width="340" height="300" rx="12" class="box"></rect>
<text x="586" y="192" class="lbl-b">Формула целиком</text>
<text x="586" y="234" class="mono" style="font-size:14px">E = U₃ · Σ₃</text>
<text x="586" y="272" class="note">форма (11 × 3) · (3 × 3) = 11 × 3</text>
<text x="586" y="320" class="note">Строка i этой матрицы:</text>
<text x="586" y="348" class="note">вектор i-го слова словаря.</text>
<text x="586" y="396" class="note">Столбцы теперь не «контексты»,</text>
<text x="586" y="424" class="note">а латентные направления,</text>
<text x="586" y="452" class="note">у которых нет отдельных имён.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">ЯЧЕЙКА</text>
<text x="300" y="150" class="hdr">БЫЛО В PPMI</text>
<text x="480" y="150" class="hdr">СТАЛО ПОСЛЕ d = 3</text>
<text x="700" y="150" class="hdr">ЧТО ПРОИЗОШЛО</text>
<line x1="70" y1="162" x2="900" y2="162" class="rowline"></line><text x="70" y="202" class="val" text-anchor="start">mat–on</text>
<text x="300" y="202" class="val" text-anchor="start">2,0000</text>
<text x="480" y="202" class="val" text-anchor="start">1,8110</text>
<text x="700" y="202" class="note">сохранена</text>
<line x1="70" y1="218" x2="900" y2="218" class="rowline"></line><text x="70" y="248" class="val" text-anchor="start">cat–the</text>
<text x="300" y="248" class="val" text-anchor="start">0,8301</text>
<text x="480" y="248" class="val" text-anchor="start">0,4431</text>
<text x="700" y="248" class="note">ослаблена</text>
<line x1="70" y1="264" x2="900" y2="264" class="rowline"></line><text x="70" y="294" class="val" text-anchor="start">cat–sat</text>
<text x="300" y="294" class="val" text-anchor="start">0,4150</text>
<text x="480" y="294" class="val" text-anchor="start">0,0830</text>
<text x="700" y="294" class="note">почти потеряна</text>
<line x1="70" y1="310" x2="900" y2="310" class="rowline"></line><text x="70" y="340" class="val" text-anchor="start">fish–bone</text>
<text x="300" y="340" class="val" text-anchor="start">0,0000</text>
<text x="480" y="340" class="val" text-anchor="start">0,6179</text>
<text x="700" y="340" class="note" fill="#4d7a14">появилась</text>
<line x1="70" y1="356" x2="900" y2="356" class="rowline"></line><text x="70" y="386" class="val" text-anchor="start">cat–dog</text>
<text x="300" y="386" class="val" text-anchor="start">0,0000</text>
<text x="480" y="386" class="val" text-anchor="start">0,0952</text>
<text x="700" y="386" class="note" fill="#4d7a14">появилась</text>
<line x1="70" y1="402" x2="900" y2="402" class="rowline"></line><rect x="70" y="420" width="830" height="140" rx="12" class="box-grn"></rect>
<text x="96" y="462" class="lbl-b">Посмотрите на две последние строки</text>
<text x="96" y="500" class="note">fish и bone ни разу не стояли в одном окне, их ячейка была строго нулевой.</text>
<text x="96" y="530" class="note">Разложение восстановило её как 0,6179 по общим соседям (оба идут после ate).</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><rect x="70" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="96" y="182" class="lbl-b">Ошибка восстановления</text>
<text x="96" y="224" class="mono">‖PPMI − U₃Σ₃V₃ᵀ‖² = 14,4537</text>
<text x="96" y="258" class="mono">‖PPMI‖² = 53,1627</text>
<text x="96" y="296" class="note-em">сохранено 72,81 %</text>
<rect x="500" y="140" width="400" height="180" rx="12" class="box-yel"></rect>
<text x="526" y="182" class="lbl-b">Почему это не потеря</text>
<text x="526" y="222" class="note">Отброшены направления, в которых</text>
<text x="526" y="250" class="note">различаются редкие случайные пары.</text>
<text x="526" y="288" class="note">Остались те, где различаются классы слов.</text><text x="70" y="368" class="hdr">ПАРА</text>
<text x="330" y="368" class="hdr">cos ПО PPMI (11 чисел)</text>
<text x="640" y="368" class="hdr">cos ПО ВЕКТОРАМ (3 числа)</text>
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
<g id="scene"><line x1="70" y1="480" x2="900" y2="480" class="axis"></line><rect x="78" y="280" width="60" height="200" rx="4" class="bar-keep"></rect><text x="108" y="270" class="tick">4,190</text><text x="108" y="500" class="tick">1</text><text x="108" y="522" class="tick" fill="#8a857d">33,02</text><rect x="152" y="311.3435329498532" width="60" height="168.65646705014677" rx="4" class="bar-keep"></rect><text x="182" y="301.3435329498532" class="tick">3,533</text><text x="182" y="500" class="tick">2</text><text x="182" y="522" class="tick" fill="#8a857d">56,50</text><rect x="226" y="339.4171420388095" width="60" height="140.5828579611905" rx="4" class="bar-keep"></rect><text x="256" y="329.4171420388095" class="tick">2,945</text><text x="256" y="500" class="tick">3</text><text x="256" y="522" class="tick" fill="#8a857d">72,81</text><rect x="300" y="342.5104422751033" width="60" height="137.48955772489674" rx="4" class="bar"></rect><text x="330" y="332.5104422751033" class="tick">2,880</text><text x="330" y="500" class="tick">4</text><text x="330" y="522" class="tick" fill="#8a857d">88,42</text><rect x="374" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="404" y="400.76353915554813" class="tick">1,450</text><text x="404" y="500" class="tick">5</text><text x="404" y="522" class="tick" fill="#8a857d">92,37</text><rect x="448" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="478" y="400.76353915554813" class="tick">1,450</text><text x="478" y="500" class="tick">6</text><text x="478" y="522" class="tick" fill="#8a857d">96,33</text><rect x="522" y="431.0752559849154" width="60" height="48.924744015084606" rx="4" class="bar"></rect><text x="552" y="421.0752559849154" class="tick">1,025</text><text x="552" y="500" class="tick">7</text><text x="552" y="522" class="tick" fill="#8a857d">98,31</text><rect x="596" y="441.553333174213" width="60" height="38.44666682578705" rx="4" class="bar"></rect><text x="626" y="431.553333174213" class="tick">0,805</text><text x="626" y="500" class="tick">8</text><text x="626" y="522" class="tick" fill="#8a857d">99,53</text><rect x="670" y="456.0412440031506" width="60" height="23.958755996849415" rx="4" class="bar"></rect><text x="700" y="446.0412440031506" class="tick">0,502</text><text x="700" y="500" class="tick">9</text><text x="700" y="522" class="tick" fill="#8a857d">100,00</text><rect x="744" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="774" y="470" class="tick">0,000</text><text x="774" y="500" class="tick">10</text><text x="774" y="522" class="tick" fill="#8a857d">100,00</text><rect x="818" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="848" y="470" class="tick">0,000</text><text x="848" y="500" class="tick">11</text><text x="848" y="522" class="tick" fill="#8a857d">100,00</text><text x="70" y="548" class="note">номер направления (сверху сингулярное число, снизу накопленная доля дисперсии, %)</text><text x="70" y="150" class="note">Зелёным отмечены три оставленных направления: 72,81 % дисперсии.</text>
<text x="70" y="182" class="note">Четвёртое добавило бы ещё 15,61 % и подняло бы сумму до 88,42 %.</text>
<text x="70" y="214" class="caption-red">Слишком большое d вернёт шум исходных счётчиков, слишком маленькое склеит разные слова.</text></g>
</g><g data-key="s8" data-only="1">
<g id="scene"><rect x="70" y="140" width="830" height="170" rx="12" class="box-red"></rect>
<text x="96" y="182" class="lbl-b">Одинаковые строки после усечения</text>
<text x="96" y="222" class="mono" style="font-size:14px">cat = dog = (−0,8711;  0,5549; −0,0594)</text>
<text x="96" y="252" class="mono" style="font-size:14px">fish = bone,  mat = sofa,  the = a</text>
<text x="96" y="288" class="note">Косинус между ними ровно 1,0000: различий не осталось совсем.</text>
<rect x="70" y="350" width="400" height="210" rx="12" class="box"></rect>
<text x="96" y="392" class="lbl-b">Почему так вышло</text>
<text x="96" y="430" class="note">Корпус слишком правильный: cat и dog</text>
<text x="96" y="458" class="note">различались только тем, с каким</text>
<text x="96" y="486" class="note">артиклем чаще стоят. Это различие</text>
<text x="96" y="514" class="note">целиком попало в отброшенные</text>
<text x="96" y="542" class="note">направления.</text>
<rect x="500" y="350" width="400" height="210" rx="12" class="box-grn"></rect>
<text x="526" y="392" class="lbl-b">Что из этого следует</text>
<text x="526" y="430" class="note">Усечение решает,</text>
<text x="526" y="458" class="note">какие различия считать шумом.</text>
<text x="526" y="496" class="note">На настоящем корпусе таких</text>
<text x="526" y="524" class="note">совпадений не бывает, но сам</text>
<text x="526" y="552" class="note">механизм ровно этот.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Что раскладываем</h4>
      <p>Матрица PPMI 11 × 11: 121 ячейка, из них 67 нулей</p><p class="stage-context">Сингулярные числа, восстановленные ячейки, ошибка и косинусы посчитаны numpy на матрице PPMI сквозного корпуса.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Разложение на три множителя</h4>
      <p>PPMI = U · Σ · Vᵀ: пока без сжатия, точное равенство</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Сингулярные числа: сколько весит каждое направление</h4>
      <p>Первые четыре несут 88,42 % дисперсии, последние два равны нулю</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Оставляем три направления</h4>
      <p>U₃ 11 × 3, Σ₃ 3 × 3, V₃ᵀ 3 × 11: вместо 121 числа хватает 69</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Вектор слова: строка U₃, растянутая на Σ₃</h4>
      <p>Умножаем строку из U на сингулярные числа и получаем те самые три числа</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Что стало с исходной матрицей</h4>
      <p>U₃ · Σ₃ · V₃ᵀ даёт приближение: часть связей ослабла, а часть появилась</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>Насколько точным осталось приближение</h4>
      <p>Сохранено 72,81 %, и потери оказались полезными</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Шаг 8 · схема</div>
      <h4>Как выбирают число направлений</h4>
      <p>Смотрят, где кривая накопленной дисперсии перестаёт круто расти</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">Шаг 9 · схема</div>
      <h4>Оговорка про наш корпус</h4>
      <p>При d = 3 некоторые слова стали неразличимы</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Разложение точное; приближением результат становится только после отбрасывания направлений на шаге 4.</p>

<p>Ниже те же числа таблицей: их удобно сверять при чтении.</p>

<div class="eq" style="margin:16px 0">4,1897  3,5331  2,9450  2,8802  1,4504  1,4504  1,0249  0,8054  0,5019  0  0</div>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th><code>d</code></th><th>Форма таблицы</th><th>Доля дисперсии</th><th>Ошибка восстановления</th><th>cos(cat, dog)</th><th>cos(fish, bone)</th><th>cos(ate, sat)</th></tr></thead><tbody>
<tr><td>11 (без сжатия)</td><td><code>11 × 11</code></td><td>100 %</td><td>0</td><td>0,9292</td><td>0,8078</td><td>0,2760</td></tr>
<tr><td>4</td><td><code>11 × 4</code></td><td>88,42 %</td><td>6,1584</td><td>1,0000</td><td>1,0000</td><td>0,3149</td></tr>
<tr><td>3</td><td><code>11 × 3</code></td><td>72,81 %</td><td>14,4537</td><td>1,0000</td><td>1,0000</td><td>0,2625</td></tr>
<tr><td>2</td><td><code>11 × 2</code></td><td>56,50 %</td><td>23,1266</td><td>1,0000</td><td>1,0000</td><td>0,6282</td></tr>
</tbody></table></div>

<p>В этом примере сжатие усиливает сигнал: <code>fish</code> и <code>bone</code> ни разу не встретились в одном окне, косинус их строк был 0,8078, а после разложения стал 1,0000. Общие соседи оказались важнее прямой совстречаемости, ради этого разложение и делается.</p>

### Итоговая таблица векторов

<p>Вот те самые <code>11 × 3</code>, которые мы подставляли ещё в части 1. Теперь видно, откуда они взялись.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th>слово</th><th>индекс</th><th>d₁</th><th>d₂</th><th>d₃</th></tr></thead><tbody><tr><th>a</th><td>0</td><td>−1,4052</td><td>−0,9765</td><td>0,1186</td></tr><tr><th>ate</th><td>1</td><td>−1,8507</td><td>−0,3529</td><td>1,3248</td></tr><tr><th>bone</th><td>2</td><td>−1,2813</td><td>0,5276</td><td>0,9475</td></tr><tr><th>cat</th><td>3</td><td>−0,8711</td><td>0,5549</td><td>−0,0594</td></tr><tr><th>dog</th><td>4</td><td>−0,8711</td><td>0,5549</td><td>−0,0594</td></tr><tr><th>fish</th><td>5</td><td>−1,2813</td><td>0,5276</td><td>0,9475</td></tr><tr><th>mat</th><td>6</td><td>−1,0857</td><td>1,4859</td><td>−1,0508</td></tr><tr><th>on</th><td>7</td><td>−1,4410</td><td>−2,0457</td><td>−1,6177</td></tr><tr><th>sat</th><td>8</td><td>−0,9714</td><td>0,8235</td><td>−0,5114</td></tr><tr><th>sofa</th><td>9</td><td>−1,0857</td><td>1,4859</td><td>−1,0508</td></tr><tr><th>the</th><td>10</td><td>−1,4052</td><td>−0,9765</td><td>0,1186</td></tr></tbody></table></div>

<div class="callout-red"><strong>Оговорка:</strong> у <code>cat</code> и <code>dog</code> при <code>d = 3</code> получились одинаковые строки, и то же случилось с парами <code>fish/bone</code>, <code>mat/sofa</code>, <code>the/a</code>. Корпус слишком симметричен: единственное, чем эти слова различались, ушло в отброшенные компоненты. На настоящем тексте такого не бывает, но усечение и там решает, какие различия считать шумом.</div>

---

## Часть 6. LSA и tf-idf: когда контекстом становится документ

<p>LSA меняет определение контекста: теперь столбец отвечает не соседнему слову, а целому документу. Получаем матрицу <strong>термин × документ</strong>. Чтобы частые служебные слова не доминировали, ячейки заполняют значением <span class="term">tf-idf</span>.</p>

<p><code>tf</code> отвечает на вопрос «как часто слово встречается внутри этого документа?», а <code>idf</code> на вопрос «насколько это слово редкое по всей коллекции?». Слово, частое только в одном документе, получает большой вес; слово, которое есть почти везде, почти обнуляется.</p>

<p>Затем усечённый SVD сжимает документные координаты в небольшое латентное пространство. LSA тоже относится к count-based методам, просто контекст здесь гораздо шире окна.</p>

<p>Поменяем определение контекста. Пусть столбцом будет не соседнее слово, а целое предложение-документ: тогда матрица имеет форму <code>|V| × |D|</code>, у нас <code>11 × 12</code>. В ячейке записано, сколько раз слово встретилось в документе, с весом <code>idf</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>10</th><th>11</th><th>12</th><th>df</th><th>idf</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td>6</td><td>0,6931</td></tr><tr><th>ate</th><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>6</td><td>0,6931</td></tr><tr><th>bone</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>1,3863</td></tr><tr><th>cat</th><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr><tr><th>dog</th><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>6</td><td>0,6931</td></tr><tr><th>fish</th><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>3</td><td>1,3863</td></tr><tr><th>mat</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>3</td><td>1,3863</td></tr><tr><th>on</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr><tr><th>sat</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr><tr><th>sofa</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>1,3863</td></tr><tr><th>the</th><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td><td>0,6931</td></tr></tbody></table></div>

<p>Слово из шести документов получает <code>idf = ln(12/6) = 0,6931</code>, слово из трёх получает <code>ln(12/3) = 1,3863</code>, ровно вдвое больше. Если бы слово встречалось во всех двенадцати, его вес обнулился бы: <code>ln(12/12) = 0</code>.</p>

<div class="stage" id="stageC11" tabindex="0">
  <div class="stage-figure">
<svg id="lsaViz" data-part="" viewBox="0 90 960 441" role="img" aria-label="Пошаговая визуализация: Latent Semantic Analysis и tf-idf"><style>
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
<g id="scene"><text x="90" y="190" class="lead">Напомним идею count-based методов:</text>
<rect x="100" y="210" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="210" width="700" height="44" class="hl-bg"></rect>
<text x="128" y="238" class="body">Записать информацию о контекстах в векторы через статистику корпуса.</text>
<text x="90" y="312" class="lead" font-size="17">Нужно выбрать две вещи: что считать контекстом и как оценивать ячейку.</text>
<rect x="100" y="340" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="340" width="700" height="44" class="hl-bg"></rect>
<text x="128" y="368" class="body">В LSA контекст: целый <tspan class="grn" font-weight="700">документ</tspan>, а оценка связи: <tspan class="grn" font-weight="700">tf-idf</tspan>.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">документы</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">слова</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">каждая ячейка:</text>
<text x="735" y="344" class="lblk">сила связи между</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">документом</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">документ <tspan class="c">d</tspan> из коллекции <tspan class="c">D</tspan></text><text x="60" y="300" class="note">Вместо маленького окна LSA</text>
<text x="60" y="323" class="note">считает каждый документ <tspan class="c" font-weight="700">d</tspan> одним</text>
<text x="60" y="346" class="note">контекстом из коллекции <tspan class="c" font-weight="700">D</tspan>.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">документы</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">слова</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">каждая ячейка:</text>
<text x="735" y="344" class="lblk">сила связи между</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">документом</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">документ <tspan class="c">d</tspan> из коллекции <tspan class="c">D</tspan></text><text x="60" y="300" class="note">Одна строка на слово, один столбец</text>
<text x="60" y="323" class="note">на документ. Строка показывает</text>
<text x="60" y="346" class="note">профиль слова по всей коллекции.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">документы</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">слова</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">каждая ячейка:</text>
<text x="735" y="344" class="lblk">сила связи между</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">документом</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">документ <tspan class="c">d</tspan> из коллекции <tspan class="c">D</tspan></text>
<text x="60" y="306" class="head">Ячейка матрицы</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text><text x="86" y="430" class="note">Произведение <tspan class="w" font-weight="700">частоты слова</tspan> в документе и</text>
<text x="86" y="453" class="note"><tspan font-weight="700">обратной документной частоты</tspan>.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">документы</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">слова</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">каждая ячейка:</text>
<text x="735" y="344" class="lblk">сила связи между</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">документом</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">документ <tspan class="c">d</tspan> из коллекции <tspan class="c">D</tspan></text>
<text x="60" y="306" class="head">Ячейка матрицы</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text>
<line x1="300" y1="366" x2="252" y2="402" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="252" y="424" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>)</text>
<text x="252" y="450" class="note" text-anchor="middle">частота слова</text><text x="60" y="492" class="note">Чем чаще <tspan class="w" font-weight="700">w</tspan> встречается в <tspan class="c" font-weight="700">d</tspan>, тем больше tf.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">документы</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">слова</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">каждая ячейка:</text>
<text x="735" y="344" class="lblk">сила связи между</text>
<text x="735" y="364" class="lblk"><tspan class="grn" font-weight="700">словом</tspan> и <tspan fill="#111" font-weight="700">документом</tspan></text>
<text x="60" y="200" class="head">Контекст</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">документ <tspan class="c">d</tspan> из коллекции <tspan class="c">D</tspan></text>
<text x="60" y="306" class="head">Ячейка матрицы</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text>
<line x1="300" y1="366" x2="252" y2="402" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="252" y="424" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>)</text>
<text x="252" y="450" class="note" text-anchor="middle">частота слова</text>
<line x1="452" y1="366" x2="492" y2="400" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="412" y="424" class="formula">log</text>
<text x="510" y="410" class="formula" text-anchor="middle">|<tspan class="c">D</tspan>|</text>
<line x1="446" y1="424" x2="578" y2="424" class="fbar"></line>
<text x="512" y="443" class="formula" text-anchor="middle">|{ <tspan class="c">d</tspan> ∈ <tspan class="c">D</tspan> : <tspan class="w">w</tspan> ∈ <tspan class="c">d</tspan> }|</text>
<text x="512" y="470" class="note" text-anchor="middle">обратная документная частота</text><text x="60" y="512" class="note">tf-idf велик, когда <tspan class="w" font-weight="700">w</tspan> часто встречается в <tspan class="c" font-weight="700">d</tspan>, но редко во всей коллекции <tspan class="c" font-weight="700">D</tspan>.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><rect x="120" y="240" width="110" height="110" class="mat"></rect>
<rect x="170" y="240" width="13" height="110" class="band"></rect>
<rect x="120" y="284" width="110" height="13" class="band"></rect>
<rect x="170" y="284" width="13" height="13" class="cross"></rect>
<text x="175" y="370" class="lblk" font-size="14">матрица tf-idf</text>
<text x="252" y="302" class="approx">≈</text>
<rect x="278" y="240" width="30" height="110" class="vblock"></rect>
<line x1="280" y1="262" x2="306" y2="262" class="vstripe"></line>
<line x1="280" y1="288" x2="306" y2="288" class="vstripe"></line>
<line x1="280" y1="320" x2="306" y2="320" class="vstripe"></line>
<text x="293" y="212" class="lblg">векторы</text>
<text x="293" y="229" class="lblg">слов</text>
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
<text x="471" y="246" class="lblk">векторы документов</text>
<line x1="471" y1="252" x2="471" y2="278" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="471" y="334" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="120" y="430" class="note">Оставляем только <tspan font-weight="700">d</tspan> главных измерений. Эти <tspan class="grn" font-weight="700">скрытые</tspan> оси дают сжатое</text>
<text x="120" y="453" class="note">пространство смысла, отсюда и название Latent Semantic Analysis.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>LSA относится к count-based методам</h4>
      <p>Схема та же, но LSA по-своему определяет контекст</p><p class="stage-context">Таблица 11 × 12, веса idf и сингулярные числа посчитаны на двенадцати предложениях сквозного корпуса.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Контекст = целый документ</h4>
      <p>Контекст слова: документ из коллекции, в котором оно встречается</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Матрица «слово × документ»</h4>
      <p>Строки: слова, столбцы: документы; ячейка показывает их связь</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Значение ячейки = tf-idf</h4>
      <p>Оценка объединяет две идеи: насколько слово частое и насколько оно характерное</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>tf: частота слова в документе</h4>
      <p>Сколько раз слово встречается внутри конкретного документа</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>idf: редкость слова в коллекции</h4>
      <p>Слова, встречающиеся почти везде, получают меньший вес</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>Разложение: откуда в LSA берётся «latent»</h4>
      <p>Усечённый SVD превращает tf-idf матрицу в плотные векторы слов и документов</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Матрица термин × документ и матрица слово × контекст строятся одним приёмом, отличается только определение столбца.</p>

<div class="stage" id="stageC12" tabindex="0">
  <div class="stage-figure">
<svg id="tfidfViz" data-part="" viewBox="0 122 960 424" role="img" aria-label="Пошаговый числовой пример: tf-idf и матрица термин на документ"><style>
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
<text x="88" y="188" class="lbl-b">Документ 1: the cat ate the fish</text>
<text x="88" y="232" class="note">Пять токенов, четыре разных слова: the встречается дважды.</text>
<text x="60" y="330" class="note">В части 4 столбцом матрицы было соседнее слово, и похожими получались слова</text>
<text x="60" y="362" class="note">с одинаковыми соседями. Теперь столбец отвечает документу, и похожими будут слова,</text>
<text x="60" y="394" class="note">которые встречаются в одних и тех же предложениях.</text>
<text x="60" y="446" class="note-em">Приём тот же самый, меняется только определение столбца.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СЛОВО</text><text x="330" y="150" class="hdr">tf В ДОК. 1</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><text x="110" y="410" class="note">Остальные семь слов словаря в этом документе не встретились, у них tf = 0.</text>
<text x="110" y="442" class="note">Столбец документа: вектор длины 11, больше половины чисел в нём нули.</text>
<text x="110" y="490" class="caption-red">Проблема та же, что в части 3: по tf слово the кажется самым важным.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СЛОВО</text><text x="330" y="150" class="hdr">tf В ДОК. 1</text><text x="470" y="150" class="hdr">df</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><text x="110" y="410" class="note">the встречается в 6 документах из 12, fish только в 3.</text>
<text x="110" y="442" class="note">Чем в большем числе документов есть слово, тем меньше оно говорит о конкретном.</text>
<text x="110" y="490" class="note-em">Слово, попавшее во все 12 документов, не различает их вообще.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СЛОВО</text><text x="330" y="150" class="hdr">tf В ДОК. 1</text><text x="470" y="150" class="hdr">df</text><text x="610" y="150" class="hdr">idf</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><text x="610" y="202" class="val" text-anchor="start">0,6931</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><text x="610" y="250" class="val" text-anchor="start">0,6931</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><text x="610" y="298" class="val" text-anchor="start">0,6931</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><text x="610" y="346" class="val" text-anchor="start">1,3863</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><rect x="110" y="400" width="380" height="130" rx="12" class="box"></rect>
<text x="136" y="442" class="mono">ln(12 / 6) = 0,6931</text>
<text x="136" y="478" class="mono">ln(12 / 3) = 1,3863</text>
<text x="136" y="514" class="mono">ln(12 / 12) = 0</text>
<rect x="520" y="400" width="380" height="130" rx="12" class="box-yel"></rect>
<text x="546" y="442" class="lbl-b">Смысл множителя</text>
<text x="546" y="480" class="note">Слово, которое есть везде,</text>
<text x="546" y="512" class="note">получает нулевой вес автоматически.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">СЛОВО</text><text x="330" y="150" class="hdr">tf В ДОК. 1</text><text x="470" y="150" class="hdr">df</text><text x="610" y="150" class="hdr">idf</text><text x="780" y="150" class="hdr">tf · idf</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><text x="610" y="202" class="val" text-anchor="start">0,6931</text><text x="780" y="202" class="val" text-anchor="start" fill="#4d7a14">1,3863</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><text x="610" y="250" class="val" text-anchor="start">0,6931</text><text x="780" y="250" class="val" text-anchor="start" fill="#111">0,6931</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><text x="610" y="298" class="val" text-anchor="start">0,6931</text><text x="780" y="298" class="val" text-anchor="start" fill="#111">0,6931</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><text x="610" y="346" class="val" text-anchor="start">1,3863</text><text x="780" y="346" class="val" text-anchor="start" fill="#4d7a14">1,3863</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><rect x="110" y="400" width="380" height="130" rx="12" class="box"></rect>
<text x="136" y="442" class="lbl-b">the: 2 · 0,6931</text>
<text x="136" y="480" class="note">вес набран повтором</text>
<text x="136" y="512" class="note">внутри документа</text>
<rect x="520" y="400" width="380" height="130" rx="12" class="box-grn"></rect>
<text x="546" y="442" class="lbl-b">fish: 1 · 1,3863</text>
<text x="546" y="480" class="note">вес набран редкостью</text>
<text x="546" y="512" class="note">по всей коллекции</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">ПАРА</text><text x="380" y="160" class="hdr">ОКНО ±2, PPMI</text><text x="650" y="160" class="hdr">ДОКУМЕНТ, LSA-2</text>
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
<line x1="90" y1="412" x2="900" y2="412" class="rowline"></line><text x="90" y="448" class="note">ate и sat стоят в одинаковых по строению фразах, документный контекст их склеил,</text>
<text x="90" y="480" class="note">а оконный развёл: справа от sat стоит on, а от ate артикль.</text>
<text x="90" y="516" class="caption-red">На предложениях из пяти слов документная статистика слабее оконной: LSA нужна длина.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · числовой пример</div>
      <h4>Документ вместо окна</h4>
      <p>Контекстом становится целое предложение корпуса</p><p class="stage-context">Числа посчитаны на двенадцати предложениях сквозного корпуса; idf берётся с натуральным логарифмом.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · числовой пример</div>
      <h4>tf: частота слова внутри документа</h4>
      <p>Простой счётчик: сколько раз слово встретилось именно здесь</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · числовой пример</div>
      <h4>df: в скольких документах слово вообще встречается</h4>
      <p>Это уже свойство всей коллекции, а не одного документа</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · числовой пример</div>
      <h4>idf: вес редкости</h4>
      <p>idf = ln(12 / df): у редкого слова вес вдвое больше</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · числовой пример</div>
      <h4>Перемножаем и получаем столбец документа</h4>
      <p>the и fish получили одинаковые 1,3863, но по разным причинам</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · числовой пример</div>
      <h4>Что даёт документный контекст</h4>
      <p>Матрица 11 × 12, разложение и другое понимание похожести</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Матрица термин × документ и матрица слово × контекст строятся одним приёмом, отличается только определение столбца.</p>

<p>Дальше то же усечённое разложение, что и в части 5, только раскладывается матрица <code>11 × 12</code>. Сингулярные числа: 4,9645, 3,5511, 3,1539, 2,5110, 2,1648, 1,5307, дальше нули, то есть ранг матрицы равен 6. Оставив два направления, сохраняем 61,54 % дисперсии и получаем таблицу <code>11 × 2</code>.</p>

<div class="callout-red"><strong>Где метод буксует на нашем корпусе:</strong> документы длиной в пять слов слишком короткие. У <code>the</code> и <code>a</code> косинус упал до 0,0236, потому что в каждом предложении встречается либо один артикль, либо другой. LSA рассчитана на длинные тексты, где в одном документе успевают встретиться сотни слов одной темы; на коротких предложениях оконная статистика из части 5 работает заметно лучше.</div>

---

## Часть 7. Геометрия смысла: king − man + woman ≈ queen

<p>Когда векторы посчитаны, важны уже не отдельные координаты, а <strong>направления между словами</strong>. Если отношение «мужчина → женщина» проявляется похожим сдвигом для разных пар, это отношение можно переносить арифметикой.</p>

<div class="notation-ledger"><div class="notation-card"><strong>Метод сдвига</strong><div class="eq">y = x<sub>b</sub> − x<sub>a</sub> + x<sub>c</sub><br/>ответ = argmax<sub>w</sub> cos(x<sub>w</sub>, y)</div><p>Формы: все векторы <code>1 × D</code>, перебор по таблице <code>|V| × D</code>, то есть <code>|V|</code> косинусов.</p></div><div class="notation-card"><strong>Что это значит</strong><div class="eq">king − man + woman ≈ queen</div><p>Берём направление от <code>man</code> к <code>woman</code>, переносим его к <code>king</code> и ищем ближайший вектор. Модель ничего не знает о монархии, она хранит регулярность корпуса.</p></div></div>

<p>Проверяют это не на отдельных примерах, а на наборах аналогий вида «a относится к b, как c относится к ?». В 2013 году такую проверку впервые провели на большом наборе из 8000 синтаксических вопросов, сравнив векторы разложения матрицы и векторы нейронной языковой модели.</p>

<div class="callout-yellow"><strong>Оговорка:</strong> цветные «оси смысла» в интерактиве ниже служат учебной иллюстрацией, числа в ней подобраны так, чтобы совпадение было точным. В настоящем представлении отдельная координата обычно не имеет понятного имени, смысл распределён по многим измерениям, а ответ лишь оказывается ближайшим по косинусу.</div>

<div class="stage" id="stageC13" tabindex="0">
  <div class="stage-figure">
<svg id="w2vKMWQ" data-part="" viewBox="0 101 960 499" role="img" aria-label="king минус man плюс woman примерно queen на понятных осях"><style>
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
<g id="scene"><text x="60" y="165" class="dimlab" fill="#7E57C2">Знатность</text><text x="60" y="211" class="dimlab" fill="#3576C0">Мужественность</text><text x="60" y="257" class="dimlab" fill="#D81B7A">Женственность</text><text x="60" y="303" class="dimlab" fill="#8a857d">Возраст</text><text x="400" y="134" class="wtitle" fill="#4C8316">king</text><rect x="360" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="447" y="165" class="cellnum">0.99</text><rect x="360" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="191" width="79.2" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="447" y="211" class="cellnum">0.99</text><rect x="360" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="237" width="4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="447" y="257" class="cellnum">0.05</text><rect x="360" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="283" width="56" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="447" y="303" class="cellnum">0.7</text><text x="660" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="620" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="707" y="165" class="cellnum">0.99</text><rect x="620" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="707" y="211" class="cellnum">0.05</text><rect x="620" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="707" y="257" class="cellnum">0.93</text><rect x="620" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="707" y="303" class="cellnum">0.6</text><text x="60" y="380" class="body">У «king» высокие знатность и мужественность, у «queen» знатность и женственность.</text>
<text x="60" y="408" class="note">На самом деле измерения не подписаны, но так удобнее понять, что внутри.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="50" y="165" class="dimlab" fill="#7E57C2">Знатность</text><text x="50" y="211" class="dimlab" fill="#3576C0">Мужественность</text><text x="50" y="257" class="dimlab" fill="#D81B7A">Женственность</text><text x="50" y="303" class="dimlab" fill="#8a857d">Возраст</text><text x="260" y="134" class="wtitle" fill="#111">man</text><rect x="220" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="145" width="1.6" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="307" y="165" class="cellnum">0.02</text><rect x="220" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="191" width="76" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="307" y="211" class="cellnum">0.95</text><rect x="220" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="237" width="8.8" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="307" y="257" class="cellnum">0.11</text><rect x="220" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="307" y="303" class="cellnum">0.6</text><text x="440" y="134" class="wtitle" fill="#111">woman</text><rect x="400" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="145" width="1.6" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="487" y="165" class="cellnum">0.02</text><rect x="400" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="191" width="0.8" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="487" y="211" class="cellnum">0.01</text><rect x="400" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="237" width="79.2" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="487" y="257" class="cellnum">0.99</text><rect x="400" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="283" width="40" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="487" y="303" class="cellnum">0.5</text><text x="620" y="134" class="wtitle" fill="#4C8316">king</text><rect x="580" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="667" y="165" class="cellnum">0.99</text><rect x="580" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="191" width="79.2" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="667" y="211" class="cellnum">0.99</text><rect x="580" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="237" width="4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="667" y="257" class="cellnum">0.05</text><rect x="580" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="283" width="56" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="667" y="303" class="cellnum">0.7</text><text x="800" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="760" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="847" y="165" class="cellnum">0.99</text><rect x="760" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="847" y="211" class="cellnum">0.05</text><rect x="760" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="847" y="257" class="cellnum">0.93</text><rect x="760" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="847" y="303" class="cellnum">0.6</text><text x="50" y="380" class="note">king и man мужественные; queen и woman женственные; king и queen знатные.</text>
<text x="50" y="406" class="body">Значит, «знатность» и «пол» лежат на разных осях, и их можно менять по отдельности.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="60" y="170" class="body">Возьмём вектор <tspan font-weight="800" fill="#4C8316">king</tspan> и применим к нему сдвиг:</text>
<rect x="60" y="200" width="6" height="120" class="hl-bar"></rect><rect x="66" y="200" width="800" height="120" class="hl-bg"></rect>
<text x="86" y="234" class="body">− <tspan font-weight="800">man</tspan> &nbsp;→&nbsp; убираем «мужское» (знатность короля при этом остаётся);</text>
<text x="86" y="268" class="body">+ <tspan font-weight="800">woman</tspan> &nbsp;→&nbsp; добавляем «женское».</text>
<text x="86" y="302" class="note">Ожидание: знатность сохранится, пол сменится → должно получиться что-то вроде «королевы».</text>
<text x="60" y="372" class="body" font-weight="800">Проверим это по каждой оси числами →</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="60" y="170" class="eqdim" fill="#7E57C2">Знатность</text><text x="320" y="170" class="eqnum">0.99 − 0.02 + 0.02 =</text><text x="560" y="170" class="eqres" fill="#7E57C2">0.99</text><text x="630" y="170" class="gloss">знатность сохраняется</text><text x="60" y="228" class="eqdim" fill="#3576C0">Мужественность</text><text x="320" y="228" class="eqnum">0.99 − 0.95 + 0.01 =</text><text x="560" y="228" class="eqres" fill="#3576C0">0.05</text><text x="630" y="228" class="gloss">мужское убрали</text><text x="60" y="286" class="eqdim" fill="#D81B7A">Женственность</text><text x="320" y="286" class="eqnum">0.05 − 0.11 + 0.99 =</text><text x="560" y="286" class="eqres" fill="#D81B7A">0.93</text><text x="630" y="286" class="gloss">женское добавили</text><text x="60" y="344" class="eqdim" fill="#8a857d">Возраст</text><text x="320" y="344" class="eqnum">0.7 − 0.6 + 0.5 =</text><text x="560" y="344" class="eqres" fill="#8a857d">0.6</text><text x="630" y="344" class="gloss">возраст почти тот же</text><text x="60" y="408" class="note">Знатность короля и королевы одинакова: вычитание и сложение её не меняют.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="70" y="165" class="dimlab" fill="#7E57C2">Знатность</text><text x="70" y="211" class="dimlab" fill="#3576C0">Мужественность</text><text x="70" y="257" class="dimlab" fill="#D81B7A">Женственность</text><text x="70" y="303" class="dimlab" fill="#8a857d">Возраст</text><text x="420" y="134" class="wtitle" fill="#B07A0B">king − man + woman</text><rect x="380" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="467" y="165" class="cellnum">0.99</text><rect x="380" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="467" y="211" class="cellnum">0.05</text><rect x="380" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="467" y="257" class="cellnum">0.93</text><rect x="380" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="467" y="303" class="cellnum">0.6</text><text x="680" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="640" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="727" y="165" class="cellnum">0.99</text><rect x="640" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="727" y="211" class="cellnum">0.05</text><rect x="640" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="727" y="257" class="cellnum">0.93</text><rect x="640" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="727" y="303" class="cellnum">0.6</text><text x="510" y="134" class="op">≈</text>
<text x="70" y="378" class="body">Каждая клетка совпала: 0.99 / 0.05 / 0.93 / 0.6.
<tspan class="good">✓</tspan></text>
<text x="70" y="406" class="note">Поэтому ближайшее по смыслу слово к «king − man + woman»: «queen».</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Представим, что у осей есть смысл</h4>
      <p>Будто каждое число вектора отвечает понятной черте: знатность, пол, возраст</p><p class="stage-context">Финальный интерактив показывает, почему линейные операции над эмбеддингами могут выражать отношения между словами.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Четыре слова по одним и тем же осям</h4>
      <p>Сравните строки: видно, чем слова похожи и чем отличаются</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Идея: убрать «мужчину», добавить «женщину»</h4>
      <p>king − man + woman: что должно получиться?</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Считаем по каждой оси</h4>
      <p>Одна и та же операция отдельно для знатности, пола и возраста</p><div class="worked-example"><div class="worked-label">Числовой пример · арифметика в учебных координатах интерактива</div><div class="worked-grid"><div class="worked-cell"><span>Векторы</span><div class="eq">king = [0.99, 0.99, 0.05, 0.70]<br>man = [0.02, 0.95, 0.11, 0.60]<br>woman = [0.02, 0.01, 0.99, 0.50]</div></div><div class="worked-cell worked-result"><span>Операция</span><div class="eq">king − man + woman<br>= [0.99, 0.05, 0.93, 0.60]<br>= queen</div></div></div><p class="worked-reading">Здесь совпадение сделано точным специально для объяснения. В реальных моделях результат обычно лишь оказывается близко к нужному слову по cosine similarity.</p></div>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Результат ≈ queen</h4>
      <p>Полученный вектор совпал с настоящим «queen» по всем осям (косинус ≈ 1.00)</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Теперь те же четыре слова как стрелки из начала координат. Арифметика по осям превращается в сложение стрелок «хвост к голове».
</p>

<div class="stage" id="stageC13b" tabindex="0">
  <div class="stage-figure">
<svg id="w2vKMWQ" data-part="b" viewBox="0 96 960 504" role="img" aria-label="king минус man плюс woman примерно queen на понятных осях"><style>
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
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vop" marker-end="url(#kmOp)"></line><text x="452" y="296" class="veclab" fill="#6C3FC5">king − man</text><line x1="227.5" y1="390" x2="287.5" y2="240" class="vop" marker-end="url(#kmOp)"></line><text x="118" y="250" class="veclab" fill="#6C3FC5">queen − woman</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="287.5" cy="240" r="3.2" fill="#111"></circle><text x="279.5" y="236" class="wdotlab" text-anchor="end">queen</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Обе разности равны и параллельны → одно «направление знатности».</text><text x="60" y="538" class="body">king относится к man так же, как queen к woman.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="3.2" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="3.2" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="3.2" marker-end="url(#kmAdd)"></line><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Три слова как векторы: king (синий), man (оранжевый), woman (зелёный).</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vop" marker-end="url(#kmOp)"></line><text x="452" y="300" class="veclab" fill="#6C3FC5">king − man</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Разность king − man: стрелка от man к king.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vghost" marker-end="url(#kmOp)"></line><line x1="362.5" y1="397.5" x2="340" y2="330" class="vmove"></line><line x1="422.5" y1="247.5" x2="400" y2="180" class="vmove"></line><text x="452" y="300" class="veclab" fill="#6C3FC5" opacity="0.45">king − man</text><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Переносим тот же вектор в начало координат (длина и направление не меняются).</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><line x1="400" y1="180" x2="287.5" y2="240" class="vadd" marker-end="url(#kmAdd)"></line><text x="313.75" y="200" class="veclab" fill="#4C8316">+ woman</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">От его конца добавляем woman (зелёная стрелка).</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><line x1="400" y1="180" x2="287.5" y2="240" class="vadd" marker-end="url(#kmAdd)"></line><text x="313.75" y="200" class="veclab" fill="#4C8316">+ woman</text><circle cx="287.5" cy="240" r="9" fill="none" stroke="#6C3FC5" stroke-width="2.4"></circle><circle cx="287.5" cy="240" r="3.2" fill="#111"></circle><text x="275.5" y="234" class="veclab" fill="#5E8F1A">queen ✓</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Конец цепочки попадает точно в queen → king − man + woman ≈ queen.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><line x1="344" y1="430" x2="616" y2="430" stroke="#3576C0" stroke-width="3" marker-end="url(#kmGender)"></line><line x1="384" y1="200" x2="656" y2="200" stroke="#3576C0" stroke-width="3" marker-end="url(#kmGender)"></line><line x1="306" y1="408" x2="362" y2="222" stroke="#C0504D" stroke-width="3" marker-end="url(#kmRoyal)"></line><line x1="654" y1="408" x2="678" y2="222" stroke="#C0504D" stroke-width="3" marker-end="url(#kmRoyal)"></line><text x="300" y="436" class="pword" fill="#111">man</text><text x="660" y="436" class="pword" fill="#111">woman</text><text x="340" y="206" class="pword" fill="#4C8316">king</text><text x="700" y="206" class="pword" fill="#4C8316">queen</text><text x="480" y="455" class="glabel" fill="#3576C0" text-anchor="middle">− мужчина + женщина (смена пола)</text><text x="230" y="315" class="glabel" fill="#C0504D" text-anchor="middle">знатность</text><text x="60" y="510" class="body">king + (woman − man) = queen: тот же сдвиг «пола» ведёт от king к queen.</text><text x="60" y="538" class="note">Так же устроены и другие аналогии: мн. число (king→kings ∥ queen→queens), столицы, времена глаголов.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><line x1="190" y1="118" x2="190" y2="440" class="axisln"></line><line x1="190" y1="440" x2="790" y2="440" class="axisln"></line><line x1="190" y1="440" x2="190" y2="445" class="axisln"></line><text x="190" y="458" class="tick" text-anchor="middle">-2</text><line x1="185" y1="440" x2="190" y2="440" class="axisln"></line><text x="181" y="444" class="tick" text-anchor="end">-2</text><line x1="340" y1="440" x2="340" y2="445" class="axisln"></line><text x="340" y="458" class="tick" text-anchor="middle">-1</text><line x1="185" y1="359.5" x2="190" y2="359.5" class="axisln"></line><text x="181" y="363.5" class="tick" text-anchor="end">-1</text><line x1="490" y1="440" x2="490" y2="445" class="axisln"></line><text x="490" y="458" class="tick" text-anchor="middle">0</text><line x1="185" y1="279" x2="190" y2="279" class="axisln"></line><text x="181" y="283" class="tick" text-anchor="end">0</text><line x1="640" y1="440" x2="640" y2="445" class="axisln"></line><text x="640" y="458" class="tick" text-anchor="middle">1</text><line x1="185" y1="198.5" x2="190" y2="198.5" class="axisln"></line><text x="181" y="202.5" class="tick" text-anchor="end">1</text><line x1="790" y1="440" x2="790" y2="445" class="axisln"></line><text x="790" y="458" class="tick" text-anchor="middle">2</text><line x1="185" y1="118" x2="190" y2="118" class="axisln"></line><text x="181" y="122" class="tick" text-anchor="end">2</text><path d="M374,134.1 L649,142.15" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="370" cy="134.1" r="2.6" class="pcaPt"></circle><circle cx="655" cy="142.15" r="2.6" class="pcaPt"></circle><text x="364" y="138.1" class="pcaCountry" text-anchor="end">Китай</text><text x="661" y="146.15" class="pcaCapital" text-anchor="start">Пекин</text><path d="M359,158.25 L664,190.45" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="355" cy="158.25" r="2.6" class="pcaPt"></circle><circle cx="670" cy="190.45" r="2.6" class="pcaPt"></circle><text x="349" y="162.25" class="pcaCountry" text-anchor="end">Россия</text><text x="676" y="194.45" class="pcaCapital" text-anchor="start">Москва</text><path d="M299,279 L649,311.2" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="295" cy="279" r="2.6" class="pcaPt"></circle><circle cx="655" cy="311.2" r="2.6" class="pcaPt"></circle><text x="289" y="283" class="pcaCountry" text-anchor="end">Германия</text><text x="661" y="315.2" class="pcaCapital" text-anchor="start">Берлин</text><path d="M284,287.05 L649,319.25" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="280" cy="287.05" r="2.6" class="pcaPt"></circle><circle cx="655" cy="319.25" r="2.6" class="pcaPt"></circle><text x="274" y="291.05" class="pcaCountry" text-anchor="end">Франция</text><text x="661" y="323.25" class="pcaCapital" text-anchor="start">Париж</text><path d="M254,355.475 L634,391.7" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="250" cy="355.475" r="2.6" class="pcaPt"></circle><circle cx="640" cy="391.7" r="2.6" class="pcaPt"></circle><text x="244" y="359.475" class="pcaCountry" text-anchor="end">Испания</text><text x="646" y="395.7" class="pcaCapital" text-anchor="start">Мадрид</text><path d="M239,391.7 L626.5,399.75" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="235" cy="391.7" r="2.6" class="pcaPt"></circle><circle cx="632.5" cy="399.75" r="2.6" class="pcaPt"></circle><text x="229" y="395.7" class="pcaCountry" text-anchor="end">Португалия</text><text x="638.5" y="403.75" class="pcaCapital" text-anchor="start">Лиссабон</text><text x="60" y="498" class="note">Стрелки страна → столица почти параллельны: сдвиг «столица чего-то» один и тот же для всех.</text><text x="60" y="526" class="body">Итог: смысл слов записан геометрией, близость и аналогии видны по векторам.</text><text x="120" y="582" class="foot">оси-черты: иллюстрация (по «The Illustrated Word2Vec»); настоящие измерения не именованы</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · схема</div>
      <h4>Те же слова как стрелки из начала координат</h4>
      <p>Разность king − man совпадает с queen − woman</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · схема</div>
      <h4>Складываем стрелки: king − man + woman → queen (кадр 1 из 5)</h4>
      <p>«Хвост к голове»</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Складываем стрелки: king − man + woman → queen (кадр 2 из 5)</h4>
      <p>«Хвост к голове»</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · схема</div>
      <h4>Складываем стрелки: king − man + woman → queen (кадр 3 из 5)</h4>
      <p>«Хвост к голове»</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · схема</div>
      <h4>Складываем стрелки: king − man + woman → queen (кадр 4 из 5)</h4>
      <p>«Хвост к голове»</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Шаг 6 · схема</div>
      <h4>Складываем стрелки: king − man + woman → queen (кадр 5 из 5)</h4>
      <p>«Хвост к голове»</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Шаг 7 · схема</div>
      <h4>Почему это работает: параллельные стрелки</h4>
      <p>«− мужчина + женщина»: один и тот же сдвиг для любой пары; аналогия = параллелограмм</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Шаг 8 · схема</div>
      <h4>Тот же сдвиг для целого класса слов</h4>
      <p>Страна → столица: одинаковое направление у всех пар (проекция PCA)</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Схема объясняет саму идею сдвига на условных осях; настоящие измерения векторов не именованы.</p>

<div class="stage" id="stageC14" tabindex="0">
  <div class="stage-figure">
<svg id="analogyNumViz" data-part="" viewBox="0 121 960 428" role="img" aria-label="Пошаговый числовой пример: как проверяют аналогии"><style>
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
<text x="88" y="186" class="lbl-b">Примеры вопросов набора</text>
<text x="88" y="228" class="mono">good : better = rough : ?</text>
<text x="88" y="264" class="mono">see : saw = return : ?</text>
<text x="88" y="300" class="mono">Switzerland : Swiss = Cambodia : ?</text>
<text x="60" y="376" class="note">Правильный ответ известен заранее, поэтому метрика простая: доля вопросов,</text>
<text x="60" y="408" class="note">в которых ближайшим по косинусу оказалось именно нужное слово.</text>
<text x="60" y="456" class="note-em">Никаких правил грамматики модели не давали, только векторы из корпуса.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="200" rx="12" class="box-grn"></rect>
<text x="88" y="186" class="lbl-b">y = x(b) − x(a) + x(c)</text>
<text x="88" y="230" class="note">формы: все векторы 1 × D</text>
<text x="88" y="266" class="note">вычитание задаёт направление,</text>
<text x="88" y="302" class="note">сложение переносит его к c</text>
<rect x="500" y="140" width="400" height="200" rx="12" class="box"></rect>
<text x="528" y="186" class="lbl-b">ответ = argmax cos(x(w), y)</text>
<text x="528" y="230" class="note">перебираем всю таблицу |V| × D</text>
<text x="528" y="266" class="note">и берём ближайшее слово,</text>
<text x="528" y="302" class="note">исключая a, b и c</text>
<text x="60" y="400" class="note">При словаре 82 000 слов это 82 000 косинусов на один вопрос, но считается это мгновенно:</text>
<text x="60" y="432" class="note">одно умножение матрицы на вектор.</text>
<text x="60" y="480" class="note-em">Никакой обучаемой части здесь нет: проверяется геометрия уже готовых векторов.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="90" y1="460" x2="900" y2="460" style="stroke:#5E5850;stroke-width:1.6"></line><rect x="110" y="370.4" width="80" height="89.60000000000001" rx="4" class="bar"></rect><text x="150" y="360.4" class="tick">12,8 %</text><text x="150" y="482" class="tick">LSA-80</text><rect x="220" y="344.5" width="80" height="115.5" rx="4" class="bar"></rect><text x="260" y="334.5" class="tick">16,5 %</text><text x="260" y="482" class="tick">LSA-320</text><rect x="330" y="380.9" width="80" height="79.10000000000001" rx="4" class="bar"></rect><text x="370" y="370.9" class="tick">11,3 %</text><text x="370" y="482" class="tick">LSA-640</text><text x="90" y="150" class="note">Три модели обучены на одном и том же корпусе, различается только число направлений.</text>
<text x="90" y="182" class="caption-red">Рост с 80 до 640 не помогает: на 640 результат даже хуже, чем на 80.</text>
<text x="90" y="530" class="note">Доля верных ответов на синтаксической части набора, 8000 вопросов.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="90" y1="460" x2="900" y2="460" style="stroke:#5E5850;stroke-width:1.6"></line><rect x="110" y="370.4" width="80" height="89.60000000000001" rx="4" class="bar"></rect><text x="150" y="360.4" class="tick">12,8 %</text><text x="150" y="482" class="tick">LSA-80</text><rect x="220" y="344.5" width="80" height="115.5" rx="4" class="bar"></rect><text x="260" y="334.5" class="tick">16,5 %</text><text x="260" y="482" class="tick">LSA-320</text><rect x="330" y="380.9" width="80" height="79.10000000000001" rx="4" class="bar"></rect><text x="370" y="370.9" class="tick">11,3 %</text><text x="370" y="482" class="tick">LSA-640</text><rect x="440" y="346.6" width="80" height="113.39999999999999" rx="4" class="bar-keep"></rect><text x="480" y="336.6" class="tick">16,2 %</text><text x="480" y="482" class="tick">RNN-80</text><rect x="550" y="260.5" width="80" height="199.5" rx="4" class="bar-keep"></rect><text x="590" y="250.5" class="tick">28,5 %</text><text x="590" y="482" class="tick">RNN-320</text><rect x="660" y="217.1" width="80" height="242.9" rx="4" class="bar-keep"></rect><text x="700" y="207.1" class="tick">34,7 %</text><text x="700" y="482" class="tick">RNN-640</text><rect x="770" y="182.8" width="80" height="277.2" rx="4" class="bar-keep"></rect><text x="810" y="172.8" class="tick">39,6 %</text><text x="810" y="482" class="tick">RNN-1600</text><text x="90" y="150" class="note">Тот же корпус, тот же набор вопросов, та же проверка косинусом.</text>
<text x="90" y="182" class="note-em">Разница только в способе: подсчёт статистики против обучения предсказанием.</text>
<text x="90" y="530" class="note">Значения приведены по работе Миколова, Йиха и Цвейга (2013).</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="200" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">Что работает</text>
<text x="88" y="228" class="note">Отношения, выраженные</text>
<text x="88" y="264" class="note">одинаковым сдвигом:</text>
<text x="88" y="300" class="note">формы слова, страна и язык.</text>
<rect x="500" y="140" width="400" height="200" rx="12" class="box-red"></rect>
<text x="528" y="186" class="lbl-b">Что не работает</text>
<text x="528" y="228" class="note">Редкие слова, многозначность,</text>
<text x="528" y="264" class="note">отношения, которые в корпусе</text>
<text x="528" y="300" class="note">выражены по-разному.</text>
<rect x="60" y="380" width="840" height="140" rx="12" class="box-grn"></rect>
<text x="88" y="424" class="lbl-b">Граница этой статьи</text>
<text x="88" y="464" class="note">Всё, что мы считали, получалось из матрицы совстречаемости без единого шага обучения.</text>
<text x="88" y="496" class="note">Правая половина графика уже другая линия: числа там не вычисляют, а обучают градиентом.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Шаг 1 · числовой пример</div>
      <h4>Как вообще проверяют аналогии</h4>
      <p>Набор из 8000 вопросов вида «a относится к b, как c относится к ?»</p><p class="stage-context">Доли верных ответов приведены по работе 2013 года; корпус обучения 320 млн слов, словарь 82 тысячи.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Шаг 2 · числовой пример</div>
      <h4>Сам расчёт</h4>
      <p>Три вектора складываются, дальше перебор всего словаря</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Шаг 3 · числовой пример</div>
      <h4>Результат разложения матрицы</h4>
      <p>LSA на 320 млн слов: 12,8 %, 16,5 %, 11,3 % при разной размерности</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Шаг 4 · числовой пример</div>
      <h4>Для сравнения: обучаемые векторы</h4>
      <p>У векторов языковой модели рост размерности помогает: 16,2 → 39,6 %</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Шаг 5 · числовой пример</div>
      <h4>Что из этого следует</h4>
      <p>Аналогии получаются из регулярностей корпуса</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p class="stage-hint">Проверка косинусом ничего не обучает: она измеряет геометрию уже готовых векторов.</p>

<p>Обе группы столбцов показывают векторы, полученные из одного и того же текста; различается способ. На этом граница нашей статьи: дальше начинается линия, где векторы не вычисляют из статистики, а обучают градиентом.</p>

<div class="callout"><strong>Вывод части:</strong> аналогия соответствует параллелограмму в пространстве векторов. Работает она ровно настолько, насколько отношение выражено в корпусе одинаковым сдвигом; мы нигде не задавали правило «king относится к man как queen к woman».</div>

---

## Часть 8. От схем к коду

<p>
  Весь путь статьи укладывается в несколько строк NumPy. Полная версия в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">ноутбуке для Colab</a>; вывод ниже настоящий и совпадает с таблицами частей 3–6. Первый кусок строит матрицу «слово × контекст» с окном ±2.
</p>

```python
X = np.zeros((len(V), len(V)), int)
for s in CORPUS:
    t = s.split()
    for i, w in enumerate(t):
        for j in range(max(0, i - 2), min(len(t), i + 3)):
            if j != i:
                X[ix[w], ix[t[j]]] += 1
print("сумма", X.sum(), " нулей", (X == 0).sum(), "из", X.size)
print("cat:", X[ix["cat"]])

def cos(a, b):
    return a @ b / np.linalg.norm(a) / np.linalg.norm(b)
print("cos(cat, dog) =", round(cos(X[ix["cat"]], X[ix["dog"]]), 4), " cos(cat, mat) =", round(cos(X[ix["cat"]], X[ix["mat"]]), 4))

# вывод:
# сумма 192  нулей 63 из 121
# cat: [4 3 0 0 0 0 0 3 3 0 5]
# cos(cat, dog) = 0.9853  cos(cat, mat) = 0.7454
```

<p>
  Второй превращает счётчики в PPMI (часть 5).
</p>

```python
N = X.sum()
Nw = X.sum(axis=1)                                          # N(w) = N(c): матрица симметрична
with np.errstate(divide="ignore"):
    PMI = np.log2(X * N / np.outer(Nw, Nw))                 # log2(факт / ожидание)
PPMI = np.where(X > 0, np.maximum(PMI, 0), 0)
print("PPMI(mat, on) =", PPMI[ix["mat"], ix["on"]].round(4), " PPMI(cat, the) =", PPMI[ix["cat"], ix["the"]].round(4))
print("нулей после обрезки:", (PPMI == 0).sum())

# вывод:
# PPMI(mat, on) = 2.0  PPMI(cat, the) = 0.8301
# нулей после обрезки: 67
```

<p>
  Третий раскладывает PPMI и оставляет три направления. Косинус fish и bone растёт с 0,8078 до 1,0000, как в таблице части 5.
</p>

```python
U, S, Vt = np.linalg.svd(PPMI)
print("сингулярные числа:", S.round(4))
d = 3
W = U[:, :d] * S[:d]                                        # вектор слова = строка U_d · Σ_d
print("доля (сумма квадратов) первых трёх:", (S[:d] ** 2).sum() / (S ** 2).sum())
for a, b in [("cat", "dog"), ("fish", "bone"), ("ate", "sat")]:
    print(f"cos({a}, {b}): PPMI {cos(PPMI[ix[a]], PPMI[ix[b]]):.4f} -> d = 3: {cos(W[ix[a]], W[ix[b]]):.4f}")

# вывод:
# сингулярные числа: [4.1897 3.5331 2.945  2.8802 1.4504 1.4504 1.0249 0.8054 0.5019 0.     0.    ]
# доля (сумма квадратов) первых трёх: 0.7281231889295613
# cos(cat, dog): PPMI 0.9292 -> d = 3: 1.0000
# cos(fish, bone): PPMI 0.8078 -> d = 3: 1.0000
# cos(ate, sat): PPMI 0.2760 -> d = 3: 0.2625
```

<p>
  Четвёртый меняет контекст на документ и взвешивает tf-idf: это LSA из части 6.
</p>

```python
T = np.array([[s.split().count(w) for s in CORPUS] for w in V])   # 11 слов × 12 документов
df = (T > 0).sum(axis=1)
idf = np.log(len(CORPUS) / df)
A = T * idf[:, None]
print("idf:", {w: round(float(x), 4) for w, x in zip(V, idf)})
Ua, Sa, _ = np.linalg.svd(A)
Wl = Ua[:, :3] * Sa[:3]
print("сингулярные числа LSA:", Sa.round(4))
print("cos(cat, dog) в LSA:", round(cos(Wl[ix["cat"]], Wl[ix["dog"]]), 4))

# вывод:
# idf: {'a': 0.6931, 'ate': 0.6931, 'bone': 1.3863, 'cat': 0.6931, 'dog': 0.6931, 'fish': 1.3863, 'mat': 1.3863, 'on': 0.6931, 'sat': 0.6931, 'sofa': 1.3863, 'the': 0.6931}
# сингулярные числа LSA: [4.9645 3.5511 3.1539 2.511  2.1648 1.5307 0.     0.     0.     0.     0.    ]
# cos(cat, dog) в LSA: 1.0
```

<div class="callout">
  <strong>Главная мысль части:</strong> счётные векторы слов строятся без обучения: посчитать соседей в окне, взвесить клетки PPMI или tf-idf и сжать матрицу <code>np.linalg.svd</code>, оставив строки <span class="math-inline" data-tex="U_d\Sigma_d"></span>.
</div>

---

## Часть 9. Что важно уметь восстановить по памяти

<p>Вектор слова здесь получается из посчитанной статистики. Мы прошли весь путь на одном корпусе из двенадцати предложений: от таблицы <code>11 × 3</code> и разреженного one-hot до матрицы совстречаемости <code>11 × 11</code>, её взвешивания и сжатия обратно до <code>11 × 3</code>.</p>

<ul class="end-list">
<li><strong>Lookup</strong> выбирает строку из таблицы <code>V × D</code>; то же самое, что умножение one-hot <code>1 × V</code> на <code>V × D</code>, только без 30 умножений на ноль.</li>
<li><strong>One-hot</strong> хранит идентификатор: скалярное произведение любых двух разных слов равно 0, расстояние всегда √2 = 1,4142.</li>
<li><strong>Дистрибутивная гипотеза</strong> превращает соседей в числа: профиль <code>1 × 11</code> даёт cos(cat, dog) = 0,9853 против cos(cat, mat) = 0,7454.</li>
<li><strong>Матрица слово × контекст</strong> собирает все профили сразу: 121 ячейка, из них 63 нуля, 192 пары; при словаре 50 000 та же матрица имела бы 2,5 млрд ячеек.</li>
<li><strong>PMI и PPMI</strong> отделяют связь от частоты: PMI(mat, on) = 2,0000 при трёх встречах, а PMI(cat, the) = 0,8301 при пяти; ложное сходство cat–the падает с 0,4750 до 0,2250.</li>
<li><strong>Усечённое разложение</strong> сжимает <code>11 × 11</code> до <code>11 × 3</code>, сохраняя 72,81 % дисперсии, и усиливает сигнал: fish и bone ни разу не были соседями, но получают косинус 1,0000 через общих соседей.</li>
<li><strong>LSA и tf-idf</strong>: тот же приём с документом вместо окна, матрица <code>11 × 12</code>, idf = ln(12/df) и другое определение похожести на выходе.</li>
<li><strong>Аналогия</strong> соответствует параллелограмму в получившемся пространстве: она работает ровно настолько, насколько отношение выражено в корпусе одинаковым сдвигом.</li>
</ul>

<div class="callout">
  <strong>Следующий шаг:</strong> отказаться от подсчёта статистики и обучать те же самые числа градиентом, решая задачу предсказания контекста. word2vec, CBOW, skip-gram, negative sampling и GloVe разобраны в <a href="article.html?slug=word2vec-from-zero">статье про word2vec</a>; там же показано, что обучение приходит к той же матрице PMI.
</div>

<p class="tiny">
  Корпус из двенадцати предложений придуман для примера; все числа статьи посчитаны на нём и повторяются в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">ноутбуке</a>. Пример с цветами и заголовками технических отчётов условный. LSA: S. Deerwester и др., 1990; PPMI и SVD: J. Bullinaria, J. Levy, 2007.
</p>
