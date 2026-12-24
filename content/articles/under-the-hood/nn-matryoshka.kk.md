<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
</style>

<p class="lead">
  Толық байланысқан желі бір ғана амалды, «жолды матрицаға көбейтуді», қайталайды: ол өзінің ішіне желіде қанша қабат болса, сонша рет салынған. Тура өту қабаттарды бірінің ішіне бірін салады, кері өту оларды сыртынан ішіне қарай ашады.
</p>

<p>
  Желі нені алады және нені қайтаруы керек деген сұрақтан бастаймын; нейрондар кейінірек пайда болады. Әзірге желінің іші бос: алдымен кіріс пен шығыстың пішінін келісіп алу керек, содан кейін ғана оларды байланыстыратын нәрсені құрастырамыз.
</p>

<div class="semantic-key" aria-label="Мақаладағы түс белгілері">
  <span><i style="background:#3576C0"></i>деректер мен құрылым</span> <span><i style="background:#C29E08"></i>амал мен параметр</span> <span><i style="background:#73B222"></i>нәтиже</span> <span><i style="background:#C30B0A"></i>қате мен градиент</span> <span><i style="background:#E8590C"></i>1-қабат</span> <span><i style="background:#7C3AED"></i>2-қабат</span> <span><i style="background:#0D9488"></i>3-қабат</span> <span><i style="background:#DB2777"></i>4-қабат (шығыс)</span>
</div>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, сызбаның тек жарық бөлігіне қараңыз. Объектілердің орны қадамнан қадамға өзгермейді. Пернетақтадағы көрсеткілер көрініс фокуста тұрғанда жұмыс істейді.
</div>

<h2 id="part-1">1-бөлім. Желіге не кіреді және одан не шығады</h2>

<p>
  Есеп мынадай: пәтердің сипаттамасы бойынша оның қай баға класына жататынын анықтау керек: қымбат, орташа немесе арзан. Сипаттама кестенің бір жолымен беріледі, әр бағанда бір <strong>белгі</strong> (feature) тұр: ауданы, бөлме саны, қабаты және тағы басқа. Кестеде қанша баған бар екені алдын ала маңызды емес: олардың санын <span class="math-inline" data-tex="m"></span> әрпімен белгілеймін. Кластар да қанша болса да бола алады, олардың санын <span class="math-inline" data-tex="K"></span> деп белгілеймін.
</p>

<p>
  Желі пәтерлер туралы ештеңе білмейді. Ол тек сандарды көреді, сондықтан объект ұзындығы <span class="math-inline" data-tex="m"></span> болатын <strong>вектор-жолға</strong>, ал жауап ұзындығы <span class="math-inline" data-tex="K"></span> болатын жолға айналады. Желінің бүкіл жұмысы бір жазбаға сыяды:
</p>

<div class="math-display" data-tex="f:\ \mathbb{R}^{1\times m} \;\longrightarrow\; \mathbb{R}^{1\times K}"></div>

<div class="callout-blue">
  <strong>Неге баған емес, жол:</strong> кестеде объектілер жол болып жатады. Кейін кіріске бірден бірнеше пәтер келгенде, жолдар бірінің астына бірі тізіледі, формулаларды қайта жазудың қажеті болмайды.
</div>

<p>Пәтердің кіріске, ал кластың шығысқа қалай айналатынын қадамдап қарайық.</p>

<div class="stage" id="stageObj" tabindex="0">
  <div class="stage-figure">
<svg id="ob" viewBox="0 0 960 560" role="img" aria-label="Пәтер m белгіден тұратын кіріске, баға класы K нейроннан тұратын шығысқа айналады, олардың арасында әзірге бос желі тұр">
  <style>
    #ob { font-family: Helvetica, Arial, sans-serif; }
    #ob .bx   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ob .by   { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; stroke-dasharray: 6 5; }
    #ob .bg   { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ob .bn   { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.2; }
    #ob .card { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.6; }
    #ob .sep  { stroke: #E0DDD3; stroke-width: 1; }
    #ob .lbl  { font-size: 17px; fill: #111111; }
    #ob .row  { font-size: 15px; fill: #111111; }
    #ob .val  { font-size: 15px; fill: #3576C0; font-weight: 700; }
    #ob .cap  { font-size: 14px; fill: #5E5850; }
    #ob .hdr  { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ob .dots { font-size: 22px; fill: #5E5850; }
    #ob .q    { font-size: 44px; fill: #C29E08; font-weight: 700; }
    #ob .one  { font-size: 17px; fill: #5A8C1C; font-weight: 700; }
    #ob .edgeB{ stroke: #3576C0; stroke-width: 1.5; fill: none; }
    #ob .edgeY{ stroke: #C29E08; stroke-width: 1.5; fill: none; }
    #ob .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ob-arwB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="ob-arwY" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
  </defs>
  <!-- Шаг 1: объект — квартира -->
  <g data-key="flat">
    <text x="130" y="60" class="hdr" text-anchor="middle">ОБЪЕКТ</text>
    <rect x="30" y="80" width="200" height="300" rx="10" class="card"/>
    <text x="46" y="116" class="row">ауданы, м²</text>
    <text x="214" y="116" class="val" text-anchor="end">54</text>
    <line x1="42" y1="145" x2="218" y2="145" class="sep"/>
    <text x="46" y="186" class="row">бөлме</text>
    <text x="214" y="186" class="val" text-anchor="end">2</text>
    <line x1="42" y1="215" x2="218" y2="215" class="sep"/>
    <text x="46" y="256" class="row">қабат</text>
    <text x="214" y="256" class="val" text-anchor="end">7</text>
    <line x1="42" y1="280" x2="218" y2="280" class="sep"/>
  </g>
  <!-- Шаг 2: первые три признака — входные нейроны -->
  <g data-key="feat3">
    <text x="330" y="60" class="hdr" text-anchor="middle">КІРІС</text>
    <line x1="232" y1="110" x2="304" y2="110" class="edgeB" marker-end="url(#ob-arwB)"/>
    <line x1="232" y1="180" x2="304" y2="180" class="edgeB" marker-end="url(#ob-arwB)"/>
    <line x1="232" y1="250" x2="304" y2="250" class="edgeB" marker-end="url(#ob-arwB)"/>
    <circle cx="330" cy="110" r="22" class="bx"/>
    <foreignObject x="300" y="91.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject>
    <circle cx="330" cy="180" r="22" class="bx"/>
    <foreignObject x="300" y="161.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject>
    <circle cx="330" cy="250" r="22" class="bx"/>
    <foreignObject x="300" y="231.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject>
  </g>
  <!-- Шаг 3: признаков может быть сколько угодно, до m -->
  <g data-key="featm">
    <text x="130" y="306" class="dots" text-anchor="middle">⋮</text>
    <line x1="42" y1="325" x2="218" y2="325" class="sep"/>
    <foreignObject x="46" y="334.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span><span data-tex="m"></span>-белгі</span></div></foreignObject>
    <text x="214" y="356" class="val" text-anchor="end">…</text>
    <text x="330" y="306" class="dots" text-anchor="middle">⋮</text>
    <line x1="232" y1="350" x2="304" y2="350" class="edgeB" marker-end="url(#ob-arwB)"/>
    <circle cx="330" cy="350" r="22" class="bx"/>
    <foreignObject x="300" y="331.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{m}"></div></foreignObject>
    <foreignObject x="256.5" y="384.5" width="147" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="m"></span> белгі</span></div></foreignObject>
  </g>
  <!-- Шаг 4: вектор-строка x -->
  <g data-key="xvec">
    <foreignObject x="-11" y="421.9" width="73" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:17px;color:#111111;font-weight:400" data-tex="x ="></div></foreignObject>
    <rect x="70"  y="420" width="56" height="40" class="bx"/>
    <rect x="126" y="420" width="56" height="40" class="bx"/>
    <rect x="182" y="420" width="56" height="40" class="bx"/>
    <rect x="238" y="420" width="56" height="40" class="bx"/>
    <rect x="294" y="420" width="56" height="40" class="bx"/>
    <foreignObject x="68" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject>
    <foreignObject x="124" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject>
    <foreignObject x="180" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject>
    <text x="266" y="446" class="lbl" text-anchor="middle">…</text>
    <foreignObject x="292" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{m}"></div></foreignObject>
    <foreignObject x="132.5" y="468.6" width="155" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700"><span>пішіні <span data-tex="1 \times m"></span></span></div></foreignObject>
  </g>
  <!-- Шаг 5: выход — K нейронов, по одному на класс -->
  <g data-key="outs">
    <text x="680" y="60" class="hdr" text-anchor="middle">ШЫҒЫС</text>
    <circle cx="680" cy="110" r="22" class="bg"/>
    <foreignObject x="650" y="91.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject>
    <text x="712" y="115" class="cap">high</text>
    <circle cx="680" cy="180" r="22" class="bg"/>
    <foreignObject x="650" y="161.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject>
    <text x="712" y="185" class="cap">medium</text>
    <circle cx="680" cy="250" r="22" class="bg"/>
    <foreignObject x="650" y="231.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject>
    <text x="712" y="255" class="cap">low</text>
    <text x="680" y="306" class="dots" text-anchor="middle">⋮</text>
    <circle cx="680" cy="350" r="22" class="bg"/>
    <foreignObject x="650" y="331.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{K}"></div></foreignObject>
    <foreignObject x="712" y="335.5" width="107" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="K"></span>-класс</span></div></foreignObject>
    <foreignObject x="616.5" y="384.5" width="127" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="K"></span> класс</span></div></foreignObject>
    <foreignObject x="621" y="421.9" width="73" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:17px;color:#111111;font-weight:400" data-tex="y ="></div></foreignObject>
    <rect x="702" y="420" width="44" height="40" class="bg"/>
    <rect x="746" y="420" width="44" height="40" class="bg"/>
    <rect x="790" y="420" width="44" height="40" class="bg"/>
    <rect x="834" y="420" width="44" height="40" class="bg"/>
    <rect x="878" y="420" width="44" height="40" class="bg"/>
    <foreignObject x="694" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject>
    <foreignObject x="738" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject>
    <foreignObject x="782" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject>
    <text x="856" y="446" class="lbl" text-anchor="middle">…</text>
    <foreignObject x="870" y="421.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y_{K}"></div></foreignObject>
    <foreignObject x="734.5" y="468.6" width="155" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5A8C1C;font-weight:700"><span>пішіні <span data-tex="1 \times K"></span></span></div></foreignObject>
  </g>
  <!-- Шаг 6: правильный ответ one-hot -->
  <g data-key="target">
    <foreignObject x="826.5" y="40.5" width="107" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400;letter-spacing:.04em"><span>ЖАУАП <span data-tex="t"></span></span></div></foreignObject>
    <rect x="862" y="93"  width="36" height="34" rx="4" class="bn"/>
    <text x="880" y="116" class="lbl" text-anchor="middle">0</text>
    <rect x="862" y="163" width="36" height="34" rx="4" class="bg"/>
    <text x="880" y="186" class="one" text-anchor="middle">1</text>
    <rect x="862" y="233" width="36" height="34" rx="4" class="bn"/>
    <text x="880" y="256" class="lbl" text-anchor="middle">0</text>
    <text x="880" y="306" class="dots" text-anchor="middle">⋮</text>
    <rect x="862" y="333" width="36" height="34" rx="4" class="bn"/>
    <text x="880" y="356" class="lbl" text-anchor="middle">0</text>
    <text x="880" y="404" class="cap" text-anchor="middle">medium</text>
  </g>
  <!-- Шаг 7: сеть — пока пустая коробка -->
  <g data-key="net">
    <foreignObject x="472" y="40.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400;letter-spacing:.04em"><span>ЖЕЛІ <span data-tex="f"></span></span></div></foreignObject>
    <line x1="354" y1="110" x2="436" y2="110" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="354" y1="180" x2="436" y2="180" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="354" y1="250" x2="436" y2="250" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="354" y1="350" x2="436" y2="350" class="edgeY" marker-end="url(#ob-arwY)"/>
    <rect x="440" y="80" width="160" height="300" rx="12" class="by"/>
    <text x="520" y="232" class="q" text-anchor="middle">?</text>
    <text x="520" y="268" class="cap" text-anchor="middle">құрамыз</text>
    <text x="520" y="288" class="cap" text-anchor="middle">қабат-қабатымен</text>
    <line x1="602" y1="110" x2="654" y2="110" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="602" y1="180" x2="654" y2="180" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="602" y1="250" x2="654" y2="250" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="602" y1="350" x2="654" y2="350" class="edgeY" marker-end="url(#ob-arwY)"/>
    <line x1="360" y1="440" x2="650" y2="440" class="edgeY" marker-end="url(#ob-arwY)"/>
    <foreignObject x="481.5" y="406.6" width="47" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="f"></div></foreignObject>
    <foreignObject x="411.5" y="444.5" width="187" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="1\times m \;\to\; 1\times K"></div></foreignObject>
  </g>
  <text x="30" y="545" class="legend">көк: кіріс · сары: желі (амал) · жасыл: шығыс пен дұрыс жауап · сандар көрнекілік үшін алынған</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="flat" data-focus="flat">
      <div class="step-kicker">1-қадам · объект</div>
      <h4>Пәтер кестенің бір жолына жазылған</h4>
      <p>
        Желі үшін пәтер сандардан тұрады: ауданы 54 м², 2 бөлме, 7-қабат. Әр сан кестенің жеке бағанында тұр, яғни ол бір белгі.
      </p>
    </div>
    <div class="step-panel" data-on="flat feat3" data-focus="feat3">
      <div class="step-kicker">2-қадам · белгі → нейрон</div>
      <h4>Әр белгінің өз кіріс нейроны бар</h4>
      <p>
        Кіріс қабаты ештеңе есептемейді, тек белгілердің мәндерін ұстап тұрады. Аудан <span class="math-inline" data-tex="x_{1}"></span>-ге, бөлме саны <span class="math-inline" data-tex="x_{2}"></span>-ге, қабат <span class="math-inline" data-tex="x_{3}"></span>-ке түседі. Бір белгіге бір дөңгелек.
      </p>
    </div>
    <div class="step-panel" data-on="flat feat3 featm" data-focus="featm">
      <div class="step-kicker">3-қадам · белгілер саны кез келген</div>
      <h4>Белгілер үшеу емес, <span class="math-inline" data-tex="m"></span></h4>
      <p>
        Үш баған мысал үшін алынды. Метроға дейінгі қашықтықты, салынған жылын, тұрақ бар-жоғын қоссақ, кіріс нейрондары көбейеді, ал сызба өзгермейді. Сондықтан бұдан әрі белгілердің жалпы санын <span class="math-inline" data-tex="m"></span> әрпімен жазамын, ал соңғы кірісті <span class="math-inline" data-tex="x_{m}"></span> деп белгілеймін.
      </p>
    </div>
    <div class="step-panel" data-on="flat feat3 featm xvec" data-focus="xvec">
      <div class="step-kicker">4-қадам · деректер</div>
      <h4>Кіріс: ұзындығы <span class="math-inline" data-tex="m"></span> болатын вектор-жол</h4>
      <p>
        Нейрондарды баған етіп салу ыңғайлы, ал есептеуге жол ыңғайлырақ: объект кестеде де дәл солай жатады. Оның пішіні <span class="math-inline" data-tex="1 \times m"></span>.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Жалпы түрде</span>
            <div class="math-display worked-math" data-tex="x = [\,x_1,\ x_2,\ x_3,\ \dots,\ x_m\,] \in \mathbb{R}^{1\times m}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Біздің пәтер үшін</span>
            <div class="math-display worked-math" data-tex="x = [\,54,\ 2,\ 7,\ \dots\,]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> санның мағынасын оның жолдағы орны береді. Желі 54 саны аудан екенін тек аудан әрқашан бірінші тұратындықтан біледі.</p>
      </div>
    </div>
    <div class="step-panel" data-on="flat feat3 featm xvec outs" data-focus="outs">
      <div class="step-kicker">5-қадам · шығыс</div>
      <h4>Шығыста әр класқа бір нейрон</h4>
      <p>
        Мысалда үш класс бар: high, medium, low. Олардың саны да кез келген бола алады, оны <span class="math-inline" data-tex="K"></span> деп белгілеймін. Шығыс пішіні <span class="math-inline" data-tex="1 \times K"></span> болатын <span class="math-inline" data-tex="y"></span> жолымен жазылады: әр сан желінің өз класына қаншалықты «дауыс беретінін» көрсетеді.
      </p>
      <div class="math-display" data-tex="y = [\,y_1,\ y_2,\ \dots,\ y_K\,] \in \mathbb{R}^{1\times K}"></div>
    </div>
    <div class="step-panel" data-on="flat feat3 featm xvec outs target" data-focus="target">
      <div class="step-kicker">6-қадам · дұрыс жауап</div>
      <h4>Жауапты сол пішінде жазамыз: one-hot</h4>
      <p>
        Біздің пәтер medium класына жатады. Жауапты желінің шығысымен салыстыру үшін оны ұзындығы сондай <span class="math-inline" data-tex="K"></span> болатын жолмен жазамын: дұрыс кластың орнында бір, қалғандарында нөл тұрады.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Класс</span>
            <div class="math-display worked-math" data-tex="\text{medium} = \text{2-класс}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>One-hot</span>
            <div class="math-display worked-math" data-tex="t = [\,0,\ 1,\ 0,\ \dots,\ 0\,]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="t"></span> мен <span class="math-inline" data-tex="y"></span> пішіндері бірдей, <span class="math-inline" data-tex="1 \times K"></span>, сондықтан оларды элемент бойынша салыстыруға болады. Жақсы желі екінші саны қалғандарынан айқын үлкен <span class="math-inline" data-tex="y"></span> береді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="flat feat3 featm xvec outs target net" data-focus="net">
      <div class="step-kicker">7-қадам · амал</div>
      <h4>Желі <span class="math-inline" data-tex="1 \times m"></span> пішінін <span class="math-inline" data-tex="1 \times K"></span> пішініне айналдыратын функция ретінде</h4>
      <p>
        Кіріс пен шығыстың арасында әзірге бос қорап тұр. Ол туралы бір ғана нәрсе белгілі: ұзындығы <span class="math-inline" data-tex="m"></span> болатын жолды алып, ұзындығы <span class="math-inline" data-tex="K"></span> болатын жолды қайтарады. Бұдан әрі қорапты қабаттармен толтырамын: әр жаңа қабат матрёшкадағы қуыршақ сияқты алдыңғысын сыртынан қаптайды.
      </p>
      <div class="math-display" data-tex="y = f(x),\qquad f:\ \mathbb{R}^{1\times m} \to \mathbb{R}^{1\times K}"></div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> желі пәтерді <span class="math-inline" data-tex="m"></span> саннан тұратын жол ретінде көреді және <span class="math-inline" data-tex="K"></span> саннан тұратын жол қайтаруы керек. Әрі қарай бірін екіншісіне айналдыратын функцияны құрастырамыз.
</div>

<hr>

<h2 id="part-2">2-бөлім. Бір қабат бір матрицамен жазылады</h2>

<p>
  Матрёшканың бірінші қуыршағы: <span class="math-inline" data-tex="H_{1}"></span> нейроннан тұратын <strong>жасырын қабат</strong>. Кірістер саны <span class="math-inline" data-tex="m"></span> деректерге байланысты, ал <span class="math-inline" data-tex="H_{1}"></span> мәнін өзім таңдаймын: бұл қабаттың ені, архитектураның баптауы. Қабат <strong>толық байланысқан</strong>: әр кіріс әр нейронмен қосылған және әр байланыстың өз салмағы бар.
</p>

<p>
  Сонда салмақ қанша болады және оларды қалай сақтау керек? Байланыс саны <span class="math-inline" data-tex="m \cdot H_1"></span>, оларды жолы кіріске, бағаны нейронға сәйкес келетін кестеге жинаған ең ыңғайлы. Бұл кесте <strong>салмақ матрицасы</strong> <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span> деп аталады, пішіні <span class="math-inline" data-tex="m \times H_{1}"></span>. Сонда бүкіл қабат бір көбейтумен есептеледі:
</p>

<div class="math-display" data-tex="\mathbf h^{(1)} = x\,\textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1},\qquad [1\times m]\cdot[m\times H_1] = [1\times H_1]"></div>

<div class="callout-blue">
  <strong>Индекстер туралы:</strong> <span class="math-inline" data-tex="w^{(1)}_{ij}"></span> жазбасында жоғарғы индекс қабаттың нөмірін білдіреді, төменгілері «қайдан → қайда» деп оқылады: <span class="math-inline" data-tex="x_{i}"></span> кірісінен <span class="math-inline" data-tex="h_{j}"></span> нейронына. Сондықтан <span class="math-inline" data-tex="i"></span> дегеніміз <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span> жолының нөмірі, ал <span class="math-inline" data-tex="j"></span> бағанының нөмірі.
</div>

<p>Сызбадағы байланыстардың матрица ұяшықтарына қалай айналатынын қадамдап қарайық.</p>

<div class="stage" id="stageLayer" tabindex="0">
  <div class="stage-figure">
<svg id="ly" viewBox="0 0 960 600" role="img" aria-label="Толық байланысқан қабат: m кіріс, H1 нейрон және өлшемі m-ге H1 болатын W1 салмақ матрицасы">
  <style>
    #ly { font-family: Helvetica, Arial, sans-serif; }
    #ly .bx   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ly .bg   { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ly .by   { fill: #FFF0E3; stroke: #E8590C; stroke-width: 1.6; }
    #ly .cell { fill: #FFFFFF; stroke: #D8D2C4; stroke-width: 1; }
    #ly .hlc  { fill: #FFD8B5; stroke: #E8590C; stroke-width: 2; }
    #ly .hlr  { fill: none; stroke: #E8590C; stroke-width: 3; }
    #ly .w    { font-size: 14px; fill: #5E5850; }
    #ly .cap  { font-size: 14px; fill: #5E5850; }
    #ly .capY { font-size: 14px; fill: #C2410C; font-weight: 700; }
    #ly .dots { font-size: 22px; fill: #5E5850; }
    #ly .op   { font-size: 24px; fill: #5E5850; }
    #ly .eg   { stroke: #B9B2A4; stroke-width: 1; fill: none; }
    #ly .ey   { stroke: #E8590C; stroke-width: 2.2; fill: none; }
    #ly .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ly-arwY" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#E8590C"/>
    </marker>
  </defs>
  <g data-key="inp">
    <foreignObject x="51.5" y="30.5" width="117" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400;letter-spacing:.04em"><span>КІРІС · <span data-tex="m"></span></span></div></foreignObject>
    <circle cx="110" cy="110" r="22" class="bx"/>
    <foreignObject x="80" y="91.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject>
    <circle cx="110" cy="180" r="22" class="bx"/>
    <foreignObject x="80" y="161.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject>
    <circle cx="110" cy="250" r="22" class="bx"/>
    <foreignObject x="80" y="231.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject>
    <circle cx="110" cy="350" r="22" class="bx"/>
    <foreignObject x="80" y="331.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_{m}"></div></foreignObject>
    <text x="110" y="306" class="dots" text-anchor="middle">⋮</text>
  </g>
  <g data-key="hid">
    <foreignObject x="281" y="30.5" width="238" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400;letter-spacing:.04em"><span>1-ҚАБАТ · <span data-tex="H_1"></span> нейрон</span></div></foreignObject>
    <circle cx="400" cy="90" r="22" class="bg"/>
    <foreignObject x="370" y="71.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject>
    <circle cx="400" cy="150" r="22" class="bg"/>
    <foreignObject x="370" y="131.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject>
    <circle cx="400" cy="210" r="22" class="bg"/>
    <foreignObject x="370" y="191.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject>
    <circle cx="400" cy="270" r="22" class="bg"/>
    <foreignObject x="370" y="251.9" width="60" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject>
    <circle cx="400" cy="360" r="22" class="bg"/>
    <foreignObject x="363.5" y="341.9" width="73" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="h_{H_{1}}"></div></foreignObject>
    <text x="400" y="322" class="dots" text-anchor="middle">⋮</text>
    <foreignObject x="301.5" y="390.5" width="197" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="H_1"></span> еркін таңдалады</span></div></foreignObject>
  </g>
  <g data-key="edges">
    <line x1="131.9" y1="108.5" x2="375.1" y2="91.7" class="eg"/>
    <line x1="131.8" y1="113.0" x2="375.2" y2="146.6" class="eg"/>
    <line x1="130.8" y1="117.2" x2="376.4" y2="201.9" class="eg"/>
    <line x1="129.3" y1="120.6" x2="378.1" y2="257.9" class="eg"/>
    <line x1="126.7" y1="124.4" x2="381.1" y2="343.7" class="eg"/>
    <line x1="131.0" y1="173.5" x2="376.1" y2="97.4" class="eg"/>
    <line x1="131.9" y1="177.7" x2="375.1" y2="152.6" class="eg"/>
    <line x1="131.9" y1="182.3" x2="375.1" y2="207.4" class="eg"/>
    <line x1="131.0" y1="186.5" x2="376.1" y2="262.6" class="eg"/>
    <line x1="128.7" y1="191.6" x2="378.8" y2="346.8" class="eg"/>
    <line x1="129.3" y1="239.4" x2="378.1" y2="102.1" class="eg"/>
    <line x1="130.8" y1="242.8" x2="376.4" y2="158.1" class="eg"/>
    <line x1="131.8" y1="247.0" x2="375.2" y2="213.4" class="eg"/>
    <line x1="131.9" y1="251.5" x2="375.1" y2="268.3" class="eg"/>
    <line x1="130.6" y1="257.8" x2="376.6" y2="351.1" class="eg"/>
    <line x1="126.4" y1="335.3" x2="381.4" y2="106.7" class="eg"/>
    <line x1="128.1" y1="337.5" x2="379.4" y2="164.2" class="eg"/>
    <line x1="129.8" y1="340.4" x2="377.5" y2="220.9" class="eg"/>
    <line x1="131.2" y1="344.1" x2="375.9" y2="276.6" class="eg"/>
    <line x1="132.0" y1="350.8" x2="375.0" y2="359.1" class="eg"/>
    <foreignObject x="171.5" y="390.5" width="167" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="m \cdot H_1"></span> байланыс</span></div></foreignObject>
  </g>
  <g data-key="one" data-only="1">
    <line x1="131.8" y1="113.0" x2="375.2" y2="146.6" class="ey" marker-end="url(#ly-arwY)"/>
    <rect x="226" y="104" width="62" height="22" rx="4" fill="#FFFFFF"/>
    <foreignObject x="206.5" y="99.6" width="101" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#C2410C;font-weight:700" data-tex="w^{(1)}_{12}"></div></foreignObject>
  </g>
  <g data-key="row" data-only="1">
    <line x1="131.9" y1="108.5" x2="375.1" y2="91.7" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="131.8" y1="113.0" x2="375.2" y2="146.6" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="130.8" y1="117.2" x2="376.4" y2="201.9" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="129.3" y1="120.6" x2="378.1" y2="257.9" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="126.7" y1="124.4" x2="381.1" y2="343.7" class="ey" marker-end="url(#ly-arwY)"/>
  </g>
  <g data-key="col" data-only="1">
    <line x1="131.8" y1="113.0" x2="375.2" y2="146.6" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="131.9" y1="177.7" x2="375.1" y2="152.6" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="130.8" y1="242.8" x2="376.4" y2="158.1" class="ey" marker-end="url(#ly-arwY)"/>
    <line x1="128.1" y1="337.5" x2="379.4" y2="164.2" class="ey" marker-end="url(#ly-arwY)"/>
  </g>
  <g data-key="grid">
    <foreignObject x="630.5" y="61.2" width="255" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#C2410C;font-weight:700"><span><span data-tex="\textcolor{#C2410C}{W_1}"></span>: <span data-tex="m \times H_1"></span> матрицасы</span></div></foreignObject>
    <foreignObject x="590" y="100.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{1}"></div></foreignObject>
    <foreignObject x="646" y="100.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{2}"></div></foreignObject>
    <foreignObject x="702" y="100.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{3}"></div></foreignObject>
    <foreignObject x="758" y="100.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{4}"></div></foreignObject>
    <text x="842" y="120" class="cap" text-anchor="middle">…</text>
    <foreignObject x="865" y="100.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{H_{1}}"></div></foreignObject>
    <foreignObject x="544" y="135.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="x_{1}"></div></foreignObject>
    <rect x="590" y="130" width="56" height="40" class="cell"/>
    <foreignObject x="585" y="135.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{11}"></div></foreignObject>
    <rect x="646" y="130" width="56" height="40" class="cell"/>
    <foreignObject x="641" y="135.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{12}"></div></foreignObject>
    <rect x="702" y="130" width="56" height="40" class="cell"/>
    <foreignObject x="697" y="135.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{13}"></div></foreignObject>
    <rect x="758" y="130" width="56" height="40" class="cell"/>
    <foreignObject x="753" y="135.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{14}"></div></foreignObject>
    <rect x="814" y="130" width="56" height="40" class="cell"/>
    <text x="842" y="155" class="w" text-anchor="middle">…</text>
    <rect x="870" y="130" width="56" height="40" class="cell"/>
    <foreignObject x="855" y="135.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{1,H_{1}}"></div></foreignObject>
    <foreignObject x="544" y="175.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="x_{2}"></div></foreignObject>
    <rect x="590" y="170" width="56" height="40" class="cell"/>
    <foreignObject x="585" y="175.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{21}"></div></foreignObject>
    <rect x="646" y="170" width="56" height="40" class="cell"/>
    <foreignObject x="641" y="175.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{22}"></div></foreignObject>
    <rect x="702" y="170" width="56" height="40" class="cell"/>
    <foreignObject x="697" y="175.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{23}"></div></foreignObject>
    <rect x="758" y="170" width="56" height="40" class="cell"/>
    <foreignObject x="753" y="175.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{24}"></div></foreignObject>
    <rect x="814" y="170" width="56" height="40" class="cell"/>
    <text x="842" y="195" class="w" text-anchor="middle">…</text>
    <rect x="870" y="170" width="56" height="40" class="cell"/>
    <foreignObject x="855" y="175.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{2,H_{1}}"></div></foreignObject>
    <foreignObject x="544" y="215.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="x_{3}"></div></foreignObject>
    <rect x="590" y="210" width="56" height="40" class="cell"/>
    <foreignObject x="585" y="215.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{31}"></div></foreignObject>
    <rect x="646" y="210" width="56" height="40" class="cell"/>
    <foreignObject x="641" y="215.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{32}"></div></foreignObject>
    <rect x="702" y="210" width="56" height="40" class="cell"/>
    <foreignObject x="697" y="215.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{33}"></div></foreignObject>
    <rect x="758" y="210" width="56" height="40" class="cell"/>
    <foreignObject x="753" y="215.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{34}"></div></foreignObject>
    <rect x="814" y="210" width="56" height="40" class="cell"/>
    <text x="842" y="235" class="w" text-anchor="middle">…</text>
    <rect x="870" y="210" width="56" height="40" class="cell"/>
    <foreignObject x="855" y="215.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{3,H_{1}}"></div></foreignObject>
    <text x="572" y="276" class="cap" text-anchor="middle">⋮</text>
    <rect x="590" y="250" width="56" height="40" class="cell"/>
    <text x="618" y="275" class="w" text-anchor="middle">⋮</text>
    <rect x="646" y="250" width="56" height="40" class="cell"/>
    <text x="674" y="275" class="w" text-anchor="middle">⋮</text>
    <rect x="702" y="250" width="56" height="40" class="cell"/>
    <text x="730" y="275" class="w" text-anchor="middle">⋮</text>
    <rect x="758" y="250" width="56" height="40" class="cell"/>
    <text x="786" y="275" class="w" text-anchor="middle">⋮</text>
    <rect x="814" y="250" width="56" height="40" class="cell"/>
    <text x="842" y="275" class="w" text-anchor="middle">⋱</text>
    <rect x="870" y="250" width="56" height="40" class="cell"/>
    <text x="898" y="275" class="w" text-anchor="middle">⋮</text>
    <foreignObject x="544" y="295.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="x_{m}"></div></foreignObject>
    <rect x="590" y="290" width="56" height="40" class="cell"/>
    <foreignObject x="585" y="295.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{m1}"></div></foreignObject>
    <rect x="646" y="290" width="56" height="40" class="cell"/>
    <foreignObject x="641" y="295.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{m2}"></div></foreignObject>
    <rect x="702" y="290" width="56" height="40" class="cell"/>
    <foreignObject x="697" y="295.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{m3}"></div></foreignObject>
    <rect x="758" y="290" width="56" height="40" class="cell"/>
    <foreignObject x="753" y="295.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{m4}"></div></foreignObject>
    <rect x="814" y="290" width="56" height="40" class="cell"/>
    <text x="842" y="315" class="w" text-anchor="middle">…</text>
    <rect x="870" y="290" width="56" height="40" class="cell"/>
    <foreignObject x="855" y="295.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="w_{m,H_{1}}"></div></foreignObject>
  </g>
  <g data-key="cell" data-only="1">
    <rect x="646" y="130" width="56" height="40" class="hlc"/>
    <foreignObject x="641" y="135.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="w_{12}"></div></foreignObject>
    <text x="758" y="366" class="capY" text-anchor="middle">бір байланыс = бір ұяшық</text>
  </g>
  <g data-key="rowhl" data-only="1">
    <rect x="590" y="130" width="336" height="40" class="hlr"/>
    <foreignObject x="573.5" y="346.5" width="369" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700"><span><span data-tex="i"></span>-жол: <span data-tex="x_i"></span>-ден шығатынның бәрі</span></div></foreignObject>
  </g>
  <g data-key="colhl" data-only="1">
    <rect x="646" y="130" width="56" height="200" class="hlr"/>
    <foreignObject x="578.5" y="346.5" width="359" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700"><span><span data-tex="j"></span>-баған: <span data-tex="h_j"></span>-ге кіретіннің бәрі</span></div></foreignObject>
  </g>
  <g data-key="dot" data-only="1">
    <foreignObject x="40" y="440" width="880" height="56">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-lg svg-math-center" data-tex="h_2 = x_1 w_{12} + x_2 w_{22} + \dots + x_m w_{m2} = \sum_{i=1}^{m} x_i\, w_{i2}"></div>
    </foreignObject>
  </g>
  <g data-key="mat" data-only="1">
    <rect x="60" y="473" width="90" height="24" class="bx"/>
    <foreignObject x="62" y="495.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="1 \times  m"></div></foreignObject>
    <text x="170" y="493" class="op" text-anchor="middle">·</text>
    <rect x="190" y="440" width="150" height="90" class="by"/>
    <foreignObject x="217" y="470.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="m \times  H_{1}"></div></foreignObject>
    <text x="555" y="493" class="op" text-anchor="middle">=</text>
    <rect x="580" y="473" width="150" height="24" class="bg"/>
    <foreignObject x="607" y="495.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="1 \times  H_{1}"></div></foreignObject>
  </g>
  <g data-key="fmat" data-only="1">
    <foreignObject x="750" y="466" width="200" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="\mathbf h^{(1)} = x\,\textcolor{#C2410C}{W_1}"></div>
    </foreignObject>
  </g>
  <g data-key="bias" data-only="1">
    <text x="360" y="493" class="op" text-anchor="middle">+</text>
    <rect x="380" y="473" width="150" height="24" class="by"/>
    <foreignObject x="407" y="495.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="1 \times  H_{1}"></div></foreignObject>
    <foreignObject x="750" y="466" width="200" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="\mathbf h^{(1)} = x\,\textcolor{#C2410C}{W_1} + \textcolor{#C2410C}{b_1}"></div>
    </foreignObject>
    <foreignObject x="428" y="56.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="+b"></div></foreignObject>
    <foreignObject x="428" y="116.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="+b"></div></foreignObject>
    <foreignObject x="428" y="176.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="+b"></div></foreignObject>
    <foreignObject x="428" y="236.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="+b"></div></foreignObject>
    <foreignObject x="428" y="326.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="+b"></div></foreignObject>
  </g>
  <text x="30" y="585" class="legend">көк: кіріс · қызғылт сары: 1-қабаттың салмақтары мен ығысуы · жасыл: қабат шығысы</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="inp hid edges" data-focus="edges">
      <div class="step-kicker">1-қадам · құрылым</div>
      <h4>Әр кіріс әр нейронмен байланысқан</h4>
      <p>
        Сол жақта <span class="math-inline" data-tex="m"></span> кіріс, оң жақта бірінші жасырын қабаттың <span class="math-inline" data-tex="H_{1}"></span> нейроны тұр. Байланыс саны <span class="math-inline" data-tex="m \cdot H_1"></span>, әр жұпқа біреуден. <span class="math-inline" data-tex="m"></span> санын деректер береді, ал <span class="math-inline" data-tex="H_{1}"></span> мәнін мен таңдаймын: қабат кірістен кең де, тар да бола алады.
      </p>
    </div>
    <div class="step-panel" data-on="inp hid edges one grid cell" data-focus="one cell">
      <div class="step-kicker">2-қадам · параметр</div>
      <h4>Бір байланыс, бір салмақ, бір ұяшық</h4>
      <p>
        <span class="math-inline" data-tex="x_{1}"></span>-ден <span class="math-inline" data-tex="h_{2}"></span>-ге баратын байланыстың өз салмағы бар, <span class="math-inline" data-tex="w^{(1)}_{12}"></span>: 1-қабат, 1-кірістен 2-нейронға. Барлық салмақты кестеге жинаймыз: кірістің нөмірі жолдың нөмірі, ал нейронның нөмірі бағанның нөмірі болады. Бұл салмақ 1-жол мен 2-бағанға түседі.
      </p>
    </div>
    <div class="step-panel" data-on="inp hid edges row grid rowhl" data-focus="row rowhl">
      <div class="step-kicker">3-қадам · жол</div>
      <h4>Бір кірістен шығатынның бәрі <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span> матрицасының бір жолында</h4>
      <p>
        <span class="math-inline" data-tex="x_{1}"></span>-ден қабаттың барлық нейронына баратын салмақтарды алайық. Олардың саны <span class="math-inline" data-tex="H_{1}"></span>, бәрі матрицаның бірінші жолында жатыр. Бұл бір белгінің барлық нейронға бірден қосатын үлесі.
      </p>
    </div>
    <div class="step-panel" data-on="inp hid edges col grid colhl" data-focus="col colhl">
      <div class="step-kicker">4-қадам · баған</div>
      <h4>Бір нейронға кіретіннің бәрі <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span> матрицасының бір бағанында</h4>
      <p>
        Енді екінші жағынан қарайық: <span class="math-inline" data-tex="h_{2}"></span> нейронына қандай салмақтар келеді? Әр кірістен біреуден, барлығы <span class="math-inline" data-tex="m"></span>. Олар екінші бағанда жатыр. Нейронды есептеу үшін дәл осы баған керек.
      </p>
    </div>
    <div class="step-panel" data-on="inp hid edges col grid colhl dot" data-focus="dot">
      <div class="step-kicker">5-қадам · амал</div>
      <h4>Нейрон <span class="math-inline" data-tex="x"></span> мен өз бағанының скаляр көбейтіндісін есептейді</h4>
      <p>
        Нейрон әр кірісті өз байланысының салмағына көбейтіп, нәтижелерді қосады. Бұл <span class="math-inline" data-tex="x"></span> жолы мен <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span> бағанының скаляр көбейтіндісі.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · пәтердің үш белгісі</div>
        <div class="worked-trace">
          <div class="worked-trace-title">54 · 2 · 7 пәтері үшін екінші нейронды есептейміз</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">ауданы</div>
            <div class="math-display worked-trace-math" data-tex="54 \cdot (-0.01) = -0.54"></div>
            <div class="worked-trace-note">үлкен сан, кіші салмақ</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">бөлмелер</div>
            <div class="math-display worked-trace-math" data-tex="2 \cdot 0.30 = 0.60"></div>
            <div class="worked-trace-note">үлесі шамалас</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">қабат</div>
            <div class="math-display worked-trace-math" data-tex="7 \cdot 0.20 = 1.40"></div>
            <div class="worked-trace-note">ең үлкен үлес</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">қосынды</div>
            <div class="math-display worked-trace-math" data-tex="h_2 = -0.54 + 0.60 + 1.40 = 1.46"></div>
            <div class="worked-trace-note">нейронға бір сан</div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> белгінің үлесі оның мәніне де, салмағына да байланысты. 54-ке тең аудан 7-ге тең қабаттан бірнеше есе үлкен, бірақ салмағы −0.01 болғандықтан үлесі азырақ.</p>
      </div>
    </div>
    <div class="step-panel" data-on="inp hid edges grid mat fmat" data-focus="mat fmat">
      <div class="step-kicker">6-қадам · нәтиже</div>
      <h4>Барлық нейрон бірден: бір көбейту <span class="math-inline" data-tex="x \cdot \textcolor{#EA580C}{W_1}"></span></h4>
      <p>
        Әр нейрон <span class="math-inline" data-tex="x"></span> жолын өз бағанына көбейтеді. Мұны барлық <span class="math-inline" data-tex="H_{1}"></span> баған үшін бірден жасасақ, жолды матрицаға көбейту шығады. Ішкі өлшемдер сәйкес келеді (<span class="math-inline" data-tex="m"></span> және <span class="math-inline" data-tex="m"></span>), ал сыртта <span class="math-inline" data-tex="1 \times H_{1}"></span> жолы қалады, әр нейронға бір саннан.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · 3 белгі, 4 нейрон</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="[54,\ 2,\ 7]\begin{bmatrix}0.02 &amp; -0.01 &amp; 0.03 &amp; 0\\ 0.5 &amp; 0.3 &amp; -0.4 &amp; 0.1\\ -0.1 &amp; 0.2 &amp; 0.05 &amp; 0.3\end{bmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="x \textcolor{#EA580C}{W_1} = [1.38,\ 1.46,\ 1.17,\ 2.30]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> екінші сан 1.46 алдыңғы қадамдағы <span class="math-inline" data-tex="h_{2}"></span> мәнімен бірдей. Матрицалық көбейту сол төрт скаляр көбейтіндіні есептейді, тек бәрін бір амалмен.</p>
      </div>
    </div>
    <div class="step-panel" data-on="inp hid edges grid mat bias" data-focus="bias">
      <div class="step-kicker">7-қадам · параметр</div>
      <h4>Ығысу: әр нейронның өз түзетуі бар</h4>
      <p>
        Әр нейронға тағы бір сан, <span class="math-inline" data-tex="b"></span> ығысуы қосылады. Қабаттың барлық ығысуы пішіні сондай <span class="math-inline" data-tex="1 \times H_{1}"></span> болатын <span class="math-inline" data-tex="\textcolor{#EA580C}{b_1}"></span> жолына жиналады. Қабатта барлығы <span class="math-inline" data-tex="m \cdot H_1 + H_1"></span> параметр бар: <span class="math-inline" data-tex="m = 3"></span> және <span class="math-inline" data-tex="H_1 = 4"></span> болғанда бұл <span class="math-inline" data-tex="12 + 4 = 16"></span>.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · қабаттың ығысулары</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="[1.38,\ 1.46,\ 1.17,\ 2.30] + [0.1,\ -0.2,\ 0,\ -0.5]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(1)} = [1.48,\ 1.26,\ 1.17,\ 1.80]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> ығысу пәтерге тәуелді емес. Ол нейронның «санақ басын» жылжытады: кіріс нөл болса да, нейрон өзінің <span class="math-inline" data-tex="b"></span> мәнін береді.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қабат <span class="math-inline" data-tex="m \times H_{1}"></span> матрицасымен сақталады, жолдары кірістерге, бағандары нейрондарға сәйкес келеді. Бүкіл қабат <span class="math-inline" data-tex="x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1}"></span> деген бір формуламен есептеледі, ұзындығы <span class="math-inline" data-tex="m"></span> болатын жолдан ұзындығы <span class="math-inline" data-tex="H_{1}"></span> болатын жол шығады.
</div>

<hr>

<h2 id="part-3">3-бөлім. Қабат-қабатымен: матрёшканы құрастырамыз</h2>

<p>
  Бір қабат ұзындығы <span class="math-inline" data-tex="m"></span> болатын жолды ұзындығы <span class="math-inline" data-tex="H_{1}"></span> болатын жолға айналдырады. Бірақ <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> те <span class="math-inline" data-tex="x"></span> сияқты сандар жолы, сондықтан оны келесі қабаттың кірісіне беруге болады. Ол да соны істейді: өз матрицасы <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2}"></span>-ге көбейтіп, өз ығысуы <span class="math-inline" data-tex="\textcolor{#8B5CF6}{b_2}"></span>-ні қосады. Әр жаңа қабат өзіне дейін есептелгеннің бәрін <strong>қаптайды</strong>.
</p>

<div class="math-display" data-tex="y = \Big(\big((x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1})\, \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2}\big)\, \textcolor{#0D9488}{W_3} + \textcolor{#0D9488}{b_3}\Big)\, \textcolor{#DB2777}{W_4} + \textcolor{#DB2777}{b_4}"></div>

<p>
  Матрицалардың өлшемдері кез келген бола алмайды. <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2}"></span> жолдарының санын <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2}"></span> өзі емес, алдыңғы қабат анықтайды: кіріске қанша нейрон келсе, сонша жол болады. Ал баған саны жаңа қабаттағы нейрондар санына тең. Өлшемдер домино тастарындай түйіседі.
</p>

<div class="callout-blue">
  <strong>Неге жасырын қабат үшеу:</strong> бұл санның ерекшелігі жоқ. Жасырын қабаттар қанша болса да бола алады, заңдылықты көруге үшеуі жетеді, индекстер де әлі көп емес.
</div>

<p>Әр қабықшаның қалай қосылатынын қадамдап қарайық.</p>

<div class="stage" id="stageStack" tabindex="0">
  <div class="stage-figure">
<svg id="mt" viewBox="0 0 960 640" role="img" aria-label="Төрт қабатты желі матрёшка сияқты құрастырылады: салмақ матрицаларының өлшемдері домино сияқты түйіседі">
  <style>
    #mt { font-family: Helvetica, Arial, sans-serif; }
    #mt .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mt .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #mt .tb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.8; }
    #mt .tr { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 2; }
    #mt .div { stroke: #5E5850; stroke-width: 1; stroke-dasharray: 3 3; }
    #mt .dm { font-size: 18px; fill: #111111; font-weight: 700; }
    #mt .sec { font-size: 13px; fill: #5E5850; letter-spacing: .04em; }
    #mt .dots { font-size: 18px; fill: #5E5850; }
    #mt .inx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mt .ok { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #mt .okt { font-size: 14px; fill: #5A8C1C; font-weight: 700; }
    #mt .bad { stroke: #C30B0A; stroke-width: 2.4; }
    #mt .num { font-size: 14px; fill: #111111; font-weight: 700; }
    #mt .legend { font-size: 13px; fill: #5E5850; }
    #mt .l1  { fill: #FFF0E3; stroke: #E8590C; stroke-width: 1.8; }
    #mt .l1e { stroke: #E8590C; stroke-opacity: .5; stroke-width: 1; fill: none; }
    #mt .l1s { fill: none; stroke: #E8590C; stroke-width: 2.2; }
    #mt .l2  { fill: #F1EBFE; stroke: #7C3AED; stroke-width: 1.8; }
    #mt .l2e { stroke: #7C3AED; stroke-opacity: .5; stroke-width: 1; fill: none; }
    #mt .l2s { fill: none; stroke: #7C3AED; stroke-width: 2.2; }
    #mt .l3  { fill: #E0F7F4; stroke: #0D9488; stroke-width: 1.8; }
    #mt .l3e { stroke: #0D9488; stroke-opacity: .5; stroke-width: 1; fill: none; }
    #mt .l3s { fill: none; stroke: #0D9488; stroke-width: 2.2; }
    #mt .l4  { fill: #FDEBF4; stroke: #DB2777; stroke-width: 1.8; }
    #mt .l4e { stroke: #DB2777; stroke-opacity: .5; stroke-width: 1; fill: none; }
    #mt .l4s { fill: none; stroke: #DB2777; stroke-width: 2.2; }
  </style>
  <g data-key="inp">
    <foreignObject x="34.5" y="37.8" width="111" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400;letter-spacing:.04em"><span>КІРІС · <span data-tex="m"></span></span></div></foreignObject>
    <circle cx="90" cy="96" r="16" class="bx"/>
    <foreignObject x="61" y="79.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject>
    <circle cx="90" cy="140" r="16" class="bx"/>
    <foreignObject x="61" y="123.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject>
    <circle cx="90" cy="184" r="16" class="bx"/>
    <foreignObject x="61" y="167.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject>
    <circle cx="90" cy="242" r="16" class="bx"/>
    <foreignObject x="61" y="225.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_{m}"></div></foreignObject>
    <text x="90" y="222" class="dots" text-anchor="middle">⋮</text>
    <rect x="65" y="318" width="150" height="50" rx="8" class="tb"/>
    <line x1="140.0" y1="326" x2="140.0" y2="360" class="div"/>
    <text x="102.5" y="349" class="dm" text-anchor="middle">1</text>
    <foreignObject x="153" y="323.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="m"></div></foreignObject>
    <foreignObject x="116.5" y="368.6" width="47" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850;font-weight:400" data-tex="x"></div></foreignObject>
    <text x="30" y="300" class="sec">ӨЛШЕМДЕР ДОМИНОСЫ</text>
    <text x="30" y="456" class="sec">МАТРЁШКА</text>
    <rect x="291" y="502" width="50" height="36" rx="6" class="inx"/>
    <foreignObject x="292.5" y="504.6" width="47" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
  </g>
  <g data-key="L1">
    <foreignObject x="220.5" y="37.8" width="139" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#C2410C;font-weight:400;letter-spacing:.04em"><span>1-ҚАБАТ · <span data-tex="H_1"></span></span></div></foreignObject>
    <circle cx="290" cy="96" r="16" class="l1"/>
    <foreignObject x="261" y="79.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject>
    <circle cx="290" cy="140" r="16" class="l1"/>
    <foreignObject x="261" y="123.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject>
    <circle cx="290" cy="184" r="16" class="l1"/>
    <foreignObject x="261" y="167.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject>
    <circle cx="290" cy="242" r="16" class="l1"/>
    <foreignObject x="256" y="225.6" width="68" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{H_{1}}"></div></foreignObject>
    <text x="290" y="222" class="dots" text-anchor="middle">⋮</text>
    <line x1="106.0" y1="96.0" x2="274.0" y2="96.0" class="l1e"/>
    <line x1="105.6" y1="99.4" x2="274.4" y2="136.6" class="l1e"/>
    <line x1="104.6" y1="102.4" x2="275.4" y2="177.6" class="l1e"/>
    <line x1="102.9" y1="105.4" x2="277.1" y2="232.6" class="l1e"/>
    <line x1="105.6" y1="136.6" x2="274.4" y2="99.4" class="l1e"/>
    <line x1="106.0" y1="140.0" x2="274.0" y2="140.0" class="l1e"/>
    <line x1="105.6" y1="143.4" x2="274.4" y2="180.6" class="l1e"/>
    <line x1="104.3" y1="147.3" x2="275.7" y2="234.7" class="l1e"/>
    <line x1="104.6" y1="177.6" x2="275.4" y2="102.4" class="l1e"/>
    <line x1="105.6" y1="180.6" x2="274.4" y2="143.4" class="l1e"/>
    <line x1="106.0" y1="184.0" x2="274.0" y2="184.0" class="l1e"/>
    <line x1="105.4" y1="188.5" x2="274.6" y2="237.5" class="l1e"/>
    <line x1="102.9" y1="232.6" x2="277.1" y2="105.4" class="l1e"/>
    <line x1="104.3" y1="234.7" x2="275.7" y2="147.3" class="l1e"/>
    <line x1="105.4" y1="237.5" x2="274.6" y2="188.5" class="l1e"/>
    <line x1="106.0" y1="242.0" x2="274.0" y2="242.0" class="l1e"/>
    <foreignObject x="160.5" y="61.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#C2410C;font-weight:700" data-tex="\textcolor{#C2410C}{W_1}"></div></foreignObject>
    <rect x="235" y="318" width="150" height="50" rx="8" class="l1"/>
    <line x1="310.0" y1="326" x2="310.0" y2="360" class="div"/>
    <foreignObject x="248" y="323.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="m"></div></foreignObject>
    <foreignObject x="316.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="H_{1}"></div></foreignObject>
    <foreignObject x="281" y="368.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#C2410C;font-weight:400" data-tex="\textcolor{#C2410C}{W_1}"></div></foreignObject>
    <rect x="277" y="494" width="174" height="52" rx="10" class="l1s"/>
    <foreignObject x="351" y="504.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C2410C;font-weight:700" data-tex="\cdot\, \textcolor{#C2410C}{W_1} + \textcolor{#C2410C}{b_1}"></div></foreignObject>
  </g>
  <g data-key="L2">
    <foreignObject x="420.5" y="37.8" width="139" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#6D28D9;font-weight:400;letter-spacing:.04em"><span>2-ҚАБАТ · <span data-tex="H_2"></span></span></div></foreignObject>
    <circle cx="490" cy="96" r="16" class="l2"/>
    <foreignObject x="461" y="79.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject>
    <circle cx="490" cy="140" r="16" class="l2"/>
    <foreignObject x="461" y="123.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject>
    <circle cx="490" cy="184" r="16" class="l2"/>
    <foreignObject x="461" y="167.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject>
    <circle cx="490" cy="242" r="16" class="l2"/>
    <foreignObject x="456" y="225.6" width="68" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{H_{2}}"></div></foreignObject>
    <text x="490" y="222" class="dots" text-anchor="middle">⋮</text>
    <line x1="306.0" y1="96.0" x2="474.0" y2="96.0" class="l2e"/>
    <line x1="305.6" y1="99.4" x2="474.4" y2="136.6" class="l2e"/>
    <line x1="304.6" y1="102.4" x2="475.4" y2="177.6" class="l2e"/>
    <line x1="302.9" y1="105.4" x2="477.1" y2="232.6" class="l2e"/>
    <line x1="305.6" y1="136.6" x2="474.4" y2="99.4" class="l2e"/>
    <line x1="306.0" y1="140.0" x2="474.0" y2="140.0" class="l2e"/>
    <line x1="305.6" y1="143.4" x2="474.4" y2="180.6" class="l2e"/>
    <line x1="304.3" y1="147.3" x2="475.7" y2="234.7" class="l2e"/>
    <line x1="304.6" y1="177.6" x2="475.4" y2="102.4" class="l2e"/>
    <line x1="305.6" y1="180.6" x2="474.4" y2="143.4" class="l2e"/>
    <line x1="306.0" y1="184.0" x2="474.0" y2="184.0" class="l2e"/>
    <line x1="305.4" y1="188.5" x2="474.6" y2="237.5" class="l2e"/>
    <line x1="302.9" y1="232.6" x2="477.1" y2="105.4" class="l2e"/>
    <line x1="304.3" y1="234.7" x2="475.7" y2="147.3" class="l2e"/>
    <line x1="305.4" y1="237.5" x2="474.6" y2="188.5" class="l2e"/>
    <line x1="306.0" y1="242.0" x2="474.0" y2="242.0" class="l2e"/>
    <foreignObject x="360.5" y="61.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#6D28D9;font-weight:700" data-tex="\textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <rect x="405" y="318" width="150" height="50" rx="8" class="l2"/>
    <line x1="480.0" y1="326" x2="480.0" y2="360" class="div"/>
    <foreignObject x="411.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="H_{1}"></div></foreignObject>
    <foreignObject x="486.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="H_{2}"></div></foreignObject>
    <foreignObject x="451" y="368.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#6D28D9;font-weight:400" data-tex="\textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <rect x="263" y="486" width="298" height="68" rx="12" class="l2s"/>
    <foreignObject x="461" y="504.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#6D28D9;font-weight:700" data-tex="\cdot\, \textcolor{#6D28D9}{W_2} + \textcolor{#6D28D9}{b_2}"></div></foreignObject>
  </g>
  <g data-key="L3">
    <foreignObject x="620.5" y="37.8" width="139" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#0F766E;font-weight:400;letter-spacing:.04em"><span>3-ҚАБАТ · <span data-tex="H_3"></span></span></div></foreignObject>
    <circle cx="690" cy="96" r="16" class="l3"/>
    <foreignObject x="661" y="79.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject>
    <circle cx="690" cy="140" r="16" class="l3"/>
    <foreignObject x="661" y="123.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject>
    <circle cx="690" cy="184" r="16" class="l3"/>
    <foreignObject x="661" y="167.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject>
    <circle cx="690" cy="242" r="16" class="l3"/>
    <foreignObject x="656" y="225.6" width="68" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h_{H_{3}}"></div></foreignObject>
    <text x="690" y="222" class="dots" text-anchor="middle">⋮</text>
    <line x1="506.0" y1="96.0" x2="674.0" y2="96.0" class="l3e"/>
    <line x1="505.6" y1="99.4" x2="674.4" y2="136.6" class="l3e"/>
    <line x1="504.6" y1="102.4" x2="675.4" y2="177.6" class="l3e"/>
    <line x1="502.9" y1="105.4" x2="677.1" y2="232.6" class="l3e"/>
    <line x1="505.6" y1="136.6" x2="674.4" y2="99.4" class="l3e"/>
    <line x1="506.0" y1="140.0" x2="674.0" y2="140.0" class="l3e"/>
    <line x1="505.6" y1="143.4" x2="674.4" y2="180.6" class="l3e"/>
    <line x1="504.3" y1="147.3" x2="675.7" y2="234.7" class="l3e"/>
    <line x1="504.6" y1="177.6" x2="675.4" y2="102.4" class="l3e"/>
    <line x1="505.6" y1="180.6" x2="674.4" y2="143.4" class="l3e"/>
    <line x1="506.0" y1="184.0" x2="674.0" y2="184.0" class="l3e"/>
    <line x1="505.4" y1="188.5" x2="674.6" y2="237.5" class="l3e"/>
    <line x1="502.9" y1="232.6" x2="677.1" y2="105.4" class="l3e"/>
    <line x1="504.3" y1="234.7" x2="675.7" y2="147.3" class="l3e"/>
    <line x1="505.4" y1="237.5" x2="674.6" y2="188.5" class="l3e"/>
    <line x1="506.0" y1="242.0" x2="674.0" y2="242.0" class="l3e"/>
    <foreignObject x="560.5" y="61.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#0F766E;font-weight:700" data-tex="\textcolor{#0F766E}{W_3}"></div></foreignObject>
    <rect x="575" y="318" width="150" height="50" rx="8" class="l3"/>
    <line x1="650.0" y1="326" x2="650.0" y2="360" class="div"/>
    <foreignObject x="581.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="H_{2}"></div></foreignObject>
    <foreignObject x="656.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="H_{3}"></div></foreignObject>
    <foreignObject x="621" y="368.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#0F766E;font-weight:400" data-tex="\textcolor{#0F766E}{W_3}"></div></foreignObject>
    <rect x="249" y="478" width="422" height="84" rx="14" class="l3s"/>
    <foreignObject x="571" y="504.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#0F766E;font-weight:700" data-tex="\cdot\, \textcolor{#0F766E}{W_3} + \textcolor{#0F766E}{b_3}"></div></foreignObject>
  </g>
  <g data-key="L4">
    <foreignObject x="810" y="37.8" width="120" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#BE185D;font-weight:400;letter-spacing:.04em"><span>ШЫҒЫС · <span data-tex="K"></span></span></div></foreignObject>
    <circle cx="870" cy="96" r="16" class="bg"/>
    <foreignObject x="841" y="79.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject>
    <circle cx="870" cy="140" r="16" class="bg"/>
    <foreignObject x="841" y="123.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject>
    <circle cx="870" cy="184" r="16" class="bg"/>
    <foreignObject x="841" y="167.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject>
    <circle cx="870" cy="242" r="16" class="bg"/>
    <foreignObject x="841" y="225.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="y_{K}"></div></foreignObject>
    <text x="870" y="222" class="dots" text-anchor="middle">⋮</text>
    <line x1="706.0" y1="96.0" x2="854.0" y2="96.0" class="l4e"/>
    <line x1="705.5" y1="99.8" x2="854.5" y2="136.2" class="l4e"/>
    <line x1="704.4" y1="103.0" x2="855.6" y2="177.0" class="l4e"/>
    <line x1="702.4" y1="106.1" x2="857.6" y2="231.9" class="l4e"/>
    <line x1="705.5" y1="136.2" x2="854.5" y2="99.8" class="l4e"/>
    <line x1="706.0" y1="140.0" x2="854.0" y2="140.0" class="l4e"/>
    <line x1="705.5" y1="143.8" x2="854.5" y2="180.2" class="l4e"/>
    <line x1="703.9" y1="147.9" x2="856.1" y2="234.1" class="l4e"/>
    <line x1="704.4" y1="177.0" x2="855.6" y2="103.0" class="l4e"/>
    <line x1="705.5" y1="180.2" x2="854.5" y2="143.8" class="l4e"/>
    <line x1="706.0" y1="184.0" x2="854.0" y2="184.0" class="l4e"/>
    <line x1="705.2" y1="188.9" x2="854.8" y2="237.1" class="l4e"/>
    <line x1="702.4" y1="231.9" x2="857.6" y2="106.1" class="l4e"/>
    <line x1="703.9" y1="234.1" x2="856.1" y2="147.9" class="l4e"/>
    <line x1="705.2" y1="237.1" x2="854.8" y2="188.9" class="l4e"/>
    <line x1="706.0" y1="242.0" x2="854.0" y2="242.0" class="l4e"/>
    <foreignObject x="750.5" y="61.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#BE185D;font-weight:700" data-tex="\textcolor{#BE185D}{W_4}"></div></foreignObject>
    <rect x="745" y="318" width="150" height="50" rx="8" class="l4"/>
    <line x1="820.0" y1="326" x2="820.0" y2="360" class="div"/>
    <foreignObject x="751.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="H_{3}"></div></foreignObject>
    <foreignObject x="833" y="323.5" width="49" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject>
    <foreignObject x="791" y="368.6" width="58" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#BE185D;font-weight:400" data-tex="\textcolor{#BE185D}{W_4}"></div></foreignObject>
    <rect x="235" y="470" width="546" height="100" rx="16" class="l4s"/>
    <foreignObject x="681" y="504.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#BE185D;font-weight:700" data-tex="\cdot\, \textcolor{#BE185D}{W_4} + \textcolor{#BE185D}{b_4}"></div></foreignObject>
    <foreignObject x="795" y="501.9" width="73" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5A8C1C;font-weight:700" data-tex="= y"></div></foreignObject>
  </g>
  <g data-key="match" data-only="1">
    <path d="M 177.5 314 Q 225.0 292 272.5 314" class="ok"/>
    <path d="M 347.5 314 Q 395.0 292 442.5 314" class="ok"/>
    <path d="M 517.5 314 Q 565.0 292 612.5 314" class="ok"/>
    <path d="M 687.5 314 Q 735.0 292 782.5 314" class="ok"/>
    <text x="102.5" y="410" class="okt" text-anchor="middle">1</text>
    <foreignObject x="834.5" y="390.5" width="46" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5A8C1C;font-weight:700" data-tex="K"></div></foreignObject>
    <foreignObject x="190" y="390.5" width="580" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5A8C1C;font-weight:700"><span>ішкі өлшемдер қысқарады, сыртта <span data-tex="1 \times K"></span> қалады</span></div></foreignObject>
  </g>
  <g data-key="bad" data-only="1">
    <rect x="405" y="318" width="150" height="50" rx="8" class="tr"/>
    <line x1="480.0" y1="326" x2="480.0" y2="360" class="div"/>
    <foreignObject x="411.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#C30B0A;font-weight:700" data-tex="H_{2}"></div></foreignObject>
    <foreignObject x="486.5" y="323.5" width="62" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#C30B0A;font-weight:700" data-tex="H_{1}"></div></foreignObject>
    <line x1="387.0" y1="300" x2="403.0" y2="316" class="bad"/><line x1="403.0" y1="300" x2="387.0" y2="316" class="bad"/>
    <foreignObject x="336" y="390.5" width="288" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700"><span><span data-tex="H_1 \ne H_2"></span>: көбейтуге болмайды</span></div></foreignObject>
  </g>
  <g data-key="nums" data-only="1">
    <rect x="68" y="268" width="44" height="22" rx="11" fill="#FFFFFF" stroke="#5E5850"/>
    <text x="90" y="284" class="num" text-anchor="middle">3</text>
    <rect x="268" y="268" width="44" height="22" rx="11" fill="#FFFFFF" stroke="#5E5850"/>
    <text x="290" y="284" class="num" text-anchor="middle">4</text>
    <rect x="468" y="268" width="44" height="22" rx="11" fill="#FFFFFF" stroke="#5E5850"/>
    <text x="490" y="284" class="num" text-anchor="middle">5</text>
    <rect x="668" y="268" width="44" height="22" rx="11" fill="#FFFFFF" stroke="#5E5850"/>
    <text x="690" y="284" class="num" text-anchor="middle">4</text>
    <rect x="848" y="268" width="44" height="22" rx="11" fill="#FFFFFF" stroke="#5E5850"/>
    <text x="870" y="284" class="num" text-anchor="middle">3</text>
  </g>
  <text x="30" y="626" class="legend">көк: кіріс · қабаттар: қызғылт сары 1 · күлгін 2 · көгілдір 3 · қызғылт 4 (шығыс) · жасыл: шығыс · қызыл: қате</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="inp L1" data-focus="L1">
      <div class="step-kicker">1-қадам · бірінші қуыршақ</div>
      <h4>Ішінде <span class="math-inline" data-tex="x"></span> және бірінші қабат</h4>
      <p>
        Өзімізге белгіліден бастаймыз: <span class="math-inline" data-tex="x"></span> мәні <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span>-ге көбейтіліп, <span class="math-inline" data-tex="\textcolor{#EA580C}{b_1}"></span> қосылады. Доминода бұл екі тас, <span class="math-inline" data-tex="1 \times m"></span> және <span class="math-inline" data-tex="m \times H_{1}"></span>. Матрёшкада бұл <span class="math-inline" data-tex="x"></span> айналасындағы ең кіші қабықша.
      </p>
      <div class="math-display" data-tex="\mathbf h^{(1)} = x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1} \qquad [1\times m]\cdot[m\times H_1] \to [1\times H_1]"></div>
    </div>
    <div class="step-panel" data-on="inp L1 L2" data-focus="L2">
      <div class="step-kicker">2-қадам · екінші қуыршақ</div>
      <h4>Қабаттың шығысы келесі қабаттың кірісіне айналады</h4>
      <p>
        Екінші қабат ұзындығы <span class="math-inline" data-tex="H_{1}"></span> болатын <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> жолын алады. Демек, <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2}"></span> матрицасында дәл <span class="math-inline" data-tex="H_{1}"></span> жол бар, алдыңғы қабаттың әр нейронына біреуден. Баған саны <span class="math-inline" data-tex="H_{2}"></span>: екінші қабатқа сонша нейрон таңдаймын. <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> орнына оның өрнегін қойсақ, екінші қабықша көрінеді.
      </p>
      <div class="math-display" data-tex="\mathbf h^{(2)} = \mathbf h^{(1)} \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2} = (x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1})\, \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2}"></div>
    </div>
    <div class="step-panel" data-on="inp L1 L2 L3" data-focus="L3">
      <div class="step-kicker">3-қадам · үшінші қуыршақ</div>
      <h4>Сол тәсіл тағы бір рет</h4>
      <p>
        Үшінші қабат та солай құрылған: <span class="math-inline" data-tex="\textcolor{#0D9488}{W_3}"></span> матрицасында <span class="math-inline" data-tex="H_{2}"></span> жол және <span class="math-inline" data-tex="H_{3}"></span> баған бар. Жаңа қабат <span class="math-inline" data-tex="x"></span> туралы тікелей ештеңе білмейді, ол тек алдыңғы қабаттың шығысын көреді.
      </p>
      <div class="math-display" data-tex="\mathbf h^{(3)} = \big((x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1})\, \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2}\big)\, \textcolor{#0D9488}{W_3} + \textcolor{#0D9488}{b_3}"></div>
    </div>
    <div class="step-panel" data-on="inp L1 L2 L3 L4" data-focus="L4">
      <div class="step-kicker">4-қадам · сыртқы қуыршақ</div>
      <h4>Шығыс қабаты матрёшканы жабады</h4>
      <p>
        Соңғы <span class="math-inline" data-tex="\textcolor{#DB2777}{W_4}"></span> матрицасы <span class="math-inline" data-tex="H_{3}"></span> санды <span class="math-inline" data-tex="K"></span> санға айналдырады, әр класқа біреуден. Бұл қабаттың енін есептің өзі белгілейді, оны мен таңдамаймын. Жақшалары ашылған формула бүкіл желіні түгел сипаттайды.
      </p>
      <div class="math-display" data-tex="y = \Big(\big((x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1}) \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2}\big) \textcolor{#0D9488}{W_3} + \textcolor{#0D9488}{b_3}\Big) \textcolor{#DB2777}{W_4} + \textcolor{#DB2777}{b_4}"></div>
    </div>
    <div class="step-panel" data-on="inp L1 L2 L3 L4 match" data-focus="match">
      <div class="step-kicker">5-қадам · ереже</div>
      <h4>Домино: көрші жартылар бірдей</h4>
      <p>
        Әр тастың оң жартысы келесі тастың сол жартысына тең: <span class="math-inline" data-tex="m"></span> мен <span class="math-inline" data-tex="m"></span>, <span class="math-inline" data-tex="H_{1}"></span> мен <span class="math-inline" data-tex="H_{1}"></span>, <span class="math-inline" data-tex="H_{2}"></span> мен <span class="math-inline" data-tex="H_{2}"></span>, <span class="math-inline" data-tex="H_{3}"></span> мен <span class="math-inline" data-tex="H_{3}"></span>. Бұл өлшемдер «қысқарады», сыртта тек 1 мен <span class="math-inline" data-tex="K"></span> қалады. Сондықтан матрёшка қанша терең болса да, желінің жауабы әрқашан <span class="math-inline" data-tex="1 \times K"></span> жолы болады.
      </p>
      <div class="math-display" data-tex="[1\times m]\,[m\times H_1]\,[H_1\times H_2]\,[H_2\times H_3]\,[H_3\times K] \to [1\times K]"></div>
    </div>
    <div class="step-panel" data-on="inp L1 L2 L3 L4 bad" data-focus="bad">
      <div class="step-kicker">6-қадам · не бұзылады</div>
      <h4>Жолдар мен бағандар шатасты: домино шашылып қалды</h4>
      <p>
        <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2}"></span> матрицасы <span class="math-inline" data-tex="H_{2} \times H_{1}"></span> пішінінде, «қайда × қайдан» түрінде жазылды дейік. Сонда <span class="math-inline" data-tex="H_{1}"></span> мен <span class="math-inline" data-tex="H_{2}"></span> қатар келіп, көбейту анықталмай қалады. Мұндай қате екі жазбаны араластырғанда шығады: <span class="math-inline" data-tex="x W"></span> (жол сол жақта) және <span class="math-inline" data-tex="W x"></span> (баған оң жақта). Біреуін таңдап, бүкіл желіде соны ұстану керек; бұл мақалада <span class="math-inline" data-tex="x W"></span> таңдалған.
      </p>
      <div class="math-display" data-tex="[1\times H_1]\cdot[H_2\times H_1] \quad H_1 \ne H_2 \text{ болғанда көбейтілмейді}"></div>
    </div>
    <div class="step-panel" data-on="inp L1 L2 L3 L4 nums" data-focus="nums L4">
      <div class="step-kicker">7-қадам · сандар</div>
      <h4>Пәтерді бүкіл матрёшкадан өткіземіз</h4>
      <p>
        Ендерін 3 → 4 → 5 → 4 → 3 деп алып, 2-бөлімдегі мысалды жалғастырамыз. Әр қабат алдыңғысы берген жолды алады.
      </p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Әр қабықшадан кейінгі жол</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">1-қабат</div>
            <div class="math-display worked-trace-math" data-tex="\mathbf h^{(1)} = [1.48,\ 1.26,\ 1.17,\ 1.80]"></div>
            <div class="worked-trace-note">2-бөлімнен</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">2-қабат</div>
            <div class="math-display worked-trace-math" data-tex="\mathbf h^{(2)} = [0.732,\ 0.011,\ 0.192,\ 0.691,\ 0.295]"></div>
            <div class="worked-trace-note">5 сан болды</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">3-қабат</div>
            <div class="math-display worked-trace-math" data-tex="\mathbf h^{(3)} = [0.5876,\ -0.0517,\ 0.118,\ 0.0878]"></div>
            <div class="worked-trace-note">қайтадан 4</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">шығыс</div>
            <div class="math-display worked-trace-math" data-tex="y = [0.3417,\ -0.0527,\ -0.0724]"></div>
            <div class="worked-trace-note"><span class="math-inline" data-tex="K = 3"></span> баға</div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> дұрыс жауап medium болса да, желі high класына дауыс береді (0.3417). Солай болуы керек те: салмақтар кездейсоқ алынған, желі ештеңеге үйретілмеген. Тура өту тек жауапты есептейді, оны түзету кері өтудің жұмысы.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>Әр қабықшаның өз параметрлері бар. Мысалда олар мынанша:</p>

<table class="shape-table">
  <tr><th>Қабат</th><th><span class="math-inline" data-tex="W"></span></th><th><span class="math-inline" data-tex="b"></span></th><th>Параметрлер</th><th>Мысалда</th></tr>
  <tr><td>1</td><td><span class="math-inline" data-tex="m \times H_{1}"></span></td><td><span class="math-inline" data-tex="1 \times H_{1}"></span></td><td><span class="math-inline" data-tex="m \cdot H_1 + H_1"></span></td><td>3·4 + 4 = 16</td></tr>
  <tr><td>2</td><td><span class="math-inline" data-tex="H_{1} \times H_{2}"></span></td><td><span class="math-inline" data-tex="1 \times H_{2}"></span></td><td><span class="math-inline" data-tex="H_1 \cdot H_2 + H_2"></span></td><td>4·5 + 5 = 25</td></tr>
  <tr><td>3</td><td><span class="math-inline" data-tex="H_{2} \times H_{3}"></span></td><td><span class="math-inline" data-tex="1 \times H_{3}"></span></td><td><span class="math-inline" data-tex="H_2 \cdot H_3 + H_3"></span></td><td>5·4 + 4 = 24</td></tr>
  <tr><td>4 (шығыс)</td><td><span class="math-inline" data-tex="H_{3} \times K"></span></td><td><span class="math-inline" data-tex="1 \times K"></span></td><td><span class="math-inline" data-tex="H_3 \cdot K + K"></span></td><td>4·3 + 3 = 15</td></tr>
  <tr><td colspan="3"><strong>Бүкіл желі</strong></td><td></td><td><strong>80</strong></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> желі бірінің ішіне бірі салынған <span class="math-inline" data-tex="(\cdot)\, W + b"></span> түріндегі қабаттардан тұрады. Әр матрицаның жол санын алдыңғы қабат, баған санын келесі қабат береді, сондықтан өлшемдер домино сияқты түйіседі, ал сыртқа <span class="math-inline" data-tex="1 \times K"></span> жолы шығады.
</div>

<hr>

<h2 id="part-4">4-бөлім. Активациясыз қабаттар бір қабатқа жиналады</h2>

<p>
  3-бөлімдегі матрёшканың бір кемшілігі бар. Әр қабықша матрицаға көбейтіп, вектор қосады, яғни <strong>сызықтық</strong> (дәлірек айтқанда, аффиндік) түрлендіру жасайды. Ал сызықтық түрлендірулердің композициясы да сызықтық. Демек, қанша қабатты бірінің ішіне бірін салсам да, оларды алдын ала бір қабатқа «желімдеуге» болады.
</p>

<div class="math-display" data-tex="x \textcolor{#EA580C}{W_1} \textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3} \textcolor{#DB2777}{W_4} = x\,W_{\text{eff}}, \qquad [3\times 4][4\times 5][5\times 4][4\times 3] = [3\times 3]"></div>

<p>Мұны 3-бөлімдегі сандармен тексерейік.</p>

<div class="stage" id="stageCollapse" tabindex="0">
  <div class="stage-figure">
<svg id="cl" viewBox="0 0 960 600" role="img" aria-label="Активациясыз төрт қабат бір матрицаға көбейтіліп жиналады">
  <style>
    #cl { font-family: Helvetica, Arial, sans-serif; }
    #cl .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #cl .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #cl .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #cl .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.8; }
    #cl .lbl { font-size: 17px; fill: #111111; }
    #cl .lb { font-size: 16px; fill: #111111; font-weight: 700; }
    #cl .cap { font-size: 14px; fill: #5E5850; }
    #cl .hdr { font-size: 13px; fill: #5E5850; letter-spacing: .04em; }
    #cl .capY { font-size: 14px; fill: #8C7106; font-weight: 700; }
    #cl .capG { font-size: 14px; fill: #5A8C1C; font-weight: 700; }
    #cl .capR { font-size: 14px; fill: #C30B0A; font-weight: 700; }
    #cl .eY { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #cl .legend { font-size: 13px; fill: #5E5850; }
    #cl .l1  { fill: #FFF0E3; stroke: #E8590C; stroke-width: 1.8; }
    #cl .l1s { fill: none; stroke: #E8590C; stroke-width: 2.2; }
    #cl .l2  { fill: #F1EBFE; stroke: #7C3AED; stroke-width: 1.8; }
    #cl .l2s { fill: none; stroke: #7C3AED; stroke-width: 2.2; }
    #cl .l3  { fill: #E0F7F4; stroke: #0D9488; stroke-width: 1.8; }
    #cl .l3s { fill: none; stroke: #0D9488; stroke-width: 2.2; }
    #cl .l4  { fill: #FDEBF4; stroke: #DB2777; stroke-width: 1.8; }
    #cl .l4s { fill: none; stroke: #DB2777; stroke-width: 2.2; }
  </style>
  <defs>
    <marker id="cl-aB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="cl-aY" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/></marker>
    <marker id="cl-aR" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="cl-aG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
    <marker id="cl-aN" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <linearGradient id="cl-geff" x1="0" x2="1" y1="0" y2="0"><stop offset="0" stop-color="#E8590C"/><stop offset=".34" stop-color="#7C3AED"/><stop offset=".66" stop-color="#0D9488"/><stop offset="1" stop-color="#DB2777"/></linearGradient>
  </defs>
  <g data-key="nest">
    <text x="30" y="46" class="hdr">АКТИВАЦИЯСЫЗ МАТРЁШКА</text>
    <rect x="326" y="100" width="44" height="36" rx="6" class="bx"/><foreignObject x="324" y="101.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
    <rect x="312" y="92" width="138" height="52" rx="10" class="l1s"/>
    <foreignObject x="380" y="101.6" width="79" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C2410C;font-weight:700" data-tex="\cdot\, \textcolor{#C2410C}{W_1}"></div></foreignObject>
    <rect x="298" y="84" width="232" height="68" rx="12" class="l2s"/>
    <foreignObject x="460" y="101.6" width="79" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#6D28D9;font-weight:700" data-tex="\cdot\, \textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <rect x="284" y="76" width="326" height="84" rx="14" class="l3s"/>
    <foreignObject x="540" y="101.6" width="79" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#0F766E;font-weight:700" data-tex="\cdot\, \textcolor{#0F766E}{W_3}"></div></foreignObject>
    <rect x="270" y="68" width="420" height="100" rx="16" class="l4s"/>
    <foreignObject x="620" y="101.6" width="79" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#BE185D;font-weight:700" data-tex="\cdot\, \textcolor{#BE185D}{W_4}"></div></foreignObject>
    <foreignObject x="704" y="103.5" width="66" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5A8C1C;font-weight:700" data-tex="= y"></div></foreignObject>
  </g>
  <g data-key="chain">
    <text x="30" y="212" class="hdr">СОЛ МАТРИЦАЛАР ҚАТАРЫНАН</text>
    <rect x="40" y="240" width="70" height="50" rx="6" class="bx"/><foreignObject x="51" y="248.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject><foreignObject x="32" y="290.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="1 \times  3"></div></foreignObject>
    <rect x="150" y="240" width="90" height="50" rx="6" class="l1"/><foreignObject x="165.5" y="248.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#C2410C;font-weight:700" data-tex="\textcolor{#C2410C}{W_1}"></div></foreignObject><foreignObject x="152" y="290.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="3 \times  4"></div></foreignObject>
    <rect x="260" y="240" width="90" height="50" rx="6" class="l2"/><foreignObject x="275.5" y="248.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#6D28D9;font-weight:700" data-tex="\textcolor{#6D28D9}{W_2}"></div></foreignObject><foreignObject x="262" y="290.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="4 \times  5"></div></foreignObject>
    <rect x="370" y="240" width="90" height="50" rx="6" class="l3"/><foreignObject x="385.5" y="248.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#0F766E;font-weight:700" data-tex="\textcolor{#0F766E}{W_3}"></div></foreignObject><foreignObject x="372" y="290.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="5 \times  4"></div></foreignObject>
    <rect x="480" y="240" width="90" height="50" rx="6" class="l4"/><foreignObject x="495.5" y="248.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#BE185D;font-weight:700" data-tex="\textcolor{#BE185D}{W_4}"></div></foreignObject><foreignObject x="482" y="290.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="4 \times  3"></div></foreignObject>
    <text x="128" y="270" class="lbl" text-anchor="middle">·</text>
    <text x="253" y="270" class="lbl" text-anchor="middle">·</text>
    <text x="363" y="270" class="lbl" text-anchor="middle">·</text>
    <text x="473" y="270" class="lbl" text-anchor="middle">·</text>
  </g>
  <g data-key="merge">
    <path d="M 150 232 L 150 222 L 570 222 L 570 232" class="eY"/>
    <text x="360" y="214" class="capY" text-anchor="middle">алдын ала көбейтеміз</text>
    <line x1="585" y1="265" x2="686" y2="265" class="eY" marker-end="url(#cl-aY)"/>
    <rect x="690" y="232" width="130" height="66" rx="8" fill="#FFFFFF" stroke="url(#cl-geff)" stroke-width="3"/>
    <foreignObject x="714" y="239.2" width="82" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="W_{\text{eff}}"></div></foreignObject><foreignObject x="712" y="264.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="3 \times  3"></div></foreignObject>
    <text x="755" y="318" class="capY" text-anchor="middle">небәрі 9 сан</text>
  </g>
  <g data-key="cmp">
    <text x="30" y="370" class="hdr">БІР ЖАУАПҚА ЕКІ ЖОЛ</text>
    <rect x="40" y="390" width="60" height="44" rx="6" class="bx"/><foreignObject x="46" y="395.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
    <line x1="104" y1="412" x2="176" y2="412" class="eY" marker-end="url(#cl-aY)"/>
    <rect x="180" y="390" width="200" height="44" rx="6" class="by"/><text x="280" y="410" class="lb" text-anchor="middle">4 қабат</text><text x="280" y="427" class="cap" text-anchor="middle">80 параметр</text>
    <line x1="384" y1="412" x2="456" y2="412" class="eY" marker-end="url(#cl-aY)"/>
    <rect x="460" y="390" width="300" height="44" rx="6" class="bg"/><foreignObject x="419" y="395.2" width="382" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="y = [0.3417,\ -0.0527,\ -0.0724]"></div></foreignObject>
    <rect x="40" y="470" width="60" height="44" rx="6" class="bx"/><foreignObject x="46" y="475.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
    <line x1="104" y1="492" x2="176" y2="492" class="eY" marker-end="url(#cl-aY)"/>
    <rect x="180" y="470" width="200" height="44" rx="6" class="by"/><text x="280" y="490" class="lb" text-anchor="middle">1 қабат</text><text x="280" y="507" class="cap" text-anchor="middle">12 параметр</text>
    <line x1="384" y1="492" x2="456" y2="492" class="eY" marker-end="url(#cl-aY)"/>
    <rect x="460" y="470" width="300" height="44" rx="6" class="bg"/><foreignObject x="419" y="475.2" width="382" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="y = [0.3417,\ -0.0527,\ -0.0724]"></div></foreignObject>
    <text x="810" y="462" class="capG" text-anchor="middle">бірдей</text><text x="810" y="480" class="capG" text-anchor="middle">4 таңба дәл</text>
  </g>
  <g data-key="red" data-only="1">
    <rect x="40" y="532" width="880" height="36" rx="6" class="br"/>
    <text x="480" y="555" class="capR" text-anchor="middle">ығысулар да жиналады: 4 сызықтық қабат = 1 сызықтық қабат. Тереңдік ештеңе қоспады</text>
  </g>
  <text x="30" y="590" class="legend">көк: кіріс · қабаттар: қызғылт сары 1 · күлгін 2 · көгілдір 3 · қызғылт 4 (шығыс) · жасыл: шығыс · қызыл: мәселе</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="nest" data-focus="nest">
      <div class="step-kicker">1-қадам · бізде не бар</div>
      <h4>Тек көбейтулерден тұратын матрёшка</h4>
      <p>Жазба қысқа болуы үшін ығысуларды әзірге алып тастаймын. Оларсыз бүкіл желі <span class="math-inline" data-tex="x"></span> жолын төрт матрицаға кезекпен көбейтуге келеді. Әр қабықша бір көбейтуге сәйкес.</p>
      <div class="math-display" data-tex="y = \big(((x \textcolor{#EA580C}{W_1})\, \textcolor{#8B5CF6}{W_2})\, \textcolor{#0D9488}{W_3}\big)\, \textcolor{#DB2777}{W_4}"></div>
    </div>
    <div class="step-panel" data-on="nest chain" data-focus="chain">
      <div class="step-kicker">2-қадам · амал</div>
      <h4>Жақшалардың орнын ауыстыруға болады</h4>
      <p>Матрицаларды көбейту ассоциативті: матрицалардың өз реті сақталса, жақшалардың қалай қойылғаны маңызды емес. Демек, алдымен барлық <span class="math-inline" data-tex="W"></span> матрицасын өзара көбейтіп, <span class="math-inline" data-tex="x"></span> жолын ең соңында қоюға болады.</p>
      <div class="math-display" data-tex="\big(((x \textcolor{#EA580C}{W_1}) \textcolor{#8B5CF6}{W_2}) \textcolor{#0D9488}{W_3}\big) \textcolor{#DB2777}{W_4} = x\,(\textcolor{#EA580C}{W_1} \textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3} \textcolor{#DB2777}{W_4})"></div>
    </div>
    <div class="step-panel" data-on="nest chain merge" data-focus="merge">
      <div class="step-kicker">3-қадам · нәтиже</div>
      <h4>Төрт матрица біреуіне жиналады</h4>
      <p><span class="math-inline" data-tex="\textcolor{#EA580C}{W_1} \textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3} \textcolor{#DB2777}{W_4}"></span> көбейтіндісі өлшемі <span class="math-inline" data-tex="3 \times 3"></span> болатын бір матрица береді: 4, 5, 4 ішкі өлшемдері доминодағыдай қысқарады. 64 салмақтың орнына тоғыз сан.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · 3-бөлімдегі салмақтар</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Көбейтеміз</span>
            <div class="math-display worked-math" data-tex="\textcolor{#EA580C}{W_1} \textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3} \textcolor{#DB2777}{W_4}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="W_{\text{eff}} = \begin{bmatrix}0.0081 &amp; -0.0039 &amp; -0.0032\\ 0.0461 &amp; -0.0731 &amp; 0.0788\\ -0.0229 &amp; 0.0164 &amp; 0.0124\end{bmatrix}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> теңдік дәл, жуықтау жоқ. Бұл матрица кез келген пәтерді төрт қабат берген бағалардың дәл өзіне айналдырады.</p>
      </div>
    </div>
    <div class="step-panel" data-on="nest chain merge cmp" data-focus="cmp">
      <div class="step-kicker">4-қадам · тексеру</div>
      <h4>Төрт қабат пен бір қабат бірдей нәтиже береді</h4>
      <p>Пәтерімізді екі жолмен өткіземіз: 3-бөлімдегідей төрт қабаттың бәрінен және жиналған <span class="math-inline" data-tex="b_{\text{eff}}"></span> ығысуы бар бір <span class="math-inline" data-tex="W_{\text{eff}}"></span> матрицасынан. Жауаптар соңғы таңбасына дейін бірдей.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Бір қабат</span>
            <div class="math-display worked-math" data-tex="x\,W_{\text{eff}} + b_{\text{eff}},\quad b_{\text{eff}} = [-0.0258,\ 0.1871,\ -0.1435]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="y = [0.3417,\ -0.0527,\ -0.0724]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бұл 3-бөлімдегі <span class="math-inline" data-tex="y"></span>. Төрт қабаттың сексен параметрі бір қабаттың он екі параметрі істей алатын нәрсені ғана істейді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="nest chain merge cmp red" data-focus="red">
      <div class="step-kicker">5-қадам · не бұзылады</div>
      <h4>Активациясыз тереңдік ештеңе бермейді</h4>
      <p>Ығысулармен де солай: бірін екіншісінің орнына қойсақ, қайтадан <span class="math-inline" data-tex="x W + b"></span> түрі шығады. Қанша қабат салсақ та, сыртынан бір сызықтық қабат болып қалады.</p>
      <div class="math-display" data-tex="b_{\text{eff}} = \big((\textcolor{#EA580C}{b_1} \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2}) \textcolor{#0D9488}{W_3} + \textcolor{#0D9488}{b_3}\big) \textcolor{#DB2777}{W_4} + \textcolor{#DB2777}{b_4}"></div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>Бұл неге маңызды:</strong> бір сызықтық қабат кластардың арасына тек түзулер (гипержазықтықтар) жүргізе алады. Деректер олай бөлінбесе, сызықтық қабаттардың ешқандай саны көмектеспейді: олар бәрібір бір қабатқа жиналады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қабаттардың арасында бейсызық функция болмаса, бүкіл матрёшка бір <span class="math-inline" data-tex="W_{\text{eff}}"></span> матрицасына және бір <span class="math-inline" data-tex="b_{\text{eff}}"></span> ығысуына жиналады. Тереңдік көбейтулердің арасында матрицаларды алдын ала көбейтуге жол бермейтін функция тұрғанда ғана жұмыс істей бастайды.
</div>

<hr>

<h2 id="part-5">5-бөлім. Активация: алдын ала көбейтуге болмайтын нәрсе</h2>

<p>
  Матрёшка жиналып қалмауы үшін әр жасырын қабаттан кейін <strong>активация функциясы</strong> <span class="math-inline" data-tex="\sigma"></span> қойылады. Бұл жолдың әр санына жеке қолданылатын бейсызық функция. Қабықша мынадай болады:
</p>

<div class="math-display" data-tex="\mathbf h^{(k)} = \sigma\big(\mathbf h^{(k-1)} W_k + b_k\big), \qquad \mathbf h^{(0)} = x"></div>

<p>
  Шығыста ReLU орнына <strong>softmax</strong> қойылады: ол <span class="math-inline" data-tex="K"></span> бағаны <span class="math-inline" data-tex="K"></span> ықтималдыққа айналдырады. Ал ықтималдықтарды дұрыс жауап <span class="math-inline" data-tex="t"></span>-мен салыстыру үшін <strong>шығын функциясы</strong> (loss) керек: ол желінің қаншалықты қателескенін көрсететін бір сан береді.
</p>

<div class="callout-blue">
  <strong>Өлшемдер өзгермейді:</strong> <span class="math-inline" data-tex="\sigma"></span> элемент бойынша, softmax жол бойынша қолданылады, сондықтан 3-бөлімдегі домино сол күйінде қалады. Активация бейсызықтық қосады, параметр қоспайды.
</div>

<p>Қадамдап қарайық.</p>

<div class="stage" id="stageAct" tabindex="0">
  <div class="stage-figure">
<svg id="ac" viewBox="0 0 960 700" role="img" aria-label="Қабаттар арасындағы ReLU активациясы және шығыстағы softmax">
  <style>
    #ac { font-family: Helvetica, Arial, sans-serif; }
    #ac .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ac .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ac .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ac .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.8; }
    #ac .bn { fill: #FFFFFF; stroke: #B9B2A4; stroke-width: 1.2; }
    #ac .lb { font-size: 16px; fill: #111111; font-weight: 700; }
    #ac .v { font-size: 13px; fill: #111111; }
    #ac .cap { font-size: 14px; fill: #5E5850; }
    #ac .hdr { font-size: 13px; fill: #5E5850; letter-spacing: .04em; }
    #ac .capY { font-size: 14px; fill: #8C7106; font-weight: 700; }
    #ac .capR { font-size: 14px; fill: #C30B0A; font-weight: 700; }
    #ac .eY { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ac .eR { stroke: #C30B0A; stroke-width: 2; fill: none; }
    #ac .eN { stroke: #5E5850; stroke-width: 1.2; fill: none; }
    #ac .dash { stroke-dasharray: 5 4; }
    #ac .legend { font-size: 13px; fill: #5E5850; }
    #ac .l1s { fill: none; stroke: #E8590C; stroke-width: 2.2; }
    #ac .l2  { fill: #F1EBFE; stroke: #7C3AED; stroke-width: 1.8; }
    #ac .l2s { fill: none; stroke: #7C3AED; stroke-width: 2.2; }
    #ac .l3  { fill: #E0F7F4; stroke: #0D9488; stroke-width: 1.8; }
    #ac .l3s { fill: none; stroke: #0D9488; stroke-width: 2.2; }
    #ac .l4s { fill: none; stroke: #DB2777; stroke-width: 2.2; }
  </style>
  <defs>
    <marker id="ac-aB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="ac-aY" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/></marker>
    <marker id="ac-aR" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="ac-aG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
    <marker id="ac-aN" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
  </defs>
  <g data-key="relu">
    <text x="30" y="46" class="hdr">ReLU АКТИВАЦИЯСЫ</text>
    <rect x="40" y="60" width="270" height="190" rx="8" class="bn"/>
    <line x1="60" y1="210" x2="292" y2="210" class="eN" marker-end="url(#ac-aN)"/>
    <line x1="175" y1="232" x2="175" y2="76" class="eN" marker-end="url(#ac-aN)"/>
    <path d="M 65 210 L 175 210 L 275 110" class="eY" stroke-width="3.2"/>
    <foreignObject x="240" y="210.5" width="46" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:14px;color:#5E5850;font-weight:400" data-tex="z"></div></foreignObject>
    <foreignObject x="186" y="70.5" width="197" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\sigma(z)"></div></foreignObject>
    <foreignObject x="46.5" y="180.5" width="127" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="z &lt; 0 \;\to\; 0"></div></foreignObject>
    <foreignObject x="171" y="172.5" width="127" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:14px;color:#5E5850;font-weight:400" data-tex="z &gt; 0 \;\to\; z"></div></foreignObject>
  </g>
  <g data-key="l3">
    <text x="360" y="46" class="hdr">ПӘТЕРІМІЗДІҢ 3-ҚАБАТЫ</text>
    <line x1="360" y1="210" x2="610" y2="210" class="eN"/><line x1="690" y1="210" x2="930" y2="210" class="eN"/>
    <rect x="380" y="121.9" width="40" height="88.1" class="by"/>
    <text x="400" y="115.9" class="v" text-anchor="middle">0.5876</text>
    <foreignObject x="372" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="z_{1}"></div></foreignObject>
    <rect x="710" y="121.9" width="40" height="88.1" class="bg"/>
    <text x="730" y="115.9" class="v" text-anchor="middle">0.5876</text>
    <foreignObject x="702" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{1}"></div></foreignObject>
    <rect x="440" y="210" width="40" height="7.8" class="br"/>
    <text x="460" y="233.8" class="v" text-anchor="middle" fill="#C30B0A">−0.0517</text>
    <foreignObject x="432" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="z_{2}"></div></foreignObject>
    <text x="790" y="204" class="capR" text-anchor="middle">0</text>
    <foreignObject x="762" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{2}"></div></foreignObject>
    <rect x="500" y="192.3" width="40" height="17.7" class="by"/>
    <text x="520" y="186.3" class="v" text-anchor="middle">0.1180</text>
    <foreignObject x="492" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="z_{3}"></div></foreignObject>
    <rect x="830" y="192.3" width="40" height="17.7" class="bg"/>
    <text x="850" y="186.3" class="v" text-anchor="middle">0.1180</text>
    <foreignObject x="822" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{3}"></div></foreignObject>
    <rect x="560" y="196.8" width="40" height="13.2" class="by"/>
    <text x="580" y="190.8" class="v" text-anchor="middle">0.0878</text>
    <foreignObject x="552" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="z_{4}"></div></foreignObject>
    <rect x="890" y="196.8" width="40" height="13.2" class="bg"/>
    <text x="910" y="190.8" class="v" text-anchor="middle">0.0878</text>
    <foreignObject x="882" y="228.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="h_{4}"></div></foreignObject>
    <line x1="618" y1="150" x2="682" y2="150" class="eY" marker-end="url(#ac-aY)"/><text x="650" y="140" class="capY" text-anchor="middle">ReLU</text>
  </g>
  <g data-key="block">
    <text x="30" y="290" class="hdr">АЛДЫН АЛА КӨБЕЙТУГЕ БОЛМАЙДЫ</text>
    <rect x="300" y="300" width="90" height="40" rx="6" class="l2"/><foreignObject x="315.5" y="303.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#6D28D9;font-weight:700" data-tex="\textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <circle cx="440" cy="320" r="20" class="br"/><foreignObject x="416" y="303.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="\sigma"></div></foreignObject>
    <rect x="490" y="300" width="90" height="40" rx="6" class="l3"/><foreignObject x="505.5" y="303.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#0F766E;font-weight:700" data-tex="\textcolor{#0F766E}{W_3}"></div></foreignObject>
    <line x1="394" y1="320" x2="416" y2="320" class="eN" marker-end="url(#ac-aN)"/><line x1="462" y1="320" x2="486" y2="320" class="eN" marker-end="url(#ac-aN)"/>
    <line x1="600" y1="306" x2="620" y2="334" class="eR"/><line x1="620" y1="306" x2="600" y2="334" class="eR"/>
    <foreignObject x="634" y="306.5" width="258" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C30B0A;font-weight:700"><span><span data-tex="\textcolor{#6D28D9}{W_2} \cdot \textcolor{#0F766E}{W_3}"></span> енді бірікпейді</span></div></foreignObject>
  </g>
  <g data-key="shells">
    <text x="30" y="372" class="hdr">НАҒЫЗ МАТРЁШКА</text>
    <rect x="256" y="400" width="40" height="36" rx="6" class="bx"/><foreignObject x="252" y="401.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
    <rect x="242" y="392" width="170" height="52" rx="10" class="l1s"/>
    <foreignObject x="306" y="401.6" width="166" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C2410C;font-weight:700" data-tex="\sigma(\cdot\, \textcolor{#C2410C}{W_1} + \textcolor{#C2410C}{b_1})"></div></foreignObject>
    <rect x="228" y="384" width="300" height="68" rx="12" class="l2s"/>
    <foreignObject x="422" y="401.6" width="166" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#6D28D9;font-weight:700" data-tex="\sigma(\cdot\, \textcolor{#6D28D9}{W_2} + \textcolor{#6D28D9}{b_2})"></div></foreignObject>
    <rect x="214" y="376" width="430" height="84" rx="14" class="l3s"/>
    <foreignObject x="538" y="401.6" width="166" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#0F766E;font-weight:700" data-tex="\sigma(\cdot\, \textcolor{#0F766E}{W_3} + \textcolor{#0F766E}{b_3})"></div></foreignObject>
    <rect x="200" y="368" width="560" height="100" rx="16" class="l4s"/>
    <foreignObject x="654" y="401.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#BE185D;font-weight:700" data-tex="\cdot\, \textcolor{#BE185D}{W_4} + \textcolor{#BE185D}{b_4}"></div></foreignObject>
    <foreignObject x="772" y="403.5" width="167" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5A8C1C;font-weight:700"><span><span data-tex="\to"></span> softmax <span data-tex="\to p"></span></span></div></foreignObject>
  </g>
  <g data-key="soft">
    <text x="30" y="506" class="hdr">ШЫҒЫС: БАҒАЛАР → ЫҚТИМАЛДЫҚТАР</text>
    <line x1="80" y1="630" x2="320" y2="630" class="eN"/><line x1="440" y1="630" x2="680" y2="630" class="eN"/>
    <rect x="100" y="581.1" width="44" height="48.9" class="by"/><text x="122" y="575.1" class="v" text-anchor="middle">0.3262</text>
    <text x="122" y="664" class="cap" text-anchor="middle">high</text>
    <rect x="460" y="566.9" width="44" height="63.1" class="bg"/><text x="482" y="560.9" class="v" text-anchor="middle">0.4207</text>
    <text x="482" y="664" class="cap" text-anchor="middle">high</text>
    <rect x="170" y="630" width="44" height="4.8" class="by"/><text x="192" y="624" class="v" text-anchor="middle">−0.0321</text>
    <text x="192" y="664" class="cap" text-anchor="middle">medium</text>
    <rect x="530" y="585.9" width="44" height="44.1" class="bg"/><text x="552" y="579.9" class="v" text-anchor="middle">0.2940</text>
    <text x="552" y="664" class="cap" text-anchor="middle">medium</text>
    <rect x="240" y="630" width="44" height="9.3" class="by"/><text x="262" y="624" class="v" text-anchor="middle">−0.0621</text>
    <text x="262" y="664" class="cap" text-anchor="middle">low</text>
    <rect x="600" y="587.2" width="44" height="42.8" class="bg"/><text x="622" y="581.2" class="v" text-anchor="middle">0.2853</text>
    <text x="622" y="664" class="cap" text-anchor="middle">low</text>
    <line x1="336" y1="590" x2="424" y2="590" class="eY" marker-end="url(#ac-aY)"/><text x="380" y="580" class="capY" text-anchor="middle">softmax</text>
    <foreignObject x="131.5" y="510.5" width="137" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="y"></span>: бағалар</span></div></foreignObject><foreignObject x="426" y="510.5" width="278" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="p"></span>: ықтималдықтар, қосындысы 1</span></div></foreignObject>
  </g>
  <g data-key="loss">
    <foreignObject x="706.5" y="510.5" width="217" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span>дұрыс жауап <span data-tex="t"></span></span></div></foreignObject>
    <rect x="745" y="560" width="40" height="34" rx="4" class="bn"/><text x="765" y="583" class="lb" text-anchor="middle">0</text>
    <rect x="795" y="560" width="40" height="34" rx="4" class="bg"/><text x="815" y="583" class="lb" text-anchor="middle">1</text>
    <rect x="845" y="560" width="40" height="34" rx="4" class="bn"/><text x="865" y="583" class="lb" text-anchor="middle">0</text>
    <foreignObject x="726.5" y="602.5" width="177" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="L = -\ln 0.2940"></div></foreignObject><text x="815" y="642" class="capR" text-anchor="middle">= 1.2241</text>
    <path d="M 552 566 Q 650 510 742 570" class="eR dash" marker-end="url(#ac-aR)"/>
  </g>
  <text x="30" y="688" class="legend">көк: кіріс · сары: амал · қабықша түсі: қабат нөмірі · жасыл: нәтиже · қызыл: қиылған мәндер мен қате</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="relu" data-focus="relu">
      <div class="step-kicker">1-қадам · амал</div>
      <h4>ReLU теріс санды нөлге айналдырады</h4>
      <p>Ең қарапайым бейсызық функция ReLU деп аталады. Ол оң сандарды өзгеріссіз өткізеді, теріс сандарды нөлмен алмастырады. Жолдың әр санына жеке қолданылады.</p>
      <div class="math-display" data-tex="\sigma(z) = \max(0,\ z)"></div>
    </div>
    <div class="step-panel" data-on="relu l3" data-focus="l3">
      <div class="step-kicker">2-қадам · сандар</div>
      <h4>Пәтеріміздің үшінші қабатындағы ReLU</h4>
      <p>Активацияға дейінгі жолды <span class="math-inline" data-tex="z"></span>, одан кейінгі жолды <span class="math-inline" data-tex="\mathbf h = \sigma(z)"></span> деп белгілеймін. Пәтердің үшінші қабатында бір теріс сан бар: −0.0517. ReLU оны нөлге айналдырады, қалғандары өзгеріссіз өтеді.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Активацияға дейін</span>
            <div class="math-display worked-math" data-tex="z^{(3)} = [0.5876,\ -0.0517,\ 0.118,\ 0.0878]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>ReLU-ден кейін</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(3)} = [0.5876,\ 0,\ 0.118,\ 0.0878]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> алғашқы екі қабатта бұл пәтердің барлық саны оң, ReLU ол жерде ештеңені өзгертпейді. Басқа пәтерде нөлдер басқа орындарға түседі, сондықтан желіні енді бір матрицамен алмастыруға болмайды.</p>
      </div>
    </div>
    <div class="step-panel" data-on="relu l3 block" data-focus="block">
      <div class="step-kicker">3-қадам · бұл неге жұмыс істейді</div>
      <h4>Матрицалардың арасына <span class="math-inline" data-tex="\sigma"></span> тұрды</h4>
      <p>Енді <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2}"></span> мен <span class="math-inline" data-tex="\textcolor{#0D9488}{W_3}"></span> арасында сандардың өзіне тәуелді функция тұр: қайсысы нөлге айналатыны көбейткеннен кейін ғана белгілі болады. <span class="math-inline" data-tex="\textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3}"></span> матрицаларын алдын ала көбейтуге енді болмайды, матрёшка жиналуын қояды.</p>
      <div class="math-display" data-tex="\sigma(\mathbf h \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2})\, \textcolor{#0D9488}{W_3} \ne \mathbf h\,(\textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3}) + \dots"></div>
    </div>
    <div class="step-panel" data-on="relu l3 block shells" data-focus="shells">
      <div class="step-kicker">4-қадам · құрылым</div>
      <h4>Активациялары бар матрёшка</h4>
      <p>Енді әр жасырын қабықша үш әрекет орындайды: «көбейту, қосу, <span class="math-inline" data-tex="\sigma"></span> арқылы өткізу». Сыртқы қабықшада ReLU жоқ: шығыста кез келген таңбалы бағалар керек.</p>
      <div class="math-display" data-tex="y = \sigma\Big(\sigma\big(\sigma(x \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1})\, \textcolor{#8B5CF6}{W_2} + \textcolor{#8B5CF6}{b_2}\big)\, \textcolor{#0D9488}{W_3} + \textcolor{#0D9488}{b_3}\Big)\, \textcolor{#DB2777}{W_4} + \textcolor{#DB2777}{b_4}"></div>
    </div>
    <div class="step-panel" data-on="relu l3 block shells soft" data-focus="soft">
      <div class="step-kicker">5-қадам · нәтиже</div>
      <h4>Softmax бағаларды ықтималдықтарға айналдырады</h4>
      <p><span class="math-inline" data-tex="y"></span> бағалары кез келген сан, соның ішінде теріс те бола алады. Softmax әрқайсысының экспонентасын алып, қосындыға бөледі: қосындысы 1 болатын оң сандар шығады.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Бағалар (ReLU-мен)</span>
            <div class="math-display worked-math" data-tex="y = [0.3262,\ -0.0321,\ -0.0621]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Softmax</span>
            <div class="math-display worked-math" data-tex="\begin{gathered}p_k = \frac{e^{y_k}}{\sum_j e^{y_j}} \\ p = [0.4207,\ 0.2940,\ 0.2853]\end{gathered}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бағалар 3-бөлімдегіден өзгеше, өйткені ReLU үшінші қабатта бір санды нөлге айналдырды. Желі әлі де high класына көбірек сенеді: салмақтар әзірге оқытылмаған.</p>
      </div>
    </div>
    <div class="step-panel" data-on="relu l3 block shells soft loss" data-focus="loss">
      <div class="step-kicker">6-қадам · қате</div>
      <h4>Loss: желі қаншалықты қателесті</h4>
      <p>Дұрыс жауап medium. Кросс-энтропия тек дұрыс кластың ықтималдығына қарайды: ол 1-ге неғұрлым жақын болса, loss соғұрлым аз. Оқыту дәл осы санды азайтады.</p>
      <div class="math-display" data-tex="L = -\sum_k t_k \ln p_k = -\ln p_{\text{medium}} = -\ln 0.2940 = 1.2241"></div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қабаттар арасындағы активация матрёшканың бір матрицаға жиналуына жол бермейді. Әр жасырын қабықша <span class="math-inline" data-tex="\sigma(\cdot\, W + b)"></span>, сыртқысы <span class="math-inline" data-tex="\cdot\, W + b"></span> есептейді, ал softmax пен loss шығысты ықтималдықтарға және қатенің бір санына айналдырады.
</div>

<hr>

<h2 id="part-6">6-бөлім. Батч: жолдан матрицаға</h2>

<p>
  Осы уақытқа дейін желіден бір пәтер өтіп келді. Іс жүзінде желі бірден <span class="math-inline" data-tex="B"></span> объектіден тұратын <strong>батч</strong> алады. 1-бөлімдегі жол түріндегі жазба осында керек болады: объектілер <span class="math-inline" data-tex="X"></span> матрицасының жолдарына айналады, формулалар өзгермейді.
</p>

<div class="math-display" data-tex="x \in \mathbb{R}^{1\times m} \;\longrightarrow\; X \in \mathbb{R}^{B\times m}, \qquad \mathbf H^{(1)} = \sigma(X \textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1}) \in \mathbb{R}^{B\times H_1}"></div>

<div class="stage" id="stageBatch" tabindex="0">
  <div class="stage-figure">
<svg id="bt" viewBox="0 0 960 520" role="img" aria-label="Екі пәтерден тұратын батч: X матрицасы сол W1-ге көбейтіледі">
  <style>
    #bt { font-family: Helvetica, Arial, sans-serif; }
    #bt .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #bt .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #bt .lbl { font-size: 17px; fill: #111111; }
    #bt .v { font-size: 13px; fill: #111111; }
    #bt .cap { font-size: 14px; fill: #5E5850; }
    #bt .hdr { font-size: 13px; fill: #5E5850; letter-spacing: .04em; }
    #bt .capY { font-size: 14px; fill: #8C7106; font-weight: 700; }
    #bt .eB { stroke: #3576C0; stroke-width: 1.8; fill: none; }
    #bt .dash { stroke-dasharray: 5 4; }
    #bt .legend { font-size: 13px; fill: #5E5850; }
    #bt .l1  { fill: #FFF0E3; stroke: #E8590C; stroke-width: 1.8; }
    #bt .l2  { fill: #F1EBFE; stroke: #7C3AED; stroke-width: 1.8; }
    #bt .l3  { fill: #E0F7F4; stroke: #0D9488; stroke-width: 1.8; }
  </style>
  <defs>
    <marker id="bt-aB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="bt-aY" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/></marker>
    <marker id="bt-aR" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bt-aG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
    <marker id="bt-aN" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bt-l1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#E8590C"/></marker>
    <marker id="bt-l2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#7C3AED"/></marker>
    <marker id="bt-l3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#0D9488"/></marker>
    <marker id="bt-l4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#DB2777"/></marker>
  </defs>
  <g data-key="w">
    <foreignObject x="243.5" y="60.5" width="137" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="\textcolor{#C2410C}{W_1} \cdot 3 \times 4"></div></foreignObject>
    <rect x="216" y="123" width="48" height="34" class="l1"/><text x="240.0" y="145" class="v" text-anchor="middle">0.02</text>
    <rect x="264" y="123" width="48" height="34" class="l1"/><text x="288.0" y="145" class="v" text-anchor="middle">−0.01</text>
    <rect x="312" y="123" width="48" height="34" class="l1"/><text x="336.0" y="145" class="v" text-anchor="middle">0.03</text>
    <rect x="360" y="123" width="48" height="34" class="l1"/><text x="384.0" y="145" class="v" text-anchor="middle">0</text>
    <rect x="216" y="157" width="48" height="34" class="l1"/><text x="240.0" y="179" class="v" text-anchor="middle">0.5</text>
    <rect x="264" y="157" width="48" height="34" class="l1"/><text x="288.0" y="179" class="v" text-anchor="middle">0.3</text>
    <rect x="312" y="157" width="48" height="34" class="l1"/><text x="336.0" y="179" class="v" text-anchor="middle">−0.4</text>
    <rect x="360" y="157" width="48" height="34" class="l1"/><text x="384.0" y="179" class="v" text-anchor="middle">0.1</text>
    <rect x="216" y="191" width="48" height="34" class="l1"/><text x="240.0" y="213" class="v" text-anchor="middle">−0.1</text>
    <rect x="264" y="191" width="48" height="34" class="l1"/><text x="288.0" y="213" class="v" text-anchor="middle">0.2</text>
    <rect x="312" y="191" width="48" height="34" class="l1"/><text x="336.0" y="213" class="v" text-anchor="middle">0.05</text>
    <rect x="360" y="191" width="48" height="34" class="l1"/><text x="384.0" y="213" class="v" text-anchor="middle">0.3</text>
    <text x="200" y="163" class="lbl" text-anchor="middle">·</text>
  </g>
  <g data-key="x1">
    <foreignObject x="89" y="60.5" width="46" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
    <text x="30" y="162" class="cap">№1</text>
    <rect x="64" y="140" width="48" height="34" class="bx"/><text x="88.0" y="162" class="v" text-anchor="middle">54</text>
    <rect x="112" y="140" width="48" height="34" class="bx"/><text x="136.0" y="162" class="v" text-anchor="middle">2</text>
    <rect x="160" y="140" width="48" height="34" class="bx"/><text x="184.0" y="162" class="v" text-anchor="middle">7</text>
  </g>
  <g data-key="x2">
    <text x="30" y="196" class="cap">№2</text>
    <rect x="64" y="174" width="48" height="34" class="bx"/><text x="88.0" y="196" class="v" text-anchor="middle">38</text>
    <rect x="112" y="174" width="48" height="34" class="bx"/><text x="136.0" y="196" class="v" text-anchor="middle">1</text>
    <rect x="160" y="174" width="48" height="34" class="bx"/><text x="184.0" y="196" class="v" text-anchor="middle">2</text>
  </g>
  <g data-key="b">
    <text x="426" y="163" class="lbl" text-anchor="middle">+</text>
    <foreignObject x="471.5" y="60.5" width="137" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="\textcolor{#C2410C}{b_1} \cdot 1 \times 4"></div></foreignObject>
    <rect x="444" y="140" width="48" height="34" class="l1"/><text x="468.0" y="162" class="v" text-anchor="middle">0.1</text>
    <rect x="492" y="140" width="48" height="34" class="l1"/><text x="516.0" y="162" class="v" text-anchor="middle">−0.2</text>
    <rect x="540" y="140" width="48" height="34" class="l1"/><text x="564.0" y="162" class="v" text-anchor="middle">0</text>
    <rect x="588" y="140" width="48" height="34" class="l1"/><text x="612.0" y="162" class="v" text-anchor="middle">−0.5</text>
  </g>
  <g data-key="bc" data-only="1">
    <rect x="444" y="174" width="48" height="34" class="l1" stroke-dasharray="4 3"/><text x="468.0" y="196" class="v" text-anchor="middle">0.1</text>
    <rect x="492" y="174" width="48" height="34" class="l1" stroke-dasharray="4 3"/><text x="516.0" y="196" class="v" text-anchor="middle">−0.2</text>
    <rect x="540" y="174" width="48" height="34" class="l1" stroke-dasharray="4 3"/><text x="564.0" y="196" class="v" text-anchor="middle">0</text>
    <rect x="588" y="174" width="48" height="34" class="l1" stroke-dasharray="4 3"/><text x="612.0" y="196" class="v" text-anchor="middle">−0.5</text>
    <text fill="#C2410C" x="540" y="232" class="capY" text-anchor="middle">әр пәтерге сол бір жол</text>
  </g>
  <g data-key="h1r">
    <text x="654" y="163" class="lbl" text-anchor="middle">=</text>
    <foreignObject x="730" y="60.5" width="76" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5A8C1C;font-weight:700" data-tex="\mathbf H^{(1)}"></div></foreignObject>
    <rect x="672" y="140" width="48" height="34" class="bg"/><text x="696.0" y="162" class="v" text-anchor="middle">1.48</text>
    <rect x="720" y="140" width="48" height="34" class="bg"/><text x="744.0" y="162" class="v" text-anchor="middle">1.26</text>
    <rect x="768" y="140" width="48" height="34" class="bg"/><text x="792.0" y="162" class="v" text-anchor="middle">1.17</text>
    <rect x="816" y="140" width="48" height="34" class="bg"/><text x="840.0" y="162" class="v" text-anchor="middle">1.80</text>
  </g>
  <g data-key="h2r">
    <rect x="672" y="174" width="48" height="34" class="bg"/><text x="696.0" y="196" class="v" text-anchor="middle">1.16</text>
    <rect x="720" y="174" width="48" height="34" class="bg"/><text x="744.0" y="196" class="v" text-anchor="middle">0.12</text>
    <rect x="768" y="174" width="48" height="34" class="bg"/><text x="792.0" y="196" class="v" text-anchor="middle">0.84</text>
    <rect x="816" y="174" width="48" height="34" class="bg"/><text x="840.0" y="196" class="v" text-anchor="middle">0.20</text>
  </g>
  <g data-key="rows" data-only="1">
    <path d="M 112 136 Q 112 102 216 104" class="eB dash" marker-end="url(#bt-aB)"/>
    <path d="M 112 212 Q 112 250 216 232" class="eB dash" marker-end="url(#bt-aB)"/>
    <foreignObject x="107.5" y="232.5" width="409" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:700"><span>екі жол да сол бір <span data-tex="\textcolor{#C2410C}{W_1}"></span> арқылы өтеді</span></div></foreignObject>
  </g>
  <g data-key="shape">
    <foreignObject x="93" y="262.5" width="86" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:700" data-tex="B \times  m"></div></foreignObject>
    <foreignObject x="264" y="262.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="m \times  H_{1}"></div></foreignObject>
    <foreignObject x="492" y="262.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="1 \times  H_{1}"></div></foreignObject>
    <foreignObject x="720" y="262.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5A8C1C;font-weight:700" data-tex="B \times  H_{1}"></div></foreignObject>
    <foreignObject x="265.5" y="286.5" width="429" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="B"></span>: батчтағы объект саны, мұнда <span data-tex="B = 2"></span></span></div></foreignObject>
  </g>
  <g data-key="chain">
    <text x="30" y="352" class="hdr">БАТЧПЕН БҮКІЛ МАТРЁШКА</text>
    <rect x="40" y="370" width="120" height="44" rx="6" class="bx"/><foreignObject x="53" y="375.2" width="94" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="B \times  m"></div></foreignObject>
    <line x1="164" y1="392" x2="220" y2="392" stroke="#E8590C" stroke-width="2" fill="none" marker-end="url(#bt-l1)"/><foreignObject x="164" y="362.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C2410C;font-weight:700" data-tex="\textcolor{#C2410C}{W_1}"></div></foreignObject>
    <rect x="224" y="370" width="120" height="44" rx="6" class="l1"/><foreignObject x="231.5" y="375.2" width="105" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="B \times  H_{1}"></div></foreignObject>
    <line x1="348" y1="392" x2="404" y2="392" stroke="#7C3AED" stroke-width="2" fill="none" marker-end="url(#bt-l2)"/><foreignObject x="348" y="362.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#6D28D9;font-weight:700" data-tex="\textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <rect x="408" y="370" width="120" height="44" rx="6" class="l2"/><foreignObject x="415.5" y="375.2" width="105" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="B \times  H_{2}"></div></foreignObject>
    <line x1="532" y1="392" x2="588" y2="392" stroke="#0D9488" stroke-width="2" fill="none" marker-end="url(#bt-l3)"/><foreignObject x="532" y="362.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#0F766E;font-weight:700" data-tex="\textcolor{#0F766E}{W_3}"></div></foreignObject>
    <rect x="592" y="370" width="120" height="44" rx="6" class="l3"/><foreignObject x="599.5" y="375.2" width="105" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="B \times  H_{3}"></div></foreignObject>
    <line x1="716" y1="392" x2="772" y2="392" stroke="#DB2777" stroke-width="2" fill="none" marker-end="url(#bt-l4)"/><foreignObject x="716" y="362.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#BE185D;font-weight:700" data-tex="\textcolor{#BE185D}{W_4}"></div></foreignObject>
    <rect x="776" y="370" width="120" height="44" rx="6" class="bg"/><foreignObject x="789" y="375.2" width="94" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="B \times  K"></div></foreignObject>
    <foreignObject x="225" y="430.5" width="510" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5A8C1C;font-weight:700"><span>параметр бұрынғыша 80: салмақтар <span data-tex="B"></span>-ге тәуелді емес</span></div></foreignObject>
    <text x="480" y="474" class="cap" text-anchor="middle">softmax пен ReLU әр жолға жеке қолданылады</text>
  </g>
  <text x="30" y="508" class="legend">көк: объектілер · қабаттар: қызғылт сары 1 · күлгін 2 · көгілдір 3 · қызғылт 4 (шығыс) · жасыл: шығыс</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="w x1 b h1r" data-focus="x1 h1r">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Бір пәтер бір жол алады</h4>
      <p>Бұрын болғаннан бастаймыз: бірінші пәтердің <span class="math-inline" data-tex="x"></span> жолы <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span>-ге көбейтіліп, <span class="math-inline" data-tex="\textcolor{#EA580C}{b_1}"></span> қосылады, төрт саннан тұратын <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> жолы шығады.</p>
    </div>
    <div class="step-panel" data-on="w x1 x2 b h1r" data-focus="x2">
      <div class="step-kicker">2-қадам · деректер</div>
      <h4>Екінші пәтер екінші жол болады</h4>
      <p>Екінші пәтерді қосамыз: 38 м², 1 бөлме, 2-қабат. Ол кестеде бірінші жолдың астына орналасады. Осылай <span class="math-inline" data-tex="x"></span> жолы пішіні <span class="math-inline" data-tex="B \times m"></span> болатын <span class="math-inline" data-tex="X"></span> матрицасына айналады, мұндағы <span class="math-inline" data-tex="B"></span> батчтағы пәтер саны.</p>
      <div class="math-display" data-tex="X = \begin{bmatrix}54 &amp; 2 &amp; 7\\ 38 &amp; 1 &amp; 2\end{bmatrix} \in \mathbb{R}^{2\times 3}"></div>
    </div>
    <div class="step-panel" data-on="w x1 x2 b h1r h2r rows" data-focus="rows h2r">
      <div class="step-kicker">3-қадам · амал</div>
      <h4>Әр жол сол <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span> арқылы өтеді</h4>
      <p>Матрицалық көбейту <span class="math-inline" data-tex="X"></span> матрицасының әр жолын жеке есептейді: нәтиженің <span class="math-inline" data-tex="i"></span>-жолын алу үшін <span class="math-inline" data-tex="X"></span> матрицасының <span class="math-inline" data-tex="i"></span>-жолы <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span>-ге көбейтіледі. Пәтерлер бір-біріне әсер етпейді, ал салмақтары ортақ.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · екінші пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="[38,\ 1,\ 2]\,\textcolor{#EA580C}{W_1} + \textcolor{#EA580C}{b_1}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(1)}_2 = [1.16,\ 0.12,\ 0.84,\ 0.20]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="\mathbf H^{(1)}"></span> матрицасының бірінші жолы бұрынғыдай қалды: [1.48, 1.26, 1.17, 1.80]. Екінші пәтерді қосу оны өзгертпеді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="w x1 x2 b h1r h2r shape" data-focus="shape">
      <div class="step-kicker">4-қадам · пішіндер</div>
      <h4>Батчпен домино</h4>
      <p>Пішіндер бұрынғыдай түйіседі, тек сол жақта 1-дің орнында <span class="math-inline" data-tex="B"></span> тұр. Ішкі өлшем <span class="math-inline" data-tex="m"></span> бұрынғыша қысқарады.</p>
      <div class="math-display" data-tex="[B\times m]\cdot[m\times H_1] = [B\times H_1]"></div>
    </div>
    <div class="step-panel" data-on="w x1 x2 b h1r h2r shape bc" data-focus="bc">
      <div class="step-kicker">5-қадам · ығысу</div>
      <h4>Ығысу әр жолға көшіріледі</h4>
      <p><span class="math-inline" data-tex="\textcolor{#EA580C}{b_1}"></span> пішіні <span class="math-inline" data-tex="1 \times H_{1}"></span>, ал <span class="math-inline" data-tex="X \textcolor{#EA580C}{W_1}"></span> пішіні <span class="math-inline" data-tex="B \times H_{1}"></span>. <span class="math-inline" data-tex="\textcolor{#EA580C}{b_1}"></span> жолы әр жолға қосылады: әр пәтер бірдей түзету алады. NumPy мен PyTorch-та мұны broadcasting автоматты түрде істейді.</p>
      <div class="math-display" data-tex="\mathbf H^{(1)} = \sigma\big(X \textcolor{#EA580C}{W_1} + \mathbf{1}\, \textcolor{#EA580C}{b_1}\big), \qquad \mathbf{1} \in \mathbb{R}^{B\times 1}"></div>
    </div>
    <div class="step-panel" data-on="w x1 x2 b h1r h2r shape chain" data-focus="chain">
      <div class="step-kicker">6-қадам · бүкіл желі</div>
      <h4>Батч бүкіл матрёшкадан өтеді</h4>
      <p>3–5-бөлімдердегі барлық формула сол күйінде қалады, тек жолдар <span class="math-inline" data-tex="B"></span> жолы бар матрицаларға айналады. Параметр саны <span class="math-inline" data-tex="B"></span>-ге тәуелді емес: бір пәтерді де, мың пәтерді де сол 80 параметр өңдейді.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · екі пәтер де</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Кіріс</span>
            <div class="math-display worked-math" data-tex="X \in \mathbb{R}^{2\times 3}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Шығыс</span>
            <div class="math-display worked-math" data-tex="P = \begin{bmatrix}0.4207 &amp; 0.2940 &amp; 0.2853\\ 0.3997 &amp; 0.3184 &amp; 0.2818\end{bmatrix}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="P"></span> матрицасының бірінші жолы 5-бөлімдегімен бірдей. Желі екінші пәтерді де high класына жатқызады: салмақтар әлі оқытылмаған.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
  <strong>Іс жүзінде:</strong> PyTorch-та <code>nn.Linear(m, H_1)</code> салмақтарды <span class="math-inline" data-tex="H_1 \times m"></span> пішінінде сақтап, <code>X @ W.T + b</code> есептейді. Бұл сол <span class="math-inline" data-tex="x W"></span> жазбасы, тек матрица транспонирленген күйде сақталады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> батч сол жолдарды матрицаға жинайды. Әр жол қалғандарынан тәуелсіз сол бір салмақтар арқылы өтеді, пішіндер <span class="math-inline" data-tex="1 \times H_k"></span> түрінен <span class="math-inline" data-tex="B \times H_k"></span> түріне ауысады, ал параметр саны өзгермейді.
</div>

<hr>

<h2 id="part-7">7-бөлім. Кері өту: матрёшканы сыртынан ішіне қарай ашамыз</h2>

<p>
  Тура өту матрёшканы ішінен сыртына қарай құрастырады: <span class="math-inline" data-tex="x"></span>, содан кейін бірінші қабат, одан соң екінші қабат. Кері өту қарама-қарсы ретпен жүреді: алдымен loss, содан кейін сыртқы қабықша, осылай ең ішкісіне дейін. Әр қабықшада екі нәрсе есептеледі: осы қабаттың <strong>салмақтар бойынша градиенті</strong> және келесі, ішкірек қабықшаға беру керек <strong><span class="math-inline" data-tex="\delta"></span> қатесі</strong>.
</p>

<div class="math-display" data-tex="\frac{\partial L}{\partial W_k} = \mathbf h^{(k-1)\top}\,\delta_k, \qquad \delta_{k-1} = \big(\delta_k W_k^{\top}\big) \odot \sigma^{\prime}(z_{k-1})"></div>

<div class="callout-blue">
  <strong>Тексеру:</strong> төмендегі барлық градиент сандық градиенттермен салыстырылған (64 салмақтың әрқайсысы бойынша ақырлы айырмалар). Ең үлкен алшақтық <span class="math-inline" data-tex="2\cdot 10^{-10}"></span>.
</div>

<p>Матрёшканы қадамдап ашамыз.</p>

<div class="stage" id="stageBack" tabindex="0">
  <div class="stage-figure">
<svg id="bw" viewBox="0 0 960 600" role="img" aria-label="Кері өту: градиент loss-тан салмақтарға қарай жүреді, матрёшка сыртынан ішіне қарай ашылады">
  <style>
    #bw { font-family: Helvetica, Arial, sans-serif; }
    #bw .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #bw .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #bw .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.8; }
    #bw .bn { fill: #FFFFFF; stroke: #B9B2A4; stroke-width: 1.2; }
    #bw .hdr { font-size: 13px; fill: #5E5850; letter-spacing: .04em; }
    #bw .eB { stroke: #3576C0; stroke-width: 1.8; fill: none; }
    #bw .eR { stroke: #C30B0A; stroke-width: 2; fill: none; }
    #bw .dash { stroke-dasharray: 5 4; }
    #bw .legend { font-size: 13px; fill: #5E5850; }
    #bw .l1  { fill: #FFF0E3; stroke: #E8590C; stroke-width: 1.8; }
    #bw .l1s { fill: none; stroke: #E8590C; stroke-width: 2.2; }
    #bw .l2  { fill: #F1EBFE; stroke: #7C3AED; stroke-width: 1.8; }
    #bw .l2s { fill: none; stroke: #7C3AED; stroke-width: 2.2; }
    #bw .l3  { fill: #E0F7F4; stroke: #0D9488; stroke-width: 1.8; }
    #bw .l3s { fill: none; stroke: #0D9488; stroke-width: 2.2; }
    #bw .l4  { fill: #FDEBF4; stroke: #DB2777; stroke-width: 1.8; }
    #bw .l4s { fill: none; stroke: #DB2777; stroke-width: 2.2; }
  </style>
  <defs>
    <marker id="bw-aB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="bw-aY" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/></marker>
    <marker id="bw-aR" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bw-aG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
    <marker id="bw-aN" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
  </defs>
  <g data-key="fwd">
    <text x="30" y="50" class="hdr">ТУРА ӨТУ ЖӘНЕ LOSS</text>
    <rect x="22.0" y="90" width="76" height="46" rx="8" class="bx"/><foreignObject x="36" y="96.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
    <rect x="192.0" y="90" width="76" height="46" rx="8" class="l1"/><foreignObject x="189" y="96.2" width="82" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="\mathbf h^{(1)}"></div></foreignObject>
    <rect x="362.0" y="90" width="76" height="46" rx="8" class="l2"/><foreignObject x="359" y="96.2" width="82" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="\mathbf h^{(2)}"></div></foreignObject>
    <rect x="532.0" y="90" width="76" height="46" rx="8" class="l3"/><foreignObject x="529" y="96.2" width="82" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="\mathbf h^{(3)}"></div></foreignObject>
    <rect x="702.0" y="90" width="76" height="46" rx="8" class="bg"/><foreignObject x="716" y="96.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="p"></div></foreignObject>
    <rect x="842.0" y="90" width="76" height="46" rx="8" class="br"/><foreignObject x="856" y="96.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject>
    <line x1="100.0" y1="102" x2="189.0" y2="102" class="eB" marker-end="url(#bw-aB)"/>
    <line x1="270.0" y1="102" x2="359.0" y2="102" class="eB" marker-end="url(#bw-aB)"/>
    <line x1="440.0" y1="102" x2="529.0" y2="102" class="eB" marker-end="url(#bw-aB)"/>
    <line x1="610.0" y1="102" x2="699.0" y2="102" class="eB" marker-end="url(#bw-aB)"/>
    <line x1="780.0" y1="102" x2="839.0" y2="102" class="eB" marker-end="url(#bw-aB)"/>
    <rect x="115.0" y="200" width="60" height="34" rx="6" class="l1"/><foreignObject x="115.5" y="200.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#C2410C;font-weight:700" data-tex="\textcolor{#C2410C}{W_1}"></div></foreignObject>
    <rect x="285.0" y="200" width="60" height="34" rx="6" class="l2"/><foreignObject x="285.5" y="200.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#6D28D9;font-weight:700" data-tex="\textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <rect x="455.0" y="200" width="60" height="34" rx="6" class="l3"/><foreignObject x="455.5" y="200.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#0F766E;font-weight:700" data-tex="\textcolor{#0F766E}{W_3}"></div></foreignObject>
    <rect x="625.0" y="200" width="60" height="34" rx="6" class="l4"/><foreignObject x="625.5" y="200.2" width="59" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#BE185D;font-weight:700" data-tex="\textcolor{#BE185D}{W_4}"></div></foreignObject>
    <foreignObject x="721.5" y="60.5" width="177" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span>softmax + loss</span></div></foreignObject>
    <text x="30" y="296" class="hdr">МАТРЁШКА</text>
    <rect x="256" y="340" width="40" height="36" rx="6" class="bx"/><foreignObject x="252" y="341.2" width="48" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:700" data-tex="x"></div></foreignObject>
    <rect x="242" y="332" width="170" height="52" rx="10" class="l1s"/>
    <foreignObject x="306" y="341.6" width="166" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C2410C;font-weight:700" data-tex="\sigma(\cdot\, \textcolor{#C2410C}{W_1} + \textcolor{#C2410C}{b_1})"></div></foreignObject>
    <rect x="228" y="324" width="300" height="68" rx="12" class="l2s"/>
    <foreignObject x="422" y="341.6" width="166" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#6D28D9;font-weight:700" data-tex="\sigma(\cdot\, \textcolor{#6D28D9}{W_2} + \textcolor{#6D28D9}{b_2})"></div></foreignObject>
    <rect x="214" y="316" width="430" height="84" rx="14" class="l3s"/>
    <foreignObject x="538" y="341.6" width="166" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#0F766E;font-weight:700" data-tex="\sigma(\cdot\, \textcolor{#0F766E}{W_3} + \textcolor{#0F766E}{b_3})"></div></foreignObject>
    <rect x="200" y="308" width="560" height="100" rx="16" class="l4s"/>
    <foreignObject x="654" y="341.6" width="133" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#BE185D;font-weight:700" data-tex="\cdot\, \textcolor{#BE185D}{W_4} + \textcolor{#BE185D}{b_4}"></div></foreignObject>
  </g>
  <g data-key="d4">
    <line x1="840.0" y1="126" x2="781.0" y2="126" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="671.5" y="140.5" width="137" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\delta_4 = p - t"></div></foreignObject>
    <rect x="200" y="308" width="560" height="100" rx="16" class="eR dash" stroke-width="3"/>
  </g>
  <g data-key="g4">
    <line x1="667.0" y1="128" x2="667.0" y2="196" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="607" y="234.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\partial L / \partial \textcolor{#BE185D}{W_4}"></div></foreignObject>
    <foreignObject x="567" y="253.8" width="176" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(3)\top}\delta_4 \;\cdot\; 4 \times 3"></div></foreignObject>
  </g>
  <g data-key="d3">
    <line x1="700.0" y1="126" x2="611.0" y2="126" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="542" y="140.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\delta_{3}"></div></foreignObject>
    <rect x="214" y="316" width="430" height="84" rx="14" class="eR dash" stroke-width="3"/>
    <foreignObject x="539" y="137.8" width="120" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:13px;color:#C30B0A;font-weight:400" data-tex="\cdot\, \textcolor{#BE185D}{W_4}^{\top} \odot \sigma&#x27;"></div></foreignObject>
  </g>
  <g data-key="g3">
    <line x1="497.0" y1="128" x2="497.0" y2="196" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="437" y="234.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\partial L / \partial \textcolor{#0F766E}{W_3}"></div></foreignObject>
    <foreignObject x="397" y="253.8" width="176" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)\top}\delta_3 \;\cdot\; 5 \times 4"></div></foreignObject>
  </g>
  <g data-key="rest">
    <line x1="530.0" y1="126" x2="441.0" y2="126" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="372" y="140.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\delta_{2}"></div></foreignObject>
    <rect x="228" y="324" width="300" height="68" rx="12" class="eR dash" stroke-width="3"/>
    <foreignObject x="369" y="137.8" width="120" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:13px;color:#C30B0A;font-weight:400" data-tex="\cdot\, \textcolor{#0F766E}{W_3}^{\top} \odot \sigma&#x27;"></div></foreignObject>
    <line x1="360.0" y1="126" x2="271.0" y2="126" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="202" y="140.5" width="56" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\delta_{1}"></div></foreignObject>
    <rect x="242" y="332" width="170" height="52" rx="10" class="eR dash" stroke-width="3"/>
    <foreignObject x="199" y="137.8" width="120" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="justify-content:flex-end;font-size:13px;color:#C30B0A;font-weight:400" data-tex="\cdot\, \textcolor{#6D28D9}{W_2}^{\top} \odot \sigma&#x27;"></div></foreignObject>
    <line x1="327.0" y1="128" x2="327.0" y2="196" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="267" y="234.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\partial L / \partial \textcolor{#6D28D9}{W_2}"></div></foreignObject>
    <foreignObject x="227" y="253.8" width="176" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)\top}\delta_2 \;\cdot\; 4 \times 5"></div></foreignObject>
    <line x1="157.0" y1="128" x2="157.0" y2="196" class="eR" marker-end="url(#bw-aR)"/>
    <foreignObject x="97" y="234.5" width="96" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:700" data-tex="\partial L / \partial \textcolor{#C2410C}{W_1}"></div></foreignObject>
    <foreignObject x="71" y="253.8" width="148" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x^{\top}\delta_1 \;\cdot\; 3 \times 4"></div></foreignObject>
  </g>
  <g data-key="chain" data-only="1">
    <rect x="40" y="440" width="880" height="56" rx="6" class="br"/>
    <foreignObject x="60" y="444" width="840" height="52"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-lg svg-math-center" data-tex="\frac{\partial L}{\partial \textcolor{#C2410C}{W_1}} \ne \frac{\partial L}{\partial y}\cdot\frac{\partial y}{\partial \textcolor{#0F766E}{W_3}}\cdot\frac{\partial \mathbf h^{(3)}}{\partial \textcolor{#0F766E}{W_3}}\cdots"></div></foreignObject>
    <rect x="40" y="506" width="880" height="60" rx="6" class="bg"/>
    <foreignObject x="60" y="508" width="840" height="58"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-lg svg-math-center" data-tex="\frac{\partial L}{\partial \textcolor{#C2410C}{W_1}} = \frac{\partial L}{\partial y}\cdot\frac{\partial y}{\partial \mathbf h^{(3)}}\cdot\frac{\partial \mathbf h^{(3)}}{\partial \mathbf h^{(2)}}\cdot\frac{\partial \mathbf h^{(2)}}{\partial \mathbf h^{(1)}}\cdot\frac{\partial \mathbf h^{(1)}}{\partial \textcolor{#C2410C}{W_1}}"></div></foreignObject>
  </g>
  <g data-key="upd" data-only="1">
    <rect x="40" y="446" width="880" height="110" rx="6" class="bn"/>
    <foreignObject x="60" y="456" width="840" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-lg svg-math-center" data-tex="W_k \leftarrow W_k - \eta\,\frac{\partial L}{\partial W_k}"></div></foreignObject>
    <foreignObject x="84" y="510.5" width="792" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span>батчпен <span data-tex="\mathbf h^{\top}\delta"></span> барлық <span data-tex="B"></span> жолдың үлесін қосады: градиент пішіні <span data-tex="W"></span> пішінімен бірдей</span></div></foreignObject>
  </g>
  <text x="30" y="588" class="legend">көк: тура өту · түс: қабат нөмірі · қызыл: градиент пен loss · үзік сызық: ашылған қабықша</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fwd" data-focus="fwd">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Шығысты емес, loss-ты дифференциалдаймыз</h4>
      <p>Тура өту матрёшканы құрастырып, <span class="math-inline" data-tex="L = 1.2241"></span> мәнін берді. Желіні оқыту үшін <span class="math-inline" data-tex="L"></span> әр салмаққа байланысты қалай өзгеретінін білу керек, яғни барлық <span class="math-inline" data-tex="k"></span> үшін <span class="math-inline" data-tex="\partial L/\partial W_{k}"></span> табу керек. Дәл <span class="math-inline" data-tex="L"></span> дифференциалданады: <span class="math-inline" data-tex="y"></span> шығысының өзінде «дұрыс бағыт» жоқ, ол тек жауаппен салыстырғанда пайда болады.</p>
    </div>
    <div class="step-panel" data-on="fwd d4" data-focus="d4">
      <div class="step-kicker">2-қадам · градиент</div>
      <h4>Сыртқы қабықша: <span class="math-inline" data-tex="\delta_4 = p - t"></span></h4>
      <p>Ең сыртқы қабықшадан бастаймыз. <span class="math-inline" data-tex="k"></span>-қабаттың активацияға дейінгі жолы бойынша градиентті <span class="math-inline" data-tex="\delta_k = \partial L/\partial z_k"></span> деп белгілеймін. Кросс-энтропиямен бірге алынған softmax үшін формула қысқа: ықтималдықтардан дұрыс жауапты азайтамыз.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Орнына қоямыз</span>
            <div class="math-display worked-math" data-tex="p - t = [0.4207,\ 0.2940,\ 0.2853] - [0,\ 1,\ 0]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="\delta_4 = [0.4207,\ -0.7060,\ 0.2853]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> таңба бағаны қай жаққа жылжыту керегін айтады: medium бағасында −0.706 тұр, оны көтеру керек, ал high пен low бағаларын түсіру керек.</p>
      </div>
    </div>
    <div class="step-panel" data-on="fwd d4 g4" data-focus="g4">
      <div class="step-kicker">3-қадам · салмақтар</div>
      <h4><span class="math-inline" data-tex="\textcolor{#DB2777}{W_4}"></span> бойынша градиент: қабат кірісі оның <span class="math-inline" data-tex="\delta"></span> мәніне көбейтіледі</h4>
      <p><span class="math-inline" data-tex="\textcolor{#DB2777}{W_4}[i, j]"></span> салмағы <span class="math-inline" data-tex="h^{(3)}_i"></span> мәніне көбейтіліп, <span class="math-inline" data-tex="j"></span>-бағаға кірген. Сондықтан оның градиенті кірістен келген мән мен арт жақтан келген мәннің көбейтіндісіне тең. Бүкіл матрица үшін бұл сыртқы көбейтінді, пішіні <span class="math-inline" data-tex="\textcolor{#DB2777}{W_4}"></span> пішінімен бірдей.</p>
      <div class="math-display" data-tex="\frac{\partial L}{\partial \textcolor{#DB2777}{W_4}} = \mathbf h^{(3)\top}\,\delta_4 \quad [4\times 1]\cdot[1\times 3] = [4\times 3]"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · екінші жол</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Кіріс <span class="math-inline" data-tex="h^{(3)}_2"></span></span>
            <div class="math-display worked-math" data-tex="h^{(3)}_2 = 0"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Градиент жолы</span>
            <div class="math-display worked-math" data-tex="\frac{\partial L}{\partial \textcolor{#DB2777}{W_4}}[2,:] = [0,\ 0,\ 0]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> үшінші қабаттың екінші нейронын ReLU нөлге айналдырды. Ол алға ештеңе бермегендіктен, одан шығатын салмақтар loss-қа әсер етпеді, сондықтан олардың градиенті нөл.</p>
      </div>
    </div>
    <div class="step-panel" data-on="fwd d4 g4 d3" data-focus="d3">
      <div class="step-kicker">4-қадам · градиент</div>
      <h4>Қатені ішке қарай береміз</h4>
      <p>Келесі қабықшаны ашу үшін <span class="math-inline" data-tex="\delta_{3}"></span> керек. Қате сол салмақтар арқылы, бірақ транспонирленген түрде артқа жүреді, содан кейін ReLU туындысынан өтеді: <span class="math-inline" data-tex="z"></span> оң болған жерде 1, нейрон нөлге айналған жерде 0.</p>
      <div class="math-display" data-tex="\delta_3 = \big(\delta_4\, \textcolor{#DB2777}{W_4}^{\top}\big) \odot \sigma^{\prime}(z_3)"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span><span class="math-inline" data-tex="\sigma&#x27;"></span> маскасына дейін</span>
            <div class="math-display worked-math" data-tex="\delta_4 \textcolor{#DB2777}{W_4}^{\top} = [0.3801,\ -0.3515,\ -0.1006,\ 0.3395]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Маскадан кейін</span>
            <div class="math-display worked-math" data-tex="\delta_3 = [0.3801,\ 0,\ -0.1006,\ 0.3395]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> ReLU алға да, артқа да жолды жабады: −0.3515 сигналы нөлге айналған нейронға келіп, одан әрі өтпеді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="fwd d4 g4 d3 g3" data-focus="g3">
      <div class="step-kicker">5-қадам · салмақтар</div>
      <h4><span class="math-inline" data-tex="\textcolor{#0D9488}{W_3}"></span> бойынша градиент және өлі баған</h4>
      <p>Үлгі сол: қабат кірісі оның <span class="math-inline" data-tex="\delta"></span> мәніне көбейтіледі. Пішіні <span class="math-inline" data-tex="5 \times 4"></span>, <span class="math-inline" data-tex="\textcolor{#0D9488}{W_3}"></span> матрицасындағыдай.</p>
      <div class="math-display" data-tex="\frac{\partial L}{\partial \textcolor{#0D9488}{W_3}} = \mathbf h^{(2)\top}\,\delta_3 \quad [5\times 1]\cdot[1\times 4] = [5\times 4]"></div>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · градиенттің бірінші жолы</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span><span class="math-inline" data-tex="h^{(2)}_1 \cdot \delta_3"></span></span>
            <div class="math-display worked-math" data-tex="0.732\cdot[0.3801,\ 0,\ -0.1006,\ 0.3395]"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Нәтижесі</span>
            <div class="math-display worked-math" data-tex="[0.2782,\ 0,\ -0.0736,\ 0.2485]"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="\partial L/\partial \textcolor{#0D9488}{W_3}"></span> матрицасының бүкіл екінші бағаны нөлдерден тұрады. Бұл сол нөлге айналған нейронға кіретін салмақтар: осы пәтерде олар оқытылмайды.</p>
      </div>
    </div>
    <div class="step-panel" data-on="fwd d4 g4 d3 g3 rest" data-focus="rest">
      <div class="step-kicker">6-қадам · қайталау</div>
      <h4>Қалған қабықшаларды сол үлгімен есептейміз</h4>
      <p>Қалған екі қабықша сол екі формуламен есептеледі: <span class="math-inline" data-tex="\delta_2 = (\delta_3 \textcolor{#0D9488}{W_3}^{\top}) \odot \sigma&#x27;(z_2)"></span>, <span class="math-inline" data-tex="\delta_1 = (\delta_2 \textcolor{#8B5CF6}{W_2}^{\top}) \odot \sigma&#x27;(z_1)"></span>, ал әр қабаттың градиенті оның транспонирленген кірісін <span class="math-inline" data-tex="\delta"></span> мәніне көбейткенге тең.</p>
      <div class="worked-example">
        <div class="worked-label">Сандық мысал · сол пәтер</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Қате ішке қарай жүреді</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\delta_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="[0.1659,\ -0.2219,\ 0.1361,\ 0.1379,\ -0.1600]"></div>
            <div class="worked-trace-note">5 сан, 2-қабаттағыдай</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\delta_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="[0.1789,\ -0.1737,\ -0.0776,\ 0.1699]"></div>
            <div class="worked-trace-note">4 сан, 1-қабаттағыдай</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\partial L/\partial \textcolor{#EA580C}{W_1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="x^{\top}\delta_1,\ \text{1-жол} = [9.6603,\ -9.3778,\ -4.1927,\ 9.1763]"></div>
            <div class="worked-trace-note">2-жолдан 27 есе үлкен</div>
          </div>
        </div>
        <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="\partial L/\partial \textcolor{#EA580C}{W_1}"></span> матрицасының бірінші жолындағы сандар үлкен, өйткені <span class="math-inline" data-tex="x_1 = 54"></span> аудан. Салмақ бойынша градиент кіріске пропорционал, сондықтан оқыту алдында белгілерді бір масштабқа келтіреді.</p>
      </div>
    </div>
    <div class="step-panel" data-on="fwd d4 g4 d3 g3 rest chain" data-focus="chain">
      <div class="step-kicker">7-қадам · ереже</div>
      <h4>Тізбек көрші <span class="math-inline" data-tex="W"></span> емес, <span class="math-inline" data-tex="\mathbf h"></span> арқылы жүреді</h4>
      <p>Жиі кездесетін қате: тізбектік ережені салмақтан салмаққа жүргізу. Бірақ <span class="math-inline" data-tex="\textcolor{#0D9488}{W_3}"></span> мәні <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span>-ге тәуелді емес: қабаттар тек <span class="math-inline" data-tex="\mathbf h"></span> жолдары арқылы байланысқан. Дұрыс тізбек барлық қабықшадан сыртынан ішіне қарай өтіп, ең соңында ғана <span class="math-inline" data-tex="\textcolor{#EA580C}{W_1}"></span>-ге бұрылады.</p>
    </div>
    <div class="step-panel" data-on="fwd d4 g4 d3 g3 rest upd" data-focus="upd">
      <div class="step-kicker">8-қадам · оқыту</div>
      <h4>Градиенттік түсу қадамы және батч</h4>
      <p>Барлық <span class="math-inline" data-tex="\partial L/\partial W_{k}"></span> белгілі болған соң, әр салмақ <span class="math-inline" data-tex="\eta"></span> қадамымен градиентке қарсы жылжытылады. Батчта формулалар сол, тек <span class="math-inline" data-tex="\mathbf h"></span> мен <span class="math-inline" data-tex="\delta"></span> енді <span class="math-inline" data-tex="B"></span> жолы бар матрицаларға айналады: <span class="math-inline" data-tex="\mathbf h^{\top}\delta"></span> көбейтіндісі барлық объектінің үлесін өзі қосады.</p>
      <div class="math-display" data-tex="\frac{\partial L}{\partial W_k} = \mathbf H^{(k-1)\top}\,\Delta_k \quad [H_{k-1}\times B]\cdot[B\times H_k] = [H_{k-1}\times H_k]"></div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
  <strong>Байқаңыз:</strong> <span class="math-inline" data-tex="\partial L/\partial \textcolor{#EA580C}{W_1}"></span> матрицасының бірінші жолындағы үлкен сандар есептеу қатесі емес: аудан шаршы метрмен, ал бөлме саны данамен өлшенген. Белгілерді нормаламаса, бір салмақтарға қолайлы оқыту қадамы басқаларына тым үлкен болады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кері өту матрёшканы кері ретпен ашады. Әр қабықшада салмақтар бойынша градиент қабаттың транспонирленген кірісін оның <span class="math-inline" data-tex="\delta"></span> мәніне көбейткенге тең, ал <span class="math-inline" data-tex="\delta"></span> ішке қарай <span class="math-inline" data-tex="W^{\top}"></span> және активация туындысы арқылы беріледі.
</div>

<hr>

<h2 id="part-8">8-бөлім. Жатқа қалпына келтіре алу керек</h2>

<ol class="end-list">
  <li><strong>Объект жолмен жазылған:</strong> <span class="math-inline" data-tex="x \in \mathbb{R}^{1\times m}"></span>, желінің жауабы да жол, ұзындығы <span class="math-inline" data-tex="K"></span>, дұрыс жауап one-hot түрінде жазылады.</li>
  <li><strong>Қабат матрицамен сақталады:</strong> <span class="math-inline" data-tex="W"></span> пішіні «кіріс × нейрон»; жолда бір кірістен шығатынның бәрі, бағанда бір нейронға кіретіннің бәрі тұр.</li>
  <li><strong><span class="math-inline" data-tex="w^{(k)}_{ij}"></span> индекстері:</strong> <span class="math-inline" data-tex="k"></span>-қабат, <span class="math-inline" data-tex="i"></span>-кірістен <span class="math-inline" data-tex="j"></span>-нейронға.</li>
  <li><strong>Өлшемдер доминосы:</strong> <span class="math-inline" data-tex="[1\times m][m\times H_1][H_1\times H_2]\dots[H_3\times K] \to [1\times K]"></span>; <span class="math-inline" data-tex="W"></span> жолдарының саны алдыңғы қабаттағы нейрондар санына тең.</li>
  <li><strong>Бүкіл желіге бір жазба:</strong> не <span class="math-inline" data-tex="x W"></span>, не <span class="math-inline" data-tex="W x"></span>. Оларды араластырса, домино шашылып қалады.</li>
  <li><strong>Активациясыз</strong> кез келген қабаттар біреуіне жиналады: <span class="math-inline" data-tex="x\,\textcolor{#EA580C}{W_1} \textcolor{#8B5CF6}{W_2} \textcolor{#0D9488}{W_3} \textcolor{#DB2777}{W_4} = x\,W_{\text{eff}}"></span>.</li>
  <li><strong>Желі қабықшасы:</strong> <span class="math-inline" data-tex="\mathbf h^{(k)} = \sigma(\mathbf h^{(k-1)} W_k + b_k)"></span>, шығыста softmax пен кросс-энтропия.</li>
  <li><strong>Батч:</strong> <span class="math-inline" data-tex="X \in \mathbb{R}^{B\times m}"></span>, пішіндері <span class="math-inline" data-tex="B \times H_k"></span>, параметрлер <span class="math-inline" data-tex="B"></span>-ге тәуелді емес.</li>
  <li><strong>Кері өту:</strong> <span class="math-inline" data-tex="\delta_4 = p - t"></span>, <span class="math-inline" data-tex="\partial L/\partial W_k = \mathbf h^{(k-1)\top}\,\delta_k"></span>, <span class="math-inline" data-tex="\delta_{k-1} = (\delta_k W_k^{\top}) \odot \sigma&#x27;(z_{k-1})"></span>.</li>
  <li><strong>Тізбек <span class="math-inline" data-tex="\mathbf h"></span> арқылы жүреді:</strong> <span class="math-inline" data-tex="\partial L/\partial \textcolor{#EA580C}{W_1}"></span> көрші салмақтар арқылы емес, барлық <span class="math-inline" data-tex="\partial \mathbf h^{(k)}/\partial \mathbf h^{(k-1)}"></span> қабықшасы арқылы өтеді.</li>
</ol>

<p>
  Желі матрёшка сияқты бірінің ішіне бірі салынған бірдей <span class="math-inline" data-tex="\sigma(\cdot\, W + b)"></span> қабықшаларынан құралған. Тура өту оларды ішінен сыртына қарай салады, активация олардың бір қуыршаққа жабысып қалуына жол бермейді, ал кері өту оларды сыртынан ішіне қарай ашып, әр қабықшада оның салмақтарының градиентін қалдырады.
</p>

<p class="tiny">Мысалдардағы пәтер параметрлері, салмақтар мен ығысулар көрнекілік үшін алынған. Барлық сан NumPy скриптімен есептеліп, 4 таңбаға дейін дөңгелектелген; градиенттер ақырлы айырмалармен тексерілген.</p>
