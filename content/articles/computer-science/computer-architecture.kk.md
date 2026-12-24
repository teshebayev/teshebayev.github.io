<p class="lead">
  Компьютер архитектурасы бір ыңғайсыз жайтқа жауап береді: процессор қалғанының бәрінен жүздеген мың есе жылдам. Бір жадтың орнына екі жад, шинадағы сымдардың үш тобы, процессор ішіндегі кэштер, қасындағы чипсет: біз талдайтын нәрсенің бәрі осы алшақтықты бірдеңемен жабу үшін ойлап табылған.
</p>

<p>
  Компьютерді нөлден құрастырамыз: процессор мен жадтан бастаймыз, перифериялық құрылғыларды қосамыз, бәрін шинамен байланыстырамыз. Содан кейін бұл құрылымның шегі қай жерде екенін және оның қазіргі аналық платада неге айналғанын көреміз. Соңында сигналдың бүкіл жолын екі рет жүріп өтеміз: ойын белгішесін екі рет шертуден монитордағы бірінші кадрға дейін.
</p>

<p>
  Ешқандай дайындық керек емес: электрониканы да, бағдарламалауды да білу шарт емес. Мақаладағы барлық сан 2020-жылдардағы үстел компьютеріне тән. Олар дәлдік үшін емес, масштабты сезіну үшін берілген.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Не керек</span> <strong>Қызығушылықтан басқа ештеңе</strong>
    <p>Жүйелік блоктың ішінде процессор мен жад бар екенін білсеңіз жеткілікті.</p>
  </div>
  <div class="contract-card">
    <span>Ортақ мысал</span> <strong>Бір үстел компьютері</strong>
    <p>CPU 3,2 ГГц, екі арналы DDR5-6400, 7 ГБ/с NVMe SSD, 8 ГБ ойын. Бұл сандар бүкіл мақалада қолданылады.</p>
  </div>
  <div class="contract-card">
    <span>Не аласыз</span> <strong>Схеманы түсіндіре аласыз</strong>
    <p>RAM мен ROM не үшін бөлек керек, фон Нейманның тар жері деген не және неге бейнекарта процессорға, ал тінтуір чипсетке қосылған.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>деректер, жад, сақтау құрылғылары</span> <span><i style="background:#C29E08"></i>жұмыс істейтіндер: процессор, чипсет</span> <span><i style="background:#73B222"></i>нәтиже, сыртқа шығару</span> <span><i style="background:#C30B0A"></i>тар жер, шығын, күту</span>
</div>


<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, схеманың тек айқын көрініп тұрған бөлігіне қараңыз. Схема қайта салынбайды: екінші қадамда сол жақта тұрған блок жетінші қадамда да сол жерде қалады, тек белгіленген бөлігі ауысады. Сахна фокуста тұрғанда пернетақтадағы көрсеткілер жұмыс істейді.
</div>

## 1-бөлім. Орталық бөлік: процессор және екі жад

<p>
  <strong>Компьютер архитектурасы</strong> компьютердің қандай бөліктерден құралғанын және сол бөліктердің өзара қалай келісетінін сипаттайды: кім кімге нені және қандай ретпен береді. Әрі қарай бұл схеманы өзіміз құрамыз: блоктарды бір-бірлеп қосып, әр жолы оның не үшін керек болғанын сұраймыз.
</p>

<p>
  Бәрі екі нәрседен басталады: біреуі <em>есептейді</em>, екіншісі <em>есте сақтайды</em>. Есептейтіні <strong>орталық процессор</strong> (CPU): ол жадтан кезекті команданы алып, орындайды және қалған құрылғылардың бәрін басқарады. Есте сақтайтыны <strong>жедел жад</strong> (RAM, ЖЕСҚ): онда қазір орындалып жатқан бағдарлама да, сол бағдарлама жұмыс істейтін деректер де жатады. Процессор мен ішкі жад бірігіп <strong>орталық бөлікті</strong>, яғни бүкіл машинаны басқаратын блокты құрайды.
</p>

<p>
  Жедел жадтың өзі ғана жеткіліксіз. Жедел жад <strong>энергияға тәуелді</strong>: ол деректерді қуат беріліп тұрғанда ғана сақтайды. Қуат өшсе, ондағы ақпарат жоғалады. Компьютер қосылған сәтті елестетіңіз: жедел жад бос, процессор дискіні оқи алмайды (қандай диск қосылғанын да, онымен қалай сөйлесу керегін де әлі білмейді), бағдарлама жоқ. Бірінші команданы алатын жер жоқ.
</p>

<p>
  Сондықтан қасына екінші жад, <strong>тұрақты жад</strong> (ROM, ТЕСҚ) қойылады. Ол энергияға тәуелсіз, шағын (әдетте ондаған мегабайт) және алдын ала жазылған: онда бастапқы жүктеу нұсқаулары мен жүйенің негізгі баптаулары бар BIOS/UEFI микробағдарламасы жатады. Процессор жұмысын дәл осыдан бастайды.
</p>

<p>Орталық бөлікті қадам-қадаммен құрастырайық.</p>

<div class="stage" id="stageCore" tabindex="0">
  <div class="stage-figure">
<svg id="cp" viewBox="0 0 960 480" role="img" aria-label="Компьютердің орталық бөлігі: процессор, жедел жад, тұрақты жад">
  <style>
    #cp { font-family: Helvetica, Arial, sans-serif; }
    #cp .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #cp .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #cp .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #cp .br  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #cp .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 6; }
    #cp .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #cp .lbl { font-size: 16px; fill: #111111; }
    #cp .cap { font-size: 13px; fill: #5E5850; }
    #cp .capr { font-size: 13.5px; fill: #C30B0A; }
    #cp .capg { font-size: 13.5px; fill: #4d7a15; }
    #cp .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #cp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="cp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="core">
    <rect x="60" y="95" width="520" height="305" rx="16" class="frame"/>
    <text x="62" y="82" class="cap">ОРТАЛЫҚ БӨЛІК: сырттан ештеңе қосылмай-ақ жұмыс істейді</text>
  </g>

  <g data-key="cpu">
    <rect x="90" y="130" width="200" height="110" rx="10" class="by"/>
    <text x="190" y="172" class="big" text-anchor="middle">CPU</text>
    <text x="190" y="197" class="cap" text-anchor="middle">процессор</text>
    <text x="190" y="219" class="cap" text-anchor="middle">командаларды орындайды</text>
  </g>

  <g data-key="ram">
    <rect x="350" y="130" width="210" height="110" rx="10" class="bx"/>
    <text x="455" y="168" class="lbl" text-anchor="middle">RAM (ЖЕСҚ)</text>
    <text x="455" y="192" class="cap" text-anchor="middle">бағдарлама мен деректер,</text>
    <text x="455" y="212" class="cap" text-anchor="middle">қуат барда ғана</text>
  </g>

  <g data-key="busram">
    <line x1="292" y1="185" x2="348" y2="185" class="edge" marker-start="url(#cp-arw)" marker-end="url(#cp-arw)"/>
    <text x="320" y="172" class="cap" text-anchor="middle">шина</text>
  </g>

  <g data-key="rom">
    <rect x="350" y="290" width="210" height="90" rx="10" class="bx"/>
    <text x="455" y="325" class="lbl" text-anchor="middle">ROM (ТЕСҚ)</text>
    <text x="455" y="350" class="cap" text-anchor="middle">BIOS/UEFI бағдарламасы,</text>
    <text x="455" y="370" class="cap" text-anchor="middle">біржола жазылған</text>
  </g>

  <g data-key="busrom">
    <path d="M 190 240 L 190 335 L 348 335" class="edge" marker-end="url(#cp-arw)"/>
    <text x="200" y="325" class="cap">қосылғанда оқылады</text>
  </g>

  <g data-key="vol" data-only="1">
    <rect x="630" y="130" width="300" height="110" rx="10" class="br"/>
    <text x="648" y="165" class="lbl">Қуат өшті</text>
    <text x="648" y="192" class="capr">RAM бос</text>
    <text x="648" y="214" class="capr">сақталмағанның бәрі жоғалды</text>
  </g>

  <g data-key="nonvol" data-only="1">
    <rect x="630" y="290" width="300" height="90" rx="10" class="bg"/>
    <text x="648" y="325" class="lbl">ROM әрқашан есте сақтайды</text>
    <text x="648" y="352" class="capg">сондықтан іске қосу содан басталады</text>
  </g>

  <g data-key="boot" data-only="1">
    <rect x="630" y="130" width="300" height="250" rx="10" class="bg"/>
    <text x="648" y="162" class="lbl">Суық іске қосу</text>
    <text x="648" y="196" class="cap">1 · қуат бар, RAM бос</text>
    <text x="648" y="226" class="cap">2 · CPU команданы ROM-нан оқиды</text>
    <text x="648" y="256" class="cap">3 · BIOS жабдықты тексереді</text>
    <text x="648" y="286" class="cap">4 · жүктеуіш ОЖ-ны RAM-ға салады</text>
    <text x="648" y="316" class="cap">5 · әрі қарай бәрі RAM-да</text>
    <text x="648" y="352" class="capg">қайта жүктегенше ROM керек емес</text>
  </g>

  <text x="60" y="462" class="legend">сары: жұмыс істеп тұрған бөлік · көк: жад пен деректер · жасыл: қуат өшсе де сақталатыны · қызыл: жоғалту</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="core" data-focus="core">
      <div class="step-kicker">1-қадам · не құрастырамыз</div>
      <h4>Үзік сызықтың іші қазірдің өзінде компьютер</h4>
      <p>Әзірге мониторды да, пернетақтаны да, дискіні де қосқан жоқпыз. Соған қарамастан осы сызықтың ішінде бағдарламаны орындауға керектің бәрі бар: орындаушы және оның жады.</p>
      <p>Кейін пайда болатын қалған нәрсенің бәрі осы блокқа сырттан дерек беріп, одан нәтиже алу үшін керек.</p>
    </div>
    <div class="step-panel" data-on="core cpu" data-focus="cpu">
      <div class="step-kicker">2-қадам · орындаушы</div>
      <h4>Процессор: команданы алу, орындау, қайталау</h4>
      <p>CPU бір циклді қайталай береді: жадтан кезекті команданы алады, оның мағынасын ашады, орындайды, келесісін алады. Біздің процессор мұны секундына 3,2 миллиард рет жасайды, яғни бір такт 0,3125 наносекундқа созылады.</p>
      <p>Сонымен қатар процессор қалған құрылғыларды басқарады: қашан қайсысына жүгінетінін өзі шешеді.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram" data-focus="ram">
      <div class="step-kicker">3-қадам · жұмыс жады</div>
      <h4>RAM: процессор дәл қазір жұмыс істеп тұрған деректер</h4>
      <p>Жедел жад жылдам әрі энергияға тәуелді. Онда іске қосылған бағдарламалар мен олардың деректері жатады: ашық құжат, ойын әлемінің күйі, браузер қойындыларының мазмұны.</p>
      <p>Қазіргі әдеттегі көлемі 16–64 ГБ. Дискінің бүкіл мазмұнын онда ұстаудың қажеті де, мүмкіндігі де жоқ: ол жүздеген есе кіші, ал бір гигабайты ондаған есе қымбат.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram busram" data-focus="busram">
      <div class="step-kicker">4-қадам · байланыс</div>
      <h4>Екеуі үздіксіз дерек алмасады</h4>
      <p>Процессор жедел жадпен тікелей байланысқан және оған үздіксіз жүгінеді: командаларды оқиды, деректерді оқиды, нәтижелерді жазады. Бұл компьютердегі ең көп жүктелген бағыт, 3-бөлімде оны жеке сымдарына дейін талдаймыз.</p>
      <p>Командалар мен деректер <em>бір ғана</em> жадта жатады және бір жолмен жүреді. 4-бөлімде бүкіл құрылымның басты шектеуі осыдан шығады.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram busram rom busrom vol nonvol" data-focus="rom vol nonvol">
      <div class="step-kicker">5-қадам · екінші жад</div>
      <h4>ROM бір ғана сәт үшін, іске қосылу үшін керек</h4>
      <p>Екі жадтың басты айырмасы жылдамдығында немесе көлемінде емес, сақтау мерзімінде. RAM деректі ток барда ғана сақтайды. ROM қуат өшсе де мазмұнын жоғалтпайды.</p>
      <p>Сондықтан бір жадпен шектелуге болмайды: қосылған сәтте RAM бос, егер бірінші команда ROM-да болмаса, процессордың орындайтын ештеңесі болмас еді.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram busram rom busrom boot" data-focus="boot">
      <div class="step-kicker">6-қадам · іске қосу реті</div>
      <h4>Батырманы басқаннан жұмыс үстеліне дейінгі бес қадам</h4>
      <p>Процессор ROM-дағы белгіленген адрестен бастайды. Микробағдарлама жабдықты тексеріп, жүктеу дискісін табады да, операциялық жүйенің бас жағын RAM-ға көшіреді. Әрі қарай басқару ОЖ-ға өтеді, келесі қайта жүктеуге дейін ROM керек болмайды.</p>
      <p>Мұнда деректер әрқашан RAM-<em>ға</em> қарай қозғалады. Процессор орындайтын нәрсенің бәрі алдымен сонда түседі.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> орталық бөліктегі екі жадтың міндеттері әртүрлі. RAM жұмысқа қызмет етеді, ал ROM іске қосылуға, RAM әлі бос кезге қызмет етеді.
</div>

---

## 2-бөлім. Перифериялық құрылғылар: сыртқа шығатын төрт есік

<p>
  Орталық бөлік бағдарламаны орындай алады, бірақ әзірге ол тұйық: тапсырма алатын жері де, нәтижені көрсететін адамы да жоқ. Орталық бөліктен тыс тұрып, компьютерді сыртқы әлеммен байланыстыратын құрылғылардың бәрі <strong>перифериялық құрылғылар</strong> деп аталады.
</p>

<p>
  Оларды ажыратқыш түріне қарай емес, шешетін міндетіне қарай бөлген ыңғайлы. Міндет төртеу: ақпаратты алу, ақпаратты беру, оны ұзақ сақтау және басқа машинаға жіберу.
</p>

<div class="stage" id="stagePeri" tabindex="0">
  <div class="stage-figure">
<svg id="pf" viewBox="0 0 960 540" role="img" aria-label="Орталық бөліктің айналасындағы перифериялық құрылғылар: енгізу, шығару, сыртқы жад, желі">
  <style>
    #pf { font-family: Helvetica, Arial, sans-serif; }
    #pf .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #pf .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #pf .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #pf .bn  { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.6; stroke-dasharray: 7 6; }
    #pf .lbl { font-size: 17px; fill: #111111; }
    #pf .cap { font-size: 13.5px; fill: #5E5850; }
    #pf .sum { font-size: 15px; fill: #111111; }
    #pf .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #pf .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="pf-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="center">
    <rect x="370" y="225" width="220" height="110" rx="12" class="bn"/>
    <text x="480" y="265" class="lbl" text-anchor="middle">Орталық бөлік</text>
    <text x="480" y="292" class="cap" text-anchor="middle">CPU · RAM · ROM</text>
    <text x="480" y="314" class="cap" text-anchor="middle">есептейді және сақтайды</text>
  </g>

  <g data-key="in">
    <rect x="50" y="70" width="250" height="100" rx="10" class="bx"/>
    <text x="175" y="108" class="lbl" text-anchor="middle">Енгізу құрылғылары</text>
    <text x="175" y="133" class="cap" text-anchor="middle">пернетақта, тінтуір, микрофон,</text>
    <text x="175" y="153" class="cap" text-anchor="middle">камера, сканер, датчиктер</text>
    <line x1="300" y1="140" x2="366" y2="232" class="edge" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="out">
    <rect x="660" y="70" width="250" height="100" rx="10" class="bg"/>
    <text x="785" y="108" class="lbl" text-anchor="middle">Шығару құрылғылары</text>
    <text x="785" y="133" class="cap" text-anchor="middle">монитор, колонкалар,</text>
    <text x="785" y="153" class="cap" text-anchor="middle">принтер, проектор</text>
    <line x1="594" y1="232" x2="658" y2="140" class="edge" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="disk">
    <rect x="50" y="390" width="250" height="100" rx="10" class="bx"/>
    <text x="175" y="428" class="lbl" text-anchor="middle">Сыртқы жад</text>
    <text x="175" y="453" class="cap" text-anchor="middle">SSD, HDD, флешка</text>
    <text x="175" y="473" class="cap" text-anchor="middle">512 ГБ-тан бірнеше ТБ-қа дейін</text>
    <line x1="300" y1="420" x2="366" y2="330" class="edge" marker-start="url(#pf-arw)" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="net">
    <rect x="660" y="390" width="250" height="100" rx="10" class="bx"/>
    <text x="785" y="428" class="lbl" text-anchor="middle">Желілік құрылғылар</text>
    <text x="785" y="453" class="cap" text-anchor="middle">Ethernet, Wi-Fi,</text>
    <text x="785" y="473" class="cap" text-anchor="middle">Bluetooth, модем</text>
    <line x1="594" y1="330" x2="658" y2="420" class="edge" marker-start="url(#pf-arw)" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="memcmp" data-only="1">
    <rect x="330" y="378" width="300" height="118" rx="10" class="by"/>
    <text x="348" y="406" class="cap">RAM: ток барда ғана, 16–64 ГБ</text>
    <text x="348" y="436" class="cap">ROM: тұрақты, бірақ 16–128 МБ</text>
    <text x="348" y="466" class="cap">Диск: тұрақты әрі жүздеген ГБ</text>
  </g>

  <g data-key="summary" data-only="1">
    <text x="480" y="204" class="sum" text-anchor="middle">енгізу → өңдеу → шығару, ал қасында сақтау мен желі</text>
  </g>

  <text x="50" y="524" class="legend">көк: деректер мен сақтау · жасыл: сыртқа, адамға шығатыны · үзік сызық: құрастырылған орталық бөлік</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="center" data-focus="center">
      <div class="step-kicker">1-қадам · бастапқы күй</div>
      <h4>Орталық бөлік бір тіктөртбұрышқа жиналды</h4>
      <p>1-бөлімде құрастырғанның бәрі енді осы жақтаудың ішінде тұрады: процессор, жедел жад, тұрақты жад. Ішіне енді үңілмейміз, айналасындағыға қараймыз.</p>
      <p>Жеке өзі пайдасыз: бағдарлама алатын жер де, нәтижені көрсететін адам да жоқ.</p>
    </div>
    <div class="step-panel" data-on="center in" data-focus="in">
      <div class="step-kicker">2-қадам · ішке қарай</div>
      <h4>Енгізу: адамның әрекетін сандарға айналдыру</h4>
      <p>Пернетақта, тінтуір, микрофон және камера бір нәрсе істейді: сыртқы әлемдегі оқиғаны процессорға түсінікті цифрлық сигналға айналдырады. Перненің басылуы кодқа, дыбыс сандар тізбегіне айналады.</p>
      <p>Көрсеткі бір бағытты: енгізу құрылғысы тек береді.</p>
    </div>
    <div class="step-panel" data-on="center in out" data-focus="out">
      <div class="step-kicker">3-қадам · сыртқа қарай</div>
      <h4>Шығару: сандарды адамға түсінікті түрге қайтару</h4>
      <p>Монитор, колонка, принтер кері түрлендіруді орындайды: деректерді алып, оларды бейнеге, дыбысқа немесе қағаздағы мәтінге айналдырады.</p>
      <p>Енгізу мен шығару бір-біріне айнадай қарама-қарсы, сондықтан схемада олар симметриялы тұр және түстері бөлек: кіріс көк, нәтиже жасыл.</p>
    </div>
    <div class="step-panel" data-on="center in out disk memcmp" data-focus="disk memcmp">
      <div class="step-kicker">4-қадам · үшінші жад</div>
      <h4>Сыртқы жад: сақтаудың үшінші түрі, оның да өз рөлі бар</h4>
      <p>Компьютерде бұған дейін екі жад болды, енді үшіншісі пайда болады, оның да өз себебі бар. Сыртқы жадтың RAM-нан айырмасы: қуат өшсе де сақталады. ROM-нан айырмасы көлемінде: ондаған мегабайтқа қарсы жүздеген, мыңдаған гигабайт, әрі оған еркін жазуға болады.</p>
      <p>Процессор ROM-ға қосылған бойда жүгінеді, ал дискіге кейін, операциялық жүйе іске қосылғаннан соң жүгінеді.</p>
    </div>
    <div class="step-panel" data-on="center in out disk net" data-focus="net">
      <div class="step-kicker">5-қадам · басқа машиналар</div>
      <h4>Желі: сол енгізу мен шығару, бірақ сұхбаттасушы адам емес</h4>
      <p>Желілік карта, Wi-Fi адаптері және модем деректерді басқа компьютерлерге жіберіп, жауап қабылдайды. Бұл екі бағытты енгізу-шығару, оның екінші ұшында да дәл сондай машина тұр.</p>
      <p>8-бөлімде қолданылған сиқыр туралы ақпарат осы жолмен кетеді: оны басқа ойыншылар алады.</p>
    </div>
    <div class="step-panel" data-on="center in out disk net summary" data-focus="summary">
      <div class="step-kicker">6-қадам · толық көрініс</div>
      <h4>Төрт есік, әрқайсысының өз міндеті бар</h4>
      <p>Енгізу тапсырма береді, шығару жауапты қайтарады, сыртқы жад қуат өшкеннен кейін де қалуы керек нәрсені сақтайды, желі басқа машиналармен байланыстырады. Құрылғылардың бесінші класы жоқ: кез келген жаңа жабдық осы санаттардың біріне немесе бірден екеуіне түседі.</p>
      <p>Соңғы мәселе қалды: әзірге бұл блоктар қатар салынған, бірақ бір-бірімен ештеңемен жалғанбаған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> перифериялық құрылғылар ажыратқышқа қарай емес, төрт міндетке қарай бөлінеді: енгізу, шығару, сақтау, жіберу. Сондықтан ажыратқыштары әртүрлі болса да, принтер мен монитор бір топқа, ал SSD мен флешка екінші топқа түседі.
</div>

---

## 3-бөлім. Жүйелік шина: адрес, деректер, басқару

<p>
  Блоктар жиналды, бірақ араларында ештеңе жоқ. Дерек алмасатын магистраль, яғни <strong>жүйелік шина</strong> жетіспейді. Қазіргі компьютерлер <strong>магистральды-модульдік принцип</strong> бойынша құрылады: әр құрылғы жеке модуль (плата немесе чип) түрінде жасалады, ортақ қосылыстар жүйесіне жалғанады және сол арқылы қалғандарының бәрімен сөйлеседі. Архитектураның ашықтығы осыдан шығады: бейнекарта шинаның ортақ тілінде сөйлейтіндіктен, қалғанына тиіспей-ақ оны ауыстыруға болады.
</p>

<div class="callout-blue">
  <strong>Неге «шина» және автобустың бұған қандай қатысы бар:</strong> ағылшынша бұл ортақ байланыс жолы <code>bus</code> деп аталады. Термин 1960-жылдары орнықты: инженерлер әр екі блоктың арасына жеке «нүктеден нүктеге» сым тартудың орнына бір ортақ магистраль бөлді. Автобус бір бағытпен көп жолаушы таситыны сияқты, бір сымдар жиыны көп құрылғыға қызмет етеді. КСРО-да техникалық әдебиетті аударғанда бұл сөзді тура аудармай, инженерлерге үйреншікті «шина» сөзін алған, яғни барлық жабдық қосылған ортақ жол. Автомобиль шинасына мұның қатысы жоқ.
</div>

<p>
  Бір сым аздық етеді: алмасу жүруі үшін <em>қайда</em>, <em>нені</em> және <em>қандай операция</em> жасайтынымызды айту керек. Сондықтан шина бірнеше бөліктен тұрады, оның сымдары үш топқа бөлінеді: <strong>адрес шинасы</strong>, <strong>деректер шинасы</strong> және <strong>басқару шинасы</strong>. Жадқа бір рет жүгінуді қадам-қадаммен өтіп, оның қаншаға түсетінін есептейік.
</p>

<div class="stage" id="stageBus" tabindex="0">
  <div class="stage-figure">
<svg id="bs" viewBox="0 0 960 520" role="img" aria-label="Жүйелік шина: процессор мен жад арасындағы адрес, деректер және басқару сымдары">
  <style>
    #bs { font-family: Helvetica, Arial, sans-serif; }
    #bs .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #bs .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #bs .bgr { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.4; }
    #bs .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #bs .lbl { font-size: 15px; fill: #111111; }
    #bs .cap { font-size: 13.5px; fill: #5E5850; }
    #bs .capr { font-size: 14px; fill: #C30B0A; }
    #bs .capg { font-size: 14px; fill: #4d7a15; }
    #bs .mini { font-size: 12px; fill: #4d7a15; }
    #bs .wire { stroke: #3576C0; stroke-width: 3; fill: none; }
    #bs .wirey { stroke: #C29E08; stroke-width: 3; fill: none; }
    #bs .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #bs .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bs-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="bs-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="bs-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="cpu">
    <rect x="40" y="120" width="170" height="170" rx="10" class="by"/>
    <text x="125" y="185" class="big" text-anchor="middle">CPU</text>
    <text x="125" y="212" class="cap" text-anchor="middle">біреуге бірдеңе</text>
    <text x="125" y="232" class="cap" text-anchor="middle">біреуден керек</text>
  </g>

  <g data-key="mem">
    <rect x="750" y="120" width="170" height="170" rx="10" class="bx"/>
    <text x="835" y="185" class="big" text-anchor="middle">RAM</text>
    <text x="835" y="212" class="cap" text-anchor="middle">миллиардтаған ұяшық,</text>
    <text x="835" y="232" class="cap" text-anchor="middle">әрқайсысы нөмірлі</text>
  </g>

  <g data-key="addr">
    <line x1="215" y1="155" x2="745" y2="155" class="wire" marker-end="url(#bs-arb)"/>
    <text x="480" y="143" class="lbl" text-anchor="middle">адрес шинасы · ұяшық нөмірі, тек процессордан</text>
  </g>

  <g data-key="ctrl">
    <line x1="215" y1="255" x2="745" y2="255" class="wirey" marker-start="url(#bs-ary)" marker-end="url(#bs-ary)"/>
    <text x="480" y="243" class="lbl" text-anchor="middle">басқару шинасы · «оқимын» не «жазамын», такт, растау</text>
  </g>

  <g data-key="data">
    <line x1="215" y1="205" x2="745" y2="205" class="wire" marker-start="url(#bs-arb)" marker-end="url(#bs-arb)"/>
    <text x="480" y="193" class="lbl" text-anchor="middle">деректер шинасы · 64 сым, екі бағытта</text>
  </g>

  <g data-key="mods">
    <line x1="325" y1="255" x2="325" y2="328" class="edge"/>
    <line x1="505" y1="255" x2="505" y2="328" class="edge"/>
    <line x1="685" y1="255" x2="685" y2="328" class="edge"/>
    <rect x="250" y="330" width="150" height="70" rx="9" class="bx"/>
    <text x="325" y="362" class="lbl" text-anchor="middle">бейнекарта</text>
    <text x="325" y="384" class="cap" text-anchor="middle">модуль</text>
    <rect x="430" y="330" width="150" height="70" rx="9" class="bx"/>
    <text x="505" y="362" class="lbl" text-anchor="middle">дыбыс картасы</text>
    <text x="505" y="384" class="cap" text-anchor="middle">модуль</text>
    <rect x="610" y="330" width="150" height="70" rx="9" class="bx"/>
    <text x="685" y="362" class="lbl" text-anchor="middle">желілік карта</text>
    <text x="685" y="384" class="cap" text-anchor="middle">модуль</text>
  </g>

  <g data-key="wait" data-only="1">
    <text x="40" y="440" class="capr">«Ұяшық керек» пен «міне, дерек» арасында шамамен 80 нс өтеді, бұл процессор жай күтетін 256 такт.</text>
  </g>

  <g data-key="burst" data-only="1">
    <rect x="250" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="310" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="370" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="430" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="490" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="550" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="610" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="670" y="214" width="50" height="18" rx="4" class="bgr"/>
    <text x="275" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="335" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="395" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="455" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="515" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="575" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="635" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="695" y="228" class="mini" text-anchor="middle">8 Б</text>
    <text x="40" y="470" class="capg">Есесіне 64 байттың өзі 1,25 нс-та кетеді: 8 байттан 8 беріліс. Күту бүкіл жүгіну уақытының 98,5%-ын алады.</text>
  </g>

  <text x="40" y="502" class="legend">көк: адрестер мен деректер · сары: басқару сигналдары · жасыл: пайдалы беріліс · қызыл: жоғалған уақыт</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="cpu mem" data-focus="cpu mem">
      <div class="step-kicker">1-қадам · міндет</div>
      <h4>Процессорға жад ұяшығы керек. Оны қалай сұрайды?</h4>
      <p>Жадта миллиардтаған ұяшық бар, әрқайсысының өз нөмірі (адресі) бар. Біреуінің мазмұнын алу үшін сым тарту жеткіліксіз: нөмірді хабарлап, жауапты күтіп, жауаптың келгенін түсіну керек.</p>
      <p>Сымдардың үш тобы осыдан шығады, қазір оларды бір-бірлеп қосамыз.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr" data-focus="addr">
      <div class="step-kicker">2-қадам · қайда</div>
      <h4>Адрес шинасы: ұяшық нөмірі, тек бір бағытта</h4>
      <p>Процессор ол арқылы жұмыс істегісі келетін жад ұяшығының немесе құрылғы портының адресін жібереді. Бағыты әрқашан біреу, процессордан: жад неге жүгінуді ешқашан өзі шешпейді.</p>
      <p>Адрес шинасының разрядтылығы жалпы қанша ұяшықты нөмірлеуге болатынын анықтайды: 32 сым 4 ГБ адрес береді, сондықтан 32 биттік жүйелер осы шекке тірелген.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl" data-focus="ctrl">
      <div class="step-kicker">3-қадам · не істейміз</div>
      <h4>Басқару шинасы: «оқимын», «жазамын», «дайын»</h4>
      <p>Бір адрестің мағынасы операцияға қарай әртүрлі болады. Басқару сымдарымен оқу және жазу сигналдары, такт импульстері, растаулар жүреді. Солар арқылы құрылғылар қазір қандай операция орындалып жатқанын және оның қашан аяқталғанын біледі.</p>
      <p>Бұл топ болмаса, адрес пен деректі ажырату мүмкін болмас еді: кім және қай сәтте сөйлеп тұрғаны белгісіз.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data" data-focus="data">
      <div class="step-kicker">4-қадам · не тасимыз</div>
      <h4>Деректер шинасы: үшеуінің ішіндегі жалғыз екі бағыттысы</h4>
      <p>Онымен ұяшықтардың мазмұны жүреді. Оқығанда деректер жадтан процессорға, жазғанда кері қарай ағады. Біздің компьютерде бұл 64 сым, яғни бір берілісте 8 байт өтеді.</p>
      <p>DDR5-6400 жады секундына 6,4 миллиард беріліс жасайды, әр беріліс 8 байт тасиды:</p>
      <div class="math-display" data-tex="8\ \text{Б} \times 6{,}4\cdot 10^{9}\ \text{1/с} = 51{,}2\ \text{ГБ/с (бір арнаға)}"></div>
      <p>Екі арнада бұл 102,4 ГБ/с болады.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data mods" data-focus="mods">
      <div class="step-kicker">5-қадам · неге магистраль</div>
      <h4>Қалғанының бәрі сол сымдарға қосылады</h4>
      <p>Жаңа құрылғыға әр көршіге дейін жаңа сым тартудың қажеті жоқ: шинаға қосылып, оның протоколын сақтаса жеткілікті. Компьютер осылай модульді болды: бейнекартаны ауыстыруға, желілік картаны қосуға, жадты кеңейтуге болады.</p>
      <p>Мұның құны мынадай: сымдар ортақ, бір сәтте олармен тек біреу сөйлей алады.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data mods wait" data-focus="wait">
      <div class="step-kicker">6-қадам · жүгінудің құны</div>
      <h4>Жадқа жүгінудегі ең қымбаты күту</h4>
      <p>Адресті жіберіп, деректерді күтуге шамамен 80 наносекунд кетеді. Адам мұндай уақытты байқамайды, ал такті 0,3125 нс процессор үшін бұл 256 такт, осы уақытта ол жүздеген команда орындай алар еді.</p>
      <p>Бұл белгілі бір платаның ақауы емес, физика: жад үлкен, одан керекті жолды бұдан жылдам табу әзірге мүмкін емес.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data mods burst" data-focus="burst">
      <div class="step-kicker">7-қадам · саннан шығатын қорытынды</div>
      <h4>Бәрібір күтетін болсақ, бірден көп тасу керек</h4>
      <p>64 байтты берудің өзі 1,25 нс алады: қатарынан 8 байттан сегіз беріліс. 80 нс күтумен салыстырғанда бұл уақыттың 1,5%-ы: жүгінудің бәрі дерлік тасуға емес, күтуге кетеді.</p>
      <p>Сондықтан жад әрқашан бір байт емес, тұтас 64 байттық үлес (кэш-жол) береді. Қалай болғанда да күту керек, ендеше бір байтты ғана алып кету тиімсіз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> шина сымдардың үш тобынан және алмасу протоколынан тұрады, ал оның басты сипаттамасы ені емес, кідірісі: жадқа жүгіну уақытының 98,5%-ын процессор күтумен өткізеді.
</div>

---

## 4-бөлім. Фон Нейман: сақталатын бағдарлама және оның тар жері

<p>
  Жаңа ғана құрастырған схемамыз <strong>фон Нейман архитектурасы</strong> (немесе Принстон архитектурасы) деп аталады. Ол 1940-жылдардың ортасында тұжырымдалған. Негізгі идеясы бүгін айқын көрінеді, ал ол кезде жаңа болатын: бағдарлама деректермен бір жадта сақталады.
</p>

<p>
  Оған дейін бағдарламаны физикалық жолмен берген: ауыстырып-қосқыштармен, штекерлермен, сымдарды қайта дәнекерлеумен. <strong>Сақталатын бағдарлама тұжырымдамасы</strong> (stored-program concept) бағдарламаны қалғанының бәрі сияқты жадтағы сандарға айналдырды. Процессор командаларды кезекпен оқып, мағынасын ашып, орындайды және сол жадтағы деректермен жұмыс істейді. Сондықтан компьютер әмбебап болды: басқа іс істету үшін жадқа басқа сандарды салу жеткілікті.
</p>

<p>
  Бұл шешімнің өз құны бар, ол схеманың өзінен көрінеді.
</p>

<div class="stage" id="stageVN" tabindex="0">
  <div class="stage-figure">
<svg id="vn" viewBox="0 0 960 560" role="img" aria-label="Фон Нейман архитектурасы: процессор, бірыңғай жад, ортақ шина және жүгінулер кезегі">
  <style>
    #vn { font-family: Helvetica, Arial, sans-serif; }
    #vn .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #vn .bxi { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.4; }
    #vn .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #vn .byi { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #vn .lbl { font-size: 16px; fill: #111111; }
    #vn .hdr { font-size: 15px; fill: #5E5850; }
    #vn .cap { font-size: 12.5px; fill: #5E5850; }
    #vn .cell { font-size: 15px; fill: #111111; }
    #vn .capr { font-size: 13px; fill: #C30B0A; }
    #vn .costr { font-size: 14px; fill: #C30B0A; }
    #vn .wire { stroke: #5E5850; stroke-width: 4; fill: none; }
    #vn .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #vn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="vn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="mem">
    <rect x="620" y="110" width="280" height="220" rx="12" class="bx"/>
    <text x="760" y="134" class="hdr" text-anchor="middle">бәріне бір жад</text>
    <rect x="645" y="145" width="230" height="70" rx="8" class="bxi"/>
    <text x="760" y="178" class="lbl" text-anchor="middle">бағдарлама командалары</text>
    <text x="760" y="200" class="cap" text-anchor="middle">процессор кезекпен алады</text>
    <rect x="645" y="235" width="230" height="70" rx="8" class="bxi"/>
    <text x="760" y="268" class="lbl" text-anchor="middle">бағдарлама деректері</text>
    <text x="760" y="290" class="cap" text-anchor="middle">оны да процессор оқиды, жазады</text>
  </g>

  <g data-key="cpu">
    <rect x="60" y="110" width="280" height="220" rx="12" class="by"/>
    <text x="200" y="134" class="hdr" text-anchor="middle">процессор (CPU)</text>
    <rect x="85" y="145" width="110" height="60" rx="8" class="byi"/>
    <text x="140" y="172" class="lbl" text-anchor="middle">БҚ</text>
    <text x="140" y="192" class="cap" text-anchor="middle">басқару</text>
    <rect x="205" y="145" width="110" height="60" rx="8" class="byi"/>
    <text x="260" y="172" class="lbl" text-anchor="middle">ALU</text>
    <text x="260" y="192" class="cap" text-anchor="middle">арифметика</text>
    <rect x="85" y="230" width="230" height="60" rx="8" class="byi"/>
    <text x="200" y="257" class="lbl" text-anchor="middle">регистрлер</text>
    <text x="200" y="278" class="cap" text-anchor="middle">CPU ішіндегі бірнеше ұяшық</text>
  </g>

  <g data-key="bus">
    <line x1="344" y1="220" x2="616" y2="220" class="wire" marker-start="url(#vn-arw)" marker-end="url(#vn-arw)"/>
    <text x="480" y="205" class="lbl" text-anchor="middle">бір шина</text>
    <text x="480" y="248" class="cap" text-anchor="middle">команда да, дерек те осымен жүреді</text>
  </g>

  <g data-key="cycle">
    <rect x="60" y="360" width="210" height="44" rx="22" class="byi"/>
    <text x="165" y="388" class="cell" text-anchor="middle">1 · команданы алу</text>
    <line x1="272" y1="382" x2="286" y2="382" class="edge" marker-end="url(#vn-arw)"/>
    <rect x="290" y="360" width="180" height="44" rx="22" class="byi"/>
    <text x="380" y="388" class="cell" text-anchor="middle">2 · мағынасын ашу</text>
    <line x1="472" y1="382" x2="486" y2="382" class="edge" marker-end="url(#vn-arw)"/>
    <rect x="490" y="360" width="160" height="44" rx="22" class="byi"/>
    <text x="570" y="388" class="cell" text-anchor="middle">3 · орындау</text>
    <line x1="652" y1="382" x2="666" y2="382" class="edge" marker-end="url(#vn-arw)"/>
    <rect x="670" y="360" width="230" height="44" rx="22" class="byi"/>
    <text x="785" y="388" class="cell" text-anchor="middle">4 · нәтижені жазу</text>
  </g>

  <g data-key="conflict" data-only="1">
    <text x="480" y="277" class="capr" text-anchor="middle">бір тактіде шинамен бір ғана нәрсе өтеді</text>
  </g>

  <g data-key="tl">
    <text x="60" y="432" class="cap">бір шинадағы кезек, такт сайын (К: команда, Д: дерек)</text>
    <rect x="60" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="95" y="466" class="cell" text-anchor="middle">К</text>
    <rect x="138" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="173" y="466" class="cell" text-anchor="middle">Д</text>
    <rect x="216" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="251" y="466" class="cell" text-anchor="middle">К</text>
    <rect x="294" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="329" y="466" class="cell" text-anchor="middle">К</text>
    <rect x="372" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="407" y="466" class="cell" text-anchor="middle">Д</text>
    <rect x="450" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="485" y="466" class="cell" text-anchor="middle">К</text>
    <rect x="528" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="563" y="466" class="cell" text-anchor="middle">Д</text>
    <rect x="606" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="641" y="466" class="cell" text-anchor="middle">К</text>
    <rect x="684" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="719" y="466" class="cell" text-anchor="middle">К</text>
    <rect x="762" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="797" y="466" class="cell" text-anchor="middle">Д</text>
  </g>

  <g data-key="cost" data-only="1">
    <text x="60" y="512" class="costr">Шамамен әр үшінші команда дерекке жүгінеді: 100 командаға бір шинамен 135-тей сапар келеді.</text>
  </g>

  <text x="60" y="542" class="legend">сары: процессор жұмысы мен команда алу · көк: деректер · қызыл: уақыт жоғалтатын жер</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="mem" data-focus="mem">
      <div class="step-kicker">1-қадам · негізгі идея</div>
      <h4>Командалар мен деректер бір жадта аралас жатады</h4>
      <p>Жад үшін 42 саны мен «екі регистрді қос» командасының айырмасы жоқ: екеуі де ұяшықтағы биттер жиыны түрінде сақталады. Айырма процессор сол биттерді оқығанда пайда болады.</p>
      <p>Әмбебаптық осыдан шығады: бір машина жалақы есептейді, «Dota» ойнатады және мәтін түзетеді, тек жадтың мазмұны өзгереді.</p>
    </div>
    <div class="step-panel" data-on="mem cpu" data-focus="cpu">
      <div class="step-kicker">2-қадам · процессордың іші</div>
      <h4>Үш бөлік: басқару, арифметика және өзінің бірнеше ұяшығы</h4>
      <p>Басқару құрылғысы келесі команда қайсы екенін және сигналды кімге беру керегін шешеді. Арифметикалық-логикалық құрылғы есептейді. Регистрлер процессордың өз кішкентай жадын құрайды: онда бар болғаны бірнеше ондаған ұяшық бар, есесіне олар бір тактіде қолжетімді.</p>
      <p>Регистрлер компьютердегі жадтың тағы бір, төртінші түрін құрайды. Ол ең жылдам әрі ең кішкентай.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle" data-focus="cycle">
      <div class="step-kicker">3-қадам · жұмыс циклі</div>
      <h4>Алу → мағынасын ашу → орындау → жазу</h4>
      <p>Бұл цикл секундына миллиардтаған рет қайталанады және 1940-жылдардан бері өзгерген жоқ. Бірінші қадам әрқашан бірдей: кезекті команданы алуға жадқа бару, өйткені бағдарлама дәл сонда жатыр.</p>
      <p>Команда ештеңе есептемесе де, циклде жадқа бару <em>әрқашан</em> бар.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus" data-focus="bus">
      <div class="step-kicker">4-қадам · бір бағыт</div>
      <h4>Екі сапар да бір шинамен жүреді</h4>
      <p>Команданы алу да, деректерді оқу да жадқа жүгінеді. Сымдары ортақ, өйткені командалар да, деректер де бір жадта жатыр.</p>
      <p>Команда аз кезде бұған ешкім мән бермеген: 1940-жылдары процессор жадтан жылдам емес, керісінше баяу болған.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus conflict" data-focus="conflict">
      <div class="step-kicker">5-қадам · қақтығыс</div>
      <h4>Команда мен деректі бір мезгілде алуға болмайды</h4>
      <p>Шина біреу, әр сәтте онымен бір ғана нәрсе жүреді. Процессор қазір дерек алып жатса, келесі команда күтеді, және керісінше.</p>
      <p><strong>Фон Нейманның тар жері</strong> деген осы: бүкіл жүйенің жылдамдығын есептеу жылдамдығы емес, жадқа баратын арнаның өткізу қабілеті анықтайды.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus tl" data-focus="tl">
      <div class="step-kicker">6-қадам · уақыт бойынша көрінісі</div>
      <h4>Кезек: К, Д, К, К, Д…</h4>
      <p>Әр ұяшық шинаның бір рет қолданылуын көрсетеді. Командалар үздіксіз жүреді, дерекке жүгінулер олардың арасына кіреді. Бағдарлама жадпен неғұрлым көп жұмыс істесе, кезек соғұрлым ұзарады.</p>
      <p>Бұл кезде процессор ештеңе есептемейді, өз ұяшығын күтеді.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus tl cost" data-focus="cost">
      <div class="step-kicker">7-қадам · құны санмен</div>
      <h4>Командалардың үштен біріне жуығы дерекке жүгінеді, сапар үштен бірге көбейеді</h4>
      <p>Шамамен әр үшінші команда дерек оқиды немесе жазады десек, 100 командаға шина 100 рет емес, 135-тей рет қолданылады. Арна жұмысының үштен бірге артуы тек бағыттың ортақ болуынан.</p>
      <p>Әрі қарай архитектура сақталатын бағдарламаның қолайлылығынан бас тартпай, осы артық сапарларды жою бағытында дамыды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout-red">
  <strong>Нақты қай жерде қиындық туады:</strong> фон Нейманның тар жері шинаның тар болуынан емес, біреу ғана болуынан пайда болады. Шинаны кеңейтсе, бір жолы көбірек тасиды, бірақ кезек жойылмайды: команда мен дерек бәрібір бірінің артынан бірі жүреді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> сақталатын бағдарлама компьютерді әмбебап етті, сонымен бірге жадқа баратын жалғыз арна үшін бәсеке тудырды. Келесі бөлімдердегі шешімдер осы қақтығысқа байланысты ойлап табылған.
</div>

---

## 5-бөлім. Гарвард және аралас архитектура: ішкі кэштер

<p>
  Балама фон Нейман архитектурасымен бір мезгілде дерлік пайда болды. <strong>Гарвард архитектурасында</strong> командалар мен деректер бөлек сақталады: әртүрлі жад модульдерінде, бөлек шиналармен. Бұл принцип 1930-жылдардың соңында Говард Эйкеннің гарвардтық Mark I машинасында жүзеге асты, атауы да содан шыққан.
</p>

<p>
  Ұтысы айқын: процессор бір тактіде жаңа команда алып, сонымен қатар дерек алмаса алады, 4-бөлімдегі кезек мүлде болмайды. Ұтылысы да айқын: жадтың екі ішкі жүйесі, екі есе көп сым, күрделірек басқару. Алғашқы жылдары бұл қымбат болды, сондықтан жалпы мақсаттағы компьютерлер қарапайымырақ фон Нейман жолымен кетті. Таза Гарвард тар салаларда қалды: арнайы контроллерлер, сигналдық процессорлар, алғашқы микроконтроллерлер.
</p>

<p>
  Кейін инженерлер екі схеманы қабаттап біріктірді. Қазіргі әр процессор осылай құрылған.
</p>

<div class="stage" id="stageHarv" tabindex="0">
  <div class="stage-figure">
<svg id="hv" viewBox="0 0 960 580" role="img" aria-label="Архитектураларды салыстыру: фон Нейман, Гарвард және команда мен дерек кэштері бар аралас архитектура">
  <style>
    #hv { font-family: Helvetica, Arial, sans-serif; }
    #hv .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #hv .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #hv .byi { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #hv .ttl { font-size: 16px; font-weight: 700; fill: #111111; }
    #hv .sub { font-size: 12.5px; fill: #5E5850; }
    #hv .big { font-size: 18px; font-weight: 700; fill: #111111; }
    #hv .lbl { font-size: 15px; fill: #111111; }
    #hv .cap { font-size: 12.5px; fill: #5E5850; }
    #hv .capr { font-size: 13px; fill: #C30B0A; }
    #hv .capg { font-size: 13.5px; fill: #4d7a15; }
    #hv .capb { font-size: 13px; fill: #2a5e9b; }
    #hv .wire { stroke: #5E5850; stroke-width: 3.5; fill: none; }
    #hv .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="hv-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="vnc">
    <text x="170" y="120" class="ttl" text-anchor="middle">фон Нейман</text>
    <rect x="90" y="150" width="160" height="70" rx="9" class="by"/>
    <text x="170" y="192" class="big" text-anchor="middle">CPU</text>
    <line x1="170" y1="222" x2="170" y2="296" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <text x="182" y="265" class="cap">бір шина</text>
    <rect x="90" y="300" width="160" height="90" rx="9" class="bx"/>
    <text x="170" y="334" class="lbl" text-anchor="middle">командалар</text>
    <text x="170" y="360" class="lbl" text-anchor="middle">+ деректер</text>
  </g>

  <g data-key="hrv">
    <text x="480" y="120" class="ttl" text-anchor="middle">Гарвард</text>
    <rect x="400" y="150" width="160" height="70" rx="9" class="by"/>
    <text x="480" y="192" class="big" text-anchor="middle">CPU</text>
    <line x1="430" y1="222" x2="405" y2="296" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <line x1="530" y1="222" x2="555" y2="296" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <text x="480" y="268" class="cap" text-anchor="middle">екі шина</text>
    <rect x="340" y="300" width="130" height="90" rx="9" class="bx"/>
    <text x="405" y="334" class="lbl" text-anchor="middle">командалар</text>
    <text x="405" y="360" class="cap" text-anchor="middle">өз жады</text>
    <rect x="490" y="300" width="130" height="90" rx="9" class="bx"/>
    <text x="555" y="334" class="lbl" text-anchor="middle">деректер</text>
    <text x="555" y="360" class="cap" text-anchor="middle">өз жады</text>
  </g>

  <g data-key="mix">
    <text x="800" y="105" class="ttl" text-anchor="middle">аралас</text>
    <text x="800" y="126" class="sub" text-anchor="middle">өзгертілген Гарвард</text>
    <rect x="700" y="150" width="200" height="120" rx="10" class="by"/>
    <text x="800" y="176" class="lbl" text-anchor="middle">CPU</text>
    <rect x="715" y="190" width="80" height="55" rx="7" class="byi"/>
    <text x="755" y="213" class="cap" text-anchor="middle">i-кэш</text>
    <text x="755" y="233" class="cap" text-anchor="middle">командалар</text>
    <rect x="805" y="190" width="80" height="55" rx="7" class="byi"/>
    <text x="845" y="213" class="cap" text-anchor="middle">d-кэш</text>
    <text x="845" y="233" class="cap" text-anchor="middle">деректер</text>
    <line x1="800" y1="272" x2="800" y2="336" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <text x="812" y="310" class="cap">сыртқа бір шина</text>
    <rect x="720" y="340" width="160" height="90" rx="9" class="bx"/>
    <text x="800" y="374" class="lbl" text-anchor="middle">бір жад</text>
    <text x="800" y="400" class="cap" text-anchor="middle">команда + дерек</text>
  </g>

  <g data-key="cost" data-only="1">
    <text x="340" y="462" class="capr">Екі жад және екі есе көп байланыс сымы: 1940-жылдары бұл тым қымбат болды.</text>
  </g>

  <g data-key="where" data-only="1">
    <text x="340" y="486" class="capb">Сондықтан таза Гарвард микроконтроллерлер мен сигналдық процессорларға кетті.</text>
  </g>

  <g data-key="nums" data-only="1">
    <text x="560" y="512" class="capb">95% кэштен табылса → бір жүгінуге орташа 16,6 такт</text>
    <text x="560" y="535" class="capb">99% табылса → кэшсіз 256 тактінің орнына 6,52 такт</text>
  </g>

  <g data-key="pview" data-only="1">
    <text x="40" y="512" class="capg">Бағдарламашыға бұрынғыша бір жад көрінеді,</text>
    <text x="40" y="535" class="capg">бөліну процессордың ішінде жасырылған.</text>
  </g>

  <text x="40" y="562" class="legend">сары: процессор және оның жылдам жады · көк: негізгі жад пен шиналар · қызыл: шешімнің құны</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="vnc" data-focus="vnc">
      <div class="step-kicker">1-қадам · бастапқы нүкте</div>
      <h4>Сол жақта біз құрастырып қойған схема</h4>
      <p>Бір жад, бір шина, командалар мен деректер кезегі. Қарапайым әрі арзан құрылым, ЭЕМ-нің алғашқы буындары үшін стандарт болған.</p>
      <p>Осы суретті есте сақтаңыз: келесі екі схеманың әрқайсысы одан дәл бір бөлшекпен ерекшеленеді.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv" data-focus="hrv">
      <div class="step-kicker">2-қадам · бөлу</div>
      <h4>Гарвард: екі қойма және екі жол</h4>
      <p>Командалар бір жадта, деректер екіншісінде жатады, әрқайсысының өз арнасы бар. Енді келесі команданы алу мен деректерді оқу бір мезгілде жүреді, алдыңғы сахнадағы кезек жойылады.</p>
      <p>Бірақ бағдарламаны дерек сияқты оңай өзгертуге болмайды: ол басқа жадта. Бұл әрі қорғаныс, әрі шектеу.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv cost" data-focus="cost">
      <div class="step-kicker">3-қадам · құны</div>
      <h4>Жылдамдық үшін жабдық екі еселенеді</h4>
      <p>Жадтың екі ішкі жүйесі екі есе көп байланыс сымын, бөлек контроллерлерді және күрделірек басқаруды талап етеді. Жадтың әр килобайты қымбат болған заманда бұл ұтыстан басым түсті.</p>
      <p>Инженерлерге таңдау керек болды: баяу жұмыс істейтін қарапайым схема немесе шығыны ақталмайтын жылдам схема.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv cost where" data-focus="where">
      <div class="step-kicker">4-қадам · қайда орнықты</div>
      <h4>Бағдарлама өзгермейтін салалар</h4>
      <p>Кір жуғыш машинаның микроконтроллерінде немесе сигналдық процессорда бағдарлама біржола жазылып қойылады, ал деректер ағыны тығыз. Бөлек жадтар сол жерге ең қолайлы, ал артық икемділік онда қажет емес.</p>
      <p>Ал жалпы мақсаттағы компьютер пайдаланушы жаңа ғана жүктеп алған кез келген бағдарламаны іске қоса алуы керек.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv mix" data-focus="mix">
      <div class="step-kicker">5-қадам · ымыра</div>
      <h4>Сырты фон Нейман, іші Гарвард</h4>
      <p>Қазіргі процессор өз ішінде <strong>кэш</strong> ұстайды: бұл көлемі шағын, өте жылдам жад, онда жиі қолданылатын командалар мен деректердің көшірмелері жатады. Кэш бөлек болады: нұсқауларға i-кэш, деректерге d-кэш, әрқайсысының процессор ішінде өз жолы бар.</p>
      <p>Сыртында жад біреу болып қалады: бағдарламалау моделі өзгермейді, ал екі ағынның қақтығысы ең көп кедергі келтіретін жерде шешіледі.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv mix nums" data-focus="nums">
      <div class="step-kicker">6-қадам · қанша береді</div>
      <h4>Кэш тиімді, өйткені керегі әрдайым дерлік сонда болады</h4>
      <p>Бірінші деңгейлі кэшке жүгіну шамамен 4 такт алады, ал дерек кэштен табылмаса, такт саны
      256. Кэштен табылу үлесі <code>p</code> болғанда орташа жүгіну былай есептеледі:</p>
      <div class="math-display" data-tex="\bar{t} = p\cdot 4 + (1-p)\cdot 256"></div>
      <p><code>p = 0,95</code> болғанда 16,6 такт, <code>p = 0,99</code> болғанда 6,52 такт шығады.</p>
      <p>Кэшсіз 256 тактімен салыстырыңыз: қырық есеге жуық айырма сымдардың жылдамырақ болуынан емес, жүгінулердің көбі сымдарға дейін жетпейтінінен шығады.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv mix nums pview" data-focus="pview">
      <div class="step-kicker">7-қадам · бағдарламашы не көреді</div>
      <h4>Сырттан мұның ештеңесі көрінбейді</h4>
      <p>Бағдарлама тұрғысынан жад бұрынғыша біреу және үздіксіз: код пен деректер ортақ адрес кеңістігінде тұрады. Кэштермен, олардың бөлінуімен және 64 байттық жолдарды алып келумен процессор айналысады.</p>
      <p>Қазіргі CPU-лардың бәрі дерлік (Intel, AMD, ARM), сондай-ақ GPU мен цифрлық сигналдық процессорлар осылай құрылған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout-blue">
  <strong>«Кэш» сөзі cash-тен шықпаған:</strong> <code>cache</code> деген жазылуы француздың <em>cacher</em>, яғни «жасыру» сөзінен алынған. Бұл қолма-қол ақша емес, жақында қолданылған деректердің бағдарламашыдан жасырылған қоры.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қазіргі процессор екі схеманы біріктіреді: қолайлы болу үшін сырты фон Нейман, жылдам болу үшін іші Гарвард. Бүкіл ұтыс кэштен табылу үлесінің жоғары болуына сүйенеді.
</div>

---

## 6-бөлім. Жылдамдықтар баспалдағы: бүкіл құрылым қайдан шықты

<p>
  Бірнеше рет мынадай сандар кездесті: RAM-ға дейін 256 такт, кэшке дейін 4 такт, уақыттың 98,5%-ы күту. Енді оларды бір қатарға қояйық: компьютер схемасының қалғанын осы қатар түсіндіреді.
</p>

<p>
  Такт жиілігі 3,2 ГГц процессорымызды алайық. Бір такт 0,3125 наносекундқа созылады. Енді жадтың әр түріне қол жеткізу уақытын тактіге айналдырамыз: әр бағытқа бару процессорға қаншаға түседі.
</p>

<div class="stage" id="stageHier" tabindex="0">
  <div class="stage-figure">
<svg id="hr" viewBox="0 0 960 540" role="img" aria-label="Кідірістердің логарифмдік шкаласы: регистрлер, кэштер, жедел жад, жинақтағыштар, желі">
  <style>
    #hr { font-family: Helvetica, Arial, sans-serif; }
    #hr .b1 { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #hr .b2 { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #hr .b3 { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #hr .val { font-size: 12.5px; fill: #5E5850; }
    #hr .tick { font-size: 12.5px; fill: #111111; }
    #hr .nm  { font-size: 14px; fill: #111111; }
    #hr .hd  { font-size: 13px; fill: #5E5850; }
    #hr .hu  { font-size: 12.5px; fill: #2a5e9b; }
    #hr .cap { font-size: 13px; fill: #5E5850; }
    #hr .capg { font-size: 14px; fill: #4d7a15; }
    #hr .base { stroke: #5E5850; stroke-width: 1.4; }
    #hr .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="30" y="32" class="cap">процессор жауапты қанша күтеді · баған биіктігі логарифм бойынша өседі</text>
  <line x1="20" y1="400" x2="940" y2="400" class="base"/>

  <g data-key="regs">
    <rect x="30" y="381" width="100" height="19" class="b1"/>
    <text x="80" y="355" class="val" text-anchor="middle">0,3 нс</text>
    <text x="80" y="372" class="tick" text-anchor="middle">1 такт</text>
    <text x="80" y="422" class="nm" text-anchor="middle">регистрлер</text>
  </g>

  <g data-key="caches">
    <rect x="145" y="358" width="100" height="42" class="b1"/>
    <text x="195" y="332" class="val" text-anchor="middle">1,25 нс</text>
    <text x="195" y="349" class="tick" text-anchor="middle">4 такт</text>
    <text x="195" y="422" class="nm" text-anchor="middle">L1 кэш</text>
    <rect x="260" y="338" width="100" height="62" class="b1"/>
    <text x="310" y="312" class="val" text-anchor="middle">4,4 нс</text>
    <text x="310" y="329" class="tick" text-anchor="middle">14 такт</text>
    <text x="310" y="422" class="nm" text-anchor="middle">L2 кэш</text>
    <rect x="375" y="320" width="100" height="80" class="b1"/>
    <text x="425" y="294" class="val" text-anchor="middle">12,5 нс</text>
    <text x="425" y="311" class="tick" text-anchor="middle">40 такт</text>
    <text x="425" y="422" class="nm" text-anchor="middle">L3 кэш</text>
  </g>

  <g data-key="ram">
    <rect x="490" y="290" width="100" height="110" class="b2"/>
    <text x="540" y="264" class="val" text-anchor="middle">80 нс</text>
    <text x="540" y="281" class="tick" text-anchor="middle">256 такт</text>
    <text x="540" y="422" class="nm" text-anchor="middle">RAM</text>
  </g>

  <g data-key="disk">
    <rect x="605" y="172" width="100" height="228" class="b2"/>
    <text x="655" y="146" class="val" text-anchor="middle">0,1 мс</text>
    <text x="655" y="163" class="tick" text-anchor="middle">320 мың такт</text>
    <text x="655" y="422" class="nm" text-anchor="middle">NVMe SSD</text>
    <rect x="720" y="100" width="100" height="300" class="b3"/>
    <text x="770" y="74" class="val" text-anchor="middle">8 мс</text>
    <text x="770" y="91" class="tick" text-anchor="middle">25,6 млн такт</text>
    <text x="770" y="422" class="nm" text-anchor="middle">қатты диск</text>
  </g>

  <g data-key="net">
    <rect x="835" y="78" width="100" height="322" class="b3"/>
    <text x="885" y="52" class="val" text-anchor="middle">30 мс</text>
    <text x="885" y="69" class="tick" text-anchor="middle">96 млн такт</text>
    <text x="885" y="422" class="nm" text-anchor="middle">желі, пинг</text>
  </g>

  <g data-key="human" data-only="1">
    <text x="30" y="448" class="hd">енді процессордың бір тактісі бір секундқа созылады деп елестетейік:</text>
    <text x="80" y="472" class="hu" text-anchor="middle">1 секунд</text>
    <text x="195" y="472" class="hu" text-anchor="middle">4 секунд</text>
    <text x="310" y="472" class="hu" text-anchor="middle">14 секунд</text>
    <text x="425" y="472" class="hu" text-anchor="middle">40 секунд</text>
    <text x="540" y="472" class="hu" text-anchor="middle">4 минут</text>
    <text x="655" y="472" class="hu" text-anchor="middle">3,7 күн</text>
    <text x="770" y="472" class="hu" text-anchor="middle">296 күн</text>
    <text x="885" y="472" class="hu" text-anchor="middle">3 жыл</text>
  </g>

  <g data-key="rule" data-only="1">
    <text x="30" y="500" class="capg">Компьютердің бүкіл архитектурасы осы шкаланың сол жартысында жиірек қалуға көмектеседі.</text>
  </g>

  <text x="30" y="526" class="legend">сары: процессор ішіндегі жад · көк: сырттағы жад · қызыл: миллисекундпен өлшенетіні</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="regs" data-focus="regs">
      <div class="step-kicker">1-қадам · нөлдік белгі</div>
      <h4>Регистрлер: деректер орнында тұр</h4>
      <p>Процессордың өз ішіндегі бірнеше ондаған ұяшық. Оларға жүгіну ештеңе тұрмайды: мән керек болған тактінің өзінде қолжетімді.</p>
      <p>Бұл біздің эталон. Шкаладағы қалғанының бәрі үшін одан неше есе баяу екенін есептейміз.</p>
    </div>
    <div class="step-panel" data-on="regs caches" data-focus="caches">
      <div class="step-kicker">2-қадам · кэштің үш сатысы</div>
      <h4>L1, L2, L3: кішкентайы жылдам, үлкендеуі баяулау</h4>
      <p>Кэшті деңгейлерге бөледі, өйткені жылдам жад қымбат және физикалық өлшемі кіші болуы керек, әйтпесе сигнал жетіп үлгермейді. Көлемі бірнеше ондаған килобайт L1 4 тактіде, ондаған мегабайт L3 40 тактіде жауап береді.</p>
      <p>Шкала логарифмдік, кэштің үш сатысы онда көрші болып көрінеді. Әрі қарайғымен салыстырғанда олар шынымен көрші.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram" data-focus="ram">
      <div class="step-kicker">3-қадам · процессордан шығу</div>
      <h4>RAM: 256 такт, бұл әлі жылдам</h4>
      <p>Процессордан сыртқа жасалған бірінші қадамның өзі 256 такт күтуге түседі. Кэш, 64 байттық тұтас жолдарды алып келу және процессордың әрі қарай не керек болатынын болжау әдеті осы санға байланысты пайда болған.</p>
      <p>Оның үстіне жедел жад жылдам деп саналады.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk" data-focus="disk">
      <div class="step-kicker">4-қадам · жинақтағыштар</div>
      <h4>Диск: жай ғана «баяуырақ» емес, мүлде басқа масштаб</h4>
      <p>NVMe SSD шамамен 0,1 миллисекундта жауап береді, бұл 320 мың такт. Механикалық бастиегі бар қатты диск шамамен 8 миллисекундта, яғни 25,6 миллион тактіде жауап береді.</p>
      <p>RAM мен SSD арасындағы алшақтық кэш пен RAM арасындағыдан үлкен, сондықтан операциялық жүйе керектіні жадта ұстауға тырысады.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk net" data-focus="net">
      <div class="step-kicker">5-қадам · алыс шекара</div>
      <h4>Желі: процессор мұнда жібереді де, ұмытады</h4>
      <p>30 миллисекундтық пинг 96 миллион тактіге тең. Мұнда ештеңе істемей жауап күтуге болмайды: бұл уақытта ойынның екіге жуық кадрын салып үлгеруге болар еді.</p>
      <p>Сондықтан желілік операциялар әрқашан асинхронды: пакетті жіберіп, басқа іске кіріседі.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk net human" data-focus="human">
      <div class="step-kicker">6-қадам · адамға түсінікті масштаб</div>
      <h4>Бір такт бір секунд болса</h4>
      <p>Онда L1 кэшке бару 4 секунд, RAM-ға 4 минут, SSD-ге төрт тәулікке жуық, қатты дискіге 296 күн, ал желіге үш жыл алады. Осының бәрі процессордың бір операциясы масштабында.</p>
      <p>Сондықтан инженерлер үнемделген әр жүгіну үшін схеманы күрделендіруге дайын.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk net human rule" data-focus="rule">
      <div class="step-kicker">7-қадам · бұл не үшін керек болды</div>
      <h4>Компьютер схемасы осы шкала арқылы түсіндіріледі</h4>
      <p>Кэштер, жадқа баратын жеке арналар, баяу құрылғыларға арналған чипсет, өз жады бар бейнекарта: бұл шешімдердің бәрі шкаланың келесі сатысы тым қымбатқа түсетін жерде пайда болады.</p>
      <p>Енді осы шкаланы ескере отырып, қазіргі платаны құрастырайық.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> компьютер бөліктерінің жылдамдығы бір-бірінен ондаған, мыңдаған есе ерекшеленеді, ал бүкіл архитектура бір саты төмен түсуді барынша сиретуге құрылған.
</div>

---

## 7-бөлім. Қазіргі плата: процессор жылдам құрылғыларды өзіне алды

<p>
  Нақты компьютерде бәрін бәрімен байланыстыратын магистраль рөлін <strong>аналық плата</strong> атқарады. Атауы тарихи: 1980-жылдары оған еншілес платалар (daughterboards) қосылған, жалпы барлық құрылғы дәл соған қосылады. Платадағы әр ажыратқыш іс жүзінде шина: модуль сонда орнап, қалғандарымен сөйлесе бастайды.
</p>

<div class="callout-blue">
  <strong>Аздап сленг:</strong> орысша «материнская плата» деп айту ұзақ, сондықтан «материнка» және «мать» («ана») деген қысқа атаулар орнығып кеткен. Әуесқойлар процессор мен жадты зауыттық жиіліктен жоғары жылдамдатқан, платалар кейде бұған шыдамаған, әңгімеде бұл «менің анам қайтыс болды» болып естілген. Темекі шегетін жерде айтылған бұл сөз бейхабар адамдарға қатты әсер ететін.
</div>

<p>
  Отыз жылда қосылыстар логикасы өзгерді. Бұрын барлық құрамдас ортақ шинада тұратын, ал процессордың қасында екі контроллер-чип болатын: <strong>солтүстік көпір</strong> (жад, бейнекарта, жылдам шиналар) және <strong>оңтүстік көпір</strong> (баяудың бәрі). Бүгінде солтүстік көпір жоқ: оның функциялары процессордың ішіне көшті, ал оңтүстік көпір қалды және <strong>чипсет</strong> деп аталады.
</p>

<div class="stage" id="stageBoard" tabindex="0">
  <div class="stage-figure">
<svg id="mb" viewBox="0 0 960 600" role="img" aria-label="Қазіргі плата: процессор жадпен, бейнекартамен және жинақтағышпен тікелей байланысқан, чипсет баяу құрылғыларға қызмет етеді">
  <style>
    #mb { font-family: Helvetica, Arial, sans-serif; }
    #mb .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mb .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mb .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 8 7; }
    #mb .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #mb .mid { font-size: 18px; font-weight: 700; fill: #111111; }
    #mb .lbl { font-size: 16px; fill: #111111; }
    #mb .cap { font-size: 13px; fill: #5E5850; }
    #mb .capb { font-size: 13px; fill: #2a5e9b; }
    #mb .capr { font-size: 13px; fill: #C30B0A; }
    #mb .fast { stroke: #3576C0; stroke-width: 4; fill: none; }
    #mb .slowl { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #mb .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mb-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="mb-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="board">
    <rect x="25" y="45" width="910" height="520" rx="16" class="frame"/>
    <text x="930" y="36" class="cap" text-anchor="end">аналық плата: ондағы әр ажыратқыш бір шина</text>
  </g>

  <g data-key="cpu">
    <rect x="380" y="180" width="200" height="120" rx="10" class="by"/>
    <text x="480" y="228" class="big" text-anchor="middle">CPU</text>
    <text x="480" y="254" class="cap" text-anchor="middle">жад контроллері ішінде,</text>
    <text x="480" y="276" class="cap" text-anchor="middle">PCIe жолақтары да ішінде</text>
  </g>

  <g data-key="ram">
    <rect x="60" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="175" y="222" class="lbl" text-anchor="middle">RAM DDR5-6400</text>
    <text x="175" y="250" class="cap" text-anchor="middle">2 арна · 51,2 ГБ/с-тен</text>
    <text x="175" y="274" class="cap" text-anchor="middle">бірге 102,4 ГБ/с</text>
    <line x1="292" y1="215" x2="376" y2="215" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
    <line x1="292" y1="265" x2="376" y2="265" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
  </g>

  <g data-key="gpu">
    <rect x="670" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="785" y="222" class="lbl" text-anchor="middle">Бейнекарта (GPU)</text>
    <text x="785" y="250" class="cap" text-anchor="middle">PCIe ×16</text>
    <text x="785" y="274" class="cap" text-anchor="middle">өз бейнежады бар</text>
    <line x1="584" y1="240" x2="666" y2="240" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
  </g>

  <g data-key="nvme">
    <rect x="380" y="60" width="200" height="80" rx="10" class="bx"/>
    <text x="480" y="98" class="lbl" text-anchor="middle">NVMe SSD</text>
    <text x="480" y="122" class="cap" text-anchor="middle">PCIe ×4 · 7 ГБ/с шамасында</text>
    <line x1="480" y1="144" x2="480" y2="176" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
  </g>

  <g data-key="chip">
    <rect x="380" y="380" width="200" height="90" rx="10" class="by"/>
    <text x="480" y="418" class="mid" text-anchor="middle">Чипсет</text>
    <text x="480" y="444" class="cap" text-anchor="middle">бұрынғы оңтүстік көпір</text>
    <line x1="480" y1="304" x2="480" y2="376" class="slowl" marker-start="url(#mb-arg)" marker-end="url(#mb-arg)"/>
    <text x="492" y="346" class="cap">бір DMI шинасы</text>
  </g>

  <g data-key="slow">
    <line x1="470" y1="470" x2="160" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <line x1="476" y1="472" x2="380" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <line x1="486" y1="472" x2="595" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <line x1="492" y1="470" x2="810" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <rect x="60" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="155" y="516" class="cap" text-anchor="middle">SATA · дискілер</text>
    <text x="155" y="537" class="cap" text-anchor="middle">0,55 ГБ/с</text>
    <rect x="280" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="375" y="516" class="cap" text-anchor="middle">USB · тінтуір, пернетақта</text>
    <text x="375" y="537" class="cap" text-anchor="middle">секундына 1000 сұрау</text>
    <rect x="500" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="595" y="516" class="cap" text-anchor="middle">Дыбыс</text>
    <text x="595" y="537" class="cap" text-anchor="middle">колонка, құлаққап</text>
    <rect x="720" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="815" y="516" class="cap" text-anchor="middle">Ethernet / Wi-Fi</text>
    <text x="815" y="537" class="cap" text-anchor="middle">пинг 30 мс шамасында</text>
  </g>

  <g data-key="bridges" data-only="1">
    <text x="60" y="360" class="capr">1990-ж.: солтүстік көпір бөлек чип</text>
    <text x="60" y="386" class="capr">жад пен бейнекартаны басқарған</text>
    <text x="60" y="412" class="capr">бүгін ол түгел процессор ішінде</text>
  </g>

  <g data-key="speeds" data-only="1">
    <text x="620" y="360" class="capb">жылдамы: тікелей процессорға</text>
    <text x="620" y="386" class="capb">баяуы: чипсет арқылы</text>
    <text x="620" y="412" class="capb">бірыңғай ортақ шина енді жоқ</text>
  </g>

  <text x="30" y="586" class="legend">сары: басқаратын · көк: жад пен құрылғылар · жуан көк сызық: жылдам шина · жіңішке сұр: баяу шина</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="board" data-focus="board">
      <div class="step-kicker">1-қадам · негіз</div>
      <h4>Плата 3-бөлімдегі схеманың заттай көрінісі</h4>
      <p>Процессор ұясы, жад слоттары, бейнекартаға арналған PCIe слоты, жинақтағышқа арналған M.2 ажыратқышы, USB порттарының қатары: әрқайсысы өз протоколы бар шина.</p>
      <p>Бөліктер жиыны басынан бері құрастырып келгенімізбен бірдей. Қосылыстар логикасы өзгерді, енді соны талдаймыз.</p>
    </div>
    <div class="step-panel" data-on="board cpu" data-focus="cpu">
      <div class="step-kicker">2-қадам · орталық</div>
      <h4>Бүгінде процессор әрі байланыс торабы</h4>
      <p>Қазіргі CPU ішінде жад контроллері мен ондаған PCIe жолағы бар. Яғни процессор тек есептемейді, ең жылдам құрылғылардың қосылуына да өзі қызмет етеді.</p>
      <p>Солтүстік көпір ішке көшті деген осы: жадқа дейінгі жол неғұрлым қысқа болса, 6-бөлімдегі күту тактілері соғұрлым аз.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram" data-focus="ram">
      <div class="step-kicker">3-қадам · жад</div>
      <h4>Жад тікелей және бірнеше арнамен қосылған</h4>
      <p>DDR5 модульдері тікелей процессорға баратын өз сымдарында тұр. Әр арна 8 байт × 6,4 млрд беріліс = 51,2 ГБ/с береді, екі арна 102,4 ГБ/с береді.</p>
      <p>Бұл ретте кідіріс өзгермейді дерлік: арналар өткізу қабілетін арттырады, ал 256 такт күту қалады.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu" data-focus="gpu">
      <div class="step-kicker">4-қадам · графика</div>
      <h4>Бейнекарта: жылдам шинадағы жеке компьютер</h4>
      <p>GPU-дың өз жады және мыңдаған қарапайым есептеуіші бар, процессормен PCIe ×16 арқылы байланысқан. Процессор кадрды өзі салмайды: ол командалар мен сахна деректерін дайындайды, ал суретті бейнекарта жинайды.</p>
      <p>Сондықтан графика тікелей CPU-ға қосылған: олар әр кадрда, яғни секундына жүздеген ретке дейін дерек алмасады.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme" data-focus="nvme">
      <div class="step-kicker">5-қадам · жылдам жинақтағыш</div>
      <h4>NVMe SSD да процессорға тікелей қосылған</h4>
      <p>NVMe: ескі SATA орнына SSD-ге PCIe жолақтары арқылы қол жеткізу протоколы. Сандардың айырмасы осыдан: 0,55 ГБ/с-ке қарсы шамамен 7 ГБ/с.</p>
      <p>Жинақтағыш жылдам болған соң, оны баяу тармақта ұстау ысырап болды, сондықтан ол жад пен бейнекартаның қатарына қосылды.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme chip slow" data-focus="chip slow">
      <div class="step-kicker">6-қадам · қалғанының бәрі</div>
      <h4>Чипсет баяу құрылғыларды өзіне жинайды</h4>
      <p>Тінтуір, пернетақта, дыбыс, желі, SATA дискілері, ескі кеңейту слоттары: осының бәрі чипсетке барады, ал ол процессорға дайын оқиғаларды бір шинамен береді (Intel-де ол DMI деп аталады).</p>
      <p>Процессордың өзі бір секундта 3,2 миллиард такт жасайды, ал бұл құрылғылар сол уақытта мың рет қана сұралады. Мұндай құрылғыға процессор жолақтарын жұмсаудың қажеті жоқ.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme chip slow bridges" data-focus="bridges">
      <div class="step-kicker">7-қадам · бұрын қалай болған</div>
      <h4>Бір чипсеттің орнына екі көпір</h4>
      <p>1990–2000-жылдары процессордың қасында екі контроллер тұратын. Солтүстік көпір жадқа, бейнекартаға және жоғары жылдамдықты шиналарға, оңтүстік көпір дискілерге, USB-ге, дыбысқа және баяудың бәріне жауап берген.</p>
      <p>Солтүстік көпір керексіз болып қалған жоқ, ол процессордың ішіне көшті: жол қысқарады, кідіріс азаяды.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme chip slow speeds" data-focus="speeds">
      <div class="step-kicker">8-қадам · схеманы оқу ережесі</div>
      <h4>Мақсатына қарай емес, жылдамдығына қарай бөлу</h4>
      <p>Жылдамның бәрі (жад, бейнекарта, NVMe) процессорға жеке шиналармен қосылған. Баяудың бәрі чипсеттің артына жиналған. Бастапқы схемадағыдай бірыңғай ортақ шина енді жоқ: суреттегі әр жуан көк сызық бөлек магистральды білдіреді.</p>
      <p>Жолақтардың нақты жиыны процессорға байланысты: әр топтамада (Core, Ryzen, Xeon, EPYC) PCIe жолақтары мен жад арналарының саны әртүрлі, ал графика кейде тікелей CPU ішіне салынған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қазіргі плата 3-бөлімдегі схеманы қайталайды, бірақ бір ереже бойынша қайта жиналған: құрылғы неғұрлым жылдам болса, оның процессорға дейінгі жолы соғұрлым қысқа, тіпті контроллер кристалл ішіне көшеді.
</div>

---

## 8-бөлім. Екі сценарий: ойынды іске қосу және батырманы басу

<p>
  Схема жиналды, енді оны іс жүзінде тексерейік. Қарапайым оқиғаны алайық: жұмыс үстеліндегі ойын белгішесін екі рет шерттіңіз. Төмендегі сахнадағы карта 7-бөлімдегімен бірдей, бірде-бір блок орнынан қозғалған жоқ. Тек көрсеткілер қосылады: олар сигналдың жүретін жолын көрсетеді.
</p>

<div class="stage" id="stageGame" tabindex="0">
  <div class="stage-figure">
<svg id="gm" viewBox="0 0 960 600" role="img" aria-label="Ойынды іске қосқандағы сигнал жолы: тінтуірді шертуден монитордағы бірінші кадрға дейін">
  <style>
    #gm { font-family: Helvetica, Arial, sans-serif; }
    #gm .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #gm .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #gm .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #gm .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 8 7; }
    #gm .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #gm .mid { font-size: 18px; font-weight: 700; fill: #111111; }
    #gm .lbl { font-size: 16px; fill: #111111; }
    #gm .cap { font-size: 13px; fill: #5E5850; }
    #gm .note { font-size: 13px; fill: #2a5e9b; }
    #gm .link { stroke: #C9C4B8; stroke-width: 2; fill: none; }
    #gm .flow { stroke: #3576C0; stroke-width: 5; fill: none; }
    #gm .bdg { fill: #C29E08; }
    #gm .bdgt { font-size: 15px; font-weight: 700; fill: #FFFFFF; }
    #gm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="gm-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
  </defs>

  <g data-key="base">
    <rect x="25" y="45" width="910" height="520" rx="16" class="frame"/>
    <text x="930" y="36" class="cap" text-anchor="end">алдыңғы сахнадағы плата</text>
    <rect x="380" y="180" width="200" height="120" rx="10" class="by"/>
    <text x="480" y="235" class="big" text-anchor="middle">CPU</text>
    <text x="480" y="262" class="cap" text-anchor="middle">ойын кодын орындайды</text>
    <rect x="60" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="175" y="228" class="lbl" text-anchor="middle">RAM DDR5</text>
    <text x="175" y="256" class="cap" text-anchor="middle">102,4 ГБ/с</text>
    <rect x="670" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="785" y="228" class="lbl" text-anchor="middle">Бейнекарта (GPU)</text>
    <text x="785" y="256" class="cap" text-anchor="middle">кадр құрастырады</text>
    <rect x="380" y="60" width="200" height="80" rx="10" class="bx"/>
    <text x="480" y="98" class="lbl" text-anchor="middle">NVMe SSD</text>
    <text x="480" y="122" class="cap" text-anchor="middle">ойын файлдары, 8 ГБ</text>
    <rect x="670" y="60" width="230" height="80" rx="10" class="bg"/>
    <text x="785" y="98" class="lbl" text-anchor="middle">Монитор мен колонка</text>
    <text x="785" y="122" class="cap" text-anchor="middle">ойынның бірінші экраны</text>
    <rect x="380" y="380" width="200" height="90" rx="10" class="by"/>
    <text x="480" y="418" class="mid" text-anchor="middle">Чипсет</text>
    <text x="480" y="444" class="cap" text-anchor="middle">процессорға DMI шинасы</text>
    <rect x="280" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="375" y="516" class="cap" text-anchor="middle">USB · тінтуір</text>
    <text x="375" y="537" class="cap" text-anchor="middle">екі рет шерту</text>
    <rect x="60" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="155" y="516" class="cap" text-anchor="middle">SATA · ескі дискілер</text>
    <text x="155" y="537" class="cap" text-anchor="middle">қатыспайды</text>
    <rect x="500" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="595" y="516" class="cap" text-anchor="middle">Дыбыс</text>
    <text x="595" y="537" class="cap" text-anchor="middle">бастапқы әуен</text>
    <rect x="720" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="815" y="516" class="cap" text-anchor="middle">Ethernet / Wi-Fi</text>
    <text x="815" y="537" class="cap" text-anchor="middle">кезегін күтеді</text>
    <line x1="292" y1="240" x2="376" y2="240" class="link"/>
    <line x1="584" y1="240" x2="666" y2="240" class="link"/>
    <line x1="480" y1="144" x2="480" y2="176" class="link"/>
    <line x1="785" y1="144" x2="785" y2="176" class="link"/>
    <line x1="480" y1="304" x2="480" y2="376" class="link"/>
    <line x1="470" y1="472" x2="380" y2="487" class="link"/>
    <line x1="490" y1="472" x2="595" y2="487" class="link"/>
    <line x1="466" y1="470" x2="160" y2="487" class="link"/>
    <line x1="494" y1="470" x2="810" y2="487" class="link"/>
  </g>

  <g data-key="s1" data-only="1">
    <line x1="380" y1="487" x2="466" y2="473" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="330" cy="470" r="15" class="bdg"/>
    <text x="330" y="476" class="bdgt" text-anchor="middle">1</text>
  </g>

  <g data-key="s2" data-only="1">
    <line x1="480" y1="376" x2="480" y2="306" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="430" cy="340" r="15" class="bdg"/>
    <text x="430" y="346" class="bdgt" text-anchor="middle">2</text>
  </g>

  <g data-key="s3" data-only="1">
    <line x1="468" y1="176" x2="468" y2="146" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="420" cy="160" r="15" class="bdg"/>
    <text x="420" y="166" class="bdgt" text-anchor="middle">3</text>
  </g>

  <g data-key="s4" data-only="1">
    <line x1="492" y1="146" x2="492" y2="176" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="540" cy="160" r="15" class="bdg"/>
    <text x="540" y="166" class="bdgt" text-anchor="middle">4</text>
  </g>

  <g data-key="s5" data-only="1">
    <line x1="376" y1="240" x2="296" y2="240" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="335" cy="320" r="15" class="bdg"/>
    <text x="335" y="326" class="bdgt" text-anchor="middle">5</text>
    <text x="250" y="352" class="note">код пен текстура жадта</text>
  </g>

  <g data-key="s6" data-only="1">
    <circle cx="560" cy="196" r="15" class="bdg"/>
    <text x="560" y="202" class="bdgt" text-anchor="middle">6</text>
    <text x="480" y="332" class="note" text-anchor="middle">процессор ойын кодын орындайды</text>
  </g>

  <g data-key="s7" data-only="1">
    <line x1="584" y1="240" x2="664" y2="240" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="625" cy="205" r="15" class="bdg"/>
    <text x="625" y="211" class="bdgt" text-anchor="middle">7</text>
  </g>

  <g data-key="s8" data-only="1">
    <line x1="785" y1="176" x2="785" y2="146" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="735" cy="160" r="15" class="bdg"/>
    <text x="735" y="166" class="bdgt" text-anchor="middle">8</text>
  </g>

  <text x="30" y="586" class="legend">көк көрсеткі: деректер қазір қайда барады · сары дөңгелек: қадам нөмірі · сұр сызық: қазір жұмыс істемейді</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="base s1" data-focus="s1">
      <div class="step-kicker">1-қадам · енгізу</div>
      <h4>Тінтуір екі жылдам шертуді тіркейді</h4>
      <p>Енгізу құрылғысы шертудің екеу болғанын және қатар келгенін анықтап, оқиғаны чипсетке қосылған USB контроллеріне береді. Тінтуір секундына мыңға жуық рет сұралады: процессор үшін бұл өте сирек, адам үшін байқалмайтындай жиі.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2" data-focus="s2">
      <div class="step-kicker">2-қадам · баяу тармақ</div>
      <h4>Чипсет оқиғаны процессорға жібереді</h4>
      <p>Чипсет оқиғаны енгізу контроллерінен алып, DMI шинасымен әрі қарай жібереді. Оның не үшін керегі осы жерден көрінеді: процессор тінтуірді өзі сұрамайды, оған дайын оқиға жеткізіледі.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3" data-focus="s3">
      <div class="step-kicker">3-қадам · шешім</div>
      <h4>Процессор ойынды іске қосу керегін түсінеді</h4>
      <p>Процессор операциялық жүйемен және драйверлермен бірге белгішені екі рет шертуді іске қосу командасы деп түсінеді де, жинақтағышқа сұрау құрады: орындалатын файл мен ресурстарды оқу.</p>
      <p>Сұраудың өзі бірнеше такт алады. Әрі қарай күту басталады.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4" data-focus="s4">
      <div class="step-kicker">4-қадам · дискіден оқу</div>
      <h4>SSD 8 гигабайт береді, бұл ең ұзақ бөлік</h4>
      <p>Жылдамдық 7 ГБ/с шамасында болса, 8 ГБ оқуға шамамен 1,14 секунд кетеді. Осы уақытта процессор 3,7 миллиард такт жасап үлгерер еді, сондықтан ол бос күтпейді: операциялық жүйе оны басқа тапсырмаларға ауыстырады.</p>
      <p>Ескі қатты дискіде сол 8 ГБ шамамен 53 секунд оқылар еді, ұзақ жүктелу экрандары осыдан шыққан.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5" data-focus="s5">
      <div class="step-kicker">5-қадам · RAM-ға көшіру</div>
      <h4>Код пен ресурстар жедел жадқа түседі</h4>
      <p>Деректер ағыны процессор ішіндегі жад контроллері арқылы тікелей RAM-ға барады. Әрі қарай ойын сонда тұрады: жадқа дейінгі 256 такт қымбат, бірақ әр жолы SSD-ге барудан 1250 есе арзан.</p>
      <p>Сондықтан жедел жадтың көлемі ойындарға қатты әсер етеді: ойын сыймаса, ойнап отырғанда жинақтағыштан қосымша жүктеуге тура келеді.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5 s6" data-focus="s6">
      <div class="step-kicker">6-қадам · орындау</div>
      <h4>4-бөлімдегі әдеттегі цикл басталады</h4>
      <p>Процессор ойын кодын қадам-қадаммен орындайды: енгізуді өңдейді, физика мен логиканы есептейді, бейнекартаға командалар дайындайды. Командалар мен деректерді сол бірыңғай жадтан алады, ал кэштен табылмаған әр жүгіну оған жүздеген тактіге түседі.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5 s6 s7" data-focus="s7">
      <div class="step-kicker">7-қадам · кадр салу</div>
      <h4>Бейнекарта сахнаны құрып, кадрды жинайды</h4>
      <p>GPU процессордан командалар алып, үш өлшемді сахнаны құрады және кескінді қалыптастырады. 1920×1080 кадрда шамамен 2,07 миллион пиксель бар, секундына 60 кадр болғанда әр кадрға 16,7 мс, яғни процессордың 53 миллион тактісі беріледі.</p>
      <p>Еңбек былай бөлінген: ойын әлемінде не болатынын CPU шешеді, оның қалай көрінетінін GPU шешеді.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5 s6 s7 s8" data-focus="s8">
      <div class="step-kicker">8-қадам · шығару</div>
      <h4>Ойынның бірінші экраны және бастапқы дыбыс</h4>
      <p>Дайын кадр бейнешығысқа кетеді, монитор оны көрсетеді, ал дыбыс жүйесі чипсет арқылы бастапқы әуенді ойнатады. 2-бөлімдегі шеңбер тұйықталды: енгізу, өңдеу, сақтау, шығару.</p>
      <p>Бүкіл жол бір секундтай уақыт алды, соның бәрі дерлік жинақтағыштан оқуға кетті.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Сахнаны фокусқа алып, ← → пернелерімен қадамдар арасында жүріңіз.</p>

### Екінші сценарий: іске қосылып тұрған ойында батырманы бастыңыз

<p>
  Ойын жүріп жатыр, сіз сиқыр қолданасыз. Бағыт ұқсас болады, бірақ жүктеме схеманың басқа бөліктеріне түседі: жинақтағыш керек емес дерлік, есесіне желі қосылады, өйткені не болғанын басқа ойыншыларға хабарлау керек.
</p>

<table class="shape-table">
  <tr><th>Қадам</th><th>Ойынды іске қосу</th><th>Ойында батырманы басу</th></tr>
  <tr><td>1</td><td>тінтуір екі рет шертуді тіркейді</td><td>пернетақта немесе тінтуір басуды тіркейді</td></tr>
  <tr><td>2</td><td>чипсет оқиғаны CPU-ға береді</td><td>дәл солай, сол DMI шинасымен</td></tr>
  <tr><td>3</td><td>CPU ойынды іске қосуды шешіп, SSD-ге жүгінеді</td><td>CPU басуды ойын контекстімен салыстырып, зақым мен эффектілерді есептейді</td></tr>
  <tr><td>4</td><td>SSD 8 ГБ файл береді</td><td>жинақтағыш керек емес: бәрі RAM-да тұр</td></tr>
  <tr><td>5</td><td>деректер RAM-ға түседі</td><td>CPU RAM-дағы әлем күйін жаңартады: денсаулық, эффектілер, орындар</td></tr>
  <tr><td>6</td><td>CPU ойын кодын орындай бастайды</td><td>CPU желілік пакетті жинап, желі контроллеріне береді</td></tr>
  <tr><td>7</td><td>GPU бірінші кадрды құрады</td><td>GPU сиқыр анимациясы мен эффектілерді салады</td></tr>
  <tr><td>8</td><td>монитор мен колонка бастапқы көріністі береді</td><td>монитор жарқылды көрсетеді, дыбыс жүйесі эффектіні ойнатады</td></tr>
</table>

<p>
  Логика бірдей: деректер жүйеге енгізу құрылғылары арқылы немесе жинақтағыштан түседі, процессор оларды өңдейді, жад аралық нәтижелерді сақтайды, шиналар модульдерді байланыстырады, ал нәтиже сыртқа шығады. Айырмасы тек схеманың қай бөлігіне көбірек жүктеме түсетінінде: іске қосқанда жинақтағышқа, ойында жадқа, бейнекартаға және желіге.
</p>

<div class="callout-yellow">
  <strong>Практикалық жайт:</strong> пакет басқа ойыншыларға барып, 30 мс-та қайтады, бұл процессордың 96 миллион тактісі. Сондықтан ойын келесі кадрды көрсету үшін желі жауабын ешқашан күтпейді: ол болжанған нәтижені салады, ал келген жауап қажет болса суретті түзетеді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> сценарийлердің айырмасы жылдамдықтар баспалдағының қай сатысы іске қосылатынында. Сіздің не сезінетініңіз соған байланысты: ұзақ жүктелу, кідіріп қалу немесе лаг.
</div>

---

## 9-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>Архитектура бөлшектер тізімін емес, өзара әрекеттесу ережелерін сипаттайды.</strong> Бір бөліктер жиынын әртүрлі қосуға болады, машиналардың айырмасы да дәл осында болады.</li>

  <li><strong>Орталық бөлік процессор мен ішкі жадтан тұрады.</strong> RAM жұмысқа қызмет етеді және қуат барда ғана дерек сақтайды; ROM іске қосылуға, RAM әлі бос кезге қызмет етеді.</li>

  <li><strong>Перифериялық құрылғылар ажыратқышқа емес, міндетке қарай бөлінеді:</strong> енгізу, шығару, сыртқы жад, желі. Кез келген құрылғы осы төрт топтың біріне түседі.</li>

  <li><strong>Шина сымдардың үш тобынан тұрады.</strong> Адрес (қайда, бір бағытты), деректер (не, екі бағытты), басқару (қандай операция және қашан). Магистральды-модульдік принцип осыдан шыққан.</li>

  <li><strong>Фон Нейман: командалар мен деректер бір жадта.</strong> Бұл әмбебаптық берді, сонымен бірге тар жер тудырды: командаларды алу мен дерекке жүгіну таласатын жалғыз арна.</li>

  <li><strong>Гарвард жад пен шиналарды бөледі, аралас архитектура мұны ішке жасырады.</strong> Процессордың сырты фон Нейман, ал ішінде бөлек i-кэш пен d-кэш бар; бағдарламалау моделі өзгермейді.</li>

  <li><strong>Негізгі сандар күтуді көрсетеді.</strong> Регистр 1 такт, L1 кэш 4, RAM 256, SSD 320 мың, қатты диск 25,6 миллион, желі 96 миллион.</li>

  <li><strong>Қазіргі плата жылдамдық бойынша бөлінген.</strong> Жад, бейнекарта және NVMe процессорға бөлек шиналармен қосылған; баяудың бәрі чипсеттің артына жиналған; солтүстік көпір CPU ішіне көшті, оңтүстік көпір чипсетке айналды.</li>

  <li><strong>Кез келген сценарийді схемадан оқуға болады.</strong> Енгізу → чипсет → CPU → жад немесе жинақтағыш → GPU → шығару. Тек осы жолы қай буын ең баяу болатыны өзгереді.</li>
</ol>

<p>
  Жылдамдықтар баспалдағын есте сақтаңыз. Процессор наносекундтармен жұмыс істейді, ал жинақтағыштар мен желі микро- және миллисекундтарда жауап береді. Бір жадтың орнына екі жад, кристалл ішіндегі кэштер, DDR-ге баратын жеке арналар, тінтуір мен пернетақтаға арналған чипсет, өз жады бар бейнекарта: мұның бәрі бір алшақтыққа жүйенің әр қабатында берілген бір жауап. Бейтаныс компьютердің (сервердің, смартфонның, микроконтроллердің) схемасын көргенде, сол жауапты іздеңіз: мұнда не жылдам, не баяу және оларды не бөліп тұр.
</p>

<p class="tiny">
  Мақаладағы сандар 2020-жылдардың басындағы үстел компьютеріне тән: процессор 3,2 ГГц (такт 0,3125 нс), екі арналы DDR5-6400 жады (8 байт × 6,4 млрд беріліс = бір арнаға 51,2 ГБ/с), NVMe SSD шамамен 7 ГБ/с, SATA SSD 0,55 ГБ/с, қатты диск 0,15 ГБ/с, L1–L3 кэштерінің кідірісі 4 / 14 / 40 такт, RAM үшін 80 нс, NVMe үшін 0,1 мс, HDD үшін 8 мс, желілік пинг үшін 30 мс. Тактіге айналдыру, күту үлестері, кэштен табылу үлесі әртүрлі болғандағы орташа жүгіну уақыты және 8 ГБ жүктеу уақыты скриптпен есептелген; үш мәнді цифрға дейін дөңгелектелген. Нақты мәндер процессордың, жадтың және жинақтағыштың үлгісіне байланысты, сондықтан оларды машинаңыздың төлқұжаттық деректері емес, шаманың реті деп қабылдаңыз.
</p>
