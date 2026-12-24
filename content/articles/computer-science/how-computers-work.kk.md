Біз күн сайын компьютерді, смартфонды және ішінде чип жұмыс істейтін мыңдаған құрылғыны қолданамыз. Браузерді қалай ашуды, бағдарламаны қалай жазуды, файлды қалай сақтауды білеміз. Ал Enter пернесін басқанда іште не болады?

Бұл мақалада бүкіл тізбекті басынан аяғына дейін қараймыз: ЭЕМ-нен транзисторға дейін, Python-нан сым бойымен жүгіретін электрондарға дейін. Формуласыз және күрделі терминдерсіз.

Төменнен жоғары қарай жүреміз.

---

## 1-бөлім. Компьютер деген не

Ең қарапайым сұрақтан бастайық: компьютер деген не?

«Компьютер» сөзі бізге ағылшын тілінен келген. Қазақша оны «ЭЕМ» деп те атайды. Бұл бір құрылғының екі аты. Осы қысқартудың әр әрпін талдайық, сонда компьютердің не екені түсінікті болады.

<figure class="embedded-interactive" id="section-viz-evm">
  <div class="interactive-meta">Интерактив 1</div>
  <h3>Компьютер = ЭЕМ: әріп бойынша ашамыз</h3>
  <p class="interactive-desc">6 қадам: ЭЕМ (Электрондық Есептеуіш Машина) қысқартуын ашу, әр әріпті талдау</p>
  <div class="interactive-svg-wrap">
<svg id="viz-evm" viewBox="0 0 960 680" width="100%" role="img" aria-label="ЭЕМ деген не">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .big-letter { font-size: 56px; font-weight: 800; fill: #C29E08; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="ev-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text id="ev-title" x="36" y="48" class="title"></text>
  <text id="ev-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="ev-scene"></g>

  <text id="ev-counter" x="36" y="635" class="text"></text>

  <g id="ev-prevGroup">
    <rect id="ev-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="ev-nextGroup">
    <rect id="ev-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="ev-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-evm");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Екі атау, бір құрылғы",
          subtitle: "Ағылшынша «компьютер» мен қазақша «ЭЕМ» бір мағынаны білдіреді",
          scene: `
            <rect x="80" y="220" width="360" height="180" class="box-blue"/>
            <text x="260" y="280" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#3576C0">Компьютер</text>
            <text x="260" y="320" text-anchor="middle" class="small">ағылш. computer</text>
            <text x="260" y="345" text-anchor="middle" class="small">лат. computare</text>
            <text x="260" y="375" text-anchor="middle" class="text" font-style="italic">«санау, есептеу»</text>

            <text x="480" y="320" text-anchor="middle" font-size="48" font-weight="800" fill="#73B222">=</text>

            <rect x="520" y="220" width="360" height="180" class="box-yellow"/>
            <text x="700" y="280" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">ЭЕМ</text>
            <text x="700" y="320" text-anchor="middle" class="small">қазақша: үш сөзден</text>
            <text x="700" y="345" text-anchor="middle" class="small">тұратын қысқарту</text>
            <text x="700" y="375" text-anchor="middle" class="text" font-style="italic">қазір қандай екенін білеміз</text>

            <text x="480" y="475" text-anchor="middle" class="text">Бастапқыда есептеуші адамды компьютер деп атаған</text>
            <text x="480" y="500" text-anchor="middle" class="small">«computer» сөзі «есептейтін адам» дегенді білдіреді; XVIII ғасырда ондай жұмыс болған</text>
          `
        },
        {
          title: "2-қадам. Әріп бойынша ашу",
          subtitle: "ЭЕМ-нің әр әрпі құрылғының маңызды қасиетін білдіреді",
          scene: `
            <text x="120" y="230" class="big-letter">Э</text>
            <text x="180" y="195" class="text" font-size="22" font-weight="700">Электрондық</text>
            <text x="180" y="225" class="small">электрондар қозғалысымен істейді,</text>
            <text x="180" y="247" class="small">тісті доңғалақпен не бумен емес</text>

            <line x1="100" y1="265" x2="900" y2="265" stroke="#e0e0e0" stroke-width="1"/>

            <text x="120" y="345" class="big-letter">Е</text>
            <text x="180" y="310" class="text" font-size="22" font-weight="700">Есептеуіш</text>
            <text x="180" y="340" class="small">есептей алады: қарапайым</text>
            <text x="180" y="362" class="small">арифметикадан күрделі алгоритмге дейін</text>

            <line x1="100" y1="385" x2="900" y2="385" stroke="#e0e0e0" stroke-width="1"/>

            <text x="120" y="465" class="big-letter">М</text>
            <text x="180" y="430" class="text" font-size="22" font-weight="700">Машина</text>
            <text x="180" y="460" class="small">жұмысты адамның қатысуынсыз</text>
            <text x="180" y="482" class="small">өзі орындайтын құрылғы</text>

            <text x="480" y="565" text-anchor="middle" class="text">Енді әр сөзді жеке талдаймыз</text>
          `
        },
        {
          title: "3-қадам. Э: электрондық",
          subtitle: "Компьютер ішіндегі барлық операция электрондар қозғалысының арқасында орындалады",
          scene: `
            <text x="100" y="180" class="big-letter">Э</text>
            <text x="180" y="170" class="text" font-size="20" font-weight="700">Электрондық</text>

            <rect x="80" y="230" width="380" height="280" class="box-gray"/>
            <text x="270" y="265" text-anchor="middle" class="text" font-weight="700" fill="#5E5850">Электроникаға дейін</text>

            <rect x="120" y="290" width="300" height="50" fill="#ffffff" stroke="#5E5850" stroke-width="1" rx="6"/>
            <text x="270" y="320" text-anchor="middle" class="small">Абак: ағаш моншақтар</text>

            <rect x="120" y="350" width="300" height="50" fill="#ffffff" stroke="#5E5850" stroke-width="1" rx="6"/>
            <text x="270" y="380" text-anchor="middle" class="small">Арифмометр: тісті доңғалақтар</text>

            <rect x="120" y="410" width="300" height="50" fill="#ffffff" stroke="#5E5850" stroke-width="1" rx="6"/>
            <text x="270" y="440" text-anchor="middle" class="small">Бэббидж машинасы: бу мен металл</text>

            <text x="270" y="490" text-anchor="middle" class="small">баяу, шулы, жиі бұзылады</text>

            <rect x="500" y="230" width="380" height="280" class="box-yellow"/>
            <text x="690" y="265" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Электрондық есептеуіш машина</text>

            <rect x="540" y="290" width="300" height="50" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="690" y="320" text-anchor="middle" class="small">электрондар қозғалысы = ток</text>

            <rect x="540" y="350" width="300" height="50" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="690" y="380" text-anchor="middle" class="small">чип ішінде қозғалатын бөлшек жоқ</text>

            <rect x="540" y="410" width="300" height="50" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="690" y="440" text-anchor="middle" class="small">жарық жылдамдығы → млрд операция/сек</text>

            <text x="690" y="490" text-anchor="middle" class="small">жылдам, дыбыссыз, сенімді</text>

            <text x="480" y="580" text-anchor="middle" class="text">«Электрондық» = механикамен емес, электр тогымен есептейді</text>
          `
        },
        {
          title: "4-қадам. Е: есептеуіш",
          subtitle: "Компьютердің кез келген әрекеті сандармен есептеуге келіп тіреледі",
          scene: `
            <text x="100" y="180" class="big-letter">Е</text>
            <text x="180" y="170" class="text" font-size="20" font-weight="700">Есептеуіш</text>

            <text x="480" y="230" text-anchor="middle" class="text" font-weight="700">Компьютердегі барлық нәрсе сан түрінде сақталады</text>

            <rect x="60" y="270" width="280" height="220" class="box-green"/>
            <text x="200" y="305" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Сіз не көресіз</text>
            <text x="200" y="345" text-anchor="middle" class="small">мысықтың суреті</text>
            <text x="200" y="375" text-anchor="middle" class="small">тиктоктағы видео</text>
            <text x="200" y="405" text-anchor="middle" class="small">осы мақаланың мәтіні</text>
            <text x="200" y="435" text-anchor="middle" class="small">музыка</text>
            <text x="200" y="465" text-anchor="middle" class="small">ойын</text>

            <text x="480" y="385" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="620" y="270" width="280" height="220" class="box-yellow"/>
            <text x="760" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">CPU не есептейді</text>
            <text x="760" y="345" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="760" y="375" text-anchor="middle" class="mono">11010010 00010100</text>
            <text x="760" y="405" text-anchor="middle" class="mono">01010111 11000011</text>
            <text x="760" y="435" text-anchor="middle" class="mono">00101101 10010101</text>
            <text x="760" y="465" text-anchor="middle" class="mono">…</text>

            <text x="480" y="555" text-anchor="middle" class="small">«Суретті көрсету» = әр пиксельдің түсін есептеу</text>
            <text x="480" y="580" text-anchor="middle" class="small">«Музыканы ойнату» = әр сәттегі дыбыс қаттылығын есептеу</text>
          `
        },
        {
          title: "5-қадам. М: машина",
          subtitle: "Берілген бағдарлама бойынша жұмысты өз бетімен орындайтын құрылғы",
          scene: `
            <text x="100" y="180" class="big-letter">М</text>
            <text x="180" y="170" class="text" font-size="20" font-weight="700">Машина</text>

            <text x="480" y="230" text-anchor="middle" class="text" font-weight="700">Машина = берілген бағдарлама бойынша адамсыз жұмыс істейді</text>

            <rect x="60" y="280" width="260" height="220" class="box-blue"/>
            <text x="190" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Кір жуғыш машина</text>
            <text x="190" y="360" text-anchor="middle" class="small">бағдарлама:</text>
            <text x="190" y="385" text-anchor="middle" class="small">«мақта жуу 60°»</text>
            <text x="190" y="425" text-anchor="middle" class="small">→ қосып, кете бересіз</text>
            <text x="190" y="465" text-anchor="middle" class="small">не істеуді өзі біледі</text>

            <rect x="340" y="280" width="260" height="220" class="box-blue"/>
            <text x="470" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Кофемашина</text>
            <text x="470" y="360" text-anchor="middle" class="small">бағдарлама:</text>
            <text x="470" y="385" text-anchor="middle" class="small">«капучино»</text>
            <text x="470" y="425" text-anchor="middle" class="small">→ түймені бастың</text>
            <text x="470" y="465" text-anchor="middle" class="small">бәрін өзі істейді</text>

            <rect x="620" y="280" width="260" height="220" class="box-yellow"/>
            <text x="750" y="320" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Компьютер</text>
            <text x="750" y="360" text-anchor="middle" class="small">бағдарлама:</text>
            <text x="750" y="385" text-anchor="middle" class="small">кез келген (әмбебап!)</text>
            <text x="750" y="425" text-anchor="middle" class="small">→ скриптті қостың</text>
            <text x="750" y="465" text-anchor="middle" class="small">нұсқауларды өзі орындайды</text>

            <text x="480" y="555" text-anchor="middle" class="text">Басты айырмашылық: компьютерді кез келген іске қайта бағдарламалауға болады,</text>
            <text x="480" y="580" text-anchor="middle" class="small">ал кір жуғыш машина тек кір жуа алады</text>
          `
        },
        {
          title: "6-қадам. Бәрін біріктіреміз",
          subtitle: "ЭЕМ: берілген бағдарлама бойынша электр көмегімен есептейтін машина",
          scene: `
            <rect x="180" y="160" width="600" height="100" class="box-yellow"/>
            <text x="480" y="200" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#C29E08">ЭЕМ = Электрондық Есептеуіш Машина</text>
            <text x="480" y="232" text-anchor="middle" class="small">= computer</text>

            <rect x="60" y="290" width="280" height="180" class="box-blue"/>
            <text x="200" y="325" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Э: электрондық</text>
            <line x1="80" y1="340" x2="320" y2="340" stroke="#e0e0e0" stroke-width="1"/>
            <text x="200" y="375" text-anchor="middle" class="small">электр тогымен</text>
            <text x="200" y="397" text-anchor="middle" class="small">жұмыс істейді</text>
            <text x="200" y="435" text-anchor="middle" class="small">(оны кейін талдаймыз)</text>

            <rect x="340" y="290" width="280" height="180" class="box-yellow"/>
            <text x="480" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Е: есептеуіш</text>
            <line x1="360" y1="340" x2="600" y2="340" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="375" text-anchor="middle" class="small">барлық ісін екілік</text>
            <text x="480" y="397" text-anchor="middle" class="small">сандармен есептеуге</text>
            <text x="480" y="435" text-anchor="middle" class="small">келтіреді</text>

            <rect x="620" y="290" width="280" height="180" class="box-green"/>
            <text x="760" y="325" text-anchor="middle" class="text" font-weight="700" fill="#73B222">М: машина</text>
            <line x1="640" y1="340" x2="880" y2="340" stroke="#e0e0e0" stroke-width="1"/>
            <text x="760" y="375" text-anchor="middle" class="small">орындаушы</text>
            <text x="760" y="397" text-anchor="middle" class="small">бағдарламаны өзі жүргізеді</text>
            <text x="760" y="435" text-anchor="middle" class="small">бағдарламаны өзгертуге болады</text>

            <text x="480" y="550" text-anchor="middle" class="text">Енді орынды сұрақ: осының бәрін жұмыс істететін</text>
            <text x="480" y="575" text-anchor="middle" class="text">«электр тогы» деген не?</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("ev-title").textContent = step.title;
        $("ev-subtitle").textContent = step.subtitle;
        $("ev-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("ev-scene").innerHTML = step.scene;
        $("ev-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("ev-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("ev-nextBtn").addEventListener("click", nextStep);
      $("ev-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Сонымен, компьютер <strong>электрондық</strong> машина екен. Оның барлық операциясы электрондар қозғалысының арқасында орындалады. Ал электрондар қозғалысы дегеніміз электр тогы.

Демек, компьютерді түсіну үшін алдымен токты түсіну керек.

---

## 2-бөлім. Электр тогы қарапайым тілмен

Орыс тіліндегі «ток» сөзі «ағу» деген сөзден шыққан. Сым бойымен бірдеңе ағады. Ең қолайлы ұқсастық: құбырдағы су. Құбырмен су ағады, сыммен электрондар ағады. Ережелердің бәрі дерлік бірдей.

Бұл түсіндірме көбіне <a href="https://thecode.media/gumanitarniy-tok/">Максим Ильяховтың «Код» журналындағы мақаласына</a> негізделген. Тереңірек білгіңіз келсе, соны оқуға кеңес беремін.

<figure class="embedded-interactive" id="section-viz-current">
  <div class="interactive-meta">Интерактив 2</div>
  <h3>Электр тогы: гуманитарларға арналған түсіндірме</h3>
  <p class="interactive-desc">8 қадам: су ұқсастығы → электрон → қысымдар мен потенциалдар айырмасы → өткізгіш пен оқшаулағыш → тұрақты/айнымалы ток → қолданылуы → ЭЕМ-ге оралу</p>
  <div class="interactive-svg-wrap">
<svg id="viz-current" viewBox="0 0 960 680" width="100%" role="img" aria-label="Электр тогы деген не">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 13px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                              text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                        text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="cu-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="cu-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="cu-arrowRed" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text id="cu-title" x="36" y="48" class="title"></text>
  <text id="cu-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="cu-scene"></g>

  <text id="cu-counter" x="36" y="635" class="text"></text>

  <g id="cu-prevGroup">
    <rect id="cu-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="cu-nextGroup">
    <rect id="cu-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="cu-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-current");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Ток: бірдеңе ағады",
          subtitle: "«Ток» сөзі «ағу» дегеннен шыққан, сондықтан оны сумен салыстырайық",
          scene: `
            <text x="100" y="160" class="text" font-weight="700" font-size="18">Ұқсастық:</text>

            <rect x="80" y="200" width="380" height="300" class="box-blue"/>
            <text x="270" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Құбырдағы су</text>

            <rect x="120" y="280" width="60" height="180" fill="#F0FAF0" stroke="#3576C0" stroke-width="2" rx="6"/>
            <text x="150" y="270" text-anchor="middle" class="small">бак</text>

            <line x1="180" y1="365" x2="400" y2="365" stroke="#3576C0" stroke-width="20" stroke-linecap="round"/>
            <line x1="180" y1="365" x2="400" y2="365" stroke="#a8d4ff" stroke-width="14" stroke-linecap="round"/>

            <circle cx="220" cy="365" r="4" fill="#3576C0"/>
            <circle cx="260" cy="365" r="4" fill="#3576C0"/>
            <circle cx="300" cy="365" r="4" fill="#3576C0"/>
            <circle cx="340" cy="365" r="4" fill="#3576C0"/>
            <circle cx="380" cy="365" r="4" fill="#3576C0"/>

            <text x="270" y="490" text-anchor="middle" class="small">су молекулалары құбырмен ағады</text>

            <rect x="500" y="200" width="380" height="300" class="box-yellow"/>
            <text x="690" y="240" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Сымдағы ток</text>

            <rect x="540" y="280" width="60" height="180" fill="#FFFBEB" stroke="#C29E08" stroke-width="2" rx="6"/>
            <text x="570" y="270" text-anchor="middle" class="small">батарейка</text>

            <line x1="600" y1="365" x2="820" y2="365" stroke="#C29E08" stroke-width="20" stroke-linecap="round"/>
            <line x1="600" y1="365" x2="820" y2="365" stroke="#FFF6D1" stroke-width="14" stroke-linecap="round"/>

            <circle cx="640" cy="365" r="4" fill="#C29E08"/>
            <text x="640" y="356" text-anchor="middle" font-size="9" fill="#C29E08">e⁻</text>
            <circle cx="680" cy="365" r="4" fill="#C29E08"/>
            <text x="680" y="356" text-anchor="middle" font-size="9" fill="#C29E08">e⁻</text>
            <circle cx="720" cy="365" r="4" fill="#C29E08"/>
            <text x="720" y="356" text-anchor="middle" font-size="9" fill="#C29E08">e⁻</text>
            <circle cx="760" cy="365" r="4" fill="#C29E08"/>
            <text x="760" y="356" text-anchor="middle" font-size="9" fill="#C29E08">e⁻</text>
            <circle cx="800" cy="365" r="4" fill="#C29E08"/>
            <text x="800" y="356" text-anchor="middle" font-size="9" fill="#C29E08">e⁻</text>

            <text x="690" y="490" text-anchor="middle" class="small">электрондар (e⁻) сыммен ағады</text>

            <text x="480" y="565" text-anchor="middle" class="text">Электрондардың өткізгіш бойымен қозғалысы ток деп аталады</text>
          `
        },
        {
          title: "2-қадам. Электрон: заряды бар бөлшек",
          subtitle: "Электрон энергияның шағын үлесін тасымалдайды",
          scene: `
            <rect x="280" y="180" width="400" height="200" class="box-blue"/>
            <circle cx="480" cy="280" r="60" fill="#FFFBEB" stroke="#3576C0" stroke-width="2"/>
            <text x="480" y="285" text-anchor="middle" class="text" font-size="24" font-weight="800" fill="#3576C0">e⁻</text>
            <text x="480" y="365" text-anchor="middle" class="small">электрон</text>

            <text x="480" y="430" text-anchor="middle" class="text">Электрон: элементар бөлшек</text>
            <text x="480" y="455" text-anchor="middle" class="small">«элементар» дегені ең қарапайым: бөлікке бөлінбейді</text>

            <text x="480" y="510" text-anchor="middle" class="text">Ең аз теріс зарядты («−») тасымалдайды</text>
            <text x="480" y="535" text-anchor="middle" class="small">«Заряд» = бірдеңені айналдыра, қыздыра, жарқырата алатын энергия бөлігі</text>
          `
        },
        {
          title: "3-қадам. Су құйылған бак: қысымдар айырмасы",
          subtitle: "Су ағуы үшін айырма керек: бір жерде көп, бір жерде аз",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Су жоғарыдан төмен ағады: «көптен» «азға»</text>

            <rect x="160" y="200" width="120" height="100" fill="#a8d4ff" stroke="#3576C0" stroke-width="2"/>
            <text x="220" y="190" text-anchor="middle" class="small">A багы (толы)</text>
            <text x="220" y="255" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">жоғары</text>
            <text x="220" y="278" text-anchor="middle" class="small">деңгей</text>

            <line x1="280" y1="290" x2="540" y2="290" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="280" y1="290" x2="540" y2="290" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <line x1="540" y1="290" x2="540" y2="440" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="540" y1="290" x2="540" y2="440" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <rect x="480" y="440" width="120" height="80" fill="#cce5ff" stroke="#3576C0" stroke-width="2"/>
            <text x="540" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">төмен</text>
            <text x="540" y="540" text-anchor="middle" class="small">B багы (бос)</text>

            <line x1="350" y1="270" x2="450" y2="270" stroke="#3576C0" stroke-width="3" marker-end="url(#cu-arrowBlue)"/>
            <text x="400" y="255" text-anchor="middle" class="small" fill="#3576C0">су ағыны</text>

            <text x="700" y="290" class="text" font-weight="700">Деңгейлер айырмасы</text>
            <text x="700" y="315" class="text" font-weight="700">неғұрлым үлкен болса,</text>
            <text x="700" y="345" class="text" font-weight="700">ағын соғұрлым күшті</text>
            <text x="700" y="395" class="small">деңгейлер теңессе,</text>
            <text x="700" y="415" class="small">су ағуын тоқтатады</text>
          `
        },
        {
          title: "4-қадам. Электр: дәл сондай, тек электрондармен",
          subtitle: "Минус пен плюс электрондар әлеміндегі «толы» және «бос» бактарға ұқсайды",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Электрондар «−»-тен «+»-ке жүгіреді: онда олар артық, мұнда жетіспейді</text>

            <rect x="160" y="220" width="120" height="180" fill="#FFFBEB" stroke="#C29E08" stroke-width="2" rx="6"/>
            <text x="220" y="205" text-anchor="middle" class="small">«−» электрон артық</text>
            <text x="220" y="290" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">−</text>
            <text x="220" y="335" text-anchor="middle" class="mono">e⁻ e⁻ e⁻</text>
            <text x="220" y="355" text-anchor="middle" class="mono">e⁻ e⁻ e⁻</text>
            <text x="220" y="375" text-anchor="middle" class="mono">e⁻ e⁻ e⁻</text>

            <line x1="280" y1="310" x2="680" y2="310" stroke="#C29E08" stroke-width="14" stroke-linecap="round"/>
            <line x1="280" y1="310" x2="680" y2="310" stroke="#FFF6D1" stroke-width="10" stroke-linecap="round"/>

            <circle cx="340" cy="310" r="4" fill="#C29E08"/>
            <circle cx="400" cy="310" r="4" fill="#C29E08"/>
            <circle cx="460" cy="310" r="4" fill="#C29E08"/>
            <circle cx="520" cy="310" r="4" fill="#C29E08"/>
            <circle cx="580" cy="310" r="4" fill="#C29E08"/>
            <circle cx="640" cy="310" r="4" fill="#C29E08"/>

            <line x1="380" y1="285" x2="600" y2="285" stroke="#C29E08" stroke-width="3" marker-end="url(#cu-arrowGray)"/>
            <text x="490" y="275" text-anchor="middle" class="small" fill="#C29E08">электрондар қозғалысы = ТОК</text>

            <rect x="680" y="220" width="120" height="180" fill="#FFFBEB" stroke="#C29E08" stroke-width="2" rx="6"/>
            <text x="740" y="205" text-anchor="middle" class="small">«+» жетіспейді</text>
            <text x="740" y="290" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">+</text>
            <text x="740" y="335" text-anchor="middle" class="small">бос</text>

            <text x="480" y="475" text-anchor="middle" class="text">Электрондар деңгейлерінің айырмасы «кернеу» (V) деп аталады</text>
            <text x="480" y="500" text-anchor="middle" class="small">Кернеу неғұрлым жоғары болса, ток соғұрлым күшті (шлангідегі су қысымы сияқты)</text>
          `
        },
        {
          title: "5-қадам. Өткізгіш: электрондарға арналған құбыр",
          subtitle: "Кез келген материал электронды өткізбейді: ерекше құрылым керек",
          scene: `
            <rect x="60" y="170" width="400" height="280" class="box-green"/>
            <text x="260" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Өткізгіштер</text>
            <text x="260" y="232" text-anchor="middle" class="small">электрондар еркін қозғала алады</text>

            <rect x="100" y="260" width="320" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="260" y="285" text-anchor="middle" class="small">мыс (сымдарда)</text>

            <rect x="100" y="310" width="320" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="260" y="335" text-anchor="middle" class="small">алюминий, алтын, күміс</text>

            <rect x="100" y="360" width="320" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="260" y="385" text-anchor="middle" class="small">кремний (чиптерде, ерекше түрде)</text>

            <text x="260" y="425" text-anchor="middle" class="small">электрондар олармен оңай өтеді</text>

            <rect x="500" y="170" width="400" height="280" class="box-red"/>
            <text x="700" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Оқшаулағыштар</text>
            <text x="700" y="232" text-anchor="middle" class="small">электрондарға жол жоқ</text>

            <rect x="540" y="260" width="320" height="40" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="6"/>
            <text x="700" y="285" text-anchor="middle" class="small">резеңке (сым қаптамасы)</text>

            <rect x="540" y="310" width="320" height="40" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="6"/>
            <text x="700" y="335" text-anchor="middle" class="small">пластик, шыны</text>

            <rect x="540" y="360" width="320" height="40" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="6"/>
            <text x="700" y="385" text-anchor="middle" class="small">құрғақ ағаш, керамика</text>

            <text x="700" y="425" text-anchor="middle" class="small">олармен сымдарды оқшаулайды</text>

            <text x="480" y="510" text-anchor="middle" class="text">Сондықтан сым = ішінде металл + сыртында пластик</text>
            <text x="480" y="535" text-anchor="middle" class="small">металл ток өткізеді, пластик оны ұстап тұрады</text>
          `
        },
        {
          title: "6-қадам. Тұрақты және айнымалы ток",
          subtitle: "Электрондарды қозғаудың екі тәсілі: бір бағытта немесе ары-бері",
          scene: `
            <text x="240" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Тұрақты (DC)</text>
            <text x="720" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Айнымалы (AC)</text>

            <rect x="60" y="180" width="360" height="300" class="box-blue"/>

            <text x="80" y="215" class="small">үнемі бір бағытта:</text>
            <line x1="80" y1="260" x2="400" y2="260" stroke="#3576C0" stroke-width="3" marker-end="url(#cu-arrowBlue)"/>
            <text x="240" y="246" text-anchor="middle" class="small" fill="#3576C0">e⁻ → → → → →</text>

            <text x="80" y="305" class="text" font-weight="700">қайда кездеседі:</text>
            <text x="80" y="335" class="small">• батарейкалар</text>
            <text x="80" y="360" class="small">• телефон аккумуляторлары</text>
            <text x="80" y="385" class="small">• USB-кабельдер</text>
            <text x="80" y="410" class="small">• компьютер мен чип іші</text>

            <text x="240" y="455" text-anchor="middle" class="small">+ ────⊳────  −</text>

            <rect x="540" y="180" width="360" height="300" class="box-yellow"/>

            <text x="560" y="215" class="small">бағыты секундына 50 рет өзгереді:</text>
            <line x1="560" y1="260" x2="880" y2="260" stroke="#C29E08" stroke-width="3"/>
            <text x="720" y="246" text-anchor="middle" class="small" fill="#C29E08">e⁻ ⇄ ⇄ ⇄ ⇄ ⇄</text>

            <text x="560" y="305" class="text" font-weight="700">қайда кездеседі:</text>
            <text x="560" y="335" class="small">• үйдегі розеткалар</text>
            <text x="560" y="360" class="small">• электр желілері</text>
            <text x="560" y="385" class="small">• өнеркәсіп желілері</text>

            <text x="560" y="430" class="small">телефон зарядтағышында</text>
            <text x="560" y="450" class="small">AC → DC түрлендіргіші бар</text>

            <text x="480" y="525" text-anchor="middle" class="small">Айнымалы токты алысқа жеткізу оңай, сондықтан розеткада сол тұр</text>
          `
        },
        {
          title: "7-қадам. Ток не істей алады",
          subtitle: "Электрондар энергияны құрылғыларға береді, ал олар оны жұмысқа айналдырады",
          scene: `
            <rect x="60" y="160" width="200" height="170" class="box-blue"/>
            <text x="160" y="195" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">⚙</text>
            <text x="160" y="225" text-anchor="middle" class="text" font-weight="700">Моторлар</text>
            <text x="160" y="265" text-anchor="middle" class="small">магнит өрісін жасайды</text>
            <text x="160" y="285" text-anchor="middle" class="small">→ білікті айналдырады</text>
            <text x="160" y="315" text-anchor="middle" class="small">кір жуғыш, бұрғы, сорғы</text>

            <rect x="280" y="160" width="200" height="170" class="box-blue"/>
            <text x="380" y="200" text-anchor="middle" class="text" font-size="26" font-weight="700" fill="#C30B0A">🔥</text>
            <text x="380" y="225" text-anchor="middle" class="text" font-weight="700">Қыздырғыштар</text>
            <text x="380" y="265" text-anchor="middle" class="small">электрон атомды соғады</text>
            <text x="380" y="285" text-anchor="middle" class="small">→ атом тербеледі → жылу</text>
            <text x="380" y="315" text-anchor="middle" class="small">шәйнек, тостер, үтік</text>

            <rect x="500" y="160" width="200" height="170" class="box-blue"/>
            <text x="600" y="200" text-anchor="middle" class="text" font-size="26" font-weight="700" fill="#C29E08">💡</text>
            <text x="600" y="225" text-anchor="middle" class="text" font-weight="700">Жарықдиодтар</text>
            <text x="600" y="265" text-anchor="middle" class="small">кремнийде энергия</text>
            <text x="600" y="285" text-anchor="middle" class="small">→ фотондарға айналады</text>
            <text x="600" y="315" text-anchor="middle" class="small">шам, экран, индикатор</text>

            <rect x="720" y="160" width="200" height="170" class="box-yellow"/>
            <text x="820" y="200" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">⚡</text>
            <text x="820" y="225" text-anchor="middle" class="text" font-weight="700">Чиптер (CPU)</text>
            <text x="820" y="265" text-anchor="middle" class="small">ток микроскопиялық</text>
            <text x="820" y="285" text-anchor="middle" class="small">«есіктерді» ашып-жабады</text>
            <text x="820" y="315" text-anchor="middle" class="small">→ есептеу деген осы</text>

            <text x="480" y="420" text-anchor="middle" class="text">Бір ғана ток әртүрлі іс атқарады:</text>
            <text x="480" y="445" text-anchor="middle" class="text">бәрі оның қай құрылғыға түскеніне байланысты</text>

            <text x="480" y="510" text-anchor="middle" class="small">Компьютер токты сигнал ретінде қолданады: «1» (ток бар) немесе «0» (ток жоқ)</text>
          `
        },
        {
          title: "8-қадам. ЭЕМ-ге ораламыз",
          subtitle: "Компьютерді неге «электрондық» машина дейтіні енді түсінікті",
          scene: `
            <rect x="60" y="170" width="380" height="280" class="box-yellow"/>
            <text x="250" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Ішінде не болады</text>

            <rect x="100" y="230" width="300" height="60" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="250" y="255" text-anchor="middle" class="small">чиптегі миллиардтаған сыммен</text>
            <text x="250" y="278" text-anchor="middle" class="small">электрондар жүгіреді</text>

            <rect x="100" y="300" width="300" height="60" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="250" y="325" text-anchor="middle" class="small">сымда ток бар = «1»</text>
            <text x="250" y="348" text-anchor="middle" class="small">ток жоқ = «0»</text>

            <rect x="100" y="370" width="300" height="60" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="250" y="395" text-anchor="middle" class="small">осындай 1 мен 0-ден барлық</text>
            <text x="250" y="418" text-anchor="middle" class="small">бағдарлама мен дерек құралады</text>

            <rect x="480" y="170" width="420" height="280" class="box-green"/>
            <text x="690" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Бұл несімен қолайлы</text>

            <text x="500" y="245" class="small">• жарық жылдамдығы → млрд операция/сек</text>
            <text x="500" y="280" class="small">• қозғалатын бөлшектер жоқ</text>
            <text x="500" y="315" class="small">• чиптерді микроскопиялық етуге болады</text>
            <text x="500" y="350" class="small">• бір операцияға аз энергия</text>
            <text x="500" y="385" class="small">• сенімді: жылдап жұмыс істейді</text>
            <text x="500" y="420" class="small">• кез келген іске бағдарламаланады</text>

            <rect x="180" y="490" width="600" height="80" class="box-blue"/>
            <text x="480" y="520" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Компьютер = ЭЕМ</text>
            <text x="480" y="548" text-anchor="middle" class="small">электрондар қозғалысы арқылы есептейтін машина</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("cu-title").textContent = step.title;
        $("cu-subtitle").textContent = step.subtitle;
        $("cu-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("cu-scene").innerHTML = step.scene;
        $("cu-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("cu-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("cu-nextBtn").addEventListener("click", nextStep);
      $("cu-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Біз мынаны анықтадық: компьютер токпен қоректенеді, ток қозғалатын электрондардан тұрады, ал сымдағы бұл электрондарды өткізуге немесе ұстап қалуға болады.

Қалғанының бәрі осы екі әрекетке, «өткізу» мен «ұстап қалуға», негізделген.

---

## 3-бөлім. Транзистор: кішкентай ажыратқыш

Токты <strong>басқа токпен</strong> басқаратын құрылғы жасасақ ше? Шағын басқару сигналы электрондардың үлкен ағынына «есік» ашады немесе жабады. Мұндай құрылғы транзистор деп аталады.

Бүкіл заманауи электроника транзисторларға негізделген. Оларсыз компьютер де, телефон да, тіпті кәдімгі микротолқынды пеш те болмас еді. Транзистордың қалай құрылғанын көрейік.

<figure class="embedded-interactive" id="section-viz-tr1">
  <div class="interactive-meta">Интерактив 3</div>
  <h3>Транзистор: токтың кішкентай ажыратқышы</h3>
  <p class="interactive-desc">7 қадам: шүмек ұқсастығы → транзистордың үш аяқшасы (бастау/құйма/жаппа) → жабық күй → ашық күй → бит = 0 немесе 1 → транзистор өлшемінің тарихы → бір чипте 28 миллиард транзистор</p>
  <div class="interactive-svg-wrap">
<svg id="viz-tr1" viewBox="0 0 960 680" width="100%" role="img" aria-label="Транзистор деген не">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="tr1-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="tr1-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="tr1-arrowGreen" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#73B222"/>
    </marker>
  </defs>

  <text id="tr1-title" x="36" y="48" class="title"></text>
  <text id="tr1-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="tr1-scene"></g>

  <text id="tr1-counter" x="36" y="635" class="text"></text>

  <g id="tr1-prevGroup">
    <rect id="tr1-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="tr1-nextGroup">
    <rect id="tr1-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="tr1-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-tr1");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Су ұқсастығын еске түсірейік",
          subtitle: "Су ағынын басқару үшін шүмекті қолданамыз. Токқа да соған ұқсас нәрсе керек",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Шүмек ашық → су ағады   ·   шүмек жабық → су тұрады</text>

            <rect x="60" y="200" width="400" height="280" class="box-blue"/>
            <text x="260" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Шүмек жабық</text>

            <rect x="100" y="280" width="80" height="120" fill="#a8d4ff" stroke="#3576C0" stroke-width="2"/>
            <text x="140" y="270" text-anchor="middle" class="small">бак</text>

            <line x1="180" y1="340" x2="280" y2="340" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="180" y1="340" x2="280" y2="340" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <rect x="280" y="305" width="40" height="70" fill="#C30B0A" stroke="#5E5850" stroke-width="1.5" rx="4"/>
            <text x="300" y="295" text-anchor="middle" class="small" fill="#C30B0A">шүмек</text>

            <line x1="320" y1="340" x2="420" y2="340" stroke="#5E5850" stroke-width="3" stroke-dasharray="4 4"/>
            <text x="370" y="365" text-anchor="middle" class="small">құрғақ</text>

            <rect x="500" y="200" width="400" height="280" class="box-green"/>
            <text x="700" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Шүмек ашық</text>

            <rect x="540" y="280" width="80" height="120" fill="#a8d4ff" stroke="#3576C0" stroke-width="2"/>
            <text x="580" y="270" text-anchor="middle" class="small">бак</text>

            <line x1="620" y1="340" x2="860" y2="340" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="620" y1="340" x2="860" y2="340" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <rect x="720" y="305" width="40" height="70" fill="#73B222" stroke="#5E5850" stroke-width="1.5" rx="4"/>
            <text x="740" y="295" text-anchor="middle" class="small" fill="#73B222">шүмек</text>

            <text x="830" y="365" text-anchor="middle" class="small">→ → →</text>

            <text x="480" y="540" text-anchor="middle" class="text">Транзистор дәл сондай «шүмек» сияқты істейді, тек электр тогына арналған</text>
          `
        },
        {
          title: "2-қадам. Транзистордың үш аяқшасы бар",
          subtitle: "Екеуі өткізгіміз келетін токқа арналған, үшіншісі басқаруға арналған",
          scene: `
            <rect x="280" y="180" width="400" height="320" class="box-blue"/>
            <text x="480" y="220" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Транзистор (жеңілдетілген)</text>

            <rect x="380" y="260" width="200" height="180" fill="#F5F5F5" stroke="#3576C0" stroke-width="2" rx="8"/>

            <line x1="370" y1="300" x2="380" y2="300" stroke="#3576C0" stroke-width="3"/>
            <circle cx="365" cy="300" r="5" fill="#3576C0"/>
            <text x="350" y="305" text-anchor="end" class="text" font-weight="700" fill="#3576C0">Бастау</text>
            <text x="350" y="325" text-anchor="end" class="small">ток кіруі</text>

            <line x1="580" y1="400" x2="590" y2="400" stroke="#3576C0" stroke-width="3"/>
            <circle cx="595" cy="400" r="5" fill="#3576C0"/>
            <text x="610" y="405" class="text" font-weight="700" fill="#3576C0">Құйма</text>
            <text x="610" y="425" class="small">ток шығуы</text>

            <line x1="480" y1="260" x2="480" y2="250" stroke="#C29E08" stroke-width="3"/>
            <circle cx="480" cy="245" r="5" fill="#C29E08"/>
            <text x="480" y="235" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Жаппа</text>

            <text x="480" y="365" text-anchor="middle" class="small">«есік» осында</text>

            <text x="480" y="555" text-anchor="middle" class="text">Токты бастаудан құймаға өткізу-өткізбеуді жаппа шешеді</text>
          `
        },
        {
          title: "3-қадам. Жаппада ток жоқ → есік жабық",
          subtitle: "Жаппаға кернеу берілмесе, ток бастаудан құймаға өтпейді",
          scene: `
            <rect x="280" y="180" width="400" height="320" class="box-red"/>
            <text x="480" y="220" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Жаппа = 0 → транзистор жабық</text>

            <rect x="380" y="260" width="200" height="180" fill="#F5F5F5" stroke="#C30B0A" stroke-width="2" rx="8"/>

            <line x1="320" y1="300" x2="380" y2="300" stroke="#3576C0" stroke-width="3"/>
            <text x="305" y="305" text-anchor="end" class="small">Бастау (+)</text>
            <circle cx="335" cy="300" r="4" fill="#3576C0"/>
            <circle cx="355" cy="300" r="4" fill="#3576C0"/>

            <line x1="580" y1="400" x2="640" y2="400" stroke="#5E5850" stroke-width="3" stroke-dasharray="4 4"/>
            <text x="655" y="405" class="small" fill="#5E5850">Құйма: құрғақ</text>

            <line x1="480" y1="260" x2="480" y2="220" stroke="#5E5850" stroke-width="3" stroke-dasharray="4 4"/>
            <text x="480" y="205" text-anchor="middle" class="small" fill="#5E5850">Жаппа: 0 В</text>

            <line x1="420" y1="320" x2="540" y2="380" stroke="#C30B0A" stroke-width="3"/>
            <line x1="540" y1="320" x2="420" y2="380" stroke="#C30B0A" stroke-width="3"/>
            <text x="480" y="365" text-anchor="middle" class="small" fill="#C30B0A">⊗ жабық</text>

            <text x="480" y="555" text-anchor="middle" class="text">Электрондар өте алмайды: транзистор ішінде тосқауыл бар</text>
          `
        },
        {
          title: "4-қадам. Жаппаға ток берілді → есік ашылды",
          subtitle: "Жаппадағы шағын ток транзистор арқылы өтетін үлкен токқа жол ашады",
          scene: `
            <rect x="280" y="180" width="400" height="320" class="box-green"/>
            <text x="480" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Жаппа = 1 → транзистор ашық</text>

            <rect x="380" y="260" width="200" height="180" fill="#F0FAF0" stroke="#73B222" stroke-width="2" rx="8"/>

            <line x1="320" y1="300" x2="380" y2="300" stroke="#3576C0" stroke-width="3"/>
            <text x="305" y="305" text-anchor="end" class="small">Бастау (+)</text>

            <line x1="380" y1="300" x2="580" y2="400" stroke="#73B222" stroke-width="3" marker-end="url(#tr1-arrowGreen)"/>
            <circle cx="420" cy="320" r="4" fill="#73B222"/>
            <circle cx="460" cy="340" r="4" fill="#73B222"/>
            <circle cx="500" cy="360" r="4" fill="#73B222"/>
            <circle cx="540" cy="380" r="4" fill="#73B222"/>

            <line x1="580" y1="400" x2="640" y2="400" stroke="#3576C0" stroke-width="3"/>
            <text x="655" y="405" class="small">Құйма: ток бар!</text>

            <line x1="480" y1="260" x2="480" y2="220" stroke="#C29E08" stroke-width="3" marker-start="url(#tr1-arrowBlue)"/>
            <text x="480" y="205" text-anchor="middle" class="small" fill="#C29E08">Жаппа: +5 В</text>

            <text x="480" y="555" text-anchor="middle" class="text">Электрондар еркін өтеді: ток бастаудан құймаға ағады</text>
          `
        },
        {
          title: "5-қадам. Екі күй = бит = 0 немесе 1",
          subtitle: "Транзистор әрқашан екі күйдің бірінде: «шығыста ток бар» немесе «ток жоқ»",
          scene: `
            <rect x="60" y="170" width="400" height="300" class="box-red"/>
            <text x="260" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Күйі: жабық</text>

            <rect x="160" y="240" width="200" height="120" fill="#F5F5F5" stroke="#C30B0A" stroke-width="2" rx="8"/>
            <text x="260" y="310" text-anchor="middle" class="text" font-size="36" font-weight="800" fill="#C30B0A">⊗</text>

            <text x="260" y="400" text-anchor="middle" class="small">шығыста ток жоқ</text>
            <text x="260" y="435" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#C30B0A">0</text>

            <rect x="500" y="170" width="400" height="300" class="box-green"/>
            <text x="700" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Күйі: ашық</text>

            <rect x="600" y="240" width="200" height="120" fill="#F0FAF0" stroke="#73B222" stroke-width="2" rx="8"/>
            <line x1="640" y1="320" x2="760" y2="280" stroke="#73B222" stroke-width="3" marker-end="url(#tr1-arrowGreen)"/>
            <circle cx="670" cy="310" r="4" fill="#73B222"/>
            <circle cx="710" cy="300" r="4" fill="#73B222"/>

            <text x="700" y="400" text-anchor="middle" class="small">шығыста ток бар</text>
            <text x="700" y="435" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#73B222">1</text>

            <text x="480" y="540" text-anchor="middle" class="text">Бір транзистор ақпараттың бір битін сақтайды</text>
          `
        },
        {
          title: "6-қадам. Транзистор кішкентай әрі жылдам",
          subtitle: "Қазіргі транзистордың өлшемі бірнеше нанометр. Бұл шаштан 50 000 есе жіңішке",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Қазіргі чиптердегі транзистор өлшемі</text>

            <line x1="80" y1="280" x2="880" y2="280" stroke="#5E5850" stroke-width="1.5"/>

            <line x1="100" y1="270" x2="100" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="100" y="305" text-anchor="middle" class="small">1947</text>
            <text x="100" y="325" text-anchor="middle" class="small" fill="#5E5850">алғашқы</text>
            <text x="100" y="343" text-anchor="middle" class="small" fill="#5E5850">транзистор</text>
            <rect x="60" y="220" width="80" height="40" class="box-blue"/>
            <text x="100" y="247" text-anchor="middle" class="small">~1 см</text>

            <line x1="320" y1="270" x2="320" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="320" y="305" text-anchor="middle" class="small">1971</text>
            <text x="320" y="325" text-anchor="middle" class="small" fill="#5E5850">Intel 4004</text>
            <rect x="295" y="235" width="50" height="25" class="box-blue"/>
            <text x="320" y="252" text-anchor="middle" class="small">10 мкм</text>

            <line x1="540" y1="270" x2="540" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="540" y="305" text-anchor="middle" class="small">2000</text>
            <text x="540" y="325" text-anchor="middle" class="small" fill="#5E5850">Pentium 4</text>
            <rect x="525" y="240" width="30" height="20" class="box-blue"/>
            <text x="540" y="254" text-anchor="middle" class="small">180 нм</text>

            <line x1="760" y1="270" x2="760" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="760" y="305" text-anchor="middle" class="small">2024</text>
            <text x="760" y="325" text-anchor="middle" class="small" fill="#5E5850">Apple M4</text>
            <rect x="753" y="245" width="14" height="15" class="box-green"/>
            <text x="760" y="256" text-anchor="middle" class="small" font-size="10">3 нм</text>

            <rect x="180" y="400" width="600" height="120" class="box-yellow"/>
            <text x="480" y="437" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">3 нанометр деген қанша?</text>
            <text x="480" y="465" text-anchor="middle" class="small">шаш диаметрі = ~70 000 нм</text>
            <text x="480" y="487" text-anchor="middle" class="small">бір ДНҚ молекуласының өлшемі = ~2 нм</text>
            <text x="480" y="509" text-anchor="middle" class="small">қазіргі транзистордың өлшемі осы екеуінің арасында</text>
          `
        },
        {
          title: "7-қадам. Бір чипте миллиардтаған транзистор бар",
          subtitle: "Қазіргі CPU-дағы транзисторлар саны Жердегі адамдар санынан көп",
          scene: `
            <rect x="180" y="160" width="600" height="280" class="box-blue"/>
            <text x="200" y="190" class="small" fill="#3576C0">CPU чипі (үлкейтілген бөлігі)</text>

            <g>
              <rect x="220" y="210" width="540" height="220" fill="#F5F5F5" stroke="#3576C0" stroke-width="1" rx="6"/>
            </g>

            <g fill="#3576C0">
              <circle cx="250" cy="240" r="2"/><circle cx="270" cy="240" r="2"/><circle cx="290" cy="240" r="2"/>
              <circle cx="310" cy="240" r="2"/><circle cx="330" cy="240" r="2"/><circle cx="350" cy="240" r="2"/>
              <circle cx="370" cy="240" r="2"/><circle cx="390" cy="240" r="2"/><circle cx="410" cy="240" r="2"/>
              <circle cx="430" cy="240" r="2"/><circle cx="450" cy="240" r="2"/><circle cx="470" cy="240" r="2"/>
              <circle cx="490" cy="240" r="2"/><circle cx="510" cy="240" r="2"/><circle cx="530" cy="240" r="2"/>
              <circle cx="550" cy="240" r="2"/><circle cx="570" cy="240" r="2"/><circle cx="590" cy="240" r="2"/>
              <circle cx="610" cy="240" r="2"/><circle cx="630" cy="240" r="2"/><circle cx="650" cy="240" r="2"/>
              <circle cx="670" cy="240" r="2"/><circle cx="690" cy="240" r="2"/><circle cx="710" cy="240" r="2"/>
              <circle cx="730" cy="240" r="2"/>
            </g>
            <g fill="#3576C0">
              <circle cx="250" cy="270" r="2"/><circle cx="290" cy="270" r="2"/><circle cx="330" cy="270" r="2"/>
              <circle cx="370" cy="270" r="2"/><circle cx="410" cy="270" r="2"/><circle cx="450" cy="270" r="2"/>
              <circle cx="490" cy="270" r="2"/><circle cx="530" cy="270" r="2"/><circle cx="570" cy="270" r="2"/>
              <circle cx="610" cy="270" r="2"/><circle cx="650" cy="270" r="2"/><circle cx="690" cy="270" r="2"/>
              <circle cx="730" cy="270" r="2"/>
              <circle cx="270" cy="300" r="2"/><circle cx="310" cy="300" r="2"/><circle cx="350" cy="300" r="2"/>
              <circle cx="390" cy="300" r="2"/><circle cx="430" cy="300" r="2"/><circle cx="470" cy="300" r="2"/>
              <circle cx="510" cy="300" r="2"/><circle cx="550" cy="300" r="2"/><circle cx="590" cy="300" r="2"/>
              <circle cx="630" cy="300" r="2"/><circle cx="670" cy="300" r="2"/><circle cx="710" cy="300" r="2"/>
              <circle cx="250" cy="330" r="2"/><circle cx="290" cy="330" r="2"/><circle cx="330" cy="330" r="2"/>
              <circle cx="370" cy="330" r="2"/><circle cx="410" cy="330" r="2"/><circle cx="450" cy="330" r="2"/>
              <circle cx="490" cy="330" r="2"/><circle cx="530" cy="330" r="2"/><circle cx="570" cy="330" r="2"/>
              <circle cx="610" cy="330" r="2"/><circle cx="650" cy="330" r="2"/><circle cx="690" cy="330" r="2"/>
              <circle cx="730" cy="330" r="2"/>
              <circle cx="270" cy="360" r="2"/><circle cx="310" cy="360" r="2"/><circle cx="350" cy="360" r="2"/>
              <circle cx="390" cy="360" r="2"/><circle cx="430" cy="360" r="2"/><circle cx="470" cy="360" r="2"/>
              <circle cx="510" cy="360" r="2"/><circle cx="550" cy="360" r="2"/><circle cx="590" cy="360" r="2"/>
              <circle cx="630" cy="360" r="2"/><circle cx="670" cy="360" r="2"/><circle cx="710" cy="360" r="2"/>
              <circle cx="250" cy="390" r="2"/><circle cx="290" cy="390" r="2"/><circle cx="330" cy="390" r="2"/>
              <circle cx="370" cy="390" r="2"/><circle cx="410" cy="390" r="2"/><circle cx="450" cy="390" r="2"/>
              <circle cx="490" cy="390" r="2"/><circle cx="530" cy="390" r="2"/><circle cx="570" cy="390" r="2"/>
              <circle cx="610" cy="390" r="2"/><circle cx="650" cy="390" r="2"/><circle cx="690" cy="390" r="2"/>
              <circle cx="730" cy="390" r="2"/>
            </g>

            <text x="480" y="475" text-anchor="middle" class="text">әр нүкте: бір транзистор</text>

            <rect x="120" y="495" width="720" height="85" class="box-green"/>
            <text x="480" y="525" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Apple M4 = 28 миллиард транзистор</text>
            <text x="480" y="552" text-anchor="middle" class="small">көлемі тырнақтай чипте</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("tr1-title").textContent = step.title;
        $("tr1-subtitle").textContent = step.subtitle;
        $("tr1-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("tr1-scene").innerHTML = step.scene;
        $("tr1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("tr1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("tr1-nextBtn").addEventListener("click", nextStep);
      $("tr1-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Есте сақтаңыз: <strong>бір транзистор бір бит сақтайды</strong>. Ашық болса «1», жабық болса «0». Экранда көретініңіздің бәрі осы нөлдер мен бірлерден құралады.

Бір транзистор тек ашылып-жабыла алады. Логика алу үшін транзисторларды бір-біріне қосады.

---

## 4-бөлім. Логикалық вентильдер: транзисторлардан логикаға

Екі-үш транзисторды белгілі бір схемамен қоссақ, ең қарапайым шешім қабылдай алатын құрылғы шығады. Мысалы: «екі кіріс те бір болса ғана 1 бер». Немесе: «кіріске келгеннің керісінше мәнін бер».

Мұндай схемалар <strong>логикалық вентильдер</strong> деп аталады. Негізгісі үшеу ғана: NOT, AND және OR. Әлемдегі кез келген процессор, кез келген жад, кез келген цифрлық құрылғы түптеп келгенде осы үш вентильден құралады.

<figure class="embedded-interactive" id="section-viz-tr2">
  <div class="interactive-meta">Интерактив 4</div>
  <h3>Транзисторлардан логикалық вентильдерге</h3>
  <p class="interactive-desc">7 қадам: транзисторларды қосу идеясы → NOT → AND → OR → үш вентильден кез келген логика → жартылай сумматор мысалы (1+1=2) → жалпы көрініс</p>
  <div class="interactive-svg-wrap">
<svg id="viz-tr2" viewBox="0 0 960 680" width="100%" role="img" aria-label="Транзисторлардан жасалған логикалық вентильдер">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="tr2-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text id="tr2-title" x="36" y="48" class="title"></text>
  <text id="tr2-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="tr2-scene"></g>

  <text id="tr2-counter" x="36" y="635" class="text"></text>

  <g id="tr2-prevGroup">
    <rect id="tr2-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="tr2-nextGroup">
    <rect id="tr2-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="tr2-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-tr2");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Идея: транзисторларды біріктіру",
          subtitle: "Бір транзистор ажыратқыш болып істейді. Бірнешеуі қосылса, логика шығады",
          scene: `
            <rect x="60" y="200" width="380" height="240" class="box-blue"/>
            <text x="250" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Бір транзистор</text>

            <rect x="170" y="270" width="160" height="120" class="box-blue"/>
            <text x="250" y="335" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#3576C0">⊕</text>

            <text x="250" y="420" text-anchor="middle" class="small">тек «ашық/жабық»</text>

            <text x="480" y="320" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="520" y="200" width="380" height="240" class="box-green"/>
            <text x="710" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Бірнеше транзистор</text>

            <rect x="580" y="270" width="80" height="50" class="box-green"/>
            <text x="620" y="300" text-anchor="middle" class="small" fill="#73B222">⊕</text>
            <rect x="680" y="270" width="80" height="50" class="box-green"/>
            <text x="720" y="300" text-anchor="middle" class="small" fill="#73B222">⊕</text>
            <rect x="780" y="270" width="80" height="50" class="box-green"/>
            <text x="820" y="300" text-anchor="middle" class="small" fill="#73B222">⊕</text>
            <rect x="630" y="340" width="80" height="50" class="box-green"/>
            <text x="670" y="370" text-anchor="middle" class="small" fill="#73B222">⊕</text>
            <rect x="730" y="340" width="80" height="50" class="box-green"/>
            <text x="770" y="370" text-anchor="middle" class="small" fill="#73B222">⊕</text>

            <text x="710" y="420" text-anchor="middle" class="small">шешім қабылдай алады</text>

            <text x="480" y="510" text-anchor="middle" class="text">Мұндай қосылыстар логикалық вентильдер (gates) деп аталады</text>
            <text x="480" y="535" text-anchor="middle" class="small">Негізгі вентиль үшеу ғана: NOT, AND, OR</text>
          `
        },
        {
          title: "2-қадам. NOT мәнді керіге аударады",
          subtitle: "Кірісте 1 болса, шығыста 0. Және керісінше",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">NOT, яғни «инвертор»: ең қарапайым вентиль</text>

            <rect x="80" y="200" width="400" height="240" class="box-blue"/>
            <text x="280" y="240" text-anchor="middle" class="small" fill="#3576C0">схема</text>

            <line x1="120" y1="320" x2="180" y2="320" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="100" y="325" text-anchor="end" class="text" font-weight="700">A</text>

            <polygon points="200,280 200,360 280,320" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>
            <circle cx="290" cy="320" r="8" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>

            <line x1="298" y1="320" x2="400" y2="320" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="420" y="325" class="text" font-weight="700">A емес</text>

            <text x="240" y="400" text-anchor="middle" class="small">дөңгелек = инверсия</text>

            <rect x="520" y="200" width="380" height="240" class="box-yellow"/>
            <text x="710" y="235" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Ақиқат кестесі</text>

            <line x1="540" y1="250" x2="880" y2="250" stroke="#e0e0e0" stroke-width="1"/>
            <text x="600" y="275" class="text">A</text>
            <text x="800" y="275" text-anchor="middle" class="text">A емес</text>
            <line x1="540" y1="285" x2="880" y2="285" stroke="#e0e0e0" stroke-width="1"/>

            <text x="600" y="320" class="mono" font-size="18" fill="#C30B0A">0</text>
            <text x="800" y="320" text-anchor="middle" class="mono" font-size="18" fill="#73B222">1</text>

            <text x="600" y="365" class="mono" font-size="18" fill="#73B222">1</text>
            <text x="800" y="365" text-anchor="middle" class="mono" font-size="18" fill="#C30B0A">0</text>

            <text x="710" y="415" text-anchor="middle" class="small">әрқашан керіге аударады</text>

            <text x="480" y="540" text-anchor="middle" class="small">Бар болғаны 2 транзистордан жасалады</text>
          `
        },
        {
          title: "3-қадам. AND («ЖӘНЕ»): екі кіріс те 1 болуы керек",
          subtitle: "Тізбектей қосылған екі ажыратқыш сияқты: екеуі де басылса ғана шам жанады",
          scene: `
            <rect x="80" y="170" width="400" height="270" class="box-blue"/>
            <text x="280" y="200" text-anchor="middle" class="small" fill="#3576C0">AND схемасы</text>

            <line x1="100" y1="280" x2="180" y2="280" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="285" text-anchor="end" class="text" font-weight="700">A</text>

            <line x1="100" y1="350" x2="180" y2="350" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="355" text-anchor="end" class="text" font-weight="700">B</text>

            <path d="M 180,240 L 240,240 A 80 80 0 0 1 240,390 L 180,390 Z" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>
            <text x="240" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">AND</text>

            <line x1="320" y1="315" x2="400" y2="315" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="415" y="320" class="text" font-weight="700">Y</text>

            <rect x="520" y="170" width="380" height="270" class="box-yellow"/>
            <text x="710" y="200" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">A=1 ЖӘНЕ B=1 болса ғана Y = 1</text>

            <text x="570" y="240" class="text">A</text>
            <text x="640" y="240" class="text">B</text>
            <text x="800" y="240" text-anchor="middle" class="text">Y</text>
            <line x1="540" y1="250" x2="880" y2="250" stroke="#e0e0e0" stroke-width="1"/>

            <text x="570" y="280" class="mono" fill="#C30B0A">0</text>
            <text x="640" y="280" class="mono" fill="#C30B0A">0</text>
            <text x="800" y="280" text-anchor="middle" class="mono" fill="#C30B0A">0</text>

            <text x="570" y="310" class="mono" fill="#C30B0A">0</text>
            <text x="640" y="310" class="mono" fill="#73B222">1</text>
            <text x="800" y="310" text-anchor="middle" class="mono" fill="#C30B0A">0</text>

            <text x="570" y="340" class="mono" fill="#73B222">1</text>
            <text x="640" y="340" class="mono" fill="#C30B0A">0</text>
            <text x="800" y="340" text-anchor="middle" class="mono" fill="#C30B0A">0</text>

            <text x="570" y="370" class="mono" fill="#73B222">1</text>
            <text x="640" y="370" class="mono" fill="#73B222">1</text>
            <text x="800" y="370" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>

            <text x="710" y="415" text-anchor="middle" class="small">төрт жолдың біреуінде ғана бір</text>

            <text x="480" y="545" text-anchor="middle" class="small">Ұқсастық: «А кілті ЖӘНЕ B кілті бұралса, ашық»</text>
          `
        },
        {
          title: "4-қадам. OR («НЕМЕСЕ»): бір кіріс жеткілікті",
          subtitle: "Параллель қосылған екі ажыратқыш сияқты: ең болмаса біреуі басылса → шам жанады",
          scene: `
            <rect x="80" y="170" width="400" height="270" class="box-blue"/>
            <text x="280" y="200" text-anchor="middle" class="small" fill="#3576C0">OR схемасы</text>

            <line x1="100" y1="280" x2="200" y2="280" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="285" text-anchor="end" class="text" font-weight="700">A</text>

            <line x1="100" y1="350" x2="200" y2="350" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="355" text-anchor="end" class="text" font-weight="700">B</text>

            <path d="M 195,240 Q 240,315 195,390 Q 250,390 320,315 Q 250,240 195,240 Z" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>
            <text x="240" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">OR</text>

            <line x1="320" y1="315" x2="400" y2="315" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="415" y="320" class="text" font-weight="700">Y</text>

            <rect x="520" y="170" width="380" height="270" class="box-yellow"/>
            <text x="710" y="200" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">A=1 НЕМЕСЕ B=1 болса, Y = 1</text>

            <text x="570" y="240" class="text">A</text>
            <text x="640" y="240" class="text">B</text>
            <text x="800" y="240" text-anchor="middle" class="text">Y</text>
            <line x1="540" y1="250" x2="880" y2="250" stroke="#e0e0e0" stroke-width="1"/>

            <text x="570" y="280" class="mono" fill="#C30B0A">0</text>
            <text x="640" y="280" class="mono" fill="#C30B0A">0</text>
            <text x="800" y="280" text-anchor="middle" class="mono" fill="#C30B0A">0</text>

            <text x="570" y="310" class="mono" fill="#C30B0A">0</text>
            <text x="640" y="310" class="mono" fill="#73B222">1</text>
            <text x="800" y="310" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>

            <text x="570" y="340" class="mono" fill="#73B222">1</text>
            <text x="640" y="340" class="mono" fill="#C30B0A">0</text>
            <text x="800" y="340" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>

            <text x="570" y="370" class="mono" fill="#73B222">1</text>
            <text x="640" y="370" class="mono" fill="#73B222">1</text>
            <text x="800" y="370" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>

            <text x="710" y="415" text-anchor="middle" class="small">екі кіріс те нөл болса ғана нөл</text>

            <text x="480" y="545" text-anchor="middle" class="small">Ұқсастық: «есік жанындағы НЕМЕСЕ төсек жанындағы ажыратқыш басылса, жарық жанады»</text>
          `
        },
        {
          title: "5-қадам. Үш вентильден кез келген логика құралады",
          subtitle: "Кез келген цифрлық схеманы құруға NOT, AND, OR жеткілікті",
          scene: `
            <rect x="60" y="170" width="280" height="100" class="box-blue"/>
            <text x="200" y="210" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">NOT</text>
            <text x="200" y="240" text-anchor="middle" class="small">2 транзистор</text>

            <rect x="340" y="170" width="280" height="100" class="box-blue"/>
            <text x="480" y="210" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">AND</text>
            <text x="480" y="240" text-anchor="middle" class="small">6 транзистор</text>

            <rect x="620" y="170" width="280" height="100" class="box-blue"/>
            <text x="760" y="210" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">OR</text>
            <text x="760" y="240" text-anchor="middle" class="small">6 транзистор</text>

            <line x1="480" y1="285" x2="480" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#tr2-arrowGray)"/>
            <text x="495" y="307" class="small">біріктіреміз</text>

            <rect x="120" y="335" width="720" height="200" class="box-yellow"/>
            <text x="480" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Кез келген нәрсені құрауға болады</text>

            <text x="150" y="410" class="small">• XOR (шығаратын НЕМЕСЕ) = (A OR B) AND NOT(A AND B)</text>
            <text x="150" y="438" class="small">• сумматор: екі битті қосады</text>
            <text x="150" y="466" class="small">• триггер: 1 битті есте сақтайды (жад ұяшығы деген осы!)</text>
            <text x="150" y="494" class="small">• мультиплексор, дешифратор, санауыш…</text>
            <text x="150" y="520" class="small">• соңында бүкіл процессор</text>
          `
        },
        {
          title: "6-қадам. Мысал: екі битті қосамыз",
          subtitle: "Жартылай сумматор (half-adder) XOR мен AND-тен тұрады. A + B қосады",
          scene: `
            <rect x="80" y="170" width="800" height="260" class="box-blue"/>
            <text x="100" y="200" class="small" fill="#3576C0">жартылай сумматор схемасы</text>

            <line x1="120" y1="260" x2="280" y2="260" stroke="#3576C0" stroke-width="3"/>
            <text x="110" y="265" text-anchor="end" class="text" font-weight="700">A</text>

            <line x1="120" y1="340" x2="280" y2="340" stroke="#3576C0" stroke-width="3"/>
            <text x="110" y="345" text-anchor="end" class="text" font-weight="700">B</text>

            <line x1="200" y1="260" x2="200" y2="380" stroke="#3576C0" stroke-width="2"/>
            <line x1="240" y1="340" x2="240" y2="380" stroke="#3576C0" stroke-width="2"/>

            <rect x="280" y="220" width="140" height="80" class="box-yellow"/>
            <text x="350" y="255" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">XOR</text>
            <text x="350" y="285" text-anchor="middle" class="small">«дәл біреуі»</text>

            <rect x="280" y="360" width="140" height="80" class="box-yellow"/>
            <text x="350" y="395" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">AND</text>
            <text x="350" y="425" text-anchor="middle" class="small">«екеуі де»</text>

            <line x1="420" y1="260" x2="600" y2="260" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="640" y="265" class="text" font-weight="700" fill="#73B222">Қосынды</text>
            <text x="640" y="287" class="small">кіші бит</text>

            <line x1="420" y1="400" x2="600" y2="400" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="640" y="405" class="text" font-weight="700" fill="#73B222">Тасымал</text>
            <text x="640" y="427" class="small">үлкен бит</text>

            <text x="480" y="480" text-anchor="middle" class="text">A=1, B=1  →  XOR 0 береді, AND 1 береді  →  нәтиже «10» (бұл екілік 2!)</text>
            <text x="480" y="510" text-anchor="middle" class="text">1 + 1 = 2: вентильдер арқылы өткен токпен ғана есептелді</text>
          `
        },
        {
          title: "7-қадам. Біз не құрадық",
          subtitle: "Транзисторлар → вентильдер → сумматор: CPU арифметикасы осыдан басталады",
          scene: `
            <rect x="60" y="180" width="200" height="80" class="box-blue"/>
            <text x="160" y="220" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Транзистор</text>
            <text x="160" y="245" text-anchor="middle" class="small">жай ажыратқыш</text>

            <text x="280" y="225" text-anchor="middle" font-size="20" fill="#5E5850">→</text>

            <rect x="300" y="180" width="200" height="80" class="box-yellow"/>
            <text x="400" y="220" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Вентиль</text>
            <text x="400" y="245" text-anchor="middle" class="small">NOT · AND · OR · XOR</text>

            <text x="520" y="225" text-anchor="middle" font-size="20" fill="#5E5850">→</text>

            <rect x="540" y="180" width="200" height="80" class="box-yellow"/>
            <text x="640" y="220" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Сумматор</text>
            <text x="640" y="245" text-anchor="middle" class="small">сандарды қосады</text>

            <text x="760" y="225" text-anchor="middle" font-size="20" fill="#5E5850">→</text>

            <rect x="780" y="180" width="140" height="80" class="box-green"/>
            <text x="850" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="850" y="245" text-anchor="middle" class="small">бүкіл арифметика</text>

            <rect x="180" y="320" width="600" height="200" class="box-green"/>
            <text x="480" y="358" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Қосу кезінде не болады</text>
            <text x="480" y="392" text-anchor="middle" class="small">Python-да екі санды қосқанда (a + b),</text>
            <text x="480" y="414" text-anchor="middle" class="small">CPU ішінде миллиондаған транзистор ашылып-жабылады,</text>
            <text x="480" y="436" text-anchor="middle" class="small">олар токты өткізеді немесе тоқтатады.</text>
            <text x="480" y="470" text-anchor="middle" class="text" font-weight="700">Нәтиже осылай шығады</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("tr2-title").textContent = step.title;
        $("tr2-subtitle").textContent = step.subtitle;
        $("tr2-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("tr2-scene").innerHTML = step.scene;
        $("tr2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("tr2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("tr2-nextBtn").addEventListener("click", nextStep);
      $("tr2-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Python-да <code>a + b</code> деп жазғанда, процессорда миллиондаған транзистор ашылып-жабылады да, шығыста қосу нәтижесі пайда болады. Бұл факт кезінде мені таңғалдырған еді.

Бірақ тоқтай тұрыңыз. Транзисторлар нөлдер мен бірлермен жұмыс істейді, ал мен 305 санын сақтағым, «сәлем» сөзін жазғым және мысықтың суретін көрсеткім келеді. Мұнда нөлдер мен бірлер қайда? Шамдардан нақты деректер қалай шығады?

---

## 5-бөлім. Ток қалай санға айналады

Компьютер сақтай алатын ең кіші нәрсе: «ток бар» немесе «ток жоқ». Бір транзистор есік үстіндегі шамға ұқсайды: жанса «иә», жанбаса «жоқ». Бірақ біз миллионды сақтағымыз келеді. Алты жүз қырық екіні. Минус он сегізді. Мұны қалай істейміз?

Қатар қойылған бірнеше шам бірігіп кез келген санды белгілей алады. Біз «305» санын үш цифрмен жазамыз, ал компьютер кез келген санды бірнеше битпен жазады.

<figure class="embedded-interactive" id="section-viz-bin">
  <div class="interactive-meta">Интерактив 5</div>
  <h3>Шамдардан сандарға: екілік жүйе деген не</h3>
  <p class="interactive-desc">7 қадам: бір шам = бит → 2 сан → 2 шам = 4 сан → екінің дәрежелері кестесі → шамдардан санды қалай оқу керек → ондық жүйемен салыстыру → негізгі ой</p>
  <div class="interactive-svg-wrap">
<svg id="viz-bin" viewBox="0 0 960 680" width="100%" role="img" aria-label="Шамдармен түсіндірілген екілік жүйе">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 16px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="bin-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>

    <symbol id="bulb-on" viewBox="0 0 100 130">
      <g stroke="#C29E08" stroke-width="2" stroke-linecap="round">
        <line x1="50" y1="5" x2="50" y2="20"/>
        <line x1="20" y1="25" x2="30" y2="35"/>
        <line x1="80" y1="25" x2="70" y2="35"/>
        <line x1="10" y1="55" x2="22" y2="55"/>
        <line x1="90" y1="55" x2="78" y2="55"/>
        <line x1="20" y1="85" x2="30" y2="75"/>
        <line x1="80" y1="85" x2="70" y2="75"/>
      </g>
      <path d="M 50 25 Q 25 25 25 55 Q 25 80 40 95 L 60 95 Q 75 80 75 55 Q 75 25 50 25 Z" fill="#FFD93D" stroke="#C29E08" stroke-width="2"/>
      <rect x="38" y="95" width="24" height="6" fill="#1a3a5c"/>
      <rect x="40" y="103" width="20" height="4" fill="#1a3a5c"/>
      <rect x="42" y="110" width="16" height="4" fill="#1a3a5c"/>
      <polygon points="46,116 54,116 50,123" fill="#1a3a5c"/>
    </symbol>

    <symbol id="bulb-off" viewBox="0 0 100 130">
      <g stroke="#ffffff" stroke-width="2" stroke-linecap="round">
        <line x1="50" y1="5" x2="50" y2="20"/>
        <line x1="20" y1="25" x2="30" y2="35"/>
        <line x1="80" y1="25" x2="70" y2="35"/>
        <line x1="10" y1="55" x2="22" y2="55"/>
        <line x1="90" y1="55" x2="78" y2="55"/>
        <line x1="20" y1="85" x2="30" y2="75"/>
        <line x1="80" y1="85" x2="70" y2="75"/>
      </g>
      <path d="M 50 25 Q 25 25 25 55 Q 25 80 40 95 L 60 95 Q 75 80 75 55 Q 75 25 50 25 Z" fill="none" stroke="#5E5850" stroke-width="2.5"/>
      <rect x="38" y="95" width="24" height="6" fill="#1a3a5c"/>
      <rect x="40" y="103" width="20" height="4" fill="#1a3a5c"/>
      <rect x="42" y="110" width="16" height="4" fill="#1a3a5c"/>
      <polygon points="46,116 54,116 50,123" fill="#1a3a5c"/>
    </symbol>
  </defs>

  <text id="bin-title" x="36" y="48" class="title"></text>
  <text id="bin-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="bin-scene"></g>

  <text id="bin-counter" x="36" y="635" class="text"></text>

  <g id="bin-prevGroup">
    <rect id="bin-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="bin-nextGroup">
    <rect id="bin-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="bin-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-bin");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Транзистор «шам» сияқты",
          subtitle: "Әр транзистор әрқашан екі күйдің бірінде: ток бар немесе ток жоқ",
          scene: `
            <rect x="60" y="170" width="400" height="340" class="box-red"/>
            <text x="260" y="210" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Ток жоқ</text>

            <use href="#bulb-off" x="180" y="250" width="160" height="208"/>

            <rect x="160" y="475" width="200" height="25" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="4"/>
            <text x="260" y="493" text-anchor="middle" class="mono" font-weight="700" fill="#C30B0A">0</text>

            <rect x="500" y="170" width="400" height="340" class="box-green"/>
            <text x="700" y="210" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Ток бар</text>

            <use href="#bulb-on" x="620" y="250" width="160" height="208"/>

            <rect x="600" y="475" width="200" height="25" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="700" y="493" text-anchor="middle" class="mono" font-weight="700" fill="#73B222">1</text>

            <text x="480" y="555" text-anchor="middle" class="text">Бит деген осы: мүмкін екі күйдің бірі</text>
          `
        },
        {
          title: "2-қадам. Бір шаммен 2 санды ғана жазуға болады",
          subtitle: "Бұл аз, көбірек керек",
          scene: `
            <rect x="180" y="180" width="600" height="280" class="box-blue"/>
            <text x="480" y="215" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">1 шам = 1 бит = 2 нұсқа</text>

            <use href="#bulb-off" x="290" y="250" width="120" height="156"/>
            <text x="350" y="430" text-anchor="middle" class="mono" font-weight="700" fill="#C30B0A">0</text>

            <text x="480" y="345" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">немесе</text>

            <use href="#bulb-on" x="550" y="250" width="120" height="156"/>
            <text x="610" y="430" text-anchor="middle" class="mono" font-weight="700" fill="#73B222">1</text>

            <text x="480" y="510" text-anchor="middle" class="text">Екі сан ғана: 0 және 1</text>
            <text x="480" y="540" text-anchor="middle" class="small">Ал 2-ні қалай жазамыз? 3-ті? 100-ді? 1 000 000-ды? Көбірек шам керек</text>
          `
        },
        {
          title: "3-қадам. Екі шам: енді 4 сан",
          subtitle: "Әр комбинация жеке санды білдіреді",
          scene: `
            <rect x="60" y="170" width="840" height="320" class="box-blue"/>
            <text x="480" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2 шам = 2 бит = 4 нұсқа</text>

            <g transform="translate(80, 230)">
              <use href="#bulb-off" x="0" y="0" width="80" height="104"/>
              <use href="#bulb-off" x="80" y="0" width="80" height="104"/>
              <text x="80" y="135" text-anchor="middle" class="mono">0 0</text>
              <text x="80" y="170" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">0</text>
            </g>

            <g transform="translate(290, 230)">
              <use href="#bulb-off" x="0" y="0" width="80" height="104"/>
              <use href="#bulb-on" x="80" y="0" width="80" height="104"/>
              <text x="80" y="135" text-anchor="middle" class="mono">0 1</text>
              <text x="80" y="170" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">1</text>
            </g>

            <g transform="translate(500, 230)">
              <use href="#bulb-on" x="0" y="0" width="80" height="104"/>
              <use href="#bulb-off" x="80" y="0" width="80" height="104"/>
              <text x="80" y="135" text-anchor="middle" class="mono">1 0</text>
              <text x="80" y="170" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2</text>
            </g>

            <g transform="translate(710, 230)">
              <use href="#bulb-on" x="0" y="0" width="80" height="104"/>
              <use href="#bulb-on" x="80" y="0" width="80" height="104"/>
              <text x="80" y="135" text-anchor="middle" class="mono">1 1</text>
              <text x="80" y="170" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">3</text>
            </g>

            <text x="480" y="540" text-anchor="middle" class="text">Әр шам нұсқалар санын екі есе арттырады</text>
            <text x="480" y="565" text-anchor="middle" class="small">2 → 4 → 8 → 16 → 32 → …</text>
          `
        },
        {
          title: "4-қадам. 3 шам = 8 сан, 4 шам = 16, әрі қарай солай",
          subtitle: "Қосылған әр шам санды екі еселейді: екінің дәрежелері шығады",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">N шаммен қанша сан жазуға болады</text>

            <rect x="100" y="190" width="180" height="80" class="box-blue"/>
            <text x="190" y="218" text-anchor="middle" class="small">1 шам</text>
            <text x="190" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2¹ = 2 сан</text>

            <rect x="300" y="190" width="180" height="80" class="box-blue"/>
            <text x="390" y="218" text-anchor="middle" class="small">2 шам</text>
            <text x="390" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2² = 4 сан</text>

            <rect x="500" y="190" width="180" height="80" class="box-blue"/>
            <text x="590" y="218" text-anchor="middle" class="small">3 шам</text>
            <text x="590" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2³ = 8 сан</text>

            <rect x="700" y="190" width="180" height="80" class="box-blue"/>
            <text x="790" y="218" text-anchor="middle" class="small">4 шам</text>
            <text x="790" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2⁴ = 16 сан</text>

            <rect x="100" y="300" width="180" height="80" class="box-yellow"/>
            <text x="190" y="328" text-anchor="middle" class="small">8 шам</text>
            <text x="190" y="362" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">2⁸ = 256</text>

            <rect x="300" y="300" width="180" height="80" class="box-yellow"/>
            <text x="390" y="328" text-anchor="middle" class="small">16 шам</text>
            <text x="390" y="362" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">2¹⁶ = 65 536</text>

            <rect x="500" y="300" width="180" height="80" class="box-green"/>
            <text x="590" y="328" text-anchor="middle" class="small">32 шам</text>
            <text x="590" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">~4 млрд</text>

            <rect x="700" y="300" width="180" height="80" class="box-green"/>
            <text x="790" y="328" text-anchor="middle" class="small">64 шам</text>
            <text x="790" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">~10¹⁹</text>

            <rect x="180" y="420" width="600" height="120" class="box-yellow"/>
            <text x="480" y="455" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">8 биттің арнайы аты бар: байт</text>
            <text x="480" y="485" text-anchor="middle" class="small">1 байт = 8 бит = 0-ден 255-ке дейінгі сан</text>
            <text x="480" y="510" text-anchor="middle" class="small">бұл бір әріпке немесе түстің бір реңкіне жетеді</text>
          `
        },
        {
          title: "5-қадам. Шамдардан санды қалай оқу керек",
          subtitle: "Әр орын екінің дәрежесіне тең. Жанып тұрғандарын қосамыз",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Мысал: 8 шам 53 санын көрсетіп тұр</text>

            <g transform="translate(120, 195)">
              <use href="#bulb-off" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#C30B0A">0</text>
              <text x="40" y="155" text-anchor="middle" class="small">128</text>
            </g>
            <g transform="translate(220, 195)">
              <use href="#bulb-off" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#C30B0A">0</text>
              <text x="40" y="155" text-anchor="middle" class="small">64</text>
            </g>
            <g transform="translate(320, 195)">
              <use href="#bulb-on" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>
              <text x="40" y="155" text-anchor="middle" class="small" fill="#C29E08" font-weight="700">32</text>
            </g>
            <g transform="translate(420, 195)">
              <use href="#bulb-on" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>
              <text x="40" y="155" text-anchor="middle" class="small" fill="#C29E08" font-weight="700">16</text>
            </g>
            <g transform="translate(520, 195)">
              <use href="#bulb-off" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#C30B0A">0</text>
              <text x="40" y="155" text-anchor="middle" class="small">8</text>
            </g>
            <g transform="translate(620, 195)">
              <use href="#bulb-on" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>
              <text x="40" y="155" text-anchor="middle" class="small" fill="#C29E08" font-weight="700">4</text>
            </g>
            <g transform="translate(720, 195)">
              <use href="#bulb-off" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#C30B0A">0</text>
              <text x="40" y="155" text-anchor="middle" class="small">2</text>
            </g>
            <g transform="translate(820, 195)">
              <use href="#bulb-on" x="0" y="0" width="80" height="104"/>
              <text x="40" y="125" text-anchor="middle" class="mono" fill="#73B222" font-weight="700">1</text>
              <text x="40" y="155" text-anchor="middle" class="small" fill="#C29E08" font-weight="700">1</text>
            </g>

            <line x1="100" y1="395" x2="880" y2="395" stroke="#e0e0e0" stroke-width="1"/>

            <text x="480" y="430" text-anchor="middle" class="text">тек шам жанып тұрған орындарды қосамыз:</text>
            <text x="480" y="465" text-anchor="middle" class="mono" font-size="20" fill="#C29E08" font-weight="700">32 + 16 + 4 + 1 = 53</text>

            <rect x="280" y="490" width="400" height="60" class="box-green"/>
            <text x="480" y="528" text-anchor="middle" class="text" font-weight="700" fill="#73B222">00110101₂ = 53₁₀</text>
          `
        },
        {
          title: "6-қадам. Ондық жүйеде біз дәл осыны күн сайын істейміз",
          subtitle: "Үйреншікті жүйеде орындар онның дәрежелеріне, компьютерде екінің дәрежелеріне тең",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Үйреншікті ондық жүйедегі 305 саны</text>

            <rect x="200" y="200" width="180" height="100" class="box-yellow"/>
            <text x="290" y="235" text-anchor="middle" class="text">жүздіктер</text>
            <text x="290" y="270" text-anchor="middle" class="mono" font-size="32" font-weight="800" fill="#C29E08">3</text>
            <text x="290" y="293" text-anchor="middle" class="small">× 100</text>

            <rect x="390" y="200" width="180" height="100" class="box-yellow"/>
            <text x="480" y="235" text-anchor="middle" class="text">ондықтар</text>
            <text x="480" y="270" text-anchor="middle" class="mono" font-size="32" font-weight="800" fill="#C29E08">0</text>
            <text x="480" y="293" text-anchor="middle" class="small">× 10</text>

            <rect x="580" y="200" width="180" height="100" class="box-yellow"/>
            <text x="670" y="235" text-anchor="middle" class="text">бірліктер</text>
            <text x="670" y="270" text-anchor="middle" class="mono" font-size="32" font-weight="800" fill="#C29E08">5</text>
            <text x="670" y="293" text-anchor="middle" class="small">× 1</text>

            <text x="480" y="345" text-anchor="middle" class="mono" font-size="18" fill="#C29E08">300 + 0 + 5 = 305</text>

            <text x="480" y="410" text-anchor="middle" class="text">Шамда 2 күй бар, ал бізде 10 саусақ бар,</text>
            <text x="480" y="435" text-anchor="middle" class="text">сондықтан компьютер екілеп, ал адамдар ондап санайды</text>

            <text x="480" y="495" text-anchor="middle" class="small">ондық: 10⁰=1, 10¹=10, 10²=100, 10³=1000…</text>
            <text x="480" y="520" text-anchor="middle" class="small">екілік:  2⁰=1, 2¹=2,  2²=4,  2³=8,  2⁴=16…</text>
          `
        },
        {
          title: "7-қадам. Кез келген санды шамдармен жазуға болады",
          subtitle: "Компьютер кез келген санды осылай сақтайды, жібереді және есептейді",
          scene: `
            <rect x="80" y="170" width="800" height="120" class="box-yellow"/>
            <text x="100" y="200" class="small" fill="#C29E08">мысалдар: байт = 8 бит</text>

            <text x="100" y="235" class="mono">7</text>
            <text x="180" y="235" class="mono" fill="#C29E08">= 00000111₂</text>
            <text x="350" y="235" class="small" fill="#5E5850">(4 + 2 + 1)</text>

            <text x="100" y="265" class="mono">42</text>
            <text x="180" y="265" class="mono" fill="#C29E08">= 00101010₂</text>
            <text x="350" y="265" class="small" fill="#5E5850">(32 + 8 + 2)</text>

            <text x="510" y="235" class="mono">128</text>
            <text x="610" y="235" class="mono" fill="#C29E08">= 10000000₂</text>
            <text x="780" y="235" class="small" fill="#5E5850">(тек 128)</text>

            <text x="510" y="265" class="mono">255</text>
            <text x="610" y="265" class="mono" fill="#C29E08">= 11111111₂</text>
            <text x="780" y="265" class="small" fill="#5E5850">(сегізі де)</text>

            <rect x="80" y="320" width="800" height="220" class="box-green"/>
            <text x="480" y="355" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Негізгі ой</text>
            <text x="480" y="390" text-anchor="middle" class="small">CPU мен RAM ішіндегі әр транзистор бір «шам» болып жұмыс істейді</text>
            <text x="480" y="415" text-anchor="middle" class="small">Транзисторлар тобы санды екілік түрде сақтайды</text>
            <text x="480" y="450" text-anchor="middle" class="small">CPU бұл сандарды қоса, салыстыра, жылжыта алады</text>
            <text x="480" y="490" text-anchor="middle" class="text" font-weight="700">Енді деректерді сандармен кодтауды үйрену қалды:</text>
            <text x="480" y="515" text-anchor="middle" class="small">мәтін, сурет, дыбыс сандарға айналуы керек</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("bin-title").textContent = step.title;
        $("bin-subtitle").textContent = step.subtitle;
        $("bin-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("bin-scene").innerHTML = step.scene;
        $("bin-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("bin-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("bin-nextBtn").addEventListener("click", nextStep);
      $("bin-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Енді біз сандарды сақтай аламыз. Бірақ компьютер әріптерді, суреттерді және видеоны көрсетеді. Олар қалай санға айналады?

---

## 6-бөлім. Мәтін мен суреттер қалай кодталады

Ережелер туралы алдын ала келісіп алсақ, <strong>кез келген деректі сандарға айналдыруға болады</strong>. Бұл кодтау деп аталады.

<code>A</code> әрпіне 65 санын, <code>B</code> әрпіне 66 санын береміз, бүкіл алфавит осылай нөмірленеді. Қызыл түс үш санмен жазылады: қызылға 255, жасылға 0, көкке 0. Әр пиксель үш сан алады, ал сурет миллиондаған пиксельден тұрады. Сандарды сақтауды компьютер бұрыннан біледі.

<figure class="embedded-interactive" id="section-viz-enc">
  <div class="interactive-meta">Интерактив 6</div>
  <h3>Мәтін мен суреттер қалай кодталады</h3>
  <p class="interactive-desc">8 қадам: мәселе (CPU тек сандарды түсінеді) → әріп = нөмір → ASCII кестесі → «Hi!» мысалы битпен → сурет = пиксельдер торы → пиксель = RGB → фото = сандардың үлкен тізімі → дыбыс, видео, бағдарламалар да сандар</p>
  <div class="interactive-svg-wrap">
<svg id="viz-enc" viewBox="0 0 960 680" width="100%" role="img" aria-label="Мәтін мен кескіндерді кодтау">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="enc-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text id="enc-title" x="36" y="48" class="title"></text>
  <text id="enc-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="enc-scene"></g>

  <text id="enc-counter" x="36" y="635" class="text"></text>

  <g id="enc-prevGroup">
    <rect id="enc-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="enc-nextGroup">
    <rect id="enc-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="enc-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-enc");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Мәселе: CPU тек сандарды түсінеді",
          subtitle: "Ал біз әріптерді, суреттерді, музыканы сақтағымыз келеді. Не істейміз?",
          scene: `
            <rect x="60" y="200" width="380" height="240" class="box-blue"/>
            <text x="250" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Адам не қалайды</text>

            <rect x="120" y="270" width="240" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="240" y="295" text-anchor="middle" class="text">«Сәлем, әлем!»</text>

            <rect x="120" y="320" width="240" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="240" y="345" text-anchor="middle" class="small">мысықтың суреті</text>

            <rect x="120" y="370" width="240" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="240" y="395" text-anchor="middle" class="small">сүйікті ән</text>

            <text x="480" y="335" text-anchor="middle" font-size="40" font-weight="800" fill="#C30B0A">≠</text>

            <rect x="520" y="200" width="380" height="240" class="box-yellow"/>
            <text x="710" y="240" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">CPU не түсінеді</text>

            <text x="710" y="295" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="710" y="320" text-anchor="middle" class="mono">11010010 00010100</text>
            <text x="710" y="345" text-anchor="middle" class="mono">01010111 11000011</text>
            <text x="710" y="380" text-anchor="middle" class="small">тек екілік түрдегі сандар</text>

            <text x="480" y="495" text-anchor="middle" class="text">Шешім: қай сан «А» әрпін, қайсысы «Ә» әрпін, қайсысы қызыл түсті білдіретінін келісіп алу…</text>
            <text x="480" y="525" text-anchor="middle" class="small">Кодтау деген осы</text>
          `
        },
        {
          title: "2-қадам. Әріптер: әрқайсысына өз нөмірі",
          subtitle: "Ең қарапайым тәсіл: алфавитті нөмірлеп, сол нөмірлерді сақтау",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-yellow"/>
            <text x="480" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Ең қарапайым идея: сәйкестік кестесі</text>

            <line x1="220" y1="230" x2="740" y2="230" stroke="#e0e0e0" stroke-width="1"/>

            <text x="280" y="265" class="text" font-weight="700">әріп</text>
            <text x="500" y="265" text-anchor="middle" class="text" font-weight="700">→</text>
            <text x="640" y="265" text-anchor="middle" class="text" font-weight="700">сан</text>

            <line x1="220" y1="280" x2="740" y2="280" stroke="#e0e0e0" stroke-width="1"/>

            <text x="280" y="315" class="mono" font-size="20">A</text>
            <text x="500" y="315" text-anchor="middle" class="text">→</text>
            <text x="640" y="315" text-anchor="middle" class="mono" fill="#C29E08">65</text>

            <text x="280" y="345" class="mono" font-size="20">B</text>
            <text x="500" y="345" text-anchor="middle" class="text">→</text>
            <text x="640" y="345" text-anchor="middle" class="mono" fill="#C29E08">66</text>

            <text x="280" y="375" class="mono" font-size="20">C</text>
            <text x="500" y="375" text-anchor="middle" class="text">→</text>
            <text x="640" y="375" text-anchor="middle" class="mono" fill="#C29E08">67</text>

            <text x="280" y="410" class="text" fill="#5E5850">…</text>

            <text x="280" y="445" class="mono" font-size="20">!</text>
            <text x="500" y="445" text-anchor="middle" class="text">→</text>
            <text x="640" y="445" text-anchor="middle" class="mono" fill="#C29E08">33</text>

            <text x="280" y="475" class="mono" font-size="20">бос орын</text>
            <text x="500" y="475" text-anchor="middle" class="text">→</text>
            <text x="640" y="475" text-anchor="middle" class="mono" fill="#C29E08">32</text>

            <text x="280" y="505" class="mono" font-size="20">1</text>
            <text x="500" y="505" text-anchor="middle" class="text">→</text>
            <text x="640" y="505" text-anchor="middle" class="mono" fill="#C29E08">49</text>

            <text x="480" y="585" text-anchor="middle" class="text">Бұл кесте 1963 жылдан бері бар және ASCII деп аталады</text>
          `
        },
        {
          title: "3-қадам. ASCII: таңбалардың стандартты кестесі",
          subtitle: "Бір байт (0-ден 255-ке дейінгі сан) бір таңбаны кодтайды: әріп, цифр, белгі",
          scene: `
            <rect x="60" y="160" width="840" height="320" class="box-yellow"/>
            <text x="80" y="190" class="text" font-size="16" font-weight="700" fill="#C29E08">ASCII (American Standard Code for Information Interchange)</text>

            <text x="100" y="225" class="text" font-weight="700">0–31</text>
            <rect x="180" y="210" width="700" height="30" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="4"/>
            <text x="200" y="230" class="small">қызметтік кодтар (жаңа жол, tab, файл соңы…)</text>

            <text x="100" y="265" class="text" font-weight="700">32–47</text>
            <rect x="180" y="250" width="700" height="30" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="4"/>
            <text x="200" y="270" class="mono">бос орын  !  "  #  $  %  &amp;  '  (  )  *  +  ,  -  .  /</text>

            <text x="100" y="305" class="text" font-weight="700">48–57</text>
            <rect x="180" y="290" width="700" height="30" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="200" y="310" class="mono">цифрлар:  0  1  2  3  4  5  6  7  8  9</text>

            <text x="100" y="345" class="text" font-weight="700">65–90</text>
            <rect x="180" y="330" width="700" height="30" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="200" y="350" class="mono">бас әріптер:  A  B  C  D  E  F  G  H … X  Y  Z</text>

            <text x="100" y="385" class="text" font-weight="700">97–122</text>
            <rect x="180" y="370" width="700" height="30" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="200" y="390" class="mono">кіші әріптер:  a  b  c  d  e  f  g  h … x  y  z</text>

            <text x="100" y="425" class="text" font-weight="700">қалғаны</text>
            <rect x="180" y="410" width="700" height="30" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="4"/>
            <text x="200" y="430" class="small">тыныс белгілері, жақшалар, арнайы таңбалар</text>

            <rect x="180" y="500" width="600" height="80" class="box-blue"/>
            <text x="480" y="530" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Ағылшын тіліне барлығы 128 таңба жетті</text>
            <text x="480" y="555" text-anchor="middle" class="small">Орыс, қытай тілдеріне, эмодзиге кейін Unicode ойлап табылды (миллиондаған таңба)</text>
          `
        },
        {
          title: "4-қадам. «Hi!» жолын биттерге айналдырамыз",
          subtitle: "Әр әріп → оның ASCII коды → сол кодтың екілік түрі",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">«Hi!» жолын кодтаймыз</text>

            <g transform="translate(120, 200)">
              <rect x="0" y="0" width="200" height="80" class="box-blue"/>
              <text x="100" y="50" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#3576C0">H</text>
            </g>
            <g transform="translate(380, 200)">
              <rect x="0" y="0" width="200" height="80" class="box-blue"/>
              <text x="100" y="50" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#3576C0">i</text>
            </g>
            <g transform="translate(640, 200)">
              <rect x="0" y="0" width="200" height="80" class="box-blue"/>
              <text x="100" y="50" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#3576C0">!</text>
            </g>

            <text x="220" y="310" text-anchor="middle" class="text">↓ ASCII</text>
            <text x="480" y="310" text-anchor="middle" class="text">↓ ASCII</text>
            <text x="740" y="310" text-anchor="middle" class="text">↓ ASCII</text>

            <g transform="translate(120, 330)">
              <rect x="0" y="0" width="200" height="60" class="box-yellow"/>
              <text x="100" y="38" text-anchor="middle" class="mono" font-size="20" fill="#C29E08">72</text>
            </g>
            <g transform="translate(380, 330)">
              <rect x="0" y="0" width="200" height="60" class="box-yellow"/>
              <text x="100" y="38" text-anchor="middle" class="mono" font-size="20" fill="#C29E08">105</text>
            </g>
            <g transform="translate(640, 330)">
              <rect x="0" y="0" width="200" height="60" class="box-yellow"/>
              <text x="100" y="38" text-anchor="middle" class="mono" font-size="20" fill="#C29E08">33</text>
            </g>

            <text x="220" y="415" text-anchor="middle" class="text">↓ биттерге</text>
            <text x="480" y="415" text-anchor="middle" class="text">↓ биттерге</text>
            <text x="740" y="415" text-anchor="middle" class="text">↓ биттерге</text>

            <g transform="translate(120, 435)">
              <rect x="0" y="0" width="200" height="60" class="box-green"/>
              <text x="100" y="38" text-anchor="middle" class="mono" fill="#73B222">01001000</text>
            </g>
            <g transform="translate(380, 435)">
              <rect x="0" y="0" width="200" height="60" class="box-green"/>
              <text x="100" y="38" text-anchor="middle" class="mono" fill="#73B222">01101001</text>
            </g>
            <g transform="translate(640, 435)">
              <rect x="0" y="0" width="200" height="60" class="box-green"/>
              <text x="100" y="38" text-anchor="middle" class="mono" fill="#73B222">00100001</text>
            </g>

            <text x="480" y="555" text-anchor="middle" class="text">«Hi!» компьютер жадында 3 байт = 24 бит орын алады</text>
          `
        },
        {
          title: "5-қадам. Сурет пиксельдер торынан тұрады",
          subtitle: "Кез келген фотоны жақындатсақ, шаршыларды көреміз. Әр шаршы бір пиксель",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Жақыннан қарағанда сурет түрлі түсті нүктелер торына ұқсайды</text>

            <g transform="translate(280, 180)">
              <rect width="60" height="60" fill="#FFD93D"/>
              <rect x="60" width="60" height="60" fill="#FFD93D"/>
              <rect x="120" width="60" height="60" fill="#FFD93D"/>
              <rect x="180" width="60" height="60" fill="#FFD93D"/>
              <rect x="240" width="60" height="60" fill="#FFD93D"/>
              <rect x="300" width="60" height="60" fill="#FFD93D"/>

              <rect y="60" width="60" height="60" fill="#FFD93D"/>
              <rect x="60" y="60" width="60" height="60" fill="#3576C0"/>
              <rect x="120" y="60" width="60" height="60" fill="#3576C0"/>
              <rect x="180" y="60" width="60" height="60" fill="#3576C0"/>
              <rect x="240" y="60" width="60" height="60" fill="#FFD93D"/>
              <rect x="300" y="60" width="60" height="60" fill="#FFD93D"/>

              <rect y="120" width="60" height="60" fill="#FFD93D"/>
              <rect x="60" y="120" width="60" height="60" fill="#3576C0"/>
              <rect x="120" y="120" width="60" height="60" fill="#FFFFFF"/>
              <rect x="180" y="120" width="60" height="60" fill="#FFFFFF"/>
              <rect x="240" y="120" width="60" height="60" fill="#3576C0"/>
              <rect x="300" y="120" width="60" height="60" fill="#FFD93D"/>

              <rect y="180" width="60" height="60" fill="#FFD93D"/>
              <rect x="60" y="180" width="60" height="60" fill="#3576C0"/>
              <rect x="120" y="180" width="60" height="60" fill="#3576C0"/>
              <rect x="180" y="180" width="60" height="60" fill="#3576C0"/>
              <rect x="240" y="180" width="60" height="60" fill="#3576C0"/>
              <rect x="300" y="180" width="60" height="60" fill="#FFD93D"/>

              <g stroke="#5E5850" stroke-width="0.5" fill="none">
                <rect width="360" height="240"/>
                <line x1="60" y1="0" x2="60" y2="240"/>
                <line x1="120" y1="0" x2="120" y2="240"/>
                <line x1="180" y1="0" x2="180" y2="240"/>
                <line x1="240" y1="0" x2="240" y2="240"/>
                <line x1="300" y1="0" x2="300" y2="240"/>
                <line x1="0" y1="60" x2="360" y2="60"/>
                <line x1="0" y1="120" x2="360" y2="120"/>
                <line x1="0" y1="180" x2="360" y2="180"/>
              </g>
            </g>

            <text x="480" y="475" text-anchor="middle" class="text">Бұл «эмодзи»: 6×4 = 24 пиксель</text>
            <text x="480" y="510" text-anchor="middle" class="small">Телефондағы кәдімгі фотода миллиондаған пиксель бар</text>
            <text x="480" y="540" text-anchor="middle" class="text">Бір пиксельді сақтай алсақ, кез келген суретті сақтай аламыз</text>
          `
        },
        {
          title: "6-қадам. Әр пиксель: үш сан (RGB)",
          subtitle: "Кез келген түс 0-ден 255-ке дейінгі қызыл, жасыл және көктің қоспасынан шығады",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Бір пиксель = үш байт = үш сан</text>

            <rect x="160" y="190" width="160" height="160" fill="#C30B0A" stroke="#5E5850" stroke-width="1"/>
            <text x="240" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">қызыл</text>
            <text x="240" y="395" text-anchor="middle" class="mono">R = 255</text>
            <text x="240" y="415" text-anchor="middle" class="mono">G = 0</text>
            <text x="240" y="435" text-anchor="middle" class="mono">B = 0</text>

            <rect x="400" y="190" width="160" height="160" fill="#73B222" stroke="#5E5850" stroke-width="1"/>
            <text x="480" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">жасыл</text>
            <text x="480" y="395" text-anchor="middle" class="mono">R = 0</text>
            <text x="480" y="415" text-anchor="middle" class="mono">G = 255</text>
            <text x="480" y="435" text-anchor="middle" class="mono">B = 0</text>

            <rect x="640" y="190" width="160" height="160" fill="#3576C0" stroke="#5E5850" stroke-width="1"/>
            <text x="720" y="370" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">көк</text>
            <text x="720" y="395" text-anchor="middle" class="mono">R = 0</text>
            <text x="720" y="415" text-anchor="middle" class="mono">G = 0</text>
            <text x="720" y="435" text-anchor="middle" class="mono">B = 255</text>

            <rect x="280" y="475" width="400" height="100" class="box-yellow"/>
            <text x="480" y="505" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Апельсин түсі:</text>
            <text x="480" y="535" text-anchor="middle" class="mono">R=255  G=140  B=0</text>
            <text x="480" y="560" text-anchor="middle" class="small">255·255·255 = 16 миллион ықтимал түс</text>
          `
        },
        {
          title: "7-қадам. Фото = сандардың үлкен тізімі",
          subtitle: "4000×3000 пиксельдік фото: 4000 × 3000 × 3 = 36 миллион сан",
          scene: `
            <rect x="80" y="160" width="320" height="240" class="box-blue"/>
            <text x="240" y="190" text-anchor="middle" class="small" fill="#3576C0">фото</text>

            <g transform="translate(110, 210)">
              <rect width="40" height="40" fill="#FFB347"/>
              <rect x="40" width="40" height="40" fill="#FFD580"/>
              <rect x="80" width="40" height="40" fill="#5B3A29"/>
              <rect x="120" width="40" height="40" fill="#3A2517"/>
              <rect x="160" width="40" height="40" fill="#5B3A29"/>
              <rect x="200" width="40" height="40" fill="#FFD580"/>
              <rect x="240" width="40" height="40" fill="#FFB347"/>

              <rect y="40" width="40" height="40" fill="#FFD580"/>
              <rect x="40" y="40" width="40" height="40" fill="#5B3A29"/>
              <rect x="80" y="40" width="40" height="40" fill="#FFE4B5"/>
              <rect x="120" y="40" width="40" height="40" fill="#FFE4B5"/>
              <rect x="160" y="40" width="40" height="40" fill="#FFE4B5"/>
              <rect x="200" y="40" width="40" height="40" fill="#5B3A29"/>
              <rect x="240" y="40" width="40" height="40" fill="#FFD580"/>

              <rect y="80" width="40" height="40" fill="#5B3A29"/>
              <rect x="40" y="80" width="40" height="40" fill="#FFE4B5"/>
              <rect x="80" y="80" width="40" height="40" fill="#3576C0"/>
              <rect x="120" y="80" width="40" height="40" fill="#FFE4B5"/>
              <rect x="160" y="80" width="40" height="40" fill="#3576C0"/>
              <rect x="200" y="80" width="40" height="40" fill="#FFE4B5"/>
              <rect x="240" y="80" width="40" height="40" fill="#5B3A29"/>

              <rect y="120" width="40" height="40" fill="#5B3A29"/>
              <rect x="40" y="120" width="40" height="40" fill="#FFE4B5"/>
              <rect x="80" y="120" width="40" height="40" fill="#FFE4B5"/>
              <rect x="120" y="120" width="40" height="40" fill="#C30B0A"/>
              <rect x="160" y="120" width="40" height="40" fill="#FFE4B5"/>
              <rect x="200" y="120" width="40" height="40" fill="#FFE4B5"/>
              <rect x="240" y="120" width="40" height="40" fill="#5B3A29"/>
            </g>

            <text x="240" y="385" text-anchor="middle" class="small">мысық, 7×4 пиксель</text>

            <line x1="410" y1="280" x2="450" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#enc-arrowGray)"/>

            <rect x="460" y="160" width="440" height="240" class="box-yellow"/>
            <text x="680" y="190" text-anchor="middle" class="small" fill="#C29E08">компьютер жадында</text>

            <text x="480" y="220" class="mono" font-size="11">пиксель (0,0): 255, 179,  71</text>
            <text x="480" y="240" class="mono" font-size="11">пиксель (1,0): 255, 213, 128</text>
            <text x="480" y="260" class="mono" font-size="11">пиксель (2,0):  91,  58,  41</text>
            <text x="480" y="280" class="mono" font-size="11">пиксель (3,0):  58,  37,  23</text>
            <text x="480" y="300" class="mono" font-size="11">пиксель (4,0):  91,  58,  41</text>
            <text x="480" y="320" class="mono" font-size="11">пиксель (5,0): 255, 213, 128</text>
            <text x="480" y="340" class="mono" font-size="11">пиксель (6,0): 255, 179,  71</text>
            <text x="480" y="360" class="mono" font-size="11">пиксель (0,1): 255, 213, 128</text>
            <text x="480" y="380" class="mono" font-size="11">… қалған пиксельдерге тағы 21 жол</text>

            <rect x="180" y="430" width="600" height="120" class="box-green"/>
            <text x="480" y="465" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Нақты өлшемдер</text>
            <text x="480" y="495" text-anchor="middle" class="small">iPhone фотосы (4032 × 3024) = ~36 миллион сан = ~36 МБ</text>
            <text x="480" y="520" text-anchor="middle" class="small">Сондықтан фотоны сығады: JPEG, HEIC және PNG азырақ сан сақтайды</text>
          `
        },
        {
          title: "8-қадам. Дыбыс, видео, бағдарламалар да сандар",
          subtitle: "Компьютердегі кез келген дерек сандардың ұзын тізбегі болып сақталады",
          scene: `
            <rect x="60" y="170" width="200" height="160" class="box-blue"/>
            <text x="160" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Мәтін</text>
            <text x="160" y="240" text-anchor="middle" class="small">әр таңба →</text>
            <text x="160" y="260" text-anchor="middle" class="small">ASCII/Unicode бойынша сан</text>
            <text x="160" y="295" text-anchor="middle" class="mono" fill="#C29E08">72  105  33</text>

            <rect x="280" y="170" width="200" height="160" class="box-blue"/>
            <text x="380" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Сурет</text>
            <text x="380" y="240" text-anchor="middle" class="small">әр пиксель →</text>
            <text x="380" y="260" text-anchor="middle" class="small">үш RGB саны</text>
            <text x="380" y="295" text-anchor="middle" class="mono" fill="#C29E08">255  140  0</text>

            <rect x="500" y="170" width="200" height="160" class="box-blue"/>
            <text x="600" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Дыбыс</text>
            <text x="600" y="240" text-anchor="middle" class="small">секундына 44 100 рет →</text>
            <text x="600" y="260" text-anchor="middle" class="small">қаттылығы санмен</text>
            <text x="600" y="295" text-anchor="middle" class="mono" fill="#C29E08">−12  +7  +22</text>

            <rect x="720" y="170" width="200" height="160" class="box-blue"/>
            <text x="820" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Видео</text>
            <text x="820" y="240" text-anchor="middle" class="small">секундына 30 сурет</text>
            <text x="820" y="260" text-anchor="middle" class="small">+ дыбыс</text>
            <text x="820" y="295" text-anchor="middle" class="small">= өте көп сан</text>

            <rect x="60" y="350" width="440" height="160" class="box-yellow"/>
            <text x="280" y="385" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Бағдарлама</text>
            <text x="280" y="420" text-anchor="middle" class="small">CPU-ның әр нұсқауы</text>
            <text x="280" y="442" text-anchor="middle" class="small">да сан (опкод)</text>
            <text x="280" y="478" text-anchor="middle" class="mono" fill="#C29E08">10110000  01100001</text>

            <rect x="520" y="350" width="380" height="160" class="box-green"/>
            <text x="710" y="385" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Негізгі идея</text>
            <text x="710" y="420" text-anchor="middle" class="small">компьютер ішінде мәтін де,</text>
            <text x="710" y="442" text-anchor="middle" class="small">сурет те, ән де жоқ</text>
            <text x="710" y="478" text-anchor="middle" class="text" font-weight="700" fill="#73B222">тек екілік түрдегі сандар</text>

            <text x="480" y="585" text-anchor="middle" class="text">Ал сандар жанған және сөнген шамдардың комбинациясы болып сақталады</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("enc-title").textContent = step.title;
        $("enc-subtitle").textContent = step.subtitle;
        $("enc-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("enc-scene").innerHTML = step.scene;
        $("enc-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("enc-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("enc-nextBtn").addEventListener("click", nextStep);
      $("enc-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Енді толық көріністі жинауға болады. <strong>Компьютердегі барлық нәрсе сан түрінде сақталады.</strong> Қазір оқып отырған мәтініңіз, галереядағы фото, құлаққаптағы ән, тіпті осының бәрін көрсететін бағдарламаның өзі іште нөлдер мен бірлердің ұзын тізбегі болып тұрады. Нөлдер мен бірлер жанған немесе сөнген шамдарға ұқсайды. Шамдардың рөлін транзисторлар атқарады. Ал транзисторлар сыммен жүгіретін электрондарды басқарады.

Экрандағы деректер сымдағы электрондармен осылай байланысқан.

---

## 7-бөлім. Транзистордан тұтас процессорға дейін

Бізде транзисторлар мен вентильдер бар. Олардан тұтас процессорды қалай жинаймыз?

Қабат-қабатымен. Әр келесі деңгей төменгі деңгейдің элементтерінен жиналады. Транзисторлар → вентильдер → сумматорлар мен триггерлер → ALU мен регистрлер → CPU.

<figure class="embedded-interactive" id="section-viz-tr3">
  <div class="interactive-meta">Интерактив 7</div>
  <h3>Транзистордан тұтас процессорға дейін</h3>
  <p class="interactive-desc">7 қадам: абстракциялар баспалдағы → сумматор ALU-ға айналды → триггер регистрге айналды → вентильдерден жасалған CU → жиналған CPU → Мур заңы → жалпы көрініс</p>
  <div class="interactive-svg-wrap">
<svg id="viz-tr3" viewBox="0 0 960 680" width="100%" role="img" aria-label="Транзисторлардан CPU қалай жиналады">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="tr3-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text id="tr3-title" x="36" y="48" class="title"></text>
  <text id="tr3-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="tr3-scene"></g>

  <text id="tr3-counter" x="36" y="635" class="text"></text>

  <g id="tr3-prevGroup">
    <rect id="tr3-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="tr3-nextGroup">
    <rect id="tr3-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="tr3-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-tr3");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Абстракциялар баспалдағы: төменнен жоғары",
          subtitle: "Әр келесі деңгей алдыңғысынан жиналады",
          scene: `
            <rect x="280" y="160" width="400" height="60" class="box-green"/>
            <text x="480" y="197" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Процессор (CPU)</text>

            <line x1="480" y1="220" x2="480" y2="245" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,235 485,235 480,250" fill="#5E5850"/>

            <rect x="280" y="250" width="400" height="60" class="box-yellow"/>
            <text x="480" y="287" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Блоктар: ALU, регистрлер, CU</text>

            <line x1="480" y1="310" x2="480" y2="335" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,325 485,325 480,340" fill="#5E5850"/>

            <rect x="280" y="340" width="400" height="60" class="box-yellow"/>
            <text x="480" y="377" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Сумматор, триггер, мультиплексор</text>

            <line x1="480" y1="400" x2="480" y2="425" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,415 485,415 480,430" fill="#5E5850"/>

            <rect x="280" y="430" width="400" height="60" class="box-yellow"/>
            <text x="480" y="467" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Логикалық вентильдер: NOT, AND, OR</text>

            <line x1="480" y1="490" x2="480" y2="515" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,505 485,505 480,520" fill="#5E5850"/>

            <rect x="280" y="520" width="400" height="60" class="box-blue"/>
            <text x="480" y="557" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Транзистор</text>

            <text x="80" y="200" class="small" fill="#5E5850">күрделі</text>
            <text x="80" y="557" class="small" fill="#5E5850">қарапайым</text>
          `
        },
        {
          title: "2-қадам. Сумматор → бүкіл ALU",
          subtitle: "Қосатын, азайтатын, салыстыратын схемалар бір арифметикалық құрылғыға біріктірілген",
          scene: `
            <rect x="60" y="180" width="380" height="260" class="box-yellow"/>
            <text x="250" y="215" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Бір сумматор</text>

            <rect x="120" y="250" width="260" height="80" class="box-yellow"/>
            <text x="250" y="295" text-anchor="middle" class="text">2 санды қосады</text>

            <text x="250" y="380" text-anchor="middle" class="small">+ азайту, көбейту,</text>
            <text x="250" y="400" text-anchor="middle" class="small">салыстыру, AND, OR схемалары…</text>

            <text x="480" y="320" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="520" y="180" width="380" height="260" class="box-green"/>
            <text x="710" y="215" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="710" y="238" text-anchor="middle" class="small">арифметикалық-логикалық құрылғы</text>

            <rect x="555" y="255" width="140" height="40" class="box-green"/>
            <text x="625" y="280" text-anchor="middle" class="small">+ қосу</text>
            <rect x="715" y="255" width="160" height="40" class="box-green"/>
            <text x="795" y="280" text-anchor="middle" class="small">− азайту</text>

            <rect x="555" y="305" width="140" height="40" class="box-green"/>
            <text x="625" y="330" text-anchor="middle" class="small">× көбейту</text>
            <rect x="715" y="305" width="160" height="40" class="box-green"/>
            <text x="795" y="330" text-anchor="middle" class="small">= салыстыру</text>

            <rect x="555" y="355" width="140" height="40" class="box-green"/>
            <text x="625" y="380" text-anchor="middle" class="small">AND, OR</text>
            <rect x="715" y="355" width="160" height="40" class="box-green"/>
            <text x="795" y="380" text-anchor="middle" class="small">бит жылжыту</text>

            <text x="480" y="510" text-anchor="middle" class="text">~10 000 транзистордан есептей алатын ALU шығады</text>
          `
        },
        {
          title: "3-қадам. Триггер → жад ұяшығы → регистр",
          subtitle: "Бір битті есте сақтайтын вентильдер комбинациясы енді жад болып жұмыс істейді",
          scene: `
            <rect x="60" y="170" width="280" height="280" class="box-yellow"/>
            <text x="200" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Триггер</text>
            <text x="200" y="227" text-anchor="middle" class="small">~6 транзистор</text>

            <rect x="100" y="260" width="200" height="120" class="box-yellow"/>
            <text x="200" y="305" text-anchor="middle" class="text">0 немесе 1</text>
            <text x="200" y="340" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#C29E08">есте сақтайды</text>

            <text x="200" y="420" text-anchor="middle" class="small">1 бит жад</text>

            <text x="370" y="320" text-anchor="middle" font-size="28" font-weight="800" fill="#5E5850">→</text>

            <rect x="400" y="170" width="220" height="280" class="box-blue"/>
            <text x="510" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Байт = 8 бит</text>

            <g>
              <rect x="425" y="225" width="40" height="40" class="box-yellow"/>
              <text x="445" y="252" text-anchor="middle" class="mono">1</text>
              <rect x="465" y="225" width="40" height="40" class="box-yellow"/>
              <text x="485" y="252" text-anchor="middle" class="mono">0</text>
              <rect x="505" y="225" width="40" height="40" class="box-yellow"/>
              <text x="525" y="252" text-anchor="middle" class="mono">1</text>
              <rect x="545" y="225" width="40" height="40" class="box-yellow"/>
              <text x="565" y="252" text-anchor="middle" class="mono">1</text>
              <rect x="425" y="270" width="40" height="40" class="box-yellow"/>
              <text x="445" y="297" text-anchor="middle" class="mono">0</text>
              <rect x="465" y="270" width="40" height="40" class="box-yellow"/>
              <text x="485" y="297" text-anchor="middle" class="mono">0</text>
              <rect x="505" y="270" width="40" height="40" class="box-yellow"/>
              <text x="525" y="297" text-anchor="middle" class="mono">1</text>
              <rect x="545" y="270" width="40" height="40" class="box-yellow"/>
              <text x="565" y="297" text-anchor="middle" class="mono">0</text>
            </g>

            <text x="510" y="365" text-anchor="middle" class="small">қатар тұрған 8 триггер</text>
            <text x="510" y="395" text-anchor="middle" class="small">= 0-ден 255-ке дейінгі сан</text>

            <text x="650" y="320" text-anchor="middle" font-size="28" font-weight="800" fill="#5E5850">→</text>

            <rect x="680" y="170" width="220" height="280" class="box-green"/>
            <text x="790" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Регистр</text>
            <text x="790" y="227" text-anchor="middle" class="small">32 немесе 64 бит</text>

            <rect x="710" y="245" width="160" height="40" fill="#ffffff" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="725" y="272" class="mono">EAX:</text>
            <text x="855" y="272" text-anchor="end" class="mono">12</text>

            <rect x="710" y="290" width="160" height="40" fill="#ffffff" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="725" y="317" class="mono">EBX:</text>
            <text x="855" y="317" text-anchor="end" class="mono">5</text>

            <rect x="710" y="335" width="160" height="40" fill="#ffffff" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="725" y="362" class="mono">IP:</text>
            <text x="855" y="362" text-anchor="end" class="mono">0xF1</text>

            <text x="480" y="510" text-anchor="middle" class="small">CPU регистрлері: триггерлерден жасалған өте жылдам жад</text>
          `
        },
        {
          title: "4-қадам. CU да вентильдерден тұрады",
          subtitle: "Control Unit нұсқауларды декодтайды: бұл үлкен логикалық схема",
          scene: `
            <rect x="60" y="170" width="380" height="280" class="box-yellow"/>
            <text x="250" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">CU кірісі</text>

            <rect x="100" y="230" width="300" height="50" class="box-yellow"/>
            <text x="250" y="262" text-anchor="middle" class="mono">10110000 01100001</text>

            <text x="250" y="305" text-anchor="middle" class="small">жадтан келген нұсқау биттері</text>

            <rect x="100" y="325" width="300" height="100" class="box-yellow"/>
            <text x="250" y="358" text-anchor="middle" class="small">ондаған мың вентиль</text>
            <text x="250" y="380" text-anchor="middle" class="small">«MOV командасын» таниды</text>
            <text x="250" y="402" text-anchor="middle" class="small">«EAX регистрі», «7 мәні»</text>

            <text x="480" y="320" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="520" y="170" width="380" height="280" class="box-green"/>
            <text x="710" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">CU шығысы: басқару сигналдары</text>

            <rect x="540" y="225" width="340" height="40" class="box-green"/>
            <text x="710" y="252" text-anchor="middle" class="small">«ALU, қос»</text>

            <rect x="540" y="275" width="340" height="40" class="box-green"/>
            <text x="710" y="302" text-anchor="middle" class="small">«EAX регистрі, нәтижені қабылда»</text>

            <rect x="540" y="325" width="340" height="40" class="box-green"/>
            <text x="710" y="352" text-anchor="middle" class="small">«IP, 1-ге арт»</text>

            <rect x="540" y="375" width="340" height="40" class="box-green"/>
            <text x="710" y="402" text-anchor="middle" class="small">«RAM, мына адрестен оқы…»</text>

            <text x="480" y="510" text-anchor="middle" class="text">CU: биттерді басқа блоктарға арналған командаларға айналдыратын үлкен логикалық схема</text>
          `
        },
        {
          title: "5-қадам. Бүкіл процессорды жинаймыз",
          subtitle: "ALU + регистрлер + CU + шиналар = CPU. Бәрі транзисторлардан жиналған",
          scene: `
            <rect x="60" y="140" width="840" height="420" class="box-blue"/>
            <text x="80" y="170" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="100" y="200" width="240" height="100" class="box-green"/>
            <text x="220" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="220" y="270" text-anchor="middle" class="small">~10 000 транзистор</text>

            <rect x="360" y="200" width="240" height="100" class="box-green"/>
            <text x="480" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Регистрлер</text>
            <text x="480" y="270" text-anchor="middle" class="small">~1 000 транзистор</text>

            <rect x="620" y="200" width="240" height="100" class="box-green"/>
            <text x="740" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">CU</text>
            <text x="740" y="270" text-anchor="middle" class="small">~50 000 транзистор</text>

            <line x1="220" y1="300" x2="220" y2="340" stroke="#5E5850" stroke-width="2"/>
            <line x1="480" y1="300" x2="480" y2="340" stroke="#5E5850" stroke-width="2"/>
            <line x1="740" y1="300" x2="740" y2="340" stroke="#5E5850" stroke-width="2"/>
            <line x1="220" y1="340" x2="740" y2="340" stroke="#5E5850" stroke-width="2"/>

            <rect x="280" y="360" width="400" height="80" class="box-yellow"/>
            <text x="480" y="395" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Шиналар: блоктар арасындағы сымдар</text>
            <text x="480" y="420" text-anchor="middle" class="small">блоктар олар арқылы дерек алмасады</text>

            <rect x="180" y="470" width="600" height="70" class="box-blue"/>
            <text x="480" y="505" text-anchor="middle" class="small">+ кэштер, жад контроллерлері, декодерлер…</text>
            <text x="480" y="525" text-anchor="middle" class="small">бір чипте барлығы миллиардтаған транзистор</text>

            <text x="480" y="595" text-anchor="middle" class="text" font-weight="700">Бұл блоктардың бәрі сол үш вентильден жиналған</text>
          `
        },
        {
          title: "6-қадам. Мур заңы: неге бәрі жылдамдады",
          subtitle: "Чиптегі транзисторлар саны ~2 жыл сайын екі еселенеді",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Бір CPU-дағы транзисторлар саны (жылдар бойынша)</text>

            <line x1="100" y1="510" x2="900" y2="510" stroke="#5E5850" stroke-width="1.5"/>
            <line x1="100" y1="200" x2="100" y2="510" stroke="#5E5850" stroke-width="1.5"/>

            <text x="120" y="195" class="small" fill="#5E5850">28 млрд</text>
            <text x="120" y="290" class="small" fill="#5E5850">1 млрд</text>
            <text x="120" y="390" class="small" fill="#5E5850">42 млн</text>
            <text x="120" y="450" class="small" fill="#5E5850">3,1 млн</text>
            <text x="120" y="495" class="small" fill="#5E5850">2 300</text>

            <circle cx="170" cy="498" r="6" fill="#3576C0"/>
            <text x="170" y="530" text-anchor="middle" class="small">1971</text>
            <text x="170" y="547" text-anchor="middle" class="small" fill="#5E5850">4004</text>

            <circle cx="320" cy="467" r="6" fill="#3576C0"/>
            <text x="320" y="530" text-anchor="middle" class="small">1985</text>
            <text x="320" y="547" text-anchor="middle" class="small" fill="#5E5850">386</text>

            <circle cx="470" cy="395" r="6" fill="#3576C0"/>
            <text x="470" y="530" text-anchor="middle" class="small">2000</text>
            <text x="470" y="547" text-anchor="middle" class="small" fill="#5E5850">Pentium 4</text>

            <circle cx="620" cy="295" r="6" fill="#3576C0"/>
            <text x="620" y="530" text-anchor="middle" class="small">2012</text>
            <text x="620" y="547" text-anchor="middle" class="small" fill="#5E5850">Core i7</text>

            <circle cx="820" cy="210" r="6" fill="#73B222"/>
            <text x="820" y="530" text-anchor="middle" class="small">2024</text>
            <text x="820" y="547" text-anchor="middle" class="small" fill="#5E5850">Apple M4</text>

            <path d="M 170,498 Q 350,490 470,395 T 820,210" fill="none" stroke="#C29E08" stroke-width="2.5"/>

            <text x="700" y="240" class="small" fill="#C29E08">экспонента</text>

            <text x="480" y="615" text-anchor="middle" class="small">50 жылда 12 000 000 есе өсті</text>
          `
        },
        {
          title: "7-қадам. Жалпы көрініс",
          subtitle: "Бағдарламаны іске қосқанда, миллиардтаған транзистор токқа есік ашып-жабады",
          scene: `
            <rect x="60" y="140" width="200" height="80" class="box-blue"/>
            <text x="160" y="178" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Бағдарлама</text>
            <text x="160" y="203" text-anchor="middle" class="mono">a + b</text>

            <line x1="265" y1="180" x2="305" y2="180" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="310" y="140" width="200" height="80" class="box-yellow"/>
            <text x="410" y="178" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Машиналық код</text>
            <text x="410" y="203" text-anchor="middle" class="mono">ADD EAX,EBX</text>

            <line x1="515" y1="180" x2="555" y2="180" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="560" y="140" width="200" height="80" class="box-yellow"/>
            <text x="660" y="178" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">CU декодтайды</text>
            <text x="660" y="203" text-anchor="middle" class="small">«қосу»</text>

            <line x1="765" y1="180" x2="800" y2="180" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="800" y="140" width="120" height="80" class="box-green"/>
            <text x="860" y="178" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="860" y="203" text-anchor="middle" class="small">сумматор</text>

            <line x1="860" y1="225" x2="860" y2="265" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="180" y="270" width="600" height="120" class="box-yellow"/>
            <text x="480" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Сумматор = AND және XOR вентильдері</text>
            <text x="480" y="335" text-anchor="middle" class="small">олар нөлдермен және бірлермен жұмыс істейді</text>
            <text x="480" y="365" text-anchor="middle" class="small">мұнда «1» = ток бар, «0» = ток жоқ</text>

            <line x1="480" y1="395" x2="480" y2="430" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="180" y="435" width="600" height="120" class="box-blue"/>
            <text x="480" y="470" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Вентильдер = транзисторлар</text>
            <text x="480" y="500" text-anchor="middle" class="small">электрондар ағынын өткізетін немесе</text>
            <text x="480" y="525" text-anchor="middle" class="small">тоқтататын микроскопиялық ажыратқыштар</text>

            <text x="480" y="600" text-anchor="middle" class="text" font-weight="700">Бағдарлама = электрондар ағыны</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("tr3-title").textContent = step.title;
        $("tr3-subtitle").textContent = step.subtitle;
        $("tr3-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("tr3-scene").innerHTML = step.scene;
        $("tr3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("tr3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("tr3-nextBtn").addEventListener("click", nextStep);
      $("tr3-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Мур заңы бойынша чиптегі транзисторлар саны шамамен екі жыл сайын екі еселенеді. Елу жылда бір процессордағы транзисторлар саны он екі миллион есе өсті. Сондықтан қалтаңыздағы компьютер адамдарды Айға ұшырған компьютерден қуатты.

Енді бізде процессор бар. Ол өздігінен ештеңе істемейді: оған бағдарламалар керек. Олар қайдан пайда болады?

---

## 8-бөлім. Компьютер тұтас қалай жұмыс істейді

Бағдарламалауға көшпес бұрын бүкіл жүйеге қарайық. Компьютер CPU-дан, жадтан (RAM, ROM), дискіден және енгізу-шығару құрылғыларынан тұрады, олардың бәрі бірге жұмыс істейді.

<figure class="embedded-interactive" id="section-viz-arch">
  <div class="interactive-meta">Интерактив 8</div>
  <h3>Архитектура: Hardware, Software және драйвер</h3>
  <p class="interactive-desc">6 қадам: hardware және software → жабдықтың құрамы → ОЖ құрамы → драйвер аудармашы ретінде → ОЖ үстіндегі бағдарламалар → қабатты модель</p>
  <div class="interactive-svg-wrap">
<svg id="viz-arch" viewBox="0 0 960 680" width="100%" role="img" aria-label="Компьютер архитектурасы: Hardware, Software, драйвер, бағдарлама">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="a-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text id="a-title" x="36" y="48" class="title"></text>
  <text id="a-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="a-scene"></g>

  <text id="a-counter" x="36" y="635" class="text"></text>

  <g id="a-prevGroup">
    <rect id="a-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="a-nextGroup">
    <rect id="a-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="a-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-arch");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Екі әлем",
          subtitle: "Кез келген компьютер жабдық пен бағдарламалардан тұрады",
          scene: `
            <rect x="100" y="220" width="320" height="180" class="box-blue"/>
            <text x="260" y="300" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">Компьютер</text>
            <text x="260" y="333" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">(жабдық)</text>
            <text x="260" y="430" text-anchor="middle" class="small">Hardware</text>

            <text x="480" y="325" text-anchor="middle" font-size="44" font-weight="800" fill="#5E5850">+</text>

            <rect x="540" y="220" width="320" height="180" class="box-yellow"/>
            <text x="700" y="300" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#C29E08">Операциялық</text>
            <text x="700" y="333" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#C29E08">жүйе</text>
            <text x="700" y="430" text-anchor="middle" class="small">Software</text>

            <text x="480" y="510" text-anchor="middle" class="text">Hardware-ді ұстап көруге болады, Software-ді болмайды</text>
          `
        },
        {
          title: "2-қадам. Hardware: жабдық",
          subtitle: "Физикалық бөліктер: процессор, жад, дискілер, құрылғылар",
          scene: `
            <rect x="180" y="170" width="600" height="340" class="box-blue"/>
            <text x="200" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">Hardware</text>

            <rect x="220" y="225" width="170" height="100" class="box-blue"/>
            <text x="305" y="270" text-anchor="middle" class="text" font-weight="700">CPU</text>
            <text x="305" y="296" text-anchor="middle" class="small">процессор</text>

            <rect x="395" y="225" width="170" height="100" class="box-blue"/>
            <text x="480" y="270" text-anchor="middle" class="text" font-weight="700">RAM</text>
            <text x="480" y="296" text-anchor="middle" class="small">жедел жад</text>

            <rect x="570" y="225" width="170" height="100" class="box-blue"/>
            <text x="655" y="270" text-anchor="middle" class="text" font-weight="700">ROM</text>
            <text x="655" y="296" text-anchor="middle" class="small">тұрақты жад</text>

            <rect x="220" y="350" width="350" height="120" class="box-blue"/>
            <text x="395" y="395" text-anchor="middle" class="text" font-weight="700">Енгізу-шығару құрылғылары</text>
            <text x="395" y="425" text-anchor="middle" class="small">пернетақта · тінтуір · экран · принтер</text>

            <rect x="575" y="350" width="165" height="120" class="box-blue"/>
            <text x="657" y="395" text-anchor="middle" class="text" font-weight="700">Диск</text>
            <text x="657" y="425" text-anchor="middle" class="small">HDD / SSD</text>

            <text x="480" y="550" text-anchor="middle" class="small">Корпус ішіндегі (және оған қосылған) барлық нәрсе</text>
          `
        },
        {
          title: "3-қадам. Software: бағдарламалар",
          subtitle: "Компьютердің басты бағдарламасы операциялық жүйе деп аталады",
          scene: `
            <rect x="180" y="170" width="600" height="320" class="box-yellow"/>
            <text x="200" y="200" class="text" font-size="18" font-weight="700" fill="#C29E08">Операциялық жүйе</text>

            <rect x="220" y="230" width="240" height="100" class="box-yellow"/>
            <text x="340" y="275" text-anchor="middle" class="text">Жадты басқарады</text>
            <text x="340" y="300" text-anchor="middle" class="small">RAM-ды бағдарламаларға бөледі</text>

            <rect x="500" y="230" width="240" height="100" class="box-yellow"/>
            <text x="620" y="275" text-anchor="middle" class="text">Бағдарламаларды іске қосады</text>
            <text x="620" y="300" text-anchor="middle" class="small">процестерді құрады және аяқтайды</text>

            <rect x="220" y="350" width="240" height="100" class="box-yellow"/>
            <text x="340" y="395" text-anchor="middle" class="text">Файлдармен жұмыс істейді</text>
            <text x="340" y="420" text-anchor="middle" class="small">дискіден оқиды, дискіге жазады</text>

            <rect x="500" y="350" width="240" height="100" class="box-yellow"/>
            <text x="620" y="395" text-anchor="middle" class="text">Жабдықпен сөйлеседі</text>
            <text x="620" y="420" text-anchor="middle" class="small">драйверлер арқылы</text>

            <text x="480" y="530" text-anchor="middle" class="small">Мысалдар: Windows · macOS · Linux · Android · iOS</text>
          `
        },
        {
          title: "4-қадам. Драйвер аудармашы ретінде",
          subtitle: "ОЖ жабдықпен тікелей сөйлеспейді: драйвер керек",
          scene: `
            <rect x="60" y="240" width="220" height="160" class="box-blue"/>
            <text x="170" y="305" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Компьютер</text>
            <text x="170" y="330" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">(жабдық)</text>
            <text x="170" y="425" text-anchor="middle" class="small">Hardware</text>

            <rect x="370" y="240" width="220" height="160" class="box-red"/>
            <text x="480" y="328" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Драйвер</text>
            <text x="480" y="425" text-anchor="middle" class="small">Software</text>

            <rect x="680" y="240" width="220" height="160" class="box-yellow"/>
            <text x="790" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Операциялық</text>
            <text x="790" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">жүйе</text>
            <text x="790" y="425" text-anchor="middle" class="small">Software</text>

            <line x1="280" y1="310" x2="370" y2="310" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="370" y1="335" x2="280" y2="335" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>

            <line x1="590" y1="310" x2="680" y2="310" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="680" y1="335" x2="590" y2="335" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>

            <text x="480" y="495" text-anchor="middle" class="text">Драйвер ОЖ командаларын жабдыққа арналған сигналдарға аударады</text>
            <text x="480" y="520" text-anchor="middle" class="small">Әр құрылғының өз драйвері бар</text>
          `
        },
        {
          title: "5-қадам. ОЖ үстіндегі бағдарламалар",
          subtitle: "Браузерлер, ойындар, редакторлар: бәрі ОЖ ішінде іске қосылады",
          scene: `
            <rect x="40" y="300" width="180" height="130" class="box-blue"/>
            <text x="130" y="360" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Жабдық</text>
            <text x="130" y="455" text-anchor="middle" class="small">Hardware</text>

            <rect x="250" y="300" width="170" height="130" class="box-red"/>
            <text x="335" y="365" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Драйвер</text>

            <rect x="450" y="300" width="180" height="130" class="box-yellow"/>
            <text x="540" y="365" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">ОЖ</text>

            <rect x="660" y="300" width="240" height="130" class="box-green"/>
            <text x="780" y="360" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Бағдарлама</text>
            <text x="780" y="385" text-anchor="middle" class="small">браузер · ойын · IDE</text>

            <line x1="220" y1="365" x2="250" y2="365" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="420" y1="365" x2="450" y2="365" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="660" y1="365" x2="630" y2="365" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>

            <text x="480" y="510" text-anchor="middle" class="text">Бағдарлама ОЖ-ден сұрайды → ОЖ драйверден сұрайды → драйвер жабдықты іске қосады</text>
          `
        },
        {
          title: "6-қадам. Қабатты модель",
          subtitle: "Әр қабат өзінен төмен тұрған қабатқа сүйенеді",
          scene: `
            <rect x="160" y="130" width="640" height="430" class="box-blue"/>
            <text x="180" y="160" class="small" fill="#3576C0">Hardware</text>

            <rect x="220" y="190" width="520" height="340" class="box-yellow"/>
            <text x="240" y="220" class="small" fill="#C29E08">Операциялық жүйе</text>

            <rect x="310" y="260" width="340" height="240" class="box-green"/>
            <text x="330" y="290" class="small" fill="#73B222">Бағдарлама</text>
            <text x="480" y="385" text-anchor="middle" class="text" font-weight="700">Сіздің кодыңыз</text>
            <text x="480" y="415" text-anchor="middle" class="small">ОЖ ішінде жұмыс істейді,</text>
            <text x="480" y="435" text-anchor="middle" class="small">ал ОЖ жабдықта жұмыс істейді</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("a-title").textContent = step.title;
        $("a-subtitle").textContent = step.subtitle;
        $("a-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("a-scene").innerHTML = step.scene;
        $("a-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("a-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("a-nextBtn").addEventListener("click", nextStep);
      $("a-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Компьютердің ішінде бірнеше негізгі бөлік бар, әрқайсысының өз жұмысы бар.

<figure class="embedded-interactive" id="section-viz-int">
  <div class="interactive-meta">Интерактив 9</div>
  <h3>Компьютердің іші: CPU, RAM, ROM</h3>
  <p class="interactive-desc">7 қадам: ЭЕМ корпус ретінде → CPU → RAM → ROM → RAM мен ROM → I/O → CPU RAM-ды қалай оқиды</p>
  <div class="interactive-svg-wrap">
<svg id="viz-int" viewBox="0 0 960 680" width="100%" role="img" aria-label="Компьютердің ішкі құрылысы">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                         text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                   text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="i-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="i-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="i-arrowYellow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text id="i-title" x="36" y="48" class="title"></text>
  <text id="i-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="i-scene"></g>

  <text id="i-counter" x="36" y="635" class="text"></text>

  <g id="i-prevGroup">
    <rect id="i-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="i-nextGroup">
    <rect id="i-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="i-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-int");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. ЭЕМ-нің ішіне қарайық",
          subtitle: "Корпустың ішінде бірнеше негізгі бөлік бар",
          scene: `
            <rect x="270" y="170" width="420" height="360" class="box-blue"/>
            <text x="295" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ЭЕМ</text>

            <rect x="320" y="225" width="320" height="70" fill="none" stroke="#cccccc" stroke-width="1.5" stroke-dasharray="5 4" rx="12"/>
            <text x="480" y="265" text-anchor="middle" class="small">? ? ?</text>

            <rect x="320" y="315" width="320" height="70" fill="none" stroke="#cccccc" stroke-width="1.5" stroke-dasharray="5 4" rx="12"/>
            <text x="480" y="355" text-anchor="middle" class="small">? ? ?</text>

            <rect x="320" y="405" width="320" height="70" fill="none" stroke="#cccccc" stroke-width="1.5" stroke-dasharray="5 4" rx="12"/>
            <text x="480" y="445" text-anchor="middle" class="small">? ? ?</text>

            <text x="480" y="560" text-anchor="middle" class="text">Ішінде нақты не жұмыс істейді?</text>
          `
        },
        {
          title: "2-қадам. CPU: процессор",
          subtitle: "Компьютердің миы: нұсқауларды оқиды және орындайды",
          scene: `
            <rect x="270" y="170" width="420" height="360" class="box-blue"/>
            <text x="295" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ЭЕМ</text>

            <rect x="320" y="225" width="320" height="100" class="box-blue"/>
            <text x="480" y="270" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">CPU</text>
            <text x="480" y="298" text-anchor="middle" class="small">Процессор</text>

            <text x="480" y="390" text-anchor="middle" class="text">Секундына миллиардтаған операция орындайды</text>
            <text x="480" y="420" text-anchor="middle" class="small">қосу, салыстыру, деректерді жылжыту…</text>
            <text x="480" y="475" text-anchor="middle" class="small">Бірақ CPU-ның деректі ұзақ сақтайтын жері жоқ:</text>
            <text x="480" y="495" text-anchor="middle" class="small">оған жад керек</text>
          `
        },
        {
          title: "3-қадам. RAM: жедел жад",
          subtitle: "CPU ағымдағы деректерді ұстайтын жылдам жад",
          scene: `
            <rect x="270" y="170" width="420" height="360" class="box-blue"/>
            <text x="295" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ЭЕМ</text>

            <rect x="320" y="225" width="320" height="80" class="box-blue"/>
            <text x="480" y="272" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>

            <line x1="460" y1="305" x2="460" y2="335" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="500" y1="335" x2="500" y2="305" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <rect x="320" y="335" width="320" height="80" class="box-yellow"/>
            <text x="480" y="372" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>
            <text x="480" y="395" text-anchor="middle" class="small">жедел жад</text>

            <text x="480" y="470" text-anchor="middle" class="text">Жылдам, бірақ уақытша</text>
            <text x="480" y="495" text-anchor="middle" class="small">Компьютер өшкенде бәрі жойылады</text>
          `
        },
        {
          title: "4-қадам. ROM: тұрақты жад",
          subtitle: "Компьютер өшіп тұрғанда да деректерді сақтайды",
          scene: `
            <rect x="270" y="140" width="420" height="400" class="box-blue"/>
            <text x="295" y="170" class="text" font-size="18" font-weight="700" fill="#3576C0">ЭЕМ</text>

            <rect x="320" y="195" width="320" height="70" class="box-blue"/>
            <text x="480" y="237" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>

            <line x1="460" y1="265" x2="460" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="500" y1="290" x2="500" y2="265" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <rect x="320" y="290" width="320" height="70" class="box-yellow"/>
            <text x="480" y="332" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>

            <line x1="460" y1="360" x2="460" y2="385" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="500" y1="385" x2="500" y2="360" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <rect x="320" y="385" width="320" height="70" class="box-gray"/>
            <text x="480" y="427" text-anchor="middle" class="text" font-weight="700" fill="#5E5850">ROM</text>

            <text x="480" y="500" text-anchor="middle" class="text">RAM-нан баяу, бірақ дерек жоғалмайды</text>
            <text x="480" y="525" text-anchor="middle" class="small">бағдарламалар, файлдар, BIOS микробағдарламасы</text>
          `
        },
        {
          title: "5-қадам. RAM мен ROM",
          subtitle: "Рөлдері бөлек, жадпен жұмыс ережелері де бөлек",
          scene: `
            <text x="240" y="160" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#5E5850">ROM (ТЕСҚ)</text>
            <text x="240" y="183" text-anchor="middle" class="small">тұрақты жад</text>

            <rect x="120" y="200" width="240" height="270" class="box-gray"/>
            <text x="240" y="270" text-anchor="middle" class="text" font-weight="700" fill="#5E5850">ROM</text>

            <rect x="160" y="305" width="160" height="55" fill="#ffffff" stroke="#5E5850" stroke-width="1.2" rx="10"/>
            <text x="240" y="340" text-anchor="middle" class="text">Тек оқу</text>

            <text x="240" y="410" text-anchor="middle" class="small">Алдын ала жазылған бағдарлама</text>
            <text x="240" y="430" text-anchor="middle" class="small">мен файлдарды сақтайды</text>
            <text x="240" y="450" text-anchor="middle" class="small">(өшкеннен кейін де сақталады)</text>

            <text x="480" y="335" text-anchor="middle" font-size="28" font-weight="800" fill="#5E5850">VS</text>

            <text x="720" y="160" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">RAM (ЖЕСҚ)</text>
            <text x="720" y="183" text-anchor="middle" class="small">жедел жад</text>

            <rect x="600" y="200" width="240" height="270" class="box-yellow"/>
            <text x="720" y="270" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>

            <rect x="640" y="295" width="160" height="75" fill="#ffffff" stroke="#C29E08" stroke-width="1.2" rx="10"/>
            <text x="720" y="322" text-anchor="middle" class="text">Оқу</text>
            <text x="720" y="350" text-anchor="middle" class="text">Жазу</text>

            <text x="720" y="410" text-anchor="middle" class="small">Аралық деректерді және</text>
            <text x="720" y="430" text-anchor="middle" class="small">есептеу нәтижелерін сақтайды</text>
            <text x="720" y="450" text-anchor="middle" class="small">(өшкенде жойылады)</text>
          `
        },
        {
          title: "6-қадам. I/O: сыртқы әлеммен байланыс",
          subtitle: "Пернетақта, экран, дискілер енгізу-шығару құрылғылары арқылы қосылады",
          scene: `
            <rect x="380" y="170" width="380" height="380" class="box-blue"/>
            <text x="405" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ЭЕМ</text>

            <rect x="440" y="225" width="260" height="70" class="box-blue"/>
            <text x="570" y="267" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>

            <line x1="555" y1="295" x2="555" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="585" y1="320" x2="585" y2="295" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <rect x="440" y="320" width="260" height="70" class="box-yellow"/>
            <text x="570" y="362" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>

            <line x1="555" y1="390" x2="555" y2="415" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="585" y1="415" x2="585" y2="390" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <rect x="440" y="415" width="260" height="70" class="box-gray"/>
            <text x="570" y="457" text-anchor="middle" class="text" font-weight="700" fill="#5E5850">ROM</text>

            <rect x="150" y="320" width="180" height="70" class="box-green"/>
            <text x="240" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">I/O</text>

            <line x1="330" y1="343" x2="440" y2="343" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="440" y1="368" x2="330" y2="368" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <text x="240" y="275" text-anchor="middle" class="small">Пернетақта · Тінтуір</text>
            <text x="240" y="295" text-anchor="middle" class="small">Экран · Диск · Желі</text>

            <text x="480" y="580" text-anchor="middle" class="small">Деректер I/O арқылы RAM-ға түседі, ал CPU оларды өңдейді</text>
          `
        },
        {
          title: "7-қадам. CPU RAM-ды қалай оқиды",
          subtitle: "Процессор адрес жібереді, жад деректі қайтарады",
          scene: `
            <rect x="160" y="240" width="240" height="200" class="box-blue"/>
            <text x="280" y="350" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#3576C0">CPU</text>

            <rect x="560" y="240" width="240" height="200" class="box-yellow"/>
            <text x="680" y="350" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">RAM</text>

            <line x1="400" y1="295" x2="555" y2="295" stroke="#3576C0" stroke-width="2.5" marker-end="url(#i-arrowBlue)"/>
            <text x="480" y="280" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Адрес</text>

            <line x1="560" y1="385" x2="405" y2="385" stroke="#C29E08" stroke-width="2.5" marker-end="url(#i-arrowYellow)"/>
            <text x="480" y="408" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Деректер</text>

            <text x="480" y="500" text-anchor="middle" class="text">«X адресінде жатқанды бер»  →  RAM мәнді қайтарады</text>
            <text x="480" y="525" text-anchor="middle" class="small">Осылай секундына миллиардтаған рет</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("i-title").textContent = step.title;
        $("i-subtitle").textContent = step.subtitle;
        $("i-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("i-scene").innerHTML = step.scene;
        $("i-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("i-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("i-nextBtn").addEventListener("click", nextStep);
      $("i-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

---

## 9-бөлім. Бағдарлама қайдан пайда болады

Алдымен бағдарламалаушы мәтін жазады: бұл оқуға болатын кәдімгі код. Кейін бұл мәтін машиналық нұсқауларға айналады. Одан соң жадқа жүктеледі. Содан кейін ғана жұмыс істей бастайды.

<figure class="embedded-interactive" id="section-viz-life">
  <div class="interactive-meta">Интерактив 10</div>
  <h3>Бағдарламаның өмірлік циклі: кодтан орындалуға дейін</h3>
  <p class="interactive-desc">7 қадам: бастапқы код → компиляция → дискідегі орындалатын файл → RAM-ға жүктеу → процесс → CPU процесті орындайды → толық тізбек</p>
  <div class="interactive-svg-wrap">
<svg id="viz-life" viewBox="0 0 960 680" width="100%" role="img" aria-label="Бағдарламаның өмірлік циклі">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 13px; fill: #5E5850; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                          text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                    text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="l-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="l-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="l-arrowGreen" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#73B222"/>
    </marker>
  </defs>

  <text id="l-title" x="36" y="48" class="title"></text>
  <text id="l-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="l-scene"></g>

  <text id="l-counter" x="36" y="635" class="text"></text>

  <g id="l-prevGroup">
    <rect id="l-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="l-nextGroup">
    <rect id="l-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="l-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-life");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Бастапқы код",
          subtitle: "Бағдарламалаушы бағдарлама мәтінін кәдімгі файлға жазады",
          scene: `
            <rect x="280" y="200" width="400" height="240" class="box-blue"/>
            <text x="480" y="255" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#3576C0">Source code</text>
            <text x="480" y="282" text-anchor="middle" class="small">program.c</text>

            <line x1="320" y1="305" x2="640" y2="305" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="335" class="mono">int main() {</text>
            <text x="320" y="358" class="mono">    printf("Hello!");</text>
            <text x="320" y="381" class="mono">    return 0;</text>
            <text x="320" y="404" class="mono">}</text>

            <text x="480" y="490" text-anchor="middle" class="text">Дискідегі (HDD/SSD) кәдімгі мәтіндік файл</text>
            <text x="480" y="515" text-anchor="middle" class="small">CPU бұл кодты әзірге тікелей түсінбейді</text>
          `
        },
        {
          title: "2-қадам. Компиляция",
          subtitle: "Компилятор бастапқы кодты машиналық нұсқауларға аударады",
          scene: `
            <rect x="60" y="245" width="220" height="140" class="box-blue"/>
            <text x="170" y="300" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Source code</text>
            <text x="170" y="328" text-anchor="middle" class="small">program.c</text>
            <text x="170" y="355" text-anchor="middle" class="mono">мәтін</text>

            <line x1="280" y1="315" x2="380" y2="315" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>
            <text x="330" y="300" text-anchor="middle" class="small">Compile</text>

            <rect x="380" y="245" width="200" height="140" class="box-yellow"/>
            <text x="480" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Компилятор</text>
            <text x="480" y="335" text-anchor="middle" class="small">gcc · clang ·</text>
            <text x="480" y="355" text-anchor="middle" class="small">javac · rustc</text>

            <line x1="580" y1="315" x2="680" y2="315" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>

            <rect x="680" y="245" width="220" height="140" class="box-blue"/>
            <text x="790" y="300" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Executable</text>
            <text x="790" y="328" text-anchor="middle" class="small">program.exe</text>
            <text x="790" y="355" text-anchor="middle" class="mono">01101001…</text>

            <text x="480" y="470" text-anchor="middle" class="text">Мәтіннен процессорға түсінікті нұсқауларға</text>
          `
        },
        {
          title: "3-қадам. Дискідегі орындалатын файл",
          subtitle: "Дайын бағдарлама дискіде іске қосылуын күтіп жатыр",
          scene: `
            <rect x="220" y="180" width="520" height="320" class="box-gray"/>
            <text x="245" y="210" class="text" font-size="16" font-weight="700" fill="#5E5850">HDD / SSD (диск)</text>

            <rect x="320" y="260" width="320" height="180" class="box-blue"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#3576C0">program.exe</text>
            <text x="480" y="365" text-anchor="middle" class="small">машиналық нұсқаулар</text>
            <text x="480" y="400" text-anchor="middle" class="mono">01101001 11010010 …</text>

            <text x="480" y="555" text-anchor="middle" class="text">Файл бар, бірақ әзірге ештеңе істемейді</text>
          `
        },
        {
          title: "4-қадам. Іске қосу: RAM-ға жүктеу",
          subtitle: "ОЖ бағдарламаны дискіден жедел жадқа көшіреді",
          scene: `
            <rect x="60" y="240" width="280" height="200" class="box-gray"/>
            <text x="80" y="270" class="small" fill="#5E5850">HDD</text>
            <rect x="100" y="290" width="200" height="120" class="box-blue"/>
            <text x="200" y="345" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">program.exe</text>
            <text x="200" y="375" text-anchor="middle" class="small">бастапқы файл</text>

            <line x1="350" y1="340" x2="610" y2="340" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l-arrowGray)"/>
            <text x="480" y="320" text-anchor="middle" class="text" font-weight="700">көшіру</text>
            <text x="480" y="365" text-anchor="middle" class="small">мұны ОЖ істейді</text>

            <rect x="620" y="240" width="280" height="200" class="box-yellow"/>
            <text x="640" y="270" class="small" fill="#C29E08">RAM</text>
            <rect x="660" y="290" width="200" height="120" class="box-yellow"/>
            <text x="760" y="345" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">бағдарлама көшірмесі</text>
            <text x="760" y="375" text-anchor="middle" class="small">жадта</text>

            <text x="480" y="510" text-anchor="middle" class="text">Бағдарлама RAM-да болуы керек: CPU оны сол жерден ең жылдам оқиды</text>
          `
        },
        {
          title: "5-қадам. Процесс",
          subtitle: "Бағдарламаның іске қосылған данасы процесс деп аталады",
          scene: `
            <rect x="180" y="180" width="600" height="320" class="box-yellow"/>
            <text x="200" y="210" class="text" font-size="16" font-weight="700" fill="#C29E08">RAM</text>

            <rect x="280" y="240" width="400" height="220" class="box-green"/>
            <text x="480" y="290" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#73B222">Процесс</text>

            <line x1="310" y1="310" x2="650" y2="310" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="340" class="small">• бағдарлама коды (нұсқаулар)</text>
            <text x="320" y="365" class="small">• деректер мен айнымалылар</text>
            <text x="320" y="390" class="small">• функция шақырулары стегі</text>
            <text x="320" y="415" class="small">• ағымдағы күйі (регистрлер, санауыш)</text>

            <text x="480" y="540" text-anchor="middle" class="text">Бір program.exe файлы → көп процесс іске қосуға болады</text>
          `
        },
        {
          title: "6-қадам. CPU процесті орындайды",
          subtitle: "Процессор нұсқауларды RAM-нан оқып, бірінен соң бірін орындайды",
          scene: `
            <rect x="80" y="230" width="240" height="220" class="box-blue"/>
            <text x="200" y="345" text-anchor="middle" class="text" font-size="24" font-weight="800" fill="#3576C0">CPU</text>

            <rect x="440" y="200" width="440" height="280" class="box-yellow"/>
            <text x="460" y="230" class="small" fill="#C29E08">RAM</text>
            <rect x="500" y="245" width="340" height="220" class="box-green"/>
            <text x="670" y="295" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Процесс</text>
            <text x="670" y="335" text-anchor="middle" class="mono">1-нұсқау</text>
            <text x="670" y="360" text-anchor="middle" class="mono">2-нұсқау</text>
            <text x="670" y="385" text-anchor="middle" class="mono">3-нұсқау</text>
            <text x="670" y="410" text-anchor="middle" class="mono">…</text>

            <line x1="500" y1="320" x2="325" y2="320" stroke="#73B222" stroke-width="2.5" marker-end="url(#l-arrowGreen)"/>
            <text x="412" y="305" text-anchor="middle" class="small" fill="#73B222">нұсқауды оқиды</text>

            <line x1="325" y1="380" x2="500" y2="380" stroke="#3576C0" stroke-width="2.5" marker-end="url(#l-arrowBlue)"/>
            <text x="412" y="400" text-anchor="middle" class="small" fill="#3576C0">нәтижені жазады</text>

            <text x="480" y="540" text-anchor="middle" class="text">«Оқу → орындау → жазу» циклі миллиардтаған рет қайталанады</text>
          `
        },
        {
          title: "7-қадам. Бүкіл жол: мәтіннен жұмысқа дейін",
          subtitle: "Бастапқы кодты жұмыс істейтін бағдарламаға айналдыратын толық тізбек",
          scene: `
            <rect x="40" y="230" width="150" height="110" class="box-blue"/>
            <text x="115" y="275" text-anchor="middle" class="small" fill="#3576C0">Source</text>
            <text x="115" y="293" text-anchor="middle" class="small" fill="#3576C0">code</text>
            <text x="115" y="322" text-anchor="middle" class="small">HDD</text>

            <line x1="190" y1="285" x2="225" y2="285" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>
            <text x="207" y="270" text-anchor="middle" class="small">compile</text>

            <rect x="225" y="230" width="150" height="110" class="box-blue"/>
            <text x="300" y="275" text-anchor="middle" class="small" fill="#3576C0">Executable</text>
            <text x="300" y="293" text-anchor="middle" class="small" fill="#3576C0">code</text>
            <text x="300" y="322" text-anchor="middle" class="small">HDD</text>

            <line x1="375" y1="285" x2="410" y2="285" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>
            <text x="392" y="270" text-anchor="middle" class="small">execute</text>

            <rect x="410" y="230" width="150" height="110" class="box-yellow"/>
            <text x="485" y="285" text-anchor="middle" class="small" fill="#C29E08">Process</text>
            <text x="485" y="322" text-anchor="middle" class="small">RAM</text>

            <line x1="560" y1="285" x2="595" y2="285" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>

            <rect x="595" y="230" width="150" height="110" class="box-blue"/>
            <text x="670" y="290" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Процессор</text>
            <text x="670" y="320" text-anchor="middle" class="small">жабдық</text>

            <line x1="745" y1="285" x2="780" y2="285" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>

            <rect x="780" y="230" width="140" height="110" class="box-green"/>
            <text x="850" y="280" text-anchor="middle" class="small" fill="#73B222">Нәтиже</text>
            <text x="850" y="298" text-anchor="middle" class="small" fill="#73B222">шығады:</text>
            <text x="850" y="322" text-anchor="middle" class="small">экран · файл</text>

            <text x="480" y="430" text-anchor="middle" class="text">Мәтін → машиналық код → жадтағы процесс → орындау → нәтиже</text>
            <text x="480" y="475" text-anchor="middle" class="small">Бағдарламаны іске қосқан сайын осы тізбек түгел орындалады</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l-title").textContent = step.title;
        $("l-subtitle").textContent = step.subtitle;
        $("l-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("l-scene").innerHTML = step.scene;
        $("l-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("l-nextBtn").addEventListener("click", nextStep);
      $("l-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Бағдарлама жадта байттар жиыны болып сақталады. CPU оларды бірінен соң бірін оқып, орындайды.

Мәтін бұл байттарға нақты қалай айналады? Ол үшін бағдарламалау тілдерін қарайық.

---

## 10-бөлім. Бағдарламалау тілдері және машиналық код

Процессор тек машиналық кодты түсінеді: бұл нөлдер мен бірлердің тізбегі. Адамның нөлдер мен бірлермен жазғысы келмейді (жазуы керек те емес). Сондықтан адамға түсінікті бағдарламалау тілдері және оларды процессорға түсінікті кодқа аударатын құралдар ойлап табылды.

Мұндай құралдың екі түрі бар: <strong>компиляторлар</strong> және <strong>интерпретаторлар</strong>. Олардың айырмашылығы аударманың қашан жасалатынында. Бірақ алдымен аударма не үшін керек екенін көрейік.

<figure class="embedded-interactive" id="section-viz-lang1">
  <div class="interactive-meta">Интерактив 11</div>
  <h3>Бағдарламалау тілдері және машиналық код</h3>
  <p class="interactive-desc">7 қадам: жоғары деңгейлі код → машиналық код → олардың арасындағы алшақтық → аударманың екі тәсілі → әртүрлі процессор, әртүрлі ISA → бірнеше архитектураға бір тіл → толық көрініс</p>
  <div class="interactive-svg-wrap">
<svg id="viz-lang1" viewBox="0 0 960 680" width="100%" role="img" aria-label="Бағдарламалау тілдері және машиналық код">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                           text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                     text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="l1-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="l1-arrowYellow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C29E08"/>
    </marker>
    <marker id="l1-arrowRed" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text id="l1-title" x="36" y="48" class="title"></text>
  <text id="l1-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="l1-scene"></g>

  <text id="l1-counter" x="36" y="635" class="text"></text>

  <g id="l1-prevGroup">
    <rect id="l1-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="l1-nextGroup">
    <rect id="l1-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="l1-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-lang1");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Адам не көреді",
          subtitle: "Бағдарламалаушы түсінікті жоғары деңгейлі тілде жазады",
          scene: `
            <rect x="240" y="220" width="480" height="180" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Жоғары деңгейлі код</text>
            <line x1="280" y1="285" x2="680" y2="285" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="325" text-anchor="middle" class="mono">print('Hello world')</text>
            <text x="480" y="355" text-anchor="middle" class="small">кәдімгі мәтіндей оқылады</text>

            <text x="480" y="465" text-anchor="middle" class="text">Python, C/C++, Java, JavaScript, Rust…</text>
            <text x="480" y="495" text-anchor="middle" class="small">Кез келген заманауи бағдарламалау тілі</text>
          `
        },
        {
          title: "2-қадам. Процессор не түсінеді",
          subtitle: "CPU тек екілік нұсқауларды оқиды: нөлдер мен бірлер",
          scene: `
            <rect x="240" y="220" width="480" height="180" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Машиналық код</text>
            <line x1="280" y1="285" x2="680" y2="285" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="320" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="480" y="345" text-anchor="middle" class="mono">11010010 00010100</text>
            <text x="480" y="375" text-anchor="middle" class="small">тек CPU-ға түсінікті бірлер мен нөлдер</text>

            <text x="480" y="465" text-anchor="middle" class="text">Процессордың «тілі» осы</text>
            <text x="480" y="495" text-anchor="middle" class="small">Әр нұсқау бір қарапайым әрекет жасайды: қосу, көшіру, салыстыру</text>
          `
        },
        {
          title: "3-қадам. Олардың арасында алшақтық бар",
          subtitle: "Адамға нөлдермен жазу ыңғайсыз, ал CPU мәтінді түсінбейді",
          scene: `
            <rect x="40" y="240" width="280" height="160" class="box-blue"/>
            <text x="180" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Адам</text>
            <text x="180" y="325" text-anchor="middle" class="mono">print('Hello')</text>
            <text x="180" y="370" text-anchor="middle" class="small">түсінікті мәтін жазады</text>

            <text x="480" y="285" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#C30B0A">бір-бірін</text>
            <text x="480" y="315" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#C30B0A">түсінбейді</text>
            <text x="480" y="365" text-anchor="middle" font-size="48" font-weight="800" fill="#C30B0A">↔</text>

            <rect x="640" y="240" width="280" height="160" class="box-blue"/>
            <text x="780" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <text x="780" y="325" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="780" y="370" text-anchor="middle" class="small">тек биттерді түсінеді</text>

            <text x="480" y="495" text-anchor="middle" class="text">Аудармашы керек</text>
          `
        },
        {
          title: "4-қадам. Аударманың екі тәсілі",
          subtitle: "Компилятор мен интерпретатор: кодты CPU нұсқауларына айналдырудың екі стратегиясы",
          scene: `
            <rect x="380" y="140" width="200" height="80" class="box-blue"/>
            <text x="480" y="187" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Жоғары деңгейлі код</text>

            <line x1="420" y1="220" x2="290" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="540" y1="220" x2="670" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <rect x="80" y="290" width="280" height="140" class="box-yellow"/>
            <text x="220" y="335" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Компилятор</text>
            <text x="220" y="365" text-anchor="middle" class="small">бүкіл бағдарламаны</text>
            <text x="220" y="385" text-anchor="middle" class="small">бірден, бір рет аударады</text>
            <text x="220" y="412" text-anchor="middle" class="small">C, C++, Rust, Go</text>

            <rect x="600" y="290" width="280" height="140" class="box-yellow"/>
            <text x="740" y="335" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Интерпретатор</text>
            <text x="740" y="365" text-anchor="middle" class="small">жолма-жол</text>
            <text x="740" y="385" text-anchor="middle" class="small">оқып, орындайды</text>
            <text x="740" y="412" text-anchor="middle" class="small">Python, Ruby, JavaScript</text>

            <line x1="220" y1="430" x2="380" y2="490" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="740" y1="430" x2="580" y2="490" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <rect x="360" y="500" width="240" height="60" class="box-blue"/>
            <text x="480" y="538" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Машиналық код</text>
          `
        },
        {
          title: "5-қадам. Әр процессордың өз «тілі» бар",
          subtitle: "x86 мен ARM бір-бірінің нұсқауларын түсінбейді, орыс тілі мен жапон тілі сияқты",
          scene: `
            <rect x="60" y="200" width="240" height="160" class="box-blue"/>
            <text x="180" y="245" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Intel x86</text>
            <text x="180" y="280" text-anchor="middle" class="small">десктоптар, ноутбуктер,</text>
            <text x="180" y="300" text-anchor="middle" class="small">серверлер</text>
            <text x="180" y="335" text-anchor="middle" class="mono">mov eax, 5</text>

            <rect x="360" y="200" width="240" height="160" class="box-blue"/>
            <text x="480" y="245" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">ARM</text>
            <text x="480" y="280" text-anchor="middle" class="small">смартфондар,</text>
            <text x="480" y="300" text-anchor="middle" class="small">Apple Silicon, IoT</text>
            <text x="480" y="335" text-anchor="middle" class="mono">mov r0, #5</text>

            <rect x="660" y="200" width="240" height="160" class="box-blue"/>
            <text x="780" y="245" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">MIPS / RISC-V</text>
            <text x="780" y="280" text-anchor="middle" class="small">кіріктірілген</text>
            <text x="780" y="300" text-anchor="middle" class="small">электроника</text>
            <text x="780" y="335" text-anchor="middle" class="mono">li $t0, 5</text>

            <text x="480" y="430" text-anchor="middle" class="text">«Регистрге 5 сал» деген бір операция, бірақ үш түрлі команда</text>
            <text x="480" y="460" text-anchor="middle" class="small">Әр архитектураның өз командалар жүйесі бар</text>
          `
        },
        {
          title: "6-қадам. Бір тіл, көп процессор",
          subtitle: "Python барлық жерде жұмыс істеуі үшін әр архитектураға өз «аудармасы» керек",
          scene: `
            <rect x="380" y="160" width="200" height="80" class="box-green"/>
            <text x="480" y="207" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#73B222">Python</text>

            <rect x="380" y="295" width="200" height="80" class="box-yellow"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">аудармашы</text>
            <text x="480" y="355" text-anchor="middle" class="small">әр платформаға бөлек</text>

            <line x1="480" y1="240" x2="480" y2="290" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <line x1="420" y1="375" x2="220" y2="450" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="480" y1="375" x2="480" y2="450" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="540" y1="375" x2="740" y2="450" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <rect x="100" y="460" width="240" height="80" class="box-blue"/>
            <text x="220" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">x86</text>
            <text x="220" y="525" text-anchor="middle" class="small">Intel машиналық коды</text>

            <rect x="360" y="460" width="240" height="80" class="box-blue"/>
            <text x="480" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">ARM</text>
            <text x="480" y="525" text-anchor="middle" class="small">ARM машиналық коды</text>

            <rect x="620" y="460" width="240" height="80" class="box-blue"/>
            <text x="740" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">MIPS</text>
            <text x="740" y="525" text-anchor="middle" class="small">MIPS машиналық коды</text>
          `
        },
        {
          title: "7-қадам. Толық көрініс",
          subtitle: "Жоғары деңгейлі код → аудармашы → машиналық код → процессор орындайды",
          scene: `
            <rect x="60" y="240" width="180" height="100" class="box-green"/>
            <text x="150" y="285" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Бағдарлама</text>
            <text x="150" y="312" text-anchor="middle" class="small">print('Hello')</text>

            <line x1="240" y1="290" x2="290" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#l1-arrowGray)"/>

            <rect x="290" y="240" width="220" height="100" class="box-yellow"/>
            <text x="400" y="282" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Компилятор немесе</text>
            <text x="400" y="308" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">интерпретатор</text>

            <line x1="510" y1="290" x2="560" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#l1-arrowGray)"/>

            <rect x="560" y="240" width="200" height="100" class="box-blue"/>
            <text x="660" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Машиналық код</text>
            <text x="660" y="312" text-anchor="middle" class="mono">10110000…</text>

            <line x1="760" y1="290" x2="810" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#l1-arrowGray)"/>

            <rect x="810" y="240" width="120" height="100" class="box-blue"/>
            <text x="870" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <text x="870" y="312" text-anchor="middle" class="small">орындаушы</text>

            <text x="480" y="430" text-anchor="middle" class="text">Әрі қарай аударманың осы екі стратегиясын толығырақ қараймыз</text>
            <text x="480" y="460" text-anchor="middle" class="small">алдымен компилятор, кейін интерпретатор</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l1-title").textContent = step.title;
        $("l1-subtitle").textContent = step.subtitle;
        $("l1-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("l1-scene").innerHTML = step.scene;
        $("l1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("l1-nextBtn").addEventListener("click", nextStep);
      $("l1-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Енді компилятор туралы толығырақ.

<figure class="embedded-interactive" id="section-viz-lang2">
  <div class="interactive-meta">Интерактив 12</div>
  <h3>Компилятор: бәрін алдын ала аударамыз</h3>
  <p class="interactive-desc">6 қадам: бағдарламалаушы бастапқы кодты жазады → компилятор файлды тұтас өңдейді → нәтиже: орындалатын файл → деректермен іске қосу → артықшылықтары → платформалар мәселесі</p>
  <div class="interactive-svg-wrap">
<svg id="viz-lang2" viewBox="0 0 960 680" width="100%" role="img" aria-label="Компилятор қалай жұмыс істейді">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                           text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                     text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="l2-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="l2-arrowGreen" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#73B222"/>
    </marker>
  </defs>

  <text id="l2-title" x="36" y="48" class="title"></text>
  <text id="l2-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="l2-scene"></g>

  <text id="l2-counter" x="36" y="635" class="text"></text>

  <g id="l2-prevGroup">
    <rect id="l2-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="l2-nextGroup">
    <rect id="l2-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="l2-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-lang2");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Бағдарламалаушы бастапқы кодты жазады",
          subtitle: "C, C++, Rust, Go сияқты тілдердегі бағдарламасы бар мәтіндік файл",
          scene: `
            <rect x="280" y="220" width="400" height="220" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Бастапқы код</text>
            <text x="480" y="287" text-anchor="middle" class="small">program.c файлы</text>
            <line x1="320" y1="305" x2="640" y2="305" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="335" class="mono">int main() {</text>
            <text x="320" y="360" class="mono">    printf("Hello!");</text>
            <text x="320" y="385" class="mono">    return 0;</text>
            <text x="320" y="410" class="mono">}</text>

            <text x="480" y="500" text-anchor="middle" class="text">Бұл кәдімгі мәтін: CPU оны әзірге орындай алмайды</text>
          `
        },
        {
          title: "2-қадам. Компилятор бүкіл файлды бірден өңдейді",
          subtitle: "Бүкіл бағдарламаны бір өтуде тұтас аударады",
          scene: `
            <rect x="60" y="270" width="240" height="120" class="box-blue"/>
            <text x="180" y="315" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Бастапқы код</text>
            <text x="180" y="345" text-anchor="middle" class="mono">program.c</text>
            <text x="180" y="370" text-anchor="middle" class="small">бүкіл файл кіріске</text>

            <line x1="300" y1="330" x2="360" y2="330" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="360" y="270" width="240" height="120" class="box-yellow"/>
            <text x="480" y="315" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Компилятор</text>
            <text x="480" y="345" text-anchor="middle" class="small">gcc · clang ·</text>
            <text x="480" y="365" text-anchor="middle" class="small">rustc · javac</text>

            <line x1="600" y1="330" x2="660" y2="330" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="660" y="270" width="240" height="120" class="box-green"/>
            <text x="780" y="315" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Машиналық код</text>
            <text x="780" y="345" text-anchor="middle" class="mono">program.exe</text>
            <text x="780" y="370" text-anchor="middle" class="small">дайын файл</text>

            <text x="480" y="465" text-anchor="middle" class="text">Бір рет іске қосу → толық аударылған бір файл</text>
            <text x="480" y="495" text-anchor="middle" class="small">кодта қате болса, компилятор .exe шығармайды</text>
          `
        },
        {
          title: "3-қадам. Нәтиже: орындалатын файл",
          subtitle: ".exe дискіде жатыр, іске қосуға дайын, енді компилятор керек емес",
          scene: `
            <rect x="220" y="180" width="520" height="320" class="box-gray"/>
            <text x="245" y="210" class="text" font-size="16" font-weight="700" fill="#5E5850">Диск (HDD / SSD)</text>

            <rect x="320" y="260" width="320" height="200" class="box-green"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#73B222">program.exe</text>
            <text x="480" y="365" text-anchor="middle" class="small">CPU машиналық нұсқаулары</text>
            <text x="480" y="400" text-anchor="middle" class="mono">10110000 01100001 11010010…</text>
            <text x="480" y="430" text-anchor="middle" class="small">файл толық дербес</text>

            <text x="480" y="555" text-anchor="middle" class="text">Қанша рет болса да іске қосуға болады: компилятор енді қатыспайды</text>
          `
        },
        {
          title: "4-қадам. Іске қосу: деректер + .exe → нәтиже",
          subtitle: "Бағдарлама кіріс деректерін алып, нәтиже шығарады",
          scene: `
            <rect x="60" y="280" width="180" height="80" class="box-blue"/>
            <text x="150" y="318" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Деректер</text>
            <text x="150" y="343" text-anchor="middle" class="small">пайдаланушы енгізеді</text>

            <line x1="240" y1="320" x2="340" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="340" y="260" width="280" height="120" class="box-green"/>
            <text x="480" y="305" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program.exe</text>
            <text x="480" y="333" text-anchor="middle" class="small">машиналық код</text>
            <text x="480" y="358" text-anchor="middle" class="small">CPU орындайды</text>

            <line x1="620" y1="320" x2="720" y2="320" stroke="#73B222" stroke-width="2.5" marker-end="url(#l2-arrowGreen)"/>

            <rect x="720" y="280" width="180" height="80" class="box-green"/>
            <text x="810" y="318" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Нәтиже</text>
            <text x="810" y="343" text-anchor="middle" class="small">бағдарлама шығысы</text>

            <text x="480" y="460" text-anchor="middle" class="text">.exe ішінде тек CPU нұсқаулары бар, іске қосқанда ешқандай «аудармашы» жоқ,</text>
            <text x="480" y="490" text-anchor="middle" class="small">сондықтан компиляцияланған бағдарламалар өте жылдам жұмыс істейді</text>
          `
        },
        {
          title: "5-қадам. Компиляцияның артықшылықтары",
          subtitle: "Басты артықшылықтары: жылдамдық пен бақылау",
          scene: `
            <rect x="80" y="180" width="380" height="120" class="box-green"/>
            <text x="270" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Бірден жылдам</text>
            <text x="270" y="250" text-anchor="middle" class="small">аударма алдын ала жасалған</text>
            <text x="270" y="275" text-anchor="middle" class="small">CPU нұсқауларды бірден орындайды</text>

            <rect x="500" y="180" width="380" height="120" class="box-green"/>
            <text x="690" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Жақсы оңтайландыруға болады</text>
            <text x="690" y="250" text-anchor="middle" class="small">компилятор бүкіл кодты көреді</text>
            <text x="690" y="275" text-anchor="middle" class="small">және жинау кезінде ықшамдайды</text>

            <rect x="80" y="330" width="380" height="120" class="box-green"/>
            <text x="270" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Қателер алдын ала көрінеді</text>
            <text x="270" y="400" text-anchor="middle" class="small">қате терілген сөздер мен қате типтер</text>
            <text x="270" y="425" text-anchor="middle" class="small">іске қоспай тұрып табылады</text>

            <rect x="500" y="330" width="380" height="120" class="box-green"/>
            <text x="690" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Дайын өнім</text>
            <text x="690" y="400" text-anchor="middle" class="small">пайдаланушыға .exe жеткілікті</text>
            <text x="690" y="425" text-anchor="middle" class="small">(бастапқы код керек емес)</text>

            <text x="480" y="510" text-anchor="middle" class="small">Сондықтан ойындар, операциялық жүйелер, драйверлер компиляцияланатын тілдерде жазылады</text>
          `
        },
        {
          title: "6-қадам. Кемшілігі: әр платформаға жаңа .exe",
          subtitle: "x86 үшін компиляцияланған файл ARM-да немесе MIPS-те іске қосылмайды",
          scene: `
            <rect x="380" y="120" width="200" height="80" class="box-blue"/>
            <text x="480" y="167" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">program.c</text>

            <line x1="430" y1="200" x2="220" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="480" y1="200" x2="480" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="530" y1="200" x2="740" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="100" y="290" width="240" height="100" class="box-yellow"/>
            <text x="220" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">x86 компиляторы</text>
            <text x="220" y="365" text-anchor="middle" class="small">Intel үшін жинайды</text>

            <rect x="360" y="290" width="240" height="100" class="box-yellow"/>
            <text x="480" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">ARM компиляторы</text>
            <text x="480" y="365" text-anchor="middle" class="small">ARM үшін жинайды</text>

            <rect x="620" y="290" width="240" height="100" class="box-yellow"/>
            <text x="740" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">MIPS компиляторы</text>
            <text x="740" y="365" text-anchor="middle" class="small">MIPS үшін жинайды</text>

            <line x1="220" y1="390" x2="220" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="480" y1="390" x2="480" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="740" y1="390" x2="740" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="100" y="440" width="240" height="70" class="box-green"/>
            <text x="220" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program_x86.exe</text>

            <rect x="360" y="440" width="240" height="70" class="box-green"/>
            <text x="480" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program_arm.exe</text>

            <rect x="620" y="440" width="240" height="70" class="box-green"/>
            <text x="740" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program_mips.exe</text>

            <text x="480" y="560" text-anchor="middle" class="small">Сондықтан бағдарлама жүктегенде жиі сұрайды: «Mac (Intel) әлде Mac (Apple Silicon)?»</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l2-title").textContent = step.title;
        $("l2-subtitle").textContent = step.subtitle;
        $("l2-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("l2-scene").innerHTML = step.scene;
        $("l2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("l2-nextBtn").addEventListener("click", nextStep);
      $("l2-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Енді интерпретатор туралы.

<figure class="embedded-interactive" id="section-viz-lang3">
  <div class="interactive-meta">Интерактив 13</div>
  <h3>Интерпретатор: жұмыс барысында аударамыз</h3>
  <p class="interactive-desc">7 қадам: жинаусыз скрипт → жолма-жол оқу → әр жолды орындау → Python іші (source → байт-код → машиналық код) → тасымалдану → артықшылықтары мен кемшіліктері → компилятормен салыстыру</p>
  <div class="interactive-svg-wrap">
<svg id="viz-lang3" viewBox="0 0 960 680" width="100%" role="img" aria-label="Интерпретатор қалай жұмыс істейді">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                           text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                     text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="l3-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="l3-arrowYellow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text id="l3-title" x="36" y="48" class="title"></text>
  <text id="l3-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="l3-scene"></g>

  <text id="l3-counter" x="36" y="635" class="text"></text>

  <g id="l3-prevGroup">
    <rect id="l3-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="l3-nextGroup">
    <rect id="l3-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="l3-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-lang3");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Python скрипті: бөлек жинаусыз",
          subtitle: "Кәдімгі .py мәтіндік файлы, ешқандай .exe жасалмайды",
          scene: `
            <rect x="280" y="220" width="400" height="220" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Python скрипті</text>
            <text x="480" y="287" text-anchor="middle" class="small">script.py файлы</text>
            <line x1="320" y1="305" x2="640" y2="305" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="335" class="mono">x = 5</text>
            <text x="320" y="360" class="mono">y = int(input())</text>
            <text x="320" y="385" class="mono">print(x + y)</text>

            <text x="480" y="490" text-anchor="middle" class="text">Мына командамен іске қосамыз: python script.py</text>
            <text x="480" y="515" text-anchor="middle" class="small">компиляция кезеңі мүлде жоқ. Әрі қарай не болады?</text>
          `
        },
        {
          title: "2-қадам. Интерпретатор жолма-жол оқиды",
          subtitle: "Бағдарламаны арнайы бағдарлама талдайды: ол Python-ның өзі",
          scene: `
            <rect x="60" y="180" width="280" height="320" class="box-blue"/>
            <text x="200" y="210" text-anchor="middle" class="small" fill="#3576C0">script.py</text>

            <rect x="100" y="230" width="200" height="50" class="box-blue" stroke-width="2.5"/>
            <text x="200" y="261" text-anchor="middle" class="mono">x = 5</text>

            <rect x="100" y="295" width="200" height="50" fill="#ffffff" stroke="#3576C0" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="200" y="326" text-anchor="middle" class="mono">y = int(input())</text>

            <rect x="100" y="360" width="200" height="50" fill="#ffffff" stroke="#3576C0" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="200" y="391" text-anchor="middle" class="mono">print(x + y)</text>

            <line x1="340" y1="255" x2="540" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>
            <text x="445" y="275" text-anchor="middle" class="small">қазір бірінші</text>
            <text x="445" y="293" text-anchor="middle" class="small">жолды оқып тұр</text>

            <rect x="540" y="280" width="320" height="120" class="box-yellow"/>
            <text x="700" y="320" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">Интерпретатор</text>
            <text x="700" y="350" text-anchor="middle" class="small">python.exe бағдарламасы</text>
            <text x="700" y="375" text-anchor="middle" class="small">өзі алдын ала жазылып, жиналған</text>
          `
        },
        {
          title: "3-қадам. Әр жолды бірден орындайды",
          subtitle: "Бір жолды аударды → орындады → келесіге көшті",
          scene: `
            <rect x="80" y="170" width="800" height="340" class="box-yellow"/>
            <text x="100" y="200" class="small" fill="#C29E08">Интерпретатор: цикл</text>

            <rect x="120" y="240" width="180" height="80" class="box-blue"/>
            <text x="210" y="278" text-anchor="middle" class="small" fill="#3576C0">жолды оқиды</text>
            <text x="210" y="300" text-anchor="middle" class="mono">x = 5</text>

            <line x1="305" y1="280" x2="345" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="345" y="240" width="180" height="80" class="box-yellow"/>
            <text x="435" y="278" text-anchor="middle" class="small" fill="#C29E08">аударады:</text>
            <text x="435" y="300" text-anchor="middle" class="small" fill="#C29E08">нұсқауларға</text>

            <line x1="530" y1="280" x2="570" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="570" y="240" width="180" height="80" class="box-green"/>
            <text x="660" y="278" text-anchor="middle" class="small" fill="#73B222">CPU осы нұсқауды</text>
            <text x="660" y="300" text-anchor="middle" class="small" fill="#73B222">орындайды</text>

            <line x1="755" y1="280" x2="830" y2="280" stroke="#5E5850" stroke-width="2"/>
            <line x1="830" y1="280" x2="830" y2="360" stroke="#5E5850" stroke-width="2"/>
            <line x1="830" y1="360" x2="210" y2="360" stroke="#5E5850" stroke-width="2"/>
            <line x1="210" y1="360" x2="210" y2="325" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>
            <text x="520" y="385" text-anchor="middle" class="small">келесі жол…</text>

            <text x="480" y="475" text-anchor="middle" class="text">Бағдарлама жұмыс істеп тұрғанда интерпретатор да үнемі жұмыс істейді</text>
          `
        },
        {
          title: "4-қадам. Python іші: source → байт-код → машиналық код",
          subtitle: "Нақты Python тиімділік үшін екі кезеңмен жұмыс істейді",
          scene: `
            <rect x="320" y="130" width="320" height="80" class="box-blue"/>
            <text x="480" y="172" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">script.py</text>
            <text x="480" y="195" text-anchor="middle" class="mono">print('Hello world')</text>

            <line x1="480" y1="210" x2="480" y2="245" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="320" y="245" width="320" height="65" class="box-yellow"/>
            <text x="480" y="282" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Python интерпретаторы</text>

            <line x1="480" y1="310" x2="480" y2="345" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="320" y="345" width="320" height="80" class="box-yellow"/>
            <text x="480" y="378" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Байт-код</text>
            <text x="480" y="402" text-anchor="middle" class="mono">BB 11 01 B9 0D 00 B4</text>

            <line x1="480" y1="425" x2="480" y2="460" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="320" y="460" width="320" height="80" class="box-green"/>
            <text x="480" y="493" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Машиналық код</text>
            <text x="480" y="517" text-anchor="middle" class="mono">00101101 10010101…</text>

            <text x="100" y="285" class="small">1-кезең:</text>
            <text x="100" y="305" class="small">аралық</text>
            <text x="100" y="325" class="small">форматқа</text>

            <text x="780" y="455" class="small">2-кезең:</text>
            <text x="780" y="475" class="small">нұсқауларға</text>
            <text x="780" y="495" class="small">нақты CPU үшін</text>
          `
        },
        {
          title: "5-қадам. Кез келген процессорда бір скрипт",
          subtitle: "Платформада интерпретатор болса, скрипт өзгеріссіз іске қосылады",
          scene: `
            <rect x="380" y="140" width="200" height="80" class="box-blue"/>
            <text x="480" y="187" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">script.py</text>

            <line x1="420" y1="220" x2="200" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="480" y1="220" x2="480" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="540" y1="220" x2="760" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>

            <rect x="60" y="290" width="280" height="100" class="box-yellow"/>
            <text x="200" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">x86 үшін Python</text>
            <text x="200" y="362" text-anchor="middle" class="small">Intel үшін жиналған</text>

            <rect x="340" y="290" width="280" height="100" class="box-yellow"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">ARM үшін Python</text>
            <text x="480" y="362" text-anchor="middle" class="small">ARM үшін жиналған</text>

            <rect x="620" y="290" width="280" height="100" class="box-yellow"/>
            <text x="760" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">MIPS үшін Python</text>
            <text x="760" y="362" text-anchor="middle" class="small">MIPS үшін жиналған</text>

            <line x1="200" y1="390" x2="200" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="480" y1="390" x2="480" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="760" y1="390" x2="760" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>

            <rect x="60" y="440" width="280" height="70" class="box-green"/>
            <text x="200" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">нәтиже бірдей</text>

            <rect x="340" y="440" width="280" height="70" class="box-green"/>
            <text x="480" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">нәтиже бірдей</text>

            <rect x="620" y="440" width="280" height="70" class="box-green"/>
            <text x="760" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">нәтиже бірдей</text>

            <text x="480" y="560" text-anchor="middle" class="small">Скрипт біреу, тек интерпретаторлар әртүрлі. Оларды тіл авторлары жазады</text>
          `
        },
        {
          title: "6-қадам. Интерпретатордың артықшылықтары мен кемшіліктері",
          subtitle: "Орындалу жылдамдығының есебінен жазуға ыңғайлы",
          scene: `
            <text x="240" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#73B222">Артықшылықтары</text>
            <text x="720" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C30B0A">Кемшіліктері</text>

            <rect x="60" y="180" width="360" height="80" class="box-green"/>
            <text x="240" y="215" text-anchor="middle" class="text" font-weight="700">Бір скрипт барлық жерде істейді</text>
            <text x="240" y="240" text-anchor="middle" class="small">тілдің интерпретаторы бар жерде</text>

            <rect x="540" y="180" width="360" height="80" class="box-red"/>
            <text x="720" y="215" text-anchor="middle" class="text" font-weight="700">Басынан баяуырақ</text>
            <text x="720" y="240" text-anchor="middle" class="small">аударма жұмыс кезінде жүреді</text>

            <rect x="60" y="280" width="360" height="80" class="box-green"/>
            <text x="240" y="315" text-anchor="middle" class="text" font-weight="700">Тез өзгертіп, сынап көруге болады</text>
            <text x="240" y="340" text-anchor="middle" class="small">файлды сақтап, бірден іске қостың</text>

            <rect x="540" y="280" width="360" height="80" class="box-red"/>
            <text x="720" y="315" text-anchor="middle" class="text" font-weight="700">Пайдаланушыға интерпретатор керек</text>
            <text x="720" y="340" text-anchor="middle" class="small">.py өздігінен іске қосылмайды</text>

            <rect x="60" y="380" width="360" height="80" class="box-green"/>
            <text x="240" y="415" text-anchor="middle" class="text" font-weight="700">«Бойлерплейт» аз</text>
            <text x="240" y="440" text-anchor="middle" class="small">типтер, тақырып файлдары, жинау керек емес</text>

            <rect x="540" y="380" width="360" height="80" class="box-red"/>
            <text x="720" y="415" text-anchor="middle" class="text" font-weight="700">Қате тек интерпретатор</text>
            <text x="720" y="440" text-anchor="middle" class="small">оған жеткен сәтте көрінеді</text>

            <text x="480" y="525" text-anchor="middle" class="small">Сондықтан Python мен JavaScript-ті тез бастауға болатыны үшін жақсы көреді, ал C++ жылдамдық үшін таңдалады</text>
          `
        },
        {
          title: "7-қадам. Компилятор және интерпретатор",
          subtitle: "Басты айырмашылық: аударма қашан жасалады",
          scene: `
            <text x="240" y="155" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">Компилятор</text>
            <text x="720" y="155" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">Интерпретатор</text>

            <line x1="480" y1="170" x2="480" y2="520" stroke="#e0e0e0" stroke-width="1"/>

            <rect x="60" y="190" width="360" height="80" class="box-yellow"/>
            <text x="240" y="225" text-anchor="middle" class="text" font-weight="700">БҮКІЛ бағдарламаны аударады</text>
            <text x="240" y="248" text-anchor="middle" class="text" font-weight="700">бір рет, алдын ала</text>

            <rect x="540" y="190" width="360" height="80" class="box-yellow"/>
            <text x="720" y="225" text-anchor="middle" class="text" font-weight="700">БІР-БІР жолдан аударады</text>
            <text x="720" y="248" text-anchor="middle" class="text" font-weight="700">тікелей жұмыс кезінде</text>

            <rect x="60" y="290" width="360" height="80" class="box-green"/>
            <text x="240" y="325" text-anchor="middle" class="text">.exe жасайды</text>
            <text x="240" y="350" text-anchor="middle" class="small">дербес файл</text>

            <rect x="540" y="290" width="360" height="80" class="box-green"/>
            <text x="720" y="325" text-anchor="middle" class="text">.exe жасамайды</text>
            <text x="720" y="350" text-anchor="middle" class="small">интерпретатордың өзі керек</text>

            <rect x="60" y="390" width="360" height="80" class="box-blue"/>
            <text x="240" y="425" text-anchor="middle" class="text">Жылдам, бірақ жинау «ауыр»</text>
            <text x="240" y="450" text-anchor="middle" class="small">C, C++, Rust, Go</text>

            <rect x="540" y="390" width="360" height="80" class="box-blue"/>
            <text x="720" y="425" text-anchor="middle" class="text">Баяуырақ, бірақ жазу оңай</text>
            <text x="720" y="450" text-anchor="middle" class="small">Python, Ruby, JavaScript, PHP</text>

            <text x="480" y="555" text-anchor="middle" class="small">Қазіргі тілдер көбіне гибрид: Java мен C# байт-кодқа компиляцияланады, кейін ол интерпретацияланады</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l3-title").textContent = step.title;
        $("l3-subtitle").textContent = step.subtitle;
        $("l3-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("l3-scene").innerHTML = step.scene;
        $("l3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("l3-nextBtn").addEventListener("click", nextStep);
      $("l3-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Қысқаша: C/C++/Rust компиляцияланады, сондықтан жылдам, бірақ платформаға байланған. Python/JavaScript интерпретацияланады, сондықтан баяуырақ, бірақ интерпретаторы бар кез келген жерде жұмыс істейді.

---

## 11-бөлім. Операциялық жүйе не істейді

Бағдарлама біреу болғанда бәрі оңай: іске қостың, жұмысын істеді, жаптың. Ал бағдарлама бірнешеу болса ше? Процессор уақытын, жадты, дискіге қол жеткізуді олардың арасында кім бөледі? Қайта жүктеусіз сізді браузерден YouTube-ке кім ауыстырады?

Бұл жұмысты операциялық жүйе атқарады: Windows, macOS, Linux, Android. Онсыз қазіргі компьютер жұмыс істей алмайды.

<figure class="embedded-interactive" id="section-viz-os1">
  <div class="interactive-meta">Интерактив 14</div>
  <h3>Операциялық жүйе не үшін керек</h3>
  <p class="interactive-desc">6 қадам: тарих (бір уақытта бір бағдарлама) → ресурстарға талас → ОЖ әмбебап интерфейс ретінде → ОЖ функциялары → көп тапсырмалы режим → ОЖ бәрінің арасындағы делдал</p>
  <div class="interactive-svg-wrap">
<svg id="viz-os1" viewBox="0 0 960 680" width="100%" role="img" aria-label="Операциялық жүйе не үшін керек">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 13px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                         text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                   text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="os1-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="os1-arrowRed" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text id="os1-title" x="36" y="48" class="title"></text>
  <text id="os1-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="os1-scene"></g>

  <text id="os1-counter" x="36" y="635" class="text"></text>

  <g id="os1-prevGroup">
    <rect id="os1-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="os1-nextGroup">
    <rect id="os1-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="os1-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-os1");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Бұрын: бір уақытта бір бағдарлама",
          subtitle: "Бір компьютер тек бір бағдарламамен жұмыс істей алды, қалғандары күтті",
          scene: `
            <rect x="80" y="220" width="280" height="220" class="box-blue"/>
            <text x="220" y="270" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#3576C0">ЭЕМ</text>
            <text x="220" y="298" text-anchor="middle" class="small">бір бағдарламамен жұмыс істейді</text>

            <rect x="135" y="340" width="170" height="60" class="box-green"/>
            <text x="220" y="377" text-anchor="middle" class="text" fill="#73B222">A бағдарламасы</text>

            <text x="510" y="240" class="small" fill="#5E5850">күту кезегі:</text>
            <rect x="430" y="260" width="320" height="50" class="box-gray"/>
            <text x="590" y="291" text-anchor="middle" class="text" fill="#5E5850">B бағдарламасы күтуде…</text>
            <rect x="430" y="320" width="320" height="50" class="box-gray"/>
            <text x="590" y="351" text-anchor="middle" class="text" fill="#5E5850">C бағдарламасы күтуде…</text>
            <rect x="430" y="380" width="320" height="50" class="box-gray"/>
            <text x="590" y="411" text-anchor="middle" class="text" fill="#5E5850">D бағдарламасы күтуде…</text>

            <text x="480" y="495" text-anchor="middle" class="text">Қымбат компьютер жиі бос тұрады: бұл өте тиімсіз</text>
          `
        },
        {
          title: "2-қадам. Мәселе: ресурстарды кім бөледі?",
          subtitle: "Бірнеше бағдарламаға бірдей CPU, RAM және құрылғылар керек",
          scene: `
            <rect x="80" y="200" width="180" height="60" class="box-yellow"/>
            <text x="170" y="237" text-anchor="middle" class="text" fill="#C29E08">A бағдарламасы</text>
            <rect x="80" y="280" width="180" height="60" class="box-yellow"/>
            <text x="170" y="317" text-anchor="middle" class="text" fill="#C29E08">B бағдарламасы</text>
            <rect x="80" y="360" width="180" height="60" class="box-yellow"/>
            <text x="170" y="397" text-anchor="middle" class="text" fill="#C29E08">C бағдарламасы</text>

            <rect x="700" y="200" width="180" height="60" class="box-blue"/>
            <text x="790" y="237" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <rect x="700" y="280" width="180" height="60" class="box-blue"/>
            <text x="790" y="317" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">RAM</text>
            <rect x="700" y="360" width="180" height="60" class="box-blue"/>
            <text x="790" y="397" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Диск</text>

            <line x1="260" y1="230" x2="700" y2="230" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="230" x2="700" y2="310" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="310" x2="700" y2="230" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="310" x2="700" y2="390" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="390" x2="700" y2="310" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="390" x2="700" y2="390" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>

            <text x="480" y="335" text-anchor="middle" font-size="56" font-weight="800" fill="#C30B0A">?</text>

            <text x="480" y="500" text-anchor="middle" class="text">Таласты кім шешеді, кімге не беруді кім анықтайды?</text>
          `
        },
        {
          title: "3-қадам. Шешім: ОЖ әмбебап интерфейс ретінде",
          subtitle: "ОЖ жабдықтың, бағдарламалардың және пайдаланушының арасында тұрады",
          scene: `
            <rect x="380" y="150" width="200" height="80" class="box-blue"/>
            <text x="480" y="197" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Hardware</text>

            <rect x="360" y="300" width="240" height="100" class="box-yellow"/>
            <text x="480" y="340" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Операциялық</text>
            <text x="480" y="368" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">жүйе</text>

            <rect x="100" y="460" width="200" height="80" class="box-green"/>
            <text x="200" y="507" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Software</text>

            <rect x="660" y="460" width="200" height="80" class="box-green"/>
            <text x="760" y="507" text-anchor="middle" class="text" font-weight="700" fill="#73B222">User</text>

            <line x1="475" y1="230" x2="475" y2="300" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="485" y1="300" x2="485" y2="230" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <line x1="365" y1="378" x2="295" y2="455" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="305" y1="450" x2="375" y2="375" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <line x1="595" y1="378" x2="665" y2="455" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="655" y1="450" x2="585" y2="375" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <text x="480" y="585" text-anchor="middle" class="small">Барлығы бір-бірімен тікелей емес, ОЖ арқылы сөйлеседі</text>
          `
        },
        {
          title: "4-қадам. ОЖ нақты не істейді",
          subtitle: "Басты міндеті: компьютер ресурстарын басқару",
          scene: `
            <rect x="380" y="280" width="200" height="120" class="box-yellow"/>
            <text x="480" y="328" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#C29E08">ОЖ</text>
            <text x="480" y="360" text-anchor="middle" class="small">барлық ресурстың</text>
            <text x="480" y="378" text-anchor="middle" class="small">менеджері</text>

            <rect x="60" y="160" width="260" height="90" class="box-yellow"/>
            <text x="190" y="198" text-anchor="middle" class="text" font-weight="700">Процестерді басқару</text>
            <text x="190" y="223" text-anchor="middle" class="small">іске қосу, тоқтату, ауыстыру</text>

            <rect x="640" y="160" width="260" height="90" class="box-yellow"/>
            <text x="770" y="198" text-anchor="middle" class="text" font-weight="700">Жадты басқару</text>
            <text x="770" y="223" text-anchor="middle" class="small">кім қанша RAM алады</text>

            <rect x="60" y="430" width="260" height="90" class="box-yellow"/>
            <text x="190" y="468" text-anchor="middle" class="text" font-weight="700">Файлдық жүйе</text>
            <text x="190" y="493" text-anchor="middle" class="small">дискіден оқу және дискіге жазу</text>

            <rect x="640" y="430" width="260" height="90" class="box-yellow"/>
            <text x="770" y="468" text-anchor="middle" class="text" font-weight="700">Құрылғылар (I/O)</text>
            <text x="770" y="493" text-anchor="middle" class="small">драйверлер, экран, желі, пернетақта</text>

            <line x1="380" y1="305" x2="320" y2="225" stroke="#5E5850" stroke-width="1.3"/>
            <line x1="580" y1="305" x2="640" y2="225" stroke="#5E5850" stroke-width="1.3"/>
            <line x1="380" y1="375" x2="320" y2="455" stroke="#5E5850" stroke-width="1.3"/>
            <line x1="580" y1="375" x2="640" y2="455" stroke="#5E5850" stroke-width="1.3"/>

            <text x="480" y="580" text-anchor="middle" class="small">Оған қоса қауіпсіздік, желі, уақыт, пайдаланушылар…</text>
          `
        },
        {
          title: "5-қадам. Көп тапсырмалы режим: бір мезгілде істейтіндей көрінеді",
          subtitle: "ОЖ бағдарламаларды өте жылдам ауыстырады, сондықтан олар параллель істейтіндей көрінеді",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Бір CPU ядросы, бірнеше бағдарлама</text>

            <line x1="60" y1="330" x2="900" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#os1-arrowGray)"/>
            <text x="895" y="357" class="small" text-anchor="end">уақыт</text>

            <rect x="60" y="200" width="100" height="50" class="box-yellow"/>
            <text x="110" y="231" text-anchor="middle" class="text" fill="#C29E08">A</text>
            <rect x="170" y="200" width="100" height="50" class="box-green"/>
            <text x="220" y="231" text-anchor="middle" class="text" fill="#73B222">B</text>
            <rect x="280" y="200" width="100" height="50" class="box-yellow"/>
            <text x="330" y="231" text-anchor="middle" class="text" fill="#C29E08">A</text>
            <rect x="390" y="200" width="100" height="50" class="box-blue"/>
            <text x="440" y="231" text-anchor="middle" class="text" fill="#3576C0">C</text>
            <rect x="500" y="200" width="100" height="50" class="box-green"/>
            <text x="550" y="231" text-anchor="middle" class="text" fill="#73B222">B</text>
            <rect x="610" y="200" width="100" height="50" class="box-yellow"/>
            <text x="660" y="231" text-anchor="middle" class="text" fill="#C29E08">A</text>
            <rect x="720" y="200" width="100" height="50" class="box-blue"/>
            <text x="770" y="231" text-anchor="middle" class="text" fill="#3576C0">C</text>
            <rect x="830" y="200" width="70" height="50" fill="none" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 3" rx="14"/>
            <text x="865" y="231" text-anchor="middle" class="small" fill="#5E5850">…</text>

            <text x="480" y="400" text-anchor="middle" class="small">әр жолақ бірнеше миллисекундқа созылады</text>

            <rect x="280" y="440" width="20" height="20" class="box-yellow"/>
            <text x="312" y="456" class="small">A бағдарламасы</text>
            <rect x="430" y="440" width="20" height="20" class="box-green"/>
            <text x="462" y="456" class="small">B бағдарламасы</text>
            <rect x="580" y="440" width="20" height="20" class="box-blue"/>
            <text x="612" y="456" class="small">C бағдарламасы</text>

            <text x="480" y="525" text-anchor="middle" class="text">Көз байқап үлгермейді: бізге бәрі бір мезгілде жұмыс істейтіндей</text>
          `
        },
        {
          title: "6-қадам. ОЖ бәрінің арасындағы делдал",
          subtitle: "Бағдарламалар, пайдаланушылар және құрылғылар бір-бірімен ОЖ арқылы сөйлеседі",
          scene: `
            <rect x="320" y="260" width="320" height="180" class="box-yellow"/>
            <text x="480" y="325" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#C29E08">Операциялық</text>
            <text x="480" y="358" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#C29E08">жүйе</text>
            <text x="480" y="395" text-anchor="middle" class="small">біртұтас интерфейс</text>

            <rect x="360" y="140" width="240" height="60" class="box-blue"/>
            <text x="480" y="178" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Hardware</text>
            <line x1="475" y1="200" x2="475" y2="260" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="485" y1="260" x2="485" y2="200" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <rect x="60" y="320" width="200" height="60" class="box-green"/>
            <text x="160" y="358" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Бағдарламалар</text>
            <line x1="260" y1="345" x2="320" y2="345" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="320" y1="355" x2="260" y2="355" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <rect x="700" y="320" width="200" height="60" class="box-green"/>
            <text x="800" y="358" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Пайдаланушы</text>
            <line x1="640" y1="345" x2="700" y2="345" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="700" y1="355" x2="640" y2="355" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <rect x="360" y="500" width="240" height="60" class="box-red"/>
            <text x="480" y="538" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Құрылғы драйверлері</text>
            <line x1="475" y1="440" x2="475" y2="500" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="485" y1="500" x2="485" y2="440" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("os1-title").textContent = step.title;
        $("os1-subtitle").textContent = step.subtitle;
        $("os1-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("os1-scene").innerHTML = step.scene;
        $("os1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("os1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("os1-nextBtn").addEventListener("click", nextStep);
      $("os1-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Бағдарлама белгішесін басқанда нақты не болады?

<figure class="embedded-interactive" id="section-viz-os2">
  <div class="interactive-meta">Интерактив 15</div>
  <h3>Бағдарлама іске қосылғанда ОЖ не істейді</h3>
  <p class="interactive-desc">7 қадам: дискідегі бағдарлама → ОЖ RAM-да процесс құрады → код нұсқауларға айналады → CPU оларды оқиды → CPU-ның ішкі құрылысы → ОЖ ресурстарды бөледі → бағдарлама жұмыс істейді</p>
  <div class="interactive-svg-wrap">
<svg id="viz-os2" viewBox="0 0 960 680" width="100%" role="img" aria-label="Бағдарлама іске қосылғанда ОЖ не істейді">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 13px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                         text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                   text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="os2-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="os2-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="os2-arrowYellow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text id="os2-title" x="36" y="48" class="title"></text>
  <text id="os2-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="os2-scene"></g>

  <text id="os2-counter" x="36" y="635" class="text"></text>

  <g id="os2-prevGroup">
    <rect id="os2-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="os2-nextGroup">
    <rect id="os2-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="os2-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-os2");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Сізде бағдарлама бар",
          subtitle: "Қарапайым мысал: мән меншіктеп, экранға шығару",
          scene: `
            <rect x="280" y="220" width="400" height="200" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Бағдарлама</text>
            <line x1="320" y1="285" x2="640" y2="285" stroke="#e0e0e0" stroke-width="1"/>
            <text x="320" y="320" class="mono">x = 5</text>
            <text x="320" y="350" class="mono">print(x)</text>

            <text x="480" y="485" text-anchor="middle" class="text">Сіз «іске қосу» түймесін бастыңыз: ОЖ не істеуі керек?</text>
            <text x="480" y="515" text-anchor="middle" class="small">CPU бағдарлама мәтінін тікелей түсінбейді</text>
          `
        },
        {
          title: "2-қадам. ОЖ жадта процесс құрады",
          subtitle: "Бағдарлама дискіден RAM-ға көшіріліп, процеске айналады",
          scene: `
            <rect x="60" y="230" width="240" height="200" class="box-gray"/>
            <text x="80" y="260" class="small" fill="#5E5850">Диск (HDD / SSD)</text>
            <rect x="100" y="280" width="160" height="120" class="box-blue"/>
            <text x="180" y="325" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">program</text>
            <text x="180" y="355" text-anchor="middle" class="mono">x=5; print(x)</text>

            <line x1="310" y1="330" x2="540" y2="330" stroke="#5E5850" stroke-width="2.5" marker-end="url(#os2-arrowGray)"/>
            <text x="425" y="315" text-anchor="middle" class="small">ОЖ жүктейді</text>

            <rect x="550" y="230" width="350" height="200" class="box-yellow"/>
            <text x="570" y="260" class="small" fill="#C29E08">RAM</text>
            <rect x="600" y="280" width="270" height="120" class="box-green"/>
            <text x="735" y="325" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Процесс</text>
            <text x="735" y="355" text-anchor="middle" class="small">бағдарлама көшірмесі + күйі</text>

            <text x="480" y="490" text-anchor="middle" class="text">Процесс: бағдарламаның RAM-да іске қосылған данасы</text>
          `
        },
        {
          title: "3-қадам. Бағдарлама нұсқауларға айналады",
          subtitle: "Бағдарлама мәтіні адамға керек; CPU-ға екілік нұсқаулар керек",
          scene: `
            <rect x="60" y="270" width="200" height="120" class="box-blue"/>
            <text x="160" y="315" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Бағдарлама</text>
            <text x="160" y="345" text-anchor="middle" class="mono">x = 5</text>
            <text x="160" y="370" text-anchor="middle" class="mono">print(x)</text>

            <line x1="270" y1="330" x2="360" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#os2-arrowGray)"/>

            <rect x="370" y="270" width="220" height="120" class="box-yellow"/>
            <text x="480" y="315" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Нұсқаулар</text>
            <text x="480" y="345" text-anchor="middle" class="mono">01010010…</text>
            <text x="480" y="370" text-anchor="middle" class="mono">11010011…</text>

            <line x1="600" y1="330" x2="690" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#os2-arrowGray)"/>

            <rect x="700" y="270" width="200" height="120" class="box-yellow"/>
            <text x="800" y="315" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>
            <text x="800" y="345" text-anchor="middle" class="mono">01010010…</text>
            <text x="800" y="370" text-anchor="middle" class="mono">11010011…</text>

            <text x="480" y="450" text-anchor="middle" class="text">Дайын нұсқаулар жедел жадта жатыр,</text>
            <text x="480" y="475" text-anchor="middle" class="text">енді CPU оларды орындай алады</text>
          `
        },
        {
          title: "4-қадам. CPU нұсқауларды RAM-нан оқиды",
          subtitle: "Процессор адрес жібереді, RAM нұсқауды қайтарады",
          scene: `
            <rect x="180" y="280" width="240" height="140" class="box-yellow"/>
            <text x="300" y="335" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">RAM</text>
            <text x="300" y="365" text-anchor="middle" class="mono">01010010…</text>
            <text x="300" y="390" text-anchor="middle" class="mono">11010011…</text>

            <line x1="420" y1="320" x2="540" y2="320" stroke="#3576C0" stroke-width="2.5" marker-end="url(#os2-arrowBlue)"/>
            <text x="480" y="307" text-anchor="middle" class="small" fill="#3576C0">адрес</text>

            <line x1="540" y1="370" x2="420" y2="370" stroke="#C29E08" stroke-width="2.5" marker-end="url(#os2-arrowYellow)"/>
            <text x="480" y="395" text-anchor="middle" class="small" fill="#C29E08">нұсқау</text>

            <rect x="540" y="280" width="240" height="140" class="box-blue"/>
            <text x="660" y="355" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#3576C0">CPU</text>

            <text x="480" y="490" text-anchor="middle" class="text">Осылай секундына миллиардтаған рет, нұсқаудан кейін нұсқау</text>
          `
        },
        {
          title: "5-қадам. CPU ішінде не бар",
          subtitle: "Процессор өзара байланысқан бірнеше құрылғыдан тұрады",
          scene: `
            <rect x="160" y="160" width="640" height="380" class="box-blue"/>
            <text x="185" y="190" class="text" font-size="18" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="230" y="230" width="240" height="130" class="box-blue"/>
            <text x="350" y="278" text-anchor="middle" class="text" font-weight="700">ALU</text>
            <text x="350" y="305" text-anchor="middle" class="small">арифметикалық-логикалық</text>
            <text x="350" y="325" text-anchor="middle" class="small">құрылғы</text>
            <text x="350" y="345" text-anchor="middle" class="small">(қосу, салыстыру)</text>

            <rect x="490" y="230" width="280" height="130" class="box-blue"/>
            <text x="630" y="278" text-anchor="middle" class="text" font-weight="700">Регистрлер</text>
            <text x="630" y="305" text-anchor="middle" class="small">өте жылдам жад</text>
            <text x="630" y="325" text-anchor="middle" class="small">ағымдағы деректер мен</text>
            <text x="630" y="345" text-anchor="middle" class="small">адрестерге арналған</text>

            <rect x="230" y="390" width="540" height="120" class="box-blue"/>
            <text x="500" y="432" text-anchor="middle" class="text" font-weight="700">CU: Control Unit (басқару құрылғысы)</text>
            <text x="500" y="460" text-anchor="middle" class="small">RAM-нан нұсқауды оқып, оны декодтайды</text>
            <text x="500" y="480" text-anchor="middle" class="small">және ALU мен регистрлерге не істеу керегін айтады</text>

            <line x1="350" y1="390" x2="350" y2="360" stroke="#3576C0" stroke-width="1.5" marker-end="url(#os2-arrowBlue)"/>
            <line x1="630" y1="390" x2="630" y2="360" stroke="#3576C0" stroke-width="1.5" marker-end="url(#os2-arrowBlue)"/>
          `
        },
        {
          title: "6-қадам. ОЖ ресурстарды бөледі",
          subtitle: "Бағдарламалар CPU-ға, RAM-ға және құрылғыларға тек ОЖ арқылы қол жеткізеді",
          scene: `
            <rect x="60" y="200" width="180" height="50" class="box-green"/>
            <text x="150" y="232" text-anchor="middle" class="text" fill="#73B222">A бағдарламасы</text>
            <rect x="60" y="270" width="180" height="50" class="box-green"/>
            <text x="150" y="302" text-anchor="middle" class="text" fill="#73B222">B бағдарламасы</text>
            <rect x="60" y="340" width="180" height="50" class="box-green"/>
            <text x="150" y="372" text-anchor="middle" class="text" fill="#73B222">C бағдарламасы</text>

            <rect x="360" y="220" width="240" height="180" class="box-yellow"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">ОЖ</text>
            <text x="480" y="305" text-anchor="middle" class="small">бөледі:</text>
            <text x="480" y="330" text-anchor="middle" class="small">• CPU уақытын</text>
            <text x="480" y="352" text-anchor="middle" class="small">• жадты (RAM)</text>
            <text x="480" y="374" text-anchor="middle" class="small">• құрылғыға рұқсатты</text>

            <line x1="240" y1="225" x2="358" y2="290" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="240" y1="295" x2="358" y2="310" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="240" y1="365" x2="358" y2="330" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>

            <rect x="720" y="200" width="180" height="50" class="box-blue"/>
            <text x="810" y="232" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <rect x="720" y="270" width="180" height="50" class="box-blue"/>
            <text x="810" y="302" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">RAM</text>
            <rect x="720" y="340" width="180" height="50" class="box-blue"/>
            <text x="810" y="372" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Құрылғылар</text>

            <line x1="602" y1="290" x2="720" y2="225" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="602" y1="310" x2="720" y2="295" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="602" y1="330" x2="720" y2="365" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>

            <text x="480" y="490" text-anchor="middle" class="text">Ешбір бағдарлама жабдыққа тікелей бармайды, тек ОЖ арқылы</text>
          `
        },
        {
          title: "7-қадам. Бағдарлама жұмыс істейді, ОЖ бақылайды",
          subtitle: "Бағдарлама орындалады, ал ОЖ бәрін білдіртпей бақылап отырады",
          scene: `
            <rect x="120" y="140" width="720" height="400" class="box-blue"/>
            <text x="140" y="170" class="small" fill="#3576C0">Hardware (CPU, RAM, құрылғылар)</text>

            <rect x="180" y="200" width="600" height="300" class="box-yellow"/>
            <text x="200" y="230" class="small" fill="#C29E08">ОЖ басқарады, қорғайды, ауыстырады</text>

            <rect x="240" y="260" width="240" height="200" class="box-green"/>
            <text x="260" y="290" class="small" fill="#73B222">A бағдарламасы</text>
            <text x="360" y="370" text-anchor="middle" class="text" font-weight="700">жұмыста</text>
            <text x="360" y="395" text-anchor="middle" class="mono">x = 5; print(x)</text>

            <rect x="500" y="260" width="240" height="200" class="box-green"/>
            <text x="520" y="290" class="small" fill="#73B222">B бағдарламасы</text>
            <text x="620" y="370" text-anchor="middle" class="text" font-weight="700">жұмыста</text>
            <text x="620" y="395" text-anchor="middle" class="mono">y = input()</text>

            <text x="480" y="585" text-anchor="middle" class="small">ОЖ барлық бағдарламаны бірден басқарады</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("os2-title").textContent = step.title;
        $("os2-subtitle").textContent = step.subtitle;
        $("os2-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("os2-scene").innerHTML = step.scene;
        $("os2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("os2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("os2-nextBtn").addEventListener("click", nextStep);
      $("os2-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

ОЖ туралы соңғы сұрақ: процессорда бірнеше ғана ядро болса да, ондаған бағдарлама қалай бір мезгілде жұмыс істейді?

<figure class="embedded-interactive" id="section-viz-os3">
  <div class="interactive-meta">Интерактив 16</div>
  <h3>Процестер, ағындар және жоспарлағыш</h3>
  <p class="interactive-desc">7 қадам: процесс = іске қосылған бағдарлама → процесс не сақтайды → бір ағын → бір процестегі көп ағын → браузер мысалы → көп процесс → жоспарлағыш контексті ауыстырады</p>
  <div class="interactive-svg-wrap">
<svg id="viz-os3" viewBox="0 0 960 680" width="100%" role="img" aria-label="Процестер, ағындар және ОЖ жоспарлағышы">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 13px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                         text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                   text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="os3-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text id="os3-title" x="36" y="48" class="title"></text>
  <text id="os3-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="os3-scene"></g>

  <text id="os3-counter" x="36" y="635" class="text"></text>

  <g id="os3-prevGroup">
    <rect id="os3-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="os3-nextGroup">
    <rect id="os3-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="os3-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-os3");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Процесс: іске қосылған бағдарлама",
          subtitle: "Дискідегі файл мен жұмыс істеп тұрған бағдарлама екі бөлек нәрсе",
          scene: `
            <rect x="80" y="240" width="320" height="180" class="box-blue"/>
            <text x="240" y="290" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Бағдарлама</text>
            <text x="240" y="320" text-anchor="middle" class="small">дискідегі файл</text>
            <text x="240" y="360" text-anchor="middle" class="mono">program.exe</text>
            <text x="240" y="390" text-anchor="middle" class="small">жай жатыр</text>

            <text x="480" y="335" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="560" y="240" width="320" height="180" class="box-yellow"/>
            <text x="720" y="290" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Процесс</text>
            <text x="720" y="320" text-anchor="middle" class="small">RAM-да іске қосылған данасы</text>
            <text x="720" y="360" text-anchor="middle" class="mono">PID: 4521</text>
            <text x="720" y="390" text-anchor="middle" class="small">дәл қазір жұмыс істеп тұр</text>

            <text x="480" y="495" text-anchor="middle" class="text">Бағдарламаның бір файлын көп рет іске қосуға болады:</text>
            <text x="480" y="520" text-anchor="middle" class="text">әр жолы жаңа процесс пайда болады</text>
          `
        },
        {
          title: "2-қадам. Процесс не сақтайды",
          subtitle: "Процесс кодты және өзінің бүкіл ағымдағы күйін сақтайды",
          scene: `
            <rect x="180" y="160" width="600" height="400" class="box-yellow"/>
            <text x="200" y="190" class="text" font-size="18" font-weight="700" fill="#C29E08">Процесс</text>

            <rect x="230" y="220" width="240" height="90" class="box-yellow"/>
            <text x="350" y="255" text-anchor="middle" class="text" font-weight="700">Код</text>
            <text x="350" y="280" text-anchor="middle" class="small">бағдарлама нұсқаулары</text>

            <rect x="490" y="220" width="260" height="90" class="box-yellow"/>
            <text x="620" y="255" text-anchor="middle" class="text" font-weight="700">Деректер</text>
            <text x="620" y="280" text-anchor="middle" class="small">айнымалылар, күйі</text>

            <rect x="230" y="330" width="240" height="90" class="box-yellow"/>
            <text x="350" y="365" text-anchor="middle" class="text" font-weight="700">Стек</text>
            <text x="350" y="390" text-anchor="middle" class="small">функция шақырулары</text>

            <rect x="490" y="330" width="260" height="90" class="box-yellow"/>
            <text x="620" y="365" text-anchor="middle" class="text" font-weight="700">Ресурстар</text>
            <text x="620" y="390" text-anchor="middle" class="small">файлдар, желі, жад</text>

            <rect x="350" y="440" width="260" height="90" class="box-yellow"/>
            <text x="480" y="475" text-anchor="middle" class="text" font-weight="700">CPU регистрлері</text>
            <text x="480" y="500" text-anchor="middle" class="small">«кодтың қай жеріндемін»</text>
          `
        },
        {
          title: "3-қадам. Бір ағын: ретімен орындау",
          subtitle: "Процестің ішінде қадам-қадаммен жүретін орындалу желісі ағын деп аталады",
          scene: `
            <rect x="200" y="170" width="560" height="200" class="box-yellow"/>
            <text x="220" y="200" class="small" fill="#C29E08">Процесс</text>

            <rect x="280" y="220" width="400" height="130" class="box-green"/>
            <text x="480" y="255" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Ағын (thread)</text>
            <text x="480" y="290" text-anchor="middle" class="mono">x = 5</text>
            <text x="480" y="313" text-anchor="middle" class="mono">y = x + 1</text>
            <text x="480" y="336" text-anchor="middle" class="mono">print(y)</text>

            <line x1="80" y1="450" x2="880" y2="450" stroke="#5E5850" stroke-width="2" marker-end="url(#os3-arrowGray)"/>
            <text x="875" y="475" class="small" text-anchor="end">уақыт</text>

            <rect x="80" y="420" width="160" height="40" class="box-green"/>
            <text x="160" y="445" text-anchor="middle" class="small">x = 5</text>
            <rect x="260" y="420" width="220" height="40" class="box-green"/>
            <text x="370" y="445" text-anchor="middle" class="small">y = x + 1</text>
            <rect x="500" y="420" width="200" height="40" class="box-green"/>
            <text x="600" y="445" text-anchor="middle" class="small">print(y)</text>

            <text x="480" y="525" text-anchor="middle" class="text">Бір ағын командаларды кезекпен, параллельсіз орындайды</text>
          `
        },
        {
          title: "4-қадам. Бір процесте бірнеше ағын",
          subtitle: "Бір процестің ішінде бірнеше тәуелсіз ағынды іске қосуға болады",
          scene: `
            <rect x="100" y="150" width="760" height="380" class="box-yellow"/>
            <text x="120" y="180" class="text" font-size="18" font-weight="700" fill="#C29E08">Процесс</text>

            <rect x="160" y="220" width="220" height="140" class="box-green"/>
            <text x="270" y="252" text-anchor="middle" class="text" font-weight="700" fill="#73B222">1-ағын</text>
            <text x="270" y="290" text-anchor="middle" class="mono">x = 5</text>
            <text x="270" y="315" text-anchor="middle" class="mono">print(x)</text>

            <rect x="410" y="220" width="220" height="140" class="box-green"/>
            <text x="520" y="252" text-anchor="middle" class="text" font-weight="700" fill="#73B222">2-ағын</text>
            <text x="520" y="290" text-anchor="middle" class="mono">y = input()</text>
            <text x="520" y="315" text-anchor="middle" class="mono">print(y)</text>

            <rect x="660" y="220" width="180" height="140" class="box-green"/>
            <text x="750" y="252" text-anchor="middle" class="text" font-weight="700" fill="#73B222">3-ағын</text>
            <text x="750" y="290" text-anchor="middle" class="mono">z = int(input())</text>
            <text x="750" y="315" text-anchor="middle" class="mono">print(y + z)</text>

            <text x="480" y="400" text-anchor="middle" class="text">Барлық ағын бір процесте өмір сүреді және оның жадын бөліседі</text>
            <text x="480" y="425" text-anchor="middle" class="small">бірақ тәуелсіз сияқты орындалады: әрқайсысы өз ісімен айналысады</text>

            <text x="480" y="500" text-anchor="middle" class="small">Бұл бағдарлама бірнеше істі қатар атқаруы керек болғанда қажет</text>
          `
        },
        {
          title: "5-қадам. Мысал: браузер, бір процесс, көп ағын",
          subtitle: "Видео жүктеліп жатқанда браузер «қатып қалмайды», өйткені оның ағыны көп",
          scene: `
            <rect x="100" y="140" width="760" height="420" class="box-yellow"/>
            <text x="120" y="170" class="text" font-size="18" font-weight="700" fill="#C29E08">Браузер (бір процесс)</text>

            <rect x="140" y="200" width="220" height="100" class="box-green"/>
            <text x="250" y="232" text-anchor="middle" class="text" font-weight="700" fill="#73B222">UI ағыны</text>
            <text x="250" y="262" text-anchor="middle" class="small">түймелер, айналдыру,</text>
            <text x="250" y="282" text-anchor="middle" class="small">басуға жауап беру</text>

            <rect x="380" y="200" width="220" height="100" class="box-green"/>
            <text x="490" y="232" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Желі ағыны</text>
            <text x="490" y="262" text-anchor="middle" class="small">бетті, суреттерді,</text>
            <text x="490" y="282" text-anchor="middle" class="small">видеоны жүктейді</text>

            <rect x="620" y="200" width="220" height="100" class="box-green"/>
            <text x="730" y="232" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Рендер ағыны</text>
            <text x="730" y="262" text-anchor="middle" class="small">экранға пиксель</text>
            <text x="730" y="282" text-anchor="middle" class="small">салады</text>

            <rect x="260" y="330" width="220" height="100" class="box-green"/>
            <text x="370" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">JS ағыны</text>
            <text x="370" y="392" text-anchor="middle" class="small">бет скрипттерін</text>
            <text x="370" y="412" text-anchor="middle" class="small">орындайды</text>

            <rect x="500" y="330" width="220" height="100" class="box-green"/>
            <text x="610" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Видео ағыны</text>
            <text x="610" y="392" text-anchor="middle" class="small">кадрларды декодтайды</text>
            <text x="610" y="412" text-anchor="middle" class="small">YouTube</text>

            <text x="480" y="500" text-anchor="middle" class="small">Бір ағын интернетті күткенде, екіншісі келген деректі салып жатады</text>
          `
        },
        {
          title: "6-қадам. Көп тапсырмалы режим: бірден көп процесс",
          subtitle: "Іске қосылған әр қолданба жеке процесс болып жұмыс істейді",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Бірнеше бағдарлама, бірнеше процесс</text>

            <rect x="60" y="195" width="200" height="125" class="box-yellow"/>
            <text x="160" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Браузер</text>
            <text x="160" y="265" text-anchor="middle" class="small">процесс #1234</text>
            <text x="160" y="290" text-anchor="middle" class="small">5 ағын</text>

            <rect x="280" y="195" width="200" height="125" class="box-yellow"/>
            <text x="380" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">VS Code</text>
            <text x="380" y="265" text-anchor="middle" class="small">процесс #5678</text>
            <text x="380" y="290" text-anchor="middle" class="small">12 ағын</text>

            <rect x="500" y="195" width="200" height="125" class="box-yellow"/>
            <text x="600" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Spotify</text>
            <text x="600" y="265" text-anchor="middle" class="small">процесс #9012</text>
            <text x="600" y="290" text-anchor="middle" class="small">8 ағын</text>

            <rect x="720" y="195" width="180" height="125" class="box-yellow"/>
            <text x="810" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Telegram</text>
            <text x="810" y="265" text-anchor="middle" class="small">процесс #3456</text>
            <text x="810" y="290" text-anchor="middle" class="small">6 ағын</text>

            <line x1="160" y1="320" x2="430" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>
            <line x1="380" y1="320" x2="460" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>
            <line x1="600" y1="320" x2="500" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>
            <line x1="810" y1="320" x2="530" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>

            <rect x="370" y="410" width="220" height="80" class="box-blue"/>
            <text x="480" y="448" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <text x="480" y="473" text-anchor="middle" class="small">бір (немесе бірнеше) ядро</text>

            <text x="480" y="545" text-anchor="middle" class="small">Барлық процеске CPU бір мезгілде керек. Кімге қашан беруді кім шешеді?</text>
          `
        },
        {
          title: "7-қадам. ОЖ жоспарлағышы контексті ауыстырады",
          subtitle: "ОЖ CPU уақытын процестерге бөледі: әрқайсысы өз «үлесін» алады",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">CPU процестерді кезекпен орындайды, әрқайсысына бірнеше миллисекунд</text>

            <line x1="60" y1="320" x2="900" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#os3-arrowGray)"/>
            <text x="895" y="347" class="small" text-anchor="end">уақыт</text>

            <rect x="60" y="200" width="90" height="50" class="box-yellow"/>
            <text x="105" y="231" text-anchor="middle" class="small" fill="#C29E08">Браузер</text>
            <rect x="160" y="200" width="105" height="50" class="box-yellow"/>
            <text x="212" y="231" text-anchor="middle" class="small" fill="#C29E08">VS Code</text>
            <rect x="275" y="200" width="85" height="50" class="box-yellow"/>
            <text x="317" y="231" text-anchor="middle" class="small" fill="#C29E08">Spotify</text>
            <rect x="370" y="200" width="90" height="50" class="box-yellow"/>
            <text x="415" y="231" text-anchor="middle" class="small" fill="#C29E08">Браузер</text>
            <rect x="470" y="200" width="105" height="50" class="box-yellow"/>
            <text x="522" y="231" text-anchor="middle" class="small" fill="#C29E08">Telegram</text>
            <rect x="585" y="200" width="90" height="50" class="box-yellow"/>
            <text x="630" y="231" text-anchor="middle" class="small" fill="#C29E08">Браузер</text>
            <rect x="685" y="200" width="105" height="50" class="box-yellow"/>
            <text x="737" y="231" text-anchor="middle" class="small" fill="#C29E08">VS Code</text>
            <rect x="800" y="200" width="60" height="50" fill="none" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="3 3" rx="14"/>
            <text x="830" y="231" text-anchor="middle" class="small" fill="#5E5850">…</text>

            <text x="480" y="290" text-anchor="middle" class="small">процестер арасында ауысу секундына жүздеген рет болады</text>

            <rect x="280" y="380" width="400" height="120" class="box-red"/>
            <text x="480" y="418" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">ОЖ жоспарлағышы (scheduler)</text>
            <text x="480" y="448" text-anchor="middle" class="small">келесі болып CPU-ды қай процесс алатынын шешеді</text>
            <text x="480" y="470" text-anchor="middle" class="small">және «қай жерде тоқтағанын» сақтап, қалпына келтіреді</text>

            <text x="480" y="555" text-anchor="middle" class="text">«Бір мезгілде» = «кезекпен, бірақ өте жылдам»</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("os3-title").textContent = step.title;
        $("os3-subtitle").textContent = step.subtitle;
        $("os3-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("os3-scene").innerHTML = step.scene;
        $("os3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("os3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("os3-nextBtn").addEventListener("click", nextStep);
      $("os3-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Браузер, музыка және редактор «бір мезгілде» жұмыс істейтіндей көрінгенде, шын мәнінде ОЖ жоспарлағышы оларды секундына жүздеген рет ауыстырып отырады. Бұл өте жылдам болатындықтан, ауысулар байқалмайды.

---

## 12-бөлім. Процессордың ішінде не бар

CPU транзисторлар мен вентильдерден жиналғанын білеміз. Енді оған бағдарламалаушының көзімен қарайық: онда қандай блоктар бар және олар өзара қалай байланысқан.

<figure class="embedded-interactive" id="section-viz-exec1">
  <div class="interactive-meta">Интерактив 17</div>
  <h3>Процессордың ішінде не бар</h3>
  <p class="interactive-desc">6 қадам: CPU-ның үш бөлігі → ALU есептейді → регистрлер деректерді ұстайды → CU басқарады → ISA процессордың тілі ретінде → әр архитектураның өз ISA-сы</p>
  <div class="interactive-svg-wrap">
<svg id="viz-exec1" viewBox="0 0 960 680" width="100%" role="img" aria-label="Процессордың ішкі құрылысы">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                            text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                      text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="e1-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="e1-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
  </defs>

  <text id="e1-title" x="36" y="48" class="title"></text>
  <text id="e1-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="e1-scene"></g>

  <text id="e1-counter" x="36" y="635" class="text"></text>

  <g id="e1-prevGroup">
    <rect id="e1-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="e1-nextGroup">
    <rect id="e1-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="e1-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-exec1");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. CPU үш бөліктен тұрады",
          subtitle: "Процессор ішінде үш негізгі құрылғы бар, әрқайсысының өз рөлі бар",
          scene: `
            <rect x="180" y="160" width="600" height="380" class="box-blue"/>
            <text x="200" y="190" class="text" font-size="18" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="220" y="220" width="260" height="120" class="box-blue"/>
            <text x="350" y="265" text-anchor="middle" class="text" font-weight="700">ALU</text>
            <text x="350" y="290" text-anchor="middle" class="small">арифметикалық-логикалық</text>
            <text x="350" y="310" text-anchor="middle" class="small">құрылғы</text>

            <rect x="500" y="220" width="260" height="120" class="box-blue"/>
            <text x="630" y="265" text-anchor="middle" class="text" font-weight="700">Регистрлер</text>
            <text x="630" y="290" text-anchor="middle" class="small">өте жылдам жад</text>
            <text x="630" y="310" text-anchor="middle" class="small">CPU ішінде</text>

            <rect x="220" y="370" width="540" height="140" class="box-blue"/>
            <text x="490" y="415" text-anchor="middle" class="text" font-weight="700">CU — Control Unit</text>
            <text x="490" y="440" text-anchor="middle" class="small">басқару құрылғысы, «дирижер»</text>
            <text x="490" y="465" text-anchor="middle" class="small">ALU мен регистрлерге не істеу керегін айтады</text>

            <text x="480" y="585" text-anchor="middle" class="small">Әр бөлікті жеке талдайық</text>
          `
        },
        {
          title: "2-қадам. ALU: арифметика және логика",
          subtitle: "Процессордың барлық есептеуі осында жүреді",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-blue" stroke-dasharray="3 3"/>
            <text x="200" y="200" class="text" font-size="16" fill="#5E5850">CPU</text>

            <rect x="220" y="220" width="260" height="120" class="box-blue" stroke-width="2.5"/>
            <text x="350" y="270" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#3576C0">ALU</text>
            <text x="350" y="298" text-anchor="middle" class="small">математика осында жұмыс істейді</text>

            <rect x="500" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="630" y="285" text-anchor="middle" class="small" fill="#cccccc">Регистрлер</text>

            <rect x="220" y="370" width="540" height="140" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="490" y="440" text-anchor="middle" class="small" fill="#cccccc">CU</text>

            <text x="120" y="595" class="text" font-weight="700">ALU біледі:</text>
            <text x="270" y="595" class="small">+ − × ÷ · салыстыру · AND/OR/NOT · бит жылжыту</text>
            <text x="120" y="620" class="small">Мысалы: кіріске 7 мен 5 келеді, 12 қайтарады</text>
          `
        },
        {
          title: "3-қадам. Регистрлер: ең жылдам жад",
          subtitle: "Ағымдағы сандар мен адрестерге арналған CPU ішіндегі бірнеше ұяшық",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-blue" stroke-dasharray="3 3"/>
            <text x="200" y="200" class="text" font-size="16" fill="#5E5850">CPU</text>

            <rect x="220" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="350" y="285" text-anchor="middle" class="small" fill="#cccccc">ALU</text>

            <rect x="500" y="220" width="260" height="120" class="box-blue" stroke-width="2.5"/>
            <text x="630" y="255" text-anchor="middle" class="text" font-size="18" font-weight="800" fill="#3576C0">Регистрлер</text>

            <rect x="520" y="275" width="100" height="25" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="4"/>
            <text x="525" y="293" class="small">EAX:</text>
            <text x="610" y="293" text-anchor="end" class="mono">7</text>

            <rect x="640" y="275" width="100" height="25" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="4"/>
            <text x="645" y="293" class="small">EBX:</text>
            <text x="730" y="293" text-anchor="end" class="mono">5</text>

            <rect x="520" y="307" width="100" height="25" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="4"/>
            <text x="525" y="325" class="small">IP:</text>
            <text x="610" y="325" text-anchor="end" class="mono">0xF1</text>

            <rect x="640" y="307" width="100" height="25" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="4"/>
            <text x="645" y="325" class="small">ECX:</text>
            <text x="730" y="325" text-anchor="end" class="mono">12</text>

            <rect x="220" y="370" width="540" height="140" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="490" y="440" text-anchor="middle" class="small" fill="#cccccc">CU</text>

            <text x="480" y="590" text-anchor="middle" class="small">RAM алыс әрі баяу, регистрлер CPU-ның дәл ішінде (ондаған есе жылдам)</text>
          `
        },
        {
          title: "4-қадам. CU: басқару құрылғысы",
          subtitle: "Оркестр дирижері: нұсқауды оқып, қалғандарына не істеу керегін айтады",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-blue" stroke-dasharray="3 3"/>
            <text x="200" y="200" class="text" font-size="16" fill="#5E5850">CPU</text>

            <rect x="220" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="350" y="285" text-anchor="middle" class="small" fill="#cccccc">ALU</text>

            <rect x="500" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="630" y="285" text-anchor="middle" class="small" fill="#cccccc">Регистрлер</text>

            <rect x="220" y="370" width="540" height="140" class="box-blue" stroke-width="2.5"/>
            <text x="490" y="410" text-anchor="middle" class="text" font-size="18" font-weight="800" fill="#3576C0">CU</text>
            <text x="490" y="438" text-anchor="middle" class="small">нұсқауларды жадтан оқиды,</text>
            <text x="490" y="460" text-anchor="middle" class="small">оларды декодтайды</text>
            <text x="490" y="482" text-anchor="middle" class="small">және ALU мен регистрлердің жұмысын басқарады</text>

            <line x1="350" y1="370" x2="350" y2="340" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e1-arrowBlue)"/>
            <line x1="630" y1="370" x2="630" y2="340" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e1-arrowBlue)"/>

            <text x="480" y="595" text-anchor="middle" class="small">CU-ның өзі ештеңе есептемейді, тек қалғандарының жұмысын үйлестіреді</text>
          `
        },
        {
          title: "5-қадам. ISA: процессор командаларының сөздігі",
          subtitle: "Instruction Set Architecture: CPU орындай алатын нұсқаулар тізімі",
          scene: `
            <rect x="280" y="140" width="400" height="80" class="box-yellow"/>
            <text x="480" y="175" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">ISA</text>
            <text x="480" y="200" text-anchor="middle" class="small">Instruction Set Architecture</text>

            <rect x="120" y="260" width="720" height="240" class="box-blue"/>
            <text x="480" y="290" text-anchor="middle" class="small" fill="#3576C0">x86 ISA нұсқауларының мысалдары:</text>

            <rect x="150" y="310" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="170" y="335" class="mono">MOV EAX, 7</text>
            <text x="320" y="335" class="small">→ EAX-ке 7 салу</text>

            <rect x="490" y="310" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="510" y="335" class="mono">ADD EAX, EBX</text>
            <text x="670" y="335" class="small">→ EAX, EBX қосу</text>

            <rect x="150" y="360" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="170" y="385" class="mono">CMP EAX, 10</text>
            <text x="320" y="385" class="small">→ 10-мен салыстыру</text>

            <rect x="490" y="360" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="510" y="385" class="mono">JMP 0xF4</text>
            <text x="660" y="385" class="small">→ 0xF4 адресіне өту</text>

            <rect x="150" y="410" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="170" y="435" class="mono">PUSH EAX</text>
            <text x="320" y="435" class="small">→ EAX-ті стекке салу</text>

            <rect x="490" y="410" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="510" y="435" class="mono">RET</text>
            <text x="600" y="435" class="small">→ функциядан қайту</text>

            <text x="480" y="475" text-anchor="middle" class="small">…осындай тағы бірнеше жүз команда бар</text>

            <text x="480" y="570" text-anchor="middle" class="text">ISA: бағдарламалар процессормен сөйлесетін «тіл»</text>
          `
        },
        {
          title: "6-қадам. Әртүрлі процессор, әртүрлі ISA",
          subtitle: "x86, ARM, RISC-V: әр архитектураның өз командалар жиыны бар",
          scene: `
            <rect x="40" y="170" width="280" height="200" class="box-blue"/>
            <text x="180" y="210" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">x86 / x64</text>
            <text x="180" y="240" text-anchor="middle" class="small">Intel, AMD</text>
            <line x1="60" y1="255" x2="300" y2="255" stroke="#e0e0e0" stroke-width="1"/>
            <text x="180" y="285" text-anchor="middle" class="mono">MOV EAX, 7</text>
            <text x="180" y="310" text-anchor="middle" class="mono">ADD EAX, EBX</text>
            <text x="180" y="340" text-anchor="middle" class="small">~1500 нұсқау</text>

            <rect x="340" y="170" width="280" height="200" class="box-blue"/>
            <text x="480" y="210" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">ARM</text>
            <text x="480" y="240" text-anchor="middle" class="small">Apple, телефондар, IoT</text>
            <line x1="360" y1="255" x2="600" y2="255" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="285" text-anchor="middle" class="mono">MOV R0, #7</text>
            <text x="480" y="310" text-anchor="middle" class="mono">ADD R0, R0, R1</text>
            <text x="480" y="340" text-anchor="middle" class="small">~400 нұсқау</text>

            <rect x="640" y="170" width="280" height="200" class="box-blue"/>
            <text x="780" y="210" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">RISC-V</text>
            <text x="780" y="240" text-anchor="middle" class="small">ашық архитектура</text>
            <line x1="660" y1="255" x2="900" y2="255" stroke="#e0e0e0" stroke-width="1"/>
            <text x="780" y="285" text-anchor="middle" class="mono">li x5, 7</text>
            <text x="780" y="310" text-anchor="middle" class="mono">add x5, x5, x6</text>
            <text x="780" y="340" text-anchor="middle" class="small">~50 негізгі</text>

            <text x="480" y="430" text-anchor="middle" class="text">«Регистрге 7 салып, басқасын қосу» деген бір операция</text>
            <text x="480" y="460" text-anchor="middle" class="text">әр ISA-да әртүрлі жазылады</text>

            <text x="480" y="525" text-anchor="middle" class="small">Сондықтан x86 бағдарламалары ARM-да іске қосылмайды: қайта компиляциялау керек</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("e1-title").textContent = step.title;
        $("e1-subtitle").textContent = step.subtitle;
        $("e1-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("e1-scene").innerHTML = step.scene;
        $("e1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("e1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("e1-nextBtn").addEventListener("click", nextStep);
      $("e1-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Әр процессордың өз «сөздігі» бар: ол түсінетін командалар жиыны. Бұл жиын ISA (Instruction Set Architecture) деп аталады. Intel-дің ISA-сы бөлек, ARM-ның ISA-сы бөлек, RISC-V-тің де ISA-сы бөлек. Сондықтан Intel үшін компиляцияланған бағдарлама iPhone-да іске қосылмайды: онда басқа ISA.

---

## 13-бөлім. Процессор нұсқауларды қалай орындайды

Әр нұсқау төрт фазадан тұратын бір циклден өтеді. Ол секундына миллиардтаған рет қайталанады, барлық қолданбаларыңыз, ойындарыңыз бен тиктоктарыңыз осы циклмен жұмыс істейді.

<figure class="embedded-interactive" id="section-viz-exec2">
  <div class="interactive-meta">Интерактив 18</div>
  <h3>Орындау циклі: Fetch → Decode → Execute → Writeback</h3>
  <p class="interactive-desc">7 қадам: төрт фазаға шолу → Fetch (нұсқауды аламыз) → Decode (мағынасын ашамыз) → Execute (орындаймыз) → Writeback (сақтаймыз) → IP жылжиды → такттар және pipeline</p>
  <div class="interactive-svg-wrap">
<svg id="viz-exec2" viewBox="0 0 960 680" width="100%" role="img" aria-label="Нұсқауларды орындау циклі">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                            text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                      text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="e2-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="e2-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="e2-arrowGreen" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#73B222"/>
    </marker>
    <marker id="e2-arrowYellow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text id="e2-title" x="36" y="48" class="title"></text>
  <text id="e2-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="e2-scene"></g>

  <text id="e2-counter" x="36" y="635" class="text"></text>

  <g id="e2-prevGroup">
    <rect id="e2-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="e2-nextGroup">
    <rect id="e2-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="e2-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-exec2");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      const steps = [
        {
          title: "1-қадам. Кез келген нұсқау төрт фазадан өтеді",
          subtitle: "CPU әр нұсқау үшін бір циклді қайта-қайта орындайды",
          scene: `
            <rect x="60" y="280" width="180" height="100" class="box-blue"/>
            <text x="150" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Fetch</text>
            <text x="150" y="345" text-anchor="middle" class="small">команданы алу</text>

            <line x1="240" y1="330" x2="290" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="290" y="280" width="180" height="100" class="box-yellow"/>
            <text x="380" y="320" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Decode</text>
            <text x="380" y="345" text-anchor="middle" class="small">талдау</text>

            <line x1="470" y1="330" x2="520" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="520" y="280" width="180" height="100" class="box-yellow"/>
            <text x="610" y="320" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Execute</text>
            <text x="610" y="345" text-anchor="middle" class="small">орындау</text>

            <line x1="700" y1="330" x2="750" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="750" y="280" width="180" height="100" class="box-green"/>
            <text x="840" y="320" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Writeback</text>
            <text x="840" y="345" text-anchor="middle" class="small">сақтау</text>

            <path d="M 840,380 Q 840,460 480,460 Q 150,460 150,380" fill="none" stroke="#5E5850" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#e2-arrowGray)"/>
            <text x="480" y="485" text-anchor="middle" class="small">Writeback-тен кейін келесі нұсқаудың Fetch фазасы</text>

            <text x="480" y="555" text-anchor="middle" class="text">Бұл цикл секундына миллиардтаған рет қайталанады</text>
          `
        },
        {
          title: "2-қадам. FETCH: нұсқауды жадтан алу",
          subtitle: "Instruction Pointer (IP) келесі нұсқаудың қайсысы екенін көрсетеді",
          scene: `
            <rect x="80" y="170" width="320" height="280" class="box-blue"/>
            <text x="100" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <text x="240" y="230" text-anchor="middle" class="small">IP регистрі (Instruction Pointer)</text>
            <rect x="120" y="245" width="240" height="50" class="box-blue" stroke-width="2.5"/>
            <text x="240" y="278" text-anchor="middle" class="mono" font-size="18">IP = 0xF1</text>

            <text x="240" y="335" text-anchor="middle" class="small">орындалатын келесі</text>
            <text x="240" y="355" text-anchor="middle" class="small">нұсқаудың адресін сақтайды</text>

            <line x1="400" y1="300" x2="560" y2="300" stroke="#3576C0" stroke-width="2.5" marker-end="url(#e2-arrowBlue)"/>
            <text x="480" y="285" text-anchor="middle" class="small" fill="#3576C0">0xF1 адресіндегі</text>
            <text x="480" y="320" text-anchor="middle" class="small" fill="#3576C0">нұсқауды бер</text>

            <rect x="560" y="170" width="320" height="280" class="box-yellow"/>
            <text x="580" y="200" class="text" font-size="16" font-weight="700" fill="#C29E08">RAM</text>

            <rect x="590" y="230" width="260" height="35" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.5" rx="6"/>
            <text x="610" y="253" class="mono">0xF1:</text>
            <text x="680" y="253" class="mono">MOV EAX, 7</text>

            <rect x="590" y="270" width="260" height="35" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="610" y="293" class="mono">0xF2:</text>
            <text x="680" y="293" class="mono">MOV EBX, 5</text>

            <rect x="590" y="310" width="260" height="35" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="610" y="333" class="mono">0xF3:</text>
            <text x="680" y="333" class="mono">ADD EAX, EBX</text>

            <rect x="590" y="350" width="260" height="35" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="610" y="373" class="mono">0xF4:</text>
            <text x="680" y="373" class="mono">PRINT EAX</text>

            <text x="480" y="510" text-anchor="middle" class="text">CPU адрес жібереді → RAM сол адрестегі нұсқауды қайтарады</text>
          `
        },
        {
          title: "3-қадам. DECODE: команданың мағынасын ашу",
          subtitle: "Шикі байттар түсінікті нұсқау мен оның аргументтеріне айналады",
          scene: `
            <rect x="80" y="180" width="320" height="160" class="box-blue"/>
            <text x="240" y="220" text-anchor="middle" class="small">RAM-нан келді:</text>
            <text x="240" y="260" text-anchor="middle" class="mono" font-size="18">10111000 00000111</text>
            <text x="240" y="295" text-anchor="middle" class="small">жай 16 бит, әзірге ештеңе білдірмейді</text>

            <line x1="400" y1="260" x2="560" y2="260" stroke="#C29E08" stroke-width="2.5" marker-end="url(#e2-arrowYellow)"/>
            <text x="480" y="245" text-anchor="middle" class="small" fill="#C29E08">CU декодтайды</text>

            <rect x="560" y="180" width="320" height="160" class="box-yellow"/>
            <text x="720" y="220" text-anchor="middle" class="small">CU таныды:</text>
            <text x="720" y="252" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">бұл MOV</text>
            <text x="720" y="280" text-anchor="middle" class="small">нәтиже регистрі: EAX</text>
            <text x="720" y="302" text-anchor="middle" class="small">мәні: 7</text>

            <rect x="200" y="400" width="560" height="120" class="box-yellow"/>
            <text x="480" y="438" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">CU енді үш нәрсені біледі:</text>
            <text x="480" y="468" text-anchor="middle" class="small">қандай операция жасау керек (MOV) · деректі қайдан алу керек (7 саны)</text>
            <text x="480" y="490" text-anchor="middle" class="small">нәтижені қайда салу керек (EAX регистрі)</text>

            <text x="480" y="575" text-anchor="middle" class="small">Әр ISA-ның форматы бөлек, сондықтан ARM биттері басқаша декодталады</text>
          `
        },
        {
          title: "4-қадам. EXECUTE: операцияны орындау",
          subtitle: "CU команданы ALU-ға немесе тікелей регистрлерге жібереді",
          scene: `
            <rect x="80" y="170" width="800" height="350" class="box-blue"/>
            <text x="100" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="140" y="230" width="240" height="100" class="box-blue"/>
            <text x="260" y="270" text-anchor="middle" class="text" font-weight="700">ALU</text>
            <text x="260" y="295" text-anchor="middle" class="small">7 + 5</text>
            <text x="260" y="315" text-anchor="middle" class="mono">= 12</text>

            <line x1="380" y1="280" x2="450" y2="280" stroke="#3576C0" stroke-width="2.5" marker-end="url(#e2-arrowBlue)"/>

            <rect x="450" y="230" width="240" height="100" class="box-blue"/>
            <text x="570" y="270" text-anchor="middle" class="text" font-weight="700">Регистрлер</text>
            <text x="570" y="295" text-anchor="middle" class="small">нәтижені уақытша</text>
            <text x="570" y="315" text-anchor="middle" class="small">ұстайды</text>

            <rect x="140" y="370" width="650" height="120" class="box-blue"/>
            <text x="465" y="410" text-anchor="middle" class="text" font-weight="700">CU бұйрық берді</text>
            <text x="465" y="438" text-anchor="middle" class="small">«ALU, EAX пен EBX-ті қос»</text>
            <text x="465" y="462" text-anchor="middle" class="small">және нәтижені күтті</text>

            <line x1="260" y1="370" x2="260" y2="330" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e2-arrowBlue)"/>
            <line x1="570" y1="370" x2="570" y2="330" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e2-arrowBlue)"/>

            <text x="480" y="580" text-anchor="middle" class="small">Қарапайым нұсқауларға (MOV) ALU керек емес; арифметика мен логика әрқашан сол арқылы өтеді</text>
          `
        },
        {
          title: "5-қадам. WRITEBACK: нәтижені жазу",
          subtitle: "Нәтиже қайтадан регистрге немесе RAM-ға сақталады",
          scene: `
            <rect x="80" y="170" width="320" height="280" class="box-blue"/>
            <text x="100" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <text x="240" y="240" text-anchor="middle" class="small">ALU есептеді:</text>
            <rect x="120" y="255" width="240" height="50" class="box-green"/>
            <text x="240" y="288" text-anchor="middle" class="mono" font-size="18" fill="#73B222">нәтиже = 12</text>

            <text x="240" y="345" text-anchor="middle" class="small">мұны бір жерге салу керек</text>

            <line x1="400" y1="280" x2="560" y2="280" stroke="#73B222" stroke-width="2.5" marker-end="url(#e2-arrowGreen)"/>
            <text x="480" y="265" text-anchor="middle" class="small" fill="#73B222">EAX-ке жазу</text>

            <rect x="560" y="170" width="320" height="280" class="box-blue"/>
            <text x="580" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">Регистрлер</text>

            <rect x="590" y="230" width="260" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="2.5" rx="6"/>
            <text x="610" y="257" class="mono">EAX:</text>
            <text x="830" y="257" text-anchor="end" class="mono" fill="#73B222" font-weight="700">12</text>

            <rect x="590" y="275" width="260" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="610" y="302" class="mono">EBX:</text>
            <text x="830" y="302" text-anchor="end" class="mono">5</text>

            <rect x="590" y="320" width="260" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="610" y="347" class="mono">ECX:</text>
            <text x="830" y="347" text-anchor="end" class="mono">0</text>

            <rect x="590" y="365" width="260" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="610" y="392" class="mono">IP:</text>
            <text x="830" y="392" text-anchor="end" class="mono">0xF3</text>

            <text x="480" y="505" text-anchor="middle" class="text">Нәтиже жазылды, CPU күйі жаңарды</text>
          `
        },
        {
          title: "6-қадам. IP жылжиды → келесі цикл",
          subtitle: "Writeback-тен кейін CU Instruction Pointer-ді жаңартып, Fetch-ті қайта бастайды",
          scene: `
            <rect x="120" y="170" width="720" height="120" class="box-blue"/>
            <text x="140" y="200" class="small" fill="#3576C0">0xF1 адресіндегі нұсқау орындалғаннан кейін:</text>

            <rect x="160" y="220" width="280" height="50" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="180" y="252" class="mono">IP бұрын: 0xF1</text>

            <line x1="450" y1="245" x2="510" y2="245" stroke="#3576C0" stroke-width="2.5" marker-end="url(#e2-arrowBlue)"/>

            <rect x="520" y="220" width="280" height="50" class="box-blue" stroke-width="2.5"/>
            <text x="540" y="252" class="mono" font-weight="700">IP енді: 0xF2</text>

            <line x1="480" y1="290" x2="480" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="120" y="335" width="160" height="80" class="box-blue"/>
            <text x="200" y="370" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Fetch</text>
            <text x="200" y="395" text-anchor="middle" class="small">0xF2-де</text>

            <line x1="280" y1="375" x2="320" y2="375" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="320" y="335" width="160" height="80" class="box-yellow"/>
            <text x="400" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Decode</text>

            <line x1="480" y1="375" x2="520" y2="375" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="520" y="335" width="160" height="80" class="box-yellow"/>
            <text x="600" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Execute</text>

            <line x1="680" y1="375" x2="720" y2="375" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="720" y="335" width="160" height="80" class="box-green"/>
            <text x="800" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Writeback</text>

            <text x="480" y="490" text-anchor="middle" class="text">Цикл қайта басталады, бағдарлама аяқталғанша осылай жалғасады</text>
          `
        },
        {
          title: "7-қадам. CPU-ның бір тактының ішінде",
          subtitle: "3 ГГц жиілікте процессор секундына 3 миллиард осындай цикл жасайды",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">CPU такт жиілігі 3 ГГц = секундына 3 000 000 000 цикл</text>

            <line x1="60" y1="280" x2="900" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>
            <text x="895" y="307" class="small" text-anchor="end">уақыт</text>

            <rect x="80" y="220" width="170" height="50" class="box-blue"/>
            <text x="165" y="251" text-anchor="middle" class="small" fill="#3576C0">Fetch</text>

            <rect x="260" y="220" width="170" height="50" class="box-yellow"/>
            <text x="345" y="251" text-anchor="middle" class="small" fill="#C29E08">Decode</text>

            <rect x="440" y="220" width="170" height="50" class="box-yellow"/>
            <text x="525" y="251" text-anchor="middle" class="small" fill="#C29E08">Execute</text>

            <rect x="620" y="220" width="170" height="50" class="box-green"/>
            <text x="705" y="251" text-anchor="middle" class="small" fill="#73B222">Writeback</text>

            <rect x="800" y="220" width="100" height="50" fill="none" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="3 3" rx="14"/>
            <text x="850" y="251" text-anchor="middle" class="small" fill="#5E5850">Fetch…</text>

            <text x="480" y="335" text-anchor="middle" class="small">осындай бір цикл шамамен 0,3 наносекундқа созылады</text>

            <rect x="180" y="380" width="600" height="120" class="box-red"/>
            <text x="480" y="418" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Конвейер (pipeline)</text>
            <text x="480" y="448" text-anchor="middle" class="small">нақты CPU-лар бірнеше нұсқауды қатар орындайды (pipeline)</text>
            <text x="480" y="472" text-anchor="middle" class="small">біреуі Execute-та тұрғанда, келесісі Decode-та, тағы біреуі Fetch-те</text>

            <text x="480" y="580" text-anchor="middle" class="small">Сондықтан нақты жылдамдық ≫ қарапайым «жиілік × циклге 1 нұсқау» формуласы</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("e2-title").textContent = step.title;
        $("e2-subtitle").textContent = step.subtitle;
        $("e2-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("e2-scene").innerHTML = step.scene;
        $("e2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("e2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("e2-nextBtn").addEventListener("click", nextStep);
      $("e2-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

Төрт жолдан тұратын шағын бағдарламаның CPU арқылы такт сайын қалай өтетінін көрейік.

<figure class="embedded-interactive" id="section-viz-exec3">
  <div class="interactive-meta">Интерактив 19</div>
  <h3>Бағдарламаны қадам-қадаммен орындаймыз</h3>
  <p class="interactive-desc">7 қадам: бағдарлама жүктелді → 1-такт (a=7) → 2-такт (b=5) → 3-такт (c=a+b, ALU қолданылады) → 4-такт (print) → бағдарламадан кейінгі күй → Python-нан орындалуға дейінгі бүкіл жол</p>
  <div class="interactive-svg-wrap">
<svg id="viz-exec3" viewBox="0 0 960 680" width="100%" role="img" aria-label="Бағдарламаны қадам-қадаммен орындау">
  <style>
    svg { background: #ffffff; font-family: Helvetica, Arial, sans-serif; }
    .title { font-size: 24px; font-weight: 800; fill: #111111; }
    .subtitle { font-size: 15px; fill: #5E5850; }
    .text { font-size: 16px; fill: #111111; }
    .small { font-size: 13px; fill: #5E5850; }
    .mono { font-family: "Courier New", monospace; font-size: 14px; fill: #111111; }
    .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    .box-gray   { fill: #F5F5F5; stroke: #5E5850; stroke-width: 1.45; rx: 14; }
    .btn { fill: #1b1d26; rx: 12; cursor: pointer; }
    .btn-secondary { fill: #ffffff; stroke: #1b1d26; stroke-width: 1.2; rx: 12; cursor: pointer; }
    .btn-text { font-size: 18px; font-weight: 800; fill: #ffffff;
                            text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
    .btn-text-secondary { font-size: 22px; font-weight: 800; fill: #1b1d26;
                                      text-anchor: middle; dominant-baseline: middle; pointer-events: none; }
  </style>

  <defs>
    <marker id="e3-arrowGray" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#5E5850"/>
    </marker>
    <marker id="e3-arrowBlue" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#3576C0"/>
    </marker>
    <marker id="e3-arrowGreen" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#73B222"/>
    </marker>
  </defs>

  <text id="e3-title" x="36" y="48" class="title"></text>
  <text id="e3-subtitle" x="36" y="78" class="subtitle"></text>

  <g id="e3-scene"></g>

  <text id="e3-counter" x="36" y="635" class="text"></text>

  <g id="e3-prevGroup">
    <rect id="e3-prevBtn" x="610" y="594" width="64" height="64" class="btn-secondary"/>
    <text x="642" y="627" class="btn-text-secondary">←</text>
  </g>

  <g id="e3-nextGroup">
    <rect id="e3-nextBtn" x="700" y="594" width="220" height="64" class="btn"/>
    <text id="e3-nextText" x="810" y="627" class="btn-text">Келесі</text>
  </g>

  
</svg>
  </div>
<script>
    (function () {
      const svg = document.getElementById("viz-exec3");
      if (!svg || svg.dataset.vizReady === "1") return;
      svg.dataset.vizReady = "1";
      const $ = (id) => svg.querySelector("#" + id);

      // helper: standard layout reused across all steps
      // RAM on the right with 4 instructions at addresses 0xF1..0xF4
      // CPU panel on the left with IP and registers
      function layout(opts) {
        const ip = opts.ip;            // current IP value, e.g. "0xF1"
        const eax = opts.eax;          // value of a / EAX (or "?")
        const ebx = opts.ebx;          // value of b / EBX
        const ecx = opts.ecx;          // value of c / ECX
        const out = opts.out || "";    // program output so far
        const highlight = opts.highlight; // address of instruction in RAM to highlight: "0xF1".."0xF4"
        const note = opts.note || "";

        const ramRow = (addr, instr, comment, y) => {
          const isHi = (highlight === addr);
          const fill = isHi ? "#FFFBEB" : "#ffffff";
          const stroke = isHi ? "#C29E08" : "#3576C0";
          const sw = isHi ? "2.5" : "1";
          return `
            <rect x="540" y="${y}" width="340" height="40" fill="${fill}" stroke="${stroke}" stroke-width="${sw}" rx="6"/>
            <text x="560" y="${y+25}" class="mono">${addr}:</text>
            <text x="630" y="${y+25}" class="mono">${instr}</text>
            <text x="800" y="${y+25}" class="small">${comment}</text>
          `;
        };

        return `
          <rect x="60" y="120" width="440" height="420" class="box-blue"/>
          <text x="80" y="150" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

          <text x="100" y="180" class="small">IP (Instruction Pointer):</text>
          <rect x="100" y="190" width="360" height="40" class="box-blue" stroke-width="2"/>
          <text x="280" y="217" text-anchor="middle" class="mono" font-size="16" font-weight="700">${ip}</text>

          <text x="100" y="260" class="small">Регистрлер:</text>
          <rect x="100" y="275" width="170" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
          <text x="115" y="300" class="mono">EAX (a):</text>
          <text x="255" y="300" text-anchor="end" class="mono">${eax}</text>

          <rect x="290" y="275" width="170" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
          <text x="305" y="300" class="mono">EBX (b):</text>
          <text x="445" y="300" text-anchor="end" class="mono">${ebx}</text>

          <rect x="100" y="320" width="170" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
          <text x="115" y="345" class="mono">ECX (c):</text>
          <text x="255" y="345" text-anchor="end" class="mono">${ecx}</text>

          <text x="100" y="395" class="small">Бағдарлама шығысы:</text>
          <rect x="100" y="410" width="360" height="100" class="box-green"/>
          <text x="120" y="445" class="mono" fill="#73B222">${out}</text>

          <rect x="520" y="120" width="380" height="420" class="box-yellow"/>
          <text x="540" y="150" class="text" font-size="16" font-weight="700" fill="#C29E08">RAM (бағдарлама)</text>

          ${ramRow("0xF1", "MOV EAX, 7",   "// a = 7",      180)}
          ${ramRow("0xF2", "MOV EBX, 5",   "// b = 5",      225)}
          ${ramRow("0xF3", "ADD EAX, EBX", "// c = a+b",    270)}
          ${ramRow("0xF4", "PRINT EAX",    "// print(c)",   315)}

          <text x="480" y="595" text-anchor="middle" class="text">${note}</text>
        `;
      }

      const steps = [
        {
          title: "1-қадам. Бағдарлама жадқа жүктелді",
          subtitle: "Әр код жолы RAM-ның нақты адресіндегі нұсқауға айналды",
          scene: layout({
            ip: "0xF1",
            eax: "—", ebx: "—", ecx: "—",
            out: "",
            highlight: null,
            note: "Регистрлер бос, IP бірінші нұсқауды көрсетіп тұр: бастауға дайынбыз"
          })
        },
        {
          title: "2-қадам. 1-такт: a = 7 орындаймыз  (0xF1 адресі)",
          subtitle: "Fetch 0xF1 → Decode MOV EAX,7 → Execute (жай мән) → EAX-ке Writeback",
          scene: layout({
            ip: "0xF1 → 0xF2",
            eax: "7", ebx: "—", ecx: "—",
            out: "",
            highlight: "0xF1",
            note: "EAX = 7. IP 0xF2-ге жылжиды: келесі нұсқау дайын"
          })
        },
        {
          title: "3-қадам. 2-такт: b = 5 орындаймыз  (0xF2 адресі)",
          subtitle: "Сол 4 фазалы цикл, бірақ нұсқауы да, регистрі де басқа",
          scene: layout({
            ip: "0xF2 → 0xF3",
            eax: "7", ebx: "5", ecx: "—",
            out: "",
            highlight: "0xF2",
            note: "EBX = 5. EAX өзгерген жоқ, ол әлі 7"
          })
        },
        {
          title: "4-қадам. 3-такт: c = a + b есептейміз  (0xF3 адресі)",
          subtitle: "ADD: жұмысқа алғаш рет ALU қосылады",
          scene: layout({
            ip: "0xF3 → 0xF4",
            eax: "12", ebx: "5", ecx: "—",
            out: "",
            highlight: "0xF3",
            note: "ALU белсенді: EAX(7) мен EBX(5) қосты, 12 нәтижесі EAX-ке қайтты"
          }) + `
            <rect x="290" y="320" width="170" height="40" class="box-yellow" stroke-width="2.5"/>
            <text x="375" y="346" text-anchor="middle" class="mono" font-weight="700" fill="#C29E08">ALU: 7+5</text>
          `
        },
        {
          title: "5-қадам. 4-такт: нәтижені шығарамыз  (0xF4 адресі)",
          subtitle: "PRINT EAX: CPU EAX-тегі мәнді шығару құрылғысына жібереді",
          scene: layout({
            ip: "0xF4 → соңы",
            eax: "12", ebx: "5", ecx: "—",
            out: "12",
            highlight: "0xF4",
            note: "Экранда (немесе консольде) 12 пайда болды. Бағдарлама аяқталды"
          })
        },
        {
          title: "6-қадам. Бағдарламадан кейін не қалды",
          subtitle: "Регистрлер соңғы мәндерді әлі сақтап тұр, бірақ бағдарлама аяқталды",
          scene: layout({
            ip: "бағдарлама соңы",
            eax: "12", ebx: "5", ecx: "—",
            out: "12",
            highlight: null,
            note: "Регистрлерде c айнымалысы жоқ: компилятор оны оңтайландырып, EAX-ке салды"
          })
        },
        {
          title: "7-қадам. Біз не көрдік",
          subtitle: "Python-ның төрт жолы 4 Fetch-Decode-Execute-Writeback цикліне айналды",
          scene: `
            <text x="480" y="125" text-anchor="middle" class="text" font-weight="700">4 жолдық бағдарлама</text>

            <rect x="80" y="150" width="400" height="180" class="box-blue"/>
            <text x="100" y="180" class="small" fill="#3576C0">Python (адам жазғаны)</text>
            <text x="110" y="215" class="mono">a = 7</text>
            <text x="110" y="240" class="mono">b = 5</text>
            <text x="110" y="265" class="mono">c = a + b</text>
            <text x="110" y="290" class="mono">print(c)</text>

            <line x1="480" y1="240" x2="540" y2="240" stroke="#5E5850" stroke-width="2" marker-end="url(#e3-arrowGray)"/>

            <rect x="540" y="150" width="380" height="180" class="box-yellow"/>
            <text x="560" y="180" class="small" fill="#C29E08">машиналық код (CPU орындағаны)</text>
            <text x="570" y="215" class="mono">0xF1: MOV EAX, 7</text>
            <text x="570" y="240" class="mono">0xF2: MOV EBX, 5</text>
            <text x="570" y="265" class="mono">0xF3: ADD EAX, EBX</text>
            <text x="570" y="290" class="mono">0xF4: PRINT EAX</text>

            <rect x="180" y="370" width="600" height="160" class="box-green"/>
            <text x="480" y="405" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Қорытынды</text>
            <text x="480" y="435" text-anchor="middle" class="small">CPU Fetch-Decode-Execute-Writeback циклін төрт рет орындады</text>
            <text x="480" y="460" text-anchor="middle" class="small">IP жылжуы: 0xF1 → 0xF2 → 0xF3 → 0xF4</text>
            <text x="480" y="490" text-anchor="middle" class="small">Нақты бағдарлама тінтуірді бір басқанда осындай миллиондаған цикл жасайды</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("e3-title").textContent = step.title;
        $("e3-subtitle").textContent = step.subtitle;
        $("e3-counter").textContent = (currentStep + 1) + " / " + steps.length;
        $("e3-scene").innerHTML = step.scene;
        $("e3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("e3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Келесі";
      }

      function nextStep() {
        if (currentStep < steps.length - 1) currentStep++;
        else currentStep = 0;
        renderStep();
      }

      function prevStep() {
        if (currentStep > 0) currentStep--;
        renderStep();
      }

      $("e3-nextBtn").addEventListener("click", nextStep);
      $("e3-prevBtn").addEventListener("click", prevStep);

      svg.tabIndex = 0;
      svg.addEventListener("keydown", (e) => {
        if (e.key === "ArrowRight") nextStep();
        if (e.key === "ArrowLeft") prevStep();
      });

      renderStep();
    })();
  
</script>
</figure>

<code>a=7; b=5; c=a+b; print(c)</code> бағдарламасы төрт Fetch-Decode-Execute-Writeback циклінен өтті. CPU нұсқауларды оқыды, ALU сандарды қосты, регистрлер аралық мәндерді ұстап тұрды, нәтиже экранға шықты. Осы жұмыстың бәрін транзисторлар арқылы жүгіретін электрондар атқарды.

---

## Қорытынды: толық көрініс

Өткеннің бәрін біріктірейік:

- Ең төменде <strong>электрондар</strong> тұр: сым бойымен қозғала алатын, теріс зарядты кішкентай бөлшектер.
- Олардың қозғалысы <strong>электр тогы</strong> деп аталады. Токты қосып-өшіруді үйрендік.
- Токтың ең қарапайым басқарылатын ажыратқышы: <strong>транзистор</strong>, үш аяқшасы бар кішкентай бөлшек.
- Транзисторларды белгілі бір тәсілдермен қосып, <strong>логикалық вентильдер</strong> аламыз: NOT, AND, OR. Олар нөлдер мен бірлер бойынша шешім қабылдай алады.
- Осы нөлдер мен бірлерден <strong>екілік жүйенің</strong> ережелерімен сандар құралады. Қатар тұрған бірнеше транзистор бір сан сақтайды.
- Кез келген деректі (мәтін, сурет, дыбыс) <strong>сандармен кодтауға</strong> болады. Әр әріптің, әр пиксельдің, әр дыбыстың өз сандық коды бар.
- Вентильдерден күрделірек блоктар жиналады: <strong>сумматорлар, триггерлер, мультиплексорлар</strong>. Олар арифметика мен жадты береді.
- Бұл блоктардан <strong>CPU-ның функционалдық түйіндері</strong> құралады: ALU (есептейді), регистрлер (деректерді сақтайды), CU (басқарады).
- Түйіндер жиналып, <strong>процессор</strong> құрайды. Ол өз ISA «сөздігіндегі» нұсқауларды орындай алады.
- Процессор <strong>жадпен</strong> (RAM, ROM) және драйверлер арқылы <strong>енгізу-шығару құрылғыларымен</strong> жұмыс істейді.
- Осының бәрін <strong>операциялық жүйе</strong> басқарады: ресурстарды бөледі, бағдарламаларды іске қосады, контексті ауыстырады.
- Бағдарламалар <strong>бағдарламалау тілдерінде</strong> жазылады: олардың коды машиналық кодқа алдын ала (компилятор) немесе жұмыс барысында (интерпретатор) аударылады.
- Іске қосылған бағдарлама <strong>процесс</strong> деп аталады, оның көп орындалу <strong>ағыны</strong> болуы мүмкін.
- CPU жұмыс істегенде <strong>Fetch-Decode-Execute-Writeback</strong> циклін секундына миллиардтаған рет қайталайды.

Python-да кәдімгі <code>print('Hello world')</code> жолын жазғанда, осы тізбек түгел іске қосылады. Интерпретатор жолыңызды байт-кодқа, кейін машиналық нұсқауларға аударады. ОЖ процесті жадқа жүктейді. CPU нұсқауларды бірінен соң бірін оқиды, ALU мен регистрлер дерек алмасады, миллиондаған транзистор ашылып-жабылады. Сөйтіп экраныңызда әріптер пайда болады.

Компьютердің жұмысы <strong>миллиардтаған кішкентай есіктен өтетін электрондар ағынына</strong> келіп тіреледі. Енді сіз электрондар мен бағдарламаның арасындағы әр деңгейді білесіз.

---

## Әрі қарай не оқуға болады

- <a href="https://thecode.media/gumanitarniy-tok/">Максим Ильяховтың ток туралы мақаласы</a>: екінші интерактив негізделген, электрді қарапайым тілмен түсіндіретін мақала.
- <a href="https://www.youtube.com/watch?v=oI_X2cMHNe0">Токтың шын мәнінде қалай қозғалатыны туралы Veritasium видеосы</a>: «электрондар су сияқты ағады» деген ұқсастық нені жеңілдететінін білгісі келетіндерге.
- <a href="https://www.felixcloutier.com/x86/index.html">Felix Cloutier's x86 instruction reference</a>: Intel x86 ISA нұсқауларының толық анықтамалығы, процессордың нақты «тілін» көргіңіз келсе.
