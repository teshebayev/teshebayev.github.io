

<p class="lead">
  Компьютердің құрылысы көрінгеннен әлдеқайда қарапайым. Ол сымдармен жалғанған бірнеше бөліктен және бір ғана процессордан тұрады. Процессор бір жұмысты шексіз қайталай береді: кезекті команданы алады, орындайды да, келесісіне көшеді.
</p>

<p>
  Бұл Python туралы мақалалар топтамасының кіріспесі. Тізімдердің, циклдердің және функциялардың қалай жұмыс істейтінін үйренбес бұрын, осының бәрі ақырында қайда барып тірелетінін білген пайдалы. Ол компьютердің аппараттық бөлігі, яғни «темірі»: ол Python туралы да, тізімдер туралы да ештеңе білмейді. Ешқандай дайындық қажет емес: ең басынан бастаймыз және барлық жерде қарапайым сөздермен түсіндіреміз.
</p>

<p>
  Жалпы көрініс шығуы үшін мұнда әр тақырып қысқаша қарастырылған. Тереңірек білгіңіз келсе, олардың әрқайсысы туралы жеке толық мақала бар, сілтемелері мәтіннің ішінде тұр.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Кірісте</span> <strong>Ештеңе қажет емес</strong>
    <p>Компьютерді қосып, бағдарламаны іске қоса алсаңыз, жеткілікті.</p>
  </div>
  <div class="contract-card">
    <span>Негізгі мысал</span> <strong>Үш жолдан тұратын бағдарлама</strong>
    <p>2 мен 5-ті қосамыз, 10-ға көбейтеміз, нәтижесін көрсетеміз.</p>
  </div>
  <div class="contract-card">
    <span>Шығыста</span> <strong>Өз сөзіңізбен айтып беру</strong>
    <p>Файл іске қосылғаннан экранда сан пайда болғанға дейін не болғанын.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>жад және деректер</span> <span><i style="background:#C29E08"></i>процессор және оның жұмысы</span> <span><i style="background:#73B222"></i>нәтиже және сыртқы әлем</span> <span><i style="background:#C30B0A"></i>күту және шығындар</span>
</div>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, сызбаның тек ашық түсті бөлігіне қараңыз. Суреттің өзі қайта салынбайды, тек ерекшеленген жері ауысады. Сызбаны шертсеңіз, пернетақтадағы көрсеткілер де жұмыс істейді.
</div>

<h2 id="part-1">1-бөлім. Компьютер қандай бөліктерден тұрады</h2>

<p>
  Корпустың ішінде әртүрлі зат көп емес. <strong>Процессор</strong> бар: есептей алатын жалғыз бөлік сол. <strong>Жедел жад</strong> (RAM) бар: ол жылдам, бірақ қуат өшкенде ішіндегінің бәрі жоғалады. <strong>Диск</strong> бар, ол қатты диск немесе SSD болады: баяуырақ, есесіне электрсіз де есте сақтайды. Және <strong>енгізу-шығару құрылғылары</strong> бар: пернетақта, тінтуір, экран, динамиктер, желі картасы.
</p>

<p>
  Осының бәрін <strong>шина</strong> жалғап тұр. Шина дегеніміз бөліктер бір-біріне адрестер мен деректерді жіберетін ортақ сымдар жиыны. Сондықтан компьютерді әртүрлі бөлшектерден жинауға болады: шина арқылы сөйлесе алса болды, екінші жақта кім тұрғаны оларға маңызды емес.
</p>

<div class="stage" id="stageParts" tabindex="0">
  <div class="stage-figure">
<svg id="cm" viewBox="0 0 960 520" role="img" aria-label="Компьютердің бөліктері: ортақ шинамен жалғанған процессор, жедел жад, диск, енгізу және шығару құрылғылары">
  <style>
    #cm { font-family: Helvetica, Arial, sans-serif; }
    #cm .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #cm .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #cm .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #cm .bus { fill: #ECE9E0; stroke: #5E5850; stroke-width: 1.5; }
    #cm .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #cm .sub { font-size: 14px; fill: #111111; }
    #cm .cap { font-size: 13px; fill: #5E5850; }
    #cm .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #cm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="cpu">
    <rect x="380" y="110" width="200" height="110" rx="10" class="by"/>
    <text x="480" y="148" class="lbl" text-anchor="middle">Процессор</text>
    <text x="480" y="174" class="sub" text-anchor="middle">CPU</text>
    <text x="480" y="200" class="cap" text-anchor="middle">есептейтін жалғыз бөлік</text>
  </g>
  <g data-key="ram">
    <rect x="90" y="110" width="200" height="110" rx="10" class="bx"/>
    <text x="190" y="148" class="lbl" text-anchor="middle">Жедел</text>
    <text x="190" y="172" class="lbl" text-anchor="middle">жад</text>
    <text x="190" y="200" class="cap" text-anchor="middle">қосулы кезде ғана сақтайды</text>
  </g>
  <g data-key="disk">
    <rect x="670" y="110" width="200" height="110" rx="10" class="bx"/>
    <text x="770" y="148" class="lbl" text-anchor="middle">Диск</text>
    <text x="770" y="174" class="sub" text-anchor="middle">HDD немесе SSD</text>
    <text x="770" y="200" class="cap" text-anchor="middle">әрқашан сақтайды</text>
  </g>
  <g data-key="bus">
    <line x1="190" y1="220" x2="190" y2="258" class="edge"/>
    <line x1="480" y1="220" x2="480" y2="258" class="edge"/>
    <line x1="770" y1="220" x2="770" y2="258" class="edge"/>
    <rect x="90" y="258" width="780" height="18" rx="6" class="bus"/>
    <line x1="250" y1="276" x2="250" y2="320" class="edge"/>
    <line x1="710" y1="276" x2="710" y2="320" class="edge"/>
    <text x="480" y="302" class="cap" text-anchor="middle">шина: бәріне ортақ сымдар</text>
  </g>
  <g data-key="io">
    <rect x="140" y="320" width="220" height="96" rx="10" class="bg"/>
    <text x="250" y="356" class="lbl" text-anchor="middle">Енгізу</text>
    <text x="250" y="384" class="cap" text-anchor="middle">пернетақта, тінтуір, микрофон</text>
    <rect x="600" y="320" width="220" height="96" rx="10" class="bg"/>
    <text x="710" y="356" class="lbl" text-anchor="middle">Шығару</text>
    <text x="710" y="384" class="cap" text-anchor="middle">экран, дыбыс, принтер</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="90" y="456" class="cap">деректер үнемі айналып жүреді: дисктен жадқа, жадтан процессорға, процессордан экранға</text>
  </g>
  <text x="90" y="496" class="legend">көк: жад пен деректер · сары: процессор · жасыл: сыртқы әлеммен байланыс</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cpu" data-focus="cpu">
      <div class="step-kicker">1-қадам · ең бастысы</div>
      <h4>Іс атқаратын жалғыз бөлік: процессор</h4>
      <p>
        Ол сандарды қоса, салыстыра және бір жерден екінші жерге көшіре алады. Компьютерде болып жатқан нәрсенің бәрі процессор кезекті команданы орындағандықтан болады. Көп деректі ол сақтай алмайды, ол үшін оған жад керек.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram" data-focus="ram">
      <div class="step-kicker">2-қадам · жұмыс үстелі</div>
      <h4>Жедел жад дәл қазір жұмыс жүріп жатқан нәрсені сақтайды</h4>
      <p>
        Ол жылдам әрі үлкен: көлемі гигабайттармен өлшенеді. Бірақ қуат өшкенде толық босап қалады. Бұл жұмыс үстелі сияқты: басында отырғанда ғана ыңғайлы.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk" data-focus="disk">
      <div class="step-kicker">3-қадам · қойма</div>
      <h4>Диск өшіп тұрғанда да есте сақтайды</h4>
      <p>
        Файлдар, бағдарламалар, фотосуреттер, операциялық жүйенің өзі: бәрі дискіде жатады. Ол жедел жадтан едәуір баяу, есесіне ештеңе жоғалтпайды. Жедел жад жұмыс үстеліне ұқсаса, диск қоймаға ұқсайды.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk io" data-focus="io">
      <div class="step-kicker">4-қадам · сыртқа ашылатын есіктер</div>
      <h4>Компьютер әлеммен енгізу-шығару құрылғылары арқылы байланысады</h4>
      <p>
        Бір жағынан сіз басқан және айтқан нәрсе кіреді. Екінші жағынан сіз көретін және еститін нәрсе шығады. Процессор үшін екеуі де келіп-кетіп жататын жай сандар.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk io bus" data-focus="bus">
      <div class="step-kicker">5-қадам · сымдар</div>
      <h4>Шина бәрін біртұтас етіп жалғайды</h4>
      <p>
        Бір сымдармен керек ұяшықтың нөмірі, екіншілерімен деректердің өзі, үшіншілерімен «оқы» немесе «дайын» сияқты қысқа сигналдар беріледі. Барлық бөлік шина арқылы сөйлесе алады, сондықтан оларды жеке-жеке ауыстыруға болады.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk io bus sum" data-focus="sum">
      <div class="step-kicker">6-қадам · толық көрініс</div>
      <h4>Деректер шеңбер бойымен жүреді</h4>
      <p>
        Бағдарлама дискіде жатады. Оны орындау үшін жедел жадқа көшіреді. Процессор сол жерден командалар мен деректерді алып, есептейді де, нәтижені экранға жібереді. Мақаланың қалған бөлігінде осы шеңбер толығырақ талданады.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> компьютерде бір есептейтін блок, қасиеттері әртүрлі екі жад және сыртқы әлеммен байланысатын құрылғылар бар, олар ортақ сымдармен жалғанған. Әр бөлік және оның неге дәл осылай құрылғаны <a href="article.html?slug=computer-architecture">«Компьютер қандай бөліктерден тұрады»</a> мақаласында толық талданған.
</div>

<hr>

<h2 id="part-2">2-бөлім. Жад неге біреу емес, бірнешеу</h2>

<p>
  Жылдам, үлкен және деректі жоғалтпайтын бір жад болса, жақсы болар еді. Бірақ ондай жад жоқ. Жад неғұрлым жылдам болса, соғұрлым қымбат және процессордың қасына соғұрлым аз сыяды. Сондықтан жадты <strong>сатылап</strong> жасайды: ядроның қасында өте жылдам жад аз ғана, ал әрірек баяу жад көп болады.
</p>

<p>
  Ең жоғарғы сатыда процессордың дәл ішіндегі <strong>регистрлер</strong> тұр. Олар бірнеше ондаған ғана, әрқайсысы бір сан сақтайды, процессор олармен лезде жұмыс істей алады. Одан төмен <strong>кэш</strong> орналасқан: бұл да процессордың ішіндегі шағын жад, оған жедел жадтың дәл қазір қолданылып жатқан бөліктерінің көшірмелері салынады. Одан төмен жедел жад, ал ең төменде диск тұр.
</p>

<div class="stage" id="stageSpeed" tabindex="0">
  <div class="stage-figure">
<svg id="sp" viewBox="0 0 960 540" role="img" aria-label="Жадтың төрт сатысы: регистрлер, кэш, жедел жад және диск, жылдамдығы мен көлемі салыстырылған">
  <style>
    #sp { font-family: Helvetica, Arial, sans-serif; }
    #sp .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #sp .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #sp .bn { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.4; }
    #sp .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #sp .sub { font-size: 13px; fill: #5E5850; }
    #sp .right { font-size: 14px; fill: #111111; }
    #sp .cap { font-size: 13px; fill: #5E5850; }
    #sp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="regs">
    <rect x="60" y="84" width="430" height="64" rx="9" class="by"/>
    <text x="76" y="112" class="lbl">Регистрлер</text>
    <text x="76" y="134" class="sub">процессор ішінде, бірнеше ондаған сан</text>
    <text x="530" y="124" class="right">лезде</text>
  </g>
  <g data-key="cache">
    <rect x="60" y="164" width="430" height="64" rx="9" class="by"/>
    <text x="76" y="192" class="lbl">Кэш</text>
    <text x="76" y="214" class="sub">дәл қазір қолданыстағының көшірмесі</text>
    <text x="530" y="204" class="right">өте жылдам</text>
  </g>
  <g data-key="ram">
    <rect x="60" y="244" width="430" height="64" rx="9" class="bx"/>
    <text x="76" y="272" class="lbl">Жедел жад</text>
    <text x="76" y="294" class="sub">гигабайттар; қуат өшсе, бәрі жоғалады</text>
    <text x="530" y="284" class="right">регистрлерден жүздеген есе баяу</text>
  </g>
  <g data-key="disk">
    <rect x="60" y="324" width="430" height="64" rx="9" class="bx"/>
    <text x="76" y="352" class="lbl">Диск</text>
    <text x="76" y="374" class="sub">терабайттар; қуатсыз да сақтайды</text>
    <text x="530" y="364" class="right">одан да мыңдаған есе баяу</text>
  </g>
  <g data-key="analogy" data-only="1">
    <rect x="60" y="410" width="840" height="60" rx="9" class="bn"/>
    <text x="76" y="436" class="cap">процессордың бір қадамын бір секунд деп алсақ, ол жедел жадтың жауабын</text>
    <text x="76" y="458" class="cap">бірнеше минут, ал дискідегі деректерді бір тәуліктен бірнеше айға дейін күтер еді</text>
  </g>
  <g data-key="moral" data-only="1">
    <text x="60" y="500" class="cap">сондықтан бағдарлама алдымен дисктен жадқа толық көшіріледі, ал жиі керегі кэште тұрады</text>
  </g>
  <text x="60" y="530" class="legend">сары: процессор ішіндегі жад · көк: сырттағы жад</text>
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
      <div class="step-kicker">1-қадам · ең жоғарғы саты</div>
      <h4>Регистрлер: процессор есептеуге қолданатын сандар</h4>
      <p>
        Процессор тек регистрлерде жатқан сандарды ғана қоса алады. Регистрлер құрылысы бойынша аз: жад есептегішке неғұрлым жақын болса, сол жерге соғұрлым аз сыяды.
      </p>
    </div>
    <div class="step-panel" data-on="regs ram" data-focus="ram">
      <div class="step-kicker">2-қадам · жұмыс үстелі</div>
      <h4>Жедел жад үлкен, бірақ алыс</h4>
      <p>
        Мұнда бүкіл бағдарлама барлық дерегімен бірге сыяды. Бірақ ол процессордың сыртында, сондықтан оған әр жүгінген сайын шинамен барып, жауап күту керек.
      </p>
    </div>
    <div class="step-panel" data-on="regs ram disk" data-focus="disk">
      <div class="step-kicker">3-қадам · қойма</div>
      <h4>Диск өте үлкен, бірақ өте баяу</h4>
      <p>
        Есесіне компьютер өшкенде дерек тек дискіде қалады. Сақтағыңыз келген нәрсенің бәрі ерте ме, кеш пе дискіге түседі, ал дәл қазір жұмыс істеп отырғаныңыздың бәрі жедел жадта жатады.
      </p>
    </div>
    <div class="step-panel" data-on="regs cache ram disk" data-focus="cache">
      <div class="step-kicker">4-қадам · ортадағы айла</div>
      <h4>Кэш жылдам мен баяудың айырмасын жасырады</h4>
      <p>
        Процессор жадтан бір сан сұрағанда, оған көрші деректермен бірге тұтас бөлік әкелінеді де, сол бөлік кэште қалады. Бағдарламалар әдетте қатар жатқан деректермен жұмыс істейді, сондықтан келесі бірнеше жүгіну тегін дерлік болады.
      </p>
    </div>
    <div class="step-panel" data-on="regs cache ram disk analogy" data-focus="analogy">
      <div class="step-kicker">5-қадам · ауқым</div>
      <h4>Сатылар арасындағы айырма өте үлкен</h4>
      <p>
        Уақытты созып көрейік: процессордың бір қадамы бір секундқа созылсын. Сонда жедел жадтың жауабы бірнеше минуттан кейін, ал дискінікі бір тәуліктен немесе бірнеше айдан кейін келеді. Бұл тек шамалардың ретін көрсететін жуық салыстыру, бірақ одан процессордың көбіне есептемей, күтіп тұратыны көрінеді.
      </p>
    </div>
    <div class="step-panel" data-on="regs cache ram disk analogy moral" data-focus="moral">
      <div class="step-kicker">6-қадам · осыдан не шығады</div>
      <h4>Осының бәрі азырақ күту үшін ойлап табылған</h4>
      <p>
        Бағдарламаны дисктен жадқа алдын ала көшіреді. Жадтың керек бөліктерін кэшке әкеледі. Есептеліп жатқан сандарды регистрлерде ұстайды. Әр саты процессор бос тұрып қалмауы үшін керек.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> әрі жылдам, әрі үлкен жад болмайды, сондықтан оны кішкентай әрі лездіктен үлкен әрі баяуға дейін сатылап жинайды. Компьютерде күрделі көрінетін нәрсенің бәрі дерлік осы сатыны айналып өту үшін ойлап табылған.
</div>

<hr>
<h2 id="part-3">3-бөлім. Процессор жедел жадпен қалай сөйлеседі</h2>

<p>
  Жедел жад нөмірленген ұяшықтардың өте ұзын қатарынан тұрады. Ұяшықтың нөмірі <strong>адрес</strong> деп аталады. Жад өзі ештеңе шешпейді: ол тек аталған адресте жатқанды бере алады немесе өзіне берілгенді сол жерге жаза алады.
</p>

<p>
  Сөйлесуді әрқашан процессор бастайды, ол сымдардың үш тобымен жүреді. Біріншісімен процессор адресті айтады. Екіншісімен деректердің өзі жүреді. Үшіншісімен қысқа сигналдар беріледі: «оқимын», «жазамын», «дайын». Сигналға бір жұп сым жетеді, онда төрт комбинация болуы мүмкін.
</p>

<div class="stage" id="stageBus" tabindex="0">
  <div class="stage-figure">
<svg id="bs" viewBox="0 0 960 526" role="img" aria-label="Процессордың жедел жадпен сөйлесуі: адрес, дерек және басқару сымдары мен төрт басқару сигналы">
  <style>
    #bs { font-family: Helvetica, Arial, sans-serif; }
    #bs .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #bs .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #bs .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #bs .cap { font-size: 13px; fill: #5E5850; }
    #bs .sig { font-size: 14px; fill: #111111; }
    #bs .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #bs .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bs-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="cpu">
    <rect x="60" y="110" width="220" height="150" rx="10" class="by"/>
    <text x="170" y="154" class="lbl" text-anchor="middle">Процессор</text>
    <text x="170" y="184" class="cap" text-anchor="middle">жадтан сан</text>
    <text x="170" y="208" class="cap" text-anchor="middle">алғысы келеді</text>
  </g>
  <g data-key="ram">
    <rect x="680" y="110" width="220" height="150" rx="10" class="bx"/>
    <text x="790" y="148" class="lbl" text-anchor="middle">Жедел</text>
    <text x="790" y="172" class="lbl" text-anchor="middle">жад</text>
    <text x="790" y="202" class="cap" text-anchor="middle">миллиардтаған ұяшық,</text>
    <text x="790" y="226" class="cap" text-anchor="middle">әрқайсысының өз нөмірі бар</text>
  </g>
  <g data-key="addr">
    <line x1="285" y1="150" x2="675" y2="150" class="edge" marker-end="url(#bs-arw)"/>
    <text x="480" y="140" class="cap" text-anchor="middle">адрес: керек ұяшықтың нөмірі</text>
  </g>
  <g data-key="ctrl">
    <line x1="285" y1="250" x2="675" y2="250" class="edge" marker-end="url(#bs-arw)"/>
    <text x="480" y="240" class="cap" text-anchor="middle">басқару: нақты не істеу керек</text>
  </g>
  <g data-key="data">
    <line x1="675" y1="200" x2="285" y2="200" class="edge" marker-end="url(#bs-arw)"/>
    <text x="480" y="190" class="cap" text-anchor="middle">деректер: ұяшықта жатқан нәрсе</text>
  </g>
  <g data-key="signals">
    <text x="60" y="320" class="sig">00: ештеңе істемейміз</text>
    <text x="60" y="348" class="sig">01: жадтан байт оқу</text>
    <text x="60" y="376" class="sig">10: жадқа байт жазу</text>
    <text x="60" y="404" class="sig">11: дайын, деректі алуға болады</text>
  </g>
  <g data-key="wait" data-only="1">
    <text x="60" y="440" class="cap">жад ұяшықты іздеп жатқанда процессор жай күтіп тұрады, оның ең жиі ісі осы</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="60" y="470" class="cap">бір сөйлесу процессордың жүздеген қадамына созылады, сондықтан ядроның қасында кэш ұстайды</text>
  </g>
  <text x="60" y="506" class="legend">сары: процессор · көк: жад · көрсеткілер: шина сымдары</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cpu ram" data-focus="cpu">
      <div class="step-kicker">1-қадам · екі әңгімелесуші</div>
      <h4>Процессор сұрайды, жад жауап береді</h4>
      <p>
        Бастама әрқашан процессордан шығады. Жад тек орындайды: өзі ештеңе бастамайды және қандай сан сақтап тұрғанын білмейді. Ол үшін бұл нөмірленген байттар ғана.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr" data-focus="addr">
      <div class="step-kicker">2-қадам · адрес</div>
      <h4>Алдымен процессор ұяшықтың нөмірін айтады</h4>
      <p>
        Ол адресті сымдарға шығарады. Бұл вокзалдағы сақтау камерасының жәшік нөмірін айтқанға ұқсайды. «Маған x айнымалысын бер» деген болмайды: тек нөмірлер бар.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals" data-focus="signals">
      <div class="step-kicker">3-қадам · команда</div>
      <h4>Содан кейін сол ұяшықпен не істеу керегін айтады</h4>
      <p>
        Басқару сымдарында <code>01</code>, яғни «оқу» комбинациясы пайда болады. Егер онда <code>10</code> тұрса, жад деректер сымдарында тұрғанды жазып алар еді. Мұндай комбинация барлығы төртеу, жадта басқа команда жоқ.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals wait" data-focus="wait">
      <div class="step-kicker">4-қадам · үзіліс</div>
      <h4>Жад іздейді, процессор күтеді</h4>
      <p>
        Керек ұяшықты іздеуге уақыт кетеді. Біз үшін бұл микросекундтың бөлігі ғана, бірақ осы уақытта процессор жүздеген команда орындап үлгерер еді. Оның уақытының көп бөлігі осылай күтумен өтеді.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals wait data" data-focus="data">
      <div class="step-kicker">5-қадам · жауап</div>
      <h4>Сан деректер сымдарымен кері келеді</h4>
      <p>
        Жад ұяшықтың мазмұнын сымдарға шығарып, <code>11</code>, яғни «дайын» сигналын береді. Процессор санды регистрге алады, енді онымен бірдеңе істеуге болады.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals wait data sum" data-focus="sum">
      <div class="step-kicker">6-қадам · қорытынды</div>
      <h4>Жадқа әр жүгіну қымбатқа түседі</h4>
      <p>
        Сондықтан жад деректі бір-бір байттан емес, бөлік-бөлігімен береді: керек санмен бірге оның көршілері де келеді. Осы бөліктер кэште қалып отырады. Осылайша бір барып-келу келесі бірнеше жүгінуде өзін ақтайды.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жадта айнымалы аттары да, типтер де жоқ, тек ұяшық нөмірлері мен байттар бар. Бүкіл алмасу үш әрекеттен тұрады: адресті айту, «оқы» немесе «жаз» деу, жауапты күту.
</div>

<hr>

<h2 id="part-4">4-бөлім. Процессордың ішінде не бар</h2>

<p>
  Сыртынан қарағанда процессор шағын жалпақ тақташа. Оның ішінде төрт нәрсе бар, бүкіл жұмысын түсіндіру үшін осы төртеуі жеткілікті.
</p>

<p>
  <strong>Регистрлер</strong>: дәл қазір есептеліп жатқан сандарға арналған бірнеше ондаған ұяшық. Олардың біреуі ерекше: ол келесі команданың адресін сақтайды және <strong>командалар санағышы</strong> деп аталады. <strong>ALU</strong>, арифметикалық-логикалық құрылғы, яғни кірістірілген калькулятор: қосады, азайтады, салыстырады. <strong>Басқару құрылғысы</strong> кезекті команданы талдап, қалғандарына не істеу керегін айтады. Және <strong>кэш</strong>, жедел жад бөліктерінің жаңағы жылдам көшірмесі.
</p>

<div class="stage" id="stageInside" tabindex="0">
  <div class="stage-figure">
<svg id="in" viewBox="0 0 960 484" role="img" aria-label="Процессордың ішкі құрылысы: регистрлер, ALU, басқару құрылғысы және кэш">
  <style>
    #in { font-family: Helvetica, Arial, sans-serif; }
    #in .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #in .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #in .bn { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.4; }
    #in .frame { fill: none; stroke: #5E5850; stroke-width: 1.5; stroke-dasharray: 8 5; }
    #in .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #in .cap { font-size: 13px; fill: #5E5850; }
    #in .mono { font-size: 14px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #in .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="regs">
    <rect x="60" y="70" width="840" height="330" rx="12" class="frame"/>
    <text x="66" y="58" class="lbl">Процессор</text>
    <rect x="90" y="110" width="280" height="180" rx="9" class="bx"/>
    <text x="230" y="142" class="lbl" text-anchor="middle">Регистрлер</text>
    <rect x="110" y="158" width="240" height="34" rx="5" class="bn"/>
    <text x="122" y="181" class="mono">AX = 7</text>
    <rect x="110" y="202" width="240" height="34" rx="5" class="bn"/>
    <text x="122" y="225" class="mono">BX = 5</text>
    <rect x="110" y="246" width="240" height="34" rx="5" class="bn"/>
    <text x="122" y="269" class="mono">IP = команда адресі</text>
  </g>
  <g data-key="alu">
    <rect x="410" y="110" width="220" height="120" rx="9" class="by"/>
    <text x="520" y="150" class="lbl" text-anchor="middle">ALU</text>
    <text x="520" y="180" class="cap" text-anchor="middle">қосады, азайтады,</text>
    <text x="520" y="202" class="cap" text-anchor="middle">көбейтеді, салыстырады</text>
  </g>
  <g data-key="ctl">
    <rect x="410" y="250" width="220" height="110" rx="9" class="by"/>
    <text x="520" y="288" class="lbl" text-anchor="middle">Басқару</text>
    <text x="520" y="316" class="cap" text-anchor="middle">команданы талдап,</text>
    <text x="520" y="338" class="cap" text-anchor="middle">нұсқау береді</text>
  </g>
  <g data-key="cache">
    <rect x="670" y="110" width="200" height="250" rx="9" class="bx"/>
    <text x="770" y="150" class="lbl" text-anchor="middle">Кэш</text>
    <text x="770" y="180" class="cap" text-anchor="middle">жедел жад</text>
    <text x="770" y="202" class="cap" text-anchor="middle">бөліктерінің көшірмесі</text>
    <text x="770" y="240" class="cap" text-anchor="middle">сыртқа сирек</text>
    <text x="770" y="262" class="cap" text-anchor="middle">шығу үшін</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="60" y="432" class="cap">регистрлер жұмыс үстелі, ALU калькулятор, басқару дирижёр, кэш қол астындағы керек қағаздар сияқты</text>
  </g>
  <text x="60" y="464" class="legend">сары: есептейтін және басқаратын бөліктер · көк: сандарды сақтайтын бөліктер</text>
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
      <div class="step-kicker">1-қадам · сандар қайда жатады</div>
      <h4>Процессор тек регистрлердегі сандармен есептейді</h4>
      <p>
        Екі санды ол екеуі де регистрде жатқанда ғана қоса алады. Қалған бөліктер сандарды сонда жеткізу және кейін алып кету үшін керек. <code>IP</code> регистрі келесі орындалатын команданың адресін сақтайды.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu" data-focus="alu">
      <div class="step-kicker">2-қадам · кім есептейді</div>
      <h4>ALU: процессор ішіндегі калькулятор</h4>
      <p>
        Оған регистрлерден екі сан беріліп, олармен не істеу керегі айтылады. Нәтижені ол қайтадан регистрге салады. Қосуды лезде дерлік орындайды, бөлуге едәуір көп уақыт кетеді.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu ctl" data-focus="ctl">
      <div class="step-kicker">3-қадам · кім басқарады</div>
      <h4>Басқару құрылғысы командаларды талдайды</h4>
      <p>
        Команда жадтан бірнеше байт түрінде келеді. Басқару құрылғысы олардың мағынасын ашады: бұл қандай операция, сандарды қайдан алу керек, нәтижені қайда салу керек. Содан кейін процессордың керек бөліктерін іске қосады.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu ctl cache" data-focus="cache">
      <div class="step-kicker">4-қадам · күтуді кім азайтады</div>
      <h4>Кэш ең жиі керек нәрсені қол астында ұстайды</h4>
      <p>
        Жадтың керек бөлігі кэште тұрса, сыртқа барудың қажеті жоқ. Бағдарламалар әдетте бір деректерді қайта-қайта пайдаланады, сондықтан кэштен табылған жағдайлар табылмағандарынан әлдеқайда көп.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu ctl cache sum" data-focus="sum">
      <div class="step-kicker">5-қадам · төрт рөл</div>
      <h4>Одан артық ештеңе білу қажет емес</h4>
      <p>
        Процессордың бүкіл жұмысы мынау: басқару құрылғысының нұсқауымен сандар регистрлер, жад және ALU арасында көшіріліп отырады. Келесі бөлімде бағдарламаның орындалуы осыдан қалай құралатынын көреміз.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процессордың ішінде төрт рөл ғана бар: сандар қайда жатады, оларды кім қосады, кім басқарады және күтуді кім азайтады. Регистрлер, шина және машиналық командалар <a href="article.html?slug=cpu-what-processor-does">«Процессор не істейді»</a> мақаласында толық талданған.
</div>

<hr>
<h2 id="part-5">5-бөлім. Процессор бағдарламаны қалай орындайды</h2>

<p>
  Үш әрекеттен тұратын шағын бағдарлама алайық: 2 мен 5-ті қосу, нәтижені 10-ға көбейту, оны экранда көрсету. Жадта ол үш команда болып жатады, әрқайсысының өз адресі бар, шартты түрде <code>0xF2</code>, <code>0xF3</code> және <code>0xF4</code> дейік.
</p>

<p>
  Процессор бағдарламаны бірден тұтас емес, бір-бір командадан орындайды және әрқайсысына төрт қадамнан тұратын бірдей айналым жұмсайды. <strong>Алу</strong>: санағыштағы адрес бойынша команданы жадтан алу. <strong>Декодтау</strong>, яғни талдау: оның нені білдіретінін түсіну. <strong>Орындау</strong>: соны істеу. <strong>Жазу</strong>: нәтижені сақтап, санағышты келесі командаға жылжыту. Содан кейін бәрі басынан басталады.
</p>

<div class="stage" id="stageExec" tabindex="0">
  <div class="stage-figure">
<svg id="ex" viewBox="0 0 960 612" role="img" aria-label="Үш командадан тұратын бағдарламаның орындалуы: регистрлер, жадтағы бағдарлама және айналымның төрт қадамы: алу, декодтау, орындау, жазу">
  <style>
    #ex { font-family: Helvetica, Arial, sans-serif; }
    #ex .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #ex .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #ex .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #ex .bn { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.4; }
    #ex .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #ex .st { font-size: 16px; fill: #111111; font-weight: 700; }
    #ex .cap { font-size: 13px; fill: #5E5850; }
    #ex .mono { font-size: 14px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; white-space: pre; }
    #ex .res { font-size: 14px; fill: #111111; }
    #ex .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="regs">
    <rect x="60" y="110" width="260" height="150" rx="9" class="bx"/>
    <text x="190" y="142" class="lbl" text-anchor="middle">Регистрлер</text>
    <rect x="80" y="162" width="220" height="38" rx="5" class="bn"/>
    <text x="92" y="187" class="mono">AX = 0</text>
    <rect x="80" y="210" width="220" height="38" rx="5" class="bn"/>
    <text x="92" y="235" class="mono">IP = 0xF2</text>
  </g>
  <g data-key="prog">
    <rect x="560" y="110" width="340" height="170" rx="9" class="bx"/>
    <text x="730" y="142" class="lbl" text-anchor="middle">Жадтағы бағдарлама</text>
    <text x="578" y="182" class="mono">0xF2  AX = 2 + 5</text>
    <text x="578" y="214" class="mono">0xF3  AX = AX * 10</text>
    <text x="578" y="246" class="mono">0xF4  AX көрсету</text>
  </g>
  <g data-key="s1">
    <rect x="60" y="330" width="200" height="90" rx="9" class="by"/>
    <text x="160" y="364" class="st" text-anchor="middle">1. Алу</text>
    <text x="160" y="388" class="cap" text-anchor="middle">IP-дегі адрестен</text>
    <text x="160" y="408" class="cap" text-anchor="middle">команданы алу</text>
  </g>
  <g data-key="s2">
    <rect x="280" y="330" width="200" height="90" rx="9" class="by"/>
    <text x="380" y="364" class="st" text-anchor="middle">2. Талдау</text>
    <text x="380" y="388" class="cap" text-anchor="middle">нақты не істеу</text>
    <text x="380" y="408" class="cap" text-anchor="middle">керегін түсіну</text>
  </g>
  <g data-key="s3">
    <rect x="500" y="330" width="200" height="90" rx="9" class="by"/>
    <text x="600" y="364" class="st" text-anchor="middle">3. Орындау</text>
    <text x="600" y="388" class="cap" text-anchor="middle">операцияны ALU</text>
    <text x="600" y="408" class="cap" text-anchor="middle">орындайды</text>
  </g>
  <g data-key="s4">
    <rect x="720" y="330" width="200" height="90" rx="9" class="bg"/>
    <text x="820" y="364" class="st" text-anchor="middle">4. Жазу</text>
    <text x="820" y="388" class="cap" text-anchor="middle">нәтиже регистрге,</text>
    <text x="820" y="408" class="cap" text-anchor="middle">IP жылжиды</text>
  </g>
  <g data-key="r1" data-only="1">
    <text x="60" y="470" class="res">бірінші айналымнан кейін: AX = 7, келесі команда 0xF3</text>
  </g>
  <g data-key="r2" data-only="1">
    <text x="60" y="498" class="res">екінші айналымнан кейін: AX = 70, келесі команда 0xF4</text>
  </g>
  <g data-key="r3" data-only="1">
    <text x="60" y="526" class="res">үшінші айналым 70 санын экранға жібереді</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="60" y="564" class="cap">процессор секундына миллиардтаған айналым жасайды, кез келген бағдарлама осылардан құралады</text>
  </g>
  <text x="60" y="596" class="legend">көк: жад пен регистрлер · сары: процессордың жұмысы · жасыл: дайын нәтиже</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="regs prog" data-focus="prog">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Бағдарламаның командалары жадта қатарынан жатады</h4>
      <p>
        Процессор үшін «файл» деген жоқ: командалар жазылған жад ұяшықтары және сол ұяшықтардың адрестері бар. <code>IP</code> регистрінде олардың біріншісінің адресі, <code>0xF2</code> жатыр.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1" data-focus="s1">
      <div class="step-kicker">2-қадам · алу</div>
      <h4>Процессор команданы санағыштағы адрестен алады</h4>
      <p>
        Бұл 3-бөлімдегі сөйлесудің дәл өзі: <code>0xF2</code> адресін айту, «оқимын» деу, жауапты күту. Кері қарай <code>AX = 2 + 5</code> командасының байттары келеді.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2" data-focus="s2">
      <div class="step-kicker">3-қадам · талдау</div>
      <h4>Басқару құрылғысы мұның қосу амалы екенін түсінеді</h4>
      <p>
        Команданың байттарынан екі санды қосып, нәтижені <code>AX</code> регистріне салу керегі белгілі болады. Процессор ALU-ды іске қосып, оған керек мәндерді береді.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3" data-focus="s3">
      <div class="step-kicker">4-қадам · орындау</div>
      <h4>ALU 2 мен 5-ті қосады</h4>
      <p>
        Бұл айналымның ең жылдам бөлігі: қосу процессордың бір қадамын ғана алады. Команданы орындаудан гөрі оны алу үшін жадқа барып-келуге әлдеқайда көп уақыт кетті.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1" data-focus="s4">
      <div class="step-kicker">5-қадам · жазу</div>
      <h4>Нәтиже регистрге түседі, санағыш әрі қарай жылжиды</h4>
      <p>
        Енді <code>AX</code> регистрінде 7 тұр, ал <code>IP</code> мәні <code>0xF3</code> адресін көрсетеді. Ешкім «келесі жолға» әдейі көшкен жоқ: келесі команда келесі адресте жатыр.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1 r2" data-focus="r2">
      <div class="step-kicker">6-қадам · екінші айналым</div>
      <h4>Көбейту үшін де сол төрт қадам</h4>
      <p>
        Процессор команданы қайтадан алады, енді <code>0xF3</code> адресінен, оны талдайды, ALU-ға береді, нәтижесін жазады. <code>AX</code> мәні 70 болады.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1 r2 r3" data-focus="r3">
      <div class="step-kicker">7-қадам · үшінші айналым</div>
      <h4>Экранда көрсету де команда</h4>
      <p>
        Процессор үшін санды экранға шығарудың қосудан ешқандай айырмасы жоқ: ол мәнді сол шинаның бойымен шығару құрылғысына береді. Әрі қарайғысы бейнекарта мен экранның ісі.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1 r2 r3 sum" data-focus="sum">
      <div class="step-kicker">8-қадам · ауқым</div>
      <h4>Айырма айналымдардың санында ғана</h4>
      <p>
        Біздің бағдарламаға үш айналым кетті. Браузерді ашуға дәл осындай триллиондаған айналым кетеді. Процессор басқа ештеңе істемейді: қосылған сәттен өшкенге дейін команданы алады, орындайды, санағышты жылжытады.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Жылдамдық қайдан шығады.</strong> Қазіргі процессор келесі айналымды бастау үшін алдыңғысының аяқталуын күтпейді: бірінші команда орындалып жатқанда, екіншісі талданып, ал үшіншісі жадтан алынып жатады. Бұл конвейер деп аталады және зауыттағы конвейер сияқты жұмыс істейді. Оған қоса процессорда әдетте бірнеше ядро бар, әрқайсысы өз айналымдарын басқаларына тәуелсіз жасайды.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процессор төрт қадамнан тұратын бір айналымды шексіз қайталайды. Калькулятордан бейнеойынға дейінгі кез келген бағдарлама осындай өте көп айналымнан тұрады.
</div>

<hr>

<h2 id="part-6">6-бөлім. Бағдарламаны іске қосқанда не болады</h2>

<p>
  Енді бәрін біріктірейік. Сіз белгішені екі рет шерттіңіз немесе терминалда команда тердіңіз. Әрі қарай бәрін <strong>операциялық жүйе</strong> істейді: Windows, macOS немесе Linux. Бұл компьютердің басты бағдарламасы: ол жадты, дискіні және процессорды басқарады, қалған бағдарламалардың бәрін іске қосады.
</p>

<div class="stage" id="stageRun" tabindex="0">
  <div class="stage-figure">
<svg id="rn" viewBox="0 0 960 444" role="img" aria-label="Бағдарламаның іске қосылу жолы: дискідегі файл, операциялық жүйе, жадтағы бағдарлама, процессор және экран">
  <style>
    #rn { font-family: Helvetica, Arial, sans-serif; }
    #rn .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #rn .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #rn .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #rn .lbl { font-size: 16px; fill: #111111; font-weight: 700; }
    #rn .cap { font-size: 13px; fill: #5E5850; }
    #rn .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #rn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="rn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="f1">
    <rect x="20" y="120" width="160" height="90" rx="9" class="bx"/>
    <text x="100" y="158" class="lbl" text-anchor="middle">Дискідегі</text>
    <text x="100" y="182" class="lbl" text-anchor="middle">файл</text>
    <text x="100" y="244" class="cap" text-anchor="middle">жай байттар жиыны</text>
  </g>
  <g data-key="f2">
    <line x1="184" y1="165" x2="206" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="210" y="120" width="160" height="90" rx="9" class="by"/>
    <text x="290" y="158" class="lbl" text-anchor="middle">Операциялық</text>
    <text x="290" y="182" class="lbl" text-anchor="middle">жүйе</text>
    <text x="290" y="244" class="cap" text-anchor="middle">табады, тексереді,</text>
    <text x="290" y="264" class="cap" text-anchor="middle">жад бөледі</text>
  </g>
  <g data-key="f3">
    <line x1="374" y1="165" x2="396" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="400" y="120" width="160" height="90" rx="9" class="bx"/>
    <text x="480" y="158" class="lbl" text-anchor="middle">Жадтағы</text>
    <text x="480" y="182" class="lbl" text-anchor="middle">бағдарлама</text>
    <text x="480" y="244" class="cap" text-anchor="middle">команда мен деректер</text>
    <text x="480" y="264" class="cap" text-anchor="middle">жұмысқа дайын</text>
  </g>
  <g data-key="f4">
    <line x1="564" y1="165" x2="586" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="590" y="120" width="160" height="90" rx="9" class="by"/>
    <text x="670" y="170" class="lbl" text-anchor="middle">Процессор</text>
    <text x="670" y="244" class="cap" text-anchor="middle">командаларды</text>
    <text x="670" y="264" class="cap" text-anchor="middle">кезекпен орындайды</text>
  </g>
  <g data-key="f5">
    <line x1="754" y1="165" x2="776" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="780" y="120" width="160" height="90" rx="9" class="bg"/>
    <text x="860" y="170" class="lbl" text-anchor="middle">Экран</text>
    <text x="860" y="244" class="cap" text-anchor="middle">нәтижені сіз көресіз</text>
  </g>
  <g data-key="explain" data-only="1">
    <text x="20" y="316" class="cap">бағдарлама дисктен тікелей орындалмайды: алдымен ол жедел жадқа толық көшіріледі</text>
  </g>
  <g data-key="watch" data-only="1">
    <text x="20" y="346" class="cap">ол жұмыс істеп тұрғанда операциялық жүйе процессорды қосулы бағдарламалардың бәріне бөліп береді</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="20" y="376" class="cap">сондықтан бағдарламаны іске қосуға тек кодыңыз емес, әрқашан операциялық жүйе де қатысады</text>
  </g>
  <text x="20" y="418" class="legend">көк: деректер · сары: жұмыс істейтін бөлік · жасыл: сырттан көрінетін нәрсе</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="f1" data-focus="f1">
      <div class="step-kicker">1-қадам · іске қосқанға дейін</div>
      <h4>Дискіде жай ғана файл жатыр</h4>
      <p>
        Іске қосқанша бұл миллиондаған басқа файлдың арасындағы байттар жиыны. Ештеңе болып жатқан жоқ және бола да алмайды: диск есептей алмайды.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2" data-focus="f2">
      <div class="step-kicker">2-қадам · жүйе іске кіріседі</div>
      <h4>Операциялық жүйе іске қосуды дайындайды</h4>
      <p>
        Ол файлды табады, оны іске қосуға болатынын тексереді, жаңа бағдарламаға жедел жадтың бір бөлігін береді және оған керек нәрсенің бәрін жүктейді.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain" data-focus="f3">
      <div class="step-kicker">3-қадам · көшу</div>
      <h4>Бағдарлама дисктен жадқа көшіріледі</h4>
      <p>
        Орындауға болатын нәрсе енді ғана пайда болады: командалар жедел жадта нақты адрестерде жатыр. Іске қосылған бағдарлама өзіне тиесілі нәрсенің бәрімен бірге <strong>процесс</strong> деп аталады.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain f4" data-focus="f4">
      <div class="step-kicker">4-қадам · жұмыс</div>
      <h4>Процессор өз айналымдарын бастайды</h4>
      <p>
        Жүйе процессорға бірінші команданың адресін айтады, әрі қарай бәрі 5-бөлімдегідей жүреді: алу, талдау, орындау, жазу. Секундына миллиондаған рет.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain f4 f5" data-focus="f5">
      <div class="step-kicker">5-қадам · нәтиже</div>
      <h4>Сан экранға жетеді</h4>
      <p>
        Бірдеңе көрсету үшін бағдарлама пиксельдерді өзі салмайды. Ол мұны операциялық жүйеден сұрайды, ал жүйе бейнекартаға жүгінеді. Файлды сақтау да, желіге сұрау жіберу де осы жолмен өтеді.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain f4 f5 watch sum" data-focus="sum">
      <div class="step-kicker">6-қадам · мұнда кім басты</div>
      <h4>Сіздің бағдарламаңыз жалғыз емес</h4>
      <p>
        Бір мезгілде ондаған процесс қосулы тұрады, ал процессорда бірнеше ғана ядро бар. Жүйе оларды жылдам ауыстырып отырады: әрқайсысына өте қысқа уақыт беріледі, содан кейін кезек келесісіне өтеді. Сондықтан бәрі бір мезгілде жұмыс істеп тұрғандай көрінеді.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> іске қосқанда бағдарлама дисктен жадқа көшіріледі, одан кейін операциялық жүйе оны үнемі қадағалап отырады. Жүйенің бұл кезде нақты не істейтіні <a href="article.html?slug=operating-system">«Операциялық жүйе не үшін керек»</a> мақаласында толық талданған.
</div>

<hr>

<h2 id="part-7">7-бөлім. Осының ішінде Python қай жерде</h2>

<p>
  Процессор тек машиналық командаларды түсінеді, олар «мына екі регистрді қос» сияқты қысқа байттық нұсқаулар. Ал сіздің Python файлыңыз мәтіннен тұрады, мәтінді процессор орындай алмайды. Демек, олардың арасында міндетті түрде бірдеңе тұруы керек.
</p>

<p>
  Ол <strong>Python интерпретаторы</strong> деп аталады, бұл <code>python</code> деген бағдарлама. <code>python program.py</code> деп тергенде сіздің бағдарламаңыз емес, интерпретатор іске қосылады; ол файлыңызды дерек ретінде алып, оқиды да, онда жазылғанды орындайды. Бұған дейін талдағанымыздың ештеңесі өзгермейді: интерпретатор кәдімгі процесс болып жұмыс істейді, ол жедел жадта жатады, ал процессор оның командаларын сол айналымдармен орындайды.
</p>

<div class="stage" id="stagePython" tabindex="0">
  <div class="stage-figure">
<svg id="py" viewBox="0 0 960 556" role="img" aria-label="Қабаттар: Python файлы, интерпретатор, машиналық командалар және процессор">
  <style>
    #py { font-family: Helvetica, Arial, sans-serif; }
    #py .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #py .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #py .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #py .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #py .cap { font-size: 13px; fill: #5E5850; }
    #py .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #py .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="py-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="f">
    <rect x="200" y="80" width="560" height="70" rx="9" class="bx"/>
    <text x="480" y="112" class="lbl" text-anchor="middle">Сіздің program.py файлыңыз</text>
    <text x="480" y="136" class="cap" text-anchor="middle">сіз жазған мәтін</text>
  </g>
  <g data-key="pyi">
    <line x1="480" y1="152" x2="480" y2="176" class="edge" marker-end="url(#py-arw)"/>
    <rect x="200" y="180" width="560" height="70" rx="9" class="by"/>
    <text x="480" y="212" class="lbl" text-anchor="middle">Python интерпретаторы</text>
    <text x="480" y="236" class="cap" text-anchor="middle">кәдімгі бағдарлама: файлыңызды оқып, онда жазылғанды орындайды</text>
  </g>
  <g data-key="mc">
    <line x1="480" y1="252" x2="480" y2="276" class="edge" marker-end="url(#py-arw)"/>
    <rect x="200" y="280" width="560" height="70" rx="9" class="by"/>
    <text x="480" y="312" class="lbl" text-anchor="middle">Машиналық командалар</text>
    <text x="480" y="336" class="cap" text-anchor="middle">процессор түсінетін жалғыз нәрсе</text>
  </g>
  <g data-key="cpu">
    <line x1="480" y1="352" x2="480" y2="376" class="edge" marker-end="url(#py-arw)"/>
    <rect x="200" y="380" width="560" height="70" rx="9" class="bg"/>
    <text x="480" y="412" class="lbl" text-anchor="middle">Процессор</text>
    <text x="480" y="436" class="cap" text-anchor="middle">оларды айналым-айналыммен орындайды</text>
  </g>
  <g data-key="note" data-only="1">
    <text x="40" y="482" class="cap">код жолыңыз бен процессор арасында тағы бір бағдарлама тұр, сондықтан Python ыңғайлы, бірақ баяулау</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="40" y="510" class="cap">топтаманың келесі мақалаларында интерпретатордың кодыңызбен нақты не істейтінін талдаймыз</text>
  </g>
  <text x="40" y="542" class="legend">көк: сіз жазған нәрсе · сары: делдал бағдарламалар · жасыл: аппараттық бөлік</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="f" data-focus="f">
      <div class="step-kicker">1-қадам · сіздің кодыңыз</div>
      <h4>Python файлында жай мәтін ғана бар</h4>
      <p>
        Оны блокнотпен ашып, оқуға болады. Компьютер үшін бұл байттармен жазылған әріптер, бос орындар және жол ауыстырулар. Файл өздігінен ештеңе істемейді.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi" data-focus="pyi">
      <div class="step-kicker">2-қадам · аудармашы</div>
      <h4>Интерпретатор файлыңызды оқып, орындайды</h4>
      <p>
        Ол мәтінді талдайды, <code>print</code> шығаруды, ал <code>+</code> қосуды білдіретінін түсінеді және әрекеттерді бірінен соң бірін орындайды. Операциялық жүйе үшін бұл браузер сияқты кәдімгі процесс.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc" data-focus="mc">
      <div class="step-kicker">3-қадам · аппараттық деңгейге дейін</div>
      <h4>Интерпретатордың өзі машиналық командалардан тұрады</h4>
      <p>
        Оны бір кезде C тілінде жазып, машиналық кодқа алдын ала аударып қойған, сондықтан ол процессормен тікелей жұмыс істей алады. Процессор сіздің кодыңызды бұрынғыдай көрмейді: ол тек интерпретатордың командаларын көреді.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc cpu" data-focus="cpu">
      <div class="step-kicker">4-қадам · таныс айналым</div>
      <h4>Әрі қарай бәрі 5-бөлімдегідей</h4>
      <p>
        Алу, талдау, орындау, жазу. Процессор Python туралы да, айнымалыларыңыз туралы да білмейді, өзіне әкелінгенді жай орындай береді.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc cpu note" data-focus="note">
      <div class="step-kicker">5-қадам · бағасы мен пайдасы</div>
      <h4>Ыңғайлылық үшін қосымша қабатпен төлейміз</h4>
      <p>
        Сіздің бір жолыңыз интерпретатордың ондаған әрекетіне және жүздеген машиналық командаға айналады. Сондықтан Python C тілінен баяу. Есесіне басқаша бір күн кететін нәрсені онда он минутта жазуға болады.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc cpu note sum" data-focus="sum">
      <div class="step-kicker">6-қадам · әрі қарай не болады</div>
      <h4>Енді тілдің өзін үйренуге болады</h4>
      <p>
        Топтаманың жалғасында айнымалылар, тізімдер, циклдер және функциялар бар. Солардан бірдеңе түсініксіз көрінсе, осы сатыны еске түсіріңіз: ең төменде бәрібір регистрлер, жад және бір айналымның төрт қадамы тұр.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> Python интерпретаторы файлыңызды оқып, онда жазылғанды орындайды. Компиляторлар мен интерпретаторлардың қайдан шыққаны <a href="article.html?slug=programming-languages">«Бағдарламалау тілдері қалай пайда болды»</a> мақаласында айтылған.
</div>

<hr>

<h2 id="part-8">8-бөлім. Нені есте сақтау керек</h2>

<ol class="end-list">
  <li><strong>Компьютер ортақ сымдармен жалғанған бірнеше бөліктен тұрады.</strong> Процессор есептейді, жедел жад ағымдағы деректі, диск тұрақты деректі сақтайды, енгізу-шығару құрылғылары сыртқы әлеммен байланыстырады.</li>
  <li><strong>Жад бірнешеу, өйткені мінсіз жад болмайды.</strong> Регистрлер, кэш, жедел жад, диск: кішкентай әрі лездіктен үлкен әрі баяуға дейін.</li>
  <li><strong>Жедел жад нөмірленген ұяшықтардан тұрады.</strong> Процессор адресті айтады, «оқы» немесе «жаз» дейді де, жауап күтеді. Бұл деңгейде айнымалы аттары енді жоқ.</li>
  <li><strong>Процессордың ішінде төрт рөл бар.</strong> Регистрлер сандарды сақтайды, ALU есептейді, басқару құрылғысы командаларды талдайды, кэш күтуді азайтады.</li>
  <li><strong>Бағдарлама төрт қадамнан тұратын айналыммен орындалады.</strong> Алу, талдау, орындау, жазу, содан кейін командалар санағышы келесі командаға жылжиды.</li>
  <li><strong>Бағдарламаны операциялық жүйе іске қосады.</strong> Ол файлды дисктен жадқа көшіреді, ресурстар бөледі, содан кейін процессорды барлық процесс арасында бөліп отырады.</li>
  <li><strong>Python осының бәрінің үстінде тағы бір бағдарлама болып жұмыс істейді.</strong> Файлыңыз ол үшін жай дерек. Сондықтан тіл ыңғайлы, бірақ C-ден баяу.</li>
  <li><strong>Процессор көбіне есептемейді, күтіп тұрады.</strong> Қосу оған ең арзанға түседі; деректерге жету қымбат.</li>
</ol>

<p>
  Мақаладан бір ғана суретті есте сақтасаңыз, ол осы айналым болсын: команданы алу, талдау, орындау, санағышты жылжыту. Қалған бөліктер осы айналымға деректі тезірек жеткізу үшін керек. Енді Python-да цикл жазғанда немесе тізім құрғанда, оның астында не болып жатқанын шамамен елестете аласыз, әрі қарай жүруге осы жеткілікті.
</p>

<p class="tiny">
  Мақала кіріспе сипатта: мысалдағы <code>0xF2</code>, <code>0xF3</code>, <code>0xF4</code> адрестері мен регистрлердің мазмұны шартты, көрнекілік үшін алынған. Жылдамдықтарды салыстыру («минуттар», «айлар») шамалардың ретін ғана көрсетеді: әр машинада сандар едәуір өзгеше болады. Дәл өлшеулер мен толық талдаулар мәтінде сілтеме берілген мақалаларда бар.
</p>
