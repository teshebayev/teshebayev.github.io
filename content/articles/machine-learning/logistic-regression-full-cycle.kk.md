<style>
    .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .lr-live-stage { border: 1px solid #E0DDD3; border-radius: 16px; padding: 20px 22px; margin: 26px 0; background: #FFFFFF; }
  .lr-live-head strong { font-size: 17px; }
  .lr-live-head p { margin: 6px 0 0; font-size: 14px; color: #5E5850; }
  .lr-live-grid { display: grid; grid-template-columns: minmax(0, 1.6fr) minmax(210px, 1fr); gap: 22px; margin-top: 16px; align-items: start; }
  .lr-live-figure { overflow-x: auto; }
  .lr-live-figure svg, .stage-figure #lineFitSvg { width: 100%; display: block; }
  .lr-controls { display: flex; flex-direction: column; gap: 14px; }
  .lr-control label { display: flex; justify-content: space-between; font-size: 13px; color: #5E5850; margin-bottom: 6px; }
  .lr-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: #111111; }
  .lr-control input[type=range] { width: 100%; accent-color: #3576C0; }
  .lr-live-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .lr-metric { border: 1px solid #E0DDD3; border-radius: 10px; padding: 8px 10px; }
  .lr-metric span { display: block; font-size: 12px; color: #5E5850; }
  .lr-metric strong { font-size: 17px; font-variant-numeric: tabular-nums; }
  .lr-live-formula { border: 1px solid #E0DDD3; border-radius: 10px; padding: 10px; text-align: center;
                     font-size: 15px; }
  .lr-live-note { font-size: 13px; color: #5E5850; margin-top: 4px; }
  @media (max-width: 820px) { .lr-live-grid { grid-template-columns: 1fr; } }
</style>



<p class="lead">
  Логистикалық регрессия сызықтық регрессияға бір функция қосқаннан шығады. Оқыту циклін толық талдаймыз: сигмоида қай жерде пайда болады, оның туындысы формулалардан неге жоғалады және соңында градиент неге сызықтық модельдікінен де қарапайым болып шығады.
</p>

<p>
  Мақала өз алдына толық: барлық формула туындының анықтамасы мен тізбектік ережеден осы жерде қорытылады, ешқайсысы дайын күйінде алынбайды. Математикадан тек күрделі функцияның туындысы мен матрицаларды көбейту керек. Қалғанының бәрі арифметика, ол толық көрсетілген: әр санның қандай қосылғыштардан шыққаны да жазылған.
</p>

<p>
  Реті мынадай. Алдымен есеп пен жазықтықтағы деректер, сосын жүгірткілермен қозғап көруге болатын сигмоида. Одан кейін бір нейрон түріндегі модель және сол модельдің матрицалық жазылуы. Содан соң тура өту пішіндермен және сандармен, ал кері өту графта, матрицаларда және сандармен. Соңында түсу қадамы, NumPy мен PyTorch-тағы толық цикл коды және барлық модельге ортақ оқыту анатомиясы.
</p>

<div class="semantic-key">
  <span>деректер: белгілер мен белгілемелер</span> <span>параметрлер мен амалдар</span> <span>модель есептеп шығарғаны</span> <span>қате мен градиенттер</span>
</div>

<div class="callout-blue">
  <strong>Сызбаларда тағы бір ереже бар:</strong> қою бояумен үйретілетіні (салмақтар мен ығысу), ашық бояумен әр өтуде қайта есептеліп, кейін керек болмайтыны белгіленген. Осы екі топты алғашқы үш бөлімде-ақ есте сақтаған жөн.
</div>


<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, сызбаның тек жарық бөлігіне қараңыз. Блоктардың орны қадамнан қадамға өзгермейді, тек белгіленген жері ауысады. Әр қадам сызбаның астындағы панельде түсіндірілген. Пернетақтадағы ← → пернелері көрініс фокуста тұрғанда жұмыс істейді.
</div>

---

## 1-бөлім. Алдымызда қандай есеп тұр

<p>
  Бізде студенттер тобы бар. Әрқайсысының неше сағат дайындалғаны, неше сабақ босатқаны және емтиханды тапсырған-тапсырмағаны белгілі. Осы екі сан бойынша жаңа студенттердің шансын бағалау үшін тәуелділікті үйренгіміз келеді.
</p>

<p>
  Бұл классификация есебі: санды емес, белгілемені болжау керек. Мұнда «сәл ғана қателесу» болмайды: студент не тапсырды, не тапсырмады, деректерде аралық жауап жоқ. Бірақ модель бәрібір санмен, яғни ықтималдықпен жауап береді. Оқытуға болатын есеп осылай шығады: ықтималдық үздіксіз, оны аз-аздап жылжытуға болады, демек ол бойынша туынды алуға болады.
</p>

<p>
  Деректер мынадай. Белгілер алдын ала ыңғайлы масштабқа келтірілген: дайындық сағатын ондаған сағатпен, босатқан сабақты ондаған сабақпен санаймыз.
</p>

<table class="shape-table">
  <tr><th>#</th><th>Сағат, ондықпен</th><th>Босатқан сабақ, ондықпен</th><th>Тапсырды</th></tr>
  <tr><td>1</td><td>2,0</td><td>0,5</td><td>0</td></tr>
  <tr><td>2</td><td>4,0</td><td>0,2</td><td>1</td></tr>
  <tr><td>3</td><td>3,0</td><td>1,0</td><td>0</td></tr>
  <tr><td>4</td><td>2,0</td><td>0,9</td><td>1</td></tr>
</table>

<div class="callout-blue">
  <strong>Белгілер неге онға бөлінген:</strong> сандардың шамасы жақын болуы үшін. Бастапқы бірліктерде сағат мәндері 35 шамасында, босатқан сабақ 7 шамасында, яғни белгілер бір-бірінен бес есе алшақ. Сонда оқыту жылдамдығының орнықты шегі 0,7340-тан 0,0078-ге түседі, ал <span class="math-inline" data-tex="\eta = 0{,}5"></span> қадамы 0,2709 орнына 2,8852 шығын береді.
</div>

<p>Есептің жазықтықта қалай көрінетінін қадамдап қарайық.</p>

<div class="stage" id="stageTK" tabindex="0">
  <div class="stage-figure">
<svg id="tk" viewBox="0 0 960 592" role="img" aria-label="Есептің қойылымы: студенттер, нүктелер, тұрақты, ауытқулар, log loss және ең жақсы қисық">
  <style>
    #tk { font-family: Helvetica, Arial, sans-serif; }
    #tk .lbl { font-size: 16px; fill: #111111; }
    #tk .cap { font-size: 13px; fill: #5E5850; }
    #tk .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #tk .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #tk .val { font-size: 14px; fill: #111111; }
    #tk .mm  { font-size: 12px; fill: #5E5850; }
    #tk .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="tk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="tk-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="tk-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол жақта: не болып жатыр · оң жақта: сол студенттер жазықтықта</text>
<g data-key="c1" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Есеп</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Бізде студенттер тобы бар.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">Әрқайсысы туралы белгілісі:</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">   • неше сағат дайындалған</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">   • емтиханды тапсырған ба, жоқ па</text>
<text x="68" y="294" font-size="16" fill="#111111" text-anchor="start" font-weight="700">Тәуелділікті үйренгіміз келеді:</text>
<foreignObject x="68" y="293.48" width="391" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\text{тапсыру ықтималдығы}\approx f(\text{сағат})"></div></foreignObject>
<foreignObject x="68" y="342.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#2A5E9B;font-weight:700" ><span>БЕЛГІ <span data-tex="X"></span>: кіріске беретініміз</span></div></foreignObject>
<foreignObject x="68" y="368.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#5F9420;font-weight:700" ><span>ТАРГЕТ <span data-tex="y"></span>: 0 не 1, аралығы жоқ</span></div></foreignObject>
</g>
<g data-key="c2" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Деректерге қараймыз</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Әр нүкте бір студентке сәйкес.</text>
<foreignObject x="68" y="173.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>Төменде тапсырмағандар <span data-tex="(y = 0)"></span>,</span></div></foreignObject>
<foreignObject x="68" y="199.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>жоғарыда тапсырғандар <span data-tex="(y = 1)"></span>.</span></div></foreignObject>
<text x="68" y="268" font-size="16" fill="#111111" text-anchor="start">Заңдылық көрініп тұр:</text>
<text x="68" y="294" font-size="17" fill="#2A5E9B" text-anchor="start" font-weight="700">сағат көп болса, жиірек тапсырады.</text>
<text x="68" y="338" font-size="14" fill="#5E5850" text-anchor="start">Бірақ нүктелер таза бөлінбейді: аз</text>
<text x="68" y="364" font-size="14" fill="#5E5850" text-anchor="start">дайындалып тапсырған да, керісі де бар.</text>
</g>
<g data-key="c3" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Ең қарапайым модель</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Бәріне бірдей ықтималдық, яғни</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">тапсырғандар үлесін айтсақ ше?</text>
<foreignObject x="68" y="215.48" width="872" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" ><span>кез келген студентке <span data-tex="\hat y = 0{,}50"></span></span></div></foreignObject>
<text x="68" y="286" font-size="16" fill="#111111" text-anchor="start">Бұл кезде дайындық сағаты</text>
<text x="68" y="312" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">мүлде ескерілмейді.</text>
<text x="68" y="356" font-size="14" fill="#5E5850" text-anchor="start">Нашар, бірақ салыстыруға керек.</text>
</g>
<g data-key="c4" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Модельдің ауытқулары</text>
<foreignObject x="68" y="147.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>Жауап <span data-tex="y"></span> не 0, не 1, ал модель</span></div></foreignObject>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">солардың арасындағы санды береді.</text>
<foreignObject x="68" y="217.04" width="222" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:700" data-tex="\text{ауытқу} = \hat y - y"></div></foreignObject>
<text x="68" y="286" font-size="16" fill="#111111" text-anchor="start">Қызыл кесінді: студент белгілемесінен</text>
<text x="68" y="312" font-size="16" fill="#111111" text-anchor="start">болжам сызығына дейінгі қашықтық.</text>
<text x="68" y="356" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">Кесінді ұзарған сайын модель нашар.</text>
</g>
<g data-key="c5" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Шығын функциясы: log loss</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Ауытқуларды бір санға жинаймыз. Бірақ</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">кесінді ұзындығы үшін емес, қате</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">жауапқа сенімділік үшін төлейміз:</text>
<foreignObject x="68" y="243.04" width="508" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:700" data-tex="L = \text{орташа}\,(-\ln\text{дұрыс жауап ықтималдығы})"></div></foreignObject>
<text x="68" y="312" font-size="16" fill="#111111" text-anchor="start">«0,99 ықтималдықпен тапсырады» деп</text>
<text x="68" y="338" font-size="16" fill="#111111" text-anchor="start">тапсырмағанға айту өте қымбат.</text>
<foreignObject x="68" y="340.6" width="872" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#2A5E9B;font-weight:700" ><span>Оқыту мақсаты: <span data-tex="L"></span> мәнін азайту.</span></div></foreignObject>
</g>
<g data-key="c6" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Ең жақсы қисық</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Түзу мұнда жарамайды: ол бірліктен</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">асып, нөлден төмен түсіп кетеді.</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">S тәрізді қисық таңдаймыз:</text>
<foreignObject x="68" y="241.48" width="365" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\hat y = \sigma(1{,}45\cdot\text{сағат} - 4{,}79)"></div></foreignObject>
<text x="68" y="312" font-size="16" fill="#111111" text-anchor="start">Ол әрқашан 0 мен 1 арасында жатады,</text>
<text x="68" y="338" font-size="16" fill="#111111" text-anchor="start">«иә/жоқ» емес, ықтималдық береді.</text>
<text x="68" y="364" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">Логистикалық регрессия деген осы.</text>
</g>
<g data-key="c7" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Не жетіспейді</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Қисық кей нүктелерді нашар түсіндіреді.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">Бірдей дайындалған екі студенттің</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">бірі сабаққа қатысып, бірі босатса,</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">нәтижелері әртүрлі шығады.</text>
<text x="68" y="294" font-size="16" fill="#111111" text-anchor="start" font-weight="700">Екінші белгі қосамыз: босатқан сабақ.</text>
<foreignObject x="68" y="296.6" width="872" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#9C0908;font-weight:700" ><span>тек сағат:  <span data-tex="L"></span> 0,3517 · дұрысы 85,3%</span></div></foreignObject>
<foreignObject x="68" y="322.6" width="872" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#5F9420;font-weight:700" ><span>сағат пен сабақ:  <span data-tex="L"></span> 0,2709 · 90,0%</span></div></foreignObject>
<text x="68" y="372" font-size="14" fill="#5E5850" text-anchor="start">Әрі қарай модель екі белгімен жұмыс істейді.</text>
</g>
<g data-key="c8" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Параметрлер қалай аталады</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Статистикада логистикалық регрессия</text>
<foreignObject x="68" y="173.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>коэффициенттері <span data-tex="\hat\beta_1"></span> және <span data-tex="\hat\beta_0"></span>.</span></div></foreignObject>
<text x="68" y="242" font-size="16" fill="#111111" text-anchor="start">Машиналық оқытуда жазу басқаша:</text>
<foreignObject x="68" y="243.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>салмақтар <span data-tex="w"></span> әрпімен,</span></div></foreignObject>
<foreignObject x="68" y="269.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>ал ығысу <span data-tex="b"></span> әрпімен белгіленеді.</span></div></foreignObject>
<foreignObject x="68" y="309.92" width="248" height="43.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:18px;color:#111111;font-weight:700" data-tex="\hat y = \sigma(w \cdot  x + b)"></div></foreignObject>
<foreignObject x="68" y="339.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>Әр белгінің өз салмағы бар, <span data-tex="b"></span> біреу.</span></div></foreignObject>
</g>
<g data-key="tab" data-only="1">
<text x="720" y="106" font-size="13" fill="#5E5850" text-anchor="middle">кестенің үзіндісі</text>
<rect x="530" y="118" width="190" height="30" rx="8" fill="#3576C0"/>
<foreignObject x="415" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>сағат: <span data-tex="X"></span> белгісі</span></div></foreignObject>
<rect x="726" y="118" width="190" height="30" rx="8" fill="#73B222"/>
<foreignObject x="611" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>тапсырды: <span data-tex="y"></span> таргеті</span></div></foreignObject>
<rect x="530" y="154" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="173" font-size="15" fill="#111111" text-anchor="middle">2,0</text>
<text x="821" y="173" font-size="15" fill="#111111" text-anchor="middle">0</text>
<rect x="530" y="184" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="203" font-size="15" fill="#111111" text-anchor="middle">3,5</text>
<text x="821" y="203" font-size="15" fill="#111111" text-anchor="middle">0</text>
<rect x="530" y="214" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="233" font-size="15" fill="#111111" text-anchor="middle">4,0</text>
<text x="821" y="233" font-size="15" fill="#111111" text-anchor="middle">1</text>
<rect x="530" y="244" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="263" font-size="15" fill="#111111" text-anchor="middle">4,0</text>
<text x="821" y="263" font-size="15" fill="#111111" text-anchor="middle">0</text>
<rect x="530" y="274" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="293" font-size="15" fill="#111111" text-anchor="middle">5,0</text>
<text x="821" y="293" font-size="15" fill="#111111" text-anchor="middle">1</text>
<rect x="530" y="304" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="323" font-size="15" fill="#111111" text-anchor="middle">5,5</text>
<text x="821" y="323" font-size="15" fill="#111111" text-anchor="middle">1</text>
<rect x="530" y="334" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="353" font-size="15" fill="#111111" text-anchor="middle">6,0</text>
<text x="821" y="353" font-size="15" fill="#111111" text-anchor="middle">1</text>
<text x="720" y="386" font-size="13" fill="#5E5850" text-anchor="middle">… оқыту жиынында барлығы 150 жол</text>
</g>
<g data-key="pts" data-only="1">
<line x1="546.0" y1="420.0" x2="924.0" y2="420.0" stroke="#5E5850" stroke-width="1.2"/>
<line x1="546.0" y1="112.0" x2="546.0" y2="420.0" stroke="#5E5850" stroke-width="1.2"/>
<text x="735" y="458" text-anchor="middle" font-size="12" fill="#5E5850">дайындық сағаты, ондаған сағат</text>
<text x="540" y="102.0" font-size="12" fill="#5E5850">тапсыру ықтималдығы</text>
<text x="604.2" y="438" text-anchor="middle" font-size="12" fill="#5E5850">1</text>
<text x="662.3" y="438" text-anchor="middle" font-size="12" fill="#5E5850">2</text>
<text x="720.5" y="438" text-anchor="middle" font-size="12" fill="#5E5850">3</text>
<text x="778.6" y="438" text-anchor="middle" font-size="12" fill="#5E5850">4</text>
<text x="836.8" y="438" text-anchor="middle" font-size="12" fill="#5E5850">5</text>
<text x="894.9" y="438" text-anchor="middle" font-size="12" fill="#5E5850">6</text>
<text x="538" y="403.3" text-anchor="end" font-size="12" fill="#5E5850">0</text>
<line x1="546.0" y1="399.3" x2="924.0" y2="399.3" stroke="#ECECEC" stroke-width="1"/>
<text x="538" y="274.0" text-anchor="end" font-size="12" fill="#5E5850">0,5</text>
<line x1="546.0" y1="270.0" x2="924.0" y2="270.0" stroke="#ECECEC" stroke-width="1"/>
<text x="538" y="144.7" text-anchor="end" font-size="12" fill="#5E5850">1</text>
<line x1="546.0" y1="140.7" x2="924.0" y2="140.7" stroke="#ECECEC" stroke-width="1"/>
<circle cx="778.6" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="575.1" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="662.3" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="749.5" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="865.8" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="807.7" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="633.2" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="836.8" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="749.5" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="778.6" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="894.9" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="874.3" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="691.4" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="720.5" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="583.6" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="604.2" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="758.0" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="633.2" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="699.9" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="670.8" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="882.8" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="816.2" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<text x="930" y="124.7" text-anchor="end" font-size="12" fill="#5F9420">тапсырды</text>
<text x="930" y="392" text-anchor="end" font-size="12" fill="#9C0908">тапсырмады</text>
</g>
<g data-key="cst" data-only="1">
<line x1="546.0" y1="270.0" x2="924.0" y2="270.0" stroke="#C29E08" stroke-width="2.8"/>
<foreignObject x="640" y="239.72" width="300" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#8F7406;font-weight:700" ><span>бәріне <span data-tex="\hat y = 0{,}50"></span></span></div></foreignObject>
</g>
<g data-key="rc" data-only="1">
<line x1="778.6" y1="140.7" x2="778.6" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="575.1" y1="399.3" x2="575.1" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="662.3" y1="399.3" x2="662.3" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="749.5" y1="399.3" x2="749.5" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="865.8" y1="140.7" x2="865.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="807.7" y1="140.7" x2="807.7" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="633.2" y1="399.3" x2="633.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="836.8" y1="140.7" x2="836.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="749.5" y1="140.7" x2="749.5" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="778.6" y1="399.3" x2="778.6" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="894.9" y1="140.7" x2="894.9" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="874.3" y1="140.7" x2="874.3" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="691.4" y1="399.3" x2="691.4" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="720.5" y1="399.3" x2="720.5" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="583.6" y1="399.3" x2="583.6" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="604.2" y1="399.3" x2="604.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="758.0" y1="140.7" x2="758.0" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="633.2" y1="140.7" x2="633.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="699.9" y1="399.3" x2="699.9" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="670.8" y1="399.3" x2="670.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="882.8" y1="140.7" x2="882.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="816.2" y1="140.7" x2="816.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
</g>
<g data-key="mb" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">log loss = 0,6931</text>
<foreignObject x="525" y="497.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>дәл <span data-tex="\ln 2"></span>: модель ештеңе білмейді</span></div></foreignObject>
</g>
<g data-key="fit" data-only="1">
<polyline points="546.0,397.2 553.3,396.7 560.5,396.2 567.8,395.6 575.1,394.9 582.3,394.1 589.6,393.1 596.9,391.9 604.2,390.4 611.4,388.7 618.7,386.7 626.0,384.4 633.2,381.6 640.5,378.4 647.8,374.6 655.0,370.3 662.3,365.3 669.6,359.6 676.8,353.1 684.1,345.8 691.4,337.7 698.7,328.8 705.9,319.1 713.2,308.8 720.5,297.9 727.7,286.5 735.0,274.9 742.3,263.2 749.5,251.6 756.8,240.3 764.1,229.4 771.3,219.2 778.6,209.7 785.9,200.9 793.2,192.9 800.4,185.8 807.7,179.4 815.0,173.8 822.2,168.9 829.5,164.7 836.8,161.0 844.0,157.9 851.3,155.2 858.6,152.9 865.8,151.0 873.1,149.3 880.4,147.9 887.7,146.8 894.9,145.8 902.2,144.9 909.5,144.2 916.7,143.7 924.0,143.2" fill="none" stroke="#73B222" stroke-width="3"/>
<foreignObject x="616" y="348.02" width="300" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5F9420;font-weight:700;justify-content:flex-end" data-tex="\hat y = \sigma(1{,}45\,x - 4{,}79)"></div></foreignObject>
</g>
<g data-key="rf" data-only="1">
<line x1="778.6" y1="140.7" x2="778.6" y2="209.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="575.1" y1="399.3" x2="575.1" y2="394.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="662.3" y1="399.3" x2="662.3" y2="365.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="749.5" y1="399.3" x2="749.5" y2="251.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="865.8" y1="140.7" x2="865.8" y2="151.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="807.7" y1="140.7" x2="807.7" y2="179.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="633.2" y1="399.3" x2="633.2" y2="381.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="836.8" y1="140.7" x2="836.8" y2="161.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="749.5" y1="140.7" x2="749.5" y2="251.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="778.6" y1="399.3" x2="778.6" y2="209.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="894.9" y1="140.7" x2="894.9" y2="145.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="874.3" y1="140.7" x2="874.3" y2="151.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="691.4" y1="399.3" x2="691.4" y2="337.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="720.5" y1="399.3" x2="720.5" y2="297.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="583.6" y1="399.3" x2="583.6" y2="394.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="604.2" y1="399.3" x2="604.2" y2="390.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="758.0" y1="140.7" x2="758.0" y2="251.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="633.2" y1="140.7" x2="633.2" y2="381.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="699.9" y1="399.3" x2="699.9" y2="337.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="670.8" y1="399.3" x2="670.8" y2="365.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="882.8" y1="140.7" x2="882.8" y2="151.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="816.2" y1="140.7" x2="816.2" y2="179.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
</g>
<g data-key="ms" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">log loss = 0,3770</text>
<text x="735" y="518" font-size="13" fill="#5E5850" text-anchor="middle">тұрақтыдағыдан екі есеге жуық аз</text>
</g>
<g data-key="nt" data-only="1">
<rect x="520" y="470" width="420" height="70" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<foreignObject x="606" y="472.6" width="248" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\hat y = \sigma(w \cdot  x + b)"></div></foreignObject>
<foreignObject x="520" y="497.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="w"></span>: белгі салмағы, <span data-tex="b"></span>: ығысу, <span data-tex="\sigma"></span>: сигмоида</span></div></foreignObject>
</g>
<text x="40" y="572" class="legend" text-anchor="start">жасыл нүктелер: тапсырды · қызыл: тапсырмады · сары сызық: тұрақты · жасыл қисық: оқытылған модель</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="c1 tab mm0" data-focus="c1">
      <div class="step-kicker">1-қадам · деректер: белгі мен таргет</div>
      <h4>Кіріске не береміз және нені болжағымыз келеді</h4>
<p>Әр студент туралы бірнеше сан белгілі, солардың бірін жауап деп жариялаймыз. Дайындық сағаты белгі (feature) болады, «тапсырды ма, жоқ па» таргет болады.</p>
<p>Регрессиядан айырмашылығы біреу: таргет тек екі мән қабылдайды, 0 және 1. Деректерде аралық жауап болмайды.</p>
    </div>
    <div class="step-panel" data-on="c2 pts" data-focus="pts">
      <div class="step-kicker">2-қадам · нүктелерге қараймыз</div>
      <h4>Белгілемелер қисықта емес, екі деңгейде жатыр</h4>
<p>Әр студент нүктемен салынған. Көлденең ось бойынша дайындық сағаты, тік ось бойынша белгілеме: төменде тапсырмағандар, жоғарыда тапсырғандар.</p>
<p>Суретте 150 студенттің 22-сі көрсетілген. Сол жақта бәрі дерлік төменде, оң жақта бәрі дерлік жоғарыда, ал ортада кластар араласқан: нәтиженің өзі белгісіз, өлшеу қателерінің бұған қатысы жоқ.</p>
    </div>
    <div class="step-panel" data-on="c3 pts cst" data-focus="cst">
      <div class="step-kicker">3-қадам · ең қарапайым модель</div>
      <h4>Бәріне бірдей ықтималдық болжаймыз</h4>
<p>Кез келген студентке бірдей ықтималдықты, яғни тапсырғандардың үлесін айтатын модель алайық. Осы 22 студентте ол дәл 0,50-ге тең.</p>
<p>Бұл кезде сағат мүлде ескерілмейді. Модельдің нашар екені алдын ала белгілі, бірақ бұл ыңғайлы: салыстыратын нәрсе болады.</p>
    </div>
    <div class="step-panel" data-on="c4 pts cst rc" data-focus="rc">
      <div class="step-kicker">4-қадам · модель қаншалықты қателеседі</div>
      <h4>Ауытқу: белгілемеден болжамға дейінгі қашықтық</h4>
<p>Модель тапсырғандардың ықтималдығын кемітіп, тапсырмағандардікін асырып көрсетеді. Әр қызыл кесіндінің ұзындығы сол студенттегі ауытқуға тең.</p>
<p>Бірақ кесінділердің ұзындығын қосу дұрыс емес. 0,49-ға қателесу мен 0,99-ға қателесудің айырмасы екі еседен де үлкен: екінші жағдайда модель сенімді болған, бірақ қателескен.</p>
    </div>
    <div class="step-panel" data-on="c5 pts cst rc mb" data-focus="mb">
      <div class="step-kicker">5-қадам · ауытқуларды бір санға жинаймыз</div>
      <h4>Log loss қате жауапқа сенімді болғаны үшін жазалайды</h4>
<p>Әр студент үшін модель дұрыс жауапқа берген ықтималдықтың минус логарифмін төлейміз де, орташасын аламыз.</p>
<p><div class="math-display" data-tex="L = -\frac{1}{N}\sum_{n=1}^{N}\bigl[y_n\ln\hat y_n + (1-y_n)\ln(1-\hat y_n)\bigr]"></div></p><p>0,50 тұрақтысында дәл <span class="math-inline" data-tex="\ln 2 = 0{,}6931"></span> шығады: шынайы «білмеймін» деген жауаптың құны осындай.</p>
    </div>
    <div class="step-panel" data-on="c6 pts fit rf ms" data-focus="fit ms">
      <div class="step-kicker">6-қадам · ең жақсы қисықты табамыз</div>
      <h4>Түзудің орнына сигмоида</h4>
<p>Түзу ықтималдыққа жарамайды: оны оңға қарай созсаңыз, бірліктен үлкен мән шығады. Сондықтан сызықтық бөлікті сигмоидадан өткізеді, ол кез келген санды 0 мен 1 аралығына сыйғызады.</p>
<p>Табылған қисықтың log loss мәні 0,3770, тұрақтыда ол 0,6931 еді. Қисық 22 студенттің 19-ын дұрыс табады.</p>
    </div>
    <div class="step-panel" data-on="c7 pts fit" data-focus="c7">
      <div class="step-kicker">7-қадам · не жетіспейді</div>
      <h4>Сағаттың өзі бәрін түсіндірмейді</h4>
<p>Суреттің ортасында кластар әлі де араласып тұр. Бұл шатасудың бір бөлігін графикте жоқ екінші белгі түсіндіреді: босатқан сабақ.</p>
<p>Барлық 150 студентте тек сағатпен шығын 0,3517, дұрыс жауап 85,3%, ал сағат пен босатқан сабақ бірге 0,2709 және 90,0% береді. Сондықтан әрі қарай модельде екі белгі болады.</p>
    </div>
    <div class="step-panel" data-on="c8 pts fit nt" data-focus="c8 nt">
      <div class="step-kicker">8-қадам · қалай белгілеу қалыптасқан</div>
      <h4>Машиналық оқытуда бұлар <span class="math-inline" data-tex="w"></span> және <span class="math-inline" data-tex="b"></span></h4>
<p>Статистика оқулықтарында логистикалық регрессия коэффициенттерін <span class="math-inline" data-tex="\hat\beta_1"></span> және <span class="math-inline" data-tex="\hat\beta_0"></span> деп жазады. Машиналық оқытуда келісім басқаша: белгілердің жанындағы параметрлерді салмақ деп атап, <span class="math-inline" data-tex="w"></span> деп, ал бос мүшені ығысу деп атап, <span class="math-inline" data-tex="b"></span> деп белгілейді.</p>
<p>Себебі практикалық: белгілер көп болуы мүмкін, сондықтан әрқайсысының нөмірленген өз салмағы <span class="math-inline" data-tex="(w_1,\  w_2,\  w_3)"></span> болып, ығысу біреу болып қалғаны ыңғайлы. Мақаланың қалған бөлігі осы белгілеулермен жазылған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> классификацияда жауап дискретті, ал үйретілетін шама үздіксіз. Модель ықтималдықты болжайды, шығын осы ықтималдықтың қаншалықты сенімді қателескенін өлшейді, біз азайтатынымыз осы шығын. «Тапсырады ма, жоқ па» деген шешім ең соңында, шекті мәнмен салыстырғанда ғана шығады.
</div>

---

## 2-бөлім. Сигмоида, ықтималдық және log loss

<p>
  Бір белгі болғанда модель қисықты береді. Салмақ оның тіктігін, ығысу көлденең бағыттағы орнын басқарады: неше сағат дайындалғанда шанстар теңесетінін ығысу айтады. Деректер нүктелері 0 және 1 деген екі деңгейде жатады, ал қисық солардың арасынан өтеді.
</p>

<p>
  Формулаларды қорытпас бұрын жүгірткілерді жылжытып, қисық пен төмендегі сандардың қалай өзгеретінін қараңыз.
</p>

<div class="lr-live-stage" id="lineFitInteractive">
  <div class="lr-live-head"><strong>Интерактив: сигмоиданы қозғап, log loss мәнін бақылаңыз</strong>
    <p>Қызыл үзік кесінділер ауытқуларды көрсетеді: студенттің белгілемесінен қисыққа дейінгі қашықтық.</p></div>
  <div class="lr-live-grid">
    <div class="lr-live-figure"><svg id="lineFitSvg" viewBox="0 0 700 420" role="img" aria-label="Деректер нүктелері, сигмоида және ауытқулар"><style>#lineFitSvg { font-family: Helvetica, Arial, sans-serif; }</style></svg></div>
    <div class="lr-controls">
      <div class="lr-control"><label for="lineW"><span>Салмақ <span class="math-inline" data-tex="w"></span></span> <output id="lineWOut">1,00</output></label>
        <input id="lineW" type="range" min="0" max="4" value="1" step="0.05"></div>
      <div class="lr-control"><label for="lineB"><span>Ығысу <span class="math-inline" data-tex="b"></span></span> <output id="lineBOut">−3,00</output></label>
        <input id="lineB" type="range" min="-12" max="2" value="-3" step="0.1"></div>
      <div class="lr-live-metrics">
        <div class="lr-metric"><span>log loss</span><strong id="lineLoss">—</strong></div>
        <div class="lr-metric"><span>дұрыс жауаптар</span><strong id="lineAcc">—</strong></div>
      </div>
      <div class="lr-live-formula" id="lineFormula"></div>
      <p class="lr-live-note">Осы 22 студентте жетуге болатын ең жақсы нәтиже: <span class="math-inline" data-tex="w = 1{,}45"></span>, <span class="math-inline" data-tex="b = -4{,}79"></span>, log loss = 0,3770, 22 жауаптың 19-ы дұрыс.</p>
    </div>
  </div>
</div>

<script>
(function () {
  var pts = [[4,1],[0.5,0],[2,0],[3.5,0],[5.5,1],[4.5,1],[1.5,0],[5,1],[3.5,1],[4,0],[6,1],[5.5,1],[2.5,0],[3,0],[0.5,0],[1,0],[3.5,1],[1.5,1],[2.5,0],[2,0],[5.5,1],[4.5,1]];
  var svg = document.getElementById('lineFitSvg');
  if (!svg) return;
  var P = {l: 64, r: 668, t: 40, b: 350, xmin: 0, xmax: 6.6};
  function sx(v) { return P.l + (v - P.xmin) / (P.xmax - P.xmin) * (P.r - P.l); }
  function sy(v) { return P.b - v * (P.b - P.t); }
  function sig(z) { return 1 / (1 + Math.exp(-z)); }
  function el(n, a) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    return e;
  }
  function label(x, y, t, anchor) {
    var e = el('text', {x: x, y: y, 'font-size': 12, fill: '#5E5850'});
    if (anchor) e.setAttribute('text-anchor', anchor);
    e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
  function draw(w, b) {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 700, height: 420, fill: '#ffffff'}));
    for (var i = 1; i <= 6; i++) {
      svg.appendChild(el('line', {x1: sx(i), y1: P.t, x2: sx(i), y2: P.b, stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(sx(i), P.b + 20, i, 'middle'));
    }
    [0, 0.5, 1].forEach(function (v) {
      svg.appendChild(el('line', {x1: P.l, y1: sy(v), x2: P.r, y2: sy(v), stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(P.l - 10, sy(v) + 4, fmt(v, 1), 'end'));
    });
    svg.appendChild(el('line', {x1: P.l, y1: P.b, x2: P.r, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(el('line', {x1: P.l, y1: P.t, x2: P.l, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(label(P.r, P.b + 44, 'дайындық сағаты, ондаған сағат', 'end'));
    svg.appendChild(label(P.l - 6, P.t - 14, 'тапсыру ықтималдығы'));
    var d = [];
    for (var t = 0; t <= 132; t++) {
      var xv = P.xmin + (P.xmax - P.xmin) * t / 132;
      d.push((t ? 'L' : 'M') + sx(xv) + ' ' + sy(sig(w * xv + b)));
    }
    svg.appendChild(el('path', {d: d.join(' '), fill: 'none', stroke: '#73B222', 'stroke-width': 3}));
    var seen = {};
    pts.forEach(function (p) {
      var key = p[0] + '_' + p[1];
      var n = seen[key] || 0;
      seen[key] = n + 1;
      var px = sx(p[0]) + n * 9;
      var pred = sig(w * p[0] + b);
      svg.appendChild(el('line', {x1: px, y1: sy(p[1]), x2: px, y2: sy(pred),
                                  stroke: '#C30B0A', 'stroke-width': 1.7, 'stroke-dasharray': '3 3', opacity: 0.85}));
      svg.appendChild(el('circle', {cx: px, cy: sy(p[1]), r: 5.5, fill: p[1] ? '#73B222' : '#C30B0A',
                                    'fill-opacity': 0.8, stroke: '#ffffff', 'stroke-width': 1.2}));
    });
  }
  function update() {
    var w = +document.getElementById('lineW').value;
    var b = +document.getElementById('lineB').value;
    var sum = 0, right = 0;
    pts.forEach(function (p) {
      var q = sig(w * p[0] + b);
      q = Math.min(Math.max(q, 1e-12), 1 - 1e-12);
      sum += -(p[1] * Math.log(q) + (1 - p[1]) * Math.log(1 - q));
      if ((q > 0.5 ? 1 : 0) === p[1]) right += 1;
    });
    sum /= pts.length;
    document.getElementById('lineWOut').textContent = fmt(w, 2);
    document.getElementById('lineBOut').textContent = fmt(b, 2).replace('-', '−');
    document.getElementById('lineLoss').textContent = fmt(sum, 4);
    document.getElementById('lineAcc').textContent = right + ' / 22';
    var fNode = document.getElementById('lineFormula');
    var fTex = '\\hat y = \\sigma(' + fmt(w, 2).replace(',', '{,}') + '\\cdot x ' + (b >= 0 ? '+ ' : '- ') + fmt(Math.abs(b), 2).replace(',', '{,}') + ')';
    if (window.katex) { window.katex.render(fTex, fNode, {throwOnError: false}); }
    else { fNode.textContent = 'ŷ = σ(' + fmt(w, 2) + ' · x ' + (b >= 0 ? '+ ' : '− ') + fmt(Math.abs(b), 2) + ')'; }
    draw(w, b);
  }
  document.getElementById('lineW').addEventListener('input', update);
  document.getElementById('lineB').addEventListener('input', update);
  update();
})();
</script>

<p>
  Мұнда екі метрика бар. Дәлдік тек дұрыс жауаптарды санайды, «әрең тапты» мен «сенімді тапты» дегенді ажыратпайды: қисықты қатты өзгертіп, дәлдікті мүлде қозғамауға болады. Log loss әр ықтималдықты жеке көреді, сондықтан минимумын іздейтініміз сол.
</p>

### Неге түзу емес

<p>
  Алғаш ойға келетіні: 0 және 1 белгілемелерінде кәдімгі сызықтық регрессияны оқыту. Бұл бірден екі себеппен жарамайды. Түзу шектелмеген: алпыс сағат дайындыққа ол 1,4 береді, ал бұл ықтималдық емес. Оның үстіне ол қанықпайды: басқалардан екі есе көп дайындалған студент түзуді өзіне қарай тартады, бірақ оның нәтижесі онсыз да түсінікті.
</p>

<p>
  Сондықтан сызықтық бөлікті сол күйінде қалдырып, үстіне кез келген санды нөл мен бірдің аралығына сыйғызатын функция қояды:
</p>

<p><div class="math-display" data-tex="\hat y = \sigma(z) = \frac{1}{1 + e^{-z}}, \qquad z = wx + b"></div></p>

<p>
  <span class="math-inline" data-tex="z"></span> шамасы логит деп аталады. Сигмоиданың кері функциясы бар, атаудың мәнін сол түсіндіреді: логит шанстың (odds) логарифміне тең.
</p>

<p><div class="math-display" data-tex="z = \ln\frac{\hat y}{1 - \hat y}"></div></p>

<p>
  Салмақтардың мағынасы осыдан оқылады. Сағаттың салмағы 0,8 болса, әр он сағат дайындық логитті 0,8-ге арттырады, яғни тапсыру шансын <span class="math-inline" data-tex="e^{0{,}8} \approx 2{,}2"></span> есе көбейтеді. Бұл жерде сөз ықтималдықтың өзі емес, шанс туралы, яғни тапсыру ықтималдығының тапсырмау ықтималдығына қатынасы туралы.
</p>

### Log loss қайдан шығады

<p>
  Шығын функциясы мұнда қорытылып шығарылады. Модель әр нәтиженің ықтималдығын айтады; бүкіл оқыту жиынын дұрыс болжау ықтималдығы барлық студент бойынша көбейтіндіге тең:
</p>

<p><div class="math-display" data-tex="\prod_{n=1}^{N} \hat y_n^{\,y_n}\,(1-\hat y_n)^{1-y_n}"></div></p>

<p>
  Дәреже көрсеткіштері ауыстырып-қосқыш сияқты жұмыс істейді: <span class="math-inline" data-tex="y_n = 1"></span> болғанда <span class="math-inline" data-tex="\hat y_n"></span> қалады, <span class="math-inline" data-tex="y_n = 0"></span> болғанда <span class="math-inline" data-tex="1-\hat y_n"></span> қалады. Жүздеген кіші санның көбейтіндісі ыңғайсыз әрі есептеуге қауіпті, сондықтан логарифм алады: ол көбейтіндіні қосындыға айналдырады. Логарифмдер қосындысын максимумға жеткізу деген оның минус таңбалысын минимумға жеткізумен бірдей, ал <span class="math-inline" data-tex="N"></span> санына бөлу нәтижені батчтар арасында салыстыруға мүмкіндік береді:
</p>

<p><div class="math-display" data-tex="L = -\frac{1}{N}\sum_{n=1}^{N}\bigl[y_n\ln\hat y_n + (1-y_n)\ln(1-\hat y_n)\bigr]"></div></p>

<table class="shape-table">
  <tr><th>Қадам</th><th>Не істейді</th></tr>
  <tr><td>Дұрыс жауап ықтималдығы</td><td><span class="math-inline" data-tex="\hat y"></span> мен <span class="math-inline" data-tex="1 - \hat y"></span> сандарының белгілемеге сәйкес келетінін таңдайды</td></tr>
  <tr><td>Минус таңбалы логарифм</td><td>көбейтіндіні қосындыға айналдырады және сенімді қатені шексіз жазалайды</td></tr>
  <tr><td>Орташа мән</td><td>көлемі әртүрлі батчтар арасында салыстыруға келетін бір скаляр қайтарады</td></tr>
</table>

<div class="callout-blue">
  <strong>Неге қатенің квадраты емес:</strong> оны мұнда да есептеуге болады, бірақ оқыту нашар жүреді. Кері өтуде MSE-де <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> көбейткіші пайда болады, ал ол модель сенімді жерде нөлге жақын. Егер модель сенімді қателессе, мысалы, тапсырмаған студентке 0,99 десе, MSE-нің қате сигналы log loss-тікінен 50,5 есе әлсіз болады да, модель өте ұзақ түзеледі. Төрт студенттен тұратын батчымызда сағат салмағы бойынша градиент log loss-та −0,2516, MSE-де −0,0570 болып шығады. Оған қоса сигмоида үстіндегі MSE дөңес емес: <span class="math-inline" data-tex="x = 1,\ y = 1"></span> болатын бір объектіде <span class="math-inline" data-tex="w &lt; -\ln 2"></span> кезінде екінші туынды теріс болады.
</div>

<div class="callout-yellow">
  <strong>Болжамда нөл мен бірге тең мәнге болмайды.</strong> Log loss логарифм алады, сондықтан тапсырған студентте <span class="math-inline" data-tex="\hat y = 0"></span> болса, шексіздік шығады. Математика бойынша сигмоида ешқашан дәл нөл не дәл бір бермейді, бірақ float64-те береді: <span class="math-inline" data-tex="z \ge 37"></span> болғанда дәл бір, <span class="math-inline" data-tex="z \le -710"></span> болғанда дәл нөл шығады. Сондықтан практикада шығынды <code>log(sigmoid(z))</code> арқылы емес, бірден логиттерден, 12-бөлімде талдайтын орнықты формуламен есептейді.
</div>

### Параметрлерді қалай белгілеу қалыптасқан

<p>
  Статистика оқулықтарында логистикалық регрессия коэффициенттерін <span class="math-inline" data-tex="\hat\beta_1"></span> және <span class="math-inline" data-tex="\hat\beta_0"></span> деп жазады. Машиналық оқытуда келісім басқаша: белгілердің жанындағы параметрлерді салмақ деп атап, <span class="math-inline" data-tex="w"></span> деп, ал бос мүшені ығысу (bias) деп атап, <span class="math-inline" data-tex="b"></span> деп белгілейді.
</p>

<p><div class="math-display" data-tex="\hat y = \sigma(\hat\beta_1 x + \hat\beta_0) \qquad\Longleftrightarrow\qquad \hat y = \sigma(wx + b)"></div></p>

<p>
  Себебі практикалық. Белгілер көп болуы мүмкін, сондықтан әрқайсысының нөмірленген өз салмағы болғаны ыңғайлы: <span class="math-inline" data-tex="w_1, w_2, \dots, w_P"></span>, ал ығысу бүкіл модельге біреу. Осындай түрде салмақтар <span class="math-inline" data-tex="\mathbf{w}"></span> бағанына оңай жиналып, бүкіл жазу матрицалық болып шығады.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> сигмоида жауапты ықтималдыққа айналдыру үшін, ал log loss сенімді қате сақ қатеден қымбатқа түсуі үшін керек. Біріншісі шығысты шектейді, екіншісі шындыққа ұқсастықтан қорытылады, ал кері өтуде екеуі бірге қарапайым <span class="math-inline" data-tex="\hat y - y"></span> айырмасын береді.
</div>

---

## 3-бөлім. Модель бір нейрон түрінде

<p>
  Модельдің болжауынша, тапсыру шансы сағаттың үлесінен, босатқан сабақтың үлесінен және бір базалық шамадан қосылып шығады. Мұндай модельде үш параметр бар. Оқытудың міндеті оларды болжанған ықтималдықтар нақты нәтижелерге барынша сәйкес келетіндей етіп таңдау.
</p>

<p>
  Оны бір нейрон түрінде салған ыңғайлы: екі кіріс, әрқайсысының өз салмағы бар, бәрі қосқышқа жиналады, төменнен ығысу қосылады, одан кейін сигмоида тұр, оң жақтан ықтималдық шығады. Дәл осы сурет нейрондық желіде қайталанады: онда мұндай нейрондар мыңдап саналады, бірақ әрқайсысының құрылысы бірдей.
</p>

<div class="callout-blue">
  <strong>Салмақтың таңбасы нені білдіреді:</strong> оң салмақ белгінің шансты арттыратынын, теріс салмақ кемітетінін айтады. Босатқан сабақтың салмағы теріс болады: модель мұны өзі табады.
</div>

<p>Модель ішінде бір студентпен не болатынын қадамдап қарайық.</p>

<div class="stage" id="stageNN" tabindex="0">
  <div class="stage-figure">
<svg id="nn" viewBox="0 0 960 442" role="img" aria-label="Модель бір нейрон түрінде: екі кіріс, екі салмақ, ығысу, сигмоида және ықтималдық">
  <style>
    #nn { font-family: Helvetica, Arial, sans-serif; }
    #nn .lbl { font-size: 16px; fill: #111111; }
    #nn .cap { font-size: 13px; fill: #5E5850; }
    #nn .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #nn .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #nn .val { font-size: 14px; fill: #111111; }
    #nn .mm  { font-size: 12px; fill: #5E5850; }
    #nn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="nn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="nn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="nn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="nn-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker>
    <marker id="nn-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">бір студент модельден солдан оңға қарай өтеді</text>
<g data-key="inp"><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>сағат</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>босатқан сабақ</span></div></foreignObject></g>
<g data-key="wts"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject></g>
<g data-key="bias"><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>ығысу</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject></g>
<g data-key="z"><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>логит</span></div></foreignObject></g>
<g data-key="sg"><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="420" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\sigma(\cdot)"></div></foreignObject><line x1="405" y1="348" x2="515" y2="348" stroke="#8A847B" stroke-width="1.2"/><line x1="405" y1="282" x2="515" y2="282" stroke="#8A847B" stroke-width="1.2" stroke-dasharray="3 3"/><polyline points="405.0,347.8 407.8,347.8 410.5,347.7 413.2,347.6 416.0,347.5 418.8,347.3 421.5,347.0 424.2,346.7 427.0,346.2 429.8,345.7 432.5,344.9 435.2,343.8 438.0,342.5 440.8,340.8 443.5,338.6 446.2,336.0 449.0,332.7 451.8,328.9 454.5,324.6 457.2,319.9 460.0,315.0 462.8,310.1 465.5,305.4 468.2,301.1 471.0,297.3 473.8,294.0 476.5,291.4 479.2,289.2 482.0,287.5 484.8,286.2 487.5,285.1 490.2,284.3 493.0,283.8 495.8,283.3 498.5,283.0 501.2,282.7 504.0,282.5 506.8,282.4 509.5,282.3 512.2,282.2 515.0,282.2" fill="none" stroke="#8F7406" stroke-width="2.4"/><foreignObject x="350" y="350" width="220" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\sigma(z) = \dfrac{1}{1 + e^{-z}}"></div></foreignObject></g>
<g data-key="yh"><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>ықтималдық</span></div></foreignObject></g>
<g data-key="cmp" data-only="1"><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="620" y="207" width="120" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" ><span>log loss</span></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>нақты белгілеме</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#nn-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>шығын</span></div></foreignObject><foreignObject x="550" y="287" width="340" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\ell = -\bigl[y\ln\hat y + (1-y)\ln(1-\hat y)\bigr]"></div></foreignObject></g>
<text x="40" y="428" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">көк: деректер · сары: үйретілетін сандар · жасыл: модель есептегені · қызыл: шығын</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="inp mm0" data-focus="inp">
      <div class="step-kicker">1-қадам · кіріс</div>
      <h4>Студент деген екі сан</h4>
<p><b>1) <span class="math-inline" data-tex="x_1,\  x_2"></span>: кіріс.</b> Дайындық сағаты мен босатқан сабақ, екеуі де ондықпен өлшенген. Модель студент туралы бұдан басқа ештеңе білмейді.</p>
<p>Бұл екі сан сырттан келеді және оқыту кезінде өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="inp wts mm1" data-focus="wts">
      <div class="step-kicker">2-қадам · салмақтар</div>
      <h4>Әр кірістің өз көбейткіші бар</h4>
<p><b>2) <span class="math-inline" data-tex="w_1,\  w_2"></span>: салмақтар.</b> Әр белгіге біреуден: он сағат дайындық шансты қаншалықты арттырады және босатқан он сабақ қаншалықты кемітеді.</p>
<p>Модель таңдайтын сандардың алғашқы екеуі осылар.</p>
    </div>
    <div class="step-panel" data-on="inp wts z mm1 mm2" data-focus="z">
      <div class="step-kicker">3-қадам · салмақталған қосынды</div>
      <h4>Көбейтінділерді қосамыз</h4>
<p><b>3) <span class="math-inline" data-tex="z = x_1\cdot w_1 + x_2\cdot w_2 + b"></span>.</b> Сызықтық регрессиядағы сызықтық комбинацияның дәл өзі. Оның аты бар: логит.</p>
<p><div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2 + b"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias mm1 mm2" data-focus="bias">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4>Ешбір белгіге байланбаған бір сан</h4>
<p><b>3) … + <span class="math-inline" data-tex="b"></span>.</b> Ығысу бүкіл қисықты оңға не солға жылжытады: шанстар теңесуі үшін «орта есеппен» неше сағат керегін сол белгілейді.</p>
<p>Онсыз шекара міндетті түрде нөл арқылы өтер еді: бір сағат та дайындалмаған және ештеңе босатпаған студент дәл 0,5 алар еді.</p>
    </div>
    <div class="step-panel" data-on="inp wts z bias sg mm2 mm3" data-focus="sg">
      <div class="step-kicker">5-қадам · сигмоида</div>
      <h4>Кез келген санды ықтималдыққа айналдырады</h4>
<p><b>4) <span class="math-inline" data-tex="\hat y = \sigma(z)"></span>.</b> Логит минус шексіздіктен плюс шексіздікке дейінгі кез келген сан бола алады, ал ықтималдық нөл мен бірдің арасында жатуы керек. Сигмоида біріншісін екіншісіне айналдырады.</p>
<p><div class="math-display" data-tex="\sigma(z) = \frac{1}{1 + e^{-z}}"></div></p><p>Логистикалық регрессияның сызықтықтан айырмашылығы осы жерде. Нейронның қалған бөлігінің құрылысы бірдей.</p>
    </div>
    <div class="step-panel" data-on="inp wts z bias sg yh mm3" data-focus="yh">
      <div class="step-kicker">6-қадам · шығыс</div>
      <h4>Жауап «иә/жоқ» емес, ықтималдық</h4>
<p><span class="math-inline" data-tex="z = 0"></span> болғанда сигмоида 0,5 береді, <span class="math-inline" data-tex="z"></span> үлкен оң сан болса бірге жуық, үлкен теріс сан болса нөлге жуық мән береді. Өте сенімді жауаптар шекарадан алыста шығады: сигмоида сол жерде қанығады.</p>
<p>«Тапсырады ма, жоқ па» деген шешім алу үшін ықтималдықты кейін шекті мәнмен, әдетте 0,5-пен салыстырады. Бірақ модель шешімдерде емес, ықтималдықтарда оқытылады.</p>
    </div>
    <div class="step-panel" data-on="z sg yh cmp mm4" data-focus="cmp">
      <div class="step-kicker">7-қадам · ауытқу</div>
      <h4>Нақты белгілемемен салыстырамыз</h4>
<p>Оқыту кезінде нақты нәтиже белгілі. Модель дұрыс жауапқа берген ықтималдығының минус логарифмін төлейді.</p>
<p><div class="math-display" data-tex="\ell = -\bigl[y\ln \hat y + (1-y)\ln(1-\hat y)\bigr]"></div></p><p>Формула екі формула сияқты көрінеді, бірақ бұл бір жазу: <span class="math-inline" data-tex="y = 1"></span> болғанда екінші қосылғыш, <span class="math-inline" data-tex="y = 0"></span> болғанда бірінші қосылғыш жоғалады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> логистикалық регрессияның сызықтықтан айырмашылығы сызбадағы бір ғана блок. Сигмоиданың сол жағында сол баяғы салмақталған қосынды, оң жағында санның орнына ықтималдық және квадраттың орнына логарифм тұр. Үйретілетін үш сан өзгермейді.
</div>

---

## 4-бөлім. Матрицалық жазуға көшеміз

<p>
  <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span> жазуы дұрыс, бірақ белгі екі-үшеу болғанда ғана ыңғайлы. Белгі отыз болса, мұндай жолды жазып шыға алмайсыз, ал мың болса, формуладан ештеңе түсінілмейді.
</p>

<p>
  Матрицалық жазу осы мәселені шешеді. Белгілер жолға, салмақтар бағанға жиналады да, индексті қосындының орнына екі белгіде де, мың белгіде де бірдей көрінетін бір көбейтінді шығады. Сигмоида мұны күрделендірмейді: ол әр ұяшыққа жеке қолданылады.
</p>

<div class="callout-blue">
  <strong>«Өлшемдердің қысқаруы» нені білдіреді:</strong> <span class="math-inline" data-tex="[1\times P]\cdot[P\times 1]"></span> көбейтіндісінде ішкі сандар бірдей болуы керек, ал сыртқылары нәтиженің пішінін береді: <span class="math-inline" data-tex="[1\times 1]"></span>. Біздің мысалда <span class="math-inline" data-tex="P = 2"></span>, яғни <span class="math-inline" data-tex="[1\times 2]\cdot[2\times 1] = [1\times 1]"></span>: екі жоғалады да, көбейткеннен кейін студенттен бір сан қалады.
</div>

<p>Индексті қосындының матрицалар көбейтіндісіне қалай айналатынын қадамдап қарайық.</p>

<div class="stage" id="stageMX" tabindex="0">
  <div class="stage-figure">
<svg id="mx" viewBox="0 0 960 520" role="img" aria-label="Индекстермен жазудан матрицалық жазуға көшу">
  <style>
    #mx { font-family: Helvetica, Arial, sans-serif; }
    #mx .lbl { font-size: 16px; fill: #111111; }
    #mx .cap { font-size: 13px; fill: #5E5850; }
    #mx .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #mx .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #mx .val { font-size: 14px; fill: #111111; }
    #mx .mm  { font-size: 12px; fill: #5E5850; }
    #mx .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="mx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="mx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол қосынды, бірақ белгі саны артқанда ұзармайтын етіп жазылған</text>
<g data-key="nrn"><line x1="94.1" y1="127.3" x2="238.0" y2="187.9" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="96.0" y1="198.0" x2="236.0" y2="198.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="94.1" y1="268.7" x2="238.0" y2="208.1" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><circle cx="72" cy="118" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="95" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="72" cy="198" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="72" cy="278" r="23" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="49" y="255" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><circle cx="262" cy="198" r="23" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="239" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="146.545" y="138.019" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="141.5" y="173" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><foreignObject x="166.933" y="234.903" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><text x="168" y="338" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">индекстермен жазу</text></g>
<g data-key="row">
<rect x="360" y="112" width="120" height="44" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="420" y1="112" x2="420" y2="156" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="335" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="385" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<text x="420" y="202" class="cap" text-anchor="middle">белгілер жолда</text>
<foreignObject x="360.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="420.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="col">
<foreignObject x="466" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="512" y="100" width="46" height="88" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="512" y1="144" x2="558" y2="144" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="450" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="500" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="512.00" y="100.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="512.00" y="144.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="mul" data-only="1">
<foreignObject x="544" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="590" y="112" width="44" height="44" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="577" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="620" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="666" y="112" width="44" height="44" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="603" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="653" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<foreignObject x="390" y="211.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>: ішкі <span data-tex="P"></span> қысқарады</span></div></foreignObject>
<foreignObject x="590.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="666.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="sg" data-only="1">
<line x1="716" y1="134" x2="748" y2="134" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#mx-arw)"/>
<foreignObject x="702" y="91.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="760" y="112" width="44" height="44" rx="2" fill="#C29E08" opacity="0.25" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="697" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="736" y="153.48" width="92" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\sigma(z)"></div></foreignObject>
<line x1="812" y1="134" x2="844" y2="134" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#mx-arw)"/>
<rect x="856" y="112" width="44" height="44" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="793" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="848" y="160" width="60" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat y"></div></foreignObject>
<text x="790" y="246" class="cap" text-anchor="middle">сигмоида әр ұяшыққа жеке қолданылады</text>
<foreignObject x="760.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\sigma(z)"></div></foreignObject><foreignObject x="856.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject></g>
<g data-key="bat" data-only="1">
<rect x="360" y="300" width="120" height="96" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="420" y1="300" x2="420" y2="396" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="360" y1="324" x2="480" y2="324" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="360" y1="348" x2="480" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="360" y1="372" x2="480" y2="372" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="335" y="271.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P=4\times 2"></div></foreignObject>
<foreignObject x="385" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="466" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="512" y="322" width="46" height="52" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="512" y1="348" x2="558" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="450" y="293.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="500" y="371.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="544" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="590" y="336" width="44" height="26" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="577" y="359.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="620" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="666" y="300" width="44" height="96" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="666" y1="324" x2="710" y2="324" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="666" y1="348" x2="710" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="666" y1="372" x2="710" y2="372" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="628" y="257.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="628" y="273.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="653" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<line x1="716" y1="348" x2="748" y2="348" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#mx-arw)"/>
<foreignObject x="702" y="305.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="760" y="300" width="44" height="96" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="760" y1="324" x2="804" y2="324" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="760" y1="348" x2="804" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="760" y1="372" x2="804" y2="372" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="722" y="257.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="722" y="273.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="747" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<text x="860" y="340" class="cap" text-anchor="middle">бүкіл батч</text>
<text x="860" y="364" class="cap" text-anchor="middle">бір жолмен</text>
<foreignObject x="360.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="420.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="360.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="420.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="360.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="420.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="360.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="420.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="512.00" y="322.00" width="46.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="512.00" y="348.00" width="46.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="590.00" y="336.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="666.00" y="300.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><foreignObject x="666.00" y="324.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><foreignObject x="666.00" y="348.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{3}"></div></foreignObject><foreignObject x="666.00" y="372.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{4}"></div></foreignObject><foreignObject x="760.00" y="300.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="760.00" y="324.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="760.00" y="348.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="760.00" y="372.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<text x="40" y="496" class="legend" text-anchor="start">көк: деректер · қою сары: үйретілетін сандар · жасыл: нәтиже</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="nrn mm1" data-focus="nrn">
      <div class="step-kicker">1-қадам · индекстермен жазудың кемшілігі</div>
      <h4>Ол белгі санымен бірге ұзарады</h4>
<p>Екі белгіде қосынды толық көрінеді. Отыз белгіде оны көп нүктемен үзуге тура келеді, ал мың белгіде формуладан ештеңе түсінілмейді.</p>
<p><div class="math-display" data-tex="z = x_1w_1 + x_2w_2 + \dots + x_Pw_P + b"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row mm1" data-focus="row">
      <div class="step-kicker">2-қадам · белгілер жолға</div>
      <h4>Бір объект: <span class="math-inline" data-tex="P"></span> саннан тұратын жол</h4>
<p><b>1) <span class="math-inline" data-tex="\mathbf{x} = [x_1\ \ x_2]"></span>.</b> Реті біржола бекітіледі: бірінші сан әрқашан сағат, екіншісі әрқашан босатқан сабақ.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row col mm1" data-focus="col">
      <div class="step-kicker">3-қадам · салмақтар бағанға</div>
      <h4>Реті белгілердікімен бірдей</h4>
<p><b>2) <span class="math-inline" data-tex="\mathbf{w} = [w_1;\ w_2]"></span>.</b> Бағанның бірінші жолында сағаттың салмағы, екіншісінде босатқан сабақтың салмағы тұр. Осы сәйкестіктің арқасында қосынды бір амалға айналады.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="row col mul mm1 mm2" data-focus="mul">
      <div class="step-kicker">4-қадам · жолды бағанға көбейту</div>
      <h4>Ішкі өлшемдер сәйкес келді</h4>
<p><b>3) <span class="math-inline" data-tex="z = \mathbf{x}\cdot \mathbf{w} + b"></span>.</b> Жол баған бойымен жүреді: нөмірі бірдей элементтер көбейтіліп, нәтижелері қосылады. Бұл 1-қадамдағы қосындының дәл өзі.</p>
<p><div class="math-display" data-tex="\mathbf{x}\mathbf{w} + b = \sum_{p=1}^{P} x_p w_p + b \qquad [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]"></div></p><p>Нәтиженің пішіні <span class="math-inline" data-tex="1 \times  1"></span>, яғни кәдімгі сан. Әзірге бәрі дәл сызықтық регрессиядағыдай.</p>
    </div>
    <div class="step-panel" data-on="mul sg mm3" data-focus="sg">
      <div class="step-kicker">5-қадам · сигмоида</div>
      <h4>Ұяшық бойынша жұмыс істейтіндіктен пішінді өзгертпейді</h4>
<p><b>4) <span class="math-inline" data-tex="\hat y = \sigma(z)"></span>.</b> Сигмоида бір санмен жұмыс істейді. Матрицаға оны элемент бойынша қолданады: қанша ұяшық болса, сонша қалады, әрқайсысы көршілерінен тәуелсіз.</p>
<p><div class="math-display" data-tex="\sigma\bigl(X\mathbf{w} + b\bigr)_n = \sigma(z_n)"></div></p><p>Бұл кері өтуде керек болады: ұяшықтар араласпайтындықтан, сигмоиданың туындысы да ұяшық бойынша алынады.</p>
    </div>
    <div class="step-panel" data-on="sg bat mm3" data-focus="bat">
      <div class="step-kicker">6-қадам · бүкіл батч бірден</div>
      <h4>Жолдар бірінің астына бірі жиналады</h4>
<p>Студенттерді <span class="math-inline" data-tex="X"></span> матрицасына жол етіп қойсақ, сол бір амал барлық болжамды бірден есептейді. Салмақтар бағаны біреу күйінде қалады: модель бәріне ортақ.</p>
<p><div class="math-display" data-tex="\begin{gathered}\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)\\[4pt] [N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="bat mm3" data-focus="bat">
      <div class="step-kicker">7-қадам · бұл не үшін керек</div>
      <h4>Циклдің орнына бір код жолы</h4>
<p>Кодта бұл <code>sigmoid(X @ w + b)</code>, объектілер бойынша бірде-бір цикл да, индекс те жоқ. Сызықтық алгебра кітапханалары мұндай көбейтуді Python цикліне қарағанда ондаған, жүздеген есе жылдам орындайды.</p>
<p>Мақаланың әрі қарайғы бөлігінде тура және кері өтудің барлық формуласы осы түрде жазылған. Индекстер енді керек болмайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> матрицалық жазу жаңа математика емес, пішіндер туралы келісім енгізеді. Ол сол қосындыны есептейді, белгі саны артқанда ұзармайды және бүкіл батчты бірде-бір циклсіз өңдеуге мүмкіндік береді. Элемент бойынша қолданылатын сигмоида бұл жазуға өзгеріссіз сыяды.
</div>

---

## 5-бөлім. Бір объектінің тура өтуі

<p>
  Келесі екі бөлімде бірде-бір сан жоқ. Бұл әдейі жасалған: ұяшықтарда символдар тұрғанда амалдың құрылысы көрінеді. Сандарды 7-бөлімде, дәл сол сызбаға, дәл сол ретпен қоямыз.
</p>

<p>
  Бір студенттен бастайық. Кірісте екі саннан тұратын жол және ұзындығы сондай баған, шығыста сигмоида ықтималдыққа айналдыратын бір ұяшық. Бүкіл амал «жол баған бойымен жүреді» деген ережеге және бір функцияға сыяды.
</p>

<p>Белгілер жолының ықтималдыққа қалай айналатынын қадамдап қарайық.</p>

<div class="stage" id="stageF1" tabindex="0">
  <div class="stage-figure">
<svg id="f1" viewBox="0 0 960 470" role="img" aria-label="Бір объектінің тура өтуі, пішіндермен">
  <style>
    #f1 { font-family: Helvetica, Arial, sans-serif; }
    #f1 .lbl { font-size: 16px; fill: #111111; }
    #f1 .cap { font-size: 13px; fill: #5E5850; }
    #f1 .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #f1 .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #f1 .val { font-size: 14px; fill: #111111; }
    #f1 .mm  { font-size: 12px; fill: #5E5850; }
    #f1 .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="f1-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="f1-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="f1-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">пішіндер мен формулалар · мәндер мұнда жоқ, олар 7-бөлімде болады</text>
<g data-key="x">
<rect x="60" y="130" width="130" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="125" y1="130" x2="125" y2="176" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="40" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="90" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<foreignObject x="60.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="125.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="182" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="234" y="108" width="46" height="90" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="234" y1="153" x2="280" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="172" y="79.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="222" y="195.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="234.00" y="108.00" width="46.00" height="45.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="234.00" y="153.00" width="46.00" height="45.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="bb">
<foreignObject x="276" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="328" y="130" width="46" height="46" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="316" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="328.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject></g>
<g data-key="z">
<foreignObject x="370" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="422" y="130" width="46" height="46" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="360" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="410" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<foreignObject x="422.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="sg">
<line x1="476" y1="153" x2="508" y2="153" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#f1-arw)"/>
<foreignObject x="462" y="110.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="520" y="130" width="46" height="46" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="458" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="508" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat y"></div></foreignObject>
<foreignObject x="520.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject></g>
<g data-key="cmp" data-only="1">
<rect x="520" y="250" width="46" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="508" y="293.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="y"></div></foreignObject>
<foreignObject x="574" y="261.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<line x1="557" y1="248" x2="557" y2="184" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#f1-arw)"/>
<line x1="576" y1="153" x2="612" y2="153" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#f1-arr)"/>
<rect x="626" y="122" width="290" height="70" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="536.5" y="126.6" width="469" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\ell = -[y\ln\hat y + (1-y)\ln(1-\hat y)]"></div></foreignObject>
<text x="771" y="176" class="cap" text-anchor="middle">бір сан, болжам сияқты</text>
<foreignObject x="520.00" y="250.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject></g>
<g data-key="cell" data-only="1">
<rect x="60" y="130" width="130" height="46" fill="#C30B0A" opacity="0.12"/>
<rect x="60" y="130" width="130" height="46" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="234" y="108" width="46" height="90" fill="#C30B0A" opacity="0.12"/>
<rect x="234" y="108" width="46" height="90" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="422" y="130" width="46" height="46" fill="#C30B0A" opacity="0.14"/>
<rect x="422" y="130" width="46" height="46" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<text x="264" y="256" class="cap" text-anchor="middle">таңқурай түспен жол, баған және солардан шығатын ұяшық белгіленген</text>
</g>
<g data-key="shp" data-only="1">
<rect x="60" y="316" width="840" height="128" rx="12" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/>
<text x="78" y="342" class="cap" text-anchor="start">ПІШІНДЕР ЕРЕЖЕСІ</text>
<text x="78" y="372" class="val" text-anchor="start">ішкі өлшемдер сәйкес келіп, қысқарады, сыртқылары нәтиженің пішінін береді</text>
<foreignObject x="78" y="378.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>; <span data-tex="P = 2"></span> болғанда <span data-tex="[1 \times  2] \cdot  [2 \times  1] = [1 \times  1]"></span></span></div></foreignObject>
<text x="78" y="428" class="val" text-anchor="start">сигмоида, қосу және азайту пішінді өзгертпейді</text>
</g>
<text x="40" y="456" class="legend" text-anchor="start">көк: деректер · қою сары: үйретілетін сандар · жасыл: нәтиже · қызыл: шығын</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="x mm0" data-focus="x">
      <div class="step-kicker">1-қадам · бір объект</div>
      <h4>Екі саннан тұратын жол</h4>
<p>Бір студент жол болып жатады: алдымен сағат, сосын босатқан сабақ. Оның пішіні <span class="math-inline" data-tex="1 \times  P"></span>, біздің мысалда <span class="math-inline" data-tex="1 \times  2"></span>.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="x w mm1" data-focus="w">
      <div class="step-kicker">2-қадам · салмақтар</div>
      <h4>Ұзындығы сондай баған</h4>
<p>Салмақтар деректерден бөлек тұрады: олар барлық студентке бірдей және тек оқыту кезінде өзгереді. Сызбалардағы қою бояу осыны білдіреді.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="x w z cell mm2" data-focus="cell">
      <div class="step-kicker">3-қадам · жолды бағанға көбейту</div>
      <h4>Екі көбейтінді бір ұяшыққа қосылады</h4>
<p>Ішкі <span class="math-inline" data-tex="P = 2"></span> өлшемдері кездесіп, қысқарады да, <span class="math-inline" data-tex="[1 \times  1]"></span> қалады: көбейткеннен кейін студенттен бір сан қалады.</p>
<p><div class="math-display" data-tex="\begin{gathered}\mathbf{x}\mathbf{w} = x_1w_1 + x_2w_2\\[4pt] [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]\qquad [1\times 2]\cdot[2\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="x w bb z mm2" data-focus="bb z">
      <div class="step-kicker">4-қадам · ығысу мен логит</div>
      <h4>Ығысу (bias) дайын санға қосылады</h4>
<p>Ығысу ешбір белгімен байланысты емес. Нәтиже логит деп аталады: бұл әлі ықтималдық емес, кез келген нақты сан.</p>
<p><div class="math-display" data-tex="z = \mathbf{x}\mathbf{w} + b"></div></p>
    </div>
    <div class="step-panel" data-on="z sg mm3" data-focus="sg">
      <div class="step-kicker">5-қадам · сигмоида</div>
      <h4>Логит ықтималдыққа айналады</h4>
<p>Кірісте бір ұяшық, шығыста бір ұяшық: пішін өзгермейді. Мәндер аралығы өзгереді: кез келген <span class="math-inline" data-tex="z"></span> нөл мен бірдің арасында қатаң жататын санға айналады.</p>
<p><div class="math-display" data-tex="\hat y = \sigma(z) = \frac{1}{1 + e^{-z}}"></div></p>
    </div>
    <div class="step-panel" data-on="sg cmp mm4" data-focus="cmp">
      <div class="step-kicker">6-қадам · шығын</div>
      <h4>Белгілемемен салыстыру скаляр береді</h4>
<p>Нақты белгілеме де бір сан, бірақ оның мүмкін мәні екеу ғана. Шығын модель дұрыс нұсқаға қандай ықтималдық бергенін қарап, минус логарифм алады.</p>
<p><div class="math-display" data-tex="\ell = -\bigl[y\ln\hat y + (1-y)\ln(1-\hat y)\bigr]"></div></p><p>Модель сенімді түрде дұрыс тапса, логарифм нөлге жақын. Сенімді қателессе, шығын шексіз өсіп кетеді.</p>
    </div>
    <div class="step-panel" data-on="x w z sg shp" data-focus="shp">
      <div class="step-kicker">7-қадам · осыдан не шығады</div>
      <h4>Жауаптың пішіні белгі санына тәуелді емес</h4>
<p>Кестеде қанша баған болса да, жол мен бағанның көбейтіндісі бір ұяшық береді, ал сигмоида оны өзгертпейді. Сондықтан бір код жолы екі белгіге де, екі жүз белгіге де жарайды.</p>
<p>Пішіндерді тексеру ең арзан диагностика: сызықтық модель кодындағы қателердің бәрі дерлік шатасқан өлшемдерден шығады және қағазда бір минутта табылады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішін</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{x}"></span></td><td>бір студенттің белгілері</td><td><span class="math-inline" data-tex="1\times P"></span></td><td><span class="math-inline" data-tex="1 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>әр белгіге бір салмақ</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>ығысу</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="z = \mathbf{x}\mathbf{w} + b"></span></td><td>логит</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat y = \sigma(z)"></span></td><td>ықтималдық</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жауаптың пішіні белгі санына да, сигмоидаға да тәуелді емес. Жол мен бағанның көбейтіндісі бір ұяшық береді, элемент бойынша қолданылатын функция оны сақтайды, сондықтан бір код жолы екі белгіге де, екі жүз белгіге де жарайды.
</div>

---

## 6-бөлім. Батчтың тура өтуі

<p>
  Студенттерді біртіндеп есептеудің қажеті жоқ: сол бір амал барлық жолға бірден орындалады. <span class="math-inline" data-tex="X"></span> матрицасы объектілерді бірінің астына бірін жинайды, салмақтар өзгермейді, шығыста биіктігі батчтікіндей ықтималдықтар бағаны алынады.
</p>

<p>
  Сонымен бірге тізбекті соңына дейін жеткіземіз: ықтималдықтарды белгілемелермен салыстырып, бәрін бір санға жинаймыз. Шығын тура өтуде есептеледі, оған бөлек процедура жоқ.
</p>

<div class="callout-blue">
  <strong>Пішіндер қай жерде дәлме-дәл сәйкес келмейді:</strong> ығысу біреу, ал біз оны <span class="math-inline" data-tex="N\times 1"></span> бағанына, мысалда <span class="math-inline" data-tex="4\times 1"></span> бағанына қосамыз. Ол барлық жолға көшіріледі, numpy-да мұны broadcasting істейді. Осы жерді есте сақтаңыз: кері өтуде көшіру қосындылауға айналады, формулаларды қорытудағы бірден байқалмайтын жалғыз жайт осы.
</div>

<p>Батчтың шығынға қалай айналатынын қадамдап қарайық.</p>

<div class="stage" id="stageFB" tabindex="0">
  <div class="stage-figure">
<svg id="fb" viewBox="0 0 960 500" role="img" aria-label="Батчтың тура өтуі, пішіндермен">
  <style>
    #fb { font-family: Helvetica, Arial, sans-serif; }
    #fb .lbl { font-size: 16px; fill: #111111; }
    #fb .cap { font-size: 13px; fill: #5E5850; }
    #fb .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #fb .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #fb .val { font-size: 14px; fill: #111111; }
    #fb .mm  { font-size: 12px; fill: #5E5850; }
    #fb .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fb-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="fb-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="fb-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол бір амал төрт студентке бірден</text>
<g data-key="X">
<rect x="40" y="120" width="110" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="95" y1="120" x2="95" y2="260" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="155" x2="150" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="190" x2="150" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="225" x2="150" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="35" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P"></div></foreignObject><foreignObject x="35" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject>
<foreignObject x="60" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="40.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="95.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="40.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="95.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="40.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="95.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="40.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="95.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="138" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="188" y="155" width="46" height="70" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="188" y1="190" x2="234" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="151" y="112.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1"></div></foreignObject><foreignObject x="151" y="128.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject>
<foreignObject x="176" y="222.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="188.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="188.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="bb">
<foreignObject x="226" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="276" y="173" width="46" height="34" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="264" y="204.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="276.00" y="173.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject></g>
<g data-key="zc">
<foreignObject x="314" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="364" y="120" width="46" height="140" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="364" y1="155" x2="410" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="190" x2="410" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="225" x2="410" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="327" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="327" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="352" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\mathbf{z}"></div></foreignObject>
<foreignObject x="364.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><foreignObject x="364.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><foreignObject x="364.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{3}"></div></foreignObject><foreignObject x="364.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{4}"></div></foreignObject></g>
<g data-key="sg">
<line x1="418" y1="190" x2="452" y2="190" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#fb-arw)"/>
<foreignObject x="405" y="147.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="464" y="120" width="46" height="140" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="464" y1="155" x2="510" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="464" y1="190" x2="510" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="464" y1="225" x2="510" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="427" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="427" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="452" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="464.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="464.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="464.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="464.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<g data-key="y">
<rect x="556" y="120" width="46" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="556" y1="155" x2="602" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="556" y1="190" x2="602" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="556" y1="225" x2="602" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="519" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="519" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="544" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
<text x="579" y="308" class="cap" text-anchor="middle">нөлдер мен бірлер</text>
<foreignObject x="556.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><foreignObject x="556.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><foreignObject x="556.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><foreignObject x="556.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
<g data-key="L">
<line x1="518" y1="190" x2="546" y2="190" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#fb-arw)"/>
<line x1="610" y1="190" x2="646" y2="190" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fb-arr)"/>
<rect x="660" y="150" width="250" height="80" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="750" y="155.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject>
<foreignObject x="575" y="185.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>орташа <span data-tex="-\ln "></span>: дұрыс жауапқа</span></div></foreignObject>
<text x="785" y="224" class="cap" text-anchor="middle">берілген ықтималдық</text>
</g>
<g data-key="row" data-only="1">
<rect x="40" y="155" width="110" height="35" fill="#C30B0A" opacity="0.12"/>
<rect x="40" y="155" width="110" height="35" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="188" y="155" width="46" height="70" fill="#C30B0A" opacity="0.12"/>
<rect x="188" y="155" width="46" height="70" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="364" y="155" width="46" height="35" fill="#C30B0A" opacity="0.14"/>
<rect x="364" y="155" width="46" height="35" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="464" y="155" width="46" height="35" fill="#C30B0A" opacity="0.14"/>
<rect x="464" y="155" width="46" height="35" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<foreignObject x="10" y="279.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="X"></span> матрицасының екінші жолы сол <span data-tex="\mathbf{w}"></span> бағанымен кездеседі</span></div></foreignObject>
</g>
<g data-key="note" data-only="1">
<rect x="60" y="330" width="840" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
<text x="78" y="356" class="cap" text-anchor="start">ПІШІНДЕР ДӘЛМЕ-ДӘЛ СӘЙКЕС КЕЛМЕЙТІН ЖЕР</text>
<foreignObject x="78" y="364.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="b"></span>: бір сан, ал <span data-tex="4 \times  1"></span> бағанына қосылады, сондықтан барлық жолға көшіріледі</span></div></foreignObject>
<text x="78" y="414" class="val" text-anchor="start">кері өтуде бұл көшіру қосындылауға айналады</text>
</g>
<text x="40" y="480" class="legend" text-anchor="start">көк: деректер · қою сары: үйретілетін сандар · жасыл: логиттер мен ықтималдықтар · қызыл: шығын</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">1-қадам · батч</div>
      <h4>Студенттер бірінің астына бірі жиналады</h4>
<p>Қанша студент болса, сонша жол, қанша белгі болса, сонша баған бар. Бағандардың реті бір объектідегідей.</p>
<p><div class="math-display" data-tex="X \in \mathbb{R}^{N\times P}\quad(4\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="X w mm1" data-focus="w">
      <div class="step-kicker">2-қадам · салмақтар сол күйінде</div>
      <h4>Бүкіл батчқа бір модель</h4>
<p>Салмақтар жолдарға көшірілмейді: <span class="math-inline" data-tex="\mathbf{w}"></span> бағаны біреу ғана. Сондықтан батчпен оқыту әр студентке жеке бейімделмей, ортақ заңдылықты іздейді.</p>
    </div>
    <div class="step-panel" data-on="X w zc row mm2" data-focus="row">
      <div class="step-kicker">3-қадам · жол артынан жол</div>
      <h4><span class="math-inline" data-tex="X"></span> матрицасының әр жолы <span class="math-inline" data-tex="\mathbf{z}"></span> бағанында өз ұяшығын береді</h4>
<p>Бұл бір объектінің төрт рет қайталанған тура өтуі. Ішкі <span class="math-inline" data-tex="P = 2"></span> өлшемдері сәйкес келеді, сондықтан нәтиже биіктігі <span class="math-inline" data-tex="N = 4"></span> баған болып шығады.</p>
<p><div class="math-display" data-tex="[N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb zc note mm2" data-focus="bb note">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4>Бір сан барлық жолға қосылады</h4>
<p>Формалды түрде бұл <span class="math-inline" data-tex="b\mathbf{1}_N"></span>, яғни <span class="math-inline" data-tex="N"></span> бірдей мәннен тұратын баған. Кодта соны broadcasting істейді, бүкіл тура өтуде пішіндер дәлме-дәл сәйкес келмейтін жалғыз жер осы.</p>
<p><div class="math-display" data-tex="\mathbf{z} = X\mathbf{w} + b\mathbf{1}_N"></div></p>
    </div>
    <div class="step-panel" data-on="zc sg mm3" data-focus="sg">
      <div class="step-kicker">5-қадам · сигмоида элемент бойынша</div>
      <h4>Логиттер бағаны ықтималдықтар бағанына айналады</h4>
<p>Ұяшық артынан ұяшық, бір-біріне тәуелсіз. Пішін сақталады: кірісте <span class="math-inline" data-tex="N \times  1"></span>, шығыста <span class="math-inline" data-tex="N \times  1"></span>, мысалда <span class="math-inline" data-tex="4 \times  1"></span>.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} = \sigma(\mathbf{z}) \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p><p>Ұяшықтар өзара араласпайды. Softmax-та олай емес, сондықтан оның кері өтуі күрделірек.</p>
    </div>
    <div class="step-panel" data-on="sg y mm3" data-focus="y">
      <div class="step-kicker">6-қадам · белгілемелер</div>
      <h4>Нөлдер мен бірлерден тұратын баған</h4>
<p>Нақты нәтижелер биіктігі сондай баған болып жатады. Аралық мән жоқ: студент не тапсырды, не тапсырмады.</p>
<p><span class="math-inline" data-tex="\hat{\mathbf{y}}"></span> мен <span class="math-inline" data-tex="\mathbf{y}"></span> пішіндері дәлме-дәл бірдей, сондықтан әрі қарай оларды ұяшық бойынша салыстыруға болады.</p>
    </div>
    <div class="step-panel" data-on="sg y L mm4" data-focus="L">
      <div class="step-kicker">7-қадам · шығын</div>
      <h4>Баған бір скалярға жиналады</h4>
<p>Әр жолда дұрыс жауап ықтималдығының логарифмін аламыз, минус қоямыз және батч бойынша орташалаймыз. <span class="math-inline" data-tex="N"></span> санына бөлу шығынды көлемі әртүрлі батчтар арасында салыстыруға мүмкіндік береді.</p>
<p><div class="math-display" data-tex="\begin{gathered}L = -\frac{1}{N}\sum_{n=1}^{N}\bigl[y_n\ln\hat y_n + (1-y_n)\ln(1-\hat y_n)\bigr]\\[4pt] [N\times 1] \rightarrow [1\times 1]\qquad [4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішін</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="X"></span></td><td>батч белгілері</td><td><span class="math-inline" data-tex="N \times  P"></span></td><td><span class="math-inline" data-tex="4 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>салмақтар, әр белгіге біреуден</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>ығысу, жолдарға көшіріледі</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{z}"></span></td><td>логиттер</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}},\  \mathbf{y}"></span></td><td>ықтималдықтар мен белгілемелер</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="L"></span></td><td>шығын</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> батч бірде-бір жаңа амал қоспайды. Ол тек объектілер осін қосады, бұл ось бүкіл тізбекті бойлай өтеді: кірісте <span class="math-inline" data-tex="N = 4"></span> жол, шығыста <span class="math-inline" data-tex="N = 4"></span> ықтималдық, тек соңғы қадам оларды скалярға жинайды. Белгілер осі <span class="math-inline" data-tex="P = 2"></span> бірінші көбейтуде-ақ, <span class="math-inline" data-tex="\mathbf{w}"></span> векторына көбейткенде жоғалады.
</div>

---

## 7-бөлім. Сандарды қоямыз

<p>
  Сызба 6-бөлімдегідей, ұяшықтар да сол. Бір нәрсе өзгереді: символдардың орнына төрт студентіміздің сандары қойылады, әр қадамды калькулятормен қайта есептеуге болады.
</p>

<pre><code>def forward(X, w, b, y):
    z    = X @ w + b                    # [4,2]·[2,1] → [4,1]
    yhat = 1 / (1 + np.exp(-z))         # элемент бойынша
    L    = -np.mean(y * np.log(yhat) + (1 - y) * np.log(1 - yhat))
    return z, yhat, L</code></pre>

<p>Тура өтуде қандай сандар шығатынын қадамдап қарайық.</p>

<div class="stage" id="stageFX" tabindex="0">
  <div class="stage-figure">
<svg id="fx" viewBox="0 0 960 430" role="img" aria-label="Сандары қойылған батчтың тура өтуі">
  <style>
    #fx { font-family: Helvetica, Arial, sans-serif; }
    #fx .lbl { font-size: 16px; fill: #111111; }
    #fx .cap { font-size: 13px; fill: #5E5850; }
    #fx .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #fx .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #fx .val { font-size: 14px; fill: #111111; }
    #fx .mm  { font-size: 12px; fill: #5E5850; }
    #fx .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="fx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="fx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">6-бөлімдегі сызба · қызыл жақтау: қолмен есептейтініміз</text>
<g data-key="X">
<rect x="44" y="104" width="120" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="104" y1="104" x2="104" y2="236" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="44" y1="137" x2="164" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="44" y1="170" x2="164" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="44" y1="203" x2="164" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="74" y="125.5" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<text x="134" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0,5</text>
<text x="74" y="158.5" text-anchor="middle" font-size="14" fill="#111111">4,0</text>
<text x="134" y="158.5" text-anchor="middle" font-size="14" fill="#111111">0,2</text>
<text x="74" y="191.5" text-anchor="middle" font-size="14" fill="#111111">3,0</text>
<text x="134" y="191.5" text-anchor="middle" font-size="14" fill="#111111">1,0</text>
<text x="74" y="224.5" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<text x="134" y="224.5" text-anchor="middle" font-size="14" fill="#111111">0,9</text>
<foreignObject x="44" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P"></div></foreignObject><foreignObject x="44" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject>
<foreignObject x="69" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
</g>
<g data-key="w">
<foreignObject x="158" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="210" y="126" width="62" height="88" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="210" y1="170" x2="272" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="241" y="153" text-anchor="middle" font-size="14" fill="#111111">0,8</text>
<text x="241" y="197" text-anchor="middle" font-size="14" fill="#111111">−1,0</text>
<foreignObject x="181" y="83.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1"></div></foreignObject><foreignObject x="181" y="99.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject>
<foreignObject x="206" y="211.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="bb">
<foreignObject x="264" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="316" y="156" width="56" height="34" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<text x="344" y="178" text-anchor="middle" font-size="14" fill="#111111">−2,0</text>
<foreignObject x="309" y="187.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
</g>
<g data-key="zc">
<foreignObject x="366" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="418" y="104" width="62" height="132" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="418" y1="137" x2="480" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="418" y1="170" x2="480" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="418" y1="203" x2="480" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="449" y="125.5" text-anchor="middle" font-size="14" fill="#111111">−0,9</text>
<text x="449" y="158.5" text-anchor="middle" font-size="14" fill="#111111">1,0</text>
<text x="449" y="191.5" text-anchor="middle" font-size="14" fill="#111111">−0,6</text>
<text x="449" y="224.5" text-anchor="middle" font-size="14" fill="#111111">−1,3</text>
<foreignObject x="389" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="389" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="414" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\mathbf{z}"></div></foreignObject>
</g>
<g data-key="sg">
<line x1="490" y1="170" x2="522" y2="170" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#fx-arw)"/>
<foreignObject x="476" y="129.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="534" y="104" width="84" height="132" rx="2" fill="#73B222" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="534" y1="137" x2="618" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="534" y1="170" x2="618" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="534" y1="203" x2="618" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="576" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0,2891</text>
<text x="576" y="158.5" text-anchor="middle" font-size="14" fill="#111111">0,7311</text>
<text x="576" y="191.5" text-anchor="middle" font-size="14" fill="#111111">0,3543</text>
<text x="576" y="224.5" text-anchor="middle" font-size="14" fill="#111111">0,2142</text>
<foreignObject x="516" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="516" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="541" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="y">
<rect x="646" y="104" width="46" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="646" y1="137" x2="692" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="646" y1="170" x2="692" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="646" y1="203" x2="692" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="669" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0</text>
<text x="669" y="158.5" text-anchor="middle" font-size="14" fill="#111111">1</text>
<text x="669" y="191.5" text-anchor="middle" font-size="14" fill="#111111">0</text>
<text x="669" y="224.5" text-anchor="middle" font-size="14" fill="#111111">1</text>
<foreignObject x="609" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="609" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="634" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
</g>
<g data-key="li" data-only="1">
<rect x="724" y="104" width="84" height="132" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="724" y1="137" x2="808" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="724" y1="170" x2="808" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="724" y1="203" x2="808" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="766" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0,3412</text>
<text x="766" y="158.5" text-anchor="middle" font-size="14" fill="#111111">0,3133</text>
<text x="766" y="191.5" text-anchor="middle" font-size="14" fill="#111111">0,4375</text>
<text x="766" y="224.5" text-anchor="middle" font-size="14" fill="#111111">1,5410</text>
<foreignObject x="706" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="706" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="731" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\ell"></div></foreignObject>
<text x="870" y="150" class="cap" text-anchor="middle">әр</text>
<text x="870" y="168" class="cap" text-anchor="middle">студенттің</text>
<text x="870" y="186" class="cap" text-anchor="middle">құны</text>
</g>
<g data-key="hl" data-only="1">
<rect x="44" y="104" width="120" height="33" fill="#C30B0A" opacity="0.12"/>
<rect x="44" y="104" width="120" height="33" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="210" y="126" width="62" height="88" fill="#C30B0A" opacity="0.12"/>
<rect x="210" y="126" width="62" height="88" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="418" y="104" width="62" height="33" fill="#C30B0A" opacity="0.14"/>
<rect x="418" y="104" width="62" height="33" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="L" data-only="1">
<line x1="600" y1="300" x2="648" y2="300" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fx-arr)"/>
<rect x="662" y="270" width="248" height="62" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="701" y="274.48" width="170" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="L = 0{,}6582"></div></foreignObject>
<text x="786" y="323" class="cap" text-anchor="middle">батч шығыны</text>
<text x="330" y="300" class="cap" text-anchor="middle">төрт құнның қосындысы төртке бөлінген</text>
</g>
<text x="40" y="396" class="legend" text-anchor="start">барлық сан осы төрт студенттен алынған және төртінші таңбаға дейін дөңгелектенген</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">1-қадам · деректер</div>
      <h4>Төрт студент пен екі белгі</h4>
<p><b>Берілгені.</b> Төрт студент: 20 сағат дайындық пен 5 босатқан сабақ, 40 сағат пен 2 сабақ, 30 сағат пен 10 сабақ, 20 сағат пен 9 сабақ.</p>
<p><div class="math-display" data-tex="X = \begin{bmatrix}2{,}0 &amp; 0{,}5\\4{,}0 &amp; 0{,}2\\3{,}0 &amp; 1{,}0\\2{,}0 &amp; 0{,}9\end{bmatrix} \in \mathbb{R}^{4\times 2}"></div></p><p>Нақты нәтижелер: тапсырмады, тапсырды, тапсырмады, тапсырды.</p>
    </div>
    <div class="step-panel" data-on="X w bb mm1" data-focus="w bb">
      <div class="step-kicker">2-қадам · салмақтар</div>
      <h4>Таңдалған мән емес, ақылға қонымды жорамал</h4>
<p><b>Ағымдағы параметрлер.</b> Әзірге бұл жай ғана ақылға қонымды жорамал: он сағат дайындық логитке 0,8 қосады, босатқан он сабақ 1,0 азайтады, базалық деңгей −2,0.</p>
<p><div class="math-display" data-tex="\mathbf{w} = (0{,}8;\ -1{,}0)^\top \in \mathbb{R}^{2\times 1}, \qquad b = -2{,}0"></div></p>
    </div>
    <div class="step-panel" data-on="X w hl mm2" data-focus="hl">
      <div class="step-kicker">3-қадам · жолды бағанға көбейту</div>
      <h4>Бірінші студентке екі көбейтінді</h4>
<p><b>Бірінші жол.</b> Таңқурай түспен тек қатысатындары белгіленген: <span class="math-inline" data-tex="X"></span> матрицасының бірінші жолы, бүкіл <span class="math-inline" data-tex="\mathbf{w}"></span> бағаны және нәтиже түсетін ұяшық.</p>
<p><div class="math-display" data-tex="2{,}0\cdot 0{,}8 + 0{,}5\cdot(-1{,}0) = 1{,}6 - 0{,}5 = 1{,}1"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb zc mm2" data-focus="zc">
      <div class="step-kicker">4-қадам · ығысу мен логиттер</div>
      <h4>Бірінші студенттің логиті −0,9-ға тең</h4>
<p><b>Ығысуды қосамыз.</b> Төрт жолдың бәріне бірдей шама: −2,0.</p>
<p><div class="math-display" data-tex="z_1 = 1{,}1 - 2{,}0 = -0{,}9, \qquad \mathbf{z} = (-0{,}9;\ 1{,}0;\ -0{,}6;\ -1{,}3)^\top \in \mathbb{R}^{4\times 1}"></div></p><p>Модельдің жауабы логиттің таңбасынан-ақ көрінеді: оң болса «тапсыратын шығар», теріс болса «тапсырмайтын шығар».</p>
    </div>
    <div class="step-panel" data-on="zc sg mm3" data-focus="sg">
      <div class="step-kicker">5-қадам · сигмоида</div>
      <h4>Логиттер ықтималдықтарға айналады</h4>
<p><b><span class="math-inline" data-tex="\sigma"></span> функциясын төрт рет тәуелсіз қолдану.</b> Мысалы, бірінші студент үшін.</p>
<p><div class="math-display" data-tex="\hat y_1 = \frac{1}{1 + e^{0{,}9}} = 0{,}2891"></div></p><p>Баған толығымен: 0,2891; 0,7311; 0,3543 және 0,2142. Төрт сан да нөл мен бірдің арасында жатыр: сигмоида басқа мән бере алмайды.</p>
    </div>
    <div class="step-panel" data-on="sg y li mm3 mm4" data-focus="y li">
      <div class="step-kicker">6-қадам · әр студенттің құны</div>
      <h4>Дұрыс жауапқа берілген ықтималдық үшін төлейміз</h4>
<p><b>Белгілемелермен салыстырамыз.</b> Бірінші студентте <span class="math-inline" data-tex="y = 0"></span>, демек дұрыс жауапқа 1 − 0,2891 = 0,7109 ықтималдық берілген, құны <span class="math-inline" data-tex="-\ln 0{,}7109 = 0{,}3412"></span>. Екіншісінде <span class="math-inline" data-tex="y = 1"></span>, құны <span class="math-inline" data-tex="-\ln 0{,}7311 = 0{,}3133"></span>.</p>
<p><div class="math-display" data-tex="\boldsymbol{\ell} = (0{,}3412;\ 0{,}3133;\ 0{,}4375;\ 1{,}5410)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="li L mm4" data-focus="L">
      <div class="step-kicker">7-қадам · шығын</div>
      <h4>Төрт санның орнына бір сан</h4>
<p><b>Батч шығыны.</b> Төрт құнның орташасы.</p>
<p><div class="math-display" data-tex="L = \tfrac{1}{4}(0{,}3412 + 0{,}3133 + 0{,}4375 + 1{,}5410) = 0{,}6582"></div></p><p>Салыстыруға бағдар: <span class="math-inline" data-tex="\ln 2 = 0{,}6931"></span>, әр студентке «білмеймін, 0,5» деп жауап берудің құны осындай. Біз одан сәл ғана жақсымыз.</p>
    </div>
    <div class="step-panel" data-on="li L mm4" data-focus="li">
      <div class="step-kicker">8-қадам · шығынның көбі қай жерде</div>
      <h4>Бір студент қалған үшеуінен қымбат тұрады</h4>
<p>Төртінші студент бар болғаны 20 сағат дайындалып, 9 сабақ босатқан, бірақ тапсырған. Модель оған 0,2142 берді, оның құны 2,6329 қосындысының 1,5410-ы, яғни бүкіл батч шығынының 58,5%-ы.</p>
<p>Log loss осылай жұмыс істейді: үш ұқыпты болжам бір сенімді қатенің орнын толтырмайды. Кері өтуде салмақтарды бәрінен қатты тартатын осы студент болады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>«Модель тапты деуге болады» дегенге абай болыңыз:</strong> шын мәнінде тапсырған студентке берілген 0,2142 ықтималдық онша қорқынышты көрінбейді: бар болғаны «тапсырмайтын шығар». Бірақ log loss-та ол 1,5410 тұрады, бұл қалған үш студенттің әрқайсысынан 3,5–4,9 есе қымбат және бүкіл батч шығынының 58,5%-ын құрайды. Модельді «дұрыс жауаптар үлесі» сияқты бір санға қарап бағалауға болмайды: үш студент дұрыс табылған, ал кері өтуде ең күшті сигналды төртіншісі береді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> тура өтуде көбейту, қосу және экспонентадан күрделі амал жоқ. Төрт ықтималдықтың бәрі бірдей екі салмақ пен ығысудан алынған, олардың әртүрлі болуы тек <span class="math-inline" data-tex="X"></span> жолдарының әртүрлі болуынан.
</div>

---

## 8-бөлім. Графтағы кері өту: тізбектік ереже

<p>
  Тура өту модельдің не болжайтынын айтты. Кері өту басқа сұраққа жауап береді: үш параметрдің бірін өте аз шамаға арттырсақ, шығын өсе ме, кеми ме және қаншалықты жылдам? Жауапты туынды береді, оны буын-буынымен есептейді.
</p>

<p>
  Енді буын екеу емес, үшеу: логит пен шығынның арасына сигмоида тұрды. Оның туындысын сигмоиданың өзі арқылы өрнектеген ыңғайлы. <span class="math-inline" data-tex="\sigma(z) = (1+e^{-z})^{-1}"></span> деп жазып, күрделі функция ретінде дифференциалдаймыз:
</p>

<p><div class="math-display" data-tex="\sigma'(z) = \frac{e^{-z}}{(1+e^{-z})^2} = \frac{1}{1+e^{-z}}\cdot\frac{e^{-z}}{1+e^{-z}} = \sigma(z)\bigl(1-\sigma(z)\bigr)"></div></p>

<p>
  Сондықтан туындыны алу үшін ештеңені қайта есептеудің қажеті жоқ: тура өтудегі дайын ықтималдық жеткілікті. Төрт студентімізде <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> мәні 0,2055; 0,1966; 0,2288 және 0,1683. Бәрі 0,25-тен кіші, ал 0,25 сигмоида туындысының максимумы, оған <span class="math-inline" data-tex="z = 0"></span> болғанда жетеді.
</p>

<div class="callout-blue">
  <strong>Локал туынды деген не:</strong> ол тек жебеде тұрған амалға тәуелді, графтың қалған бөлігі туралы ештеңе білмейді. Қосудың туындысы бірге тең, салмақты <span class="math-inline" data-tex="x_1"></span> мәніне көбейтудің туындысы <span class="math-inline" data-tex="x_1"></span>, сигмоиданікі <span class="math-inline" data-tex="\hat y(1-\hat y)"></span>. Сондықтан кері өтуді бәрін әр жолы қайта қорытпай, дайын бөліктерден жинауға болады.
</div>

<p>Градиенттің шығыннан салмақтарға дейін қалай жететінін қадамдап қарайық.</p>

<div class="stage" id="stageBG" tabindex="0">
  <div class="stage-figure">
<svg id="bg" viewBox="0 0 960 628" role="img" aria-label="Графтағы кері өту: қате сигналы оңнан солға қарай жүреді">
  <style>
    #bg { font-family: Helvetica, Arial, sans-serif; }
    #bg .lbl { font-size: 16px; fill: #111111; }
    #bg .cap { font-size: 13px; fill: #5E5850; }
    #bg .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #bg .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bg .val { font-size: 14px; fill: #111111; }
    #bg .mm  { font-size: 12px; fill: #5E5850; }
    #bg .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bg-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bg-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bg-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="bg-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker>
    <marker id="bg-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<text x="480" y="62" class="cap" text-anchor="middle">алға сандар, артқа туындылар есептеледі</text>
<g data-key="fw"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>ығысу</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>сағат</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>босатқан сабақ</span></div></foreignObject><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>логит</span></div></foreignObject><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="420" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\sigma(\cdot)"></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>ықтималдық</span></div></foreignObject><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="620" y="207" width="120" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" ><span>log loss</span></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>нақты белгілеме</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#bg-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>шығын</span></div></foreignObject></g>
<g data-key="loc" data-only="1"><foreignObject x="82.3702" y="156.403" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="90" y="240" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="76.4359" y="274.917" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="375" y="252" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\hat y(1-\hat y)"></div></foreignObject><foreignObject x="595" y="247" width="170" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\dfrac{\hat y - y}{\hat y(1-\hat y)}"></div></foreignObject></g>
<g data-key="val" data-only="1"><foreignObject x="80" y="401" width="800" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\text{төртінші студент:}\quad x_1 = 2{,}0,\quad x_2 = 0{,}9,\quad \hat y = 0{,}2142,\quad y = 1"></div></foreignObject></g>
<g data-key="b1" data-only="1"><line x1="750.0" y1="246.0" x2="610.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="615" y="319" width="130" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="615" y="319" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="= -4{,}6693"></div></foreignObject></g>
<g data-key="b2" data-only="1"><line x1="530.0" y1="246.0" x2="390.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="375" y="319" width="170" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="375" y="319" width="170" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="\hat y - y = -0{,}7858"></div></foreignObject></g>
<g data-key="canc" data-only="1"><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><text x="78" y="467" font-size="13" fill="#9C0908" font-weight="700" text-anchor="start">қысқару</text><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\hat y - y}{\cancel{\hat y(1-\hat y)}}\cdot\cancel{\hat y(1-\hat y)} = \hat y - y"></div></foreignObject></g>
<g data-key="b3" data-only="1"><line x1="309.1" y1="228.0" x2="210.3" y2="181.8" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><line x1="310.0" y1="246.0" x2="215.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = (\hat y - y)\,x_1 = -0{,}7858\cdot 2{,}0 = -1{,}5717"></div></foreignObject><rect x="60" y="492" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="484" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_2} = (\hat y - y)\,x_2 = -0{,}7858\cdot 0{,}9 = -0{,}7072"></div></foreignObject></g>
<g data-key="b4" data-only="1"><line x1="309.1" y1="242.0" x2="131.6" y2="325.1" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="546" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="538" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial b} = (\hat y - y)\cdot 1 = -0{,}7858"></div></foreignObject></g>
<g data-key="ch" data-only="1"><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = \dfrac{\partial\ell}{\partial\hat y}\cdot\dfrac{\partial\hat y}{\partial z}\cdot\dfrac{\partial z}{\partial w_1} = \dfrac{\hat y - y}{\hat y(1-\hat y)}\cdot\hat y(1-\hat y)\cdot x_1 = (\hat y - y)\,x_1"></div></foreignObject></g>
<text x="40" y="614" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">сұр жебелер: тура өту · қызыл жебелер мен жазулар: кері өту, оларда туындылар тұр</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="fw" data-focus="fw">
      <div class="step-kicker">1-қадам · есептеу графы</div>
      <h4>Алдымен не неге тәуелді екенін жазамыз</h4>
<p>Сол жақтағы шеңберлерде белгілер мен ығысу тұр, белгілерден шығатын жебелерге салмақтар жазылған. Әр жебе бір амалды білдіреді: белгі өз салмағына көбейтіледі, бәрі логитке қосылады, сигмоида логиттен ықтималдық жасайды, ал ықтималдық пен нақты белгілемеден шығын шығады.</p>
<p>Белгілер мен белгілеме деректерден келеді, оқытылмайды. Үйретілетіні үш сан: жебелердегі <span class="math-inline" data-tex="w_1"></span> мен <span class="math-inline" data-tex="w_2"></span> және шеңбердегі <span class="math-inline" data-tex="b"></span>, туындылар дәл осылар бойынша керек.</p>
    </div>
    <div class="step-panel" data-on="fw" data-focus="fw">
      <div class="step-kicker">2-қадам · не сұраймыз</div>
      <h4>Шығын әр салмаққа қаншалықты сезімтал</h4>
<p><span class="math-inline" data-tex="\partial \ell/\partial w_1"></span> туындысы мынаған жауап береді: <span class="math-inline" data-tex="w_1"></span> мәнін сәл арттырсақ, шығын өсе ме, кеми ме және қаншалықты жылдам.</p>
<p>Оны бүкіл тізбектен бірден алудың қажеті жоқ: тізбекті буын-буынымен талдайды.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial w_1} = \;?"></div></p>
    </div>
    <div class="step-panel" data-on="fw loc" data-focus="loc">
      <div class="step-kicker">3-қадам · локал туындылар</div>
      <h4>Қарапайымдары, сигмоида және бір ұзын бөлшек</h4>
<p>Локал туынды тек жебеде тұрған амалға тәуелді. Мәндері жебелердің астына қызылмен жазылған. Сызықтық бөліктің туындылары сызықтық регрессиядағыдай, ал сигмоиданың туындысы сигмоиданың өзі арқылы өрнектеледі.</p>
<p><div class="math-display" data-tex="\frac{\partial z}{\partial w_p} = x_p, \qquad \frac{\partial z}{\partial b} = 1, \qquad \frac{\partial \hat y}{\partial z} = \sigma(z)\bigl(1-\sigma(z)\bigr) = \hat y(1-\hat y)"></div></p>
<p>Log loss-тың ықтималдық бойынша туындысы қалғандарынан күрделірек: бөлімінде <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> тұр.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1" data-focus="b1">
      <div class="step-kicker">4-қадам · ағын басталады</div>
      <h4>Шығыннан ықтималдыққа бөлшек келеді</h4>
<p>Кері өту ең оң жақтағы түйіннен басталып, жебелерге қарсы жүреді. Алдымен ол шығынның ықтималдық бойынша туындысын алып келеді.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial \hat y} = \frac{\hat y - y}{\hat y(1-\hat y)}"></div></p>
<p>Төртінші студентте <span class="math-inline" data-tex="y = 1"></span>, ал <span class="math-inline" data-tex="\hat y = 0{,}2142"></span>, сондықтан мұнда −4,6693 келеді. Сан үлкен, өйткені модель сенімді түрде қателескен.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 canc" data-focus="b2 canc">
      <div class="step-kicker">5-қадам · сигмоида арқылы</div>
      <h4>Бөлім толық қысқарады</h4>
<p>Әрі қарай ағын сигмоида жебесінен өтіп, оның туындысына көбейтіледі. <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> көбейткіші бөліммен қысқарады: логистикалық регрессияны log loss-пен оқытудың себебі осы.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial z} = \frac{\hat y - y}{\hat y(1-\hat y)}\cdot \hat y(1-\hat y) = \hat y - y"></div></p>
<p>«Болжам минус шындық» деген қарапайым айырма қалады. Төртінші студентте −4,6693 орнына −0,7858 шығады.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3" data-focus="b3">
      <div class="step-kicker">6-қадам · салмақтарға</div>
      <h4>Белгіге көбейтіп, <span class="math-inline" data-tex="w_1"></span> мен <span class="math-inline" data-tex="w_2"></span> салмақтарына жетеміз</h4>
<p>Мұнда жолдар екіге айырылады. Сигнал сағат салмағына сағатқа көбейтіліп, босатқан сабақ салмағына босатқан сабаққа көбейтіліп келеді. Екеуінің ортақ көбейткіші бір: <span class="math-inline" data-tex="\hat y - y"></span>.</p>
<p>Белгілерді бір масштабқа келтірудің пайдасы осыдан көрінеді: біреуі отыз есе үлкен болса, маңызы бірдей болғанның өзінде оның градиенті отыз есе үлкен болады.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3 b4" data-focus="b4">
      <div class="step-kicker">7-қадам · ығысуға</div>
      <h4>Соңғы көбейткіш бірге тең</h4>
<p>Ығысудың өз белгісі жоқ: ол логитке 1 коэффициентімен кіреді. Сондықтан оның туындысы қате сигналының өзімен бірдей.</p>
    </div>
    <div class="step-panel" data-on="fw loc ch" data-focus="ch">
      <div class="step-kicker">8-қадам · бүкіл тізбек</div>
      <h4>Бір жол бойындағы үш көбейткіш</h4>
<p>Шығыннан <span class="math-inline" data-tex="w_1"></span> салмағына дейін бір ғана жол бар, сондықтан қосылғыш та біреу. Әр жебеде тұрғандарды көбейтіп, дайын формуланы аламыз.</p>
<p>Сызықтық регрессиямен салыстырыңыз, онда бұл жерде <span class="math-inline" data-tex="2(\hat y - y) \cdot  1 \cdot  x_1"></span> тұрған. Айырмашылық тек <span class="math-inline" data-tex="x_1"></span> алдындағы көбейткіште: екі кері өтудің басқа айырмасы жоқ.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> log loss пен сигмоиданың туындылары бірін-бірі ықшамдайды. <span class="math-inline" data-tex="(\hat y - y)/[\hat y(1-\hat y)]"></span> бөлшегі мен <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> көбейткіші толық қысқарып, бүкіл кері өтуден «болжам минус шындық» айырмасы қалады. Кері өту кодында сигмоиданың туындысын да, логарифмді де есептеудің қажеті жоқ.
</div>

---

## 9-бөлім. Матрицалық түрдегі кері өту

<p>
  8-бөлімдегі формулалар бір студент пен бір салмаққа жазылған. Батч үшін оларды қайта қорытудың қажеті жоқ: пішіндерді қадағалап, сол туындыларды матрицаларға жинасақ болғаны.
</p>

<p>
  <span class="math-inline" data-tex="w_1"></span> салмағы барлық <span class="math-inline" data-tex="N"></span> болжамға бірден әсер етеді, сондықтан үлестер объектілер бойынша қосылады. Бұл көп айнымалылы функцияға арналған тізбектік ереже:
</p>

<p><div class="math-display" data-tex="\frac{\partial L}{\partial w_p} = \sum_{n=1}^{N} \frac{\partial L}{\partial z_n}\cdot\frac{\partial z_n}{\partial w_p} = \sum_{n=1}^{N} \frac{1}{N}(\hat y_n - y_n)\,x_{np}"></div></p>

<p>
  Объект нөмірі бойынша көбейтінділердің қосындысы объектілер осі ішкі өлшем болатын матрицалық көбейтіндінің дәл бір ұяшығын береді. Қорытынды екі формула да осыдан шығады:
</p>

<p><div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{1}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{P\times 1}\quad(2\times 1)\\[6pt] \frac{\partial L}{\partial b} = \frac{1}{N}\sum_{n=1}^{N} (\hat y_n - y_n) \in \mathbb{R}^{1\times 1}\end{gathered}"></div></p>

<p>
  Сызықтық регрессиямен салыстырыңыз: онда <span class="math-inline" data-tex="\frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})"></span> болған. Айырмашылық тек квадраттан шыққан екі санында. Әртүрлі шығыннан қорытылса да, екі модельдің градиент формуласы бірдей. Бұл жалпыланған сызықтық модельдердегі канондық байланыс функциясының қасиеті.
</p>

<div class="callout-blue">
  <strong>Ығысу градиентіндегі қосынды қайдан шықты:</strong> тура өтуде <span class="math-inline" data-tex="b"></span> батчтың барлық жолына көшірілді. Әр көшірме өз туындысын алды, ал санның өзі біреу болғандықтан, барлық көшірменің туындысы қосылуы керек. Ереже жалпы: алға қарай көшіру артқа қарай қосындылауға айналады, broadcasting бар желілерде бұл әр қабатта кездеседі.
</div>

<p>Бұл ереженің матрицалардың өзінде қалай көрінетінін қадамдап қарайық.</p>

<div class="stage" id="stageBM" tabindex="0">
  <div class="stage-figure">
<svg id="bm" viewBox="0 0 960 450" role="img" aria-label="Матрицалық түрдегі батч градиенттері">
  <style>
    #bm { font-family: Helvetica, Arial, sans-serif; }
    #bm .lbl { font-size: 16px; fill: #111111; }
    #bm .cap { font-size: 13px; fill: #5E5850; }
    #bm .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #bm .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bm .val { font-size: 14px; fill: #111111; }
    #bm .mm  { font-size: 12px; fill: #5E5850; }
    #bm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bm-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bm-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол туындылар, матрицаларға жиналған</text>
<g data-key="r">
<rect x="60" y="100" width="60" height="120" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<line x1="60" y1="130" x2="120" y2="130" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="160" x2="120" y2="160" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="190" x2="120" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="5" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="37.5" y="217.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="120" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="142.5" y="134.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{1}{N}"></div></foreignObject>
<foreignObject x="186" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<foreignObject x="60.00" y="100.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{1} - y_{1}"></div></foreignObject><foreignObject x="60.00" y="130.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{2} - y_{2}"></div></foreignObject><foreignObject x="60.00" y="160.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{3} - y_{3}"></div></foreignObject><foreignObject x="60.00" y="190.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{4} - y_{4}"></div></foreignObject></g>
<g data-key="sig">
<rect x="240" y="100" width="60" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="240" y1="130" x2="300" y2="130" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="240" y1="160" x2="300" y2="160" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="240" y1="190" x2="300" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="185" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="217.5" y="217.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
<foreignObject x="240.00" y="100.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{1}}"></div></foreignObject><foreignObject x="240.00" y="130.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{2}}"></div></foreignObject><foreignObject x="240.00" y="160.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{3}}"></div></foreignObject><foreignObject x="240.00" y="190.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{4}}"></div></foreignObject></g>
<g data-key="XT" transform="translate(40 0)">
<path d="M 230 252 C 235 285 267 300 302 300" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bm-arw)"/>

<rect x="60" y="288" width="180" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="105" y1="288" x2="105" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="150" y1="288" x2="150" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="195" y1="288" x2="195" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="322" x2="240" y2="322" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="65" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="115" y="353.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
<foreignObject x="60.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="105.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="150.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="195.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="60.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="105.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="150.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="195.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="sig2" transform="translate(40 0)">
<foreignObject x="236" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="292" y="262" width="60" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="292" y1="292" x2="352" y2="292" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="322" x2="352" y2="322" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="352" x2="352" y2="352" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="237" y="233.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="269.5" y="379.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
<foreignObject x="292.00" y="262.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{1}}"></div></foreignObject><foreignObject x="292.00" y="292.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{2}}"></div></foreignObject><foreignObject x="292.00" y="322.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{3}}"></div></foreignObject><foreignObject x="292.00" y="352.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{4}}"></div></foreignObject></g>
<g data-key="nab" transform="translate(40 0)">
<foreignObject x="348" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="404" y="288" width="46" height="68" rx="2" fill="#D83BB9" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="404" y1="322" x2="450" y2="322" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="342" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="387.5" y="353.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
<foreignObject x="404.00" y="288.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{1}}"></div></foreignObject><foreignObject x="404.00" y="322.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{2}}"></div></foreignObject></g>
<g data-key="bias" data-only="1">
<rect x="520" y="262" width="400" height="120" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="538" y="288" class="cap" text-anchor="start">ЫҒЫСУ ГРАДИЕНТІ</text>
<foreignObject x="538" y="296.16" width="402" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="\partial L/\partial b"></span> = <span data-tex="\partial L/\partial \mathbf{z}"></span> ұяшықтарының қосындысы</span></div></foreignObject>
<text x="538" y="346" class="cap" text-anchor="start">алға көшіру, артқа қосындылау</text>
</g>
<g data-key="rule" data-only="1">
<rect x="520" y="100" width="400" height="120" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="538" y="126" class="cap" text-anchor="start">ТЕКСЕРУ ЕРЕЖЕСІ</text>
<foreignObject x="538" y="134.16" width="391" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\mathbf{w}:\ P\times 1=2\times 1\ \rightarrow\ \nabla_{\mathbf{w}}L:\ P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="538" y="162.16" width="417" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b:\ 1\times 1\ \rightarrow\ \partial L/\partial b:\ 1\times 1"></div></foreignObject>
<text x="538" y="208" class="cap" text-anchor="start">пішіндер сәйкес келмесе, қате формулада</text>
</g>
<text x="40" y="436" class="legend" text-anchor="start">қызыл: болжам мен шындықтың айырмасы · қызғылт сары: қате сигналы · таңқурай түс: градиенттер</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r mm3" data-focus="r">
      <div class="step-kicker">1-қадам · кері өту неден басталады</div>
      <h4>Керегі біреу ғана: <span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span> бағаны</h4>
<p>Тура өту ықтималдықтарды есептеп қойған, белгілемелер белгілі. Логиттер де, сигмоиданың туындысы да енді жеке керек емес: олар 8-бөлімде-ақ қысқарған.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">2-қадам · қате сигналы</div>
      <h4>Шығынның әр логит бойынша туындысы</h4>
<p>Батч бойынша орташалау <span class="math-inline" data-tex="N"></span> санына бөлуді береді. Пішін өзгермейді: қанша болжам болса, сонша туынды бар.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \mathbf{z}} = \frac{1}{N}\,(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p><p>Сызықтық регрессияда бұл жерде <span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf{y}} - \mathbf{y})"></span> тұрған. Екі саны квадраттан шыққан, бізде ол жоқ.</p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">3-қадам · транспонирлеу қайдан шығады</div>
      <h4>Белгілер осін емес, объектілер осін жинау керек</h4>
<p>Қате сигналының биіктігі студенттер санына, яғни <span class="math-inline" data-tex="N"></span> санына тең. Салмақтар градиентінің биіктігі белгілер санына, яғни <span class="math-inline" data-tex="P"></span> санына тең болуы керек. <span class="math-inline" data-tex="N"></span> осін тек бағандар саны <span class="math-inline" data-tex="N"></span> болатын матрица ғана жинай алады, ол <span class="math-inline" data-tex="X^\top"></span>.</p>
<p><span class="math-inline" data-tex="X^\top"></span> матрицасы жолының мағынасы тікелей: бұл барлық студенттің бір белгісі.</p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">4-қадам · салмақтар градиенті</div>
      <h4>Пішіндер сәйкес келіп, <span class="math-inline" data-tex="2 \times  1"></span> бағаны шығады</h4>
<p>Нәтиженің әр ұяшығы барлық студент бойынша қосындыға тең: белгі сол студенттің қате сигналына көбейтіледі. Графта алғанымыздың дәл өзі, тек бүкіл батчқа бірден.</p>
<p><div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{1}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})\\[4pt] [P\times N]\cdot[N\times 1] \rightarrow [P\times 1]\qquad [2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">5-қадам · ығысу градиенті</div>
      <h4>Ығысу барлық жолға бірге тең коэффициентпен кіреді</h4>
<p>Сондықтан белгілермен салмақтайтын ештеңе жоқ, қате сигналдарының қосындысы ғана қалады. Тура өтуде <span class="math-inline" data-tex="b"></span> жолдарға көшірілген еді, мұнда сол көшіру қосындылауға айналды, бұл әрқашан осылай болады.</p>
<p><div class="math-display" data-tex="\begin{gathered}\frac{\partial L}{\partial b} = \frac{1}{N}\sum_{n=1}^{N} (\hat y_n - y_n)\\[4pt] [1\times N]\cdot[N\times 1] \rightarrow [1\times 1]\qquad [1\times 4]\cdot[4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="nab bias rule" data-focus="rule">
      <div class="step-kicker">6-қадам · өзіңізді қалай тексересіз</div>
      <h4>Градиенттің пішіні параметрдің пішінін қайталайды</h4>
<p>Тексеру екеу. Біріншісі: әр көбейтіндіде ішкі өлшемдер сәйкес келеді. Екіншісі: градиенттің пішіні параметрдің пішініне тең, салмақтарда ол <span class="math-inline" data-tex="P \times  1"></span> <span class="math-inline" data-tex="(2 \times  1)"></span>, ығысуда <span class="math-inline" data-tex="1 \times  1"></span>. Салмақтар градиентінің пішіні <span class="math-inline" data-tex="N \times  1"></span> немесе <span class="math-inline" data-tex="1 \times  P"></span> болып шықса, туындыда қате бар, ондай градиентті <span class="math-inline" data-tex="\mathbf{w}"></span> векторынан шегеру мүмкін емес.</p>
<p>Логистикалық регрессияның бүкіл кері өтуі бір азайтуға, матрицаны бағанға бір рет көбейтуге және сол бағанды бір рет қосындылауға келіп тіреледі.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішін</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></td><td>ықтималдықтар мен белгілемелер айырмасы</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial \mathbf{z}"></span></td><td>қате сигналы, пішіні өзгермейді</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="X^\top"></span></td><td>бүйіріне жатқызылған белгілер</td><td><span class="math-inline" data-tex="P \times  N"></span></td><td><span class="math-inline" data-tex="2 \times  4"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}}L"></span></td><td>салмақтар градиенті</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial b"></span></td><td>ығысу градиенті</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> градиенттің пішіні әрқашан не бойынша дифференциалдасақ, соның пішініндей. <span class="math-inline" data-tex="\mathbf{w}"></span> пішіні <span class="math-inline" data-tex="P\times 1"></span> (мысалда <span class="math-inline" data-tex="2\times 1"></span>), градиентінікі де сондай; <span class="math-inline" data-tex="b"></span> бір сан, туындысы да бір сан. Пішіндер сәйкес келмесе, қате деректерде емес, формуланы қорытуда.
</div>

---

## 10-бөлім. Кері өтуге сандарды қоямыз

<p>
  Барлық шама 7-бөлімде есептеліп қойған. Ықтималдықтар дайын баған болып тұр, белгілемелер белгілі, белгілер матрицасы өзгерген жоқ: кері өту тура өтудің нәтижелерін толық қайта пайдаланады.
</p>

<pre><code>def backward(X, y, yhat):
    g  = (yhat - y) / len(y)  # қате сигналы, [4,1]
    dw = X.T @ g              # [2,4]·[4,1] → [2,1]
    db = g.sum()              # бір сан
    return dw, db</code></pre>

<p>Артқа қарай қандай сандар шығатынын қадамдап қарайық.</p>

<div class="stage" id="stageBX" tabindex="0">
  <div class="stage-figure">
<svg id="bx" viewBox="0 0 960 430" role="img" aria-label="Сандармен кері өту және градиентті тексеру">
  <style>
    #bx { font-family: Helvetica, Arial, sans-serif; }
    #bx .lbl { font-size: 16px; fill: #111111; }
    #bx .cap { font-size: 13px; fill: #5E5850; }
    #bx .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #bx .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bx .val { font-size: 14px; fill: #111111; }
    #bx .mm  { font-size: 12px; fill: #5E5850; }
    #bx .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">кері өту тура өту аяқталған бағаннан басталады</text>
<g data-key="r">
<rect x="60" y="96" width="84" height="104" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="60" y1="122" x2="144" y2="122" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="148" x2="144" y2="148" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="174" x2="144" y2="174" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="102" y="114" text-anchor="middle" font-size="14" fill="#111111">0,2891</text>
<text x="102" y="140" text-anchor="middle" font-size="14" fill="#111111">−0,2689</text>
<text x="102" y="166" text-anchor="middle" font-size="14" fill="#111111">0,3543</text>
<text x="102" y="192" text-anchor="middle" font-size="14" fill="#111111">−0,7858</text>
<foreignObject x="17" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="49.5" y="197.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="156" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="176.5" y="118.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{1}{4}"></div></foreignObject>
<foreignObject x="220" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
</g>
<g data-key="sig">
<rect x="280" y="96" width="84" height="104" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="280" y1="122" x2="364" y2="122" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="148" x2="364" y2="148" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="174" x2="364" y2="174" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="322" y="114" text-anchor="middle" font-size="14" fill="#111111">0,0723</text>
<text x="322" y="140" text-anchor="middle" font-size="14" fill="#111111">−0,0672</text>
<text x="322" y="166" text-anchor="middle" font-size="14" fill="#111111">0,0886</text>
<text x="322" y="192" text-anchor="middle" font-size="14" fill="#111111">−0,1965</text>
<foreignObject x="237" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="269.5" y="197.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
</g>
<g data-key="XT">
<path d="M 320 218 C 318 250 318 276 332 288" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bx-arw)"/>
<text x="436" y="246" class="cap" text-anchor="start">сол баған</text>
<rect x="70" y="280" width="200" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="120" y1="280" x2="120" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="170" y1="280" x2="170" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="220" y1="280" x2="220" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="314" x2="270" y2="314" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="95" y="302" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<text x="145" y="302" text-anchor="middle" font-size="14" fill="#111111">4,0</text>
<text x="195" y="302" text-anchor="middle" font-size="14" fill="#111111">3,0</text>
<text x="245" y="302" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<text x="95" y="336" text-anchor="middle" font-size="14" fill="#111111">0,5</text>
<text x="145" y="336" text-anchor="middle" font-size="14" fill="#111111">0,2</text>
<text x="195" y="336" text-anchor="middle" font-size="14" fill="#111111">1,0</text>
<text x="245" y="336" text-anchor="middle" font-size="14" fill="#111111">0,9</text>
<foreignObject x="85" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="135" y="345.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
</g>
<g data-key="sig2">
<foreignObject x="270" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="336" y="258" width="84" height="112" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="336" y1="286" x2="420" y2="286" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="314" x2="420" y2="314" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="342" x2="420" y2="342" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="378" y="277" text-anchor="middle" font-size="14" fill="#111111">0,0723</text>
<text x="378" y="305" text-anchor="middle" font-size="14" fill="#111111">−0,0672</text>
<text x="378" y="333" text-anchor="middle" font-size="14" fill="#111111">0,0886</text>
<text x="378" y="361" text-anchor="middle" font-size="14" fill="#111111">−0,1965</text>
<foreignObject x="293" y="229.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="325.5" y="367.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
</g>
<g data-key="nab">
<foreignObject x="426" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="492" y="280" width="94" height="68" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="492" y1="314" x2="586" y2="314" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="539" y="302" text-anchor="middle" font-size="14" fill="#111111">−0,2516</text>
<text x="539" y="336" text-anchor="middle" font-size="14" fill="#111111">−0,0655</text>
<foreignObject x="454" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="499.5" y="345.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="hl" data-only="1">
<rect x="70" y="280" width="200" height="34" fill="#C30B0A" opacity="0.12"/>
<rect x="70" y="280" width="200" height="34" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="336" y="258" width="84" height="112" fill="#C30B0A" opacity="0.12"/>
<rect x="336" y="258" width="84" height="112" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="492" y="280" width="94" height="34" fill="#C30B0A" opacity="0.14"/>
<rect x="492" y="280" width="94" height="34" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="bias" data-only="1">
<rect x="646" y="258" width="274" height="112" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="664" y="284" class="cap" text-anchor="start">ЫҒЫСУ ГРАДИЕНТІ</text>
<foreignObject x="664" y="292.16" width="469" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="0{,}0723 - 0{,}0672 + 0{,}0886 - 0{,}1965"></div></foreignObject>
<foreignObject x="664" y="320.16" width="235" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:700" data-tex="\partial L/\partial b = -0{,}1028"></div></foreignObject>
</g>
<g data-key="chk" data-only="1">
<rect x="646" y="96" width="274" height="104" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="664" y="122" class="cap" text-anchor="start">САНДЫҚ ТЕКСЕРУ</text>
<foreignObject x="664" y="114.96" width="326" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\dfrac{L(\mathbf{w}+\varepsilon) - L(\mathbf{w}-\varepsilon)}{2\varepsilon}"></div></foreignObject>
<text x="664" y="180" class="val" text-anchor="start">сол үш сан</text>
</g>
<text x="40" y="416" class="legend" text-anchor="start">таңқурай түс: жол, баған және солар беретін ұяшық · жасыл: тәуелсіз тексеру</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r mm3" data-focus="r">
      <div class="step-kicker">1-қадам · болжам мен шындықтың айырмасы</div>
      <h4>Ештеңені қайта есептеудің қажеті жоқ</h4>
<p><b>Тура өтуден алынғаны.</b> Ықтималдықтар 0,2891; 0,7311; 0,3543 және 0,2142, белгілемелер 0, 1, 0 және 1 болған. Ұяшық бойынша азайтамыз.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} = (0{,}2891;\ -0{,}2689;\ 0{,}3543;\ -0{,}7858)^\top \in \mathbb{R}^{4\times 1}"></div></p><p>Таңбасы тікелей оқылады: плюс болса, модель шансты асырып, минус болса, кемітіп көрсеткен.</p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">2-қадам · қате сигналы</div>
      <h4>Батч көлеміне бөлеміз</h4>
<p><b>Қате сигналы.</b> <span class="math-inline" data-tex="1/N = 1/4 = 0{,}25"></span> санына көбейтеміз. Бұл бағанмен басқа ештеңе істелмейді: сигмоиданың туындысы қысқарып кеткен.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \mathbf{z}} = 0{,}25\cdot(\hat{\mathbf{y}} - \mathbf{y}) = (0{,}0723;\ -0{,}0672;\ 0{,}0886;\ -0{,}1965)^\top"></div></p><p>Ең үлкен ұяшық төртінші студентте, болжамға қарамастан тапсырған сол студентте.</p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">3-қадам · транспонирлеу</div>
      <h4>Бүйіріне бұрылған сол матрица</h4>
<p><b>Бүйіріне бұрылған сол кесте.</b> <span class="math-inline" data-tex="X^\top"></span> матрицасының бірінші жолында төрт студенттің сағаттары, екіншісінде босатқан сабақтары тұр. Бірде-бір сан өзгерген жоқ, тек осьтердің реті өзгерді.</p>
<p><div class="math-display" data-tex="X^\top = \begin{bmatrix}2{,}0 &amp; 4{,}0 &amp; 3{,}0 &amp; 2{,}0\\0{,}5 &amp; 0{,}2 &amp; 1{,}0 &amp; 0{,}9\end{bmatrix} \in \mathbb{R}^{2\times 4}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab hl mm5" data-focus="hl">
      <div class="step-kicker">4-қадам · сағат салмағы</div>
      <h4>Төрт көбейтінді және олардың қосындысы</h4>
<p><b>Градиенттің бірінші ұяшығы.</b> Таңқурай түспен оны беретіндер белгіленген: сағат жолы, қате сигналының бүкіл бағаны және нәтиже ұяшығы.</p>
<p><div class="math-display" data-tex="\begin{gathered}[2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\\[4pt] 2{,}0\cdot 0{,}0723 + 4{,}0\cdot(-0{,}0672) + 3{,}0\cdot 0{,}0886 + 2{,}0\cdot(-0{,}1965) = -0{,}2516\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">5-қадам · босатқан сабақ салмағы</div>
      <h4>Босатқан сабақ жолы сол бағанға көбейтіледі</h4>
<p><b>Екінші ұяшық.</b> Сол амал босатқан сабақ жолымен орындалады.</p>
<p><div class="math-display" data-tex="0{,}5\cdot 0{,}0723 + 0{,}2\cdot(-0{,}0672) + 1{,}0\cdot 0{,}0886 + 0{,}9\cdot(-0{,}1965) = -0{,}0655"></div></p><p>Екі туынды да теріс, демек түсу қадамы екі салмақты да арттырады. Босатқан сабақ салмағы үшін бұл нөлге қарай жылжу: сабақ босатып жүріп, бәрібір тапсырған бір студенттің кесірінен батч сабақ босатқаны үшін айыппұлды жұмсартуды талап етеді.</p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">6-қадам · ығысу</div>
      <h4>Қате сигналдарының қосындысы</h4>
<p><b>Ығысу градиенті.</b> Сол бағанның жай қосындысы: салмақтайтын ештеңе жоқ.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial b} = 0{,}0723 - 0{,}0672 + 0{,}0886 - 0{,}1965 = -0{,}1028"></div></p><p>Ол да теріс: осы батчта модель тапсыру шансын орта есеппен кемітіп көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="nab bias chk" data-focus="chk">
      <div class="step-kicker">7-қадам · тексеру</div>
      <h4>Салмақты жылжытып, шығынға қарау</h4>
<p><b>Формуласыз тексеру.</b> Туындыны тікелей бағалауға болады: бір параметрді екі жаққа <span class="math-inline" data-tex="10^{-6}"></span> шамасына өзгертіп, шығынды екі рет есептейміз де, айырманы екі еселенген өсімшеге бөлеміз. Бұл кезде формулалар мүлде қолданылмайды.</p>
<p>Үш сан да аналитикалық мәндермен сәйкес келеді. Қолмен қорытылған кез келген кері өтуді осылай тексерген жөн: ол көзге көрінбейтін қателерді ұстайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Таңбаларды қалай оқу керек:</strong> үш туындының да таңбасы минус, демек үш санның кез келгенін арттыру шығынды азайтады, түсу қадамы олардың әрқайсысын арттырады. Босатқан сабақ салмағы үшін бұл нөлге қарай жылжу: батч сабақ босатқаны үшін айыппұлды жұмсартуды сұрайды. Кіші батчта типтік емес бір студент бүкіл белгіні теріс бұрып жібереді, мұны тек көбірек объект бойынша орташалау түзетеді.
</div>

<div class="callout-yellow">
  <strong>Сандық тексеру қай жерде жарамай қалады:</strong> ол функцияның тегістігіне сүйенеді. Логистикалық регрессияда қиындық жоқ: шығын барлық жерде тегіс. Бірақ ReLU немесе модуль пайда болса, сыну нүктесінде <span class="math-inline" data-tex="\varepsilon"></span> тым үлкен болғанда сандық туынды қате мән береді, ал тым кіші болғанда оны машиналық дәлдік жояды. Қолайлы аралық: <span class="math-inline" data-tex="10^{-6}"></span> мен <span class="math-inline" data-tex="10^{-4}"></span> арасы.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> логистикалық регрессияның кері өтуі бір азайтуға, <span class="math-inline" data-tex="X^\top"></span> матрицасын бағанға бір рет көбейтуге және сол бағанды бір рет қосындылауға келіп тіреледі. Бұл үш код жолы, үшеуі де осы мақалада туындының анықтамасынан қорытылған.
</div>

---

## 11-бөлім. Градиент дайын, енді түсуді құрамыз

<p>
  Қолымызда үш сан бар: −0,2516, −0,0655 және −0,1028. Таңба шығынның қай бағытта өсетінін айтады, демек қарсы бағытта жүру керек. Енді қаншалықты алыс жүретінімізді шешу қалды.
</p>

<p>
  Туынды шығынның шексіз аз жылжудағы өзгерісін ғана сипаттайды. Сызықтық жуықтаудың қай жерде жарамай қалатынын ол білмейді, сондықтан градиентті кішкене көбейткішке көбейтеді. Ол оқыту жылдамдығы деп аталады, бүкіл циклде қолмен таңдауға тура келетін жалғыз сан осы.
</p>

<p><div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p>

<p>Біз тұрған нүктеден жасалған бір қадамның не беретінін қадамдап қарайық.</p>

<div class="stage" id="stageGD" tabindex="0">
  <div class="stage-figure">
<svg id="gd" viewBox="0 0 960 410" role="img" aria-label="Градиенттік түсу қадамы және шығынның қадам ұзындығына тәуелділігі">
  <style>
    #gd { font-family: Helvetica, Arial, sans-serif; }
    #gd .lbl { font-size: 16px; fill: #111111; }
    #gd .cap { font-size: 13px; fill: #5E5850; }
    #gd .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #gd .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #gd .val { font-size: 14px; fill: #111111; }
    #gd .mm  { font-size: 12px; fill: #5E5850; }
    #gd .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="gd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="gd-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="gd-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>

<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>студенттер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>логит <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>ықтималдық <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<foreignObject x="270" y="41.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>градиент бағытты, <span data-tex="\eta"></span> қадам ұзындығын береді</span></div></foreignObject>
<g data-key="w0">
<rect x="78" y="118" width="72" height="70" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="78" y1="153" x2="150" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="114" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0,8</text>
<text x="114" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−1,0</text>
<foreignObject x="29" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="79" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="gr">
<foreignObject x="156" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<foreignObject x="180.5" y="137.04" width="79" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\eta\,\cdot"></div></foreignObject>
<rect x="252" y="118" width="106" height="70" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="252" y1="153" x2="358" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="305" y="140.5" text-anchor="middle" font-size="14" fill="#111111">−0,2516</text>
<text x="305" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0,0655</text>
<foreignObject x="220" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="265.5" y="185.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="w1">
<foreignObject x="370" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="434" y="118" width="100" height="70" rx="2" fill="#C29E08" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="434" y1="153" x2="534" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="484" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0,9258</text>
<text x="484" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0,9672</text>
<foreignObject x="399" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="274" y="185.48" width="420" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" ><span>қадамнан кейінгі <span data-tex="\mathbf{w}"></span></span></div></foreignObject>
</g>
<g data-key="bs" data-only="1">
<rect x="60" y="250" width="490" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
<text x="78" y="276" class="cap" text-anchor="start">ЫҒЫСУ ДА СОЛ ЕРЕЖЕМЕН ЖАҢАРАДЫ</text>
<foreignObject x="78" y="284.16" width="508" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b \leftarrow -2{,}0 - 0{,}5\cdot(-0{,}1028) = -1{,}9486"></div></foreignObject>
<foreignObject x="78" y="313.72" width="862" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="b"></span> үшін бөлек формула жоқ: ол да сондай параметр</span></div></foreignObject>
</g>
<g data-key="pl" data-only="1">
<rect x="586" y="96" width="340" height="266" rx="12" fill="#FFFFFF" stroke="#E4E1D7" stroke-width="1.3"/>
<text x="602" y="116" class="cap" text-anchor="start">бір қадамнан кейінгі батч шығыны</text>
<line x1="620.0" y1="320.0" x2="902.0" y2="320.0" stroke="#8A847B" stroke-width="1.4"/>
<line x1="620.0" y1="130.0" x2="620.0" y2="320.0" stroke="#8A847B" stroke-width="1.4"/>
<polyline points="620.0,252.7 648.2,278.4 676.4,295.6 704.6,304.3 732.8,304.6 761.0,296.9 789.2,281.0 817.4,257.4 845.6,226.0 873.8,187.8 902.0,142.1" fill="none" stroke="#3576C0" stroke-width="2.4"/>
<line x1="620.0" y1="252.7" x2="902.0" y2="252.7" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="626" y="246.7" class="cap" text-anchor="start">бұрын 0,6582</text>
<foreignObject x="620" y="317.72" width="105" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0"></div></foreignObject>
<foreignObject x="775" y="317.72" width="131" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="\eta = 1{,}5"></div></foreignObject>
<circle cx="714.0" cy="305.4" r="5" fill="#73B222"/>
<foreignObject x="735" y="295.72" width="248" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0{,}5 \rightarrow  0{,}6377"></div></foreignObject>
</g>
<g data-key="bad" data-only="1">
<circle cx="902.0" cy="142.1" r="6" fill="#C30B0A"/>
<foreignObject x="630" y="129.72" width="248" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="\eta = 1{,}5 \rightarrow  0{,}7013"></div></foreignObject>
</g>
<text x="40" y="396" class="legend" text-anchor="start">жасыл: қадам нәтижесі · қызыл: градиент және жағдайды нашарлататын қадам</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="w0 gr mm5" data-focus="w0 gr">
      <div class="step-kicker">1-қадам · қолымызда не бар</div>
      <h4>Салмақтар мен градиенттің пішіні бірдей</h4>
<p>Кері өтуден кейін бізде пішіні <span class="math-inline" data-tex="P \times  1"></span>, мысалда <span class="math-inline" data-tex="2 \times  1"></span> болатын екі баған бар: салмақтардың өзі және олардың туындылары. Әрі қарай тек арифметика.</p>
<p><div class="math-display" data-tex="[P\times 1] - \eta\,[P\times 1] = [P\times 1]\qquad [2\times 1] - \eta\,[2\times 1] = [2\times 1]"></div></p>
<p>Градиенттің пішіні <span class="math-inline" data-tex="1 \times  P"></span> <span class="math-inline" data-tex="(1 \times  2)"></span> болса, бұл жол жай ғана орындалмас еді. Градиенттегі транспонирлеу пішіндер сәйкес келуі үшін тұр.</p>
    </div>
    <div class="step-panel" data-on="w0 gr mm5" data-focus="gr">
      <div class="step-kicker">2-қадам · неге минус</div>
      <h4>Градиент шығынның қайда өсетінін көрсетеді</h4>
<p>−0,2516 туындысы <span class="math-inline" data-tex="w_1"></span> артқанда шығын азаятынын білдіреді. Демек градиентке қарсы жүру, яғни градиентті шегеру керек.</p>
<p><div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p>
    </div>
    <div class="step-panel" data-on="w0 gr w1 mm5" data-focus="w1">
      <div class="step-kicker">3-қадам · жаңа салмақтар</div>
      <h4>Әр ұяшық тәуелсіз өзгереді</h4>
<p><div class="math-display" data-tex="0{,}8 - 0{,}5\cdot(-0{,}2516) = 0{,}9258, \qquad -1{,}0 - 0{,}5\cdot(-0{,}0655) = -0{,}9672"></div></p><p>Сағат салмағы 0,126-ға өсті, босатқан сабақ салмағы бар болғаны 0,033-ке жылжыды: оның градиенті төрт есе кіші еді.</p>
    </div>
    <div class="step-panel" data-on="w1 bs mm5" data-focus="bs">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4><span class="math-inline" data-tex="b"></span> сол код жолымен жаңарады</h4>
<p>Ығысуға арналған ерекше ереже жоқ, кодта ол әдетте бөлек айнымалы етіп те шығарылмайды.</p>
<p>Қадамнан кейін батч шығыны 0,6582-ден 0,6377-ге түседі.</p>
    </div>
    <div class="step-panel" data-on="w1 bs pl" data-focus="pl">
      <div class="step-kicker">5-қадам · қадам қаншалықты ұзын болуы керек</div>
      <h4>Қадамнан кейінгі шығын <span class="math-inline" data-tex="\eta"></span> шамасына монотонды тәуелді емес</h4>
<p><span class="math-inline" data-tex="\eta = 0{,}5"></span> болғанда шығын 0,6582-ден 0,6377-ге түседі. Ең жақсы жалғыз қадам мұнда 0,53 шамасында, ол 0,6376 береді: <span class="math-inline" data-tex="\eta = 0{,}5"></span> болғандағыдан 0,0001-ге жақсы.</p>
<p>Оның соңынан қуудың қажеті жоқ: келесі қадам бәрібір басқа нүктеден жасалады.</p>
    </div>
    <div class="step-panel" data-on="pl bad" data-focus="bad">
      <div class="step-kicker">6-қадам · қадам бәрін бұзғанда</div>
      <h4>Шектен асқанда шығын өсе бастайды</h4>
<p><span class="math-inline" data-tex="\eta = 1{,}5"></span> болғанда қадамнан кейінгі шығын 0,7013-ке тең, бұл қадамға дейінгіден нашар. Бағыт дұрыс болған, ұзындығы дұрыс емес.</p>
<p>Шек дәл есептеледі: ол екінші туындылар матрицасының ең үлкен меншікті мәніне кері шаманың екі еселенгені. Бұл батчта ол 1,0350-ге, бүкіл оқыту жиынында 0,7340-қа тең: <span class="math-inline" data-tex="\eta = 0{,}5"></span> болғанда шығын 3000 қадамда 0,2709-ға жетеді, ал <span class="math-inline" data-tex="\eta = 2"></span> болғанда тек 0,2941-ге дейін түседі, дәлдік 0,8867-ге төмендейді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>Шығын мен дәлдік әртүрлі бағытта өзгеруі мүмкін.</strong> Осы батчта <span class="math-inline" data-tex="\eta = 1"></span> алыңыз: шығын 0,6530 болады, яғни бастапқы 0,6582-ден жақсы. Ал дұрыс жауаптар үлесі 0,75-тен 0,50-ге түседі: үшінші студент 0,5 шегінен асып, тапсырмаса да «тапсырады» деп аталады. Түсу өзіне берілген шаманы оңтайландырады, ал дәлдік ондай шама емес: оның туындысы барлық жерде дерлік нөлге тең, сондықтан ол бойынша оқыту мүмкін емес.
</div>

<p>
  Әрі қарай цикл қайталанады: жаңа тура өту, жаңа шығын, жаңа градиент. Барлық 150 студентте <span class="math-inline" data-tex="\eta = 0{,}5"></span> болғанда шығын бірінші қадамда 0,3828-ден 0,3627-ге түседі, отызыншы қадамда 0,3223-ке, үш мыңыншы қадамда 0,2709-ға жетеді. Параметрлер сонда <span class="math-inline" data-tex="\mathbf{w} = (2{,}3049;\ -3{,}4718)^\top"></span> және <span class="math-inline" data-tex="b = -4{,}8372"></span> мәндеріне келеді.
</p>

<p>
  Дәлдік басқаша өзгереді: бірінші қадамнан кейін шығын азайса да, ол 0,90-нан 0,86-ға түседі, ал он қадамнан кейін 0,90-ға қайтады.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> бағытты кері өту береді, ұзындықты өзіңіз таңдайсыз. Бағыттағы қате модельді басқа жаққа апарады, тым ұзын қадам шығынды өсіреді, тым қысқа қадам жай ғана уақыт алады. Дәлдіктің өсуіне бұлардың ешқайсысы кепілдік бермейді: түсу шығынды азайтады, ал дәлдік соның соңынан ғана өзгереді.
</div>

---

## 12-бөлім. Кестеден кодқа: бір нәрсенің үш нұсқасы

<p>
  Бүкіл математиканы кодқа жинаймыз. Нақты жобаларда деректерді CSV-ден оқиды, дерекқордан жүктейді немесе API арқылы алады. Мұнда кестеден оқытылған модельге дейінгі жолды әр қадамда бақылауға болатындай етіп, шағын жиынды кодтың өзінде қалдырамыз.
</p>

### Деректер: тізім → pandas → NumPy

<p>
  Деректерді pandas кестесінде ұстап, NumPy-ға тек модельге керек бағандарды ауыстырған ыңғайлы: <span class="math-inline" data-tex="X"></span> белгілері мен <span class="math-inline" data-tex="\mathbf{y}"></span> белгілемелері.
</p>

<pre><code>import numpy as np
import pandas as pd

# 1-қадам. Шикі деректер, бағалар тізімінен жүктелгендей.
# Әр студент бір сөздік; практикада мұнда CSV не дерекқор жолдары тұрар еді.
records = [
    {"name": "Аружан",  "hours": 20, "missed": 5,  "passed": 0},
    {"name": "Данияр",  "hours": 40, "missed": 2,  "passed": 1},
    {"name": "Мария",   "hours": 30, "missed": 10, "passed": 0},
    {"name": "Тимур",   "hours": 20, "missed": 9,  "passed": 1},
    # ... оқыту жиынында барлығы 150 жол
]

# 2-қадам. pandas-қа саламыз: енді бұл үйреншікті кесте.
df = pd.DataFrame(records)
print(df.head())
print(df.groupby("passed")[["hours", "missed"]].mean())   # кластар айырмасына қарау

# 3-қадам. NumPy-ға тек керек бағандарды аламыз: X белгілері мен y белгілемелері.
X = df[["hours", "missed"]].to_numpy(dtype=float)   # (n, 2)
y = df["passed"].to_numpy(dtype=float)              # (n,)</code></pre>

<div class="callout-blue">
  <strong>Белгілерді неге онға бөледі:</strong> сағат ондықпен, босатқан сабақ бірлікпен өлшенеді. Сол күйінде қалдырса, тек өлшем бірлігінің кесірінен бір белгінің градиенті шамамен он есе үлкен болады да, рұқсат етілген түсу қадамы жүз есеге жуық кішірейеді: 0,7340 орнына 0,0078. Бір масштабқа келтіру орнықтылықты арттырудың басқа тәсілдерінен арзанға түседі.
</div>

<pre><code># Масштабтау: сағат ондаған сағатпен, босатқан сабақ ондықпен.
# Мақалада x1 және x2 деп жазылғанның дәл өзі.
X = X / np.array([10.0, 10.0])

# Жалпырақ тәсіл: орташасы 0, шашырауы 1 болатын стандарттау:
# X = (X - X.mean(axis=0)) / X.std(axis=0)</code></pre>

### 1-нұсқа. NumPy-дағы жай функциялар

<p>
  Бұл 6–11-бөлімдердегі математиканың өзі: модель матрицалық көбейту мен сигмоидаға, оқыту forward → loss → backward → update цикліне келіп тіреледі. Мұндағы әр жол жоғарыда қолмен қорытылған.
</p>

<pre><code>def sigmoid(z):
    return 1 / (1 + np.exp(-z))

def forward(X, w, b):                  # FORWARD: ŷ = σ(X · w + b)
    return sigmoid(X @ w + b)          # [n,2]·[2,1] → [n,1]

def log_loss(yhat, y):                 # LOSS: дұрыс жауап ықтималдығының орташа −ln мәні
    return -np.mean(y * np.log(yhat) + (1 - y) * np.log(1 - yhat))

def gradients(X, y, yhat):             # BACKWARD: 9-бөлімде қорытылған
    g = (yhat - y) / len(y)            # қате сигналы, [n]
    return X.T @ g, g.sum()            # ∂L/∂w: [2], ∂L/∂b: сан

w = np.array([0.8, -1.0])              # 7-бөлімдегі бастапқы жорамал
b = -2.0
eta = 0.5                              # learning rate, қадам ұзындығы

for step in range(3000):               # төрт әрекеттен тұратын сол цикл
    yhat = forward(X, w, b)
    dw, db = gradients(X, y, yhat)
    w -= eta * dw                      # UPDATE: θ ← θ − η · ∂L/∂θ
    b -= eta * db

print(np.round(w, 4), round(b, 4))     # [ 2.3049 -3.4718] -4.8372
print(round(log_loss(forward(X, w, b), y), 4))   # 0.2709</code></pre>

### Шығынды логиттер арқылы орнықты есептеу

<p>
  <code>np.log(sigmoid(z))</code> бар қарапайым формула логиттің модулі үлкен болғанда бұзылады: <span class="math-inline" data-tex="z \ge 37"></span> болғанда float64-тегі сигмоида бірге дейін дөңгелектеніп, <span class="math-inline" data-tex="\ln(1-\hat y)"></span> минус шексіздік береді, ал <span class="math-inline" data-tex="z \le -710"></span> болғанда <span class="math-inline" data-tex="\ln\hat y"></span> мәнімен де сол болады. Мұны <span class="math-inline" data-tex="y"></span> айнымалысының екі мәнін де қойып тексеруге болатын тепе-теңдік түзетеді:
</p>

<p><div class="math-display" data-tex="\ell = \ln\bigl(1 + e^{z}\bigr) - y\,z"></div></p>

<pre><code>def log_loss_stable(z, y):             # z: ықтималдықтар емес, логиттер
    return np.mean(np.logaddexp(0, z) - y * z)

# np.logaddexp(0, z) функциясы ln(1 + e^z) мәнін толып кетусіз есептейді;
# PyTorch-тағы BCEWithLogitsLoss пен sklearn-дегі LogisticRegression де солай есептейді.</code></pre>

### Градиентті формуласыз тексеру

<p>
  Қолмен қорытылған backward-қа сенбес бұрын оны сандық туындымен салыстырған жөн. Тәсіл әмбебап, кез келген модельге жарайды.
</p>

<pre><code>def numeric_grad(X, y, w, b, eps=1e-6):
    L = lambda w, b: log_loss(forward(X, w, b), y)
    g = np.zeros_like(w)
    for p in range(len(w)):
        e = np.zeros_like(w); e[p] = eps
        g[p] = (L(w + e, b) - L(w - e, b)) / (2 * eps)
    gb = (L(w, b + eps) - L(w, b - eps)) / (2 * eps)
    return g, gb
</code></pre>

### Неге мұнда ең кіші квадраттардағыдай формула жоқ

<p>
  Сызықтық регрессияда минимум бір жолмен табылады: <span class="math-inline" data-tex="\mathbf{w} = (X^\top X)^{-1}X^\top\mathbf{y}"></span>. Мұнда олай болмайды. Градиентті нөлге теңестірсек, мынаны аламыз
</p>

<p><div class="math-display" data-tex="X^\top\bigl(\sigma(X\mathbf{w} + b) - \mathbf{y}\bigr) = \mathbf{0}"></div></p>

<p>
  ал бұл теңдеу <span class="math-inline" data-tex="\mathbf{w}"></span> бойынша сызықтық емес: салмақтар сигмоиданың ішінде тұр, оларды сыртқа шығару мүмкін емес. Минимум бар болса, оны тек итерациямен табады: біздегідей градиенттік түсумен немесе статистикада IRLS деп аталатын Ньютон әдісімен. Кітапханалар да итерациямен есептейді: <code>sklearn</code> әдепкіде <span class="math-inline" data-tex="L"></span>-BFGS қолданады.
</p>

<pre><code>from sklearn.linear_model import LogisticRegression

# C=1e6 регуляризацияны іс жүзінде өшіреді, әйтпесе sklearn басқа есепті шешеді
clf = LogisticRegression(C=1e6, max_iter=1000).fit(X, y)
print(clf.coef_, clf.intercept_, clf.n_iter_)
# sklearn, 13 итерация:       w = [2.3051, -3.4716], b = -4.8380
# біздің түсу, 3000 қадам:   w = [2.3049, -3.4718], b = -4.8372</code></pre>

<div class="callout-red">
  <strong>Кластар түзумен бөлінсе, минимум болмайды.</strong> Түзу қатесіз бөлетін төрт объект алып, түсуді іске қосыңыз: шығын төмендей береді, ал салмақтар векторының ұзындығы тоқтаусыз өседі. Осындай бір мысалда <span class="math-inline" data-tex="\|\mathbf{w}\|"></span> жүз қадамнан кейін 2,27-ге, мың қадамнан кейін 4,13-ке, он мыңнан кейін 6,59-ға, жүз мыңнан кейін 9,21-ге тең, ал шығын 0,000194-ке жетіп, әлі де азаяды. Модель сенімділігін шексіз арттыра береді, өйткені ол үшін ештеңе жазаламайды. Сондықтан <code>sklearn</code> кітапханасында регуляризация әдепкіде қосулы, оны жоғарыдағы мысалдағыдай тек екі сандық әдісті салыстыру үшін ғана өшірген жөн.
</div>

<p>
  Төрт студенттен тұратын батчымыз түзумен бөлінбейді, сондықтан оның минимумы бар: түсу <span class="math-inline" data-tex="\mathbf{w} = (0{,}52;\ -1{,}46)^\top"></span> және <span class="math-inline" data-tex="b = -0{,}45"></span> болғанда 0,6278 шығынында тоқтайды. Себебі белгілер жазықтығында көрінеді: тапсырған 2 және 4-студенттерді қосатын кесінді тапсырмаған 1 және 3-студенттерді қосатын кесіндіні қиып өтеді. Кластарды бөлетін түзу әр кесіндіні тұтасымен өз жағында қалдыруы керек еді, ал қиылысу нүктесінде бұл мүмкін емес.
</p>

### 2-нұсқа. Сол код, бірақ класс түрінде

<p>
  Математика өзгермейді: сол forward, loss, градиенттер мен қадам бір класқа жиналады. Бұл кітапханалардағы модельдердің құрылысына көшу.
</p>

<pre><code>class LogisticRegressionScratch:
    def __init__(self, n_features):
        self.w = np.zeros(n_features)      # белгілердің салмақтары
        self.b = 0.0                       # ығысу

    def forward(self, X):                  # FORWARD
        return sigmoid(X @ self.w + self.b)

    def loss(self, yhat, y):               # LOSS
        return -np.mean(y * np.log(yhat) + (1 - y) * np.log(1 - yhat))

    def backward(self, X, y, yhat):        # BACKWARD
        g = (yhat - y) / len(y)
        self.dw = X.T @ g
        self.db = g.sum()

    def step(self, eta):                   # UPDATE
        self.w -= eta * self.dw
        self.b -= eta * self.db

    def fit(self, X, y, eta=0.5, epochs=3000):
        for _ in range(epochs):
            yhat = self.forward(X)
            self.backward(X, y, yhat)
            self.step(eta)

    def predict(self, X, threshold=0.5):   # шешім тек осы жерде пайда болады
        return (self.forward(X) >= threshold).astype(int)

model = LogisticRegressionScratch(n_features=2)
model.fit(X, y)
print(np.round(model.w, 4), round(model.b, 4))</code></pre>

### 3-нұсқа. PyTorch және autograd

<p>
  Цикл сол күйінде қалады, бірақ градиенттерді қолмен қорытудың орнына <code>loss.backward()</code> шақырылады. PyTorch 8-бөлімдегідей есептеу графын құрады да, локал туындыларды көбейте отырып, оны кері ретпен өтеді. <code>BCEWithLogitsLoss</code> шығынды бірден логиттен есептейді, сондықтан мұндай графта сигмоида түйіні жоқ, ал логит бойынша туынды сол күйінде шығады: <span class="math-inline" data-tex="\hat y - y"></span>.
</p>

<pre><code>import torch
import torch.nn as nn

Xt = torch.tensor(X, dtype=torch.float32)
yt = torch.tensor(y, dtype=torch.float32).unsqueeze(1)

model = nn.Linear(2, 1)                    # MODEL: logits = X·w + b
loss_fn = nn.BCEWithLogitsLoss()           # LOSS: сигмоида + log loss, орнықты
opt = torch.optim.SGD(model.parameters(), lr=0.5)   # UPDATE

for step in range(3000):
    logits = model(Xt)                     # FORWARD
    loss = loss_fn(logits, yt)             # LOSS
    opt.zero_grad()                        # алдыңғы градиенттерді нөлдеу
    loss.backward()                        # BACKWARD: формулаларымыздың орнына
    opt.step()                             # UPDATE

probs = torch.sigmoid(model(Xt))           # ықтималдықтар, оқытудан кейін</code></pre>

<div class="callout-yellow">
  <strong>BCEWithLogitsLoss алсаңыз, модельге сигмоида қоймаңыз.</strong> Бұл шығын функциясы логиттерді күтеді және сигмоиданы ішінде, жоғарыдағы бөлімшеде көрсетілген орнықты тәсілмен қолданады. Оған дайын ықтималдықтар берілсе, сигмоида екі рет қолданылады: оқыту қатемен тоқтамайды, бірақ едәуір нашар жүреді, мұндай қатені табу қиын. Екінші классикалық қате: <code>zero_grad</code> шақыруды ұмыту. PyTorch градиенттерді қайта жазбайды, жинақтайды.
</div>

### Бір оқыту қадамының қорытынды картасы

<table class="shape-table">
  <tr><th>Әрекет</th><th>Формула</th><th>NumPy</th><th>PyTorch</th></tr>
  <tr><td>forward</td><td><span class="math-inline" data-tex="\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)"></span></td><td><code>sigmoid(X @ w + b)</code></td><td><code>model(Xt)</code></td></tr>
  <tr><td>loss</td><td><span class="math-inline" data-tex="L = -\frac{1}{N}\sum[y\ln\hat y + (1-y)\ln(1-\hat y)]"></span></td><td><code>log_loss(yhat, y)</code></td><td><code>loss_fn(logits, yt)</code></td></tr>
  <tr><td>backward</td><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}} L = \frac{1}{N}X^\top(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td><code>X.T @ g</code></td><td><code>loss.backward()</code></td></tr>
  <tr><td>update</td><td><span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span></td><td><code>w -= eta * dw</code></td><td><code>opt.step()</code></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> PyTorch біз қорытып, қолмен есептеген формулалармен есептейді, тек жылдамырақ, толып кетуге төзімдірек және әр жаңа модель үшін туындыларды қайта қорытпайды.
</div>

---

## 13-бөлім. Оқыту анатомиясы: барлық модель осылай құрылған

<p>
  Жоғарыда талданғанның бәрі логистикалық регрессиядан тыс жерде де жұмыс істейді: градиенттік түсумен кез келген модель осылай оқытылады. Блоктардың мазмұны өзгереді, реті өзгермейді. Енді әр буын қолмен есептелген соң, сызбаға тұтас қарайық.
</p>

<p>Кез келген модельді оқыту қандай блоктардан тұратынын қадамдап қарайық.</p>

<div class="stage" id="stageCY" tabindex="0">
  <div class="stage-figure">
<svg id="cy" viewBox="0 0 960 522" role="img" aria-label="Оқыту анатомиясы: Task, Data, Model, Loss және олардың арасындағы цикл">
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
<text x="480" y="34" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">Task · Data · Model · Loss: барлық модельге ортақ бір қаңқа</text>
<rect x="30" y="54" width="376" height="432" rx="14" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/>
<text x="54" y="92" font-size="20" fill="#111111" font-weight="800" text-anchor="start">Оқыту анатомиясы</text>
<text x="54" y="124" font-size="15" fill="#111111" font-weight="400" text-anchor="start">Логистикалық регрессиядан GPT-ге</text>
<text x="54" y="146" font-size="15" fill="#111111" font-weight="400" text-anchor="start">дейін бәрі бірдей оқытылады.</text>
<text x="54" y="186" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Төрт блок</text>
<text x="54" y="214" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Task</text>
<foreignObject x="122" y="191" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>жалпы не істейміз</span></div></foreignObject>
<text x="54" y="242" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Data</text>
<foreignObject x="122" y="219" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>мысалдар <span data-tex="(x,\  y)"></span></span></div></foreignObject>
<text x="54" y="270" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Model</text>
<foreignObject x="122" y="247" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>оқытатынымыз</span></div></foreignObject>
<text x="54" y="298" font-size="15" fill="#C30B0A" font-weight="700" text-anchor="start">Loss</text>
<foreignObject x="122" y="275" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>қанша қателеседі</span></div></foreignObject>
<text x="54" y="346" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Бір цикл, мыңдаған қайталау</text>
<foreignObject x="54" y="361" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject>
<text x="192" y="381" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">модель болжайды</text>
<foreignObject x="54" y="393" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject>
<text x="192" y="413" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">шығын қатені есептейді</text>
<foreignObject x="54" y="425" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject>
<text x="192" y="445" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">модель жаңарады</text>
<g data-key="task"><rect x="620" y="54" width="240" height="62" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="80" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Task</text><text x="740" y="102" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">шығын түрін анықтайды</text><line x1="740" y1="118" x2="740" y2="146" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/></g>
<g data-key="loss"><rect x="620" y="150" width="240" height="92" rx="14" fill="#FFF7F7" stroke="#C30B0A" stroke-width="1.6"/><text x="740" y="176" font-size="17" fill="#C30B0A" font-weight="700" text-anchor="middle">Loss</text><foreignObject x="630" y="186" width="220" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject><text x="740" y="228" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">модель ауытқуы бір санмен</text></g>
<g data-key="data"><rect x="424" y="264" width="122" height="110" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="485" y="294" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Data</text><foreignObject x="430" y="306" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="(x,\ y)"></div></foreignObject><text x="485" y="348" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">кіріс, шындық</text><line x1="548" y1="290" x2="616" y2="212" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><line x1="548" y1="348" x2="616" y2="426" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><foreignObject x="551" y="224" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="551" y="390" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="x"></div></foreignObject></g>
<g data-key="model"><rect x="620" y="396" width="240" height="80" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="424" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Model</text><foreignObject x="630" y="436" width="220" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject></g>
<g data-key="cycle" data-only="1"><path d="M 680 394 C 628 358 628 280 680 244" fill="none" stroke="#8F7406" stroke-width="2.8" marker-end="url(#cy-ary)"/><path d="M 800 244 C 852 280 852 358 800 394" fill="none" stroke="#C30B0A" stroke-width="2.8" stroke-dasharray="7 5" marker-end="url(#cy-arr)"/><rect x="658" y="292" width="164" height="54" rx="27" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><text x="740" y="311" font-size="12" fill="#5E5850" font-weight="400" text-anchor="middle">бір оқыту қадамы</text><foreignObject x="660" y="317" width="160" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject><foreignObject x="576" y="293" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#8F7406;font-weight:400;justify-content:flex-end" data-tex="\hat y"></div></foreignObject><text x="626" y="338" font-size="12.5" fill="#8F7406" font-weight="700" text-anchor="end">алға</text><foreignObject x="854" y="293" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\nabla_\theta L"></div></foreignObject><text x="854" y="338" font-size="12.5" fill="#9C0908" font-weight="700" text-anchor="start">артқа</text></g>
<text x="40" y="508" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">көк блоктар: есеп беретіні · қызыл: ауытқуды өлшеп, градиенттерді тудыратыны</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="task loss data model" data-focus="task loss data model">
      <div class="step-kicker">1-қадам · төрт блок</div>
      <h4>Өзгермейтін қаңқа</h4>
<p>Машиналық оқытудың кез келген есебінде Task, Data, Model және Loss бар. Қалғанының бәрі іске асыру егжей-тегжейі: ішінде нақты қандай модель тұр және градиент қалай есептеледі.</p>
<p>Бұл бөлім соңында тұр, өйткені енді төрт сөздің әрқайсысында өзіңіз қолмен есептеген нақты мазмұн бар.</p>
    </div>
    <div class="step-panel" data-on="task" data-focus="task">
      <div class="step-kicker">2-қадам · Task</div>
      <h4>Қалғанының бәрін есеп анықтайды</h4>
<p>Біз класты болжаймыз: тапсырады немесе тапсырмайды. Шығын функциясын таңдау да осыдан шығады: екі класты классификацияға log loss, бірнеше класқа softmax-пен кросс-энтропия, регрессияға қатенің квадраты алынады.</p>
<p>Task таңдалмайтын жалғыз блок: ол сырттан, есеппен бірге келеді.</p>
    </div>
    <div class="step-panel" data-on="data" data-focus="data">
      <div class="step-kicker">3-қадам · Data</div>
      <h4>«Кіріс және дұрыс жауап» жұптары</h4>
<p>Біз үшін бұл 150 студент: <span class="math-inline" data-tex="X"></span> матрицасы және нөлдер мен бірлерден тұратын белгілемелер бағаны. Деректер оқыту кезінде өзгермейді және модельдің неге үйрене алатынын толық анықтайды.</p>
<p>Бұл шектеудің шынайы екені 1-бөлімде көрінді: тек сағатпен шығын 0,3517, екі белгімен 0,2709.</p>
    </div>
    <div class="step-panel" data-on="model" data-focus="model">
      <div class="step-kicker">4-қадам · Model</div>
      <h4>Оқытатынымыз</h4>
<p>Мұнда бұл үш сан және <span class="math-inline" data-tex="\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)"></span> ережесі. Сызықтық регрессияда сигмоида жоқ, нейрондық желіде бірнеше қабат бар, трансформерде миллиардтаған салмақ бар.</p>
<p>Модель <span class="math-inline" data-tex="x"></span> қабылдап, <span class="math-inline" data-tex="\hat y"></span> береді. Одан басқа ештеңе талап етілмейді.</p>
    </div>
    <div class="step-panel" data-on="loss" data-focus="loss">
      <div class="step-kicker">5-қадам · Loss</div>
      <h4>Азайтуға болатын бір сан</h4>
<p>Loss <span class="math-inline" data-tex="\hat y"></span> мәнін нақты жауаппен салыстырып, скаляр береді. Скаляр болуы міндетті: ықтималдықтар бағанына қарап қай модель жақсы екенін айту мүмкін емес, ал бір санға қарап айтуға болады.</p>
<p>Бұл санның әр параметр бойынша туындысы бар, қадам сол бойынша жасалады. Дәлдік мұндай сан бермейді: оның туындысы барлық жерде дерлік нөлге тең.</p>
    </div>
    <div class="step-panel" data-on="task loss data model cycle" data-focus="cycle">
      <div class="step-kicker">6-қадам · цикл</div>
      <h4>Болжам алға, градиенттер артқа</h4>
<p>Модель <span class="math-inline" data-tex="\hat y"></span> мәнін Loss-қа береді, Loss градиенттерді Model-ге қайтарады, параметрлер градиентке қарсы бір қадамға жылжиды. Бір айналым бір оқыту қадамын береді, мұндай айналымдар мыңдап саналады.</p>
<p>Бұл шеңберді бөлім-бөліммен өттік: forward 6 және 7-бөлімдерде, шығын да сонда, backward 8–10-бөлімдерде, қадам 11-бөлімде. Оқытуда бұдан артық ештеңе болмайды: логистикалық регрессияда да, тілдік модельде де.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Тек блоктардың мазмұны өзгереді. Сол кесте үш түрлі модель үшін мынадай болады.
</p>

<table class="shape-table">
  <tr><th>Блок</th><th>Сызықтық регрессия</th><th>Логистикалық регрессия</th><th>Толық байланысқан желі</th></tr>
  <tr><td>Тура өту</td><td><span class="math-inline" data-tex="X\mathbf{w}+b"></span></td><td><span class="math-inline" data-tex="\sigma(X\mathbf{w}+b)"></span></td><td>активациялары бар бірнеше <span class="math-inline" data-tex="AW+\mathbf{b}"></span> қабаты</td></tr>
  <tr><td>Шығын</td><td>MSE</td><td>log loss</td><td>кросс-энтропия немесе MSE</td></tr>
  <tr><td>Қате сигналы</td><td><span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td><span class="math-inline" data-tex="\frac{1}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td>сол, әрі қарай қабаттар арқылы</td></tr>
  <tr><td>Салмақтар градиенті</td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал}"></span></td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал}"></span></td><td>әр қабатта <span class="math-inline" data-tex="A^\top\cdot\text{сигнал}"></span></td></tr>
  <tr><td>Қадам</td><td colspan="3"><span class="math-inline" data-tex="\theta\leftarrow\theta-\eta\nabla_\theta L"></span>: барлық жерде бірдей</td></tr>
</table>

<p>
  Ортадағы екі жолды салыстырыңыз. Екі регрессияда да қате сигналы «болжам минус шындық» айырмасынан құралады, бірақ ол мүлде басқа шығын функцияларынан қорытылған. Ал салмақтар градиентінің жолы үшеуінде де бірдей: қате сигналына көбейтілген транспонирленген кірістер матрицасы сигнал қайдан келсе де, кез келген сызықтық қабатқа жарайды.
</p>

<p>numpy-дағы бүкіл оқыту циклі алты жолға сыяды, әрқайсысы талданып қойған:</p>

<pre><code>for step in range(3000):
    z    = X @ w + b          # логиттер, 5-бөлім
    yhat = 1 / (1 + np.exp(-z))   # сигмоида, 5-бөлім
    g    = (yhat - y) / len(y)    # қате сигналы, 9-бөлім
    w   -= eta * (X.T @ g)        # салмақтар градиенті, 9-бөлім
    b   -= eta * g.sum()          # ығысу градиенті, 9-бөлім
</code></pre>

<p>
  PyTorch-та <code>g</code> бар жол <code>loss.backward()</code> шақыруына, соңғы екеуі <code>opt.step()</code> шақыруына ауысады, бірақ есептелетіні сол: кітапхана 8-бөлімдегідей граф құрады да, локал туындыларды көбейте отырып, оны кері ретпен өтеді.
</p>

### Жатқа қалпына келтіре алу керек

<div class="end-list">
  <ol>
    <li>Деректер: <span class="math-inline" data-tex="X\in\mathbb{R}^{N\times P}"></span> матрицасы және <span class="math-inline" data-tex="\mathbf{y}\in\{0,1\}^{N\times 1}"></span> белгілемелер бағаны. Жол объектіге, баған белгіге сәйкес келеді.</li>
    <li>Модельді <span class="math-inline" data-tex="P+1"></span> сан анықтайды: <span class="math-inline" data-tex="\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)"></span>. Сызықтық бөлік логит береді, сигмоида одан ықтималдық жасайды.</li>
    <li>Логит шанстың логарифміне тең, сондықтан салмақ шанстың көбейткіші ретінде оқылады: белгінің бір бірлігіне <span class="math-inline" data-tex="e^{w_p}"></span>.</li>
    <li>Шығын: <span class="math-inline" data-tex="L = -\frac{1}{N}\sum[y\ln\hat y + (1-y)\ln(1-\hat y)]"></span>, шындыққа ұқсастықтан қорытылады. Бағдар: <span class="math-inline" data-tex="\ln 2 = 0{,}6931"></span>, «білмеймін» деген жауаптың құны.</li>
    <li>Локал туындылар: <span class="math-inline" data-tex="\partial\ell/\partial\hat y = (\hat y - y)/[\hat y(1-\hat y)]"></span> және <span class="math-inline" data-tex="\partial\hat y/\partial z = \hat y(1-\hat y)"></span>.</li>
    <li>Олар толық қысқарады: <span class="math-inline" data-tex="\partial\ell/\partial z = \hat y - y"></span>. Бұл мақаланың басты формуласы.</li>
    <li>Осыдан <span class="math-inline" data-tex="\nabla_{\mathbf{w}}L = \frac{1}{N}X^\top(\hat{\mathbf{y}}-\mathbf{y})"></span> және <span class="math-inline" data-tex="\partial L/\partial b = \frac{1}{N}\sum_n(\hat y_n - y_n)"></span> шығады, сызықтық регрессиядағыдай, тек екі саны жоқ.</li>
    <li><span class="math-inline" data-tex="X^\top"></span> объектілер осін жинап, белгілер осін қалдыру үшін пайда болады; градиенттің пішіні әрқашан параметрдің пішініне тең.</li>
    <li>Аналитикалық градиент сандық жолмен тексеріледі: <span class="math-inline" data-tex="\varepsilon=10^{-6}"></span> болғанда <span class="math-inline" data-tex="(L(\theta+\varepsilon)-L(\theta-\varepsilon))/2\varepsilon"></span>.</li>
    <li>Қадам: <span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span>; тұйық формула жоқ, ал түзумен бөлінетін деректерде минимум да жоқ: салмақтар шексіздікке кетеді.</li>
  </ol>
</div>

<p>
  Қазіргі модельдер логистикалық регрессиямен бірдей сұлба бойынша оқытылады. Архитектуралар, шығын функциялары мен оңтайландырғыштар өзгереді. Оқыту циклі сол күйінде қалады: forward, шығын, backward, қадам, миллиондаған рет.
</p>

