<style>
  .rnn-svg text { font-family: Helvetica, Arial, sans-serif; }
  .rnn-svg .v-title { font-size: 19px; font-weight: 700; fill: #111; }
  .rnn-svg .v-small { font-size: 13px; fill: #5E5850; }
  .rnn-svg .v-tiny  { font-size: 12px; fill: #5E5850; }
  .rnn-svg .layer-name { font-size: 13px; font-weight: 700; fill: #111; }
  .rnn-svg .box-blue   { fill:#EAF2FA; stroke:#3576C0; stroke-width:2; }
  .rnn-svg .box-yellow { fill:#FFF8D9; stroke:#C29E08; stroke-width:2; }
  .rnn-svg .box-green  { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
  .rnn-svg .box-red    { fill:#FDECEC; stroke:#C30B0A; stroke-width:2; }
  .rnn-svg .edge-green { stroke:#73B222; stroke-width:2; fill:none; }
  .rnn-svg .edge-red   { stroke:#C30B0A; stroke-width:2; fill:none; }
  .rnn-svg .formula-bg { fill:#FAFAF8; stroke:#E4E1D7; stroke-width:1.5; }
  /* Портретная схема ролей выше остальных — держим её в разумной ширине. */
  .stage-figure #svgSaRoles { max-width: 430px; margin: 0 auto; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-figure .katex svg { height: inherit; min-width: 0; }
  #rnnUnrolledSvg .past .output-label .svg-math { color: #C9C2B8 !important; }
</style>


<p class="lead">Self-attention-ді идеялар тізбегі ретінде түсіну оңайырақ: алдымен RNN-нің тар өткелін көреміз, содан кейін контексті кәдімгі attention арқылы жинаймыз, тек содан соң әр сөзді сұранысқа айналдырамыз.</p>
<p>Бүкіл жолды бір мысалмен жүріп өтеміз: «Ол көрді итті бұл үйде» (сөз реті әдейі өзгертілген, әдетте «Ол бұл үйде итті көрді» дейміз). Жол бойында рекурренттік күй, салмақталған қосынды, query/key/value, скаляр көбейтінді бағалары, масштабтау, softmax, <span class="math-inline" data-tex="o_i"></span> шығысы және қорытынды матрицалық жазба кездеседі. Содан кейін үш токеннен тұратын қысқарақ мысалда forward пен backward-ты қолмен есептеп, градиентті сандық градиентпен салыстырамыз және код жазамыз.</p>
<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>кіріс <span class="math-inline" data-tex="x"></span> және query <span class="math-inline" data-tex="q"></span></span> <span><i style="background:#C29E08"></i>key <span class="math-inline" data-tex="k"></span>, баға және салмақ</span> <span><i style="background:#C30B0A"></i>value <span class="math-inline" data-tex="v"></span> және шығыс <span class="math-inline" data-tex="o"></span></span> <span><i style="background:#73B222"></i>контекст және RNN жасырын күйі</span> <span><i style="background:#D83BB9"></i>ағымдағы қадам немесе таңдалған элемент</span>
</div>
<div class="callout-blue"><strong>Интерактивтерді қалай қолдану керек:</strong> «← Артқа» және «Келесі →» батырмаларын басыңыз. Жолақ ағымдағы қадамды көрсетеді, ал self-attention схемаларында сөздер мен матрица элементтерін де басуға болады.</div>
<h2 id="part-1">1-бөлім. RNN тізбекті оқиды</h2><p>
  Рекуррентті желі тізбекті солдан оңға қарай өңдейді. <code>t</code> қадамында ол екі вектор алады: ағымдағы сөздің кірісі <span class="math-inline" data-tex="x_t"></span> және өзінің алдыңғы қадамдағы <strong>жасырын күйі</strong> <span class="math-inline" data-tex="h_{t-1}"></span>. Жаңа күйді олардан әрдайым бір функция есептейді:
</p><div class="math-display" data-tex="h_t = f(x_t,\, h_{t-1}) = \tanh\left(W_{xh}\,x_t + W_{hh}\,h_{t-1} + b\right), \qquad y_t = g(h_t)"></div><p>
  <span class="math-inline" data-tex="W_{xh}"></span> және <span class="math-inline" data-tex="W_{hh}"></span> матрицалары барлық қадамда бірдей. Желі екінші немесе бесінші сөзге бөлек салмақ ұстамайды: ол бір қабатты қайта-қайта қолданады, ал бұл қабаттың екінші кірісі бар, ол алдыңғы қадамдағы өз нәтижесі. Бастапқы күй <span class="math-inline" data-tex="h_0"></span> әдетте нөлге тең деп алынады.
</p><p>Тізбектің сөз артынан сөз қосылып қалай өсетінін көрейік.</p>

<div class="stage" id="stageRnnUnrolled" tabindex="0">
  <div class="stage-figure">
<svg id="rnnUnrolledSvg" viewBox="0 0 1100 570" role="img" aria-label="Төменде көк кіріс векторлары, ортада жасыл жасырын күйлер, жоғарыда қызыл шығыстар. Көрсеткілер ақпаратты төменнен жоғары және алдыңғы күйден келесі күйге жеткізеді.">
  <style>#rnnUnrolledSvg .past .output{opacity:.35}#rnnUnrolledSvg .past .output-link{stroke:#C9C2B8;marker-end:url(#grayArrow)}</style>
  <defs><marker id="rnnUnrolledSvg-redArrow" markerWidth="7" markerHeight="7" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#5E5850"/></marker><marker id="grayArrow" markerWidth="7" markerHeight="7" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C9C2B8"/></marker></defs>
  <g data-key="step0" data-only="1"><g class="time-step current" data-step="0">
<rect class="focus-ring" x="46" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>

<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g></g>
  <g data-key="step1" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step current" data-step="1">
<rect class="focus-ring" x="221" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g></g>
  <g data-key="step2" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step current" data-step="2">
<rect class="focus-ring" x="396" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g></g>
  <g data-key="step3" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g><g class="time-step current" data-step="3">
<rect class="focus-ring" x="571" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">бұл</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>
<line class="output-link" x1="595" y1="207" x2="595" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="580" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M580 67.5h30 M580 95h30 M580 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="622" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
</g></g>
  <g data-key="step4" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">бұл</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>
<line class="output-link" x1="595" y1="207" x2="595" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="580" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M580 67.5h30 M580 95h30 M580 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="622" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
</g><g class="time-step current" data-step="4">
<rect class="focus-ring" x="746" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">үйде</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>
<line class="output-link" x1="770" y1="207" x2="770" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="755" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M755 67.5h30 M755 95h30 M755 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="797" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{5}"></div></foreignObject></g>
</g></g>
  <g data-key="step5" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">бұл</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>
<line class="output-link" x1="595" y1="207" x2="595" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="580" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M580 67.5h30 M580 95h30 M580 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="622" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
</g><g class="time-step past" data-step="4">

<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">үйде</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>
<line class="output-link" x1="770" y1="207" x2="770" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="755" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M755 67.5h30 M755 95h30 M755 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="797" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{5}"></div></foreignObject></g>
</g><g class="time-step current" data-step="5">
<rect class="focus-ring" x="921" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="795" y1="270" x2="920" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="930" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M930 417.5h30 M930 445h30 M930 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{6}"></div></foreignObject><text x="945" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">&lt;eos&gt;</text></g>
<line class="input-link" x1="945" y1="382" x2="945" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="930" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M930 242.5h30 M930 270h30 M930 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{6}"></div></foreignObject></g>
<line class="output-link" x1="945" y1="207" x2="945" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="930" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M930 67.5h30 M930 95h30 M930 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="972" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{6}"></div></foreignObject></g>
</g></g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">1-қадам · «Ол»</div>
      <h4>1-қадам. «Ол»: <span class="math-inline" data-tex="x_{1}"></span> → <span class="math-inline" data-tex="h_{1}"></span></h4>
      <p>Бірінші кіріс «Ол» сөзінің векторы, <span class="math-inline" data-tex="x_{1}"></span>. Ол бастапқы <span class="math-inline" data-tex="h_0"></span> күйімен бірге <span class="math-inline" data-tex="h_{1}"></span> күйін құрайды. <span class="math-inline" data-tex="h_{1}"></span> күйінен <span class="math-inline" data-tex="y_{1}"></span> шығысын алуға болады. Бұл мысалда бастапқы күйді нөлге тең деп аламыз.</p>
      <div class="math-display" data-tex="h_{1} = f(x_{1}, h_{0}), \qquad h_{0} = 0"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">2-қадам · «көрді»</div>
      <h4>2-қадам. «көрді»: <span class="math-inline" data-tex="x_{2}"></span> → <span class="math-inline" data-tex="h_{2}"></span></h4>
      <p>«көрді» кірісі қосылады, <span class="math-inline" data-tex="x_{2}"></span>. Желі оны <span class="math-inline" data-tex="h_{1}"></span> күйімен біріктіріп, <span class="math-inline" data-tex="h_{2}"></span> күйін есептейді. Жаңа күй енді екі сөзге тәуелді: «Ол көрді».</p>
      <div class="math-display" data-tex="h_{2} = f(x_{2}, h_{1})"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">3-қадам · «итті»</div>
      <h4>3-қадам. «итті»: <span class="math-inline" data-tex="x_{3}"></span> → <span class="math-inline" data-tex="h_{3}"></span></h4>
      <p>«итті» кірісі қосылады, <span class="math-inline" data-tex="x_{3}"></span>. <span class="math-inline" data-tex="h_{3}"></span> күйінде ағымдағы кіріс пен алдыңғы сөздер туралы <span class="math-inline" data-tex="h_{2}"></span> арқылы келген ақпарат бірігеді. Тізбек солдан оңға қарай өседі.</p>
      <div class="math-display" data-tex="h_{3} = f(x_{3}, h_{2})"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">4-қадам · «бұл»</div>
      <h4>4-қадам. «бұл»: <span class="math-inline" data-tex="x_{4}"></span> → <span class="math-inline" data-tex="h_{4}"></span></h4>
      <p>Келесі кіріс «бұл», <span class="math-inline" data-tex="x_{4}"></span>. <span class="math-inline" data-tex="h_{4}"></span> күйін есептеу үшін <span class="math-inline" data-tex="x_{4}"></span> және бұрын алынған <span class="math-inline" data-tex="h_{3}"></span> керек. Сөйлемнің оқылған бөлігі туралы ақпарат әрі қарай жасырын күй арқылы беріледі.</p>
      <div class="math-display" data-tex="h_{4} = f(x_{4}, h_{3})"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">5-қадам · «үйде»</div>
      <h4>5-қадам. «үйде»: <span class="math-inline" data-tex="x_{5}"></span> → <span class="math-inline" data-tex="h_{5}"></span></h4>
      <p>«үйде» қосылады, <span class="math-inline" data-tex="x_{5}"></span>. <span class="math-inline" data-tex="h_{5}"></span> күйі ағымдағы сөзге және оған дейінгі бүкіл есептеу тізбегіне тәуелді. Әр қадамда салмақтары ортақ бір ғана функция қолданылады.</p>
      <div class="math-display" data-tex="h_{5} = f(x_{5}, h_{4})"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">6-қадам · тізбектің соңы</div>
      <h4>6-қадам. «&lt;eos&gt;»: <span class="math-inline" data-tex="x_{6}"></span> → <span class="math-inline" data-tex="h_{6}"></span></h4>
      <p>Соңғы кіріс &lt;eos&gt;, тізбектің соңын білдіретін белгі. <span class="math-inline" data-tex="h_{6}"></span> күйі мен <span class="math-inline" data-tex="y_{6}"></span> шығысын аламыз. Бүкіл тізбек құрылды: әр жаңа күй ағымдағы кіріс пен алдыңғы күйден есептелді.</p>
      <div class="math-display" data-tex="h_{6} = f(x_{6}, h_{5})"></div>
    </div>
  </div>
</div>

<p class="stage-hint">Алты қадам алты токенге сәйкес келеді. Өткен шығыстар солғын көрсетілген: әр қадамда тек ағымдағы баған маңызды.</p><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> RNN сөйлемнің оқылған бөлігі туралы білетінінің бәрі бір <span class="math-inline" data-tex="h_t"></span> векторында сақталады. «Ол» туралы ақпарат соңғы <span class="math-inline" data-tex="h_6"></span> күйіне осы вектордың бес рет қатарынан қайта есептелуі арқылы ғана жетеді.
</div><hr/><h2 id="part-2">2-бөлім. Соңындағы жалғыз шығыс және тар өткел</h2><p>
  Көп есепте бүкіл тізбекке бір жауап керек: пікірдің тональдігі, сөйлемнің класы, ал классикалық seq2seq аудармашысында декодер аударманы бастайтын вектор. Мұндайда аралық шығыстар есептелмейді, тек соңғы күй алынады:
</p><div class="math-display" data-tex="y = g(h_6), \qquad h_6 = f\bigl(x_6,\, f(x_5,\, f(x_4,\, \dots))\bigr)"></div>

<div class="stage" id="stageRnnFinal" tabindex="0">
  <div class="stage-figure">
<svg id="rnnFinalSvg" viewBox="0 0 1100 570" role="img" aria-label="Төменде көк кіріс векторлары, ортада жасыл жасырын күйлер, жоғарыдағы жалғыз қызыл шығыс тек соңғы қадамда пайда болады. Көрсеткілер ақпаратты төменнен жоғары және алдыңғы күйден келесі күйге жеткізеді.">
  <defs><marker id="rnnFinalSvg-redArrow" markerWidth="7" markerHeight="7" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#5E5850"/></marker></defs>
  <g data-key="step0" data-only="1"><g class="time-step current" data-step="0">
<rect class="focus-ring" x="46" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>

<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g></g>
  <g data-key="step1" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step current" data-step="1">
<rect class="focus-ring" x="221" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g></g>
  <g data-key="step2" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step current" data-step="2">
<rect class="focus-ring" x="396" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g></g>
  <g data-key="step3" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g><g class="time-step current" data-step="3">
<rect class="focus-ring" x="571" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">бұл</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>

</g></g>
  <g data-key="step4" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">бұл</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>

</g><g class="time-step current" data-step="4">
<rect class="focus-ring" x="746" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">үйде</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>

</g></g>
  <g data-key="step5" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">Ол</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">көрді</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">итті</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">бұл</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>

</g><g class="time-step past" data-step="4">

<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">үйде</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>

</g><g class="time-step current" data-step="5">
<rect class="focus-ring" x="921" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="795" y1="270" x2="920" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="930" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M930 417.5h30 M930 445h30 M930 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{6}"></div></foreignObject><text x="945" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">&lt;eos&gt;</text></g>
<line class="input-link" x1="945" y1="382" x2="945" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="930" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M930 242.5h30 M930 270h30 M930 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{6}"></div></foreignObject></g>
<line class="output-link" x1="945" y1="207" x2="945" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="930" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M930 67.5h30 M930 95h30 M930 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="972" y="73.16" width="50" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject></g>
</g></g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">1-қадам · «Ол»</div>
      <h4>1-қадам. «Ол»: <span class="math-inline" data-tex="x_{1}"></span> → <span class="math-inline" data-tex="h_{1}"></span></h4>
      <p>Бірінші кіріс «Ол» сөзінің векторы, <span class="math-inline" data-tex="x_{1}"></span>. Ол бастапқы күймен бірге <span class="math-inline" data-tex="h_{1}"></span> күйін құрайды. Мұнда бастапқы күй нөлге тең. Шығыс әзірге есептелмейді: <span class="math-inline" data-tex="h_{1}"></span> келесі қадамға беріледі.</p>
      <div class="math-display" data-tex="h_{1} = f(x_{1}, h_{0}), \qquad h_{0} = 0"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">2-қадам · «көрді»</div>
      <h4>2-қадам. «көрді»: <span class="math-inline" data-tex="x_{2}"></span> → <span class="math-inline" data-tex="h_{2}"></span></h4>
      <p>«көрді» кірісі қосылады, <span class="math-inline" data-tex="x_{2}"></span>. Желі оны <span class="math-inline" data-tex="h_{1}"></span> күйімен біріктіріп, <span class="math-inline" data-tex="h_{2}"></span> күйін есептейді. Бұл аралық күй енді екі сөзге тәуелді: «Ол көрді». Ол әрі қарай беріледі, бұл қадамда бөлек шығыс жоқ.</p>
      <div class="math-display" data-tex="h_{2} = f(x_{2}, h_{1})"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">3-қадам · «итті»</div>
      <h4>3-қадам. «итті»: <span class="math-inline" data-tex="x_{3}"></span> → <span class="math-inline" data-tex="h_{3}"></span></h4>
      <p>«итті» кірісі қосылады, <span class="math-inline" data-tex="x_{3}"></span>. <span class="math-inline" data-tex="h_{3}"></span> күйінде ағымдағы кіріс пен алдыңғы сөздер туралы <span class="math-inline" data-tex="h_{2}"></span> арқылы келген ақпарат бірігеді. Жасырын күйді жаңарта береміз; қорытынды шығыс соңында пайда болады.</p>
      <div class="math-display" data-tex="h_{3} = f(x_{3}, h_{2})"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">4-қадам · «бұл»</div>
      <h4>4-қадам. «бұл»: <span class="math-inline" data-tex="x_{4}"></span> → <span class="math-inline" data-tex="h_{4}"></span></h4>
      <p>Келесі кіріс «бұл», <span class="math-inline" data-tex="x_{4}"></span>. <span class="math-inline" data-tex="x_{4}"></span> мен <span class="math-inline" data-tex="h_{3}"></span> бойынша <span class="math-inline" data-tex="h_{4}"></span> есептеледі. Сөйлемнің оқылған бөлігі туралы ақпарат келесі қадамға беріледі. Аралық шығыс құрылмайды.</p>
      <div class="math-display" data-tex="h_{4} = f(x_{4}, h_{3})"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">5-қадам · «үйде»</div>
      <h4>5-қадам. «үйде»: <span class="math-inline" data-tex="x_{5}"></span> → <span class="math-inline" data-tex="h_{5}"></span></h4>
      <p>«үйде» қосылады, <span class="math-inline" data-tex="x_{5}"></span>. <span class="math-inline" data-tex="h_{5}"></span> күйі ағымдағы сөзге және оған дейінгі бүкіл есептеу тізбегіне тәуелді. Тізбектің соңын білдіретін белгіні өңдеу ғана қалды, шығыс әлі есептелмейді.</p>
      <div class="math-display" data-tex="h_{5} = f(x_{5}, h_{4})"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">6-қадам · жалғыз шығыс</div>
      <h4>6-қадам. Тізбектің соңы → жалғыз шығыс <span class="math-inline" data-tex="y"></span></h4>
      <p>Соңғы кіріс &lt;eos&gt;, тізбектің соңын білдіретін белгі. Алдымен <span class="math-inline" data-tex="h_{6}"></span> күйін аламыз, содан кейін одан бүкіл тізбекке ортақ жалғыз <span class="math-inline" data-tex="y"></span> шығысын есептейміз. Бұл RNN-нің «көп кіріс → бір шығыс» нұсқасы: аралық күйлер ақпаратты әрі қарай жеткізіп отырды, ал шығыс тек соңында құрылады.</p>
      <div class="math-display" data-tex="h_{6} = f(x_{6}, h_{5}) \;\to\; y = g(h_{6})"></div>
    </div>
  </div>
</div>

<p class="stage-hint">Қызыл шығыс тек алтыншы қадамда, &lt;eos&gt; белгісінен кейін пайда болады.</p><div class="callout-red">
<strong>Қай жерде бұзылады:</strong> <span class="math-inline" data-tex="h_6"></span> векторының өлшемі сөйлемнің ұзындығына тәуелді емес. Алты сөз де, алпыс сөз де өлшемі бірдей бір векторға сығылады. Оның үстіне бірінші сөздің сигналы <span class="math-inline" data-tex="f"></span> функциясының барлық қолданысынан қатарынан өтеді; оқыту кезінде градиент сол жолмен кері жүріп, жолда өшеді. Мұндай желі ұзақ тәуелділіктерді нашар үйренеді.
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> сөйлемде қанша сөз болса да, RNN оқығанының бәрін өлшемі тұрақты бір ғана <span class="math-inline" data-tex="h_6"></span> векторы арқылы әрі қарай береді.
</div><hr/><h2 id="part-3">3-бөлім. Attention: барлық кірістен жиналған контекст</h2><p>
  Зейіннің идеясы: аралық көріністерді тастамау. Бізде алты позицияның бәрінің векторлары бар делік: <span class="math-inline" data-tex="v_1, \dots, v_6"></span>. Attention қосылған RNN-де бұл әр қадамның hidden state векторлары. Жалғыз соңғы вектордың орнына олардың <strong>салмақталған қосындысын</strong> аламыз. Салмақ позицияның ағымдағы сұраныс үшін қаншалықты маңызды екенін көрсетеді:
</p><div class="math-display" data-tex="c = \sum_{i=1}^{6} a_i\, v_i, \qquad a_i \ge 0, \quad \sum_{i=1}^{6} a_i = 1"></div><p>
  Мұндай вектор <strong>контекст</strong> деп аталады. Әр салмақ өз векторының барлық компонентін көбейтеді, сондықтан <span class="math-inline" data-tex="c"></span> өлшемі әр <span class="math-inline" data-tex="v_i"></span> өлшеміне тең. Салмақтар теріс емес және қосындысы 1 болғандықтан, контекст берілген пропорциямен алынған кірістердің қоспасы болады.
</p><div class="callout-blue">
<strong>Бұл тар өткелді неге жояды:</strong> кез келген кірістен контекске дейінгі жол енді бес қайта есептеу емес, бір көбейту мен бір қосу. Ал сұраныс үшін бірінші сөз маңызды болса, оған үлкен салмақ беру жеткілікті: оны бүкіл тізбек арқылы сүйреудің қажеті жоқ.
</div><p>Контекстің үлес артынан үлес қосылып қалай жиналатынын көрейік.</p>

<div class="stage" id="stageRnnAttn" tabindex="0">
  <div class="stage-figure">
<svg id="rnnAttnSvg" viewBox="0 0 1120 600" role="img" aria-label="Төменде алты көк вектор. Олардың салмақталған үлестері кезекпен оң жақтағы ортақ жасыл контекст векторына бағытталады. Барлық үлес қосылғаннан кейін контекст шығысты есептеуге қолданылады.">
  <defs><marker id="blackArrow" markerWidth="6" markerHeight="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"/></marker><marker id="rnnAttnSvg-redArrow" markerWidth="6" markerHeight="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C29E08"/></marker></defs>
  <g data-key="step0" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">Бір контекст, бірнеше дереккөз</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Кірістер <span data-tex="v_i"></span>: сөздердің көріністері.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">Attention қосылған RNN-де бұл hidden states.</text><path class="contribution active-link" data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#C29E08" stroke-width="2.2" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source current-source" data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">Ол</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g><g class="source " data-index="1" opacity="0.3"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">көрді</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g><g class="source " data-index="2" opacity="0.3"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">итті</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g><g class="source " data-index="3" opacity="0.3"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">бұл</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">үйде</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Қосынды <span data-tex="c^{(1)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Үлестер: 1 / 6</text><text x="937" y="331" font-size="16" fill="#5E5850">жиналды</text></g></g>
  <g data-key="step1" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">Бір контекст, бірнеше дереккөз</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Кірістер <span data-tex="v_i"></span>: сөздердің көріністері.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">Attention қосылған RNN-де бұл hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#C29E08" stroke-width="2.8" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">Ол</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g><g class="source current-source" data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">көрді</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g><g class="source " data-index="2" opacity="0.3"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">итті</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g><g class="source " data-index="3" opacity="0.3"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">бұл</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">үйде</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Қосынды <span data-tex="c^{(2)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Үлестер: 2 / 6</text><text x="937" y="331" font-size="16" fill="#5E5850">жиналды</text></g></g>
  <g data-key="step2" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">Бір контекст, бірнеше дереккөз</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Кірістер <span data-tex="v_i"></span>: сөздердің көріністері.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">Attention қосылған RNN-де бұл hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#C29E08" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">Ол</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">көрді</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g><g class="source current-source" data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">итті</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g><g class="source " data-index="3" opacity="0.3"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">бұл</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">үйде</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Қосынды <span data-tex="c^{(3)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Үлестер: 3 / 6</text><text x="937" y="331" font-size="16" fill="#5E5850">жиналды</text></g></g>
  <g data-key="step3" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">Бір контекст, бірнеше дереккөз</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Кірістер <span data-tex="v_i"></span>: сөздердің көріністері.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">Attention қосылған RNN-де бұл hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#111" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="3" d="M580 412 C580 299 754 290 885 290" fill="none" stroke="#C29E08" stroke-width="1.9000000000000001" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">Ол</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">көрді</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g><g class="source " data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">итті</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g><g class="source current-source" data-index="3" opacity="1"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">бұл</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">үйде</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Қосынды <span data-tex="c^{(4)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Үлестер: 4 / 6</text><text x="937" y="331" font-size="16" fill="#5E5850">жиналды</text></g></g>
  <g data-key="step4" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">Бір контекст, бірнеше дереккөз</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Кірістер <span data-tex="v_i"></span>: сөздердің көріністері.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">Attention қосылған RNN-де бұл hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#111" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="3" d="M580 412 C580 299 754 290 885 290" fill="none" stroke="#111" stroke-width="1.9000000000000001" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="4" d="M745 412 C745 292 792 290 885 290" fill="none" stroke="#C29E08" stroke-width="2.2" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">Ол</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">көрді</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g><g class="source " data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">итті</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g><g class="source " data-index="3" opacity="1"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">бұл</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g><g class="source current-source" data-index="4" opacity="1"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">үйде</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Қосынды <span data-tex="c^{(5)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Үлестер: 5 / 6</text><text x="937" y="331" font-size="16" fill="#5E5850">жиналды</text></g></g>
  <g data-key="step5" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">Бір контекст, бірнеше дереккөз</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Кірістер <span data-tex="v_i"></span>: сөздердің көріністері.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">Attention қосылған RNN-де бұл hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#111" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="3" d="M580 412 C580 299 754 290 885 290" fill="none" stroke="#111" stroke-width="1.9000000000000001" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="4" d="M745 412 C745 292 792 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="5" d="M910 412 C910 395 910 374 910 356" fill="none" stroke="#C29E08" stroke-width="1.6" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">Ол</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“he/she”</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">көрді</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“saw”</text></g><g class="source " data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">итті</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“dog”</text></g><g class="source " data-index="3" opacity="1"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">бұл</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“this”</text></g><g class="source " data-index="4" opacity="1"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">үйде</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">“house”</text></g><g class="source current-source" data-index="5" opacity="1"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="153" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Контекст <span data-tex="c"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Барлық 6 үлес</text><text x="937" y="331" font-size="16" fill="#5E5850">жиналды</text></g><g class="final-output" id="finalOutput"><line x1="910" y1="222" x2="910" y2="163" stroke="#111" stroke-width="2" marker-end="url(#blackArrow)"/><rect x="895" y="40" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 67.5h30 M895 95h30 M895 122.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="71.8" width="52" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject></g></g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">1-қадам · «Ол» үлесі</div>
      <h4>1-қадам. «Ол» үлесін қосамыз</h4>
      <p>«Ол» векторынан бастаймыз: <span class="math-inline" data-tex="v_{1}"></span> векторын 0,15 салмағына көбейтіп, нәтижені қосындыға саламыз. Бұл болашақ контекске қосылған бірінші үлес. Қалған кірістер дайын тұр, бірақ олардың үлестері әлі қосылған жоқ.</p>
      <div class="math-display" data-tex="c^{(1)} = 0{,}15 \cdot v_{1}"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">2-қадам · «көрді» үлесі</div>
      <h4>2-қадам. «көрді» үлесін қосамыз</h4>
      <p>«көрді» векторы 0,25-ке көбейтіледі. Оның үлесі «Ол» сөзінің жиналған үлесіне қосылады. Екі вектор да бір ортақ қосындыға кіреді.</p>
      <div class="math-display" data-tex="c^{(2)} = 0{,}15 \cdot v_{1} + 0{,}25 \cdot v_{2}"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">3-қадам · «итті» үлесі</div>
      <h4>3-қадам. «итті» үлесін қосамыз</h4>
      <p><span class="math-inline" data-tex="0{,}30 \cdot v_{3}"></span> қосамыз, бұл «итті» сөзінің үлесі. Осы оқу мысалында оның салмағы ең үлкен. Әр салмақ өз векторының барлық компонентін көбейтеді.</p>
      <div class="math-display" data-tex="c^{(3)} = 0{,}15 \cdot v_{1} + 0{,}25 \cdot v_{2} + 0{,}30 \cdot v_{3}"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">4-қадам · «бұл» үлесі</div>
      <h4>4-қадам. «бұл» үлесін қосамыз</h4>
      <p>Енді «бұл» сөзі үшін <span class="math-inline" data-tex="0{,}10 \cdot v_{4}"></span> қосамыз. Төрт вектордың ішінара салмақталған қосындысы шығады. Әр қадамда сәйкес компоненттерді қосамыз.</p>
      <div class="math-display" data-tex="c^{(4)} = 0{,}15 \cdot v_{1} + 0{,}25 \cdot v_{2} + 0{,}30 \cdot v_{3} + 0{,}10 \cdot v_{4}"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">5-қадам · «үйде» үлесі</div>
      <h4>5-қадам. «үйде» үлесін қосамыз</h4>
      <p>«үйде» сөзі үшін <span class="math-inline" data-tex="0{,}15 \cdot v_{5}"></span> қосамыз. Алдыңғы сөздердің үлестері қосындыда қалады. Контекстің өлшемі әр кіріс <span class="math-inline" data-tex="v_i"></span> векторының өлшеміне тең.</p>
      <div class="math-display" data-tex="c^{(5)} = 0{,}15 \cdot v_{1} + 0{,}25 \cdot v_{2} + 0{,}30 \cdot v_{3} + 0{,}10 \cdot v_{4} + 0{,}15 \cdot v_{5}"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">6-қадам · контекст жиналды</div>
      <h4>6-қадам. Контекст жиналды</h4>
      <p>Соңғы үлесті қосамыз: &lt;eos&gt; үшін <span class="math-inline" data-tex="0{,}05 \cdot v_{6}"></span>. Барлық алты вектордың салмақталған қосындысы, яғни <span class="math-inline" data-tex="c"></span> контексі шықты. Ол шығысты есептеуге қолданылады. Көрнекі болуы үшін үлестер мұнда кезекпен көрсетілген; қосуды параллель орындауға болады.</p>
      <div class="math-display" data-tex="c = 0{,}15 \cdot v_{1} + 0{,}25 \cdot v_{2} + 0{,}30 \cdot v_{3} + 0{,}10 \cdot v_{4} + 0{,}15 \cdot v_{5} + 0{,}05 \cdot v_{6}"></div>
    </div>
  </div>
</div>

<p class="stage-hint">Көрсеткінің жуандығы салмаққа сәйкес келеді. Үлестер кезекпен көрсетілген, бірақ модельде қосынды бір операциямен есептеледі.</p><p>
  Схема векторларды шартты түрде көрсетеді. Енді сандарды қояйық: <span class="math-inline" data-tex="v_i"></span> үшін ұзындығы 4 болатын оқу векторларын (кейін дәл осы сандар value болады) және интерактивтегі салмақтарды аламыз.
</p><table class="shape-table">
<tr><th>Позиция</th><th>Сөз</th><th><span class="math-inline" data-tex="v_i"></span></th><th><span class="math-inline" data-tex="a_i"></span></th><th><span class="math-inline" data-tex="a_i\, v_i"></span></th></tr>
<tr><td>1</td><td>Ол</td><td>(1, 0, 0, 1)</td><td>0,15</td><td>(0,15; 0; 0; 0,15)</td></tr>
<tr><td>2</td><td>көрді</td><td>(0, 2, 0, 0)</td><td>0,25</td><td>(0; 0,50; 0; 0)</td></tr>
<tr><td>3</td><td>итті</td><td>(0, 0, 2, 1)</td><td>0,30</td><td>(0; 0; 0,60; 0,30)</td></tr>
<tr><td>4</td><td>бұл</td><td>(1, 0, 1, 0)</td><td>0,10</td><td>(0,10; 0; 0,10; 0)</td></tr>
<tr><td>5</td><td>үйде</td><td>(0, 1, 1, 2)</td><td>0,15</td><td>(0; 0,15; 0,15; 0,30)</td></tr>
<tr><td>6</td><td>&lt;eos&gt;</td><td>(0, 0, 0, 1)</td><td>0,05</td><td>(0; 0; 0; 0,05)</td></tr>
</table><div class="callout-yellow">
<strong>Интерактив туралы ескерту:</strong> мұндағы салмақтар тіркелген бір сұраныс үшін алдын ала берілген. Схема тек қосындының жиналуын көрсетеді. Модель салмақтарды өзі қалай есептейтінін әрі қарай, self-attention-ге барар жолда талдаймыз.
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> attention «соңғы күйді» барлық күйдің салмақталған қосындысымен алмастырады: <span class="math-inline" data-tex="c = \sum_i a_i v_i"></span>. Салмақтар теріс емес, қосындысы 1, ал контекстің өлшемі кірістердің өлшеміне тең.
</div><hr/><h2 id="part-4">4-бөлім. Зейін салмақтары қайдан шығады</h2><p>
  Салмақтарды кім беретінін анықтау қалды. Олар векторлардың өзінен есептеледі. <strong>Сұраныс</strong> деген контекст кімге керек болса, соның векторы (аудармашыда бұл декодердің ағымдағы күйі). Сұраныс баға функциясы арқылы әр <span class="math-inline" data-tex="v_i"></span> векторымен салыстырылады, ал softmax бағаларды үлестірімге айналдырады:
</p><div class="math-display" data-tex="a_i = \operatorname{softmax}_i\bigl(\operatorname{score}(q,\, v_i)\bigr) = \frac{\exp\bigl(\operatorname{score}(q, v_i)\bigr)}{\sum_{j}\exp\bigl(\operatorname{score}(q, v_j)\bigr)}"></div><p>
  Softmax салмақтарға біз талап еткен қасиеттерді береді: экспонента оларды оң етеді, ал қосындыға бөлгенде олардың қосындысы 1 болады.
</p><table class="shape-table">
<tr><th></th><th>RNN, бір шығыс</th><th>RNN + attention</th><th>Self-attention</th></tr>
<tr><td>Шығыс нені көреді</td><td>тек <span class="math-inline" data-tex="h_6"></span></td><td>барлық <span class="math-inline" data-tex="h_1, \dots, h_6"></span></td><td>барлық позицияны</td></tr>
<tr><td>Бірінші сөзден шығысқа дейінгі жол</td><td>f-ті 5 рет қайта есептеу</td><td>1 салмақталған қосынды</td><td>1 салмақталған қосынды</td></tr>
<tr><td>Сұранысты кім береді</td><td>—</td><td>декодер</td><td>әр сөздің өзі</td></tr>
<tr><td>Рекурренттілік керек пе</td><td>иә</td><td>иә, <span class="math-inline" data-tex="h_i"></span> үшін</td><td>жоқ</td></tr>
</table><p>
  Соңғы баған келесі қадамды көрсетеді. Егер рекурренттілікті толық алып тастап, сөйлемнің <em>әр</em> сөзіне қалғандарына сұраныс болуға рұқсат берсек, <strong>self-attention</strong> шығады: әр позицияның өз контексі болады және олардың бәрін параллель есептеуге болады.
</p><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> attention салмақтары параметр ретінде сақталмайды, олар есептеледі: бұл сұраныс пен әр вектордың ұқсастық бағаларынан алынған softmax.
</div><hr/><h2 id="part-5">5-бөлім. Self-attention: әр сөздің өз шығысы бар</h2><p>
  Attention қосылған RNN-де сұраныс біреу болатын: декодердің күйі. <strong>Self-attention</strong>-де тізбектің әр позициясы кезекпен сұранысқа айналады. <code>i</code> позициясы үшін өз контексі жиналады, ол <strong>шығыс вектор</strong> <span class="math-inline" data-tex="o_i"></span> деп аталады:
</p><div class="math-display" data-tex="o_i = \sum_{j=1}^{6} a_{ij}\, v_j, \qquad i = 1, \dots, 6"></div><p>
  Алты кірістен алты шығыс алынады. Әр <span class="math-inline" data-tex="o_i"></span> өз сөзіне тиесілі, бірақ бүкіл сөйлемнің ақпаратынан жиналған: бұл сөздің жаңа, «контекстік» көрінісі.
</p>

<div class="stage" id="stageSaOutputs" tabindex="0">
  <div class="stage-figure">
<svg id="saOutputsSvg" viewBox="0 0 1080 500" role="img" aria-label="Жоғарыда алты кіріс вектор. Олардың астында сөздер және таңдалған позицияға баратын үзік сызықтар. Одан төмен көрсеткі оның жаңа шығыс векторына апарады. Келесі қадамда басқа сөз таңдалады.">
  <defs><marker id="arrow" markerWidth="6" markerHeight="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"/></marker></defs>
  <g data-key="step0" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">Ол</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">көрді</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">итті</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">бұл</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">үйде</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="90" y2="274"/></g><g><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="90" y="307" font-size="24">Ол</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">көрді</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">итті</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">бұл</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">үйде</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(90 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(90 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{1}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step1" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">Ол</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">көрді</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">итті</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">бұл</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">үйде</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="270" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">Ол</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="270" y="307" font-size="24">көрді</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">итті</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">бұл</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">үйде</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(270 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(270 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{2}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step2" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">Ол</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">көрді</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">итті</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">бұл</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">үйде</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="450" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">Ол</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">көрді</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="450" y="307" font-size="24">итті</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">бұл</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">үйде</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(450 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(450 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{3}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step3" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">Ол</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">көрді</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">итті</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">бұл</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">үйде</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="630" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">Ол</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">көрді</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">итті</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="630" y="307" font-size="24">бұл</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">үйде</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(630 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(630 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{4}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step4" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">Ол</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">көрді</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">итті</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">бұл</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">үйде</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="810" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">Ол</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">көрді</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">итті</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">бұл</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="810" y="307" font-size="24">үйде</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(810 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(810 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{5}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step5" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">Ол</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">көрді</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">итті</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">бұл</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">үйде</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="990" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">Ол</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">көрді</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">итті</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">бұл</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">үйде</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(990 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(990 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{6}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
</svg>
  </div>

  <div class="word-row" role="group" aria-label="Шығысы жиналатын сөзді таңдаңыз">
    <button type="button" data-goto="0" aria-pressed="true">Ол</button>
    <button type="button" data-goto="1" aria-pressed="false">көрді</button>
    <button type="button" data-goto="2" aria-pressed="false">итті</button>
    <button type="button" data-goto="3" aria-pressed="false">бұл</button>
    <button type="button" data-goto="4" aria-pressed="false">үйде</button>
    <button type="button" data-goto="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">1-қадам · «Ол» шығысы</div>
      <h4>1-қадам. «Ол» → <span class="math-inline" data-tex="o_{1}"></span></h4>
      <p>«Ол» сөзін таңдаймыз. Осы позицияның query векторы барлық алты кірістің key векторларымен салыстырылады. Шыққан салмақтар value векторларының қосындысын, яғни <span class="math-inline" data-tex="o_{1}"></span> шығыс векторын анықтайды: бұл «Ол» сөзінің контексті ескеретін жаңа көрінісі.</p>
      <div class="math-display" data-tex="o_{1} = \sum_j a_{1j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">2-қадам · «көрді» шығысы</div>
      <h4>2-қадам. «көрді» → <span class="math-inline" data-tex="o_{2}"></span></h4>
      <p>Енді «көрді» сөзі таңдалды. Кіріс векторлар сол күйінде, бірақ query басқа. Attention осы позиция үшін өз салмақтарын алып, оның <span class="math-inline" data-tex="o_{2}"></span> шығыс векторын құрайды.</p>
      <div class="math-display" data-tex="o_{2} = \sum_j a_{2j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">3-қадам · «итті» шығысы</div>
      <h4>3-қадам. «итті» → <span class="math-inline" data-tex="o_{3}"></span></h4>
      <p>«итті» үшін дәл сол есепті қайталаймыз: сөздің өзін қоса, барлық кіріс позицияға қараймыз. <span class="math-inline" data-tex="o_{3}"></span> нәтижесі бүкіл тізбектің ақпаратын пайдаланса да, «итті» сөзіне тиесілі.</p>
      <div class="math-display" data-tex="o_{3} = \sum_j a_{3j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">4-қадам · «бұл» шығысы</div>
      <h4>4-қадам. «бұл» → <span class="math-inline" data-tex="o_{4}"></span></h4>
      <p>«бұл» сөзі де бөлек <span class="math-inline" data-tex="o_{4}"></span> шығысын алады. Үзік сызықтар қолжетімді байланыстарды көрсетеді. Сызықтардың бірдей болуы салмақтардың тең екенін білдірмейді: салмақтар ағымдағы query үшін есептеледі.</p>
      <div class="math-display" data-tex="o_{4} = \sum_j a_{4j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">5-қадам · «үйде» шығысы</div>
      <h4>5-қадам. «үйде» → <span class="math-inline" data-tex="o_{5}"></span></h4>
      <p>«үйде» сөзін таңдап, <span class="math-inline" data-tex="o_{5}"></span> векторын аламыз. Әр шығыс өз позициясына тиесілі. Self-attention кіріс көріністер тізбегін контексті ескеретін көріністер тізбегіне айналдырады.</p>
      <div class="math-display" data-tex="o_{5} = \sum_j a_{5j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">6-қадам · «&lt;eos&gt;» шығысы</div>
      <h4>6-қадам. «&lt;eos&gt;» → <span class="math-inline" data-tex="o_{6}"></span></h4>
      <p>&lt;eos&gt; үшін <span class="math-inline" data-tex="o_{6}"></span> есептеледі. Барлығы алты кіріс позицияның алты шығыс векторы бар: <span class="math-inline" data-tex="o_1, \dots, o_6"></span>. Көрнекі болуы үшін оларды кезекпен көрсеттік; модельде бұл шығыстарды параллель есептеуге болады. Бұлар белгілер векторлары, болжанған келесі сөздер емес.</p>
      <div class="math-display" data-tex="o_{6} = \sum_j a_{6j}\, v_j"></div>
    </div>
  </div>
</div>

<p class="stage-hint">Төменгі қатардағы сөзді немесе «Келесі» батырмасын басыңыз: кіріс векторлар орнында тұрады, тек шығысы жиналатын позиция жылжиды.</p><p>
  Бұл схемада байланыстар бірдей салынған. Шын мәнінде әр сұраныс позициясының өз салмақтары бар: бір сөздердің маңызы көбірек, басқаларынікі азырақ. Келесі схема салмақтарды сызықтың жуандығымен көрсетеді.
</p>

<div class="stage" id="stageSaLinks" tabindex="0">
  <div class="stage-figure">
<svg id="saLinksSvg" viewBox="0 0 1080 320" role="img" aria-label="Екі қатарда бірдей тізбек тұр. Алты сызық төменгі қатардағы таңдалған позицияны жоғарғы сөздермен байланыстырады. Сызықтардың жуандығы мен пайыздар зейін салмақтарын көрсетеді.">
  <g data-key="step0" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="4.6" stroke-opacity="0.623"/><line stroke-linecap="butt" x1="270" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="11.35" stroke-opacity="1.0"/><line stroke-linecap="butt" x1="450" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="5.35" stroke-opacity="0.665"/><line stroke-linecap="butt" x1="630" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="2.35" stroke-opacity="0.498"/><line stroke-linecap="butt" x1="810" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="990" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="1.85" stroke-opacity="0.47"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">Ол</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">16%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="700">көрді</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">43%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">итті</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">19%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">бұл</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">7%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">үйде</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">5%</text></g><circle fill="#D83BB9" r="4" cx="90" cy="310"/></g>
  <g data-key="step1" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="6.6" stroke-opacity="0.735"/><line stroke-linecap="butt" x1="270" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="450" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="9.6" stroke-opacity="0.902"/><line stroke-linecap="butt" x1="630" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="2.85" stroke-opacity="0.526"/><line stroke-linecap="butt" x1="810" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="4.6" stroke-opacity="0.623"/><line stroke-linecap="butt" x1="990" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="1.85" stroke-opacity="0.47"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">Ол</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">24%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="500">көрді</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="700">итті</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">36%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">бұл</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">9%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">үйде</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">16%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">5%</text></g><circle fill="#D83BB9" r="4" cx="270" cy="310"/></g>
  <g data-key="step2" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="4.85" stroke-opacity="0.638"/><line stroke-linecap="butt" x1="270" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="9.35" stroke-opacity="0.888"/><line stroke-linecap="butt" x1="450" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="4.1000000000000005" stroke-opacity="0.595"/><line stroke-linecap="butt" x1="630" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="3.35" stroke-opacity="0.553"/><line stroke-linecap="butt" x1="810" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="4.85" stroke-opacity="0.638"/><line stroke-linecap="butt" x1="990" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="2.1" stroke-opacity="0.483"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">Ол</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">17%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="700">көрді</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">35%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">итті</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">14%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">бұл</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">11%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">үйде</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">17%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">6%</text></g><circle fill="#D83BB9" r="4" cx="450" cy="310"/></g>
  <g data-key="step3" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="2.35" stroke-opacity="0.498"/><line stroke-linecap="butt" x1="270" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="3.6" stroke-opacity="0.568"/><line stroke-linecap="butt" x1="450" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="7.6000000000000005" stroke-opacity="0.791"/><line stroke-linecap="butt" x1="630" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="810" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="9.85" stroke-opacity="0.917"/><line stroke-linecap="butt" x1="990" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="2.1" stroke-opacity="0.483"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">Ол</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">7%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="500">көрді</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">12%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">итті</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">28%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">бұл</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="700">үйде</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">37%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">6%</text></g><circle fill="#D83BB9" r="4" cx="630" cy="310"/></g>
  <g data-key="step4" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="2.35" stroke-opacity="0.498"/><line stroke-linecap="butt" x1="270" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="4.35" stroke-opacity="0.609"/><line stroke-linecap="butt" x1="450" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="7.849999999999999" stroke-opacity="0.805"/><line stroke-linecap="butt" x1="630" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="9.1" stroke-opacity="0.874"/><line stroke-linecap="butt" x1="810" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="990" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="1.85" stroke-opacity="0.47"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">Ол</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">7%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="500">көрді</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">15%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">итті</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">29%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="700">бұл</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">34%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">үйде</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">5%</text></g><circle fill="#D83BB9" r="4" cx="810" cy="310"/></g>
  <g data-key="step5" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="4.35" stroke-opacity="0.609"/><line stroke-linecap="butt" x1="270" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="6.35" stroke-opacity="0.721"/><line stroke-linecap="butt" x1="450" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="6.1" stroke-opacity="0.707"/><line stroke-linecap="butt" x1="630" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="3.6" stroke-opacity="0.568"/><line stroke-linecap="butt" x1="810" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="5.1" stroke-opacity="0.651"/><line stroke-linecap="butt" x1="990" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">Ол</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">15%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="700">көрді</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">23%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">итті</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">22%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">бұл</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">12%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">үйде</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">18%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">10%</text></g><circle fill="#D83BB9" r="4" cx="990" cy="310"/></g>
</svg>
  </div>

  <div class="word-row" role="group" aria-label="Query алынатын сөзді таңдаңыз">
    <button type="button" data-goto="0" aria-pressed="true">Ол</button>
    <button type="button" data-goto="1" aria-pressed="false">көрді</button>
    <button type="button" data-goto="2" aria-pressed="false">итті</button>
    <button type="button" data-goto="3" aria-pressed="false">бұл</button>
    <button type="button" data-goto="4" aria-pressed="false">үйде</button>
    <button type="button" data-goto="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">1-қадам · query: «Ол»</div>
      <h4>1-қадам. Query: «Ол»</h4>
      <p>Query «Ол» сөзінен алынады. Оқу үлестірімінде ең үлкен салмақ «көрді» сөзінде: 43%. «Ол» позициясының жаңа көрінісін құруға алты сөздің бәрі қатысады.</p>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">2-қадам · query: «көрді»</div>
      <h4>2-қадам. Query: «көрді»</h4>
      <p>Енді query «көрді» сөзінен алынады. Сөздер сол күйінде, бірақ салмақтар басқа: бұл мысалда ең үлкен үлес «итті» сөзінде, 36%. Сызықтар жаңа таңдалған позицияға тоғысады.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">3-қадам · query: «итті»</div>
      <h4>3-қадам. Query: «итті»</h4>
      <p>«итті» сөзінің query векторы барлық сөздің, соның ішінде өзінің де key векторымен салыстырылады. Мысалда ең үлкен салмақ «көрді» сөзінде: 35%. Тік сызық таңдалған сөзді өз позициясымен байланыстырады.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">4-қадам · query: «бұл»</div>
      <h4>4-қадам. Query: «бұл»</h4>
      <p>«бұл» позициясынан қараймыз. Мұнда ең үлкен салмақ «үйде» сөзінде: 37%. Жіңішке сызықтар байланыстың жоқтығын емес, салмақтың аздығын білдіреді.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">5-қадам · query: «үйде»</div>
      <h4>5-қадам. Query: «үйде»</h4>
      <p>Енді «үйде» сөзі таңдалды. Бұл үлестірімде ең үлкен салмақ «бұл» сөзінде, 34%, одан кейін «итті», 29%. Салмақтар сәйкес value векторларының қалай араласатынын анықтайды.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">6-қадам · query: «&lt;eos&gt;»</div>
      <h4>6-қадам. Query: «&lt;eos&gt;»</h4>
      <p>Соңғы позиция &lt;eos&gt;, тізбектің соңын білдіретін белгі. Оның да бөлек query векторы мен өз салмақтары бар. Позицияларды кезекпен қарадық; self-attention-де олардың көріністерін параллель есептеуге болады.</p>
    </div>
  </div>
</div>

<p class="stage-hint">Төменгі қатардағы сөзді немесе «Келесі» батырмасын басыңыз: төменгі қатар сұраныс қайдан алынатынын, жоғарғы қатар attention қарайтын сөздерді көрсетеді. Әр қадамдағы пайыздардың қосындысы 100%.</p><div class="callout-blue">
<strong>Бұл пайыздар туралы:</strong> алғашқы екі схемада салмақтар көрнекілік үшін ойдан алынған оқу үлестірімдерінен. 7-бөлімнен бастап салмақтар q мен k-ның нақты сандарынан есептеледі, сондықтан «Ол» үшін «көрді» сөзіндегі салмақ 43% емес, 39% болады. Мұнда дәл сан маңызды емес: әр сөздің өз салмақтар жолы бар.
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> self-attention алты вектордан тұратын тізбекті ұзындығы сондай алты вектордан тұратын тізбекке айналдырады; әр <span class="math-inline" data-tex="o_i"></span> шығысы бүкіл сөйлемнің value векторларының өз салмақтарымен алынған қоспасына тең.
</div><hr/>

<h2 id="part-6">6-бөлім. Үш рөл: query, key, value</h2><p>
  Егер бағалар тікелей <span class="math-inline" data-tex="x_i"></span> кіріс векторларынан есептелсе, олар симметриялы болар еді (<span class="math-inline" data-tex="x_i \cdot x_j = x_j \cdot x_i"></span>), ал «не іздеу керек» пен «не беру керек» бірдей болып қалар еді. Сондықтан әр кіріс үш оқытылатын матрица арқылы үш түрлі векторға проекцияланады:
</p><div class="math-display" data-tex="q_i = x_i W_q, \qquad k_i = x_i W_k, \qquad v_i = x_i W_v"></div><table class="shape-table">
<tr><th>Вектор</th><th>Рөлі</th><th>Қайда қатысады</th></tr>
<tr><td><strong>query</strong> <span class="math-inline" data-tex="q_i"></span></td><td><span class="math-inline" data-tex="i"></span> позициясы не іздейді</td><td>барлық позицияның key векторларымен салыстырылады</td></tr>
<tr><td><strong>key</strong> <span class="math-inline" data-tex="k_j"></span></td><td><span class="math-inline" data-tex="j"></span> позициясы не арқылы табылады</td><td><span class="math-inline" data-tex="s_{ij} = q_i \cdot k_j"></span> бағасына кіреді</td></tr>
<tr><td><strong>value</strong> <span class="math-inline" data-tex="v_j"></span></td><td><span class="math-inline" data-tex="j"></span> позициясы не береді</td><td><span class="math-inline" data-tex="a_{ij}"></span> салмағымен <span class="math-inline" data-tex="o_i"></span> векторына қосылады</td></tr>
</table><div class="stage" id="stageSaRoles" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaRoles" viewBox="0 0 530 670" role="img" aria-label="Төменде алты кіріс вектор. Таңдалған сөздің көк query векторы барлық сары key векторымен салыстырылады. Softmax қызыл value векторларының қосындысына салмақ береді. Жоғарыда таңдалған позицияның шығысы.">
  <defs>
<marker id="mq-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#3576C0"></path></marker>
<marker id="mk-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C29E08"></path></marker>
<marker id="mv-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C30B0A"></path></marker>
<marker id="mz-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C30B0A"></path></marker>
<marker id="ms-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C9C2B8"></path></marker>
</defs>
  <g data-key="step0" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">Ол</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“he/she”</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">көрді</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“saw”</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">итті</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“dog”</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">бұл</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“this”</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">үйде</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“house”</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="243.32" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="203.36" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="238.88" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="256.64" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="252.2" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="259.6" x2="65" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="243.32" height="23.68"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="203.36" height="63.64"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="238.88" height="28.12"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="256.64" height="10.360000000000001"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="259.6" height="7.4"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(65 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(65 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="1"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">Ол</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">көрді</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">итті</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">бұл</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">үйде</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step1" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">Ол</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“he/she”</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">көрді</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“saw”</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">итті</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“dog”</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">бұл</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“this”</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">үйде</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“house”</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="231.48000000000002" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="252.2" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="213.72" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="253.68" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="243.32" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="259.6" x2="145" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="231.48000000000002" height="35.519999999999996"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="213.72" height="53.28"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="253.68" height="13.32"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="243.32" height="23.68"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="259.6" height="7.4"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(145 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(145 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">Ол</text></g><g opacity="1"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">көрді</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">итті</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">бұл</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">үйде</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step2" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">Ол</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“he/she”</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">көрді</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“saw”</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">итті</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“dog”</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">бұл</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“this”</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">үйде</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“house”</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="241.84" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="215.2" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="246.28" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="250.72" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="241.84" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="258.12" x2="225" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="241.84" height="25.16"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="215.2" height="51.8"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="246.28" height="20.720000000000002"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="250.72" height="16.28"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="241.84" height="25.16"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="258.12" height="8.879999999999999"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(225 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(225 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">Ол</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">көрді</text></g><g opacity="1"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">итті</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">бұл</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">үйде</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step3" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">Ол</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“he/she”</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">көрді</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“saw”</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">итті</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“dog”</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">бұл</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“this”</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">үйде</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“house”</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="256.64" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="249.24" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="225.56" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="252.2" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="212.24" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="258.12" x2="305" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="256.64" height="10.360000000000001"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="249.24" height="17.759999999999998"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="225.56" height="41.440000000000005"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="212.24" height="54.76"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="258.12" height="8.879999999999999"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(305 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(305 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">Ол</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">көрді</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">итті</text></g><g opacity="1"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">бұл</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">үйде</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step4" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">Ол</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“he/she”</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">көрді</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“saw”</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">итті</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“dog”</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">бұл</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“this”</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">үйде</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“house”</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="256.64" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="244.8" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="224.08" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="216.68" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="252.2" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="259.6" x2="385" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="256.64" height="10.360000000000001"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="244.8" height="22.2"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="224.08" height="42.919999999999995"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="216.68" height="50.32"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="259.6" height="7.4"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(385 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(385 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">Ол</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">көрді</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">итті</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">бұл</text></g><g opacity="1"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">үйде</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step5" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">Ол</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“he/she”</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">көрді</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“saw”</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">итті</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“dog”</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">бұл</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“this”</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">үйде</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">“house”</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="244.8" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="232.96" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="234.44" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="249.24" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="240.36" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="252.2" x2="465" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="244.8" height="22.2"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="232.96" height="34.04"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="234.44" height="32.56"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="249.24" height="17.759999999999998"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="240.36" height="26.64"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(465 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(465 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">Ол</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">көрді</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">итті</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">бұл</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">үйде</text></g><g opacity="1"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">1-қадам · query «Ол»</div>
      <h4>Query: «Ол»</h4>
      <p>«Ол» сөзінің векторы <span class="math-inline" data-tex="q_1"></span> query векторын береді. Ол алты позицияның бәрінің key векторларымен салыстырылады. Softmax-тан кейін олардың value векторлары шыққан салмақтармен қосылып, «Ол» сөзінің жаңа көрінісін береді.</p>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">2-қадам · query «көрді»</div>
      <h4>Query: «көрді»</h4>
      <p>Енді query «көрді» сөзінен алынады. Key мен value векторлары сол күйінде қалады, бірақ басқа query басқа салмақ береді. Салмақталған қосынды «көрді» сөзінің шығыс векторына айналады.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">3-қадам · query «итті»</div>
      <h4>Query: «итті»</h4>
      <p>«итті» сөзінің query векторы бүкіл тізбектен ақпарат жинайды. «итті» сөзінің де өз key және value векторлары бар: сөз өзін де ескере алады.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">4-қадам · query «бұл»</div>
      <h4>Query: «бұл»</h4>
      <p>Енді зейін «бұл» позициясынан қарайды. Query сол алты key векторымен салыстырылады, ал жаңа салмақтар әр value векторының «бұл» сөзінің көрінісіне қосатын үлесін анықтайды.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">5-қадам · query «үйде»</div>
      <h4>Query: «үйде»</h4>
      <p>Енді query «үйде» сөзінен алынады. Салмақтар мен олардың салмақталған қосындысы тағы өзгереді. Шығыс барлық сөздің ақпаратын пайдаланса да, ағымдағы позицияға тиесілі.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">6-қадам · query «&lt;eos&gt;»</div>
      <h4>Query: «&lt;eos&gt;»</h4>
      <p>Соңғы позиция &lt;eos&gt;, тізбектің соңын білдіретін белгі. Ол үшін де дәл сол есеп орындалады. Мұнда алты позицияны кезекпен көрсеттік; трансформерде оларды параллель есептеуге болады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p><p>Бұл векторлардың қайдан шығатыны және матрицалардың неге барлық сөзге ортақ екені келесі схемада көрсетілген.</p><div class="stage" id="stageSaProj" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaProj" viewBox="0 0 1080 660" role="img" aria-label="q, k, v проекциялары. Оң жақта жоғарыда токендердің алты кіріс векторы. Сол жақта W_q, W_k, W_v салмақтар матрицалары. Үзік жақтауда әр токеннің үш векторы: q, k, v.">
  <style>
    svg { --ink:#111; --muted:#5E5850; --card:#FFFFFF; --blue:#3576C0; font-family: Helvetica, Arial, sans-serif; }
    .ink { fill: var(--ink); }
    .muted { fill: var(--muted); }
    .box { stroke: #111; stroke-width: 1.5; }
    .word-t { cursor: pointer; }
  </style>
  <defs>
    <marker id="sap-arr" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="context-stroke"></path></marker>
    <marker id="sap-arrI" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"></path></marker>
  </defs>
  <g data-sap="top"></g>
  <g data-sap="frame"></g>
  <g data-sap="weights"></g>
  <g data-sap="roles"></g>
  <g data-sap="vecs"></g>
  <g data-sap="conn"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Токенді таңдаңыз">
    <button type="button" data-token="0" aria-pressed="true" aria-label="«Ол» токені">Ол</button>
    <button type="button" data-token="1" aria-pressed="false" aria-label="«көрді» токені">көрді</button>
    <button type="button" data-token="2" aria-pressed="false" aria-label="«итті» токені">итті</button>
    <button type="button" data-token="3" aria-pressed="false" aria-label="«бұл» токені">бұл</button>
    <button type="button" data-token="4" aria-pressed="false" aria-label="«үйде» токені">үйде</button>
    <button type="button" data-token="5" aria-pressed="false" aria-label="«&lt;eos&gt;» токені">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaProj');
  if (!stage) return;
  var svg = stage.querySelector('.stage-figure svg');
  if (!svg) return;
  var NS = 'http://www.w3.org/2000/svg';
  var G = function (name) { return svg.querySelector('[data-sap="' + name + '"]'); };

  var W = ['Ол', 'көрді', 'итті', 'бұл', 'үйде', '<eos>'], M = W.length, N = 7;
  var X0 = 280, CW = (1080 - X0) / M, VH = 64, XT = 104, XH = 100;
  var CX = function (i) { return X0 + (i + 0.5) * CW; };
  var ROWS = [
    { k: 'q', n: 'Q', fill: '#3576C0', ink: '#3576C0', dark: '#2A5E9B', y: 258, role: '$q$: токен не іздейді' },
    { k: 'k', n: 'K', fill: '#C29E08', ink: '#C29E08', dark: '#8C7106', y: 376, role: '$k$: ол қалай табылады' },
    { k: 'v', n: 'V', fill: '#C30B0A', ink: '#C30B0A', dark: '#A30908', y: 494, role: '$v$: ол не береді' }
  ];
  var esc = function (t) { return t.replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, a, p, txt) {
    a = recolor(tag, a);
    var n = document.createElementNS(NS, tag);
    for (var k in a) n.setAttribute(k, a[k]);
    if (txt != null) n.textContent = txt;
    p.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function vector(p, x, y, w, h, fill) {
    var g = el('g', {}, p);
    el('rect', { x: x - w / 2, y: y, width: w, height: h, fill: fill, 'class': 'box' }, g);
    for (var i = 1; i < 4; i++) {
      el('line', { x1: x - w / 2 + 1, x2: x + w / 2 - 1, y1: y + h * i / 4, y2: y + h * i / 4, stroke: fill, 'stroke-opacity': 0.45, 'stroke-width': 1.4 }, g);
    }
    return g;
  }
  function brace(p, x1, x2, y, up) {
    var m = (x1 + x2) / 2, d = up ? -1 : 1, r = 12;
    el('path', {
      d: 'M' + x1 + ' ' + (y + d * r) + ' Q' + x1 + ' ' + y + ' ' + (x1 + r) + ' ' + y +
         ' L' + (m - 8) + ' ' + y + ' Q' + m + ' ' + y + ' ' + m + ' ' + (y - d * 10) +
         ' Q' + m + ' ' + y + ' ' + (m + 8) + ' ' + y + ' L' + (x2 - r) + ' ' + y +
         ' Q' + x2 + ' ' + y + ' ' + x2 + ' ' + (y + d * r),
      fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.6
    }, p);
  }

  /* верх: подпись, слова, входные векторы */
  var top = G('top');
  el('text', { x: (X0 + 1080) / 2, y: 22, 'text-anchor': 'middle', 'font-size': 16, 'class': 'muted' }, top, 'Әр токеннің кіріс векторы');
  brace(top, X0 + 12, 1068, 44, false);
  var xRing = [], words = [];
  W.forEach(function (w, j) {
    var t = el('text', { x: CX(j), y: 84, 'text-anchor': 'middle', 'font-size': 21, 'class': 'word-t' }, top, w);
    t.addEventListener('click', function () { setSel(j); });
    words.push(t);
    vector(top, CX(j), XT, 26, XH, '#3576C0');
    xRing.push(el('rect', { x: CX(j) - 21, y: XT - 7, width: 42, height: XH + 14, rx: 7, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 1.8 }, top));
  });

  /* рамка промежуточных векторов */
  var fr = G('frame');
  el('rect', { x: X0 + 6, y: 222, width: 1080 - X0 - 12, height: 362, fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.6, 'stroke-dasharray': '8 6' }, fr);
  brace(fr, X0 + 12, 1068, 606, true);
  el('text', { x: (X0 + 1080) / 2, y: 644, 'text-anchor': 'middle', 'font-size': 16, 'class': 'muted' }, fr, 'Аралық векторлар: attention шығысы осылардан есептеледі');

  /* матрицы весов */
  var wg = G('weights'), wBox = [];
  el('path', { d: 'M104 258 Q92 258 92 270 L92 398 Q92 408 82 408 Q92 408 92 418 L92 546 Q92 558 104 558', fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.6 }, wg);
  el('text', { x: 42, y: 402, 'text-anchor': 'middle', 'font-size': 16, 'class': 'ink' }, wg, 'Үйренетін');
  el('text', { x: 42, y: 422, 'text-anchor': 'middle', 'font-size': 16, 'class': 'ink' }, wg, 'салмақтар');
  ROWS.forEach(function (r) {
    wBox.push(el('rect', { x: 112, y: r.y, width: 148, height: VH, fill: r.fill, 'class': 'box' }, wg));
    texLabel(wg, 186, r.y + 30, '$W_' + r.k + '$', { size: 24, w: 140 });
    texLabel(wg, 186, r.y + 54, '$d \\times d_k$', { size: 13, color: '#5E5850', w: 140 });
  });

  /* роли */
  var rolesG = G('roles');
  ROWS.forEach(function (r) {
    texLabel(rolesG, 112, r.y + VH + 19, r.role, { size: 13.5, weight: 700, color: r.dark, anchor: 'start', w: 168 });
  });

  /* векторы q, k, v */
  var vecsG = G('vecs');
  var vec = ROWS.map(function (r) {
    return W.map(function (w, j) {
      var g = el('g', {}, vecsG);
      sym(g, CX(j), r.y - 10, r.k, w, { size: 17, w: 120 });
      vector(g, CX(j), r.y, 24, VH, r.fill);
      return g;
    });
  });

  /* связи «x × W → вектор» */
  var connG = G('conn');
  var conn = ROWS.map(function (r) {
    var g = el('g', {}, connG), mid = r.y + VH / 2;
    var h = el('line', { x1: 262, y1: mid, y2: mid, stroke: r.ink, 'stroke-width': 2.2 }, g);
    var v = el('line', { y1: XT + XH + 2, y2: mid - 9, stroke: 'var(--ink)', 'stroke-width': 1.8, 'stroke-dasharray': '5 4' }, g);
    var c = el('circle', { cy: mid, r: 9, fill: 'var(--card)', stroke: r.ink, 'stroke-width': 2 }, g);
    var x = el('text', { y: mid + 5, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: r.ink }, g, '×');
    var a = el('line', { y1: mid, y2: mid, stroke: r.ink, 'stroke-width': 2.2, 'marker-end': 'url(#sap-arr)' }, g);
    return {
      g: g,
      place: function (j) {
        var jx = CX(j) - 38;
        h.setAttribute('x2', jx - 9);
        v.setAttribute('x1', jx); v.setAttribute('x2', jx);
        c.setAttribute('cx', jx);
        x.setAttribute('x', jx);
        a.setAttribute('x1', jx + 9); a.setAttribute('x2', CX(j) - 13);
      }
    };
  });

  /* ── плита управления: те же правила, что и у общего степпера ── */
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  buttons.forEach(function (b, j) { b.addEventListener('click', function () { setSel(j); }); });

  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kicker = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var fml = stage.querySelector('.math-display');

  var ticks = [];
  for (var t0 = 0; t0 < N; t0++) ticks.push(progress.appendChild(document.createElement('i')));

  var KICK = ['1-қадам · x кірісі', '2-қадам · үш матрица', '3-қадам · query', '4-қадам · key', '5-қадам · value', '6-қадам · ортақ салмақтар', '7-қадам · үш вектор не үшін керек'];

  function setFormula(tex) {
    if (!fml) return;
    if (!tex) { fml.hidden = true; fml.textContent = ''; fml.setAttribute('data-tex', ''); return; }
    fml.hidden = false;
    fml.setAttribute('data-tex', tex);
    delete fml.dataset.rendered;
    if (window.katex) {
      try {
        window.katex.render(tex, fml, { throwOnError: false, displayMode: true, strict: 'ignore' });
        fml.dataset.rendered = '1';
        return;
      } catch (e) { /* падаем на текст ниже */ }
    }
    fml.textContent = tex;
  }

  var step = 0, sel = 0;
  var sb = function (b, s) { return inl(b + '_{' + wtex(s) + '}'); };
  var Wt = function (n) { return inl('W_' + n.toLowerCase()); };
  var tw = wtex;

  function render() {
    var st = step, w = W[sel], we = esc(w);

    xRing.forEach(function (r, j) { r.style.opacity = (j === sel && st >= 2 && st <= 4) || (st === 0 && j === sel) ? 1 : 0; });
    words.forEach(function (t, j) {
      t.setAttribute('fill', j === sel && st < 5 ? 'var(--blue)' : 'var(--ink)');
      t.setAttribute('font-weight', j === sel && st < 5 ? '700' : '400');
    });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === sel)); });
    G('weights').style.opacity = st >= 1 ? 1 : 0.15;
    wBox.forEach(function (b, i) { b.setAttribute('stroke-width', st === i + 2 ? 3 : 1.5); });
    vec.forEach(function (row, i) {
      row.forEach(function (g, j) {
        var on = st >= 5 || (st >= 2 && i <= st - 2 && j === sel);
        g.style.opacity = on ? 1 : 0.1;
      });
    });
    conn.forEach(function (c, i) { c.place(sel); c.g.style.opacity = st === i + 2 ? 1 : 0; });
    G('frame').style.opacity = st >= 5 ? 1 : 0;
    G('roles').style.opacity = st === 6 ? 1 : 0;

    var title, text, tex;
    if (st === 0) {
      title = 'Әр токеннің кіріс векторы';
      text = 'Сөйлемнің әр токеніне бір вектор сәйкес келеді: ' + inl('x') + ' (өлшемі ' + inl('d') + '). Ол сөз эмбеддингі мен позиция туралы ақпараттан тұрады. Бұл шығыстар туралы схемадағы кіріс векторлардың өзі. Қазір таңдалған токен: «' + we + '».';
      tex = 'x_{' + tw(w) + '} \\in \\mathbb{R}^{d}';
    } else if (st === 1) {
      title = 'Үш салмақтар матрицасы';
      text = 'Сол жақта үш оқытылатын матрица: ' + Wt('Q') + ', ' + Wt('K') + ' және ' + Wt('V') + '. Олар барлық позицияға ортақ: әр токенге бірдей салмақтар қолданылады. Бұл матрицалар оқыту кезінде өзгереді, кейін бекітіледі.';
      tex = 'W_q,\\; W_k,\\; W_v \\in \\mathbb{R}^{d \\times d_k}';
    } else if (st <= 4) {
      var r = ROWS[st - 2], nm = { q: 'Query', k: 'Key', v: 'Value' }[r.k];
      title = nm + ': ' + inl(r.k + '_{' + wtex(w) + '} = x_{' + wtex(w) + '}\\, W_' + r.k);
      text = [
        'Кіріс векторын аламыз, токен: «' + we + '». Оны матрицаға көбейтеміз: ' + Wt('Q') + ' , сонда query шығады: ' + sb('q', w) + ' (өлшемі ' + inl('d_k') + '). Query осы токеннің қалған токендерден қандай ақпарат іздейтінін сипаттайды.',
        'Вектор сол күйінде: ' + sb('x', w) + ', ал матрица басқа: ' + Wt('K') + '. Нәтижесінде key шығады: ' + sb('k', w) + '. Query барлық токеннің key векторларымен салыстырылады, сондықтан бұл токен осы key арқылы «табылады».',
        'Үшінші матрица ' + Wt('V') + ' value векторын береді: ' + sb('v', w) + '. Value ішінде басқа токендер осы токенге қараса, оларға берілетін мазмұн сақталады.'
      ][st - 2];
      tex = r.k + '_{' + tw(w) + '} = x_{' + tw(w) + '}\\, W_{' + r.k + '}';
    } else if (st === 5) {
      title = 'Барлық токенге бірдей салмақтар';
      text = 'Дәл сол үш матрица әр кіріс векторға қолданылады. Алты токеннен 6 × 3 = 18 аралық вектор шығады. Есептеулер бір-біріне тәуелсіз, сондықтан модельде олар бүкіл тізбек үшін бірден бір матрицалық көбейтумен орындалады.';
      tex = 'Q = X W_q, \\quad K = X W_k, \\quad V = X W_v \\quad (X \\text{ жолдары: токендердің } x \\text{ векторлары})';
    } else {
      title = 'Үш вектор не үшін керек';
      text = 'Query мен key тек салмақтар үшін керек: бір токеннің ' + inl('q') + ' векторы барлық токеннің ' + inl('k') + ' векторларымен салыстырылады, бағалар масштабталып, softmax-тан өтеді. Value векторлары осы салмақтармен қосылып, шығыс векторды береді: ' + inl('o') + '. Бұл екі кезең көрші схемаларда көрсетілген.';
      tex = 'a_{' + tw(w) + ',j} = \\operatorname{softmax}_{j}\\!\\left( q_{' + tw(w) + '} \\cdot k_{j} / \\sqrt{d_k} \\right), \\quad o_{' + tw(w) + '} = \\sum_{j} a_{' + tw(w) + ',j} \\cdot v_{j}';
    }

    kicker.textContent = KICK[st];
    titleEl.innerHTML = title;
    textEl.innerHTML = text;
    renderInl(titleEl); renderInl(textEl);
    setFormula(tex);

    ticks.forEach(function (tick, i) { tick.classList.toggle('done', i <= st); });
    counter.textContent = (st + 1) + ' / ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Басынан ↺' : 'Келесі →';
    svg.setAttribute('aria-label', 'q, k, v проекциялары, токен: «' + w + '». Оң жақта жоғарыда токендердің алты кіріс векторы. Сол жақта W_q, W_k, W_v салмақтар матрицалары. Үзік жақтауда әр токеннің үш векторы: q, k, v.');
  }

  function move(delta) {
    var target = step + delta;
    if (target < 0) return;
    if (target >= N) target = 0;
    step = target;
    render();
  }
  function setSel(j) { sel = j; render(); }

  prevBtn.addEventListener('click', function () { move(-1); });
  nextBtn.addEventListener('click', function () { move(1); });
  stage.addEventListener('keydown', function (event) {
    if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
    if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
  });
  window.addEventListener('load', function () { if (window.katex && fml && fml.dataset.rendered !== '1') setFormula(fml.getAttribute('data-tex')); });

  render();
})();
</script>

<p class="stage-hint">Сөзді басып, оның q, k және v векторларын қараңыз; қадамдар батырмалармен немесе ← → пернелерімен ауысады.</p><div class="callout-yellow">
<strong>Практикалық жайт:</strong> <span class="math-inline" data-tex="W_q,\ W_k,\ W_v"></span> матрицалары барлық позицияға ортақ, сондықтан параметрлер саны сөйлем ұзындығына тәуелді емес. q мен k-ның <span class="math-inline" data-tex="d_k"></span> өлшемі бірдей болуы міндетті, әйтпесе оларды скаляр көбейтуге болмайды; v-ның өлшемі басқа болуы мүмкін, <span class="math-inline" data-tex="d_v"></span>.
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> q мен k тек салмақтарды есептеу үшін керек, ал осы салмақтар v векторларын араластырады. Үш рөл бір кірістің үш оқытылатын проекциясына сәйкес келеді.
</div><hr/><h2 id="part-7">7-бөлім. Бағалар, масштабтау және softmax</h2><p>
  Query мен key ұқсастығы <strong>скаляр көбейтіндімен</strong> өлшенеді: компоненттерді жұп-жұбымен көбейтіп, қосамыз. Содан кейін бағаларды <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөліп, барлық позиция бойынша softmax арқылы нормалаймыз:
</p><div class="math-display" data-tex="s_{ij} = q_i \cdot k_j, \qquad a_{ij} = \frac{\exp\bigl(s_{ij}/\sqrt{d_k}\bigr)}{\sum_{m}\exp\bigl(s_{im}/\sqrt{d_k}\bigr)}"></div><p>
  Әрі қарай барлық есептеу схемаларында <span class="math-inline" data-tex="d_k = 4"></span> болатын бірдей оқу векторлары қолданылады. «Ол» сөзінің query векторы <span class="math-inline" data-tex="q_1 = (0, 2, 0, 1)"></span>.
</p><div class="stage" id="stageSaScores" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaScores" viewBox="0 0 1080 660" role="img" aria-label="Self-attention: «Ол» сөзінің бағалары мен салмақтары. Жоғарыда алты кілт сөз, төменде үзік сызықтармен байланысқан сұраныс сөзі. Олардың астында query мен key жұптары, скаляр көбейтінділері, масштабталған бағалары және softmax-тан кейінгі салмақтары.">
  <style>
    svg{--ink:#111;--muted:#5E5850;--card:#fff;--faint:#E4E1D7;--blue:#3576C0;--gold:#C29E08;--band:#FFF3F2;font-family:Helvetica,Arial,sans-serif}
    .ink{fill:var(--ink)}
    .muted{fill:var(--muted)}
    .box{stroke:#111;stroke-width:1.6}
    .cell{fill:#111;font-size:13px;text-anchor:middle}
    .qword{cursor:pointer}
    .halo{paint-order:stroke;stroke:var(--card);stroke-width:5px;stroke-linejoin:round}
  </style>
  <defs>
    <marker id="sas-arr" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"></path></marker>
  </defs>
  <g data-g="links"></g>
  <g data-g="weights"></g>
  <g data-g="keyWords"></g>
  <g data-g="queryWords"></g>
  <g data-g="point"></g>
  <g data-g="pairs"></g>
  <g data-g="band"></g>
  <g data-g="rowB"></g>
  <g data-g="rowC"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Сұраныс болатын сөзді таңдаңыз">
    <button type="button" data-token="0" aria-pressed="true">Ол</button>
    <button type="button" data-token="1" aria-pressed="false">көрді</button>
    <button type="button" data-token="2" aria-pressed="false">итті</button>
    <button type="button" data-token="3" aria-pressed="false">бұл</button>
    <button type="button" data-token="4" aria-pressed="false">үйде</button>
    <button type="button" data-token="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaScores');
  if (!stage) return;
  if (stage.dataset.sasReady === '1') return;
  stage.dataset.sasReady = '1';

  var NS = 'http://www.w3.org/2000/svg';
  var svg = stage.querySelector('.stage-figure svg');
  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kickerEl = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var mathEl = stage.querySelector('.math-display');
  if (!svg || !prevBtn || !nextBtn || !counter || !progress) return;
  var g = function (name) { return svg.querySelector('[data-g="' + name + '"]'); };

  // ---- data (verbatim from the original mini-page) ----
  var W = ['Ол', 'көрді', 'итті', 'бұл', 'үйде', '<eos>'];
  var Q = [[0,2,0,1],[1,0,2,0],[0,2,0,0],[0,0,0,2],[0,0,2,1],[1,1,1,1]]; // query-векторы
  var K = [[2,0,0,1],[0,2,0,0],[0,1,2,0],[0,0,1,2],[1,0,0,2],[0,0,0,1]]; // key-векторы
  var D = 4, R = Math.sqrt(D), N = 6, M = W.length;
  var CX = W.map(function (w, i) { return (i + 0.5) * 1080 / M; });
  var TOP = 64, PT = 200, C = 22, PY = 305;
  var FILL = { q: '#3576C0', k: '#C29E08', s: '#C29E08', a: '#C29E08' };
  var fmt = function (x) { return (Math.round(x * 100) / 100).toString().replace('.', ','); };
  var f2 = function (x) { return x.toFixed(2).replace('.', ','); };
  var esc = function (t) { return String(t).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, attrs, parent, text) {
    attrs = recolor(tag, attrs);
    var n = document.createElementNS(NS, tag);
    for (var k in attrs) n.setAttribute(k, attrs[k]);
    if (text != null) n.textContent = text;
    parent.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function calc(qi) {
    var s = K.map(function (k) {
      return k.reduce(function (acc, v, i) { return acc + v * Q[qi][i]; }, 0);
    });
    var sc = s.map(function (x) { return x / R; });
    var m = Math.max.apply(null, sc);
    var e = sc.map(function (x) { return Math.exp(x - m); });
    var z = e.reduce(function (a, b) { return a + b; }, 0);
    return { s: s, sc: sc, a: e.map(function (x) { return x / z; }) };
  }

  // ---- build the figure ----
  var links = W.map(function () {
    return el('line', { 'class': 'link', 'stroke-dasharray': '6 5', stroke: 'var(--ink)' }, g('links'));
  });
  var wl = W.map(function (w, j) {
    return el('text', { x: CX[j], y: 88, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: 'var(--blue)', 'class': 'halo' }, g('weights'));
  });
  W.forEach(function (w, j) {
    el('text', { x: CX[j], y: 44, 'text-anchor': 'middle', 'font-size': 24, 'class': 'ink' }, g('keyWords'), w);
  });
  var qw = W.map(function (w, j) {
    var t = el('text', { x: CX[j], y: 234, 'text-anchor': 'middle', 'font-size': 24, 'class': 'qword' }, g('queryWords'), w);
    t.addEventListener('click', function () { setQuery(j); });
    return t;
  });
  var point = el('circle', { r: 4.5, cy: PT, fill: 'var(--blue)' }, g('point'));

  var pairs = W.map(function (w, j) {
    var cx = CX[j], grp = el('g', {}, g('pairs'));
    var ring = el('rect', { x: cx - 84, y: 268, width: 168, height: 230, rx: 12, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 1.6 }, grp);
    var qSub = sym(grp, cx - 18, 292, 'q', W[0], { w: 100 });
    sym(grp, cx + 46, 292, 'k', W[j], { anchor: 'start', w: 90 });
    var qv = [];
    for (var i = 0; i < 4; i++) {
      el('rect', { x: cx - 62 + i * C, y: PY, width: C, height: C, fill: FILL.q, 'class': 'box' }, grp);
      qv.push(el('text', { x: cx - 62 + i * C + C / 2, y: PY + 16, 'class': 'cell', fill: '#fff' }, grp));
    }
    for (var i2 = 0; i2 < 4; i2++) {
      el('rect', { x: cx + 30, y: PY + i2 * C, width: C, height: C, fill: FILL.k, 'class': 'box' }, grp);
      el('text', { x: cx + 30 + C / 2, y: PY + i2 * C + 16, 'class': 'cell', fill: '#111' }, grp, K[j][i2]);
    }
    el('text', { x: cx - 34, y: 440, 'text-anchor': 'middle', 'font-size': 20, 'class': 'ink' }, grp, '=');
    el('rect', { x: cx - 18, y: 410, width: 36, height: 36, fill: FILL.s, 'class': 'box' }, grp);
    var sv = el('text', { x: cx, y: 433, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, grp);
    var sSub = sym(grp, cx, 468, 's', '', { size: 15, w: 170 });
    var exp = texLabel(grp, cx, 490, '', { size: 12.5, color: '#5E5850', w: 176 });
    return { g: grp, ring: ring, qSub: qSub, qv: qv, sv: sv, sSub: sSub, exp: exp };
  });

  el('rect', { x: 8, y: 508, width: 1064, height: 58, rx: 12, fill: 'var(--band)', stroke: 'var(--gold)', 'stroke-width': 1.5 }, g('band'));
  el('text', { x: 22, y: 512, 'font-size': 14, 'font-weight': 700, fill: 'var(--gold)', 'class': 'halo' }, g('band'), 'softmax');
  var B = W.map(function (w, j) {
    var cx = CX[j];
    texLabel(g('rowB'), cx - 24, 542, '$s/\\sqrt{' + D + '} =$', { size: 14, anchor: 'end', w: 90 });
    el('rect', { x: cx - 18, y: 519, width: 36, height: 36, fill: FILL.s, 'class': 'box' }, g('rowB'));
    return el('text', { x: cx, y: 542, 'class': 'cell', fill: '#fff' }, g('rowB'));
  });
  var Cc = W.map(function (w, j) {
    var cx = CX[j];
    el('line', { x1: cx, y1: 570, x2: cx, y2: 598, stroke: 'var(--ink)', 'stroke-width': 1.6, 'marker-end': 'url(#sas-arr)' }, g('rowC'));
    var sub = sym(g('rowC'), cx - 24, 626, 'a', '', { anchor: 'end', size: 15, tail: ' =', w: 150 });
    el('rect', { x: cx - 18, y: 602, width: 36, height: 36, fill: FILL.a, 'class': 'box' }, g('rowC'));
    var v = el('text', { x: cx, y: 625, 'class': 'cell', fill: '#fff', 'font-weight': 700, 'font-size': 12.5 }, g('rowC'));
    return { sub: sub, v: v };
  });

  // ---- controls (same contract as the shared stage driver) ----
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  buttons.forEach(function (b, j) {
    b.setAttribute('aria-label', 'Query алынатын сөз: «' + W[j] + '»');
    b.addEventListener('click', function () { setQuery(j); });
  });
  for (var t = 0; t < N; t++) progress.appendChild(document.createElement('i'));
  var ticks = Array.prototype.slice.call(progress.querySelectorAll('i'));

  // ---- formulas ----
  var texWord = function (w) { return String(w).split(',').map(wtex).join(','); };
  var lastTex = '';
  function setFormula(tex) {
    if (!mathEl) return;
    lastTex = tex || '';
    if (!lastTex) { mathEl.hidden = true; mathEl.setAttribute('data-tex', ''); return; }
    mathEl.hidden = false;
    mathEl.setAttribute('data-tex', lastTex);
    if (window.katex) {
      try {
        window.katex.render(lastTex.replace(/(\d),(\d\d)/g, '$1{,}$2'), mathEl, { throwOnError: false, displayMode: true, strict: 'ignore' });
        mathEl.dataset.rendered = '1';
        return;
      } catch (e) { /* fall through */ }
    }
    mathEl.textContent = lastTex;
  }
  window.addEventListener('load', function () {
    if (lastTex && window.katex && mathEl.dataset.rendered !== '1') setFormula(lastTex);
  });

  // ---- render ----
  var step = 0, qi = 0, px = CX[0];

  function geom() {
    point.setAttribute('cx', px);
    links.forEach(function (l, j) {
      l.setAttribute('x1', CX[j]);
      l.setAttribute('y1', TOP + 30);
      l.setAttribute('x2', px);
      l.setAttribute('y2', PT);
    });
  }

  function render() {
    var r = calc(qi), q = W[qi], st = step;
    var amax = Math.max.apply(null, r.a), best = r.a.indexOf(amax);

    pairs.forEach(function (p, j) {
      var shown = st >= 2 || j <= st, cur = st < 2 && j === st;
      p.qSub.put(q);
      p.sSub.put(q + ',' + W[j]);
      Q[qi].forEach(function (v, i) { p.qv[i].textContent = v; });
      p.g.style.opacity = shown ? 1 : 0.12;
      p.sv.textContent = shown ? r.s[j] : '?';
      p.ring.style.opacity = cur ? 1 : 0;
      p.exp.set('$' + Q[qi].map(function (v, i) { return v + '\\cdot ' + K[j][i]; }).join('+') + ' = ' + r.s[j] + '$');
      p.exp.style.opacity = cur ? 1 : 0;
      B[j].textContent = fmt(r.sc[j]);
      Cc[j].sub.put(q + ',' + W[j]);
      Cc[j].v.textContent = f2(r.a[j]);
      wl[j].textContent = f2(r.a[j]);
    });

    g('rowB').style.opacity = st >= 3 ? 1 : 0;
    g('band').style.opacity = st >= 4 ? 1 : 0;
    g('rowC').style.opacity = st >= 4 ? 1 : 0;
    g('weights').style.opacity = st === 5 ? 1 : 0;

    links.forEach(function (l, j) {
      var w = 1.7, c = 'var(--ink)', o = 0.65;
      if (st < 2) {
        if (j === st) { w = 2.8; o = 1; } else { c = 'var(--faint)'; o = 1; }
      } else if (st === 5) {
        w = 1 + 10 * r.a[j];
        o = 0.25 + 0.75 * r.a[j] / amax;
      }
      l.style.strokeWidth = w;
      l.setAttribute('stroke', c);
      l.style.opacity = o;
    });

    qw.forEach(function (tx, j) {
      tx.setAttribute('fill', j === qi ? 'var(--blue)' : 'var(--ink)');
      tx.setAttribute('font-weight', j === qi ? '700' : '400');
    });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === qi)); });

    var Q_ = esc(q), kicker, title, text, tex;
    if (st < 2) {
      var j0 = st, k0 = W[j0], K_ = esc(k0);
      kicker = 'Қадам ' + (st + 1) + ' · «' + Q_ + '» → «' + K_ + '»';
      title = 'Баға: «' + Q_ + '» → «' + K_ + '»';
      text = j0 === 0
        ? 'Query алынатын сөз: «' + Q_ + '» (жол), key алынатын сөз: «' + K_ + '» (баған). Олардың скаляр көбейтіндісі бір сан береді, ол баға ' + inl('s') + ': компоненттерді жұп-жұбымен көбейтіп, қосамыз.' + (j0 === qi ? ' Сөз өзімен де салыстырылады.' : '')
        : 'Query сол күйінде, key басқа, енді ол мына сөзден: «' + K_ + '». Key query-ге неғұрлым жақсы сәйкес келсе, баға соғұрлым үлкен.' + (j0 === qi ? ' Мұнда бұл сұраныс сөзінің өз key векторы.' : '');
      tex = 's_{' + texWord(q + ',' + k0) + '} = q_{' + texWord(q) + '} \\cdot k_{' + texWord(k0) + '} = '
          + Q[qi].map(function (v, i) { return v + '\\cdot ' + K[j0][i]; }).join(' + ') + ' = ' + r.s[j0];
    } else if (st === 2) {
      kicker = '3-қадам · барлық алты баға';
      title = 'Барлық алты баға, сұраныс: «' + Q_ + '»';
      text = 'Дәл сол есепті қалған key векторлары үшін қайталаймыз: «итті», «бұл», «үйде», «&lt;eos&gt;». Query өзгермейді. Алты «шикі» баға шықты, сөздің өзін қоса, әр позицияға біреуден. Олар нормаланбаған, қосындысы кез келген сан болуы мүмкін.';
      tex = 's_{' + texWord(q) + '\\text{,j}} = [ ' + r.s.join(' ; ') + ' ]';
    } else if (st === 3) {
      kicker = '4-қадам · масштабтау';
      title = 'Бөлгіш: ' + inl('\\sqrt{d_k}');
      text = 'Әр бағаны мына санға бөлеміз: ' + inl('\\sqrt{d_k}') + '. Мұнда ' + inl('q') + ' және ' + inl('k') + ' векторларының өлшемі 4, бөлгіш 2. Өлшем үлкен болғанда скаляр көбейтінділер өседі, softmax тым «өткір» болып, градиенттер жойылуға жақындайды; бөлу мұны тежейді.';
      tex = 's_{' + texWord(q) + '\\text{,j}} / \\sqrt{4} = [ ' + r.sc.map(fmt).join(' ; ') + ' ]';
    } else if (st === 4) {
      kicker = '5-қадам · softmax';
      title = 'Softmax → attention салмақтары';
      text = 'Softmax әр масштабталған бағаның экспонентасын алып, экспоненталар қосындысына бөледі. Салмақтар ' + inl('a') + ' оң сандар болады, қосындысы 1. Бұл үлестірім мына сөздің зейінін көрсетеді: «' + Q_ + '». Зейін барлық алты позицияға бөлінеді.';
      tex = 'a_{' + texWord(q) + '\\text{,j}} = \\exp(s_{' + texWord(q) + '\\text{,j}}/\\sqrt{d_k}) / \\sum _{k} \\exp(s_{' + texWord(q) + '\\text{,k}}/\\sqrt{d_k}) = [ ' + r.a.map(f2).join(' ; ') + ' ]';
    } else {
      kicker = '6-қадам · байланыстардағы салмақтар';
      title = 'Байланыстардағы салмақтар';
      text = 'Үзік сызықтың жуандығы енді салмаққа пропорционал: «' + Q_ + '» сөзі бәрінен көп мына сөзге қарайды: «' + esc(W[best]) + '» (' + inl('a = ' + f2(amax).replace(',', '{,}')) + '). Осы салмақтармен value векторлары қосылып, шығыс вектор алынады: ' + inl('o_{' + wtex(q) + '}') + ' (әр сөздің шығысы туралы схемада көрсетілген вектор). Басқа сөзді таңдаңыз: query өзгереді, key векторлары сол күйінде қалады.';
      tex = 'o_{' + texWord(q) + '} = \\sum _{j} a_{' + texWord(q) + '\\text{,j}} \\cdot v_{j}, \\sum _{j} a_{' + texWord(q) + '\\text{,j}} = 1';
    }

    if (kickerEl) kickerEl.innerHTML = kicker;
    if (titleEl) titleEl.innerHTML = title;
    if (textEl) textEl.innerHTML = text;
    if (titleEl) renderInl(titleEl);
    if (textEl) renderInl(textEl);
    setFormula(tex);

    svg.setAttribute('aria-label', 'Self-attention: бағалар мен салмақтар, сұраныс сөзі: «' + q + '». Жоғарыда алты кілт сөз, төменде үзік сызықтармен байланысқан сұраныс сөзі. Олардың астында query мен key жұптары, скаляр көбейтінділері, масштабталған бағалары және softmax-тан кейінгі салмақтары.');
    ticks.forEach(function (tick, i) { tick.classList.toggle('done', i <= st); });
    counter.textContent = (st + 1) + ' / ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Басынан ↺' : 'Келесі →';
  }

  function move(delta) {
    var target = step + delta;
    if (target < 0) return;
    if (target >= N) target = 0;
    step = target;
    render();
  }
  function setQuery(i) {
    if (i === qi) return;
    qi = i;
    px = CX[i];
    geom();
    render();
  }

  prevBtn.addEventListener('click', function () { move(-1); });
  nextBtn.addEventListener('click', function () { move(1); });
  stage.addEventListener('keydown', function (event) {
    if (event.altKey || event.ctrlKey || event.metaKey) return;
    if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
    if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
  });

  geom();
  render();
})();
</script>

<p class="stage-hint">Сөзді бассаңыз, ол сұранысқа айналып, бағалар қайта есептеледі; қадамдар батырмалармен немесе ← → пернелерімен ауысады.</p><div class="callout-red">
<strong><span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлмесек не болады:</strong> біздің мысалда «көрді» салмағы 0,39-дан 0,66-ға дейін өсіп, үлестірім өткірлене түсер еді. Өлшем өскен сайын бұл әсер күшейеді: компоненттері стандартты қалыпты үлестірімнен алынған кездейсоқ q мен k үшін <span class="math-inline" data-tex="q \cdot k"></span> шашырауы <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне тең: <span class="math-inline" data-tex="d_k = 4"></span> болғанда шамамен 2, <span class="math-inline" data-tex="d_k = 64"></span> болғанда 8, <span class="math-inline" data-tex="d_k = 512"></span> болғанда 22,6. Мұндай бағалардан алынған softmax one-hot дерлік болады да, қалған позициялар бойынша градиенттер жойылады. <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлу шашырауды бірге қайтарады.
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> <span class="math-inline" data-tex="a_{ij}"></span> салмағы масштабталған <span class="math-inline" data-tex="q_i \cdot k_j / \sqrt{d_k}"></span> бағасының softmax мәніне тең; әр позицияның салмақтар жолы оң сандардан тұрады және қосындысы 1.
</div><hr/><h2 id="part-8">8-бөлім. o шығысына дейінгі толық жол</h2><p>
  Бөліктерді біріктірейік: таңдалған сөз үшін бағаларды есептейміз, оларды салмақтарға айналдырамыз және value векторларын осы салмақтармен қосамыз. Бұл 3 және 5-бөлімдердегі салмақталған қосындының өзі, тек енді салмақтар берілмейді, есептеледі:
</p><div class="math-display" data-tex="o_i = \sum_{j} \operatorname{softmax}_j\!\left(\frac{q_i \cdot k_j}{\sqrt{d_k}}\right) v_j"></div><div class="stage" id="stageSaFull" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaFull" viewBox="0 0 1080 770" role="img" aria-label="Жоғарыда алты сөздің кіріс векторлары және сұраныс сөзінен шығатын байланыстар. Төменде әр позиция үшін: q мен k жұбы, баға, softmax-тан кейінгі салмақ, value. Оң жақта value векторларының салмақталған қосындысы ретінде o шығыс векторы.">
  <style>
    #svgSaFull{--ink:#111;--muted:#5E5850;--card:#fff;--blue:#3576C0;--gold:#C29E08;--band:#FFF3F2;font-family:Helvetica,Arial,sans-serif}
    #svgSaFull .ink{fill:var(--ink)}
    #svgSaFull .muted{fill:var(--muted)}
    #svgSaFull .box{stroke:#111;stroke-width:1.6}
    #svgSaFull .cell{fill:#111;font-size:12px;text-anchor:middle}
    #svgSaFull .qword{cursor:pointer}
    #svgSaFull .halo{paint-order:stroke;stroke:var(--card);stroke-width:5px;stroke-linejoin:round}
  </style>
  <defs><marker id="saf-arr" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"></path></marker></defs>
  <g data-g="top"></g>
  <g data-g="links"></g>
  <g data-g="point"></g>
  <g data-g="pairs"></g>
  <g data-g="rowS"></g>
  <g data-g="band"></g>
  <g data-g="rowW"></g>
  <g data-g="out"></g>
  <g data-g="strip"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Сұраныс болатын сөзді таңдаңыз">
    <button type="button" data-token="0" aria-pressed="true" aria-label="«Ол» сөзінің query векторы">Ол</button>
    <button type="button" data-token="1" aria-pressed="false" aria-label="«көрді» сөзінің query векторы">көрді</button>
    <button type="button" data-token="2" aria-pressed="false" aria-label="«итті» сөзінің query векторы">итті</button>
    <button type="button" data-token="3" aria-pressed="false" aria-label="«бұл» сөзінің query векторы">бұл</button>
    <button type="button" data-token="4" aria-pressed="false" aria-label="«үйде» сөзінің query векторы">үйде</button>
    <button type="button" data-token="5" aria-pressed="false" aria-label="«&lt;eos&gt;» сөзінің query векторы">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live" aria-live="polite" aria-atomic="true">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaFull');
  if (!stage) return;
  var svg = stage.querySelector('.stage-figure svg');
  if (!svg) return;

  var NS = 'http://www.w3.org/2000/svg';
  var G = function (name) { return svg.querySelector('[data-g="' + name + '"]'); };

  // ── data & geometry (verbatim from the original mini-page) ──────────────
  var W = ['Ол', 'көрді', 'итті', 'бұл', 'үйде', '<eos>'], M = W.length, N = 6;
  var Q = [[0,2,0,1],[1,0,2,0],[0,2,0,0],[0,0,0,2],[0,0,2,1],[1,1,1,1]];
  var K = [[2,0,0,1],[0,2,0,0],[0,1,2,0],[0,0,1,2],[1,0,0,2],[0,0,0,1]];
  var V = [[1,0,0,1],[0,2,0,0],[0,0,2,1],[1,0,1,0],[0,1,1,2],[0,0,0,1]];
  var D = 4, R = Math.sqrt(D), C = 20, TOP = 150, PT = 228;
  var CX = function (i) { return 75 + 150 * i; };
  var F = { x:'#3576C0', q:'#3576C0', k:'#C29E08', s:'#C29E08', a:'#C29E08', v:'#C30B0A', z:'#C30B0A' };
  var f2 = function (x) { return x.toFixed(2).replace('.', ','); };
  var esc = function (t) { return String(t).replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, a, p, t) {
    a = recolor(tag, a);
    var n = document.createElementNS(NS, tag);
    for (var k in a) n.setAttribute(k, a[k]);
    if (t != null) n.textContent = t;
    p.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function stripes(p, x, y, w, h, fill) {
    var g = el('g', {}, p);
    el('rect', { x: x - w / 2, y: y, width: w, height: h, fill: fill, 'class': 'box' }, g);
    for (var i = 1; i < 4; i++) {
      el('line', { x1: x - w / 2 + 1, x2: x + w / 2 - 1, y1: y + h * i / 4, y2: y + h * i / 4, stroke: fill, 'stroke-opacity': 0.45, 'stroke-width': 1.4 }, g);
    }
    return g;
  }
  function calc(qi) {
    var s = K.map(function (k) { return k.reduce(function (a, v, i) { return a + v * Q[qi][i]; }, 0); });
    var e = s.map(function (x) { return Math.exp(x / R); });
    var z = e.reduce(function (a, b) { return a + b; }, 0);
    var a = e.map(function (x) { return x / z; });
    return { s: s, a: a, out: [0,1,2,3].map(function (d) {
      return a.reduce(function (acc, w, j) { return acc + w * V[j][d]; }, 0);
    }) };
  }

  // ── build the static scaffolding ────────────────────────────────────────
  var top = G('top'), qw = [];
  W.forEach(function (w, j) {
    el('text', { x: CX(j), y: 22, 'text-anchor': 'middle', 'font-size': 19, 'class': 'ink' }, top, w);
    stripes(top, CX(j), 32, 22, 78, F.x);
    el('text', { x: CX(j), y: 140, 'text-anchor': 'middle', 'font-size': 21, 'class': 'ink' }, top, w);
    var t = el('text', { x: CX(j), y: 262, 'text-anchor': 'middle', 'font-size': 21, 'class': 'qword' }, top, w);
    t.addEventListener('click', function () { stopCycle(); setQuery(j); });
    qw.push(t);
  });
  texLabel(top, 990, 22, 'кірістер $x$', { size: 14, color: '#5E5850', w: 120 });
  el('text', { x: 990, y: 140, 'text-anchor': 'middle', 'font-size': 14, 'class': 'muted' }, top, 'keys / values');
  el('text', { x: 990, y: 262, 'text-anchor': 'middle', 'font-size': 14, 'class': 'muted' }, top, 'query');

  var links = W.map(function () {
    return el('line', { 'class': 'link', 'stroke-dasharray': '6 5', stroke: 'var(--ink)' }, G('links'));
  });
  var point = el('circle', { r: 4.5, cy: PT, fill: 'var(--blue)' }, G('point'));

  // пары q · k
  var P = W.map(function (w, j) {
    var cx = CX(j), g = G('pairs');
    var qSub = sym(g, cx - 12, 300, 'q', W[0], { size: 15, w: 96 });
    sym(g, cx + 36, 300, 'k', w, { anchor: 'start', size: 14, w: 80 });
    var qv = [], i;
    for (i = 0; i < 4; i++) {
      el('rect', { x: cx - 52 + i * C, y: 310, width: C, height: C, fill: F.q, 'class': 'box' }, g);
      qv.push(el('text', { x: cx - 42 + i * C, y: 324, 'class': 'cell', fill: '#fff' }, g));
    }
    for (i = 0; i < 4; i++) {
      el('rect', { x: cx + 32, y: 310 + i * C, width: C, height: C, fill: F.k, 'class': 'box' }, g);
      el('text', { x: cx + 42, y: 324 + i * C, 'class': 'cell', fill: '#111' }, g, K[j][i]);
    }
    el('line', { x1: cx, y1: 394, x2: cx, y2: 414, stroke: 'var(--ink)', 'stroke-width': 1.5, 'marker-end': 'url(#saf-arr)' }, g);
    return { qSub: qSub, qv: qv };
  });

  // оценки
  var S = W.map(function (w, j) {
    var cx = CX(j), g = G('rowS');
    texLabel(g, cx - 22, 442, '$s =$', { size: 14, anchor: 'end', w: 50 });
    el('rect', { x: cx - 16, y: 420, width: 32, height: 32, fill: F.s, 'class': 'box' }, g);
    return el('text', { x: cx, y: 441, 'class': 'cell', fill: '#fff', 'font-weight': 700, 'font-size': 13 }, g);
  });

  // softmax
  el('rect', { x: 8, y: 466, width: 880, height: 56, rx: 12, fill: 'var(--band)', stroke: 'var(--gold)', 'stroke-width': 1.5 }, G('band'));
  var bandLbl = texLabel(G('band'), 124, 470, '$\\operatorname{softmax}(s/\\sqrt{4})$', { size: 14, weight: 700, color: '#C29E08', anchor: 'start', w: 150 });
  var bandWrap = bandLbl.fo.querySelector('div > span');
  bandWrap.style.background = 'var(--card)';
  bandWrap.style.padding = '0 4px';
  var A = W.map(function (w, j) {
    var cx = CX(j), g = G('band');
    el('line', { x1: cx, y1: 454, x2: cx, y2: 474, stroke: 'var(--ink)', 'stroke-width': 1.5, 'marker-end': 'url(#saf-arr)' }, g);
    var sub = sym(g, cx - 22, 502, 'a', '', { anchor: 'end', size: 14, tail: ' =', w: 128 });
    el('rect', { x: cx - 16, y: 478, width: 32, height: 32, fill: F.a, 'class': 'box' }, g);
    return { sub: sub, v: el('text', { x: cx, y: 499, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, g) };
  });

  // взвешенные values
  var Wv = W.map(function (w, j) {
    var cx = CX(j), g = G('rowW'), i;
    el('line', { x1: cx - 14, y1: 524, x2: cx - 14, y2: 568, stroke: 'var(--ink)', 'stroke-width': 1.5, 'marker-end': 'url(#saf-arr)' }, g);
    el('rect', { x: cx - 30, y: 574, width: 32, height: 32, fill: F.a, 'class': 'box' }, g);
    var av = el('text', { x: cx - 14, y: 595, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, g);
    el('text', { x: cx + 12, y: 595, 'text-anchor': 'middle', 'font-size': 14, 'class': 'ink' }, g, '·');
    sym(g, cx + 30, 562, 'v', w, { size: 14, w: 90 });
    for (i = 0; i < 4; i++) {
      el('rect', { x: cx + 20, y: 570 + i * C, width: C, height: C, fill: F.v, 'class': 'box' }, g);
      el('text', { x: cx + 30, y: 584 + i * C, 'class': 'cell', fill: '#111' }, g, V[j][i]);
    }
    el('text', { x: cx + 75, y: 620, 'text-anchor': 'middle', 'font-size': 22, 'class': 'ink' }, g, j < M - 1 ? '+' : '=');
    return av;
  });

  // выход
  var og = G('out'), zSub = sym(og, 965, 556, 'o', W[0], { size: 17, w: 110 }), zv = [];
  for (var zi = 0; zi < 4; zi++) {
    el('rect', { x: 940, y: 566 + zi * 24, width: 50, height: 24, fill: F.z, 'class': 'box' }, og);
    zv.push(el('text', { x: 965, y: 582 + zi * 24, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, og));
  }

  // полоса всех выходов
  var sg = G('strip');
  el('text', { x: 8, y: 700, 'font-size': 14, 'class': 'muted' }, sg, 'Барлық позицияның шығыстары:');
  var chips = W.map(function (w, j) {
    var cx = CX(j), g = el('g', {}, sg);
    el('rect', { x: cx - 30, y: 712, width: 60, height: 30, rx: 6, fill: F.z, 'class': 'box' }, g);
    texLabel(g, cx, 731, '$o_{' + wtex(w) + '}$', { size: 14, color: '#111111', w: 60 });
    return g;
  });
  var chipRing = el('rect', { y: 707, width: 70, height: 40, rx: 9, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 2 }, sg);

  // ── stage chrome (this script owns prev/next, counter and progress) ─────
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kicker = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var mathEl = stage.querySelector('.math-display');

  var ticks = [];
  for (var t1 = 0; t1 < N; t1++) ticks.push(progress.appendChild(document.createElement('i')));

  buttons.forEach(function (b, j) {
    b.addEventListener('click', function () { stopCycle(); setQuery(j); });
  });

  function setFormula(tex) {
    if (!mathEl) return;
    if (!tex) { mathEl.hidden = true; mathEl.removeAttribute('data-tex'); return; }
    mathEl.hidden = false;
    mathEl.setAttribute('data-tex', tex);
    mathEl.dataset.rendered = '';
    if (window.katex) {
      try {
        window.katex.render(tex.replace(/(\d),(\d\d)/g, '$1{,}$2'), mathEl, { throwOnError: false, displayMode: true, strict: 'ignore' });
        mathEl.dataset.rendered = '1';
        return;
      } catch (e) { /* fall through */ }
    }
    mathEl.textContent = tex;
  }
  window.addEventListener('load', function () {
    if (mathEl && mathEl.dataset.rendered !== '1') setFormula(mathEl.getAttribute('data-tex'));
  });

  // ── state ──────────────────────────────────────────────────────────────
  var step = 0, qi = 0, px = CX(0), frame = 0, timer = 0;
  var done = {};
  var reduced = function () { return matchMedia('(prefers-reduced-motion: reduce)').matches; };

  function geom() {
    point.setAttribute('cx', px);
    links.forEach(function (l, j) {
      l.setAttribute('x1', CX(j)); l.setAttribute('y1', TOP + 2);
      l.setAttribute('x2', px);    l.setAttribute('y2', PT);
    });
    chipRing.setAttribute('x', px - 35);
  }

  // A word as a TeX subscript. «<eos>» can't sit inside \text{}, so it gets
  // real math-mode angle brackets instead.
  var twx = wtex;
  var list = function (arr) { return '[\\; ' + arr.join(' \\;;\\; ') + ' \\;]'; };

  function render() {
    var r = calc(qi), q = W[qi], Qe = esc(q), st = step;
    var amax = Math.max.apply(null, r.a), best = r.a.indexOf(amax);

    P.forEach(function (p) {
      p.qSub.put(q);
      Q[qi].forEach(function (v, i) { p.qv[i].textContent = v; });
    });
    S.forEach(function (t, j) { t.textContent = r.s[j]; });
    A.forEach(function (x, j) { x.sub.put(q + ',' + W[j]); x.v.textContent = f2(r.a[j]); });
    Wv.forEach(function (t, j) { t.textContent = f2(r.a[j]); });
    zSub.put(q);
    zv.forEach(function (t, i) { t.textContent = f2(r.out[i]); });

    var vis = [['pairs',1],['rowS',1],['band',2],['rowW',3],['out',4],['strip',5]];
    vis.forEach(function (pair) { G(pair[0]).style.opacity = st >= pair[1] ? 1 : 0.1; });
    G('strip').style.opacity = st >= 5 ? 1 : 0;
    chips.forEach(function (c, j) { c.style.opacity = done[j] ? 1 : 0.15; });
    chipRing.style.opacity = st >= 5 ? 1 : 0;

    links.forEach(function (l, j) {
      var w = 1.7, o = 0.7;
      if (st >= 2) { w = 1 + 9 * r.a[j]; o = 0.25 + 0.75 * r.a[j] / amax; }
      l.style.strokeWidth = w; l.style.opacity = o;
    });
    qw.forEach(function (t, j) {
      t.setAttribute('fill', j === qi ? 'var(--blue)' : 'var(--ink)');
      t.setAttribute('font-weight', j === qi ? '700' : '400');
    });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === qi)); });

    var qt = twx(q), qs = qt + '\\text{,j}';
    var T = [
      ['1-қадам · кірістер мен байланыстар', 'Кірістер мен байланыстар',
       'Барлық алты кіріс вектор орнында қалады. Таңдалған сөз: «' + Qe + '». Оның query векторы барлық позицияның, соның ішінде өзінің де key векторымен салыстырылады. Үзік сызықтар осы байланыстарды көрсетеді.',
       'q_{' + qt + '} = x_{' + qt + '}W_q,\\quad k_{j} = x_{j}W_k,\\quad v_{j} = x_{j}W_v'],
      ['2-қадам · q·k бағалары', 'q · k бағалары',
       'Бір ғана ' + inl('q_{' + qt + '}') + ' әр позицияның key векторына скаляр көбейтіледі. Алты баға шығады: ' + inl('s') + '. Олар әр позицияның мына сұранысқа қаншалықты сәйкес келетінін көрсетеді: «' + Qe + '».',
       's_{' + qs + '} = q_{' + qt + '} \\cdot k_{j} = ' + list(r.s)],
      ['3-қадам · softmax', 'Softmax → салмақтар',
       'Бағаларды мына санға бөлеміз: ' + inl('\\sqrt{d_k} = 2') + '. Содан кейін softmax-тан өткіземіз. Салмақтар ' + inl('a') + ' оң сандар, қосындысы 1. Үзік сызықтың жуандығы енді салмаққа сәйкес: «' + Qe + '» сөзі бәрінен көп мына сөзге қарайды: «' + esc(W[best]) + '».',
       'a_{' + qs + '} = \\operatorname{softmax}( s_{' + qs + '} / \\sqrt{4} ) = ' + list(r.a.map(f2))],
      ['4-қадам · салмақтар × values', 'Салмақтар value векторларын көбейтеді',
       'Әр салмақ ' + inl('a_{' + qt + ',j}') + ' өз позициясының value векторына көбейтіледі: ' + inl('v_j') + '. Салмағы үлкен позиция нәтижеге көбірек үлес қосады, салмағы кішісі ештеңе қоспайды дерлік.',
       f2(amax) + ' \\cdot v_{' + twx(W[best]) + '} \\;\\; \\text{(ең үлкен үлес)}'],
      ['5-қадам · қосынды = шығыс', 'Қосынды шығысқа тең: ' + inl('o_{' + qt + '}'),
       'Барлық алты позицияның салмақталған value векторларын қосып, шығыс векторды аламыз: ' + inl('o_{' + qt + '}') + '. Бұл сөздің жаңа көрінісі: «' + Qe + '». Ол бүкіл сөйлемнің контексін ескереді.',
       'o_{' + qt + '} = \\sum_{j} a_{' + qs + '} \\cdot v_{j} = ' + list(r.out.map(f2))],
      ['6-қадам · әр сөз үшін', 'Әр сөз үшін дәл осылай',
       'Тек query өзгереді, key мен value векторлары сол күйінде. Әр позиция өз шығысын алады. Схемада сөздер кезекпен ауысады, ал төменде дайын векторлар жиналады: ' + inl('o') + '. Модельде алты шығыстың бәрі бір мезгілде есептеледі.',
       'O = \\operatorname{softmax}( Q K^{\\top} / \\sqrt{d_k} )\\, V']
    ][st];

    kicker.textContent = T[0];
    titleEl.innerHTML = T[1];
    textEl.innerHTML = T[2];
    renderInl(titleEl); renderInl(textEl);
    setFormula(T[3]);

    counter.textContent = (st + 1) + ' / ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Басынан ↺' : 'Келесі →';
    ticks.forEach(function (tick, index) { tick.classList.toggle('done', index <= st); });
    svg.setAttribute('aria-label', 'Self-attention: шығыс, таңдалған сөз: «' + q + '». Жоғарыда алты сөздің кіріс векторлары және сұраныс сөзінен шығатын байланыстар. Төменде әр позиция үшін: q мен k жұбы, баға, softmax-тан кейінгі салмақ, value. Оң жақта value векторларының салмақталған қосындысы ретінде o шығыс векторы.');
  }

  function setQuery(i) {
    if (step >= 4) done[i] = true;
    if (i === qi) { render(); return; }
    var from = px, to = CX(i);
    qi = i;
    render();
    cancelAnimationFrame(frame);
    if (reduced()) { px = to; geom(); return; }
    var t0 = performance.now();
    var tick = function (now) {
      var t = Math.min(1, (now - t0) / 550), e = t * t * (3 - 2 * t);
      px = from + (to - from) * e;
      geom();
      if (t < 1) frame = requestAnimationFrame(tick);
    };
    frame = requestAnimationFrame(tick);
  }
  function stopCycle() { clearTimeout(timer); timer = 0; }
  function cycle() {
    done = {};
    if (reduced()) { W.forEach(function (w, j) { done[j] = true; }); render(); return; }
    var j = 0;
    var run = function () {
      setQuery(j); j++;
      if (j < M) timer = setTimeout(run, 1300); else timer = 0;
    };
    run();
  }
  function go(i) {
    if (i < 0 || i >= N) return;
    stopCycle();
    step = i;
    if (step >= 4) done[qi] = true;
    render();
    if (step === 5) cycle();
  }

  nextBtn.addEventListener('click', function () { go((step + 1) % N); });
  prevBtn.addEventListener('click', function () { go(step - 1); });
  stage.addEventListener('keydown', function (e) {
    if (e.altKey || e.ctrlKey || e.metaKey) return;
    if (e.key === 'ArrowRight') { e.preventDefault(); go(Math.min(step + 1, N - 1)); }
    else if (e.key === 'ArrowLeft') { e.preventDefault(); go(Math.max(step - 1, 0)); }
  });

  geom();
  render();
})();
</script>

<p class="stage-hint">Сөзді басып, оның <span class="math-inline" data-tex="o"></span> шығысына дейінгі бүкіл жолды қараңыз; қадамдар батырмалармен немесе ← → пернелерімен ауысады.</p><div class="worked-example">
<div class="worked-label">Сандық мысал · «Ол» сөзінің шығысы</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Орнына қоямыз</span>
<div class="math-display worked-math" data-tex="o_{\text{Ол}} = 0{,}09\,v_{\text{Ол}} + 0{,}39\,v_{\text{көрді}} + 0{,}14\,(v_{\text{итті}} + v_{\text{бұл}} + v_{\text{үйде}}) + 0{,}09\,v_{\text{eos}}"></div>
</div>
<div class="worked-cell worked-result">
<span>Нәтиже</span>
<div class="math-display worked-math" data-tex="o_{\text{Ол}} = (0{,}23;\ 0{,}93;\ 0{,}58;\ 0{,}61)"></div>
</div>
</div>
<div class="worked-trace">
<div class="worked-trace-title">Көрнекі екі компонент</div>
<div class="worked-trace-row">
<div class="worked-trace-name"><span class="math-inline" data-tex="o_{\text{Ол}}[2]"></span></div>
<div class="math-display worked-trace-math" data-tex="0{,}39\cdot2 + 0{,}14\cdot1 = 0{,}93"></div>
<div class="worked-trace-note">компоненттің 84%-ы «көрді» сөзінен келді</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name"><span class="math-inline" data-tex="o_{\text{Ол}}[3]"></span></div>
<div class="math-display worked-trace-math" data-tex="0{,}14\cdot(2 + 1 + 1) = 0{,}58"></div>
<div class="worked-trace-note">үш сөздің салмағы бірдей 0,14, әрқайсысының үлесі өз value мәніне пропорционал</div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> «Ол» сөзінің өз value векторы <code>(1, 0, 0, 1)</code>, ал жаңа көрінісінде ең үлкені екінші компонент, ол «көрді» сөзінен келген. Self-attention шығысы сөзді оның тұрған контексі арқылы сипаттайды.</p>
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> сөздің шығысы барлық сөздің value векторларының <span class="math-inline" data-tex="\operatorname{softmax}(q \cdot k/\sqrt{d_k})"></span> салмақтарымен алынған қосындысына тең. Басқа сөз үшін тек query өзгереді, key мен value векторлары сол күйінде.
</div><hr/><h2 id="part-9">9-бөлім. Self-attention-нің матрицалық түрі</h2><p>
  Алты сөздің есептері бір-біріне тәуелсіз, сондықтан олар матрицалармен жазылады. Кіріс векторларды <code>X</code> матрицасына жол-жолымен жинаймыз, сонда проекциялар, бағалар, салмақтар және шығыстар бүкіл сөйлем үшін бірден шығады:
</p><div class="math-display" data-tex="Q = XW_q,\quad K = XW_k,\quad V = XW_v, \qquad O = \operatorname{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right) V"></div><table class="shape-table">
<tr><th>Матрица</th><th>Пішін</th><th>i жолында не тұр</th></tr>
<tr><td><span class="math-inline" data-tex="X"></span></td><td><span class="math-inline" data-tex="6 \times d"></span></td><td><span class="math-inline" data-tex="i"></span> токенінің кіріс векторы</td></tr>
<tr><td><span class="math-inline" data-tex="Q,\ K,\ V"></span></td><td>6 × 4</td><td><span class="math-inline" data-tex="q_i,\ k_i,\ v_i"></span></td></tr>
<tr><td><span class="math-inline" data-tex="S = QK^{\top}"></span></td><td>6 × 6</td><td><span class="math-inline" data-tex="i"></span> сөзінің барлық сөзбен бағалары</td></tr>
<tr><td><span class="math-inline" data-tex="A = \operatorname{softmax}(S/\sqrt{4})"></span></td><td>6 × 6</td><td><span class="math-inline" data-tex="i"></span> сөзінің салмақтары, жол қосындысы = 1</td></tr>
<tr><td><span class="math-inline" data-tex="O = AV"></span></td><td>6 × 4</td><td><span class="math-inline" data-tex="o_i"></span> шығысы</td></tr>
</table><div class="stage" id="stageSaMatrix" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaMatrix" viewBox="0 0 1080 660" role="img" aria-label="Матрицалық түрдегі self-attention: X-тің Q, K және V проекциялары; Q мен транспонирленген K көбейтіндісі S бағалар матрицасын береді; жолдар бойынша softmax және V-ға көбейту O шығыс матрицасын береді">
  <style>
    svg { font-family: Helvetica, Arial, sans-serif; --ink: #111111; --muted: #5E5850; --card: #FFFFFF; --blue: #3576C0; }
    .ink { fill: var(--ink); }
    .muted { fill: var(--muted); }
    .cell { fill: #111111; font-size: 13px; text-anchor: middle; }
    .lab { font-size: 14px; fill: var(--muted); }
    .hit { cursor: pointer; }
    .hit:hover { stroke: #C29E08; stroke-width: 2; }
    .halo { paint-order: stroke; stroke: var(--card); stroke-width: 5px; stroke-linejoin: round; }
  </style>
  <defs>
    <marker id="sam-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0 1 L10 5 L0 9z" fill="var(--ink)"></path>
    </marker>
  </defs>
  <g data-g="A"></g>
  <g data-g="B"></g>
  <g data-g="C"></g>
  <g data-g="D"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Матрицаның жолын таңдаңыз">
    <button type="button" data-token="0" aria-pressed="true">Ол</button>
    <button type="button" data-token="1" aria-pressed="false">көрді</button>
    <button type="button" data-token="2" aria-pressed="false">итті</button>
    <button type="button" data-token="3" aria-pressed="false">бұл</button>
    <button type="button" data-token="4" aria-pressed="false">үйде</button>
    <button type="button" data-token="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaMatrix');
  if (!stage) return;
  var svg = stage.querySelector('.stage-figure svg');
  if (!svg) return;
  if (stage.dataset.ready === '1') return;
  stage.dataset.ready = '1';

  var NS = 'http://www.w3.org/2000/svg';
  var gA = svg.querySelector('[data-g="A"]');
  var gB = svg.querySelector('[data-g="B"]');
  var gC = svg.querySelector('[data-g="C"]');
  var gD = svg.querySelector('[data-g="D"]');
  var groups = [gA, gB, gC, gD];

  var wordRow = stage.querySelector('.word-row');
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kicker = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var mathEl = stage.querySelector('.math-display');

  // ---- data (verbatim from the original mini-page) ----
  var W = ['Ол', 'көрді', 'итті', 'бұл', 'үйде', '<eos>'], N = 6;
  var Q = [[0,2,0,1],[1,0,2,0],[0,2,0,0],[0,0,0,2],[0,0,2,1],[1,1,1,1]];
  var K = [[2,0,0,1],[0,2,0,0],[0,1,2,0],[0,0,1,2],[1,0,0,2],[0,0,0,1]];
  var V = [[1,0,0,1],[0,2,0,0],[0,0,2,1],[1,0,1,0],[0,1,1,2],[0,0,0,1]];
  var S = Q.map(function (q) { return K.map(function (k) { return k.reduce(function (a, v, i) { return a + v * q[i]; }, 0); }); });
  var A = S.map(function (r) {
    var e = r.map(function (x) { return Math.exp(x / 2); });
    var z = e.reduce(function (a, b) { return a + b; }, 0);
    return e.map(function (x) { return x / z; });
  });
  var H = A.map(function (a) {
    return [0, 1, 2, 3].map(function (d) {
      return a.reduce(function (acc, w, j) { return acc + w * V[j][d]; }, 0);
    });
  });
  var F = { x: '#3576C0', q: '#3576C0', k: '#C29E08', v: '#C30B0A', s: '#C29E08', a: '#C29E08', h: '#C30B0A' };
  var f2 = function (x) { return x.toFixed(2).replace('.', ','); };
  var esc = function (t) { return String(t).replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  var step = 0, sel = 0, col = S[0].indexOf(Math.max.apply(null, S[0]));

  // ---- svg helpers (verbatim geometry) ----
  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, a, p, t) {
    a = recolor(tag, a);
    var n = document.createElementNS(NS, tag);
    for (var k in a) n.setAttribute(k, a[k]);
    if (t != null) n.textContent = t;
    p.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function name(p, x, y, base, sub, sup, size, anchor) {
    return texLabel(p, x, y, '$' + base + (sup ? '^{\\top}' : '') + (sub ? '_{' + sub + '}' : '') + '$', { size: size || 22, anchor: anchor, w: 90 });
  }
  function brace(p, x1, x2, y, label, side) {
    side = side || 'top';
    var m = (x1 + x2) / 2, r = 8;
    if (side === 'top') {
      el('path', { d: 'M' + x1 + ' ' + (y + r) + ' Q' + x1 + ' ' + y + ' ' + (x1 + r) + ' ' + y + ' L' + (m - 6) + ' ' + y + ' Q' + m + ' ' + y + ' ' + m + ' ' + (y - 7) + ' Q' + m + ' ' + y + ' ' + (m + 6) + ' ' + y + ' L' + (x2 - r) + ' ' + y + ' Q' + x2 + ' ' + y + ' ' + x2 + ' ' + (y + r), fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.5 }, p);
      texLabel(p, m, y - 13, label, { size: 14, color: '#5E5850', w: 240 });
    } else {
      var y1 = x1, y2 = x2, x = y, mm = (y1 + y2) / 2, d = side === 'left' ? -1 : 1;
      el('path', { d: 'M' + (x - d * r) + ' ' + y1 + ' Q' + x + ' ' + y1 + ' ' + x + ' ' + (y1 + r) + ' L' + x + ' ' + (mm - 6) + ' Q' + x + ' ' + mm + ' ' + (x + d * 7) + ' ' + mm + ' Q' + x + ' ' + mm + ' ' + x + ' ' + (mm + 6) + ' L' + x + ' ' + (y2 - r) + ' Q' + x + ' ' + y2 + ' ' + (x - d * r) + ' ' + y2, fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.5 }, p);
      texLabel(p, x + d * 14, mm + 5, label, { size: 14, color: '#5E5850', anchor: side === 'left' ? 'end' : 'start', w: 140 });
    }
  }
  function contrast(fill) {
    return '#111';
  }
  function matrix(p, x, y, rows, cols, cw, ch, fill, vals, o) {
    o = o || {};
    var g = el('g', {}, p), cells = [], txt = [];
    for (var r = 0; r < rows; r++) {
      cells.push([]); txt.push([]);
      for (var c = 0; c < cols; c++) {
        var rc = el('rect', { x: x + c * cw, y: y + r * ch, width: cw, height: ch, fill: fill, stroke: '#111', 'stroke-width': 1, 'class': o.hit ? 'hit' : '' }, g);
        cells[r].push(rc);
        if (o.hit) (function (rr, cc) { rc.addEventListener('click', function () { o.hit(rr, cc); }); })(r, c);
        if (vals) {
          var t = el('text', { x: x + c * cw + cw / 2, y: y + r * ch + ch / 2 + 4.5, 'class': 'cell', fill: contrast(fill), 'pointer-events': 'none' }, g, vals[r][c]);
          txt[r].push(t);
        }
      }
    }
    el('rect', { x: x, y: y, width: cols * cw, height: rows * ch, fill: 'none', stroke: fill, 'stroke-width': 1.8 }, g);
    return { g: g, cells: cells, txt: txt, x: x, y: y, cw: cw, ch: ch, rows: rows, cols: cols };
  }
  function rowRing(p, m) {
    return el('rect', { x: m.x - 3, width: m.cols * m.cw + 6, height: m.ch + 6, rx: 4, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 2.4, 'pointer-events': 'none' }, p);
  }
  function colRing(p, m) {
    return el('rect', { y: m.y - 3, width: m.cw + 6, height: m.rows * m.ch + 6, rx: 4, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 2.4, 'pointer-events': 'none' }, p);
  }
  function cellRing(p, m) {
    return el('rect', { width: m.cw + 6, height: m.ch + 6, rx: 4, fill: 'none', stroke: '#D83BB9', 'stroke-width': 2.6, 'pointer-events': 'none' }, p);
  }
  function rowLabels(p, m, x) {
    W.forEach(function (w, i) { el('text', { x: x, y: m.y + i * m.ch + m.ch / 2 + 5, 'text-anchor': 'end', 'font-size': 14, 'class': 'ink' }, p, w); });
  }
  function colLabels(p, m, y) {
    W.forEach(function (w, i) { el('text', { x: m.x + i * m.cw + m.cw / 2, y: y, 'text-anchor': 'middle', 'font-size': 12.5, 'class': 'ink' }, p, w); });
  }
  function pick(r, c) { sel = r; if (c != null) col = c; render(); }

  // ---- A: проекции ----
  var proj = [], ringsA = [];
  [['Q', F.q, Q, 'Queries'], ['K', F.k, K, 'Keys'], ['V', F.v, V, 'Values']].forEach(function (spec, r) {
    var n = spec[0], fill = spec[1], vals = spec[2], title = spec[3];
    var y = 70 + r * 196, ch = 20;
    var X = matrix(gA, 190, y, 6, 6, 28, ch, F.x, null, { hit: function (i) { pick(i); } });
    name(gA, 274, y + 68, 'X', '', null, 26);
    var Wm = matrix(gA, 388, y, 6, 4, 26, ch, fill, null);
    name(gA, 440, y + 68, 'W', n.toLowerCase(), null, 24);
    el('text', { x: 530, y: y + 70, 'text-anchor': 'middle', 'font-size': 30, 'class': 'ink' }, gA, '=');
    var R = matrix(gA, 580, y, 6, 4, 34, ch, fill, vals, { hit: function (i) { pick(i); } });
    el('text', { x: 752, y: y + 66, 'font-size': 19, 'font-weight': 700, 'class': 'ink' }, gA, title);
    name(gA, 760, y + 94, n, '', null, 20, 'start');
    rowLabels(gA, X, 180);
    ringsA.push([rowRing(gA, X), rowRing(gA, R)]);
    proj.push({ X: X, Wm: Wm, R: R });
  });
  brace(gA, 190, 358, 52, '$d = 6$ (кіріс)');
  brace(gA, 388, 492, 52, '$d_k = d_v = 4$');
  brace(gA, 580, 716, 52, '$d_k = d_v = 4$');
  el('text', { x: 180, y: 58, 'text-anchor': 'end', 'class': 'lab' }, gA, 'жолдар = токендер');

  // ---- B: Q · Kᵀ = S ----
  var qB = matrix(gB, 90, 150, 6, 4, 32, 30, F.q, Q, { hit: function (i) { pick(i); } });
  rowLabels(gB, qB, 82); name(gB, 154, 355, 'Q');
  var kT = K[0].map(function (_, d) { return K.map(function (k) { return k[d]; }); });
  var kB = matrix(gB, 250, 150, 4, 6, 44, 30, F.k, kT, { hit: function (r, c) { pick(sel, c); } });
  colLabels(gB, kB, 140); name(gB, 382, 300, 'K', '', 'T');
  el('text', { x: 538, y: 246, 'text-anchor': 'middle', 'font-size': 30, 'class': 'ink' }, gB, '=');
  var sB = matrix(gB, 616, 150, 6, 6, 52, 30, F.s, S, { hit: function (r, c) { pick(r, c); } });
  colLabels(gB, sB, 140); rowLabels(gB, sB, 608); name(gB, 772, 355, 'S', '', '');
  brace(gB, 616, 928, 112, 'keys: 6 токен');
  brace(gB, 150, 330, 940, 'queries: 6', 'right');
  brace(gB, 90, 218, 112, '$d_k = 4$');
  brace(gB, 250, 514, 112, 'токен: 6');
  var rQB = rowRing(gB, qB), rSB = rowRing(gB, sB), cKB = colRing(gB, kB), cSB = cellRing(gB, sB);
  var bNote = texLabel(gB, 616, 400, '', { size: 16, color: '#C29E08', weight: 700, anchor: 'start', w: 460 });

  // ---- C: softmax(S/√d_k) · V = O ----
  var aTxt = A.map(function (r) { return r.map(f2); });
  var aC = matrix(gC, 110, 190, 6, 6, 54, 30, F.a, aTxt, { hit: function (i) { pick(i); } });
  rowLabels(gC, aC, 74); colLabels(gC, aC, 180);
  el('path', { d: 'M100 178 Q84 280 100 382', fill: 'none', stroke: 'var(--ink)', 'stroke-width': 2 }, gC);
  el('path', { d: 'M444 178 Q460 280 444 382', fill: 'none', stroke: 'var(--ink)', 'stroke-width': 2 }, gC);
  texLabel(gC, 272, 132, '$\\operatorname{softmax}(S/\\sqrt{4})$ жолдар бойынша', { size: 18, weight: 700, w: 320 });
  texLabel(gC, 272, 410, '$A$: салмақтар, әр жолдың қосындысы 1', { size: 15, color: '#5E5850', w: 320 });
  el('text', { x: 486, y: 286, 'text-anchor': 'middle', 'font-size': 26, 'class': 'ink' }, gC, '·');
  var vC = matrix(gC, 512, 190, 6, 4, 32, 30, F.v, V);
  name(gC, 576, 410, 'V');
  el('text', { x: 684, y: 286, 'text-anchor': 'middle', 'font-size': 30, 'class': 'ink' }, gC, '=');
  var hC = matrix(gC, 720, 190, 6, 4, 56, 30, F.h, H.map(function (r) { return r.map(f2); }), { hit: function (i) { pick(i); } });
  rowLabels(gC, hC, 1020); name(gC, 832, 410, 'O');
  brace(gC, 720, 944, 150, '$d_v = 4$');
  brace(gC, 512, 640, 150, '$d_v = 4$');
  var rAC = rowRing(gC, aC), rHC = rowRing(gC, hC);

  // ---- D: цепочка форм ----
  var chain = [['X', '6 \\times d', F.x, 90, 60], ['Q,\\ K,\\ V', '6 \\times 4', F.q, 60, 60], ['S', '6 \\times 6', F.s, 90, 60], ['A', '6 \\times 6', F.a, 90, 60], ['O', '6 \\times 4', F.h, 60, 60]];
  var cx = 90;
  chain.forEach(function (spec, i) {
    var n = spec[0], d = spec[1], fill = spec[2], w = spec[3], h = 90;
    el('rect', { x: cx, y: 245, width: w, height: h, fill: fill, stroke: '#111', 'stroke-width': 1.6 }, gD);
    if (i === 1) {
      el('rect', { x: cx + 8, y: 253, width: w, height: h, fill: F.k, stroke: '#111', 'stroke-width': 1.6 }, gD);
      el('rect', { x: cx + 16, y: 261, width: w, height: h, fill: F.v, stroke: '#111', 'stroke-width': 1.6 }, gD);
    }
    texLabel(gD, cx + w / 2 + (i === 1 ? 8 : 0), 400, '$' + n + '$', { size: 20, w: 110 });
    texLabel(gD, cx + w / 2 + (i === 1 ? 8 : 0), 424, '$' + d + '$', { size: 15, color: '#5E5850', w: 110 });
    var lbl = ['', '\\cdot\\, W_q,\\ W_k,\\ W_v', 'QK^{\\top}', '\\operatorname{softmax}(\\cdot/\\sqrt{4})', 'AV'][i + 1];
    if (i < 4) {
      var x1 = cx + w + (i === 1 ? 30 : 14), x2 = x1 + 100;
      el('line', { x1: x1, y1: 290, x2: x2, y2: 290, stroke: 'var(--ink)', 'stroke-width': 1.8, 'marker-end': 'url(#sam-arr)' }, gD);
      texLabel(gD, (x1 + x2) / 2, 278, '$' + lbl + '$', { size: 14.5, w: 170 });
      cx = x2 + 14;
    }
  });
  texLabel(gD, 540, 500, '$O = \\operatorname{softmax}(QK^{\\top}/\\sqrt{d_k})\\, V$', { size: 24, w: 600 });
  texLabel(gD, 540, 540, '$O$ матрицасының $i$ жолы: $i$ сөзі үшін бөліктеп жинаған $o_i$ шығыс векторының өзі', { size: 16, color: '#5E5850', w: 900 });

  // ---- stepper chrome (mirrors initStageScenes) ----
  progress.innerHTML = '';
  for (var t = 0; t < N; t++) progress.appendChild(document.createElement('i'));
  var ticks = Array.prototype.slice.call(progress.querySelectorAll('i'));

  var sb = function (b, s) { return inl(b + '_{' + (s.length > 1 || s === 'Ол' ? wtex(s) : s.toLowerCase()) + '}'); };
  var stageOf = [0, 1, 1, 2, 2, 3];
  var KICKERS = ['1-қадам · Q, K, V бірден', '2-қадам · S бағалары', '3-қадам · бір ұяшық', '4-қадам · жолдар бойынша softmax', '5-қадам · A · V = O', '6-қадам · толық формула'];

  function tw(w) { return wtex(w); }
  function trow(w) { return '\\text{жол: «' + w + '»}'; }
  function ft(x) { return f2(x).replace(',', '{,}'); }

  function place(ring, m, r, c) {
    if (r != null) ring.setAttribute('y', m.y + r * m.ch - 3);
    if (c != null) ring.setAttribute('x', m.x + c * m.cw - 3);
  }

  function setMath(tex) {
    if (!tex) { mathEl.hidden = true; mathEl.setAttribute('data-tex', ''); return; }
    mathEl.hidden = false;
    mathEl.setAttribute('data-tex', tex);
    mathEl.dataset.rendered = '1';
    if (window.katex) {
      try { window.katex.render(tex.replace(/(\d),(\d\d)/g, '$1{,}$2'), mathEl, { throwOnError: false, displayMode: true, strict: 'ignore' }); }
      catch (e) { mathEl.textContent = tex; }
    } else {
      mathEl.textContent = tex;
    }
  }

  function render() {
    var st = step, w = W[sel], we = esc(w), cw = W[col], ce = esc(cw);
    groups.forEach(function (g, i) {
      var on = stageOf[st] === i;
      g.style.opacity = on ? 1 : 0;
      g.style.visibility = on ? 'visible' : 'hidden';
    });
    ringsA.forEach(function (pair, r) { place(pair[0], proj[r].X, sel); place(pair[1], proj[r].R, sel); });
    place(rQB, qB, sel); place(rSB, sB, sel); place(cKB, kB, null, col); place(cSB, sB, sel, col);
    cKB.style.opacity = st === 2 ? 1 : 0;
    cSB.style.opacity = st === 2 ? 1 : 0;
    rSB.style.opacity = 1;
    bNote.set(st === 2
      ? '$s_{' + tw(w) + ',\\,' + tw(cw) + '} = q \\cdot k = ' + Q[sel].map(function (v, i) { return v + '\\cdot ' + K[col][i]; }).join(' + ') + ' = ' + S[sel][col] + '$'
      : '');
    place(rAC, aC, sel); place(rHC, hC, sel);
    [vC.g, hC.g].forEach(function (g) { g.style.opacity = st === 3 ? 0.15 : 1; });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === sel)); });
    wordRow.style.visibility = st === 5 ? 'hidden' : 'visible';

    var T = [
      ['Q, K, V бір көбейтумен',
       'X жолдарында барлық алты токеннің кіріс векторлары тұр. X-ті мына матрицаларға көбейтеміз: ' + sb('W', 'Q') + ', ' + sb('W', 'K') + ' және ' + sb('W', 'V') + '. Сонда барлық query, key және value бірден шығады. Белгіленген жолдың токені: «' + we + '». Бұл жолда мына векторлар тұр: ' + sb('q', w) + ', ' + sb('k', w) + ' және ' + sb('v', w) + '. Оларды проекциялар схемасында көрдік.',
       'Q = X W_q,\\quad K = X W_k,\\quad V = X W_v,\\quad (6 \\times d) \\cdot (d \\times 4) = 6 \\times 4'],
      ['Барлық бағалар: ' + inl('QK^{\\top}'),
       'Key векторлары бағандарға айналуы үшін матрицаны транспонирлейміз: ' + inl('K') + '. Содан кейін көбейтеміз: ' + inl('Q') + ' · ' + inl('K^{\\top}') + '. Бағалардың 6 × 6 квадрат матрицасы шығады. «' + we + '» жолында осыған дейін бұл сөз үшін бір-бірлеп есептеген алты баға тұр.',
       'S = Q K^{\\top},\\quad ' + trow(w) + ' = [\\,' + S[sel].join(' ;\\, ') + '\\,]'],
      ['Бір ұяшық, бір жұп',
       'Таңдалған жол: «' + we + '», таңдалған баған: «' + ce + '». Олардың қиылысындағы ұяшық скаляр көбейтіндіге тең, көбейтілетін векторлар: ' + sb('q', w) + ' және ' + sb('k', cw) + '. Есебін көру үшін ' + inl('S') + ' матрицасының кез келген ұяшығын немесе ' + inl('K^{\\top}') + ' матрицасының кез келген бағанын басыңыз.',
       's_{' + tw(w) + ',\\,' + tw(cw) + '} = q_{' + tw(w) + '} \\cdot k_{' + tw(cw) + '} = \\mathbf{' + S[sel][col] + '}'],
      ['Жолдар бойынша softmax',
       'Бүкіл матрицаны мына санға бөлеміз: ' + inl('\\sqrt{d_k} = 2') + '. Содан кейін softmax-ты әр жолға бөлек қолданамыз. Салмақтар матрицасы шығады: ' + inl('A') + '. Оның «' + we + '» жолында осы сөздің зейін үлестірімі тұр, жол қосындысы 1-ге тең.',
       'A = \\operatorname{softmax}( S / \\sqrt{4} ),\\quad ' + trow(w) + ' = [\\,' + A[sel].map(ft).join(' ;\\, ') + '\\,]'],
      [inl('AV = O'),
       'Салмақтарды мына матрицаға көбейтеміз: ' + inl('V') + '. «' + we + '» сөзіне сәйкес жол ' + inl('O') + ' матрицасында ' + inl('V') + ' жолдарының салмақталған қосындысына тең, салмақтары ' + inl('A') + ' матрицасының дәл сол жолынан алынады. Бұл шығыс вектор ' + sb('o', w) + '. Сандар толық есеп схемасындағыдай.',
       'o_{' + tw(w) + '} = \\sum_{j} a_{' + tw(w) + ',\\,j}\\, v_{j} = [\\,' + H[sel].map(ft).join(' ;\\, ') + '\\,]'],
      ['Толық формула',
       'Үш көбейту мен softmax бүкіл элементтік есепті алмастырады. Өлшемдер: кіріс ' + inl('X') + ' (' + inl('6 \\times d') + '), одан шығатындар ' + inl('Q,\\ K,\\ V') + ' (6 × 4), бағалар мен салмақтар 6 × 6, шығыс ' + inl('O') + ' қайтадан 6 × 4. Сондықтан attention GPU-да жақсы орындалады, бірақ 6 × 6 матрицасы тізбек ұзындығына қарай квадраттық өседі.',
       'O = \\operatorname{softmax}\\!\\left( \\frac{Q K^{\\top}}{\\sqrt{d_k}} \\right) V']
    ][st];

    kicker.textContent = KICKERS[st];
    titleEl.innerHTML = T[0];
    textEl.innerHTML = T[1];
    renderInl(titleEl); renderInl(textEl);
    setMath(T[2]);

    ticks.forEach(function (tick, index) { tick.classList.toggle('done', index <= st); });
    counter.textContent = (st + 1) + ' / ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Басынан ↺' : 'Келесі →';
  }

  function move(delta) {
    var target = step + delta;
    if (target < 0) return;
    if (target >= N) target = 0;
    step = target;
    render();
  }

  buttons.forEach(function (b, j) { b.addEventListener('click', function () { pick(j); }); });
  prevBtn.addEventListener('click', function () { move(-1); });
  nextBtn.addEventListener('click', function () { move(1); });
  stage.addEventListener('keydown', function (event) {
    if (event.altKey || event.ctrlKey || event.metaKey) return;
    if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
    if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
  });
  // KaTeX is loaded with `defer`, so it may be missing on the first render.
  window.addEventListener('load', function () { render(); });
  if (!window.katex) {
    var tries = 0;
    var waitKatex = setInterval(function () {
      if (window.katex) { clearInterval(waitKatex); render(); }
      else if (++tries > 60) clearInterval(waitKatex);
    }, 100);
  }

  render();
})();
</script>

<p class="stage-hint">Жолды таңдау үшін сөзді басыңыз, есебін көру үшін S матрицасының кез келген ұяшығын басыңыз; қадамдар батырмалармен немесе ← → пернелерімен ауысады.</p><div class="callout-blue">
<strong>Ортақ мысалда тексеру:</strong> S матрицасының «Ол» жолы <code>(1; 4; 2; 2; 2; 1)</code>, A жолы <code>(0,09; 0,39; 0,14; 0,14; 0,14; 0,09)</code>, O жолы <code>(0,23; 0,93; 0,58; 0,61)</code>. Бұлар 7 және 8-бөлімдерде элемент бойынша алған сандардың өзі: матрицалық жазба есепті өзгертпейді.
</div><div class="callout-red">
<strong>Параллельдіктің құны:</strong> S және A матрицаларының өлшемі n × n, мұндағы n тізбектің ұзындығы. 6 токен үшін бұл 36 сан, 4096 токен үшін бір зейін басына 17 миллионға жуық сан. Жад пен уақыт квадраттық өседі, ұзақ мәтіндерде self-attention-нің басты шектеуі осы.
</div><div class="callout-yellow">
<strong>Қарастырмағанымыз:</strong> мұнда себептік маска жоқ, әр сөз энкодердегідей бүкіл сөйлемді көреді. GPT тәрізді модельдердің декодерінде сөз болашаққа қарамауы үшін S матрицасының диагональдан жоғары ұяшықтары softmax-қа дейін −∞ мәнімен алмастырылады. Нақты трансформерлерде бірнеше бас параллель жұмыс істейді, әрқайсысының өз W матрицалары бар.
</div><div class="callout">
<strong>Бөлімнің негізгі ойы:</strong> бүкіл self-attention былай жазылады: <span class="math-inline" data-tex="O = \operatorname{softmax}(QK^{\top}/\sqrt{d_k})\,V"></span>. Бұл үш матрицалық көбейту және жолдар бойынша softmax, мұнда <span class="math-inline" data-tex="O"></span> матрицасының <span class="math-inline" data-tex="i"></span> жолы <span class="math-inline" data-tex="i"></span> сөзінің <span class="math-inline" data-tex="o_i"></span> шығысын береді.
</div>

<hr/>

<h2 id="attention-part-9">10-бөлім. Қолмен есептеуге болатын зейін</h2>
<p>
  Кірісте үш токен бар, әрқайсысы екі саннан тұратын вектор (эмбеддингтер қолмен берілген). Әр токен үш рет проекцияланады: q сұранысына, k кілтіне және v мәніне. <span class="math-inline" data-tex="s_{ij}"></span> бағасы <span class="math-inline" data-tex="i"></span> токенінің <span class="math-inline" data-tex="j"></span> токеніне қаншалықты «қызығатынын» көрсетеді; жол бойынша softmax бағаларды зейін салмақтарына айналдырады, ал токеннің шығысы мәндердің салмақталған қосындысына тең. Мұнда <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлу бірден бағаға кіреді: <span class="math-inline" data-tex="S = QK^{\top}/\sqrt{d_k}"></span> және <span class="math-inline" data-tex="A = \operatorname{softmax}(S)"></span> (7–9-бөлімдерде <span class="math-inline" data-tex="S"></span> әрпі бөлуге дейінгі бағаларды білдірген). Есеп үшін тек бірінші &lt;CLS&gt; токенінің шығысын аламыз: екі класқа арналған сызықтық қабат, softmax және cross-entropy.
</p>
<div class="math-display" data-tex="X\in\mathbb{R}^{3\times2}\;\xrightarrow{\;W_q,\,W_k,\,W_v\;}\;Q,K,V\;\xrightarrow{\;QK^{\top}/\sqrt2\;}\;S\in\mathbb{R}^{3\times3}\;\xrightarrow{\;\mathrm{softmax}\;}\;A\;\xrightarrow{\;\cdot\,V\;}\;O\in\mathbb{R}^{3\times2}\;\xrightarrow{\;o_1,\,W_o,\,c\;}\;z\in\mathbb{R}^{2}\;\to\;p,\ L"></div>
<div aria-label="Self-attention-нің бір басының архитектурасы" class="stage" id="stageArch" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention тізбегі: кіріс, проекциялар, бағалар, softmax, қоспа, сызықтық қабат, softmax, қате" class="rnn-svg" id="ar-svg" role="img" viewbox="0 0 960 316">
<style>#ar-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ar-arrow" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"></path></marker></defs>
<text class="v-title" x="30" y="40">Сегіз блок, параметрлер тек сарыларында</text>
<text class="v-small" x="30" y="62">Көк: деректер, сары: оқытылатын операция, жасыл: параметрсіз операция, қызыл: қате.</text>
<g data-key="ar-x"><rect class="box-blue" height="150" rx="10" width="84" x="24" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 66.0 171)" x="66.0" y="171">Input</text><foreignObject x="26" y="246.82" width="80" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="X"></span> · 3×2</span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="66.0" y="284">3 токен</text></g>
<g data-key="ar-qkv"><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="96"></rect><foreignObject x="154.5" y="103.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="V = XW_v"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="149"></rect><foreignObject x="154.5" y="156.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="Q = XW_q"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="202"></rect><foreignObject x="154.5" y="209.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="K = XW_k"></div></foreignObject><foreignObject x="134.5" y="246.82" width="109" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_q,\ W_k,\ W_v"></div></foreignObject><text class="v-tiny" text-anchor="middle" x="189" y="284">12 параметр</text><path class="edge-green" d="M108 171 L132 171" marker-end="url(#ar-arrow)"></path></g>
<g data-key="ar-s"><rect class="box-green" height="150" rx="10" width="86" x="276" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 319.0 171)" x="319.0" y="171">Scores</text><foreignObject x="279" y="246.82" width="80" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="S"></span> · 3×3</span></div></foreignObject><foreignObject x="283.5" y="266.68" width="71" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="QK^{\top}/\sqrt2"></div></foreignObject><path class="edge-green" d="M244 171 L274 171" marker-end="url(#ar-arrow)"></path><path class="edge-green" d="M244 224 L274 196" marker-end="url(#ar-arrow)"></path><foreignObject x="240" y="143.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Q"></div></foreignObject><foreignObject x="236" y="222.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="K"></div></foreignObject></g>
<g data-key="ar-a"><rect class="box-green" height="150" rx="10" width="86" x="394" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 437.0 171)" x="437.0" y="171">Softmax</text><foreignObject x="397" y="246.82" width="80" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="A"></span> · 3×3</span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="437.0" y="284">жолдар бойынша</text><path class="edge-green" d="M362 171 L392 171" marker-end="url(#ar-arrow)"></path><foreignObject x="359" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="S"></div></foreignObject></g>
<g data-key="ar-o"><rect class="box-green" height="150" rx="10" width="86" x="512" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 555.0 171)" x="555.0" y="171">Weighted sum</text><foreignObject x="524.5" y="246.82" width="61" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="O = AV"></div></foreignObject><text class="v-tiny" text-anchor="middle" x="555.0" y="284">0 параметр</text><path class="edge-green" d="M480 171 L510 171" marker-end="url(#ar-arrow)"></path><foreignObject x="477" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A"></div></foreignObject><path class="edge-green" d="M244 118 L258 118 L258 82 L555 82 L555 94" marker-end="url(#ar-arrow)"></path><foreignObject x="315" y="56.82" width="182" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400"><span><span data-tex="V"></span> бағаларды айналып өтеді</span></div></foreignObject></g>
<g data-key="ar-f"><rect class="box-yellow" height="150" rx="10" width="96" x="630" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 678.0 171)" x="678.0" y="171">Linear</text><foreignObject x="622.5" y="246.82" width="111" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_o"></span> · 2×2, <span data-tex="c"></span></span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="678.0" y="284">6 параметр</text><path class="edge-green" d="M598 171 L628 171" marker-end="url(#ar-arrow)"></path><foreignObject x="591" y="130.82" width="44" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_1"></div></foreignObject></g>
<g data-key="ar-p"><rect class="box-green" height="150" rx="10" width="80" x="758" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 798.0 171)" x="798.0" y="171">Softmax</text><foreignObject x="765.5" y="246.82" width="65" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="p"></span> · 2</span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="798.0" y="284">0 параметр</text><path class="edge-green" d="M726 171 L756 171" marker-end="url(#ar-arrow)"></path><foreignObject x="723" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="ar-l"><rect class="box-red" height="150" rx="10" width="66" x="870" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 903.0 171)" x="903.0" y="171">Loss</text><foreignObject x="885" y="246.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="L"></div></foreignObject><text class="v-tiny" text-anchor="middle" x="903.0" y="284">позитив</text><path class="edge-green" d="M838 171 L868 171" marker-end="url(#ar-arrow)"></path><foreignObject x="835" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p"></div></foreignObject></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="ar-x" data-on="ar-x"><div class="step-kicker">1-қадам · кіріс</div><h4>Екі саннан тұратын үш токен</h4><p><span class="math-inline" data-tex="X"></span> жолдарында &lt;CLS&gt;, «фильм» және «жақсы» токендерінің эмбеддингтері тұр. Басқа дерек жоқ; қалғанының бәрін желі осылардан және өз салмақтарынан есептейді.</p></div>
<div class="step-panel" data-focus="ar-qkv" data-on="ar-x ar-qkv"><div class="step-kicker">2-қадам · проекциялар</div><h4>Бір токенге үш көзқарас</h4><p><span class="math-inline" data-tex="X"></span> матрицасының әр жолы үш 2×2 матрицаға көбейтіледі: сұраныс <span class="math-inline" data-tex="Q=XW_q"></span>, кілт <span class="math-inline" data-tex="K=XW_k"></span>, мән <span class="math-inline" data-tex="V=XW_v"></span>. Мұнда барлық токенге ортақ 12 параметр бар.</p></div>
<div class="step-panel" data-focus="ar-s" data-on="ar-qkv ar-s"><div class="step-kicker">3-қадам · бағалар</div><h4>Әр сұраныс әр кілтке қарсы</h4><p><span class="math-inline" data-tex="S=QK^{\top}/\sqrt2"></span> матрицасының өлшемі 3×3: i жолы қарайтын токенге, j бағаны қаралатын токенге сәйкес келеді. <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлу бағалардың өлшеммен бірге өсуіне жол бермейді.</p></div>
<div class="step-panel" data-focus="ar-a" data-on="ar-s ar-a"><div class="step-kicker">4-қадам · softmax</div><h4>Әр жол үлестірімге айналады</h4><p>Softmax жолдар бойынша қолданылады: <span class="math-inline" data-tex="a_{ij}"></span> салмақтары теріс емес және әр жолда қосындысы бірге тең. Softmax-тың параметрлері жоқ, бірақ оның шығысы backward кезінде керек болады.</p></div>
<div class="step-panel" data-focus="ar-o" data-on="ar-qkv ar-a ar-o"><div class="step-kicker">5-қадам · салмақталған қосынды</div><h4>Токеннің шығысы мәндердің қоспасына тең</h4><p><span class="math-inline" data-tex="o_i=\sum_j a_{ij}v_j"></span>. Жоғарыдағы айналма жол <span class="math-inline" data-tex="V"></span> матрицасының бағаларға қатыспай, тікелей қоспаға баратынын көрсетеді.</p></div>
<div class="step-panel" data-focus="ar-f" data-on="ar-o ar-f"><div class="step-kicker">6-қадам · сызықтық қабат</div><h4>CLS шығысы → екі логит</h4><p><span class="math-inline" data-tex="O"></span> матрицасының үш жолынан классификаторға тек біріншісі керек: <span class="math-inline" data-tex="z=o_1W_o+c"></span>. Мұнда тағы 6 параметр бар.</p></div>
<div class="step-panel" data-focus="ar-p" data-on="ar-f ar-p"><div class="step-kicker">7-қадам · softmax</div><h4>Екі логит → екі ықтималдық</h4><p>Экспонента және нормалау. Дұрыс класс «позитив», ол екінші тұр.</p></div>
<div class="step-panel" data-focus="ar-l" data-on="ar-x ar-qkv ar-s ar-a ar-o ar-f ar-p ar-l"><div class="step-kicker">8-қадам · қате</div><h4>Бүкіл желі бір санға жиналады</h4><p>Cross-entropy үлестірімді <span class="math-inline" data-tex="L"></span> скалярына айналдырады. Барлық 18 параметрдің туындысы осы сан бойынша алынады.</p></div>
</div>
</div>
<p class="stage-hint">Көріністі таңдап, көрсеткі пернелерімен қадамдарды ауыстырыңыз.</p>
<div class="callout">
<strong>Он сегіз параметр, ортасында бір softmax.</strong> Проекцияларда 12 салмақ, классификаторда 6 салмақ бар; бағалар, softmax және салмақталған қосынды оқытылмайды. Орама мен RNN-нен айырмашылығы, мұнда терезе де, рет те жоқ: әр токен кез келген токенге қарай алады. Әрі қарай сөйлемді тізбектен өткізіп, градиентті кері қайтарамыз.
</div>
<hr/>

<h2 id="attention-part-10">11-бөлім. Формулалардағы forward</h2>
<p>
  Алдымен әр операцияның сандарсыз жалпы түрі. Проекциялар: үш матрицалық көбейту; бағалар: сұраныстар мен кілттердің жұп-жұп скаляр көбейтінділері; softmax әр жолды нормалайды; шығыс мәндердің салмақталған қосындысына тең; тізбекті классификатор, softmax және cross-entropy аяқтайды. Мұнда барлық вектор жол түрінде жазылған, сондықтан салмақтар матрицалары оң жақта тұрады.
</p>
<div aria-label="Self-attention forward-ы формулаларда" class="stage" id="stageFF" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention тізбегі: кіріс, проекциялар, бағалар, softmax, қоспа, сызықтық қабат, softmax, қате" class="rnn-svg" id="ff-svg" role="img" viewbox="0 0 960 254">
<style>#ff-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ff-arrow" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"></path></marker></defs>
<text class="v-title" x="30" y="38">Forward: әр блоктың формуласы</text>
<g data-key="ff-x"><rect class="box-blue" height="150" rx="10" width="84" x="24" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 66.0 153)" x="66.0" y="153">Input</text></g>
<g data-key="ff-qkv"><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="78"></rect><foreignObject x="154.5" y="85.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="V = XW_v"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="131"></rect><foreignObject x="154.5" y="138.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="Q = XW_q"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="184"></rect><foreignObject x="154.5" y="191.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="K = XW_k"></div></foreignObject><path class="edge-green" d="M108 153 L132 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-s"><rect class="box-green" height="150" rx="10" width="86" x="276" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 319.0 153)" x="319.0" y="153">Scores</text><path class="edge-green" d="M244 153 L274 153" marker-end="url(#ff-arrow)"></path><path class="edge-green" d="M244 206 L274 178" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-a"><rect class="box-green" height="150" rx="10" width="86" x="394" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 437.0 153)" x="437.0" y="153">Softmax</text><path class="edge-green" d="M362 153 L392 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-o"><rect class="box-green" height="150" rx="10" width="86" x="512" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 555.0 153)" x="555.0" y="153">Weighted sum</text><path class="edge-green" d="M480 153 L510 153" marker-end="url(#ff-arrow)"></path><path class="edge-green" d="M244 100 L258 100 L258 64 L555 64 L555 76" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-f"><rect class="box-yellow" height="150" rx="10" width="96" x="630" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 678.0 153)" x="678.0" y="153">Linear</text><path class="edge-green" d="M598 153 L628 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-p"><rect class="box-green" height="150" rx="10" width="80" x="758" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 798.0 153)" x="798.0" y="153">Softmax</text><path class="edge-green" d="M726 153 L756 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-l"><rect class="box-red" height="150" rx="10" width="66" x="870" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 903.0 153)" x="903.0" y="153">Loss</text><path class="edge-green" d="M838 153 L868 153" marker-end="url(#ff-arrow)"></path></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="ff-x" data-on="ff-x"><div class="step-kicker">1-қадам · кіріс пен параметрлер</div><h4>Бір forward кезінде не өзгермейді</h4><div class="math-display" data-tex="X\in\mathbb{R}^{3\times2},\qquad W_q,\,W_k,\,W_v\in\mathbb{R}^{2\times2},\qquad W_o\in\mathbb{R}^{2\times2},\ c\in\mathbb{R}^{2}"></div><p><span class="math-inline" data-tex="X"></span> матрицасы, үш проекция және <span class="math-inline" data-tex="W_o,\,c"></span> классификаторы өзгермейді.</p></div>
<div class="step-panel" data-focus="ff-qkv" data-on="ff-x ff-qkv"><div class="step-kicker">2-қадам · проекциялар</div><h4>Үш матрицалық көбейту</h4><div class="math-display" data-tex="Q=XW_q,\quad K=XW_k,\quad V=XW_v\ \in\mathbb{R}^{3\times2}"></div><p>Бір матрица әр жолға, яғни әр токенге қолданылады.</p></div>
<div class="step-panel" data-focus="ff-s" data-on="ff-qkv ff-s"><div class="step-kicker">3-қадам · бағалар</div><h4>Жұп-жұп скаляр көбейтінділер</h4><div class="math-display" data-tex="S=\frac{QK^{\top}}{\sqrt{d_k}},\qquad s_{ij}=\frac{q_i\,k_j^{\top}}{\sqrt{d_k}},\qquad d_k=2"></div><p>Әр ұяшық бір сұраныс пен бір кілттің <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлінген скаляр көбейтіндісіне тең.</p></div>
<div class="step-panel" data-focus="ff-a" data-on="ff-s ff-a"><div class="step-kicker">4-қадам · softmax</div><h4>Жолдарды нормалаймыз</h4><div class="math-display" data-tex="a_{ij}=\dfrac{e^{s_{ij}}}{\sum_{m}e^{s_{im}}}\quad(\text{жолдар бойынша})"></div><p>Softmax туындысы оның өз шығысы <span class="math-inline" data-tex="A"></span> арқылы өрнектеледі, сондықтан backward кезінде дәл осы матрица керек.</p></div>
<div class="step-panel" data-focus="ff-o" data-on="ff-qkv ff-a ff-o"><div class="step-kicker">5-қадам · қоспа</div><h4>Мәндердің салмақталған қосындысы</h4><div class="math-display" data-tex="O=AV,\qquad o_i=\sum_{j}a_{ij}\,v_j"></div><p><span class="math-inline" data-tex="O"></span> жолы <span class="math-inline" data-tex="V"></span> жолдарының дөңес комбинациясына тең, салмақтары <span class="math-inline" data-tex="A"></span> матрицасының сәйкес жолынан алынады.</p></div>
<div class="step-panel" data-focus="ff-f" data-on="ff-o ff-f"><div class="step-kicker">6-қадам · сызықтық қабат</div><h4>CLS шығысын аламыз</h4><div class="math-display" data-tex="z=o_1W_o+c\in\mathbb{R}^{2}"></div><p><span class="math-inline" data-tex="O"></span> матрицасының бірінші жолы <span class="math-inline" data-tex="o_1"></span> векторына айналады, әрі қарай кәдімгі толық байланысқан қабат келеді.</p></div>
<div class="step-panel" data-focus="ff-p" data-on="ff-f ff-p"><div class="step-kicker">7-қадам · softmax</div><h4>Логиттер → ықтималдықтар</h4><div class="math-display" data-tex="p_k=\dfrac{e^{z_k}}{\sum_j e^{z_j}}"></div><p>Есептеу орнықты болуы үшін максимумды шегеріп, экспоненталарды нормалаймыз.</p></div>
<div class="step-panel" data-focus="ff-l" data-on="ff-x ff-qkv ff-s ff-a ff-o ff-f ff-p ff-l"><div class="step-kicker">8-қадам · loss</div><h4>Дұрыс ықтималдықтың логарифмі, минус таңбасымен</h4><div class="math-display" data-tex="L=-\log p_2,\qquad y=(0,\,1)\ (\text{позитив класы})"></div><p>Дұрыс класс екінші тұр; <span class="math-inline" data-tex="p_2"></span> бірге неғұрлым жақын болса, loss соғұрлым аз.</p></div>
</div>
</div>
<p class="stage-hint">Формулалар жалпы түрде берілген; келесі бөлімде дәл осы қадамдар нақты сандармен орындалады.</p>
<div class="callout">
<strong>Бүкіл тура өту алты операциядан тұрады.</strong> Проекциялар мен классификатор: параметрлері бар сызықтық операциялар; бағалар: параметрсіз бисызықты форма; softmax пен cross-entropy: бекітілген сызықтық емес функциялар. Backward бұл тізбекті оңнан солға қарай өтеді, ал <span class="math-inline" data-tex="V"></span> матрицасының өз қысқа жолы болады.
</div>
<h3>Сол forward матрица элементтері бойынша</h3>
<p>Сол толық өту, бірақ элементтер бойынша: сандардың орнына <span class="math-inline" data-tex="x_{i,j}"></span>. Матрицаның бір жолы бір токенге сәйкес келеді. Жоғарыда ағымдағы қадам көрсетілген; «Келесі» батырмасы келесі матрицаны қосады.</p>
<div aria-label="Сол forward матрица элементтері бойынша" class="stage" id="stageSF" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention forward-ы элементтер бойынша" class="rnn-svg" id="sf-svg" role="img" viewbox="0 0 960 510">
<style>#sf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sf-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="24.0" y="16"></rect><foreignObject x="43.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс <span data-tex="X"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="139.0" y="16"></rect><foreignObject x="153" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="Q,\ K,\ V"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="254.0" y="16"></rect><foreignObject x="267" y="18.68" width="81" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>бағалар <span data-tex="S"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="369.0" y="16"></rect><foreignObject x="375" y="18.68" width="95" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>зейін <span data-tex="A"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="484.0" y="16"></rect><foreignObject x="500.5" y="18.68" width="74" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығыс <span data-tex="O"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="599.0" y="16"></rect><foreignObject x="624.5" y="18.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="o_1 \to z"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="714.0" y="16"></rect><foreignObject x="723.5" y="18.68" width="88" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>softmax <span data-tex="p"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="829.0" y="16"></rect><foreignObject x="848.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="L"></span></span></div></foreignObject><foreignObject x="30" y="44.68" width="900" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>бүкіл forward элементтер бойынша: <span data-tex="X \to Q, K, V \to S \to A \to O \to o_1 \to z \to p \to L"></span></span></div></foreignObject>
<g data-key="sf-m0" data-only="1"><rect fill="#3576C0" fill-opacity="0.1" height="114" width="96" x="70" y="175"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="118" x2="118" y1="175" y2="289"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="70" x2="166" y1="213" y2="213"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="70" x2="166" y1="251" y2="251"></line><path d="M 69 170 L 63 170 L 63 294 L 69 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><path d="M 167 170 L 173 170 L 173 294 L 167 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><foreignObject x="63" y="179.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="111" y="179.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="63" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="111" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="63" y="255.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="111" y="255.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="118.0" y="161">3 × 2</text><foreignObject x="75" y="290.46" width="86" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> · 3×2</span></div></foreignObject><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="198">&lt;CLS&gt;</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="236">фильм</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="274">жақсы</text></g>
<g data-key="sf-a1" data-only="1"><path d="M176 232 L200 126" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 232" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 338" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m1" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="72" width="96" x="210" y="90"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="258" x2="258" y1="90" y2="162"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="114" y2="114"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="138" y2="138"></line><path d="M 209 85 L 203 85 L 203 167 L 209 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 85 L 313 85 L 313 167 L 307 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="203" y="87.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{1,1}"></div></foreignObject><foreignObject x="251" y="87.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{1,2}"></div></foreignObject><foreignObject x="203" y="111.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{2,1}"></div></foreignObject><foreignObject x="251" y="111.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{2,2}"></div></foreignObject><foreignObject x="203" y="135.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{3,1}"></div></foreignObject><foreignObject x="251" y="135.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="76"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="184"></text><foreignObject x="202" y="58.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="Q = XW_q"></span> · 3×2</span></div></foreignObject><rect fill="#73B222" fill-opacity="0.1" height="72" width="96" x="210" y="196"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="258" x2="258" y1="196" y2="268"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="220" y2="220"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="244" y2="244"></line><path d="M 209 191 L 203 191 L 203 273 L 209 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 191 L 313 191 L 313 273 L 307 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="203" y="193.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{1,1}"></div></foreignObject><foreignObject x="251" y="193.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{1,2}"></div></foreignObject><foreignObject x="203" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{2,1}"></div></foreignObject><foreignObject x="251" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{2,2}"></div></foreignObject><foreignObject x="203" y="241.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{3,1}"></div></foreignObject><foreignObject x="251" y="241.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="182"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="290"></text><foreignObject x="202" y="164.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="K = XW_k"></span> · 3×2</span></div></foreignObject><rect fill="#73B222" fill-opacity="0.1" height="72" width="96" x="210" y="302"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="258" x2="258" y1="302" y2="374"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="326" y2="326"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="350" y2="350"></line><path d="M 209 297 L 203 297 L 203 379 L 209 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 297 L 313 297 L 313 379 L 307 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="203" y="299.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{1,1}"></div></foreignObject><foreignObject x="251" y="299.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{1,2}"></div></foreignObject><foreignObject x="203" y="323.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{2,1}"></div></foreignObject><foreignObject x="251" y="323.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{2,2}"></div></foreignObject><foreignObject x="203" y="347.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{3,1}"></div></foreignObject><foreignObject x="251" y="347.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="288"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="396"></text><foreignObject x="202" y="270.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="V = XW_v"></span> · 3×2</span></div></foreignObject></g>
<g data-key="sf-a2" data-only="1"><path d="M316 126 L392 160" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M316 232 L392 200" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m2" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="114" width="144" x="400" y="122"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="448" x2="448" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="496" x2="496" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="400" x2="544" y1="160" y2="160"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="400" x2="544" y1="198" y2="198"></line><path d="M 399 117 L 393 117 L 393 241 L 399 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 545 117 L 551 117 L 551 241 L 545 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="393" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{1,1}"></div></foreignObject><foreignObject x="441" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{1,2}"></div></foreignObject><foreignObject x="489" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{1,3}"></div></foreignObject><foreignObject x="393" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{2,1}"></div></foreignObject><foreignObject x="441" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{2,2}"></div></foreignObject><foreignObject x="489" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{2,3}"></div></foreignObject><foreignObject x="393" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{3,1}"></div></foreignObject><foreignObject x="441" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{3,2}"></div></foreignObject><foreignObject x="489" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="472.0" y="108">3 × 3</text><foreignObject x="422.5" y="237.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="S = QK^{\top}/\sqrt2"></div></foreignObject></g>
<g data-key="sf-a3" data-only="1"><path d="M552 179 L592 179" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m3" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="114" width="144" x="600" y="122"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="648" x2="648" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="696" x2="696" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="600" x2="744" y1="160" y2="160"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="600" x2="744" y1="198" y2="198"></line><path d="M 599 117 L 593 117 L 593 241 L 599 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 745 117 L 751 117 L 751 241 L 745 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="593" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{1,1}"></div></foreignObject><foreignObject x="641" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{1,2}"></div></foreignObject><foreignObject x="689" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{1,3}"></div></foreignObject><foreignObject x="593" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{2,1}"></div></foreignObject><foreignObject x="641" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{2,2}"></div></foreignObject><foreignObject x="689" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{2,3}"></div></foreignObject><foreignObject x="593" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{3,1}"></div></foreignObject><foreignObject x="641" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{3,2}"></div></foreignObject><foreignObject x="689" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="672.0" y="108">3 × 3</text><foreignObject x="605" y="237.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="A = \operatorname{softmax}(S)"></div></foreignObject></g>
<g data-key="sf-a4" data-only="1"><path d="M752 179 L792 179" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-vb" data-only="1"><path d="M320 338 L888 338 L888 248" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="470.5" y="312.68" width="259" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#73B222;font-weight:400"><span><span data-tex="V"></span> бағаларсыз <span data-tex="O = AV"></span> қоспасына барады</span></div></foreignObject></g>
<g data-key="sf-m4" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="114" width="96" x="800" y="122"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="848" x2="848" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="800" x2="896" y1="160" y2="160"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="800" x2="896" y1="198" y2="198"></line><path d="M 799 117 L 793 117 L 793 241 L 799 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 897 117 L 903 117 L 903 241 L 897 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="793" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,1}"></div></foreignObject><foreignObject x="841" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,2}"></div></foreignObject><foreignObject x="793" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{2,1}"></div></foreignObject><foreignObject x="841" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{2,2}"></div></foreignObject><foreignObject x="793" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{3,1}"></div></foreignObject><foreignObject x="841" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="848.0" y="108">3 × 2</text><foreignObject x="815.5" y="237.46" width="65" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="O = AV"></div></foreignObject><rect fill="none" height="38" stroke="#73B222" stroke-width="2.2" width="96" x="800" y="122"></rect></g>
<g data-key="sf-c1" data-only="1"><path d="M904 179 L936 179 L936 390 L20 390 L20 439 L50 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m5" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="38" width="96" x="60" y="420"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="108" x2="108" y1="420" y2="458"></line><path d="M 59 415 L 53 415 L 53 463 L 59 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 157 415 L 163 415 L 163 463 L 157 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="53" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,1}"></div></foreignObject><foreignObject x="101" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="406">1 × 2</text><foreignObject x="21" y="459.46" width="174" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="o_1"></span> = <span data-tex="O"></span>, 1-жол</span></div></foreignObject></g>
<g data-key="sf-a5" data-only="1"><path d="M164 439 L222 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m6" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="38" width="96" x="230" y="420"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="278" x2="278" y1="420" y2="458"></line><path d="M 229 415 L 223 415 L 223 463 L 229 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 327 415 L 333 415 L 333 463 L 327 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="223" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><foreignObject x="271" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="278.0" y="406">1 × 2</text><foreignObject x="228.5" y="459.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="z = o_1 W_o + c"></div></foreignObject></g>
<g data-key="sf-a6" data-only="1"><path d="M334 439 L392 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m7" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="38" width="96" x="400" y="420"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="448" x2="448" y1="420" y2="458"></line><path d="M 399 415 L 393 415 L 393 463 L 399 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 497 415 L 503 415 L 503 463 L 497 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="393" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{1}"></div></foreignObject><foreignObject x="441" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="448.0" y="406">1 × 2</text><foreignObject x="381" y="459.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="p = \operatorname{softmax}(z)"></div></foreignObject></g>
<g data-key="sf-a7" data-only="1"><path d="M504 439 L562 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m8" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="38" width="80" x="570" y="420"></rect><path d="M 569 415 L 563 415 L 563 463 L 569 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 651 415 L 657 415 L 657 463 L 651 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="587.5" y="418.98" width="45" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="L"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="610.0" y="406">loss</text><foreignObject x="569" y="459.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="L = -\log p_2"></div></foreignObject></g>
<g data-key="sf-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="22.0" y="14"></rect></g>
<g data-key="sf-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="137.0" y="14"></rect></g>
<g data-key="sf-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="252.0" y="14"></rect></g>
<g data-key="sf-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="367.0" y="14"></rect></g>
<g data-key="sf-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="482.0" y="14"></rect></g>
<g data-key="sf-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="597.0" y="14"></rect></g>
<g data-key="sf-tab6" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="712.0" y="14"></rect></g>
<g data-key="sf-tab7" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="827.0" y="14"></rect></g>
<g data-key="sf-f0" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="64" y="169"></rect></g>
<g data-key="sf-f1" data-only="1"><rect fill="none" height="320" rx="8" stroke="#D83BB9" stroke-width="2.6" width="132" x="196" y="66"></rect></g>
<g data-key="sf-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="394" y="116"></rect></g>
<g data-key="sf-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="594" y="116"></rect></g>
<g data-key="sf-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="794" y="116"></rect></g>
<g data-key="sf-f5" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="414"></rect><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="224" y="414"></rect></g>
<g data-key="sf-f6" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="394" y="414"></rect></g>
<g data-key="sf-f7" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="92" x="564" y="414"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="sf-f0" data-on="sf-m0 sf-tab0 sf-f0"><div class="step-kicker">1-қадам · кіріс</div><h4><span class="math-inline" data-tex="X"></span> матрицасы (символдық түрде)</h4><p>Екі саннан тұратын үш токен: <span class="math-inline" data-tex="x_{i,j}"></span> деген i токенінің j координатасы.</p></div>
<div class="step-panel" data-focus="sf-f1" data-on="sf-m0 sf-a1 sf-m1 sf-tab1 sf-f1"><div class="step-kicker">2-қадам · проекциялар</div><h4><span class="math-inline" data-tex="X \to Q,\ K,\ V"></span></h4><p><span class="math-inline" data-tex="q_{i,j}=\sum_m x_{i,m}W^{q}_{m,j}"></span>, <span class="math-inline" data-tex="k"></span> және <span class="math-inline" data-tex="v"></span> үшін де дәл осылай. Пішіні бірдей 3×2 үш матрица.</p></div>
<div class="step-panel" data-focus="sf-f2" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-tab2 sf-f2"><div class="step-kicker">3-қадам · бағалар</div><h4><span class="math-inline" data-tex="Q,\ K \to S"></span></h4><p><span class="math-inline" data-tex="s_{i,j}=\tfrac{1}{\sqrt2}\sum_m q_{i,m}k_{j,m}"></span>: Q жолы K жолына көбейтіледі. Шығысы 3×3.</p></div>
<div class="step-panel" data-focus="sf-f3" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-tab3 sf-f3"><div class="step-kicker">4-қадам · softmax</div><h4><span class="math-inline" data-tex="S \to A"></span></h4><p><span class="math-inline" data-tex="a_{i,j}=\dfrac{e^{s_{i,j}}}{\sum_m e^{s_{i,m}}}"></span> жолдар бойынша. Пішіні өзгермейді.</p></div>
<div class="step-panel" data-focus="sf-f4" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-tab4 sf-f4"><div class="step-kicker">5-қадам · қоспа</div><h4><span class="math-inline" data-tex="A,\ V \to O"></span></h4><p><span class="math-inline" data-tex="o_{i,m}=\sum_j a_{i,j}v_{j,m}"></span>. Үзік сызықпен бағаларды айналып өткен мәндер көрсетілген. Жасыл жақтаумен CLS жолы белгіленген.</p></div>
<div class="step-panel" data-focus="sf-f5" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-c1 sf-m5 sf-a5 sf-m6 sf-tab5 sf-f5"><div class="step-kicker">6-қадам · классификатор</div><h4><span class="math-inline" data-tex="O \to o_1 \to z"></span></h4><p><span class="math-inline" data-tex="O"></span> матрицасының бірінші жолын аламыз; логит <span class="math-inline" data-tex="z_k=\sum_m o_{1,m}W^{o}_{m,k}+c_k"></span>.</p></div>
<div class="step-panel" data-focus="sf-f6" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-c1 sf-m5 sf-a5 sf-m6 sf-a6 sf-m7 sf-tab6 sf-f6"><div class="step-kicker">7-қадам · softmax</div><h4><span class="math-inline" data-tex="z \to p"></span></h4><p><span class="math-inline" data-tex="p_k=\dfrac{e^{z_k}}{\sum_j e^{z_j}}"></span>: логиттер ықтималдықтарға айналады.</p></div>
<div class="step-panel" data-focus="sf-f7" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-c1 sf-m5 sf-a5 sf-m6 sf-a6 sf-m7 sf-a7 sf-m8 sf-tab7 sf-f7"><div class="step-kicker">8-қадам · loss</div><h4><span class="math-inline" data-tex="p \to L"></span></h4><p><span class="math-inline" data-tex="L=-\log p_2"></span>. Бүкіл желі бір санға жиналады.</p></div>
</div>
</div>
<hr/>

<h2 id="attention-part-11">12-бөлім. Сандардағы forward</h2>
<p>
  Енді сол операцияларды сөйлемімізге қолданамыз. Параметрлер кішкентай және қолмен берілген, модель оқытылмаған. <span class="math-inline" data-tex="A"></span> матрицасының бірінші жолын бақылаймыз: бұл &lt;CLS&gt; токенінің зейін үлестірімі. Ол өзіне 0,412, «фильм» токеніне 0,345, «жақсы» токеніне 0,243 салмақпен қарайды. Loss-қа тек осы жол жетеді, сондықтан оны жасылмен белгілейміз.
</p>
<div aria-label="Тура өтудің сандары" class="stage numeric-stage" id="stageFN" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention тура өтуінің сандары" class="rnn-svg" id="fn-svg" role="img" viewbox="0 0 960 510">
<style>#fn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="fn-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="24.0" y="16"></rect><foreignObject x="43.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>кіріс <span data-tex="X"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="139.0" y="16"></rect><foreignObject x="153" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="Q,\ K,\ V"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="254.0" y="16"></rect><foreignObject x="267" y="18.68" width="81" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>бағалар <span data-tex="S"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="369.0" y="16"></rect><foreignObject x="375" y="18.68" width="95" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>зейін <span data-tex="A"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="484.0" y="16"></rect><foreignObject x="500.5" y="18.68" width="74" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>шығыс <span data-tex="O"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="599.0" y="16"></rect><foreignObject x="624.5" y="18.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="o_1 \to z"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="714.0" y="16"></rect><foreignObject x="723.5" y="18.68" width="88" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>softmax <span data-tex="p"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="829.0" y="16"></rect><foreignObject x="848.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="L"></span></span></div></foreignObject><foreignObject x="207.5" y="44.68" width="545" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>әр қадам матрица қосады; жол: токен, үзік сызық: <span data-tex="V"></span> бағаларды айналып өтетін жол</span></div></foreignObject>
<g data-key="fn-m0" data-only="1"><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="70" y="175"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="118" y="175"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="70" y="213"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="118" y="213"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="70" y="251"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="118" y="251"></rect><path d="M 69 170 L 63 170 L 63 294 L 69 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><path d="M 167 170 L 173 170 L 173 294 L 167 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="94.0" y="198.1">1,0</text><text fill="#111" font-size="12" text-anchor="middle" x="142.0" y="198.1">0,0</text><text fill="#111" font-size="12" text-anchor="middle" x="94.0" y="236.1">0,0</text><text fill="#111" font-size="12" text-anchor="middle" x="142.0" y="236.1">1,0</text><text fill="#111" font-size="12" text-anchor="middle" x="94.0" y="274.1">1,0</text><text fill="#111" font-size="12" text-anchor="middle" x="142.0" y="274.1">−1,0</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="118.0" y="161">3 × 2</text><foreignObject x="75" y="290.46" width="86" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> · 3×2</span></div></foreignObject><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="198">&lt;CLS&gt;</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="236">фильм</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="274">жақсы</text></g>
<g data-key="fn-a1" data-only="1"><path d="M176 232 L200 126" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 232" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 338" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m1" data-only="1"><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="90"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="90"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="114"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="114"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="138"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="138"></rect><path d="M 209 85 L 203 85 L 203 167 L 209 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 85 L 313 85 L 313 167 L 307 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="106.1">1,000</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="106.1">0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="130.1">−0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="130.1">1,000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="154.1">1,500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="154.1">−0,500</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="76"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="184"></text><foreignObject x="202" y="58.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="Q = XW_q"></span> · 3×2</span></div></foreignObject><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="196"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="196"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="220"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="220"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="244"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="244"></rect><path d="M 209 191 L 203 191 L 203 273 L 209 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 191 L 313 191 L 313 273 L 307 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="212.1">0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="212.1">1,000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="236.1">1,000</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="236.1">−0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="260.1">−0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="260.1">1,500</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="182"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="290"></text><foreignObject x="202" y="164.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="K = XW_k"></span> · 3×2</span></div></foreignObject><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="302"></rect><rect fill="#F4F3EF" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="302"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="326"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="326"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="350"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="350"></rect><path d="M 209 297 L 203 297 L 203 379 L 209 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 297 L 313 297 L 313 379 L 307 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="318.1">1,000</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="318.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="342.1">0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="342.1">1,000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="366.1">0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="366.1">−1,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="288"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="396"></text><foreignObject x="202" y="270.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="V = XW_v"></span> · 3×2</span></div></foreignObject></g>
<g data-key="fn-a2" data-only="1"><path d="M316 126 L392 160" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M316 232 L392 200" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m2" data-only="1"><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="496" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="160"></rect><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="496" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="198"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="198"></rect><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="496" y="198"></rect><path d="M 399 117 L 393 117 L 393 241 L 399 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 545 117 L 551 117 L 551 241 L 545 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="145.1">0,707</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="145.1">0,530</text><text fill="#111" font-size="12" text-anchor="middle" x="520.0" y="145.1">0,177</text><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="183.1">0,530</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="183.1">−0,707</text><text fill="#111" font-size="12" text-anchor="middle" x="520.0" y="183.1">1,237</text><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="221.1">0,177</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="221.1">1,237</text><text fill="#111" font-size="12" text-anchor="middle" x="520.0" y="221.1">−1,061</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="472.0" y="108">3 × 3</text><foreignObject x="422.5" y="237.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="S = QK^{\top}/\sqrt2"></div></foreignObject></g>
<g data-key="fn-a3" data-only="1"><path d="M552 179 L592 179" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m3" data-only="1"><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="600" y="122"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="648" y="122"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="696" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="600" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="648" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="696" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="600" y="198"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="648" y="198"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="696" y="198"></rect><path d="M 599 117 L 593 117 L 593 241 L 599 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 745 117 L 751 117 L 751 241 L 745 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="624.0" y="145.1">0,412</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="145.1">0,345</text><text fill="#111" font-size="12" text-anchor="middle" x="720.0" y="145.1">0,243</text><text fill="#111" font-size="12" text-anchor="middle" x="624.0" y="183.1">0,301</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="183.1">0,087</text><text fill="#111" font-size="12" text-anchor="middle" x="720.0" y="183.1">0,611</text><text fill="#111" font-size="12" text-anchor="middle" x="624.0" y="221.1">0,239</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="221.1">0,691</text><text fill="#111" font-size="12" text-anchor="middle" x="720.0" y="221.1">0,069</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="672.0" y="108">3 × 3</text><foreignObject x="605" y="237.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="A = \operatorname{softmax}(S)"></div></foreignObject></g>
<g data-key="fn-a4" data-only="1"><path d="M752 179 L792 179" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-vb" data-only="1"><path d="M320 338 L888 338 L888 248" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="470.5" y="312.68" width="259" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#73B222;font-weight:400"><span><span data-tex="V"></span> бағаларсыз <span data-tex="O = AV"></span> қоспасына барады</span></div></foreignObject></g>
<g data-key="fn-m4" data-only="1"><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="800" y="122"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="848" y="122"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="800" y="160"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="848" y="160"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="800" y="198"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="848" y="198"></rect><path d="M 799 117 L 793 117 L 793 241 L 799 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 897 117 L 903 117 L 903 241 L 897 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="824.0" y="145.1">0,706</text><text fill="#111" font-size="12" text-anchor="middle" x="872.0" y="145.1">0,103</text><text fill="#111" font-size="12" text-anchor="middle" x="824.0" y="183.1">0,651</text><text fill="#111" font-size="12" text-anchor="middle" x="872.0" y="183.1">−0,524</text><text fill="#111" font-size="12" text-anchor="middle" x="824.0" y="221.1">0,620</text><text fill="#111" font-size="12" text-anchor="middle" x="872.0" y="221.1">0,622</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="848.0" y="108">3 × 2</text><foreignObject x="815.5" y="237.46" width="65" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="O = AV"></div></foreignObject></g>
<g data-key="fn-c1" data-only="1"><path d="M904 179 L936 179 L936 390 L20 390 L20 439 L50 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m5" data-only="1"><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="420"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="420"></rect><path d="M 59 415 L 53 415 L 53 463 L 59 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 157 415 L 163 415 L 163 463 L 157 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="443.1">0,706</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="443.1">0,103</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="406">1 × 2</text><foreignObject x="21" y="459.46" width="174" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="o_1"></span> = <span data-tex="O"></span>, 1-жол</span></div></foreignObject></g>
<g data-key="fn-a5" data-only="1"><path d="M164 439 L222 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m6" data-only="1"><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="230" y="420"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="278" y="420"></rect><path d="M 229 415 L 223 415 L 223 463 L 229 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 327 415 L 333 415 L 333 463 L 327 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="254.0" y="443.1">−0,250</text><text fill="#111" font-size="12" text-anchor="middle" x="302.0" y="443.1">0,302</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="278.0" y="406">1 × 2</text><foreignObject x="228.5" y="459.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="z = o_1 W_o + c"></div></foreignObject></g>
<g data-key="fn-a6" data-only="1"><path d="M334 439 L392 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m7" data-only="1"><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="420"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="420"></rect><path d="M 399 415 L 393 415 L 393 463 L 399 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 497 415 L 503 415 L 503 463 L 497 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="443.1">0,365</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="443.1">0,635</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="448.0" y="406">1 × 2</text><foreignObject x="381" y="459.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="p = \operatorname{softmax}(z)"></div></foreignObject></g>
<g data-key="fn-a7" data-only="1"><path d="M504 439 L562 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m8" data-only="1"><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="80" x="570" y="420"></rect><path d="M 569 415 L 563 415 L 563 463 L 569 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 651 415 L 657 415 L 657 463 L 651 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="610.0" y="443.1">0,4548</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="610.0" y="406">loss</text><foreignObject x="569" y="459.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="L = -\log p_2"></div></foreignObject></g>
<g data-key="fn-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="22.0" y="14"></rect></g>
<g data-key="fn-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="137.0" y="14"></rect></g>
<g data-key="fn-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="252.0" y="14"></rect></g>
<g data-key="fn-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="367.0" y="14"></rect></g>
<g data-key="fn-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="482.0" y="14"></rect></g>
<g data-key="fn-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="597.0" y="14"></rect></g>
<g data-key="fn-tab6" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="712.0" y="14"></rect></g>
<g data-key="fn-tab7" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="827.0" y="14"></rect></g>
<g data-key="fn-f0" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="64" y="169"></rect></g>
<g data-key="fn-f1" data-only="1"><rect fill="none" height="320" rx="8" stroke="#D83BB9" stroke-width="2.6" width="132" x="196" y="66"></rect></g>
<g data-key="fn-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="394" y="116"></rect></g>
<g data-key="fn-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="594" y="116"></rect></g>
<g data-key="fn-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="794" y="116"></rect></g>
<g data-key="fn-f5" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="414"></rect><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="224" y="414"></rect></g>
<g data-key="fn-f6" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="394" y="414"></rect></g>
<g data-key="fn-f7" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="92" x="564" y="414"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="fn-f0" data-on="fn-m0 fn-tab0 fn-f0"><div class="step-kicker">1-қадам · кіріс</div><h4>Эмбеддингтер мен проекциялар</h4><div class="math-display" data-tex="X=\begin{bmatrix}1&0\\0&1\\1&-1\end{bmatrix}\begin{matrix}\leftarrow \langle\text{CLS}\rangle\\ \leftarrow \text{фильм}\\ \leftarrow \text{жақсы}\end{matrix}"></div><div class="math-display" data-tex="W_q=\begin{bmatrix}1{,}0&0{,}5\\-0{,}5&1{,}0\end{bmatrix},\quad W_k=\begin{bmatrix}0{,}5&1{,}0\\1{,}0&-0{,}5\end{bmatrix},\quad W_v=\begin{bmatrix}1{,}0&0\\0{,}5&1{,}0\end{bmatrix}"></div><p>Эмбеддингтер көрнекілік үшін алынған: CLS-тің екінші координатасы нөл, бұл backward кезінде керек болады.</p></div>
<div class="step-panel" data-focus="fn-f1" data-on="fn-m0 fn-a1 fn-m1 fn-tab1 fn-f1"><div class="step-kicker">2-қадам · проекциялар</div><h4>Сұраныстар, кілттер, мәндер</h4><div class="math-display" data-tex="Q=\begin{bmatrix}1{,}0&0{,}5\\-0{,}5&1{,}0\\1{,}5&-0{,}5\end{bmatrix},\quad K=\begin{bmatrix}0{,}5&1{,}0\\1{,}0&-0{,}5\\-0{,}5&1{,}5\end{bmatrix},\quad V=\begin{bmatrix}1{,}0&0\\0{,}5&1{,}0\\0{,}5&-1{,}0\end{bmatrix}"></div><p>Әр матрицаның бірінші жолы <span class="math-inline" data-tex="W"></span> матрицасының бірінші жолымен бірдей: <span class="math-inline" data-tex="x_1=(1;\,0)"></span> оны жай ғана таңдап алады.</p></div>
<div class="step-panel" data-focus="fn-f2" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-tab2 fn-f2"><div class="step-kicker">3-қадам · бағалар</div><h4>Тоғыз скаляр көбейтінді</h4><div class="math-display" data-tex="S=\frac{QK^{\top}}{\sqrt{2}}=\begin{bmatrix}0{,}7071&0{,}5303&0{,}1768\\0{,}5303&-0{,}7071&1{,}2374\\0{,}1768&1{,}2374&-1{,}0607\end{bmatrix}"></div><p>Бірінші жол әр кілттің CLS-ке қаншалықты сәйкес келетінін көрсетеді; ең үлкен баға CLS-тің өзінде.</p></div>
<div class="step-panel" data-focus="fn-f3" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-tab3 fn-f3"><div class="step-kicker">4-қадам · softmax</div><h4>Зейін салмақтары</h4><div class="math-display" data-tex="A=\operatorname{softmax}_{\text{жолдар}}(S)=\begin{bmatrix}0{,}4121&0{,}3454&0{,}2425\\0{,}3014&0{,}0874&0{,}6112\\0{,}2393&0{,}6912&0{,}0694\end{bmatrix}"></div><p>Әр жолдың қосындысы 1. CLS жолы біркелкіге жақын: 0,412, 0,345, 0,243.</p></div>
<div class="step-panel" data-focus="fn-f4" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-tab4 fn-f4"><div class="step-kicker">5-қадам · қоспа</div><h4>CLS шығысы</h4><div class="math-display" data-tex="\begin{gathered}o_1=0{,}4121\,v_1+0{,}3454\,v_2+0{,}2425\,v_3=\left(0{,}7061;\ 0{,}1029\right) \\ O=\begin{bmatrix}0{,}7061&0{,}1029\\0{,}6507&-0{,}5238\\0{,}6197&0{,}6218\end{bmatrix}\end{gathered}"></div><p>CLS шығысы үш мәннің қоспасына тең. Қалған екі жол да есептелген, бірақ классификаторға бармайды.</p></div>
<div class="step-panel" data-focus="fn-f5" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-c1 fn-m5 fn-a5 fn-m6 fn-tab5 fn-f5"><div class="step-kicker">6-қадам · сызықтық қабат</div><h4>Екі логит</h4><div class="math-display" data-tex="W_o=\begin{bmatrix}-0{,}5&0{,}5\\1{,}0&-0{,}5\end{bmatrix},\ c=\left(0;\ 0\right)\ \Rightarrow\ z=\left(-0{,}2502;\ 0{,}3016\right)"></div><p>Екінші логит біріншіден үлкен, модель қазірдің өзінде позитивке бейім.</p></div>
<div class="step-panel" data-focus="fn-f6" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-c1 fn-m5 fn-a5 fn-m6 fn-a6 fn-m7 fn-tab6 fn-f6"><div class="step-kicker">7-қадам · softmax</div><h4>Кластардың ықтималдықтары</h4><div class="math-display" data-tex="p=\operatorname{softmax}(z)=\left(0{,}3654;\ 0{,}6346\right)"></div><p>Дұрыс класқа 0,6346 тиеді.</p></div>
<div class="step-panel" data-focus="fn-f7" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-c1 fn-m5 fn-a5 fn-m6 fn-a6 fn-m7 fn-a7 fn-m8 fn-tab7 fn-f7"><div class="step-kicker">8-қадам · loss</div><h4>Бір сан</h4><div class="math-display" data-tex="L=-\log 0{,}6346=0{,}4548"></div><p>Модель дұрыс жауапқа бейім, бірақ оған толық сенімді емес: loss нөлден айтарлықтай үлкен.</p></div>
</div>
</div>
<div class="callout">
<strong>A матрицасының үш жолынан loss-қа біреуі ғана жетеді.</strong> Жауапқа тек CLS токенінің зейін үлестірімі әсер етеді; «фильм» және «жақсы» жолдары есептелген, бірақ классификаторға түспеген. Сонда да бірінші жолға үш токеннің бәрінің кілттері мен мәндері қатысады, градиенттің қайда баратынын осы анықтайды.
</div>
<hr/>

<h2 id="attention-part-12">13-бөлім. Forward нені есте сақтауы керек</h2>
<p>
  Backward тізбектік ережені блоктарға оңнан солға қарай қолданады. Әр блоктың жергілікті туындысын есептеу үшін forward кезінде есептелген шамалар керек.
</p>
<table class="shape-table">
<thead><tr><th>Нені сақтаймыз</th><th>Пішін</th><th>Backward-та не үшін керек</th></tr></thead>
<tbody>
<tr><td><code>X</code></td><td><code>3×2</code></td><td><span class="math-inline" data-tex="dW_q,\ dW_k,\ dW_v = X^{\top}(dQ,\ dK,\ dV)"></span> үшін</td></tr>
<tr><td><code>Q</code>, <code>K</code></td><td><code>3×2</code></td><td>бір-бірі үшін: <span class="math-inline" data-tex="dQ = dS\,K/\sqrt{d_k}"></span>, <span class="math-inline" data-tex="dK = dS^{\top}Q/\sqrt{d_k}"></span></td></tr>
<tr><td><code>V</code></td><td><code>3×2</code></td><td><span class="math-inline" data-tex="dA = dO\,V^{\top}"></span> үшін</td></tr>
<tr><td><code>A</code> (softmax)</td><td><code>3×3</code></td><td>softmax якобианы үшін және <span class="math-inline" data-tex="dV = A^{\top}dO"></span> үшін</td></tr>
<tr><td><span class="math-inline" data-tex="o_1"></span></td><td><code>2</code></td><td><span class="math-inline" data-tex="dW_o = o_1^{\top}dz"></span> үшін</td></tr>
<tr><td><code>p</code> (softmax)</td><td><code>2</code></td><td><span class="math-inline" data-tex="dz = p - y"></span> үшін</td></tr>
</tbody>
</table>
<div class="math-display" data-tex="\frac{\partial L}{\partial z}=p-y,\qquad \frac{\partial L}{\partial A}=\frac{\partial L}{\partial O}V^{\top},\qquad \frac{\partial L}{\partial s_{ij}}=a_{ij}\Bigl(\frac{\partial L}{\partial a_{ij}}-\sum_m a_{im}\frac{\partial L}{\partial a_{im}}\Bigr)"></div>
<div class="callout-blue">
<strong>Жад T² бойынша өседі.</strong> T токеннен тұратын сөйлем үшін <span class="math-inline" data-tex="A"></span> матрицасы T×T сан алады және оны backward-қа дейін сақтау керек. Бұл трансформерлердің контекст ұзындығын шектейді және FlashAttention сияқты тәсілдерге себеп болады: олар <span class="math-inline" data-tex="A"></span> матрицасын сақтамай, backward кезінде қайта есептейді.
</div>
<hr/>

<h2 id="attention-part-13">14-бөлім. Формулалардағы backward</h2>
<p>
  Оңнан солға қарай жүреміз. Softmax пен cross-entropy «болжам минус шындық» айырмасын береді; сызықтық қабат градиентті CLS шығысына жеткізеді. Әрі қарай тармақталу: <span class="math-inline" data-tex="dO"></span> бағалар арқылы <span class="math-inline" data-tex="dA"></span> тармағына және тікелей <span class="math-inline" data-tex="dV"></span> тармағына бөлінеді. Жол бойынша softmax қадамында якобиан салмақталған орташаны шегереді.
</p>
<div aria-label="Self-attention backward-ы формулаларда" class="stage" id="stageBF" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention арқылы кері өту" class="rnn-svg" id="bf-svg" role="img" viewbox="0 0 960 260">
<style>#bf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bf-arrow" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#C30B0A"></path></marker></defs>
<text class="v-title" x="30" y="38">Backward: әр блоктың жергілікті туындысы</text>
<text class="v-small" x="30" y="58">Қызыл көрсеткілер оңнан солға барады; жоғарғысы мәндердің бағаларды айналып өтетін градиенті.</text>
<g data-key="bf-l"><rect class="box-red" height="150" rx="10" width="66" x="870" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 903.0 159)" x="903.0" y="159">Loss</text><path class="edge-red" d="M868 159 L840 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-p"><rect class="box-green" height="150" rx="10" width="80" x="758" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 798.0 159)" x="798.0" y="159">Softmax</text><path class="edge-red" d="M756 159 L728 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-f"><rect class="box-yellow" height="150" rx="10" width="96" x="630" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 678.0 159)" x="678.0" y="159">Linear</text><path class="edge-red" d="M628 159 L600 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-o"><rect class="box-green" height="150" rx="10" width="86" x="512" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 555.0 159)" x="555.0" y="159">Weighted sum</text><path class="edge-red" d="M510 159 L482 159" marker-end="url(#bf-arrow)"></path><path class="edge-red" d="M555 82 L555 70 L258 70 L258 106 L246 106" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-a"><rect class="box-green" height="150" rx="10" width="86" x="394" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 437.0 159)" x="437.0" y="159">Softmax</text><path class="edge-red" d="M392 159 L364 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-s"><rect class="box-green" height="150" rx="10" width="86" x="276" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 319.0 159)" x="319.0" y="159">Scores</text><path class="edge-red" d="M274 159 L246 159" marker-end="url(#bf-arrow)"></path><path class="edge-red" d="M274 184 L246 212" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-qkv"><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="84"></rect><foreignObject x="154.5" y="91.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="V = XW_v"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="137"></rect><foreignObject x="154.5" y="144.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="Q = XW_q"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="190"></rect><foreignObject x="154.5" y="197.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="K = XW_k"></div></foreignObject></g>
<g data-key="bf-x"><rect class="box-blue" height="150" rx="10" width="84" x="24" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 66.0 159)" x="66.0" y="159">Input</text><path class="edge-red" d="M132 159 L110 159" marker-end="url(#bf-arrow)"></path></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="bf-p" data-on="bf-l bf-p"><div class="step-kicker">1-қадам · softmax + CE</div><h4>Болжам минус шындық</h4><div class="math-display" data-tex="dz=\dfrac{\partial L}{\partial z}=p-y"></div><p>Логиттер бойынша градиент үлестірім мен one-hot белгілеменің айырмасына тең.</p></div>
<div class="step-panel" data-focus="bf-f" data-on="bf-p bf-f"><div class="step-kicker">2-қадам · сызықтық қабат</div><h4>Градиент тек <span class="math-inline" data-tex="o_1"></span> векторына келеді</h4><div class="math-display" data-tex="dW_o=o_1^{\top}dz,\quad dc=dz,\quad do_1=dz\,W_o^{\top},\quad dO=\begin{bmatrix}do_1\\0\\0\end{bmatrix}"></div><p><span class="math-inline" data-tex="dW_o"></span> сыртқы көбейтіндіге, <span class="math-inline" data-tex="dc"></span> вектордың өзіне тең, <span class="math-inline" data-tex="do_1"></span> әрі қарай кері кетеді. <span class="math-inline" data-tex="dO"></span> матрицасының қалған жолдары нөл: олардың шығыстары қолданылмаған.</p></div>
<div class="step-panel" data-focus="bf-o" data-on="bf-f bf-o"><div class="step-kicker">3-қадам · қоспа</div><h4>Тармақталу: dA және dV</h4><div class="math-display" data-tex="dA=dO\,V^{\top},\qquad dV=A^{\top}dO"></div><p><span class="math-inline" data-tex="O=AV"></span> өрнегі <span class="math-inline" data-tex="A"></span> бойынша да, <span class="math-inline" data-tex="V"></span> бойынша да сызықтық, сондықтан градиент екі тармаққа бөлінеді. <span class="math-inline" data-tex="dV"></span> softmax-ты айналып өтіп, проекцияларға тікелей барады.</p></div>
<div class="step-panel" data-focus="bf-a" data-on="bf-o bf-a"><div class="step-kicker">4-қадам · softmax</div><h4>Салмақталған орташаны шегереміз</h4><div class="math-display" data-tex="ds_{ij}=a_{ij}\Bigl(da_{ij}-\sum_{m}a_{im}\,da_{im}\Bigr)"></div><p>Жол ішінде әр салмақ барлық бағаға тәуелді. Нәтиже: <span class="math-inline" data-tex="ds_{ij}"></span> мәні <span class="math-inline" data-tex="da_{ij}"></span> мәнінің жол бойынша орташадан ауытқуын салмаққа көбейткенге тең. <span class="math-inline" data-tex="dS"></span> жолының қосындысы әрқашан нөл.</p></div>
<div class="step-panel" data-focus="bf-s" data-on="bf-a bf-s"><div class="step-kicker">5-қадам · бағалар</div><h4>Сұраныстар мен кілттер градиент алмасады</h4><div class="math-display" data-tex="dQ=\frac{dS\,K}{\sqrt{d_k}},\qquad dK=\frac{dS^{\top}Q}{\sqrt{d_k}}"></div><p><span class="math-inline" data-tex="dQ"></span> кілттерді, <span class="math-inline" data-tex="dK"></span> сұраныстарды алады. <span class="math-inline" data-tex="dQ"></span> есебіне <span class="math-inline" data-tex="dS"></span> жолдары, <span class="math-inline" data-tex="dK"></span> есебіне оның бағандары кіреді.</p></div>
<div class="step-panel" data-focus="bf-qkv" data-on="bf-s bf-qkv"><div class="step-kicker">6-қадам · проекциялар</div><h4>Ортақ матрица токендер бойынша қосынды алады</h4><div class="math-display" data-tex="dW_q=X^{\top}dQ,\quad dW_k=X^{\top}dK,\quad dW_v=X^{\top}dV"></div><p>Әр проекция үш токеннің бәріне қолданылған, сондықтан оның градиенті үш үлестің қосындысына тең, ол <span class="math-inline" data-tex="X^{\top}dQ"></span> түрінде жазылады.</p></div>
<div class="step-panel" data-focus="bf-x" data-on="bf-qkv bf-x"><div class="step-kicker">7-қадам · кіріс бойынша градиент</div><h4>Эмбеддингтерге баратын үш ағын</h4><div class="math-display" data-tex="dX=dQ\,W_q^{\top}+dK\,W_k^{\top}+dV\,W_v^{\top}"></div><p>Бұл градиент эмбеддингтер оқытылғанда немесе зейіннің алдында басқа қабаттар тұрғанда қажет. Токен градиентті сұраныс ретінде, кілт ретінде және мән ретінде алады.</p></div>
</div>
</div>
<p class="stage-hint">Әр қадам бір жергілікті туынды береді; төменде дәл осы қадамдар біздің объектінің сандарымен орындалады.</p>
<div class="callout">
<strong>Backward сол тізбекті кері қарай өтеді, бірақ тармақталу бар.</strong> Градиент <span class="math-inline" data-tex="p-y"></span> айырмасынан басталады, жол бойынша softmax орташаны шегеріп, <span class="math-inline" data-tex="dA"></span> мәнін <span class="math-inline" data-tex="dS"></span> мәніне айналдырады, ал <span class="math-inline" data-tex="V"></span> өз градиентін бағаларды айналып өтіп, тікелей алады. <span class="math-inline" data-tex="X"></span> кірісінде үш ағын түйіседі: <span class="math-inline" data-tex="Q"></span>, <span class="math-inline" data-tex="K"></span> және <span class="math-inline" data-tex="V"></span> арқылы.
</div>
<h3>Сол градиенттер матрица элементтері бойынша</h3>
<p>Элементтер бойынша толық кері өту. Бір жол бір токенге сәйкес келеді; жоғарыда ағымдағы қадам көрсетілген; «Келесі» батырмасы келесі градиент матрицасын қосады.</p>
<div aria-label="Сол градиенттер матрица элементтері бойынша" class="stage" id="stageSB" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention backward-ы элементтер бойынша" class="rnn-svg" id="sb-svg" role="img" viewbox="0 0 960 520">
<style>#sb-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sb-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"></path></marker><marker id="sb-arb" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="24.0" y="16"></rect><foreignObject x="57.2" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dz,\ dW_o"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="177.3" y="16"></rect><foreignObject x="229" y="18.68" width="42" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dO"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="330.7" y="16"></rect><foreignObject x="364.8" y="18.68" width="77" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dA"></span> және <span data-tex="dV"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="484.0" y="16"></rect><foreignObject x="502.2" y="18.68" width="109" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dS"></span> (softmax)</span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="637.3" y="16"></rect><foreignObject x="674.5" y="18.68" width="71" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dQ,\ dK"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="790.7" y="16"></rect><foreignObject x="801.8" y="18.68" width="123" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dW_q,\ dW_k,\ dW_v"></div></foreignObject><foreignObject x="30" y="44.68" width="900" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>бүкіл backward элементтер бойынша: <span data-tex="dz \to dO \to dA \to dS \to dQ, dK"></span>; <span data-tex="dO \to dV"></span> тармағы softmax-ты айналып өтеді</span></div></foreignObject>
<g data-key="sb-m0" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="38" width="96" x="40" y="138"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="88" x2="88" y1="138" y2="176"></line><path d="M 39 133 L 33 133 L 33 181 L 39 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 137 133 L 143 133 L 143 181 L 137 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="35" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dz_{1,1}"></div></foreignObject><foreignObject x="83" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dz_{1,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="88.0" y="124">1 × 2</text><foreignObject x="47" y="177.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dz = p - y"></div></foreignObject></g>
<g data-key="sb-a1" data-only="1"><path d="M144 157 L192 157" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-m1" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="200" y="100"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="248" x2="248" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="200" x2="296" y1="138" y2="138"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="200" x2="296" y1="176" y2="176"></line><path d="M 199 95 L 193 95 L 193 219 L 199 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 297 95 L 303 95 L 303 219 L 297 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="195" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{1,1}"></div></foreignObject><foreignObject x="243" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{1,2}"></div></foreignObject><foreignObject x="195" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{2,1}"></div></foreignObject><foreignObject x="243" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{2,2}"></div></foreignObject><foreignObject x="195" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{3,1}"></div></foreignObject><foreignObject x="243" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="248.0" y="86">3 × 2</text><foreignObject x="161.5" y="215.46" width="173" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dO"></span>: тек 1-жол нөл емес</span></div></foreignObject></g>
<g data-key="sb-a2" data-only="1"><path d="M304 157 L352 157" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-m2" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="144" x="360" y="100"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="408" x2="408" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="456" x2="456" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="360" x2="504" y1="138" y2="138"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="360" x2="504" y1="176" y2="176"></line><path d="M 359 95 L 353 95 L 353 219 L 359 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 505 95 L 511 95 L 511 219 L 505 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="355" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{1,1}"></div></foreignObject><foreignObject x="403" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{1,2}"></div></foreignObject><foreignObject x="451" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{1,3}"></div></foreignObject><foreignObject x="355" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{2,1}"></div></foreignObject><foreignObject x="403" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{2,2}"></div></foreignObject><foreignObject x="451" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{2,3}"></div></foreignObject><foreignObject x="355" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{3,1}"></div></foreignObject><foreignObject x="403" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{3,2}"></div></foreignObject><foreignObject x="451" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="432.0" y="86">3 × 3</text><foreignObject x="382.5" y="215.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dA = dO\,V^{\top}"></div></foreignObject></g>
<g data-key="sb-vb" data-only="1"><path d="M280 246 L280 318 L400 318 L400 342" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="304.5" y="292.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#C30B0A;font-weight:400" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="sb-mV" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="320" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="368" x2="368" y1="350" y2="464"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="320" x2="416" y1="388" y2="388"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="320" x2="416" y1="426" y2="426"></line><path d="M 319 345 L 313 345 L 313 469 L 319 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 417 345 L 423 345 L 423 469 L 417 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="315" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{1,1}"></div></foreignObject><foreignObject x="363" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{1,2}"></div></foreignObject><foreignObject x="315" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{2,1}"></div></foreignObject><foreignObject x="363" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{2,2}"></div></foreignObject><foreignObject x="315" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{3,1}"></div></foreignObject><foreignObject x="363" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="368.0" y="336">3 × 2</text><foreignObject x="322.5" y="465.46" width="91" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="sb-a3" data-only="1"><path d="M512 157 L560 157" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-m3" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="144" x="568" y="100"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="616" x2="616" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="664" x2="664" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="568" x2="712" y1="138" y2="138"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="568" x2="712" y1="176" y2="176"></line><path d="M 567 95 L 561 95 L 561 219 L 567 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 713 95 L 719 95 L 719 219 L 713 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="563" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{1,1}"></div></foreignObject><foreignObject x="611" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{1,2}"></div></foreignObject><foreignObject x="659" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{1,3}"></div></foreignObject><foreignObject x="563" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{2,1}"></div></foreignObject><foreignObject x="611" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{2,2}"></div></foreignObject><foreignObject x="659" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{2,3}"></div></foreignObject><foreignObject x="563" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{3,1}"></div></foreignObject><foreignObject x="611" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{3,2}"></div></foreignObject><foreignObject x="659" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="640.0" y="86">3 × 3</text><foreignObject x="534" y="215.46" width="212" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dS"></span> (жолдар бойынша softmax)</span></div></foreignObject></g>
<g data-key="sb-c1" data-only="1"><path d="M720 157 L930 157 L930 505 L20 505 L20 407 L50 407" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-mQK" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="60" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="108" x2="108" y1="350" y2="464"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="60" x2="156" y1="388" y2="388"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="60" x2="156" y1="426" y2="426"></line><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 157 345 L 163 345 L 163 469 L 157 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="55" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{1,1}"></div></foreignObject><foreignObject x="103" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{1,2}"></div></foreignObject><foreignObject x="55" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{2,1}"></div></foreignObject><foreignObject x="103" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{2,2}"></div></foreignObject><foreignObject x="55" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{3,1}"></div></foreignObject><foreignObject x="103" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="336">3 × 2</text><foreignObject x="49.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dQ = dS\,K/\sqrt2"></div></foreignObject><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="190" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="238" x2="238" y1="350" y2="464"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="190" x2="286" y1="388" y2="388"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="190" x2="286" y1="426" y2="426"></line><path d="M 189 345 L 183 345 L 183 469 L 189 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 287 345 L 293 345 L 293 469 L 287 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="185" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{1,1}"></div></foreignObject><foreignObject x="233" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{1,2}"></div></foreignObject><foreignObject x="185" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{2,1}"></div></foreignObject><foreignObject x="233" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{2,2}"></div></foreignObject><foreignObject x="185" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{3,1}"></div></foreignObject><foreignObject x="233" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="238.0" y="336">3 × 2</text><foreignObject x="179.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dK = dS^{\top}Q/\sqrt2"></div></foreignObject></g>
<g data-key="sb-a5" data-only="1"><path d="M436 388 L488 388" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path><foreignObject x="434" y="360.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\,\cdot"></div></foreignObject></g>
<g data-key="sb-mW" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="76" width="96" x="500" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="548" x2="548" y1="350" y2="426"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="500" x2="596" y1="388" y2="388"></line><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 597 345 L 603 345 L 603 431 L 597 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="495" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="543" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="495" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="543" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="548.0" y="336">2 × 2</text><foreignObject x="498.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_q = X^{\top}dQ"></div></foreignObject><rect fill="#C30B0A" fill-opacity="0.12" height="76" width="96" x="630" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="678" x2="678" y1="350" y2="426"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="630" x2="726" y1="388" y2="388"></line><path d="M 629 345 L 623 345 L 623 431 L 629 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 727 345 L 733 345 L 733 431 L 727 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="625" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="673" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="625" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="673" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="678.0" y="336">2 × 2</text><foreignObject x="628.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_k = X^{\top}dK"></div></foreignObject><rect fill="#C30B0A" fill-opacity="0.12" height="76" width="96" x="760" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="808" x2="808" y1="350" y2="426"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="760" x2="856" y1="388" y2="388"></line><path d="M 759 345 L 753 345 L 753 431 L 759 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 857 345 L 863 345 L 863 431 L 857 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="755" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="803" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="755" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="803" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="808.0" y="336">2 × 2</text><foreignObject x="758.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_v = X^{\top}dV"></div></foreignObject></g>
<g data-key="sb-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="22.0" y="14"></rect></g>
<g data-key="sb-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="175.3" y="14"></rect></g>
<g data-key="sb-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="328.7" y="14"></rect></g>
<g data-key="sb-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="482.0" y="14"></rect></g>
<g data-key="sb-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="635.3" y="14"></rect></g>
<g data-key="sb-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="788.7" y="14"></rect></g>
<g data-key="sb-f0" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="34" y="132"></rect></g>
<g data-key="sb-f1" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="194" y="94"></rect></g>
<g data-key="sb-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="354" y="94"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="314" y="344"></rect></g>
<g data-key="sb-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="562" y="94"></rect></g>
<g data-key="sb-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="344"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="184" y="344"></rect></g>
<g data-key="sb-f5" data-only="1"><rect fill="none" height="96" rx="8" stroke="#D83BB9" stroke-width="2.6" width="384" x="486" y="340"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="sb-f0" data-on="sb-m0 sb-tab0 sb-f0"><div class="step-kicker">1-қадам · шығыс</div><h4><span class="math-inline" data-tex="dz"></span></h4><p><span class="math-inline" data-tex="dz=p-y"></span>; осыдан <span class="math-inline" data-tex="dW_o=o_1^{\top}dz"></span> және <span class="math-inline" data-tex="dc=dz"></span> шығады.</p></div>
<div class="step-panel" data-focus="sb-f1" data-on="sb-m0 sb-a1 sb-m1 sb-tab1 sb-f1"><div class="step-kicker">2-қадам · сызықтық</div><h4><span class="math-inline" data-tex="dz \to dO"></span></h4><p><span class="math-inline" data-tex="do_{1,m}=\sum_k dz_kW^{o}_{m,k}"></span>; <span class="math-inline" data-tex="dO"></span> матрицасының 2 және 3-жолдары нөл.</p></div>
<div class="step-panel" data-focus="sb-f2" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-tab2 sb-f2"><div class="step-kicker">3-қадам · қоспа</div><h4><span class="math-inline" data-tex="dO \to dA"></span> және <span class="math-inline" data-tex="dV"></span></h4><p><span class="math-inline" data-tex="da_{i,j}=\sum_m do_{i,m}v_{j,m}"></span> және <span class="math-inline" data-tex="dv_{j,m}=\sum_i a_{i,j}do_{i,m}"></span>. Үзік сызықпен мәндердің softmax-ты айналып өтетін тармағы көрсетілген.</p></div>
<div class="step-panel" data-focus="sb-f3" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-a3 sb-m3 sb-tab3 sb-f3"><div class="step-kicker">4-қадам · softmax</div><h4><span class="math-inline" data-tex="dA \to dS"></span></h4><p><span class="math-inline" data-tex="ds_{i,j}=a_{i,j}\bigl(da_{i,j}-\sum_m a_{i,m}da_{i,m}\bigr)"></span> жолдар бойынша.</p></div>
<div class="step-panel" data-focus="sb-f4" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-a3 sb-m3 sb-c1 sb-mQK sb-tab4 sb-f4"><div class="step-kicker">5-қадам · бағалар</div><h4><span class="math-inline" data-tex="dS \to dQ,\ dK"></span></h4><p><span class="math-inline" data-tex="dq_{i,m}=\tfrac{1}{\sqrt2}\sum_j ds_{i,j}k_{j,m}"></span>, <span class="math-inline" data-tex="dk_{j,m}=\tfrac{1}{\sqrt2}\sum_i ds_{i,j}q_{i,m}"></span>.</p></div>
<div class="step-panel" data-focus="sb-f5" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-a3 sb-m3 sb-c1 sb-mQK sb-a5 sb-mW sb-tab5 sb-f5"><div class="step-kicker">6-қадам · проекциялар</div><h4><span class="math-inline" data-tex="dQ,\ dK,\ dV \to dW"></span></h4><p><span class="math-inline" data-tex="dW^{q}_{m,n}=\sum_i x_{i,m}dq_{i,n}"></span>: <span class="math-inline" data-tex="X"></span> бағандары <span class="math-inline" data-tex="dQ"></span> матрицасына көбейтіледі; кілттер мен мәндер үшін де дәл осылай.</p></div>
</div>
</div>
<hr/>

<h2 id="attention-part-14">15-бөлім. Сандардағы backward</h2>
<p>
  Енді сол тізбек сандармен. <span class="math-inline" data-tex="dz=\left(0{,}3654;\ -0{,}3654\right)"></span> мәнінен бастаймыз. Классификатор тек <span class="math-inline" data-tex="o_1"></span> векторына қарайды, сондықтан <span class="math-inline" data-tex="dO"></span> матрицасында бір ғана жол нөл емес, әрі қарай <span class="math-inline" data-tex="dA"></span> және <span class="math-inline" data-tex="dS"></span> матрицаларында да тек CLS жолы нөл емес. Осыдан <span class="math-inline" data-tex="dQ"></span> тек CLS үшін нөлден өзге. Ал <span class="math-inline" data-tex="dK"></span> және <span class="math-inline" data-tex="dV"></span> үш токеннің бәрінде нөл емес: CLS олардың әрқайсысына қараған.
</p>
<div aria-label="Кері өтудің сандары" class="stage numeric-stage" id="stageBN" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention кері өтуінің сандары" class="rnn-svg" id="bn-svg" role="img" viewbox="0 0 960 520">
<style>#bn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bn-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"></path></marker><marker id="bn-arb" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="24.0" y="16"></rect><foreignObject x="57.2" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dz,\ dW_o"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="177.3" y="16"></rect><foreignObject x="229" y="18.68" width="42" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dO"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="330.7" y="16"></rect><foreignObject x="364.8" y="18.68" width="77" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dA"></span> және <span data-tex="dV"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="484.0" y="16"></rect><foreignObject x="502.2" y="18.68" width="109" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dS"></span> (softmax)</span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="637.3" y="16"></rect><foreignObject x="674.5" y="18.68" width="71" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dQ,\ dK"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="790.7" y="16"></rect><foreignObject x="801.8" y="18.68" width="123" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dW_q,\ dW_k,\ dW_v"></div></foreignObject><text fill="#5E5850" font-size="12" text-anchor="middle" x="480" y="62">градиент қабаттар бойынша оңнан солға барады; тек CLS токенінің жолы нөл емес</text>
<g data-key="bn-m0" data-only="1"><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="40" y="138"></rect><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="88" y="138"></rect><path d="M 39 133 L 33 133 L 33 181 L 39 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 137 133 L 143 133 L 143 181 L 137 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="64.0" y="161.1">0,365</text><text fill="#111" font-size="12" text-anchor="middle" x="112.0" y="161.1">−0,365</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="88.0" y="124">1 × 2</text><foreignObject x="47" y="177.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dz = p - y"></div></foreignObject></g>
<g data-key="bn-a1" data-only="1"><path d="M144 157 L192 157" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-m1" data-only="1"><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="200" y="100"></rect><rect fill="rgb(255,154,154)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="248" y="100"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="200" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="248" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="200" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="248" y="176"></rect><path d="M 199 95 L 193 95 L 193 219 L 199 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 297 95 L 303 95 L 303 219 L 297 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="224.0" y="123.1">−0,365</text><text fill="#111" font-size="12" text-anchor="middle" x="272.0" y="123.1">0,548</text><text fill="#111" font-size="12" text-anchor="middle" x="224.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="272.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="224.0" y="199.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="272.0" y="199.1">0,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="248.0" y="86">3 × 2</text><foreignObject x="161.5" y="215.46" width="173" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dO"></span>: тек 1-жол нөл емес</span></div></foreignObject></g>
<g data-key="bn-a2" data-only="1"><path d="M304 157 L352 157" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-m2" data-only="1"><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="360" y="100"></rect><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="408" y="100"></rect><rect fill="rgb(255,145,145)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="456" y="100"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="360" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="408" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="456" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="360" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="408" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="456" y="176"></rect><path d="M 359 95 L 353 95 L 353 219 L 359 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 505 95 L 511 95 L 511 219 L 505 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="384.0" y="123.1">−0,365</text><text fill="#111" font-size="12" text-anchor="middle" x="432.0" y="123.1">0,365</text><text fill="#111" font-size="12" text-anchor="middle" x="480.0" y="123.1">−0,731</text><text fill="#111" font-size="12" text-anchor="middle" x="384.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="432.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="480.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="384.0" y="199.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="432.0" y="199.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="480.0" y="199.1">0,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="432.0" y="86">3 × 3</text><foreignObject x="382.5" y="215.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dA = dO\,V^{\top}"></div></foreignObject></g>
<g data-key="bn-vb" data-only="1"><path d="M280 246 L280 318 L400 318 L400 342" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="304.5" y="292.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#C30B0A;font-weight:400" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="bn-mV" data-only="1"><rect fill="rgb(255,220,220)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="320" y="350"></rect><rect fill="rgb(255,207,207)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="368" y="350"></rect><rect fill="rgb(255,224,224)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="320" y="388"></rect><rect fill="rgb(255,213,213)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="368" y="388"></rect><rect fill="rgb(255,230,230)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="320" y="426"></rect><rect fill="rgb(255,223,223)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="368" y="426"></rect><path d="M 319 345 L 313 345 L 313 469 L 319 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 417 345 L 423 345 L 423 469 L 417 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="344.0" y="373.1">−0,151</text><text fill="#111" font-size="12" text-anchor="middle" x="392.0" y="373.1">0,226</text><text fill="#111" font-size="12" text-anchor="middle" x="344.0" y="411.1">−0,126</text><text fill="#111" font-size="12" text-anchor="middle" x="392.0" y="411.1">0,189</text><text fill="#111" font-size="12" text-anchor="middle" x="344.0" y="449.1">−0,089</text><text fill="#111" font-size="12" text-anchor="middle" x="392.0" y="449.1">0,133</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="368.0" y="336">3 × 2</text><foreignObject x="322.5" y="465.46" width="91" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="bn-a3" data-only="1"><path d="M512 157 L560 157" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-m3" data-only="1"><rect fill="rgb(255,222,222)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="568" y="100"></rect><rect fill="rgb(255,180,180)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="616" y="100"></rect><rect fill="rgb(255,202,202)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="664" y="100"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="568" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="616" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="664" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="568" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="616" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="664" y="176"></rect><path d="M 567 95 L 561 95 L 561 219 L 567 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 713 95 L 719 95 L 719 219 L 713 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="592.0" y="123.1">−0,068</text><text fill="#111" font-size="12" text-anchor="middle" x="640.0" y="123.1">0,196</text><text fill="#111" font-size="12" text-anchor="middle" x="688.0" y="123.1">−0,128</text><text fill="#111" font-size="12" text-anchor="middle" x="592.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="640.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="688.0" y="161.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="592.0" y="199.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="640.0" y="199.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="688.0" y="199.1">0,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="640.0" y="86">3 × 3</text><foreignObject x="534" y="215.46" width="212" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dS"></span> (жолдар бойынша softmax)</span></div></foreignObject></g>
<g data-key="bn-c1" data-only="1"><path d="M720 157 L930 157 L930 505 L20 505 L20 407 L50 407" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-mQK" data-only="1"><rect fill="rgb(255,192,192)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="350"></rect><rect fill="rgb(255,161,161)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="350"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="388"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="388"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="426"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="426"></rect><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 157 345 L 163 345 L 163 469 L 157 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="373.1">0,160</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="373.1">−0,253</text><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="411.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="411.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="449.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="449.1">0,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="336">3 × 2</text><foreignObject x="49.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dQ = dS\,K/\sqrt2"></div></foreignObject><rect fill="rgb(255,229,229)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="190" y="350"></rect><rect fill="rgb(255,237,237)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="238" y="350"></rect><rect fill="rgb(255,199,199)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="190" y="388"></rect><rect fill="rgb(255,222,222)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="238" y="388"></rect><rect fill="rgb(255,215,215)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="190" y="426"></rect><rect fill="rgb(255,230,230)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="238" y="426"></rect><path d="M 189 345 L 183 345 L 183 469 L 189 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 287 345 L 293 345 L 293 469 L 287 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="214.0" y="373.1">−0,048</text><text fill="#111" font-size="12" text-anchor="middle" x="262.0" y="373.1">−0,024</text><text fill="#111" font-size="12" text-anchor="middle" x="214.0" y="411.1">0,138</text><text fill="#111" font-size="12" text-anchor="middle" x="262.0" y="411.1">0,069</text><text fill="#111" font-size="12" text-anchor="middle" x="214.0" y="449.1">−0,091</text><text fill="#111" font-size="12" text-anchor="middle" x="262.0" y="449.1">−0,045</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="238.0" y="336">3 × 2</text><foreignObject x="179.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dK = dS^{\top}Q/\sqrt2"></div></foreignObject></g>
<g data-key="bn-a5" data-only="1"><path d="M436 388 L488 388" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path><foreignObject x="434" y="360.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\,\cdot"></div></foreignObject></g>
<g data-key="bn-mW" data-only="1"><rect fill="rgb(255,205,205)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="500" y="350"></rect><rect fill="rgb(255,182,182)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="548" y="350"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="500" y="388"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="548" y="388"></rect><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 597 345 L 603 345 L 603 431 L 597 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="524.0" y="373.1">0,160</text><text fill="#111" font-size="12" text-anchor="middle" x="572.0" y="373.1">−0,253</text><text fill="#111" font-size="12" text-anchor="middle" x="524.0" y="411.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="572.0" y="411.1">0,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="548.0" y="336">2 × 2</text><foreignObject x="498.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_q = X^{\top}dQ"></div></foreignObject><rect fill="rgb(255,210,210)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="630" y="350"></rect><rect fill="rgb(255,228,228)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="678" y="350"></rect><rect fill="rgb(255,188,188)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="630" y="388"></rect><rect fill="rgb(255,216,216)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="678" y="388"></rect><path d="M 629 345 L 623 345 L 623 431 L 629 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 727 345 L 733 345 L 733 431 L 727 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="654.0" y="373.1">−0,138</text><text fill="#111" font-size="12" text-anchor="middle" x="702.0" y="373.1">−0,069</text><text fill="#111" font-size="12" text-anchor="middle" x="654.0" y="411.1">0,229</text><text fill="#111" font-size="12" text-anchor="middle" x="702.0" y="411.1">0,115</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="678.0" y="336">2 × 2</text><foreignObject x="628.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_k = X^{\top}dK"></div></foreignObject><rect fill="rgb(255,185,185)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="760" y="350"></rect><rect fill="rgb(255,155,155)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="808" y="350"></rect><rect fill="rgb(255,236,236)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="760" y="388"></rect><rect fill="rgb(255,231,231)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="808" y="388"></rect><path d="M 759 345 L 753 345 L 753 431 L 759 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 857 345 L 863 345 L 863 431 L 857 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="784.0" y="373.1">−0,239</text><text fill="#111" font-size="12" text-anchor="middle" x="832.0" y="373.1">0,359</text><text fill="#111" font-size="12" text-anchor="middle" x="784.0" y="411.1">−0,038</text><text fill="#111" font-size="12" text-anchor="middle" x="832.0" y="411.1">0,056</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="808.0" y="336">2 × 2</text><foreignObject x="758.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_v = X^{\top}dV"></div></foreignObject></g>
<g data-key="bn-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="22.0" y="14"></rect></g>
<g data-key="bn-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="175.3" y="14"></rect></g>
<g data-key="bn-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="328.7" y="14"></rect></g>
<g data-key="bn-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="482.0" y="14"></rect></g>
<g data-key="bn-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="635.3" y="14"></rect></g>
<g data-key="bn-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="788.7" y="14"></rect></g>
<g data-key="bn-f0" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="34" y="132"></rect></g>
<g data-key="bn-f1" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="194" y="94"></rect></g>
<g data-key="bn-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="354" y="94"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="314" y="344"></rect></g>
<g data-key="bn-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="562" y="94"></rect></g>
<g data-key="bn-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="344"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="184" y="344"></rect></g>
<g data-key="bn-f5" data-only="1"><rect fill="none" height="96" rx="8" stroke="#D83BB9" stroke-width="2.6" width="384" x="486" y="340"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="bn-f0" data-on="bn-m0 bn-tab0 bn-f0"><div class="step-kicker">1-қадам · dz</div><h4>Болжам минус шындық</h4><div class="math-display" data-tex="\begin{gathered}dz=p-y=\left(0{,}3654;\ -0{,}3654\right) \\ dW_o=o_1^{\top}dz=\begin{bmatrix}0{,}2580&-0{,}2580\\0{,}0376&-0{,}0376\end{bmatrix} \\ dc=\left(0{,}3654;\ -0{,}3654\right)\end{gathered}"></div><p>Модель позитивке 0,635 берді; градиент осы ықтималдықты көтеріп, басқа кластың ықтималдығын түсіруді талап етеді.</p></div>
<div class="step-panel" data-focus="bn-f1" data-on="bn-m0 bn-a1 bn-m1 bn-tab1 bn-f1"><div class="step-kicker">2-қадам · dO</div><h4>Тек CLS жолы нөл емес</h4><div class="math-display" data-tex="do_1=dz\,W_o^{\top}=\left(-0{,}3654;\ 0{,}5482\right),\qquad dO=\begin{bmatrix}-0{,}3654&0{,}5482\\0&0\\0&0\end{bmatrix}"></div><p>«фильм» және «жақсы» жолдары классификаторға бармаған, сондықтан олардың градиенті нөл.</p></div>
<div class="step-panel" data-focus="bn-f2" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-tab2 bn-f2"><div class="step-kicker">3-қадам · dA және dV</div><h4>Бір dO-дан екі тармақ</h4><div class="math-display" data-tex="\begin{gathered}dA=dO\,V^{\top}=\begin{bmatrix}-0{,}3654&0{,}3654&-0{,}7309\\0&0&0\\0&0&0\end{bmatrix} \\ dV=A^{\top}dO=\begin{bmatrix}-0{,}1506&0{,}2259\\-0{,}1262&0{,}1893\\-0{,}0886&0{,}1329\end{bmatrix}\end{gathered}"></div><p><span class="math-inline" data-tex="da_{1j}=do_1\,v_j^{\top}"></span>: ең теріс мән (−0,731) «жақсы» токенінде, демек градиенттік түсу бұл салмақты көтереді. Ал <span class="math-inline" data-tex="dv_j=a_{1j}\,do_1"></span> бойынша үш токеннің бәрі өз зейін салмағымен масштабталған бірдей түзету алады.</p></div>
<div class="step-panel" data-focus="bn-f3" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-a3 bn-m3 bn-tab3 bn-f3"><div class="step-kicker">4-қадам · dS</div><h4>Softmax орташаны шегереді</h4><div class="math-display" data-tex="\sum_m a_{1m}\,da_{1m}=-0{,}2017,\qquad dS=\begin{bmatrix}-0{,}0675&0{,}1959&-0{,}1283\\0&0&0\\0&0&0\end{bmatrix}"></div><p>Әр <span class="math-inline" data-tex="da_{1j}"></span> мәнінен орташа −0,202 шегеріліп, нәтиже <span class="math-inline" data-tex="a_{1j}"></span> салмағына көбейтіледі. <span class="math-inline" data-tex="dS"></span> жолының қосындысы нөл. Таңбалар бағалардың қайда жылжитынын көрсетеді: CLS→фильм азаяды (0,196 &gt; 0), CLS→жақсы және CLS→CLS өседі.</p></div>
<div class="step-panel" data-focus="bn-f4" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-a3 bn-m3 bn-c1 bn-mQK bn-tab4 bn-f4"><div class="step-kicker">5-қадам · dQ және dK</div><h4>Сұраныс тек CLS-те, кілттер бәрінде</h4><div class="math-display" data-tex="\begin{gathered}dQ=\frac{dS\,K}{\sqrt{2}}=\begin{bmatrix}0{,}1600&-0{,}2531\\0&0\\0&0\end{bmatrix} \\ dK=\frac{dS^{\top}Q}{\sqrt{2}}=\begin{bmatrix}-0{,}0477&-0{,}0239\\0{,}1385&0{,}0692\\-0{,}0908&-0{,}0454\end{bmatrix}\end{gathered}"></div><p><span class="math-inline" data-tex="dQ"></span> матрицасының тек бірінші жолы нөл емес. <span class="math-inline" data-tex="dK"></span> матрицасының әр жолы <span class="math-inline" data-tex="ds_{1j}\,q_1/\sqrt2"></span> векторына тең: үшеуі де <span class="math-inline" data-tex="q_1"></span> векторына параллель және қосындысы нөл.</p></div>
<div class="step-panel" data-focus="bn-f5" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-a3 bn-m3 bn-c1 bn-mQK bn-a5 bn-mW bn-tab5 bn-f5"><div class="step-kicker">6-қадам · dW</div><h4><span class="math-inline" data-tex="X^{\top}"></span> үлестерді жинайды</h4><div class="math-display" data-tex="\begin{gathered}dW_q=\begin{bmatrix}0{,}1600&-0{,}2531\\0&0\end{bmatrix} \\ dW_k=\begin{bmatrix}-0{,}1385&-0{,}0692\\0{,}2292&0{,}1146\end{bmatrix} \\ dW_v=\begin{bmatrix}-0{,}2392&0{,}3589\\-0{,}0376&0{,}0564\end{bmatrix}\end{gathered}"></div><p><span class="math-inline" data-tex="dW_q"></span> матрицасының екінші жолы нөл: градиенті нөл емес жалғыз сұраныс CLS-тікі, ал <span class="math-inline" data-tex="x_1=(1;\,0)"></span> векторының екінші координатасы нөл. <span class="math-inline" data-tex="dW_k"></span> және <span class="math-inline" data-tex="dW_v"></span> барлық токеннен үлес алады.</p></div>
</div>
</div>
<p class="stage-hint"><span class="math-inline" data-tex="dO,\ dA,\ dS"></span> және <span class="math-inline" data-tex="dQ"></span> матрицаларында нөл жолдардың болу себебі: loss тек CLS шығысын көреді.</p>
<div class="callout-red">
<strong>Softmax градиентті өшіріп тастауы мүмкін.</strong> <span class="math-inline" data-tex="dA"></span> элементтерінің модулі 0,73-ке жетеді, ал <span class="math-inline" data-tex="dS"></span> элементтерінікі небәрі 0,20-ға дейін: softmax якобианы салмаққа көбейтеді және орташаны шегереді. Егер бағалар үлкен болып, <span class="math-inline" data-tex="A"></span> жолы one-hot дерлік болса, бұл көбейткіштер нөлге жақын, сондықтан сұраныстар мен кілттер үйренуін тоқтатады. Бағаларды <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлетініміз сондықтан: масштабтаусыз <span class="math-inline" data-tex="d_k"></span> үлкен болғанда скаляр көбейтінділер тым үлкен болады, softmax қанығады да, <span class="math-inline" data-tex="Q"></span> мен <span class="math-inline" data-tex="K"></span> градиенті жойылады.
</div>
<hr/>

<h2 id="attention-part-15">16-бөлім. Градиентті тексеру және оқыту қадамы</h2>
<p>
  Аналитикалық градиентті сандық градиентпен салыстыру оңай: бір параметрді екі жаққа кішкентай <span class="math-inline" data-tex="\varepsilon"></span> мәніне жылжытып, loss айырмасын <span class="math-inline" data-tex="2\varepsilon"></span> мәніне бөлеміз. Оныншы таңбаға дейін сәйкес келсе, қорытып шығаруда қате жоқ.
</p>
<div class="worked-example">
<div class="worked-label">Орталық айырмалармен тексеру · ε = 10⁻⁶</div>
<div class="worked-grid">
<div class="worked-cell">
<span>dW_q және dW_k бойынша ең үлкен айырма</span>
<div class="math-display worked-math" data-tex="\max|dW-dW_{\text{сан}}|\approx1{,}4\cdot10^{-10}"></div>
</div>
<div class="worked-cell">
<span>dW_o және dc бойынша</span>
<div class="math-display worked-math" data-tex="\max|d\theta-d\theta_{\text{сан}}|\approx2{,}7\cdot10^{-11}"></div>
</div>
<div class="worked-cell worked-result">
<span>dW_v бойынша</span>
<div class="math-display worked-math" data-tex="\max|dW_v-dW_{v,\text{сан}}|\approx5{,}1\cdot10^{-11}"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="10^{-10}"></span> шамасындағы айырмалар дөңгелектеу шуынан туады. Softmax якобианы, <span class="math-inline" data-tex="dA"></span> мен <span class="math-inline" data-tex="dV"></span> тармақталуы және <span class="math-inline" data-tex="Q"></span> мен <span class="math-inline" data-tex="K"></span> арасындағы алмасу дұрыс жазылған.</p>
</div>
<p>
  Градиенттік түсудің бір қадамы қалды. Әр параметрден <span class="math-inline" data-tex="\eta\cdot\text{градиент}"></span> көбейтіндісін шегеріп, сол объектіде loss мәнін қайта есептейміз.
</p>
<div class="math-display" data-tex="W_q\leftarrow W_q-\eta\,dW_q,\quad W_k\leftarrow W_k-\eta\,dW_k,\quad W_v\leftarrow W_v-\eta\,dW_v,\quad W_o\leftarrow W_o-\eta\,dW_o,\quad c\leftarrow c-\eta\,dc"></div>
<div class="worked-example">
<div class="worked-label">Бір қадам · η = 0,5</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Қадамға дейінгі loss</span>
<div class="math-display worked-math" data-tex="L = 0{,}4548"></div>
</div>
<div class="worked-cell worked-result">
<span>Қадамнан кейінгі loss</span>
<div class="math-display worked-math" data-tex="L = 0{,}1776"></div>
</div>
</div>
<p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> дұрыс градиентпен жасалған бір қадам сол объектідегі қатені 2,6 есе азайтты, позитивтің ықтималдығы өсті.</p>
</div>
<h3>W<sub>q</sub> үшін бір қадам қандай болады</h3>
<p>
  Әр салмақтан оның градиентінің оқыту жылдамдығына көбейтіндісін шегереміз. Төменде сұраныстар матрицасы <span class="math-inline" data-tex="W_q"></span> үшін дәл осы операция сандармен көрсетілген; екінші қадамда екінші жол белгіленген: ондағы градиент нөл, салмақтар өзгермейді.
</p>
<div aria-label="Сұраныстар матрицасы үшін градиенттік түсудің бір қадамы" class="stage numeric-stage" id="stageGD" tabindex="0">
<div class="stage-figure">
<svg aria-label="Сұраныстар матрицасы үшін градиенттік түсудің бір қадамы" class="rnn-svg" id="gd-svg" role="img" viewbox="0 0 960 400">
<style>#gd-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="gd-arrow2" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"></path></marker></defs><foreignObject x="30" y="6.16" width="433" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:700"><span>Градиенттік түсу қадамы: <span data-tex="W_q \leftarrow W_q - \eta\, dW_q"></span></span></div></foreignObject>
<foreignObject x="30" y="36.82" width="704" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="\eta = 0{,}5"></span> мәніне көбейтілген градиентті шегереміз. <span data-tex="W_q"></span> көрсетілген; қалған параметрлер де осылай жаңарады.</span></div></foreignObject>
<g data-key="gd-base"><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="190" y="120"></rect><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="254" y="120"></rect><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="190" y="160"></rect><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="254" y="160"></rect><path d="M 189 115 L 183 115 L 183 205 L 189 205" fill="none" stroke="#C29E08" stroke-width="1.8"></path><path d="M 319 115 L 325 115 L 325 205 L 319 205" fill="none" stroke="#C29E08" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="222.0" y="144.1">1,00</text><text fill="#111" font-size="12" text-anchor="middle" x="286.0" y="144.1">0,50</text><text fill="#111" font-size="12" text-anchor="middle" x="222.0" y="184.1">−0,50</text><text fill="#111" font-size="12" text-anchor="middle" x="286.0" y="184.1">1,00</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="254.0" y="106">2 × 2</text><foreignObject x="203" y="201.46" width="102" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="W_q"></span> (бұрын)</span></div></foreignObject><text fill="#5E5850" font-size="13" text-anchor="end" x="178" y="145">1-коорд.</text><text fill="#5E5850" font-size="13" text-anchor="end" x="178" y="185">2-коорд.</text><foreignObject x="307" y="138.52" width="114" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="-\,0{,}5\,\times"></div></foreignObject><rect fill="rgb(255,205,205)" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="410" y="120"></rect><rect fill="rgb(255,182,182)" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="474" y="120"></rect><rect fill="#F4F3EF" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="410" y="160"></rect><rect fill="#F4F3EF" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="474" y="160"></rect><path d="M 409 115 L 403 115 L 403 205 L 409 205" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 539 115 L 545 115 L 545 205 L 539 205" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="442.0" y="144.1">0,160</text><text fill="#111" font-size="12" text-anchor="middle" x="506.0" y="144.1">−0,253</text><text fill="#111" font-size="12" text-anchor="middle" x="442.0" y="184.1">0,000</text><text fill="#111" font-size="12" text-anchor="middle" x="506.0" y="184.1">0,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="474.0" y="106">2 × 2</text><foreignObject x="446" y="201.46" width="56" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_q"></div></foreignObject><text fill="#111" font-size="20" text-anchor="middle" x="589.0" y="165">=</text><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="640" y="120"></rect><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="704" y="120"></rect><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="640" y="160"></rect><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="704" y="160"></rect><path d="M 639 115 L 633 115 L 633 205 L 639 205" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 769 115 L 775 115 L 775 205 L 769 205" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="144.1">0,920</text><text fill="#111" font-size="12" text-anchor="middle" x="736.0" y="144.1">0,627</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="184.1">−0,500</text><text fill="#111" font-size="12" text-anchor="middle" x="736.0" y="184.1">1,000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="704.0" y="106">2 × 2</text><foreignObject x="649" y="201.46" width="110" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="W_q"></span> (кейін)</span></div></foreignObject><text fill="#5E5850" font-size="13" text-anchor="start" x="782" y="145">1-коорд.</text><text fill="#5E5850" font-size="13" text-anchor="start" x="782" y="185">2-коорд.</text><rect class="formula-bg" height="90" rx="12" width="360" x="60" y="280"></rect><text class="v-small" text-anchor="middle" x="240" y="312">Қадамға дейінгі loss</text><foreignObject x="170.5" y="312.8" width="139" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#C30B0A;font-weight:400" data-tex="L = 0{,}4548"></div></foreignObject><path class="edge-green" d="M430 325 L470 325" marker-end="url(#gd-arrow2)"></path><rect class="formula-bg" height="90" rx="12" width="360" x="500" y="280"></rect><text class="v-small" text-anchor="middle" x="680" y="312">Қадамнан кейінгі loss (сол объект)</text><foreignObject x="610.5" y="312.8" width="139" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#73B222;font-weight:400" data-tex="L = 0{,}1776"></div></foreignObject></g>
<g data-key="gd-hl" data-only="1"><rect fill="#D83BB9" fill-opacity="0.3" height="40" stroke="#D83BB9" stroke-width="2.2" width="128" x="190" y="160"></rect><rect fill="#D83BB9" fill-opacity="0.3" height="40" stroke="#D83BB9" stroke-width="2.2" width="128" x="410" y="160"></rect><rect fill="#D83BB9" fill-opacity="0.3" height="40" stroke="#D83BB9" stroke-width="2.2" width="128" x="640" y="160"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Артқа</button><button data-nav="next" type="button">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="gd-base" data-on="gd-base"><div class="step-kicker">1-қадам · бүкіл матрица</div><h4><span class="math-inline" data-tex="W_q \leftarrow W_q - \eta\, dW_q"></span></h4><p>Төрт ұяшықтың әрқайсысы тәуелсіз жаңарады: ескі салмақтан градиенттің <span class="math-inline" data-tex="\eta=0{,}5"></span> бөлігі шегеріледі. Сол объектідегі loss 0,4548-ден 0,1776-ға түседі.</p></div>
<div class="step-panel" data-focus="gd-hl" data-on="gd-base gd-hl"><div class="step-kicker">2-қадам · бір жол</div><h4>Екінші жол өзгерген жоқ</h4><p><span class="math-inline" data-tex="-0{,}5-0{,}5\cdot0=-0{,}5"></span> және <span class="math-inline" data-tex="1-0{,}5\cdot0=1"></span>. <span class="math-inline" data-tex="W_q"></span> матрицасының m жолы токеннің m координатасына көбейтіледі, ал сұранысының градиенті нөл емес жалғыз токеннің, CLS-тің, екінші координатасы нөл.</p></div>
</div>
</div>
<p class="stage-hint"><span class="math-inline" data-tex="W_k,\ W_v,\ W_o"></span> және <span class="math-inline" data-tex="c"></span> дәл осылай жаңарады: олардың градиентіне көбейтілген <span class="math-inline" data-tex="\eta"></span> шегеріледі.</p>
<div class="callout">
<strong>Градиент дұрыс, қадам жұмыс істейді.</strong> Сөйлемді loss-қа дейін алға өткіздік, туындыны зейін softmax-ы арқылы әр проекцияға дейін кері қайтардық, оны сандық туындымен салыстырдық және оқыту қадамын жасадық. Бұл self-attention-нің бір басын оқытудың толық циклі. Трансформерде мұндай бастар ондап, ал токендер мыңдап саналады.
</div>
<hr/>

<h2 id="attention-part-16">17-бөлім. 1-нұсқа: numpy және функциялар</h2>
<p>Енді сол есепті кодпен жазамыз. Бірінші нұсқа екі функциядан тұрады: тура өту шығысты және кэшті қайтарады, кері өту шығыс бойынша градиент пен кэшті алып, кіріс пен салмақтар бойынша градиенттерді қайтарады. Кэште дәл 13-бөлімдегі кесте жатыр. Кері өтудің әр жолы 14-бөлімдегі бір формулаға сәйкес келеді, реті де сол.</p>

```python
import numpy as np

def softmax(S):
    E = np.exp(S - S.max(axis=-1, keepdims=True))   # жолдың максимумын шегереміз
    return E / E.sum(axis=-1, keepdims=True)

def attention_forward(X, Wq, Wk, Wv):
    Q, K, V = X @ Wq, X @ Wk, X @ Wv                # әрқайсысы [T, d_k]
    S = Q @ K.T / np.sqrt(Q.shape[-1])              # [T, T] бағалар
    A = softmax(S)                                  # [T, T] әр жолдың қосындысы 1
    O = A @ V                                       # [T, d_v] мәндердің қоспасы
    cache = (X, Q, K, V, A)
    return O, cache

def attention_backward(dO, cache, Wq, Wk, Wv):
    X, Q, K, V, A = cache
    dA = dO @ V.T                                   # салмақтар арқылы өтетін тармақ
    dV = A.T @ dO                                   # мәндер тармағы, softmax-ты айналып өтеді
    dS = A * (dA - (A * dA).sum(axis=-1, keepdims=True))   # жол бойынша softmax якобианы
    dQ = dS @ K / np.sqrt(Q.shape[-1])
    dK = dS.T @ Q / np.sqrt(Q.shape[-1])
    dWq, dWk, dWv = X.T @ dQ, X.T @ dK, X.T @ dV
    dX = dQ @ Wq.T + dK @ Wk.T + dV @ Wv.T
    return dX, dWq, dWk, dWv

def loss_and_grads(X, y, Wq, Wk, Wv, Wo, c):
    O, cache = attention_forward(X, Wq, Wk, Wv)
    z = O[0] @ Wo + c                               # тек <CLS> шығысын аламыз
    p = softmax(z)
    L = -np.log(p[y])
    dz = p.copy(); dz[y] -= 1                       # p − y
    dWo, dc = np.outer(O[0], dz), dz
    dO = np.zeros_like(O); dO[0] = dz @ Wo.T        # қалған жолдарды loss көрмейді
    dX, dWq, dWk, dWv = attention_backward(dO, cache, Wq, Wk, Wv)
    return L, cache[-1], dict(Wq=dWq, Wk=dWk, Wv=dWv, Wo=dWo, c=dc)

X  = np.array([[1., 0.], [0., 1.], [1., -1.]])      # <CLS>, фильм, жақсы
y  = 1                                              # «позитив» класы
W  = dict(Wq=np.array([[1., .5], [-.5, 1.]]),
          Wk=np.array([[.5, 1.], [1., -.5]]),
          Wv=np.array([[1., 0.], [.5, 1.]]),
          Wo=np.array([[-.5, .5], [1., -.5]]),
          c =np.zeros(2))

L, A, G = loss_and_grads(X, y, **W)
np.set_printoptions(precision=4, suppress=True)
print("L =", round(L, 4))                         # 0.4548
print("A =\n", A)                                  # <CLS> жолы: 0.4121 0.3454 0.2425
print("dWq =\n", G["Wq"])                         # [[0.16 -0.2531] [0. 0.]]

# орталық айырмалармен тексеру
eps, worst = 1e-6, 0.0
for name, P in W.items():
    for idx in np.ndindex(P.shape):
        old = P[idx]
        P[idx] = old + eps; Lp = loss_and_grads(X, y, **W)[0]
        P[idx] = old - eps; Lm = loss_and_grads(X, y, **W)[0]
        P[idx] = old
        worst = max(worst, abs((Lp - Lm) / (2 * eps) - G[name][idx]))
print(f"ең үлкен айырма: {worst:.1e}")         # 1.4e-10
```

<div class="callout-blue"><strong>Мұны қалай оқу керек.</strong> Шығын мен <code>A</code> жолы 12-бөлімнің сандарымен, <code>dWq</code> 15-бөліммен сәйкес келді: екінші жол нөл, өйткені градиенті нөл емес жалғыз сұраныс ⟨CLS⟩ токенінікі, ал оның эмбеддингінің екінші координатасы нөл. Барлық 18 параметр бойынша тексеру 1,4·10⁻¹⁰ берді.</div>
<div class="callout"><strong>Бөлімнің негізгі ойы:</strong> зейіннің forward-ы numpy-да төрт жол, backward-ы жеті жол алады; backward үшін тек Q, K, V, A және X керек, оларды forward кэшке сақтайды.</div>

<hr/>

<h2 id="attention-part-17">18-бөлім. 2-нұсқа: numpy және кластар</h2>
<p>Қабаттар көбейгенде функциялар ыңғайсыз болады: әр кэш пен әр градиентті қолмен тасымалдауға тура келеді. Сондықтан кітапханалар ортақ келісімі бар модульдерден құралған: <code>forward</code> керегін өзі есте сақтайды, <code>backward</code> кірісіне <span class="math-inline" data-tex="\partial L/\partial\text{шығыс}"></span> алып, өз параметрлерінің градиенттерін <code>+=</code> арқылы жинайды да, <span class="math-inline" data-tex="\partial L/\partial\text{кіріс}"></span> қайтарады. Төменде жеті класс бар: <code>Module</code>, <code>Linear</code>, <code>Softmax</code>, <code>SelfAttention</code>, <code>CrossEntropyLoss</code>, <code>CLSClassifier</code> және <code>SGD</code>. Зейін <code>[B, T, d]</code> батчымен жұмыс істейді және себептік масканы қолдайды.</p>
<table class="shape-table"><thead><tr><th>Модуль</th><th>forward</th><th>backward</th><th>Нені есте сақтайды</th></tr></thead><tbody>
<tr><td><code>Linear</code></td><td><code>X @ W (+ b)</code></td><td><code>dW += Xᵀ·dY</code>, <code>dY·Wᵀ</code> қайтару</td><td><code>X</code></td></tr>
<tr><td><code>Softmax</code></td><td>соңғы ось бойынша</td><td><code>A ⊙ (dA − Σ A⊙dA)</code></td><td><code>A</code></td></tr>
<tr><td><code>SelfAttention</code></td><td>үш <code>Linear</code>, <code>S</code>, маска, <code>A @ V</code></td><td><code>dA</code> және <code>dV</code> тармақталуы, <code>dQ</code>/<code>dK</code> алмасуы, үш <code>dX</code> қосындысы</td><td><code>Q, K, V, A</code></td></tr>
<tr><td><code>CrossEntropyLoss</code></td><td><code>−log p_y</code> орташасы</td><td><code>(p − y)/B</code></td><td><code>p, y</code></td></tr>
</tbody></table>

```python
import numpy as np

class Module:
    """Келісім: forward керегін есте сақтайды, backward dL/dшығыс алады,
    параметр градиенттерін жинайды (+=) және dL/dкіріс қайтарады."""
    def __init__(self):
        self.params, self.grads = {}, {}
    def zero_grad(self):
        for g in self.grads.values():
            g[...] = 0.0
    def modules(self):
        return [self]

class Linear(Module):
    def __init__(self, W, b=None):
        super().__init__()
        self.params["W"] = np.array(W, float)
        self.grads["W"] = np.zeros_like(self.params["W"])
        if b is not None:
            self.params["b"] = np.array(b, float)
            self.grads["b"] = np.zeros_like(self.params["b"])
    def forward(self, X):                           # X: [..., d_in]
        self.X = X
        out = X @ self.params["W"]
        return out + self.params["b"] if "b" in self.params else out
    def backward(self, dY):                         # dY: [..., d_out]
        X2, dY2 = self.X.reshape(-1, self.X.shape[-1]), dY.reshape(-1, dY.shape[-1])
        self.grads["W"] += X2.T @ dY2               # батч пен токендер бойынша қосынды
        if "b" in self.params:
            self.grads["b"] += dY2.sum(axis=0)
        return dY @ self.params["W"].T

class Softmax(Module):
    def forward(self, S):
        E = np.exp(S - S.max(axis=-1, keepdims=True))
        self.A = E / E.sum(axis=-1, keepdims=True)
        return self.A
    def backward(self, dA):
        A = self.A
        return A * (dA - (A * dA).sum(axis=-1, keepdims=True))

class SelfAttention(Module):
    def __init__(self, Wq, Wk, Wv, causal=False):
        super().__init__()
        self.q, self.k, self.v = Linear(Wq), Linear(Wk), Linear(Wv)
        self.softmax, self.causal = Softmax(), causal
    def modules(self):
        return [self.q, self.k, self.v]
    def forward(self, X):                           # X: [B, T, d]
        self.Q, self.K, self.V = self.q.forward(X), self.k.forward(X), self.v.forward(X)
        self.scale = 1.0 / np.sqrt(self.Q.shape[-1])
        S = self.Q @ self.K.swapaxes(-1, -2) * self.scale      # [B, T, T]
        if self.causal:
            T = S.shape[-1]
            S = np.where(np.triu(np.ones((T, T), bool), 1), -np.inf, S)
        self.A = self.softmax.forward(S)
        return self.A @ self.V                      # [B, T, d_v]
    def backward(self, dO):
        dA = dO @ self.V.swapaxes(-1, -2)
        dV = self.A.swapaxes(-1, -2) @ dO
        dS = self.softmax.backward(dA)              # маска астында A=0 → dS=0
        dQ = dS @ self.K * self.scale
        dK = dS.swapaxes(-1, -2) @ self.Q * self.scale
        return self.q.backward(dQ) + self.k.backward(dK) + self.v.backward(dV)

class CrossEntropyLoss:
    def forward(self, z, y):                        # z: [B, C], y: [B]
        E = np.exp(z - z.max(axis=-1, keepdims=True))
        self.p, self.y = E / E.sum(axis=-1, keepdims=True), y
        return -np.log(self.p[np.arange(len(y)), y]).mean()
    def backward(self):
        d = self.p.copy()
        d[np.arange(len(self.y)), self.y] -= 1
        return d / len(self.y)                      # (p − y) / B

class CLSClassifier(Module):
    def __init__(self, attn, head):
        super().__init__()
        self.attn, self.head = attn, head
    def modules(self):
        return self.attn.modules() + self.head.modules()
    def forward(self, X):
        self.O = self.attn.forward(X)               # [B, T, d_v]
        return self.head.forward(self.O[:, 0])      # тек <CLS>: [B, C]
    def backward(self, dz):
        dO = np.zeros_like(self.O)
        dO[:, 0] = self.head.backward(dz)
        return self.attn.backward(dO)

class SGD:
    def __init__(self, model, lr):
        self.model, self.lr = model, lr
    def step(self):
        for m in self.model.modules():
            for k in m.params:
                m.params[k] -= self.lr * m.grads[k]
    def zero_grad(self):
        for m in self.model.modules():
            m.zero_grad()

# ---------------- өз мысалымызда іске қосу ----------------
X = np.array([[[1., 0.], [0., 1.], [1., -1.]]])       # [B=1, T=3, d=2]
y = np.array([1])
model = CLSClassifier(
    SelfAttention(Wq=[[1, .5], [-.5, 1]], Wk=[[.5, 1], [1, -.5]], Wv=[[1, 0], [.5, 1]]),
    Linear(W=[[-.5, .5], [1, -.5]], b=[0, 0]))
loss_fn, opt = CrossEntropyLoss(), SGD(model, lr=0.5)

def loss_at():
    return loss_fn.forward(model.forward(X), y)

opt.zero_grad()
L = loss_at()
dX = model.backward(loss_fn.backward())
print("пішіндер:", "X", X.shape, "Q", model.attn.Q.shape, "A", model.attn.A.shape, "z", model.head.forward(model.O[:, 0]).shape)
# пішіндер: X (1, 3, 2) Q (1, 3, 2) A (1, 3, 3) z (1, 2)
print(f"L = {L:.4f}")                                   # 0.4548
np.set_printoptions(precision=4, suppress=True)
print("dWk =\n", model.attn.k.grads["W"])               # [[-0.1385 -0.0692] [0.2292 0.1146]]
print("dX  =\n", dX[0])                                 # [[-0.1649 -0.2183] [0.0123 0.2301] [-0.1794 0.0206]]

eps, worst = 1e-6, 0.0
for m in model.modules():
    for k, P in m.params.items():
        for idx in np.ndindex(P.shape):
            old = P[idx]
            P[idx] = old + eps; Lp = loss_at()
            P[idx] = old - eps; Lm = loss_at()
            P[idx] = old
            worst = max(worst, abs((Lp - Lm) / (2 * eps) - m.grads[k][idx]))
print(f"параметрлерді тексеру: {worst:.1e}")             # 1.4e-10

opt.step()
print(f"η=0,5 қадамынан кейінгі L: {loss_at():.4f}")         # 0.1776

# себептік маскасы бар сол желі: <CLS> тек өзін көреді
causal = CLSClassifier(
    SelfAttention(Wq=[[1, .5], [-.5, 1]], Wk=[[.5, 1], [1, -.5]], Wv=[[1, 0], [.5, 1]], causal=True),
    Linear(W=[[-.5, .5], [1, -.5]], b=[0, 0]))
Lc = loss_fn.forward(causal.forward(X), y)
print("маскамен: A ішіндегі <CLS> жолы =", causal.attn.A[0, 0].round(4), f" L = {Lc:.4f}")
# маскамен: A ішіндегі <CLS> жолы = [1. 0. 0.]  L = 0.3133
```

<div class="callout-red"><strong>Мұндай кластар әдетте үш жерде бұзылады.</strong> Біріншісі: <code>Linear.backward</code> ішінде <code>+=</code> орнына <code>=</code> жазу. <code>q</code>, <code>k</code>, <code>v</code> проекциялары градиентті бір рет алады, бірақ модуль екі рет шақырылса (ортақ салмақтар), екінші шақыру біріншісін өшіріп жібереді. Екіншісі: ұмытылған <code>zero_grad</code>, онсыз градиенттер қадамдар арасында жинала береді. Үшіншісі: маска. <code>S</code> ішіне нөл емес, <code>−∞</code> қойылады; сонда маска астындағы <code>A</code> дәл 0 болады, ал softmax формуласының өзі бұл ұяшықтарда нөлдік <code>dS</code> береді, backward кезінде ештеңені бөлек маскалаудың қажеті жоқ.</div>
<p>Соңғы жол күтпеген жанама әсерді көрсетеді. Себептік маскамен ⟨CLS⟩ тек өзін көреді, оның шығысы <span class="math-inline" data-tex="v_1=(1;\ 0)"></span>, ал осы оқытылмаған салмақтарда шығын тіпті аз: 0,3133, маскасыз 0,4548 болған. Бұл масканың пайдасына дәлел емес: ⟨CLS⟩ токенінің өз мәні кездейсоқ «позитив» жағын көрсетіп тұр. Мұндай маскамен ⟨CLS⟩ сөйлемнің бірде-бір сөзін көрмейді, сондықтан бірінші токен бойынша классификаторға маска қойылмайды: ол токен келесілерді көрмеуі тиіс декодерге керек.</p>
<div class="callout"><strong>Бөлімнің негізгі ойы:</strong> forward/backward келісімі және градиенттерді жинауы бар модуль 13–14-бөлімдердегі қорытып шығаруды қайта қолданылатын блокқа айналдырады; кластар сан жағынан сол 0,4548, 1,4·10⁻¹⁰ және 0,1776 мәндерін береді.</div>

<hr/>

<h2 id="attention-part-18">19-бөлім. 3-нұсқа: PyTorch</h2>
<p>PyTorch-та backward жазудың қажеті жоқ: autograd forward кезінде граф құрады және оны өзі кері өтеді. Тек тура өту қалады, ол дәл 9-бөлімнің формуласы. Numpy-мен дәлдік жоғалтпай салыстыру үшін <code>float64</code> түрінде есептейміз; салмақтарды сол күйінде көшіреміз.</p>

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.set_default_dtype(torch.float64)          # float64, numpy-мен 1e-12 дейін салыстыру үшін

class SelfAttention(nn.Module):
    def __init__(self, d, d_k, causal=False):
        super().__init__()
        self.q = nn.Linear(d, d_k, bias=False)
        self.k = nn.Linear(d, d_k, bias=False)
        self.v = nn.Linear(d, d_k, bias=False)
        self.causal = causal

    def forward(self, X):                       # X: [B, T, d]
        Q, K, V = self.q(X), self.k(X), self.v(X)
        S = Q @ K.transpose(-2, -1) / Q.shape[-1] ** 0.5
        if self.causal:
            T = S.shape[-1]
            S = S.masked_fill(torch.triu(torch.ones(T, T, dtype=torch.bool), 1), float("-inf"))
        self.A = S.softmax(dim=-1)
        return self.A @ V

class CLSClassifier(nn.Module):
    def __init__(self, d=2, d_k=2, n_classes=2):
        super().__init__()
        self.attn = SelfAttention(d, d_k)
        self.head = nn.Linear(d_k, n_classes)

    def forward(self, X):
        return self.head(self.attn(X)[:, 0])    # тек <CLS> шығысы

model = CLSClassifier()
with torch.no_grad():                            # nn.Linear W-ны [out, in] түрінде сақтайды, .T содан
    model.attn.q.weight.copy_(torch.tensor([[1, .5], [-.5, 1]]).T)
    model.attn.k.weight.copy_(torch.tensor([[.5, 1], [1, -.5]]).T)
    model.attn.v.weight.copy_(torch.tensor([[1, 0], [.5, 1]]).T)
    model.head.weight.copy_(torch.tensor([[-.5, .5], [1, -.5]]).T)
    model.head.bias.zero_()

X = torch.tensor([[[1., 0.], [0., 1.], [1., -1.]]], requires_grad=True)
y = torch.tensor([1])

loss = F.cross_entropy(model(X), y)
loss.backward()                                  # 13–14-бөлімдердегі бүкіл backward бір жолмен

print(f"L = {loss.item():.4f}")                  # 0.4548
print(model.attn.A[0, 0].detach())               # <CLS> жолы: 0.4121 0.3454 0.2425
print(model.attn.k.weight.grad.T)                # dW_k: [[-0.1385 -0.0692] [0.2292 0.1146]]
print(X.grad[0])                                 # dX:   [[-0.1649 -0.2183] [0.0123 0.2301] [-0.1794 0.0206]]

# кірістірілген функция да дәл соны есептейді
Q, K, V = model.attn.q(X), model.attn.k(X), model.attn.v(X)
Z_ref = F.scaled_dot_product_attention(Q, K, V)
print((Z_ref - model.attn(X)).abs().max().item())   # шамамен 1e-16

# және орталық айырмалармен автоматты тексеру
f = lambda X: F.cross_entropy(model(X), y)
print(torch.autograd.gradcheck(f, (X,)))            # True
```

<div class="callout-red"><strong>Басты тұзақ: салмақтардың пішіні.</strong> <code>nn.Linear(d_in, d_out)</code> <code>weight</code> матрицасын <code>[d_out, d_in]</code> пішінінде сақтайды және <code>X @ weight.T</code> есептейді. Сондықтан мақаладағы матрицалар <code>.T</code> арқылы көшіріледі, ал <code>weight.grad</code> градиенті де біздің <code>dW</code> матрицасына қатысты транспонирленген. Квадрат 2 × 2 матрицаларда бұл қате ерекше жағдай (exception) шығармайды, үнсіз басқа сандар береді.</div>
<p>Кірістірілген <code>F.scaled_dot_product_attention</code> біздің <code>softmax(QKᵀ/√d_k)V</code> жолымыз істейтінді істейді, бірақ жылдамырақ: GPU-да ол <span class="math-inline" data-tex="A"></span> матрицасын толық сақтамай, backward кезінде қайта есептейді (13-бөлімдегі тәсіл). Көп басты нұсқасы <code>nn.MultiheadAttention</code> деп аталады: ішінде сол проекциялар, бастар осі және <span class="math-inline" data-tex="W_O"></span> бар.</p>
<div class="callout"><strong>Бөлімнің негізгі ойы:</strong> PyTorch-та тек forward жазылады, backward-ты autograd береді; қолмен іске асыру оның нақты нені есептейтінін түсіну және онымен салыстырып тексеру үшін керек.</div>

<hr/>

<h2 id="attention-part-19">20-бөлім. Жатқа қалпына келтіре алу керек</h2>
<ol class="end-list">
<li>RNN негізіндегі seq2seq ұзындығы тұрақты бір векторға тіреледі: бүкіл сөйлем <span class="math-inline" data-tex="h_T"></span> арқылы өтуі керек.</li>
<li>Зейін декодердің әр қадамында өз контексін құрады: бағалар → softmax → <span class="math-inline" data-tex="c_t=\sum_i a_{ti}h_i"></span>. Салмақтар жолдары бірге ешкім белгілемеген сәйкестендіру матрицасын құрайды.</li>
<li>Зейін салмақтары параллель есептеледі; модельді тізбекті ететін тек рекурренттілік. Өзіндік зейін оны алып тастайды: сұраныстар да, кілттер де бір сөйлемнің сөздері.</li>
<li>Зейін жұмсақ іздеу сияқты жұмыс істейді: сұраныс барлық кілтпен салыстырылады, softmax үлестерді береді, шығыс мәндердің қоспасына тең.</li>
<li><span class="math-inline" data-tex="Q=XW_q,\ K=XW_k,\ V=XW_v"></span>: бір эмбеддингтің үш сызықтық проекциясы, әдетте <span class="math-inline" data-tex="d_k&lt;d"></span>.</li>
<li><span class="math-inline" data-tex="O=\operatorname{softmax}(QK^{\top}/\sqrt{d_k})\,V"></span>: бір жол бір токенге сәйкес келеді, екі матрицалық көбейту барлық токенді өңдейді.</li>
<li><span class="math-inline" data-tex="\sqrt{d_k}"></span> болмаса, бағалардың шашырауы √d<sub>k</sub> сияқты өседі, softmax қанығады да, Q мен K градиенті өшеді.</li>
<li>Бастар: өлшемі d/h болатын h проекция, біріктіру және <span class="math-inline" data-tex="W_O"></span>; параметрлер саны бұрынғыша <span class="math-inline" data-tex="4d^2"></span>.</li>
<li>Backward: <span class="math-inline" data-tex="dA=dO\,V^{\top},\ dV=A^{\top}dO,\ dS=A\odot(dA-\textstyle\sum A\odot dA),\ dQ=dS\,K/\sqrt{d_k},\ dK=dS^{\top}Q/\sqrt{d_k}"></span>.</li>
<li>Градиент тек өз токенінің сұранысына, ал кілттер мен мәндерде сол токен қараған барлық токенге жетеді; forward өлшемі T × T болатын A матрицасын сақтауы керек.</li>
</ol>
<p>Есте ұстайтын басты көрініс: салмақтар жолы forward кезінде барлық сөздің мәндерін араластырады, ал backward кезінде оларға градиент таратады. Маскалар, бастар, энкодер мен декодердің кросс-зейіні сол жолды қайталап, шектеп қолданады.</p>
