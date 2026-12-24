



<p class="lead">
  Процессор цикл бойынша жұмыс істейді: жадтан бір-бір байттан алады, бірінші байттан команданы, келесілерінен оның аргументтерін таниды және бір санауышты жаңартады. x86 архитектурасындағы қалған нәрсенің бәрі, бір-біріне салынған RAX регистрінен бастап конвейер мен тармақталу болжағышына дейін, осы екі әрекеттің үстіне салынған.
</p>

<p>
  C тіліндегі шағын бір бағдарламаны алып, оны нағыз жиырма байт машиналық кодқа айналдырамыз, жадтың <code>1000h</code> адресіне орналастырамыз және бүкіл жолды жүріп өтеміз: байт шинамен қалай жүреді, одан нұсқау қалай шығады, осы кезде регистрлерде не өзгереді және оған қанша такт кетеді. Соңында дәл осы жұмысты 1978 жылы шықпаған процессор қалай істейтінімен салыстырамыз.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Кірісте</span> <strong>Биттер, байттар және он алтылық жазба</strong>
    <p>1 байтта 8 бит бар екенін және <code>B8h</code> дегеніміз жай ғана 184 саны екенін білсеңіз, жеткілікті.</p>
  </div>
  <div class="contract-card">
    <span>Негізгі мысал</span> <strong>Жеті нұсқаудан тұратын бағдарлама</strong>
    <p>1000h–1013h адрестеріндегі 20 байт. Сегіз көріністің бәрінде бірдей байттар.</p>
  </div>
  <div class="contract-card">
    <span>Шығыста</span> <strong>Бағдарламаның жұмыс уақытын есептейсіз</strong>
    <p>Машиналық кодқа қарап, AX-те не тұратынын және оған қанша такт кететінін айта аласыз.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>деректер, байттар, жад</span> <span><i style="background:#C29E08"></i>процессордың операциясы мен тактілері</span> <span><i style="background:#73B222"></i>нәтиже</span> <span><i style="background:#C30B0A"></i>орындалмайтын немесе бұзылатын нәрсе</span>
</div>


<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, сызбаның тек ашық түсті бөлігіне қараңыз. Нысандардың орны өзгермейді, қадамнан қадамға тек ерекшеленген жер ауысады. Көрініс фокуста тұрғанда пернетақтадағы көрсеткілер де жұмыс істейді.
</div>

## 1-бөлім. Регистрлер: процессордың бүкіл жылдам жады

<p>
  <strong>Процессор архитектурасы</strong> дегеніміз процессор командаларды орындайтын және деректерді басқаратын ережелер жиыны. x86-ға жиналған бағдарлама ARM смартфонында іске қосылмайды, мәселе қуатта емес: басқа архитектураның командалар жиыны да, регистрлері де, оларды кодтау ережелері де басқа. Біз x86 туралы айтамыз. Бұл желі 1978 жылы 16 биттік Intel 8086-дан басталып, бүгінгі x86-64-ке дейін жетті.
</p>

<p>
  Процессордың <strong>разрядтылығы</strong> дегеніміз ол бір мезетте өңдейтін дерек бөлігінің өлшемі: 16 биттікте 2 байт, 32 биттікте 4, 64 биттікте 8. Бұл бөліктерді ол <strong>регистрлерде</strong>, яғни кристалдың өзіндегі жад ұяшықтарында сақтайды. Олар аз және өте кішкентай: 8086-да 16 биттен тұратын небәрі сегіз жалпы мақсаттағы регистр бар, яғни процессордың ең жылдам жады түгел <em>он алты байт</em>. Есесіне регистрге қатынау бір такт, ал жедел жадқа қатынау екі жүз-үш жүз такт тұрады.
</p>

<p>
  Әр регистр екіге бөлінеді: жоғарғы байт <code>AH</code> және төменгі байт <code>AL</code>. 32 биттік процессорлар шыққанда ескі бағдарламалар жұмысын жалғастыруы керек болды, сондықтан <code>AX</code> алып тасталмай, жаңа 32 биттік <code>EAX</code>-тің ішіне салынды. Кейін <code>EAX</code> 64 биттік <code>RAX</code>-тің ішіне салынды. Сөйтіп матрёшка шықты: төрт атаудың бәрі бір орынның әртүрлі бөліктерін көрсетеді.
</p>

<div class="stage" id="stageReg" tabindex="0">
  <div class="stage-figure">
<svg id="rg" viewBox="0 0 960 584" role="img" aria-label="Бір-біріне салынған x86 регистрлері: RAX ішінде EAX, EAX ішінде AX, AX өзі AH пен AL-ден тұрады; төменде сегіз жалпы мақсаттағы регистр және арнайы мақсаттағы регистрлер">
  <style>
    #rg { font-family: Helvetica, Arial, sans-serif; }
    #rg .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #rg .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #rg .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #rg .cell{ fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.3; }
    #rg .lbl { font-size: 15px; fill: #111111; }
    #rg .nm  { font-size: 16px; fill: #111111; font-weight: 700; }
    #rg .cap { font-size: 13px; fill: #5E5850; }
    #rg .sm  { font-size: 12px; fill: #5E5850; }
    #rg .hex { font-size: 15px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #rg .dash{ stroke: #5E5850; stroke-width: 1.2; stroke-dasharray: 4 4; fill: none; }
    #rg .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #rg .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #rg .pt  { font-size: 15px; fill: #111111; }
    #rg .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">РЕГИСТР: ПРОЦЕССОРДЫҢ ӨЗ ІШІНДЕГІ ЖАД ҰЯШЫҒЫ</text>

  <g data-key="rax">
    <text x="288" y="118" class="nm" text-anchor="end">RAX · 64 бит</text>
    <rect x="300" y="88" width="75" height="48" class="cell"/>
    <rect x="375" y="88" width="75" height="48" class="cell"/>
    <rect x="450" y="88" width="75" height="48" class="cell"/>
    <rect x="525" y="88" width="75" height="48" class="cell"/>
    <rect x="600" y="88" width="75" height="48" class="cell"/>
    <rect x="675" y="88" width="75" height="48" class="cell"/>
    <rect x="750" y="88" width="75" height="48" class="cell"/>
    <rect x="825" y="88" width="75" height="48" class="cell"/>
    <path d="M600 136 V166" class="dash"/>
    <path d="M900 136 V166" class="dash"/>
  </g>

  <g data-key="eax">
    <text x="588" y="196" class="nm" text-anchor="end">EAX · 32 бит</text>
    <rect x="600" y="166" width="75" height="48" class="cell"/>
    <rect x="675" y="166" width="75" height="48" class="cell"/>
    <rect x="750" y="166" width="75" height="48" class="cell"/>
    <rect x="825" y="166" width="75" height="48" class="cell"/>
    <path d="M750 214 V244" class="dash"/>
    <path d="M900 214 V244" class="dash"/>
  </g>

  <g data-key="ax16">
    <text x="738" y="274" class="nm" text-anchor="end">AX · 16 бит</text>
    <rect x="750" y="244" width="75" height="48" class="cell"/>
    <rect x="825" y="244" width="75" height="48" class="cell"/>
  </g>

  <g data-key="ahal">
    <text x="781" y="312" class="cap" text-anchor="middle">AH жоғарғы</text>
    <text x="868" y="312" class="cap" text-anchor="middle">AL төменгі</text>
  </g>

  <g data-key="vals">
    <text x="337" y="119" class="hex" text-anchor="middle">00</text>
    <text x="412" y="119" class="hex" text-anchor="middle">00</text>
    <text x="487" y="119" class="hex" text-anchor="middle">00</text>
    <text x="562" y="119" class="hex" text-anchor="middle">00</text>
    <text x="637" y="119" class="hex" text-anchor="middle">00</text>
    <text x="712" y="119" class="hex" text-anchor="middle">00</text>
    <text x="787" y="119" class="hex" text-anchor="middle">00</text>
    <text x="862" y="119" class="hex" text-anchor="middle">0A</text>
    <text x="637" y="197" class="hex" text-anchor="middle">00</text>
    <text x="712" y="197" class="hex" text-anchor="middle">00</text>
    <text x="787" y="197" class="hex" text-anchor="middle">00</text>
    <text x="862" y="197" class="hex" text-anchor="middle">0A</text>
    <text x="787" y="275" class="hex" text-anchor="middle">00</text>
    <text x="862" y="275" class="hex" text-anchor="middle">0A</text>
  </g>

  <g data-key="gp">
    <text x="60" y="348" class="cap">16 биттік 8 жалпы мақсаттағы регистр: 8086-ның бүкіл жылдам жады</text>
    <rect x="60"  y="360" width="96" height="42" class="bx"/>
    <rect x="166" y="360" width="96" height="42" class="bx"/>
    <rect x="272" y="360" width="96" height="42" class="bx"/>
    <rect x="378" y="360" width="96" height="42" class="bx"/>
    <rect x="484" y="360" width="96" height="42" class="bx"/>
    <rect x="590" y="360" width="96" height="42" class="bx"/>
    <rect x="696" y="360" width="96" height="42" class="bx"/>
    <rect x="802" y="360" width="96" height="42" class="bx"/>
    <text x="108" y="387" class="nm" text-anchor="middle">AX</text>
    <text x="214" y="387" class="nm" text-anchor="middle">BX</text>
    <text x="320" y="387" class="nm" text-anchor="middle">CX</text>
    <text x="426" y="387" class="nm" text-anchor="middle">DX</text>
    <text x="532" y="387" class="nm" text-anchor="middle">SI</text>
    <text x="638" y="387" class="nm" text-anchor="middle">DI</text>
    <text x="744" y="387" class="nm" text-anchor="middle">BP</text>
    <text x="850" y="387" class="nm" text-anchor="middle">SP</text>
  </g>

  <g data-key="spec">
    <text x="60" y="430" class="cap">арнайы мақсаттағы регистрлер: дерек үшін емес, басқару үшін</text>
    <rect x="60"  y="442" width="198" height="46" class="by"/>
    <rect x="274" y="442" width="198" height="46" class="by"/>
    <rect x="488" y="442" width="198" height="46" class="by"/>
    <rect x="702" y="442" width="198" height="46" class="by"/>
    <text x="159" y="464" class="nm" text-anchor="middle">IP</text>
    <text x="373" y="464" class="nm" text-anchor="middle">FLAGS</text>
    <text x="587" y="464" class="nm" text-anchor="middle">CS · DS · SS</text>
    <text x="801" y="464" class="nm" text-anchor="middle">IR</text>
    <text x="159" y="481" class="sm" text-anchor="middle">келесі команда адресі</text>
    <text x="373" y="481" class="sm" text-anchor="middle">салыстыру нәтижесі</text>
    <text x="587" y="481" class="sm" text-anchor="middle">жад аймақтары</text>
    <text x="801" y="481" class="sm" text-anchor="middle">ағымдағы нұсқау</text>
  </g>

  <rect x="40" y="500" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="531" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="531" class="pt">8 регистр × 16 бит = 16 байт: процессордың қол астындағы дерек осы ғана</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="531" class="pt">AX = 16 бит = 2 байт, мәндері 0-ден 65 535-ке дейін</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="531" class="pt">AX = AH · 256 + AL: бір орынның екі жартысына екі атау</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="531" class="pt">EAX-тің төменгі 16 биті AX-тің өзі, оған бөлек ұяшық жоқ</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="531" class="pt">RAX ⊃ EAX ⊃ AX ⊃ AL: төрт атау, кремнийдің бір бөлігі</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="531" class="pt">mov ax, 10-нан кейін: AL = 0Ah, AH = 00h, AX = 000Ah = 10</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="531" class="pt">IP = 1000h: процессор келесі нұсқауды алатын адрес</text></g>

  <text x="40" y="570" class="legend">көк: деректер мен дерек регистрлері · сары: процессорды басқару</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="gp n1" data-focus="gp">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Сегіз регистр бәріне жеткен</h4>
      <p>8086-да 16 биттік сегіз жалпы мақсаттағы регистр бар. Олардың аздығы сол заманға байланысты емес: регистрлер қымбат, оларды кристалдың өзінде, есептеу блоктарының қасында ұстайды, сондықтан олар мыңдап емес, әрқашан санаулы ғана болады.</p>
      <p>x86-64-те регистрлер он алтыға жетті. Жарты ғасырда олардың саны екі есе, ал жедел жадтың көлемі шамамен миллион есе өсті.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 n2" data-focus="ax16">
      <div class="step-kicker">2-қадам · өлшем</div>
      <h4>AX екі байт алады, 8086-ның бүкіл разрядтылығы осы</h4>
      <p>Он алты битпен 0-ден 65 535-ке дейінгі сандар жазылады. Процессордың разрядтылығы деп дәл осы өлшемді айтады: ол бір әрекетте осынша деректі жұмысқа ала алады.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal n3" data-focus="ahal">
      <div class="step-kicker">3-қадам · жартылар</div>
      <h4>AH пен AL жартылары сол AX-тің өзі</h4>
      <p>Регистрге тұтас немесе байттап қатынауға болады: <code>AH</code> жоғарғы байт, <code>AL</code> төменгі байт. Оларға арналған бөлек жад жоқ, бұл бір жұп байтқа ашылған екі терезе. <code>AL</code>-ге жазсаңыз, <code>AX</code>-тің төменгі жартысы өзгереді.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax n4" data-focus="eax">
      <div class="step-kicker">4-қадам · кеңейту</div>
      <h4>32 бит: AX алып тасталмай, ішіне салынды</h4>
      <p>32 биттік процессорлар шыққанда ескі бағдарламалар жұмысын жалғастыруы керек болды. Сондықтан жаңа <code>EAX</code> регистрі кеңейту ретінде жасалды: оның төменгі 16 биті сөзбе-сөз <code>AX</code>. Ескі бағдарлама оған ескі атымен қатынап, күткенін алады.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax rax n5" data-focus="rax">
      <div class="step-kicker">5-қадам · матрёшка</div>
      <h4>64 бит: сол операция тағы бір рет</h4>
      <p><code>RAX</code> үшін сол тәсіл қайталанды: 64 бит, оның төменгі 32 битін <code>EAX</code> алады. Төрт атау бір орынның бірінің ішіне бірі салынған бөліктерін сипаттайды, x86 үйлесімділігі осыған сүйенеді: 1978 жылғы код 2026 жылғы процессорда ресми түрде әлі іске қосылады.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax rax vals n6" data-focus="vals">
      <div class="step-kicker">6-қадам · біздің сандар</div>
      <h4>Бағдарламаның бірінші нұсқауы мұнда 10 санын салады</h4>
      <p>Біздің бағдарлама <code>mov ax, 10</code> нұсқауынан басталады. Он саны он алтылық жазбада <code>0Ah</code> болып жазылады, ол бір байтқа сыяды, сондықтан <code>AL</code>-ге түседі, ал <code>AH</code> нөл күйінде қалады. <code>EAX</code> пен <code>RAX</code>-тің барлық жоғарғы байттары да нөл, сондықтан бүкіл сызбада бір ғана ұяшық өзгереді.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax rax vals spec n7" data-focus="spec">
      <div class="step-kicker">7-қадам · басқару</div>
      <h4>Дерек емес, күй сақталатын бөлек регистрлер</h4>
      <p>Жалпы мақсаттағы регистрлер сандарды сақтайды. Бірақ процессор келесі қай команданы орындау керегін (<code>IP</code>), өткен салыстыру немен аяқталғанын (<code>FLAGS</code>) және дәл қазір қай команданы талдап жатқанын (<code>IR</code>) да есте сақтауы керек. Мақала бойы <code>IP</code> регистрін бақылаймыз: осы бір санның қалай өзгеретінінен процессор қай нұсқауларды қандай ретпен орындайтыны көрінеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>«Разрядтылық жад көлемін анықтайды» деген тұжырымға абай болыңыз:</strong> «процессор 0 мен 2<sup>разрядтылық</sup> аралығындағы адрестерге қатынай алады» деп жиі жазады, бірақ бұл дұрыс емес. Разрядтылық регистрлер мен деректердің енін анықтайды, ал адрестелетін жад көлемі адрес шинасы сымдарының санына байланысты, екеуінің тең болуы міндетті емес. 8086-ның регистрлері 16 биттік, бірақ адрес сымдары жиырма: 2<sup>20</sup> = 1 МБ, 64 КБ емес. 8086-да сегменттік регистрлер дәл осы сәйкессіздіктен пайда болды.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процессордың өз жады ондаған байт қана, әрі қарай оның осы байттарға деректерді қаншалықты жылдам әкеліп, қайта әкететінін қараймыз.
</div>

---

## 2-бөлім. Оқу циклі: байт шинамен қалай жүреді

<p>
  Регистрлерді толтырдық, енді олардағы сандар қайдан келетінін көрейік. Олар жадтан келеді. Жедел жад та, ROM да, диск те бірдей құрылған: бұл нөмірленген ұяшықтар жиыны, әр ұяшықта дәл бір байт жатады. Мұны <strong>байттық адрестеу</strong> деп атайды, ол бүгінге дейін өзгеріссіз жетті.
</p>

<p>
  Процессор мен жадты <strong>жүйелік шина</strong> жалғайды. Бұл үш топқа бөлінген физикалық сымдар шоғыры. <strong>Адрес шинасы</strong> арқылы процессор қай ұяшық керегін айтады; <strong>басқару шинасы</strong> арқылы онымен не істеу керегін хабарлайды; <strong>деректер шинасы</strong> арқылы жауап келеді. Процессор жете алатын жад көлемін адрес шинасындағы сымдар саны анықтайды:
</p>

<div class="math-display" data-tex="2^{16} = 64\ \text{КБ}, \qquad 2^{20} = 1\ \text{МБ}, \qquad 2^{32} = 4\ \text{ГБ}"></div>

<p>
  Мысал үшін он алты адрес сымын аламыз: осылай қарапайымырақ, бастапқы параграфтағы талдау да осылай құрылған. Нағыз 8086-да олар жиырма болған (бір мегабайт жад осыдан шығады), ал 8088-де сымдардың бір бөлігі кезек-кезек бірде адресті, бірде деректі тасымалдаған: мультиплекстеу микросхема корпусын арзандатқан. Қазіргі шиналар мультиплекстелмейді: адрес пен дерек қатар жүреді, өйткені жылдамдық енді бағадан маңыздырақ.
</p>

<p>
  Мұнда бәрі дерлік шатасатын бір жайт бар. Сымдар төменгі биттен жоғарғысына қарай нөмірленеді: <code>A0</code> төменгі, <code>A15</code> жоғарғы. Сымдарды нөмір ретімен солдан оңға қарай салсақ, санның үйреншікті жазбасы айнадағыдай теріс шығады. <code>1000h</code> адресі екілік жазбада <code>0001 0000 0000 0000</code>, ал <code>A0…A15</code> сымдарында ол <code>0000 0000 0000 1000</code> болып көрінеді. Сан өзгерген жоқ, оған қарау реті ғана өзгерді.
</p>

<div class="callout-blue">
  <strong>Белсенді нөл.</strong> Басқару шинасында логика төңкерілген: сигнал нөлге тең болғанда <em>жұмыс істейді</em>. Себебі жетпісінші жылдардың физикасында: ол кезде транзисторлық схеманы жоғары деңгейден гөрі төмен деңгеймен қосу оңай әрі арзан болған. Сондықтан «оқимыз» деген <code>RD = 0, WR = 1</code> деп жазылады, ал мұндай сигналдардың үстіне сызық қою қалыптасқан.
</div>

<p>
  Процессор <code>1000h</code> адресіндегі байтты алғысы келгенде сымдарда не болатынын қадамдап көрейік. Бұл бағдарламамыздың бірінші байты, ол <code>B8h</code> болып шығады.
</p>

<div class="stage" id="stageBus" tabindex="0">
  <div class="stage-figure">
<svg id="bs" viewBox="0 0 960 572" role="img" aria-label="Жадтан оқу циклінің уақыт диаграммасы: такт сигналы, адрес шинасы, RD және WR сигналдары, жауап CE және OE сигналдары, деректер шинасы">
  <style>
    #bs { font-family: Helvetica, Arial, sans-serif; }
    #bs .wave { stroke: #C29E08; stroke-width: 2; fill: none; }
    #bs .wctl { stroke: #5E5850; stroke-width: 2; fill: none; }
    #bs .busb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #bs .busg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #bs .idle { stroke: #B8B3A8; stroke-width: 1.4; stroke-dasharray: 5 5; fill: none; }
    #bs .tick { stroke: #E0DDD3; stroke-width: 1; stroke-dasharray: 3 4; }
    #bs .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bs .lbl { font-size: 14px; fill: #111111; }
    #bs .cap { font-size: 13px; fill: #5E5850; }
    #bs .sm  { font-size: 12px; fill: #5E5850; }
    #bs .red { font-size: 12px; fill: #C30B0A; }
    #bs .brace { stroke: #C29E08; stroke-width: 1.6; fill: none; }
    #bs .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #bs .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #bs .pt  { font-size: 15px; fill: #111111; }
    #bs .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">ЖАДТАН ОҚУ ЦИКЛІ · СЫМДАРДА НЕ БОЛЫП ЖАТЫР</text>

  <g data-key="clk">
    <line x1="200" y1="70" x2="200" y2="430" class="tick"/>
    <line x1="375" y1="70" x2="375" y2="430" class="tick"/>
    <line x1="550" y1="70" x2="550" y2="430" class="tick"/>
    <line x1="725" y1="70" x2="725" y2="430" class="tick"/>
    <line x1="900" y1="70" x2="900" y2="430" class="tick"/>
    <text x="287" y="62" class="cap" text-anchor="middle">1-такт</text>
    <text x="462" y="62" class="cap" text-anchor="middle">2-такт</text>
    <text x="637" y="62" class="cap" text-anchor="middle">3-такт</text>
    <text x="812" y="62" class="cap" text-anchor="middle">4-такт</text>
    <text x="186" y="99" class="nm" text-anchor="end">CLK</text>
    <path d="M200 80 H287 V108 H375 V80 H462 V108 H550 V80 H637 V108 H725 V80 H812 V108 H900" class="wave"/>
  </g>

  <g data-key="addr">
    <text x="186" y="151" class="nm" text-anchor="end">A0…A15</text>
    <rect x="200" y="132" width="700" height="28" rx="4" class="busb"/>
    <text x="550" y="151" class="lbl" text-anchor="middle">1000h = 0000 0000 0000 1000, сымдар реті A0 → A15</text>
  </g>

  <g data-key="ctrl">
    <text x="186" y="203" class="nm" text-anchor="end">RD</text>
    <path d="M200 184 H375 V212 H875 V184 H900" class="wctl"/>
    <text x="625" y="228" class="sm" text-anchor="middle">RD = 0: белсенді, процессор оқып жатыр</text>
    <text x="186" y="255" class="nm" text-anchor="end">WR</text>
    <path d="M200 236 H900" class="wctl"/>
    <text x="625" y="280" class="sm" text-anchor="middle">WR = 1: белсенді емес, жазу сұралмайды</text>
  </g>

  <g data-key="chip">
    <text x="186" y="307" class="nm" text-anchor="end">CE</text>
    <path d="M200 288 H270 V316 H880 V288 H900" class="wctl"/>
    <text x="186" y="359" class="nm" text-anchor="end">OE</text>
    <path d="M200 340 H430 V368 H870 V340 H900" class="wctl"/>
    <text x="625" y="332" class="sm" text-anchor="middle">CE = 0: керек жад чипі таңдалды</text>
    <text x="625" y="384" class="sm" text-anchor="middle">OE = 0: жад деректі шинаға шығарады</text>
  </g>

  <g data-key="data">
    <text x="186" y="411" class="nm" text-anchor="end">D0…D7</text>
    <path d="M200 406 H725" class="idle"/>
    <path d="M875 406 H900" class="idle"/>
    <rect x="725" y="392" width="150" height="28" rx="4" class="busg"/>
    <text x="800" y="411" class="lbl" text-anchor="middle">B8h</text>
  </g>

  <g data-key="rel" data-only="1">
    <circle cx="875" cy="184" r="5" fill="#C30B0A"/>
    <text x="900" y="176" class="red" text-anchor="end">RD босатылды, шина бос</text>
  </g>

  <g data-key="tally" data-only="1">
    <path d="M200 440 V450 H900 V440" class="brace"/>
    <text x="550" y="470" class="lbl" text-anchor="middle">бір оқу циклі = 4 такт = дәл 1 байт</text>
  </g>

  <rect x="40" y="490" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="521" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="521" class="pt">такт: уақыттың ең кіші бірлігі; 5 МГц-тік 8086-да бір такт = 200 нс</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="521" class="pt">1000h адресі → A0…A15 сымдарында: 0000 0000 0000 1000</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="521" class="pt">RD = 0 және WR = 1: «оқимыз, жазбаймыз»; мұнда нөл «белсенді» дегенді білдіреді</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="521" class="pt">CE = 0 және OE = 0: жадтың жауабы, чип таңдалды, шығыс ашық</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="521" class="pt">B8h = 1011 1000 → D0…D7 сымдарында: 0001 1101</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="521" class="pt">RD қайтадан 1: цикл жабылды, 1000h ұяшығы оқылды</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="521" class="pt">4 такт × бірінші нұсқаудың 3 байты = тек оны оқуға 12 такт</text></g>

  <text x="40" y="560" class="legend">сары: тактілер · көк: адрес · жасыл: келген дерек · сұр: басқару сымдары</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="clk n1" data-focus="clk">
      <div class="step-kicker">1-қадам · метроном</div>
      <h4>Әрі қарай болатынның бәрі тактімен жүреді</h4>
      <p><strong>Такт</strong> дегеніміз такт генераторының импульсі және процессордағы уақыттың ең кіші бірлігі. Барлық блок осы импульстің фронтында бір мезетте ауысады: схеманың әр бөлігі өз күйін қашан өзгертуге болатынын осыдан біледі.</p>
      <p>Бүкіл оқу циклі төрт такт алады. Бұл шина байтты бұдан жылдам оқи алмайды.</p>
    </div>
    <div class="step-panel" data-on="clk addr n2" data-focus="addr">
      <div class="step-kicker">2-қадам · адрес шинасы</div>
      <h4>Процессор ұяшық нөмірін шығарады</h4>
      <p>Он алты сым бар, әрқайсысында нөл немесе бір, бәрі бірігіп адрестің екілік жазбасын береді. Біз <code>1000h</code> адресін сұраймыз, сымдарда соған сәйкес комбинация пайда болады. Адрес бүкіл цикл бойы сымдарда тұрады: жад оны оқып үлгеруі керек.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl n3" data-focus="ctrl">
      <div class="step-kicker">3-қадам · басқару шинасы</div>
      <h4>Оқу ма, жазу ма, оны екі сым шешеді</h4>
      <p>Адрестің өзі жеткіліксіз: ұяшықпен не істеу керегін де айту керек. <code>RD</code> нөлге түседі (белсенді), <code>WR</code> мәні бір болып қала береді. Біз ROM-ға қатынап отырмыз, оған анықтамасы бойынша жазуға болмайды, сондықтан <code>WR</code> мұнда мүлде нөл бола алмас еді.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip n4" data-focus="chip">
      <div class="step-kicker">4-қадам · жадтың жауабы</div>
      <h4>Микросхема дайын екенін растайды</h4>
      <p>Жад өз сигналдарымен жауап береді: <code>CE</code> (Chip Enable) керек чипті таңдайды, өйткені платада олар бірнешеу, ал адрес шинасы ортақ. <code>OE</code> (Output Enable) микросхеманың шығысын деректер шинасына ашады. Екеуі де нөлде белсенді.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip data n5" data-focus="data">
      <div class="step-kicker">5-қадам · деректер шинасы</div>
      <h4>Байт сымдарда тек төртінші тактіде пайда болады</h4>
      <p><code>D0…D7</code> сегіз сымы ұяшықтың ішіндегісін әкеледі: <code>B8h</code>, яғни <code>1011 1000</code>. Сымдар реті адрестегідей теріс. 8086-ның деректер шинасы әдетте 8 биттік: бір циклде дәл бір байт өтеді.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip data rel n6" data-focus="rel">
      <div class="step-kicker">6-қадам · босату</div>
      <h4>RD бір мәніне қайтады, шина босайды</h4>
      <p><code>RD</code> сигналы белсенді тұрғанда шина бос емес, басқа ешкім жадқа қатынай алмайды. Сондықтан циклді міндетті түрде жабады. Одан кейін бәрі жаңа адреспен қайта басталады.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip data tally n7" data-focus="tally">
      <div class="step-kicker">7-қадам · баға</div>
      <h4>Бір байт төрт такт тұрады</h4>
      <p>Бұл санды есте сақтаңыз, ол мақаланың соңына дейін кездеседі. <code>mov ax, 10</code> нұсқауы үш байт алады, демек оны оқуға ғана үш цикл, он екі такт кетеді, ал процессор әлі ештеңе істей бастаған жоқ.</p>
      <p>Кейін осы уақытты қысқарту үшін кең шиналарды, кэштерді және алдын ала алу кезегін ойлап тапты.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жадқа әр қатынау протокол бойынша жүреді және төрт такт алады, қалған жылдамдықтың бәрін дерлік осы ұзақтық анықтайды.
</div>

---

## 3-бөлім. C тілінен машиналық кодқа

<p>
  Процессор Python-ды да, C++ тілін де түсінбейді. Ол тек байттарды түсінеді, әр байттың ол үшін бір мағынасы бар. Бағдарлама мәтінінен осы байттарға дейінгі жол атаулары ұқсас екі түрлі нәрсе арқылы өтеді, оларды бірден ажыратып алған жөн:
</p>

<ul>
  <li><strong>Ассемблер тілі</strong>: бір жолы бір машиналық нұсқауға дәл дерлік сәйкес келетін бағдарламалау тілі.</li>
  <li><strong>Ассемблер</strong>: ассемблер тіліндегі мәтінді машиналық кодқа аударатын транслятор бағдарлама.</li>
</ul>

<p>
  C компиляторы алдымен бағдарламаны ассемблер тіліне келтіреді, содан кейін ассемблер оны байттарға айналдырады. Әр архитектураның өз ассемблер тілі және өз нұсқаулар жиыны бар, сондықтан C тіліндегі бір жол x86 мен ARM үшін әртүрлі байт береді.
</p>

<p>
  Мақаланың соңына дейін мына бағдарламамен жұмыс істейміз. Ол әдейі қарапайым етіп алынған, есесіне жиырма байтқа толық сыяды:
</p>

<pre><code>int a = 10;
int b = 5;
int c = a + b;
if (c &gt; 20) c = 100;
c = c + 5;
return c;</code></pre>

<div class="callout-blue">
  <strong>Ассемблерде айнымалылар неге көрінбейді.</strong> C тілінде <code>a</code>, <code>b</code>, <code>c</code> бар; машиналық кодта айнымалылар мүлде жоқ. Компилятор оларды регистрлерге бөледі: <code>a</code> мәні <code>AX</code>-те, <code>b</code> мәні <code>BX</code>-те тұрады, ал <code>c</code> тікелей <code>AX</code>-тің үстіне жазылады, өйткені процессор «айнымалыларды» емес, тек регистрлердегі мәндерді қоса алады.
</div>

<div class="stage" id="stageTrans" tabindex="0">
  <div class="stage-figure">
<svg id="tr" viewBox="0 0 960 616" role="img" aria-label="Үш баған: C тіліндегі бағдарлама, сол кодтың ассемблер тіліндегі нұсқасы және он алтылық түрдегі машиналық код, әр нұсқаудың ұзындығымен">
  <style>
    #tr { font-family: Helvetica, Arial, sans-serif; }
    #tr .bc  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #tr .ba  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #tr .bm  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #tr .mono{ font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #tr .hd  { font-size: 14px; fill: #111111; font-weight: 700; }
    #tr .cap { font-size: 13px; fill: #5E5850; }
    #tr .sm  { font-size: 12px; fill: #5E5850; }
    #tr .red { font-size: 12px; fill: #C30B0A; }
    #tr .rule{ stroke: #E0DDD3; stroke-width: 1.4; }
    #tr .edge{ stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #tr .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #tr .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #tr .pt  { font-size: 15px; fill: #111111; }
    #tr .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="tr-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="30" class="cap">БІР БАҒДАРЛАМАНЫҢ ҮШ ЖАЗБАСЫ</text>

  <g data-key="src">
    <text x="165" y="52" class="hd" text-anchor="middle">C тіліндегі код</text>
    <line x1="40" y1="60" x2="290" y2="60" class="rule"/>
    <rect x="40" y="78"  width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="132" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="186" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="240" width="250" height="100" rx="6" class="bc"/>
    <rect x="40" y="348" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="402" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="456" width="250" height="46" rx="6" class="bc"/>
    <text x="54" y="107" class="mono">int a = 10;</text>
    <text x="54" y="161" class="mono">int b = 5;</text>
    <text x="54" y="215" class="mono">int c = a + b;</text>
    <text x="54" y="269" class="mono">if (c &gt; 20)</text>
    <text x="54" y="377" class="mono">  c = 100;</text>
    <text x="54" y="431" class="mono">c = c + 5;</text>
    <text x="54" y="485" class="mono">return c;</text>
  </g>

  <g data-key="a1">
    <text x="460" y="52" class="hd" text-anchor="middle">ассемблер тілі</text>
    <line x1="320" y1="60" x2="600" y2="60" class="rule"/>
    <line x1="294" y1="290" x2="316" y2="290" class="edge" marker-end="url(#tr-arw)"/>
    <rect x="320" y="78"  width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="132" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="107" class="mono">mov ax, 10</text>
    <text x="334" y="161" class="mono">mov bx, 5</text>
  </g>

  <g data-key="a2">
    <rect x="320" y="186" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="215" class="mono">add ax, bx</text>
  </g>

  <g data-key="a3">
    <rect x="320" y="240" width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="294" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="269" class="mono">cmp ax, 20</text>
    <text x="334" y="323" class="mono">jle L1</text>
  </g>

  <g data-key="a4">
    <rect x="320" y="348" width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="402" width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="456" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="377" class="mono">mov ax, 100</text>
    <text x="334" y="431" class="mono">L1: add ax, 5</text>
    <text x="334" y="485" class="mono">hlt</text>
  </g>

  <g data-key="inv" data-only="1">
    <text x="54" y="302" class="red">шарт төңкерілді:</text>
    <text x="54" y="320" class="red">c ≤ 20 болса, jle секіреді</text>
  </g>

  <g data-key="mc">
    <text x="765" y="52" class="hd" text-anchor="middle">машиналық код</text>
    <line x1="630" y1="60" x2="900" y2="60" class="rule"/>
    <line x1="604" y1="290" x2="626" y2="290" class="edge" marker-end="url(#tr-arw)"/>
    <rect x="630" y="78"  width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="132" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="186" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="240" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="294" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="348" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="402" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="456" width="270" height="46" rx="6" class="bm"/>
    <text x="644" y="107" class="mono">B8 0A 00</text>
    <text x="644" y="161" class="mono">BB 05 00</text>
    <text x="644" y="215" class="mono">01 D8</text>
    <text x="644" y="269" class="mono">3D 14 00</text>
    <text x="644" y="323" class="mono">7E 03</text>
    <text x="644" y="377" class="mono">B8 64 00</text>
    <text x="644" y="431" class="mono">05 05 00</text>
    <text x="644" y="485" class="mono">F4</text>
  </g>

  <g data-key="sizes">
    <text x="886" y="107" class="sm" text-anchor="end">3 байт</text>
    <text x="886" y="161" class="sm" text-anchor="end">3 байт</text>
    <text x="886" y="215" class="sm" text-anchor="end">2 байт</text>
    <text x="886" y="269" class="sm" text-anchor="end">3 байт</text>
    <text x="886" y="323" class="sm" text-anchor="end">2 байт</text>
    <text x="886" y="377" class="sm" text-anchor="end">3 байт</text>
    <text x="886" y="431" class="sm" text-anchor="end">3 байт</text>
    <text x="886" y="485" class="sm" text-anchor="end">1 байт</text>
  </g>

  <rect x="40" y="530" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="561" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="561" class="pt">C тіліндегі алты жол: a, b, c айнымалылары және бір шарт</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="561" class="pt">a → AX регистрі, b → BX регистрі; mov санды регистрге салады</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="561" class="pt">c = a + b енді add ax, bx болады, нәтиже AX-те қалады</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="561" class="pt">бір if = екі нұсқау: cmp салыстырады, jle секіру-секірмеуді шешеді</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="561" class="pt">L1 белгісі нұсқау емес, адрестің аты; байттарда ол болмайды</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="561" class="pt">әр жол санға айналды: B8 = AX-ке mov, 0A 00 = 10 мәнінің өзі</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="561" class="pt">3 + 3 + 2 + 3 + 2 + 3 + 3 + 1 = бүкіл бағдарламаға 20 байт</text></g>

  <text x="40" y="602" class="legend">көк: бастапқы код · сары: нұсқаулар · жасыл: процессор алатын байттар</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="src n1" data-focus="src">
      <div class="step-kicker">1-қадам · бастапқы код</div>
      <h4>Жеті нұсқау жасырынған алты жол</h4>
      <p>Бағдарлама <code>a</code>-ға онды, <code>b</code>-ге бесті салады, оларды қосады, нәтиже үлкен болса, оны жүзге ауыстырады және соңында бесті қосады. Нәтижені әзірге ойша есептеудің қажеті жоқ: оны машиналық кодтан аламыз.</p>
    </div>
    <div class="step-panel" data-on="src a1 n2" data-focus="a1">
      <div class="step-kicker">2-қадам · меншіктеу</div>
      <h4>Айнымалылар жоғалады, регистрлер қалады</h4>
      <p><code>mov ax, 10</code> «10-ды AX-ке салу» деп оқылады. Мұнда ешқандай «айнымалыны жариялау» жоқ: компилятор <code>a</code> мәні <code>AX</code>-те, <code>b</code> мәні <code>BX</code>-те тұрады деп шешті де, әрі қарай регистр аттарымен сөйлейді.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 n3" data-focus="a2">
      <div class="step-kicker">3-қадам · арифметика</div>
      <h4>Қосу бірінші операндтың үстіне жазады</h4>
      <p><code>add ax, bx</code> дегеніміз <code>AX = AX + BX</code>. Процессорда нәтижеге арналған бөлек орын жоқ, ол бірінші операндтың үстіне түседі. Сондықтан <code>c</code> айнымалысы <code>a</code> жатқан сол <code>AX</code>-те болып шықты: бұл жолдан кейін бағдарламаға <code>a</code> керек емес.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 inv n4" data-focus="a3">
      <div class="step-kicker">4-қадам · тармақталу</div>
      <h4>Бір if салыстыру мен секіруге айналады, ал шарт төңкеріледі</h4>
      <p><code>cmp ax, 20</code> нұсқауы <code>AX</code>-тен 20-ны шегереді, нәтижесін тастайды, ал <code>FLAGS</code> ішінде флагтарды қалдырады. <code>jle L1</code> (jump if less or equal) осы флагтарға қарап, <code>AX ≤ 20</code> болса, алға секіреді.</p>
      <p>Мұнда шарт төңкерілген. C тілінде <code>if (c &gt; 20)</code> деп жазылған, ал ассемблерде «<code>≤ 20</code> болса, секір» деп тұр. Солай болуы керек те: секіру мұнда шарттың денесінен <em>аттап өтеді</em>, сондықтан ол дәл шарт жалған болғанда іске қосылуы тиіс.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 a4 n5" data-focus="a4">
      <div class="step-kicker">5-қадам · қалғаны</div>
      <h4>Белгі адреске ат береді, командаға айналмайды</h4>
      <p><code>L1</code> бірде-бір байтқа айналмайды. Бұл ассемблерге берілген нұсқама: «осы жерге секіру болады, қашықтықты өзің есепте». Машиналық кодта одан тек өту нұсқауының ішіндегі сан қалады.</p>
      <p><code>hlt</code> процессорды тоқтатады, біздің бағдарлама осымен аяқталады.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 a4 mc n6" data-focus="mc">
      <div class="step-kicker">6-қадам · байттар</div>
      <h4>Ассемблер әр жолды сандарға айналдырады</h4>
      <p>Он алтылық жазба мұнда тек оқуға ыңғайлы болу үшін керек: <code>B8 0A 00</code> дегеніміз сол 24 бит <code>10111000 00001010 00000000</code>. Бірінші байт операцияның өзін, қалғандары оның немен орындалатынын кодтайды.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 a4 mc sizes n7" data-focus="sizes">
      <div class="step-kicker">7-қадам · ұзындық</div>
      <h4>Нұсқаулардың ұзындығы әртүрлі</h4>
      <p><code>hlt</code> бір байт, <code>mov</code> үш байт алады. x86 командаларының ұзындығы айнымалы, сондықтан біреуі қай жерде бітіп, екіншісі қай жерде басталатынын тек бірінші байтты декодтап барып білуге болады. Процессор «алға қарап», ағынды командаларға күні бұрын бөле алмайды: шекараны ол декодтау барысында ғана біледі.</p>
      <p>Барлығы жиырма байт. Келесі бөлімді осыдан бастаймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
  <strong>Бастапқы параграфтағы дәлсіздік.</strong> Хендбук мәтінінде «<code>mov ax, 5</code> нұсқауы <code>B8 0A 00</code> болды» делінген. Байттар дұрыс, ал мнемоника дұрыс емес: <code>0A</code> дегеніміз он, демек <code>B8 0A 00</code> бағдарламаның бірінші жолын, <code>mov ax, 10</code> нұсқауын кодтайды. <code>mov ax, 5</code> үшін байттар <code>B8 05 00</code> болар еді. Параграфта сол белгілеу әрі қарай орындалу уақытының есебіне де көшеді. Біз дәл <code>mov ax, 10</code> нұсқауын есептейміз.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> компилятор айнымалыларды регистрлерге бөліп, басқару конструкцияларын салыстырулар мен секірулерге айналдырады, ал ассемблер әр нұсқауды байттармен жазады.
</div>

---

## 4-бөлім. Бағдарлама жадта қалай жатады

<p>
  Іске қосылғаннан кейін машиналық код жедел жадқа түседі. Жиырма байтымыз <code>1000h</code> адресінен бастап қатар орналасты делік. <code>h</code> әрпі санның он алтылық екенін ғана білдіреді. Сонда бағдарламаның соңғы байты <code>1013h</code> адресінде болады.
</p>

<p>
  Жадта не <em>жоқ</em> екеніне қараңыз. Нұсқаулардың арасында бос орын жоқ, «команда осы жерден басталады» деген белгі жоқ, код пен дерекке бөлу де жоқ. Бұл жай ғана нөмірленген жиырма байт. Нұсқаулардың шекарасын тек декодер анықтайды: бірінші байтты оқып, команданы таниды, содан тағы қанша байт оқу керегін біледі.
</p>

<p>
  Нұсқаудың өзі екі бөліктен тұрады. <strong>Опкод</strong> (opcode): қай операцияны орындау және нәтижені қайда салу керегін кодтайтын бір немесе бірнеше байт. <strong>Операндтар</strong>: операция немен орындалса, сол, яғни тұрақты сан, регистр нөмірі немесе адрес.
</p>

<div class="stage" id="stageMem" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 562" role="img" aria-label="Бағдарламаның жадтағы 1000h бен 1013h аралығындағы адрестерде жатқан жиырма байты, нұсқаулардың шекаралары және бірінші нұсқаудың опкод пен операндқа бөлінуі">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .cell{ fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.2; }
    #mm .brk { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.4; }
    #mm .big { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.5; }
    #mm .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mm .hlY { fill: none; stroke: #C29E08; stroke-width: 3; }
    #mm .hlB { fill: none; stroke: #3576C0; stroke-width: 3; }
    #mm .hex { font-size: 13px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #mm .huge{ font-size: 30px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #mm .adr { font-size: 12px; fill: #5E5850; font-family: "Courier New", Courier, monospace; }
    #mm .lbl { font-size: 16px; fill: #111111; }
    #mm .cap { font-size: 13px; fill: #5E5850; }
    #mm .sm  { font-size: 12px; fill: #111111; }
    #mm .dash{ stroke: #B8B3A8; stroke-width: 1.2; stroke-dasharray: 5 4; fill: none; }
    #mm .edge{ stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #mm .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #mm .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #mm .pt  { font-size: 15px; fill: #111111; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="30" class="cap">ЖАДТАҒЫ БАҒДАРЛАМА: ҚАТАР ЖАТҚАН 20 БАЙТ, ЕШҚАНДАЙ БЕЛГІСІЗ</text>

  <g data-key="instr">
    <rect x="60"  y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="186" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="312" y="124" width="84"  height="22" rx="4" class="brk"/>
    <rect x="396" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="522" y="124" width="84"  height="22" rx="4" class="brk"/>
    <rect x="606" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="732" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="858" y="124" width="42"  height="22" rx="4" class="brk"/>
    <text x="123" y="140" class="sm" text-anchor="middle">mov ax, 10</text>
    <text x="249" y="140" class="sm" text-anchor="middle">mov bx, 5</text>
    <text x="354" y="140" class="sm" text-anchor="middle">add ax, bx</text>
    <text x="459" y="140" class="sm" text-anchor="middle">cmp ax, 20</text>
    <text x="564" y="140" class="sm" text-anchor="middle">jle L1</text>
    <text x="669" y="140" class="sm" text-anchor="middle">mov ax, 100</text>
    <text x="795" y="140" class="sm" text-anchor="middle">add ax, 5</text>
    <text x="879" y="140" class="sm" text-anchor="middle">hlt</text>
  </g>

  <g data-key="bytes">
    <rect x="60"  y="150" width="42" height="50" class="cell"/>
    <rect x="102" y="150" width="42" height="50" class="cell"/>
    <rect x="144" y="150" width="42" height="50" class="cell"/>
    <rect x="186" y="150" width="42" height="50" class="cell"/>
    <rect x="228" y="150" width="42" height="50" class="cell"/>
    <rect x="270" y="150" width="42" height="50" class="cell"/>
    <rect x="312" y="150" width="42" height="50" class="cell"/>
    <rect x="354" y="150" width="42" height="50" class="cell"/>
    <rect x="396" y="150" width="42" height="50" class="cell"/>
    <rect x="438" y="150" width="42" height="50" class="cell"/>
    <rect x="480" y="150" width="42" height="50" class="cell"/>
    <rect x="522" y="150" width="42" height="50" class="cell"/>
    <rect x="564" y="150" width="42" height="50" class="cell"/>
    <rect x="606" y="150" width="42" height="50" class="cell"/>
    <rect x="648" y="150" width="42" height="50" class="cell"/>
    <rect x="690" y="150" width="42" height="50" class="cell"/>
    <rect x="732" y="150" width="42" height="50" class="cell"/>
    <rect x="774" y="150" width="42" height="50" class="cell"/>
    <rect x="816" y="150" width="42" height="50" class="cell"/>
    <rect x="858" y="150" width="42" height="50" class="cell"/>
    <text x="81"  y="181" class="hex" text-anchor="middle">B8</text>
    <text x="123" y="181" class="hex" text-anchor="middle">0A</text>
    <text x="165" y="181" class="hex" text-anchor="middle">00</text>
    <text x="207" y="181" class="hex" text-anchor="middle">BB</text>
    <text x="249" y="181" class="hex" text-anchor="middle">05</text>
    <text x="291" y="181" class="hex" text-anchor="middle">00</text>
    <text x="333" y="181" class="hex" text-anchor="middle">01</text>
    <text x="375" y="181" class="hex" text-anchor="middle">D8</text>
    <text x="417" y="181" class="hex" text-anchor="middle">3D</text>
    <text x="459" y="181" class="hex" text-anchor="middle">14</text>
    <text x="501" y="181" class="hex" text-anchor="middle">00</text>
    <text x="543" y="181" class="hex" text-anchor="middle">7E</text>
    <text x="585" y="181" class="hex" text-anchor="middle">03</text>
    <text x="627" y="181" class="hex" text-anchor="middle">B8</text>
    <text x="669" y="181" class="hex" text-anchor="middle">64</text>
    <text x="711" y="181" class="hex" text-anchor="middle">00</text>
    <text x="753" y="181" class="hex" text-anchor="middle">05</text>
    <text x="795" y="181" class="hex" text-anchor="middle">05</text>
    <text x="837" y="181" class="hex" text-anchor="middle">00</text>
    <text x="879" y="181" class="hex" text-anchor="middle">F4</text>
  </g>

  <g data-key="addrs">
    <text x="123" y="218" class="adr" text-anchor="middle">1000h</text>
    <text x="249" y="218" class="adr" text-anchor="middle">1003h</text>
    <text x="354" y="218" class="adr" text-anchor="middle">1006h</text>
    <text x="459" y="218" class="adr" text-anchor="middle">1008h</text>
    <text x="564" y="218" class="adr" text-anchor="middle">100Bh</text>
    <text x="669" y="218" class="adr" text-anchor="middle">100Dh</text>
    <text x="795" y="218" class="adr" text-anchor="middle">1010h</text>
    <text x="879" y="218" class="adr" text-anchor="middle">1013h</text>
    <text x="40" y="240" class="cap">әр байттың өз адресі бар; тек нұсқау басталатын байттардың адресі жазылған</text>
  </g>

  <g data-key="zoom">
    <path d="M60 202 L200 278" class="dash"/>
    <path d="M186 202 L800 278" class="dash"/>
    <rect x="200" y="280" width="200" height="80" class="big"/>
    <rect x="400" y="280" width="200" height="80" class="big"/>
    <rect x="600" y="280" width="200" height="80" class="big"/>
    <text x="300" y="328" class="huge" text-anchor="middle">B8</text>
    <text x="500" y="328" class="huge" text-anchor="middle">0A</text>
    <text x="700" y="328" class="huge" text-anchor="middle">00</text>
    <text x="300" y="384" class="adr" text-anchor="middle">1000h</text>
    <text x="500" y="384" class="adr" text-anchor="middle">1001h</text>
    <text x="700" y="384" class="adr" text-anchor="middle">1002h</text>
  </g>

  <g data-key="op">
    <rect x="200" y="280" width="200" height="80" class="hlY"/>
    <text x="300" y="272" class="cap" text-anchor="middle">опкод</text>
  </g>

  <g data-key="imm">
    <rect x="400" y="280" width="400" height="80" class="hlB"/>
    <text x="500" y="272" class="cap" text-anchor="middle">операнд · төменгі байт</text>
    <text x="700" y="272" class="cap" text-anchor="middle">операнд · жоғарғы байт</text>
  </g>

  <g data-key="le">
    <path d="M600 366 V390 H648 V400" class="edge" marker-end="url(#mm-arw)"/>
    <text x="540" y="429" class="cap" text-anchor="end">төменгі байт бірінші жатады</text>
    <rect x="560" y="404" width="240" height="40" rx="8" class="bg"/>
    <text x="680" y="429" class="lbl" text-anchor="middle">AX = 000Ah = 10</text>
  </g>

  <rect x="40" y="470" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="501" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="501" class="pt">қатарынан 20 байт: B8 0A 00 BB 05 00 01 D8 3D 14 00 7E 03 B8 64 00 05 05 00 F4</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="501" class="pt">байттық адрестеу: 1000h + 20 байт = соңғы байт 1013h адресінде</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="501" class="pt">ұзындықтары 3, 3, 2, 3, 2, 3, 3, 1: байттардың өзінде бұл шекаралар белгіленбеген</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="501" class="pt">1000h, 1001h, 1002h адрестеріндегі алғашқы үш байтты талдаймыз</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="501" class="pt">B8 = MOV r16, imm16: «келесі екі байтты AX-ке салу»</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="501" class="pt">0A 00: тікелей мәннің екі байты</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="501" class="pt">little-endian: 0A 00 жазбасы 0A00h = 2560 емес, 000Ah = 10 деп оқылады</text></g>

  <text x="40" y="548" class="legend">көк: байттар мен деректер · сары: операция коды · жасыл: жиналған мән</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="bytes n1" data-focus="bytes">
      <div class="step-kicker">1-қадам · шын мәнінде қалай көрінеді</div>
      <h4>Қатар тұрған жиырма сан</h4>
      <p>Бүкіл бағдарлама жадта осылай көрінеді. Аттар да, жолдар да, шегіністер де жоқ, тек байттар. Процессор дәл осы тізбекті талдайды.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs n2" data-focus="addrs">
      <div class="step-kicker">2-қадам · адрестеу</div>
      <h4>Әр байттың өз нөмірі бар</h4>
      <p>Бірінші байт <code>1000h</code> адресінде, екіншісі <code>1001h</code> адресінде жатыр, әрі қарай да солай. Олардың кез келгеніне бөлек қатынауға болады: ROM-ға, жедел жадқа және дисктерге ортақ байттық адрестеу деген осы.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr n3" data-focus="instr">
      <div class="step-kicker">3-қадам · шекаралар</div>
      <h4>Нұсқаулардың шекарасы еш жерде жазылмаған</h4>
      <p>Сегіз нұсқау 3, 3, 2, 3, 2, 3 және 3 байт, оған қоса <code>hlt</code> үшін бір байт алады. Бірақ жадта олардың арасын ештеңе бөлмейді. Бағдарламаны <code>1000h</code> емес, <code>1001h</code> адресінен бастап оқысақ, процессор шыққан мағынасыз байттарды да адал декодтап, орындай береді: адасқанын білетін ешқандай тәсілі жоқ.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom n4" data-focus="zoom">
      <div class="step-kicker">4-қадам · үлкейтеміз</div>
      <h4>Бірінші нұсқаудың үш байтын аламыз</h4>
      <p><code>B8 0A 00</code>. Енді мынаны білу керек: процессор мұның бір бүтін екенін, қайсысы команда, қайсысы сан екенін қайдан біледі.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom op n5" data-focus="op">
      <div class="step-kicker">5-қадам · опкод</div>
      <h4>Бірінші байт не істеу керегін де, қайда салу керегін де айтады</h4>
      <p><code>B8</code> дегеніміз <code>MOV r16, imm16</code> опкоды, регистр нөмірі оның ішіне енгізіліп қойған: мұнда ол <code>AX</code>. Көршісі <code>BB</code> опкодының төменгі тетрадасы басқа: бұл да сол <code>MOV</code>, бірақ <code>BX</code>-ке салады. <code>mov bx, 5</code> нұсқауының <code>BB</code> байтынан басталуы содан.</p>
      <p>Нұсқаудың ұзындығы да опкодтан шығады: мән тікелей әрі 16 биттік болғандықтан, тағы екі байт оқу керек.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom op imm n6" data-focus="imm">
      <div class="step-kicker">6-қадам · операнд</div>
      <h4>Келесі екі байтта санның өзі тұр</h4>
      <p>Оларды тікелей мән (immediate) деп атайды: ол жадтың бір адресінде емес, командалар ағынының өзінде жатады. Мұндай мәнді бөлек жүктеудің қажеті жоқ, ол нұсқаумен бірге келеді.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom op imm le n7" data-focus="le">
      <div class="step-kicker">7-қадам · байттар реті</div>
      <h4>Төменгі байт кіші адресте жатады</h4>
      <p>Байттар <code>0A 00</code> ретімен тұр, ал сан <code>000Ah</code>, яғни он болып шығады. Бұл <strong>little-endian</strong> реті. Алтыншы нұсқаудағы жүздің <code>64 00</code>, ал салыстырудағы жиырманың <code>14 00</code> болып жазылуы да содан.</p>
      <p>Жад дампын оқығанда ең жиі кететін қате: <code>0A 00</code> жазбасын солдан оңға қарай <code>0A00h</code> = 2560 деп оқу.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жадта тек нөмірленген байттар жатыр, ал олардың қай жері нұсқау екені процессордың қай адрестен оқи бастағанына байланысты.
</div>

---

## 5-бөлім. Fetch → Decode → Execute → Store

<p>
  Енді бәрін біріктірейік. Байттар жадта жатыр, шина оларды әкеле алады, регистрлер сан қабылдауға дайын. Процессор әр нұсқаумен не істейтінін түсіну ғана қалды. Ол қосылғаннан өшкенге дейін әрқашан бірдей төрт қадамды айналдыра қайталайды:
</p>

<ol>
  <li><strong>Fetch</strong>: нұсқауды жадтан <code>IP</code>-дегі адрес бойынша алу.</li>
  <li><strong>Decode</strong>: опкодты декодтап, операндтарды оқып бітіру.</li>
  <li><strong>Execute</strong>: орындау, яғни ALU-да есептеу, деректі көшіру, секіру.</li>
  <li><strong>Store</strong>: жазатын жер болса, нәтижені жазу.</li>
</ol>

<p>
  Мұнда бірінші бөлімдегі екі регистр кездеседі. <code>IP</code> (Instruction Pointer) келесі команданың адресін сақтайды, байттар жиынын тізбекке айналдыратын да сол. <code>IR</code> (Instruction Register) процессор дәл қазір талдап жатқан нұсқауды ұстайды.
</p>

<p>
  Бағдарламамыздың бірінші нұсқауымен циклді толық жүріп өтейік: <code>1000h</code> адресіндегі <code>mov ax, 10</code>.
</p>

<div class="stage" id="stageCycle" tabindex="0">
  <div class="stage-figure">
<svg id="fd" viewBox="0 0 960 570" role="img" aria-label="Нұсқаудың жолы: жадтан шина арқылы команда регистріне, одан декодерге, содан кейін регистрлерге; төменде тактілердің цикл қадамдарына бөлінуі">
  <style>
    #fd { font-family: Helvetica, Arial, sans-serif; }
    #fd .box { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.5; }
    #fd .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #fd .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #fd .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #fd .band{ fill: #F4F2EC; stroke: #B8B3A8; stroke-width: 1.3; }
    #fd .frame{ fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 6 5; }
    #fd .hl  { fill: none; stroke: #C29E08; stroke-width: 3; }
    #fd .no  { fill: none; stroke: #C30B0A; stroke-width: 2; stroke-dasharray: 5 4; }
    #fd .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #fd .nm  { font-size: 13px; fill: #5E5850; }
    #fd .lbl { font-size: 16px; fill: #111111; }
    #fd .mono{ font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #fd .cap { font-size: 13px; fill: #5E5850; }
    #fd .red { font-size: 13px; fill: #C30B0A; }
    #fd .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #fd .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #fd .pt  { font-size: 15px; fill: #111111; }
    #fd .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="125" y="82" class="cap" text-anchor="middle">жад</text>
  <text x="262" y="82" class="cap" text-anchor="middle">жүйелік шина</text>
  <text x="330" y="62" class="cap">процессор</text>

  <rect x="40" y="90" width="170" height="210" rx="8" class="box"/>
  <rect x="56" y="110" width="138" height="40" rx="5" class="bx"/>
  <rect x="56" y="160" width="138" height="40" rx="5" class="bx"/>
  <rect x="56" y="210" width="138" height="40" rx="5" class="bx"/>
  <text x="125" y="135" class="mono" text-anchor="middle">1000h  B8</text>
  <text x="125" y="185" class="mono" text-anchor="middle">1001h  0A</text>
  <text x="125" y="235" class="mono" text-anchor="middle">1002h  00</text>

  <rect x="232" y="90" width="60" height="210" rx="8" class="band"/>
  <text x="262" y="144" class="nm" text-anchor="middle">адрес</text>
  <text x="262" y="184" class="nm" text-anchor="middle">басқ.</text>
  <text x="262" y="224" class="nm" text-anchor="middle">дерек</text>

  <rect x="320" y="70" width="600" height="250" rx="10" class="frame"/>

  <rect x="350" y="110" width="150" height="50" rx="6" class="box"/>
  <text x="360" y="128" class="nm">IR</text>
  <rect x="350" y="190" width="150" height="60" rx="6" class="box"/>
  <text x="360" y="208" class="nm">декодер</text>
  <rect x="750" y="110" width="150" height="140" rx="6" class="box"/>
  <text x="825" y="128" class="nm" text-anchor="middle">регистрлер</text>
  <rect x="766" y="138" width="118" height="38" rx="5" class="bx"/>
  <rect x="766" y="186" width="118" height="38" rx="5" class="bx"/>
  <text x="780" y="162" class="mono">AX</text>
  <text x="780" y="210" class="mono">BX</text>

  <g data-key="ip">
    <rect x="560" y="110" width="140" height="50" rx="6" class="by"/>
    <text x="570" y="128" class="nm">IP</text>
    <text x="630" y="150" class="mono" text-anchor="middle">1000h</text>
  </g>

  <g data-key="alu">
    <rect x="560" y="190" width="140" height="60" rx="6" class="by"/>
    <text x="570" y="208" class="nm">ALU</text>
    <text x="630" y="232" class="nm" text-anchor="middle">қосу, салыстыру</text>
  </g>

  <g data-key="fetch">
    <path d="M630 160 V176 H298" class="edge" marker-end="url(#fd-arw)"/>
    <path d="M194 130 H228" class="edge" marker-end="url(#fd-arw)"/>
    <path d="M292 135 H346" class="edge" marker-end="url(#fd-arw)"/>
    <rect x="56" y="110" width="138" height="40" rx="5" class="hl"/>
    <text x="425" y="150" class="mono" text-anchor="middle">B8</text>
  </g>

  <g data-key="fetch2">
    <rect x="56" y="160" width="138" height="40" rx="5" class="hl"/>
    <rect x="56" y="210" width="138" height="40" rx="5" class="hl"/>
    <text x="40" y="320" class="cap">тағы екі сұрау: 1001h және 1002h</text>
  </g>

  <g data-key="decode">
    <path d="M425 160 V186" class="edge" marker-end="url(#fd-arw)"/>
    <text x="425" y="232" class="nm" text-anchor="middle">MOV r16, imm16</text>
  </g>

  <g data-key="exec">
    <path d="M500 245 V278 H730 V152 H746" class="edge" marker-end="url(#fd-arw)"/>
    <text x="870" y="162" class="mono" text-anchor="end">000Ah</text>
  </g>

  <g data-key="noalu" data-only="1">
    <rect x="560" y="190" width="140" height="60" rx="6" class="no"/>
    <text x="40" y="344" class="red">mov ештеңе есептемейді, бұл нұсқауда ALU бос тұрады</text>
  </g>

  <g data-key="store" data-only="1">
    <rect x="40" y="90" width="170" height="210" rx="8" class="no"/>
    <text x="40" y="368" class="red">Store: жадқа жазатын ештеңе жоқ, нәтиже регистрде тұр</text>
  </g>

  <g data-key="ipn" data-only="1">
    <text x="630" y="102" class="mono" text-anchor="middle">IP += 3 → 1003h</text>
  </g>

  <g data-key="tl">
    <rect x="60" y="400" width="630" height="40" rx="6" class="bx"/>
    <rect x="690" y="400" width="210" height="40" rx="6" class="by"/>
    <text x="375" y="425" class="lbl" text-anchor="middle">Fetch · 12 такт</text>
    <text x="795" y="425" class="lbl" text-anchor="middle">Execute · 4</text>
    <text x="60" y="462" class="cap">Decode тегін дерлік, Store бос: бір нұсқауға барлығы 16 такт</text>
  </g>

  <rect x="40" y="480" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="511" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="511" class="pt">IP = 1000h: байттарды бағдарламаға біріктіретін жалғыз нәрсе</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="511" class="pt">Fetch: 1000h адресіне сұрау → IR-ға B8 келеді (4 такт)</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="511" class="pt">3 байт = шинаның 3 циклі = 4 × 3 = тек алуға 12 такт</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="511" class="pt">Decode: B8 → MOV r16, imm16, қабылдаушы AX, нұсқау ұзындығы 3 байт</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="511" class="pt">Execute: 0A 00 байттары 000Ah болып жиналып, AX-ке түседі (4 такт)</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="511" class="pt">ALU тек add ax, bx пен cmp ax, 20 кезінде қосылады</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="511" class="pt">Store өткізілді; IP += 3 → 1003h, келесі нұсқаудың адресі</text></g>
  <g data-key="n8" data-only="1"><text x="180" y="511" class="pt">12 + 0 + 4 + 0 = 16 такт, оның 12-сі жадты күтуге кетеді</text></g>

  <text x="40" y="556" class="legend">көк: деректер мен байттар · сары: басқару мен тактілер · қызыл: орындалмайтын нәрсе</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="ip alu n1" data-focus="ip">
      <div class="step-kicker">1-қадам · бәрі неден басталады</div>
      <h4>Процессор IP-дегі адрестен бастайды</h4>
      <p>Іске қосылар алдында <code>IP</code>-де <code>1000h</code> тұрады: бірінші байттың адресі. Процессор бағдарламаның атын да, ұзындығын да білмейді. Ол бір ғана адресті біледі де, байтты сол жерден алады.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch n2" data-focus="fetch">
      <div class="step-kicker">2-қадам · Fetch</div>
      <h4>Адрес шинаға шығады, байт IR-ға келеді</h4>
      <p>Бұл екінші бөлімде талдаған оқу циклінің дәл өзі: адрес <code>A0…A15</code> сымдарында, <code>RD = 0</code>, төрт тактіден кейін <code>D0…D7</code> сымдарында <code>B8</code> пайда болады. Ол <code>IR</code>-ға түседі.</p>
      <p>Бұл кезеңде процессор мұның қандай нұсқау екенін әлі білмейді. <code>IR</code>-да жай ғана 184 саны тұр.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 n3" data-focus="fetch2">
      <div class="step-kicker">3-қадам · бір байттан ұзын алу</div>
      <h4>Шинаның бір циклі жетпейді</h4>
      <p>Нұсқау үш байт алады, ал шина бір циклде бір байт әкеледі. Демек, <code>1001h</code> және <code>1002h</code> адрестеріне тағы екі рет қатынау керек. Нұсқауды толық алудың өзіне он екі такт кетеді.</p>
      <p>Кең шиналар, нұсқаулар кэші және алдын ала алу кезегі осы тактілерді қысқарту үшін пайда болады.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode n4" data-focus="decode">
      <div class="step-kicker">4-қадам · Decode</div>
      <h4>Декодер команданы және оның ұзындығын таниды</h4>
      <p>Басқару блогы <code>B8</code>-ге қарап түсінеді: бұл 16 биттік тікелей мәні бар <code>MOV</code>, қабылдаушысы <code>AX</code>. Операндтың екі байт, ал бүкіл нұсқаудың үш байт алатыны да опкодтан шығады.</p>
      <p>8086-да декодтау тегін дерлік болған: бірнеше логикалық вентиль, бір тактіден аз.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec n5" data-focus="exec">
      <div class="step-kicker">5-қадам · Execute</div>
      <h4>Мән регистрге көшіріледі</h4>
      <p><code>0A 00</code> байттары little-endian ретімен <code>000Ah</code> санына жиналып, <code>AX</code>-ке жазылады. Нұсқау төрт тактіде орындалды.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec noalu n6" data-focus="alu noalu">
      <div class="step-kicker">6-қадам · не болған жоқ</div>
      <h4>Бұл нұсқауға ALU қатыспайды</h4>
      <p>Арифметикалық-логикалық құрылғы есептейді: қосу, азайту, салыстыру, ығыстыру, логикалық операциялар. <code>mov</code> ештеңе есептемейді, ол тек көшіреді, сондықтан ALU бос тұрады.</p>
      <p>Біздің бағдарламада ALU екі рет қосылады: <code>add ax, bx</code> және <code>cmp ax, 20</code> кезінде. Қалған бес нұсқау оған соқпай өтеді.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec noalu store ipn n7" data-focus="store ipn">
      <div class="step-kicker">7-қадам · Store және келесіге өту</div>
      <h4>Жазатын ештеңе жоқ, тек IP-ні жылжытамыз</h4>
      <p><code>Store</code> қадамы нәтиже жадқа қайтуы керек болғанда қажет. Бізде ол регистрде қалды, сондықтан қадам бос.</p>
      <p>Одан кейін <code>IP</code> орындалған нұсқаудың ұзындығына, үшке артып, <code>1003h</code> болады. Цикл осы адрестен қайта басталады. Процессорда «келесі жолға өту» деген бөлек әрекет жоқ, ол тек бір санға ұзындықты қосады.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec noalu store ipn tl n8" data-focus="tl">
      <div class="step-kicker">8-қадам · циклдің бағасы</div>
      <h4>Он алты такт, оның он екісі күтуге кетеді</h4>
      <p>Қосып көріңіз: алу 12, декодтау нөлге жуық, орындау 4, жазу 0. Регистрге бір санды салатын ғана нұсқауға барлығы 16 такт кетеді.</p>
      <p>Осы уақыттың төрттен үшінде процессор жадты күтеді. Бұл қатынасты есте сақтаңыз: мақаланың соңында қазіргі процессорларда дәл осы жақсартылғанын көреміз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> әр айналымда процессор нұсқауды <code>IP</code>-дегі адрес бойынша оқиды, орындайды және сол адреске нұсқаудың ұзындығын қосады.
</div>

---

## 6-бөлім. Бүкіл бағдарламаны орындап шығу

<p>
  Бір циклді талдадық. Енді жеті нұсқауды түгел өткізіп, регистрлерде не болатынын көрейік. Осы көріністен кейін машиналық кодтың кез келген бөлігі немен аяқталатынын қолмен есептеп айтуға болады.
</p>

<p>
  Бізге флагтар керек болады. <code>cmp ax, 20</code> нұсқауы <code>AX</code>-тен 20-ны шегереді, нәтижесін тастайды, ал <code>FLAGS</code> регистрінде із қалдырады: бізге екі бит жеткілікті.
</p>

<table class="shape-table">
  <tr><th>Флаг</th><th>Нені білдіреді</th><th>AX = 15 болғанда cmp ax, 20-дан кейін</th></tr>
  <tr><td><code>ZF</code></td><td>азайту нәтижесі нөлге тең, яғни операндтар тең</td><td>0: сандар тең емес</td></tr>
  <tr><td><code>SF</code></td><td>нәтиже теріс</td><td>1: 15 − 20 = −5</td></tr>
</table>

<p>
  <code>jle</code> (jump if less or equal) шарты дәл осы биттерді оқиды: <code>ZF = 1</code> болса (тең) немесе <code>SF</code> нәтиже теріс десе (кіші), секіру орындалады.
</p>

<div class="stage" id="stageRun" tabindex="0">
  <div class="stage-figure">
<svg id="rn" viewBox="0 0 960 652" role="img" aria-label="Бағдарламаның орындалу кестесі: әр нұсқау үшін адрес, AX пен BX мәндері, флагтар, келесі адрес және такт саны">
  <style>
    #rn { font-family: Helvetica, Arial, sans-serif; }
    #rn .row { fill: #FFFFFF; }
    #rn .rowr{ fill: #FFF2F2; }
    #rn .hdr { fill: #F4F8FD; stroke: #E0DDD3; stroke-width: 1.2; }
    #rn .grid{ stroke: #E0DDD3; stroke-width: 1.1; }
    #rn .out { fill: none; stroke: #C9C4B8; stroke-width: 1.5; }
    #rn .hd  { font-size: 13px; fill: #244f81; font-weight: 700; }
    #rn .mono{ font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #rn .monr{ font-size: 14px; fill: #C30B0A; font-family: "Courier New", Courier, monospace; }
    #rn .cap { font-size: 13px; fill: #5E5850; }
    #rn .red { font-size: 13px; fill: #C30B0A; }
    #rn .lbl { font-size: 15px; fill: #111111; }
    #rn .okc { fill: #E4F5D6; }
    #rn .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #rn .arw { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #rn .strike { stroke: #C30B0A; stroke-width: 1.6; }
    #rn .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #rn .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #rn .pt  { font-size: 15px; fill: #111111; }
    #rn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="rn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <text x="40" y="30" class="cap">ӘР НҰСҚАУДАН КЕЙІН РЕГИСТРЛЕРДЕ НЕ ТҰРАДЫ</text>

  <g data-key="r1">
    <rect x="40" y="104" width="860" height="48" class="row"/>
    <text x="85"  y="134" class="mono" text-anchor="middle">1000h</text>
    <text x="144" y="134" class="mono">mov ax, 10</text>
    <text x="350" y="134" class="mono" text-anchor="middle">000Ah</text>
    <text x="450" y="134" class="mono" text-anchor="middle">0000h</text>
    <text x="535" y="134" class="mono" text-anchor="middle">—</text>
    <text x="605" y="134" class="mono" text-anchor="middle">—</text>
    <text x="700" y="134" class="mono" text-anchor="middle">1003h</text>
    <text x="830" y="134" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r2">
    <rect x="40" y="152" width="860" height="48" class="row"/>
    <text x="85"  y="182" class="mono" text-anchor="middle">1003h</text>
    <text x="144" y="182" class="mono">mov bx, 5</text>
    <text x="350" y="182" class="mono" text-anchor="middle">000Ah</text>
    <text x="450" y="182" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="182" class="mono" text-anchor="middle">—</text>
    <text x="605" y="182" class="mono" text-anchor="middle">—</text>
    <text x="700" y="182" class="mono" text-anchor="middle">1006h</text>
    <text x="830" y="182" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r3">
    <rect x="40" y="200" width="860" height="48" class="row"/>
    <text x="85"  y="230" class="mono" text-anchor="middle">1006h</text>
    <text x="144" y="230" class="mono">add ax, bx</text>
    <text x="350" y="230" class="mono" text-anchor="middle">000Fh</text>
    <text x="450" y="230" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="230" class="mono" text-anchor="middle">0</text>
    <text x="605" y="230" class="mono" text-anchor="middle">0</text>
    <text x="700" y="230" class="mono" text-anchor="middle">1008h</text>
    <text x="830" y="230" class="mono" text-anchor="middle">11</text>
  </g>

  <g data-key="r4">
    <rect x="40" y="248" width="860" height="48" class="row"/>
    <text x="85"  y="278" class="mono" text-anchor="middle">1008h</text>
    <text x="144" y="278" class="mono">cmp ax, 20</text>
    <text x="350" y="278" class="mono" text-anchor="middle">000Fh</text>
    <text x="450" y="278" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="278" class="mono" text-anchor="middle">0</text>
    <text x="605" y="278" class="mono" text-anchor="middle">1</text>
    <text x="700" y="278" class="mono" text-anchor="middle">100Bh</text>
    <text x="830" y="278" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r5">
    <rect x="40" y="296" width="860" height="48" class="row"/>
    <text x="85"  y="326" class="mono" text-anchor="middle">100Bh</text>
    <text x="144" y="326" class="mono">jle L1</text>
    <text x="350" y="326" class="mono" text-anchor="middle">000Fh</text>
    <text x="450" y="326" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="326" class="mono" text-anchor="middle">0</text>
    <text x="605" y="326" class="mono" text-anchor="middle">1</text>
    <text x="700" y="326" class="mono" text-anchor="middle">1010h</text>
    <text x="830" y="326" class="mono" text-anchor="middle">24</text>
    <path d="M34 320 H20 V416 H34" class="arw" marker-end="url(#rn-arw)"/>
  </g>

  <g data-key="skip">
    <rect x="40" y="344" width="860" height="48" class="rowr"/>
    <text x="85"  y="374" class="monr" text-anchor="middle">100Dh</text>
    <text x="144" y="374" class="monr">mov ax, 100</text>
    <text x="350" y="374" class="monr" text-anchor="middle">—</text>
    <text x="450" y="374" class="monr" text-anchor="middle">—</text>
    <text x="535" y="374" class="monr" text-anchor="middle">—</text>
    <text x="605" y="374" class="monr" text-anchor="middle">—</text>
    <text x="700" y="374" class="monr" text-anchor="middle">—</text>
    <text x="830" y="374" class="monr" text-anchor="middle">0</text>
    <line x1="136" y1="369" x2="296" y2="369" class="strike"/>
    <text x="40" y="552" class="red">100Dh адресіндегі B8 64 00 үш байты жадта жатыр, бірақ бірде-бір рет орындалмайды</text>
  </g>

  <g data-key="r7">
    <rect x="40" y="392" width="860" height="48" class="row"/>
    <text x="85"  y="422" class="mono" text-anchor="middle">1010h</text>
    <text x="144" y="422" class="mono">add ax, 5</text>
    <text x="350" y="422" class="mono" text-anchor="middle">0014h</text>
    <text x="450" y="422" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="422" class="mono" text-anchor="middle">0</text>
    <text x="605" y="422" class="mono" text-anchor="middle">1</text>
    <text x="700" y="422" class="mono" text-anchor="middle">1013h</text>
    <text x="830" y="422" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r8">
    <rect x="40" y="440" width="860" height="48" class="row"/>
    <rect x="300" y="440" width="100" height="48" class="okc"/>
    <text x="85"  y="470" class="mono" text-anchor="middle">1013h</text>
    <text x="144" y="470" class="mono">hlt</text>
    <text x="350" y="470" class="mono" text-anchor="middle">0014h</text>
    <text x="450" y="470" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="470" class="mono" text-anchor="middle">0</text>
    <text x="605" y="470" class="mono" text-anchor="middle">1</text>
    <text x="700" y="470" class="mono" text-anchor="middle">—</text>
    <text x="830" y="470" class="mono" text-anchor="middle">6</text>
  </g>

  <g data-key="tot">
    <rect x="640" y="500" width="260" height="40" rx="8" class="bg"/>
    <text x="770" y="525" class="lbl" text-anchor="middle">барлығы 105 такт</text>
  </g>

  <rect x="40" y="70" width="860" height="34" class="hdr"/>
  <text x="85"  y="92" class="hd" text-anchor="middle">IP</text>
  <text x="215" y="92" class="hd" text-anchor="middle">нұсқау</text>
  <text x="350" y="92" class="hd" text-anchor="middle">AX</text>
  <text x="450" y="92" class="hd" text-anchor="middle">BX</text>
  <text x="535" y="92" class="hd" text-anchor="middle">ZF</text>
  <text x="605" y="92" class="hd" text-anchor="middle">SF</text>
  <text x="700" y="92" class="hd" text-anchor="middle">кейінгі IP</text>
  <text x="830" y="92" class="hd" text-anchor="middle">такт</text>
  <line x1="40" y1="152" x2="900" y2="152" class="grid"/>
  <line x1="40" y1="200" x2="900" y2="200" class="grid"/>
  <line x1="40" y1="248" x2="900" y2="248" class="grid"/>
  <line x1="40" y1="296" x2="900" y2="296" class="grid"/>
  <line x1="40" y1="344" x2="900" y2="344" class="grid"/>
  <line x1="40" y1="392" x2="900" y2="392" class="grid"/>
  <line x1="40" y1="440" x2="900" y2="440" class="grid"/>
  <line x1="130" y1="70" x2="130" y2="488" class="grid"/>
  <line x1="300" y1="70" x2="300" y2="488" class="grid"/>
  <line x1="400" y1="70" x2="400" y2="488" class="grid"/>
  <line x1="500" y1="70" x2="500" y2="488" class="grid"/>
  <line x1="570" y1="70" x2="570" y2="488" class="grid"/>
  <line x1="640" y1="70" x2="640" y2="488" class="grid"/>
  <line x1="760" y1="70" x2="760" y2="488" class="grid"/>
  <rect x="40" y="70" width="860" height="418" class="out"/>

  <rect x="40" y="560" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="591" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="591" class="pt">AX = 000Ah = 10; флагтар өзгерген жоқ: mov оларға тимейді</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="591" class="pt">BX = 0005h = 5; a мен b айнымалылары екі регистрге бөлінді</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="591" class="pt">AX = 10 + 5 = 15 = 000Fh; нәтиже бірінші операндтың үстіне түсті</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="591" class="pt">15 − 20 = −5 → ZF = 0, SF = 1; AX-тің өзі өзгерген жоқ</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="591" class="pt">SF = 1 → «кіші немесе тең» шарты ақиқат → IP = 100Bh + 2 + 3 = 1010h</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="591" class="pt">100Dh өткізілді: if (c &gt; 20) жалған болды, өйткені c = 15</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="591" class="pt">AX = 15 + 5 = 20 = 0014h</text></g>
  <g data-key="n8" data-only="1"><text x="180" y="591" class="pt">16 + 16 + 11 + 16 + 24 + 16 + 6 = 105 такт, бағдарламаның жауабы AX = 20</text></g>

  <text x="40" y="638" class="legend">жасыл: қорытынды жауап · қызыл: орындалмаған нұсқау</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r1 n1" data-focus="r1">
      <div class="step-kicker">1-қадам · 1-нұсқау</div>
      <h4>mov ax, 10: оны тактілеп талдап қойғанбыз</h4>
      <p><code>AX</code>-те <code>000Ah</code> тұрады. Флагтар бұрынғы күйінде қалады: көшіру командалары оларға тимейді. Бұл керек, өйткені кейде салыстыру мен шартты өтудің арасында бірнеше <code>mov</code> тұрады.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 n2" data-focus="r2">
      <div class="step-kicker">2-қадам · 2-нұсқау</div>
      <h4>Екінші меншіктеу, екінші регистр</h4>
      <p>Опкод басқа (<code>B8</code> орнына <code>BB</code>), өйткені қабылдаушы енді <code>BX</code>. Қалғанының бәрі бірдей: үш байт, шинаның үш циклі, 16 такт.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 n3" data-focus="r3">
      <div class="step-kicker">3-қадам · 3-нұсқау</div>
      <h4>Алғашқы нағыз есептеу</h4>
      <p><code>add ax, bx</code> екі санды да ALU-ға жібереді де, қосындыны қайтадан <code>AX</code>-ке салады: <code>000Fh</code>, яғни 15. Нұсқау екі-ақ байт алады: операндтар мұнда регистрлер, олардың нөмірлері опкодпен бірге бір байтқа сыяды. Сондықтан 16 емес, 11 такт кетеді.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 n4" data-focus="r4">
      <div class="step-kicker">4-қадам · 4-нұсқау</div>
      <h4>Салыстыру тек флагтарды өзгертеді</h4>
      <p><code>cmp</code> сол азайтуды орындайды, бірақ нәтижесі тасталады. 15 − 20 = −5, демек <code>ZF = 0</code> (тең емес) және <code>SF = 1</code> (теріс). <code>AX</code> бұрынғыдай <code>000Fh</code>.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 n5" data-focus="r5">
      <div class="step-kicker">5-қадам · 5-нұсқау</div>
      <h4>Өту орындалады, IP алға секіреді</h4>
      <p><code>SF = 1</code>, демек «кіші немесе тең» ақиқат, демек секіреміз. Нұсқаудың байттары <code>7E 03</code>, мұндағы <code>03</code> <em>келесі нұсқауға қатысты</em> ығысу: <code>100Dh + 3 = 1010h</code>.</p>
      <p>Өту қымбат тұрады: кәдімгі көшірудің 16 тактісіне қарсы 24 такт. Процессор дайындай бастағанын тастап, жаңа адрестен бастауға мәжбүр.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 skip n6" data-focus="skip">
      <div class="step-kicker">6-қадам · болмай қалған нәрсе</div>
      <h4>Ешқашан орындалмайтын үш байт</h4>
      <p><code>if (c &gt; 20)</code> шарты жалған болды: <code>c</code> мәні 15-ке тең. <code>mov ax, 100</code> нұсқауы жадтың <code>100Dh</code> адресінде жатыр, оның <code>B8 64 00</code> байттары орын алады, бірақ <code>IP</code> олардан секіріп өтті, процессор оларды тіпті оқымайды.</p>
      <p>Бағдарламада бұл нұсқау бар, бірақ процессор оны орындамайды. Жадта осы іске қосуда керек болмайтын тармақтарымен қоса бүкіл код жатады.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 skip r7 n7" data-focus="r7">
      <div class="step-kicker">7-қадам · 6-нұсқау</div>
      <h4>Дәл L1 белгісіне түстік</h4>
      <p><code>1010h</code> адресіндегі <code>add ax, 5</code> дегеніміз <code>L1</code>-дің өзі. <code>AX</code> енді <code>0014h</code>, яғни 20 болады.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 skip r7 r8 tot n8" data-focus="r8 tot">
      <div class="step-kicker">8-қадам · нәтиже</div>
      <h4>AX = 20, оған 105 такт кетті</h4>
      <p><code>hlt</code> процессорды тоқтатады. Бағдарламаның жауабы <code>AX</code>-те тұр: <code>0014h</code> = 20. Бастапқы кодпен салыстырайық: <code>c = 10 + 5 = 15</code>, шарт жалған, <code>c = 15 + 5 = 20</code>. Сәйкес келді.</p>
      <p>Орындалған жеті нұсқау 105 такт алды. Бұл қанша секунд екенін келесі бөлімде есептейміз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Өту ығысуы неге келесі нұсқаудан есептеледі.</strong> <code>7E 03</code> байттарындағы үш саны «<code>IP</code>-ге 3-ті қос» дегенді білдіреді. Бірақ орындалу сәтінде <code>IP</code> <code>100Dh</code> адресін көрсетіп тұрады: процессор оны нұсқауды алған бойда арттырған. Сондықтан <code>100Dh + 3 = 1010h</code>. Мұндай адрестеуді салыстырмалы деп атайды, соның арқасында кодты ішінде ештеңені өзгертпей, жадтың кез келген адресіне жүктеуге болады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> бағдарламаның орындалуы кестенің сегіз жолына сыяды, байттар мен декодтау ережелерін ғана білсеңіз, әр жолын қолмен шығаруға болады.
</div>

---

## 7-бөлім. Бұл қанша такт және қанша наносекунд

<p>
  Біз 105 такт санадық. Оларды уақытқа айналдыру үшін такт жиілігі керек. Intel 8086-да ол 5 МГц, яғни секундына бес миллион такт болған, сонда бір тактінің ұзақтығы:
</p>

<div class="math-display" data-tex="t_{\text{такт}} = \frac{1}{f} = \frac{1}{5 \cdot 10^{6}\ \text{Гц}} = 200\ \text{нс}"></div>

<p>
  Бір тактіде процессор дәл бір қарапайым әрекет жасап үлгереді: адресті шығару, байтты ішкі шинамен беру, регистрді жаңарту, ALU-дағы операцияның бір бөлігін орындау. Сондықтан такт саны қарапайым әрекеттер санына тең, ал уақыт такт санын бір тактінің ұзақтығына көбейткенге тең.
</p>

<p>
  Әр нұсқауды орындауға кететін такт саны нақты процессордың тайминг кестелерінен алынады: олар 8086 үшін де, оның ұрпақтары үшін де жарияланған. Алу құны (байтына 4 такт) мен орындау құнын қосамыз:
</p>

<div class="stage" id="stageTicks" tabindex="0">
  <div class="stage-figure">
<svg id="tk" viewBox="0 0 960 642" role="img" aria-label="Нұсқаулар құнының тактілердегі диаграммасы: әр нұсқаудың көк бөлігі жадтан алуды, сары бөлігі орындауды көрсетеді">
  <style>
    #tk { font-family: Helvetica, Arial, sans-serif; }
    #tk .bf  { fill: #CFE0F2; stroke: #3576C0; stroke-width: 1.3; }
    #tk .be  { fill: #FBEFC0; stroke: #C29E08; stroke-width: 1.3; }
    #tk .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #tk .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.8; }
    #tk .ring{ fill: none; stroke: #5E5850; stroke-width: 2; stroke-dasharray: 5 4; }
    #tk .grid{ stroke: #E8E5DC; stroke-width: 1; stroke-dasharray: 3 4; }
    #tk .mono{ font-size: 13px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #tk .num { font-size: 13px; fill: #111111; font-weight: 700; }
    #tk .cap { font-size: 13px; fill: #5E5850; }
    #tk .lbl { font-size: 15px; fill: #111111; }
    #tk .inb { font-size: 13px; fill: #111111; }
    #tk .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #tk .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #tk .pt  { font-size: 15px; fill: #111111; }
    #tk .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">ӘР НҰСҚАУДЫҢ ТАКТІЛЕРДЕГІ ҚҰНЫ</text>
  <text x="900" y="60" class="cap" text-anchor="end">такт</text>
  <line x1="200" y1="84" x2="200" y2="402" class="grid"/>
  <line x1="340" y1="84" x2="340" y2="402" class="grid"/>
  <line x1="480" y1="84" x2="480" y2="402" class="grid"/>
  <line x1="620" y1="84" x2="620" y2="402" class="grid"/>
  <line x1="760" y1="84" x2="760" y2="402" class="grid"/>
  <line x1="900" y1="84" x2="900" y2="402" class="grid"/>
  <text x="200" y="76" class="cap" text-anchor="middle">0</text>
  <text x="340" y="76" class="cap" text-anchor="middle">5</text>
  <text x="480" y="76" class="cap" text-anchor="middle">10</text>
  <text x="620" y="76" class="cap" text-anchor="middle">15</text>
  <text x="760" y="76" class="cap" text-anchor="middle">20</text>
  <text x="900" y="76" class="cap" text-anchor="middle">25</text>

  <g data-key="bars">
    <text x="190" y="111" class="mono" text-anchor="end">mov ax, 10</text>
    <rect x="200" y="90" width="336" height="32" class="bf"/>
    <rect x="536" y="90" width="112" height="32" class="be"/>
    <text x="658" y="111" class="num">16</text>
    <text x="190" y="157" class="mono" text-anchor="end">mov bx, 5</text>
    <rect x="200" y="136" width="336" height="32" class="bf"/>
    <rect x="536" y="136" width="112" height="32" class="be"/>
    <text x="658" y="157" class="num">16</text>
    <text x="190" y="203" class="mono" text-anchor="end">add ax, bx</text>
    <rect x="200" y="182" width="224" height="32" class="bf"/>
    <rect x="424" y="182" width="84" height="32" class="be"/>
    <text x="518" y="203" class="num">11</text>
    <text x="190" y="249" class="mono" text-anchor="end">cmp ax, 20</text>
    <rect x="200" y="228" width="336" height="32" class="bf"/>
    <rect x="536" y="228" width="112" height="32" class="be"/>
    <text x="658" y="249" class="num">16</text>
    <text x="190" y="295" class="mono" text-anchor="end">jle L1</text>
    <rect x="200" y="274" width="224" height="32" class="bf"/>
    <rect x="424" y="274" width="448" height="32" class="be"/>
    <text x="882" y="295" class="num">24</text>
    <text x="190" y="341" class="mono" text-anchor="end">add ax, 5</text>
    <rect x="200" y="320" width="336" height="32" class="bf"/>
    <rect x="536" y="320" width="112" height="32" class="be"/>
    <text x="658" y="341" class="num">16</text>
    <text x="190" y="387" class="mono" text-anchor="end">hlt</text>
    <rect x="200" y="366" width="112" height="32" class="bf"/>
    <rect x="312" y="366" width="56" height="32" class="be"/>
    <text x="378" y="387" class="num">6</text>
  </g>

  <g data-key="first" data-only="1">
    <rect x="197" y="87" width="454" height="38" rx="4" class="ring"/>
  </g>
  <g data-key="sml" data-only="1">
    <rect x="197" y="179" width="314" height="38" rx="4" class="ring"/>
  </g>
  <g data-key="jmp" data-only="1">
    <rect x="197" y="271" width="678" height="38" rx="4" class="ring"/>
  </g>

  <g data-key="tot">
    <rect x="200" y="430" width="360" height="42" rx="8" class="by"/>
    <text x="380" y="456" class="lbl" text-anchor="middle">бүкіл бағдарламаға 105 такт</text>
  </g>

  <g data-key="time">
    <rect x="580" y="430" width="320" height="42" rx="8" class="bg"/>
    <text x="740" y="456" class="lbl" text-anchor="middle">105 × 200 нс = 21 мкс</text>
  </g>

  <g data-key="share">
    <text x="200" y="492" class="cap">осы 105 такт қайда кетті</text>
    <rect x="200" y="500" width="453" height="32" class="bf"/>
    <rect x="653" y="500" width="247" height="32" class="be"/>
    <text x="426" y="521" class="inb" text-anchor="middle">жадты күту · 68 такт</text>
    <text x="776" y="521" class="inb" text-anchor="middle">жұмыс · 37</text>
  </g>

  <rect x="40" y="550" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="581" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="581" class="pt">жолақ ұзындығы = 4 × (байт саны) + орындау тактілері</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="581" class="pt">mov ax, 10: 4 × 3 + 4 = 16 такт = 5 МГц жиілікте 3,2 мкс</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="581" class="pt">add ax, bx: 4 × 2 + 3 = 11 такт, оқу да, орындау да арзанырақ</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="581" class="pt">jle: 4 × 2 + 16 = 24 такт; өтудің өзі 16 такт</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="581" class="pt">16 + 16 + 11 + 16 + 24 + 16 + 6 = 105 такт</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="581" class="pt">105 × 200 нс = 21 000 нс = 21 мкс; бір секундқа 47 мың осындай бағдарлама сыяды</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="581" class="pt">105 тактінің 68-і (65%) жадтан байт күтуге кетеді</text></g>

  <text x="40" y="628" class="legend">көк: байттарды жадтан алу · сары: орындаудың өзі</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="bars n1" data-focus="bars">
      <div class="step-kicker">1-қадам · қалай оқу керек</div>
      <h4>Әр жолақ екі бөліктен тұрады</h4>
      <p>Көк бөлік нұсқаудың байттарын жадтан алуға қанша такт кеткенін көрсетеді: байтына төрт такт. Сары бөлік 8086-ның тайминг кестесі бойынша орындаудың өзі қанша алғанын көрсетеді.
      Бүкіл жолақтың ұзындығы нұсқаудың бағасына тең.</p>
    </div>
    <div class="step-panel" data-on="bars first n2" data-focus="first">
      <div class="step-kicker">2-қадам · негізгі баға</div>
      <h4>Санды регистрге көшіруге он алты такт</h4>
      <p>Үш байтты алу он екі такт береді, орындау тағы төрт такт. 5 МГц жиілікте бұл <code>16 × 200 нс = 3,2 мкс</code>. Бағдарламадағы үш <code>mov</code> нұсқауының бағасы бірдей: ұзындығы да, жұмысы да бірдей.</p>
    </div>
    <div class="step-panel" data-on="bars sml n3" data-focus="sml">
      <div class="step-kicker">3-қадам · қысқа нұсқау</div>
      <h4>Ұзындықты үнемдеу жұмысты үнемдеуден маңыздырақ</h4>
      <p><code>add ax, bx</code> үш емес, екі байт алады және төрт емес, үш тактіде орындалады. Барлығы 11 такт. Ұтыстың көп бөлігін ALU-ның жылдамырақ жұмысы емес, бір байт аз оқу берді.</p>
    </div>
    <div class="step-panel" data-on="bars jmp n4" data-focus="jmp">
      <div class="step-kicker">4-қадам · қымбат нұсқау</div>
      <h4>Өту: бағдарламадағы ең қымбат нұсқау</h4>
      <p>Екі-ақ байт, ал 24 такт кетеді. Оның он алтысын өтудің өзі алады: процессор <code>IP</code>-ні қайта есептеп, реттегі келесі адрес үшін дайындап үлгергенінің бәрін тастауы керек.</p>
      <p>Тармақталу бүгін де қымбат, бірақ себебі басқа: қазір бірер байтты емес, конвейердің жартысын тастауға тура келеді.</p>
    </div>
    <div class="step-panel" data-on="bars tot n5" data-focus="tot">
      <div class="step-kicker">5-қадам · қосынды</div>
      <h4>Бүкіл бағдарлама 105 такт тұрады</h4>
      <p>Орындалған нұсқау жетеу. Өткізілген <code>mov ax, 100</code> тегін: оның байттары оқылған жоқ, өйткені <code>IP</code> олардан секіріп өтті.</p>
    </div>
    <div class="step-panel" data-on="bars tot time n6" data-focus="time">
      <div class="step-kicker">6-қадам · уақытпен</div>
      <h4>Жиырма бір микросекунд</h4>
      <p><code>105 × 200 нс = 21 мкс</code>. 8086 процессоры бір секундта мұндай бағдарламаны шамамен 47 мың рет орындап үлгерер еді. Конвейері бар қазіргі 4 ГГц ядро осындай жеті нұсқауды бірнеше наносекундта орындайды, айырмашылық шамамен он мың есе.</p>
    </div>
    <div class="step-panel" data-on="bars tot time share n7" data-focus="share">
      <div class="step-kicker">7-қадам · басты қорытынды</div>
      <h4>Процессор уақыттың үштен екісінде жадты күтеді</h4>
      <p>Көк бөліктерді қосыңыз: 12 + 12 + 8 + 12 + 8 + 12 + 4 = 68 такт. Сары бөліктер 37 береді. Яғни уақыттың 65%-ында процессор есептемейді, сегіз биттік шинамен байттардың келуін күтеді.</p>
      <p>Кең шиналар, кэштер, алдын ала алу кезегі және конвейер осы күту тактілерін азайту үшін пайда болды. Бәрі бір мәселені әр тәсілмен шешеді: көк бөлікті қысқартады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>Модель туралы ескерту.</strong> Біз бастапқы параграфтағыдай «алдымен алу, содан кейін орындау» деген жеңілдетілген схемамен есептедік. Нағыз 8086 сәл күрделірек болған: оның 6 байттық алдын ала алу кезегі болды, орындау блогы ағымдағы нұсқаумен жұмыс істеп жатқанда, шина блогы келесі нұсқауларды оқи берді. Сондықтан ол бұл бағдарламаға 105 тактіден аз жұмсар еді: алудың бір бөлігі орындаумен қатар жүрді. Біздің модель <em>жоғарғы шек</em> ретінде және қатынасты көру тәсілі ретінде дұрыс, бірақ дәл уақыт өлшемі емес.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> бағдарламамыздың жұмыс уақытын бірінші кезекте есептеулердің күрделілігі емес, жадқа қатынау саны анықтайды, сондықтан архитектура әрі қарай арифметиканың емес, жадтың айналасында дамыды.
</div>

---

## 8-бөлім. Елу жылда не өзгерді

<p>
  <code>Fetch → Decode → Execute → Store</code> циклі жоғалған жоқ: қазіргі ядро дәл соны істейді. Оның айналасындағының бәрі өзгерді, әр өзгеріс дерлік диаграмманың сол көк бөлігін, жадты күтуге кеткен 65% уақытты қысқартады.
</p>

### Кеңейтуге болатынның бәрін кеңейту

<p>
  Регистрлер 64 битке дейін өсті, сегіздің орнына он алты болды, адрестік кеңістік <code>2<sup>64</sup></code> көлеміне жетті. Бірақ біздің мысал үшін басқасы маңыздырақ: деректер шинасы да 64 биттік болды. 8086 <code>B8 0A 00</code> нұсқауын төрт тактілік үш циклмен тасыса, қазіргі процессор бір қатынауда сегіз байт алады, яғни бүкіл бағдарламамызды жиырма емес, үш сұраумен алады. Ортақ жүйелік шина да енді жоқ: әр түйіннің өз арнасы бар, олар бір-біріне кедергі жасамайды.
</p>

### Конвейер

<p>
  Екінші тәсіл: нұсқаудың аяқталуын күтпеу. Бірінші нұсқау декодталып жатқанда, екіншісін алуға болады: <code>F</code>, <code>D</code>, <code>E</code>, <code>S</code> сатыларын кристалдың әртүрлі блоктары орындайды, олардың үшеуін бос ұстаудың қажеті жоқ.
</p>

<div class="stage" id="stageMod" tabindex="0">
  <div class="stage-figure">
<svg id="md" viewBox="0 0 960 644" role="img" aria-label="Тізбектей орындау мен конвейерді салыстыру: сол жеті нұсқау тізбектей 28 такт, конвейерде 10 такт алады">
  <style>
    #md { font-family: Helvetica, Arial, sans-serif; }
    #md .sF { fill: #CFE0F2; stroke: #3576C0; stroke-width: 1; }
    #md .sD { fill: #EDF4FB; stroke: #3576C0; stroke-width: 1; }
    #md .sE { fill: #FBEFC0; stroke: #C29E08; stroke-width: 1; }
    #md .sS { fill: #E4F5D6; stroke: #73B222; stroke-width: 1; }
    #md .stg { font-size: 12px; fill: #111111; }
    #md .mono{ font-size: 12px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #md .grid{ stroke: #E8E5DC; stroke-width: 1; stroke-dasharray: 3 4; }
    #md .cap { font-size: 13px; fill: #5E5850; }
    #md .hd  { font-size: 14px; fill: #111111; font-weight: 700; }
    #md .num { font-size: 14px; fill: #111111; font-weight: 700; }
    #md .red { font-size: 12px; fill: #C30B0A; }
    #md .grn { font-size: 12px; fill: #5A8C1C; }
    #md .ringr { fill: none; stroke: #C30B0A; stroke-width: 2.2; }
    #md .ringg { fill: none; stroke: #73B222; stroke-width: 2.2; }
    #md .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #md .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #md .pt  { font-size: 15px; fill: #111111; }
    #md .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">СОЛ ЖЕТІ НҰСҚАУ, ОРЫНДАУДЫҢ ЕКІ ТӘСІЛІ</text>
  <line x1="200" y1="72" x2="200" y2="508" class="grid"/>
  <line x1="300" y1="72" x2="300" y2="508" class="grid"/>
  <line x1="400" y1="72" x2="400" y2="508" class="grid"/>
  <line x1="500" y1="72" x2="500" y2="508" class="grid"/>
  <line x1="600" y1="72" x2="600" y2="508" class="grid"/>
  <line x1="700" y1="72" x2="700" y2="508" class="grid"/>
  <line x1="800" y1="72" x2="800" y2="508" class="grid"/>
  <line x1="900" y1="72" x2="900" y2="508" class="grid"/>
  <text x="200" y="64" class="cap" text-anchor="middle">0</text>
  <text x="300" y="64" class="cap" text-anchor="middle">4</text>
  <text x="400" y="64" class="cap" text-anchor="middle">8</text>
  <text x="500" y="64" class="cap" text-anchor="middle">12</text>
  <text x="600" y="64" class="cap" text-anchor="middle">16</text>
  <text x="700" y="64" class="cap" text-anchor="middle">20</text>
  <text x="800" y="64" class="cap" text-anchor="middle">24</text>
  <text x="900" y="64" class="cap" text-anchor="middle">28</text>
  <text x="40" y="64" class="hd">тактілер →</text>

  <g data-key="seq">
    <text x="190" y="100" class="mono" text-anchor="end">mov ax, 10</text>
    <rect x="200" y="84" width="25" height="22" class="sF"/>
    <text x="212" y="100" class="stg" text-anchor="middle">F</text>
    <rect x="225" y="84" width="25" height="22" class="sD"/>
    <text x="237" y="100" class="stg" text-anchor="middle">D</text>
    <rect x="250" y="84" width="25" height="22" class="sE"/>
    <text x="262" y="100" class="stg" text-anchor="middle">E</text>
    <rect x="275" y="84" width="25" height="22" class="sS"/>
    <text x="287" y="100" class="stg" text-anchor="middle">S</text>
    <text x="190" y="126" class="mono" text-anchor="end">mov bx, 5</text>
    <rect x="300" y="110" width="25" height="22" class="sF"/>
    <text x="312" y="126" class="stg" text-anchor="middle">F</text>
    <rect x="325" y="110" width="25" height="22" class="sD"/>
    <text x="337" y="126" class="stg" text-anchor="middle">D</text>
    <rect x="350" y="110" width="25" height="22" class="sE"/>
    <text x="362" y="126" class="stg" text-anchor="middle">E</text>
    <rect x="375" y="110" width="25" height="22" class="sS"/>
    <text x="387" y="126" class="stg" text-anchor="middle">S</text>
    <text x="190" y="152" class="mono" text-anchor="end">add ax, bx</text>
    <rect x="400" y="136" width="25" height="22" class="sF"/>
    <text x="412" y="152" class="stg" text-anchor="middle">F</text>
    <rect x="425" y="136" width="25" height="22" class="sD"/>
    <text x="437" y="152" class="stg" text-anchor="middle">D</text>
    <rect x="450" y="136" width="25" height="22" class="sE"/>
    <text x="462" y="152" class="stg" text-anchor="middle">E</text>
    <rect x="475" y="136" width="25" height="22" class="sS"/>
    <text x="487" y="152" class="stg" text-anchor="middle">S</text>
    <text x="190" y="178" class="mono" text-anchor="end">cmp ax, 20</text>
    <rect x="500" y="162" width="25" height="22" class="sF"/>
    <text x="512" y="178" class="stg" text-anchor="middle">F</text>
    <rect x="525" y="162" width="25" height="22" class="sD"/>
    <text x="537" y="178" class="stg" text-anchor="middle">D</text>
    <rect x="550" y="162" width="25" height="22" class="sE"/>
    <text x="562" y="178" class="stg" text-anchor="middle">E</text>
    <rect x="575" y="162" width="25" height="22" class="sS"/>
    <text x="587" y="178" class="stg" text-anchor="middle">S</text>
    <text x="190" y="204" class="mono" text-anchor="end">jle L1</text>
    <rect x="600" y="188" width="25" height="22" class="sF"/>
    <text x="612" y="204" class="stg" text-anchor="middle">F</text>
    <rect x="625" y="188" width="25" height="22" class="sD"/>
    <text x="637" y="204" class="stg" text-anchor="middle">D</text>
    <rect x="650" y="188" width="25" height="22" class="sE"/>
    <text x="662" y="204" class="stg" text-anchor="middle">E</text>
    <rect x="675" y="188" width="25" height="22" class="sS"/>
    <text x="687" y="204" class="stg" text-anchor="middle">S</text>
    <text x="190" y="230" class="mono" text-anchor="end">add ax, 5</text>
    <rect x="700" y="214" width="25" height="22" class="sF"/>
    <text x="712" y="230" class="stg" text-anchor="middle">F</text>
    <rect x="725" y="214" width="25" height="22" class="sD"/>
    <text x="737" y="230" class="stg" text-anchor="middle">D</text>
    <rect x="750" y="214" width="25" height="22" class="sE"/>
    <text x="762" y="230" class="stg" text-anchor="middle">E</text>
    <rect x="775" y="214" width="25" height="22" class="sS"/>
    <text x="787" y="230" class="stg" text-anchor="middle">S</text>
    <text x="190" y="256" class="mono" text-anchor="end">hlt</text>
    <rect x="800" y="240" width="25" height="22" class="sF"/>
    <text x="812" y="256" class="stg" text-anchor="middle">F</text>
    <rect x="825" y="240" width="25" height="22" class="sD"/>
    <text x="837" y="256" class="stg" text-anchor="middle">D</text>
    <rect x="850" y="240" width="25" height="22" class="sE"/>
    <text x="862" y="256" class="stg" text-anchor="middle">E</text>
    <rect x="875" y="240" width="25" height="22" class="sS"/>
    <text x="887" y="256" class="stg" text-anchor="middle">S</text>
    <text x="900" y="282" class="num" text-anchor="end">28 такт</text>
  </g>

  <g data-key="pipe">
    <text x="40" y="322" class="cap">конвейерде әртүрлі нұсқаулардың сатылары бір мезетте жұмыс істейді</text>
    <text x="190" y="346" class="mono" text-anchor="end">mov ax, 10</text>
    <rect x="200" y="330" width="25" height="22" class="sF"/>
    <text x="212" y="346" class="stg" text-anchor="middle">F</text>
    <rect x="225" y="330" width="25" height="22" class="sD"/>
    <text x="237" y="346" class="stg" text-anchor="middle">D</text>
    <rect x="250" y="330" width="25" height="22" class="sE"/>
    <text x="262" y="346" class="stg" text-anchor="middle">E</text>
    <rect x="275" y="330" width="25" height="22" class="sS"/>
    <text x="287" y="346" class="stg" text-anchor="middle">S</text>
    <text x="190" y="372" class="mono" text-anchor="end">mov bx, 5</text>
    <rect x="225" y="356" width="25" height="22" class="sF"/>
    <text x="237" y="372" class="stg" text-anchor="middle">F</text>
    <rect x="250" y="356" width="25" height="22" class="sD"/>
    <text x="262" y="372" class="stg" text-anchor="middle">D</text>
    <rect x="275" y="356" width="25" height="22" class="sE"/>
    <text x="287" y="372" class="stg" text-anchor="middle">E</text>
    <rect x="300" y="356" width="25" height="22" class="sS"/>
    <text x="312" y="372" class="stg" text-anchor="middle">S</text>
    <text x="190" y="398" class="mono" text-anchor="end">add ax, bx</text>
    <rect x="250" y="382" width="25" height="22" class="sF"/>
    <text x="262" y="398" class="stg" text-anchor="middle">F</text>
    <rect x="275" y="382" width="25" height="22" class="sD"/>
    <text x="287" y="398" class="stg" text-anchor="middle">D</text>
    <rect x="300" y="382" width="25" height="22" class="sE"/>
    <text x="312" y="398" class="stg" text-anchor="middle">E</text>
    <rect x="325" y="382" width="25" height="22" class="sS"/>
    <text x="337" y="398" class="stg" text-anchor="middle">S</text>
    <text x="190" y="424" class="mono" text-anchor="end">cmp ax, 20</text>
    <rect x="275" y="408" width="25" height="22" class="sF"/>
    <text x="287" y="424" class="stg" text-anchor="middle">F</text>
    <rect x="300" y="408" width="25" height="22" class="sD"/>
    <text x="312" y="424" class="stg" text-anchor="middle">D</text>
    <rect x="325" y="408" width="25" height="22" class="sE"/>
    <text x="337" y="424" class="stg" text-anchor="middle">E</text>
    <rect x="350" y="408" width="25" height="22" class="sS"/>
    <text x="362" y="424" class="stg" text-anchor="middle">S</text>
    <text x="190" y="450" class="mono" text-anchor="end">jle L1</text>
    <rect x="300" y="434" width="25" height="22" class="sF"/>
    <text x="312" y="450" class="stg" text-anchor="middle">F</text>
    <rect x="325" y="434" width="25" height="22" class="sD"/>
    <text x="337" y="450" class="stg" text-anchor="middle">D</text>
    <rect x="350" y="434" width="25" height="22" class="sE"/>
    <text x="362" y="450" class="stg" text-anchor="middle">E</text>
    <rect x="375" y="434" width="25" height="22" class="sS"/>
    <text x="387" y="450" class="stg" text-anchor="middle">S</text>
    <text x="190" y="476" class="mono" text-anchor="end">add ax, 5</text>
    <rect x="325" y="460" width="25" height="22" class="sF"/>
    <text x="337" y="476" class="stg" text-anchor="middle">F</text>
    <rect x="350" y="460" width="25" height="22" class="sD"/>
    <text x="362" y="476" class="stg" text-anchor="middle">D</text>
    <rect x="375" y="460" width="25" height="22" class="sE"/>
    <text x="387" y="476" class="stg" text-anchor="middle">E</text>
    <rect x="400" y="460" width="25" height="22" class="sS"/>
    <text x="412" y="476" class="stg" text-anchor="middle">S</text>
    <text x="190" y="502" class="mono" text-anchor="end">hlt</text>
    <rect x="350" y="486" width="25" height="22" class="sF"/>
    <text x="362" y="502" class="stg" text-anchor="middle">F</text>
    <rect x="375" y="486" width="25" height="22" class="sD"/>
    <text x="387" y="502" class="stg" text-anchor="middle">D</text>
    <rect x="400" y="486" width="25" height="22" class="sE"/>
    <text x="412" y="502" class="stg" text-anchor="middle">E</text>
    <rect x="425" y="486" width="25" height="22" class="sS"/>
    <text x="437" y="502" class="stg" text-anchor="middle">S</text>
    <text x="470" y="502" class="num">10 такт</text>
  </g>

  <g data-key="gain" data-only="1">
    <text x="40" y="282" class="cap">2,8 есе жылдам; төрт саты үшін шегі: 4 есе</text>
  </g>

  <g data-key="stall" data-only="1">
    <rect x="298" y="432" width="104" height="26" rx="3" class="ringr"/>
    <text x="412" y="449" class="red">cmp флагтарды есептеп бітпейінше, jle бастай алмайды</text>
  </g>

  <g data-key="pred" data-only="1">
    <rect x="298" y="432" width="104" height="26" rx="3" class="ringg"/>
    <text x="440" y="475" class="grn">болжағыш «секіреміз» деп бәс тігеді де, нәтижені күтпейді</text>
  </g>

  <g data-key="math" data-only="1">
    <text x="600" y="530" class="cap">бос тұру: 100 нұсқауға 150 → 15 такт</text>
  </g>

  <rect x="40" y="552" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="583" class="pl">ОСЫ ҚАДАМДА</text>
  <g data-key="n1" data-only="1"><text x="180" y="583" class="pt">тізбектей: 2-нұсқау 1-нұсқау толық біткеннен кейін ғана басталады</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="583" class="pt">конвейерде 1-нұсқау алу сатысынан шыққанда 2-нұсқау басталады</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="583" class="pt">7 × 4 = 28 тактіге қарсы 4 + 6 = 10; ұтыс 2,8 есе, 4 саты үшін шегі: 4 есе</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="583" class="pt">jle нұсқауы cmp нәтижесіне тәуелді: флагтар дайын болғанша конвейер тұрады</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="583" class="pt">болжағыш тармақталу бағытын болжап, конвейерді алдын ала толтырады</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="583" class="pt">болжағышсыз 15 × 10 = 150 такт бос тұру, онымен 0,75 × 20 = 15 такт</text></g>

  <text x="40" y="630" class="legend">F: алу · D: декодтау · E: орындау · S: нәтижені жазу</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="seq n1" data-focus="seq">
      <div class="step-kicker">1-қадам · бұрын қалай болған</div>
      <h4>Әр нұсқау алдыңғысының толық бітуін күтеді</h4>
      <p>Біздің модельде 8086 осылай жұмыс істеді: қатарынан төрт саты, содан кейін келесі нұсқау. Төрт сатылы жеті нұсқау 28 такт береді, кез келген сәтте процессор блоктарының төрттен үші бос тұрады.</p>
      <p>Көрнекі болу үшін мұнда барлық сатының ұзындығы бірдей, бір такт деп алынған, шын мәнінде алу әлдеқайда қымбат болған.</p>
    </div>
    <div class="step-panel" data-on="seq pipe n2" data-focus="pipe">
      <div class="step-kicker">2-қадам · енді қалай</div>
      <h4>Сатылар төрт емес, бір тактіге ығысады</h4>
      <p>Бірінші нұсқау алу сатысынан шыққан бойда алу блогы босап, екіншісіне кіріседі. Төрт тактіден кейін конвейер толады: онда әртүрлі сатыда бір мезетте төрт нұсқау болады.</p>
      <p>Бұдан жеке нұсқау жылдамдаған жоқ, нұсқаулар <em>ағыны</em> жылдамдады.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain n3" data-focus="gain">
      <div class="step-kicker">3-қадам · ұтыс</div>
      <h4>28 тактіге қарсы 10 такт</h4>
      <p>Тізбектей орындауға <code>N × S</code> такт, конвейерде <code>S + (N − 1)</code> такт керек. Жеті нұсқауда бұл 28-ге қарсы 10, яғни 2,8 есе жылдам; ұзын бағдарламада ұтыс сатылар санына жақындайды.</p>
      <p>Сондықтан конвейерлерді ұзарта берген: Pentium 4-те жиырмадан астам саты болған.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain stall n4" data-focus="stall">
      <div class="step-kicker">4-қадам · не бұзылады</div>
      <h4>Тармақталу конвейерді үзеді</h4>
      <p>Бесінші нұсқауымыз <code>jle L1</code>. Секіру-секірмеуді шешу үшін <code>cmp ax, 20</code> қалдыратын флагтар керек, ал ол орындау сатысына әлі жеткен жоқ. Конвейер тоқтап қалады.</p>
      <p>Оның үстіне процессор келесі қай нұсқауды алу керегін білмейді: <code>mov ax, 100</code> бе, әлде <code>add ax, 5</code> пе. Кез келген болжам қате болып шығуы мүмкін, ондайда конвейерге кіріп үлгергеннің бәрін тастауға тура келеді.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain pred n5" data-focus="pred">
      <div class="step-kicker">5-қадам · шешім</div>
      <h4>Тармақталу болжағышы болжайды және күтпейді</h4>
      <p>Бос тұрудың орнына процессор бәс тігеді: осы өтудің тарихына қарап, болжанған тармақ бойынша конвейерді толтыра береді. Дұрыс болжаса, бос тұру мүлде болған жоқ. Қателессе, конвейер тазаланады, оның айыбы 15–20 такт.</p>
      <p>Қазіргі ядроларда болжау дәлдігі 95%-дан асады, ал болжауға оңай циклдерде 99%-ға жетеді.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain pred math n6" data-focus="math">
      <div class="step-kicker">6-қадам · бәстің арифметикасы</div>
      <h4>Қателері бола тұра бәс неге тиімді</h4>
      <p>Кодтағы нұсқаулардың шамамен 15%-ы тармақталу. Болжағыш болмаса, әрқайсысы он шақты такт күтеді: 100 нұсқауға <code>15 × 10 = 150</code> такт бос тұру шығады.</p>
      <p>Дәлдігі 95% болжағышпен <code>15 × 0,05 = 0,75</code> нұсқау қате болжанады, әрқайсысының айыбы 20 такт: <code>0,75 × 20 = 15</code> такт. Қате күтуден екі есе қымбат болса да, бос тұру он есе қысқарды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### Кэштер: регистрлер мен жад арасындағы үш деңгей

<p>
  Такт жиілігі жад жылдамдығынан әлдеқайда тез өсті. Бұл алшақтықты жабу үшін кэштер иерархиясы қосылды: кристалдың өзіндегі шағын жылдам буферлер, оларда процессор жақында қатынаған нәрсе қалып отырады. <code>L1</code> деректер кэші мен нұсқаулар кэшіне бөлінген. Бұл таза күйінде гарвардтық архитектура деп аталатын бөлу идеясының өзі.
</p>

<table class="shape-table">
  <tr><th>Деректер қайда жатыр</th><th>Көлемі</th><th>Қатынау бағасы</th><th>Регистрден неше есе ұзақ</th></tr>
  <tr><td>регистрлер</td><td>16 × 8 байт</td><td>1 такт</td><td>1</td></tr>
  <tr><td>L1 (деректер мен нұсқаулар бөлек)</td><td>ядроға 16–128 КБ</td><td>1–3 такт</td><td>3-ке дейін</td></tr>
  <tr><td>L2</td><td>ядроға 256 КБ – 2 МБ</td><td>5–15 такт</td><td>15-ке дейін</td></tr>
  <tr><td>L3 (барлық ядроға ортақ)</td><td>2–64 МБ</td><td>30–60 такт</td><td>60-қа дейін</td></tr>
  <tr><td>жедел жад</td><td>гигабайттар</td><td>200–300 такт</td><td>300-ге дейін</td></tr>
  <tr><td>SSD NVMe</td><td>терабайттар</td><td>шамамен 10<sup>5</sup> такт</td><td>100 000-ға дейін</td></tr>
</table>

<p>
  Соңғы бағанға қараңыз. Кэште табылмай, жедел жадқа бару регистрге үш жүз рет қатынаумен шамалас, яғни біздің бағдарламаны үш рет толық орындағанмен бірдей. Сондықтан қазіргі кодты көбіне операциялар саны бойынша емес, деректердің жадта орналасуы бойынша оңтайландырады.
</p>

### Көбірек ALU және векторлық блоктар

<p>
  8086-да 16 биттік сандарды қоса, азайта, ығыстыра және салыстыра алатын бір ғана арифметикалық-логикалық құрылғы болған; көбейту ондаған қарапайым қадамнан жиналған, ал бөлшек сандар мүлде болмаған. Бүгін ядрода қатар жұмыс істейтін бірнеше ALU, бөлек көбейту және бөлу блоктары, жылжымалы үтірлі сандар блогы және <strong>SIMD</strong> блоктары бар. Соңғылары векторлық құрылғылар: бір нұсқау операцияны бірден сандар жиынымен орындайды. Мысалы, <code>vaddps</code> 32 биттік бөлшек сандардың 16 жұбын бір тактіде қосады, ал кәдімгі ALU-ға ол үшін он алты нұсқау керек болар еді.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кең шиналар, кэштер, конвейер, болжау және векторлық блоктар бір мәселені шешеді: орындау блоктарын байт күтіп бос тұрғызбау.
</div>

---

## 9-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>Регистр атаулары бірінің ішіне бірі салынған.</strong> <code>AL</code>, <code>AH</code>, <code>AX</code>, <code>EAX</code>, <code>RAX</code>: бір ұяшықтың кіріктірілген бөліктерінің бес атауы. x86 үйлесімділігі осы матрёшкаға сүйенеді.</li>

  <li><strong>Разрядтылық пен жад көлемі бір нәрсе емес.</strong> Біріншісі регистрлердің енін анықтайды, екіншісі адрес шинасы сымдарының санына байланысты. 8086-да бұлар 16 және 20.</li>

  <li><strong>Жадқа қатынау төрт тактілік протоколмен жүреді.</strong> Адрес <code>A0…A15</code> сымдарында, басқару шинасында <code>RD = 0</code> және <code>WR = 1</code>, жауап ретінде <code>CE</code> және <code>OE</code>, байт <code>D0…D7</code> сымдарында. Басқару шинасында бір емес, нөл белсенді.</li>

  <li><strong>Нұсқау = опкод + операндтар.</strong> Бірінші байт операцияны да, қабылдаушыны да, бүкіл нұсқаудың ұзындығын да анықтайды. x86 нұсқауларының ұзындығы айнымалы, сондықтан олардың арасындағы шекараны тек декодер біледі.</li>

  <li><strong>Little-endian.</strong> Жадтағы <code>0A 00</code> дегеніміз <code>000Ah</code> = 10 саны, <code>0A00h</code> емес.</li>

  <li><strong>Орындалу ретін IP регистрі анықтайды.</strong> Процессор нұсқауды орындағаннан кейін оның ұзындығын <code>IP</code>-ге қосады; шартты өту оған жай ғана басқа сан жазады, ал өткізілген тармақтың байттары оқылмаған күйі қалады.</li>

  <li><strong>Ассемблерде шарт төңкеріледі.</strong> <code>if (c &gt; 20)</code> енді <code>jle</code> болады, өйткені секіру шарттың денесінен аттап өтеді.</li>

  <li><strong>Нұсқаудың бағасы = алу + орындау.</strong> Байтына төрт такт және команданың кестедегі уақыты. Біздің бағдарламада 105 тактінің 68-і алуға кетті.</li>

  <li><strong>Конвейер жеке нұсқауды емес, ағынды жылдамдатады.</strong> <code>N × S</code> такт <code>S + (N − 1)</code> тактіге айналады, ал тармақталу бұл ұтысты жеп қояды, тармақталу болжағышы сол үшін керек.</li>

  <li><strong>Қазіргі архитектура жадты күтумен күреседі.</strong> Кэштер, кең шиналар, алдын ала алу және конвейер бір сұраққа әртүрлі жауап береді: байттар келгенше процессорды немен айналыстыру керек.</li>
</ol>

<p>
  Мақаладан бір суретті есте сақтасаңыз, ол алтыншы бөлімдегі орындалу кестесі болсын. Жиырма байт, жеті жол, әр жолы орындалған нұсқаудың ұзындығына артып отыратын бір <code>IP</code> санауышы, ал соңында <code>AX</code>-те жиырма саны тұрады. Қалғанының бәрі, үшінші деңгейлі кэштен векторлық нұсқауларға дейін, осы жеті жол жылдамырақ өтуі үшін соның үстіне салынған.
</p>

<p class="tiny">
  Мақаладағы сандар былай алынды: параграфтағы бағдарлама x86-16 машиналық кодына қолмен жиналып, скриптпен тексерілді (өту ығысуы, нұсқаулардың ұзындығы, жадтың байт-байт бейнесі), орындалуы симуляцияланды, флагтар 16 биттік сандарды азайту ережелерімен есептелді. Тактілер алынған әр байтқа 4 тактіден (бастапқы параграфтың моделі) және 8086 үшін кестедегі орындау уақытынан қосылады: MOV r16,imm16: 4, ADD r/m16,r16: 3, CMP AX,imm16: 4, орындалған шартты өту: 16, HLT: 2. Модель жеңілдетілген: нағыз 8086 алдын ала алу кезегі арқылы алу мен орындауды ішінара қатар жүргізген, сондықтан мұнда 105 такт жоғарғы шек болып тұр. Кэштердің сипаттамалары, тармақталу үлесі (15%), болжау дәлдігі (95%-дан жоғары) және қате болжам айыбы (15–20 такт) Хендбуктің бастапқы параграфынан алынған, олар нақты процессор моделінің параметрлері емес, шамамен алынған мәндер.
</p>
