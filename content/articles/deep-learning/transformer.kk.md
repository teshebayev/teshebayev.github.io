<style>
  .prose .stage-notes { min-height: 150px; }
  .stage-figure .katex svg { height: inherit; min-width: 0; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
</style>


<p class="lead">Классикалық encoder–decoder Transformer арқылы өтетін толық жол: токендер қалай векторға айналады, позиция алады, энкодер мен attention-нің бірнеше түрінен өтеді, содан кейін декодер қорытынды векторларды сөздік бойынша үлестірімге қалай айналдырады.</p>

<p>Бүкіл Transformer арқылы төменнен жоғары қарай <strong>ені бірдей векторлар тізбегі</strong> өтеді: жол саны токен санына тең, ал әр жолда дәл <code>d_model</code> сан бар. Архитектура блоктары осы жолдарды әртүрлі тәсілмен өзара араластырады және ішіндегі сандарды қайта есептейді, ал ағынның пішіні өзгермейді.</p>

<p>Пішін тұрақты болғандықтан модель қайталанатын қабаттардан жиналады: энкодер қабатын алты рет қатарынан қоюға болады, өйткені шығысының пішіні кірісінікіндей. Сондықтан әр тарауда өзіңізге бірдей үш сұрақ қойған пайдалы: <em>не кірді</em>, <em>онымен не істелді</em> және <em>қандай пішін шықты</em>.</p>

<p>Бүкіл мақалада бір мысал қолданылады: <strong>You are welcome → Қош келдіңіз</strong>, ағылшын тілінен қазақ тіліне аударма. Түсінікті болуы үшін әр сөзді бөлек токен деп санаймыз; &lt;START&gt; мен &lt;END&gt; басы мен соңын белгілейді, PAD тек ұзындықты толықтыру мысалдарында қолданылады. Өлшемдер әдейі кішкентай алынған: тараулардың көбінде <code>d_model = 4</code>, ал векторды зейін бастарына бөлу керек жерде <code>d_model = 8</code>. Формулалар нақты модельдегідей, тек сандар экранға толық сыяды.</p>

<table class="shape-table">
  <tr><th>Белгілеу</th><th>Бұл не</th><th>Мақала мысалдарында</th></tr>
  <tr><td><code>B</code></td><td>батч өлшемі: бір мезгілде неше сөйлем есептейміз</td><td>1, өлшемдер туралы тарауда 5</td></tr>
  <tr><td><code>L</code>, <code>T</code></td><td>кіріс және нысана тізбектерінің токен санымен өлшенген ұзындығы</td><td>кірісте 3 (PAD-пен 4), &lt;END&gt; қосылған шығыста 3</td></tr>
  <tr><td><code>d_model</code></td><td>негізгі ағынның ені, ол токен векторының ұзындығына тең</td><td>4, multi-head туралы тарауда 8</td></tr>
  <tr><td><code>|V|</code></td><td>сөздік өлшемі</td><td>10-тарауда 4 сөз</td></tr>
  <tr><td><code>h</code>, <code>d_k</code></td><td>зейін бастарының саны және бір бастың ені, <code>d_k = d_model / h</code></td><td>әрқайсысында 4 координата бар 2 бас</td></tr>
</table>

<div class="semantic-key">
  <span><i class="sk-blue"></i>векторлар мен негізгі ағын</span> <span><i class="sk-yellow"></i>позиция және аралық түрлендірулер</span> <span><i class="sk-red"></i>attention, байланыстар және маскалар</span> <span><i class="sk-green"></i>нәтиже және шығыс</span>
</div>

<div class="callout-blue"><strong>Интерактивтерді қалай қолдану керек:</strong> тарауларда әр көріністің бірінші қадамы бүкіл трансформерді көрсетіп, сөз болып отырған блокты бөлектейді. Екінші қадамнан бастап жалпы схема кетіп, экранда тек блоктың өзі қалады, әр қадамда бір идея. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</div>

<h2 id="overview">Шолу. Энкодер, декодер және аударманың жолы</h2>

<p>Сырттан қарағанда аударма трансформері қара жәшікке ұқсайды: кірісте «You are welcome», шығыста «Қош келдіңіз». Іші рөлдері әртүрлі екі жартыға бөлінген. Алдымен осы рөлдерді формуласыз талдаймыз: әрі қарай әр тарау бір жартының бір бөлігін сипаттайды.</p>

<h3>Энкодер не істейді</h3>

<p><strong>Энкодер оқиды.</strong> Ол бастапқы сөйлемді бірден тұтас алады, солдан оңға оқу реті жоқ, және әр бастапқы токенге бір вектордан береді. Векторлар саны өзгермейді: кірісте үш токен, шығыста үш вектор. Мазмұны өзгереді: энкодерден кейін «welcome» векторы өзінің «You are welcome» тіркесінде тұрғанын біледі және «a warm welcome» тіркесіндегі сол сөздің векторынан өзгеше. Әр токеннің векторына оның контексі туралы мәлімет қосылады.</p>

<p>Ол үшін энкодер құрылысы бірдей N қабатты қайталайды. Әр қабатта self-attention токендерге бір-біріне қарауға мүмкіндік береді, ал Feed Forward әр векторды бөлек қайта есептейді. Байланыстарға шектеу жоқтың қасы: кез келген сөз кез келген сөзге қарай алады, тек қызметтік PAD жабық. Нәтиже <strong>энкодер жады</strong> <code>H<sup>N</sup></code> деп аталады, ол <code>[L, d]</code> матрицасы. Энкодер ешқашан сөз шығармайды: оның шығысын тек декодер пайдаланады. Кейін қанша токен генерацияланса да, ол бүкіл сөйлемге бір-ақ рет есептеледі.</p>

<h3>Декодер не істейді</h3>

<p><strong>Декодер жазады.</strong> Оның екі кірісі бар: энкодер жады және аударманың қызметтік <code>&lt;START&gt;</code> токенінен басталатын, жазылып қойған бөлігі. Шығысында ол әр позицияға вектор береді, Linear мен softmax одан келесі токеннің сөздік бойынша үлестірімін жасайды.</p>

<p>Декодердің әр қабаты қатарынан үш сұрақ қояды. <em>Мен не айтып қойдым?</em> Masked self-attention өз префиксіне қарайды, бірақ ешқашан алға қарамайды. <em>Түпнұсқада не болды?</em> Cross-attention сұраныстарды өз күйінен құрады, ал кілттер мен мәндерді энкодер жадынан алады; екі тіл кездесетін жалғыз орын осы. <em>Мұны қалай өңдеу керек?</em> Мұнымен энкодердегідей Feed Forward айналысады. Инференс кезінде декодер циклмен жұмыс істейді: таңдалған сөз оның кірісіне қосылады да, ол <code>&lt;END&gt;</code> шығарғанша қайта іске қосылады. Оқыту кезінде дұрыс аударма оңға жылжытылып, бірден тұтас беріледі, ал себептік маска позицияларға жауапты алдын ала көруге жол бермейді.</p>

<table class="shape-table">
  <tr><th></th><th>Энкодер</th><th>Декодер</th></tr>
  <tr><td>не алады</td><td>бастапқы сөйлемді тұтас</td><td>энкодер жадын және жазылған префиксті</td></tr>
  <tr><td>неге қарайды</td><td>түпнұсқаның барлық токеніне</td><td>өзінің өткен токендеріне және бүкіл түпнұсқаға</td></tr>
  <tr><td>қабаттағы ішкі қабат саны</td><td>2: self-attention, Feed Forward</td><td>3: masked self-attention, cross-attention, Feed Forward</td></tr>
  <tr><td>маскалар</td><td>тек PAD</td><td>PAD және себептік (болашақ)</td></tr>
  <tr><td>шығыс</td><td><code>H<sup>N</sup></code> жады, <code>[L, d]</code></td><td><code>[T, d]</code> → Linear → сөздердің ықтималдықтары</td></tr>
  <tr><td>неше рет жұмыс істейді</td><td>сөйлемге бір рет</td><td>инференсте әр жаңа токенге бір рет</td></tr>
</table>

<div class="callout-yellow"><strong>Жалғыз схема емес:</strong> encoder–decoder «Attention Is All You Need» мақаласында сипатталған, бұл классикалық түрі. BERT сияқты модельдер тек энкодерлер стегін қалдырды (мәтінді түсіну), GPT тобындағы модельдер тек cross-attention жоқ декодерді қалдырды (генерация). Толық схеманы талдап алған соң, екі жартысын оқуға жаңа ұғым керек емес.</div>

<p>Осы екі жарты бір модельге қалай жиналатынын көрейік.</p>

<div class="stage" id="stageOv" tabindex="0">
  <div class="stage-figure">
<svg id="ov" viewBox="0 0 960 560" role="img" aria-label="Шолу: трансформер сырттан, содан кейін энкодер, жад, декодер, шығыс және генерация">
  <style>
    #ov { font-family: Helvetica, Arial, sans-serif; }
    #ov text { fill: #111111; }
    #ov .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ov .offt { fill: #A29C92; font-size: 14px; }
    #ov .offs { fill: #A29C92; font-size: 12px; }
    #ov .is-focus .offt, #ov .is-focus .offs { font-weight: 400; }
    #ov .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ov .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ov .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ov .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ov .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ov .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ov .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ov .lbl { font-size: 15px; }
    #ov .lbl-b { font-size: 15px; font-weight: 700; }
    #ov .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ov .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ov .cap { font-size: 13px; fill: #5E5850; }
    #ov .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ov .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ov .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ov .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ov .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ov .band-y { fill: #FFF3C4; }
    #ov .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ov-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ov-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ov-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="ov-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ov-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ov-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="h_enc" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h_mem" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ov-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h_dec" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ov-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h_out" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ov-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>

  </g>
  <g data-key="bb" data-only="1"><rect x="80" y="230" width="220" height="60" rx="10" class="chip"/><text x="190" y="266" class="lbl-b" text-anchor="middle">You are welcome</text><text x="190" y="316" class="cap" text-anchor="middle">кірісте 3 токен</text><path d="M306 260 H372" class="edge" marker-end="url(#ov-arw)"/><rect x="380" y="190" width="200" height="140" rx="16" fill="#F7F6F2" stroke="#5E5850" stroke-width="2"/><text x="480" y="266" class="lbl-b" text-anchor="middle" style="font-size:18px">Transformer</text><path d="M586 260 H652" class="edge" marker-end="url(#ov-arw)"/><rect x="660" y="230" width="220" height="60" rx="10" class="bg"/><text x="770" y="266" class="lbl-b" text-anchor="middle">Қош келдіңіз</text><text x="770" y="316" class="cap" text-anchor="middle">2 токен + &lt;END&gt;: өз ұзындығы</text><text x="480" y="420" class="cap" text-anchor="middle">сырттан бұл кәдімгі seq2seq моделі: кірісте тізбек, шығыста тізбек</text></g>
  <g data-key="loop" data-only="1"><text x="80" y="90" class="ttl">генерация: декодер әр токеннен кейін қайта іске қосылады</text><text x="80" y="130" class="cap">қадам</text><text x="180" y="130" class="cap">декодер кірісі</text><text x="620" y="130" class="cap">болжанды</text><text x="80" y="180" class="lbl-b">1</text><rect x="180" y="150" width="130" height="44" rx="8" class="chip"/><text x="245" y="178" class="lbl" text-anchor="middle">&lt;START&gt;</text><path d="M320 172 H612" class="edge" marker-end="url(#ov-arw)"/><rect x="620" y="150" width="200" height="44" rx="8" class="bg"/><text x="720" y="178" class="lbl-b" text-anchor="middle">Қош</text><path d="M720 198 C 720 216, 320 210, 385 228" class="edge-y" marker-end="url(#ov-arwy)"/><text x="80" y="260" class="lbl-b">2</text><rect x="180" y="230" width="130" height="44" rx="8" class="chip"/><text x="245" y="258" class="lbl" text-anchor="middle">&lt;START&gt;</text><rect x="320" y="230" width="130" height="44" rx="8" class="by"/><text x="385" y="258" class="lbl" text-anchor="middle">Қош</text><path d="M460 252 H612" class="edge" marker-end="url(#ov-arw)"/><rect x="620" y="230" width="200" height="44" rx="8" class="bg"/><text x="720" y="258" class="lbl-b" text-anchor="middle">келдіңіз</text><path d="M720 278 C 720 296, 460 290, 525 308" class="edge-y" marker-end="url(#ov-arwy)"/><text x="80" y="340" class="lbl-b">3</text><rect x="180" y="310" width="130" height="44" rx="8" class="chip"/><text x="245" y="338" class="lbl" text-anchor="middle">&lt;START&gt;</text><rect x="320" y="310" width="130" height="44" rx="8" class="chip"/><text x="385" y="338" class="lbl" text-anchor="middle">Қош</text><rect x="460" y="310" width="130" height="44" rx="8" class="by"/><text x="525" y="338" class="lbl" text-anchor="middle">келдіңіз</text><path d="M600 332 H612" class="edge" marker-end="url(#ov-arw)"/><rect x="620" y="310" width="200" height="44" rx="8" class="bg"/><text x="720" y="338" class="lbl-b" text-anchor="middle">&lt;END&gt;: тоқтау</text><foreignObject x="80" y="400.82" width="622" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>энкодер бір рет жұмыс істейді: <span data-tex="H^N"></span> жады алдын ала есептелген, барлық қадамға ортақ</span></div></foreignObject><text x="80" y="440" class="cap">оқытуда үш жол да бір өтуде есептеледі: оған жылжыту мен себептік маска мүмкіндік береді</text></g>
  <g data-key="same" data-only="1"><text x="80" y="90" class="ttl">құрылысы бірдей, салмақтары тәуелсіз</text><rect x="120" y="440" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="445.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 1 · салмақ <span data-tex="\theta_1"></span></span></div></foreignObject><rect x="560" y="440" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="445.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 1 · салмақ <span data-tex="\varphi_1"></span></span></div></foreignObject><path d="M250 440 V426" class="edge" marker-end="url(#ov-arw)"/><path d="M690 440 V426" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="382" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="387.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 2 · салмақ <span data-tex="\theta_2"></span></span></div></foreignObject><rect x="560" y="382" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="387.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 2 · салмақ <span data-tex="\varphi_2"></span></span></div></foreignObject><path d="M250 382 V368" class="edge" marker-end="url(#ov-arw)"/><path d="M690 382 V368" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="324" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="329.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 3 · салмақ <span data-tex="\theta_3"></span></span></div></foreignObject><rect x="560" y="324" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="329.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 3 · салмақ <span data-tex="\varphi_3"></span></span></div></foreignObject><path d="M250 324 V310" class="edge" marker-end="url(#ov-arw)"/><path d="M690 324 V310" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="266" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="271.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 4 · салмақ <span data-tex="\theta_4"></span></span></div></foreignObject><rect x="560" y="266" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="271.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 4 · салмақ <span data-tex="\varphi_4"></span></span></div></foreignObject><path d="M250 266 V252" class="edge" marker-end="url(#ov-arw)"/><path d="M690 266 V252" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="208" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="213.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 5 · салмақ <span data-tex="\theta_5"></span></span></div></foreignObject><rect x="560" y="208" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="213.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 5 · салмақ <span data-tex="\varphi_5"></span></span></div></foreignObject><path d="M250 208 V194" class="edge" marker-end="url(#ov-arw)"/><path d="M690 208 V194" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="150" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="155.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 6 · салмақ <span data-tex="\theta_6"></span></span></div></foreignObject><rect x="560" y="150" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="155.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 6 · салмақ <span data-tex="\varphi_6"></span></span></div></foreignObject><text x="420" y="300" class="cap">N = 6</text><text x="420" y="318" class="cap">түпнұсқада</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bb" data-focus="bb">
      <div class="step-kicker">1-қадам · сырттан не көрінеді</div>
      <h4>Кірісте тізбек, шығыста тізбек</h4>
      <p>Ағылшынша сөйлем кіреді, қазақшасы шығады. Шығыстың ұзындығы алдын ала белгісіз және кірістің ұзындығына тең болуы міндетті емес: қашан тоқтайтынын модель <code>&lt;END&gt;</code> шығару арқылы өзі шешеді.</p>
    </div>
    <div class="step-panel" data-on="arch h_enc" data-focus="h_enc">
      <div class="step-kicker">2-қадам · сол жақ жартысы</div>
      <h4>Энкодер бастапқы сөйлемді оқиды</h4>
      <p>Токендердің ID-лері векторларға айналады, оларға позиция қосылады, содан кейін энкодердің N қабаты әр векторды бүкіл сөйлемді ескере отырып қайта жазады. Қанша токен кірсе, сонша вектор шығады.</p>
    </div>
    <div class="step-panel" data-on="arch h_mem" data-focus="h_mem">
      <div class="step-kicker">3-қадам · көпір</div>
      <h4>Жоғарғы энкодердің шығысы декодерге жад болады</h4>
      <p>Энкодер әр бастапқы токенге бір вектордан береді. Декодер түпнұсқа туралы бұдан басқа ештеңе білмейді. Жад <em>жоғарғы</em> энкодерден декодердің <em>әр</em> қабатына келеді, «қабаттан сәйкес қабатқа» емес.</p>
    </div>
    <div class="step-panel" data-on="arch h_dec" data-focus="h_dec">
      <div class="step-kicker">4-қадам · оң жақ жартысы</div>
      <h4>Декодер жауапты жазады</h4>
      <p>Декодердің екі кірісі бар: энкодер жады және аударманың <code>&lt;START&gt;</code> токенінен басталатын, жазылып қойған бөлігі. Оның әр қабаты артқа, өз префиксіне, және түпнұсқа жадына қарайды.</p>
    </div>
    <div class="step-panel" data-on="arch h_out" data-focus="h_out">
      <div class="step-kicker">5-қадам · шығыс қабаты</div>
      <h4>Векторлардан сөз ықтималдықтарына</h4>
      <p>Linear әр позицияның векторын сөздік өлшеміне дейін созады, softmax сандарды үлестірімге айналдырады. Келесі сөз содан алынады.</p>
    </div>
    <div class="step-panel" data-on="loop" data-focus="loop">
      <div class="step-kicker">6-қадам · генерация</div>
      <h4>Аударма бір-бір токеннен жазылады</h4>
      <p>Таңдалған сөз декодердің кірісіне қосылады да, декодер <code>&lt;END&gt;</code> шығарғанша қайта іске қосыла береді. Осы уақыт ішінде энкодер бір-ақ рет жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="same" data-focus="same">
      <div class="step-kicker">7-қадам · ескерту</div>
      <h4>Құрылысы бірдей, салмақтары әртүрлі</h4>
      <p>Encoder 1 мен Encoder 6-ның құрылысы да, тензор пішіндері де бірдей, бірақ әрқайсысының өз салмақтары бар. Сондықтан алты қабат бір функцияны қайталамайды, алты түрлі функцияны есептейді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> энкодер түпнұсқаны бір рет жадқа айналдырады, әр токенге бір вектордан, ал декодер осы жад пен өз префиксіне қарап отырып, аударманы қадам сайын жазады.</div>

<hr>

<h2 id="layer-overview">2-шолу. Энкодер мен декодер қабатының іші</h2>

<p>Әр жартының бір қабатын ашайық. Энкодер қабаты екі ішкі қабаттан тұрады: self-attention-де токендер ақпарат алмасады, ал Feed Forward әр токенді жеке өңдейді. Әр ішкі қабат Add &amp; Norm-мен қапталған: кіріс шығысқа қосылады да, қосынды нормаланады. Декодер қабаты да солай құрылған, бірақ ішкі қабаты үшеу: оның өз зейіні мен Feed Forward арасына энкодер жадына қарайтын cross-attention қойылған, ал декодердің өз зейіні себептік маскамен жабылған.</p>

<div class="stage" id="stageLy" tabindex="0">
  <div class="stage-figure">
<svg id="ly" viewBox="0 0 960 560" role="img" aria-label="Энкодер қабаты мен декодер қабаты: ішкі қабаттар, қалдық байланыстар және жад">
  <style>
    #ly { font-family: Helvetica, Arial, sans-serif; }
    #ly text { fill: #111111; }
    #ly .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ly .offt { fill: #A29C92; font-size: 14px; }
    #ly .offs { fill: #A29C92; font-size: 12px; }
    #ly .is-focus .offt, #ly .is-focus .offs { font-weight: 400; }
    #ly .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ly .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ly .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ly .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ly .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ly .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ly .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ly .lbl { font-size: 15px; }
    #ly .lbl-b { font-size: 15px; font-weight: 700; }
    #ly .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ly .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ly .cap { font-size: 13px; fill: #5E5850; }
    #ly .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ly .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ly .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ly .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ly .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ly .band-y { fill: #FFF3C4; }
    #ly .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ly-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ly-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ly-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="ly-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ly-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ly-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ly-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="erow" data-only="1"><text x="40" y="96" class="lbl-b">Энкодер қабаты × N</text><path d="M40 175 H640" stroke="#5E5850" stroke-width="2" fill="none"/><text x="40" y="205" class="cap">X · [L, d]</text><rect x="150" y="130" width="130" height="90" rx="8" class="br"/><text x="215.0" y="172" class="lbl-b" text-anchor="middle" style="font-size:14px">Multi-Head</text><text x="215.0" y="190" class="lbl-b" text-anchor="middle" style="font-size:14px">Attention</text><rect x="300" y="130" width="56" height="90" rx="8" class="bx"/><text x="328.0" y="172" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="328.0" y="190" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><rect x="380" y="130" width="130" height="90" rx="8" class="by"/><text x="445.0" y="180" class="lbl-b" text-anchor="middle" style="font-size:14px">Feed Forward</text><rect x="530" y="130" width="56" height="90" rx="8" class="bx"/><text x="558.0" y="172" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="558.0" y="190" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><path d="M130 175 C 120 90, 328 90, 328 126" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M365 175 C 355 90, 558 90, 558 126" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M640 175 H668" class="edge" marker-end="url(#ly-arw)"/><foreignObject x="676" y="150.1" width="130" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="H^N"></span> · [L, d]</span></div></foreignObject><text x="676" y="192" class="cap">түпнұсқа жады</text></g>
  <g data-key="drow" data-only="1"><text x="40" y="346" class="lbl-b">Декодер қабаты × N</text><path d="M40 425 H860" stroke="#5E5850" stroke-width="2" fill="none"/><text x="40" y="455" class="cap">Y · [T, d]</text><rect x="120" y="380" width="110" height="90" rx="8" class="br"/><text x="175.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Masked</text><text x="175.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Attention</text><rect x="246" y="380" width="50" height="90" rx="8" class="bx"/><text x="271.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="271.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><rect x="312" y="380" width="110" height="90" rx="8" class="br"/><text x="367.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Cross-</text><text x="367.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Attention</text><rect x="438" y="380" width="50" height="90" rx="8" class="bx"/><text x="463.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="463.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><rect x="504" y="380" width="110" height="90" rx="8" class="by"/><text x="559.0" y="430" class="lbl-b" text-anchor="middle" style="font-size:14px">Feed Forward</text><rect x="630" y="380" width="50" height="90" rx="8" class="bx"/><text x="655.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="655.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><path d="M100 425 C 90 340, 270 340, 270 376" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M302 425 C 292 340, 462 340, 462 376" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M494 425 C 484 340, 654 340, 654 376" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M860 425 H888" class="edge" marker-end="url(#ly-arw)"/><text x="892" y="420" class="cap">Linear</text><text x="892" y="436" class="cap">+ Softmax</text><path d="M720 200 V300 H367 V376" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ly-arwr)"/><foreignObject x="560" y="272.82" width="95" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="K, V \leftarrow H^N"></div></foreignObject></g>
  <g data-key="r_in" data-only="1"><rect x="144" y="124" width="448" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_att" data-only="1"><rect x="144" y="124" width="142" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_ff" data-only="1"><rect x="374" y="124" width="142" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_an" data-only="1"><rect x="294" y="124" width="68" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/><rect x="524" y="124" width="68" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_mask" data-only="1"><rect x="114" y="374" width="122" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_cross" data-only="1"><rect x="306" y="374" width="122" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_dff" data-only="1"><rect x="498" y="374" width="188" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Бірдей қабаттардан тұратын екі стек</h4>
      <p>Энкодер қабаты мен декодер қабаты бөлектелген. Екеуін де ашып, салыстырайық: энкодерде екі ішкі қабат, декодерде үшеу, олардың бірі модельдің екі жартысын байланыстырады.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_in" data-focus="r_in">
      <div class="step-kicker">2-қадам · пішін</div>
      <h4>Қабат пішінді өзгертпейді</h4>
      <p>Энкодер қабатының кірісінде «токендер × d_model» матрицасы, шығысында пішіні дәл сондай матрица. Сондықтан қабаттардан кез келген тереңдікте стек жинауға болады. Мысалда бұл <code>[3, 4]</code>.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_att" data-focus="r_att">
      <div class="step-kicker">3-қадам · self-attention</div>
      <h4>Токендер сөйлесетін жалғыз орын</h4>
      <p>Әр токеннің векторы сөйлемдегі барлық токен векторларының, өзін қоса алғанда, салмақталған қосындысы ретінде қайта жиналады. Осылайша «You are welcome» ішіндегі «welcome» зат есім «welcome»-нан өзгеше болады.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_ff" data-focus="r_ff">
      <div class="step-kicker">4-қадам · Feed Forward</div>
      <h4>Әр токен бөлек өңделеді</h4>
      <p>ReLU бар екі қабатты желі: векторды кеңейтеді (әдетте төрт есе) және қайта қысады. Барлық позицияға бір желі, бірақ ол әрқайсысына тәуелсіз қолданылады.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_an" data-focus="r_an">
      <div class="step-kicker">5-қадам · Add &amp; Norm</div>
      <h4>Қысқа жол және нормалау</h4>
      <p>Сары доғалар residual-ды көрсетеді: ішкі қабат векторды алмастырмайды, оған түзету енгізеді. LayerNorm әр жолдың масштабын теңестіреді. Толығырақ 5-тараудың Add &amp; Norm бөлімінде.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_mask" data-focus="r_mask">
      <div class="step-kicker">6-қадам · masked self-attention</div>
      <h4>Декодер тек артқа қарайды</h4>
      <p>Декодердің бірінші ішкі қабаты дәл сондай зейінді есептейді, бірақ себептік маскамен: <code>i</code> позициясы өзін және өзіне дейінгі позицияларды көреді. Әйтпесе оқыту кезінде модель жауапты алдын ала көріп қояр еді.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_cross" data-focus="r_cross">
      <div class="step-kicker">7-қадам · cross-attention</div>
      <h4>Сұраныстар өзінікі, кілттер өзгенікі</h4>
      <p>Сұраныстар декодерден, кілттер мен мәндер энкодер жадынан келеді. Мұнда аударма түпнұсқамен «салыстырылады»; түпнұсқада болашақ жоқ, сондықтан себептік маска керек емес.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_dff" data-focus="r_dff">
      <div class="step-kicker">8-қадам · шығыс</div>
      <h4>Feed Forward және келесі токен</h4>
      <p>Одан әрі сол Feed Forward пен Add &amp; Norm. Декодердің соңғы қабатының шығысы Linear + Softmax-қа барады, ал энкодердің шығысы ешқашан сөзге айналмайды, ол тек жад қызметін атқарады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> энкодер қабаты екі ішкі қабаттан, декодер қабаты үшеуден тұрады. Әрі қарай сол аударма мысалында схемамен төменнен жоғары жүреміз: токен ID-лерінен шығыс сөздердің ықтималдықтарына дейін, әр тарауда бір блок.</div>

<hr>
<h2 id="embedding">1-тарау. Embedding: токен қалай векторға айналады</h2>

<p>Энкодер мен декодер жұмысты сөздерден емес, олардың сандық көрінісінен бастайды. Алдымен токендер ID алады, содан кейін ID үйретілетін эмбеддингтер кестесінен жол таңдайды. Кіріс және шығыс тізбектердің кестелері бөлек.</p>

<p>Мұнда екі қадам бар, оларды шатастырмаған жөн. Бірінші қадам <strong>токендеу</strong>: мәтін токендерге бөлінеді, әр токен тұрақты сөздік бойынша бүтін санмен алмастырылады. Бұл қадамда ештеңе оқытылмайды, бұл сәйкестік кестесінен кәдімгі іздеу; <code>62</code> санының өзі ештеңе білдірмейді және <code>17</code> санынан үлкен де, кіші де емес.</p>

<p>Екінші қадам <strong>embedding</strong>-тің өзі. Өлшемі <code>|V| × d_model</code> болатын үйретілетін <code>E</code> матрицасы бар: сөздіктің әр сөзіне бір жолдан. ID жол нөмірі болып қызмет етеді, сөйтіп токен <code>d_model</code> саннан тұратын векторға айналады. Үйретілетіні осы сандар: градиент кесте жолдарын түзетеді, сондықтан мәтіндерде ұқсас қолданылатын сөздер уақыт өте жақын векторлар алады.</p>

<div class="math-display" data-tex="x_j = E[\mathrm{id}_j] = \mathrm{onehot}(\mathrm{id}_j)\, E, \qquad E \in \mathbb{R}^{|V| \times d_{model}}"></div>

<div class="callout-blue"><strong>Неге мұны көбейту түрінде жазады:</strong> жолды индекс бойынша таңдау мен one-hot векторды матрицаға көбейту бірдей нәтиже береді. Іске асыруларда жол индекс бойынша алына салады, бұл жылдамырақ. Көбейту түріндегі жазба embedding неге кәдімгі сызықтық қабат сияқты оқытылатынын түсіндіреді: оқыту қадамында дәл кірісте кездескен токеннің жолы ғана түзетіледі.</div>

<p>Классикалық Transformer-де екі кесте бар. <strong>Input Embedding</strong> бастапқы тілге, <strong>Output Embedding</strong> аударма тіліне қызмет етеді. Екінші кесте дайын аудармамен емес, <strong>оңға жылжытылған</strong> аудармамен жұмыс істейді: бірінші позицияға қызметтік <code>&lt;START&gt;</code> қойылады, ал нысананың соңғы токені алынып тасталады. Осылайша әр позицияда декодер тек «айтылып қойғанды» көреді, ал өзі болжауы керек сөзді ешқашан көрмейді.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · бүкіл жолда сол деректер</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Орнына қоямыз</span>
      <div class="math-display worked-math" data-tex="\text{are} \rightarrow \mathrm{id} = 62 \rightarrow E[62]"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Нәтиже</span>
      <div class="math-display worked-math" data-tex="x_1 = (-0.3,\; 0.5,\; 0.2,\; 0.8)"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> жеке координаталардың жеке мағынасы жоқ: «сыпайылық осі» деген болмайды. Маңыздысы бір ғана нәрсе: бірдей ID әрдайым бірдей жолды алып шығады, ал жолдардың бір-біріне жақындығын модель өзі реттейді.</p>
</div>

<p>Сөйлем екі кестеден де қалай өтетінін қадамдап көрейік.</p>

<div class="stage" id="stageEm" tabindex="0">
  <div class="stage-figure">
<svg id="em" viewBox="0 0 960 560" role="img" aria-label="Embedding: трансформер схемасы, содан кейін токендер, ID және эмбеддинг кестелері">
  <style>
    #em { font-family: Helvetica, Arial, sans-serif; }
    #em text { fill: #111111; }
    #em .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #em .offt { fill: #A29C92; font-size: 14px; }
    #em .offs { fill: #A29C92; font-size: 12px; }
    #em .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #em .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #em .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #em .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #em .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #em .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #em .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #em .lbl { font-size: 15px; }
    #em .lbl-b { font-size: 15px; font-weight: 700; }
    #em .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #em .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #em .cap { font-size: 13px; fill: #5E5850; }
    #em .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #em .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #em .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #em .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #em .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #em .band-y { fill: #FFF3C4; }
    #em .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="em-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="em-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="em-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V160 H480 V240 H533" class="line" marker-end="url(#em-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#em-arwo)"/>
<path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text>
<text x="754" y="236" class="offs">× N</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text><circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text>
<rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text>
<text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text>
<text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330" y="447" class="lbl-b" text-anchor="middle">Input Embedding</text><rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630" y="447" class="lbl-b" text-anchor="middle">Output Embedding</text>
  </g>
  <g data-key="tok" data-only="1"><text x="40" y="95" class="ttl">токендер</text><rect x="200" y="70" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="95.0" class="lbl" text-anchor="middle">You</text><rect x="350" y="70" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="95.0" class="lbl" text-anchor="middle">are</text><rect x="500" y="70" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="95.0" class="lbl" text-anchor="middle">welcome</text><rect x="650" y="70" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="95.0" class="cap" text-anchor="middle">PAD</text></g>
  <g data-key="ids" data-only="1"><text x="40" y="185" class="ttl">сөздік ID-і</text><path d="M260 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M410 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M560 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M710 114 V152" class="edge" marker-end="url(#em-arw)"/><rect x="200" y="160" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="185.0" class="id" text-anchor="middle">57</text><rect x="350" y="160" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="185.0" class="id" text-anchor="middle">62</text><rect x="500" y="160" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="185.0" class="id" text-anchor="middle">17</text><rect x="650" y="160" width="120" height="40" rx="8" class="chip"/><text x="710.0" y="185.0" class="id" text-anchor="middle">1</text></g>
  <g data-key="tbl" data-only="1"><foreignObject x="400" y="239.46" width="220" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="E_{in}"></span> кестесі (үзінді)</span></div></foreignObject><text x="442.0" y="282" class="cap" text-anchor="middle">x1</text><text x="532.0" y="282" class="cap" text-anchor="middle">x2</text><text x="622.0" y="282" class="cap" text-anchor="middle">x3</text><text x="712.0" y="282" class="cap" text-anchor="middle">x4</text><text x="388" y="312.0" class="lbl" text-anchor="end">57 · You</text><rect x="400" y="290" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="312.0" class="num" text-anchor="middle">0.2</text><rect x="490" y="290" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="312.0" class="num" text-anchor="middle">−0.4</text><rect x="580" y="290" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="312.0" class="num" text-anchor="middle">0.7</text><rect x="670" y="290" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="312.0" class="num" text-anchor="middle">0.1</text><text x="388" y="352.0" class="lbl" text-anchor="end">62 · are</text><rect x="400" y="330" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="352.0" class="num" text-anchor="middle">−0.3</text><rect x="490" y="330" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="352.0" class="num" text-anchor="middle">0.5</text><rect x="580" y="330" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="352.0" class="num" text-anchor="middle">0.2</text><rect x="670" y="330" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="352.0" class="num" text-anchor="middle">0.8</text><text x="388" y="392.0" class="lbl" text-anchor="end">17 · welcome</text><rect x="400" y="370" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="392.0" class="num" text-anchor="middle">0.9</text><rect x="490" y="370" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="392.0" class="num" text-anchor="middle">0.1</text><rect x="580" y="370" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="392.0" class="num" text-anchor="middle">−0.2</text><rect x="670" y="370" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="392.0" class="num" text-anchor="middle">0.4</text><text x="388" y="432.0" class="lbl" text-anchor="end">1 · PAD</text><rect x="400" y="410" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="432.0" class="num" text-anchor="middle">0.0</text><rect x="490" y="410" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="432.0" class="num" text-anchor="middle">0.0</text><rect x="580" y="410" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="432.0" class="num" text-anchor="middle">0.0</text><rect x="670" y="410" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="432.0" class="num" text-anchor="middle">0.0</text></g>
  <g data-key="sel" data-only="1"><rect x="347" y="67" width="126" height="46" rx="10" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="347" y="157" width="126" height="46" rx="10" fill="none" stroke="#C29E08" stroke-width="2.2"/><path d="M410 206 V238 H170 V347 H286" class="edge-y" marker-end="url(#em-arwy)"/><rect x="396" y="326" width="362" height="42" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><text x="400" y="500" class="cap" style="fill:#8C7106">ID 62 деген жай ғана жол нөмірі: есептеу емес, іздеу</text></g>
  <g data-key="shape" data-only="1"><text x="790" y="355" class="shape">4 × 4</text><text x="790" y="378" class="cap">4 токен × d = 4</text><text x="400" y="500" class="cap">бірдей токен әрдайым бірдей жолды алып шығады, мұнда позиция әлі жоқ</text></g>
  <g data-key="shift" data-only="1"><text x="40" y="115" class="ttl">аударма нысанасы</text><rect x="200" y="90" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="115.0" class="lbl" text-anchor="middle">Қош</text><rect x="350" y="90" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="115.0" class="lbl" text-anchor="middle">келдіңіз</text><rect x="500" y="90" width="120" height="40" rx="8" class="chip-sp"/><text x="560.0" y="115.0" class="cap" text-anchor="middle">&lt;END&gt;</text><rect x="650" y="90" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="115.0" class="cap" text-anchor="middle">PAD</text><text x="40" y="275" class="ttl">декодер кірісі</text><rect x="200" y="250" width="120" height="40" rx="8" class="by"/><text x="260.0" y="275.0" class="cap" text-anchor="middle">&lt;START&gt;</text><rect x="350" y="250" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="275.0" class="lbl" text-anchor="middle">Қош</text><rect x="500" y="250" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="275.0" class="lbl" text-anchor="middle">келдіңіз</text><rect x="650" y="250" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="275.0" class="cap" text-anchor="middle">&lt;END&gt;</text><path d="M260 134 L410 244" class="edge" marker-end="url(#em-arw)"/><path d="M410 134 L560 244" class="edge" marker-end="url(#em-arw)"/><path d="M560 134 L710 244" class="edge" marker-end="url(#em-arw)"/><path d="M670 100 L750 120" stroke="#C30B0A" stroke-width="2"/><text x="710" y="160" class="cap" style="fill:#C30B0A" text-anchor="middle">алынады</text><text x="260" y="315" class="cap" style="fill:#8C7106" text-anchor="middle">басына қосылды</text><text x="260" y="80" class="cap" text-anchor="middle">1-позиция</text><text x="410" y="80" class="cap" text-anchor="middle">2-позиция</text><text x="560" y="80" class="cap" text-anchor="middle">3-позиция</text><text x="710" y="80" class="cap" text-anchor="middle">4-позиция</text><text x="200" y="380" class="cap">әр позицияда декодер тек «айтылғанды» көреді, ал болжайтын сөзін ешқашан көрмейді</text></g>
  <g data-key="dtok" data-only="1"><text x="40" y="95" class="ttl">декодер кірісі</text><rect x="200" y="70" width="120" height="40" rx="8" class="chip-sp"/><text x="260.0" y="95.0" class="cap" text-anchor="middle">&lt;START&gt;</text><rect x="350" y="70" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="95.0" class="lbl" text-anchor="middle">Қош</text><rect x="500" y="70" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="95.0" class="lbl" text-anchor="middle">келдіңіз</text><rect x="650" y="70" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="95.0" class="cap" text-anchor="middle">&lt;END&gt;</text></g>
  <g data-key="dids" data-only="1"><text x="40" y="185" class="ttl">сөздік ID-і</text><path d="M260 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M410 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M560 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M710 114 V152" class="edge" marker-end="url(#em-arw)"/><rect x="200" y="160" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="185.0" class="id" text-anchor="middle">2</text><rect x="350" y="160" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="185.0" class="id" text-anchor="middle">81</text><rect x="500" y="160" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="185.0" class="id" text-anchor="middle">93</text><rect x="650" y="160" width="120" height="40" rx="8" class="chip"/><text x="710.0" y="185.0" class="id" text-anchor="middle">3</text></g>
  <g data-key="dtbl" data-only="1"><foreignObject x="400" y="239.46" width="258" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="E_{out}"></span> кестесі (басқа, өзінікі)</span></div></foreignObject><text x="442.0" y="282" class="cap" text-anchor="middle">x1</text><text x="532.0" y="282" class="cap" text-anchor="middle">x2</text><text x="622.0" y="282" class="cap" text-anchor="middle">x3</text><text x="712.0" y="282" class="cap" text-anchor="middle">x4</text><text x="388" y="312.0" class="lbl" text-anchor="end">2 · &lt;START&gt;</text><rect x="400" y="290" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="312.0" class="num" text-anchor="middle">0.1</text><rect x="490" y="290" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="312.0" class="num" text-anchor="middle">0.7</text><rect x="580" y="290" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="312.0" class="num" text-anchor="middle">−0.1</text><rect x="670" y="290" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="312.0" class="num" text-anchor="middle">0.4</text><text x="388" y="352.0" class="lbl" text-anchor="end">81 · Қош</text><rect x="400" y="330" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="352.0" class="num" text-anchor="middle">0.6</text><rect x="490" y="330" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="352.0" class="num" text-anchor="middle">−0.2</text><rect x="580" y="330" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="352.0" class="num" text-anchor="middle">0.3</text><rect x="670" y="330" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="352.0" class="num" text-anchor="middle">0.5</text><text x="388" y="392.0" class="lbl" text-anchor="end">93 · келдіңіз</text><rect x="400" y="370" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="392.0" class="num" text-anchor="middle">−0.4</text><rect x="490" y="370" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="392.0" class="num" text-anchor="middle">0.8</text><rect x="580" y="370" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="392.0" class="num" text-anchor="middle">0.2</text><rect x="670" y="370" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="392.0" class="num" text-anchor="middle">0.1</text><text x="388" y="432.0" class="lbl" text-anchor="end">3 · &lt;END&gt;</text><rect x="400" y="410" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="432.0" class="num" text-anchor="middle">0.3</text><rect x="490" y="410" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="432.0" class="num" text-anchor="middle">0.1</text><rect x="580" y="410" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="432.0" class="num" text-anchor="middle">−0.5</text><rect x="670" y="410" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="432.0" class="num" text-anchor="middle">0.6</text></g>
  <g data-key="fin" data-only="1"><text x="180" y="120" class="ttl">Input Embedding → энкодер</text><text x="211.0" y="142" class="cap" text-anchor="middle">x1</text><text x="279.0" y="142" class="cap" text-anchor="middle">x2</text><text x="347.0" y="142" class="cap" text-anchor="middle">x3</text><text x="415.0" y="142" class="cap" text-anchor="middle">x4</text><text x="168" y="172.0" class="lbl" text-anchor="end">You</text><rect x="180" y="150" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="172.0" class="num" text-anchor="middle">0.2</text><rect x="248" y="150" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="172.0" class="num" text-anchor="middle">−0.4</text><rect x="316" y="150" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="384" y="150" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="172.0" class="num" text-anchor="middle">0.1</text><text x="168" y="212.0" class="lbl" text-anchor="end">are</text><rect x="180" y="190" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="212.0" class="num" text-anchor="middle">−0.3</text><rect x="248" y="190" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="212.0" class="num" text-anchor="middle">0.5</text><rect x="316" y="190" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="212.0" class="num" text-anchor="middle">0.2</text><rect x="384" y="190" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="212.0" class="num" text-anchor="middle">0.8</text><text x="168" y="252.0" class="lbl" text-anchor="end">welcome</text><rect x="180" y="230" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="252.0" class="num" text-anchor="middle">0.9</text><rect x="248" y="230" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="252.0" class="num" text-anchor="middle">0.1</text><rect x="316" y="230" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="252.0" class="num" text-anchor="middle">−0.2</text><rect x="384" y="230" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="252.0" class="num" text-anchor="middle">0.4</text><text x="168" y="292.0" class="lbl" text-anchor="end">PAD</text><rect x="180" y="270" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="292.0" class="num" text-anchor="middle">0.0</text><rect x="248" y="270" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="292.0" class="num" text-anchor="middle">0.0</text><rect x="316" y="270" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="292.0" class="num" text-anchor="middle">0.0</text><rect x="384" y="270" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="292.0" class="num" text-anchor="middle">0.0</text><text x="650" y="120" class="ttl">Output Embedding → декодер</text><text x="681.0" y="142" class="cap" text-anchor="middle">x1</text><text x="749.0" y="142" class="cap" text-anchor="middle">x2</text><text x="817.0" y="142" class="cap" text-anchor="middle">x3</text><text x="885.0" y="142" class="cap" text-anchor="middle">x4</text><text x="638" y="172.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="650" y="150" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="172.0" class="num" text-anchor="middle">0.1</text><rect x="718" y="150" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="786" y="150" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="172.0" class="num" text-anchor="middle">−0.1</text><rect x="854" y="150" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="172.0" class="num" text-anchor="middle">0.4</text><text x="638" y="212.0" class="lbl" text-anchor="end">Қош</text><rect x="650" y="190" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="212.0" class="num" text-anchor="middle">0.6</text><rect x="718" y="190" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="212.0" class="num" text-anchor="middle">−0.2</text><rect x="786" y="190" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="212.0" class="num" text-anchor="middle">0.3</text><rect x="854" y="190" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="212.0" class="num" text-anchor="middle">0.5</text><text x="638" y="252.0" class="lbl" text-anchor="end">келдіңіз</text><rect x="650" y="230" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="252.0" class="num" text-anchor="middle">−0.4</text><rect x="718" y="230" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="252.0" class="num" text-anchor="middle">0.8</text><rect x="786" y="230" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="252.0" class="num" text-anchor="middle">0.2</text><rect x="854" y="230" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="252.0" class="num" text-anchor="middle">0.1</text><text x="638" y="292.0" class="lbl" text-anchor="end">&lt;END&gt;</text><rect x="650" y="270" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="292.0" class="num" text-anchor="middle">0.3</text><rect x="718" y="270" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="292.0" class="num" text-anchor="middle">0.1</text><rect x="786" y="270" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="292.0" class="num" text-anchor="middle">−0.5</text><rect x="854" y="270" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="292.0" class="num" text-anchor="middle">0.6</text><text x="180" y="340" class="shape" style="fill:#245A98">[4, 4]</text><text x="650" y="340" class="shape" style="fill:#245A98">[4, 4]</text><path d="M430 420 H530" class="edge-y" marker-end="url(#em-arwy)"/><text x="480" y="405" class="cap" style="fill:#8C7106" text-anchor="middle">әрі қарай</text><text x="545" y="425" class="lbl-b" style="fill:#8C7106">+ Position Encoding</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Екі кіріс, екі Embedding блогы</h4>
      <p>Энкодердің астындағы <strong>Input Embedding</strong> пен декодердің астындағы <strong>Output Embedding</strong> бөлектелген. Сол жақта бастапқы сөйлем, оң жақта аударманың белгілі бөлігі. Олардан жоғары тұрғанның бәрі бұл тарауда қолданылмайды.</p>
    </div>
    <div class="step-panel" data-on="tok ids" data-focus="ids">
      <div class="step-kicker">2-қадам · токендеу</div>
      <h4>Алдымен токендер ID алады</h4>
      <p>Сөздік әр токенге бүтін сан сәйкестендіреді: You → 57, are → 62, welcome → 17, PAD → 1. Мұнда ештеңе оқытылмайды, санның өзі де ештеңе білдірмейді: 62 саны 17-ден «үлкен» емес.</p>
    </div>
    <div class="step-panel" data-on="tok ids tbl sel" data-focus="sel">
      <div class="step-kicker">3-қадам · жолды іздеу</div>
      <h4>ID кестенің жолын таңдайды</h4>
      <p>ID үйретілетін <span class="math-inline" data-tex="E_{in}"></span> кестесіндегі жол нөмірі болып қызмет етеді. ID-і 62 болатын «are» токені <code>(−0.3, 0.5, 0.2, 0.8)</code> жолын алып шығады, оның векторы осы.</p>
    </div>
    <div class="step-panel" data-on="tok ids tbl shape" data-focus="shape">
      <div class="step-kicker">4-қадам · нәтиже</div>
      <h4>Әр токен векторға айналды</h4>
      <p>Кіріс қабаты әр токенге ұзындығы бірдей вектор береді: 4 токен × 4 сан. Жолдар токендердің ретімен тұр, бірақ векторлардың өзінде рет туралы ақпарат жоқ.</p>
    </div>
    <div class="step-panel" data-on="shift" data-focus="shift">
      <div class="step-kicker">5-қадам · декодер кірісі</div>
      <h4>Аударма оңға жылжытылады</h4>
      <p>Оқыту кезінде нысананың басына <code>&lt;START&gt;</code> қойылады, ал соңғы токен түсіп қалады. Декодер <code>&lt;START&gt; → Қош → келдіңіз → &lt;END&gt;</code> тізбегін алады.</p>
    </div>
    <div class="step-panel" data-on="dtok dids dtbl" data-focus="dtbl">
      <div class="step-kicker">6-қадам · декодер кестесі</div>
      <h4>Декодердің өз кестесі бар</h4>
      <p>Жылжытылған қатар да ID-лерге айналады, бірақ жолдар басқа үйретілетін <span class="math-inline" data-tex="E_{out}"></span> кестесінен алынады: аударма тілінің сөздігі бөлек.</p>
    </div>
    <div class="step-panel" data-on="fin" data-focus="fin">
      <div class="step-kicker">7-қадам · әрі қарай не болады</div>
      <h4>Позиция қосылар алдындағы екі 4 × 4 матрица</h4>
      <p>Екі тармақ та өлшемі 4 болатын векторлар тізбегін берді. Келесі блок оларға позиция туралы ақпарат қосады, ол 2-тарауда.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> осы қадамнан кейін әр токен өлшемі бірдей вектормен берілген. Сөздердің реті әзірге қосылған жоқ, ол келесі тарауда пайда болады.</div>

<hr>

<h2 id="position">2-тарау. Position Encoding: ретті қалай қосуға болады</h2>

<p>Self-attention позицияларды параллель өңдейді, сондықтан эмбеддингке позиция коды бөлек қосылады.</p>

<p>Онсыз сөздердің реті жоғалады. Attention әр токеннің әр токенмен байланысын скаляр көбейтінділер арқылы есептейді, ал бұл операция үшін жолдардың қандай ретпен тұрғаны бәрібір. Кірістегі сөздердің орнын ауыстырсаңыз, шығыс та дәл солай ауысады, бірақ мазмұны өзгермейді. Ретті сандардың өзіне енгізу керек.</p>

<p>Классикалық шешім <strong>синусоидалық код</strong> деп аталады: әр <code>pos</code> позициясы үшін ұзындығы сол <code>d_model</code> болатын вектор алдын ала есептеледі, жұп координаталар синусты, тақ координаталар косинусты алады, ал жиілік координата индексі өскен сайын геометриялық прогрессиямен азаяды.</p>

<div class="math-display" data-tex="PE(pos,\,2i) = \sin\!\left(\frac{pos}{10000^{2i/d_{model}}}\right), \qquad PE(pos,\,2i{+}1) = \cos\!\left(\frac{pos}{10000^{2i/d_{model}}}\right)"></div>

<p>Әртүрлі жиілікті <code>10000^(2i/d)</code> бөлімі береді. Координаталардың алғашқы жұптары тез тербеледі де, көрші позицияларды жақсы ажыратады; соңғылары өте баяу өзгереді, сөйлем бойында дерлік тұрақты болып, шамамен «басы, ортасы, соңы» екенін көрсетеді. Бәрі бірге позицияның екілік жазбасына ұқсайды, тек үздіксіз.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · d = 4, 1-позиция</div>
  <div class="worked-trace">
    <div class="worked-trace-title">PE(1) жолын формуламен есептейміз</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">i = 0</div>
      <div class="math-display worked-trace-math" data-tex="\sin(1) = 0.841,\quad \cos(1) = 0.540"></div>
      <div class="worked-trace-note">жылдам жұп: көрші позициялар арасында айтарлықтай өзгереді</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">i = 1</div>
      <div class="math-display worked-trace-math" data-tex="\sin(0.01) = 0.010,\quad \cos(0.01) = 1.000"></div>
      <div class="worked-trace-note">баяу жұп: қысқа сөйлемдерде қозғалмайды десе де болады</div>
    </div>
  </div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Қосамыз</span>
      <div class="math-display worked-math" data-tex="(-0.3,\,0.5,\,0.2,\,0.8) + (0.841,\,0.540,\,0.010,\,1.000)"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Нәтиже</span>
      <div class="math-display worked-math" data-tex="x_1 = (0.541,\; 1.040,\; 0.210,\; 1.800)"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бір ғана қосылғыш координаталарға әркелкі әсер етті: біріншісі 0.841-ге жылжыды, үшіншісі небәрі 0.010-ға. Позиция туралы ақпарат «жылдам» координаталарға түсті, ал «баяулары» түгелге жуық токеннің мазмұнына қалды.</p>
</div>

<div class="callout-blue"><strong>Неге жанына жалғамай, қосады:</strong> конкатенация ағынның енін үлкейтер еді, ал оны әр блоктағы қалдық байланыстар сақтауға міндетті. Қосу <code>[L, d]</code> пішінін өзгертпейді, ал позицияның үлесі мен сөздің үлесін желі қажет болса өзі ажырата алады: бұған attention ішіндегі сызықтық проекциялар жеткілікті.</div>

<div class="callout-yellow"><strong>Іске асыру туралы:</strong> синусоидалық код жалғыз нұсқа емес. Түпнұсқа мақалада оны үйретілетін позициялар кестесімен салыстырып, іс жүзінде бірдей сапа алған; қазіргі модельдерде үйретілетін позиция векторлары немесе RoPE жиірек кездеседі, ол кіріске қосудың орнына Q мен K-ны бұрады. «Позиция сандарға айқын енгізіледі» деген идея бұдан өзгермейді.</div>

<p>Қадамдап көрейік: мәселе, позициялар коды, формуламен есептелген бір жол және екі тармақтағы қосу.</p>

<div class="stage" id="stagePs" tabindex="0">
  <div class="stage-figure">
<svg id="ps" viewBox="0 0 960 560" role="img" aria-label="Position Encoding: трансформер схемасы, содан кейін позициялар коды және оны эмбеддингпен қосу">
  <style>
    #ps { font-family: Helvetica, Arial, sans-serif; }
    #ps text { fill: #111111; }
    #ps .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ps .offt { fill: #A29C92; font-size: 14px; }
    #ps .offs { fill: #A29C92; font-size: 12px; }
    #ps .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ps .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ps .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ps .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ps .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ps .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ps .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ps .lbl { font-size: 15px; }
    #ps .lbl-b { font-size: 15px; font-weight: 700; }
    #ps .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ps .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ps .cap { font-size: 13px; fill: #5E5850; }
    #ps .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ps .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ps .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ps .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ps .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ps .band-y { fill: #FFF3C4; }
    #ps .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ps-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ps-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ps-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V160 H480 V240 H533" class="line" marker-end="url(#ps-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ps-arwo)"/>
<path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text>
<text x="754" y="236" class="offs">× N</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330" y="447" class="offt" text-anchor="middle">Input Embedding</text><rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630" y="447" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text>
<rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text>
<text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text>
<text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text><circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
  </g>
  <g data-key="prob" data-only="1"><text x="40" y="115" class="ttl">А реті</text><rect x="200" y="90" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="115.0" class="lbl" text-anchor="middle">You</text><rect x="350" y="90" width="120" height="40" rx="8" class="by"/><text x="410.0" y="115.0" class="lbl" text-anchor="middle">are</text><rect x="500" y="90" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="115.0" class="lbl" text-anchor="middle">welcome</text><rect x="650" y="90" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="115.0" class="cap" text-anchor="middle">PAD</text><text x="40" y="215" class="ttl">Б реті</text><rect x="200" y="190" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="215.0" class="lbl" text-anchor="middle">welcome</text><rect x="350" y="190" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="215.0" class="lbl" text-anchor="middle">You</text><rect x="500" y="190" width="120" height="40" rx="8" class="by"/><text x="560.0" y="215.0" class="lbl" text-anchor="middle">are</text><rect x="650" y="190" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="215.0" class="cap" text-anchor="middle">PAD</text><text x="200" y="300" class="lbl">E(are) = (−0.3, 0.5, 0.2, 0.8) екі ретте де</text><rect x="196" y="330" width="560" height="44" rx="8" class="br"/><text x="214" y="358" class="lbl" style="fill:#a30908">attention бәрін бәрімен салыстырады, кімнің қайда тұрғанын көрмейді</text></g>
  <g data-key="pem" data-only="1"><text x="190" y="120" class="ttl">PE: 4 позиция × 4 координата</text><text x="229.0" y="142" class="cap" text-anchor="middle">x1</text><text x="313.0" y="142" class="cap" text-anchor="middle">x2</text><text x="397.0" y="142" class="cap" text-anchor="middle">x3</text><text x="481.0" y="142" class="cap" text-anchor="middle">x4</text><text x="178" y="172.0" class="lbl" text-anchor="end">pos 0</text><rect x="190" y="150" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="274" y="150" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="358" y="150" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="442" y="150" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="172.0" class="num" text-anchor="middle">1.000</text><text x="178" y="212.0" class="lbl" text-anchor="end">pos 1</text><rect x="190" y="190" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="212.0" class="num" text-anchor="middle">0.841</text><rect x="274" y="190" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="212.0" class="num" text-anchor="middle">0.540</text><rect x="358" y="190" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="212.0" class="num" text-anchor="middle">0.010</text><rect x="442" y="190" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="212.0" class="num" text-anchor="middle">1.000</text><text x="178" y="252.0" class="lbl" text-anchor="end">pos 2</text><rect x="190" y="230" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="252.0" class="num" text-anchor="middle">0.909</text><rect x="274" y="230" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="252.0" class="num" text-anchor="middle">−0.416</text><rect x="358" y="230" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="252.0" class="num" text-anchor="middle">0.020</text><rect x="442" y="230" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="252.0" class="num" text-anchor="middle">1.000</text><text x="178" y="292.0" class="lbl" text-anchor="end">pos 3</text><rect x="190" y="270" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="292.0" class="num" text-anchor="middle">0.141</text><rect x="274" y="270" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="292.0" class="num" text-anchor="middle">−0.990</text><rect x="358" y="270" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="292.0" class="num" text-anchor="middle">0.030</text><rect x="442" y="270" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="292.0" class="num" text-anchor="middle">1.000</text><text x="190" y="340" class="cap">сандар сөзге емес, тек позиция нөміріне тәуелді</text></g>
  <g data-key="curves" data-only="1"><rect x="80" y="160" width="360" height="170" fill="#fff" stroke="#E4E1D7"/><text x="80" y="148" class="ttl">1–2 координаталар · жылдам</text><line x1="80" x2="440" y1="321.5" y2="321.5" stroke="#EEEBE3"/><text x="72" y="325.5" class="cap" text-anchor="end">-1</text><line x1="80" x2="440" y1="245.0" y2="245.0" stroke="#EEEBE3"/><text x="72" y="249.0" class="cap" text-anchor="end">0</text><line x1="80" x2="440" y1="168.5" y2="168.5" stroke="#EEEBE3"/><text x="72" y="172.5" class="cap" text-anchor="end">1</text><text x="80.0" y="348" class="cap" text-anchor="middle">0</text><text x="172.3" y="348" class="cap" text-anchor="middle">10</text><text x="264.6" y="348" class="cap" text-anchor="middle">20</text><text x="356.9" y="348" class="cap" text-anchor="middle">30</text><text x="440.0" y="348" class="cap" text-anchor="middle">39</text><polyline points="80.0,245.0 82.3,226.1 84.6,208.3 86.9,192.9 89.2,180.6 91.5,172.4 93.8,168.7 96.2,169.7 98.5,175.4 100.8,185.5 103.1,199.2 105.4,215.8 107.7,234.2 110.0,253.3 112.3,271.8 114.6,288.7 116.9,302.9 119.2,313.5 121.5,319.8 123.8,321.4 126.2,318.4 128.5,310.7 130.8,299.0 133.1,283.9 135.4,266.4 137.7,247.5 140.0,228.5 142.3,210.6 144.6,194.7 146.9,182.0 149.2,173.2 151.5,168.9 153.8,169.3 156.2,174.4 158.5,183.9 160.8,197.2 163.1,213.5 165.4,231.7 167.7,250.7 170.0,269.4 172.3,286.6 174.6,301.2 176.9,312.3 179.2,319.2 181.5,321.5 183.8,319.0 186.2,312.0 188.5,300.7 190.8,286.0 193.1,268.8 195.4,250.1 197.7,231.0 200.0,212.9 202.3,196.7 204.6,183.5 206.9,174.2 209.2,169.2 211.5,169.0 213.8,173.5 216.2,182.4 218.5,195.3 220.8,211.2 223.1,229.2 225.4,248.2 227.7,267.0 230.0,284.5 232.3,299.5 234.6,311.1 236.9,318.5 239.2,321.5 241.5,319.6 243.8,313.2 246.2,302.5 248.5,288.2 250.8,271.2 253.1,252.6 255.4,233.5 257.7,215.2 260.0,198.7 262.3,185.1 264.6,175.2 266.9,169.6 269.2,168.7 271.5,172.6 273.8,181.0 276.2,193.4 278.5,208.9 280.8,226.7 283.1,245.7 285.4,264.6 287.7,282.3 290.0,297.6 292.3,309.7 294.6,317.8 296.9,321.4 299.2,320.2 301.5,314.3 303.8,304.1 306.2,290.2 308.5,273.6 310.8,255.1 313.1,236.1 315.4,217.5 317.7,200.7 320.0,186.7 322.3,176.2 324.6,170.1 326.9,168.6 329.2,171.8 331.5,179.6 333.8,191.5 336.2,206.7 338.5,224.3 340.8,243.1 343.1,262.1 345.4,280.0 347.7,295.8 350.0,308.3 352.3,317.0 354.6,321.2 356.9,320.6 359.2,315.3 361.5,305.7 363.8,292.3 366.2,275.9 368.5,257.6 370.8,238.6 373.1,219.9 375.4,202.8 377.7,188.3 380.0,177.4 382.3,170.6 384.6,168.5 386.9,171.1 389.2,178.4 391.5,189.7 393.8,204.5 396.2,221.8 398.5,240.6 400.8,259.6 403.1,277.8 405.4,293.8 407.7,306.9 410.0,316.1 412.3,320.9 414.6,320.9 416.9,316.3 419.2,307.2 421.5,294.2 423.8,278.2 426.2,260.1 428.5,241.1 430.8,222.3 433.1,205.0 435.4,190.1 437.7,178.6 440.0,171.3" fill="none" stroke="#3576C0" stroke-width="2.4"/><polyline points="80.0,168.5 82.3,170.9 84.6,177.9 86.9,189.0 89.2,203.7 91.5,220.9 93.8,239.6 96.2,258.6 98.5,276.8 100.8,293.1 103.1,306.3 105.4,315.7 107.7,320.7 110.0,321.1 112.3,316.6 114.6,307.8 116.9,295.0 119.2,279.1 121.5,261.1 123.8,242.1 126.2,223.3 128.5,205.8 130.8,190.8 133.1,179.1 135.4,171.5 137.7,168.5 140.0,170.3 142.3,176.7 144.6,187.3 146.9,201.6 149.2,218.5 151.5,237.1 153.8,256.1 156.2,274.5 158.5,291.1 160.8,304.7 163.1,314.7 165.4,320.3 167.7,321.3 170.0,317.5 172.3,309.2 174.6,296.9 176.9,281.4 179.2,263.6 181.5,244.7 183.8,225.7 186.2,208.0 188.5,192.6 190.8,180.4 193.1,172.3 195.4,168.7 197.7,169.8 200.0,175.6 202.3,185.7 204.6,199.5 206.9,216.1 209.2,234.5 211.5,253.6 213.8,272.2 216.2,289.0 218.5,303.1 220.8,313.6 223.1,319.9 225.4,321.4 227.7,318.3 230.0,310.5 232.3,298.7 234.6,283.6 236.9,266.0 239.2,247.2 241.5,228.2 243.8,210.3 246.2,194.5 248.5,181.8 250.8,173.1 253.1,168.9 255.4,169.4 257.7,174.6 260.0,184.1 262.3,197.5 264.6,213.8 266.9,232.0 269.2,251.1 271.5,269.8 273.8,286.9 276.2,301.4 278.5,312.5 280.8,319.3 283.1,321.5 285.4,319.0 287.7,311.8 290.0,300.5 292.3,285.8 294.6,268.5 296.9,249.7 299.2,230.7 301.5,212.6 303.8,196.4 306.2,183.3 308.5,174.0 310.8,169.2 313.1,169.0 315.4,173.6 317.7,182.6 320.0,195.5 322.3,211.5 324.6,229.5 326.9,248.6 329.2,267.3 331.5,284.8 333.8,299.7 336.2,311.2 338.5,318.6 340.8,321.5 343.1,319.6 345.4,313.0 347.7,302.2 350.0,287.9 352.3,270.9 354.6,252.3 356.9,233.2 359.2,214.9 361.5,198.4 363.8,184.8 366.2,175.0 368.5,169.6 370.8,168.8 373.1,172.7 375.4,181.2 377.7,193.6 380.0,209.2 382.3,227.1 384.6,246.0 386.9,264.9 389.2,282.6 391.5,297.9 393.8,309.9 396.2,317.9 398.5,321.4 400.8,320.1 403.1,314.1 405.4,303.9 407.7,290.0 410.0,273.3 412.3,254.8 414.6,235.7 416.9,217.2 419.2,200.4 421.5,186.4 423.8,176.1 426.2,170.0 428.5,168.6 430.8,171.9 433.1,179.8 435.4,191.8 437.7,207.0 440.0,224.6" fill="none" stroke="#C29E08" stroke-width="2.4"/><rect x="540" y="160" width="360" height="170" fill="#fff" stroke="#E4E1D7"/><text x="540" y="148" class="ttl">3–4 координаталар · баяу</text><line x1="540" x2="900" y1="321.5" y2="321.5" stroke="#EEEBE3"/><text x="532" y="325.5" class="cap" text-anchor="end">-1</text><line x1="540" x2="900" y1="245.0" y2="245.0" stroke="#EEEBE3"/><text x="532" y="249.0" class="cap" text-anchor="end">0</text><line x1="540" x2="900" y1="168.5" y2="168.5" stroke="#EEEBE3"/><text x="532" y="172.5" class="cap" text-anchor="end">1</text><text x="540.0" y="348" class="cap" text-anchor="middle">0</text><text x="632.3" y="348" class="cap" text-anchor="middle">10</text><text x="724.6" y="348" class="cap" text-anchor="middle">20</text><text x="816.9" y="348" class="cap" text-anchor="middle">30</text><text x="900.0" y="348" class="cap" text-anchor="middle">39</text><polyline points="540.0,245.0 542.3,244.8 544.6,244.6 546.9,244.4 549.2,244.2 551.5,244.0 553.8,243.9 556.2,243.7 558.5,243.5 560.8,243.3 563.1,243.1 565.4,242.9 567.7,242.7 570.0,242.5 572.3,242.3 574.6,242.1 576.9,241.9 579.2,241.7 581.5,241.6 583.8,241.4 586.2,241.2 588.5,241.0 590.8,240.8 593.1,240.6 595.4,240.4 597.7,240.2 600.0,240.0 602.3,239.8 604.6,239.6 606.9,239.5 609.2,239.3 611.5,239.1 613.8,238.9 616.2,238.7 618.5,238.5 620.8,238.3 623.1,238.1 625.4,237.9 627.7,237.7 630.0,237.6 632.3,237.4 634.6,237.2 636.9,237.0 639.2,236.8 641.5,236.6 643.8,236.4 646.2,236.2 648.5,236.0 650.8,235.8 653.1,235.7 655.4,235.5 657.7,235.3 660.0,235.1 662.3,234.9 664.6,234.7 666.9,234.5 669.2,234.3 671.5,234.1 673.8,233.9 676.2,233.8 678.5,233.6 680.8,233.4 683.1,233.2 685.4,233.0 687.7,232.8 690.0,232.6 692.3,232.4 694.6,232.2 696.9,232.1 699.2,231.9 701.5,231.7 703.8,231.5 706.2,231.3 708.5,231.1 710.8,230.9 713.1,230.7 715.4,230.6 717.7,230.4 720.0,230.2 722.3,230.0 724.6,229.8 726.9,229.6 729.2,229.4 731.5,229.2 733.8,229.1 736.2,228.9 738.5,228.7 740.8,228.5 743.1,228.3 745.4,228.1 747.7,227.9 750.0,227.7 752.3,227.6 754.6,227.4 756.9,227.2 759.2,227.0 761.5,226.8 763.8,226.6 766.2,226.4 768.5,226.3 770.8,226.1 773.1,225.9 775.4,225.7 777.7,225.5 780.0,225.3 782.3,225.1 784.6,225.0 786.9,224.8 789.2,224.6 791.5,224.4 793.8,224.2 796.2,224.0 798.5,223.9 800.8,223.7 803.1,223.5 805.4,223.3 807.7,223.1 810.0,222.9 812.3,222.8 814.6,222.6 816.9,222.4 819.2,222.2 821.5,222.0 823.8,221.8 826.2,221.7 828.5,221.5 830.8,221.3 833.1,221.1 835.4,220.9 837.7,220.8 840.0,220.6 842.3,220.4 844.6,220.2 846.9,220.0 849.2,219.8 851.5,219.7 853.8,219.5 856.2,219.3 858.5,219.1 860.8,218.9 863.1,218.8 865.4,218.6 867.7,218.4 870.0,218.2 872.3,218.1 874.6,217.9 876.9,217.7 879.2,217.5 881.5,217.3 883.8,217.2 886.2,217.0 888.5,216.8 890.8,216.6 893.1,216.4 895.4,216.3 897.7,216.1 900.0,215.9" fill="none" stroke="#3576C0" stroke-width="2.4"/><polyline points="540.0,168.5 542.3,168.5 544.6,168.5 546.9,168.5 549.2,168.5 551.5,168.5 553.8,168.5 556.2,168.5 558.5,168.5 560.8,168.5 563.1,168.5 565.4,168.5 567.7,168.5 570.0,168.5 572.3,168.5 574.6,168.6 576.9,168.6 579.2,168.6 581.5,168.6 583.8,168.6 586.2,168.6 588.5,168.6 590.8,168.6 593.1,168.6 595.4,168.6 597.7,168.6 600.0,168.7 602.3,168.7 604.6,168.7 606.9,168.7 609.2,168.7 611.5,168.7 613.8,168.7 616.2,168.8 618.5,168.8 620.8,168.8 623.1,168.8 625.4,168.8 627.7,168.8 630.0,168.9 632.3,168.9 634.6,168.9 636.9,168.9 639.2,168.9 641.5,169.0 643.8,169.0 646.2,169.0 648.5,169.0 650.8,169.1 653.1,169.1 655.4,169.1 657.7,169.1 660.0,169.1 662.3,169.2 664.6,169.2 666.9,169.2 669.2,169.2 671.5,169.3 673.8,169.3 676.2,169.3 678.5,169.4 680.8,169.4 683.1,169.4 685.4,169.4 687.7,169.5 690.0,169.5 692.3,169.5 694.6,169.6 696.9,169.6 699.2,169.6 701.5,169.7 703.8,169.7 706.2,169.7 708.5,169.8 710.8,169.8 713.1,169.8 715.4,169.9 717.7,169.9 720.0,169.9 722.3,170.0 724.6,170.0 726.9,170.1 729.2,170.1 731.5,170.1 733.8,170.2 736.2,170.2 738.5,170.3 740.8,170.3 743.1,170.3 745.4,170.4 747.7,170.4 750.0,170.5 752.3,170.5 754.6,170.6 756.9,170.6 759.2,170.6 761.5,170.7 763.8,170.7 766.2,170.8 768.5,170.8 770.8,170.9 773.1,170.9 775.4,171.0 777.7,171.0 780.0,171.1 782.3,171.1 784.6,171.2 786.9,171.2 789.2,171.3 791.5,171.3 793.8,171.4 796.2,171.4 798.5,171.5 800.8,171.5 803.1,171.6 805.4,171.6 807.7,171.7 810.0,171.7 812.3,171.8 814.6,171.9 816.9,171.9 819.2,172.0 821.5,172.0 823.8,172.1 826.2,172.1 828.5,172.2 830.8,172.3 833.1,172.3 835.4,172.4 837.7,172.4 840.0,172.5 842.3,172.6 844.6,172.6 846.9,172.7 849.2,172.8 851.5,172.8 853.8,172.9 856.2,172.9 858.5,173.0 860.8,173.1 863.1,173.1 865.4,173.2 867.7,173.3 870.0,173.3 872.3,173.4 874.6,173.5 876.9,173.5 879.2,173.6 881.5,173.7 883.8,173.7 886.2,173.8 888.5,173.9 890.8,174.0 893.1,174.0 895.4,174.1 897.7,174.2 900.0,174.2" fill="none" stroke="#C29E08" stroke-width="2.4"/><text x="480" y="385" class="cap" text-anchor="middle">көлденеңінен 0…39 позициялары · көк: sin (жұп индекс), сары: cos (тақ)</text><foreignObject x="80" y="40" width="820" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-lg svg-math-center" data-tex="PE(pos,2i)=\sin\frac{pos}{10000^{2i/d}},\qquad PE(pos,2i{+}1)=\cos\frac{pos}{10000^{2i/d}}"></div></foreignObject></g>
  <g data-key="row" data-only="1"><rect x="186" y="186" width="338" height="42" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><path d="M530 207 H600" class="edge-y" marker-end="url(#ps-arwy)"/></g>
  <g data-key="calc" data-only="1"><text x="620" y="120" class="ttl">pos = 1 жолы</text><text x="620" y="172" class="lbl">sin(1)</text><text x="780" y="172" class="num" style="font-weight:700">= 0.841</text><text x="620" y="212" class="lbl">cos(1)</text><text x="780" y="212" class="num" style="font-weight:700">= 0.540</text><text x="620" y="252" class="lbl">sin(1/100)</text><text x="780" y="252" class="num" style="font-weight:700">= 0.010</text><text x="620" y="292" class="lbl">cos(1/100)</text><text x="780" y="292" class="num" style="font-weight:700">= 1.000</text><text x="620" y="340" class="cap">бірінші жұп тез өзгереді,</text><text x="620" y="358" class="cap">екіншісі орнында тұр десе де болады</text></g>
  <g data-key="enc" data-only="1"><text x="170" y="120" class="ttl">Embedding</text><text x="197.0" y="142" class="cap" text-anchor="middle">x1</text><text x="256.0" y="142" class="cap" text-anchor="middle">x2</text><text x="315.0" y="142" class="cap" text-anchor="middle">x3</text><text x="374.0" y="142" class="cap" text-anchor="middle">x4</text><text x="158" y="172.0" class="lbl" text-anchor="end">You</text><rect x="170" y="150" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="172.0" class="num" text-anchor="middle">0.2</text><rect x="229" y="150" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="172.0" class="num" text-anchor="middle">−0.4</text><rect x="288" y="150" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="347" y="150" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="172.0" class="num" text-anchor="middle">0.1</text><rect x="166" y="185" width="239" height="42" rx="6" class="band-y"/><text x="158" y="211.0" class="lbl" text-anchor="end">are</text><rect x="170" y="189" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="211.0" class="num" text-anchor="middle">−0.3</text><rect x="229" y="189" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="211.0" class="num" text-anchor="middle">0.5</text><rect x="288" y="189" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="211.0" class="num" text-anchor="middle">0.2</text><rect x="347" y="189" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="211.0" class="num" text-anchor="middle">0.8</text><text x="158" y="250.0" class="lbl" text-anchor="end">welcome</text><rect x="170" y="228" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="250.0" class="num" text-anchor="middle">0.9</text><rect x="229" y="228" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="250.0" class="num" text-anchor="middle">0.1</text><rect x="288" y="228" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="250.0" class="num" text-anchor="middle">−0.2</text><rect x="347" y="228" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="250.0" class="num" text-anchor="middle">0.4</text><text x="158" y="289.0" class="lbl" text-anchor="end">PAD</text><rect x="170" y="267" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="289.0" class="num" text-anchor="middle">0.0</text><rect x="229" y="267" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="289.0" class="num" text-anchor="middle">0.0</text><rect x="288" y="267" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="289.0" class="num" text-anchor="middle">0.0</text><rect x="347" y="267" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="289.0" class="num" text-anchor="middle">0.0</text><text x="420" y="245" class="shape" text-anchor="middle">+</text><text x="450" y="120" class="ttl">PE</text><text x="477.0" y="142" class="cap" text-anchor="middle">x1</text><text x="536.0" y="142" class="cap" text-anchor="middle">x2</text><text x="595.0" y="142" class="cap" text-anchor="middle">x3</text><text x="654.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="450" y="150" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="509" y="150" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="568" y="150" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="627" y="150" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="446" y="185" width="239" height="42" rx="6" class="band-y"/><rect x="450" y="189" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="211.0" class="num" text-anchor="middle">0.841</text><rect x="509" y="189" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="211.0" class="num" text-anchor="middle">0.540</text><rect x="568" y="189" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="211.0" class="num" text-anchor="middle">0.010</text><rect x="627" y="189" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="211.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="228" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="250.0" class="num" text-anchor="middle">0.909</text><rect x="509" y="228" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="250.0" class="num" text-anchor="middle">−0.416</text><rect x="568" y="228" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="250.0" class="num" text-anchor="middle">0.020</text><rect x="627" y="228" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="250.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="267" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="289.0" class="num" text-anchor="middle">0.141</text><rect x="509" y="267" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="289.0" class="num" text-anchor="middle">−0.990</text><rect x="568" y="267" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="289.0" class="num" text-anchor="middle">0.030</text><rect x="627" y="267" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="289.0" class="num" text-anchor="middle">1.000</text><text x="700" y="245" class="shape" text-anchor="middle">=</text><text x="725" y="120" class="ttl">келесі блоктың кірісі</text><text x="752.0" y="142" class="cap" text-anchor="middle">x1</text><text x="811.0" y="142" class="cap" text-anchor="middle">x2</text><text x="870.0" y="142" class="cap" text-anchor="middle">x3</text><text x="929.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="725" y="150" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="172.0" class="num" text-anchor="middle">0.200</text><rect x="784" y="150" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="172.0" class="num" text-anchor="middle">0.600</text><rect x="843" y="150" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="172.0" class="num" text-anchor="middle">0.700</text><rect x="902" y="150" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="172.0" class="num" text-anchor="middle">1.100</text><rect x="721" y="185" width="239" height="42" rx="6" class="band-g"/><rect x="725" y="189" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="211.0" class="num" text-anchor="middle">0.541</text><rect x="784" y="189" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="211.0" class="num" text-anchor="middle">1.040</text><rect x="843" y="189" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="211.0" class="num" text-anchor="middle">0.210</text><rect x="902" y="189" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="211.0" class="num" text-anchor="middle">1.800</text><rect x="725" y="228" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="250.0" class="num" text-anchor="middle">1.809</text><rect x="784" y="228" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="250.0" class="num" text-anchor="middle">−0.316</text><rect x="843" y="228" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="250.0" class="num" text-anchor="middle">−0.180</text><rect x="902" y="228" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="250.0" class="num" text-anchor="middle">1.400</text><rect x="725" y="267" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="289.0" class="num" text-anchor="middle">0.141</text><rect x="784" y="267" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="289.0" class="num" text-anchor="middle">−0.990</text><rect x="843" y="267" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="289.0" class="num" text-anchor="middle">0.030</text><rect x="902" y="267" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="289.0" class="num" text-anchor="middle">1.000</text><text x="170" y="350" class="cap">1-позициядағы are: (−0.3, 0.5, 0.2, 0.8) + (0.841, 0.540, 0.010, 1.000) = (0.541, 1.040, 0.210, 1.800)</text><text x="170" y="372" class="cap">пішін өзгермейді: [4, 4] + [4, 4] = [4, 4]</text></g>
  <g data-key="dec" data-only="1"><text x="170" y="120" class="ttl">Embedding</text><text x="197.0" y="142" class="cap" text-anchor="middle">x1</text><text x="256.0" y="142" class="cap" text-anchor="middle">x2</text><text x="315.0" y="142" class="cap" text-anchor="middle">x3</text><text x="374.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="166" y="146" width="239" height="42" rx="6" class="band-y"/><text x="158" y="172.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="170" y="150" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="172.0" class="num" text-anchor="middle">0.1</text><rect x="229" y="150" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="288" y="150" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="172.0" class="num" text-anchor="middle">−0.1</text><rect x="347" y="150" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="172.0" class="num" text-anchor="middle">0.4</text><text x="158" y="211.0" class="lbl" text-anchor="end">Қош</text><rect x="170" y="189" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="211.0" class="num" text-anchor="middle">0.6</text><rect x="229" y="189" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="211.0" class="num" text-anchor="middle">−0.2</text><rect x="288" y="189" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="211.0" class="num" text-anchor="middle">0.3</text><rect x="347" y="189" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="211.0" class="num" text-anchor="middle">0.5</text><text x="158" y="250.0" class="lbl" text-anchor="end">келдіңіз</text><rect x="170" y="228" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="250.0" class="num" text-anchor="middle">−0.4</text><rect x="229" y="228" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="250.0" class="num" text-anchor="middle">0.8</text><rect x="288" y="228" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="250.0" class="num" text-anchor="middle">0.2</text><rect x="347" y="228" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="250.0" class="num" text-anchor="middle">0.1</text><text x="158" y="289.0" class="lbl" text-anchor="end">&lt;END&gt;</text><rect x="170" y="267" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="289.0" class="num" text-anchor="middle">0.3</text><rect x="229" y="267" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="289.0" class="num" text-anchor="middle">0.1</text><rect x="288" y="267" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="289.0" class="num" text-anchor="middle">−0.5</text><rect x="347" y="267" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="289.0" class="num" text-anchor="middle">0.6</text><text x="420" y="245" class="shape" text-anchor="middle">+</text><text x="450" y="120" class="ttl">PE</text><text x="477.0" y="142" class="cap" text-anchor="middle">x1</text><text x="536.0" y="142" class="cap" text-anchor="middle">x2</text><text x="595.0" y="142" class="cap" text-anchor="middle">x3</text><text x="654.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="446" y="146" width="239" height="42" rx="6" class="band-y"/><rect x="450" y="150" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="509" y="150" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="568" y="150" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="627" y="150" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="189" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="211.0" class="num" text-anchor="middle">0.841</text><rect x="509" y="189" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="211.0" class="num" text-anchor="middle">0.540</text><rect x="568" y="189" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="211.0" class="num" text-anchor="middle">0.010</text><rect x="627" y="189" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="211.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="228" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="250.0" class="num" text-anchor="middle">0.909</text><rect x="509" y="228" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="250.0" class="num" text-anchor="middle">−0.416</text><rect x="568" y="228" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="250.0" class="num" text-anchor="middle">0.020</text><rect x="627" y="228" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="250.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="267" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="289.0" class="num" text-anchor="middle">0.141</text><rect x="509" y="267" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="289.0" class="num" text-anchor="middle">−0.990</text><rect x="568" y="267" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="289.0" class="num" text-anchor="middle">0.030</text><rect x="627" y="267" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="289.0" class="num" text-anchor="middle">1.000</text><text x="700" y="245" class="shape" text-anchor="middle">=</text><text x="725" y="120" class="ttl">келесі блоктың кірісі</text><text x="752.0" y="142" class="cap" text-anchor="middle">x1</text><text x="811.0" y="142" class="cap" text-anchor="middle">x2</text><text x="870.0" y="142" class="cap" text-anchor="middle">x3</text><text x="929.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="721" y="146" width="239" height="42" rx="6" class="band-g"/><rect x="725" y="150" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="172.0" class="num" text-anchor="middle">0.100</text><rect x="784" y="150" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="172.0" class="num" text-anchor="middle">1.700</text><rect x="843" y="150" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="172.0" class="num" text-anchor="middle">−0.100</text><rect x="902" y="150" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="172.0" class="num" text-anchor="middle">1.400</text><rect x="725" y="189" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="211.0" class="num" text-anchor="middle">1.441</text><rect x="784" y="189" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="211.0" class="num" text-anchor="middle">0.340</text><rect x="843" y="189" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="211.0" class="num" text-anchor="middle">0.310</text><rect x="902" y="189" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="211.0" class="num" text-anchor="middle">1.500</text><rect x="725" y="228" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="250.0" class="num" text-anchor="middle">0.509</text><rect x="784" y="228" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="250.0" class="num" text-anchor="middle">0.384</text><rect x="843" y="228" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="250.0" class="num" text-anchor="middle">0.220</text><rect x="902" y="228" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="250.0" class="num" text-anchor="middle">1.100</text><rect x="725" y="267" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="289.0" class="num" text-anchor="middle">0.441</text><rect x="784" y="267" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="289.0" class="num" text-anchor="middle">−0.890</text><rect x="843" y="267" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="289.0" class="num" text-anchor="middle">−0.470</text><rect x="902" y="267" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="289.0" class="num" text-anchor="middle">1.600</text><text x="170" y="350" class="cap">&lt;START&gt; энкодердегі You сияқты PE(0) алады: позициялар басынан нөмірленеді</text><text x="170" y="372" class="cap">пішін өзгермейді: [4, 4] + [4, 4] = [4, 4]</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Әр Embedding үстіндегі «+» түйіні</h4>
      <p>Екі <strong>Position Encoding</strong> түйіні де бөлектелген: Input Embedding пен Output Embedding шығысына позиция коды қосылады. Одан әрі векторлар зейін блоктарына кетеді.</p>
    </div>
    <div class="step-panel" data-on="prob" data-focus="prob">
      <div class="step-kicker">2-қадам · мәселе</div>
      <h4>Эмбеддингтердің өзі жеткіліксіз</h4>
      <p>«are» токені қай жерде тұрса да, кестенің сол бір жолын алады. Attention позицияларды параллель өңдейді, сөздердің орнын ауыстыру тек шығыс жолдарының орнын ауыстырады. Ретті сандардың өзіне енгізу керек.</p>
    </div>
    <div class="step-panel" data-on="pem" data-focus="pem">
      <div class="step-kicker">3-қадам · позиция коды</div>
      <h4>Әр позицияның өз векторы бар</h4>
      <p>Әр позиция үшін ұзындығы сол d = 4 болатын вектор алдын ала есептеледі. pos 0 коды бірінші тұрған кез келген токен үшін бірдей.</p>
    </div>
    <div class="step-panel" data-on="curves" data-focus="curves">
      <div class="step-kicker">4-қадам · sin және cos</div>
      <h4>Жиілігі әртүрлі синус пен косинусты кезектестіреміз</h4>
      <p>Жұп координаталар sin, тақтары cos алады. <code>10000^(2i/d)</code> бөлімі әр келесі жұпты баяулатады: бірінші жұп көршілерді ажыратады, соңғысы шамамен «басы, ортасы, соңы» екенін көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="pem row calc" data-focus="calc">
      <div class="step-kicker">5-қадам · бір жол</div>
      <h4>PE(1)-ді формуламен есептейміз</h4>
      <p>d = 4 болғанда алғашқы екі координата <code>sin(pos)</code> және <code>cos(pos)</code>, келесілері <code>sin(pos/100)</code> және <code>cos(pos/100)</code>. pos = 1 үшін бұл (0.841, 0.540, 0.010, 1.000).</p>
    </div>
    <div class="step-panel" data-on="enc" data-focus="enc">
      <div class="step-kicker">6-қадам · энкодер</div>
      <h4>Эмбеддингпен координата бойынша қосамыз</h4>
      <p>Әр токеннің векторына PE-нің позиция нөмірі сондай жолы қосылады. Қосындыда токеннің мазмұны да, орны да бар, ал пішін бұрынғыдай қалады.</p>
    </div>
    <div class="step-panel" data-on="dec" data-focus="dec">
      <div class="step-kicker">7-қадам · декодер</div>
      <h4>Декодер тармағындағы сол операция</h4>
      <p>Декодердің эмбеддингтері бөлек, бірақ код формуласы сол, позициялар да қайтадан нөлден саналады. Екі тармақта да зейіннің алдында Embedding + PE векторлары тұрады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> позициялық код эмбеддингті алмастырмайды. Келесі блокқа олардың қосындысы барады: токеннің мазмұны және оның тізбектегі орны туралы ақпарат.</div>

<hr>

<h2 id="dimensions">3-тарау. Матрицалар мен батчтардың өлшемдері</h2>

<p>Енді сол жолды бір сөз үшін емес, батч үшін қарастырамыз: ID матрицасы, эмбеддингтер тензоры, позициялық код және бір сөйлемнің екі өлшемді қимасы.</p>

<p>Іс жүзінде модель ешқашан бір сөйлемді өңдемейді: сөйлемдер <code>B</code> мысалдан тұратын <strong>батчқа</strong> жиналады. Деректер тікбұрышты тензорға сыюы үшін барлық тізбек бірдей <code>L</code> ұзындығына келтіріледі: қысқалары қызметтік <code>PAD</code> токенімен толтырылады. Конвейердің бірінші пішіні осыдан шығады: <code>[B, L]</code>, бүтін ID-лер матрицасы.</p>

<p>Embedding бұл матрицаға координаталар осін қосады: әр бүтін сан ұзындығы <code>d_model</code> болатын векторға айналады. Одан әрі <code>[B, L, d]</code> пішіні шығыс қабатына дейін өзгермейді; оны attention да, Feed Forward та өзгертпейді.</p>

<table class="shape-table">
  <tr><th>Объект</th><th>Пішін</th><th>Мысалда</th></tr>
  <tr><td>ID матрицасы</td><td><code>[B, L]</code></td><td><code>[5, 4]</code>, 20 сан</td></tr>
  <tr><td>Embedding шығысы</td><td><code>[B, L, d]</code></td><td><code>[5, 4, 4]</code>, 80 сан</td></tr>
  <tr><td>позициялық код</td><td><code>[L, d]</code></td><td><code>[4, 4]</code>, бүкіл батчқа 16 сан</td></tr>
  <tr><td>бірінші блоктың кірісі</td><td><code>[B, L, d]</code></td><td><code>[5, 4, 4]</code></td></tr>
  <tr><td>бір мысалдың қимасы</td><td><code>[L, d]</code></td><td><code>[4, 4]</code></td></tr>
</table>

<p>Позициялық код мысалдың нөміріне тәуелді емес: 2-позиция батчтың кез келген сөйлемінде 2-позиция болып қалады. Сондықтан оны <code>[L, d]</code> матрицасы түрінде сақтап, қосу кезінде <strong>батч бойынша көбейтіп таратады</strong>. Бұл кәдімгі broadcast: 16 сан бес мысалдың бәріне қолданылады.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · пішіндер арифметикасы</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Қосамыз</span>
      <div class="math-display worked-math" data-tex="[5,\,4,\,4] \;+\; [4,\,4] \;\rightarrow\; B \text{ осі бойынша broadcast}"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Нәтиже</span>
      <div class="math-display worked-math" data-tex="[5,\,4,\,4]"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> эмбеддингтердің 80 саны және позициялық кодтың небәрі 16 саны. Қосу жаңа ось жасамайды және бес көшірмеге жад жұмсамайды: шығыс пішіні кіріс пішініне дәл тең.</p>
</div>

<div class="callout-blue"><strong>Пішінге неге мұнша қатаң қарайды:</strong> блоктардың ішінде <code>x + f(x)</code> түріндегі қалдық байланыстар бар. Екі тензорды тек пішіндері бірдей болғанда қосуға болады, сондықтан <code>d_model</code> жеке қабаттың емес, бүкіл негізгі жолдың ортақ енін береді. Feed Forward ішінде <code>d_ff</code>-ке дейін кеңейеді, бірақ шығысқа дейін <code>d_model</code>-ге қайтуға міндетті.</div>

<p>Одан әрі батчты ойша бекітіп қоямыз: бір <code>b</code> индексін алып, <code>[L, d]</code> қимасымен жұмыс істейміз. Зейін матрицаларын осылай қараған ыңғайлы, бірақ нақты есептеуде мұндай қиманың <code>B</code> данасы бір мезгілде болады.</p>

<div class="stage" id="stageDm" tabindex="0">
  <div class="stage-figure">
<svg id="dm" viewBox="0 0 960 560" role="img" aria-label="Өлшемдер: трансформер схемасы, содан кейін [B, L]-ден [B, L, d]-ге дейінгі жол">
  <style>
    #dm { font-family: Helvetica, Arial, sans-serif; }
    #dm text { fill: #111111; }
    #dm .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #dm .offt { fill: #A29C92; font-size: 14px; }
    #dm .offs { fill: #A29C92; font-size: 12px; }
    #dm .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #dm .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #dm .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #dm .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #dm .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #dm .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #dm .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #dm .lbl { font-size: 15px; }
    #dm .lbl-b { font-size: 15px; font-weight: 700; }
    #dm .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #dm .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #dm .cap { font-size: 13px; fill: #5E5850; }
    #dm .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #dm .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #dm .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #dm .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #dm .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #dm .band-y { fill: #FFF3C4; }
    #dm .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="dm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="dm-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="dm-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V160 H480 V240 H533" class="line" marker-end="url(#dm-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#dm-arwo)"/>
<path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text>
<text x="754" y="236" class="offs">× N</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text>
<rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text>
<text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text>
<text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text><circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330" y="447" class="lbl-b" text-anchor="middle">Input Embedding</text><rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630" y="447" class="lbl-b" text-anchor="middle">Output Embedding</text>
<text x="342" y="482" class="cap" style="fill:#245A98;font-weight:700">[B, L]</text>
<text x="342" y="416" class="cap" style="fill:#245A98;font-weight:700">[B, L, d]</text>
<text x="342" y="364" class="cap" style="fill:#245A98;font-weight:700">[B, L, d]</text>
<text x="312" y="407" class="cap" style="fill:#8C7106;font-weight:700" text-anchor="end">[L, d]</text>
  </g>
  <g data-key="tokg" data-only="1"><text x="60" y="100" class="ttl">токендер · B = 5 сөйлем</text><text x="50" y="140" class="cap" text-anchor="end">1</text><rect x="60" y="120" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="120" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="120" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="120" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="174" class="cap" text-anchor="end">2</text><rect x="60" y="154" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="154" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="154" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="154" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="208" class="cap" text-anchor="end">3</text><rect x="60" y="188" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="188" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="188" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="188" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="242" class="cap" text-anchor="end">4</text><rect x="60" y="222" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="222" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="222" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="222" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="276" class="cap" text-anchor="end">5</text><rect x="60" y="256" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="256" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="256" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="256" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="60" y="310" class="shape">[5, 4]</text></g>
  <g data-key="idg" data-only="1"><path d="M338 205 H370" class="edge" marker-end="url(#dm-arw)"/><text x="400" y="100" class="ttl">ID · бүтін сандар</text><text x="390" y="140" class="cap" text-anchor="end">1</text><rect x="400" y="120" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="140" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="120" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="140" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="120" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="140" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="120" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="140" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="174" class="cap" text-anchor="end">2</text><rect x="400" y="154" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="174" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="154" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="174" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="154" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="174" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="154" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="174" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="208" class="cap" text-anchor="end">3</text><rect x="400" y="188" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="208" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="188" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="208" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="188" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="208" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="188" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="208" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="242" class="cap" text-anchor="end">4</text><rect x="400" y="222" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="242" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="222" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="242" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="222" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="242" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="222" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="242" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="276" class="cap" text-anchor="end">5</text><rect x="400" y="256" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="276" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="256" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="276" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="256" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="276" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="256" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="276" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="400" y="310" class="shape" style="fill:#245A98">[B, L] = [5, 4]</text></g>
  <g data-key="emb" data-only="1"><path d="M678 205 H706" class="edge" marker-end="url(#dm-arw)"/><text x="716" y="100" class="ttl">Embedding · + d осі</text><rect x="768" y="118" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="755" y="131" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="742" y="144" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="729" y="157" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="716" y="170" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="728" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><text x="791.0" y="308" class="cap" text-anchor="middle">1-мысал алдында, 5-мысал артында</text><text x="716" y="340" class="shape" style="fill:#245A98">[B, L, d] = [5, 4, 4]</text></g>
  <g data-key="pe" data-only="1"><text x="610" y="380" class="ttl">PE: [L, d] = [4, 4]</text><text x="598" y="432.0" class="lbl" text-anchor="end">pos 0</text><rect x="610" y="410" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="432.0" class="num" text-anchor="middle">0.000</text><rect x="676" y="410" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="432.0" class="num" text-anchor="middle">1.000</text><rect x="742" y="410" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="432.0" class="num" text-anchor="middle">0.000</text><rect x="808" y="410" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="432.0" class="num" text-anchor="middle">1.000</text><text x="598" y="470.0" class="lbl" text-anchor="end">pos 1</text><rect x="610" y="448" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="470.0" class="num" text-anchor="middle">0.841</text><rect x="676" y="448" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="470.0" class="num" text-anchor="middle">0.540</text><rect x="742" y="448" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="470.0" class="num" text-anchor="middle">0.010</text><rect x="808" y="448" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="470.0" class="num" text-anchor="middle">1.000</text><text x="598" y="508.0" class="lbl" text-anchor="end">pos 2</text><rect x="610" y="486" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="508.0" class="num" text-anchor="middle">0.909</text><rect x="676" y="486" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="508.0" class="num" text-anchor="middle">−0.416</text><rect x="742" y="486" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="508.0" class="num" text-anchor="middle">0.020</text><rect x="808" y="486" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="508.0" class="num" text-anchor="middle">1.000</text><text x="598" y="546.0" class="lbl" text-anchor="end">pos 3</text><rect x="610" y="524" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="546.0" class="num" text-anchor="middle">0.141</text><rect x="676" y="524" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="546.0" class="num" text-anchor="middle">−0.990</text><rect x="742" y="524" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="546.0" class="num" text-anchor="middle">0.030</text><rect x="808" y="524" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="546.0" class="num" text-anchor="middle">1.000</text><path d="M940 400 V300" class="edge-y" marker-end="url(#dm-arwy)"/><text x="932" y="380" class="cap" style="fill:#8C7106" text-anchor="end">× 5</text></g>
  <g data-key="peq" data-only="1"><text x="60" y="440" class="shape">[5, 4, 4] + [4, 4] → [5, 4, 4]</text><text x="60" y="466" class="cap">бір PE матрицасы әр мысалға қосылады (broadcast);</text><text x="60" y="484" class="cap">бүкіл батчқа 16 сан, жаңа ось та, бес көшірме де жоқ</text></g>
  <g data-key="slice" data-only="1"><rect x="768" y="118" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="755" y="131" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="742" y="144" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="729" y="157" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="716" y="170" width="150" height="118" rx="6" fill="#F0FAF0" stroke="#73B222" stroke-width="2.4"/><rect x="728" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><text x="791.0" y="308" class="cap" text-anchor="middle">1-мысал алдында, 5-мысал артында</text><text x="150" y="380" class="ttl">b = 1 мысалының қимасы: [L, d] = [4, 4]</text><text x="138" y="432.0" class="lbl" text-anchor="end">You</text><rect x="150" y="410" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="432.0" class="num" text-anchor="middle">0.200</text><rect x="216" y="410" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="432.0" class="num" text-anchor="middle">0.600</text><rect x="282" y="410" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="432.0" class="num" text-anchor="middle">0.700</text><rect x="348" y="410" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="432.0" class="num" text-anchor="middle">1.100</text><text x="138" y="470.0" class="lbl" text-anchor="end">are</text><rect x="150" y="448" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="470.0" class="num" text-anchor="middle">0.541</text><rect x="216" y="448" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="470.0" class="num" text-anchor="middle">1.040</text><rect x="282" y="448" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="470.0" class="num" text-anchor="middle">0.210</text><rect x="348" y="448" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="470.0" class="num" text-anchor="middle">1.800</text><text x="138" y="508.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="486" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="508.0" class="num" text-anchor="middle">1.809</text><rect x="216" y="486" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="508.0" class="num" text-anchor="middle">−0.316</text><rect x="282" y="486" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="508.0" class="num" text-anchor="middle">−0.180</text><rect x="348" y="486" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="508.0" class="num" text-anchor="middle">1.400</text><text x="138" y="546.0" class="lbl" text-anchor="end">PAD</text><rect x="150" y="524" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="546.0" class="num" text-anchor="middle">0.141</text><rect x="216" y="524" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="546.0" class="num" text-anchor="middle">−0.990</text><rect x="282" y="524" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="546.0" class="num" text-anchor="middle">0.030</text><rect x="348" y="524" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="546.0" class="num" text-anchor="middle">1.000</text></g>
  <g data-key="flow" data-only="1"><text x="90" y="200" class="shape" text-anchor="middle">[5, 4, 4]</text><text x="90" y="222" class="cap" text-anchor="middle">B, L, d</text><path d="M150 194 H226" class="edge" marker-end="url(#dm-arw)"/><rect x="230" y="170" width="200" height="48" rx="8" class="bx"/><text x="330" y="200" class="lbl-b" text-anchor="middle">Энкодер × N</text><path d="M430 194 H506" class="edge" marker-end="url(#dm-arw)"/><text x="570" y="200" class="shape" text-anchor="middle">[5, 4, 4]</text><text x="570" y="222" class="cap" text-anchor="middle">энкодер жады</text><path d="M570 234 V282 H330 V322" class="edge" marker-end="url(#dm-arw)"/><text x="590" y="274" class="cap">cross-attention үшін keys пен values</text><text x="90" y="360" class="shape" text-anchor="middle">[5, 3, 4]</text><text x="90" y="382" class="cap" text-anchor="middle">B, T, d</text><path d="M150 354 H226" class="edge" marker-end="url(#dm-arw)"/><rect x="230" y="330" width="200" height="48" rx="8" class="bx"/><text x="330" y="360" class="lbl-b" text-anchor="middle">Декодер × N</text><path d="M430 354 H506" class="edge" marker-end="url(#dm-arw)"/><text x="570" y="360" class="shape" text-anchor="middle">[5, 3, 4]</text><path d="M632 354 H686" class="edge" marker-end="url(#dm-arw)"/><rect x="690" y="330" width="100" height="48" rx="8" class="bg"/><text x="740" y="360" class="lbl-b" text-anchor="middle">Linear</text><path d="M790 354 H822" class="edge" marker-end="url(#dm-arw)"/><text x="880" y="360" class="shape" text-anchor="middle" style="fill:#4d7a14">[5, 3, |V|]</text><text x="880" y="382" class="cap" text-anchor="middle">сөздік бойынша logits</text><foreignObject x="90" y="450.82" width="621" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>блок ішінде пішін уақытша өзгереді (<span data-tex="Q, K, V, d_{ff}"></span>), бірақ residual қосудың алдында</span></div></foreignObject><text x="90" y="490" class="cap">d-ге қайтады, әйтпесе x + f(x) қосылмайды</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Сол кіріс, енді пішіндерімен</h4>
      <p>Алдыңғы екі тараудың блоктары, Embedding пен Position Encoding, бөлектелген. Енді сандарды емес, пішінді бақылаймыз: төменнен <code>[B, L]</code> келеді, жоғарыға <code>[B, L, d]</code> кетеді.</p>
    </div>
    <div class="step-panel" data-on="tokg" data-focus="tokg">
      <div class="step-kicker">2-қадам · батч</div>
      <h4>Батч ұзындығы бірдей B сөйлемнен тұрады</h4>
      <p>Көрнекі болуы үшін бір сөйлемді бес рет қайталаймыз. Барлық тізбек L = 4 ұзындығына келтірілген, қысқалары PAD токенімен толтырылған.</p>
    </div>
    <div class="step-panel" data-on="tokg idg" data-focus="idg">
      <div class="step-kicker">3-қадам · ID матрицасы</div>
      <h4>Токендер [B, L] матрицасына айналады</h4>
      <p>Сөздік ұяшықтардың мазмұнын өзгертеді, бірақ жолдар мен позициялардың санын өзгертпейді. Embedding кірісіне пішіні <code>[5, 4]</code> болатын бүтін ID-лер матрицасы түседі, барлығы 20 сан.</p>
    </div>
    <div class="step-panel" data-on="tokg idg emb" data-focus="emb">
      <div class="step-kicker">4-қадам · Embedding</div>
      <h4>Embedding координаталар осін қосады</h4>
      <p>Әр ID d = 4 саннан тұратын вектормен алмастырылады. ID-лердің әр жолы 4 × 4 матрицаға айналады, ал мұндай бес матрица <code>[5, 4, 4]</code> тензорын құрайды, 80 сан.</p>
    </div>
    <div class="step-panel" data-on="tokg idg emb pe peq" data-focus="pe">
      <div class="step-kicker">5-қадам · позициялар</div>
      <h4>Позициялық код батч бойынша таратылады</h4>
      <p>2-позиция кез келген сөйлемде 2-позиция болып қалады, сондықтан код <code>[L, d]</code> түрінде сақталып, бес мысалдың бәріне қосылады. Қосқаннан кейін пішін өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="tokg idg slice pe" data-focus="slice">
      <div class="step-kicker">6-қадам · қима</div>
      <h4>Бір мысал екі өлшемді [L, d] матрицасын құрайды</h4>
      <p>Трансформерді бір сөйлемде талдау үшін b индексін бекітеміз. <code>[4, 4]</code> матрицасы қалады: жол позицияға, баған координатаға сәйкес келеді. Қалған төрт мысал ешқайда кеткен жоқ, біз оларды тек салмаймыз.</p>
    </div>
    <div class="step-panel" data-on="flow" data-focus="flow">
      <div class="step-kicker">7-қадам · негізгі ағын</div>
      <h4>d ені шығысқа дейін сақталады</h4>
      <p>Энкодер <code>[5, 4, 4]</code>, үш токені бар декодер <code>[5, 3, 4]</code> қайтарады: T ұзындығы L-ден өзгеше болуы мүмкін. d-ны сөздік өлшеміне тек соңғы Linear өзгертеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> негізгі ағынның ені <code>d_model</code>-ге тең. Ішкі қабаттар өз ішіндегі енін уақытша өзгерте алады, бірақ residual қосудың алдында үйлесімді пішінге қайтады.</div>

<hr>

<h2 id="input-summary">4-тарау. Толық кіріс: Embedding + Position</h2>

<p>Алдыңғы қадамдарды «You are welcome» сөйлемінде бір тізбекке жинайық: сөздің ID-інен оның позициясындағы дайын векторға дейін.</p>

<p>Transformer-дің кез келген блогының кірісі бір жолмен сипатталады: <code>j</code> позициясындағы токен үшін эмбеддингтер кестесінен оның жолын алып, позиция кодын қосамыз.</p>

<div class="math-display" data-tex="X[j] = E[\mathrm{token}_j] + PE(j)"></div>

<p>1-позициядағы <code>are</code> сөзін қадағалайық. Сөздік ID 62 береді, кесте төрт саннан тұратын вектор береді, ал позиция коды оған координата бойынша қосылады.</p>

<div class="worked-example"><div class="worked-label">Сандық мысал · 1-позициядағы are</div><div class="worked-trace"><div class="worked-trace-title">Сөздің мазмұны + оның орны</div>
<div class="worked-trace-row"><div class="worked-trace-name">Embedding</div><div class="math-display worked-trace-math" data-tex="E[62] = (-0.3,\;0.5,\;0.2,\;0.8)"></div><div class="worked-trace-note">are токенінің жолы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">PE(1)</div><div class="math-display worked-trace-math" data-tex="PE(1) = (0.841,\;0.540,\;0.010,\;1.000)"></div><div class="worked-trace-note">екінші позицияның коды, нөмірлеу 0-ден басталады</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">X[1]</div><div class="math-display worked-trace-math" data-tex="X[1] = (0.541,\;1.040,\;0.210,\;1.800)"></div><div class="worked-trace-note">координата бойынша қосынды, ені өзгермейді</div></div>
</div><p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> You мен welcome үшін де сол операция орындалады, бірақ E-нің өз жолдарымен және 0 мен 2 позицияларымен. Үш вектор бірге <code>[3, 4]</code> матрицасын құрайды.</p></div>

<div class="callout-blue"><strong>Мұнда әлі не болған жоқ:</strong> are векторы көрші You мен welcome сөздерін әзірге пайдаланбайды. Олардың әсері келесі блоктың self-attention-інде пайда болады.</div>

<p>Мәтіннен энкодердің дайын кірісіне дейінгі бүкіл тізбекті қадамдап көрейік.</p>

<div class="stage" id="stageFi" tabindex="0">
  <div class="stage-figure">
<svg id="fi" viewBox="0 0 960 560" role="img" aria-label="Толық кіріс: трансформер схемасы, содан кейін токендер, эмбеддингтер, позициялар және олардың қосындысы">
  <style>
    #fi { font-family: Helvetica, Arial, sans-serif; }
    #fi text { fill: #111111; }
    #fi .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #fi .offt { fill: #A29C92; font-size: 14px; }
    #fi .offs { fill: #A29C92; font-size: 12px; }
    #fi .is-focus .offt, #fi .is-focus .offs { font-weight: 400; }
    #fi .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #fi .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #fi .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #fi .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #fi .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #fi .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #fi .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #fi .lbl { font-size: 15px; }
    #fi .lbl-b { font-size: 15px; font-weight: 700; }
    #fi .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #fi .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #fi .cap { font-size: 13px; fill: #5E5850; }
    #fi .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #fi .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #fi .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #fi .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #fi .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #fi .band-y { fill: #FFF3C4; }
    #fi .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="fi-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="fi-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="fi-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="fi-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#fi-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#fi-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>

  </g>
  <g data-key="tok" data-only="1"><text x="305" y="70" class="cap" text-anchor="middle">pos 0</text><text x="475" y="70" class="cap" text-anchor="middle">pos 1</text><text x="645" y="70" class="cap" text-anchor="middle">pos 2</text><text x="40" y="105" class="ttl">токендер</text><rect x="240" y="80" width="130" height="40" rx="8" class="chip"/><text x="305.0" y="105.0" class="lbl" text-anchor="middle">You</text><rect x="410" y="80" width="130" height="40" rx="8" class="chip"/><text x="475.0" y="105.0" class="lbl" text-anchor="middle">are</text><rect x="580" y="80" width="130" height="40" rx="8" class="chip"/><text x="645.0" y="105.0" class="lbl" text-anchor="middle">welcome</text></g>
  <g data-key="ids" data-only="1"><text x="40" y="195" class="ttl">сөздік ID-і</text><path d="M305 124 V162" class="edge" marker-end="url(#fi-arw)"/><path d="M475 124 V162" class="edge" marker-end="url(#fi-arw)"/><path d="M645 124 V162" class="edge" marker-end="url(#fi-arw)"/><rect x="240" y="170" width="130" height="40" rx="8" class="chip"/><text x="305.0" y="195.0" class="id" text-anchor="middle">57</text><rect x="410" y="170" width="130" height="40" rx="8" class="chip"/><text x="475.0" y="195.0" class="id" text-anchor="middle">62</text><rect x="580" y="170" width="130" height="40" rx="8" class="chip"/><text x="645.0" y="195.0" class="id" text-anchor="middle">17</text></g>
  <g data-key="emb" data-only="1"><text x="150" y="270" class="ttl">E[token] · сөз</text><text x="177.0" y="292" class="cap" text-anchor="middle">x1</text><text x="236.0" y="292" class="cap" text-anchor="middle">x2</text><text x="295.0" y="292" class="cap" text-anchor="middle">x3</text><text x="354.0" y="292" class="cap" text-anchor="middle">x4</text><text x="138" y="322.0" class="lbl" text-anchor="end">You</text><rect x="150" y="300" width="54" height="34" rx="4" class="cell" /><text x="177.0" y="322.0" class="num" text-anchor="middle">0.2</text><rect x="209" y="300" width="54" height="34" rx="4" class="cell" /><text x="236.0" y="322.0" class="num" text-anchor="middle">−0.4</text><rect x="268" y="300" width="54" height="34" rx="4" class="cell" /><text x="295.0" y="322.0" class="num" text-anchor="middle">0.7</text><rect x="327" y="300" width="54" height="34" rx="4" class="cell" /><text x="354.0" y="322.0" class="num" text-anchor="middle">0.1</text><rect x="146" y="335" width="239" height="42" rx="6" class="band-y"/><text x="138" y="361.0" class="lbl" text-anchor="end">are</text><rect x="150" y="339" width="54" height="34" rx="4" class="cell" /><text x="177.0" y="361.0" class="num" text-anchor="middle">−0.3</text><rect x="209" y="339" width="54" height="34" rx="4" class="cell" /><text x="236.0" y="361.0" class="num" text-anchor="middle">0.5</text><rect x="268" y="339" width="54" height="34" rx="4" class="cell" /><text x="295.0" y="361.0" class="num" text-anchor="middle">0.2</text><rect x="327" y="339" width="54" height="34" rx="4" class="cell" /><text x="354.0" y="361.0" class="num" text-anchor="middle">0.8</text><text x="138" y="400.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="378" width="54" height="34" rx="4" class="cell" /><text x="177.0" y="400.0" class="num" text-anchor="middle">0.9</text><rect x="209" y="378" width="54" height="34" rx="4" class="cell" /><text x="236.0" y="400.0" class="num" text-anchor="middle">0.1</text><rect x="268" y="378" width="54" height="34" rx="4" class="cell" /><text x="295.0" y="400.0" class="num" text-anchor="middle">−0.2</text><rect x="327" y="378" width="54" height="34" rx="4" class="cell" /><text x="354.0" y="400.0" class="num" text-anchor="middle">0.4</text></g>
  <g data-key="pe" data-only="1"><text x="405" y="362" class="shape" text-anchor="middle">+</text><text x="430" y="270" class="ttl">PE(pos) · орын</text><text x="457.0" y="292" class="cap" text-anchor="middle">x1</text><text x="516.0" y="292" class="cap" text-anchor="middle">x2</text><text x="575.0" y="292" class="cap" text-anchor="middle">x3</text><text x="634.0" y="292" class="cap" text-anchor="middle">x4</text><rect x="430" y="300" width="54" height="34" rx="4" class="cell" /><text x="457.0" y="322.0" class="num" text-anchor="middle">0.000</text><rect x="489" y="300" width="54" height="34" rx="4" class="cell" /><text x="516.0" y="322.0" class="num" text-anchor="middle">1.000</text><rect x="548" y="300" width="54" height="34" rx="4" class="cell" /><text x="575.0" y="322.0" class="num" text-anchor="middle">0.000</text><rect x="607" y="300" width="54" height="34" rx="4" class="cell" /><text x="634.0" y="322.0" class="num" text-anchor="middle">1.000</text><rect x="426" y="335" width="239" height="42" rx="6" class="band-y"/><rect x="430" y="339" width="54" height="34" rx="4" class="cell" /><text x="457.0" y="361.0" class="num" text-anchor="middle">0.841</text><rect x="489" y="339" width="54" height="34" rx="4" class="cell" /><text x="516.0" y="361.0" class="num" text-anchor="middle">0.540</text><rect x="548" y="339" width="54" height="34" rx="4" class="cell" /><text x="575.0" y="361.0" class="num" text-anchor="middle">0.010</text><rect x="607" y="339" width="54" height="34" rx="4" class="cell" /><text x="634.0" y="361.0" class="num" text-anchor="middle">1.000</text><rect x="430" y="378" width="54" height="34" rx="4" class="cell" /><text x="457.0" y="400.0" class="num" text-anchor="middle">0.909</text><rect x="489" y="378" width="54" height="34" rx="4" class="cell" /><text x="516.0" y="400.0" class="num" text-anchor="middle">−0.416</text><rect x="548" y="378" width="54" height="34" rx="4" class="cell" /><text x="575.0" y="400.0" class="num" text-anchor="middle">0.020</text><rect x="607" y="378" width="54" height="34" rx="4" class="cell" /><text x="634.0" y="400.0" class="num" text-anchor="middle">1.000</text></g>
  <g data-key="sum" data-only="1"><text x="685" y="362" class="shape" text-anchor="middle">=</text><text x="710" y="270" class="ttl">X · энкодер кірісі</text><text x="737.0" y="292" class="cap" text-anchor="middle">x1</text><text x="796.0" y="292" class="cap" text-anchor="middle">x2</text><text x="855.0" y="292" class="cap" text-anchor="middle">x3</text><text x="914.0" y="292" class="cap" text-anchor="middle">x4</text><rect x="710" y="300" width="54" height="34" rx="4" class="cell" /><text x="737.0" y="322.0" class="num" text-anchor="middle">0.200</text><rect x="769" y="300" width="54" height="34" rx="4" class="cell" /><text x="796.0" y="322.0" class="num" text-anchor="middle">0.600</text><rect x="828" y="300" width="54" height="34" rx="4" class="cell" /><text x="855.0" y="322.0" class="num" text-anchor="middle">0.700</text><rect x="887" y="300" width="54" height="34" rx="4" class="cell" /><text x="914.0" y="322.0" class="num" text-anchor="middle">1.100</text><rect x="706" y="335" width="239" height="42" rx="6" class="band-g"/><rect x="710" y="339" width="54" height="34" rx="4" class="cell" /><text x="737.0" y="361.0" class="num" text-anchor="middle">0.541</text><rect x="769" y="339" width="54" height="34" rx="4" class="cell" /><text x="796.0" y="361.0" class="num" text-anchor="middle">1.040</text><rect x="828" y="339" width="54" height="34" rx="4" class="cell" /><text x="855.0" y="361.0" class="num" text-anchor="middle">0.210</text><rect x="887" y="339" width="54" height="34" rx="4" class="cell" /><text x="914.0" y="361.0" class="num" text-anchor="middle">1.800</text><rect x="710" y="378" width="54" height="34" rx="4" class="cell" /><text x="737.0" y="400.0" class="num" text-anchor="middle">1.809</text><rect x="769" y="378" width="54" height="34" rx="4" class="cell" /><text x="796.0" y="400.0" class="num" text-anchor="middle">−0.316</text><rect x="828" y="378" width="54" height="34" rx="4" class="cell" /><text x="855.0" y="400.0" class="num" text-anchor="middle">−0.180</text><rect x="887" y="378" width="54" height="34" rx="4" class="cell" /><text x="914.0" y="400.0" class="num" text-anchor="middle">1.400</text><text x="150" y="470" class="cap">1-позициядағы are: (−0.3, 0.5, 0.2, 0.8) + (0.841, 0.540, 0.010, 1.000) = (0.541, 1.040, 0.210, 1.800)</text><text x="150" y="494" class="shape" style="fill:#4d7a14">X: [L, d] = [3, 4]</text></g>
  <g data-key="cmp" data-only="1"><line x1="180" x2="800" y1="330" y2="330" stroke="#9A948A"/><text x="170" y="334" class="cap" text-anchor="end">0</text><rect x="224" y="330.0" width="40" height="33.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="244" y="381.0" class="cap" text-anchor="middle">−0.3</text><rect x="276" y="270.4" width="40" height="59.6" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="296" y="262.4" class="cap" text-anchor="middle">0.541</text><text x="270" y="400" class="cap" text-anchor="middle">x1</text><rect x="369" y="275.0" width="40" height="55.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="389" y="267.0" class="cap" text-anchor="middle">0.5</text><rect x="421" y="215.6" width="40" height="114.4" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="441" y="207.6" class="cap" text-anchor="middle">1.040</text><text x="415" y="400" class="cap" text-anchor="middle">x2</text><rect x="514" y="308.0" width="40" height="22.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="534" y="300.0" class="cap" text-anchor="middle">0.2</text><rect x="566" y="306.9" width="40" height="23.1" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="586" y="298.9" class="cap" text-anchor="middle">0.210</text><text x="560" y="400" class="cap" text-anchor="middle">x3</text><rect x="659" y="242.0" width="40" height="88.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="679" y="234.0" class="cap" text-anchor="middle">0.8</text><rect x="711" y="132.0" width="40" height="198.0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="731" y="124.0" class="cap" text-anchor="middle">1.800</text><text x="705" y="400" class="cap" text-anchor="middle">x4</text><rect x="180" y="430" width="14" height="14" fill="#EAF2FA" stroke="#3576C0"/><text x="202" y="442" class="cap">E[are]: тек сөз</text><rect x="420" y="430" width="14" height="14" fill="#F0FAF0" stroke="#73B222"/><text x="442" y="442" class="cap">X[1] = E[are] + PE(1): сөз және орын</text><rect x="176" y="470" width="610" height="40" rx="8" class="br"/><text x="192" y="495" class="lbl" style="fill:#a30908">көрші You мен welcome X[1]-де әлі жоқ, оларды self-attention қосады</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Энкодер кірісі: Embedding + Position Encoding</h4>
      <p>Input Embedding және оның үстіндегі «+» түйіні бөлектелген. Бұл тарау алдыңғы екі операцияны бір тізбекке жинап, «You are welcome» сөйлемін энкодердің дайын кірісіне жеткізеді.</p>
    </div>
    <div class="step-panel" data-on="tok ids" data-focus="ids">
      <div class="step-kicker">2-қадам · мәтін</div>
      <h4>Үш токен, үш позиция, үш ID</h4>
      <p>You, are және welcome 0, 1, 2 позицияларында тұр. Сөздік оларға 57, 62, 17 ID-лерін береді. ID кестенің жолын көрсетеді және позиция туралы ештеңе білмейді.</p>
    </div>
    <div class="step-panel" data-on="tok ids emb" data-focus="emb">
      <div class="step-kicker">3-қадам · Embedding</div>
      <h4>ID E кестесінің жолын таңдайды</h4>
      <p>Әр ID ұзындығы 4 болатын вектор алып шығады. Үш токен <code>[3, 4]</code> матрицасын береді, мұндағы «are» жолы кез келген сөйлемде бірдей.</p>
    </div>
    <div class="step-panel" data-on="tok ids emb pe" data-focus="pe">
      <div class="step-kicker">4-қадам · Position Encoding</div>
      <h4>Әр позицияның өз коды бар</h4>
      <p>0, 1, 2 позициялары үшін синусоидалық кодтың жолдарын аламыз. Олар сөзге емес, тек орын нөміріне тәуелді және олар да <code>[3, 4]</code> матрицасын құрайды.</p>
    </div>
    <div class="step-panel" data-on="tok ids emb pe sum" data-focus="sum">
      <div class="step-kicker">5-қадам · қосынды</div>
      <h4><span class="math-inline" data-tex="X[j] = E[\text{token}_j] + PE(j)"></span></h4>
      <p>Координата бойынша, жолға жолды қосамыз. Ені 4 болып қалады, энкодердің кірісіне пішіні <code>[3, 4]</code> болатын <code>X</code> матрицасы барады.</p>
    </div>
    <div class="step-panel" data-on="cmp" data-focus="cmp">
      <div class="step-kicker">6-қадам · дейін және кейін</div>
      <h4>Позиция «are» сөзіне не қосты</h4>
      <p>Ең көп жылжығаны «жылдам» x1 мен x2 координаталары, ал x3 дерлік өзгермеді. Бірақ вектор бұрынғыша тек токеннің өзін және оның орнын сипаттайды: онда сөйлемнің контексі әлі жоқ.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> энкодер мен декодердің кірісіне «таза» embedding емес, позиция қосылған токен векторы түседі, бірақ онда сөйлемнің контексі әлі жоқ.</div>

<hr>

<h2 id="encoder">5-тарау. Encoder: кіріс сөйлем қалай өңделеді</h2>

<p>Энкодердің бір қабаты self-attention-ді, LayerNorm бар қалдық байланысты, Feed Forward-ты және LayerNorm бар екінші қалдық байланысты ретімен қолданады. Содан кейін мұндай қабаттардан стек құралады.</p>

<p>Энкодер қабаты бар болғаны екі ішкі қабаттан тұрады, әрқайсысы «кірісті қайта қосып, нормалау» деген бірдей құрылыммен қапталған. Классикалық (Post-LN) жазбада ол былай көрінеді:</p>

<div class="math-display" data-tex="y = \mathrm{LayerNorm}\big(x + \mathrm{SelfAttention}(x)\big), \qquad z = \mathrm{LayerNorm}\big(y + \mathrm{FFN}(y)\big)"></div>

<p>Екі ішкі қабаттың рөлдері әртүрлі. <strong>Self-attention позицияларды араластырады</strong>: шығыстағы жол бүкіл сөйлем жолдарының салмақталған қосындысына тең, сондықтан токендер бір-бірінің бар екенін тек осы жерде біледі. <strong>Feed Forward, керісінше, ештеңені араластырмайды</strong>: бір екі қабатты желі әр жолға бөлек қолданылады.</p>

<div class="math-display" data-tex="\mathrm{FFN}(y) = \max(0,\; y W_1 + b_1)\, W_2 + b_2"></div>

<p>Feed Forward ішінде вектор уақытша кеңейеді: мысалда 4-тен 8 координатаға, түпнұсқа модельде 512-ден 2048-ге дейін. Ортасында ReLU бар кеңейту бейсызықтық береді, онсыз қабаттар стегі бір сызықтық түрлендіруге айналып кетер еді. Шығыста ен міндетті түрде <code>d_model</code>-ге қайтады.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · 1-позициядағы are токені</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Бірінші ішкі қабаттан бір өту</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">салмақтар</div>
      <div class="math-display worked-trace-math" data-tex="\alpha = (0.132,\;0.736,\;0.132)"></div>
      <div class="worked-trace-note">токен салмақтың жартысынан көбін өзіне берді</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">A[1]</div>
      <div class="math-display worked-trace-math" data-tex="\textstyle\sum_k \alpha_k X[k] = (0.664,\;0.803,\;0.223,\;1.655)"></div>
      <div class="worked-trace-note">үш жолдың қоспасы: You, are, welcome</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">residual</div>
      <div class="math-display worked-trace-math" data-tex="X[1] + A[1] = (1.205,\;1.844,\;0.433,\;3.455)"></div>
      <div class="worked-trace-note">масштаб өсті: екі вектордың қосындысы</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">LayerNorm</div>
      <div class="math-display worked-trace-math" data-tex="y = (-0.476,\;0.098,\;-1.170,\;1.547)"></div>
      <div class="worked-trace-note">орташа 0, стандартты ауытқу 1</div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> residual бастапқы векторды зейіннің түзетуімен қосады. Бұл оқу мысалындағы LayerNorm-да γ = 1 және β = 0: нормалау төрт координатаны сақтай отырып, нөлге жуық орташа мән мен бірге жуық дисперсия береді.</p>
</div>

<p>Бір қабатты тұтас қадамдап көрейік, содан кейін қабаттардан стек қалай жиналатынын және одан декодерге не кететінін талдаймыз.</p>

<div class="stage" id="stageEn" tabindex="0">
  <div class="stage-figure">
<svg id="en" viewBox="0 0 960 560" role="img" aria-label="Encoder: трансформер схемасы, содан кейін қадамдарға бөлінген бір қабат және стек">
  <style>
    #en { font-family: Helvetica, Arial, sans-serif; }
    #en text { fill: #111111; }
    #en .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #en .offt { fill: #A29C92; font-size: 14px; }
    #en .offs { fill: #A29C92; font-size: 12px; }
    #en .is-focus .offt, #en .is-focus .offs { font-weight: 400; }
    #en .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #en .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #en .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #en .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #en .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #en .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #en .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #en .lbl { font-size: 15px; }
    #en .lbl-b { font-size: 15px; font-weight: 700; }
    #en .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #en .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #en .cap { font-size: 13px; fill: #5E5850; }
    #en .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #en .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #en .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #en .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #en .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #en .band-y { fill: #FFF3C4; }
    #en .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="en-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="en-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="en-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="en-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#en-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#en-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="x" data-only="1"><text x="300" y="120" class="ttl">X = Embedding + PE</text><text x="342.0" y="142" class="cap" text-anchor="middle">x1</text><text x="432.0" y="142" class="cap" text-anchor="middle">x2</text><text x="522.0" y="142" class="cap" text-anchor="middle">x3</text><text x="612.0" y="142" class="cap" text-anchor="middle">x4</text><text x="288" y="172.0" class="lbl" text-anchor="end">You</text><rect x="300" y="150" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="172.0" class="num" text-anchor="middle">0.200</text><rect x="390" y="150" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="172.0" class="num" text-anchor="middle">0.600</text><rect x="480" y="150" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="172.0" class="num" text-anchor="middle">0.700</text><rect x="570" y="150" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="172.0" class="num" text-anchor="middle">1.100</text><rect x="296" y="186" width="362" height="42" rx="6" class="band-y"/><text x="288" y="212.0" class="lbl" text-anchor="end">are</text><rect x="300" y="190" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="212.0" class="num" text-anchor="middle">0.541</text><rect x="390" y="190" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="212.0" class="num" text-anchor="middle">1.040</text><rect x="480" y="190" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="212.0" class="num" text-anchor="middle">0.210</text><rect x="570" y="190" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="212.0" class="num" text-anchor="middle">1.800</text><text x="288" y="252.0" class="lbl" text-anchor="end">welcome</text><rect x="300" y="230" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="252.0" class="num" text-anchor="middle">1.809</text><rect x="390" y="230" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="252.0" class="num" text-anchor="middle">−0.316</text><rect x="480" y="230" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="252.0" class="num" text-anchor="middle">−0.180</text><rect x="570" y="230" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="252.0" class="num" text-anchor="middle">1.400</text><text x="300" y="320" class="shape" style="fill:#245A98">[L, d] = [3, 4]</text><text x="300" y="344" class="cap">батчта [B, 3, 4]; энкодер барлық жолды бірден алады</text></g>
  <g data-key="att" data-only="1"><text x="260" y="100" class="ttl">«are» сұранысының зейін салмақтары</text><text x="246" y="142" class="lbl" text-anchor="end">You</text><rect x="260" y="120" width="500" height="32" rx="4" fill="#F4F3EF"/><rect x="260" y="120" width="65.9" height="32" rx="4" class="br"/><text x="335.9" y="142" class="lbl-b">13.2%</text><text x="246" y="192" class="lbl" text-anchor="end">are</text><rect x="260" y="170" width="500" height="32" rx="4" fill="#F4F3EF"/><rect x="260" y="170" width="368.2" height="32" rx="4" class="br"/><text x="638.2" y="192" class="lbl-b">73.6%</text><text x="246" y="242" class="lbl" text-anchor="end">welcome</text><rect x="260" y="220" width="500" height="32" rx="4" fill="#F4F3EF"/><rect x="260" y="220" width="65.9" height="32" rx="4" class="br"/><text x="335.9" y="242" class="lbl-b">13.2%</text><foreignObject x="110" y="330.1" width="176" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="A[1] = \sum_k \alpha_k X[k]"></div></foreignObject><rect x="300" y="330" width="84" height="34" rx="4" class="br"/><text x="342.0" y="352" class="num" text-anchor="middle">0.664</text><rect x="390" y="330" width="84" height="34" rx="4" class="br"/><text x="432.0" y="352" class="num" text-anchor="middle">0.803</text><rect x="480" y="330" width="84" height="34" rx="4" class="br"/><text x="522.0" y="352" class="num" text-anchor="middle">0.223</text><rect x="570" y="330" width="84" height="34" rx="4" class="br"/><text x="612.0" y="352" class="num" text-anchor="middle">1.655</text><text x="300" y="400" class="cap">бір оқу басы, V = X: шығыста үш жолдың да қоспасы</text></g>
  <g data-key="an1" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">X[1] · кіріс</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.541</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">1.040</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">0.210</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.800</text><text x="346" y="202" class="lbl" text-anchor="end">+ A[1] · зейін</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">0.664</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">0.803</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">0.223</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.655</text><text x="346" y="272" class="lbl" text-anchor="end">= қосынды</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">1.205</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">1.844</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.433</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">3.455</text><path d="M540 290 V330" class="edge" marker-end="url(#en-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><text x="346" y="362" class="lbl-b" text-anchor="end">Y[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">−0.476</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">0.098</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.170</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.547</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#en-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">қысқа жол</text><foreignObject x="360" y="400.82" width="489" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>LayerNorm: орташа ≈ 0, стандартты ауытқу ≈ 1 (<span data-tex="\gamma = 1"></span>, <span data-tex="\beta = 0"></span>)</span></div></foreignObject></g>
  <g data-key="ffn" data-only="1"><text x="289" y="112" class="lbl" text-anchor="end">Y[1] · d = 4</text><rect x="303" y="90" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="112" class="num" text-anchor="middle">−0.476</text><rect x="393" y="90" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="112" class="num" text-anchor="middle">0.098</text><rect x="483" y="90" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="112" class="num" text-anchor="middle">−1.170</text><rect x="573" y="90" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="112" class="num" text-anchor="middle">1.547</text><path d="M480 130 V180" class="edge" marker-end="url(#en-arw)"/><foreignObject x="492" y="140.82" width="93" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_1"></span>, ReLU</span></div></foreignObject><text x="189" y="212" class="lbl" text-anchor="end">жасырын · 8</text><rect x="203" y="190" width="64" height="34" rx="4" class="by"/><text x="235.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="273" y="190" width="64" height="34" rx="4" class="by"/><text x="305.0" y="212" class="num" text-anchor="middle">0.230</text><rect x="343" y="190" width="64" height="34" rx="4" class="by"/><text x="375.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="413" y="190" width="64" height="34" rx="4" class="by"/><text x="445.0" y="212" class="num" text-anchor="middle">0.904</text><rect x="483" y="190" width="64" height="34" rx="4" class="by"/><text x="515.0" y="212" class="num" text-anchor="middle">0.470</text><rect x="553" y="190" width="64" height="34" rx="4" class="by"/><text x="585.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="623" y="190" width="64" height="34" rx="4" class="by"/><text x="655.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="693" y="190" width="64" height="34" rx="4" class="by"/><text x="725.0" y="212" class="num" text-anchor="middle">0.288</text><path d="M480 230 V280" class="edge" marker-end="url(#en-arw)"/><foreignObject x="492" y="240.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_2"></div></foreignObject><text x="289" y="312" class="lbl" text-anchor="end">F[1] · d = 4</text><rect x="303" y="290" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="312" class="num" text-anchor="middle">0.072</text><rect x="393" y="290" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="312" class="num" text-anchor="middle">0.116</text><rect x="483" y="290" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="312" class="num" text-anchor="middle">0.028</text><rect x="573" y="290" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="312" class="num" text-anchor="middle">0.168</text><foreignObject x="203" y="350.82" width="528" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="d_{ff} = 8"></span>-ге дейін кеңейеміз, ReLU жартысын нөлдейді, <span data-tex="d = 4"></span> еніне қайтамыз</span></div></foreignObject><text x="203" y="392" class="cap">әр позицияда бір желі, көршілер мұнда қатыспайды</text></g>
  <g data-key="an2" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">Y[1] · FFN-ге дейін</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">−0.476</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">0.098</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.170</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.547</text><text x="346" y="202" class="lbl" text-anchor="end">+ F[1] · Feed Forward</text><rect x="360" y="180" width="84" height="34" rx="4" class="by"/><text x="402.0" y="202" class="num" text-anchor="middle">0.072</text><rect x="450" y="180" width="84" height="34" rx="4" class="by"/><text x="492.0" y="202" class="num" text-anchor="middle">0.116</text><rect x="540" y="180" width="84" height="34" rx="4" class="by"/><text x="582.0" y="202" class="num" text-anchor="middle">0.028</text><rect x="630" y="180" width="84" height="34" rx="4" class="by"/><text x="672.0" y="202" class="num" text-anchor="middle">0.168</text><text x="346" y="272" class="lbl" text-anchor="end">= қосынды</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">−0.404</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">0.214</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">−1.142</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">1.715</text><path d="M540 290 V330" class="edge" marker-end="url(#en-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><foreignObject x="267" y="340.1" width="79" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700;justify-content:flex-end" data-tex="H^1[1]"></div></foreignObject><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">−0.476</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">0.113</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.178</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.541</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#en-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">қысқа жол</text><foreignObject x="360" y="400.82" width="489" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>LayerNorm: орташа ≈ 0, стандартты ауытқу ≈ 1 (<span data-tex="\gamma = 1"></span>, <span data-tex="\beta = 0"></span>)</span></div></foreignObject></g>
  <g data-key="stack" data-only="1"><text x="320" y="540" class="lbl" text-anchor="middle">X · [3, 4]</text><path d="M320 522 V494" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="450" width="240" height="40" rx="8" class="bx"/><text x="320" y="476" class="lbl" text-anchor="middle">Encoder 1</text><path d="M320 450 V432" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="390" width="240" height="40" rx="8" class="bx"/><text x="320" y="416" class="lbl" text-anchor="middle">Encoder 2</text><path d="M320 390 V372" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="330" width="240" height="40" rx="8" class="bx"/><text x="320" y="356" class="lbl" text-anchor="middle">Encoder 3</text><path d="M320 330 V312" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="270" width="240" height="40" rx="8" class="bx"/><text x="320" y="296" class="lbl" text-anchor="middle">Encoder 4</text><path d="M320 270 V252" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="210" width="240" height="40" rx="8" class="bx"/><text x="320" y="236" class="lbl" text-anchor="middle">Encoder 5</text><path d="M320 210 V192" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="150" width="240" height="40" rx="8" class="bx"/><text x="320" y="176" class="lbl" text-anchor="middle">Encoder 6</text><path d="M320 150 V124" class="edge" marker-end="url(#en-arw)"/><foreignObject x="255" y="90.1" width="130" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="H^N"></span> · [3, 4]</span></div></foreignObject><text x="40" y="300" class="cap">түпнұсқада N = 6;</text><text x="40" y="318" class="cap">әр қабаттың</text><text x="40" y="336" class="cap">өз салмақтары бар</text></g>
  <g data-key="mem" data-only="1"><path d="M392 106 H540 V470" fill="none" stroke="#C30B0A" stroke-width="2"/><path d="M540 470 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="450" width="240" height="40" rx="8" class="off"/><text x="740" y="476" class="lbl" text-anchor="middle">Decoder 1 · cross-attn</text><path d="M540 410 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="390" width="240" height="40" rx="8" class="off"/><text x="740" y="416" class="lbl" text-anchor="middle">Decoder 2 · cross-attn</text><path d="M540 350 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="330" width="240" height="40" rx="8" class="off"/><text x="740" y="356" class="lbl" text-anchor="middle">Decoder 3 · cross-attn</text><path d="M540 290 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="270" width="240" height="40" rx="8" class="off"/><text x="740" y="296" class="lbl" text-anchor="middle">Decoder 4 · cross-attn</text><path d="M540 230 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="210" width="240" height="40" rx="8" class="off"/><text x="740" y="236" class="lbl" text-anchor="middle">Decoder 5 · cross-attn</text><path d="M540 170 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="150" width="240" height="40" rx="8" class="off"/><text x="740" y="176" class="lbl" text-anchor="middle">Decoder 6 · cross-attn</text><foreignObject x="552" y="76.82" width="281" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>декодердің әр қабаты үшін <span data-tex="K, V \leftarrow H^N"></span></span></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Энкодердің бір қабаты: төрт блок</h4>
      <p>Энкодер қабаты бөлектелген: Multi-Head Attention, Add &amp; Norm, Feed Forward және тағы да Add &amp; Norm. «× N» жақтауы мұндай қабаттардың бірнешеу екенін еске салады.</p>
    </div>
    <div class="step-panel" data-on="x" data-focus="x">
      <div class="step-kicker">2-қадам · кіріс</div>
      <h4>Қабат бүкіл X матрицасын алады</h4>
      <p>Бірінші қабаттың кірісі: пішіні <code>[3, 4]</code> болатын <code>X = Embedding + PE</code>. Әрі қарай «are» жолын қадағалаймыз.</p>
    </div>
    <div class="step-panel" data-on="att" data-focus="att">
      <div class="step-kicker">3-қадам · self-attention</div>
      <h4>Зейін позицияларды араластырады</h4>
      <p>«are» сұранысы салмақты үш позицияның бәріне бөледі, жартысынан көбін өзіне қалдырды. <code>A[1]</code> шығысы жолдардың салмақталған қосындысына тең. Токендер бір-бірі туралы тек осы жерде біледі.</p>
    </div>
    <div class="step-panel" data-on="an1" data-focus="an1">
      <div class="step-kicker">4-қадам · Add &amp; Norm</div>
      <h4>Кірісті қайта қосып, нормалаймыз</h4>
      <p>Бастапқы <code>X[1]</code> зейінді айналып өтіп, <code>A[1]</code>-ге қосылады. Қосындының масштабы өсті, LayerNorm оны орташа 0 мен шашырау 1-ге қайтарады. Толығырақ төмендегі бөлек интерактивте.</p>
    </div>
    <div class="step-panel" data-on="ffn" data-focus="ffn">
      <div class="step-kicker">5-қадам · Feed Forward</div>
      <h4>Әр позицияға бір кішкентай желі</h4>
      <p><span class="math-inline" data-tex="\mathrm{FFN}(y) = \max(0,\ yW_1 + b_1)\,W_2 + b_2"></span>: вектор 8 координатаға дейін кеңейіп, ReLU-дан өтеді де, қайтадан 4-ке дейін қысылады. Позициялар мұнда араласпайды.</p>
    </div>
    <div class="step-panel" data-on="an2" data-focus="an2">
      <div class="step-kicker">6-қадам · екінші Add &amp; Norm</div>
      <h4>Feed Forward айналасындағы сол тәсіл</h4>
      <p><code>Y[1]</code> Feed Forward-ты айналып өтіп, оның шығысына қосылады да, қайтадан нормаланады. <span class="math-inline" data-tex="H^1[1]"></span> шығады, бұл ені сол 4 болатын бірінші қабат шығысының жолы.</p>
    </div>
    <div class="step-panel" data-on="stack" data-focus="stack">
      <div class="step-kicker">7-қадам · стек</div>
      <h4>Қабаттар N рет қайталанады</h4>
      <p>Encoder 1 шығысы Encoder 2 кірісіне айналады, әрі қарай да солай. Құрылысы бір, әр қабаттың параметрлері бөлек, <code>[3, 4]</code> пішіні бүкіл жолда сақталады.</p>
    </div>
    <div class="step-panel" data-on="stack mem" data-focus="mem">
      <div class="step-kicker">8-қадам · жад</div>
      <h4>Соңғы шығыс барлық декодерге барады</h4>
      <p>Соңғы энкодердің <span class="math-inline" data-tex="H^N"></span> шығысы бастапқы сөйлемнің жадын сақтайды. Декодердің әр қабаты одан cross-attention үшін кілттер мен мәндерді құрады; сұраныстар декодердің өзінен келеді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<h3 id="add-norm">Add &amp; Norm толығырақ</h3>

<p>Қабат схемасында Add &amp; Norm үлкен блоктардың арасындағы жіңішке жолақ болып тұр, бірақ онсыз алты қабатты стек оқытылмас еді. Ішінде тәуелсіз екі идея бар. <strong>Add</strong> қалдық байланысты (residual) білдіреді: ішкі қабаттың кірісі оның шығысына қосылады, сөйтіп сигналдың айналып өтетін қысқа жолы пайда болады. <strong>Norm</strong> LayerNorm-ды білдіреді: әр жол нөлдік орташа мен бірлік шашырауға келтіріледі, содан кейін үйретілетін γ мен β арқылы масштабталады.</p>

<div class="math-display" data-tex="y = \mathrm{LayerNorm}\big(x + \mathrm{Sublayer}(x)\big), \qquad \mathrm{LayerNorm}(s) = \gamma \odot \frac{s - \mu}{\sqrt{\sigma^2 + \varepsilon}} + \beta"></div>

<p>Residual тереңдік мәселесін шешеді. Ішкі қабатқа векторды қайта құрудың қажеті жоқ, оған түзетуді үйренсе жеткілікті, ал градиент қысқа жолмен әр блокта өшпей, төменгі қабаттарға жетеді. LayerNorm масштаб мәселесін шешеді: әр қосудан кейін сандар өседі, нормалаусыз бірнеше қабаттан соң softmax пен ReLU қолайсыз аралықтарда жұмыс істер еді. <span class="math-inline" data-tex="\mu"></span> мен <span class="math-inline" data-tex="\sigma"></span> статистикасы бір токеннің координаталары бойынша есептеледі, сондықтан ол сөйлемдегі токен санына да, батчтағы сөйлем санына да тәуелді емес.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · «are» үшін бірінші Add &amp; Norm</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Бір жолды қосу және нормалау</div>
    <div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="s = (1.205,\;1.844,\;0.433,\;3.455)"></div><div class="worked-trace-note">X[1] + A[1]</div></div>
    <div class="worked-trace-row"><div class="worked-trace-name">μ, σ</div><div class="math-display worked-trace-math" data-tex="\mu = 1.734,\quad \sigma = 1.112"></div><div class="worked-trace-note">жолдың төрт координатасы бойынша</div></div>
    <div class="worked-trace-row"><div class="worked-trace-name">LN</div><div class="math-display worked-trace-math" data-tex="(s-\mu)/\sigma = (-0.476,\;0.098,\;-1.170,\;1.547)"></div><div class="worked-trace-note">γ = 1, β = 0</div></div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> координаталардың реті сақталды (ең үлкені ең үлкен болып қалды), бірақ масштаб бірлікке қайтты. Төменде қанша қабат болса да, келесі ішкі қабат біріншісі алғандай шамадағы сандарды алады.</p>
</div>

<div class="callout-blue"><strong>Кейін өзгертілген рет:</strong> түпнұсқа мақалада нормалау қосудан <em>кейін</em> тұрады. Бұл Post-LN, барлық интерактивте сол көрсетілген. Қазіргі іске асырулардың бәрі дерлік Pre-LN қолданады: <code>x + f(LayerNorm(x))</code>. Себебі практикалық: Post-LN learning rate-ті мұқият қыздыруды (warmup) талап етеді, әйтпесе терең стек нашар жинақталады. Блоктар жиыны бұл ретте өзгермейді.</div>

<p>Қадамдап көрейік: блок қайда тұр, қосу не істейді, нормалау қай ось бойынша есептеледі және әр қадамда сандар қалай өзгереді.</p>

<div class="stage" id="stageAn" tabindex="0">
  <div class="stage-figure">
<svg id="an" viewBox="0 0 960 560" role="img" aria-label="Add және Norm: трансформер схемасы, содан кейін residual, қадамдарға бөлінген LayerNorm және Pre-LN">
  <style>
    #an { font-family: Helvetica, Arial, sans-serif; }
    #an text { fill: #111111; }
    #an .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #an .offt { fill: #A29C92; font-size: 14px; }
    #an .offs { fill: #A29C92; font-size: 12px; }
    #an .is-focus .offt, #an .is-focus .offs { font-weight: 400; }
    #an .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #an .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #an .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #an .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #an .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #an .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #an .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #an .lbl { font-size: 15px; }
    #an .lbl-b { font-size: 15px; font-weight: 700; }
    #an .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #an .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #an .cap { font-size: 13px; fill: #5E5850; }
    #an .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #an .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #an .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #an .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #an .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #an .band-y { fill: #FFF3C4; }
    #an .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="an-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="an-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="an-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="an-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#an-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#an-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="layer" data-only="1"><text x="550" y="100" class="lbl-b" text-anchor="middle">N × Encoder Layer</text><rect x="210" y="150" width="680" height="250" rx="12" fill="#F7F6F2" stroke="#D9D5CC" stroke-width="1.4"/><path d="M40 300 H930" stroke="#5E5850" stroke-width="2.4" fill="none"/><path d="M930 300 H945" class="edge" marker-end="url(#an-arw)"/><rect x="70" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="96" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="122" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="148" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="70" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="96" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="122" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="148" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="70" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="96" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="122" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="148" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><text x="122" y="360" class="cap" text-anchor="middle">X · [L, d]</text><rect x="260" y="230" width="130" height="140" rx="8" class="br"/><text x="325" y="296" class="lbl-b" text-anchor="middle">Multi-Head</text><text x="325" y="316" class="lbl-b" text-anchor="middle">Attention</text><rect x="415" y="230" width="70" height="140" rx="8" class="bx" style="stroke-width:2.6"/><text x="450" y="296" class="lbl-b" text-anchor="middle">Add &amp;</text><text x="450" y="316" class="lbl-b" text-anchor="middle">Norm</text><rect x="530" y="230" width="130" height="140" rx="8" class="by"/><text x="595" y="306" class="lbl-b" text-anchor="middle">Feed Forward</text><rect x="685" y="230" width="70" height="140" rx="8" class="bx" style="stroke-width:2.6"/><text x="720" y="296" class="lbl-b" text-anchor="middle">Add &amp;</text><text x="720" y="316" class="lbl-b" text-anchor="middle">Norm</text><path d="M232 300 C 200 140, 420 140, 446 226" fill="none" stroke="#C29E08" stroke-width="2.4" marker-end="url(#an-arwy)"/><path d="M505 300 C 480 140, 690 140, 716 226" fill="none" stroke="#C29E08" stroke-width="2.4" marker-end="url(#an-arwy)"/><text x="560" y="136" class="cap" style="fill:#8C7106" text-anchor="middle">сары доғалар: қысқа жол, x ішкі қабатты айналып өтеді</text><text x="780" y="340" class="cap">келесі қабатқа</text><text x="780" y="358" class="cap">[L, d]</text><text x="210" y="440" class="cap">әр ішкі қабаттың өз қаптамасы бар: y = LayerNorm(x + Sublayer(x)); энкодерде екеу, декодерде үшеу</text></g>
  <g data-key="add" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">x = X[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.541</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">1.040</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">0.210</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.800</text><text x="346" y="202" class="lbl" text-anchor="end">+ Sublayer(x) = A[1]</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">0.664</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">0.803</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">0.223</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.655</text><text x="346" y="272" class="lbl" text-anchor="end">= x + A[1]</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">1.205</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">1.844</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.433</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">3.455</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#an-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">x өзгеріссіз</text><text x="200" y="350" class="lbl">ішкі қабат бүкіл векторды емес, x-ке түзетуді ғана үйренеді;</text><text x="200" y="376" class="lbl">градиент қысқа жолмен төменгі қабаттарға өшпей жетеді</text></g>
  <g data-key="shape" data-only="1"><text x="120" y="110" class="ttl">қосу үшін пішін бірдей болуы керек</text><rect x="120" y="140" width="24" height="24" class="bx"/><rect x="146" y="140" width="24" height="24" class="bx"/><rect x="172" y="140" width="24" height="24" class="bx"/><rect x="198" y="140" width="24" height="24" class="bx"/><rect x="120" y="166" width="24" height="24" class="bx"/><rect x="146" y="166" width="24" height="24" class="bx"/><rect x="172" y="166" width="24" height="24" class="bx"/><rect x="198" y="166" width="24" height="24" class="bx"/><rect x="120" y="192" width="24" height="24" class="bx"/><rect x="146" y="192" width="24" height="24" class="bx"/><rect x="172" y="192" width="24" height="24" class="bx"/><rect x="198" y="192" width="24" height="24" class="bx"/><text x="252" y="182" class="shape">+</text><rect x="280" y="140" width="24" height="24" class="br"/><rect x="306" y="140" width="24" height="24" class="br"/><rect x="332" y="140" width="24" height="24" class="br"/><rect x="358" y="140" width="24" height="24" class="br"/><rect x="280" y="166" width="24" height="24" class="br"/><rect x="306" y="166" width="24" height="24" class="br"/><rect x="332" y="166" width="24" height="24" class="br"/><rect x="358" y="166" width="24" height="24" class="br"/><rect x="280" y="192" width="24" height="24" class="br"/><rect x="306" y="192" width="24" height="24" class="br"/><rect x="332" y="192" width="24" height="24" class="br"/><rect x="358" y="192" width="24" height="24" class="br"/><text x="412" y="182" class="shape">=</text><rect x="440" y="140" width="24" height="24" class="by"/><rect x="466" y="140" width="24" height="24" class="by"/><rect x="492" y="140" width="24" height="24" class="by"/><rect x="518" y="140" width="24" height="24" class="by"/><rect x="440" y="166" width="24" height="24" class="by"/><rect x="466" y="166" width="24" height="24" class="by"/><rect x="492" y="166" width="24" height="24" class="by"/><rect x="518" y="166" width="24" height="24" class="by"/><rect x="440" y="192" width="24" height="24" class="by"/><rect x="466" y="192" width="24" height="24" class="by"/><rect x="492" y="192" width="24" height="24" class="by"/><rect x="518" y="192" width="24" height="24" class="by"/><text x="560" y="182" class="lbl-b" style="fill:#4d7a14">✓ [3, 4] + [3, 4]</text><rect x="120" y="280" width="24" height="24" class="bx"/><rect x="146" y="280" width="24" height="24" class="bx"/><rect x="172" y="280" width="24" height="24" class="bx"/><rect x="198" y="280" width="24" height="24" class="bx"/><rect x="120" y="306" width="24" height="24" class="bx"/><rect x="146" y="306" width="24" height="24" class="bx"/><rect x="172" y="306" width="24" height="24" class="bx"/><rect x="198" y="306" width="24" height="24" class="bx"/><rect x="120" y="332" width="24" height="24" class="bx"/><rect x="146" y="332" width="24" height="24" class="bx"/><rect x="172" y="332" width="24" height="24" class="bx"/><rect x="198" y="332" width="24" height="24" class="bx"/><text x="252" y="322" class="shape">+</text><rect x="280" y="280" width="24" height="24" class="br"/><rect x="306" y="280" width="24" height="24" class="br"/><rect x="332" y="280" width="24" height="24" class="br"/><rect x="358" y="280" width="24" height="24" class="br"/><rect x="384" y="280" width="24" height="24" class="br"/><rect x="410" y="280" width="24" height="24" class="br"/><rect x="436" y="280" width="24" height="24" class="br"/><rect x="462" y="280" width="24" height="24" class="br"/><rect x="280" y="306" width="24" height="24" class="br"/><rect x="306" y="306" width="24" height="24" class="br"/><rect x="332" y="306" width="24" height="24" class="br"/><rect x="358" y="306" width="24" height="24" class="br"/><rect x="384" y="306" width="24" height="24" class="br"/><rect x="410" y="306" width="24" height="24" class="br"/><rect x="436" y="306" width="24" height="24" class="br"/><rect x="462" y="306" width="24" height="24" class="br"/><rect x="280" y="332" width="24" height="24" class="br"/><rect x="306" y="332" width="24" height="24" class="br"/><rect x="332" y="332" width="24" height="24" class="br"/><rect x="358" y="332" width="24" height="24" class="br"/><rect x="384" y="332" width="24" height="24" class="br"/><rect x="410" y="332" width="24" height="24" class="br"/><rect x="436" y="332" width="24" height="24" class="br"/><rect x="462" y="332" width="24" height="24" class="br"/><text x="500" y="322" class="lbl-b" style="fill:#C30B0A">× [3, 4] + [3, 8]: қосылмайды</text><foreignObject x="120" y="400.82" width="750" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>сондықтан әр ішкі қабат <span data-tex="d_{model}"></span> енін қайтаруы керек: FFN <span data-tex="d_{ff}"></span>-ке дейін кеңейіп, қайта қысылады,</span></div></foreignObject><foreignObject x="120" y="420.82" width="652" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>зейін бастары жалғанып, <span data-tex="W^O"></span> арқылы өтеді; <span data-tex="d_{model}"></span> бүкіл негізгі жолдың ортақ ені</span></div></foreignObject></g>
  <g data-key="axis" data-only="1"><text x="300" y="120" class="ttl">барлық токен үшін x + Sublayer(x) · [3, 4]</text><text x="342.0" y="142" class="cap" text-anchor="middle">x1</text><text x="432.0" y="142" class="cap" text-anchor="middle">x2</text><text x="522.0" y="142" class="cap" text-anchor="middle">x3</text><text x="612.0" y="142" class="cap" text-anchor="middle">x4</text><text x="288" y="172.0" class="lbl" text-anchor="end">You</text><rect x="300" y="150" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="172.0" class="num" text-anchor="middle">0.637</text><rect x="390" y="150" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="172.0" class="num" text-anchor="middle">1.150</text><rect x="480" y="150" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="172.0" class="num" text-anchor="middle">1.230</text><rect x="570" y="150" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="172.0" class="num" text-anchor="middle">2.329</text><rect x="296" y="186" width="362" height="42" rx="6" class="band-y"/><text x="288" y="212.0" class="lbl" text-anchor="end">are</text><rect x="300" y="190" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="212.0" class="num" text-anchor="middle">1.205</text><rect x="390" y="190" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="212.0" class="num" text-anchor="middle">1.844</text><rect x="480" y="190" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="212.0" class="num" text-anchor="middle">0.433</text><rect x="570" y="190" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="212.0" class="num" text-anchor="middle">3.455</text><text x="288" y="252.0" class="lbl" text-anchor="end">welcome</text><rect x="300" y="230" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="252.0" class="num" text-anchor="middle">3.258</text><rect x="390" y="230" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="252.0" class="num" text-anchor="middle">−0.342</text><rect x="480" y="230" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="252.0" class="num" text-anchor="middle">−0.203</text><rect x="570" y="230" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="252.0" class="num" text-anchor="middle">2.818</text><rect x="296" y="146" width="87" height="120" rx="6" fill="none" stroke="#9A948A" stroke-width="1.6" stroke-dasharray="5 4"/><path d="M660 207 H700" class="edge-y" marker-end="url(#an-arwy)"/><text x="710" y="202" class="lbl-b" style="fill:#8C7106">LayerNorm</text><text x="710" y="222" class="cap">жол бойымен:</text><text x="710" y="240" class="cap">бір токеннің 4 саны</text><text x="300" y="300" class="cap">үзік сызық: BatchNorm баған бойынша, токендер мен батч арқылы санар еді, мұнда олай емес:</text><text x="300" y="320" class="cap">статистика сөйлем ұзындығына да, көрші мысалдарға да, PAD-қа да тәуелді емес</text></g>
  <g data-key="mean" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">x + A[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="by"/><text x="402.0" y="132" class="num" text-anchor="middle">1.205</text><rect x="450" y="110" width="84" height="34" rx="4" class="by"/><text x="492.0" y="132" class="num" text-anchor="middle">1.844</text><rect x="540" y="110" width="84" height="34" rx="4" class="by"/><text x="582.0" y="132" class="num" text-anchor="middle">0.433</text><rect x="630" y="110" width="84" height="34" rx="4" class="by"/><text x="672.0" y="132" class="num" text-anchor="middle">3.455</text><foreignObject x="360" y="174.1" width="371" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mu = (1.205 + 1.844 + 0.433 + 3.455)/4 = 1.734"></div></foreignObject><foreignObject x="275" y="230.1" width="71" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="x - \mu"></div></foreignObject><rect x="360" y="230" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="252" class="num" text-anchor="middle">−0.529</text><rect x="450" y="230" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="252" class="num" text-anchor="middle">0.110</text><rect x="540" y="230" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="252" class="num" text-anchor="middle">−1.301</text><rect x="630" y="230" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="252" class="num" text-anchor="middle">1.721</text><text x="360" y="310" class="cap">орташаны шегергенде жолдың орташасы нөл; шашырау әзірге бұрынғыдай</text></g>
  <g data-key="std" data-only="1"><foreignObject x="275" y="110.1" width="71" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="x - \mu"></div></foreignObject><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">−0.529</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">0.110</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.301</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.721</text><foreignObject x="360" y="174.1" width="371" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\sigma = \sqrt{\mathrm{mean}((x - \mu)^2) + \varepsilon} = \sqrt{1.236} = 1.112"></div></foreignObject><foreignObject x="245" y="230.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700;justify-content:flex-end" data-tex="(x - \mu)/\sigma"></div></foreignObject><rect x="360" y="230" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="252" class="num" text-anchor="middle">−0.476</text><rect x="450" y="230" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="252" class="num" text-anchor="middle">0.098</text><rect x="540" y="230" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="252" class="num" text-anchor="middle">−1.170</text><rect x="630" y="230" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="252" class="num" text-anchor="middle">1.547</text><text x="360" y="304" class="cap">енді орташа 0, ауытқу 1:</text><text x="360" y="322" class="cap">3.455 координатасы 1.547 болды</text><line x1="360" x2="900" y1="470" y2="470" stroke="#9A948A"/><rect x="386" y="424.2" width="30" height="45.8" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="424" y="470.0" width="30" height="18.1" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="516" y="399.9" width="30" height="70.1" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="554" y="466.3" width="30" height="3.7" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="646" y="453.5" width="30" height="16.5" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="684" y="470.0" width="30" height="44.5" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="776" y="338.7" width="30" height="131.3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="814" y="411.2" width="30" height="58.8" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><text x="200" y="440" class="cap">сары: дейін,</text><text x="200" y="458" class="cap">жасыл: кейін</text></g>
  <g data-key="gb" data-only="1"><foreignObject x="290" y="110.1" width="56" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="\hat y"></div></foreignObject><rect x="360" y="110" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="132" class="num" text-anchor="middle">−0.476</text><rect x="450" y="110" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="132" class="num" text-anchor="middle">0.098</text><rect x="540" y="110" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.170</text><rect x="630" y="110" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="132" class="num" text-anchor="middle">1.547</text><foreignObject x="282" y="180.1" width="64" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="\times\,\gamma"></div></foreignObject><rect x="360" y="180" width="84" height="34" rx="4" class="by"/><text x="402.0" y="202" class="num" text-anchor="middle">1.0</text><rect x="450" y="180" width="84" height="34" rx="4" class="by"/><text x="492.0" y="202" class="num" text-anchor="middle">1.0</text><rect x="540" y="180" width="84" height="34" rx="4" class="by"/><text x="582.0" y="202" class="num" text-anchor="middle">1.0</text><rect x="630" y="180" width="84" height="34" rx="4" class="by"/><text x="672.0" y="202" class="num" text-anchor="middle">1.0</text><foreignObject x="282" y="250.1" width="64" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="+\,\beta"></div></foreignObject><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">0.0</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">0.0</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.0</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">0.0</text><text x="346" y="362" class="lbl-b" text-anchor="end">Y[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">−0.476</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">0.098</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.170</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.547</text><foreignObject x="360" y="400.82" width="542" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="\gamma"></span>, <span data-tex="\beta"></span>: ұзындығы <span data-tex="d"></span> үйретілетін векторлар; <span data-tex="\gamma = 1"></span>, <span data-tex="\beta = 0"></span> болғандықтан <span data-tex="\hat y"></span> өзгермейді.</span></div></foreignObject><text x="360" y="440" class="cap">Оқытылған желі координатаға керек масштаб пен ығысуды қайтара алады.</text></g>
  <g data-key="pre" data-only="1"><text x="60" y="90" class="lbl-b">Post-LN · түпнұсқа мақала: LN(x + Sublayer(x))</text><path d="M60 170 H880" stroke="#5E5850" stroke-width="2" fill="none"/><path d="M880 170 H900" class="edge" marker-end="url(#an-arw)"/><foreignObject x="70" y="176.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="x"></div></foreignObject><rect x="250" y="146" width="170" height="48" rx="8" class="br"/><text x="335.0" y="175" class="lbl-b" text-anchor="middle">Sublayer</text><circle cx="520" cy="170" r="16" fill="#fff" stroke="#C29E08" stroke-width="2"/><text x="520" y="176" class="lbl-b" text-anchor="middle">+</text><rect x="600" y="146" width="150" height="48" rx="8" class="bx"/><text x="675.0" y="175" class="lbl-b" text-anchor="middle">LayerNorm</text><path d="M150 170 C 150 110, 520 110, 520 152" fill="none" stroke="#C29E08" stroke-width="2.2" marker-end="url(#an-arwy)"/><text x="60" y="280" class="lbl-b">Pre-LN · қазіргі модельдер: x + Sublayer(LN(x))</text><path d="M60 360 H880" stroke="#5E5850" stroke-width="2" fill="none"/><path d="M880 360 H900" class="edge" marker-end="url(#an-arw)"/><foreignObject x="70" y="366.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="x"></div></foreignObject><rect x="220" y="336" width="150" height="48" rx="8" class="bx"/><text x="295.0" y="365" class="lbl-b" text-anchor="middle">LayerNorm</text><rect x="420" y="336" width="170" height="48" rx="8" class="br"/><text x="505.0" y="365" class="lbl-b" text-anchor="middle">Sublayer</text><circle cx="680" cy="360" r="16" fill="#fff" stroke="#C29E08" stroke-width="2"/><text x="680" y="366" class="lbl-b" text-anchor="middle">+</text><path d="M150 360 C 150 300, 680 300, 680 342" fill="none" stroke="#C29E08" stroke-width="2.2" marker-end="url(#an-arwy)"/><text x="60" y="450" class="cap">Pre-LN-де қысқа жол нормалаудан мүлде өтпейді: градиент таза қосынды бойымен ағады,</text><text x="60" y="470" class="cap">терең стек learning rate-ті ұзақ қыздырусыз жинақталады; блоктар жиыны сол күйінде</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Add &amp; Norm әр ішкі қабаттан кейін тұрады</h4>
      <p>Барлық Add &amp; Norm бөлектелген: энкодер қабатында екеу, декодер қабатында үшеу. Бұл зейін мен Feed Forward-ты қаптайтын бір ғана құрылым.</p>
    </div>
    <div class="step-panel" data-on="layer" data-focus="layer">
      <div class="step-kicker">2-қадам · бүкіл қабат</div>
      <h4>Әр ішкі қабатты айналып өтетін қысқа жол</h4>
      <p>Ішкі қабаттың кірісі екі жолмен жүреді: ішкі қабаттың өзі арқылы және оны айналып өтетін доға бойымен. Олар Add &amp; Norm блогында кездеседі: алдымен қосылады, содан кейін нормаланады. <code>[L, d]</code> пішіні сақталады.</p>
    </div>
    <div class="step-panel" data-on="add" data-focus="add">
      <div class="step-kicker">3-қадам · Add</div>
      <h4>Residual: x + Sublayer(x)</h4>
      <p>Ішкі қабатқа бүкіл векторды қайта құрудың қажеті жоқ, түзетуді үйренсе жеткілікті. Түзету керек болмаса, ішкі қабатқа x-ті қайталағаннан гөрі нөлге жуық мән шығару оңай.</p>
    </div>
    <div class="step-panel" data-on="shape" data-focus="shape">
      <div class="step-kicker">4-қадам · шарт</div>
      <h4>Тек бірдей пішіндерді қосуға болады</h4>
      <p>Residual векторларды координата бойынша қосады. Барлық ішкі қабатқа қойылатын талап осыдан шығады: шығыстағы ен кірістегідей, <code>d_model</code> болуы керек.</p>
    </div>
    <div class="step-panel" data-on="axis" data-focus="axis">
      <div class="step-kicker">5-қадам · Norm: қай ось бойынша</div>
      <h4>LayerNorm әр токенді бөлек нормалайды</h4>
      <p>Орташа мен шашырау бір жолдың төрт координатасы бойынша есептеледі. Токендер мен батч мысалдары бір-біріне әсер етпейді.</p>
    </div>
    <div class="step-panel" data-on="mean" data-focus="mean">
      <div class="step-kicker">6-қадам · центрлеу</div>
      <h4>Жолдың орташасын шегереміз</h4>
      <p>Қосындының төрт координатасының орташасы 1.734-ке тең. Шегергеннен кейін координаталар нөлдің айналасына таралады.</p>
    </div>
    <div class="step-panel" data-on="std" data-focus="std">
      <div class="step-kicker">7-қадам · масштаб</div>
      <h4>Стандартты ауытқуға бөлеміз</h4>
      <p>σ = 1.112, бөлгеннен кейін жолдың шашырауы бірге тең. Қосудан кейін өскен масштаб қалпына келеді, келесі ішкі қабат үйреншікті шамадағы сандарды алады.</p>
    </div>
    <div class="step-panel" data-on="gb" data-focus="gb">
      <div class="step-kicker">8-қадам · γ және β</div>
      <h4>Үйретілетін масштаб пен ығысу</h4>
      <p>Соңғы қадам: <span class="math-inline" data-tex="\hat y \odot \gamma + \beta"></span>. Нормалау желіге міндеттелмейді: қажет болса, ол γ мен β-ны үйреніп, координаталарға керек аралықты қайтарады.</p>
    </div>
    <div class="step-panel" data-on="pre" data-focus="pre">
      <div class="step-kicker">9-қадам · Post-LN және Pre-LN</div>
      <h4>Нормалау қай жерде тұрады</h4>
      <p>Түпнұсқа мақалада LayerNorm қосындыдан кейін тұрады, барлық интерактивте осы көрсетілген. Қазіргі модельдер ішкі қабаттың кірісін нормалап, қосындыны таза қалдырады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<h3 id="ffn">Feed Forward толығырақ</h3>

<p>Токендер ақпаратты self-attention-де алмасады, қабаттың басқа еш жерінде мұндай болмайды. Feed Forward жұмыстың екінші жартысына жауап береді: әр токен көршілерінен керегін жинап алған соң, оның векторын <strong>өңдеу</strong> керек, яғни ондағы белгілерді танып, түзету жазу керек. Энкодердің екінші ішкі қабаты (және декодердің үшінші ішкі қабаты) осымен айналысады.</p>

<p>FFN-нің басты қасиеті: ол <strong>позициялық</strong> (position-wise). Кіріске пішіні <code>[L, d_model]</code> болатын <code>Y</code> матрицасы келеді, бірақ жолдар өзара араласпайды: салмақтары бірдей бір кішкентай желі әр жолға бөлек қолданылады. Әр токеннің үстінде желінің өз көшірмесі тұр деп елестетуге болады («You are welcome» үшін үш көшірме), көшірмелердің бәрі бірдей.</p>

<p>Желінің өзі арасында ReLU бар екі сызықтық қабаттан тұрады. Біріншісі векторды <code>d_model</code>-ден <code>d_ff</code> координатаға дейін кеңейтеді (мұнда 4-тен 8-ге, түпнұсқа модельде 512-ден 2048-ге), ReLU теріс мәндерді нөлдейді, екіншісі қайтадан <code>d_model</code>-ге дейін қысады:</p>

<div class="math-display" data-tex="\mathrm{FFN}(y) = \max(0,\; y W_1 + b_1)\, W_2 + b_2, \qquad W_1 \in \mathbb{R}^{d_{\text{model}} \times d_{\text{ff}}},\;\; W_2 \in \mathbb{R}^{d_{\text{ff}} \times d_{\text{model}}}"></div>

<p>Матрицалық жазба ішінде не болып жатқанын жасырады. Оны нейрондар бойынша оқиық. <code>d_ff</code> жасырын нейронның әрқайсысының өз <span class="math-inline" data-tex="W_1[:, j]"></span> бағаны бар. Бұл нейрон кіріспен скаляр көбейтінді арқылы салыстыратын үлгі. Ығысу қосылғаннан кейін реакция оң болса, нейрон қосылып, шығысқа реакция күшіне көбейтілген өз <span class="math-inline" data-tex="W_2[j, :]"></span> жолын жазады. Теріс болса, ReLU оны нөлге айналдырады да, нейрон үнсіз қалады. FFN шығысы қосылған нейрондар жолдарының қосындысына тең:</p>

<div class="math-display" data-tex="\mathrm{FFN}(y) = \sum_{j=1}^{d_{\text{ff}}} \underbrace{\max\big(0,\; y \cdot W_1[:, j] + b_{1,j}\big)}_{h_j \text{: нейрон реакциясы, } j}\; W_2[j, :] \;+\; b_2"></div>

<p>Кеңейтудің не үшін керегі осыдан түсінікті: <code>d_ff</code> қабат тани алатын үлгілер санын және ол жаза алатын түзетулер санын береді. Сондықтан интерпретация жөніндегі жұмыстарда FFN «кілт-мән» түріндегі жад деп сипатталады: <span class="math-inline" data-tex="W_1"></span> бағандары кілт, <span class="math-inline" data-tex="W_2"></span> жолдары мән рөлін атқарады. Бұл ең ауыр ішкі қабат: түпнұсқа модельде FFN-нің әр қабатта 2.10 млн салмағы бар, ал multi-head attention-де 1.05 млн.</p>

<div class="callout-blue"><strong>Позициялық деген «контекстсіз» дегенді білдірмейді:</strong> FFN көрші токендерді көрмейді, бірақ оның кірісіне келгенше жол self-attention-нен өтіп қойған және бүкіл сөйлемнің қоспасын алып жүр. Зейін ақпаратты позициялар арасында тасиды, Feed Forward оны позиция ішінде өңдейді. Сондықтан қабаттар кезектеседі: алмасу, өңдеу, тағы да алмасу.</div>

<div class="callout-red"><strong>ReLU болмаса, кеңейту ештеңе бермес еді:</strong> қатарынан тұрған екі сызықтық қабат бір сызықтық қабатқа тең. Бейсызықтықсыз <span class="math-inline" data-tex="(yW_1 + b_1)W_2 + b_2 = y(W_1W_2) + (b_1W_2 + b_2)"></span>, мұндағы <span class="math-inline" data-tex="W_1W_2"></span> кәдімгі 4 × 4 матрица, сөйтіп сегіз жасырын координата артық есептеуге айналар еді. ReLU нейрондардың бір бөлігін өшіреді, ал қосылып қалғандар жиыны <em>қандай</em> кіріс келгеніне тәуелді.</div>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · are токені үшін FFN</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Екінші ішкі қабаттан бір өту</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">y кірісі</div>
      <div class="math-display worked-trace-math" data-tex="y = (-0.476,\;0.098,\;-1.170,\;1.547)"></div>
      <div class="worked-trace-note">бірінші Add &amp; Norm-нан кейінгі «are» жолы</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="yW_1"></span> + <span class="math-inline" data-tex="b_1"></span></div>
      <div class="math-display worked-trace-math" data-tex="z = (-1.031,\;0.230,\;-1.049,\;0.904,\;0.470,\;-1.295,\;-1.038,\;0.288)"></div>
      <div class="worked-trace-note">сегіз реакция, жартысы теріс</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">ReLU</div>
      <div class="math-display worked-trace-math" data-tex="h = (0,\;0.230,\;0,\;0.904,\;0.470,\;0,\;0,\;0.288)"></div>
      <div class="worked-trace-note">2, 4, 5 және 8-нейрондар қосылды</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="hW_2"></span> + <span class="math-inline" data-tex="b_2"></span></div>
      <div class="math-display worked-trace-math" data-tex="F = (0.072,\;0.116,\;0.028,\;0.168)"></div>
      <div class="worked-trace-note">қайтадан 4 координата, y-ке қосуға болады</div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> «are» векторы сегіз үлгімен салыстырылды, төртеуі жауап берді. Шығыс олардың <span class="math-inline" data-tex="W_2"></span> матрицасындағы төрт жолының 0.230, 0.904, 0.470 және 0.288 салмақтарымен алынған қосындысы мен <span class="math-inline" data-tex="b_2"></span> қосындысына тең. Үлестер бірін-бірі едәуір өшіреді, <code>F</code> ұзындығы 0.22, ал <code>y</code> ұзындығы 2.00, яғни он есеге жуық кіші: FFN векторды қайта жазбайды, түзету енгізеді. <code>y</code>-ке қосып, LayerNorm қолданғаннан кейін бұл түзетуден <span class="math-inline" data-tex="H^1[1] = (-0.476,\ 0.113,\ -1.178,\ 1.541)"></span> шығады.</p>
</div>

<p>Қадамдап көрейік: блок қайда тұр, токендер бойынша қалай көбейеді, бір нейронның ішінде не болады, ReLU қосылатын нейрондарды қалай таңдайды және олардан шығыс қалай жиналады.</p>

<div class="stage" id="stageFf" tabindex="0">
  <div class="stage-figure">
<svg id="ff" viewBox="0 0 960 580" role="img" aria-label="Feed Forward: трансформердегі орны, әр токенге желінің бөлек көшірмесі, нейрондар, ReLU, шығысты жинау және өлшемдер">
  <style>
    #ff { font-family: Helvetica, Arial, sans-serif; }
    #ff text { fill: #111111; }
    #ff .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ff .offt { fill: #A29C92; font-size: 14px; }
    #ff .offs { fill: #A29C92; font-size: 12px; }
    #ff .is-focus .offt, #ff .is-focus .offs { font-weight: 400; }
    #ff .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ff .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ff .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ff .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ff .lbl { font-size: 15px; }
    #ff .lbl-b { font-size: 15px; font-weight: 700; }
    #ff .nums { font-size: 12px; font-family: "Courier New", Courier, monospace; }
    #ff .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ff .idx { font-size: 12px; fill: #5E5850; }
    #ff .cap { font-size: 13px; fill: #5E5850; }
    #ff .capy { font-size: 13px; fill: #8C7106; }
    #ff .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ff .muted { fill: #A29C92; }
    #ff .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ff .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ff .wire { stroke: #E4E1D7; stroke-width: 1; fill: none; }
    #ff .wire-y { stroke: #C29E08; stroke-width: 2; fill: none; }
    #ff .mix { stroke: #C30B0A; stroke-width: 1.1; fill: none; opacity: .55; }
    #ff .zoom { stroke: #9A948A; stroke-width: 1.4; fill: none; stroke-dasharray: 6 4; }
    #ff .nin { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.6; }
    #ff .nh { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #ff .non { fill: #FFF3C4; stroke: #C29E08; stroke-width: 2.4; }
    #ff .nof { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 3 2; }
    #ff .nout { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ff .nout-on { fill: #E5F4D6; stroke: #73B222; stroke-width: 2.4; }
    #ff .pad { fill: #FFFFFF; }
    #ff .card.is-focus text { font-weight: 400; }
    #ff .card.is-focus .lbl-b { font-weight: 700; }
  </style>
  <defs>
    <marker id="ff-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ff-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="net" class="card">
<rect x="30" y="40" width="520" height="500" rx="12" fill="#FFFFFF" stroke="#D9D5CC" stroke-width="1.4"/>
<text x="46" y="64" class="ttl">«are» токенінің FFN-і жақыннан</text>
<path d="M160 446 L120.0 304" class="wire"/>
<path d="M160 446 L174.3 304" class="wire"/>
<path d="M160 446 L228.6 304" class="wire"/>
<path d="M160 446 L282.9 304" class="wire"/>
<path d="M160 446 L337.1 304" class="wire"/>
<path d="M160 446 L391.4 304" class="wire"/>
<path d="M160 446 L445.7 304" class="wire"/>
<path d="M160 446 L500.0 304" class="wire"/>
<path d="M260 446 L120.0 304" class="wire"/>
<path d="M260 446 L174.3 304" class="wire"/>
<path d="M260 446 L228.6 304" class="wire"/>
<path d="M260 446 L282.9 304" class="wire"/>
<path d="M260 446 L337.1 304" class="wire"/>
<path d="M260 446 L391.4 304" class="wire"/>
<path d="M260 446 L445.7 304" class="wire"/>
<path d="M260 446 L500.0 304" class="wire"/>
<path d="M360 446 L120.0 304" class="wire"/>
<path d="M360 446 L174.3 304" class="wire"/>
<path d="M360 446 L228.6 304" class="wire"/>
<path d="M360 446 L282.9 304" class="wire"/>
<path d="M360 446 L337.1 304" class="wire"/>
<path d="M360 446 L391.4 304" class="wire"/>
<path d="M360 446 L445.7 304" class="wire"/>
<path d="M360 446 L500.0 304" class="wire"/>
<path d="M460 446 L120.0 304" class="wire"/>
<path d="M460 446 L174.3 304" class="wire"/>
<path d="M460 446 L228.6 304" class="wire"/>
<path d="M460 446 L282.9 304" class="wire"/>
<path d="M460 446 L337.1 304" class="wire"/>
<path d="M460 446 L391.4 304" class="wire"/>
<path d="M460 446 L445.7 304" class="wire"/>
<path d="M460 446 L500.0 304" class="wire"/>
<path d="M120.0 276 L160 134" class="wire"/>
<path d="M120.0 276 L260 134" class="wire"/>
<path d="M120.0 276 L360 134" class="wire"/>
<path d="M120.0 276 L460 134" class="wire"/>
<path d="M174.3 276 L160 134" class="wire"/>
<path d="M174.3 276 L260 134" class="wire"/>
<path d="M174.3 276 L360 134" class="wire"/>
<path d="M174.3 276 L460 134" class="wire"/>
<path d="M228.6 276 L160 134" class="wire"/>
<path d="M228.6 276 L260 134" class="wire"/>
<path d="M228.6 276 L360 134" class="wire"/>
<path d="M228.6 276 L460 134" class="wire"/>
<path d="M282.9 276 L160 134" class="wire"/>
<path d="M282.9 276 L260 134" class="wire"/>
<path d="M282.9 276 L360 134" class="wire"/>
<path d="M282.9 276 L460 134" class="wire"/>
<path d="M337.1 276 L160 134" class="wire"/>
<path d="M337.1 276 L260 134" class="wire"/>
<path d="M337.1 276 L360 134" class="wire"/>
<path d="M337.1 276 L460 134" class="wire"/>
<path d="M391.4 276 L160 134" class="wire"/>
<path d="M391.4 276 L260 134" class="wire"/>
<path d="M391.4 276 L360 134" class="wire"/>
<path d="M391.4 276 L460 134" class="wire"/>
<path d="M445.7 276 L160 134" class="wire"/>
<path d="M445.7 276 L260 134" class="wire"/>
<path d="M445.7 276 L360 134" class="wire"/>
<path d="M445.7 276 L460 134" class="wire"/>
<path d="M500.0 276 L160 134" class="wire"/>
<path d="M500.0 276 L260 134" class="wire"/>
<path d="M500.0 276 L360 134" class="wire"/>
<path d="M500.0 276 L460 134" class="wire"/>
<circle cx="160" cy="460" r="14" class="nin"/>
<circle cx="260" cy="460" r="14" class="nin"/>
<circle cx="360" cy="460" r="14" class="nin"/>
<circle cx="460" cy="460" r="14" class="nin"/>
<circle cx="120.0" cy="290" r="14" class="nh"/><text x="120" y="294" class="idx" text-anchor="middle">1</text>
<circle cx="174.3" cy="290" r="14" class="nh"/><text x="174.3" y="294" class="idx" text-anchor="middle">2</text>
<circle cx="228.6" cy="290" r="14" class="nh"/><text x="228.6" y="294" class="idx" text-anchor="middle">3</text>
<circle cx="282.9" cy="290" r="14" class="nh"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<circle cx="337.1" cy="290" r="14" class="nh"/><text x="337.1" y="294" class="idx" text-anchor="middle">5</text>
<circle cx="391.4" cy="290" r="14" class="nh"/><text x="391.4" y="294" class="idx" text-anchor="middle">6</text>
<circle cx="445.7" cy="290" r="14" class="nh"/><text x="445.7" y="294" class="idx" text-anchor="middle">7</text>
<circle cx="500.0" cy="290" r="14" class="nh"/><text x="500" y="294" class="idx" text-anchor="middle">8</text>
<circle cx="160" cy="120" r="14" class="nout"/>
<circle cx="260" cy="120" r="14" class="nout"/>
<circle cx="360" cy="120" r="14" class="nout"/>
<circle cx="460" cy="120" r="14" class="nout"/>
<foreignObject x="44" y="445.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="y"></div></foreignObject><foreignObject x="44" y="275.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="h"></div></foreignObject><foreignObject x="44" y="105.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="F"></div></foreignObject>
<foreignObject x="490" y="445.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathbb{R}^4"></div></foreignObject><foreignObject x="522" y="275.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathbb{R}^8"></div></foreignObject><foreignObject x="490" y="105.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathbb{R}^4"></div></foreignObject>
<foreignObject x="40" y="362.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ b_1"></div></foreignObject><foreignObject x="40" y="192.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_2,\ b_2"></div></foreignObject>
<text x="290" y="566" class="cap" text-anchor="middle">түпнұсқада ені 512 → 2048 → 512 болатын сол үш қабат</text>
  </g>
  <g data-key="arch" data-only="1">
<rect x="0" y="0" width="960" height="580" fill="#FFFFFF"/>
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ff-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ff-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#C29E08" stroke-width="2"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#C29E08" stroke-width="2"/>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330" y="319" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330" y="284" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330" y="212" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330" y="248" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630" y="172" class="lbl-b" text-anchor="middle">Feed Forward</text>
  </g>
  <g data-key="layer" data-only="1" class="card">
<text x="606" y="40" class="ttl">энкодердің бір қабаты, үш токен</text>
<text x="670" y="74" class="lbl" text-anchor="middle">F[0]</text>
<path d="M670 140 V84" class="edge" marker-end="url(#ff-arw)"/>
<text x="765" y="74" class="lbl" text-anchor="middle">F[1]</text>
<path d="M765 140 V84" class="edge" marker-end="url(#ff-arw)"/>
<text x="860" y="74" class="lbl" text-anchor="middle">F[2]</text>
<path d="M860 140 V84" class="edge" marker-end="url(#ff-arw)"/>
<rect x="606" y="124" width="318" height="152" rx="14" fill="#F7F6F2" stroke="#D9D5CC" stroke-width="1.4"/>
<rect x="628" y="142" width="84" height="48" rx="6" class="by"/>
<text x="670" y="164" class="lbl-b" text-anchor="middle">FFN</text>
<foreignObject x="625.5" y="161.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ W_2"></div></foreignObject>
<path d="M670 240 V194" class="edge" marker-end="url(#ff-arw)"/>
<rect x="723" y="142" width="84" height="48" rx="6" class="by"/>
<text x="765" y="164" class="lbl-b" text-anchor="middle">FFN</text>
<foreignObject x="720.5" y="161.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ W_2"></div></foreignObject>
<path d="M765 240 V194" class="edge" marker-end="url(#ff-arw)"/>
<rect x="818" y="142" width="84" height="48" rx="6" class="by"/>
<text x="860" y="164" class="lbl-b" text-anchor="middle">FFN</text>
<foreignObject x="815.5" y="161.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ W_2"></div></foreignObject>
<path d="M860 240 V194" class="edge" marker-end="url(#ff-arw)"/>
<rect x="622" y="240" width="286" height="26" rx="5" class="br"/>
<text x="765" y="258" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<path d="M670 302 L765 270" class="mix"/>
<path d="M670 302 L860 270" class="mix"/>
<path d="M670 302 V272" class="edge" marker-end="url(#ff-arw)"/>
<text x="670" y="320" class="lbl" text-anchor="middle">You</text>
<path d="M765 302 L670 270" class="mix"/>
<path d="M765 302 L860 270" class="mix"/>
<path d="M765 302 V272" class="edge" marker-end="url(#ff-arw)"/>
<text x="765" y="320" class="lbl" text-anchor="middle">are</text>
<path d="M860 302 L670 270" class="mix"/>
<path d="M860 302 L765 270" class="mix"/>
<path d="M860 302 V272" class="edge" marker-end="url(#ff-arw)"/>
<text x="860" y="320" class="lbl" text-anchor="middle">welcome</text>
<text x="765" y="344" class="cap" text-anchor="middle">бағандарды зейін араластырады, FFN емес</text>
<foreignObject x="574.5" y="342.82" width="381" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>FFN-нің үш көшірмесінде де бірдей <span data-tex="W_1,\ b_1,\ W_2,\ b_2"></span></span></div></foreignObject>
  </g>
  <g data-key="zoom" data-only="1">
<path d="M550 40 L723 142" class="zoom"/><path d="M550 256 L723 190" class="zoom"/>
<rect x="720" y="139" width="90" height="54" rx="8" fill="none" stroke="#C29E08" stroke-width="3"/>
  </g>
  <g data-key="vin" data-only="1">
<text x="160" y="496" class="num" text-anchor="middle">−0.476</text>
<text x="260" y="496" class="num" text-anchor="middle">0.098</text>
<text x="360" y="496" class="num" text-anchor="middle">−1.170</text>
<text x="460" y="496" class="num" text-anchor="middle">1.547</text>
<text x="290" y="522" class="cap" text-anchor="middle">бірінші Add &amp; Norm-нан кейінгі «are» жолы</text>
  </g>
  <g data-key="n4" data-only="1">
<path d="M160 446 L282.9 304" class="wire-y"/>
<path d="M260 446 L282.9 304" class="wire-y"/>
<path d="M360 446 L282.9 304" class="wire-y"/>
<path d="M460 446 L282.9 304" class="wire-y"/>
<circle cx="282.9" cy="290" r="14" class="non"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<rect x="177.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="196.9" y="404.4" class="capy" text-anchor="middle">0.5</text>
<rect x="247.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="266.9" y="404.4" class="capy" text-anchor="middle">−0.5</text>
<rect x="317.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="336.9" y="404.4" class="capy" text-anchor="middle">−0.1</text>
<rect x="387.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="406.9" y="404.4" class="capy" text-anchor="middle">1.0</text>
<rect x="259.9" y="317" width="46" height="17" class="pad"/><text x="282.9" y="330" class="nums" text-anchor="middle" style="font-weight:700">0.904</text>
  </g>
  <g data-key="relu" data-only="1" class="card">
<circle cx="120.0" cy="290" r="14" class="nof"/><text x="120" y="294" class="idx" text-anchor="middle">1</text>
<circle cx="174.3" cy="290" r="14" class="non"/><text x="174.3" y="294" class="idx" text-anchor="middle">2</text>
<circle cx="228.6" cy="290" r="14" class="nof"/><text x="228.6" y="294" class="idx" text-anchor="middle">3</text>
<circle cx="282.9" cy="290" r="14" class="non"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<circle cx="337.1" cy="290" r="14" class="non"/><text x="337.1" y="294" class="idx" text-anchor="middle">5</text>
<circle cx="391.4" cy="290" r="14" class="nof"/><text x="391.4" y="294" class="idx" text-anchor="middle">6</text>
<circle cx="445.7" cy="290" r="14" class="nof"/><text x="445.7" y="294" class="idx" text-anchor="middle">7</text>
<circle cx="500.0" cy="290" r="14" class="non"/><text x="500" y="294" class="idx" text-anchor="middle">8</text>
<foreignObject x="44" y="243.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="z"></div></foreignObject>
<rect x="97" y="245" width="46" height="17" class="pad"/><text x="120" y="258" class="nums muted" text-anchor="middle">−1.031</text>
<rect x="151.3" y="245" width="46" height="17" class="pad"/><text x="174.3" y="258" class="nums" text-anchor="middle">0.230</text>
<rect x="205.6" y="245" width="46" height="17" class="pad"/><text x="228.6" y="258" class="nums muted" text-anchor="middle">−1.049</text>
<rect x="259.9" y="245" width="46" height="17" class="pad"/><text x="282.9" y="258" class="nums" text-anchor="middle">0.904</text>
<rect x="314.1" y="245" width="46" height="17" class="pad"/><text x="337.1" y="258" class="nums" text-anchor="middle">0.470</text>
<rect x="368.4" y="245" width="46" height="17" class="pad"/><text x="391.4" y="258" class="nums muted" text-anchor="middle">−1.295</text>
<rect x="422.7" y="245" width="46" height="17" class="pad"/><text x="445.7" y="258" class="nums muted" text-anchor="middle">−1.038</text>
<rect x="477" y="245" width="46" height="17" class="pad"/><text x="500" y="258" class="nums" text-anchor="middle">0.288</text>
  </g>
  <g data-key="hv" data-only="1" class="card">
<rect x="97" y="317" width="46" height="17" class="pad"/><text x="120" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="151.3" y="317" width="46" height="17" class="pad"/><text x="174.3" y="330" class="nums" text-anchor="middle">0.230</text>
<rect x="205.6" y="317" width="46" height="17" class="pad"/><text x="228.6" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="259.9" y="317" width="46" height="17" class="pad"/><text x="282.9" y="330" class="nums" text-anchor="middle">0.904</text>
<rect x="314.1" y="317" width="46" height="17" class="pad"/><text x="337.1" y="330" class="nums" text-anchor="middle">0.470</text>
<rect x="368.4" y="317" width="46" height="17" class="pad"/><text x="391.4" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="422.7" y="317" width="46" height="17" class="pad"/><text x="445.7" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="477" y="317" width="46" height="17" class="pad"/><text x="500" y="330" class="nums" text-anchor="middle">0.288</text>
  </g>
  <g data-key="w2" data-only="1">
<path d="M174.3 276 L160 134" class="wire-y"/>
<path d="M174.3 276 L260 134" class="wire-y"/>
<path d="M174.3 276 L360 134" class="wire-y"/>
<path d="M174.3 276 L460 134" class="wire-y"/>
<path d="M282.9 276 L160 134" class="wire-y"/>
<path d="M282.9 276 L260 134" class="wire-y"/>
<path d="M282.9 276 L360 134" class="wire-y"/>
<path d="M282.9 276 L460 134" class="wire-y"/>
<path d="M337.1 276 L160 134" class="wire-y"/>
<path d="M337.1 276 L260 134" class="wire-y"/>
<path d="M337.1 276 L360 134" class="wire-y"/>
<path d="M337.1 276 L460 134" class="wire-y"/>
<path d="M500.0 276 L160 134" class="wire-y"/>
<path d="M500.0 276 L260 134" class="wire-y"/>
<path d="M500.0 276 L360 134" class="wire-y"/>
<path d="M500.0 276 L460 134" class="wire-y"/>
<circle cx="120.0" cy="290" r="14" class="nof"/><text x="120" y="294" class="idx" text-anchor="middle">1</text>
<circle cx="174.3" cy="290" r="14" class="non"/><text x="174.3" y="294" class="idx" text-anchor="middle">2</text>
<circle cx="228.6" cy="290" r="14" class="nof"/><text x="228.6" y="294" class="idx" text-anchor="middle">3</text>
<circle cx="282.9" cy="290" r="14" class="non"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<circle cx="337.1" cy="290" r="14" class="non"/><text x="337.1" y="294" class="idx" text-anchor="middle">5</text>
<circle cx="391.4" cy="290" r="14" class="nof"/><text x="391.4" y="294" class="idx" text-anchor="middle">6</text>
<circle cx="445.7" cy="290" r="14" class="nof"/><text x="445.7" y="294" class="idx" text-anchor="middle">7</text>
<circle cx="500.0" cy="290" r="14" class="non"/><text x="500" y="294" class="idx" text-anchor="middle">8</text>
<circle cx="160" cy="120" r="14" class="nout-on"/>
<circle cx="260" cy="120" r="14" class="nout-on"/>
<circle cx="360" cy="120" r="14" class="nout-on"/>
<circle cx="460" cy="120" r="14" class="nout-on"/>
  </g>
  <g data-key="vout" data-only="1">
<text x="160" y="94" class="num" text-anchor="middle" style="font-weight:700">0.072</text>
<text x="260" y="94" class="num" text-anchor="middle" style="font-weight:700">0.116</text>
<text x="360" y="94" class="num" text-anchor="middle" style="font-weight:700">0.028</text>
<text x="460" y="94" class="num" text-anchor="middle" style="font-weight:700">0.168</text>
  </g>
  <g data-key="c1" data-only="1" class="card">
<text x="600" y="78" class="ttl">4-нейрон, «are» токені</text>
<foreignObject x="600" y="88.82" width="206" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="z_4 = y\cdot W_1[:, 4] + b_1[4]"></div></foreignObject>
<foreignObject x="593.5" y="126.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="i"></div></foreignObject><foreignObject x="655" y="126.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="y_i"></div></foreignObject><foreignObject x="725.5" y="126.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1[i, 4]"></div></foreignObject><foreignObject x="814.5" y="126.82" width="121" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="y_i\cdot W_1[i, 4]"></div></foreignObject>
<text x="612" y="176" class="cap" text-anchor="middle">1</text><text x="680" y="176" class="num" text-anchor="middle">−0.476</text><text x="770" y="176" class="num" text-anchor="middle">0.5</text><text x="875" y="176" class="num" text-anchor="middle">−0.238</text>
<text x="612" y="204" class="cap" text-anchor="middle">2</text><text x="680" y="204" class="num" text-anchor="middle">0.098</text><text x="770" y="204" class="num" text-anchor="middle">−0.5</text><text x="875" y="204" class="num" text-anchor="middle">−0.049</text>
<text x="612" y="232" class="cap" text-anchor="middle">3</text><text x="680" y="232" class="num" text-anchor="middle">−1.170</text><text x="770" y="232" class="num" text-anchor="middle">−0.1</text><text x="875" y="232" class="num" text-anchor="middle">0.117</text>
<text x="612" y="260" class="cap" text-anchor="middle">4</text><text x="680" y="260" class="num" text-anchor="middle">1.547</text><text x="770" y="260" class="num" text-anchor="middle">1.0</text><text x="875" y="260" class="num" text-anchor="middle">1.547</text>
<path d="M600 276 H930" class="line"/>
<text x="600" y="302" class="lbl">қосынды</text><text x="875" y="302" class="num" text-anchor="middle">1.377</text>
<foreignObject x="600" y="308.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="+\,b_1[4]"></div></foreignObject><text x="875" y="330" class="num" text-anchor="middle">−0.473</text>
<foreignObject x="600" y="342.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="z_4"></div></foreignObject><text x="875" y="362" class="num" text-anchor="middle" style="font-weight:700">0.904</text>
<foreignObject x="600" y="372.82" width="128" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="h_4 = \mathrm{ReLU}(z_4)"></div></foreignObject><text x="875" y="392" class="num" text-anchor="middle" style="font-weight:700">0.904</text>
<foreignObject x="600" y="412.82" width="325" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_1[:, 4]"></span> бағаны, нейрон үлгісі: кіріс оған</span></div></foreignObject>
<text x="600" y="450" class="cap">ұқсас болса, реакция үлкен</text>
<foreignObject x="600" y="456.82" width="264" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>ең көп беретіні <span data-tex="y_4"></span>: 1.547 × 1.0</span></div></foreignObject>
  </g>
  <g data-key="c2" data-only="1" class="card">
<foreignObject x="600" y="57.46" width="130" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\mathrm{ReLU} = \max(0, z)"></div></foreignObject>
<path d="M612 210 H800" class="edge" marker-end="url(#ff-arw)"/><path d="M705 222 V112" class="edge" marker-end="url(#ff-arw)"/>
<path d="M616 210 H705 L786 129" fill="none" stroke="#C29E08" stroke-width="2.6"/>
<foreignObject x="808" y="194.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="714" y="96.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="h"></div></foreignObject><text x="705" y="236" class="cap" text-anchor="middle">0</text>
<foreignObject x="820" y="136.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="z &lt; 0 \to 0"></div></foreignObject><foreignObject x="820" y="162.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="z &gt; 0 \to z"></div></foreignObject>
<text x="600" y="276" class="lbl-b">8-ден 4-і қосылды: № 2, 4, 5, 8</text>
<foreignObject x="600" y="284.1" width="281" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span>1-нейрон: <span data-tex="z_1 = -1.031 \to h_1 = 0"></span></span></div></foreignObject>
<text x="600" y="342" class="cap">өшкен нейрон шығысқа ештеңе жазбайды</text>
<text x="600" y="360" class="cap">және бұл токенде градиент алмайды</text>
<text x="600" y="392" class="cap">басқа токенде басқа нейрондар қосылады</text>
  </g>
  <g data-key="c3" data-only="1" class="card">
<foreignObject x="600" y="57.46" width="207" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="W_2"></span> жолдарының қосындысы</span></div></foreignObject>
<foreignObject x="600" y="86.82" width="212" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="F = \textstyle\sum_j h_j\,W_2[j,:] + b_2"></div></foreignObject>
<foreignObject x="695" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_1"></div></foreignObject>
<foreignObject x="755" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_2"></div></foreignObject>
<foreignObject x="815" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_3"></div></foreignObject>
<foreignObject x="875" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_4"></div></foreignObject>
<foreignObject x="600" y="148.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.230\cdot W_2[2]"></div></foreignObject><text x="720" y="168" class="num" text-anchor="middle">−0.207</text><text x="780" y="168" class="num" text-anchor="middle">−0.138</text><text x="840" y="168" class="num" text-anchor="middle">−0.046</text><text x="900" y="168" class="num" text-anchor="middle">0.069</text>
<foreignObject x="600" y="174.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.904\cdot W_2[4]"></div></foreignObject><text x="720" y="194" class="num" text-anchor="middle">0.904</text><text x="780" y="194" class="num" text-anchor="middle">0.452</text><text x="840" y="194" class="num" text-anchor="middle">0.000</text><text x="900" y="194" class="num" text-anchor="middle">−0.452</text>
<foreignObject x="600" y="200.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.470\cdot W_2[5]"></div></foreignObject><text x="720" y="220" class="num" text-anchor="middle">−0.141</text><text x="780" y="220" class="num" text-anchor="middle">−0.235</text><text x="840" y="220" class="num" text-anchor="middle">0.188</text><text x="900" y="220" class="num" text-anchor="middle">0.235</text>
<foreignObject x="600" y="226.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.288\cdot W_2[8]"></div></foreignObject><text x="720" y="246" class="num" text-anchor="middle">−0.288</text><text x="780" y="246" class="num" text-anchor="middle">−0.144</text><text x="840" y="246" class="num" text-anchor="middle">−0.288</text><text x="900" y="246" class="num" text-anchor="middle">0.288</text>
<foreignObject x="600" y="252.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="b_2"></div></foreignObject><text x="720" y="272" class="num" text-anchor="middle">−0.196</text><text x="780" y="272" class="num" text-anchor="middle">0.181</text><text x="840" y="272" class="num" text-anchor="middle">0.174</text><text x="900" y="272" class="num" text-anchor="middle">0.028</text>
<path d="M600 284 H930" class="line"/>
<foreignObject x="600" y="290.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="F"></div></foreignObject><text x="720" y="310" class="num" text-anchor="middle" style="font-weight:700">0.072</text><text x="780" y="310" class="num" text-anchor="middle" style="font-weight:700">0.116</text><text x="840" y="310" class="num" text-anchor="middle" style="font-weight:700">0.028</text><text x="900" y="310" class="num" text-anchor="middle" style="font-weight:700">0.168</text>
<foreignObject x="600" y="326.82" width="357" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>қосылған төрт нейрон: <span data-tex="W_2"></span>-нің төрт жолы;</span></div></foreignObject>
<text x="600" y="364" class="cap">1, 3, 6, 7-жолдар бұл жолы қатыспайды</text>
<text x="600" y="398" class="cap">үлестер бірін-бірі ішінара өшіреді: F деген y-ке</text>
<text x="600" y="416" class="cap">шағын түзету, негізін residual сақтайды</text>
  </g>
  <g data-key="c4" data-only="1" class="card">
<text x="600" y="404" class="ttl">қай жасырын нейрондар қосылды</text>
<text x="700" y="428" class="idx" text-anchor="middle">1</text>
<text x="722" y="428" class="idx" text-anchor="middle">2</text>
<text x="744" y="428" class="idx" text-anchor="middle">3</text>
<text x="766" y="428" class="idx" text-anchor="middle">4</text>
<text x="788" y="428" class="idx" text-anchor="middle">5</text>
<text x="810" y="428" class="idx" text-anchor="middle">6</text>
<text x="832" y="428" class="idx" text-anchor="middle">7</text>
<text x="854" y="428" class="idx" text-anchor="middle">8</text>
<text x="600" y="454" class="lbl">You</text>
<rect x="692" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="714" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="736" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="758" y="440" width="16" height="16" rx="2" class="non"/>
<rect x="780" y="440" width="16" height="16" rx="2" class="non"/>
<rect x="802" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="824" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="846" y="440" width="16" height="16" rx="2" class="off"/>
<text x="872" y="454" class="cap">8-ден 2</text>
<text x="600" y="480" class="lbl-b">are</text>
<rect x="692" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="714" y="466" width="16" height="16" rx="2" class="non"/>
<rect x="736" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="758" y="466" width="16" height="16" rx="2" class="non"/>
<rect x="780" y="466" width="16" height="16" rx="2" class="non"/>
<rect x="802" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="824" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="846" y="466" width="16" height="16" rx="2" class="non"/>
<text x="872" y="480" class="cap">8-ден 4</text>
<text x="600" y="506" class="lbl">welcome</text>
<rect x="692" y="492" width="16" height="16" rx="2" class="off"/>
<rect x="714" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="736" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="758" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="780" y="492" width="16" height="16" rx="2" class="off"/>
<rect x="802" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="824" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="846" y="492" width="16" height="16" rx="2" class="off"/>
<text x="872" y="506" class="cap">8-ден 5</text>
<text x="600" y="536" class="cap">4-нейрон бәрінде қосулы, 1-нейрон ешқайсысында;</text>
<text x="600" y="554" class="cap">8 тек are-де; 3, 6, 7 тек welcome-да</text>
  </g>
  <g data-key="c5" data-only="1" class="card">
<text x="600" y="404" class="ttl">түпнұсқа модельдегі өлшемдер</text>
<foreignObject x="600" y="412.82" width="271" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="d_{model} = 512 \to d_{ff} = 2048 \to 512"></div></foreignObject>
<text x="600" y="468" class="cap">attention</text><rect x="690" y="455" width="85" height="18" rx="3" class="br"/><text x="783" y="469" class="num">1.05 млн</text>
<text x="600" y="498" class="cap">FFN</text><rect x="690" y="485" width="170" height="18" rx="3" class="by"/><text x="868" y="499" class="num">2.10 млн</text>
<text x="600" y="532" class="cap">FFN: энкодер қабаты салмақтарының шамамен 2/3-і</text>
<text x="600" y="550" class="cap">ойыншық 4 → 8 → 4 желіде бар-жоғы 76 сан</text>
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
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Feed Forward әр қабатта бар</h4>
      <p>Екі блок та бөлектелген: энкодердің екінші ішкі қабаты және декодердің үшінші ішкі қабаты. Құрылысы бірдей, салмақтары әр қабатта бөлек. Кіріске Add &amp; Norm-нан кейінгі матрица келеді, шығыстың пішіні де сондай.</p>
    </div>
    <div class="step-panel" data-on="layer" data-focus="layer">
      <div class="step-kicker">2-қадам · позициялар бойынша</div>
      <h4>Әр токеннің үстінде желінің өз көшірмесі</h4>
      <p>Зейін барлық позицияны байланыстырады: қызыл сызықтар айқасып жатыр. Оның үстінде FFN-нің үш көшірмесі тұр, әр токенге бір-бірден, әрқайсысы тек өз бағанын көреді. Көшірмелер бірдей: <span class="math-inline" data-tex="W_1,\ b_1,\ W_2,\ b_2"></span> салмақтары ортақ.</p>
    </div>
    <div class="step-panel" data-on="layer zoom net vin" data-focus="net">
      <div class="step-kicker">3-қадам · ішіне үңілеміз</div>
      <h4>4 → 8 → 4: кеңейту және қысу</h4>
      <p>«are» үстіндегі көшірмені ашайық. Кірістің төрт координатасы сегіз жасырын нейронның бәрімен, ал олар төрт шығыстың бәрімен байланысқан. Бұл кәдімгі толық байланысқан қабаттар, түпнұсқада 512 → 2048 → 512.</p>
    </div>
    <div class="step-panel" data-on="net vin n4 c1" data-focus="n4 c1">
      <div class="step-kicker">4-қадам · бір нейрон</div>
      <h4>Нейрон кірісті өз үлгісімен салыстырады</h4>
      <p>4-нейрон <code>y</code> мен <span class="math-inline" data-tex="W_1[:, 4] = (0.5,\ -0.5,\ -0.1,\ 1.0)"></span> бағанының скаляр көбейтіндісін алып, ығысуды қосады: 1.377 − 0.473 = 0.904. Ол кірістің төртінші координатасына ең қатты әсерленеді.</p>
    </div>
    <div class="step-panel" data-on="net vin relu hv c2" data-focus="relu c2">
      <div class="step-kicker">5-қадам · ReLU</div>
      <h4>Теріс реакциялар нөлденеді</h4>
      <p>Сегіз нейронның бәрі өз <code>z</code> реакциясын есептейді, бірақ әрі қарай тек оңдары өтеді. «are» үшін сегіз нейронның төртеуі қосылды, қалғандарының шығысқа қосатын үлесі дәл нөл.</p>
    </div>
    <div class="step-panel" data-on="net vin hv w2 vout c3" data-focus="w2 c3">
      <div class="step-kicker">6-қадам · <span class="math-inline" data-tex="W_2"></span></div>
      <h4>Шығыс қосылған нейрондар жолдарының қосындысына тең</h4>
      <p>Әр қосылған нейрон шығысқа <span class="math-inline" data-tex="W_2"></span> матрицасындағы реакция күшіне көбейтілген өз жолын жазады. Төрт жол мен <span class="math-inline" data-tex="b_2"></span> бірге <code>F[1] = (0.072, 0.116, 0.028, 0.168)</code> береді, қайтадан төрт сан.</p>
    </div>
    <div class="step-panel" data-on="layer c4" data-focus="c4">
      <div class="step-kicker">7-қадам · басқа токендер</div>
      <h4>Бір желі, қосылған нейрондар әртүрлі</h4>
      <p>Сол салмақтар «You» мен «welcome» үшін нейрондардың басқа жиындарын қосады. 4-нейрон үшеуінде де қосулы: оның үлгісі төртінші координатаға сүйенеді, ал ол барлық жолда оң. Осылайша бір желі әр токенді әртүрлі өңдейді.</p>
    </div>
    <div class="step-panel" data-on="net layer c5" data-focus="c5">
      <div class="step-kicker">8-қадам · масштаб</div>
      <h4>Қабаттың ең ауыр блогы</h4>
      <p>Түпнұсқада <code>d_ff = 2048</code>, бұл <code>d_model</code>-ден төрт есе кең. 512 × 2048 өлшемді екі матрица қабатқа 2.10 млн салмақ береді, multi-head attention-нен екі есе көп. Энкодер қабатында бұл барлық салмақтың шамамен үштен екісі.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout-blue"><strong>Қазіргі модельдерде не өзгерді:</strong> «кеңейту, бейсызықтық қолдану, қысу» схемасы қалды, ортасындағы функция ғана өзгереді. BERT пен GPT ReLU-дың тегіс нұсқасы GELU-ды қолданады. LLaMA мен басқа көптеген модельдерде SwiGLU тұр: бірінші қабат екі проекцияға бөлінген, олардың бірі екіншісін вентиль сияқты элемент бойынша басқарады. Блоктың рөлі бұдан өзгермейді.</div>

<div class="callout"><strong>Негізгі ой:</strong> әр қабатта зейін ақпаратты позициялар арасында алмастырады, Feed Forward оны әр позицияның ішінде өңдейді, ал әр ішкі қабаттан кейінгі Add &amp; Norm ағынды бір енде және бір масштабта ұстайды. Соңғы қабаттың шығысы бастапқы тізбектің жадына айналады.</div>

<hr>

<h2 id="three-attentions">6-тарау. Attention-нің үш орны және Q, K, V көздері</h2>

<p>Классикалық encoder–decoder Transformer-де attention механизмі үш жерде қолданылады: энкодердің self-attention-і, декодердің masked self-attention-і және cross-attention. Формула біреу, тек query, key және value көздері әртүрлі.</p>

<p>Механизмнің өзін іздеу арқылы сипаттаған ыңғайлы. Әр позиция <code>Q</code> <strong>сұранысын</strong> жібереді: «маған қандай ақпарат керек». Әр позиция <code>K</code> <strong>кілтін</strong> қояды: «мен қандай ақпарат ұсынамын», және <code>V</code> <strong>мәнін</strong> қояды: алынатын мазмұнның өзі. Сұраныс пен кілттің скаляр көбейтіндісі сәйкестік бағасын береді, softmax бағаларды салмаққа айналдырады, ал салмақтар мәндерді бір векторға жинайды.</p>

<div class="math-display" data-tex="\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right) V"></div>

<p>Q, K және V кірістің үш сызықтық проекциясынан алынады, әрқайсысының өз үйретілетін матрицасы бар. Сондықтан бір жол сұраныс рөлінде және кілт рөлінде әртүрлі көріне алады.</p>

<div class="callout-blue"><strong><span class="math-inline" data-tex="\sqrt{d_k}"></span> қайдан шығады:</strong> ұзындығы <code>d_k</code> болатын екі кездейсоқ вектордың скаляр көбейтіндісінің шашырауы <code>d_k</code> шамасында. Вектор неғұрлым ұзын болса, бағалардың модулі соғұрлым үлкен, ал softmax үлкен сандарда азғындайды: бір салмақ дерлік 1, қалғандары дерлік 0, градиент іс жүзінде жоғалады. <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлу бастың еніне қарамастан бағаларды қолайлы аралыққа қайтарады.</div>

<h3 id="sdpa">Scaled Dot-Product Attention қадамдап</h3>

<p>Үш блокты салыстырмас бұрын есептеудің өзін талдайық: ол әр блоктың әр басы үшін бірдей. Формуланы бес операция тізбегі ретінде оқыған ыңғайлы: <strong>MatMul</strong> <span class="math-inline" data-tex="QK^\top"></span> → <strong>Scale</strong>, яғни <span class="math-inline" data-tex="1/\sqrt{d_k}"></span> көбейткіші → <strong>Mask</strong> (міндетті емес) → жолдар бойынша <strong>SoftMax</strong> → <code>V</code>-мен <strong>MatMul</strong>. Бәрінен оңайы тензордың <code>(B, h, L, d_k)</code> пішінін қадағалау: мысалда ол <code>(2, 2, 3, 4)</code>, яғни екі сөйлем, екі бас, үш токен, әр басқа төрт координата. Алғашқы екі ось жай ғана көшіріледі, бүкіл жұмыс соңғы екеуінде жүреді.</p>

<div class="callout-blue"><strong>Механизмнің өзі туралы толығырақ:</strong> сұраныс, кілт және мән идеясы қайдан шыққаны және self-attention трансформерге байланыссыз қалай құрылғаны бөлек <a href="article.html?slug=self-attention">Self-attention</a> мақаласында айтылған. Мұнда схеманы оқуға керегі ғана берілген.</div>

<div class="stage" id="stageSd" tabindex="0">
  <div class="stage-figure">
<svg id="sd" viewBox="0 0 960 570" role="img" aria-label="Scaled Dot-Product Attention: трансформер схемасы, содан кейін пішіндерімен бірге MatMul, Scale, Mask, SoftMax, MatMul операциялары">
  <style>
    #sd { font-family: Helvetica, Arial, sans-serif; }
    #sd text { fill: #111111; }
    #sd .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #sd .offt { fill: #A29C92; font-size: 14px; }
    #sd .offs { fill: #A29C92; font-size: 12px; }
    #sd .is-focus .offt, #sd .is-focus .offs { font-weight: 400; }
    #sd .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #sd .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #sd .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #sd .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #sd .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #sd .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #sd .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #sd .lbl { font-size: 15px; }
    #sd .lbl-b { font-size: 15px; font-weight: 700; }
    #sd .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #sd .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #sd .cap { font-size: 13px; fill: #5E5850; }
    #sd .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #sd .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #sd .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #sd .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #sd .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #sd .band-y { fill: #FFF3C4; }
    #sd .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="sd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="sd-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="sd-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="sd-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#sd-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#sd-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="qkv" data-only="1"><foreignObject x="74.5" y="513.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><foreignObject x="154.5" y="513.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><foreignObject x="264.5" y="513.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><path d="M95 512 V484" class="edge" marker-end="url(#sd-arw)"/><path d="M175 512 V484" class="edge" marker-end="url(#sd-arw)"/><path d="M285 512 V196" stroke="#111" stroke-width="2" fill="none" marker-end="url(#sd-arw)"/><text x="40" y="556" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text><text x="142" y="556" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text><text x="252" y="556" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text></g>
  <g data-key="mm1" data-only="1"><rect x="50" y="440" width="170" height="42" rx="8" fill="#D6D0EA" stroke="#111" stroke-width="2"/><text x="135.0" y="467.0" class="lbl-b" text-anchor="middle" style="font-size:17px">MatMul</text><text x="158" y="426" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a1" data-only="1"><path d="M135 440 V410" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="sc" data-only="1"><rect x="70" y="370" width="130" height="38" rx="8" fill="#FFF3B0" stroke="#111" stroke-width="2"/><text x="135.0" y="395.0" class="lbl-b" text-anchor="middle" style="font-size:17px">Scale</text><text x="158" y="356" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a2" data-only="1"><path d="M135 370 V342" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="mk" data-only="1"><rect x="50" y="300" width="170" height="40" rx="8" fill="#F8C9DD" stroke="#111" stroke-width="2"/><text x="135.0" y="326.0" class="lbl-b" text-anchor="middle" style="font-size:17px">Mask (opt.)</text><text x="158" y="286" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a3" data-only="1"><path d="M135 300 V270" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="sm" data-only="1"><rect x="60" y="228" width="150" height="40" rx="8" fill="#CDE8D0" stroke="#111" stroke-width="2"/><text x="135.0" y="254.0" class="lbl-b" text-anchor="middle" style="font-size:17px">SoftMax</text><text x="158" y="214" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a4" data-only="1"><path d="M135 228 V200" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="mm2" data-only="1"><rect x="50" y="150" width="270" height="44" rx="8" fill="#D6D0EA" stroke="#111" stroke-width="2"/><text x="185.0" y="178.0" class="lbl-b" text-anchor="middle" style="font-size:17px">MatMul</text><text x="158" y="0" class="cap" style="fill:#245A98;font-weight:700"></text></g>
  <g data-key="a5" data-only="1"><path d="M185 150 V110" class="edge" marker-end="url(#sd-arw)"/><text x="196" y="126" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text></g>
  <g data-key="r0" data-only="1"><rect x="24" y="506" width="302" height="62" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r1" data-only="1"><rect x="44" y="434" width="182" height="54" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r2" data-only="1"><rect x="64" y="364" width="142" height="50" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r3" data-only="1"><rect x="44" y="294" width="182" height="52" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r4" data-only="1"><rect x="54" y="222" width="162" height="52" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r5" data-only="1"><rect x="44" y="144" width="282" height="56" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="n0" data-only="1"><foreignObject x="400" y="48.1" width="251" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="(B, h, L, d_k) = (2, 2, 3, 4)"></div></foreignObject><text x="400" y="92" class="cap">2 сөйлем · 2 бас · 3 токен · әр басқа 4 координата</text><text x="400" y="110" class="cap">төменде бір қима: 0-сөйлем, 0-бас</text><foreignObject x="420" y="178.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><text x="498" y="160.0" class="cap" text-anchor="end">You</text><rect x="510" y="140" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="160.0" class="num" text-anchor="middle">0.236</text><rect x="580" y="140" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="160.0" class="num" text-anchor="middle">0.551</text><rect x="650" y="140" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="160.0" class="num" text-anchor="middle">0.576</text><rect x="720" y="140" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="160.0" class="num" text-anchor="middle">0.682</text><text x="498" y="196.0" class="cap" text-anchor="end">are</text><rect x="510" y="176" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="196.0" class="num" text-anchor="middle">0.637</text><rect x="580" y="176" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="196.0" class="num" text-anchor="middle">0.756</text><rect x="650" y="176" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="196.0" class="num" text-anchor="middle">0.237</text><rect x="720" y="176" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="196.0" class="num" text-anchor="middle">1.238</text><text x="498" y="232.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="212" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="232.0" class="num" text-anchor="middle">1.473</text><rect x="580" y="212" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="232.0" class="num" text-anchor="middle">−0.350</text><rect x="650" y="212" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="232.0" class="num" text-anchor="middle">0.094</text><rect x="720" y="212" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="232.0" class="num" text-anchor="middle">1.118</text><foreignObject x="420" y="300.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><text x="498" y="282.0" class="cap" text-anchor="end">You</text><rect x="510" y="262" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="282.0" class="num" text-anchor="middle">0.262</text><rect x="580" y="262" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="282.0" class="num" text-anchor="middle">0.472</text><rect x="650" y="262" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="282.0" class="num" text-anchor="middle">0.572</text><rect x="720" y="262" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="282.0" class="num" text-anchor="middle">0.861</text><text x="498" y="318.0" class="cap" text-anchor="end">are</text><rect x="510" y="298" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="318.0" class="num" text-anchor="middle">0.454</text><rect x="580" y="298" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="318.0" class="num" text-anchor="middle">0.910</text><rect x="650" y="298" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="318.0" class="num" text-anchor="middle">0.241</text><rect x="720" y="298" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="318.0" class="num" text-anchor="middle">1.376</text><text x="498" y="354.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="334" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="354.0" class="num" text-anchor="middle">1.248</text><rect x="580" y="334" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="354.0" class="num" text-anchor="middle">0.086</text><rect x="650" y="334" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="354.0" class="num" text-anchor="middle">−0.316</text><rect x="720" y="334" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="354.0" class="num" text-anchor="middle">0.959</text><foreignObject x="420" y="422.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><text x="498" y="404.0" class="cap" text-anchor="end">You</text><rect x="510" y="384" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="404.0" class="num" text-anchor="middle">0.299</text><rect x="580" y="384" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="404.0" class="num" text-anchor="middle">0.508</text><rect x="650" y="384" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="404.0" class="num" text-anchor="middle">0.508</text><rect x="720" y="384" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="404.0" class="num" text-anchor="middle">0.766</text><text x="498" y="440.0" class="cap" text-anchor="end">are</text><rect x="510" y="420" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="440.0" class="num" text-anchor="middle">0.643</text><rect x="580" y="420" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="440.0" class="num" text-anchor="middle">0.730</text><rect x="650" y="420" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="440.0" class="num" text-anchor="middle">0.304</text><rect x="720" y="420" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="440.0" class="num" text-anchor="middle">1.247</text><text x="498" y="476.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="456" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="476.0" class="num" text-anchor="middle">1.127</text><rect x="580" y="456" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="476.0" class="num" text-anchor="middle">−0.219</text><rect x="650" y="456" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="476.0" class="num" text-anchor="middle">0.193</text><rect x="720" y="456" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="476.0" class="num" text-anchor="middle">1.021</text></g>
  <g data-key="n1" data-only="1"><foreignObject x="400" y="58.1" width="94" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="S = QK^\top"></div></foreignObject><text x="400" y="104" class="cap">(2,2,3,4) × (2,2,4,3) → (2,2,3,3): әр «сұраныс → кілт» жұбы</text><text x="550.0" y="162" class="cap" text-anchor="middle">You</text><text x="636.0" y="162" class="cap" text-anchor="middle">are</text><text x="722.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="190.0" class="num" text-anchor="middle">1.239</text><rect x="596" y="170" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="190.0" class="num" text-anchor="middle">1.685</text><rect x="682" y="170" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="190.0" class="num" text-anchor="middle">0.814</text><rect x="506" y="202" width="260" height="38" rx="6" class="band-y"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="226.0" class="num" text-anchor="middle">1.725</text><rect x="596" y="206" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="226.0" class="num" text-anchor="middle">2.736</text><rect x="682" y="206" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="226.0" class="num" text-anchor="middle">1.972</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="262.0" class="num" text-anchor="middle">1.237</text><rect x="596" y="242" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="262.0" class="num" text-anchor="middle">1.911</text><rect x="682" y="242" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="262.0" class="num" text-anchor="middle">2.851</text><foreignObject x="400" y="310.82" width="506" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="S[\text{are}, \text{are}] = q_{\text{are}}\cdot k_{\text{are}} = 2.736"></span>: жолдағы ең жоғары баға</span></div></foreignObject></g>
  <g data-key="n2" data-only="1"><foreignObject x="400" y="58.1" width="191" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="S/\sqrt{d_k} = S/\sqrt4 = S/2"></div></foreignObject><foreignObject x="400" y="84.82" width="407" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>пішін өзгермейді; бөлмесе, бағалар <span data-tex="d_k"></span> өскен сайын өсіп,</span></div></foreignObject><text x="400" y="122" class="cap">softmax one-hot-қа айналып кетер еді</text><text x="550.0" y="162" class="cap" text-anchor="middle">You</text><text x="636.0" y="162" class="cap" text-anchor="middle">are</text><text x="722.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="190.0" class="num" text-anchor="middle">0.619</text><rect x="596" y="170" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="190.0" class="num" text-anchor="middle">0.843</text><rect x="682" y="170" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="190.0" class="num" text-anchor="middle">0.407</text><rect x="506" y="202" width="260" height="38" rx="6" class="band-y"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="226.0" class="num" text-anchor="middle">0.862</text><rect x="596" y="206" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="226.0" class="num" text-anchor="middle">1.368</text><rect x="682" y="206" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="226.0" class="num" text-anchor="middle">0.986</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="262.0" class="num" text-anchor="middle">0.619</text><rect x="596" y="242" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="262.0" class="num" text-anchor="middle">0.956</text><rect x="682" y="242" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="262.0" class="num" text-anchor="middle">1.425</text></g>
  <g data-key="n3" data-only="1"><text x="400" y="80" class="lbl-b">+ M: 0 немесе −∞</text><text x="490" y="140" class="ttl">энкодер: M = 0</text><text x="518.0" y="162" class="cap" text-anchor="middle">You</text><text x="580.0" y="162" class="cap" text-anchor="middle">are</text><text x="642.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="478" y="190.0" class="cap" text-anchor="end">You</text><rect x="490" y="170" width="56" height="30" rx="4" class="cell" /><text x="518.0" y="190.0" class="num" text-anchor="middle">0</text><rect x="552" y="170" width="56" height="30" rx="4" class="cell" /><text x="580.0" y="190.0" class="num" text-anchor="middle">0</text><rect x="614" y="170" width="56" height="30" rx="4" class="cell" /><text x="642.0" y="190.0" class="num" text-anchor="middle">0</text><text x="478" y="226.0" class="cap" text-anchor="end">are</text><rect x="490" y="206" width="56" height="30" rx="4" class="cell" /><text x="518.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="552" y="206" width="56" height="30" rx="4" class="cell" /><text x="580.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="614" y="206" width="56" height="30" rx="4" class="cell" /><text x="642.0" y="226.0" class="num" text-anchor="middle">0</text><text x="478" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="490" y="242" width="56" height="30" rx="4" class="cell" /><text x="518.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="552" y="242" width="56" height="30" rx="4" class="cell" /><text x="580.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="614" y="242" width="56" height="30" rx="4" class="cell" /><text x="642.0" y="262.0" class="num" text-anchor="middle">0</text><text x="720" y="140" class="ttl">декодер: себептік</text><text x="748.0" y="162" class="cap" text-anchor="middle">1</text><text x="810.0" y="162" class="cap" text-anchor="middle">2</text><text x="872.0" y="162" class="cap" text-anchor="middle">3</text><rect x="720" y="170" width="56" height="30" rx="4" class="cell" /><text x="748.0" y="190.0" class="num" text-anchor="middle">0</text><rect x="782" y="170" width="56" height="30" rx="4" class="cell" style="fill:#FDECEC"/><text x="810.0" y="190.0" class="num" text-anchor="middle">−∞</text><rect x="844" y="170" width="56" height="30" rx="4" class="cell" style="fill:#FDECEC"/><text x="872.0" y="190.0" class="num" text-anchor="middle">−∞</text><rect x="720" y="206" width="56" height="30" rx="4" class="cell" /><text x="748.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="782" y="206" width="56" height="30" rx="4" class="cell" /><text x="810.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="844" y="206" width="56" height="30" rx="4" class="cell" style="fill:#FDECEC"/><text x="872.0" y="226.0" class="num" text-anchor="middle">−∞</text><rect x="720" y="242" width="56" height="30" rx="4" class="cell" /><text x="748.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="782" y="242" width="56" height="30" rx="4" class="cell" /><text x="810.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="844" y="242" width="56" height="30" rx="4" class="cell" /><text x="872.0" y="262.0" class="num" text-anchor="middle">0</text><text x="400" y="330" class="cap">маска optional: біздің сөйлемде PAD жоқ, энкодерге жабатын ештеңе жоқ;</text><text x="400" y="348" class="cap">декодерде −∞ диагональдан жоғары тұрады, толығырақ 8-тарауда</text></g>
  <g data-key="n4" data-only="1"><foreignObject x="400" y="58.1" width="312" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="zoom:0.949;font-size:15px;color:#111111;font-weight:700"><span><span data-tex="A = \mathrm{softmax}(S/\sqrt{d_k} + M)"></span>, жолдар бойынша</span></div></foreignObject><text x="550.0" y="162" class="cap" text-anchor="middle">You</text><text x="636.0" y="162" class="cap" text-anchor="middle">are</text><text x="722.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.34"/><text x="550.0" y="190.0" class="num" text-anchor="middle">32.7%</text><rect x="596" y="170" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.41"/><text x="636.0" y="190.0" class="num" text-anchor="middle">40.9%</text><rect x="682" y="170" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.29"/><text x="722.0" y="190.0" class="num" text-anchor="middle">26.4%</text><rect x="506" y="202" width="260" height="38" rx="6" class="band-y"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.29"/><text x="550.0" y="226.0" class="num" text-anchor="middle">26.4%</text><rect x="596" y="206" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.43"/><text x="636.0" y="226.0" class="num" text-anchor="middle">43.8%</text><rect x="682" y="206" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.32"/><text x="722.0" y="226.0" class="num" text-anchor="middle">29.9%</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.25"/><text x="550.0" y="262.0" class="num" text-anchor="middle">21.5%</text><rect x="596" y="242" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.32"/><text x="636.0" y="262.0" class="num" text-anchor="middle">30.2%</text><rect x="682" y="242" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.47"/><text x="722.0" y="262.0" class="num" text-anchor="middle">48.3%</text><text x="400" y="330" class="cap">әр жол үлестірім береді: қосындысы 1 болатын теріс емес салмақтар</text></g>
  <g data-key="n5" data-only="1"><text x="400" y="80" class="lbl-b">Output = A · V</text><text x="400" y="104" class="cap">(2,2,3,3) × (2,2,3,4) → (2,2,3,4): пішін қайтадан Q-дікіндей</text><text x="542.0" y="162" class="cap" text-anchor="middle">x1</text><text x="612.0" y="162" class="cap" text-anchor="middle">x2</text><text x="682.0" y="162" class="cap" text-anchor="middle">x3</text><text x="752.0" y="162" class="cap" text-anchor="middle">x4</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="190.0" class="num" text-anchor="middle">0.659</text><rect x="580" y="170" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="190.0" class="num" text-anchor="middle">0.406</text><rect x="650" y="170" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="190.0" class="num" text-anchor="middle">0.341</text><rect x="720" y="170" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="190.0" class="num" text-anchor="middle">1.030</text><rect x="506" y="202" width="282" height="38" rx="6" class="band-g"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="226.0" class="num" text-anchor="middle">0.697</text><rect x="580" y="206" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="226.0" class="num" text-anchor="middle">0.388</text><rect x="650" y="206" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="226.0" class="num" text-anchor="middle">0.324</text><rect x="720" y="206" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="226.0" class="num" text-anchor="middle">1.053</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="262.0" class="num" text-anchor="middle">0.803</text><rect x="580" y="242" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="262.0" class="num" text-anchor="middle">0.224</text><rect x="650" y="242" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="262.0" class="num" text-anchor="middle">0.294</text><rect x="720" y="242" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="262.0" class="num" text-anchor="middle">1.034</text><text x="400" y="310" class="cap">are = 26.4% · V[You] + 43.8% · V[are] + 29.9% · V[welcome]</text><foreignObject x="400" y="310.82" width="414" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>әрі қарай бастар жалғанып, <span data-tex="W^O"></span> арқылы өтеді, бұл 7-тарау</span></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Бұл есептеу әр қызыл блоктың ішінде</h4>
      <p>Зейіннің үш блогы да, олардың әр басы да бір нәрсені есептейді: scaled dot-product attention. Тензор пішінін қадағалап, оны операциялар бойынша талдайық.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r0 n0" data-focus="n0">
      <div class="step-kicker">2-қадам · кірістер</div>
      <h4>Q, K және V пішіндері бірдей</h4>
      <p>Төрт ось: B батчы, h бастары, L ұзындығы және бастың <span class="math-inline" data-tex="d_k"></span> ені. Төмендегі операциялардың бәрі соңғы екі ось бойынша, әр сөйлем мен әр бас үшін бөлек жүреді.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r1 n1" data-focus="n1">
      <div class="step-kicker">3-қадам · MatMul</div>
      <h4>Әр сұраныс әр кілтпен салыстырылады</h4>
      <p><span class="math-inline" data-tex="QK^\top"></span> көбейтіндісі L × L матрицасын береді: жол сұранысқа, баған кілтке сәйкес келеді. Соңғы <span class="math-inline" data-tex="d_k"></span> осін скаляр көбейтінді «жеп қояды».</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r2 n2" data-focus="n2">
      <div class="step-kicker">4-қадам · Scale</div>
      <h4><span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлеміз</h4>
      <p>Скаляр көбейтіндінің шашырауы вектор енімен бірге өседі. <span class="math-inline" data-tex="\sqrt{d_k}"></span> мәніне бөлу бағаларды softmax нұсқаларды әлі ажырата алатын және градиент беретін аралықта ұстайды.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r3 n3" data-focus="n3">
      <div class="step-kicker">5-қадам · Mask (opt.)</div>
      <h4>Тыйым салынған жұптарға минус шексіздік</h4>
      <p>Маска softmax-қа дейін қосылады. Энкодерде ол тек PAD-ты, декодерде болашақ позицияларды да жабады.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r4 n4" data-focus="n4">
      <div class="step-kicker">6-қадам · SoftMax</div>
      <h4>Бағалар салмаққа айналады</h4>
      <p>Әр жолға softmax: «are» салмақтың 43.8%-ын өзіне, қалғанын көршілеріне береді. (2,2,3,3) пішіні өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r5 n5" data-focus="n5">
      <div class="step-kicker">7-қадам · V-мен MatMul</div>
      <h4>Салмақтар мәндерді жинайды</h4>
      <p>Нәтиженің әр жолы V жолдарының салмақталған қосындысына тең. Кілттердің L осі жойылып, <span class="math-inline" data-tex="d_k"></span> қайтады: шығыс (2,2,3,4).</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<p>Әрі қарай үш блоктың бүкіл айырмашылығы екі сұраққа келіп тіреледі: <code>Q</code> қайдан алынды және <code>K</code> мен <code>V</code> қайдан алынды.</p>

<table class="shape-table">
  <tr><th>Блок</th><th>Q қайдан алынады</th><th>K мен V қайдан алынады</th><th>Не жабық</th></tr>
  <tr><td>Энкодердің self-attention-і</td><td>кіріс тізбектен</td><td>сол кіріс тізбектен</td><td>тек <code>PAD</code></td></tr>
  <tr><td>Декодердің masked self-attention-і</td><td>декодер күйінен</td><td>декодердің сол күйінен</td><td><code>PAD</code> және барлық болашақ позициялар</td></tr>
  <tr><td>Cross-attention</td><td>декодер күйінен</td><td><code>H<sup>N</sup></code> энкодер жадынан</td><td>түпнұсқаның <code>PAD</code> токені</td></tr>
</table>

<p>Cross-attention матрицасы асимметриялы: жолдары аударма позицияларымен, бағандары түпнұсқа позицияларымен нөмірленеді. Ол тікбұрышты, <code>T × L</code>, және тілдер арасындағы сөздерді «туралау» туралы түсінікке бәрінен жақын.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · masked self-attention, «Қош» позициясы</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Маскаға дейінгі және кейінгі бағалар</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="QK^\top/\sqrt{d}"></span></div>
      <div class="math-display worked-trace-math" data-tex="(0.860,\;1.338,\;-\infty)"></div>
      <div class="worked-trace-note">болашақтағы «келдіңіз» кілті softmax-қа дейін маскамен жабылған</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">softmax</div>
      <div class="math-display worked-trace-math" data-tex="(0.383,\;0.617,\;0.000)"></div>
      <div class="worked-trace-note">болашақтың салмағы дәл нөл, қалған екеуінің қосындысы 1</div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> маска болмаса, болашақ кілт 0.782 бағасын және 26.1% деген елеулі салмақ алар еді. Ол байланыс әлсіз болғандықтан емес, ереже алға қарауға тыйым салғандықтан алынып тасталды. Маска softmax-қа дейін және мәнге емес, позицияға қарап жұмыс істейді.</p>
</div>

<p>Үш блокты да қадамдап көрейік: кірістер қайдан алынады және сұранысқа қай кілттер ашық.</p>

<div class="stage" id="stageAt" tabindex="0">
  <div class="stage-figure">
<svg id="at" viewBox="0 0 960 560" role="img" aria-label="Attention-нің үш орны: трансформер схемасы, содан кейін Q, K, V көздері және салмақтар">
  <style>
    #at { font-family: Helvetica, Arial, sans-serif; }
    #at text { fill: #111111; }
    #at .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #at .offt { fill: #A29C92; font-size: 14px; }
    #at .offs { fill: #A29C92; font-size: 12px; }
    #at .is-focus .offt, #at .is-focus .offs { font-weight: 400; }
    #at .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #at .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #at .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #at .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #at .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #at .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #at .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #at .lbl { font-size: 15px; }
    #at .lbl-b { font-size: 15px; font-weight: 700; }
    #at .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #at .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #at .cap { font-size: 13px; fill: #5E5850; }
    #at .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #at .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #at .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #at .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #at .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #at .band-y { fill: #FFF3C4; }
    #at .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="at-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="at-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="at-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="at-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#at-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#at-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#at-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="fx" data-only="1"><foreignObject x="274.5" y="35.38" width="411" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="\mathrm{Attention}(Q, K, V) = \mathrm{softmax}(QK^\top/\sqrt{d_k})\,V"></div></foreignObject></g>
  <g data-key="enc" data-only="1"><rect x="300" y="150" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="156.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><rect x="300" y="230" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="236.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><rect x="300" y="310" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="316.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><rect x="40" y="150" width="190" height="204" rx="8" class="bx"/><text x="135" y="250.0" class="lbl-b" text-anchor="middle">Xₑ</text><text x="135" y="270.0" class="cap" text-anchor="middle">энкодер кірісі</text><path d="M230 172 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="166" class="cap" text-anchor="middle">WQ</text><path d="M230 252 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="246" class="cap" text-anchor="middle">WK</text><path d="M230 332 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="326" class="cap" text-anchor="middle">WV</text><text x="600" y="112" class="ttl">салмақтар: жол = сұраныс, баған = кілт</text><text x="643.0" y="140" class="cap" text-anchor="middle">You</text><text x="735.0" y="140" class="cap" text-anchor="middle">are</text><text x="827.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="586" y="181" class="lbl" text-anchor="end">You</text><rect x="600" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.34" stroke="#E4E1D7"/><text x="643.0" y="182" class="num" text-anchor="middle" style="fill:#111">32.7%</text><rect x="692" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.41" stroke="#E4E1D7"/><text x="735.0" y="182" class="num" text-anchor="middle" style="fill:#111">40.9%</text><rect x="784" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.29" stroke="#E4E1D7"/><text x="827.0" y="182" class="num" text-anchor="middle" style="fill:#111">26.4%</text><rect x="596" y="204" width="278" height="60" rx="6" class="band-y"/><text x="586" y="239" class="lbl" text-anchor="end">are</text><rect x="600" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.29" stroke="#E4E1D7"/><text x="643.0" y="240" class="num" text-anchor="middle" style="fill:#111">26.4%</text><rect x="692" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.43" stroke="#E4E1D7"/><text x="735.0" y="240" class="num" text-anchor="middle" style="fill:#111">43.8%</text><rect x="784" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="827.0" y="240" class="num" text-anchor="middle" style="fill:#111">29.9%</text><text x="586" y="297" class="lbl" text-anchor="end">welcome</text><rect x="600" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.25" stroke="#E4E1D7"/><text x="643.0" y="298" class="num" text-anchor="middle" style="fill:#111">21.5%</text><rect x="692" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="735.0" y="298" class="num" text-anchor="middle" style="fill:#111">30.2%</text><rect x="784" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.47" stroke="#E4E1D7"/><text x="827.0" y="298" class="num" text-anchor="middle" style="fill:#111">48.3%</text><text x="40" y="410" class="lbl">«are» шығысы: (0.697, 0.388, 0.324, 1.053)</text></g>
  <g data-key="dec" data-only="1"><rect x="300" y="150" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="156.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><rect x="300" y="230" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="236.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><rect x="300" y="310" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="316.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><rect x="40" y="150" width="190" height="204" rx="8" class="bx"/><text x="135" y="250.0" class="lbl-b" text-anchor="middle">Xᵈ</text><text x="135" y="270.0" class="cap" text-anchor="middle">декодер кірісі</text><path d="M230 172 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="166" class="cap" text-anchor="middle">WQ</text><path d="M230 252 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="246" class="cap" text-anchor="middle">WK</text><path d="M230 332 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="326" class="cap" text-anchor="middle">WV</text><text x="600" y="112" class="ttl">салмақтар: жол = сұраныс, баған = кілт</text><text x="643.0" y="140" class="cap" text-anchor="middle">&lt;START&gt;</text><text x="735.0" y="140" class="cap" text-anchor="middle">Қош</text><text x="827.0" y="140" class="cap" text-anchor="middle">келдіңіз</text><text x="586" y="181" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="600" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.88" stroke="#E4E1D7"/><text x="643.0" y="182" class="num" text-anchor="middle" style="fill:#fff">100.0%</text><rect x="692" y="150" width="86" height="52" rx="4" class="chip-sp"/><text x="735.0" y="182" class="lbl" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="784" y="150" width="86" height="52" rx="4" class="chip-sp"/><text x="827.0" y="182" class="lbl" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="596" y="204" width="278" height="60" rx="6" class="band-y"/><text x="586" y="239" class="lbl" text-anchor="end">Қош</text><rect x="600" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.39" stroke="#E4E1D7"/><text x="643.0" y="240" class="num" text-anchor="middle" style="fill:#111">38.3%</text><rect x="692" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.57" stroke="#E4E1D7"/><text x="735.0" y="240" class="num" text-anchor="middle" style="fill:#fff">61.7%</text><rect x="784" y="208" width="86" height="52" rx="4" class="chip-sp"/><text x="827.0" y="240" class="lbl" style="fill:#C30B0A" text-anchor="middle">×</text><text x="586" y="297" class="lbl" text-anchor="end">келдіңіз</text><rect x="600" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.35" stroke="#E4E1D7"/><text x="643.0" y="298" class="num" text-anchor="middle" style="fill:#111">33.9%</text><rect x="692" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.38" stroke="#E4E1D7"/><text x="735.0" y="298" class="num" text-anchor="middle" style="fill:#111">37.7%</text><rect x="784" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="827.0" y="298" class="num" text-anchor="middle" style="fill:#111">28.5%</text><text x="40" y="410" class="lbl">«Қош»: 0.860 және 1.338 → 38.3% және 61.7%; болашақ = −∞ → 0</text></g>
  <g data-key="cross" data-only="1"><rect x="300" y="150" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="156.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><rect x="300" y="230" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="236.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><rect x="300" y="310" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="316.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><rect x="40" y="140" width="190" height="54" rx="8" class="by"/><foreignObject x="114.5" y="143.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="U"></div></foreignObject><text x="135" y="185.0" class="cap" text-anchor="middle">декодер күйі</text><path d="M230 172 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="166" class="cap" text-anchor="middle">WQ</text><rect x="40" y="222" width="190" height="132" rx="8" class="bx"/><foreignObject x="107" y="264.1" width="56" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="H^N"></div></foreignObject><text x="135" y="306.0" class="cap" text-anchor="middle">энкодер жады</text><path d="M230 252 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="246" class="cap" text-anchor="middle">WK</text><path d="M230 332 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="326" class="cap" text-anchor="middle">WV</text><text x="600" y="112" class="ttl">салмақтар: жол = сұраныс, баған = кілт</text><text x="643.0" y="140" class="cap" text-anchor="middle">You</text><text x="735.0" y="140" class="cap" text-anchor="middle">are</text><text x="827.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="586" y="181" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="600" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="643.0" y="182" class="num" text-anchor="middle" style="fill:#111">29.3%</text><rect x="692" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.42" stroke="#E4E1D7"/><text x="735.0" y="182" class="num" text-anchor="middle" style="fill:#111">42.5%</text><rect x="784" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="827.0" y="182" class="num" text-anchor="middle" style="fill:#111">28.2%</text><rect x="596" y="204" width="278" height="60" rx="6" class="band-y"/><text x="586" y="239" class="lbl" text-anchor="end">Қош</text><rect x="600" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.29" stroke="#E4E1D7"/><text x="643.0" y="240" class="num" text-anchor="middle" style="fill:#111">26.8%</text><rect x="692" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="735.0" y="240" class="num" text-anchor="middle" style="fill:#111">29.6%</text><rect x="784" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.43" stroke="#E4E1D7"/><text x="827.0" y="240" class="num" text-anchor="middle" style="fill:#111">43.6%</text><text x="586" y="297" class="lbl" text-anchor="end">келдіңіз</text><rect x="600" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="643.0" y="298" class="num" text-anchor="middle" style="fill:#111">30.3%</text><rect x="692" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.36" stroke="#E4E1D7"/><text x="735.0" y="298" class="num" text-anchor="middle" style="fill:#111">34.5%</text><rect x="784" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.36" stroke="#E4E1D7"/><text x="827.0" y="298" class="num" text-anchor="middle" style="fill:#111">35.2%</text><text x="40" y="410" class="lbl">жолдар: аударма, бағандар: түпнұсқа; T × L матрицасы</text></g>
  <g data-key="tbl" data-only="1"><text x="60" y="130" class="ttl">Блок</text><text x="340" y="130" class="ttl">Q көзі</text><text x="560" y="130" class="ttl">K, V көзі</text><text x="760" y="130" class="ttl">жабық</text><line x1="60" x2="920" y1="160" y2="160" stroke="#E4E1D7"/><text x="60" y="194" class="lbl-b" style="font-size:78%">Энкодердің self-attention-і</text><text x="340" y="194" class="lbl">энкодер кірісі</text><text x="560" y="194" class="lbl">сол кіріс</text><text x="760" y="194" class="lbl">тек PAD</text><line x1="60" x2="920" y1="224" y2="224" stroke="#E4E1D7"/><text x="60" y="258" class="lbl-b">Masked self-attention</text><text x="340" y="258" class="lbl">декодер кірісі</text><text x="560" y="258" class="lbl">сол кіріс</text><text x="760" y="258" class="lbl">PAD, болашақ</text><line x1="60" x2="920" y1="288" y2="288" stroke="#E4E1D7"/><text x="60" y="322" class="lbl-b">Cross-attention</text><text x="340" y="322" class="lbl">декодер (U)</text><foreignObject x="560" y="300.1" width="114" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject><text x="760" y="322" class="lbl">түпнұсқа PAD</text><rect x="328" y="298" width="340" height="36" rx="6" fill="none" stroke="#C29E08" stroke-width="2"/><text x="60" y="400" class="cap">есептеу біреу; тек Q, K, V көздері мен маска өзгереді</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Attention үш жерде тұр</h4>
      <p>Үш блок бөлектелген: энкодердің self-attention-і, декодердің masked self-attention-і және энкодер жады келетін cross-attention. Формула бәрінде біреу, кірістері әртүрлі.</p>
    </div>
    <div class="step-panel" data-on="fx enc" data-focus="enc">
      <div class="step-kicker">2-қадам · энкодердің self-attention-і</div>
      <h4>Q, K және V бір тізбектен</h4>
      <p>Энкодер кірісі үш түрлі проекциядан өтеді. Әр сұраныс сөйлемнің барлық позициясын көреді; жолдағы салмақтардың қосындысы 100%.</p>
    </div>
    <div class="step-panel" data-on="fx dec" data-focus="dec">
      <div class="step-kicker">3-қадам · masked self-attention</div>
      <h4>Декодерге болашақ жабық</h4>
      <p>Q, K, V тағы да бір тізбектен, декодер кірісінен алынады. Себептік маска softmax-қа дейін болашақ кілттерге −∞ қояды: әр позицияға өзі және алдыңғылары ашық.</p>
    </div>
    <div class="step-panel" data-on="fx cross" data-focus="cross">
      <div class="step-kicker">4-қадам · cross-attention</div>
      <h4>Аударма түпнұсқаға жүгінеді</h4>
      <p>Сұраныстар декодерден, кілттер мен мәндер <span class="math-inline" data-tex="H^N"></span> энкодер жадынан алынады. Салмақтар матрицасы тікбұрышты: жолдары аударма позицияларына, бағандары түпнұсқа позицияларына сәйкес келеді.</p>
    </div>
    <div class="step-panel" data-on="tbl" data-focus="tbl">
      <div class="step-kicker">5-қадам · қорытынды кесте</div>
      <h4>Кез келген зейін блогына қойылатын үш сұрақ</h4>
      <p>Q қайдан келді, K мен V қайдан келді және сұранысқа қай кілттерді көруге рұқсат. Бұл сұрақтардың жауаптары үш блокты толық ажыратады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> зейін блогын үш сұрақ толық анықтайды: Q қайдан келді, K мен V қайдан келді және ағымдағы сұранысқа қай кілттерді көруге рұқсат.</div>

<hr>

<h2 id="multihead">7-тарау. Multi-Head Attention: бір мезгілде бірнеше көзқарас</h2>

<p>Attention бір проекцияның орнына бірнеше бас қолданады. Әр бас өз Q, K және V мәндерін алып, салмақтары мен нәтижесін тәуелсіз есептейді, содан кейін нәтижелер біріктіріліп, қайтадан <code>d_model</code>-ге проекцияланады.</p>

<p>Себебі softmax құрылысында. Бір бас әр жолға салмақтардың <em>бір</em> үлестірімін береді, яғни қай байланысты басты деп санайтынын таңдауға мәжбүр. Ал сөйлемдегі сөздің әдетте бірден бірнеше байланысы болады: өз анықтауышымен, етістікпен, сөйлемнің соңымен. Олар бір салмаққа таласпауы үшін зейін параллель бірнеше рет есептеледі.</p>

<div class="math-display" data-tex="\mathrm{head}_i = \mathrm{Attention}(XW_i^Q,\; XW_i^K,\; XW_i^V), \qquad \mathrm{MHA}(X) = \mathrm{Concat}(\mathrm{head}_1,\ldots,\mathrm{head}_h)\,W^O"></div>

<p>Бастар есептеу қоспайды, барын бөледі. Бір бастың ені <code>d_k = d_model / h</code>, конкатенациядан кейін ен дәл <code>d_model</code>-ге қайтады. 64 координаталық сегіз бас пен 512 координаталық бір бастың құны шамамен бірдей; айырмасы сол, бірінші нұсқа бір үлестірімнің орнына зейіннің сегіз тәуелсіз үлестірімін береді.</p>

<table class="shape-table">
  <tr><th>Қадам</th><th>Пішін</th><th>Мысалда (d_model = 8, h = 2)</th></tr>
  <tr><td>блок кірісі</td><td><code>[L, d_model]</code></td><td><code>[4, 8]</code></td></tr>
  <tr><td>бір бастың Q, K, V матрицалары</td><td><code>[L, d_k]</code></td><td><code>[4, 4]</code></td></tr>
  <tr><td>бір бастың зейін салмақтары</td><td><code>[L, L]</code></td><td><code>[4, 4]</code></td></tr>
  <tr><td>бір бастың шығысы</td><td><code>[L, d_k]</code></td><td><code>[4, 4]</code></td></tr>
  <tr><td>Concat-тан кейін</td><td><code>[L, h · d_k]</code></td><td><code>[4, 8]</code></td></tr>
  <tr><td><code>W<sup>O</sup></code>-дан кейін</td><td><code>[L, d_model]</code></td><td><code>[4, 8]</code></td></tr>
</table>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · енді бастар арасында бөлу</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Бөлеміз</span>
      <div class="math-display worked-math" data-tex="d_k = \frac{d_{model}}{h} = \frac{8}{2} = 4"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Қайта жинаймыз</span>
      <div class="math-display worked-math" data-tex="2 \times 4 = 8 = d_{model}"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бірде-бір бас проекцияны тұтас көрмейді, әрқайсысы өзінің төрт координатасымен жұмыс істейді. Бөліктерді соңғы <code>W<sup>O</sup></code> проекциясы біріктіреді: ол жалғанған бөліктерді араластырады, сондықтан келесі блок жапсырылған екі үзінді емес, ені <code>d_model</code> болатын біртұтас вектор алады.</p>
</div>

<div class="callout-yellow"><strong>Түсіндіруде сақ болыңыз:</strong> «мына бас синтаксиске, анау кореференцияға жауап береді» дегіңіз келеді. Оқытылған модельдерде мінезі түсінікті бастар кейде шынымен табылады, бірақ оған ешқандай механизм кепілдік бермейді: рөлдер өздігінен бөлінеді, көп бас бір-бірін қайталайды, ал бір бөлігін сапаны дерлік жоғалтпай алып тастауға болады. Multi-head әртүрлі көзқарасқа <em>мүмкіндік</em> береді, бірақ оларды бастарға бекітіп қоймайды.</div>

<p>Қадамдап көрейік: блоктың құрылысы, проекциялар, бағалар, маска, мәндерді араластыру және нәтижені жинау.</p>

<div class="stage" id="stageMh" tabindex="0">
  <div class="stage-figure">
<svg id="mh" viewBox="0 0 960 560" role="img" aria-label="Multi-Head Attention: трансформер схемасы, содан кейін блок құрылысы және бастарды есептеу">
  <style>
    #mh { font-family: Helvetica, Arial, sans-serif; }
    #mh text { fill: #111111; }
    #mh .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #mh .offt { fill: #A29C92; font-size: 14px; }
    #mh .offs { fill: #A29C92; font-size: 12px; }
    #mh .is-focus .offt, #mh .is-focus .offs { font-weight: 400; }
    #mh .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #mh .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #mh .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mh .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #mh .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #mh .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #mh .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #mh .lbl { font-size: 15px; }
    #mh .lbl-b { font-size: 15px; font-weight: 700; }
    #mh .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #mh .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #mh .cap { font-size: 13px; fill: #5E5850; }
    #mh .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #mh .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #mh .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #mh .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #mh .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #mh .band-y { fill: #FFF3C4; }
    #mh .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="mh-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="mh-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="mh-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="mh-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#mh-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#mh-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="blk" data-only="1"><rect x="180" y="30" width="600" height="500" rx="40" fill="#FFF8F8" stroke="#C30B0A" stroke-width="1.4"/><text x="216" y="64" class="ttl" style="fill:#a30908">MULTI-HEAD ATTENTION · h = 2</text><rect x="230" y="470" width="100" height="36" rx="6" class="chip"/><text x="280" y="493" class="lbl" text-anchor="middle">Query</text><path d="M280 470 V432" class="edge" marker-end="url(#mh-arw)"/><rect x="245" y="380" width="90" height="38" rx="6" class="by"/><rect x="235" y="390" width="90" height="38" rx="6" class="by"/><text x="280" y="414" class="lbl-b" text-anchor="middle">WQ</text><path d="M280 380 L420 322" class="edge" marker-end="url(#mh-arw)"/><rect x="430" y="470" width="100" height="36" rx="6" class="chip"/><text x="480" y="493" class="lbl" text-anchor="middle">Key</text><path d="M480 470 V432" class="edge" marker-end="url(#mh-arw)"/><rect x="445" y="380" width="90" height="38" rx="6" class="by"/><rect x="435" y="390" width="90" height="38" rx="6" class="by"/><text x="480" y="414" class="lbl-b" text-anchor="middle">WK</text><path d="M480 380 L480 322" class="edge" marker-end="url(#mh-arw)"/><rect x="630" y="470" width="100" height="36" rx="6" class="chip"/><text x="680" y="493" class="lbl" text-anchor="middle">Value</text><path d="M680 470 V432" class="edge" marker-end="url(#mh-arw)"/><rect x="645" y="380" width="90" height="38" rx="6" class="by"/><rect x="635" y="390" width="90" height="38" rx="6" class="by"/><text x="680" y="414" class="lbl-b" text-anchor="middle">WV</text><path d="M680 380 L540 322" class="edge" marker-end="url(#mh-arw)"/><rect x="344" y="236" width="300" height="70" rx="10" class="br"/><rect x="330" y="250" width="300" height="70" rx="10" class="br"/><text x="480" y="280" class="lbl-b" text-anchor="middle">Scaled Dot-Product Attention</text><foreignObject x="348" y="282.82" width="264" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="QK^\top/\sqrt{d_k}"></span> → mask → softmax → <span data-tex="\cdot V"></span></span></div></foreignObject><text x="660" y="250" class="cap">× h бас,</text><text x="660" y="268" class="cap">әр баста өз W</text><path d="M480 236 V202" class="edge" marker-end="url(#mh-arw)"/><rect x="380" y="160" width="200" height="40" rx="8" class="bx"/><text x="480" y="186" class="lbl-b" text-anchor="middle">Concat</text><path d="M480 160 V132" class="edge" marker-end="url(#mh-arw)"/><rect x="380" y="90" width="200" height="40" rx="8" class="bg"/><foreignObject x="423" y="94.1" width="114" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700"><span>Linear <span data-tex="W^O"></span></span></div></foreignObject><path d="M480 90 V40" class="edge" marker-end="url(#mh-arw)"/></g>
  <g data-key="proj" data-only="1"><foreignObject x="300" y="69.46" width="223" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>X · [4, 8] · <span data-tex="d_{model} = 8"></span></span></div></foreignObject><text x="288" y="140.0" class="cap" text-anchor="end">You</text><rect x="300" y="120" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="140.0" class="num" text-anchor="middle">0.20</text><rect x="350" y="120" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="140.0" class="num" text-anchor="middle">0.70</text><rect x="400" y="120" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="140.0" class="num" text-anchor="middle">0.40</text><rect x="450" y="120" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="140.0" class="num" text-anchor="middle">1.10</text><rect x="500" y="120" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="140.0" class="num" text-anchor="middle">0.20</text><rect x="550" y="120" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="140.0" class="num" text-anchor="middle">0.90</text><rect x="600" y="120" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="140.0" class="num" text-anchor="middle">0.30</text><rect x="650" y="120" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="140.0" class="num" text-anchor="middle">1.20</text><rect x="296" y="150" width="404" height="38" rx="6" class="band-y"/><text x="288" y="174.0" class="cap" text-anchor="end">are</text><rect x="300" y="154" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="174.0" class="num" text-anchor="middle">1.24</text><rect x="350" y="154" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="174.0" class="num" text-anchor="middle">0.64</text><rect x="400" y="154" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="174.0" class="num" text-anchor="middle">−0.10</text><rect x="450" y="154" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="174.0" class="num" text-anchor="middle">1.30</text><rect x="500" y="154" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="174.0" class="num" text-anchor="middle">0.21</text><rect x="550" y="154" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="174.0" class="num" text-anchor="middle">1.10</text><rect x="600" y="154" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="174.0" class="num" text-anchor="middle">−0.20</text><rect x="650" y="154" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="174.0" class="num" text-anchor="middle">1.30</text><text x="288" y="208.0" class="cap" text-anchor="end">welcome</text><rect x="300" y="188" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="208.0" class="num" text-anchor="middle">0.81</text><rect x="350" y="188" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="208.0" class="num" text-anchor="middle">−0.12</text><rect x="400" y="188" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="208.0" class="num" text-anchor="middle">0.50</text><rect x="450" y="188" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="208.0" class="num" text-anchor="middle">1.18</text><rect x="500" y="188" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="208.0" class="num" text-anchor="middle">−0.18</text><rect x="550" y="188" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="208.0" class="num" text-anchor="middle">1.40</text><rect x="600" y="188" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="208.0" class="num" text-anchor="middle">0.10</text><rect x="650" y="188" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="208.0" class="num" text-anchor="middle">0.90</text><text x="288" y="242.0" class="cap" text-anchor="end">PAD</text><rect x="300" y="222" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="350" y="222" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="400" y="222" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="450" y="222" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="500" y="222" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="550" y="222" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="600" y="222" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="650" y="222" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="242.0" class="num" text-anchor="middle">0.00</text><path d="M440 262 L205 340" class="edge-y" marker-end="url(#mh-arwy)"/><foreignObject x="185" y="290.82" width="63" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W^Q_1"></div></foreignObject><foreignObject x="110" y="319.46" width="122" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="Q_1"></span> · [4, 4]</span></div></foreignObject><text x="98" y="390.0" class="cap" text-anchor="end">You</text><rect x="110" y="370" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="390.0" class="num" text-anchor="middle">−0.28</text><rect x="160" y="370" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="390.0" class="num" text-anchor="middle">−0.17</text><rect x="210" y="370" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="390.0" class="num" text-anchor="middle">−0.10</text><rect x="260" y="370" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="390.0" class="num" text-anchor="middle">0.49</text><rect x="106" y="400" width="204" height="38" rx="6" class="band-y"/><text x="98" y="424.0" class="cap" text-anchor="end">are</text><rect x="110" y="404" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="424.0" class="num" text-anchor="middle">0.45</text><rect x="160" y="404" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="424.0" class="num" text-anchor="middle">−0.06</text><rect x="210" y="404" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="424.0" class="num" text-anchor="middle">−0.44</text><rect x="260" y="404" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="424.0" class="num" text-anchor="middle">0.21</text><text x="98" y="458.0" class="cap" text-anchor="end">welcome</text><rect x="110" y="438" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="458.0" class="num" text-anchor="middle">0.32</text><rect x="160" y="438" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="458.0" class="num" text-anchor="middle">−0.19</text><rect x="210" y="438" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="458.0" class="num" text-anchor="middle">−0.03</text><rect x="260" y="438" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="458.0" class="num" text-anchor="middle">0.28</text><text x="98" y="492.0" class="cap" text-anchor="end">PAD</text><rect x="110" y="472" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="160" y="472" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="210" y="472" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="260" y="472" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="492.0" class="num" text-anchor="middle">0.00</text><path d="M500 262 L505 340" class="edge-y" marker-end="url(#mh-arwy)"/><foreignObject x="505" y="290.82" width="63" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W^K_1"></div></foreignObject><foreignObject x="410" y="319.46" width="122" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="K_1"></span> · [4, 4]</span></div></foreignObject><rect x="410" y="370" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="390.0" class="num" text-anchor="middle">−0.24</text><rect x="460" y="370" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="390.0" class="num" text-anchor="middle">0.26</text><rect x="510" y="370" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="390.0" class="num" text-anchor="middle">0.46</text><rect x="560" y="370" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="390.0" class="num" text-anchor="middle">0.84</text><rect x="410" y="404" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="424.0" class="num" text-anchor="middle">0.06</text><rect x="460" y="404" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="424.0" class="num" text-anchor="middle">−0.09</text><rect x="510" y="404" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="424.0" class="num" text-anchor="middle">−0.08</text><rect x="560" y="404" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="424.0" class="num" text-anchor="middle">0.74</text><rect x="410" y="438" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="458.0" class="num" text-anchor="middle">0.09</text><rect x="460" y="438" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="458.0" class="num" text-anchor="middle">−0.23</text><rect x="510" y="438" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="458.0" class="num" text-anchor="middle">0.14</text><rect x="560" y="438" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="458.0" class="num" text-anchor="middle">0.55</text><rect x="410" y="472" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="460" y="472" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="510" y="472" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="560" y="472" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="492.0" class="num" text-anchor="middle">0.00</text><path d="M560 262 L805 340" class="edge-y" marker-end="url(#mh-arwy)"/><foreignObject x="825" y="290.82" width="63" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W^V_1"></div></foreignObject><foreignObject x="710" y="319.46" width="122" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="V_1"></span> · [4, 4]</span></div></foreignObject><rect x="710" y="370" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="390.0" class="num" text-anchor="middle">0.35</text><rect x="760" y="370" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="390.0" class="num" text-anchor="middle">0.70</text><rect x="810" y="370" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="390.0" class="num" text-anchor="middle">0.48</text><rect x="860" y="370" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="390.0" class="num" text-anchor="middle">0.43</text><rect x="710" y="404" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="424.0" class="num" text-anchor="middle">0.37</text><rect x="760" y="404" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="424.0" class="num" text-anchor="middle">0.46</text><rect x="810" y="404" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="424.0" class="num" text-anchor="middle">0.36</text><rect x="860" y="404" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="424.0" class="num" text-anchor="middle">0.81</text><rect x="710" y="438" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="458.0" class="num" text-anchor="middle">0.23</text><rect x="760" y="438" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="458.0" class="num" text-anchor="middle">0.06</text><rect x="810" y="438" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="458.0" class="num" text-anchor="middle">0.39</text><rect x="860" y="438" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="458.0" class="num" text-anchor="middle">0.63</text><rect x="710" y="472" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="760" y="472" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="810" y="472" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="860" y="472" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="492.0" class="num" text-anchor="middle">0.00</text><foreignObject x="110" y="525.82" width="596" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>1-бас 8 координатаны <span data-tex="d_k = 4"></span> өлшеміне проекциялайды; 2-бастың өз <span data-tex="W"></span>, өз <span data-tex="Q_2, K_2, V_2"></span></span></div></foreignObject></g>
  <g data-key="score" data-only="1"><foreignObject x="170" y="109.46" width="206" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="S = Q_1K_1^\top/\sqrt4"></span> · [4, 4]</span></div></foreignObject><text x="202.0" y="152" class="cap" text-anchor="middle">You</text><text x="272.0" y="152" class="cap" text-anchor="middle">are</text><text x="342.0" y="152" class="cap" text-anchor="middle">welcome</text><text x="412.0" y="152" class="cap" text-anchor="middle">PAD</text><text x="158" y="185.0" class="lbl" text-anchor="end">You</text><rect x="170" y="160" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="185.0" class="num" text-anchor="middle">0.20</text><rect x="240" y="160" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="185.0" class="num" text-anchor="middle">0.19</text><rect x="310" y="160" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="185.0" class="num" text-anchor="middle">0.14</text><rect x="380" y="160" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="185.0" class="num" text-anchor="middle">0.00</text><rect x="166" y="202" width="282" height="48" rx="6" class="band-y"/><text x="158" y="231.0" class="lbl" text-anchor="end">are</text><rect x="170" y="206" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="231.0" class="num" text-anchor="middle">−0.07</text><rect x="240" y="206" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="231.0" class="num" text-anchor="middle">0.11</text><rect x="310" y="206" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="231.0" class="num" text-anchor="middle">0.06</text><rect x="380" y="206" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="231.0" class="num" text-anchor="middle">0.00</text><text x="158" y="277.0" class="lbl" text-anchor="end">welcome</text><rect x="170" y="252" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="277.0" class="num" text-anchor="middle">0.05</text><rect x="240" y="252" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="277.0" class="num" text-anchor="middle">0.12</text><rect x="310" y="252" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="277.0" class="num" text-anchor="middle">0.11</text><rect x="380" y="252" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="277.0" class="num" text-anchor="middle">0.00</text><text x="158" y="323.0" class="lbl" text-anchor="end">PAD</text><rect x="170" y="298" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="323.0" class="num" text-anchor="middle">0.00</text><rect x="240" y="298" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="323.0" class="num" text-anchor="middle">0.00</text><rect x="310" y="298" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="323.0" class="num" text-anchor="middle">0.00</text><rect x="380" y="298" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="323.0" class="num" text-anchor="middle">0.00</text><text x="170" y="380" class="cap">жол = сұраныс, баған = кілт</text></g>
  <g data-key="mask" data-only="1"><rect x="380" y="160" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="185" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="380" y="206" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="231" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="380" y="252" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="277" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="380" y="298" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="323" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><path d="M470 240 H560" class="edge" marker-end="url(#mh-arw)"/><text x="515" y="228" class="cap" text-anchor="middle">softmax</text><foreignObject x="620" y="109.46" width="107" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="zoom:0.873;font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="A_1"></span> · салмақтар</span></div></foreignObject><text x="652.0" y="152" class="cap" text-anchor="middle">You</text><text x="722.0" y="152" class="cap" text-anchor="middle">are</text><text x="792.0" y="152" class="cap" text-anchor="middle">welcome</text><text x="862.0" y="152" class="cap" text-anchor="middle">PAD</text><text x="608" y="185.0" class="lbl" text-anchor="end">You</text><rect x="620" y="160" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="185.0" class="num" text-anchor="middle">34.1%</text><rect x="690" y="160" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="185.0" class="num" text-anchor="middle">33.8%</text><rect x="760" y="160" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="185.0" class="num" text-anchor="middle">32.1%</text><rect x="830" y="160" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="185.0" class="num" text-anchor="middle">0</text><rect x="616" y="202" width="282" height="48" rx="6" class="band-g"/><text x="608" y="231.0" class="lbl" text-anchor="end">are</text><rect x="620" y="206" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="231.0" class="num" text-anchor="middle">29.9%</text><rect x="690" y="206" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="231.0" class="num" text-anchor="middle">36.0%</text><rect x="760" y="206" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="231.0" class="num" text-anchor="middle">34.1%</text><rect x="830" y="206" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="231.0" class="num" text-anchor="middle">0</text><text x="608" y="277.0" class="lbl" text-anchor="end">welcome</text><rect x="620" y="252" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="277.0" class="num" text-anchor="middle">31.8%</text><rect x="690" y="252" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="277.0" class="num" text-anchor="middle">34.3%</text><rect x="760" y="252" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="277.0" class="num" text-anchor="middle">33.9%</text><rect x="830" y="252" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="277.0" class="num" text-anchor="middle">0</text><text x="608" y="323.0" class="lbl" text-anchor="end">PAD</text><rect x="620" y="298" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="323.0" class="num" text-anchor="middle">33.3%</text><rect x="690" y="298" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="323.0" class="num" text-anchor="middle">33.3%</text><rect x="760" y="298" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="323.0" class="num" text-anchor="middle">33.3%</text><rect x="830" y="298" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="323.0" class="num" text-anchor="middle">0</text><text x="170" y="400" class="cap" style="fill:#a30908">PAD кілт ретінде жабық: softmax-қа дейін −∞, әр жолда салмағы дәл 0</text></g>
  <g data-key="mix" data-only="1"><foreignObject x="260" y="89.46" width="215" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="V_1"></span> және «are» салмақтары</span></div></foreignObject><text x="292.0" y="132" class="cap" text-anchor="middle">v1</text><text x="362.0" y="132" class="cap" text-anchor="middle">v2</text><text x="432.0" y="132" class="cap" text-anchor="middle">v3</text><text x="502.0" y="132" class="cap" text-anchor="middle">v4</text><text x="248" y="165.0" class="lbl" text-anchor="end">You · 29.9%</text><rect x="260" y="140" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="165.0" class="num" text-anchor="middle">0.35</text><rect x="330" y="140" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="165.0" class="num" text-anchor="middle">0.70</text><rect x="400" y="140" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="165.0" class="num" text-anchor="middle">0.48</text><rect x="470" y="140" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="165.0" class="num" text-anchor="middle">0.43</text><text x="248" y="211.0" class="lbl" text-anchor="end">are · 36.0%</text><rect x="260" y="186" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="211.0" class="num" text-anchor="middle">0.37</text><rect x="330" y="186" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="211.0" class="num" text-anchor="middle">0.46</text><rect x="400" y="186" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="211.0" class="num" text-anchor="middle">0.36</text><rect x="470" y="186" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="211.0" class="num" text-anchor="middle">0.81</text><text x="248" y="257.0" class="lbl" text-anchor="end">welcome · 34.1%</text><rect x="260" y="232" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="257.0" class="num" text-anchor="middle">0.23</text><rect x="330" y="232" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="257.0" class="num" text-anchor="middle">0.06</text><rect x="400" y="232" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="257.0" class="num" text-anchor="middle">0.39</text><rect x="470" y="232" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="257.0" class="num" text-anchor="middle">0.63</text><text x="248" y="303.0" class="lbl" text-anchor="end">PAD · 0%</text><rect x="260" y="278" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="303.0" class="num" text-anchor="middle">0.00</text><rect x="330" y="278" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="303.0" class="num" text-anchor="middle">0.00</text><rect x="400" y="278" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="303.0" class="num" text-anchor="middle">0.00</text><rect x="470" y="278" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="303.0" class="num" text-anchor="middle">0.00</text><path d="M560 240 H620" class="edge" marker-end="url(#mh-arw)"/><foreignObject x="549" y="208.82" width="82" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\textstyle\sum \alpha\, V"></div></foreignObject><text x="626" y="172" class="lbl" text-anchor="end"></text><rect x="640" y="150" width="64" height="34" rx="4" class="bg"/><text x="672.0" y="172" class="num" text-anchor="middle">0.32</text><rect x="710" y="150" width="64" height="34" rx="4" class="bg"/><text x="742.0" y="172" class="num" text-anchor="middle">0.39</text><rect x="780" y="150" width="64" height="34" rx="4" class="bg"/><text x="812.0" y="172" class="num" text-anchor="middle">0.41</text><rect x="850" y="150" width="64" height="34" rx="4" class="bg"/><text x="882.0" y="172" class="num" text-anchor="middle">0.63</text><foreignObject x="640" y="119.46" width="138" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="z_1"></span> · 1-бас</span></div></foreignObject><text x="626" y="312" class="lbl" text-anchor="end"></text><rect x="640" y="290" width="64" height="34" rx="4" class="by"/><text x="672.0" y="312" class="num" text-anchor="middle">0.49</text><rect x="710" y="290" width="64" height="34" rx="4" class="by"/><text x="742.0" y="312" class="num" text-anchor="middle">0.46</text><rect x="780" y="290" width="64" height="34" rx="4" class="by"/><text x="812.0" y="312" class="num" text-anchor="middle">0.33</text><rect x="850" y="290" width="64" height="34" rx="4" class="by"/><text x="882.0" y="312" class="num" text-anchor="middle">0.45</text><foreignObject x="640" y="259.46" width="199" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="z_2"></span> · 2-бас, өз <span data-tex="W"></span></span></div></foreignObject><foreignObject x="260" y="380.82" width="411" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>шығыс: <span data-tex="V"></span> жолдарының салмақталған қосындысы, <span data-tex="d_k = 4"></span></span></div></foreignObject></g>
  <g data-key="cat" data-only="1"><foreignObject x="120" y="99.46" width="175" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="\mathrm{Concat}(z_1, z_2)"></span> · 8</span></div></foreignObject><rect x="120" y="130" width="82" height="36" rx="4" class="bg"/><text x="161" y="153" class="num" text-anchor="middle">0.32</text><rect x="208" y="130" width="82" height="36" rx="4" class="bg"/><text x="249" y="153" class="num" text-anchor="middle">0.39</text><rect x="296" y="130" width="82" height="36" rx="4" class="bg"/><text x="337" y="153" class="num" text-anchor="middle">0.41</text><rect x="384" y="130" width="82" height="36" rx="4" class="bg"/><text x="425" y="153" class="num" text-anchor="middle">0.63</text><rect x="472" y="130" width="82" height="36" rx="4" class="by"/><text x="513" y="153" class="num" text-anchor="middle">0.49</text><rect x="560" y="130" width="82" height="36" rx="4" class="by"/><text x="601" y="153" class="num" text-anchor="middle">0.46</text><rect x="648" y="130" width="82" height="36" rx="4" class="by"/><text x="689" y="153" class="num" text-anchor="middle">0.33</text><rect x="736" y="130" width="82" height="36" rx="4" class="by"/><text x="777" y="153" class="num" text-anchor="middle">0.45</text><path d="M470 172 V222" class="edge" marker-end="url(#mh-arw)"/><rect x="380" y="226" width="180" height="44" rx="8" class="bg"/><foreignObject x="400.5" y="232.1" width="139" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="W^O"></span> · [8 × 8]</span></div></foreignObject><path d="M470 274 V314" class="edge" marker-end="url(#mh-arw)"/><foreignObject x="120" y="289.46" width="292" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>«are» үшін MHA шығысы · <span data-tex="d_{model} = 8"></span></span></div></foreignObject><rect x="120" y="320" width="82" height="36" rx="4" class="bx"/><text x="161" y="343" class="num" text-anchor="middle">0.25</text><rect x="208" y="320" width="82" height="36" rx="4" class="bx"/><text x="249" y="343" class="num" text-anchor="middle">0.32</text><rect x="296" y="320" width="82" height="36" rx="4" class="bx"/><text x="337" y="343" class="num" text-anchor="middle">0.31</text><rect x="384" y="320" width="82" height="36" rx="4" class="bx"/><text x="425" y="343" class="num" text-anchor="middle">0.50</text><rect x="472" y="320" width="82" height="36" rx="4" class="bx"/><text x="513" y="343" class="num" text-anchor="middle">0.42</text><rect x="560" y="320" width="82" height="36" rx="4" class="bx"/><text x="601" y="343" class="num" text-anchor="middle">0.37</text><rect x="648" y="320" width="82" height="36" rx="4" class="bx"/><text x="689" y="343" class="num" text-anchor="middle">0.27</text><rect x="736" y="320" width="82" height="36" rx="4" class="bx"/><text x="777" y="343" class="num" text-anchor="middle">0.36</text><foreignObject x="120" y="390.82" width="610" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="2 \times 4 = 8"></span>: ен <span data-tex="d_{model}"></span> мәніне қайтты, <span data-tex="W^O"></span> бастардың бөліктерін бір векторға араластырады</span></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Әр қызыл блоктың ішіне үңілеміз</h4>
      <p>Алдыңғы тараудағы зейіннің үш блогы да бірдей, Multi-Head Attention түрінде құрылған. Енді сондай бір блокты ашамыз; мысал ретінде энкодердің self-attention-ін аламыз.</p>
    </div>
    <div class="step-panel" data-on="blk" data-focus="blk">
      <div class="step-kicker">2-қадам · құрылысы</div>
      <h4>Бірнеше бас зейінді параллель есептейді</h4>
      <p>Әр бастың өз W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub> проекциялары және өз зейін есебі бар. Бастардың шығыстары жалғанып (Concat), ортақ <span class="math-inline" data-tex="W^O"></span> проекциясынан өтеді.</p>
    </div>
    <div class="step-panel" data-on="proj" data-focus="proj">
      <div class="step-kicker">3-қадам · проекциялар</div>
      <h4>Әр бас өз Q, K, V матрицаларын алады</h4>
      <p><code>[4, 8]</code> кірісі бастың матрицаларына көбейтіліп, пішіні <code>[4, 4]</code> болатын <span class="math-inline" data-tex="Q_1"></span>, <span class="math-inline" data-tex="K_1"></span> және <span class="math-inline" data-tex="V_1"></span> береді: ен бастар арасында бөлінеді, <span class="math-inline" data-tex="d_k = 8/2 = 4"></span>.</p>
    </div>
    <div class="step-panel" data-on="score" data-focus="score">
      <div class="step-kicker">4-қадам · бағалар</div>
      <h4>Әр Q әр K-мен салыстырылады</h4>
      <p><span class="math-inline" data-tex="S = QK^\top/\sqrt{d_k}"></span>, бұл <code>[4, 4]</code> матрицасы: әр сұранысқа бір жол, әр кілтке бір баған. √4-ке бөлу бағаларды қолайлы аралықта ұстайды.</p>
    </div>
    <div class="step-panel" data-on="score mask" data-focus="mask">
      <div class="step-kicker">5-қадам · маска және softmax</div>
      <h4>Маска softmax-қа дейін тұрады</h4>
      <p>Тыйым салынған жұптарға −∞ қосылады, softmax оларға дәл 0 береді. Энкодерде PAD кілті жабық; декодерде болашақ позициялар да жабылар еді.</p>
    </div>
    <div class="step-panel" data-on="mix" data-focus="mix">
      <div class="step-kicker">6-қадам · араластыру</div>
      <h4>Салмақтар V мәндерін жинайды</h4>
      <p>«are» үшін салмақтар <span class="math-inline" data-tex="V_1"></span> жолдарын көбейтеді, қосынды бастың <span class="math-inline" data-tex="z_1"></span> шығысын береді. 2-бас өз проекцияларымен соны істеп, басқа <span class="math-inline" data-tex="z_2"></span> алады.</p>
    </div>
    <div class="step-panel" data-on="cat" data-focus="cat">
      <div class="step-kicker">7-қадам · жинау</div>
      <h4>Concat пен <span class="math-inline" data-tex="W^O"></span> ағын енін <span class="math-inline" data-tex="d_{model}"></span> мәніне қайтарады</h4>
      <p>4 координаталық екі бөлік 8-ге жалғанады, <span class="math-inline" data-tex="W^O"></span> оларды бір біртұтас векторға араластырады. Келесі блок кірістегідей ен алады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> Multi-Head Attention зейіннің принципін өзгертпейді: модель әртүрлі байланыс түрлерін іздейтін параллель көріністердің саны ғана өзгереді, ал ағынның ені бұрынғыдай қалады.</div>

<hr>

<h2 id="masks">8-тарау. Attention Masks: қай байланыстарға тыйым салынған</h2>

<p>Маска токендердің өзін емес, рұқсат етілген «query → key» жұптарын өзгертеді. Энкодер мен cross-attention-де ол padding-ті жасырады, ал decoder self-attention-де қосымша болашаққа қарауға тыйым салады.</p>

<p>Техникалық тұрғыдан маска деген softmax алдында ғана бағаларға қосылатын қосылғыштар матрицасы: рұқсат етілген жұпқа нөл, тыйым салынғанға минус шексіздік. Экспонентадан кейін тыйым салынған салмақ шамамен емес, дәл нөлге айналады.</p>

<div class="math-display" data-tex="\mathrm{score}'_{jk} = \frac{q_j k_k^{\top}}{\sqrt{d_k}} + M_{jk}, \qquad M_{jk} \in \{0,\; -\infty\}"></div>

<p>Тыйым салудың екі себебі бар. <strong>Padding-маска</strong> батчта ұзындықтарды теңестірген жасанды токендерді алып тастайды: <code>PAD</code>-та мазмұн жоқ, егер оған салмақтарға қатысуға рұқсат берсе, ол нағыз сөздерден зейіннің бір бөлігін алып қояды. <strong>Себептік (causal) маска</strong> тек декодердің self-attention-інде тұрады және позицияға кейінгілерге қарауға тыйым салады.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · «welcome» сұранысының жолы, кілттер [You, are, welcome, PAD]</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Маска үлестіріммен не істейді</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">маскасыз</div>
      <div class="math-display worked-trace-math" data-tex="(0.269,\; 0.081,\; 0.541,\; 0.109)"></div>
      <div class="worked-trace-note">зейіннің 11%-ға жуығы бос токенге кетеді</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">маскамен</div>
      <div class="math-display worked-trace-math" data-tex="(0.302,\; 0.091,\; 0.607,\; 0)"></div>
      <div class="worked-trace-note">босаған салмақ қалған үш кілтке бөлінді</div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> маска төртінші бағанды нөлдеп қана қойған жоқ, ол жолдың <em>барлық</em> салмағын өзгертті. Softmax қосындыға бөліп нормалайды, сондықтан алынып тасталған нұсқаның үлесі қалғандарының арасында қайта бөлінеді. Практикалық салдары: ұмытылған padding-маска тек <code>PAD</code> бағанын емес, бүкіл зейін матрицасын бұзады.</p>
</div>

<p>Себептік маска декодерді параллель оқытуға мүмкіндік береді. Оқыту кезінде <strong>teacher forcing</strong> қолданылады: дұрыс аударма оңға жылжытылып, декодер кірісіне тұтас беріледі. Барлық позиция бір өтуде есептеледі, ал тыйым болмаса, 2-позиция өзі болжауы керек токенді кірісінен оқып ала салар еді.</p>

<div class="callout-red"><strong>Себептік маскасыз не бұзылады:</strong> оқыту кезінде шығын (loss) күмәнді түрде тез төмендейді, модель тамаша болып көрінеді, бірақ ол аударуды емес, жауапты өз кірісінен көшіруді үйренген. Инференсте болашақ токендер жоқ, көшіретін ештеңе жоқ, сапа күрт түседі. Кірісті жылжыту мен үшбұрышты маска бірге керек: жылжыту позиция нені болжайтынын береді, маска оның мұны әлі көрмегеніне кепілдік береді.</div>

<p>Екі масканы да бағалар мен салмақтар матрицаларында қадамдап көрейік.</p>

<div class="stage" id="stageMk" tabindex="0">
  <div class="stage-figure">
<svg id="mk" viewBox="0 0 960 560" role="img" aria-label="Маскалар: трансформер схемасы, содан кейін padding, себептік маска және teacher forcing">
  <style>
    #mk { font-family: Helvetica, Arial, sans-serif; }
    #mk text { fill: #111111; }
    #mk .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #mk .offt { fill: #A29C92; font-size: 14px; }
    #mk .offs { fill: #A29C92; font-size: 12px; }
    #mk .is-focus .offt, #mk .is-focus .offs { font-weight: 400; }
    #mk .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #mk .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #mk .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mk .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #mk .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #mk .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #mk .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #mk .lbl { font-size: 15px; }
    #mk .lbl-b { font-size: 15px; font-weight: 700; }
    #mk .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #mk .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #mk .cap { font-size: 13px; fill: #5E5850; }
    #mk .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #mk .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #mk .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #mk .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #mk .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #mk .band-y { fill: #FFF3C4; }
    #mk .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="mk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="mk-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="mk-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="mk-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#mk-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#mk-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#mk-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="sc" data-only="1"><foreignObject x="150" y="95.46" width="268" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="S = QK^\top/\sqrt{d_k}"></span> бағалары · энкодер</span></div></foreignObject><text x="189.0" y="140" class="cap" text-anchor="middle">You</text><text x="273.0" y="140" class="cap" text-anchor="middle">are</text><text x="357.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="441.0" y="140" class="cap" text-anchor="middle">PAD</text><text x="138" y="178.0" class="lbl" text-anchor="end">You</text><rect x="150" y="150" width="78" height="46" rx="4" class="cell"/><text x="189.0" y="178.0" class="num" text-anchor="middle">2.10</text><rect x="234" y="150" width="78" height="46" rx="4" class="cell"/><text x="273.0" y="178.0" class="num" text-anchor="middle">0.60</text><rect x="318" y="150" width="78" height="46" rx="4" class="cell"/><text x="357.0" y="178.0" class="num" text-anchor="middle">1.20</text><rect x="402" y="150" width="78" height="46" rx="4" class="cell"/><text x="441.0" y="178.0" class="num" text-anchor="middle">0.20</text><text x="138" y="230.0" class="lbl" text-anchor="end">are</text><rect x="150" y="202" width="78" height="46" rx="4" class="cell"/><text x="189.0" y="230.0" class="num" text-anchor="middle">0.40</text><rect x="234" y="202" width="78" height="46" rx="4" class="cell"/><text x="273.0" y="230.0" class="num" text-anchor="middle">2.00</text><rect x="318" y="202" width="78" height="46" rx="4" class="cell"/><text x="357.0" y="230.0" class="num" text-anchor="middle">0.60</text><rect x="402" y="202" width="78" height="46" rx="4" class="cell"/><text x="441.0" y="230.0" class="num" text-anchor="middle">1.10</text><text x="138" y="282.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="254" width="78" height="46" rx="4" class="cell"/><text x="189.0" y="282.0" class="num" text-anchor="middle">1.40</text><rect x="234" y="254" width="78" height="46" rx="4" class="cell"/><text x="273.0" y="282.0" class="num" text-anchor="middle">0.20</text><rect x="318" y="254" width="78" height="46" rx="4" class="cell"/><text x="357.0" y="282.0" class="num" text-anchor="middle">2.10</text><rect x="402" y="254" width="78" height="46" rx="4" class="cell"/><text x="441.0" y="282.0" class="num" text-anchor="middle">0.50</text></g>
  <g data-key="m" data-only="1"><text x="590" y="116" class="ttl">M маскасы: 0 не −∞</text><text x="629.0" y="140" class="cap" text-anchor="middle">You</text><text x="713.0" y="140" class="cap" text-anchor="middle">are</text><text x="797.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="881.0" y="140" class="cap" text-anchor="middle">PAD</text><rect x="590" y="150" width="78" height="46" rx="4" class="cell"/><text x="629.0" y="178.0" class="num" text-anchor="middle">0</text><rect x="674" y="150" width="78" height="46" rx="4" class="cell"/><text x="713.0" y="178.0" class="num" text-anchor="middle">0</text><rect x="758" y="150" width="78" height="46" rx="4" class="cell"/><text x="797.0" y="178.0" class="num" text-anchor="middle">0</text><rect x="842" y="150" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="590" y="202" width="78" height="46" rx="4" class="cell"/><text x="629.0" y="230.0" class="num" text-anchor="middle">0</text><rect x="674" y="202" width="78" height="46" rx="4" class="cell"/><text x="713.0" y="230.0" class="num" text-anchor="middle">0</text><rect x="758" y="202" width="78" height="46" rx="4" class="cell"/><text x="797.0" y="230.0" class="num" text-anchor="middle">0</text><rect x="842" y="202" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="590" y="254" width="78" height="46" rx="4" class="cell"/><text x="629.0" y="282.0" class="num" text-anchor="middle">0</text><rect x="674" y="254" width="78" height="46" rx="4" class="cell"/><text x="713.0" y="282.0" class="num" text-anchor="middle">0</text><rect x="758" y="254" width="78" height="46" rx="4" class="cell"/><text x="797.0" y="282.0" class="num" text-anchor="middle">0</text><rect x="842" y="254" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="282.0" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><text x="548" y="232" class="shape" text-anchor="middle">+</text><text x="150" y="360" class="cap">M softmax алдында ғана бағаларға қосылады: PAD бағаны әр сұраныс үшін жабық</text><text x="150" y="382" class="cap">PAD сұранысының жолы нәтижеге кірмейді, мұнда көрсетілмеген</text></g>
  <g data-key="wb" data-only="1"><text x="150" y="116" class="ttl">маскасыз салмақтар</text><text x="189.0" y="140" class="cap" text-anchor="middle">You</text><text x="273.0" y="140" class="cap" text-anchor="middle">are</text><text x="357.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="441.0" y="140" class="cap" text-anchor="middle">PAD</text><text x="138" y="178.0" class="lbl" text-anchor="end">You</text><rect x="150" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.51" stroke="#E4E1D7"/><text x="189.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">56.2%</text><rect x="234" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.16" stroke="#E4E1D7"/><text x="273.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">12.5%</text><rect x="318" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="357.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">22.9%</text><rect x="402" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.13" stroke="#E4E1D7"/><text x="441.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">8.4%</text><text x="138" y="230.0" class="lbl" text-anchor="end">are</text><rect x="150" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.15" stroke="#E4E1D7"/><text x="189.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">10.9%</text><rect x="234" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.49" stroke="#E4E1D7"/><text x="273.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">53.9%</text><rect x="318" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.17" stroke="#E4E1D7"/><text x="357.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">13.3%</text><rect x="402" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="441.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">21.9%</text><rect x="146" y="250" width="338" height="54" rx="6" class="band-y"/><text x="138" y="282.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.27" stroke="#E4E1D7"/><text x="189.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">26.9%</text><rect x="234" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.12" stroke="#E4E1D7"/><text x="273.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">8.1%</text><rect x="318" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.49" stroke="#E4E1D7"/><text x="357.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">54.1%</text><rect x="402" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.15" stroke="#E4E1D7"/><text x="441.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">10.9%</text></g>
  <g data-key="wa" data-only="1"><text x="590" y="116" class="ttl">маскамен салмақтар</text><text x="629.0" y="140" class="cap" text-anchor="middle">You</text><text x="713.0" y="140" class="cap" text-anchor="middle">are</text><text x="797.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="881.0" y="140" class="cap" text-anchor="middle">PAD</text><rect x="590" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.55" stroke="#E4E1D7"/><text x="629.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">61.4%</text><rect x="674" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.17" stroke="#E4E1D7"/><text x="713.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">13.7%</text><rect x="758" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.26" stroke="#E4E1D7"/><text x="797.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">24.9%</text><rect x="842" y="150" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="590" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.17" stroke="#E4E1D7"/><text x="629.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">13.9%</text><rect x="674" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.61" stroke="#E4E1D7"/><text x="713.0" y="230.0" class="num" text-anchor="middle" style="fill:#fff">69.0%</text><rect x="758" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.20" stroke="#E4E1D7"/><text x="797.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">17.0%</text><rect x="842" y="202" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="586" y="250" width="338" height="54" rx="6" class="band-y"/><rect x="590" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.30" stroke="#E4E1D7"/><text x="629.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">30.2%</text><rect x="674" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.13" stroke="#E4E1D7"/><text x="713.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">9.1%</text><rect x="758" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.55" stroke="#E4E1D7"/><text x="797.0" y="282.0" class="num" text-anchor="middle" style="fill:#fff">60.7%</text><rect x="842" y="254" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="282.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><path d="M516 228 H574" class="edge" marker-end="url(#mk-arw)"/><text x="150" y="360" class="lbl">welcome: 10.9% PAD-қа кететін → маскадан кейін 0,</text><text x="150" y="384" class="lbl">ал 26.9 / 8.1 / 54.1 енді 30.2 / 9.1 / 60.7: бүкіл жол өзгерді</text></g>
  <g data-key="cr" data-only="1"><text x="300" y="116" class="ttl">cross-attention: жолдар = аударма, бағандар = түпнұсқа</text><text x="343.0" y="140" class="cap" text-anchor="middle">You</text><text x="435.0" y="140" class="cap" text-anchor="middle">are</text><text x="527.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="619.0" y="140" class="cap" text-anchor="middle">PAD</text><text x="288" y="178.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="300" y="150" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.28" stroke="#E4E1D7"/><text x="343.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">27.5%</text><rect x="392" y="150" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.46" stroke="#E4E1D7"/><text x="435.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">50.0%</text><rect x="484" y="150" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="527.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">22.5%</text><rect x="576" y="150" width="86" height="46" rx="4" class="chip-sp"/><text x="619.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="288" y="230.0" class="lbl" text-anchor="end">Қош</text><rect x="300" y="202" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.43" stroke="#E4E1D7"/><text x="343.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">46.1%</text><rect x="392" y="202" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="435.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">22.9%</text><rect x="484" y="202" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="527.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">30.9%</text><rect x="576" y="202" width="86" height="46" rx="4" class="chip-sp"/><text x="619.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="288" y="282.0" class="lbl" text-anchor="end">келдіңіз</text><rect x="300" y="254" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.27" stroke="#E4E1D7"/><text x="343.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">26.5%</text><rect x="392" y="254" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.18" stroke="#E4E1D7"/><text x="435.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">14.5%</text><rect x="484" y="254" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.53" stroke="#E4E1D7"/><text x="527.0" y="282.0" class="num" text-anchor="middle" style="fill:#fff">59.0%</text><rect x="576" y="254" width="86" height="46" rx="4" class="chip-sp"/><text x="619.0" y="282.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="300" y="360" class="cap">сұраныс декодерден, кілт энкодерден: түпнұсқа PAD-ы жабық, болашақ мұнда жоқ</text></g>
  <g data-key="cz" data-only="1"><text x="300" y="116" class="ttl">декодердің masked self-attention-і</text><text x="355.0" y="140" class="cap" text-anchor="middle">&lt;START&gt;</text><text x="471.0" y="140" class="cap" text-anchor="middle">Қош</text><text x="587.0" y="140" class="cap" text-anchor="middle">келдіңіз</text><text x="288" y="178.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="300" y="150" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.86" stroke="#E4E1D7"/><text x="355.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">100.0%</text><rect x="416" y="150" width="110" height="46" rx="4" class="chip-sp"/><text x="471.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="532" y="150" width="110" height="46" rx="4" class="chip-sp"/><text x="587.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="296" y="198" width="350" height="54" rx="6" class="band-y"/><text x="288" y="230.0" class="lbl" text-anchor="end">Қош</text><rect x="300" y="202" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.19" stroke="#E4E1D7"/><text x="355.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">16.8%</text><rect x="416" y="202" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.73" stroke="#E4E1D7"/><text x="471.0" y="230.0" class="num" text-anchor="middle" style="fill:#fff">83.2%</text><rect x="532" y="202" width="110" height="46" rx="4" class="chip-sp"/><text x="587.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="288" y="282.0" class="lbl" text-anchor="end">келдіңіз</text><rect x="300" y="254" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.30" stroke="#E4E1D7"/><text x="355.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">30.2%</text><rect x="416" y="254" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.13" stroke="#E4E1D7"/><text x="471.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">9.1%</text><rect x="532" y="254" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.55" stroke="#E4E1D7"/><text x="587.0" y="282.0" class="num" text-anchor="middle" style="fill:#fff">60.7%</text><text x="300" y="360" class="cap">әр келесі жолда дәл бір жаңа кілт ашылады: төменгі үшбұрыш</text></g>
  <g data-key="tf" data-only="1"><text x="40" y="95" class="ttl">нысана</text><text x="40" y="405" class="ttl">кіріс</text><rect x="200" y="70" width="140" height="40" rx="8" class="chip"/><text x="270" y="95" class="lbl" text-anchor="middle">Қош</text><rect x="420" y="70" width="140" height="40" rx="8" class="bg"/><text x="490" y="95" class="lbl" text-anchor="middle">келдіңіз</text><rect x="640" y="70" width="140" height="40" rx="8" class="chip"/><text x="710" y="95" class="lbl" text-anchor="middle">&lt;END&gt;</text><rect x="200" y="380" width="140" height="40" rx="8" class="chip"/><text x="270" y="405" class="lbl" text-anchor="middle">&lt;START&gt;</text><path d="M270 378 Q 380.0 240 490 114" fill="none" stroke="#73B222" stroke-width="2.2" marker-end="url(#mk-arw)"/><rect x="420" y="380" width="140" height="40" rx="8" class="chip"/><text x="490" y="405" class="lbl" text-anchor="middle">Қош</text><path d="M490 378 Q 490.0 240 490 114" fill="none" stroke="#73B222" stroke-width="2.2" marker-end="url(#mk-arw)"/><rect x="640" y="380" width="140" height="40" rx="8" class="chip"/><text x="710" y="405" class="lbl" text-anchor="middle">келдіңіз</text><path d="M710 378 Q 600.0 240 500 114" fill="none" stroke="#C30B0A" stroke-width="2" stroke-dasharray="6 5"/><text x="730" y="250" class="lbl-b" style="fill:#C30B0A">× маска</text><rect x="200" y="460" width="580" height="42" rx="8" class="br"/><text x="216" y="486" class="lbl" style="fill:#a30908">маскасыз позиция «келдіңіз» сөзін өз кірісінен оқып алар еді</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Маска зейіннің үш блогында да тұр</h4>
      <p>Attention-нің үш блогы бөлектелген. Маска токендерді өзгертпейді, ол жеке «сұраныс → кілт» жұптарына тыйым салады. Padding-маска үшеуіне де керек, себептік маска тек декодердің masked self-attention-іне керек.</p>
    </div>
    <div class="step-panel" data-on="sc m" data-focus="m">
      <div class="step-kicker">2-қадам · маска қалай құрылған</div>
      <h4>Маска бағаларға қосылады</h4>
      <p>Бағалар матрицасына M қосылады: рұқсат етілген жұпқа 0, тыйым салынғанға −∞. Экспонентадан кейін тыйым салынған салмақ шамамен емес, дәл нөлге айналады.</p>
    </div>
    <div class="step-panel" data-on="wb wa" data-focus="wa">
      <div class="step-kicker">3-қадам · энкодердегі padding</div>
      <h4>PAD-сыз бүкіл жол қайта бөлінеді</h4>
      <p>Маскасыз бос токен «welcome» зейінінің 11%-ға жуығын алатын. Softmax қосындыға бөліп нормалайды, сондықтан босаған салмақ нағыз үш кілтке таралады.</p>
    </div>
    <div class="step-panel" data-on="cr" data-focus="cr">
      <div class="step-kicker">4-қадам · cross-attention</div>
      <h4>Түпнұсқаның PAD токені мұнда да жабық</h4>
      <p>Жолдар: аударма сұраныстары, бағандар: түпнұсқа кілттері. Бастапқы сөйлемнің сол PAD токені жабық; аударманың болашағына cross-attention мүлде қарамайды.</p>
    </div>
    <div class="step-panel" data-on="cz" data-focus="cz">
      <div class="step-kicker">5-қадам · себептік маска</div>
      <h4>Декодер алға қарамайды</h4>
      <p>Позицияға өзі және барлық алдыңғысы ашық. Үшбұрышты маска диагональдың оң жағына −∞ қояды, ол салмақтар дәл нөлге тең.</p>
    </div>
    <div class="step-panel" data-on="tf" data-focus="tf">
      <div class="step-kicker">6-қадам · teacher forcing</div>
      <h4>Жылжыту мен маска бірге жұмыс істейді</h4>
      <p>Оқыту кезінде жылжытылған аударма бірден тұтас беріледі. «келдіңіз» сөзін болжау үшін позицияға &lt;START&gt; пен «Қош» ашық; маска оң жақтағының бәрін жабады, әйтпесе модель жауапты көшіруді үйреніп алады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> тыйым салынған бағалар softmax-қа дейін алынып тасталады, сондықтан олардың қорытынды салмағы нөлге тең. Себептік маска мен жылжытылған кіріс бірге болашақ жауаптың алдын ала көрініп қалуына жол бермейді.</div>

<hr>

<h2 id="decoder">9-тарау. Decoder: аударма қалай құрылады</h2>

<p>Декодер жылжытылған нысана тізбегінен бастайды. Әр қабатта алдымен masked self-attention, содан кейін энкодер жадына cross-attention, одан соң Feed Forward жұмыс істейді; ішкі қабаттардың арасында қалдық байланыстар мен нормалау тұр.</p>

<p>Декодер қабатының энкодер қабатынан айырмасы бір қосымша ішкі қабат. Қалдық байланысы бар блок екеу емес, үшеу; бүкіл архитектурада екі тізбек тек ортаңғысында кездеседі.</p>

<div class="math-display" data-tex="u = \mathrm{LN}\big(x + \mathrm{MaskedSelfAttn}(x)\big), \quad v = \mathrm{LN}\big(u + \mathrm{CrossAttn}(u,\, H^{N})\big), \quad z = \mathrm{LN}\big(v + \mathrm{FFN}(v)\big)"></div>

<p>Masked self-attention «мен не айтып қойдым» деген сұраққа жауап береді және тек аударманың ішінде жұмыс істейді. Cross-attention «түпнұсқада не болды» деген сұраққа жауап береді және <code>H<sup>N</sup></code> энкодер жадына, яғни энкодердің <em>соңғы</em> қабатының шығысына жүгінеді. Бұл жад бір рет есептеліп, декодердің барлық қабатында қайта қолданылады.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · декодердің бірінші қабатындағы «Қош» позициясы</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Бірінші ішкі қабат: айтылып қойғанға қарау</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">салмақтар</div>
      <div class="math-display worked-trace-math" data-tex="(0.294,\;\; 0.706,\;\; 0)"></div>
      <div class="worked-trace-note">&lt;START&gt; пен позицияның өзі ашық</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">шығыс</div>
      <div class="math-display worked-trace-math" data-tex="(1.047,\;0.741,\;0.189,\;1.471)"></div>
      <div class="worked-trace-note">рұқсат етілген екі жолдың қоспасы</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">Add &amp; Norm</div>
      <div class="math-display worked-trace-math" data-tex="u = (0.724,\;-0.675,\;-1.253,\;1.204)"></div>
      <div class="worked-trace-note">cross-attention үшін сұраныс осы вектордан алынады</div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> бұл сандардың ешқайсысы ағылшынша сөйлемнен келген жоқ: бірінші ішкі қабат тек аудармамен жұмыс істейді. Түпнұсқа есепке келесі қадамда кіреді, сонда <code>u</code> векторы <code>Q</code> сұранысына айналады, ал кілттер мен мәндер энкодер жадынан құрылады.</p>
</div>

<div class="callout-blue"><strong>Оқыту мен генерация әртүрлі жүреді:</strong> интерактивте оқыту режимі көрсетілген: жылжытылған аударма бірден тұтас берілген, барлық позиция бір өтуде есептеледі. Инференсте болашақ жоқ: декодер әр токеннен кейін оны өз кірісіне қосып, қайта іске қосылады, <code>&lt;END&gt;</code> шыққанша солай. Бір нәрсені қайта есептемеу үшін іске асыруларда есептелген позициялардың кілттері мен мәндері кэште сақталады, бұл KV-cache деп аталады.</div>

<p>Декодердің бір қабатын қадамдап көрейік: үш ішкі қабат, үш қалдық байланыс және стекке көшу.</p>

<div class="stage" id="stageDc" tabindex="0">
  <div class="stage-figure">
<svg id="dc" viewBox="0 0 960 560" role="img" aria-label="Decoder: трансформер схемасы, содан кейін үш ішкі қабат және стек">
  <style>
    #dc { font-family: Helvetica, Arial, sans-serif; }
    #dc text { fill: #111111; }
    #dc .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #dc .offt { fill: #A29C92; font-size: 14px; }
    #dc .offs { fill: #A29C92; font-size: 12px; }
    #dc .is-focus .offt, #dc .is-focus .offs { font-weight: 400; }
    #dc .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #dc .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #dc .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #dc .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #dc .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #dc .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #dc .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #dc .lbl { font-size: 15px; }
    #dc .lbl-b { font-size: 15px; font-weight: 700; }
    #dc .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #dc .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #dc .cap { font-size: 13px; fill: #5E5850; }
    #dc .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #dc .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #dc .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #dc .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #dc .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #dc .band-y { fill: #FFF3C4; }
    #dc .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="dc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="dc-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="dc-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="dc-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#dc-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#dc-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#dc-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="sh" data-only="1"><text x="40" y="115" class="ttl">болжау керек</text><text x="40" y="275" class="ttl">декодер кірісі</text><rect x="240" y="90" width="150" height="40" rx="8" class="chip"/><text x="315" y="115" class="lbl" text-anchor="middle">Қош</text><rect x="240" y="250" width="150" height="40" rx="8" class="chip"/><text x="315" y="275" class="lbl" text-anchor="middle">&lt;START&gt;</text><path d="M315 246 V136" class="edge" marker-end="url(#dc-arw)"/><text x="315" y="310" class="cap" text-anchor="middle">pos 0</text><rect x="440" y="90" width="150" height="40" rx="8" class="bg"/><text x="515" y="115" class="lbl" text-anchor="middle">келдіңіз</text><rect x="440" y="250" width="150" height="40" rx="8" class="by"/><text x="515" y="275" class="lbl" text-anchor="middle">Қош</text><path d="M515 246 V136" class="edge" marker-end="url(#dc-arw)"/><text x="515" y="310" class="cap" text-anchor="middle">pos 1</text><rect x="640" y="90" width="150" height="40" rx="8" class="chip"/><text x="715" y="115" class="lbl" text-anchor="middle">&lt;END&gt;</text><rect x="640" y="250" width="150" height="40" rx="8" class="chip"/><text x="715" y="275" class="lbl" text-anchor="middle">келдіңіз</text><path d="M715 246 V136" class="edge" marker-end="url(#dc-arw)"/><text x="715" y="310" class="cap" text-anchor="middle">pos 2</text><foreignObject x="171" y="360.1" width="175" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end"><span><span data-tex="X_{dec}[1]"></span> · Қош</span></div></foreignObject><rect x="360" y="360" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="382" class="num" text-anchor="middle">1.441</text><rect x="450" y="360" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="382" class="num" text-anchor="middle">0.340</text><rect x="540" y="360" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="382" class="num" text-anchor="middle">0.310</text><rect x="630" y="360" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="382" class="num" text-anchor="middle">1.500</text><text x="360" y="424" class="cap">Output Embedding + PE; әрі қарай 1-позицияны қадағалаймыз</text></g>
  <g data-key="ms" data-only="1"><text x="300" y="94" class="ttl">masked self-attention · «Қош» сұранысы</text><text x="286" y="131" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="300" y="110" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="300" y="110" width="129.5" height="30" rx="4" class="br"/><text x="439.5" y="131" class="lbl-b">29.4%</text><text x="286" y="177" class="lbl" text-anchor="end">Қош</text><rect x="300" y="156" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="300" y="156" width="310.5" height="30" rx="4" class="br"/><text x="620.5" y="177" class="lbl-b">70.6%</text><text x="286" y="223" class="lbl" text-anchor="end">келдіңіз</text><rect x="300" y="202" width="440" height="30" rx="4" fill="#F4F3EF"/><text x="310" y="223" class="lbl-b" style="fill:#C30B0A">× маскамен жабық · 0%</text><text x="286" y="312" class="lbl" text-anchor="end">шығыс</text><rect x="300" y="290" width="84" height="34" rx="4" class="br"/><text x="342.0" y="312" class="num" text-anchor="middle">1.047</text><rect x="390" y="290" width="84" height="34" rx="4" class="br"/><text x="432.0" y="312" class="num" text-anchor="middle">0.741</text><rect x="480" y="290" width="84" height="34" rx="4" class="br"/><text x="522.0" y="312" class="num" text-anchor="middle">0.189</text><rect x="570" y="290" width="84" height="34" rx="4" class="br"/><text x="612.0" y="312" class="num" text-anchor="middle">1.471</text><text x="300" y="360" class="cap">рұқсат етілген екі жолдың қоспасы; ағылшынша сөйлем әзірге қатыспайды</text></g>
  <g data-key="n1" data-only="1"><foreignObject x="237" y="110.1" width="109" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="X_{dec}[1]"></div></foreignObject><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">1.441</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">0.340</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">0.310</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.500</text><text x="346" y="202" class="lbl" text-anchor="end">+ masked attn</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">1.047</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">0.741</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">0.189</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.471</text><text x="346" y="272" class="lbl" text-anchor="end">= қосынды</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">2.488</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">1.081</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.499</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">2.970</text><path d="M540 290 V330" class="edge" marker-end="url(#dc-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><text x="346" y="362" class="lbl-b" text-anchor="end">U[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">0.724</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">−0.675</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.253</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.204</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#dc-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">қысқа жол</text></g>
  <g data-key="cr" data-only="1"><rect x="40" y="90" width="200" height="50" rx="8" class="by"/><text x="140" y="112" class="lbl-b" text-anchor="middle">Q ← U[1]</text><text x="140" y="130" class="cap" text-anchor="middle">декодер күйі</text><rect x="40" y="170" width="200" height="50" rx="8" class="bx"/><foreignObject x="85.5" y="170.1" width="109" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K, V \leftarrow H^1"></div></foreignObject><text x="140" y="210" class="cap" text-anchor="middle">энкодер жады</text><text x="420" y="94" class="ttl">түпнұсқа сөздерінің салмақтары</text><text x="406" y="131" class="lbl" text-anchor="end">You</text><rect x="420" y="110" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="420" y="110" width="71.1" height="30" rx="4" class="br"/><text x="501.1" y="131" class="lbl-b">16.2%</text><text x="406" y="177" class="lbl" text-anchor="end">are</text><rect x="420" y="156" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="420" y="156" width="145.6" height="30" rx="4" class="br"/><text x="575.6" y="177" class="lbl-b">33.1%</text><text x="406" y="223" class="lbl" text-anchor="end">welcome</text><rect x="420" y="202" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="420" y="202" width="223.3" height="30" rx="4" class="br"/><text x="653.3" y="223" class="lbl-b">50.7%</text><text x="406" y="312" class="lbl" text-anchor="end">шығыс</text><rect x="420" y="290" width="84" height="34" rx="4" class="br"/><text x="462.0" y="312" class="num" text-anchor="middle">0.223</text><rect x="510" y="290" width="84" height="34" rx="4" class="br"/><text x="552.0" y="312" class="num" text-anchor="middle">−0.533</text><rect x="600" y="290" width="84" height="34" rx="4" class="br"/><text x="642.0" y="312" class="num" text-anchor="middle">−0.903</text><rect x="690" y="290" width="84" height="34" rx="4" class="br"/><text x="732.0" y="312" class="num" text-anchor="middle">1.213</text><text x="420" y="360" class="cap">түпнұсқаның барлық позициясы ашық, болашақ маскасы мұнда жоқ</text></g>
  <g data-key="n2" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">U[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.724</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">−0.675</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.253</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.204</text><text x="346" y="202" class="lbl" text-anchor="end">+ cross-attn</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">0.223</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">−0.533</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">−0.903</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.213</text><text x="346" y="272" class="lbl" text-anchor="end">= қосынды</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">0.947</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">−1.208</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">−2.156</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">2.417</text><path d="M540 290 V330" class="edge" marker-end="url(#dc-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><text x="346" y="362" class="lbl-b" text-anchor="end">V[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">0.528</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">−0.674</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.203</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.349</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#dc-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">қысқа жол</text></g>
  <g data-key="ff" data-only="1"><text x="289" y="112" class="lbl" text-anchor="end">V[1] · d = 4</text><rect x="303" y="90" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="112" class="num" text-anchor="middle">0.528</text><rect x="393" y="90" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="112" class="num" text-anchor="middle">−0.674</text><rect x="483" y="90" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="112" class="num" text-anchor="middle">−1.203</text><rect x="573" y="90" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="112" class="num" text-anchor="middle">1.349</text><path d="M480 130 V180" class="edge" marker-end="url(#dc-arw)"/><foreignObject x="492" y="140.82" width="93" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_1"></span>, ReLU</span></div></foreignObject><text x="189" y="212" class="lbl" text-anchor="end">жасырын · 8</text><rect x="203" y="190" width="64" height="34" rx="4" class="by"/><text x="235.0" y="212" class="num" text-anchor="middle">0.684</text><rect x="273" y="190" width="64" height="34" rx="4" class="by"/><text x="305.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="343" y="190" width="64" height="34" rx="4" class="by"/><text x="375.0" y="212" class="num" text-anchor="middle">0.443</text><rect x="413" y="190" width="64" height="34" rx="4" class="by"/><text x="445.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="483" y="190" width="64" height="34" rx="4" class="by"/><text x="515.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="553" y="190" width="64" height="34" rx="4" class="by"/><text x="585.0" y="212" class="num" text-anchor="middle">0.419</text><rect x="623" y="190" width="64" height="34" rx="4" class="by"/><text x="655.0" y="212" class="num" text-anchor="middle">0.534</text><rect x="693" y="190" width="64" height="34" rx="4" class="by"/><text x="725.0" y="212" class="num" text-anchor="middle">0.232</text><path d="M480 230 V280" class="edge" marker-end="url(#dc-arw)"/><foreignObject x="492" y="240.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_2"></div></foreignObject><text x="289" y="312" class="lbl" text-anchor="end">F[1] · d = 4</text><rect x="303" y="290" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="312" class="num" text-anchor="middle">0.161</text><rect x="393" y="290" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="312" class="num" text-anchor="middle">0.092</text><rect x="483" y="290" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="312" class="num" text-anchor="middle">0.054</text><rect x="573" y="290" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="312" class="num" text-anchor="middle">0.149</text><foreignObject x="203" y="350.82" width="379" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>сол <span data-tex="d \to d_{ff} \to d"></span>, бірақ декодердің өз салмақтары</span></div></foreignObject></g>
  <g data-key="n3" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">V[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.528</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">−0.674</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.203</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.349</text><text x="346" y="202" class="lbl" text-anchor="end">+ Feed Forward</text><rect x="360" y="180" width="84" height="34" rx="4" class="by"/><text x="402.0" y="202" class="num" text-anchor="middle">0.161</text><rect x="450" y="180" width="84" height="34" rx="4" class="by"/><text x="492.0" y="202" class="num" text-anchor="middle">0.092</text><rect x="540" y="180" width="84" height="34" rx="4" class="by"/><text x="582.0" y="202" class="num" text-anchor="middle">0.054</text><rect x="630" y="180" width="84" height="34" rx="4" class="by"/><text x="672.0" y="202" class="num" text-anchor="middle">0.149</text><text x="346" y="272" class="lbl" text-anchor="end">= қосынды</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">0.690</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">−0.582</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">−1.149</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">1.498</text><path d="M540 290 V330" class="edge" marker-end="url(#dc-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><foreignObject x="267" y="340.1" width="79" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700;justify-content:flex-end" data-tex="D^1[1]"></div></foreignObject><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">0.553</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">−0.669</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.215</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.331</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#dc-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">қысқа жол</text></g>
  <g data-key="st" data-only="1"><text x="330" y="540" class="lbl" text-anchor="middle">жылжытылған аударма · [3, 4]</text><path d="M330 522 V494" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="450" width="240" height="40" rx="8" class="bx"/><text x="330" y="476" class="lbl" text-anchor="middle">Decoder 1</text><path d="M620 470 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 450 V432" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="390" width="240" height="40" rx="8" class="bx"/><text x="330" y="416" class="lbl" text-anchor="middle">Decoder 2</text><path d="M620 410 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 390 V372" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="330" width="240" height="40" rx="8" class="bx"/><text x="330" y="356" class="lbl" text-anchor="middle">Decoder 3</text><path d="M620 350 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 330 V312" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="270" width="240" height="40" rx="8" class="bx"/><text x="330" y="296" class="lbl" text-anchor="middle">Decoder 4</text><path d="M620 290 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 270 V252" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="210" width="240" height="40" rx="8" class="bx"/><text x="330" y="236" class="lbl" text-anchor="middle">Decoder 5</text><path d="M620 230 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 210 V192" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="150" width="240" height="40" rx="8" class="bx"/><text x="330" y="176" class="lbl" text-anchor="middle">Decoder 6</text><path d="M620 170 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M620 470 V170" stroke="#C30B0A" stroke-width="2" fill="none"/><foreignObject x="632" y="308.1" width="130" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>энкодер, <span data-tex="H^N"></span></span></div></foreignObject><text x="632" y="350" class="cap">әр қабатқа</text><text x="632" y="368" class="cap">сол бір жад</text><path d="M330 150 V124" class="edge" marker-end="url(#dc-arw)"/><rect x="250" y="80" width="160" height="40" rx="8" class="bg"/><text x="330" y="106" class="lbl-b" text-anchor="middle">Linear + Softmax</text><text x="430" y="106" class="cap">→ келесі токен</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Декодер қабаты: үш ішкі қабат</h4>
      <p>Masked self-attention, cross-attention және Feed Forward бөлектелген, әрқайсысының өз Add &amp; Norm-ы бар. Қызыл сызық cross-attention-ге кіретін энкодер жадын көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="sh" data-focus="sh">
      <div class="step-kicker">2-қадам · кіріс</div>
      <h4>Декодер жылжытылған аударманы алады</h4>
      <p>j позициясында нысананың j-ші сөзін болжау үшін кіріске одан бір позиция сол жақта тұрған сөз беріледі. Бірінші қабат Output Embedding + PE алады.</p>
    </div>
    <div class="step-panel" data-on="ms" data-focus="ms">
      <div class="step-kicker">3-қадам · masked self-attention</div>
      <h4>«Мен не айтып қойдым»</h4>
      <p>«Қош» позициясы &lt;START&gt;-қа және өзіне қарайды, болашақ маскамен жабық. Бірінші ішкі қабат тек аудармамен жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="n1" data-focus="n1">
      <div class="step-kicker">4-қадам · Add &amp; Norm</div>
      <h4>Бірінші қысқа жол</h4>
      <p>Кіріс зейінді айналып өтіп, оның шығысына қосылады да, нормаланады. <code>U[1]</code> шығады, cross-attention үшін сұраныс осыдан алынады.</p>
    </div>
    <div class="step-panel" data-on="cr" data-focus="cr">
      <div class="step-kicker">5-қадам · cross-attention</div>
      <h4>«Түпнұсқада не болды»</h4>
      <p>Сұраныс <code>U[1]</code>-ден, кілттер мен мәндер энкодер жадынан құрылады. Модельде екі тізбек кездесетін жалғыз орын осы.</p>
    </div>
    <div class="step-panel" data-on="n2" data-focus="n2">
      <div class="step-kicker">6-қадам · Add &amp; Norm</div>
      <h4>Екінші қысқа жол</h4>
      <p>Cross-attention шығысы өз кірісіне қосылады. Residual декодердің өз аудармасы туралы білетінін сақтайды, ал түпнұсқа соның үстіне қосылады.</p>
    </div>
    <div class="step-panel" data-on="ff" data-focus="ff">
      <div class="step-kicker">7-қадам · Feed Forward</div>
      <h4>Декодердің позициялық желісі</h4>
      <p>Әр позиция d = 4 → 8 → 4 жолынан тәуелсіз өтеді. Көршілер зейіннің екі блогында ескеріліп қойған.</p>
    </div>
    <div class="step-panel" data-on="n3" data-focus="n3">
      <div class="step-kicker">8-қадам · Add &amp; Norm</div>
      <h4>Үшінші қысқа жол және қабаттың шығысы</h4>
      <p>Үшінші қосу мен LayerNorm-нан кейін <span class="math-inline" data-tex="D^1[1]"></span> шығады. Үш позиция үшін қабаттың шығысы тағы да <code>[3, 4]</code>, оны келесі декодер алады.</p>
    </div>
    <div class="step-panel" data-on="st" data-focus="st">
      <div class="step-kicker">9-қадам · стек</div>
      <h4>N қабат, бір жад</h4>
      <p>Әр келесі декодер алдыңғысының шығысын және сол <span class="math-inline" data-tex="H^N"></span> жадын алады. Соңғысының шығысы сөздікке проекцияланады, бұл 10-тарау.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> masked self-attention шығыстың белгілі бөлігіне жауап береді, ал cross-attention ағымдағы генерацияны энкодердегі бастапқы тізбекпен байланыстырады.</div>

<hr>

<h2 id="output">10-тарау. Generate Output: Linear, Softmax және Cross-Entropy</h2>

<p>Соңғы декодер әр позицияға бір вектордан береді. Linear әр векторды сөздік бағаларына, softmax бағаларды ықтималдықтар үлестіріміне айналдырады, ал оқыту кезінде cross-entropy оны нысана токенмен салыстырады.</p>

<p>Осы сәтке дейін бүкіл жол өлшемі <code>d_model</code> болатын кеңістікте өтті. Соңғы қадам оны сөздер кеңістігіне қайтарады: пішіні <code>[d_model, |V|]</code> болатын <code>W_out</code> матрицасы сөздіктің әр сөзіне бір сан береді. Бұл сандар <strong>логиттер</strong> деп аталады: олар нақты сандар, теріс болуы мүмкін және әлі ықтималдық емес.</p>

<div class="math-display" data-tex="\ell_j = z_j W_{out} + b, \qquad p_j = \mathrm{softmax}(\ell_j), \qquad \mathcal{L} = -\frac{1}{T}\sum_{j=1}^{T} \ln p_j[y_j]"></div>

<p>Softmax логиттерден үлестірім жасайды: барлық мән теріс емес және қосындысы бірге тең. Әрі қарай оқыту мен генерацияның жолдары айырылады. Инференсте үлестірімнен токен таңдалады: argmax, іріктеу (sampling) немесе beam search. Оқытуда үлестірім белгілі дұрыс жауаппен салыстырылады, айырма өлшемі <strong>cross-entropy</strong>: one-hot нысана үшін ол дұрыс сөзге берілген ықтималдықтың минус логарифміне тең.</p>

<div class="worked-example">
  <div class="worked-label">Сандық мысал · 4 сөзден тұратын сөздік, нысана «Қош келдіңіз END»</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Үш позиция: дұрыс токеннің ықтималдығы және оның loss-қа қосатын үлесі</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">поз. 0</div>
      <div class="math-display worked-trace-math" data-tex="p(\text{Қош}) = 0.579 \;\Rightarrow\; -\ln p = 0.546"></div>
      <div class="worked-trace-note">argmax дұрыс, бірақ сенімділік 58% шамасында</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">поз. 1</div>
      <div class="math-display worked-trace-math" data-tex="p(\text{келдіңіз}) = 0.470 \;\Rightarrow\; -\ln p = 0.755"></div>
      <div class="worked-trace-note">дұрыс токенге ең үлкен ықтималдық берілген</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">поз. 2</div>
      <div class="math-display worked-trace-math" data-tex="p(\text{END}) = 0.377 \;\Rightarrow\; -\ln p = 0.976"></div>
      <div class="worked-trace-note">үш позицияның ең әлсізі</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">қорытынды</div>
      <div class="math-display worked-trace-math" data-tex="\mathcal{L} = \tfrac{1}{3}(0.546 + 0.755 + 0.976) \approx 0.759"></div>
      <div class="worked-trace-note">үш позиция бойынша орташа</div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> модель үш сөзді де дұрыс табады, argmax барлық жерде нысанамен сәйкес келеді. Бірақ loss нөлден алыс, өйткені cross-entropy таңдаудың дұрыстығын емес, <em>сенімділікті</em> бағалайды: дұрыс токеннің 0.579 ықтималдығы әлі де елеулі айыппұл мен елеулі градиент береді. «Тапты/таппады» метрикасы бойынша мұнда жақсартатын ештеңе қалмады, ал оқыту жалғаса береді.</p>
</div>

<div class="callout-blue"><strong>Неге оқытуда argmax-пен шектелуге болмайды:</strong> максимумды таңдау сатылы функция, оның туындысы дерлік барлық жерде нөлге тең, градиент шығатын жер жоқ. Softmax пен cross-entropy тегіс баламасын береді: логиттер бойынша градиент <code>p − y</code>-ке тең, яғни «болжанған үлестірім минус дұрысы». Осы айырма декодер, cross-attention және энкодер арқылы эмбеддинг кестелеріне дейін кері таралады.</div>

<div class="callout-yellow"><strong>Іске асыру туралы:</strong> <code>W_out</code> матрицасын көбіне шығыс эмбеддингтері кестесімен байланыстырады: бұл сол бір салмақтар, тек транспонирленген (weight tying). Екеуі де сөздіктегі сөздер мен векторлардың сәйкестігін сипаттайды. Бұл тәсіл модель параметрлерінің едәуір бөлігін үнемдейді және әдетте сапаны сәл жақсартады.</div>

<p>Соңғы бөлікті қадамдап көрейік: логиттер, softmax, токен таңдау, loss және градиент қадамдары.</p>

<div class="stage" id="stageOu" tabindex="0">
  <div class="stage-figure">
<svg id="ou" viewBox="0 0 960 560" role="img" aria-label="Шығыс: трансформер схемасы, содан кейін логиттер, softmax, токен таңдау және loss">
  <style>
    #ou { font-family: Helvetica, Arial, sans-serif; }
    #ou text { fill: #111111; }
    #ou .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ou .offt { fill: #A29C92; font-size: 14px; }
    #ou .offs { fill: #A29C92; font-size: 12px; }
    #ou .is-focus .offt, #ou .is-focus .offs { font-weight: 400; }
    #ou .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ou .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ou .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ou .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ou .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ou .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ou .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ou .lbl { font-size: 15px; }
    #ou .lbl-b { font-size: 15px; font-weight: 700; }
    #ou .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ou .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ou .cap { font-size: 13px; fill: #5E5850; }
    #ou .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ou .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ou .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ou .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ou .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ou .band-y { fill: #FFF3C4; }
    #ou .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ou-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ou-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ou-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="ou-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ou-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ou-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>

  </g>
  <g data-key="dz" data-only="1"><text x="260" y="120" class="ttl">соңғы декодердің шығысы · [3, 4]</text><text x="302.0" y="142" class="cap" text-anchor="middle">x1</text><text x="392.0" y="142" class="cap" text-anchor="middle">x2</text><text x="482.0" y="142" class="cap" text-anchor="middle">x3</text><text x="572.0" y="142" class="cap" text-anchor="middle">x4</text><text x="248" y="172.0" class="lbl" text-anchor="end">pos 0</text><rect x="260" y="150" width="84" height="34" rx="4" class="cell" /><text x="302.0" y="172.0" class="num" text-anchor="middle">−0.760</text><rect x="350" y="150" width="84" height="34" rx="4" class="cell" /><text x="392.0" y="172.0" class="num" text-anchor="middle">0.587</text><rect x="440" y="150" width="84" height="34" rx="4" class="cell" /><text x="482.0" y="172.0" class="num" text-anchor="middle">−1.151</text><rect x="530" y="150" width="84" height="34" rx="4" class="cell" /><text x="572.0" y="172.0" class="num" text-anchor="middle">1.324</text><text x="248" y="212.0" class="lbl" text-anchor="end">pos 1</text><rect x="260" y="190" width="84" height="34" rx="4" class="cell" /><text x="302.0" y="212.0" class="num" text-anchor="middle">0.553</text><rect x="350" y="190" width="84" height="34" rx="4" class="cell" /><text x="392.0" y="212.0" class="num" text-anchor="middle">−0.669</text><rect x="440" y="190" width="84" height="34" rx="4" class="cell" /><text x="482.0" y="212.0" class="num" text-anchor="middle">−1.215</text><rect x="530" y="190" width="84" height="34" rx="4" class="cell" /><text x="572.0" y="212.0" class="num" text-anchor="middle">1.331</text><text x="248" y="252.0" class="lbl" text-anchor="end">pos 2</text><rect x="260" y="230" width="84" height="34" rx="4" class="cell" /><text x="302.0" y="252.0" class="num" text-anchor="middle">−0.129</text><rect x="350" y="230" width="84" height="34" rx="4" class="cell" /><text x="392.0" y="252.0" class="num" text-anchor="middle">−0.253</text><rect x="440" y="230" width="84" height="34" rx="4" class="cell" /><text x="482.0" y="252.0" class="num" text-anchor="middle">−1.196</text><rect x="530" y="230" width="84" height="34" rx="4" class="cell" /><text x="572.0" y="252.0" class="num" text-anchor="middle">1.578</text><text x="260" y="320" class="shape">[T, d] = [3, 4]  →  Linear  →  [T, |V|] = [3, 4]</text><text x="260" y="346" class="cap">оқу сөздігі: Сәлем, келдіңіз, Қош, END</text></g>
  <g data-key="lg" data-only="1"><foreignObject x="260" y="95.46" width="193" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\text{logits} = z\,W_{out} + b"></div></foreignObject><text x="315.0" y="140" class="cap" text-anchor="middle">Сәлем</text><text x="431.0" y="140" class="cap" text-anchor="middle">келдіңіз</text><text x="547.0" y="140" class="cap" text-anchor="middle">Қош</text><text x="663.0" y="140" class="cap" text-anchor="middle">END</text><text x="248" y="178.0" class="lbl" text-anchor="end">pos 0</text><rect x="260" y="150" width="110" height="46" rx="4" class="cell"/><text x="315.0" y="178.0" class="num" text-anchor="middle">0.000</text><rect x="376" y="150" width="110" height="46" rx="4" class="cell"/><text x="431.0" y="178.0" class="num" text-anchor="middle">−0.743</text><rect x="492" y="150" width="110" height="46" rx="4" class="cell"/><text x="547.0" y="178.0" class="num" text-anchor="middle">1.271</text><rect x="608" y="150" width="110" height="46" rx="4" class="cell"/><text x="663.0" y="178.0" class="num" text-anchor="middle">0.107</text><text x="248" y="230.0" class="lbl" text-anchor="end">pos 1</text><rect x="260" y="202" width="110" height="46" rx="4" class="cell"/><text x="315.0" y="230.0" class="num" text-anchor="middle">0.000</text><rect x="376" y="202" width="110" height="46" rx="4" class="cell"/><text x="431.0" y="230.0" class="num" text-anchor="middle">1.056</text><rect x="492" y="202" width="110" height="46" rx="4" class="cell"/><text x="547.0" y="230.0" class="num" text-anchor="middle">−0.922</text><rect x="608" y="202" width="110" height="46" rx="4" class="cell"/><text x="663.0" y="230.0" class="num" text-anchor="middle">0.610</text><text x="248" y="282.0" class="lbl" text-anchor="end">pos 2</text><rect x="260" y="254" width="110" height="46" rx="4" class="cell"/><text x="315.0" y="282.0" class="num" text-anchor="middle">0.000</text><rect x="376" y="254" width="110" height="46" rx="4" class="cell"/><text x="431.0" y="282.0" class="num" text-anchor="middle">0.287</text><rect x="492" y="254" width="110" height="46" rx="4" class="cell"/><text x="547.0" y="282.0" class="num" text-anchor="middle">0.052</text><rect x="608" y="254" width="110" height="46" rx="4" class="cell"/><text x="663.0" y="282.0" class="num" text-anchor="middle">0.717</text><rect x="489" y="147" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="373" y="199" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="605" y="251" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><text x="260" y="330" class="cap">нақты сандар: теріс болуы мүмкін, бұл әлі ықтималдық емес · сары жақтау: нысана</text></g>
  <g data-key="pr" data-only="1"><text x="260" y="116" class="ttl">әр жолға softmax · қосынды = 1</text><text x="315.0" y="140" class="cap" text-anchor="middle">Сәлем</text><text x="431.0" y="140" class="cap" text-anchor="middle">келдіңіз</text><text x="547.0" y="140" class="cap" text-anchor="middle">Қош</text><text x="663.0" y="140" class="cap" text-anchor="middle">END</text><text x="248" y="178.0" class="lbl" text-anchor="end">pos 0</text><rect x="260" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.19" stroke="#E4E1D7"/><text x="315.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">16.3%</text><rect x="376" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.12" stroke="#E4E1D7"/><text x="431.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">7.7%</text><rect x="492" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.52" stroke="#E4E1D7"/><text x="547.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">57.9%</text><rect x="608" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.20" stroke="#E4E1D7"/><text x="663.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">18.1%</text><text x="248" y="230.0" class="lbl" text-anchor="end">pos 1</text><rect x="260" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.19" stroke="#E4E1D7"/><text x="315.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">16.4%</text><rect x="376" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.44" stroke="#E4E1D7"/><text x="431.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">47.0%</text><rect x="492" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.11" stroke="#E4E1D7"/><text x="547.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">6.5%</text><rect x="608" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.30" stroke="#E4E1D7"/><text x="663.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">30.1%</text><text x="248" y="282.0" class="lbl" text-anchor="end">pos 2</text><rect x="260" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.21" stroke="#E4E1D7"/><text x="315.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">18.4%</text><rect x="376" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.26" stroke="#E4E1D7"/><text x="431.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">24.5%</text><rect x="492" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.22" stroke="#E4E1D7"/><text x="547.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">19.4%</text><rect x="608" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.36" stroke="#E4E1D7"/><text x="663.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">37.7%</text><rect x="489" y="147" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="373" y="199" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="605" y="251" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/></g>
  <g data-key="pk" data-only="1"><text x="200" y="360" class="ttl">әр жолдың argmax-ы → сөз</text><rect x="200" y="376" width="190" height="54" rx="8" class="bg"/><text x="295" y="400" class="lbl-b" text-anchor="middle">pos 0: Қош</text><text x="295" y="420" class="cap" text-anchor="middle">57.9% · нысанамен сәйкес</text><rect x="410" y="376" width="190" height="54" rx="8" class="bg"/><text x="505" y="400" class="lbl-b" text-anchor="middle">pos 1: келдіңіз</text><text x="505" y="420" class="cap" text-anchor="middle">47.0% · нысанамен сәйкес</text><rect x="620" y="376" width="190" height="54" rx="8" class="bg"/><text x="715" y="400" class="lbl-b" text-anchor="middle">pos 2: END</text><text x="715" y="420" class="cap" text-anchor="middle">37.7% · нысанамен сәйкес</text><text x="200" y="466" class="cap">инференсте таңдалған токен декодер кірісіне қосылады, қадам END шыққанша қайталанады</text></g>
  <g data-key="ce" data-only="1"><foreignObject x="170" y="79.46" width="376" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>дұрыс сөз ықтималдығы, айыппұлы <span data-tex="-\ln p"></span></span></div></foreignObject><text x="156" y="145" class="lbl" text-anchor="end">Қош</text><rect x="170" y="120" width="400" height="36" rx="4" fill="#F4F3EF"/><rect x="170" y="120" width="231.7" height="36" rx="4" class="bg"/><text x="411.7" y="144" class="lbl-b">57.9%</text><foreignObject x="600" y="123.46" width="116" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="-\ln p = 0.546"></div></foreignObject><text x="156" y="205" class="lbl" text-anchor="end">келдіңіз</text><rect x="170" y="180" width="400" height="36" rx="4" fill="#F4F3EF"/><rect x="170" y="180" width="188.1" height="36" rx="4" class="bg"/><text x="368.1" y="204" class="lbl-b">47.0%</text><foreignObject x="600" y="183.46" width="116" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="-\ln p = 0.755"></div></foreignObject><text x="156" y="265" class="lbl" text-anchor="end">END</text><rect x="170" y="240" width="400" height="36" rx="4" fill="#F4F3EF"/><rect x="170" y="240" width="150.8" height="36" rx="4" class="bg"/><text x="330.8" y="264" class="lbl-b">37.7%</text><foreignObject x="600" y="243.46" width="116" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="-\ln p = 0.976"></div></foreignObject><foreignObject x="170" y="315.38" width="351" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:700" data-tex="\mathcal{L} = (0.546 + 0.755 + 0.976)/3 = 0.759"></div></foreignObject><text x="170" y="370" class="cap">үш argmax та дұрыс, бірақ loss нөлден алыс: cross-entropy сенімсіздікке айып салады</text></g>
  <g data-key="tr" data-only="1"><foreignObject x="120" y="79.46" width="531" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>логиттер градиенті: <span data-tex="p - y"></span> · 0.25 қадамы тек <span data-tex="W_{out}"></span> мен <span data-tex="b"></span> мәндерін жаңартады</span></div></foreignObject><text x="120" y="140" class="cap">қадам</text><text x="250" y="140" class="cap">loss</text><text x="400" y="140" class="cap">p(Қош)</text><text x="560" y="140" class="cap">p(келдіңіз)</text><text x="740" y="140" class="cap">p(END)</text><line x1="120" x2="880" y1="150" y2="150" stroke="#E4E1D7"/><text x="120" y="176" class="num">0</text><text x="250" y="176" class="num" style="font-weight:700">0.759</text><text x="400" y="176" class="num">57.9%</text><text x="560" y="176" class="num">47.0%</text><text x="740" y="176" class="num">37.7%</text><line x1="120" x2="880" y1="194" y2="194" stroke="#E4E1D7"/><text x="120" y="220" class="num">1</text><text x="250" y="220" class="num" style="font-weight:700">0.706</text><text x="400" y="220" class="num">60.7%</text><text x="560" y="220" class="num">49.9%</text><text x="740" y="220" class="num">39.7%</text><line x1="120" x2="880" y1="238" y2="238" stroke="#E4E1D7"/><text x="120" y="264" class="num">10</text><text x="250" y="264" class="num" style="font-weight:700">0.527</text><text x="400" y="264" class="num">70.9%</text><text x="560" y="264" class="num">61.1%</text><text x="740" y="264" class="num">47.6%</text><line x1="120" x2="880" y1="282" y2="282" stroke="#E4E1D7"/><text x="120" y="308" class="num">50</text><text x="250" y="308" class="num" style="font-weight:700">0.323</text><text x="400" y="308" class="num">82.3%</text><text x="560" y="308" class="num">74.6%</text><text x="740" y="308" class="num">61.9%</text><text x="120" y="380" class="cap">толық модельде сол p − y сигналы декодер, cross-attention, энкодер арқылы эмбеддинг кестелеріне дейін кері кетеді</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">1-қадам · трансформердің қай жеріндеміз</div>
      <h4>Соңғы қадам: сөздікке проекция</h4>
      <p>Декодерлер стегінің үстіндегі Linear + Softmax бөлектелген. Ені <code>d_model</code> болатын ағын мұнда алғаш рет қайтадан сөздерге айналады.</p>
    </div>
    <div class="step-panel" data-on="dz" data-focus="dz">
      <div class="step-kicker">2-қадам · кіріс</div>
      <h4>Аударманың әр позициясына бір вектордан</h4>
      <p>Соңғы декодер <code>[3, 4]</code> матрицасын берді. Бір W_out матрицасы әр жолды |V| бағаға айналдырады.</p>
    </div>
    <div class="step-panel" data-on="lg" data-focus="lg">
      <div class="step-kicker">3-қадам · Linear</div>
      <h4>Логиттер: әр сөзге бір саннан</h4>
      <p>Әр позиция үшін төрт баға аламыз. Олар теріс болуы мүмкін және қосындысы 1 емес, оларды тек softmax ықтималдыққа айналдырады.</p>
    </div>
    <div class="step-panel" data-on="pr" data-focus="pr">
      <div class="step-kicker">4-қадам · Softmax</div>
      <h4>Тәуелсіз үш үлестірім</h4>
      <p>Softmax әр жолға бөлек қолданылады: мәндер теріс емес және қосындысы 1.</p>
    </div>
    <div class="step-panel" data-on="pr pk" data-focus="pk">
      <div class="step-kicker">5-қадам · токен таңдау</div>
      <h4>argmax үлестірімді сөзге айналдырады</h4>
      <p>Үш позицияның бәрінде максимум дұрыс сөзге келеді. Инференсте таңдау әр қадамда бір токеннен жасалады: argmax, іріктеу немесе beam search.</p>
    </div>
    <div class="step-panel" data-on="ce" data-focus="ce">
      <div class="step-kicker">6-қадам · cross-entropy</div>
      <h4>Сенімсіздік үшін айыппұл</h4>
      <p>One-hot нысана үшін позицияның loss-ы дұрыс сөздің <code>−ln p</code> мәніне тең. Орташа loss 0.759: таңдау дұрыс, бірақ 58%, 47% және 38% ықтималдықтары бірден әлі алыс.</p>
    </div>
    <div class="step-panel" data-on="tr" data-focus="tr">
      <div class="step-kicker">7-қадам · оқыту қадамы</div>
      <h4>p − y градиенті салмақтарды жылжытады</h4>
      <p>Логиттер бойынша градиент «болжанған минус дұрыс» айырмасына тең. Бір қадамның өзі loss-ты 0.706-ға, ал 50 қадам 0.323-ке дейін төмендетеді: дұрыс сөздердің ықтималдықтары өседі.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Негізгі ой:</strong> инференсте үлестірім келесі токенді таңдауға қолданылады. Оқытуда loss шығыс қабатына, ал толық модельде алдыңғы барлық блокқа градиент береді.</div>

<hr>

<h2 id="summary">11-тарау. Бүкіл архитектура бір тізбекте</h2>

<p>Он тараудан кейін бүкіл жолды бес ірі кезеңге жинауға болады: Token IDs → Embedding, + Position Encoding, Encoder + Attention, Decoder + Cross-Attention және Linear → Softmax → Token. Төмендегі интерактивте схема жоғалмайды, ол осы кезеңдер бойынша жанады.</p>

<p>Деректердің пішіні бұл жолда екі-ақ рет өзгереді: кірісте, бүтін ID-лер ені <code>d_model</code> болатын векторларға айналғанда, және ең соңында, вектор сөздікке проекцияланғанда. Осы екі нүктенің арасында ағын бір <code>[B, L, d]</code> пішінін сақтайды, сондықтан блоктардан кез келген тереңдікте стек жинауға болады.</p>

<div class="stage" id="stageSm" tabindex="0">
  <div class="stage-figure">
<svg id="sm" viewBox="0 0 960 560" role="img" aria-label="Бүкіл архитектура: трансформер блоктары кезең-кезеңімен бөлектеледі">
  <style>
    #sm { font-family: Helvetica, Arial, sans-serif; }
    #sm text { fill: #111111; }
    #sm .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #sm .offt { fill: #A29C92; font-size: 14px; }
    #sm .offs { fill: #A29C92; font-size: 12px; }
    #sm .is-focus .offt, #sm .is-focus .offs { font-weight: 400; }
    #sm .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #sm .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #sm .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #sm .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #sm .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #sm .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #sm .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #sm .lbl { font-size: 15px; }
    #sm .lbl-b { font-size: 15px; font-weight: 700; }
    #sm .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #sm .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #sm .cap { font-size: 13px; fill: #5E5850; }
    #sm .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #sm .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #sm .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #sm .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #sm .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #sm .band-y { fill: #FFF3C4; }
    #sm .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="sm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="sm-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="sm-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="sm-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#sm-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#sm-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="h1" data-only="1">
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>

  </g>
  <g data-key="h2" data-only="1">
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>

  </g>
  <g data-key="h3" data-only="1">
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h4" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#sm-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h5" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#sm-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>

  </g>
  <g data-key="h6" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#sm-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>
<text x="228" y="482" class="cap" style="fill:#245A98;font-weight:700" text-anchor="end">[B, L]</text><text x="228" y="416" class="cap" style="fill:#245A98;font-weight:700" text-anchor="end">[B, L, d]</text><text x="228" y="170" class="cap" style="fill:#245A98;font-weight:700" text-anchor="end">[B, L, d]</text><text x="760" y="482" class="cap" style="fill:#245A98;font-weight:700">[B, T]</text><text x="760" y="92" class="cap" style="fill:#245A98;font-weight:700">[B, T, d]</text><text x="742" y="30" class="cap" style="fill:#4d7a14;font-weight:700">[B, T, |V|]</text>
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
    <div class="step-panel" data-on="arch h1" data-focus="h1">
      <div class="step-kicker">1-кезең · 1, 3-тараулар</div>
      <h4>Token IDs → Embedding</h4>
      <p>Бүтін ID-лер екі кестенің жолдарын таңдайды: энкодер үшін бастапқы тілдің, жылжытылған аударма үшін аударма тілінің кестесі. Пішін алғаш рет өзгереді: <code>[B, L]</code> → <code>[B, L, d]</code>.</p>
    </div>
    <div class="step-panel" data-on="arch h2" data-focus="h2">
      <div class="step-kicker">2-кезең · 2, 4-тараулар</div>
      <h4>+ Position Encoding</h4>
      <p>Әр векторға оның позициясының коды қосылады. Ені өзгермейді, сандарда рет пайда болды.</p>
    </div>
    <div class="step-panel" data-on="arch h3" data-focus="h3">
      <div class="step-kicker">3-кезең · 5–7-тараулар</div>
      <h4>Encoder + Attention</h4>
      <p>Self-attention түпнұсқаның позицияларын араластырады, Feed Forward әрқайсысын бөлек қайта есептейді; N қабат <span class="math-inline" data-tex="H^N"></span> жадын береді.</p>
    </div>
    <div class="step-panel" data-on="arch h4" data-focus="h4">
      <div class="step-kicker">4-кезең · 8, 9-тараулар</div>
      <h4>Decoder + Cross-Attention</h4>
      <p>Masked self-attention айтылып қойғанға, cross-attention энкодер жадына қарайды. Кімнің кіммен араласа алатынын маскалар шешеді.</p>
    </div>
    <div class="step-panel" data-on="arch h5" data-focus="h5">
      <div class="step-kicker">5-кезең · 10-тарау</div>
      <h4>Linear → Softmax → Token</h4>
      <p>Декодер векторы сөздікке проекцияланады, softmax үлестірім береді, оқытуда cross-entropy <code>p − y</code> градиентін береді.</p>
    </div>
    <div class="step-panel" data-on="arch h6" data-focus="h6">
      <div class="step-kicker">Қорытынды · пішіндер</div>
      <h4>Пішін екі-ақ рет өзгереді</h4>
      <p>Кірісте ID-лер векторларға, шығыста векторлар сөздік бағаларына айналады. Осы нүктелердің арасында ағын бір <code>[B, L, d]</code> пішінін сақтайды, сондықтан блоктардан кез келген тереңдікте стек жиналады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout"><strong>Қорытынды:</strong> Transformer бүкіл негізгі жолда векторлар тізбегін сақтайды. Attention ақпаратты позициялар арасында араластырады, маскалар рұқсат етілген байланыстарды шектейді, ал соңғы Linear + Softmax ішкі көріністі сөздік кеңістігіне қайтарады.</div>

<hr>

<h2 id="pytorch">12-тарау. PyTorch-та іске асыру</h2>

<p>Енді сол архитектураны кодпен жинаймыз. <code>nn.Transformer</code> да, дайын <code>F.scaled_dot_product_attention</code> да қолданылмайды: схеманың әр блогына бірнеше жолдық бөлек класс сәйкес келеді, әр жолды мақала тарауымен салыстыруға болады. Бүкіл код шамамен 250 жолдық бір <code>transformer.py</code> файлына сыяды. Қасында үш скрипт бар: оқу мысалын оқыту, сандарды мақаламен салыстыру және архитектура қасиеттерін тексеру.</p>

<p>Кодты алдыңғы тараулар сияқты оқыған ыңғайлы: тензор пішінін қадағалаңыз. Код түсініктемелерінде ол барлық жерде жазылған: <code>B</code> батч, <code>L</code> мен <code>T</code> түпнұсқа мен аударма ұзындықтары, <code>d</code> дегені <code>d_model</code>, <code>h</code> бастар саны, <code>V</code> сөздік. Алдымен схеманың қай блогына қай класс жауап беретінін көрейік.</p>

<div class="stage" id="stagePt" tabindex="0">
  <div class="stage-figure">
<svg id="pt" viewBox="0 0 960 560" role="img" aria-label="Іске асыру: трансформер блоктарына PyTorch-тың қай кластары сәйкес келеді">
  <style>
    #pt { font-family: Helvetica, Arial, sans-serif; }
    #pt text { fill: #111111; }
    #pt .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #pt .offt { fill: #A29C92; font-size: 14px; }
    #pt .offs { fill: #A29C92; font-size: 12px; }
    #pt .is-focus .offt, #pt .is-focus .offs { font-weight: 400; }
    #pt .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #pt .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #pt .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #pt .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #pt .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #pt .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #pt .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #pt .lbl { font-size: 15px; }
    #pt .lbl-b { font-size: 15px; font-weight: 700; }
    #pt .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #pt .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #pt .cap { font-size: 13px; fill: #5E5850; }
    #pt .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #pt .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #pt .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #pt .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #pt .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #pt .band-y { fill: #FFF3C4; }
    #pt .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="pt-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="pt-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="pt-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="pt-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#pt-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#pt-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Энкодер</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Декодер</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">келесі токеннің ықтималдықтары</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; Қош келдіңіз</text><text x="330" y="540" class="cap" text-anchor="middle">бастапқы сөйлем</text><text x="630" y="540" class="cap" text-anchor="middle">оңға жылжытылған аударма</text>
  </g>
  <g data-key="c1" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">TokenEmbedding</text><foreignObject x="40" y="46.82" width="164" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>nn.Embedding × <span data-tex="\sqrt{d}"></span></span></div></foreignObject>
  </g>
  <g data-key="c2" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">PositionalEncoding</text><text x="40" y="66" class="cap">register_buffer("pe")</text>
  </g>
  <g data-key="c3" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">MultiHeadAttention</text><text x="40" y="66" class="cap">ішінде scaled_dot_product_attention</text>
  </g>
  <g data-key="c4" data-only="1">
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">FeedForward</text><text x="40" y="66" class="cap">Linear → ReLU → Linear</text>
  </g>
  <g data-key="c5" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">AddNorm</text><text x="40" y="66" class="cap">LayerNorm(x + sublayer(x))</text>
  </g>
  <g data-key="c6" data-only="1">
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">EncoderLayer × N = Encoder</text><text x="40" y="66" class="cap">nn.ModuleList</text>
  </g>
  <g data-key="c7" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#pt-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="H^N"></span> жады</span></div></foreignObject>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">DecoderLayer × N = Decoder</text><text x="40" y="66" class="cap">self_attn, cross_attn, ff</text>
  </g>
  <g data-key="c8" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">Transformer.generator</text><text x="40" y="66" class="cap">nn.Linear(d, V), weight tying</text>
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
    <div class="step-panel" data-on="arch c1" data-focus="c1">
      <div class="step-kicker">1-қадам · 1-тарау</div>
      <h4>Екі эмбеддинг кестесі</h4>
      <p>Бір класс, екі дана: <code>src_embed</code> және <code>tgt_embed</code>. Пішін <code>[B, L] → [B, L, d]</code>.</p>
    </div>
    <div class="step-panel" data-on="arch c2" data-focus="c2">
      <div class="step-kicker">2-қадам · 2-тарау</div>
      <h4>Позициялық код параметр емес, буфер ретінде сақталады</h4>
      <p>PE матрицасы конструкторда бір рет есептеліп, buffer ретінде тіркеледі: модельмен бірге сақталады, бірақ оқытылмайды.</p>
    </div>
    <div class="step-panel" data-on="arch c3" data-focus="c3">
      <div class="step-kicker">3-қадам · 6–7-тараулар</div>
      <h4>Зейіннің үш блогына бір класс</h4>
      <p>Self-attention, masked self-attention және cross-attention: бір <code>MultiHeadAttention</code> класының үш данасы. Тек <code>query, key, value, mask</code> аргументтері әртүрлі.</p>
    </div>
    <div class="step-panel" data-on="arch c4" data-focus="c4">
      <div class="step-kicker">4-қадам · 5-тарау</div>
      <h4>Позициялық желі</h4>
      <p>ReLU бар екі <code>nn.Linear</code>. <code>[B, L, d]</code> тензорына тұтас, соңғы ось бойынша, яғни әр позицияға бөлек қолданылады.</p>
    </div>
    <div class="step-panel" data-on="arch c5" data-focus="c5">
      <div class="step-kicker">5-қадам · 5-тарау</div>
      <h4>Әр ішкі қабаттың қаптамасы</h4>
      <p><code>AddNorm</code> ішкі қабатты функция ретінде қабылдап, residual мен LayerNorm жасайды. <code>pre_ln</code> жалаушасы қазіргі ретке ауыстырады.</p>
    </div>
    <div class="step-panel" data-on="arch c6" data-focus="c6">
      <div class="step-kicker">6-қадам · 5-тарау</div>
      <h4>Энкодер қабаты және стек</h4>
      <p>Қабатта екі <code>AddNorm</code> ішінде екі ішкі қабат бар. Стек салмақтары тәуелсіз N қабаттан тұратын <code>nn.ModuleList</code> ретінде жиналған.</p>
    </div>
    <div class="step-panel" data-on="arch c7" data-focus="c7">
      <div class="step-kicker">7-қадам · 8–9-тараулар</div>
      <h4>Декодер қабаты және стек</h4>
      <p>Үш ішкі қабат; cross-attention-ге энкодер жады беріледі. Маскалар <code>Transformer.decode</code> ішінде жиналады.</p>
    </div>
    <div class="step-panel" data-on="arch c8" data-focus="c8">
      <div class="step-kicker">8-қадам · 10-тарау</div>
      <h4>Сөздікке проекция</h4>
      <p>Бір <code>nn.Linear</code>; модельге softmax керек емес: оқытуда оны <code>F.cross_entropy</code> жасайды, ал инференске argmax жеткілікті.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Бірінші қадам блоктың трансформердің қай жерінде тұрғанын көрсетеді. ← → пернелері көрініс фокуста болғанда жұмыс істейді.</p>

<div class="callout-blue"><strong>Кластар неге мұнша аз:</strong> схеманың барлық блогы бес негізгі кластан жиналған: <code>TokenEmbedding</code>, <code>PositionalEncoding</code>, <code>MultiHeadAttention</code>, <code>FeedForward</code>, <code>AddNorm</code>; қалған кластар тек соларды қосады. Себебі зейінді үш орында да бір <code>MultiHeadAttention</code> есептейді, ал Add &amp; Norm барлық жерде бір қаптама.</div>

<h3>Кіріс: эмбеддингтер және позициялық код</h3>

<p>Эмбеддинг мұнда кәдімгі <code>nn.Embedding</code>, яғни жолы ID бойынша ізделетін <code>[V, d]</code> кестесі. Түпнұсқа мақалада эмбеддингтердің масштабы позициялық кодпен шамалас болуы үшін оның шығысы <span class="math-inline" data-tex="\sqrt{d_{model}}"></span> мәніне көбейтіледі (1–4-тараулардың оқу сандарында бұл көбейткіш болған жоқ). Позициялық код бір рет есептеліп, buffer ретінде тіркеледі.</p>

```python
class TokenEmbedding(nn.Module):
    """ID → пішіні [V, d] болатын үйретілетін E кестесінің жолы."""

    def __init__(self, vocab_size: int, d_model: int, scale: bool = True):
        super().__init__()
        self.table = nn.Embedding(vocab_size, d_model)
        # Түпнұсқа мақалада эмбеддингтер √d_model-ге көбейтіледі, сонда масштабы
        # позициялық кодпен шамалас болады. Мақаланың оқу сандарында бұл жоқ.
        self.scale = math.sqrt(d_model) if scale else 1.0

    def forward(self, ids: torch.Tensor) -> torch.Tensor:  # [B, L] -> [B, L, d]
        return self.table(ids) * self.scale
```

```python
class PositionalEncoding(nn.Module):
    """Синусоидалық код: PE(pos, 2i) = sin(pos / 10000^(2i/d)), PE(pos, 2i+1) = cos(...)."""

    def __init__(self, d_model: int, max_len: int = 512, dropout: float = 0.0):
        super().__init__()
        pos = torch.arange(max_len).unsqueeze(1)                        # [max_len, 1]
        freq = torch.pow(10000.0, -torch.arange(0, d_model, 2) / d_model)  # [d/2]
        pe = torch.zeros(max_len, d_model)
        pe[:, 0::2] = torch.sin(pos * freq)
        pe[:, 1::2] = torch.cos(pos * freq)
        # buffer: модельмен бірге сақталады, бірақ оқытылмайды
        self.register_buffer("pe", pe)
        self.dropout = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:  # [B, L, d] -> [B, L, d]
        # PE[:L] пішіні [L, d], батч бойынша таратылады (broadcast, 3-тарау)
        return self.dropout(x + self.pe[: x.size(1)])
```

<h3>Scaled Dot-Product Attention</h3>

<p>6-тараудың схемасындағы бес операция бес жолға сыяды. Маска бульдік: <code>True</code> жұпқа рұқсат берілгенін білдіреді; <code>masked_fill</code> softmax-қа дейін тыйым салынған ұяшықтарға −∞ қояды. Broadcast арқасында бір функция <code>[B, 1, 1, L]</code> маскасымен де (PAD), <code>[1, 1, T, T]</code> маскасымен де (себептік) жұмыс істейді.</p>

```python
def scaled_dot_product_attention(q, k, v, mask=None):
    """
    q: [B, h, Lq, d_k]   k, v: [B, h, Lk, d_k]
    mask: bool, [B, h, Lq, Lk] пішініне broadcast; True: байланысқа рұқсат
    """
    d_k = q.size(-1)
    scores = q @ k.transpose(-2, -1)          # MatMul   -> [B, h, Lq, Lk]
    scores = scores / math.sqrt(d_k)          # Scale
    if mask is not None:                      # Mask (opt.): softmax-қа дейін −∞
        scores = scores.masked_fill(~mask, float("-inf"))
    weights = scores.softmax(dim=-1)          # кілттер бойынша SoftMax, жол қосындысы 1
    return weights @ v, weights               # V-мен MatMul -> [B, h, Lq, d_k]
```

<h3>Multi-Head Attention</h3>

<p>Іске асыруда h бөлек проекция жасалмайды: <code>[d, d_k]</code> пішінді h матрица бір <code>nn.Linear(d, d)</code> ретінде сақталады, ал бастар осьтердің орнын ауыстыру арқылы алынады: <code>[B, L, d] → [B, L, h, d_k] → [B, h, L, d_k]</code>. Барлық бас бір матрицалық көбейтумен, 7-тарауда айтылғандай параллель есептеледі. Concat кері ауыстыру жасайды, одан кейін <code>W_o</code> келеді.</p>

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.0):
        super().__init__()
        assert d_model % n_heads == 0, "d_model бастар санына бөлінуі керек"
        self.h, self.d_k = n_heads, d_model // n_heads
        # Бір Linear [d, d] = шығысы бойынша жалғанған h проекция [d, d_k]
        self.w_q = nn.Linear(d_model, d_model)
        self.w_k = nn.Linear(d_model, d_model)
        self.w_v = nn.Linear(d_model, d_model)
        self.w_o = nn.Linear(d_model, d_model)
        self.dropout = nn.Dropout(dropout)
        self.weights = None  # соңғы зейін салмақтары, визуализация үшін

    def _split(self, x):  # [B, L, d] -> [B, h, L, d_k]
        B, L, _ = x.shape
        return x.view(B, L, self.h, self.d_k).transpose(1, 2)

    def forward(self, query, key, value, mask=None):
        # self-attention: query = key = value = x;  cross: query = декодер, key = value = жад
        q = self._split(self.w_q(query))
        k = self._split(self.w_k(key))
        v = self._split(self.w_v(value))
        z, self.weights = scaled_dot_product_attention(q, k, v, mask)  # [B, h, Lq, d_k]
        B, _, Lq, _ = z.shape
        z = z.transpose(1, 2).contiguous().view(B, Lq, self.h * self.d_k)  # Concat -> [B, Lq, d]
        return self.dropout(self.w_o(z))                                    # Wᴼ     -> [B, Lq, d]
```

<h3>Feed Forward және Add &amp; Norm</h3>

<p>PyTorch-та <code>nn.Linear</code> соңғы оське әсер етеді, сондықтан Feed Forward циклсіз және ауыстырусыз әр позицияға өзінен-өзі бөлек қолданылады. <code>AddNorm</code> ішкі қабатты функция ретінде алады: бір қаптама маскалары бар зейінге де, Feed Forward-қа да жарайды.</p>

```python
class FeedForward(nn.Module):
    """FFN(y) = max(0, yW₁ + b₁)W₂ + b₂, әр позиция үшін бөлек, d -> d_ff -> d."""

    def __init__(self, d_model: int, d_ff: int, dropout: float = 0.0):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(d_model, d_ff), nn.ReLU(), nn.Dropout(dropout), nn.Linear(d_ff, d_model)
        )

    def forward(self, x):  # [B, L, d] -> [B, L, d]
        return self.net(x)
```

```python
class AddNorm(nn.Module):
    """Post-LN, түпнұсқадағыдай: LayerNorm(x + Sublayer(x)).
    pre_ln=True қазіргі нұсқаны береді: x + Sublayer(LayerNorm(x))."""

    def __init__(self, d_model: int, dropout: float = 0.0, pre_ln: bool = False):
        super().__init__()
        self.norm = nn.LayerNorm(d_model)  # γ, β: ұзындығы d болатын үйретілетін векторлар
        self.dropout = nn.Dropout(dropout)
        self.pre_ln = pre_ln

    def forward(self, x, sublayer):
        if self.pre_ln:
            return x + self.dropout(sublayer(self.norm(x)))
        return self.norm(x + self.dropout(sublayer(x)))
```

<h3>Қабаттар және стектер</h3>

<p>Энкодер қабатында қатарынан екі <code>AddNorm</code> бар. Декодер қабатында олар үшеу, екіншісінде сұраныс декодерден, ал кілттер мен мәндер <code>memory</code>-ден келеді. Стек <code>nn.ModuleList</code> ретінде жиналған: әр қабат жаңадан жасалады, сондықтан бәрінің салмақтары бөлек.</p>

```python
class EncoderLayer(nn.Module):
    """Екі ішкі қабат: self-attention және Feed Forward, әрқайсысы Add & Norm ішінде."""

    def __init__(self, d_model, n_heads, d_ff, dropout=0.0, pre_ln=False):
        super().__init__()
        self.self_attn = MultiHeadAttention(d_model, n_heads, dropout)
        self.ff = FeedForward(d_model, d_ff, dropout)
        self.add_norm1 = AddNorm(d_model, dropout, pre_ln)
        self.add_norm2 = AddNorm(d_model, dropout, pre_ln)

    def forward(self, x, src_mask):  # [B, L, d] -> [B, L, d]
        x = self.add_norm1(x, lambda y: self.self_attn(y, y, y, src_mask))
        return self.add_norm2(x, self.ff)
```

```python
class DecoderLayer(nn.Module):
    """Үш ішкі қабат: masked self-attention, жадқа cross-attention, Feed Forward."""

    def __init__(self, d_model, n_heads, d_ff, dropout=0.0, pre_ln=False):
        super().__init__()
        self.self_attn = MultiHeadAttention(d_model, n_heads, dropout)
        self.cross_attn = MultiHeadAttention(d_model, n_heads, dropout)
        self.ff = FeedForward(d_model, d_ff, dropout)
        self.add_norm1 = AddNorm(d_model, dropout, pre_ln)
        self.add_norm2 = AddNorm(d_model, dropout, pre_ln)
        self.add_norm3 = AddNorm(d_model, dropout, pre_ln)

    def forward(self, y, memory, tgt_mask, src_mask):  # y: [B, T, d], memory: [B, L, d]
        # «мен не айтып қойдым»: Q, K, V аудармадан, болашақ жабық
        y = self.add_norm1(y, lambda t: self.self_attn(t, t, t, tgt_mask))
        # «түпнұсқада не болды»: Q декодерден, K мен V энкодер жадынан
        y = self.add_norm2(y, lambda t: self.cross_attn(t, memory, memory, src_mask))
        return self.add_norm3(y, self.ff)  # -> [B, T, d]
```

```python
class Encoder(nn.Module):
    def __init__(self, n_layers, d_model, n_heads, d_ff, dropout=0.0, pre_ln=False):
        super().__init__()
        # Құрылысы бірдей, бірақ салмақтары тәуелсіз N қабат
        self.layers = nn.ModuleList(
            EncoderLayer(d_model, n_heads, d_ff, dropout, pre_ln) for _ in range(n_layers)
        )
        # Pre-LN-де стектен кейін соңғы нормалау керек
        self.final_norm = nn.LayerNorm(d_model) if pre_ln else nn.Identity()

    def forward(self, x, src_mask):  # -> Hᴺ жады: [B, L, d]
        for layer in self.layers:
            x = layer(x, src_mask)
        return self.final_norm(x)
```

<h3>Маскалар</h3>

<p>8-тараудағы екі функция. Пішіндер маска көшірмесіз <code>[B, h, T, L]</code> пішініне дейін кеңейетіндей таңдалған. Декодердің masked self-attention-і үшін екі маска <code>&amp;</code> арқылы біріктіріледі: кілт PAD болмаса <em>және</em> болашақтан болмаса ғана жұпқа рұқсат беріледі.</p>

```python
def make_pad_mask(ids: torch.Tensor, pad_id: int) -> torch.Tensor:
    """[B, L] -> [B, 1, 1, L]: кілт PAD емес, нағыз токен болған жерде True."""
    return (ids != pad_id)[:, None, None, :]
```

```python
def make_causal_mask(T: int, device=None) -> torch.Tensor:
    """[1, 1, T, T]: төменгі үшбұрыш, позиция өзін және сол жақтағының бәрін көреді."""
    return torch.tril(torch.ones(T, T, dtype=torch.bool, device=device))[None, None]
```

<h3>Модель тұтас</h3>

<p><code>encode</code> пен <code>decode</code> бөлек, өйткені инференсте энкодер бір рет, ал декодер генерацияның әр қадамында шақырылады. <code>generator</code> логиттерді қайтарады; модель ішінде softmax керек емес, оны <code>F.cross_entropy</code> жасайды. <code>tie_weights</code> жалаушасы 10-тараудағы weight tying тәсілін қосады: <code>W_out</code> мен Output Embedding кестесі бір тензорға айналады.</p>

```python
class Transformer(nn.Module):
    def __init__(self, src_vocab, tgt_vocab, d_model=512, n_heads=8, n_layers=6, d_ff=2048,
                 dropout=0.1, pad_id=0, max_len=512, pre_ln=False, tie_weights=True):
        super().__init__()
        self.pad_id = pad_id
        self.src_embed = TokenEmbedding(src_vocab, d_model)   # Input Embedding
        self.tgt_embed = TokenEmbedding(tgt_vocab, d_model)   # Output Embedding
        self.pos = PositionalEncoding(d_model, max_len, dropout)
        self.encoder = Encoder(n_layers, d_model, n_heads, d_ff, dropout, pre_ln)
        self.decoder = Decoder(n_layers, d_model, n_heads, d_ff, dropout, pre_ln)
        self.generator = nn.Linear(d_model, tgt_vocab)         # W_out: [d, V]
        if tie_weights:  # weight tying: W_out деген транспонирленген Output Embedding кестесі
            self.generator.weight = self.tgt_embed.table.weight
        for p in self.parameters():
            if p.dim() > 1:
                nn.init.xavier_uniform_(p)

    def encode(self, src):                                    # [B, L] -> [B, L, d]
        src_mask = make_pad_mask(src, self.pad_id)
        return self.encoder(self.pos(self.src_embed(src)), src_mask), src_mask

    def decode(self, tgt_in, memory, src_mask):               # [B, T] -> [B, T, V]
        T = tgt_in.size(1)
        tgt_mask = make_pad_mask(tgt_in, self.pad_id) & make_causal_mask(T, tgt_in.device)
        y = self.decoder(self.pos(self.tgt_embed(tgt_in)), memory, tgt_mask, src_mask)
        return self.generator(y)                              # логиттер, softmax loss ішінде

    def forward(self, src, tgt_in):
        memory, src_mask = self.encode(src)
        return self.decode(tgt_in, memory, src_mask)
```

<h3>Оқыту және генерация</h3>

<p>Teacher forcing бір жолға сыяды: <code>shift_right</code> нысананың басына <code>&lt;START&gt;</code> қойып, соңғы токенді алып тастайды. Loss барлық позиция бойынша бірден cross-entropy ретінде есептеледі, <code>ignore_index</code> нысанадағы PAD-ты есептен шығарады. Генерация цикл түрінде жүреді, онда декодер кірісіне әр жолы соңғы позицияның argmax-ы қосылады.</p>

```python
def shift_right(tgt: torch.Tensor, start_id: int):
    """Teacher forcing: нысана «Қош келдіңіз <END>» -> кіріс «<START> Қош келдіңіз»."""
    return torch.cat([torch.full_like(tgt[:, :1], start_id), tgt[:, :-1]], dim=1)
```

```python
def translation_loss(logits, tgt, pad_id, label_smoothing=0.0):
    """Аударманың барлық позициясы бойынша cross-entropy, нысанадағы PAD ескерілмейді."""
    return F.cross_entropy(logits.reshape(-1, logits.size(-1)), tgt.reshape(-1),
                           ignore_index=pad_id, label_smoothing=label_smoothing)
```

```python
@torch.no_grad()
def greedy_decode(model, src, start_id, end_id, max_len=20):
    """Инференс: энкодер бір рет, декодер <END>-ке дейін қадам сайын бір токен."""
    model.eval()
    memory, src_mask = model.encode(src)
    out = torch.full((src.size(0), 1), start_id, dtype=torch.long, device=src.device)
    for _ in range(max_len):
        logits = model.decode(out, memory, src_mask)          # [B, t, V]
        next_id = logits[:, -1].argmax(-1, keepdim=True)      # тек соңғы позицияны аламыз
        out = torch.cat([out, next_id], dim=1)
        if (next_id == end_id).all():
            break
    return out[:, 1:]
```

<p>Оқу мысалын іске қосу: он жұп сөйлем, <code>d_model = 32</code>, 4 бас, 2 қабат, 44 мың параметр, CPU-да Adam-ның 300 қадамы, бірнеше секунд.</p>

```python
model = Transformer(len(src_vocab), len(tgt_vocab), d_model=32, n_heads=4, n_layers=2,
                    d_ff=64, dropout=0.1, pad_id=PAD)
print("параметрлер:", sum(p.numel() for p in model.parameters()))   # 43989
optimizer = torch.optim.Adam(model.parameters(), lr=2e-3, betas=(0.9, 0.98))

for step in range(1, 301):
    model.train()
    logits = model(src, tgt_in)                  # [B, T, V], барлық позиция бір өтуде
    loss = translation_loss(logits, tgt, PAD, label_smoothing=0.05)
    optimizer.zero_grad()
    loss.backward()                              # p − y градиенті эмбеддингтерге дейін жетеді
    optimizer.step()
    if step in (1, 50, 100, 200, 300):
        print(f"қадам {step:3d}  loss {loss.item():.3f}")  # 3.677, 0.991, 0.502, 0.383, 0.387
```


<div class="worked-example">
  <div class="worked-label">Мұны қалай оқу керек</div>
  <p class="worked-reading">Loss нөлде емес, 0.38 шамасында тоқтайды. Себебі label smoothing: нысана 5%-ға «жайылған», модель 100% сенімді болмауы керек. «You are welcome» аудармасы дұрыс, бірақ «welcome» сөзі корпуста басқа сөйлемде де кездеседі: модель оны контекст бойынша ажыратады. Мұндай корпуста модель жалпыламайды, жаттап алады; бұл іске қосу тек барлық блоктың дұрыс қосылғанын тексереді.</p>
</div>

<h3>Мақаламен салыстыру</h3>

<p>Код тарауларда есептелген сандардың дәл өзін беруі керек. <code>check_article_numbers.py</code> скрипті оқу деректерін («You are welcome» эмбеддингтері, 6-тараудағы W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub> матрицалары, 8-тараудағы бағалар, 10-тараудағы логиттер) қойып, нәтижені мәтіндегі сандармен салыстырады.</p>

<p>Сегіз тексерудің бәрі өтеді: <span class="math-inline" data-tex="PE(1)"></span>, <span class="math-inline" data-tex="X[1]"></span>, бірінші қосудан кейінгі LayerNorm, «are» үшін зейін салмақтары мен бастың шығысы, маскасыз және маскамен softmax, себептік маска және cross-entropy 0.759.</p>

<p>Екінші скрипт, <code>test_properties.py</code>, сандарды емес, сөзбен айтылған мінез-құлықты тексереді: артық PAD-тар аударманы өзгертпейді, декодер позициясы болашақ позицияларды көрмейді, ал энкодерде әр сөз барлық позицияға әсер етеді. Үш тексеру де өтеді.</p>


<div class="callout-yellow"><strong>Нақты есеп үшін нені өзгерту керек:</strong> сөздердің орнына сөз бөліктерінің токенизаторы (BPE немесе SentencePiece), ұзындығы бойынша сұрыпталған батчтар, түпнұсқа мақаладағы қыздыруы бар learning rate кестесі, терең модельдер үшін <code>pre_ln=True</code>, <code>greedy_decode</code> ішінде KV-cache және argmax орнына beam search. PyTorch-та дайын модульдер де бар: <code>nn.MultiheadAttention</code>, жылдам ядролары бар <code>F.scaled_dot_product_attention</code>, <code>nn.Transformer</code>; осы тараудан кейін әрқайсысының ішінде не бар екені түсінікті.</div>

<div class="callout"><strong>Негізгі ой:</strong> бүкіл архитектура бес шағын кластан жиналады. Зейіннің үш блогын аргументтері әртүрлі бір класс жасайды, Add &amp; Norm барлық жерде бір қаптама, ал стек салмақтары әртүрлі бірдей қабаттардың тізімін сақтайды.</div>

<hr>

<h2 id="recall">Жатқа қалпына келтіре алу керек</h2>

<ol class="end-list">
  <li><strong>Екі эмбеддинг кестесі.</strong> Бастапқы тілге Input Embedding, аударма тіліне Output Embedding; екіншісі әрдайым оңға жылжытылған тізбекпен жұмыс істейді.</li>
  <li><strong>Позиция жанына жалғанбайды, қосылады.</strong> <code>X[j] = E[token_j] + PE(j)</code>: қосынды қалдық байланыстар талап ететін ағын енін сақтайды.</li>
  <li><strong>Негізгі жолдың пішіні тұрақты.</strong> Бірінші блоктан соңғысына дейін <code>[B, L, d]</code>; Feed Forward ішінде кеңейеді, бірақ шығысқа <code>d_model</code> қайтарады.</li>
  <li><strong>Энкодер қабатында екі ішкі қабат бар.</strong> Self-attention позицияларды араластырады, Feed Forward әр позицияны бөлек өңдейді; екеуі де <code>Add &amp; Norm</code> ішінде.</li>
  <li><strong>Зейін формуласы бүкіл модельге біреу.</strong> <span class="math-inline" data-tex="\mathrm{softmax}(QK^\top/\sqrt{d_k})\,V"></span>; тек Q, K, V көздері мен рұқсат етілген кілттер жиыны әртүрлі.</li>
  <li><strong>Бастар жұмысты көбейтпейді, ағын енін бөліседі.</strong> <code>d_k = d_model / h</code>, конкатенация мен <code>W_O</code> векторды <code>d_model</code>-ге қайтарады.</li>
  <li><strong>Маска softmax-қа дейін қолданылады.</strong> Тыйым салынған жұпқа <code>−∞</code> қосылады; padding-маска <code>PAD</code>-ты алып тастайды, себептік маска болашақ позицияларды жабады.</li>
  <li><strong>Декодер қабатында үш ішкі қабат бар.</strong> Masked self-attention айтылып қойғанға, cross-attention <code>H<sup>N</sup></code> энкодер жадына қарайды, содан кейін Feed Forward.</li>
  <li><strong>Шығыс сөздікке проекцияланады.</strong> Linear логиттерді, softmax үлестірімді, оқыту кезінде cross-entropy <code>p − y</code> градиентін береді.</li>
  <li><strong>Кодта бес негізгі класс бар.</strong> <code>TokenEmbedding</code>, <code>PositionalEncoding</code>, <code>MultiHeadAttention</code>, <code>FeedForward</code>, <code>AddNorm</code>; бастар <code>view</code> мен <code>transpose</code> арқылы алынады, маскалар бульдік тензор ретінде сақталады, оларды broadcast <code>[B, h, T, L]</code> пішініне дейін созады.</li>
</ol>

<p>Модельдің негізгі жолы тізбектің енін тұрақты ұстайды. Онда ақпарат екі тәсілмен өңделеді: ағын бойымен, әр позиция өзінше қайта есептелгенде, және көлденеңінен, attention позицияларды өзара араластырғанда. Кімнің кіммен араласа алатынын маскалар мен Q, K, V көздері анықтайды.</p>

<p class="tiny">Мысалдардағы сандар: эмбеддингтер, ID-лер және салмақтар (W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub>, <span class="math-inline" data-tex="W_1"></span>, <span class="math-inline" data-tex="W_2"></span>, <span class="math-inline" data-tex="W^O"></span>, W_out) көрнекілік үшін берілген, оқытылған модельден алынбаған. Позициялық код, зейін салмақтары, LayerNorm, бастардың шығыстары, softmax және cross-entropy интерактивтердегі формулалармен және деректермен скриптте есептелген. 5-тараудағы Feed Forward салмақтары «are» үшін жасырын қабат пен FFN шығысын қайта алатындай таңдалған; You мен welcome жолдары сол LayerNorm арқылы алынған. 8-тараудағы бағалар оқу мысалы үшін ойдан алынған. 6 және 9-тараулардағы энкодер жады толық стектің орнына бір оқу қабатынан кейін алынған; 10-тараудағы оқыту қадамдары тек W_out пен bias-ты өзгертеді. Мәндер үш таңбаға дейін, 7-тарауда екі таңбаға дейін дөңгелектелген; өлшемдер кішірейтілген: <code>d_model</code> 512 орнына 4 немесе 8, <code>d_ff</code> 2048 орнына 8.</p>
