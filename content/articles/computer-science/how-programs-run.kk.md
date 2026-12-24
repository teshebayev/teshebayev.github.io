


<p class="lead">
  <code>total += x</code> жолының өзі орындалмайды. Python компиляторы, интерпретатор циклі және процессордың өзі оны машиналық командалар ағынына айналдырады, орындалатыны сол ағын. Әр қабатта оның құны өлшеуге болатын нақты еседей өседі немесе кемиді.
</p>

<p>
  Бұл Python туралы бүкіл тармаққа тірек болатын мақала. Әрі қарай тізімдер, сөздіктер, функциялар мен модульдер туралы дербес нәрселер ретінде айтамыз, бірақ олардың әрқайсысы түптеп келгенде жадқа жүгінуге және процессор тактілеріне айналады. Кейін қайта оралмау үшін бүкіл жолды жоғарыдан төменге дейін осы жерде бір рет жүріп өтеміз.
</p>

<p>
  Бұл жолдың жеке қабаттары егжей-тегжейлі талданған: темір туралы <a href="article.html?slug=computer-architecture">«Компьютер қандай бөліктерден тұрады»</a>, операциялық жүйе туралы <a href="article.html?slug=operating-system">«Операциялық жүйе не үшін керек»</a>, ал компиляторлар мен интерпретаторлардың қайдан шыққаны туралы <a href="article.html?slug=programming-languages">«Бағдарламалау тілдері қалай пайда болды»</a> мақаласында айтылған. Мұнда біз оларды бір суретке біріктіріп, мүмкін жердің бәріне өлшенген сандарды қоямыз.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Керегі</span> <strong>Python-дағы циклді оқи білу</strong>
    <p><code>for</code>, меншіктеу және функцияның не екенін түсінсеңіз жеткілікті.</p>
  </div>
  <div class="contract-card">
    <span>Негізгі мысал</span> <strong>Он миллион санды қосу</strong>
    <p>Бір ғана цикл Python-нан векторлық командаларға дейін төрт қабатта іске қосылған.</p>
  </div>
  <div class="contract-card">
    <span>Нәтижесі</span> <strong>69 еселік айырманы түсіндіре алу</strong>
    <p>Бір итерация неге Python-да 23,34 нс, ал C-де 0,337 нс тұрады және айырма қайда кетеді.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>деректер мен құрылым</span> <span><i style="background:#C29E08"></i>операция, такт, процессордың жұмысы</span> <span><i style="background:#73B222"></i>нәтиже мен ұтыс</span> <span><i style="background:#C30B0A"></i>шығын, бос тұру, қате</span>
</div>


<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» батырмасын басып, бүкіл сызбаға бірден емес, тек жарық бөлігіне қараңыз. Блоктардың орны қадамнан қадамға өзгермейді, тек қарайтын жер ауысады. Пернетақтадағы бағыттама пернелері көрініс фокуста тұрғанда жұмыс істейді.
</div>

<div class="callout-yellow">
  <strong>Сандар қайдан алынған:</strong> әрі қарай өлшем деп аталғанның бәрі бір машинада өлшенген: бір ядролы Intel Xeon 2,1 ГГц виртуал машинасы, Linux 6.18, CPython 3.12.3, gcc 13.3.0, NumPy 2.4.4. Кэш: L1d 48 КиБ, L2 2 МиБ, линия 64 байт. Бұл машинада бір такт 0,476 нс-ке тең. Сіздің машинаңызда абсолют сандар басқа болады, ал қатынастар шамамен осындай.
</div>

## 1-бөлім. Шын мәнінде не орындалады

<p>
  Ең қарапайым бағдарламаны алайық: он миллион санды қосу.
</p>

<pre><code>def total_of(data):
    total = 0
    for x in data:
        total += x
    return total</code></pre>

<p>
  Процессор бұл мәтінді оқи алмайды. Ол байттарды оқып, солар арқылы не істеу керегін түсінеді: екі регистрді қосу, санды жадқа салу, адреске өту. Демек, мәтін мен процессордың арасында міндетті түрде біреу тұруы керек. Python-да мұндай делдал <em>екеу</em>.
</p>

<p>
  Бірінші делдал <strong>Python компиляторы</strong> деп аталады. Ол бүкіл бағдарлама іске қосылғанда бір рет емес, әр файл орындалар алдында жұмыс істейді және мәтінді машиналық командаларға емес, <strong>байткодқа</strong> аударады. Байткод деген Python авторлары ойлап тапқан, 140 командадан тұратын жеке жиын. Екінші делдал <strong>интерпретатор</strong>, басқаша айтқанда есептеу циклі. Бұл C тілінде жазылып, машиналық кодқа алдын ала компиляцияланған кәдімгі бағдарлама: ол байткодты бір-бір командадан оқып, онда жазылғанды орындайды. Осы екі рөлдің айырмашылығы <a href="article.html?slug=programming-languages">«Бағдарламалау тілдері қалай пайда болды»</a> мақаласында толық талданған; бізге мұнда бір ғана салдары маңызды: сіздің әр жолыңыз үшін екі рет төленеді.
</p>

<p>
  Байткодты өз көзіңізбен көруге болады. <code>dis</code> модулі функцияның неге айналғанын басып шығарады:
</p>

<pre><code>&gt;&gt;&gt; import dis; dis.dis(total_of)
  2           0 RESUME                   0
  3           2 LOAD_CONST               1 (0)
              4 STORE_FAST               1 (total)
  4           6 LOAD_FAST                0 (data)
              8 GET_ITER
        &gt;&gt;   10 FOR_ITER                 7 (to 28)
             14 STORE_FAST               2 (x)
  5          16 LOAD_FAST                1 (total)
             18 LOAD_FAST                2 (x)
             20 BINARY_OP               13 (+=)
             24 STORE_FAST               1 (total)
             26 JUMP_BACKWARD            9 (to 10)
  4     &gt;&gt;   28 END_FOR
  6          30 LOAD_FAST                1 (total)
             32 RETURN_VALUE</code></pre>

<p>
  Циклдің денесі 10-жолдан 26-жолға дейін: әр итерацияда орындалатын жеті опкод. <code>FOR_ITER</code> келесі элементті алады, <code>STORE_FAST</code> оны <code>x</code>-ке салады, екі <code>LOAD_FAST</code> <code>total</code> мен <code>x</code>-ті алып шығады, <code>BINARY_OP</code> қосады, <code>STORE_FAST</code> нәтижені қайта жазады, <code>JUMP_BACKWARD</code> бізді басына қайтарады. Он миллион элементке жетпіс миллион опкод келеді.
</p>

<p>
  Енді дәл сол циклді әртүрлі қабатта өлшейік. Төменде бір итерацияның (бір элементтің) уақыты берілген, он миллион элемент бойынша бес іске қосудың ең жақсысы:
</p>

<table class="shape-table">
  <tr><th>Цикл қалай жазылған</th><th>элементке нс</th><th>такт</th><th>ең жақсысынан неше есе баяу</th></tr>
  <tr><td>Python, функция ішіндегі цикл</td><td>23,34</td><td>49,0</td><td>×69</td></tr>
  <tr><td>Python, модульдің жоғарғы деңгейіндегі сол цикл</td><td>60,98</td><td>128,1</td><td>×181</td></tr>
  <tr><td>Python, кірістірілген <code>sum(data)</code></td><td>6,01</td><td>12,6</td><td>×18</td></tr>
  <tr><td>C, <code>gcc -O0</code></td><td>2,576</td><td>5,4</td><td>×7,6</td></tr>
  <tr><td>C, <code>gcc -O2</code>, векторлаусыз</td><td>1,131</td><td>2,4</td><td>×3,4</td></tr>
  <tr><td>NumPy, <code>a.sum()</code></td><td>0,42</td><td>0,9</td><td>×1,2</td></tr>
  <tr><td>C, <code>gcc -O3 -march=native</code> (векторлық командалар)</td><td>0,337</td><td>0,71</td><td>×1</td></tr>
</table>

<p>
  Бірінші жол мен соңғы жолдың арасы 69 есе, оны «Python баяу» деген сөзбен түсіндіруге болмайды. Ол бірнеше нақты себепке жіктеледі, әрқайсысы жеке алғанда түсінікті, мақаланың қалған бөлігі соларды бір-бірлеп талдайды. Екінші жолға да назар аударыңыз: функциядан модульдің жоғарғы деңгейіне көшірілген сол цикл 2,6 есе баяулайды, өйткені <code>total</code> мен <code>x</code> аттары функцияның нөмірленген ұяшықтарынан алынбайды, модуль сөздігінен ізделеді.
</p>

<p>Барлық қабатқа бірден қарайық.</p>

<div class="stage" id="stageLevels" tabindex="0">
  <div class="stage-figure">
<svg id="lv" viewBox="0 0 960 650" role="img" aria-label="total += x жолын орындаудың бес деңгейі: бастапқы мәтін, байткод, интерпретатор циклі, машиналық командалар, процессор тактілері">
  <style>
    #lv { font-family: Helvetica, Arial, sans-serif; }
    #lv .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #lv .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #lv .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #lv .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #lv .lbl { font-size: 17px; fill: #111111; }
    #lv .mono{ font-size: 13px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .mono17 { font-size: 17px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .op  { font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .arg { font-size: 12px; fill: #5E5850; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .cap { font-size: 13px; fill: #5E5850; }
    #lv .step{ font-size: 13px; fill: #244F81; font-weight: 700; }
    #lv .white { font-size: 12px; fill: #FFFFFF; font-weight: 700; }
    #lv .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <g data-key="src">
    <text x="20" y="56" class="step">1 · бастапқы</text>
    <text x="20" y="74" class="step">мәтін</text>
    <rect x="190" y="36" width="300" height="48" rx="8" class="bx"/>
    <text x="206" y="67" class="mono17">total += x</text>
    <text x="510" y="66" class="cap">.py файлыңыздың бір жолы</text>
  </g>

  <g data-key="bc">
    <text x="20" y="140" class="step">2 · байткод</text>
    <text x="20" y="158" class="step">Python</text>
    <rect x="190" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="240" y="140" class="op" text-anchor="middle">FOR_ITER</text>
    <text x="240" y="158" class="arg" text-anchor="middle">next()</text>
    <rect x="298" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="348" y="140" class="op" text-anchor="middle">STORE_FAST</text>
    <text x="348" y="158" class="arg" text-anchor="middle">x</text>
    <rect x="406" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="456" y="140" class="op" text-anchor="middle">LOAD_FAST</text>
    <text x="456" y="158" class="arg" text-anchor="middle">total</text>
    <rect x="514" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="564" y="140" class="op" text-anchor="middle">LOAD_FAST</text>
    <text x="564" y="158" class="arg" text-anchor="middle">x</text>
    <rect x="622" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="672" y="140" class="op" text-anchor="middle">BINARY_OP</text>
    <text x="672" y="158" class="arg" text-anchor="middle">+</text>
    <rect x="730" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="780" y="140" class="op" text-anchor="middle">STORE_FAST</text>
    <text x="780" y="158" class="arg" text-anchor="middle">total</text>
    <rect x="838" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="888" y="140" class="op" text-anchor="middle">JUMP_BACK</text>
    <text x="888" y="158" class="arg" text-anchor="middle">−12</text>
    <text x="190" y="192" class="cap">бір итерацияға жеті опкод · ішкі кэштерімен бірге 18 байт байткод</text>
  </g>

  <g data-key="ev">
    <text x="20" y="234" class="step">3 · цикл:</text>
    <text x="20" y="252" class="step">интерпретатор</text>
    <rect x="190" y="204" width="748" height="76" rx="8" class="bx"/>
    <text x="206" y="232" class="lbl">_PyEval_EvalFrameDefault: 140 опкодқа бір switch</text>
    <text x="206" y="260" class="cap">56 311 байт машиналық код: опкодтарды оқып, жазылғанды орындайтын бағдарлама</text>
  </g>

  <g data-key="mc">
    <text x="20" y="352" class="step">4 · машиналық</text>
    <text x="20" y="370" class="step">командалар</text>
    <rect x="190" y="300" width="748" height="124" rx="8" class="by"/>
    <text x="206" y="326" class="mono">movzbl (%r10),%eax</text>
    <text x="470" y="326" class="cap">опкод байтын алу</text>
    <text x="206" y="348" class="mono">movzbl 0x1(%r10),%r15d</text>
    <text x="470" y="348" class="cap">аргумент байтын алу</text>
    <text x="206" y="370" class="mono">mov    %rax,%r13</text>
    <text x="470" y="370" class="cap">опкод нөмірін есте сақтау</text>
    <text x="206" y="392" class="mono">mov    (%rdi,%rax,8),%rax</text>
    <text x="470" y="392" class="cap">кестеден өңдеуіш адресін табу</text>
    <text x="206" y="414" class="mono">jmp    *%rax</text>
    <text x="470" y="414" class="cap">өңдеуішке секіру</text>
    <text x="190" y="444" class="cap">бұл тек диспетчерлеу: қай опкодты орындау керегін білу үшін бес команда</text>
  </g>

  <g data-key="barp">
    <text x="20" y="480" class="step">5 · процессор</text>
    <text x="20" y="498" class="step">тактілері</text>
    <rect x="190" y="462" width="735" height="24" rx="4" fill="#3576C0"/>
    <text x="200" y="479" class="white">49 такт: Python-дағы циклдің бір итерациясы</text>
  </g>

  <g data-key="barc">
    <rect x="190" y="498" width="36" height="24" rx="4" fill="#73B222"/>
    <text x="236" y="515" class="cap">2,4 такт: C компиляторы жинаған сол итерация</text>
  </g>

  <g data-key="split">
    <rect x="190" y="546" width="12" height="12" fill="#3576C0"/>
    <text x="212" y="557" class="cap">13,3 такт: цикл механикасы (опкодты алу, өңдеуішке секіру, қайту)</text>
    <rect x="190" y="568" width="12" height="12" fill="#C29E08"/>
    <text x="212" y="579" class="cap">35,7 такт: қосудың төрт опкоды (типті тексеру, қосу, жаңа объект, сілтеме санағыштары)</text>
    <rect x="190" y="590" width="12" height="12" fill="#73B222"/>
    <text x="212" y="601" class="cap">2,4 такт: C компиляторы жинаса, бүкіл осы итерацияның құны</text>
  </g>

  <text x="20" y="636" class="legend">көк: деректер мен құрылым · сары: процессордың жұмысы · жасыл: ұтыс</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="src" data-focus="src">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Мәтін жолы әлі бағдарлама емес</h4>
      <p>
        <code>total += x</code> тек файлда бар. «Плюс тең» дегеннің не екенін бірде-бір транзистор білмейді: файлда тек UTF-8 кодтауындағы байттар жатыр.
      </p>
    </div>
    <div class="step-panel" data-on="src bc" data-focus="bc">
      <div class="step-kicker">2-қадам · компиляция</div>
      <h4>Python компиляторы жолды жеті опкодқа аударады</h4>
      <p>
        Бұл функция іске қосылғанға дейін бір рет болады. Опкодтар машиналық командалардан бөлек: оларды Python авторлары ойлап тапқан, өз нөмірлері бар, бірде-бір процессор оларды түсінбейді. Циклдің денесі 18 байт байткод алады.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev" data-focus="ev">
      <div class="step-kicker">3-қадам · опкодтарды кім орындайды</div>
      <h4>Оларды C тіліндегі кәдімгі бағдарлама оқиды</h4>
      <p>
        <code>_PyEval_EvalFrameDefault</code> функциясы циклден тұрады: кезекті опкодты алу, өңдеуішін табу, орындау, келесісіне өту. <code>libpython3.12.so</code> кітапханасында ол 56 311 байт машиналық код алады. «Python менің бағдарламамды орындап жатыр» дегенде дәл осы функция айтылады.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc" data-focus="mc">
      <div class="step-kicker">4-қадам · процессор не көреді</div>
      <h4>Байткодтан төмен нағыз машиналық код басталады</h4>
      <p>
        Бұл дизассемблерленген <code>libpython3.12.so</code> кітапханасынан алынған шын үзінді: қазір қай опкодты орындау керегін анықтап, кодтың керек бөлігіне секіретін ғана бес команда. Пайдалы жұмыс, яғни қосу, <code>jmp</code>-тан кейін басталады.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc barp" data-focus="barp">
      <div class="step-kicker">5-қадам · өлшенген баға</div>
      <h4>Бір итерацияға 49 такт</h4>
      <p>
        2,1 ГГц жиілікте элементке 23,34 наносекунд кетсе, бұл процессордың 49 такті. Ол жеті опкодқа жұмсалады, яғни опкодқа 7 такт. 49 тактіде процессор елудей қосу жасап үлгерер еді.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc barp barc" data-focus="barc">
      <div class="step-kicker">6-қадам · делдалсыз сол жұмыс</div>
      <h4>Екі қабатты да алып тастаса, 2,4 такт</h4>
      <p>
        <code>gcc -O2</code> жинаған C тіліндегі сол цикл элементке 1,131 нс жұмсайды. Компилятор цикл денесін төрт машиналық командаға айналдырды, бағдарлама мен процессордың арасында байткод жоқ.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc barp barc split" data-focus="split">
      <div class="step-kicker">7-қадам · тактілер қайда кетті</div>
      <h4>Айырманы бөліктеп өлшеуге болады</h4>
      <p>
        Бос <code>for x in data: pass</code> циклі (жеті опкодтың үшеуі) 6,32 нс, яғни 13,3 такт тұрады. Қосудың төрт опкоды оған 17,02 нс, яғни 35,7 такт үстейді. Типтерді тексеру, жаңа бүтін сан жасау және сілтеме санағыштарымен жұмыс дәл сол жерде болады, ал C нұсқасында олардың ешқайсысы жоқ.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> Python-ның C-ден баяу болатын себебі: сіздің жолыңыз бен процессордың арасында екі аудармашы тұр. Мақаланың қалған бөлігі олардың екіншісінен төменде не болатыны туралы, ал ол Python, C және кез келген басқа тіл үшін бірдей.
</div>

---

## 2-бөлім. Процессор циклі: алу, декодтау, орындау, жазу

<p>
  Python аяқталған қабатқа түсейік. C тілінде жазылған сол циклді алып, компилятордың оны неге айналдырғанын көрейік. Мұнда ешқандай делдал жоқ: процессор <code>objdump</code> басып шығарғанды байтына дейін дәл сол күйінде орындайды.
</p>

<pre><code>1300:  48 03 07        add    (%rdi),%rax    ; total += *p
1303:  48 83 c7 08     add    $0x8,%rdi      ; p++
1307:  48 39 d7        cmp    %rdx,%rdi      ; соңына жеттік пе?
130a:  75 f4           jne    1300           ; жетпесек, 12 байт артқа</code></pre>

<p>
  Төрт команда, он екі байт. Сол жақта жадтағы адрес, одан кейін байттардың өзі, содан кейін олардың адамға түсінікті жазбасы тұр. Циклдің бүкіл денесі бір <strong>кэш-линияға</strong> сыяды. Бұл жад дерек беретін 64 байттық бөлік (ол туралы 5-бөлімде толық айтылады).
</p>

<p>
  Осы командалардың кез келгенін орындау үшін процессорға үш нәрсе керек. <strong>Регистрлер</strong>: ядроның дәл ішіндегі бірнеше ондаған атаулы ұяшық, машинадағы ең жылдам жад. Мұнда <code>RAX</code> регистрі <code>total</code> жинақтауышын, <code>RDI</code> ағымдағы элементтің адресін, <code>RDX</code> массив соңының адресін сақтайды. Жеке <code>RIP</code> регистрі, яғни <strong>командалар санағышы</strong>, келесі орындалатын команданың адресін сақтайды. <strong>ALU</strong>, арифметикалық-логикалық құрылғы, қоса, салыстыра және жылжыта алады. Ал <strong>декодер</strong> команданың байттарына қарап, нақты не істеу керегін анықтайды.
</p>

<div class="callout-blue">
  <strong><code>75 f4</code> неге «12 байт артқа» дегенді білдіреді:</strong> <code>f4</code> байты таңбалы сан ретінде оқылады, яғни −12. Өту команданың басынан емес, соңынан есептеледі: <code>0x130c − 12 = 0x1300</code>. Python байткодындағы <code>JUMP_BACKWARD −12</code> дәл осыны істейді, тек ондағы «байттар» опкодтар, ал адрес <code>RIP</code>-те емес, кадрдың өрісінде сақталады.
</div>

<p>
  Әрі қарай процессор қуат қосылғаннан өшкенге дейін айналдыратын цикл басталады: <code>RIP</code>-тегі адрестен команданы алу, оны талдау, орындау, нәтижені жазу, <code>RIP</code>-ті жылжыту. Бір айналымды <code>add (%rdi),%rax</code> командасымен талдайық.
</p>

<div class="stage" id="stageDatapath" tabindex="0">
  <div class="stage-figure">
<svg id="dp" viewBox="0 0 960 580" role="img" aria-label="Процессордың деректер жолы: регистрлер, декодер, ALU, кэш, шина және код пен дерек жатқан жедел жад">
  <style>
    #dp { font-family: Helvetica, Arial, sans-serif; }
    #dp .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #dp .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #dp .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #dp .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #dp .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #dp .lbl { font-size: 17px; fill: #111111; }
    #dp .mono{ font-size: 13px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #dp .mono12 { font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #dp .cap { font-size: 13px; fill: #5E5850; }
    #dp .cap12 { font-size: 12px; fill: #5E5850; }
    #dp .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #dp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="dp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="regs">
    <rect x="20" y="58" width="560" height="440" rx="10" class="frame"/>
    <text x="26" y="48" class="lbl">Процессор</text>
    <rect x="38" y="88" width="240" height="270" rx="8" class="bx"/>
    <text x="158" y="114" class="lbl" text-anchor="middle">Регистрлер</text>
    <rect x="50" y="126" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="147" class="mono">RIP = 0x1300</text>
    <rect x="50" y="166" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="187" class="mono">RAX = 0        total</text>
    <rect x="50" y="206" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="227" class="mono">RDI = 0x…40    &amp;d[i]</text>
    <rect x="50" y="246" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="267" class="mono">RDX = 0x…      соңы</text>
    <rect x="50" y="286" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="307" class="mono">FLAGS</text>
    <text x="38" y="342" class="cap12">ең жылдам жад: бір тактіден аз</text>
  </g>

  <g data-key="dec">
    <rect x="308" y="88" width="252" height="100" rx="8" class="by"/>
    <text x="434" y="126" class="lbl" text-anchor="middle">Декодер</text>
    <text x="434" y="152" class="cap" text-anchor="middle">қандай команда, немен</text>
  </g>

  <g data-key="alu">
    <rect x="308" y="218" width="252" height="100" rx="8" class="by"/>
    <text x="434" y="256" class="lbl" text-anchor="middle">ALU</text>
    <text x="434" y="282" class="cap" text-anchor="middle">қосу, салыстыру, жылжыту</text>
  </g>

  <g data-key="cache">
    <rect x="38" y="390" width="522" height="70" rx="8" class="bx"/>
    <text x="299" y="418" class="lbl" text-anchor="middle">L1 кэші және шина интерфейсі</text>
    <text x="299" y="442" class="cap" text-anchor="middle">жад бөліктерінің ядроға ең жақын көшірмесі</text>
  </g>

  <g data-key="busA">
    <line x1="582" y1="150" x2="636" y2="150" class="edge" marker-end="url(#dp-arw)"/>
    <text x="609" y="140" class="cap12" text-anchor="middle">адрес</text>
  </g>

  <g data-key="busD">
    <line x1="636" y1="300" x2="582" y2="300" class="edge" marker-end="url(#dp-arw)"/>
    <text x="609" y="290" class="cap12" text-anchor="middle">дерек</text>
  </g>

  <g data-key="memcode">
    <rect x="640" y="58" width="300" height="440" rx="10" class="bx"/>
    <text x="790" y="48" class="lbl" text-anchor="middle">Жедел жад</text>
    <rect x="652" y="88" width="276" height="148" rx="6" class="bn"/>
    <text x="658" y="110" class="cap12">код: цикл денесі, 12 байт</text>
    <text x="658" y="134" class="mono12">0x1300  48 03 07     add (%rdi),%rax</text>
    <text x="658" y="162" class="mono12">0x1303  48 83 c7 08  add $0x8,%rdi</text>
    <text x="658" y="190" class="mono12">0x1307  48 39 d7     cmp %rdx,%rdi</text>
    <text x="658" y="218" class="mono12">0x130a  75 f4        jne 0x1300</text>
  </g>

  <g data-key="memdata">
    <rect x="652" y="266" width="276" height="140" rx="6" class="bn"/>
    <text x="658" y="288" class="cap12">дерек: 10 000 000 саннан массив</text>
    <rect x="664" y="302" width="80" height="40" rx="5" class="bg"/>
    <text x="704" y="328" class="mono" text-anchor="middle">7</text>
    <rect x="752" y="302" width="80" height="40" rx="5" class="bn"/>
    <text x="792" y="328" class="mono" text-anchor="middle">9</text>
    <rect x="840" y="302" width="80" height="40" rx="5" class="bn"/>
    <text x="880" y="328" class="mono" text-anchor="middle">11</text>
    <text x="704" y="360" class="cap12" text-anchor="middle">0x…40</text>
    <text x="792" y="360" class="cap12" text-anchor="middle">0x…48</text>
    <text x="880" y="360" class="cap12" text-anchor="middle">0x…50</text>
    <text x="658" y="388" class="cap12">әр сан 8 байт алады, бәрі қатар жатыр</text>
  </g>

  <g data-key="note" data-only="1">
    <text x="20" y="530" class="cap">циклдің бір айналымы: төрт команда, он екі байт код, элементке 2,4 такт</text>
  </g>

  <text x="20" y="562" class="legend">көк: жад пен деректер · сары: процессордың жұмысы · жасыл: қазір оқылып жатқаны</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="regs memcode memdata" data-focus="regs">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Үш регистр және жадтың екі бөлігі</h4>
      <p>
        <code>RAX</code>-та қосынды жиналады, <code>RDI</code>-да ағымдағы элементтің адресі, <code>RDX</code>-те тоқтау керек адрес жатыр. Жадта бізге керек екі бөлік бар: он екі байт код және сексен мегабайт дерек. Код пен дерек бір жадта жатады, мұндай құрылым фон Нейман архитектурасы деп аталады.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA" data-focus="memcode">
      <div class="step-kicker">2-қадам · алу</div>
      <h4>Процессор команданы RIP-тегі адрестен алады</h4>
      <p>
        <code>RIP</code> мәні <code>0x1300</code>-ге тең. Бұл адрес шинаға шығады, кері <code>48 03 07</code> байттары келеді. Іс жүзінде олар әрқашан дерлік командалар кэшінде дайын жатады: цикл денесі он екі байт, олар бір рет жүктеледі де, содан кейін миллион итерация бойы ядроның ішінде тұрады.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec" data-focus="dec">
      <div class="step-kicker">3-қадам · декодтау</div>
      <h4>Байттар әрекетке айналады</h4>
      <p>
        Декодер <code>48 03 07</code>-ні бөліктерге жіктейді: <code>48</code> префиксі 64 биттік сандармен жұмыс істейтінімізді айтады, <code>03</code> нәтижесі регистрге жазылатын қосуды білдіреді, ал <code>07</code> бірінші операнд <code>RAX</code> екенін, екіншісі <code>RDI</code>-дағы адрес бойынша <em>жадта</em> жатқанын көрсетеді.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD" data-focus="memdata">
      <div class="step-kicker">4-қадам · операнд</div>
      <h4>Екінші қосылғышты жадтан алу керек</h4>
      <p>
        Бір команданың өзі жадқа екі рет жүгінуді талап етеді: команданың өзі үшін және дерек үшін. <code>0x…40</code> адресіндегі сан шинамен ядроға келеді. Бұл қадамның ең қымбат бөлігі, кэш дәл осы үшін керек: көрші сандар бұрын жүктелген болса, жүгіну бірнеше жүз емес, бірнеше такт тұрады.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD alu" data-focus="alu">
      <div class="step-kicker">5-қадам · орындау</div>
      <h4>ALU қосады</h4>
      <p>
        Бүкіл айналымның ең арзан бөлігі арифметика екен. 64 биттік екі санды қосуға ALU бір такт жұмсайды, ал жағдай сәтті келсе, процессор бір тактіде мұндай бірнеше қосуды жасап үлгереді (бұл туралы 4-бөлімде).
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD alu" data-focus="regs">
      <div class="step-kicker">6-қадам · жазу</div>
      <h4>Нәтиже регистрге оралады, RIP жылжиды</h4>
      <p>
        <code>RAX</code>-та енді 7 тұр. <code>RIP</code> команданың ұзындығына, үш байтқа, артып, <code>0x1303</code> болады. Ешкім әдейі «келесі жолға өткен» жоқ: келесі команда келесі байттарда жазылған.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD alu note" data-focus="memcode">
      <div class="step-kicker">7-қадам · шеңбер тұйықталады</div>
      <h4>Тағы үш команда, содан кейін бәрі басынан</h4>
      <p>
        <code>add $0x8,%rdi</code> көрсеткішті келесі санға жылжытады, <code>cmp</code> оны массивтің соңымен салыстырып, жалаушаларды қояды, <code>jne</code> жалаушаларға қарап, <code>RIP</code>-ті <code>0x1300</code>-ге қайтарады. Бүкіл цикл он миллион рет қайталанған осы төрт командадан тұрады.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процессор бір айналымды шексіз қайталайды: санағыштағы адрестен команданы алу, талдау, орындау, санағышты жылжыту. Қалғанының бәрі, Python да, осы айналымның үстіне салынған.
</div>

---

## 3-бөлім. Конвейер және қате болжамның бағасы

<p>
  2-бөлімде бір айналымды толық өттік: алу, декодтау, орындау, жазу. Командаларды қатаң кезекпен орындаса, бір команда төрт такт алады, сонда 2,1 ГГц жиіліктегі процессор секундына 525 миллион команда орындар еді. Іс жүзінде ол бірнеше есе көп орындайды, өйткені төрт саты әртүрлі командамен бір мезгілде жұмыс істейді.
</p>

<p>
  Бұл <strong>конвейер</strong>, ол зауыттағы конвейер сияқты құрылған. Бірінші команда ALU-да орындалып жатқанда, екіншісі декодталып, үшіншісі жадтан алынып жатады. Бірде-бір команда жылдамдаған жоқ, бірақ <em>нәтижелер</em> әр төртінші тактіде емес, әр тактіде шыға бастайды.
</p>

<div class="callout-blue">
  <strong>Саты неге көп жасалады.</strong> Такт ең ұзақ сатыдан қысқа бола алмайды. Жұмысты төрт ұзын сатының орнына он бес қысқа сатыға бөлсе, жиілікті көтеруге болады. Процессорлар гигагерцке дәл осылай жетті. Бұл үшін не төленетіні көріністің соңғы қадамдарында көрсетілген.
</div>

<div class="stage" id="stagePipe" tabindex="0">
  <div class="stage-figure">
<svg id="pl" viewBox="0 0 960 620" role="img" aria-label="Төрт сатылы конвейер: циклдің төрт командасы алу, декодтау, орындау және жазу сатыларынан бір такт ығысумен өтеді">
  <style>
    #pl { font-family: Helvetica, Arial, sans-serif; }
    #pl .cb  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.4; }
    #pl .cy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.4; }
    #pl .cg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.4; }
    #pl .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #pl .cell{ font-size: 13px; fill: #111111; }
    #pl .hdr { font-size: 12px; fill: #5E5850; }
    #pl .cap { font-size: 13px; fill: #5E5850; }
    #pl .white { font-size: 12px; fill: #FFFFFF; font-weight: 700; }
    #pl .rdash { fill: none; stroke: #C30B0A; stroke-width: 1.6; stroke-dasharray: 6 4; }
    #pl .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <g data-key="p1">
    <text x="20" y="100" class="hdr">тактілер →</text>
    <text x="234" y="100" class="hdr" text-anchor="middle">1</text>
    <text x="326" y="100" class="hdr" text-anchor="middle">2</text>
    <text x="418" y="100" class="hdr" text-anchor="middle">3</text>
    <text x="510" y="100" class="hdr" text-anchor="middle">4</text>
    <text x="602" y="100" class="hdr" text-anchor="middle">5</text>
    <text x="694" y="100" class="hdr" text-anchor="middle">6</text>
    <text x="786" y="100" class="hdr" text-anchor="middle">7</text>
    <text x="878" y="100" class="hdr" text-anchor="middle">8</text>
    <text x="20" y="143" class="mono">add (%rdi),%rax</text>
    <rect x="190" y="116" width="88" height="44" rx="5" class="cb"/>
    <text x="234" y="143" class="cell" text-anchor="middle">Алу</text>
    <rect x="282" y="116" width="88" height="44" rx="5" class="cy"/>
    <text x="326" y="143" class="cell" text-anchor="middle">Декод.</text>
    <rect x="374" y="116" width="88" height="44" rx="5" class="cy"/>
    <text x="418" y="143" class="cell" text-anchor="middle">Орындау</text>
    <rect x="466" y="116" width="88" height="44" rx="5" class="cg"/>
    <text x="510" y="143" class="cell" text-anchor="middle">Жазу</text>
  </g>

  <g data-key="p2">
    <text x="20" y="203" class="mono">add $0x8,%rdi</text>
    <rect x="282" y="176" width="88" height="44" rx="5" class="cb"/>
    <text x="326" y="203" class="cell" text-anchor="middle">Алу</text>
    <rect x="374" y="176" width="88" height="44" rx="5" class="cy"/>
    <text x="418" y="203" class="cell" text-anchor="middle">Декод.</text>
    <rect x="466" y="176" width="88" height="44" rx="5" class="cy"/>
    <text x="510" y="203" class="cell" text-anchor="middle">Орындау</text>
    <rect x="558" y="176" width="88" height="44" rx="5" class="cg"/>
    <text x="602" y="203" class="cell" text-anchor="middle">Жазу</text>
  </g>

  <g data-key="p3">
    <text x="20" y="263" class="mono">cmp %rdx,%rdi</text>
    <rect x="374" y="236" width="88" height="44" rx="5" class="cb"/>
    <text x="418" y="263" class="cell" text-anchor="middle">Алу</text>
    <rect x="466" y="236" width="88" height="44" rx="5" class="cy"/>
    <text x="510" y="263" class="cell" text-anchor="middle">Декод.</text>
    <rect x="558" y="236" width="88" height="44" rx="5" class="cy"/>
    <text x="602" y="263" class="cell" text-anchor="middle">Орындау</text>
    <rect x="650" y="236" width="88" height="44" rx="5" class="cg"/>
    <text x="694" y="263" class="cell" text-anchor="middle">Жазу</text>
  </g>

  <g data-key="p4">
    <text x="20" y="323" class="mono">jne 0x1300</text>
    <rect x="466" y="296" width="88" height="44" rx="5" class="cb"/>
    <text x="510" y="323" class="cell" text-anchor="middle">Алу</text>
    <rect x="558" y="296" width="88" height="44" rx="5" class="cy"/>
    <text x="602" y="323" class="cell" text-anchor="middle">Декод.</text>
    <rect x="650" y="296" width="88" height="44" rx="5" class="cy"/>
    <text x="694" y="323" class="cell" text-anchor="middle">Орындау</text>
    <rect x="742" y="296" width="88" height="44" rx="5" class="cg"/>
    <text x="786" y="323" class="cell" text-anchor="middle">Жазу</text>
  </g>

  <g data-key="thr">
    <text x="20" y="372" class="cap">бірінші нәтиже 4-тактіде дайын, әрі қарай әр тактіде бір нәтиже</text>
    <text x="20" y="394" class="cap">конвейерсіз бұл төрт команда 16 такт, конвейермен 7 такт алады</text>
  </g>

  <g data-key="deep">
    <text x="20" y="422" class="cap">нақты x86-да саты төртеу емес, 15–20: қысқа сатылар жиілікті көтеруге мүмкіндік береді</text>
  </g>

  <g data-key="br" data-only="1">
    <rect x="460" y="290" width="376" height="56" rx="7" class="rdash"/>
    <text x="20" y="450" class="cap">соңғы команда өту: ол орындалмайынша, келесі команданы қайдан алу керегі белгісіз</text>
  </g>

  <g data-key="flush" data-only="1">
    <rect x="20" y="468" width="360" height="26" rx="4" fill="#C30B0A"/>
    <text x="30" y="486" class="white">≈17 такт қате болжамнан босқа кетті</text>
  </g>

  <g data-key="nums">
    <text x="20" y="524" class="cap">сұрыпталған деректер: элементке 1,20 такт, болжағыш қателеспейді дерлік</text>
    <text x="20" y="546" class="cap">кездейсоқ деректер: элементке 9,84 такт, өтулердің жартысына жуығы қате болжанған</text>
    <text x="20" y="568" class="cap">бір қате болжамның айыбы: (9,84 − 1,20) ÷ 0,5 ≈ 17 такт</text>
  </g>

  <text x="20" y="600" class="legend">көк: алу · сары: декодтау мен орындау · жасыл: нәтижені жазу · қызыл: шығын</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="p1" data-focus="p1">
      <div class="step-kicker">1-қадам · бір команда</div>
      <h4>Төрт саты, төрт такт</h4>
      <p>
        <code>add (%rdi),%rax</code> қабаттасусыз осылай орындалады: команда жадтан алынған сәттен нәтиже регистрге түскенге дейін төрт такт. Әр саты уақыттың төрттен үшінде бос тұрады.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2" data-focus="p2">
      <div class="step-kicker">2-қадам · қабаттасу</div>
      <h4>Екінші команда бір такт кейін кіреді</h4>
      <p>
        Бірінші команда алу сатысынан кеткен бойда саты босайды, оған келесісін кіргізуге болады. Бірінші команда соңына жеткенше ешкім күтпейді.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4" data-focus="p3 p4">
      <div class="step-kicker">3-қадам · конвейер толды</div>
      <h4>Төртінші тактіде барлық саты бірден жұмыс істейді</h4>
      <p>
        Төртінші такт: бірінші команда нәтижесін жазады, екіншісі орындалады, үшіншісі декодталады, төртіншісі алынады. Процессор бір мезгілде төрт командамен жұмыс істеп тұр.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr" data-focus="thr">
      <div class="step-kicker">4-қадам · бұл не берді</div>
      <h4>Он алты тактінің орнына жеті такт</h4>
      <p>
        Бір команданың кідірісі бұрынғыдай қалды: төрт такт. Өзгергені <em>өткізу қабілеті</em>: конвейер толғаннан кейін процессор әр тактіде бір команданы аяқтайды. C-дегі цикліміз төрт командаға 2,4 такт жұмсайды, яғни бір тактіде бір командадан көп орындайды, бірақ бұл туралы келесі бөлімде.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr deep" data-focus="deep">
      <div class="step-kicker">5-қадам · тереңдік</div>
      <h4>Шын мәнінде саты саны 15–20</h4>
      <p>
        Төрт саты оқу сызбасы үшін алынған. Нақты x86-да олар он бес пен жиырманың арасында, бір мезгілде жүздеген команда өңделіп жатады. Конвейер неғұрлым терең болса, жиілік соғұрлым жоғары бола алады әрі қате соғұрлым қымбатқа түседі.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr deep br" data-focus="br">
      <div class="step-kicker">6-қадам · қай жерде бұзылады</div>
      <h4>Өту қайда барарын білмейді</h4>
      <p>
        Команданы алу үшін оның адресі керек. Ал <code>jne</code>-ден кейінгі адрес салыстыру нәтижесіне байланысты, ол тек орындау сатысында дайын болады. Күтуге болмайды: конвейер босап қалады. Сондықтан процессор <strong>болжайды</strong>: бұл өтудің бұрын немен аяқталғанын есте сақтап, болжанған адрестегі командаларды алдын ала тартады.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr deep br flush nums" data-focus="nums">
      <div class="step-kicker">7-қадам · қатенің бағасы</div>
      <h4>Қате болжам шамамен 17 такт тұрады</h4>
      <p>
        Болжам қате болса, конвейерге кіріп үлгергеннің бәрі тасталады. Өлшем: <code>if a[i] &gt;= 128</code> шарты бар цикл бір массивпен элементке массив сұрыпталған болса 1,20 такт, араластырылған болса 9,84 такт жұмсайды. Дерек, жұмыс, кэш бірдей. Айырма тек өтудің қаншалықты болжамды екенінде.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Осы екі саннан бір қате болжамның бағасын да табуға болады. Сұрыпталған массивте өту әрқашан дерлік дұрыс болжанады, араластырылғанда шамамен элементтердің жартысында қате болады, ал артық уақыт толығымен осы қателерге кетеді:
</p>

<div class="math-display" data-tex="\text{айып} \approx \frac{9{,}84 - 1{,}20}{0{,}5} \approx 17\ \text{такт}"></div>

<p>
  Он жеті такт шамамен конвейердің тереңдігіне тең: босқа кіргені анықталғанға дейін оған сонша команда кіріп үлгереді.
</p>

<p>
  Бір ғана <code>if</code>-тің кесірінен болатын сегіз еселік айырма кәдімгі бағдарламаларда кездеседі. Интерпретатордың неге қымбат екенінің бір себебі де осы жерде көрінеді. 1-бөлімдегі бес команданы еске түсіріңіз: интерпретатор циклі <code>jmp *%rax</code> командасымен, яғни регистрде есептелген адреске өтумен аяқталады. Оның қайда секіретіні келесі қай опкод кездескеніне байланысты, ал бағдарламаңыздағы опкодтар кез келген ретпен келеді. Мұндай өту құрылысының өзінен нашар болжанады, әрі бұл біздің циклде жетпіс миллион рет қайталанады.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процессордың жылдам болатын себебі: ол ондаған командамен бір мезгілде жұмыс істейді. Болжауға келмейтін өтулердің оған соншалық қымбатқа түсетіні де осыдан.
</div>

---

## 4-бөлім. Бір тактіде бір командадан көп

<p>
  3-бөлімде конвейер бір тактіде бір команда беретінін есептедік. C-дегі цикліміз одан жылдам: төрт команда 2,4 тактіде, яғни бір тактіде 1,7 команда. Демек, орындау сатысы біреу емес.
</p>

<p>
  Қазіргі ядро <strong>суперскаляр</strong>: оның бірнеше орындау құрылғысы бар, әрқайсысы өз ісін атқарады. Екі-үш сумматор, жеке көбейту құрылғысы, жеке бөлу құрылғысы, жадты оқу мен жазуға арналған бірнеше порт. Кезекте әртүрлі құрылғы керек ететін және деректері бойынша бір-біріне тәуелсіз командалар қатар тұрса, олар орындауға бір мезгілде кетеді.
</p>

<p>
  «Тәуелсіз» деген шартты тікелей өлшеммен тексерейік. Миллион саннан тұратын бір массив, бірдей қосу саны, айырма тек неше жинақтауышқа қосатынымызда:
</p>

<pre><code>// бір тізбек: әр қосу алдыңғысын күтеді
for (i = 0; i &lt; n; i++) s += a[i];                → элементке 1,41 такт

// төрт тәуелсіз тізбек
for (i = 0; i &lt; n; i += 4) {
    s0 += a[i];   s1 += a[i+1];
    s2 += a[i+2]; s3 += a[i+3];
}                                                  → элементке 0,67 такт</code></pre>

<p>
  Жұмыс көлемі бірдей, уақыт екі есе аз. Бірінші жағдайда алдыңғы қосу дайын болмайынша, процессор келесі қосуды бастай алмайды: олардың жинақтауышы ортақ. Екінші жағдайда төрт тәуелсіз тізбек бар, сондықтан сумматорлар параллель жұмыс істейді.
</p>

<p>
  Суперскалярлықтың екінші салдары <strong>кезектен тыс орындау</strong> деп аталады. Командалардың құны әртүрлі: бұл машинада бүтін сандарды қосу 1,48 такт, көбейту 1,50, ал бүтін санды бөлу 7,46 такт алады. Процессор ретті сақтаса, бөлу бәрін тоқтатып қояр еді. Оның орнына ол күтіп тұрған командалар терезесінен операндтары дайын болғандарын алып, бөлу есептеліп жатқанда соларды іске қосады. Бұл кезде <em>нәтижелердің</em> реті сақталады, сондықтан бағдарлама ауысуды байқамайды.
</p>

<div class="stage" id="stageOoO" tabindex="0">
  <div class="stage-figure">
<svg id="oo" viewBox="0 0 960 616" role="img" aria-label="Командалар терезесі, бірнеше орындау порты, қосудың тәуелсіз тізбектері және төрт жұп санды қосатын векторлық команда">
  <style>
    #oo { font-family: Helvetica, Arial, sans-serif; }
    #oo .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #oo .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #oo .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #oo .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #oo .lbl { font-size: 17px; fill: #111111; }
    #oo .cell{ font-size: 14px; fill: #111111; }
    #oo .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #oo .cap { font-size: 13px; fill: #5E5850; }
    #oo .cap12 { font-size: 12px; fill: #5E5850; }
    #oo .big { font-size: 20px; fill: #111111; }
    #oo .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #oo .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="oo-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="queue">
    <rect x="20" y="90" width="230" height="280" rx="8" class="bx"/>
    <text x="135" y="118" class="lbl" text-anchor="middle">Командалар терезесі</text>
    <text x="32" y="148" class="mono">load  a[i]   → r1</text>
    <text x="32" y="174" class="mono">add   r1     → s0</text>
    <text x="32" y="200" class="mono">load  a[i+1] → r2</text>
    <text x="32" y="226" class="mono">add   r2     → s1</text>
    <text x="32" y="252" class="mono">div   r3, r4</text>
    <text x="32" y="278" class="mono">load  a[i+2] → r5</text>
    <text x="32" y="304" class="mono">add   r5     → s2</text>
    <text x="20" y="392" class="cap12">ядро жүздеген команда алға қарайды</text>
  </g>

  <g data-key="ports">
    <rect x="300" y="100" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="132" class="cell" text-anchor="middle">Сумматор 1</text>
    <rect x="300" y="168" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="200" class="cell" text-anchor="middle">Сумматор 2</text>
    <rect x="300" y="236" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="268" class="cell" text-anchor="middle">Жадты оқу</text>
    <rect x="300" y="304" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="336" class="cell" text-anchor="middle">Бөлгіш</text>
    <line x1="252" y1="230" x2="296" y2="230" class="edge" marker-end="url(#oo-arw)"/>
  </g>

  <g data-key="ilp">
    <text x="570" y="120" class="cap">бір тәуелді тізбек: элементке 1,41 такт</text>
    <rect x="570" y="128" width="254" height="22" rx="4" fill="#C30B0A"/>
    <text x="570" y="180" class="cap">төрт тәуелсіз тізбек: 0,67 такт</text>
    <rect x="570" y="188" width="121" height="22" rx="4" fill="#73B222"/>
  </g>

  <g data-key="slow">
    <text x="570" y="252" class="cap">бүтін сандарды қосу: 1,48 такт</text>
    <text x="570" y="274" class="cap">бүтін сандарды көбейту: 1,50 такт</text>
    <text x="570" y="296" class="cap">бүтін сандарды бөлу: 7,46 такт</text>
    <text x="570" y="318" class="cap">квадрат түбір: 5,99 такт</text>
    <text x="570" y="346" class="cap12">баяу команда қалғандарын тежемейді</text>
  </g>

  <g data-key="simd">
    <rect x="20" y="420" width="920" height="112" rx="8" class="by"/>
    <text x="30" y="458" class="big">A</text>
    <rect x="60" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="105" y="456" class="mono" text-anchor="middle">2</text>
    <rect x="158" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="203" y="456" class="mono" text-anchor="middle">4</text>
    <rect x="256" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="301" y="456" class="mono" text-anchor="middle">6</text>
    <rect x="354" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="399" y="456" class="mono" text-anchor="middle">8</text>
    <text x="30" y="494" class="big">B</text>
    <rect x="60" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="105" y="492" class="mono" text-anchor="middle">1</text>
    <rect x="158" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="203" y="492" class="mono" text-anchor="middle">3</text>
    <rect x="256" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="301" y="492" class="mono" text-anchor="middle">5</text>
    <rect x="354" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="399" y="492" class="mono" text-anchor="middle">7</text>
    <text x="466" y="478" class="big" text-anchor="middle">=</text>
    <rect x="500" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="550" y="474" class="mono" text-anchor="middle">3</text>
    <rect x="608" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="658" y="474" class="mono" text-anchor="middle">7</text>
    <rect x="716" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="766" y="474" class="mono" text-anchor="middle">11</text>
    <rect x="824" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="874" y="474" class="mono" text-anchor="middle">15</text>
    <text x="60" y="520" class="cap12">vpaddq (%rax),%ymm0,%ymm0: бір команда 64 биттік сандардың төрт жұбын қосады</text>
  </g>

  <g data-key="simdnum">
    <text x="20" y="556" class="cap">векторлық командалы C циклі: элементке 0,337 нс, яғни 0,71 такт, санға бір тактіден аз</text>
  </g>

  <g data-key="pynote" data-only="1">
    <text x="20" y="578" class="cap">Python циклінде мұндай мүмкіндік жоқ: әр опкод алдыңғысының нәтижесіне тәуелді</text>
  </g>

  <text x="20" y="604" class="legend">сары: процессордың жұмысы · жасыл: ұтыс · қызыл: күтуден болған шығын</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="queue" data-focus="queue">
      <div class="step-kicker">1-қадам · жұмыс қоры</div>
      <h4>Процессор әлдеқайда алға қарайды</h4>
      <p>
        Командалар түскен ретімен бір-бірлеп орындалмайды. Олар терезеге (жүздеген командаға арналған буферге) түседі, ядро ол жерде олардың бәрін бірден көріп, келесі қайсысын іске қосуды таңдай алады.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports" data-focus="ports">
      <div class="step-kicker">2-қадам · бірнеше құрылғы</div>
      <h4>Ядроның ішінде бірнеше орындаушы бар</h4>
      <p>
        Екі сумматор, жадты оқитын жеке құрылғы, жеке бөлгіш. Командалар бір-біріне тәуелсіз болса, терезеден оларға бір тактіде бірнеше команда таратуға болады.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp" data-focus="ilp">
      <div class="step-kicker">3-қадам · бәрін тәуелділік шешеді</div>
      <h4>Тәуелсіз тізбектер екі есе жылдам</h4>
      <p>
        Ортақ жинақтауышқа қосатын бір тізбек элементке 1,41 такт жұмсайды: әр қосу алдыңғысын күтеді. Төрт тәуелсіз жинақтауыш 0,67 такт береді. Бұл бір тактіде бір қосудан көп, ал код ұзара түскен.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow" data-focus="slow">
      <div class="step-kicker">4-қадам · әртүрлі баға</div>
      <h4>Бөлу қосудан бес есе қымбат</h4>
      <p>
        Бұл машинада өлшенген өткізу қабілеті: бүтін сандарды қосу мен көбейту бір жарым тактідей, бүтін санды бөлу 7,46, түбір 5,99 такт. Кезектен тыс орындау бір баяу команда конвейерді тоқтатпауы үшін керек: қалғандары оны басып озады.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow simd" data-focus="simd">
      <div class="step-kicker">5-қадам · тағы бір тәсіл</div>
      <h4>Бір команда төрт қосу жасайды</h4>
      <p>
        Ені 256 бит <code>ymm</code> регистрлеріне 64 биттік төрт сан сыяды. <code>vpaddq</code> командасы оларды бірден жұп-жұбымен қосады. Бұл <strong>SIMD</strong>: бір команда, көп дерек. Массив бойынша қарапайым циклді көргенде компилятор мұндай командаларды өзі қояды.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow simd simdnum" data-focus="simdnum">
      <div class="step-kicker">6-қадам · өлшем</div>
      <h4>Бір санға 0,71 такт</h4>
      <p>
        <code>-O3 -march=native</code> жалауларымен жиналған сол қосу циклі элементке 0,337 нс жұмсайды, ал векторлаусыз 1,131 нс. Бір санға бір тактіден аз уақыт кетеді.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow simd simdnum pynote" data-focus="pynote">
      <div class="step-kicker">7-қадам · Python неден құр қалады</div>
      <h4>Интерпретатор жылдамдауға мүмкіндік бермейді</h4>
      <p>
        Баяу команданы басып озу немесе төрт санды бірден қосу үшін әрі қарай не болатынын алдын ала білу керек. Интерпретатор циклінде әр опкод қайда секіруді алдыңғысы орындалғаннан кейін ғана шешеді, сондықтан командалар терезесін толтыратын ештеңе жоқ.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-blue">
  <strong>Мұның «процессор разрядтылығына» қатысы қандай?</strong> 64 биттік процессор былай аталатын себебі: оның кәдімгі регистрлері мен адрестерінің ені 64 бит, ол бір ретте сегіз байт жылжытады және өте көп жадты адрестей алады. Векторлық регистрлердің бұл санға қатысы жоқ, олар кеңірек: 128, 256 немесе 512 бит. Сонымен «64 биттік» деген атау машиналық сөздің негізгі енін сипаттайды, ал бір команданың қанша дерекке тие алатынын шектемейді.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процессордың өнімділігі ол бір мезгілде қанша тәуелсіз жұмыс таба алатынына байланысты. Әр қадамы алдыңғысын күтетін код кез келген темірде баяу орындалады.
</div>

---

## 5-бөлім. Жад: процессор неге көбіне күтіп тұрады

<p>
  Процессордың командаларды қалай орындайтынын талдадық, бірақ әр жерде дерек оның қолының астында деп үнсіз қабылдадық. Іс жүзінде көбіне олай емес.
</p>

<p>
  Ядрода бірнеше ондаған регистр бар, оларға бірнеше жүз байт сыяды. Қалғанының бәрі жедел жадта жатыр, оған жету қымбат. Өлшеп көрейік: бағдарлама массивті кездейсоқ ауыстыру бойынша аралайды, сондықтан келесі адресті болжау мүмкін емес, әр жүгінуді шынымен күтуге тура келеді.
</p>

<table class="shape-table">
  <tr><th>Жұмыс жиынының өлшемі</th><th>Бір жүгіну, нс</th><th>Такт</th><th>Деректер қайда жатыр</th></tr>
  <tr><td>8–48 КиБ</td><td>1,76–1,78</td><td>3,7</td><td>бірінші деңгейлі кэш</td></tr>
  <tr><td>64 КиБ</td><td>2,91</td><td>6,1</td><td>L1-ден асып кетті</td></tr>
  <tr><td>1 МиБ</td><td>7,04</td><td>14,8</td><td>екінші деңгейлі кэш</td></tr>
  <tr><td>2 МиБ</td><td>12,52</td><td>26,3</td><td>L2 шекарасы</td></tr>
  <tr><td>16 МиБ</td><td>42,97</td><td>90,2</td><td>иерархия бойынша әрі қарай</td></tr>
  <tr><td>256 МиБ</td><td>151,47</td><td>318,1</td><td>іс жүзінде жедел жад</td></tr>
</table>

<p>
  Үш жүз он сегіз такт. Осы уақытта процессор бес жүз қосу жасап үлгерер еді. Өнімділік туралы бүкіл тақырыптың басты ережесі осыдан шығады: <strong>процессор уақытының көбінде есептемейді, деректерді күтеді</strong>. Әрі қарай сипатталғанның бәрі осы күтуге қарсы ойлап табылған.
</p>

<p>
  Бірінші амал <strong>кэш</strong> деп аталады: ядроның дәл ішіндегі шағын әрі жылдам жад, оған жедел жадтың жақында пайдаланылған бөліктері жиналады. Екінші амал: кэш жеке байттармен емес, 64 байттық <strong>линиялармен</strong> жұмыс істейді. Бір сан сұрадыңыз, ал бүкіл линия жеті көршісімен бірге келді. Келесі операцияңыз көрші санға жүгінсе, қайта төлеудің қажеті жоқ.
</p>

<p>
  Мұның қаншалықты көмектесетіні бір жолмен есептеледі. Кэштен табылу үлесі <span class="math-inline" data-tex="p"></span> болса, орташа жүгіну құны
</p>

<div class="math-display" data-tex="T = p \cdot T_{L1} + (1-p) \cdot T_{\text{RAM}}"></div>

<p>
  <span class="math-inline" data-tex="T_{L1} = 3{,}7"></span> және <span class="math-inline" data-tex="T_{\text{RAM}} = 318"></span> такт болғанда, 95 % жағдайда кэштен табылу бір жүгінуге 19,4 такт береді, ал 99 % болса 6,8 такт. Тіпті 99 % кезінде де орташа уақыттың жартысына жуығы кэштен табылмаған жалғыз пайызға кетеді.
</p>

<p>
  Линия өлшемінің дәл осындай екені өлшемнен көрінеді. 64 мегабайттан бір рет өтеміз, тек қадамы өзгереді:
</p>

<table class="shape-table">
  <tr><th>Аралау қадамы</th><th>Оқылған байт</th><th>Өту уақыты</th></tr>
  <tr><td>16 байт</td><td>4 194 304</td><td>8,72 мс</td></tr>
  <tr><td>32 байт</td><td>2 097 152</td><td>5,99 мс</td></tr>
  <tr><td>64 байт</td><td>1 048 576</td><td>2,39 мс</td></tr>
  <tr><td>128 байт</td><td>524 288</td><td>2,31 мс</td></tr>
  <tr><td>256 байт</td><td>262 144</td><td>1,58 мс</td></tr>
</table>

<p>
  64-тен 128-ге өткенге назар аударыңыз: екі есе аз байтқа тиеміз, ал уақыт өзгермейді. Одан әрі, 256 байттан бастап, уақыт қайтадан азая бастайды. Демек, осы жерге дейін оқылған байттар үшін емес, жеткізілген линиялар үшін төледік, азырақ төлеу үшін линияларды тұтас аттап өте бастау керек болды.
</p>

<div class="callout-blue">
  <strong>Тегіс бөлік неге 64-ке емес, 128-ге дейін созылады.</strong> Мұнда линия дәл 64 байт, бұл <code>/sys/devices/system/cpu/cpu0/cache</code> ішінде де жазылған. Бірақ қатарынан оқығанда Intel процессорлары «керек болып қалар» деп линияларды жұп-жұбымен тартады. Сондықтан массивті аралағанда төлейтін нақты үлесіңіз 128 байтқа тең.
</div>

<p>
  Енді осыны Python-мен байланыстырайық. <code>[2, 4, 6, 8, 10]</code> тізімі сандардың өзін сақтамайды. Бұл сан-объектілерге нұсқайтын <em>көрсеткіштер</em> массиві, әр объект үймеде (heap) бөлек жатады және 28 байт алады. Тізімдегі он миллион сан 76,3 МиБ көрсеткіш пен 267 МиБ объект алады; осындай бір тізімі бар процесс 392 МиБ алады, ал сол массив C-де 80 МБ алар еді. Тізімнің өзі қалай құрылғаны <a href="article.html?slug=lists">«Тізімдерге кіріспе»</a> мақаласында талданған; мұнда тек санға жету бір емес, екі рет жадқа жүгінуді қажет ететіні маңызды.
</p>

<div class="stage" id="stageMem" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 680" role="img" aria-label="Жад кідірістерінің баспалдағы, 64 байттық кэш-линия және шашыраған объектілерге көрсеткіштер массиві ретіндегі Python тізімі">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #mm .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #mm .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #mm .lbl { font-size: 17px; fill: #111111; }
    #mm .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #mm .cap { font-size: 13px; fill: #5E5850; }
    #mm .cap12 { font-size: 12px; fill: #5E5850; }
    #mm .row { font-size: 13px; fill: #111111; }
    #mm .white { font-size: 12px; fill: #FFFFFF; font-weight: 700; }
    #mm .edge{ stroke: #3576C0; stroke-width: 1.4; fill: none; }
    #mm .redge{ stroke: #C30B0A; stroke-width: 1.4; fill: none; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="mm-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <g data-key="ladder">
    <text x="20" y="52" class="lbl">Бір жүгіну неше такт тұрады</text>
    <text x="20" y="95" class="row">регистрлер</text>
    <rect x="280" y="76" width="8" height="28" rx="3" fill="#73B222"/>
    <text x="298" y="95" class="cap">бір тактіден аз: олар ядроның ішінде</text>
    <text x="20" y="135" class="row">L1 · 48 КиБ</text>
    <rect x="280" y="116" width="166" height="28" rx="3" fill="#3576C0"/>
    <text x="290" y="135" class="white">3,7 такт</text>
    <text x="20" y="175" class="row">L2 · 2 МиБ</text>
    <rect x="280" y="156" width="355" height="28" rx="3" fill="#3576C0"/>
    <text x="290" y="175" class="white">26,3 такт</text>
    <text x="20" y="215" class="row">16 МиБ</text>
    <rect x="280" y="196" width="485" height="28" rx="3" fill="#C29E08"/>
    <text x="290" y="215" class="white">90,2 такт</text>
    <text x="20" y="255" class="row">256 МиБ</text>
    <rect x="280" y="236" width="620" height="28" rx="3" fill="#C30B0A"/>
    <text x="290" y="255" class="white">318,1 такт: бұл енді жедел жад</text>
    <text x="280" y="284" class="cap12">жолақ ұзындығы логарифмдік шкалада</text>
  </g>

  <g data-key="line">
    <text x="20" y="330" class="lbl">Жад байт емес, 64 байттық линия береді</text>
    <text x="20" y="374" class="row">линия</text>
    <rect x="280" y="350" width="76" height="36" rx="4" class="bg"/>
    <text x="318" y="374" class="mono" text-anchor="middle">d[0]</text>
    <rect x="360" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="398" y="374" class="mono" text-anchor="middle">d[1]</text>
    <rect x="440" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="478" y="374" class="mono" text-anchor="middle">d[2]</text>
    <rect x="520" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="558" y="374" class="mono" text-anchor="middle">d[3]</text>
    <rect x="600" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="638" y="374" class="mono" text-anchor="middle">d[4]</text>
    <rect x="680" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="718" y="374" class="mono" text-anchor="middle">d[5]</text>
    <rect x="760" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="798" y="374" class="mono" text-anchor="middle">d[6]</text>
    <rect x="840" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="878" y="374" class="mono" text-anchor="middle">d[7]</text>
    <text x="280" y="406" class="cap12">бір сан сұралды, сегізі де келді</text>
  </g>

  <g data-key="linenum" data-only="1">
    <text x="20" y="434" class="cap">қадам 64 байт: бір өту 2,39 мс; қадам 128 байт: 2,31 мс, оқитынымыз екі есе аз болса да</text>
  </g>

  <g data-key="pylist">
    <text x="20" y="478" class="lbl">Мұның Python тізіміне тиетіні</text>
    <text x="20" y="520" class="row">тізім</text>
    <rect x="280" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="318" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="360" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="398" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="440" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="478" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="520" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="558" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="600" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="638" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="680" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="718" y="520" class="mono" text-anchor="middle">→</text>
    <text x="20" y="598" class="row">объектілер</text>
    <rect x="280" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="318" y="598" class="mono" text-anchor="middle">2</text>
    <rect x="360" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="398" y="598" class="mono" text-anchor="middle">4</text>
    <rect x="440" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="478" y="598" class="mono" text-anchor="middle">6</text>
    <rect x="520" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="558" y="598" class="mono" text-anchor="middle">8</text>
    <rect x="600" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="638" y="598" class="mono" text-anchor="middle">10</text>
    <rect x="680" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="718" y="598" class="mono" text-anchor="middle">12</text>
    <text x="780" y="520" class="cap12">76,3 МиБ көрсеткіш</text>
    <text x="780" y="598" class="cap12">267 МиБ объект</text>
  </g>

  <g data-key="seq" data-only="1">
    <line x1="318" y1="532" x2="318" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="398" y1="532" x2="398" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="478" y1="532" x2="478" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="558" y1="532" x2="558" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="638" y1="532" x2="638" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="718" y1="532" x2="718" y2="572" class="edge" marker-end="url(#mm-arw)"/>
  </g>

  <g data-key="shuf" data-only="1">
    <line x1="318" y1="532" x2="558" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="398" y1="532" x2="318" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="478" y1="532" x2="718" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="558" y1="532" x2="398" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="638" y1="532" x2="638" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="718" y1="532" x2="478" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
  </g>

  <g data-key="pynum" data-only="1">
    <text x="20" y="632" class="cap">реттелген тізім қосындысы элементке 6,03 нс, араластырылғаны 32,62 нс: объектілер де, жауап та сол</text>
  </g>

  <text x="20" y="664" class="legend">көк: деректер мен құрылым · жасыл: сұралғаны · сары мен қызыл: күтудің өсетін бағасы</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="ladder" data-focus="ladder">
      <div class="step-kicker">1-қадам · баспалдақ</div>
      <h4>Төрт тактіден үш жүзге дейін</h4>
      <p>
        Жұмыс жиыны 48 КиБ-қа сыйып тұрғанда жүгіну 3,7 такт тұрады. Екі мегабайтта бұл 26 такт. 256 мегабайтта 318 такт. Бағдарлама үнемі бір массивті аралайды, тек оның өлшемі өзгереді.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line" data-focus="line">
      <div class="step-kicker">2-қадам · линия</div>
      <h4>Алмасу бірлігі: 64 байт</h4>
      <p>
        Бір санға сұрау бүкіл линияны, яғни 64 биттік сегіз санды өзімен бірге әкеледі. Сондықтан массивті қатарынан аралау тегін дерлік: бірінші санға толық бағасын төлейсіз, келесі жетеуіне ештеңе төлемейсіз.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum" data-focus="linenum">
      <div class="step-kicker">3-қадам · тексеру</div>
      <h4>Байттарға емес, линияларға төлейміз</h4>
      <p>
        Аралау қадамын 64 байттан 128 байтқа өсіргенде екі есе аз дерек оқи бастадық, ал өту уақыты бұрынғыдай, 2,3 мс болып қалды. Демек, біз оқылған байттар үшін төлемейміз.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist" data-focus="pylist">
      <div class="step-kicker">4-қадам · Python тізімі</div>
      <h4>Сандар массиві емес, көрсеткіштер массиві</h4>
      <p>
        Тізімнің өзінде тек адрестер жатыр. Сандар үймеде 28 байттық жеке объектілер болып сақталады. Екі санды қосу үшін алдымен көрсеткішті, содан кейін ол нұсқаған объектіні оқу керек: бір емес, екі жүгіну.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist seq" data-focus="seq">
      <div class="step-kicker">5-қадам · жол болғанда</div>
      <h4>Қатарынан жасалған объектілер қатар жатады</h4>
      <p>
        <code>list(range(10_000_000))</code> сандарды бірінен соң бірін жасайды, ал аллокатор оларды дәл 32 байт сайын орналастырады. Тізімді ретімен аралау жадты ретімен аралауға сәйкес келеді, сондықтан линиялар пайдаңызға жұмыс істейді.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist shuf" data-focus="shuf">
      <div class="step-kicker">6-қадам · жол болмағанда</div>
      <h4>Тізімді араластырамыз: объектілер орнында қалады</h4>
      <p>
        <code>random.shuffle</code> объектілерді емес, көрсеткіштерді ауыстырады. Тізім де, объектілер де, қосынды да сол. Тек жад бойымен секіретін ретіміз өзгерді.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist shuf pynum" data-focus="pynum">
      <div class="step-kicker">7-қадам · өлшенген айырма</div>
      <h4>Сол деректер 5,4 есе баяу</h4>
      <p>
        Реттелген тізімде элементке 6,03 нс, араластырылғанда 32,62 нс. Python-ның бірде-бір жолы өзгерген жоқ, өзгергені локальдық. Кэштің бар екеніне көз жеткізудің ең арзан жолы осы.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> бағдарламаның жылдамдығын әрқашан дерлік операциялар саны емес, жадқа қандай ретпен тиетіні анықтайды. Керекті нәрселерді қатар қоятын деректер құрылымы оларды үймеге шашып тастайтын құрылымнан операция саны бірдей болса да озады.
</div>

---

## 6-бөлім. Бірнеше ядро және бір жад

<p>
  Ядро біреу болғанда кэш жұмысты жай ғана жылдамдататын: ол жадтың бір бөлігінің көшірмесі, ол туралы басқа ешкім білмейді. Ядро екеу болған бойда көшірме де екеу болады, бұрын болмаған сұрақ туады: бір ядро өз мәнін өзгертсе, ал екіншісі бұдан хабарсыз болса, не істеу керек.
</p>

<p>
  Процессор неғұрлым көп болса, өнімділік соғұрлым жоғары болатындай көрінеді. Іс жүзінде параллельдіктен түсетін ұтысты ядролардың өзара хабарласу құны оңай жеп қояды. Бұрын барлық процессор бір ортақ шинада отырып, оны кезекпен иеленетін: біреуі сөйлейді, қалғандары күтеді. Қазір оларды кристалл ішіндегі желі байланыстырады, бірақ ереже сол: <strong>кез келген ортақ өзгермелі дерек трафик тудырады</strong>, оған неғұрлым жиі тисе, трафик соғұрлым көп.
</p>

<p>
  Кэштердің өзара келісу ережесі <strong>когеренттілік</strong> деп аталады. Әр кэштегі әр линияның белгісі бар: ол линия күйінің көршілердегі дәл сондай линияның күйіне қатысын көрсетеді. Белгілердің классикалық жиыны төрт күйдің бас әріптері бойынша <strong>MESI</strong> деп аталады.
</p>

<div class="stage" id="stageCores" tabindex="0">
  <div class="stage-figure">
<svg id="mc" viewBox="0 0 960 610" role="img" aria-label="Өз кэші бар екі ядро, ортақ шина және жедел жад; MESI протоколы бойынша кэш-линияның күйлері">
  <style>
    #mc { font-family: Helvetica, Arial, sans-serif; }
    #mc .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mc .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #mc .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mc .br  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #mc .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #mc .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #mc .lbl { font-size: 17px; fill: #111111; }
    #mc .mono{ font-size: 13px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #mc .cap { font-size: 13px; fill: #5E5850; }
    #mc .st  { font-size: 14px; fill: #111111; font-weight: 700; }
    #mc .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #mc .redge{ stroke: #C30B0A; stroke-width: 2; fill: none; }
    #mc .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <g data-key="cores">
    <rect x="40" y="58" width="380" height="222" rx="10" class="frame"/>
    <text x="230" y="86" class="lbl" text-anchor="middle">1-ядро</text>
    <rect x="60" y="102" width="340" height="158" rx="8" class="bx"/>
    <text x="230" y="128" class="cap" text-anchor="middle">L1 кэші · 64 байттық бір линия</text>
    <rect x="80" y="144" width="300" height="44" rx="5" class="bn"/>
    <text x="230" y="172" class="mono" text-anchor="middle">counter</text>
    <rect x="540" y="58" width="380" height="222" rx="10" class="frame"/>
    <text x="730" y="86" class="lbl" text-anchor="middle">2-ядро</text>
    <rect x="560" y="102" width="340" height="158" rx="8" class="bx"/>
    <text x="730" y="128" class="cap" text-anchor="middle">L1 кэші · сол линия</text>
    <rect x="580" y="144" width="300" height="44" rx="5" class="bn"/>
    <text x="730" y="172" class="mono" text-anchor="middle">counter</text>
  </g>

  <g data-key="bus">
    <line x1="230" y1="280" x2="230" y2="322" class="edge"/>
    <line x1="730" y1="280" x2="730" y2="322" class="edge"/>
    <line x1="120" y1="322" x2="840" y2="322" class="edge"/>
    <text x="480" y="312" class="cap" text-anchor="middle">ядролар мен жад арасындағы ортақ шина</text>
  </g>

  <g data-key="ram">
    <line x1="480" y1="322" x2="480" y2="358" class="edge"/>
    <rect x="340" y="358" width="280" height="80" rx="8" class="bx"/>
    <text x="480" y="388" class="lbl" text-anchor="middle">Жедел жад</text>
    <text x="480" y="414" class="mono" text-anchor="middle">counter = 0</text>
  </g>

  <g data-key="c1E" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="bg"/>
    <text x="230" y="227" class="st" text-anchor="middle">Exclusive · counter = 0</text>
  </g>
  <g data-key="c1S" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="230" y="227" class="st" text-anchor="middle">Shared · counter = 0</text>
  </g>
  <g data-key="c1M" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="bg"/>
    <text x="230" y="227" class="st" text-anchor="middle">Modified · counter = 1</text>
  </g>
  <g data-key="c1S2" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="230" y="227" class="st" text-anchor="middle">Shared · counter = 1</text>
  </g>
  <g data-key="c2S" data-only="1">
    <rect x="580" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="730" y="227" class="st" text-anchor="middle">Shared · counter = 0</text>
  </g>
  <g data-key="c2I" data-only="1">
    <rect x="580" y="204" width="300" height="34" rx="5" class="br"/>
    <text x="730" y="227" class="st" text-anchor="middle">Invalid: көшірме ескірген</text>
  </g>
  <g data-key="c2S2" data-only="1">
    <rect x="580" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="730" y="227" class="st" text-anchor="middle">Shared · counter = 1</text>
  </g>

  <g data-key="traffic" data-only="1">
    <path d="M 250 296 C 400 262, 560 262, 710 296" class="redge" marker-end="url(#mc-arw)"/>
    <text x="480" y="348" class="cap" text-anchor="middle">жаңа мән жадтан емес, басқа кэштен келеді</text>
  </g>

  <g data-key="mesi">
    <text x="40" y="480" class="cap">Modified: линия өзгерген, өзгеріс жадқа әлі жетпеген</text>
    <text x="40" y="502" class="cap">Exclusive: жадпен бірдей, басқа ешкімде жоқ</text>
    <text x="40" y="524" class="cap">Shared: жадпен бірдей, көршілерде көшірмелері бар</text>
    <text x="40" y="546" class="cap">Invalid: көшірме жарамсыз, оқығанда кэштен табылмайды</text>
  </g>

  <g data-key="note" data-only="1">
    <text x="40" y="576" class="cap">ортақ айнымалыға әр жазу көршілердің көшірмесін жояды: ортақ өзгермелі күйдің бағасы осы</text>
  </g>

  <text x="40" y="602" class="legend">көк: құрылым · сары: келісілетін күй · жасыл: линия өзінікі · қызыл: жарамсыз</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="cores bus ram" data-focus="cores">
      <div class="step-kicker">1-қадам · бастапқы жағдай</div>
      <h4>Екі ядро, екі кэш, бір жад</h4>
      <p>
        Жадта <code>counter</code> айнымалысы жатыр. Әр ядроның кэші өзінікі: физикалық тұрғыда бұл ядроның өз ішіндегі жеке жад, екінші ядро оған қарамайды.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1E" data-focus="c1E">
      <div class="step-kicker">2-қадам · бірінші оқу</div>
      <h4>Exclusive: көшірме тек менде</h4>
      <p>
        1-ядро <code>counter</code>-ді оқыды: линия оның кэшіне келіп, <em>Exclusive</em> деп белгіленді. Мәні жадпен бірдей, көшірмесі бар көрші жоқ. Бұл ең қолайлы күй: мұндай линияға ешкіммен келіспей жаза беруге болады.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1S c2S" data-focus="c2S">
      <div class="step-kicker">3-қадам · екінші оқу</div>
      <h4>Shared: көшірме екеу болды</h4>
      <p>
        Енді сол айнымалыны 2-ядро оқиды. Екі линия да <em>Shared</em> күйіне өтеді: мәндері бір-бірімен де, жадпен де бірдей. Бәрі тек оқып тұрғанда бәрі тегін: ортақ деректі қанша ядро болса да бір мезгілде оқи алады.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1M c2I" data-focus="c1M">
      <div class="step-kicker">4-қадам · жазу</div>
      <h4>Біреуінде Modified, қалғандарының бәрінде Invalid</h4>
      <p>
        1-ядро <code>counter += 1</code> орындайды. Линияны өзгертпес бұрын ол мұны шина арқылы жариялауға міндетті, сонда 2-ядроның көшірмесі <em>Invalid</em> деп белгіленеді. Жадта әлі нөл тұр: жаңа мән тек бірінші ядроның кэшінде.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1S2 c2S2 traffic" data-focus="traffic">
      <div class="step-kicker">5-қадам · жазудың бағасы</div>
      <h4>Көрші сұрауға мәжбүр</h4>
      <p>
        2-ядро <code>counter</code>-ді қайта оқиды, линия физикалық тұрғыда оның кэшінде жатса да, керегін таппайды. Жаңа мәнді басқа кэштен тартуға тура келеді. Екі линия да келесі жазуға дейін <em>Shared</em> күйіне оралады.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram mesi" data-focus="mesi">
      <div class="step-kicker">6-қадам · төрт белгі</div>
      <h4>Бүкіл протокол линияның төрт күйіне сүйенеді</h4>
      <p>
        Ядро өз линиясының белгісіне қарап, сұраусыз оқуға бола ма, сұраусыз жазуға бола ма, әлде ниетін жариялау керек пе, соны шешеді. Қалғаны нақты іске асырылуына байланысты.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram mesi note" data-focus="note">
      <div class="step-kicker">7-қадам · бұдан не шығады</div>
      <h4>Ортақ айнымалы көрінгеннен қымбат</h4>
      <p>
        Екі ағын бір санағышқа кезекпен жазса, линия әр операцияда кэштердің арасында әрі-бері жүреді. Оның үстіне айнымалы емес, бүкіл линия тұтас келісіледі: кездейсоқ бір 64 байтқа түскен екі тәуелсіз айнымалы бір-біріне бір ортақ айнымалы сияқты кедергі жасайды.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>Ескерту:</strong> мақаладағы қалған сандардың бәрі өлшенген, ал өз өлшемі жоқ жалғыз бөлім осы. Мақала дайындалған машинада бір ядро бар, ал линияның кэштер арасында әрі-бері көшкенін бір ядрода көрсету мүмкін емес. Мұндағы сызба эксперимент нәтижесін емес, протоколды сипаттайды.
</div>

<div class="callout-blue">
  <strong>«int атомарлығы» қайдан шыққан.</strong> x86-да <code>int</code> жазу атомарлы, ал одан үлкені атомарлы емес деп жиі айтады. Мағынасы мынада: бір алмасу сеансында процессор байттың шектеулі санын жібереді, осындай сеансқа тұтас сыйып, линия шекарасын қиып өтпейтін мәнді көршілер не ескі, не жаңа күйінде көреді, бірақ ешқашан жартылай жаңарған күйінде көрмейді. Бұл жадқа бір рет жазудың қасиеті, ал <code>counter += 1</code> туралы ол ештеңе айтпайды: онда жазу екеу, олардың арасында оқу да бар.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> әр ядроның өз кэші бар, ядролар осы көшірмелерді өзара келісіп отырады. Ортақ деректі қалағанша тегін оқуға болады; ортақ дерекке әр жазу қалғандарының бәріне жіберілетін хабарға айналады.
</div>

---

## 7-бөлім. Процессорды кім таратады: процестер, ағындар, виртуал жад

<p>
  Осы уақытқа дейін бағдарламаңыз машинада жалғыз сияқты сөйледік. Шын мәнінде олар жүздеп саналады. Біреу оларға ядро таратып, бір-бірінің жадына кірмеуін қадағалап, бір бағдарламаның бүкіл жүйені құлатуына жол бермеуі керек. Мұнымен операциялық жүйе айналысады, ол туралы <a href="article.html?slug=operating-system">«Операциялық жүйе не үшін керек»</a> мақаласында толық айтылған; мұнда бізге оның үш ұғымы керек.
</p>

<p>
  <strong>Процесс</strong> деген іске қосылған бағдарлама және оған берілгеннің бәрі: жеке адрестік кеңістік, ашық файлдар, құқықтар. <strong>Ағын</strong> (thread) деген процесс ішіндегі жеке орындалу желісі: оның өз регистрлері мен өз стегі бар, ал үйме, код және файлдар сол процестің басқа ағындарымен ортақ. Ағындар процестерден дәл сондықтан арзан: бұл машинада ағынды жасап, аяқтау 35,5 мкс тұрады, ал жаңа Python интерпретаторын іске қосу 11,3 мс, яғни үш жүз есе қымбат.
</p>

<p>
  <strong>Виртуал жад</strong> операциялық жүйенің әр процеске беретін уәдесі сияқты құрылған: «міне саған нөлден өте үлкен санға дейінгі адрестер, қалағаныңша пайдалан». Бұл нағыз адрестер емес. Адрес бойынша әр жүгінуді процессор ішіндегі <strong>MMU</strong> деп аталатын блок нағыз, физикалық адреске аударады. Ол жүйе осы процеске арнап құрған кестені қолданады. Аудару 4096 байттық бөліктермен жүреді, олар беттер деп аталады.
</p>

<div class="callout-blue">
  <strong>Мұның беретін үш нәрсесі.</strong> Біріншіден, бағдарламаға физикалық жадтан көп адрес беруге болады: бір гигабайтқа <code>mmap</code> 6,2 микросекунд алады және сіз оған жазбайынша бір де байт жұмсамайды. Екіншіден, процестер оқшауланған: екі процестегі бір адрес әртүрлі физикалық бетке апарады, бөтен жадқа кіретін жол жоқ. Үшіншіден, әр бөліктің құқығы әртүрлі бола алады: кодты орындауға болады, бірақ өзгертуге болмайды, ал <code>libc</code> кітапханасының бір ғана көшірмесін барлық процесс бірден көреді.
</div>

<div class="stage" id="stageOS" tabindex="0">
  <div class="stage-figure">
<svg id="os" viewBox="0 0 960 686" role="img" aria-label="Процестің адрестік кеңістігі, ағындар, MMU, физикалық жад беттері және жоспарлағыш">
  <style>
    #os { font-family: Helvetica, Arial, sans-serif; }
    #os .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #os .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #os .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #os .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #os .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #os .lbl { font-size: 17px; fill: #111111; }
    #os .seg { font-size: 13px; fill: #111111; }
    #os .cap { font-size: 13px; fill: #5E5850; }
    #os .cap12 { font-size: 12px; fill: #5E5850; }
    #os .in12 { font-size: 12px; fill: #111111; }
    #os .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #os .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="os-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="space">
    <text x="150" y="84" class="lbl" text-anchor="middle">Адрестік кеңістік</text>
    <rect x="40" y="96" width="220" height="460" rx="10" class="frame"/>
    <rect x="54" y="112" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="142" class="seg" text-anchor="middle">1-ағын стегі</text>
    <rect x="54" y="168" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="198" class="seg" text-anchor="middle">2-ағын стегі</text>
    <rect x="54" y="224" width="192" height="34" rx="5" class="bn"/>
    <text x="150" y="246" class="seg" text-anchor="middle">бос</text>
    <rect x="54" y="264" width="192" height="46" rx="5" class="bx"/>
    <text x="150" y="292" class="seg" text-anchor="middle">файлдар, кітапханалар</text>
    <rect x="54" y="316" width="192" height="34" rx="5" class="bn"/>
    <text x="150" y="338" class="seg" text-anchor="middle">бос</text>
    <rect x="54" y="356" width="192" height="60" rx="5" class="bx"/>
    <text x="150" y="391" class="seg" text-anchor="middle">үйме: Python объектілері</text>
    <rect x="54" y="422" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="452" class="seg" text-anchor="middle">глобал деректер</text>
    <rect x="54" y="478" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="508" class="seg" text-anchor="middle">бағдарлама коды</text>
    <text x="40" y="576" class="cap">мұндағы адрестер виртуал: нөлден өте үлкен сандарға дейін, RAM көлеміне байланыссыз</text>
  </g>

  <g data-key="threads">
    <rect x="290" y="112" width="250" height="106" rx="8" class="by"/>
    <text x="415" y="138" class="lbl" text-anchor="middle">Ағын</text>
    <text x="302" y="164" class="in12">өз регистрлері: RIP, RSP, RAX…</text>
    <text x="302" y="186" class="in12">өз стегі: 8 МБ адрес</text>
    <text x="302" y="208" class="in12">қалғаны процеспен ортақ</text>
  </g>

  <g data-key="mmu">
    <line x1="262" y1="300" x2="286" y2="300" class="edge" marker-end="url(#os-arw)"/>
    <rect x="290" y="250" width="250" height="100" rx="8" class="by"/>
    <text x="415" y="282" class="lbl" text-anchor="middle">MMU</text>
    <text x="415" y="308" class="in12" text-anchor="middle">виртуал адресті физикалыққа</text>
    <text x="415" y="328" class="in12" text-anchor="middle">4 КиБ беттермен аударады</text>
  </g>

  <g data-key="phys">
    <line x1="544" y1="300" x2="612" y2="300" class="edge" marker-end="url(#os-arw)"/>
    <text x="768" y="84" class="lbl" text-anchor="middle">Физикалық жад</text>
    <rect x="616" y="96" width="304" height="460" rx="10" class="bx"/>
    <rect x="634" y="116" width="132" height="44" rx="5" class="bx"/>
    <text x="700" y="143" class="in12" text-anchor="middle">біздің процесс</text>
    <rect x="778" y="116" width="132" height="44" rx="5" class="bn"/>
    <text x="844" y="143" class="in12" text-anchor="middle">бос</text>
    <rect x="634" y="172" width="132" height="44" rx="5" class="bg"/>
    <text x="700" y="199" class="in12" text-anchor="middle">басқа процесс</text>
    <rect x="778" y="172" width="132" height="44" rx="5" class="bx"/>
    <text x="844" y="199" class="in12" text-anchor="middle">біздің процесс</text>
    <rect x="634" y="228" width="132" height="44" rx="5" class="bn"/>
    <text x="700" y="255" class="in12" text-anchor="middle">бос</text>
    <rect x="778" y="228" width="132" height="44" rx="5" class="bg"/>
    <text x="844" y="255" class="in12" text-anchor="middle">басқа процесс</text>
    <rect x="634" y="284" width="132" height="44" rx="5" class="bx"/>
    <text x="700" y="311" class="in12" text-anchor="middle">біздің процесс</text>
    <rect x="778" y="284" width="132" height="44" rx="5" class="bn"/>
    <text x="844" y="311" class="in12" text-anchor="middle">бос</text>
    <rect x="634" y="340" width="132" height="44" rx="5" class="bg"/>
    <text x="700" y="367" class="in12" text-anchor="middle">басқа процесс</text>
    <rect x="778" y="340" width="132" height="44" rx="5" class="bx"/>
    <text x="844" y="367" class="in12" text-anchor="middle">біздің процесс</text>
    <text x="634" y="412" class="cap12">4 КиБ беттер, кез келген жерде жатыр</text>
    <rect x="634" y="430" width="276" height="50" rx="6" class="bn"/>
    <text x="772" y="460" class="seg" text-anchor="middle">дискідегі своп файлы</text>
  </g>

  <g data-key="iso" data-only="1">
    <text x="40" y="600" class="cap">басқа процестегі дәл сол адрес басқа физикалық бетке апарады: оқшаулау деген осы</text>
  </g>

  <g data-key="sched">
    <rect x="290" y="390" width="250" height="110" rx="8" class="bx"/>
    <text x="415" y="422" class="lbl" text-anchor="middle">Жоспарлағыш</text>
    <text x="415" y="448" class="in12" text-anchor="middle">ядроны уақыт бөліп таратады</text>
    <text x="415" y="470" class="in12" text-anchor="middle">енгізуді күткен ағын</text>
    <text x="415" y="490" class="in12" text-anchor="middle">орнын бірден береді</text>
  </g>

  <g data-key="nums" data-only="1">
    <text x="40" y="626" class="cap">1 ГиБ бөлу 6,2 мкс, жад жұмсалмайды: бет алғаш тигенде ғана пайда болады</text>
    <text x="40" y="648" class="cap">бетке алғаш тию 18,6 мкс, қайта жазу 0,25 мкс; процестер арасындағы айналым 3,48 мкс</text>
  </g>

  <text x="40" y="674" class="legend">көк: біздің процесс және оның құрылымы · сары: ядро тетіктері · жасыл: бөтен процесс</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="space" data-focus="space">
      <div class="step-kicker">1-қадам · бағдарлама не көреді</div>
      <h4>Сөрелерге бөлінген өз адрестік кеңістігі</h4>
      <p>
        Ең төменде бағдарлама коды, ол өзгермейді. Одан жоғары глобал деректер мен үйме: Python-ның барлық объектісі сонда тұрады. Одан да жоғары жадқа бейнеленген файлдар мен кітапханалар. Ең жоғарыда стектер. Олардың арасында бос орын көп, бірақ бос адрестер ештеңе тұрмайды.
      </p>
    </div>
    <div class="step-panel" data-on="space threads" data-focus="threads">
      <div class="step-kicker">2-қадам · ағындар</div>
      <h4>Ағынның өз регистрлері мен стегі бар, қалғаны ортақ</h4>
      <p>
        Екінші ағын суретке бір тіктөртбұрыш (өз стегін) және регистр мәндерінің жиынын қосады. Үйме ортақ, сондықтан ағындар бір объектілерді көреді; деректер жарысының (data race) бәрі де осыдан шығады.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu" data-focus="mmu">
      <div class="step-kicker">3-қадам · адрестерді аудару</div>
      <h4>Бағдарлама мен жадтың арасында аудармашы тұр</h4>
      <p>
        Машиналық командада кездесетін кез келген адрес виртуал. MMU оны беттер кестесі арқылы физикалық адреске аударады. Бұл операция сондай жиі болғандықтан, ол үшін ядроның дәл ішінде жеке шағын кэш бар.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys" data-focus="phys">
      <div class="step-kicker">4-қадам · шын мәнінде қалай жатыр</div>
      <h4>Бағдарламада тұтас, темірде шашыраңқы</h4>
      <p>
        Адрестік кеңістікте тұтас көрінетін үйме физикалық тұрғыда кез келген жерде, бөтен беттермен аралас жатқан 4 КиБ беттерден құралған. Беттердің бір бөлігі жадта мүлде болмауы мүмкін: олар своп файлына кеткен.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys iso" data-focus="iso">
      <div class="step-kicker">5-қадам · оқшаулау</div>
      <h4>Қанша тырыссаңыз да, бөтен жадқа жете алмайсыз</h4>
      <p>
        Әр процестің өз беттер кестесі бар. Екі процестегі бір виртуал адрес физикалық жадтағы екі бөлек орынды көрсетеді. Бағдарламаңыздағы қатенің бүкіл машинаны емес, тек сол бағдарламаның өзін құлататыны осыдан.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys sched" data-focus="sched">
      <div class="step-kicker">6-қадам · кім қашан есептейді</div>
      <h4>Жоспарлағыш ядроны уақыт бөліктерімен таратады</h4>
      <p>
        Ағындар мен процестер ядродан көп, сондықтан әрқайсысы ядроны қысқа уақытқа алып, содан кейін орын береді. Дискіні немесе желіні күтіп тұрған ағын ядроны бірден босатады: күту үшін процессорды иеленудің қажеті жоқ.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys sched nums" data-focus="nums">
      <div class="step-kicker">7-қадам · бұл қанша тұрады</div>
      <h4>Тапсырыс арзан, тию қымбат</h4>
      <p>
        Жүйеден бір гигабайт адрес сұрау 6,2 мкс тұрады, бұл кезде физикалық жад мүлде жұмсалмайды. Ал әр жаңа бетке алғашқы жүгіну 18,6 мкс, қайта жазу 0,25 мкс: сол сәтте жүйе шын бетті таңдап, кестені өзгертеді. Екі процесс арасында хабар алмасудың бір айналымы 3,48 мкс алады.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-yellow">
  <strong>Абсолют сандарға абай болыңыз:</strong> мақала виртуал машинада дайындалды, ал виртуалдауда бет ақаулары (page fault) нақты темірдегіден едәуір қымбат. «Алғаш тию мен қайта жазудың» қатынасы барлық жерде осындай үлкен болып қалады, ал 18,6 мкс-тің өзі кәдімгі ноутбукте бірнеше есе аз болады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> процесс деген бағдарлама және оған берілген ресурстар жиыны, ең алдымен оның жеке адрестер картасы. Бағдарлама көретін жадты жүйе сіз оны пайдаланған сайын бөліп береді.
</div>

---

## 8-бөлім. Осының ішінде Python қай жерде

<p>
  Бәрін біріктіріп, <code>python main.py</code> командасынан процессор тактілеріне дейінгі жолды жүріп өтейік. Әр қабатта не болатынын енді білеміз.
</p>

<p>
  Алдымен операциялық жүйе процесті іске қосады: жаңа адрестік кеңістік, интерпретатор мен оның кітапханаларын жүктеу. Бұл машинада <code>python3 -c pass</code> бос іске қосылуы 11,3 мс, ал <code>/bin/true</code> іске қосылуы 0,8 мс тұрады, сіздің бірінші жолыңызға кезек келгенде 70 модуль жүктеліп қойған. Интерпретатордың өзі қалай орнатылатыны және <code>PATH</code> қайдан шығатыны <a href="article.html?slug=ustanovka-python">«Интерпретаторды орнату»</a> мақаласында, ал виртуал орталар <a href="article.html?slug=cmd-line-venv">командалық жол туралы мақалада</a> талданған.
</p>

<p>
  Әрі қарай файлыңыз байткодқа компиляцияланады да, <code>_PyEval_EvalFrameDefault</code> циклі опкодтарды айналып шығады. Әр опкод ондаған машиналық командаға жайылады, оларды процессор 2–5-бөлімдердің ережелері бойынша орындайды.
</p>

### Опкод неге жеті такт тұрады

<p>
  <code>total += x</code> жолындағы <code>BINARY_OP</code> опкодын алайық. Екі қосылғыш та кәдімгі бүтін сан болса да, интерпретатор мынаны істеуге міндетті: олардың шынымен бүтін сан екенін, өз <code>__add__</code> әдісі бар басқа нәрсе емес екенін тексеру; оларды қосу; Python-да сандар өзгермейтіндіктен нәтижеге <strong>жаңа объект жасау</strong>; <code>total</code>-дың ескі мәнінің сілтеме санағышын азайту, ол нөлге түссе объектіні босату; операндтардың санағыштарын арттыру. Қосудың төрт опкодына өлшенген 17,02 нс осыдан шығады, ал бос циклдің үш опкоды 6,32 нс алады.
</p>

<p>
  3.11 нұсқасынан бастап интерпретатор мұнымен күресуге тырысады: ол нақты қандай типтер кездесетініне қарап, <strong>өз байткодын соларға лайықтап қайта жазады</strong>. Мұны көру үшін функцияны бірнеше рет шақырғаннан кейін дизассемблерлеу жеткілікті:
</p>

<pre><code>&gt;&gt;&gt; dis.dis(total_of, adaptive=True)
        &gt;&gt;   10 FOR_ITER_LIST            7 (to 28)
             14 STORE_FAST__LOAD_FAST     2 (x)
             16 LOAD_FAST__LOAD_FAST      1 (total)
             18 LOAD_FAST                 2 (x)
             20 BINARY_OP_ADD_INT        13 (+=)</code></pre>

<p>
  <code>FOR_ITER</code> опкоды <code>FOR_ITER_LIST</code>-ке айналды: бұл нұсқа дәл тізім араланып жатқанын біледі. <code>BINARY_OP</code> орнына <code>BINARY_OP_ADD_INT</code> келді: бұл қосу типтерді жалпы түрде енді тексермейді. Диспетчерлеуге аз жұмсау үшін көрші опкодтардың екі жұбы супернұсқауларға бірікті. Бұл 3-бөлімдегі өтулерді болжаумен бірдей тәсіл, тек бір қабат жоғары: әрі қарай да бұрынғыдай болады деген болжам.
</p>

<div class="stage" id="stagePy" tabindex="0">
  <div class="stage-figure">
<svg id="py" viewBox="0 0 960 654" role="img" aria-label="main.py файлынан машиналық командаларға дейінгі жол, объектілер үймесі, байткодты мамандандыру және интерпретатордың глобал құлпының жұмысы">
  <style>
    #py { font-family: Helvetica, Arial, sans-serif; }
    #py .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #py .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #py .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #py .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #py .lbl { font-size: 16px; fill: #111111; }
    #py .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #py .cap { font-size: 13px; fill: #5E5850; }
    #py .cap12 { font-size: 12px; fill: #5E5850; }
    #py .in12 { font-size: 12px; fill: #111111; }
    #py .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #py .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="py-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="f12">
    <rect x="20" y="90" width="160" height="70" rx="8" class="bx"/>
    <text x="100" y="130" class="lbl" text-anchor="middle">main.py</text>
    <text x="100" y="180" class="cap12" text-anchor="middle">дискідегі мәтін</text>
    <line x1="182" y1="125" x2="206" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="210" y="90" width="160" height="70" rx="8" class="bx"/>
    <text x="290" y="122" class="lbl" text-anchor="middle">процесс:</text>
    <text x="290" y="144" class="in12" text-anchor="middle">интерпретатор</text>
    <text x="290" y="180" class="cap12" text-anchor="middle">іске қосылу 11,3 мс</text>
    <text x="290" y="198" class="cap12" text-anchor="middle">алғашқы жолға дейін 70 модуль</text>
  </g>

  <g data-key="fbc">
    <line x1="372" y1="125" x2="396" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="400" y="90" width="160" height="70" rx="8" class="by"/>
    <text x="480" y="130" class="lbl" text-anchor="middle">байткод</text>
    <text x="480" y="180" class="cap12" text-anchor="middle">итерацияға 7 опкод</text>
  </g>

  <g data-key="fev">
    <line x1="562" y1="125" x2="586" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="590" y="90" width="160" height="70" rx="8" class="by"/>
    <text x="670" y="122" class="lbl" text-anchor="middle">eval циклі</text>
    <text x="670" y="144" class="in12" text-anchor="middle">140 опкодқа switch</text>
    <text x="670" y="180" class="cap12" text-anchor="middle">56 311 байт код</text>
  </g>

  <g data-key="fmc">
    <line x1="752" y1="125" x2="776" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="780" y="90" width="160" height="70" rx="8" class="bg"/>
    <text x="860" y="122" class="lbl" text-anchor="middle">машиналық</text>
    <text x="860" y="144" class="lbl" text-anchor="middle">командалар</text>
    <text x="860" y="180" class="cap12" text-anchor="middle">итерацияға 49 такт</text>
  </g>

  <g data-key="heap">
    <rect x="20" y="232" width="430" height="140" rx="8" class="bx"/>
    <text x="235" y="260" class="lbl" text-anchor="middle">Үйме: объектілер</text>
    <rect x="40" y="276" width="120" height="44" rx="5" class="bn"/>
    <text x="100" y="303" class="mono" text-anchor="middle">int · 28 Б</text>
    <rect x="175" y="276" width="120" height="44" rx="5" class="bn"/>
    <text x="235" y="303" class="mono" text-anchor="middle">int · 28 Б</text>
    <rect x="310" y="276" width="120" height="44" rx="5" class="bn"/>
    <text x="370" y="303" class="mono" text-anchor="middle">int · 28 Б</text>
    <text x="40" y="348" class="cap12">әр += жаңа объект жасап, сілтеме санағыштарын өзгертеді</text>
  </g>

  <g data-key="spec">
    <rect x="490" y="232" width="450" height="140" rx="8" class="by"/>
    <text x="715" y="260" class="lbl" text-anchor="middle">Байткодты мамандандыру</text>
    <text x="502" y="288" class="mono">BINARY_OP     → BINARY_OP_ADD_INT</text>
    <text x="502" y="312" class="mono">FOR_ITER      → FOR_ITER_LIST</text>
    <text x="502" y="336" class="mono">LOAD_FAST ×2  → LOAD_FAST__LOAD_FAST</text>
    <text x="502" y="360" class="cap12">интерпретатор өзін типтеріңізге лайықтайды</text>
  </g>

  <g data-key="gil">
    <rect x="20" y="402" width="920" height="150" rx="8" class="bx"/>
    <text x="480" y="430" class="lbl" text-anchor="middle">Интерпретатордың глобал құлпы</text>
    <text x="30" y="472" class="cap">A ағыны</text>
    <rect x="180" y="452" width="120" height="26" rx="4" fill="#C29E08"/>
    <rect x="420" y="452" width="120" height="26" rx="4" fill="#C29E08"/>
    <rect x="660" y="452" width="120" height="26" rx="4" fill="#C29E08"/>
    <text x="30" y="512" class="cap">B ағыны</text>
    <rect x="300" y="492" width="120" height="26" rx="4" fill="#3576C0"/>
    <rect x="540" y="492" width="120" height="26" rx="4" fill="#3576C0"/>
    <rect x="780" y="492" width="120" height="26" rx="4" fill="#3576C0"/>
    <text x="180" y="540" class="cap12">байткодты бір уақытта тек бір ағын орындайды; иесі 5 мс-те бір реттен жиі ауыспайды</text>
  </g>

  <g data-key="gilnum" data-only="1">
    <text x="20" y="582" class="cap">ағын жүктемесіз 0,105 мс-те, есептеп жатқан Python ағынының қасында 5,148 мс-те оянады</text>
    <text x="20" y="604" class="cap">NumPy ішіндегі сол жүктеме: 0,085 мс, кітапхана есептеу кезінде құлыпты босатады</text>
  </g>

  <text x="20" y="634" class="legend">көк: деректер мен құрылым · сары: интерпретатордың жұмысы · жасыл: процессор шын орындайтыны</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="f12" data-focus="f12">
      <div class="step-kicker">1-қадам · іске қосу</div>
      <h4>Жүйе алдымен бағдарламаңызды емес, интерпретаторды іске қосады</h4>
      <p>
        <code>python main.py</code> операциялық жүйеден <code>python</code> бағдарламасы бар процесс жасауды сұрайды. Жүйе үшін файлыңыз жай ғана аргумент. Бұл процестің пайда болып, өзінің 70 модулін жүктеуіне 11,3 мс кетеді, содан кейін ғана бірінші жолыңыз оқылады.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc" data-focus="fbc">
      <div class="step-kicker">2-қадам · компиляция</div>
      <h4>Мәтін байткодқа айналады</h4>
      <p>
        Компиляция жылдам және бір рет болады: импортталған модульдердің нәтижесі <code>__pycache__</code> ішінде кэштеліп те қояды. Байткод бағдарламаңызды жазудың ыңғайлы түрі, бірақ процессор оны түсінбейді.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev" data-focus="fev">
      <div class="step-kicker">3-қадам · байткодты орындау</div>
      <h4>Әрі қарай бәрін C тіліндегі бір үлкен цикл істейді</h4>
      <p>
        Опкодты алу, өңдеуішке секіру, орындау, қайту. Біздің циклге жетпіс миллион айналым. Әр айналым болжауға келмейтін <code>jmp *%rax</code> өтуімен аяқталады, конвейерді босатуға мәжбүрлейтін өту осы.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc" data-focus="fmc">
      <div class="step-kicker">4-қадам · баспалдақтың түбі</div>
      <h4>Процессор Python туралы да, опкодтар туралы да білмейді</h4>
      <p>
        Ол тек интерпретатордың машиналық командаларын көреді және олармен 2–4-бөлімдерде сипатталғандай жұмыс істейді: конвейер, болжау, кэш. Итерацияға кететін 49 такт оған әкелінген жұмысқа жұмсалады.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap" data-focus="heap">
      <div class="step-kicker">5-қадам · жадқа жүгінулер қайдан шығады</div>
      <h4>Әр қосу жаңа объект жасайды</h4>
      <p>
        Python-да сандар өзгермейді, сондықтан <code>total += x</code> санды орнында өзгертпейді, 28 байттық жаңасын жасап, ескісінің сілтеме санағыштарын түзетеді. 1-бөлімдегі 35,7 такт аллокатордан, санағыштардан және көрсеткіштер бойынша өтуден құралады.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap spec" data-focus="spec">
      <div class="step-kicker">6-қадам · интерпретатор қалай күреседі</div>
      <h4>Ол байткодын типтеріңізге лайықтап қайта жазады</h4>
      <p>
        <code>BINARY_OP</code>-қа үнемі бүтін сандар келіп жатқанын көргенде, CPython опкодты маманданған нұсқасына ауыстырады және көрші опкодтарды супернұсқауларға біріктіреді. Типтер кенет өзгерсе, мамандандыру кері қайтарылады.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap spec gil" data-focus="gil">
      <div class="step-kicker">7-қадам · ағындардың күші неге қосылмайды</div>
      <h4>Байткодты бір уақытта бір ағын орындайды</h4>
      <p>
        Объектілердің сілтеме санағыштары бүкіл процеске ортақ, әрқайсысын жеке қорғау тым қымбат. Сондықтан CPython-да бүкіл интерпретаторға бір үлкен құлып бар: оны тек бір ағын иелене алады және 5 миллисекундта бір реттен жиі бермейді.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap spec gil gilnum" data-focus="gilnum">
      <div class="step-kicker">8-қадам · мұны өлшеуге болады</div>
      <h4>0,1 орнына 5 миллисекунд күту</h4>
      <p>
        Әр миллисекунд сайын оянатын жай ағын жүктемесіз оянуға 0,105 мс жұмсайды. Қасында Python-да есептейтін кәдімгі циклді іске қосса, медиана 5,148 мс болады: ол көршісінің құлыпты беруін күтеді. Сол жұмысты NumPy-ға берсе, кідіріс 0,085 мс-ке түседі, өйткені кітапхана есептеу кезінде құлыпты босатады.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### Құлып нені уәде етпейді

<p>
  «Байткодты бір уақытта бір ағын орындайды» дегеннен Python-да ортақ деректермен операциялар қауіпсіз деген қорытынды жиі шығарылады. Бұл олай емес, оны тексеру оңай. Ортақ санағышты арттырудың екі нұсқасы, әрқайсысы 200 000 итерация жасайтын төрт ағын, күтілетін нәтиже 800 000:
</p>

<pre><code>counter += 1                 → 800000, 800000, 800000
counter = counter + one()    → 379396, 587232, 467268</code></pre>

<p>
  Екінші нұсқада арттырулардың төрттен бірінен жартысына дейіні жоғалады. Жолдардың айырмасы интерпретатор құлыпты басқа ағынға беруге қай жерде рұқсат ететінінде: ол мұны циклдің кері өтуінде және функцияға кіргенде тексереді. Бірінші жолда <code>counter</code>-ді оқу мен нәтижені жазудың арасында мұндай нүкте болмады. Екіншісінде оны <code>one()</code> шақыруы жасайды, сол кезде екінші ағын дәл сол ескі мәнді оқып үлгереді.
</p>

<div class="callout-red">
  <strong>Бірінші жолға сенбеңіз.</strong> <code>counter += 1</code> мұнда бірде-бір арттыруды жоғалтпады, бірақ тіл бұған кепілдік бермейді: CPython-ның нақты осы нұсқасының ішкі құрылысы солай сәйкес келді. Ортақ деректер үшін <code>Lock</code> немесе кезек пайдаланыңыз; интерпретатор нұсқасы ауысқанда да дұрыс қалатын жалғыз нұсқа осы.
</div>

### Іс жүзінде не істеу керек

<p>
  Бүкіл мақала бір шағын кестеге келіп тіреледі. Python бағдарламасын жылдамдату үшін «цикл ішіндегі алгоритмді оңтайландыру» емес, интерпретатор циклінің айналым санын азайту керек:
</p>

<table class="shape-table">
  <tr><th>Тәсіл</th><th>Төменде не өзгереді</th><th>Өлшенген әсері</th></tr>
  <tr><td>Циклді модульден функцияға көшіру</td><td>аттар сөздіктен емес, ұяшықтардан алынады</td><td>60,98 → 23,34 нс</td></tr>
  <tr><td>Циклді <code>sum()</code>-ға ауыстыру</td><td>цикл C кодының ішіне көшеді</td><td>23,34 → 6,01 нс</td></tr>
  <tr><td>NumPy қолдану</td><td>сандар қатар жатады, векторлық командалар жұмыс істейді</td><td>23,34 → 0,42 нс</td></tr>
  <tr><td>Аралау ретін бұзбау</td><td>кэш-линиялар енді босқа тасылмайды</td><td>32,62 → 6,03 нс</td></tr>
  <tr><td>Есептеуге арналған ағындар</td><td>ештеңе: процеске бір ғана құлып</td><td>ұтыс жоқ</td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> Python интерпретаторы деген байткодыңызды аралайтын C тіліндегі бағдарлама. Python бағдарламасы жылдамырақ жұмыс істеуі үшін осы циклдің бір айналымына мүмкіндігінше көп жұмыс беру немесе жұмысты циклден мүлде шығару керек.
</div>

---

## 9-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>Код жолы мен процессордың арасында екі аудармашы тұр.</strong> Python компиляторы мәтінді байткодқа айналдырады, ал интерпретатор, яғни C тіліндегі кәдімгі бағдарлама, байткодты орындайды. Процессор екеуі туралы да білмейді.</li>
  <li><strong>Процессор бір айналымды қайталайды.</strong> Санағыштағы адрестен команданы алу, декодтау, орындау, жазу, санағышты жылжыту. Қалғанының бәрі осы айналымның үстіне салынған.</li>
  <li><strong>Конвейер бір команданың жылдамдығын емес, өткізу қабілетін арттырады.</strong> Бір команда бұрынғыдай бірнеше такт жүреді, бірақ бір мезгілде ондағаны өңделіп жатады. Сондықтан болжауға келмейтін өту шамамен 17 такт тұрады: конвейерді босатуға тура келеді.</li>
  <li><strong>Бір ядро ішіндегі параллельдік автоматты түрде ізделеді.</strong> Бірнеше орындау құрылғысы, кезектен тыс орындау, векторлық командалар. Бірақ оны командалар бір-біріне тәуелсіз жерден ғана табуға болады.</li>
  <li><strong>Процессор көбіне жадты күтеді.</strong> L1-ге дейін 3,7 такт, жедел жадқа дейін 318 такт. Алмасу 64 байттық линиялармен жүреді, сондықтан деректерді аралау реті уақытқа операциялар санынан күштірек әсер етеді.</li>
  <li><strong>Ортақ өзгермелі деректер қымбатқа түседі.</strong> Бір нәрсені барлық ядро бірден және тегін оқи алады; әр жазу көршілерге жарияланып, олардың көшірмелерін жояды.</li>
  <li><strong>Бағдарлама көретін жад виртуал.</strong> Адрестерді MMU 4 КиБ беттермен аударады. Процестердің оқшаулануы осыдан, гигабайтқа тапсырыс берудің арзан, ал оған тиюдің қымбат болатыны да сол себептен.</li>
  <li><strong>Python-да арифметика емес, қызмет көрсету қымбат.</strong> Типтерді тексеру, әр нәтижеге жаңа объект, сілтеме санағыштары, көрсеткіштер бойынша өту. Итерацияға 2,4 емес, 49 такт кететіні осыдан.</li>
  <li><strong>Бағдарламаны жылдамдату үшін интерпретатор циклінің айналым санын азайтыңыз.</strong> Модуль орнына функция, цикл орнына кірістірілген операция, объектілер тізімі орнына массив. Есептеуге арналған ағындар көмектеспейді: байткодты бір уақытта бір ағын орындайды.</li>
</ol>

<p>
  Мақаладан бір суретті есте сақтасаңыз, ол баспалдақ болсын. Ең жоғарыда сіз жазған жол. Оның астында байткод, оның астында C тіліндегі цикл, одан төмен машиналық командалар, ең астында тактілер мен жадқа жүгінулер. Әр келесі қабат алдыңғысы туралы ештеңе білмейді. Бағдарлама «әйтеуір баяу» болғанда, жауап әрқашан дерлік сіз жазған қабатта емес, басқа қабатта жатады, енді қайсысына түсу керегін білесіз.
</p>

<p class="tiny">
  Мақаладағы барлық сан бір машинада өлшенген: бір ядролы Intel Xeon 2,1 ГГц виртуал сервері, Linux 6.18, CPython 3.12.3, gcc 13.3.0, NumPy 2.4.4; L1d 48 КиБ, L2 2 МиБ, кэш-линия 64 байт, бет 4096 байт. Уақыт үш–жеті іске қосудың ең жақсысы бойынша алынған, тактілер наносекундтан 2,1 ГГц жиілік бойынша есептелген. Машиналық код үзінділері осы жерде жиналған бинарлық файлдардан және <code>libpython3.12.so</code> кітапханасынан <code>objdump</code> арқылы алынған. Өз өлшемі жоқ жалғыз бөлім 6-бөлім: кэш-линияның ядролар арасында көшкенін бір ядролы машинада көрсету мүмкін емес. Басқа темірде абсолют мәндер басқа, қатынастар жақын болады.
</p>
