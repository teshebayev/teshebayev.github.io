<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
</style>
<p class="lead">
  Кітапхана дегеніміз бөтен адам жазған код: ол <code>site-packages</code> ішінде кәдімгі папка болып жатады, ал <code>import</code>-тан кейін атрибуттары мен әдістері бар объектіге айналады. Фреймворк те солай құрылған, бірақ ол бағдарламаңыздың бір бөлігін өзіне алып, кодыңызды өзі шақырады. Мұны бір ғана амалда, матрицаларды көбейтуде көрсетемін және бір-біріне салынған үш циклден scikit-learn-дегі <code>model.fit(X, y)</code>-ке дейін барамын.
</p>

<p>
  <code>import sklearn</code> жолының артында төрт нәрсе тұр: дискідегі файлдар, модульдерді іздеу ережесі, әдістері бар объектілер және кім кімді шақыратыны туралы келісім. Оларды ретімен талдап, әр қадамда не болатынын көрсетемін; мұнда жылдамдық өлшенбейді.
</p>

<p>
  Жоспар мынадай. Алдымен екі матрицаны таза Python-да көбейтемін. Содан кейін функцияны бөлек файлға шығарып, <code>import</code> не істейтінін қараймын. Одан соң NumPy орнатып, оның коды дискінің қай жерінде жатқанын табамын. Кейін <code>ndarray</code> объектісін және <code>A @ B</code> шақыруы жүретін жолды талдаймын. Соңында сызықтық регрессияны екі рет оқытамын: NumPy-да қолмен және scikit-learn объектісімен. Сонда кітапхана қандай жұмысты өзіне алатыны және оның объектісі қалай құрылғаны көрінеді.
</p>

<div class="semantic-key" aria-label="Мақаладағы түс белгілері">
  <span><i style="background:#3576C0"></i>деректер, файлдар, сіздің код</span> <span><i style="background:#C29E08"></i>амал мен параметр</span> <span><i style="background:#73B222"></i>нәтиже, кітапхананың дайыны</span> <span><i style="background:#C30B0A"></i>қате мен градиент</span>
</div>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, тек жарық бөлікке қараңыз. Блоктардың орны қадамнан қадамға өзгермейді. Әр қадам батырмалардың астында түсіндірілген. Пернетақтадағы ← → көрсеткілері көрініс фокуста тұрғанда жұмыс істейді.
</div>

<h2 id="part-1">1-бөлім. Матрицаларды қолмен көбейту</h2>

<p>
  Басында ешқандай кітапхана жоқ. Тек Python, тізімдер мен циклдер бар. Матрицаны жолдар тізімі ретінде сақтаймын: <code>A[i]</code> бір жолды, <code>A[i][k]</code> <code>i</code>-жол мен <code>k</code>-бағандағы санды білдіреді.
</p>

<p>
  Көбейту ережесі біреу: нәтиженің <code>i</code>-жолы мен <code>j</code>-бағанындағы элемент сол жақ матрицаның <code>i</code>-жолы мен оң жақ матрицаның <code>j</code>-бағанының <strong>скаляр көбейтіндісіне</strong> тең. Жұп-жұбымен көбейтіп, қосамыз:
</p>

<div class="math-display" data-tex="C_{ij} = \sum_{k=1}^{m} A_{ik}\,B_{kj}"></div>

<p>
  Пішін ережесі де осыдан шығады: <code>A</code> жолы мен <code>B</code> бағанының ұзындығы бірдей, <code>m</code> болуы керек. <code>A</code> пішіні <span class="math-inline" data-tex="n\times m"></span>, ал <code>B</code> пішіні <span class="math-inline" data-tex="m\times p"></span> болса, нәтиже пішіні <span class="math-inline" data-tex="n\times p"></span> болады. Менің матрицаларым:
</p>

<div class="math-display" data-tex="A = \begin{bmatrix} 1 &amp; 2 &amp; 0 \\ 3 &amp; -1 &amp; 2 \end{bmatrix}, \qquad B = \begin{bmatrix} 2 &amp; 1 \\ 0 &amp; 1 \\ 1 &amp; -1 \end{bmatrix}"></div>

<p>Олардан <code>C</code> қалай шығатынын және бұл ереженің кодқа қалай айналатынын қадамдап қарайық.</p>

<div class="stage" id="stageMatmul" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 500" role="img" aria-label="2-ге 3 матрицаны 3-ке 2 матрицаға көбейту және бір-біріне салынған үш циклі бар код">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .cell { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #mm .cellc { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.5; stroke-dasharray: 4 3; }
    #mm .cg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mm .sgn { font-size: 30px; fill: #5E5850; }
    #mm .hl { fill: none; stroke: #C29E08; stroke-width: 3; }
    #mm .code { font-family: "Courier New", Courier, monospace; font-size: 14px; fill: #111111; }
    #mm .codebox { fill: #F4F2EC; stroke: #3576C0; stroke-width: 1.5; }
    #mm .kbg { fill: #FFF3C4;  stroke: #C29E08; stroke-width: 1.2; }
    #mm .fbg { fill: #CDEBB0;  stroke: #73B222; stroke-width: 1.2; }
    #mm .gtx { font-size: 14px; fill: #5a8c1c; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="mats">
    <foreignObject x="63" y="113.9" width="122" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="A \cdot  2\times 3"></div></foreignObject>
    <rect x="40" y="150" width="56" height="56" class="cell"/>
    <rect x="96" y="150" width="56" height="56" class="cell"/>
    <rect x="152" y="150" width="56" height="56" class="cell"/>
    <rect x="40" y="206" width="56" height="56" class="cell"/>
    <rect x="96" y="206" width="56" height="56" class="cell"/>
    <rect x="152" y="206" width="56" height="56" class="cell"/>
    <foreignObject x="43" y="156.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
    <foreignObject x="99" y="156.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
    <foreignObject x="155" y="156.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <foreignObject x="43" y="212.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="3"></div></foreignObject>
    <foreignObject x="91.5" y="212.8" width="65" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="-1"></div></foreignObject>
    <foreignObject x="155" y="212.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
    <text x="239" y="216" class="sgn" text-anchor="middle">·</text>
    <foreignObject x="265" y="85.9" width="122" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="B \cdot  3\times 2"></div></foreignObject>
    <rect x="270" y="122" width="56" height="56" class="cell"/>
    <rect x="326" y="122" width="56" height="56" class="cell"/>
    <rect x="270" y="178" width="56" height="56" class="cell"/>
    <rect x="326" y="178" width="56" height="56" class="cell"/>
    <rect x="270" y="234" width="56" height="56" class="cell"/>
    <rect x="326" y="234" width="56" height="56" class="cell"/>
    <foreignObject x="273" y="128.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
    <foreignObject x="329" y="128.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
    <foreignObject x="273" y="184.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <foreignObject x="329" y="184.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
    <foreignObject x="273" y="240.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
    <foreignObject x="321.5" y="240.8" width="65" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="-1"></div></foreignObject>
    <text x="414" y="216" class="sgn" text-anchor="middle">=</text>
    <foreignObject x="440" y="113.9" width="122" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="C \cdot  2\times 2"></div></foreignObject>
    <rect x="445" y="150" width="56" height="56" class="cellc"/>
    <rect x="501" y="150" width="56" height="56" class="cellc"/>
    <rect x="445" y="206" width="56" height="56" class="cellc"/>
    <rect x="501" y="206" width="56" height="56" class="cellc"/>
  </g>
  <g data-key="shape" data-only="1">
    <foreignObject x="40" y="331.8" width="454" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:400" data-tex="(2\times 3)\cdot(3\times 2) \;\to\; (2\times 2)"></div></foreignObject>
    <foreignObject x="40" y="370.5" width="681" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>ішкі өлшемдер сәйкес келуі керек: <span data-tex="3 = 3"></span>; сыртқылары <span data-tex="C"></span> пішінін береді</span></div></foreignObject>
  </g>
  <g data-key="rc00" data-only="1">
    <rect x="37" y="147" width="174" height="62" rx="4" class="hl"/>
    <rect x="267" y="119" width="62" height="174" rx="4" class="hl"/>
  </g>
  <g data-key="f00" data-only="1">
    <foreignObject x="40" y="331.8" width="454" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:400" data-tex="C[0][0] = 1\cdot 2 + 2\cdot 0 + 0\cdot 1 = 2"></div></foreignObject>
    <foreignObject x="40" y="370.5" width="671" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="A"></span> матрицасының <span data-tex="0"></span>-жолы <span data-tex="B"></span> матрицасының <span data-tex="0"></span>-бағанымен жүреді: үш көбейту, бір қосынды</span></div></foreignObject>
  </g>
  <g data-key="c00">
    <rect x="445" y="150" width="56" height="56" class="cg"/>
    <foreignObject x="448" y="156.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
  </g>
  <g data-key="rc11" data-only="1">
    <rect x="37" y="203" width="174" height="62" rx="4" class="hl"/>
    <rect x="323" y="119" width="62" height="174" rx="4" class="hl"/>
  </g>
  <g data-key="f11" data-only="1">
    <foreignObject x="40" y="331.8" width="540" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:400" data-tex="C[1][1] = 3\cdot 1 + (-1)\cdot 1 + 2\cdot (-1) = 0"></div></foreignObject>
    <foreignObject x="40" y="370.5" width="590" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>нөл қате емес: <span data-tex="+3"></span>, <span data-tex="-1"></span> және <span data-tex="-2"></span> үлестері бірін-бірі жойды</span></div></foreignObject>
  </g>
  <g data-key="c11">
    <rect x="501" y="206" width="56" height="56" class="cg"/>
    <foreignObject x="504" y="212.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
  </g>
  <g data-key="crest">
    <rect x="501" y="150" width="56" height="56" class="cg"/>
    <foreignObject x="504" y="156.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="3"></div></foreignObject>
    <rect x="445" y="206" width="56" height="56" class="cg"/>
    <foreignObject x="448" y="212.8" width="50" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#111111;font-weight:400" data-tex="8"></div></foreignObject>
    <foreignObject x="40" y="420.5" width="852" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>барлығы <span data-tex="n \cdot p \cdot m = 2 \cdot 2 \cdot 3 = 12"></span> көбейту, <span data-tex="C"></span> матрицасының төрт ұяшығының әрқайсысына үштен</span></div></foreignObject>
  </g>
  <rect x="605" y="90" width="335" height="252" rx="8" class="codebox"/>
  <g data-key="kline" data-only="1">
    <rect x="612" y="251" width="321" height="42" rx="4" class="kbg"/>
  </g>
  <g data-key="fn" data-only="1">
    <rect x="612" y="102" width="321" height="22" rx="4" class="fbg"/>
    <text x="612" y="370" class="gtx">def атау береді: енді мұны қайта шақыруға болады</text>
  </g>
  <g data-key="code">
    <text x="620" y="118" class="code">def matmul(A, B):</text>
    <text x="620" y="139" class="code">    n, m = len(A), len(B)</text>
    <text x="620" y="160" class="code">    p = len(B[0])</text>
    <text x="620" y="181" class="code">    C = [[0]*p for _ in range(n)]</text>
    <text x="620" y="202" class="code">    for i in range(n):</text>
    <text x="620" y="223" class="code">        for j in range(p):</text>
    <text x="620" y="244" class="code">            s = 0</text>
    <text x="620" y="265" class="code">            for k in range(m):</text>
    <text x="620" y="286" class="code">                s += A[i][k]*B[k][j]</text>
    <text x="620" y="307" class="code">            C[i][j] = s</text>
    <text x="620" y="328" class="code">    return C</text>
  </g>
  <text x="40" y="486" class="legend">көк: деректер · сары жиек: қазір көбейтіліп жатқан жол мен баған · жасыл: C-нің дайын ұяшығы</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mats" data-focus="mats">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Екі матрица тізімдер тізімі ретінде сақталады</h4>
      <p>Python-да кіріктірілген «матрица» типі жоқ. <code>A = [[1, 2, 0], [3, -1, 2]]</code> әрқайсысында үш сан бар екі жолдан тұратын тізім. Оң жақтағы бос, үзік сызықты <code>C</code>-ні әлі толтыру керек.</p>
    </div>
    <div class="step-panel" data-on="mats shape" data-focus="shape">
      <div class="step-kicker">2-қадам · пішін ережесі</div>
      <h4>Нәтиженің пішіні алдын ала белгілі</h4>
      <p><code>A</code>-ның ұзындығы 3 болатын жолы <code>B</code>-ның ұзындығы 3 болатын бағанына көбейтіледі, сондықтан ішкі өлшемдер сәйкес келуі керек. Нәтиженің жол саны <code>A</code>-дағыдай, баған саны <code>B</code>-дағыдай: <span class="math-inline" data-tex="2\times 2"></span> шығады.</p>
    </div>
    <div class="step-panel" data-on="mats rc00 f00 c00" data-focus="rc00 f00 c00">
      <div class="step-kicker">3-қадам · бір ұяшық</div>
      <h4><span class="math-inline" data-tex="C[0][0]"></span> ұяшығы: 0-жол мен 0-баған</h4>
      <p><code>A</code>-ның бірінші жолын және <code>B</code>-ның бірінші бағанын алып, жұп-жұбымен көбейтіп, қосамыз.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · басынан аяғына дейін сол деректер</div>
        <div class="worked-trace">
          <div class="worked-trace-title">k бойынша қосындыны жазамыз</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">k = 0</div>
            <div class="math-display worked-trace-math" data-tex="A_{00}B_{00} = 1\cdot 2 = 2"></div>
            <div class="worked-trace-note">жинақталған қосынды s = 2</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">k = 1</div>
            <div class="math-display worked-trace-math" data-tex="A_{01}B_{10} = 2\cdot 0 = 0"></div>
            <div class="worked-trace-note">s = 2</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">k = 2</div>
            <div class="math-display worked-trace-math" data-tex="A_{02}B_{20} = 0\cdot 1 = 0"></div>
            <div class="worked-trace-note">s = 2 → C[0][0]-ге жазамыз</div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бұл ұяшықта тек бірінші қосылғыш жұмыс істейді: <code>A</code> жолы мен <code>B</code> бағанындағы нөлдер қалғандарын өшірді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="mats c00 rc11 f11 c11" data-focus="rc11 f11 c11">
      <div class="step-kicker">4-қадам · тағы бір ұяшық</div>
      <h4><span class="math-inline" data-tex="C[1][1] = 0"></span> ұяшығы</h4>
      <p><code>A</code>-ның екінші жолы <code>[3, −1, 2]</code>, <code>B</code>-ның екінші бағаны <code>[1, 1, −1]</code>. 3, −1 және −2 көбейтінділерінің қосындысы дәл нөлге тең.</p>
      <div class="callout-blue">
        <strong>Бұл мысал не үшін керек:</strong> нөл кейін екі нұсқада да, циклдерде де, NumPy-да да шығады. Егер бір жерде шықпаса, қате арифметикада емес, кодта болғаны.
      </div>
    </div>
    <div class="step-panel" data-on="mats c00 c11 crest" data-focus="crest">
      <div class="step-kicker">5-қадам · нәтиже</div>
      <h4>Төрт ұяшықтың бәрі: C = [[2, 3], [8, 0]]</h4>
      <p>Қалған ұяшықтар да солай есептеледі: <code>C[0][1] = 1·1 + 2·1 + 0·(−1) = 3</code>, <code>C[1][0] = 3·2 + (−1)·0 + 2·1 = 8</code>. Әр ұяшыққа жолдың ұзындығына сай үш көбейту кетті.</p>
    </div>
    <div class="step-panel" data-on="mats c00 c11 crest code kline" data-focus="code kline">
      <div class="step-kicker">6-қадам · код</div>
      <h4>Ереже бір-біріне салынған үш циклге айналады</h4>
      <p><code>i</code> мен <code>j</code> бойынша сыртқы циклдер <code>C</code> ұяшығын таңдайды. <code>k</code> бойынша ішкі цикл (сары түспен белгіленген) 3-қадамдағы скаляр көбейтіндіні есептейді: жол мен бағанды аралап өтіп, қосындыны <code>s</code>-ке жинайды.</p>
    </div>
    <div class="step-panel" data-on="mats c00 c11 crest code fn" data-focus="code fn">
      <div class="step-kicker">7-қадам · орау</div>
      <h4>Кітапхана осындай функциялардан тұрады</h4>
      <p><code>def matmul(A, B):</code> жолы осының бәріне атау берді. Енді үш цикл туралы ойлаудың қажеті жоқ: <code>matmul(A, B)</code> деп жазу жеткілікті. Кітапхана да солай құрылған: ол функциялар мен кластар жиыны, олардың атауларының артында циклдер, пішінді тексеру және жадпен жұмыс тұр.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p><code>matmul.py</code> файлы толығымен мынадай:</p>

<pre><code># C:\Users\work\proj\matmul.py
def matmul(A, B):
    n, m = len(A), len(B)
    p = len(B[0])
    C = [[0] * p for _ in range(n)]
    for i in range(n):
        for j in range(p):
            s = 0
            for k in range(m):
                s += A[i][k] * B[k][j]
            C[i][j] = s
    return C

A = [[1, 2, 0], [3, -1, 2]]
B = [[2, 1], [0, 1], [1, -1]]
print(matmul(A, B))</code></pre>

<p>
  Іске қосқанда <code>python</code> интерпретаторы файлды оқып, жоғарыдан төмен қарай орындайды:
</p>

<pre><code>C:\Users\work\proj&gt; python matmul.py
[[2, 3], [8, 0]]</code></pre>

<div class="callout-yellow">
  <strong>Мұнда не жетіспейді:</strong> функция пішіндерді тексермейді. Үш жолдың орнына екі жолы бар <code>B</code> берсеңіз, ол циклдердің ішінде бір жерде <code>IndexError</code> қатесімен құлайды, ал хабарламадан не дұрыс емес екені түсініксіз. Кітапхана пішіндерді сіз үшін тексеріп, түсінікті қате шығарады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> матрицаларды көбейтуді бір-біріне салынған үш цикл есептейді, ал мақаланың қалған бөлігі оларды өзіңіз жазбаудың әртүрлі тәсілдерін көрсетеді.
</div>

<hr>

<h2 id="part-2">2-бөлім. Модуль: import не істейді</h2>

<p>
  <code>matmul</code> функциясы бірнеше скриптке керек болады. Оны бөлек <code>mylinalg.py</code> файлына шығарамын, ал негізгі скриптте бір жолмен қосамын. Жоба папкасы енді мынадай:
</p>

<pre><code>C:\Users\work\proj\
├── mylinalg.py     ← def matmul(A, B): ...   (тек функция, print жоқ)
└── main.py</code></pre>

<pre><code># main.py
import mylinalg

A = [[1, 2, 0], [3, -1, 2]]
B = [[2, 1], [0, 1], [1, -1]]
C = mylinalg.matmul(A, B)
print(C)                    # [[2, 3], [8, 0]]
print(type(mylinalg))       # &lt;class 'module'&gt;
print(mylinalg.__file__)    # C:\Users\work\proj\mylinalg.py</code></pre>

<p>
  <code>import</code> арқылы қосылатын Python коды бар файл <strong>модуль</strong> деп аталады. Модульдері және <code>__init__.py</code> файлы бар папка <strong>пакет</strong> деп аталады. Тілде <strong>«кітапхана»</strong> деген бөлек ұғым жоқ: басқа біреу жазған және ортақ бір есепті шешетін пакетті осылай атайды. Интерпретатор үшін менің <code>mylinalg</code> модулім мен бөтен <code>numpy</code> арасында айырма жоқ.
</p>

<p>
  <code>import mylinalg</code> жолы жариялау сияқты көрінеді, бірақ шын мәнінде бұл үш қадамнан тұратын әрекет: файлды <em>табу</em>, оны <em>орындау</em> және нәтижені атаумен <em>байланыстыру</em>. Қадамдап қарайық.
</p>

<div class="stage" id="stageImport" tabindex="0">
  <div class="stage-figure">
<svg id="im" viewBox="0 0 960 520" role="img" aria-label="import файлды sys.path бойынша қалай тауып, орындап, модуль объектісін қалай жасайды">
  <style>
    #im { font-family: Helvetica, Arial, sans-serif; }
    #im .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #im .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #im .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #im .ttl { font-size: 16px; fill: #111111; font-weight: 700; }
    #im .code { font-family: "Courier New", Courier, monospace; font-size: 15px; fill: #111111; }
    #im .mono { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #im .row { fill: #FFFFFF; stroke: #C8C3B6; stroke-width: 1; }
    #im .cap { font-size: 13px; fill: #5E5850; }
    #im .elbl { font-size: 13px; fill: #5E5850; }
    #im .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #im .hitr { fill: #F0FAF0; stroke: #73B222; stroke-width: 2; }
    #im .spr { fill: none; stroke: #3576C0; stroke-width: 2.5; }
    #im .spt { font-size: 14px; fill: #2a5e9b; }
    #im .err { font-size: 14px; fill: #C30B0A; }
    #im .dot { fill: none; stroke: #C29E08; stroke-width: 2; }
    #im .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="im-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="main">
    <rect x="40" y="80" width="270" height="150" rx="8" class="bx"/>
    <text x="54" y="106" class="ttl">main.py</text>
    <text x="54" y="142" class="code">import mylinalg</text>
    <text x="54" y="170" class="code">C = mylinalg.matmul(A, B)</text>
    <text x="54" y="198" class="code">print(C)</text>
  </g>
  <g data-key="syspath">
    <rect x="370" y="80" width="260" height="210" rx="8" class="bx"/>
    <text x="384" y="106" class="ttl">sys.path: қайдан іздеу</text>
    <rect x="378" y="122" width="244" height="30" rx="4" class="row"/>
    <rect x="378" y="158" width="244" height="30" rx="4" class="row"/>
    <rect x="378" y="194" width="244" height="30" rx="4" class="row"/>
    <rect x="378" y="230" width="244" height="30" rx="4" class="row"/>
    <text x="386" y="142" class="mono">[0] C:\Users\work\proj</text>
    <text x="386" y="178" class="mono">[1] …\Python312\DLLs</text>
    <text x="386" y="214" class="mono">[2] …\Python312\Lib</text>
    <text x="386" y="250" class="mono">[3] …\Lib\site-packages</text>
    <text x="384" y="280" class="cap">тізім қысқартылған; реті = басымдық</text>
  </g>
  <g data-key="a1">
    <line x1="310" y1="137" x2="366" y2="137" class="edge" marker-end="url(#im-arw)"/>
    <text x="338" y="128" class="elbl" text-anchor="middle">іздейміз</text>
  </g>
  <g data-key="hit">
    <rect x="378" y="122" width="244" height="30" rx="4" class="hitr"/>
    <text x="386" y="142" class="mono">[0] C:\Users\work\proj</text>
    <line x1="622" y1="137" x2="686" y2="137" class="edge" marker-end="url(#im-arw)"/>
    <text x="656" y="128" class="elbl" text-anchor="middle">таптық</text>
  </g>
  <g data-key="file">
    <rect x="690" y="80" width="240" height="110" rx="8" class="bx"/>
    <text x="704" y="106" class="ttl">mylinalg.py</text>
    <text x="704" y="142" class="mono">def matmul(A, B):</text>
    <text x="704" y="166" class="mono">    ...үш цикл...</text>
  </g>
  <g data-key="module">
    <line x1="810" y1="190" x2="810" y2="246" class="edge" marker-end="url(#im-arw)"/>
    <text x="820" y="224" class="elbl">орындадық</text>
    <rect x="690" y="250" width="240" height="140" rx="8" class="bg"/>
    <text x="704" y="276" class="ttl">модуль объектісі</text>
    <text x="704" y="308" class="mono">.matmul   → функция</text>
    <text x="704" y="334" class="mono">.__name__ → 'mylinalg'</text>
    <text x="704" y="360" class="mono">.__file__ → …\mylinalg.py</text>
  </g>
  <g data-key="bind">
    <path d="M 690 345 L 175 345 L 175 234" class="edge" marker-end="url(#im-arw)"/>
    <text x="190" y="336" class="elbl">mylinalg атауы → осы объект</text>
    <rect x="159" y="153" width="14" height="24" rx="3" class="dot"/>
  </g>
  <g data-key="cache">
    <rect x="370" y="380" width="260" height="80" rx="8" class="by"/>
    <text x="384" y="406" class="ttl">sys.modules: кэш</text>
    <text x="384" y="438" class="mono">'mylinalg' → модуль объектісі</text>
    <path d="M 760 390 L 760 420 L 634 420" class="edge" marker-end="url(#im-arw)"/>
    <text x="646" y="446" class="elbl">сақтадық</text>
  </g>
  <g data-key="sp" data-only="1">
    <rect x="376" y="228" width="248" height="34" rx="5" class="spr"/>
    <text x="40" y="418" class="spt">[3] site-packages: pip орнатқан</text>
    <text x="40" y="440" class="spt">кітапханаларды осында салады</text>
  </g>
  <g data-key="err" data-only="1">
    <text x="188" y="272" class="err">ешбір папкада жоқ →</text>
    <text x="188" y="294" class="err">ModuleNotFoundError</text>
  </g>
  <text x="40" y="506" class="legend">көк: файлдар мен жолдар · жасыл: жасалған объект · сары: интерпретатордың қызметтік кестесі</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="main" data-focus="main">
      <div class="step-kicker">1-қадам · сұрау</div>
      <h4>import кәдімгі команда сияқты орындалады</h4>
      <p>Интерпретатор <code>main.py</code>-ді жоғарыдан төмен қарай орындайды. <code>import mylinalg</code>-ке жеткенде ол тоқтайды: модуль жүктелмейінше, келесі жол орындалмайды.</p>
    </div>
    <div class="step-panel" data-on="main syspath a1" data-focus="syspath a1">
      <div class="step-kicker">2-қадам · іздеу</div>
      <h4>Python sys.path папкаларын ретімен қарап шығады</h4>
      <p><code>sys.path</code> жолдардың (string) кәдімгі тізімін сақтайды. Онда бірінші болып іске қосылған скрипттің папкасы, одан кейін Python-ның стандартты кітапханасы мен <code>site-packages</code> тұр. Әр папкадан <code>mylinalg.py</code> файлы немесе <code>mylinalg\</code> пакет-папкасы ізделеді.</p>
    </div>
    <div class="step-panel" data-on="main syspath a1 hit file" data-focus="hit file">
      <div class="step-kicker">3-қадам · табылды</div>
      <h4>Бірінші сәйкестік жеңеді</h4>
      <p>Файл бірден <code>[0]</code> папкасында, скрипттің жанында табылды. Іздеу одан әрі жүрмейді. Бұл ереже 3-бөлімде керек болады: скрипттің жанындағы бөтен кітапхана аттас файл кітапхананың өзін жауып қалады.</p>
    </div>
    <div class="step-panel" data-on="main syspath a1 hit file module" data-focus="module">
      <div class="step-kicker">4-қадам · орындау</div>
      <h4>Файл орындалады, онда анықталғанның бәрі атрибутқа айналады</h4>
      <p>Python типі <code>module</code> болатын бос объект жасап, оның ішінде <code>mylinalg.py</code>-ді жоғарыдан төмен қарай орындайды. <code>def matmul</code> жолы функция-объект жасайды, ол модульде <code>.matmul</code> атрибуты болып қалады. Қызметтік <code>__name__</code> мен <code>__file__</code> атрибуттарын интерпретатор өзі қосады.</p>
    </div>
    <div class="step-panel" data-on="main syspath a1 hit file module bind" data-focus="bind main">
      <div class="step-kicker">5-қадам · байланыстыру</div>
      <h4>main.py-дегі mylinalg атауы объектіні көрсетеді</h4>
      <p>Импорттан кейін <code>mylinalg</code> кәдімгі айнымалыға айналады, <code>A</code> немесе <code>B</code> сияқты. <code>mylinalg.matmul</code> ішіндегі нүкте «объектінің атрибутын ал» дегенді білдіреді. Кейін <code>np.array</code>, <code>A.shape</code> және <code>model.fit</code> дәл осы механизммен жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="main syspath a1 hit file module bind cache" data-focus="cache">
      <div class="step-kicker">6-қадам · кэш</div>
      <h4>Екінші import файлды қайта оқымайды</h4>
      <p>Дайын модуль <code>sys.modules</code> сөздігіне жазылады. Бағдарламаның кез келген басқа файлы <code>import mylinalg</code> десе, Python объектіні бірден кэштен береді: модуль коды бір іске қосуда бір рет орындалады.</p>
    </div>
    <div class="step-panel" data-on="main syspath a1 hit file module bind cache sp err" data-focus="sp err">
      <div class="step-kicker">7-қадам · бөтен код</div>
      <h4>Файл жанында болмаса, іздеу site-packages-ке жетеді</h4>
      <p><code>import numpy</code> үшін скрипттің жанынан да, стандартты кітапханадан да ештеңе табылмайды. Енді <code>site-packages</code> қалды: <code>pip</code> орнатылған пакеттерді сонда салады. Пакет ол жерде де болмаса, <code>ModuleNotFoundError</code> шығады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Мұның бәрін өзіңіз тексере аласыз:
</p>

<pre><code>&gt;&gt;&gt; import sys, mylinalg
&gt;&gt;&gt; sys.path[0]
'C:\\Users\\work\\proj'
&gt;&gt;&gt; 'mylinalg' in sys.modules
True
&gt;&gt;&gt; [name for name in dir(mylinalg) if not name.startswith('_')]
['matmul']</code></pre>

<div class="callout-blue">
  <strong>__pycache__ папкасы қайдан пайда болады:</strong> бірінші импорттан кейін қасында <code>__pycache__\mylinalg.cpython-312.pyc</code> пайда болады. Онда байткод жатыр: бұл талданып қойған Python мәтіні (әлі машиналық код емес), интерпретатор оны келесі іске қосқанда файлды қайта талдамау үшін сақтайды. Оны өшіруге болады, қауіпсіз.
</div>

<div class="callout-yellow">
  <strong>Модульдерде неге <code>if __name__ == "__main__":</code> деп жазады:</strong> импорт кезінде файл толығымен орындалады. <code>mylinalg.py</code> ішінде <code>print(matmul(A, B))</code> жолын қалдырсаңыз, ол <code>import</code> кезінде де орындалады. Осы тексерудің астындағы код файл тікелей іске қосылғанда ғана орындалады: сонда <code>__name__</code> мәні <code>"__main__"</code>, ал импортта <code>"mylinalg"</code> болады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> import файлды <code>sys.path</code> тізімі бойынша тауып, орындап, модуль объектісін береді; интерпретатор үшін кітапхананың мұндай модульден айырмасы жоқ, тек оны сіз жазбағансыз және ол <code>site-packages</code> ішінде жатыр.
</div>

<hr>

<h2 id="part-3">3-бөлім. pip install numpy: код қайдан келеді және қайда жатады</h2>

<p>
  Енді бөтен кітапхана. Алдымен жобаға <strong>виртуалды орта</strong> жасаймын: бұл <code>site-packages</code> папкасының бөлек көшірмесі, соның арқасында осы жобаның пакеттері басқаларымен араласпайды. Содан кейін оған NumPy орнатамын:
</p>

<pre><code>C:\Users\work\proj&gt; python -m venv .venv
C:\Users\work\proj&gt; .venv\Scripts\activate
(.venv) C:\Users\work\proj&gt; pip install numpy
Collecting numpy
  Downloading numpy-2.3.3-cp312-cp312-win_amd64.whl
Installing collected packages: numpy
Successfully installed numpy-2.3.3</code></pre>

<p>
  Мұнда үш қатысушы бар. <strong>pip</strong> пакеттерді орнатады; оның өзі де Python-да жазылған және сол <code>site-packages</code> ішінде жатыр. <strong>PyPI</strong> (pypi.org) авторлар пакеттерін жариялайтын ашық каталог. <strong>Wheel</strong> (<code>.whl</code> файлы) пакет жеткізілетін формат: ол Python-ның нақты нұсқасы мен операциялық жүйеге жиналған, ішінде дайын файлдары бар zip-архив.
</p>

<div class="stage" id="stagePip" tabindex="0">
  <div class="stage-figure">
<svg id="pp" viewBox="0 0 960 560" role="img" aria-label="pip numpy wheel файлын PyPI-ден жүктеп, site-packages ішіне ашады; numpy папкасында не жатыр">
  <style>
    #pp { font-family: Helvetica, Arial, sans-serif; }
    #pp .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #pp .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #pp .bw  { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.6; }
    #pp .ttl { font-size: 16px; fill: #111111; font-weight: 700; }
    #pp .mono { font-family: "Courier New", Courier, monospace; font-size: 14px; fill: #111111; }
    #pp .mono13 { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #pp .cap { font-size: 13px; fill: #5E5850; }
    #pp .elbl { font-size: 13px; fill: #5E5850; }
    #pp .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #pp .note { font-size: 13.5px; fill: #111111; }
    #pp .hg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.2; }
    #pp .hy { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.2; }
    #pp .hb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.2; }
    #pp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="pp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="cmd">
    <rect x="30" y="80" width="220" height="90" rx="8" class="bx"/>
    <text x="44" y="106" class="ttl">терминал</text>
    <text x="44" y="142" class="mono">&gt; pip install numpy</text>
  </g>
  <g data-key="pypi">
    <line x1="250" y1="125" x2="296" y2="125" class="edge" marker-end="url(#pp-arw)"/>
    <rect x="300" y="80" width="200" height="90" rx="8" class="by"/>
    <text x="400" y="114" class="ttl" text-anchor="middle">PyPI</text>
    <text x="400" y="140" class="cap" text-anchor="middle">pypi.org · пакеттер каталогы</text>
  </g>
  <g data-key="wheel">
    <line x1="500" y1="125" x2="546" y2="125" class="edge" marker-end="url(#pp-arw)"/>
    <rect x="550" y="80" width="380" height="90" rx="8" class="bw"/>
    <text x="564" y="106" class="ttl">.whl файлы = zip-архив</text>
    <text x="564" y="134" class="mono13">numpy-2.3.3-cp312-cp312-win_amd64.whl</text>
    <text x="564" y="158" class="cap">cp312: Python 3.12 · win_amd64: Windows x64</text>
  </g>
  <g data-key="tree">
    <line x1="740" y1="170" x2="740" y2="221" class="edge" marker-end="url(#pp-arw)"/>
    <text x="750" y="202" class="elbl">ашты</text>
    <rect x="30" y="225" width="900" height="295" rx="8" class="bx"/>
    <text x="44" y="252" class="ttl">C:\Users\work\proj\.venv\Lib\site-packages\</text>
  </g>
  <g data-key="imp">
    <rect x="38" y="274" width="500" height="50" rx="4" class="hg"/>
    <text x="560" y="290" class="note">← import numpy осы пакет-папканы табады</text>
    <text x="560" y="316" class="note">← және оның __init__.py файлын орындайды</text>
  </g>
  <g data-key="py">
    <rect x="38" y="352" width="500" height="24" rx="4" class="hb"/>
    <text x="560" y="368" class="note">← кәдімгі Python: ашып оқуға болады</text>
  </g>
  <g data-key="pyd">
    <rect x="38" y="378" width="500" height="24" rx="4" class="hy"/>
    <text x="560" y="394" class="note">← компиляцияланған C: машиналық код, мәтін емес</text>
  </g>
  <g data-key="blas">
    <rect x="38" y="456" width="500" height="24" rx="4" class="hy"/>
    <text x="560" y="472" class="note">← OpenBLAS: жылдам матрицалық амалдар</text>
  </g>
  <g data-key="meta">
    <rect x="38" y="482" width="500" height="24" rx="4" class="hb"/>
    <text x="560" y="498" class="note">← pip үшін метадеректер: нұсқа, файлдар тізімі</text>
  </g>
  <g data-key="lines">
    <text x="44" y="290" class="mono">numpy\</text>
    <text x="44" y="316" class="mono">  __init__.py</text>
    <text x="44" y="342" class="mono">  _core\</text>
    <text x="44" y="368" class="mono">    multiarray.py</text>
    <text x="44" y="394" class="mono">    _multiarray_umath.cp312-win_amd64.pyd</text>
    <text x="44" y="420" class="mono">  linalg\  random\  fft\  …</text>
    <text x="44" y="446" class="mono">numpy.libs\</text>
    <text x="44" y="472" class="mono">  libscipy_openblas64_-….dll</text>
    <text x="44" y="498" class="mono">numpy-2.3.3.dist-info\</text>
  </g>
  <text x="30" y="548" class="legend">көк: файлдар мен папкалар · сары: сыртқы көз бен компиляцияланған код · жасыл: import табатыны</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cmd" data-focus="cmd">
      <div class="step-kicker">1-қадам · команда</div>
      <h4>pip те Python-дағы бағдарлама</h4>
      <p><code>pip install numpy</code> командасы белсенді ортадағы <code>pip</code> пакетін іске қосады. <code>python -m pip install numpy</code> деп жазу сенімдірек: сонда скриптті кейін қай Python-мен іске қоссаңыз, дәл соның pip-і жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="cmd pypi" data-focus="pypi">
      <div class="step-kicker">2-қадам · каталог</div>
      <h4>pip PyPI-ден numpy-дың қандай нұсқалары бар екенін сұрайды</h4>
      <p>PyPI әр нұсқаның файлдар тізімін қайтарады. pip сіздің Python-мен үйлесетін ең жаңа нұсқаны таңдайды әрі тәуелділіктерді, яғни онсыз бұл пакет жұмыс істемейтін пакеттерді тексереді. NumPy-дың міндетті тәуелділіктері жоқ.</p>
    </div>
    <div class="step-panel" data-on="cmd pypi wheel" data-focus="wheel">
      <div class="step-kicker">3-қадам · wheel</div>
      <h4>Ондаған файлдың ішінен сіздің жүйеге сай біреуі таңдалады</h4>
      <p>NumPy ішінде компиляцияланған код бар, ал Windows пен Linux үшін машиналық код әртүрлі. Сондықтан әр «Python нұсқасы × ОЖ» жұбына бөлек wheel жиналған, файл атындағы тегтер қайсысы сәйкес екенін айтады. Жүктелген wheel кәдімгі zip сияқты ашылады.</p>
    </div>
    <div class="step-panel" data-on="cmd pypi wheel tree lines" data-focus="tree">
      <div class="step-kicker">4-қадам · архивті ашу</div>
      <h4>Орнату кезінде архив site-packages ішіне ашылады</h4>
      <p>Windows орнатушысы мен реестр қатыспайды: pip wheel мазмұнын белсенді ортаның <code>site-packages</code> папкасына ашады. <code>numpy\</code> папкасын қолмен өшірсеңіз, кітапхана жоғалады.</p>
    </div>
    <div class="step-panel" data-on="tree lines imp" data-focus="imp">
      <div class="step-kicker">5-қадам · импорт</div>
      <h4>import numpy 2-бөлімдегі жолмен жүреді</h4>
      <p><code>sys.path</code>-ты қарап шыққан Python <code>site-packages</code>-ке жетіп, одан <code>__init__.py</code> файлы бар <code>numpy\</code> папкасын табады, демек, бұл пакет. <code>__init__.py</code> орындалады, ал ол өзінің ішкі модульдерін өзі импорттайды.</p>
    </div>
    <div class="step-panel" data-on="tree lines imp py pyd" data-focus="py pyd">
      <div class="step-kicker">6-қадам · кодтың екі түрі</div>
      <h4>Кодтың бір бөлігі Python-да, бір бөлігі компиляцияланған</h4>
      <p><code>multiarray.py</code>-ді редакторда ашуға болады. Ал Windows-тағы <code>.pyd</code> файлы C тіліндегі бастапқы кодтан жиналған DLL: Python оны процесс жадына жүктейді, ондағы функциялар кәдімгі Python функциялары сияқты көрінеді. Linux-та мұндай файлдың кеңейтімі <code>.so</code>.</p>
    </div>
    <div class="step-panel" data-on="tree lines imp py pyd blas" data-focus="blas">
      <div class="step-kicker">7-қадам · кітапхананың астындағы кітапхана</div>
      <h4>NumPy-дың өзі бөтен кодқа, OpenBLAS-қа сүйенеді</h4>
      <p>BLAS дегеніміз сызықтық алгебра процедураларының стандартты жиыны, оған бірнеше ондаған жыл болды. NumPy wheel файлы OpenBLAS-тың өз көшірмесін <code>numpy.libs\</code> папкасында алып келеді. Кітапханалар қабат-қабат жиналады: сіз NumPy-ды шақырасыз, NumPy BLAS-ты шақырады.</p>
    </div>
    <div class="step-panel" data-on="tree lines imp py pyd blas meta" data-focus="meta">
      <div class="step-kicker">8-қадам · есеп жүргізу</div>
      <h4>dist-info орнатылған пакетті сипаттайды</h4>
      <p><code>numpy-2.3.3.dist-info\</code> ішінде нұсқа, лицензия және ашылған барлық файлдың тізімі жатыр. <code>pip show numpy</code>, <code>pip list</code> және <code>pip uninstall numpy</code> деректерді осы жерден алады; соңғы команда файлдарды осы тізім бойынша өшіреді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>Бәрі қайда орналасқанын екі командамен тексеруге болады:</p>

<pre><code>(.venv) C:\Users\work\proj&gt; pip show numpy
Name: numpy
Version: 2.3.3
Location: C:\Users\work\proj\.venv\Lib\site-packages
Requires:
...

(.venv) C:\Users\work\proj&gt; python -c "import numpy; print(numpy.__file__)"
C:\Users\work\proj\.venv\Lib\site-packages\numpy\__init__.py</code></pre>

<p>
  Менің <code>mylinalg</code> модулімде де осындай <code>__file__</code> атрибуты болған. Ол қате іздегенде пайдалы: кітапхана оғаш жұмыс істесе, алдымен өзіңіз ойлаған көшірме импортталғанына көз жеткізіңіз.
</p>

<div class="callout-red">
  <strong>Классикалық тұзақ:</strong> оқу скриптіңізді <code>numpy.py</code> деп атасаңыз, осы папкадағы кез келген файлда <code>import numpy</code> кітапхананың орнына соны импорттайды. Себебі 2-бөлімдегі ережеде: скрипттің папкасы <code>sys.path</code>-та бірінші тұр, ал бірінші сәйкестік жеңеді. Белгісі: <code>module 'numpy' has no attribute 'array'</code> түріндегі қателер.
</div>

<div class="callout-yellow">
  <strong>Орта белсендірілмеген болса,</strong> жүйелік Python-ның <code>pip</code>-і пакетті басқа <code>site-packages</code>-ке орнатады, ал <code>.venv</code>-тен іске қосылған скрипт оны көрмейді. <code>python -c "import sys; print(sys.executable)"</code> командасы қазір қай интерпретатор жұмыс істеп тұрғанын көрсетеді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кітапхананы орнату үшін pip архивті PyPI-ден жүктеп, <code>site-packages</code> ішіне ашады; онда кәдімгі <code>.py</code> файлдары мен компиляцияланған код жатыр, import оларды сол <code>sys.path</code> бойынша табады.
</div>

<hr>

<h2 id="part-4">4-бөлім. ndarray объектісі: атрибуттар, әдістер және A @ B шақыруының жолы</h2>

<p>
  1-бөлімдегі есептеуді енді NumPy арқылы қайталаймын. Қалыптасқан <code>import numpy as np</code> қысқартуы сол импортты орындайды, тек модуль <code>numpy</code> емес, <code>np</code> атауына байланады:
</p>

<pre><code>import numpy as np

A = np.array([[1, 2, 0], [3, -1, 2]])
B = np.array([[2, 1], [0, 1], [1, -1]])

C = A @ B
print(C)
# [[2 3]
#  [8 0]]</code></pre>

<p>
  Жауап сол, оң жақ төменгі бұрыштағы нөл де бар. Бірақ енді <code>A</code> тізімдер тізімі емес, <code>numpy.ndarray</code> класының <strong>объектісі</strong>. Объектінің <strong>атрибуттары</strong> мен <strong>әдістері</strong> бар: атрибут жақшасыз, нүкте арқылы оқылатын дайын мән, әдіс объектіге байланған және жақшамен шақырылатын функция.
</p>

<table class="shape-table">
  <tr><th>Өрнек</th><th>Бұл не</th><th>A үшін нәтиже</th></tr>
  <tr><td><code>A.shape</code></td><td>атрибут: пішін</td><td><code>(2, 3)</code></td></tr>
  <tr><td><code>A.dtype</code></td><td>атрибут: элементтер типі</td><td><code>int64</code></td></tr>
  <tr><td><code>A.ndim</code></td><td>атрибут: осьтер саны</td><td><code>2</code></td></tr>
  <tr><td><code>A.T</code></td><td>атрибут: транспонирленген көрініс</td><td>пішіні <code>(3, 2)</code> болатын массив</td></tr>
  <tr><td><code>A.sum()</code></td><td>әдіс: барлық элементтің қосындысы</td><td><code>7</code></td></tr>
  <tr><td><code>A.sum(axis=0)</code></td><td>аргументі бар әдіс: бағандар бойынша қосынды</td><td><code>[4, 1, 2]</code></td></tr>
  <tr><td><code>A.reshape(3, 2)</code></td><td>әдіс: жад сол, пішін басқа</td><td><code>[[1, 2], [0, 3], [-1, 2]]</code></td></tr>
  <tr><td><code>A.dot(B)</code>, <code>np.matmul(A, B)</code></td><td><code>A @ B</code>-мен бірдей</td><td><code>[[2, 3], [8, 0]]</code></td></tr>
</table>

<p>
  Объектінің не істей алатынын интерпретатордың өзінен білуге болады: <code>type(A)</code> класын айтады, <code>dir(A)</code> барлық атаулардың тізімін қайтарады (NumPy 2.x-те <code>ndarray</code> үшін олар жүз елуден көп, астыңғы сызықсыздары жетпіске жуық), ал <code>help(A.sum)</code> әдістің құжаттамасын көрсетеді. Мұнда жасырын ақпарат жоқ: кітапхана «білетіннің» бәріне сол нүктелер мен жақшалар арқылы жетуге болады.
</p>

<div class="callout-blue">
  <strong>Әдіс қалай шақырылады:</strong> <code>A.sum(axis=0)</code> жазбасы <code>np.ndarray.sum(A, axis=0)</code> дегеннің қысқартылған түрі. Python объект класынан <code>sum</code> функциясын тауып, объектінің өзін бірінші аргумент етіп береді, бұл өз кластарыңызда жазатын сол <code>self</code>. Кәдімгі функциядан айырмашылығы, әдіске деректерді бөлек берудің қажеті жоқ: олар объектімен бірге келеді.
</div>

<p>Енді объектінің ішінде не жатқанын және <code>A @ B</code> шақыруы қайда кететінін қарайық.</p>

<div class="stage" id="stageNdarray" tabindex="0">
  <div class="stage-figure">
<svg id="nd" viewBox="0 0 960 560" role="img" aria-label="ndarray объектісінің құрылысы және Python-нан компиляцияланған кодқа дейінгі A @ B шақырулар тізбегі">
  <style>
    #nd { font-family: Helvetica, Arial, sans-serif; }
    #nd .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #nd .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #nd .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #nd .cell { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.4; }
    #nd .ttl { font-size: 16px; fill: #111111; font-weight: 700; }
    #nd .lbl { font-size: 16px; fill: #111111; }
    #nd .mono { font-family: "Courier New", Courier, monospace; font-size: 14px; fill: #111111; }
    #nd .mono15 { font-family: "Courier New", Courier, monospace; font-size: 15px; fill: #111111; }
    #nd .cap { font-size: 13px; fill: #5E5850; }
    #nd .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #nd .bord { stroke: #5E5850; stroke-width: 1.3; stroke-dasharray: 6 4; fill: none; }
    #nd .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="nd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="obj">
    <rect x="30" y="70" width="400" height="250" rx="8" class="bx"/>
    <text x="44" y="96" class="ttl">A: numpy.ndarray объектісі</text>
    <text x="44" y="132" class="mono">shape   (2, 3)</text>
    <text x="44" y="158" class="mono">dtype   int64</text>
    <text x="44" y="184" class="mono">strides (24, 8)</text>
    <text x="44" y="210" class="mono">ndim    2</text>
    <text x="250" y="158" class="cap">жадты қалай оқу керек</text>
  </g>
  <g data-key="buf">
    <rect x="46" y="236" width="56" height="44" class="cell"/>
    <rect x="102" y="236" width="56" height="44" class="cell"/>
    <rect x="158" y="236" width="56" height="44" class="cell"/>
    <rect x="214" y="236" width="56" height="44" class="cell"/>
    <rect x="270" y="236" width="56" height="44" class="cell"/>
    <rect x="326" y="236" width="56" height="44" class="cell"/>
    <foreignObject x="49.5" y="238.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
    <foreignObject x="105.5" y="238.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
    <foreignObject x="161.5" y="238.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <foreignObject x="217.5" y="238.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="3"></div></foreignObject>
    <foreignObject x="267" y="238.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="-1"></div></foreignObject>
    <foreignObject x="329.5" y="238.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
    <text x="44" y="304" class="cap">data: 8 байттық 6 сан бір блокта</text>
  </g>
  <g data-key="meth">
    <rect x="30" y="350" width="400" height="180" rx="8" class="bx"/>
    <text x="44" y="376" class="ttl">атрибут жақшасыз, әдіс жақшамен</text>
    <text x="44" y="406" class="mono">A.T.shape       → (3, 2)</text>
    <text x="44" y="432" class="mono">A.sum()         → 7</text>
    <text x="44" y="458" class="mono">A.sum(axis=0)   → [4, 1, 2]</text>
    <text x="44" y="484" class="mono">A.reshape(3, 2) → [[1,2],[0,3],[-1,2]]</text>
    <text x="44" y="510" class="mono">A @ B           → ?</text>
  </g>
  <g data-key="c1">
    <rect x="480" y="70" width="450" height="50" rx="8" class="bx"/>
    <text x="705" y="101" class="mono15" text-anchor="middle">сіздің код:  C = A @ B</text>
  </g>
  <g data-key="c2">
    <line x1="705" y1="120" x2="705" y2="146" class="edge" marker-end="url(#nd-arw)"/>
    <rect x="480" y="150" width="450" height="50" rx="8" class="by"/>
    <text x="705" y="172" class="mono15" text-anchor="middle">A.__matmul__(B)</text>
    <text x="705" y="192" class="cap" text-anchor="middle">@ операторы A объектісінің әдісін шақырады</text>
  </g>
  <g data-key="c3">
    <line x1="705" y1="200" x2="705" y2="226" class="edge" marker-end="url(#nd-arw)"/>
    <rect x="480" y="230" width="450" height="50" rx="8" class="by"/>
    <text x="705" y="252" class="mono15" text-anchor="middle">np.matmul(A, B)</text>
    <text x="705" y="272" class="cap" text-anchor="middle">пішінді тексеру, dtype бойынша цикл таңдау</text>
  </g>
  <g data-key="border">
    <line x1="470" y1="300" x2="940" y2="300" class="bord"/>
    <text x="935" y="293" class="cap" text-anchor="end">Python</text>
    <text x="935" y="316" class="cap" text-anchor="end">машиналық код</text>
  </g>
  <g data-key="c4a">
    <line x1="640" y1="280" x2="592" y2="321" class="edge" marker-end="url(#nd-arw)"/>
    <rect x="480" y="325" width="215" height="60" rx="8" class="by"/>
    <text x="587" y="350" class="lbl" text-anchor="middle">NumPy C-циклі</text>
    <text x="587" y="372" class="cap" text-anchor="middle">int64: біздің мысал</text>
  </g>
  <g data-key="c4b">
    <line x1="770" y1="280" x2="818" y2="321" class="edge" marker-end="url(#nd-arw)"/>
    <rect x="715" y="325" width="215" height="60" rx="8" class="by"/>
    <text x="822" y="350" class="lbl" text-anchor="middle">OpenBLAS · dgemm</text>
    <text x="822" y="372" class="cap" text-anchor="middle">float64 / float32</text>
  </g>
  <g data-key="c5">
    <line x1="587" y1="385" x2="640" y2="416" class="edge" marker-end="url(#nd-arw)"/>
    <line x1="822" y1="385" x2="770" y2="416" class="edge" marker-end="url(#nd-arw)"/>
    <rect x="480" y="420" width="450" height="56" rx="8" class="bg"/>
    <text x="705" y="444" class="lbl" text-anchor="middle">жаңа ndarray объектісі</text>
    <text x="705" y="466" class="mono15" text-anchor="middle">[[2, 3], [8, 0]]</text>
  </g>
  <text x="30" y="548" class="legend">көк: деректер мен сіздің код · сары: кітапхана амалдары · жасыл: нәтиже · үзік сызық: Python мен C шекарасы</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="obj" data-focus="obj">
      <div class="step-kicker">1-қадам · объект</div>
      <h4>np.array деректердің сипаттамасы бар объект жасайды</h4>
      <p><code>np.array</code> функциясы тізімдер тізімін алып, <code>ndarray</code> объектісін құрады. Оның тақырыбында (header) деректерді қалай түсіну керегі жазылған: пішіні <code>(2, 3)</code>, типі <code>int64</code> (8 байттық бүтін сандар) және осьтер бойынша қадамдары.</p>
    </div>
    <div class="step-panel" data-on="obj buf" data-focus="buf">
      <div class="step-kicker">2-қадам · жад</div>
      <h4>Сандардың өзі бір тұтас блокта жатыр</h4>
      <p>Тізімдер тізімінде әр сан жадтың бір жерінде жеке Python объектісі болып сақталады, ал мұнда алты сан қатарынан жатыр. <code>strides = (24, 8)</code> былай оқылады: келесі жолға өту үшін 24 байтқа (3 сан × 8), келесі бағанға өту үшін 8 байтқа жылжу керек.</p>
    </div>
    <div class="step-panel" data-on="obj buf meth" data-focus="meth">
      <div class="step-kicker">3-қадам · интерфейс</div>
      <h4>Атрибуттар тақырыпты оқиды, әдістер жұмысты бастайды</h4>
      <p><code>A.T</code> мен <code>A.reshape(3, 2)</code> сандарды көшірмейді: олар сол жад блогының үстінен <code>shape</code> пен <code>strides</code> мәндері басқа жаңа тақырып жасайды. Соңғы жол, <code>A @ B</code>, әзірге сұрақ белгісімен тұр: оның қайда апаратынын талдаймыз.</p>
    </div>
    <div class="step-panel" data-on="obj buf meth c1 c2" data-focus="c1 c2">
      <div class="step-kicker">4-қадам · оператор</div>
      <h4>@ __matmul__ әдісін шақырады</h4>
      <p>Python <code>A @ B</code> өрнегін кездестіргенде, <code>A</code> объектісінен <code>__matmul__</code> әдісін іздеп, оны <code>B</code> аргументімен шақырады. Барлық оператор осылай жұмыс істейді: <code>+</code> <code>__add__</code> әдісін, <code>[i]</code> <code>__getitem__</code> әдісін шақырады. Кітапхана өз класы үшін осы әдістерді анықтап қойған.</p>
    </div>
    <div class="step-panel" data-on="obj buf meth c1 c2 c3" data-focus="c3">
      <div class="step-kicker">5-қадам · диспетчер</div>
      <h4>np.matmul пішіндерді тексеріп, іске асыруды таңдайды</h4>
      <p>Менің функцияма жетіспеген нәрселер осы жерде жасалады: ішкі өлшемдердің сәйкестігін тексеру (сәйкес келмесе, түсінікті <code>ValueError</code>), нәтиженің пішінін есептеу және дерек типіне қарай нақты циклді таңдау. <code>np.matmul</code> <em>ufunc</em> түріне жатады: оның әр <code>dtype</code> үшін бөлек іске асыруы бар.</p>
    </div>
    <div class="step-panel" data-on="obj buf meth c1 c2 c3 border c4a" data-focus="border c4a">
      <div class="step-kicker">6-қадам · шекара</div>
      <h4>Бүтін сандар үшін NumPy-дың өз C-циклі жұмыс істейді</h4>
      <p>Үзік сызықтан өтеміз: әрі қарай <code>.pyd</code> ішіндегі машиналық код. Бұл 1-бөлімдегі бір-біріне салынған сол үш цикл, тек C тілінде жазылған және шикі байттармен, әр санға Python объектісін жасамай жұмыс істейді. Біздің <code>int64</code> мысалы дәл осында келеді.</p>
    </div>
    <div class="step-panel" data-on="obj buf meth c1 c2 c3 border c4a c4b" data-focus="c4b">
      <div class="step-kicker">7-қадам · одан да тереңірек</div>
      <h4>Float үшін OpenBLAS-тағы dgemm процедурасы жұмыс істейді</h4>
      <p><code>A.astype(float) @ B.astype(float)</code> деп жазсақ, диспетчер жұмысты BLAS-қа, <code>numpy.libs\</code> ішіндегі сол <code>.dll</code> файлына береді. Жауап сол, <code>[[2., 3.], [8., 0.]]</code>, ал шақыру бөтен кодтың тағы бір қабатынан өтті.</p>
    </div>
    <div class="step-panel" data-on="obj buf meth c1 c2 c3 border c4a c4b c5" data-focus="c5">
      <div class="step-kicker">8-қадам · қайту</div>
      <h4>Python-ға жаңа объект қайтады</h4>
      <p>Нәтиже пішіні <code>(2, 2)</code> болатын жаңа <code>ndarray</code>-ге оралып, өрнектің мәніне айналады. Сіз үшін бүкіл жол бір жолдық код; Python мен C шекарасынан бір рет ары, бір рет бері өтілді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Ішінде сол циклдер болса, бұл неге жылдамырақ:</strong> 1-бөлімде интерпретатор 12 көбейтудің әрқайсысында индекстерді талдап, сандардың Python объектілерін алып, жаңаларын жасады. Мұнда Python↔C шекарасынан бүкіл амалға бір рет өтіледі, ал C кодының ішінде сандар жадтағы жай байттар болып сақталады. Көбейту саны сол, 12; оларды аралап өту жылдамдайды, өйткені цикл интерпретатордың қатысуынсыз машиналық кодта айналады.
</div>


<h3>Түпнұсқаның ішінде: ndarray мен matmul бастапқы коды</h3>

<p>
  Осы уақытқа дейін <code>ndarray</code>-ге сырттан, нүктелер мен жақшалар арқылы қарадым. Бірақ бұл бөтен код және ол ашық: NumPy GitHub-та жатыр, <code>A @ B</code> кезінде орындалатын жолдарды оқуға болады. Бастапқы кодтан функция нені алатыны, нені қайтаратыны және оның жұмысына қай жерде араласуға болатыны көрінеді. Төмендегі сілтемелер <code>v2.5.3</code> тегіне апарады, сонда негізгі тармақта бірдеңе өзгерсе де, жол нөмірлері жылжымайды.
</p>

<table class="shape-table">
  <tr><th>numpy/numpy ішіндегі файл</th><th>Онда не бар</th></tr>
  <tr><td><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/include/numpy/ndarraytypes.h#L790-L839" target="_blank" rel="noopener"><code>include/numpy/ndarraytypes.h</code></a></td><td><code>PyArrayObject_fields</code> құрылымы: <code>A</code> объектісі жадта осылай жатады</td></tr>
  <tr><td><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/multiarray/arrayobject.c#L1263" target="_blank" rel="noopener"><code>src/multiarray/arrayobject.c</code></a></td><td><code>PyArray_Type</code> типі: <code>"numpy.ndarray"</code> атауы және слоттар кестелері, соның ішінде операторларға арналғандары</td></tr>
  <tr><td><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/multiarray/number.c#L290-L295" target="_blank" rel="noopener"><code>src/multiarray/number.c</code></a></td><td><code>@</code> артында тұрған <code>array_matrix_multiply</code> функциясы</td></tr>
  <tr><td><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/code_generators/generate_umath.py#L1177-L1184" target="_blank" rel="noopener"><code>code_generators/generate_umath.py</code></a></td><td><code>matmul</code> ufunc жариялануы: екі кіріс, бір шығыс, пішіндер сигнатурасы</td></tr>
  <tr><td><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/code_generators/ufunc_docstrings.py#L2764" target="_blank" rel="noopener"><code>code_generators/ufunc_docstrings.py</code></a></td><td>құжаттама: параметрлер мен қайтарылатын мән, <code>help(np.matmul)</code> шығаратын мәтіннің өзі</td></tr>
  <tr><td><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/umath/matmul.c.src#L447-L642" target="_blank" rel="noopener"><code>src/umath/matmul.c.src</code></a></td><td>ішкі циклдер: әр типке бөлек функция жиналатын үлгі</td></tr>
</table>

<p>Оларды шақыру өтетін ретпен қарап шығамын, ал соңында осы жолға өз кодыңызды қосуға болатын жерлерді көрсетемін.</p>

<div class="stage" id="stageSource" tabindex="0">
  <div class="stage-figure">
<svg id="sc" viewBox="0 0 960 690" role="img" aria-label="ndarray объектісі мен A @ B шақыруының артындағы NumPy бастапқы коды: C-құрылым, репозиторий файлдары, np.matmul келісімшарты және әзірлеуші араласа алатын төрт нүкте">
  <style>
    #sc { font-family: Helvetica, Arial, sans-serif; }
    #sc .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sc .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sc .bw  { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.3; }
    #sc .hk  { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.6; stroke-dasharray: 6 4; }
    #sc .ttl { font-size: 15px; font-weight: 700; fill: #111111; }
    #sc .sub { font-size: 13px; font-weight: 700; fill: #5E5850; }
    #sc .mono { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #sc .mono12 { font-family: "Courier New", Courier, monospace; font-size: 12px; fill: #111111; white-space: pre; }
    #sc .mono15 { font-family: "Courier New", Courier, monospace; font-size: 15px; font-weight: 700; fill: #111111; }
    #sc .file { font-family: "Courier New", Courier, monospace; font-size: 12px; fill: #8c7106; }
    #sc .cap  { font-size: 13px; fill: #5E5850; }
    #sc .capr { font-size: 13px; fill: #C30B0A; }
    #sc .capg { font-size: 13px; font-weight: 700; fill: #5a8c1c; }
    #sc .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #sc .map  { stroke: #5E5850; stroke-width: 1; stroke-dasharray: 3 3; fill: none; }
    #sc .yed  { stroke: #C29E08; stroke-width: 1.5; stroke-dasharray: 5 4; fill: none; }
    #sc .hed  { stroke: #3576C0; stroke-width: 1.6; stroke-dasharray: 5 4; fill: none; }
    #sc .brk  { stroke: #5E5850; stroke-width: 1.2; fill: none; }
    #sc .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="sc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="sc-arwb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="sc-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/></marker>
  </defs>
  <g data-key="st">
<rect x="290" y="40" width="360" height="260" rx="8" class="bw"/>
<text x="304" y="64" class="ttl">A объектісінің C-құрылымы</text>
<text x="304" y="84" class="file">numpy/_core/include/numpy/ndarraytypes.h</text>
<text x="304" y="112" class="mono">PyObject_HEAD</text>
<text x="490" y="112" class="cap">санағыш және тип</text>
<text x="304" y="134" class="mono">char *data;</text>
<text x="490" y="134" class="cap">буфер адресі</text>
<text x="304" y="156" class="mono">int nd;</text>
<text x="490" y="156" class="cap">осьтер саны</text>
<text x="304" y="178" class="mono">npy_intp *dimensions;</text>
<text x="490" y="178" class="cap">осьтер өлшемдері</text>
<text x="304" y="200" class="mono">npy_intp *strides;</text>
<text x="490" y="200" class="cap">осьтер қадамы, байт</text>
<text x="304" y="222" class="mono">PyObject *base;</text>
<text x="490" y="222" class="cap">буфер кімдікі</text>
<text x="304" y="244" class="mono">PyArray_Descr *descr;</text>
<text x="490" y="244" class="cap">элемент типі</text>
<text x="304" y="266" class="mono">int flags;</text>
<text x="490" y="266" class="cap">биттер: рет, жазу</text>
<text x="304" y="288" class="cap">+ weakreflist, _buffer_info, mem_handler</text>
  </g>
  <g data-key="py">
<rect x="30" y="40" width="222" height="260" rx="8" class="bx"/>
<text x="44" y="64" class="ttl">Python-дағы A</text>
<text x="44" y="84" class="cap">атрибут → не қайтарады</text>
<text x="44" y="112" class="mono">type(A) → ndarray</text>
<line x1="254" y1="108" x2="288" y2="108" class="map"/>
<text x="44" y="134" class="mono">A.ctypes.data → адрес</text>
<line x1="254" y1="130" x2="288" y2="130" class="map"/>
<text x="44" y="156" class="mono">A.ndim → 2</text>
<line x1="254" y1="152" x2="288" y2="152" class="map"/>
<text x="44" y="178" class="mono">A.shape → (2, 3)</text>
<line x1="254" y1="174" x2="288" y2="174" class="map"/>
<text x="44" y="200" class="mono">A.strides → (24, 8)</text>
<line x1="254" y1="196" x2="288" y2="196" class="map"/>
<text x="44" y="222" class="mono">A.base → None</text>
<line x1="254" y1="218" x2="288" y2="218" class="map"/>
<text x="44" y="244" class="mono">A.dtype → int64</text>
<line x1="254" y1="240" x2="288" y2="240" class="map"/>
<text x="44" y="266" class="mono">A.flags → C_CONTIGUOUS</text>
<line x1="254" y1="262" x2="288" y2="262" class="map"/>
<text x="44" y="288" class="cap">Python-нан көрінбейді</text>
  </g>
  <g data-key="ct">
<rect x="680" y="40" width="250" height="260" rx="8" class="by"/>
<text x="694" y="64" class="ttl">np.matmul: келісімшарт</text>
<text x="694" y="88" class="mono">(n?,k),(k,m?)-&gt;(n?,m?)</text>
<text x="694" y="112" class="sub">қабылдайды</text>
<text x="694" y="130" class="mono">x1, x2</text>
<text x="770" y="130" class="cap">екі массив</text>
<text x="694" y="148" class="mono">out=</text>
<text x="770" y="148" class="cap">дайын буфер</text>
<text x="694" y="166" class="mono">dtype=</text>
<text x="770" y="166" class="cap">есептеу типі</text>
<text x="694" y="184" class="mono">axes=</text>
<text x="770" y="184" class="cap">матрица осьтері</text>
<text x="694" y="202" class="cap">және casting, order, subok</text>
<text x="694" y="226" class="sub">қайтарады</text>
<text x="694" y="244" class="cap">жаңа ndarray (n, m)</text>
<text x="694" y="262" class="cap">не берілген out өзі</text>
<text x="694" y="280" class="cap">екеуі 1-D болса, скаляр</text>
<line x1="660" y1="338" x2="738" y2="304" class="yed" marker-end="url(#sc-arwy)"/>
  </g>
  <g data-key="c1">
<rect x="30" y="340" width="200" height="90" rx="8" class="bx"/>
<text x="130" y="366" class="mono15" text-anchor="middle">C = A @ B</text>
<text x="130" y="388" class="cap" text-anchor="middle">сіздің Python коды</text>
<text x="130" y="410" class="capg" text-anchor="middle">C: жаңа ndarray</text>
  </g>
  <g data-key="c2">
<line x1="230" y1="385" x2="259" y2="385" class="edge" marker-end="url(#sc-arw)"/>
<rect x="263" y="340" width="200" height="90" rx="8" class="by"/>
<text x="363" y="366" class="mono" text-anchor="middle">array_matrix_multiply</text>
<text x="363" y="388" class="file" text-anchor="middle">multiarray/number.c</text>
<text x="363" y="410" class="cap" text-anchor="middle">nb_matrix_multiply слоты</text>
<path d="M 263 334 L 263 326 L 929 326 L 929 334" class="brk"/>
<text x="470" y="319" class="cap" text-anchor="middle">бұл үш блок _multiarray_umath.pyd ішінде</text>
  </g>
  <g data-key="c3">
<line x1="463" y1="385" x2="492" y2="385" class="edge" marker-end="url(#sc-arw)"/>
<rect x="496" y="340" width="200" height="90" rx="8" class="by"/>
<text x="596" y="366" class="mono" text-anchor="middle">ufunc np.matmul</text>
<text x="596" y="388" class="file" text-anchor="middle">generate_umath.py</text>
<text x="596" y="410" class="cap" text-anchor="middle">пішін, dtype, цикл таңдау</text>
  </g>
  <g data-key="c4">
<line x1="696" y1="385" x2="725" y2="385" class="edge" marker-end="url(#sc-arw)"/>
<rect x="729" y="340" width="200" height="90" rx="8" class="by"/>
<text x="829" y="366" class="mono" text-anchor="middle">@TYPE@_matmul</text>
<text x="829" y="388" class="file" text-anchor="middle">umath/matmul.c.src</text>
<text x="829" y="410" class="cap" text-anchor="middle">3 цикл не cblas_dgemm</text>
  </g>
  <g data-key="h1">
<rect x="30" y="480" width="200" height="170" rx="8" class="hk"/>
<line x1="130" y1="478" x2="130" y2="436" class="hed" marker-end="url(#sc-arwb)"/>
<text x="40" y="504" class="ttl">① туынды класс</text>
<text x="40" y="528" class="mono12">class My(np.ndarray):</text>
<text x="40" y="546" class="mono12">  def __matmul__(s, o):</text>
<text x="40" y="564" class="mono12">    print(s.shape)</text>
<text x="40" y="582" class="mono12">    return super()…</text>
<text x="40" y="610" class="cap">@ тек сіздің</text>
<text x="40" y="628" class="cap">объектілерде өзгереді</text>
  </g>
  <g data-key="h2">
<rect x="263" y="480" width="200" height="170" rx="8" class="hk"/>
<line x1="400" y1="478" x2="556" y2="436" class="hed" marker-end="url(#sc-arwb)"/>
<text x="273" y="504" class="ttl">② функция аргументтері</text>
<text x="273" y="528" class="mono12">np.matmul(A, B,</text>
<text x="273" y="546" class="mono12">    out=C,</text>
<text x="273" y="564" class="mono12">    dtype=np.float64)</text>
<text x="273" y="592" class="cap">@ операторында мұндай</text>
<text x="273" y="610" class="cap">параметрлер жоқ</text>
<text x="273" y="628" class="cap">out: жаңа массивсіз</text>
  </g>
  <g data-key="h3">
<rect x="496" y="480" width="200" height="170" rx="8" class="hk"/>
<line x1="620" y1="478" x2="620" y2="436" class="hed" marker-end="url(#sc-arwb)"/>
<text x="506" y="504" class="ttl">③ __array_ufunc__</text>
<text x="506" y="528" class="mono12">class Spy:</text>
<text x="506" y="546" class="mono12"> def __array_ufunc__(</text>
<text x="506" y="564" class="mono12">   s, uf, m, *a, **kw):</text>
<text x="506" y="592" class="cap">объектіңіз ufunc</text>
<text x="506" y="610" class="cap">шақыруын түгел алады</text>
<text x="506" y="628" class="cap">CuPy, Dask осылай</text>
  </g>
  <g data-key="h4">
<rect x="729" y="480" width="200" height="170" rx="8" class="hk"/>
<line x1="829" y1="478" x2="829" y2="436" class="hed" marker-end="url(#sc-arwb)"/>
<text x="739" y="504" class="ttl" style="font-size:80%">④ бастапқы кодты өзгерту</text>
<text x="739" y="528" class="mono12">git clone … numpy</text>
<text x="739" y="546" class="mono12"># matmul.c.src өзгерту</text>
<text x="739" y="564" class="mono12">pip install .</text>
<text x="739" y="592" class="capr">C компиляторы және</text>
<text x="739" y="610" class="capr">өз .pyd жинағы керек</text>
<text x="739" y="628" class="cap">соңғы амал</text>
  </g>
  <text x="30" y="676" class="legend">көк: сіздің код пен деректер · сары: NumPy коды · жасыл: нәтиже · көк үзік сызық: әзірлеуші араласа алатын жер</text>

</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="st" data-focus="st">
      <div class="step-kicker">1-қадам · құрылым</div>
      <h4>Түпнұсқада ndarray C-құрылым болып сақталады</h4>
      <p>Жадтағы <code>A</code> объектісі <code>ndarraytypes.h</code> ішіндегі <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/include/numpy/ndarraytypes.h#L790-L839" target="_blank" rel="noopener"><code>PyArrayObject_fields</code></a> данасы. Онда сандардың өзі жоқ: бөлек буферге <code>data</code> көрсеткіші, осьтер саны <code>nd</code>, ұзындығы <code>nd</code> болатын екі массив (<code>dimensions</code> мен <code>strides</code>) және тип сипаттамасына <code>descr</code> көрсеткіші бар. Алдыңғы көріністегі «тақырып» осы өрістерден тұрады.</p>
    </div>
    <div class="step-panel" data-on="st py" data-focus="py">
      <div class="step-kicker">2-қадам · Python ↔ C</div>
      <h4>Python атрибуттары құрылым өрістерін оқиды</h4>
      <p><code>A.shape</code> <code>dimensions</code>-тан кортеж жинайды, <code>A.dtype</code> <code>descr</code> көрсеткішіндегі объектіні береді, <code>A.base</code> <code>base</code> өрісін алады. Сондықтан атрибуттар арзан: олар ештеңе есептемейді. <code>A.T</code> жаңа құрылым жасайды: онда <code>dimensions</code> мен <code>strides</code> орын ауыстырған, <code>data</code> сол, ал <code>base</code> <code>A</code>-ны көрсетеді: <code>A.T.base is A</code> нәтижесі <code>True</code>.</p>
    </div>
    <div class="step-panel" data-on="st py c1 c2" data-focus="c1 c2">
      <div class="step-kicker">3-қадам · оператор</div>
      <h4>@ nb_matrix_multiply слотына түседі</h4>
      <p>C тілінде <code>ndarray</code> типі <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/multiarray/arrayobject.c#L1263" target="_blank" rel="noopener"><code>PyArray_Type</code></a> құрылымымен сипатталған, оның сандық амалдар кестесі бар. Онда <code>@</code> операторына <code>number.c</code> файлындағы <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/multiarray/number.c#L290-L295" target="_blank" rel="noopener"><code>array_matrix_multiply</code></a> функциясы жазылған, ол небәрі екі жол: екінші операнд <code>@</code>-ты өзі өңдегісі келетінін тексеру және <code>np.matmul(A, B)</code> шақыру. Python-нан бұл былай көрінеді: <code>np.ndarray.__matmul__</code> <code>&lt;slot wrapper '__matmul__'&gt;</code> болып басылады.</p>
    </div>
    <div class="step-panel" data-on="st py c1 c2 c3 ct" data-focus="c3 ct">
      <div class="step-kicker">4-қадам · келісімшарт</div>
      <h4>np.matmul нені қабылдайды және нені қайтарады</h4>
      <p><code>np.matmul</code> <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/code_generators/generate_umath.py#L1177-L1184" target="_blank" rel="noopener"><code>generate_umath.py</code></a> ішінде бір жазбамен жарияланған: екі кіріс, бір шығыс және <code>(n?,k),(k,m?)-&gt;(n?,m?)</code> сигнатурасы. Ол былай оқылады: бірінші массивтің соңғы осьтері <span class="math-inline" data-tex="n\times k"></span>, екіншісінікі <span class="math-inline" data-tex="k\times m"></span>, нәтиженікі <span class="math-inline" data-tex="n\times m"></span>; сұрақ белгісі осьтің болмауы мүмкін екенін білдіреді: векторлар осылай көбейтіледі. Соңғы екі осьтен сол жақтағының бәрі матрицалар бумасы ретінде жұмыс істейді. Параметрлер мен қайтарылатын мән <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/code_generators/ufunc_docstrings.py#L2764" target="_blank" rel="noopener"><code>ufunc_docstrings.py</code></a> ішінде сипатталған.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол A мен B</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="(n\times k)\cdot(k\times m) = (2\times 3)\cdot(3\times 2)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="n\times m = 2\times 2"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> ішкі өлшемдер сәйкес келмесе, мысалы <code>A @ A</code>, ufunc дәл осы жерде, ешбір көбейтуге дейін <em>mismatch in its core dimension</em> туралы <code>ValueError</code> шығарып тоқтайды.</p>
      </div>
    </div>
    <div class="step-panel" data-on="st py c1 c2 c3 ct c4" data-focus="c4">
      <div class="step-kicker">5-қадам · ішкі цикл</div>
      <h4>Ішкі цикл C тіліндегі үлгіден жиналады</h4>
      <p><a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/umath/matmul.c.src#L447-L642" target="_blank" rel="noopener"><code>matmul.c.src</code></a> кәдімгі C файлы емес, үлгі: жинау кезінде <code>/**begin repeat</code> блогы <code>@TYPE@_matmul</code> функциясын 19 көшірмеге көбейтеді, әр типке біреуден; <code>len(np.matmul.types)</code> те осы 19 нұсқаны көрсетеді. <code>int64</code> үшін (Windows-та бұл <code>LONGLONG_matmul</code>) <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/umath/matmul.c.src#L266-L320" target="_blank" rel="noopener"><code>@TYPE@_matmul_inner_noblas</code></a> жұмыс істейді: 1-бөлімдегі бір-біріне салынған үш цикл, тек жад бойынша қадам <code>strides</code>-тан алынады. <code>float32</code> мен <code>float64</code> үшін, массивтер жадта қатарынан жатса, сол функция жұмысты OpenBLAS-тағы <code>cblas_sgemm</code> / <a class="src" href="https://github.com/numpy/numpy/blob/v2.5.3/numpy/_core/src/umath/matmul.c.src#L236" target="_blank" rel="noopener"><code>cblas_dgemm</code></a> процедурасына береді.</p>
    </div>
    <div class="step-panel" data-on="st py c1 c2 c3 ct c4 h2" data-focus="h2">
      <div class="step-kicker">6-қадам · 1-тәсіл</div>
      <h4>@ арқылы өтпейтінін беру</h4>
      <p>Оператордың дәл екі операнды бар, ал функцияда 4-қадамдағы бүкіл келісімшарт бар. <code>out=C</code> нәтижені алдын ала бөлінген массивке жазып, соның өзін қайтарады: <code>R is C</code> мәні <code>True</code>, жаңа объект жасалмайды, бұл оқыту циклінде сезіледі. <code>dtype=np.float64</code> бүтін сандарды float-қа келтіріп, шақыруды BLAS тармағына бұрады. <code>axes=</code> матрица осьтері соңғы болмаса, қай осьтерді матрица деп санау керегін айтады.</p>
    </div>
    <div class="step-panel" data-on="st py c1 c2 c3 ct c4 h2 h1 h3" data-focus="h1 h3">
      <div class="step-kicker">7-қадам · 2 және 3-тәсілдер</div>
      <h4>NumPy-ға тиіспей, жұмысын сырттан өзгерту</h4>
      <p><code>ndarray</code>-дің туынды класы <code>__matmul__</code>-ды Python деңгейінде қайта анықтап, аналық класты <code>super()</code> арқылы шақырады: пішіндерді осылай журналға жазады немесе өлшем бірліктерін тексереді. <code>__array_ufunc__</code> протоколы тереңірек жұмыс істейді: операндтың мұндай әдісі болса, <code>np.matmul</code> өзі есептемей, шақыруды оған түгел береді: ufunc, тәсіл және аргументтер. CuPy мен Dask осыған сүйенеді: олардың массивтеріне қолданылған <code>np.matmul</code> бейнекартада немесе блок-блогымен есептеледі.</p>
    </div>
    <div class="step-panel" data-on="st py c1 c2 c3 ct c4 h2 h1 h3 h4" data-focus="h4">
      <div class="step-kicker">8-қадам · 4-тәсіл</div>
      <h4>NumPy-дың өзін өзгертіп, қайта жинау</h4>
      <p>Циклдің ішінде басқа жұмыс керек болса, репозиторий клонындағы <code>matmul.c.src</code> өзгертіледі, содан кейін NumPy сіздің ортада бастапқы кодтан жиналады: <code>pip install .</code> Meson мен C компиляторын шақырады. Нәтижесінде өзіңіздің <code>_multiarray_umath.pyd</code> файлыңыз шығады.</p>
      <div class="callout-red">
        <strong>Бағасы:</strong> NumPy-дың әр жаңа нұсқасына өзгерісті қолмен көшіруге, ал әріптестеріңізге сіздің жинақты орнатуға тура келеді. Сондықтан бұл жол ең соңғы: алдымен аргументтер, туынды класс немесе протокол.
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>NumPy-ға тиісуді қажет етпейтін үш тәсіл бір файлда; шығысы NumPy 2.5.3-те тексерілген:</p>

<pre><code>import numpy as np

A = np.array([[1, 2, 0], [3, -1, 2]])
B = np.array([[2, 1], [0, 1], [1, -1]])

# 1. @ операторында жоқ аргументтер
C = np.empty((2, 2), dtype=np.int64)
R = np.matmul(A, B, out=C)
print(R is C)                             # True: нәтиже менің буферіме түсті
print(np.matmul(A, B, dtype=np.float64))  # [[2. 3.]
                                          #  [8. 0.]]   (float/BLAS тармағы)

# 2. Туынды класс: өз типім үшін @ жұмысын өзгертемін
class LogArr(np.ndarray):
    def __matmul__(self, other):
        print(f"@: {self.shape} x {np.shape(other)}")
        return super().__matmul__(other)

L = A.view(LogArr)
L @ B                                     # @: (2, 3) x (3, 2)

# 3. Протокол: бөтен объект ufunc-ты ұстап алады
class Spy:
    def __init__(self, a):
        self.a = np.asarray(a)
    def __array_ufunc__(self, ufunc, method, *inputs, **kwargs):
        print("ұсталды:", ufunc.__name__, method)
        inputs = [x.a if isinstance(x, Spy) else x for x in inputs]
        return getattr(ufunc, method)(*inputs, **kwargs)

A @ Spy(B)                                # ұсталды: matmul __call__</code></pre>

<div class="callout-yellow">
  <strong>Мұндай жерді өзіңіз қалай табасыз:</strong> <code>np.matmul.signature</code> пішіндер сигнатурасын шығарады, <code>np.matmul.types</code> ішкі циклдер тізімін береді (<code>'qq-&gt;q'</code>, <code>'dd-&gt;d'</code> және т.б.), ал <code>np.ndarray.__matmul__</code> мұның Python функциясы емес, C типінің слоты екенін көрсетеді. Одан кейін атауды GitHub репозиторийінен іздейсіз. Мұны <code>site-packages</code> ішінде «орнында» өзгерту мүмкін емес: онда компиляцияланған <code>.pyd</code> жатыр, wheel ішінде <code>matmul.c.src</code> бастапқы коды жоқ.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кітапхана объектісі деректерді әдістермен бірге сақтайды, ал <code>A @ B</code> Python-нан компиляцияланған кодқа бір рет өтіп, онда сол үш циклді орындап, жаңа объект қайтаратын әдісті шақырады. Бұл жолдың коды ашық, оған араласуға болады: функция аргументтерімен, туынды класпен, <code>__array_ufunc__</code> протоколымен немесе соңғы амал ретінде қайта жинаумен.
</div>

<hr>

<h2 id="part-5">5-бөлім. NumPy-да қолмен жазылған сызықтық регрессия</h2>

<p>
  Енді сол көбейтулерден машиналық оқыту моделін, <strong>сызықтық регрессияны</strong> құрастырамын. <span class="math-inline" data-tex="N = 4"></span> объект бар, әрқайсысында <span class="math-inline" data-tex="P = 2"></span> белгі және дұрыс жауап бар. Модель жауапты белгілердің салмақталған қосындысына ығысуды қосып болжайды:
</p>

<div class="math-display" data-tex="\hat y_i = w_1 x_{i1} + w_2 x_{i2} + b \qquad\Longleftrightarrow\qquad \hat{\mathbf y} = X\mathbf w + b"></div>

<p>
  Мұндағы <span class="math-inline" data-tex="X"></span> пішіні <span class="math-inline" data-tex="4\times 2"></span> болатын белгілер матрицасы (әр жол бір объектіні сипаттайды), <span class="math-inline" data-tex="\mathbf w"></span> екі салмақ, <span class="math-inline" data-tex="b"></span> бір сан. <span class="math-inline" data-tex="X\mathbf w"></span> жазбасы 1-бөлімдегі сол көбейту, тек оң жақ матрицасы бір бағаннан тұрады. Менің деректерім:
</p>

<div class="math-display" data-tex="X = \begin{bmatrix} 1 &amp; 2 \\ 2 &amp; 0 \\ 0 &amp; 1 \\ 3 &amp; 1 \end{bmatrix}, \qquad \mathbf y = \begin{bmatrix} 4.3 \\ 4.3 \\ 1.6 \\ 7.6 \end{bmatrix}"></div>

<p>
  Модельді оқыту деген қатенің орташа квадраты (MSE) ең аз болатын <span class="math-inline" data-tex="\mathbf w"></span> мен <span class="math-inline" data-tex="b"></span> мәндерін табу:
</p>

<div class="math-display" data-tex="L = \frac{1}{N}\sum_{i=1}^{N} (\hat y_i - y_i)^2"></div>

<p>
  Оларды градиенттік түсумен іздеймін: болжамды, қатені және градиентті есептеп, параметрлерді градиентке қарсы жылжытып, қайталаймын. Сызықтық регрессияның градиенті бір жолға жазылады; оның қайдан шығатыны <a href="article.html?slug=linear-regression-full-cycle">«Сызықтық регрессия: үш сандағы толық оқыту циклі»</a> мақаласында егжей-тегжейлі талданған:
</p>

<div class="math-display" data-tex="\frac{\partial L}{\partial \mathbf w} = \frac{2}{N}\,X^{\top}(\hat{\mathbf y} - \mathbf y), \qquad \frac{\partial L}{\partial b} = \frac{2}{N}\sum_{i=1}^{N}(\hat y_i - y_i)"></div>

<p>
  NumPy-дан тек <code>@</code>, <code>.T</code>, <code>.sum()</code> және <code>.mean()</code> керек, яғни 4-бөлімде кездескендер. Бірінші итерацияны сандармен қарайық: сол жақта объектілер кестесі, параметрлер мен қате, оң жақта оларды есептейтін код жолдары.
</p>

<div class="stage" id="stageLR" tabindex="0">
  <div class="stage-figure">
<svg id="lr" viewBox="0 0 960 600" role="img" aria-label="NumPy-дағы сызықтық регрессия үшін градиенттік түсудің бір итерациясы: деректер, болжам, қате, градиент, қадам және 500 қайталау, қасында коды">
  <style>
    #lr { font-family: Helvetica, Arial, sans-serif; }
    #lr .cb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.2; }
    #lr .cg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.2; }
    #lr .cr { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.2; }
    #lr .ce { fill: #FFFFFF; stroke: #B9B3A6; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #lr .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #lr .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #lr .tc { fill: #FFFFFF; stroke: #C8C3B6; stroke-width: 1; }
    #lr .codebox { fill: #F4F2EC; stroke: #3576C0; stroke-width: 1.5; }
    #lr .ttl { font-size: 15px; font-weight: 700; fill: #111111; }
    #lr .cap { font-size: 13px; fill: #5E5850; }
    #lr .capr { font-size: 13px; fill: #C30B0A; }
    #lr .code { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #lr .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <text x="130" y="36" class="cap" text-anchor="middle">X белгілері</text>
  <text x="270" y="36" class="cap" text-anchor="middle">болжам</text>
  <text x="365" y="36" class="cap" text-anchor="middle">жауаптар</text>
  <text x="460" y="36" class="cap" text-anchor="middle">қате</text>
  <foreignObject x="55" y="46" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="x_1"></div></foreignObject>
  <foreignObject x="115" y="46" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="x_2"></div></foreignObject>
  <foreignObject x="225" y="46" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\hat y"></div></foreignObject>
  <foreignObject x="320" y="46" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="y"></div></foreignObject>
  <foreignObject x="415" y="46" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\hat y - y"></div></foreignObject>
  <foreignObject x="34" y="84.5" width="28" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="1"></div></foreignObject>
  <rect x="70" y="80" width="60" height="36" class="cb"/>
  <foreignObject x="72" y="81" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
  <rect x="130" y="80" width="60" height="36" class="cb"/>
  <foreignObject x="132" y="81" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
  <rect x="330" y="80" width="70" height="36" class="cb"/>
  <foreignObject x="332" y="81" width="66" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="4.3"></div></foreignObject>
  <rect x="230" y="80" width="80" height="36" class="ce"/>
  <rect x="420" y="80" width="80" height="36" class="ce"/>
  <foreignObject x="34" y="120.5" width="28" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2"></div></foreignObject>
  <rect x="70" y="116" width="60" height="36" class="cb"/>
  <foreignObject x="72" y="117" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="2"></div></foreignObject>
  <rect x="130" y="116" width="60" height="36" class="cb"/>
  <foreignObject x="132" y="117" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
  <rect x="330" y="116" width="70" height="36" class="cb"/>
  <foreignObject x="332" y="117" width="66" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="4.3"></div></foreignObject>
  <rect x="230" y="116" width="80" height="36" class="ce"/>
  <rect x="420" y="116" width="80" height="36" class="ce"/>
  <foreignObject x="34" y="156.5" width="28" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="3"></div></foreignObject>
  <rect x="70" y="152" width="60" height="36" class="cb"/>
  <foreignObject x="72" y="153" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
  <rect x="130" y="152" width="60" height="36" class="cb"/>
  <foreignObject x="132" y="153" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
  <rect x="330" y="152" width="70" height="36" class="cb"/>
  <foreignObject x="332" y="153" width="66" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="1.6"></div></foreignObject>
  <rect x="230" y="152" width="80" height="36" class="ce"/>
  <rect x="420" y="152" width="80" height="36" class="ce"/>
  <foreignObject x="34" y="192.5" width="28" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4"></div></foreignObject>
  <rect x="70" y="188" width="60" height="36" class="cb"/>
  <foreignObject x="72" y="189" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="3"></div></foreignObject>
  <rect x="130" y="188" width="60" height="36" class="cb"/>
  <foreignObject x="132" y="189" width="56" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
  <rect x="330" y="188" width="70" height="36" class="cb"/>
  <foreignObject x="332" y="189" width="66" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="7.6"></div></foreignObject>
  <rect x="230" y="188" width="80" height="36" class="ce"/>
  <rect x="420" y="188" width="80" height="36" class="ce"/>
  <rect x="30" y="246" width="260" height="80" rx="8" class="by"/>
  <text x="44" y="270" class="ttl">модель параметрлері</text>
  <rect x="310" y="246" width="270" height="80" rx="8" class="br"/>
  <text x="324" y="270" class="ttl">MSE қатесі</text>
  <g data-key="yh0" data-only="1">
    <rect x="230" y="80" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="81" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <rect x="230" y="116" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="117" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <rect x="230" y="152" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="153" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <rect x="230" y="188" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="189" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
  </g>
  <g data-key="er0" data-only="1">
    <rect x="420" y="80" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="81" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-4.3"></div></foreignObject>
    <rect x="420" y="116" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="117" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-4.3"></div></foreignObject>
    <rect x="420" y="152" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="153" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-1.6"></div></foreignObject>
    <rect x="420" y="188" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="189" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-7.6"></div></foreignObject>
  </g>
  <g data-key="p0" data-only="1">
    <foreignObject x="44" y="285" width="240" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="\mathbf w = [0,\ 0],\quad b = 0"></div></foreignObject>
  </g>
  <g data-key="l0" data-only="1">
    <foreignObject x="324" y="285" width="240" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="L = 24.325"></div></foreignObject>
  </g>
  <g data-key="yh1" data-only="1">
    <rect x="230" y="80" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="81" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="4.455"></div></foreignObject>
    <rect x="230" y="116" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="117" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="4.46"></div></foreignObject>
    <rect x="230" y="152" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="153" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="1.78"></div></foreignObject>
    <rect x="230" y="188" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="189" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="7.135"></div></foreignObject>
  </g>
  <g data-key="er1" data-only="1">
    <rect x="420" y="80" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="81" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0.155"></div></foreignObject>
    <rect x="420" y="116" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="117" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0.16"></div></foreignObject>
    <rect x="420" y="152" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="153" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0.18"></div></foreignObject>
    <rect x="420" y="188" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="189" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-0.465"></div></foreignObject>
  </g>
  <g data-key="p1" data-only="1">
    <foreignObject x="44" y="285" width="240" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="\mathbf w = [1.785,\ 0.89],\quad b = 0.89"></div></foreignObject>
  </g>
  <g data-key="l1" data-only="1">
    <foreignObject x="324" y="285" width="240" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="L = 0.0746"></div></foreignObject>
  </g>
  <g data-key="yh5" data-only="1">
    <rect x="230" y="80" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="81" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="4.45"></div></foreignObject>
    <rect x="230" y="116" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="117" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="4.45"></div></foreignObject>
    <rect x="230" y="152" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="153" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="1.45"></div></foreignObject>
    <rect x="230" y="188" width="80" height="36" class="cg"/>
    <foreignObject x="232" y="189" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="7.45"></div></foreignObject>
  </g>
  <g data-key="er5" data-only="1">
    <rect x="420" y="80" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="81" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0.15"></div></foreignObject>
    <rect x="420" y="116" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="117" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="0.15"></div></foreignObject>
    <rect x="420" y="152" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="153" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-0.15"></div></foreignObject>
    <rect x="420" y="188" width="80" height="36" class="cr"/>
    <foreignObject x="422" y="189" width="76" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-0.15"></div></foreignObject>
  </g>
  <g data-key="p5" data-only="1">
    <foreignObject x="44" y="285" width="240" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="\mathbf w = [2,\ 1],\quad b = 0.45"></div></foreignObject>
  </g>
  <g data-key="l5" data-only="1">
    <foreignObject x="324" y="285" width="240" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="L = 0.0225"></div></foreignObject>
  </g>
  <g data-key="d-pred" data-only="1">
    <foreignObject x="30" y="355" width="550" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="\hat y_i = w_1 x_{i1} + w_2 x_{i2} + b"></div></foreignObject>
    <foreignObject x="30" y="394" width="550" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span>бәрі бірден: <span data-tex="\hat{\mathbf y} = X\mathbf w + b"></span>, пішіндер <span data-tex="(4\times 2)\cdot(2\times 1) \to 4\times 1"></span></span></div></foreignObject>
    <foreignObject x="30" y="430" width="550" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span>бірінші жол: <span data-tex="\hat y_1 = 0\cdot 1 + 0\cdot 2 + 0 = 0"></span></span></div></foreignObject>
    <text x="30" y="484" class="cap">салмақтар әзірге нөл, сондықтан төрт болжам да 0-ге тең</text>
  </g>
  <g data-key="d-loss" data-only="1">
    <foreignObject x="30" y="356" width="550" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="L = \dfrac{1}{N}\sum_{i=1}^{N} (\hat y_i - y_i)^2"></div></foreignObject>
    <foreignObject x="30" y="416" width="550" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="= \dfrac{4.3^2 + 4.3^2 + 1.6^2 + 7.6^2}{4} = \dfrac{97.3}{4} = 24.325"></div></foreignObject>
    <text x="30" y="498" class="cap">квадрат әр қатені оң етеді, ал үлкен қателерді айқынырақ көрсетеді</text>
  </g>
  <g data-key="d-grad" data-only="1">
    <foreignObject x="30" y="354" width="550" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \mathbf w} = \dfrac{2}{N}\,X^{\top}(\hat{\mathbf y} - \mathbf y) = [-17.85,\ -8.9]"></div></foreignObject>
    <foreignObject x="30" y="412" width="550" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial b} = \dfrac{2}{N}\sum_{i}(\hat y_i - y_i) = -8.9"></div></foreignObject>
    <foreignObject x="30" y="476.5" width="550" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>X.T @ err тағы да матрицаларды көбейтеді: <span data-tex="(2\times 4)\cdot(4\times 1) \to 2\times 1"></span></span></div></foreignObject>
    <text x="30" y="526" class="cap">екі градиент те теріс: w мен b-ны арттырсақ, қате азаяды</text>
  </g>
  <g data-key="d-step" data-only="1">
    <foreignObject x="30" y="362" width="550" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf w \leftarrow [0,\ 0] - 0.1\cdot[-17.85,\ -8.9] = [1.785,\ 0.89]"></div></foreignObject>
    <foreignObject x="30" y="402" width="550" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="b \leftarrow 0 - 0.1\cdot(-8.9) = 0.89"></div></foreignObject>
    <foreignObject x="30" y="444" width="550" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span>бір қадамдағы қате: <span data-tex="24.325 \to 0.0746"></span></span></div></foreignObject>
    <text x="30" y="498" class="cap">алғашқы үш болжам сәл жоғары, төртіншісі 0.465-ке төмен</text>
  </g>
  <g data-key="d-loop" data-only="1">
    <text x="30" y="372" class="ttl">қадамдар бойынша қате</text>
    <rect x="30" y="386" width="80" height="34" class="tc"/>
    <foreignObject x="32" y="387" width="76" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="\text{қадам}"></div></foreignObject>
    <rect x="110" y="386" width="90" height="34" class="tc"/>
    <foreignObject x="112" y="387" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject>
    <rect x="200" y="386" width="90" height="34" class="tc"/>
    <foreignObject x="202" y="387" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject>
    <rect x="290" y="386" width="90" height="34" class="tc"/>
    <foreignObject x="292" y="387" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="10"></div></foreignObject>
    <rect x="380" y="386" width="90" height="34" class="tc"/>
    <foreignObject x="382" y="387" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="100"></div></foreignObject>
    <rect x="470" y="386" width="90" height="34" class="tc"/>
    <foreignObject x="472" y="387" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="500"></div></foreignObject>
    <rect x="30" y="420" width="80" height="34" class="tc"/>
    <foreignObject x="32" y="421" width="76" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject>
    <rect x="110" y="420" width="90" height="34" class="tc"/>
    <foreignObject x="112" y="421" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="24.325"></div></foreignObject>
    <rect x="200" y="420" width="90" height="34" class="tc"/>
    <foreignObject x="202" y="421" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="0.0746"></div></foreignObject>
    <rect x="290" y="420" width="90" height="34" class="tc"/>
    <foreignObject x="292" y="421" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="0.0407"></div></foreignObject>
    <rect x="380" y="420" width="90" height="34" class="tc"/>
    <foreignObject x="382" y="421" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="0.0227"></div></foreignObject>
    <rect x="470" y="420" width="90" height="34" class="tc"/>
    <foreignObject x="472" y="421" width="86" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="0.0225"></div></foreignObject>
    <text x="30" y="484" class="cap">200 қадамнан кейін қате өзгермейді дерлік: қалған 0.0225 деректердегі шу</text>
    <foreignObject x="30" y="490.5" width="550" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="\hat y = 2x_1 + x_2 + 0.45"></span> жазықтығы барлық нүктеден өтпейді: қателері <span data-tex="\pm 0.15"></span></span></div></foreignObject>
  </g>
  <g data-key="d-new" data-only="1">
    <foreignObject x="30" y="356" width="550" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>жаңа объект <span data-tex="\mathbf x = [1,\ 1]"></span></span></div></foreignObject>
    <foreignObject x="30" y="393" width="550" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400" data-tex="\hat y = 2\cdot 1 + 1\cdot 1 + 0.45 = 3.45"></div></foreignObject>
    <text x="30" y="452" class="cap">predict(X_new, w, b): оқытылған w мен b екі айнымалыда сақталады,</text>
    <text x="30" y="472" class="cap">оларды predict-ке өзіңіз беруіңіз керек</text>
  </g>
  <rect x="600" y="30" width="330" height="530" rx="8" class="codebox"/>
  <text x="614" y="56" class="ttl">NumPy-дағы код</text>
  <g data-key="k-def">
    <text x="614" y="88" class="code">def train(X, y, lr=0.1, steps=500):</text>
  </g>
  <g data-key="k-init">
    <text x="614" y="109" class="code">    n, m = X.shape</text>
    <text x="614" y="130" class="code">    w = np.zeros(m)</text>
    <text x="614" y="151" class="code">    b = 0.0</text>
  </g>
  <g data-key="k-loop">
    <text x="614" y="172" class="code">    for step in range(steps):</text>
    <text x="614" y="319" class="code">    return w, b</text>
  </g>
  <g data-key="k-pred">
    <text x="614" y="193" class="code">        y_hat = X @ w + b</text>
  </g>
  <g data-key="k-err">
    <text x="614" y="214" class="code">        err = y_hat - y</text>
  </g>
  <g data-key="k-grad">
    <text x="614" y="235" class="code">        dw = 2 / n * (X.T @ err)</text>
    <text x="614" y="256" class="code">        db = 2 / n * err.sum()</text>
  </g>
  <g data-key="k-step">
    <text x="614" y="277" class="code">        w -= lr * dw</text>
    <text x="614" y="298" class="code">        b -= lr * db</text>
  </g>
  <g data-key="k-new">
    <text x="614" y="361" class="code">def predict(X, w, b):</text>
    <text x="614" y="382" class="code">    return X @ w + b</text>
  </g>
  <g data-key="k-loss">
    <text x="614" y="424" class="code">def mse(y_hat, y):</text>
    <text x="614" y="445" class="code">    return ((y_hat - y) ** 2).mean()</text>
  </g>
  <text x="614" y="540" class="cap">әр жолды өзім жазамын</text>
  <text x="30" y="588" class="legend">көк: деректер · сары: параметрлер · жасыл: болжам · қызыл: қате мен градиент</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="p0 k-def k-init" data-focus="p0 k-init">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Төрт объект, екі белгі, үш параметр</h4>
      <p>Кестенің әр жолы бір объектіні сипаттайды: екі белгі <span class="math-inline" data-tex="x_1, x_2"></span> және дұрыс жауап <span class="math-inline" data-tex="y"></span>. Белгілер пішіні <code>(4, 2)</code> болатын <code>X</code> матрицасын, жауаптар пішіні <code>(4,)</code> болатын <code>y</code> векторын құрайды. Модельді үш сан сипаттайды: екі салмақ <code>w</code> және ығысу <code>b</code>. Нөлдерден бастаймын: <code>w = np.zeros(m)</code>, мұндағы <code>m = 2</code> белгілер саны.</p>
    </div>
    <div class="step-panel" data-on="p0 yh0 d-pred k-pred" data-focus="yh0 d-pred k-pred">
      <div class="step-kicker">2-қадам · болжам</div>
      <h4>Болжам матрицаны векторға көбейтеді</h4>
      <p><code>y_hat = X @ w + b</code> жолы болжамды барлық объектіге бірден есептейді: <code>X</code>-тің әр жолы <code>w</code>-ға скаляр көбейтіледі, нәтижеге <code>b</code> қосылады. Бұл 1-бөлімдегі көбейту, тек оң жақ матрицасы бір бағаннан тұрады. Салмақтар нөл болғанда, барлық болжам да нөлге тең.</p>
    </div>
    <div class="step-panel" data-on="p0 yh0 er0 l0 d-loss k-err k-loss" data-focus="er0 l0 d-loss k-err k-loss">
      <div class="step-kicker">3-қадам · қате</div>
      <h4>Қате айырмалар квадраттарының орташасына тең</h4>
      <p><code>err = y_hat - y</code> әр объектінің айырмасын береді: қазір барлық болжам жауаптардан кіші, сондықтан қателер теріс. <code>mse</code> функциясы оларды квадраттап, орташасын алады: <span class="math-inline" data-tex="L = 24.325"></span>. Оқыту бұл санды мүмкіндігінше азайтуы керек.</p>
    </div>
    <div class="step-panel" data-on="p0 yh0 er0 l0 d-grad k-grad" data-focus="d-grad k-grad">
      <div class="step-kicker">4-қадам · градиент</div>
      <h4>Градиент салмақтарды қай жаққа жылжыту керегін көрсетеді</h4>
      <p>Градиент қатенің әр параметр бойынша туындыларын жинайды. Сызықтық регрессияда ол екі жолмен есептеледі: <code>dw = 2 / n * (X.T @ err)</code> және <code>db = 2 / n * err.sum()</code>. Таңбасы қатенің қай жаққа өсетінін айтады: екі градиент те теріс, демек, салмақтар өссе, қате азаяды.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · бірінші салмақ</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="\tfrac{2}{4}\,(1\cdot(-4.3) + 2\cdot(-4.3) + 0\cdot(-1.6) + 3\cdot(-7.6))"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="\partial L/\partial w_1 = -17.85"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="x_1"></span> белгісінің бағаны қателер бағанына скаляр көбейтіледі, <code>X.T @ err</code> көбейтіндісінің бір жолы шығады.</p>
      </div>
    </div>
    <div class="step-panel" data-on="p1 yh1 er1 l1 d-step k-step" data-focus="p1 l1 d-step k-step">
      <div class="step-kicker">5-қадам · қадам жасау</div>
      <h4>Параметрлер градиентке қарсы жылжиды</h4>
      <p><code>w -= lr * dw</code>: әр параметрден оның <code>lr = 0.1</code> қадамына көбейтілген градиенті алынады. Салмақтар <code>[1.785, 0.89]</code>, ығысу <code>0.89</code> болды. Жаңа параметрлермен болжамдар жауаптарға өте жақын, қате 24.325-тен 0.0746-ға түсті.</p>
    </div>
    <div class="step-panel" data-on="p5 yh5 er5 l5 d-loop k-loop" data-focus="p5 l5 d-loop k-loop">
      <div class="step-kicker">6-қадам · цикл</div>
      <h4>500 қайталаудан кейін параметрлер өзгермейді</h4>
      <p>2–5-қадамдар <code>for step in range(steps)</code> циклінде қайталанады. Бірінші қадам қатенің бәрін дерлік жойды, әрі қарай ол баяу азайып, 500-қадамға қарай 0.0225-те тоқтайды. Осы сәттегі параметрлер <code>w = [2, 1]</code>, <code>b = 0.45</code>: бұл деректерде одан кіші қате алу мүмкін емес.</p>
    </div>
    <div class="step-panel" data-on="p5 l5 d-new k-new" data-focus="d-new k-new">
      <div class="step-kicker">7-қадам · жаңа объект</div>
      <h4>Оқытылған модель: үш сан және формула</h4>
      <p>Жаңа объектінің жауабын болжау үшін тек <code>X @ w + b</code> формуласы және табылған <code>w</code> мен <code>b</code> керек: <code>[1, 1]</code> үшін 3.45 шығады. Оқытылған параметрлер екі айнымалыда тұр, оларды <code>predict</code>-ке өзіңіз беруіңіз керек.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>Файл толығымен мынадай:</p>

<pre><code>import numpy as np

X = np.array([[1, 2], [2, 0], [0, 1], [3, 1]], dtype=float)
y = np.array([4.3, 4.3, 1.6, 7.6])

def train(X, y, lr=0.1, steps=500):
    n, m = X.shape
    w = np.zeros(m)
    b = 0.0
    for step in range(steps):
        y_hat = X @ w + b              # барлық объектінің болжамы
        err = y_hat - y                # әр объектідегі қате
        dw = 2 / n * (X.T @ err)       # салмақтар бойынша градиент
        db = 2 / n * err.sum()         # ығысу бойынша градиент
        w -= lr * dw                   # градиентке қарсы қадам
        b -= lr * db
    return w, b

def predict(X, w, b):
    return X @ w + b

def mse(y_hat, y):
    return ((y_hat - y) ** 2).mean()

w, b = train(X, y)
print(w.round(4), round(b, 4))                    # [2. 1.] 0.45
print(mse(predict(X, w, b), y).round(4))          # 0.0225
print(predict(np.array([[1, 1]]), w, b).round(4)) # [3.45]</code></pre>

<div class="callout-yellow">
  <strong>Бұл нұсқада не жетіспейді:</strong> оқытылған <code>w</code> мен <code>b</code> екі бөлек айнымалыда жатыр, оларды өзіңіз сақтап, <code>predict</code>-ке дұрыс ретпен беруіңіз керек. Оқытуға дейін <code>predict(X, None, None)</code> шақырсаңыз, Python <code>@</code> ішінде <code>TypeError</code> қатесімен құлайды, ал хабарламадан модельдің оқытылмағаны түсініксіз. <code>lr</code> мен <code>steps</code> баптаулары нәтиженің жанында еш жерде жазылмаған. Мұның бәрін келесі бөлімде бір объект шешеді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> NumPy-дағы сызықтық регрессия цикл ішіндегі төрт жолға сыяды: <code>X @ w + b</code>, <code>y</code>-пен айырма, <code>X.T @ err</code> және градиентке қарсы жылжу. NumPy жылдам <code>@</code> пен <code>.T</code> береді, ал модель, оқыту және параметрлерді сақтау сіздің кодыңызда қалады.
</div>

<hr>

<h2 id="part-6">6-бөлім. Сол модель scikit-learn-де: атрибуттары мен әдістері бар объект</h2>

<p>
  scikit-learn NumPy сияқты орнатылады, бірақ жаңадан бастаушыға бір тұзағы бар: pip-ке берілетін пакет атауы мен import-тағы атау әртүрлі.
</p>

<pre><code>(.venv) C:\Users\work\proj&gt; pip install scikit-learn
(.venv) C:\Users\work\proj&gt; python -c "import sklearn; print(sklearn.__version__)"
1.9.1</code></pre>

<p>
  NumPy-дың міндетті тәуелділіктері болған жоқ. scikit-learn-де олар бар, жетіспейтін wheel файлдарын pip өзі жүктейді: <code>pip show scikit-learn</code> мына жолды шығарады: <code>Requires: joblib, narwhals, numpy, scipy, threadpoolctl</code>. <code>site-packages</code> ішінде бірнеше папка пайда болады:
</p>

<pre><code>C:\Users\work\proj\.venv\Lib\site-packages\
├── sklearn\                      ← import sklearn
│   ├── __init__.py
│   ├── base.py                   ← BaseEstimator, RegressorMixin: модельдердің ортақ аналық кластары
│   ├── linear_model\_base.py     ← LinearRegression: кәдімгі Python
│   ├── model_selection\          ← cross_val_score, GridSearchCV
│   ├── utils\validation.py       ← check_is_fitted, validate_data
│   └── …                         ← қасында компиляцияланған .pyd модульдері де бар
├── scipy\                        ← lstsq және LAPACK
├── joblib\  threadpoolctl\  narwhals\
└── scikit_learn-1.9.1.dist-info\</code></pre>

<p>5-бөлімдегі сол есеп, төрт жолмен:</p>

<pre><code>from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X, y)
print(model.coef_, round(model.intercept_, 4))    # [2. 1.] 0.45
print(model.predict([[1, 1]]))                    # [3.45]</code></pre>

<p>
  Сандар менікімен бірдей, бірақ басқаша алынған: <code>fit</code> градиенттік түсудің 500 қадамын жасамайды, ең кіші квадраттар есебін бір шақыруда дәл шешеді. Екі функция мен екі айнымалының орнына енді бір <strong>объект</strong> бар. Оның ішінде не жатқанын және әдістері қайдан алынатынын қарайық.
</p>

<div class="stage" id="stageEstimator" tabindex="0">
  <div class="stage-figure">
<svg id="es" viewBox="0 0 960 600" role="img" aria-label="LinearRegression объектісі: конструктордан келген баптаулар, fit ішінде үйренілген атрибуттар және аналық кластардан мұраға алынған әдістер; сол жақта консольдегі командалар">
  <style>
    #es { font-family: Helvetica, Arial, sans-serif; }
    #es .codebox { fill: #F4F2EC; stroke: #3576C0; stroke-width: 1.5; }
    #es .obj { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.3; }
    #es .sy { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.4; }
    #es .sg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.4; }
    #es .sb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.4; }
    #es .hl { fill: none; stroke: #3576C0; stroke-width: 2.5; }
    #es .ttl { font-size: 15px; font-weight: 700; fill: #111111; }
    #es .sub { font-size: 13px; font-weight: 700; fill: #5E5850; }
    #es .cap { font-size: 13px; fill: #5E5850; }
    #es .code { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #es .out { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #5E5850; }
    #es .err { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #C30B0A; }
    #es .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #es .edger { stroke: #C30B0A; stroke-width: 1.8; fill: none; stroke-dasharray: 5 3; }
    #es .edgeg { stroke: #73B222; stroke-width: 2; fill: none; }
    #es .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="es-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="es-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="es-arwg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
  <rect x="30" y="30" width="420" height="480" rx="8" class="codebox"/>
  <text x="44" y="56" class="ttl">Python консолі</text>
  <g data-key="c1" data-only="1">
    <text x="44" y="90" class="code">&gt;&gt;&gt; model = LinearRegression()</text>
  </g>
  <g data-key="c2" data-only="1">
    <text x="44" y="128" class="code">&gt;&gt;&gt; model.get_params()</text>
    <text x="44" y="150" class="out">{'copy_X': True, 'fit_intercept': True,</text>
    <text x="44" y="168" class="out">'n_jobs': None, 'positive': False, 'tol': 1e-06}</text>
  </g>
  <g data-key="c3" data-only="1">
    <text x="44" y="206" class="code">&gt;&gt;&gt; model.predict([[1, 1]])</text>
    <text x="44" y="228" class="err">NotFittedError: This LinearRegression</text>
    <text x="44" y="246" class="err">instance is not fitted yet. ...</text>
  </g>
  <g data-key="c4" data-only="1">
    <text x="44" y="284" class="code">&gt;&gt;&gt; model.fit(X, y)</text>
    <text x="44" y="306" class="out">LinearRegression()</text>
  </g>
  <g data-key="c5" data-only="1">
    <text x="44" y="344" class="code">&gt;&gt;&gt; model.coef_, round(model.intercept_, 4)</text>
    <text x="44" y="366" class="out">(array([2., 1.]), 0.45)</text>
  </g>
  <g data-key="c6" data-only="1">
    <text x="44" y="404" class="code">&gt;&gt;&gt; model.predict([[1, 1]])</text>
    <text x="44" y="426" class="out">array([3.45])</text>
  </g>
  <g data-key="c7" data-only="1">
    <text x="44" y="464" class="code">&gt;&gt;&gt; model.score(X, y)</text>
    <text x="44" y="486" class="out">0.9950248756218906</text>
  </g>
  <rect x="480" y="30" width="450" height="530" rx="8" class="obj"/>
  <text x="494" y="56" class="ttl">model: LinearRegression класының объектісі</text>
  <rect x="494" y="72" width="422" height="150" rx="6" class="sy"/>
  <text x="506" y="94" class="sub">баптаулар: __init__-тен, атында _ жоқ</text>
  <rect x="494" y="234" width="422" height="150" rx="6" class="sg"/>
  <text x="506" y="256" class="sub">fit-те үйренілген: соңында _ бар</text>
  <rect x="494" y="396" width="422" height="150" rx="6" class="sb"/>
  <text x="506" y="418" class="sub">әдістер: қайда анықталған</text>
  <g data-key="hyp" data-only="1">
    <text x="506" y="118" class="code">fit_intercept</text>
    <text x="650" y="118" class="code">= True</text>
    <text x="506" y="138" class="code">copy_X</text>
    <text x="650" y="138" class="code">= True</text>
    <text x="506" y="158" class="code">tol</text>
    <text x="650" y="158" class="code">= 1e-06</text>
    <text x="506" y="178" class="code">n_jobs</text>
    <text x="650" y="178" class="code">= None</text>
    <text x="506" y="198" class="code">positive</text>
    <text x="650" y="198" class="code">= False</text>
  </g>
  <g data-key="empty" data-only="1">
    <text x="705" y="316" class="cap" text-anchor="middle">бос: fit әлі шақырылған жоқ</text>
  </g>
  <g data-key="learned" data-only="1">
    <text x="506" y="280" class="code">n_features_in_</text>
    <text x="650" y="280" class="code">= 2</text>
    <text x="506" y="300" class="code">coef_</text>
    <text x="650" y="300" class="code">= [2., 1.]</text>
    <text x="506" y="320" class="code">intercept_</text>
    <text x="650" y="320" class="code">= 0.45</text>
    <text x="506" y="340" class="code">rank_</text>
    <text x="650" y="340" class="code">= 2</text>
    <text x="506" y="360" class="code">singular_</text>
    <text x="650" y="360" class="code">= [2.303, 1.303]</text>
  </g>
  <g data-key="meth">
    <text x="506" y="444" class="code">fit(X, y)</text>
    <text x="650" y="444" class="cap">LinearRegression</text>
    <text x="506" y="470" class="code">predict(X)</text>
    <text x="650" y="470" class="cap">MultiOutputLinearModel</text>
    <text x="506" y="496" class="code">score(X, y)</text>
    <text x="650" y="496" class="cap">RegressorMixin</text>
    <text x="506" y="522" class="code">get_params()</text>
    <text x="650" y="522" class="cap">BaseEstimator</text>
  </g>
  <g data-key="hl-fit" data-only="1">
    <rect x="500" y="427" width="410" height="24" rx="5" class="hl"/>
  </g>
  <g data-key="hl-pred" data-only="1">
    <rect x="500" y="453" width="410" height="24" rx="5" class="hl"/>
  </g>
  <g data-key="hl-score" data-only="1">
    <rect x="500" y="479" width="410" height="24" rx="5" class="hl"/>
  </g>
  <g data-key="hl-gp" data-only="1">
    <rect x="500" y="505" width="410" height="24" rx="5" class="hl"/>
  </g>
  <g data-key="a-gp" data-only="1">
    <path d="M 452 138 C 470 138, 470 150, 490 150" class="edge" marker-end="url(#es-arw)"/>
  </g>
  <g data-key="a-nf" data-only="1">
    <path d="M 452 216 C 472 216, 472 300, 490 300" class="edger" marker-end="url(#es-arwr)"/>
  </g>
  <g data-key="a-fit" data-only="1">
    <path d="M 452 292 C 470 292, 470 280, 490 280" class="edgeg" marker-end="url(#es-arwg)"/>
  </g>
  <g data-key="n1" data-only="1">
    <text x="30" y="540" class="cap">__init__ тек аргументтерді self-ке жазады</text>
  </g>
  <g data-key="n2" data-only="1">
    <text x="30" y="540" class="cap">get_params __init__ аргументтерінің атын оқиды</text>
  </g>
  <g data-key="n3" data-only="1">
    <text x="30" y="540" class="cap">check_is_fitted vars(model)-дан _-пен аяқталатын ат таппады</text>
  </g>
  <g data-key="n4" data-only="1">
    <text x="30" y="540" class="cap">fit атрибуттарды жазып, self қайтарды: шыққаны сол</text>
  </g>
  <g data-key="n5" data-only="1">
    <foreignObject x="30" y="522.5" width="440" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>5-бөлімдегі train бергендей <span data-tex="\mathbf w = [2,\ 1]"></span> және <span data-tex="b = 0.45"></span></span></div></foreignObject>
  </g>
  <g data-key="n6" data-only="1">
    <foreignObject x="30" y="522.5" width="440" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>predict ішінде: <span data-tex="[1,\ 1]\cdot[2,\ 1] + 0.45 = 3.45"></span></span></div></foreignObject>
  </g>
  <g data-key="n7" data-only="1">
    <foreignObject x="30" y="522.5" width="440" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>score мынаны есептейді: <span data-tex="R^2 = 1 - 0.09/18.09 \approx 0.995"></span></span></div></foreignObject>
  </g>
  <g data-key="n8" data-only="1">
    <text x="30" y="540" class="cap">аналық кластар: RegressorMixin → … → LinearModel → BaseEstimator</text>
  </g>
  <text x="30" y="588" class="legend">сары: баптаулар · жасыл: деректерден үйренілген · көк: әдістер · қызыл: қате</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="c1 hyp empty meth n1" data-focus="c1 hyp n1">
      <div class="step-kicker">1-қадам · жасау</div>
      <h4>Конструктор баптауларды есте сақтайды</h4>
      <p><code>LinearRegression()</code> объект жасап, оның <code>__init__</code> әдісін шақырады. Ол тек аргументтерді сол аттас атрибуттарға жазады: <code>self.fit_intercept = fit_intercept</code> және т.б. Мен аргумент бермедім, сондықтан әдепкі мәндер алынды. Объект әлі деректерді көрген жоқ.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 hyp empty meth hl-gp a-gp n2" data-focus="c2 hl-gp a-gp n2">
      <div class="step-kicker">2-қадам · get_params</div>
      <h4>Баптауларды бір әдіспен оқуға болады</h4>
      <p><code>LinearRegression</code> класында <code>get_params</code> әдісі жоқ: ол sklearn-нің барлық моделінің ортақ аналық класы <code>BaseEstimator</code>-дан келген. Әдіс <code>__init__</code> сигнатурасында қандай аргументтер аталғанын қарап, сол аттас атрибуттардың ағымдағы мәндері бар сөздік қайтарады.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 c3 hyp empty meth a-nf n3" data-focus="c3 a-nf empty n3">
      <div class="step-kicker">3-қадам · оқытуға дейін</div>
      <h4>fit-ке дейінгі predict: түсінікті қате</h4>
      <p>Әзірге болжайтын ештеңе жоқ: салмақтар жоқ. Түсініксіз <code>AttributeError</code> орнына sklearn <code>fit</code>-ті шақыруға кеңес беретін <code>NotFittedError</code> шығарады. Тексеру қарапайым: <code>check_is_fitted</code> функциясы объектінің атрибуттары арасынан <code>_</code>-пен аяқталатын аттарды іздейді.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 c3 c4 hyp meth learned hl-fit a-fit n4" data-focus="c4 learned a-fit n4">
      <div class="step-kicker">4-қадам · fit</div>
      <h4>fit үйренгенін объектіге жазады</h4>
      <p><code>model.fit(X, y)</code> шақыруы <code>X</code> пен <code>y</code> пішіндерін тексеріп, ең кіші квадраттар есебін шешеді де, нәтижені объектінің атрибуттарына жазады. Әдістің өзі <code>self</code>-ті, яғни сол объектіні қайтарады, сондықтан консоль <code>LinearRegression()</code> деп шығарды және шақыруларды тізбектеп жазуға болады: <code>LinearRegression().fit(X, y).predict(...)</code>.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 c3 c4 c5 hyp meth learned n5" data-focus="c5 learned n5">
      <div class="step-kicker">5-қадам · атрибуттар</div>
      <h4>Үйренілгені соңында астыңғы сызығы бар атрибуттарда сақталады</h4>
      <p><code>coef_</code> ішінде салмақтар, <code>intercept_</code> ішінде ығысу жатыр; бұл 5-бөлімдегі менің <code>w</code> мен <code>b</code>, сандары да сол. Қасында қызметтік атрибуттар бар: <code>n_features_in_</code> оқыту кезінде қанша белгі болғанын сақтайды, <code>rank_</code> пен <code>singular_</code> шешімнің қосымша нәтижелері. Соңындағы астыңғы сызық sklearn келісімін білдіреді: сіз бермеген, деректерден алынғанның бәрі осылай белгіленеді.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 c3 c4 c5 c6 hyp meth learned hl-pred n6" data-focus="c6 hl-pred n6">
      <div class="step-kicker">6-қадам · predict</div>
      <h4>predict менікіндей формуламен есептейді</h4>
      <p><code>predict</code> ішінде <code>return X @ coef_ + self.intercept_</code> жолы тұр. Бұл 5-бөлімдегі менің <code>predict</code> функциям, тек салмақтар аргументтерден емес, объектінің атрибуттарынан алынады. Оларды енді берудің қажеті жоқ: олар объектінің өзінде сақталады.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 c3 c4 c5 c6 c7 hyp meth learned hl-score n7" data-focus="c7 hl-score n7">
      <div class="step-kicker">7-қадам · score</div>
      <h4>score аналық кластан келген</h4>
      <p><code>score</code> детерминация коэффициенті <span class="math-inline" data-tex="R^2"></span>-ті есептейді: бірден қателер квадраттары қосындысының (0.09) жауаптардың орташа айналасындағы шашырауына (18.09) қатынасын азайтады. Әдіс <code>RegressorMixin</code> ішінде бір рет жазылған және кез келген регрессияда жұмыс істейді: оның <code>predict</code> әдісін шақырып, <code>y</code>-пен салыстырады.</p>
    </div>
    <div class="step-panel" data-on="c1 c2 c3 c4 c5 c6 c7 hyp meth learned n8" data-focus="meth n8">
      <div class="step-kicker">8-қадам · қорытынды</div>
      <h4>Модель объектісі: баптаулар, үйренілген мәндер, әдістер</h4>
      <p>Объектіде үш түрлі мазмұн бар. Баптаулар конструкторда беріледі және <code>fit</code>-тен кейін өзгермейді. Үйренілген атрибуттар <code>fit</code>-те пайда болып, <code>predict</code>-те оқылады. Әдістер аналық кластар тізбегінен жиналған: <code>fit</code> өзінікі, <code>predict</code> сызықтық модельдерден, <code>score</code> барлық регрессиядан, <code>get_params</code> sklearn-нің барлық моделінен.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>5-бөлімдегі менің нұсқам мен sklearn объектісі бір сұрақтарға жауап береді:</p>

<table class="shape-table">
  <tr><th></th><th>NumPy, 5-бөлім</th><th>scikit-learn</th></tr>
  <tr><td>Баптаулар</td><td><code>train</code> функциясының <code>lr</code>, <code>steps</code> аргументтері</td><td>конструктор аргументтері: <code>LinearRegression(fit_intercept=True)</code></td></tr>
  <tr><td>Оқыту</td><td><code>w, b = train(X, y)</code></td><td><code>model.fit(X, y)</code></td></tr>
  <tr><td>Параметрлер қайда сақталады</td><td><code>w</code>, <code>b</code> айнымалылары</td><td><code>model.coef_</code>, <code>model.intercept_</code> атрибуттары</td></tr>
  <tr><td>Болжам</td><td><code>predict(X, w, b)</code></td><td><code>model.predict(X)</code></td></tr>
  <tr><td>Бағалау</td><td><code>mse(predict(X, w, b), y)</code></td><td><code>model.score(X, y)</code>, бұл MSE емес, <span class="math-inline" data-tex="R^2"></span></td></tr>
  <tr><td>Оқытуға дейінгі шақыру</td><td><code>@</code> ішінде бір жерде <code>TypeError</code></td><td>кеңесі бар <code>NotFittedError</code></td></tr>
</table>

<div class="callout-blue">
  <strong>Неге бір аттардың соңында астыңғы сызық бар, екіншілерінде жоқ:</strong> sklearn-нің барлық моделі үшін осылай келісілген. Конструктор аргументтері өз аттарымен өзгеріссіз сақталады: <code>fit_intercept</code>, <code>tol</code>. <code>fit</code> ішінде деректерден есептелгеннің бәрінің соңында <code>_</code> тұрады: <code>coef_</code>, <code>intercept_</code>, <code>n_features_in_</code>. «Модель оқытылған ба?» деген тексеру осы келісімге сүйенеді: <code>check_is_fitted</code> мұндай аттарды <code>vars(model)</code> ішінен іздейді.
</div>

<h3>Түпнұсқаның ішінде: LinearRegression бастапқы коды</h3>

<p>
  NumPy-дағы <code>matmul</code>-дан айырмашылығы, <code>LinearRegression</code> коды Python-да жазылған және оны GitHub-тан іздеудің қажеті жоқ: ол <code>site-packages\sklearn\linear_model\_base.py</code> файлында жатыр, оны редакторда ашуға немесе интерпретатордан <code>import inspect; print(inspect.getsource(LinearRegression.fit))</code> командасымен шығаруға болады. Жол нөмірлері жылжымауы үшін төмендегі сілтемелер <code>1.9.1</code> тегіне апарады.
</p>

<table class="shape-table">
  <tr><th>scikit-learn ішіндегі файл</th><th>Онда не бар</th></tr>
  <tr><td><a class="src" href="https://github.com/scikit-learn/scikit-learn/blob/1.9.1/sklearn/linear_model/_base.py#L638-L652" target="_blank" rel="noopener"><code>linear_model/_base.py</code></a></td><td><code>LinearRegression.__init__</code>: <code>self.ат = ат</code> түріндегі бес меншіктеу, басқа ештеңе жоқ</td></tr>
  <tr><td><a class="src" href="https://github.com/scikit-learn/scikit-learn/blob/1.9.1/sklearn/linear_model/_base.py#L654-L760" target="_blank" rel="noopener"><code>linear_model/_base.py</code></a></td><td><code>LinearRegression.fit</code>: деректерді тексеру, центрлеу, <code>linalg.lstsq</code>, ығысу, <code>return self</code></td></tr>
  <tr><td><a class="src" href="https://github.com/scikit-learn/scikit-learn/blob/1.9.1/sklearn/linear_model/_base.py#L291-L299" target="_blank" rel="noopener"><code>linear_model/_base.py</code></a></td><td><code>LinearModel._decision_function</code>: <code>predict</code> соны орындайды</td></tr>
  <tr><td><a class="src" href="https://github.com/scikit-learn/scikit-learn/blob/1.9.1/sklearn/base.py#L219-L270" target="_blank" rel="noopener"><code>base.py</code></a></td><td><code>BaseEstimator.get_params</code>: аттар <code>__init__</code> сигнатурасынан алынады</td></tr>
  <tr><td><a class="src" href="https://github.com/scikit-learn/scikit-learn/blob/1.9.1/sklearn/base.py#L672-L716" target="_blank" rel="noopener"><code>base.py</code></a></td><td><code>RegressorMixin.score</code>: <code>predict</code> және <code>r2_score</code></td></tr>
  <tr><td><a class="src" href="https://github.com/scikit-learn/scikit-learn/blob/1.9.1/sklearn/utils/validation.py#L1599-L1634" target="_blank" rel="noopener"><code>utils/validation.py</code></a></td><td><code>_is_fitted</code>: соңында <code>_</code> бар атрибуттарды іздеу</td></tr>
</table>

<p>Сызықтық модельдің бүкіл <code>predict</code> әдісі тоғыз жол алады, оларды дайындықсыз оқуға болады:</p>

<pre><code># sklearn/linear_model/_base.py, LinearModel класы
def _decision_function(self, X):
    check_is_fitted(self)

    X = validate_data(self, X, accept_sparse=["csr", "csc", "coo"], reset=False)
    coef_ = self.coef_
    if coef_.ndim == 1:
        return X @ coef_ + self.intercept_
    else:
        return X @ coef_.T + self.intercept_</code></pre>

<p>
  <code>return X @ coef_ + self.intercept_</code> жолы 5-бөлімдегі менің <code>predict</code> функциямды қайталайды. <code>else</code> тармағы модель бірден бірнеше жауап болжап, <code>coef_</code> матрица сақтағанда керек. Менің кодымнан машиналық кодқа дейінгі бүкіл шақырулар жолымен жүріп өтейік.
</p>

<div class="stage" id="stageSkSource" tabindex="0">
  <div class="stage-figure">
<svg id="ss" viewBox="0 0 960 580" role="img" aria-label="fit, predict және score шақыруларының scikit-learn, SciPy және NumPy бастапқы коды арқылы машиналық кодқа дейінгі жолы">
  <style>
    #ss { font-family: Helvetica, Arial, sans-serif; }
    #ss .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ss .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ss .bm { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; stroke-dasharray: 6 3; }
    #ss .band { stroke: #C8C3B6; stroke-width: 1; stroke-dasharray: 5 4; }
    #ss .band-t { font-size: 13px; font-weight: 700; fill: #5E5850; }
    #ss .ttl { font-size: 14px; font-weight: 700; fill: #111111; }
    #ss .mono { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #ss .file { font-family: "Courier New", Courier, monospace; font-size: 12px; fill: #8c7106; }
    #ss .cap { font-size: 12.5px; fill: #5E5850; }
    #ss .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #ss .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ss-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="ss-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="ss-arwg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
  <text x="24" y="28" class="band-t">сіздің код</text>
  <line x1="20" y1="106" x2="940" y2="106" class="band"/>
  <text x="24" y="120" class="band-t">scikit-learn: кәдімгі Python</text>
  <line x1="20" y1="358" x2="940" y2="358" class="band"/>
  <text x="24" y="372" class="band-t">SciPy және NumPy</text>
  <line x1="20" y1="448" x2="940" y2="448" class="band"/>
  <text x="24" y="462" class="band-t">машиналық код</text>
  <g data-key="u">
    <rect x="30" y="40" width="290" height="56" rx="8" class="bx"/>
    <text x="42" y="74" class="mono">model.fit(X, y)</text>
    <rect x="335" y="40" width="290" height="56" rx="8" class="bx"/>
    <text x="347" y="74" class="mono">model.predict(X_new)</text>
    <rect x="640" y="40" width="290" height="56" rx="8" class="bx"/>
    <text x="652" y="64" class="mono">model.score(X, y)</text>
    <text x="652" y="84" class="mono">model.get_params()</text>
  </g>
  <g data-key="f-sk" data-only="1">
    <rect x="30" y="132" width="290" height="228" rx="8" class="by"/>
    <text x="42" y="156" class="ttl">LinearRegression.fit</text>
    <text x="42" y="174" class="file">sklearn/linear_model/_base.py</text>
    <text x="42" y="200" class="mono">validate_data(self, X, y)</text>
    <text x="42" y="218" class="cap">пішін мен тип, n_features_in_</text>
    <text x="42" y="244" class="mono">_preprocess_data(...)</text>
    <text x="42" y="288" class="mono">linalg.lstsq(X, y)</text>
    <text x="42" y="306" class="cap">центрленген деректегі салмақ</text>
    <text x="42" y="332" class="mono">_set_intercept(...)</text>
    <foreignObject x="42" y="244.5" width="266" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="\bar{\mathbf x}"></span> және <span data-tex="\bar y"></span> орташаларын алу</span></div></foreignObject>
    <foreignObject x="42" y="332.5" width="266" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="b = \bar y - \bar{\mathbf x}\cdot\mathbf w"></span></span></div></foreignObject>
    <line x1="270" y1="96" x2="270" y2="128" class="edge" marker-end="url(#ss-arw)"/>
  </g>
  <g data-key="f-low" data-only="1">
    <rect x="30" y="384" width="290" height="56" rx="8" class="by"/>
    <text x="42" y="406" class="mono">scipy.linalg.lstsq</text>
    <text x="42" y="426" class="cap">ең кіші квадраттар</text>
    <rect x="30" y="474" width="290" height="56" rx="8" class="bm"/>
    <text x="42" y="496" class="mono">LAPACK · gelsd</text>
    <text x="42" y="516" class="cap">SciPy wheel-інен</text>
    <line x1="175" y1="360" x2="175" y2="380" class="edge" marker-end="url(#ss-arw)"/>
    <line x1="175" y1="440" x2="175" y2="470" class="edge" marker-end="url(#ss-arw)"/>
  </g>
  <g data-key="p-sk" data-only="1">
    <rect x="335" y="132" width="290" height="228" rx="8" class="by"/>
    <text x="347" y="156" class="ttl">LinearModel._decision_function</text>
    <text x="347" y="174" class="file">sklearn/linear_model/_base.py</text>
    <text x="347" y="204" class="mono">check_is_fitted(self)</text>
    <text x="347" y="222" class="cap">_-пен біткен атрибут бар ма</text>
    <text x="347" y="250" class="mono">validate_data(self, X,</text>
    <text x="347" y="268" class="mono">              reset=False)</text>
    <text x="347" y="286" class="cap">белгі саны fit-тегідей</text>
    <text x="347" y="322" class="mono">return X @ coef_ + self.intercept_</text>
    <line x1="480" y1="96" x2="480" y2="128" class="edge" marker-end="url(#ss-arw)"/>
  </g>
  <g data-key="p-low" data-only="1">
    <rect x="335" y="384" width="290" height="56" rx="8" class="by"/>
    <text x="347" y="406" class="mono">ndarray.__matmul__ → np.matmul</text>
    <text x="347" y="426" class="cap">4-бөлім</text>
    <rect x="335" y="474" width="290" height="56" rx="8" class="bm"/>
    <text x="347" y="496" class="mono">NumPy C-циклі не BLAS</text>
    <text x="347" y="516" class="cap">float64 → dgemm/dgemv</text>
    <line x1="480" y1="360" x2="480" y2="380" class="edge" marker-end="url(#ss-arw)"/>
    <line x1="480" y1="440" x2="480" y2="470" class="edge" marker-end="url(#ss-arw)"/>
  </g>
  <g data-key="b-sk" data-only="1">
    <rect x="640" y="132" width="290" height="228" rx="8" class="by"/>
    <text x="652" y="156" class="ttl">ортақ аналық кластар</text>
    <text x="652" y="174" class="file">sklearn/base.py</text>
    <text x="652" y="204" class="mono">BaseEstimator.get_params</text>
    <text x="652" y="222" class="cap">inspect.signature(__init__)</text>
    <text x="652" y="258" class="mono">RegressorMixin.score</text>
    <text x="652" y="276" class="mono">y_pred = self.predict(X)</text>
    <text x="652" y="294" class="mono">r2_score(y, y_pred)</text>
    <line x1="785" y1="96" x2="785" y2="128" class="edge" marker-end="url(#ss-arw)"/>
    <line x1="640" y1="276" x2="629" y2="276" class="edge" marker-end="url(#ss-arw)"/>
    <text x="652" y="316" class="cap">score сол модельдің</text>
    <text x="652" y="334" class="cap">predict-ін шақырады, сол жақта</text>
  </g>
  <text x="30" y="566" class="legend">көк: сіздің код · сары: кітапхана коды · үзік сызық: компиляцияланған код</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="u" data-focus="u">
      <div class="step-kicker">1-қадам · шақырулар</div>
      <h4>Бір объектінің үш шақыруы</h4>
      <p>Жоғарыда мен жазатын код: <code>fit</code>, <code>predict</code> және <code>score</code>. Әр нүкте 4-бөлімдегідей объект класы мен оның аналық кластарынан әдіс іздеуді бастайды. Енді әр шақыру қайда апаратынын қараймыз.</p>
    </div>
    <div class="step-panel" data-on="u f-sk" data-focus="f-sk">
      <div class="step-kicker">2-қадам · sklearn ішіндегі fit</div>
      <h4>fit: тексеру, центрлеу, шешу</h4>
      <p><code>validate_data</code> функциясы <code>X</code>-тің екі өлшемді екенін, <code>X</code> пен <code>y</code> жолдарының саны тең екенін тексеріп, <code>n_features_in_</code> мәнін сақтайды. Содан кейін әр бағаннан орташа мән алынады: <span class="math-inline" data-tex="\bar{\mathbf x} = [1.5,\ 1]"></span>, <span class="math-inline" data-tex="\bar y = 4.45"></span>. Центрленген деректерден <code>lstsq</code> <code>[2, 1]</code> салмақтарын табады, ал ығысу бөлек есептеледі: <span class="math-inline" data-tex="b = \bar y - \bar{\mathbf x}\cdot\mathbf w = 4.45 - (1.5\cdot 2 + 1\cdot 1) = 0.45"></span>.</p>
    </div>
    <div class="step-panel" data-on="u f-sk f-low" data-focus="f-low">
      <div class="step-kicker">3-қадам · fit төменірек</div>
      <h4>Жүйені бөтен кітапхана шешеді: SciPy</h4>
      <p>sklearn-нің өзі жүйені шешпейді: <code>linalg.lstsq</code> SciPy функциясы, оны pip тәуелділік ретінде орнатқан. SciPy, өз кезегінде, LAPACK-тағы <code>gelsd</code> процедурасын шақырады; LAPACK 3-бөлімдегі BLAS-қа туыс, компиляцияланған сызықтық алгебра кітапханасы. Жауап дәл, бір шақыруда, градиенттік түсудің 500 қадамынсыз шығады.</p>
    </div>
    <div class="step-panel" data-on="u f-sk f-low p-sk" data-focus="p-sk">
      <div class="step-kicker">4-қадам · sklearn ішіндегі predict</div>
      <h4>predict: екі тексеру және бір жол</h4>
      <p><code>fit</code> әлі шақырылмаса, <code>check_is_fitted</code> функциясы <code>NotFittedError</code> шығарады. <code>validate_data(..., reset=False)</code> белгілер санын сақталған <code>n_features_in_</code>-мен салыстырады: үш бағанды <code>X</code> берсеңіз, түсінікті <code>ValueError</code> шығады. Болжамның өзін бір жол, <code>X @ coef_ + self.intercept_</code>, есептейді.</p>
    </div>
    <div class="step-panel" data-on="u f-sk f-low p-sk p-low" data-focus="p-low">
      <div class="step-kicker">5-қадам · predict төменірек</div>
      <h4>@ операторы NumPy-ға апарады</h4>
      <p>Әрі қарайғы жол 4-бөлімнен таныс: <code>@</code> операторы <code>ndarray.__matmul__</code>-ды шақырады, ол <code>np.matmul</code> ufunc-ын шақырады, ал ол <code>float64</code> массивтері үшін жұмысты BLAS-қа береді. Қабаттар қабаттаса береді: sklearn NumPy-ды шақырады, NumPy BLAS-ты шақырады.</p>
    </div>
    <div class="step-panel" data-on="u f-sk f-low p-sk p-low b-sk" data-focus="b-sk">
      <div class="step-kicker">6-қадам · аналық кластар</div>
      <h4>Ортақ әдістер base.py ішінде жатыр</h4>
      <p><code>get_params</code> пен <code>score</code> барлық модель үшін <code>sklearn/base.py</code> ішінде бір рет жазылған. <code>score</code> өзі ештеңені оқытпайды: ол <code>self.predict(X)</code>-ті (сол жақта тұрғанын) шақырып, жауаптарды <code>r2_score</code> арқылы салыстырады. Сондықтан <code>score</code> әдісі <code>RegressorMixin</code>-ді мұраға алып, өз <code>predict</code> әдісін жазған кез келген класта жұмыс істейді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> sklearn моделінің объектісінде конструктордан келген баптаулар мен <code>fit</code> ішінде үйренілген, соңында <code>_</code> бар атрибуттар жатыр, ал әдістері аналық кластар тізбегінен жиналған. <code>predict</code> ішінде сол <code>X @ coef_ + intercept_</code> тұр, ал <code>fit</code> шешуді SciPy мен LAPACK-қа береді.
</div>

<hr>

<h2 id="part-7">7-бөлім. Кітапхана және фреймворк: кім кімді шақырады</h2>

<p>
  Бір модельдің үш іске асырылуын жол-жолымен салыстырайық: әрқайсысында сіз нені жазасыз, ал кітапхана не істейді.
</p>

<div class="stage" id="stageLevels" tabindex="0">
  <div class="stage-figure">
<svg id="lv" viewBox="0 0 960 600" role="img" aria-label="Кесте: сызықтық регрессиямен жұмыстың қай кезеңдерін өзіңіз жазасыз, қайсысын кітапхана алады, таза Python, NumPy және scikit-learn-де">
  <style>
    #lv { font-family: Helvetica, Arial, sans-serif; }
    #lv .cb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #lv .cg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #lv .ttl { font-size: 17px; fill: #111111; font-weight: 700; }
    #lv .rlbl { font-size: 14px; fill: #111111; font-weight: 700; }
    #lv .code { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #111111; }
    #lv .cap { font-size: 12.5px; fill: #5E5850; }
    #lv .iocr { fill: none; stroke: #73B222; stroke-width: 3; stroke-dasharray: 7 4; }
    #lv .ioct { font-size: 13px; fill: #5a8c1c; font-weight: 700; }
    #lv .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="hdr">
    <text x="322" y="80" class="ttl" text-anchor="middle">таза Python</text>
    <text x="572" y="80" class="ttl" text-anchor="middle">NumPy</text>
    <text x="822" y="80" class="ttl" text-anchor="middle">scikit-learn</text>
    <text x="24" y="136" class="rlbl">көбейту</text>
    <text x="24" y="206" class="rlbl">болжам</text>
    <text x="24" y="276" class="rlbl">қате</text>
    <text x="24" y="346" class="rlbl">оқыту</text>
    <text x="24" y="416" class="rlbl">параметрлер</text>
    <text x="24" y="486" class="rlbl">тексеру</text>
  </g>
  <g data-key="cpy">
    <rect x="205" y="100" width="235" height="60" rx="8" class="cb"/>
    <text x="322" y="126" class="code" text-anchor="middle">for i, j, k: s += …</text>
    <text x="322" y="147" class="cap" text-anchor="middle">сіз, 1-бөлім</text>
    <rect x="205" y="170" width="235" height="60" rx="8" class="cb"/>
    <text x="322" y="196" class="code" text-anchor="middle">объектілер бойынша цикл</text>
    <text x="322" y="217" class="cap" text-anchor="middle">сіз</text>
    <rect x="205" y="240" width="235" height="60" rx="8" class="cb"/>
    <text x="322" y="266" class="code" text-anchor="middle">sum((yh - y)**2) / n</text>
    <text x="322" y="287" class="cap" text-anchor="middle">сіз</text>
    <rect x="205" y="310" width="235" height="60" rx="8" class="cb"/>
    <text x="322" y="336" class="code" text-anchor="middle">циклдегі туындылар</text>
    <text x="322" y="357" class="cap" text-anchor="middle">сіз</text>
    <rect x="205" y="380" width="235" height="60" rx="8" class="cb"/>
    <text x="322" y="406" class="code" text-anchor="middle">w, b айнымалылары</text>
    <text x="322" y="427" class="cap" text-anchor="middle">сіз</text>
    <rect x="205" y="450" width="235" height="60" rx="8" class="cb"/>
    <text x="322" y="476" class="code" text-anchor="middle">бөліктер бойынша цикл</text>
    <text x="322" y="497" class="cap" text-anchor="middle">сіз</text>
  </g>
  <g data-key="np1">
    <rect x="455" y="100" width="235" height="60" rx="8" class="cg"/>
    <text x="572" y="126" class="code" text-anchor="middle">X @ w</text>
    <text x="572" y="147" class="cap" text-anchor="middle">кітапхана: C және BLAS</text>
  </g>
  <g data-key="cnp">
    <rect x="455" y="170" width="235" height="60" rx="8" class="cb"/>
    <text x="572" y="196" class="code" text-anchor="middle">predict(X, w, b)</text>
    <text x="572" y="217" class="cap" text-anchor="middle">сіз</text>
    <rect x="455" y="240" width="235" height="60" rx="8" class="cb"/>
    <text x="572" y="266" class="code" text-anchor="middle">mse(y_hat, y)</text>
    <text x="572" y="287" class="cap" text-anchor="middle">сіз</text>
    <rect x="455" y="310" width="235" height="60" rx="8" class="cb"/>
    <text x="572" y="336" class="code" text-anchor="middle">dw = 2/n*(X.T @ err)</text>
    <text x="572" y="357" class="cap" text-anchor="middle">әр формуланы сіз жазасыз</text>
    <rect x="455" y="380" width="235" height="60" rx="8" class="cb"/>
    <text x="572" y="406" class="code" text-anchor="middle">w, b = train(X, y)</text>
    <text x="572" y="427" class="cap" text-anchor="middle">сіз сақтап, сіз бересіз</text>
    <rect x="455" y="450" width="235" height="60" rx="8" class="cb"/>
    <text x="572" y="476" class="code" text-anchor="middle">бөліктер бойынша цикл</text>
    <text x="572" y="497" class="cap" text-anchor="middle">сіз</text>
  </g>
  <g data-key="s14">
    <rect x="705" y="100" width="235" height="60" rx="8" class="cg"/>
    <text x="822" y="126" class="code" text-anchor="middle">X @ coef_</text>
    <text x="822" y="147" class="cap" text-anchor="middle">predict ішінде</text>
    <rect x="705" y="170" width="235" height="60" rx="8" class="cg"/>
    <text x="822" y="196" class="code" text-anchor="middle">model.predict(X)</text>
    <text x="822" y="217" class="cap" text-anchor="middle">объект әдісі</text>
    <rect x="705" y="240" width="235" height="60" rx="8" class="cg"/>
    <text x="822" y="266" class="code" text-anchor="middle">model.score(X, y)</text>
    <text x="822" y="287" class="cap" text-anchor="middle">RegressorMixin әдісі</text>
    <rect x="705" y="310" width="235" height="60" rx="8" class="cg"/>
    <text x="822" y="336" class="code" text-anchor="middle">model.fit(X, y)</text>
    <text x="822" y="357" class="cap" text-anchor="middle">lstsq дәл шешімі</text>
  </g>
  <g data-key="s5">
    <rect x="705" y="380" width="235" height="60" rx="8" class="cg"/>
    <text x="822" y="406" class="code" text-anchor="middle">coef_, intercept_</text>
    <text x="822" y="427" class="cap" text-anchor="middle">объект өзі сақтайды</text>
  </g>
  <g data-key="s6">
    <rect x="705" y="450" width="235" height="60" rx="8" class="cg"/>
    <text x="822" y="476" class="code" text-anchor="middle">cross_val_score(model, X, y)</text>
    <text x="822" y="497" class="cap" text-anchor="middle">fit пен predict шақырады</text>
  </g>
  <g data-key="ioc" data-only="1">
    <rect x="700" y="445" width="245" height="70" rx="10" class="iocr"/>
    <text x="205" y="545" class="ioct">cross_val_score моделіңіздің fit пен predict әдістерін өзі шақырады: мұнда sklearn фреймворк ретінде істейді</text>
  </g>
  <text x="24" y="588" class="legend">көк: бұл кодты сіз жазасыз · жасыл: мұны кітапхана істейді · жолдар: 5 және 6-бөлімдердегі кезеңдер</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="hdr" data-focus="hdr">
      <div class="step-kicker">1-қадам · қойылым</div>
      <h4>Бір модель, алты кезең, үш іске асыру</h4>
      <p>Жолдарда 5 және 6-бөлімдердегі сызықтық регрессиямен жұмыс кезеңдері, бағандарда құралдардың үш деңгейі тұр. Әр ұяшыққа бір сұрақ қоямыз: бұл кодты кім жазады, сіз бе, әлде кітапхана ма?</p>
    </div>
    <div class="step-panel" data-on="hdr cpy" data-focus="cpy">
      <div class="step-kicker">2-қадам · таза Python</div>
      <h4>Кітапханасыз бәрі көк</h4>
      <p>Көбейту 1-бөлімдегі үш циклді алады, болжам мен қате объектілер бойынша циклдермен есептеледі, градиентке тағы циклдер керек, ал деректердің әр бөлігінде тексеруді де қолмен жазуға тура келеді. Жұмыс істейді, бірақ әр жолына өзіңіз жауаптысыз.</p>
    </div>
    <div class="step-panel" data-on="hdr cpy np1 cnp" data-focus="np1 cnp">
      <div class="step-kicker">3-қадам · NumPy</div>
      <h4>NumPy тек есептеулерді алады</h4>
      <p>Бір ұяшық жасыл болды: <code>@</code> және массивтерге қолданылатын басқа амалдар. Болжам, қате, градиент, <code>w</code> мен <code>b</code>-ны сақтау сіздің кодыңыз болып қалады, тек қысқарақ жазылған. NumPy классикалық кітапханаға жатады: керек кезде оны сіз шақырасыз.</p>
    </div>
    <div class="step-panel" data-on="hdr cpy np1 cnp s14" data-focus="s14">
      <div class="step-kicker">4-қадам · scikit-learn</div>
      <h4>Модель мен оқыту дайын әдістер түрінде берілген</h4>
      <p>sklearn-де болжам, қате және оқыту формулалары жазылып қойған: <code>predict</code>, <code>score</code>, <code>fit</code>. Градиентті жазбайсыз, қадамды таңдамайсыз: <code>fit</code> есепті <code>lstsq</code> арқылы дәл шешеді. Ішіндегі көбейтуді NumPy-дың сол <code>@</code> операторы орындайды.</p>
    </div>
    <div class="step-panel" data-on="hdr cpy np1 cnp s14 s5" data-focus="s5">
      <div class="step-kicker">5-қадам · объект</div>
      <h4>Параметрлерді объект сақтайды</h4>
      <p>NumPy нұсқасында <code>w</code> мен <code>b</code> екі айнымалыда жатыр, оларды жоғалтпай, <code>predict</code>-ке беру керек. sklearn-де олар <code>predict</code> шақырылатын объектінің өзіндегі <code>coef_</code> және <code>intercept_</code> атрибуттарына жазылған.</p>
    </div>
    <div class="step-panel" data-on="hdr cpy np1 cnp s14 s5 s6" data-focus="s6">
      <div class="step-kicker">6-қадам · тексеру</div>
      <h4>Деректер бөліктерінде бір функциямен тексеру</h4>
      <p>Модельді әділ бағалау үшін оны деректердің бір бөлігінде оқытып, екінші бөлігінде тексереді, осылай бірнеше рет қайталайды. <code>cross_val_score(model, X, y, cv=5)</code> мұны өзі істейді: деректерді бөледі, модельдің көшірмелерін оқытады және <code>score</code> бағаларын жинайды.</p>
    </div>
    <div class="step-panel" data-on="hdr cpy np1 cnp s14 s5 s6 ioc" data-focus="s6 ioc">
      <div class="step-kicker">7-қадам · кім кімді шақырады</div>
      <h4>Мұнда басқару ауысады</h4>
      <p>Жоғарыдағы барлық ұяшықта сіз кітапхананы шақырасыз. Соңғысында керісінше: сіз модельді бересіз, ал оның <code>fit</code> пен <code>predict</code> әдістерін қашан шақыруды <code>cross_val_score</code> өзі шешеді. Осы әдістері бар кез келген объект жарайды, соның ішінде өзіңіз жазғаны да.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Енді пакеттің көлеміне немесе өзін қалай атайтынына тәуелді емес анықтама беруге болады. <strong>Кітапхананы сіз шақырасыз</strong>: әрекеттердің ретін сіздің кодыңыз басқарады, ал кітапхана жеке тапсырмаларды орындайды: көбейт, сұрыпта, файлды оқы. <strong>Фреймворк сізді шақырады</strong>: әрекеттердің ретін ол белгілейді, ал сіз өзіңізге қалдырылған орындарды толтырасыз. Мұндай құрылым <em>басқару инверсиясы</em> деп аталады.
</p>

<p>
  sklearn-де екі рөл де бір мысалда көрінеді. <code>model.fit(X, y)</code> деп жазып жүргенде, sklearn кітапхана ретінде жұмыс істейді. Ал <code>cross_val_score</code>, <code>GridSearchCV</code> және <code>Pipeline</code> модельді қабылдап, оның <code>fit</code> пен <code>predict</code> әдістерін қашан шақыруды өздері шешеді. Оларға осы әдістері бар кез келген объект жарайды, соның ішінде 5-бөлімдегі градиенттік түсуім де, егер оны класқа орасақ:
</p>

<pre><code>from sklearn.base import BaseEstimator, RegressorMixin
from sklearn.model_selection import cross_val_score

class GDRegressor(RegressorMixin, BaseEstimator):
    def __init__(self, lr=0.1, steps=500):
        self.lr = lr                    # тек баптауларды сақтаймын
        self.steps = steps

    def fit(self, X, y):
        print("fit:", len(X), "объект")
        self.coef_, self.intercept_ = train(X, y, self.lr, self.steps)   # 5-бөлімдегі функция
        return self

    def predict(self, X):
        return X @ self.coef_ + self.intercept_

model = GDRegressor().fit(X, y)          # fit: 4 объект
print(model.coef_.round(4))              # [2. 1.]
print(model.get_params())                # {'lr': 0.1, 'steps': 500}
print(round(model.score(X, y), 4))       # 0.995

scores = cross_val_score(GDRegressor(), X, y, cv=2)
# fit: 2 объект
# fit: 2 объект</code></pre>

<p>
  Мен тек <code>__init__</code>, <code>fit</code> және <code>predict</code> әдістерін жаздым. <code>get_params</code> <code>BaseEstimator</code>-дан, <code>score</code> <code>RegressorMixin</code>-нен келді және ол менің <code>predict</code> әдісім арқылы жұмыс істейді. «fit: 2 объект» жолы екі рет шықты, бірақ <code>fit</code>-ті олай өзім шақырған жоқпын: <code>cross_val_score</code> төрт объектіні екі бөлікке бөлді (<code>cv=2</code>), әрқайсысына модельдің жаңа көшірмесін жасап, оны бір бөлікте оқытып, екіншісінде бағалады. Көшірмені ол <code>get_params</code> бойынша жинайды, сондықтан <code>__init__</code> аргументтерді тек сол аттармен сақтауы керек: конструктордағы кез келген басқа логика көшірмеге түспейді.
</p>

<div class="callout-yellow">
  <strong>Менің класым LinearRegression-нан несімен нашар:</strong> менің <code>predict</code> әдісім <code>check_is_fitted</code>-ті шақырмайды, сондықтан <code>fit</code>-ке дейін ол түсінікті <code>NotFittedError</code> емес, <code>AttributeError: 'GDRegressor' object has no attribute 'coef_'</code> қатесімен құлайды. sklearn-нің дайын модельдері мұндай тексеруді әр әдіске қосады.
</div>

<p>
  Терең оқытуда да солай бөлінеді. PyTorch-та модель <code>nn.Module</code>-дің <code>forward</code> әдісі бар туынды класымен сипатталады, бірақ ол <code>model(x)</code> деп шақырылады: фреймворк кодындағы <code>nn.Module.__call__</code> әдісі қызметтік жұмысты орындап, сіздің <code>forward</code> әдісіңізді өзі шақырады. PyTorch Lightning қондырмасы оқыту циклін де өзіне алады: сіз бір қадамға арналған <code>training_step</code> жазасыз, ал оны қашан шақыруды <code>trainer.fit</code> шешеді. Мұндай желі іштей қалай үйренетіні <a href="article.html?slug=mlp-full-cycle">«Нөлден толық байланысқан нейрондық желі»</a> және <a href="article.html?slug=how-network-learns">«Нейрондық желі қалай үйренеді»</a> мақалаларында талданған.
</p>

<table class="shape-table">
  <tr><th></th><th>Кітапхана</th><th>Фреймворк</th></tr>
  <tr><td>Ретін кім басқарады</td><td>сіздің код</td><td>фреймворк</td></tr>
  <tr><td>Онымен қалай жұмыс істейсіз</td><td>функциялар мен әдістерді шақырасыз</td><td>кластарды мұраға аласыз, әдістерді қайта анықтайсыз, өз объектілеріңізді бересіз</td></tr>
  <tr><td>Нені бересіз</td><td>жеке есептеулерді</td><td>жұмыстың тұтас сценарийін</td></tr>
  <tr><td>Мақаладағы мысалдар</td><td><code>numpy</code>, <code>model.fit(X, y)</code></td><td><code>cross_val_score</code>, <code>GridSearchCV</code>, <code>Pipeline</code>; PyTorch-та <code>nn.Module.__call__</code> және Lightning-тің <code>Trainer</code> класы</td></tr>
  <tr><td>ML-ден тыс</td><td><code>requests</code>, <code>json</code></td><td>Django, FastAPI: сіз өңдеуіш жазасыз, оны қашан шақыруды сервер өзі шешеді</td></tr>
</table>

<div class="callout-blue">
  <strong>Шекара айқын емес:</strong> scikit-learn әдетте кітапхана деп аталады, бірақ <code>cross_val_score</code> мен <code>Pipeline</code> кішкентай фреймворк сияқты құрылған; PyTorch фреймворк деп аталады, бірақ оның жартысы NumPy орнына қолдануға болатын тензорлар кітапханасы ретінде жұмыс істейді. Атауы туралы дауласқанша, жоғарыдағы көріністің сұрағын қойған пайдалырақ: бұл құрал бағдарламамның қай бөлігін өзіне алады және онда әрі қарай нені шақыруды кім шешеді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> әр келесі құрал сізді кодтың бір бөлігінен босатады: NumPy көбейту циклдерін алады, sklearn объектісі оқытуды, параметрлерді сақтауды және бағалауды алады, ал <code>cross_val_score</code> шақырулар ретін де алады: әрі қарай моделіңіздің <code>fit</code> пен <code>predict</code> әдістерін ол өзі шақырады.
</div>

<hr>

<h2 id="part-8">8-бөлім. Жатқа қалпына келтіре алу керек</h2>

<ol class="end-list">
  <li><strong>Матрицаларды көбейтуді үш цикл есептейді.</strong> <code>C[i][j]</code> мәні <code>i</code>-жол мен <code>j</code>-бағанның скаляр көбейтіндісіне тең; пішіндері <span class="math-inline" data-tex="(n\times m)\cdot(m\times p) \to n\times p"></span>.</li>
  <li><strong>Модуль бір файл, кітапхана бөтен пакет.</strong> Интерпретатор үшін <code>mylinalg</code> мен <code>numpy</code> бірдей құрылған.</li>
  <li><strong>import = табу, орындау, байланыстыру.</strong> Іздеу <code>sys.path</code> бойынша жүреді, бірінші сәйкестік жеңеді, нәтиже <code>sys.modules</code> ішінде кэштеледі.</li>
  <li><strong>pip install = wheel файлын жүктеп, ашу.</strong> Wheel дегеніміз PyPI-дегі, сіздің Python нұсқаңыз бен ОЖ-ге жиналған zip; мазмұны белсенді ортаның <code>site-packages</code> папкасына түседі.</li>
  <li><strong><code>__file__</code> «бұл қайдан келді» деген сұраққа жауап береді.</strong> Бірдеңе оғаш жұмыс істесе, алдымен дұрыс көшірме импортталғанын тексеріңіз; файлдарыңызды кітапхана атымен атамаңыз.</li>
  <li><strong>Кітапхананың ішінде үстінде Python, астында машиналық код.</strong> <code>.pyd</code>/<code>.so</code> ішінде компиляцияланған C/C++ жатыр, ал NumPy-дың астында BLAS та бар.</li>
  <li><strong>Атрибут жақшасыз, әдіс жақшамен.</strong> <code>A.sum(axis=0)</code> дегеніміз <code>np.ndarray.sum(A, axis=0)</code>, ал <code>A @ B</code> дегеніміз <code>A.__matmul__(B)</code>.</li>
  <li><strong>Бөтен код ашық және сырттан кеңейтіледі.</strong> <code>ndarray</code> артында C-құрылым, <code>@</code> артында келісімшарты бар <code>np.matmul</code> ufunc-ы тұр; оған аргументтермен, туынды класпен немесе <code>__array_ufunc__</code> арқылы араласады, ал қайта жинау соңғы амал болып қалады.</li>
  <li><strong>Оқыту: болжам, қате, градиент, қадам, қайталау.</strong> Сызықтық регрессияда бұл <code>X @ w + b</code>, <code>y_hat - y</code>, <code>2 / n * (X.T @ err)</code> және <code>w -= lr * dw</code>; NumPy-да әр жолды өзіңіз жазасыз, sklearn-де мұның бәрін <code>model.fit(X, y)</code> істейді.</li>
  <li><strong>sklearn моделі: үш бөліктен тұратын объект.</strong> <code>__init__</code>-тен келген баптаулар (<code>fit_intercept</code>), <code>fit</code> ішінде үйренілген, соңында <code>_</code> бар атрибуттар (<code>coef_</code>, <code>intercept_</code>) және бір бөлігі мұраға алынған әдістер: <code>score</code> <code>RegressorMixin</code>-нен, <code>get_params</code> <code>BaseEstimator</code>-дан.</li>
  <li><strong>Кітапхананы сіз шақырасыз, фреймворк сізді шақырады.</strong> Фреймворктің белгісі: <code>fit</code> немесе <code>forward</code> әдісін сіз жазасыз, ал оларды <code>cross_val_score</code> немесе <code>Trainer</code> шақырады.</li>
</ol>

<p>
  Ең төменде әрқашан бірінші бөлімдегі бір-біріне салынған сол үш цикл қалады. Әр келесі деңгей бағдарламаның бұрын қолмен жазылатын тағы бір бөлігін өзіне алады: NumPy циклдердің өзін, sklearn объектісі оқытуды, параметрлерді сақтауды және бағалауды, <code>cross_val_score</code> шақырулар ретін алады. Берген нәрсеңізді енді жазбайсыз, бірақ бұл әрекеттердің ретін де кітапхана коды белгілейді.
</p>

<p class="tiny">
  Мақаладағы барлық сан Python скриптімен есептелген: циклдермен және <code>@</code> арқылы көбейту бірдей <code>[[2, 3], [8, 0]]</code> береді; NumPy-дағы 500 қадамдық градиенттік түсу мен scikit-learn 1.9.1-дегі <code>LinearRegression</code> бірдей <code>w = [2, 1]</code>, <code>b = 0.45</code> береді (төрт таңбаға дейін), <code>score</code> 0.995-ке тең. <code>C:\Users\work\…</code> түріндегі жолдар, пакет нұсқалары мен хеші бар файл аттары сізде сәл өзгеше болады. NumPy бастапқы кодына сілтемелер <code>v2.5.3</code> тегіне, scikit-learn бастапқы кодына сілтемелер <code>1.9.1</code> тегіне апарады; <code>out=</code>, туынды класс және <code>__array_ufunc__</code> жұмысы NumPy 2.5.3-те тексерілген.
</p>
