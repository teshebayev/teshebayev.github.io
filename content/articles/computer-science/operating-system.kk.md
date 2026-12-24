<style>

  .term { background: #1B1D26; border: 1px solid #2C2F3C; border-radius: 12px; margin: 22px 0 6px; overflow: hidden; }
  .term-head { background: #252834; color: #C9CEDB; font-size: 12px; letter-spacing: .07em; text-transform: uppercase; padding: 8px 14px; border-bottom: 1px solid #2C2F3C; }
  .term-screen { font-family: "Courier New", Courier, monospace; font-size: 13.5px; line-height: 1.5; color: #DDE3EE; padding: 14px 16px; max-height: 360px; overflow: auto; white-space: pre; }
  .term-screen div { min-height: 1px; }
  .term-screen .cmd { color: #8FD14F; }
  .term-screen .bad { color: #F08B8A; }
  .term-screen .note { color: #9AA3B5; }
  .term-line { display: flex; align-items: center; gap: 8px; padding: 8px 16px; border-top: 1px solid #2C2F3C; background: #20232E; }
  .term-ps { color: #8FD14F; font-family: "Courier New", Courier, monospace; font-size: 14px; }
  .term-in { flex: 1; background: transparent; border: 0; outline: none; color: #FFE9A8; font-family: "Courier New", Courier, monospace; font-size: 14px; caret-color: #FFE9A8; }
  .term-cmds { display: flex; flex-wrap: wrap; gap: 6px; padding: 10px 14px 12px; background: #20232E; border-top: 1px solid #2C2F3C; }
  .term-cmds button { font-family: "Courier New", Courier, monospace; font-size: 12.5px; color: #DDE3EE; background: #2C3040; border: 1px solid #3A3F52; border-radius: 7px; padding: 5px 10px; cursor: pointer; }
  .term-cmds button:hover { background: #3A4056; }
  .term-hint { font-size: 13px; color: #5E5850; margin: 6px 0 26px; }
</style>



<p class="lead">
  Операциялық жүйені көбіне «бағдарламаларды іске қосатын бағдарлама» деп атайды, бірақ одан маңыздысы бар: ол машинадағы процессор жабдыққа тиюге рұқсат беретін жалғыз код. Қалғандарының бәрі тек сұрай алады, әр сұрау бір ғана қақпадан өтеді.
</p>

<p>
  <a href="article.html?slug=computer-architecture">Компьютер құрылысын талдағанда</a> аппараттық деңгей туралы айттық: процессор, жад, жинақтауыш, шина. Енді бір қабат жоғары көтеріліп, осы жабдықтың бәрін кім басқаратынын қараймыз. Пайдаланушының бір әрекетін пернені басқаннан бастап байттар дискіге жазылғанға дейін қадағалаймыз және жол-жөнекей ядроның әр ішкі жүйесіне кіріп шығамыз.
</p>

<p>
  Мақаладағы барлық сан нақты машинада өлшенген: Linux 6.18, x86-64, 2,1 ГГц бір процессор ядросы, 3,9 ГиБ жад. Өлшеу коды қарапайым, әр жерде дәл не өлшенгені айтылады.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Не білу керек</span> <strong>Компьютер неден тұрады</strong>
    <p>Процессор, жедел жад, жинақтауыш және олардың арасында шина бар екенін білсеңіз жеткілікті.</p>
  </div>
  <div class="contract-card">
    <span>Ортақ мысал</span> <strong>notes редакторы файл сақтайды</strong>
    <p>W пернесін бастыңыз, «Сақтау» түймесін бастыңыз, 4200 байт дискіге кетті. Мұның бәрі басқа екі процеспен бірге бір процессор ядросында өтті.</p>
  </div>
  <div class="contract-card">
    <span>Не үйренесіз</span> <strong>Әр қадамға кім жауап береді</strong>
    <p>Бағдарламаның кез келген әрекетіне қызмет ететін ядро ішкі жүйесін атап, онсыз неге болмайтынын түсіндіре аласыз.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>пайдаланушы кеңістігі, деректер</span> <span><i style="background:#C29E08"></i>ядро жұмысы, операция</span> <span><i style="background:#73B222"></i>қолданбаға қайтқан нәтиже</span> <span><i style="background:#C30B0A"></i>тыйым, бас тарту, істен шығу</span> <span><i style="background:#5E5850"></i>жабдық және контекст</span>
</div>


<div class="callout-blue">
  <strong>Мақаламен қалай жұмыс істеу керек:</strong> мұнда интерактивтің екі түрі бар. Көріністер «Келесі» түймесімен ауысады: бүкіл схемаға бірден емес, тек айқын көрінген бөлігіне қараңыз; блоктардың орны өзгермейді, қадамның мағынасы өзгереді. Пернетақтадағы көрсеткілер көрініс фокуста тұрғанда жұмыс істейді. Көріністерден бөлек қара консольдер бар: командаға басуға немесе оны қолмен теруге болады, сонда өлшеулер жасалған дәл сол машинада жазылған нақты шығысты көресіз.
</div>

---

## 1-бөлім. Сіз бен жабдық арасындағы қабат

<p>
  Операциялық жүйе жоқ деп елестетіңіз. Мәтіндік файлды ашқыңыз келеді. Демек, оның байттары дискінің қай жерінде жатқанын өзіңіз табасыз, жинақтауыш контроллерінен керек секторларды оқуды өзіңіз сұрайсыз, оларды салатын бос жедел жад бөлігін өзіңіз таңдайсыз, әріптердің пиксельдерін бейнежадқа өзіңіз орналастырасыз. Қатар ештеңе жұмыс істемеуі керек, өйткені машинаны бөлісетін ешкім де, бөлісетін тетік те жоқ.
</p>

<p>
  Сондықтан да аралық қабат пайда болды.
</p>

<div class="callout-blue">
  <strong>Операциялық жүйе</strong> (ОЖ) деп компьютердің аппараттық бөлігі мен қолданбаларды басқаратын және ресурстарға қол жеткізуді бөлетін бағдарламалар жиынын атайды. Ресурстар: жад, процессор уақыты, енгізу-шығару құрылғылары және файл қоймасы.
</div>

<p>
  Мұндағы негізгі сөз: <strong>бөледі</strong>. Ресурс біреу, оны қалайтындар көп: браузер, редактор, антивирус, ондаған қызметтік процесс. ОЖ солар мен жабдықтың арасында тұрып, кімге, қанша және қашан берілетінін шешеді. Бағдарлама жадты өзі алмайды, ОЖ-ден сұрайды. Бағдарлама дискіні өзі оқымайды, файлды оқып беруді сұрайды.
</p>

<p>
  Иерархия осыдан шығады: бір жүйеде бірнеше пайдаланушы болуы мүмкін (жұмыс үстеліне кірер алдында өзіңізді таңдайтыныңыз сондықтан), бағдарламалар пайдаланушы атынан іске қосылады, бағдарламалар ОЖ-ге жүгінеді, ал ОЖ жабдыққа жүгінеді. Көп пайдаланушылы жұмыс қазір де керек: 1960-жылдары бір компьютер ондаған терминалға қызмет етті, бүгін дәл соны қашықтағы сеанстар, қолданба серверлері және бұлттық сервистер істейді.
</p>

<p>Бүкіл жолды бірден қарайық: мақала әрі қарай осы карта бойынша жүреді.</p>

<div class="stage" id="stageOv" tabindex="0">
  <div class="stage-figure">
<svg id="ov" viewBox="0 0 960 580" role="img" aria-label="Жалпы карта: пайдаланушы, қолданбалар, ядро шекарасы, ядроның ішкі жүйелері, драйверлер және жабдық">
  <style>
    #ov { font-family: Helvetica, Arial, sans-serif; }
    #ov .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ov .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ov .bh { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #ov .lbl { font-size: 16px; fill: #111111; }
    #ov .sm { font-size: 13px; fill: #5E5850; }
    #ov .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #ov .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #ov .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #ov .redge { stroke: #C30B0A; stroke-width: 2.2; fill: none; stroke-dasharray: 7 5; }
    #ov .rx { stroke: #C30B0A; stroke-width: 3; }
    #ov .rtx { font-size: 14px; fill: #C30B0A; }
    #ov .gedge { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #ov .gtx { font-size: 13px; fill: #5A8C1C; }
    #ov .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ov-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="ov-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
    <marker id="ov-garw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <g data-key="usr">
    <rect x="40" y="40" width="880" height="54" rx="9" class="bx"/>
    <text x="60" y="73" class="lbl">Пайдаланушы</text>
    <text x="215" y="73" class="sm">W пернесін, содан кейін «Сақтау» түймесін басты</text>
    <line x1="175" y1="94" x2="175" y2="130" class="edge" marker-end="url(#ov-arw)"/>
  </g>

  <text x="40" y="126" class="band">ПАЙДАЛАНУШЫ КЕҢІСТІГІ (USER SPACE)</text>

  <g data-key="sh">
    <rect x="40" y="136" width="270" height="64" rx="9" class="bx"/>
    <text x="175" y="162" class="lbl" text-anchor="middle">Қабықша (shell)</text>
    <text x="175" y="184" class="sm" text-anchor="middle">bash, explorer.exe</text>
  </g>

  <g data-key="app">
    <line x1="310" y1="168" x2="341" y2="168" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="345" y="136" width="270" height="64" rx="9" class="bx"/>
    <text x="480" y="162" class="lbl" text-anchor="middle">notes қолданбасы</text>
    <text x="480" y="184" class="sm" text-anchor="middle">кәдімгі мәтін редакторы</text>
  </g>

  <g data-key="lib">
    <line x1="615" y1="168" x2="646" y2="168" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="650" y="136" width="270" height="64" rx="9" class="bx"/>
    <text x="785" y="162" class="lbl" text-anchor="middle">libc кітапханасы</text>
    <text x="785" y="184" class="sm" text-anchor="middle">Linux-та .so, Windows-та .dll</text>
  </g>

  <g data-key="bound">
    <line x1="40" y1="250" x2="920" y2="250" class="dash"/>
    <text x="40" y="242" class="band">АРТЫҚШЫЛЫҚ ШЕКАРАСЫ · ТӨМЕНДЕГІНІҢ БӘРІ ЯДРО РЕЖИМІНДЕ</text>
  </g>

  <g data-key="gate">
    <line x1="785" y1="200" x2="785" y2="218" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="650" y="222" width="270" height="56" rx="9" class="by"/>
    <text x="785" y="245" class="lbl" text-anchor="middle">Жүйелік шақыру</text>
    <text x="785" y="266" class="sm" text-anchor="middle">write(fd, buf, 4200)</text>
  </g>

  <text x="40" y="306" class="band">ЯДРО КЕҢІСТІГІ (KERNEL SPACE)</text>

  <g data-key="subs">
    <line x1="785" y1="278" x2="785" y2="300" class="edge"/>
    <line x1="122" y1="300" x2="838" y2="300" class="edge"/>
    <rect x="40" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="122" y="348" class="lbl" text-anchor="middle">Процесс</text>
    <text x="122" y="370" class="lbl" text-anchor="middle">жоспарлағышы</text>
    <line x1="122" y1="300" x2="122" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="219" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="301" y="348" class="lbl" text-anchor="middle">Процесаралық</text>
    <text x="301" y="370" class="lbl" text-anchor="middle">байланыс</text>
    <line x1="301" y1="300" x2="301" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="398" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="480" y="348" class="lbl" text-anchor="middle">Файлдық</text>
    <text x="480" y="370" class="lbl" text-anchor="middle">жүйе</text>
    <line x1="480" y1="300" x2="480" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="577" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="659" y="348" class="lbl" text-anchor="middle">Жад</text>
    <text x="659" y="370" class="lbl" text-anchor="middle">менеджері</text>
    <line x1="659" y1="300" x2="659" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="756" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="838" y="348" class="lbl" text-anchor="middle">Құрылғылармен</text>
    <text x="838" y="370" class="lbl" text-anchor="middle">жұмыс блогы</text>
    <line x1="838" y1="300" x2="838" y2="312" class="edge" marker-end="url(#ov-arw)"/>
  </g>

  <g data-key="drv">
    <line x1="122" y1="392" x2="122" y2="408" class="edge"/>
    <line x1="301" y1="392" x2="301" y2="408" class="edge"/>
    <line x1="480" y1="392" x2="480" y2="408" class="edge"/>
    <line x1="659" y1="392" x2="659" y2="408" class="edge"/>
    <line x1="838" y1="392" x2="838" y2="408" class="edge"/>
    <line x1="122" y1="408" x2="838" y2="408" class="edge"/>
    <line x1="480" y1="408" x2="480" y2="420" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="340" y="424" width="280" height="50" rx="9" class="by"/>
    <text x="480" y="455" class="lbl" text-anchor="middle">Құрылғы драйверлері</text>
    <line x1="480" y1="474" x2="480" y2="492" class="edge" marker-end="url(#ov-arw)"/>
  </g>

  <text x="40" y="488" class="band">ЖАБДЫҚ</text>

  <g data-key="hw">
    <rect x="40" y="496" width="880" height="54" rx="9" class="bh"/>
    <line x1="211" y1="496" x2="211" y2="550" class="edge"/>
    <line x1="390" y1="496" x2="390" y2="550" class="edge"/>
    <line x1="569" y1="496" x2="569" y2="550" class="edge"/>
    <line x1="748" y1="496" x2="748" y2="550" class="edge"/>
    <text x="125" y="529" class="lbl" text-anchor="middle">Процессор</text>
    <text x="300" y="529" class="lbl" text-anchor="middle">Жедел жад</text>
    <text x="480" y="529" class="lbl" text-anchor="middle">SSD</text>
    <text x="658" y="529" class="lbl" text-anchor="middle">Пернетақта</text>
    <text x="834" y="529" class="lbl" text-anchor="middle">Желі картасы</text>
  </g>

  <g data-key="noway" data-only="1">
    <path d="M 480 200 L 480 490" class="redge" marker-end="url(#ov-rarw)"/>
    <line x1="466" y1="236" x2="494" y2="264" class="rx"/>
    <line x1="494" y1="236" x2="466" y2="264" class="rx"/>
    <text x="506" y="245" class="rtx">жабдыққа тікелей болмайды</text>
  </g>

  <g data-key="back" data-only="1">
    <path d="M 926 520 L 946 520 L 946 120 L 928 120" class="gedge" marker-end="url(#ov-garw)"/>
    <text x="940" y="110" class="gtx" text-anchor="end">жауап сол жолмен қайтады</text>
  </g>

  <text x="40" y="570" class="legend">көк: пайдаланушы кеңістігі · сары: ядро жұмысы · жасыл: жауап · қызыл: тыйым · сұр: жабдық</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="usr sh app hw" data-focus="usr">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Адам, бағдарлама және жабдық</h4>
      <p>Сіз пернені және «Сақтау» түймесін басасыз. Саусағыңыз бен SSD микросхемасының арасында бірнеше қабат бар, олардың ешқайсысы дерлік сізге көрінбейді.</p>
      <p>Қабықша мен қолданба бір деңгейде салынған. Қабықша да кәдімгі бағдарлама, тек оның жұмысы басқа бағдарламаларды іске қосу.</p>
    </div>
    <div class="step-panel" data-on="usr sh app hw noway" data-focus="noway">
      <div class="step-kicker">2-қадам · басты тыйым</div>
      <h4>Қолданба жабдыққа қол жеткізе алмайды</h4>
      <p>Қызыл көрсеткі сызылып тасталған, өйткені бұл физикалық шектеу: процессор кәдімгі бағдарламаның кодын орындап жатқанда құрылғыларға жүгінетін нұсқауларды орындаудан бас тартады және бөтен жадты оқуға жол бермейді.</p>
      <p>Демек, қолданбалы кодтың операциялық жүйені «айналып өтетін» жолы жоқ.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib hw" data-focus="lib">
      <div class="step-kicker">3-қадам · билік емес, ыңғайлылық</div>
      <h4>Кітапхана әлі ядро емес</h4>
      <p>Қолданба ядромен тікелей сөйлеспейді десе де болады. Ол кітапхананың дайын функциясын шақырады: <code>read()</code>, <code>fopen()</code>, <code>malloc()</code>.</p>
      <p>Бірақ кітапхана да сол пайдаланушы кеңістігінде, сол құқықтармен жұмыс істейді. Ол жаңа мүмкіндік бермейді, тек күнделікті ұсақ жұмыстан босатады.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate hw" data-focus="gate">
      <div class="step-kicker">4-қадам · жалғыз есік</div>
      <h4>Жүйелік шақыру</h4>
      <p>Шекарадан өтудің жалғыз заңды жолы жүйелік шақыру деп аталады. Бағдарлама регистрлерге операция нөмірі мен аргументтерді салып, арнайы нұсқауды орындайды, содан кейін процессор ядро режиміне ауысады.</p>
      <p>Бағдарлама өз жадынан тыс кез келген нәрсені тек осы жолмен алады.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate subs hw" data-focus="subs">
      <div class="step-kicker">5-қадам · сұрауды сұрыптау</div>
      <h4>Қақпаның артында бес ішкі жүйе бар</h4>
      <p>Ядро шақыру нөміріне қарап, сұрауды тиісті қызметке береді: «файлды аш» файлдық жүйеге, «жад бер» жад менеджеріне, «бір секунд ұйықта» жоспарлағышқа барады.</p>
      <p>5-бөлімнен 9-бөлімге дейін осы бес тіктөртбұрышты талдаймыз, әрқайсысына бір бөлім.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate subs drv hw" data-focus="drv">
      <div class="step-kicker">6-қадам · құрылғымен сөйлесу</div>
      <h4>Драйвер жабдық тілін біледі</h4>
      <p>Ядроның ішкі жүйесі жалпы ұғымдармен жұмыс істейді: «файл», «блок», «пакет». Оларды нақты микросхеманың нақты командаларына драйвер айналдырады. Драйвер белгілі бір құрылғыға арнап жазылған бағдарлама.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate subs drv hw back" data-focus="back">
      <div class="step-kicker">7-қадам · кері жол</div>
      <h4>Жауап сол жолмен қайтады</h4>
      <p>Құрылғы жауап береді, ядро нәтижені бағдарлама күтіп тұрған жерге салады да, процессорды артықшылықсыз режимге қайтарады. Қолданба тоқтаған жерінен жалғастырады.</p>
      <p>Мақаланың қалған бөлігі осы картамен жүреді: жоғарыдан төмен және кері.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> операциялық жүйе тек ыңғайлылық үшін керек емес: қолданбалы бағдарламаға жабдыққа жүгінуге физикалық түрде рұқсат жоқ, ол мұны тек ядродан сұрай алады.
</div>

---

## 2-бөлім. Процессордың екі режимі және екі кеңістік

<p>
  Бірінші бөлімдегі тыйымды бірдеңе қамтамасыз етуі керек. Бағдарламалар өзін дұрыс ұстайды деп жай келісе салуға болмайды: кез келген бағдарлама да ядро сияқты нұсқаулардан тұрады, оларды сол бір процессор орындайды. Демек, өз коды мен бөтен кодты процессордың өзі ажыратуы керек.
</p>

<p>
  Ол ажыратады да. x86-64 архитектурасында төрт <strong>артықшылық деңгейі</strong> бар, оларды дәстүр бойынша сақиналар деп атайды. 0-деңгей <strong>ядро режимі</strong> (Kernel Mode) деп аталады: құрылғылармен жұмыс нұсқауларын және кез келген жадты қоса, бәріне рұқсат бар. 3-деңгей <strong>пайдаланушы режимі</strong> (User Mode) деп аталады: онда браузерлер, ойындар, офис пакеттері жұмыс істейді. 1 және 2-деңгейлер жүйелік қызметтерге арналған еді, бірақ оларды Windows та, Linux та қолданбайды: архитектураны күрделендірмеуді жөн көрген.
</p>

<div class="callout-red">
  <strong>0-сақинадағы қатенің құны:</strong> кәдімгі бағдарламадағы ақау бір бағдарламаны ғана тоқтатады. 0-сақинада жұмыс істейтін кодтағы ақауды ұстап қалатын ешкім жоқ, сондықтан Windows-та «көк өлім экраны», Linux-та kernel panic шығады. Сол себепті ядроға кодты өте құлықсыз кіргізеді, ал драйверлер мұндай құлаулардың ең жиі себебі болып қалып отыр.
</div>

<p>
  Қол жеткізудің екі деңгейі болса, екі аумақ та болуы керек. Адрестік кеңістік екіге бөлінеді: қолданбалар тұратын <strong>пайдаланушы кеңістігі</strong> (User Space) және тек 0-сақинада кіруге болатын <strong>ядро кеңістігі</strong> (Kernel Space). Бір процессор екі рөлді кезек атқарады: бір секунд бұрын редакторыңызды орындады, қазір ядро кодын орындап жатыр, бір микросекундтан кейін қайтадан редакторға оралады.
</p>

<div class="stage" id="stageRg" tabindex="0">
  <div class="stage-figure">
<svg id="rg" viewBox="0 0 960 560" role="img" aria-label="Процессордың төрт артықшылық сақинасы және адрестік кеңістіктің ядро кеңістігі мен пайдаланушы кеңістігіне бөлінуі">
  <style>
    #rg { font-family: Helvetica, Arial, sans-serif; }
    #rg .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #rg .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #rg .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #rg .bn { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #rg .lbl { font-size: 15px; fill: #111111; }
    #rg .big { font-size: 16px; fill: #111111; }
    #rg .sm { font-size: 13px; fill: #5E5850; }
    #rg .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #rg .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #rg .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #rg .redge { stroke: #C30B0A; stroke-width: 2.4; fill: none; stroke-dasharray: 7 5; }
    #rg .rx { stroke: #C30B0A; stroke-width: 3; }
    #rg .rtx { font-size: 14px; fill: #C30B0A; }
    #rg .yedge { stroke: #C29E08; stroke-width: 2.6; fill: none; }
    #rg .ytx { font-size: 14px; fill: #8C7106; }
    #rg .gtx { font-size: 13px; fill: #5A8C1C; }
    #rg .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #rg .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #rg .stripval { font-size: 14px; fill: #111111; }
    #rg .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="rg-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
    <marker id="rg-yarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text x="240" y="44" class="sm" text-anchor="middle">x86-64 процессорының артықшылық деңгейлері</text>

  <g data-key="r3">
    <circle cx="240" cy="250" r="190" class="bx"/>
    <text x="240" y="88" class="lbl" text-anchor="middle">3-сақина · қолданба</text>
  </g>
  <g data-key="r2">
    <circle cx="240" cy="250" r="150" class="bn"/>
    <text x="240" y="128" class="lbl" text-anchor="middle">2-сақина</text>
  </g>
  <g data-key="r1">
    <circle cx="240" cy="250" r="110" class="bn"/>
    <text x="240" y="168" class="lbl" text-anchor="middle">1-сақина</text>
  </g>
  <g data-key="r0">
    <circle cx="240" cy="250" r="70" class="by"/>
    <text x="240" y="243" class="lbl" text-anchor="middle">0-сақина</text>
    <text x="240" y="265" class="sm" text-anchor="middle">ядро, драйверлер</text>
  </g>

  <g data-key="mid" data-only="1">
    <text x="240" y="450" class="sm" text-anchor="middle">1 және 2-сақина архитектурада қалған,</text>
    <text x="240" y="470" class="sm" text-anchor="middle">бірақ операциялық жүйелер қолданбайды</text>
  </g>

  <g data-key="space">
    <rect x="580" y="70" width="300" height="100" rx="9" class="by"/>
    <text x="730" y="102" class="big" text-anchor="middle">Ядро кеңістігі</text>
    <text x="730" y="124" class="sm" text-anchor="middle">код, драйверлер, құрылғы буферлері</text>
    <text x="730" y="148" class="sm" text-anchor="middle">тек 0-сақинада кіруге болады</text>
    <rect x="580" y="170" width="300" height="260" rx="9" class="bx"/>
    <text x="730" y="206" class="big" text-anchor="middle">Пайдаланушы кеңістігі</text>
    <text x="730" y="228" class="sm" text-anchor="middle">қолданба коды, стек, үйме, кітапханалар</text>
    <text x="730" y="252" class="sm" text-anchor="middle">мұнда 3-сақина жұмыс істейді</text>
    <text x="572" y="78" class="sm" text-anchor="end">жоғарғы адрестер</text>
    <text x="572" y="424" class="sm" text-anchor="end">төменгі адрестер</text>
    <text x="730" y="452" class="band" text-anchor="middle">БІР АДРЕСТІК КЕҢІСТІК, ЕКІ АЙМАҚ</text>
  </g>

  <g data-key="deny" data-only="1">
    <path d="M 640 260 L 640 132" class="redge" marker-end="url(#rg-rarw)"/>
    <line x1="626" y1="176" x2="654" y2="204" class="rx"/>
    <line x1="654" y1="176" x2="626" y2="204" class="rx"/>
    <text x="670" y="196" class="rtx">SIGSEGV</text>
  </g>

  <g data-key="door" data-only="1">
    <path d="M 830 260 L 830 132" class="yedge" marker-end="url(#rg-yarw)"/>
    <rect x="784" y="158" width="92" height="26" rx="6" class="by"/>
    <text x="830" y="176" class="ytx" text-anchor="middle">syscall</text>
  </g>

  <g data-key="vdso" data-only="1">
    <rect x="600" y="330" width="260" height="72" rx="8" class="bg"/>
    <text x="730" y="356" class="lbl" text-anchor="middle">vDSO</text>
    <text x="730" y="378" class="gtx" text-anchor="middle">ядро коды бар бет тікелей</text>
    <text x="730" y="394" class="gtx" text-anchor="middle">пайдаланушы кеңістігіне түсірілген</text>
  </g>

  <rect x="40" y="482" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="509" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="509" class="stripval">төрт сақина операциялық жүйеде емес, процессордың өзінде бар</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="509" class="stripval">0-сақинада Linux ядросы, Windows ядросы және барлық құрылғы драйверлері жұмыс істейді</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="509" class="stripval">Windows пен Linux төрт деңгейдің дәл екеуін қолданады: 0 және 3</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="509" class="stripval">шекара адрес бойынша өтеді: кеңістіктің жоғарғы жартысы ядроға тиесілі</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="509" class="stripval">бөтен жадты оқу процесті SIGSEGV сигналымен тоқтатады (Segmentation fault)</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="509" class="stripval">функция шақыру 2,8 нс · getpid() жүйелік шақыруы 116 нс · айырма 41 есе</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="509" class="stripval">vDSO арқылы clock_gettime() 29 нс алады: 0-сақинаға өтудің қажеті болмады</text></g>

  <text x="40" y="548" class="legend">көк: пайдаланушы кеңістігі · сары: ядро · жасыл: өтпей-ақ қойған шекара · қызыл: бас тарту</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r3 r2 r1 r0 n1" data-focus="r3">
      <div class="step-kicker">1-қадам · сыртта</div>
      <h4>3-сақинада кәдімгі бағдарламалар жұмыс істейді</h4>
      <p>Әдетте іске қосатын бағдарламаларыңыздың бәрі ең сыртқы сақинада орындалады. Енгізу-шығару порттарына жүгінетін нұсқаулар мұнда мүлде жұмыс істемейді: процессор оларды орындаудың орнына ерекше жағдай (exception) тудырады.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 n2" data-focus="r0">
      <div class="step-kicker">2-қадам · ортада</div>
      <h4>0-сақинада бәріне рұқсат</h4>
      <p>Мұнда ядро мен драйверлер жұмыс істейді. Ешқандай шектеу жоқ: кез келген жад, кез келген нұсқау, кез келген құрылғы. Кемшілігі: қатені ұстап қалатын ешкім жоқ.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 mid n3" data-focus="mid">
      <div class="step-kicker">3-қадам · қолданылмайтын орта</div>
      <h4>1 және 2-сақина бос қалды</h4>
      <p>Олар қолданбадан сәл көбірек құқық керек жүйелік қызметтерге арналған еді. Іс жүзінде төрт күйдің орнына екі күйді ұстау оңайырақ болып шықты, кең тараған екі ОЖ тобы да солай жасады.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space n4" data-focus="space">
      <div class="step-kicker">4-қадам · екі аумақ</div>
      <h4>Қайда қарауға болатынын сақина анықтайды</h4>
      <p>Адрестік кеңістік біреу, бірақ бөлінген. Адрестердің жоғарғы жартысы ядроға тиесілі деп белгіленген. «Мұнда тек 0-сақинада» деген белгі процессордың өзі тексеретін бет кестелерінде сақталады.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space deny n5" data-focus="deny">
      <div class="step-kicker">5-қадам · айналып өту әрекеті</div>
      <h4>Ядро жадын жай оқи салса не болады</h4>
      <p>Процессор бұл жүгінуді бет кестесі арқылы ұстайды, ядро ерекше жағдай туралы хабар алып, процеске SIGSEGV сигналын жібереді. Бағдарлама «Segmentation fault» хабарымен аяқталады.</p>
      <p>Дәл осы тетік процестерді бір-бірінен қорғайды: бөтен процестің жады да сізге ядро жады сияқты жабық.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space door n6" data-focus="door">
      <div class="step-kicker">6-қадам · заңды өту</div>
      <h4>Бір нұсқау және сақинаның ауысуы</h4>
      <p>Жалғыз кіреберісті <code>syscall</code> нұсқауы береді. Процессор 0-сақинаға ауысады, бірақ бағдарлама қалаған жерге емес: кіру адресі алдын ала берілген және 3-сақинадан өзгертуге болмайтын регистрде тұр.</p>
      <p>Өтудің құнын өлшеуге болады. Бұл машинада кәдімгі функция шақыру 2,8 нс, яғни шамамен алты такт алады. Ең қарапайым жүйелік шақыру <code>getpid()</code> 116 нс, шамамен 244 такт алады.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space vdso n7" data-focus="vdso">
      <div class="step-kicker">7-қадам · жылдамдату</div>
      <h4>vDSO: ядроға кірмейтін шақыру</h4>
      <p>Кейбір сұрақтар өте жиі қойылады, сондықтан олар үшін 116 нс төлеу тиімсіз. Мысалы, «сағат неше». Ядро өз коды мен ағымдағы уақыт жазылған шағын бетті әр процестің кеңістігіне тікелей түсіреді.</p>
      <p>Сол беттегі <code>clock_gettime()</code> 29 нс тұрады: сақина ауыспайды, ядроға өту жоқ. Бұл кәдімгі функция шақырудан ұзақ, бірақ 116 нс-тан бірнеше есе жылдам.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> ядроның оқшаулануы процессордың екі күйіне және бет кестелеріндегі белгілерге сүйенеді. Бағдарлама тыйымды айналып өте алмайды: жабдық оны жадқа әр жүгінген сайын тексереді.
</div>

---

## 3-бөлім. Пайдаланушы кеңістігі: қабықша, қолданба, кітапханалар

<p>
  Пайдаланушы кеңістігінде кодтың үш түрі бар, оларды ажырата білу пайдалы.
</p>

<p>
  <strong>Қолданба</strong> пайдаланушының немесе жүйенің міндетін шешеді: бұл браузер, редактор, медиаплеер, серверлік қызмет. <strong>Қабықша</strong> (shell) деп командаларыңызды қабылдап, басқа бағдарламаларды іске қосатын қолданбаның ерекше түрін атайды. Windows-та олар екеу: графикалық <code>explorer.exe</code> (жұмыс үстелі, тапсырмалар тақтасы, файл шолғышы) және командалық <code>cmd.exe</code> немесе PowerShell. <strong>Кітапханалар</strong> деп бөлек файлдардағы дайын функциялар жиынын атайды (Linux-та <code>.so</code>, Windows-та <code>.dll</code>). Оларды бәрі ортақ қолданады: әр бағдарлама авторы файл оқуды қайта жазып отырмайды ғой.
</p>

<div class="callout-blue">
  <strong>Қабықшаның ерекше құқығы жоқ.</strong> Басқа бағдарламаларды іске қосатын болған соң, оның бір билігі бар сияқты көрінеді. Олай емес: бұл 3-сақинадағы кәдімгі процесс, ол екі жүйелік шақыруды қолдана біледі: «менің көшірмемді жаса» және «кодыңды басқа файлға ауыстыр». Бағдарламаны кез келген бағдарлама іске қоса алады.
</div>

<p>
  Қабықшада терілген жолдан жұмыс істеп тұрған процесс қалай шығатынын және бұл тізбекте кітапхана қай жерде пайда болатынын қадағалайық.
</p>

<div class="stage" id="stageEx" tabindex="0">
  <div class="stage-figure">
<svg id="ex" viewBox="0 0 960 560" role="img" aria-label="Қабықша fork және exec арқылы қолданбаны қалай іске қосады және қолданба кітапхана функциясын қалай шақырады">
  <style>
    #ex { font-family: Helvetica, Arial, sans-serif; }
    #ex .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ex .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ex .lbl { font-size: 16px; fill: #111111; }
    #ex .sm { font-size: 13px; fill: #5E5850; }
    #ex .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #ex .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #ex .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #ex .ytx { font-size: 13.5px; fill: #8C7106; }
    #ex .yline { stroke: #C29E08; stroke-width: 1.6; fill: none; stroke-dasharray: 5 4; }
    #ex .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #ex .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #ex .stripval { font-size: 14px; fill: #111111; }
    #ex .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ex-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">БАҒДАРЛАМАНЫ ІСКЕ ҚОСУ</text>

  <g data-key="shellb">
    <rect x="40" y="80" width="200" height="64" rx="9" class="bx"/>
    <text x="140" y="108" class="lbl" text-anchor="middle">bash қабықшасы</text>
    <text x="140" y="130" class="sm" text-anchor="middle">PID 3100, 3-сақина</text>
  </g>

  <g data-key="forkb">
    <line x1="240" y1="112" x2="294" y2="112" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="300" y="80" width="220" height="64" rx="9" class="bx"/>
    <text x="410" y="108" class="lbl" text-anchor="middle">fork()</text>
    <text x="410" y="130" class="sm" text-anchor="middle">процесс көшірмесі, PID 4210</text>
  </g>

  <g data-key="execb">
    <line x1="520" y1="112" x2="574" y2="112" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="580" y="80" width="180" height="64" rx="9" class="by"/>
    <text x="670" y="108" class="lbl" text-anchor="middle">exec("notes")</text>
    <text x="670" y="130" class="sm" text-anchor="middle">код ауысты</text>
  </g>

  <g data-key="procb">
    <line x1="760" y1="112" x2="774" y2="112" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="780" y="80" width="140" height="64" rx="9" class="bx"/>
    <text x="850" y="108" class="lbl" text-anchor="middle">notes</text>
    <text x="850" y="130" class="sm" text-anchor="middle">PID 4210</text>
  </g>

  <g data-key="cow" data-only="1">
    <line x1="410" y1="144" x2="410" y2="176" class="yline"/>
    <text x="300" y="196" class="ytx">беттер әзірге ортақ: көшірме тек алғашқы жазуда жасалады</text>
  </g>

  <text x="40" y="234" class="band">ПРОЦЕСС ІШІНДЕ ФУНКЦИЯ ШАҚЫРУ</text>

  <g data-key="callb">
    <rect x="40" y="250" width="260" height="64" rx="9" class="bx"/>
    <text x="170" y="278" class="lbl" text-anchor="middle">notes read() шақырады</text>
    <text x="170" y="300" class="sm" text-anchor="middle">кәдімгі функция сияқты</text>
  </g>

  <g data-key="libb">
    <line x1="300" y1="282" x2="334" y2="282" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="340" y="250" width="260" height="64" rx="9" class="bx"/>
    <text x="470" y="278" class="lbl" text-anchor="middle">libc.so.6</text>
    <text x="470" y="300" class="sm" text-anchor="middle">жад та, құқық та сол</text>
  </g>

  <g data-key="insb">
    <line x1="600" y1="282" x2="654" y2="282" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="660" y="250" width="260" height="64" rx="9" class="by"/>
    <text x="790" y="278" class="lbl" text-anchor="middle">mov rax, 0 ; syscall</text>
    <text x="790" y="300" class="sm" text-anchor="middle">бар-жоғы екі нұсқау</text>
  </g>

  <g data-key="bound">
    <line x1="40" y1="370" x2="920" y2="370" class="dash"/>
    <text x="40" y="362" class="band">ПАЙДАЛАНУШЫ КЕҢІСТІГІНІҢ ШЕКАРАСЫ</text>
  </g>

  <g data-key="kern">
    <line x1="790" y1="314" x2="790" y2="386" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="660" y="390" width="260" height="56" rx="9" class="by"/>
    <text x="790" y="424" class="lbl" text-anchor="middle">ядродағы sys_read()</text>
  </g>

  <rect x="40" y="470" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="497" class="striplab">ДЕРЕК</text>

  <g data-key="n1" data-only="1"><text x="106" y="497" class="stripval">қабықша да редактор сияқты процесс: оның PID-і бар, 3-сақинада жұмыс істейді</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="497" class="stripval">fork() жадты емес, бет кестесін көшіреді: беттер «жазғанда көшіру» деп белгіленеді</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="497" class="stripval">exec() процесс нөмірін сақтайды, бірақ адрестік кеңістігінің мазмұнын толық ауыстырады</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="497" class="stripval">ps шығысындағы PPID бағаны ата-ананы көрсетеді: кімді кім іске қосқаны көрінеді</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="497" class="stripval">бұл машинада кәдімгі функция шақыру 2,8 нс, шамамен алты такт алады</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="497" class="stripval">ldd /bin/cat көрсетеді: cat-тың өзі libc.so.6 мен vDSO-ны ертіп жүреді</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="497" class="stripval">syscall нұсқауынан кейін сол процессор жұмысын енді 0-сақинада жалғастырады</text></g>

  <text x="40" y="536" class="legend">көк: пайдаланушы кеңістігіндегі код · сары: ядроға өту және ядро жұмысы</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="shellb n1" data-focus="shellb">
      <div class="step-kicker">1-қадам · бастапқы жағдай</div>
      <h4>Қабықша команда күтіп тұр</h4>
      <p>Сіз <code>./notes</code> деп теріп, Enter пернесін бастыңыз. Қабықша нөмірі 3100 кәдімгі процесс ретінде жұмыс істейді. Ол жолды талдап, файлды іске қосу керегін түсінді.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb cow n2" data-focus="forkb">
      <div class="step-kicker">2-қадам · екіге бөліну</div>
      <h4>fork(): ядро процестің көшірмесін жасайды</h4>
      <p>Басқа бағдарламаны іске қосу үшін қабықша алдымен өзін көшіреді. Нөмірі жаңа, жады дәл сондай екінші процесс пайда болады.</p>
      <p>Бұл көшірме арзан. Жад физикалық түрде қайталанбайды: екі көшірме де «тек оқуға» деп белгіленген бір беттерге қарайды. Нақты көшіру біреу сол жерге жазбақ болғанда ғана жүреді.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb n3" data-focus="execb">
      <div class="step-kicker">3-қадам · мазмұнын ауыстыру</div>
      <h4>exec(): код басқа файлға ауысады</h4>
      <p>Қабықша көшірмесі бірден ядродан бүкіл мазмұнын тастап, орнына <code>notes</code> орындалатын файлын жүктеуді сұрайды. Процесс нөмірі өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb n4" data-focus="procb">
      <div class="step-kicker">4-қадам · нәтиже</div>
      <h4>PID 4210 нөмірлі notes процесі</h4>
      <p>Жүйеде жұмыс істеп тұрған жаңа бағдарлама пайда болды, оның ата-анасы да жазылған: 3100. Сондықтан тапсырмалар менеджерінде және <code>ps</code> шығысында процестер ағаш болып тізіледі.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb callb n5" data-focus="callb">
      <div class="step-kicker">5-қадам · бағдарлама жұмыс істеп тұр</div>
      <h4>notes read() шақырады</h4>
      <p>Код тұрғысынан бұл ең кәдімгі жол: функцияны шақырдық, нәтиже алдық. Оның түрінен әрі қарай артықшылық ауысатыны мүлде байқалмайды.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb callb libb n6" data-focus="libb">
      <div class="step-kicker">6-қадам · шақырудың ішінде не бар</div>
      <h4>read() кітапханада тұр</h4>
      <p>Басқару сол процеске жүктелген <code>libc.so.6</code> кітапханасына өтеді. Кітапхана сол құқықтармен, сол жадта жұмыс істейді: бұл сіздің кодыңыздың қасындағы басқа біреудің коды ғана.</p>
      <p>Оның пайдасы басқада: ол ядро нұсқаларының айырмасын жасырады, аргументтерді тексереді және қате кодтарын үйреншікті <code>errno</code>-ға айналдырады.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb callb libb insb bound kern n7" data-focus="insb kern">
      <div class="step-kicker">7-қадам · шекара</div>
      <h4>Екі нұсқау, сонда ядродамыз</h4>
      <p>Кітапхана орамасының ішінде бәрі екі нұсқаумен аяқталады: шақыру нөмірін регистрге салу және <code>syscall</code> орындау. Пунктир сызықтан төмен қолданба коды жоқ, онда ядро жұмыс істейді.</p>
      <p>Бұл өту дәл қалай құрылғанын келесі бөлімде талдаймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Мұның бәрін өз көзіңізбен көре аласыз. Төменде нақты командалардың жазылған шығысы бар консоль тұр: командаға басыңыз немесе оны өзіңіз теріңіз.
</p>

<div class="term" id="tm1" data-first="ps -eo pid,ppid,stat,comm | head -8">
  <div class="term-head">1-консоль · пайдаланушы кеңістігінде кім тұрады</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Команда енгізу"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="ps -eo pid,ppid,stat,comm | head -8">ps</button>
    <button type="button" data-cmd="ldd /bin/cat">ldd /bin/cat</button>
    <button type="button" data-cmd="ls -l /bin/cat">ls -l /bin/cat</button>
    <button type="button" data-cmd="nproc">nproc</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">Шығыс мақаладағы барлық өлшеу жасалған машинада жазылған. <code>help</code> командасы мұнда не бар екенін көрсетеді, <code>clear</code> экранды тазалайды.</p>

<p>
  <code>ps</code> шығысында ағаш көрінеді: 1-процестің ата-анасы жоқ, қалғандарының бәрі содан өрбіген. Ал <code>ldd</code> көрсеткендей, <code>cat</code> сияқты кішкентай бағдарламаның өзі жалғыз жүктелмейді: жадта оның қасында <code>libc.so.6</code> және өткен бөлімдегі <code>linux-vdso.so.1</code> беті жатыр.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> пайдаланушы кеңістігінде құқық иерархиясы жоқ: қабықшаның, қолданбаның және кітапхананың құқығы бірдей. Айырмасы тек әрқайсысының немен айналысатынында.
</div>

---

## 4-бөлім. Жүйелік шақыру: ядроға кіретін қақпа

<p>
  Қолданбаға өзі жете алмайтын нәрсе керек болды, сондықтан ол сұрау рәсімдейді.
</p>

<div class="callout-blue">
  <strong>Жүйелік шақыру</strong> (System Call) деп бағдарлама операциялық жүйе ядросынан белгілі бір операцияны орындауды сұрайтын тетікті атайды: файл ашу, жад бөлу, пакет жіберу, процесс құру.
</div>

<p>
  Ыңғайлы ұқсастық: халыққа қызмет көрсету орталығы. Сіз бір терезеге келіп, өтінішіңіздің мәнін айтасыз. Қызметкер өтініштің санатына қарап, оны керекті қызметке береді: бірі жылжымайтын мүлікпен, екіншісі төлқұжатпен айналысады. Сіз ол қызметтерге өзіңіз бармайсыз, тіпті қайда орналасқанын да білмейсіз; нәтижені сол терезеден аласыз.
</p>

<p>
  Ядро да дәл солай құрылған. Сұраудың санатын шақыру нөмірі анықтайды, осы нөмір бойынша сұрау тиісті ішкі жүйеге түседі.
</p>

<table class="shape-table">
  <tr><th>Бағдарлама не сұрайды</th><th>Linux-тағы шақыру мысалдары</th><th>Сұрау қайда түседі</th></tr>
  <tr><td>Файлды ашу, оқу, жазу</td><td><code>open</code>, <code>read</code>, <code>write</code>, <code>close</code></td><td>Файлдық жүйе</td></tr>
  <tr><td>Жад алу немесе қайтару</td><td><code>mmap</code>, <code>munmap</code>, <code>brk</code></td><td>Жад менеджері</td></tr>
  <tr><td>Процесс құру, күту, ұйықтау</td><td><code>fork</code>, <code>execve</code>, <code>wait4</code>, <code>nanosleep</code></td><td>Процесс жоспарлағышы</td></tr>
  <tr><td>Басқа процеспен дерек алмасу</td><td><code>pipe</code>, <code>socket</code>, <code>shmget</code>, <code>send</code></td><td>Процесаралық байланыс</td></tr>
  <tr><td>Құрылғыны басқару</td><td><code>ioctl</code>, құрылғы файлын оқу және жазу</td><td>Құрылғылармен жұмыс блогы</td></tr>
</table>

<p>
  Бұл кестенің бес жолына мақаланың келесі бес бөлімі сәйкес келеді. Бірақ алдымен өту тетігінің өзін талдайық: қолданбаның соңғы нұсқауы мен ядроның алғашқы нұсқауы арасында физикалық түрде не болады.
</p>

<div class="stage" id="stageSc" tabindex="0">
  <div class="stage-figure">
<svg id="sc" viewBox="0 0 960 590" role="img" aria-label="Жүйелік шақырудың құрылысы: регистрлер, syscall нұсқауы, ядроға кіру нүктесі, шақыру нөмірлерінің кестесі және нәтижені қайтару">
  <style>
    #sc { font-family: Helvetica, Arial, sans-serif; }
    #sc .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sc .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sc .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #sc .hl { fill: none; stroke: #C29E08; stroke-width: 2.4; }
    #sc .lbl { font-size: 16px; fill: #111111; }
    #sc .mono { font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #sc .big { font-size: 20px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #sc .sm { font-size: 13px; fill: #5E5850; }
    #sc .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #sc .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #sc .gedge { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #sc .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #sc .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #sc .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #sc .stripval { font-size: 14px; fill: #111111; }
    #sc .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="sc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="sc-garw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">3-САҚИНА · NOTES ҚОЛДАНБАСЫ</text>
  <text x="420" y="64" class="band">0-САҚИНА · ЯДРО</text>

  <g data-key="regs">
    <rect x="40" y="80" width="300" height="170" rx="9" class="bx"/>
    <text x="60" y="108" class="lbl">Процессор регистрлері</text>
  </g>

  <g data-key="rax">
    <text x="60" y="142" class="mono">rax = 1</text>
    <text x="152" y="142" class="sm">write шақыруының нөмірі</text>
  </g>

  <g data-key="args">
    <text x="60" y="172" class="mono">rdi = 3</text>
    <text x="152" y="172" class="sm">notes.txt дескрипторы</text>
    <text x="60" y="202" class="mono">rsi = адрес</text>
    <text x="182" y="202" class="sm">байттар қай жерде</text>
    <text x="60" y="232" class="mono">rdx = 4200</text>
    <text x="182" y="232" class="sm">қанша жазу керек</text>
  </g>

  <g data-key="ins">
    <rect x="40" y="280" width="300" height="56" rx="9" class="by"/>
    <text x="190" y="317" class="big" text-anchor="middle">syscall</text>
  </g>

  <g data-key="bound">
    <line x1="380" y1="76" x2="380" y2="470" class="dash"/>
  </g>

  <g data-key="entry">
    <line x1="340" y1="308" x2="414" y2="308" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="420" y="280" width="280" height="56" rx="9" class="by"/>
    <text x="560" y="313" class="lbl" text-anchor="middle">entry_SYSCALL_64</text>
  </g>

  <g data-key="table">
    <line x1="560" y1="280" x2="560" y2="256" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="420" y="100" width="280" height="150" rx="9" class="by"/>
    <text x="560" y="128" class="lbl" text-anchor="middle">sys_call_table кестесі</text>
    <text x="446" y="158" class="mono">0  → sys_read</text>
    <text x="446" y="186" class="mono">1  → sys_write</text>
    <text x="446" y="214" class="mono">2  → sys_open</text>
    <text x="446" y="240" class="mono">57 → sys_fork</text>
  </g>

  <g data-key="pick" data-only="1">
    <rect x="434" y="168" width="252" height="26" rx="6" class="hl"/>
  </g>

  <g data-key="disp">
    <line x1="700" y1="181" x2="734" y2="181" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="740" y="140" width="180" height="100" rx="9" class="by"/>
    <text x="830" y="176" class="lbl" text-anchor="middle">sys_write()</text>
    <text x="830" y="202" class="sm" text-anchor="middle">әрі қарай файлдық</text>
    <text x="830" y="222" class="sm" text-anchor="middle">жүйе</text>
  </g>

  <g data-key="ret">
    <line x1="830" y1="240" x2="830" y2="384" class="gedge" marker-end="url(#sc-garw)"/>
    <rect x="420" y="390" width="500" height="56" rx="9" class="bg"/>
    <text x="670" y="424" class="lbl" text-anchor="middle">rax = 4200, сонша байт жазылды</text>
    <path d="M 416 418 L 200 418 L 200 342" class="gedge" marker-end="url(#sc-garw)"/>
  </g>

  <rect x="40" y="500" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="527" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="527" class="stripval">жүйелік шақыру келісім бойынша істейді: операция нөмірі, аргументтер, жауап қайда тұрады</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="527" class="stripval">Linux x86-64-те нөмір rax-қа салынады: read үшін 0, write үшін 1, open үшін 2, fork үшін 57</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="527" class="stripval">аргументтер rdi, rsi, rdx, r10, r8, r9-ға түседі: алтыдан аспайды, қалғаны жад арқылы беріледі</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="527" class="stripval">syscall сақинаны ауыстырып, ядро стегіне көшеді; кіру адресін бағдарлама таңдай алмайды</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="527" class="stripval">барлық шақыруға кіру нүктесі біреу: адресі алдын ала MSR_LSTAR регистріне жазылған</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="527" class="stripval">қазіргі Linux кестесінде бірнеше жүз нөмір бар, босағандары қайта қолданылмайды</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="527" class="stripval">диспетчерден кейін жабдыққа толық қолы жететін кәдімгі ядро коды жұмыс істейді</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="527" class="stripval">бару мен қайтудың бүкіл жолы: getpid() 116 нс, /dev/null-ға бір байт write() 129 нс</text></g>

  <text x="40" y="570" class="legend">көк: қолданба деректері · сары: өту және ядро жұмысы · жасыл: 3-сақинаға қайтқан нәтиже</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="regs n1" data-focus="regs">
      <div class="step-kicker">1-қадам · дайындық</div>
      <h4>Өтініш регистрлерде толтырылады</h4>
      <p>Бағдарлама мен ядро сұрау процессор регистрлері арқылы берілетінін алдын ала келісіп қойған. Бұл ең жылдам тәсіл: деректер процессордың ішінде тұр, ештеңені көшірудің қажеті жоқ.</p>
    </div>
    <div class="step-panel" data-on="regs rax n2" data-focus="rax">
      <div class="step-kicker">2-қадам · қандай операция</div>
      <h4>Шақыру нөмірі rax-қа салынады</h4>
      <p>Бір регистр тұтасымен «мен не сұраймын» дегенге бөлінген. Бір саны «жазу» дегенді білдіреді. Нөмірлер біржола бекітілген: олар өзгерсе, ескі бағдарламалар ядро жаңартылғаннан кейін жұмыс істемей қалар еді.</p>
    </div>
    <div class="step-panel" data-on="regs rax args n3" data-focus="args">
      <div class="step-kicker">3-қадам · егжей-тегжейі</div>
      <h4>Аргументтер келесі регистрлерге салынады</h4>
      <p>Қайда жазу керек (3-дескриптор біздің ашық <code>notes.txt</code> файлын білдіреді), деректерді қайдан алу керек және неше байт. <code>rsi</code>-де буфердің өзі емес, оның адресі беріледі.</p>
      <p>Ядро процестің бүкіл жадын көреді және буферді өзі оқи алады. Бағдарлама ядро жадын оқи алмайды.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound n4" data-focus="ins">
      <div class="step-kicker">4-қадам · өту</div>
      <h4>Бір нұсқау сақинаны ауыстырады</h4>
      <p><code>syscall</code> функция шақырудан өзгеше. Процессор қайту адресін сақтайды, 0-сақинаға ауысады, стекті қызметтік стекке ауыстырады және ядро жүктелу кезінде арнайы регистрге жазып қойған адреске секіреді.</p>
      <p>Қайда секіретінін бағдарлама таңдамайды. Әйтпесе ол ядроға тексерулерді айналып кіре алар еді.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry n5" data-focus="entry">
      <div class="step-kicker">5-қадам · бәріне бір есік</div>
      <h4>Кіру нүктесі</h4>
      <p>Барлық процестің барлық жүйелік шақыруы бір функцияға келеді. Ол қолданбаның регистрлерін сақтайды, шақыру нөмірі кесте шегінен шықпайтынын тексереді, содан кейін ғана одан не сұралғанына қарайды.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry table pick n6" data-focus="table pick">
      <div class="step-kicker">6-қадам · сұрыптау</div>
      <h4>Нөмір өңдегіштің адресіне айналады</h4>
      <p><code>sys_call_table</code> кестесінде функция көрсеткіштерінің кәдімгі массиві тұр. Диспетчер <code>rax</code>-тағы нөмір бойынша элементті алып, оны шақырады.</p>
      <p>Қызмет көрсету орталығының қызметкері де сөйтеді: өтініштің санатына қарап, оны керекті қызметке береді.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry table disp n7" data-focus="disp">
      <div class="step-kicker">7-қадам · тиісті қызмет</div>
      <h4>Ішкі жүйе жұмыс істейді</h4>
      <p>Осы сәттен бастап ядроның кәдімгі коды орындалады: құқықтарды тексереді, 3-дескриптор бойынша ашық файлдың құрылымын табады, байттарды қолданба буферінен көшіріп, файлдық жүйеге береді.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry table disp ret n8" data-focus="ret">
      <div class="step-kicker">8-қадам · қайту және құны</div>
      <h4>Нәтиже сол rax-қа салынады</h4>
      <p>Ядро регистрлерді қалпына келтіреді, процессорды 3-сақинаға қайтарады және басқаруды <code>syscall</code>-дан кейінгі нұсқауға береді. <code>rax</code>-та не жазылған байт саны, не теріс қате коды тұрады. Қате кодын кітапхана <code>errno</code>-ға айналдырады.</p>
      <p>Бұл жол шамамен 116 нс, яғни процессордың 244 тактына жуық тұрады. Дискіге бару үшін бұл арзан, ал әр байт сайын жасалса қымбат: енгізу-шығару кітапханаларының бәрінде буферлеу содан бар.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
  <strong>Практикалық жайт:</strong> өту қымбат болғандықтан <code>printf()</code> экранға бірден жазбайды. Кітапхана шығысты өз буферінде жинап, ядроға тұтас береді. Жанама әсері: бағдарлама құлап қалса, логтың соңғы жолдары кейде шығып үлгермейді. Олар буферде қалып қойды, іс жүйелік шақыруға жетпеді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жүйелік шақыруда процессор режимін ауыстырып, ядроға рұқсат етілген жалғыз адрес арқылы кіреді. Ядро қолданбадан тек нөмір мен алтыға дейінгі санды алады, қалғанын өзі тексереді.
</div>

---

## 5-бөлім. Процесс жоспарлағышы

<p>
  Қақпа артындағы бірінші ішкі жүйе ең тапшы ресурсты, процессор уақытын басқарады. Бірақ алдымен оның жұмыс бірлігін анықтап алайық.
</p>

<div class="callout-blue">
  <strong>Процесс</strong> деп орындалып жатқан бағдарламаны атайды. Дискідегі файл әлі процесс емес; код жадқа жүктеліп, оған ресурстар бөлініп, өз нөмірін алғанда ғана процесс пайда болады.
</div>

<p>
  Бір бағдарлама оңай бірнеше процесс бере алады: «Блокнотты» аштыңыз, <code>notepad.exe</code> пайда болды; одан екінші файлды аштыңыз, бағдарлама солай құрылған болса, аты сол, нөмірі басқа тағы бір процесс пайда болады.
</p>

<p>
  Процесті басқару үшін ядро ол туралы деректер құрылымын, <strong>процесті басқару блогын</strong> (Process Control Block, PCB) сақтайды. Оған процестің күйі, идентификаторы, команда санауышы (жалғастыратын адрес), регистр мәндері, бөлінген жад туралы мәлімет, басымдығы және жұмсалған процессор уақыты сияқты есеп деректері кіреді.
</p>

<p>
  Процестер ондап, жүздеп саналады, ал процессор ядросы біреу немесе бірнешеу. Әр сәтте бір ядрода дәл бір процесс орындалады. Демек, келесі кім екенін біреу шешуі керек. Мұнымен <strong>процесс жоспарлағышы</strong> айналысады.
</p>

<div class="stage" id="stagePl" tabindex="0">
  <div class="stage-figure">
<svg id="pl" viewBox="0 0 960 590" role="img" aria-label="Процесті басқару блогы, процестің төрт күйі және бір ядрода үш процестің кезектесуін көрсететін уақыт шкаласы">
  <style>
    #pl { font-family: Helvetica, Arial, sans-serif; }
    #pl .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #pl .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #pl .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #pl .bn { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.2; }
    #pl .lbl { font-size: 15px; fill: #111111; }
    #pl .row { font-size: 13.5px; fill: #111111; }
    #pl .sm { font-size: 13px; fill: #5E5850; }
    #pl .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #pl .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #pl .rtick { fill: #C30B0A; }
    #pl .rtx { font-size: 13px; fill: #C30B0A; }
    #pl .ytx { font-size: 13px; fill: #8C7106; }
    #pl .yedge { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #pl .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #pl .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #pl .stripval { font-size: 14px; fill: #111111; }
    #pl .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="pl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="pcb">
    <rect x="40" y="80" width="320" height="250" rx="9" class="bx"/>
    <text x="200" y="110" class="lbl" text-anchor="middle">Процесті басқару блогы</text>
    <text x="60" y="146" class="row">Күйі: орындалуда</text>
    <text x="60" y="174" class="row">Идентификаторы: PID 4210</text>
    <text x="60" y="202" class="row">Команда санауышы: 0x401256</text>
    <text x="60" y="230" class="row">Регистрлер: rax, rbx, rsp, …</text>
    <text x="60" y="258" class="row">Жад: код, стек, үйме</text>
    <text x="60" y="286" class="row">Басымдық, уақыт есебі</text>
    <text x="60" y="314" class="row">Ашық файлдар, құқықтар</text>
  </g>

  <g data-key="states">
    <text x="400" y="64" class="band">ПРОЦЕСТІҢ ТӨРТ КҮЙІ</text>
    <rect x="400" y="80" width="115" height="60" rx="9" class="bx"/>
    <text x="457" y="116" class="row" text-anchor="middle">дайын</text>
    <rect x="535" y="80" width="115" height="60" rx="9" class="bg"/>
    <text x="592" y="116" class="row" text-anchor="middle">орындалуда</text>
    <rect x="670" y="80" width="115" height="60" rx="9" class="by"/>
    <text x="727" y="116" class="row" text-anchor="middle">күтуде</text>
    <rect x="805" y="80" width="115" height="60" rx="9" class="bn"/>
    <text x="862" y="116" class="row" text-anchor="middle">аяқталды</text>
    <line x1="515" y1="110" x2="531" y2="110" class="edge" marker-end="url(#pl-arw)"/>
    <line x1="650" y1="110" x2="666" y2="110" class="edge" marker-end="url(#pl-arw)"/>
    <line x1="785" y1="110" x2="801" y2="110" class="edge" marker-end="url(#pl-arw)"/>
    <path d="M 727 140 L 727 160 L 457 160 L 457 144" class="edge" marker-end="url(#pl-arw)"/>
    <text x="592" y="176" class="sm" text-anchor="middle">дерегі келді: қайтадан кезекке</text>
  </g>

  <g data-key="exp">
    <rect x="400" y="200" width="520" height="130" rx="9" class="bg"/>
    <text x="420" y="228" class="lbl">Эксперимент: үш санауыш, 3 секунд, бір ядро</text>
    <text x="420" y="258" class="row">жалғыз: 52 513 000 итерация</text>
    <text x="420" y="284" class="row">үшеуі бірге: 18,0 + 18,3 + 17,6 = 53,9 млн итерация</text>
    <text x="420" y="310" class="row">әрқайсысына 0,88 с процессор уақыты, 227 ығыстыру тиді</text>
  </g>

  <g data-key="lanes">
    <text x="40" y="362" class="band">БІР ЯДРО · УАҚЫТ →</text>
    <rect x="110" y="376" width="810" height="26" rx="5" class="bn"/>
    <rect x="110" y="410" width="810" height="26" rx="5" class="bn"/>
    <rect x="110" y="444" width="810" height="26" rx="5" class="bn"/>
    <text x="40" y="394" class="row">notes</text>
    <text x="40" y="428" class="row">браузер</text>
    <text x="40" y="462" class="row">build</text>
    <text x="110" y="490" class="sm" text-anchor="middle">0</text>
    <text x="245" y="490" class="sm" text-anchor="middle">4</text>
    <text x="380" y="490" class="sm" text-anchor="middle">8</text>
    <text x="515" y="490" class="sm" text-anchor="middle">12</text>
    <text x="650" y="490" class="sm" text-anchor="middle">16</text>
    <text x="785" y="490" class="sm" text-anchor="middle">20</text>
    <text x="920" y="490" class="sm" text-anchor="end">24 мс</text>
  </g>

  <g data-key="slices">
    <rect x="110" y="376" width="135" height="26" rx="5" class="bx"/>
    <rect x="515" y="376" width="135" height="26" rx="5" class="bx"/>
    <rect x="245" y="410" width="135" height="26" rx="5" class="bx"/>
    <rect x="650" y="410" width="135" height="26" rx="5" class="bx"/>
    <rect x="380" y="444" width="135" height="26" rx="5" class="bx"/>
    <rect x="785" y="444" width="135" height="26" rx="5" class="bx"/>
  </g>

  <g data-key="quant" data-only="1">
    <line x1="110" y1="366" x2="245" y2="366" class="yedge"/>
    <line x1="110" y1="360" x2="110" y2="372" class="yedge"/>
    <line x1="245" y1="360" x2="245" y2="372" class="yedge"/>
    <text x="255" y="371" class="ytx">квант ≈ 3,87 мс</text>
  </g>

  <g data-key="sw">
    <rect x="244" y="376" width="3" height="94" class="rtick"/>
    <rect x="379" y="376" width="3" height="94" class="rtick"/>
    <rect x="514" y="376" width="3" height="94" class="rtick"/>
    <rect x="649" y="376" width="3" height="94" class="rtick"/>
    <rect x="784" y="376" width="3" height="94" class="rtick"/>
    <text x="620" y="352" class="rtx" text-anchor="middle">қызыл сызық: контекст ауысуы, 1,22 мкс</text>
  </g>

  <rect x="40" y="506" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="533" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="533" class="stripval">Linux-та процесті басқару блогы task_struct деп аталады, бірнеше килобайт орын алады</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="533" class="stripval">процесс диск, желі немесе көрші процестің дерегін сұрағанда «күтуде» күйіне өтеді</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="533" class="stripval">бұл машинада бір ядро бар: нағыз параллельдік жоқ, тек кезектесу бар</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="533" class="stripval">Linux қатаң айналымды емес, қай процеске уақыт көбірек берілмей қалғанын есептейді</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="533" class="stripval">0,88 с процессор уақытын 227 ығыстыруға бөлсек, орташа квант 3,87 мс</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="533" class="stripval">контекстің бір ауысуы 1,22 мкс алады, бұл процессордың 2560 тактына жуық</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="533" class="stripval">үшеуі 53,9 млн, жалғызы 52,5 млн итерация жасады: уақыт көбейген жоқ</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="533" class="stripval">3,87 мс квантта қосымша шығын 0,03%; 10 мкс квантта 10,9% болар еді</text></g>

  <text x="40" y="572" class="legend">көк: процессордағы процесс · сұр: кезегін күткен процесс · қызыл: ауысу сәті</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="pcb n1" data-focus="pcb">
      <div class="step-kicker">1-қадам · ядро не сақтайды</div>
      <h4>Процесті басқару блогы</h4>
      <p>Бағдарламаны кідіртіп, кейін жалғастыру үшін керектің бәрі бір құрылымда тұр. Негізгі өрістері: команда санауышы мен регистрлер. Оларсыз процесс үзілген жерінен жалғастыра алмайды.</p>
    </div>
    <div class="step-panel" data-on="pcb states n2" data-focus="states">
      <div class="step-kicker">2-қадам · өмірлік цикл</div>
      <h4>Дайын, орындалуда, күтуде, аяқталды</h4>
      <p>«Дайын» мен «орындалуда» екі бөлек күй. Дайын процестер әрқашан көп, ал бір ядрода дәл біреуі орындалады. «Күтуде» күйіндегі процесс баяу нәрсе сұраған: диск, желі, пайдаланушының енгізуі.</p>
      <p>Ол күтіп тұрғанда оған процессор керек емес, сондықтан жоспарлағыш уақытты басқаларға береді.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes n3" data-focus="lanes">
      <div class="step-kicker">3-қадам · бастапқы жағдай</div>
      <h4>Үш процесс және бір ядро</h4>
      <p>Редактор, браузер және жобаны құрастыру (build) бір мезгілде есептегісі келеді. Ядро біреу. Сұр жолақтар әр процестің кезекте өткізген уақытын көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices n4" data-focus="slices">
      <div class="step-kicker">4-қадам · кезектесу</div>
      <h4>Әрқайсысына уақыттың бір бөлігі</h4>
      <p>Жоспарлағыш процеске уақыт кесіндісін береді, ол біткенде процессорды сұрамай, мәжбүрлеп алып қояды. Бағдарламалар бір мезгілде жұмыс істейтіндей көрінуі содан: ауысулар адам байқай алатыннан жылдам өтеді.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices quant n5" data-focus="quant">
      <div class="step-kicker">5-қадам · кесіндінің ұзындығы</div>
      <h4>Квантты өлшеуге болады</h4>
      <p>Процестің неше рет ығыстырылғанын ядроның өзі хабарлайды: бұл <code>/proc</code> ішіндегі <code>nonvoluntary_ctxt_switches</code> санауышы. Үш секундта үш санауыштың әрқайсысы 0,88 с процессор уақытын алып, 227 рет ығыстырылды.</p>
      <p>0,88 с-ты 227-ге бөлсек, бір кесіндіге шамамен 3,87 мс келеді. Бұл шама тұрақты емес: Linux жоспарлағышы оны дайын процестер саны мен олардың басымдықтарынан есептейді.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices sw n6" data-focus="sw">
      <div class="step-kicker">6-қадам · ауысу сәті</div>
      <h4>Контекстің ауысуы</h4>
      <p>Қызыл сызықта мынадай жұмыс жүреді: ағымдағы процестің регистрлері мен команда санауышы оның PCB-іне сақталады, келесі процестің сақталған мәндері өз PCB-інен алынады, бет кестесі ауысады, сонда процессор басқа бағдарламаны жалғастырады.</p>
      <p>Телефон қоңырауынан кейін аяқталмаған хатқа да дәл солай ораласыз: сөйлемді жазып бітірдіңіз, сөйлестіңіз, сол жерге қайта келдіңіз.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices sw exp n7" data-focus="exp">
      <div class="step-kicker">7-қадам · сандармен тексеру</div>
      <h4>Процессор уақыты бөлінеді</h4>
      <p>Бір процесс үш секундта 52,5 млн итерация жасап үлгерді. Үш процесс сол үш секундта 18,0, 18,3 және 17,6 млн, барлығы 53,9 млн итерация жасады (айырма іске қосулар арасындағы ауытқу шегінде).</p>
      <p>Әрқайсысына дәл үштен бірі дерлік тиді. Жоспарлағыш есептеуді жылдамдатпайды, уақытты тең бөледі.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices quant sw exp n8" data-focus="quant sw">
      <div class="step-kicker">8-қадам · неге миллисекундтар</div>
      <h4>Жауап жылдамдығы мен шығын арасындағы ымыра</h4>
      <p>Квант неғұрлым қысқа болса, жүйе перне басуға соғұрлым тез жауап береді. Бірақ әр ауысу 1,22 мкс тұрады, бұл төлем ешқандай пайдалы жұмыс жасамайды.</p>
      <p>3,87 мс квантта ауысуларға процессордың 0,03% кетеді. 10 мкс квантта 10,9% кетер еді: машинаның оннан бірі регистрлерді ауыстырып салуға жұмсалар еді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<table class="shape-table">
  <tr><th>Квант ұзындығы</th><th>Ауысуларға кететін уақыт үлесі</th><th>Іс жүзінде бұл нені білдіреді</th></tr>
  <tr><td>3,87 мс (өлшенген)</td><td>0,03%</td><td>шығын да, жауап кідірісі де байқалмайды</td></tr>
  <tr><td>1 мс</td><td>0,12%</td><td>әлі жақсы, нақты уақыт жүйелері осылай істейді</td></tr>
  <tr><td>100 мкс</td><td>1,2%</td><td>машинаның бір пайызы босқа кетеді</td></tr>
  <tr><td>10 мкс</td><td>10,9%</td><td>әр оныншы ядро тек өзімен айналысады</td></tr>
</table>

<p>
  Бұл бір жолмен есептеледі: әр <span class="math-inline" data-tex="q"></span> квантына жүйе <span class="math-inline" data-tex="t_{sw}"></span> ауысуы үшін бір рет төлейді, бұл төлемде пайдалы жұмыс жоқ.
</p>

<div class="math-display" data-tex="\text{шығын үлесі} \;=\; \frac{t_{sw}}{q + t_{sw}} \;=\; \frac{1{,}22}{3870 + 1{,}22} \;\approx\; 0{,}03\%"></div>

<p>
  Ығыстыру санауыштарын және PCB-дің қалған мазмұнын Linux тікелей <code>/proc</code> файлдық жүйесінде көрсетеді. Міне, эксперименттегі үш процестің бірінің 2,6-секундта алынған нақты көрінісі.
</p>

<div class="term" id="tm2" data-first="cat /proc/539/status">
  <div class="term-head">2-консоль · жоспарлағыш іштен қарағанда</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Команда енгізу"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="cat /proc/539/status">cat /proc/539/status</button>
    <button type="button" data-cmd="python3 sched_exp.py">python3 sched_exp.py</button>
    <button type="button" data-cmd="nproc">nproc</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint"><code>status</code> шығысы сөз болған өрістерге дейін қысқартылған; сол құрылымның қалған жолдары көрсетілмеген.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жоспарлағыш ештеңені жылдамдатпайды. Ол бір ғана процессор уақытын қалаушылар арасында өте тез бөледі, сондықтан кезектесу бізге бір мезгілде жүргендей көрінеді. Бұл үшін ол шамамен пайыздың жүзден үш бөлігін алады.
</div>

---

## 6-бөлім. Процесаралық байланыс

<p>
  Процестерді оқшаулау пайдалы, бірақ толық оқшаулау жүйені пайдасыз етер еді. Браузер бетті жүктеп алды, бірақ оны салатын процеске бере алмайды. Он процесс бір базамен жұмыс істейді, әрқайсысы мазмұнын қайта жүктейді. Редактор принтердің босауын күте алмайды. Демек, сөйлесудің рұқсат етілген жолы керек.
</p>

<div class="callout-blue">
  <strong>Процесаралық байланыс</strong> (Inter-Process Communication, IPC) деп процестер деректермен алмасып, әрекеттерін үйлестіретін тетіктер жиынын атайды.
</div>

<p>
  Екі тәсіл бар, олардың айырмасы үлкен. <strong>Хабар алмасуда</strong> (message passing) деректер ядро арқылы өтеді: сокеттер, каналдар, хабар кезектері. <strong>Ортақ жадта</strong> (shared memory) ядро бір физикалық беттерді екі процеске де бір-ақ рет түсіреді, әрі қарай мүлде қатыспайды.
</p>

<div class="stage" id="stageIp" tabindex="0">
  <div class="stage-figure">
<svg id="ip" viewBox="0 0 960 580" role="img" aria-label="Процестер арасында дерек алмасудың екі тәсілі: ядродағы буфер арқылы екі көшірмемен және ортақ жад беті арқылы көшірмесіз, сондай-ақ өзара бұғатталу схемасы">
  <style>
    #ip { font-family: Helvetica, Arial, sans-serif; }
    #ip .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ip .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ip .kb { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #ip .lbl { font-size: 16px; fill: #111111; }
    #ip .sm { font-size: 13px; fill: #5E5850; }
    #ip .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #ip .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #ip .gtx { font-size: 14px; fill: #5A8C1C; }
    #ip .ytx { font-size: 13.5px; fill: #8C7106; }
    #ip .yline { stroke: #C29E08; stroke-width: 1.6; fill: none; stroke-dasharray: 5 4; }
    #ip .redge { stroke: #C30B0A; stroke-width: 2.2; fill: none; stroke-dasharray: 7 5; }
    #ip .rtx { font-size: 14px; fill: #C30B0A; }
    #ip .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #ip .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #ip .stripval { font-size: 14px; fill: #111111; }
    #ip .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ip-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="ip-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">БІРІНШІ ТӘСІЛ · ХАБАР АЛМАСУ</text>

  <g data-key="pa">
    <rect x="40" y="80" width="200" height="64" rx="9" class="bx"/>
    <text x="140" y="108" class="lbl" text-anchor="middle">A процесі</text>
    <text x="140" y="130" class="sm" text-anchor="middle">браузер бетті жүктеді</text>
  </g>

  <g data-key="pb">
    <rect x="720" y="80" width="200" height="64" rx="9" class="bx"/>
    <text x="820" y="108" class="lbl" text-anchor="middle">B процесі</text>
    <text x="820" y="130" class="sm" text-anchor="middle">оны экранға салады</text>
  </g>

  <g data-key="buf">
    <rect x="360" y="62" width="240" height="100" rx="10" class="kb"/>
    <text x="480" y="56" class="band" text-anchor="middle">ЯДРО</text>
    <rect x="380" y="80" width="200" height="64" rx="9" class="by"/>
    <text x="480" y="108" class="lbl" text-anchor="middle">Ядродағы буфер</text>
    <text x="480" y="130" class="sm" text-anchor="middle">канал, сокет, кезек</text>
  </g>

  <g data-key="copies">
    <line x1="240" y1="112" x2="374" y2="112" class="edge" marker-end="url(#ip-arw)"/>
    <line x1="580" y1="112" x2="714" y2="112" class="edge" marker-end="url(#ip-arw)"/>
    <text x="307" y="100" class="sm" text-anchor="middle">1-көшірме</text>
    <text x="647" y="100" class="sm" text-anchor="middle">2-көшірме</text>
  </g>

  <g data-key="wait" data-only="1">
    <text x="40" y="192" class="gtx">дерек жоқ кезде B процесі «күтуде» күйіне өтеді және процессор уақытын жұмсамайды</text>
  </g>

  <text x="40" y="214" class="band">ЕКІНШІ ТӘСІЛ · ОРТАҚ ЖАД</text>

  <g data-key="shm">
    <rect x="40" y="230" width="200" height="64" rx="9" class="bx"/>
    <text x="140" y="258" class="lbl" text-anchor="middle">A процесі</text>
    <text x="140" y="280" class="sm" text-anchor="middle">тікелей осында жазады</text>
    <rect x="380" y="230" width="200" height="64" rx="9" class="bx"/>
    <text x="480" y="258" class="lbl" text-anchor="middle">Ортақ бет</text>
    <text x="480" y="280" class="sm" text-anchor="middle">дәл сол байттар</text>
    <rect x="720" y="230" width="200" height="64" rx="9" class="bx"/>
    <text x="820" y="258" class="lbl" text-anchor="middle">B процесі</text>
    <text x="820" y="280" class="sm" text-anchor="middle">орнында оқиды</text>
    <line x1="240" y1="262" x2="374" y2="262" class="edge" marker-end="url(#ip-arw)"/>
    <line x1="714" y1="262" x2="586" y2="262" class="edge" marker-end="url(#ip-arw)"/>
    <text x="307" y="250" class="sm" text-anchor="middle">көшірмесіз</text>
    <text x="650" y="250" class="sm" text-anchor="middle">көшірмесіз</text>
  </g>

  <g data-key="sync" data-only="1">
    <path d="M 140 294 L 140 322 L 374 322" class="yline"/>
    <path d="M 820 294 L 820 322 L 586 322" class="yline"/>
    <rect x="380" y="306" width="200" height="32" rx="7" class="by"/>
    <text x="480" y="327" class="ytx" text-anchor="middle">семафор немесе мьютекс</text>
  </g>

  <g data-key="dead" data-only="1">
    <text x="40" y="360" class="band">НЕ БҰЗЫЛАДЫ</text>
    <rect x="110" y="370" width="170" height="54" rx="9" class="bx"/>
    <text x="195" y="403" class="lbl" text-anchor="middle">1-процесс</text>
    <rect x="340" y="370" width="130" height="54" rx="9" class="by"/>
    <text x="405" y="403" class="lbl" text-anchor="middle">A ресурсы</text>
    <rect x="530" y="370" width="170" height="54" rx="9" class="bx"/>
    <text x="615" y="403" class="lbl" text-anchor="middle">2-процесс</text>
    <rect x="760" y="370" width="130" height="54" rx="9" class="by"/>
    <text x="825" y="403" class="lbl" text-anchor="middle">B ресурсы</text>
    <line x1="280" y1="397" x2="334" y2="397" class="edge" marker-end="url(#ip-arw)"/>
    <line x1="700" y1="397" x2="754" y2="397" class="edge" marker-end="url(#ip-arw)"/>
    <text x="307" y="364" class="sm" text-anchor="middle">ұстап тұр</text>
    <text x="727" y="364" class="sm" text-anchor="middle">ұстап тұр</text>
    <path d="M 195 424 L 195 452 L 825 452 L 825 430" class="redge" marker-end="url(#ip-rarw)"/>
    <path d="M 615 370 L 615 344 L 405 344 L 405 364" class="redge" marker-end="url(#ip-rarw)"/>
    <text x="510" y="468" class="rtx" text-anchor="middle">күтеді</text>
    <text x="510" y="338" class="rtx" text-anchor="middle">күтеді</text>
    <text x="110" y="486" class="rtx">өзара бұғатталу: екеуі де мәңгі күтеді, бірақ әрқайсысы жеке алғанда дұрыс істейді</text>
  </g>

  <rect x="40" y="506" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="533" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="533" class="stripval">дерек алмаспаса, браузер жүктелген бетті салатын процеске бере алмас еді</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="533" class="stripval">буфер ядрода тұрады: екі процесс оны тек жүйелік шақырулар арқылы көреді</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="533" class="stripval">64 КиБ бөліктермен 256 МиБ: бұл 8192 жүйелік шақыру және әр байтты екі рет көшіру</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="533" class="stripval">ортақ жад: бір рет бапталады, әрі қарай нөл шақыру және нөл көшірме</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="533" class="stripval">екі канал арқылы «жібердім, жауап алдым» айналымы 2,45 мкс алды: контекст екі рет ауысты</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="533" class="stripval">дедлок бір процестің қатесінен емес, ресурстарды алу ретінен туады</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="533" class="stripval">дерек күткен процесс «күтуде» күйіне өтеді, жоспарлағыш ядроны басқасына береді</text></g>

  <text x="40" y="570" class="legend">көк: процестер жады · сары: ядроға тиесілі · қызыл: тұйық</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="pa pb n1" data-focus="pa pb">
      <div class="step-kicker">1-қадам · бұл не үшін керек</div>
      <h4>Бір-бірінен бірдеңе керек екі процесс</h4>
      <p>Бірі деректерді жүктеді, екіншісі оларды салуы керек. Олардың адрестік кеңістіктері оқшауланған: екеуіндегі 0x7fff… адресінің артында әртүрлі физикалық байттар тұр. Көрсеткішті жай бере салуға болмайды.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf n2" data-focus="buf">
      <div class="step-kicker">2-қадам · делдал</div>
      <h4>Деректер ядро арқылы өтеді</h4>
      <p>Жіберуші жүйелік шақыру жасап, байттарды ядроға береді, ядро оларды өз буферіне салады. Алушы өз жүйелік шақыруын жасап, оларды сол жерден алады.</p>
      <p>Канал (<code>pipe</code>), сокет және хабар кезегі дәл осылай құрылған, айырмасы негізінен жеткізу ережелерінде.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies n3" data-focus="copies">
      <div class="step-kicker">3-қадам · не үшін төлейміз</div>
      <h4>Әр байт екі рет көшіріледі</h4>
      <p>Жіберушінің жадынан ядро буферіне және буферден алушының жадына. Оған қоса әр бөлікке екі жақтан бір-бір жүйелік шақыру.</p>
      <p>Өлшеуде 256 МиБ 64 КиБ бөліктермен берілді: бұл 4096 <code>write</code> шақыруы және 4096 <code>read</code> шақыруы, яғни сақина шекарасынан барлығы 8192 рет өту.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm n4" data-focus="shm">
      <div class="step-kicker">4-қадам · делдалсыз тәсіл</div>
      <h4>Дәл сол физикалық беттер</h4>
      <p>Ядро физикалық жадтың бір бөлігін екі процестің де адрестік кеңістігіне түсіреді. Содан кейін көшірме жоқ: біріншісі жазғанды екіншісі сол жерден көреді, алмасуға ядро қатыспайды, жүйелік шақыру болмайды.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm sync n5" data-focus="sync">
      <div class="step-kicker">5-қадам · енді не жетіспейді</div>
      <h4>Деректердің дайын екенін кім айтады</h4>
      <p>Хабарларда синхрондау бірге келеді: келді ме, демек, дайын. Ортақ жадта ол жоқ, оны бөлек қосу керек: семафор, мьютекс, беттің өзіндегі жалауша.</p>
      <p>Синхрондау арзан емес: екі канал арқылы «сигнал жібердім, жауап алдым» айналымы 2,45 мкс алды, оның бәрі дерлік контексті екі рет ауыстыруға кетті.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm sync dead n6" data-focus="dead">
      <div class="step-kicker">6-қадам · жаңа қиындық</div>
      <h4>Өзара бұғатталу</h4>
      <p>Сіз тар дәлізбен келе жатырсыз, қарсы алдыңыздан басқа адам шықты. Екеуіңіз де тоқтап, екіншісінің жол беруін күтесіз. Ресурстармен де солай: біріншісі A-ны алып, B-ны күтеді, екіншісі B-ны алып, A-ны күтеді.</p>
      <p>Әр процесс жеке алғанда дұрыс жұмыс істейді. Қате екі түрлі процестің ресурстарды алу ретінде. Сондықтан оны ресурстарды алу реті туралы келісіммен және анықтау алгоритмдерімен шешеді.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm dead wait n7" data-focus="wait">
      <div class="step-kicker">7-қадам · жоспарлағышпен байланыс</div>
      <h4>Күту жоспарлағышқа көмектеседі</h4>
      <p>Процесс әлі жоқ деректі сұрағанда, бос циклде айнала бермейді. Ядро оны «күтуде» күйіне ауыстырып, процессорды көршілеріне береді, ал дерек пайда болғанда оятады.</p>
      <p>Екі ішкі жүйе осылай бірге жұмыс істейді: кім нені күтіп тұрғанын IPC біледі, ал уақытты кімге беруді жоспарлағыш шешеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>IPC жұмысын тікелей көру мүмкін емес.</strong> Процестерден, файлдардан және жадтан айырмасы, процесаралық байланыстың көрнекі терезесі жоқ: бұл ядроның ішкі механикасы. Ол тек салдарынан жанама көрінеді: күту күйінде біржола тұрып қалған процесс, сірә, дедлокқа қатысып тұр.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> хабарлар қымбатырақ, бірақ синхрондау олардың ішінде бар. Ортақ жадта дерек беру тегін, бірақ қол жеткізу тәртібін өзіңіз құруыңыз керек, дедлок дәл осы жерде пайда болады.
</div>

---

## 7-бөлім. Файлдық жүйе

<p>
  Біздің редактор сақтауға жетті. <code>write</code> жүйелік шақыруы берілді, сұрау адамға ыңғайлы файл атын нақты құрылғыдағы нақты байттарға айналдыратын ішкі жүйеге кетті.
</p>

<div class="callout-blue">
  <strong>Файлдық жүйе</strong> деп ядроның сыртқы жадта деректер сақтауды ұйымдастыратын бөлігін атайды: ол орналастыру ережелерін белгілейді, атау мен құқықтарға жауап береді және мазмұнға қол жеткізуді қамтамасыз етеді.
</div>

<p>
  Файлға қолданылатын операциялар жиынының стандартты болғаны сонша, оның өз аты бар: <strong>CRUD</strong> (Create, Read, Update, Delete), яғни «құру, оқу, жаңарту, жою». Бұл қысқарту файлдық жүйелерден тыс жерде де керек болады: дерекқорлармен және веб-интерфейстермен жұмысты дәл осылай сипаттайды.
</p>

<p>
  <code>notes.txt</code> аты мен SSD жад микросхемасының арасында бес деңгей бар, әрқайсысының өз тар міндеті бар.
</p>

<div class="stage" id="stageFs" tabindex="0">
  <div class="stage-figure">
<svg id="fs" viewBox="0 0 960 600" role="img" aria-label="Қолданбадан блоктық деңгейге дейінгі файлдық жүйенің бес деңгейі және 4200 байттық файлдың 4096 байттық екі блокты қалай алатыны">
  <style>
    #fs { font-family: Helvetica, Arial, sans-serif; }
    #fs .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #fs .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #fs .bn { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.3; }
    #fs .bh { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #fs .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #fs .lbl { font-size: 15px; fill: #111111; }
    #fs .sm { font-size: 13px; fill: #5E5850; }
    #fs .chip { font-size: 13px; fill: #111111; }
    #fs .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #fs .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #fs .rtx { font-size: 13px; fill: #C30B0A; }
    #fs .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #fs .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #fs .stripval { font-size: 14px; fill: #111111; }
    #fs .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fs-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">СҰРАУДЫҢ ЖОҒАРЫДАН ТӨМЕН ЖОЛЫ</text>

  <g data-key="l1">
    <rect x="40" y="80" width="560" height="56" rx="9" class="bx"/>
    <text x="60" y="105" class="lbl">1 · Пайдаланушы қолданбасы</text>
    <text x="60" y="126" class="sm">атын және жолын көреді: /home/user/notes.txt</text>
  </g>

  <g data-key="l2">
    <line x1="320" y1="136" x2="320" y2="150" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="154" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="179" class="lbl">2 · Логикалық файлдық жүйе</text>
    <text x="60" y="200" class="sm">құқық, иесі, каталогтар, өзгерген уақыты: мұндай жол бар ма</text>
  </g>

  <g data-key="l3">
    <line x1="320" y1="210" x2="320" y2="224" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="228" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="253" class="lbl">3 · Виртуалды файлдық жүйе (VFS)</text>
    <text x="60" y="274" class="sm">ext4, NTFS, FAT32, APFS үстіндегі ортақ интерфейс</text>
  </g>

  <g data-key="l4">
    <line x1="320" y1="284" x2="320" y2="298" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="302" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="327" class="lbl">4 · Физикалық файлдық жүйе</text>
    <text x="60" y="348" class="sm">бұл файл дискінің дәл қай блоктарында жатыр</text>
  </g>

  <g data-key="l5">
    <line x1="320" y1="358" x2="320" y2="372" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="376" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="401" class="lbl">5 · Блоктық деңгей</text>
    <text x="60" y="422" class="sm">4096 байттық блоктармен оқу мен жазу, әрі қарай драйвер</text>
  </g>

  <g data-key="hw">
    <line x1="320" y1="432" x2="320" y2="446" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="450" width="560" height="56" rx="9" class="bh"/>
    <text x="60" y="475" class="lbl">Жинақтауыш</text>
    <text x="60" y="496" class="sm">SSD, қатты диск, флешка, жад картасы</text>
  </g>

  <g data-key="blocks">
    <text x="640" y="100" class="sm">notes.txt файлы, 4200 байт</text>
    <rect x="640" y="112" width="280" height="44" rx="6" class="bx"/>
    <text x="652" y="140" class="chip">1-блок · 4096 Б толы</text>
    <rect x="640" y="166" width="280" height="44" rx="6" class="bn"/>
    <rect x="640" y="166" width="7" height="44" class="bx"/>
    <text x="660" y="194" class="chip">2-блок · бар болғаны 104 Б дерек</text>
    <text x="640" y="238" class="sm">дискіде 4200 орнына 8192 Б:</text>
    <text x="640" y="258" class="sm">3992 Б шығын, бұл 48,7%</text>
  </g>

  <g data-key="waste" data-only="1">
    <rect x="649" y="168" width="269" height="40" rx="5" class="br"/>
    <text x="783" y="193" class="rtx" text-anchor="middle">3992 Б бос тұр</text>
  </g>

  <g data-key="types">
    <text x="640" y="296" class="band">ФАЙЛДЫҚ ЖҮЙЕ ТҮРЛЕРІ</text>
    <rect x="640" y="308" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="326" class="chip">FAT · флешка, жад картасы</text>
    <rect x="640" y="340" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="358" class="chip">NTFS · Windows ішкі дискілері</text>
    <rect x="640" y="372" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="390" class="chip">ext4 · Linux және Linux серверлері</text>
    <rect x="640" y="404" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="422" class="chip">HFS · ескі Mac</text>
    <rect x="640" y="436" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="454" class="chip">APFS · macOS және iOS 11, одан жаңа</text>
  </g>

  <rect x="40" y="520" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="547" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="547" class="stripval">Windows-та жол C:\notes.txt түрінде, Linux-та /home/user/notes.txt түрінде болады</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="547" class="stripval">құқық пен иесі файлда емес, метадеректерінде: inode 622607, режим 0644</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="547" class="stripval">бұл машинада cat /proc/filesystems файлдық жүйенің жиырмадан астам түрін шығарады</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="547" class="stripval">бұл деңгей тасығыштың ішкі құрылысын біледі, файлды нақты блоктармен сәйкестендіреді</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="547" class="stripval">бұл дискіде блок өлшемі 4096 байт, оны stat IO Block өрісінде көрсетеді</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="547" class="stripval">stat notes.txt: Size 4200, Blocks 16. Бұл 512 Б-тан он алты сектор, яғни екі блок</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="547" class="stripval">/etc каталогы: 302 файл, мазмұны 5 672 383 Б, дискіде 6 541 312 Б, 13,3% босқа</text></g>

  <text x="40" y="586" class="legend">көк: қолданба көретіні және бос емес дерек · сары: ядро деңгейлері · сұр: тасығыш пен бос орын</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="l1 n1" data-focus="l1">
      <div class="step-kicker">1-қадам · адам деңгейі</div>
      <h4>Файлдың аты мен жолы бар</h4>
      <p>Қолданба ешқандай блок туралы білмейді. Ол жол жазылған мәтінмен және файлды ашқанда алған дескриптормен жұмыс істейді, қалғаны ол үшін жоқ.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 n2" data-focus="l2">
      <div class="step-kicker">2-қадам · жалпы болады ма</div>
      <h4>Логикалық файлдық жүйе: құқықтар және метадеректер</h4>
      <p>Алдымен мұндай жол бар ма және онда жазуға рұқсатыңыз бар ма, соны тексереді, содан кейін ғана деректердің қайда жатқанына қарайды. Мұнда атаулар, каталогтар, иелері, құқықтар, құрылған және өзгерген уақыты тұрады.</p>
      <p>Мұның бәрі файл мазмұнынан бөлек сақталады. Сондықтан үлкен файлдың атын өзгерту лезде болады: деректерді жылжытудың қажеті жоқ.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 types n3" data-focus="l3">
      <div class="step-kicker">3-қадам · абстракция қабаты</div>
      <h4>VFS: астында не бары қолданбаға бәрібір</h4>
      <p>Виртуалды файлдық жүйе шақыруды қабылдап, жолды талдайды да, операцияны файл жатқан файлдық жүйенің драйверіне береді. Соның арқасында бір ғана <code>read()</code> ext4-те де, NTFS-те де, FAT32 флешкада да жұмыс істейді.</p>
      <p>Мүлде файл емес нәрселер де VFS арқылы жұмыс істейді: өткен бөлімдердегі <code>/proc</code> та «файлдық жүйе», тек оның мазмұнын ядро сол сәтте құрастырып береді.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 types n4" data-focus="l4">
      <div class="step-kicker">4-қадам · нақты құрылыс</div>
      <h4>Физикалық файлдық жүйе</h4>
      <p>Тасығыштың құрылысы осыдан басталады: метадеректер қайда сақталады, каталогтар қалай құрылған, бұл файл қай блоктарды алып тұр. ext4-тің NTFS-тен айырмасы да деректерді дискіге орналастыру тәсілінде.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 l5 hw types n5" data-focus="l5 hw">
      <div class="step-kicker">5-қадам · ең төменгі деңгей</div>
      <h4>Блоктық деңгей</h4>
      <p>Бұдан төмен файлдар жоқ, тек өлшемі бекітілген нөмірленген блоктар бар, әдетте 512 байт немесе 4 КиБ. Блоктық деңгей сұрауларды жинайды, керек болса ретін өзгертеді және құрылғы драйверіне береді.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 l5 hw types blocks n6" data-focus="blocks">
      <div class="step-kicker">6-қадам · дискідегі арифметика</div>
      <h4>4200 байт бір блокқа сыймайды</h4>
      <p>4200 саны 4096-дан үлкен, демек, екінші блок керек. Екінші блокта қалған 104 байт жатыр, ал орынның өзге 3992 байты алынған, бірақ бос қалады: блокты екі файлға бөлуге болмайды.</p>
      <p>Мұны бір командамен тексеруге болады: <code>stat</code> Size 4200 және Blocks 16 көрсетеді, яғни 512 байттан он алты сектор.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 l5 hw types blocks waste n7" data-focus="waste">
      <div class="step-kicker">7-қадам · бұл қаншаға түседі</div>
      <h4>Ішкі фрагментация</h4>
      <p>Бір файлда жартысына жуығы босқа кетеді. Жүйе бойынша орташа шығын аздау, бірақ байқалады: сол машинаның <code>/etc</code> каталогында 302 файлдың мазмұны 5 672 383 байт, ал алатын орны 6 541 312. Алынған орынның он үш пайызы бос тұр.</p>
      <p>Блок кішірейсе, шығын азаяды, бірақ дискіге жүгіну саны мен кестелердің өлшемі өседі. 4 КиБ ымыра ретінде таңдалған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Алынған орынды есептеу ережесі барлық файлға бірдей: өлшем блоктардың бүтін санына дейін жоғары дөңгелектенеді.
</p>

<div class="math-display" data-tex="\text{дискіде} \;=\; \left\lceil \frac{S}{B} \right\rceil \cdot B \;=\; \left\lceil \frac{4200}{4096} \right\rceil \cdot 4096 \;=\; 2 \cdot 4096 \;=\; 8192\ \text{Б}"></div>

<p>
  3992 байт шығын осыдан шығады, бұл пайдалы өлшемнің жартысына жуық. Бір файлда бұл түк емес, бірақ осы машинаның <code>/etc</code> каталогында жалпы мазмұны 5 672 383 байт болатын 302 файл жатыр, ал олар дискіде 6 541 312 байт алады, 13,3% артық. Файлдар неғұрлым ұсақ болса, әсері соғұрлым байқалады. Ұсақ файлдар өте көп болғанда файлдық жүйені бөлек баптайтынының бір себебі осы.
</p>

<div class="term" id="tm3" data-first="stat notes.txt">
  <div class="term-head">3-консоль · файл, диск және файлдық жүйе түрлері</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Команда енгізу"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="stat notes.txt">stat notes.txt</button>
    <button type="button" data-cmd="df -h /">df -h /</button>
    <button type="button" data-cmd="lsblk">lsblk</button>
    <button type="button" data-cmd="cat /proc/filesystems | head -20">cat /proc/filesystems</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">Windows-та дәл соны файл қасиеттерінен және «Дискілерді басқару» құралынан, macOS-та Finder мен Disk Utility арқылы көреді.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> файлдық жүйе файл атын деңгей-деңгеймен блок нөмірлеріне аударады. Жоғарыда ат пен құқықтар, төменде өлшемі бірдей нөмірленген блоктар, олардың арасында VFS қабаты тұр. Соның арқасында файлдың нақты неде жатқаны қолданбаға бәрібір.
</div>

---

## 8-бөлім. Жад менеджері

<p>
  Файл сақталып жатқанда редактор мәтінді жадта ұстап тұрды. Оған бұл жадты біреу беруі, есебін жүргізуі, кейін қайтарып алуы керек болды.
</p>

<p>
  Жадты басқару ішкі жүйесінің міндеттері: процестерге жад бөлу және босату, алынған жадтың есебін жүргізу, <strong>фрагментациямен</strong> күресу (бос орын іргелес емес ұсақ бөліктерге шашырап, оны пайдалану мүмкін болмай қалуы), жедел жад пен кэштердің дұрыс жұмысын қамтамасыз ету және процестердің бір-бірінің деректерін бүлдіруіне жол бермеу.
</p>

<p>
  Процестің жады ережелері әртүрлі бірнеше секциядан тұрады. <strong>Код секциясында</strong> (Text) орындалатын нұсқаулар жатады, ол әдетте тек оқуға ашық. <strong>Деректер секциясында</strong> (Data) іске қосылғанға дейін құрылып, бүкіл жұмыс бойы тұратын айнымалылар сақталады. <strong>Үйме</strong> (Heap) жұмыс барысында сұралатын және өлшемі алдын ала белгісіз нәрселерге керек. <strong>Стекте</strong> (Stack) уақытша деректер сақталады: функция аргументтері, қайту адрестері, жергілікті айнымалылар. Үйме мен стектің арасында <strong>бос аймақ</strong> жатыр: үйме жоғары, стек төмен өседі, осы аралық олардың бір-біріне кедергі жасамай кеңеюіне мүмкіндік береді.
</p>

<p>
  Мұның бәрі жұмыс істеп тұрған бағдарламада көрінеді. Төменде C тіліндегі кішкентай бағдарламаның адрестік кеңістігінің нақты картасы берілген.
</p>

<div class="stage" id="stageMm" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 580" role="img" aria-label="Код пен деректер секциялары, үйме, стек және бос аймағы бар процестің адрестік кеңістігінің картасы, виртуалды беттерді физикалық кадрларға аудару кестесі">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mm .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mm .bn { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.3; stroke-dasharray: 7 5; }
    #mm .bf { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.3; }
    #mm .ok { fill: none; stroke: #73B222; stroke-width: 2.2; }
    #mm .lbl { font-size: 15px; fill: #111111; }
    #mm .sm { font-size: 13px; fill: #5E5850; }
    #mm .mono { font-size: 12.5px; fill: #5E5850; font-family: "Courier New", Courier, monospace; }
    #mm .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #mm .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #mm .redge { stroke: #C30B0A; stroke-width: 1.8; fill: none; stroke-dasharray: 6 4; }
    #mm .gtx { font-size: 13px; fill: #5A8C1C; }
    #mm .ytx { font-size: 14px; fill: #111111; }
    #mm .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #mm .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #mm .stripval { font-size: 14px; fill: #111111; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="mm-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text x="280" y="58" class="band" text-anchor="middle">ПРОЦЕСТІҢ АДРЕСТІК КЕҢІСТІГІ</text>
  <text x="132" y="84" class="sm" text-anchor="end">жоғарғы</text>
  <text x="132" y="478" class="sm" text-anchor="end">төменгі</text>

  <g data-key="kern">
    <rect x="140" y="70" width="280" height="44" rx="8" class="by"/>
    <text x="280" y="98" class="lbl" text-anchor="middle">Ядро кеңістігі</text>
  </g>

  <g data-key="stack">
    <rect x="140" y="124" width="280" height="54" rx="8" class="bx"/>
    <text x="280" y="148" class="lbl" text-anchor="middle">Стек (Stack)</text>
    <text x="280" y="168" class="sm" text-anchor="middle">132 КиБ, төмен өседі</text>
    <text x="430" y="146" class="mono">7fff1a65d000</text>
    <text x="430" y="170" class="mono">7fff1a63c000</text>
  </g>

  <g data-key="gap">
    <rect x="140" y="188" width="280" height="130" rx="8" class="bn"/>
    <text x="280" y="242" class="lbl" text-anchor="middle">Бос аймақ</text>
    <text x="280" y="268" class="lbl" text-anchor="middle">≈ 128 ТиБ</text>
    <line x1="200" y1="196" x2="200" y2="222" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="360" y1="310" x2="360" y2="284" class="edge" marker-end="url(#mm-arw)"/>
  </g>

  <g data-key="heap">
    <rect x="140" y="328" width="280" height="54" rx="8" class="bx"/>
    <text x="280" y="352" class="lbl" text-anchor="middle">Үйме (Heap)</text>
    <text x="280" y="372" class="sm" text-anchor="middle">132 КиБ, жоғары өседі</text>
    <text x="430" y="350" class="mono">0b21f000</text>
    <text x="430" y="374" class="mono">0b1fe000</text>
  </g>

  <g data-key="data">
    <rect x="140" y="392" width="280" height="44" rx="8" class="bx"/>
    <text x="280" y="420" class="lbl" text-anchor="middle">Деректер · rw-</text>
    <text x="430" y="420" class="mono">00404000-00405000</text>
  </g>

  <g data-key="textg">
    <rect x="140" y="446" width="280" height="44" rx="8" class="bx"/>
    <text x="280" y="474" class="lbl" text-anchor="middle">Бағдарлама коды · r-x</text>
    <text x="430" y="474" class="mono">00401000-00402000</text>
  </g>

  <g data-key="perm" data-only="1">
    <rect x="136" y="388" width="288" height="52" rx="10" class="ok"/>
    <rect x="136" y="442" width="288" height="52" rx="10" class="ok"/>
    <text x="600" y="440" class="gtx">r-x: орындауға болады, жазуға болмайды</text>
    <text x="600" y="462" class="gtx">rw-: жазуға болады, орындауға болмайды</text>
  </g>

  <g data-key="pages">
    <text x="600" y="58" class="band">ПРОЦЕСС БЕТТЕРІ ЖӘНЕ ЖАД КАДРЛАРЫ</text>
    <rect x="600" y="80" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="104" class="sm" text-anchor="middle">0-бет</text>
    <rect x="600" y="126" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="150" class="sm" text-anchor="middle">1-бет</text>
    <rect x="600" y="172" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="196" class="sm" text-anchor="middle">2-бет</text>
    <rect x="600" y="218" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="242" class="sm" text-anchor="middle">3-бет</text>
    <rect x="810" y="80" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="104" class="sm" text-anchor="middle">7-кадр</text>
    <rect x="810" y="126" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="150" class="sm" text-anchor="middle">2-кадр</text>
    <rect x="810" y="172" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="196" class="sm" text-anchor="middle">19-кадр</text>
    <rect x="810" y="218" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="242" class="sm" text-anchor="middle">әлі берілмеген</text>
    <line x1="710" y1="98" x2="806" y2="144" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="710" y1="144" x2="806" y2="98" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="710" y1="190" x2="806" y2="190" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="710" y1="236" x2="806" y2="236" class="redge" marker-end="url(#mm-rarw)"/>
    <text x="600" y="276" class="sm">бір бет 4096 байт;</text>
    <text x="600" y="294" class="sm">әр процестің аудару кестесі өзінікі</text>
  </g>

  <g data-key="lazy" data-only="1">
    <rect x="600" y="310" width="320" height="96" rx="9" class="by"/>
    <text x="760" y="338" class="ytx" text-anchor="middle">1 ГиБ mmap: 3,0 мкс</text>
    <text x="760" y="364" class="ytx" text-anchor="middle">бетке алғаш тию: 1,5 мкс</text>
    <text x="760" y="390" class="ytx" text-anchor="middle">сол жерге қайта жазу: 14 нс</text>
  </g>

  <g data-key="mmapnote" data-only="1">
    <rect x="600" y="310" width="320" height="96" rx="9" class="by"/>
    <text x="760" y="338" class="ytx" text-anchor="middle">malloc(1 МиБ) үймеге түспеді:</text>
    <text x="760" y="364" class="ytx" text-anchor="middle">ірі блоктарды glibc mmap арқылы</text>
    <text x="760" y="390" class="ytx" text-anchor="middle">бөлек аймақ етіп алады</text>
  </g>

  <rect x="40" y="500" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="527" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="527" class="stripval">адрестер нақты іске қосудан алынған: 00401000 код, 00404000 деректер</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="527" class="stripval">код беті r-x, дерек беті rw- деп белгіленген, процессор деректі орындаудан бас тартады</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="527" class="stripval">бұл іске қосуда үйме 132 КиБ алды: 0b1fe000-ден 0b21f000-ге дейін</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="527" class="stripval">стек те 132 КиБ: 7fff1a63c000-ден 7fff1a65d000-ге дейін, ол төмен өседі</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="527" class="stripval">үйменің төбесі мен стектің түбі арасында 140 733 449 359 360 байт, дәл 128 ТиБ</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="527" class="stripval">бұл машинада getconf PAGE_SIZE 4096 деп жауап береді</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="527" class="stripval">1 ГиБ бөлу: 3,0 мкс; бетке алғаш тию: 1,5 мкс; қайта жазу: 14 нс</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="527" class="stripval">бұл іске қосуда malloc(1 МиБ) [heap]-ке емес, mmap арқылы бөлек аймаққа кетті</text></g>

  <text x="40" y="566" class="legend">көк: процесс жады · сары: ядро басқаратыны · сұр: бос және физикалық жад · жасыл: бет құқықтары</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="kern textg data n1" data-focus="textg data">
      <div class="step-kicker">1-қадам · процесс неден басталады</div>
      <h4>Код пен деректер файлдан келеді</h4>
      <p>Картаның төменгі жағында тікелей орындалатын файлдан жүктелгендер жатыр: нұсқаулар және алдын ала белгілі айнымалылар. Адрестер нақты, олар шын бағдарламаның <code>/proc/self/maps</code> шығысынан алынған.</p>
    </div>
    <div class="step-panel" data-on="kern textg data perm n2" data-focus="perm">
      <div class="step-kicker">2-қадам · бет құқықтары</div>
      <h4>Код пен деректерді бөлу бағдарламаны қорғайды</h4>
      <p>Әр аймақтың өз құқықтары бар, оларды процессор тексереді. Кодты орындауға болады, бірақ өзгертуге болмайды; деректерді өзгертуге болады, бірақ орындауға болмайды.</p>
      <p>Шабуылдардың үлкен бір тобы бағдарламаға деректі білдірмей беріп, оны код ретінде орындатуға негізделген. Бет кестесі деңгейіндегі тыйым бұған жол бермейді.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap n3" data-focus="heap">
      <div class="step-kicker">3-қадам · жұмыс барысында сұралатыны</div>
      <h4>Үйме</h4>
      <p>Өлшемі мен өмір сүру мерзімі алдын ала белгісіз нәрселердің бәрі осында түседі: теріп жатқан мәтініңіз, ашық құжаттар, буферлер. <code>malloc()</code> ядродан жаңа беттер сұрап, дәл осы аймақты ұлғайтады.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack n4" data-focus="stack">
      <div class="step-kicker">4-қадам · ұзақ тұрмайтыны</div>
      <h4>Стек</h4>
      <p>Функция аргументтері, қайту адрестері, жергілікті айнымалылар. Функцияны шақырдық, стек өсті; қайттық, ол кішірейді. Бәрі автоматты түрде, ядроға жүгінудің қажеті жоқ.</p>
      <p>Стек кіші адрестерге қарай, яғни үймеге қарсы өседі.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap n5" data-focus="gap">
      <div class="step-kicker">5-қадам · олар неге кездеспейді</div>
      <h4>Олардың арасында 128 терабайт бар</h4>
      <p>Бұл іске қосуда үйменің төбесі мен стектің түбі арасындағы аралық 140 733 449 359 360 байт. Мұнша жедел жад болмайды, бұл қалыпты жағдай: адрестер виртуалды, олардың артында әзірге физикалық жад жоқ.</p>
      <p>«Үйме жоғары, стек төмен өседі, бір күні соғысады» деген классикалық сурет адрестік кеңістігі жад көлемімен шамалас машиналарды сипаттайды. 64 разрядта орын бәріне жетеді.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap pages n6" data-focus="pages">
      <div class="step-kicker">6-қадам · бұл қалай құрылған</div>
      <h4>Беттер мен кадрлар</h4>
      <p>Адрестік кеңістік 4096 байттық беттерге, физикалық жад сондай өлшемді кадрларға бөлінген. Әр процестің аудару кестесі өзінікі, сондықтан екі процестегі бірдей адрес әртүрлі байттарды көрсетеді.</p>
      <p>Фрагментация да қоса шешіледі: беттің қай кадрға түсетіні бәрібір, сондықтан физикалық жадтың үздіксіз бөлігі ешкімге керек емес.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap pages lazy n7" data-focus="lazy">
      <div class="step-kicker">7-қадам · басты үнем</div>
      <h4>Жад кейінге қалдырып беріледі</h4>
      <p>Гигабайт сұрау 3,0 мкс тұрады: ядро адрестер аралығын сіздікі деп белгілеп қана қояды. Бұл кезде физикалық жадтан бір байт та берілмейді.</p>
      <p>Кадр алғаш жүгінген сәтте пайда болады: процессор бет қатесін (page fault) тудырады, ядро бос кадр тауып, оны нөлмен толтырады және кестені түзетеді. Бұл бір бетке 1,5 мкс. Сол бетке қайта жазу 14 нс алады, жүз есе жылдам: ядро енді қатыспайды.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap pages mmapnote n8" data-focus="mmapnote">
      <div class="step-kicker">8-қадам · күтпеген жайт</div>
      <h4>malloc жадты тек үймеден алмайды</h4>
      <p>Бұл іске қосуда бағдарлама бір мегабайт сұрады, бірақ ол <code>[heap]</code> аймағында пайда болмады: кітапхана оны <code>mmap</code> арқылы бөлек аймақ етіп алды, өйткені ірі блоктарды жүйеге кейін осылай қайтару оңайырақ.</p>
      <p>«Үйме» ядроның емес, кітапхананың ұғымы. Ядро тек адрестер аймақтары мен олардың құқықтарын біледі.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="term" id="tm4" data-first="/home/claude/maps">
  <div class="term-head">4-консоль · тірі процестің жад картасы</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Команда енгізу"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="/home/claude/maps">./maps</button>
    <button type="button" data-cmd="getconf PAGE_SIZE">getconf PAGE_SIZE</button>
    <button type="button" data-cmd="free -h">free -h</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint"><code>maps</code> бағдарламасы айнымалыларының адрестерін шығарады, содан кейін өзінің <code>/proc/self/maps</code> файлын оқиды. Іске қосқан сайын үйме мен стектің адрестері өзгереді: шабуылды қиындату үшін ядро оларды әдейі жылжытады.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процесс өзінің адрестер картасымен жұмыс істейді. Ядро аралықтарды лезде, тегін дерлік береді, ал физикалық беттерді олардың астына алғаш жүгінген сәтте бір-бірлеп қояды.
</div>

---

<script type="application/json" id="term-data">
{
 "ps -eo pid,ppid,stat,comm | head -8": "  PID  PPID STAT COMMAND\n    1     0 SLl  process_api\n    2     0 S    kthreadd\n    3     2 S    pool_workqueue_release\n    4     2 I\u003c   kworker/R-rcu_gp\n    5     2 I\u003c   kworker/R-sync_wq\n    6     2 I\u003c   kworker/R-kvfree_rcu_reclaim\n    7     2 I\u003c   kworker/R-slub_flushwq",
 "ldd /bin/cat": "\tlinux-vdso.so.1 (0x00007ff0a15fa000)\n\tlibc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007ff0a1200000)\n\t/lib64/ld-linux-x86-64.so.2 (0x00007ff0a15fc000)",
 "ls -l /bin/cat": "-rwxr-xr-x 1 root root 39384 Jan 23  2026 /bin/cat",
 "stat notes.txt": "  File: notes.txt\n  Size: 4200      \tBlocks: 16         IO Block: 4096   regular file\nDevice: 254,0\tInode: 622607      Links: 1\nAccess: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)\nAccess: 2026-08-27 06:52:44.502055606 +0000\nModify: 2026-08-27 06:52:56.504916725 +0000\nChange: 2026-08-27 06:52:56.504916725 +0000\n Birth: 2026-08-27 06:52:44.502055606 +0000",
 "df -h /": "Filesystem      Size  Used Avail Use% Mounted on\n/dev/vda        252G  8.6G   10G  47% /",
 "lsblk": "NAME  MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS\nzram0 253:0    0    0B  0 disk \nvda   254:0    0  256G  0 disk /\nvdb   254:16   0  9.8M  1 disk /opt/rclone\nvdc   254:32   0  676K  1 disk /mnt/skills/public\nvdd   254:48   0  5.5M  1 disk /mnt/skills/examples",
 "cat /proc/filesystems | head -20": "nodev\tsysfs\nnodev\ttmpfs\nnodev\tproc\nnodev\tcgroup\nnodev\tcgroup2\nnodev\tcpuset\nnodev\tdevtmpfs\nnodev\tbinfmt_misc\nnodev\tdebugfs\nnodev\ttracefs\nnodev\tsecurityfs\nnodev\tsockfs\nnodev\tbpf\nnodev\tpipefs\nnodev\tramfs\nnodev\thugetlbfs\nnodev\tdevpts\n\text3\n\text2\n\text4",
 "free -h": "               total        used        free      shared  buff/cache   available\nMem:           3.9Gi       229Mi       3.8Gi       5.0Mi        89Mi       3.7Gi\nSwap:             0B          0B          0B",
 "getconf PAGE_SIZE": "4096",
 "ls -l /dev/vda /dev/tty /dev/null /dev/zero": "crw-rw-rw- 1 root root   1, 3 Aug 27 04:57 /dev/null\ncrw-rw-rw- 1 root root   5, 0 Aug 27 04:57 /dev/tty\nbrw------- 1 root root 254, 0 Aug 27 04:57 /dev/vda\ncrw-rw-rw- 1 root root   1, 5 Aug 27 04:57 /dev/zero",
 "cat /proc/interrupts": "           CPU0       \n 24:          1  IO-APIC   5-edge      ACPI:Ged\n 25:          1  IO-APIC   6-edge      ACPI:Ged\n 26:          0  IO-APIC   4-edge      ttyS0\n 29:          0 PCI-MSIX-0000:00:01.0   0-edge      virtio0-config\n 30:          0 PCI-MSIX-0000:00:01.0   1-edge      virtio0-inflate\n 31:          0 PCI-MSIX-0000:00:01.0   2-edge      virtio0-deflate\n 32:         26 PCI-MSIX-0000:00:01.0   3-edge      virtio0-stats\n 33:          1 PCI-MSIX-0000:00:01.0   4-edge      virtio0-reporting_vq\n 34:          0 PCI-MSIX-0000:00:08.0   0-edge      virtio7-config\n 35:         14 PCI-MSIX-0000:00:08.0   1-edge      virtio7-input\n 36:          1 PCI-MSIX-0000:00:02.0   0-edge      virtio1-config\n 37:        750 PCI-MSIX-0000:00:02.0   1-edge      virtio1-req.0\n 38:          1 PCI-MSIX-0000:00:03.0   0-edge      virtio2-config\n 39:         72 PCI-MSIX-0000:00:03.0   1-edge      virtio2-req.0\n 40:          1 PCI-MSIX-0000:00:04.0   0-edge      virtio3-config\n 41:          8 PCI-MSIX-0000:00:04.0   1-edge      virtio3-req.0\n 42:          1 PCI-MSIX-0000:00:05.0   0-edge      virtio4-config\n 43:          8 PCI-MSIX-0000:00:05.0   1-edge      virtio4-req.0\n 44:          0 PCI-MSIX-0000:00:06.0   0-edge      virtio5-config\n 45:         79 PCI-MSIX-0000:00:06.0   1-edge      virtio5-input.0\n 46:         70 PCI-MSIX-0000:00:06.0   2-edge      virtio5-output.0\n 47:          0 PCI-MSIX-0000:00:07.0   0-edge      virtio6-config\n 48:         20 PCI-MSIX-0000:00:07.0   1-edge      virtio6-rx\n 49:        276 PCI-MSIX-0000:00:07.0   2-edge      virtio6-tx\n 50:          1 PCI-MSIX-0000:00:07.0   3-edge      virtio6-event\nNMI:          0   Non-maskable interrupts\nLOC:       4649   Local timer interrupts\nSPU:          0   Spurious interrupts\nPMI:          0   Performance monitoring interrupts\nIWI:          0   IRQ work interrupts\nRTR:          0   APIC ICR read retries\nRES:          0   Rescheduling interrupts\nCAL:          0   Function call interrupts\nTLB:          0   TLB shootdowns\nTRM:          0   Thermal event interrupts\nHYP:          2   Hypervisor callback interrupts\nERR:          0\nMIS:          0",
 "ls /sys/class/net": "eth0\nifb0\nifb1\nlo",
 "nproc": "1",
 "/home/claude/maps": "PID 521\nmain коды  0x401256\n.data      0x404060\n.bss       0x404074\nүйме       0x7ffb4c8a5010\nстек       0x7fff1a65b47f\n---- /proc/self/maps ----\n00400000-00401000 r--p 00000000 fe:00 622609                             /home/claude/maps\n00401000-00402000 r-xp 00001000 fe:00 622609                             /home/claude/maps\n00402000-00403000 r--p 00002000 fe:00 622609                             /home/claude/maps\n00403000-00404000 r--p 00002000 fe:00 622609                             /home/claude/maps\n00404000-00405000 rw-p 00003000 fe:00 622609                             /home/claude/maps\n0b1fe000-0b21f000 rw-p 00000000 00:00 0                                  [heap]\n7ffb4c600000-7ffb4c628000 r--p 00000000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c628000-7ffb4c7b0000 r-xp 00028000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c7b0000-7ffb4c7ff000 r--p 001b0000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c7ff000-7ffb4c803000 r--p 001fe000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c803000-7ffb4c805000 rw-p 00202000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c805000-7ffb4c812000 rw-p 00000000 00:00 0 \n7ffb4c8a5000-7ffb4c9a9000 rw-p 00000000 00:00 0 \n7ffb4c9b6000-7ffb4c9b8000 rw-p 00000000 00:00 0 \n7ffb4c9b8000-7ffb4c9bc000 r--p 00000000 00:00 0                          [vvar]\n7ffb4c9bc000-7ffb4c9be000 r--p 00000000 00:00 0                          [vvar_vclock]\n7ffb4c9be000-7ffb4c9c0000 r-xp 00000000 00:00 0                          [vdso]\n7ffb4c9c0000-7ffb4c9c1000 r--p 00000000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9c1000-7ffb4c9ec000 r-xp 00001000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9ec000-7ffb4c9f6000 r--p 0002c000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9f6000-7ffb4c9f8000 r--p 00036000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9f8000-7ffb4c9fa000 rw-p 00038000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7fff1a63c000-7fff1a65d000 rw-p 00000000 00:00 0                          [stack]\nffffffffff600000-ffffffffff601000 --xp 00000000 00:00 0                  [vsyscall]",
 "cat /proc/539/status": "Name:\tpython3\nState:\tR (running)\nTgid:\t539\nPid:\t539\nPPid:\t538\nVmRSS:\t    9380 kB\nThreads:\t1\nvoluntary_ctxt_switches:\t1\nnonvoluntary_ctxt_switches:\t230",
 "python3 sched_exp.py": "counts ['18038000', '18313000', '17630000']\nwall 3.041 HZ 100\npid 599 cpu_s 0.88 nonvol 227 vol 0 avg_slice_ms 3.877\npid 600 cpu_s 0.88 nonvol 228 vol 0 avg_slice_ms 3.86\npid 601 cpu_s 0.88 nonvol 226 vol 0 avg_slice_ms 3.894"
}
</script>

## 9-бөлім. Құрылғылармен жұмыс блогы

<p>
  Соңғы ішкі жүйе қалды, жабдықпен шынымен сөйлесетіні осы. Ол бірін-бірі толықтыратын үш бөліктен тұрады: енгізу-шығару интерфейсі, желі интерфейсі және драйверлер.
</p>

<div class="callout-blue">
  <strong>Драйвер</strong> деп нақты құрылғы қандай командаларды түсінетінін білетін, операциялық жүйенің сұрауларын оның тіліне және кері аударатын бағдарламаны атайды. Драйверлер әдетте C және C++ тілдерінде жазылады: жоғары деңгейлі код та, жадпен және жабдық регистрлерімен тікелей жұмыс та керек.
</div>

<p>
  Құрылғылар әртүрлі, бірақ ядро оларды ағынның үш түріне келтіреді. <strong>Блоктық енгізу-шығару</strong> өлшемі бекітілген блоктармен жұмыс істейтіннің бәріне қызмет етеді: дискілер, SSD, флешкалар, жад карталары. <strong>Символдық енгізу-шығару</strong> жеке символдар мен оқиғалар ағынына қызмет етеді: пернетақта, тінтуір, монитор, принтер, дыбыс, камера. <strong>Желілік енгізу-шығару</strong> пакеттерге қызмет етеді: Ethernet картасы, Bluetooth, модемдер, VPN интерфейстері.
</p>

<p>
  Енгізу-шығару мен желі ұқсас, бірақ тарихи қатар дамыған және схемаларда әдетте бөлек көрсетіледі: деректерінің табиғаты әртүрлі, бірінде файлдар, екіншісінде пакеттер.
</p>

<p>
  Екі жағдайды қадағалайық: перненің басылуы және желіден пакеттің келуі. Блоктармен жұмысты файлдық жүйе туралы бөлімде талдадық.
</p>

<div class="stage" id="stageIo" tabindex="0">
  <div class="stage-figure">
<svg id="io" viewBox="0 0 960 580" role="img" aria-label="Енгізу-шығарудың екі жағдайы: басылған перненің және желі пакетінің жабдықтан үзу мен драйвер арқылы қолданбаға дейінгі жолы, сондай-ақ енгізу-шығару ағындарының үш түрі">
  <style>
    #io { font-family: Helvetica, Arial, sans-serif; }
    #io .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #io .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #io .bh { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #io .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #io .lbl { font-size: 13.5px; fill: #111111; }
    #io .big { font-size: 15px; fill: #111111; }
    #io .sm { font-size: 13px; fill: #5E5850; }
    #io .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #io .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #io .dash { stroke: #5E5850; stroke-width: 1.6; fill: none; stroke-dasharray: 7 5; }
    #io .rtx { font-size: 13.5px; fill: #C30B0A; }
    #io .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #io .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #io .stripval { font-size: 14px; fill: #111111; }
    #io .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="io-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="seps">
    <text x="185" y="70" class="band" text-anchor="middle">ЖАБДЫҚ</text>
    <text x="555" y="70" class="band" text-anchor="middle">ЯДРО</text>
    <text x="855" y="70" class="band" text-anchor="middle">ҚОЛДАНБА</text>
    <line x1="330" y1="80" x2="330" y2="310" class="dash"/>
    <line x1="780" y1="80" x2="780" y2="310" class="dash"/>
  </g>

  <g data-key="kb1">
    <text x="40" y="94" class="band">1-ЖАҒДАЙ · W ПЕРНЕСІ БАСЫЛДЫ</text>
    <rect x="40" y="100" width="130" height="64" rx="8" class="bh"/>
    <text x="105" y="126" class="lbl" text-anchor="middle">W пернесі</text>
    <text x="105" y="146" class="sm" text-anchor="middle">скан-код</text>
    <line x1="170" y1="132" x2="184" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="190" y="100" width="130" height="64" rx="8" class="bh"/>
    <text x="255" y="126" class="lbl" text-anchor="middle">Чипсет</text>
    <text x="255" y="146" class="sm" text-anchor="middle">үзу</text>
  </g>

  <g data-key="kb2">
    <line x1="320" y1="132" x2="336" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="340" y="100" width="130" height="64" rx="8" class="by"/>
    <text x="405" y="126" class="lbl" text-anchor="middle">Драйвер</text>
    <text x="405" y="146" class="sm" text-anchor="middle">код → w әрпі</text>
    <line x1="470" y1="132" x2="484" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="490" y="100" width="130" height="64" rx="8" class="by"/>
    <text x="555" y="126" class="lbl" text-anchor="middle">Символдық</text>
    <text x="555" y="146" class="sm" text-anchor="middle">енгізу-шығару</text>
  </g>

  <g data-key="kb3">
    <line x1="620" y1="132" x2="634" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="640" y="100" width="130" height="64" rx="8" class="by"/>
    <text x="705" y="126" class="lbl" text-anchor="middle">Оқиға</text>
    <text x="705" y="146" class="sm" text-anchor="middle">терезе кезегіне</text>
    <line x1="770" y1="132" x2="786" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="790" y="100" width="130" height="64" rx="8" class="bx"/>
    <text x="855" y="126" class="lbl" text-anchor="middle">notes</text>
    <text x="855" y="146" class="sm" text-anchor="middle">w шығарады</text>
  </g>

  <g data-key="net1">
    <text x="40" y="224" class="band">2-ЖАҒДАЙ · ЖЕЛІДЕН ПАКЕТ КЕЛДІ</text>
    <rect x="40" y="230" width="130" height="64" rx="8" class="bh"/>
    <text x="105" y="256" class="lbl" text-anchor="middle">Пакет</text>
    <text x="105" y="276" class="sm" text-anchor="middle">желі картасы</text>
    <line x1="170" y1="262" x2="184" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="190" y="230" width="130" height="64" rx="8" class="bh"/>
    <text x="255" y="256" class="lbl" text-anchor="middle">Чипсет</text>
    <text x="255" y="276" class="sm" text-anchor="middle">үзу</text>
    <line x1="320" y1="262" x2="336" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="340" y="230" width="130" height="64" rx="8" class="by"/>
    <text x="405" y="256" class="lbl" text-anchor="middle">Драйвер</text>
    <text x="405" y="276" class="sm" text-anchor="middle">кадрды талдайды</text>
  </g>

  <g data-key="net2">
    <line x1="470" y1="262" x2="484" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="490" y="230" width="130" height="64" rx="8" class="by"/>
    <text x="555" y="256" class="lbl" text-anchor="middle">Желілік</text>
    <text x="555" y="276" class="sm" text-anchor="middle">енгізу-шығару</text>
    <line x1="620" y1="262" x2="634" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="640" y="230" width="130" height="64" rx="8" class="by"/>
    <text x="705" y="256" class="lbl" text-anchor="middle">Сокет буфері</text>
    <text x="705" y="276" class="sm" text-anchor="middle">оқушыны күтеді</text>
    <line x1="770" y1="262" x2="786" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="790" y="230" width="130" height="64" rx="8" class="bx"/>
    <text x="855" y="256" class="lbl" text-anchor="middle">Браузер</text>
    <text x="855" y="276" class="sm" text-anchor="middle">recv(), read()</text>
  </g>

  <g data-key="coal" data-only="1">
    <rect x="620" y="306" width="300" height="36" rx="7" class="br"/>
    <text x="770" y="330" class="rtx" text-anchor="middle">секундына 83 333 үзу</text>
  </g>

  <g data-key="types">
    <rect x="40" y="350" width="280" height="64" rx="9" class="by"/>
    <text x="180" y="380" class="big" text-anchor="middle">Блоктық енгізу-шығару</text>
    <text x="180" y="402" class="sm" text-anchor="middle">Block I/O Path</text>
    <text x="40" y="438" class="sm">HDD, SSD, NVMe, флешка,</text>
    <text x="40" y="458" class="sm">CD және DVD, жад картасы</text>
    <rect x="340" y="350" width="280" height="64" rx="9" class="by"/>
    <text x="480" y="380" class="big" text-anchor="middle">Символдық енгізу-шығару</text>
    <text x="480" y="402" class="sm" text-anchor="middle">Char I/O Path</text>
    <text x="340" y="438" class="sm">пернетақта, тінтуір, монитор,</text>
    <text x="340" y="458" class="sm">принтер, дыбыс, камера</text>
    <rect x="640" y="350" width="280" height="64" rx="9" class="by"/>
    <text x="780" y="380" class="big" text-anchor="middle">Желілік енгізу-шығару</text>
    <text x="780" y="402" class="sm" text-anchor="middle">Network I/O Path</text>
    <text x="640" y="438" class="sm">Ethernet картасы, Bluetooth,</text>
    <text x="640" y="458" class="sm">модемдер, VPN интерфейсі</text>
  </g>

  <rect x="40" y="490" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="517" class="striplab">ӨЛШЕУ</text>

  <g data-key="n1" data-only="1"><text x="106" y="517" class="stripval">/dev ішінде символдық құрылғылар c әрпімен, блоктық құрылғылар b әрпімен белгіленген</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="517" class="stripval">үзу процессорға ағымдағы жұмысын тастатып, драйвер өңдегішіне өткізеді</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="517" class="stripval">драйверлер C және C++ тілдерінде жазылады: абстракция да, құрылғы регистрлері де керек</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="517" class="stripval">оқиғамен не істеуді қолданба шешеді: редакторда әріп, ойында әрекет</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="517" class="stripval">/proc/interrupts ішінде үзу санауыштары әр құрылғы бойынша бөлек көрінеді</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="517" class="stripval">браузер деректі сокет буферінен recv() немесе read() шақыруымен алады</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="517" class="stripval">пернетақта секундына 10 шамасында үзу береді, 1 Гбит/с желі 83 333 үзу береді</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="517" class="stripval">өңдегішке кіру жүйелік шақырудай тұрса, бұл секундына 9,7 мс процессор уақыты</text></g>

  <text x="40" y="556" class="legend">сұр: жабдық · сары: ядро мен драйверлер · көк: қолданба · қызыл: бұлай көтеруге болмайтын жүктеме</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="seps types n1" data-focus="types">
      <div class="step-kicker">1-қадам · үш кезек</div>
      <h4>Ядро барлық құрылғыны ағынның үш түріне келтіреді</h4>
      <p>Құрылғылар өте көп, ал өңдеу ережесі үшеу: блоктарға, символдарға және пакеттерге. Компьютерде кімнің микросхемасы тұрса да, ядро әр ағынның ішінде бірдей жұмыс істейді.</p>
      <p>Айырма құрылғы файлдарының тізімінен де көрінеді: Linux-та <code>ls -l /dev</code> символдық құрылғыларды <code>c</code> әрпімен, блоктық құрылғыларды <code>b</code> әрпімен белгілейді.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 n2" data-focus="kb1">
      <div class="step-kicker">2-қадам · төменнен келген сигнал</div>
      <h4>Перне үзу тудырады</h4>
      <p>Перненің басылуы скан-кодқа айналып, чипсетке келеді. Чипсет <strong>үзу</strong> (interrupt) жібереді: бұл сигнал бойынша процессор ағымдағы жұмысын тастап, өңдегішке өтеді.</p>
      <p>Мұнда қолданба сұрамайды, құрылғы хабарлайды. Бұл жүйелік шақырудан бөлек, ядроға кірудің екінші жолы.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 n3" data-focus="kb2">
      <div class="step-kicker">3-қадам · аудару</div>
      <h4>Драйвер кодты символға айналдырады</h4>
      <p>Пернетақтадан келген санның өзі ештеңе білдірмейді: пернетақта жаймалары әртүрлі, құрылғылар әртүрлі. Драйвер дәл осы пернетақтаны біледі және жоғарыға мағынасы бар символды береді.</p>
      <p>Одан әрі ол барлық символдық құрылғыға ортақ жолға түседі, онда оқиғалар кезекке тұрады.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 n4" data-focus="kb3">
      <div class="step-kicker">4-қадам · жеткізу</div>
      <h4>Оқиға қолданбаға жетеді</h4>
      <p>Ядро оқиғаны қазір белсенді тұрған терезенің кезегіне салады. Онымен не істеуді бағдарламаның өзі шешеді: редакторда әріп шығады, ойында пернеге байланған әрекет орындалады.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 n5" data-focus="net1">
      <div class="step-kicker">5-қадам · дәл солай, бірақ желіден</div>
      <h4>Пакет желі картасына келеді</h4>
      <p>Басы дәл сондай: деректер құрылғыға түсті, чипсет үзу жіберді, процессор драйверге өтті. Драйвер кадрды талдап, мазмұнын әрі қарай береді.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 net2 n6" data-focus="net2">
      <div class="step-kicker">6-қадам · қолданбаға дейін</div>
      <h4>Деректер сокет буферінде күтіп тұр</h4>
      <p>Желі жолы талданған деректерді ашық тұрған қосылымның буферіне салады. Браузер өз циклінде кезегі келгенде оларды <code>recv()</code> немесе <code>read()</code> жүйелік шақыруымен алады.</p>
      <p>Деректер келмей тұрып сұраса, браузер «күтуде» күйіне өтеді, жоспарлағыш процессорды басқа процеске береді.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 net2 coal n7" data-focus="coal">
      <div class="step-kicker">7-қадам · ауқым айырмасы</div>
      <h4>Бұл тетік қай жерде жарамай қалады</h4>
      <p>Өте тез теру секундына он шақты басу береді. Кадрлары 1500 байттық 1 Гбит/с қосылым секундына 83 333 пакет береді, яғни оқиға сегіз мың есе көп.</p>
      <p>Өңдегішке кіру осы машинадағы жүйелік шақырудай, яғни 116 нс тұрады десек те, әр секундқа 9,7 мс процессор уақыты шығады. Бұл тек кіру, өңдеудің өзі кірмейді.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 net2 coal n8" data-focus="coal types">
      <div class="step-kicker">8-қадам · қалай түзетеді</div>
      <h4>Үзулерді біріктіреді</h4>
      <p>Әр оқиғаға бір үзу пернетақтаға жақсы келеді, бірақ желі үшін тым қымбат. Сондықтан желі драйверлері алғашқы үзуден кейін оны уақытша өшіріп, жиналған пакеттерді топтап өңдейді.</p>
      <p>Әр тетіктің жақсы жұмыс істейтін жүктеме аралығы бар. Ол аралықтан тыс жерде оны басқасына ауыстырады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  83 мың қайдан шықты. Ethernet кадры 1500 байт, яғни 12 000 бит; гигабиттік арна секундына миллиард бит өткізеді:
</p>

<div class="math-display" data-tex="\frac{10^{9}\ \text{бит/с}}{1500 \cdot 8\ \text{бит}} \;\approx\; 83\,333\ \text{кадр секундына}"></div>

<div class="term" id="tm5" data-first="ls -l /dev/vda /dev/tty /dev/null /dev/zero">
  <div class="term-head">5-консоль · құрылғылар және үзулер</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Команда енгізу"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="ls -l /dev/vda /dev/tty /dev/null /dev/zero">ls -l /dev/…</button>
    <button type="button" data-cmd="cat /proc/interrupts">cat /proc/interrupts</button>
    <button type="button" data-cmd="ls /sys/class/net">ls /sys/class/net</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">Құқықтардағы бірінші әріп құрылғының түрін білдіреді: блоктық құрылғыда <code>b</code>, символдықта <code>c</code>. Windows-та дәл соны құрылғылар менеджерінен, macOS-та System Information-нан көреді.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> құрылғы сұрау күтпей, оқиға туралы үзумен хабарлайды. Драйвер оның сигналын ядро тіліне аударады, ал ядро бәрін бірдей құрылған үш ағынға бөледі: блоктар, символдар, пакеттер.
</div>

---

## 10-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>ОЖ не үшін керек:</strong> қолданбалы бағдарламаға жабдыққа жүгінуге физикалық түрде тыйым салынған. Операциялық жүйе жалғыз делдал болады, ресурстарды қалаушылар арасында бөлетін де сол.</li>
  <li><strong>Процессордың екі режимі:</strong> 0-сақина (Kernel Mode) бәрін істей алады, 3-сақина (User Mode) ештеңе дерлік істей алмайды. 1 және 2-сақина кең тараған ОЖ-лерде қолданылмайды. Адрестік кеңістік те соған сай бөлінеді: Kernel Space және User Space.</li>
  <li><strong>Жүйелік шақыру:</strong> бағдарлама ядродан сұрайтын жалғыз қақпа. Операция нөмірі регистрге, аргументтер келесі регистрлерге салынады, содан кейін <code>syscall</code> нұсқауы орындалады. Процессор сақинаны ауыстырып, алдын ала берілген адреске секіреді. Құны шамамен 116 нс, ал кәдімгі функция шақыру 2,8 нс.</li>
  <li><strong>Пайдаланушы кеңістігі:</strong> қолданбаның да, қабықшаның да, кітапханалардың да ерекше құқығы жоқ. Қабықша бағдарламаларды <code>fork</code> және <code>exec</code> арқылы іске қосады, кітапхана тек күнделікті ұсақ жұмысты жасырады.</li>
  <li><strong>Процесс жоспарлағышы:</strong> әр процесс туралы басқару блогын сақтайды (күйі, PID, команда санауышы, регистрлер, жад, басымдық, есеп), квант береді және контексті ауыстырады. Өлшенген квант 3,87 мс, ауысу 1,22 мкс, қосымша шығын 0,03%.</li>
  <li><strong>Процесаралық байланыс:</strong> хабарлар (екі көшірме және жүйелік шақырулар, синхрондау ішінде бар) немесе ортақ жад (нөл көшірме, синхрондауды өзіңіз құрасыз). Екінші тәсіл өзара бұғатталу қаупін қосады.</li>
  <li><strong>Файлдық жүйе:</strong> файл атынан нөмірленген блоктарға дейін бес деңгей, ортасында VFS. Блок бөлінбейді, сондықтан 4200 байттық файл 8192 байт алады.</li>
  <li><strong>Жад менеджері:</strong> процесс кодқа, деректерге, үймеге, бос аймаққа және стекке бөлінеді. Жад виртуалды, 4 КиБ беттерге бөлінген, кейінге қалдырып беріледі: адрестер аралығы лезде, физикалық кадр алғаш жүгінгенде.</li>
  <li><strong>Құрылғылармен жұмыс блогы:</strong> үш ағын (блоктық, символдық, желілік) және ядро командаларын жабдық тіліне аударатын драйверлер. Жүйелік шақырудан бөлек, ядроға құрылғыдан келген үзу де алып барады.</li>
  <li><strong>Жалпы қағида:</strong> ядроның кез келген тетігінің жақсы жұмыс істейтін жүктеме аралығы бар. Миллисекундтық квант, 4 КиБ блок, әр оқиғаға бір үзу ымыра ретінде таңдалған.</li>
</ol>

<p>
  Бірінші көріністегі тік тізбекті есте сақтау ең ыңғайлы: адам, қолданба, кітапхана, жүйелік шақыру қақпасы, бес ішкі жүйе, драйвер, жабдық және кері қайтатын жауап. Қалған бөлімдер әр сатыда не болатынын талдайды. Келесі мақалада бағдарламалау тілдері туралы айтамыз: операциялық жүйелердің өзін қоса, бәрі сол тілдерде жазылған.
</p>

<p class="tiny">
  Сандар туралы. Барлық өлшеу бір машинада жасалды: Linux 6.18.44, x86-64, Intel Xeon 2,1 ГГц бір ядросы, 3,9 ГиБ жад, блогы 4096 байттық ext4 файлдық жүйесі. Шақыру мен ауысу уақыттары <code>-O2</code> параметрімен құрастырылған C тіліндегі 1–2 млн қайталаулы циклдермен алынды; үш іске қосудың медианасы берілген, іске қосулар арасындағы ауытқу 5%-дан аспады. Жоспарлағыш кванты процессор уақытын <code>/proc/PID/status</code> ішіндегі ығыстыру санына бөлу арқылы есептелді. Сандар үш мәнді цифрға дейін дөңгелектелген. Жад картасындағы адрестер бір нақты іске қосудан алынған; келесі жолы олар басқа болады, өйткені ядро аймақтарды кездейсоқ жылжытады. Консольдердегі командалар шығысы сол машинада сөзбе-сөз жазылған; <code>/proc/PID/status</code> шығысы талқыланған өрістерге дейін қысқартылған. Мақалаға Яндекстің компьютерлік ғылымдарға кіріспе хендбугындағы «Операциялық жүйе не үшін керек және қалай жұмыс істейді» бөлімі негіз болды; мысалдар, өлшеулер және схемалар осында қосылған.
</p>

<script>
(function () {
  'use strict';
  function initTerms() {
    document.querySelectorAll('.term').forEach(function (term) {
      if (term.dataset.ready === '1') return;
      var holder = document.getElementById('term-data');
      if (!holder) return;
      var data = JSON.parse(holder.textContent);
      var screen = term.querySelector('.term-screen');
      var input = term.querySelector('.term-in');
      if (!screen || !input) return;
      var known = Array.prototype.slice.call(term.querySelectorAll('.term-cmds button'))
        .map(function (b) { return b.getAttribute('data-cmd'); })
        .filter(function (c) { return c && c !== 'help'; });

      function put(cls, text) {
        var line = document.createElement('div');
        if (cls) line.className = cls;
        line.textContent = text;
        screen.appendChild(line);
        screen.scrollTop = screen.scrollHeight;
      }

      function run(raw) {
        var cmd = (raw || '').trim();
        if (!cmd) return;
        put('cmd', '$ ' + cmd);
        if (cmd === 'clear') { screen.textContent = ''; return; }
        if (cmd === 'help' || cmd === '?') {
          put('note', 'Бұл зертханада мына командалардың шығысы жазылған:');
          known.forEach(function (c) { put('note', '  ' + c); });
          put('note', 'экранды тазалайтын clear де бар');
          return;
        }
        if (Object.prototype.hasOwnProperty.call(data, cmd)) { put('', data[cmd]); return; }
        put('bad', 'bash: ' + cmd.split(' ')[0] + ': бұл команданың шығысы мұнда жазылмаған');
        put('note', 'help деп теріңіз, не бар екенін көрсетемін');
      }

      term.querySelectorAll('.term-cmds button').forEach(function (button) {
        button.addEventListener('click', function () { run(button.getAttribute('data-cmd')); });
      });
      input.addEventListener('keydown', function (event) {
        if (event.key === 'Enter') { run(input.value); input.value = ''; }
      });
      var first = term.getAttribute('data-first');
      if (first) run(first);
      term.dataset.ready = '1';
    });
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initTerms);
  else initTerms();
})();
</script>
