> **Бұл мақалада.** Машиналық оқыту моделі *қалай* үйренетінін және ішінде не бар екенін талдамас бұрын, оған сырттан, **қара жәшік** ретінде қараған пайдалы. Әзірге бізді жәшіктің екі жағы ғана қызықтырады: оған не *саламыз* (кіріс) және одан не *аламыз* (шығыс). ML есептерінің барлығын дерлік осы екі ось бойынша жіктеуге болады екен. Модельді таңдау да көбіне *кірісте не бар* екеніне және *шығыста не керек* екеніне байланысты болатыны осыдан көрінеді.

<style>
  .ai-live { margin: 26px 0 30px; }
  /* ползунки одним рядом равной ширины, кнопки и галочки отдельным рядом под ними */
  .ai-live-controls {
    display: flex; flex-wrap: wrap; align-items: center; gap: 14px 20px;
    margin-top: 16px; padding-top: 16px; border-top: 1px solid var(--border-soft);
  }
  .ai-live-controls:has(.ai-slider)::before { content: ""; order: 1; flex-basis: 100%; height: 0; margin-top: -4px; }
  .ai-slider { order: 0; flex: 1 1 0; min-width: 180px; padding: 0 2px; }
  .ai-live-btns, .ai-check { order: 2; }
  .ai-live-btns { display: flex; flex-wrap: wrap; gap: 8px; }
  .ai-live-btns button {
    font-family: inherit; font-size: 14px; font-weight: 700; line-height: 20px; color: var(--text);
    background: var(--bg-elev); border: 1px solid var(--accent); border-radius: 9px;
    min-height: 36px; padding: 7px 14px; cursor: pointer;
  }
  .ai-live-btns button:hover,
  .ai-live-btns button[aria-pressed="true"] { background: var(--accent); color: var(--bg-elev); }
  .ai-live-btns button[disabled] { opacity: 0.35; cursor: default; }
  .ai-slider label { display: flex; justify-content: space-between; gap: 10px; font-size: 13px; color: var(--text-muted); margin-bottom: 6px; }
  .ai-slider output { font-variant-numeric: tabular-nums; font-weight: 700; color: var(--text); white-space: nowrap; }
  .ai-slider input[type=range] { display: block; width: 100%; margin: 0; accent-color: #3576C0; }
  .ai-check { display: flex; align-items: center; gap: 8px; min-height: 36px; font-size: 14px; font-weight: 700; color: var(--text); cursor: pointer; }
  .ai-check input { width: 17px; height: 17px; margin: 0; accent-color: #3576C0; }
  @media (max-width: 560px) { .ai-slider { flex-basis: 100%; } }
  .ai-live .stage-notes { min-height: 0; }
  .ai-live [hidden] { display: none !important; }
  .ai-live svg [data-hit] { cursor: pointer; }
  .ai-live svg [data-drag] { cursor: grab; touch-action: none; }
</style>

## 1. Машиналық оқыту картасы: үш сала

Жәшікті ашпас бұрын картаны толық көрген пайдалы. Машиналық оқытуды әдетте үш үлкен салаға бөледі: модель **қалай** үйренеді және сол кезде қандай кері байланыс алады.

- **Мұғаліммен оқыту (Supervised)**: әр мысалдың дұрыс жауабы бар. Модель «*кіріс → дұрыс шығыс*» жұптарынан үйренеді.
- **Мұғалімсіз оқыту (Unsupervised)**: дұрыс жауаптар жоқ. Модель деректерден құрылымды өзі іздейді: кластерлер, заңдылықтар, сығылған көріністер.
- **Нығайту арқылы оқыту (Reinforcement Learning)**: агент ортада әрекет етеді, марапат не айыппұл алады және марапатты барынша көбейтуді үйренеді.

Мақаланың қалған бөлігі негізінен **мұғаліммен оқыту** туралы: «кіріс → модель → *дұрыс жауабы бар* шығыс» деген көзқарас оған тікелей келеді. Бірақ алдымен үш саланың бәріне қысқаша шолу жасайық.

<div class="stage" id="stageParadigms" tabindex="0">
  <div class="stage-figure">
<svg id="mlParadigmsMap" viewBox="0 90 960 470" role="img" aria-label="Машиналық оқытудың үш саласы">
  <style>
    #mlParadigmsMap { font-family: Helvetica, Arial, sans-serif; }
    #mlParadigmsMap .text { font-size:16px; fill:#111111; }
    #mlParadigmsMap .small { font-size:13px; fill:#5E5850; }
    #mlParadigmsMap .label { font-size:14px; font-weight:700; fill:#111111; }
    #mlParadigmsMap .box-blue { fill:#ffffff; stroke:#3576C0; stroke-width:1.5; rx:14; }
    #mlParadigmsMap .box-yellow { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.5; rx:14; }
    #mlParadigmsMap .box-green { fill:#F0FAF0; stroke:#73B222; stroke-width:1.5; rx:14; }
    #mlParadigmsMap .box-red { fill:#FFF2F2; stroke:#C30B0A; stroke-width:1.5; rx:14; }
    #mlParadigmsMap .box-gray { fill:#F6F5F3; stroke:#5E5850; stroke-width:1.2; rx:14; }
    #mlParadigmsMap .box-dark { fill:#1b1d26; rx:16; }
  </style>
  <defs>
    <marker id="mpArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
    <marker id="mpArrowY" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#C29E08"/>
    </marker>
  </defs>

  <g data-key="step1" data-only="1">
    <rect class="box-dark" x="360" y="116" width="240" height="64"/>
    <text x="480" y="146" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">Машиналық оқыту</text>
    <text x="480" y="168" text-anchor="middle" font-size="13" fill="#c7c7d1">үйренудің үш жолы</text>

    <line x1="470" y1="180" x2="205" y2="300" stroke="#5E5850" stroke-width="2" marker-end="url(#mpArrow)"/>
    <line x1="480" y1="180" x2="480" y2="300" stroke="#5E5850" stroke-width="2" marker-end="url(#mpArrow)"/>
    <line x1="490" y1="180" x2="755" y2="300" stroke="#5E5850" stroke-width="2" marker-end="url(#mpArrow)"/>

    <rect class="box-blue" x="70" y="305" width="250" height="155"/>
    <text x="195" y="345" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Мұғаліммен</text>
    <text x="195" y="368" text-anchor="middle" class="small">Supervised</text>
    <text x="195" y="404" text-anchor="middle" class="small" fill="#111111">дұрыс жауаптар бар</text>
    <text x="195" y="426" text-anchor="middle" class="small" fill="#111111">кіріс → жауап жұптарынан</text>

    <rect class="box-blue" x="355" y="305" width="250" height="155"/>
    <text x="480" y="345" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Мұғалімсіз</text>
    <text x="480" y="368" text-anchor="middle" class="small">Unsupervised</text>
    <text x="480" y="404" text-anchor="middle" class="small" fill="#111111">жауап жоқ</text>
    <text x="480" y="426" text-anchor="middle" class="small" fill="#111111">дерек құрылымын іздейміз</text>

    <rect class="box-blue" x="640" y="305" width="250" height="155"/>
    <text x="765" y="345" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Нығайту арқылы</text>
    <text x="765" y="368" text-anchor="middle" class="small">Reinforcement</text>
    <text x="765" y="404" text-anchor="middle" class="small" fill="#111111">марапат не айыппұл</text>
    <text x="765" y="426" text-anchor="middle" class="small" fill="#111111">әрекетті үйренеміз</text>

    <text x="480" y="520" class="text" text-anchor="middle" font-weight="700">Айырмасы: модель өз әрекетіне қандай жауап алады (және жауап бар ма)</text>
  </g>

  <g data-key="step2" data-only="1">
    <text x="250" y="150" text-anchor="middle" class="label" fill="#3576C0">кіріс (x)</text>
    <text x="650" y="150" text-anchor="middle" class="label" fill="#73B222">дұрыс жауап (y)</text>

    <rect class="box-blue" x="120" y="172" width="260" height="60"/>
    <text x="250" y="208" text-anchor="middle" class="text">жануар фотосы</text>
    <line x1="395" y1="202" x2="505" y2="202" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>
    <rect class="box-green" x="520" y="172" width="260" height="60"/>
    <text x="650" y="208" text-anchor="middle" class="text" font-weight="700" fill="#73B222">«мысық»</text>

    <rect class="box-blue" x="120" y="252" width="260" height="76"/>
    <text x="250" y="284" text-anchor="middle" class="text">үй ауданы, м²</text>
    <text x="250" y="306" text-anchor="middle" class="small">Ames Housing: ықшам үзінді</text>
    <line x1="395" y1="290" x2="505" y2="290" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>
    <rect class="box-green" x="520" y="252" width="260" height="76"/>
    <text x="650" y="296" text-anchor="middle" class="text" font-weight="700" fill="#73B222">бағасы: 215 000 $</text>

    <rect class="box-blue" x="120" y="348" width="260" height="60"/>
    <text x="250" y="384" text-anchor="middle" class="text">хат мәтіні</text>
    <line x1="395" y1="378" x2="505" y2="378" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>
    <rect class="box-green" x="520" y="348" width="260" height="60"/>
    <text x="650" y="384" text-anchor="middle" class="text" font-weight="700" fill="#73B222">«спам»</text>

    <text x="480" y="468" class="small" text-anchor="middle">Модель мұндай жұптарды көп көріп, жаңа кіріске дұрыс жауап беруді үйренеді</text>
  </g>

  <g data-key="step3" data-only="1">
    <text x="225" y="172" text-anchor="middle" class="label">белгілемесіз деректер</text>
    <rect class="box-gray" x="90" y="186" width="270" height="260"/>
    <circle cx="150" cy="248" r="6" fill="#5E5850"/>
    <circle cx="185" cy="282" r="6" fill="#5E5850"/>
    <circle cx="160" cy="320" r="6" fill="#5E5850"/>
    <circle cx="210" cy="262" r="6" fill="#5E5850"/>
    <circle cx="135" cy="298" r="6" fill="#5E5850"/>
    <circle cx="298" cy="392" r="6" fill="#5E5850"/>
    <circle cx="320" cy="362" r="6" fill="#5E5850"/>
    <circle cx="300" cy="420" r="6" fill="#5E5850"/>
    <circle cx="262" cy="402" r="6" fill="#5E5850"/>
    <circle cx="332" cy="408" r="6" fill="#5E5850"/>

    <line x1="372" y1="316" x2="452" y2="316" stroke="#C29E08" stroke-width="2.5" marker-end="url(#mpArrowY)"/>
    <text x="412" y="298" text-anchor="middle" class="small" font-weight="700" fill="#C29E08">құрылым</text>
    <text x="412" y="346" text-anchor="middle" class="small" font-weight="700" fill="#C29E08">табамыз</text>

    <text x="735" y="172" text-anchor="middle" class="label">модель топтарды тапты</text>
    <rect class="box-gray" x="600" y="186" width="270" height="260"/>
    <ellipse cx="690" cy="288" rx="78" ry="72" fill="#3576C0" fill-opacity="0.07" stroke="#3576C0" stroke-width="1.5" stroke-dasharray="5 4"/>
    <ellipse cx="798" cy="388" rx="58" ry="50" fill="#73B222" fill-opacity="0.07" stroke="#73B222" stroke-width="1.5" stroke-dasharray="5 4"/>
    <circle cx="660" cy="248" r="6" fill="#3576C0"/>
    <circle cx="695" cy="282" r="6" fill="#3576C0"/>
    <circle cx="670" cy="320" r="6" fill="#3576C0"/>
    <circle cx="720" cy="262" r="6" fill="#3576C0"/>
    <circle cx="645" cy="298" r="6" fill="#3576C0"/>
    <circle cx="790" cy="388" r="6" fill="#73B222"/>
    <circle cx="815" cy="366" r="6" fill="#73B222"/>
    <circle cx="795" cy="412" r="6" fill="#73B222"/>
    <circle cx="765" cy="398" r="6" fill="#73B222"/>
    <circle cx="822" cy="402" r="6" fill="#73B222"/>

    <text x="480" y="492" class="small" text-anchor="middle">Ұқсас объектілер кластерге жиналады. Заңдылықтар мен сығылған көріністер де осылай ізделеді</text>
  </g>

  <g data-key="step4" data-only="1">
    <rect class="box-blue" x="110" y="238" width="220" height="120"/>
    <text x="220" y="292" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Агент</text>
    <text x="220" y="320" text-anchor="middle" class="small">мыс., робот-қол</text>

    <rect class="box-gray" x="630" y="238" width="220" height="120"/>
    <text x="740" y="292" text-anchor="middle" class="text" font-weight="800">Орта</text>
    <text x="740" y="320" text-anchor="middle" class="small">әлем / есеп</text>

    <line x1="332" y1="270" x2="626" y2="270" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>
    <text x="480" y="258" text-anchor="middle" class="small" font-weight="700">әрекет</text>

    <line x1="628" y1="332" x2="334" y2="332" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>
    <text x="480" y="354" text-anchor="middle" class="small" font-weight="700">жаңа күй + сигнал</text>

    <rect class="box-green" x="250" y="408" width="210" height="56"/>
    <text x="355" y="442" text-anchor="middle" class="text" font-weight="700" fill="#73B222">+ сәттілікке марапат</text>
    <rect class="box-red" x="500" y="408" width="210" height="56"/>
    <text x="605" y="442" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">− қатеге айыппұл</text>

    <text x="480" y="512" class="small" text-anchor="middle">Мақсат: жиынтық марапат ең үлкен болатындай әрекеттерді таңдау</text>
  </g>

  <g data-key="step5" data-only="1">
    <rect class="box-blue" x="70" y="140" width="260" height="50"/>
    <text x="200" y="172" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Мұғаліммен</text>
    <rect class="box-blue" x="350" y="140" width="260" height="50"/>
    <text x="480" y="172" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Мұғалімсіз</text>
    <rect class="box-blue" x="630" y="140" width="260" height="50"/>
    <text x="760" y="172" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Нығайту арқылы</text>

    <rect class="box-gray" x="70" y="200" width="260" height="220"/>
    <rect class="box-gray" x="350" y="200" width="260" height="220"/>
    <rect class="box-gray" x="630" y="200" width="260" height="220"/>

    <text x="90" y="238" class="small">Кіріс:</text>
    <text x="90" y="260" class="text">дерек + белгілеме</text>
    <text x="90" y="308" class="small">Дұрыс жауап:</text>
    <text x="90" y="330" class="text" fill="#73B222" font-weight="700" style="font-size:91%">алдын ала берілген</text>
    <text x="90" y="378" class="small">Үйренеді:</text>
    <text x="90" y="400" class="text">жауапты қайталау</text>

    <text x="370" y="238" class="small">Кіріс:</text>
    <text x="370" y="260" class="text">тек дерек</text>
    <text x="370" y="308" class="small">Дұрыс жауап:</text>
    <text x="370" y="330" class="text" fill="#C30B0A" font-weight="700">жоқ</text>
    <text x="370" y="378" class="small">Үйренеді:</text>
    <text x="370" y="400" class="text">құрылым табу</text>

    <text x="650" y="238" class="small">Кіріс:</text>
    <text x="650" y="260" class="text">тәжірибе</text>
    <text x="650" y="308" class="small">Дұрыс жауап:</text>
    <text x="650" y="330" class="text" fill="#C29E08" font-weight="700">тек марапат</text>
    <text x="650" y="378" class="small">Үйренеді:</text>
    <text x="650" y="400" class="text">әрекет стратегиясы</text>

    <text x="480" y="478" class="small" text-anchor="middle">Дәл жауап • ештеңе • марапат: кері байланыстың үш түрі</text>
  </g>

  <g data-key="step6" data-only="1">
    <rect class="box-blue" x="320" y="120" width="320" height="48"/>
    <text x="480" y="151" text-anchor="middle" class="text" font-weight="800" fill="#3576C0">Мұғаліммен оқыту (Supervised)</text>

    <rect class="box-blue" x="60" y="288" width="190" height="100"/>
    <text x="155" y="334" text-anchor="middle" class="text" font-weight="700">кіріс x</text>
    <text x="155" y="360" text-anchor="middle" class="small">деректер</text>

    <line x1="256" y1="338" x2="372" y2="338" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>

    <rect class="box-dark" x="380" y="278" width="200" height="120"/>
    <text x="480" y="332" text-anchor="middle" font-size="20" font-weight="800" fill="#ffffff">Модель</text>
    <text x="480" y="360" text-anchor="middle" font-size="13" fill="#c7c7d1">қара жәшік</text>

    <line x1="586" y1="338" x2="702" y2="338" stroke="#5E5850" stroke-width="2.5" marker-end="url(#mpArrow)"/>

    <rect class="box-green" x="710" y="288" width="190" height="100"/>
    <text x="805" y="328" text-anchor="middle" class="text" font-weight="700" fill="#73B222">шығыс ŷ</text>
    <text x="805" y="352" text-anchor="middle" class="small" fill="#111111">дұрыс жауаппен</text>
    <text x="805" y="370" text-anchor="middle" class="small" fill="#111111">салыстырамыз</text>

    <text x="480" y="468" class="text" text-anchor="middle" font-weight="700">«Кіріс → модель → шығыс» үлгісі дәл осы жерде жұмыс істейді</text>
    <text x="480" y="500" class="small" text-anchor="middle">Бұл жәшікті кейін ашамыз, әзірге оған сырттан қараймыз</text>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · үш сала</div>
      <h4>ML үш салаға бөлінеді</h4>
      <p>Үш саланың айырмасы модельдің қалай үйренетінінде және қандай кері байланыс алатынында: мұғаліммен, мұғалімсіз және нығайту арқылы. Бұл бөлініс нақты алгоритм таңдалмай тұрып-ақ есептің табиғатын анықтайды.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · мұғаліммен</div>
      <h4>«Кіріс → дұрыс жауап» жұптарынан үйренеміз</h4>
      <p>Әр мысалдың (фото, үй ауданы, хат мәтіні) дұрыс жауабы алдын ала белгілі. Модель мұндай жұптарды көп көреді де, бұрын кездеспеген жаңа кіріске дұрыс жауап беруді үйренеді.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · мұғалімсіз</div>
      <h4>Құрылым дайын жауапсыз табылады</h4>
      <p>Белгілемелерді ешкім берген жоқ. Модель деректерден заңдылықты өзі іздейді: мысалы, оң жақтағы сызбадағыдай ұқсас объектілерді кластерлерге жинайды. Құрылымның басқа түрлері де осылай ізделеді: сығылған көріністер, аномалиялар.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · нығайту арқылы</div>
      <h4>Агент әрекет етіп, марапат не айыппұл алады</h4>
      <p>Агент ортада әрекеттерді сынап көреді, жаңа күй мен сигнал алады: сәттілікке марапат немесе қатеге айыппұл. Мақсат: уақыт өте жиналатын марапат ең үлкен болатындай әрекеттерді таңдау.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · кері байланыстың үш түрі</div>
      <h4>Айырма модель жауап ретінде не көретінінде</h4>
      <p>Мұғаліммен оқытуда жауап алдын ала берілген және дәл. Мұғалімсіз оқытуда жауап мүлде жоқ. Нығайту арқылы оқытуда тек марапат бар: ол сәттілікті бағалайды, бірақ дайын дұрыс жауапты айтпайды.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · әрі қарай қайдамыз</div>
      <h4>Әрі қарай мұғаліммен оқыту туралы айтамыз</h4>
      <p>«Кіріс → модель → шығыс» үлгісі осында жұмыс істейді: деректер бар, болжамды салыстыруға болатын дұрыс жауап бар. Бұл жәшікті кейін ашамыз, ал әзірге оған сырттан қараймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

## 2. Модель қара жәшік ретінде

Модельді екі тесігі бар жабық жәшік деп елестетейік. Біріне бірдеңе береміз, екіншісінен бірдеңе аламыз. Ішінде не болып жатқаны әзірге маңызды емес: бәлкім, онда сызықтық формула, бәлкім, шешім ағашы, бәлкім, жүз қабатты нейрондық желі бар. «Сырттан» қарағанда осының бәрі бір **функция**:

$$\text{шығыс} = f(\text{кіріс})$$

Мұндай көзқарас қарапайымдау сияқты көрінеді, бірақ ол мынаған мүмкіндік береді:

- **кез келген ML есебін** екі белгі бойынша **жіктеу**: *кірістің пішіні* және *шығыстың түрі*;
- **есептің қойылымын іске асырудан бөлу**: алдымен не беретінімізді және не алғымыз келетінін шешеміз, содан кейін ғана нақты модельді таңдаймыз;
- бір қарағанда мүлде бөлек есептердің (үй бағасын болжау, фотодан мысықты тану, келесі сөзді табу) бір ғана **кіріс → f → шығыс** үлгісіне сыятынын көру.

Әрі қарай жәшіктің екі жағын кезекпен қараймыз. Алдымен кірісте не болатынын, кейін шығыста не болатынын көреміз. Ал ішіне әдейі үңілмейміз: ол келесі мақаланың тақырыбы.
<div class="stage" id="stageBlackBox" tabindex="0">
  <div class="stage-figure">
<svg id="blackBoxOverview" viewBox="0 140 960 420" role="img" aria-label="Кіріс, модель және шығыс қара жәшік ретінде">
  <style>
    #blackBoxOverview { font-family: Helvetica, Arial, sans-serif; }
    #blackBoxOverview .text { font-size:16px; fill:#111111; }
    #blackBoxOverview .small { font-size:13px; fill:#5E5850; }
    #blackBoxOverview .box-blue { fill:#ffffff; stroke:#3576C0; stroke-width:1.5; rx:14; }
    #blackBoxOverview .box-yellow { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.5; rx:14; }
    #blackBoxOverview .box-green { fill:#F0FAF0; stroke:#73B222; stroke-width:1.5; rx:14; }
    #blackBoxOverview .box-red { fill:#FFF2F2; stroke:#C30B0A; stroke-width:1.5; rx:14; }
    #blackBoxOverview .box-dark { fill:#1b1d26; rx:16; }
  </style>
  <defs>
    <marker id="bbArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="step1" data-only="1">
    <rect class="box-blue" x="90" y="260" width="190" height="120"/><text x="185" y="310" class="text" text-anchor="middle" font-weight="700">Кіріс</text><text x="185" y="340" class="small" text-anchor="middle">біз беретін деректер</text>
    <line x1="285" y1="320" x2="388" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#bbArrow)"/><line x1="573" y1="320" x2="676" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#bbArrow)"/>
    <rect class="box-dark" x="395" y="245" width="170" height="150"/><text x="480" y="308" text-anchor="middle" font-size="20" font-weight="800" fill="#ffffff">Модель</text><text x="480" y="338" text-anchor="middle" font-size="14" fill="#c7c7d1">қара жәшік</text>
    <rect class="box-green" x="680" y="260" width="190" height="120"/><text x="775" y="310" class="text" text-anchor="middle" font-weight="700">Шығыс</text><text x="775" y="340" class="small" text-anchor="middle">модель жауабы</text>
    <text x="480" y="470" class="text" text-anchor="middle" font-weight="700">Әзірге жәшікті ашпаймыз. Екі жағына қараймыз: кіріс пен шығыс</text>
  </g>

  <g data-key="step2" data-only="1">
    <rect class="box-blue" x="70" y="160" width="210" height="110"/><text x="175" y="205" class="text" text-anchor="middle" font-weight="700">Кесте</text><text x="175" y="232" class="small" text-anchor="middle">пәтер, клиент, сатылым</text>
    <rect class="box-blue" x="70" y="285" width="210" height="110"/><text x="175" y="330" class="text" text-anchor="middle" font-weight="700">Сурет</text><text x="175" y="357" class="small" text-anchor="middle">сурет пиксельдері</text>
    <rect class="box-blue" x="70" y="410" width="210" height="110"/><text x="175" y="455" class="text" text-anchor="middle" font-weight="700">Мәтін</text><text x="175" y="482" class="small" text-anchor="middle">сөздер мен токендер</text>
    <line x1="285" y1="215" x2="388" y2="295" stroke="#5E5850" stroke-width="2.2" marker-end="url(#bbArrow)"/><line x1="285" y1="340" x2="388" y2="320" stroke="#5E5850" stroke-width="2.2" marker-end="url(#bbArrow)"/><line x1="285" y1="465" x2="388" y2="345" stroke="#5E5850" stroke-width="2.2" marker-end="url(#bbArrow)"/>
    <rect class="box-dark" x="395" y="245" width="170" height="150"/><text x="480" y="308" text-anchor="middle" font-size="20" font-weight="800" fill="#ffffff">Модель</text><text x="480" y="338" text-anchor="middle" font-size="14" fill="#c7c7d1">қара жәшік</text>
    <text x="770" y="310" class="small" text-anchor="middle">Бірақ модель үшін мұның</text><text x="770" y="330" class="small" text-anchor="middle">бәрі санға айналуы керек</text>
  </g>

  <g data-key="step3" data-only="1">
    <rect class="box-blue" x="80" y="280" width="200" height="90"/><text x="180" y="334" class="text" text-anchor="middle" font-weight="700">Кіріс x</text><line x1="285" y1="320" x2="388" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#bbArrow)"/><line x1="573" y1="320" x2="676" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#bbArrow)"/><rect class="box-dark" x="395" y="245" width="170" height="150"/><text x="480" y="308" text-anchor="middle" font-size="20" font-weight="800" fill="#ffffff">Модель</text><text x="480" y="338" text-anchor="middle" font-size="14" fill="#c7c7d1">қара жәшік</text>
    <rect class="box-green" x="690" y="180" width="200" height="70"/><text x="790" y="224" class="text" text-anchor="middle" font-weight="700">23.7 °C</text>
    <rect class="box-yellow" x="690" y="285" width="200" height="70"/><text x="790" y="329" class="text" text-anchor="middle" font-weight="700">«мысық»</text>
    <rect class="box-red" x="690" y="390" width="200" height="70"/><text x="790" y="433" class="text" text-anchor="middle" font-weight="700">токендер...</text>
    <text x="480" y="520" class="small" text-anchor="middle">Шығыс түрі есептің қандай екенін алдын ала айтады: регрессия, классификация, генерация, т.б.</text>
  </g>

  <g data-key="step4" data-only="1">
    <rect class="box-blue" x="80" y="270" width="200" height="100"/><text x="180" y="327" class="text" text-anchor="middle" font-weight="700">кіріс x</text>
    <line x1="286" y1="320" x2="372" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#bbArrow)"/>
    <rect class="box-yellow" x="380" y="230" width="200" height="180"/><text x="480" y="292" text-anchor="middle" font-size="34" font-weight="800" fill="#C29E08">f</text><text x="480" y="326" class="text" text-anchor="middle" font-weight="700">параметрлер</text><text x="480" y="352" class="small" text-anchor="middle">дерекпен таңдалады</text>
    <line x1="586" y1="320" x2="672" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#bbArrow)"/>
    <rect class="box-green" x="680" y="270" width="200" height="100"/><text x="780" y="327" class="text" text-anchor="middle" font-weight="700">шығыс ŷ</text>
    <text x="480" y="485" font-size="24" font-weight="800" text-anchor="middle" fill="#111111">ŷ = f(x)</text><text x="480" y="525" class="small" text-anchor="middle">Бұл мақалада кіріс пен шығысты бекітеміз. Жәшіктің ішіне кейін кіреміз.</text>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · сырттан</div>
      <h4>Модельдің кірісі, функциясы және шығысы бар</h4>
      <p>Жәшіктің бір тесігіне бірдеңе береміз, екіншісінен бірдеңе аламыз. Жәшікті әзірге ашпаймыз: алдымен екі жағын, кіріс пен шығысты талдаймыз, ал ішкі құрылысын келесі мақалаға қалдырамыз.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · әртүрлі кіріс</div>
      <h4>Кіріске әртүрлі деректер келуі мүмкін</h4>
      <p>Кесте, сурет және мәтін адамға әртүрлі көрінеді, бірақ модель үшін мұның бәрі санға айналуы керек. Айналдыру тәсілі деректің түріне байланысты, ал одан кейін жәшік бәрін бірдей өңдейді.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · әртүрлі шығыс</div>
      <h4>Шығыс та әртүрлі болады</h4>
      <p>Дәл сондай жәшік сан (23.7 °C), класс («мысық») немесе токендер тізбегін қайтара алады. Шығыс түрі есептің қандай екенін алдын ала айтады: регрессия, классификация, генерация және т.б.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · ішінде f функциясы</div>
      <h4>Ішінде f функциясы, сыртында сол үлгі</h4>
      <p>Оқыту f функциясының параметрлерін деректер бойынша таңдайды, бірақ сырттан формула сол күйі қалады: ŷ = f(x). Бұл мақалада кіріс пен шығысты бекітеміз, ал жәшіктің ішіне кейін қараймыз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

Жәшіктің ішінде параметрлер бар: оның не шығаратыны осы сандарға байланысты. Төмендегі жәшікте осындай үш параметр бар, әрқайсысын тұтқа сияқты бұрауға болады. Ішіндегі формуланы көрсетпейміз: кіріс бірдей болса да, тұтқалардың әр қалпы басқа шығыс беретініне қараңыз.

<div class="ai-live" id="vmKnobs">
  <div class="stage-figure">
<svg id="vmKnobsSvg" viewBox="0 0 900 400" role="img" aria-label="Үш параметр-тұтқасы бар қара жәшік: кіріс бекітілген, тұтқаларды бұрағанда ертеңгі температура болжамы өзгереді">
  <defs>
    <marker id="vmKnArrB" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto"><path d="M0,0 L8,3.5 L0,7 Z" fill="#3576C0"/></marker>
    <marker id="vmKnArrG" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto"><path d="M0,0 L8,3.5 L0,7 Z" fill="#73B222"/></marker>
  </defs>
  <g data-kn="main"></g>
  <g data-kn="days"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-slider"><label for="vmKnW1">w₁ тұтқасы <output id="vmKnW1Out">0.60</output></label>
      <input id="vmKnW1" type="range" min="0" max="1.5" step="0.01" value="0.6"></div>
    <div class="ai-slider"><label for="vmKnW2">w₂ тұтқасы <output id="vmKnW2Out">0.20</output></label>
      <input id="vmKnW2" type="range" min="-1" max="1" step="0.01" value="0.2"></div>
    <div class="ai-slider"><label for="vmKnB">b тұтқасы <output id="vmKnBOut">4.60</output></label>
      <input id="vmKnB" type="range" min="-2" max="12" step="0.01" value="4.6"></div>
    <div class="ai-live-btns" role="group" aria-label="Кіріске қай күнді беру керек">
      <button type="button" data-day="0" aria-pressed="true">1-күн</button>
      <button type="button" data-day="1" aria-pressed="false">2-күн</button>
      <button type="button" data-day="2" aria-pressed="false">3-күн</button>
      <button type="button" data-day="3" aria-pressed="false">4-күн</button>
    </div>
    <div class="ai-live-btns">
      <button type="button" data-kn-act="fit">Параметрлерді таңдау</button>
      <button type="button" data-kn-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Параметрлер · кіріс сол, шығыс басқа</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmKnobs');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  // четыре дня: температура сегодня (°C), облачность (баллы 0–10) → температура назавтра
  var DAYS = [[22, 2, 23.6], [15, 8, 15.3], [19, 5, 20.5], [26, 1, 27.4]];
  var START = [0.6, 0.2, 4.6];
  var BEST = [0.841, -0.385, 6.008];          // метод наименьших квадратов по четырём дням
  var RANGE = [[0, 1.5], [-1, 1], [-2, 12]];
  var NAMES = ['w₁', 'w₂', 'b'];
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function num(v, d) { return (v < 0 ? '−' : '') + Math.abs(v).toFixed(d); }
  function f(p, d) { return p[0] * d[0] + p[1] * d[1] + p[2]; }
  function mse(p) {
    var s = 0;
    DAYS.forEach(function (d) { var r = f(p, d) - d[2]; s += r * r; });
    return s / DAYS.length;
  }

  var g = svg.querySelector('[data-kn="main"]');
  // вход
  el('rect', { x: 20, y: 70, width: 220, height: 150, rx: 14, fill: '#F2F7FD', stroke: '#3576C0', 'stroke-width': 1.6 }, g);
  var inTitle = el('text', { x: 130, y: 100, 'font-size': 16, 'font-weight': 700, fill: '#3576C0', 'text-anchor': 'middle', 'font-family': F }, g, '');
  el('text', { x: 40, y: 140, 'font-size': 14, fill: '#5E5850', 'font-family': F }, g, 'бүгінгі температура');
  var inT = el('text', { x: 40, y: 164, 'font-size': 20, 'font-weight': 800, fill: '#111111', 'font-family': F }, g, '');
  el('text', { x: 40, y: 192, 'font-size': 14, fill: '#5E5850', 'font-family': F }, g, 'бұлттылық, балл');
  var inC = el('text', { x: 40, y: 214, 'font-size': 20, 'font-weight': 800, fill: '#111111', 'font-family': F }, g, '');
  el('line', { x1: 244, y1: 145, x2: 292, y2: 145, stroke: '#3576C0', 'stroke-width': 3, 'marker-end': 'url(#vmKnArrB)' }, g);

  // коробка с ручками
  el('rect', { x: 300, y: 40, width: 300, height: 220, rx: 18, fill: '#FAFAF7', stroke: '#1b1d26', 'stroke-width': 3 }, g);
  el('text', { x: 450, y: 104, 'font-size': 46, 'font-style': 'italic', 'font-weight': 700, fill: '#111111', 'text-anchor': 'middle', 'font-family': 'Georgia, serif' }, g, 'f');
  el('text', { x: 450, y: 284, 'font-size': 14, 'font-weight': 700, fill: '#8A6D00', 'text-anchor': 'middle', 'font-family': F }, g, 'параметрлер');
  var knobs = [0, 1, 2].map(function (k) {
    var cx = 360 + k * 90, cy = 170;
    var grp = el('g', {}, g);
    for (var t = -135; t <= 135; t += 45) {
      var a = t * Math.PI / 180;
      el('line', { x1: cx + 33 * Math.sin(a), y1: cy - 33 * Math.cos(a), x2: cx + 38 * Math.sin(a), y2: cy - 38 * Math.cos(a), stroke: '#C9C3B5', 'stroke-width': 2 }, grp);
    }
    el('circle', { cx: cx, cy: cy, r: 28, fill: '#FFFBEB', stroke: '#C29E08', 'stroke-width': 3 }, grp);
    var hand = el('line', { x1: cx, y1: cy, x2: cx, y2: cy - 22, stroke: '#8A6D00', 'stroke-width': 4, 'stroke-linecap': 'round' }, grp);
    el('text', { x: cx, y: cy + 52, 'font-size': 15, 'font-weight': 700, fill: '#8A6D00', 'text-anchor': 'middle', 'font-family': F }, grp, NAMES[k]);
    var val = el('text', { x: cx, y: cy + 70, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, grp, '');
    return { hand: hand, val: val, cx: cx, cy: cy };
  });
  el('line', { x1: 604, y1: 145, x2: 652, y2: 145, stroke: '#73B222', 'stroke-width': 3, 'marker-end': 'url(#vmKnArrG)' }, g);

  // выход
  el('text', { x: 665, y: 100, 'font-size': 14, fill: '#5E5850', 'font-family': F }, g, 'шығыс: ертеңгі болжам');
  var yHat = el('text', { x: 665, y: 150, 'font-size': 36, 'font-weight': 800, fill: '#4E8A12', 'font-family': F }, g, '');
  var yTrue = el('text', { x: 665, y: 184, 'font-size': 15, fill: '#111111', 'font-family': F }, g, '');
  var yErr = el('text', { x: 665, y: 210, 'font-size': 15, 'font-weight': 700, fill: '#C30B0A', 'font-family': F }, g, '');

  // четыре дня внизу
  var gd = svg.querySelector('[data-kn="days"]');
  el('text', { x: 20, y: 322, 'font-size': 14, fill: '#5E5850', 'font-family': F }, gd, 'сол тұтқалар барлық күнде:');
  var chips = DAYS.map(function (d, i) {
    var x = 215 + i * 165;
    var grp = el('g', { 'data-hit': i }, gd);
    var box = el('rect', { x: x, y: 300, width: 155, height: 62, rx: 10, fill: '#ffffff', stroke: '#E0DDD3', 'stroke-width': 1.4 }, grp);
    el('text', { x: x + 12, y: 322, 'font-size': 13, 'font-weight': 700, fill: '#3576C0', 'font-family': F }, grp, 'күн ' + (i + 1) + ': ' + d[0] + ' °C, бұлт ' + d[1]);
    var t = el('text', { x: x + 12, y: 344, 'font-size': 13, fill: '#111111', 'font-family': F }, grp, '');
    var e = el('text', { x: x + 12, y: 358, 'font-size': 11, fill: '#5E5850', 'font-family': F }, grp, '');
    grp.addEventListener('click', function () { setDay(i); });
    return { box: box, t: t, e: e };
  });
  var mseText = el('text', { x: 20, y: 386, 'font-size': 14, 'font-weight': 700, fill: '#C30B0A', 'font-family': F }, gd, '');

  var inputs = ['vmKnW1', 'vmKnW2', 'vmKnB'].map(function (id) { return document.getElementById(id); });
  var outs = ['vmKnW1Out', 'vmKnW2Out', 'vmKnBOut'].map(function (id) { return document.getElementById(id); });
  var dayBtns = Array.prototype.slice.call(root.querySelectorAll('[data-day]'));
  var fitBtn = root.querySelector('[data-kn-act="fit"]');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');

  var p = START.slice(), day = 0, state = 'start', timer = null;

  function note() {
    var d = DAYS[day], y = f(p, d);
    if (state === 'start') {
      return ['Тұтқалар кездейсоқ қойылған',
        'Кірісте 22 °C және бұлттылық 2 балл. Үш тұтқаның осындай қалпында жәшік шығаратын мән: ' + num(y, 1) +
        ' °C, ал келесі күні 23.6 °C болған. Кез келген тұтқаны бұраңыз: кіріс сол күйі қалады, шығыс өзгереді.'];
    }
    if (state === 'fit') {
      return ['Тұтқалар төрт күн бойынша таңдалды',
        'Таңдау нәтижесі: w₁ = ' + num(p[0], 2) + ', w₂ = ' + num(p[1], 2) + ', b = ' + num(p[2], 2) + '. Осы мәндермен төрт күндегі орташа квадраттық қате: ' +
        mse(p).toFixed(2) + ', осы үш тұтқамен одан кіші мән алу мүмкін емес. Бірінші күні ŷ = 23.7 °C, ал дұрысы 23.6. ' +
        'Әрі қарай тұтқаларға тиіспейді: жаңа күн үшін жәшік жай ғана ŷ = f(x) есептейді.'];
    }
    return ['Күн ' + (day + 1) + ': ŷ = ' + num(y, 1) + ' °C',
      'Дұрыс жауап ' + num(d[2], 1) + ' °C, қате ' + num(Math.abs(y - d[2]), 1) + ' °C. Төрт күннің бәріндегі орташа квадраттық қате: ' +
      mse(p).toFixed(2) + '. Бір күнге сәтті келген қалып басқа күндерді бұзуы мүмкін: күнді ауыстырып, тексеріңіз. ' +
      'Оқыту барлық мысалға бірден келетін бір қалыпты іздейді; «Параметрлерді таңдау» батырмасын басыңыз.'];
  }

  function render() {
    var d = DAYS[day], y = f(p, d);
    inTitle.textContent = 'кіріс x · күн ' + (day + 1);
    inT.textContent = d[0] + ' °C';
    inC.textContent = d[1];
    knobs.forEach(function (k, i) {
      var r = RANGE[i], a = (-135 + 270 * (p[i] - r[0]) / (r[1] - r[0])) * Math.PI / 180;
      k.hand.setAttribute('x2', k.cx + 22 * Math.sin(a));
      k.hand.setAttribute('y2', k.cy - 22 * Math.cos(a));
      k.val.textContent = num(p[i], 2);
      inputs[i].value = p[i];
      outs[i].textContent = num(p[i], 2);
    });
    yHat.textContent = 'ŷ = ' + num(y, 1) + ' °C';
    yTrue.textContent = 'дұрыс жауап y = ' + num(d[2], 1) + ' °C';
    yErr.textContent = 'қате |ŷ − y| = ' + Math.abs(y - d[2]).toFixed(1) + ' °C';
    chips.forEach(function (c, i) {
      var yi = f(p, DAYS[i]);
      c.box.setAttribute('stroke', i === day ? '#3576C0' : '#E0DDD3');
      c.box.setAttribute('stroke-width', i === day ? 2.6 : 1.4);
      c.t.textContent = 'ŷ = ' + num(yi, 1) + ',  y = ' + num(DAYS[i][2], 1);
      c.e.textContent = 'қате ' + Math.abs(yi - DAYS[i][2]).toFixed(1) + ' °C';
    });
    mseText.textContent = 'төрт күндегі орташа квадраттық қате: ' + mse(p).toFixed(2);
    dayBtns.forEach(function (b, i) { b.setAttribute('aria-pressed', i === day ? 'true' : 'false'); });
    fitBtn.disabled = state === 'fit';
    var n = note();
    titleEl.textContent = n[0];
    textEl.textContent = n[1];
  }

  function stop() { if (timer) { cancelAnimationFrame(timer); timer = null; } }
  function setDay(i) { day = i; if (state === 'start') state = 'manual'; render(); }
  function fit() {
    stop();
    var from = p.slice(), t0 = null;
    function frame(ts) {
      if (t0 === null) t0 = ts;
      var u = Math.min(1, (ts - t0) / 1400), e = u < 0.5 ? 2 * u * u : 1 - Math.pow(-2 * u + 2, 2) / 2;
      p = from.map(function (v, i) { return v + (BEST[i] - v) * e; });
      state = u < 1 ? 'manual' : 'fit';
      render();
      timer = u < 1 ? requestAnimationFrame(frame) : null;
    }
    timer = requestAnimationFrame(frame);
  }

  inputs.forEach(function (inp, i) {
    inp.addEventListener('input', function () { stop(); p[i] = +inp.value; state = 'manual'; render(); });
  });
  dayBtns.forEach(function (b, i) { b.addEventListener('click', function () { setDay(i); }); });
  fitBtn.addEventListener('click', fit);
  root.querySelector('[data-kn-act="reset"]').addEventListener('click', function () {
    stop(); p = START.slice(); day = 0; state = 'start'; render();
  });
  render();
})();
</script>

## 3. Кірісте не бар: бәрі сандарға келіп тіреледі

Бұл бөлімнің негізгі ойы біреу:

> **Модель «суреттермен», «мәтінмен» немесе «кестелермен» жұмыс істей алмайды. Ол тек сандармен**, яғни векторлармен, матрицалармен және тензорлармен **жұмыс істейді**.

Бастапқы деректер қандай әртүрлі болса да, жәшікке кірер алдында олар әрқашан пішіні бекітілген сандар жиынына айналады. Үш типтік жағдайды қарастырайық.

### 3.1. Кестелік деректер: ең негізгі түрі

Бұл ең таныс формат: **жолдары объектілерді сипаттайтын**, ал **бағандары олардың белгілерін** (сипаттамаларын) **беретін** кесте. Әр ұяшықта бір сан бар. Бір жол `x` **белгілер векторына**, ал бүкіл кесте пішіні `(n × m)` болатын **X матрицасына** айналады: `n` объект, `m` белгі. **Нысаналы баған y** бөлек шығарылады: біз соны болжағымыз келеді.

Классикалық ML-модельдердің барлығына дерлік деректер осы түрде беріледі. Сондықтан кестеден бастаған ыңғайлы: онда `X` те, `y` те, `f(белгілер) → жауап` идеясының өзі де ең анық көрінеді.
<div class="stage" id="stageTabular" tabindex="0">
  <div class="stage-figure">
<svg id="tabularDataViz" viewBox="0 100 960 490" role="img" aria-label="Кестелік деректер машиналық оқыту моделінің кірісі ретінде">
  <style>
    #tabularDataViz { font-family: Helvetica, Arial, sans-serif; }
    #tabularDataViz .text { font-size: 16px; fill: #111111; }
    #tabularDataViz .small { font-size: 13px; fill: #5E5850; }
    #tabularDataViz .label { font-size: 14px; font-weight: 700; fill: #111111; }
  </style>

  <g data-key="step1" data-only="1">
<g transform="translate(-50, 0)"><line x1="205" y1="158" x2="846.0" y2="158.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="855,158 846.0,164.0 846.0,152.0" fill="#5E5850"/><line x1="855" y1="158" x2="214.0" y2="158.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="205,158 214.0,152.0 214.0,164.0" fill="#5E5850"/><text x="530" y="148" class="label" text-anchor="middle">БАҒАНДАР = белгілер (сипаттамалар)</text><text class="label" text-anchor="middle" transform="translate(180, 313) rotate(-90)">ЖОЛДАР = объектілер</text><line x1="198" y1="225" x2="198.0" y2="392.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="198,401 192.0,392.0 204.0,392.0" fill="#5E5850"/><rect x="215" y="175" width="126" height="46" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="278" y="203" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Аудан</text><rect x="341" y="175" width="126" height="46" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="404" y="203" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Бөлме</text><rect x="467" y="175" width="126" height="46" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="530" y="203" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Қабат</text><rect x="593" y="175" width="126" height="46" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="656" y="203" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Жасы</text><rect x="719" y="175" width="126" height="46" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="782" y="203" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Баға, млн</text><rect x="215" y="221" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="278" y="249" font-size="15" fill="#111" text-anchor="middle">65</text><rect x="341" y="221" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="404" y="249" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="467" y="221" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="249" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="593" y="221" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="656" y="249" font-size="15" fill="#111" text-anchor="middle">10</text><rect x="719" y="221" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="782" y="249" font-size="15" fill="#111" text-anchor="middle">18</text><rect x="215" y="267" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="278" y="295" font-size="15" fill="#111" text-anchor="middle">80</text><rect x="341" y="267" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="404" y="295" font-size="15" fill="#111" text-anchor="middle">3</text><rect x="467" y="267" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="295" font-size="15" fill="#111" text-anchor="middle">7</text><rect x="593" y="267" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="656" y="295" font-size="15" fill="#111" text-anchor="middle">5</text><rect x="719" y="267" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="782" y="295" font-size="15" fill="#111" text-anchor="middle">25</text><rect x="215" y="313" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="278" y="341" font-size="15" fill="#111" text-anchor="middle">45</text><rect x="341" y="313" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="404" y="341" font-size="15" fill="#111" text-anchor="middle">1</text><rect x="467" y="313" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="341" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="593" y="313" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="656" y="341" font-size="15" fill="#111" text-anchor="middle">20</text><rect x="719" y="313" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="782" y="341" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="215" y="359" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="278" y="387" font-size="15" fill="#111" text-anchor="middle">120</text><rect x="341" y="359" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="404" y="387" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="467" y="359" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="387" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="593" y="359" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="656" y="387" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="719" y="359" width="126" height="46" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="782" y="387" font-size="15" fill="#111" text-anchor="middle">40</text><rect x="341" y="359" width="126" height="46" fill="none" stroke="#C29E08" stroke-width="3"/><line x1="404" y1="440" x2="404" y2="419" stroke="#C29E08" stroke-width="2"/><polygon points="404,409 410,419 398,419" fill="#C29E08"/><text x="404" y="458" class="small" fill="#C29E08" font-weight="700" text-anchor="middle">бір ұяшық = бір сан</text></g>
    <g transform="translate(80, 482)">
      <rect width="800" height="100" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="34" class="text" font-weight="700" text-anchor="middle">Модель үшін кез келген кесте сандардан құралған тіктөртбұрыш (матрица)</text>
      <text x="400" y="62" class="small" text-anchor="middle">Жолдар: жеке объектілер (мұнда 4 пәтер). Бағандар: олардың өлшенетін сипаттамалары.</text>
      <text x="400" y="84" class="small" text-anchor="middle">Әр ұяшықта бір мән бар. Бұл модель кірісіне қалай айналатынын әрі қарай көреміз.</text>
    </g>
  </g>

  <g data-key="step2" data-only="1">
<g transform="translate(-50, 0)"><rect x="230" y="120" width="120" height="42" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="290" y="146" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Аудан</text><rect x="350" y="120" width="120" height="42" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="410" y="146" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Бөлме</text><rect x="470" y="120" width="120" height="42" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="530" y="146" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Қабат</text><rect x="590" y="120" width="120" height="42" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="650" y="146" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Жасы</text><rect x="710" y="120" width="120" height="42" fill="#EFEFEC" stroke="#b6b6b6" stroke-width="1"/><text x="770" y="146" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Баға, млн</text><rect x="230" y="162" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="290" y="188" font-size="15" fill="#111" text-anchor="middle">65</text><rect x="350" y="162" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="410" y="188" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="470" y="162" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="188" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="590" y="162" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="650" y="188" font-size="15" fill="#111" text-anchor="middle">10</text><rect x="710" y="162" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="770" y="188" font-size="15" fill="#111" text-anchor="middle">18</text><rect x="230" y="204" width="120" height="42" fill="#FFF4D2" stroke="#dddddd" stroke-width="1"/><text x="290" y="230" font-size="15" fill="#111" text-anchor="middle">80</text><rect x="350" y="204" width="120" height="42" fill="#FFF4D2" stroke="#dddddd" stroke-width="1"/><text x="410" y="230" font-size="15" fill="#111" text-anchor="middle">3</text><rect x="470" y="204" width="120" height="42" fill="#FFF4D2" stroke="#dddddd" stroke-width="1"/><text x="530" y="230" font-size="15" fill="#111" text-anchor="middle">7</text><rect x="590" y="204" width="120" height="42" fill="#FFF4D2" stroke="#dddddd" stroke-width="1"/><text x="650" y="230" font-size="15" fill="#111" text-anchor="middle">5</text><rect x="710" y="204" width="120" height="42" fill="#FFF4D2" stroke="#dddddd" stroke-width="1"/><text x="770" y="230" font-size="15" fill="#111" text-anchor="middle">25</text><rect x="230" y="204" width="600" height="42" fill="none" stroke="#C29E08" stroke-width="3"/><rect x="230" y="246" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="290" y="272" font-size="15" fill="#111" text-anchor="middle">45</text><rect x="350" y="246" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="410" y="272" font-size="15" fill="#111" text-anchor="middle">1</text><rect x="470" y="246" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="272" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="590" y="246" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="650" y="272" font-size="15" fill="#111" text-anchor="middle">20</text><rect x="710" y="246" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="770" y="272" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="230" y="288" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="290" y="314" font-size="15" fill="#111" text-anchor="middle">120</text><rect x="350" y="288" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="410" y="314" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="470" y="288" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="530" y="314" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="590" y="288" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="650" y="314" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="710" y="288" width="120" height="42" fill="#fff" stroke="#dddddd" stroke-width="1"/><text x="770" y="314" font-size="15" fill="#111" text-anchor="middle">40</text><text x="846" y="230" class="small" fill="#C29E08" font-weight="700">→ №2 объект</text><line x1="530" y1="336" x2="530.0" y2="332.0" stroke="#C29E08" stroke-width="2"/><polygon points="530,322 536.0,332.0 524.0,332.0" fill="#C29E08"/><text x="530" y="362" class="small" fill="#C29E08" font-weight="700" text-anchor="middle">осы жолды аламыз</text></g><text x="166" y="428" font-size="20" font-weight="800" fill="#111" text-anchor="end">x⁽²⁾ =</text><text x="191" y="430" font-size="40" fill="#111" text-anchor="end">[</text><rect x="195" y="400" width="90" height="50" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.4"/><text x="240" y="432" font-size="18" font-weight="700" fill="#111" text-anchor="middle">80</text><text x="240" y="470" font-size="11" fill="#5E5850" text-anchor="middle">Аудан</text><rect x="315" y="400" width="90" height="50" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.4"/><text x="360" y="432" font-size="18" font-weight="700" fill="#111" text-anchor="middle">3</text><text x="360" y="470" font-size="11" fill="#5E5850" text-anchor="middle">Бөлме</text><rect x="435" y="400" width="90" height="50" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.4"/><text x="480" y="432" font-size="18" font-weight="700" fill="#111" text-anchor="middle">7</text><text x="480" y="470" font-size="11" fill="#5E5850" text-anchor="middle">Қабат</text><rect x="555" y="400" width="90" height="50" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.4"/><text x="600" y="432" font-size="18" font-weight="700" fill="#111" text-anchor="middle">5</text><text x="600" y="470" font-size="11" fill="#5E5850" text-anchor="middle">Жасы</text><rect x="675" y="400" width="90" height="50" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.4"/><text x="720" y="432" font-size="18" font-weight="700" fill="#111" text-anchor="middle">25</text><text x="720" y="470" font-size="11" fill="#5E5850" text-anchor="middle">Баға</text><text x="769" y="430" font-size="40" fill="#111">]</text>
    <g transform="translate(80, 488)">
      <rect width="800" height="82" rx="12" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Кесте жолы векторға айналады: реті бекітілген сандар тізімі</text>
      <text x="400" y="60" class="small" text-anchor="middle">Рет маңызды: 2-орын әрқашан «бөлме», 3-орын әрқашан «қабат». Модель ненің не екенін осылай біледі.</text>
    </g>
  </g>

  <g data-key="step3" data-only="1">
<rect x="175" y="160" width="118" height="46" fill="#DCEAFB" stroke="#b6b6b6" stroke-width="1"/><text x="234" y="188" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Аудан</text><rect x="293" y="160" width="118" height="46" fill="#DCEAFB" stroke="#b6b6b6" stroke-width="1"/><text x="352" y="188" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Бөлме</text><rect x="411" y="160" width="118" height="46" fill="#DCEAFB" stroke="#b6b6b6" stroke-width="1"/><text x="470" y="188" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Қабат</text><rect x="529" y="160" width="118" height="46" fill="#DCEAFB" stroke="#b6b6b6" stroke-width="1"/><text x="588" y="188" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Жасы</text><rect x="691" y="160" width="118" height="46" fill="#E2F2D2" stroke="#b6b6b6" stroke-width="1"/><text x="750" y="188" font-size="13.5" font-weight="700" fill="#111" text-anchor="middle">Баға, млн</text><rect x="175" y="206" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="234" y="234" font-size="15" fill="#111" text-anchor="middle">65</text><rect x="293" y="206" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="352" y="234" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="411" y="206" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="470" y="234" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="529" y="206" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="588" y="234" font-size="15" fill="#111" text-anchor="middle">10</text><rect x="691" y="206" width="118" height="46" fill="#F5FBEE" stroke="#dddddd" stroke-width="1"/><text x="750" y="234" font-size="15" fill="#111" text-anchor="middle">18</text><rect x="175" y="252" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="234" y="280" font-size="15" fill="#111" text-anchor="middle">80</text><rect x="293" y="252" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="352" y="280" font-size="15" fill="#111" text-anchor="middle">3</text><rect x="411" y="252" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="470" y="280" font-size="15" fill="#111" text-anchor="middle">7</text><rect x="529" y="252" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="588" y="280" font-size="15" fill="#111" text-anchor="middle">5</text><rect x="691" y="252" width="118" height="46" fill="#F5FBEE" stroke="#dddddd" stroke-width="1"/><text x="750" y="280" font-size="15" fill="#111" text-anchor="middle">25</text><rect x="175" y="298" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="234" y="326" font-size="15" fill="#111" text-anchor="middle">45</text><rect x="293" y="298" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="352" y="326" font-size="15" fill="#111" text-anchor="middle">1</text><rect x="411" y="298" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="470" y="326" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="529" y="298" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="588" y="326" font-size="15" fill="#111" text-anchor="middle">20</text><rect x="691" y="298" width="118" height="46" fill="#F5FBEE" stroke="#dddddd" stroke-width="1"/><text x="750" y="326" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="175" y="344" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="234" y="372" font-size="15" fill="#111" text-anchor="middle">120</text><rect x="293" y="344" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="352" y="372" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="411" y="344" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="470" y="372" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="529" y="344" width="118" height="46" fill="#F5F9FE" stroke="#dddddd" stroke-width="1"/><text x="588" y="372" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="691" y="344" width="118" height="46" fill="#F5FBEE" stroke="#dddddd" stroke-width="1"/><text x="750" y="372" font-size="15" fill="#111" text-anchor="middle">40</text><line x1="175" y1="406" x2="647" y2="406" stroke="#3576C0" stroke-width="2"/><line x1="175" y1="406" x2="175" y2="398" stroke="#3576C0" stroke-width="2"/><line x1="647" y1="406" x2="647" y2="398" stroke="#3576C0" stroke-width="2"/><text x="411" y="432" font-size="22" font-weight="800" fill="#3576C0" text-anchor="middle">X: белгілер (кіріс)</text><line x1="691" y1="406" x2="809" y2="406" stroke="#73B222" stroke-width="2"/><line x1="691" y1="406" x2="691" y2="398" stroke="#73B222" stroke-width="2"/><line x1="809" y1="406" x2="809" y2="398" stroke="#73B222" stroke-width="2"/><text x="750" y="432" font-size="22" font-weight="800" fill="#73B222" text-anchor="middle">y: нысана</text>
    <g transform="translate(80, 460)">
      <rect width="800" height="110" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">X: белгілі нәрсе. y: болжау керек нәрсе.</text>
      <text x="400" y="60" class="small" text-anchor="middle">Белгілер (аудан, бөлме, қабат, жасы) → нысана (баға). Нысана әдетте бір баған алады.</text>
      <text x="400" y="82" class="small" text-anchor="middle">Регрессия сан (баға), классификация класс белгілемесін болжайды (мысалы, «қымбат / арзан»).</text>
      <text x="400" y="102" class="small" text-anchor="middle">Қай баған нысана болатынын есепке қарай өзіміз шешеміз.</text>
    </g>
  </g>

  <g data-key="step4" data-only="1">
<text x="268" y="165" font-size="10.5" fill="#5E5850" text-anchor="middle">Аудан</text><text x="334" y="165" font-size="10.5" fill="#5E5850" text-anchor="middle">Бөлме</text><text x="400" y="165" font-size="10.5" fill="#5E5850" text-anchor="middle">Қабат</text><text x="466" y="165" font-size="10.5" fill="#5E5850" text-anchor="middle">Жасы</text><rect x="235" y="175" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="268" y="203" font-size="15" fill="#111" text-anchor="middle">65</text><rect x="301" y="175" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="334" y="203" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="367" y="175" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="400" y="203" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="433" y="175" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="466" y="203" font-size="15" fill="#111" text-anchor="middle">10</text><rect x="235" y="221" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="268" y="249" font-size="15" fill="#111" text-anchor="middle">80</text><rect x="301" y="221" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="334" y="249" font-size="15" fill="#111" text-anchor="middle">3</text><rect x="367" y="221" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="400" y="249" font-size="15" fill="#111" text-anchor="middle">7</text><rect x="433" y="221" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="466" y="249" font-size="15" fill="#111" text-anchor="middle">5</text><rect x="235" y="267" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="268" y="295" font-size="15" fill="#111" text-anchor="middle">45</text><rect x="301" y="267" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="334" y="295" font-size="15" fill="#111" text-anchor="middle">1</text><rect x="367" y="267" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="400" y="295" font-size="15" fill="#111" text-anchor="middle">2</text><rect x="433" y="267" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="466" y="295" font-size="15" fill="#111" text-anchor="middle">20</text><rect x="235" y="313" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="268" y="341" font-size="15" fill="#111" text-anchor="middle">120</text><rect x="301" y="313" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="334" y="341" font-size="15" fill="#111" text-anchor="middle">4</text><rect x="367" y="313" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="400" y="341" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="433" y="313" width="66" height="46" fill="#F5F9FE" stroke="#3576C0" stroke-width="0.8"/><text x="466" y="341" font-size="15" fill="#111" text-anchor="middle">2</text><path d="M 227 175 L 227 359 M 227 175 L 233 175 M 227 359 L 233 359" stroke="#3576C0" stroke-width="2.5" fill="none"/><path d="M 507 175 L 507 359 M 507 175 L 501 175 M 507 359 L 501 359" stroke="#3576C0" stroke-width="2.5" fill="none"/><text x="367" y="141" font-size="26" font-weight="800" fill="#3576C0" text-anchor="middle">X</text><line x1="209" y1="175" x2="209.0" y2="351.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="209,359 203.0,351.0 215.0,351.0" fill="#5E5850"/><line x1="209" y1="359" x2="209.0" y2="183.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="209,175 215.0,183.0 203.0,183.0" fill="#5E5850"/><text class="small" text-anchor="middle" transform="translate(195, 267) rotate(-90)">n = 4 объект</text><line x1="235" y1="381" x2="491.0" y2="381.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="499,381 491.0,387.0 491.0,375.0" fill="#5E5850"/><line x1="499" y1="381" x2="243.0" y2="381.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="235,381 243.0,375.0 243.0,387.0" fill="#5E5850"/><text x="367" y="399" class="small" text-anchor="middle">m = 4 белгі</text><text x="685" y="165" font-size="10.5" fill="#5E5850" text-anchor="middle">Баға</text><rect x="640" y="175" width="90" height="46" fill="#F5FBEE" stroke="#73B222" stroke-width="0.8"/><text x="685" y="203" font-size="15" fill="#111" text-anchor="middle">18</text><rect x="640" y="221" width="90" height="46" fill="#F5FBEE" stroke="#73B222" stroke-width="0.8"/><text x="685" y="249" font-size="15" fill="#111" text-anchor="middle">25</text><rect x="640" y="267" width="90" height="46" fill="#F5FBEE" stroke="#73B222" stroke-width="0.8"/><text x="685" y="295" font-size="15" fill="#111" text-anchor="middle">12</text><rect x="640" y="313" width="90" height="46" fill="#F5FBEE" stroke="#73B222" stroke-width="0.8"/><text x="685" y="341" font-size="15" fill="#111" text-anchor="middle">40</text><path d="M 632 175 L 632 359 M 632 175 L 638 175 M 632 359 L 638 359" stroke="#73B222" stroke-width="2.5" fill="none"/><path d="M 738 175 L 738 359 M 738 175 L 732 175 M 738 359 L 732 359" stroke="#73B222" stroke-width="2.5" fill="none"/><text x="685" y="141" font-size="26" font-weight="800" fill="#73B222" text-anchor="middle">y</text>
    <g transform="translate(80, 430)">
      <rect width="800" height="140" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">ML-дегі деректердің стандартты пішіні</text>
      <text x="400" y="62" font-size="16" text-anchor="middle"><tspan fill="#3576C0" font-weight="700">X: пішіні (n × m) = (4 × 4)</tspan><tspan fill="#5E5850">     ·     </tspan><tspan fill="#73B222" font-weight="700">y: пішіні (n,) = (4,)</tspan></text>
      <text x="400" y="90" class="small" text-anchor="middle">n объектілер (samples) санын, m белгілер (features) санын білдіреді. Әр объектінің y-те өз жауабы бар.</text>
      <text x="400" y="112" class="small" text-anchor="middle">Іс жүзінде жолдар миллиондап, ал бағандар ондап немесе мыңдап болады.</text>
      <text x="400" y="132" class="small" text-anchor="middle">Классикалық ML-модельдердің барлығына дерлік деректер осы түрде беріледі.</text>
    </g>
  </g>

  <g data-key="step5" data-only="1">
<text x="190" y="136" class="label" fill="#3576C0" text-anchor="middle">бір пәтердің белгілері</text><rect x="80" y="150" width="220" height="40" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.3"/><text x="96" y="175" font-size="15" fill="#111">Аудан: 65</text><rect x="80" y="196" width="220" height="40" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.3"/><text x="96" y="221" font-size="15" fill="#111">Бөлме: 2</text><rect x="80" y="242" width="220" height="40" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.3"/><text x="96" y="267" font-size="15" fill="#111">Қабат: 4</text><rect x="80" y="288" width="220" height="40" rx="6" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.3"/><text x="96" y="313" font-size="15" fill="#111">Жасы: 10</text><text x="190" y="350" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">вектор x = [65, 2, 4, 10]</text><line x1="310" y1="239" x2="377" y2="239" stroke="#5E5850" stroke-width="2.5"/><polygon points="390,239 377,245 377,233" fill="#5E5850"/><rect x="400" y="184" width="160" height="110" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.5"/><text x="480" y="230" font-size="30" font-weight="800" fill="#C29E08" text-anchor="middle">f</text><text x="480" y="262" class="small" text-anchor="middle">модель</text><text x="480" y="280" class="small" text-anchor="middle">(функция)</text><line x1="570" y1="239" x2="637" y2="239" stroke="#5E5850" stroke-width="2.5"/><polygon points="650,239 637,245 637,233" fill="#5E5850"/><rect x="660" y="197" width="220" height="84" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="770" y="227" class="small" fill="#73B222" font-weight="700" text-anchor="middle">баға болжамы</text><text x="770" y="261" font-size="24" font-weight="800" fill="#111" text-anchor="middle">ŷ ≈ 18 млн</text><text x="480" y="384" font-size="22" font-weight="800" text-anchor="middle"><tspan fill="#C29E08">f</tspan><tspan fill="#111">(</tspan><tspan fill="#3576C0">X</tspan><tspan fill="#111">) → </tspan><tspan fill="#73B222">y</tspan></text>
    <g transform="translate(80, 410)">
      <rect width="800" height="165" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Машиналық оқытудың мақсаты: мынадай f табу</text>
      <text x="400" y="60" class="small" text-anchor="middle">...әр объект үшін f(белгілер) болжамы шын y жауабына жақын болуы керек.</text>
      <text x="400" y="82" class="small" text-anchor="middle">Кіріс пішіні әрқашан бірдей: ұзындығы m болатын белгілер векторы.</text>
      <text x="400" y="104" class="small" text-anchor="middle">Шығыста бір сан (регрессия) немесе класс белгілемесі (классификация).</text>
      <text x="400" y="132" class="small" text-anchor="middle" font-weight="700">f деректер бойынша қалай таңдалатынын (оқыту) бөлек талдаймыз.</text>
      <text x="400" y="152" class="small" text-anchor="middle">Модель кірісі = X матрицасы, одан y-ті алғымыз келеді.</text>
    </g>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · кесте матрица ретінде</div>
      <h4>Кестелік деректер матрица құрайды</h4>
      <p>Excel не CSV файлындағыдай: сандардан тұратын жолдар мен бағандар. Жолдар жеке объектілерді (мұнда 4 пәтер), бағандар олардың өлшенетін сипаттамаларын сипаттайды, ал әр ұяшықта бір сан бар.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · жол вектор ретінде</div>
      <h4>Бір бақылау = жол = вектор</h4>
      <p>Әр объект реттелген сандар жиынымен сипатталады. Рет маңызды: 2-орын әрқашан «бөлме», 3-орын әрқашан «қабат». Модель баған атауларын көрмесе де, ненің не екенін осылай біледі.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · X пен y</div>
      <h4>Белгілер (X) және нысана (y)</h4>
      <p>Бағандар біз білетін нәрсеге (X белгілері) және болжағымыз келетін нәрсеге (y нысанасы, әдетте бір баған) бөлінеді. Қай баған нысана болатынын есепке қарай өзіміз шешеміз.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · бүкіл деректер жиыны</div>
      <h4>Бүкіл деректер жиыны: X матрицасы және y векторы</h4>
      <p>n объект × m белгі пішіні (n × m) болатын X матрицасын және ұзындығы n болатын y жауаптар бағанын береді. Іс жүзінде жолдар миллиондап, бағандар ондап немесе мыңдап болады, бірақ пішін әрқашан осындай.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · y-ті X бойынша болжау</div>
      <h4>Есеп: y-ті X бойынша болжау</h4>
      <p>Бір пәтердің белгілері бойынша нысананы, яғни баға болжамын шығаратын f функциясы керек. Кіріс пішіні әрқашан бірдей: ұзындығы m болатын белгілер векторы. Лайықты f іздеуді оқыту деп атайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

Сол қадамдардан өз қолыңызбен өтуге болады. Жолды шертіңіз, төменде оның белгілер векторы шығады. Баған тақырыбын шертсеңіз, ол y нысанасына айналады: қай бағанды болжайтынымызды өзіміз шешеміз. «Бағандарды ауыстыру» батырмасы вектордағы белгілер ретінің неге маңызды екенін көрсетеді.

<div class="ai-live" id="vmTable">
  <div class="stage-figure">
<svg id="vmTableSvg" viewBox="0 0 900 400" role="img" aria-label="Пәтерлер кестесі: жол белгілер векторына айналады, таңдалған баған y нысанасы болады, қалғандары X матрицасын құрайды">
  <g data-tb="table"></g>
  <g data-tb="side"></g>
  <g data-tb="vec"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-live-btns">
      <button type="button" data-tb-act="shuffle" aria-pressed="false">Бағандарды ауыстыру</button>
      <button type="button" data-tb-act="add">Пәтер қосу</button>
      <button type="button" data-tb-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Кесте · жол вектор ретінде</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmTable');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var COLS = ['Аудан', 'Бөлме', 'Қабат', 'Жасы', 'Баға, млн'];
  var GEN = ['аудан', 'бөлме', 'қабат', 'жасы', 'баға'];
  var ROWS = [[65, 2, 4, 10, 18], [80, 3, 7, 5, 25], [45, 1, 2, 20, 12], [120, 4, 12, 2, 40]];
  var EXTRA = [[52, 2, 9, 35, 14], [95, 3, 5, 8, 31]];
  var SUP = ['⁰', '¹', '²', '³', '⁴', '⁵', '⁶'];
  var SHUFFLED = [1, 0, 3, 2, 4];
  var TX = 70, CW = 96, HY = 44, HH = 34, RH = 32;
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function clear(g) { while (g.firstChild) g.removeChild(g.firstChild); }
  var gt = svg.querySelector('[data-tb="table"]');
  var gs = svg.querySelector('[data-tb="side"]');
  var gv = svg.querySelector('[data-tb="vec"]');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');
  var shBtn = root.querySelector('[data-tb-act="shuffle"]');
  var addBtn = root.querySelector('[data-tb-act="add"]');

  var rows, sel, target, shuffled, last;
  function reset() { rows = ROWS.map(function (r) { return r.slice(); }); sel = 1; target = 4; shuffled = false; last = 'start'; }
  reset();

  function render() {
    [gt, gs, gv].forEach(clear);
    var order = (shuffled ? SHUFFLED : [0, 1, 2, 3, 4]).filter(function (c) { return c !== target; });
    var disp = order.concat([target]), n = rows.length, m = order.length;

    // таблица: признаки слева, цель справа
    el('text', { x: TX, y: 26, 'font-size': 13, 'font-weight': 700, fill: '#3576C0', 'font-family': F }, gt, 'X белгілері');
    el('text', { x: TX + m * CW + 10, y: 26, 'font-size': 13, 'font-weight': 700, fill: '#4E8A12', 'font-family': F }, gt, 'y нысанасы');
    disp.forEach(function (c, k) {
      var x = TX + k * CW + (k === m ? 10 : 0), isT = c === target;
      var g = el('g', { 'data-hit': '1' }, gt);
      el('rect', { x: x, y: HY, width: CW - 4, height: HH, rx: 6, fill: isT ? '#73B222' : '#3576C0' }, g);
      el('text', { x: x + (CW - 4) / 2, y: HY + 22, 'font-size': 13, 'font-weight': 700, fill: '#ffffff', 'text-anchor': 'middle', 'font-family': F }, g, COLS[c]);
      g.addEventListener('click', function () { if (c !== target) { target = c; last = 'target'; render(); } });
      rows.forEach(function (r, i) {
        var y = HY + HH + 4 + i * RH;
        el('rect', { x: x, y: y, width: CW - 4, height: RH - 4, rx: 4, fill: isT ? '#F0FAF0' : '#F2F7FD' }, gt);
        el('text', { x: x + (CW - 4) / 2, y: y + 19, 'font-size': 15, 'font-weight': i === sel ? 800 : 400, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, gt, r[c]);
      });
    });
    rows.forEach(function (r, i) {
      var y = HY + HH + 4 + i * RH;
      var g = el('g', { 'data-hit': '1' }, gt);
      el('rect', { x: 18, y: y - 2, width: TX + (m + 1) * CW + 16 - 18, height: RH, fill: 'transparent' }, g);
      el('text', { x: TX - 12, y: y + 19, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, g, 'пәт. ' + (i + 1));
      g.addEventListener('click', function () { sel = i; last = 'row'; render(); });
    });
    var sy = HY + HH + 4 + sel * RH;
    el('rect', { x: TX - 4, y: sy - 4, width: (m + 1) * CW + 14, height: RH + 4, rx: 7, fill: 'none', stroke: '#C30B0A', 'stroke-width': 2.5, 'pointer-events': 'none' }, gt);

    // справа: формы X и y
    var bx = 640, by = 52, c = 15;
    el('text', { x: bx, y: 30, 'font-size': 15, 'font-weight': 800, fill: '#3576C0', 'font-family': F }, gs, 'X');
    for (var i = 0; i < n; i++) for (var j = 0; j < m; j++) {
      el('rect', { x: bx + j * c, y: by + i * c, width: c - 2, height: c - 2, rx: 2, fill: i === sel ? '#3576C0' : '#B9D0EA' }, gs);
    }
    var yx = bx + m * c + 30;
    el('text', { x: yx, y: 30, 'font-size': 15, 'font-weight': 800, fill: '#4E8A12', 'font-family': F }, gs, 'y');
    for (var q = 0; q < n; q++) el('rect', { x: yx, y: by + q * c, width: c - 2, height: c - 2, rx: 2, fill: q === sel ? '#73B222' : '#CFE6B5' }, gs);
    el('text', { x: bx, y: by + n * c + 26, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'font-family': F }, gs, 'X: (n × m) = (' + n + ' × ' + m + ')');
    el('text', { x: bx, y: by + n * c + 48, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'font-family': F }, gs, 'y: (n,) = (' + n + ',)');
    el('text', { x: bx, y: by + n * c + 70, 'font-size': 12, fill: '#5E5850', 'font-family': F }, gs, 'n жол-объект, m белгі');

    // внизу: вектор выбранной строки
    var vy = 310, r = rows[sel], sup = '⁽' + SUP[sel + 1] + '⁾';
    var xl = el('text', { x: 24, y: vy + 26, 'font-size': 20, 'font-weight': 800, fill: '#3576C0', 'font-family': F }, gv, 'x');
    el('tspan', { dy: -9, 'font-size': 13 }, xl, '(' + (sel + 1) + ')');
    el('tspan', { dy: 9, 'font-size': 20 }, xl, ' =');
    order.forEach(function (col, k) {
      var x = 96 + k * 84;
      el('rect', { x: x, y: vy, width: 76, height: 38, rx: 6, fill: '#F2F7FD', stroke: '#3576C0', 'stroke-width': 1.5 }, gv);
      el('text', { x: x + 38, y: vy + 26, 'font-size': 18, 'font-weight': 800, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, gv, r[col]);
      el('text', { x: x + 38, y: vy + 58, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, gv, 'орын ' + (k + 1));
      el('text', { x: x + 38, y: vy + 74, 'font-size': 12, fill: '#3576C0', 'text-anchor': 'middle', 'font-family': F }, gv, COLS[col].split(',')[0].toLowerCase());
    });
    var ex = 96 + m * 84 + 14;
    var yl = el('text', { x: ex, y: vy + 26, 'font-size': 20, 'font-weight': 800, fill: '#4E8A12', 'font-family': F }, gv, '→  y');
    el('tspan', { dy: -9, 'font-size': 13 }, yl, '(' + (sel + 1) + ')');
    el('tspan', { dy: 9, 'font-size': 20 }, yl, ' = ' + r[target]);
    el('text', { x: ex + 30, y: vy + 58, 'font-size': 12, fill: '#4E8A12', 'font-family': F }, gv, COLS[target].toLowerCase());

    shBtn.setAttribute('aria-pressed', shuffled ? 'true' : 'false');
    addBtn.disabled = rows.length >= ROWS.length + EXTRA.length;
    var vec = '[' + order.map(function (col) { return r[col]; }).join(', ') + ']';
    var N;
    if (last === 'shuffle') {
      N = shuffled
        ? ['Бағандар ауысты: x' + sup + ' = ' + vec,
           'Сандар сол күйі, бірақ енді бірінші орында бөлме саны, екіншіде аудан тұр. Модель баған атауларын көрмейді: ол белгіні тек вектордағы орны бойынша таниды. ' +
           'Бұрынғы ретпен оқытылған модель ' + r[order[0]] + ' санын аудан деп оқып, мағынасыз жауап береді. Сондықтан бағандар ретін бір рет бекітіп, оқытуда да, болжауда да сақтайды.']
        : ['Рет қалпына келді: x' + sup + ' = ' + vec, 'Аудан қайтадан бірінші орында, бөлме екіншіде. Модель үшін бұл өзі үйренген рет.'];
    } else if (last === 'target') {
      N = ['Енді нысана мына баған: «' + COLS[target] + '»',
        'Енді модель қалған төрт баған бойынша мынаны табады: ' + GEN[target] + '. Кесте сол, есеп басқа: қай бағанды y жауабы деп алуды есептің қойылымы шешеді. ' +
        'Қалған бағандар X белгілеріне айналды.'];
    } else if (last === 'add') {
      N = ['Пәтерлер саны: ' + n + '. X пішіні (' + n + ' × ' + m + ')',
        'Жаңа пәтер X-ке бір жол, y-ке бір сан қосты. Белгілер саны m өзгерген жоқ: әр пәтерді сипаттайтын вектордың ұзындығы бұрынғыдай ' + m +
        '. Нақты деректерде жолдар миллиондап болады, ал пішін сол күйі қалады.'];
    } else {
      N = ['Пәтер ' + (sel + 1) + ': x' + sup + ' = ' + vec + ', y' + sup + ' = ' + r[target],
        'Кесте жолы векторға айналды, ұзындығы ' + m + ' сан. y жауабына кеткен баған: «' + COLS[target] + '». Осы бағансыз бүкіл кесте X матрицасын береді, пішіні (' + n + ' × ' + m +
        '), ал бағанның өзі y-ті береді, пішіні (' + n + ',). Модель X бойынша y-ті болжауды үйренеді.'];
    }
    titleEl.textContent = N[0];
    textEl.textContent = N[1];
  }

  shBtn.addEventListener('click', function () { shuffled = !shuffled; last = 'shuffle'; render(); });
  addBtn.addEventListener('click', function () {
    if (rows.length < ROWS.length + EXTRA.length) { rows.push(EXTRA[rows.length - ROWS.length].slice()); sel = rows.length - 1; last = 'add'; render(); }
  });
  root.querySelector('[data-tb-act="reset"]').addEventListener('click', function () { reset(); render(); });
  render();
})();
</script>

### 3.2. Суреттер де сандардан тұрады

Адам суреттен мысықты көреді. Компьютер **сандар торын** көреді. Әр пиксель сан сақтайды (сұр суретте 0-ден 255-ке дейінгі бір сан), ал түрлі түсті суретте **үш сан** (R, G, B). Үш түс арнасын қабаттап қойсақ, пішіні `биіктік × ені × арналар` болатын **3D-тензор** шығады.

Модель үшін суретте түбегейлі жаңа ештеңе жоқ: ол да сандар матрицасы (немесе тензоры), тек кесте жолынан үлкенірек.
<div class="stage" id="stageImagePixels" tabindex="0">
  <div class="stage-figure">
<svg id="howComputerSeesImage" viewBox="0 100 960 500" role="img" aria-label="Компьютер түрлі түсті суретті қалай көреді">
  <style>
    #howComputerSeesImage { font-family: Helvetica, Arial, sans-serif; }
    #howComputerSeesImage .text { font-size: 16px; fill: #111111; }
    #howComputerSeesImage .small { font-size: 13px; fill: #5E5850; }
    #howComputerSeesImage .label { font-size: 14px; font-weight: 700; fill: #111111; }
  </style>

  <g data-key="step1" data-only="1">
    <text x="200" y="170" class="label" text-anchor="middle">АДАМ КӨРЕТІНІ</text>
    <rect x="110" y="190" width="60" height="60" fill="rgb(220,70,70)"/><rect x="170" y="190" width="60" height="60" fill="rgb(250,200,80)"/><rect x="230" y="190" width="60" height="60" fill="rgb(90,180,90)"/><rect x="110" y="250" width="60" height="60" fill="rgb(80,150,220)"/><rect x="170" y="250" width="60" height="60" fill="rgb(220,130,200)"/><rect x="230" y="250" width="60" height="60" fill="rgb(200,200,200)"/><rect x="110" y="310" width="60" height="60" fill="rgb(240,150,60)"/><rect x="170" y="310" width="60" height="60" fill="rgb(60,60,150)"/><rect x="230" y="310" width="60" height="60" fill="rgb(40,40,40)"/><rect x="110" y="190" width="180" height="180" fill="none" stroke="#111" stroke-width="1.5"/>
    <text x="200" y="395" class="small" text-anchor="middle">3 × 3 пиксель (үлкейтілген)</text>

    <line x1="305" y1="280" x2="375" y2="280" stroke="#5E5850" stroke-width="2.5"/>
    <polygon points="375,280 362,274 362,286" fill="#5E5850"/>

    <text x="635" y="170" class="label" text-anchor="middle">КОМПЬЮТЕР КӨРЕТІНІ</text>
    <rect x="395" y="190" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="475" y="225" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">220</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">70</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">70</tspan></text><rect x="555" y="190" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="635" y="225" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">250</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">200</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">80</tspan></text><rect x="715" y="190" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="795" y="225" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">90</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">180</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">90</tspan></text><rect x="395" y="250" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="475" y="285" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">80</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">150</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">220</tspan></text><rect x="555" y="250" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="635" y="285" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">220</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">130</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">200</tspan></text><rect x="715" y="250" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="795" y="285" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">200</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">200</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">200</tspan></text><rect x="395" y="310" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="475" y="345" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">240</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">150</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">60</tspan></text><rect x="555" y="310" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="635" y="345" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">60</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">60</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">150</tspan></text><rect x="715" y="310" width="160" height="60" fill="#ffffff" stroke="#3576C0" stroke-width="1"/><text x="795" y="345" font-size="15" font-weight="700" text-anchor="middle"><tspan fill="#C30B0A">40</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#73B222">40</tspan><tspan fill="#5E5850">,&#160;</tspan><tspan fill="#3576C0">40</tspan></text>
    <text x="635" y="395" class="small" text-anchor="middle">сол тор, бірақ әр пикселінде (R, G, B) сандары бар</text>

    <g transform="translate(80, 440)">
      <rect width="800" height="115" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="38" class="text" font-weight="700" text-anchor="middle">Кез келген цифрлық сурет сандар түрінде сақталады.</text>
      <text x="400" y="68" class="small" text-anchor="middle">Әрі қарай көреміз: неге әр пиксельге үш сан керек,</text>
      <text x="400" y="90" class="small" text-anchor="middle">олардан түс қалай құралады және неге осының бәрі 3D-тензор болады.</text>
    </g>
  </g>

  <g data-key="step2" data-only="1">
    <text x="510" y="160" class="label" text-anchor="middle">Сурет үзіндісі (MNIST-тегідей)</text>
    <rect x="372" y="180" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="399.5" y="213.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="427" y="180" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="454.5" y="213.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="482" y="180" width="55" height="55" fill="rgb(220,220,220)" stroke="#888" stroke-width="0.5"/><text x="509.5" y="213.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="537" y="180" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="564.5" y="213.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="592" y="180" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="619.5" y="213.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="372" y="235" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="399.5" y="268.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="427" y="235" width="55" height="55" fill="rgb(60,60,60)" stroke="#888" stroke-width="0.5"/><text x="454.5" y="268.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="482" y="235" width="55" height="55" fill="rgb(240,240,240)" stroke="#888" stroke-width="0.5"/><text x="509.5" y="268.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">240</text><rect x="537" y="235" width="55" height="55" fill="rgb(60,60,60)" stroke="#888" stroke-width="0.5"/><text x="564.5" y="268.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="592" y="235" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="619.5" y="268.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="372" y="290" width="55" height="55" fill="rgb(220,220,220)" stroke="#888" stroke-width="0.5"/><text x="399.5" y="323.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="427" y="290" width="55" height="55" fill="rgb(240,240,240)" stroke="#888" stroke-width="0.5"/><text x="454.5" y="323.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">240</text><rect x="482" y="290" width="55" height="55" fill="rgb(255,255,255)" stroke="#888" stroke-width="0.5"/><text x="509.5" y="323.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">255</text><rect x="537" y="290" width="55" height="55" fill="rgb(240,240,240)" stroke="#888" stroke-width="0.5"/><text x="564.5" y="323.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">240</text><rect x="592" y="290" width="55" height="55" fill="rgb(220,220,220)" stroke="#888" stroke-width="0.5"/><text x="619.5" y="323.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="372" y="345" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="399.5" y="378.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="427" y="345" width="55" height="55" fill="rgb(60,60,60)" stroke="#888" stroke-width="0.5"/><text x="454.5" y="378.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="482" y="345" width="55" height="55" fill="rgb(240,240,240)" stroke="#888" stroke-width="0.5"/><text x="509.5" y="378.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">240</text><rect x="537" y="345" width="55" height="55" fill="rgb(60,60,60)" stroke="#888" stroke-width="0.5"/><text x="564.5" y="378.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="592" y="345" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="619.5" y="378.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="372" y="400" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="399.5" y="433.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="427" y="400" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="454.5" y="433.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="482" y="400" width="55" height="55" fill="rgb(220,220,220)" stroke="#888" stroke-width="0.5"/><text x="509.5" y="433.5" font-size="17" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="537" y="400" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="564.5" y="433.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="592" y="400" width="55" height="55" fill="rgb(0,0,0)" stroke="#888" stroke-width="0.5"/><text x="619.5" y="433.5" font-size="17" font-weight="700" fill="#fff" text-anchor="middle">0</text><rect x="372" y="180" width="275" height="275" fill="none" stroke="#111" stroke-width="2"/>

    <g transform="translate(70, 215)">
      <rect width="180" height="240" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="90" y="34" class="label" text-anchor="middle">БІР ПИКСЕЛЬ</text>
      <text x="90" y="58" class="small" text-anchor="middle">=</text>
      <text x="90" y="82" class="label" text-anchor="middle">БІР САН (0–255)</text>

      <rect x="40" y="105" width="100" height="60" fill="rgb(60,60,60)" stroke="#111" stroke-width="1.5"/>
      <text x="90" y="143" font-size="22" font-weight="800" fill="#fff" text-anchor="middle">60</text>
      <text x="90" y="187" class="small" text-anchor="middle">қою сұр пиксель</text>
      <text x="90" y="208" class="small" text-anchor="middle">(оңдағы матрицадан)</text>
    </g>

    <text x="510" y="500" class="text" font-weight="700" text-anchor="middle">0 = қара   ·   255 = ақ   ·   арасында сұрдың реңктері</text>
    <text x="510" y="525" class="small" text-anchor="middle">MNIST-те цифрдың нақты өлшемі: 28 × 28 осындай пиксель</text>
  </g>

  <g data-key="step3" data-only="1">
    <text x="200" y="135" class="small" text-anchor="middle">Қызыл</text><rect x="130" y="145" width="140" height="140" fill="rgb(230,60,60)" stroke="#111" stroke-width="1.5"/><text x="200" y="313" font-size="17" font-weight="800" fill="#C30B0A" text-anchor="middle">R = 230</text><text x="200" y="337" font-size="17" font-weight="800" fill="#73B222" text-anchor="middle">G = 60</text><text x="200" y="361" font-size="17" font-weight="800" fill="#3576C0" text-anchor="middle">B = 60</text><text x="390" y="135" class="small" text-anchor="middle">Сары</text><rect x="320" y="145" width="140" height="140" fill="rgb(240,220,60)" stroke="#111" stroke-width="1.5"/><text x="390" y="313" font-size="17" font-weight="800" fill="#C30B0A" text-anchor="middle">R = 240</text><text x="390" y="337" font-size="17" font-weight="800" fill="#73B222" text-anchor="middle">G = 220</text><text x="390" y="361" font-size="17" font-weight="800" fill="#3576C0" text-anchor="middle">B = 60</text><text x="580" y="135" class="small" text-anchor="middle">Жасыл</text><rect x="510" y="145" width="140" height="140" fill="rgb(60,200,80)" stroke="#111" stroke-width="1.5"/><text x="580" y="313" font-size="17" font-weight="800" fill="#C30B0A" text-anchor="middle">R = 60</text><text x="580" y="337" font-size="17" font-weight="800" fill="#73B222" text-anchor="middle">G = 200</text><text x="580" y="361" font-size="17" font-weight="800" fill="#3576C0" text-anchor="middle">B = 80</text><text x="770" y="135" class="small" text-anchor="middle">Көгілдір</text><rect x="700" y="145" width="140" height="140" fill="rgb(60,180,230)" stroke="#111" stroke-width="1.5"/><text x="770" y="313" font-size="17" font-weight="800" fill="#C30B0A" text-anchor="middle">R = 60</text><text x="770" y="337" font-size="17" font-weight="800" fill="#73B222" text-anchor="middle">G = 180</text><text x="770" y="361" font-size="17" font-weight="800" fill="#3576C0" text-anchor="middle">B = 230</text>
    <g transform="translate(80, 495)">
      <rect width="800" height="85" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Түйсік: 0 = бұл түс жоқ, 255 = ең көбі.</text>
      <text x="400" y="60" class="small" text-anchor="middle">Сары = көп R + көп G + аз B.   Қара = (0, 0, 0).   Ақ = (255, 255, 255).</text>
    </g>
  </g>

  <g data-key="step4" data-only="1">
    <rect x="80" y="270" width="60" height="60" fill="rgb(220,70,70)"/><rect x="140" y="270" width="60" height="60" fill="rgb(250,200,80)"/><rect x="200" y="270" width="60" height="60" fill="rgb(90,180,90)"/><rect x="80" y="330" width="60" height="60" fill="rgb(80,150,220)"/><rect x="140" y="330" width="60" height="60" fill="rgb(220,130,200)"/><rect x="200" y="330" width="60" height="60" fill="rgb(200,200,200)"/><rect x="80" y="390" width="60" height="60" fill="rgb(240,150,60)"/><rect x="140" y="390" width="60" height="60" fill="rgb(60,60,150)"/><rect x="200" y="390" width="60" height="60" fill="rgb(40,40,40)"/><rect x="80" y="270" width="180" height="180" fill="none" stroke="#111" stroke-width="1.5"/>
    <text x="170" y="465" class="small" text-anchor="middle">3×3 түрлі түсті сурет</text>

    <line x1="260" y1="360" x2="310" y2="360" stroke="#5E5850" stroke-width="2"/>
    <line x1="310" y1="215" x2="310" y2="505" stroke="#5E5850" stroke-width="2"/>

    <line x1="310" y1="215" x2="475" y2="215" stroke="#C30B0A" stroke-width="2"/>
    <polygon points="475,215 463,210 463,220" fill="#C30B0A"/>
    <line x1="310" y1="360" x2="475" y2="360" stroke="#73B222" stroke-width="2"/>
    <polygon points="475,360 463,355 463,365" fill="#73B222"/>
    <line x1="310" y1="505" x2="475" y2="505" stroke="#3576C0" stroke-width="2"/>
    <polygon points="475,505 463,500 463,510" fill="#3576C0"/>

    <text x="490" y="170" font-size="22" font-weight="800" fill="#C30B0A">R</text>
    <rect x="520" y="155" width="40" height="40" fill="rgb(220,220,220)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="180" font-size="14" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="560" y="155" width="40" height="40" fill="rgb(250,250,250)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="180" font-size="14" font-weight="700" fill="#111" text-anchor="middle">250</text><rect x="600" y="155" width="40" height="40" fill="rgb(90,90,90)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="180" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">90</text><rect x="520" y="195" width="40" height="40" fill="rgb(80,80,80)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="220" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">80</text><rect x="560" y="195" width="40" height="40" fill="rgb(220,220,220)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="220" font-size="14" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="600" y="195" width="40" height="40" fill="rgb(200,200,200)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="220" font-size="14" font-weight="700" fill="#111" text-anchor="middle">200</text><rect x="520" y="235" width="40" height="40" fill="rgb(240,240,240)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="260" font-size="14" font-weight="700" fill="#111" text-anchor="middle">240</text><rect x="560" y="235" width="40" height="40" fill="rgb(60,60,60)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="260" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="600" y="235" width="40" height="40" fill="rgb(40,40,40)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="260" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">40</text><rect x="520" y="155" width="120" height="120" fill="none" stroke="#C30B0A" stroke-width="2.5"/>
    <text x="660" y="185" class="label" fill="#C30B0A">қызыл арна</text>
    <text x="660" y="208" class="small">3×3 матрица, мәндері 0–255</text>

    <text x="490" y="315" font-size="22" font-weight="800" fill="#73B222">G</text>
    <rect x="520" y="300" width="40" height="40" fill="rgb(70,70,70)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="325" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">70</text><rect x="560" y="300" width="40" height="40" fill="rgb(200,200,200)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="325" font-size="14" font-weight="700" fill="#111" text-anchor="middle">200</text><rect x="600" y="300" width="40" height="40" fill="rgb(180,180,180)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="325" font-size="14" font-weight="700" fill="#111" text-anchor="middle">180</text><rect x="520" y="340" width="40" height="40" fill="rgb(150,150,150)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="365" font-size="14" font-weight="700" fill="#111" text-anchor="middle">150</text><rect x="560" y="340" width="40" height="40" fill="rgb(130,130,130)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="365" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">130</text><rect x="600" y="340" width="40" height="40" fill="rgb(200,200,200)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="365" font-size="14" font-weight="700" fill="#111" text-anchor="middle">200</text><rect x="520" y="380" width="40" height="40" fill="rgb(150,150,150)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="405" font-size="14" font-weight="700" fill="#111" text-anchor="middle">150</text><rect x="560" y="380" width="40" height="40" fill="rgb(60,60,60)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="405" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="600" y="380" width="40" height="40" fill="rgb(40,40,40)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="405" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">40</text><rect x="520" y="300" width="120" height="120" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <text x="660" y="330" class="label" fill="#73B222">жасыл арна</text>
    <text x="660" y="353" class="small">сол тор, бірақ жасыл жарықтығы</text>

    <text x="490" y="460" font-size="22" font-weight="800" fill="#3576C0">B</text>
    <rect x="520" y="445" width="40" height="40" fill="rgb(70,70,70)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="470" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">70</text><rect x="560" y="445" width="40" height="40" fill="rgb(80,80,80)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="470" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">80</text><rect x="600" y="445" width="40" height="40" fill="rgb(90,90,90)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="470" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">90</text><rect x="520" y="485" width="40" height="40" fill="rgb(220,220,220)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="510" font-size="14" font-weight="700" fill="#111" text-anchor="middle">220</text><rect x="560" y="485" width="40" height="40" fill="rgb(200,200,200)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="510" font-size="14" font-weight="700" fill="#111" text-anchor="middle">200</text><rect x="600" y="485" width="40" height="40" fill="rgb(200,200,200)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="510" font-size="14" font-weight="700" fill="#111" text-anchor="middle">200</text><rect x="520" y="525" width="40" height="40" fill="rgb(60,60,60)" stroke="#bbb" stroke-width="0.5"/><text x="540" y="550" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">60</text><rect x="560" y="525" width="40" height="40" fill="rgb(150,150,150)" stroke="#bbb" stroke-width="0.5"/><text x="580" y="550" font-size="14" font-weight="700" fill="#111" text-anchor="middle">150</text><rect x="600" y="525" width="40" height="40" fill="rgb(40,40,40)" stroke="#bbb" stroke-width="0.5"/><text x="620" y="550" font-size="14" font-weight="700" fill="#fff" text-anchor="middle">40</text><rect x="520" y="445" width="120" height="120" fill="none" stroke="#3576C0" stroke-width="2.5"/>
    <text x="660" y="475" class="label" fill="#3576C0">көк арна</text>
    <text x="660" y="498" class="small">тағы да 3×3 сан, 0–255</text>
  </g>

  <g data-key="step5" data-only="1">
    <rect x="162" y="210" width="40" height="40" fill="rgb(220,0,0)"/><rect x="202" y="210" width="40" height="40" fill="rgb(250,0,0)"/><rect x="242" y="210" width="40" height="40" fill="rgb(90,0,0)"/><rect x="162" y="250" width="40" height="40" fill="rgb(80,0,0)"/><rect x="202" y="250" width="40" height="40" fill="rgb(220,0,0)"/><rect x="242" y="250" width="40" height="40" fill="rgb(200,0,0)"/><rect x="162" y="290" width="40" height="40" fill="rgb(240,0,0)"/><rect x="202" y="290" width="40" height="40" fill="rgb(60,0,0)"/><rect x="242" y="290" width="40" height="40" fill="rgb(40,0,0)"/><rect x="162" y="210" width="120" height="120" fill="none" stroke="#C30B0A" stroke-width="2"/><text x="222" y="352" class="label" text-anchor="middle" fill="#C30B0A">тек R</text><text x="308" y="270" font-size="34" font-weight="800" fill="#5E5850" text-anchor="middle" dominant-baseline="middle">+</text><rect x="334" y="210" width="40" height="40" fill="rgb(0,70,0)"/><rect x="374" y="210" width="40" height="40" fill="rgb(0,200,0)"/><rect x="414" y="210" width="40" height="40" fill="rgb(0,180,0)"/><rect x="334" y="250" width="40" height="40" fill="rgb(0,150,0)"/><rect x="374" y="250" width="40" height="40" fill="rgb(0,130,0)"/><rect x="414" y="250" width="40" height="40" fill="rgb(0,200,0)"/><rect x="334" y="290" width="40" height="40" fill="rgb(0,150,0)"/><rect x="374" y="290" width="40" height="40" fill="rgb(0,60,0)"/><rect x="414" y="290" width="40" height="40" fill="rgb(0,40,0)"/><rect x="334" y="210" width="120" height="120" fill="none" stroke="#73B222" stroke-width="2"/><text x="394" y="352" class="label" text-anchor="middle" fill="#73B222">тек G</text><text x="480" y="270" font-size="34" font-weight="800" fill="#5E5850" text-anchor="middle" dominant-baseline="middle">+</text><rect x="506" y="210" width="40" height="40" fill="rgb(0,0,70)"/><rect x="546" y="210" width="40" height="40" fill="rgb(0,0,80)"/><rect x="586" y="210" width="40" height="40" fill="rgb(0,0,90)"/><rect x="506" y="250" width="40" height="40" fill="rgb(0,0,220)"/><rect x="546" y="250" width="40" height="40" fill="rgb(0,0,200)"/><rect x="586" y="250" width="40" height="40" fill="rgb(0,0,200)"/><rect x="506" y="290" width="40" height="40" fill="rgb(0,0,60)"/><rect x="546" y="290" width="40" height="40" fill="rgb(0,0,150)"/><rect x="586" y="290" width="40" height="40" fill="rgb(0,0,40)"/><rect x="506" y="210" width="120" height="120" fill="none" stroke="#3576C0" stroke-width="2"/><text x="566" y="352" class="label" text-anchor="middle" fill="#3576C0">тек B</text><text x="652" y="270" font-size="34" font-weight="800" fill="#5E5850" text-anchor="middle" dominant-baseline="middle">=</text><rect x="678" y="210" width="40" height="40" fill="rgb(220,70,70)"/><rect x="718" y="210" width="40" height="40" fill="rgb(250,200,80)"/><rect x="758" y="210" width="40" height="40" fill="rgb(90,180,90)"/><rect x="678" y="250" width="40" height="40" fill="rgb(80,150,220)"/><rect x="718" y="250" width="40" height="40" fill="rgb(220,130,200)"/><rect x="758" y="250" width="40" height="40" fill="rgb(200,200,200)"/><rect x="678" y="290" width="40" height="40" fill="rgb(240,150,60)"/><rect x="718" y="290" width="40" height="40" fill="rgb(60,60,150)"/><rect x="758" y="290" width="40" height="40" fill="rgb(40,40,40)"/><rect x="678" y="210" width="120" height="120" fill="none" stroke="#111" stroke-width="2"/><text x="738" y="352" class="label" text-anchor="middle" fill="#111">түрлі түсті</text>
    <g transform="translate(80, 410)">
      <rect width="800" height="155" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Әр пиксель үш қарқындылықтан құралады</text>
      <text x="400" y="62" class="small" text-anchor="middle">Бұл суреттің ортаңғы пикселі (R = 220, G = 130, B = 200) күлгін-қызғылт.</text>
      <text x="400" y="85" class="small" text-anchor="middle">«Тек R» G мен B нөлге теңелген бүкіл суретті көрсетеді. Оның «қызыл құраушысын» ғана көреміз.</text>
      <text x="400" y="108" class="small" text-anchor="middle">«Тек G» мен «тек B» де сондай. Үш қабатты қосқанда бастапқы түс шығады.</text>
      <text x="400" y="135" class="small" text-anchor="middle" font-weight="700">Деректерде «түс» деген жоқ, әр пиксельге үш сан ғана бар.</text>
    </g>
  </g>

  <g data-key="step6" data-only="1">
    <rect x="350" y="210" width="320" height="200" fill="#E8F1FE" stroke="#3576C0" stroke-width="2.5"/>
    <rect x="310" y="250" width="320" height="200" fill="#EFF8E8" stroke="#73B222" stroke-width="2.5"/>
    <rect x="270" y="290" width="320" height="200" fill="#FFEDED" stroke="#C30B0A" stroke-width="2.5"/>

    <line x1="350" y1="210" x2="270" y2="290" stroke="#aaa" stroke-width="0.8" stroke-dasharray="3 3"/>
    <line x1="670" y1="210" x2="590" y2="290" stroke="#aaa" stroke-width="0.8" stroke-dasharray="3 3"/>
    <line x1="670" y1="410" x2="590" y2="490" stroke="#aaa" stroke-width="0.8" stroke-dasharray="3 3"/>

    <text x="525" y="232" font-size="26" font-weight="800" fill="#3576C0" text-anchor="middle" dominant-baseline="middle">B</text>
    <text x="485" y="272" font-size="26" font-weight="800" fill="#73B222" text-anchor="middle" dominant-baseline="middle">G</text>
    <text x="430" y="395" font-size="64" font-weight="800" fill="#C30B0A" text-anchor="middle" dominant-baseline="middle" opacity="0.45">R</text>

    <line x1="270" y1="282" x2="590" y2="282" stroke="#5E5850" stroke-width="1.2"/>
    <line x1="270" y1="277" x2="270" y2="287" stroke="#5E5850" stroke-width="1.2"/>
    <line x1="590" y1="277" x2="590" y2="287" stroke="#5E5850" stroke-width="1.2"/>
    <text x="430" y="272" class="label" text-anchor="middle">W (ені)</text>

    <line x1="262" y1="290" x2="262" y2="490" stroke="#5E5850" stroke-width="1.2"/>
    <line x1="257" y1="290" x2="267" y2="290" stroke="#5E5850" stroke-width="1.2"/>
    <line x1="257" y1="490" x2="267" y2="490" stroke="#5E5850" stroke-width="1.2"/>
    <text class="label" text-anchor="middle" transform="translate(245, 390) rotate(-90)">H (биіктігі)</text>

    <line x1="600" y1="300" x2="680" y2="220" stroke="#5E5850" stroke-width="1.4"/>
    <polygon points="680,220 668,222 672,232" fill="#5E5850"/>
    <text x="695" y="215" class="label" fill="#73B222">C = 3 арна</text>
    <text x="695" y="234" class="small">тензор «тереңдігі»</text>

    <g transform="translate(80, 500)">
      <rect width="800" height="90" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="28" class="text" font-weight="700" text-anchor="middle">Тензордың нақты өлшемдері:</text>
      <text x="170" y="58" class="label" text-anchor="middle">CIFAR-10</text>
      <text x="170" y="78" class="small" text-anchor="middle">32 × 32 × 3</text>
      <text x="400" y="58" class="label" text-anchor="middle">ImageNet</text>
      <text x="400" y="78" class="small" text-anchor="middle">224 × 224 × 3</text>
      <text x="630" y="58" class="label" text-anchor="middle">Full HD фото</text>
      <text x="630" y="78" class="small" text-anchor="middle">1080 × 1920 × 3</text>
    </g>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · компьютер не көреді</div>
      <h4>Машина үшін кез келген сурет сандар матрицасы</h4>
      <p>Адам түрлі түсті пиксельдерді көреді, ал компьютер сол торды әр пиксельдің R, G, B сандары түрінде көреді. Әрі қарай неге әр пиксельге үш сан керегін, олардан түс қалай құралатынын және неге осының бәрі 3D-тензор болатынын көреміз.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · бір пиксель</div>
      <h4>Бір пиксель бір сан сақтайды (grayscale)</h4>
      <p>Алдымен қарапайым жағдай: MNIST-тегідей ақ-қара сурет. 0 қара, 255 ақ дегенді білдіреді, арасындағының бәрі сұрдың реңктерін береді. Нақты MNIST-те цифр осындай 28 × 28 пиксельді алады.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · түрлі түсті пиксель</div>
      <h4>Түрлі түсті пиксель үш сан сақтайды</h4>
      <p>Кез келген түс R (қызыл), G (жасыл) және B (көк) қоспасынан шығады, әрқайсысы 0-ден 255-ке дейін. Сарыда R мен G көп, B аз; қара (0, 0, 0), ақ (255, 255, 255) деп жазылады.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · үш арна</div>
      <h4>Сурет 3 арнаға жіктеледі</h4>
      <p>Әр пиксельде үш сан болғандықтан, бүкіл сурет өлшемі бірдей үш бөлек матрицадан тұрады: қызыл, жасыл және көк арналар, әрқайсысының мәндері 0–255.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · түсті құрау</div>
      <h4>R + G + B = дайын түрлі түсті сурет</h4>
      <p>Барлық арнаның қарқындылықтарын қосып, қорытынды түсті аламыз. Мұндағы ортаңғы пиксель (R = 220, G = 130, B = 200) күлгін-қызғылт. Деректерде «түс» деген жоқ, әр пиксельге үш сан ғана бар.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · 3D-тензор</div>
      <h4>Сурет үш матрицаның стегі ретінде</h4>
      <p>Мұндай тензордың пішіні: (биіктік × ені × 3). Суреттер модельдерге осы пішінде беріледі: CIFAR-10-да 32×32×3, ImageNet-те 224×224×3, Full HD фотода 1080×1920×3.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

Ақ-қара жағдайдан бастап, сол қадамдардан өз қолыңызбен өтуге болады. Төменде MNIST жиынындағыдай 28 × 28 пиксельдік 7 цифры тұр (суреттің өзі бағдарламамен салынған, жиыннан алынған үлгі емес). Қызыл жақтау 5 × 5 бөлігін қиып алып, үлкейтіп көрсетеді: онда 0-ден 255-ке дейінгі сандар ғана бар. Жақтауды цифр үстімен жылжытуға, ал таңдалған пиксельдің мәнін өзгертуге болады.

<div class="ai-live" id="vmGray">
  <div class="stage-figure">
<svg id="vmGraySvg" viewBox="0 0 900 455" role="img" aria-label="28-ге 28 пиксельден тұратын 7 цифры, 0-ден 255-ке дейінгі сандары бар үлкейтілген 5-ке 5 бөлік және 784 саннан тұратын векторға созылған сол сурет">
  <g data-gr="grid"></g>
  <g data-gr="zoom"></g>
  <g data-gr="side"></g>
  <g data-gr="strip"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-slider"><label for="vmGrVal">Таңдалған пиксельдің мәні <output id="vmGrValOut">0</output></label>
      <input id="vmGrVal" type="range" min="0" max="255" step="1" value="0"></div>
    <div class="ai-live-btns">
      <button type="button" data-gr-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Ақ-қара сурет · әр пиксельге бір сан</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmGray');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var N = 28, C = 12, GX = 24, GY = 40, ZX = 390, ZY = 40, ZC = 56, SX = 24, SY = 398, SW = 852;
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function gray(v) { return 'rgb(' + v + ',' + v + ',' + v + ')'; }
  // та же «7», что в видео: яркость падает с расстоянием до двух отрезков
  function seven() {
    function seg(x, y, p, q) {
      var dx = q[0] - p[0], dy = q[1] - p[1];
      var t = Math.max(0, Math.min(1, ((x - p[0]) * dx + (y - p[1]) * dy) / (dx * dx + dy * dy)));
      return Math.hypot(x - (p[0] + t * dx), y - (p[1] + t * dy));
    }
    var img = [];
    for (var r = 0; r < N; r++) for (var c = 0; c < N; c++) {
      var d = Math.min(seg(c + 0.5, r + 0.5, [7, 7], [21, 6.5]), seg(c + 0.5, r + 0.5, [21, 6.5], [12, 23]));
      img.push(Math.round(Math.max(0, Math.min(255, 255 * (1.6 - d) / 1.1))));
    }
    return img;
  }

  var img = seven(), lens = [4, 15], sel = [6, 17];

  var gg = svg.querySelector('[data-gr="grid"]');
  el('text', { x: GX, y: GY - 12, 'font-size': 15, 'font-weight': 700, fill: '#111111', 'font-family': F }, gg, '28 × 28 пиксель');
  var cells = [];
  for (var r = 0; r < N; r++) for (var c = 0; c < N; c++) {
    cells.push(el('rect', { x: GX + c * C, y: GY + r * C, width: C, height: C, stroke: '#3a3a3a', 'stroke-width': 0.3 }, gg));
  }
  var hit = el('rect', { x: GX, y: GY, width: N * C, height: N * C, fill: 'transparent', 'data-drag': '1' }, gg);
  var lensRect = el('rect', { width: 5 * C, height: 5 * C, fill: 'none', stroke: '#C30B0A', 'stroke-width': 2.5, 'pointer-events': 'none' }, gg);
  var selSmall = el('rect', { width: C, height: C, fill: 'none', stroke: '#3576C0', 'stroke-width': 2, 'pointer-events': 'none' }, gg);

  var gz = svg.querySelector('[data-gr="zoom"]');
  el('text', { x: ZX, y: ZY - 12, 'font-size': 15, 'font-weight': 700, fill: '#C30B0A', 'font-family': F }, gz, 'жақтаудағы бөлік, үлкейтілген');
  var zc = [];
  for (var i = 0; i < 25; i++) {
    var zr = Math.floor(i / 5), zcol = i % 5;
    var grp = el('g', { 'data-hit': i }, gz);
    var rect = el('rect', { x: ZX + zcol * ZC, y: ZY + zr * ZC, width: ZC, height: ZC, stroke: '#8E8A82', 'stroke-width': 1 }, grp);
    var txt = el('text', { x: ZX + zcol * ZC + ZC / 2, y: ZY + zr * ZC + ZC / 2 + 6, 'font-size': 17, 'font-weight': 700, 'text-anchor': 'middle', 'font-family': F }, grp, '');
    (function (k) { grp.addEventListener('click', function () { sel = [lens[0] + Math.floor(k / 5), lens[1] + k % 5]; render(); }); })(i);
    zc.push({ rect: rect, txt: txt });
  }
  var selZoom = el('rect', { width: ZC, height: ZC, fill: 'none', stroke: '#3576C0', 'stroke-width': 4, 'pointer-events': 'none' }, gz);
  el('text', { x: ZX, y: ZY + 5 * ZC + 26, 'font-size': 14, fill: '#5E5850', 'font-family': F }, gz, 'пиксель таңдау үшін ұяшықты шертіңіз');
  el('text', { x: ZX, y: ZY + 5 * ZC + 54, 'font-size': 20, 'font-weight': 800, fill: '#3576C0', 'font-family': F }, gz, '28 × 28 = 784 сан');

  var gs = svg.querySelector('[data-gr="side"]');
  el('text', { x: 700, y: ZY - 12, 'font-size': 15, 'font-weight': 700, fill: '#3576C0', 'font-family': F }, gs, 'таңдалған пиксель');
  var big = el('rect', { x: 700, y: ZY, width: 110, height: 110, rx: 6, stroke: '#3576C0', 'stroke-width': 2 }, gs);
  var bigVal = el('text', { x: 700, y: ZY + 146, 'font-size': 26, 'font-weight': 800, fill: '#111111', 'font-family': F }, gs, '');
  var bigPos = el('text', { x: 700, y: ZY + 170, 'font-size': 13, fill: '#5E5850', 'font-family': F }, gs, '');
  var grad = el('linearGradient', { id: 'vmGrGrad' }, el('defs', {}, gs));
  el('stop', { offset: '0', 'stop-color': '#000000' }, grad);
  el('stop', { offset: '1', 'stop-color': '#ffffff' }, grad);
  el('rect', { x: 700, y: ZY + 196, width: 170, height: 18, fill: 'url(#vmGrGrad)', stroke: '#8E8A82' }, gs);
  el('text', { x: 700, y: ZY + 232, 'font-size': 12, fill: '#5E5850', 'font-family': F }, gs, '0 қара');
  el('text', { x: 870, y: ZY + 232, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, gs, '255 ақ');
  var mark = el('path', { fill: '#C30B0A' }, gs);

  var gst = svg.querySelector('[data-gr="strip"]');
  var stripCells = [];
  for (var j = 0; j < N * N; j++) {
    stripCells.push(el('rect', { x: SX + j * SW / (N * N), y: SY, width: SW / (N * N) + 0.15, height: 22 }, gst));
  }
  var stripMarks = [0, 1, 2, 3, 4].map(function () { return el('rect', { y: SY - 4, height: 30, fill: 'none', stroke: '#C30B0A', 'stroke-width': 1.6 }, gst); });
  var stripSel = el('line', { y1: SY - 8, y2: SY + 30, stroke: '#3576C0', 'stroke-width': 2 }, gst);
  el('text', { x: SX, y: SY + 46, 'font-size': 13, fill: '#5E5850', 'font-family': F }, gst,
     'сол сурет ұзындығы 784 вектор ретінде: 0-жол, одан кейін 1-жол, т.с.с.; қызыл: жақтаудағы пиксельдер');

  var valIn = document.getElementById('vmGrVal');
  var valOut = document.getElementById('vmGrValOut');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');

  function render() {
    for (var k = 0; k < N * N; k++) {
      cells[k].setAttribute('fill', gray(img[k]));
      stripCells[k].setAttribute('fill', gray(img[k]));
    }
    lensRect.setAttribute('x', GX + lens[1] * C); lensRect.setAttribute('y', GY + lens[0] * C);
    selSmall.setAttribute('x', GX + sel[1] * C); selSmall.setAttribute('y', GY + sel[0] * C);
    for (var i = 0; i < 25; i++) {
      var v = img[(lens[0] + Math.floor(i / 5)) * N + lens[1] + i % 5];
      zc[i].rect.setAttribute('fill', gray(v));
      zc[i].txt.setAttribute('fill', v > 120 ? '#111111' : '#ffffff');
      zc[i].txt.textContent = v;
    }
    selZoom.setAttribute('x', ZX + (sel[1] - lens[1]) * ZC); selZoom.setAttribute('y', ZY + (sel[0] - lens[0]) * ZC);
    var idx = sel[0] * N + sel[1], v0 = img[idx];
    big.setAttribute('fill', gray(v0));
    bigVal.textContent = 'мәні ' + v0;
    bigPos.textContent = 'жол ' + sel[0] + ', баған ' + sel[1];
    var mx = 700 + 170 * v0 / 255;
    mark.setAttribute('d', 'M' + mx + ' ' + (ZY + 194) + ' l-6 -10 l12 0 Z');
    stripMarks.forEach(function (m, r) {
      var s = (lens[0] + r) * N + lens[1];
      m.setAttribute('x', SX + s * SW / (N * N)); m.setAttribute('width', 5 * SW / (N * N));
    });
    var sx = SX + (idx + 0.5) * SW / (N * N);
    stripSel.setAttribute('x1', sx); stripSel.setAttribute('x2', sx);
    valIn.value = v0; valOut.textContent = v0;
    var shade = v0 === 0 ? 'қара' : v0 === 255 ? 'ақ' : v0 < 100 ? 'қою сұр' : v0 < 180 ? 'сұр' : 'ашық сұр';
    titleEl.textContent = 'Пиксель (' + sel[0] + ', ' + sel[1] + ') = ' + v0 + ': ' + shade;
    textEl.textContent = 'Бұл пиксель 0-ден 255-ке дейінгі бір сан сақтайды. Жүгірткіні жылжытыңыз: сол жақтағы цифрда дәл бір ұяшық, ' +
      'ал төмендегі векторда дәл бір сан өзгереді, оның орны ' + sel[0] + ' · 28 + ' + sel[1] + ' = ' + idx +
      '. Модель 784 саннан тұратын осы векторды алады, оның құрылысы кесте жолындай, тек ұзынырақ.';
  }

  function cellAt(ev) {
    var pt = svg.createSVGPoint(); pt.x = ev.clientX; pt.y = ev.clientY;
    var q = pt.matrixTransform(svg.getScreenCTM().inverse());
    return [Math.max(0, Math.min(N - 1, Math.floor((q.y - GY) / C))), Math.max(0, Math.min(N - 1, Math.floor((q.x - GX) / C)))];
  }
  function moveTo(ev) {
    var rc = cellAt(ev);
    lens = [Math.max(0, Math.min(N - 5, rc[0] - 2)), Math.max(0, Math.min(N - 5, rc[1] - 2))];
    sel = rc;
    render();
  }
  var dragging = false;
  hit.addEventListener('pointerdown', function (ev) { dragging = true; hit.setPointerCapture(ev.pointerId); moveTo(ev); });
  hit.addEventListener('pointermove', function (ev) { if (dragging) moveTo(ev); });
  hit.addEventListener('pointerup', function () { dragging = false; });
  hit.addEventListener('pointercancel', function () { dragging = false; });
  valIn.addEventListener('input', function () { img[sel[0] * N + sel[1]] = +valIn.value; render(); });
  root.querySelector('[data-gr-act="reset"]').addEventListener('click', function () {
    img = seven(); lens = [4, 15]; sel = [6, 17]; render();
  });
  render();
})();
</script>

Енді түс. 3 × 3 суреттің кез келген пикселін шертіңіз: оң жақта оның үш саны, әр арнадан бір-бірден, жарықтанады. R, G, B жүгірткілері осы сандарды, солармен бірге пиксель түсін өзгертеді. Төменде нақты өлшемді суреттерде қанша сан болатыны көрінеді.

<div class="ai-live" id="vmColor">
  <div class="stage-figure">
<svg id="vmColorSvg" viewBox="0 0 900 430" role="img" aria-label="3-ке 3 сурет R, G, B үш арнасына жіктеледі; пиксель түсі үш саннан құралады; бүкіл сурет биіктік, ен және 3 өлшемді тензор құрайды">
  <g data-co="top"></g>
  <g data-co="tensor"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-slider"><label for="vmCoR">R, қызыл <output id="vmCoROut">220</output></label>
      <input id="vmCoR" type="range" min="0" max="255" step="1" value="220"></div>
    <div class="ai-slider"><label for="vmCoG">G, жасыл <output id="vmCoGOut">130</output></label>
      <input id="vmCoG" type="range" min="0" max="255" step="1" value="130"></div>
    <div class="ai-slider"><label for="vmCoB">B, көк <output id="vmCoBOut">200</output></label>
      <input id="vmCoB" type="range" min="0" max="255" step="1" value="200"></div>
    <div class="ai-live-btns" role="group" aria-label="Сурет өлшемі">
      <button type="button" data-size="0" aria-pressed="true">3 × 3</button>
      <button type="button" data-size="1" aria-pressed="false">CIFAR-10</button>
      <button type="button" data-size="2" aria-pressed="false">ImageNet</button>
      <button type="button" data-size="3" aria-pressed="false">Full HD</button>
    </div>
    <div class="ai-live-btns">
      <button type="button" data-co-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Түрлі түсті сурет · әр пиксельге үш сан</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmColor');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var R0 = [[220, 250, 90], [80, 220, 200], [240, 60, 40]];
  var G0 = [[70, 200, 180], [150, 130, 200], [150, 60, 40]];
  var B0 = [[70, 80, 90], [220, 200, 200], [60, 150, 40]];
  var SIZES = [['осы сурет', 3, 3, 'осы сурет'], ['CIFAR-10', 32, 32, 'CIFAR-10 суреті'],
               ['ImageNet', 224, 224, 'ImageNet суреті'], ['Full HD фото', 1080, 1920, 'Full HD фото']];
  var LUM = [0.3, 0.59, 0.11];
  var CH = [
    { name: 'R, қызыл', ink: '#C30B0A', col: function (v) { return 'rgb(' + v + ',0,0)'; } },
    { name: 'G, жасыл', ink: '#4E8A12', col: function (v) { return 'rgb(0,' + v + ',0)'; } },
    { name: 'B, көк', ink: '#3576C0', col: function (v) { return 'rgb(0,0,' + v + ')'; } }
  ];
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function copy(m) { return m.map(function (r) { return r.slice(); }); }
  function fmt(n) { return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, ' '); }

  var M, sel, size;
  function reset() { M = [copy(R0), copy(G0), copy(B0)]; sel = [1, 1]; size = 0; }
  reset();

  var top = svg.querySelector('[data-co="top"]');
  el('text', { x: 24, y: 34, 'font-size': 15, 'font-weight': 700, fill: '#111111', 'font-family': F }, top, '3 × 3 сурет');
  var pix = [], chCells = [[], [], []];
  for (var r = 0; r < 3; r++) for (var c = 0; c < 3; c++) {
    (function (r, c) {
      var rect = el('rect', { x: 24 + c * 66, y: 50 + r * 66, width: 66, height: 66, stroke: '#ffffff', 'stroke-width': 2, 'data-hit': '1' }, top);
      rect.addEventListener('click', function () { sel = [r, c]; render(); });
      pix.push(rect);
    })(r, c);
  }
  var selPix = el('rect', { width: 66, height: 66, fill: 'none', stroke: '#111111', 'stroke-width': 4, 'pointer-events': 'none' }, top);
  CH.forEach(function (ch, k) {
    var x0 = 262 + k * 162;
    el('text', { x: x0, y: 34, 'font-size': 15, 'font-weight': 700, fill: ch.ink, 'font-family': F }, top, ch.name);
    for (var r = 0; r < 3; r++) for (var c = 0; c < 3; c++) {
      (function (r, c) {
        var grp = el('g', { 'data-hit': '1' }, top);
        var rect = el('rect', { x: x0 + c * 46, y: 50 + r * 46, width: 46, height: 46, stroke: '#8E8A82', 'stroke-width': 0.8 }, grp);
        var txt = el('text', { x: x0 + c * 46 + 23, y: 50 + r * 46 + 29, 'font-size': 15, 'font-weight': 700, 'text-anchor': 'middle', 'font-family': F }, grp, '');
        grp.addEventListener('click', function () { sel = [r, c]; render(); });
        chCells[k].push({ rect: rect, txt: txt });
      })(r, c);
    }
  });
  var selCh = [0, 1, 2].map(function (k) { return el('rect', { width: 46, height: 46, fill: 'none', stroke: '#111111', 'stroke-width': 3.5, 'pointer-events': 'none' }, top); });
  el('text', { x: 772, y: 34, 'font-size': 15, 'font-weight': 700, fill: '#111111', 'font-family': F }, top, 'пиксель түсі');
  var swatch = el('rect', { x: 772, y: 50, width: 104, height: 104, rx: 8, stroke: '#8E8A82', 'stroke-width': 1 }, top);
  var sum = el('text', { x: 262, y: 222, 'font-size': 17, 'font-family': F }, top, '');
  var tR = el('tspan', { 'font-weight': 800, fill: '#C30B0A' }, sum);
  el('tspan', { fill: '#5E5850' }, sum, '  +  ');
  var tG = el('tspan', { 'font-weight': 800, fill: '#4E8A12' }, sum);
  el('tspan', { fill: '#5E5850' }, sum, '  +  ');
  var tB = el('tspan', { 'font-weight': 800, fill: '#3576C0' }, sum);
  el('tspan', { fill: '#5E5850' }, sum, '  =  оң жақта жоғарыдағы түс');
  el('line', { x1: 24, y1: 248, x2: 876, y2: 248, stroke: '#E0DDD3' }, top);

  // тензор H × W × 3
  var tg = svg.querySelector('[data-co="tensor"]');
  var slabs = [2, 1, 0].map(function (k) {
    return el('rect', { x: 120 + k * 22, y: 290 - k * 18, width: 170, height: 110, rx: 4, fill: ['#F8D9D9', '#DCEFD0', '#D6E5F6'][k], stroke: CH[k].ink, 'stroke-width': 1.6 }, tg);
  });
  var hLab = el('text', { x: 110, y: 350, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'text-anchor': 'end', 'font-family': F }, tg, '');
  var wLab = el('text', { x: 205, y: 420, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, tg, '');
  el('text', { x: 346, y: 262, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'font-family': F }, tg, 'C = 3');
  var tName = el('text', { x: 420, y: 300, 'font-size': 15, fill: '#5E5850', 'font-family': F }, tg, '');
  var tShape = el('text', { x: 420, y: 340, 'font-size': 26, 'font-weight': 800, fill: '#111111', 'font-family': F }, tg, '');
  var tCount = el('text', { x: 420, y: 380, 'font-size': 22, 'font-weight': 800, fill: '#3576C0', 'font-family': F }, tg, '');
  var tNote = el('text', { x: 420, y: 408, 'font-size': 13, fill: '#5E5850', 'font-family': F }, tg, '');

  var ins = ['vmCoR', 'vmCoG', 'vmCoB'].map(function (id) { return document.getElementById(id); });
  var outs = ['vmCoROut', 'vmCoGOut', 'vmCoBOut'].map(function (id) { return document.getElementById(id); });
  var sizeBtns = Array.prototype.slice.call(root.querySelectorAll('[data-size]'));
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');

  function rgb(r, c) { return 'rgb(' + M[0][r][c] + ',' + M[1][r][c] + ',' + M[2][r][c] + ')'; }
  function render() {
    for (var r = 0; r < 3; r++) for (var c = 0; c < 3; c++) {
      pix[r * 3 + c].setAttribute('fill', rgb(r, c));
      for (var k = 0; k < 3; k++) {
        var v = M[k][r][c], cell = chCells[k][r * 3 + c];
        cell.rect.setAttribute('fill', CH[k].col(v));
        cell.txt.setAttribute('fill', LUM[k] * v > 105 ? '#111111' : '#ffffff');
        cell.txt.textContent = v;
      }
    }
    var sr = sel[0], sc = sel[1];
    selPix.setAttribute('x', 24 + sc * 66); selPix.setAttribute('y', 50 + sr * 66);
    selCh.forEach(function (s, k) { s.setAttribute('x', 262 + k * 162 + sc * 46); s.setAttribute('y', 50 + sr * 46); });
    swatch.setAttribute('fill', rgb(sr, sc));
    tR.textContent = M[0][sr][sc] + ' (R)'; tG.textContent = M[1][sr][sc] + ' (G)'; tB.textContent = M[2][sr][sc] + ' (B)';
    ins.forEach(function (inp, k) { inp.value = M[k][sr][sc]; outs[k].textContent = M[k][sr][sc]; });

    var S = SIZES[size], n = S[1] * S[2] * 3;
    hLab.textContent = 'H = ' + fmt(S[1]);
    wLab.textContent = 'W = ' + fmt(S[2]);
    tName.textContent = S[0];
    tShape.textContent = fmt(S[1]) + ' × ' + fmt(S[2]) + ' × 3';
    tCount.textContent = '= ' + fmt(n) + ' сан';
    tNote.textContent = 'бір сурет үшін модель 0-ден 255-ке дейінгі осынша сан алады';
    sizeBtns.forEach(function (b, i) { b.setAttribute('aria-pressed', i === size ? 'true' : 'false'); });

    var v3 = [M[0][sr][sc], M[1][sr][sc], M[2][sr][sc]];
    titleEl.textContent = 'Пиксель (' + sr + ', ' + sc + ') = (' + v3.join(', ') + ')';
    textEl.textContent = 'Деректерде түстің өзі жоқ: пиксельдің үш саны бар, әр арнада бір-бірден. ' +
      'Үш нөл қара түсті, үш рет 255 ақ түсті, ал 240, 220, 60 сары түсті береді. Бүкіл сурет өлшемі бірдей, ' +
      'стек болып қабатталған үш матрицадан тұрады: бұл пішіні H × W × 3 болатын тензор. Онда ' + S[3] + ' үшін ' + fmt(n) + ' сан бар.';
  }

  ins.forEach(function (inp, k) {
    inp.addEventListener('input', function () { M[k][sel[0]][sel[1]] = +inp.value; render(); });
  });
  sizeBtns.forEach(function (b, i) { b.addEventListener('click', function () { size = i; render(); }); });
  root.querySelector('[data-co-act="reset"]').addEventListener('click', function () { reset(); render(); });
  render();
})();
</script>

### 3.3. Мәтін: ең күрделі жағдай

Мәтінмен жұмыс ең қиыны, өйткені оны сандарға айналдырудың «дұрыс» жолы бірден көрінбейді. Аңғал жол (әр әріпті оның ASCII нөмірімен кодтау) жарамайды: *cat* пен *car* сөздерінің кодтары бірдей дерлік, бірақ мағыналары мүлде бөлек, ал *cat* пен *kitten* сөздерінің кодтары әртүрлі, бірақ мағыналары жақын.

Келесі әрекет, **one-hot векторлар**, әр сөзге бірегей «мекенжай» береді. Бірақ мұндай векторлар өте үлкен, түгелдей дерлік нөлдерден тұрады және барлық сөз бір-біріне «бірдей бөтен» болады. Шешімі **эмбеддингтер**: нақты сандардан тұратын қысқа тығыз векторлар. Модель оларды **геометрия мағынаны бейнелейтіндей** *орналастырады* (мағынасы жақын сөздерге жақын векторлар сәйкес келеді).

Нәтиже сол: модель кірісіне бәрібір **сандар векторы** беріледі, тек ол кестеге қарағанда күрделірек жолмен алынған.
<div class="stage" id="stageWordEmbeddings" tabindex="0">
  <div class="stage-figure">
<svg id="wordEmbeddingsViz" viewBox="0 90 960 495" role="img" aria-label="Сөздер санға қалай айналады: word embeddings">
  <style>
    #wordEmbeddingsViz { font-family: Helvetica, Arial, sans-serif; }
    #wordEmbeddingsViz .text { font-size: 16px; fill: #111111; }
    #wordEmbeddingsViz .small { font-size: 13px; fill: #5E5850; }
    #wordEmbeddingsViz .label { font-size: 14px; font-weight: 700; fill: #111111; }
  </style>

  <g data-key="step1" data-only="1">
    <text x="240" y="120" font-size="22" font-weight="800" fill="#111" text-anchor="middle">"cat"</text><rect x="148" y="135" width="52" height="52" fill="#ffffff" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="174" y="169" font-size="24" font-weight="700" fill="#111" text-anchor="middle">c</text><line x1="174" y1="191" x2="174.0" y2="207.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="174,215 169.0,207.0 179.0,207.0" fill="#5E5850"/><text x="174" y="239" font-size="20" font-weight="800" fill="#3576C0" text-anchor="middle">99</text><rect x="214" y="135" width="52" height="52" fill="#ffffff" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="240" y="169" font-size="24" font-weight="700" fill="#111" text-anchor="middle">a</text><line x1="240" y1="191" x2="240.0" y2="207.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="240,215 235.0,207.0 245.0,207.0" fill="#5E5850"/><text x="240" y="239" font-size="20" font-weight="800" fill="#3576C0" text-anchor="middle">97</text><rect x="280" y="135" width="52" height="52" fill="#ffffff" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="306" y="169" font-size="24" font-weight="700" fill="#111" text-anchor="middle">t</text><line x1="306" y1="191" x2="306.0" y2="207.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="306,215 301.0,207.0 311.0,207.0" fill="#5E5850"/><text x="306" y="239" font-size="20" font-weight="800" fill="#3576C0" text-anchor="middle">116</text><text x="240" y="273" font-size="16" font-weight="700" fill="#111" text-anchor="middle">→ [99, 97, 116]</text>
    <text x="720" y="120" font-size="22" font-weight="800" fill="#111" text-anchor="middle">"dog"</text><rect x="628" y="135" width="52" height="52" fill="#ffffff" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="654" y="169" font-size="24" font-weight="700" fill="#111" text-anchor="middle">d</text><line x1="654" y1="191" x2="654.0" y2="207.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="654,215 649.0,207.0 659.0,207.0" fill="#5E5850"/><text x="654" y="239" font-size="20" font-weight="800" fill="#3576C0" text-anchor="middle">100</text><rect x="694" y="135" width="52" height="52" fill="#ffffff" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="720" y="169" font-size="24" font-weight="700" fill="#111" text-anchor="middle">o</text><line x1="720" y1="191" x2="720.0" y2="207.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="720,215 715.0,207.0 725.0,207.0" fill="#5E5850"/><text x="720" y="239" font-size="20" font-weight="800" fill="#3576C0" text-anchor="middle">111</text><rect x="760" y="135" width="52" height="52" fill="#ffffff" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="786" y="169" font-size="24" font-weight="700" fill="#111" text-anchor="middle">g</text><line x1="786" y1="191" x2="786.0" y2="207.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="786,215 781.0,207.0 791.0,207.0" fill="#5E5850"/><text x="786" y="239" font-size="20" font-weight="800" fill="#3576C0" text-anchor="middle">103</text><text x="720" y="273" font-size="16" font-weight="700" fill="#111" text-anchor="middle">→ [100, 111, 103]</text>

    <g transform="translate(80, 360)">
      <rect width="800" height="50" rx="10" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.2"/>
      <text x="400" y="20" class="label" text-anchor="middle">Сандар қайдан шығады: ASCII кестесі</text>
      <text x="400" y="40" class="small" text-anchor="middle">a = 97   ·   b = 98   ·   c = 99   ·   d = 100   ·   …   ·   z = 122   ·   ' ' = 32   ·   '!' = 33</text>
    </g>

    <g transform="translate(80, 440)">
      <rect width="800" height="130" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Компьютер мәтінді осылай сақтайды: 1 әріп = 1 сан (0–255)</text>
      <text x="400" y="60" class="small" text-anchor="middle">ASCII: нақты стандарт, әр мәтіндік файлда қолданылады.</text>
      <text x="400" y="82" class="small" text-anchor="middle">Бүтін сөз = сандар массиві. Алғаш ойға келетіні осы:</text>
      <text x="400" y="104" class="small" text-anchor="middle">осы массивтерді нейрожеліге беру. Әрі қарай: неге бұл жарамайды.</text>
    </g>
  </g>

  <g data-key="step2" data-only="1">
    <g transform="translate(80, 110)">
      <rect width="380" height="300" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
      <text x="190" y="32" class="label" fill="#C30B0A" text-anchor="middle">Кодтары жақын, мағынасы бөлек</text>

      <text x="100" y="80" font-size="22" font-weight="800" fill="#111" text-anchor="middle">"cat"</text>
      <text x="100" y="108" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">[99, 97, 116]</text>

      <text x="280" y="80" font-size="22" font-weight="800" fill="#111" text-anchor="middle">"car"</text>
      <text x="280" y="108" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">[99, 97, 114]</text>

      <text x="190" y="160" class="small" text-anchor="middle">Айырмасы бар болғаны 2,</text>
      <text x="190" y="178" class="small" text-anchor="middle">бір ғана орында</text>
      <text x="190" y="196" class="small" text-anchor="middle">→ ASCII үшін екеуі бірдей дерлік</text>

      <text x="190" y="235" class="text" font-weight="700" text-anchor="middle">Бірақ cat ≠ car</text>
      <text x="190" y="260" class="small" text-anchor="middle">(жануар vs көлік:</text>
      <text x="190" y="278" class="small" text-anchor="middle">мағыналық ұқсастық жоқ)</text>
    </g>

    <g transform="translate(500, 110)">
      <rect width="380" height="300" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
      <text x="190" y="32" class="label" fill="#C30B0A" text-anchor="middle">Мағынасы жақын, кодтары бөлек</text>

      <text x="100" y="80" font-size="22" font-weight="800" fill="#111" text-anchor="middle">"cat"</text>
      <text x="100" y="108" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">[99, 97, 116]</text>

      <text x="280" y="80" font-size="22" font-weight="800" fill="#111" text-anchor="middle">"kitten"</text>
      <text x="280" y="108" font-size="12" font-weight="700" fill="#3576C0" text-anchor="middle">[107, 105, 116, 116, 101, 110]</text>

      <text x="190" y="160" class="small" text-anchor="middle">Сандар мүлде басқа,</text>
      <text x="190" y="178" class="small" text-anchor="middle">массив ұзындықтары да басқа</text>

      <text x="190" y="235" class="text" font-weight="700" text-anchor="middle">Бірақ kitten ≈ cat</text>
      <text x="190" y="260" class="small" text-anchor="middle">(марғау мен мысық:</text>
      <text x="190" y="278" class="small" text-anchor="middle">туыс дерлік)</text>
    </g>

    <g transform="translate(80, 440)">
      <rect width="800" height="130" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">ASCII түсінуге емес, сақтауға оңтайландырылған</text>
      <text x="400" y="60" class="small" text-anchor="middle">ASCII сандары кестедегі таңбаларды нөмірлейді, болғаны сол.</text>
      <text x="400" y="82" class="small" text-anchor="middle">Олар «әріп қалай жазылатынын» бейнелейді, бірақ сөздің мағынасы туралы ештеңе білмейді.</text>
      <text x="400" y="106" class="small" text-anchor="middle">Басқа тәсіл керек: әріптер емес, сөздер деңгейінде.</text>
    </g>
  </g>

  <g data-key="step3" data-only="1">
<text x="175" y="131" class="label" text-anchor="middle">сөз</text><text x="376" y="131" class="label" text-anchor="middle">one-hot вектор</text><text x="570" y="131" class="label" text-anchor="middle">массив түрінде</text><text x="175" y="173" font-size="17" font-weight="700" fill="#111" text-anchor="middle">мысық</text><rect x="250" y="145" width="44" height="44" fill="#3576C0" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="272" y="174" font-size="20" font-weight="800" fill="#fff" text-anchor="middle">1</text><rect x="302" y="145" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="324" y="174" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="354" y="145" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="376" y="174" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="406" y="145" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="428" y="174" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="458" y="145" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="480" y="174" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><text x="515" y="172" font-size="14" font-weight="700" fill="#111">[1, 0, 0, 0, 0]</text><text x="175" y="229" font-size="17" font-weight="700" fill="#111" text-anchor="middle">ит</text><rect x="250" y="201" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="272" y="230" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="302" y="201" width="44" height="44" fill="#3576C0" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="324" y="230" font-size="20" font-weight="800" fill="#fff" text-anchor="middle">1</text><rect x="354" y="201" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="376" y="230" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="406" y="201" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="428" y="230" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="458" y="201" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="480" y="230" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><text x="515" y="228" font-size="14" font-weight="700" fill="#111">[0, 1, 0, 0, 0]</text><text x="175" y="285" font-size="17" font-weight="700" fill="#111" text-anchor="middle">көлік</text><rect x="250" y="257" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="272" y="286" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="302" y="257" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="324" y="286" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="354" y="257" width="44" height="44" fill="#3576C0" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="376" y="286" font-size="20" font-weight="800" fill="#fff" text-anchor="middle">1</text><rect x="406" y="257" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="428" y="286" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="458" y="257" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="480" y="286" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><text x="515" y="284" font-size="14" font-weight="700" fill="#111">[0, 0, 1, 0, 0]</text><text x="175" y="341" font-size="17" font-weight="700" fill="#111" text-anchor="middle">сүт</text><rect x="250" y="313" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="272" y="342" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="302" y="313" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="324" y="342" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="354" y="313" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="376" y="342" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="406" y="313" width="44" height="44" fill="#3576C0" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="428" y="342" font-size="20" font-weight="800" fill="#fff" text-anchor="middle">1</text><rect x="458" y="313" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="480" y="342" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><text x="515" y="340" font-size="14" font-weight="700" fill="#111">[0, 0, 0, 1, 0]</text><text x="175" y="397" font-size="17" font-weight="700" fill="#111" text-anchor="middle">үй</text><rect x="250" y="369" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="272" y="398" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="302" y="369" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="324" y="398" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="354" y="369" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="376" y="398" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="406" y="369" width="44" height="44" fill="#F4F4F4" stroke="#CCC" stroke-width="1" rx="6"/><text x="428" y="398" font-size="20" font-weight="600" fill="#999" text-anchor="middle">0</text><rect x="458" y="369" width="44" height="44" fill="#3576C0" stroke="#3576C0" stroke-width="1.5" rx="6"/><text x="480" y="398" font-size="20" font-weight="800" fill="#fff" text-anchor="middle">1</text><text x="515" y="396" font-size="14" font-weight="700" fill="#111">[0, 0, 0, 0, 1]</text>
    <g transform="translate(80, 460)">
      <rect width="800" height="110" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Әр сөз сөздікте бірегей «мекенжай» алады</text>
      <text x="400" y="58" class="small" text-anchor="middle">Вектор ұзындығы = сөздік өлшемі V. Сөздің орнында бір, қалғандарында нөл.</text>
      <text x="400" y="80" class="small" text-anchor="middle">Іс жүзінде V = 10 000–50 000 сөз. Түгелдей дерлік нөлден тұратын алып вектор.</text>
      <text x="400" y="102" class="small" text-anchor="middle">ASCII-ден жақсырақ: компьютер «үш әріпті» емес, «№42 сөзді» көреді.</text>
    </g>
  </g>

  <g data-key="step4" data-only="1">
<line x1="270" y1="405" x2="460.0" y2="405.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="470,405 460.0,410.0 460.0,400.0" fill="#5E5850"/><line x1="270" y1="405" x2="270.0" y2="215.0" stroke="#5E5850" stroke-width="1.5"/><polygon points="270,205 275.0,215.0 265.0,215.0" fill="#5E5850"/><line x1="270" y1="405" x2="392.4" y2="301.5" stroke="#5E5850" stroke-width="1.5"/><polygon points="400,295 395.6,305.3 389.1,297.6" fill="#5E5850"/><text x="440" y="432" class="small">1-ось</text><text x="265" y="195" class="small">2-ось</text><text x="340" y="378" class="small">3-ось</text><line x1="470" y1="405" x2="270" y2="205" stroke="#C30B0A" stroke-width="1.2" stroke-dasharray="5 4"/><line x1="470" y1="405" x2="400" y2="295" stroke="#C30B0A" stroke-width="1.2" stroke-dasharray="5 4"/><line x1="270" y1="205" x2="400" y2="295" stroke="#C30B0A" stroke-width="1.2" stroke-dasharray="5 4"/><rect x="352" y="293" width="36" height="20" rx="4" fill="#fff" stroke="#C30B0A" stroke-width="0.8"/><text x="370" y="308" font-size="13" font-weight="700" fill="#C30B0A" text-anchor="middle">√2</text><rect x="425" y="346" width="36" height="20" rx="4" fill="#fff" stroke="#C30B0A" stroke-width="0.8"/><text x="443" y="361" font-size="13" font-weight="700" fill="#C30B0A" text-anchor="middle">√2</text><rect x="303" y="238" width="36" height="20" rx="4" fill="#fff" stroke="#C30B0A" stroke-width="0.8"/><text x="321" y="253" font-size="13" font-weight="700" fill="#C30B0A" text-anchor="middle">√2</text><circle cx="470" cy="405" r="7" fill="#3576C0" stroke="#111" stroke-width="1.5"/><text x="480" y="411" class="label">мысық</text><circle cx="270" cy="205" r="7" fill="#3576C0" stroke="#111" stroke-width="1.5"/><text x="282" y="209" class="label">ит</text><circle cx="400" cy="295" r="7" fill="#3576C0" stroke="#111" stroke-width="1.5"/><text x="410" y="287" class="label">көлік</text><text x="258" y="423" class="small">0</text>
    <g transform="translate(560, 110)">
      <rect width="320" height="280" rx="12" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.5"/>
      <text x="160" y="35" class="label" text-anchor="middle">Не дұрыс емес?</text>
      <text x="20" y="72" class="small">• Барлық вектор бір-біріне</text>
      <text x="20" y="92" class="small">  перпендикуляр (ортогонал)</text>
      <text x="20" y="130" class="small">• Кез келген екі сөздің</text>
      <text x="20" y="150" class="small">  арақашықтығы бірдей: √2</text>
      <text x="20" y="190" class="small">  d(мысық, ит) =</text>
      <text x="20" y="210" class="small">  d(мысық, көлік) = √2</text>
      <text x="20" y="248" class="small" font-weight="700">• Семантика нөлге тең:</text>
      <text x="20" y="268" class="small" font-weight="700">  барлық сөз бірдей «бөтен»</text>
    </g>

    <g transform="translate(80, 460)">
      <rect width="800" height="110" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" fill="#C30B0A" text-anchor="middle">Мысық көлікке қарағанда итке жақынырақ деп айта алмаймыз</text>
      <text x="400" y="60" class="small" text-anchor="middle">V = 50 000 болғанда векторлар алып әрі сирек, әр сөз бөлек «арал».</text>
      <text x="400" y="82" class="small" text-anchor="middle">Геометриясы семантиканы бейнелейтін векторлар керек.</text>
      <text x="400" y="102" class="small" text-anchor="middle">Эмбеддингтер осылай пайда болады, ол келесі қадам.</text>
    </g>
  </g>

  <g data-key="step5" data-only="1">
<text x="290" y="135" class="label" text-anchor="middle">сөз → вектор (мысал үшін ұзындығы 2)</text><rect x="100" y="165" width="380" height="40" fill="#FAFAFA" stroke="#3576C0" stroke-width="0.6" rx="4"/><text x="210" y="190" font-size="16" font-weight="700" fill="#111" text-anchor="end">мысық</text><text x="235" y="190" font-size="16" fill="#5E5850" text-anchor="middle">→</text><text x="265" y="190" font-size="18" fill="#111">[</text><text x="320" y="190" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.85</text><text x="355" y="190" font-size="15" fill="#5E5850" text-anchor="middle">,</text><text x="395" y="190" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.20</text><text x="450" y="190" font-size="18" fill="#111">]</text><rect x="100" y="211" width="380" height="40" fill="#FFFFFF" stroke="#3576C0" stroke-width="0.6" rx="4"/><text x="210" y="236" font-size="16" font-weight="700" fill="#111" text-anchor="end">ит</text><text x="235" y="236" font-size="16" fill="#5E5850" text-anchor="middle">→</text><text x="265" y="236" font-size="18" fill="#111">[</text><text x="320" y="236" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.90</text><text x="355" y="236" font-size="15" fill="#5E5850" text-anchor="middle">,</text><text x="395" y="236" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.35</text><text x="450" y="236" font-size="18" fill="#111">]</text><rect x="100" y="257" width="380" height="40" fill="#FAFAFA" stroke="#3576C0" stroke-width="0.6" rx="4"/><text x="210" y="282" font-size="16" font-weight="700" fill="#111" text-anchor="end">сүт</text><text x="235" y="282" font-size="16" fill="#5E5850" text-anchor="middle">→</text><text x="265" y="282" font-size="18" fill="#111">[</text><text x="320" y="282" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.35</text><text x="355" y="282" font-size="15" fill="#5E5850" text-anchor="middle">,</text><text x="395" y="282" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.25</text><text x="450" y="282" font-size="18" fill="#111">]</text><rect x="100" y="303" width="380" height="40" fill="#FFFFFF" stroke="#3576C0" stroke-width="0.6" rx="4"/><text x="210" y="328" font-size="16" font-weight="700" fill="#111" text-anchor="end">көлік</text><text x="235" y="328" font-size="16" fill="#5E5850" text-anchor="middle">→</text><text x="265" y="328" font-size="18" fill="#111">[</text><text x="320" y="328" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.15</text><text x="355" y="328" font-size="15" fill="#5E5850" text-anchor="middle">,</text><text x="395" y="328" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.85</text><text x="450" y="328" font-size="18" fill="#111">]</text><rect x="100" y="349" width="380" height="40" fill="#FAFAFA" stroke="#3576C0" stroke-width="0.6" rx="4"/><text x="210" y="374" font-size="16" font-weight="700" fill="#111" text-anchor="end">үй</text><text x="235" y="374" font-size="16" fill="#5E5850" text-anchor="middle">→</text><text x="265" y="374" font-size="18" fill="#111">[</text><text x="320" y="374" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.20</text><text x="355" y="374" font-size="15" fill="#5E5850" text-anchor="middle">,</text><text x="395" y="374" font-size="15" font-weight="700" fill="#3576C0" text-anchor="middle">0.75</text><text x="450" y="374" font-size="18" fill="#111">]</text>
    <g transform="translate(540, 145)">
      <rect width="340" height="245" rx="12" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.5"/>
      <text x="170" y="32" class="label" text-anchor="middle">Ерекшеліктері</text>
      <text x="20" y="64" class="small">• Вектор қысқа:</text>
      <text x="20" y="83" class="small">  іс жүзінде 50–1000 сан</text>

      <text x="20" y="115" class="small">• Сандар нақты (0.34, -0.12...),</text>
      <text x="20" y="134" class="small">  нөл мен бір емес</text>

      <text x="20" y="166" class="small">• Оқыту кезінде таңдалады,</text>
      <text x="20" y="185" class="small">  қолмен берілмейді</text>

      <text x="20" y="216" class="small" font-weight="700">• Сандардың өзі кездейсоқ</text>
      <text x="20" y="232" class="small" font-weight="700">  көрінеді. Мағына геометрияда.</text>
    </g>

    <g transform="translate(80, 410)">
      <rect width="800" height="160" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">one-hot-пен салыстыру</text>
      <text x="400" y="60" class="small" text-anchor="middle">one-hot: ұзындығы 50 000, бәрі дерлік нөл, жалғыз 1</text>
      <text x="400" y="82" class="small" text-anchor="middle">embedding: ұзындығы 50–1000, барлық сан мәнді әрі нақты</text>
      <text x="400" y="104" class="small" text-anchor="middle">one-hot қолмен беріледі; эмбеддингтер мәтіндерден құрылады</text>
      <text x="400" y="135" class="small" text-anchor="middle" font-weight="700">Бұл сандарда геометриялық мағына пайда болады (келесі қадам).</text>
    </g>
  </g>

  <g data-key="step6" data-only="1">
<rect x="80" y="110" width="620" height="310" fill="#FAFCFF" stroke="#DDE" stroke-width="1" rx="6"/><line x1="110" y1="390" x2="675.0" y2="390.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="685,390 675.0,395.0 675.0,385.0" fill="#5E5850"/><line x1="110" y1="390" x2="110.0" y2="135.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="110,125 115.0,135.0 105.0,135.0" fill="#5E5850"/><text x="610" y="408" class="small">1-ось (→ тірі)</text><text class="small" transform="translate(98, 210) rotate(-90)" text-anchor="middle">2-ось (→ ірі)</text><ellipse cx="601.25" cy="311.25" rx="62" ry="48" fill="#73B222" fill-opacity="0.10" stroke="#73B222" stroke-width="1.3" stroke-dasharray="5 4"/><text x="601.25" y="254" class="label" fill="#73B222" text-anchor="middle">жануарлар</text><ellipse cx="216.25" cy="180" rx="58" ry="48" fill="#3576C0" fill-opacity="0.10" stroke="#3576C0" stroke-width="1.3" stroke-dasharray="5 4"/><text x="286.25" y="150" class="label" fill="#3576C0">ірі, жансыз</text><line x1="587.5" y1="330" x2="615" y2="292.5" stroke="#73B222" stroke-width="1.5" stroke-dasharray="5 4"/><text x="615.25" y="307.25" font-size="12" font-weight="700" fill="#73B222">жақын</text><line x1="587.5" y1="330" x2="202.5" y2="167.5" stroke="#C30B0A" stroke-width="1.5" stroke-dasharray="5 4"/><text x="365" y="266.75" font-size="12" font-weight="700" fill="#C30B0A">алыс</text><circle cx="587.5" cy="330" r="6" fill="#111" stroke="#111" stroke-width="1.5"/><text x="597.5" y="335" class="label" text-anchor="start">мысық</text><circle cx="615" cy="292.5" r="6" fill="#111" stroke="#111" stroke-width="1.5"/><text x="625" y="282.5" class="label" text-anchor="start">ит</text><circle cx="312.5" cy="317.5" r="6" fill="#111" stroke="#111" stroke-width="1.5"/><text x="322.5" y="322.5" class="label" text-anchor="start">сүт</text><circle cx="202.5" cy="167.5" r="6" fill="#111" stroke="#111" stroke-width="1.5"/><text x="192.5" y="157.5" class="label" text-anchor="end">көлік</text><circle cx="230" cy="192.5" r="6" fill="#111" stroke="#111" stroke-width="1.5"/><text x="240" y="210.5" class="label" text-anchor="start">үй</text>
    <g transform="translate(720, 110)">
      <rect width="160" height="310" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="80" y="32" class="label" text-anchor="middle">Не көрінеді</text>
      <text x="10" y="68" class="small">• мысық пен ит</text>
      <text x="10" y="86" class="small">  қатар орналасты</text>

      <text x="10" y="120" class="small">• көлік пен үй</text>
      <text x="10" y="138" class="small">  те жақын</text>

      <text x="10" y="172" class="small">• сүт</text>
      <text x="10" y="190" class="small">  бөлек тұр</text>

      <text x="10" y="240" class="small" font-weight="700">Кеңістіктегі</text>
      <text x="10" y="258" class="small" font-weight="700">қашықтық</text>
      <text x="10" y="276" class="small" font-weight="700">= мағыналық</text>
      <text x="10" y="294" class="small" font-weight="700">жақындық</text>
    </g>

    <g transform="translate(80, 440)">
      <rect width="800" height="130" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Енді геометрия мағына береді</text>
      <text x="400" y="60" class="small" text-anchor="middle">One-hot-та барлық сөздің арасы √2: бұдан пайда жоқ.</text>
      <text x="400" y="82" class="small" text-anchor="middle">Эмбеддингтерде: d(мысық, ит) кіші, d(мысық, көлік) үлкен.</text>
      <text x="400" y="106" class="small" text-anchor="middle">Модель дәл осы сандарды қайдан алады? Келесі қадам: оқыту.</text>
    </g>
  </g>

  <g data-key="step7" data-only="1">
    <g transform="translate(80, 110)">
      <rect width="800" height="135" rx="12" fill="#F4F8FF" stroke="#3576C0" stroke-width="1.2"/>
      <text x="400" y="32" class="label" text-anchor="middle">Модель мәтіндерден миллиондаған сөйлем көреді. Салыстырыңыз:</text>

      <text x="60" y="76" font-size="18" fill="#111">Үлпілдек</text>
      <rect x="172" y="58" width="80" height="28" fill="#73B222" fill-opacity="0.20" stroke="#73B222" stroke-width="1.5" rx="5"/>
      <text x="212" y="78" font-size="18" font-weight="800" fill="#73B222" text-anchor="middle">мысық</text>
      <text x="265" y="76" font-size="18" fill="#111">кілемшеде отыр.</text>

      <text x="60" y="115" font-size="18" fill="#111">Үлпілдек</text>
      <rect x="172" y="97" width="80" height="28" fill="#73B222" fill-opacity="0.20" stroke="#73B222" stroke-width="1.5" rx="5"/>
      <text x="212" y="117" font-size="18" font-weight="800" fill="#73B222" text-anchor="middle">күшік</text>
      <text x="265" y="115" font-size="18" fill="#111">кілемшеде отыр.</text>

      <text x="560" y="78" class="small" fill="#5E5850" font-weight="700">бірдей</text>
      <text x="560" y="96" class="small" fill="#5E5850" font-weight="700">контекст:</text>
      <text x="560" y="118" class="small" fill="#5E5850">«Үлпілдек ___ отыр»</text>
    </g>

    <g transform="translate(80, 270)">
      <rect width="800" height="170" rx="12" fill="#fff" stroke="#C29E08" stroke-width="1.2"/>
      <text x="400" y="28" class="label" text-anchor="middle" fill="#C29E08">Оқыту не істейді: векторларды жақындатады</text>

      <text x="160" y="58" class="small" text-anchor="middle" font-weight="700">Оқытуға дейін</text>
      <circle cx="90" cy="110" r="6" fill="none" stroke="#111" stroke-width="1.5" stroke-dasharray="3 2"/>
      <text x="90" y="132" class="small" text-anchor="middle">мысық</text>
      <circle cx="240" cy="130" r="6" fill="none" stroke="#111" stroke-width="1.5" stroke-dasharray="3 2"/>
      <text x="240" y="152" class="small" text-anchor="middle">күшік</text>

      <line x1="330" y1="115" x2="448.0" y2="115.0" stroke="#C29E08" stroke-width="2.5"/><polygon points="460,115 448.0,120.0 448.0,110.0" fill="#C29E08"/>
      <text x="395" y="103" class="small" text-anchor="middle" fill="#C29E08" font-weight="700">оқыту</text>
      <text x="395" y="138" class="small" text-anchor="middle">млрд мысал</text>

      <text x="620" y="58" class="small" text-anchor="middle" font-weight="700">Оқытудан кейін</text>
      <circle cx="600" cy="120" r="6" fill="#73B222" stroke="#111" stroke-width="1.5"/>
      <text x="600" y="142" class="small" text-anchor="middle" font-weight="700">мысық</text>
      <circle cx="645" cy="125" r="6" fill="#73B222" stroke="#111" stroke-width="1.5"/>
      <text x="645" y="147" class="small" text-anchor="middle" font-weight="700">күшік</text>

      <text x="622" y="95" class="small" fill="#73B222" font-weight="700" text-anchor="middle">қатар</text>
    </g>

    <g transform="translate(80, 460)">
      <rect width="800" height="110" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
      <text x="400" y="32" class="text" font-weight="700" text-anchor="middle">Word2Vec (2013): нейрожелі көрші сөздерді болжауды үйренеді</text>
      <text x="400" y="58" class="small" text-anchor="middle">«Мысық» пен «күшік» ұқсас тіркестерде кездеседі, сондықтан векторлары жақындайды.</text>
      <text x="400" y="80" class="small" text-anchor="middle">«Көлік» мұндай контекстерде кездеспейді, оның векторы алыста қалады.</text>
      <text x="400" y="100" class="small" text-anchor="middle">Миллиардтаған мысалдан кейін мағыналар картасы тұрақталады.</text>
    </g>
  </g>

  <g data-key="step8" data-only="1">
<rect x="140" y="100" width="680" height="310" fill="#FAFCFF" stroke="#DDE" stroke-width="1" rx="6"/><line x1="170" y1="380" x2="795.0" y2="380.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="805,380 795.0,385.0 795.0,375.0" fill="#5E5850"/><line x1="170" y1="380" x2="170.0" y2="125.0" stroke="#5E5850" stroke-width="1.2"/><polygon points="170,115 175.0,125.0 165.0,125.0" fill="#5E5850"/><text x="720" y="398" class="small">«әйелдік» →</text><text class="small" transform="translate(158, 190) rotate(-90)" text-anchor="middle">«корольдік» →</text><line x1="278.5" y1="325.5" x2="332.4" y2="209.9" stroke="#73B222" stroke-width="2.6"/><polygon points="337.5,199 337.0,212.0 327.9,207.8" fill="#73B222"/><line x1="603" y1="314" x2="656.9" y2="198.4" stroke="#73B222" stroke-width="2.6"/><polygon points="662,187.5 661.5,200.5 652.4,196.3" fill="#73B222"/><text x="296" y="267.25" class="small" fill="#73B222" font-weight="700" text-anchor="end">+ корольдік</text><text x="644.5" y="255.75" class="small" fill="#73B222" font-weight="700">+ корольдік</text><line x1="278.5" y1="325.5" x2="603" y2="314" stroke="#C29E08" stroke-width="1.5" stroke-dasharray="5 4"/><text x="440.75" y="339.75" class="small" fill="#C29E08" font-weight="700" text-anchor="middle">+ әйелдік</text><line x1="337.5" y1="199" x2="662" y2="187.5" stroke="#C29E08" stroke-width="1.5" stroke-dasharray="5 4"/><text x="499.75" y="183.25" class="small" fill="#C29E08" font-weight="700" text-anchor="middle">+ әйелдік</text><circle cx="278.5" cy="325.5" r="7" fill="#111" stroke="#fff" stroke-width="1.5"/><circle cx="337.5" cy="199" r="7" fill="#111" stroke="#fff" stroke-width="1.5"/><circle cx="603" cy="314" r="7" fill="#111" stroke="#fff" stroke-width="1.5"/><circle cx="662" cy="187.5" r="7" fill="#111" stroke="#fff" stroke-width="1.5"/><text x="268.5" y="330.5" class="label" text-anchor="end">ер адам</text><text x="327.5" y="204" class="label" text-anchor="end">король</text><text x="615" y="319" class="label">әйел</text><text x="674" y="192.5" class="label">королева</text>
    <g transform="translate(80, 430)">
      <rect width="800" height="140" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/>
      <text x="400" y="30" class="text" font-weight="700" text-anchor="middle">Эмбеддингтер мағыналық қатынастарды сақтайды</text>
      <text x="400" y="62" font-size="18" font-weight="800" fill="#73B222" text-anchor="middle">vec(король) − vec(ер адам) + vec(әйел) ≈ vec(королева)</text>
      <text x="400" y="90" class="small" text-anchor="middle">«Король» мен «ер адамның» айырмасы «королева» мен «әйелдің» айырмасымен бірдей вектор береді.</text>
      <text x="400" y="110" class="small" text-anchor="middle">Модель «корольдік» пен «әйелдікті» кеңістіктегі бағыттар ретінде үйренді.</text>
      <text x="400" y="130" class="small" text-anchor="middle" font-weight="700">Эмбеддингтермен есептеуге болады. Қазіргі барлық тілдік модельдер осылай жұмыс істейді.</text>
    </g>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · аңғал идея</div>
      <h4>Әріп → сан: ASCII</h4>
      <p>Мәтінді кодтаудың ең қарапайым тәсілі: әр әріпке ASCII кестесі бойынша сан беру. Бүтін сөз сандар массивіне айналады. Алғаш ойға келетіні осы, бірақ неге жарамайтыны әрі қарай көрінеді.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · ASCII мәселесі</div>
      <h4>Кодтардың жақындығы мағына жақындығына тең емес</h4>
      <p>«cat» пен «car» ASCII-де бар болғаны 2-ге ғана өзгеше, бірақ жануар мен көліктің ортақ ештеңесі жоқ. Ал «cat» пен «kitten» сөздерінің мағынасы бірдей дерлік, бірақ кодтары мүлде бөлек. Әріптер емес, сөздер деңгейіндегі тәсіл керек.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · one-hot encoding</div>
      <h4>Жақсырақ идея: one-hot кодтау</h4>
      <p>V сөзден тұратын сөздікте әр сөз ұзындығы V болатын вектор алады, онда жалғыз бір сөздің өз орнында тұрады. Бұл ASCII-ден жақсырақ: компьютер «үш әріпті» емес, «№42 сөзді» көреді.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · one-hot мәселесі</div>
      <h4>Барлық сөз бір-бірінен бірдей алыс</h4>
      <p>One-hot векторлар жұп-жұбымен ортогонал, сондықтан кез келген екі сөздің арақашықтығы бірдей: √2. Мысық көлікке қарағанда итке жақынырақ деп айта алмаймыз. Геометриясы семантиканы бейнелейтін векторлар керек.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · эмбеддингтер</div>
      <h4>Эмбеддинг: мағыналы сандардың тығыз векторы</h4>
      <p>Әр сөз нақты сандардың қысқа массивіне айналады (іс жүзінде 50–1000 мән). Олар қолмен берілмейді, модельді оқыту кезінде таңдалады. Сандардың өзі кездейсоқ көрінеді, мағынаны олардың геометриясы береді.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · мағына геометриясы</div>
      <h4>Мағынасы жақын сөздер қатар орналасады</h4>
      <p>Сол 5 сөз жазықтықтағы нүктелер түрінде: мысық пен ит қатар орналасты, көлік пен үй де жақын. Эмбеддингтер кеңістігіндегі қашықтық = мағыналық жақындық, ал one-hot мұны бере алмайды.</p>
    </div>
    <div class="step-panel" data-on="step7" data-focus="step7">
      <div class="step-kicker">7-қадам · қалай оқытылады</div>
      <h4>Контексті болжау арқылы оқыту</h4>
      <p>Word2Vec: ұқсас контекстерде кездесетін сөздер ұқсас векторлар алады. «Мысық» пен «күшік» бірдей тіркестерде кездеседі, сондықтан векторлары жақындайды, ал «көлік» мұндай контекстерде кездеспейді де, алыста қалады.</p>
    </div>
    <div class="step-panel" data-on="step8" data-focus="step8">
      <div class="step-kicker">8-қадам · арифметика</div>
      <h4>Сөз векторларымен есептеуге болады</h4>
      <p>Word2Vec классикасы: vec(король) − vec(ер адам) + vec(әйел) ≈ vec(королева). Модель «корольдік» пен «әйелдікті» кеңістіктегі бағыттар ретінде үйренді. Қазіргі барлық тілдік модельдер осылай құрылған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

Төменде сол эмбеддингтер жазықтықта, әр сөздің екі саны бар. «Қашықтықтар» режимінде сөзді шертіңіз: оң жақта одан қалған сөздерге дейінгі қашықтықтар шығады. «Word2Vec» бірдей тіркестердегі екі сөздің бір-біріне қалай жақындайтынын көрсетеді. «Арифметика» король, ер адам және әйел векторларын қосып, азайтады.

<div class="ai-live" id="vmEmb">
  <div class="stage-figure">
<svg id="vmEmbSvg" viewBox="0 0 900 430" role="img" aria-label="Сөз эмбеддингтері жазықтықтағы нүктелер ретінде: сөздер арасындағы қашықтықтар, Word2Vec оқытуы кезінде векторлардың жақындауы және король минус ер адам плюс әйел арифметикасы">
  <defs>
    <marker id="vmEmArrG" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto"><path d="M0,0 L8,3.5 L0,7 Z" fill="#4E8A12"/></marker>
    <marker id="vmEmArrY" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto"><path d="M0,0 L8,3.5 L0,7 Z" fill="#C29E08"/></marker>
  </defs>
  <g data-em="axes"></g>
  <g data-em="plot"></g>
  <g data-em="side"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-live-btns" role="group" aria-label="Режим">
      <button type="button" data-mode="dist" aria-pressed="true">Қашықтықтар</button>
      <button type="button" data-mode="w2v" aria-pressed="false">Word2Vec</button>
      <button type="button" data-mode="kq" aria-pressed="false">Арифметика</button>
    </div>
    <div class="ai-live-btns" data-for="w2v" hidden>
      <button type="button" data-em-act="one">1 мысал</button>
      <button type="button" data-em-act="many">30 мысал</button>
      <button type="button" data-em-act="reset">Басынан</button>
    </div>
    <div class="ai-live-btns" data-for="kq" hidden>
      <button type="button" data-em-act="next">Әрі қарай</button>
      <button type="button" data-em-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Эмбеддингтер · сөздер нүкте ретінде</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmEmb');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var P = { l: 50, t: 30, s: 360 };
  var EMB = { 'мысық': [0.85, 0.20], 'ит': [0.90, 0.35], 'сүт': [0.35, 0.25], 'көлік': [0.15, 0.85], 'үй': [0.20, 0.75] };
  var LAB = { 'мысық': [12, 18], 'ит': [-14, -12, 'end'], 'сүт': [12, 5], 'көлік': [12, -8], 'үй': [12, 16],
              'күшік': [12, 18], 'ер адам': [-12, 20, 'end'], 'әйел': [12, 18], 'король': [-12, -10, 'end'], 'королева': [12, -10] };
  var W2V0 = { 'мысық': [0.15, 0.80], 'күшік': [0.85, 0.20], 'көлік': [0.80, 0.85] };
  var CTX = [0.50, 0.39], RATE = 0.15;
  var KQ = { 'ер адам': [0.22, 0.22], 'әйел': [0.70, 0.28], 'король': [0.28, 0.78], 'королева': [0.77, 0.82] };
  var GUESS = [0.76, 0.84];
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function sx(v) { return P.l + v * P.s; }
  function sy(v) { return P.t + (1 - v) * P.s; }
  function dist(a, b) { return Math.hypot(a[0] - b[0], a[1] - b[1]); }
  function n2(v) { return (v < 0 ? '−' : '') + Math.abs(v).toFixed(2); }

  var axes = svg.querySelector('[data-em="axes"]');
  el('rect', { x: P.l, y: P.t, width: P.s, height: P.s, fill: '#FAFAF7', stroke: '#E0DDD3' }, axes);
  for (var t = 0.25; t < 1; t += 0.25) {
    el('line', { x1: sx(t), y1: P.t, x2: sx(t), y2: P.t + P.s, stroke: '#ECECEC' }, axes);
    el('line', { x1: P.l, y1: sy(t), x2: P.l + P.s, y2: sy(t), stroke: '#ECECEC' }, axes);
  }
  [0, 0.5, 1].forEach(function (v) {
    el('text', { x: sx(v), y: P.t + P.s + 18, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, axes, v);
    el('text', { x: P.l - 8, y: sy(v) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, v);
  });
  el('text', { x: P.l + P.s, y: P.t + P.s + 36, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, 'бірінші сан');
  el('text', { x: P.l - 34, y: P.t - 10, 'font-size': 13, fill: '#5E5850', 'font-family': F }, axes, 'екінші сан');

  var plot = svg.querySelector('[data-em="plot"]');
  var side = svg.querySelector('[data-em="side"]');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');
  var modeBtns = Array.prototype.slice.call(root.querySelectorAll('[data-mode]'));
  var groups = Array.prototype.slice.call(root.querySelectorAll('[data-for]'));

  var mode = 'dist', sel = ['мысық', 'ит'], w2v, w2vN, trails, kqStep = 0;
  function resetW2v() {
    w2v = { 'мысық': W2V0['мысық'].slice(), 'күшік': W2V0['күшік'].slice(), 'көлік': W2V0['көлік'].slice() };
    w2vN = 0; trails = { 'мысық': [W2V0['мысық'].slice()], 'күшік': [W2V0['күшік'].slice()] };
  }
  resetW2v();

  function clear() { while (plot.firstChild) plot.removeChild(plot.firstChild); while (side.firstChild) side.removeChild(side.firstChild); }
  function point(word, p, color, parent, onClick, hollow) {
    var grp = el('g', onClick ? { 'data-hit': '1' } : {}, parent);
    el('circle', { cx: sx(p[0]), cy: sy(p[1]), r: 16, fill: 'transparent' }, grp);
    el('circle', { cx: sx(p[0]), cy: sy(p[1]), r: 7, fill: hollow ? '#ffffff' : color, stroke: hollow ? color : '#ffffff', 'stroke-width': hollow ? 2.5 : 1.5 }, grp);
    var o = LAB[word] || [12, 5];
    el('text', { x: sx(p[0]) + o[0], y: sy(p[1]) + o[1], 'font-size': 15, 'font-weight': 700, fill: '#111111', 'text-anchor': o[2] || 'start', 'font-family': F }, grp, word);
    if (onClick) grp.addEventListener('click', onClick);
    return grp;
  }
  function arrow(a, b, color, marker, dash) {
    // наконечник не должен прятаться под точкой
    var x1 = sx(a[0]), y1 = sy(a[1]), x2 = sx(b[0]), y2 = sy(b[1]), L = Math.hypot(x2 - x1, y2 - y1), k = (L - 11) / L;
    return el('line', { x1: x1, y1: y1, x2: x1 + (x2 - x1) * k, y2: y1 + (y2 - y1) * k, stroke: color, 'stroke-width': 3, 'marker-end': marker, 'stroke-dasharray': dash || 'none' }, plot);
  }
  function text(x, y, s, attrs) {
    var a = { x: x, y: y, 'font-size': 15, fill: '#111111', 'font-family': F };
    for (var k in attrs || {}) a[k] = attrs[k];
    return el('text', a, side, s);
  }

  function renderDist() {
    var a = EMB[sel[0]], b = EMB[sel[1]];
    el('line', { x1: sx(a[0]), y1: sy(a[1]), x2: sx(b[0]), y2: sy(b[1]), stroke: '#3576C0', 'stroke-width': 2.5, 'stroke-dasharray': '6 4' }, plot);
    Object.keys(EMB).forEach(function (w) {
      point(w, EMB[w], w === sel[0] ? '#C30B0A' : '#3576C0', plot, function () {
        if (w !== sel[0]) { sel = [w, sel[0]]; render(); }
      });
    });
    text(450, 46, 'қашықтықтар · «' + sel[0] + '»', { 'font-weight': 700, fill: '#C30B0A' });
    var others = Object.keys(EMB).filter(function (w) { return w !== sel[0]; })
      .sort(function (u, v) { return dist(EMB[sel[0]], EMB[u]) - dist(EMB[sel[0]], EMB[v]); });
    var X0 = 560, K = 200;
    others.forEach(function (w, i) {
      var y = 76 + i * 34, d = dist(a, EMB[w]);
      text(X0 - 10, y + 5, w, { 'text-anchor': 'end', 'font-size': 14, 'font-weight': w === sel[1] ? 700 : 400 });
      el('rect', { x: X0, y: y - 9, width: d * K, height: 18, rx: 3, fill: w === sel[1] ? '#3576C0' : '#B9D0EA' }, side);
      text(X0 + d * K + 8, y + 5, d.toFixed(2), { 'font-size': 14, 'font-weight': 700 });
    });
    var oh = X0 + Math.SQRT2 * K;
    el('line', { x1: oh, y1: 60, x2: oh, y2: 76 + 3 * 34 + 14, stroke: '#8E8A82', 'stroke-width': 1.6, 'stroke-dasharray': '4 4' }, side);
    text(oh, 228, 'one-hot: √2 ≈ 1.41', { 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end' });
    text(450, 270, 'd(' + sel[0] + ', ' + sel[1] + ') =', { 'font-weight': 700 });
    text(450, 296, '√((' + n2(b[0]) + ' − ' + n2(a[0]) + ')² + (' + n2(b[1]) + ' − ' + n2(a[1]) + ')²) = ' + dist(a, b).toFixed(2), { 'font-size': 14 });
    text(450, 336, 'One-hot-та кез келген екі сөздің арасы √2,', { 'font-size': 13, fill: '#5E5850' });
    text(450, 354, 'сондықтан ол мағына туралы ештеңе айтпайды.', { 'font-size': 13, fill: '#5E5850' });
    var near = others[0];
    return ['Ең жақын көрші · «' + sel[0] + '»: «' + near + '», ' + dist(a, EMB[near]).toFixed(2),
      'Сөздер арасындағы қашықтық нүктелердің кәдімгі қашықтығы сияқты есептеледі: координаталар айырмасының квадраттары, қосынды, түбір. ' +
      'Мысықтан итке дейін 0.16, мысықтан көлікке дейін 0.96, алты есе алыс. One-hot-та екі қашықтық та √2 болар еді. ' +
      'Басқа сөзді шертсеңіз, қашықтықтар содан бастап қайта есептеледі.'];
  }

  function renderW2v() {
    el('circle', { cx: sx(CTX[0]), cy: sy(CTX[1]), r: 30, fill: '#FFFBEB', stroke: '#C29E08', 'stroke-width': 1.5, 'stroke-dasharray': '4 3' }, plot);
    el('text', { x: sx(CTX[0]), y: sy(CTX[1]) + 48, 'font-size': 12, fill: '#8A6D00', 'text-anchor': 'middle', 'font-family': F }, plot, 'ортақ контекст');
    ['мысық', 'күшік'].forEach(function (w) {
      el('polyline', { points: trails[w].map(function (q) { return sx(q[0]) + ',' + sy(q[1]); }).join(' '), fill: 'none', stroke: '#B9D0EA', 'stroke-width': 2 }, plot);
    });
    point('көлік', w2v['көлік'], '#8E8A82', plot);
    var cur = w2vN === 0 ? null : (w2vN % 2 === 1 ? 'мысық' : 'күшік');
    point('мысық', w2v['мысық'], cur === 'мысық' ? '#C30B0A' : '#3576C0', plot);
    point('күшік', w2v['күшік'], cur === 'күшік' ? '#C30B0A' : '#3576C0', plot);
    var phr = [['Үлпілдек ', 'мысық', ' кілемшеде отыр'], ['Үлпілдек ', 'күшік', ' кілемшеде отыр']];
    phr.forEach(function (s, i) {
      var t = text(450, 50 + i * 30, '', { 'font-size': 16 });
      el('tspan', { fill: '#8A6D00' }, t, s[0]);
      el('tspan', { 'font-weight': 800, fill: cur === s[1] ? '#C30B0A' : '#3576C0' }, t, s[1]);
      el('tspan', { fill: '#8A6D00' }, t, s[2]);
    });
    text(450, 130, 'оқыту мысалдары: ' + w2vN, { 'font-weight': 700 });
    var dk = dist(w2v['мысық'], w2v['күшік']), da = dist(w2v['мысық'], w2v['көлік']);
    text(450, 170, 'd(мысық, күшік) = ' + dk.toFixed(2), { 'font-size': 18, 'font-weight': 800, fill: '#4E8A12' });
    text(450, 200, 'd(мысық, көлік) = ' + da.toFixed(2), { 'font-size': 18, 'font-weight': 800, fill: '#8E8A82' });
    text(450, 250, 'Ықшамдау: нағыз Word2Vec контекст векторын да', { 'font-size': 13, fill: '#5E5850' });
    text(450, 268, 'жылжытады, ал өлшемдері жүздеп саналады.', { 'font-size': 13, fill: '#5E5850' });
    if (w2vN === 0) {
      return ['Басында векторлар кездейсоқ',
        'Оқытуға дейін мысық пен күшік әр бұрышта тұр, арақашықтығы ' + dk.toFixed(2) + '. Word2Vec сөз бойынша көршілерін болжауды үйренеді. ' +
        'Мысық пен күшіктің көршілері бірдей («үлпілдек», «кілемшеде отыр»), сондықтан әр мысалда сөз векторы ортақ контекстке қарай аздап жылжиды. ' +
        '«1 мысал» батырмасын басыңыз.'];
    }
    return ['Мысал ' + w2vN + ': жылжитын сөз «' + cur + '»',
      'Бұл мысалда кездескен сөз: «' + cur + '». Оның векторы тіркес контекстіне дейінгі жолдың 15 %-ына жылжыды. Мысық пен күшік бірдей тіркестерде кездеседі, ' +
      'сондықтан екеуі де бір нүктеге тартылады, арақашықтығы қазір ' + dk.toFixed(2) + '. Көлік бұл тіркестерде кездеспейді, сондықтан орнында тұр.'];
  }

  function renderKq() {
    var w = KQ['әйел'], m = KQ['ер адам'], k = KQ['король'], q = KQ['королева'];
    if (kqStep >= 4) {
      arrow(m, k, '#C29E08', 'url(#vmEmArrY)');
      arrow(w, q, '#C29E08', 'url(#vmEmArrY)');
      el('text', { x: sx(0.17), y: sy(0.52), 'font-size': 13, 'font-weight': 700, fill: '#8A6D00', 'text-anchor': 'end', 'font-family': F }, plot, 'корольдік');
    }
    if (kqStep >= 1) {
      arrow(m, w, '#4E8A12', 'url(#vmEmArrG)');
      el('text', { x: sx(0.46), y: sy(0.25) - 10, 'font-size': 13, 'font-weight': 700, fill: '#4E8A12', 'text-anchor': 'middle', 'font-family': F }, plot, 'әйелдік');
    }
    if (kqStep >= 2) arrow(k, GUESS, '#4E8A12', 'url(#vmEmArrG)', '7 4');
    if (kqStep >= 3) el('line', { x1: sx(GUESS[0]), y1: sy(GUESS[1]), x2: sx(q[0]), y2: sy(q[1]), stroke: '#C30B0A', 'stroke-width': 3 }, plot);
    Object.keys(KQ).forEach(function (wd) { point(wd, KQ[wd], '#3576C0', plot); });
    if (kqStep >= 2) el('circle', { cx: sx(GUESS[0]), cy: sy(GUESS[1]), r: 6, fill: '#ffffff', stroke: '#4E8A12', 'stroke-width': 2.5 }, plot);
    var lines = [
      ['король', '[0.28, 0.78]'], ['ер адам', '[0.22, 0.22]'], ['әйел', '[0.70, 0.28]']
    ];
    lines.forEach(function (l, i) {
      var on = i === 0 || kqStep >= 1;
      text(450, 50 + i * 28, (i === 0 ? '   ' : i === 1 ? '− ' : '+ ') + l[0], { fill: on ? '#111111' : '#C9C3B5', 'font-weight': 700 });
      text(600, 50 + i * 28, l[1], { fill: on ? '#111111' : '#C9C3B5' });
    });
    if (kqStep >= 1) text(450, 140, 'әйел − ер адам = [0.48, 0.06]: «әйелдік»', { 'font-size': 14, fill: '#4E8A12', 'font-weight': 700 });
    if (kqStep >= 2) text(450, 172, '= [0.76, 0.84]', { 'font-size': 18, 'font-weight': 800, fill: '#4E8A12' });
    if (kqStep >= 3) {
      text(450, 210, 'ең жақын сөз: королева [0.77, 0.82]', { 'font-size': 14, 'font-weight': 700 });
      text(450, 234, 'ауытқу √(0.01² + 0.02²) = 0.02', { 'font-size': 14, 'font-weight': 700, fill: '#C30B0A' });
    }
    if (kqStep >= 4) {
      text(450, 272, 'ер адам → король, әйел → королева:', { 'font-size': 14, fill: '#8A6D00', 'font-weight': 700 });
      text(450, 292, 'бірдей дерлік жебе', { 'font-size': 14, fill: '#8A6D00', 'font-weight': 700 });
    }
    var N = [
      ['Жазықтықтағы төрт сөз', '«Король» векторын алып, «ер адамды» азайтып, «әйелді» қосайық. «Әрі қарай» батырмасын басып отырыңыз.'],
      ['«Әйел − ер адам» айырмасы', 'Координаталарды азайтамыз: [0.70 − 0.22, 0.28 − 0.22] = [0.48, 0.06]. Бұл ер адамнан әйелге қарай жебе, «әйелдік» бағыты.'],
      ['Корольді «әйелдік» бойымен жылжытамыз', 'Сол жебені корольге қосамыз: [0.28 + 0.48, 0.78 + 0.06] = [0.76, 0.84]. Бұл нүктеде сөз жоқ, ең жақынын іздейміз.'],
      ['Ең жақыны королева, ауытқу 0.02', 'Шыққан нүктеден королеваға дейін 0.02, қалған сөздер әлдеқайда алыс. Демек, король − ер адам + әйел ≈ королева.'],
      ['Корольдік те бағытқа айналды', 'Ер адамнан корольге және әйелден королеваға бірдей дерлік жебе апарады. Модель «корольдік» пен «әйелдікті» бағыттар ретінде үйренді, векторларды қосу арқылы сол бағыттармен жүруге болады.']
    ];
    root.querySelector('[data-em-act="next"]').disabled = kqStep >= 4;
    return N[kqStep];
  }

  function render() {
    clear();
    modeBtns.forEach(function (b) { b.setAttribute('aria-pressed', b.dataset.mode === mode ? 'true' : 'false'); });
    groups.forEach(function (g) { g.hidden = g.dataset.for !== mode; });
    var n = mode === 'dist' ? renderDist() : mode === 'w2v' ? renderW2v() : renderKq();
    root.querySelector('.step-kicker').textContent = mode === 'dist' ? 'Эмбеддингтер · қашықтықтар' : mode === 'w2v' ? 'Эмбеддингтер · қалай үйретіледі' : 'Эмбеддингтер · арифметика';
    titleEl.textContent = n[0];
    textEl.textContent = n[1];
  }

  function stepW2v() {
    w2vN += 1;
    var w = w2vN % 2 === 1 ? 'мысық' : 'күшік', p = w2v[w];
    p[0] += RATE * (CTX[0] - p[0]); p[1] += RATE * (CTX[1] - p[1]);
    trails[w].push(p.slice());
  }
  var timer = null;
  function stop() { if (timer) { clearInterval(timer); timer = null; } }
  modeBtns.forEach(function (b) { b.addEventListener('click', function () { stop(); mode = b.dataset.mode; render(); }); });
  root.querySelector('[data-em-act="one"]').addEventListener('click', function () { stop(); stepW2v(); render(); });
  root.querySelector('[data-em-act="many"]').addEventListener('click', function () {
    stop(); var left = 30;
    timer = setInterval(function () { stepW2v(); render(); if (--left <= 0) stop(); }, 90);
  });
  root.querySelector('[data-em-act="next"]').addEventListener('click', function () { if (kqStep < 4) kqStep += 1; render(); });
  Array.prototype.forEach.call(root.querySelectorAll('[data-em-act="reset"]'), function (b) {
    b.addEventListener('click', function () { stop(); if (mode === 'w2v') resetW2v(); else kqStep = 0; render(); });
  });
  render();
})();
</script>

### 3.4. Бәріне ортақ нәрсе

Бір қадам шегініп қарасақ, бәрінде бір көрініс:

| Дерек түрі | Неге айналады | Пішіні |
| --- | --- | --- |
| Кесте (бір объект) | вектор | `(m,)` |
| Сурет | тензор | `(H × W × C)` |
| Мәтін (сөз/токен) | эмбеддинг-вектор | `(d,)` |
| Аудио, уақыттық қатарлар | вектор / 1D-сигнал | `(t,)` |

Бөлім қорытындысы: **кез келген кіріс пішіні бекітілген сандар тензорына келіп тіреледі.** Қандай модельді қолдана алатынымызды ең алдымен осы пішін анықтайды.
<div class="stage" id="stageTensors" tabindex="0">
  <div class="stage-figure">
<svg id="mlTensors" viewBox="0 160 960 390" role="img" aria-label="Кез келген кіріс сандар тензорына айналады">
  <style>
    #mlTensors { font-family: Helvetica, Arial, sans-serif; }
    #mlTensors .lbl { font-size: 15px; fill: #111111; }
    #mlTensors .mono { font-size: 15px; fill: #111111; font-family: "Courier New", monospace; }
    #mlTensors .text { font-size: 16px; fill: #111111; }
    #mlTensors .small { font-size: 13px; fill: #5E5850; }
    #mlTensors .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    #mlTensors .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    #mlTensors .box-dark   { fill: #1b1d26; rx: 14; }
  </style>
  <defs>
    <marker id="tsArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="step1" data-only="1">
    <rect class="box-blue" x="80" y="230" width="200" height="160"/>
    <text x="180" y="270" class="lbl" text-anchor="middle" font-weight="700">Кесте</text>
    <g stroke="#3576C0" stroke-width="1.2" fill="none">
      <rect x="110" y="290" width="140" height="60"/>
      <line x1="110" y1="310" x2="250" y2="310"/>
      <line x1="110" y1="330" x2="250" y2="330"/>
      <line x1="157" y1="290" x2="157" y2="350"/>
      <line x1="203" y1="290" x2="203" y2="350"/>
    </g>

    <rect class="box-blue" x="380" y="230" width="200" height="160"/>
    <text x="480" y="270" class="lbl" text-anchor="middle" font-weight="700">Сурет</text>
    <g>
      <rect x="440" y="288" width="20" height="20" fill="#C30B0A"/>
      <rect x="460" y="288" width="20" height="20" fill="#C29E08"/>
      <rect x="480" y="288" width="20" height="20" fill="#73B222"/>
      <rect x="500" y="288" width="20" height="20" fill="#3576C0"/>
      <rect x="440" y="308" width="20" height="20" fill="#C29E08"/>
      <rect x="460" y="308" width="20" height="20" fill="#73B222"/>
      <rect x="480" y="308" width="20" height="20" fill="#3576C0"/>
      <rect x="500" y="308" width="20" height="20" fill="#C30B0A"/>
      <rect x="440" y="328" width="20" height="20" fill="#73B222"/>
      <rect x="460" y="328" width="20" height="20" fill="#3576C0"/>
      <rect x="480" y="328" width="20" height="20" fill="#C30B0A"/>
      <rect x="500" y="328" width="20" height="20" fill="#C29E08"/>
    </g>

    <rect class="box-blue" x="680" y="230" width="200" height="160"/>
    <text x="780" y="270" class="lbl" text-anchor="middle" font-weight="700">Мәтін</text>
    <text x="780" y="325" text-anchor="middle" font-size="26" font-weight="700" fill="#3576C0">«мысық»</text>

    <text x="480" y="450" class="text" text-anchor="middle" font-weight="700">Жәшіктің ішінде мұның бәрі сандарға айналуы керек</text>
    <text x="480" y="482" class="small" text-anchor="middle">Әрқайсысымен бұл қалай болатынын әрі қарай көреміз</text>
  </g>

  <g data-key="step2" data-only="1">
    <text x="200" y="220" class="lbl" text-anchor="middle">Бір пәтер</text>
    <rect x="90" y="235" width="220" height="30" fill="#F2F7FD"/>
    <g stroke="#3576C0" stroke-width="1.3" fill="none">
      <rect x="90" y="235" width="220" height="150"/>
      <line x1="90" y1="265" x2="310" y2="265"/>
      <line x1="90" y1="295" x2="310" y2="295"/>
      <line x1="90" y1="325" x2="310" y2="325"/>
      <line x1="90" y1="355" x2="310" y2="355"/>
      <line x1="200" y1="235" x2="200" y2="385"/>
    </g>
    <g class="small" fill="#5E5850">
      <text x="100" y="255" font-weight="700" fill="#3576C0">белгі</text><text x="210" y="255" font-weight="700" fill="#3576C0">мән</text>
      <text x="100" y="285">аудан</text><text x="240" y="285">65</text>
      <text x="100" y="315">бөлме</text><text x="240" y="315">2</text>
      <text x="100" y="345">қабат</text><text x="240" y="345">4</text>
      <text x="100" y="375">жасы</text><text x="240" y="375">10</text>
    </g>

    <line x1="330" y1="310" x2="452" y2="310" stroke="#5E5850" stroke-width="2.5" marker-end="url(#tsArrow)"/>

    <rect class="box-green" x="470" y="270" width="410" height="80"/>
    <text x="675" y="318" class="mono" text-anchor="middle" font-weight="700" fill="#73B222">x = [65, 2, 4, 10]</text>

    <text x="675" y="380" class="small" text-anchor="middle">Пішіні <tspan font-weight="700">(m,)</tspan> вектор: қатар тұрған m белгі</text>
    <text x="480" y="500" class="small" text-anchor="middle">Рет маңызды: 2-орын әрқашан «бөлме», 3-орын әрқашан «қабат»</text>
  </g>

  <g data-key="step3" data-only="1">
    <text x="150" y="250" class="lbl" text-anchor="middle">Бір пиксель</text>
    <rect x="100" y="264" width="100" height="100" fill="#dc82c8" stroke="#3576C0" stroke-width="1.5"/>

    <line x1="216" y1="314" x2="338" y2="314" stroke="#5E5850" stroke-width="2.5" marker-end="url(#tsArrow)"/>

    <rect class="box-red"   x="350" y="240" width="150" height="44" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.45" rx="14"/>
    <text x="425" y="268" class="mono" text-anchor="middle" font-weight="700" fill="#C30B0A">R = 220</text>
    <rect class="box-green" x="350" y="292" width="150" height="44"/>
    <text x="425" y="320" class="mono" text-anchor="middle" font-weight="700" fill="#73B222">G = 130</text>
    <rect class="box-blue"  x="350" y="344" width="150" height="44"/>
    <text x="425" y="372" class="mono" text-anchor="middle" font-weight="700" fill="#3576C0">B = 200</text>

    <line x1="516" y1="314" x2="588" y2="314" stroke="#5E5850" stroke-width="2.5" marker-end="url(#tsArrow)"/>
    <rect x="605" y="270" width="255" height="88" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3" rx="14"/>
    <text x="732" y="305" class="text" text-anchor="middle" font-weight="700">3D-тензор</text>
    <text x="732" y="335" class="mono" text-anchor="middle">(H × W × C)</text>

    <text x="480" y="500" class="small" text-anchor="middle">Бүкіл сурет: осындай пиксельдер торы, биіктік × ені × 3 арна</text>
  </g>

  <g data-key="step4" data-only="1">
    <rect class="box-blue" x="120" y="270" width="160" height="80"/>
    <text x="200" y="318" text-anchor="middle" font-size="24" font-weight="700" fill="#3576C0">«мысық»</text>

    <line x1="296" y1="310" x2="418" y2="310" stroke="#5E5850" stroke-width="2.5" marker-end="url(#tsArrow)"/>

    <rect class="box-green" x="435" y="270" width="445" height="80"/>
    <text x="657" y="318" class="mono" text-anchor="middle" font-weight="700" fill="#73B222">[0.21, -0.45, 0.78, …]</text>

    <text x="480" y="420" class="small" text-anchor="middle">Сандар қолмен берілмейді: модель оларды <tspan font-weight="700">орналастырады</tspan>,</text>
    <text x="480" y="446" class="small" text-anchor="middle">сонда мағынасы жақын сөздер жақын векторлар алады</text>
    <text x="480" y="510" class="small" text-anchor="middle">Пішіні <tspan font-weight="700">(d,)</tspan> вектор: әдетте 50–1000 сан</text>
  </g>

  <g data-key="step5" data-only="1">
    <rect class="box-blue" x="60" y="180" width="190" height="56"/>
    <text x="80" y="215" class="lbl" font-weight="700">Кесте</text>
    <text x="230" y="215" class="mono" text-anchor="end" fill="#5E5850">(m,)</text>

    <rect class="box-blue" x="60" y="250" width="190" height="56"/>
    <text x="80" y="285" class="lbl" font-weight="700">Сурет</text>
    <text x="230" y="285" class="mono" text-anchor="end" fill="#5E5850">(H×W×C)</text>

    <rect class="box-blue" x="60" y="320" width="190" height="56"/>
    <text x="80" y="355" class="lbl" font-weight="700">Мәтін</text>
    <text x="230" y="355" class="mono" text-anchor="end" fill="#5E5850">(d,)</text>

    <rect class="box-blue" x="60" y="390" width="190" height="56"/>
    <text x="80" y="425" class="lbl" font-weight="700">Аудио</text>
    <text x="230" y="425" class="mono" text-anchor="end" fill="#5E5850">(t,)</text>

    <line x1="250" y1="208" x2="452" y2="300" stroke="#5E5850" stroke-width="2" marker-end="url(#tsArrow)"/>
    <line x1="250" y1="278" x2="452" y2="305" stroke="#5E5850" stroke-width="2" marker-end="url(#tsArrow)"/>
    <line x1="250" y1="348" x2="452" y2="315" stroke="#5E5850" stroke-width="2" marker-end="url(#tsArrow)"/>
    <line x1="250" y1="418" x2="452" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#tsArrow)"/>

    <rect class="box-green" x="460" y="270" width="210" height="80"/>
    <text x="565" y="305" class="text" text-anchor="middle" font-weight="800" fill="#73B222">тензор</text>
    <text x="565" y="332" class="small" text-anchor="middle">жай сандар</text>

    <line x1="676" y1="310" x2="742" y2="310" stroke="#5E5850" stroke-width="2.5" marker-end="url(#tsArrow)"/>

    <rect class="box-dark" x="750" y="270" width="150" height="80"/>
    <text x="825" y="316" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>

    <text x="480" y="525" class="text" text-anchor="middle" font-weight="700">Кез келген кіріс пішіні бекітілген сандар тензорына айналады</text>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · тек сандар</div>
      <h4>Модель тек сандарды түсінеді</h4>
      <p>Сурет, мәтін, кесте: модель үшін бұлар сандар жиыны. Жәшіктің ішінде мұның бәрі сандарға айналуы керек. Деректердің әр түрімен бұл қалай болатынын әрі қарай көреміз.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · кесте</div>
      <h4>Кесте → сандар векторы</h4>
      <p>Кестенің бір жолы реті бекітілген сандар тізіміне, пішіні (m,) болатын векторға айналады. Рет маңызды: 2-орын әрқашан «бөлме», 3-орын әрқашан «қабат».</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · сурет</div>
      <h4>Сурет → сандар тензоры</h4>
      <p>Әр пиксель R, G, B арналары бойынша қарқындылық сандарын сақтайды. Бүкіл сурет осындай пиксельдер торынан тұрады: биіктік × ені × 3 арна, яғни 3D-тензор.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · мәтін</div>
      <h4>Мәтін → эмбеддинг-вектор</h4>
      <p>Сөз пішіні (d,) болатын нақты сандардың қысқа векторына айналады, әдетте 50–1000 мән. Сандар қолмен берілмейді: модель оларды мағынасы жақын сөздер жақын векторлар алатындай етіп орналастырады.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · бәріне ортақ нәрсе</div>
      <h4>Кез келген кіріс сандар тензорына келіп тіреледі</h4>
      <p>Кірісте не болса да (кесте, сурет, мәтін немесе аудио), модель жәшігіне бір ғана объект кіреді: пішіні бекітілген сандар тензоры. Әрі қарай бұл сандардың қайдан шыққаны модель үшін маңызды емес.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

## 4. Ішінде не бар: жәшік «бірдеңе істейді»

Мұнда уәдемізде тұрып, **жәшікті ашпаймыз**. Ең қажетін ғана айтайық:

ішінде бапталатын параметрлері бар `f` функциясы отыр. Бұл параметрлер **деректер бойынша таңдалады**: оқыту деген осы. Оқытудан кейін жәшік бекітіледі: оған `x` кірісін береміз → `ŷ = f(x)` болжамын аламыз.

Сырттан қарау үшін бір нәрсе жеткілікті: жәшік **белгілі бір пішіндегі кірісті белгілі бір түрдегі шығысқа айналдырады**. Мұны нақты қалай істейтінін келесі мақалада регрессия мысалында талдап, оқытудың бүкіл пайплайнын қадамдап құрастырамыз.

## 5. Шығыста не бар: шығыс түрі есепті анықтайды

Енді жәшіктің екінші жағына көшейік. Мұнда қарапайым ереже бар:

> **Алдымен шығысқа қараймыз.** Қай модельді алуды, қай шығын функциясын оңтайландыруды және сапаны қандай метрикалармен өлшеуді сол анықтайды.

Модель нақты не шығарады? «Жауап» дегіміз келеді: «спам», «мысық», «215 000 $». Бірақ әлем детерминді емес. Ұқсас хаттардың бірі жарнама, бірі маңызды хабарлама болуы мүмкін; сипаттамасы бірдей екі үй әр бағаға сатылады. Сондықтан есеп былай қойылады: **x кірісі бойынша модель барлық мүмкін y жауаптарының ықтималдықтарын шығарады.** Ықтималдықтар теориясында бұл шартты үлестірім деп аталады:

$$p(y \mid x)$$

Бұл «кіріс x болса, y жауабы қаншалықты ықтимал» деп оқылады. Нақты жауап («спам» немесе «215 000 $») осы үлестірімнен алынады.

Әрі қарай ықтималдықтар теориясындағы бұрыннан бар бөлініс жұмыс істейді. Кездейсоқ шамалар екі түрлі болады: **дискретті** және **үздіксіз**, олардың ықтималдықтары әртүрлі беріледі. Модельдердің шығыстары да осы екі түрге бөлінеді.

### 5.1. Дискретті шығыс: әр нұсқаның ықтималдығы

Ең қарапайым мысалдан, кәдімгі ойын сүйегін тастаудан бастайық. Оның алты жағы бар, алты санның біреуі ғана түсуі мүмкін: 1, 2, 3, 4, 5 немесе 6. Сүйекте «3.5» немесе «2.7» деген болмайды: көрші нәтижелердің арасы бос.

<div class="stage-figure" style="background:#ffffff;border:1px solid #E4E1D7;border-radius:14px;padding:20px;margin:24px 0;">
<svg id="diceOutcomes" viewBox="0 0 960 460" role="img" aria-label="Сүйек тастаудың алты нәтижесі: 3.5 мәні мүмкін емес">
  <style>
    #diceOutcomes { font-family: Helvetica, Arial, sans-serif; }
    #diceOutcomes .text { font-size: 16px; fill: #111111; }
    #diceOutcomes .small { font-size: 13px; fill: #5E5850; }
    #diceOutcomes .lbl { font-size: 15px; fill: #111111; }
    #diceOutcomes .box-red { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    #diceOutcomes .box-green { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
  </style>
  <g>
    <text x="140" y="25" class="lbl">Алты жақты сүйекті тастаудың мүмкін нәтижелері:</text>

    <g>
      <rect x="220" y="65" width="135" height="90" rx="14" fill="#F6F5F3" stroke="#DADADA" stroke-width="1.5"/>
      <circle cx="287.5" cy="110" r="10" fill="#111111"/>
      <text x="287.5" y="182" class="small" text-anchor="middle" font-weight="700">1-жақ</text>

      <rect x="412" y="65" width="135" height="90" rx="14" fill="#F6F5F3" stroke="#DADADA" stroke-width="1.5"/>
      <circle cx="442" cy="127" r="10" fill="#111111"/>
      <circle cx="517" cy="83" r="10" fill="#111111"/>
      <text x="479.5" y="182" class="small" text-anchor="middle" font-weight="700">2-жақ</text>

      <rect x="604" y="65" width="135" height="90" rx="14" fill="#F6F5F3" stroke="#DADADA" stroke-width="1.5"/>
      <circle cx="634" cy="132" r="10" fill="#111111"/>
      <circle cx="671.5" cy="110" r="10" fill="#111111"/>
      <circle cx="709" cy="88" r="10" fill="#111111"/>
      <text x="671.5" y="182" class="small" text-anchor="middle" font-weight="700">3-жақ</text>

      <rect x="220" y="210" width="135" height="90" rx="14" fill="#F6F5F3" stroke="#DADADA" stroke-width="1.5"/>
      <circle cx="250" cy="232" r="10" fill="#111111"/>
      <circle cx="325" cy="232" r="10" fill="#111111"/>
      <circle cx="250" cy="278" r="10" fill="#111111"/>
      <circle cx="325" cy="278" r="10" fill="#111111"/>
      <text x="287.5" y="327" class="small" text-anchor="middle" font-weight="700">4-жақ</text>

      <rect x="412" y="210" width="135" height="90" rx="14" fill="#F6F5F3" stroke="#DADADA" stroke-width="1.5"/>
      <circle cx="442" cy="232" r="10" fill="#111111"/>
      <circle cx="517" cy="232" r="10" fill="#111111"/>
      <circle cx="479.5" cy="255" r="10" fill="#111111"/>
      <circle cx="442" cy="278" r="10" fill="#111111"/>
      <circle cx="517" cy="278" r="10" fill="#111111"/>
      <text x="479.5" y="327" class="small" text-anchor="middle" font-weight="700">5-жақ</text>

      <rect x="604" y="210" width="135" height="90" rx="14" fill="#F6F5F3" stroke="#DADADA" stroke-width="1.5"/>
      <circle cx="634" cy="232" r="10" fill="#111111"/>
      <circle cx="709" cy="232" r="10" fill="#111111"/>
      <circle cx="634" cy="255" r="10" fill="#111111"/>
      <circle cx="709" cy="255" r="10" fill="#111111"/>
      <circle cx="634" cy="278" r="10" fill="#111111"/>
      <circle cx="709" cy="278" r="10" fill="#111111"/>
      <text x="671.5" y="327" class="small" text-anchor="middle" font-weight="700">6-жақ</text>
    </g>

    <rect class="box-red" x="330" y="352" width="300" height="70"/>
    <text x="480" y="382" text-anchor="middle" font-size="17" font-weight="800" fill="#C30B0A">3.5 болмайды</text>
    <text x="480" y="405" text-anchor="middle" class="small" fill="#C30B0A">сүйекте «үш жарым» деген жақ жоқ</text>

    <text x="480" y="445" class="small" text-anchor="middle">Барлық нұсқаны санап шығуға болады: 6 нәтижелі жабық тізім, <tspan fill="#3576C0" font-weight="700">дискретті мәндер</tspan></text>
  </g>
</svg>
</div>

**Дискретті** шама осылай құрылған: оның барлық мүмкін мәндерін тізіп жазып, санап шығуға болады, тізім өте ұзын болса да. Сүйектің жақтары, «спам / спам емес», 0–9 цифрлары, сөздік токендері дискретті.

Мәндерді тізуге болатындықтан, үлестірім жай кестемен беріледі: әр `k` мәнінің өз ықтималдығы `P(Y = k)` бар. Әділ сүйекте алты ықтималдықтың бәрі бірдей және 1/6-ге тең. Мұндай кестеге қойылатын талап екеу ғана:

$$0 \le P(Y = k) \le 1, \qquad \sum_{k} P(Y = k) = 1$$

Бұл ықтималдықтардың іс жүзінде нені білдіретіні сүйекті көп рет тастағанда көрінеді. Төмендегі көк бағандар ықтималдықтарды, қызыл сызықтар әр жақ түскен тастаулардың үлесін көрсетеді.

<div class="ai-live" id="vmDice">
  <div class="stage-figure">
<svg id="vmDiceSvg" viewBox="0 0 900 345" role="img" aria-label="Сүйек жақтарының ықтималдықтары бағандар түрінде және тастаулар сериясынан кейінгі үлестер: тастау көбейген сайын үлестер ықтималдықтарға жақындайды">
  <g data-di="axes"></g>
  <g data-di="bars"></g>
  <g data-di="side"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-live-btns" role="group" aria-label="Қай сүйек">
      <button type="button" data-die="unfair" aria-pressed="true">Әділ емес</button>
      <button type="button" data-die="fair" aria-pressed="false">Әділ</button>
    </div>
    <div class="ai-live-btns">
      <button type="button" data-di-act="1">1 рет тастау</button>
      <button type="button" data-di-act="10">10 рет тастау</button>
      <button type="button" data-di-act="600">600 тастауға дейін</button>
      <button type="button" data-di-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Дискретті шама · ықтималдық пен жиілік</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmDice');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var PROB = { fair: [1 / 6, 1 / 6, 1 / 6, 1 / 6, 1 / 6, 1 / 6], unfair: [0.05, 0.05, 0.10, 0.10, 0.20, 0.50] };
  // первые 600 бросков нечестного кубика те же, что в видео (numpy, seed 7)
  var VIDEO = '666456166554456666664361165666541364516346666626665625536566666354526465663666633663666554165656151366566566566636166356166664353566546566666656562566466666554246636566565663256663666661114436163615666663616662553665663663666266665666316466545635366556445526642633326456635656266665266346663366666665636665551665665665366366632633656364625155652666454316336536464666566333664646561562456666666653636656362666466665566564662616556662666156626436356666566665656556656566561566666653445655566654656265535665655645662665264656456646454256633565666665455356333461335153463655636661666466351666666666561665';
  var MAX = 600;
  var P = { l: 60, r: 540, t: 40, b: 270, top: 0.6 };
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function sy(v) { return P.b - v / P.top * (P.b - P.t); }
  function bx(i) { return P.l + 20 + i * 80; }

  var axes = svg.querySelector('[data-di="axes"]');
  [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6].forEach(function (v) {
    el('line', { x1: P.l, y1: sy(v), x2: P.r, y2: sy(v), stroke: v ? '#ECECEC' : '#8E8A82', 'stroke-width': v ? 1 : 1.2 }, axes);
    el('text', { x: P.l - 8, y: sy(v) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, v.toFixed(1));
  });
  el('text', { x: P.l, y: 22, 'font-size': 13, fill: '#5E5850', 'font-family': F }, axes, 'ықтималдық (көк) және тастаулар үлесі (қызыл)');
  for (var i = 0; i < 6; i++) {
    el('text', { x: bx(i) + 30, y: P.b + 24, 'font-size': 18, 'font-weight': 800, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, axes, i + 1);
  }
  el('text', { x: (P.l + P.r) / 2, y: P.b + 64, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, axes, 'жақ және оның ықтималдығы');

  var gb = svg.querySelector('[data-di="bars"]');
  var bars = [], pLab = [], fLine = [], fLab = [];
  for (var k = 0; k < 6; k++) {
    bars.push(el('rect', { x: bx(k), width: 60, fill: '#B9D0EA', stroke: '#3576C0', 'stroke-width': 1.4 }, gb));
    pLab.push(el('text', { x: bx(k) + 30, 'font-size': 13, 'font-weight': 700, fill: '#3576C0', 'text-anchor': 'middle', 'font-family': F }, gb, ''));
    fLine.push(el('line', { x1: bx(k) - 6, x2: bx(k) + 66, stroke: '#C30B0A', 'stroke-width': 3.5 }, gb));
    fLab.push(el('text', { x: bx(k) + 30, 'font-size': 13, 'font-weight': 700, fill: '#C30B0A', 'text-anchor': 'middle', 'font-family': F }, gb, ''));
  }

  var side = svg.querySelector('[data-di="side"]');
  el('text', { x: 590, y: 52, 'font-size': 14, fill: '#5E5850', 'font-family': F }, side, 'тастау');
  var nText = el('text', { x: 590, y: 96, 'font-size': 40, 'font-weight': 800, fill: '#111111', 'font-family': F }, side, '0');
  el('text', { x: 590, y: 130, 'font-size': 14, fill: '#5E5850', 'font-family': F }, side, 'соңғы тастаулар');
  var last = [];
  for (var j = 0; j < 10; j++) {
    var g = el('g', {}, side);
    var r = el('rect', { x: 590 + j * 29, y: 140, width: 25, height: 25, rx: 5, fill: '#ffffff', stroke: '#5E5850', 'stroke-width': 1.2 }, g);
    var t = el('text', { x: 590 + j * 29 + 12.5, y: 158, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, g, '');
    last.push({ g: g, t: t });
  }
  var row6 = el('text', { x: 590, y: 210, 'font-size': 15, 'font-family': F }, side, '');
  var row1 = el('text', { x: 590, y: 238, 'font-size': 15, 'font-family': F }, side, '');
  el('text', { x: 590, y: 280, 'font-size': 14, fill: '#3576C0', 'font-weight': 700, 'font-family': F }, side, 'ықтималдықтар қосындысы = 1');
  el('text', { x: 590, y: 302, 'font-size': 14, fill: '#C30B0A', 'font-weight': 700, 'font-family': F }, side, 'үлестер қосындысы = 1');

  var dieBtns = Array.prototype.slice.call(root.querySelectorAll('[data-die]'));
  var actBtns = Array.prototype.slice.call(root.querySelectorAll('[data-di-act]'));
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');

  var die = 'unfair', seq, rolls, counts, timer = null, useVideo = true;
  function sample() {
    var u = Math.random(), p = PROB[die], acc = 0;
    for (var k = 0; k < 6; k++) { acc += p[k]; if (u < acc) return k + 1; }
    return 6;
  }
  function reset() {
    rolls = []; counts = [0, 0, 0, 0, 0, 0];
    seq = die === 'unfair' && useVideo ? VIDEO.split('').map(Number) : null;
  }
  function roll() {
    if (rolls.length >= MAX) return;
    var v = seq ? seq[rolls.length] : sample();
    rolls.push(v); counts[v - 1] += 1;
  }
  function fr(k) { return rolls.length ? counts[k] / rolls.length : 0; }

  function note() {
    var n = rolls.length, p = PROB[die];
    var name = die === 'fair' ? 'Әділ сүйек' : 'Әділ емес сүйек';
    if (n === 0) {
      return [name + ': әзірге тастау жоқ',
        die === 'fair'
          ? 'Әділ сүйекте әр жақтың ықтималдығы 1/6 ≈ 0.17. Тастап, қызыл сызықтарды бақылаңыз.'
          : 'Алтылық 0.50, бірлік 0.05 ықтималдықпен түседі. Тастап, қызыл сызықтарды бақылаңыз.'];
    }
    var maxGap = 0;
    for (var k = 0; k < 6; k++) maxGap = Math.max(maxGap, Math.abs(fr(k) - p[k]));
    if (n < 60) {
      return ['Сүйек: ' + n + ' тастаудан кейін үлестер секіріп тұр',
        'Тастау аз кезде бір артық алтылық үлесті айтарлықтай жылжытады. Қазір үлестердің ықтималдықтардан ең үлкен айырмасы ' + maxGap.toFixed(2) + '.'];
    }
    return ['Сүйек: ' + n + ' тастаудан кейін үлестер ықтималдыққа жақын',
      'Алтылық тастаулардың ' + (fr(5) * 100).toFixed(1) + ' %-ында түсті, ықтималдығы ' + (p[5] * 100).toFixed(0) + ' %; бірліктің үлесі ' +
      (fr(0) * 100).toFixed(1) + ' %, ықтималдығы ' + (p[0] * 100).toFixed(0) + ' %. Үлес пен ықтималдықтың ең үлкен айырмасы қазір ' + maxGap.toFixed(3) +
      '. Тастауды көп рет қайталағанда нәтиженің жиілігі жақындайтын үлес ықтималдық деп аталады.'];
  }

  function render() {
    var p = PROB[die], n = rolls.length;
    for (var k = 0; k < 6; k++) {
      bars[k].setAttribute('y', sy(p[k])); bars[k].setAttribute('height', P.b - sy(p[k]));
      var f = fr(k), on = n > 0;
      var fy = sy(Math.min(f, P.top));   // доля выше 0.6 (1.00 после первого броска) прижата к верху графика
      fLine[k].setAttribute('y1', fy); fLine[k].setAttribute('y2', fy);
      fLine[k].setAttribute('visibility', on ? 'visible' : 'hidden');
      fLab[k].setAttribute('visibility', on ? 'visible' : 'hidden');
      fLab[k].setAttribute('y', f > P.top ? fy + 14 : fy - 8);
      pLab[k].setAttribute('y', P.b + 42);
      pLab[k].textContent = p[k].toFixed(2);
      fLab[k].textContent = f.toFixed(2);
    }
    nText.textContent = n;
    last.forEach(function (c, j) {
      var v = rolls[n - 10 + j];
      c.g.setAttribute('visibility', v ? 'visible' : 'hidden');
      c.t.textContent = v || '';
    });
    row6.textContent = '6: үлесі ' + fr(5).toFixed(3) + ' · ықтималдығы ' + p[5].toFixed(2);
    row1.textContent = '1: үлесі ' + fr(0).toFixed(3) + ' · ықтималдығы ' + p[0].toFixed(2);
    dieBtns.forEach(function (b) { b.setAttribute('aria-pressed', b.dataset.die === die ? 'true' : 'false'); });
    actBtns.forEach(function (b) { if (b.dataset.diAct !== 'reset') b.disabled = n >= MAX; });
    var t = note();
    titleEl.textContent = t[0];
    textEl.textContent = t[1];
  }

  function stop() { if (timer) { cancelAnimationFrame(timer); timer = null; } }
  function runTo(target) {
    stop();
    function frame() {
      var k = Math.max(1, Math.floor(rolls.length / 30));
      for (var i = 0; i < k && rolls.length < target; i++) roll();
      render();
      timer = rolls.length < target ? requestAnimationFrame(frame) : null;
    }
    timer = requestAnimationFrame(frame);
  }
  actBtns.forEach(function (b) {
    b.addEventListener('click', function () {
      var a = b.dataset.diAct;
      if (a === 'reset') { stop(); useVideo = false; reset(); render(); return; }
      if (a === '600') { runTo(MAX); return; }
      stop();
      for (var i = 0; i < +a; i++) roll();
      render();
    });
  });
  dieBtns.forEach(function (b) {
    b.addEventListener('click', function () { stop(); die = b.dataset.die; reset(); render(); });
  });
  reset();
  render();
})();
</script>

Дискретті шығысы бар модель дәл сондай кесте шығарады: әр нұсқаға бір-бірден келетін K саннан тұратын вектор. Желінің соңғы қабаты өздігінен кез келген K сан, `z₁, …, z_K`, шығарады, ал оларды нағыз ықтималдықтарға айналдыру үшін **softmax** қолданылады:

$$P(Y = k \mid x) = \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}}$$

Экспонента барлық санды оң етеді, ал қосындыға бөлу олардың қосындысын бірге теңестіреді.

Ойын сүйегінен тілдік модельдегі келесі токенді болжауға дейін қадамдап қарайық. LLM сөздік бойынша үлестірімді қалай құратыны және одан токенді қалай таңдайтыны [LLM туралы мақалада](article.html?slug=language-models-intro) толық талданған.

<div class="stage" id="stageDiscreteOut" tabindex="0">
  <div class="stage-figure">
<svg id="mlDiscreteOut" viewBox="0 0 960 590" role="img" aria-label="Дискретті шығыс: әр нұсқаның ықтималдығы">
  <style>
    #mlDiscreteOut { font-family: Helvetica, Arial, sans-serif; }
    #mlDiscreteOut .text { font-size: 16px; fill: #111111; }
    #mlDiscreteOut .small { font-size: 13px; fill: #5E5850; }
    #mlDiscreteOut .lbl { font-size: 15px; fill: #111111; }
    #mlDiscreteOut .val { font-size: 13px; font-weight: 700; fill: #111111; }
    #mlDiscreteOut .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    #mlDiscreteOut .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    #mlDiscreteOut .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    #mlDiscreteOut .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    #mlDiscreteOut .box-gray   { fill: #F6F5F3; stroke: #5E5850; stroke-width: 1.3; rx: 14; }
    #mlDiscreteOut .box-dark   { fill: #1b1d26; rx: 14; }
  </style>
  <defs>
    <marker id="doArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
    <marker id="doArrowY" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto-start-reverse">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#C29E08"/>
    </marker>
  </defs>

  <g data-key="d1" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Сүйек тастау: Y шамасы алты мәннің бірін қабылдайды</text>
    <line x1="170" y1="400" x2="790" y2="400" stroke="#5E5850" stroke-width="2"/>
    <text x="150" y="300" class="small" text-anchor="end">P(Y = k)</text>
    <rect x="198" y="200" width="64" height="200" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="230" y="190" class="val" text-anchor="middle">1/6 ≈ 0.167</text>
    <rect x="208" y="414" width="44" height="44" rx="7.9" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="230" cy="436" r="4" fill="#111111"/>
    <rect x="298" y="200" width="64" height="200" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="330" y="190" class="val" text-anchor="middle">1/6 ≈ 0.167</text>
    <rect x="308" y="414" width="44" height="44" rx="7.9" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="340.1" cy="425.9" r="4" fill="#111111"/><circle cx="319.9" cy="446.1" r="4" fill="#111111"/>
    <rect x="398" y="200" width="64" height="200" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="430" y="190" class="val" text-anchor="middle">1/6 ≈ 0.167</text>
    <rect x="408" y="414" width="44" height="44" rx="7.9" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="440.1" cy="425.9" r="4" fill="#111111"/><circle cx="430" cy="436" r="4" fill="#111111"/><circle cx="419.9" cy="446.1" r="4" fill="#111111"/>
    <rect x="498" y="200" width="64" height="200" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="530" y="190" class="val" text-anchor="middle">1/6 ≈ 0.167</text>
    <rect x="508" y="414" width="44" height="44" rx="7.9" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="519.9" cy="425.9" r="4" fill="#111111"/><circle cx="540.1" cy="425.9" r="4" fill="#111111"/><circle cx="519.9" cy="446.1" r="4" fill="#111111"/><circle cx="540.1" cy="446.1" r="4" fill="#111111"/>
    <rect x="598" y="200" width="64" height="200" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="630" y="190" class="val" text-anchor="middle">1/6 ≈ 0.167</text>
    <rect x="608" y="414" width="44" height="44" rx="7.9" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="619.9" cy="425.9" r="4" fill="#111111"/><circle cx="640.1" cy="425.9" r="4" fill="#111111"/><circle cx="630" cy="436" r="4" fill="#111111"/><circle cx="619.9" cy="446.1" r="4" fill="#111111"/><circle cx="640.1" cy="446.1" r="4" fill="#111111"/>
    <rect x="698" y="200" width="64" height="200" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="730" y="190" class="val" text-anchor="middle">1/6 ≈ 0.167</text>
    <rect x="708" y="414" width="44" height="44" rx="7.9" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="719.9" cy="425.9" r="4" fill="#111111"/><circle cx="740.1" cy="425.9" r="4" fill="#111111"/><circle cx="719.9" cy="436" r="4" fill="#111111"/><circle cx="740.1" cy="436" r="4" fill="#111111"/><circle cx="719.9" cy="446.1" r="4" fill="#111111"/><circle cx="740.1" cy="446.1" r="4" fill="#111111"/>
    <line x1="480" y1="400" x2="480" y2="300" stroke="#C30B0A" stroke-width="2" stroke-dasharray="5 4"/>
    <text x="480" y="288" text-anchor="middle" font-size="15" font-weight="800" fill="#C30B0A">3.5?</text>
    <text x="480" y="492" class="small" text-anchor="middle" fill="#C30B0A">3.5 түсуі мүмкін емес: ықтималдық тек 1, 2, …, 6 мәндерінде бар</text>
    <text x="480" y="535" class="text" text-anchor="middle" font-weight="700">Бағандар қосындысы: 6 × 1/6 = 1</text>
    <text x="480" y="562" class="small" text-anchor="middle">Дискретті шаманың үлестірімі: мәндер тізімі және әрқайсысының ықтималдығы</text>
  </g>

  <g data-key="d2" data-only="1">
    <text x="260" y="80" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">әділ сүйек</text>
    <text x="260" y="104" class="small" text-anchor="middle">барлық нәтиже тең ықтимал</text>
    <line x1="75" y1="420" x2="445" y2="420" stroke="#5E5850" stroke-width="2"/>
    <rect x="90" y="336.7" width="40" height="83.3" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="110" y="328.7" class="val" text-anchor="middle">0.17</text>
    <rect x="94" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="110" cy="448" r="2.9" fill="#111111"/>
    <rect x="150" y="336.7" width="40" height="83.3" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="170" y="328.7" class="val" text-anchor="middle">0.17</text>
    <rect x="154" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="177.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="162.6" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="210" y="336.7" width="40" height="83.3" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="230" y="328.7" class="val" text-anchor="middle">0.17</text>
    <rect x="214" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="237.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="230" cy="448" r="2.9" fill="#111111"/><circle cx="222.6" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="270" y="336.7" width="40" height="83.3" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="290" y="328.7" class="val" text-anchor="middle">0.17</text>
    <rect x="274" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="282.6" cy="440.6" r="2.9" fill="#111111"/><circle cx="297.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="282.6" cy="455.4" r="2.9" fill="#111111"/><circle cx="297.4" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="330" y="336.7" width="40" height="83.3" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="350" y="328.7" class="val" text-anchor="middle">0.17</text>
    <rect x="334" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="342.6" cy="440.6" r="2.9" fill="#111111"/><circle cx="357.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="350" cy="448" r="2.9" fill="#111111"/><circle cx="342.6" cy="455.4" r="2.9" fill="#111111"/><circle cx="357.4" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="390" y="336.7" width="40" height="83.3" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="410" y="328.7" class="val" text-anchor="middle">0.17</text>
    <rect x="394" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="402.6" cy="440.6" r="2.9" fill="#111111"/><circle cx="417.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="402.6" cy="448" r="2.9" fill="#111111"/><circle cx="417.4" cy="448" r="2.9" fill="#111111"/><circle cx="402.6" cy="455.4" r="2.9" fill="#111111"/><circle cx="417.4" cy="455.4" r="2.9" fill="#111111"/>
    <text x="260" y="494" class="lbl" text-anchor="middle" font-weight="700" fill="#73B222">қосынды = 1</text>
    <text x="710" y="80" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">әділ емес сүйек</text>
    <text x="710" y="104" class="small" text-anchor="middle">алтылық жиірек түседі</text>
    <line x1="525" y1="420" x2="895" y2="420" stroke="#5E5850" stroke-width="2"/>
    <rect x="540" y="395" width="40" height="25" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="560" y="387" class="val" text-anchor="middle">0.05</text>
    <rect x="544" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="560" cy="448" r="2.9" fill="#111111"/>
    <rect x="600" y="395" width="40" height="25" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="620" y="387" class="val" text-anchor="middle">0.05</text>
    <rect x="604" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="627.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="612.6" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="660" y="370" width="40" height="50" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="680" y="362" class="val" text-anchor="middle">0.10</text>
    <rect x="664" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="687.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="680" cy="448" r="2.9" fill="#111111"/><circle cx="672.6" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="720" y="370" width="40" height="50" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="740" y="362" class="val" text-anchor="middle">0.10</text>
    <rect x="724" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="732.6" cy="440.6" r="2.9" fill="#111111"/><circle cx="747.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="732.6" cy="455.4" r="2.9" fill="#111111"/><circle cx="747.4" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="780" y="320" width="40" height="100" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="800" y="312" class="val" text-anchor="middle">0.20</text>
    <rect x="784" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="792.6" cy="440.6" r="2.9" fill="#111111"/><circle cx="807.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="800" cy="448" r="2.9" fill="#111111"/><circle cx="792.6" cy="455.4" r="2.9" fill="#111111"/><circle cx="807.4" cy="455.4" r="2.9" fill="#111111"/>
    <rect x="840" y="170" width="40" height="250" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="860" y="162" class="val" text-anchor="middle">0.50</text>
    <rect x="844" y="432" width="32" height="32" rx="5.8" fill="#F6F5F3" stroke="#5E5850" stroke-width="1.3"/><circle cx="852.6" cy="440.6" r="2.9" fill="#111111"/><circle cx="867.4" cy="440.6" r="2.9" fill="#111111"/><circle cx="852.6" cy="448" r="2.9" fill="#111111"/><circle cx="867.4" cy="448" r="2.9" fill="#111111"/><circle cx="852.6" cy="455.4" r="2.9" fill="#111111"/><circle cx="867.4" cy="455.4" r="2.9" fill="#111111"/>
    <text x="710" y="494" class="lbl" text-anchor="middle" font-weight="700" fill="#73B222">қосынды = 1</text>
    <line x1="480" y1="130" x2="480" y2="480" stroke="#DADADA" stroke-width="1.5" stroke-dasharray="4 4"/>
    <text x="480" y="540" class="text" text-anchor="middle" font-weight="700">Пішіні кез келген болады, ережесі бір: әр ықтималдық 0-ден 1-ге дейін, қосынды = 1</text>
    <text x="480" y="566" class="small" text-anchor="middle">Модель әр кіріске өзінің «әділ емес сүйегін» p(y | x) шығаратын машина сияқты</text>
  </g>

  <g data-key="d3" data-only="1">
    <text x="480" y="70" class="lbl" text-anchor="middle" font-weight="700">Бинарлық классификация: тиындағыдай екі нәтиже</text>
    <rect class="box-blue" x="40" y="200" width="260" height="130"/>
    <text x="60" y="230" class="small">кіріс: хат мәтіні</text>
    <text x="60" y="264" class="lbl">«Сіз iPhone ұтып алдыңыз!</text>
    <text x="60" y="290" class="lbl">Сілтемеге өтіңіз…»</text>
    <line x1="306" y1="265" x2="352" y2="265" stroke="#5E5850" stroke-width="2.5" marker-end="url(#doArrow)"/>
    <rect class="box-dark" x="360" y="220" width="140" height="90"/>
    <text x="430" y="271" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">модель</text>
    <line x1="506" y1="265" x2="552" y2="265" stroke="#5E5850" stroke-width="2.5" marker-end="url(#doArrow)"/>
    <text x="570" y="245" class="lbl" font-weight="700" fill="#73B222">спам</text>
    <rect x="660" y="222" width="230" height="34" fill="#73B222" fill-opacity="0.22" stroke="#73B222" stroke-width="1.5"/>
    <text x="898" y="245" class="val">0.92</text>
    <text x="570" y="305" class="lbl" font-weight="700" fill="#3576C0">спам емес</text>
    <rect x="660" y="282" width="20" height="34" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="688" y="305" class="val">0.08</text>
    <text x="480" y="420" class="text" text-anchor="middle" font-weight="700">P(спам) + P(спам емес) = 0.92 + 0.08 = 1</text>
    <text x="480" y="450" class="small" text-anchor="middle">Сондықтан модельге бір сан жеткілікті: P(спам емес) = 1 − P(спам)</text>
    <text x="480" y="490" class="small" text-anchor="middle">Сандар шартты</text>
  </g>

  <g data-key="d4" data-only="1">
    <text x="480" y="70" class="lbl" text-anchor="middle" font-weight="700">Көп класты классификация: суретте қай цифр? Он нәтиже</text>
    <rect x="60" y="190" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="190" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="190" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="190" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="190" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="190" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="190" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="60" y="212" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="212" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="212" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="212" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="212" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="212" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="212" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="60" y="234" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="234" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="234" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="234" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="234" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="234" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="234" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="60" y="256" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="256" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="256" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="256" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="256" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="256" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="256" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="60" y="278" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="278" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="278" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="278" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="278" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="278" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="278" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="60" y="300" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="300" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="300" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="300" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="300" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="300" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="300" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="60" y="322" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="82" y="322" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="104" y="322" width="22" height="22" fill="#3576C0" stroke="#DADADA" stroke-width="1"/>
    <rect x="126" y="322" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="148" y="322" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="170" y="322" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <rect x="192" y="322" width="22" height="22" fill="#ffffff" stroke="#DADADA" stroke-width="1"/>
    <text x="137" y="372" class="small" text-anchor="middle">пиксельді сурет</text>
    <line x1="222" y1="267" x2="272" y2="267" stroke="#5E5850" stroke-width="2.5" marker-end="url(#doArrow)"/>
    <rect class="box-dark" x="280" y="222" width="120" height="90"/>
    <text x="340" y="273" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">модель</text>
    <line x1="406" y1="267" x2="450" y2="267" stroke="#5E5850" stroke-width="2.5" marker-end="url(#doArrow)"/>
    <line x1="465" y1="420" x2="912" y2="420" stroke="#5E5850" stroke-width="2"/>
    <rect x="475" y="418.5" width="30" height="1.5" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="490" y="410.5" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">≈0</text>
    <text x="490" y="444" class="lbl" text-anchor="middle">0</text>
    <rect x="519" y="404.4" width="30" height="15.6" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="534" y="396.4" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">0.06</text>
    <text x="534" y="444" class="lbl" text-anchor="middle">1</text>
    <rect x="563" y="414.8" width="30" height="5.2" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="578" y="406.8" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">0.02</text>
    <text x="578" y="444" class="lbl" text-anchor="middle">2</text>
    <rect x="607" y="417.4" width="30" height="2.6" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="622" y="409.4" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">0.01</text>
    <text x="622" y="444" class="lbl" text-anchor="middle">3</text>
    <rect x="651" y="418.5" width="30" height="1.5" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="666" y="410.5" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">≈0</text>
    <text x="666" y="444" class="lbl" text-anchor="middle">4</text>
    <rect x="695" y="418.5" width="30" height="1.5" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="710" y="410.5" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">≈0</text>
    <text x="710" y="444" class="lbl" text-anchor="middle">5</text>
    <rect x="739" y="418.5" width="30" height="1.5" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="754" y="410.5" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">≈0</text>
    <text x="754" y="444" class="lbl" text-anchor="middle">6</text>
    <rect x="783" y="196.4" width="30" height="223.6" fill="#73B222" fill-opacity="0.22" stroke="#73B222" stroke-width="1.5"/>
    <text x="798" y="188.4" font-size="12" font-weight="700" fill="#73B222" text-anchor="middle">0.86</text>
    <text x="798" y="444" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">7</text>
    <rect x="827" y="417.4" width="30" height="2.6" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="842" y="409.4" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">0.01</text>
    <text x="842" y="444" class="lbl" text-anchor="middle">8</text>
    <rect x="871" y="409.6" width="30" height="10.4" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="886" y="401.6" font-size="12" font-weight="700" fill="#111111" text-anchor="middle">0.04</text>
    <text x="886" y="444" class="lbl" text-anchor="middle">9</text>
    <text x="480" y="500" class="text" text-anchor="middle" font-weight="700">10 ықтималдықтан тұратын вектор, қосынды = 1</text>
    <text x="480" y="528" class="small" text-anchor="middle">Жазылуы ұқсас 1 мен 9 да елеулі мүмкіндік алады. Сандар шартты</text>
  </g>

  <g data-key="d5" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Келесі токен: сөздіктің әр сөзінде ықтималдық бар (~50 000 токен)</text>
    <rect class="box-blue" x="40" y="250" width="220" height="70"/>
    <text x="150" y="291" class="text" text-anchor="middle">«Мысық кілемде …»</text>
    <line x1="266" y1="285" x2="304" y2="285" stroke="#5E5850" stroke-width="2.5" marker-end="url(#doArrow)"/>
    <rect class="box-dark" x="312" y="240" width="120" height="90"/>
    <text x="372" y="291" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">LLM</text>
    <line x1="438" y1="285" x2="480" y2="285" stroke="#5E5850" stroke-width="2.5" marker-end="url(#doArrow)"/>
    <text x="500" y="123" class="lbl" font-weight="700" fill="#73B222">отыр</text>
    <rect x="600" y="104" width="252" height="26" fill="#73B222" fill-opacity="0.22" stroke="#73B222" stroke-width="1.5"/>
    <text x="860" y="123" class="val">0.28</text>
    <text x="500" y="163" class="lbl">жатыр</text>
    <rect x="600" y="144" width="189" height="26" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="797" y="163" class="val">0.21</text>
    <text x="500" y="203" class="lbl">ұйықтады</text>
    <rect x="600" y="184" width="126" height="26" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="734" y="203" class="val">0.14</text>
    <text x="500" y="243" class="lbl">ойнады</text>
    <rect x="600" y="224" width="81" height="26" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="689" y="243" class="val">0.09</text>
    <text x="500" y="283" class="lbl">тұр</text>
    <rect x="600" y="264" width="63" height="26" fill="#3576C0" fill-opacity="0.22" stroke="#3576C0" stroke-width="1.5"/>
    <text x="671" y="283" class="val">0.07</text>
    <text x="540" y="320" class="text" text-anchor="middle">⋮</text>
    <text x="500" y="358" class="lbl">банан</text>
    <rect x="600" y="340" width="1.5" height="26" fill="#3576C0"/>
    <text x="610" y="358" class="val">0.00002</text>
    <text x="540" y="392" class="text" text-anchor="middle">⋮</text>
    <text x="500" y="433" class="lbl">қалғандары</text>
    <rect x="600" y="414" width="189" height="26" fill="#5E5850" fill-opacity="0.18" stroke="#5E5850" stroke-width="1.5"/>
    <text x="797" y="433" class="val">0.21</text>
    <text x="600" y="462" class="small">≈ 49 995 токен бірге, ішінде «банан» да бар</text>
    <text x="480" y="525" class="text" text-anchor="middle" font-weight="700">LLM шығысы: ұзындығы сөздіктей вектор, қосынды = 1</text>
    <text x="480" y="553" class="small" text-anchor="middle">Қисынсыз жалғасы да болмашы, бірақ нөл емес ықтималдық алады. Сандар шартты</text>
  </g>

  <g data-key="d6" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Дискретті шығыс = ұзындығы K ықтималдықтар векторы</text>
    <rect class="box-blue" x="60" y="100" width="260" height="170"/>
    <text x="190" y="134" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">K = 2</text>
    <text x="190" y="158" class="small" text-anchor="middle">спам / спам емес</text>
    <rect x="105" y="180" width="70" height="70" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="205" y="243.9" width="70" height="6.1" fill="#3576C0" fill-opacity="0.35"/>
    <line x1="84" y1="250" x2="296" y2="250" stroke="#5E5850" stroke-width="1.3"/>
    <rect class="box-blue" x="350" y="100" width="260" height="170"/>
    <text x="480" y="134" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">K = 10</text>
    <text x="480" y="158" class="small" text-anchor="middle">0–9 цифры</text>
    <rect x="383" y="249" width="14" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="403" y="245.1" width="14" height="4.9" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="423" y="248.4" width="14" height="1.6" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="443" y="249" width="14" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="463" y="249" width="14" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="483" y="249" width="14" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="503" y="249" width="14" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="523" y="180" width="14" height="70" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="543" y="249" width="14" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="563" y="246.7" width="14" height="3.3" fill="#3576C0" fill-opacity="0.35"/>
    <line x1="374" y1="250" x2="586" y2="250" stroke="#5E5850" stroke-width="1.3"/>
    <rect class="box-blue" x="640" y="100" width="260" height="170"/>
    <text x="770" y="134" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">K ≈ 50 000</text>
    <text x="770" y="158" class="small" text-anchor="middle">келесі токен</text>
    <rect x="670.8" y="180" width="3.5" height="70" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="675.8" y="199.6" width="3.5" height="50.4" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="680.8" y="213.7" width="3.5" height="36.3" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="685.8" y="223.9" width="3.5" height="26.1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="690.8" y="231.2" width="3.5" height="18.8" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="695.8" y="236.5" width="3.5" height="13.5" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="700.8" y="240.2" width="3.5" height="9.8" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="705.8" y="243" width="3.5" height="7" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="710.8" y="244.9" width="3.5" height="5.1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="715.8" y="246.4" width="3.5" height="3.6" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="720.8" y="247.4" width="3.5" height="2.6" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="725.8" y="248.1" width="3.5" height="1.9" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="730.8" y="248.6" width="3.5" height="1.4" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="735.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="740.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="745.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="750.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="755.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="760.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="765.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="770.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="775.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="780.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="785.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="790.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="795.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="800.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="805.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="810.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="815.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="820.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="825.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="830.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="835.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="840.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="845.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="850.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="855.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="860.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <rect x="865.8" y="249" width="3.5" height="1" fill="#3576C0" fill-opacity="0.35"/>
    <line x1="664" y1="250" x2="876" y2="250" stroke="#5E5850" stroke-width="1.3"/>
    <rect class="box-green" x="60" y="310" width="400" height="120"/>
    <text x="80" y="344" class="text" font-weight="800" fill="#73B222">argmax: ең ықтималын аламыз</text>
    <text x="80" y="374" class="small" fill="#111111">цифрлар: 7, ықтималдығы 0.86 → жауап «7»</text>
    <text x="80" y="400" class="small" fill="#111111">спам: 0.92 → хат спамға кетеді</text>
    <rect class="box-yellow" x="500" y="310" width="400" height="120"/>
    <text x="520" y="344" class="text" font-weight="800" fill="#C29E08">іріктеу: жеребе тастаймыз</text>
    <text x="520" y="374" class="small" fill="#111111">LLM «отыр» сөзін 0.28, «жатыр» сөзін</text>
    <text x="520" y="400" class="small" fill="#111111">0.21 мүмкіндікпен алады, жауаптар әртүрлі</text>
    <text x="480" y="490" class="text" text-anchor="middle" font-weight="700">Алдымен үлестірім, содан кейін одан алынған жауап</text>
    <text x="480" y="518" class="small" text-anchor="middle">Кез келген K санды мұндай ықтималдықтарға softmax айналдырады</text>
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
    <div class="step-panel" data-on="d1" data-focus="d1">
      <div class="step-kicker">1-қадам · ойын сүйегі</div>
      <h4>Әр нәтиженің өз ықтималдығы бар</h4>
      <p>Сүйектің алты нәтижесі бар, әрқайсысының ықтималдығы 1/6. Бағандардың арасы бос: 3.5 мәні жоқ, ықтималдық тек аталған нәтижелерде бар. Бәрінің қосындысы 1: әйтеуір бір нәтиже міндетті түрде түседі.</p>
    </div>
    <div class="step-panel" data-on="d2" data-focus="d2">
      <div class="step-kicker">2-қадам · әділ емес сүйек</div>
      <h4>Үлестірімнің пішіні кез келген болады</h4>
      <p>Әділ емес сүйекте алтылық жағдайлардың жартысында, ал бірлік 5%-ында түседі. Пішіні басқа, ережесі сол: әр ықтималдық 0-ден 1-ге дейін, қосындысы 1-ге тең. Дискретті шығысы бар модель әр кіріске осындай өз сүйегін p(y | x) шығаратын машина сияқты жұмыс істейді.</p>
    </div>
    <div class="step-panel" data-on="d3" data-focus="d3">
      <div class="step-kicker">3-қадам · спам</div>
      <h4>Екі нәтиже: спам немесе спам емес</h4>
      <p>Ең қарапайым жағдай: бинарлық классификация. Модель хатты қарап, P(спам) = 0.92 шығарады, демек P(спам емес) = 0.08. Нәтиже екеу болғандықтан, бір сан жеткілікті: екіншісі оны әрқашан бірге дейін толықтырады.</p>
    </div>
    <div class="step-panel" data-on="d4" data-focus="d4">
      <div class="step-kicker">4-қадам · цифр</div>
      <h4>Он нәтиже: суретте қай цифр</h4>
      <p>Көп класты классификация: қолжазба цифрдың суреті 10 ықтималдықтан тұратын векторға айналады. Массаның бәрі дерлік жетіде (0.86), бірақ жазылуы ұқсас 1 мен 9 да елеулі мүмкіндік алады. Бұл пайдалы ақпарат: модельдің неге күмәнданатыны содан көрінеді.</p>
    </div>
    <div class="step-panel" data-on="d5" data-focus="d5">
      <div class="step-kicker">5-қадам · келесі токен</div>
      <h4>Тілдік модель: сөздіктің әр токенінде ықтималдық бар</h4>
      <p>LLM әр қадамда сол есепті шешеді, тек нұсқалар 10 емес, ондаған мың: бүкіл сөздік. «Мысық кілемде …» тіркесі бойынша ол «отыр» 0.28, «жатыр» 0.21 және т.с.с. шығарады. Тіпті «банан» да өзінің болмашы ықтималдығын алады: векторда әр токенге орын бар.</p>
    </div>
    <div class="step-panel" data-on="d6" data-focus="d6">
      <div class="step-kicker">6-қадам · қорытынды</div>
      <h4>Алдымен ықтималдықтар векторы, содан кейін жауап</h4>
      <p>Дискретті шығыста әрқашан қосындысы 1, ұзындығы K вектор тұрады: спам үшін K = 2, цифрлар үшін 10, токендер үшін ~50 000. Одан жауапты екі жолмен алады: argmax ең ықтимал нұсқаны алады, іріктеу (sampling) осы мүмкіндіктермен жеребе тастайды. LLM әртүрлі мәтінді осылай жазады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

Цифрға арналған softmax-ты өзіңіз бұрап көре аласыз. Жоғарыда желінің соңғы қабаты жетінің суреті үшін шығарған он логит тұр. Кез келген логитті тінтуірмен немесе саусақпен жоғары-төмен тартуға болады, төмендегі жолдар қайта есептеледі: алдымен экспонента, содан кейін қосындыға бөлу.

<div class="ai-live" id="vmSoftmax">
  <div class="stage-figure">
<svg id="vmSoftmaxSvg" viewBox="0 0 900 445" role="img" aria-label="0-ден 9-ға дейінгі цифрлардың он логиті, олардың экспоненталары және softmax-тан кейінгі ықтималдықтар; логиттерді тінтуірмен тартуға болады">
  <g data-sm="static"></g>
  <g data-sm="live"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-live-btns">
      <button type="button" data-sm-act="plus">Барлық логитке +1</button>
      <button type="button" data-sm-act="doubt">Модель күмәнданады</button>
      <button type="button" data-sm-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Softmax · логиттен ықтималдыққа</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmSoftmax');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  // логиты из статьи и видео: 4.2 у семёрки, 1.5 у единицы, 1.1 у девятки
  var Z0 = [-2.3, 1.5, 0.4, -0.3, -2.4, -2.5, -2.2, 4.2, -0.3, 1.1];
  var DOUBT = [-1.2, 1.9, 0.2, -0.3, -1.4, -1.5, -1.1, 2.1, -0.3, 1.7];
  var ZMIN = -4, ZMAX = 6.5, Y0 = 118, KZ = 11, PB = 398, KP = 130;
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function cx(i) { return 160 + i * 70; }
  function num(v, d) { return (v < 0 ? '−' : '') + Math.abs(v).toFixed(d); }
  function eFmt(v) { return v >= 1000 ? v.toFixed(0) : v >= 100 ? v.toFixed(1) : v.toFixed(2); }

  var st = svg.querySelector('[data-sm="static"]');
  el('text', { x: 20, y: 52, 'font-size': 15, 'font-weight': 700, fill: '#3576C0', 'font-family': F }, st, 'z, логит');
  el('text', { x: 20, y: 72, 'font-size': 12, fill: '#5E5850', 'font-family': F }, st, 'тартыңыз');
  el('line', { x1: 120, y1: Y0, x2: 870, y2: Y0, stroke: '#8E8A82', 'stroke-width': 1.2 }, st);
  el('text', { x: 116, y: Y0 + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, st, '0');
  el('text', { x: 20, y: 222, 'font-size': 15, 'font-weight': 700, fill: '#8A6D00', 'font-family': F }, st, 'eᶻ');
  el('text', { x: 20, y: 290, 'font-size': 15, 'font-weight': 700, fill: '#4E8A12', 'font-family': F }, st, 'p = eᶻ / Σ');
  el('line', { x1: 120, y1: PB, x2: 870, y2: PB, stroke: '#8E8A82', 'stroke-width': 1.2 }, st);
  el('text', { x: 20, y: PB + 24, 'font-size': 14, fill: '#5E5850', 'font-family': F }, st, 'цифр');
  for (var i = 0; i < 10; i++) {
    el('text', { x: cx(i), y: PB + 26, 'font-size': 20, 'font-weight': 800, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, st, i);
  }

  var live = svg.querySelector('[data-sm="live"]');
  var cols = [];
  for (var j = 0; j < 10; j++) {
    (function (j) {
      var zb = el('rect', { x: cx(j) - 22, width: 44, rx: 3, fill: '#B9D0EA', stroke: '#3576C0', 'stroke-width': 1.4 }, live);
      var zt = el('text', { x: cx(j), 'font-size': 13, 'font-weight': 700, fill: '#3576C0', 'text-anchor': 'middle', 'font-family': F }, live, '');
      var et = el('text', { x: cx(j), y: 222, 'font-size': 14, 'font-weight': 700, fill: '#8A6D00', 'text-anchor': 'middle', 'font-family': F }, live, '');
      var pb = el('rect', { x: cx(j) - 22, width: 44, rx: 3, fill: '#CFE6B5', stroke: '#73B222', 'stroke-width': 1.4 }, live);
      var pt = el('text', { x: cx(j), 'font-size': 13, 'font-weight': 700, fill: '#4E8A12', 'text-anchor': 'middle', 'font-family': F }, live, '');
      var hit = el('rect', { x: cx(j) - 32, y: Y0 - (ZMAX * KZ) - 8, width: 64, height: (ZMAX - ZMIN) * KZ + 16, fill: 'transparent', 'data-drag': '1' }, live);
      var drag = false;
      function setFrom(ev) {
        var p = svg.createSVGPoint(); p.x = ev.clientX; p.y = ev.clientY;
        var q = p.matrixTransform(svg.getScreenCTM().inverse());
        z[j] = Math.round(Math.max(ZMIN, Math.min(ZMAX, (Y0 - q.y) / KZ)) * 10) / 10;
        last = 'drag'; lastJ = j; render();
      }
      hit.addEventListener('pointerdown', function (ev) { drag = true; hit.setPointerCapture(ev.pointerId); setFrom(ev); });
      hit.addEventListener('pointermove', function (ev) { if (drag) setFrom(ev); });
      hit.addEventListener('pointerup', function () { drag = false; });
      hit.addEventListener('pointercancel', function () { drag = false; });
      cols.push({ zb: zb, zt: zt, et: et, pb: pb, pt: pt });
    })(j);
  }
  var sumText = el('text', { x: 20, y: 242, 'font-size': 13, 'font-weight': 700, fill: '#8A6D00', 'font-family': F }, live, '');
  var amax = el('text', { 'font-size': 12, 'font-weight': 800, fill: '#C30B0A', 'text-anchor': 'middle', 'font-family': F }, live, 'argmax');

  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');
  var plusBtn = root.querySelector('[data-sm-act="plus"]');
  var z = Z0.slice(), last = 'start', lastJ = 7;

  function soft() {
    var e = z.map(Math.exp), s = e.reduce(function (a, b) { return a + b; }, 0);
    return { e: e, s: s, p: e.map(function (v) { return v / s; }) };
  }

  function note(r) {
    var order = z.map(function (v, i) { return i; }).sort(function (a, b) { return r.p[b] - r.p[a]; });
    var a = order[0], b = order[1], c = order[2];
    var top = 'Цифр ' + a + ': ' + r.p[a].toFixed(2) + ', одан кейін ' + b + ': ' + r.p[b].toFixed(2) + ' және ' + c + ': ' + r.p[c].toFixed(2);
    if (last === 'start') {
      return ['Жеті 0.86 алады',
        'Жетінің логиті 4.2, бірдікі 1.5. Айырма бар болғаны 2.7, бірақ экспонентадан кейін 66.69 және 4.48 болады, 15 есеге жуық. ' +
        'Он eᶻ мәнінің қосындысы 77.53, соған бөлгеннен кейін жетінікі 0.86, бірдікі 0.06, тоғыздікі 0.04 болады. Кез келген логитті тартып көріңіз.'];
    }
    if (last === 'plus') {
      return ['Барлық логит 1-ге өсті, ықтималдықтар сол күйі',
        'Әр eᶻ мәні e ≈ 2.72 есе өсті, қосынды да 2.72 есе өсті, сондықтан бөлгенде көбейткіш қысқарды. ' +
        'Softmax тек логиттердің айырмаларына байланысты: бәріне бірдей санды қосу ештеңе өзгертпейді. ' + top + '.'];
    }
    if (last === 'doubt') {
      return ['Логиттер жақын, ықтималдықтар да жақын',
        'Жетінің логиті 2.1, бірдікі 1.9, тоғыздікі 1.7: айырмалар аз, экспонентадан кейін де аз болып қалады. ' +
        top + '. Мұндай шығыстан модельдің ұқсас цифрлардың бірін таңдай алмайтыны көрінеді. Argmax бәрібір жетіні атайды.'];
    }
    return ['z' + lastJ + ' = ' + num(z[lastJ], 1) + ', p' + lastJ + ' = ' + r.p[lastJ].toFixed(2),
      top + '. Ықтималдықтар қосындысы бұрынғыдай ' + r.p.reduce(function (s, v) { return s + v; }, 0).toFixed(2) +
      ': бір логитті көтерсеңіз, оның ықтималдығы қалғандарының есебінен өседі. Теріс логит кіші, бірақ оң eᶻ береді.'];
  }

  function render() {
    var r = soft(), best = 0;
    for (var i = 1; i < 10; i++) if (r.p[i] > r.p[best]) best = i;
    cols.forEach(function (c, i) {
      var y = Y0 - z[i] * KZ;
      c.zb.setAttribute('y', Math.min(y, Y0)); c.zb.setAttribute('height', Math.max(1, Math.abs(y - Y0)));
      c.zt.setAttribute('y', z[i] >= 0 ? y - 6 : y + 16);
      c.zt.textContent = num(z[i], 1);
      c.et.textContent = eFmt(r.e[i]);
      var ph = r.p[i] * KP;
      c.pb.setAttribute('y', PB - ph); c.pb.setAttribute('height', Math.max(0.5, ph));
      c.pb.setAttribute('fill', i === best ? '#73B222' : '#CFE6B5');
      c.pt.setAttribute('y', PB - ph - 6);
      c.pt.textContent = r.p[i].toFixed(2);
    });
    amax.setAttribute('x', cx(best)); amax.setAttribute('y', PB - r.p[best] * KP - 22);
    sumText.textContent = 'Σ = ' + eFmt(r.s);
    plusBtn.disabled = Math.max.apply(null, z) + 1 > ZMAX;
    var n = note(r);
    titleEl.textContent = n[0];
    textEl.textContent = n[1];
  }

  plusBtn.addEventListener('click', function () { z = z.map(function (v) { return Math.round((v + 1) * 10) / 10; }); last = 'plus'; render(); });
  root.querySelector('[data-sm-act="doubt"]').addEventListener('click', function () { z = DOUBT.slice(); last = 'doubt'; render(); });
  root.querySelector('[data-sm-act="reset"]').addEventListener('click', function () { z = Z0.slice(); last = 'start'; render(); });
  render();
})();
</script>

Ықтималдықтар векторынан бір жауап қалай алынатыны мүмкіндіктер жолағынан көрінеді. Оның ұзындығы 1, әр токен ұзындығы өз ықтималдығына тең бөлікті алады. Argmax әрқашан ең ұзын бөлікті алады. Іріктеу көрсеткішті жолақтың кездейсоқ нүктесіне түсіреді, сондықтан бөлік ұзын болған сайын көрсеткіш оған жиірек түседі.

<div class="ai-live" id="vmSample">
  <div class="stage-figure">
<svg id="vmSampleSvg" viewBox="0 0 900 290" role="img" aria-label="«Мысық кілемде» тіркесінен кейінгі келесі токеннің мүмкіндіктер жолағы: argmax әрқашан «отыр» сөзін таңдайды, іріктеу жеребе тастайды">
  <g data-sa="bar"></g>
  <g data-sa="live"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-live-btns" role="group" aria-label="Таңдау тәсілі">
      <button type="button" data-sa-mode="sample" aria-pressed="true">Іріктеу</button>
      <button type="button" data-sa-mode="argmax" aria-pressed="false">Argmax</button>
    </div>
    <div class="ai-live-btns">
      <button type="button" data-sa-act="1">1 рет жауап беру</button>
      <button type="button" data-sa-act="8">8 рет</button>
      <button type="button" data-sa-act="100">100 рет</button>
      <button type="button" data-sa-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Үлестірімнен жауап · argmax және жеребе</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmSample');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var TOK = [['отыр', 0.28], ['жатыр', 0.21], ['ұйықтады', 0.14], ['ойнады', 0.09], ['тұр', 0.07], ['қалғандары', 0.21]];
  var FILL = ['#73B222', '#97C65A', '#B5D78A', '#CFE6B5', '#E2F0D3', '#EEEDE8'];
  // первые восемь жребиев те же, что в видео
  var VIDEO = [0, 0, 5, 2, 0, 1, 1, 0];
  var L = 40, W = 820, BY = 78, BH = 50;
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  var starts = [], acc = 0;
  TOK.forEach(function (t) { starts.push(acc); acc += t[1]; });

  var gb = svg.querySelector('[data-sa="bar"]');
  var head = el('text', { x: L, y: 36, 'font-size': 18, 'font-family': F }, gb, '');
  el('tspan', { 'font-weight': 800, fill: '#3576C0' }, head, 'Мысық кілемде …');
  el('tspan', { fill: '#5E5850', 'font-size': 14 }, head, '   келесі токеннің мүмкіндіктері, жолақ ұзындығы = 1');
  var counts = TOK.map(function (t, i) {
    var x = L + starts[i] * W, w = t[1] * W;
    el('rect', { x: x, y: BY, width: w, height: BH, fill: FILL[i], stroke: '#ffffff', 'stroke-width': 2 }, gb);
    el('text', { x: x + w / 2, y: BY + 30, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, gb, t[0]);
    el('text', { x: x + w / 2, y: BY + BH + 20, 'font-size': 13, fill: '#4E8A12', 'font-weight': 700, 'text-anchor': 'middle', 'font-family': F }, gb, t[1].toFixed(2));
    return el('text', { x: x + w / 2, y: BY + BH + 40, 'font-size': 13, fill: '#C30B0A', 'font-weight': 700, 'text-anchor': 'middle', 'font-family': F }, gb, '');
  });

  var gl = svg.querySelector('[data-sa="live"]');
  var ptr = el('g', { visibility: 'hidden' }, gl);
  el('path', { d: 'M0 ' + (BY - 4) + ' l-8 -14 l16 0 Z', fill: '#C30B0A' }, ptr);
  el('line', { x1: 0, y1: BY - 4, x2: 0, y2: BY + BH, stroke: '#C30B0A', 'stroke-width': 2.5 }, ptr);
  el('text', { x: L, y: 210, 'font-size': 14, fill: '#5E5850', 'font-family': F }, gl, 'модельдің соңғы жауаптары:');
  var chips = [];
  for (var j = 0; j < 8; j++) {
    var g = el('g', { visibility: 'hidden' }, gl);
    var r = el('rect', { x: L + j * 103, y: 222, width: 96, height: 34, rx: 8, fill: '#F0FAF0', stroke: '#73B222', 'stroke-width': 1.4 }, g);
    var t = el('text', { x: L + j * 103 + 48, y: 244, 'font-size': 14, 'font-weight': 700, fill: '#111111', 'text-anchor': 'middle', 'font-family': F }, g, '');
    chips.push({ g: g, r: r, t: t });
  }
  var total = el('text', { x: L, y: 280, 'font-size': 13, fill: '#5E5850', 'font-family': F }, gl, '');

  var modeBtns = Array.prototype.slice.call(root.querySelectorAll('[data-sa-mode]'));
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');
  var mode = 'sample', answers = [], cnt, useVideo = true, lastU = null;

  function reset() { answers = []; cnt = [0, 0, 0, 0, 0, 0]; lastU = null; }
  function draw() {
    var k, u;
    if (mode === 'argmax') { k = 0; u = TOK[0][1] / 2; }
    else if (useVideo && answers.length < VIDEO.length) { k = VIDEO[answers.length]; u = starts[k] + TOK[k][1] * (0.2 + 0.6 * Math.random()); }
    else {
      u = Math.random(); k = 0;
      while (k < TOK.length - 1 && u >= starts[k] + TOK[k][1]) k++;
    }
    answers.push(k); cnt[k] += 1; lastU = u;
  }

  function note() {
    var n = answers.length;
    if (mode === 'argmax') {
      if (!n) return ['Argmax: әрқашан ең ықтималы', 'Argmax жеребе тастамайды: векторға қарап, ең ұзын бөлікті алады. «1 рет жауап беру» батырмасын бірнеше рет басыңыз.'];
      return ['Argmax: «отыр» ' + n + ' / ' + n,
        'Бір тіркеске argmax әр жолы бірдей жауап береді, өйткені ықтималдықтар векторы өзгермейді. Температурасы 0 болатын LLM өзін осылай ұстайды.'];
    }
    if (!n) return ['Іріктеу: осы мүмкіндіктермен жеребе', 'Көрсеткіш жолақтың кездейсоқ нүктесіне түседі, қай токеннің бөлігіне түссе, жауап сол болады. «8 рет» батырмасын басыңыз.'];
    var share = (cnt[0] / n).toFixed(2);
    return ['Іріктеу: ' + n + ' жауап, «отыр» ' + cnt[0] + ' рет',
      'Ықтималдықтар векторы үнемі бірдей, ал жауаптар әртүрлі: «отыр» түскен жауаптардың үлесі ' + share + ' болды, ықтималдығы 0.28. ' +
      (n >= 100 ? 'Жауап көбейген сайын үлестер сүйектегідей бөліктердің ұзындығына жақындайды. ' : '«100 рет» батырмасын байқап көріңіз: үлестер сүйектегідей бөліктердің ұзындығына жақындайды. ') +
      'Сондықтан LLM бір тіркеске әртүрлі мәтін жазады.'];
  }

  function render() {
    var n = answers.length;
    if (lastU === null) ptr.setAttribute('visibility', 'hidden');
    else { ptr.setAttribute('visibility', 'visible'); ptr.setAttribute('transform', 'translate(' + (L + lastU * W) + ',0)'); }
    counts.forEach(function (c, i) { c.textContent = n ? '×' + cnt[i] : ''; });
    chips.forEach(function (c, j) {
      var k = answers[n - 8 + j];
      c.g.setAttribute('visibility', k === undefined ? 'hidden' : 'visible');
      if (k !== undefined) c.t.textContent = TOK[k][0];
    });
    total.textContent = n ? 'барлық жауап: ' + n : '';
    modeBtns.forEach(function (b) { b.setAttribute('aria-pressed', b.dataset.saMode === mode ? 'true' : 'false'); });
    var t = note();
    titleEl.textContent = t[0];
    textEl.textContent = t[1];
  }

  Array.prototype.forEach.call(root.querySelectorAll('[data-sa-act]'), function (b) {
    b.addEventListener('click', function () {
      var a = b.dataset.saAct;
      if (a === 'reset') { useVideo = false; reset(); render(); return; }
      for (var i = 0; i < +a; i++) draw();
      render();
    });
  });
  modeBtns.forEach(function (b) { b.addEventListener('click', function () { mode = b.dataset.saMode; reset(); render(); }); });
  reset();
  render();
})();
</script>

> **Дискретті шығыс әрқашан ұзындығы K болатын ықтималдықтар векторымен беріледі**, мұндағы K нұсқалар санына тең: спам үшін 2, цифрлар үшін 10, токендер үшін ондаған мың. Вектордың қосындысы 1-ге тең, ал нақты жауап одан argmax немесе іріктеу арқылы алынады.

### 5.2. Үздіксіз шығыс: ықтималдық тығыздығы

Енді басқа мысал: адамның бойы. Бұл да «жай ғана сан» сияқты: 172 см. Бірақ дәлірек сызғыш алсаңыз, 172.4 см шығады, одан дәлірек 1724.4 мм, одан да дәлірек 172.43856 см, осылай шексіз жалғаса береді. 172 мен 173 см арасында сүйек жақтарының арасындағыдай бос орын жоқ: онда шексіз көп мүмкін мән бар.

<div class="stage-figure" style="background:#ffffff;border:1px solid #E4E1D7;border-radius:14px;padding:20px;margin:24px 0;">
<svg id="heightContinuum" viewBox="0 0 960 465" role="img" aria-label="Адамның бойын қалағанша дәл өлшеуге болады">
  <style>
    #heightContinuum { font-family: Helvetica, Arial, sans-serif; }
    #heightContinuum .text { font-size: 16px; fill: #111111; }
    #heightContinuum .small { font-size: 13px; fill: #5E5850; }
    #heightContinuum .lbl { font-size: 15px; fill: #111111; }
    #heightContinuum .box-red { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    #heightContinuum .box-green { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
  </style>
  <g>
    <text x="110" y="25" class="lbl">Адамның мүмкін бойы (см):</text>

    <rect x="115" y="105" width="730" height="28" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5" rx="6"/>

    <g stroke="#73B222" stroke-width="2">
      <line x1="115" y1="133" x2="115" y2="153"/><line x1="261" y1="133" x2="261" y2="153"/>
      <line x1="407" y1="133" x2="407" y2="153"/><line x1="553" y1="133" x2="553" y2="153"/>
      <line x1="699" y1="133" x2="699" y2="153"/><line x1="845" y1="133" x2="845" y2="153"/>
    </g>
    <g class="small" text-anchor="middle">
      <text x="115" y="175">150 см</text><text x="261" y="175">160 см</text>
      <text x="407" y="175">170 см</text><text x="553" y="175">180 см</text>
      <text x="699" y="175">190 см</text><text x="845" y="175">200 см</text>
    </g>

    <polygon points="443,72 432,94 454,94" fill="#C30B0A"/>
    <line x1="443" y1="94" x2="443" y2="133" stroke="#C30B0A" stroke-width="2.5"/>
    <text x="443" y="55" text-anchor="middle" font-size="18" font-weight="800" fill="#C30B0A">172.43856… см</text>

    <text x="480" y="225" class="lbl" text-anchor="middle" font-weight="700" paint-order="stroke" stroke="#ffffff" stroke-width="6" stroke-linejoin="round">172 мен 173 см арасындағы шағын бөлікті үлкейтейік</text>
    <line x1="360" y1="249" x2="600" y2="249" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 5"/>
    <line x1="443" y1="184" x2="360" y2="249" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="5 5"/>
    <line x1="458" y1="184" x2="600" y2="249" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="5 5"/>

    <rect x="300" y="270" width="360" height="24" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5" rx="6"/>
    <g stroke="#73B222" stroke-width="1.6">
      <line x1="300" y1="294" x2="300" y2="313"/>
      <line x1="336" y1="294" x2="336" y2="305"/>
      <line x1="372" y1="294" x2="372" y2="305"/>
      <line x1="408" y1="294" x2="408" y2="305"/>
      <line x1="444" y1="294" x2="444" y2="305"/>
      <line x1="480" y1="294" x2="480" y2="313"/>
      <line x1="516" y1="294" x2="516" y2="305"/>
      <line x1="552" y1="294" x2="552" y2="305"/>
      <line x1="588" y1="294" x2="588" y2="305"/>
      <line x1="624" y1="294" x2="624" y2="305"/>
      <line x1="660" y1="294" x2="660" y2="313"/>
    </g>
    <g class="small" text-anchor="middle">
      <text x="300" y="335">172.0 см</text>
      <text x="480" y="335">172.5 см</text>
      <text x="660" y="335">173.0 см</text>
      <text x="300" y="357">1720 мм</text>
      <text x="480" y="357">1725 мм</text>
      <text x="660" y="357">1730 мм</text>
    </g>

    <polygon points="458,247 450,263 466,263" fill="#C30B0A"/>
    <line x1="458" y1="263" x2="458" y2="294" stroke="#C30B0A" stroke-width="2"/>
    <text x="458" y="390" text-anchor="middle" font-size="15" font-weight="800" fill="#C30B0A">172.43856 см = 1724.3856 мм</text>

    <text x="480" y="425" class="small" text-anchor="middle">Шамамен жазуға болады: 172 см, дәлірек: 1724 мм, одан да дәлірек: 172.43856 см.</text>
    <text x="480" y="449" class="small" text-anchor="middle">172 мен 173 см арасында миллиметрлер және одан да ұсақ мәндер бар, олар <tspan fill="#73B222" font-weight="700">үздіксіз</tspan></text>
  </g>
</svg>
</div>

Мұндай шама **үздіксіз** деп аталады: оның мәндері аралықты тұтас толтырады, оларды санап шығу мүмкін емес. Бой, баға, температура, робот буынының бұрышы үздіксіз.

Мұнда кесте енді жарамайды. Мәндер шексіз көп: әрқайсысына қандай да бір оң ықтималдық берсек, қосынды 1 емес, шексіз болады. Сондықтан дәл бір мәнге (айталық, 172.4000… см) түсу ықтималдығы нөлге тең. Үздіксіз шамада кестенің орнына **ықтималдық тығыздығы** `p(y)` болады: бұл қисық, ықтималдық оның астындағы аудан арқылы өлшенеді:

$$P(a \le Y \le b) = \int_a^b p(y)\\,dy, \qquad \int_{-\infty}^{\infty} p(y)\\,dy = 1$$

Дискретті жағдайдағы қосынды интегралға, ал «мәннің ықтималдығы» «аралықтың ықтималдығына» айналады.

Кестеден тығыздыққа өтуді өз қолыңызбен жасап көруге болады. Төменде ересектердің бойы (орталығы 170 см, шашырауы σ = 10 см) себеттерге (bin) бөлінген. Себеттерді тарылтыңыз, кейін енге бөлуді қосыңыз, содан соң аралықты жылжытып, ауданға қараңыз. «172.4 маңында қысу» батырмасы бір дәл мәннің ықтималдығы неге нөл екенін көрсетеді.

<div class="ai-live" id="vmHeight">
  <div class="stage-figure">
<svg id="vmHeightSvg" viewBox="0 0 900 400" role="img" aria-label="Себеттерінің ені әртүрлі бой гистограммасы; енге бөлгеннен кейін бағандар тығыздық қисығына жинақталады, аралықтың ықтималдығы қисық астындағы ауданға тең">
  <defs><clipPath id="vmHeClip"><rect x="60" y="30" width="540" height="300" /></clipPath></defs>
  <g data-he="axes"></g>
  <g data-he="plot" clip-path="url(#vmHeClip)"></g>
  <g data-he="over"></g>
  <g data-he="side"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-slider"><label for="vmHeW">Себет ені <output id="vmHeWOut">10 см</output></label>
      <input id="vmHeW" type="range" min="0" max="4" step="1" value="0"></div>
    <label class="ai-check"><input id="vmHeDiv" type="checkbox"> себет еніне бөлу</label>
    <div class="ai-slider"><label for="vmHeA">Аралық басы <output id="vmHeAOut">170.0 см</output></label>
      <input id="vmHeA" type="range" min="140" max="200" step="0.1" value="170"></div>
    <div class="ai-slider"><label for="vmHeB">соңы <output id="vmHeBOut">175.0 см</output></label>
      <input id="vmHeB" type="range" min="140" max="200" step="0.1" value="175"></div>
    <div class="ai-live-btns">
      <button type="button" data-he-act="shrink">172.4 маңында қысу</button>
      <button type="button" data-he-act="reset">Басынан</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Үздіксіз шама · бағандардан тығыздыққа</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmHeight');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var MU = 170, SIG = 10, X0 = 140, X1 = 200, WIDTHS = [10, 5, 2, 1, 0.5], PT = 172.4;
  var P = { l: 60, r: 600, t: 30, b: 330 };
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function erf(x) {
    var s = x < 0 ? -1 : 1; x = Math.abs(x);
    var t = 1 / (1 + 0.3275911 * x);
    var y = 1 - (((((1.061405429 * t - 1.453152027) * t) + 1.421413741) * t - 0.284496736) * t + 0.254829592) * t * Math.exp(-x * x);
    return s * y;
  }
  function cdf(v) { return 0.5 * (1 + erf((v - MU) / (SIG * Math.SQRT2))); }
  function pdf(v) { return Math.exp(-0.5 * Math.pow((v - MU) / SIG, 2)) / (SIG * Math.sqrt(2 * Math.PI)); }
  function area(a, b) { return cdf(b) - cdf(a); }
  function sx(v) { return P.l + (v - X0) / (X1 - X0) * (P.r - P.l); }
  function cm(v) { return (Math.round(v * 10) / 10).toFixed(1); }

  var axes = svg.querySelector('[data-he="axes"]');
  var plot = svg.querySelector('[data-he="plot"]');
  var over = svg.querySelector('[data-he="over"]');
  var side = svg.querySelector('[data-he="side"]');
  var wIn = document.getElementById('vmHeW'), divIn = document.getElementById('vmHeDiv');
  var aIn = document.getElementById('vmHeA'), bIn = document.getElementById('vmHeB');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');

  var wi = 0, dens = false, a = 170, b = 175, shrinkH = null, timer = null;

  function clear(g) { while (g.firstChild) g.removeChild(g.firstChild); }
  function render() {
    [axes, plot, over, side].forEach(clear);
    var w = WIDTHS[wi], top = dens ? 0.045 : 0.36;
    function sy(v) { return P.b - v / top * (P.b - P.t); }
    // оси
    var ticks = dens ? [0, 0.01, 0.02, 0.03, 0.04] : [0, 0.1, 0.2, 0.3];
    ticks.forEach(function (v) {
      el('line', { x1: P.l, y1: sy(v), x2: P.r, y2: sy(v), stroke: v ? '#ECECEC' : '#8E8A82', 'stroke-width': v ? 1 : 1.2 }, axes);
      el('text', { x: P.l - 8, y: sy(v) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, dens ? v.toFixed(2) : v.toFixed(1));
    });
    for (var x = X0; x <= X1; x += 10) {
      el('text', { x: sx(x), y: P.b + 18, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, axes, x);
    }
    el('text', { x: P.r, y: P.b + 40, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, 'бой, см');
    el('text', { x: P.l, y: 20, 'font-size': 13, fill: '#5E5850', 'font-family': F }, axes,
       dens ? 'биіктік = үлес ÷ себет ені: 1 см-ге келетін ықтималдық (тығыздық)' : 'биіктік = себеттегі адамдар үлесі');

    var lo = Math.min(a, b), hi = Math.max(a, b), pr = area(lo, hi);
    // столбики
    var n = Math.round((X1 - X0) / w), total = 0;
    for (var i = 0; i < n; i++) {
      var e0 = X0 + i * w, pb = area(e0, e0 + w), h = dens ? pb / w : pb;
      total += pb;
      el('rect', { x: sx(e0), y: sy(h), width: sx(e0 + w) - sx(e0), height: P.b - sy(h), fill: '#B9D0EA', stroke: '#3576C0', 'stroke-width': n > 30 ? 0.5 : 1.2, opacity: dens ? 0.8 : 1 }, plot);
      if (n <= 6) el('text', { x: sx(e0 + w / 2), y: sy(h) - 6, 'font-size': 13, 'font-weight': 700, fill: '#3576C0', 'text-anchor': 'middle', 'font-family': F }, plot, h.toFixed(dens ? 3 : 2));
    }
    // отрезок [a, b]
    if (dens) {
      var d = 'M' + sx(lo) + ' ' + P.b;
      for (var k = 0; k <= 80; k++) { var v = lo + (hi - lo) * k / 80; d += ' L' + sx(v).toFixed(1) + ' ' + sy(pdf(v)).toFixed(1); }
      d += ' L' + sx(hi) + ' ' + P.b + ' Z';
      el('path', { d: d, fill: shrinkH !== null ? 'rgba(195,11,10,0.35)' : 'rgba(115,178,34,0.35)' }, plot);
    } else {
      el('rect', { x: sx(lo), y: P.t, width: Math.max(1, sx(hi) - sx(lo)), height: P.b - P.t, fill: 'rgba(53,118,192,0.08)' }, plot);
    }
    // кривая плотности
    if (dens) {
      var c = '';
      for (var m = 0; m <= 240; m++) { var y = X0 + (X1 - X0) * m / 240; c += (m ? ' L' : 'M') + sx(y).toFixed(1) + ' ' + sy(pdf(y)).toFixed(1); }
      el('path', { d: c, fill: 'none', stroke: '#4E8A12', 'stroke-width': 3 }, plot);
    }
    el('line', { x1: sx(lo), y1: P.t + 8, x2: sx(lo), y2: P.b, stroke: dens ? '#4E8A12' : '#3576C0', 'stroke-width': 1.6, 'stroke-dasharray': '5 4' }, over);
    el('line', { x1: sx(hi), y1: P.t + 8, x2: sx(hi), y2: P.b, stroke: dens ? '#4E8A12' : '#3576C0', 'stroke-width': 1.6, 'stroke-dasharray': '5 4' }, over);
    if (dens && shrinkH !== null && shrinkH < 1.5) {
      el('line', { x1: sx(PT), y1: sy(pdf(PT)), x2: P.r, y2: sy(pdf(PT)), stroke: '#C30B0A', 'stroke-width': 1.2, 'stroke-dasharray': '3 3' }, over);
      el('circle', { cx: sx(PT), cy: sy(pdf(PT)), r: 6, fill: '#C30B0A', stroke: '#ffffff', 'stroke-width': 1.5 }, over);
      el('text', { x: P.r - 4, y: sy(pdf(PT)) - 8, 'font-size': 13, 'font-weight': 700, fill: '#C30B0A', 'text-anchor': 'end', 'font-family': F }, over, 'p(172.4) = 0.039');
    }

    // правая колонка
    function t(y, s, attrs) {
      var at = { x: 630, y: y, 'font-size': 15, fill: '#111111', 'font-family': F };
      for (var k in attrs || {}) at[k] = attrs[k];
      return el('text', at, side, s);
    }
    t(52, 'себет ені ' + String(w) + ' см: ' + n + ' себет', { 'font-weight': 700 });
    t(78, (dens ? 'аудандар қосындысы ' : 'бағандар қосындысы ') + total.toFixed(2), { fill: '#3576C0', 'font-size': 14 });
    if (dens && wi === 0) t(102, '170–180: 0.34 ÷ 10 = 0.034, 1 см-ге', { fill: '#5E5850', 'font-size': 13 });
    t(150, 'P(' + cm(lo) + ' ≤ бой ≤ ' + cm(hi) + ')', { 'font-size': 14, fill: '#5E5850' });
    t(190, '= ' + (pr < 0.001 && pr > 0 ? pr.toFixed(5) : pr.toFixed(3)), { 'font-size': 34, 'font-weight': 800, fill: shrinkH !== null ? '#C30B0A' : '#4E8A12' });
    t(214, dens ? 'аралықтағы қисық астының ауданы' : 'ауданды көру үшін бөлуді қосыңыз', { 'font-size': 13, fill: '#5E5850' });
    if (shrinkH !== null) {
      t(256, 'аралық 172.4 ± ' + (shrinkH >= 0.1 ? shrinkH.toFixed(2) : shrinkH.toFixed(3)) + ' см', { 'font-weight': 700, fill: '#C30B0A' });
      t(282, 'ені → 0, ауданы → 0', { 'font-size': 14, fill: '#C30B0A' });
    }
    t(326, 'қисық астындағы бүкіл аудан = 1', { 'font-size': 13, fill: '#4E8A12', 'font-weight': 700 });

    document.getElementById('vmHeWOut').textContent = String(w) + ' см';
    document.getElementById('vmHeAOut').textContent = cm(a) + ' см';
    document.getElementById('vmHeBOut').textContent = cm(b) + ' см';
    wIn.value = wi; divIn.checked = dens; aIn.value = a; bIn.value = b;

    var N;
    if (shrinkH !== null) {
      N = ['172.4 маңындағы аралық қысылады: ауданы ' + (pr < 0.001 && pr > 0 ? pr.toFixed(5) : pr.toFixed(3)),
        'Жарты ені 5 см болса, ауданы 0.37, 1 см болса 0.077, бір миллиметр болса 0.0078. Ені нөл болғанда аудан қалмайды: ' +
        'дәл 172.4000… см ықтималдығы нөлге тең. Осы нүктедегі қисықтың биіктігі, 0.039, тығыздық: нүкте маңында 1 см-ге келетін ықтималдық. ' +
        'Ықтималдықты алу үшін тығыздықты аралықтың еніне көбейту, яғни ауданды алу керек.'];
    } else if (!dens) {
      N = ['Себет ені ' + String(w) + ' см, бағандар қосындысы ' + total.toFixed(2),
        'Мұнда бағанның биіктігі себетке түскен адамдардың үлесіне тең, сүйек кестесіндегідей. Себеттерді тарылтыңыз: әрқайсысына түсетін адам азая береді, ' +
        'ал ені 0.5 см себеттерде бағандар нөлге жабысып қалады. Биіктік енге тәуелді болмауы үшін енге бөлуді қосыңыз.'];
    } else {
      N = ['Тығыздық: 1 см-ге келетін үлес, себет ені ' + String(w) + ' см',
        'Енге бөлгеннен кейін себеттер тарылса да, баған биіктігі төмендемейді: бұл 1 см-ге келетін ықтималдық. Себеттер тар болған сайын ' +
        'төбелері жасыл p(y) қисығына жақындайды. Енді аралыққа түсу ықтималдығы қисық астындағы ауданға тең: қазір ' + pr.toFixed(3) +
        ' (аралық ' + cm(lo) + '–' + cm(hi) + ' см).'];
    }
    titleEl.textContent = N[0];
    textEl.textContent = N[1];
  }

  function stop() { if (timer) { cancelAnimationFrame(timer); timer = null; } }
  function shrink() {
    stop(); dens = true; var t0 = null;
    function frame(ts) {
      if (t0 === null) t0 = ts;
      var u = Math.min(1, (ts - t0) / 4500);
      shrinkH = u < 1 ? 5 * Math.pow(1 - u, 3) : 0;
      a = PT - shrinkH; b = PT + shrinkH;
      render();
      timer = u < 1 ? requestAnimationFrame(frame) : null;
    }
    timer = requestAnimationFrame(frame);
  }
  wIn.addEventListener('input', function () { stop(); wi = +wIn.value; render(); });
  divIn.addEventListener('change', function () { stop(); dens = divIn.checked; if (!dens) shrinkH = null; render(); });
  aIn.addEventListener('input', function () { stop(); shrinkH = null; a = +aIn.value; render(); });
  bIn.addEventListener('input', function () { stop(); shrinkH = null; b = +bIn.value; render(); });
  root.querySelector('[data-he-act="shrink"]').addEventListener('click', shrink);
  root.querySelector('[data-he-act="reset"]').addEventListener('click', function () {
    stop(); wi = 0; dens = false; a = 170; b = 175; shrinkH = null; render();
  });
  render();
})();
</script>

Мұндай қисықтың ең жиі кездесетін пішіні қалыпты үлестірім немесе «қоңырау» деп аталады. Оны екі сан ғана анықтайды: орталығы `μ` және ені `σ`. Регрессиялық модель дәл соларды, көбіне тек `μ` орталығын шығарады.

<div class="stage" id="stageContinuousOut" tabindex="0">
  <div class="stage-figure">
<svg id="mlContinuousOut" viewBox="0 0 960 580" role="img" aria-label="Үздіксіз шығыс: ықтималдық тығыздығы">
  <style>
    #mlContinuousOut { font-family: Helvetica, Arial, sans-serif; }
    #mlContinuousOut .text { font-size: 16px; fill: #111111; }
    #mlContinuousOut .small { font-size: 13px; fill: #5E5850; }
    #mlContinuousOut .lbl { font-size: 15px; fill: #111111; }
    #mlContinuousOut .val { font-size: 13px; font-weight: 700; fill: #111111; }
    #mlContinuousOut .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    #mlContinuousOut .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    #mlContinuousOut .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    #mlContinuousOut .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    #mlContinuousOut .box-gray   { fill: #F6F5F3; stroke: #5E5850; stroke-width: 1.3; rx: 14; }
    #mlContinuousOut .box-dark   { fill: #1b1d26; rx: 14; }
  </style>
  <defs>
    <marker id="coArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
    <marker id="coArrowY" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto-start-reverse">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#C29E08"/>
    </marker>
  </defs>

  <g data-key="c1" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Ересектердің бойы: 10 см-ден топтаймыз</text>
    <rect x="142" y="418" width="116" height="12" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="200" y="408" class="val" text-anchor="middle">0.02</text>
    <rect x="262" y="346" width="116" height="84" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="320" y="336" class="val" text-anchor="middle">0.14</text>
    <rect x="382" y="226" width="116" height="204" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="440" y="216" class="val" text-anchor="middle">0.34</text>
    <rect x="502" y="226" width="116" height="204" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="560" y="216" class="val" text-anchor="middle">0.34</text>
    <rect x="622" y="346" width="116" height="84" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="680" y="336" class="val" text-anchor="middle">0.14</text>
    <rect x="742" y="418" width="116" height="12" fill="#3576C0" fill-opacity="0.18" stroke="#3576C0" stroke-width="1.5"/>
    <text x="800" y="408" class="val" text-anchor="middle">0.02</text>
    <line x1="130" y1="430" x2="872" y2="430" stroke="#5E5850" stroke-width="2"/>
    <line x1="140" y1="430" x2="140" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="140" y="454" class="small" text-anchor="middle">140</text>
    <line x1="260" y1="430" x2="260" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="260" y="454" class="small" text-anchor="middle">150</text>
    <line x1="380" y1="430" x2="380" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="380" y="454" class="small" text-anchor="middle">160</text>
    <line x1="500" y1="430" x2="500" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="500" y="454" class="small" text-anchor="middle">170</text>
    <line x1="620" y1="430" x2="620" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="620" y="454" class="small" text-anchor="middle">180</text>
    <line x1="740" y1="430" x2="740" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="740" y="454" class="small" text-anchor="middle">190</text>
    <line x1="860" y1="430" x2="860" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="860" y="454" class="small" text-anchor="middle">200</text>
    <text x="884" y="454" class="small">см</text>
    <text x="480" y="510" class="text" text-anchor="middle" font-weight="700">0.02 + 0.14 + 0.34 + 0.34 + 0.14 + 0.02 = 1</text>
    <text x="480" y="540" class="small" text-anchor="middle">Әзірге бұл сүйектегідей кесте. Бірақ бойды қалағанша дәл өлшеуге болады…</text>
  </g>

  <g data-key="c2" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Бағандарды 2 см-ге дейін тарылтып, биіктікті енге бөлеміз</text>
    <text x="480" y="88" class="small" text-anchor="middle">биіктік = ықтималдық ÷ баған ені: бұл «1 см-ге келетін ықтималдық», тығыздық</text>
    <rect x="141" y="427" width="22" height="3" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="165" y="424.7" width="22" height="5.3" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="189" y="421.2" width="22" height="8.8" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="213" y="415.7" width="22" height="14.3" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="237" y="407.9" width="22" height="22.1" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="261" y="397" width="22" height="33" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="285" y="382.8" width="22" height="47.2" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="309" y="365.1" width="22" height="64.9" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="333" y="344.2" width="22" height="85.8" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="357" y="321" width="22" height="109" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="381" y="297" width="22" height="133" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="405" y="274" width="22" height="156" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="429" y="254.2" width="22" height="175.8" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="453" y="239.6" width="22" height="190.4" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="477" y="231.9" width="22" height="198.1" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="501" y="231.9" width="22" height="198.1" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="525" y="239.6" width="22" height="190.4" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="549" y="254.2" width="22" height="175.8" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="573" y="274" width="22" height="156" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="597" y="297" width="22" height="133" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="621" y="321" width="22" height="109" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="645" y="344.2" width="22" height="85.8" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="669" y="365.1" width="22" height="64.9" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="693" y="382.8" width="22" height="47.2" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="717" y="397" width="22" height="33" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="741" y="407.9" width="22" height="22.1" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="765" y="415.7" width="22" height="14.3" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="789" y="421.2" width="22" height="8.8" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="813" y="424.7" width="22" height="5.3" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <rect x="837" y="427" width="22" height="3" fill="#3576C0" fill-opacity="0.16" stroke="#3576C0" stroke-width="1"/>
    <path d="M140,427.8 L146,427.4 L152,427 L158,426.6 L164,426 L170,425.5 L176,424.8 L182,424 L188,423.2 L194,422.3 L200,421.2 L206,420.1 L212,418.8 L218,417.4 L224,415.8 L230,414.1 L236,412.3 L242,410.2 L248,408 L254,405.6 L260,403 L266,400.2 L272,397.2 L278,394 L284,390.5 L290,386.9 L296,383 L302,378.9 L308,374.5 L314,370 L320,365.2 L326,360.3 L332,355.1 L338,349.8 L344,344.3 L350,338.7 L356,332.9 L362,327 L368,321.1 L374,315.1 L380,309 L386,303 L392,297 L398,291 L404,285.2 L410,279.4 L416,273.9 L422,268.5 L428,263.4 L434,258.5 L440,254 L446,249.7 L452,245.9 L458,242.4 L464,239.3 L470,236.7 L476,234.5 L482,232.8 L488,231.5 L494,230.8 L500,230.5 L506,230.8 L512,231.5 L518,232.8 L524,234.5 L530,236.7 L536,239.3 L542,242.4 L548,245.9 L554,249.7 L560,254 L566,258.5 L572,263.4 L578,268.5 L584,273.9 L590,279.4 L596,285.2 L602,291 L608,297 L614,303 L620,309 L626,315.1 L632,321.1 L638,327 L644,332.9 L650,338.7 L656,344.3 L662,349.8 L668,355.1 L674,360.3 L680,365.2 L686,370 L692,374.5 L698,378.9 L704,383 L710,386.9 L716,390.5 L722,394 L728,397.2 L734,400.2 L740,403 L746,405.6 L752,408 L758,410.2 L764,412.3 L770,414.1 L776,415.8 L782,417.4 L788,418.8 L794,420.1 L800,421.2 L806,422.3 L812,423.2 L818,424 L824,424.8 L830,425.5 L836,426 L842,426.6 L848,427 L854,427.4 L860,427.8" fill="none" stroke="#73B222" stroke-width="3"/>
    <line x1="130" y1="230.0" x2="138" y2="230.0" stroke="#5E5850" stroke-width="1.5"/>
    <text x="124" y="235.0" class="small" text-anchor="end">0.04</text>
    <text x="124" y="212.0" class="small" text-anchor="end">1/см</text>
    <text x="700" y="250" class="lbl" font-weight="700" fill="#73B222">p(y) қисығы</text>
    <line x1="130" y1="430" x2="872" y2="430" stroke="#5E5850" stroke-width="2"/>
    <line x1="140" y1="430" x2="140" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="140" y="454" class="small" text-anchor="middle">140</text>
    <line x1="260" y1="430" x2="260" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="260" y="454" class="small" text-anchor="middle">150</text>
    <line x1="380" y1="430" x2="380" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="380" y="454" class="small" text-anchor="middle">160</text>
    <line x1="500" y1="430" x2="500" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="500" y="454" class="small" text-anchor="middle">170</text>
    <line x1="620" y1="430" x2="620" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="620" y="454" class="small" text-anchor="middle">180</text>
    <line x1="740" y1="430" x2="740" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="740" y="454" class="small" text-anchor="middle">190</text>
    <line x1="860" y1="430" x2="860" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="860" y="454" class="small" text-anchor="middle">200</text>
    <text x="884" y="454" class="small">см</text>
    <text x="480" y="510" class="text" text-anchor="middle" font-weight="700">Бағандар тар болған сайын төбелері тегіс қисыққа жақындайды</text>
    <text x="480" y="540" class="small" text-anchor="middle">Шекте тек p(y) қисығы қалады: ықтималдық тығыздығы</text>
  </g>

  <g data-key="c3" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Ықтималдық қисық астындағы ауданға тең</text>
    <path d="M500,430 L500,230.5 L501.5,230.5 L503,230.6 L504.5,230.7 L506,230.8 L507.5,230.9 L509,231.1 L510.5,231.3 L512,231.5 L513.5,231.8 L515,232.1 L516.5,232.4 L518,232.8 L519.5,233.1 L521,233.6 L522.5,234 L524,234.5 L525.5,235 L527,235.5 L528.5,236.1 L530,236.7 L531.5,237.3 L533,237.9 L534.5,238.6 L536,239.3 L537.5,240 L539,240.8 L540.5,241.6 L542,242.4 L543.5,243.2 L545,244.1 L546.5,245 L548,245.9 L549.5,246.8 L551,247.8 L552.5,248.7 L554,249.7 L555.5,250.8 L557,251.8 L558.5,252.9 L560,254 L560,430 Z" fill="#73B222" fill-opacity="0.28"/>
    <path d="M140,427.8 L146,427.4 L152,427 L158,426.6 L164,426 L170,425.5 L176,424.8 L182,424 L188,423.2 L194,422.3 L200,421.2 L206,420.1 L212,418.8 L218,417.4 L224,415.8 L230,414.1 L236,412.3 L242,410.2 L248,408 L254,405.6 L260,403 L266,400.2 L272,397.2 L278,394 L284,390.5 L290,386.9 L296,383 L302,378.9 L308,374.5 L314,370 L320,365.2 L326,360.3 L332,355.1 L338,349.8 L344,344.3 L350,338.7 L356,332.9 L362,327 L368,321.1 L374,315.1 L380,309 L386,303 L392,297 L398,291 L404,285.2 L410,279.4 L416,273.9 L422,268.5 L428,263.4 L434,258.5 L440,254 L446,249.7 L452,245.9 L458,242.4 L464,239.3 L470,236.7 L476,234.5 L482,232.8 L488,231.5 L494,230.8 L500,230.5 L506,230.8 L512,231.5 L518,232.8 L524,234.5 L530,236.7 L536,239.3 L542,242.4 L548,245.9 L554,249.7 L560,254 L566,258.5 L572,263.4 L578,268.5 L584,273.9 L590,279.4 L596,285.2 L602,291 L608,297 L614,303 L620,309 L626,315.1 L632,321.1 L638,327 L644,332.9 L650,338.7 L656,344.3 L662,349.8 L668,355.1 L674,360.3 L680,365.2 L686,370 L692,374.5 L698,378.9 L704,383 L710,386.9 L716,390.5 L722,394 L728,397.2 L734,400.2 L740,403 L746,405.6 L752,408 L758,410.2 L764,412.3 L770,414.1 L776,415.8 L782,417.4 L788,418.8 L794,420.1 L800,421.2 L806,422.3 L812,423.2 L818,424 L824,424.8 L830,425.5 L836,426 L842,426.6 L848,427 L854,427.4 L860,427.8" fill="none" stroke="#73B222" stroke-width="3"/>
    <text x="600" y="250" class="lbl" font-weight="700" fill="#73B222">P(170 ≤ бой ≤ 175) ≈ 0.19</text>
    <line x1="596" y1="256" x2="552" y2="330" stroke="#73B222" stroke-width="1.5"/>
    <line x1="528.8" y1="430" x2="528.8" y2="150" stroke="#C30B0A" stroke-width="2" stroke-dasharray="5 4"/>
    <text x="528.8" y="118" text-anchor="middle" font-size="15" font-weight="800" fill="#C30B0A">P(бой = дәл 172.4) = 0</text>
    <text x="528.8" y="140" class="small" text-anchor="middle" fill="#C30B0A">ені нөл аралықтың ауданы да нөл</text>
    <line x1="130" y1="430" x2="872" y2="430" stroke="#5E5850" stroke-width="2"/>
    <line x1="140" y1="430" x2="140" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="140" y="454" class="small" text-anchor="middle">140</text>
    <line x1="260" y1="430" x2="260" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="260" y="454" class="small" text-anchor="middle">150</text>
    <line x1="380" y1="430" x2="380" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="380" y="454" class="small" text-anchor="middle">160</text>
    <line x1="500" y1="430" x2="500" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="500" y="454" class="small" text-anchor="middle">170</text>
    <line x1="620" y1="430" x2="620" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="620" y="454" class="small" text-anchor="middle">180</text>
    <line x1="740" y1="430" x2="740" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="740" y="454" class="small" text-anchor="middle">190</text>
    <line x1="860" y1="430" x2="860" y2="436" stroke="#5E5850" stroke-width="1.5"/>
    <text x="860" y="454" class="small" text-anchor="middle">200</text>
    <text x="884" y="454" class="small">см</text>
    <text x="480" y="510" class="text" text-anchor="middle" font-weight="700">Қисық астындағы бүкіл аудан = 1, сүйек бағандарының қосындысындай</text>
    <text x="480" y="540" class="small" text-anchor="middle">p(172.4) ≈ 0.039, 1 см-ге: бұл ықтималдық емес, тығыздық</text>
  </g>

  <g data-key="c4" data-only="1">
    <rect class="box-blue" x="40" y="70" width="250" height="70"/>
    <text x="165" y="100" class="lbl" text-anchor="middle">үй: ауданы, маңайы,</text>
    <text x="165" y="122" class="lbl" text-anchor="middle">салынған жылы</text>
    <line x1="296" y1="105" x2="342" y2="105" stroke="#5E5850" stroke-width="2.5" marker-end="url(#coArrow)"/>
    <rect class="box-dark" x="350" y="70" width="130" height="70"/>
    <text x="415" y="111" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">модель</text>
    <line x1="486" y1="105" x2="532" y2="105" stroke="#5E5850" stroke-width="2.5" marker-end="url(#coArrow)"/>
    <text x="542" y="111" class="text" font-weight="700" fill="#73B222">p(баға | үй) қисығы</text>
    <path d="M428,450 L428,309 L431.6,304.2 L435.2,299.4 L438.8,294.8 L442.4,290.3 L446,285.9 L449.6,281.7 L453.2,277.7 L456.8,274 L460.4,270.4 L464,267.1 L467.6,264.1 L471.2,261.3 L474.8,258.8 L478.4,256.7 L482,254.8 L485.6,253.3 L489.2,252.1 L492.8,251.2 L496.4,250.7 L500,250.5 L503.6,250.7 L507.2,251.2 L510.8,252.1 L514.4,253.3 L518,254.8 L521.6,256.7 L525.2,258.8 L528.8,261.3 L532.4,264.1 L536,267.1 L539.6,270.4 L543.2,274 L546.8,277.7 L550.4,281.7 L554,285.9 L557.6,290.3 L561.2,294.8 L564.8,299.4 L568.4,304.2 L572,309 L572,450 Z" fill="#73B222" fill-opacity="0.28"/>
    <path d="M140,450 L146,450 L152,449.9 L158,449.9 L164,449.9 L170,449.9 L176,449.8 L182,449.8 L188,449.7 L194,449.6 L200,449.5 L206,449.4 L212,449.2 L218,449 L224,448.8 L230,448.5 L236,448.1 L242,447.7 L248,447.2 L254,446.5 L260,445.8 L266,444.9 L272,443.9 L278,442.7 L284,441.2 L290,439.6 L296,437.7 L302,435.6 L308,433.1 L314,430.3 L320,427.2 L326,423.7 L332,419.9 L338,415.6 L344,410.9 L350,405.8 L356,400.3 L362,394.3 L368,387.9 L374,381.1 L380,374 L386,366.5 L392,358.7 L398,350.6 L404,342.4 L410,334.1 L416,325.7 L422,317.3 L428,309 L434,301 L440,293.3 L446,285.9 L452,279.1 L458,272.8 L464,267.1 L470,262.2 L476,258.1 L482,254.8 L488,252.4 L494,251 L500,250.5 L506,251 L512,252.4 L518,254.8 L524,258.1 L530,262.2 L536,267.1 L542,272.8 L548,279.1 L554,285.9 L560,293.3 L566,301 L572,309 L578,317.3 L584,325.7 L590,334.1 L596,342.4 L602,350.6 L608,358.7 L614,366.5 L620,374 L626,381.1 L632,387.9 L638,394.3 L644,400.3 L650,405.8 L656,410.9 L662,415.6 L668,419.9 L674,423.7 L680,427.2 L686,430.3 L692,433.1 L698,435.6 L704,437.7 L710,439.6 L716,441.2 L722,442.7 L728,443.9 L734,444.9 L740,445.8 L746,446.5 L752,447.2 L758,447.7 L764,448.1 L770,448.5 L776,448.8 L782,449 L788,449.2 L794,449.4 L800,449.5 L806,449.6 L812,449.7 L818,449.8 L824,449.8 L830,449.9 L836,449.9 L842,449.9 L848,449.9 L854,450 L860,450" fill="none" stroke="#73B222" stroke-width="3"/>
    <line x1="500" y1="450" x2="500" y2="250.5" stroke="#73B222" stroke-width="1.5" stroke-dasharray="5 4"/>
    <text x="500" y="236.5" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = 215 000 $</text>
    <line x1="504" y1="329" x2="582.4" y2="329" stroke="#C29E08" stroke-width="2.5" marker-start="url(#coArrowY)" marker-end="url(#coArrowY)"/>
    <text x="596.4" y="334" class="lbl" font-weight="700" fill="#C29E08">σ ≈ 18 000 $</text>
    <text x="380" y="318" class="lbl" text-anchor="end" font-weight="700" fill="#73B222">P(200–230 мың $) ≈ 0.60</text>
    <line x1="372" y1="326" x2="450" y2="405" stroke="#73B222" stroke-width="1.5"/>
    <line x1="130" y1="450" x2="872" y2="450" stroke="#5E5850" stroke-width="2"/>
    <line x1="140" y1="450" x2="140" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="140" y="474" class="small" text-anchor="middle">140</text>
    <line x1="284" y1="450" x2="284" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="284" y="474" class="small" text-anchor="middle">170</text>
    <line x1="428" y1="450" x2="428" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="428" y="474" class="small" text-anchor="middle">200</text>
    <line x1="572" y1="450" x2="572" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="572" y="474" class="small" text-anchor="middle">230</text>
    <line x1="716" y1="450" x2="716" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="716" y="474" class="small" text-anchor="middle">260</text>
    <line x1="860" y1="450" x2="860" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="860" y="474" class="small" text-anchor="middle">290</text>
    <text x="884" y="474" class="small">мың $</text>
    <text x="480" y="525" class="text" text-anchor="middle" font-weight="700">Бір баға емес, қисық: орталығы μ, шашырауы σ</text>
    <text x="480" y="553" class="small" text-anchor="middle">Ames Housing үлгісіндегі ықшам мысал, сандар шартты</text>
  </g>

  <g data-key="c5" data-only="1">
    <text x="480" y="60" class="lbl" text-anchor="middle" font-weight="700">Ауа райы → температура: орталығы бір, сенімділігі әртүрлі</text>
    <line x1="440" y1="450" x2="440" y2="250" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 4"/>
    <line x1="530" y1="450" x2="530" y2="250" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 4"/>
    <path d="M440,450 L440,329 L442.2,322.1 L444.5,315.1 L446.8,308.1 L449,301.2 L451.2,294.3 L453.5,287.4 L455.7,280.7 L458,274.2 L460.2,267.8 L462.5,261.8 L464.8,255.9 L467,250.4 L469.3,245.3 L471.5,240.6 L473.8,236.2 L476,232.4 L478.2,229 L480.5,226.1 L482.8,223.8 L485,222 L487.2,220.7 L489.5,220.1 L491.8,220 L494,220.5 L496.2,221.5 L498.5,223.1 L500.7,225.3 L503,228 L505.2,231.2 L507.5,234.9 L509.8,239.1 L512,243.7 L514.2,248.7 L516.5,254.1 L518.8,259.8 L521,265.8 L523.2,272 L525.5,278.5 L527.8,285.2 L530,292 L530,450 Z" fill="#73B222" fill-opacity="0.22"/>
    <path d="M140,448.8 L146,448.6 L152,448.4 L158,448.2 L164,447.9 L170,447.6 L176,447.2 L182,446.9 L188,446.4 L194,446 L200,445.4 L206,444.9 L212,444.2 L218,443.5 L224,442.7 L230,441.9 L236,441 L242,440 L248,438.9 L254,437.7 L260,436.5 L266,435.1 L272,433.7 L278,432.1 L284,430.5 L290,428.8 L296,427 L302,425 L308,423 L314,420.9 L320,418.7 L326,416.5 L332,414.1 L338,411.7 L344,409.3 L350,406.7 L356,404.2 L362,401.6 L368,399 L374,396.4 L380,393.8 L386,391.2 L392,388.6 L398,386.1 L404,383.7 L410,381.3 L416,379 L422,376.9 L428,374.8 L434,372.9 L440,371.2 L446,369.6 L452,368.2 L458,366.9 L464,365.9 L470,365 L476,364.4 L482,364 L488,363.8 L494,363.8 L500,364 L506,364.4 L512,365 L518,365.9 L524,366.9 L530,368.2 L536,369.6 L542,371.2 L548,372.9 L554,374.8 L560,376.9 L566,379 L572,381.3 L578,383.7 L584,386.1 L590,388.6 L596,391.2 L602,393.8 L608,396.4 L614,399 L620,401.6 L626,404.2 L632,406.7 L638,409.3 L644,411.7 L650,414.1 L656,416.5 L662,418.7 L668,420.9 L674,423 L680,425 L686,427 L692,428.8 L698,430.5 L704,432.1 L710,433.7 L716,435.1 L722,436.5 L728,437.7 L734,438.9 L740,440 L746,441 L752,441.9 L758,442.7 L764,443.5 L770,444.2 L776,444.9 L782,445.4 L788,446 L794,446.4 L800,446.9 L806,447.2 L812,447.6 L818,447.9 L824,448.2 L830,448.4 L836,448.6 L842,448.8 L848,449 L854,449.1 L860,449.2" fill="none" stroke="#5E5850" stroke-width="2.5" stroke-dasharray="7 5"/>
    <path d="M140,450 L146,450 L152,450 L158,450 L164,450 L170,450 L176,450 L182,450 L188,450 L194,450 L200,450 L206,450 L212,450 L218,450 L224,450 L230,450 L236,450 L242,450 L248,450 L254,450 L260,450 L266,450 L272,450 L278,450 L284,450 L290,450 L296,450 L302,450 L308,449.9 L314,449.9 L320,449.8 L326,449.7 L332,449.6 L338,449.3 L344,448.9 L350,448.3 L356,447.4 L362,446.2 L368,444.5 L374,442.2 L380,439 L386,434.9 L392,429.5 L398,422.8 L404,414.5 L410,404.5 L416,392.6 L422,379 L428,363.7 L434,346.9 L440,329 L446,310.5 L452,292 L458,274.2 L464,257.8 L470,243.7 L476,232.4 L482,224.5 L488,220.5 L494,220.5 L500,224.5 L506,232.4 L512,243.7 L518,257.8 L524,274.2 L530,292 L536,310.5 L542,329 L548,346.9 L554,363.7 L560,379 L566,392.6 L572,404.5 L578,414.5 L584,422.8 L590,429.5 L596,434.9 L602,439 L608,442.2 L614,444.5 L620,446.2 L626,447.4 L632,448.3 L638,448.9 L644,449.3 L650,449.6 L656,449.7 L662,449.8 L668,449.9 L674,449.9 L680,450 L686,450 L692,450 L698,450 L704,450 L710,450 L716,450 L722,450 L728,450 L734,450 L740,450 L746,450 L752,450 L758,450 L764,450 L770,450 L776,450 L782,450 L788,450 L794,450 L800,450 L806,450 L812,450 L818,450 L824,450 L830,450 L836,450 L842,450 L848,450 L854,450 L860,450" fill="none" stroke="#73B222" stroke-width="3"/>
    <text x="491" y="207.9" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = 23.7 °C</text>
    <line x1="560" y1="150" x2="590" y2="150" stroke="#73B222" stroke-width="3"/>
    <text x="600" y="155" class="lbl" fill="#111111">ертең: σ = 1.5 °C, P(22–25) ≈ 0.68</text>
    <line x1="560" y1="180" x2="590" y2="180" stroke="#5E5850" stroke-width="2.5" stroke-dasharray="7 5"/>
    <text x="600" y="185" class="lbl" fill="#111111">бір аптадан соң: σ = 4 °C, P(22–25) ≈ 0.29</text>
    <line x1="130" y1="450" x2="872" y2="450" stroke="#5E5850" stroke-width="2"/>
    <line x1="140" y1="450" x2="140" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="140" y="474" class="small" text-anchor="middle">12</text>
    <line x1="260" y1="450" x2="260" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="260" y="474" class="small" text-anchor="middle">16</text>
    <line x1="380" y1="450" x2="380" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="380" y="474" class="small" text-anchor="middle">20</text>
    <line x1="500" y1="450" x2="500" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="500" y="474" class="small" text-anchor="middle">24</text>
    <line x1="620" y1="450" x2="620" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="620" y="474" class="small" text-anchor="middle">28</text>
    <line x1="740" y1="450" x2="740" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="740" y="474" class="small" text-anchor="middle">32</text>
    <line x1="860" y1="450" x2="860" y2="456" stroke="#5E5850" stroke-width="1.5"/>
    <text x="860" y="474" class="small" text-anchor="middle">36</text>
    <text x="884" y="474" class="small">°C</text>
    <text x="480" y="525" class="text" text-anchor="middle" font-weight="700">σ ені модельдің сенімсіздігін, μ орталығы ең жақсы болжамын көрсетеді</text>
    <text x="480" y="553" class="small" text-anchor="middle">Болжам алыс болған сайын қисық кеңейіп, кез келген тар аралықтың ықтималдығы кемиді</text>
  </g>

  <g data-key="c6" data-only="1">
    <text x="480" y="50" class="lbl" text-anchor="middle" font-weight="700">Робот-манипулятор: шығыста үздіксіз сандар векторы</text>
    <rect class="box-blue" x="40" y="80" width="280" height="70"/>
    <text x="180" y="110" class="lbl" text-anchor="middle">камера кадры +</text>
    <text x="180" y="132" class="lbl" text-anchor="middle">«текшені ал»</text>
    <line x1="326" y1="115" x2="372" y2="115" stroke="#5E5850" stroke-width="2.5" marker-end="url(#coArrow)"/>
    <rect class="box-dark" x="380" y="80" width="160" height="70"/>
    <text x="460" y="121" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">саясат</text>
    <line x1="546" y1="115" x2="592" y2="115" stroke="#5E5850" stroke-width="2.5" marker-end="url(#coArrow)"/>
    <text x="602" y="121" class="text" font-weight="700" fill="#73B222">6 үздіксіз сан</text>
    <rect class="box-gray" x="40" y="200" width="135" height="230"/>
    <text x="107.5" y="230" class="lbl" text-anchor="middle" font-weight="700">1-буын</text>
    <path d="M46.3,379.7 L48.3,379.6 L50.4,379.4 L52.4,379.2 L54.5,378.9 L56.5,378.5 L58.5,377.9 L60.6,377.2 L62.6,376.2 L64.7,375 L66.7,373.5 L68.7,371.6 L70.8,369.4 L72.8,366.7 L74.9,363.6 L76.9,360 L78.9,355.9 L81,351.3 L83,346.3 L85.1,340.9 L87.1,335.3 L89.1,329.5 L91.2,323.6 L93.2,317.9 L95.3,312.5 L97.3,307.6 L99.3,303.3 L101.4,299.8 L103.4,297.2 L105.5,295.5 L107.5,295 L109.5,295.5 L111.6,297.2 L113.6,299.8 L115.7,303.3 L117.7,307.6 L119.7,312.5 L121.8,317.9 L123.8,323.6 L125.9,329.5 L127.9,335.3 L129.9,340.9 L132,346.3 L134,351.3 L136.1,355.9 L138.1,360 L140.1,363.6 L142.2,366.7 L144.2,369.4 L146.3,371.6 L148.3,373.5 L150.3,375 L152.4,376.2 L154.4,377.2 L156.5,377.9 L158.5,378.5 L160.5,378.9 L162.6,379.2 L164.6,379.4 L166.7,379.6 L168.7,379.7" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="50" y1="380" x2="165" y2="380" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="107.5" y1="380" x2="107.5" y2="295" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="107.5" y="410" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = 12.4°</text>
    <rect class="box-gray" x="190" y="200" width="135" height="230"/>
    <text x="257.5" y="230" class="lbl" text-anchor="middle" font-weight="700">2-буын</text>
    <path d="M196.3,380 L198.3,380 L200.4,380 L202.4,380 L204.5,380 L206.5,380 L208.5,379.9 L210.6,379.9 L212.6,379.8 L214.7,379.6 L216.7,379.4 L218.7,378.9 L220.8,378.3 L222.8,377.3 L224.9,375.8 L226.9,373.6 L228.9,370.7 L231,366.7 L233,361.6 L235.1,355.1 L237.1,347.3 L239.1,338 L241.2,327.5 L243.2,316.1 L245.3,304.2 L247.3,292.5 L249.3,281.5 L251.4,272.1 L253.4,264.8 L255.5,260.2 L257.5,258.6 L259.5,260.2 L261.6,264.8 L263.6,272.1 L265.7,281.5 L267.7,292.5 L269.7,304.2 L271.8,316.1 L273.8,327.5 L275.9,338 L277.9,347.3 L279.9,355.1 L282,361.6 L284,366.7 L286.1,370.7 L288.1,373.6 L290.1,375.8 L292.2,377.3 L294.2,378.3 L296.3,378.9 L298.3,379.4 L300.3,379.6 L302.4,379.8 L304.4,379.9 L306.5,379.9 L308.5,380 L310.5,380 L312.6,380 L314.6,380 L316.7,380 L318.7,380" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="200" y1="380" x2="315" y2="380" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="257.5" y1="380" x2="257.5" y2="258.6" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="257.5" y="410" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = −35.1°</text>
    <rect class="box-gray" x="340" y="200" width="135" height="230"/>
    <text x="407.5" y="230" class="lbl" text-anchor="middle" font-weight="700">3-буын</text>
    <path d="M346.3,377.9 L348.3,377.3 L350.4,376.7 L352.4,375.9 L354.5,375 L356.5,373.9 L358.5,372.7 L360.6,371.2 L362.6,369.6 L364.7,367.8 L366.7,365.7 L368.7,363.4 L370.8,360.9 L372.8,358.2 L374.9,355.3 L376.9,352.2 L378.9,349 L381,345.6 L383,342.2 L385.1,338.7 L387.1,335.3 L389.1,331.9 L391.2,328.7 L393.2,325.7 L395.3,323 L397.3,320.5 L399.3,318.5 L401.4,316.8 L403.4,315.6 L405.5,314.9 L407.5,314.6 L409.5,314.9 L411.6,315.6 L413.6,316.8 L415.7,318.5 L417.7,320.5 L419.7,323 L421.8,325.7 L423.8,328.7 L425.9,331.9 L427.9,335.3 L429.9,338.7 L432,342.2 L434,345.6 L436.1,349 L438.1,352.2 L440.1,355.3 L442.2,358.2 L444.2,360.9 L446.3,363.4 L448.3,365.7 L450.3,367.8 L452.4,369.6 L454.4,371.2 L456.5,372.7 L458.5,373.9 L460.5,375 L462.6,375.9 L464.6,376.7 L466.7,377.3 L468.7,377.9" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="350" y1="380" x2="465" y2="380" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="407.5" y1="380" x2="407.5" y2="314.6" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="407.5" y="410" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = 78.0°</text>
    <rect class="box-gray" x="490" y="200" width="135" height="230"/>
    <text x="557.5" y="230" class="lbl" text-anchor="middle" font-weight="700">4-буын</text>
    <path d="M496.3,379.9 L498.3,379.9 L500.4,379.8 L502.4,379.7 L504.5,379.6 L506.5,379.3 L508.5,379 L510.6,378.6 L512.6,378 L514.7,377.1 L516.7,376 L518.7,374.6 L520.8,372.8 L522.8,370.4 L524.9,367.6 L526.9,364.1 L528.9,360 L531,355.3 L533,349.8 L535.1,343.8 L537.1,337.3 L539.1,330.3 L541.2,323.1 L543.2,316 L545.3,309 L547.3,302.5 L549.3,296.8 L551.4,292.1 L553.4,288.5 L555.5,286.3 L557.5,285.6 L559.5,286.3 L561.6,288.5 L563.6,292.1 L565.7,296.8 L567.7,302.5 L569.7,309 L571.8,316 L573.8,323.1 L575.9,330.3 L577.9,337.3 L579.9,343.8 L582,349.8 L584,355.3 L586.1,360 L588.1,364.1 L590.1,367.6 L592.2,370.4 L594.2,372.8 L596.3,374.6 L598.3,376 L600.3,377.1 L602.4,378 L604.4,378.6 L606.5,379 L608.5,379.3 L610.5,379.6 L612.6,379.7 L614.6,379.8 L616.7,379.9 L618.7,379.9" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="500" y1="380" x2="615" y2="380" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="557.5" y1="380" x2="557.5" y2="285.6" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="557.5" y="410" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = 4.6°</text>
    <rect class="box-gray" x="640" y="200" width="135" height="230"/>
    <text x="707.5" y="230" class="lbl" text-anchor="middle" font-weight="700">5-буын</text>
    <path d="M646.3,379.3 L648.3,379.1 L650.4,378.8 L652.4,378.4 L654.5,377.9 L656.5,377.2 L658.5,376.4 L660.6,375.3 L662.6,374.1 L664.7,372.6 L666.7,370.8 L668.7,368.6 L670.8,366.2 L672.8,363.3 L674.9,360.1 L676.9,356.6 L678.9,352.7 L681,348.5 L683,344 L685.1,339.3 L687.1,334.6 L689.1,329.7 L691.2,325 L693.2,320.4 L695.3,316.2 L697.3,312.3 L699.3,309 L701.4,306.3 L703.4,304.4 L705.5,303.1 L707.5,302.7 L709.5,303.1 L711.6,304.4 L713.6,306.3 L715.7,309 L717.7,312.3 L719.7,316.2 L721.8,320.4 L723.8,325 L725.9,329.7 L727.9,334.6 L729.9,339.3 L732,344 L734,348.5 L736.1,352.7 L738.1,356.6 L740.1,360.1 L742.2,363.3 L744.2,366.2 L746.3,368.6 L748.3,370.8 L750.3,372.6 L752.4,374.1 L754.4,375.3 L756.5,376.4 L758.5,377.2 L760.5,377.9 L762.6,378.4 L764.6,378.8 L766.7,379.1 L768.7,379.3" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="650" y1="380" x2="765" y2="380" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="707.5" y1="380" x2="707.5" y2="302.7" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="707.5" y="410" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = −20.3°</text>
    <rect class="box-gray" x="790" y="200" width="135" height="230"/>
    <text x="857.5" y="230" class="lbl" text-anchor="middle" font-weight="700">қысқыш</text>
    <path d="M796.3,380 L798.3,380 L800.4,380 L802.4,379.9 L804.5,379.9 L806.5,379.8 L808.5,379.7 L810.6,379.5 L812.6,379.2 L814.7,378.7 L816.7,378.1 L818.7,377.2 L820.8,375.9 L822.8,374.2 L824.9,371.9 L826.9,368.9 L828.9,365.1 L831,360.5 L833,355 L835.1,348.4 L837.1,341 L839.1,332.9 L841.2,324.1 L843.2,315 L845.3,306 L847.3,297.3 L849.3,289.5 L851.4,282.9 L853.4,277.9 L855.5,274.8 L857.5,273.8 L859.5,274.8 L861.6,277.9 L863.6,282.9 L865.7,289.5 L867.7,297.3 L869.7,306 L871.8,315 L873.8,324.1 L875.9,332.9 L877.9,341 L879.9,348.4 L882,355 L884,360.5 L886.1,365.1 L888.1,368.9 L890.1,371.9 L892.2,374.2 L894.2,375.9 L896.3,377.2 L898.3,378.1 L900.3,378.7 L902.4,379.2 L904.4,379.5 L906.5,379.7 L908.5,379.8 L910.5,379.9 L912.6,379.9 L914.6,380 L916.7,380 L918.7,380" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="800" y1="380" x2="915" y2="380" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="857.5" y1="380" x2="857.5" y2="273.8" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="857.5" y="410" class="lbl" text-anchor="middle" font-weight="800" fill="#73B222">μ = 0.62</text>
    <text x="480" y="485" class="text" text-anchor="middle" font-weight="700">Әр координатаның өз шкаласында өз саны бар</text>
    <text x="480" y="513" class="small" text-anchor="middle">Бес буынның бұрышы және қысқыштың ашылу дәрежесі. Сандар шартты</text>
  </g>

  <g data-key="c7" data-only="1">
    <text x="480" y="50" class="lbl" text-anchor="middle" font-weight="700">Шығыстың екі түрі, ықтималдықты берудің екі тәсілі</text>
    <rect class="box-blue" x="60" y="80" width="400" height="370"/>
    <text x="260" y="116" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">Дискретті шығыс</text>
    <rect x="165" y="230" width="24" height="10" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1.2"/>
    <rect x="199" y="230" width="24" height="10" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1.2"/>
    <rect x="233" y="220" width="24" height="20" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1.2"/>
    <rect x="267" y="220" width="24" height="20" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1.2"/>
    <rect x="301" y="200" width="24" height="40" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1.2"/>
    <rect x="335" y="140" width="24" height="100" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1.2"/>
    <line x1="150" y1="240" x2="370" y2="240" stroke="#5E5850" stroke-width="1.3"/>
    <text x="90" y="290" class="lbl">• мәндерді санауға болады</text>
    <text x="90" y="326" class="lbl">• P(Y = k): әрқайсысының ықтималдығы</text>
    <text x="90" y="362" class="lbl">• ықтималдықтар қосындысы = 1</text>
    <text x="90" y="398" class="lbl">• жауап: argmax немесе жеребе</text>
    <rect class="box-green" x="500" y="80" width="400" height="370"/>
    <text x="700" y="116" class="text" text-anchor="middle" font-weight="800" fill="#73B222">Үздіксіз шығыс</text>
    <path d="M684,240 L684,162.5 L684.8,161.6 L685.6,160.7 L686.4,159.8 L687.2,159 L688,158.2 L688.8,157.4 L689.6,156.7 L690.4,156.1 L691.2,155.5 L692,154.9 L692.8,154.4 L693.6,154 L694.4,153.6 L695.2,153.2 L696,152.9 L696.8,152.7 L697.6,152.5 L698.4,152.3 L699.2,152.3 L700,152.2 L700.8,152.3 L701.6,152.3 L702.4,152.5 L703.2,152.7 L704,152.9 L704.8,153.2 L705.6,153.6 L706.4,154 L707.2,154.4 L708,154.9 L708.8,155.5 L709.6,156.1 L710.4,156.7 L711.2,157.4 L712,158.2 L712.8,159 L713.6,159.8 L714.4,160.7 L715.2,161.6 L716,162.5 L716,240 Z" fill="#73B222" fill-opacity="0.28"/>
    <path d="M594.4,239.6 L596.2,239.5 L597.9,239.5 L599.7,239.4 L601.4,239.2 L603.2,239.1 L605,238.9 L606.7,238.7 L608.5,238.5 L610.2,238.3 L612,238 L613.8,237.7 L615.5,237.3 L617.3,236.9 L619,236.4 L620.8,235.9 L622.6,235.3 L624.3,234.6 L626.1,233.9 L627.8,233.1 L629.6,232.2 L631.4,231.2 L633.1,230.1 L634.9,228.9 L636.6,227.6 L638.4,226.2 L640.2,224.7 L641.9,223.1 L643.7,221.3 L645.4,219.5 L647.2,217.5 L649,215.4 L650.7,213.2 L652.5,210.9 L654.2,208.4 L656,205.9 L657.8,203.3 L659.5,200.6 L661.3,197.8 L663,195 L664.8,192.1 L666.6,189.2 L668.3,186.2 L670.1,183.3 L671.8,180.4 L673.6,177.5 L675.4,174.7 L677.1,172 L678.9,169.4 L680.6,166.9 L682.4,164.6 L684.2,162.4 L685.9,160.3 L687.7,158.5 L689.4,156.9 L691.2,155.5 L693,154.3 L694.7,153.4 L696.5,152.8 L698.2,152.4 L700,152.2 L701.8,152.4 L703.5,152.8 L705.3,153.4 L707,154.3 L708.8,155.5 L710.6,156.9 L712.3,158.5 L714.1,160.3 L715.8,162.4 L717.6,164.6 L719.4,166.9 L721.1,169.4 L722.9,172 L724.6,174.7 L726.4,177.5 L728.2,180.4 L729.9,183.3 L731.7,186.2 L733.4,189.2 L735.2,192.1 L737,195 L738.7,197.8 L740.5,200.6 L742.2,203.3 L744,205.9 L745.8,208.4 L747.5,210.9 L749.3,213.2 L751,215.4 L752.8,217.5 L754.6,219.5 L756.3,221.3 L758.1,223.1 L759.8,224.7 L761.6,226.2 L763.4,227.6 L765.1,228.9 L766.9,230.1 L768.6,231.2 L770.4,232.2 L772.2,233.1 L773.9,233.9 L775.7,234.6 L777.4,235.3 L779.2,235.9 L781,236.4 L782.7,236.9 L784.5,237.3 L786.2,237.7 L788,238 L789.8,238.3 L791.5,238.5 L793.3,238.7 L795,238.9 L796.8,239.1 L798.6,239.2 L800.3,239.4 L802.1,239.5 L803.8,239.5 L805.6,239.6" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="590" y1="240" x2="810" y2="240" stroke="#5E5850" stroke-width="1.3"/>
    <text x="530" y="290" class="lbl">• мәндер аралықты толтырады</text>
    <text x="530" y="326" class="lbl">• p(y): ықтималдық тығыздығы</text>
    <text x="530" y="362" class="lbl">• қисық астындағы аудан = 1</text>
    <text x="530" y="398" class="lbl">• жауап: μ орталығы (кейде σ да)</text>
    <text x="480" y="500" class="text" text-anchor="middle" font-weight="700">Регрессия әдетте тек μ береді: «шығыстағы сан» деген осы</text>
    <text x="480" y="528" class="small" text-anchor="middle">Дискретті жағдайдағы қосынды үздіксіз жағдайда интегралға айналады</text>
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
    <div class="step-panel" data-on="c1" data-focus="c1">
      <div class="step-kicker">1-қадам · бой</div>
      <h4>Таныс кестеден бастаймыз</h4>
      <p>Ересектердің бойын 10 см-ден топтайық: ең жиі кездесетіні 160–170 см және 170–180 см, әрқайсысы 34%. Сүйектегідей кесте шықты, бағандардың қосындысы тағы да 1. Бірақ бойдың 10 см-лік себеттерге түсуі міндетті емес: оны қалағанша дәл өлшеуге болады.</p>
    </div>
    <div class="step-panel" data-on="c2" data-focus="c2">
      <div class="step-kicker">2-қадам · тарырақ бағандар</div>
      <h4>Себеттерді тарылтып, қисық аламыз</h4>
      <p>Ені 2 см себеттерді алайық. Енді әр бағанға азырақ адам түседі, сондықтан оның ықтималдығын енге бөліп, «1 см-ге келетін ықтималдықты» аламыз. Себеттер тар болған сайын төбелері тегіс қисыққа жақындайды. Осы p(y) қисығы ықтималдық тығыздығы деп аталады.</p>
    </div>
    <div class="step-panel" data-on="c3" data-focus="c3">
      <div class="step-kicker">3-қадам · аудан</div>
      <h4>Ықтималдық = биіктік емес, аудан</h4>
      <p>Бойдың 170 пен 175 см аралығында болу ықтималдығы осы аралықтағы қисық астының ауданына тең, шамамен 0.19. Ал дәл 172.4 см ықтималдығы нөлге тең: ені нөл аралықтың ауданы жоқ. Қисықтың 0.039 биіктігі ықтималдықты емес, «1 см-ге келетін» тығыздықты білдіреді.</p>
    </div>
    <div class="step-panel" data-on="c4" data-focus="c4">
      <div class="step-kicker">4-қадам · үй бағасы</div>
      <h4>Регрессия: модель бағаға қисық шығарады</h4>
      <p>Үйдің сипаттамасы бойынша модель баға үлестірімін шығарады: орталығы μ = 215 000 доллар, шашырауы σ ≈ 18 000 доллар. Шамамен 0.60 ықтималдықпен үй 200–230 мың $-ға сатылады. μ орталығы ең жақсы болжамды береді, σ модельдің оған қаншалықты сенімді екенін көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="c5" data-focus="c5">
      <div class="step-kicker">5-қадам · температура</div>
      <h4>Орталығы бірдей, сенімділігі әртүрлі</h4>
      <p>Ертеңгі және бір апта алдағы болжамның орталығы бірдей 23.7 °C, ал қисықтарының ені әртүрлі болуы мүмкін. Тар қисық (σ = 1.5) 22–25 °C аралығына 0.68, кеңі (σ = 4) тек 0.29 береді. Қисықтың ені модельдің сенімсіздігін көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="c6" data-focus="c6">
      <div class="step-kicker">6-қадам · робот</div>
      <h4>Үздіксіз шығыс вектор болуы мүмкін</h4>
      <p>Манипулятор саясаты камера кадры мен нұсқау бойынша бірден алты үздіксіз сан шығарады: бес буынның бұрышы және қысқыштың ашылу дәрежесі. Әрқайсысының өз орталығы бар өз қисығы бар. Шығыс вектор болады, бірақ оның әр координатасы үй бағасы сияқты құрылған.</p>
    </div>
    <div class="step-panel" data-on="c7" data-focus="c7">
      <div class="step-kicker">7-қадам · қорытынды</div>
      <h4>Дискретті және үздіксіз: ортағы мен айырмасы</h4>
      <p>Дискретті шығыс қосындысы 1 болатын ықтималдықтар кестесімен, үздіксіз шығыс ауданы 1 болатын тығыздық қисығымен беріледі. Іс жүзінде регрессиялық модель көбіне тек μ орталығын шығарады: «шығыстағы сан» ретінде біз соны көреміз.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

μ мен σ деген екі сан қисықты былай анықтайды. Модель температураны болжайды: μ орталығы оның ең жақсы болжамын, σ ені оған қаншалықты сенімді екенін көрсетеді. Боялған аудан температураның 22-ден 25 °C-қа дейін болу ықтималдығы.

<div class="ai-live" id="vmTemp">
  <div class="stage-figure">
<svg id="vmTempSvg" viewBox="0 0 900 340" role="img" aria-label="Температура болжамының қалыпты қисығы: жүгірткілер μ орталығын жылжытып, σ енін өзгертеді, 22-ден 25 градусқа дейінгі аралықтағы аудан қайта есептеледі">
  <g data-te="axes"></g>
  <g data-te="plot"></g>
  <g data-te="side"></g>
</svg>
  </div>
  <div class="ai-live-controls">
    <div class="ai-slider"><label for="vmTeMu">Орталығы μ <output id="vmTeMuOut">23.7 °C</output></label>
      <input id="vmTeMu" type="range" min="15" max="32" step="0.1" value="23.7"></div>
    <div class="ai-slider"><label for="vmTeSig">Ені σ <output id="vmTeSigOut">1.5 °C</output></label>
      <input id="vmTeSig" type="range" min="0.5" max="6" step="0.1" value="1.5"></div>
    <div class="ai-live-btns">
      <button type="button" data-te-preset="1.5">Ертеңге: σ = 1.5</button>
      <button type="button" data-te-preset="4">Бір аптаға: σ = 4</button>
    </div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker">Регрессия · екі саннан шыққан қисық</div>
      <h4></h4>
      <p></p>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('vmTemp');
  if (!root) return;
  var svg = root.querySelector('svg');
  var NS = 'http://www.w3.org/2000/svg';
  var F = 'Helvetica, Arial, sans-serif';
  var X0 = 10, X1 = 38, A = 22, B = 25, TOP = 0.85;
  var P = { l: 60, r: 600, t: 30, b: 290 };
  function el(name, attrs, parent, text) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (text !== undefined) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  function erf(x) {
    var s = x < 0 ? -1 : 1; x = Math.abs(x);
    var t = 1 / (1 + 0.3275911 * x);
    var y = 1 - (((((1.061405429 * t - 1.453152027) * t) + 1.421413741) * t - 0.284496736) * t + 0.254829592) * t * Math.exp(-x * x);
    return s * y;
  }
  function sx(v) { return P.l + (v - X0) / (X1 - X0) * (P.r - P.l); }
  function sy(v) { return P.b - v / TOP * (P.b - P.t); }

  var axes = svg.querySelector('[data-te="axes"]');
  [0, 0.2, 0.4, 0.6, 0.8].forEach(function (v) {
    el('line', { x1: P.l, y1: sy(v), x2: P.r, y2: sy(v), stroke: v ? '#ECECEC' : '#8E8A82', 'stroke-width': v ? 1 : 1.2 }, axes);
    el('text', { x: P.l - 8, y: sy(v) + 4, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, v.toFixed(1));
  });
  for (var x = X0; x <= X1; x += 4) {
    el('text', { x: sx(x), y: P.b + 18, 'font-size': 12, fill: '#5E5850', 'text-anchor': 'middle', 'font-family': F }, axes, x);
  }
  el('text', { x: P.r, y: P.b + 40, 'font-size': 13, fill: '#5E5850', 'text-anchor': 'end', 'font-family': F }, axes, 'температура, °C');
  el('text', { x: P.l, y: 20, 'font-size': 13, fill: '#5E5850', 'font-family': F }, axes, 'тығыздық p(t | x)');

  var plot = svg.querySelector('[data-te="plot"]');
  var shade = el('path', { fill: 'rgba(115,178,34,0.35)' }, plot);
  var curve = el('path', { fill: 'none', stroke: '#4E8A12', 'stroke-width': 3 }, plot);
  var muLine = el('line', { y1: P.t, y2: P.b, stroke: '#4E8A12', 'stroke-width': 1.5, 'stroke-dasharray': '5 4' }, plot);
  var sigLine = el('line', { stroke: '#C29E08', 'stroke-width': 3 }, plot);
  var sigLab = el('text', { 'font-size': 13, 'font-weight': 700, fill: '#8A6D00', 'text-anchor': 'middle', 'font-family': F }, plot, 'σ');
  [A, B].forEach(function (v) { el('line', { x1: sx(v), y1: P.t + 8, x2: sx(v), y2: P.b, stroke: '#8E8A82', 'stroke-width': 1.2, 'stroke-dasharray': '3 3' }, plot); });

  var side = svg.querySelector('[data-te="side"]');
  function t(y, s, attrs) {
    var at = { x: 630, y: y, 'font-size': 15, fill: '#111111', 'font-family': F };
    for (var k in attrs || {}) at[k] = attrs[k];
    return el('text', at, side, s);
  }
  var muT = t(52, '', { 'font-weight': 700, fill: '#4E8A12' });
  var sigT = t(80, '', { 'font-weight': 700, fill: '#8A6D00' });
  t(128, 'P(22 ≤ t ≤ 25)', { 'font-size': 14, fill: '#5E5850' });
  var pT = t(170, '', { 'font-size': 38, 'font-weight': 800, fill: '#4E8A12' });
  t(196, 'боялған аудан', { 'font-size': 13, fill: '#5E5850' });
  var peakT = t(240, '', { 'font-size': 14 });
  t(264, 'қисық астындағы бүкіл аудан = 1', { 'font-size': 13, fill: '#4E8A12', 'font-weight': 700 });

  var muIn = document.getElementById('vmTeMu'), sigIn = document.getElementById('vmTeSig');
  var titleEl = root.querySelector('.step-live h4');
  var textEl = root.querySelector('.step-live p');
  var mu = 23.7, sig = 1.5;

  function render() {
    function pdf(v) { return Math.exp(-0.5 * Math.pow((v - mu) / sig, 2)) / (sig * Math.sqrt(2 * Math.PI)); }
    function cdf(v) { return 0.5 * (1 + erf((v - mu) / (sig * Math.SQRT2))); }
    var d = '';
    for (var k = 0; k <= 280; k++) { var v = X0 + (X1 - X0) * k / 280; d += (k ? ' L' : 'M') + sx(v).toFixed(1) + ' ' + sy(pdf(v)).toFixed(1); }
    curve.setAttribute('d', d);
    var s = 'M' + sx(A) + ' ' + P.b;
    for (var j = 0; j <= 60; j++) { var u = A + (B - A) * j / 60; s += ' L' + sx(u).toFixed(1) + ' ' + sy(pdf(u)).toFixed(1); }
    shade.setAttribute('d', s + ' L' + sx(B) + ' ' + P.b + ' Z');
    muLine.setAttribute('x1', sx(mu)); muLine.setAttribute('x2', sx(mu));
    var hy = sy(pdf(mu + sig));
    sigLine.setAttribute('x1', sx(mu)); sigLine.setAttribute('x2', sx(mu + sig));
    sigLine.setAttribute('y1', hy); sigLine.setAttribute('y2', hy);
    sigLab.setAttribute('x', sx(mu + sig / 2)); sigLab.setAttribute('y', hy - 6);
    var p = cdf(B) - cdf(A), peak = 1 / (sig * Math.sqrt(2 * Math.PI));
    muT.textContent = 'μ = ' + mu.toFixed(1) + ' °C: болжам';
    sigT.textContent = 'σ = ' + sig.toFixed(1) + ' °C: шашырау';
    pT.textContent = p.toFixed(2);
    peakT.textContent = 'шың биіктігі 1 / (σ√2π) = ' + peak.toFixed(2);
    muIn.value = mu; sigIn.value = sig;
    document.getElementById('vmTeMuOut').textContent = mu.toFixed(1) + ' °C';
    document.getElementById('vmTeSigOut').textContent = sig.toFixed(1) + ' °C';
    titleEl.textContent = 'μ = ' + mu.toFixed(1) + ', σ = ' + sig.toFixed(1) + ': 22–25 °C үлесі ' + p.toFixed(2);
    textEl.textContent = 'μ = 23.7 және σ = 1.5 болғанда, ертеңгі болжамдағыдай, 22–25 °C аралығы ауданның 0.68 бөлігін алады. Орталығы сол, бірақ σ = 4 болса, ' +
      'бір апталық болжамдағыдай, сол аралық тек 0.29 алады. Қисық жайылып, шыңы төмендейді, ал бүкіл аудан 1-ге тең болып қалады: ' +
      'ықтималдық көрші температураларға жайылады. μ-ді жылжытсаңыз, болжам жылжиды, σ-ны жылжытсаңыз, модельдің сенімділігі өзгереді.';
  }
  muIn.addEventListener('input', function () { mu = +muIn.value; render(); });
  sigIn.addEventListener('input', function () { sig = +sigIn.value; render(); });
  Array.prototype.forEach.call(root.querySelectorAll('[data-te-preset]'), function (b) {
    b.addEventListener('click', function () { mu = 23.7; sig = +b.dataset.tePreset; render(); });
  });
  render();
})();
</script>

> **Үздіксіз шығыс кестемен емес, `p(y | x)` тығыздық қисығымен беріледі.** Ықтималдық тек мәндер аралығында болады, ал регрессияның «шығысындағы сан» осы қисықтың `μ` орталығына тең.

### 5.3. Мұғаліммен оқыту: классификация және регрессия

Енді мұғаліммен оқытудың екі негізгі есебін дәл атауға болады. Мұғаліммен оқытуда әр мысал жұптан тұрады: `x` кірісі және `y` дұрыс жауабы, модель `x` бойынша `y`-ті болжауды үйренеді. Есептердің айырмасы тек `y` түрінде:

- **Классификация**: `y` дискретті, 5.1-дегідей. Модель K класс бойынша ықтималдықтар векторын шығарады, ең ықтимал класс жауап болады. Класс екеу болса, бұл **бинарлық** классификация (спам / спам емес); көбірек болса, **көп класты** (суреттегі цифр). LLM-де келесі токенді болжау да көп класты классификацияға жатады, тек K сөздік өлшеміне тең.
- **Регрессия**: `y` үздіксіз, 5.2-дегідей. Модель сан, яғни үлестірімнің `μ` орталығын, кейде `σ` енімен бірге шығарады. Үй бағасы, ертеңгі температура, робот буындарының бұрыштары.

Екі модель де бір қағидамен үйренеді: дұрыс жауапты барынша ықтимал ету. Классификацияда бұл дұрыс кластың ықтималдығын көтеруді білдіреді, **кросс-энтропия** осыдан шығады. Регрессияда қисықтың `μ` орталығын дұрыс санға тарту керек, **орташа квадраттық қате**, MSE, осыдан шығады:

$$L_{\text{CE}} = -\log P(Y = y \mid x), \qquad L_{\text{MSE}} = (y - \mu)^2$$

Осы тармақталудан қадамдап өтейік: 1-бөлімдегі машиналық оқыту картасынан қорытынды кестеге дейін.

<div class="stage" id="stageSupervisedSplit" tabindex="0">
  <div class="stage-figure">
<svg id="mlSupervisedSplit" viewBox="0 0 960 540" role="img" aria-label="Классификация және регрессия: дұрыс жауаптың түріне қарай тармақталу">
  <style>
    #mlSupervisedSplit { font-family: Helvetica, Arial, sans-serif; }
    #mlSupervisedSplit .text { font-size: 16px; fill: #111111; }
    #mlSupervisedSplit .small { font-size: 13px; fill: #5E5850; }
    #mlSupervisedSplit .lbl { font-size: 15px; fill: #111111; }
    #mlSupervisedSplit .val { font-size: 13px; font-weight: 700; fill: #111111; }
    #mlSupervisedSplit .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    #mlSupervisedSplit .box-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.45; rx: 14; }
    #mlSupervisedSplit .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    #mlSupervisedSplit .box-red    { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.45; rx: 14; }
    #mlSupervisedSplit .box-gray   { fill: #F6F5F3; stroke: #5E5850; stroke-width: 1.3; rx: 14; }
    #mlSupervisedSplit .box-dark   { fill: #1b1d26; rx: 14; }
  </style>
  <defs>
    <marker id="ssArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
    <marker id="ssArrowY" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto-start-reverse">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#C29E08"/>
    </marker>
  </defs>

  <g data-key="s0" data-only="1">
    <rect class="box-dark" x="360" y="20" width="240" height="64"/>
    <text x="480" y="50" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">Машиналық оқыту</text>
    <text x="480" y="72" text-anchor="middle" font-size="13" fill="#c7c7d1">үйренудің үш жолы</text>
    <line x1="470" y1="84" x2="205" y2="140" stroke="#5E5850" stroke-width="2" marker-end="url(#ssArrow)"/>
    <g opacity="0.4">
    <line x1="480" y1="84" x2="480" y2="140" stroke="#5E5850" stroke-width="2" marker-end="url(#ssArrow)"/>
    <line x1="490" y1="84" x2="755" y2="140" stroke="#5E5850" stroke-width="2" marker-end="url(#ssArrow)"/>
    <rect class="box-blue" x="355" y="145" width="250" height="110"/>
    <text x="480" y="182" text-anchor="middle" class="text" font-weight="800" style="fill:#3576C0">Мұғалімсіз</text>
    <text x="480" y="204" text-anchor="middle" class="small">Unsupervised</text>
    <text x="480" y="234" text-anchor="middle" class="small" style="fill:#111111">жауап жоқ</text>
    <rect class="box-blue" x="640" y="145" width="250" height="110"/>
    <text x="765" y="182" text-anchor="middle" class="text" font-weight="800" style="fill:#3576C0">Нығайту арқылы</text>
    <text x="765" y="204" text-anchor="middle" class="small">Reinforcement</text>
    <text x="765" y="234" text-anchor="middle" class="small" style="fill:#111111">марапат не айыппұл</text>
    </g>
    <text x="622" y="290" text-anchor="middle" class="small">бұл тармақтар: бөлек мақалаларда</text>
    <rect class="box-blue" x="70" y="145" width="250" height="110" style="stroke-width:2.6"/>
    <text x="195" y="182" text-anchor="middle" class="text" font-weight="800" style="fill:#3576C0">Мұғаліммен</text>
    <text x="195" y="204" text-anchor="middle" class="small">Supervised</text>
    <text x="195" y="234" text-anchor="middle" class="small" style="fill:#111111">кіріс → жауап жұптарынан</text>
    <line x1="180" y1="255" x2="128" y2="326" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <line x1="210" y1="255" x2="362" y2="326" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <text x="128" y="290" text-anchor="end" class="small" font-weight="700" style="fill:#3576C0">y дискретті</text>
    <text x="300" y="290" class="small" font-weight="700" style="fill:#73B222">y үздіксіз</text>
    <rect class="box-blue" x="20" y="332" width="215" height="110"/>
    <text x="127" y="372" text-anchor="middle" class="text" font-weight="800" style="fill:#3576C0">Классификация</text>
    <text x="127" y="396" text-anchor="middle" class="small">Classification</text>
    <text x="127" y="422" text-anchor="middle" class="small" style="fill:#111111">спам, цифр, токен</text>
    <rect class="box-green" x="255" y="332" width="215" height="110"/>
    <text x="362" y="372" text-anchor="middle" class="text" font-weight="800" style="fill:#73B222">Регрессия</text>
    <text x="362" y="396" text-anchor="middle" class="small">Regression</text>
    <text x="362" y="422" text-anchor="middle" class="small" style="fill:#111111">баға, температура, бұрыштар</text>
    <text x="480" y="495" class="text" text-anchor="middle" font-weight="700">Мұғаліммен оқытудың ішінде тағы бір тармақталу бар: дұрыс y жауабының түріне қарай</text>
    <text x="480" y="523" class="small" text-anchor="middle">1-бөлімдегі карта, енді мұғаліммен оқытудың тармақтарымен</text>
  </g>

  <g data-key="s1" data-only="1">
    <text x="480" y="50" class="lbl" text-anchor="middle" font-weight="700">Мұғаліммен оқыту: әр мысалдың дұрыс y жауабы бар</text>
    <text x="295" y="88" class="small" text-anchor="middle" font-weight="700">кіріс x</text>
    <text x="680" y="88" class="small" text-anchor="middle" font-weight="700">дұрыс жауап y</text>
    <rect class="box-blue" x="120" y="100" width="350" height="44" style="rx:10"/>
    <text x="140" y="128" class="lbl">«Сіз iPhone ұтып алдыңыз!» хаты</text>
    <line x1="476" y1="122" x2="514" y2="122" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-gray" x="520" y="100" width="320" height="44" style="rx:10"/>
    <text x="680" y="128" class="lbl" text-anchor="middle" font-weight="700">спам</text>
    <rect class="box-blue" x="120" y="158" width="350" height="44" style="rx:10"/>
    <text x="140" y="186" class="lbl">қолжазба цифрдың суреті</text>
    <line x1="476" y1="180" x2="514" y2="180" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-gray" x="520" y="158" width="320" height="44" style="rx:10"/>
    <text x="680" y="186" class="lbl" text-anchor="middle" font-weight="700">7</text>
    <rect class="box-blue" x="120" y="216" width="350" height="44" style="rx:10"/>
    <text x="140" y="244" class="lbl">«Мысық кілемде …»</text>
    <line x1="476" y1="238" x2="514" y2="238" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-gray" x="520" y="216" width="320" height="44" style="rx:10"/>
    <text x="680" y="244" class="lbl" text-anchor="middle" font-weight="700">отыр</text>
    <rect class="box-blue" x="120" y="274" width="350" height="44" style="rx:10"/>
    <text x="140" y="302" class="lbl" style="font-size:84%">үй: ауданы, маңайы, жылы</text>
    <line x1="476" y1="296" x2="514" y2="296" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-gray" x="520" y="274" width="320" height="44" style="rx:10"/>
    <text x="680" y="302" class="lbl" text-anchor="middle" font-weight="700">215 000 $</text>
    <rect class="box-blue" x="120" y="332" width="350" height="44" style="rx:10"/>
    <text x="140" y="360" class="lbl" style="font-size:84%">ертеңгі ауа райы болжамы</text>
    <line x1="476" y1="354" x2="514" y2="354" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-gray" x="520" y="332" width="320" height="44" style="rx:10"/>
    <text x="680" y="360" class="lbl" text-anchor="middle" font-weight="700">23.7 °C</text>
    <rect class="box-blue" x="120" y="390" width="350" height="44" style="rx:10"/>
    <text x="140" y="418" class="lbl">камера кадры + роботқа команда</text>
    <line x1="476" y1="412" x2="514" y2="412" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-gray" x="520" y="390" width="320" height="44" style="rx:10"/>
    <text x="680" y="418" class="lbl" text-anchor="middle" font-weight="700">12.4°, −35.1°, 78.0°, …</text>
    <text x="480" y="490" class="text" text-anchor="middle" font-weight="700">Модель x бойынша y-ті болжауды үйренеді. Бірақ бұл y қандай түрге жатады?</text>
    <text x="480" y="518" class="small" text-anchor="middle">Соңғы қабат, шығын функциясы және жауапты алу тәсілі осы сұрақтың жауабына байланысты</text>
  </g>

  <g data-key="s2" data-only="1">
    <rect class="box-yellow" x="330" y="50" width="300" height="60"/>
    <text x="480" y="78" class="text" text-anchor="middle" font-weight="800" style="fill:#C29E08">дұрыс y жауабының түрі</text>
    <text x="480" y="99" class="small" text-anchor="middle">дискретті ме, үздіксіз бе?</text>
    <line x1="400" y1="114" x2="260" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <line x1="560" y1="114" x2="700" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-blue" x="40" y="170" width="420" height="270"/>
    <text x="250" y="206" class="text" text-anchor="middle" font-weight="800" style="fill:#3576C0">дискретті y → классификация</text>
    <text x="250" y="230" class="small" text-anchor="middle">үлестірім: ықтималдықтар кестесі, 5.1-дегідей</text>
    <rect class="box-green" x="500" y="170" width="420" height="270"/>
    <text x="710" y="206" class="text" text-anchor="middle" font-weight="800" style="fill:#73B222">үздіксіз y → регрессия</text>
    <text x="710" y="230" class="small" text-anchor="middle">үлестірім: тығыздық қисығы, 5.2-дегідей</text>
    <rect x="80" y="256" width="340" height="42" rx="10" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/>
    <text x="250" y="283" class="lbl" text-anchor="middle">хат → спам / спам емес</text>
    <rect x="80" y="314" width="340" height="42" rx="10" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/>
    <text x="250" y="341" class="lbl" text-anchor="middle">сурет → 0–9 цифры</text>
    <rect x="80" y="372" width="340" height="42" rx="10" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/>
    <text x="250" y="399" class="lbl" text-anchor="middle">мәтін → келесі токен</text>
    <rect x="540" y="256" width="340" height="42" rx="10" fill="#ffffff" stroke="#73B222" stroke-width="1.2"/>
    <text x="710" y="283" class="lbl" text-anchor="middle">үй → баға</text>
    <rect x="540" y="314" width="340" height="42" rx="10" fill="#ffffff" stroke="#73B222" stroke-width="1.2"/>
    <text x="710" y="341" class="lbl" text-anchor="middle">ауа райы → температура</text>
    <rect x="540" y="372" width="340" height="42" rx="10" fill="#ffffff" stroke="#73B222" stroke-width="1.2"/>
    <text x="710" y="399" class="lbl" text-anchor="middle">кадр → буын бұрыштары</text>
    <text x="480" y="495" class="text" text-anchor="middle" font-weight="700">Есепті кіріс емес, біз болжайтын нәрсе анықтайды</text>
    <text x="480" y="523" class="small" text-anchor="middle">Кірісте сурет классификацияда да (қай цифр), регрессияда да (буын бұрыштары) болады</text>
  </g>

  <g data-key="s3" data-only="1">
    <text x="480" y="50" class="lbl" text-anchor="middle" font-weight="700">Классификация: K саннан ықтималдықтарға және класқа</text>
    <rect class="box-dark" x="30" y="115" width="120" height="90"/>
    <text x="90" y="166" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">модель</text>
    <line x1="156" y1="160" x2="192" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-yellow" x="200" y="115" width="160" height="90"/>
    <text x="280" y="150" class="lbl" text-anchor="middle" font-weight="700">K сан z</text>
    <text x="280" y="176" class="small" text-anchor="middle">4.2, 1.5, 1.1, …</text>
    <line x1="366" y1="160" x2="402" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-yellow" x="410" y="130" width="110" height="60"/>
    <text x="465" y="166" class="lbl" text-anchor="middle" font-weight="800" style="fill:#C29E08">softmax</text>
    <line x1="526" y1="160" x2="562" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect x="576" y="198.5" width="12" height="1.5" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="592" y="194.6" width="12" height="5.4" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="608" y="198.2" width="12" height="1.8" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="624" y="198.5" width="12" height="1.5" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="640" y="198.5" width="12" height="1.5" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="656" y="198.5" width="12" height="1.5" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="672" y="198.5" width="12" height="1.5" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="688" y="122.6" width="12" height="77.4" fill="#73B222" fill-opacity="0.3" stroke="#73B222" stroke-width="1"/>
    <rect x="704" y="198.5" width="12" height="1.5" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <rect x="720" y="196.4" width="12" height="3.6" fill="#3576C0" fill-opacity="0.3" stroke="#3576C0" stroke-width="1"/>
    <line x1="570" y1="200" x2="738" y2="200" stroke="#5E5850" stroke-width="1.3"/>
    <text x="654" y="220" class="small" text-anchor="middle">P(7) = 0.86</text>
    <line x1="746" y1="160" x2="810" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <text x="778" y="150" class="small" text-anchor="middle" font-weight="700" style="fill:#C29E08">argmax</text>
    <rect class="box-green" x="818" y="125" width="112" height="70"/>
    <text x="874" y="169" text-anchor="middle" font-size="24" font-weight="800" fill="#73B222">«7»</text>
    <rect class="box-blue" x="60" y="270" width="260" height="130"/>
    <text x="190" y="304" class="lbl" text-anchor="middle" font-weight="700" style="fill:#3576C0">бинарлық</text>
    <text x="190" y="338" text-anchor="middle" font-size="22" font-weight="800" fill="#111111">K = 2</text>
    <text x="190" y="372" class="small" text-anchor="middle">спам / спам емес</text>
    <rect class="box-blue" x="350" y="270" width="260" height="130"/>
    <text x="480" y="304" class="lbl" text-anchor="middle" font-weight="700" style="fill:#3576C0">көп класты</text>
    <text x="480" y="338" text-anchor="middle" font-size="22" font-weight="800" fill="#111111">K = 10</text>
    <text x="480" y="372" class="small" text-anchor="middle">0–9 цифры</text>
    <rect class="box-blue" x="640" y="270" width="260" height="130"/>
    <text x="770" y="304" class="lbl" text-anchor="middle" font-weight="700" style="fill:#3576C0">көп класты</text>
    <text x="770" y="338" text-anchor="middle" font-size="22" font-weight="800" fill="#111111">K ≈ 50 000</text>
    <text x="770" y="372" class="small" text-anchor="middle">LLM-дегі келесі токен</text>
    <text x="480" y="460" class="text" text-anchor="middle" font-weight="700">Классификатор 5.1-дегі ықтималдықтар векторын шығарады, ең ықтимал класс жауап болады</text>
    <text x="480" y="488" class="small" text-anchor="middle">LLM де классификатор, тек кластарының саны сөздіктегі токендер санындай</text>
  </g>

  <g data-key="s4" data-only="1">
    <text x="480" y="50" class="lbl" text-anchor="middle" font-weight="700">Регрессия: соңғы қабат бірден сан, қисықтың орталығын шығарады</text>
    <rect class="box-dark" x="30" y="115" width="120" height="90"/>
    <text x="90" y="166" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">модель</text>
    <line x1="156" y1="160" x2="192" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <rect class="box-yellow" x="200" y="115" width="200" height="90"/>
    <text x="300" y="150" class="lbl" text-anchor="middle" font-weight="700">μ = 215 000 $</text>
    <text x="300" y="176" class="small" text-anchor="middle">кейде σ = 18 000 $ те</text>
    <line x1="406" y1="160" x2="442" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <path d="M576,200 L576,140 L577.2,139 L578.4,137.9 L579.6,136.9 L580.8,136 L582,135.1 L583.2,134.3 L584.4,133.4 L585.6,132.7 L586.8,132 L588,131.4 L589.2,130.8 L590.4,130.2 L591.6,129.8 L592.8,129.3 L594,129 L595.2,128.7 L596.4,128.5 L597.6,128.3 L598.8,128.2 L600,128.2 L601.2,128.2 L602.4,128.3 L603.6,128.5 L604.8,128.7 L606,129 L607.2,129.3 L608.4,129.8 L609.6,130.2 L610.8,130.8 L612,131.4 L613.2,132 L614.4,132.7 L615.6,133.4 L616.8,134.3 L618,135.1 L619.2,136 L620.4,136.9 L621.6,137.9 L622.8,139 L624,140 L624,200 Z" fill="#73B222" fill-opacity="0.22"/>
    <path d="M464,199.8 L466.3,199.7 L468.5,199.7 L470.8,199.6 L473.1,199.5 L475.3,199.4 L477.6,199.3 L479.9,199.2 L482.1,199.1 L484.4,198.9 L486.7,198.7 L488.9,198.5 L491.2,198.2 L493.5,197.9 L495.7,197.6 L498,197.2 L500.3,196.8 L502.5,196.3 L504.8,195.8 L507.1,195.2 L509.3,194.5 L511.6,193.8 L513.9,192.9 L516.1,192 L518.4,191 L520.7,190 L522.9,188.8 L525.2,187.5 L527.5,186.1 L529.7,184.7 L532,183.1 L534.3,181.4 L536.5,179.6 L538.8,177.7 L541.1,175.7 L543.3,173.7 L545.6,171.5 L547.9,169.3 L550.1,167 L552.4,164.6 L554.7,162.2 L556.9,159.8 L559.2,157.3 L561.5,154.8 L563.7,152.4 L566,150 L568.3,147.6 L570.5,145.3 L572.8,143 L575.1,140.9 L577.3,138.8 L579.6,136.9 L581.9,135.2 L584.1,133.6 L586.4,132.2 L588.7,131 L590.9,130 L593.2,129.2 L595.5,128.7 L597.7,128.3 L600,128.2 L602.3,128.3 L604.5,128.7 L606.8,129.2 L609.1,130 L611.3,131 L613.6,132.2 L615.9,133.6 L618.1,135.2 L620.4,136.9 L622.7,138.8 L624.9,140.9 L627.2,143 L629.5,145.3 L631.7,147.6 L634,150 L636.3,152.4 L638.5,154.8 L640.8,157.3 L643.1,159.8 L645.3,162.2 L647.6,164.6 L649.9,167 L652.1,169.3 L654.4,171.5 L656.7,173.7 L658.9,175.7 L661.2,177.7 L663.5,179.6 L665.7,181.4 L668,183.1 L670.3,184.7 L672.5,186.1 L674.8,187.5 L677.1,188.8 L679.3,190 L681.6,191 L683.9,192 L686.1,192.9 L688.4,193.8 L690.7,194.5 L692.9,195.2 L695.2,195.8 L697.5,196.3 L699.7,196.8 L702,197.2 L704.3,197.6 L706.5,197.9 L708.8,198.2 L711.1,198.5 L713.3,198.7 L715.6,198.9 L717.9,199.1 L720.1,199.2 L722.4,199.3 L724.7,199.4 L726.9,199.5 L729.2,199.6 L731.5,199.7 L733.7,199.7 L736,199.8" fill="none" stroke="#73B222" stroke-width="2.5"/>
    <line x1="456" y1="200" x2="744" y2="200" stroke="#5E5850" stroke-width="1.3"/>
    <line x1="600" y1="200" x2="600" y2="128.2" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/>
    <text x="600" y="220" class="small" text-anchor="middle">5.2-дегі p(баға | үй)</text>
    <line x1="752" y1="160" x2="810" y2="160" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ssArrow)"/>
    <text x="781" y="150" class="small" text-anchor="middle" font-weight="700" style="fill:#C29E08">μ аламыз</text>
    <rect class="box-green" x="818" y="125" width="112" height="70"/>
    <text x="874" y="167" text-anchor="middle" font-size="18" font-weight="800" fill="#73B222">215 000 $</text>
    <rect class="box-green" x="60" y="270" width="260" height="130"/>
    <text x="190" y="304" class="lbl" text-anchor="middle" font-weight="700" style="fill:#73B222">бір сан</text>
    <text x="190" y="338" text-anchor="middle" font-size="20" font-weight="800" fill="#111111">үй бағасы</text>
    <text x="190" y="372" class="small" text-anchor="middle">215 000 $</text>
    <rect class="box-green" x="350" y="270" width="260" height="130"/>
    <text x="480" y="304" class="lbl" text-anchor="middle" font-weight="700" style="fill:#73B222">сан + сенімділік</text>
    <text x="480" y="338" text-anchor="middle" font-size="20" font-weight="800" fill="#111111">температура</text>
    <text x="480" y="372" class="small" text-anchor="middle">23.7 °C, σ = 1.5</text>
    <rect class="box-green" x="640" y="270" width="260" height="130"/>
    <text x="770" y="304" class="lbl" text-anchor="middle" font-weight="700" style="fill:#73B222">сандар векторы</text>
    <text x="770" y="338" text-anchor="middle" font-size="20" font-weight="800" fill="#111111">буын бұрыштары</text>
    <text x="770" y="372" class="small" text-anchor="middle">12.4°, −35.1°, …</text>
    <text x="480" y="460" class="text" text-anchor="middle" font-weight="700">Регрессия 5.2-дегі қисықтың μ орталығын шығарады, softmax жоқ</text>
    <text x="480" y="488" class="small" text-anchor="middle">Модель σ-ны да берсе, болжамды да, оған қаншалықты сенуге болатынын да білеміз</text>
  </g>

  <g data-key="s5" data-only="1">
    <text x="480" y="50" class="lbl" text-anchor="middle" font-weight="700">Қалай үйренеді: дұрыс жауапты ықтималырақ ету</text>
    <rect class="box-blue" x="40" y="80" width="420" height="340"/>
    <text x="250" y="114" class="text" text-anchor="middle" font-weight="800" style="fill:#3576C0">классификация: кросс-энтропия</text>
    <text x="250" y="152" text-anchor="middle" font-size="19" font-weight="700" fill="#111111">L = −log P(дұрыс класс)</text>
    <text x="250" y="180" class="small" text-anchor="middle">дұрыс жауап: «7»</text>
    <text x="70" y="230" class="lbl">P(7) = 0.86</text>
    <rect x="180" y="214" width="154.8" height="22" fill="#73B222" fill-opacity="0.3" stroke="#73B222" stroke-width="1.2"/>
    <text x="370" y="230" class="lbl" font-weight="800" style="fill:#73B222">L = 0.15</text>
    <text x="70" y="260" class="small">модель сенімді әрі дұрыс</text>
    <text x="70" y="330" class="lbl">P(7) = 0.05</text>
    <rect x="180" y="314" width="9" height="22" fill="#C30B0A" fill-opacity="0.3" stroke="#C30B0A" stroke-width="1.2"/>
    <text x="370" y="330" class="lbl" font-weight="800" style="fill:#C30B0A">L = 3.00</text>
    <text x="70" y="360" class="small">модель дұрыс класты жоққа шығаруға жақын</text>
    <rect class="box-green" x="500" y="80" width="420" height="340"/>
    <text x="710" y="114" class="text" text-anchor="middle" font-weight="800" style="fill:#73B222">регрессия: орташа квадраттық қате</text>
    <text x="710" y="152" text-anchor="middle" font-size="19" font-weight="700" fill="#111111">L = (y − μ)²</text>
    <text x="710" y="180" class="small" text-anchor="middle">дұрыс жауап: y = 230 мың $</text>
    <line x1="540" y1="228" x2="880" y2="228" stroke="#5E5850" stroke-width="1.3"/>
    <circle cx="855" cy="228" r="6" fill="#111111"/>
    <circle cx="787.5" cy="228" r="6" fill="#73B222"/>
    <text x="787.5" y="216" class="small" text-anchor="middle" font-weight="700" style="fill:#73B222">μ = 215</text>
    <text x="855" y="216" class="small" text-anchor="middle" font-weight="700" style="fill:#111111">y = 230</text>
    <text x="540" y="260" class="lbl" font-weight="800" style="fill:#73B222">L = 225</text>
    <text x="540" y="282" class="small">қате 15 мың $</text>
    <line x1="540" y1="328" x2="880" y2="328" stroke="#5E5850" stroke-width="1.3"/>
    <circle cx="855" cy="328" r="6" fill="#111111"/>
    <circle cx="630" cy="328" r="6" fill="#C30B0A"/>
    <text x="630" y="316" class="small" text-anchor="middle" font-weight="700" style="fill:#C30B0A">μ = 180</text>
    <text x="855" y="316" class="small" text-anchor="middle" font-weight="700" style="fill:#111111">y = 230</text>
    <text x="540" y="360" class="lbl" font-weight="800" style="fill:#C30B0A">L = 2 500</text>
    <text x="540" y="382" class="small">50 мың $ қатенің айыппұлы 11 есе үлкен</text>
    <text x="480" y="470" class="text" text-anchor="middle" font-weight="700">Кросс-энтропия дұрыс кластың ықтималдығын көтереді, MSE μ-ді дұрыс санға тартады</text>
    <text x="480" y="498" class="small" text-anchor="middle">Бағалар мың доллармен. Сандар шартты</text>
  </g>

  <g data-key="s6" data-only="1">
    <text x="480" y="45" class="lbl" text-anchor="middle" font-weight="700">Есептің түрін y-ті сипаттағанда өзіміз таңдаймыз</text>
    <text x="120" y="88" class="lbl" font-weight="700" style="fill:#73B222">регрессия: жасты санмен болжаймыз</text>
    <rect x="120" y="122" width="720" height="26" rx="6" fill="#F0FAF0" stroke="#73B222" stroke-width="1.3"/>
    <line x1="120" y1="148" x2="120" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="120" y="172" class="small" text-anchor="middle">0</text>
    <line x1="200" y1="148" x2="200" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="200" y="172" class="small" text-anchor="middle">10</text>
    <line x1="280" y1="148" x2="280" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="280" y="172" class="small" text-anchor="middle">20</text>
    <line x1="360" y1="148" x2="360" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="360" y="172" class="small" text-anchor="middle">30</text>
    <line x1="440" y1="148" x2="440" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="440" y="172" class="small" text-anchor="middle">40</text>
    <line x1="520" y1="148" x2="520" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="520" y="172" class="small" text-anchor="middle">50</text>
    <line x1="600" y1="148" x2="600" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="600" y="172" class="small" text-anchor="middle">60</text>
    <line x1="680" y1="148" x2="680" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="680" y="172" class="small" text-anchor="middle">70</text>
    <line x1="760" y1="148" x2="760" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="760" y="172" class="small" text-anchor="middle">80</text>
    <line x1="840" y1="148" x2="840" y2="155" stroke="#5E5850" stroke-width="1.3"/>
    <text x="840" y="172" class="small" text-anchor="middle">90</text>
    <text x="862" y="172" class="small">жас</text>
    <polygon points="396.8,120 389.8,106 403.8,106" fill="#73B222"/>
    <line x1="396.8" y1="122" x2="396.8" y2="148" stroke="#73B222" stroke-width="2"/>
    <text x="408.8" y="117" class="lbl" font-weight="800" style="fill:#73B222">μ = 34.6 жас</text>
    <text x="120" y="222" class="lbl" font-weight="700" style="fill:#3576C0">классификация: жас тобын болжаймыз</text>
    <rect x="120" y="240" width="144" height="40" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.3"/>
    <text x="192" y="265" class="lbl" text-anchor="middle" font-weight="700" style="fill:#3576C0">бала</text>
    <text x="192" y="302" class="small" text-anchor="middle">P = 0.02</text>
    <rect x="264" y="240" width="376" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/>
    <text x="452" y="265" class="lbl" text-anchor="middle" font-weight="700" style="fill:#73B222">ересек</text>
    <text x="452" y="302" class="small" text-anchor="middle">P = 0.95</text>
    <rect x="640" y="240" width="200" height="40" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.3"/>
    <text x="740" y="265" class="lbl" text-anchor="middle" font-weight="700" style="fill:#3576C0">қарт</text>
    <text x="740" y="302" class="small" text-anchor="middle">P = 0.03</text>
    <rect class="box-gray" x="60" y="340" width="840" height="100"/>
    <text x="480" y="372" class="lbl" text-anchor="middle" font-weight="700">Керісінше де болады: робототехникада үздіксізді дискреттіге айналдырады</text>
    <text x="480" y="398" class="small" style="fill:#111111" text-anchor="middle">RT-2-де робот әрекетінің әр координатасы 256 себетке бөлінеді,</text>
    <text x="480" y="420" class="small" style="fill:#111111" text-anchor="middle">себет нөмірі токен ретінде болжанады: регрессия классификация болып шешіледі</text>
    <text x="480" y="490" class="text" text-anchor="middle" font-weight="700">Алдымен y-ті қалай сипаттауды шешеміз, кейін соңғы қабат пен шығынды таңдаймыз</text>
  </g>

  <g data-key="s7" data-only="1">
    <text x="480" y="45" class="lbl" text-anchor="middle" font-weight="700">Классификация мен регрессия қатар</text>
    <rect x="300" y="64" width="300" height="40" rx="10" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.3"/>
    <text x="450" y="90" class="text" text-anchor="middle" font-weight="800" style="fill:#3576C0">классификация</text>
    <rect x="620" y="64" width="300" height="40" rx="10" fill="#F0FAF0" stroke="#73B222" stroke-width="1.3"/>
    <text x="770" y="90" class="text" text-anchor="middle" font-weight="800" style="fill:#73B222">регрессия</text>
    <rect x="40" y="116" width="880" height="48" rx="8" fill="#F6F5F3"/>
    <text x="60" y="146" class="lbl" font-weight="700">дұрыс жауап y</text>
    <text x="450" y="146" class="lbl" text-anchor="middle">дискретті: K-ның бірі</text>
    <text x="770" y="146" class="lbl" text-anchor="middle">үздіксіз: сан не вектор</text>
    <text x="60" y="198" class="lbl" font-weight="700">үлестірім</text>
    <text x="450" y="198" class="lbl" text-anchor="middle" style="font-size:78%">ықтималдықтар, қосынды = 1</text>
    <text x="770" y="198" class="lbl" text-anchor="middle">тығыздық, аудан = 1</text>
    <rect x="40" y="220" width="880" height="48" rx="8" fill="#F6F5F3"/>
    <text x="60" y="250" class="lbl" font-weight="700">соңғы қабат</text>
    <text x="450" y="250" class="lbl" text-anchor="middle">K сан → softmax</text>
    <text x="770" y="250" class="lbl" text-anchor="middle">μ (кейде σ да)</text>
    <text x="60" y="302" class="lbl" font-weight="700">жауапты қалай алады</text>
    <text x="450" y="302" class="lbl" text-anchor="middle">argmax не іріктеу</text>
    <text x="770" y="302" class="lbl" text-anchor="middle">μ алу</text>
    <rect x="40" y="324" width="880" height="48" rx="8" fill="#F6F5F3"/>
    <text x="60" y="354" class="lbl" font-weight="700">шығын функциясы</text>
    <text x="450" y="354" class="lbl" text-anchor="middle">кросс-энтропия</text>
    <text x="770" y="354" class="lbl" text-anchor="middle">MSE</text>
    <text x="60" y="406" class="lbl" font-weight="700">мысалдар</text>
    <text x="450" y="406" class="lbl" text-anchor="middle">спам, цифр, токен</text>
    <text x="770" y="406" class="lbl" text-anchor="middle">баға, температура, бұрыштар</text>
    <text x="480" y="470" class="text" text-anchor="middle" font-weight="700">Кестедегінің бәрі бір жолдан, y түрінен шығады</text>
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
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">1-қадам · карта</div>
      <h4>1-бөлімдегі картаны еске түсірейік</h4>
      <p>1-бөлімде машиналық оқытуды үш салаға бөлдік: мұғаліммен, мұғалімсіз және нығайту арқылы. Енді бірінші тармақтың ішіне үңілейік. Мұғаліммен оқытуда дұрыс y жауаптары бар, солардың түріне қарай ол тағы екі есепке бөлінеді: дискретті y классификацияны, үздіксіз y регрессияны береді.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">2-қадам · деректер</div>
      <h4>Мұғаліммен оқыту: (x, y) жұптары</h4>
      <p>Мұғаліммен оқытуда әр мысалдың x кірісі және дұрыс y жауабы бар. Хат пен «спам» белгілемесі, үй мен оның бағасы, камера кадры мен робот өтуі керек буын бұрыштары. Модель x бойынша y-ті болжауды үйренеді. Ең алдымен мынаны сұраған жөн: бұл y қандай түрге жатады?</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">3-қадам · тармақталу</div>
      <h4>y түрі есептерді екі топқа бөледі</h4>
      <p>Егер y дискретті болса (спам, цифр, токен), бұл классификация. Үздіксіз болса (баға, температура, бұрыштар), бұл регрессия. Кірістің бұған қатысы жоқ. Сурет классификацияда да (қай цифр), регрессияда да (буындарды қайда бұру керек) болады.</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">4-қадам · классификация</div>
      <h4>Классификация: K сан → softmax → класс</h4>
      <p>Соңғы қабат кез келген K сан шығарады, softmax оларды 5.1-дегі ықтималдықтар векторына айналдырады, ал argmax ең ықтимал класты алады. K = 2 болса, классификация бинарлық, K > 2 болса, көп класты. Келесі токенді болжау да классификацияға жатады, тек K сөздік өлшеміне тең.</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">5-қадам · регрессия</div>
      <h4>Регрессия: соңғы қабат бірден μ шығарады</h4>
      <p>Мұнда softmax керек емес: соңғы қабат санның өзін, 5.2-дегі қисықтың μ орталығын береді. Кейде модель σ-ны да шығарады, сонда болжамды да, оған қаншалықты сенуге болатынын да білеміз. Шығыс баға сияқты бір сан немесе буын бұрыштары сияқты вектор болуы мүмкін.</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">6-қадам · оқыту</div>
      <h4>Шығын: дұрыс жауап ықтималырақ болуы керек</h4>
      <p>Кросс-энтропия дұрыс класс ықтималдығының төмендігі үшін айыппұл салады: P(7) = 0.86 болса, шығын 0.15, P(7) = 0.05 болса, 3.00-ге жетеді. MSE μ-ден дұрыс санға дейінгі қашықтық үшін айыппұл салады: 15 мың доллар қате 225, ал 50 мың доллар қате 2 500 береді. Идея біреу: дұрыс жауапты ықтималырақ ету.</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">7-қадам · шекара</div>
      <h4>Бір шама, екі қойылым</h4>
      <p>Жасты санмен (регрессия) немесе «бала / ересек / қарт» тобымен (классификация) болжауға болады. Робототехникада керісінше де болады: RT-2-де үздіксіз әрекеттерді 256 себетке бөліп, токендер ретінде болжайды. Есептің түрін y-ті қалай сипаттауды шешкенде өзіміз таңдаймыз.</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">8-қадам · қорытынды</div>
      <h4>Бәрі y түрінен шығады</h4>
      <p>Классификация: дискретті y, ықтималдықтар векторы, softmax, argmax, кросс-энтропия. Регрессия: үздіксіз y, μ орталығы, softmax-сыз сан, MSE. y түрін анықтасақ болды, кестенің қалған жолдары өздігінен толады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

MSE мен ықтималдықтардың байланысы кездейсоқ емес. Шығыста ені `σ` бекітілген гаусс қисығы тұрса, `−log p(y | x)` константаға дейінгі дәлдікпен `(y − μ)² / 2σ²` өрнегіне тең. MSE-ні минимумға түсіргенде біз дұрыс жауап ең ықтимал болатын `μ` орталығын іздейміз. Кросс-энтропия кластар үшін дәл соны істейді.

> **Классификацияда `y` дискретті, шығыста ықтималдықтар векторы тұрады, регрессияда `y` үздіксіз, шығыста орталығы `μ` болатын қисық тұрады.** Соңғы қабат, шығын функциясы және жауапты алу тәсілі осы таңдаудан шығады.

*5.1–5.2 интерактивтеріндегі сандар шартты және екі-үш таңбаға дейін дөңгелектелген. Бой μ = 170 см, σ = 10 см болатын қалыпты үлестірім ретінде алынған; 140–200 см аралығынан тыс массаның 0.3%-ға жуығы қалады, сондықтан ол гистограммада көрінбейді.*

### 5.4. Шын мәнінде шығыстар «сан немесе белгілемеден» көп

Регрессия мен классификацияға бөлу негізде жатыр, бірақ нақты модельдер күрделірек шығыстар да береді. Олар мынадай болады:

- **Бір сан** (скалярлық регрессия): баға, температура.
- **K кластың бір белгілемесі** (классификация): мысық/ит/құс.
- **Бірден бірнеше белгілеме** (multi-label): фотода «жағажай», «күн батуы», «адамдар» тегтері болуы мүмкін.
- **Ықтималдықтар / үлестірім**: модель «мысық» дегеннің орнына «мысық 0.8, ит 0.15, …» береді. 5.1–5.2-де көргеніміздей, модель іште әрқашан дерлік үлестірімді есептейді; мұнда үлестірімнің өзі керек болатын жағдай айтылады, мысалы, модельдің қаншалықты сенімді екенін білу үшін.
- **Тізбек**: аударма, мәтін генерациясы; шығыста токендер тізбегі.
- **Құрылымды шығыс**: фотодағы объект жақтаулары (детекция), пиксельдік маска (сегментация) немесе тіпті **тұтас сурет** (генеративті модельдер).
- **Эмбеддинг-вектор**: кейде өзі керек болады (ұқсастарды іздеу, ұсыныстар).

Бұл жағдайлардың көбі сол екі негізгі кірпішке («санды болжа» және «класты болжа») келіп тіреледі, тек олар көп рет немесе құрылымға қолданылады. Бірақ есепті қойғанда оларды ажыратқан пайдалы.
<div class="stage" id="stageOutputZoo" tabindex="0">
  <div class="stage-figure">
<svg id="mlOutputZoo" viewBox="0 130 960 450" role="img" aria-label="Модель шығысының әртүрлі түрлері">
  <style>
    #mlOutputZoo { font-family: Helvetica, Arial, sans-serif; }
    #mlOutputZoo .text { font-size: 16px; fill: #111111; }
    #mlOutputZoo .small { font-size: 13px; fill: #5E5850; }
    #mlOutputZoo .lbl { font-size: 15px; fill: #111111; }
    #mlOutputZoo .mono { font-size: 15px; fill: #111111; font-family: "Courier New", monospace; }
    #mlOutputZoo .box-blue   { fill: #ffffff; stroke: #3576C0; stroke-width: 1.45; rx: 14; }
    #mlOutputZoo .box-green  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.45; rx: 14; }
    #mlOutputZoo .box-gray   { fill: #F6F5F3; stroke: #5E5850; stroke-width: 1.3; rx: 14; }
    #mlOutputZoo .box-dark   { fill: #1b1d26; rx: 14; }
  </style>
  <defs>
    <marker id="ozArrow" markerWidth="10" markerHeight="10" refX="7" refY="3.5" orient="auto">
      <path d="M0,0 L8,3.5 L0,7 Z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="step1" data-only="1">
    <rect class="box-dark" x="120" y="270" width="180" height="110"/>
    <text x="210" y="328" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="210" y="354" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="306" y1="325" x2="452" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>
    <rect class="box-gray" x="460" y="270" width="320" height="110"/>
    <text x="620" y="335" text-anchor="middle" font-size="40" font-weight="800" fill="#5E5850">?</text>

    <text x="480" y="460" class="text" text-anchor="middle" font-weight="700">Әрі қарай: іс жүзінде кездесетін шығыстар</text>
    <text x="480" y="492" class="small" text-anchor="middle">бір саннан тұтас суретке дейін</text>
  </g>

  <g data-key="step2" data-only="1">
    <rect class="box-dark" x="120" y="270" width="180" height="110"/>
    <text x="210" y="328" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="210" y="354" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="306" y1="325" x2="452" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>
    <rect class="box-green" x="460" y="270" width="360" height="110"/>
    <text x="640" y="320" text-anchor="middle" font-size="32" font-weight="800" fill="#73B222">23.7 °C</text>
    <text x="640" y="352" class="small" text-anchor="middle">ертеңгі температура</text>

    <text x="480" y="470" class="small" text-anchor="middle">Сондай-ақ: үй бағасы, фото бойынша жас, сапар ұзақтығы</text>
  </g>

  <g data-key="step3" data-only="1">
    <rect class="box-dark" x="120" y="270" width="180" height="110"/>
    <text x="210" y="328" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="210" y="354" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="306" y1="325" x2="452" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>
    <rect class="box-blue"  x="460" y="250" width="320" height="46"/>
    <text x="486" y="279" class="text">спам</text>
    <rect class="box-green" x="460" y="304" width="320" height="46"/>
    <text x="486" y="333" class="text" font-weight="700" fill="#73B222">спам емес  ←</text>

    <text x="480" y="470" class="small" text-anchor="middle">Сондай-ақ: мысық/ит/құс, 0–9 цифры, «бұл Алиса»</text>
  </g>

  <g data-key="step4" data-only="1">
    <rect class="box-dark" x="120" y="270" width="180" height="110"/>
    <text x="210" y="328" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="210" y="354" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="306" y1="325" x2="452" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>

    <rect class="box-green" x="460" y="240" width="150" height="46"/>
    <text x="486" y="269" class="text" font-weight="700" fill="#73B222">жағажай  ←</text>
    <rect class="box-green" x="460" y="296" width="150" height="46"/>
    <text x="486" y="325" class="text" font-weight="700" fill="#73B222">күн батуы  ←</text>
    <rect class="box-blue"  x="460" y="352" width="150" height="46"/>
    <text x="486" y="381" class="text">қар</text>

    <rect class="box-green" x="630" y="240" width="150" height="46"/>
    <text x="656" y="269" class="text" font-weight="700" fill="#73B222">адамдар  ←</text>
    <rect class="box-blue"  x="630" y="296" width="150" height="46"/>
    <text x="656" y="325" class="text">қала</text>
    <rect class="box-blue"  x="630" y="352" width="150" height="46"/>
    <text x="656" y="381" class="text">түн</text>

    <text x="480" y="470" class="small" text-anchor="middle">Фото тегтері: бір белгілемені емес, сәйкес келетіннің бәрін белгілейміз</text>
  </g>

  <g data-key="step5" data-only="1">
    <rect class="box-dark" x="120" y="270" width="180" height="110"/>
    <text x="210" y="328" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="210" y="354" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="306" y1="325" x2="452" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>

    <g>
      <text x="470" y="262" class="lbl">мысық</text>
      <rect x="560" y="248" width="256" height="22" fill="#73B222"/>
      <text x="828" y="265" class="small" font-weight="700" fill="#73B222">0.80</text>

      <text x="470" y="310" class="lbl">ит</text>
      <rect x="560" y="296" width="48" height="22" fill="#3576C0"/>
      <text x="620" y="313" class="small" fill="#3576C0">0.15</text>

      <text x="470" y="358" class="lbl">құс</text>
      <rect x="560" y="344" width="16" height="22" fill="#3576C0"/>
      <text x="588" y="361" class="small" fill="#3576C0">0.05</text>
    </g>

    <text x="480" y="470" class="small" text-anchor="middle">Қосынды = 1. Бір класс керек болса, максимумды аламыз (мысық)</text>
  </g>

  <g data-key="step6" data-only="1">
    <rect class="box-blue" x="80" y="290" width="200" height="70"/>
    <text x="180" y="332" text-anchor="middle" font-size="18" font-weight="700" fill="#3576C0">«I love cats»</text>

    <line x1="296" y1="325" x2="372" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>
    <rect class="box-dark" x="380" y="270" width="180" height="110"/>
    <text x="470" y="328" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="470" y="354" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="566" y1="325" x2="604" y2="325" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>

    <g>
      <rect class="box-green" x="610" y="250" width="90" height="46"/>
      <text x="655" y="279" text-anchor="middle" class="text" fill="#73B222">Мен</text>
      <rect class="box-green" x="708" y="250" width="120" height="46"/>
      <text x="768" y="279" text-anchor="middle" class="text" fill="#73B222">мысықтарды</text>
      <rect class="box-green" x="610" y="306" width="120" height="46"/>
      <text x="670" y="335" text-anchor="middle" class="text" fill="#73B222">ұнатамын</text>
    </g>

    <text x="480" y="470" class="small" text-anchor="middle">Аударманың, чат-бот жауабының, сурет сипаттамасының шығыс ұзындығы айнымалы</text>
  </g>

  <g data-key="step7" data-only="1">
    <rect class="box-dark" x="90" y="280" width="180" height="110"/>
    <text x="180" y="338" text-anchor="middle" font-size="16" font-weight="800" fill="#ffffff">Модель</text>
    <text x="180" y="364" text-anchor="middle" font-size="12" fill="#9a9aa4">f( кіріс )</text>
    <line x1="276" y1="335" x2="352" y2="335" stroke="#5E5850" stroke-width="2.5" marker-end="url(#ozArrow)"/>

    <rect x="370" y="250" width="170" height="170" class="box-gray"/>
    <rect x="410" y="300" width="90" height="80" fill="none" stroke="#C30B0A" stroke-width="3"/>
    <rect x="408" y="284" width="86" height="18" fill="#C30B0A"/>
    <text x="451" y="297" text-anchor="middle" font-size="11" font-weight="700" fill="#ffffff">мысық 0.97</text>
    <text x="455" y="440" class="small" text-anchor="middle">детекция (жақтау)</text>

    <rect x="600" y="250" width="170" height="170" class="box-gray"/>
    <path d="M650 380 q10 -70 55 -75 q40 0 35 75 z" fill="#73B222" opacity="0.55"/>
    <text x="685" y="440" class="small" text-anchor="middle">сегментация (маска)</text>

    <text x="480" y="500" class="small" text-anchor="middle">Сурет генерациясы да осында: шығыста тұтас сурет-тензор</text>
  </g>

  <g data-key="step8" data-only="1">
    <rect class="box-blue" x="70" y="150" width="380" height="360"/>
    <text x="260" y="195" class="text" text-anchor="middle" font-weight="800" fill="#3576C0">Екі негізгі кірпіш</text>
    <g class="small" fill="#111111">
      <text x="100" y="250">• сан → регрессия</text>
      <text x="100" y="288">• класс → классификация</text>
    </g>
    <text x="260" y="350" class="lbl" text-anchor="middle" font-weight="700">олардан төмендегі</text>
    <text x="260" y="382" class="small" text-anchor="middle">күрделі шығыстар құралады →</text>

    <rect class="box-green" x="510" y="150" width="380" height="360"/>
    <text x="700" y="195" class="text" text-anchor="middle" font-weight="800" fill="#73B222">Күрделі шығыстар</text>
    <g class="small" fill="#111111">
      <text x="540" y="245">• белгілемелер жиыны (multi-label)</text>
      <text x="540" y="283">• ықтималдықтар үлестірімі</text>
      <text x="540" y="321">• токендер тізбегі</text>
      <text x="540" y="359">• объект жақтаулары мен маскалары</text>
      <text x="540" y="397">• тұтас сурет</text>
      <text x="540" y="435">• эмбеддинг-вектор</text>
    </g>

    <text x="480" y="555" class="text" text-anchor="middle" font-weight="700">Шығыс түрі соңғы қабатты, шығын функциясын және метриканы анықтайды</text>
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
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">1-қадам · тек сан немесе белгілеме емес</div>
      <h4>Шығыс тек сан немесе белгілеме бола бермейді</h4>
      <p>Негізгі бөлініс: регрессия және классификация. Бірақ жәшіктің қолынан одан көп келеді. Әрі қарай іс жүзінде кездесетін шығыстарды бір саннан тұтас суретке дейін қараймыз.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">2-қадам · бір сан</div>
      <h4>Бір сан: регрессия</h4>
      <p>Ең қарапайым шығыс: үздіксіз шкаладағы жалғыз мән, мысалы ертеңгі температура. Үй бағасын, фото бойынша жасты, сапар ұзақтығын да осы қағидамен болжайды.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">3-қадам · бір белгілеме</div>
      <h4>Бір белгілеме: классификация</h4>
      <p>Шығыста алдын ала берілген шекті тізімнен бір класс тұрады, мысалы «спам емес». Мысық/ит/құс, 0–9 цифры, «бұл Алиса» да осылай құрылған.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">4-қадам · multi-label</div>
      <h4>Бірден бірнеше белгілеме: multi-label</h4>
      <p>Бір объектінің бір мезгілде бірнеше дұрыс белгілемесі болуы мүмкін. Мысалы, фотоның «жағажай», «күн батуы», «адамдар» тегтері: біреуін таңдамай, сәйкес келетін белгілемелердің бәрін белгілейміз.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">5-қадам · үлестірім</div>
      <h4>Ықтималдықтар үлестірімі</h4>
      <p>Модель көбіне бір жауапты емес, әр нұсқаға сенімділігін береді: мысық 0.80, ит 0.15, құс 0.05. Қосындысы әрқашан 1. Бір класс керек болса, максимумды аламыз.</p>
    </div>
    <div class="step-panel" data-on="step6" data-focus="step6">
      <div class="step-kicker">6-қадам · тізбек</div>
      <h4>Тізбек: генерация және аударма</h4>
      <p>Шығыста қадам сайын берілетін токендер тізбегі тұрады. Аударманың, чат-бот жауабының, сурет сипаттамасының шығысы бекітілген өлшемде емес, ұзындығы айнымалы болады.</p>
    </div>
    <div class="step-panel" data-on="step7" data-focus="step7">
      <div class="step-kicker">7-қадам · құрылымды шығыс</div>
      <h4>Құрылымды шығыс: жақтаулар, маскалар, суреттер</h4>
      <p>Шығыстың құрылымы болуы мүмкін: объект координаталары (детекция), пиксельдік маска (сегментация) немесе генеративті модельдердегідей тұтас сурет, яғни тензор.</p>
    </div>
    <div class="step-panel" data-on="step8" data-focus="step8">
      <div class="step-kicker">8-қадам · қорытынды</div>
      <h4>Жәшік кез келген нәрсені дерлік береді</h4>
      <p>Бірақ бәрі дерлік екі кірпішке келіп тіреледі: «санды болжа» және «класты болжа», олар көп рет немесе құрылымға қолданылады. Шығыс түрі модельдің соңғы қабатын, шығын функциясын және метриканы анықтайды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

## 6. Басты қорытынды: модельді кіріс пен шығысқа қарап таңдайды

Жәшіктің екі жағын біріктірейік. Қарапайым ереже шығады, келесі мақала содан басталады:

> **Кірістің пішіні** **модельдер тобын** көрсетеді, ал **шығыстың түрі** **соңғы қабатты, шығын функциясын және метриканы** анықтайды.

Шамамен, бірақ іске жарайтын жадынама:

| Кірісте не бар | Модельдердің әдеттегі тобы |
| --- | --- |
| Кесте | сызықтық модельдер, ағаштар / градиенттік бустинг, MLP |
| Сурет | орама желілері (CNN), визуалды трансформерлер (ViT) |
| Мәтін | трансформерлер |

| Шығыста не бар | Модельде не өзгереді |
| --- | --- |
| Сан (регрессия) | активациясыз бір шығыс, MSE сияқты шығын |
| Класс (классификация) | K класқа softmax, кросс-энтропия |

Сондықтан кез келген ML есебінде дұрыс ойлау реті мынадай: **алдымен жәшіктің кірісі мен шығысын бекітеміз, содан кейін ғана ішіне не салуды таңдаймыз.**

Келесі мақалада **жәшікті ашып**, **регрессия** мысалында оқытудың бүкіл пайплайнын қадамдап құрастырамыз: деректер → модель → ол қалай үйренеді → сапаны қалай тексереміз.
