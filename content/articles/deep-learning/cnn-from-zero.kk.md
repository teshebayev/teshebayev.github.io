<p class="lead">
  Ораманың пайда болуына нақты бір ақау себеп болды: толық байланысқан қабатта әр салмақ пиксельдің бір координатасына байланған. Алдымен қолжазба цифрларды танитын кәдімгі толық байланысқан классификатор құрып, оның дәлдігін 97%-ға жеткіземіз. Сосын суретті бір пиксельге жылжытып, сол 97%-дың 39%-ға қалай түсетінін көреміз. Кішкентай жылжымалы фильтр дәл сызықтық қабат істен шығатын жерде пайда болады.
</p>

<p>
  Бүкіл мақала бойы бір нақты қолжазба цифрды қолданамыз: scikit-learn кітапханасымен бірге келетін <code>digits</code> жинағындағы №1330 объект. Бұл жарықтықтары 0-ден 16-ға дейінгі <strong>8×8</strong> матрица, NIST қолжазбасының кішірейтілген үлгісі, шығу тегі MNIST-пен бірдей. 28×28 орнына 8×8 өлшемі барлық 64 сан экранға сыйып, әр қосындыны қолмен тексеруге болатындай етіп алынды. 1–10-бөлімдердегі барлық салмақ, логит, ықтималдық және дәлдік осы жинақта оқыту арқылы алынған. Желіні алға және артқа қолмен өтетін 11–17-бөлімдерде кіріс 5×5 суретке дейін кішірейтілген, ал салмақтар қолмен берілген; бұл сол жерде айтылады.
</p>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>деректер мен құрылым</span> <span><i style="background:#C29E08"></i>параметр және ағымдағы амал</span> <span><i style="background:#73B222"></i>forward нәтижесі</span> <span><i style="background:#C30B0A"></i>шығын және backward</span>
</div>


<div class="callout-blue"><strong>Интерактивтермен қалай жұмыс істеу керек:</strong> көріністе әр формула схеманың өзіне қатысты бөлігінің жанында тұр, ал сандарды қою батырмалардың астындағы қадам сипаттамасында берілген. «Келесі» батырмасын басып, тек жарық түсті амалды қадағалаңыз. Зертханаларда жүгірткіні жылжытыңыз: схема, формула және сандар бір күйден қайта есептеледі. ← → пернелері көрініс таңдалғанда жұмыс істейді.</div>

## 1-бөлім. Сурет сандар тензоры ретінде

<p>
  Адам қолмен жазылған жетіні көреді. Модель жарықтықтардың тікбұрышты кестесін алады: әр ұяшықтың координатасы (жол нөмірі мен баған нөмірі) және бір саны бар. Файлда «көлденең сызық» немесе «көлбеу сызық» деген жеке белгі жоқ, тек өлшемдердің біркелкі торы бар.
</p>

<div class="math-display" data-tex="X\in\mathbb{R}^{H\times W},\qquad X_{ij}\in\{0,1,\ldots,16\}\quad\xrightarrow{\;/16\;}\quad X'_{ij}\in[0,1]"></div>

<div class="stage step-stage" id="pixels-stage" data-stage="pixels" tabindex="0">
  <div class="stage-figure"><svg id="px-viz" viewBox="0 0 960 520" role="img" aria-label="Қолжазба цифрдан пиксельдер матрицасына, нормалауға және тензор пішініне өту"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · растр</div><h4>Цифр жарықтықтар торы түрінде келеді</h4><p>Сол жақта сол жеті цифры тұр, ол тек ұяшықтарды бояу арқылы салынған: ұяшық неғұрлым қою болса, мәні соғұрлым үлкен. Файлда контур да, вектор да, объект те жоқ, тек жарықтықтың 64 өлшемі бар.</p><div class="math-display" data-tex="H=8,\quad W=8\quad\Longrightarrow\quad X\in\mathbb{R}^{8\times8},\quad HW=64"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · координата</div><h4>Әр ұяшықтың (i, j) адресі бар</h4><p>Жол тік координатаға, баған көлденең координатаға сәйкес келеді. Жетінің үстіңгі көлденең сызығы 0-жолда жатыр, ал оның ең жарық пиксельдері 4 және 5-бағандарда тұр.</p><div class="math-display" data-tex="X_{0,4}=16,\qquad X_{4,6}=10,\qquad X_{2,3}=0"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · сандар</div><h4>Сурет матрицаға айналады</h4><p>Матрицадағы көрші сандар қағаздағы көрші пиксельдерге сәйкес келеді. Осы көршілікті орама пайдаланады; толық байланысқан қабат үшін оның мәні жоқ екенін кейін көреміз.</p><div class="math-display" data-tex="\sum_{i,j}X_{ij}=277,\qquad \#\{X_{ij}>0\}=31\ \text{/}\ 64"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · нормалау</div><h4>0…16 аралығын 0…1-ге ауыстырған ыңғайлы</h4><p>Әр жарықтықты максимумға бөлеміз. Геометрия өзгермейді: сол матрица, тек масштабы ыңғайлырақ. Бұл сызықтық түрлендіру, сондықтан одан кейінгі кез келген сызықтық амалдың, соның ішінде ораманың нәтижесі де сол масштабқа көбейтіледі.</p><div class="math-display" data-tex="X'_{0,4}=\frac{16}{16}=1{,}00,\qquad X'_{1,1}=\frac{4}{16}=0{,}25"></div></div>
    <div class="step-panel"><div class="step-kicker">5-қадам · тензор пішіні</div><h4>Осьтердің мағынасы әртүрлі</h4><p>Кеңістіктік осьтерге <span class="math-inline" data-tex="C"></span> арналары (бізде біреу, RGB-де үшеу) және сыртқы <span class="math-inline" data-tex="N"></span> батч осі қосылады. Осьтердің ретін кітапхананың келісімі анықтайды; PyTorch-та бұл <span class="math-inline" data-tex="[N,C,H,W]"></span>.</p><div class="math-display" data-tex="[N,C,H,W]=[1,1,8,8]\qquad\text{RGB болса: }[N,3,32,32]"></div></div>
  </div>
</div>
<p class="tiny">JavaScript өшірулі: көрініс цифр растрын, пиксель адресін, 8×8 сандық матрицаны, 16-ға бөлуді және тензор пішінін қадамдап көрсетеді.</p>

<div class="callout-yellow"><strong>Әзірге арна біреу:</strong> <span class="math-inline" data-tex="8\times8"></span> өлшемі 64 жарықтықты ғана білдіреді, одан басқа бірде-бір белгі жоқ. Түс пен <span class="math-inline" data-tex="C"></span> осі 7-бөлімде пайда болады.</div>

---

## 2-бөлім. Әр пиксельге бір салмақ: логистикалық нейрон

<p>
  Жетіні танудың бірінші тәсілі бізге таныс логистикалық регрессия. 8×8 матрицасын 64 саннан тұратын векторға созамыз, әр санға өз салмағын береміз, көбейтінділерді қосамыз, ығысуды қосамыз да, нәтижені сигмоидадан өткіземіз. Сұрақ әзірге бинарлық: «бұл жеті ме, жоқ па?»
</p>

<div class="math-display" data-tex="\mathbf x=\operatorname{vec}(X')\in\mathbb{R}^{64},\qquad z=\mathbf x^\top\mathbf w+b,\qquad \hat p_7=\sigma(z)=\frac{1}{1+e^{-z}}"></div>

<p>
  Төмендегі <span class="math-inline" data-tex="\mathbf w"></span> салмақтары <code>digits</code> жинағының 1257 объектісінде «7 қалғандарының бәріне қарсы» режимінде оқытылған логистикалық регрессиядан алынған. Бөлек сақталған 540 объектіде мұндай модель бірде-бір рет қателеспейді.
</p>

<div class="stage step-stage" id="classifier-stage" data-stage="classifier" tabindex="0">
  <div class="stage-figure"><svg id="cl-viz" viewBox="0 0 960 700" role="img" aria-label="Цифрдан векторға, салмақтарға, логитке және бинарлық классификатордың ықтималдығына өту"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · flatten</div><h4>Матрица ұзын жолға айналады</h4><p><code>flatten</code> амалы бірде-бір пиксельді жоймайды, бірде-бір санды өзгертпейді. Ол тек пішінді өзгертеді: сегіз жол бірінен кейін бірі жазылады, ал <span class="math-inline" data-tex="(i,\ j)"></span> координатасы бір индекске айналады.</p><div class="math-display" data-tex="X'\in\mathbb{R}^{8\times8}\;\longrightarrow\;\mathbf x\in\mathbb{R}^{64},\qquad x_{8i+j}=X'_{ij}"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · салмақтар</div><h4>Әр пиксельге дәл бір салмақ сәйкес келеді</h4><p>64 салмақты қайтадан 8×8 түріне жинасақ, үлгі көрінеді: жарықтық «жеті» дейтін координаталар жасылмен, «жеті емес» дейтіндері қызылмен белгіленген. Ең үлкен салмақ (1, 4) пикселінде, ең үлкен теріс салмақ (6, 5) пикселінде тұр: жетіде ол жер бос, ал сегізде немесе нөлде сызық өтеді.</p><div class="math-display" data-tex="\mathbf w\in\mathbb{R}^{64},\qquad w_{1,4}=2{,}02,\qquad w_{6,5}=-2{,}51"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · үлестер</div><h4>Әр пиксель өз көбейтіндісін береді</h4><p>Әр ұяшықта жарықтықты салмаққа көбейтеміз. Жарықтығы нөл пиксель салмағы қандай болса да үлес қоспайды және шешімге қатыспайды.</p><div class="math-display" data-tex="x_{4,5}w_{4,5}=1{,}00\cdot1{,}21=1{,}21,\qquad x_{6,4}w_{6,4}=0{,}56\cdot(-2{,}01)=-1{,}13"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · логит</div><h4>Барлық 64 үлес бір санға жиналады</h4><p>Оң үлестердің қосындысы <span class="math-inline" data-tex="+9{,}05"></span>, терістерінікі <span class="math-inline" data-tex="-3{,}56"></span>, ал <span class="math-inline" data-tex="b"></span> бос мүшесі нәтижені төмен ығыстырады. Сигмоидаға дейін бұл әлі ықтималдық емес: логит ештеңемен шектелмеген.</p><div class="math-display" data-tex="z=9{,}05-3{,}56-3{,}08=2{,}42"></div></div>
    <div class="step-panel"><div class="step-kicker">5-қадам · сигмоида</div><h4>Логит ықтималдыққа айналады</h4><p>Сигмоида кез келген нақты санды 0 мен 1 аралығына сығады. Кірісте нөл болса, нәтиже дәл 0,5; біздің 2,42 үшін нәтиже оннан тоғыздан асады.</p><div class="math-display" data-tex="\hat p_7=\sigma(2{,}42)=\frac{1}{1+e^{-2{,}42}}=0{,}918"></div></div>
    <div class="step-panel"><div class="step-kicker">6-қадам · жауап</div><h4>Модель тек «жеті / жеті емес» деп айта алады</h4><p>Шек 0,5 болғанда 1-класты аламыз. Бірақ цифрларды тану есебінде бір сұраққа жауап беру емес, он кластың бірін таңдау керек. Енді осымен айналысамыз.</p><div class="math-display" data-tex="\hat y=[\hat p_7\ge0{,}5]=1,\qquad 0{,}918\ge0{,}5"></div></div>
  </div>
</div>

<div class="callout-blue"><strong>Бұл дәл толық байланысқан нейрон.</strong> <span class="math-inline" data-tex="z=\mathbf x^\top\mathbf w+b"></span> формуласы көпқабатты перцептрон туралы мақаладағымен бірдей. Мұнда тек координаталардың мағынасы жаңа: енді <span class="math-inline" data-tex="i"></span> координатасы суреттің нақты жеріндегі нақты пиксельді білдіреді.</div>

---

## 3-бөлім. Он класс, softmax және үлгілерді оқыту

<p>
  0–9 цифрлары үшін салмақтардың бір бағаны жеткіліксіз. Он баған аламыз: әрқайсысы өз логитін береді. Softmax логиттерді өзара салыстырып, оларды қосындысы бірге тең ықтималдықтар үлестіріміне айналдырады, ал cross-entropy дұрыс класс ықтималдығының бірден қаншалықты алыс екенін өлшейді.
</p>

<div class="math-display" data-tex="\mathbf z=W^\top\mathbf x+\mathbf b\in\mathbb{R}^{10},\qquad \hat p_k=\frac{e^{z_k}}{\sum_{j=0}^{9}e^{z_j}},\qquad L=-\log\hat p_y"></div>

<div class="stage step-stage" id="training-stage" data-stage="training" tabindex="0">
  <div class="stage-figure"><svg id="tr-viz" viewBox="0 0 960 560" role="img" aria-label="Салмақтардың он бағаны, логиттер, softmax, cross entropy және цифрлардың оқытылған үлгілері"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · он сұрақ</div><h4>Әр класқа өз салмақтар жиыны керек</h4><p><span class="math-inline" data-tex="\mathbf w^{(0)}"></span> бағаны нөлге ұқсастықты, <span class="math-inline" data-tex="\mathbf w^{(1)}"></span> бірге ұқсастықты бағалайды, қалғандары да солай. Олар бірге салмақтар матрицасын құрайды, оған он ығысу қосылады.</p><div class="math-display" data-tex="W\in\mathbb{R}^{64\times10},\quad\mathbf b\in\mathbb{R}^{10}\quad\Longrightarrow\quad 64\cdot10+10=650\ \text{параметр}"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · логиттер</div><h4>Бір кіріс әзірге салыстыруға келмейтін он сан береді</h4><p>Логиттер оң болуға да, қосындысы белгілі бір санға тең болуға да міндетті емес. Біздің жетіде жетінші логит қалғандарынан едәуір алда, оған ең жақыны үштің логиті.</p><div class="math-display" data-tex="z_7=5{,}63,\qquad z_3=3{,}31,\qquad z_6=-5{,}03"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · softmax</div><h4>Енді кластар өзара бәсекелеседі</h4><p>Экспонента барлық мәнді оң етеді, жалпы қосындыға бөлу оларды нормалайды. Логиттердің 2,3 айырмасы ықтималдықтардың он еселік айырмасына айналады.</p><div class="math-display" data-tex="\hat p_7=\frac{e^{5{,}63}}{\sum_j e^{z_j}}=0{,}8903,\qquad \hat p_3=0{,}0880"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · шығын</div><h4>Cross-entropy тек дұрыс класқа қарайды</h4><p>Шын белгілеме 7-ге тең, сондықтан жетінші ықтималдықтың минус логарифмін аламыз. Ол бірге неғұрлым жақын болса, шығын нөлге соғұрлым жақын; <span class="math-inline" data-tex="\hat p_y=0{,}5"></span> болғанда шығын 0,69, <span class="math-inline" data-tex="\hat p_y=0{,}1"></span> болғанда 2,3 болар еді.</p><div class="math-display" data-tex="L=-\log(0{,}8903)=0{,}1162"></div></div>
    <div class="step-panel"><div class="step-kicker">5-қадам · градиент</div><h4>Логит бойынша қарапайым туынды</h4><p>Softmax пен cross-entropy үшін градиент «болжам минус шындық» айырмасына тең. Біздің объектіде ол жетінші класта −0,11, үште +0,09: модель негізінен дұрыс айтады, сондықтан түзетулер де шағын.</p><div class="math-display" data-tex="\frac{\partial L}{\partial z_k}=\hat p_k-y_k:\qquad -0{,}1097\ \ (k=7),\quad +0{,}0880\ \ (k=3)"></div></div>
    <div class="step-panel"><div class="step-kicker">6-қадам · үйренген үлгілер</div><h4>Салмақ бағандарын қайтадан суретке жинауға болады</h4><p>Барлық он кластың шынымен оқытылған, қайтадан 8×8 түріне жиналған салмақтары осындай. Модель толық өлшемді үлгілерді үйренгені көрінеді: жетінің жасыл аймағы үстіңгі сызық пен оң жақ диагональ бойымен өтеді, ал қызыл аймағы сол жақтың ортасында және төменгі ортада жатыр. Жетіде ол жерлер бос, ал сегізде немесе нөлде сызық өтеді.</p><div class="math-display" data-tex="\mathbf w^{(7)}\in\mathbb{R}^{64}\;\longrightarrow\;W^{(7)}\in\mathbb{R}^{8\times8}"></div></div>
  </div>
</div>

<div class="callout-blue"><strong>Модель жұмыс істейді.</strong> Жинақтың бөлек сақталған бөлігінде мұндай сызықтық модель <strong>97,0%</strong> дұрыс жауап береді (540 объект, оқытуда 1257). Орама әзірге керек емес. Бұл модельдің қай жерде істен шығатыны келесі бөлімде көрінеді.</div>

---

## 4-бөлім. Бір пиксельге жылжытқанда не бұзылады

<p>
  Сол цифрды алып, бір пиксельге оңға жылжытайық. Адам үшін ештеңе өзгерген жоқ: сол жеті, сол көлбеу, сызықтың жуандығы да сол. Толық байланысқан қабат үшін бәрі өзгерді, өйткені <span class="math-inline" data-tex="w_{ij}"></span> салмағы <span class="math-inline" data-tex="(i,j)"></span> координатасына мықтап бекітілген және объектімен бірге жылжымайды.
</p>

<div class="math-display" data-tex="z=\sum_{i=0}^{7}\sum_{j=0}^{7}X'_{ij}\,W_{ij}+b\qquad\text{және}\qquad z^{\text{жылжу}}=\sum_{i,j}X'_{i,\,j-1}W_{ij}+b"></div>

<div class="lab" id="shift-lab">
  <div class="lab-title">Интерактив · цифрды жылжытыңыз</div>
  <p class="lab-instruction">Оң жақтағы оқытылған үлгі орнында қалады. Тек кіріс цифрдың орны өзгереді, онымен бірге модельдің жауабы және бөлек сақталған бүкіл жиындағы дәлдік те өзгереді.</p>
  <div class="stage-figure"><svg id="sh-viz" viewBox="0 0 960 545" role="img" aria-label="Жылжытылған цифрды қозғалмайтын толық байланысқан үлгімен салыстыру"><g data-canvas=""></g></svg></div>
  <div class="lab-controls"><div class="control-group"><label for="shift-range">Жылжу</label><input id="shift-range" type="range" min="-2" max="2" step="1" value="0"><output id="shift-value">0</output></div><div class="chip-row"><button class="chip" type="button" data-shift="-2">←← 2</button><button class="chip" type="button" data-shift="-1">← 1</button><button class="chip active" type="button" data-shift="0">ортада</button><button class="chip" type="button" data-shift="1">1 →</button><button class="chip" type="button" data-shift="2">2 →→</button></div></div>
  <div class="lab-readout" id="shift-readout"></div>
</div>

<table class="shape-table">
  <thead><tr><th>Оңға жылжу</th><th>Біздің цифрдың жеті болу ықтималдығы</th><th>Болжам</th><th>540 объектідегі дәлдік</th></tr></thead>
  <tbody>
    <tr><td><span class="math-inline" data-tex="-2"></span></td><td><span class="math-inline" data-tex="0{,}095"></span></td><td>4-класс</td><td><span class="math-inline" data-tex="12{,}6\%"></span></td></tr>
    <tr><td><span class="math-inline" data-tex="-1"></span></td><td><span class="math-inline" data-tex="0{,}879"></span></td><td>7-класс</td><td><span class="math-inline" data-tex="43{,}7\%"></span></td></tr>
    <tr><td><span class="math-inline" data-tex="0"></span></td><td><span class="math-inline" data-tex="0{,}890"></span></td><td>7-класс</td><td><span class="math-inline" data-tex="97{,}0\%"></span></td></tr>
    <tr><td><span class="math-inline" data-tex="+1"></span></td><td><span class="math-inline" data-tex="0{,}702"></span></td><td>7-класс</td><td><span class="math-inline" data-tex="39{,}3\%"></span></td></tr>
    <tr><td><span class="math-inline" data-tex="+2"></span></td><td><span class="math-inline" data-tex="0{,}261"></span></td><td>3-класс</td><td><span class="math-inline" data-tex="5{,}7\%"></span></td></tr>
  </tbody>
</table>

<div class="callout-red"><strong>97,0% → 39,3%.</strong> Бір пиксельге жылжытқаннан кейін болжамдардың жартысынан көбі қате болады. Бірде-бір пиксель жоғалған жоқ, бірде-бір жарықтық өзгерген жоқ: сандар басқа салмақтарға тап болды. Модель цифрдың пішінін емес, жарық дақтардың абсолют координаталардағы орнын үйренген.</div>

### Ал суретте екі объект болса ше?

<p>
  Онша байқалмайтын екінші мәселе де бар. Толық өлшемді үлгі бүкіл суретке дәл бір сан береді. Ол «кадрда жетінің белгілері көп» дей алады, бірақ олардың <em>қайда</em> екенін және неше тәуелсіз сәйкестік болғанын көрсетпейді. <span class="math-inline" data-tex="H\times W"></span> өлшемді фильтр бүкіл кеңістікті бір қосындыға келтіреді.
</p>

<div class="math-display" data-tex="X\in\mathbb{R}^{8\times8}\quad\xrightarrow{\;W\in\mathbb{R}^{8\times8}\;}\quad z\in\mathbb{R}^{1}"></div>

<p>
  Орама сұрақтың өзін өзгертеді. «Бұл белгі дәл <span class="math-inline" data-tex="(i,j)"></span> координатасында бар ма?» деудің орнына ол «бұл жергілікті белгі <em>осында</em> бар ма?» деп сұрайды және бұл сұрақты барлық позицияда бір салмақтар жиынымен қояды. Жауаптар бір санға қосылмайды, карта түрінде сақталады.
</p>

<div class="callout"><strong>Жаңа амалдан не керек:</strong> абсолют координатаға байланбаған салмақтар және бір санға айналмай, карта болып қалатын нәтиже. Екеуін де орама береді.</div>

---

## 5-бөлім. Ораманың бір амалы

<p>
  3×3 өлшемді фильтр (оны ядро деп те атайды) бүкіл суретті емес, тек 3×3 терезені көреді. Тоғыз жарықтық тоғыз салмаққа көбейтіледі, көбейтінділер қосылады, бір ортақ ығысу (bias) қосылады. Шыққан сан жаңа картаның бір ұяшығы болады.
</p>

<div class="math-display" data-tex="Z_{ij}=b+\sum_{u=0}^{K_h-1}\sum_{v=0}^{K_w-1}X_{i+u,\,j+v}\,K_{uv}"></div>

<p>
  Тік жиектің классикалық детекторын алайық: <span class="math-inline" data-tex="K=\begin{smallmatrix}1&amp;0&amp;-1\\1&amp;0&amp;-1\\1&amp;0&amp;-1\end{smallmatrix}"></span>. Ол терезенің сол бағанын қосып, оң бағанын азайтады, сондықтан «сол жақ оң жақтан жарық па?» деген сұраққа жауап береді. Барлық сан бүтін болып қалуы үшін бастапқы 0…16 жарықтықтармен есептейміз: орама сызықтық, нормаланған кірісте дәл сол карта 16-ға бөлінген түрде шығар еді.
</p>

<div class="stage step-stage" id="conv-stage" data-stage="conv" tabindex="0">
  <div class="stage-figure"><svg id="cv-viz" viewBox="0 0 960 660" role="img" aria-label="3×3 ораманың бір ұяшығын қадамдап есептеу"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · жергілікті салмақтар</div><h4>Фильтр суреттен әлдеқайда кіші</h4><p>Толық байланысқан үлгідегі 64 салмаққа қарсы тоғыз салмақ. Ортадағы нөлдер бағаны фильтрге жарықтықтың өзі маңызды емес екенін білдіреді: тек терезенің сол және оң шеттерінің айырмасы маңызды.</p><div class="math-display" data-tex="K\in\mathbb{R}^{3\times3},\qquad K_{00}=1,\ K_{01}=0,\ K_{02}=-1"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · терезе</div><h4>Сол жақ жоғарғы 3×3 бөлікті аламыз</h4><p>Шығыстың <span class="math-inline" data-tex="(0,0)"></span> ұяшығы кірістің дәл тоғыз пикселімен байланысқан: алғашқы үш жол мен алғашқы үш баған. Қалған 55 пиксель бұл есептеуге мүлде қатыспайды.</p><div class="math-display" data-tex="P_{00}=X_{0:3,\,0:3}=\begin{bmatrix}0&amp;0&amp;3\\0&amp;4&amp;16\\0&amp;7&amp;6\end{bmatrix}"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · көбейту</div><h4>Әр пиксель сол жергілікті позициядағы салмаққа көбейтіледі</h4><p>Бұл матрицалық көбейту емес, әр ұяшықты жеке көбейту. Терезенің сол бағаны бос, сондықтан оң үлестер жоқ; оң бағанда үстіңгі көлденең сызықтың шеттері бар, олар минус таңбасымен кіреді.</p><div class="math-display" data-tex="P_{00}\odot K=\begin{bmatrix}0&amp;0&amp;-3\\0&amp;0&amp;-16\\0&amp;0&amp;-6\end{bmatrix}"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · қосынды</div><h4>Тоғыз үлес бір санға жиналады</h4><p>Атауы да осыдан шыққан: жергілікті терезе бір жауапқа айналады. Минус таңбасы тура мағынада оқылады: бұл терезенің <em>оң жағы</em> жарығырақ, яғни фильтр сызықтың оң жиегін емес, сол жиегін тапты.</p><div class="math-display" data-tex="Z_{00}=(0+0+0)-(3+16+6)=-25"></div></div>
    <div class="step-panel"><div class="step-kicker">5-қадам · ығысу және ReLU</div><h4>Сызықтық амалдан кейін активация келеді</h4><p><span class="math-inline" data-tex="b=0"></span> деп алайық. ReLU оң жауаптарды қалдырып, терістерін нөлге айналдырады. Сондықтан активациядан кейін бұл фильтр тек сол жақтағы үлкен жарықтықтан оң жақтағы кішісіне өтуді хабарлайды. Сызықтардың сол жиектерін таңбалары қарама-қарсы басқа фильтр табады.</p><div class="math-display" data-tex="A_{00}=\operatorname{ReLU}(-25+0)=\max(0,-25)=0"></div></div>
    <div class="step-panel"><div class="step-kicker">6-қадам · карта ұяшығы</div><h4>Сан белгілер картасына жазылады</h4><p>Отыз алты ұяшықтың біреуін есептедік. Дәл сол тоғыз салмағы бар сол фильтр бір бағанға оңға жылжиды; сызық аяқталып, оң жағынан фон басталатын <span class="math-inline" data-tex="(0,5)"></span> позициясында ол <span class="math-inline" data-tex="+47"></span> береді.</p><div class="math-display" data-tex="Z_{05}=(15+16+16)-(0+0+0)=47"></div></div>
  </div>
</div>

<div class="callout-blue"><strong>Техникалық ескерту:</strong> кітапханалар шын мәнінде cross-correlation есептейді, яғни ядро бұрылмайды. Ораманың математикалық анықтамасында фильтр алдымен екі ось бойынша шағылыстырылады. Deep learning саласында бұл амал бәрібір convolution деп аталады: салмақтар оқытылады, ал ядроны бұру қабаттың мүмкіндігін өзгертпейді.</div>

---

## 6-бөлім. Бір фильтр бүкіл белгілер картасын толтырады

<p>
  Бірінші ұяшықтан кейін терезе оңға жылжиды, ал жол аяқталғанда төмен түседі. Қадам 1 болғанда 3×3 фильтр 8×8 суретке дәл отыз алты позицияда сыяды, сондықтан нәтиженің өлшемі 6×6.
</p>

<div class="math-display" data-tex="H_{out}=H-K_h+1=8-3+1=6,\qquad W_{out}=W-K_w+1=6,\qquad H_{out}W_{out}=36"></div>

<div class="lab" id="scan-lab">
  <div class="lab-title">Интерактив · фильтрді барлық позициядан өткізіңіз</div>
  <p class="lab-instruction">Жүгірткі 36 позицияның бірін таңдайды. Кірістегі терезе, қойылған сандар және нәтиже ұяшығы өзара байланысқан.</p>
  <div class="stage-figure"><svg id="sc-viz" viewBox="0 0 960 520" role="img" aria-label="8×8 матрицаны 3×3 фильтрмен шолып, 6×6 картаны толтыру"><g data-canvas=""></g></svg></div>
  <div class="lab-controls"><div class="control-group"><label for="scan-range">Позиция</label><input id="scan-range" type="range" min="0" max="35" step="1" value="0"><output id="scan-value">1 / 36</output></div><button type="button" id="scan-fill">Бүкіл картаны толтыру</button><button type="button" id="scan-reset">Басынан</button></div>
  <div class="lab-readout" id="scan-readout"></div>
</div>

<p>
  Позицияларды цифрдың оң жиегіне дейін ауыстырып көріңіз: ол жерде жауаптар үлкен әрі оң болады (максимум <span class="math-inline" data-tex="(0,5)"></span> ұяшығындағы <span class="math-inline" data-tex="+47"></span>), ал сызықтың сол жағында үлкен әрі теріс болады. Нөл бұл терезеде айырма жоқ дегенді білдіреді: фон, біркелкі бояу немесе симметриялы қоршау.
</p>

<p>
  Схемадағы барлық отыз алты позицияда <strong>дәл сол бір</strong> <span class="math-inline" data-tex="K"></span> массиві қолданылады. Бұл салмақтарды ортақ пайдалану (weight sharing) деп аталады. Параметрлер саны суреттің өлшеміне тәуелді емес.
</p>

<table class="shape-table">
  <thead><tr><th>Шама</th><th>Пішін</th><th>Параметр саны</th><th>Нені сақтайды</th></tr></thead>
  <tbody>
    <tr><td><span class="math-inline" data-tex="X"></span></td><td><span class="math-inline" data-tex="8\times8"></span></td><td>—</td><td>қолжазба цифрдың жарықтықтары</td></tr>
    <tr><td><span class="math-inline" data-tex="K"></span></td><td><span class="math-inline" data-tex="3\times3"></span></td><td><span class="math-inline" data-tex="9"></span></td><td>тоғыз ортақ салмақ</td></tr>
    <tr><td><span class="math-inline" data-tex="b"></span></td><td><span class="math-inline" data-tex="1"></span></td><td><span class="math-inline" data-tex="1"></span></td><td>фильтрдің бір ортақ ығысуы</td></tr>
    <tr><td><span class="math-inline" data-tex="Z"></span></td><td><span class="math-inline" data-tex="6\times6"></span></td><td>—</td><td>барлық позициядағы бастапқы жауаптар</td></tr>
    <tr><td><span class="math-inline" data-tex="A=\operatorname{ReLU}(Z)"></span></td><td><span class="math-inline" data-tex="6\times6"></span></td><td>—</td><td>активациядан өткен белгілер картасы</td></tr>
  </tbody>
</table>

<div class="callout"><strong>Алты жүз елу параметрге қарсы он параметр.</strong> 3-бөлімдегі толық байланысқан модель <span class="math-inline" data-tex="64\cdot10+10=650"></span> параметр сақтады және координаталарға байланған еді. Бір орама фильтрі <span class="math-inline" data-tex="3\cdot3+1=10"></span> параметр сақтайды, кез келген позицияда жұмыс істейді және 1000×1000 суретте де оның параметрі он болып қала берер еді.</div>

---

## 7-бөлім. Бірнеше фильтр, арналар және RGB

<p>
  Бір фильтр бір сұраққа жауап береді. Тік жиектерді, көлденең сызықтарды, бұрыштарды және басқасының бәрін бір мезгілде іздеу үшін қабат бірнеше фильтрді оқытады. Әрқайсысы өз картасын құрады, ал карталар жаңа ось, яғни арналар осі бойымен жиналады.
</p>

<div class="math-display" data-tex="Z^{(m)}_{ij}=b^{(m)}+\sum_{c=1}^{C_{in}}\sum_{u=0}^{K_h-1}\sum_{v=0}^{K_w-1}X_{c,\,i+u,\,j+v}\,K^{(m)}_{c,u,v},\qquad m=1,\ldots,C_{out}"></div>

<div class="stage step-stage" id="channels-stage" data-stage="channels" tabindex="0">
  <div class="stage-figure"><svg id="ch-viz" viewBox="0 0 960 590" role="img" aria-label="Бірнеше фильтр, карталар жинағы, RGB арналары және қабат параметрлерін санау"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · екінші фильтр</div><h4>Басқа салмақтар сол суретке басқа сұрақ қояды</h4><p>Ядроны 90°-қа бұрайық: енді ол терезенің үстіңгі жолынан астыңғысын азайтып, көлденең жиектерді іздейді. Біздің жетіде ол тік фильтр үнсіз қалған жерлерде жауап береді: үстіңгі көлденең сызықта және ортаңғы сызықшада.</p><div class="math-display" data-tex="K^{(2)}=\begin{bmatrix}1&amp;1&amp;1\\0&amp;0&amp;0\\-1&amp;-1&amp;-1\end{bmatrix},\qquad Z^{(2)}_{11}=30,\qquad Z^{(2)}_{44}=33"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · екі карта</div><h4>Фильтрлер саны шығыстың тереңдігіне айналады</h4><p>Бұл бір кірістің екі көрінісі: кеңістіктік координаталары ортақ, тек арнаның мағынасы әртүрлі.</p><div class="math-display" data-tex="Z=\operatorname{stack}\bigl(Z^{(1)},Z^{(2)}\bigr)\in\mathbb{R}^{2\times6\times6}"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · түрлі түсті кіріс</div><h4>RGB: өзара сәйкес үш матрица</h4><p>Қызыл, жасыл және көк арналардың <span class="math-inline" data-tex="H\times W"></span> координаталары бірдей. Сондықтан түрлі түсті сурет үш сурет емес, тереңдік осі бар бір тензор түрінде сақталады.</p><div class="math-display" data-tex="X=(X_R,X_G,X_B)\in\mathbb{R}^{3\times H\times W},\qquad [3,6,6]"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · фильтр тереңдігі</div><h4>Фильтр тереңдігі әрқашан кіріс арналарының санына тең</h4><p>RGB үшін «3×3 фильтрдің» шын пішіні <span class="math-inline" data-tex="3\times3\times3"></span>: әр арнаға бір салмақтар матрицасы. Бұл қатаң ереже: онсыз орама анықталмаған.</p><div class="math-display" data-tex="C_{in}=3\ \Longrightarrow\ K^{(m)}\in\mathbb{R}^{3\times3\times3},\quad 3\cdot3\cdot3=27\ \text{салмақ}"></div></div>
    <div class="step-panel"><div class="step-kicker">5-қадам · арналар бойынша қосынды</div><h4>27 көбейтінді үш емес, бір сан береді</h4><p>Үш арнаның әрқайсысында өз 3×3 терезесі және өз салмақтар матрицасы бар. Арна ішінде кәдімгі ораманы есептейміз, тоғыз көбейтінді бір аралық қосындыға жиналады: қызыл <span class="math-inline" data-tex="+2"></span>, жасыл <span class="math-inline" data-tex="+3"></span>, көк <span class="math-inline" data-tex="-1"></span> береді. Сосын үш аралық қосынды мен ортақ ығысу бір картаның <strong>бір</strong> ұяшығына қосылады. Сондықтан <span class="math-inline" data-tex="6\times6\times3"></span> кірісі мен <span class="math-inline" data-tex="3\times3\times3"></span> ядросының орамасы көлем емес, жазық нәтиже береді.</p><div class="math-display" data-tex="z=\underbrace{2}_{R}+\underbrace{3}_{G}+\underbrace{(-1)}_{B}+\underbrace{0{,}5}_{b}=4{,}5"></div></div>
    <div class="step-panel"><div class="step-kicker">6-қадам · қабат тұтасымен</div><h4>Орама қабатында да толық байланысқан қабаттағыдай үш әрекет бар</h4><p>Сызықтық амал, ығысуды қосу, бейсызықтық. Толық байланысқан желіде бұл <span class="math-inline" data-tex="\mathbf x"></span> кірісінен <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> жасырын қабатына өту болатын; мұнда сызықтық бөлік жылжымалы терезе түрінде жұмыс істейді, ал шығыста <span class="math-inline" data-tex="A^{(1)}"></span> картасы пайда болады.</p><div class="math-display" data-tex="Z^{(1)}=K^{(1)}\ast X+b^{(1)},\qquad A^{(1)}=g\bigl(Z^{(1)}\bigr)"></div></div>
    <div class="step-panel"><div class="step-kicker">7-қадам · параметрлер</div><h4>Бір фильтр: 27 салмақ және бір ығысу</h4><p>Он <span class="math-inline" data-tex="3\times3\times3"></span> фильтрі бар қабатта неше параметр бар? Жауап суреттің өлшеміне тәуелді емес: 1000×1000 де, 5000×5000 де оны өзгертпейді.</p><div class="math-display" data-tex="10\cdot(3\cdot3\cdot3+1)=10\cdot28=280"></div></div>
    <div class="step-panel"><div class="step-kicker">8-қадам · шығыс пішіні</div><h4>6×6×3 кіріс 4×4×2 болады</h4><p>Екі <span class="math-inline" data-tex="3\times3\times3"></span> фильтрі 4×4 өлшемді екі арна береді. Кеңістіктік өлшемді <span class="math-inline" data-tex="K"></span>, <span class="math-inline" data-tex="P"></span> және <span class="math-inline" data-tex="S"></span> анықтайды, ал тереңдікті тек фильтрлер саны анықтайды.</p><div class="math-display" data-tex="[3,6,6]\;\xrightarrow{\;2\times K^{(m)}\in\mathbb{R}^{3\times3\times3}\;}\;[2,4,4]"></div></div>
  </div>
</div>

<div class="callout"><strong>Фильтрлер саны мен фильтр тереңдігі әртүрлі беріледі.</strong> Әр фильтрдің тереңдігін кіріс анықтайды (<span class="math-inline" data-tex="C_{in}"></span>), ал фильтрлер санын өзіңіз таңдайсыз. Ол <span class="math-inline" data-tex="C_{out}"></span> болады, яғни келесі қабаттың кіріс тереңдігі.</div>

---

## 8-бөлім. Padding пен stride геометрияны басқарады

<p>
  Толықтырусыз ораманың екі кемшілігі бар. Біріншісі: сурет әр қабатта кішірейеді. 8×8-ден 6×6 шықты, бірнеше қабаттан кейін одан ештеңе қалмайды. Екіншісі: бұрыштағы пиксель дәл бір терезеге, ал ортадағы пиксель тоғыз терезеге түседі, сондықтан шеттегі ақпарат нашарырақ пайдаланылады.
</p>

<p>
  <strong>Padding</strong> айналдыра нөлдерден жиек қосып, екі кемшілікті де түзетеді. <strong>Stride</strong> терезенің қадамын береді: <span class="math-inline" data-tex="S=2"></span> болғанда фильтр бір позициядан аттап өтеді де, карта шамамен екі есе кішірейеді.
</p>

<div class="math-display" data-tex="H_{out}=\left\lfloor\frac{H+2P-K_h}{S}\right\rfloor+1,\qquad W_{out}=\left\lfloor\frac{W+2P-K_w}{S}\right\rfloor+1"></div>

<div class="lab" id="shape-lab">
  <div class="lab-title">Интерактив · пішін калькуляторы</div>
  <p class="lab-instruction">Ядро өлшемін, padding пен stride мәнін өзгертіңіз. Схема терезенің сол жақ жоғарғы бұрышы тұра алатын позицияларды, ал формула сіздің сандарыңызды қойғандағы есепті көрсетеді.</p>
  <div class="stage-figure"><svg id="sp-viz" viewBox="0 0 960 495" role="img" aria-label="Padding пен stride-тың орама шығысының өлшеміне әсері"><g data-canvas=""></g></svg></div>
  <div class="lab-controls">
    <div class="control-group"><label for="kernel-range">K ядросы</label><input id="kernel-range" type="range" min="2" max="5" step="1" value="3"><output id="kernel-value">3</output></div>
    <div class="control-group"><label for="padding-range">Padding P</label><input id="padding-range" type="range" min="0" max="2" step="1" value="0"><output id="padding-value">0</output></div>
    <div class="control-group"><label for="stride-range">Stride S</label><input id="stride-range" type="range" min="1" max="3" step="1" value="1"><output id="stride-value">1</output></div>
  </div>
  <div class="lab-readout" id="shape-readout"></div>
</div>

<div class="callout-yellow"><strong>Бөлудің қалдығы маңызды:</strong> формулада floor тұр. Соңғы позицияда терезе толық сыймаса, кітапхана шығыста «толық емес» ұяшық құрмайды, артық бөлігін тастап кетеді. <span class="math-inline" data-tex="K=4"></span>, <span class="math-inline" data-tex="P=0"></span>, <span class="math-inline" data-tex="S=3"></span> болғанда сегіз бағанның тек алғашқы жетеуі пайдаланылады.</div>

<table class="shape-table">
  <thead><tr><th>Баптау</th><th>8×8 кіріс үшін есептеу</th><th>Шығыс</th><th>Аталуы</th></tr></thead>
  <tbody>
    <tr><td><span class="math-inline" data-tex="K=3,\ P=0,\ S=1"></span></td><td><span class="math-inline" data-tex="(8+0-3)/1+1=6"></span></td><td><span class="math-inline" data-tex="6\times6"></span></td><td>valid</td></tr>
    <tr><td><span class="math-inline" data-tex="K=3,\ P=1,\ S=1"></span></td><td><span class="math-inline" data-tex="(8+2-3)/1+1=8"></span></td><td><span class="math-inline" data-tex="8\times8"></span></td><td>same</td></tr>
    <tr><td><span class="math-inline" data-tex="K=3,\ P=0,\ S=2"></span></td><td><span class="math-inline" data-tex="\lfloor(8-3)/2\rfloor+1=3"></span></td><td><span class="math-inline" data-tex="3\times3"></span></td><td>strided</td></tr>
    <tr><td><span class="math-inline" data-tex="K=5,\ P=2,\ S=1"></span></td><td><span class="math-inline" data-tex="(8+4-5)/1+1=8"></span></td><td><span class="math-inline" data-tex="8\times8"></span></td><td>same</td></tr>
  </tbody>
</table>

<div class="callout"><strong>Same-орама ережесі:</strong> өлшем <span class="math-inline" data-tex="P=(K-1)/2"></span> болғанда сақталады, тақ өлшемді ядроларды алу әдеті осыдан шыққан. <span class="math-inline" data-tex="K=3"></span> үшін <span class="math-inline" data-tex="P=1"></span>, <span class="math-inline" data-tex="K=5"></span> үшін <span class="math-inline" data-tex="P=2"></span> керек. Жұп өлшемді ядрода мұндай бүтін <span class="math-inline" data-tex="P"></span> жоқ, жиекті симметриясыз жасауға тура келер еді.</div>

---

## 9-бөлім. Pooling: картаны кішірейтіп, белгіні сақтау

<p>
  Белгілер картасы әлі де үлкен, ал ондағы көрші ұяшықтар өте ұқсас: терезелер қабаттасады да, бір жиек бірден бірнеше жауапқа түседі. Pooling картаны бөліктерге бөліп, әрқайсысынан бір сан қалдырады. Оның оқытылатын салмақтары жоқ, тек <span class="math-inline" data-tex="f"></span> және <span class="math-inline" data-tex="s"></span> гиперпараметрлері бар, сондықтан градиенттік түсу мұнда ештеңені баптамайды.
</p>

<div class="math-display" data-tex="\text{MaxPool}(A)_{ij}=\max_{0\le u,v&lt;f}A_{is+u,\,js+v},\qquad H_{out}=\left\lfloor\frac{H-f}{s}\right\rfloor+1"></div>

<div class="stage step-stage" id="pool-stage" data-stage="pool" tabindex="0">
  <div class="stage-figure"><svg id="pl-viz" viewBox="0 0 960 545" role="img" aria-label="Белгілер картасына max pooling пен average pooling, арналардың тәуелсіздігі және жылжуға төзімділік"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · бөлу</div><h4>Карта қабаттаспайтын терезелерге бөлінеді</h4><p>Стандартты мәндерді аламыз: <span class="math-inline" data-tex="2\times2"></span> терезесі және <span class="math-inline" data-tex="2"></span> қадамы. Қадам терезе өлшеміне тең болғандықтан, терезелер қабаттаспайды, 6×6 карта дәл тоғыз бөлікке бөлінеді.</p><div class="math-display" data-tex="f=2,\ s=2:\qquad H_{out}=\left\lfloor\frac{6-2}{2}\right\rfloor+1=3"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · максимум</div><h4>Әр терезеден ең күшті жауап қалады</h4><p>Сол жақ жоғарғы терезеде активация жоққа жуық, одан 1 қалады. Оң жақ жоғарғысында сызықтың оң жиегінің жауаптары тұр, одан 47 қалады. Терезе максимумы «белгі нақты қай жерде болды?» емес, «белгі мұнда мүлде болды ма?» деген сұраққа жауап береді.</p><div class="math-display" data-tex="\max\begin{bmatrix}0&amp;0\\0&amp;1\end{bmatrix}=1,\qquad \max\begin{bmatrix}18&amp;47\\14&amp;44\end{bmatrix}=47"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · нәтиже</div><h4>6×6 карта 3×3 болды</h4><p>Деректер төрт есе азайды, келесі қабаттар жылдамырақ есептеледі, ал әр бөліктің ең күшті жауабы сақталды. Сонымен қатар ұсақ жылжулардың бір бөлігі жойылды: жиек терезе ішінде бір ұяшыққа жылжыса, максимум сол сан болып қалар еді.</p><div class="math-display" data-tex="A\in\mathbb{R}^{6\times6}\;\longrightarrow\;\text{MaxPool}_{2,2}(A)\in\mathbb{R}^{3\times3},\qquad 36\to9"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · average pooling</div><h4>Екінші нұсқа: максимум орнына орташа мән</h4><p>Average pooling терезені орташалайды, сондықтан жеке күшті жауаптарды бәсеңдетеді: 47 мен 44 орнына 30,75 пен 32,00 шығады. Бүгінде max pooling әлдеқайда жиі қолданылады, ал орташа мән әдетте желінің ең соңында, global average pooling түрінде кездеседі.</p><div class="math-display" data-tex="\frac{18+47+14+44}{4}=30{,}75,\qquad\text{ал}\qquad\max=47"></div></div>
    <div class="step-panel"><div class="step-kicker">5-қадам · арналар</div><h4>Pooling әр арнамен бөлек жұмыс істейді</h4><p>Ол тек биіктік пен енді кішірейтеді, арналарды ешқашан араластырмайды, сондықтан тереңдік өзгеріссіз өтеді. Басқа гиперпараметрлерде де сол формула жұмыс істейді: қадамы 1 болатын <span class="math-inline" data-tex="3\times3"></span> терезесі 5×5-ті 3×3-ке айналдырады.</p><div class="math-display" data-tex="[n_C,5,5]\;\xrightarrow{\;f=3,\ s=1\;}\;[n_C,3,3],\qquad\text{параметр саны: }0"></div></div>
    <div class="step-panel"><div class="step-kicker">6-қадам · жылжу</div><h4>Сурет жылжығанда карта да жылжиды, ал максимум өзгермейді</h4><p>Сол цифрды бір пиксельге солға жылжытайық. Белгілер картасы да дәл бір ұяшыққа жылжиды: мұны әр ұяшықты салыстырып тексеруге болады және бұл эквиварианттылық деп аталады. Ал карта бойынша максимум мүлде өзгермейді: 47 сол 47 болып қалады. 4-бөлімдегі толық байланысқан үлгінің дәлдігі дәл осындай жылжуда 97,0%-дан 43,7%-ға түскен еді.</p><div class="math-display" data-tex="A^{\text{жылжу}}_{i,j-1}=A_{ij},\qquad \max_{ij}A^{\text{жылжу}}=\max_{ij}A=47"></div></div>
  </div>
</div>

<div class="callout"><strong>Орама эквивариантты, pooling төзімділік қосады.</strong> Ораманың өзі жауапты орынға тәуелсіз етпейді: ол белгіні объектімен бірге жылжытады. Инварианттылық тек агрегациядан кейін пайда болады: max pooling, global average pooling немесе кішірейтілген картаның үстіндегі соңғы сызықтық қабат.</div>

---

## 10-бөлім. Рецептивті өріс: терең қабат нені көреді

<p>
  Бірінші картаның ұяшығы бастапқы суреттің 3×3 терезесіне тәуелді. Екінші орама қабатының ұяшығы <em>бірінші картаның</em> 3×3 терезесіне қарайды, бірақ ол картаның әр ұяшығы кірістің өз терезесінен жиналған. Сондықтан бастапқы суретте ол жанама түрде 5×5 пиксельді көреді. Бұл оның <strong>рецептивті өрісі</strong> деп аталады.
</p>

<div class="stage step-stage" id="rf-stage" data-stage="receptive" tabindex="0">
  <div class="stage-figure"><svg id="rf-viz" viewBox="0 0 960 590" role="img" aria-label="Екі орама қабаты арқылы рецептивті өрістің өсуі"><g data-canvas=""></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel"><div class="step-kicker">1-қадам · бірінші қабат</div><h4>Conv 1-дің бір ұяшығы тоғыз пиксельді тікелей көреді</h4><p>Сызықтар картаның таңдалған ұяшығын ол есептелген кіріс терезесімен жалғайды. Терезеден тыс бірде-бір пиксель оған әсер етпейді.</p><div class="math-display" data-tex="r_1=K_1=3,\qquad 3\times3=9\ \text{пиксель}"></div></div>
    <div class="step-panel"><div class="step-kicker">2-қадам · екінші қабат</div><h4>Conv 2-нің бір ұяшығы Conv 1-дің 3×3 ұяшығын көреді</h4><p>Оның өз кірісінде, яғни бірінші қабаттың картасында, аймақ өлшемі бұрынғыша 3×3. Екінші қабат кірісінің орамадан шыққанын білмейді; ол үшін бұл кәдімгі тензор.</p><div class="math-display" data-tex="A^{(1)}\in\mathbb{R}^{6\times6}\;\xrightarrow{\;K_2=3\;}\;A^{(2)}\in\mathbb{R}^{4\times4}"></div></div>
    <div class="step-panel"><div class="step-kicker">3-қадам · жанама аймақ</div><h4>Бастапқы суретте бұл енді 5×5</h4><p>Бірінші қабаттың көрші терезелері қабаттасады және бір-бірінен бір пиксельге жылжыған. Олардың бірігуі кірістің бес жолы мен бес бағанын жабады: 64 пиксельдің 25-і, суреттің 40%-ға жуығы, ал бірінші қабатта 9 ғана.</p><div class="math-display" data-tex="r_2=r_1+(K_2-1)=3+2=5,\qquad 5\times5=25\ \text{пиксель}"></div></div>
    <div class="step-panel"><div class="step-kicker">4-қадам · жалпы рекурсия</div><h4>Тереңдік контексті ядролар өскеннен жылдамырақ жинайды</h4><p>Біз бұрынғыша Conv 2-нің <em>дәл сол</em> ұяшығына қараймыз, сондықтан оның белгіленуі өзгермейді. Оның сол жаққа қарай неге жайылатыны өзгереді: өз кірісінде бұл Conv 1-дің 3×3 ұяшығы, ал олар қабаттаса отырып, кірістің 5×5 пикселін жабады. Қадам 1 болғанда әр қабат рецептивті өріске <span class="math-inline" data-tex="K-1"></span> қосады; бір жерде stride немесе pooling болса, көрші ұяшықтар арасындағы жинақталған <span class="math-inline" data-tex="j"></span> қадамы өседі де, келесі қабат сонша есе көп қосады.</p><div class="math-display" data-tex="r_l=r_{l-1}+(K_l-1)\,j_{l-1},\qquad j_l=j_{l-1}S_l"></div></div>
  </div>
</div>

<div class="callout"><strong>Үш 3×3 қабат бір 7×7 қабатпен бірдей аймақты көреді</strong> (<span class="math-inline" data-tex="3\to5\to7"></span>), бірақ 49 орнына <span class="math-inline" data-tex="3\cdot9=27"></span> салмақ жұмсайды және екі қосымша бейсызықтығы бар. Сондықтан қазіргі желілер кішкентай ядролардан құралады.</div>

---

<style>
  .cnn-svg text { font-family: Helvetica, Arial, sans-serif; }
  .cnn-svg .v-title { font-size: 19px; font-weight: 700; fill: #111; }
  .cnn-svg .v-small { font-size: 13px; fill: #5E5850; }
  .cnn-svg .v-tiny  { font-size: 11px; fill: #5E5850; }
  .cnn-svg .layer-name { font-size: 13px; font-weight: 700; fill: #111; }
  .cnn-svg .box-blue   { fill:#EAF2FA; stroke:#3576C0; stroke-width:2; }
  .cnn-svg .box-yellow { fill:#FFF8D9; stroke:#C29E08; stroke-width:2; }
  .cnn-svg .box-green  { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
  .cnn-svg .box-red    { fill:#FDECEC; stroke:#C30B0A; stroke-width:2; }
  .cnn-svg .edge-green { stroke:#73B222; stroke-width:2; fill:none; }
  .cnn-svg .edge-red   { stroke:#C30B0A; stroke-width:2; fill:none; }
  .cnn-svg .formula-bg { fill:#FAFAF8; stroke:#E4E1D7; stroke-width:1.5; }
  .step-stage .stage-figure text, .lab .stage-figure text { font-family: Helvetica, Arial, sans-serif; }
  .stage-figure .viz-title { font-size: 18px; font-weight: 700; }
  .stage-figure .viz-label { font-size: 15px; }
  .stage-figure .viz-small { font-size: 13px; fill: #5E5850; }
  .stage-figure .viz-blue { fill: #3576C0; }
  .stage-figure .viz-green { fill: #4E8A14; }
  .stage-figure .viz-red { fill: #C30B0A; }
  .stage-figure .viz-yellow { fill: #9A7D06; }
  .stage-figure foreignObject { overflow: hidden; }
  .stage-figure [data-key] { transition: opacity .22s ease; }
  .stage-figure .is-dim { opacity: .12; }
  .stage-figure .is-hidden { display: none; }
  .stage-figure .is-focus text { font-weight: 700; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .step-panel h4 { font-size: 20px; font-weight: 750; margin: 0 0 6px; line-height: 1.3; }
  @media (prefers-reduced-motion: reduce) { .stage-figure [data-key] { transition: none; } }
</style>

## 11-бөлім. Ораманы оқыту: қолмен есептеуге болатын желі

<p>
  Осыған дейін цифр желімен тек алға жүрді, ал фильтрлерді қолмен бердік. Бірақ орама қабаты 3-бөлімдегі классификатормен бірдей циклмен оқытылады: forward → loss → backward → update. Мұнда жаңасы біреу: орама мен пулингтің жергілікті туындылары. Кері өтудің әр саны экранға сыюы үшін есепті қағазда қайта есептеуге болатын желіге дейін кішірейтеміз.
</p>

<p>
  Кіріс: 1-бөлімдегідей, 0…16 жарықтықтары 16-ға бөлінген 5×5 сурет. Ол қолмен таңдалған: <code>digits</code> жинағында мұндай бөлік жоқ, сондықтан бұл №1330 объект емес, бөлек оқу мысалы. Әрі қарай төрт амал бар: бір 3×3 фильтрі (5-бөлімдегі тік жиек детекторы, тек ортасындағы салмағы 0,5) және ортақ <span class="math-inline" data-tex="b=0{,}2"></span> ығысуы бар орама, ReLU, терезесі 2×2, қадамы 1 болатын max-пулинг және екі класқа арналған сызықтық қабат. Соңында softmax пен cross-entropy тұр. Салмақтар қолмен берілген, оқытылмаған.
</p>

<div class="math-display" data-tex="K=\begin{bmatrix}1&amp;0&amp;-1\\1&amp;0{,}5&amp;-1\\1&amp;0&amp;-1\end{bmatrix},\quad b=0{,}2,\qquad W=\begin{bmatrix}0{,}6&amp;-0{,}6&amp;0{,}3&amp;-0{,}1\\-0{,}5&amp;0{,}5&amp;-0{,}2&amp;0{,}2\end{bmatrix},\quad \mathbf c=\begin{bmatrix}1\\0{,}8\end{bmatrix}"></div>

<div class="math-display" data-tex="X\in\mathbb{R}^{5\times5}\;\xrightarrow{\;K,\,b\;}\;Z\in\mathbb{R}^{3\times3}\;\xrightarrow{\;\mathrm{ReLU}\;}\;A\;\xrightarrow{\;\text{maxpool}\;}\;P\in\mathbb{R}^{2\times2}\;\xrightarrow{\;W,\,\mathbf c\;}\;\mathbf z\in\mathbb{R}^{2}\;\to\;\hat{\mathbf p},\ \mathcal L"></div>

<div class="stage" id="stageArch" tabindex="0" aria-label="Шағын орама желісінің архитектурасы">
  <div class="stage-figure">
    <svg class="cnn-svg" id="ar-svg" viewBox="0 0 940 298" role="img" aria-label="Блоктар тізбегі: кіріс, орама, ReLU, пулинг, сызықтық қабат, softmax, шығын">
      <defs><marker id="ar-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker></defs>
      <text x="30" y="40" class="v-title">Алты блок, параметрлер тек сарыларында</text>
      <text x="30" y="62" class="v-small">Көк: деректер, сары: оқытылатын амал, жасыл: активация мен пулинг, қызыл: шығын.</text>
      <g data-key="ar-x"><rect x="24" y="96" width="96" height="150" rx="10" class="box-blue"/><text x="72" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 72 171)">Input</text><foreignObject x="32.0" y="247.8" width="80" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="X"></span> · <span data-tex="5\times 5"></span></span></div></foreignObject><foreignObject x="19.5" y="268.5" width="105" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850;font-weight:400"><span><span data-tex="0"></span> параметр</span></div></foreignObject></g>
      <g data-key="ar-c"><path d="M120 171 L150 171" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="120.0" y="128.6" width="30" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="X"></div></foreignObject><rect x="152" y="96" width="110" height="150" rx="10" class="box-yellow"/><text x="207" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 207 171)">Conv</text><foreignObject x="154.5" y="247.8" width="105" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="K"></span> · <span data-tex="3\times 3"></span>, <span data-tex="b"></span></span></div></foreignObject><foreignObject x="152.0" y="268.5" width="110" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850;font-weight:400"><span><span data-tex="10"></span> параметр</span></div></foreignObject></g>
      <g data-key="ar-r"><path d="M262 171 L292 171" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="262.0" y="128.6" width="30" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="Z"></div></foreignObject><rect x="294" y="96" width="96" height="150" rx="10" class="box-green"/><text x="342" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 342 171)">ReLU</text><foreignObject x="285.5" y="247.8" width="113" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="A=\max(0,Z)"></div></foreignObject><foreignObject x="289.5" y="268.5" width="105" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850;font-weight:400"><span><span data-tex="0"></span> параметр</span></div></foreignObject></g>
      <g data-key="ar-p"><path d="M390 171 L420 171" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="390.0" y="128.6" width="30" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="A"></div></foreignObject><rect x="422" y="96" width="104" height="150" rx="10" class="box-green"/><text x="474" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 474 171)">MaxPool</text><foreignObject x="434.0" y="247.8" width="80" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="P"></span> · <span data-tex="2\times 2"></span></span></div></foreignObject><foreignObject x="421.5" y="268.5" width="105" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850;font-weight:400"><span><span data-tex="0"></span> параметр</span></div></foreignObject></g>
      <g data-key="ar-f"><path d="M526 171 L556 171" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="526.0" y="128.6" width="30" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf p"></div></foreignObject><rect x="558" y="96" width="110" height="150" rx="10" class="box-yellow"/><text x="613" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 613 171)">Linear</text><foreignObject x="528.5" y="247.8" width="169" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W"></span> · <span data-tex="2\times 4"></span>, <span data-tex="\mathbf c"></span></span></div></foreignObject><foreignObject x="558.0" y="268.5" width="110" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850;font-weight:400"><span><span data-tex="10"></span> параметр</span></div></foreignObject></g>
      <g data-key="ar-s"><path d="M668 171 L698 171" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="668.0" y="128.6" width="30" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z"></div></foreignObject><rect x="700" y="96" width="96" height="150" rx="10" class="box-green"/><text x="748" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 748 171)">Softmax</text><foreignObject x="659.5" y="247.8" width="177" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="\hat{\mathbf p}"></span> · <span data-tex="2"></span></span></div></foreignObject><foreignObject x="695.5" y="268.5" width="105" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850;font-weight:400"><span><span data-tex="0"></span> параметр</span></div></foreignObject></g>
      <g data-key="ar-l"><path d="M796 171 L826 171" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="796.0" y="128.6" width="30" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\hat{\mathbf p}"></div></foreignObject><rect x="828" y="96" width="96" height="150" rx="10" class="box-red"/><text x="876" y="171" text-anchor="middle" class="layer-name" transform="rotate(-90 876 171)">Loss</text><foreignObject x="823.5" y="247.8" width="105" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathcal L"></div></foreignObject></g>
                                                    </svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ar-x" data-focus="ar-x"><div class="step-kicker">1-қадам · кіріс</div><h4>Жиырма бес жарықтық</h4><p>16-ға бөлінген 5×5 сурет. Бұл жалғыз деректер; қалғанының бәрін желі осыдан және өз салмақтарынан есептейді.</p></div>
    <div class="step-panel" data-on="ar-x ar-c" data-focus="ar-c"><div class="step-kicker">2-қадам · орама</div><h4>Бір 3×3 фильтр және ортақ ығысу</h4><p>3×3 терезе 5×5 суретке тоғыз тәсілмен сыяды, сондықтан <span class="math-inline" data-tex="Z"></span> шығысының өлшемі 3×3. Салмақтар тоғыз позицияның бәріне ортақ.</p></div>
    <div class="step-panel" data-on="ar-c ar-r" data-focus="ar-r"><div class="step-kicker">3-қадам · ReLU</div><h4>Теріс мәндер нөлге айналады</h4><p>ReLU-дың параметрлері жоқ, бірақ жады бар: қай ұяшықтар оң болып шыққаны backward градиентті қайда өткізетінін анықтайды.</p></div>
    <div class="step-panel" data-on="ar-r ar-p" data-focus="ar-p"><div class="step-kicker">4-қадам · пулинг</div><h4>Қадамы 1 болатын 2×2 терезе</h4><p>Мұнда қадам екі емес, бір, сондықтан терезелер қабаттасады, 3×3-тен 2×2 шығады. Кері өтуде бұл қабаттасу үлестердің қосындысына айналады.</p></div>
    <div class="step-panel" data-on="ar-p ar-f" data-focus="ar-f"><div class="step-kicker">5-қадам · сызықтық қабат</div><h4>Төрт сан → екі логит</h4><p>2×2 картаны төрт саннан тұратын векторға созамыз, әрі қарай кәдімгі толық байланысқан қабат келеді. Мұнда тағы 10 параметр бар.</p></div>
    <div class="step-panel" data-on="ar-f ar-s" data-focus="ar-s"><div class="step-kicker">6-қадам · softmax</div><h4>Екі логит → екі ықтималдық</h4><p>Экспонента және нормалау. Дұрыс кластың индексі 1.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-r ar-p ar-f ar-s ar-l" data-focus="ar-l"><div class="step-kicker">7-қадам · шығын</div><h4>Бүкіл желі бір санға келеді</h4><p>Cross-entropy үлестірімді <span class="math-inline" data-tex="\mathcal L"></span> скалярына жинайды. Барлық параметрдің туындысы осы сан үшін алынады.</p></div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, бағыттауыш пернелермен жүріңіз.</p>

<div class="callout">
  <strong>Жиырма параметр, төрт амал.</strong> Орама бөлігі мен толық байланысқан бөлік он салмақтан сақтайды; ReLU, пулинг және softmax оқытылмайды. Әрі қарай бір объектіні бүкіл тізбектен өткізіп, градиентті артқа қайтарамыз.
</div>

---

## 12-бөлім. Формулалардағы forward

<p>
  Алдымен әр амалдың сансыз жалпы түрі. Орама тоғыз «пиксель × салмақ» көбейтіндісін қосып, ығысуды қосады; ReLU теріс мәндерді кеседі; пулинг терезе максимумын алады; сызықтық қабат матрицалық көбейтуді орындайды; тізбекті softmax пен cross-entropy аяқтайды.
</p>

<div class="stage" id="stageFF" tabindex="0" aria-label="Орама желісінің тура өтуі формулалармен">
  <div class="stage-figure">
    <svg class="cnn-svg" id="ff-svg" viewBox="0 0 940 240" role="img" aria-label="Тура өтудің әр қабатының формулалары">
      <defs><marker id="ff-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker></defs>
      <text x="30" y="38" class="v-title">Forward: әр қабаттың формуласы</text>
      <g data-key="ff-x"><rect x="24" y="70" width="92" height="150" rx="10" class="box-blue"/><text x="70" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 70 145)">Input</text></g>
      <g data-key="ff-c"><path d="M116 145 L146 145" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="148" y="70" width="104" height="150" rx="10" class="box-yellow"/><text x="200" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 200 145)">Conv</text></g>
      <g data-key="ff-r"><path d="M252 145 L282 145" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="284" y="70" width="92" height="150" rx="10" class="box-green"/><text x="330" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 330 145)">ReLU</text></g>
      <g data-key="ff-p"><path d="M376 145 L406 145" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="408" y="70" width="100" height="150" rx="10" class="box-green"/><text x="458" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 458 145)">MaxPool</text></g>
      <g data-key="ff-f"><path d="M508 145 L538 145" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="540" y="70" width="104" height="150" rx="10" class="box-yellow"/><text x="592" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 592 145)">Linear</text></g>
      <g data-key="ff-s"><path d="M644 145 L674 145" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="676" y="70" width="92" height="150" rx="10" class="box-green"/><text x="722" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 722 145)">Softmax</text></g>
      <g data-key="ff-l"><path d="M768 145 L798 145" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="800" y="70" width="120" height="150" rx="10" class="box-red"/><text x="860" y="145" text-anchor="middle" class="layer-name" transform="rotate(-90 860 145)">Loss</text></g>
                                                    </svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ff-x" data-focus="ff-x"><div class="step-kicker">1-қадам · кіріс және параметрлер</div><h4>Бір forward кезінде не өзгермейді</h4><div class="math-display" data-fwdf-tex="fx"></div><p><span class="math-inline" data-tex="X"></span> матрицасы, <span class="math-inline" data-tex="K"></span> ядросы, <span class="math-inline" data-tex="b"></span> ығысуы, <span class="math-inline" data-tex="W"></span> матрицасы және <span class="math-inline" data-tex="\mathbf c"></span> векторы өзгермейді.</p></div>
    <div class="step-panel" data-on="ff-x ff-c" data-focus="ff-c"><div class="step-kicker">2-қадам · орама</div><h4>Бір ұяшық: тоғыз көбейтінді және ығысу</h4><div class="math-display" data-fwdf-tex="fc"></div><p>Ядро тоғыз позицияның бәрінде бірдей салмақтарды қолданады (weight sharing).</p></div>
    <div class="step-panel" data-on="ff-c ff-r" data-focus="ff-r"><div class="step-kicker">3-қадам · ReLU</div><h4>Әр ұяшықты төменнен кесу</h4><div class="math-display" data-fwdf-tex="fr"></div><p>Жауап оң болған жерде туынды 1-ге, қалған ұяшықтарда 0-ге тең.</p></div>
    <div class="step-panel" data-on="ff-r ff-p" data-focus="ff-p"><div class="step-kicker">4-қадам · max-пулинг</div><h4>2×2 терезе бойынша максимум</h4><div class="math-display" data-fwdf-tex="fp"></div><p>Әр терезедегі жеңген ұяшықтың адресін сақтаймыз: ол backward кезінде керек болады.</p></div>
    <div class="step-panel" data-on="ff-p ff-f" data-focus="ff-f"><div class="step-kicker">5-қадам · сызықтық қабат</div><h4>Векторға созып, матрицаға көбейтеміз</h4><div class="math-display" data-fwdf-tex="ff"></div><p>2×2 карта төрт саннан тұратын <span class="math-inline" data-tex="\mathbf p"></span> векторына айналады, содан кейін <span class="math-inline" data-tex="\mathbf z=W\mathbf p+\mathbf c"></span>.</p></div>
    <div class="step-panel" data-on="ff-f ff-s" data-focus="ff-s"><div class="step-kicker">6-қадам · softmax</div><h4>Логиттер → ықтималдықтар</h4><div class="math-display" data-fwdf-tex="fs"></div><p>Есептеу тұрақты болуы үшін максимумды азайтып, экспоненталарды нормалаймыз.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-r ff-p ff-f ff-s ff-l" data-focus="ff-l"><div class="step-kicker">7-қадам · loss</div><h4>Дұрыс кластың ықтималдығынан минус логарифм</h4><div class="math-display" data-fwdf-tex="fl"></div><p>Дұрыс кластың индексі 1; <span class="math-inline" data-tex="p_1"></span> бірге неғұрлым жақын болса, loss соғұрлым аз.</p></div>
  </div>
</div>

<div class="callout">
  <strong>Бес формула бүкіл тура өтуді сипаттайды.</strong> Орама мен сызықтық қабат: параметрлері бар сызықтық амалдар. ReLU, пулинг, softmax: өзгермейтін бейсызықтықтар. Backward осы тізбекті оңнан солға қарай өтеді.
</div>

### Сол forward матрица элементтері бойынша

<p>Сандардағы сол толық өту, бірақ элементтермен: сандар орнында <span class="math-inline" data-tex="X_{ij}"></span>. Ағымдағы қадам жоғарыда көрінеді; «Келесі» басылғанда келесі матрица қосылады.</p>

<div class="stage" id="stageSF" tabindex="0" aria-label="Сол forward матрица элементтері бойынша">
  <div class="stage-figure">
<svg class="cnn-svg" id="sf-svg" viewBox="0 0 960 470" role="img" aria-label="Элементтер бойынша forward: толық цикл">
<defs><marker id="sf-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="51.2" y="19.2" width="69" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="X"></span> кірісі</span></div></foreignObject><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="171.6" y="19.2" width="91" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="Z"></span> орамасы</span></div></foreignObject><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="314.1" y="19.2" width="69" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>ReLU <span data-tex="A"></span></span></div></foreignObject><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="438.0" y="19.2" width="84" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="P"></span> пулингі</span></div></foreignObject><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="521.4" y="19.2" width="180" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf p,\ \mathbf z"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="645.4" y="19.2" width="195" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>softmax <span data-tex="\hat{\mathbf p}"></span></span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="806.3" y="19.2" width="136" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><foreignObject x="103.5" y="43.2" width="753" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>элементтер бойынша бүкіл forward: <span data-tex="X\to Z\to A\to P\to\mathbf p\to\mathbf z\to\hat{\mathbf p}\to\mathcal L"></span></span></div></foreignObject>
<g data-key="sf-m0" data-only="1"><rect x="40" y="100" width="210" height="190" fill="#3576C0" fill-opacity="0.1"/><line x1="82" y1="100" x2="82" y2="290" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="124" y1="100" x2="124" y2="290" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="166" y1="100" x2="166" y2="290" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="208" y1="100" x2="208" y2="290" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="250" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="250" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="214" x2="250" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="252" x2="250" y2="252" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 295 L 39 295" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 251 95 L 257 95 L 257 295 L 251 295" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="38.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{00}"></div></foreignObject><foreignObject x="80.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{01}"></div></foreignObject><foreignObject x="122.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{02}"></div></foreignObject><foreignObject x="164.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{03}"></div></foreignObject><foreignObject x="206.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{04}"></div></foreignObject><foreignObject x="38.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{10}"></div></foreignObject><foreignObject x="80.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{11}"></div></foreignObject><foreignObject x="122.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{12}"></div></foreignObject><foreignObject x="164.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{13}"></div></foreignObject><foreignObject x="206.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{14}"></div></foreignObject><foreignObject x="38.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{20}"></div></foreignObject><foreignObject x="80.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{21}"></div></foreignObject><foreignObject x="122.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{22}"></div></foreignObject><foreignObject x="164.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{23}"></div></foreignObject><foreignObject x="206.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{24}"></div></foreignObject><foreignObject x="38.0" y="219.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{30}"></div></foreignObject><foreignObject x="80.0" y="219.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{31}"></div></foreignObject><foreignObject x="122.0" y="219.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{32}"></div></foreignObject><foreignObject x="164.0" y="219.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{33}"></div></foreignObject><foreignObject x="206.0" y="219.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{34}"></div></foreignObject><foreignObject x="38.0" y="257.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{40}"></div></foreignObject><foreignObject x="80.0" y="257.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{41}"></div></foreignObject><foreignObject x="122.0" y="257.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{42}"></div></foreignObject><foreignObject x="164.0" y="257.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{43}"></div></foreignObject><foreignObject x="206.0" y="257.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="X_{44}"></div></foreignObject><foreignObject x="106.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="5\times 5"></div></foreignObject><foreignObject x="102.5" y="292.5" width="85" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> · <span data-tex="5\times 5"></span></span></div></foreignObject></g>
<g data-key="sf-a1" data-only="1"><path d="M258 195.0 L312 195.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m1" data-only="1"><rect x="320" y="100" width="144" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="368" y1="100" x2="368" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="416" y1="100" x2="416" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="320" y1="138" x2="464" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="320" y1="176" x2="464" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 319 95 L 313 95 L 313 219 L 319 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 465 95 L 471 95 L 471 219 L 465 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="321.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{00}"></div></foreignObject><foreignObject x="369.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{01}"></div></foreignObject><foreignObject x="417.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{02}"></div></foreignObject><foreignObject x="321.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{10}"></div></foreignObject><foreignObject x="369.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{11}"></div></foreignObject><foreignObject x="417.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{12}"></div></foreignObject><foreignObject x="321.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{20}"></div></foreignObject><foreignObject x="369.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{21}"></div></foreignObject><foreignObject x="417.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{22}"></div></foreignObject><foreignObject x="353.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="349.5" y="216.5" width="85" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="Z"></span> · <span data-tex="3\times 3"></span></span></div></foreignObject></g>
<g data-key="sf-a2" data-only="1"><path d="M472 157.0 L532 157.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m2" data-only="1"><rect x="540" y="100" width="144" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="588" y1="100" x2="588" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="636" y1="100" x2="636" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="540" y1="138" x2="684" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="540" y1="176" x2="684" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 539 95 L 533 95 L 533 219 L 539 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 685 95 L 691 95 L 691 219 L 685 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="541.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{00}"></div></foreignObject><foreignObject x="589.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{01}"></div></foreignObject><foreignObject x="637.0" y="105.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{02}"></div></foreignObject><foreignObject x="541.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{10}"></div></foreignObject><foreignObject x="589.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{11}"></div></foreignObject><foreignObject x="637.0" y="143.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{12}"></div></foreignObject><foreignObject x="541.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{20}"></div></foreignObject><foreignObject x="589.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{21}"></div></foreignObject><foreignObject x="637.0" y="181.4" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A_{22}"></div></foreignObject><foreignObject x="573.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="496.0" y="216.5" width="232" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="A=\operatorname{ReLU}(Z)"></div></foreignObject></g>
<g data-key="sf-a3" data-only="1"><path d="M692 157.0 L752 157.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m3" data-only="1"><rect x="760" y="100" width="112" height="88" fill="#73B222" fill-opacity="0.1"/><line x1="816" y1="100" x2="816" y2="188" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="144" x2="872" y2="144" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 759 95 L 753 95 L 753 193 L 759 193" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 873 95 L 879 95 L 879 193 L 873 193" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="765.0" y="110.5" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="P_{00}"></div></foreignObject><foreignObject x="821.0" y="110.5" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="P_{01}"></div></foreignObject><foreignObject x="765.0" y="154.5" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="P_{10}"></div></foreignObject><foreignObject x="821.0" y="154.5" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="P_{11}"></div></foreignObject><foreignObject x="777.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="2\times 2"></div></foreignObject><foreignObject x="726.0" y="190.5" width="85" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="P"></span> · <span data-tex="2\times 2"></span></span></div></foreignObject></g>
<g data-key="sf-c1" data-only="1"><path d="M816.0 188 L816.0 300 L20 300 L20 372.0 L60 372.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m4a" data-only="1"><rect x="60" y="350" width="216" height="44" fill="#73B222" fill-opacity="0.1"/><line x1="114" y1="350" x2="114" y2="394" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="168" y1="350" x2="168" y2="394" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="222" y1="350" x2="222" y2="394" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 399 L 59 399" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 277 345 L 283 345 L 283 399 L 277 399" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="64.0" y="359.1" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{0}"></div></foreignObject><foreignObject x="118.0" y="359.1" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{1}"></div></foreignObject><foreignObject x="172.0" y="359.1" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{2}"></div></foreignObject><foreignObject x="226.0" y="359.1" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{3}"></div></foreignObject><foreignObject x="129.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 4"></div></foreignObject><foreignObject x="91.0" y="396.5" width="154" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="\mathbf p"></span> · <span data-tex="1\times 4"></span></span></div></foreignObject></g>
<g data-key="sf-a5" data-only="1"><path d="M284 372.0 L336 372.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m4b" data-only="1"><rect x="340" y="350" width="128" height="44" fill="#73B222" fill-opacity="0.1"/><line x1="404" y1="350" x2="404" y2="394" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 339 345 L 333 345 L 333 399 L 339 399" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 469 345 L 475 345 L 475 399 L 469 399" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="349.0" y="359.1" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{0}"></div></foreignObject><foreignObject x="413.0" y="359.1" width="46" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Z_{1}"></div></foreignObject><foreignObject x="365.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 2"></div></foreignObject><foreignObject x="236.0" y="396.5" width="336" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="\mathbf z=W\mathbf p+\mathbf c"></span> · <span data-tex="1\times 2"></span></span></div></foreignObject></g>
<g data-key="sf-a6" data-only="1"><path d="M476 372.0 L556 372.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m5" data-only="1"><rect x="560" y="350" width="128" height="44" fill="#73B222" fill-opacity="0.1"/><line x1="624" y1="350" x2="624" y2="394" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 559 345 L 553 345 L 553 399 L 559 399" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 689 345 L 695 345 L 695 399 L 689 399" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="569.0" y="360.5" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\hat p_{0}"></div></foreignObject><foreignObject x="633.0" y="360.5" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\hat p_{1}"></div></foreignObject><foreignObject x="585.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 2"></div></foreignObject><foreignObject x="521.0" y="396.5" width="206" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="\hat{\mathbf p}"></span> · <span data-tex="1\times 2"></span></span></div></foreignObject></g>
<g data-key="sf-a7" data-only="1"><path d="M696 372.0 L776 372.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m6" data-only="1"><rect x="780" y="350" width="80" height="44" fill="#C30B0A" fill-opacity="0.12"/><path d="M 779 345 L 773 345 L 773 399 L 779 399" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 399 L 861 399" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="755.5" y="353.2" width="129" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\mathcal L"></div></foreignObject><text x="820.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">loss</text><foreignObject x="764.5" y="396.5" width="111" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="sf-tab0" data-only="1"><rect x="22.0" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab1" data-only="1"><rect x="153.4" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab2" data-only="1"><rect x="284.9" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab3" data-only="1"><rect x="416.3" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab4" data-only="1"><rect x="547.7" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab5" data-only="1"><rect x="679.1" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab6" data-only="1"><rect x="810.6" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-f0" data-only="1"><rect x="34" y="94" width="222" height="202" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f1" data-only="1"><rect x="314" y="94" width="156" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f2" data-only="1"><rect x="534" y="94" width="156" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f3" data-only="1"><rect x="754" y="94" width="124" height="100" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f4" data-only="1"><rect x="54" y="344" width="228" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f4b" data-only="1"><rect x="334" y="344" width="140" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f5" data-only="1"><rect x="554" y="344" width="140" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f6" data-only="1"><rect x="774" y="344" width="92" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sf-m0 sf-tab0 sf-f0" data-focus="sf-f0"><div class="step-kicker">1-қадам · кіріс</div><h4><span class="math-inline" data-tex="X"></span> матрицасы символдармен</h4><p>Сол 25 пиксель, бірақ <span class="math-inline" data-tex="X_{ij}"></span> деп белгіленген, индекстер нөлден басталады. Әрі қарай желі оларды барлық қабаттан өткізеді.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-tab1 sf-f1" data-focus="sf-f1"><div class="step-kicker">2-қадам · орама</div><h4><span class="math-inline" data-tex="X\to Z"></span></h4><p>3×3 ядро кіріс бойымен жылжиды; әр ұяшық <span class="math-inline" data-tex="Z_{ij}=b+\sum_{u,v}X_{i+u,\,j+v}K_{uv}"></span>. Шығысы 3×3.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-tab2 sf-f2" data-focus="sf-f2"><div class="step-kicker">3-қадам · ReLU</div><h4><span class="math-inline" data-tex="Z\to A"></span></h4><p>Әр ұяшықта <span class="math-inline" data-tex="A_{ij}=\max(0,Z_{ij})"></span>. Пішін өзгермейді.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-tab3 sf-f3" data-focus="sf-f3"><div class="step-kicker">4-қадам · пулинг</div><h4><span class="math-inline" data-tex="A\to P"></span></h4><p>2×2 терезе бойынша максимум (қадам 1): <span class="math-inline" data-tex="P_{i,j}=\max A[i{:}i{+}2,\,j{:}j{+}2]"></span>. Шығысы 2×2.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-c1 sf-m4a sf-a5 sf-m4b sf-tab4 sf-f4 sf-f4b" data-focus="sf-f4 sf-f4b"><div class="step-kicker">5-қадам · классификатор</div><h4><span class="math-inline" data-tex="P\to\mathbf p\to\mathbf z"></span></h4><p>Картаны <span class="math-inline" data-tex="\mathbf p"></span> жолына (1×4) созамыз. <span class="math-inline" data-tex="z_c=\sum_k p_k W_{ck}+c_c"></span> логиті <span class="math-inline" data-tex="\mathbf p"></span> мен <span class="math-inline" data-tex="W"></span> матрицасының <span class="math-inline" data-tex="c"></span>-жолының скаляр көбейтіндісіне тең.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-c1 sf-m4a sf-a5 sf-m4b sf-a6 sf-m5 sf-tab5 sf-f5" data-focus="sf-f5"><div class="step-kicker">6-қадам · softmax</div><h4><span class="math-inline" data-tex="\mathbf z\to\hat{\mathbf p}"></span></h4><p><span class="math-inline" data-tex="\hat p_c=\dfrac{e^{z_c}}{\sum_k e^{z_k}}"></span>: логиттер ықтималдықтарға айналады.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-c1 sf-m4a sf-a5 sf-m4b sf-a6 sf-m5 sf-a7 sf-m6 sf-tab6 sf-f6" data-focus="sf-f6"><div class="step-kicker">7-қадам · loss</div><h4><span class="math-inline" data-tex="\hat{\mathbf p}\to\mathcal L"></span></h4><p><span class="math-inline" data-tex="\mathcal L=-\log\hat p_y"></span>. Бүкіл желі бір санға келеді.</p></div>
  </div>
</div>

---

## 13-бөлім. Сандардағы forward

<p>
  Енді сол амалдарды біздің объектіге қолданамыз. Ядро тік жиекті іздейді, сондықтан оң жауаптар картаның тек оң бағанында шығады. ReLU-дан кейін <span class="math-inline" data-tex="A"></span> картасының бәрі дерлік нөлге айналады, пулингте тек екі ұяшық жеңеді: <span class="math-inline" data-tex="A_{12}=1{,}7625"></span> және <span class="math-inline" data-tex="A_{22}=1{,}825"></span>. Оларды жасылмен белгілейміз: градиент артқа тек солар арқылы өтеді.
</p>

<div class="stage numeric-stage" id="stageFN" tabindex="0" aria-label="Тура өтудің сандары">
  <div class="stage-figure">
<svg class="cnn-svg" id="fn-svg" viewBox="0 0 960 470" role="img" aria-label="Тура өтудің сандары қадамдар бойынша">
<defs><marker id="fn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="51.2" y="19.2" width="69" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="X"></span> кірісі</span></div></foreignObject><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="171.6" y="19.2" width="91" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="Z"></span> орамасы</span></div></foreignObject><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="314.1" y="19.2" width="69" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.826;font-size:12px;color:#5E5850;font-weight:400"><span>ReLU <span data-tex="A"></span></span></div></foreignObject><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="438.0" y="19.2" width="84" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="P"></span> пулингі</span></div></foreignObject><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="521.4" y="19.2" width="180" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf p,\ \mathbf z"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="645.4" y="19.2" width="195" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>softmax <span data-tex="\hat{\mathbf p}"></span></span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="806.3" y="19.2" width="136" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><text x="480" y="60" text-anchor="middle" font-size="12" fill="#5E5850">әр қадам жаңа матрица қосады; төмен қараған көрсеткі классификаторға апарады</text>
<g data-key="fn-m0" data-only="1"><rect x="40" y="100" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="100" width="40" height="34" fill="rgb(226,230,238)" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="100" width="40" height="34" fill="rgb(142,157,187)" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="100" width="40" height="34" fill="rgb(105,125,165)" stroke="#C9C2B8" stroke-width="1"/><rect x="200" y="100" width="40" height="34" fill="rgb(180,190,210)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="134" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="134" width="40" height="34" fill="rgb(180,190,210)" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="134" width="40" height="34" fill="rgb(105,125,165)" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="134" width="40" height="34" fill="rgb(198,206,221)" stroke="#C9C2B8" stroke-width="1"/><rect x="200" y="134" width="40" height="34" fill="rgb(236,238,243)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="168" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="168" width="40" height="34" fill="rgb(236,238,243)" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="168" width="40" height="34" fill="rgb(217,222,232)" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="168" width="40" height="34" fill="rgb(123,141,176)" stroke="#C9C2B8" stroke-width="1"/><rect x="200" y="168" width="40" height="34" fill="rgb(217,222,232)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="202" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="202" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="202" width="40" height="34" fill="rgb(161,173,198)" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="202" width="40" height="34" fill="rgb(105,125,165)" stroke="#C9C2B8" stroke-width="1"/><rect x="200" y="202" width="40" height="34" fill="rgb(198,206,221)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="236" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="236" width="40" height="34" fill="rgb(217,222,232)" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="236" width="40" height="34" fill="rgb(123,141,176)" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="236" width="40" height="34" fill="rgb(180,190,210)" stroke="#C9C2B8" stroke-width="1"/><rect x="200" y="236" width="40" height="34" fill="rgb(255,255,255)" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 275 L 39 275" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 275 L 241 275" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="28.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="68.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}188"></div></foreignObject><foreignObject x="108.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}750"></div></foreignObject><foreignObject x="148.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}000"></div></foreignObject><foreignObject x="188.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}500"></div></foreignObject><foreignObject x="28.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="68.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}500"></div></foreignObject><foreignObject x="108.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}000"></div></foreignObject><foreignObject x="148.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}375"></div></foreignObject><foreignObject x="188.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}125"></div></foreignObject><foreignObject x="28.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="68.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}125"></div></foreignObject><foreignObject x="108.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}250"></div></foreignObject><foreignObject x="148.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}875"></div></foreignObject><foreignObject x="188.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}250"></div></foreignObject><foreignObject x="28.5" y="206.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="68.5" y="206.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="108.5" y="206.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}625"></div></foreignObject><foreignObject x="148.5" y="206.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}000"></div></foreignObject><foreignObject x="188.5" y="206.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}375"></div></foreignObject><foreignObject x="28.5" y="240.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="68.5" y="240.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}250"></div></foreignObject><foreignObject x="108.5" y="240.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}875"></div></foreignObject><foreignObject x="148.5" y="240.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}500"></div></foreignObject><foreignObject x="188.5" y="240.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="101.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="5\times 5"></div></foreignObject><foreignObject x="97.5" y="272.5" width="85" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> · <span data-tex="5\times 5"></span></span></div></foreignObject></g>
<g data-key="fn-a1" data-only="1"><path d="M245 185.0 L296 185.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m1" data-only="1"><rect x="300" y="100" width="46" height="34" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="346" y="100" width="46" height="34" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="392" y="100" width="46" height="34" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="300" y="134" width="46" height="34" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="346" y="134" width="46" height="34" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="392" y="134" width="46" height="34" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="300" y="168" width="46" height="34" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="346" y="168" width="46" height="34" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="392" y="168" width="46" height="34" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 299 95 L 293 95 L 293 207 L 299 207" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 439 95 L 445 95 L 445 207 L 439 207" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="291.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}55"></div></foreignObject><foreignObject x="337.5" y="104.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}74"></div></foreignObject><foreignObject x="386.0" y="104.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}51"></div></foreignObject><foreignObject x="291.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}61"></div></foreignObject><foreignObject x="337.5" y="138.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}30"></div></foreignObject><foreignObject x="386.0" y="138.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}76"></div></foreignObject><foreignObject x="291.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}55"></div></foreignObject><foreignObject x="337.5" y="172.3" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}49"></div></foreignObject><foreignObject x="386.0" y="172.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}82"></div></foreignObject><foreignObject x="330.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="326.5" y="204.5" width="85" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="Z"></span> · <span data-tex="3\times 3"></span></span></div></foreignObject></g>
<g data-key="fn-a2" data-only="1"><path d="M438 151.0 L486 151.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m2" data-only="1"><rect x="490" y="100" width="46" height="34" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="100" width="46" height="34" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="582" y="100" width="46" height="34" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="490" y="134" width="46" height="34" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="134" width="46" height="34" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="582" y="134" width="46" height="34" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="490" y="168" width="46" height="34" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="168" width="46" height="34" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="582" y="168" width="46" height="34" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 489 95 L 483 95 L 483 207 L 489 207" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 629 95 L 635 95 L 635 207 L 629 207" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="484.0" y="104.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="530.0" y="104.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="576.0" y="104.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}51"></div></foreignObject><foreignObject x="484.0" y="138.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="530.0" y="138.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="576.0" y="138.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}76"></div></foreignObject><foreignObject x="484.0" y="172.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="530.0" y="172.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="576.0" y="172.3" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}82"></div></foreignObject><foreignObject x="520.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="443.0" y="204.5" width="232" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="A=\operatorname{ReLU}(Z)"></div></foreignObject></g>
<g data-key="fn-a3" data-only="1"><path d="M628 151.0 L676 151.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m3" data-only="1"><rect x="680" y="100" width="54" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="734" y="100" width="54" height="40" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="680" y="140" width="54" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="734" y="140" width="54" height="40" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 679 95 L 673 95 L 673 185 L 679 185" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 789 95 L 795 95 L 795 185 L 789 185" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="675.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="729.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}762"></div></foreignObject><foreignObject x="675.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="729.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}825"></div></foreignObject><foreignObject x="695.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="2\times 2"></div></foreignObject><foreignObject x="644.0" y="182.5" width="85" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="P"></span> · <span data-tex="2\times 2"></span></span></div></foreignObject></g>
<g data-key="fn-c1" data-only="1"><path d="M734.0 180 L734.0 300 L20 300 L20 370.0 L60 370.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m4a" data-only="1"><rect x="60" y="350" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="112" y="350" width="52" height="40" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="164" y="350" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="216" y="350" width="52" height="40" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 395 L 59 395" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 269 345 L 275 345 L 275 395 L 269 395" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="54.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="106.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}762"></div></foreignObject><foreignObject x="158.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="210.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}825"></div></foreignObject><foreignObject x="125.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 4"></div></foreignObject><foreignObject x="87.0" y="392.5" width="154" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="\mathbf p"></span> · <span data-tex="1\times 4"></span></span></div></foreignObject></g>
<g data-key="fn-a5" data-only="1"><path d="M276 370.0 L336 370.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m4b" data-only="1"><rect x="340" y="350" width="64" height="40" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="404" y="350" width="64" height="40" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 339 345 L 333 345 L 333 395 L 339 395" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 469 345 L 475 345 L 475 395 L 469 395" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="340.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}24"></div></foreignObject><foreignObject x="407.0" y="358.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="2{,}05"></div></foreignObject><foreignObject x="365.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 2"></div></foreignObject><foreignObject x="236.0" y="392.5" width="336" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="\mathbf z=W\mathbf p+\mathbf c"></span> · <span data-tex="1\times 2"></span></span></div></foreignObject></g>
<g data-key="fn-a6" data-only="1"><path d="M476 370.0 L556 370.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m5" data-only="1"><rect x="560" y="350" width="64" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="624" y="350" width="64" height="40" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 559 345 L 553 345 L 553 395 L 559 395" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 689 345 L 695 345 L 695 395 L 689 395" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="560.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}092"></div></foreignObject><foreignObject x="624.5" y="358.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}908"></div></foreignObject><foreignObject x="585.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 2"></div></foreignObject><foreignObject x="521.0" y="392.5" width="206" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="\hat{\mathbf p}"></span> · <span data-tex="1\times 2"></span></span></div></foreignObject></g>
<g data-key="fn-a7" data-only="1"><path d="M696 370.0 L776 370.0" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m6" data-only="1"><rect x="780" y="350" width="90" height="40" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 779 345 L 773 345 L 773 395 L 779 395" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 871 345 L 877 345 L 877 395 L 871 395" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="791.0" y="358.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}0968"></div></foreignObject><text x="825.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">loss</text><foreignObject x="769.5" y="392.5" width="111" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="fn-tab0" data-only="1"><rect x="22.0" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab1" data-only="1"><rect x="153.4" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab2" data-only="1"><rect x="284.9" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab3" data-only="1"><rect x="416.3" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab4" data-only="1"><rect x="547.7" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab5" data-only="1"><rect x="679.1" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab6" data-only="1"><rect x="810.6" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-f0" data-only="1"><rect x="34" y="94" width="212" height="182" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f1" data-only="1"><rect x="294" y="94" width="150" height="114" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f2" data-only="1"><rect x="484" y="94" width="150" height="114" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f3" data-only="1"><rect x="674" y="94" width="120" height="92" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f4" data-only="1"><rect x="54" y="344" width="220" height="52" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f4b" data-only="1"><rect x="334" y="344" width="140" height="52" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f5" data-only="1"><rect x="554" y="344" width="140" height="52" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f6" data-only="1"><rect x="774" y="344" width="102" height="52" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fn-m0 fn-tab0 fn-f0" data-focus="fn-f0"><div class="step-kicker">1-қадам · кіріс</div><h4>[0, 1] аралығындағы 5×5 матрица</h4><div class="math-display" data-fwdn-tex="fx"></div><p>0…16 бастапқы жарықтықтарын 16-ға бөлгенде дәл екілік бөлшектер шығады.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-tab1 fn-f1" data-focus="fn-f1"><div class="step-kicker">2-қадам · орама</div><h4>Тоғыз жауап, сол жақтағы екі бағанда бәрі теріс</h4><div class="math-display" data-fwdn-tex="fz"></div><p>Фильтр терезенің сол бағанынан оң бағанын азайтады; суреттің сол бөлігінде терезелердің оң жағы жарығырақ, сондықтан жауаптар теріс болады.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-tab2 fn-f2" data-focus="fn-f2"><div class="step-kicker">3-қадам · ReLU</div><h4>Тек оң баған қалады</h4><div class="math-display" data-fwdn-tex="fa"></div><p>Тоғыз ұяшықтың алтауы нөлге айналады. Олардағы ReLU туындысы нөлге тең, backward ол жерден ештеңе өткізбейді.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-tab3 fn-f3" data-focus="fn-f3"><div class="step-kicker">4-қадам · пулинг</div><h4>Екі ұяшық жеңеді</h4><div class="math-display" data-fwdn-tex="fp"></div><p>Екі терезеде максимум нөлге тең (онда бәрі нөлденген), қалған екеуінде <span class="math-inline" data-tex="A_{12}"></span> мен <span class="math-inline" data-tex="A_{22}"></span> жеңеді.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-c1 fn-m4a fn-a5 fn-m4b fn-tab4 fn-f4 fn-f4b" data-focus="fn-f4 fn-f4b"><div class="step-kicker">5-қадам · сызықтық қабат</div><h4>Төрт сан → екі логит</h4><div class="math-display" data-fwdn-tex="flin"></div><p>Созылған <span class="math-inline" data-tex="\mathbf p=[0;\,1{,}7625;\,0;\,1{,}825]"></span> векторы <span class="math-inline" data-tex="W"></span>-ге көбейтіледі.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-c1 fn-m4a fn-a5 fn-m4b fn-a6 fn-m5 fn-tab5 fn-f5" data-focus="fn-f5"><div class="step-kicker">6-қадам · softmax</div><h4>Кластардың ықтималдықтары</h4><div class="math-display" data-fwdn-tex="fsoft"></div><p>Екінші логит үлкенірек, сондықтан дұрыс 1-класс 0,9077 алады.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-c1 fn-m4a fn-a5 fn-m4b fn-a6 fn-m5 fn-a7 fn-m6 fn-tab6 fn-f6" data-focus="fn-f6"><div class="step-kicker">7-қадам · loss</div><h4>Бір сан</h4><div class="math-display" data-fwdn-tex="floss"></div><p>Желі дұрыс класқа сенімді, сондықтан loss аз, бірақ нөл емес.</p></div>
  </div>
</div>

<div class="callout">
  <strong>Картаның тоғыз ұяшығынан loss-қа екеуі жетеді.</strong> Тек <span class="math-inline" data-tex="A_{12}"></span> мен <span class="math-inline" data-tex="A_{22}"></span> ReLU-дан өтіп, пулингте жеңді, сондықтан бүкіл градиентті солардың рецептивті өрістері алады. Қалған ұяшықтар тура өтуге қатысады, бірақ олардың туындысы нөлге айналды.
</div>

---

## 14-бөлім. Forward нені есте сақтауы керек

<p>
  Backward тізбектік ережені қабаттарға оңнан солға қарай қолданады. Әр қабаттың жергілікті туындысын есептеу үшін forward кезінде есептелген шамалар керек. Олар аз және бәрі бізде бар.
</p>

<table class="shape-table">
  <thead><tr><th>Не сақтаймыз</th><th>Пішін</th><th>Backward кезінде не үшін керек</th></tr></thead>
  <tbody>
    <tr><td><span class="math-inline" data-tex="X"></span></td><td><span class="math-inline" data-tex="5\times5"></span></td><td><span class="math-inline" data-tex="dK"></span> үшін: ядро градиенті кіріс пен <span class="math-inline" data-tex="dZ"></span> орамасына тең</td></tr>
    <tr><td>ReLU маскасы <span class="math-inline" data-tex="[Z&gt;0]"></span></td><td><span class="math-inline" data-tex="3\times3"></span></td><td><span class="math-inline" data-tex="dA"></span>-ны тек жауап оң болған жерде өткізеді</td></tr>
    <tr><td>пулингте жеңген ұяшықтардың адрестері</td><td><span class="math-inline" data-tex="2\times2\to3\times3"></span></td><td><span class="math-inline" data-tex="dP"></span> мәндерін <span class="math-inline" data-tex="dA"></span>-ның тиісті ұяшығына бағыттайды</td></tr>
    <tr><td><span class="math-inline" data-tex="\mathbf p"></span> (созылған карта)</td><td><span class="math-inline" data-tex="4"></span></td><td><span class="math-inline" data-tex="dW=d\mathbf z\,\mathbf p^{\top}"></span> үшін</td></tr>
    <tr><td><span class="math-inline" data-tex="\hat{\mathbf p}"></span> (softmax)</td><td><span class="math-inline" data-tex="2"></span></td><td><span class="math-inline" data-tex="d\mathbf z=\hat{\mathbf p}-\mathbf y"></span> үшін</td></tr>
  </tbody>
</table>

<div class="math-display" data-tex="\frac{\partial \mathcal L}{\partial \mathbf z}=\hat{\mathbf p}-\mathbf y,\qquad \frac{\partial \mathcal L}{\partial W}=\frac{\partial \mathcal L}{\partial \mathbf z}\,\mathbf p^{\top},\qquad \frac{\partial \mathcal L}{\partial \mathbf p}=W^{\top}\frac{\partial \mathcal L}{\partial \mathbf z}"></div>

<div class="callout-blue">
  <strong>Forward бұл шамаларды не үшін сақтайды.</strong> Солардың арқасында backward қарапайым жергілікті амалдардан тұрады: әр қабат кірісін және «ажыратқыштарды» (ReLU маскасы мен пулинг адрестерін) есте сақтаса, кірісі және параметрлері бойынша туындысын біледі.
</div>

---

## 15-бөлім. Формулалардағы backward

<p>
  Оңнан солға қарай жүреміз. Softmax пен cross-entropy қарапайым бастама береді: логиттер бойынша туынды «болжам минус шындық» айырмасына тең. Әрі қарай сызықтық қабат, пулинг, ReLU және орама келеді, әрқайсысының өз жергілікті формуласы бар.
</p>

<div class="stage" id="stageBF" tabindex="0" aria-label="Орама желісінің кері өтуі формулалармен">
  <div class="stage-figure">
    <svg class="cnn-svg" id="bf-svg" viewBox="0 0 940 240" role="img" aria-label="Кері өтудің әр қадамының формулалары">
      <defs><marker id="bf-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker></defs>
      <text x="30" y="38" class="v-title">Backward: әр қабаттың жергілікті туындысы</text>
      <text x="30" y="58" class="v-small">Қызыл көрсеткілер оңнан солға қарайды: градиент сақталған карта бойымен қайтады.</text>
      <g data-key="bf-l"><rect x="808" y="78" width="116" height="150" rx="10" class="box-red"/><text x="866" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 866 153)">Loss</text></g>
      <g data-key="bf-s"><path d="M806 153 L776 153" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="700" y="78" width="92" height="150" rx="10" class="box-green"/><text x="746" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 746 153)">Softmax</text></g>
      <g data-key="bf-f"><path d="M698 153 L668 153" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="560" y="78" width="104" height="150" rx="10" class="box-yellow"/><text x="612" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 612 153)">Linear</text></g>
      <g data-key="bf-p"><path d="M558 153 L528 153" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="420" y="78" width="104" height="150" rx="10" class="box-green"/><text x="472" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 472 153)">MaxPool</text></g>
      <g data-key="bf-r"><path d="M418 153 L388 153" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="294" y="78" width="92" height="150" rx="10" class="box-green"/><text x="340" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 340 153)">ReLU</text></g>
      <g data-key="bf-c"><path d="M292 153 L262 153" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="148" y="78" width="110" height="150" rx="10" class="box-yellow"/><text x="203" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 203 153)">Conv</text></g>
      <g data-key="bf-x"><path d="M146 153 L116 153" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="24" y="78" width="92" height="150" rx="10" class="box-blue"/><text x="70" y="153" text-anchor="middle" class="layer-name" transform="rotate(-90 70 153)">Input</text></g>
                                              </svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bf-l bf-s" data-focus="bf-s"><div class="step-kicker">1-қадам · softmax + CE</div><h4>Болжам минус шындық</h4><div class="math-display" data-bwdf-tex="bs"></div><p>Бүкіл желідегі ең қарапайым градиент: үлестірім мен one-hot белгілеменің айырмасы.</p></div>
    <div class="step-panel" data-on="bf-s bf-f" data-focus="bf-f"><div class="step-kicker">2-қадам · сызықтық қабат</div><h4>Бір вектордан үш туынды</h4><div class="math-display" data-bwdf-tex="bf"></div><p><span class="math-inline" data-tex="dW"></span> сыртқы көбейтінді ретінде есептеледі, <span class="math-inline" data-tex="d\mathbf c"></span> вектордың өзіне тең, <span class="math-inline" data-tex="d\mathbf p=W^{\top}d\mathbf z"></span> артқа кетеді.</p></div>
    <div class="step-panel" data-on="bf-f bf-p" data-focus="bf-p"><div class="step-kicker">3-қадам · пулинг</div><h4>Жеңген ұяшыққа бағыттау</h4><div class="math-display" data-bwdf-tex="bp"></div><p><span class="math-inline" data-tex="d\mathbf p"></span>-нің әр элементі <span class="math-inline" data-tex="dA"></span>-ның өз терезесінде жеңген ұяшығына барады; қабаттасқандары қосылады.</p></div>
    <div class="step-panel" data-on="bf-p bf-r" data-focus="bf-r"><div class="step-kicker">4-қадам · ReLU</div><h4>Тек тірі ұяшықтарды өткіземіз</h4><div class="math-display" data-bwdf-tex="br"></div><p><span class="math-inline" data-tex="[Z>0]"></span> маскасына көбейтеміз: жауап оң болмаған жерде градиент нөлге айналады.</p></div>
    <div class="step-panel" data-on="bf-r bf-c" data-focus="bf-c"><div class="step-kicker">5-қадам · орама</div><h4>Ортақ салмақтың градиенті: барлық позиция бойынша қосынды</h4><div class="math-display" data-bwdf-tex="bc"></div><p><span class="math-inline" data-tex="dK_{uv}"></span> кіріс пен <span class="math-inline" data-tex="dZ"></span> орамасынан шығады; ядроның әр коэффициенті тоғыз позицияның бәрінен үлес жинайды.</p></div>
    <div class="step-panel" data-on="bf-c bf-x" data-focus="bf-x"><div class="step-kicker">6-қадам · кіріс бойынша градиент</div><h4>Бұрылған ядромен толық орама</h4><div class="math-display" data-bwdf-tex="bx"></div><p>Орамаға дейін тағы қабаттар болса керек болады. Ядро 180°-қа бұрылады да, <span class="math-inline" data-tex="dZ"></span> мен сол ядроның «толық» орамасы есептеледі.</p></div>
  </div>
</div>

<div class="callout">
  <strong>Backward сол тізбекті кері ретпен өтеді.</strong> Градиент <span class="math-inline" data-tex="\hat{\mathbf p}-\mathbf y"></span> айырмасынан басталады, ал пулинг пен ReLU ажыратқыш рөлін атқарады: сигналдың қай ұяшықтар арқылы әрі өтетінін солар шешеді.
</div>

### Сол градиенттер матрица элементтері бойынша

<p>Элементтер бойынша толық кері өту. Ағымдағы қадам жоғарыда көрсетілген; «Келесі» басылғанда градиенттің келесі матрицасы қосылады.</p>

<div class="stage" id="stageSB" tabindex="0" aria-label="Сол градиенттер матрица элементтері бойынша">
  <div class="stage-figure">
<svg class="cnn-svg" id="sb-svg" viewBox="0 0 960 520" role="img" aria-label="Элементтер бойынша backward: толық цикл">
<defs><marker id="sb-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="33.0" y="19.2" width="158" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="d\mathbf z"></span> (шығыс)</span></div></foreignObject><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="276.5" y="19.2" width="39" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dP"></div></foreignObject><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="427.0" y="19.2" width="106" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dA"></span> (пулинг)</span></div></foreignObject><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="618.5" y="19.2" width="91" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dZ"></span> (ReLU)</span></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="810.0" y="19.2" width="76" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dK,\ db"></div></foreignObject><foreignObject x="129.5" y="43.2" width="701" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>элементтер бойынша бүкіл backward: <span data-tex="d\mathbf z\to dP\to dA\to dZ\to dK"></span>, мұндағы <span data-tex="dK"></span> кіріс пен <span data-tex="dZ"></span> орамасы</span></div></foreignObject>
<g data-key="sb-m0" data-only="1"><rect x="40" y="100" width="120" height="42" fill="#C30B0A" fill-opacity="0.12"/><line x1="100" y1="100" x2="100" y2="142" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 147 L 39 147" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 161 95 L 167 95 L 167 147 L 161 147" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="47.0" y="109.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dz_{0}"></div></foreignObject><foreignObject x="107.0" y="109.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dz_{1}"></div></foreignObject><foreignObject x="61.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 2"></div></foreignObject><foreignObject x="18.5" y="144.5" width="163" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="d\mathbf z"></span> · <span data-tex="1\times 2"></span></span></div></foreignObject></g>
<g data-key="sb-a1" data-only="1"><path d="M168 121.0 L246 121.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m1" data-only="1"><rect x="250" y="100" width="112" height="84" fill="#C30B0A" fill-opacity="0.12"/><line x1="306" y1="100" x2="306" y2="184" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="250" y1="142" x2="362" y2="142" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 249 95 L 243 95 L 243 189 L 249 189" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 363 95 L 369 95 L 369 189 L 363 189" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="255.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dP_{00}"></div></foreignObject><foreignObject x="311.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dP_{01}"></div></foreignObject><foreignObject x="255.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dP_{10}"></div></foreignObject><foreignObject x="311.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dP_{11}"></div></foreignObject><foreignObject x="267.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="2\times 2"></div></foreignObject><foreignObject x="259.5" y="186.5" width="93" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dP"></span> · <span data-tex="2\times 2"></span></span></div></foreignObject></g>
<g data-key="sb-a2" data-only="1"><path d="M370 142.0 L426 142.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m2" data-only="1"><rect x="430" y="100" width="156" height="126" fill="#C30B0A" fill-opacity="0.12"/><line x1="482" y1="100" x2="482" y2="226" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="534" y1="100" x2="534" y2="226" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="430" y1="142" x2="586" y2="142" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="430" y1="184" x2="586" y2="184" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 429 95 L 423 95 L 423 231 L 429 231" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 587 95 L 593 95 L 593 231 L 587 231" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="433.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{00}"></div></foreignObject><foreignObject x="485.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{01}"></div></foreignObject><foreignObject x="537.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{02}"></div></foreignObject><foreignObject x="433.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{10}"></div></foreignObject><foreignObject x="485.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{11}"></div></foreignObject><foreignObject x="537.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{12}"></div></foreignObject><foreignObject x="433.0" y="194.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{20}"></div></foreignObject><foreignObject x="485.0" y="194.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{21}"></div></foreignObject><foreignObject x="537.0" y="194.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dA_{22}"></div></foreignObject><foreignObject x="469.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="448.5" y="228.5" width="119" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dA"></span> (пулинг)</span></div></foreignObject></g>
<g data-key="sb-a3" data-only="1"><path d="M594 163.0 L676 163.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m3" data-only="1"><rect x="680" y="100" width="156" height="126" fill="#C30B0A" fill-opacity="0.12"/><line x1="732" y1="100" x2="732" y2="226" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="784" y1="100" x2="784" y2="226" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="680" y1="142" x2="836" y2="142" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="680" y1="184" x2="836" y2="184" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 679 95 L 673 95 L 673 231 L 679 231" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 837 95 L 843 95 L 843 231 L 837 231" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="683.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{00}"></div></foreignObject><foreignObject x="735.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{01}"></div></foreignObject><foreignObject x="787.0" y="110.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{02}"></div></foreignObject><foreignObject x="683.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{10}"></div></foreignObject><foreignObject x="735.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{11}"></div></foreignObject><foreignObject x="787.0" y="152.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{12}"></div></foreignObject><foreignObject x="683.0" y="194.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{20}"></div></foreignObject><foreignObject x="735.0" y="194.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{21}"></div></foreignObject><foreignObject x="787.0" y="194.5" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dZ_{22}"></div></foreignObject><foreignObject x="719.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="681.0" y="228.5" width="154" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dZ=dA\odot[Z&gt;0]"></div></foreignObject></g>
<g data-key="sb-c1" data-only="1"><path d="M758.0 226 L758.0 300 L20 300 L20 416.0 L60 416.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m4" data-only="1"><rect x="60" y="350" width="168" height="132" fill="#C30B0A" fill-opacity="0.12"/><line x1="116" y1="350" x2="116" y2="482" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="172" y1="350" x2="172" y2="482" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="394" x2="228" y2="394" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="438" x2="228" y2="438" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 487 L 59 487" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 229 345 L 235 345 L 235 487 L 229 487" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="65.0" y="361.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{00}"></div></foreignObject><foreignObject x="121.0" y="361.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{01}"></div></foreignObject><foreignObject x="177.0" y="361.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{02}"></div></foreignObject><foreignObject x="65.0" y="405.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{10}"></div></foreignObject><foreignObject x="121.0" y="405.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{11}"></div></foreignObject><foreignObject x="177.0" y="405.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{12}"></div></foreignObject><foreignObject x="65.0" y="449.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{20}"></div></foreignObject><foreignObject x="121.0" y="449.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{21}"></div></foreignObject><foreignObject x="177.0" y="449.8" width="46" height="23"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#111111;font-weight:400" data-tex="dK_{22}"></div></foreignObject><foreignObject x="105.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="97.5" y="484.5" width="93" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dK"></span> · <span data-tex="3\times 3"></span></span></div></foreignObject></g>
<g data-key="sb-m4lbl" data-only="1"><foreignObject x="250" y="428" width="160" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="dK=X\star dZ"></div></foreignObject></g>
<g data-key="sb-a5" data-only="1"><path d="M236 416.0 L426 416.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m4X" data-only="1"><rect x="430" y="350" width="150" height="126" fill="#3576C0" fill-opacity="0.1"/><line x1="480" y1="350" x2="480" y2="476" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="530" y1="350" x2="530" y2="476" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="430" y1="392" x2="580" y2="392" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="430" y1="434" x2="580" y2="434" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 429 345 L 423 345 L 423 481 L 429 481" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 581 345 L 587 345 L 587 481 L 581 481" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="432.0" y="359.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{00}"></div></foreignObject><foreignObject x="482.0" y="359.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{01}"></div></foreignObject><foreignObject x="532.0" y="359.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{02}"></div></foreignObject><foreignObject x="432.0" y="401.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{10}"></div></foreignObject><foreignObject x="482.0" y="401.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{11}"></div></foreignObject><foreignObject x="532.0" y="401.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{12}"></div></foreignObject><foreignObject x="432.0" y="443.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{20}"></div></foreignObject><foreignObject x="482.0" y="443.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{21}"></div></foreignObject><foreignObject x="532.0" y="443.2" width="46" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="X_{22}"></div></foreignObject><foreignObject x="466.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="436.5" y="478.5" width="137" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> (рец. өріс)</span></div></foreignObject></g>
<g data-key="sb-tab0" data-only="1"><rect x="22.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab1" data-only="1"><rect x="206.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab2" data-only="1"><rect x="390.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab3" data-only="1"><rect x="574.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab4" data-only="1"><rect x="758.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-f0" data-only="1"><rect x="34" y="94" width="132" height="54" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f1" data-only="1"><rect x="244" y="94" width="124" height="96" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f2" data-only="1"><rect x="424" y="94" width="168" height="138" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f3" data-only="1"><rect x="674" y="94" width="168" height="138" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f4" data-only="1"><rect x="54" y="344" width="180" height="144" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sb-m0 sb-tab0 sb-f0" data-focus="sb-f0"><div class="step-kicker">1-қадам · шығыс</div><h4><span class="math-inline" data-tex="d\mathbf z"></span></h4><p>Ең қарапайым градиент: <span class="math-inline" data-tex="d\mathbf z=\hat{\mathbf p}-\mathbf y"></span>.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-tab1 sb-f1" data-focus="sb-f1"><div class="step-kicker">2-қадам · сызықтық</div><h4><span class="math-inline" data-tex="d\mathbf z\to dP"></span></h4><p>Салмақтар арқылы: <span class="math-inline" data-tex="d\mathbf p=W^{\top}d\mathbf z"></span>, сосын қайтадан 2×2 түріне жинаймыз.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-tab2 sb-f2" data-focus="sb-f2"><div class="step-kicker">3-қадам · пулинг</div><h4><span class="math-inline" data-tex="dP\to dA"></span></h4><p>Әр <span class="math-inline" data-tex="dP_{ij}"></span> терезеде жеңген <span class="math-inline" data-tex="dA"></span> ұяшығына барады; қабаттасқандары қосылады.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-a3 sb-m3 sb-tab3 sb-f3" data-focus="sb-f3"><div class="step-kicker">4-қадам · ReLU</div><h4><span class="math-inline" data-tex="dA\to dZ"></span></h4><p>Маскаға көбейтеміз: <span class="math-inline" data-tex="dZ=dA\odot[Z>0]"></span>. Тірі ұяшықтар аз қалады.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-a3 sb-m3 sb-c1 sb-m4 sb-m4lbl sb-a5 sb-m4X sb-tab4 sb-f4" data-focus="sb-f4"><div class="step-kicker">5-қадам · орама</div><h4><span class="math-inline" data-tex="dZ\to dK"></span></h4><p><span class="math-inline" data-tex="dK_{uv}=\sum_{i,j}dZ_{ij}\,X_{i+u,\,j+v}"></span>: кіріс пен <span class="math-inline" data-tex="dZ"></span> орамасы; <span class="math-inline" data-tex="db=\sum dZ"></span>.</p></div>
  </div>
</div>

---

## 16-бөлім. Сандардағы backward

<p>
  Енді сол тізбекті сандармен өтеміз. <span class="math-inline" data-tex="\hat{\mathbf p}-\mathbf y=[0{,}0923;\,-0{,}0923]"></span> айырмасынан бастаймыз. Пулинг төрт санды <span class="math-inline" data-tex="dA"></span> картасына бағыттайды, бірақ ReLU маскасы <span class="math-inline" data-tex="dZ"></span> ішінде екі тірі ұяшықты ғана қалдырады, олар forward кезінде жеңгендер. Ядро градиентіне тек солардың рецептивті өрістеріндегі пиксельдер (кірісте қызыл) әсер етеді.
</p>

<div class="stage numeric-stage" id="stageBN" tabindex="0" aria-label="Кері өтудің сандары">
  <div class="stage-figure">
<svg class="cnn-svg" id="bn-svg" viewBox="0 0 960 540" role="img" aria-label="Кері өтудің сандары қадамдар бойынша">
<defs><marker id="bn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="33.0" y="19.2" width="158" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="d\mathbf z"></span> (шығыс)</span></div></foreignObject><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="276.5" y="19.2" width="39" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dP"></div></foreignObject><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="427.0" y="19.2" width="106" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dA"></span> (пулинг)</span></div></foreignObject><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="618.5" y="19.2" width="91" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dZ"></span> (ReLU)</span></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="810.0" y="19.2" width="76" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dK,\ db"></div></foreignObject><text x="480" y="60" text-anchor="middle" font-size="12" fill="#5E5850">градиент қабаттармен оңнан солға жүреді; әр қадам матрица қосады</text>
<g data-key="bn-m0" data-only="1"><rect x="40" y="100" width="60" height="40" fill="rgb(255,181,181)" stroke="#C9C2B8" stroke-width="1"/><rect x="100" y="100" width="60" height="40" fill="rgb(255,181,181)" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 145 L 39 145" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 161 95 L 167 95 L 167 145 L 161 145" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="38.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}092"></div></foreignObject><foreignObject x="96.0" y="108.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}092"></div></foreignObject><foreignObject x="61.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="1\times 2"></div></foreignObject><foreignObject x="-94.5" y="142.5" width="389" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="d\mathbf z=\hat{\mathbf p}-\mathbf y"></span> · <span data-tex="1\times 2"></span></span></div></foreignObject></g>
<g data-key="bn-a1" data-only="1"><path d="M158 120.0 L246 120.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m1" data-only="1"><rect x="250" y="100" width="56" height="40" fill="rgb(255,173,173)" stroke="#C9C2B8" stroke-width="1"/><rect x="306" y="100" width="56" height="40" fill="rgb(255,173,173)" stroke="#C9C2B8" stroke-width="1"/><rect x="250" y="140" width="56" height="40" fill="rgb(255,218,218)" stroke="#C9C2B8" stroke-width="1"/><rect x="306" y="140" width="56" height="40" fill="rgb(255,232,232)" stroke="#C9C2B8" stroke-width="1"/><path d="M 249 95 L 243 95 L 243 185 L 249 185" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 363 95 L 369 95 L 369 185 L 363 185" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="246.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}101"></div></foreignObject><foreignObject x="300.0" y="108.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}101"></div></foreignObject><foreignObject x="246.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}046"></div></foreignObject><foreignObject x="300.0" y="148.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}028"></div></foreignObject><foreignObject x="267.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="2\times 2"></div></foreignObject><foreignObject x="259.5" y="182.5" width="93" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dP"></span> · <span data-tex="2\times 2"></span></span></div></foreignObject></g>
<g data-key="bn-a2" data-only="1"><path d="M368 140.0 L426 140.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m2" data-only="1"><rect x="430" y="100" width="52" height="40" fill="rgb(255,173,173)" stroke="#C9C2B8" stroke-width="1"/><rect x="482" y="100" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="534" y="100" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="430" y="140" width="52" height="40" fill="rgb(255,218,218)" stroke="#C9C2B8" stroke-width="1"/><rect x="482" y="140" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="534" y="140" width="52" height="40" fill="rgb(255,173,173)" stroke="#C9C2B8" stroke-width="1"/><rect x="430" y="180" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="482" y="180" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="534" y="180" width="52" height="40" fill="rgb(255,232,232)" stroke="#C9C2B8" stroke-width="1"/><path d="M 429 95 L 423 95 L 423 225 L 429 225" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 587 95 L 593 95 L 593 225 L 587 225" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="424.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}101"></div></foreignObject><foreignObject x="476.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="528.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="424.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}046"></div></foreignObject><foreignObject x="476.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="526.0" y="148.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}101"></div></foreignObject><foreignObject x="424.5" y="188.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="476.5" y="188.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="526.0" y="188.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}028"></div></foreignObject><foreignObject x="469.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="448.5" y="222.5" width="119" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dA"></span> (пулинг)</span></div></foreignObject></g>
<g data-key="bn-a3" data-only="1"><path d="M592 160.0 L676 160.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m3" data-only="1"><rect x="680" y="100" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="732" y="100" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="784" y="100" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="680" y="140" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="732" y="140" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="784" y="140" width="52" height="40" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="680" y="180" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="732" y="180" width="52" height="40" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="784" y="180" width="52" height="40" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><path d="M 679 95 L 673 95 L 673 225 L 679 225" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 837 95 L 843 95 L 843 225 L 837 225" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="674.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="726.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="778.5" y="108.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="674.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="726.5" y="148.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="776.0" y="148.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}101"></div></foreignObject><foreignObject x="674.5" y="188.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="726.5" y="188.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}000"></div></foreignObject><foreignObject x="776.0" y="188.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}028"></div></foreignObject><foreignObject x="719.5" y="67.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="681.0" y="222.5" width="154" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dZ=dA\odot[Z&gt;0]"></div></foreignObject></g>
<g data-key="bn-c1" data-only="1"><path d="M758.0 220 L758.0 300 L20 300 L20 413.0 L60 413.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m4" data-only="1"><rect x="60" y="350" width="56" height="42" fill="rgb(255,168,168)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="350" width="56" height="42" fill="rgb(255,205,205)" stroke="#C9C2B8" stroke-width="1"/><rect x="172" y="350" width="56" height="42" fill="rgb(255,239,239)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="392" width="56" height="42" fill="rgb(255,220,220)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="392" width="56" height="42" fill="rgb(255,161,161)" stroke="#C9C2B8" stroke-width="1"/><rect x="172" y="392" width="56" height="42" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="434" width="56" height="42" fill="rgb(255,184,184)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="434" width="56" height="42" fill="rgb(255,162,162)" stroke="#C9C2B8" stroke-width="1"/><rect x="172" y="434" width="56" height="42" fill="rgb(255,224,224)" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 481 L 59 481" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 229 345 L 235 345 L 235 481 L 229 481" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="54.0" y="359.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}108"></div></foreignObject><foreignObject x="110.0" y="359.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}062"></div></foreignObject><foreignObject x="166.0" y="359.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}020"></div></foreignObject><foreignObject x="54.0" y="401.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}043"></div></foreignObject><foreignObject x="110.0" y="401.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}116"></div></foreignObject><foreignObject x="166.0" y="401.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}036"></div></foreignObject><foreignObject x="54.0" y="443.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}088"></div></foreignObject><foreignObject x="110.0" y="443.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}115"></div></foreignObject><foreignObject x="166.0" y="443.2" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}038"></div></foreignObject><foreignObject x="105.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="97.5" y="478.5" width="93" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dK"></span> · <span data-tex="3\times 3"></span></span></div></foreignObject></g>
<g data-key="bn-a5" data-only="1"><path d="M236 413.0 L426 413.0" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m4X" data-only="1"><rect x="430" y="350" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="472" y="350" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="514" y="350" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="350" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="598" y="350" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="430" y="380" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="472" y="380" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="514" y="380" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="380" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="598" y="380" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="430" y="410" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="472" y="410" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="514" y="410" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="410" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="598" y="410" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="430" y="440" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="472" y="440" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="514" y="440" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="440" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="598" y="440" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="430" y="470" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="472" y="470" width="42" height="30" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="514" y="470" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="470" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><rect x="598" y="470" width="42" height="30" fill="#F6B8B4" stroke="#C9C2B8" stroke-width="1"/><path d="M 429 345 L 423 345 L 423 505 L 429 505" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 641 345 L 647 345 L 647 505 L 641 505" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="422.0" y="351.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="464.0" y="351.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}19"></div></foreignObject><foreignObject x="506.0" y="351.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}75"></div></foreignObject><foreignObject x="548.0" y="351.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}00"></div></foreignObject><foreignObject x="590.0" y="351.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}50"></div></foreignObject><foreignObject x="422.0" y="381.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="464.0" y="381.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}50"></div></foreignObject><foreignObject x="506.0" y="381.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}00"></div></foreignObject><foreignObject x="548.0" y="381.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}38"></div></foreignObject><foreignObject x="590.0" y="381.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}12"></div></foreignObject><foreignObject x="422.0" y="411.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="464.0" y="411.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}12"></div></foreignObject><foreignObject x="506.0" y="411.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}25"></div></foreignObject><foreignObject x="548.0" y="411.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}88"></div></foreignObject><foreignObject x="590.0" y="411.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}25"></div></foreignObject><foreignObject x="422.0" y="441.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="464.0" y="441.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="506.0" y="441.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}62"></div></foreignObject><foreignObject x="548.0" y="441.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}00"></div></foreignObject><foreignObject x="590.0" y="441.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}38"></div></foreignObject><foreignObject x="422.0" y="471.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="464.0" y="471.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}25"></div></foreignObject><foreignObject x="506.0" y="471.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}88"></div></foreignObject><foreignObject x="548.0" y="471.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}50"></div></foreignObject><foreignObject x="590.0" y="471.8" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="496.5" y="317.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="5\times 5"></div></foreignObject><foreignObject x="427.5" y="502.5" width="215" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span>: рец. өріс қызыл</span></div></foreignObject></g>
<g data-key="bn-db" data-only="1"><foreignObject x="60.0" y="499.8" width="880" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="db=\textstyle\sum dZ=-0{,}129"></div></foreignObject></g>
<g data-key="bn-tab0" data-only="1"><rect x="22.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab1" data-only="1"><rect x="206.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab2" data-only="1"><rect x="390.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab3" data-only="1"><rect x="574.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab4" data-only="1"><rect x="758.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-f0" data-only="1"><rect x="34" y="94" width="132" height="52" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f1" data-only="1"><rect x="244" y="94" width="124" height="92" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f2" data-only="1"><rect x="424" y="94" width="168" height="132" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f3" data-only="1"><rect x="674" y="94" width="168" height="132" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f4" data-only="1"><rect x="54" y="344" width="180" height="138" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bn-m0 bn-tab0 bn-f0" data-focus="bn-f0"><div class="step-kicker">1-қадам · <span class="math-inline" data-tex="d\mathbf z"></span></div><h4>Болжам минус шындық</h4><div class="math-display" data-bwdn-tex="bz"></div><p>Модель дұрыс жауапқа жақын, сондықтан түзетулер де шағын: дұрыс класқа ықтималдық сәл көбірек, екіншісіне сәл азырақ керек.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-tab1 bn-f1" data-focus="bn-f1"><div class="step-kicker">2-қадам · <span class="math-inline" data-tex="dW,\ d\mathbf c,\ d\mathbf p"></span></div><h4>Сызықтық қабат градиентті таратады</h4><div class="math-display" data-bwdn-tex="bp"></div><p><span class="math-inline" data-tex="dW"></span>-нің <span class="math-inline" data-tex="p_0=p_2=0"></span> нөлдік кірістеріне сәйкес бағандары да нөл.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-tab2 bn-f2" data-focus="bn-f2"><div class="step-kicker">3-қадам · <span class="math-inline" data-tex="dA"></span> (пулинг)</div><h4>Әр сан өзінің жеңген ұяшығына барады</h4><div class="math-display" data-bwdn-tex="ba"></div><p><span class="math-inline" data-tex="dP"></span>-нің төрт элементі жеңген ұяшықтардың адрестеріне түседі. Олардың екеуі forward нөл берген ұяшықтарға тап болады.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-a3 bn-m3 bn-tab3 bn-f3" data-focus="bn-f3"><div class="step-kicker">4-қадам · <span class="math-inline" data-tex="dZ"></span> (ReLU)</div><h4>Маска өлі ұяшықтарды өшіреді</h4><div class="math-display" data-bwdn-tex="bZ"></div><p><span class="math-inline" data-tex="[Z>0]"></span> маскасына көбейту ReLU нөлге айналдырған ұяшықтарға түскен екі үлесті нөлдейді. Дәл екі тірі ұяшық қалады: <span class="math-inline" data-tex="(1,2)"></span> және <span class="math-inline" data-tex="(2,2)"></span>.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-a3 bn-m3 bn-c1 bn-m4 bn-a5 bn-m4X bn-db bn-tab4 bn-f4" data-focus="bn-f4"><div class="step-kicker">5-қадам · <span class="math-inline" data-tex="dK"></span> және <span class="math-inline" data-tex="db"></span></div><h4>Кіріс пен <span class="math-inline" data-tex="dZ"></span> орамасы</h4><div class="math-display" data-bwdn-tex="bK"></div><p>Ядроның әр коэффициенті <span class="math-inline" data-tex="dZ_{ij}"></span> мен оған тап болған кіріс пиксельдерінің көбейтінділерінің қосындысына тең. Сондай пиксельдердің бәрі <span class="math-inline" data-tex="X"></span>-те қызылмен белгіленген.</p></div>
  </div>
</div>

<div class="callout-red">
  <strong>Градиент екі ұяшық арқылы өтеді.</strong> Жиырма бес пиксельдің ішінен <span class="math-inline" data-tex="dK"></span>-ға тек оң жақтағы 4×3 блок әсер етеді, ол тірі қалған екі ұяшықтың рецептивті өрісі. Градиент артқа дәл сигнал алға келген адрестермен және тек ашық қалған ажыратқыштар арқылы жүреді.
</div>

---

## 17-бөлім. Градиентті тексеру және оқыту қадамы

<p>
  Аналитикалық градиентті сандық градиентпен салыстыру оңай: бір параметрді екі жаққа да кішкентай <span class="math-inline" data-tex="\varepsilon"></span> шамасына жылжытып, loss айырмасын <span class="math-inline" data-tex="2\varepsilon"></span>-ға бөлеміз. Оныншы таңбаға дейін сәйкес келсе, қорытып шығаруда қате жоқ.
</p>

<div class="worked-example">
  <div class="worked-label">Орталық айырмалармен тексеру · ε = 10⁻⁶</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>dK бойынша ең үлкен айырма</span>
      <div class="math-display worked-math" data-tex="\max|dK-dK_{\text{сан}}|\approx7{,}1\cdot10^{-11}"></div>
    </div>
    <div class="worked-cell">
      <span>db бойынша</span>
      <div class="math-display worked-math" data-tex="|db-db_{\text{сан}}|\approx9{,}4\cdot10^{-12}"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>dW бойынша</span>
      <div class="math-display worked-math" data-tex="\max|dW-dW_{\text{сан}}|\approx3{,}8\cdot10^{-11}"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> <span class="math-inline" data-tex="10^{-10}"></span> шамасындағы айырмалар дөңгелектеу шуынан шығады. Аналитикалық <span class="math-inline" data-tex="dK,\,db,\,dW"></span> дұрыс; <span class="math-inline" data-tex="dX"></span> де дәл осылай тексеріледі, айырмасы 7,2·10⁻¹¹. Тексеру коды 18-бөлімде берілген.</p>
</div>

<p>
  Градиенттік түсудің бір қадамы қалды. Әр параметрден <span class="math-inline" data-tex="\eta\cdot\text{градиент}"></span> шамасын азайтып, loss-ты сол объектіде қайта есептейміз.
</p>

<div class="math-display" data-tex="K\leftarrow K-\eta\,dK,\quad b\leftarrow b-\eta\,db,\quad W\leftarrow W-\eta\,dW,\quad \mathbf c\leftarrow \mathbf c-\eta\,d\mathbf c"></div>

<div class="worked-example">
  <div class="worked-label">Бір қадам · η = 0,5</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Қадамға дейінгі loss</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 0{,}0968"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Қадамнан кейінгі loss</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 0{,}0312"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>Мұны қалай оқу керек:</strong> дұрыс градиентпен жасалған бір қадам сол объектідегі шығынды үш есе азайтты, желі дұрыс класқа бұрынғыдан да сенімді болды.</p>
</div>

### Ядро үшін бір қадам қалай көрінеді

<p>
  Әр салмақтан оқыту жылдамдығын оның градиентіне көбейтіп азайтамыз. Төменде ядро үшін сол амал сандармен берілген; оң бағандағы бір ұяшық үшін «бұрынғы − η·градиент = жаңа» үштігі толық ерекшеленген.
</p>

<div class="stage numeric-stage" id="stageGD" tabindex="0" aria-label="Ядро үшін градиенттік түсудің бір қадамы">
  <div class="stage-figure">
<svg class="cnn-svg" id="gd-svg" viewBox="0 0 960 394" role="img" aria-label="Ядро үшін градиенттік түсудің бір қадамы">
<foreignObject x="30.0" y="7.2" width="910" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:700"><span>Градиенттік түсу қадамы: <span data-tex="K\leftarrow K-\eta\,dK"></span></span></div></foreignObject>
<foreignObject x="30.0" y="35.8" width="910" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>Әр параметрден <span data-tex="\eta=0{,}5"></span>-ке көбейтілген градиентін азайтамыз. Ядро көрсетілген; <span data-tex="b,\ W,\ \mathbf c"></span> де дәл осылай жаңарады.</span></div></foreignObject>
<defs><marker id="gd-arrow2" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker></defs>
<g data-key="gd-base"><rect x="60" y="110" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="118" y="110" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="176" y="110" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="150" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="118" y="150" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="176" y="150" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="190" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="118" y="190" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="176" y="190" width="58" height="40" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 105 L 53 105 L 53 235 L 59 235" fill="none" stroke="#C29E08" stroke-width="1.8"/><path d="M 235 105 L 241 105 L 241 235 L 235 235" fill="none" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="60.0" y="118.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}00"></div></foreignObject><foreignObject x="118.0" y="118.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="173.5" y="118.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}00"></div></foreignObject><foreignObject x="60.0" y="158.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}00"></div></foreignObject><foreignObject x="118.0" y="158.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}50"></div></foreignObject><foreignObject x="173.5" y="158.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}00"></div></foreignObject><foreignObject x="60.0" y="198.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}00"></div></foreignObject><foreignObject x="118.0" y="198.0" width="58" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}00"></div></foreignObject><foreignObject x="173.5" y="198.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-1{,}00"></div></foreignObject><foreignObject x="108.5" y="77.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="100.5" y="232.5" width="93" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="K"></span> (бұрынғы)</span></div></foreignObject><foreignObject x="154.5" y="149.5" width="203" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="-\,0{,}5\,\times"></div></foreignObject><rect x="310" y="110" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="368" y="110" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="426" y="110" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="310" y="150" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="368" y="150" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="426" y="150" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="310" y="190" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="368" y="190" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><rect x="426" y="190" width="58" height="40" fill="#FDECEC" stroke="#C9C2B8" stroke-width="1"/><path d="M 309 105 L 303 105 L 303 235 L 309 235" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 485 105 L 491 105 L 491 235 L 485 235" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="305.0" y="118.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}108"></div></foreignObject><foreignObject x="363.0" y="118.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}062"></div></foreignObject><foreignObject x="421.0" y="118.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}020"></div></foreignObject><foreignObject x="305.0" y="158.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}043"></div></foreignObject><foreignObject x="363.0" y="158.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}116"></div></foreignObject><foreignObject x="421.0" y="158.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}036"></div></foreignObject><foreignObject x="305.0" y="198.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}088"></div></foreignObject><foreignObject x="363.0" y="198.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}115"></div></foreignObject><foreignObject x="421.0" y="198.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}038"></div></foreignObject><foreignObject x="358.5" y="77.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="376.5" y="232.5" width="41" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dK"></div></foreignObject><text x="524" y="175" text-anchor="middle" font-size="20" fill="#111">=</text><rect x="560" y="110" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="618" y="110" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="676" y="110" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="560" y="150" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="618" y="150" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="676" y="150" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="560" y="190" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="618" y="190" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="676" y="190" width="58" height="40" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 559 105 L 553 105 L 553 235 L 559 235" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 735 105 L 741 105 L 741 235 L 735 235" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="557.5" y="118.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}054"></div></foreignObject><foreignObject x="615.5" y="118.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}031"></div></foreignObject><foreignObject x="671.0" y="118.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}990"></div></foreignObject><foreignObject x="557.5" y="158.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}021"></div></foreignObject><foreignObject x="615.5" y="158.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}558"></div></foreignObject><foreignObject x="671.0" y="158.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}982"></div></foreignObject><foreignObject x="557.5" y="198.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="1{,}044"></div></foreignObject><foreignObject x="615.5" y="198.0" width="63" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="0{,}058"></div></foreignObject><foreignObject x="671.0" y="198.0" width="68" height="25"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="-0{,}981"></div></foreignObject><foreignObject x="608.5" y="77.8" width="77" height="27"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700" data-tex="3\times 3"></div></foreignObject><foreignObject x="596.0" y="232.5" width="102" height="29"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="K"></span> (жаңа)</span></div></foreignObject><rect x="60" y="290" width="360" height="90" rx="12" class="formula-bg"/><text x="240" y="322" text-anchor="middle" class="v-small">Қадамға дейінгі loss</text><foreignObject x="110.0" y="323.8" width="260" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#C30B0A;font-weight:400" data-tex="\mathcal L=0{,}0968"></div></foreignObject><path d="M430 335 L470 335" class="edge-green" marker-end="url(#gd-arrow2)"/><rect x="500" y="290" width="360" height="90" rx="12" class="formula-bg"/><text x="680" y="322" text-anchor="middle" class="v-small">Қадамнан кейінгі loss (сол объект)</text><foreignObject x="550.0" y="323.8" width="260" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#73B222;font-weight:400" data-tex="\mathcal L=0{,}0312"></div></foreignObject></g>
<g data-key="gd-hl" data-only="1"><rect x="176" y="110" width="58" height="40" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="426" y="110" width="58" height="40" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="676" y="110" width="58" height="40" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Артқа</button><button type="button" data-nav="next">Келесі →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gd-base" data-focus="gd-base"><div class="step-kicker">1-қадам · бүкіл ядро</div><h4><span class="math-inline" data-tex="K\leftarrow K-\eta\,dK"></span></h4><p>Тоғыз ұяшықтың әрқайсысы тәуелсіз жаңарады: ескі салмақтан <span class="math-inline" data-tex="\eta=0{,}5"></span>-ке көбейтілген градиент азайтылады. Сол объектідегі loss 0,0968-ден 0,0312-ге түседі.</p></div>
    <div class="step-panel" data-on="gd-base gd-hl" data-focus="gd-hl"><div class="step-kicker">2-қадам · бір ұяшық</div><h4>Бір ұяшық: бұрынғы мән, градиент, жаңа мән</h4><p><span class="math-inline" data-tex="K_{02}"></span> ұяшығы: <span class="math-inline" data-tex="-1 - 0{,}5\cdot(-0{,}020) = -0{,}990"></span>. Ядроның оң бағанында градиент ең кіші: <span class="math-inline" data-tex="(1,2)"></span> және <span class="math-inline" data-tex="(2,2)"></span> тірі ұяшықтарының рецептивті өрістерінде оның астында суреттің жарықтығы аз оң шеті жатыр. Ең көп өзгеретіні сол және ортаңғы бағандар, олардың астынан жарық сызық өтеді.</p></div>
  </div>
</div>

<div class="callout">
  <strong>Градиент дұрыс, қадам жұмыс істейді.</strong> Объектіні loss-қа дейін алға өткіздік, туындыны әр салмаққа дейін артқа қайтардық, оны сандық туындымен салыстырдық және оқыту қадамын жасадық. Кез келген орама желісін оқыту осындай циклдерден тұрады, тек матрицалар үлкенірек, ал объектілер миллиондап саналады.
</div>

---

## 18-бөлім. Сол жол кодта: NumPy → кластар → PyTorch

<p>
  Интерактивтердегінің бәрі бірнеше қысқа функциямен жазылады. Төменде бір есептеу үш рет жазылған. Алдымен таза NumPy: forward пен backward бөлек функциялар, әрқайсысы 5–16-бөлімдердегі бір формуланы қайталайды. Сосын сол код кластарға бөлінген: әр қабаттың өз <code>forward</code>, өз <code>backward</code> әдісі және өз жады бар. Соңында PyTorch, онда бұл кластар біз үшін жазылып қойған. Үш нұсқа да бірдей сандарды шығарады.
</p>

### 1-қадам. NumPy: функциялармен forward

<p>
  Үш функция (орама, ReLU және max-пулинг) 6-бөлімдегі интерактивте болған отыз алты позициядағы есептеулерді қайталап, 7 цифры үшін сол картаны шығарады. Пулинг әр терезедегі жеңген ұяшықтың адресін бірден сақтайды: forward үшін ол керек емес, бірақ онсыз backward құрылмайды.
</p>

<pre><code>import numpy as np

X = np.array([                       # sklearn digits жинағындағы 7 цифры, №1330 объект
    [0, 0,  3, 11, 16, 15,  2, 0],
    [0, 4, 16, 10,  4, 16,  4, 0],
    [0, 7,  6,  0,  5, 16,  1, 0],
    [0, 0,  0,  0, 10, 12,  0, 0],
    [0, 0,  0,  9, 16, 16, 10, 0],
    [0, 0,  0,  6, 15,  6,  1, 0],
    [0, 0,  0, 13,  9,  0,  0, 0],
    [0, 0,  1, 15,  2,  0,  0, 0],
], dtype=float)

K = np.array([[1, 0, -1],
              [1, 0, -1],
              [1, 0, -1]], dtype=float)   # тік жиек детекторы

def conv2d(x, kernel, bias=0.0, stride=1, padding=0):
    x = np.pad(x, padding)
    kh, kw = kernel.shape
    h_out = (x.shape[0] - kh) // stride + 1
    w_out = (x.shape[1] - kw) // stride + 1
    z = np.empty((h_out, w_out))
    for i in range(h_out):
        for j in range(w_out):
            patch = x[i*stride:i*stride+kh, j*stride:j*stride+kw]
            z[i, j] = np.sum(patch * kernel) + bias
    return z

def relu(z):
    return np.maximum(z, 0)

def max_pool(a, f=2, s=2):
    h_out = (a.shape[0] - f) // s + 1
    w_out = (a.shape[1] - f) // s + 1
    out, winners = np.empty((h_out, w_out)), {}
    for i in range(h_out):
        for j in range(w_out):
            win = a[i*s:i*s+f, j*s:j*s+f]
            r, c = np.unravel_index(win.argmax(), win.shape)
            out[i, j] = win[r, c]
            winners[i, j] = (i*s + r, j*s + c)   # жеңген ұяшық адресі, backward үшін керек
    return out, winners

Z = conv2d(X, K)                     # (6, 6)
A = relu(Z)
print(Z[0, 0], Z[0, 5], A.max())     # -25.0  47.0  47.0
P, _ = max_pool(A)
print(P)                             # терезе 2×2, қадам 2 → карта 3×3
# [[ 1.  3. 47.]
#  [ 0.  0. 44.]
#  [ 0. 28. 29.]]

shifted = np.zeros_like(X)
shifted[:, :-1] = X[:, 1:]                       # цифрды бір пиксельге солға жылжыту
A_shift = relu(conv2d(shifted, K))
print(np.array_equal(A_shift[:, :-1], A[:, 1:])) # True: карта да солай жылжыды
print(A.max(), A_shift.max())                    # 47.0 47.0: максимум өзгермеді</code></pre>

### 2-қадам. NumPy: функциялармен backward

<p>
  Енді 11–17-бөлімдердегі желі. Тура өту сол функциялардан құралып, loss пен <code>cache</code> қайтарады, яғни 14-бөлімдегі кестеде forward жады деп аталғанның бәрін. Кері өту 15-бөлімнің формулаларымен оңнан солға қарай жүреді. <code>conv2d_backward</code> ішінде жаңа процедура жоқ, екі туынды да <code>conv2d</code> шақыру арқылы алынады. Ядро градиенті кіріс пен <span class="math-inline" data-tex="dZ"></span> орамасына тең, кіріс градиенті айналдыра нөлдермен толықтырылған <span class="math-inline" data-tex="dZ"></span> мен 180°-қа бұрылған ядроның орамасына тең.
</p>

<pre><code>np.set_printoptions(precision=4, suppress=True)

X5 = np.array([[0, 3, 12, 16, 8],
               [0, 8, 16,  6, 2],
               [0, 2,  4, 14, 4],
               [0, 0, 10, 16, 6],
               [0, 4, 14,  8, 0]]) / 16
K5 = np.array([[1, 0,   -1],
               [1, 0.5, -1],
               [1, 0,   -1]])
b5 = 0.2
W = np.array([[ 0.6, -0.6,  0.3, -0.1],
              [-0.5,  0.5, -0.2,  0.2]])
c = np.array([1.0, 0.8])
y = 1                                          # дұрыс класс

def softmax_ce(z, y):
    e = np.exp(z - z.max())
    p_hat = e / e.sum()
    return p_hat, -np.log(p_hat[y])

def forward(X, K, b, W, c):
    Z = conv2d(X, K, b)                        # (3, 3)
    A = relu(Z)
    P, winners = max_pool(A, f=2, s=1)         # (2, 2)
    p = P.ravel()                              # (4,)
    z = W @ p + c                              # (2,)
    p_hat, L = softmax_ce(z, y)
    cache = (X, Z, A, winners, p, p_hat)
    return L, cache

def relu_backward(dA, Z):
    return dA * (Z &gt; 0)

def max_pool_backward(dP, winners, shape):
    dA = np.zeros(shape)
    for (i, j), (r, c_) in winners.items():
        dA[r, c_] += dP[i, j]                  # қабаттасқан терезелер қосылады
    return dA

def conv2d_backward(dZ, X, K):
    dK = conv2d(X, dZ)                         # кіріс ⋆ dZ
    db = dZ.sum()
    dX = conv2d(np.pad(dZ, K.shape[0] - 1), np.rot90(K, 2))  # rot180 ядромен толық орама
    return dK, db, dX

def backward(cache, K, W):
    X, Z, A, winners, p, p_hat = cache
    dz = p_hat.copy(); dz[y] -= 1              # p̂ − y
    dW, dc = np.outer(dz, p), dz
    dP = (W.T @ dz).reshape(2, 2)
    dA = max_pool_backward(dP, winners, A.shape)
    dZ = relu_backward(dA, Z)
    dK, db, dX = conv2d_backward(dZ, X, K)
    return dK, db, dW, dc

L, cache = forward(X5, K5, b5, W, c)
dK, db, dW, dc = backward(cache, K5, W)
print(round(L, 4))                             # 0.0968
print(dK)
# [[-0.1084 -0.0623 -0.0196]
#  [-0.0427 -0.1165 -0.0358]
#  [-0.0877 -0.1153 -0.0381]]
print(round(db, 4))                            # -0.1292</code></pre>

<p>
  Орталық айырмалармен тексеру мен оқыту қадамы 17-бөлімдегі сандарды береді:
</p>

<pre><code>def numeric_grad(f, t, eps=1e-6):
    g = np.zeros_like(t)
    for idx in np.ndindex(t.shape):
        old = t[idx]
        t[idx] = old + eps; up = f()
        t[idx] = old - eps; down = f()
        t[idx] = old
        g[idx] = (up - down) / (2 * eps)
    return g

loss = lambda: forward(X5, K5, b5, W, c)[0]
print(np.abs(dK - numeric_grad(loss, K5)).max())   # 7.1e-11
print(np.abs(dW - numeric_grad(loss, W)).max())    # 3.8e-11

eta = 0.5
K5 -= eta * dK; b5 -= eta * db; W -= eta * dW; c -= eta * dc
print(round(forward(X5, K5, b5, W, c)[0], 4))  # 0.0312</code></pre>

<div class="callout-blue"><strong>Мұнда не ыңғайсыз?</strong> Функциялар жұмыс істейді, бірақ оларды бүкіл желінің қолмен жазылған <code>forward</code>/<code>backward</code> функциялары байланыстырады: шақыру реті, кортеж түріндегі <code>cache</code>, қадамға арналған параметрлер тізімі. Екінші орама қабатын қоссақ, осы үш жерді де қайта жазуға тура келеді. Объектілік түр осы қолмен байланыстыруды жояды.</div>

### 3-қадам. Сол код объектілік түрде

<p>
  Әр функция екі әдісі бар класқа айналады. <code>forward</code> шығысты есептеп, артқа жүргенде керек болатынды <code>self</code> ішіне салады: ораманың кірісін, ReLU маскасын, пулингте жеңген ұяшықтардың адрестерін, карта пішінін, <span class="math-inline" data-tex="\mathbf p"></span> векторын. <code>backward</code> өз шығысы бойынша градиентті алып, параметрлердің градиенттерін <code>self.grads</code> ішіне жазады және кіріс бойынша градиентті қайтарады. Ішіндегі жолдар 2-қадамдағымен бірдей; <code>conv2d</code> мен <code>max_pool</code> өзгеріссіз қайта қолданылады.
</p>

<pre><code>class Conv2d:
    def __init__(self, K, b):
        self.params = {"K": np.array(K, float), "b": np.array(b, float)}
        self.grads = {}
    def forward(self, X):
        self.X = X                                   # кірісті сақтау
        return conv2d(X, self.params["K"], self.params["b"])
    def backward(self, dZ):
        K = self.params["K"]
        self.grads["K"] = conv2d(self.X, dZ)         # кіріс ⋆ dZ
        self.grads["b"] = dZ.sum()
        return conv2d(np.pad(dZ, K.shape[0] - 1), np.rot90(K, 2))

class ReLU:
    params, grads = {}, {}
    def forward(self, Z):
        self.mask = Z &gt; 0                            # масканы сақтау
        return Z * self.mask
    def backward(self, dA):
        return dA * self.mask

class MaxPool2d:
    params, grads = {}, {}
    def __init__(self, f, s):
        self.f, self.s = f, s
    def forward(self, A):
        self.shape = A.shape
        P, self.winners = max_pool(A, self.f, self.s)  # адрестерді сақтау
        return P
    def backward(self, dP):
        dA = np.zeros(self.shape)
        for (i, j), (r, c) in self.winners.items():
            dA[r, c] += dP[i, j]
        return dA

class Flatten:
    params, grads = {}, {}
    def forward(self, P):
        self.shape = P.shape
        return P.ravel()
    def backward(self, dp):
        return dp.reshape(self.shape)

class Linear:
    def __init__(self, W, c):
        self.params = {"W": np.array(W, float), "c": np.array(c, float)}
        self.grads = {}
    def forward(self, p):
        self.p = p
        return self.params["W"] @ p + self.params["c"]
    def backward(self, dz):
        self.grads["W"] = np.outer(dz, self.p)
        self.grads["c"] = dz
        return self.params["W"].T @ dz

class SoftmaxCrossEntropy:
    def forward(self, z, y):
        e = np.exp(z - z.max())
        self.p_hat, self.y = e / e.sum(), y
        return -np.log(self.p_hat[y])
    def backward(self):
        dz = self.p_hat.copy()
        dz[self.y] -= 1
        return dz

class Sequential:
    def __init__(self, *layers):
        self.layers = layers
    def forward(self, x):
        for layer in self.layers:
            x = layer.forward(x)
        return x
    def backward(self, grad):
        for layer in reversed(self.layers):
            grad = layer.backward(grad)
        return grad

class SGD:
    def __init__(self, layers, lr):
        self.layers, self.lr = layers, lr
    def step(self):
        for layer in self.layers:
            for name in layer.params:
                layer.params[name] -= self.lr * layer.grads[name]</code></pre>

<p>
  Енді желі қабаттар тізімі түрінде құралады, ал бүкіл backward сол тізімді кері ретпен өтетін циклмен орындалады. Оптимизаторға желіде қандай қабаттар бар екенін білу қажет емес: ол олардың <code>params</code> және <code>grads</code> сөздіктерін аралап шығады.
</p>

<pre><code>model = Sequential(
    Conv2d(K=[[1, 0, -1], [1, 0.5, -1], [1, 0, -1]], b=0.2),
    ReLU(),
    MaxPool2d(f=2, s=1),
    Flatten(),
    Linear(W=[[0.6, -0.6, 0.3, -0.1], [-0.5, 0.5, -0.2, 0.2]], c=[1.0, 0.8]),
)
criterion = SoftmaxCrossEntropy()
optimizer = SGD(model.layers, lr=0.5)

L = criterion.forward(model.forward(X5), y=1)
dX = model.backward(criterion.backward())   # градиент кіріске жетті: (5, 5)
conv = model.layers[0]
print(round(L, 4))                          # 0.0968
print(conv.grads["K"].round(4))            # 2-листингтегі dK матрицасының өзі
print(round(conv.grads["b"], 4))            # -0.1292

optimizer.step()
print(round(criterion.forward(model.forward(X5), y=1), 4))   # 0.0312

edge = Conv2d(K=np.array([[1, 0, -1]] * 3), b=0.0)   # сол класс 7 цифрында
print(ReLU().forward(edge.forward(X)).max())          # 47.0</code></pre>

<div class="callout-blue"><strong>Қабаттың келісімі:</strong> <code>forward(x)</code> есте сақтайды, <code>backward(grad)</code> кіріс бойынша градиентті қайтарып, <code>grads</code> сөздігін толтырады. Әр қабат осыны сақтап тұрса, қанша қабат қосылса да, <code>Sequential</code> мен <code>SGD</code> өзгермейді. Нағыз фреймворктердің модульдері де осылай құрылған.</div>

### 4-қадам. Соның өзі PyTorch-та

<p>
  PyTorch-та 3-қадамдағы кластар дайын тұр: <code>nn.Conv2d</code>, <code>nn.ReLU</code>, <code>nn.MaxPool2d</code>, <code>nn.Flatten</code>, <code>nn.Linear</code>, ал softmax пен cross-entropy <code>F.cross_entropy</code> ішінде біріктірілген. <code>backward</code> әдістерін жазудың қажеті жоқ: autograd forward кезінде графты өзі жазып, оны артқа өтеді. Бізде екі іс қалады: батч пен арналардың айқын осьтері <span class="math-inline" data-tex="[N,C,H,W]"></span> және қадамнан кейін градиенттерді нөлдеу.
</p>

<pre><code>import torch
from torch import nn
import torch.nn.functional as F

x = torch.tensor(X5)[None, None]            # [N, C, H, W] = [1, 1, 5, 5], float64

net = nn.Sequential(
    nn.Conv2d(1, 1, kernel_size=3),          # K: [1, 1, 3, 3], b: [1]
    nn.ReLU(),
    nn.MaxPool2d(kernel_size=2, stride=1),   # [1, 1, 3, 3] → [1, 1, 2, 2]
    nn.Flatten(),                            # → [1, 4], реті ravel-дегідей
    nn.Linear(4, 2),                         # W: [2, 4], c: [2]
).double()

with torch.no_grad():                        # салмақтар NumPy нұсқасындағыдай
    net[0].weight.copy_(torch.tensor([[1, 0, -1], [1, 0.5, -1], [1, 0, -1]])[None, None])
    net[0].bias.fill_(0.2)
    net[4].weight.copy_(torch.tensor([[0.6, -0.6, 0.3, -0.1], [-0.5, 0.5, -0.2, 0.2]]))
    net[4].bias.copy_(torch.tensor([1.0, 0.8]))

optimizer = torch.optim.SGD(net.parameters(), lr=0.5)
target = torch.tensor([1])

loss = F.cross_entropy(net(x), target)      # ішінде softmax және −log
loss.backward()                              # барлық dK, db, dW, dc бір жолмен
print(round(loss.item(), 4))                 # 0.0968
print(net[0].weight.grad[0, 0])              # сол dK матрицасы
print(net[0].bias.grad)                      # tensor([-0.1292])

optimizer.step()                             # K ← K − η·dK, қалғандары да солай
optimizer.zero_grad()                        # әйтпесе градиенттер жинала береді
print(round(F.cross_entropy(net(x), target).item(), 4))   # 0.0312</code></pre>

<table class="shape-table">
  <thead><tr><th>Амал</th><th>NumPy функциясы</th><th>Класс</th><th>PyTorch</th><th>Forward нені есте сақтайды</th></tr></thead>
  <tbody>
    <tr><td>орама</td><td><code>conv2d</code>, <code>conv2d_backward</code></td><td><code>Conv2d</code></td><td><code>nn.Conv2d</code></td><td><span class="math-inline" data-tex="X"></span> кірісі</td></tr>
    <tr><td>ReLU</td><td><code>relu</code>, <code>relu_backward</code></td><td><code>ReLU</code></td><td><code>nn.ReLU</code></td><td><span class="math-inline" data-tex="Z&gt;0"></span> маскасы</td></tr>
    <tr><td>max-пулинг</td><td><code>max_pool</code>, <code>max_pool_backward</code></td><td><code>MaxPool2d</code></td><td><code>nn.MaxPool2d</code></td><td>жеңген ұяшықтардың адрестері</td></tr>
    <tr><td>векторға созу</td><td><code>P.ravel()</code></td><td><code>Flatten</code></td><td><code>nn.Flatten</code></td><td>карта пішіні</td></tr>
    <tr><td>сызықтық қабат</td><td><code>W @ p + c</code></td><td><code>Linear</code></td><td><code>nn.Linear</code></td><td><span class="math-inline" data-tex="\mathbf p"></span> векторы</td></tr>
    <tr><td>softmax + CE</td><td><code>softmax_ce</code></td><td><code>SoftmaxCrossEntropy</code></td><td><code>F.cross_entropy</code></td><td><span class="math-inline" data-tex="\hat{\mathbf p}"></span> және белгілеме</td></tr>
    <tr><td>оқыту қадамы</td><td><code>K5 -= eta * dK</code> …</td><td><code>SGD</code></td><td><code>torch.optim.SGD</code></td><td>—</td></tr>
  </tbody>
</table>

<div class="callout"><strong>Фреймворк нені өз мойнына алады:</strong> әр қабаттың backward әдісін, forward жадын, параметрлерді жинауды, батч пен арналарды, жылдам циклдерді. Математика 2-қадамдағымен бірдей, ал тензор пішіндерін, архитектураны, loss-ты және деректердің мағынасын бұрынғыша өзіңіз қадағалайсыз.</div>

### Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>Сурет тензор түрінде сақталады.</strong> <span class="math-inline" data-tex="H,\ W"></span> кеңістіктік осьтерінің, <span class="math-inline" data-tex="C"></span> арналарының және <span class="math-inline" data-tex="N"></span> батчының мағынасы әртүрлі.</li>
  <li><strong>Толық байланысқан қабат координаталарға байланған.</strong> Бір пиксельге жылжыту дәлдікті 97,0%-дан 39,3%-ға түсірді. Орама осы себепті керек болды.</li>
  <li><strong>Картаның бір ұяшығы жергілікті dot product-қа тең.</strong> Терезе мен ядро ұяшық-ұяшығымен көбейтіледі, қосылады және оларға ортақ ығысу қосылады.</li>
  <li><strong>Салмақтар кеңістік бойынша ортақ.</strong> Алты жүз елу параметрдің орнына он параметр, бұл сан суреттің өлшеміне тәуелді емес.</li>
  <li><strong>Бір фильтр бір шығыс арнасын береді,</strong> ал фильтр тереңдігі әрқашан кіріс арналарының санына тең.</li>
  <li><strong>Шығыс өлшемі алдын ала есептеледі:</strong> <span class="math-inline" data-tex="\lfloor(n+2p-f)/s\rfloor+1"></span>, орама мен пулингке бір формула.</li>
  <li><strong>Pooling оқытылмайды.</strong> Ол биіктік пен енді кішірейтеді, арналармен тәуелсіз жұмыс істейді және ұсақ жылжуға төзімділік қосады.</li>
  <li><strong>Тереңдік рецептивті өрісті өсіреді:</strong> қадам 1 болғанда әр қабат <span class="math-inline" data-tex="K-1"></span> қосады, сондықтан үш 3×3 ядро бір 7×7 ядромен бірдей аймақты көреді.</li>
  <li><strong>Backward <span class="math-inline" data-tex="\hat{\mathbf p}-\mathbf y"></span> айырмасынан басталып,</strong> оңнан солға қарай жүреді; ол үшін forward кірісті, ReLU маскасын және пулингте жеңген ұяшықтардың адрестерін есте сақтайды.</li>
  <li><strong>ReLU мен max-пулинг ажыратқыш сияқты жұмыс істейді:</strong> градиент тек алға жүргенде сигнал өткен ұяшықтар арқылы қайтады.</li>
  <li><strong>Backward кезінде ортақ салмақ</strong> барлық позициядағы градиенттердің қосындысын алады: <span class="math-inline" data-tex="dK=X\star dZ"></span>, ал <span class="math-inline" data-tex="dX"></span> мәні <span class="math-inline" data-tex="dZ"></span> мен бұрылған ядроның толық орамасына тең.</li>
  <li><strong>Градиент орталық айырмалармен тексеріледі:</strong> <span class="math-inline" data-tex="10^{-10}"></span> шамасындағы айырма дөңгелектеу шуынан шығады.</li>
  <li><strong>Қабат forward/backward жұбынан және жадтан тұрады.</strong> NumPy функциялары, кэші бар кластар және PyTorch-тың <code>nn.Module</code> класы бір математиканы жазады.</li>
  <li><strong>Оқыту циклі өзгерген жоқ:</strong> forward → loss → backward → update. Тек кірістерді параметрлермен байланыстыру тәсілі жаңа.</li>
</ol>

<p class="tiny">Сурет, салмақтар, логиттер, ықтималдықтар және дәлдіктер scikit-learn кітапханасының <code>digits</code> жинағында алынған: оқытуда 1257 объект, тексеруде 540, әдепкі баптаулары бар логистикалық регрессия. Белгілер карталары, pooling және жылжулар 18-бөлімдегі NumPy кодымен есептелген. 11–17-бөлімдерде қолмен таңдалған бөлек 5×5 сурет (<code>digits</code> жинағында мұндай бөлік жоқ) және қолмен берілген K, b, W, c қолданылады; forward, backward, орталық айырмалармен тексеру (ε = 10⁻⁶) және η = 0,5 қадамы сол кодпен есептелген. PyTorch листингі NumPy нұсқасымен бірдей сандарды береді. Сандар төрт таңбаға дейін, мәтінде әдетте екі-үш таңбаға дейін дөңгелектенген. 3×3 фильтрлер оқытылмаған, қолмен берілген.</p>

<script>
(function () {
  'use strict';
  // Строки формул для сцен. Заполняются до renderProseMath шелла.
  var FWDF = {
    fx: 'X\\in\\mathbb{R}^{5\\times5},\\quad K\\in\\mathbb{R}^{3\\times3},\\ b\\in\\mathbb{R},\\quad W\\in\\mathbb{R}^{2\\times4},\\ \\mathbf c\\in\\mathbb{R}^{2}',
    fc: 'Z_{ij}=b+\\sum_{u=0}^{2}\\sum_{v=0}^{2}X_{i+u,\\,j+v}\\,K_{uv}\\quad\\Rightarrow\\quad Z\\in\\mathbb{R}^{3\\times3}',
    fr: 'A_{ij}=\\max(0,\\;Z_{ij})',
    fp: 'P_{ij}=\\max_{0\\le u,v\\le1}A_{i+u,\\,j+v}\\quad\\Rightarrow\\quad P\\in\\mathbb{R}^{2\\times2}',
    ff: '\\mathbf p=\\operatorname{vec}(P)\\in\\mathbb{R}^{4},\\qquad \\mathbf z=W\\mathbf p+\\mathbf c\\in\\mathbb{R}^{2}',
    fs: '\\hat p_k=\\dfrac{e^{z_k}}{\\sum_j e^{z_j}}',
    fl: '\\mathcal L=-\\log \\hat p_{y},\\qquad y=1'
  };
  var FWDN = {
    fx: 'X=\\tfrac{1}{16}\\begin{bmatrix}0&3&12&16&8\\\\0&8&16&6&2\\\\0&2&4&14&4\\\\0&0&10&16&6\\\\0&4&14&8&0\\end{bmatrix}',
    fz: 'Z=\\begin{bmatrix}-1{,}55&-0{,}74&1{,}51\\\\-1{,}61&-1{,}30&1{,}76\\\\-1{,}55&-1{,}49&1{,}83\\end{bmatrix}\\ (\\text{оң баған}>0)',
    fa: 'A=\\max(0,Z)=\\begin{bmatrix}0&0&1{,}51\\\\0&0&1{,}76\\\\0&0&1{,}83\\end{bmatrix}',
    fp: 'P=\\begin{bmatrix}0&1{,}7625\\\\0&1{,}825\\end{bmatrix},\\qquad \\mathbf p=[\\,0;\\ 1{,}7625;\\ 0;\\ 1{,}825\\,]',
    flin: '\\mathbf z=W\\mathbf p+\\mathbf c=[\\,-0{,}24;\\ 2{,}0462\\,]',
    fsoft: '\\hat{\\mathbf p}=[\\,0{,}0923;\\ 0{,}9077\\,]',
    floss: '\\mathcal L=-\\log(0{,}9077)=0{,}0968'
  };
  var BWDF = {
    bs: '\\dfrac{\\partial \\mathcal L}{\\partial \\mathbf z}=\\hat{\\mathbf p}-\\mathbf y',
    bf: 'dW=d\\mathbf z\\,\\mathbf p^{\\top},\\quad d\\mathbf c=d\\mathbf z,\\quad d\\mathbf p=W^{\\top}d\\mathbf z',
    bp: 'dA_{r,c}\\mathrel{+}=dP_{ij},\\ \\ (r,c)\\text{ ұяшығы }(i,j)\\text{ терезесінде жеңген}',
    br: 'dZ_{ij}=dA_{ij}\\cdot[\\,Z_{ij}>0\\,]',
    bc: 'dK_{uv}=\\sum_{i,j}dZ_{ij}\\,X_{i+u,\\,j+v},\\qquad db=\\sum_{i,j}dZ_{ij}',
    bx: 'dX=dZ \\ast \\operatorname{rot}_{180}(K)\\ (\\text{толық орама})'
  };
  var BWDN = {
    bz: 'd\\mathbf z=\\hat{\\mathbf p}-\\mathbf y=[\\,0{,}0923;\\ -0{,}0923\\,]',
    bp: '\\begin{gathered}dW=\\begin{bmatrix}0&0{,}163&0&0{,}168\\\\0&-0{,}163&0&-0{,}168\\end{bmatrix}\\\\ d\\mathbf p=[\\,0{,}101;\\,-0{,}101;\\,0{,}046;\\,-0{,}028\\,]\\end{gathered}',
    ba: 'dA=\\begin{bmatrix}0{,}101&0&0\\\\0{,}046&0&-0{,}101\\\\0&0&-0{,}028\\end{bmatrix}\\ (\\text{ReLU маскасына дейін})',
    bZ: 'dZ=dA\\cdot[Z>0]=\\begin{bmatrix}0&0&0\\\\0&0&-0{,}101\\\\0&0&-0{,}028\\end{bmatrix}',
    bK: 'dK=\\begin{bmatrix}-0{,}108&-0{,}062&-0{,}020\\\\-0{,}043&-0{,}116&-0{,}036\\\\-0{,}088&-0{,}115&-0{,}038\\end{bmatrix},\\quad db=-0{,}1292'
  };
  function fill(attr, table) {
    document.querySelectorAll('[' + attr + ']').forEach(function (node) {
      var key = node.getAttribute(attr);
      if (table[key]) node.setAttribute('data-tex', table[key]);
    });
  }
  fill('data-fwdf-tex', FWDF);
  fill('data-fwdn-tex', FWDN);
  fill('data-bwdf-tex', BWDF);
  fill('data-bwdn-tex', BWDN);
})();
</script>

<script>
(function () {
  'use strict';

  const BLUE = '#3576C0', YELLOW = '#C29E08', GREEN = '#73B222', RED = '#C30B0A';
  const INK = '#111111', MUTED = '#5E5850', GRID = '#C9C2B8';
  const X8 = [[0,0,3,11,16,15,2,0],
    [0,4,16,10,4,16,4,0],
    [0,7,6,0,5,16,1,0],
    [0,0,0,0,10,12,0,0],
    [0,0,0,9,16,16,10,0],
    [0,0,0,6,15,6,1,0],
    [0,0,0,13,9,0,0,0],
    [0,0,1,15,2,0,0,0]];
  const SMOOTH = [[0,0,0,0,0,0,0,0,0,1,2,5,7,10,12,14,16,16,16,16,16,16,14,10,6,3,1,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,1,2,3,5,8,10,12,14,15,16,16,16,16,16,14,10,6,3,1,0,0,0,0,0],
    [0,0,0,0,0,0,1,1,2,3,5,7,8,10,12,13,14,15,15,15,16,16,14,11,7,3,1,0,0,0,0,0],
    [0,0,0,0,0,1,2,3,5,7,8,9,10,11,11,12,12,12,12,13,15,16,14,11,7,4,2,1,0,0,0,0],
    [0,0,0,0,1,2,3,6,9,11,12,12,12,11,11,10,9,8,9,11,14,16,15,12,8,5,3,1,1,0,0,0],
    [0,0,0,1,1,3,5,8,12,15,15,15,13,11,10,8,6,5,6,9,13,15,15,13,9,5,3,2,1,0,0,0],
    [0,0,0,1,2,4,6,9,13,15,16,15,12,10,8,6,4,3,4,8,12,16,16,13,9,5,3,2,1,0,0,0],
    [0,0,0,1,3,5,7,9,12,13,13,12,10,7,6,4,3,3,4,8,13,16,16,13,8,4,2,1,1,0,0,0],
    [0,0,1,2,4,6,7,9,10,11,10,8,6,4,3,2,2,3,5,9,13,16,16,12,8,4,1,1,0,0,0,0],
    [0,0,1,2,4,6,7,8,8,8,7,5,3,1,1,1,2,4,6,9,13,16,15,12,7,3,0,0,0,0,0,0],
    [0,0,1,2,4,6,7,7,6,5,4,3,1,0,0,1,2,4,7,10,13,15,15,11,6,2,0,0,0,0,0,0],
    [0,0,0,2,3,4,5,5,4,4,3,1,0,0,0,1,3,5,8,10,13,15,14,10,5,1,0,0,0,0,0,0],
    [0,0,0,1,2,2,3,3,2,2,1,1,0,0,0,2,4,7,9,11,13,13,12,9,4,1,0,0,0,0,0,0],
    [0,0,0,0,0,1,1,1,1,1,0,0,0,0,0,3,6,8,10,12,13,13,11,8,4,1,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,0,0,0,1,2,4,7,10,11,12,13,13,11,8,5,2,1,1,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,0,1,2,3,4,7,9,12,13,14,14,14,13,10,7,5,3,2,1,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,0,2,4,5,7,9,12,14,14,15,15,15,15,13,10,8,6,4,2,1,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,3,5,7,9,11,13,15,16,16,16,16,16,14,13,11,8,6,3,1,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,3,5,8,10,12,14,16,16,16,16,15,15,14,12,11,9,6,3,1,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,3,5,7,9,12,14,16,16,15,14,13,12,11,10,8,7,4,2,1,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,2,4,6,8,11,14,16,16,15,13,11,9,8,6,5,4,2,1,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,0,2,3,5,7,10,13,15,15,13,11,8,6,5,3,2,1,1,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,2,4,5,7,10,13,14,14,12,9,6,4,3,2,1,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,3,5,7,9,11,12,13,13,10,7,4,3,2,1,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,3,7,9,11,12,12,12,11,8,5,3,1,1,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,4,8,11,13,13,12,11,9,6,4,1,0,0,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,1,5,9,13,14,13,11,9,7,5,2,0,0,0,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,2,6,10,13,14,13,10,7,5,3,1,0,0,0,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,2,6,11,14,14,12,9,5,3,2,1,0,0,0,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,2,6,11,14,14,12,8,4,2,1,0,0,0,0,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,2,7,11,15,15,12,7,3,1,0,0,0,0,0,0,0,0,0,0,0,0,0],
    [0,0,0,0,0,0,0,0,0,0,2,7,11,15,15,11,7,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0]];
  const KV = [[1,0,-1],[1,0,-1],[1,0,-1]];
  const KH = [[1,1,1],[0,0,0],[-1,-1,-1]];
  const WBIN = [[0.00,-0.12,0.12,0.57,0.39,1.09,1.14,0.43],
    [0.00,-0.06,0.80,0.24,2.02,0.51,0.40,0.55],
    [-0.00,-0.83,-1.40,-1.22,-0.24,0.28,0.51,-0.00],
    [0.00,-1.34,-0.77,-1.34,-0.29,1.17,0.75,-0.03],
    [0.00,-0.12,0.29,0.56,0.86,1.21,0.98,0.00],
    [-0.00,-0.59,-0.04,0.57,0.51,-0.41,-0.14,-0.00],
    [-0.00,-0.35,-0.32,0.16,-2.01,-2.51,-0.46,-0.02],
    [-0.00,-0.21,0.13,-0.88,-2.22,-1.67,-0.33,-0.04]];
  const BBIN = -3.0759;
  const TPL = [
    [[0.00,-0.02,-0.08,0.33,-0.07,-0.79,-0.46,-0.05],
    [-0.00,-0.08,0.02,0.43,0.36,0.48,-0.21,-0.05],
    [-0.00,0.32,0.45,-0.16,-1.09,0.85,0.29,-0.01],
    [0.00,0.55,0.50,-1.01,-2.09,0.05,0.66,-0.00],
    [0.00,0.79,0.66,-1.13,-1.80,-0.06,0.58,0.00],
    [-0.00,0.22,1.22,-0.86,-0.77,0.30,0.30,-0.00],
    [-0.00,-0.25,0.65,0.03,0.37,0.23,-0.20,-0.06],
    [-0.00,-0.04,-0.18,0.49,-0.17,-0.39,-0.25,-0.10]],
    [[0.00,-0.12,-0.15,-0.11,-1.79,1.07,-0.06,-0.07],
    [-0.01,-1.01,-1.83,-0.39,0.93,0.41,-0.51,-0.06],
    [-0.00,0.24,-0.18,2.54,2.02,-0.28,0.00,-0.02],
    [0.00,-0.01,0.46,0.96,0.63,0.51,-0.14,-0.00],
    [0.00,-0.13,0.34,0.17,0.32,-0.17,-0.70,0.00],
    [-0.00,-0.59,-0.78,0.76,0.84,-0.84,-1.11,-0.03],
    [-0.02,-0.35,-0.31,0.75,1.00,0.05,-0.26,0.47],
    [-0.01,-0.13,-0.59,-0.16,0.36,0.88,1.10,1.02]],
    [[0.00,0.07,0.51,0.38,0.18,-0.34,-0.26,-0.01],
    [-0.02,0.59,0.45,0.00,0.65,-0.12,-0.22,-0.01],
    [-0.00,-0.19,-0.35,-0.87,0.36,-0.05,0.18,0.00],
    [0.00,-0.65,-1.95,-1.90,-0.41,0.03,-0.13,0.00],
    [0.00,-0.33,-1.43,-0.50,0.03,-1.23,-0.76,0.00],
    [0.00,0.16,0.26,1.63,-0.92,-1.66,-0.72,0.02],
    [0.03,0.42,0.48,1.65,1.20,1.05,0.72,0.20],
    [0.01,0.18,0.64,0.34,0.28,1.28,1.16,0.42]],
    [[0.00,0.26,0.19,0.39,1.50,0.46,0.18,-0.01],
    [-0.01,0.48,0.25,-0.05,0.27,0.58,0.56,0.01],
    [-0.01,0.05,-2.04,-1.51,0.79,-0.24,-0.34,-0.01],
    [0.00,-0.29,-1.79,-0.35,0.97,-1.80,-0.99,0.00],
    [0.00,-0.35,-0.82,-0.46,0.78,0.14,0.04,0.00],
    [0.00,-0.01,-1.07,-1.55,0.07,1.17,1.17,-0.02],
    [-0.00,0.12,-0.22,-0.69,0.23,0.62,0.89,-0.30],
    [-0.00,0.12,0.69,0.24,0.12,0.20,-0.24,-0.43]],
    [[0.00,-0.04,-0.64,-1.21,-0.51,-1.36,-0.76,0.25],
    [-0.00,-0.12,-0.80,-0.67,-1.15,-1.23,-0.48,0.08],
    [-0.00,-0.23,0.36,0.74,0.21,0.00,0.35,0.15],
    [0.00,0.50,1.05,-0.26,0.09,0.09,1.60,0.03],
    [0.00,1.02,0.92,-0.56,0.83,0.82,0.98,0.00],
    [0.01,1.46,0.27,1.27,1.45,0.30,-0.00,-0.01],
    [0.00,0.53,-0.91,-0.02,0.53,-1.00,-0.78,-0.03],
    [-0.00,-0.06,-0.56,-1.07,-0.48,-0.94,-0.32,-0.04]],
    [[0.00,0.14,1.27,0.04,0.40,1.61,1.07,-0.16],
    [-0.00,0.08,0.92,0.39,-0.11,-0.80,-0.23,-0.12],
    [-0.00,0.26,0.90,-0.13,-1.44,-2.24,-1.39,-0.03],
    [0.00,0.74,1.22,0.29,0.57,-0.33,-0.82,-0.00],
    [0.00,0.04,0.22,-0.49,-0.67,0.35,0.31,0.00],
    [0.00,-0.62,-1.11,-0.74,-0.54,0.47,0.05,-0.01],
    [-0.00,-0.10,-0.49,-0.48,0.22,0.10,-0.61,-0.06],
    [-0.00,0.12,1.41,0.81,-0.01,-0.47,-0.46,-0.22]],
    [[0.00,-0.05,-0.74,-0.16,-0.29,-0.61,-0.16,-0.00],
    [-0.00,-0.49,-0.67,0.25,-1.08,-0.83,-0.13,-0.01],
    [-0.00,-0.54,0.61,0.17,-1.30,-1.63,-0.35,-0.01],
    [0.00,0.10,0.48,0.11,-0.67,-0.69,-0.62,-0.00],
    [0.00,0.45,1.03,0.59,0.19,0.37,0.02,0.00],
    [-0.00,-0.29,1.70,0.57,0.22,0.60,0.72,0.05],
    [-0.00,-0.35,0.76,0.78,-0.61,0.79,0.86,-0.22],
    [-0.00,-0.06,-0.71,-0.35,0.35,1.00,0.03,-0.30]],
    [[0.00,0.08,0.27,0.37,0.40,0.60,0.88,0.32],
    [-0.00,0.22,0.37,0.31,1.28,0.09,0.38,0.32],
    [-0.00,-0.70,-1.28,-0.93,0.00,0.29,0.48,0.02],
    [0.00,-0.76,-0.43,-1.06,-0.07,0.87,0.72,-0.01],
    [0.00,0.14,0.27,0.18,0.73,1.08,0.78,0.00],
    [-0.00,-0.17,-0.00,0.59,0.49,-0.24,-0.08,-0.00],
    [-0.00,-0.20,-0.29,0.24,-1.12,-1.80,-0.37,-0.02],
    [-0.00,0.05,0.33,-0.75,-1.62,-1.34,-0.27,-0.04]],
    [[0.00,-0.19,-0.33,-0.78,-0.07,-0.16,-0.84,-0.06],
    [0.06,-0.06,0.72,-0.35,-1.01,1.11,0.19,-0.04],
    [0.02,0.45,0.58,-0.05,0.02,1.01,0.35,-0.01],
    [0.00,-0.14,-0.34,1.68,-0.10,-0.28,-0.52,-0.00],
    [0.00,-0.69,-0.64,1.61,0.65,-1.05,-1.35,0.00],
    [-0.00,0.11,1.22,0.65,0.45,0.71,-0.34,-0.01],
    [-0.01,0.04,0.85,-1.19,-0.96,0.42,-0.20,-0.11],
    [-0.00,-0.08,-0.97,0.27,0.80,0.08,-0.50,-0.24]],
    [[0.00,-0.14,-0.29,0.75,0.25,-0.47,0.40,-0.20],
    [-0.00,0.40,0.58,0.07,-0.13,0.32,0.64,-0.13],
    [-0.00,0.33,0.96,0.20,0.43,2.29,0.42,-0.09],
    [0.00,-0.04,0.81,1.54,1.08,1.54,0.26,-0.01],
    [0.00,-0.94,-0.56,0.58,-1.07,-0.25,0.10,0.00],
    [0.00,-0.27,-1.71,-2.32,-1.29,-0.81,0.00,-0.00],
    [-0.00,0.14,-0.51,-1.07,-0.85,-0.47,-0.05,0.13],
    [-0.00,-0.10,-0.09,0.17,0.35,-0.30,-0.25,-0.06]]];
  const LOGITS = [-2.05,-2.61,-0.05,3.31,-0.16,-0.41,-5.03,5.63,0.42,0.96];
  const PROBS = [0.0004,0.0002,0.0030,0.0880,0.0027,0.0021,0.0000,0.8903,0.0049,0.0083];
  const SHIFTS = {'-2':{p:0.0953,cls:4,acc:12.6},'-1':{p:0.8792,cls:7,acc:43.7},'0':{p:0.8903,cls:7,acc:97.0},'1':{p:0.7023,cls:7,acc:39.3},'2':{p:0.2611,cls:3,acc:5.7}};

  function conv2d(x,kernel,stride,padding){
    stride=stride||1; padding=padding||0;
    const h=x.length,w=x[0].length,kh=kernel.length,kw=kernel[0].length;
    const hp=h+2*padding,wp=w+2*padding;
    const pad=Array.from({length:hp},(_,i)=>Array.from({length:wp},(_,j)=>{
      const oi=i-padding,oj=j-padding;
      return oi>=0&&oi<h&&oj>=0&&oj<w?x[oi][oj]:0;
    }));
    const oh=Math.floor((hp-kh)/stride)+1, ow=Math.floor((wp-kw)/stride)+1;
    const out=Array.from({length:oh},()=>Array(ow).fill(0));
    for(let i=0;i<oh;i++) for(let j=0;j<ow;j++){
      let sum=0;
      for(let u=0;u<kh;u++) for(let v=0;v<kw;v++) sum+=pad[i*stride+u][j*stride+v]*kernel[u][v];
      out[i][j]=sum;
    }
    return out;
  }
  function relu(m){ return m.map(row=>row.map(v=>Math.max(0,v))); }
  function poolMap(m,f,s,fn){
    const oh=Math.floor((m.length-f)/s)+1, ow=Math.floor((m[0].length-f)/s)+1;
    return Array.from({length:oh},(_,i)=>Array.from({length:ow},(_,j)=>{
      const vals=[];
      for(let u=0;u<f;u++) for(let v=0;v<f;v++) vals.push(m[i*s+u][j*s+v]);
      return fn(vals);
    }));
  }
  const ZV = conv2d(X8,KV,1,0);
  const ZH = conv2d(X8,KH,1,0);
  const AV = relu(ZV);
  const POOLM = poolMap(AV,2,2,a=>Math.max.apply(null,a));
  const POOLA = poolMap(AV,2,2,a=>a.reduce((x,y)=>x+y,0)/a.length);

  function esc(value) {
    return String(value).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
  }
  function foMath(x,y,w,h,tex,size,align) {
    return '<foreignObject x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'">' +
      '<div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-'+(size||'md')+' '+(align==='left'?'':'svg-math-center')+'" data-tex="'+esc(tex)+'"></div></foreignObject>';
  }
  // Подпись в схеме: куски между $...$ рендерит KaTeX, остальное остаётся текстом.
  // y — базовая линия, как у <text>; центр подписи стоит на y − 0.36·size.
  function mtxt(x,y,str,o) {
    o = o || {};
    const size=o.size||15, anchor=o.anchor||'middle';
    str=String(str).split('$').map((p,i)=>i%2?'$'+p+'$':p.replace(NUM_TOKEN,m=>'$'+numTex(m)+'$')).join('');
    const parts=str.split('$');
    const plainLen=parts.map((p,i)=>i%2?Math.ceil(p.length*0.7):p.length).reduce((a,b)=>a+b,0);
    const w=o.w||Math.round(plainLen*size*0.6+28), h=Math.round(size*2.1), cy=y-0.36*size;
    const left=anchor==='start'?x:x-w/2;
    const cls='svg-math svg-math-fit'+(anchor==='start'?'':' svg-math-center');
    const style='font-size:'+size+'px;color:'+(o.color||INK)+';font-weight:'+(o.weight||400);
    let inner;
    if(parts.length===3&&!parts[0]&&!parts[2]) inner=' data-tex="'+esc(parts[1])+'">';
    else inner='><span>'+parts.map((p,i)=>!p?'':(i%2?'<span data-tex="'+esc(p)+'"></span>':esc(p))).join('')+'</span>';
    return '<foreignObject x="'+left+'" y="'+(cy-h/2)+'" width="'+w+'" height="'+h+'"><div xmlns="http://www.w3.org/1999/xhtml" class="'+cls+'" style="'+style+'"'+inner+'</div></foreignObject>';
  }
  function title(x,y,str){
    return str.indexOf('$')<0 ? '<text x="'+x+'" y="'+y+'" text-anchor="middle" class="viz-label">'+esc(str)+'</text>' : mtxt(x,y,str);
  }
  // Числа в подписях схемы — тоже KaTeX. Каждый <text> с цифрами становится подписью mtxt:
  // число, размерность 3×3, координаты (0, 5) уходят в $...$, слова остаются текстом.
  // Заголовки сцен (viz-title со словами) не трогаем.
  const NUM_TOKEN=/\(\d+,\s?\d+\)|(?:^|(?<=[\s(:…–—]))[+−\-]?\d+(?:[.,]\d+)?(?:\s?×\s?\d+)*(?:\s?%)?/g;
  const CLS_SIZE={'viz-title':18,'viz-label':15,'viz-small':13};
  const CLS_COLOR={'viz-blue':BLUE,'viz-green':'#4E8A14','viz-red':RED,'viz-yellow':'#9A7D06','viz-small':MUTED};
  function numTex(t){
    return t.replace(/−/g,'-').replace(/(\d)[.,](\d)/g,'$1{,}$2').replace(/\s?×\s?/g,'\\times ').replace(/\s?%/,'\\,\\%').replace(/,\s(?=\d)/,',\\ ');
  }
  function texNumbers(svg){
    return svg.replace(/<text([^>]*)>([^<]*)<\/text>/g,(whole,a,txt)=>{
      if(!/\d/.test(txt)) return whole;
      const at=n=>{ const r=new RegExp('(?:^|\\s)'+n+'="([^"]*)"').exec(a); return r?r[1]:null; };
      const cls=(at('class')||'').split(/\s+/).filter(Boolean);
      if(cls.indexOf('viz-title')>=0&&/[А-Яа-яA-Za-z]{3}/.test(txt)) return whole;
      const str=txt.replace(NUM_TOKEN,m=>'$'+numTex(m)+'$');
      if(str===txt) return whole;
      let size=+at('font-size')||0, color=null;
      cls.forEach(c=>{ size=size||CLS_SIZE[c]||0; color=CLS_COLOR[c]||color; });
      const weight=at('font-weight')||(cls.indexOf('viz-title')>=0?700:400);
      return mtxt(+at('x'),+at('y'),str,{size:size||17,weight:weight,color:color||at('fill')||INK,
        anchor:at('text-anchor')==='middle'?'middle':'start'});
    });
  }
  function arrow(x1,y1,x2,y2,color,dashed) {
    color = color || MUTED;
    const dash = dashed ? ' stroke-dasharray="5 5"' : '';
    const angle = Math.atan2(y2-y1,x2-x1), len = 9;
    const ax1=x2-len*Math.cos(angle-.45), ay1=y2-len*Math.sin(angle-.45);
    const ax2=x2-len*Math.cos(angle+.45), ay2=y2-len*Math.sin(angle+.45);
    return '<path d="M'+x1+' '+y1+' L'+x2+' '+y2+'" fill="none" stroke="'+color+'" stroke-width="1.8"'+dash+'/>'+
      '<path d="M'+ax1+' '+ay1+' L'+x2+' '+y2+' L'+ax2+' '+ay2+'" fill="none" stroke="'+color+'" stroke-width="1.8"/>';
  }
  function matrix(data,x,y,cell,opt) {
    opt = opt || {};
    let s = '';
    const rows=data.length, cols=data[0].length;
    if (opt.title) s += title(x+cols*cell/2,y-18,opt.title);
    for (let r=0;r<rows;r++) for (let c=0;c<cols;c++) {
      const value=data[r][c];
      let fill = opt.baseFill || '#FFFFFF';
      if (opt.fillFn) fill = opt.fillFn(value,r,c);
      const inHi = opt.highlight && r>=opt.highlight.r && r<opt.highlight.r+opt.highlight.h && c>=opt.highlight.c && c<opt.highlight.c+opt.highlight.w;
      if (inHi) fill = opt.highlight.fill || '#FFF4A8';
      const stroke = inHi ? (opt.highlight.stroke || YELLOW) : (opt.stroke || GRID);
      const sw = inHi ? 2 : 1;
      s += '<rect x="'+(x+c*cell)+'" y="'+(y+r*cell)+'" width="'+cell+'" height="'+cell+'" fill="'+fill+'" stroke="'+stroke+'" stroke-width="'+sw+'"/>';
      if (opt.showNumbers !== false) {
        const tc = opt.textColorFn ? opt.textColorFn(value,r,c) : (value===1 && fill===BLUE ? '#fff' : INK);
        s += '<text x="'+(x+c*cell+cell/2)+'" y="'+(y+r*cell+cell*.66)+'" text-anchor="middle" font-size="'+Math.max(12,cell*.38)+'" fill="'+tc+'">'+esc(opt.format?opt.format(value,r,c):value)+'</text>';
      }
    }
    if (opt.outline) s += '<rect x="'+x+'" y="'+y+'" width="'+(cols*cell)+'" height="'+(rows*cell)+'" fill="none" stroke="'+opt.outline+'" stroke-width="2.2"/>';
    return s;
  }
  function stackPlanes(count,x,y,w,h,colors,label,active) {
    let s = label ? title(x+w/2+count*9,y-26,label) : '';
    for (let c=count-1;c>=0;c--) {
      const dx=c*14, dy=-c*10;
      const opacity = active == null || active===c ? 1 : .28;
      s += '<rect x="'+(x+dx)+'" y="'+(y+dy)+'" width="'+w+'" height="'+h+'" rx="5" fill="'+colors[c%colors.length]+'" fill-opacity="'+(.17*opacity)+'" stroke="'+colors[c%colors.length]+'" stroke-opacity="'+opacity+'" stroke-width="2"/>';
      for (let i=1;i<4;i++) {
        s += '<line x1="'+(x+dx+i*w/4)+'" y1="'+(y+dy)+'" x2="'+(x+dx+i*w/4)+'" y2="'+(y+dy+h)+'" stroke="'+colors[c%colors.length]+'" stroke-opacity="'+(.45*opacity)+'"/>';
        s += '<line x1="'+(x+dx)+'" y1="'+(y+dy+i*h/4)+'" x2="'+(x+dx+w)+'" y2="'+(y+dy+i*h/4)+'" stroke="'+colors[c%colors.length]+'" stroke-opacity="'+(.45*opacity)+'"/>';
      }
    }
    return s;
  }
  function renderMath(root) {
    (root || document).querySelectorAll('[data-tex]').forEach(function (node) {
      if (node.dataset.rendered === '1') return;
      try {
        katex.render(node.getAttribute('data-tex'), node, {
          throwOnError:false,
          displayMode:node.classList.contains('math-display'),
          strict:'ignore'
        });
        node.dataset.rendered='1';
      } catch (e) { node.textContent=node.getAttribute('data-tex'); }
    });
  }
  function canvas(stage) { return stage.querySelector('[data-canvas]'); }

  function shade(v){
    if(!v) return '#FFFFFF';
    const t=v/16;
    return 'rgb('+Math.round(255-190*t)+','+Math.round(255-175*t)+','+Math.round(255-140*t)+')';
  }
  function mix(a,b,t){ return 'rgb('+Math.round(a[0]+(b[0]-a[0])*t)+','+Math.round(a[1]+(b[1]-a[1])*t)+','+Math.round(a[2]+(b[2]-a[2])*t)+')'; }
  function wFill(v,scale){
    const t=Math.min(1,Math.abs(v)/(scale||2));
    if(v>0.02) return mix([255,255,255],[95,160,40],t);
    if(v<-0.02) return mix([255,255,255],[200,45,45],t);
    return '#FFFFFF';
  }
  function digitInk(v){ return (typeof v==='number'&&v>=11)?'#FFFFFF':INK; }
  function signStroke(v){ return v>0.02?'#8FBF60':(v<-0.02?'#DE9A99':'#D9D5CC'); }
  function num(v,dec){ return (Math.round(v*Math.pow(10,dec))/Math.pow(10,dec)).toFixed(dec).replace('.',','); }

  function renderPixels(stage,step){
    const g=canvas(stage);
    let s='<text x="36" y="42" class="viz-title">Қолжазба цифрдан тензорға</text>';
    if(step===0){
      s+=matrix(SMOOTH,40,100,9,{fillFn:shade,showNumbers:false,stroke:'none'});
      s+='<rect x="40" y="100" width="288" height="288" fill="none" stroke="'+BLUE+'" stroke-width="2"/>';
      s+='<text x="184" y="420" text-anchor="middle" class="viz-label">адам оны осылай көреді</text>';
      s+='<text x="184" y="444" text-anchor="middle" class="viz-small">сол суреттің тегістелген түрі</text>';
      s+=arrow(348,244,410,244,BLUE,false);
      s+=matrix(X8,430,100,36,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',outline:BLUE});
      s+='<text x="574" y="420" text-anchor="middle" class="viz-label">модель оны осылай алады</text>';
      s+='<text x="574" y="444" text-anchor="middle" class="viz-small">8×8 тор, жарықтық 0-ден 16-ға дейін</text>';
      s+=foMath(740,190,200,50,'X\\in\\mathbb{R}^{8\\times8}','lg');
      s+='<text x="840" y="270" text-anchor="middle" class="viz-small">контур да, объект те жоқ,</text>';
      s+='<text x="840" y="292" text-anchor="middle" class="viz-small">тек 64 өлшем бар</text>';
    } else if(step===1){
      const x0=150,y0=120,c=42;
      s+=matrix(X8,x0,y0,c,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',highlight:{r:0,c:4,h:1,w:1,fill:'#FFF1A8',stroke:YELLOW}});
      s+='<rect x="'+(x0+6*c)+'" y="'+(y0+4*c)+'" width="'+c+'" height="'+c+'" fill="#FFF1A8" stroke="'+YELLOW+'" stroke-width="2"/>';
      s+='<text x="'+(x0+6*c+c/2)+'" y="'+(y0+4*c+27)+'" text-anchor="middle" class="viz-label">10</text>';
      for(let k=0;k<8;k++) s+='<text x="'+(x0+k*c+c/2)+'" y="'+(y0-10)+'" text-anchor="middle" class="viz-small">'+k+'</text>';
      for(let k=0;k<8;k++) s+='<text x="'+(x0-14)+'" y="'+(y0+k*c+c/2+5)+'" text-anchor="middle" class="viz-small">'+k+'</text>';
      const xr=x0+8*c, tx=xr+86;
      s+=arrow(xr+8,y0+c/2,xr+70,y0+c/2,YELLOW,true);
      s+='<text x="'+tx+'" y="'+(y0+c/2-4)+'" class="viz-label">0-жол, 4-баған</text><text x="'+tx+'" y="'+(y0+c/2+18)+'" class="viz-small">үстіңгі сызықтың ең жарық пикселі</text>';
      s+=arrow(xr+8,y0+4*c+c/2,xr+70,y0+4*c+c/2,YELLOW,true);
      s+='<text x="'+tx+'" y="'+(y0+4*c+c/2-4)+'" class="viz-label">4-жол, 6-баған</text><text x="'+tx+'" y="'+(y0+4*c+c/2+18)+'" class="viz-small">төменгі бөліктің оң шеті</text>';
      s+=foMath(tx,y0+6*c,300,50,'X_{ij}=(i,j)\\text{ нүктесіндегі жарықтық}','md','left');
    } else if(step===2){
      s+=matrix(X8,110,110,44,{fillFn:shade,stroke:'#D7D3CB',textColorFn:digitInk,title:'$X$ матрицасы · 8×8'});
      s+='<rect x="540" y="150" width="330" height="200" rx="12" fill="#F8FBFE" stroke="#D9E4F0" stroke-width="2"/>';
      s+='<text x="705" y="196" text-anchor="middle" class="viz-small">барлық жарықтық қосындысы</text><text x="705" y="232" text-anchor="middle" class="viz-title viz-blue">277</text>';
      s+='<text x="705" y="276" text-anchor="middle" class="viz-small">нөл емес пиксельдер</text><text x="705" y="312" text-anchor="middle" class="viz-title viz-blue">31 / 64</text>';
      s+=foMath(540,372,330,58,'X_{ij}\\in\\{0,\\ldots,16\\}','lg');
    } else if(step===3){
      s+=matrix(X8,90,110,38,{fillFn:shade,stroke:'#D7D3CB',textColorFn:digitInk,title:'жарықтық 0…16'});
      s+=arrow(410,262,550,262,BLUE,false);
      s+=foMath(420,200,120,52,'\\div\\,16','lg');
      const norm=X8.map(r=>r.map(v=>v?num(v/16,2):'0'));
      s+=matrix(norm,566,110,38,{fillFn:(v,r,c)=>shade(X8[r][c]),textColorFn:(v,r,c)=>X8[r][c]>=11?'#FFFFFF':INK,stroke:'#B8CBB0',title:'16-ға бөлгеннен кейін'});
      s+=foMath(280,438,400,58,'X\'_{ij}=X_{ij}/16\\in[0,1]','lg');
    } else {
      const boxes=[{t:'N',v:'1',d:'батчтағы объект',c:BLUE},{t:'C',v:'1',d:'арна',c:YELLOW},{t:'H',v:'8',d:'жол',c:GREEN},{t:'W',v:'8',d:'баған',c:GREEN}];
      boxes.forEach((b,i)=>{
        const x=90+i*205;
        s+='<rect x="'+x+'" y="130" width="170" height="170" rx="12" fill="#FBFAF7" stroke="'+b.c+'" stroke-width="2"/>';
        s+=mtxt(x+85,182,'$'+b.t+'$',{size:24,color:b.c});
        s+='<text x="'+(x+85)+'" y="236" text-anchor="middle" class="viz-title">'+b.v+'</text>';
        s+='<text x="'+(x+85)+'" y="276" text-anchor="middle" class="viz-small">'+b.d+'</text>';
      });
      s+=foMath(150,340,660,60,'[N,C,H,W]=[1,1,8,8]','lg');
      s+=mtxt(480,440,'32×32 түрлі түсті суретте сол схема $[1,3,32,32]$ береді',{size:13,color:MUTED});
    }
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  function renderClassifier(stage,step){
    const g=canvas(stage);
    const xs=[],ws=[],pr=[];
    for(let r=0;r<8;r++) for(let c=0;c<8;c++){ xs.push(X8[r][c]/16); ws.push(WBIN[r][c]); pr.push(X8[r][c]/16*WBIN[r][c]); }
    let s='<text x="36" y="42" class="viz-title">Логистикалық нейрон: 64 пиксельге 64 салмақ</text>';
    // левая колонка: цифра сверху, те же веса 8×8 под ней
    s+=matrix(X8,40,100,28,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',title:'$X$ · 8×8'});
    s+=arrow(272,158,322,158,BLUE,false);
    if(step>=1){
      s+=matrix(WBIN,40,400,28,{fillFn:(v)=>wFill(v,2.2),stroke:'#E2DED6',showNumbers:false,title:'сол $\\mathbf w$, 8×8 түрінде'});
      s+='<text x="152" y="646" text-anchor="middle" class="viz-small">жасыл: жетіні қолдайды</text><text x="152" y="666" text-anchor="middle" class="viz-small">қызыл: қарсы</text>';
    }
    // три полосы справа: x, w, x⊙w
    const stripX=340, stripW=8, stripGap=1, mid=stripX+32*(stripW+stripGap);
    const strip=(vals,y,label,mode)=>{
      let t=mtxt(stripX,y-12,label,{anchor:'start',w:560,size:15});
      vals.forEach((v,i)=>{
        const x=stripX+i*(stripW+stripGap);
        let fill='#FFFFFF',stroke='#D7D3CB';
        if(mode==='x'){ fill=v?shade(v*16):'#fff'; stroke='#C6D5E4'; }
        else { fill=wFill(v,mode==='w'?2.2:1.2); stroke=signStroke(v); }
        t+='<rect x="'+x+'" y="'+y+'" width="'+stripW+'" height="28" fill="'+fill+'" stroke="'+stroke+'"/>';
      });
      return t;
    };
    s+='<g opacity="1">'+strip(xs,110,'$\\mathbf x=\\operatorname{vec}(X\')$ · 64 сан','x')+'</g>';
    s+='<g opacity="'+(step>=1?1:0.18)+'">'+strip(ws,200,'$\\mathbf w$ · 64 оқытылған салмақ','w')+'</g>';
    s+='<g opacity="'+(step>=2?1:0.18)+'">'+strip(pr,290,'$\\mathbf x\\odot\\mathbf w$ · 64 үлес','w')+'</g>';
    // формула под полосами, по центру полос
    s+=foMath(mid-200,336,400,48,step<2?'z=\\mathbf x^\\top\\mathbf w+b':(step<3?'x_k w_k':'z=\\sum_{k=0}^{63}x_kw_k+b'),'md');
    if(step>=3){
      s+='<text x="'+stripX+'" y="414" class="viz-small">+9,05 оң үлестер</text>';
      s+='<text x="'+stripX+'" y="436" class="viz-small">−3,56 теріс үлестер</text>';
      s+=mtxt(stripX,458,'$b=-3{,}08$',{anchor:'start',w:200,size:13,color:MUTED});
      s+=arrow(520,430,700,430,GREEN,false);
      s+='<rect x="712" y="394" width="200" height="72" rx="12" fill="#F0FAF0" stroke="'+GREEN+'" stroke-width="2"/>';
      s+='<text x="812" y="422" text-anchor="middle" class="viz-small">логит</text>'+mtxt(812,452,'$z=2{,}42$',{size:17});
    }
    if(step>=4){
      const sx0=340, sx1=640, sy0=640, sy1=520, cx=(sx0+sx1)/2, ymid=(sy0+sy1)/2;
      s+=mtxt(sx0,506,'$\\sigma(z)=1/(1+e^{-z})$',{anchor:'start',w:300,size:15});
      s+='<line x1="'+sx0+'" y1="'+ymid+'" x2="'+sx1+'" y2="'+ymid+'" stroke="#D7D3CB" stroke-dasharray="4 4"/>';
      s+='<path d="M'+sx0+' '+(sy0-6)+' C'+(sx0+90)+' '+(sy0-6)+' '+(cx-20)+' '+(sy0-2)+' '+cx+' '+ymid+' C'+(cx+20)+' '+(sy1+2)+' '+(sx1-90)+' '+(sy1+4)+' '+sx1+' '+(sy1+4)+'" fill="none" stroke="'+GREEN+'" stroke-width="3"/>';
      s+='<circle cx="'+(cx+58)+'" cy="'+(ymid-38)+'" r="7" fill="'+GREEN+'"/>';
      s+=foMath(sx0,650,300,44,'\\hat p_7=\\sigma(2{,}42)=0{,}918','md');
    }
    if(step>=5){
      s+=arrow(812,470,812,540,GREEN,false);
      s+='<rect x="712" y="548" width="200" height="72" rx="12" fill="#F0FAF0" stroke="'+GREEN+'" stroke-width="2"/>';
      s+='<text x="812" y="576" text-anchor="middle" class="viz-small">шек 0,5</text><text x="812" y="604" text-anchor="middle" class="viz-label viz-green">класс: 7</text>';
    }
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  function renderTraining(stage,step){
    const g=canvas(stage);
    let s='<text x="36" y="42" class="viz-title">Он класс, softmax және оқытылған үлгілер</text>';
    const barX=k=>130+k*76, barW=46;
    if(step===0){
      // вход: цифра и её распрямлённый столбец x; справа матрица W 64×10 из обученных весов, под ней b
      s+=matrix(X8,40,170,20,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',title:'$X$ · 8×8'});
      s+=arrow(208,250,248,250,BLUE,false);
      const top=110, rh=5, colX=k=>350+k*56, colW=44;
      const xs=[]; for(let r=0;r<8;r++) for(let c=0;c<8;c++) xs.push(X8[r][c]);
      s+=mtxt(272,top-14,'$\\mathbf x$',{size:15});
      xs.forEach((v,i)=>{ s+='<rect x="262" y="'+(top+i*rh)+'" width="20" height="'+rh+'" fill="'+(v?shade(v):'#fff')+'" stroke="none"/>'; });
      s+='<rect x="262" y="'+top+'" width="20" height="'+(64*rh)+'" fill="none" stroke="'+BLUE+'" stroke-width="1.5"/>';
      for(let k=0;k<10;k++){
        const x=colX(k);
        s+=mtxt(x+colW/2,top-14,'$\\mathbf w^{('+k+')}$',{size:14,w:56});
        for(let i=0;i<64;i++){ const v=TPL[k][Math.floor(i/8)][i%8]; s+='<rect x="'+x+'" y="'+(top+i*rh)+'" width="'+colW+'" height="'+rh+'" fill="'+wFill(v,1.8)+'" stroke="none"/>'; }
        s+='<rect x="'+x+'" y="'+top+'" width="'+colW+'" height="'+(64*rh)+'" fill="none" stroke="'+YELLOW+'" stroke-width="1.5"/>';
        s+='<rect x="'+x+'" y="'+(top+64*rh+16)+'" width="'+colW+'" height="24" rx="3" fill="#FFF8D9" stroke="'+YELLOW+'" stroke-width="1.5"/>';
        s+=mtxt(x+colW/2,top+64*rh+33,'$b_{'+k+'}$',{size:13,w:44});
      }
      const right=colX(9)+colW;
      s+=mtxt((350+right)/2,top+64*rh+70,'$W$ · 64×10: жол = пиксель, баған = класс',{size:13,color:MUTED,w:560});
      s+=mtxt(right+28,top+32*rh+5,'$W$',{size:17,w:40});
      s+=mtxt(right+28,top+64*rh+33,'$\\mathbf b$',{size:17,w:40});
    } else if(step===1||step===4){
      // логиты и градиент: есть отрицательные столбцы, номера классов — отдельной строкой внизу
      const vals=step===1?LOGITS:PROBS.map((p,k)=>p-(k===7?1:0));
      const maxAbs=Math.max.apply(null,vals.map(Math.abs));
      const base=250, scale=140;
      s+='<line x1="100" y1="'+base+'" x2="890" y2="'+base+'" stroke="#BDB8AE"/>';
      vals.forEach((v,k)=>{
        const h=Math.max(1,Math.abs(v)/maxAbs*scale), x=barX(k);
        const y=v>=0?base-h:base, c=k===7?GREEN:(v<0?RED:BLUE);
        s+='<rect x="'+x+'" y="'+y+'" width="'+barW+'" height="'+h+'" rx="4" fill="'+c+'" fill-opacity=".78"/>';
        s+='<text x="'+(x+barW/2)+'" y="'+(v>=0?y-8:base+h+18)+'" text-anchor="middle" class="viz-small">'+num(v,step===1?2:3)+'</text>';
        s+='<text x="'+(x+barW/2)+'" y="430" text-anchor="middle" class="viz-label">'+k+'</text>';
      });
      s+=mtxt(480,80,step===1?'$z_0,\\ldots,z_9$ логиттері: кез келген сандар':'логиттер бойынша градиент: $\\hat{\\mathbf p}-\\mathbf y$',{size:15});
      s+=foMath(230,456,500,60,step===1?'\\mathbf z=W^\\top\\mathbf x+\\mathbf b':'\\dfrac{\\partial L}{\\partial z_k}=\\hat p_k-y_k','lg');
    } else if(step===2||step===3){
      const base=400;
      s+='<line x1="100" y1="'+base+'" x2="890" y2="'+base+'" stroke="#BDB8AE"/>';
      PROBS.forEach((v,k)=>{
        const h=v*280, x=barX(k), c=k===7?GREEN:BLUE;
        s+='<rect x="'+x+'" y="'+(base-h)+'" width="'+barW+'" height="'+h+'" rx="4" fill="'+c+'" fill-opacity="'+(step===3&&k!==7?'.35':'.78')+'"/>';
        if(step===2) s+='<text x="'+(x+barW/2)+'" y="'+(base-h-8)+'" text-anchor="middle" class="viz-small">'+num(v,3)+'</text>';
        s+='<text x="'+(x+barW/2)+'" y="430" text-anchor="middle" class="viz-label">'+k+'</text>';
      });
      if(step===2){
        s+=mtxt(480,80,'softmax-тан кейін: қосынды 1-ге тең',{size:15});
        s+=foMath(230,456,500,60,'\\hat p_k=\\dfrac{e^{z_k}}{\\sum_j e^{z_j}}','lg');
      } else {
        s+='<rect x="150" y="110" width="330" height="110" rx="12" fill="#FFF4F4" stroke="'+RED+'" stroke-width="2"/>';
        s+=mtxt(315,148,'шын класс $y=7$',{size:15});
        s+=mtxt(315,192,'$L=0{,}1162$',{size:20,color:RED});
        s+=arrow(480,165,barX(7)-8,190,RED,true);
        s+=foMath(230,456,500,60,'L=-\\log\\hat p_y=-\\log 0{,}8903','lg');
      }
    } else {
      for(let k=0;k<10;k++){
        const col=k%5,row=Math.floor(k/5),x=52+col*186,y=110+row*220,c=k===7?GREEN:BLUE;
        s+=matrix(TPL[k],x,y,17,{fillFn:(v)=>wFill(v,1.8),showNumbers:false,stroke:'#E8E5DE',outline:c});
        s+=mtxt(x+68,y+166,k===7?'$\\mathbf w^{(7)}$: жеті':'$\\mathbf w^{('+k+')}$',{size:15});
      }
      s+='<text x="480" y="86" text-anchor="middle" class="viz-label">8×8 түріне қайта жиналған оқытылған салмақтар</text>';
    }
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  function shiftedImage(dx){
    return X8.map(row=>row.map((_,c)=>{ const src=c-dx; return src>=0&&src<8?row[src]:0; }));
  }
  function renderShift(){
    const dx=Number(document.getElementById('shift-range').value);
    const info=SHIFTS[String(dx)], input=shiftedImage(dx);
    const g=document.querySelector('#sh-viz [data-canvas]');
    const cell=34, lx=130, rx=510, gy=110;
    let s='<text x="36" y="42" class="viz-title">Толық байланысқан салмақтар координаталарға байланған</text>';
    s+=matrix(input,lx,gy,cell,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',title:'кіріс: цифр жылжуы '+(dx>0?'+':'')+dx});
    s+=foMath(lx+8*cell,gy+4*cell-26,rx-lx-8*cell,52,'\\odot','lg');
    s+=matrix(TPL[7],rx,gy,cell,{fillFn:(v)=>wFill(v,1.8),showNumbers:false,stroke:'#E8E5DE',title:'оқытылған $\\mathbf w^{(7)}$ үлгісі қозғалмайды'});
    const col=dx>0?'j-'+dx:(dx<0?'j+'+(-dx):'j');
    s+=foMath(lx,gy+8*cell+8,rx+8*cell-lx,44,'z=\\sum_{i,j}X\'_{i,\\,'+col+'}W_{ij}+b','md');
    const ok=info.cls===7, by=gy+8*cell+60, bw=8*cell+40;
    s+='<rect x="'+(lx-20)+'" y="'+by+'" width="'+bw+'" height="72" rx="12" fill="'+(ok?'#F0FAF0':'#FFF4F4')+'" stroke="'+(ok?GREEN:RED)+'" stroke-width="2"/>';
    s+='<text x="'+(lx+4*cell)+'" y="'+(by+28)+'" text-anchor="middle" class="viz-small">бұл цифрдың жеті болу ықтималдығы</text>';
    s+='<text x="'+(lx+4*cell)+'" y="'+(by+56)+'" text-anchor="middle" class="viz-title '+(ok?'viz-green':'viz-red')+'">'+num(info.p,3)+'</text>';
    s+='<rect x="'+(rx-20)+'" y="'+by+'" width="'+bw+'" height="72" rx="12" fill="'+(info.acc>90?'#F0FAF0':'#FFF4F4')+'" stroke="'+(info.acc>90?GREEN:RED)+'" stroke-width="2"/>';
    s+='<text x="'+(rx+4*cell)+'" y="'+(by+28)+'" text-anchor="middle" class="viz-small">бөлек сақталған 540 объектідегі дәлдік</text>';
    s+='<text x="'+(rx+4*cell)+'" y="'+(by+56)+'" text-anchor="middle" class="viz-title '+(info.acc>90?'viz-green':'viz-red')+'">'+num(info.acc,1)+' %</text>';
    g.innerHTML=texNumbers(s);
    document.getElementById('shift-value').textContent=dx===0?'0':(dx>0?'+'+dx:String(dx));
    document.getElementById('shift-readout').innerHTML='<strong>Жылжу '+(dx>0?'+':'')+dx+': жеті болу ықтималдығы '+num(info.p,3)+', болжанған класс '+info.cls+'.</strong> '+(dx===0?'Үлгі мен цифрдың координаталары бірдей: модель сенімді, бүкіл жиындағы дәлдік 97,0%.':'Пиксельдер өзгерген жоқ, тек олардың адрестері өзгерді. Әр сан бөтен салмаққа тап болды, бүкіл жиындағы дәлдіктің жаңа мәні: '+num(info.acc,1)+'%.');
    document.querySelectorAll('[data-shift]').forEach(b=>b.classList.toggle('active',Number(b.dataset.shift)===dx));
    renderMath(document.getElementById('shift-lab'));
  }
  function renderConv(stage,step){
    const g=canvas(stage);
    let s='<text x="36" y="42" class="viz-title">Ораманың бір ұяшығы: тоғыз көбейту және қосынды</text>';
    // окно на шагах 5-6 берём под нужную клетку карты
    const cellRC = step>=5 ? {r:0,c:5} : {r:0,c:0};
    const rr0=cellRC.r, cc0=cellRC.c;
    const win=[0,1,2].map(u=>[0,1,2].map(v=>X8[rr0+u][cc0+v]));
    const prods=[0,1,2].map(u=>[0,1,2].map(v=>win[u][v]*KV[u][v]));
    // ЛЕВО: вход 8×8 с подсвеченным окном
    const hi=step>=1?{r:rr0,c:cc0,h:3,w:3,fill:'#FFF7C9',stroke:YELLOW}:null;
    s+=matrix(X8,40,95,30,{fillFn:shade,stroke:'#D7D3CB',showNumbers:false,highlight:hi,title:'$X$ кірісі · 8×8'});
    if(step>=1) s+='<text x="160" y="357" text-anchor="middle" class="viz-small">3×3 терезе, позиция ('+rr0+', '+cc0+')</text>';

    if(step===0){
      // шаг 0: показываем только ядро крупно
      s+=matrix(KV,482,150,72,{fillFn:v=>v>0?'#F0FAF0':(v<0?'#FFF4F4':'#F6F5F1'),textColorFn:()=>INK,stroke:'#C9C2B8',title:'$K$ ядросы · 3×3'});
      s+='<text x="590" y="400" text-anchor="middle" class="viz-small">сол баған +1, оң баған −1, ортасы 0</text>';
      s+=foMath(410,430,360,58,'K\\in\\mathbb{R}^{3\\times3},\\quad b\\in\\mathbb{R}','lg');
      g.innerHTML=texNumbers(s); renderMath(stage); return;
    }

    // стрелка вынимания окна
    s+=arrow(310,240,360,240,YELLOW,false);
    // вынутое окно P (крупно, с числами) — верхний ряд
    s+=matrix(win,380,110,58,{fillFn:v=>shade(v),textColorFn:()=>INK,stroke:'#C9C2B8',title:'$P$ терезесі · пиксельдер'});
    // ⊙
    s+=foMath(560,150,60,58,'\\odot','lg');
    // ядро K (крупно) — рядом
    s+=matrix(KV,624,110,58,{fillFn:v=>v>0?'#F0FAF0':(v<0?'#FFF4F4':'#F6F5F1'),textColorFn:()=>INK,stroke:'#C9C2B8',title:'$K$ салмақтары'});

    if(step===1){
      s+='<text x="590" y="310" text-anchor="middle" class="viz-small">шығыс ұяшығы ('+rr0+', '+cc0+') дәл осы тоғыз пиксельмен байланысқан</text>';
      s+=foMath(350,350,480,58,'P=X_{'+rr0+':'+(rr0+3)+',\\,'+cc0+':'+(cc0+3)+'}','lg');
      g.innerHTML=texNumbers(s); renderMath(stage); return;
    }

    // шаги 2–4: показываем девять попарных произведений отдельной таблицей
    if(step<5){
    s+='<text x="590" y="310" text-anchor="middle" class="viz-small">әр пиксель сол ұяшықтағы салмаққа көбейтіледі</text>';
    // таблица произведений: тройка «пиксель × вес = результат»
    // ширина тройки: pcell + ×(16) + pcell + =(16) + pcell = 3*pcell+32; шаг колонки — с запасом
    const pcell=44, opGap=18, tripW=3*pcell+2*opGap, colGap=26, rowGap=12;
    const tableW=3*tripW+2*colGap, px=(960-tableW)/2, py=376;
    for(let u=0;u<3;u++) for(let v=0;v<3;v++){
      const x=px+v*(tripW+colGap), y=py+u*(pcell+rowGap);
      const pv=win[u][v], kv=KV[u][v], res=prods[u][v];
      const xPix=x, xMul=x+pcell+opGap/2, xKer=x+pcell+opGap, xEq=x+2*pcell+opGap+opGap/2, xRes=x+2*pcell+2*opGap;
      // пиксель
      s+='<rect x="'+xPix+'" y="'+y+'" width="'+pcell+'" height="'+pcell+'" fill="'+shade(pv)+'" stroke="#C9C2B8"/>';
      s+='<text x="'+(xPix+pcell/2)+'" y="'+(y+pcell*.66)+'" text-anchor="middle" font-size="16" fill="'+INK+'">'+pv+'</text>';
      s+=mtxt(xMul,y+pcell*.66,'$\\times$',{size:14,color:MUTED,w:20});
      // вес
      const kfill=kv>0?'#F0FAF0':(kv<0?'#FFF4F4':'#F6F5F1');
      s+='<rect x="'+xKer+'" y="'+y+'" width="'+pcell+'" height="'+pcell+'" fill="'+kfill+'" stroke="#C9C2B8"/>';
      s+='<text x="'+(xKer+pcell/2)+'" y="'+(y+pcell*.66)+'" text-anchor="middle" font-size="16" fill="'+INK+'">'+kv+'</text>';
      s+=mtxt(xEq,y+pcell*.66,'$=$',{size:14,color:MUTED,w:20});
      // результат
      const rfill=res>0?'#DFF2D1':(res<0?'#FDE3E3':'#F6F5F1');
      s+='<rect x="'+xRes+'" y="'+y+'" width="'+pcell+'" height="'+pcell+'" fill="'+rfill+'" stroke="#B8CBB0" stroke-width="1.6"/>';
      s+='<text x="'+(xRes+pcell/2)+'" y="'+(y+pcell*.66)+'" text-anchor="middle" font-size="16" font-weight="700" fill="'+INK+'">'+res+'</text>';
    }
    }

    if(step===2){
      s+='<text x="590" y="332" text-anchor="middle" class="viz-small">пиксель × салмақ = үлес · тоғыз тәуелсіз көбейту</text>';
      g.innerHTML=texNumbers(s); renderMath(stage); return;
    }

    // шаг 3: сумма девяти результатов
    if(step===3){
      const left=win[0][0]+win[1][0]+win[2][0], right=win[0][2]+win[1][2]+win[2][2];
      s+=foMath(90,545,780,62,'Z_{'+rr0+cc0+'}=\\underbrace{('+win[0][0]+'+'+win[1][0]+'+'+win[2][0]+')}_{\\text{сол баған}}-\\underbrace{('+win[0][2]+'+'+win[1][2]+'+'+win[2][2]+')}_{\\text{оң баған}}='+(left-right),'lg');
      s+='<text x="480" y="628" text-anchor="middle" class="viz-small">минус: бұл терезенің оң жағы жарығырақ, фильтр сызықтың сол жиегін тапты</text>';
      g.innerHTML=texNumbers(s); renderMath(stage); return;
    }
    // шаг 4: bias и ReLU
    if(step===4){
      s+=foMath(200,545,560,62,'A_{'+rr0+cc0+'}=\\operatorname{ReLU}(Z_{'+rr0+cc0+'}+b)=\\max(0,-25)=0','lg');
      s+='<text x="480" y="628" text-anchor="middle" class="viz-small">сызықтық орамадан кейін активация келеді: ReLU теріс жауаптарды нөлдейді</text>';
      g.innerHTML=texNumbers(s); renderMath(stage); return;
    }
    // шаг 5-6: новая позиция, положительный отклик, запись в карту
    // карта 6×6 — по центру под окном и ядром
    const out=Array.from({length:6},()=>Array(6).fill('·'));
    out[0][5]=47;
    const mapCell=34, mapX=(960-6*mapCell)/2, mapY=350;
    s+='<text x="'+(mapX+6*mapCell/2)+'" y="'+(mapY-14)+'" text-anchor="middle" class="viz-label">белгілер картасы · 6×6</text>';
    s+=matrix(out,mapX,mapY,mapCell,{fillFn:(v,r,c)=>(r===0&&c===5)?'#DFF2D1':'#fff',stroke:'#B8CBB0'});
    // стрелка от ядра K (сверху) к подсвеченной клетке (0,5) карты
    s+=arrow(700,290,mapX+5*mapCell+mapCell/2,mapY-6,GREEN,false);
    s+='<text x="480" y="634" text-anchor="middle" class="viz-small">сол фильтр сызықтың оң жиегіне жылжыды: сол жағы жарығырақ, +47 жауабы (0, 5) ұяшығына түседі</text>';
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  let scanAll=false;
  function renderScan(){
    const idx=Number(document.getElementById('scan-range').value), r=Math.floor(idx/6), c=idx%6;
    const g=document.querySelector('#sc-viz [data-canvas]');
    let s='<text x="36" y="42" class="viz-title">Бір фильтр · отыз алты позиция</text>';
    s+=matrix(X8,50,105,36,{fillFn:shade,stroke:'#D7D3CB',textColorFn:(v,rr,cc)=>(rr>=r&&rr<r+3&&cc>=c&&cc<c+3)?INK:digitInk(v),highlight:{r:r,c:c,h:3,w:3,fill:'#FFF7C9',stroke:YELLOW},title:'$X$ · 8×8'});
    s+=matrix(KV,410,180,46,{fillFn:v=>v>0?'#F0FAF0':(v<0?'#FFF4F4':'#F6F5F1'),stroke:'#C9C2B8',title:'ортақ $K$ салмақтары'});
    s+=arrow(350,249,402,249,YELLOW,true)+arrow(564,249,628,249,GREEN,false);
    const shown=ZV.map((row,rr)=>row.map((v,cc)=>(scanAll||rr*6+cc<=idx)?v:'·'));
    s+=matrix(shown,640,123,42,{fillFn:(v,rr,cc)=>rr===r&&cc===c?'#DFF2D1':(v==='·'?'#fff':(v>0?'#F3FAF0':(v<0?'#FDF2F2':'#F6F5F1'))),stroke:'#B8CBB0',title:'$Z$ · 6×6'});
    const win=[0,1,2].map(u=>[0,1,2].map(v=>X8[r+u][c+v]));
    const left=win[0][0]+win[1][0]+win[2][0], right=win[0][2]+win[1][2]+win[2][2];
    s+=foMath(120,412,720,62,'Z_{'+r+','+c+'}=\\sum_{u=0}^{2}\\sum_{v=0}^{2}X_{'+r+'+u,\\,'+c+'+v}K_{uv}=('+left+')-('+right+')='+ZV[r][c],'lg');
    g.innerHTML=texNumbers(s);
    document.getElementById('scan-value').textContent=(idx+1)+' / 36';
    const sign=ZV[r][c]>0?'сызықтың оң жиегі':(ZV[r][c]<0?'сызықтың сол жиегі':'айырма жоқ');
    // подробная раскладка девяти произведений
    const m=t=>'<span class="math-inline" data-tex="'+t+'"></span>';
    document.getElementById('scan-readout').innerHTML='<strong>Позиция '+m('('+r+','+c+')')+': '+m('Z_{'+r+','+c+'}='+ZV[r][c])+', '+sign+'.</strong> '+
      'Терезе жабатын кіріс пиксельдері: жолдар '+r+'–'+(r+2)+', бағандар '+c+'–'+(c+2)+'. '+
      'Ядроның ортаңғы бағаны нөлге тең, сондықтан қосындыға терезенің тек сол және оң бағандары кіреді: '+
      'сол баған ('+win[0][0]+', '+win[1][0]+', '+win[2][0]+') +1-ге, оң баған ('+win[0][2]+', '+win[1][2]+', '+win[2][2]+') −1-ге көбейтіледі. '+
      'Барлығы '+m(left+'-'+right+'='+ZV[r][c])+'. Тоғыз салмақ қалған 35 позициядағымен бірдей.';
    document.getElementById('scan-fill').textContent=scanAll?'Қадамдап көрсету':'Бүкіл картаны толтыру';
    renderMath(document.getElementById('scan-lab'));
  }

  function renderChannels(stage,step){
    const g=canvas(stage);
    let s='<text x="36" y="42" class="viz-title">Фильтрлер, арналар және қабат параметрлері</text>';
    if(step===0){
      // две согласованные строки: верхняя (вертикальный фильтр), нижняя (горизонтальный)
      const rowTopY=110, rowBotY=330, kCell=38, mCell=30;
      // общий вход слева, по центру между двумя строками
      s+=matrix(X8,40,215,26,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',title:'бір $X$ кірісі · 8×8'});
      const inMidY=215+8*26/2; // центр входа
      // верхняя строка
      const kTopY=rowTopY, k1x=330;
      s+=matrix(KV,k1x,kTopY,kCell,{fillFn:v=>v>0?'#F0FAF0':(v<0?'#FFF4F4':'#F6F5F1'),textColorFn:()=>INK,stroke:'#C9C2B8',title:'$K^{(1)}$ тік'});
      const kTopMid=kTopY+3*kCell/2;
      s+=matrix(ZV,560,kTopY-33,mCell,{fillFn:v=>v>0?'#F3FAF0':(v<0?'#FDF2F2':'#F6F5F1'),stroke:'#B8CBB0',title:'$Z^{(1)}$ · 6×6'});
      const zTopMid=(kTopY-33)+6*mCell/2;
      // нижняя строка
      const kBotY=rowBotY, k2x=330;
      s+=matrix(KH,k2x,kBotY,kCell,{fillFn:v=>v>0?'#F0FAF0':(v<0?'#FFF4F4':'#F6F5F1'),textColorFn:()=>INK,stroke:'#C9C2B8',title:'$K^{(2)}$ көлденең'});
      const kBotMid=kBotY+3*kCell/2;
      s+=matrix(ZH,560,kBotY-33,mCell,{fillFn:v=>v>0?'#F3FAF0':(v<0?'#FDF2F2':'#F6F5F1'),stroke:'#B8CBB0',title:'$Z^{(2)}$ · 6×6'});
      const zBotMid=(kBotY-33)+6*mCell/2;
      // стрелки: вход → каждое ядро, ядро → своя карта, на согласованных высотах
      s+=arrow(256,inMidY,k1x-8,kTopMid,YELLOW,false)+arrow(256,inMidY,k2x-8,kBotMid,YELLOW,false);
      s+=arrow(k1x+3*kCell+8,kTopMid,552,zTopMid,GREEN,false)+arrow(k2x+3*kCell+8,kBotMid,552,zBotMid,GREEN,false);
      s+='<text x="820" y="'+(zTopMid-10)+'" class="viz-small">максимум +47</text><text x="820" y="'+(zTopMid+14)+'" class="viz-small">оң жиектерде</text>';
      s+='<text x="820" y="'+(zBotMid-10)+'" class="viz-small">максимум +33</text><text x="820" y="'+(zBotMid+14)+'" class="viz-small">көлденеңдерде</text>';
    } else if(step===1){
      s+=stackPlanes(1,95,160,210,210,[BLUE],'кіріс · 1×8×8');
      s+=arrow(330,265,430,265,YELLOW,false);
      s+=stackPlanes(2,530,160,210,210,[GREEN,'#8B6BB7'],'шығыс · 2×6×6');
      s+=foMath(280,430,400,58,'Z\\in\\mathbb{R}^{2\\times6\\times6}','lg');
      s+='<text x="480" y="520" text-anchor="middle" class="viz-small">координаталары ортақ, мағынасы әртүрлі екі жазықтық</text>';
    } else if(step===2){
      const names=['R','G','B'],cols=['#C0392B','#27AE60','#2E6FBF'];
      for(let i=0;i<3;i++){
        s+='<rect x="'+(120+i*80)+'" y="'+(150+i*40)+'" width="230" height="230" rx="8" fill="'+cols[i]+'" fill-opacity=".14" stroke="'+cols[i]+'" stroke-width="2"/>';
        s+='<text x="'+(135+i*80)+'" y="'+(178+i*40)+'" class="viz-label" fill="'+cols[i]+'">'+names[i]+'</text>';
      }
      s+=foMath(500,220,400,60,'X\\in\\mathbb{R}^{3\\times H\\times W}','lg');
      s+='<text x="700" y="330" text-anchor="middle" class="viz-small">координаталары бірдей үш матрица,</text>';
      s+='<text x="700" y="358" text-anchor="middle" class="viz-small">бөлек үш сурет емес</text>';
    } else if(step===3){
      s+=stackPlanes(3,90,150,200,200,[BLUE,BLUE,BLUE],'кіріс · 3×6×6');
      s+=arrow(345,255,425,255,YELLOW,false);
      s+=stackPlanes(3,470,190,110,110,[YELLOW,YELLOW,YELLOW],'фильтр · 3×3×3');
      s+=arrow(640,255,720,255,GREEN,false);
      s+=stackPlanes(1,760,190,150,150,[GREEN],'карта · 4×4');
      s+=foMath(230,420,500,60,'C_{in}=3\\ \\Longrightarrow\\ K^{(m)}\\in\\mathbb{R}^{3\\times3\\times3}','lg');
      s+='<text x="480" y="520" text-anchor="middle" class="viz-small">фильтр тереңдігін адам емес, кіріс анықтайды</text>';
    } else if(step===4){
      // три канала: у каждого своё окно 3×3 и своё ядро 3×3, каждый даёт частичную сумму
      const chans=[
        {name:'R', col:'#C0392B', win:[[2,0,0],[1,2,0],[0,2,1]], ker:[[-1,1,-1],[1,1,0],[-1,1,-1]], sum:2},
        {name:'G', col:'#27AE60', win:[[2,1,1],[1,0,1],[1,0,0]], ker:[[1,-1,1],[1,0,-1],[1,-1,-1]], sum:3},
        {name:'B', col:'#2E6FBF', win:[[1,1,0],[0,0,2],[1,2,2]], ker:[[-1,0,-1],[0,-1,-1],[0,0,1]], sum:-1}
      ];
      const cell=26, rowY=[100,240,380], winX=90, kerX=250, sumX=430;
      chans.forEach((ch,i)=>{
        const y=rowY[i], midY=y+3*cell/2;
        // метка канала
        s+='<text x="60" y="'+(midY+5)+'" text-anchor="middle" class="viz-label" fill="'+ch.col+'">'+ch.name+'</text>';
        // окно канала (подкрашено в цвет канала по яркости)
        const chRGB=[[192,57,43],[39,174,96],[46,111,191]][i];
        for(let u=0;u<3;u++) for(let v=0;v<3;v++){
          const t=ch.win[u][v]/2*0.55;
          s+='<rect x="'+(winX+v*cell)+'" y="'+(y+u*cell)+'" width="'+cell+'" height="'+cell+'" fill="'+mix([255,255,255],chRGB,t)+'" stroke="#D5D1C8"/>';
          s+='<text x="'+(winX+v*cell+cell/2)+'" y="'+(y+u*cell+cell*.66)+'" text-anchor="middle" font-size="12" fill="'+INK+'">'+ch.win[u][v]+'</text>';
        }
        s+=mtxt(winX+cell*1.5,y-8,'терезе $X_'+ch.name+'$',{size:13});
        // ⊙
        s+=mtxt(kerX-22,midY+5,'$\\odot$',{size:16,color:MUTED,w:30});
        // ядро канала
        for(let u=0;u<3;u++) for(let v=0;v<3;v++){
          const kv=ch.ker[u][v], kf=kv>0?'#F0FAF0':(kv<0?'#FFF4F4':'#F6F5F1');
          s+='<rect x="'+(kerX+v*cell)+'" y="'+(y+u*cell)+'" width="'+cell+'" height="'+cell+'" fill="'+kf+'" stroke="#C9C2B8"/>';
          s+='<text x="'+(kerX+v*cell+cell/2)+'" y="'+(y+u*cell+cell*.66)+'" text-anchor="middle" font-size="12" fill="'+INK+'">'+kv+'</text>';
        }
        s+=mtxt(kerX+cell*1.5,y-8,'ядро $K_'+ch.name+'$',{size:13});
        // = частичная сумма
        s+=mtxt(sumX-22,midY+5,'$=$',{size:16,color:MUTED,w:30});
        s+='<rect x="'+sumX+'" y="'+(midY-26)+'" width="120" height="52" rx="8" fill="#FBFAF7" stroke="'+ch.col+'" stroke-width="2"/>';
        s+='<text x="'+(sumX+60)+'" y="'+(midY-6)+'" text-anchor="middle" class="viz-small">үлес '+ch.name+'</text>';
        s+='<text x="'+(sumX+60)+'" y="'+(midY+18)+'" text-anchor="middle" class="viz-label" fill="'+ch.col+'">'+(ch.sum>=0?'+':'')+ch.sum+'</text>';
        // плюс между строками
        if(i<2) s+='<text x="'+(sumX+60)+'" y="'+(rowY[i]+3*cell+30)+'" text-anchor="middle" font-size="20" fill="'+MUTED+'">+</text>';
      });
      // аккуратная сборка: от правого края каждого вклада — короткий отрезок к вертикальной шине, шина → bias → клетка
      const boxR=sumX+120;                 // правый край блоков вклада (550)
      const spineX=600;                    // вертикальная шина
      const midRow=rowY[1]+3*cell/2;       // центр среднего ряда
      rowY.forEach(y=>{ const cy=y+3*cell/2; s+='<path d="M'+boxR+' '+cy+' L'+spineX+' '+cy+'" fill="none" stroke="'+MUTED+'" stroke-width="1.6"/>'; });
      s+='<path d="M'+spineX+' '+(rowY[0]+3*cell/2)+' L'+spineX+' '+(rowY[2]+3*cell/2)+'" fill="none" stroke="'+MUTED+'" stroke-width="1.6"/>';
      // шина → bias
      s+=arrow(spineX,midRow,648,midRow,MUTED,false);
      s+='<rect x="656" y="'+(midRow-22)+'" width="120" height="44" rx="8" fill="#FFF8D9" stroke="'+YELLOW+'" stroke-width="1.8"/>';
      s+=mtxt(716,midRow+5,'$+\\,b=0{,}5$');
      // bias → одна клетка
      s+=arrow(776,midRow,820,midRow,GREEN,false);
      s+='<rect x="828" y="'+(midRow-38)+'" width="118" height="76" rx="12" fill="#F0FAF0" stroke="'+GREEN+'" stroke-width="2"/>';
      s+='<text x="887" y="'+(midRow-14)+'" text-anchor="middle" class="viz-small">бір картаның</text>';
      s+='<text x="887" y="'+(midRow+6)+'" text-anchor="middle" class="viz-small">бір ұяшығы</text>';
      s+='<text x="887" y="'+(midRow+32)+'" text-anchor="middle" class="viz-title viz-green">4,5</text>';
    } else if(step===5){
      const blocks=[{t:'X',d:'кіріс',c:BLUE},{t:'K\\ast X+b',d:'сызықтық бөлік',c:YELLOW},{t:'g(\\cdot)',d:'бейсызықтық',c:GREEN},{t:'A^{(1)}',d:'қабат шығысы',c:GREEN}];
      blocks.forEach((b,i)=>{
        const x=50+i*235;
        s+='<rect x="'+x+'" y="200" width="185" height="130" rx="12" fill="#FBFAF7" stroke="'+b.c+'" stroke-width="2"/>';
        s+=mtxt(x+92,252,'$'+b.t+'$',{size:21,color:b.c,w:180});
        s+='<text x="'+(x+92)+'" y="296" text-anchor="middle" class="viz-small">'+b.d+'</text>';
        if(i<3) s+=arrow(x+188,265,x+232,265,MUTED,false);
      });
      s+='<text x="480" y="390" text-anchor="middle" class="viz-small">толық байланысқан қабаттағыдай үш әрекет</text>';
    } else if(step===6){
      s+=stackPlanes(3,80,180,120,120,[YELLOW,YELLOW,YELLOW],'бір фильтр 3×3×3');
      s+=mtxt(170,360,'$27+1=28$',{size:19,color:YELLOW,w:160});
      s+='<text x="170" y="392" text-anchor="middle" class="viz-small">салмақ және бір ығысу</text>';
      s+=arrow(300,250,380,250,MUTED,false);
      for(let i=0;i<10;i++) s+='<rect x="'+(400+i*46)+'" y="180" width="36" height="120" rx="5" fill="#FFF8D9" stroke="'+YELLOW+'"/>';
      s+='<text x="630" y="150" text-anchor="middle" class="viz-label">осындай он фильтр</text>';
      s+=foMath(400,340,470,62,'10\\cdot(3\\cdot3\\cdot3+1)=280','lg');
      s+='<text x="630" y="450" text-anchor="middle" class="viz-small">сурет 8×8 не 5000×5000 болсын, параметр бәрібір 280</text>';
    } else {
      s+=stackPlanes(3,80,170,190,190,[BLUE,BLUE,BLUE],'кіріс · 3×6×6');
      s+=arrow(330,265,410,265,YELLOW,false);
      s+=stackPlanes(2,450,205,110,110,[YELLOW,YELLOW],'2 фильтр 3×3×3');
      s+=arrow(620,265,700,265,GREEN,false);
      s+=stackPlanes(2,730,195,150,150,[GREEN,'#8B6BB7'],'шығыс · 2×4×4');
      s+=foMath(200,430,560,60,'[3,6,6]\\;\\longrightarrow\\;[2,4,4]','lg');
      s+='<text x="480" y="520" text-anchor="middle" class="viz-small">шығыс тереңдігін тек фильтрлер саны анықтайды</text>';
    }
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  function renderShape(){
    const K=Number(document.getElementById('kernel-range').value);
    const P=Number(document.getElementById('padding-range').value);
    const S=Number(document.getElementById('stride-range').value);
    const n=8, np=n+2*P, out=Math.floor((np-K)/S)+1;
    const g=document.querySelector('#sp-viz [data-canvas]');
    const cell=Math.min(36,Math.floor(360/np));
    let s=mtxt(36,42,'Пішін калькуляторы: $K$, $P$ және $S$',{anchor:'start',w:500,size:18,weight:700});
    const x0=60,y0=110;
    for(let r=0;r<np;r++) for(let c=0;c<np;c++){
      const ir=r-P, ic=c-P, inside=ir>=0&&ir<n&&ic>=0&&ic<n;
      const v=inside?X8[ir][ic]:0;
      s+='<rect x="'+(x0+c*cell)+'" y="'+(y0+r*cell)+'" width="'+cell+'" height="'+cell+'" fill="'+(inside?shade(v):'#F1EFE9')+'" stroke="'+(inside?'#D7D3CB':'#DCD8D0')+'"/>';
    }
    for(let r=0;r+K<=np;r+=S) for(let c=0;c+K<=np;c+=S)
      s+='<circle cx="'+(x0+c*cell+2)+'" cy="'+(y0+r*cell+2)+'" r="3.4" fill="'+YELLOW+'"/>';
    s+='<rect x="'+x0+'" y="'+y0+'" width="'+(K*cell)+'" height="'+(K*cell)+'" fill="none" stroke="'+YELLOW+'" stroke-width="2.4"/>';
    s+='<text x="'+x0+'" y="'+(y0-18)+'" class="viz-label">жиегі бар кіріс: '+np+'×'+np+'</text>';
    s+='<text x="'+x0+'" y="'+(y0+np*cell+22)+'" class="viz-small">сары нүктелер: терезелердің сол жоғарғы бұрышы</text>';
    const oc=Math.min(46,Math.floor(260/Math.max(out,1))), ox=750-out*oc/2;
    for(let r=0;r<out;r++) for(let c=0;c<out;c++)
      s+='<rect x="'+(ox+c*oc)+'" y="'+(140+r*oc)+'" width="'+oc+'" height="'+oc+'" fill="#F0FAF0" stroke="'+GREEN+'"/>';
    s+='<text x="750" y="122" text-anchor="middle" class="viz-label">шығыс: '+out+'×'+out+'</text>';
    s+=foMath(550,150+out*oc,400,64,'\\left\\lfloor\\frac{8+2\\cdot'+P+'-'+K+'}{'+S+'}\\right\\rfloor+1='+out,'lg');
    g.innerHTML=texNumbers(s);
    document.getElementById('kernel-value').textContent=K;
    document.getElementById('padding-value').textContent=P;
    document.getElementById('stride-value').textContent=S;
    const same=(out===n), rest=(np-K)%S;
    document.getElementById('shape-readout').innerHTML='<strong>Шығыс '+out+'×'+out+', барлық позиция саны '+(out*out)+'.</strong> '+
      (P?'Нөлдерден жасалған жиек, ені '+P+', кірістің жаңа өлшемі '+np+'×'+np+'. ':'Жиек жоқ, кіріс 8×8 болып қалды. ')+
      (S>1?'Терезенің қадамы '+S+'. ':'Терезе бір ұяшыққа жылжиды. ')+
      (same?'Өлшем кіріспен бірдей: бұл same-орама.':'')+
      (rest?' Терезе жаппайтын соңғы бағандар саны '+rest+', floor оларды тастайды.':'');
    renderMath(document.getElementById('shape-lab'));
  }
  function renderPool(stage,step){
    const g=canvas(stage);
    let s='<text x="36" y="42" class="viz-title">Pooling: отыз алты ұяшық орнына тоғыз терезе</text>';
    const cellFill=(v)=>v>0?'#F3FAF0':'#F6F5F1';
    if(step<=3){
      s+=matrix(AV,110,120,44,{fillFn:cellFill,stroke:'#B8CBB0',title:'$A=\\operatorname{ReLU}(Z)$ · 6×6'});
      for(let r=0;r<3;r++) for(let c=0;c<3;c++){
        const on=(step===1&&r===0)||step>=2;
        s+='<rect x="'+(110+c*88)+'" y="'+(120+r*88)+'" width="88" height="88" fill="none" stroke="'+(on?YELLOW:'#CFC9BE')+'" stroke-width="'+(on?2.6:1.6)+'"/>';
      }
      s+=arrow(392,252,478,252,step>=1?GREEN:MUTED,step<1);
      const res=step===3?POOLA.map(r=>r.map(v=>num(v,2))):POOLM.map((row,r)=>row.map((v,c)=>(step>=2||(step===1&&r===0))?v:'·'));
      s+=matrix(res,500,156,64,{fillFn:(v,r,c)=>v==='·'?'#fff':(Number(String(v).replace(',','.'))>0?'#DFF2D1':'#F6F5F1'),stroke:'#8ABF52',title:step===3?'AvgPool 2×2, $s=2$':'MaxPool 2×2, $s=2$'});
      if(step===3){
        s+=foMath(712,160,220,40,'\\text{avg}=30{,}75','md');
        s+=foMath(712,200,220,40,'\\text{max}=47','md');
        s+='<text x="822" y="270" text-anchor="middle" class="viz-small">орташа мән жалғыз күшті</text><text x="822" y="292" text-anchor="middle" class="viz-small">жауапты бәсеңдетеді</text>';
      }
      if(step===0) s+=foMath(160,430,480,62,'H_{out}=\\left\\lfloor\\frac{6-2}{2}\\right\\rfloor+1=3','lg');
      if(step===1) s+=foMath(120,430,560,62,'\\max\\{0,0,0,1\\}=1,\\quad\\max\\{18,47,14,44\\}=47','md');
      if(step===2) s+=foMath(160,430,480,62,'36\\ \\text{сан}\\;\\longrightarrow\\;9\\ \\text{сан}','lg');
      if(step===3) s+=foMath(100,430,600,62,'\\tfrac{18+47+14+44}{4}=30{,}75','lg');
    } else if(step===4){
      s+=stackPlanes(3,90,170,190,190,[GREEN,'#8B6BB7','#D17A42'],'кіріс · $n_C\\times5\\times5$');
      s+=arrow(340,265,430,265,YELLOW,false);
      s+='<rect x="440" y="215" width="130" height="100" rx="10" fill="#FFF8D9" stroke="'+YELLOW+'" stroke-width="2"/>';
      s+='<text x="505" y="252" text-anchor="middle" class="viz-small">MaxPool</text>'+mtxt(505,288,'$f=3,\\ s=1$');
      s+=arrow(590,265,670,265,GREEN,false);
      s+=stackPlanes(3,700,190,150,150,[GREEN,'#8B6BB7','#D17A42'],'шығыс · $n_C\\times3\\times3$');
      s+=foMath(230,420,500,60,'\\left\\lfloor\\frac{5-3}{1}\\right\\rfloor+1=3,\\qquad n_C\\ \\text{өзгермейді}','lg');
      s+='<text x="480" y="510" text-anchor="middle" class="viz-small">арналар тәуелсіз өңделеді · оқытылатын салмақ саны нөл</text>';
    } else {
      const shifted=AV.map(row=>row.map((_,c)=>c+1<6?row[c+1]:0));
      const shiftedTrue=[[0,0,0,18,47,7],[1,3,0,14,44,5],[0,0,0,20,44,11],[0,0,0,30,34,11],[0,0,6,29,22,11],[0,0,28,25,6,1]];
      s+=matrix(AV,45,130,40,{fillFn:cellFill,stroke:'#B8CBB0',title:'бастапқы цифрдың картасы'});
      s+=matrix(shiftedTrue,505,130,40,{fillFn:cellFill,stroke:'#B8CBB0',title:'солға жылжыған цифрдың картасы'});
      s+='<rect x="'+(45+5*40)+'" y="130" width="40" height="40" fill="none" stroke="'+GREEN+'" stroke-width="3"/>';
      s+='<rect x="'+(505+4*40)+'" y="130" width="40" height="40" fill="none" stroke="'+GREEN+'" stroke-width="3"/>';
      s+=arrow(300,395,480,395,GREEN,true);
      s+='<text x="390" y="425" text-anchor="middle" class="viz-small">бүкіл карта бір ұяшыққа жылжыды</text>';
      s+=foMath(150,450,660,62,'\\max_{ij}A=\\max_{ij}A^{\\text{жылжу}}=47','lg');
    }
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  function renderReceptive(stage,step){
    const g=canvas(stage);
    let s='<text x="36" y="42" class="viz-title">Рецептивті өріс тереңдікпен бірге өседі</text>';
    // три сетки выровнены по общему верхнему краю topY; подписи снизу на общей линии
    const cell=34, topY=140;
    const inX=45, c1X=400, c2X=700;
    const inH=8*cell, c1H=6*cell, c2H=4*cell;
    const inHi=step===0?{r:0,c:0,h:3,w:3,fill:'#FFF7C9',stroke:YELLOW}:(step>=2?{r:0,c:0,h:5,w:5,fill:'#FFF7C9',stroke:YELLOW}:null);
    s+=matrix(X8,inX,topY,cell,{fillFn:shade,showNumbers:false,stroke:'#D7D3CB',highlight:inHi,title:'кіріс · 8×8'});
    const c1Hi=step===0?{r:0,c:0,h:1,w:1,fill:'#DFF2D1',stroke:GREEN}:(step>=1?{r:0,c:0,h:3,w:3,fill:'#DFF2D1',stroke:GREEN}:null);
    const map1=Array.from({length:6},()=>Array(6).fill(''));
    s+=matrix(map1,c1X,topY,cell,{fillFn:()=>'#F6F8F4',stroke:'#B8CBB0',showNumbers:false,highlight:c1Hi,title:'Conv 1 · 6×6'});
    const map2=Array.from({length:4},()=>Array(4).fill(''));
    const c2Hi=step>=1?{r:0,c:0,h:1,w:1,fill:'#DFF2D1',stroke:GREEN}:null;
    s+=matrix(map2,c2X,topY,cell,{fillFn:()=>'#F6F8F4',stroke:'#B8CBB0',showNumbers:false,highlight:c2Hi,title:'Conv 2 · 4×4'});
    // стрелки от Conv2-клетки к окну Conv1 и от Conv1-окна к окну входа — по верхней зоне
    s+=arrow(c1X-8,topY+18,inX+3*cell+8,topY+2*cell,YELLOW,false);
    s+=arrow(c2X-8,topY+18,c1X+3*cell+8,topY+1.5*cell,YELLOW,false);
    // подписи размеров рецептивного поля под каждой сеткой — появляются по мере шагов
    const labelY=topY+inH+30;
    if(step>=0) s+='<text x="'+(inX+inH/2)+'" y="'+labelY+'" text-anchor="middle" class="viz-small">'+(step>=2?'25 пиксельге қарайды':(step===0?'Conv 1-дің бір ұяшығының терезесі: 3×3':''))+'</text>';
    if(step>=1) s+='<text x="'+(c1X+c1H/2)+'" y="'+labelY+'" text-anchor="middle" class="viz-small">Conv 2-нің бір ұяшығының терезесі: 3×3</text>';
    if(step>=1) s+='<text x="'+(c2X+c2H/2)+'" y="'+labelY+'" text-anchor="middle" class="viz-small">Conv 2-нің таңдалған ұяшығы</text>';
    if(step===0) s+=foMath(230,470,500,60,'r_1=K_1=3','lg');
    if(step===1) s+=mtxt(480,505,'Conv 2 өз кірісінде тағы да $3\\times3$ көреді',{size:17,w:560});
    if(step===2) s+=foMath(180,470,600,60,'r_2=r_1+(K_2-1)=3+2=5','lg');
    if(step===3){
      // общая рекурсия: показываем всю цепочку r0=1 → r1=3 → r2=5 явными подписями
      s+=foMath(80,455,800,66,'K=3,\\ S=1:\\quad r_0=1\\;\\to\\;r_1=1+(3-1)=3\\;\\to\\;r_2=3+(3-1)=5','lg');
      s+='<text x="480" y="545" text-anchor="middle" class="viz-small">бастапқы суреттегі пиксель, Conv 1 және Conv 2 ұяшықтары</text>';
    }
    if(step===2) s+='<text x="480" y="540" text-anchor="middle" class="viz-small">екінші қабаттың бір ұяшығы жанама түрде кірістің 25 пикселін көреді</text>';
    g.innerHTML=texNumbers(s); renderMath(stage);
  }

  const renderers={pixels:renderPixels,classifier:renderClassifier,training:renderTraining,conv:renderConv,channels:renderChannels,pool:renderPool,receptive:renderReceptive};
  // Кнопки, счётчик и клавиши ведёт initStageScenes из article.js; здесь схема
  // перерисовывается, когда он переключает активный .step-panel.
  function setupStage(stage){
    const panels=Array.from(stage.querySelectorAll('.step-panel'));
    let shown=-1;
    const draw=()=>{
      const i=Math.max(0,panels.findIndex(p=>p.classList.contains('active')));
      if(i===shown) return;
      shown=i; renderers[stage.dataset.stage](stage,i);
    };
    new MutationObserver(draw).observe(stage.querySelector('.stage-notes'),{subtree:true,attributes:true,attributeFilter:['class']});
    draw();
  }

  renderMath(document);
  document.querySelectorAll('.step-stage').forEach(setupStage);
  document.getElementById('shift-range').addEventListener('input',renderShift);
  document.querySelectorAll('[data-shift]').forEach(b=>b.addEventListener('click',()=>{document.getElementById('shift-range').value=b.dataset.shift;renderShift();}));
  document.getElementById('scan-range').addEventListener('input',()=>{scanAll=false;renderScan();});
  document.getElementById('scan-fill').addEventListener('click',()=>{scanAll=!scanAll;renderScan();});
  document.getElementById('scan-reset').addEventListener('click',()=>{scanAll=false;document.getElementById('scan-range').value=0;renderScan();});
  ['kernel-range','padding-range','stride-range'].forEach(id=>document.getElementById(id).addEventListener('input',renderShape));
  renderShift();renderScan();renderShape();
})();
</script>
