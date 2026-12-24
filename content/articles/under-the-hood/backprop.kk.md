<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .mg { font-family: Helvetica, Arial, sans-serif; }
  .mg .cap { font-size: 13px; fill: #5E5850; }
  .mg .mm { font-size: 12px; fill: #5E5850; }
  .mg .legend { font-size: 13px; fill: #5E5850; }
  .mx .mx-c { cursor: pointer; outline: none; }
  .mx .mx-c:hover rect { stroke-width: 2.2; }
  .mx .mx-c:focus-visible rect { stroke: #D83BB9; stroke-width: 2.6; }
  .mx .is-focus .mx-c rect { stroke-width: 2.2; }
  .mx .is-src rect { stroke: #D83BB9; stroke-width: 2.6; }
  .mx .is-pick rect { fill: #FBE6F7; stroke: #D83BB9; stroke-width: 3; }
  .mx .mx-a { animation: mxPop .35s ease-out both; animation-delay: var(--d, 0s); transform-box: fill-box; transform-origin: center; }
  .mx .mx-flash { animation: mxFlash var(--t, 1.8s) linear var(--d, 0s) both; pointer-events: none; }
  .mx .mx-fly { animation: mxFly var(--t, 1s) ease-in-out var(--d, 0s) both; }
  .mx .mx-merge { animation: mxMerge var(--t, .8s) ease-in var(--d, 0s) both; pointer-events: none; }
  @keyframes mxPop { from { opacity: 0; transform: scale(.7); } to { opacity: 1; transform: none; } }
  @keyframes mxFlash { 0% { opacity: 0; } 8%, 92% { opacity: 1; } 100% { opacity: 0; } }
  @keyframes mxFly { from { transform: translate(var(--dx), var(--dy)); } to { transform: none; } }
  @keyframes mxMerge { from { transform: none; opacity: 1; } to { transform: translate(var(--dx), var(--dy)); opacity: 0; } }
  @media (prefers-reduced-motion: reduce) {
    .mx .mx-a, .mx .mx-fly { animation: none; }
    .mx .mx-flash, .mx .mx-merge { display: none; }
  }
  .prose .mx-why { min-height: 76px; padding: 8px 14px; border-top: 1px solid #E5E1D8; color: #111111; background: #FFFFFF; display: flex; align-items: center; justify-content: center; text-align: center; font-size: 15px; overflow-x: auto; }
  .prose .mx-why-hint { font-size: 14px; color: #5E5850; }
  .prose .bp-live { border: 1px solid var(--border); border-radius: 16px; padding: 18px 20px; margin: 26px 0; background: var(--bg-elev); }
  .prose .bp-live-figure { margin-top: 14px; background: #FFFFFF; border: 1px solid #E0DDD3; border-radius: 10px; color: #111111; }
  .prose .bp-live-figure svg { display: block; width: 100%; height: auto; font-family: Helvetica, Arial, sans-serif; touch-action: pan-y; }
  .prose .bp-chips { display: flex; flex-wrap: wrap; gap: 6px; }
  .prose .bp-chip { font: inherit; font-size: 13px; color: var(--text); background: transparent; border: 1px solid var(--border); border-radius: 999px; padding: 3px 11px; cursor: pointer; }
  .prose .bp-chip:hover { border-color: #C29E08; }
  .prose .bp-chip.is-on { border-color: #C29E08; background: rgba(194, 158, 8, .16); font-weight: 700; }
  .prose .bp-controls { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 14px 22px; margin-top: 16px; }
  .prose .bp-control { flex: 1 1 240px; }
  .prose .bp-control label { display: flex; justify-content: space-between; gap: 10px; font-size: 14px; color: var(--text-muted); margin-bottom: 6px; }
  .prose .bp-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: var(--text); }
  .prose .bp-control input[type=range] { width: 100%; accent-color: #C29E08; }
  .prose .bp-buttons { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .prose .bp-btn { font: inherit; font-size: 14px; font-weight: 700; color: var(--text); background: var(--bg-elev); border: 1px solid var(--accent); border-radius: 9px; padding: 6px 14px; cursor: pointer; }
  .prose .bp-btn:hover { background: var(--accent); color: var(--bg-elev); }
  .prose .bp-routes { margin-top: 12px; border: 1px solid var(--border); border-radius: 10px; }
  .prose .bp-route { display: grid; grid-template-columns: 112px minmax(0, 1fr); align-items: center; gap: 8px; padding: 7px 10px; border-top: 1px solid var(--border-soft); font-size: 13.5px; }
  .prose .bp-route:first-child { border-top: none; }
  .prose .bp-route-name { font-size: 13px; color: var(--text-muted); }
  .prose .bp-route-math { overflow-x: auto; text-align: center; }
  .prose .bp-route.is-total { background: rgba(195, 11, 10, .06); }
  .prose .bp-route.is-total .bp-route-name { color: var(--text); font-weight: 700; }
  .prose .bp-two { display: grid; grid-template-columns: minmax(0, 3fr) minmax(0, 2fr); gap: 14px; align-items: stretch; }
  .prose .bp-two .bp-metrics { margin-top: 14px; grid-template-columns: 1fr; align-content: stretch; }
  .prose .bp-metrics { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 10px; margin-top: 14px; }
  .prose .bp-metric { border: 1px solid var(--border); border-radius: 10px; padding: 7px 10px; }
  .prose .bp-metric span { display: block; font-size: 12px; color: var(--text-muted); line-height: 1.3; }
  .prose .bp-metric strong { font-size: 15.5px; font-variant-numeric: tabular-nums; }
  .prose .bp-metrics-5 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .prose .bp-status { margin: 10px 0 0; font-size: 14px; color: var(--text-muted); min-height: 21px; }
  @media (max-width: 620px) {
    .prose .bp-two { grid-template-columns: minmax(0, 1fr); }
    .prose .bp-route { grid-template-columns: minmax(0, 1fr); }
  }
</style>

<p class="lead">
  Жалпы қатенің белгілі бір параметрге қалай тәуелді екенін білу үшін схеманың жебелерімен қатеден сол параметрге дейін жүріп, маршруттың әр бөлігінде жазылғанды көбейту керек. Қатені кері тарату (бэкпроп) дәл осыны істейді. Оның қалған егжей-тегжейі екі сұраққа жауап береді: бір нәрсені екі рет есептемеу үшін не істеу керек және нәтижені матрицаларға қалай жинау керек.
</p>

<p>
  Тізбектік ережені суреттен бастаймыз: кішкентай сандық мысалда есептеу графын төменнен жоғары қарай құрамыз, содан кейін сол графтағы түйіндердің атын <span class="math-inline" data-tex="x"></span>, <span class="math-inline" data-tex="w"></span>, <span class="math-inline" data-tex="z"></span>, <span class="math-inline" data-tex="h"></span> және <span class="math-inline" data-tex="E"></span> деп ауыстырамыз. Сонда нейрон шығады, ал пайымдау бұрынғыдай қалады. Одан әрі 2-2-2 желісінің <strong>барлық параметрі бойынша</strong> градиенттерді дәл солай қорытамыз: сегіз салмақ пен төрт ығысу, әрқайсысы толық жазылған.
</p>

<div class="callout-blue">
  <strong>Интерактивтер қалай құрылған:</strong> формула өзіне қатысты бағанның үстінде тұрады: қосқыштардың үстінде <span class="math-inline" data-tex="\mathbf z^{(1)} = \mathbf W^{(1)}\mathbf x^{(0)} + \mathbf b^{(1)}"></span>, активациялардың үстінде <span class="math-inline" data-tex="\mathbf h^{(1)} = \sigma (\mathbf z^{(1)})"></span>. Жазбалар жиналып отырады, сондықтан көріністің соңында бүкіл өту толық көрінеді. Матрицалардың ұяшықтар бойынша ашылған түрі схеманың астындағы қадам сипаттамасында, ал схеманың дәл астында қабат параметрлерінің пішіні жазылған. Байланыстағы <span class="math-inline" data-tex="W^{(\ell)}_{ij}"></span> салмағы <span class="math-inline" data-tex="j"></span> нейронынан <span class="math-inline" data-tex="i"></span> нейронына апарады. 1-бөлімнің графтары <strong>төменнен жоғары</strong> өседі: төменде кіріс, жоғарыда нәтиже, қабырғалардағы қызыл жазулар туындыларды көрсетеді.
</div>

<div class="callout-yellow">
  <strong>Әр қорыту екі рет көрсетілген.</strong> Алдымен айнымалылармен жазылған көрініс, оның дәл астында сандармен жазылған көрініс тұр, екеуінің қадамдары да, бөліп көрсетілетін жерлері де бірдей. Фреймворктердің кодындағы матрицалық жазба бөлімнің соңында және екі матрицалық көріністе беріледі: онда саны бар кез келген ұяшықты басып, оның есебін көруге болады.
</div>

<div class="semantic-key" aria-label="Мақаладағы түс белгілері">
  <span><i style="background:#5E5850"></i>тура өту: алға қараған жебелер</span> <span><i style="background:#C30B0A"></i>кері өту: артқа қараған жебелер мен туындылар</span> <span><i style="background:#C29E08"></i>оқытылатын параметрлер</span> <span><i style="background:#73B222"></i>модель есептеген мәндер</span> <span><i style="background:#3576C0"></i>кіріс пен мақсат</span>
</div>



## 1-бөлім. Тізбектік ереже: бізге керек жалғыз құрал

<p>
  Бэкпроп бір ғана математикалық құралды қолданады: күрделі функцияны дифференциалдау ережесі, яғни тізбектік ереже. Алгоритмде одан басқа айлалы оптимизация да, нейрондық желілерге арналған арнайы теория да жоқ, сондықтан осы ережеден бастаймыз.
</p>

### Туынды беріліс коэффициенті ретінде

<p>
  Бэкпроп үшін туынды бір сұраққа жауап береді: <strong>кірісті аз ғана шамаға жылжытсақ, шығыс қаншаға жылжиды?</strong> <span class="math-inline" data-tex="u"></span> мәнін 0.001-ге жылжыттық, шығыс 0.028-ге жылжыды, демек беріліс коэффициенті 28-ге тең.
</p>

<div class="math-display" data-tex="\Delta s \;\approx\; \frac{ds}{du}\cdot \Delta u"></div>

<p>
  Кіріс пен шығыстың арасында аралық шама тұрсын: <span class="math-inline" data-tex="u"></span> шамасы <span class="math-inline" data-tex="v"></span> шамасын, ал <span class="math-inline" data-tex="v"></span> шамасы <span class="math-inline" data-tex="s"></span> шамасын жылжытады. Бірінші буын жылжуды 2 коэффициентімен, екіншісі 14 коэффициентімен берсе, кіріс шығысты 28 есе күштірек жылжытады. Коэффициенттер <em>көбейтіледі</em>: тізбектік ереже деген осы.
</p>

<div class="math-display" data-tex="\frac{ds}{du} \;=\; \frac{ds}{dv}\cdot\frac{dv}{du}"></div>

<div class="callout-blue">
  <strong>Неге көбейту.</strong> <span class="math-inline" data-tex="\Delta u"></span> жылжуы алдымен <span class="math-inline" data-tex="\Delta v = 2\cdot \Delta u"></span> жылжуына, ал ол <span class="math-inline" data-tex="\Delta s = 14\cdot \Delta v = 14\cdot 2\cdot \Delta u"></span> жылжуына айналады. Көбейткіштер маршрут бойымен бірінен соң бірі жиналады, өйткені әр келесі буын алдыңғысының нәтижесімен жұмыс істейді.
</div>

### Тармақталған жерде үлестер қосылады

<p>
  Екінші ереже кіріс нәтижеге бірден бірнеше жолмен әсер еткенде керек: мысалы, сол бір <span class="math-inline" data-tex="u"></span> бірінші көбейткішке де, екіншісіне де кіреді. Сонда <span class="math-inline" data-tex="u"></span> жылжығанда маршруттың <em>екеуі де</em> іске қосылады, олардың әсері қосылады.
</p>

<div class="math-display" data-tex="\frac{ds}{du} \;=\; \sum_{k} \frac{\partial s}{\partial v_k}\cdot\frac{dv_k}{du}"></div>

<p>
  Мақалада басқа ереже болмайды: әрі қарай тек маршруттардың ұзындығы мен тармақтардың саны өседі.
</p>

### 1-интерактив · граф төменнен жоғары құрылады

<p>
  Тікелей дифференциалдау ыңғайсыз өрнекті алайық. Оны қарапайым амалдарға бөліп, олардан төменнен жоғары қарай граф құрамыз, граф арқылы сан өткіземіз, содан кейін жоғарыдан төмен қайтып, қабырғаларда жазылғанды көбейтеміз.
</p>

<div class="stage" id="stageGraph" tabindex="0">
  <div class="stage-figure">
<svg id="gb" viewBox="0 0 960 660" role="img" aria-label="Есептеу графы төменнен жоғары құрылады, содан кейін туынды маршруттар бойынша оқылады">
  <style>
    #gb { font-family: Helvetica, Arial, sans-serif; }
    #gb .cap { font-size: 14px; fill: #5E5850; }
    #gb .nd { fill: #FFFFFF; stroke: #3576C0; stroke-width: 2; }
    #gb .ndr { fill: #F0FAF0; stroke: #73B222; stroke-width: 2; }
    #gb .nl { font-size: 17px; fill: #111111; }
    #gb .nv { font-size: 15px; fill: #3576C0; font-weight: 700; }
    #gb .ed { stroke: #9FBEE0; stroke-width: 2.4; fill: none; }
    #gb .hp { stroke: #C30B0A; stroke-width: 6; fill: none; opacity: .32; stroke-linecap: round; }
    #gb .dl { font-size: 13px; fill: #C30B0A; }
    #gb .card { fill: #FFFFFF; stroke: #E0DACE; stroke-width: 1.5; }
    #gb .ct { font-size: 13px; fill: #5E5850; }
    #gb .note { font-size: 14px; }
    #gb .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="gb-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9FBEE0"/>
    </marker>
  </defs>

  <foreignObject x="40" y="8.96" width="880" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;text-align:left;justify-content:flex-start"><span><span data-tex="u"></span> бойынша дифференциалданатын өрнек</span></div></foreignObject>

  <g data-key="expr">
    <foreignObject x="40" y="44" width="520" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="s = \bigl(3u\,(u+1)\bigr)^{2}, \qquad u = 1"></div>
    </foreignObject>
  </g>

  <g data-key="nu">
    <rect x="250" y="492" width="170" height="58" rx="12" class="nd"/>
    <foreignObject x="275" y="489.88" width="120" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="u"></span> кірісі</span></div></foreignObject>
  </g>

  <g data-key="n1">
    <line x1="315" y1="492" x2="222" y2="434" class="ed" marker-end="url(#gb-arw)"/>
    <line x1="355" y1="492" x2="448" y2="434" class="ed" marker-end="url(#gb-arw)"/>
    <rect x="110" y="372" width="170" height="58" rx="12" class="nd"/>
    <rect x="390" y="372" width="170" height="58" rx="12" class="nd"/>
    <foreignObject x="125.5" y="369.88" width="139" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="p = u + 1"></div></foreignObject>
    <foreignObject x="415" y="369.88" width="120" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="q = 3u"></div></foreignObject>
  </g>

  <g data-key="n2">
    <line x1="222" y1="372" x2="315" y2="314" class="ed" marker-end="url(#gb-arw)"/>
    <line x1="448" y1="372" x2="355" y2="314" class="ed" marker-end="url(#gb-arw)"/>
    <rect x="250" y="252" width="170" height="58" rx="12" class="nd"/>
    <foreignObject x="265.5" y="249.88" width="139" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="r = p \cdot  q"></div></foreignObject>
  </g>

  <g data-key="n3">
    <line x1="335" y1="252" x2="335" y2="194" class="ed" marker-end="url(#gb-arw)"/>
    <rect x="250" y="132" width="170" height="58" rx="12" class="ndr"/>
    <foreignObject x="275" y="129.88" width="120" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="s = r^{2}"></div></foreignObject>
  </g>

  <g data-key="vl" data-only="1">
    <foreignObject x="275" y="514.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="u = 1"></div></foreignObject>
    <foreignObject x="135" y="394.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="p = 2"></div></foreignObject>
    <foreignObject x="415" y="394.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="q = 3"></div></foreignObject>
    <foreignObject x="275" y="274.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="r = 6"></div></foreignObject>
    <foreignObject x="275" y="154.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="s = 36"></div></foreignObject>
  </g>

  <g data-key="dr" data-only="1">
    <foreignObject x="79" y="430.32" width="139" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:right;justify-content:flex-end" data-tex="dp/du = 1"></div></foreignObject>
    <foreignObject x="452" y="430.32" width="139" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="dq/du = 3"></div></foreignObject>
    <foreignObject x="69" y="314.32" width="183" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:right;justify-content:flex-end" data-tex="\partial r/\partial p = q = 3"></div></foreignObject>
    <foreignObject x="418" y="314.32" width="183" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="\partial r/\partial q = p = 2"></div></foreignObject>
    <foreignObject x="352" y="204.32" width="205" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="ds/dr = 2r = 12"></div></foreignObject>
  </g>

  <g data-key="p1" data-only="1">
    <line x1="315" y1="492" x2="222" y2="434" class="hp"/>
    <line x1="222" y1="372" x2="315" y2="314" class="hp"/>
    <line x1="335" y1="252" x2="335" y2="194" class="hp"/>
    <rect x="600" y="132" width="340" height="80" rx="12" class="card"/>
    <foreignObject x="616" y="134.32" width="271" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;text-align:left;justify-content:flex-start"><span>1-маршрут: <span data-tex="u"></span> → <span data-tex="p"></span> → <span data-tex="r"></span> → <span data-tex="s"></span></span></div></foreignObject>
    <foreignObject x="612" y="162" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="12 \cdot 3 \cdot 1 = 36"></div>
    </foreignObject>
  </g>

  <g data-key="p2" data-only="1">
    <line x1="355" y1="492" x2="448" y2="434" class="hp" stroke-dasharray="10 7"/>
    <line x1="448" y1="372" x2="355" y2="314" class="hp" stroke-dasharray="10 7"/>
    <rect x="600" y="232" width="340" height="80" rx="12" class="card"/>
    <foreignObject x="616" y="234.32" width="271" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;text-align:left;justify-content:flex-start"><span>2-маршрут: <span data-tex="u"></span> → <span data-tex="q"></span> → <span data-tex="r"></span> → <span data-tex="s"></span></span></div></foreignObject>
    <foreignObject x="612" y="262" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="12 \cdot 2 \cdot 3 = 72"></div>
    </foreignObject>
  </g>

  <g data-key="sm" data-only="1">
    <rect x="600" y="332" width="340" height="80" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
    <text x="616" y="356" class="ct">Маршруттар қосындысы</text>
    <foreignObject x="612" y="362" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\frac{ds}{du} = 36 + 72 = 108"></div>
    </foreignObject>
  </g>

  <g data-key="ck" data-only="1">
    <rect x="600" y="432" width="340" height="80" rx="12" class="card"/>
    <text x="616" y="456" class="ct">Тікелей тексеру</text>
    <foreignObject x="612" y="462" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="18u(u+1)(2u+1)\big|_{u=1} = 108"></div>
    </foreignObject>
  </g>

  <g data-key="nb" data-only="1">
    <rect x="40" y="576" width="880" height="44" rx="9" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
    <foreignObject x="40" y="579.96" width="880" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400;text-align:center;justify-content:center"><span>Нейрондық желі де осылай құрылған: түйіндері <span data-tex="z"></span> мен <span data-tex="h"></span>, ал <span data-tex="s"></span> орнында <span data-tex="E"></span> қатесі тұрады</span></div></foreignObject>
  </g>

  <text x="40" y="644" class="legend">көк: түйіндер мен тура өту мәндері · қызыл: жергілікті туындылар мен маршруттар · жасыл: нәтиже</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="expr nu" data-focus="nu">
      <div class="step-kicker">1-қадам · негіз</div>
      <h4>Төменнен, кірістен бастаймыз</h4>
      <p>Графтың ең төменінде дифференциалдау айнымалысы, яғни <span class="math-inline" data-tex="u"></span> жатыр. Қалғанының бәрі соның үстінен өседі.</p>
      <p>Құру ережесі біреу: <strong>әр түйінде бір қарапайым амал</strong> тұрады, оның туындысын жатқа білесіз. Өрнек күрделенген сайын түйіндер көбейеді, бірақ олардағы формулалар қарапайым күйінде қалады.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1" data-focus="n1">
      <div class="step-kicker">2-қадам · бірінші деңгей</div>
      <h4>Кірістен екі жебе шығады: бұл тармақталу</h4>
      <p><span class="math-inline" data-tex="3u(u+1)"></span> ішінде <span class="math-inline" data-tex="u"></span> шамасы екі рет қолданылады: бірде <span class="math-inline" data-tex="u + 1"></span> жақшасында, бірде <span class="math-inline" data-tex="3u"></span> көбейткішінде. Бұл бөліктерді <span class="math-inline" data-tex="p"></span> және <span class="math-inline" data-tex="q"></span> деп атайық.</p>
      <p>Тармақталу өрнектің өзінен шығады. Желіде де ол дәл сол себептен пайда болады: бір нейронның шығысы келесі қабаттың бірнеше нейронына бірден барады.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2" data-focus="n2">
      <div class="step-kicker">3-қадам · қосылу</div>
      <h4>Тармақтар қайтадан бір түйінде түйіседі</h4>
      <p><span class="math-inline" data-tex="r = p \cdot  q"></span> түйіні екі тармақты да қабылдайды. <span class="math-inline" data-tex="p"></span> мен <span class="math-inline" data-tex="q"></span> ортақ түбірден өскенін түйін білмейді: ол тек өзінің екі кірісін көбейтеді.</p>
      <p>Дифференциалдауды осының арқасында автоматтандыруға болады: әр түйінге өз амалы мен өз кірістерін білу жеткілікті.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3" data-focus="n3">
      <div class="step-kicker">4-қадам · төбесі</div>
      <h4>Граф дайын: бір ұзын формуланың орнына төрт амал</h4>
      <p>Соңғы түйін <span class="math-inline" data-tex="r"></span> мәнін квадраттайды. Графтың төбесінде туындысы ізделетін шама тұр. Желіде оның орнын қате алады.</p>
      <p>Графтағы туындылардың бәрі қарапайым: бірді қосу, үшке көбейту, екі санды көбейту, квадраттау.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl" data-focus="vl">
      <div class="step-kicker">5-қадам · тура өту</div>
      <h4>Санды төменнен жоғары өткізіп, бәрін есте сақтаймыз</h4>
      <p><span class="math-inline" data-tex="u = 1"></span> болғанда <span class="math-inline" data-tex="p = 2"></span>, <span class="math-inline" data-tex="q = 3"></span>, <span class="math-inline" data-tex="r = 6"></span> және <span class="math-inline" data-tex="s = 36"></span> шығады. Мәндер граф қандай ретпен құрылса, сол ретпен есептеледі: төменнен жоғары.</p>
      <p>Аралық сандарды тастамаймыз: келесі қадамда туындылар солар арқылы өрнектеледі. Желіде активациялар да дәл сол себептен сақталады.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr" data-focus="dr">
      <div class="step-kicker">6-қадам · жергілікті туындылар</div>
      <h4>Әр қабырғаға бір кішкентай сан жазамыз</h4>
      <p><span class="math-inline" data-tex="u \to  p"></span> қабырғасы: қосындының туындысы 1-ге тең. <span class="math-inline" data-tex="u \to  q"></span> қабырғасы: 3. Көбейтуде бір кіріс бойынша туынды екінші кіріске тең, сондықтан <span class="math-inline" data-tex="\partial r/\partial p = q = 3"></span>, ал <span class="math-inline" data-tex="\partial r/\partial q = p = 2"></span>. Жоғарыда <span class="math-inline" data-tex="ds/dr = 2r = 12"></span>.</p>
      <p>Әр сан <em>жергілікті</em>: оны есептеу үшін түйіндегі амалды және тура өтуде сақталған мәндерді білу жеткілікті.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr p1" data-focus="p1">
      <div class="step-kicker">7-қадам · бірінші маршрут</div>
      <h4>Жоғарыдан төмен жүріп, қабырғалардағыны көбейтеміз</h4>
      <p><span class="math-inline" data-tex="u \to  p \to  r \to  s"></span> маршруты үш қабырғадан тұрады, олардағы сандар: 1, 3 және
      12. Көбейтеміз: 12 · 3 · 1 = 36. Бұл <span class="math-inline" data-tex="u"></span>-дан <span class="math-inline" data-tex="s"></span>-ке дейінгі <em>бір</em> маршруттың үлесі.</p>
      <p>Мәндер жоғары жүреді, туындылар төмен қарай оқылады. Кері тарату деген атау осыдан шыққан.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr p1 p2" data-focus="p2">
      <div class="step-kicker">8-қадам · екінші маршрут</div>
      <h4>Екінші маршрут та дәл солай есептеледі</h4>
      <p><span class="math-inline" data-tex="u \to  q \to  r \to  s"></span> маршруты 12 · 2 · 3 = 72 береді. Жоғарғы <span class="math-inline" data-tex="r \to  s"></span> қабырғасы екі маршрутқа да кіреді: оның туындысын бір рет есептеп, екі рет қолданамыз.</p>
      <p>Бэкпроптың жылдамдығы осыған негізделген: маршруттардың ортақ бөліктері әр параметр үшін қайта есептелмейді.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr p1 p2 sm ck nb" data-focus="sm ck">
      <div class="step-kicker">9-қадам · қосынды және тексеру</div>
      <h4>Маршруттарды қосып, тікелей дифференциалдаумен салыстырамыз</h4>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бір жауапты алудың екі тәсілі</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Граф бойынша және тікелей</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">p арқылы</div>
            <div class="math-display worked-trace-math" data-tex="12 \cdot 3 \cdot 1 = 36"></div>
            <div class="worked-trace-note">бірінші маршрут бойындағы туындылар</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">q арқылы</div>
            <div class="math-display worked-trace-math" data-tex="12 \cdot 2 \cdot 3 = 72"></div>
            <div class="worked-trace-note">екінші маршрут бойымен дәл солай</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">тікелей</div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} s = 9u^{2}(u+1)^{2} \\ \frac{ds}{du} = 18u(u+1)(2u+1) = 108 \end{gathered}"></div>
            <div class="worked-trace-note">жақшаларды ашып, әдеттегідей дифференциалдадық</div>
          </div>
        </div>
        <p class="worked-reading">36 + 72 = 108, тікелей дифференциалдау да осыны береді. Маршруттар бойынша қосынды дәл: бұл жуықтау емес. Граф бойынша механикалық түрде есептейміз, ал тікелей жолда жақшалардан қателеспеу керек.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### 2-интерактив · нейрон дәл сондай тізбек ретінде

<p>
  Енді нейронға көшейік. Жоғарыдағы графта тек түйіндердің аты өзгереді, жаңа математика қосылмайды.
</p>

<table class="shape-table">
  <tr><th>1-интерактивтегі графта</th><th>Нейронда</th><th>Қабырғада не тұр</th></tr>
  <tr><td><span class="math-inline" data-tex="u"></span> кірісі</td><td><span class="math-inline" data-tex="x"></span> кірісі және <span class="math-inline" data-tex="w"></span>, <span class="math-inline" data-tex="b"></span> параметрлері</td><td>туынды осылар бойынша алынады</td></tr>
  <tr><td><span class="math-inline" data-tex="r"></span> аралық түйіні</td><td><span class="math-inline" data-tex="z = wx + b"></span> қосқышы</td><td><span class="math-inline" data-tex="\partial z/\partial w = x"></span></td></tr>
  <tr><td>тағы бір түйін</td><td><span class="math-inline" data-tex="h = \sigma (z)"></span> активациясы</td><td><span class="math-inline" data-tex="\partial h/\partial z = h(1 - h)"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="s"></span> төбесі</td><td><span class="math-inline" data-tex="E = (h - y)^{2}"></span> қатесі</td><td><span class="math-inline" data-tex="\partial E/\partial h = 2(h - y)"></span></td></tr>
</table>

<p>
  Бір кірісі бар бір нейрон алайық: <span class="math-inline" data-tex="x = 0.5"></span>, салмағы <span class="math-inline" data-tex="w = 0.4"></span>, ығысуы <span class="math-inline" data-tex="b = 0.1"></span>, дұрыс жауабы <span class="math-inline" data-tex="y = 1"></span>. Бэкпроп мына сұраққа жауап береді: <strong>салмақты сәл ғана жылжытсақ, қате қаншаға өзгереді?</strong>
</p>

<div class="stage" id="stageNeuron" tabindex="0">
  <div class="stage-figure">
<svg id="nc" viewBox="0 0 960 700" role="img" aria-label="Нейрон түйіндер тізбегі ретінде: кіріс, қосқыш, активация, қате және тізбек бойымен салмақ бойынша туынды">
  <style>
    #nc { font-family: Helvetica, Arial, sans-serif; }
    #nc .cap { font-size: 14px; fill: #5E5850; }
    #nc .nd { fill: #FFFFFF; stroke: #3576C0; stroke-width: 2; }
    #nc .np { fill: #FFFBEB; stroke: #C29E08; stroke-width: 2; }
    #nc .ne { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 2; }
    #nc .nl { font-size: 17px; fill: #111111; }
    #nc .ns { font-size: 15px; fill: #111111; }
    #nc .nv { font-size: 15px; fill: #3576C0; font-weight: 700; }
    #nc .ed { stroke: #9FBEE0; stroke-width: 2.4; fill: none; }
    #nc .dl { font-size: 13px; fill: #C30B0A; }
    #nc .card { fill: #FFFFFF; stroke: #E0DACE; stroke-width: 1.5; }
    #nc .ct { font-size: 13px; fill: #5E5850; }
    #nc .note { font-size: 14px; }
    #nc .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="nc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9FBEE0"/>
    </marker>
  </defs>

  <text x="40" y="32" class="cap">Қарапайым түйіндерге жіктелген бір нейрон</text>

  <g data-key="ex">
    <foreignObject x="40" y="44" width="560" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="z = wx + b,\quad h = \sigma(z),\quad E = (h-y)^{2}"></div>
    </foreignObject>
  </g>

  <g data-key="gr">
    <line x1="170" y1="456" x2="285" y2="406" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="330" y1="456" x2="330" y2="406" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="490" y1="456" x2="375" y2="406" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="330" y1="344" x2="330" y2="294" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="330" y1="232" x2="330" y2="182" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="470" y1="149" x2="449" y2="149" class="ed" marker-end="url(#nc-arw)"/>
    <rect x="110" y="456" width="120" height="58" rx="12" class="nd"/>
    <rect x="270" y="456" width="120" height="58" rx="12" class="np"/>
    <rect x="430" y="456" width="120" height="58" rx="12" class="np"/>
    <rect x="215" y="344" width="230" height="58" rx="12" class="nd"/>
    <rect x="215" y="232" width="230" height="58" rx="12" class="nd"/>
    <rect x="215" y="120" width="230" height="58" rx="12" class="ne"/>
    <rect x="470" y="120" width="120" height="58" rx="12" class="nd"/>
    <foreignObject x="110" y="456.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="x"></span> кірісі</span></div></foreignObject>
    <foreignObject x="270" y="456.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="w"></span> салмағы</span></div></foreignObject>
    <foreignObject x="415" y="456.6" width="150" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="b"></span> ығысуы</span></div></foreignObject>
    <foreignObject x="255" y="341.88" width="150" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="z = wx + b"></div></foreignObject>
    <foreignObject x="266" y="229.88" width="128" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="h = \sigma (z)"></div></foreignObject>
    <foreignObject x="244" y="117.88" width="172" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="E = (h - y)^{2}"></div></foreignObject>
    <foreignObject x="470" y="120.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="y"></span> мақсаты</span></div></foreignObject>
  </g>

  <g data-key="vl" data-only="1">
    <text x="170" y="503" class="nv" text-anchor="middle">0.5</text>
    <text x="330" y="503" class="nv" text-anchor="middle">0.4</text>
    <text x="490" y="503" class="nv" text-anchor="middle">0.1</text>
    <foreignObject x="270" y="366.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="z = 0.3"></div></foreignObject>
    <foreignObject x="255" y="254.6" width="150" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="h = 0.5744"></div></foreignObject>
    <foreignObject x="255" y="142.6" width="150" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="E = 0.1811"></div></foreignObject>
    <text x="530" y="167" class="nv" text-anchor="middle">1</text>
  </g>

  <g data-key="d1" data-only="1">
    <foreignObject x="352" y="184.32" width="326" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="\partial E/\partial h = 2(h - y) = -0.8511"></div></foreignObject>
  </g>

  <g data-key="d2" data-only="1">
    <foreignObject x="352" y="296.32" width="315" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="\partial h/\partial z = h(1 - h) = 0.2445"></div></foreignObject>
  </g>

  <g data-key="dp" data-only="1">
    <foreignObject x="67.5" y="512.32" width="205" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:center;justify-content:center" data-tex="\partial z/\partial x = w = 0.4"></div></foreignObject>
    <foreignObject x="227.5" y="512.32" width="205" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:center;justify-content:center" data-tex="\partial z/\partial w = x = 0.5"></div></foreignObject>
    <foreignObject x="420.5" y="512.32" width="139" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:center;justify-content:center" data-tex="\partial z/\partial b = 1"></div></foreignObject>
  </g>

  <g data-key="dl" data-only="1">
    <rect x="610" y="224" width="330" height="86" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
    <text x="626" y="248" class="ct">Қосқыштағы қате сигналы</text>
    <foreignObject x="622" y="254" width="306" height="46">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\delta = \frac{\partial E}{\partial z} = -0.8511 \cdot 0.2445 = -0.2081"></div>
    </foreignObject>
  </g>

  <g data-key="cg" data-only="1">
    <rect x="610" y="326" width="330" height="104" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
    <text x="626" y="350" class="ct">Параметр градиенттері</text>
    <foreignObject x="622" y="356" width="306" height="34">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\partial E/\partial w = \delta\,x = -0.1040"></div>
    </foreignObject>
    <foreignObject x="622" y="390" width="306" height="34">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\partial E/\partial b = \delta = -0.2081"></div>
    </foreignObject>
  </g>

  <g data-key="ck" data-only="1">
    <rect x="610" y="446" width="330" height="80" rx="12" class="card"/>
    <text x="626" y="470" class="ct">Ақырлы айырмамен тексеру</text>
    <foreignObject x="622" y="476" width="306" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\frac{E(w+\varepsilon)-E(w-\varepsilon)}{2\varepsilon} = -0.1040"></div>
    </foreignObject>
  </g>

  <g data-key="nb" data-only="1">
    <rect x="40" y="590" width="880" height="48" rx="9" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
    <foreignObject x="40" y="595.96" width="880" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="h(1-h)"></span> 0.25-тен аспайды: әр қабат өзі арқылы өтетін градиентті кішкентай санға көбейтеді</span></div></foreignObject>
  </g>

  <foreignObject x="40" y="650.32" width="880" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400;text-align:left;justify-content:flex-start"><span>көк: деректер мен мәндер · сары: параметрлер · қызыл: қате, туындылар, <span data-tex="\delta"></span> сигналы</span></div></foreignObject>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="ex gr" data-focus="gr">
      <div class="step-kicker">1-қадам · тағы да төменнен жоғары құру</div>
      <h4>Нейрон үш амалдан тұратын тізбек ретінде</h4>
      <p>Төменде кіріс пен параметрлер, олардың үстінде <span class="math-inline" data-tex="z"></span> қосқышы, оның үстінде <span class="math-inline" data-tex="h"></span> бейсызықтығы, ең жоғарыда болжамды <span class="math-inline" data-tex="y"></span> мақсатымен салыстыратын <span class="math-inline" data-tex="E"></span> қатесі тұр.</p>
      <p>Құрылымы бірінші интерактивтегідей, тек тармақталудың орнында ұзын тік тізбек бар. Нейрондар бірнешеу болғанда тармақталу қайта пайда болады.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl" data-focus="vl">
      <div class="step-kicker">2-қадам · тура өту</div>
      <h4>Төменнен жоғары есептеп, әр мәнді сақтаймыз</h4>
      <p><span class="math-inline" data-tex="z = 0.4 \cdot  0.5 + 0.1 = 0.3"></span>, содан кейін <span class="math-inline" data-tex="h = \sigma (0.3) = 0.5744"></span>, содан кейін <span class="math-inline" data-tex="E = (0.5744 - 1)^{2} = 0.1811"></span>.</p>
      <p>Нейрон 1-дің орнына 0.57 болжады. Кері өту 0.1811 азаюы үшін <span class="math-inline" data-tex="w"></span> мен <span class="math-inline" data-tex="b"></span> мәндерін қай жаққа өзгерту керегін анықтайды.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1" data-focus="d1">
      <div class="step-kicker">3-қадам · жоғарғы буын</div>
      <h4>Қате болжамға қаншалықты сезімтал</h4>
      <p><span class="math-inline" data-tex="E = (h - y)^{2}"></span>, сондықтан <span class="math-inline" data-tex="\partial E/\partial h = 2(h - y) = -0.8511"></span>. Минус таңбасы болжамды <em>арттыру</em> қатені <em>азайтатынын</em> білдіреді: әзірге мақсатқа жетпей тұрмыз.</p>
      <p>Кері өту осы жерден, қатенің болжам бойынша туындысынан басталады.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2" data-focus="d2">
      <div class="step-kicker">4-қадам · екінші буын</div>
      <h4>Сигмоиданың туындысы есептеліп қойған мән арқылы өрнектеледі</h4>
      <p>Сигмоида үшін <span class="math-inline" data-tex="\partial h/\partial z = h(1 - h)"></span>. <span class="math-inline" data-tex="h = 0.5744"></span> мәні тура өтуден бері жадта тұр, сондықтан <span class="math-inline" data-tex="0.5744 \cdot  0.4256 = 0.2445"></span>.</p>
      <p>Фреймворктер активацияларды сондықтан сақтайды: оларсыз кері өтуді тура өтуді қайталаудан бастауға тура келер еді.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl" data-focus="dl">
      <div class="step-kicker">5-қадам · екі буынды біріктіру</div>
      <h4>Жоғарғы екі қабырғаны көбейтіп, нәтижеге ат береміз</h4>
      <p><span class="math-inline" data-tex="\delta  = \partial E/\partial z = (-0.8511) \cdot  0.2445 = -0.2081"></span>. Бұл тізбектік ереже: қатар тұрған екі беріліс коэффициенті.</p>
      <p><span class="math-inline" data-tex="\delta"></span> шамасы қосқыштағы қате сигналы деп аталады. Ол салмаққа да, ығысуға да, кіріске де керек, сондықтан оны бір рет есептеп, қайта қолданады.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl dp" data-focus="dp">
      <div class="step-kicker">6-қадам · төменгі қабырғалар</div>
      <h4>Қосқыштың туындылары</h4>
      <p><span class="math-inline" data-tex="z = wx + b"></span> сызықтық, сондықтан <span class="math-inline" data-tex="\partial z/\partial w = x"></span>, <span class="math-inline" data-tex="\partial z/\partial b = 1"></span>, <span class="math-inline" data-tex="\partial z/\partial x = w"></span>. Бұл сандардың бәрі схемада бар.</p>
      <p>Салмақ бойынша туынды кіріске, ал кіріс бойынша туынды салмаққа тең. Кейін матрицаны транспонирлеу осыдан шығады.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl dp cg" data-focus="cg">
      <div class="step-kicker">7-қадам · градиенттер</div>
      <h4>Параметр градиенті = қате сигналы × қабырғамен келген мән</h4>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бір нейрон, x = 0.5, w = 0.4, b = 0.1, y = 1</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Бүкіл тізбек</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">салмақ</div>
            <div class="math-display worked-trace-math" data-tex="\frac{\partial E}{\partial w} = (-0.8511)\cdot 0.2445 \cdot 0.5 = -0.1040"></div>
            <div class="worked-trace-note">E → h → z → w маршрутының үш қабырғасы қатарынан көбейтілген</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">ығысу</div>
            <div class="math-display worked-trace-math" data-tex="\frac{\partial E}{\partial b} = \delta \cdot 1 = -0.2081"></div>
            <div class="worked-trace-note">соңғы қабырға бірге тең, сондықтан градиент δ-мен бірдей</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">кіріс</div>
            <div class="math-display worked-trace-math" data-tex="\frac{\partial E}{\partial x} = \delta \cdot w = -0.0832"></div>
            <div class="worked-trace-note">осы сан әрі қарай төменге, алдыңғы қабатқа кетеді</div>
          </div>
        </div>
        <p class="worked-reading">Салмақ бойынша градиент теріс, демек <span class="math-inline" data-tex="w"></span> мәнін арттыру қатені азайтады және түсу қадамы салмақты жоғары жылжытады. Ол ығысу градиентінен екі есе кіші, өйткені кіріс <span class="math-inline" data-tex="x = 0.5"></span>: қабырғадағы кіріс неғұрлым аз болса, сол салмақтың градиенті де соғұрлым аз.</p>
      </div>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl dp cg ck nb" data-focus="ck nb">
      <div class="step-kicker">8-қадам · тексеру және салдар</div>
      <h4>Сандық туындымен салыстырып, 0.2445 көбейткішіне қараймыз</h4>
      <p><span class="math-inline" data-tex="w"></span> мәнін екі жаққа <span class="math-inline" data-tex="\varepsilon  = 10^{-6}"></span> шамасына жылжытып, қателердің айырмасын <span class="math-inline" data-tex="2\varepsilon"></span>-ға бөлейік: сол −0.1040 шығады. Қорытудағы қатені әдетте осылай табады: аналитикалық және сандық градиенттер сәйкес келмесе, қате аналитикалық градиентте.</p>
      <p><span class="math-inline" data-tex="h(1 - h) = 0.2445"></span> көбейткіші ешқашан 0.25-тен аспайды. Он сигмоидалы қабаттан тұратын тізбекте градиент осындай санға он рет көбейтіліп, бірінші қабатқа нөлге жуық болып жетеді. Бұл градиенттің өшуі деп аталады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Екі интерактив бірге толық алгоритмді береді. Желіде әр салмақтан қатеге дейін өз маршруты бар. Маршрут бойымен туындылар көбейтіледі, ал маршрут бірнешеу болса (соңғы қабаттан басқа кез келген салмақта солай), олардың үлестері қосылады. Қалған бөлімдер ештеңені екі рет есептемей барлық маршруттан қалай өтуге және нәтижені матрицалармен қалай жазуға болатынын көрсетеді.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> туынды граф бойындағы маршрут ретінде оқылады: маршрут бойындағы жергілікті туындыларды көбейтіп, барлық маршрут бойынша нәтижелерді қосу керек. Жергілікті туындылар қарапайым және тура өтуде сақталған мәндер арқылы есептеледі.
</div>

<p class="tiny">
  Бөлімдегі барлық сан скриптпен есептеліп, үтірден кейін төрт таңбаға дейін дөңгелектелген. Нейронның аналитикалық градиенттері сандық градиенттермен салыстырылған (орталық айырма, <span class="math-inline" data-tex="\varepsilon  = 10^{-6}"></span>): айырмашылық 10⁻⁸-ден аз.
</p>

---

## 2-бөлім. Желі графы: тура өту

<p>
  Әдетте нейронды бір дөңгелекпен салады. Тура өтуге бұл ыңғайлы, ал градиенттерді қорытуға ыңғайсыз: дөңгелектің ішінде туындылары әртүрлі екі амал жасырынған. Сондықтан әр нейронды екіге бөлеміз: <span class="math-inline" data-tex="z"></span> <strong>қосқышы</strong> салмақталған кірістер мен ығысуды қосады, <span class="math-inline" data-tex="h"></span> <strong>активациясы</strong> бейсызықтықты қолданады.
</p>

<div class="math-display" data-tex="\mathbf z^{(\ell)} = \mathbf W^{(\ell)} \mathbf h^{(\ell-1)} + \mathbf b^{(\ell)}, \qquad \mathbf h^{(\ell)} = \sigma\!\left(\mathbf z^{(\ell)}\right), \qquad \mathbf h^{(0)} = \mathbf x^{(0)}"></div>

### Белгілеулер

<p>
  Жақшадағы жоғарғы индекс қабаттың нөмірін, төменгісі түйіннің нөмірін білдіреді. Салмақтардың төменгі индексі екеу: <span class="math-inline" data-tex="W^{(2)}_{21}"></span> алдыңғы қабаттың 1-түйінінен ағымдағы қабаттың 2-түйініне апарады. Осылай жазғанда <span class="math-inline" data-tex="W"></span> матрицасының жолдары схеманың жолдарымен сәйкес келеді, ал индекстер кәдімгі «жол, баған» мекенжайы болып оқылады.
</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішін</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf x^{(0)}"></span></td><td>кіріс</td><td>2</td><td>(0.5, 0.8)</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf W^{(1)}, \mathbf W^{(2)}"></span></td><td>қабат салмақтары</td><td>2×2</td><td>өзіміз береміз</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf b^{(1)}, \mathbf b^{(2)}"></span></td><td>ығысулар</td><td>2</td><td>өзіміз береміз</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)}"></span></td><td>активацияға дейінгі қосқыш</td><td>2</td><td>есептеледі</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf h^{(\ell)}"></span></td><td>активация</td><td>2</td><td>есептеледі</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf y"></span></td><td>мақсат</td><td>2</td><td>(1, 0)</td></tr>
  <tr><td><span class="math-inline" data-tex="E"></span></td><td>жалпы қате</td><td>сан</td><td>0.3183</td></tr>
</table>

### 3-интерактив · айнымалылармен жазылған тура өту

<div class="stage" id="stageFw" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fw" viewBox="0 0 960 512" role="img" aria-label="Тура өту: әр нейрон қосқыш пен активацияға бөлінген желі графы">
<defs><marker id="fw-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fw-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fw-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">кіріс пен мақсат</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(1)}"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(1)}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(2)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(2)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="E"></span> қатесі</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">кіріс</text><text x="192" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="300" y="128" class="cap" text-anchor="middle">активация</text><text x="462" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="570" y="128" class="cap" text-anchor="middle">активация</text><text x="716" y="128" class="cap" text-anchor="middle">қате</text><text x="880" y="128" class="cap" text-anchor="middle">нәтиже</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс: 2 сан</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>1-қабат: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>2-қабат: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығын: екі шығыс бойынша қосынды</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="2" y="46" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)} = (x^{(0)}_1,\; x^{(0)}_2)^{\top}"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="2" y="68" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf y = \left(y_1,\; y_2\right)^{\!\top}"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="141" y="46" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)} = \mathbf W^{(1)} \mathbf x^{(0)} + \mathbf b^{(1)}"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="141" y="68" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \sigma\!\left(\mathbf z^{(1)}\right)"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="401" y="46" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)} = \mathbf W^{(2)} \mathbf h^{(1)} + \mathbf b^{(2)}"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="401" y="68" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \sigma\!\left(\mathbf z^{(2)}\right)"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="640" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="e^{(3)}_i = \tfrac{1}{2}(h^{(2)}_i - y_i)^{2}"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="640" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="E = e^{(3)}_1 + e^{(3)}_2"></div></foreignObject></g>
<g data-key="nin"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject></g>
<g data-key="gy"><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fw-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fw-arb)"/></g>
<g data-key="ew1"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{11}"></div></foreignObject><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{21}"></div></foreignObject><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{12}"></div></foreignObject><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="nz1"><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject></g>
<g data-key="na1"><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject></g>
<g data-key="ew2"><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="nz2"><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject></g>
<g data-key="na2"><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject></g>
<g data-key="ner"><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject></g>
<g data-key="cch" data-only="1"><rect x="40" y="444" width="880" height="30" rx="9" fill="#F4F7EE" stroke="#73B222" stroke-opacity=".6"/><foreignObject x="50" y="447.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#4F7A16;font-weight:400"><span>Бұл мәндер жадта қалады: кері өту оларды дайын күйінде алады</span></div></foreignObject></g>
<text x="40" y="496" class="legend">сұр жебелер: тура өту · көк: деректер · сары: оқытылатын сандар · жасыл: модель есептеген мәндер · қызыл: шығын</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="D1 D2 nin gy mm0" data-focus="nin gy">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Бір мысал және бір мақсат</h4>
      <p>Кіріске екі сан береміз, мақсат ретінде <span class="math-inline" data-tex="\mathbf y"></span> жұбын аламыз. Әрі қарай есептейтініміздің бәрі осы жалғыз мысалға қатысты: нақты оқытуда градиенттер батч бойынша орташаланады, бірақ формулалар одан өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 nin ew1 mm1" data-focus="ew1">
      <div class="step-kicker">2-қадам · қабат параметрлері</div>
      <h4>Қабырғаларда салмақтар, кішкентай дөңгелектерде ығысулар</h4>
      <p><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> матрицасы ерекшеленген төрт қабырғаға, ал <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> қосқыштардың үсті мен астындағы екі кішкентай дөңгелекке сәйкес келеді, әрқайсысының өз қабырғасы бар. Схеманың астында осы қабаттың параметрлері жазылған: 2×2 матрицасы және ұзындығы 2 вектор. Ығысу қабырғасымен әрдайым бір саны келеді деп санаған ыңғайлы: 3-бөлімде бұл <span class="math-inline" data-tex="\partial E/\partial b"></span> формуласын бірден береді.</p>
      <div class="math-display" data-tex="\mathbf W^{(1)} = \begin{pmatrix} W^{(1)}_{11} &amp; W^{(1)}_{12} \\ W^{(1)}_{21} &amp; W^{(1)}_{22} \end{pmatrix}, \qquad \mathbf b^{(1)} = \begin{pmatrix} b^{(1)}_1 \\ b^{(1)}_2 \end{pmatrix}"></div>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 nin ew1 nz1 mm1" data-focus="nz1">
      <div class="step-kicker">3-қадам · қосқыш</div>
      <h4>Салмақтар есептеуге қатысатын жалғыз жер</h4>
      <p>Бұл бағанның үстінде ықшам түрі тұр. Төменде сол формуланың ұяшықтар бойынша ашылған түрі берілген: матрицаның <em>жолы</em> келесі қабаттың бір түйініне, ал <em>бағаны</em> бір кіріске сәйкес келеді.</p>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(1)}_1 \\ z^{(1)}_2 \end{pmatrix} = \begin{pmatrix} W^{(1)}_{11} &amp; W^{(1)}_{12} \\ W^{(1)}_{21} &amp; W^{(1)}_{22} \end{pmatrix}\begin{pmatrix} x^{(0)}_1 \\ x^{(0)}_2 \end{pmatrix} + \begin{pmatrix} b^{(1)}_1 \\ b^{(1)}_2 \end{pmatrix}"></div>
      <p>Салмақ бойынша туынды осы жерден алынады: алгоритмде <span class="math-inline" data-tex="W"></span> кіретін жалғыз жол осы.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 nz1 na1 mm2" data-focus="na1">
      <div class="step-kicker">4-қадам · активация</div>
      <h4>Бейсызықтық әр компонентке жеке қолданылады</h4>
      <div class="math-display" data-tex="\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} = \begin{pmatrix} \sigma\!\left(z^{(1)}_1\right) \\ \sigma\!\left(z^{(1)}_2\right) \end{pmatrix}, \qquad \sigma(s) = \frac{1}{1 + e^{-s}}"></div>
      <p>Компоненттер араласпайды. Кері өтуде активацияның туындысы да оларды араластырмайды, сондықтан матрицаның орнына элемент бойынша көбейту жеткілікті.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 na1 ew2 nz2 mm3" data-focus="ew2 nz2">
      <div class="step-kicker">5-қадам · екінші қабат</div>
      <h4>Сол амал тағы бір рет</h4>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(2)}_1 \\ z^{(2)}_2 \end{pmatrix} = \begin{pmatrix} W^{(2)}_{11} &amp; W^{(2)}_{12} \\ W^{(2)}_{21} &amp; W^{(2)}_{22} \end{pmatrix}\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} + \begin{pmatrix} b^{(2)}_1 \\ b^{(2)}_2 \end{pmatrix}"></div>
      <p>Екінші қабат өзінің алдында бірінші қабат болғанын білмейді: ол тек кірістер векторын көреді. Сондықтан соңында кез келген қабатқа ортақ бір формула шығады.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 nz2 na2 mm4" data-focus="na2">
      <div class="step-kicker">6-қадам · шығыс</div>
      <h4>Екінші қабаттың активациялары желінің жауабын береді</h4>
      <p>0 мен 1 арасындағы екі сан. Жоғарыда жиналған формулалар енді схеманың өзі сияқты солдан оңға оқылады: кіріс, 1-қабат, 2-қабат, қате.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 na2 gy ner mm5" data-focus="ner">
      <div class="step-kicker">7-қадам · қате</div>
      <h4>Екі жеке қате және олардың қосындысы</h4>
      <div class="math-display" data-tex="E = \tfrac{1}{2}\left(h^{(2)}_1 - y_1\right)^{2} + \tfrac{1}{2}\left(h^{(2)}_2 - y_2\right)^{2}"></div>
      <p><span class="math-inline" data-tex="E"></span> қосынды болғандықтан, <span class="math-inline" data-tex="E"></span> қатесінің кез келген жеке <span class="math-inline" data-tex="e"></span> бойынша туындысы бірге тең, сондықтан артқа жасалған бірінші қадам көбейтіндіге ештеңе қоспайды.</p>
      <p><span class="math-inline" data-tex="E"></span> түйіні қызылмен қоршалған: кері өту содан басталады.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 nin gy ew1 nz1 na1 ew2 nz2 na2 ner cch" data-focus="cch">
      <div class="step-kicker">8-қадам · мұны не үшін сақтаймыз</div>
      <h4>Тура өту артынан кэш қалдырады</h4>
      <p>Кері өту формулалары түгелге жуық осы шамалардан тұрады. Олар сақталмаса, әр градиент үшін желіні қайта есептеу керек болар еді. Оның құны жад: ол тек параметрлер санымен емес, желінің тереңдігімен және батч өлшемімен бірге өседі.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### 4-интерактив · сол өту сандармен

<p>
  Қадамдар алдыңғы көріністегідей, тек жоғарыдағы формулалар мен схемадағы сандар өзгереді. Екі көріністі қатар парақтауға болады.
</p>

<div class="stage" id="stageFwn" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fwn" viewBox="0 0 960 512" role="img" aria-label="Сандармен берілген тура өту: мәндер граф түйіндерінің жанында пайда болады">
<defs><marker id="fwn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fwn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fwn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">кіріс пен мақсат</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(1)}"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(1)}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(2)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(2)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="E"></span> қатесі</span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">кіріс</text><text x="192" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="300" y="128" class="cap" text-anchor="middle">активация</text><text x="462" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="570" y="128" class="cap" text-anchor="middle">активация</text><text x="716" y="128" class="cap" text-anchor="middle">қате</text><text x="880" y="128" class="cap" text-anchor="middle">нәтиже</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс: 2 сан</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>1-қабат: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>2-қабат: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығын: екі шығыс бойынша қосынды</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="2" y="46" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)} = \left(0.5,\; 0.8\right)^{\!\top}"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="2" y="68" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf y = \left(1,\; 0\right)^{\!\top}"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="141" y="46" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)} = \left(0.0150,\; 0.3400\right)^{\!\top}"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="141" y="68" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \left(0.5037,\; 0.5842\right)^{\!\top}"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="401" y="46" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)} = \left(0.1266,\; 0.6013\right)^{\!\top}"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="401" y="68" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \left(0.5316,\; 0.6459\right)^{\!\top}"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="640" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf e^{(3)} = \left(0.1097,\; 0.2086\right)^{\!\top}"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="640" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="E = 0.3183"></div></foreignObject></g>
<g data-key="sg1" data-only="1"><foreignObject x="141" y="90" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(1)}\right) = \left(0.2500,\; 0.2429\right)^{\!\top}"></div></foreignObject></g>
<g data-key="sg2" data-only="1"><foreignObject x="401" y="90" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(2)}\right) = \left(0.2490,\; 0.2287\right)^{\!\top}"></div></foreignObject></g>
<g data-key="nin"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject></g>
<g data-key="gy"><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fwn-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fwn-arb)"/></g>
<g data-key="ew1"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="0.10"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="-0.10"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.15"></div></foreignObject><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.40"></div></foreignObject><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="-0.20"></div></foreignObject><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.30"></div></foreignObject></g>
<g data-key="nz1"><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject></g>
<g data-key="na1"><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject></g>
<g data-key="ew2"><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="0.05"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="0.15"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.50"></div></foreignObject><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.20"></div></foreignObject><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="-0.30"></div></foreignObject><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.60"></div></foreignObject></g>
<g data-key="nz2"><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject></g>
<g data-key="na2"><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject></g>
<g data-key="ner"><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject></g>
<g data-key="vin" data-only="1"><foreignObject x="19" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5"></div></foreignObject><foreignObject x="19" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.8"></div></foreignObject></g>
<g data-key="vz1" data-only="1"><foreignObject x="149" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.0150"></div></foreignObject><foreignObject x="149" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.3400"></div></foreignObject></g>
<g data-key="va1" data-only="1"><foreignObject x="257" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5037"></div></foreignObject><foreignObject x="257" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5842"></div></foreignObject></g>
<g data-key="vz2" data-only="1"><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.1266"></div></foreignObject><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.6013"></div></foreignObject></g>
<g data-key="va2" data-only="1"><foreignObject x="527" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5316"></div></foreignObject><foreignObject x="527" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.6459"></div></foreignObject></g>
<g data-key="ver" data-only="1"><foreignObject x="673" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.1097"></div></foreignObject><foreignObject x="673" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.2086"></div></foreignObject><foreignObject x="840" y="302" width="80" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.3183"></div></foreignObject></g>
<g data-key="cch" data-only="1"><rect x="40" y="444" width="880" height="30" rx="9" fill="#F4F7EE" stroke="#73B222" stroke-opacity=".6"/><foreignObject x="50" y="447.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#4F7A16;font-weight:400"><span>Бұл мәндер жадта қалады: кері өту оларды дайын күйінде алады</span></div></foreignObject></g>
<text x="40" y="496" class="legend">сұр жебелер: тура өту · көк: деректер · сары: оқытылатын сандар · жасыл: модель есептеген мәндер · қызыл: шығын</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="D1 D2 nin gy mm0 vin" data-focus="nin gy">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Кіріс (0.5, 0.8), мақсат (1, 0)</h4>
      <p>Желі бірінші шығыста бір, екінші шығыста нөл беруі керек.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 nin ew1 mm1 vin" data-focus="ew1">
      <div class="step-kicker">2-қадам · параметрлер</div>
      <h4>Біз оқытатын он екі сан</h4>
      <div class="math-display" data-tex="\begin{gathered} \mathbf W^{(1)} = \begin{pmatrix} 0.15 &amp; -0.20 \\ 0.40 &amp; 0.30 \end{pmatrix}, \quad \mathbf b^{(1)} = \begin{pmatrix} 0.10 \\ -0.10 \end{pmatrix} \\[6pt] \mathbf W^{(2)} = \begin{pmatrix} 0.50 &amp; -0.30 \\ 0.20 &amp; 0.60 \end{pmatrix}, \quad \mathbf b^{(2)} = \begin{pmatrix} 0.05 \\ 0.15 \end{pmatrix} \end{gathered}"></div>
      <p>Мәндер еркін таңдалған, бірақ таңбалары әртүрлі: сонда таңбалардың артқа қалай таралатыны көрінеді.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 nin ew1 nz1 mm1 vin vz1" data-focus="nz1">
      <div class="step-kicker">3-қадам · қосқыш</div>
      <h4>Бірінші түйін нөлге жуықтады</h4>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(1)}_1 \\ z^{(1)}_2 \end{pmatrix} = \begin{pmatrix} 0.15 &amp; -0.20 \\ 0.40 &amp; 0.30 \end{pmatrix}\begin{pmatrix} 0.5 \\ 0.8 \end{pmatrix} + \begin{pmatrix} 0.10 \\ -0.10 \end{pmatrix} = \begin{pmatrix} 0.0150 \\ 0.3400 \end{pmatrix}"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · басынан аяғына дейін сол деректер</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Жолдарды ашамыз</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.15\cdot 0.5 + (-0.20)\cdot 0.8 + 0.10 = 0.0150"></div>
            <div class="worked-trace-note">кірістер әр жаққа тартады</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.40\cdot 0.5 + 0.30\cdot 0.8 - 0.10 = 0.3400"></div>
            <div class="worked-trace-note">мұнда екеуі де бір жаққа қосылады</div>
          </div>
        </div>
        <p class="worked-reading">Бірінші түйінде үлестер бірін-бірі дерлік жойып жіберді. Дәл осындай жойылуды кері өтуде де көреміз.</p>
      </div>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 nz1 na1 mm2 vin vz1 va1" data-focus="na1">
      <div class="step-kicker">4-қадам · активация</div>
      <h4>Кірістегі нөлге жуық сан шығыста шамамен 0.5 береді</h4>
      <p>Сигмоида нөлде ортасынан өтеді, сондықтан <span class="math-inline" data-tex="h^{(1)}_{1}"></span> мәні 0.5037 болды. Бұл нүктеде сигмоиданың туындысы ең үлкен, 0.25-ке тең: бұл 7-бөлімде керек болады.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 na1 ew2 nz2 mm3 vin vz1 va1 vz2" data-focus="ew2 nz2">
      <div class="step-kicker">5-қадам · екінші қабат</div>
      <h4>Шығыс қосқыштарын есептейміз</h4>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(2)}_1 \\ z^{(2)}_2 \end{pmatrix} = \begin{pmatrix} 0.50 &amp; -0.30 \\ 0.20 &amp; 0.60 \end{pmatrix}\begin{pmatrix} 0.5037 \\ 0.5842 \end{pmatrix} + \begin{pmatrix} 0.05 \\ 0.15 \end{pmatrix} = \begin{pmatrix} 0.1266 \\ 0.6013 \end{pmatrix}"></div>
      <p>Мұнда есептеліп қойған <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> қолданылады. Осы сандар кейін <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> градиенттеріне қайта есептеусіз кіреді.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 nz2 na2 mm4 vin vz1 va1 vz2 va2" data-focus="na2">
      <div class="step-kicker">6-қадам · желінің жауабы</div>
      <h4>0.5316 және 0.6459</h4>
      <p>Бірінші шығыс 1 мақсатына жетпейді, екіншісі 0 мақсатынан едәуір асып кетеді.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 na2 gy ner mm5 vin vz1 va1 vz2 va2 ver" data-focus="ner">
      <div class="step-kicker">7-қадам · қате</div>
      <h4>Екінші шығыстың қатесі екі есеге жуық үлкен</h4>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · қай жерде қателестік</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Алғанымыз</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} = (0.5316,\; 0.6459)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Қате</span>
            <div class="math-display worked-math" data-tex="E = 0.1097 + 0.2086 = 0.3183"></div>
          </div>
        </div>
        <p class="worked-reading">Екінші шығыстың жалпы қатеге қосқан үлесі екі есеге жуық көп. Одан шығатын градиенттер де ірірек болады: бұл 3-бөлімде көрінеді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 nin gy ew1 nz1 na1 ew2 nz2 na2 ner cch vin vz1 va1 vz2 va2 ver sg1 sg2" data-focus="cch">
      <div class="step-kicker">8-қадам · кэш</div>
      <h4>Бүкіл кері өту жиналатын он үш сан</h4>
      <p>Жоғарыда сигмоиданың <span class="math-inline" data-tex="z"></span> нүктелеріндегі туындылары қосылды: олар сақталған активациялардан есептеледі. Әрі қарай желіні қайта есептемейміз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


### 5-интерактив · матрицалық түрдегі тура өту

<p>
  Дөңгелектері бар схема ненің неге әсер ететінін көрсетеді, бірақ <em>пішіндерді</em> көрсетпейді. Ал кодта бастаушылардың жиі кездесетін қатесі дәл осы өлшемдердің сәйкес келмеуі. Сондықтан сол формулалардан тағы бір рет өтеміз, енді әр матрица ұяшықтар жиыны болады.
</p>

<p>
  Жоғарыда екі қабаттың барлық матрицасы жиналған, ұяшықтар қадам сайын толады. Төменде ағымдағы қадамның амалы тұр: қызғылт жақтау қазір қай жол қай бағанға көбейтілетінін және бұған желінің қай қабырғалары қатысатынын көрсетеді. Саны бар кез келген ұяшықты басыңыз, оның есебі шығады.
</p>

<div class="stage" id="stageMfw" tabindex="0">
  <div class="stage-figure">
<svg class="mg mx" id="mfw" viewBox="0 0 760 416" role="img" aria-label="Матрицалық түрдегі тура өту: жоғарыда екі қабаттың барлық матрицасы, төменде ағымдағы қадамның амалы"><defs><marker id="mxarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker></defs><text x="14" y="62" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">1-қабат</text><text x="14" y="140" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">2-қабат</text><text x="127" y="62.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="255" y="62.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><line x1="323" y1="58" x2="341" y2="58" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="407" y1="58" x2="425" y2="58" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><text x="127" y="140.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="255" y="140.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><line x1="323" y1="136" x2="341" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="407" y1="136" x2="425" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><path d="M 458.0 82 V 86 H 90.0 V 94" fill="none" stroke="#BDB6A9" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="491" y1="136" x2="511" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="577" y1="136" x2="607" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><foreignObject x="50" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf x^{(0)}"></div></foreignObject><foreignObject x="124" y="14" width="136" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(1)}"></div></foreignObject><foreignObject x="250" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(1)}"></div></foreignObject><foreignObject x="334" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(1)}"></div></foreignObject><foreignObject x="418" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="50" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="124" y="92" width="136" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="250" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(2)}"></div></foreignObject><foreignObject x="334" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(2)}"></div></foreignObject><foreignObject x="418" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)}"></div></foreignObject><foreignObject x="504" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf y"></div></foreignObject><foreignObject x="600" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="E"></div></foreignObject><g data-key="dat"><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="62" y="36" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="90" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="62" y="58" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="90" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="136" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="192" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="136" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="192" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><g class="mx-c" data-c="b1.0" role="button" tabindex="0" aria-label="b1.0"><rect x="262" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.10</text></g><g class="mx-c" data-c="b1.1" role="button" tabindex="0" aria-label="b1.1"><rect x="262" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.10</text></g><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="136" y="114" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="192" y="114" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="136" y="136" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="192" y="136" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="b2.0" role="button" tabindex="0" aria-label="b2.0"><rect x="262" y="114" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.05</text></g><g class="mx-c" data-c="b2.1" role="button" tabindex="0" aria-label="b2.1"><rect x="262" y="136" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="y.0" role="button" tabindex="0" aria-label="y.0"><rect x="516" y="114" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="544" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">1</text></g><g class="mx-c" data-c="y.1" role="button" tabindex="0" aria-label="y.1"><rect x="516" y="136" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="544" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0</text></g></g><g data-key="e1" data-only="1"><rect x="346" y="36" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="346" y="58" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f1" data-only="1"><g class="mx-c" data-c="z1.0" role="button" tabindex="0" aria-label="z1.0"><rect x="346" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.0150</text></g><g class="mx-c" data-c="z1.1" role="button" tabindex="0" aria-label="z1.1"><rect x="346" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.3400</text></g></g><g data-key="e2" data-only="1"><rect x="430" y="36" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="430" y="58" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="62" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="62" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f2" data-only="1"><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="430" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="430" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="62" y="114" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="90" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="62" y="136" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="90" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g></g><g data-key="e3" data-only="1"><rect x="346" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="346" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f3" data-only="1"><g class="mx-c" data-c="z2.0" role="button" tabindex="0" aria-label="z2.0"><rect x="346" y="114" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.1266</text></g><g class="mx-c" data-c="z2.1" role="button" tabindex="0" aria-label="z2.1"><rect x="346" y="136" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.6013</text></g></g><g data-key="e4" data-only="1"><rect x="430" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="430" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f4" data-only="1"><g class="mx-c" data-c="h2.0" role="button" tabindex="0" aria-label="h2.0"><rect x="430" y="114" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5316</text></g><g class="mx-c" data-c="h2.1" role="button" tabindex="0" aria-label="h2.1"><rect x="430" y="136" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.6459</text></g></g><g data-key="e5" data-only="1"><rect x="612" y="125" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f5" data-only="1"><g class="mx-c" data-c="E" role="button" tabindex="0" aria-label="E"><rect x="612" y="125" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="640" y="140.32" font-size="12" font-weight="600" text-anchor="middle" fill="#4C8316">0.3183</text></g></g><line x1="14" y1="176" x2="746" y2="176" stroke="#E5E1D8" stroke-width="1.2"/><g data-key="b1" data-only="1"><text x="30" y="200" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">Салмақтар матрицасын қалай оқу керек</text><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="150" y="234" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="183" y="257.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="216" y="234" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="249" y="257.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="150" y="270" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="183" y="293.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="216" y="270" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="249" y="293.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><foreignObject x="150" y="209" width="66" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="x_{1}\text{-ден}"></div></foreignObject><foreignObject x="216" y="209" width="66" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="x_{2}\text{-ден}"></div></foreignObject><foreignObject x="82" y="240" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end;text-align:right" data-tex="z_{1}\text{-ге}"></div></foreignObject><foreignObject x="82" y="276" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end;text-align:right" data-tex="z_{2}\text{-ге}"></div></foreignObject><rect class="mx-flash" style="--d:0.3s;--t:1.9s" x="148" y="232" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.3s;--t:1.9s" x="148" y="268" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:4.3s;--t:1.9s" x="148" y="232" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:6.3s;--t:1.9s" x="214" y="232" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><line x1="485" y1="236" x2="635" y2="236" stroke="#BDB6A9" stroke-width="1.5"/><line x1="485" y1="304" x2="635" y2="236" stroke="#BDB6A9" stroke-width="1.5"/><line x1="485" y1="236" x2="635" y2="304" stroke="#BDB6A9" stroke-width="1.5"/><line x1="485" y1="304" x2="635" y2="304" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:0.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:0.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:4.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:4.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:6.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:6.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><text x="530" y="240" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">0.15</text><text x="530" y="287.6" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">−0.20</text><text x="530" y="260.4" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">0.40</text><text x="530" y="308" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">0.30</text><circle cx="470" cy="236" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="455" y="223" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_1"></div></foreignObject><circle cx="470" cy="304" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="455" y="291" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_2"></div></foreignObject><circle cx="650" cy="236" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="635" y="223" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="650" cy="304" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="635" y="291" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject><text x="380" y="352" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Матрицаның жолы бір түйінге кіретін барлық қабырға. Бағаны бір кірістен шығатын барлық қабырға.</text></g><g data-key="b2" data-only="1"><foreignObject x="66" y="179" width="152" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(1)}"></div></foreignObject><foreignObject x="216" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf x^{(0)}"></div></foreignObject><foreignObject x="324" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(1)}"></div></foreignObject><foreignObject x="434" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(1)}"></div></foreignObject><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="76" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="142" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="76" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="142" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="226" y="208" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="259" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="226" y="244" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="259" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g><g class="mx-c" data-c="b1.0" role="button" tabindex="0" aria-label="b1.0"><rect x="334" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.10</text></g><g class="mx-c" data-c="b1.1" role="button" tabindex="0" aria-label="b1.1"><rect x="334" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.10</text></g><text x="313" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><text x="422" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.7s"><g class="mx-c" data-c="z1.0" role="button" tabindex="0" aria-label="z1.0"><rect x="444" y="208" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="231.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.0150</text></g></g><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="74" y="206" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="332" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="442" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:4.1s"><g class="mx-c" data-c="z1.1" role="button" tabindex="0" aria-label="z1.1"><rect x="444" y="244" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="267.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.3400</text></g></g><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="74" y="242" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="332" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="442" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="142" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="259" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="367" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="477" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="14" y="322" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">1-жол</text><g class="mx-a" style="--d:0.5s"><text x="109" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.075</text></g><g class="mx-a" style="--d:0.9s"><text x="175" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.160</text></g><g class="mx-a" style="--d:1.3s"><text x="367" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.100</text></g><g class="mx-a" style="--d:1.7s"><text x="477" y="322" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.0150</text></g><text x="14" y="347" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">2-жол</text><g class="mx-a" style="--d:2.9s"><text x="109" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.200</text></g><g class="mx-a" style="--d:3.3s"><text x="175" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.240</text></g><g class="mx-a" style="--d:3.7s"><text x="367" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.100</text></g><g class="mx-a" style="--d:4.1s"><text x="477" y="347" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.3400</text></g><line x1="601" y1="226" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="226" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="226" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="278" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="226" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="278" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><circle cx="586" cy="226" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="571" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_1"></div></foreignObject><circle cx="586" cy="278" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="571" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_2"></div></foreignObject><circle cx="722" cy="226" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="722" cy="278" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject></g><g data-key="b3" data-only="1"><foreignObject x="28" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(1)}"></div></foreignObject><foreignObject x="624" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><g class="mx-c" data-c="z1.0" role="button" tabindex="0" aria-label="z1.0"><rect x="40" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.0150</text></g><g class="mx-c" data-c="z1.1" role="button" tabindex="0" aria-label="z1.1"><rect x="40" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.3400</text></g><line x1="176" y1="344" x2="556" y2="344" stroke="#5E5850" stroke-width="1.3"/><line x1="366" y1="190" x2="366" y2="344" stroke="#D8D4C8" stroke-width="1.2"/><line x1="176" y1="267" x2="556" y2="267" stroke="#EDEAE2" stroke-width="1.1"/><text x="170" y="271" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0.5</text><text x="170" y="198" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">1</text><text x="170" y="347" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0</text><polyline points="176.0,336.7 179.8,336.3 183.6,335.8 187.4,335.3 191.2,334.8 195.0,334.3 198.8,333.7 202.6,333.2 206.4,332.5 210.2,331.9 214.0,331.2 217.8,330.5 221.6,329.7 225.4,328.9 229.2,328.1 233.0,327.2 236.8,326.3 240.6,325.3 244.4,324.3 248.2,323.3 252.0,322.2 255.8,321.0 259.6,319.8 263.4,318.6 267.2,317.3 271.0,315.9 274.8,314.5 278.6,313.0 282.4,311.5 286.2,310.0 290.0,308.4 293.8,306.7 297.6,305.0 301.4,303.2 305.2,301.4 309.0,299.5 312.8,297.6 316.6,295.6 320.4,293.6 324.2,291.5 328.0,289.4 331.8,287.3 335.6,285.1 339.4,282.9 343.2,280.7 347.0,278.5 350.8,276.2 354.6,273.9 358.4,271.6 362.2,269.3 366.0,267.0 369.8,264.7 373.6,262.4 377.4,260.1 381.2,257.8 385.0,255.5 388.8,253.3 392.6,251.1 396.4,248.9 400.2,246.7 404.0,244.6 407.8,242.5 411.6,240.4 415.4,238.4 419.2,236.4 423.0,234.5 426.8,232.6 430.6,230.8 434.4,229.0 438.2,227.3 442.0,225.6 445.8,224.0 449.6,222.5 453.4,221.0 457.2,219.5 461.0,218.1 464.8,216.7 468.6,215.4 472.4,214.2 476.2,213.0 480.0,211.8 483.8,210.7 487.6,209.7 491.4,208.7 495.2,207.7 499.0,206.8 502.8,205.9 506.6,205.1 510.4,204.3 514.2,203.5 518.0,202.8 521.8,202.1 525.6,201.5 529.4,200.8 533.2,200.3 537.0,199.7 540.8,199.2 544.6,198.7 548.4,198.2 552.2,197.7 556.0,197.3" fill="none" stroke="#73B222" stroke-width="2.2"/><line x1="112" y1="262" x2="144" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="562" y1="262" x2="630" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><foreignObject x="111" y="235" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma"></div></foreignObject><rect class="mx-flash" style="--d:0.3s;--t:2s" x="38" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:0.6s"><line x1="366.95" y1="344" x2="366.95" y2="266.423" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="366.95" y1="266.423" x2="556" y2="266.423" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="367.0" cy="266.4" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:0.6s"><foreignObject x="353.95" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{1}"></div></foreignObject></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="636" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g></g><rect class="mx-flash" style="--d:1.2s;--t:1.1s" x="634" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.4s;--t:2s" x="38" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:2.7s"><line x1="387.533" y1="344" x2="387.533" y2="254.035" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="387.533" y1="254.035" x2="556" y2="254.035" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="387.5" cy="254.0" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:2.7s"><foreignObject x="374.533" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{2}"></div></foreignObject></g><g class="mx-a" style="--d:3.4s"><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="636" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g></g><rect class="mx-flash" style="--d:3.3s;--t:1.1s" x="634" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="73" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="669" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="370" y="384" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Әр ұяшық сигмоидадан жеке өтеді, сондықтан пішін өзгермейді.</text></g><g data-key="b4" data-only="1"><foreignObject x="66" y="179" width="152" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="216" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="324" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(2)}"></div></foreignObject><foreignObject x="434" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(2)}"></div></foreignObject><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="76" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="142" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="76" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="142" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="226" y="208" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="259" y="231.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="226" y="244" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="259" y="267.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><g class="mx-c" data-c="b2.0" role="button" tabindex="0" aria-label="b2.0"><rect x="334" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.05</text></g><g class="mx-c" data-c="b2.1" role="button" tabindex="0" aria-label="b2.1"><rect x="334" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><text x="313" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><text x="422" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.7s"><g class="mx-c" data-c="z2.0" role="button" tabindex="0" aria-label="z2.0"><rect x="444" y="208" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="231.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1266</text></g></g><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="74" y="206" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="332" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="442" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:4.1s"><g class="mx-c" data-c="z2.1" role="button" tabindex="0" aria-label="z2.1"><rect x="444" y="244" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="267.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6013</text></g></g><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="74" y="242" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="332" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="442" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="142" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="259" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="367" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="477" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="14" y="322" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">1-жол</text><g class="mx-a" style="--d:0.5s"><text x="109" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.2519</text></g><g class="mx-a" style="--d:0.9s"><text x="175" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.1753</text></g><g class="mx-a" style="--d:1.3s"><text x="367" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.0500</text></g><g class="mx-a" style="--d:1.7s"><text x="477" y="322" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.1266</text></g><text x="14" y="347" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">2-жол</text><g class="mx-a" style="--d:2.9s"><text x="109" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.1007</text></g><g class="mx-a" style="--d:3.3s"><text x="175" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.3505</text></g><g class="mx-a" style="--d:3.7s"><text x="367" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.1500</text></g><g class="mx-a" style="--d:4.1s"><text x="477" y="347" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.6013</text></g><line x1="601" y1="226" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="226" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="226" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="278" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="226" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="278" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><circle cx="586" cy="226" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="571" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_1"></div></foreignObject><circle cx="586" cy="278" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="571" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_2"></div></foreignObject><circle cx="722" cy="226" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="722" cy="278" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject></g><g data-key="b5" data-only="1"><foreignObject x="28" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(2)}"></div></foreignObject><foreignObject x="624" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)}"></div></foreignObject><g class="mx-c" data-c="z2.0" role="button" tabindex="0" aria-label="z2.0"><rect x="40" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1266</text></g><g class="mx-c" data-c="z2.1" role="button" tabindex="0" aria-label="z2.1"><rect x="40" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6013</text></g><line x1="176" y1="344" x2="556" y2="344" stroke="#5E5850" stroke-width="1.3"/><line x1="366" y1="190" x2="366" y2="344" stroke="#D8D4C8" stroke-width="1.2"/><line x1="176" y1="267" x2="556" y2="267" stroke="#EDEAE2" stroke-width="1.1"/><text x="170" y="271" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0.5</text><text x="170" y="198" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">1</text><text x="170" y="347" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0</text><polyline points="176.0,336.7 179.8,336.3 183.6,335.8 187.4,335.3 191.2,334.8 195.0,334.3 198.8,333.7 202.6,333.2 206.4,332.5 210.2,331.9 214.0,331.2 217.8,330.5 221.6,329.7 225.4,328.9 229.2,328.1 233.0,327.2 236.8,326.3 240.6,325.3 244.4,324.3 248.2,323.3 252.0,322.2 255.8,321.0 259.6,319.8 263.4,318.6 267.2,317.3 271.0,315.9 274.8,314.5 278.6,313.0 282.4,311.5 286.2,310.0 290.0,308.4 293.8,306.7 297.6,305.0 301.4,303.2 305.2,301.4 309.0,299.5 312.8,297.6 316.6,295.6 320.4,293.6 324.2,291.5 328.0,289.4 331.8,287.3 335.6,285.1 339.4,282.9 343.2,280.7 347.0,278.5 350.8,276.2 354.6,273.9 358.4,271.6 362.2,269.3 366.0,267.0 369.8,264.7 373.6,262.4 377.4,260.1 381.2,257.8 385.0,255.5 388.8,253.3 392.6,251.1 396.4,248.9 400.2,246.7 404.0,244.6 407.8,242.5 411.6,240.4 415.4,238.4 419.2,236.4 423.0,234.5 426.8,232.6 430.6,230.8 434.4,229.0 438.2,227.3 442.0,225.6 445.8,224.0 449.6,222.5 453.4,221.0 457.2,219.5 461.0,218.1 464.8,216.7 468.6,215.4 472.4,214.2 476.2,213.0 480.0,211.8 483.8,210.7 487.6,209.7 491.4,208.7 495.2,207.7 499.0,206.8 502.8,205.9 506.6,205.1 510.4,204.3 514.2,203.5 518.0,202.8 521.8,202.1 525.6,201.5 529.4,200.8 533.2,200.3 537.0,199.7 540.8,199.2 544.6,198.7 548.4,198.2 552.2,197.7 556.0,197.3" fill="none" stroke="#73B222" stroke-width="2.2"/><line x1="112" y1="262" x2="144" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="562" y1="262" x2="630" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><foreignObject x="111" y="235" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma"></div></foreignObject><rect class="mx-flash" style="--d:0.3s;--t:2s" x="38" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:0.6s"><line x1="374.019" y1="344" x2="374.019" y2="262.132" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="374.019" y1="262.132" x2="556" y2="262.132" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="374.0" cy="262.1" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:0.6s"><foreignObject x="361.019" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{1}"></div></foreignObject></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="h2.0" role="button" tabindex="0" aria-label="h2.0"><rect x="636" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5316</text></g></g><rect class="mx-flash" style="--d:1.2s;--t:1.1s" x="634" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.4s;--t:2s" x="38" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:2.7s"><line x1="404.08" y1="344" x2="404.08" y2="244.524" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="404.08" y1="244.524" x2="556" y2="244.524" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="404.1" cy="244.5" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:2.7s"><foreignObject x="391.08" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{2}"></div></foreignObject></g><g class="mx-a" style="--d:3.4s"><g class="mx-c" data-c="h2.1" role="button" tabindex="0" aria-label="h2.1"><rect x="636" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6459</text></g></g><rect class="mx-flash" style="--d:3.3s;--t:1.1s" x="634" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="73" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="669" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="370" y="384" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Әр ұяшық сигмоидадан жеке өтеді, сондықтан пішін өзгермейді.</text></g><g data-key="b6" data-only="1"><foreignObject x="4" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)}"></div></foreignObject><foreignObject x="104" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf y"></div></foreignObject><foreignObject x="204" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)} - \mathbf y"></div></foreignObject><foreignObject x="342" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\tfrac12(\cdot)^2"></div></foreignObject><g class="mx-c" data-c="h2.0" role="button" tabindex="0" aria-label="h2.0"><rect x="26" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="59" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5316</text></g><g class="mx-c" data-c="h2.1" role="button" tabindex="0" aria-label="h2.1"><rect x="26" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="59" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6459</text></g><g class="mx-c" data-c="y.0" role="button" tabindex="0" aria-label="y.0"><rect x="126" y="226" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="159" y="249.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">1</text></g><g class="mx-c" data-c="y.1" role="button" tabindex="0" aria-label="y.1"><rect x="126" y="262" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="159" y="285.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">0</text></g><text x="109" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">−</text><text x="209" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:0.4s"><g class="mx-c" data-c="d.0" role="button" tabindex="0" aria-label="d.0"><rect x="226" y="226" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="259" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.4684</text></g><g class="mx-c" data-c="d.1" role="button" tabindex="0" aria-label="d.1"><rect x="226" y="262" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="259" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.6459</text></g></g><g class="mx-a" style="--d:1.1s"><line x1="300" y1="262" x2="356" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="e.0" role="button" tabindex="0" aria-label="e.0"><rect x="364" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1097</text></g><g class="mx-c" data-c="e.1" role="button" tabindex="0" aria-label="e.1"><rect x="364" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2086</text></g></g><g class="mx-a" style="--d:2.1s"><line x1="438" y1="262" x2="492" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/></g><g class="mx-merge" style="--dx:143px;--dy:18px;--d:2.1s;--t:0.8s"><rect x="364" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1097</text></g><g class="mx-merge" style="--dx:143px;--dy:-18px;--d:2.1s;--t:0.8s"><rect x="364" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2086</text></g><g class="mx-a" style="--d:2.8s"><g class="mx-c" data-c="E" role="button" tabindex="0" aria-label="E"><rect x="500" y="238" width="80" height="48" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="540" y="268.12" font-size="17" font-weight="600" text-anchor="middle" fill="#4C8316">0.3183</text></g></g><foreignObject x="510" y="195" width="60" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="E"></div></foreignObject><text x="59" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="159" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="259" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="397" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><g class="mx-a" style="--d:3s"><text x="540" y="315" font-size="12.5" fill="#4C8316" text-anchor="middle" font-weight="700">бір сан</text></g></g><g data-key="b7" data-only="1"><text x="30" y="202" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">4 кірісі, 3 шығысы бар қабатқа да сол ережелер</text><rect x="90" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="112" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="134" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="156" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="90" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="112" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="134" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="156" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="90" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="112" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="134" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="156" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="240" y="240" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="240" y="262" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="240" y="284" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="240" y="306" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="340" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="340" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="340" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><g class="mx-a" style="--d:0.6s"><rect x="440" y="240" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="440" y="262" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="440" y="284" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/></g><g class="mx-a" style="--d:1s"><rect x="560" y="240" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="560" y="262" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="560" y="284" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/></g><text x="204" y="280.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="299" y="280.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><text x="399" y="280.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:0.9s"><line x1="474" y1="273" x2="548" y2="273" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/></g><g class="mx-a" style="--d:0.9s"><foreignObject x="495" y="246" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma"></div></foreignObject></g><foreignObject x="84" y="210" width="100" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 4]"></div></foreignObject><foreignObject x="216" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[4 \times 1]"></div></foreignObject><foreignObject x="316" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 1]"></div></foreignObject><foreignObject x="416" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 1]"></div></foreignObject><foreignObject x="536" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 1]"></div></foreignObject><rect class="mx-flash" style="--d:0.2s;--t:1.1s" x="88" y="238" width="92" height="70" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:1.1s" x="238" y="238" width="26" height="92" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><line x1="90" y1="318" x2="178" y2="318" stroke="#D83BB9" stroke-width="2.2"/><text x="134" y="334" font-size="12.5" fill="#A02A88" text-anchor="middle" font-weight="700">ені 4</text><line x1="270" y1="240" x2="270" y2="328" stroke="#D83BB9" stroke-width="2.2"/><text x="276" y="342" font-size="12.5" fill="#A02A88" text-anchor="middle" font-weight="700">биіктігі 4</text></g><text x="14" y="408" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">көк: кіріс пен мақсат · сары: параметрлер · жасыл: модель есептеген · қызғылт жақтау: қазір қатысатыны</text></svg>
<div class="mx-why" aria-live="polite"><span class="mx-why-hint">Саны бар ұяшықты басыңыз: оның есебі осында шығады.</span></div>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="dat e1 e2 e3 e4 e5 b1" data-focus="dat">
      <div class="step-kicker">1-қадам · бастапқы матрицалар</div>
      <h4>Алты матрица: кіріс, мақсат және екі қабаттың параметрлері</h4>
      <p><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> матрицасының <span class="math-inline" data-tex="i"></span> нөмірлі жолы келесі қабаттың <span class="math-inline" data-tex="i"></span> нөмірлі түйініне апаратын салмақтарды, <span class="math-inline" data-tex="j"></span> нөмірлі бағаны <span class="math-inline" data-tex="j"></span> нөмірлі кірістен шығатын салмақтарды жинайды. Қосқыштар мен активациялардың ұяшықтары әзірге бос, оларды бір-бірлеп толтырамыз.</p>
      <p>Матрицаларды көбейту скаляр көбейтінділерге келіп тіреледі. Нәтиженің <span class="math-inline" data-tex="i"></span> нөмірлі ұяшығы <span class="math-inline" data-tex="i"></span> нөмірлі жолдың бүкіл векторға көбейтіндісіне тең:</p>
      <div class="math-display" data-tex="\left(\mathbf W^{(1)} \mathbf x^{(0)}\right)_i = \sum_{j} W^{(1)}_{ij}\, x^{(0)}_j"></div>
    </div>
    <div class="step-panel" data-on="dat f1 e2 e3 e4 e5 b2" data-focus="f1">
      <div class="step-kicker">2-қадам · бірінші қабаттың қосқышы</div>
      <h4>Екі жол, екі скаляр көбейтінді</h4>
      <p>Пішіндер былай үйлеседі: <span class="math-inline" data-tex="(2\times 2) \cdot  (2\times 1)"></span> нәтижесінде <span class="math-inline" data-tex="(2\times 1)"></span> шығады, ортадағы екілік жоғалады. Ығысу әр компонентке жеке қосылып, әр жолдың үшінші қосылғышы болады.</p>
      <div class="worked-example">
        <div class="worked-label">Жол-жолымен ашамыз</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> = (0.15, −0.20; 0.40, 0.30), <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> = (0.5, 0.8), <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> = (0.10, −0.10)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.15\cdot 0.5 + (-0.20)\cdot 0.8 + 0.10 \\ = 0.075 - 0.160 + 0.100 = 0.0150 \end{gathered}"></div>
            <div class="worked-trace-note">кірістердің үлестері бірін-бірі дерлік жойды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.40\cdot 0.5 + 0.30\cdot 0.8 + (-0.10) \\ = 0.200 + 0.240 - 0.100 = 0.3400 \end{gathered}"></div>
            <div class="worked-trace-note">мұнда екі кіріс те бір жаққа тартады</div>
          </div>
        </div>
        <p class="worked-reading">Бірінші жасырын түйінге нөлге жуық сан келді, сондықтан оның активациясы 0.5-ке жуық болады: сигмоида нөлде ортасынан өтеді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 f2 e3 e4 e5 b3" data-focus="f2">
      <div class="step-kicker">3-қадам · активация</div>
      <h4>Сигмоида: әр ұяшыққа бір сан</h4>
      <p>Функция әр ұяшыққа жеке қолданылады, сондықтан пішін өзгермейді.</p>
      <div class="math-display" data-tex="h^{(1)}_1 = \frac{1}{1 + e^{-0.0150}} = 0.5037, \qquad h^{(1)}_2 = \frac{1}{1 + e^{-0.3400}} = 0.5842"></div>
      <p>Нөлдің маңында сигмоида дерлік сызықтық, көлбеулігі ¼: 0.0150 кірісі шығысты ортасынан шамамен 0.0037-ге, яғни кірістің төрттен біріне жылжытты.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 e4 e5 b4" data-focus="f3">
      <div class="step-kicker">4-қадам · екінші қабаттың қосқышы</div>
      <h4>Сол блок, тек кірісі басқа</h4>
      <p>Скаляр көбейтінділерге <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> орнына <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> кіреді. Жолдары дәл солай құрылған, сондықтан терең желі бір блоктың қайталануы болып шығады.</p>
      <div class="worked-example">
        <div class="worked-label">Жол-жолымен ашамыз</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\mathbf W^{(2)}"></span> = (0.50, −0.30; 0.20, 0.60), <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> = (0.5037, 0.5842), <span class="math-inline" data-tex="\mathbf b^{(2)}"></span> = (0.05, 0.15)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(2)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.50\cdot 0.5037 + (-0.30)\cdot 0.5842 + 0.05 \\ = 0.2519 - 0.1753 + 0.0500 = 0.1266 \end{gathered}"></div>
            <div class="worked-trace-note">екінші жасырын түйін біріншісіне қарсы жұмыс істейді</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(2)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.20\cdot 0.5037 + 0.60\cdot 0.5842 + 0.15 \\ = 0.1008 + 0.3505 + 0.1500 = 0.6013 \end{gathered}"></div>
            <div class="worked-trace-note">екі түйін мен ығысу қосылады</div>
          </div>
        </div>
        <p class="worked-reading">Үлестердің қосылуын немесе жойылуын матрица жолдарындағы таңбалар шешеді. Екінші шығыста барлық үлес қосылды, сондықтан ол нөлден алысырақ.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 e5 b5" data-focus="f4">
      <div class="step-kicker">5-қадам · желінің шығысы</div>
      <h4>0.5316 және 0.6459</h4>
      <div class="math-display" data-tex="h^{(2)}_1 = \frac{1}{1 + e^{-0.1266}} = 0.5316, \qquad h^{(2)}_2 = \frac{1}{1 + e^{-0.6013}} = 0.6459"></div>
      <p>Бірінші шығыс бір, екіншісі нөл болуы керек еді. Ауытқулар әр жаққа бағытталған: −0.4684 және +0.6459. Кері өту осы екі айырмадан басталады.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b6" data-focus="f5">
      <div class="step-kicker">6-қадам · қате</div>
      <h4>Өлшемділік скалярға дейін түсетін жалғыз жер</h4>
      <p><span class="math-inline" data-tex="\mathbf h^{(2)} - \mathbf y"></span> айырмасы әлі де <span class="math-inline" data-tex="(2\times 1)"></span> бағаны, бірақ норма квадратының жартысы оны бір санға айналдырады.</p>
      <div class="math-display" data-tex="E = \tfrac{1}{2}\left(0.5316 - 1\right)^{2} + \tfrac{1}{2}\left(0.6459 - 0\right)^{2} = \tfrac{1}{2}(0.4684)^{2} + \tfrac{1}{2}(0.6459)^{2}"></div>
      <div class="math-display" data-tex="E = 0.1097 + 0.2086 = 0.3183"></div>
      <p>Екінші шығыстың үлесі екі есеге жуық көп, одан шығатын градиенттер де ірірек болады.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b7" data-focus="">
      <div class="step-kicker">7-қадам · пішіндер ережесі</div>
      <h4>Өлшемдер туралы не есте сақтау керек</h4>
      <div class="worked-example">
        <div class="worked-label">Пішіндерді тексеру · m кірісі, n шығысы бар қабат</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Міндетті үш сәйкестік</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">көбейту</div>
            <div class="math-display worked-trace-math" data-tex="[n \times m]\cdot[m \times 1] = [n \times 1]"></div>
            <div class="worked-trace-note">матрицаның ені кірістің биіктігіне тең</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">ығысу</div>
            <div class="math-display worked-trace-math" data-tex="[n \times 1] + [n \times 1] = [n \times 1]"></div>
            <div class="worked-trace-note">әр компонентке жеке қосылады</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">активация</div>
            <div class="math-display worked-trace-math" data-tex="\sigma\!\left([n \times 1]\right) = [n \times 1]"></div>
            <div class="worked-trace-note">пішінге мүлде тимейді</div>
          </div>
        </div>
        <p class="worked-reading">Қабат шығысының пішінін тек оның салмақтар матрицасының биіктігі анықтайды. Өлшемдер үйлессе, код сіз ойлағанды істейтіні дерлік анық.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Батчтар туралы:</strong> нақты кодта кіріс әдетте баған емес, <span class="math-inline" data-tex="[B\times m]"></span> матрицасы болады, шағын батчтың әр мысалына бір жол сәйкес келеді, сонда формула айналық түрде жазылады: <span class="math-inline" data-tex="Z = XW + b"></span>. Математикасы сол, тек бәрі транспонирленген. Индекстер желі схемасымен сәйкес келуі үшін біз бағандарды қолданамыз.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> нейронды қосқыш пен активацияға бөліп, әр қабырғасы мен әр түйінінің өз қарапайым туындысы бар схема алдық, ал тура өту сол туындыларға керек барлық санды сақтап қалды.
</div>

---

## 3-бөлім. Соңғы қабат: әр параметрге бір тізбек

<p>
  Соңғы қабатта алты параметр бар: төрт салмақ және екі ығысу. Әрқайсысы үшін «осы параметрді жылжытсақ, <span class="math-inline" data-tex="E"></span> қаншаға өзгереді» деген сұраққа өз жауабы керек. Алтауын да қорытып, олардың бір ғана көбейткішпен ерекшеленетінін көреміз.
</p>

<p>
  Схемада әр түйін функцияны, әр қабырға салмаққа көбейтуді білдіреді. <span class="math-inline" data-tex="E"></span> қатесінен артқа жүргенде әр қадамда ағымдағы түйіннің алдыңғысы бойынша туындысын алып, оны жиналған көбейтіндіге көбейтеміз.
</p>

<div class="math-display" data-tex="\frac{\partial E}{\partial W^{(2)}_{ij}} = \underbrace{\frac{\partial E}{\partial e^{(3)}_i}}_{=\,1}\cdot\frac{\partial e^{(3)}_i}{\partial h^{(2)}_i}\cdot\frac{\partial h^{(2)}_i}{\partial z^{(2)}_i}\cdot\frac{\partial z^{(2)}_i}{\partial W^{(2)}_{ij}}"></div>

<div class="callout-blue">
  <strong>Тізбекте неге бір ғана қате бар:</strong> <span class="math-inline" data-tex="W^{(2)}_{ij}"></span> салмағы дәл бір шығысқа әсер етеді. Схемада одан екінші қатеге апаратын маршрут жоқ, сондықтан ол қате формулаға кірмейді. Бірінші қабаттың салмақтарында олай емес: онда тармақталу пайда болады.
</div>

<p>Бізге керек үш көбейткіш схеманың өзінен оқылады:</p>

<table class="shape-table">
  <tr><th>Туынды</th><th>Неге тең</th><th>Қайдан көрінеді</th></tr>
  <tr><td><span class="math-inline" data-tex="\partial e/\partial h"></span></td><td><span class="math-inline" data-tex="h - \mathbf y"></span></td><td>таңдалған шығын функциясынан</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial h/\partial z"></span></td><td><span class="math-inline" data-tex="\sigma '(z)"></span></td><td>активация элемент бойынша әсер етеді</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial z/\partial w"></span></td><td>қабырғаға кірген мән</td><td>қосқыш салмақтар бойынша сызықтық</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial z/\partial b"></span></td><td><span class="math-inline" data-tex="1"></span></td><td>ығысу көбейткішсіз кіреді</td></tr>
</table>

### 6-интерактив · айнымалылармен жазылған алты тізбек

<div class="stage" id="stageLt" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="lt" viewBox="0 0 960 600" role="img" aria-label="Желі графындағы соңғы қабаттың әр салмағы мен ығысуына арналған туындылар тізбегі">
<defs><marker id="lt-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lt-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lt-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">не іздейміз</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_1"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{1j}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_2"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{2j}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(2)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">кіріс</text><text x="192" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="300" y="128" class="cap" text-anchor="middle">активация</text><text x="462" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="570" y="128" class="cap" text-anchor="middle">активация</text><text x="716" y="128" class="cap" text-anchor="middle">қате</text><text x="880" y="128" class="cap" text-anchor="middle">нәтиже</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс: 2 сан</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>1-қабат: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>2-қабат: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығын: екі шығыс бойынша қосынды</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial \mathbf W^{(2)} = \,?"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial W^{(2)}_{ij} = h^{(1)}_j"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial b^{(2)}_i = 1"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="200" y="46" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_1 = \left(h^{(2)}_1 - y_1\right)\sigma'\!\left(z^{(2)}_1\right)"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="200" y="68" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_2 = \left(h^{(2)}_2 - y_2\right)\sigma'\!\left(z^{(2)}_2\right)"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="535" y="46" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial e^{(3)}_i = 1"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="535" y="68" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial e^{(3)}_i / \partial h^{(2)}_i = h^{(2)}_i - y_i"></div></foreignObject></g>
<g data-key="C3" data-only="1"><foreignObject x="535" y="90" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial h^{(2)}_i / \partial z^{(2)}_i = \sigma'\!\left(z^{(2)}_i\right)"></div></foreignObject></g>
<g data-key="left"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/></g>
<g data-key="map"><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#lt-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#lt-arb)"/></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="325" y1="212" x2="437" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="226.881" x2="441.911" y2="317.119" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="317.119" x2="441.911" y2="226.881" stroke="#C29E08" stroke-width="3.4"/><line x1="325" y1="332" x2="437" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="462" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="462" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out1" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="793" y="220" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="h^{(2)}_1 - y_1"></div></foreignObject><foreignObject x="464" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(2)}_1\right)"></div></foreignObject><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1"></div></foreignObject></g>
<g data-key="out2" data-only="1"><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="793" y="304" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="h^{(2)}_2 - y_2"></div></foreignObject><foreignObject x="464" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(2)}_2\right)"></div></foreignObject><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="462" y1="185.5" x2="462" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="480" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(2)}_1"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="462" y1="358.5" x2="462" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="480" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(2)}_2"></div></foreignObject></g>
<g data-key="q11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{11} = \delta^{(2)}_1\, h^{(1)}_1"></div></foreignObject></g>
<g data-key="q12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{12} = \delta^{(2)}_1\, h^{(1)}_2"></div></foreignObject></g>
<g data-key="gb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{1} = \delta^{(2)}_1"></div></foreignObject></g>
<g data-key="q21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{21} = \delta^{(2)}_2\, h^{(1)}_1"></div></foreignObject></g>
<g data-key="q22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{22} = \delta^{(2)}_2\, h^{(1)}_2"></div></foreignObject></g>
<g data-key="gb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{2} = \delta^{(2)}_2"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFFBEB" stroke="#C29E08" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8F7406;font-weight:400"><span>Қабаттың алты параметрі, алты тізбек: тек соңғы көбейткіш басқа</span></div></foreignObject></g>
<text x="40" y="590" class="legend">қызыл: кері өту мен туындылар · сары: параметрлер мен олардың сигналы · төменде дайын градиенттер жиналады</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 allw pb yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">1-қадам · не іздейміз</div>
      <h4>Бір сан емес, алты сан</h4>
      <p>Соңғы қабаттың төрт салмағы мен екі ығысуы. Әр бағанның үстінде оның жергілікті туындылары пайда болады, ал дайын градиенттер төменде жиналады: соңғы қадамда алтауы да сонда қатар тұрады.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 out1 yl11 yl12 yl21 yl22 mm1" data-focus="out1">
      <div class="step-kicker">2-қадам · 1-шығысқа ортақ бөлік</div>
      <h4>Қатеден бірінші шығыстың қосқышына дейінгі маршрут</h4>
      <p>Ол <span class="math-inline" data-tex="z^{(2)}_{1}"></span> түйініне апаратын барлық параметр үшін бірдей. Оны бір рет есептеп, дельта деп атаймыз.</p>
      <div class="math-display" data-tex="\delta^{(2)}_1 = \frac{\partial E}{\partial z^{(2)}_1} = \frac{\partial E}{\partial e^{(3)}_1}\cdot\frac{\partial e^{(3)}_1}{\partial h^{(2)}_1}\cdot\frac{\partial h^{(2)}_1}{\partial z^{(2)}_1} = 1\cdot\left(h^{(2)}_1 - y_1\right)\cdot\sigma'\!\left(z^{(2)}_1\right)"></div>
      <p>Дельта жалпы қатенің осы түйіннің қосқышына сезімталдығын көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 out1 w11 yl12 yl21 yl22 mm2" data-focus="w11">
      <div class="step-kicker">3-қадам · 1-параметр (барлығы 6)</div>
      <h4>Бірінші жасырын түйіннен бірінші шығысқа баратын салмақ</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(2)}_{11}} = \frac{\partial E}{\partial z^{(2)}_1}\cdot\frac{\partial z^{(2)}_1}{\partial W^{(2)}_{11}} = \delta^{(2)}_1\, h^{(1)}_1"></div>
      <p>Ортақ бөлікке соңғы көбейткіш қосылады: қабырғаға кірген мән.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 q12 out1 w11 w12 yl21 yl22 mm2" data-focus="w12">
      <div class="step-kicker">4-қадам · 2-параметр (барлығы 6)</div>
      <h4>Екінші жасырын түйіннен сол шығысқа баратын салмақ</h4>
      <p>Тізбектің басы сол күйінде: төмендегі екі формуланы салыстырыңыз. Тек соңы өзгерді: енді қабырғамен <span class="math-inline" data-tex="h^{(1)}_{2}"></span> келеді.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 out2 w11 w12 yl21 yl22 mm3" data-focus="out2">
      <div class="step-kicker">5-қадам · 2-шығысқа ортақ бөлік</div>
      <h4>Екінші дельта</h4>
      <p>Біріншісіне ұқсас, бірақ индексі 2: қате де, сигмоиданың туындысы алынатын нүкте де басқа. Екі шығыс түйініне екі дельта сәйкес келеді.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 out2 w11 w12 w21 yl22 mm4" data-focus="w21">
      <div class="step-kicker">6-қадам · 3-параметр (барлығы 6)</div>
      <h4>Бірінші жасырын түйіннен екінші шығысқа баратын салмақ</h4>
      <p>Дельта екінші, қабырғаның кірісі тағы да <span class="math-inline" data-tex="h^{(1)}_{1}"></span>. Салмақтың бірінші индексі дельтаны, екіншісі активацияны таңдайды.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 q22 out2 w11 w12 w21 w22 mm4" data-focus="w22">
      <div class="step-kicker">7-қадам · 4-параметр (барлығы 6)</div>
      <h4>Қабаттың соңғы салмағы</h4>
      <p>Төрт формула төменде қатар тұр, бәрінің түрі «шығыс түйінінің дельтасы × кіріс түйінінің активациясы». Жоғарғы жол бірінші шығысқа, төменгісі екіншісіне қатысты: бұл дайын 2×2 матрицасы.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 A2 q11 q12 q21 q22 gb1 gb2 out1 out2 w11 w12 w21 w22 ab1 ab2 pb mm5" data-focus="ab1 ab2 pb">
      <div class="step-kicker">8-қадам · 5 және 6-параметрлер</div>
      <h4>Ығысулар үшін көбейткіш бірге тең</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial b^{(2)}_i} = \frac{\partial E}{\partial z^{(2)}_i}\cdot\underbrace{\frac{\partial z^{(2)}_i}{\partial b^{(2)}_i}}_{=\,1} = \delta^{(2)}_i"></div>
      <p>Сондықтан ығысу градиентінің формуласында кіріс жеке көбейткіш болып тұрмайды, ал салмақ градиентінің формуласында тұрады.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 q11 q12 q21 q22 gb1 gb2 w11 w12 w21 w22 ab1 ab2 sum mm5" data-focus="sum">
      <div class="step-kicker">9-қадам · жиынтық</div>
      <h4>Алты формула түгел бір экранда</h4>
      <p>Әрқайсысында тек дельта мен активация бар: туындылар мен шығын функциясы <span class="math-inline" data-tex="\boldsymbol\delta^{(2)}"></span> ішіне кіріп кеткен. Салмақтардың төрт формуласын кестеге жинайық:</p>
      <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} \delta^{(2)}_1 h^{(1)}_1 &amp; \delta^{(2)}_1 h^{(1)}_2 \\ \delta^{(2)}_2 h^{(1)}_1 &amp; \delta^{(2)}_2 h^{(1)}_2 \end{pmatrix}"></div>
      <p>Осындай біркелкілік матрицаларға көшуге мүмкіндік береді, оны бөлімнің соңында жасаймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### 7-интерактив · сол алты тізбек сандармен

<p>
  Қадамдар алдыңғы көріністегідей: онда <span class="math-inline" data-tex="\delta^{(2)}_{1}\cdot h^{(1)}_{1}"></span> формуласы тұрған жерде мұнда оның мәні тұр.
</p>

<div class="stage" id="stageLtn" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="ltn" viewBox="0 0 960 600" role="img" aria-label="Соңғы қабаттың сол алты тізбегі, сандар қойылған">
<defs><marker id="ltn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ltn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ltn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">не іздейміз</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_1"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{1j}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_2"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{2j}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(2)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">кіріс</text><text x="192" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="300" y="128" class="cap" text-anchor="middle">активация</text><text x="462" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="570" y="128" class="cap" text-anchor="middle">активация</text><text x="716" y="128" class="cap" text-anchor="middle">қате</text><text x="880" y="128" class="cap" text-anchor="middle">нәтиже</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс: 2 сан</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>1-қабат: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>2-қабат: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығын: екі шығыс бойынша қосынды</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \left(0.5037,\; 0.5842\right)"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial W^{(2)}_{ij} = h^{(1)}_j"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial b^{(2)}_i = 1"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="200" y="46" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_1 = (-0.4684)(0.2490) = -0.1166"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="200" y="68" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_2 = (0.6459)(0.2287) = 0.1477"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="535" y="46" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial e^{(3)}_i = 1"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="535" y="68" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} - \mathbf y = \left(-0.4684,\; 0.6459\right)"></div></foreignObject></g>
<g data-key="C3" data-only="1"><foreignObject x="535" y="90" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(2)}\right) = \left(0.2490,\; 0.2287\right)"></div></foreignObject></g>
<g data-key="left"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/></g>
<g data-key="map"><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ltn-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ltn-arb)"/></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="325" y1="212" x2="437" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="226.881" x2="441.911" y2="317.119" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="317.119" x2="441.911" y2="226.881" stroke="#C29E08" stroke-width="3.4"/><line x1="325" y1="332" x2="437" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="462" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="462" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out1" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="793" y="220" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="-0.4684"></div></foreignObject><foreignObject x="464" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2490"></div></foreignObject><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.1166"></div></foreignObject></g>
<g data-key="out2" data-only="1"><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="793" y="304" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="0.6459"></div></foreignObject><foreignObject x="464" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2287"></div></foreignObject><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.1477"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0588"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0744"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0681"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0863"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="462" y1="185.5" x2="462" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="480" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.1166"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="462" y1="358.5" x2="462" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="480" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.1477"></div></foreignObject></g>
<g data-key="vh1" data-only="1"><foreignObject x="257" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5037"></div></foreignObject><foreignObject x="257" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5842"></div></foreignObject></g>
<g data-key="q11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{11} = (-0.1166)(0.5037) = -0.0588"></div></foreignObject></g>
<g data-key="q12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{12} = (-0.1166)(0.5842) = -0.0681"></div></foreignObject></g>
<g data-key="gb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{1} = -0.1166"></div></foreignObject></g>
<g data-key="q21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{21} = (0.1477)(0.5037) = 0.0744"></div></foreignObject></g>
<g data-key="q22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{22} = (0.1477)(0.5842) = 0.0863"></div></foreignObject></g>
<g data-key="gb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{2} = 0.1477"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFFBEB" stroke="#C29E08" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8F7406;font-weight:400"><span>Қабаттың алты параметрі, алты тізбек: тек соңғы көбейткіш басқа</span></div></foreignObject></g>
<text x="40" y="590" class="legend">қызыл: кері өту мен туындылар · сары: параметрлер мен олардың сигналы · төменде дайын градиенттер жиналады</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 allw pb yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">1-қадам · кэштен не аламыз</div>
      <h4>Төрт вектор керек</h4>
      <p>Бірінші қабаттың активациялары, желінің шығысы, мақсат және сигмоиданың <span class="math-inline" data-tex="\mathbf z^{(2)}"></span> нүктелеріндегі туындысы. Мұның бәрі тура өтуде есептелген.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 out1 yl11 yl12 yl21 yl22 mm1" data-focus="out1">
      <div class="step-kicker">2-қадам · бірінші шығыстың дельтасы</div>
      <h4>Минус «көтер» дегенді білдіреді</h4>
      <p>Ауытқу −0.4684-ке тең: шығыс мақсаттан төмен. Оны сигмоиданың туындысы 0.2490-ға көбейтеміз, ол максимумға жуық, сонда <span class="math-inline" data-tex="\delta^{(2)}_{1} = -0.1166"></span> шығады.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 out1 w11 yl12 yl21 yl22 mm2 vh1" data-focus="w11">
      <div class="step-kicker">3-қадам · 1-параметр (барлығы 6)</div>
      <h4>−0.0588</h4>
      <p>Градиент теріс: түсу қадамы қарама-қарсы жаққа жасалады, яғни бұл салмақ өсіп, бірінші шығыс көтеріледі.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 q12 out1 w11 w12 yl21 yl22 mm2 vh1" data-focus="w12">
      <div class="step-kicker">4-қадам · 2-параметр (барлығы 6)</div>
      <h4>−0.0681</h4>
      <p>Дельта көбейткіші сол, бірақ активация үлкенірек (0.5842, алдыңғысы 0.5037), сондықтан градиенттің модулі де үлкенірек. Активациясы үлкен түйіннен шыққан салмақтың түзетуі де үлкен.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 out2 w11 w12 yl21 yl22 mm3 vh1" data-focus="out2">
      <div class="step-kicker">5-қадам · екінші шығыстың дельтасы</div>
      <h4>Плюс «түсір» дегенді білдіреді</h4>
      <p>Мақсат нөл болғанда ауытқу 0.6459, туынды 0.2287, осыдан <span class="math-inline" data-tex="\delta^{(2)}_{2} = 0.1477"></span>. Модулі бірінші дельтадан үлкен: бұл шығыс көбірек қателесті.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 out2 w11 w12 w21 yl22 mm4 vh1" data-focus="w21">
      <div class="step-kicker">6-қадам · 3-параметр (барлығы 6)</div>
      <h4>0.0744</h4>
      <p>Оң таңбалы: салмақ азаяды.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 q22 out2 w11 w12 w21 w22 mm4 vh1" data-focus="w22">
      <div class="step-kicker">7-қадам · 4-параметр (барлығы 6)</div>
      <h4>0.0863: қабат салмақтарының ішіндегі ең үлкен градиент</h4>
      <p>Мұнда ең үлкен дельта мен ең үлкен активация түйісті.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 A2 q11 q12 q21 q22 gb1 gb2 out1 out2 w11 w12 w21 w22 ab1 ab2 pb mm5 vh1" data-focus="ab1 ab2 pb">
      <div class="step-kicker">8-қадам · 5 және 6-параметрлер</div>
      <h4>Ығысу градиенттері дельталарға тең</h4>
      <p>−0.1166 және 0.1477, қосымша көбейту жоқ. Екеуінің де модулі осы қабаттың кез келген салмақ градиентінен үлкен.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 q11 q12 q21 q22 gb1 gb2 w11 w12 w21 w22 ab1 ab2 sum mm5 vh1" data-focus="sum">
      <div class="step-kicker">9-қадам · жиынтық</div>
      <h4>Соңғы қабаттың алты саны</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix}, \qquad \frac{\partial E}{\partial \mathbf b^{(2)}} = \begin{pmatrix} -0.1166 \\ 0.1477 \end{pmatrix}"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · матрицадағы заңдылықтар</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Есептемей-ақ не көрінеді</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">жолдар</div>
            <div class="math-display worked-trace-math" data-tex="-0.0588 : -0.0681 \;=\; 0.0744 : 0.0863"></div>
            <div class="worked-trace-note">екі жол да сол бір активациялар векторына пропорционал</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">таңбалар</div>
            <div class="math-display worked-trace-math" data-tex="\mathrm{sign} = \mathrm{sign}\left(\boldsymbol\delta^{(2)}\right)"></div>
            <div class="worked-trace-note">бүкіл жолдың таңбасын шығыс түйінінің дельтасы береді</div>
          </div>
        </div>
        <p class="worked-reading">Градиенттер матрицасы екі вектордың көбейтіндісіне тең, сондықтан оның төрт саны бір-біріне тәуелді. Мұны бөлімнің соңында матрицамен жазамыз.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### Алты формула бір жазбада

<p>
  Салмақтардың төрт тізбегінде алғашқы екі көбейткіш тек шығыстың нөміріне тәуелді, салмақтың қай түйіннен шығатынына тәуелді емес. Сондықтан дельтаны тұтас вектор етіп жазуға болады:
</p>

<div class="math-display" data-tex="\boldsymbol\delta^{(2)} = \frac{\partial E}{\partial \mathbf h^{(2)}} \odot \sigma'\!\left(\mathbf z^{(2)}\right)"></div>

<div class="callout-blue">
  <strong><span class="math-inline" data-tex="\odot"></span> нені білдіреді:</strong> векторларды элемент бойынша көбейту. Формалды түрде мұнда активацияның диагональды Якоби матрицасы тұр. Сигмоида әр компонентке жеке қолданылады, сондықтан диагональдан тыс жерде нөлдер болады да, мұндай матрицаға көбейту элемент бойынша көбейтуге айналады.
</div>

<p>
  Дельта деген қабаттың көршілес қабатқа беретін жалғыз шамасы. <span class="math-inline" data-tex="\delta_i h_j"></span> түріндегі төрт формула көбейту кестесінің ұяшықтары: жол қабырғаның қайда баратынын, баған қайдан шығатынын көрсетеді. Салмақтарды белгілегенде алдымен «қайда», содан кейін «қайдан» тұруы осы сәйкестік үшін керек. Тігінен жазылған дельталар векторы мен көлденең жазылған активациялар векторы сол кестені береді:
</p>

<div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(2)}} = \boldsymbol\delta^{(2)}\left(\mathbf h^{(1)}\right)^{\!\top}, \qquad \frac{\partial E}{\partial \mathbf b^{(2)}} = \boldsymbol\delta^{(2)} \\[6pt] \begin{pmatrix} -0.1166 \\ 0.1477 \end{pmatrix}\begin{pmatrix} 0.5037 &amp; 0.5842 \end{pmatrix} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix} \end{gathered}"></div>

<p>
  Өлшемдерді тексерейік: 2×1 бағанын 1×2 жолына көбейтсек, 2×2, яғни <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> пішіні шығады. Градиенттің пішіні әрдайым параметрдің пішінімен бірдей, әйтпесе оны азайту мүмкін болмас еді.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қабаттың алты градиенті түгел екі дельтадан құрылады. Салмақтың градиенті оның шығыс түйінінің дельтасын қабырғаның кірісіне көбейткенге тең. Ығысудың градиенті дельтаның өзіне тең. Матрицалық жазбада: <span class="math-inline" data-tex="\partial E/\partial \mathbf W = \boldsymbol\delta\, \mathbf h^{\top}"></span> және <span class="math-inline" data-tex="\partial E/\partial \mathbf b = \boldsymbol\delta"></span>.
</div>

---

## 4-бөлім. Бірінші қабат: алға тармақталу, артқа қосынды

<p>
  Бірінші қабаттың параметрлерінде жаңа жағдай шығады. <span class="math-inline" data-tex="h^{(1)}_{1}"></span> активациясы бір түйінге емес, келесі қабаттың барлық түйініне барады және жалпы қатеге әрқайсысы арқылы әсер етеді. Демек, параметрден <span class="math-inline" data-tex="E"></span> қатесіне дейінгі маршрут енді бірнешеу.
</p>

<p>
  Ереже мынадай: <strong>түйіннен алға бірнеше қабырға шықса, артқа олармен үлестер келеді, сол үлестер қосылады.</strong>
</p>

<div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_j} = \sum_{k} \frac{\partial E}{\partial z^{(2)}_k}\cdot\frac{\partial z^{(2)}_k}{\partial h^{(1)}_j} = \sum_{k} \delta^{(2)}_k\, W^{(2)}_{kj}"></div>

<div class="callout-blue">
  <strong>Дельта қайдан алынды:</strong> <span class="math-inline" data-tex="\partial E/\partial z^{(2)}_{k}"></span> өрнегін 3-бөлімде есептеп қойғанбыз. Алдында өңделген қабат дайын нәтиже қалдырды, оны екінші рет есептемейді: бэкпроп сондықтан жылдам.
</div>

### 8-интерактив · айнымалылармен жазылған бірінші қабаттың алты тізбегі

<div class="stage" id="stageFb" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fb" viewBox="0 0 960 600" role="img" aria-label="Желі графында бірінші қабаттың градиенттерін қорытқандағы тармақталулар мен тармақтар қосындысы">
<defs><marker id="fb-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fb-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fb-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">не іздейміз</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="255" y="35" class="mm" text-anchor="middle">тармақталу</text>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="405" y="35" class="mm" text-anchor="middle">тармақтар қосындысы</text>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\boldsymbol\delta^{(1)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf W^{(1)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(1)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">кіріс</text><text x="192" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="300" y="128" class="cap" text-anchor="middle">активация</text><text x="462" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="570" y="128" class="cap" text-anchor="middle">активация</text><text x="716" y="128" class="cap" text-anchor="middle">қате</text><text x="880" y="128" class="cap" text-anchor="middle">нәтиже</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс: 2 сан</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>1-қабат: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>2-қабат: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығын: екі шығыс бойынша қосынды</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial \mathbf W^{(1)} = \,?"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial \mathbf b^{(1)} = \,?"></div></foreignObject></g>
<g data-key="D3" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(1)}_i / \partial W^{(1)}_{ij} = x^{(0)}_j"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="195" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_1 = \delta^{(2)}_1 W^{(2)}_{11} + \delta^{(2)}_2 W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="195" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_2 = \delta^{(2)}_1 W^{(2)}_{12} + \delta^{(2)}_2 W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="A3" data-only="1"><foreignObject x="195" y="90" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(1)}_j = \partial E / \partial h^{(1)}_j \cdot \sigma'\!\left(z^{(1)}_j\right)"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="520" y="46" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_k / \partial h^{(1)}_j = W^{(2)}_{kj}"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="715" y="46" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\boldsymbol\delta^{(2)} = \partial E / \partial \mathbf z^{(2)}"></div></foreignObject></g>
<g data-key="map"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fb-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fb-arb)"/></g>
<g data-key="yk11" data-only="1"><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{11}"></div></foreignObject></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="yk21" data-only="1"><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{21}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="yk12" data-only="1"><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{12}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="yk22" data-only="1"><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="87" y1="212" x2="167" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="228.957" x2="173.63" y2="315.043" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="315.043" x2="173.63" y2="228.957" stroke="#C29E08" stroke-width="3.4"/><line x1="87" y1="332" x2="167" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="192" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="192" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1"></div></foreignObject><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2"></div></foreignObject></g>
<g data-key="fk1" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1 W^{(2)}_{11}"></div></foreignObject><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2 W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="fk2" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1 W^{(2)}_{12}"></div></foreignObject><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2 W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="tl1" data-only="1"><line x1="273.5" y1="212" x2="220" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="194" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(1)}_1\right)"></div></foreignObject><foreignObject x="149" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(1)}_1"></div></foreignObject></g>
<g data-key="tl2" data-only="1"><line x1="273.5" y1="332" x2="220" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="194" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(1)}_2\right)"></div></foreignObject><foreignObject x="149" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(1)}_2"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="165.5" y1="212" x2="90" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{11}"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="172.528" y1="314.026" x2="82.574" y2="230.992" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{21}"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="172.528" y1="229.974" x2="82.574" y2="313.008" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{12}"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="165.5" y1="332" x2="90" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="192" y1="185.5" x2="192" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="210" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(1)}_1"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="192" y1="358.5" x2="192" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="210" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(1)}_2"></div></foreignObject></g>
<g data-key="r11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{11} = \delta^{(1)}_1 x^{(0)}_1"></div></foreignObject></g>
<g data-key="r12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{12} = \delta^{(1)}_1 x^{(0)}_2"></div></foreignObject></g>
<g data-key="rb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_1 = \delta^{(1)}_1"></div></foreignObject></g>
<g data-key="r21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{21} = \delta^{(1)}_2 x^{(0)}_1"></div></foreignObject></g>
<g data-key="r22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{22} = \delta^{(1)}_2 x^{(0)}_2"></div></foreignObject></g>
<g data-key="rb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_2 = \delta^{(1)}_2"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#9C0908;font-weight:400"><span>Бірінші қабатқа сигнал әлсіреп жетеді: тармақтар бірін-бірі ішінара жояды</span></div></foreignObject></g>
<text x="40" y="590" class="legend">қызыл: кері өту мен туындылар · сары: параметрлер мен олардың сигналы · төменде дайын градиенттер жиналады</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 D2 allw pb yk11 yk12 yk21 yk22 yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">1-қадам · не іздейміз</div>
      <h4>Тағы да алты параметр</h4>
      <p>Бірінші қабаттың төрт салмағы мен екі ығысуы. Жауаптың құрылымы бұрынғыдай, бірақ оған апаратын маршрут ұзағырақ.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm1" data-focus="fk1">
      <div class="step-kicker">2-қадам · тармақталу</div>
      <h4>Бір түйін екі шығысқа да әсер етеді</h4>
      <p><span class="math-inline" data-tex="h^{(1)}_{1}"></span> мәнін өзгертетін нәрсенің бәрі <span class="math-inline" data-tex="z^{(2)}_{1}"></span> мен <span class="math-inline" data-tex="z^{(2)}_{2}"></span> мәндерін де өзгертеді. Сызықтық түйіннің өз кірісі бойынша туындысы қабырғаның салмағына тең, сондықтан екі үлес те схемадан оқылады.</p>
      <div class="math-display" data-tex="\frac{\partial z^{(2)}_k}{\partial h^{(1)}_j} = W^{(2)}_{kj}"></div>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm2" data-focus="fk1">
      <div class="step-kicker">3-қадам · бірінші түйінге арналған қосынды</div>
      <h4>Екі тармақтың үлестерін қосамыз</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_1} = \frac{\partial E}{\partial z^{(2)}_1}\frac{\partial z^{(2)}_1}{\partial h^{(1)}_1} + \frac{\partial E}{\partial z^{(2)}_2}\frac{\partial z^{(2)}_2}{\partial h^{(1)}_1} = \delta^{(2)}_1 W^{(2)}_{11} + \delta^{(2)}_2 W^{(2)}_{21}"></div>
      <p>Қосындыға бірінші индексі әртүрлі, екінші индексі ортақ салмақтар кірді. Бұл <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> матрицасының бағаны, бөлімнің соңында транспонирлеу осыдан шығады.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 A2 out fk1 fk2 yk11 yk12 yk21 yk22 mm2" data-focus="fk2">
      <div class="step-kicker">4-қадам · екінші түйінге арналған қосынды</div>
      <h4>Екінші жасырын түйінде де дәл солай</h4>
      <p>Салмақтардың тек екінші индексі өзгереді. Екі қосынды қатар тұр, олардағы салмақтар қайталанбайтыны көрінеді.</p>
    </div>
    <div class="step-panel" data-on="map C1 A1 A2 A3 fk1 fk2 tl1 tl2 yk11 yk12 yk21 yk22 mm3" data-focus="tl1 tl2">
      <div class="step-kicker">5-қадам · бірінші қабаттың дельталары</div>
      <h4>Активациядан өтіп, бұрынғы шаманы аламыз</h4>
      <div class="math-display" data-tex="\begin{pmatrix} \delta^{(1)}_1 \\ \delta^{(1)}_2 \end{pmatrix} = \begin{pmatrix} \partial E / \partial h^{(1)}_1 \\ \partial E / \partial h^{(1)}_2 \end{pmatrix} \odot \begin{pmatrix} \sigma'\!\left(z^{(1)}_1\right) \\ \sigma'\!\left(z^{(1)}_2\right) \end{pmatrix}"></div>
      <p>Анықтамасы <span class="math-inline" data-tex="\boldsymbol\delta^{(2)}"></span> анықтамасындай, тек қабаты басқа. Әрі қарай бірінші қабат соңғы қабат сияқты есептеледі: оның дельталары бар, қалғаны 3-бөлімде болған.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 tl1 w11 w12 yk21 yk22 yl11 yl12 yl21 yl22 mm4" data-focus="w11 w12">
      <div class="step-kicker">6-қадам · 1 және 2-параметрлер</div>
      <h4>Бірінші жасырын түйінге апаратын салмақтар</h4>
      <p>Соңғы көбейткіш қабырғаға кірген мәнге тең. Бірінші қабатта бұл желінің кірісінің өзі.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 r21 r22 tl1 tl2 w11 w12 w21 w22 yl11 yl12 yl21 yl22 mm4" data-focus="w21 w22">
      <div class="step-kicker">7-қадам · 3 және 4-параметрлер</div>
      <h4>Екінші жасырын түйінге апаратын салмақтар</h4>
      <p>Екінші дельта, кірістер сол екеуі. Төрт формуланың түрі тағы да «дельта × кіріс».</p>
    </div>
    <div class="step-panel" data-on="map A3 D3 r11 r12 r21 r22 rb1 rb2 tl1 tl2 w11 w12 w21 w22 ab1 ab2 pb yl11 yl12 yl21 yl22 mm5" data-focus="ab1 ab2 pb">
      <div class="step-kicker">8-қадам · 5 және 6-параметрлер</div>
      <h4>Ығысу градиенттері тағы да дельталарға тең</h4>
      <p>Соңғы қабаттағыдай: <span class="math-inline" data-tex="\partial z/\partial b = 1"></span>.</p>
    </div>
    <div class="step-panel" data-on="map r11 r12 r21 r22 rb1 rb2 w11 w12 w21 w22 ab1 ab2 yl11 yl12 yl21 yl22 sum mm5" data-focus="sum">
      <div class="step-kicker">9-қадам · жиынтық</div>
      <h4>Желінің он екі градиенті толық қорытылды</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} \delta^{(1)}_1 x^{(0)}_1 &amp; \delta^{(1)}_1 x^{(0)}_2 \\ \delta^{(1)}_2 x^{(0)}_1 &amp; \delta^{(1)}_2 x^{(0)}_2 \end{pmatrix}"></div>
      <p>Алтауы 3-бөлімде, алтауы осында. Бірінші қабаттың соңғысынан айырмашылығы бір жолда: дельтасы қалай алынғанында.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### 9-интерактив · сол алты тізбек сандармен

<div class="stage" id="stageFbn" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fbn" viewBox="0 0 960 600" role="img" aria-label="Бірінші қабаттың сол есептеулері, сандар қойылған">
<defs><marker id="fbn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fbn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fbn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">не іздейміз</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="255" y="35" class="mm" text-anchor="middle">тармақталу</text>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="405" y="35" class="mm" text-anchor="middle">тармақтар қосындысы</text>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\boldsymbol\delta^{(1)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf W^{(1)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(1)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">кіріс</text><text x="192" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="300" y="128" class="cap" text-anchor="middle">активация</text><text x="462" y="128" class="cap" text-anchor="middle">қосқыш</text><text x="570" y="128" class="cap" text-anchor="middle">активация</text><text x="716" y="128" class="cap" text-anchor="middle">қате</text><text x="880" y="128" class="cap" text-anchor="middle">нәтиже</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс: 2 сан</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>1-қабат: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>2-қабат: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығын: екі шығыс бойынша қосынды</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)} = \left(0.5,\; 0.8\right)"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(1)}\right) = \left(0.2500,\; 0.2429\right)"></div></foreignObject></g>
<g data-key="D3" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(1)}_i / \partial W^{(1)}_{ij} = x^{(0)}_j"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="195" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_1 = -0.0583 + 0.0295 = -0.0288"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="195" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_2 = 0.0350 + 0.0886 = 0.1236"></div></foreignObject></g>
<g data-key="A3" data-only="1"><foreignObject x="195" y="90" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\boldsymbol\delta^{(1)} = \left(-0.0072,\; 0.0300\right)"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="500" y="68" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf W^{(2)} = \begin{pmatrix} 0.50 &amp; -0.30 \\ 0.20 &amp; 0.60 \end{pmatrix}"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="685" y="46" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\boldsymbol\delta^{(2)} = \left(-0.1166,\; 0.1477\right)"></div></foreignObject></g>
<g data-key="map"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fbn-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fbn-arb)"/></g>
<g data-key="yk11" data-only="1"><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{11}"></div></foreignObject></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.50"></div></foreignObject></g>
<g data-key="yk21" data-only="1"><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{21}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.20"></div></foreignObject></g>
<g data-key="yk12" data-only="1"><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{12}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="-0.30"></div></foreignObject></g>
<g data-key="yk22" data-only="1"><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.60"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="87" y1="212" x2="167" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="228.957" x2="173.63" y2="315.043" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="315.043" x2="173.63" y2="228.957" stroke="#C29E08" stroke-width="3.4"/><line x1="87" y1="332" x2="167" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="192" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="192" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.1166"></div></foreignObject><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.1477"></div></foreignObject></g>
<g data-key="fk1" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="-0.0583"></div></foreignObject><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="+0.0295"></div></foreignObject></g>
<g data-key="fk2" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="+0.0350"></div></foreignObject><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="+0.0886"></div></foreignObject></g>
<g data-key="tl1" data-only="1"><line x1="273.5" y1="212" x2="220" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="194" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2500"></div></foreignObject><foreignObject x="149" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0072"></div></foreignObject></g>
<g data-key="tl2" data-only="1"><line x1="273.5" y1="332" x2="220" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="194" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2429"></div></foreignObject><foreignObject x="149" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0300"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="165.5" y1="212" x2="90" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="-0.0036"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="172.528" y1="314.026" x2="82.574" y2="230.992" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="0.0150"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="172.528" y1="229.974" x2="82.574" y2="313.008" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="-0.0058"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="165.5" y1="332" x2="90" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="0.0240"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="192" y1="185.5" x2="192" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="210" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0072"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="192" y1="358.5" x2="192" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="210" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0300"></div></foreignObject></g>
<g data-key="vin" data-only="1"><foreignObject x="19" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5"></div></foreignObject><foreignObject x="19" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.8"></div></foreignObject></g>
<g data-key="r11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{11} = (-0.0072)(0.5) = -0.0036"></div></foreignObject></g>
<g data-key="r12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{12} = (-0.0072)(0.8) = -0.0058"></div></foreignObject></g>
<g data-key="rb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_1 = -0.0072"></div></foreignObject></g>
<g data-key="r21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{21} = (0.0300)(0.5) = 0.0150"></div></foreignObject></g>
<g data-key="r22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{22} = (0.0300)(0.8) = 0.0240"></div></foreignObject></g>
<g data-key="rb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_2 = 0.0300"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#9C0908;font-weight:400"><span>Бірінші қабатқа сигнал әлсіреп жетеді: тармақтар бірін-бірі ішінара жояды</span></div></foreignObject></g>
<text x="40" y="590" class="legend">қызыл: кері өту мен туындылар · сары: параметрлер мен олардың сигналы · төменде дайын градиенттер жиналады</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 D2 allw pb yk11 yk12 yk21 yk22 yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">1-қадам · не аламыз</div>
      <h4>Келесі қабаттың дельталары және кэш</h4>
      <p><span class="math-inline" data-tex="\boldsymbol\delta^{(2)}"></span> дельталары 3-бөлімде есептелген, кіріс пен сигмоида туындылары кэште тұр. <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> матрицасы ескі, жаңартылмаған күйінде алынады: салмақтар барлық градиент есептеліп болғаннан кейін ғана өзгереді.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm1" data-focus="fk1">
      <div class="step-kicker">2-қадам · тармақталу</div>
      <h4>Бір түйіннен шығатын екі маршрут</h4>
      <p>Бірінші шығыс активацияны жоғары, екіншісі төмен тартады. Келесі қадамда оларды қосамыз.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm2" data-focus="fk1">
      <div class="step-kicker">3-қадам · бірінші қосынды</div>
      <h4>Тармақтар бірін-бірі жояды</h4>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · тармақтар қосындысы</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Әр маршруттың үлесі</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">1-тармақ</div>
            <div class="math-display worked-trace-math" data-tex="(-0.1166)\cdot 0.50 = -0.0583"></div>
            <div class="worked-trace-note">бірінші шығыс активацияны көтеруді сұрайды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">2-тармақ</div>
            <div class="math-display worked-trace-math" data-tex="(0.1477)\cdot 0.20 = +0.0295"></div>
            <div class="worked-trace-note">екінші шығыс түсіруді сұрайды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">қосынды</div>
            <div class="math-display worked-trace-math" data-tex="-0.0583 + 0.0295 = -0.0288"></div>
            <div class="worked-trace-note">бірінші тармақтың модулі сәл үлкенірек</div>
          </div>
        </div>
        <p class="worked-reading">Бірінші қабатқа сигнал әлсіреп жетеді, өйткені шығыстардың талаптары ішінара қарама-қарсы.</p>
      </div>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 A2 out fk1 fk2 yk11 yk12 yk21 yk22 mm2" data-focus="fk2">
      <div class="step-kicker">4-қадам · екінші қосынды</div>
      <h4>Мұнда, керісінше, үлестер қосылады</h4>
      <p>0.0350 мен 0.0886 екеуі де оң, өйткені <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> матрицасының екінші бағанында таңбалар басқаша үйлескен. Қорытындысы 0.1236, бірінші қосындыдан төрт есе үлкен.</p>
    </div>
    <div class="step-panel" data-on="map C1 A1 A2 A3 fk1 fk2 tl1 tl2 yk11 yk12 yk21 yk22 mm3" data-focus="tl1 tl2">
      <div class="step-kicker">5-қадам · бірінші қабаттың дельталары</div>
      <h4>Сигмоиданың туындысы екі шаманы да төрт есе азайтады</h4>
      <p>0.2500 және 0.2429 көбейткіштері максимумға жуық, соған қарамастан сигнал төрт есе азайды: сигмоиданың туындысы 0.25-тен жоғары көтерілмейді.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 tl1 w11 w12 vin yk21 yk22 yl11 yl12 yl21 yl22 mm4" data-focus="w11 w12">
      <div class="step-kicker">6-қадам · 1 және 2-параметрлер</div>
      <h4>−0.0036 және −0.0058</h4>
      <p>Бұл екі санның қатынасы 1.6, яғни 0.8 және 0.5 кірістерінің қатынасына тең. Дельтасы ортақ, сондықтан оларды тек кіріс ажыратады.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 r21 r22 tl1 tl2 w11 w12 w21 w22 vin yl11 yl12 yl21 yl22 mm4" data-focus="w21 w22">
      <div class="step-kicker">7-қадам · 3 және 4-параметрлер</div>
      <h4>0.0150 және 0.0240</h4>
      <p>Қатынас сол 1.6, таңбасы басқа: екінші дельта оң. Градиенттер матрицасының екі жолы да сол бір кірістер векторына пропорционал.</p>
    </div>
    <div class="step-panel" data-on="map A3 D3 r11 r12 r21 r22 rb1 rb2 tl1 tl2 w11 w12 w21 w22 ab1 ab2 pb yl11 yl12 yl21 yl22 mm5" data-focus="ab1 ab2 pb">
      <div class="step-kicker">8-қадам · 5 және 6-параметрлер</div>
      <h4>−0.0072 және 0.0300</h4>
      <p>Ығысу градиенттері осы қабаттың салмақ градиенттерінен үлкен: кірістер бірден кіші болғандықтан көбейтіндіні азайтады, ал ығысудың көбейткіші бірге тең.</p>
    </div>
    <div class="step-panel" data-on="map r11 r12 r21 r22 rb1 rb2 w11 w12 w21 w22 ab1 ab2 yl11 yl12 yl21 yl22 sum mm5" data-focus="sum">
      <div class="step-kicker">9-қадам · жиынтық және қабаттарды салыстыру</div>
      <h4>Сигнал бір қабатта алты есе азайды</h4>
      <div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \\[6pt] \left\|\boldsymbol\delta^{(2)}\right\| = 0.1882 \;\to\; \left\|\boldsymbol\delta^{(1)}\right\| = 0.0309 \end{gathered}"></div>
      <p>Жоғалтудың бір бөлігі тармақтардың бірін-бірі жоюынан, бір бөлігі 0.25-тен аспайтын <span class="math-inline" data-tex="\sigma '"></span> көбейткішінен шығады. Градиенттің өшуі осылай басталады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### Транспонирлеу қайдан шығады

<p>
  Екі қосындыдағы индекстерге қараңыз. Алдыңғы қабаттың <span class="math-inline" data-tex="j"></span> нөмірлі түйініне келетін үлесті жинау үшін барлық <span class="math-inline" data-tex="k"></span> бойынша <span class="math-inline" data-tex="W^{(2)}_{kj}"></span> салмақтары, яғни <span class="math-inline" data-tex="\mathbf W"></span> матрицасының <span class="math-inline" data-tex="j"></span> нөмірлі бағаны керек. Матрицаларды көбейткенде жолдар оқылады, сондықтан матрицаны транспонирлеуге тура келеді.
</p>

<div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf h^{(\ell-1)}} = \left(\mathbf W^{(\ell)}\right)^{\!\top} \boldsymbol\delta^{(\ell)}"></div>

<div class="callout-blue">
  <strong>Транспонирлеу неге керек:</strong> алға қарай <span class="math-inline" data-tex="\mathbf W"></span> матрицасы активацияларды келесі қабаттың түйіндеріне таратады, артқа қарай сол матрица үлестерді қайта жинайды. Оны екінші бағытта оқу керек, <span class="math-inline" data-tex="\mathbf W^{\top}"></span> осыдан шығады. Жалпы айтқанда, <span class="math-inline" data-tex="\mathbf W"></span> сызықтық қабаттың якобианы.
</div>

<p>
  Әрі қарай шыққан вектор активацияның туындысына элемент бойынша көбейтіледі де, қабаттың дельтасы алынады. Бұл формула қабаттың дельтасын келесі қабаттың дельтасы арқылы өрнектейді: кері өтудің рекурсиясы осы. Градиенттер соңғы қабаттағыдай есептеледі, тек алдыңғы қабаттың активациялары орнында желінің кірісі тұрады.
</p>

<div class="math-display" data-tex="\begin{gathered} \boldsymbol\delta^{(1)} = \left(\left(\mathbf W^{(2)}\right)^{\!\top} \boldsymbol\delta^{(2)}\right) \odot \sigma'\!\left(\mathbf z^{(1)}\right) \\[4pt] \frac{\partial E}{\partial \mathbf b^{(1)}} = \boldsymbol\delta^{(1)} \end{gathered}"></div>

<div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \boldsymbol\delta^{(1)}\left(\mathbf x^{(0)}\right)^{\!\top} \\[6pt] \begin{pmatrix} -0.0072 \\ 0.0300 \end{pmatrix}\begin{pmatrix} 0.5 &amp; 0.8 \end{pmatrix} = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \end{gathered}"></div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> тереңдіктен тек тармақтар бойынша қосындылау қосылады. Қосынды есептеліп, дельтаға айналғаннан кейін қабат соңғысы сияқты өңделеді. Матрицаларда тармақтар бойынша қосынды транспонирленген салмақтар матрицасына көбейтуге тең.
</div>

---

## 5-бөлім. Матрицалармен кері өту

<p>
  Кері өту әр қабатта қайталанатын екі әрекеттен тұрады: дельтаны қайта есептеу, содан кейін оны параметрлердің градиенттеріне айналдыру. Қабаттар арасында бір ғана вектор беріледі.
</p>

### 10-интерактив · матрицалық түрдегі кері өту

<p>
  Жоғарыда тура өтуден қалғанның бәрі, оның астында кезекпен толатын градиенттер тұр. Төменде ағымдағы қадамның амалы: сыртқы көбейтіндінің әр ұяшығы өз жолы мен өз бағанының қиылысында пайда болады, ал <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> бағандары <span class="math-inline" data-tex="\left(\mathbf W^{(2)}\right)^{\!\top}"></span> жолдарына көшеді. Ұяшықтарды тура өтудегідей басуға болады. <strong>Градиенттің пішіні әрдайым параметрдің пішінімен бірдей</strong>, әйтпесе түсу қадамында оны азайту мүмкін болмас еді.
</p>

<div class="stage" id="stageMbw" tabindex="0">
  <div class="stage-figure">
<svg class="mg mx" id="mbw" viewBox="0 0 760 416" role="img" aria-label="Матрицалық түрдегі кері өту: жоғарыда кэш пен градиенттер, төменде ағымдағы қадамның амалы"><defs><marker id="mxarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker></defs><text x="14" y="62" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">кэш</text><text x="14" y="140" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">артқа</text><foreignObject x="47" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)} - \mathbf y"></div></foreignObject><foreignObject x="141" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(2)})"></div></foreignObject><foreignObject x="235" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="329" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(1)})"></div></foreignObject><foreignObject x="423" y="14" width="150" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="573" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf x^{(0)}"></div></foreignObject><foreignObject x="56" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><foreignObject x="126" y="92" width="132" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(2)}"></div></foreignObject><foreignObject x="252" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(2)}"></div></foreignObject><foreignObject x="328" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf h^{(1)}"></div></foreignObject><foreignObject x="404" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(1)}"></div></foreignObject><foreignObject x="474" y="92" width="132" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(1)}"></div></foreignObject><foreignObject x="600" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(1)}"></div></foreignObject><g data-key="dat"><g class="mx-c" data-c="d.0" role="button" tabindex="0" aria-label="d.0"><rect x="66" y="36" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#A1090A">−0.4684</text></g><g class="mx-c" data-c="d.1" role="button" tabindex="0" aria-label="d.1"><rect x="66" y="58" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#A1090A">0.6459</text></g><g class="mx-c" data-c="s2.0" role="button" tabindex="0" aria-label="s2.0"><rect x="160" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="188" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2490</text></g><g class="mx-c" data-c="s2.1" role="button" tabindex="0" aria-label="s2.1"><rect x="160" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="188" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2287</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="254" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="282" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="254" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="282" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><g class="mx-c" data-c="s1.0" role="button" tabindex="0" aria-label="s1.0"><rect x="348" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="376" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2500</text></g><g class="mx-c" data-c="s1.1" role="button" tabindex="0" aria-label="s1.1"><rect x="348" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="376" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2429</text></g><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="442" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="470" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="498" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="526" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="442" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="470" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="498" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="526" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="592" y="36" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="620" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="592" y="58" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="620" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g></g><g data-key="e1" data-only="1"><rect x="66" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="66" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f1" data-only="1"><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="66" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="66" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><g data-key="e2" data-only="1"><rect x="136" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="192" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="136" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="192" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="262" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="262" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f2" data-only="1"><g class="mx-c" data-c="gW2.0.0" role="button" tabindex="0" aria-label="gW2.0.0"><rect x="136" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="164" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0588</text></g><g class="mx-c" data-c="gW2.0.1" role="button" tabindex="0" aria-label="gW2.0.1"><rect x="192" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="220" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0681</text></g><g class="mx-c" data-c="gW2.1.0" role="button" tabindex="0" aria-label="gW2.1.0"><rect x="136" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="164" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0744</text></g><g class="mx-c" data-c="gW2.1.1" role="button" tabindex="0" aria-label="gW2.1.1"><rect x="192" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="220" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0863</text></g><g class="mx-c" data-c="gb2.0" role="button" tabindex="0" aria-label="gb2.0"><rect x="262" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="290" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="gb2.1" role="button" tabindex="0" aria-label="gb2.1"><rect x="262" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="290" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><g data-key="e3" data-only="1"><rect x="338" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="338" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f3" data-only="1"><g class="mx-c" data-c="dh1.0" role="button" tabindex="0" aria-label="dh1.0"><rect x="338" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="366" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0288</text></g><g class="mx-c" data-c="dh1.1" role="button" tabindex="0" aria-label="dh1.1"><rect x="338" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="366" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1236</text></g></g><g data-key="e4" data-only="1"><rect x="414" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="414" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f4" data-only="1"><g class="mx-c" data-c="D1.0" role="button" tabindex="0" aria-label="D1.0"><rect x="414" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="442" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="D1.1" role="button" tabindex="0" aria-label="D1.1"><rect x="414" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="442" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><g data-key="e5" data-only="1"><rect x="484" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="540" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="484" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="540" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="610" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="610" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f5" data-only="1"><g class="mx-c" data-c="gW1.0.0" role="button" tabindex="0" aria-label="gW1.0.0"><rect x="484" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="512" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0036</text></g><g class="mx-c" data-c="gW1.0.1" role="button" tabindex="0" aria-label="gW1.0.1"><rect x="540" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="568" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0058</text></g><g class="mx-c" data-c="gW1.1.0" role="button" tabindex="0" aria-label="gW1.1.0"><rect x="484" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="512" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0150</text></g><g class="mx-c" data-c="gW1.1.1" role="button" tabindex="0" aria-label="gW1.1.1"><rect x="540" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="568" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0240</text></g><g class="mx-c" data-c="gb1.0" role="button" tabindex="0" aria-label="gb1.0"><rect x="610" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="638" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="gb1.1" role="button" tabindex="0" aria-label="gb1.1"><rect x="610" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="638" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><line x1="14" y1="176" x2="746" y2="176" stroke="#E5E1D8" stroke-width="1.2"/><g data-key="b1" data-only="1"><line x1="76" y1="362" x2="660" y2="362" stroke="#5E5850" stroke-width="1.3"/><line x1="76" y1="196" x2="76" y2="362" stroke="#5E5850" stroke-width="1.3"/><line x1="76" y1="208.296" x2="660" y2="208.296" stroke="#8A8378" stroke-width="1.2" stroke-dasharray="4 3"/><text x="84" y="201.296" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">шегі 0.25</text><text x="69" y="212.296" font-size="11.5" fill="#8A8378" text-anchor="end" font-weight="400">0.25</text><text x="69" y="366" font-size="11.5" fill="#8A8378" text-anchor="end" font-weight="400">0</text><line x1="76" y1="362" x2="76" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="76" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">−3</text><line x1="173.333" y1="362" x2="173.333" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="173.333" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">−2</text><line x1="270.667" y1="362" x2="270.667" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="270.667" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">−1</text><line x1="368" y1="362" x2="368" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="368" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">0</text><line x1="465.333" y1="362" x2="465.333" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="465.333" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">1</text><line x1="562.667" y1="362" x2="562.667" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="562.667" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">2</text><line x1="660" y1="362" x2="660" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="660" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">3</text><foreignObject x="664" y="350" width="24" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z"></div></foreignObject><foreignObject x="495" y="225" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(z) = h(1-h)"></div></foreignObject><polyline points="76.0,334.2 81.8,332.7 87.7,331.1 93.5,329.4 99.4,327.6 105.2,325.7 111.0,323.8 116.9,321.7 122.7,319.6 128.6,317.4 134.4,315.1 140.2,312.7 146.1,310.2 151.9,307.7 157.8,305.0 163.6,302.2 169.4,299.4 175.3,296.5 181.1,293.4 187.0,290.3 192.8,287.2 198.6,283.9 204.5,280.6 210.3,277.2 216.2,273.8 222.0,270.3 227.8,266.8 233.7,263.3 239.5,259.7 245.4,256.2 251.2,252.6 257.0,249.1 262.9,245.7 268.7,242.2 274.6,238.9 280.4,235.7 286.2,232.5 292.1,229.5 297.9,226.6 303.8,223.9 309.6,221.3 315.4,219.0 321.3,216.8 327.1,214.9 333.0,213.2 338.8,211.7 344.6,210.5 350.5,209.5 356.3,208.8 362.2,208.4 368.0,208.3 373.8,208.4 379.7,208.8 385.5,209.5 391.4,210.5 397.2,211.7 403.0,213.2 408.9,214.9 414.7,216.8 420.6,219.0 426.4,221.3 432.2,223.9 438.1,226.6 443.9,229.5 449.8,232.5 455.6,235.7 461.4,238.9 467.3,242.2 473.1,245.7 479.0,249.1 484.8,252.6 490.6,256.2 496.5,259.7 502.3,263.3 508.2,266.8 514.0,270.3 519.8,273.8 525.7,277.2 531.5,280.6 537.4,283.9 543.2,287.2 549.0,290.3 554.9,293.4 560.7,296.5 566.6,299.4 572.4,302.2 578.2,305.0 584.1,307.7 589.9,310.2 595.8,312.7 601.6,315.1 607.4,317.4 613.3,319.6 619.1,321.7 625.0,323.8 630.8,325.7 636.6,327.6 642.5,329.4 648.3,331.1 654.2,332.7 660.0,334.2" fill="none" stroke="#C30B0A" stroke-width="2.2"/><g class="mx-a" style="--d:0.3s"><line x1="369.46" y1="213.305" x2="244" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="219" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(1)}_1"></div></foreignObject><text x="244" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2500</text><circle cx="369.5" cy="208.3" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:0.75s"><line x1="380.324" y1="213.911" x2="340" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="315" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(2)}_1"></div></foreignObject><text x="340" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2490</text><circle cx="380.3" cy="208.9" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:1.2s"><line x1="401.093" y1="217.654" x2="436" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="411" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(1)}_2"></div></foreignObject><text x="436" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2429</text><circle cx="401.1" cy="212.7" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:1.65s"><line x1="426.523" y1="226.392" x2="532" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="507" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(2)}_2"></div></foreignObject><text x="532" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2287</text><circle cx="426.5" cy="221.4" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g></g><g data-key="b2" data-only="1"><foreignObject x="121" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)} - \mathbf y"></div></foreignObject><foreignObject x="269" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(2)})"></div></foreignObject><foreignObject x="417" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><g class="mx-c" data-c="d.0" role="button" tabindex="0" aria-label="d.0"><rect x="170" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.4684</text></g><g class="mx-c" data-c="d.1" role="button" tabindex="0" aria-label="d.1"><rect x="170" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.6459</text></g><g class="mx-c" data-c="s2.0" role="button" tabindex="0" aria-label="s2.0"><rect x="318" y="232" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2490</text></g><g class="mx-c" data-c="s2.1" role="button" tabindex="0" aria-label="s2.1"><rect x="318" y="270" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2287</text></g><foreignObject x="260" y="250" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\odot"></div></foreignObject><text x="428" y="276.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.2s"><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="466" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="168" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="316" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.1s;--t:1s" x="464" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:3.2s"><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="466" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="168" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="316" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:3.1s;--t:1s" x="464" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="206" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="354" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="502" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text></g><g data-key="b3" data-only="1"><foreignObject x="118" y="261" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end;text-align:right" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><foreignObject x="428" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-start;text-align:left" data-tex="\left(\mathbf h^{(1)}\right)^{\!\top}"></div></foreignObject><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="182" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="182" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="268" y="194" width="74" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="305" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="342" y="194" width="74" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="379" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><rect x="268" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:0.55s"><g class="mx-c" data-c="gW2.0.0" role="button" tabindex="0" aria-label="gW2.0.0"><rect x="268" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0588</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="gW2.0.1" role="button" tabindex="0" aria-label="gW2.0.1"><rect x="342" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0681</text></g></g><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="268" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.05s"><g class="mx-c" data-c="gW2.1.0" role="button" tabindex="0" aria-label="gW2.1.0"><rect x="268" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0744</text></g></g><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.8s"><g class="mx-c" data-c="gW2.1.1" role="button" tabindex="0" aria-label="gW2.1.1"><rect x="342" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0863</text></g></g><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><foreignObject x="267" y="312" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(2)}"></div></foreignObject><text x="342" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1) · (1×2) = (2×2)</text><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.4s;--t:0.9s"><g class="mx-c" data-c="gb2.0" role="button" tabindex="0" aria-label="gb2.0"><rect x="490" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g></g><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.65s;--t:0.9s"><g class="mx-c" data-c="gb2.1" role="button" tabindex="0" aria-label="gb2.1"><rect x="490" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><g class="mx-a" style="--d:4.1s"><foreignObject x="467" y="312" width="120" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(2)}"></div></foreignObject></g><g class="mx-a" style="--d:4.1s"><text x="527" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">сол сандар</text></g></g><g data-key="b4" data-only="1"><foreignObject x="33" y="195" width="110" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="193" y="193" width="130" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\left(\mathbf W^{(2)}\right)^{\!\top}"></div></foreignObject><foreignObject x="338" y="195" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><foreignObject x="426" y="195" width="110" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf h^{(1)}"></div></foreignObject><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="26" y="226" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="57" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="88" y="226" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="119" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="26" y="262" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="57" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="88" y="262" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="119" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.60</text></g><g class="mx-fly" style="--dx:-170px;--dy:0px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="196" y="226" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="227" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g></g><g class="mx-fly" style="--dx:-108px;--dy:-36px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="196" y="262" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="227" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">−0.30</text></g></g><g class="mx-fly" style="--dx:-232px;--dy:36px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="258" y="226" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="289" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g></g><g class="mx-fly" style="--dx:-170px;--dy:0px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="258" y="262" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="289" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.60</text></g></g><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="342" y="226" width="62" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="373" y="248.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="342" y="262" width="62" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="373" y="284.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g><text x="335" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="426" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:3s"><g class="mx-c" data-c="dh1.0" role="button" tabindex="0" aria-label="dh1.0"><rect x="448" y="226" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="481" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0288</text></g></g><rect class="mx-flash" style="--d:1.7s;--t:2s" x="194" y="224" width="128" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.7s;--t:2s" x="340" y="224" width="66" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.9s;--t:0.8s" x="446" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:5.1s"><g class="mx-c" data-c="dh1.1" role="button" tabindex="0" aria-label="dh1.1"><rect x="448" y="262" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="481" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1236</text></g></g><rect class="mx-flash" style="--d:3.8s;--t:2s" x="194" y="260" width="128" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:3.8s;--t:2s" x="340" y="224" width="66" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:5s;--t:0.8s" x="446" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="88" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="258" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="373" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="481" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="14" y="334" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">1-түйін</text><g class="mx-a" style="--d:2s"><text x="227" y="334" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.0583</text></g><g class="mx-a" style="--d:2.4s"><text x="289" y="334" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.0295</text></g><g class="mx-a" style="--d:2.8s"><text x="481" y="334" font-size="14" fill="#A1090A" text-anchor="middle" font-weight="700">= −0.0288</text></g><text x="14" y="359" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">2-түйін</text><g class="mx-a" style="--d:4.1s"><text x="227" y="359" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.0350</text></g><g class="mx-a" style="--d:4.5s"><text x="289" y="359" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.0886</text></g><g class="mx-a" style="--d:4.9s"><text x="481" y="359" font-size="14" fill="#A1090A" text-anchor="middle" font-weight="700">= 0.1236</text></g><line x1="605" y1="234" x2="705" y2="234" stroke="#BDB6A9" stroke-width="1.5"/><line x1="605" y1="286" x2="705" y2="234" stroke="#BDB6A9" stroke-width="1.5"/><line x1="605" y1="234" x2="705" y2="286" stroke="#BDB6A9" stroke-width="1.5"/><line x1="605" y1="286" x2="705" y2="286" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:1.7s;--t:2s" x1="605" y1="234" x2="705" y2="234" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:1.7s;--t:2s" x1="605" y1="234" x2="705" y2="286" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:3.8s;--t:2s" x1="605" y1="286" x2="705" y2="234" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:3.8s;--t:2s" x1="605" y1="286" x2="705" y2="286" stroke="#D83BB9" stroke-width="3.2"/><circle cx="590" cy="234" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="575" y="221" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_1"></div></foreignObject><circle cx="590" cy="286" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="575" y="273" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_2"></div></foreignObject><circle cx="720" cy="234" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="705" y="221" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="720" cy="286" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="705" y="273" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject><text x="655" y="332" font-size="12" fill="#8A8378" text-anchor="middle" font-weight="400">баған: бір түйіннің қабырғалары</text></g><g data-key="b5" data-only="1"><foreignObject x="121" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf h^{(1)}"></div></foreignObject><foreignObject x="269" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(1)})"></div></foreignObject><foreignObject x="417" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(1)}"></div></foreignObject><g class="mx-c" data-c="dh1.0" role="button" tabindex="0" aria-label="dh1.0"><rect x="170" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0288</text></g><g class="mx-c" data-c="dh1.1" role="button" tabindex="0" aria-label="dh1.1"><rect x="170" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1236</text></g><g class="mx-c" data-c="s1.0" role="button" tabindex="0" aria-label="s1.0"><rect x="318" y="232" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2500</text></g><g class="mx-c" data-c="s1.1" role="button" tabindex="0" aria-label="s1.1"><rect x="318" y="270" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2429</text></g><foreignObject x="260" y="250" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\odot"></div></foreignObject><text x="428" y="276.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.2s"><g class="mx-c" data-c="D1.0" role="button" tabindex="0" aria-label="D1.0"><rect x="466" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="168" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="316" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.1s;--t:1s" x="464" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:3.2s"><g class="mx-c" data-c="D1.1" role="button" tabindex="0" aria-label="D1.1"><rect x="466" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="168" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="316" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:3.1s;--t:1s" x="464" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="206" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="354" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="502" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text></g><g data-key="b6" data-only="1"><foreignObject x="118" y="261" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end;text-align:right" data-tex="\boldsymbol\delta^{(1)}"></div></foreignObject><foreignObject x="428" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-start;text-align:left" data-tex="\left(\mathbf x^{(0)}\right)^{\!\top}"></div></foreignObject><g class="mx-c" data-c="D1.0" role="button" tabindex="0" aria-label="D1.0"><rect x="182" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="D1.1" role="button" tabindex="0" aria-label="D1.1"><rect x="182" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="268" y="194" width="74" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="305" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="342" y="194" width="74" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="379" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g><rect x="268" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:0.55s"><g class="mx-c" data-c="gW1.0.0" role="button" tabindex="0" aria-label="gW1.0.0"><rect x="268" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0036</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="gW1.0.1" role="button" tabindex="0" aria-label="gW1.0.1"><rect x="342" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0058</text></g></g><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="268" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.05s"><g class="mx-c" data-c="gW1.1.0" role="button" tabindex="0" aria-label="gW1.1.0"><rect x="268" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0150</text></g></g><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.8s"><g class="mx-c" data-c="gW1.1.1" role="button" tabindex="0" aria-label="gW1.1.1"><rect x="342" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0240</text></g></g><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><foreignObject x="267" y="312" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(1)}"></div></foreignObject><text x="342" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1) · (1×2) = (2×2)</text><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.4s;--t:0.9s"><g class="mx-c" data-c="gb1.0" role="button" tabindex="0" aria-label="gb1.0"><rect x="490" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g></g><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.65s;--t:0.9s"><g class="mx-c" data-c="gb1.1" role="button" tabindex="0" aria-label="gb1.1"><rect x="490" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><g class="mx-a" style="--d:4.1s"><foreignObject x="467" y="312" width="120" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(1)}"></div></foreignObject></g><g class="mx-a" style="--d:4.1s"><text x="527" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">сол сандар</text></g></g><g data-key="b7" data-only="1"><foreignObject x="50" y="185" width="100" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(1)}"></div></foreignObject><foreignObject x="235" y="185" width="130" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(1)}"></div></foreignObject><foreignObject x="465" y="185" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(1)}"></div></foreignObject><foreignObject x="575" y="185" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(1)}"></div></foreignObject><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="40" y="212" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="100" y="212" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="40" y="242" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="100" y="242" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><g class="mx-c" data-c="b1.0" role="button" tabindex="0" aria-label="b1.0"><rect x="470" y="212" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.10</text></g><g class="mx-c" data-c="b1.1" role="button" tabindex="0" aria-label="b1.1"><rect x="470" y="242" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">−0.10</text></g><line x1="170" y1="242" x2="230" y2="242" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="540" y1="242" x2="590" y2="242" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><g class="mx-a" style="--d:0.2s"><g class="mx-c" data-c="gW1.0.0" role="button" tabindex="0" aria-label="gW1.0.0"><rect x="240" y="212" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0036</text></g><g class="mx-c" data-c="gW1.0.1" role="button" tabindex="0" aria-label="gW1.0.1"><rect x="300" y="212" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0058</text></g><g class="mx-c" data-c="gW1.1.0" role="button" tabindex="0" aria-label="gW1.1.0"><rect x="240" y="242" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0150</text></g><g class="mx-c" data-c="gW1.1.1" role="button" tabindex="0" aria-label="gW1.1.1"><rect x="300" y="242" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0240</text></g></g><g class="mx-a" style="--d:0.5s"><g class="mx-c" data-c="gb1.0" role="button" tabindex="0" aria-label="gb1.0"><rect x="600" y="212" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="gb1.1" role="button" tabindex="0" aria-label="gb1.1"><rect x="600" y="242" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><foreignObject x="50" y="283" width="100" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="235" y="283" width="130" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(2)}"></div></foreignObject><foreignObject x="465" y="283" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(2)}"></div></foreignObject><foreignObject x="575" y="283" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(2)}"></div></foreignObject><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="40" y="310" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="100" y="310" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="40" y="340" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="100" y="340" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="b2.0" role="button" tabindex="0" aria-label="b2.0"><rect x="470" y="310" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.05</text></g><g class="mx-c" data-c="b2.1" role="button" tabindex="0" aria-label="b2.1"><rect x="470" y="340" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><line x1="170" y1="340" x2="230" y2="340" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="540" y1="340" x2="590" y2="340" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><g class="mx-a" style="--d:1s"><g class="mx-c" data-c="gW2.0.0" role="button" tabindex="0" aria-label="gW2.0.0"><rect x="240" y="310" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0588</text></g><g class="mx-c" data-c="gW2.0.1" role="button" tabindex="0" aria-label="gW2.0.1"><rect x="300" y="310" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0681</text></g><g class="mx-c" data-c="gW2.1.0" role="button" tabindex="0" aria-label="gW2.1.0"><rect x="240" y="340" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0744</text></g><g class="mx-c" data-c="gW2.1.1" role="button" tabindex="0" aria-label="gW2.1.1"><rect x="300" y="340" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0863</text></g></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="gb2.0" role="button" tabindex="0" aria-label="gb2.0"><rect x="600" y="310" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="gb2.1" role="button" tabindex="0" aria-label="gb2.1"><rect x="600" y="340" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g></g><text x="14" y="408" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">қызыл: градиенттер · жасыл: тура өту мәндері · сары: параметрлер · қызғылт жақтау: қазір қатысатыны</text></svg>
<div class="mx-why" aria-live="polite"><span class="mx-why-hint">Саны бар ұяшықты басыңыз: оның есебі осында шығады.</span></div>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="dat e1 e2 e3 e4 e5 b1" data-focus="dat">
      <div class="step-kicker">1-қадам · не есептелген</div>
      <h4>Кері өту желіні қайта есептемейді</h4>
      <p>Жоғарғы жолда тура өтуден қалғанның бәрі тұр: шығыстың ауытқуы, активациялардың туындылары, бірінші қабаттың активациялары және кірістің өзі. Оған қоса <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> матрицасы: оны кері бағытта оқимыз.</p>
      <p>Экспонентаны екінші рет есептеудің керегі жоқ: сигмоиданың туындысы функцияның өзі арқылы өрнектеледі, ал оның мәні кэште тұр.</p>
      <div class="math-display" data-tex="\sigma'(s) = \sigma(s)\left(1 - \sigma(s)\right) \quad\Longrightarrow\quad \sigma'\!\left(z^{(\ell)}_i\right) = h^{(\ell)}_i\left(1 - h^{(\ell)}_i\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Активациялардың туындылары · төрт көбейту</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Бәрі сақталған <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> мен <span class="math-inline" data-tex="\mathbf h^{(2)}"></span> мәндерінен алынады</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(2)}_{1})"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.5316\cdot(1 - 0.5316) \\ = 0.5316\cdot 0.4684 = 0.2490 \end{gathered}"></div>
            <div class="worked-trace-note">максимумға жуық: шығыс 0.5-ке жақын</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(2)}_{2})"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.6459\cdot 0.3541 = 0.2287"></div>
            <div class="worked-trace-note">сәл азырақ: түйін ортасынан алысырақ</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(1)}_{1})"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.5037\cdot 0.4963 = 0.2500"></div>
            <div class="worked-trace-note">сигмоиданың шегіне жуық</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(1)}_{2})"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.5842\cdot 0.4158 = 0.2429"></div>
            <div class="worked-trace-note">мұнда да шекке жақын</div>
          </div>
        </div>
        <p class="worked-reading">Төрт көбейткіш те 0.22 мен 0.25 аралығында жатыр. Осындай қолайлы жағдайдың өзінде әр қабат сигналды шамамен төрт есе азайтады: градиенттің өшуі осыдан шығады.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 e2 e3 e4 e5 b2" data-focus="f1">
      <div class="step-kicker">2-қадам · соңғы қабаттың дельтасы</div>
      <h4>Екі бағанды элемент бойынша көбейту</h4>
      <p><span class="math-inline" data-tex="\odot"></span> белгісі бірдей пішіндерді талап етеді: <span class="math-inline" data-tex="(2\times 1) \odot  (2\times 1) = (2\times 1)"></span>. Мұнда матрицалық көбейту қате болар еді: компоненттер араласпауы керек.</p>
      <div class="math-display" data-tex="\begin{gathered} \delta^{(2)}_1 = (-0.4684)\cdot 0.2490 = -0.1166 \\ \delta^{(2)}_2 = (0.6459)\cdot 0.2287 = 0.1477 \end{gathered}"></div>
      <p>Бірінші ұяшықтағы минус «шығысты көтер», екіншідегі плюс «түсір» дегенді білдіреді. Қабат осы векторды әрі қарай береді.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 e3 e4 e5 b3" data-focus="f2">
      <div class="step-kicker">3-қадам · 2-қабат параметрлерінің градиенттері</div>
      <h4>Бағанды жолға көбейтсек, көбейту кестесі шығады</h4>
      <p><span class="math-inline" data-tex="(2\times 1) \cdot  (1\times 2) = (2\times 2)"></span>: ортадағы бірлік жоғалып, шеткі екі өлшем қалады. <span class="math-inline" data-tex="(i, j)"></span> ұяшығы бағанның <span class="math-inline" data-tex="i"></span> нөмірлі санын жолдың <span class="math-inline" data-tex="j"></span> нөмірлі санына көбейтеді.</p>
      <div class="math-display" data-tex="\left(\frac{\partial E}{\partial \mathbf W^{(2)}}\right)_{ij} = \delta^{(2)}_i\, h^{(1)}_j"></div>
      <div class="worked-example">
        <div class="worked-label">Төрт ұяшық кезекпен</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\delta ^{(2)}"></span> = (−0.1166, 0.1477), <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> = (0.5037, 0.5842)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(1,1)</div>
            <div class="math-display worked-trace-math" data-tex="(-0.1166)\cdot 0.5037 = -0.0588"></div>
            <div class="worked-trace-note">бірінші дельта × бірінші активация</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(1,2)</div>
            <div class="math-display worked-trace-math" data-tex="(-0.1166)\cdot 0.5842 = -0.0681"></div>
            <div class="worked-trace-note">сол дельта, екінші активация</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(2,1)</div>
            <div class="math-display worked-trace-math" data-tex="(0.1477)\cdot 0.5037 = 0.0744"></div>
            <div class="worked-trace-note">екінші дельта, бірінші активация</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(2,2)</div>
            <div class="math-display worked-trace-math" data-tex="(0.1477)\cdot 0.5842 = 0.0863"></div>
            <div class="worked-trace-note">қабаттың ең үлкен ұяшығы</div>
          </div>
        </div>
        <p class="worked-reading">Бүкіл жолдың таңбасын дельта береді, ал жол ішіндегі қатынас активациялардың қатынасына, 0.5037-нің 0.5842-ге қатынасына тең. Жолдар пропорционал, матрицаның рангі 1.</p>
      </div>
      <p>Ығысу градиенті сол дельтаға тең: <span class="math-inline" data-tex="\partial z/\partial b = 1"></span>, сондықтан қосымша көбейту жоқ.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 e4 e5 b4" data-focus="f3">
      <div class="step-kicker">4-қадам · сигнал бір қабат төмен түседі</div>
      <h4>Қосынды баған бойымен алынады</h4>
      <p>Нәтиженің <span class="math-inline" data-tex="j"></span> нөмірлі ұяшығы барлық шығыс түйінінің үлесін жинайды, бірақ матрицадан <span class="math-inline" data-tex="j"></span> нөмірлі <em>бағанды</em> алады. Транспонирлеу осыдан шығады: сол төрт сан басқа ретпен оқылады.</p>
      <div class="math-display" data-tex="\left(\frac{\partial E}{\partial \mathbf h^{(1)}}\right)_j = \sum_{k} W^{(2)}_{kj}\, \delta^{(2)}_k"></div>
      <div class="worked-example">
        <div class="worked-label"><span class="math-inline" data-tex="\mathbf W^{(2)}"></span> матрицасының екі бағаны, екі қосынды</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Бірінші баған (0.50, 0.20), екіншісі (−0.30, 0.60)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">1-түйін</div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.50\cdot(-0.1166) + 0.20\cdot(0.1477) \\ = -0.0583 + 0.0295 = -0.0288 \end{gathered}"></div>
            <div class="worked-trace-note">тармақтар әр жаққа тартып, бірін-бірі дерлік жояды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">2-түйін</div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} (-0.30)\cdot(-0.1166) + 0.60\cdot(0.1477) \\ = 0.0350 + 0.0886 = 0.1236 \end{gathered}"></div>
            <div class="worked-trace-note">мұнда екі үлес те оң</div>
          </div>
        </div>
        <p class="worked-reading">Шығыс дельталарының модульдері дерлік тең болғанымен, екі жасырын түйін төрт есе айырмашылығы бар сигналдар алды. Мұны бағандардағы таңбалардың үйлесуі шешті.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 e5 b5" data-focus="f4">
      <div class="step-kicker">5-қадам · бірінші қабаттың дельтасы</div>
      <h4>Бұл жол 2-қадамды дәл қайталайды</h4>
      <p><span class="math-inline" data-tex="(2\times 1)"></span> векторы активацияның туындысына элемент бойынша көбейтіліп, дельта шығады. Айырмашылық тек бірінші көбейткіштің қайдан алынғанында.</p>
      <div class="math-display" data-tex="\begin{gathered} \delta^{(1)}_1 = (-0.0288)\cdot 0.2500 = -0.0072 \\ \delta^{(1)}_2 = (0.1236)\cdot 0.2429 = 0.0300 \end{gathered}"></div>
      <p>Бұл вектордың ұзындығы 0.0309, ал екінші қабат дельтасының ұзындығы 0.1882: екі <span class="math-inline" data-tex="\sigma'"></span> көбейткіші де максимумға жуық болғанымен, сигнал бір қабатта алты есе азайды.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b6" data-focus="f5">
      <div class="step-kicker">6-қадам · 1-қабат параметрлерінің градиенттері</div>
      <h4>3-қадамдағы жолдың өзі</h4>
      <p>Дельтаның қабат кірісіне сыртқы көбейтіндісі. Бірінші қабаттың кірісі <span class="math-inline" data-tex="\mathbf x^{(0)} = (0.5, 0.8)"></span>.</p>
      <div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} (-0.0072)(0.5) &amp; (-0.0072)(0.8) \\ (0.0300)(0.5) &amp; (0.0300)(0.8) \end{pmatrix} \\[6pt] = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \end{gathered}"></div>
      <p>Әр жолдағы сандардың қатынасы 1.6, яғни 0.8 және 0.5 кірістерінің қатынасына тең. Дельтасы ортақ, оларды тек кіріс ажыратады.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b7" data-focus="">
      <div class="step-kicker">7-қадам · он екі сан түгел</div>
      <h4>Градиенттің пішіні әрдайым параметрдікімен бірдей</h4>
      <table class="shape-table">
        <tr><th>Параметр</th><th>Ұяшық формуласы</th><th>Мәні</th></tr>
        <tr><td><span class="math-inline" data-tex="W^{(1)}_{11}, W^{(1)}_{12}"></span></td><td><span class="math-inline" data-tex="\delta ^{(1)}_{1}\cdot x_{1}, \delta ^{(1)}_{1}\cdot x_{2}"></span></td><td>−0.0036, −0.0058</td></tr>
        <tr><td><span class="math-inline" data-tex="W^{(1)}_{21}, W^{(1)}_{22}"></span></td><td><span class="math-inline" data-tex="\delta ^{(1)}_{2}\cdot x_{1}, \delta ^{(1)}_{2}\cdot x_{2}"></span></td><td>0.0150, 0.0240</td></tr>
        <tr><td><span class="math-inline" data-tex="b^{(1)}_{1}, b^{(1)}_{2}"></span></td><td><span class="math-inline" data-tex="\delta ^{(1)}_{1}, \delta ^{(1)}_{2}"></span></td><td>−0.0072, 0.0300</td></tr>
        <tr><td><span class="math-inline" data-tex="W^{(2)}_{11}, W^{(2)}_{12}"></span></td><td><span class="math-inline" data-tex="\delta ^{(2)}_{1}\cdot h^{(1)}_{1}, \delta ^{(2)}_{1}\cdot h^{(1)}_{2}"></span></td><td>−0.0588, −0.0681</td></tr>
        <tr><td><span class="math-inline" data-tex="W^{(2)}_{21}, W^{(2)}_{22}"></span></td><td><span class="math-inline" data-tex="\delta ^{(2)}_{2}\cdot h^{(1)}_{1}, \delta ^{(2)}_{2}\cdot h^{(1)}_{2}"></span></td><td>0.0744, 0.0863</td></tr>
        <tr><td><span class="math-inline" data-tex="b^{(2)}_{1}, b^{(2)}_{2}"></span></td><td><span class="math-inline" data-tex="\delta ^{(2)}_{1}, \delta ^{(2)}_{2}"></span></td><td>−0.1166, 0.1477</td></tr>
      </table>
      <p>Кодта градиенттің пішіні параметрдікінен өзгеше болып шықса, транспонирлеуді ұмытқаныңыз немесе сыртқы көбейтіндідегі көбейткіштердің ретін шатастырғаныңыз дерлік анық. Пішіндерді салыстыру екі қатені де сандарды тексеруге дейін ұстайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
  <strong>Өзіңізді қалай тексеру керек:</strong> кез келген параметрді екі жаққа <span class="math-inline" data-tex="\varepsilon  = 10^{-6}"></span> шамасына жылжытып, тура өтуді екі рет есептеңіз де, <span class="math-inline" data-tex="(E_{+} - E_{-}) / 2\varepsilon"></span> мәнін алыңыз. Жоғарыдағы он екі санның бәрінде аналитикалық градиенттен айырмашылық 5·10⁻¹¹-ден аспайды: бұл мысал осылай тексерілген.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кері өту деген әр қабатта екі әрекет жасалатын цикл. Желінің тереңдігі мен параметрлер санына қарамастан, оның құны бір тура өтудің құнымен шамалас.
</div>

---

## 6-бөлім. Есептеу графы: алға бір маршрут, артқа төрт маршрут

<p>
  Осыған дейін желі түйіндерге бөлініп қаралды: сегіз салмақ пен төрт ығысу, әрқайсысының өз тізбегі бар. Енді бүкіл суретті алты тіктөртбұрышқа жинаймыз: кіріс, екі қосқыш, екі активация және қате. Бұл <strong>есептеу графы</strong>, фреймворктер градиенттерді осындай схема бойынша есептейді. Онда тура өту солдан оңға бір маршрутпен жүреді, ал бэкпроп <span class="math-inline" data-tex="E"></span> қатесінен артқа, төрт параметрге төрт маршрутпен барады.
</p>

<p>
  2–5-бөлімдерден айырмашылығы масштабта: онда <span class="math-inline" data-tex="W^{(2)}_{21}"></span> сияқты жеке сандарға қарадық, мұнда әр түйін бірден вектор немесе матрица. Формулалар қысқарады, бірақ мағынасы сол.
</p>

<div class="callout-blue">
  <strong>Тағы бір сурет не үшін керек:</strong> нейрондар графында пайымдаудың жалпы түрі он екі жеке жағдайдың арасында көрінбей қалады. Алты түйінді граф оңай есте қалады, нақты индекстер ұмытылса да, ол бойынша төрт градиентті қалпына келтіруге болады.
</div>

### 11-интерактив · есептеу графы бойынша тура өту

<p>
  Схема солдан оңға ашылады. Әр түйіннің астында оны есептейтін формула тұр, ал біздің мысалдағы мәндер қадам сипаттамасында беріледі.
</p>

<div class="stage" id="stageCg" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="cg" viewBox="0 0 960 416" role="img" aria-label="Тура өтудің есептеу графы: алты түйін және төрт параметр">
<defs><marker id="cg-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cg-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cg-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<text x="40" y="28" class="cap" text-anchor="start">Алты түйін, бүкіл тура өту. Жебе «ішіне кіреді» деп оқылады.</text>
<g data-key="px"><rect x="6.0" y="141.0" width="128" height="62" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="6" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)}"></div></foreignObject><text x="70" y="250" class="cap" text-anchor="middle">мысал кірісі</text></g>
<g data-key="py"><rect x="812.0" y="55.0" width="120" height="34" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="812" y="55" width="120" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf y"></div></foreignObject><line x1="872" y1="89" x2="872" y2="137.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#cg-arb)"/></g>
<g data-key="p1"><rect x="159.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="159" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(1)}"></div></foreignObject><line x1="190" y1="89" x2="209.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="231.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="231" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(1)}"></div></foreignObject><line x1="262" y1="89" x2="242.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/></g>
<g data-key="z1"><line x1="134.0" y1="172" x2="159.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="162.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="162" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)}"></div></foreignObject><foreignObject x="151" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)} = \mathbf W^{(1)}\mathbf x^{(0)} + \mathbf b^{(1)}"></div></foreignObject><text x="226" y="250" class="cap" text-anchor="middle">сызықтық бөлік</text></g>
<g data-key="a1"><line x1="290.0" y1="172" x2="315.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="318.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="318" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="307" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \sigma\!\left(\mathbf z^{(1)}\right)"></div></foreignObject><text x="382" y="250" class="cap" text-anchor="middle">бейсызықтық</text></g>
<g data-key="p2"><rect x="471.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="471" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(2)}"></div></foreignObject><line x1="502" y1="89" x2="521.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="543.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="543" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(2)}"></div></foreignObject><line x1="574" y1="89" x2="554.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/></g>
<g data-key="z2"><line x1="446.0" y1="172" x2="471.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="474.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="474" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)}"></div></foreignObject><foreignObject x="463" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)} = \mathbf W^{(2)}\mathbf h^{(1)} + \mathbf b^{(2)}"></div></foreignObject><text x="538" y="250" class="cap" text-anchor="middle">сызықтық бөлік</text></g>
<g data-key="a2"><line x1="602.0" y1="172" x2="627.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="630.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="630" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \hat{\mathbf y}"></div></foreignObject><foreignObject x="619" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \sigma\!\left(\mathbf z^{(2)}\right)"></div></foreignObject><text x="694" y="250" class="cap" text-anchor="middle">болжам</text></g>
<g data-key="er"><line x1="758.0" y1="172" x2="805.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="804.0" y="141.0" width="136" height="62" rx="10" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2"/><foreignObject x="804" y="158" width="136" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><foreignObject x="792" y="211" width="160" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="E = \tfrac{1}{2}\left\|\mathbf h^{(2)} - \mathbf y\right\|^{2}"></div></foreignObject><text x="872" y="250" class="cap" text-anchor="middle">қате құны</text></g>
<g data-key="comp" data-only="1"><rect x="40" y="278" width="880" height="44" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><foreignObject x="50" y="279" width="860" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="E = \tfrac{1}{2}\left\| \sigma\!\left(\mathbf W^{(2)}\sigma\!\left(\mathbf W^{(1)}\mathbf x^{(0)} + \mathbf b^{(1)}\right) + \mathbf b^{(2)}\right) - \mathbf y \right\|^{2}"></div></foreignObject></g>
<g data-key="cache" data-only="1"><rect x="40" y="330" width="880" height="44" rx="10" fill="#F7F5EE" stroke="#A8A296" stroke-width="1.4" stroke-dasharray="6 5"/><foreignObject x="50" y="338.96" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span>кері өтуге дейін жадта: <span data-tex="\mathbf x^{(0)},\; \mathbf z^{(1)},\; \mathbf h^{(1)},\; \mathbf z^{(2)},\; \mathbf h^{(2)},\; \mathbf W^{(1)},\; \mathbf W^{(2)}"></span></span></div></foreignObject></g>
<text x="40" y="402" class="legend">жасыл: тура өту есептейтіні · сары: параметрлер · көк: деректер</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="px py" data-focus="px">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Сырттан тек екі вектор келеді</h4>
      <p><span class="math-inline" data-tex="\mathbf x^{(0)}"></span> кірісі сол жақтан кіреді, <span class="math-inline" data-tex="\mathbf y"></span> мақсаты оң жақ жоғарыдан тікелей қате түйініне келеді. Мақсат бір ғана амалға қатысады, сондықтан градиенттің де бір ғана көбейткішінде кездеседі.</p>
          <div class="callout-blue">
        <strong>Индекстер бойынша:</strong>
        <div class="math-display" data-tex="\mathbf x^{(0)} = \begin{pmatrix} x^{(0)}_1 \\ x^{(0)}_2 \end{pmatrix} = \begin{pmatrix} 0.5 \\ 0.8 \end{pmatrix}, \qquad \mathbf y = \begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}"></div>
        <div class="math-display" data-tex="i,\, j \in \{1, 2\} \;\; \text{: қабат түйіндерінің нөмірлері}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1" data-focus="z1">
      <div class="step-kicker">2-қадам · бірінші қосқыш</div>
      <h4>Параметрлер графқа жеке түйін болып кіреді</h4>
      <p><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> мен <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> мұнда <span class="math-inline" data-tex="\mathbf z^{(1)}"></span> түйінінің кірістері ретінде салынған, сондықтан олар бойынша туындыны кез келген басқа кіріс бойынша сияқты алуға болады.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · матрицалық көбейтудің бір жолы</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> = (0.15, −0.20; 0.40, 0.30), <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> = (0.5, 0.8), <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> = (0.10, −0.10)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.15\cdot 0.5 + (-0.20)\cdot 0.8 + 0.10 = 0.0150"></div>
            <div class="worked-trace-note">кірістердің үлестері бірін-бірі дерлік жойды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.40\cdot 0.5 + 0.30\cdot 0.8 + (-0.10) = 0.3400"></div>
            <div class="worked-trace-note">екі қосылғыш та бір жаққа тартады</div>
          </div>
        </div>
        <p class="worked-reading"><span class="math-inline" data-tex="\mathbf z^{(1)}"></span> түйіні бүкіл қабатты білдіреді. Оның ішіндегі екі сан бір амалмен алынды.</p>
      </div>
          <div class="callout-blue">
        <strong>Бірінші қабаттың матрицалық түрі:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} z^{(1)}_1 \\ z^{(1)}_2 \end{pmatrix} = \begin{pmatrix} W^{(1)}_{11} &amp; W^{(1)}_{12} \\ W^{(1)}_{21} &amp; W^{(1)}_{22} \end{pmatrix}\begin{pmatrix} x^{(0)}_1 \\ x^{(0)}_2 \end{pmatrix} + \begin{pmatrix} b^{(1)}_1 \\ b^{(1)}_2 \end{pmatrix}"></div>
        <div class="math-display" data-tex="z^{(1)}_i = \sum_{j} W^{(1)}_{ij}\, x^{(0)}_j + b^{(1)}_i, \qquad W^{(1)}_{ij} : \; j \to i"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1" data-focus="a1">
      <div class="step-kicker">3-қадам · активация</div>
      <h4>Сигмоида жеке түйін болып тұр</h4>
      <p>2-бөлімдегі бөлу мұнда да сақталған: <span class="math-inline" data-tex="z"></span> мен <span class="math-inline" data-tex="h"></span> әртүрлі түйіндер. Кері жолда олардың арасында <span class="math-inline" data-tex="\sigma '"></span> көбейткіші пайда болады. Екеуін бір тіктөртбұрышқа біріктірсек, бұл көбейткішті қоятын жер қалмайды.</p>
      <p>Бұл түйінде параметр жоқ: жоғарыдан оған бірде-бір жебе кірмейді. Артқа қайтқан сигнал ол арқылы транзитпен өтеді.</p>
      <p>Біздің мысалда <span class="math-inline" data-tex="\mathbf h^{(1)} = (0.5037,\ 0.5842)"></span>.</p>
          <div class="callout-blue">
        <strong>Активацияның матрицалық түрі:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} = \begin{pmatrix} \sigma\!\left(z^{(1)}_1\right) \\ \sigma\!\left(z^{(1)}_2\right) \end{pmatrix}, \qquad h^{(1)}_i = \sigma\!\left(z^{(1)}_i\right)"></div>
        <div class="math-display" data-tex="\sigma'\!\left(z^{(1)}_i\right) = h^{(1)}_i\left(1 - h^{(1)}_i\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2" data-focus="z2">
      <div class="step-kicker">4-қадам · екінші қабат</div>
      <h4>Түйіндердің сол жұбы, тек кірісі басқа</h4>
      <p><span class="math-inline" data-tex="\mathbf z^{(2)}"></span> формуласының <span class="math-inline" data-tex="\mathbf z^{(1)}"></span> формуласынан айырмашылығы біреу: оған <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> емес, <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> кіреді. Желінің тереңдігі бір блоктың қайталануынан шығады, әр жолы оған алдыңғы шығыс қойылады.</p>
      <p>Біздің мысалда <span class="math-inline" data-tex="\mathbf z^{(2)} = (0.1266,\ 0.6013)"></span>.</p>
          <div class="callout-blue">
        <strong>Екінші қабаттың матрицалық түрі:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} z^{(2)}_1 \\ z^{(2)}_2 \end{pmatrix} = \begin{pmatrix} W^{(2)}_{11} &amp; W^{(2)}_{12} \\ W^{(2)}_{21} &amp; W^{(2)}_{22} \end{pmatrix}\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} + \begin{pmatrix} b^{(2)}_1 \\ b^{(2)}_2 \end{pmatrix}"></div>
        <div class="math-display" data-tex="z^{(2)}_i = \sum_{j} W^{(2)}_{ij}\, h^{(1)}_j + b^{(2)}_i"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2" data-focus="a2">
      <div class="step-kicker">5-қадам · болжам</div>
      <h4><span class="math-inline" data-tex="\hat{\mathbf y}"></span> деген соңғы активацияның шығысы</h4>
      <p>Бөлек «болжам қабаты» жоқ: <span class="math-inline" data-tex="\mathbf h^{(2)}"></span> кәдімгі активация, тек одан кейін қабат болмайды. (1, 0) мақсатына дейін алыс: бірдің орнына 0.5316, нөлдің орнына 0.6459.</p>
          <div class="callout-blue">
        <strong>Индекстер бойынша:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} h^{(2)}_1 \\ h^{(2)}_2 \end{pmatrix} = \begin{pmatrix} \sigma\!\left(z^{(2)}_1\right) \\ \sigma\!\left(z^{(2)}_2\right) \end{pmatrix}, \qquad h^{(2)}_i = \hat{y}_i = \sigma\!\left(z^{(2)}_i\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2 er" data-focus="er">
      <div class="step-kicker">6-қадам · қатенің құны</div>
      <h4>Қате де графтың бір түйіні</h4>
      <p>Мұнда екі жебе түйіседі: болжам және мақсат. Кері жол осы жерден басталады, сондықтан шығын функциясын ауыстыру бір ғана көбейткішке, ең біріншісіне әсер етеді.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · осы тура өтудің қатесі</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Компоненттер бойынша ауытқулар</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} - \mathbf y = \left(-0.4684,\; 0.6459\right)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Жалпы құны</span>
            <div class="math-display worked-math" data-tex="E = 0.1097 + 0.2086 = 0.3183"></div>
          </div>
        </div>
        <p class="worked-reading">Екінші шығыстың ауытқуы біріншісінен үлкен, жалпы қатеге қосатын үлесі екі есеге жуық көп. Оқыту осы санды азайтады, ал бэкпроп оған арналған градиенттерді есептейді.</p>
      </div>
          <div class="callout-blue">
        <strong>Индекстер бойынша:</strong>
        <div class="math-display" data-tex="E = \tfrac{1}{2}\sum_i \left(h^{(2)}_i - y_i\right)^2 = \tfrac{1}{2}\left(h^{(2)}_1 - y_1\right)^2 + \tfrac{1}{2}\left(h^{(2)}_2 - y_2\right)^2"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2 er comp" data-focus="comp">
      <div class="step-kicker">7-қадам · бүкіл граф бір формулада</div>
      <h4>Желі функциялардың бір ұзын композициясы ретінде</h4>
      <p>Әр түйінді келесісіне қойып шықсақ, төмендегі жол шығады. Одан <span class="math-inline" data-tex="E"></span> қатесінің төрт параметрдің бәріне ішкі жақшалар арқылы тәуелді екені көрінеді.</p>
      <p>Мұндай жолды тікелей дифференциалдамайды: тізбектік ереже граф бойымен оңнан солға жүріп, композицияның туындысын бір-бір буыннан алады.</p>
          <div class="callout-blue">
        <strong>Сол композиция индекстер бойынша:</strong>
        <div class="math-display" data-tex="h^{(2)}_i = \sigma\!\left(\sum_k W^{(2)}_{ik}\, \sigma\!\left(\sum_j W^{(1)}_{kj} x^{(0)}_j + b^{(1)}_k\right) + b^{(2)}_i\right)"></div>
        <div class="math-display" data-tex="E = \tfrac{1}{2}\sum_i \left(h^{(2)}_i - y_i\right)^2"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2 er cache" data-focus="cache">
      <div class="step-kicker">8-қадам · жадта не қалады</div>
      <h4>Тура өту артынан кэш қалдырады</h4>
      <p>Кері өту желіні қайта есептемейді, есептелген мәндерді біріктіреді. Сондықтан барлық аралық түйінді оқыту қадамының соңына дейін жадта ұстауға тура келеді.</p>
      <p>Оқытуға кететін жад тек параметрлер санымен емес, желінің тереңдігімен және батч өлшемімен бірге өседі.</p>
          <div class="callout-blue">
        <strong>Кэште не жатыр, индекстер бойынша:</strong>
        <div class="math-display" data-tex="x^{(0)}_j,\quad z^{(1)}_i,\; h^{(1)}_i,\quad z^{(2)}_i,\; h^{(2)}_i,\quad W^{(1)}_{ij},\; W^{(2)}_{ij}"></div>
        <div class="math-display" data-tex="\mathbf W^{(\ell)} \in \mathbb{R}^{2\times 2}, \qquad \mathbf b^{(\ell)},\, \mathbf z^{(\ell)},\, \mathbf h^{(\ell)} \in \mathbb{R}^{2}"></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### 12-интерактив · сол граф бойынша артқа төрт маршрут

<p>
  Сол алты түйін сол орындарында тұр. Оқу бағыты өзгереді: енді <span class="math-inline" data-tex="E"></span> қатесінен солға қарай жүріп, маршруттың әр бөлігінде туындыны жазамыз. Төмендегі қызыл жебелер тізбектік ереженің көбейткіштерін көрсетеді, ал схеманың астындағы формулалар жиналып, соңында төрт градиенттің бәрін береді.
</p>

<div class="stage" id="stageGp" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="gp" viewBox="0 0 960 544" role="img" aria-label="Есептеу графы бойынша кері өтудің төрт маршруты">
<defs><marker id="gp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="gp-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="gp-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<text x="40" y="28" class="cap" text-anchor="start">Сол графты оңнан солға оқимыз: қызыл жебе маршруттың бір бөлігінің туындысын көрсетеді.</text>
<rect x="159.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="159" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(1)}"></div></foreignObject><line x1="190" y1="89" x2="209.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="231.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="231" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(1)}"></div></foreignObject><line x1="262" y1="89" x2="242.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="471.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="471" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(2)}"></div></foreignObject><line x1="502" y1="89" x2="521.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="543.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="543" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(2)}"></div></foreignObject><line x1="574" y1="89" x2="554.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/>
<rect x="812.0" y="55.0" width="120" height="34" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="812" y="55" width="120" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf y"></div></foreignObject><line x1="872" y1="89" x2="872" y2="137.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#gp-arb)"/>
<rect x="6.0" y="141.0" width="128" height="62" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="6" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)}"></div></foreignObject><line x1="134.0" y1="172" x2="159.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="162.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="162" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)}"></div></foreignObject><line x1="290.0" y1="172" x2="315.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="318.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="318" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)}"></div></foreignObject><line x1="446.0" y1="172" x2="471.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="474.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="474" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)}"></div></foreignObject><line x1="602.0" y1="172" x2="627.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="630.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="630" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \hat{\mathbf y}"></div></foreignObject><line x1="758.0" y1="172" x2="805.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="804.0" y="141.0" width="136" height="62" rx="10" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2"/><foreignObject x="804" y="158" width="136" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject>
<g data-key="hW2" data-only="1"><rect x="466.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="hb2" data-only="1"><rect x="538.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="hW1" data-only="1"><rect x="154.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="hb1" data-only="1"><rect x="226.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="bw1" data-only="1"><line x1="872" y1="222" x2="697" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="708" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial E/\partial \mathbf h^{(2)} = \mathbf h^{(2)} - \mathbf y"></div></foreignObject></g>
<g data-key="bw2" data-only="1"><line x1="694" y1="222" x2="541" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="541" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial \mathbf h^{(2)}/\partial \mathbf z^{(2)} = \sigma'\!\left(\mathbf z^{(2)}\right)"></div></foreignObject></g>
<g data-key="bw3" data-only="1"><line x1="538" y1="222" x2="385" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="385" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial \mathbf z^{(2)}/\partial \mathbf h^{(1)} = \left(\mathbf W^{(2)}\right)^{\!\top}"></div></foreignObject></g>
<g data-key="bw4" data-only="1"><line x1="382" y1="222" x2="229" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="229" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial \mathbf h^{(1)}/\partial \mathbf z^{(1)} = \sigma'\!\left(\mathbf z^{(1)}\right)"></div></foreignObject></g>
<g data-key="dl2" data-only="1"><path d="M 538 260 L 538 266 L 872 266 L 872 260" fill="none" stroke="#C30B0A" stroke-width="1.6"/><foreignObject x="555" y="267" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\boldsymbol\delta^{(2)} = (-0.1166,\ 0.1477)"></div></foreignObject></g>
<g data-key="dl1" data-only="1"><path d="M 226 260 L 226 266 L 530 266 L 530 260" fill="none" stroke="#C30B0A" stroke-width="1.6"/><foreignObject x="228" y="267" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\boldsymbol\delta^{(1)} = (-0.0072,\ 0.0300)"></div></foreignObject></g>
<g data-key="pw2" data-only="1"><line x1="521.8" y1="139.0" x2="502" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><line x1="554.2" y1="139.0" x2="574" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="431" y="101" width="70" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times \left(\mathbf h^{(1)}\right)^{\!\top}"></div></foreignObject><foreignObject x="580" y="101" width="40" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times 1"></div></foreignObject></g>
<g data-key="pw1" data-only="1"><line x1="209.8" y1="139.0" x2="190" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><line x1="242.2" y1="139.0" x2="262" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="119" y="101" width="70" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times \left(\mathbf x^{(0)}\right)^{\!\top}"></div></foreignObject><foreignObject x="268" y="101" width="40" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times 1"></div></foreignObject></g>
<g data-key="g4" data-only="1"><rect x="40" y="304" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="50" y="312.96" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="E"></span> қатесінен артқа төрт маршрут: <span data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}},\ \frac{\partial E}{\partial \mathbf b^{(2)}},\ \frac{\partial E}{\partial \mathbf W^{(1)}},\ \frac{\partial E}{\partial \mathbf b^{(1)}}"></span></span></div></foreignObject></g>
<g data-key="f1" data-only="1"><rect x="40" y="304" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="304" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \frac{\partial E}{\partial \mathbf h^{(2)}}\cdot\frac{\partial \mathbf h^{(2)}}{\partial \mathbf z^{(2)}}\cdot\frac{\partial \mathbf z^{(2)}}{\partial \mathbf W^{(2)}} = \left(\mathbf h^{(2)} - \mathbf y\right)\odot\sigma'\!\left(\mathbf z^{(2)}\right)\left(\mathbf h^{(1)}\right)^{\!\top} = \boldsymbol\delta^{(2)}\left(\mathbf h^{(1)}\right)^{\!\top}"></div></foreignObject></g>
<g data-key="f2" data-only="1"><rect x="40" y="352" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="352" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf b^{(2)}} = \frac{\partial E}{\partial \mathbf h^{(2)}}\cdot\frac{\partial \mathbf h^{(2)}}{\partial \mathbf z^{(2)}}\cdot\frac{\partial \mathbf z^{(2)}}{\partial \mathbf b^{(2)}} = \boldsymbol\delta^{(2)}\cdot 1 = \boldsymbol\delta^{(2)}"></div></foreignObject></g>
<g data-key="f3" data-only="1"><rect x="40" y="400" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="400" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf W^{(1)}} = \frac{\partial E}{\partial \mathbf h^{(2)}}\frac{\partial \mathbf h^{(2)}}{\partial \mathbf z^{(2)}}\frac{\partial \mathbf z^{(2)}}{\partial \mathbf h^{(1)}}\frac{\partial \mathbf h^{(1)}}{\partial \mathbf z^{(1)}}\frac{\partial \mathbf z^{(1)}}{\partial \mathbf W^{(1)}} = \left(\left(\mathbf W^{(2)}\right)^{\!\top}\boldsymbol\delta^{(2)}\right)\odot\sigma'\!\left(\mathbf z^{(1)}\right)\left(\mathbf x^{(0)}\right)^{\!\top} = \boldsymbol\delta^{(1)}\left(\mathbf x^{(0)}\right)^{\!\top}"></div></foreignObject></g>
<g data-key="f4" data-only="1"><rect x="40" y="448" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="448" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf b^{(1)}} = \frac{\partial E}{\partial \mathbf z^{(1)}}\cdot\frac{\partial \mathbf z^{(1)}}{\partial \mathbf b^{(1)}} = \boldsymbol\delta^{(1)}\cdot 1 = \boldsymbol\delta^{(1)}"></div></foreignObject></g>
<text x="40" y="512" class="legend">қызыл: маршрут бөлігінің туындысы · үзік жақтау: формуласы қорытылып жатқан параметр</text>
<text x="40" y="530" class="legend">жақша: бір рет есептеліп, бірнеше маршрутқа ортақ болатын көбейткіш</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="g4 hW1 hb1 hW2 hb2" data-focus="g4">
      <div class="step-kicker">1-қадам · не іздейміз</div>
      <h4>Төрт параметр, төрт маршрут</h4>
      <p>Градиенті керек төрт түйін үзік сызықпен қоршалған. Олардың ешқайсысына жебе кірмейді: параметрлер графтың жапырақтары, маршрут соларда аяқталады.</p>
      <p>Төртеуіне де ереже біреу: <span class="math-inline" data-tex="E"></span> қатесінен түйінге дейін жебелерге қарсы жүріп, әр бөлікте жазылғанды көбейту керек.</p>
          <div class="callout-blue">
        <strong>Нақты не іздейміз, индекстер бойынша:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(\ell)}} = \begin{pmatrix} \dfrac{\partial E}{\partial W^{(\ell)}_{11}} &amp; \dfrac{\partial E}{\partial W^{(\ell)}_{12}} \\[6pt] \dfrac{\partial E}{\partial W^{(\ell)}_{21}} &amp; \dfrac{\partial E}{\partial W^{(\ell)}_{22}} \end{pmatrix}, \qquad \frac{\partial E}{\partial \mathbf b^{(\ell)}} = \begin{pmatrix} \dfrac{\partial E}{\partial b^{(\ell)}_{1}} \\[6pt] \dfrac{\partial E}{\partial b^{(\ell)}_{2}} \end{pmatrix}"></div>
        <div class="math-display" data-tex="\ell \in \{1, 2\} \;\Rightarrow\; 8 + 4 = 12 \;\; \text{сан}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW2 hb2 bw1" data-focus="bw1">
      <div class="step-kicker">2-қадам · бірінші бөлік</div>
      <h4>Шығынның болжам бойынша туындысы</h4>
      <p><span class="math-inline" data-tex="\mathbf y"></span> тек осы жерде қатысады. Квадраттық қатеде бұл көбейткіш <span class="math-inline" data-tex="\mathbf h^{(2)} - \mathbf y"></span> ауытқуына тең. Кросс-энтропияда ол басқа болар еді, ал маршруттың қалған бөлігі өзгермес еді.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · кері өтудің басы</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Болжам және мақсат</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} = (0.5316,\; 0.6459), \; \mathbf y = (1,\; 0)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Бірінші көбейткіш</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} - \mathbf y = \left(-0.4684,\; 0.6459\right)"></div>
          </div>
        </div>
        <p class="worked-reading">Таңба қай жаққа ауытқығанымызды көрсетеді. Бірінші шығыс мақсаттан төмен, сондықтан минус, екіншісі жоғары, сондықтан плюс.</p>
      </div>
          <div class="callout-blue">
        <strong>Индекстер бойынша:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(2)}_i} = h^{(2)}_i - y_i, \qquad \frac{\partial E}{\partial \mathbf h^{(2)}} = \begin{pmatrix} h^{(2)}_1 - y_1 \\ h^{(2)}_2 - y_2 \end{pmatrix}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW2 hb2 bw1 bw2 dl2" data-focus="bw2">
      <div class="step-kicker">3-қадам · екінші бөлік</div>
      <h4>Активация арқылы, элемент бойынша</h4>
      <p>Сигмоида әр координатаға жеке әсер етеді, сондықтан оның туындысы матрица болып емес, элемент бойынша көбейту болып кіреді. Алғашқы екі көбейткіштің көбейтіндісі төрт маршруттың бәрінде кездеседі, сондықтан оның өз аты бар: <span class="math-inline" data-tex="\delta ^{(2)}"></span>.</p>
      <p>Бұл бөлік бір рет есептеліп, <span class="math-inline" data-tex="\mathbf z^{(2)}"></span> арқылы өтетін барлық маршрутта қолданылады: бэкпроп осының есебінен жылдам.</p>
          <div class="callout-blue">
        <strong>Индекстер бойынша:</strong>
        <div class="math-display" data-tex="\delta^{(2)}_i = \frac{\partial E}{\partial h^{(2)}_i}\cdot\sigma'\!\left(z^{(2)}_i\right) = \left(h^{(2)}_i - y_i\right) h^{(2)}_i \left(1 - h^{(2)}_i\right)"></div>
        <div class="math-display" data-tex="\boldsymbol\delta^{(2)} = \begin{pmatrix} \delta^{(2)}_1 \\ \delta^{(2)}_2 \end{pmatrix} = \left(\mathbf h^{(2)} - \mathbf y\right) \odot \sigma'\!\left(\mathbf z^{(2)}\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW2 hb2 bw1 bw2 dl2 pw2 f1 f2" data-focus="pw2">
      <div class="step-kicker">4-қадам · маршрут аяқталды</div>
      <h4>Соңғы бөлік: қосқыштан оның параметріне дейін</h4>
      <p><span class="math-inline" data-tex="\mathbf z^{(2)}"></span> қосқышының салмақтар бойынша туындысы оларға кірген мәнге, яғни <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> векторына, ал ығысу бойынша туындысы бірге тең. <span class="math-inline" data-tex="\delta ^{(2)}"></span> дельтасын осы көбейткіштерге көбейтіп, екінші қабаттың екі градиентін бірден аламыз.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · екінші қабаттың градиенттері</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Салмақтар</span>
            <div class="math-display worked-math" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Ығысулар</span>
            <div class="math-display worked-math" data-tex="\frac{\partial E}{\partial \mathbf b^{(2)}} = \left(-0.1166,\; 0.1477\right)^{\!\top}"></div>
          </div>
        </div>
        <p class="worked-reading">3-бөлімде бір-бірлеп қорытқан алты сан <span class="math-inline" data-tex="\delta ^{(2)}"></span> дельтасына жасалған екі амалмен шықты.</p>
      </div>
          <div class="callout-blue">
        <strong>Екінші қабаттың градиенттері индекстер бойынша:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(2)}_{ij}} = \delta^{(2)}_i\, h^{(1)}_j, \qquad \frac{\partial E}{\partial b^{(2)}_i} = \delta^{(2)}_i"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} \delta^{(2)}_1 h^{(1)}_1 &amp; \delta^{(2)}_1 h^{(1)}_2 \\ \delta^{(2)}_2 h^{(1)}_1 &amp; \delta^{(2)}_2 h^{(1)}_2 \end{pmatrix} = \boldsymbol\delta^{(2)}\left(\mathbf h^{(1)}\right)^{\!\top}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 f1 f2 bw3" data-focus="bw3">
      <div class="step-kicker">5-қадам · әрі қарай солға</div>
      <h4>Қосқыш арқылы артқа: транспонирленген матрица</h4>
      <p>Бірінші қабатқа жету үшін <span class="math-inline" data-tex="\mathbf z^{(2)}"></span> түйінінен өту керек. Алға қарай ол <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> матрицасына, артқа қарай <span class="math-inline" data-tex="\mathbf W^{(2)\top}"></span> матрицасына көбейтеді: матрица сол, бірақ бағандар бойынша оқылады, өйткені <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> активацияларының әрқайсысы екі шығысқа бірден әсер еткен.</p>
          <div class="callout-blue">
        <strong>Тармақтар бойынша қосынды, индекстермен жазылған:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_1} = \delta^{(2)}_1 W^{(2)}_{11} + \delta^{(2)}_2 W^{(2)}_{21}"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_2} = \delta^{(2)}_1 W^{(2)}_{12} + \delta^{(2)}_2 W^{(2)}_{22}"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_j} = \sum_i \delta^{(2)}_i W^{(2)}_{ij} \qquad\Longleftrightarrow\qquad \frac{\partial E}{\partial \mathbf h^{(1)}} = \left(\mathbf W^{(2)}\right)^{\!\top}\boldsymbol\delta^{(2)}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 f1 f2 bw3 bw4 dl1" data-focus="bw4">
      <div class="step-kicker">6-қадам · айналым қайталанады</div>
      <h4>Тағы бір активация, тағы бір <span class="math-inline" data-tex="\sigma '"></span></h4>
      <p><span class="math-inline" data-tex="\mathbf h^{(1)} \to  \mathbf z^{(1)}"></span> бөлігі 3-қадамдағы бөлік сияқты құрылған. Жиналған көбейтінді <span class="math-inline" data-tex="\delta ^{(1)}"></span> деп аталады. <span class="math-inline" data-tex="\mathbf z^{(1)}"></span> қосқышының сол жағында тек кіріс тұр, ол бойынша градиент керек емес.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сигнал неше есе әлсіреді</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Екінші қабаттың дельтасы</span>
            <div class="math-display worked-math" data-tex="\boldsymbol\delta^{(2)} = \left(-0.1166,\; 0.1477\right)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Бірінші қабаттың дельтасы</span>
            <div class="math-display worked-math" data-tex="\boldsymbol\delta^{(1)} = \left(-0.0072,\; 0.0300\right)"></div>
          </div>
        </div>
        <p class="worked-reading">Жолда екі қосымша көбейткіш кездесіп, сигнал шамамен алты есе әлсіреді.</p>
      </div>
          <div class="callout-blue">
        <strong>Индекстер бойынша:</strong>
        <div class="math-display" data-tex="\delta^{(1)}_j = \frac{\partial E}{\partial h^{(1)}_j}\cdot\sigma'\!\left(z^{(1)}_j\right) = \left(\sum_i \delta^{(2)}_i W^{(2)}_{ij}\right) h^{(1)}_j\left(1 - h^{(1)}_j\right)"></div>
        <div class="math-display" data-tex="\boldsymbol\delta^{(1)} = \left(\left(\mathbf W^{(2)}\right)^{\!\top}\boldsymbol\delta^{(2)}\right) \odot \sigma'\!\left(\mathbf z^{(1)}\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 f1 f2 bw3 bw4 dl1 pw1 f3 f4" data-focus="pw1">
      <div class="step-kicker">7-қадам · екі маршруттың да соңы</div>
      <h4>Соңғы көбейткіш бұрынғыдай, тек кірісі басқа</h4>
      <p>Бірінші қабатта қабырғаға <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> кіреді, ал ығысу тағы да бірді береді. Бірінші қабаттың маршруттары екіншісінікінен ортасындағы екі қосымша көбейткішпен ерекшеленеді.</p>
          <div class="callout-blue">
        <strong>Бірінші қабаттың градиенттері индекстер бойынша:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(1)}_{ij}} = \delta^{(1)}_i\, x^{(0)}_j, \qquad \frac{\partial E}{\partial b^{(1)}_i} = \delta^{(1)}_i"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} \delta^{(1)}_1 x^{(0)}_1 &amp; \delta^{(1)}_1 x^{(0)}_2 \\ \delta^{(1)}_2 x^{(0)}_1 &amp; \delta^{(1)}_2 x^{(0)}_2 \end{pmatrix} = \boldsymbol\delta^{(1)}\left(\mathbf x^{(0)}\right)^{\!\top}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 bw3 bw4 dl1 pw1 pw2 f1 f2 f3 f4" data-focus="f1 f2 f3 f4">
      <div class="step-kicker">8-қадам · төрт градиент түгел</div>
      <h4>Графты оңнан солға бір рет өту бәрін есептейді</h4>
      <p>Төмендегі төрт жол біздің желіге арналған бүкіл бэкпропты береді. Маршруттардың ортақ бөлігі бір реттен ғана есептелген, тек соңдары басқа: салмақтарда қабаттың кірісі, ығысуларда бір саны.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · он екі сан толығымен</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Бірінші қабат</span>
            <div class="math-display worked-math" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \\[6pt] \frac{\partial E}{\partial \mathbf b^{(1)}} = \begin{pmatrix} -0.0072 \\ 0.0300 \end{pmatrix} \end{gathered}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Екінші қабат</span>
            <div class="math-display worked-math" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix} \\[6pt] \frac{\partial E}{\partial \mathbf b^{(2)}} = \begin{pmatrix} -0.1166 \\ 0.1477 \end{pmatrix} \end{gathered}"></div>
          </div>
        </div>
        <p class="worked-reading">Бірінші қабаттың градиенттері он есеге жуық кіші: оларға жеткенше сигнал <span class="math-inline" data-tex="\mathbf W^{(2)\top}"></span> мен <span class="math-inline" data-tex="\sigma '"></span> арқылы да өтті.</p>
      </div>
          <div class="callout-blue">
        <strong>Формулалардың екі жұбы бір ережемен:</strong>
        <div class="math-display" data-tex="\delta^{(2)}_i = \left(h^{(2)}_i - y_i\right)\sigma'\!\left(z^{(2)}_i\right), \qquad \delta^{(1)}_j = \left(\sum_i \delta^{(2)}_i W^{(2)}_{ij}\right)\sigma'\!\left(z^{(1)}_j\right)"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(\ell)}_{ij}} = \delta^{(\ell)}_i\, h^{(\ell-1)}_j, \qquad \frac{\partial E}{\partial b^{(\ell)}_i} = \delta^{(\ell)}_i, \qquad \mathbf h^{(0)} = \mathbf x^{(0)}"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(\ell)}} = \boldsymbol\delta^{(\ell)}\left(\mathbf h^{(\ell-1)}\right)^{\!\top}, \qquad \frac{\partial E}{\partial \mathbf b^{(\ell)}} = \boldsymbol\delta^{(\ell)}"></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Граф бөліктерін кестеге жинауға болады: сол жақта бөліктің түрі, оң жақта оның кері өтуде сигналға не істейтіні.
</p>

<table class="shape-table">
  <tr><th>Маршрут бөлігі</th><th>Онда не тұр</th><th>Сигналға қалай әсер етеді</th></tr>
  <tr><td><span class="math-inline" data-tex="E \to  \mathbf h^{(2)}"></span></td><td><span class="math-inline" data-tex="\mathbf h^{(2)} - \mathbf y"></span></td><td>бастапқы вектор мен ауытқу таңбасын береді</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf h^{(\ell)} \to  \mathbf z^{(\ell)}"></span></td><td><span class="math-inline" data-tex="\sigma '(\mathbf z^{(\ell)})"></span></td><td>элемент бойынша көбейту, әрдайым ≤ 0.25</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)} \to  \mathbf h^{(\ell-1)}"></span></td><td><span class="math-inline" data-tex="\mathbf W^{(\ell)\top}"></span></td><td>сигналды тармақтарға таратып, қосады</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)} \to  \mathbf W^{(\ell)}"></span></td><td><span class="math-inline" data-tex="(\mathbf h^{(\ell-1)})^{\top}"></span></td><td>сыртқы көбейтінді, маршрут аяқталды</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)} \to  \mathbf b^{(\ell)}"></span></td><td><span class="math-inline" data-tex="1"></span></td><td>ештеңені өзгертпейді, маршрут аяқталды</td></tr>
</table>

### 13-интерактив · кез келген параметрді басыңыз

<p>
  Жоғарыдағының бәрін өз қолыңызбен тексеруге болады. Он екі параметрдің кез келгенін таңдаңыз: графтағы қабырғаны, ығысуды немесе схема үстіндегі батырманы. <span class="math-inline" data-tex="E"></span> қатесінен осы параметрге дейінгі барлық маршрут қызылмен жанады, төменде олардың көбейтіндісі шығады. Содан кейін параметрді жүгірткімен жылжытып, <span class="math-inline" data-tex="\Delta E \approx \frac{\partial E}{\partial \theta}\,\Delta"></span> болжамын желі шынымен есептейтін мәнмен салыстырыңыз.
</p>

<div class="bp-live" id="bpPick">
  <div class="bp-chips" id="bpPickChips" aria-label="Параметрді таңдау"></div>
  <div class="bp-live-figure"><svg id="bpPickSvg" viewBox="0 0 720 316" role="img" aria-label="Қабырғаларында салмақтар, ығысулары бар 2-2-2 желісінің графы. Қатеден таңдалған параметрге дейінгі маршруттар қызылмен ерекшеленген"></svg></div>
  <div class="bp-routes" id="bpPickRoutes" aria-live="polite"></div>
  <div class="bp-controls">
    <div class="bp-control"><label for="bpPickD"><span><span id="bpPickName"></span> параметрін Δ-ға жылжыту</span> <output id="bpPickDOut">+0.30</output></label>
      <input id="bpPickD" type="range" min="-1.5" max="1.5" step="0.01" value="0.3"></div>
    <button type="button" class="bp-btn" id="bpPickReset">Орнына қайтару</button>
  </div>
  <div class="bp-two">
    <div class="bp-live-figure"><svg id="bpPickPlot" viewBox="0 0 360 214" role="img" aria-label="Параметрдің жылжуына байланысты нақты қате және градиент бойынша болжам"></svg></div>
    <div class="bp-metrics">
      <div class="bp-metric"><span>параметр мәні</span><strong id="bpPickVal">…</strong></div>
      <div class="bp-metric"><span>E қатесі</span><strong id="bpPickE">…</strong></div>
      <div class="bp-metric"><span>E өзгерісінің болжамы</span><strong id="bpPickPred">…</strong></div>
      <div class="bp-metric"><span>E-нің нақты өзгерісі</span><strong id="bpPickReal">…</strong></div>
    </div>
  </div>
</div>

<p>Нені тексеріп көру керек:</p>

<ul>
  <li><strong>Бір маршрут немесе екеу.</strong> <span class="math-inline" data-tex="W^{(2)}_{22}"></span> салмағының маршруты біреу. <span class="math-inline" data-tex="W^{(1)}_{22}"></span> салмағында олар екеу, екеуі де оң: 0.0068 мен 0.0172 қосындысы 0.0240 береді. <span class="math-inline" data-tex="W^{(1)}_{11}"></span> салмағында таңбалар әртүрлі: −0.0073 пен 0.0037 бірін-бірі ішінара жойып, −0.0036 қалады.</li>
  <li><strong>Болжам нүктенің маңында дұрыс.</strong> <span class="math-inline" data-tex="b^{(2)}_{2}"></span> үшін −0.1 жылжуда болжам −0.0148, нақты өзгеріс −0.0147. −1.5 жылжуда болжам −0.2216, ал нақты өзгеріс −0.1668: қисық жанамадан алыстап кеткен.</li>
  <li><strong>Тізбек бірден өзгереді.</strong> Жылжу өзгерткен мәндер қызғылтпен белгіленген. Бірінші қабаттағы жылжу оның оң жағындағының бәрін өзгертеді, екінші қабаттағы жылжу бірінші қабатқа тимейді.</li>
</ul>

### Әрі қарай не болады: оқыту қадамы

<p>
  Градиент қатенің қай жаққа ең жылдам өсетінін көрсетеді, сондықтан параметрлерді қарама-қарсы жаққа жылжытады. Қадамның шамасын <span class="math-inline" data-tex="\alpha"></span> оқыту жылдамдығы береді: оны бэкпроп есептемейді, ол сырттан беріледі.
</p>

<div class="math-display" data-tex="\mathbf W^{(\ell)} \leftarrow \mathbf W^{(\ell)} - \alpha\,\frac{\partial E}{\partial \mathbf W^{(\ell)}}, \qquad \mathbf b^{(\ell)} \leftarrow \mathbf b^{(\ell)} - \alpha\,\frac{\partial E}{\partial \mathbf b^{(\ell)}}"></div>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · α = 0.5 болғандағы бір қадам</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Екінші қабаттың параметрлерін градиентке қарсы жылжытамыз</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="W^{(2)}_{11}"></span></div>
      <div class="math-display worked-trace-math" data-tex="0.50 - 0.5\cdot(-0.0588) = 0.5294"></div>
      <div class="worked-trace-note">градиент теріс, салмақ өседі</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="b^{(2)}_{2}"></span></div>
      <div class="math-display worked-trace-math" data-tex="0.15 - 0.5\cdot 0.1477 = 0.0761"></div>
      <div class="worked-trace-note">екінші шығыс тым үлкен еді, ығысу азаяды</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">жаңа E</div>
      <div class="math-display worked-trace-math" data-tex="0.3183 \;\rightarrow\; 0.2896"></div>
      <div class="worked-trace-note">жаңа параметрлермен тура өту</div>
    </div>
  </div>
  <p class="worked-reading">Бір қадам осы мысалдағы қатенің шамамен 9%-ын жойды. Әрі қарай цикл қайталанады: граф бойымен солдан оңға тура өту, оңнан солға кері өту, қадам, қайтадан тура өту.</p>
</div>

<div class="callout-yellow">
  <strong>Байқаңыз:</strong> градиент тек есептелген нүктесінде дұрыс. <span class="math-inline" data-tex="\alpha"></span> тым үлкен болса, қадам бұрынғы бағыт жарамайтын аймаққа апарады да, қате азаюдың орнына секіре бастайды. <span class="math-inline" data-tex="\alpha"></span> мәнін қатты азайтуға да болмайды: оқыту тоқтап қалуға жақындайды.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> желіні бірнеше амалдан тұратын граф етіп жазуға болады, ал кез келген параметр бойынша градиент қатеден осы параметрге дейінгі маршрут бөліктерінде жазылғанның көбейтіндісіне тең. Төрт маршруттың басы ортақ, сондықтан графты оңнан солға бір рет өту барлық градиентті бірден береді.
</div>

---

## 7-бөлім. Жалпы алгоритм және градиент неге өшеді

<p>
  Тереңдігі кез келген желі тура өтудің екі жолымен сипатталады, бірінші қабат болсын, жүзінші болсын, бәрі бірдей өңделеді.
</p>

<div class="math-display" data-tex="\mathbf z^{(\ell)} = \mathbf W^{(\ell)} \mathbf h^{(\ell-1)} + \mathbf b^{(\ell)}, \qquad \mathbf h^{(\ell)} = \sigma\!\left(\mathbf z^{(\ell)}\right), \qquad \mathbf h^{(0)} = \mathbf x^{(0)}"></div>

<p>
  Кері өту үш жолға сыяды. Біріншісі процесті соңғы қабатта бастайды, екіншісі дельтаны бір қабат төмен түсіреді, үшіншісі дельтаны градиенттерге айналдырады. Фреймворктер дәл осы есептеулерді автоматты дифференциалдаудың кері режимінде орындайды.
</p>

<div class="math-display" data-tex="\boldsymbol\delta^{(L)} = \frac{\partial E}{\partial \mathbf h^{(L)}} \odot \sigma'\!\left(\mathbf z^{(L)}\right)"></div>

<div class="math-display" data-tex="\boldsymbol\delta^{(\ell)} = \left(\left(\mathbf W^{(\ell+1)}\right)^{\!\top} \boldsymbol\delta^{(\ell+1)}\right) \odot \sigma'\!\left(\mathbf z^{(\ell)}\right)"></div>

<div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(\ell)}} = \boldsymbol\delta^{(\ell)} \left(\mathbf h^{(\ell-1)}\right)^{\!\top}, \qquad \frac{\partial E}{\partial \mathbf b^{(\ell)}} = \boldsymbol\delta^{(\ell)}"></div>

<table class="shape-table">
  <tr><th>Шама</th><th>Мағынасы</th><th>n×m қабаты үшін пішіні</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="\delta ^{(\ell)}"></span></td><td>қатенің қабат қосқыштарына сезімталдығы</td><td>n</td><td>2</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf W^{(\ell)}"></span></td><td>қабат салмақтары</td><td>n×m</td><td>2×2</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial E/\partial \mathbf W^{(\ell)}"></span></td><td>салмақтар градиенті</td><td>n×m</td><td>2×2</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial E/\partial \mathbf b^{(\ell)}"></span></td><td>ығысулар градиенті</td><td>n</td><td>2</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf h^{(\ell-1)}"></span></td><td>қабаттың кэштегі кірісі</td><td>m</td><td>2</td></tr>
</table>

### Бұл неге жылдам

<p>
  Қарапайым тәсіл параметрлерді кезекпен жылжытып, қатенің қалай өзгеретінін қарайды. Ол әр параметрге бір тура өтуді талап етеді: миллион параметр болса, бұл бір мысалға миллион өту. Бэкпропқа артқа <em>бір</em> өту жеткілікті: әр аралық шама бір рет есептеліп, керек жердің бәрінде қолданылады.
</p>

<p>
  Оның құны жад. Барлық активацияны кері өтудің соңына дейін ұстау керек, сондықтан жад шығыны желінің тереңдігімен және батч өлшемімен бірге өседі. Үнемдеу үшін активацияларды сақтаудың орнына қайта есептеу сияқты тәсілдер бар.
</p>

### Өшетін градиент

<p>
  Рекурсияда дельта әр қабатта <span class="math-inline" data-tex="\sigma '(z)"></span> көбейткішіне көбейтіледі. Сигмоидада бұл көбейткіш еш жерде 0.25-тен аспайды, ал қаныққан бөліктерде нөлге жақын. Демек, алғашқы қабаттарға қарай жүргенде сигнал кішкентай санға қайта-қайта көбейтіледі.
</p>

<div class="callout-red">
  <strong>Не бұзылады:</strong> он сигмоидалы қабаты бар желіде бірінші қабаттың градиентінде он <span class="math-inline" data-tex="\sigma '"></span> көбейткіші болады. Ең қолайлы жағдайдың өзінде, әрқайсысы ең үлкен 0.25 мәніне тең болғанда, көбейтінді шамамен 10⁻⁶ болады да, алғашқы қабаттар дерлік үйренбейді. Біздің желіде бұл әсер көрініп тұр: бір қабат сигналды алты есе әлсіретті.
</div>

<p>
  ReLU сондықтан танымал: оның туындысы бүкіл оң жартылай осьте бірге тең, рекурсия сигналды ұдайы әлсіретуін қояды. ReLU-дің өз қиындығы бар: туындысы нөл болатын «өлі» нейрондар, бірақ онымен терең желілер оқытылады. Қалдық байланыстар, нормалау және салмақтарды ұқыпты инициализациялау да осы мақсатқа қызмет етеді.
</p>

<div class="callout-yellow">
  <strong>Практикалық ескерту:</strong> ReLU нөлде дифференциалданбайды. Іс жүзінде бұл нүктеде [0, 1] кесіндісінен кез келген мән, субградиент алынады. Оқытуға бұл әсер етпейді: дәл нөлге түсу ықтималдығы нөл.
</div>

### 14-интерактив · сигнал тереңдікпен қалай өзгереді

<p>
  Мұндағы желі басқа: екіден онға дейін қабаты бар, әр қабатта төрт нейрон, кірісте бір мысал. Салмақтар кездейсоқ, масштаб жүгірткісі олардың бәрін бір санға көбейтеді. Нүктелер әр қабаттағы <span class="math-inline" data-tex="\left\|\boldsymbol\delta^{(\ell)}\right\|"></span> дельтасының ұзындығын логарифмдік шкалада көрсетеді: тік бағыттағы тең қашықтықтар тең қатынастарды білдіреді. Сандарды жоғарыдағы формулалар бойынша нағыз кері өту есептейді.
</p>

<div class="bp-live" id="bpVan">
  <div class="bp-chips">
    <button type="button" class="bp-chip" id="bpVanSig">сигмоида</button>
    <button type="button" class="bp-chip" id="bpVanRelu">ReLU</button>
  </div>
  <div class="bp-controls bp-controls-2">
    <div class="bp-control"><label for="bpVanL"><span>Қабат саны</span> <output id="bpVanLOut">10</output></label>
      <input id="bpVanL" type="range" min="2" max="10" step="1" value="10"></div>
    <div class="bp-control"><label for="bpVanS"><span>Салмақтар масштабы</span> <output id="bpVanSOut">1.00</output></label>
      <input id="bpVanS" type="range" min="0.25" max="12" step="0.25" value="1"></div>
  </div>
  <div class="bp-live-figure"><svg id="bpVanSvg" viewBox="0 0 720 306" role="img" aria-label="Логарифмдік шкаладағы әр қабаттың дельта ұзындығы"></svg></div>
  <p class="bp-status" id="bpVanStatus"></p>
  <div class="bp-metrics bp-metrics-5">
    <div class="bp-metric"><span>соңғы қабаттың дельтасы</span><strong id="bpVanLast">…</strong></div>
    <div class="bp-metric"><span>бірінші қабаттың дельтасы</span><strong id="bpVanFirst">…</strong></div>
    <div class="bp-metric"><span>бірінші қабатқа жеткен сигнал</span><strong id="bpVanRatio">…</strong></div>
    <div class="bp-metric"><span>активацияның орташа туындысы</span><strong id="bpVanMean">…</strong></div>
    <div class="bp-metric"><span>туындысы ≈ 0 нейрондар</span><strong id="bpVanOff">…</strong></div>
  </div>
  <div class="bp-buttons">
    <button type="button" class="bp-btn" id="bpVanSeed">Басқа салмақтар</button>
    <button type="button" class="bp-btn" id="bpVanReset">Бастапқы күй</button>
  </div>
</div>

<p>Бастапқы салмақтармен нені тексеріп көру керек:</p>

<ul>
  <li><strong>Сигмоида, масштаб 1.</strong> Дельтаның ұзындығы соңғы қабаттағы 0.28-ден бірінші қабаттағы 3·10⁻⁶-ға дейін, шамамен 90 мың есе азаяды.</li>
  <li><strong>Салмақ үлкейсе, өшу азаяды, бірақ белгілі бір шекке дейін.</strong> Масштаб 4 болғанда азаю бар болғаны 48 есе: үлкен салмақтар кіші туындының орнын ішінара толтырады. Масштаб 12 болғанда бірінші қабаттағы дельта қайтадан 6·10⁻⁶, ал 40 нейронның 12-сінде туынды нөлге жуық: олар қаныққан.</li>
  <li><strong>ReLU, масштаб 2.</strong> Қабаттар бұрынғыдай он болса да, сигнал шамамен 6 есе ғана азаяды. Масштаб 4 болғанда қиындық керісіншеге айналады: дельта бірінші қабатқа қарай шамамен 100 есе өседі, бұл градиенттің жарылуы.</li>
  <li><strong>ReLU және «Басқа салмақтар» батырмасы.</strong> Оны бірнеше рет басыңыз: кейбір салмақтарда барлық нүкте нөлге түседі. Осы мысалда бір қабатта бірде-бір нейрон белсенді емес: әрі қарай желімен тек нөлдер жүреді де, градиент ешбір қабатқа жетпейді.</li>
</ul>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> тізбектің ортақ бөліктері барлық градиентті бір өтуде есептеуге мүмкіндік береді, ал жолдағы көбейткіштер бірден кіші болса, ұзын тізбек сигналды экспоненциалды түрде әлсіретеді.
</div>

---

## 8-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>Нейрон екіге бөлінеді.</strong> <span class="math-inline" data-tex="z"></span> қосқышы мен <span class="math-inline" data-tex="h"></span> активациясы туындылары әртүрлі екі бөлек түйін.</li>
  <li><strong>Параметр бойынша градиент схемадағы маршрут ретінде оқылады.</strong> Қатеден қабырғаға дейін жүріп, әр бөлікте жазылғанды көбейтеміз.</li>
  <li><strong>Салмақ бойынша туынды қабырғаға кірген мәнге тең:</strong> <span class="math-inline" data-tex="\partial z/\partial w = h"></span>. Бұл схемада көрініп тұр.</li>
  <li><strong>Кіріс бойынша туынды қабырғаның салмағына тең:</strong> <span class="math-inline" data-tex="\partial z/\partial h = w"></span>. Алдыңғы тармаққа симметриялы.</li>
  <li><strong>Ығысу бойынша туынды бірге тең.</strong> Сондықтан <span class="math-inline" data-tex="\partial E/\partial b = \delta"></span>, бірде-бір артық көбейту жоқ.</li>
  <li><strong>Алға тармақталу, артқа қосынды.</strong> Түйін келесі бірнеше түйінге әсер етсе, үлестер қосылады.</li>
  <li><strong>Дельта деген қосқышта жиналған сигнал:</strong> <span class="math-inline" data-tex="\delta ^{(\ell)} = \partial E/\partial \mathbf z^{(\ell)}"></span>. Қабат осы векторды әрі қарай береді, алгоритм соның есебінен жылдам.</li>
  <li><strong>Әр қабатта екі әрекет.</strong> <span class="math-inline" data-tex="W^{\top}"></span> мен <span class="math-inline" data-tex="\sigma '"></span> арқылы дельтаны қайта есептеу, содан кейін градиенттерді беру: салмақтар үшін сыртқы көбейтінді, ығысулар үшін дельтаның өзі.</li>
  <li><strong>Транспонирлеу қайдан шығады.</strong> Алға қарай матрица таратады, артқа қарай сол матрица жинайды және бағандар бойынша оқылады.</li>
  <li><strong>Шығын функциясы бір ғана жолға кіреді.</strong> Қалғаны оған тәуелді емес.</li>
  <li><strong>Өшу рекурсиядан шығады.</strong> Әр қабат сигналды <span class="math-inline" data-tex="\sigma '"></span> көбейткішіне көбейтеді, сондықтан <span class="math-inline" data-tex="\sigma ' &lt; 1"></span> болғанда ол тереңдеген сайын әлсірейді.</li>
</ol>

<p>
  Қысқаша: желі схемасы бойымен сандар солдан оңға жүреді, ал қатенің туындысы оңнан солға қайтады. Жолда ол қабырғаларда жазылғанға көбейтіледі, тармақталған жерлерде қосылады.
</p>

<p class="tiny">
  Барлық сан сигмоидасы, (0.5, 0.8) кірісі және (1, 0) мақсаты бар 2-2-2 үлгі желісіне қатысты; салмақтар мен ығысулар еркін таңдалған. Аралық мәндер мен он екі градиент скриптпен есептеліп, орталық айырмалар әдісімен алынған сандық туындылармен салыстырылған: айырмашылық 5·10⁻¹¹-ден аспайды. Барлық жерде үтірден кейін төрт таңбаға дейін дөңгелектелген, сондықтан дөңгелектелген сандардың көбейтіндісі келтірілген нәтижеден соңғы таңбада өзгеше болуы мүмкін.
</p>

<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg';
  var BLUE = '#3576C0', YELLOW = '#C29E08', YELT = '#7A6305', GREEN = '#73B222', GREENT = '#4C8316', RED = '#C30B0A', REDT = '#9C0908', GRAY = '#5E5850', MUTED = '#8A8378', RULE = '#BDB6A9';

  function $(id) { return document.getElementById(id); }
  function el(n, a, p) {
    var e = document.createElementNS(NS, n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (p) p.appendChild(e);
    return e;
  }
  function clear(n) { while (n.firstChild) n.removeChild(n.firstChild); }
  function txt(p, x, y, t, o) {
    o = o || {};
    var e = el('text', {x: x, y: y, 'font-size': o.s || 12, fill: o.c || GRAY, 'text-anchor': o.a || 'middle', 'font-weight': o.w || 400}, p);
    if (o.halo) { e.setAttribute('paint-order', 'stroke'); e.setAttribute('stroke', '#FFFFFF'); e.setAttribute('stroke-width', 3.5); }
    e.textContent = t;
    return e;
  }
  function tex(node, s, display) {
    if (window.katex) {
      try { window.katex.render(s, node, {throwOnError: false, strict: 'ignore', displayMode: !!display}); return; } catch (e) {}
    }
    node.textContent = s;
  }
  function texLabel(p, cx, cy, s, o) {
    o = o || {};
    var w = o.w || 44, h = o.h || 26;
    var fo = el('foreignObject', {x: cx - w / 2, y: cy - h / 2, width: w, height: h}, p);
    var d = document.createElementNS('http://www.w3.org/1999/xhtml', 'div');
    d.setAttribute('class', 'svg-math svg-math-fit svg-math-center');
    d.setAttribute('style', 'font-size:' + (o.s || 13) + 'px;color:' + (o.c || '#111111') + ';');
    tex(d, s);
    fo.appendChild(d);
  }
  function num(v, d) {
    if (d === undefined) d = 4;
    var s = Math.abs(v).toFixed(d);
    return (v < 0 && +s !== 0 ? '−' : '') + s;
  }
  function tn(v, d) { return num(v, d).replace('−', '-'); }
  function tp(v, d) { return v < 0 ? '(' + tn(v, d) + ')' : tn(v, d); }
  function signed(v, d) { return (v >= 0 ? '+' : '') + num(v, d); }
  function sig(z) { return 1 / (1 + Math.exp(-z)); }
  function setText(id, t) { $(id).textContent = t; }
  var SUP = {'0': '⁰', '1': '¹', '2': '²', '3': '³', '4': '⁴', '5': '⁵', '6': '⁶', '7': '⁷', '8': '⁸', '9': '⁹', '-': '⁻'};
  function sci(v, d) {
    if (v === 0) return '0';
    if (v >= 0.01 && v < 1000) return v.toFixed(v >= 10 ? 1 : 3);
    var p = v.toExponential(d).split('e'), n = String(+p[1]).split('').map(function (c) { return SUP[c]; }).join('');
    return p[0] + '·10' + n;
  }
  function razWord(s) {
    if (s.indexOf('.') >= 0 && s.indexOf('·') < 0) return 'есе';
    if (s.indexOf('·') >= 0) return 'есе';
    var n = parseInt(s.replace(/\s/g, ''), 10), a = n % 100, b = n % 10;
    return a >= 11 && a <= 14 ? 'есе' : b >= 2 && b <= 4 ? 'есе' : 'есе';
  }
  function times(v) {
    if (v >= 1e6) return sci(v, 1);
    if (v >= 1000) return Math.round(v / 100) * 100 >= 10000 ? String(Math.round(v / 1000)) + ' 000' : String(Math.round(v / 100) * 100).replace(/(\d)(\d{3})$/, '$1 $2');
    return v.toFixed(v >= 10 ? 0 : 1);
  }

  // ------------------------------------------------------------- matrix scenes: explain a cell on click
  function initWhy(WHY) {
    Object.keys(WHY).forEach(function (sid) {
      var st = $(sid);
      if (!st) return;
      var svg = st.querySelector('.stage-figure svg'), box = st.querySelector('.mx-why'), hint = box.innerHTML, table = WHY[sid];
      function reset() {
        svg.querySelectorAll('.is-pick, .is-src').forEach(function (n) { n.classList.remove('is-pick', 'is-src'); });
        box.innerHTML = hint;
      }
      function mark(id, cls) {
        svg.querySelectorAll('[data-c="' + id + '"]').forEach(function (n) { n.classList.add(cls); });
      }
      function pick(id) {
        var w = table[id];
        if (!w) return;
        reset();
        w.src.forEach(function (s) { mark(s, 'is-src'); });
        mark(id, 'is-pick');
        box.innerHTML = '';
        tex(box, w.tex);
      }
      svg.addEventListener('click', function (e) {
        var g = e.target.closest ? e.target.closest('.mx-c') : null;
        if (g) pick(g.getAttribute('data-c')); else reset();
      });
      svg.addEventListener('keydown', function (e) {
        if (e.key !== 'Enter' && e.key !== ' ') return;
        var g = e.target.closest ? e.target.closest('.mx-c') : null;
        if (g) { pick(g.getAttribute('data-c')); e.preventDefault(); }
      });
      st.querySelectorAll('[data-nav]').forEach(function (b) { b.addEventListener('click', reset); });
      st.addEventListener('keydown', function (e) { if (e.key === 'ArrowLeft' || e.key === 'ArrowRight') reset(); });
    });
  }

  // ------------------------------------------------------------- the 2-2-2 network with its 12 parameters
  var R = [0, 1];
  var X = [0.5, 0.8], Y = [1, 0];
  function start() { return {W1: [[0.15, -0.2], [0.4, 0.3]], b1: [0.1, -0.1], W2: [[0.5, -0.3], [0.2, 0.6]], b2: [0.05, 0.15]}; }
  function forward(p) {
    var z1 = R.map(function (i) { return p.W1[i][0] * X[0] + p.W1[i][1] * X[1] + p.b1[i]; });
    var h1 = z1.map(sig);
    var z2 = R.map(function (i) { return p.W2[i][0] * h1[0] + p.W2[i][1] * h1[1] + p.b2[i]; });
    var h2 = z2.map(sig);
    var e = R.map(function (i) { return 0.5 * (h2[i] - Y[i]) * (h2[i] - Y[i]); });
    return {z1: z1, h1: h1, z2: z2, h2: h2, e: e, E: e[0] + e[1]};
  }
  function ds(h) { return h * (1 - h); }
  function get(p, q) { return q.j === undefined ? p[q.k][q.i] : p[q.k][q.i][q.j]; }
  function put(p, q, v) { if (q.j === undefined) p[q.k][q.i] = v; else p[q.k][q.i][q.j] = v; }
  function routes(p, q) {
    var f = forward(p), out = [];
    if (q.k === 'W2' || q.k === 'b2') {
      var i = q.i, a = f.h2[i] - Y[i], s = ds(f.h2[i]), last = q.k === 'W2' ? f.h1[q.j] : 1;
      out.push({k: i, factors: [a, s, last], value: a * s * last});
      return {f: f, list: out, total: out[0].value};
    }
    var u = q.i, tail = q.k === 'W1' ? X[q.j] : 1, s1 = ds(f.h1[u]), total = 0;
    R.forEach(function (k) {
      var a2 = f.h2[k] - Y[k], s2 = ds(f.h2[k]), w = p.W2[k][u], v = a2 * s2 * w * s1 * tail;
      out.push({k: k, factors: [a2, s2, w, s1, tail], value: v});
      total += v;
    });
    return {f: f, list: out, total: total};
  }
  function nameOf(q) {
    var l = q.k.charAt(1);
    return q.j === undefined ? 'b^{(' + l + ')}_{' + (q.i + 1) + '}' : 'W^{(' + l + ')}_{' + (q.i + 1) + (q.j + 1) + '}';
  }

  function pickWidget() {
    var svg = $('bpPickSvg'), plot = $('bpPickPlot'), slider = $('bpPickD');
    if (!svg) return;
    var base = start(), sel = {k: 'W1', i: 0, j: 0};
    var CX = {x: 44, z1: 160, h1: 262, z2: 384, h2: 486, e: 588, E: 680}, RY = [100, 216], B_Y = [34, 282], RN = 18;
    var qs = [];
    ['W1', 'W2'].forEach(function (k) { R.forEach(function (i) { R.forEach(function (j) { qs.push({k: k, i: i, j: j}); }); }); });
    ['b1', 'b2'].forEach(function (k) { R.forEach(function (i) { qs.push({k: k, i: i}); }); });
    function same(a, b) { return a.k === b.k && a.i === b.i && a.j === b.j; }

    var chips = $('bpPickChips');
    qs.forEach(function (q) {
      var b = document.createElement('button');
      b.type = 'button'; b.className = 'bp-chip';
      tex(b, nameOf(q));
      b.addEventListener('click', function () { sel = q; draw(); });
      q.chip = b;
      chips.appendChild(b);
    });

    function moved() { var c = start(); put(c, sel, get(c, sel) + (+slider.value)); return c; }
    function seg(p, x1, y1, x2, y2, r1, r2, c, w, arrow) {
      var dx = x2 - x1, dy = y2 - y1, L = Math.sqrt(dx * dx + dy * dy), ux = dx / L, uy = dy / L;
      var ax = x1 + ux * r1, ay = y1 + uy * r1, bx = x2 - ux * r2, by = y2 - uy * r2;
      el('line', {x1: ax, y1: ay, x2: bx, y2: by, stroke: c, 'stroke-width': w}, p);
      if (arrow) {
        var s = 9;
        el('polygon', {points: bx + ',' + by + ' ' + (bx - ux * s - uy * s * 0.55) + ',' + (by - uy * s + ux * s * 0.55) + ' ' + (bx - ux * s + uy * s * 0.55) + ',' + (by - uy * s - ux * s * 0.55), fill: c}, p);
      }
    }
    function drawGraph(cur) {
      clear(svg);
      var f = forward(cur), f0 = forward(base), g = el('g', {}, svg), hot = el('g', {}, svg), top = el('g', {}, svg);
      var r = routes(base, sel), lay1 = sel.k === 'W1' || sel.k === 'b1', rk = {};
      r.list.forEach(function (rt) { rk[rt.k] = true; });
      function pEdge(q, x1, y1, x2, y2, val) {
        var on = same(q, sel);
        var routed = q.k === 'W2' && lay1 && q.j === sel.i && !on;
        if (!routed) seg(g, x1, y1, x2, y2, RN + 2, RN + 3, on ? YELLOW : RULE, on ? 4 : 1.5, true);
        var flat = y1 === y2, t = flat ? 0.42 : 0.3, lx = x1 + (x2 - x1) * t, ly = y1 + (y2 - y1) * t;
        txt(top, lx, flat ? ly - 8 : ly + 4, num(val, 2), {s: 11.5, c: YELT, w: on ? 700 : 600, halo: true});
        var hit = el('line', {x1: x1, y1: y1, x2: x2, y2: y2, stroke: 'transparent', 'stroke-width': 20, 'data-hit': '1', style: 'cursor:pointer'}, top);
        hit.addEventListener('click', function () { sel = q; draw(); });
      }
      R.forEach(function (i) {
        R.forEach(function (j) {
          pEdge({k: 'W1', i: i, j: j}, CX.x, RY[j], CX.z1, RY[i], cur.W1[i][j]);
          pEdge({k: 'W2', i: i, j: j}, CX.h1, RY[j], CX.z2, RY[i], cur.W2[i][j]);
        });
        if (!(lay1 && sel.i === i)) seg(g, CX.z1, RY[i], CX.h1, RY[i], RN + 2, RN + 3, RULE, 1.5, true);
        if (!rk[i]) {
          seg(g, CX.z2, RY[i], CX.h2, RY[i], RN + 2, RN + 3, RULE, 1.5, true);
          seg(g, CX.h2, RY[i], CX.e, RY[i], RN + 2, RN + 3, RULE, 1.5, true);
          seg(g, CX.e, RY[i], CX.E, 158, RN + 2, RN + 7, RULE, 1.5, true);
        }
      });
      // backward routes from E to the chosen parameter
      r.list.forEach(function (rt) {
        var k = rt.k;
        seg(hot, CX.E, 158, CX.e, RY[k], RN + 6, RN + 2, RED, 2.6, true);
        seg(hot, CX.e, RY[k], CX.h2, RY[k], RN + 1, RN + 2, RED, 2.6, true);
        seg(hot, CX.h2, RY[k], CX.z2, RY[k], RN + 1, RN + 2, RED, 2.6, true);
        if (sel.k === 'W1' || sel.k === 'b1') {
          seg(hot, CX.z2, RY[k], CX.h1, RY[sel.i], RN + 1, RN + 2, RED, 2.6, true);
          seg(hot, CX.h1, RY[sel.i], CX.z1, RY[sel.i], RN + 1, RN + 2, RED, 2.6, true);
        }
      });
      function node(cx, cy, s, st, fill, val, vc, changed) {
        el('circle', {cx: cx, cy: cy, r: RN, fill: fill, stroke: st, 'stroke-width': 2.1}, top);
        texLabel(top, cx, cy, s, {s: 12.5, w: 36});
        if (val !== null) txt(top, cx, cy + RN + 14, val, {s: 11.5, c: changed ? '#A02A88' : vc, w: changed ? 700 : 400, halo: true});
      }
      function ch(a, b) { return Math.abs(a - b) > 5e-5; }
      R.forEach(function (i) {
        var a = i + 1;
        node(CX.x, RY[i], 'x_{' + a + '}', BLUE, '#FFFFFF', num(X[i], 1), BLUE, false);
        node(CX.z1, RY[i], 'z^{(1)}_{' + a + '}', YELLOW, '#F4F7EE', num(f.z1[i]), GREENT, ch(f.z1[i], f0.z1[i]));
        node(CX.h1, RY[i], 'h^{(1)}_{' + a + '}', GREEN, '#F4F7EE', num(f.h1[i]), GREENT, ch(f.h1[i], f0.h1[i]));
        node(CX.z2, RY[i], 'z^{(2)}_{' + a + '}', YELLOW, '#F4F7EE', num(f.z2[i]), GREENT, ch(f.z2[i], f0.z2[i]));
        node(CX.h2, RY[i], 'h^{(2)}_{' + a + '}', GREEN, '#F4F7EE', num(f.h2[i]), GREENT, ch(f.h2[i], f0.h2[i]));
        node(CX.e, RY[i], 'e_{' + a + '}', RED, '#F4F7EE', num(f.e[i]), REDT, ch(f.e[i], f0.e[i]));
        ['1', '2'].forEach(function (l) {
          var cx = l === '1' ? CX.z1 : CX.z2, q = {k: 'b' + l, i: i}, on = same(q, sel);
          seg(g, cx, B_Y[i], cx, RY[i], 13, RN + 3, on ? YELLOW : RULE, on ? 4 : 1.5, true);
          var c = el('circle', {cx: cx, cy: B_Y[i], r: 13, fill: '#E9E1C2', stroke: YELLOW, 'stroke-width': on ? 3.4 : 1.8, style: 'cursor:pointer'}, top);
          texLabel(top, cx, B_Y[i], nameOf(q), {s: 10.5, w: 30});
          txt(top, cx + 18, B_Y[i] + 4, num(cur[q.k][i], 2), {s: 11.5, c: YELT, w: on ? 700 : 600, a: 'start', halo: true});
          var hit = el('circle', {cx: cx, cy: B_Y[i], r: 17, fill: 'transparent', style: 'cursor:pointer'}, top);
          hit.addEventListener('click', function () { sel = q; draw(); });
          c.setAttribute('pointer-events', 'none');
        });
      });
      el('circle', {cx: CX.E, cy: 158, r: 23, fill: '#F4F7EE', stroke: RED, 'stroke-width': 2.2}, top);
      texLabel(top, CX.E, 158, 'E', {s: 14, w: 40});
      txt(top, CX.E, 158 + 37, num(f.E), {s: 12, c: ch(f.E, f0.E) ? '#A02A88' : REDT, w: 700, halo: true});
    }

    function drawRoutes() {
      var box = $('bpPickRoutes'), r = routes(base, sel), l1 = sel.k === 'W1' || sel.k === 'b1';
      clear(box);
      var tail = sel.k === 'W1' ? 'x_{' + (sel.j + 1) + '}' : sel.k === 'W2' ? 'h^{(1)}_{' + (sel.j + 1) + '}' : '1';
      function line(cls, html, s, d) {
        var row = document.createElement('div');
        row.className = 'bp-route ' + cls;
        var a = document.createElement('span'); a.className = 'bp-route-name'; a.innerHTML = html;
        var b = document.createElement('span'); b.className = 'bp-route-math'; tex(b, s, d);
        row.appendChild(a); row.appendChild(b); box.appendChild(row);
        return a;
      }
      r.list.forEach(function (rt) {
        var k = rt.k + 1, sym, n = rt.factors.length;
        var nums = rt.factors.map(function (v, ix) {
          if (ix === n - 1 && v === 1) return '1';
          if (ix === n - 1 && sel.k === 'W1') return tn(v, 1);
          if (ix === 2 && l1) return tp(v, 2);
          return tp(v, 4);
        }).join('\\cdot ');
        if (l1) sym = '(h^{(2)}_{' + k + '} - y_{' + k + '})\\,\\sigma\'(z^{(2)}_{' + k + '})\\,W^{(2)}_{' + k + (sel.i + 1) + '}\\,\\sigma\'(z^{(1)}_{' + (sel.i + 1) + '})\\,' + tail;
        else sym = '(h^{(2)}_{' + k + '} - y_{' + k + '})\\,\\sigma\'(z^{(2)}_{' + k + '})\\,' + tail;
        var a = line('', '', '\\begin{gathered}' + sym + '\\\\ = ' + nums + ' = ' + tn(rt.value) + '\\end{gathered}');
        a.textContent = r.list.length > 1 ? 'маршрут: ' : 'жалғыз маршрут';
        if (r.list.length > 1) { var m = document.createElement('span'); tex(m, 'z^{(2)}_{' + k + '}'); a.appendChild(m); }
      });
      var sum = r.list.length > 1 ? tn(r.list[0].value) + ' + ' + tp(r.list[1].value) + ' = ' : '';
      var a2 = line('is-total', '', '\\frac{\\partial E}{\\partial ' + nameOf(sel) + '} = ' + sum + tn(r.total));
      a2.textContent = r.list.length > 1 ? 'маршруттар қосылады' : 'нәтиже';
    }

    var drag = false;
    function drawPlot() {
      clear(plot);
      var r = routes(base, sel), g = r.total, D = +slider.value, E0 = r.f.E;
      var P = {l: 54, r: 348, t: 14, b: 176, x0: -1.5, x1: 1.5};
      function realE(dv) { var q = start(); put(q, sel, get(q, sel) + dv); return forward(q).E; }
      var lo = Infinity, hi = -Infinity, pts = [], i;
      for (i = 0; i <= 120; i++) {
        var dv = P.x0 + (P.x1 - P.x0) * i / 120, v = realE(dv), t = E0 + g * dv;
        pts.push([dv, v]);
        lo = Math.min(lo, v, t); hi = Math.max(hi, v, t);
      }
      var pad = (hi - lo) * 0.1 || 0.01;
      lo -= pad; hi += pad;
      function sx(v) { return P.l + (v - P.x0) / (P.x1 - P.x0) * (P.r - P.l); }
      function sy(v) { return P.b - (v - lo) / (hi - lo) * (P.b - P.t); }
      el('line', {x1: P.l, y1: P.b, x2: P.r, y2: P.b, stroke: GRAY, 'stroke-width': 1.2}, plot);
      el('line', {x1: P.l, y1: P.t, x2: P.l, y2: P.b, stroke: GRAY, 'stroke-width': 1.2}, plot);
      el('line', {x1: sx(0), y1: P.t, x2: sx(0), y2: P.b, stroke: '#E5E1D8', 'stroke-width': 1.2}, plot);
      [-1, 0, 1].forEach(function (v) {
        el('line', {x1: sx(v), y1: P.b, x2: sx(v), y2: P.b + 4, stroke: GRAY}, plot);
        txt(plot, sx(v), P.b + 17, v === 0 ? '0' : num(v, 0), {s: 11.5, c: MUTED});
      });
      var dec = hi - lo < 0.02 ? 4 : 3;
      [lo + pad, hi - pad].forEach(function (v) {
        el('line', {x1: P.l - 4, y1: sy(v), x2: P.l, y2: sy(v), stroke: GRAY}, plot);
        txt(plot, P.l - 7, sy(v) + 4, num(v, dec), {s: 11, c: MUTED, a: 'end'});
      });
      txt(plot, (P.l + P.r) / 2 + 6, P.b + 32, 'Δ жылжуы', {s: 12, c: MUTED});
      el('polyline', {points: pts.map(function (p) { return sx(p[0]).toFixed(1) + ',' + sy(p[1]).toFixed(1); }).join(' '), fill: 'none', stroke: GRAY, 'stroke-width': 2.2}, plot);
      el('line', {x1: sx(P.x0), y1: sy(E0 + g * P.x0), x2: sx(P.x1), y2: sy(E0 + g * P.x1), stroke: RED, 'stroke-width': 2, 'stroke-dasharray': '6 4'}, plot);
      txt(plot, P.l + 6, P.t + 10, 'E', {s: 12, c: MUTED, a: 'start'});
      var LY = P.b + 32;
      el('line', {x1: P.l, y1: LY - 4, x2: P.l + 20, y2: LY - 4, stroke: GRAY, 'stroke-width': 2.2}, plot);
      txt(plot, P.l + 25, LY, 'нақты', {s: 12, c: GRAY, a: 'start'});
      el('line', {x1: P.r - 74, y1: LY - 4, x2: P.r - 54, y2: LY - 4, stroke: RED, 'stroke-width': 2, 'stroke-dasharray': '5 3'}, plot);
      txt(plot, P.r, LY, 'болжам', {s: 12, c: GRAY, a: 'end'});
      var yR = sy(realE(D)), yP = sy(E0 + g * D);
      el('line', {x1: sx(D), y1: yR, x2: sx(D), y2: yP, stroke: '#D83BB9', 'stroke-width': 2.4}, plot);
      el('circle', {cx: sx(D), cy: yP, r: 5, fill: RED, stroke: '#FFFFFF', 'stroke-width': 1.6}, plot);
      el('circle', {cx: sx(D), cy: yR, r: 5.5, fill: GRAY, stroke: '#FFFFFF', 'stroke-width': 1.6}, plot);
      el('circle', {cx: sx(0), cy: sy(E0), r: 4, fill: '#FFFFFF', stroke: GRAY, 'stroke-width': 1.8}, plot);
      plot._sx = P;
    }
    function fromPointer(e) {
      var rect = plot.getBoundingClientRect(), P = plot._sx;
      var vx = (e.clientX - rect.left) / rect.width * 360;
      var v = P.x0 + (vx - P.l) / (P.r - P.l) * (P.x1 - P.x0);
      slider.value = Math.max(-1.5, Math.min(1.5, Math.round(v * 100) / 100));
      draw(true);
    }
    plot.addEventListener('pointerdown', function (e) { drag = true; if (plot.setPointerCapture) plot.setPointerCapture(e.pointerId); fromPointer(e); });
    plot.addEventListener('pointermove', function (e) { if (drag) fromPointer(e); });
    plot.addEventListener('pointerup', function () { drag = false; });

    function draw(light) {
      var D = +slider.value, cur = moved(), f = forward(cur), f0 = forward(base), r = routes(base, sel);
      qs.forEach(function (q) { q.chip.classList.toggle('is-on', same(q, sel)); q.chip.setAttribute('aria-pressed', same(q, sel) ? 'true' : 'false'); });
      drawGraph(cur);
      if (!light) drawRoutes();
      drawPlot();
      setText('bpPickDOut', signed(D, 2));
      tex($('bpPickName'), nameOf(sel));
      var pred = r.total * D, real = f.E - f0.E;
      setText('bpPickVal', num(get(base, sel), 2) + ' → ' + num(get(cur, sel), 2));
      setText('bpPickE', num(f0.E) + ' → ' + num(f.E));
      setText('bpPickPred', signed(pred));
      setText('bpPickReal', signed(real));
    }
    slider.addEventListener('input', function () { draw(true); });
    $('bpPickReset').addEventListener('click', function () { slider.value = 0; draw(true); });
    draw();
  }

  // ------------------------------------------------------------- how the signal changes with depth
  function vanishWidget() {
    var svg = $('bpVanSvg');
    if (!svg) return;
    var N = 4, MAXL = 10, INP = [0.5, 0.8, -0.3, 0.6], TGT = [1, 0, 1, 0];
    var act = 'sig', seed = 7;
    function rng(a) {
      return function () {
        a |= 0; a = a + 0x6D2B79F5 | 0;
        var t = Math.imul(a ^ a >>> 15, 1 | a);
        t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
        return ((t ^ t >>> 14) >>> 0) / 4294967296;
      };
    }
    function weights(sd) {
      var r = rng(sd), out = [];
      function gauss() { return Math.sqrt(-2 * Math.log(1 - r())) * Math.cos(2 * Math.PI * r()); }
      for (var l = 0; l < MAXL; l++) {
        var W = [];
        for (var i = 0; i < N; i++) { W.push([]); for (var j = 0; j < N; j++) W[i].push(gauss() / Math.sqrt(N)); }
        out.push(W);
      }
      return out;
    }
    function norm(v) { return Math.sqrt(v.reduce(function (s, a) { return s + a * a; }, 0)); }
    function fw(z) { return act === 'sig' ? sig(z) : Math.max(0, z); }
    function dfw(z, h) { return act === 'sig' ? h * (1 - h) : (z > 0 ? 1 : 0); }
    function compute(L, scale, sd) {
      var Ws = weights(sd), h = [INP], zs = [], l, i, j;
      for (l = 0; l < L; l++) {
        var z = [];
        for (i = 0; i < N; i++) { var s = 0; for (j = 0; j < N; j++) s += scale * Ws[l][i][j] * h[l][j]; z.push(s); }
        zs.push(z);
        h.push(z.map(fw));
      }
      var delta = new Array(L), slope = new Array(L);
      var last = h[L].map(function (v, k) { return v - TGT[k]; });
      for (l = L - 1; l >= 0; l--) {
        var d1 = dfwAll(zs[l], h[l + 1]);
        slope[l] = d1;
        delta[l] = last.map(function (v, k) { return v * d1[k]; });
        if (l > 0) {
          var nx = [];
          for (j = 0; j < N; j++) { var acc = 0; for (i = 0; i < N; i++) acc += scale * Ws[l][i][j] * delta[l][i]; nx.push(acc); }
          last = nx;
        }
      }
      return {delta: delta, slope: slope, L: L};
    }
    function dfwAll(z, h) { return z.map(function (v, k) { return dfw(v, h[k]); }); }

    var depth = $('bpVanL'), scale = $('bpVanS'), chips = {sig: $('bpVanSig'), relu: $('bpVanRelu')};
    function draw() {
      var L = +depth.value, s = +scale.value, r = compute(L, s, seed);
      setText('bpVanLOut', L); setText('bpVanSOut', num(s, 2));
      chips.sig.classList.toggle('is-on', act === 'sig'); chips.relu.classList.toggle('is-on', act === 'relu');
      chips.sig.setAttribute('aria-pressed', act === 'sig'); chips.relu.setAttribute('aria-pressed', act === 'relu');
      clear(svg);
      var P = {l: 64, r: 700, t: 18, b: 226, zero: 256};
      var vals = r.delta.map(norm), logs = vals.filter(function (v) { return v > 0; }).map(function (v) { return Math.log10(v); });
      var top = Math.max(0, Math.ceil(Math.max.apply(null, logs.concat([0])))), bot = Math.min(-6, Math.floor(Math.min.apply(null, logs.concat([-6]))));
      var step = (top - bot) > 18 ? 6 : (top - bot) > 9 ? 3 : 2;
      function sy(lg) { return P.b - (lg - bot) / (top - bot) * (P.b - P.t); }
      function sx(i) { return L === 1 ? (P.l + P.r) / 2 : P.l + 26 + i / (L - 1) * (P.r - P.l - 52); }
      for (var t = top; t >= bot; t -= step) {
        el('line', {x1: P.l, y1: sy(t), x2: P.r, y2: sy(t), stroke: '#EDEAE2', 'stroke-width': 1}, svg);
        texLabel(svg, P.l - 26, sy(t), '10^{' + t + '}', {s: 11.5, w: 46, c: MUTED});
      }
      el('line', {x1: P.l, y1: P.zero, x2: P.r, y2: P.zero, stroke: '#EDEAE2', 'stroke-width': 1}, svg);
      txt(svg, P.l - 12, P.zero + 4, '0', {s: 11.5, c: MUTED, a: 'end'});
      vals.forEach(function (v, i) { txt(svg, sx(i), P.zero + 22, i + 1, {s: 11.5, c: MUTED}); });
      txt(svg, (P.l + P.r) / 2, P.zero + 40, 'қабат нөмірі (сигнал оңнан солға жүреді)', {s: 12, c: MUTED});
      var path = [];
      vals.forEach(function (v, i) {
        if (v > 0) path.push(sx(i).toFixed(1) + ',' + sy(Math.log10(v)).toFixed(1));
        else { if (path.length > 1) el('polyline', {points: path.join(' '), fill: 'none', stroke: RED, 'stroke-width': 2}, svg); path = []; }
      });
      if (path.length > 1) el('polyline', {points: path.join(' '), fill: 'none', stroke: RED, 'stroke-width': 2}, svg);
      vals.forEach(function (v, i) {
        var cy = v > 0 ? sy(Math.log10(v)) : P.zero;
        el('circle', {cx: sx(i), cy: cy, r: 6, fill: v > 0 ? RED : '#FFFFFF', stroke: v > 0 ? '#FFFFFF' : RED, 'stroke-width': 2}, svg);
        if (i === 0 || i === L - 1) {
          var nb = vals[i === 0 ? 1 : L - 2], below = nb > v, ly = below ? cy + 20 : cy - 12;
          txt(svg, sx(i) + (i === 0 ? -10 : 10), Math.max(P.t + 2, ly), sci(v, 1), {s: 12.5, c: GRAY, w: 700, halo: true, a: i === 0 ? 'start' : 'end'});
        }
        var hit = el('rect', {x: sx(i) - 26, y: P.t, width: 52, height: P.zero - P.t + 26, fill: 'transparent'}, svg);
        hit.addEventListener('pointerenter', function () { showLayer(r, i, vals); });
        hit.addEventListener('click', function () { showLayer(r, i, vals); });
      });
      var a = vals[L - 1], b = vals[0];
      setText('bpVanLast', sci(a, 2));
      setText('bpVanFirst', sci(b, 2));
      var ratio = a > 0 && b > 0 ? b / a : null;
      setText('bpVanRatio', ratio === null ? 'сигнал нөлге айналды' : ratio >= 1 ? 'өсті: ' + times(ratio) + ' ' + razWord(times(ratio)) : 'азайды: ' + times(1 / ratio) + ' ' + razWord(times(1 / ratio)));
      var all = [].concat.apply([], r.slope), mean = all.reduce(function (x, y) { return x + y; }, 0) / all.length, off = all.filter(function (v) { return v < 1e-3; }).length;
      setText('bpVanMean', num(mean, 3));
      setText('bpVanOff', off + ' / ' + all.length);
      setText('bpVanStatus', 'Меңзерді нүктеге апарыңыз: қабат толық көрсетіледі.');
    }
    function showLayer(r, i, vals) {
      var m = r.slope[i].reduce(function (a, b) { return a + b; }, 0) / r.slope[i].length;
      setText('bpVanStatus', 'Қабат нөмірі ' + (i + 1) + ': дельта ұзындығы ' + sci(vals[i], 2) + ', активацияның орташа туындысы ' + num(m, 3) + '.');
    }
    depth.addEventListener('input', draw);
    scale.addEventListener('input', draw);
    chips.sig.addEventListener('click', function () { act = 'sig'; draw(); });
    chips.relu.addEventListener('click', function () { act = 'relu'; draw(); });
    $('bpVanSeed').addEventListener('click', function () { seed += 1; draw(); });
    $('bpVanReset').addEventListener('click', function () { act = 'sig'; seed = 7; depth.value = 10; scale.value = 1; draw(); });
    draw();
  }

  [function () { initWhy({"stageMfw": {"x.0": {"tex": "\\begin{gathered} x^{(0)}_{1} = 0.5 \\\\ \\text{желінің кірісі, берілген сан} \\end{gathered}", "src": []}, "y.0": {"tex": "\\begin{gathered} y_{1} = 1 \\\\ \\text{мақсат, берілген сан} \\end{gathered}", "src": []}, "b1.0": {"tex": "\\begin{gathered} b^{(1)}_{1} = 0.10 \\\\ z^{(1)}_{1}\\text{ түйінінің ығысуы, параметр} \\end{gathered}", "src": []}, "W1.0.0": {"tex": "\\begin{gathered} W^{(1)}_{11} = 0.15 \\\\ x^{(0)}_{1} \\text{ мен } z^{(1)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W1.0.1": {"tex": "\\begin{gathered} W^{(1)}_{12} = -0.20 \\\\ x^{(0)}_{2} \\text{ мен } z^{(1)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "b2.0": {"tex": "\\begin{gathered} b^{(2)}_{1} = 0.05 \\\\ z^{(2)}_{1}\\text{ түйінінің ығысуы, параметр} \\end{gathered}", "src": []}, "W2.0.0": {"tex": "\\begin{gathered} W^{(2)}_{11} = 0.50 \\\\ h^{(1)}_{1} \\text{ мен } z^{(2)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W2.0.1": {"tex": "\\begin{gathered} W^{(2)}_{12} = -0.30 \\\\ h^{(1)}_{2} \\text{ мен } z^{(2)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "z1.0": {"tex": "\\begin{gathered} z^{(1)}_{1} = W^{(1)}_{11}x^{(0)}_{1} + W^{(1)}_{12}x^{(0)}_{2} + b^{(1)}_{1} \\\\ = 0.15\\cdot 0.5 + (-0.20)\\cdot 0.8 + 0.10 = 0.0150 \\end{gathered}", "src": ["W1.0.0", "W1.0.1", "x.0", "x.1", "b1.0"]}, "h1.0": {"tex": "\\begin{gathered} h^{(1)}_{1} = \\sigma(z^{(1)}_{1}) \\\\ = \\frac{1}{1 + e^{-0.0150}} = 0.5037 \\end{gathered}", "src": ["z1.0"]}, "z2.0": {"tex": "\\begin{gathered} z^{(2)}_{1} = W^{(2)}_{11}h^{(1)}_{1} + W^{(2)}_{12}h^{(1)}_{2} + b^{(2)}_{1} \\\\ = 0.50\\cdot 0.5037 + (-0.30)\\cdot 0.5842 + 0.05 = 0.1266 \\end{gathered}", "src": ["W2.0.0", "W2.0.1", "h1.0", "h1.1", "b2.0"]}, "h2.0": {"tex": "\\begin{gathered} h^{(2)}_{1} = \\sigma(z^{(2)}_{1}) \\\\ = \\frac{1}{1 + e^{-0.1266}} = 0.5316 \\end{gathered}", "src": ["z2.0"]}, "d.0": {"tex": "h^{(2)}_{1} - y_{1} = 0.5316 - 1 = -0.4684", "src": ["h2.0", "y.0"]}, "e.0": {"tex": "\\tfrac12\\left(h^{(2)}_{1} - y_{1}\\right)^2 = \\tfrac12 \\cdot (-0.4684)^2 = 0.1097", "src": ["d.0", "h2.0", "y.0"]}, "x.1": {"tex": "\\begin{gathered} x^{(0)}_{2} = 0.8 \\\\ \\text{желінің кірісі, берілген сан} \\end{gathered}", "src": []}, "y.1": {"tex": "\\begin{gathered} y_{2} = 0 \\\\ \\text{мақсат, берілген сан} \\end{gathered}", "src": []}, "b1.1": {"tex": "\\begin{gathered} b^{(1)}_{2} = -0.10 \\\\ z^{(1)}_{2}\\text{ түйінінің ығысуы, параметр} \\end{gathered}", "src": []}, "W1.1.0": {"tex": "\\begin{gathered} W^{(1)}_{21} = 0.40 \\\\ x^{(0)}_{1} \\text{ мен } z^{(1)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W1.1.1": {"tex": "\\begin{gathered} W^{(1)}_{22} = 0.30 \\\\ x^{(0)}_{2} \\text{ мен } z^{(1)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "b2.1": {"tex": "\\begin{gathered} b^{(2)}_{2} = 0.15 \\\\ z^{(2)}_{2}\\text{ түйінінің ығысуы, параметр} \\end{gathered}", "src": []}, "W2.1.0": {"tex": "\\begin{gathered} W^{(2)}_{21} = 0.20 \\\\ h^{(1)}_{1} \\text{ мен } z^{(2)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W2.1.1": {"tex": "\\begin{gathered} W^{(2)}_{22} = 0.60 \\\\ h^{(1)}_{2} \\text{ мен } z^{(2)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "z1.1": {"tex": "\\begin{gathered} z^{(1)}_{2} = W^{(1)}_{21}x^{(0)}_{1} + W^{(1)}_{22}x^{(0)}_{2} + b^{(1)}_{2} \\\\ = 0.40\\cdot 0.5 + 0.30\\cdot 0.8 + (-0.10) = 0.3400 \\end{gathered}", "src": ["W1.1.0", "W1.1.1", "x.0", "x.1", "b1.1"]}, "h1.1": {"tex": "\\begin{gathered} h^{(1)}_{2} = \\sigma(z^{(1)}_{2}) \\\\ = \\frac{1}{1 + e^{-0.3400}} = 0.5842 \\end{gathered}", "src": ["z1.1"]}, "z2.1": {"tex": "\\begin{gathered} z^{(2)}_{2} = W^{(2)}_{21}h^{(1)}_{1} + W^{(2)}_{22}h^{(1)}_{2} + b^{(2)}_{2} \\\\ = 0.20\\cdot 0.5037 + 0.60\\cdot 0.5842 + 0.15 = 0.6013 \\end{gathered}", "src": ["W2.1.0", "W2.1.1", "h1.0", "h1.1", "b2.1"]}, "h2.1": {"tex": "\\begin{gathered} h^{(2)}_{2} = \\sigma(z^{(2)}_{2}) \\\\ = \\frac{1}{1 + e^{-0.6013}} = 0.6459 \\end{gathered}", "src": ["z2.1"]}, "d.1": {"tex": "h^{(2)}_{2} - y_{2} = 0.6459 - 0 = 0.6459", "src": ["h2.1", "y.1"]}, "e.1": {"tex": "\\tfrac12\\left(h^{(2)}_{2} - y_{2}\\right)^2 = \\tfrac12 \\cdot 0.6459^2 = 0.2086", "src": ["d.1", "h2.1", "y.1"]}, "E": {"tex": "E = \\tfrac12\\left\\|\\mathbf h^{(2)} - \\mathbf y\\right\\|^2 = 0.1097 + 0.2086 = 0.3183", "src": ["h2.0", "h2.1", "y.0", "y.1", "e.0", "e.1"]}}, "stageMbw": {"d.0": {"tex": "\\begin{gathered} h^{(2)}_{1} - y_{1} = -0.4684 \\\\ \\text{шығыстың ауытқуы, тура өтуден қалған} \\end{gathered}", "src": []}, "s2.0": {"tex": "\\sigma'(z^{(2)}_{1}) = h^{(2)}_{1}\\left(1 - h^{(2)}_{1}\\right) = 0.5316\\cdot 0.4684 = 0.2490", "src": []}, "s1.0": {"tex": "\\sigma'(z^{(1)}_{1}) = h^{(1)}_{1}\\left(1 - h^{(1)}_{1}\\right) = 0.5037\\cdot 0.4963 = 0.2500", "src": ["h1.0"]}, "h1.0": {"tex": "\\begin{gathered} h^{(1)}_{1} = 0.5037 \\\\ \\text{бірінші қабаттың кэштегі активациясы} \\end{gathered}", "src": []}, "x.0": {"tex": "\\begin{gathered} x^{(0)}_{1} = 0.5 \\\\ \\text{желінің кірісі} \\end{gathered}", "src": []}, "D2.0": {"tex": "\\delta^{(2)}_{1} = \\left(h^{(2)}_{1} - y_{1}\\right)\\sigma'(z^{(2)}_{1}) = (-0.4684)\\cdot 0.2490 = -0.1166", "src": ["d.0", "s2.0"]}, "gb2.0": {"tex": "\\frac{\\partial E}{\\partial b^{(2)}_{1}} = \\delta^{(2)}_{1} = -0.1166", "src": ["D2.0"]}, "gb1.0": {"tex": "\\frac{\\partial E}{\\partial b^{(1)}_{1}} = \\delta^{(1)}_{1} = -0.0072", "src": ["D1.0"]}, "dh1.0": {"tex": "\\begin{gathered} \\frac{\\partial E}{\\partial h^{(1)}_{1}} = W^{(2)}_{11}\\delta^{(2)}_{1} + W^{(2)}_{21}\\delta^{(2)}_{2} \\\\ = 0.50\\cdot (-0.1166) + 0.20\\cdot 0.1477 = -0.0288 \\end{gathered}", "src": ["W2.0.0", "W2.1.0", "D2.0", "D2.1"]}, "D1.0": {"tex": "\\delta^{(1)}_{1} = \\frac{\\partial E}{\\partial h^{(1)}_{1}}\\,\\sigma'(z^{(1)}_{1}) = (-0.0288)\\cdot 0.2500 = -0.0072", "src": ["dh1.0", "s1.0"]}, "W2.0.0": {"tex": "\\begin{gathered} W^{(2)}_{11} = 0.50 \\\\ h^{(1)}_{1} \\text{ мен } z^{(2)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W1.0.0": {"tex": "\\begin{gathered} W^{(1)}_{11} = 0.15 \\\\ x^{(0)}_{1} \\text{ мен } z^{(1)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "gW2.0.0": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{11}} = \\delta^{(2)}_{1}\\, h^{(1)}_{1} = (-0.1166)\\cdot 0.5037 = -0.0588", "src": ["D2.0", "h1.0"]}, "gW1.0.0": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{11}} = \\delta^{(1)}_{1}\\, x^{(0)}_{1} = (-0.0072)\\cdot 0.5 = -0.0036", "src": ["D1.0", "x.0"]}, "W2.0.1": {"tex": "\\begin{gathered} W^{(2)}_{12} = -0.30 \\\\ h^{(1)}_{2} \\text{ мен } z^{(2)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W1.0.1": {"tex": "\\begin{gathered} W^{(1)}_{12} = -0.20 \\\\ x^{(0)}_{2} \\text{ мен } z^{(1)}_{1} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "gW2.0.1": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{12}} = \\delta^{(2)}_{1}\\, h^{(1)}_{2} = (-0.1166)\\cdot 0.5842 = -0.0681", "src": ["D2.0", "h1.1"]}, "gW1.0.1": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{12}} = \\delta^{(1)}_{1}\\, x^{(0)}_{2} = (-0.0072)\\cdot 0.8 = -0.0058", "src": ["D1.0", "x.1"]}, "b2.0": {"tex": "b^{(2)}_{1} = 0.05", "src": []}, "b1.0": {"tex": "b^{(1)}_{1} = 0.10", "src": []}, "d.1": {"tex": "\\begin{gathered} h^{(2)}_{2} - y_{2} = 0.6459 \\\\ \\text{шығыстың ауытқуы, тура өтуден қалған} \\end{gathered}", "src": []}, "s2.1": {"tex": "\\sigma'(z^{(2)}_{2}) = h^{(2)}_{2}\\left(1 - h^{(2)}_{2}\\right) = 0.6459\\cdot 0.3541 = 0.2287", "src": []}, "s1.1": {"tex": "\\sigma'(z^{(1)}_{2}) = h^{(1)}_{2}\\left(1 - h^{(1)}_{2}\\right) = 0.5842\\cdot 0.4158 = 0.2429", "src": ["h1.1"]}, "h1.1": {"tex": "\\begin{gathered} h^{(1)}_{2} = 0.5842 \\\\ \\text{бірінші қабаттың кэштегі активациясы} \\end{gathered}", "src": []}, "x.1": {"tex": "\\begin{gathered} x^{(0)}_{2} = 0.8 \\\\ \\text{желінің кірісі} \\end{gathered}", "src": []}, "D2.1": {"tex": "\\delta^{(2)}_{2} = \\left(h^{(2)}_{2} - y_{2}\\right)\\sigma'(z^{(2)}_{2}) = 0.6459\\cdot 0.2287 = 0.1477", "src": ["d.1", "s2.1"]}, "gb2.1": {"tex": "\\frac{\\partial E}{\\partial b^{(2)}_{2}} = \\delta^{(2)}_{2} = 0.1477", "src": ["D2.1"]}, "gb1.1": {"tex": "\\frac{\\partial E}{\\partial b^{(1)}_{2}} = \\delta^{(1)}_{2} = 0.0300", "src": ["D1.1"]}, "dh1.1": {"tex": "\\begin{gathered} \\frac{\\partial E}{\\partial h^{(1)}_{2}} = W^{(2)}_{12}\\delta^{(2)}_{1} + W^{(2)}_{22}\\delta^{(2)}_{2} \\\\ = (-0.30)\\cdot (-0.1166) + 0.60\\cdot 0.1477 = 0.1236 \\end{gathered}", "src": ["W2.0.1", "W2.1.1", "D2.0", "D2.1"]}, "D1.1": {"tex": "\\delta^{(1)}_{2} = \\frac{\\partial E}{\\partial h^{(1)}_{2}}\\,\\sigma'(z^{(1)}_{2}) = 0.1236\\cdot 0.2429 = 0.0300", "src": ["dh1.1", "s1.1"]}, "W2.1.0": {"tex": "\\begin{gathered} W^{(2)}_{21} = 0.20 \\\\ h^{(1)}_{1} \\text{ мен } z^{(2)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W1.1.0": {"tex": "\\begin{gathered} W^{(1)}_{21} = 0.40 \\\\ x^{(0)}_{1} \\text{ мен } z^{(1)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "gW2.1.0": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{21}} = \\delta^{(2)}_{2}\\, h^{(1)}_{1} = 0.1477\\cdot 0.5037 = 0.0744", "src": ["D2.1", "h1.0"]}, "gW1.1.0": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{21}} = \\delta^{(1)}_{2}\\, x^{(0)}_{1} = 0.0300\\cdot 0.5 = 0.0150", "src": ["D1.1", "x.0"]}, "W2.1.1": {"tex": "\\begin{gathered} W^{(2)}_{22} = 0.60 \\\\ h^{(1)}_{2} \\text{ мен } z^{(2)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "W1.1.1": {"tex": "\\begin{gathered} W^{(1)}_{22} = 0.30 \\\\ x^{(0)}_{2} \\text{ мен } z^{(1)}_{2} \\text{ арасындағы қабырға салмағы} \\end{gathered}", "src": []}, "gW2.1.1": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{22}} = \\delta^{(2)}_{2}\\, h^{(1)}_{2} = 0.1477\\cdot 0.5842 = 0.0863", "src": ["D2.1", "h1.1"]}, "gW1.1.1": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{22}} = \\delta^{(1)}_{2}\\, x^{(0)}_{2} = 0.0300\\cdot 0.8 = 0.0240", "src": ["D1.1", "x.1"]}, "b2.1": {"tex": "b^{(2)}_{2} = 0.15", "src": []}, "b1.1": {"tex": "b^{(1)}_{2} = -0.10", "src": []}}}); }, pickWidget, vanishWidget].forEach(function (fn) {
    try { fn(); } catch (e) { if (window.console) console.error('backprop widget', e); }
  });
})();
</script>
