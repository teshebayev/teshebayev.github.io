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
  Сызықтық регрессиядан бастап үлкен тілдік модельдерге дейін машиналық оқытудың барлық моделі бір үлгімен оқытылады. Оны ең қарапайым модельде толық талдаймыз: мұнда әр санды калькулятормен есептеуге болады.
</p>

<p>
  Мақала өзіне-өзі жеткілікті: барлық формула осы жерде, туындының анықтамасынан және тізбектік ережеден қорытылады, ешқайсысы дайын күйінде алынбайды. Математикадан тек күрделі функцияның туындысы мен матрицаларды көбейту керек. Қалғаны арифметика: ол толық, әр санды құраған қосылғыштарымен бірге көрсетілген.
</p>

<p>
  Реті мынадай. Алдымен есеп пен жазықтықтағы деректер, одан кейін қолмен жылжытуға болатын түзу. Сосын бір нейрон түріндегі модель және сол модельдің матрицалық жазбасы. Одан әрі тура өту пішіндермен және сандармен, ал кері өту графта, матрицаларда және сандармен көрсетіледі. Соңында түсу қадамы, NumPy мен PyTorch-тағы бүкіл цикл коды және барлық модельге ортақ оқыту анатомиясы.
</p>

<div class="semantic-key">
  <span>деректер: белгілер мен бағалар</span> <span>параметрлер мен амалдар</span> <span>модель есептегені</span> <span>қате мен градиенттер</span>
</div>

<div class="callout-blue">
  <strong>Схемаларда тағы бір ереже бар:</strong> қою бояумен оқытылатын шамалар (салмақтар мен ығысу), ашық бояумен әр өтуде қайта есептеліп, кейін керексіз болатын шамалар белгіленген. Алғашқы үш бөлімде ең маңыздысы осы екі топты ажыратып үйрену.
</div>


<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, схеманың бәріне бірден емес, тек ашық тұрған бөлігіне қараңыз. Блоктардың орны қадамнан қадамға өзгермейді, тек ерекшеленген бөлігі ауысады. Әр қадам схема астындағы панельде түсіндірілген. Көрініс таңдалып тұрғанда пернетақтадағы ← → бағыттауыштары жұмыс істейді.
</div>

---

## 1-бөлім. Алдымызда қандай есеп тұр

<p>
  Есеп мынадай: бізде үйлер жиыны бар, әр үйдің ауданы, жасы және сатылған бағасы белгілі. Осы екі сан бойынша жаңа үйлердің бағасын болжау үшін тәуелділікті үйренгіміз келеді.
</p>

<p>
  Бұл регрессияның әдеттегі есебі: үздіксіз мәнді болжау. Модельдің кірісіне белгілер беріледі, ал ол таргетті шығарады. Жауап сан түзуінде жатыр, сондықтан қате қашықтықпен өлшенеді: 0,1 млн-ға қателесу мен 3 млн-ға қателесу бірдей емес. Регрессияның классификациядан айырмасы осында: классификацияда жауап не дұрыс, не бұрыс болады.
</p>

<p>
  Деректер мынадай. Белгілер алдын ала ыңғайлы масштабқа келтірілген: ауданды он шаршы метрмен, үйдің жасын онжылдықпен, бағаны миллионмен өлшейміз.
</p>

<table class="shape-table">
  <tr><th>#</th><th>Ауданы, ×10 м²</th><th>Жасы, онжылдық</th><th>Бағасы, млн</th></tr>
  <tr><td>1</td><td>4,0</td><td>2,0</td><td>4,14</td></tr>
  <tr><td>2</td><td>8,0</td><td>1,0</td><td>7,85</td></tr>
  <tr><td>3</td><td>6,0</td><td>4,0</td><td>4,90</td></tr>
  <tr><td>4</td><td>10,0</td><td>2,0</td><td>9,55</td></tr>
</table>

<div class="callout-blue">
  <strong>Белгілер неге онға бөлінген:</strong> сандардың реті бірдей болуы үшін. Шаршы метрмен өлшенген аудан шамамен 75, жылмен өлшенген жас шамамен 25 мән береді, яғни белгілер үш есе алшақтайды. Орнықты оқыту жылдамдығының шегі 0,0185-тен 0,00019-ға түседі, ал <span class="math-inline" data-tex="\eta = 0{,}001"></span> қадамы модельді он бес қадамда істен шығарады.
</div>

<p>Есептің жазықтықта қалай көрінетінін қадамдап қарайық.</p>


<div class="stage" id="stageTK" tabindex="0">
  <div class="stage-figure">
<svg id="tk" viewBox="0 0 960 592" role="img" aria-label="Есептің қойылымы: деректер, нүктелер, тұрақты, қалдықтар, MSE және ең жақсы түзу">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол жақта: не болып жатыр · оң жақта: сол үйлер жазықтықта</text>
<g data-key="c1" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Есеп</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Бізде үйлер жиыны бар.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">Әр үй туралы белгілі:</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">   • ауданы (он м² есебімен)</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">   • бағасы (миллионмен)</text>
<text x="68" y="290" font-size="16" fill="#111111" text-anchor="start" font-weight="700">Үйренгіміз келетін тәуелділік:</text>
<foreignObject x="68" y="289.48" width="261" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\text{баға}\approx f(\text{аудан})"></div></foreignObject>
<foreignObject x="68" y="334.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#2A5E9B;font-weight:700" ><span>БЕЛГІ <span data-tex="X"></span>: кіріске беретініміз</span></div></foreignObject>
<foreignObject x="68" y="360.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#5F9420;font-weight:700" ><span>ТАРГЕТ <span data-tex="y"></span>: болжайтынымыз</span></div></foreignObject>
</g>
<g data-key="c2" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Деректерге қараймыз</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Бір нүкте бір үйге сәйкес келеді:</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">көлденеңінен аудан, тігінен баға.</text>
<text x="68" y="238" font-size="16" fill="#111111" text-anchor="start">Заңдылық көрініп тұр:</text>
<text x="68" y="264" font-size="17" fill="#2A5E9B" text-anchor="start" font-weight="700">аудан үлкен болса, баға да жоғары.</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">Формуламен сипаттағымыз келетін</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">«тәуелділік» осы.</text>
<text x="68" y="370" font-size="14" fill="#2A5E9B" text-anchor="start">Бірақ нақты қандай формуламен? Бірі</text>
<text x="68" y="396" font-size="14" fill="#2A5E9B" text-anchor="start">екіншісінен жақсы екенін қалай білеміз?</text>
</g>
<g data-key="c3" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Ең қарапайым модель</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Кез келген үйге бірдей санды, орташа</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">бағаны болжасақ, не болады?</text>
<foreignObject x="68" y="211.48" width="339" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\hat y = 0\cdot\text{аудан} + 6{,}378"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">Бұл кезде аудан мүлде</text>
<text x="68" y="304" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">ескерілмейді.</text>
<text x="68" y="344" font-size="14" fill="#5E5850" text-anchor="start">Мұның нашар екені анық.</text>
<text x="68" y="370" font-size="14" fill="#5E5850" text-anchor="start">Бірақ қаншалықты нашар?</text>
</g>
<g data-key="c4" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Модельдің қателері</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Әр нүктеде модель қаншаға</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">қателескенін қараймыз.</text>
<foreignObject x="68" y="213.04" width="547" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:700" data-tex="\text{қалдық} = \text{болжам} - \text{нақты баға}"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">Қызыл кесінділер нақты бағадан модель</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">болжаған мәнге дейінгі қашықтықты</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">көрсетеді.</text>
<text x="68" y="370" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">Кесінді ұзын болса, модель нашар.</text>
</g>
<g data-key="c5" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Шығын функциясы: MSE</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Барлық қатені бір санға, квадраттардың</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">орташасына жинаймыз:</text>
<foreignObject x="68" y="211.48" width="352" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\text{MSE} = \text{орташа}\,(\text{қалдық})^2"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">Квадрат плюс пен минус бірін-бірі</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">жоймауы үшін және ірі қателер</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">ұсақтарынан қымбат болуы үшін керек.</text>
<text x="68" y="370" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">Оқыту мақсаты: MSE ең аз болатын</text>
<text x="68" y="396" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">параметрлерді табу.</text>
</g>
<g data-key="c6" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Ең жақсы түзу</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Көлбеу мен биіктікті MSE мүмкіндігінше</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">аз болатындай етіп таңдаймыз.</text>
<foreignObject x="68" y="211.48" width="391" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\hat y = 0{,}782\cdot\text{аудан} + 1{,}048"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">Нүктелер түзуде дәл жатқан жоқ, бірақ</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">қызыл кесінділер жалпы алғанда</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">мүмкіндігінше қысқа.</text>
<text x="68" y="370" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">Сызықтық регрессияны «оқыту» деген осы.</text>
</g>
<g data-key="c7" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Не жетіспейді</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Түзу маңындағы шашырау кездейсоқ емес.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">Ауданы бірдей екі үйдің бірі жаңа,</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">екіншісі ескі болса, олардың бағасы</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">әртүрлі.</text>
<text x="68" y="290" font-size="16" fill="#111111" text-anchor="start" font-weight="700">Екінші белгіні қосамыз: үйдің жасы.</text>
<text x="68" y="330" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">тек аудан:  MSE 0,4213</text>
<text x="68" y="356" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">аудан мен жас:  MSE 0,1049</text>
<text x="68" y="396" font-size="14" fill="#5E5850" text-anchor="start">Әрі қарай модельде екі белгі бар.</text>
</g>
<g data-key="c8" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Параметрлер қалай аталады</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Статистикада көлбеу мен бос мүше</text>
<foreignObject x="68" y="173.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span><span data-tex="\hat\beta_1"></span> және <span data-tex="\hat\beta_0"></span> деп жазылады.</span></div></foreignObject>
<text x="68" y="238" font-size="16" fill="#111111" text-anchor="start">Машиналық оқытуда басқа жазба</text>
<foreignObject x="68" y="239.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>қабылданған: салмақ <span data-tex="w"></span> әрпімен, ал</span></div></foreignObject>
<foreignObject x="68" y="265.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>ығысу <span data-tex="b"></span> әрпімен белгіленеді.</span></div></foreignObject>
<foreignObject x="68" y="301.92" width="209" height="43.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:18px;color:#111111;font-weight:700" data-tex="\hat y = w \cdot  x + b"></div></foreignObject>
<text x="68" y="370" font-size="16" fill="#111111" text-anchor="start">Параметр көп болса, осылай ыңғайлы:</text>
<foreignObject x="68" y="371.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>әр белгінің өз салмағы бар: <span data-tex="w_1,\  w_2"></span>, …, ал <span data-tex="b"></span></span></div></foreignObject>
<text x="68" y="422" font-size="16" fill="#111111" text-anchor="start">бұрынғыдай біреу.</text>
</g>
<g data-key="tab" data-only="1">
<text x="720" y="106" font-size="13" fill="#5E5850" text-anchor="middle">кестенің бөлігі</text>
<rect x="530" y="118" width="190" height="30" rx="8" fill="#3576C0"/>
<foreignObject x="415" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>аудан: белгі <span data-tex="X"></span></span></div></foreignObject>
<rect x="726" y="118" width="190" height="30" rx="8" fill="#73B222"/>
<foreignObject x="611" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>баға: таргет <span data-tex="y"></span></span></div></foreignObject>
<rect x="530" y="154" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="173" font-size="15" fill="#111111" text-anchor="middle">3,0</text>
<text x="821" y="173" font-size="15" fill="#111111" text-anchor="middle">2,92</text>
<rect x="530" y="184" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="203" font-size="15" fill="#111111" text-anchor="middle">3,5</text>
<text x="821" y="203" font-size="15" fill="#111111" text-anchor="middle">4,24</text>
<rect x="530" y="214" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="233" font-size="15" fill="#111111" text-anchor="middle">4,0</text>
<text x="821" y="233" font-size="15" fill="#111111" text-anchor="middle">3,66</text>
<rect x="530" y="244" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="263" font-size="15" fill="#111111" text-anchor="middle">4,0</text>
<text x="821" y="263" font-size="15" fill="#111111" text-anchor="middle">4,90</text>
<rect x="530" y="274" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="293" font-size="15" fill="#111111" text-anchor="middle">4,5</text>
<text x="821" y="293" font-size="15" fill="#111111" text-anchor="middle">5,68</text>
<rect x="530" y="304" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="323" font-size="15" fill="#111111" text-anchor="middle">5,5</text>
<text x="821" y="323" font-size="15" fill="#111111" text-anchor="middle">4,60</text>
<rect x="530" y="334" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="353" font-size="15" fill="#111111" text-anchor="middle">5,5</text>
<text x="821" y="353" font-size="15" fill="#111111" text-anchor="middle">4,93</text>
<text x="720" y="386" font-size="13" fill="#5E5850" text-anchor="middle">… оқыту жиынында барлығы 150 жол</text>
</g>
<g data-key="pts" data-only="1">
<line x1="546" y1="420" x2="924" y2="420" stroke="#5E5850" stroke-width="1.2"/>
<line x1="546" y1="112" x2="546" y2="420" stroke="#5E5850" stroke-width="1.2"/>
<text x="735" y="458" text-anchor="middle" font-size="12" fill="#5E5850">ауданы, ×10 м²</text>
<text x="540" y="100" font-size="12" fill="#5E5850">бағасы, млн</text>
<text x="573.7" y="438" text-anchor="middle" font-size="12" fill="#5E5850">3</text>
<text x="665.9" y="438" text-anchor="middle" font-size="12" fill="#5E5850">5</text>
<text x="758.0" y="438" text-anchor="middle" font-size="12" fill="#5E5850">7</text>
<text x="850.2" y="438" text-anchor="middle" font-size="12" fill="#5E5850">9</text>
<text x="538" y="390.7" text-anchor="end" font-size="12" fill="#5E5850">3</text>
<text x="538" y="307.5" text-anchor="end" font-size="12" fill="#5E5850">5</text>
<text x="538" y="224.2" text-anchor="end" font-size="12" fill="#5E5850">7</text>
<text x="538" y="141.0" text-anchor="end" font-size="12" fill="#5E5850">9</text>
<circle cx="573.7" cy="390.0" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="596.7" cy="335.1" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="619.8" cy="359.2" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="619.8" cy="307.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="642.8" cy="275.2" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="688.9" cy="320.1" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="688.9" cy="306.4" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="688.9" cy="306.0" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="712.0" cy="279.7" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="735.0" cy="286.4" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="758.0" cy="201.9" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="781.1" cy="212.7" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="781.1" cy="210.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="804.1" cy="214.8" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="804.1" cy="207.3" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="827.2" cy="228.1" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="827.2" cy="200.2" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="827.2" cy="189.4" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="850.2" cy="148.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="873.3" cy="138.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="896.3" cy="152.8" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="896.3" cy="143.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
</g>
<g data-key="cst" data-only="1">
<line x1="546.0" y1="246.1" x2="924.0" y2="246.1" stroke="#C29E08" stroke-width="2.8"/>
<foreignObject x="759" y="215.825" width="157" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#8F7406;font-weight:700;justify-content:flex-end" data-tex="\hat y = 6{,}378"></div></foreignObject>
</g>
<g data-key="rc" data-only="1">
<line x1="573.7" y1="390.0" x2="573.7" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="596.7" y1="335.1" x2="596.7" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="619.8" y1="359.2" x2="619.8" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="619.8" y1="307.6" x2="619.8" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="642.8" y1="275.2" x2="642.8" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="688.9" y1="320.1" x2="688.9" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="688.9" y1="306.4" x2="688.9" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="688.9" y1="306.0" x2="688.9" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="712.0" y1="279.7" x2="712.0" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="735.0" y1="286.4" x2="735.0" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="758.0" y1="201.9" x2="758.0" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="781.1" y1="212.7" x2="781.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="781.1" y1="210.6" x2="781.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="804.1" y1="214.8" x2="804.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="804.1" y1="207.3" x2="804.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="827.2" y1="228.1" x2="827.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="827.2" y1="200.2" x2="827.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="827.2" y1="189.4" x2="827.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="850.2" y1="148.6" x2="850.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="873.3" y1="138.6" x2="873.3" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="896.3" y1="152.8" x2="896.3" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="896.3" y1="143.6" x2="896.3" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
</g>
<g data-key="mb" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">MSE = 2,9968</text>
<text x="735" y="518" font-size="13" fill="#5E5850" text-anchor="middle">нашар модель: қателер ірі</text>
</g>
<g data-key="fit" data-only="1">
<line x1="546.0" y1="389.8" x2="924.0" y2="122.9" stroke="#73B222" stroke-width="3"/>
<foreignObject x="629" y="103.677" width="287" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5F9420;font-weight:700;justify-content:flex-end" data-tex="\hat y = 0{,}782\,x + 1{,}048"></div></foreignObject>
</g>
<g data-key="rf" data-only="1">
<line x1="573.7" y1="390.0" x2="573.7" y2="370.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="596.7" y1="335.1" x2="596.7" y2="354.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="619.8" y1="359.2" x2="619.8" y2="337.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="619.8" y1="307.6" x2="619.8" y2="337.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="642.8" y1="275.2" x2="642.8" y2="321.5" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="688.9" y1="320.1" x2="688.9" y2="288.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="688.9" y1="306.4" x2="688.9" y2="288.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="688.9" y1="306.0" x2="688.9" y2="288.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="712.0" y1="279.7" x2="712.0" y2="272.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="735.0" y1="286.4" x2="735.0" y2="256.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="758.0" y1="201.9" x2="758.0" y2="240.1" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="781.1" y1="212.7" x2="781.1" y2="223.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="781.1" y1="210.6" x2="781.1" y2="223.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="804.1" y1="214.8" x2="804.1" y2="207.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="804.1" y1="207.3" x2="804.1" y2="207.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="827.2" y1="228.1" x2="827.2" y2="191.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="827.2" y1="200.2" x2="827.2" y2="191.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="827.2" y1="189.4" x2="827.2" y2="191.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="850.2" y1="148.6" x2="850.2" y2="175.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="873.3" y1="138.6" x2="873.3" y2="158.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="896.3" y1="152.8" x2="896.3" y2="142.5" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="896.3" y1="143.6" x2="896.3" y2="142.5" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
</g>
<g data-key="ms" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">MSE = 0,2949</text>
<text x="735" y="518" font-size="13" fill="#5E5850" text-anchor="middle">тұрақтыдағыдан он есе аз</text>
</g>
<g data-key="nt" data-only="1">
<rect x="520" y="470" width="420" height="70" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<foreignObject x="625.5" y="472.6" width="209" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\hat y = w \cdot  x + b"></div></foreignObject>
<foreignObject x="520" y="497.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="w"></span>: белгінің салмағы, <span data-tex="b"></span>: ығысу</span></div></foreignObject>
</g>
<text x="40" y="572" class="legend" text-anchor="start">сары нүктелер: үйлер · сары түзу: тұрақты · жасыл: оқытылған модель · қызыл кесінділер: қалдықтар</text>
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
      <div class="step-kicker">1-қадам · деректер: белгілер мен таргет</div>
      <h4>Кіріске не береміз және нені болжағымыз келеді</h4>
<p>Әр үй туралы бірнеше сан белгілі, соның бірін жауап деп жариялаймыз. Аудан белгі болады, баға таргет болады.</p>
<p>Оқыту жиынында осындай 150 жол бар.</p>
    </div>
    <div class="step-panel" data-on="c2 pts" data-focus="pts">
      <div class="step-kicker">2-қадам · нүктелерге қараймыз</div>
      <h4>Аудан мен баға арасында тәуелділік бар ма</h4>
<p>Әр үй нүктемен салынған. Нүктелер бұлты солдан оңға, төменнен жоғары созылған: аудан үлкен болса, баға да жоғары.</p>
<p>Нүктелер тұтас дақ болып бірігіп кетпеуі үшін суретте 150 үйдің 22-сі ғана көрсетілген.</p>
    </div>
    <div class="step-panel" data-on="c3 pts cst" data-focus="cst">
      <div class="step-kicker">3-қадам · ең қарапайым модель</div>
      <h4>Орташаны болжап, ауданды ескермейміз</h4>
<p>Кез келген үйге бірдей бағаны, таңдама бойынша орташа 6,378 млн-ды айтатын модельді алайық.</p>
<p>Формалды түрде бұл да сызықтық модель, тек көлбеуі нөлге тең. Оның нашар екені алдын ала белгілі, бұл ыңғайлы: салыстыратын нәрсеміз болады.</p>
    </div>
    <div class="step-panel" data-on="c4 pts cst rc" data-focus="rc">
      <div class="step-kicker">4-қадам · модель қаншаға қателеседі</div>
      <h4>Қалдықтар: болжамға дейінгі тік қашықтықтар</h4>
<p>Шағын үйлерде тұрақты бағаны асырып, үлкен үйлерде кемітіп көрсетеді. Әр қызыл кесіндінің ұзындығы сол үйдегі қатеге тең.</p>
<p>Қалдықтарды сол күйінде қосуға болмайды: асырған және кеміткен мәндер бірін-бірі жояды да, болжамдары айқын нашар модель нөл қате алады.</p>
    </div>
    <div class="step-panel" data-on="c5 pts cst rc mb" data-focus="mb">
      <div class="step-kicker">5-қадам · қателерді бір санға жинаймыз</div>
      <h4>MSE: қалдық квадраттарының орташасы</h4>
<p><div class="math-display" data-tex="L = \frac{1}{N}\sum_{n=1}^{N}(\hat y_n - y_n)^2"></div></p>
<p>Тұрақты модельде ол 2,9968-ге тең. Бұл сан өздігінен ештеңе білдірмейді, бірақ енді екі модельді салыстыруға болады.</p>
    </div>
    <div class="step-panel" data-on="c6 pts fit rf ms" data-focus="fit ms">
      <div class="step-kicker">6-қадам · ең жақсы түзуді табамыз</div>
      <h4>MSE-ні көлбеу мен ығысу бойынша азайтамыз</h4>
<p>0,782-ге тең көлбеу әр он шаршы метр бағаға 0,782 млн қосатынын білдіреді. Ығысу 1,048 бағаның базалық бөлігін береді.</p>
<p>MSE 2,9968-ден 0,2949-ға, яғни он есе төмендеді. Қызыл кесінділер қысқарды, «модель оқытылды» деген осыны білдіреді.</p>
    </div>
    <div class="step-panel" data-on="c7 pts fit" data-focus="c7">
      <div class="step-kicker">7-қадам · не жетіспейді</div>
      <h4>Ауданның өзі бәрін түсіндірмейді</h4>
<p>Нүктелер әлі де түзудің бойында жатқан жоқ. Шашыраудың бір бөлігін суретте жоқ екінші белгі, үйдің жасы, түсіндіреді.</p>
<p>Барлық 150 үйде тек аудан MSE 0,4213 береді, ал аудан мен жас бірге 0,1049 береді. Сондықтан әрі қарай модельде екі белгі болады.</p>
    </div>
    <div class="step-panel" data-on="c8 pts fit nt" data-focus="c8 nt">
      <div class="step-kicker">8-қадам · қалай белгілеу қабылданған</div>
      <h4>Машиналық оқытуда бұл <span class="math-inline" data-tex="w"></span> және <span class="math-inline" data-tex="b"></span></h4>
<p>Статистика оқулықтарында көлбеу мен бос мүше <span class="math-inline" data-tex="\hat\beta_1"></span> және <span class="math-inline" data-tex="\hat\beta_0"></span> деп жазылады. Машиналық оқытуда басқаша келісілген: белгілердің жанындағы параметрлер салмақ деп аталып, <span class="math-inline" data-tex="w"></span> деп белгіленеді, ал бос мүше ығысу <span class="math-inline" data-tex="b"></span> деп аталады.</p>
<p>Себебі практикалық: белгілер көп болады, сондықтан әрқайсысының нөмірленген өз салмағы <span class="math-inline" data-tex="(w_1,\  w_2,\  w_3)"></span> болғаны, ал ығысудың біреу болып қалғаны ыңғайлы. Мақаланың қалған бөлігі осы белгілеулермен жазылған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> оқыту дегеніміз бір сан, яғни шығын, мүмкіндігінше аз болатындай етіп модель параметрлерін таңдау. Бұл кезде деректер өзгермейді: модельдің жалпы нені үйрене алатынын солар анықтайды.
</div>

---

## 2-бөлім. Түзу, қалдықтар және MSE

<p>
  Белгі біреу болса, модель түзуді береді. Салмақ оның көлбеуін, ал ығысу тік бағыттағы орнын басқарады. Деректер нүктелері әдетте түзуде дәл жатпайды, сондықтан нақты баға мен болжам арасында тік алшақтық қалады. Ол қалдық деп аталады.
</p>

<p>
  Формулаларды қорытпас бұрын осы байланысты қолмен байқап көрген пайдалы. Жүгірткілерді жылжытып, кесінділер мен төмендегі санның қалай өзгеретінін қараңыз.
</p>



<div class="lr-live-stage" id="lineFitInteractive">
  <div class="lr-live-head"><strong>Интерактив: түзуді жылжытып, MSE-ні бақылаңыз</strong>
    <p>Қызыл үзік кесінділер қалдықтарды көрсетеді. Олар орта есеппен неғұрлым ұзын болса, шығын соғұрлым үлкен.</p></div>
  <div class="lr-live-grid">
    <div class="lr-live-figure"><svg id="lineFitSvg" viewBox="0 0 700 420" role="img" aria-label="Деректер нүктелері, түзу және қалдықтар"><style>#lineFitSvg { font-family: Helvetica, Arial, sans-serif; }</style></svg></div>
    <div class="lr-controls">
      <div class="lr-control"><label for="lineW"><span>Салмақ <span class="math-inline" data-tex="w"></span></span> <output id="lineWOut">0,50</output></label>
        <input id="lineW" type="range" min="0" max="1.6" value="0.5" step="0.02"></div>
      <div class="lr-control"><label for="lineB"><span>Ығысу <span class="math-inline" data-tex="b"></span></span> <output id="lineBOut">2,00</output></label>
        <input id="lineB" type="range" min="-1" max="4" value="2" step="0.05"></div>
      <div class="lr-live-metrics">
        <div class="lr-metric"><span>MSE</span><strong id="lineLoss">—</strong></div>
        <div class="lr-metric"><span>орташа қалдық</span><strong id="lineMeanR">—</strong></div>
      </div>
      <div class="lr-live-formula" id="lineFormula"></div>
      <p class="lr-live-note">Осы 22 үйде жетуге болатын ең жақсы нәтиже: <span class="math-inline" data-tex="w = 0{,}78"></span>, <span class="math-inline" data-tex="b = 1{,}05"></span>, MSE = 0,2949.</p>
    </div>
  </div>
</div>



<script>
(function () {
  var pts = [[3.0, 2.92], [3.5, 4.24], [4.0, 3.66], [4.0, 4.9], [4.5, 5.68], [5.5, 4.6], [5.5, 4.93], [5.5, 4.94], [6.0, 5.57], [6.5, 5.41], [7.0, 7.44], [7.5, 7.18], [7.5, 7.23], [8.0, 7.13], [8.0, 7.31], [8.5, 6.81], [8.5, 7.48], [8.5, 7.74], [9.0, 8.72], [9.5, 8.96], [10.0, 8.62], [10.0, 8.84]];
  var svg = document.getElementById('lineFitSvg');
  if (!svg) return;
  var P = {l: 64, r: 668, t: 28, b: 366, xmin: 2.4, xmax: 10.6, ymin: 2.2, ymax: 9.8};
  function sx(v) { return P.l + (v - P.xmin) / (P.xmax - P.xmin) * (P.r - P.l); }
  function sy(v) { return P.b - (v - P.ymin) / (P.ymax - P.ymin) * (P.b - P.t); }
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
    for (var i = 3; i <= 10; i++) {
      svg.appendChild(el('line', {x1: sx(i), y1: P.t, x2: sx(i), y2: P.b, stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(sx(i), P.b + 20, i, 'middle'));
    }
    for (var j = 3; j <= 9; j++) {
      svg.appendChild(el('line', {x1: P.l, y1: sy(j), x2: P.r, y2: sy(j), stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(P.l - 10, sy(j) + 4, j, 'end'));
    }
    svg.appendChild(el('line', {x1: P.l, y1: P.b, x2: P.r, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(el('line', {x1: P.l, y1: P.t, x2: P.l, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(label(P.r, P.b + 40, 'ауданы, ×10 м²', 'end'));
    svg.appendChild(label(P.l - 6, P.t - 10, 'бағасы, млн'));
    svg.appendChild(el('line', {x1: sx(P.xmin), y1: sy(w * P.xmin + b), x2: sx(P.xmax), y2: sy(w * P.xmax + b),
                                stroke: '#73B222', 'stroke-width': 3}));
    pts.forEach(function (p) {
      var pred = w * p[0] + b;
      svg.appendChild(el('line', {x1: sx(p[0]), y1: sy(p[1]), x2: sx(p[0]), y2: sy(pred),
                                  stroke: '#C30B0A', 'stroke-width': 1.7, 'stroke-dasharray': '3 3', opacity: 0.85}));
      svg.appendChild(el('circle', {cx: sx(p[0]), cy: sy(p[1]), r: 5.5, fill: '#C29E08',
                                    stroke: '#ffffff', 'stroke-width': 1.2}));
    });
  }
  function update() {
    var w = +document.getElementById('lineW').value;
    var b = +document.getElementById('lineB').value;
    var sum = 0, mean = 0;
    pts.forEach(function (p) { var r = w * p[0] + b - p[1]; sum += r * r; mean += r; });
    sum /= pts.length; mean /= pts.length;
    document.getElementById('lineWOut').textContent = fmt(w, 2);
    document.getElementById('lineBOut').textContent = fmt(b, 2);
    document.getElementById('lineLoss').textContent = fmt(sum, 4);
    document.getElementById('lineMeanR').textContent = fmt(mean, 3);
    var fNode = document.getElementById('lineFormula');
    var fTex = '\\hat y = ' + fmt(w, 2).replace(',', '{,}') + '\\cdot x ' + (b >= 0 ? '+ ' : '- ') + fmt(Math.abs(b), 2).replace(',', '{,}');
    if (window.katex) { window.katex.render(fTex, fNode, {throwOnError: false}); }
    else { fNode.textContent = 'ŷ = ' + fmt(w, 2) + ' · x ' + (b >= 0 ? '+ ' : '− ') + fmt(Math.abs(b), 2); }
    draw(w, b);
  }
  document.getElementById('lineW').addEventListener('input', update);
  document.getElementById('lineB').addEventListener('input', update);
  update();
})();
</script>


<p>
  Екінші метриканы, орташа қалдықты, нашар түзумен де нөлге жеткізуге болады: асырған және кеміткен мәндер бірін-бірі теңестірсе жеткілікті. MSE-ні бұлай алдау мүмкін емес: ол әр қатені жеке көреді.
</p>

### Неге дәл қатенің квадраты

<table class="shape-table">
  <tr><th>Қадам</th><th>Не істейді</th></tr>
  <tr><td>Қалдық</td><td>таңбаны сақтайды: модель нақты бағадан жоғары немесе төмен</td></tr>
  <tr><td>Квадрат</td><td>үлесті теріс емес етеді және ірі қателерге көбірек айыппұл салады</td></tr>
  <tr><td>Орташа</td><td>бір скаляр қайтарады, оны көлемі әртүрлі батчтар арасында салыстыруға болады</td></tr>
</table>

<div class="math-display" data-tex="\ell = (\hat y - y)^2"></div>

<div class="callout-blue">
  <strong>Неге модуль емес, квадрат:</strong> айыппұлдың пішініне байланысты. Модульдің туындысы кез келген қалдықта <span class="math-inline" data-tex="\pm 1"></span> болады, сондықтан ірі қате де, ұсақ қате де параметрлерді бірдей күшпен тартады. Квадраттың туындысы <span class="math-inline" data-tex="2(\hat y - y)"></span>: ол қатенің шамасына өзі бейімделеді, ал минимумға жақын жерде кішірейіп, түсудің тоқтауына мүмкіндік береді. Есесіне квадрат шектен тыс мәндерге (outlier) сезімтал: бағасы қате терілген бір үй түзуді өзіне қарай тартып кетеді.
</div>

<div class="callout-yellow">
  <strong>MSE мен RMSE бірдей емес.</strong> RMSE MSE-нің түбіріне тең және таргетпен бірдей бірлікпен өлшенеді: MSE 0,2949 болғанда әдеттегі қате 0,54 млн. Түсіндіру үшін RMSE ыңғайлы, ал градиенттерді қорыту үшін MSE ыңғайлы, өйткені түбір туындыны күрделендіре түсер еді.
</div>

### Параметрлерді қалай белгілеу қабылданған

<p>
  Статистика оқулықтарында көлбеу мен бос мүше <span class="math-inline" data-tex="\hat\beta_1"></span> және <span class="math-inline" data-tex="\hat\beta_0"></span> деп жазылады. Машиналық оқытуда басқаша келісілген: белгілердің жанындағы параметрлер салмақ деп аталып, <span class="math-inline" data-tex="w"></span> деп белгіленеді, ал бос мүше ығысу <span class="math-inline" data-tex="b"></span> деп аталады (bias сөзінен).
</p>

<div class="math-display" data-tex="\hat y = \hat\beta_1 x + \hat\beta_0 \qquad\Longleftrightarrow\qquad \hat y = wx + b"></div>

<p>
  Себебі практикалық. Белгілер көп болады, сондықтан әрқайсысының нөмірленген өз салмағы <span class="math-inline" data-tex="w_1, w_2, \dots, w_P"></span> болғаны, ал ығысудың бүкіл модельге біреу болғаны ыңғайлы. Осылай жазғанда салмақтар <span class="math-inline" data-tex="\mathbf{w}"></span> бағанына табиғи түрде жиналады да, бүкіл жазба матрицалық болады. Мақалада әрі қарай тек <span class="math-inline" data-tex="w"></span> және <span class="math-inline" data-tex="b"></span> қолданылады.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> оқыту дегеніміз тік кесінділер квадраттарының қосындысы ең аз болатындай етіп екі санды таңдау. Мақаланың қалған бөлігі бұл сандарды қолмен емес, есептеп табуды және екі параметрге ғана емес, кез келген санына табуды түсіндіреді.
</div>

---

## 3-бөлім. Модель бір нейрон ретінде

<p>
  Ең қарапайым модель сызықтық: баға ауданның үлесінен, жастың үлесінен және белгілі бір базалық шамадан құралады деп алайық. Мұндай модельдің үш параметрі бар. Оқытудың міндеті болжамдар нақты бағаларға мүмкіндігінше жақын келетіндей етіп соларды таңдау.
</p>

<p>
  Оны бір нейрон түрінде салған ыңғайлы: екі кіріс бар, әрқайсысының өз салмағы бар, бәрі қосқышқа жиналады, оған астынан ығысу қосылады, оң жағынан болжам шығады. Дәл осы сурет кейін нейрондық желіде қайталанады: онда мұндай нейрондар мыңдап саналады, бірақ әрқайсысы бірдей құрылған.
</p>

<div class="callout-blue">
  <strong>Салмақтың таңбасы нені білдіреді:</strong> оң салмақ белгінің бағаны көтеретінін, теріс салмақ төмендететінін білдіреді. Жастың салмағы теріс болады: таңбаны біз бермейміз, оны модель деректерден өзі табады.
</div>

<p>Модель ішінде бір үймен не болатынын қадамдап қарайық.</p>


<div class="stage" id="stageNN" tabindex="0">
  <div class="stage-figure">
<svg id="nn" viewBox="0 0 960 442" role="img" aria-label="Модель бір нейрон ретінде: екі кіріс, екі салмақ, ығысу және шығыс">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">бір үй модельден солдан оңға қарай өтеді</text>
<g data-key="inp"><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>аудан</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>жасы</span></div></foreignObject></g>
<g data-key="wts"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject></g>
<g data-key="bias"><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>ығысу</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject></g>
<g data-key="z"><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>қосқыш</span></div></foreignObject></g>
<g data-key="yh"><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="440" y="207" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>болжам</span></div></foreignObject></g>
<g data-key="cmp" data-only="1"><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="620" y="202" width="120" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="(\,\cdot - y)^2"></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>нақты баға</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#nn-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>шығын</span></div></foreignObject></g>
<text x="40" y="428" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">көк: деректер · сары: оқытылатын сандар · жасыл: модель есептегені · қызыл: шығын</text>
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
      <h4>Үй екі санмен сипатталады</h4>
<p><b>1) <span class="math-inline" data-tex="x_1,\  x_2"></span>: кіріс.</b> Он шаршы метр есебімен берілген аудан және онжылдықпен берілген үйдің жасы. Модель үй туралы басқа ештеңе білмейді.</p>
<p>Бұл екі сан сырттан келеді және оқыту кезінде өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="inp wts mm1" data-focus="wts">
      <div class="step-kicker">2-қадам · салмақтар</div>
      <h4>Әр кірістің өз көбейткіші бар</h4>
<p><b>2) <span class="math-inline" data-tex="w_1,\  w_2"></span>: салмақтар.</b> Әр белгіге біреуден: он шаршы метр неше миллион қосады және үйдің он жылы неше миллион азайтады.</p>
<p>Модель таңдайтын сандардың алғашқы екеуі осылар.</p>
    </div>
    <div class="step-panel" data-on="inp wts z mm1" data-focus="z">
      <div class="step-kicker">3-қадам · салмақталған қосынды</div>
      <h4>Көбейтінділерді қосамыз</h4>
<p><b>3) <span class="math-inline" data-tex="z = x_1\cdot w_1 + x_2\cdot w_2"></span>.</b> Әр белгі өз салмағына көбейтіледі, нәтижелер қосылады. Айқас көбейтінділер жоқ: ауданның салмағы тек ауданмен кездеседі.</p>
<p><div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias mm1" data-focus="bias">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4>Ешбір белгіге байланбаған бір сан</h4>
<p><b>3) … + <span class="math-inline" data-tex="b"></span>.</b> Ығысу болжамды тұтас көтереді немесе түсіреді. Онсыз түзу міндетті түрде нөл арқылы өтер еді: ауданы нөл үйдің бағасы да нөл болар еді.</p>
<p><div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2 + b"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias yh mm2" data-focus="yh">
      <div class="step-kicker">5-қадам · шығыс</div>
      <h4>Сызықтық регрессияда шығыс қосындыға тең</h4>
<p><b>4) <span class="math-inline" data-tex="z \rightarrow  \hat y"></span>.</b> Логистикалық регрессияда бұл жерде сигмоида, нейронда ReLU тұрар еді. Сызықтық регрессияда ештеңе жоқ: болжам <span class="math-inline" data-tex="z"></span> мәнінің өзі.</p>
<p><div class="math-display" data-tex="\hat y = z = x_1 w_1 + x_2 w_2 + b"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias yh cmp mm3 mm4" data-focus="cmp">
      <div class="step-kicker">6-қадам · қате</div>
      <h4>Нақты бағамен салыстырамыз</h4>
<p>Оқыту кезінде нақты баға белгілі. Болжам мен нақты мәннің айырмасы квадратталады: осылай қатенің таңбасы кедергі болмайды, ал ірі қателер ұсақтарынан қымбатқа түседі.</p>
<p><div class="math-display" data-tex="\ell = (\hat y - y)^2"></div></p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> модельді екі салмақ, ығысу және оларды белгілерге қолдану ережесі анықтайды. Деректер сырттан келеді және өзгермейді, болжам әр өтуде қайта есептеледі, ал оқыту үш санды таңдайды: екі салмақ пен ығысуды.
</div>

---

## 4-бөлім. Матрицалық жазбаға көшеміз

<p>
  <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span> жазбасы дұрыс, бірақ оның қолдану шегі бар: белгілер екі-үшеу болғанда ғана жарайды. Отыз белгіде мұндай жолды жазып шығу мүмкін емес, ал мың белгіде формула ештеңе айтпайтын болады.
</p>

<p>
  Матрицалық жазба дәл осы мәселені шешеді. Белгілер жолға, салмақтар бағанға жиналады, ал индексті қосындының орнына екі белгіде де, мың белгіде де бірдей көрінетін бір көбейтінді пайда болады.
</p>

<div class="callout-blue">
  <strong>«Өлшемдер қысқарады» деген нені білдіреді:</strong> <span class="math-inline" data-tex="[1\times P]\cdot[P\times 1]"></span> көбейтіндісінде ішкі сандар міндетті түрде бірдей болуы керек, ал сыртқылары нәтиженің пішінін береді: <span class="math-inline" data-tex="[1\times 1]"></span>. Біздің мысалда <span class="math-inline" data-tex="P = 2"></span>, яғни <span class="math-inline" data-tex="[1\times 2]\cdot[2\times 1] = [1\times 1]"></span>: екі саны жоғалады, көбейткеннен кейін үйден бір сан қалады.
</div>

<p>Индекстер бойынша қосындының матрицалар көбейтіндісіне қалай айналатынын қадамдап қарайық.</p>


<div class="stage" id="stageMX" tabindex="0">
  <div class="stage-figure">
<svg id="mx" viewBox="0 0 960 520" role="img" aria-label="Индекстік жазбадан матрицалық жазбаға көшу">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол қосынды, бірақ белгілер саны өскенде ұзармайтындай етіп жазылған</text>
<g data-key="nrn"><line x1="94.1" y1="127.3" x2="238.0" y2="187.9" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="96.0" y1="198.0" x2="236.0" y2="198.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="94.1" y1="268.7" x2="238.0" y2="208.1" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><circle cx="72" cy="118" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="95" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="72" cy="198" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="72" cy="278" r="23" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="49" y="255" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><circle cx="262" cy="198" r="23" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="239" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="146.545" y="138.019" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="141.5" y="173" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><foreignObject x="166.933" y="234.903" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><text x="168" y="338" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">индекстік жазба</text></g>
<g data-key="row">
<rect x="400" y="112" width="120" height="44" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="460.0" y1="112" x2="460.0" y2="156" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="375" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="425" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<text x="460" y="202" class="cap" text-anchor="middle">белгілер жолға</text>
<foreignObject x="400.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="460.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="col">
<rect x="580" y="100" width="46" height="88" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="580" y1="144.0" x2="626" y2="144.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="518" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="568" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="580.00" y="100.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="580.00" y="144.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="mul" data-only="1">
<foreignObject x="522" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="624" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="676" y="112" width="44" height="44" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="663" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="716" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="768" y="112" width="44" height="44" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="705" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="755" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<foreignObject x="390" y="211.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>: ішкі <span data-tex="P"></span> қысқарады</span></div></foreignObject>
<foreignObject x="676.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="768.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="bat" data-only="1">
<rect x="400" y="300" width="120" height="96" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="460.0" y1="300" x2="460.0" y2="396" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="400" y1="324.0" x2="520" y2="324.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="400" y1="348.0" x2="520" y2="348.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="400" y1="372.0" x2="520" y2="372.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="375" y="271.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P=4\times 2"></div></foreignObject>
<foreignObject x="425" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="508" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="556" y="322" width="44" height="52" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="556" y1="348.0" x2="600" y2="348.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="493" y="293.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="543" y="371.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="590" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="638" y="336" width="44" height="26" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="625" y="359.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="672" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="722" y="300" width="44" height="96" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="722" y1="324.0" x2="766" y2="324.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="722" y1="348.0" x2="766" y2="348.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="722" y1="372.0" x2="766" y2="372.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="659" y="271.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="709" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<text x="838" y="340" class="cap" text-anchor="middle">бүкіл батч</text>
<text x="838" y="364" class="cap" text-anchor="middle">бір жолмен</text>
<foreignObject x="400.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="460.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="400.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="460.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="400.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="460.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="400.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="460.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="556.00" y="322.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="556.00" y="348.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="638.00" y="336.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="722.00" y="300.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="722.00" y="324.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="722.00" y="348.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="722.00" y="372.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<text x="40" y="496" class="legend" text-anchor="start">көк: деректер · қою сары: оқытылатын сандар · жасыл: нәтиже</text>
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
      <div class="step-kicker">1-қадам · индекстік жазбаның кемшілігі неде</div>
      <h4>Ол белгілер санымен бірге өседі</h4>
<p>Екі белгіде қосынды толық көрінеді. Отыз белгіде оны көп нүктемен үзуге тура келеді, мың белгіде формула ештеңе айтпайтын болады.</p>
<p><div class="math-display" data-tex="z = x_1w_1 + x_2w_2 + \dots + x_Pw_P + b"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row mm1" data-focus="row">
      <div class="step-kicker">2-қадам · белгілер жолға</div>
      <h4>Бір объект: <span class="math-inline" data-tex="P"></span> саннан тұратын жол</h4>
<p><b>1) x = [<span class="math-inline" data-tex="x_1"></span> <span class="math-inline" data-tex="x_2"></span>].</b> Рет біржола бекітіледі: бірінші сан әрқашан аудан, екіншісі әрқашан жас.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row col mm1" data-focus="col">
      <div class="step-kicker">3-қадам · салмақтар бағанға</div>
      <h4>Реті белгілердің ретімен бірдей</h4>
<p><b>2) w = [<span class="math-inline" data-tex="w_1"></span>; <span class="math-inline" data-tex="w_2"></span>].</b> Бағанның бірінші жолында ауданның салмағы, екіншісінде жастың салмағы тұр. Қосындыны бір амалға айналдыратын дәл осы сәйкестік.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="row col mul mm1 mm2" data-focus="mul">
      <div class="step-kicker">4-қадам · жолды бағанға көбейту</div>
      <h4>Ішкі өлшемдер сәйкес келді</h4>
<p><b>3) <span class="math-inline" data-tex="z = \mathbf{x}\cdot \mathbf{w} + b"></span>.</b> Жол баған бойымен жүреді: нөмірлері бірдей элементтер көбейтіледі, нәтижелер қосылады. Бұл 1-қадамдағы қосындының дәл өзі.</p>
<p><div class="math-display" data-tex="\mathbf{x}\mathbf{w} + b = \sum_{p=1}^{P} x_p w_p + b \qquad [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]"></div></p>
<p>Нәтиженің пішіні <span class="math-inline" data-tex="1 \times  1"></span>, яғни бұл кәдімгі сан. Он белгіде де, мың белгіде де жазба өзгермейді: тек өлшемдегі сан өзгереді.</p>
    </div>
    <div class="step-panel" data-on="mul bat mm2" data-focus="bat">
      <div class="step-kicker">5-қадам · бүкіл батч бірден</div>
      <h4>Жолдар бірінің астына бірі жиналады</h4>
<p>Үйлерді <span class="math-inline" data-tex="X"></span> матрицасына жол етіп қойсақ, сол амал барлық болжамды бір рет орындағанда есептеп шығарады. Бұл кезде салмақтар бағаны біреу болып қалады: модель барлық үйге ортақ.</p>
<p><div class="math-display" data-tex="\begin{gathered}\hat{\mathbf{y}} = X\mathbf{w} + b\\[4pt] [N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="bat mm2" data-focus="bat">
      <div class="step-kicker">6-қадам · бұл не үшін керек</div>
      <h4>Цикл орнына бір код жолы</h4>
<p>Кодта бұл тура мағынасында <code>X @ w + b</code>: объектілер бойынша цикл да, индекстер де жоқ. Сызықтық алгебра кітапханалары мұндай көбейтуді Python-дағы циклден ондаған, жүздеген есе жылдам орындайды.</p>
<p>Мақалада әрі қарай тура және кері өтудің барлық формуласы осы түрде жазылады. Индекстер енді керек болмайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> матрицалық жазба жаңа математика емес, пішіндер туралы келісім енгізеді. Ол сол қосындыны есептейді, бірақ белгілер саны өскенде ұзармайды және бүкіл батчты бірде-бір циклсіз өңдеуге мүмкіндік береді. Мақалада әрі қарай барлық формула осылай жазылған.
</div>

---

## 5-бөлім. Бір объектінің тура өтуі

<p>
  Келесі екі бөлімде бірде-бір сан жоқ. Бұл әдейі жасалған: ұяшықтарда символдар тұрғанда арифметика емес, амалдың құрылысы көрінеді. Сандарды 7-бөлімде, дәл сол схема бойынша және сол ретпен қоямыз.
</p>

<p>
  Бір үйден бастайық. Кірісте екі саннан тұратын жол мен ұзындығы сондай баған, шығысында бір ұяшық. Бүкіл амал «жол баған бойымен жүреді» деген ережеге сыяды.
</p>

<p>Белгілер жолының бір санға қалай айналатынын қадамдап қарайық.</p>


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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat y - y"></span></span></div></foreignObject>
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
<line x1="125.0" y1="130" x2="125.0" y2="176" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="40" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="90" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<foreignObject x="60.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="125.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="182" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="234" y="108" width="46" height="90" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="234" y1="153.0" x2="280" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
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
<foreignObject x="410" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat y"></div></foreignObject>
<foreignObject x="422.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject></g>
<g data-key="cell" data-only="1">
<rect x="60" y="130.0" width="130" height="46.0" fill="#C30B0A" opacity="0.12"/>
<rect x="60" y="130.0" width="130" height="46.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="234.0" y="108" width="46.0" height="90" fill="#C30B0A" opacity="0.12"/>
<rect x="234.0" y="108" width="46.0" height="90" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="422.0" y="130.0" width="46.0" height="46.0" fill="#C30B0A" opacity="0.14"/>
<rect x="422.0" y="130.0" width="46.0" height="46.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<text x="264" y="232" class="cap" text-anchor="middle">таңқурай түсті: жол, баған және олардан шығатын ұяшық</text>
</g>
<g data-key="cmp" data-only="1">
<foreignObject x="470" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<rect x="522" y="130" width="46" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="460" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="510" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="y"></div></foreignObject>
<foreignObject x="570" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="622" y="130" width="46" height="46" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="560" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="610" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="r"></div></foreignObject>
<line x1="676" y1="153" x2="716" y2="153" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#f1-arr)"/>
<rect x="730" y="128" width="170" height="62" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="756" y="132.48" width="118" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="\ell = r^2"></div></foreignObject>
<text x="815" y="181" class="cap" text-anchor="middle">бір сан</text>
<foreignObject x="522.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="622.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r"></div></foreignObject></g>
<g data-key="shp" data-only="1">
<rect x="60" y="280" width="840" height="128" rx="12" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/>
<text x="78" y="306" class="cap" text-anchor="start">ПІШІНДЕР ЕРЕЖЕСІ</text>
<text x="78" y="336" class="val" text-anchor="start">ішкі өлшемдер бірдей болуы керек, олар қысқарады, сыртқылары нәтиженің пішінін береді</text>
<foreignObject x="78" y="342.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>, <span data-tex="P = 2"></span> болғанда: <span data-tex="[1 \times  2] \cdot  [2 \times  1] = [1 \times  1]"></span></span></div></foreignObject>
<text x="78" y="392" class="val" text-anchor="start">қосу мен азайту пішінді өзгертпейді</text>
</g>
<text x="40" y="456" class="legend" text-anchor="start">көк: деректер · қою сары: оқытылатын сандар · жасыл: нәтиже · қызыл: қате</text>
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
<p>Бір үй жол түрінде жазылады: алдымен аудан, сосын жас. Оның пішіні <span class="math-inline" data-tex="1 \times  P"></span>, біздің мысалда <span class="math-inline" data-tex="1 \times  2"></span>.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="x w mm1" data-focus="w">
      <div class="step-kicker">2-қадам · салмақтар</div>
      <h4>Ұзындығы сондай баған</h4>
<p>Салмақтар деректерден бөлек сақталады: олар барлық үйге бірдей және тек оқыту кезінде өзгереді. Схемалардағы қою бояу дәл осыны білдіреді.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="x w z cell mm2" data-focus="cell">
      <div class="step-kicker">3-қадам · жолды бағанға көбейту</div>
      <h4>Екі көбейтінді бір ұяшыққа қосылады</h4>
<p>Ішкі өлшемдер <span class="math-inline" data-tex="P = 2"></span> кездесіп, қысқарады, <span class="math-inline" data-tex="[1 \times  1]"></span> қалады: көбейткеннен кейін үйден бір сан қалады.</p>
<p><div class="math-display" data-tex="\begin{gathered}\mathbf{x}\mathbf{w} = x_1w_1 + x_2w_2\\[4pt] [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]\qquad [1\times 2]\cdot[2\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="x w bb z mm2" data-focus="bb z">
      <div class="step-kicker">4-қадам · ығысу мен жауап</div>
      <h4>Bias дайын санға қосылады</h4>
<p>Ығысу ешбір белгімен байланысты емес: ол болжамды тұтас көтереді немесе түсіреді. Сызықтық регрессияның тура өтуі осымен аяқталады.</p>
<p><div class="math-display" data-tex="\hat y = \mathbf{x}\mathbf{w} + b"></div></p>
    </div>
    <div class="step-panel" data-on="z cmp mm3 mm4" data-focus="cmp">
      <div class="step-kicker">5-қадам · қате</div>
      <h4>Азайту мен квадраттау пішінді өзгертпейді</h4>
<p>Нақты баға да бір санмен берілген, сондықтан азайту ұяшықтан ұяшыққа жүреді. Квадрат таңбаны жояды: асыру да, кеміту де бірдей айыппұл алады.</p>
<p><div class="math-display" data-tex="r = \hat y - y, \qquad \ell = r^2"></div></p>
    </div>
    <div class="step-panel" data-on="x w z shp" data-focus="shp">
      <div class="step-kicker">6-қадам · бұдан не шығады</div>
      <h4>Жауаптың пішіні белгілер санына тәуелсіз</h4>
<p>Кестеде қанша баған болса да, жолдың бағанға көбейтіндісі бір ұяшық береді. Сондықтан бір код жолы екі белгіге де, екі жүз белгіге де жұмыс істейді.</p>
<p>Пішіндерді тексеру кез келген басқа диагностикадан арзанға түседі: сызықтық модель кодындағы қателердің бәрі дерлік шатасқан өлшемдерден шығады, оларды қағазда бір минутта табуға болады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішіні</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{x}"></span></td><td>бір үйдің белгілері</td><td><span class="math-inline" data-tex="1\times P"></span></td><td><span class="math-inline" data-tex="1 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>әр белгіге бір салмақ</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>ығысу</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat y = \mathbf{x}\mathbf{w} + b"></span></td><td>болжам</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жауаптың пішіні белгілер санына тәуелсіз. Кестеде қанша баған болса да, жолдың бағанға көбейтіндісі бір ұяшық береді, сондықтан бір код жолы екі белгіге де, екі жүз белгіге де жұмыс істейді.
</div>

---

## 6-бөлім. Батчтың тура өтуі

<p>
  Үйлерді бір-бірлеп есептеудің қажеті жоқ: сол амал барлық жолға бірден орындалады. <span class="math-inline" data-tex="X"></span> матрицасы объектілерді бірінің астына бірін жинайды, салмақтар сол күйінде қалады, ал шығысында биіктігі батчпен бірдей болжамдар бағаны шығады.
</p>

<p>
  Тізбекті соңына дейін жеткізейік: нақты бағаларды азайтып, қалдықтарды бір санға жинаймыз. Шығын тура өтудің құрамына кіреді, бөлек процедура болып есептелмейді.
</p>

<div class="callout-blue">
  <strong>Пішіндер қай жерде сөзбе-сөз сәйкес келмейді:</strong> ығысу бір санмен берілген, ал біз оны <span class="math-inline" data-tex="N\times 1"></span> бағанына, мысалда <span class="math-inline" data-tex="4\times 1"></span> бағанына қосамыз. Ол барлық жолға көшіріледі, numpy-да мұны broadcasting орындайды. Бұл жер кері өтуде керек болады: онда көшіру қосуға айналады. Бүкіл қорытуда бұдан басқа айқын емес жер жоқ.
</div>

<p>Батчтың шығынға қалай айналатынын қадамдап қарайық.</p>


<div class="stage" id="stageFB" tabindex="0">
  <div class="stage-figure">
<svg id="fb" viewBox="0 0 960 490" role="img" aria-label="Батчтың тура өтуі, пішіндермен">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол амал төрт үйдің бәріне бірден</text>
<g data-key="X">
<rect x="40" y="120" width="110" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="95.0" y1="120" x2="95.0" y2="260" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="155.0" x2="150" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="190.0" x2="150" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="225.0" x2="150" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="35" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P"></div></foreignObject><foreignObject x="35" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject>
<foreignObject x="60" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="40.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="95.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="40.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="95.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="40.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="95.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="40.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="95.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="138" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="188" y="155" width="46" height="70" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="188" y1="190.0" x2="234" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="151" y="112.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1"></div></foreignObject><foreignObject x="151" y="128.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject>
<foreignObject x="176" y="222.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="188.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="188.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="bb">
<foreignObject x="226" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="276" y="173" width="46" height="34" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="264" y="204.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="276.00" y="173.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject></g>
<g data-key="yh">
<foreignObject x="314" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="364" y="120" width="46" height="140" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="364" y1="155.0" x2="410" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="190.0" x2="410" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="225.0" x2="410" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="327" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="327" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="352" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="364.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="364.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="364.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="364.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<g data-key="y">
<foreignObject x="402" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<rect x="452" y="120" width="46" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="452" y1="155.0" x2="498" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="452" y1="190.0" x2="498" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="452" y1="225.0" x2="498" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="415" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="415" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="440" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
<foreignObject x="452.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><foreignObject x="452.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><foreignObject x="452.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><foreignObject x="452.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
<g data-key="r">
<foreignObject x="490" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="540" y="120" width="46" height="140" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<line x1="540" y1="155.0" x2="586" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="540" y1="190.0" x2="586" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="540" y1="225.0" x2="586" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="503" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="503" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="528" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\mathbf{r}"></div></foreignObject>
<foreignObject x="540.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{1}"></div></foreignObject><foreignObject x="540.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{2}"></div></foreignObject><foreignObject x="540.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{3}"></div></foreignObject><foreignObject x="540.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{4}"></div></foreignObject></g>
<g data-key="L">
<line x1="594" y1="190" x2="646" y2="190" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fb-arr)"/>
<rect x="660" y="158" width="190" height="66" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="720" y="164.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject>
<text x="755" y="213" class="cap" text-anchor="middle">квадраттардың орташасы</text>
</g>
<g data-key="row" data-only="1">
<rect x="40" y="155.0" width="110" height="35.0" fill="#C30B0A" opacity="0.12"/>
<rect x="40" y="155.0" width="110" height="35.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="188.0" y="155" width="46.0" height="70" fill="#C30B0A" opacity="0.12"/>
<rect x="188.0" y="155" width="46.0" height="70" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="364.0" y="155.0" width="46.0" height="35.0" fill="#C30B0A" opacity="0.14"/>
<rect x="364.0" y="155.0" width="46.0" height="35.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<foreignObject x="10" y="279.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>екінші жол (<span data-tex="X"></span>) сол <span data-tex="\mathbf{w}"></span> бағанымен кездеседі</span></div></foreignObject>
</g>
<g data-key="note" data-only="1">
<rect x="60" y="330" width="840" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="78" y="356" class="cap" text-anchor="start">ПІШІНДЕР СӨЗБЕ-СӨЗ СӘЙКЕС КЕЛМЕЙТІН ЖЕР</text>
<foreignObject x="78" y="362.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="b"></span> саны біреу, ал <span data-tex="4 \times  1"></span> бағанына қосылады: ол барлық жолға көшіріледі</span></div></foreignObject>
<text x="78" y="410" class="val" text-anchor="start">кері өтуде осы көшіру қосуға айналады</text>
</g>
<text x="40" y="470" class="legend" text-anchor="start">көк: деректер · қою сары: оқытылатын сандар · жасыл: болжамдар · қызыл: қате</text>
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
      <h4>Үйлер бірінің астына бірі жиналады</h4>
<p>Жолдар саны үйлер санына, бағандар саны белгілер санына тең. Бағандардың реті бір объектідегідей.</p>
<p><div class="math-display" data-tex="X \in \mathbb{R}^{N\times P}\quad(4\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="X w mm1" data-focus="w">
      <div class="step-kicker">2-қадам · салмақтар сол күйінде</div>
      <h4>Бүкіл батчқа бір модель</h4>
<p>Салмақтар жолдарға көшірілмейді: <span class="math-inline" data-tex="\mathbf{w}"></span> бағаны біреу ғана. Сондықтан батчта оқыту ортақ заңдылықты іздейді, әр үйге бөлек икемделмейді.</p>
    </div>
    <div class="step-panel" data-on="X w yh row mm2" data-focus="row">
      <div class="step-kicker">3-қадам · жол артынан жол</div>
      <h4><span class="math-inline" data-tex="X"></span> матрицасының әр жолы <span class="math-inline" data-tex="\hat{\mathbf{y}}"></span> векторының өз ұяшығын береді</h4>
<p>Бұл бір объектінің төрт рет қайталанған тура өтуі. Ішкі өлшемдер <span class="math-inline" data-tex="P = 2"></span> сәйкес келеді, сондықтан нәтиже биіктігі <span class="math-inline" data-tex="N = 4"></span> болатын баған болады.</p>
<p><div class="math-display" data-tex="[N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb yh note mm2" data-focus="bb note">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4>Бір сан барлық жолға қосылады</h4>
<p>Формалды түрде бұл <span class="math-inline" data-tex="b\mathbf{1}_N"></span>, яғни <span class="math-inline" data-tex="N"></span> бірдей мәннен тұратын баған. Кодта осыны broadcasting жасайды. Бүкіл тура өтуде пішіндер сөзбе-сөз сәйкес келмейтін жалғыз жер осы.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b\mathbf{1}_N"></div></p>
    </div>
    <div class="step-panel" data-on="yh y r mm3" data-focus="r">
      <div class="step-kicker">5-қадам · қалдықтар</div>
      <h4>Ұяшықтан ұяшықты азайту</h4>
<p>Пішіндер сөзбе-сөз сәйкес келеді, сондықтан азайту элементтер бойынша жүреді. Таңбаның мағынасы тура: минус модель бағаны кеміткенін, плюс асырғанын білдіреді.</p>
<p><div class="math-display" data-tex="\mathbf{r} = \hat{\mathbf{y}} - \mathbf{y} \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="r L mm4" data-focus="L">
      <div class="step-kicker">6-қадам · шығын</div>
      <h4>Баған скалярға айналады</h4>
<p>Квадрат таңбаны жояды және ірі қателерді қаттырақ жазалайды, <span class="math-inline" data-tex="N"></span> санына бөлу шығынды көлемі әртүрлі батчтар арасында салыстыруға мүмкіндік береді.</p>
<p><div class="math-display" data-tex="\begin{gathered}L = \frac{1}{N}\mathbf{r}^\top\mathbf{r}\\[4pt] [1\times N]\cdot[N\times 1] \rightarrow [1\times 1]\qquad [1\times 4]\cdot[4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішіні</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="X"></span></td><td>батчтың белгілері</td><td><span class="math-inline" data-tex="N \times  P"></span></td><td><span class="math-inline" data-tex="4 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>салмақтар, әр белгіге біреуден</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>ығысу, жолдарға көшіріледі</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}},\  \mathbf{y},\  \mathbf{r}"></span></td><td>болжамдар, бағалар, қалдықтар</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="L"></span></td><td>шығын</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> батч бірде-бір жаңа амал қоспайды. Ол тек объектілер осін қосады, ол ось бүкіл тізбек бойымен өтеді: кірісте <span class="math-inline" data-tex="N = 4"></span> жол, шығысында <span class="math-inline" data-tex="N = 4"></span> қалдық, тек соңғы қадам оларды скалярға жинайды. Белгілер осі <span class="math-inline" data-tex="P = 2"></span> бірінші көбейтуде-ақ, <span class="math-inline" data-tex="\mathbf{w}"></span> бағанына көбейткенде жоғалады.
</div>

---

## 7-бөлім. Сандарды қоямыз

<p>
  Схема 6-бөлімдегідей, ұяшықтар да сол. Тек бір нәрсе өзгереді: символдардың орнына төрт үйіміздің сандары пайда болады, әр қадамды калькулятормен қайта есептеуге болады.
</p>

<pre><code>def forward(X, w, b, y):
    yhat = X @ w + b          # [4,2]·[2,1] → [4,1]
    r    = yhat - y           # элементтер бойынша
    L    = (r ** 2).mean()    # бір сан
    return yhat, r, L</code></pre>

<p>Тура өтуде қандай сандар шығатынын қадамдап қарайық.</p>


<div class="stage" id="stageFX" tabindex="0">
  <div class="stage-figure">
<svg id="fx" viewBox="0 0 960 410" role="img" aria-label="Сандар қойылған батчтың тура өтуі">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">схема 6-бөлімдегідей · қызыл жақтаумен қолмен есептейтініміз қоршалған</text>
<g data-key="X">
<rect x="64" y="104" width="130" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="129.0" y1="104" x2="129.0" y2="236" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="64" y1="137.0" x2="194" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="64" y1="170.0" x2="194" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="64" y1="203.0" x2="194" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="96.5" y="125.5" text-anchor="middle" font-size="14" fill="#111111">4,0</text>
<text x="161.5" y="125.5" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<text x="96.5" y="158.5" text-anchor="middle" font-size="14" fill="#111111">8,0</text>
<text x="161.5" y="158.5" text-anchor="middle" font-size="14" fill="#111111">1,0</text>
<text x="96.5" y="191.5" text-anchor="middle" font-size="14" fill="#111111">6,0</text>
<text x="161.5" y="191.5" text-anchor="middle" font-size="14" fill="#111111">4,0</text>
<text x="96.5" y="224.5" text-anchor="middle" font-size="14" fill="#111111">10,0</text>
<text x="161.5" y="224.5" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<foreignObject x="44" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P=4\times 2"></div></foreignObject>
<foreignObject x="94" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
</g>
<g data-key="w">
<foreignObject x="200" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="256" y="126" width="62" height="88" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="256" y1="170.0" x2="318" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="287.0" y="153.0" text-anchor="middle" font-size="14" fill="#111111">0,7</text>
<text x="287.0" y="197.0" text-anchor="middle" font-size="14" fill="#111111">−0,2</text>
<foreignObject x="202" y="97.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="252" y="211.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="bb">
<foreignObject x="324" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="380" y="156" width="56" height="34" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<text x="408.0" y="178.0" text-anchor="middle" font-size="14" fill="#111111">1,0</text>
<foreignObject x="373" y="187.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
</g>
<g data-key="yh">
<foreignObject x="442" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="500" y="104" width="62" height="132" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="500" y1="137.0" x2="562" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="500" y1="170.0" x2="562" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="500" y1="203.0" x2="562" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="531.0" y="125.5" text-anchor="middle" font-size="14" fill="#111111">3,4</text>
<text x="531.0" y="158.5" text-anchor="middle" font-size="14" fill="#111111">6,4</text>
<text x="531.0" y="191.5" text-anchor="middle" font-size="14" fill="#111111">4,4</text>
<text x="531.0" y="224.5" text-anchor="middle" font-size="14" fill="#111111">7,6</text>
<foreignObject x="446" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="496" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="y">
<foreignObject x="566" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<rect x="624" y="104" width="68" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="624" y1="137.0" x2="692" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="624" y1="170.0" x2="692" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="624" y1="203.0" x2="692" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="658.0" y="125.5" text-anchor="middle" font-size="14" fill="#111111">4,14</text>
<text x="658.0" y="158.5" text-anchor="middle" font-size="14" fill="#111111">7,85</text>
<text x="658.0" y="191.5" text-anchor="middle" font-size="14" fill="#111111">4,90</text>
<text x="658.0" y="224.5" text-anchor="middle" font-size="14" fill="#111111">9,55</text>
<foreignObject x="573" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="623" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
</g>
<g data-key="r">
<foreignObject x="698" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="756" y="104" width="74" height="132" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="756" y1="137.0" x2="830" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="756" y1="170.0" x2="830" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="756" y1="203.0" x2="830" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="793.0" y="125.5" text-anchor="middle" font-size="14" fill="#111111">−0,74</text>
<text x="793.0" y="158.5" text-anchor="middle" font-size="14" fill="#111111">−1,45</text>
<text x="793.0" y="191.5" text-anchor="middle" font-size="14" fill="#111111">−0,50</text>
<text x="793.0" y="224.5" text-anchor="middle" font-size="14" fill="#111111">−1,95</text>
<foreignObject x="708" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="758" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\mathbf{r}"></div></foreignObject>
</g>
<g data-key="hl" data-only="1">
<rect x="64" y="104.0" width="130" height="33.0" fill="#C30B0A" opacity="0.12"/>
<rect x="64" y="104.0" width="130" height="33.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="256.0" y="126" width="62.0" height="88" fill="#C30B0A" opacity="0.12"/>
<rect x="256.0" y="126" width="62.0" height="88" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="500.0" y="104.0" width="62.0" height="33.0" fill="#C30B0A" opacity="0.14"/>
<rect x="500.0" y="104.0" width="62.0" height="33.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="L" data-only="1">
<line x1="560" y1="300" x2="616" y2="300" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fx-arr)"/>
<rect x="630" y="270" width="190" height="62" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<text x="725" y="301" text-anchor="middle" font-size="17" fill="#111111" font-weight="700">1,6757</text>
<text x="725" y="323" class="cap" text-anchor="middle">батчтың шығыны</text>
<text x="300" y="300" class="cap" text-anchor="middle">төрт квадраттың қосындысы төртке бөлінген</text>
</g>
<text x="40" y="396" class="legend" text-anchor="start">барлық сан дәл: белгілерде үтірден кейін бір таңба, бағаларда екі таңба бар</text>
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
      <h4>Төрт үй және екі белгі</h4>
<p><b>Берілгені.</b> Төрт үй: 40 м², жасы 20 жыл; 80 м², жасы 10 жыл; 60 м², жасы 40 жыл; 100 м², жасы 20 жыл.</p>
<p><div class="math-display" data-tex="X = \begin{bmatrix}4{,}0 &amp; 2{,}0\\8{,}0 &amp; 1{,}0\\6{,}0 &amp; 4{,}0\\10{,}0 &amp; 2{,}0\end{bmatrix} \in \mathbb{R}^{4\times 2}"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb mm1" data-focus="w bb">
      <div class="step-kicker">2-қадам · салмақтар</div>
      <h4>Салмақтар шамамен алынған, әлі таңдалмаған</h4>
<p><b>Ағымдағы салмақтар.</b> Әзірше бұл жай ғана ақылға қонымды жорамал: он шаршы метрге 0,7 млн, үйдің он жылына минус 0,2 млн, оған қоса бір миллион базалық баға.</p>
<p><div class="math-display" data-tex="\mathbf{w} = (0{,}7;\ -0{,}2)^\top \in \mathbb{R}^{2\times 1}, \qquad b = 1{,}0"></div></p>
    </div>
    <div class="step-panel" data-on="X w hl mm2" data-focus="hl">
      <div class="step-kicker">3-қадам · жолды бағанға көбейту</div>
      <h4>Бірінші үйге екі көбейтінді</h4>
<p><b>Бірінші жол.</b> Таңқурай түсімен дәл қатысатындары белгіленген: <span class="math-inline" data-tex="X"></span> матрицасының бірінші жолы, бүкіл <span class="math-inline" data-tex="\mathbf{w}"></span> бағаны және нәтиже түсетін ұяшық.</p>
<p><div class="math-display" data-tex="4{,}0\cdot 0{,}7 + 2{,}0\cdot(-0{,}2) = 2{,}8 - 0{,}4 = 2{,}4"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb yh mm2" data-focus="yh">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4>Бірінші үй 3,4 млн-ға бағаланды</h4>
<p><b>Ығысуды қосамыз.</b> Төрт жолдың бәріне бірдей бір саны қосылады.</p>
<p><div class="math-display" data-tex="\hat y_1 = 2{,}4 + 1{,}0 = 3{,}4"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb yh mm2" data-focus="yh">
      <div class="step-kicker">5-қадам · қалған жолдар</div>
      <h4>Сол екі амал тағы үш рет</h4>
<p><b>Қалған үш жол.</b> Дәл солай есептеледі: сол екі көбейту және сол ығысуды қосу.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} = (3{,}4;\ 6{,}4;\ 4{,}4;\ 7{,}6)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="yh y r mm3" data-focus="r">
      <div class="step-kicker">6-қадам · қалдықтар</div>
      <h4>Төрт болжамның бәрі төмен</h4>
<p><b>Нақты мәнмен салыстырамыз.</b> Нақты бағалар: 4,14; 7,85; 4,90 және 9,55 млн. Модель төрт үйдің бәрінің бағасын кемітті: ауданның бастапқы салмағы 0,7 оқыту жететін 0,875 мәнінен кіші.</p>
<p><div class="math-display" data-tex="\mathbf{r} = (-0{,}74;\ -1{,}45;\ -0{,}50;\ -1{,}95)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="r L mm4" data-focus="L">
      <div class="step-kicker">7-қадам · шығын</div>
      <h4>Төрт санның орнына бір сан</h4>
<p><b>Шығын.</b> Қалдықтардың квадраттары: 0,5476; 2,1025; 0,2500 және 3,8025.</p>
<p><div class="math-display" data-tex="L = \tfrac{1}{4}(0{,}5476 + 2{,}1025 + 0{,}2500 + 3{,}8025) = 1{,}6757"></div></p>
<p>1,6757 өздігінен ештеңе айтпайды. Мәні 11-бөлімде ашылады: онда бір оқыту қадамынан кейін бұл сан 0,1704 болады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>«Модель дәл тапты дерлік» деген ойдан сақ болыңыз:</strong> нақты баға 4,14 болғанда 3,4 болжамы онша жаман көрінбейді, бірақ бұл әсер алдамшы. Бағасы 4,14 үйде 0,74 млн-ға қателесу 18 % қатені білдіреді. Бір жолға қарап мүлде баға беруге болмайды: ол үшін төрт қатенің бәрін бір санға жинайтын шығын керек.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> тура өтуде көбейту мен қосудан күрделі бірде-бір амал жоқ. Төрт болжамның бәрі бірдей екі салмақ пен ығысудан алынған, олар тек <span class="math-inline" data-tex="X"></span> матрицасының жолдары әртүрлі болғандықтан ғана ерекшеленеді.
</div>

---

## 8-бөлім. Графтағы кері өту: тізбектік ереже

<p>
  Тура өту модель нені болжайтынын айтты. Кері өту басқа сұраққа жауап береді: үш параметрдің бірін өте аз шамаға арттырсақ, шығын өсе ме, әлде азая ма және қаншалықты жылдам? Жауапты туынды береді, оны буын-буынмен аламыз.
</p>

<p>
  Есептеуді граф ретінде қараған ыңғайлы: шеңберлер шамаларды, бағыттауыштар амалдарды білдіреді. Тура өту бағыттауыштар бойымен солдан оңға, кері өту оларға қарсы жүреді және әр бағыттауышта өзінің жергілікті туындысын алады.
</p>

<div class="callout-blue">
  <strong>Жергілікті туынды деген не:</strong> ол тек бағыттауышта тұрған амалға байланысты және графтың қалған бөлігі туралы ештеңе білмейді. Қосудың туындысы бірге тең, салмақты <span class="math-inline" data-tex="x_1"></span> санына көбейтудің туындысы <span class="math-inline" data-tex="x_1"></span>, ал <span class="math-inline" data-tex="(\hat y - y)^2"></span> айырма квадратының туындысы екі еселенген айырма <span class="math-inline" data-tex="2(\hat y - y)"></span>. Сондықтан кері өтуді әр жолы қайта қорытпай, дайын бөліктерден жинауға болады.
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>

<text x="480" y="62" class="cap" text-anchor="middle">алға сандар есептеледі, артқа туындылар</text>
<g data-key="fw"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>ығысу</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>аудан</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>жасы</span></div></foreignObject><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>қосқыш</span></div></foreignObject><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="440" y="207" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>болжам</span></div></foreignObject><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="620" y="202" width="120" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="(\,\cdot - y)^2"></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>нақты баға</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#bg-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>шығын</span></div></foreignObject></g>
<g data-key="loc" data-only="1"><foreignObject x="82.3702" y="156.403" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="90" y="240" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="76.4359" y="274.917" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="430" y="251" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="595" y="252" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="2(\hat y - y)"></div></foreignObject></g>
<g data-key="val" data-only="1"><foreignObject x="80" y="401" width="800" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\text{бірінші үй:}\quad x_1 = 4{,}0,\quad x_2 = 2{,}0,\quad \hat y = 3{,}4,\quad y = 4{,}14"></div></foreignObject></g>
<g data-key="b1" data-only="1"><line x1="750.0" y1="246.0" x2="610.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="587" y="273" width="186" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="587" y="273" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="2(\hat y - y) = -1{,}48"></div></foreignObject></g>
<g data-key="b2" data-only="1"><line x1="530.0" y1="246.0" x2="390.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="367" y="273" width="186" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="367" y="273" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="2(\hat y - y)\cdot 1 = -1{,}48"></div></foreignObject></g>
<g data-key="b3" data-only="1"><line x1="309.1" y1="228.0" x2="210.3" y2="181.8" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><line x1="310.0" y1="246.0" x2="215.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = 2(\hat y - y)\,x_1 = -1{,}48\cdot 4{,}0 = -5{,}92"></div></foreignObject><rect x="60" y="492" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="484" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_2} = 2(\hat y - y)\,x_2 = -1{,}48\cdot 2{,}0 = -2{,}96"></div></foreignObject></g>
<g data-key="b4" data-only="1"><line x1="309.1" y1="242.0" x2="131.6" y2="325.1" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="546" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="538" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial b} = 2(\hat y - y)\cdot 1 = -1{,}48"></div></foreignObject></g>
<g data-key="ch" data-only="1"><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = \dfrac{\partial\ell}{\partial\hat y}\cdot\dfrac{\partial\hat y}{\partial z}\cdot\dfrac{\partial z}{\partial w_1} = 2(\hat y - y)\cdot 1\cdot x_1"></div></foreignObject></g>
<text x="40" y="614" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">сұр бағыттауыштар: тура өту · қызыл бағыттауыштар мен жазулар: кері өту, олардың бойында туындылар</text>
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
<p>Сол жақтағы шеңберлерде белгілер мен ығысу тұр, белгілерден шығатын бағыттауыштарда салмақтар жазылған. Әр бағыттауыш бір амалды білдіреді: белгі өз салмағына көбейтіледі, бәрі қосқышта қосылады, одан болжам шығады, ал болжам мен нақты бағадан шығын шығады.</p>
<p>Белгілер мен баға деректерден келеді және оқытылмайды. Үш сан оқытылады: бағыттауыштардағы <span class="math-inline" data-tex="w_1"></span> мен <span class="math-inline" data-tex="w_2"></span> және шеңбердегі <span class="math-inline" data-tex="b"></span>, туындылар дәл солар бойынша керек.</p>
    </div>
    <div class="step-panel" data-on="fw" data-focus="fw">
      <div class="step-kicker">2-қадам · не сұраймыз</div>
      <h4>Шығын әр салмаққа қаншалықты сезімтал</h4>
<p><span class="math-inline" data-tex="\partial \ell/\partial w_1"></span> туындысы мынаған жауап береді: <span class="math-inline" data-tex="w_1"></span> мәнін сәл арттырсақ, шығын өсе ме, әлде азая ма және қаншалықты жылдам.</p>
<p>Оны бүкіл тізбектен бірден алудың қажеті жоқ: тізбекті буын-буынмен талдаймыз.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial w_1} = \;?"></div></p>
    </div>
    <div class="step-panel" data-on="fw loc" data-focus="loc">
      <div class="step-kicker">3-қадам · жергілікті туындылар</div>
      <h4>Әр бағыттауыштың өз туындысы бар, бәрі қарапайым</h4>
<p>Жергілікті туынды тек бағыттауышта тұрған амалға байланысты. Олардың мәндері бағыттауыштардың астында қызылмен жазылған. Шығын айырманың квадратына тең, сондықтан оның болжам бойынша туындысы екі еселенген айырмаға тең.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial \hat y} = \frac{\partial}{\partial \hat y}(\hat y - y)^2 = 2(\hat y - y), \qquad \frac{\partial \hat y}{\partial z} = 1, \qquad \frac{\partial z}{\partial w_p} = x_p, \qquad \frac{\partial z}{\partial b} = 1"></div></p>
    </div>
    <div class="step-panel" data-on="fw loc val b1" data-focus="b1">
      <div class="step-kicker">4-қадам · ағын басталады</div>
      <h4>Шығыннан болжамға <span class="math-inline" data-tex="2(\hat y - y)"></span> келеді</h4>
<p>Кері өту ең оң жақтағы түйіннен басталып, бағыттауыштарға қарсы жүреді. Ең алдымен ол шығынның болжам бойынша туындысын алып жүреді.</p>
<p>Бірінші үйдің болжамы 3,4, бағасы 4,14: модель бағаны 0,74 млн-ға кемітті, сондықтан мұнда 2(3,4 − 4,14) = −1,48 келеді. Бұл таңба тізбек бойымен әрі қарай да сақталады.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2" data-focus="b2">
      <div class="step-kicker">5-қадам · қосқыш арқылы</div>
      <h4>Көбейткіш бірге тең, мән өзгермейді</h4>
<p>Сызықтық регрессияда болжам қосындының өзі, сондықтан бұл бөлікте сигнал әлсіремей өтеді: <span class="math-inline" data-tex="2(\hat y - y) \cdot  1 = 2(\hat y - y)"></span>.</p>
<p>Логистикалық регрессияда бұл жерде сигмоиданың туындысы, ал нейронда ReLU маскасы тұрар еді, сонда сигнал әлсірер немесе нөлге айналар еді. Сондықтан кері өтулердің ішінде сызықтық модельдікі ең қысқасы.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3" data-focus="b3">
      <div class="step-kicker">6-қадам · салмақтарға</div>
      <h4>Белгіге көбейтіп, <span class="math-inline" data-tex="w_1"></span> мен <span class="math-inline" data-tex="w_2"></span> салмақтарына жетеміз</h4>
<p>Мұнда жолдар екіге бөлінеді. Аудан салмағына сигнал ауданға көбейтіліп, жас салмағына жасқа көбейтіліп келеді. Ортақ көбейткіш <span class="math-inline" data-tex="2(\hat y - y)"></span> екеуінде де бірдей.</p>
<p>Белгілерді бір масштабқа келтірудің неге пайдалы екені осыдан көрінеді: біреуі отыз есе ірі болса, маңыздылығы бірдей болса да, оның градиенті отыз есе үлкен болады.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3 b4" data-focus="b4">
      <div class="step-kicker">7-қадам · ығысуға</div>
      <h4>Соңғы көбейткіш бірге тең</h4>
<p>Ығысудың өз белгісі жоқ: ол қосындыға 1 коэффициентімен кіреді. Сондықтан оның туындысы қате сигналының өзімен бірдей.</p>
    </div>
    <div class="step-panel" data-on="fw loc ch" data-focus="ch">
      <div class="step-kicker">8-қадам · бүкіл тізбек</div>
      <h4>Бір жолдың бойындағы үш көбейткіш</h4>
<p>Шығыннан <span class="math-inline" data-tex="w_1"></span> салмағына дейінгі жол біреу ғана, сондықтан қосылғыш та біреу. Әр бағыттауышта тұрғандарды көбейтсек, дайын формула шығады.</p>
<p>Жасырын қабаттары бар желідегідей жол бірнешеу болса, олардың бойындағы туындылар қосылады. Backpropagation-да бұдан басқа ереже жоқ.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кері өтудің жалғыз құралы тізбектік ереже. Қалғаны: жол бойындағы жергілікті туындыларды мұқият көбейту және жол бірнешеу болса, нәтижелерді қосу.
</div>

---

## 9-бөлім. Матрицалық түрдегі кері өту

<p>
  8-бөлімнің формулалары бір үй мен бір салмаққа жазылған. Батч үшін оларды қайта қорытудың қажеті жоқ: пішіндерді бақылай отырып, сол туындыларды матрицаларға жинасақ жеткілікті.
</p>

<p>
  <span class="math-inline" data-tex="w_1"></span> салмағы барлық <span class="math-inline" data-tex="N"></span> болжамға бірден әсер етеді, сондықтан үлестер объектілер бойынша қосылады. Бұл көп айнымалы функцияның тізбектік ережесі:
</p>

<div class="math-display" data-tex="\frac{\partial L}{\partial w_p} = \sum_{n=1}^{N} \frac{\partial L}{\partial \hat y_n}\cdot\frac{\partial \hat y_n}{\partial w_p} = \sum_{n=1}^{N} \frac{2}{N}(\hat y_n - y_n)\,x_{np}"></div>

<p>
  Объект нөмірі бойынша көбейтінділер қосындысы объектілер осі ішінде тұратын матрицалық көбейтіндінің бір ұяшығына дәл тең. Осыдан екі қорытынды формула шығады:
</p>

<div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{P\times 1}\quad(2\times 1)\\[6pt] \frac{\partial L}{\partial b} = \frac{2}{N}\sum_{n=1}^{N} (\hat y_n - y_n) \in \mathbb{R}^{1\times 1}\end{gathered}"></div>

<div class="callout-blue">
  <strong>Ығысу градиентіндегі қосынды қайдан шықты:</strong> тура өтуде <span class="math-inline" data-tex="b"></span> батчтың барлық жолына көшірілді. Әр көшірме өз туындысын алды, ал санның өзі біреу болғандықтан, барлық көшірме міндетті түрде қосылуы керек. Ереже жалпы: алға көшіру артқа қосуға айналады, broadcasting бар желілерде ол әр қабатта кездеседі.
</div>

<p>Бұл ереженің матрицалардың өзінде қалай көрінетінін қадамдап қарайық.</p>


<div class="stage" id="stageBM" tabindex="0">
  <div class="stage-figure">
<svg id="bm" viewBox="0 0 960 450" role="img" aria-label="Батчтың матрицалық түрдегі градиенттері">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">сол туындылар матрицаларға жиналған</text>
<g data-key="r">
<rect x="60" y="100" width="46" height="120" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<line x1="60" y1="130.0" x2="106" y2="130.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="160.0" x2="106" y2="160.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="190.0" x2="106" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="-2" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="23" y="223.88" width="120" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="110" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="132.5" y="134.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{2}{N}"></div></foreignObject>
<foreignObject x="176" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<foreignObject x="60.00" y="100.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{1} - y_{1}"></div></foreignObject><foreignObject x="60.00" y="130.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{2} - y_{2}"></div></foreignObject><foreignObject x="60.00" y="160.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{3} - y_{3}"></div></foreignObject><foreignObject x="60.00" y="190.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{4} - y_{4}"></div></foreignObject></g>
<g data-key="sig">
<rect x="230" y="100" width="46" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="230" y1="130.0" x2="276" y2="130.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="230" y1="160.0" x2="276" y2="160.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="230" y1="190.0" x2="276" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="168" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="200.5" y="217.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="230.00" y="100.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{1}}"></div></foreignObject><foreignObject x="230.00" y="130.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{2}}"></div></foreignObject><foreignObject x="230.00" y="160.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{3}}"></div></foreignObject><foreignObject x="230.00" y="190.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{4}}"></div></foreignObject></g>
<g data-key="XT" transform="translate(40 0)">
<path d="M 213 252 C 218 285 250 300 285 300" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bm-arw)"/>

<rect x="60" y="288" width="180" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="105.0" y1="288" x2="105.0" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="150.0" y1="288" x2="150.0" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="195.0" y1="288" x2="195.0" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="322.0" x2="240" y2="322.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="65" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="115" y="353.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
<foreignObject x="60.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="105.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="150.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="195.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="60.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="105.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="150.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="195.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="sig2" transform="translate(40 0)">
<foreignObject x="236" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="292" y="262" width="46" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="292" y1="292.0" x2="338" y2="292.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="322.0" x2="338" y2="322.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="352.0" x2="338" y2="352.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="230" y="233.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="262.5" y="379.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="292.00" y="262.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{1}}"></div></foreignObject><foreignObject x="292.00" y="292.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{2}}"></div></foreignObject><foreignObject x="292.00" y="322.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{3}}"></div></foreignObject><foreignObject x="292.00" y="352.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{4}}"></div></foreignObject></g>
<g data-key="nab" transform="translate(40 0)">
<foreignObject x="340" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="396" y="288" width="46" height="68" rx="2" fill="#D83BB9" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="396" y1="322.0" x2="442" y2="322.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="334" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="379.5" y="353.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
<foreignObject x="396.00" y="288.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{1}}"></div></foreignObject><foreignObject x="396.00" y="322.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{2}}"></div></foreignObject></g>
<g data-key="bias" data-only="1">
<rect x="520" y="262" width="400" height="120" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="538" y="288" class="cap" text-anchor="start">ЫҒЫСУ ГРАДИЕНТІ</text>
<foreignObject x="538" y="298.16" width="402" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="\partial L/\partial b"></span> = <span data-tex="\partial L/\partial \hat{\mathbf{y}}"></span> барлық ұяшығының қосындысы</span></div></foreignObject>
<text x="538" y="350" class="cap" text-anchor="start">алға көшіру → артқа қосу</text>
</g>
<g data-key="rule" data-only="1">
<rect x="520" y="100" width="400" height="120" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="538" y="126" class="cap" text-anchor="start">ТЕКСЕРУ ЕРЕЖЕСІ</text>
<foreignObject x="538" y="134.16" width="391" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\mathbf{w}:\ P\times 1=2\times 1\ \rightarrow\ \nabla_{\mathbf{w}}L:\ P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="538" y="162.16" width="417" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b:\ 1\times 1\ \rightarrow\ \partial L/\partial b:\ 1\times 1"></div></foreignObject>
<text x="538" y="208" class="cap" text-anchor="start">пішіндер сәйкес келмесе, қорытуда қате бар</text>
</g>
<text x="40" y="436" class="legend" text-anchor="start">қызыл: қате мен градиентке қатысты барлығы · көк: деректер</text>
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
      <h4>Тек қалдықтар бағаны керек</h4>
<p>Тура өту болжамдар мен нақты бағалардың айырмасын есептеп қойған, қайтадан ештеңе есептеудің қажеті жоқ.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">2-қадам · қате сигналы</div>
      <h4>Шығынның әр болжам бойынша туындысы</h4>
<p>Квадрат 2 көбейткішін береді, орташалау <span class="math-inline" data-tex="N"></span> санына бөлуді береді. Бұл кезде пішін өзгермейді: болжам қанша болса, туынды да сонша.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \hat{\mathbf{y}}} = \frac{2}{N}(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">3-қадам · транспонирлеу қайдан шығады</div>
      <h4>Белгілер осін емес, объектілер осін жинау керек</h4>
<p>Қате сигналының биіктігі <span class="math-inline" data-tex="N"></span>, үйлер санына тең. Салмақтар градиентінің биіктігі <span class="math-inline" data-tex="P"></span>, белгілер санына тең болуы керек. <span class="math-inline" data-tex="N"></span> осін тек бағандарында <span class="math-inline" data-tex="N"></span> тұратын матрица жинай алады, ол <span class="math-inline" data-tex="X^\top"></span>.</p>
<p><span class="math-inline" data-tex="X^\top"></span> жолының мағынасы тура: бұл барлық үйдегі бір белгі.</p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">4-қадам · салмақтар градиенті</div>
      <h4>Пішіндер сәйкес келеді, <span class="math-inline" data-tex="2 \times  1"></span> бағаны шығады</h4>
<p>Нәтиженің әр ұяшығында барлық үй бойынша қосынды бар: белгі сол үйдің қате сигналына көбейтілген. Бұл графта алғанымыздың дәл өзі, тек бүкіл батчқа бірден есептелген.</p>
<p><div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})\\[4pt] [P\times N]\cdot[N\times 1] \rightarrow [P\times 1]\qquad [2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">5-қадам · ығысу градиенті</div>
      <h4>Ығысу барлық жолға бірге тең коэффициентпен кіреді</h4>
<p>Сондықтан белгілермен салмақтайтын ештеңе жоқ, тек қате сигналдарының қосындысы қалады. Тура өтуде <span class="math-inline" data-tex="b"></span> жолдарға көшірілді, мұнда сол көшіру қосуға айналды, және бұл әрқашан осылай болады.</p>
<p><div class="math-display" data-tex="\begin{gathered}\frac{\partial L}{\partial b} = \frac{2}{N}\sum_{n=1}^{N} (\hat y_n - y_n)\\[4pt] [1\times N]\cdot[N\times 1] \rightarrow [1\times 1]\qquad [1\times 4]\cdot[4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="nab bias rule" data-focus="rule">
      <div class="step-kicker">6-қадам · өзіңізді қалай тексересіз</div>
      <h4>Градиенттің пішіні параметрдің пішінін қайталайды</h4>
<p>Екі тексеру бар. Біріншісі: әр көбейтіндіде ішкі өлшемдер бірдей болады. Екіншісі: градиенттің пішіні параметрдің пішініне тең, салмақтарда ол <span class="math-inline" data-tex="P \times  1"></span> <span class="math-inline" data-tex="(2 \times  1)"></span>, ығысуда <span class="math-inline" data-tex="1 \times  1"></span>. Салмақтар градиентінің пішіні <span class="math-inline" data-tex="N \times  1"></span> <span class="math-inline" data-tex="(4 \times  1)"></span> немесе <span class="math-inline" data-tex="1 \times  P"></span> <span class="math-inline" data-tex="(1 \times  2)"></span> болып шықса, оны <span class="math-inline" data-tex="\mathbf{w}"></span> векторынан азайту мүмкін емес, демек қате туындыда.</p>
<p>Сызықтық регрессияның бүкіл кері өтуі матрицаны бағанға бір рет көбейтуден және сол бағанды бір рет қосудан тұрады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Пішіні</th><th>Мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></td><td>болжамдар мен бағалардың айырмасы</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial \hat{\mathbf{y}}"></span></td><td>қате сигналы, пішін өзгермейді</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="X^\top"></span></td><td>бүйіріне қойылған белгілер</td><td><span class="math-inline" data-tex="P \times  N"></span></td><td><span class="math-inline" data-tex="2 \times  4"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}}L"></span></td><td>салмақтар градиенті</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial b"></span></td><td>ығысу градиенті</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> градиенттің пішіні әрқашан біз дифференциалдаған шаманың пішінімен бірдей. <span class="math-inline" data-tex="\mathbf{w}"></span> пішіні <span class="math-inline" data-tex="P\times 1"></span> (мысалда <span class="math-inline" data-tex="2\times 1"></span>), градиентінікі де сондай; <span class="math-inline" data-tex="b"></span> сан болып берілген, оның туындысы да сан. Пішіндер сәйкес келмесе, қате деректерде емес, қорытуда.
</div>

---

## 10-бөлім. Кері өтуге сандарды қоямыз

<p>
  Барлық шама 7-бөлімде есептеліп қойған. <span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span> айырмалар бағаны дайын тұр, белгілер матрицасы өзгерген жоқ, қайтадан есептейтін ештеңе жоқ: кері өту тура өтудің нәтижелерін толығымен қайта пайдаланады.
</p>

<pre><code>def backward(X, yhat, y):
    g  = 2 / len(y) * (yhat - y)   # қате сигналы, [4,1]
    dw = X.T @ g                   # [2,4]·[4,1] → [2,1]
    db = g.sum()                   # бір сан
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">кері өту тура өту аяқталған сол бағаннан басталады</text>
<g data-key="r">
<rect x="70" y="96" width="74" height="104" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="70" y1="122.0" x2="144" y2="122.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="148.0" x2="144" y2="148.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="174.0" x2="144" y2="174.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="107.0" y="114.0" text-anchor="middle" font-size="14" fill="#111111">−0,74</text>
<text x="107.0" y="140.0" text-anchor="middle" font-size="14" fill="#111111">−1,45</text>
<text x="107.0" y="166.0" text-anchor="middle" font-size="14" fill="#111111">−0,50</text>
<text x="107.0" y="192.0" text-anchor="middle" font-size="14" fill="#111111">−1,95</text>
<foreignObject x="22" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="47" y="203.88" width="120" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="156" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="176.5" y="118.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{2}{4}"></div></foreignObject>
<foreignObject x="220" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
</g>
<g data-key="sig">
<rect x="280" y="96" width="84" height="104" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="280" y1="122.0" x2="364" y2="122.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="148.0" x2="364" y2="148.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="174.0" x2="364" y2="174.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="322.0" y="114.0" text-anchor="middle" font-size="14" fill="#111111">−0,37</text>
<text x="322.0" y="140.0" text-anchor="middle" font-size="14" fill="#111111">−0,725</text>
<text x="322.0" y="166.0" text-anchor="middle" font-size="14" fill="#111111">−0,25</text>
<text x="322.0" y="192.0" text-anchor="middle" font-size="14" fill="#111111">−0,975</text>
<foreignObject x="237" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="269.5" y="197.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="XT">
<path d="M 320 218 C 320 246 340 240 372 262" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bx-arw)"/>
<text x="400" y="232" class="cap" text-anchor="start">сол баған</text>
<rect x="70" y="280" width="200" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="120.0" y1="280" x2="120.0" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="170.0" y1="280" x2="170.0" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="220.0" y1="280" x2="220.0" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="314.0" x2="270" y2="314.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="95.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">4,0</text>
<text x="145.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">8,0</text>
<text x="195.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">6,0</text>
<text x="245.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">10,0</text>
<text x="95.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<text x="145.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">1,0</text>
<text x="195.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">4,0</text>
<text x="245.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">2,0</text>
<foreignObject x="85" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="135" y="345.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
</g>
<g data-key="sig2">
<foreignObject x="270" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="336" y="258" width="84" height="112" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="336" y1="286.0" x2="420" y2="286.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="314.0" x2="420" y2="314.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="342.0" x2="420" y2="342.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="378.0" y="277.0" text-anchor="middle" font-size="14" fill="#111111">−0,37</text>
<text x="378.0" y="305.0" text-anchor="middle" font-size="14" fill="#111111">−0,725</text>
<text x="378.0" y="333.0" text-anchor="middle" font-size="14" fill="#111111">−0,25</text>
<text x="378.0" y="361.0" text-anchor="middle" font-size="14" fill="#111111">−0,975</text>
<foreignObject x="325.5" y="367.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="nab">
<foreignObject x="426" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="492" y="280" width="94" height="68" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="492" y1="314.0" x2="586" y2="314.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="539.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">−18,53</text>
<text x="539.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">−4,415</text>
<foreignObject x="454" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="499.5" y="345.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="hl" data-only="1">
<rect x="70" y="280.0" width="200" height="34.0" fill="#C30B0A" opacity="0.12"/>
<rect x="70" y="280.0" width="200" height="34.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="336.0" y="258" width="84.0" height="112" fill="#C30B0A" opacity="0.12"/>
<rect x="336.0" y="258" width="84.0" height="112" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="492.0" y="280.0" width="94.0" height="34.0" fill="#C30B0A" opacity="0.14"/>
<rect x="492.0" y="280.0" width="94.0" height="34.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="bias" data-only="1">
<rect x="646" y="258" width="274" height="112" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="664" y="284" class="cap" text-anchor="start">ЫҒЫСУ ГРАДИЕНТІ</text>
<foreignObject x="664" y="292.16" width="404" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="-0{,}37 - 0{,}725 - 0{,}25 - 0{,}975"></div></foreignObject>
<foreignObject x="664" y="324.16" width="209" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:700" data-tex="\partial L/\partial b = -2{,}32"></div></foreignObject>
</g>
<g data-key="chk" data-only="1">
<rect x="646" y="96" width="274" height="104" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="664" y="122" class="cap" text-anchor="start">САНДЫҚ ТЕКСЕРУ</text>
<foreignObject x="664" y="112.96" width="326" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\dfrac{L(\mathbf{w}+\varepsilon) - L(\mathbf{w}-\varepsilon)}{2\varepsilon}"></div></foreignObject>
<text x="664" y="178" class="val" text-anchor="start">аналитикалықпен сәйкес келді</text>
</g>
<text x="40" y="416" class="legend" text-anchor="start">таңқурай түсті: жол, баған және олар беретін ұяшық · оң жақта: тексеру</text>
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
      <div class="step-kicker">1-қадам · болжам минус баға</div>
      <h4>Ештеңені қайта есептеудің қажеті жоқ</h4>
<p><b>Тура өтудегі айырма.</b> Дайын <span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span> бағанын аламыз, ештеңені қайта есептемейміз. Ондағы шығын 1,6757 болатын, енді соны азайту керек.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} = (-0{,}74;\ -1{,}45;\ -0{,}50;\ -1{,}95)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">2-қадам · қате сигналы</div>
      <h4><span class="math-inline" data-tex="2/N"></span> санына көбейтеміз</h4>
<p><b>Қате сигналы.</b> <span class="math-inline" data-tex="2/N = 2/4 = 0{,}5"></span> санына көбейтеміз. Таңбалар сақталды: модель төрт үйдің бәрінің бағасын кеміткен, сондықтан бүкіл баған теріс.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \hat{\mathbf{y}}} = 0{,}5\cdot(\hat{\mathbf{y}} - \mathbf{y}) = (-0{,}37;\ -0{,}725;\ -0{,}25;\ -0{,}975)^\top"></div></p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">Қадам <span class="math-inline" data-tex="3 \cdot  X^\top"></span></div>
      <h4>Сол матрица, бүйіріне бұрылған</h4>
<p><b>Сол кесте бүйіріне бұрылған.</b> <span class="math-inline" data-tex="X^\top"></span> матрицасының бірінші жолында төрт үйдің ауданы, екіншісінде олардың жасы тұр. Бірде-бір сан өзгерген жоқ, тек осьтердің реті өзгерді.</p>
<p><div class="math-display" data-tex="X^\top = \begin{bmatrix}4{,}0 &amp; 8{,}0 &amp; 6{,}0 &amp; 10{,}0\\2{,}0 &amp; 1{,}0 &amp; 4{,}0 &amp; 2{,}0\end{bmatrix} \in \mathbb{R}^{2\times 4}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab hl mm5" data-focus="hl">
      <div class="step-kicker">4-қадам · ауданның салмағы</div>
      <h4>Төрт көбейтінді және олардың қосындысы</h4>
<p><b>Градиенттің бірінші ұяшығы.</b> Оны беретіндер таңқурай түсімен белгіленген: аудан мәндерінің жолы, қате сигналының бүкіл бағаны және нәтиже ұяшығы.</p>
<p><div class="math-display" data-tex="\begin{gathered}[2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\\[4pt] 4{,}0(-0{,}37) + 8{,}0(-0{,}725) + 6{,}0(-0{,}25) + 10{,}0(-0{,}975) = -18{,}53\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">5-қадам · жастың салмағы</div>
      <h4>Жас мәндерінің жолын сол бағанға көбейтеміз</h4>
<p><b>Екінші ұяшық.</b> Сол амал жас мәндерінің жолымен орындалады.</p>
<p><div class="math-display" data-tex="2{,}0(-0{,}37) + 1{,}0(-0{,}725) + 4{,}0(-0{,}25) + 2{,}0(-0{,}975) = -4{,}415"></div></p>
<p>Ауданның градиенті төрт есе үлкен, себебі оның сандары ірірек: 1–4 аралығына қарсы 4–10. Бұл ауданның маңыздырақ екенін білдірмейді.</p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">6-қадам · ығысу</div>
      <h4>Қате сигналдарының қосындысы</h4>
<p><b>Ығысу градиенті.</b> Сол бағанның қосындысы ғана: салмақтайтын ештеңе жоқ.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial b} = -0{,}37 - 0{,}725 - 0{,}25 - 0{,}975 = -2{,}32"></div></p>
<p>Үш туындының бәрі теріс: үш санның кез келгенін арттыру шығынды азайтады. Түсу қадамы әрқайсысын көтереді.</p>
    </div>
    <div class="step-panel" data-on="nab bias chk" data-focus="chk">
      <div class="step-kicker">7-қадам · тексеру</div>
      <h4>Салмақты сәл жылжытып, шығынға қараймыз</h4>
<p><b>Формуласыз тексеру.</b> Туындыны тікелей бағалауға болады: бір салмақты екі жаққа <span class="math-inline" data-tex="10^{-6}"></span> шамасына өзгертіп, шығынды екі рет есептейміз де, айырманы екі еселенген өсімшеге бөлеміз. Бұл кезде формулалар мүлде қолданылмайды.</p>
<p>Үш санның бәрі аналитикалық мәндермен сәйкес келеді. Қолмен қорытылған кез келген кері өтуді осылай тексерген жөн: ол көзге көрінбейтін терім қателерін табады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Таңбалар тура мағынасында оқылады:</strong> үш туындының бәрінде минус таңбасы тұр, демек үш санның кез келгенін арттыру шығынды азайтады, түсу қадамы әрқайсысын арттырады. Сандардан да осы көрінеді: модель төрт үйдің бәрінің бағасын кеміткен.
</div>

<div class="callout-yellow">
  <strong>Сандық тексеру қай жерде жұмыс істемейді:</strong> ол функцияның тегістігіне сүйенеді. MSE қолданатын сызықтық регрессияда мәселе жоқ: шығын барлық жерде тегіс. Бірақ ReLU немесе модуль пайда болса, сыну нүктесінде сандық туынды <span class="math-inline" data-tex="\varepsilon"></span> тым үлкен болғанда қате мән береді, ал тым кіші болғанда оны машиналық дәлдік жояды. Ақылға қонымды аралық: <span class="math-inline" data-tex="10^{-6}"></span> мен <span class="math-inline" data-tex="10^{-4}"></span> арасы.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> сызықтық регрессияның кері өтуі <span class="math-inline" data-tex="X^\top"></span> матрицасын бағанға бір рет көбейтуден және сол бағанды бір рет қосудан тұрады. Екі код жолы, екеуі де осы жерде туындының анықтамасынан қорытылды.
</div>

---

## 11-бөлім. Градиентті алдық, енді түсуді құрамыз

<p>
  Қолымызда үш сан бар: −18,53, −4,415 және −2,32. Олармен не істейміз? Таңба шығынның қай жаққа қарай өсетінін айтады, демек қарама-қарсы жаққа жылжу керек. Енді қаншалықты алысқа жылжитынымызды шешу қалды.
</p>

<p>
  Туынды шығынның тек шексіз аз ығысу кезіндегі өзгерісін сипаттайды. Ол сызықтық жуықтаудың қай жерде жарамай қалатынын білмейді, сондықтан градиентті шағын көбейткішке көбейтеді. Ол оқыту жылдамдығы деп аталады және бүкіл циклде қолмен таңдалатын жалғыз сан осы.
</p>

<div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div>

<p>Қазір тұрған нүктемізден жасалған бір қадамның не беретінін кезең-кезеңімен қарайық.</p>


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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>үйлер → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>болжамдар <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>қалдықтар <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>шығын <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">градиент пен қадам</text>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<foreignObject x="270" y="41.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>градиент бағытты береді, <span data-tex="\eta"></span> қадам ұзындығын береді</span></div></foreignObject>
<g data-key="w0">
<rect x="78" y="118" width="72" height="70" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="78" y1="153.0" x2="150" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="114.0" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0,7</text>
<text x="114.0" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0,2</text>
<foreignObject x="29" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="79" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="gr">
<foreignObject x="156" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<foreignObject x="180.5" y="137.04" width="79" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\eta\,\cdot"></div></foreignObject>
<rect x="262" y="118" width="96" height="70" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="262" y1="153.0" x2="358" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="310.0" y="140.5" text-anchor="middle" font-size="14" fill="#111111">−18,53</text>
<text x="310.0" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−4,415</text>
<foreignObject x="225" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="270.5" y="185.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="w1">
<foreignObject x="370" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="434" y="118" width="100" height="70" rx="2" fill="#C29E08" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="434" y1="153.0" x2="534" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="484.0" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0,8853</text>
<text x="484.0" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0,1558</text>
<foreignObject x="399" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="274" y="185.48" width="420" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" ><span>қадамнан кейінгі <span data-tex="\mathbf{w}"></span></span></div></foreignObject>
</g>
<g data-key="bs" data-only="1">
<rect x="60" y="250" width="490" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
<text x="78" y="276" class="cap" text-anchor="start">ЫҒЫСУ ДА СОЛ ЕРЕЖЕМЕН ЖАҢАРТЫЛАДЫ</text>
<foreignObject x="78" y="284.16" width="469" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b \leftarrow 1{,}0 - 0{,}01\cdot(-2{,}32) = 1{,}0232"></div></foreignObject>
<foreignObject x="78" y="311.72" width="862" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="b"></span> үшін бөлек формула жоқ: бұл да дәл сондай параметр</span></div></foreignObject>
</g>
<g data-key="pl" data-only="1">
<rect x="586" y="96" width="340" height="266" rx="12" fill="#FFFFFF" stroke="#E4E1D7" stroke-width="1.3"/>
<text x="602" y="116" class="cap" text-anchor="start">бір қадамнан кейінгі батч шығыны</text>
<line x1="620" y1="320" x2="920" y2="320" stroke="#8A847B" stroke-width="1.4"/>
<line x1="620" y1="120" x2="620" y2="320" stroke="#8A847B" stroke-width="1.4"/>
<polyline points="620.0,215.3 641.4,255.9 662.9,285.6 684.3,304.4 705.7,312.3 727.1,309.4 748.6,295.5 770.0,270.8 791.4,235.2 812.9,188.7 834.3,131.3" fill="none" stroke="#3576C0" stroke-width="2.4"/>
<line x1="620" y1="215.3" x2="920" y2="215.3" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="626" y="209.269" class="cap" text-anchor="start">бұрын 1,6757</text>
<foreignObject x="620" y="317.72" width="105" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0"></div></foreignObject>
<text x="920" y="338" class="cap" text-anchor="end">0,028</text>
<circle cx="727.1" cy="309.4" r="5" fill="#73B222"/>
<foreignObject x="745" y="293.72" width="261" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0{,}01 \rightarrow  0{,}1704"></div></foreignObject>
</g>
<g data-key="bad" data-only="1">
<circle cx="834.3" cy="131.3" r="6" fill="#C30B0A"/>
<foreignObject x="563.286" y="131.014" width="261" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="\eta = 0{,}02 \rightarrow  3{,}0193"></div></foreignObject>
</g>
<text x="40" y="396" class="legend" text-anchor="start">жасыл: қадамның нәтижесі · қызыл: градиент және жағдайды нашарлататын қадам</text>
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
      <h4>Салмақтар мен градиент пішіндес</h4>
<p>Кері өтуден кейін бізде пішіні <span class="math-inline" data-tex="P \times  1"></span>, мысалда <span class="math-inline" data-tex="2 \times  1"></span> болатын екі баған бар: салмақтардың өзі және олардың туындылары. Әрі қарай тек арифметика.</p>
<p><div class="math-display" data-tex="[P\times 1] - \eta\,[P\times 1] = [P\times 1]\qquad [2\times 1] - \eta\,[2\times 1] = [2\times 1]"></div></p>
<p>Егер градиенттің пішіні <span class="math-inline" data-tex="1 \times  P"></span> <span class="math-inline" data-tex="(1 \times  2)"></span> болса, бұл жол орындалмас еді. Градиенттегі транспонирлеу дәл осы пішіндер сәйкестігі үшін керек.</p>
    </div>
    <div class="step-panel" data-on="w0 gr mm5" data-focus="gr">
      <div class="step-kicker">2-қадам · неге минус</div>
      <h4>Градиент шығынның қай жаққа өсетінін көрсетеді</h4>
<p>−18,53 туындысы <span class="math-inline" data-tex="w_1"></span> мәні арттырылса, шығын азаятынын білдіреді. Демек градиентке қарсы жылжу керек, яғни градиентті салмақтан шегеру керек.</p>
<p><div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p>
    </div>
    <div class="step-panel" data-on="w0 gr w1 mm5" data-focus="w1">
      <div class="step-kicker">3-қадам · жаңа салмақтар</div>
      <h4>Әр ұяшық бөлек өзгереді</h4>
<p><div class="math-display" data-tex="0{,}7 - 0{,}01\cdot(-18{,}53) = 0{,}8853, \qquad -0{,}2 - 0{,}01\cdot(-4{,}415) = -0{,}1558"></div></p>
<p>Ауданның салмағы 0,185-ке өсіп, түсу тоқтайтын 0,875 мәніне бірден жақын келді. Жастың салмағы небәрі 0,044-ке жылжыды: оның градиенті төрт есе кіші болған.</p>
    </div>
    <div class="step-panel" data-on="w1 bs mm5" data-focus="bs">
      <div class="step-kicker">4-қадам · ығысу</div>
      <h4><span class="math-inline" data-tex="b"></span> сол код жолымен жаңартылады</h4>
<p>Ығысу үшін ерекше ереже жоқ, кодта ол әдетте жеке айнымалыға да бөлінбейді.</p>
    </div>
    <div class="step-panel" data-on="w1 bs pl" data-focus="pl">
      <div class="step-kicker">5-қадам · қадам қаншалықты ұзын</div>
      <h4>Қадамнан кейінгі шығын <span class="math-inline" data-tex="\eta"></span> бойынша монотонды өзгермейді</h4>
<p><span class="math-inline" data-tex="\eta = 0{,}01"></span> болғанда батчтың шығыны бір қадамда 1,6757-ден 0,1704-ке, он есеге жуық төмендейді. Әрі қарай қисық жоғары көтеріледі.</p>
<p>Мұнда ең жақсы жалғыз қадам шамамен 0,0085, бірақ соның соңына түсудің қажеті жоқ: келесі қадам бәрібір басқа нүктеден жасалады.</p>
    </div>
    <div class="step-panel" data-on="pl bad" data-focus="bad">
      <div class="step-kicker">6-қадам · қадам бәрін бұзғанда</div>
      <h4>Шектен кейін шығын өсе бастайды</h4>
<p><span class="math-inline" data-tex="\eta = 0{,}02"></span> болғанда қадамнан кейінгі шығын 3,0193-ке тең, бұл алдыңғысынан екі есе нашар. Бағыт дұрыс болған, ал ұзындық дұрыс емес.</p>
<p>Шекті дәл есептеуге болады: ол екінші ретті туындылар матрицасының ең үлкен меншікті мәнінің екі еселенген кері шамасына тең. Бүкіл оқыту жиынында ол 0,0185: <span class="math-inline" data-tex="\eta = 0{,}01"></span> болғанда түсу 0,1049 шығынына жинақталады, ал <span class="math-inline" data-tex="\eta = 0{,}02"></span> болғанда салмақтар 214-қадамда шектен шығып кетеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>Неге қисықтағы ең жақсы қадамды алмаймыз:</strong> <span class="math-inline" data-tex="\eta \approx 0{,}0085"></span> болғанда шығын ең көп азаяды, бірақ схемадағы қисық нақты бір нүктеден жасалған бір қадам үшін салынған. Келесі қадамда нүкте де, қисық та басқа, «оңтайлы» қадам да басқа. Ең жақсы қадам емес, бүкіл жол бойына қауіпсіз қадам таңдалады, ол әрқашан едәуір кіші болады.
</div>

<p>
  Әрі қарай цикл қайталанады: жаңа тура өту, жаңа шығын, жаңа градиент. Барлық 150 үйде <span class="math-inline" data-tex="\eta = 0{,}01"></span> болғанда шығын бірінші қадамда 1,6718-ден 0,2149-ға түседі, отызыншы қадамға қарай 0,1196-ға, үш мыңыншы қадамға қарай 0,1049-ға жетеді. Бұл кезде параметрлер <span class="math-inline" data-tex="\mathbf{w} = (0{,}8751;\ -0{,}36)^\top"></span> және <span class="math-inline" data-tex="b = 1{,}3869"></span> мәндеріне келеді.
</p>

<p>
  Отызыншыдан үш мыңыншы қадамға дейін шығын небәрі 0,015-ке жақсарады, сондықтан оқыту қисығының ұзын құйрығы қымбатқа түседі, ал пайдасы аз.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> бағытты кері өту береді, ұзындықты сіз таңдайсыз. Бағыттағы қате модельді басқа жаққа апарады, тым ұзын қадам шығынды өсіріп жібереді, тым қысқа қадам жай ғана уақыт алады. Осы үш қатенің тек екіншісі оқытуды қайтымсыз бұзады.
</div>

---

## 12-бөлім. Кестеден кодқа: бір нәрсенің үш нұсқасы

<p>
  Бүкіл математиканы кодқа жинайық. Нақты жобаларда деректер CSV-ден оқылады, дерекқордан жүктеледі немесе API арқылы алынады. Мұнда кестеден оқытылған модельге дейінгі жолды қадамдап бақылау үшін шағын жиынды тікелей кодта қалдырамыз.
</p>

### Деректер: тізім → pandas → NumPy

<p>
  Деректерді pandas-та кесте түрінде ұстаған ыңғайлы, ал NumPy-ға модельге керек бағандарды ғана аударамыз: белгілер <span class="math-inline" data-tex="X"></span> және таргет <span class="math-inline" data-tex="\mathbf{y}"></span>.
</p>

<pre><code>import numpy as np
import pandas as pd

# 1-қадам. Шикі деректер: сату туралы хабарландырулардың тізімі.
# Әр үй бір сөздік; іс жүзінде мұнда CSV немесе ДҚ жолдары тұрар еді.
listings = [
    {"address": "12 Үйеңкі",     "area_m2": 40,  "age_years": 20, "price_mln": 4.14},
    {"address": "5 Емен",        "area_m2": 80,  "age_years": 10, "price_mln": 7.85},
    {"address": "71 Қарағай",    "area_m2": 60,  "age_years": 40, "price_mln": 4.90},
    {"address": "9 Самырсын",    "area_m2": 100, "age_years": 20, "price_mln": 9.55},
    # ... оқыту жиынында барлығы 150 жол
]

# 2-қадам. pandas-қа саламыз: енді бұл үйреншікті кесте.
df = pd.DataFrame(listings)
print(df.head())
print(df[["area_m2", "age_years", "price_mln"]].describe())   # шашырауға қараймыз

# 3-қадам. NumPy-ға тек керек бағандарды аламыз: X белгілері және y таргеті.
# Модель DataFrame-мен емес, сандық массивтермен жұмыс істейді.
X = df[["area_m2", "age_years"]].to_numpy(dtype=float)   # (n, 2)
y = df["price_mln"].to_numpy(dtype=float)                # (n,)</code></pre>

<div class="callout-blue">
  <strong>Белгілер неге онға бөлінеді:</strong> аудан ондаған және жүздеген, жас бірлік және ондаған сандармен өлшенеді. Сол күйінде қалдырсақ, тек өлшем бірліктерінің кесірінен бір белгінің градиенті он есе үлкен болып шығады, ал рұқсат етілген түсу қадамы мыңдаған есе азаяды. Орнықтылық үшін жасауға болатын нәрселердің ішінде бір масштабқа келтіру ең арзаны.
</div>

<pre><code># Масштабтау: аудан он м² есебімен, жас онжылдықпен.
# Мақалада x1 және x2 деп жазылған нәрсенің дәл өзі.
X = X / np.array([10.0, 10.0])

# Жалпырақ тәсіл: орташасы 0, шашырауы 1 болатындай стандарттау:
# X = (X - X.mean(axis=0)) / X.std(axis=0)</code></pre>

### 1-нұсқа. NumPy-дағы жай функциялар

<p>
  Бұл 6–11-бөлімдердің математикасы: модель матрицалық көбейтуден, оқыту forward → loss → backward → update циклінен тұрады. Мұндағы әр жол жоғарыда қолмен қорытылған.
</p>

<pre><code>def forward(X, w, b):                  # FORWARD: ŷ = X · w + b
    return X @ w + b                   # [n,2]·[2,1] → [n,1]

def mse(yhat, y):                      # LOSS: қатенің орташа квадраты
    return np.mean((yhat - y) ** 2)

def gradients(X, y, yhat):             # BACKWARD: 9-бөлімде қорытылған
    g = 2 / len(y) * (yhat - y)        # қате сигналы, [n]
    return X.T @ g, g.sum()            # ∂L/∂w: [2], ∂L/∂b: сан

w = np.array([0.7, -0.2])              # 7-бөлімдегі бастапқы жорамал
b = 1.0
eta = 0.01                             # learning rate, қадам ұзындығы

for step in range(3000):               # төрт әрекеттен тұратын сол цикл
    yhat = forward(X, w, b)
    dw, db = gradients(X, y, yhat)
    w -= eta * dw                      # UPDATE: θ ← θ − η · ∂L/∂θ
    b -= eta * db

print(np.round(w, 4), round(b, 4))     # [0.8751 -0.36 ] 1.3869
print(round(mse(forward(X, w, b), y), 4))   # 0.1049</code></pre>

### Градиентті формуласыз тексеру

<p>
  Қолмен қорытылған backward-қа сенбес бұрын оны сандық туындымен салыстырған жөн. Бұл әмбебап тәсіл, кез келген модельге жарайды.
</p>

<pre><code>def numeric_grad(X, y, w, b, eps=1e-6):
    g = np.zeros_like(w)
    for p in range(len(w)):
        e = np.zeros_like(w); e[p] = eps
        g[p] = (mse(forward(X, w + e, b), y) -
                mse(forward(X, w - e, b), y)) / (2 * eps)
    gb = (mse(forward(X, w, b + eps), y) -
          mse(forward(X, w, b - eps), y)) / (2 * eps)
    return g, gb
</code></pre>

### Градиенттік түсусіз аналитикалық шешім

<p>
  Сызықтық регрессияда MSE минимумын ең кіші квадраттар әдісімен тікелей табуға болады. Бұл ереже емес, ерекше жағдай: нейрондық желі үшін мұндай формула жоқ.
</p>

<pre><code># w = (XᵀX)⁻¹ Xᵀy, бірлер бағаны b ығысуын өзіне алады.
Xb = np.hstack([X, np.ones((len(y), 1))])
theta = np.linalg.solve(Xb.T @ Xb, Xb.T @ y)

print(np.round(theta, 4))   # [ 0.8747 -0.3602  1.3901 ]
# сандар дерлік бірдей: 3000 қадамда түсу минимумның өзіне әлі жеткен жоқ</code></pre>

### 2-нұсқа. Сол код, бірақ объектілік түрде

<p>
  Математика өзгермейді: сол forward, loss, градиенттер және қадам класқа жиналады. Бұл модельдердің кітапханалардағы құрылысына көшу.
</p>

<pre><code>class LinearRegression:
    def __init__(self, n_features):
        self.w = np.zeros(n_features)      # белгілердің салмақтары
        self.b = 0.0                       # ығысу

    def forward(self, X):                  # FORWARD
        return X @ self.w + self.b

    def loss(self, yhat, y):               # LOSS
        return np.mean((yhat - y) ** 2)

    def backward(self, X, y, yhat):        # BACKWARD
        g = 2 / len(y) * (yhat - y)
        self.dw = X.T @ g
        self.db = g.sum()

    def step(self, eta):                   # UPDATE
        self.w -= eta * self.dw
        self.b -= eta * self.db

    def fit(self, X, y, eta=0.01, epochs=3000):
        for _ in range(epochs):
            yhat = self.forward(X)
            self.backward(X, y, yhat)
            self.step(eta)

model = LinearRegression(n_features=2)
model.fit(X, y)
print(np.round(model.w, 4), round(model.b, 4))</code></pre>

### 3-нұсқа. PyTorch және autograd

<p>
  Цикл сол күйінде қалады, бірақ градиенттерді қолмен қорытудың орнына <code>loss.backward()</code> шақырылады. PyTorch 8-бөлімде біз салған графты дәл сол қалпында құрады да, сол жергілікті туындыларды көбейте отырып, оны кері ретпен өтеді.
</p>

<pre><code>import torch
import torch.nn as nn

Xt = torch.tensor(X, dtype=torch.float32)
yt = torch.tensor(y, dtype=torch.float32).unsqueeze(1)

model = nn.Linear(2, 1)                    # MODEL: ŷ = X·w + b
loss_fn = nn.MSELoss()                     # LOSS
opt = torch.optim.SGD(model.parameters(), lr=0.01)   # UPDATE

for step in range(3000):
    yhat = model(Xt)                       # FORWARD
    loss = loss_fn(yhat, yt)               # LOSS
    opt.zero_grad()                        # алдыңғы градиенттерді нөлдеу
    loss.backward()                        # біздің формулалардың орнына BACKWARD
    opt.step()                             # UPDATE

print(model.weight.detach().numpy().round(4),
      model.bias.detach().numpy().round(4))</code></pre>

<div class="callout-yellow">
  <strong><code>zero_grad</code> не үшін керек:</strong> PyTorch градиенттерді қайта жазбайды, жинақтайды. <code>backward()</code> алдында оларды нөлдемесеңіз, жаңа градиентке ескісі қосылып, қадам басқа жаққа кетеді. Оқыту циклін алғаш рет өз бетімен жазғанда ең жиі кездесетін қате осы.
</div>

### Бір оқыту қадамының қорытынды картасы

<table class="shape-table">
  <tr><th>Әрекет</th><th>Формула</th><th>NumPy</th><th>PyTorch</th></tr>
  <tr><td>forward</td><td><span class="math-inline" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b"></span></td><td><code>X @ w + b</code></td><td><code>model(Xt)</code></td></tr>
  <tr><td>loss</td><td><span class="math-inline" data-tex="L = \frac{1}{N}\sum_{n=1}^{N}(\hat y_n - y_n)^2"></span></td><td><code>((yhat - y) ** 2).mean()</code></td><td><code>loss_fn(yhat, yt)</code></td></tr>
  <tr><td>backward</td><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}} L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})"></span></td><td><code>X.T @ g</code></td><td><code>loss.backward()</code></td></tr>
  <tr><td>update</td><td><span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span></td><td><code>w -= eta * dw</code></td><td><code>opt.step()</code></td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> PyTorch біз қолмен есептегеннің дәл өзін есептейді. Кітапхана мұны тек жылдамырақ орындайды және әр жаңа модель үшін туындыларды қайта қорытуды талап етпейді.
</div>


---

## 13-бөлім. Оқыту анатомиясы: барлық модель осылай құрылған

<p>
  Жоғарыда талданғандардың ешқайсысы тек сызықтық регрессияға тән емес. Бұл кез келген модельді градиенттік түсумен оқытудың қаңқасы. Блоктардың мазмұны өзгереді, реті өзгермейді. Әр буын қолмен есептелгендіктен, енді осы қаңқаға тұтас қарауға болады.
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
<text x="480" y="34" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">Task · Data · Model · Loss: барлық модельге бір қаңқа</text>
<rect x="30" y="54" width="376" height="432" rx="14" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/>
<text x="54" y="92" font-size="20" fill="#111111" font-weight="800" text-anchor="start">Оқыту анатомиясы</text>
<text x="54" y="124" font-size="15" fill="#111111" font-weight="400" text-anchor="start">Сызықтық регрессиядан GPT-ге дейін</text>
<text x="54" y="146" font-size="15" fill="#111111" font-weight="400" text-anchor="start">кез келген модель бірдей оқытылады.</text>
<text x="54" y="186" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Төрт блок</text>
<text x="54" y="214" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Task</text>
<foreignObject x="122" y="191" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>жалпы не істейміз</span></div></foreignObject>
<text x="54" y="242" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Data</text>
<foreignObject x="122" y="219" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>мысалдар <span data-tex="(x,\  y)"></span></span></div></foreignObject>
<text x="54" y="270" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Model</text>
<foreignObject x="122" y="247" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>оқытатынымыз</span></div></foreignObject>
<text x="54" y="298" font-size="15" fill="#C30B0A" font-weight="700" text-anchor="start">Loss</text>
<foreignObject x="122" y="275" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>қаншаға қателеседі</span></div></foreignObject>
<text x="54" y="346" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Бір цикл, мыңдаған қайталау</text>
<foreignObject x="54" y="361" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject>
<text x="192" y="381" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">модель болжайды</text>
<foreignObject x="54" y="393" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject>
<text x="192" y="413" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">шығын қатені есептейді</text>
<foreignObject x="54" y="425" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject>
<text x="192" y="445" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">модель жаңарады</text>
<g data-key="task"><rect x="620" y="54" width="240" height="62" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="80" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Task</text><text x="740" y="102" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">шығын түрін анықтайды</text><line x1="740" y1="118" x2="740" y2="146" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/></g>
<g data-key="loss"><rect x="620" y="150" width="240" height="92" rx="14" fill="#FFF7F7" stroke="#C30B0A" stroke-width="1.6"/><text x="740" y="176" font-size="17" fill="#C30B0A" font-weight="700" text-anchor="middle">Loss</text><foreignObject x="630" y="186" width="220" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject><text x="740" y="228" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">модельдің қатесі бір санмен</text></g>
<g data-key="data"><rect x="424" y="264" width="122" height="110" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="485" y="294" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Data</text><foreignObject x="430" y="306" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="(x,\ y)"></div></foreignObject><text x="485" y="348" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">кіріс пен жауап</text><line x1="548" y1="290" x2="616" y2="212" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><line x1="548" y1="348" x2="616" y2="426" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><foreignObject x="551" y="224" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="551" y="390" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="x"></div></foreignObject></g>
<g data-key="model"><rect x="620" y="396" width="240" height="80" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="424" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Model</text><foreignObject x="630" y="436" width="220" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject></g>
<g data-key="cycle" data-only="1"><path d="M 680 394 C 628 358 628 280 680 244" fill="none" stroke="#8F7406" stroke-width="2.8" marker-end="url(#cy-ary)"/><path d="M 800 244 C 852 280 852 358 800 394" fill="none" stroke="#C30B0A" stroke-width="2.8" stroke-dasharray="7 5" marker-end="url(#cy-arr)"/><rect x="658" y="292" width="164" height="54" rx="27" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><text x="740" y="311" font-size="12" fill="#5E5850" font-weight="400" text-anchor="middle">бір оқыту қадамы</text><foreignObject x="660" y="317" width="160" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject><foreignObject x="576" y="293" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#8F7406;font-weight:400;justify-content:flex-end" data-tex="\hat y"></div></foreignObject><text x="626" y="338" font-size="12.5" fill="#8F7406" font-weight="700" text-anchor="end">алға</text><foreignObject x="854" y="293" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\nabla_\theta L"></div></foreignObject><text x="854" y="338" font-size="12.5" fill="#9C0908" font-weight="700" text-anchor="start">артқа</text></g>
<text x="40" y="508" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">көк блоктар: есеп беретіндер · қызыл: қатені өлшеп, градиенттерді шығаратын блок</text>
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
<p>Машиналық оқытудың кез келген есебінде Task, Data, Model және Loss бар. Қалғаны іске асыру бөлшектеріне жатады: ішінде қандай модель тұр және градиент қалай есептеледі.</p>
<p>Бұл бөлім мақаланың соңында тұр, өйткені енді төрт сөздің әрқайсысының сіз қолмен есептеген нақты мазмұны бар.</p>
    </div>
    <div class="step-panel" data-on="task" data-focus="task">
      <div class="step-kicker">2-қадам · Task</div>
      <h4>Есеп қалғанының бәрін анықтайды</h4>
<p>Біз бағаны, яғни үздіксіз санды болжаймыз. Шығын функциясын таңдау да осыдан шығады: регрессияға қатенің квадраты, классификацияға кросс-энтропия алынады.</p>
<p>Төрт блоктың ішінде тек Task таңдалмайды: ол сырттан беріледі.</p>
    </div>
    <div class="step-panel" data-on="data" data-focus="data">
      <div class="step-kicker">3-қадам · Data</div>
      <h4>«Кіріс → дұрыс жауап» жұптары</h4>
<p>Біз үшін бұл 150 үй: биіктігі бірдей екі матрица, <span class="math-inline" data-tex="X"></span> және <span class="math-inline" data-tex="y"></span>. Деректер оқыту кезінде өзгермейді және модельдің нені үйрене алатынын толық анықтайды.</p>
<p>Бұл шектеудің нақты екені 1-бөлімде көрінді: тек аудан бойынша шығын 0,4213, екі белгі бойынша 0,1049.</p>
    </div>
    <div class="step-panel" data-on="model" data-focus="model">
      <div class="step-kicker">4-қадам · Model</div>
      <h4>Оқытатынымыз</h4>
<p>Мұнда бұл үш сан және <span class="math-inline" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b"></span> ережесі. Логистикалық регрессияда сигмоида, нейрондық желіде бірнеше қабат, трансформерде миллиардтаған салмақ қосылады.</p>
<p>Модель <span class="math-inline" data-tex="x"></span> қабылдап, <span class="math-inline" data-tex="\hat y"></span> береді. Одан басқа ештеңе талап етілмейді.</p>
    </div>
    <div class="step-panel" data-on="loss" data-focus="loss">
      <div class="step-kicker">5-қадам · Loss</div>
      <h4>Азайтуға болатын бір сан</h4>
<p>Loss <span class="math-inline" data-tex="\hat y"></span> мәнін нақты жауаппен салыстырып, скаляр шығарады. Дәл скаляр керек: қалдықтар бағанына қарап қай модель жақсы екенін айту мүмкін емес, ал бір санға қарап айтуға болады.</p>
<p>Бұл санның әр параметр бойынша туындысы бар, параметрлер сол бойынша жаңартылады.</p>
    </div>
    <div class="step-panel" data-on="task loss data model cycle" data-focus="cycle">
      <div class="step-kicker">6-қадам · цикл</div>
      <h4>Болжам алға, градиенттер артқа</h4>
<p>Модель <span class="math-inline" data-tex="\hat y"></span> мәнін Loss-қа береді, Loss градиенттерді Model-ге қайтарады, параметрлер градиентке қарсы бір қадам жылжиды. Бір айналым бір оқыту қадамын береді, мұндай айналым мыңдап саналады.</p>
<p>Бөлімдерде біз дәл осы айналымды өттік: 6 және 7-бөлімдерде forward пен шығын, 8–10-бөлімдерде backward, 11-бөлімде қадам. Оқытуда бұдан артық ештеңе болмайды: сызықтық регрессияда да, тілдік модельде де.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Тек блоктардың мазмұны өзгереді. Сол кесте үш түрлі модель үшін мынадай.
</p>

<table class="shape-table">
  <tr><th>Блок</th><th>Сызықтық регрессия</th><th>Логистикалық регрессия</th><th>Толық байланысқан желі</th></tr>
  <tr><td>Тура өту</td><td><span class="math-inline" data-tex="X\mathbf{w}+b"></span></td><td><span class="math-inline" data-tex="\sigma(X\mathbf{w}+b)"></span></td><td>активациялары бар бірнеше <span class="math-inline" data-tex="AW+\mathbf{b}"></span> қабаты</td></tr>
  <tr><td>Шығын</td><td>MSE</td><td>кросс-энтропия</td><td>кросс-энтропия немесе MSE</td></tr>
  <tr><td>Қате сигналы</td><td><span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td><span class="math-inline" data-tex="\frac{1}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td>дәл сондай, әрі қарай қабаттар арқылы</td></tr>
  <tr><td>Салмақтар градиенті</td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал}"></span></td><td><span class="math-inline" data-tex="X^\top\cdot\text{сигнал}"></span></td><td>әр қабатта <span class="math-inline" data-tex="A^\top\cdot\text{сигнал}"></span></td></tr>
  <tr><td>Қадам</td><td colspan="3"><span class="math-inline" data-tex="\theta\leftarrow\theta-\eta\nabla_\theta L"></span>, барлық жерде бірдей</td></tr>
</table>

<p>
  Салмақтар градиентінің жолы үш модельде де бірдей. Кірістердің транспонирленген матрицасын қате сигналына көбейту сызықтық регрессияның ғана формуласы емес, сигнал қайдан келсе де, сызықтық қабаттың жалпы ережесі.
</p>

<p>numpy-дағы бүкіл оқыту циклі бес жолға сыяды, әрқайсысы талданып қойған:</p>

<pre><code>for step in range(3000):
    yhat = X @ w + b          # forward, 6-бөлім
    g    = 2 / len(y) * (yhat - y)   # қате сигналы, 9-бөлім
    w   -= eta * (X.T @ g)    # салмақтар градиенті
    b   -= eta * g.sum()      # ығысу градиенті
</code></pre>

<p>
  PyTorch-та <code>g</code> жолы <code>loss.backward()</code> жолына, ал соңғы екеуі <code>opt.step()</code> жолына ауысады, бірақ онда есептелетіні бірдей: кітапхана 8-бөлімдегі сол графты құрады да, сол жергілікті туындыларды көбейте отырып, оны кері ретпен өтеді.
</p>

### Жатқа қалпына келтіре алу керек

<div class="end-list">
  <ol>
    <li>Деректер биіктігі бірдей екі матрицамен беріледі: <span class="math-inline" data-tex="X\in\mathbb{R}^{N\times P}"></span> және <span class="math-inline" data-tex="\mathbf{y}\in\mathbb{R}^{N\times 1}"></span>. Жол объектіге, баған белгіге сәйкес келеді.</li>
    <li>Модель <span class="math-inline" data-tex="P+1"></span> саннан тұрады: <span class="math-inline" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b"></span>. Матрицалық жазба индекстер бойынша сол қосындыны есептейді, бірақ ұзармайды.</li>
    <li>Шығын: <span class="math-inline" data-tex="L = \frac{1}{N}\sum_{n=1}^{N}(\hat y_n - y_n)^2"></span>. Оның түбірі жауаптың өлшем бірлігін қайтарады.</li>
    <li>Жергілікті туындылар: <span class="math-inline" data-tex="\partial\ell/\partial\hat y = 2(\hat y - y)"></span>, <span class="math-inline" data-tex="\partial\hat y/\partial w_p = x_p"></span>, <span class="math-inline" data-tex="\partial\hat y/\partial b = 1"></span>.</li>
    <li>Тізбектік ереже оларды жол бойымен көбейтіп, объектілер бойынша қосады, осыдан <span class="math-inline" data-tex="\nabla_{\mathbf{w}}L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})"></span>.</li>
    <li><span class="math-inline" data-tex="X^\top"></span> объектілер осін жинап, белгілер осін қалдыру үшін пайда болады.</li>
    <li>Ығысуды алға көшіру артқа қосуға айналады: <span class="math-inline" data-tex="\partial L/\partial b = \frac{2}{N}\sum_n (\hat y_n - y_n)"></span>.</li>
    <li>Градиенттің пішіні әрқашан параметрдің пішініне тең. Бұл кез келген қорытудың бірінші тексеруі.</li>
    <li>Аналитикалық градиент сандық түрде тексеріледі: <span class="math-inline" data-tex="\varepsilon=10^{-6}"></span> болғанда <span class="math-inline" data-tex="(L(\theta+\varepsilon)-L(\theta-\varepsilon))/2\varepsilon"></span>.</li>
    <li>Қадам: <span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span>. Бағытты градиент береді, ұзындықты өзіміз таңдаймыз; орнықтылық шегі <span class="math-inline" data-tex="2/\lambda_{\max}"></span>.</li>
  </ol>
</div>

<p>
  Сызықтық регрессияны талдап шықтыңыз, енді қазіргі модельдерді оқытудың қаңқасы сізге таныс. Әрі қарай вариациялар: басқа архитектуралар, басқа шығын функциялары, басқа оптимизаторлар. Оқыту циклі сол күйінде қалады: forward, шығын, backward, қадам, миллиондаған рет.
</p>

