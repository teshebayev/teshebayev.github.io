<style>
  .prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .prose .sv-wide-tab th, .prose .sv-wide-tab td { padding: 6px 5px; font-size: 14px; text-align: center; white-space: nowrap; }
  .prose .sv-wide-tab td:first-child, .prose .sv-wide-tab th:first-child { text-align: left; }
  .prose .dt-table { overflow-x: auto; width: 0; min-width: 100%; margin: 1.5em 0; }
  .prose .dt-table table { margin: 0; }
  .prose .math-display { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .worked-example, .prose .stage, .prose .sv-live { min-width: 0; max-width: 100%; box-sizing: border-box; }
  .prose .sv-live { border: 1px solid #E0DDD3; border-radius: 16px; padding: 20px 22px; margin: 26px 0; background: #FFFFFF; }
  .prose .sv-live-head strong { font-size: 17px; }
  .prose .sv-live-head p { margin: 6px 0 0; font-size: 14px; color: #5E5850; }
  .prose .sv-live-grid { display: grid; grid-template-columns: minmax(0, 1.7fr) minmax(220px, 1fr); gap: 22px; margin-top: 16px; align-items: start; }
  .prose .sv-live-figure svg { width: 100%; display: block; }
  .prose .sv-controls { display: flex; flex-direction: column; gap: 13px; }
  .prose .sv-control label { display: flex; justify-content: space-between; font-size: 13px; color: #5E5850; margin-bottom: 5px; }
  .prose .sv-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: #111111; }
  .prose .sv-control input[type=range] { width: 100%; accent-color: #3576C0; }
  .prose .sv-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; }
  .prose .sv-metric { border: 1px solid #E0DDD3; border-radius: 10px; padding: 7px 10px; }
  .prose .sv-metric span { display: block; font-size: 12px; color: #5E5850; }
  .prose .sv-metric strong { font-size: 16px; font-variant-numeric: tabular-nums; }
  .prose .sv-btns { display: flex; flex-wrap: wrap; gap: 8px; }
  .prose .sv-btns button { font: inherit; font-size: 13px; padding: 6px 10px; border-radius: 8px; border: 1px solid #D8D4C8; background: #FFFFFF; cursor: pointer; }
  .prose .sv-btns button:hover { border-color: #3576C0; }
  .prose .sv-note { font-size: 13px; color: #5E5850; margin: 0; line-height: 1.5; }
  .prose .sv-stack { grid-template-columns: 1fr; }
  .prose .sv-stack .sv-controls { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px 20px; }
  .prose .sv-stack .sv-metrics { grid-column: 1 / -1; grid-template-columns: repeat(6, minmax(0, 1fr)); }
  .prose .sv-stack .sv-btns, .prose .sv-stack .sv-note { grid-column: 1 / -1; }
  @media (max-width: 820px) { .prose .sv-live-grid { grid-template-columns: 1fr; }
    .prose .sv-stack .sv-controls { grid-template-columns: 1fr; } .prose .sv-stack .sv-metrics { grid-template-columns: 1fr 1fr; } }
  .prose .worked-trace-math { overflow-x: auto; overflow-y: hidden; }
  .prose .stage-figure .svg-math.sm-wrap { white-space: normal; line-height: 1.3; }
  .prose .dt-table { position: relative; }
  .prose .sv-btns button[disabled] { opacity: .45; cursor: default; }
  .prose .sv-btns button.is-on { border-color: #3576C0; background: rgba(53, 118, 192, .12); font-weight: 700; }
  .prose .tc-card { border: 1px solid #E0DDD3; border-radius: 10px; padding: 10px 14px; margin-top: 12px; }
  .prose .tc-row { display: grid; grid-template-columns: 120px minmax(0, 1fr); gap: 10px; padding: 6px 0; border-bottom: 1px solid #EFEDE5; font-size: 14.5px; }
  .prose .tc-row:last-child { border-bottom: 0; }
  .prose .tc-row > span:first-child { color: #5E5850; font-size: 13px; }
  .prose .tc-row code { white-space: pre-wrap; overflow-wrap: anywhere; }
  .prose .tc-tag { display: inline-block; padding: 1px 9px; border-radius: 999px; font-size: 12.5px; font-weight: 700; }
  .prose .tc-yes { background: rgba(53, 118, 192, .12); color: #2A5E9B; } .prose .tc-no { background: rgba(115, 178, 34, .14); color: #5F9420; }
  .prose .tc-json { width: 100%; box-sizing: border-box; font: 14px/1.5 Menlo, Consolas, monospace; padding: 10px; border: 1px solid #D8D4C8; border-radius: 8px; min-height: 64px; resize: vertical; }
  .prose .tc-checks { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 8px; margin-top: 10px; }
  @media (max-width: 640px) { .prose .tc-checks { grid-template-columns: 1fr 1fr; } }
  .prose .tc-check { border: 1.5px solid #D8D4C8; border-radius: 9px; padding: 7px 10px; font-size: 13px; color: #5E5850; }
  .prose .tc-check b { display: block; font-size: 15px; color: #111111; }
  .prose .tc-check.ok { border-color: #73B222; background: rgba(115, 178, 34, .08); } .prose .tc-check.bad { border-color: #C30B0A; background: rgba(195, 11, 10, .06); }
  .prose .tc-check.skip { opacity: .45; }
  .prose .tc-msg { margin-top: 10px; font-size: 14.5px; }
</style>

<p class="lead">
  Тілдік модель тек мәтін жаза алады. Ол ауа райын білуі, дәл есептеуі немесе себетке тауар жинауы үшін айналасына құралдар қосады: қай функцияны қандай аргументтермен шақыру керегін модель жазады, ал функцияны бағдарлама орындайды. Бір тапсырма, Астанаға сапар арқылы шақырудың токендермен қалай көрінетінін, оны кім тексеретінін, модельге дұрыс емес шақыру жазуға қалай мүмкіндік берілмейтінін, REST пен MCP айырмашылығын және агенттің құралдарды жақсы қолданатыны қалай тексерілетінін көреміз.
</p>

<p>
  Бұл мақала <a href="article.html?slug=ai-agents-from-zero">агенттер туралы мақаланың</a> жалғасы: онда құралды шақыру он бөлімнің бірі еді, мұнда негізгі тақырыпқа айналады. Қарапайым мысалмен түсінуге болатынның бәрін талдаймыз; модельдерді шақыру жазуға қалай үйрететіні және жылдам грамматика маскалары қалай құрылатыны мақалаға кірмейді.
</p>

<p>
  Ортақ мысал: пайдаланушы жұмада Астанаға барады да, көмекшіден онда ауа райы қандай екенін, күнтізбе бойынша бос па екенін және билет қанша тұратынын сұрайды. Мақаладағы сандар шартты. Дәл осы жолды нағыз шағын Qwen3-0.6B моделімен <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">Google Colab ноутбугында</a> (орыс тілінде) өтуге болады: ондағы сандар нақты.
</p>

<div class="semantic-key">
  <span><i class="sk-blue"></i>модель жазғаны, шақырулар</span> <span><i class="sk-yellow"></i>құралдардың нәтижелері</span> <span><i class="sk-green"></i>жауап, дұрыс нұсқа</span> <span><i class="sk-red"></i>қате, тыйым, тәуекел</span>
</div>

<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> қадамдық сызбаларда «Келесі» батырмасын басып, жарық бөлігіне қараңыз, қадамның сипаттамасы сызбаның астында. ← → көрсеткілері сызба фокуста тұрғанда жұмыс істейді. Тірі блоктарда батырмаларды басып, жүгірткілерді жылжытыңыз, ал шақыруды тексеру блогында өз JSON-ыңызды жаза аласыз.
</div>

---


## 1-бөлім. Модель құралсыз не істей алмайды

<p>
  Модель мәтінді жақсы жазады, бірақ оның үш әлсіз жері бар. Ол дәл есептеуге шорқақ: модель үшін 17 423 × 892 есеп емес, цифр токендерінің тізбегі, ал разряд тасымалындағы бір қате жауапты бұзады. Ол оқыту мәтіндерінде болмағанды білмейді: бүгінгі жаңалықтарды, шотыңыздағы қалдықты, университетіңіздің кестесін. Ол сыртқы дүниеде ештеңе істей алмайды: тапсырыс беру, хат жіберу, файл жасау қолынан келмейді.
</p>

<p>
  Құралдар бұл әлсіз жерлерді екі жолмен жабады. Біріншіден, модельдің мүмкіндігін кеңейтеді: параметрлерінде жоқ ақпарат пен әрекеттерге жол ашады. Екіншіден, жұмысын жеңілдетеді: сыртқы бағдарлама сенімдірек немесе арзанырақ істейтін нәрсені (арифметика, сұрыптау, дерекқордан іздеу) модель соған тапсырады.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>не керек</th><th>құрал</th><th>пайдасы</th></tr>
  <tr><td>жаңа ақпарат</td><td>іздеу</td><td>оқытылған күннен кейінгі деректер</td></tr>
  <tr><td>дәл есептеу</td><td>калькулятор, Python</td><td>қатесіз есептеулер</td></tr>
  <tr><td>жеке деректер</td><td>шот API-і</td><td>тек сізге ашық деректер</td></tr>
  <tr><td>сыртқы дүниедегі әрекет</td><td>браузер, API</td><td>бірдеңені өзгерту: себет, бронь, файл</td></tr>
</table></div>

<div class="sv-live" id="needLive">
  <div class="sv-live-head"><strong>Интерактив: құрал керек пе</strong>
    <p>Сұрақты таңдаңыз. Төменде құрал керек пе, модель қандай шақыру жазады, құрал не қайтарады және жауап қандай болады, соның бәрі көрінеді.</p></div>
  <div class="sv-btns" id="needQs" style="margin-top:14px"></div>
  <div class="tc-card" id="needCard"></div>
</div>
<script>
(function () {
  var root = document.getElementById('needLive'); if (!root) return;
  var Q = [["Гананың астанасы қай қала?", null, "оқытудан алған білім", "finish(\"Аккра\")", null, "Гананың астанасы Аккра.", "Бұл бұрыннан белгілі дерек: ол модельдің параметрлерінде бар. Шақыру тек кідіріс қосар еді."], ["17 423 × 892 = ?", "calculator", "дәл есептеу", "calculator(\"17423 * 892\")", "15541316", "17 423 × 892 = 15 541 316.", "Модель санды токен-токенмен жазады және разряд тасымалын оңай жоғалтады. Калькулятор қателеспейді."], ["ҚазҰУ бүгін не жариялады?", "search_web", "жаңа деректер", "search_web(\"site:kaznu.kz бүгінгі жаңалықтар\")", "күні мен сілтемесі бар үш жаңалық", "Бүгін ҚазҰУ жариялады… (табылған беттер бойынша).", "Бүгінгі жаңалықтар оқыту мәтіндерінде жоқ: оларды табу керек."], ["Картамда қанша ақша бар?", "get_balance", "жеке деректер", "get_balance(account=\"негізгі\")", "152 300 ₸", "Негізгі картада 152 300 ₸.", "Модель біреудің қалдығын білмейді және білмеуі керек. Сіздің кіру құқығыңызбен жұмыс істейтін банк құралы қажет."], ["Себетке банан, сүт және кофе сал", "create_cart", "әрекет", "create_cart([\"банан\", \"сүт\", \"кофе\"])", "C17 себеті · 3 тауар · 12 840 ₸", "Себет дайын: 12 840 ₸ тұратын 3 тауар.", "Бұл сыртқы дүниедегі әрекет: құралсыз модель себетті тек сөзбен сипаттай алады."], ["18, 23, 41 және 54 сандарының орташасы қанша?", "execute_code", "дәл есептеу", "execute_code(\"sum([18, 23, 41, 54]) / 4\")", "34.0", "Орташасы 34.", "Қысқа код мұны дәл әрі бірден есептейді. Үлкен кестелер үшін бұл жалғыз сенімді жол."], ["Кітапханадағы роботты акварельмен сал", "generate_image", "басқа формат", "generate_image(\"акварель, робот кітапханада оқып отыр\")", "robot.png", "Міне, сурет.", "Мәтіндік модель пиксель сала алмайды: суретті құрал ретінде шақырылған бөлек модель жасайды."], ["2 + 3 қанша болады?", null, "оқытудан алған білім", "finish(\"5\")", null, "2 + 3 = 5.", "Модель қарапайым нәрсені сенімді біледі. Шақыру артық айналым қосады (шамамен бір секунд), ал пайдасы жоқ."]], cur = 1, qs = document.getElementById('needQs');
  function esc(s) { return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
  Q.forEach(function (q, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = q[0];
    b.addEventListener('click', function () { cur = i; draw(); }); qs.appendChild(b); });
  function draw() { var q = Q[cur];
    Array.prototype.forEach.call(qs.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    var tag = q[1] ? '<span class="tc-tag tc-yes">керек: ' + q[1] + '</span>' : '<span class="tc-tag tc-no">керек емес</span>';
    document.getElementById('needCard').innerHTML =
      '<div class="tc-row"><span>құрал</span><span>' + tag + ' &nbsp;' + q[2] + '</span></div>' +
      '<div class="tc-row"><span>модель жазады</span><span><code>' + esc(q[3]) + '</code></span></div>' +
      '<div class="tc-row"><span>құрал қайтарды</span><span>' + (q[4] ? esc(q[4]) : '—') + '</span></div>' +
      '<div class="tc-row"><span>жауап</span><span><b>' + esc(q[5]) + '</b></span></div>' +
      '<div class="tc-row"><span>неге</span><span>' + esc(q[6]) + '</span></div>'; }
  draw();
})();
</script>


### Қолмен есептейік: 17 423 × 892

<p>
  Адам бағандап көбейтеді және тасымалды есінде ұстайды. 892-ні 900 − 8 деп жіктеген оңайырақ: сонда екі қарапайым көбейту мен бір азайту қалады. Модельге бұл қолайсыз: ол жауапты солдан оңға қарай токен-токенмен жазады, ал жоғарғы разрядқа тасымал әлі жазылмаған төменгі разрядтарға тәуелді.
</p>


<div class="worked-example">
<div class="worked-label">900 − 8 арқылы көбейту</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">идея</div><div class="math-display worked-trace-math" data-tex="a \cdot 892 = a \cdot 900 - a \cdot 8"></div><div class="worked-trace-note">екінші көбейткішті жіктейміз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">бірінші</div><div class="math-display worked-trace-math" data-tex="17\,423 \cdot 900 = 15\,680\,700"></div><div class="worked-trace-note">17 423 × 9 = 156 807, екі нөл қосып жазамыз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">екінші</div><div class="math-display worked-trace-math" data-tex="17\,423 \cdot 8 = 139\,384"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">айырма</div><div class="math-display worked-trace-math" data-tex="15\,680\,700 - 139\,384 = 15\,541\,316"></div><div class="worked-trace-note">калькулятордың жауабы</div></div>
</div>
<p class="worked-reading">Жауапта сегіз цифр бар, олардың кез келгеніндегі қате жауапты бұрыс етеді. Калькулятор мұны микросекундта әрі қатесіз есептейді, сондықтан дәл есептеулерді құралға береді.</p>
</div>

<p>
  Шақырудың құны бар: «модель, құрал, модель» артық айналымы уақыт пен ақшаны алады, сәтсіздік тәуекелін қосады, ал әрекеті бар шақыру бірдеңені бүлдіруі мүмкін. Сондықтан ереже мынадай: пайдасы кідірістен, бағадан, ықтимал сәтсіздіктен және тәуекелден артық болғанда ғана құралды шақыру керек. Мұны виджеттегі сұрақтармен тексеріңіз: Гананың астанасы мен 2 + 3 үшін құрал қажет емес.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> құралдар жаңа ақпарат, дәл есептеулер, жеке деректер және сыртқы дүниедегі әрекеттер үшін керек. Оларды пайдасы кідірістен, бағадан және тәуекелден артық болғанда шақырады: 17 423 × 892 = 15 541 316 калькуляторға беріледі, ал 2 + 3-ке модель өзі жауап береді.
</div>

---


## 2-бөлім. Құрал деген не

<p>
  Тілдік модельдің құралы деп модель сыртқы бағдарламаны шақыратын интерфейсті айтады. Модель функцияның атын және аргументтерін жазады, ал шақыруды модель емес, оның айналасындағы бағдарлама (қаптама, harness) орындайды. Қысқаша айтқанда: модель ұсынады, ал оны орындау-орындамауды және қалай орындауды сыртқы бағдарлама шешеді.
</p>

<p>
  Өз ChatGPT-іңізді құрастырып жатырмын деп елестетіңіз: алдымен ол нені істей алуы керегін жазып шығасыз, содан кейін әр қабілетке бір тар құрал жасайсыз:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>түрі</th><th>шақыру мысалы</th><th>не қайтады</th></tr>
  <tr><td>мәтіндік жауап</td><td><code>finish("Гананың астанасы Аккра.")</code></td><td>ештеңе: бұл қаптамаға циклді аяқта деген команда</td></tr>
  <tr><td>іздеу</td><td><code>search_web("site:kaznu.kz жаңалықтар")</code></td><td>табылған беттер</td></tr>
  <tr><td>кодты орындау</td><td><code>execute_code("sum([18, 23, 41, 54]) / 4")</code></td><td><code>34.0</code></td></tr>
  <tr><td>сурет жасау</td><td><code>generate_image("акварель робот")</code></td><td>суреті бар файл</td></tr>
  <tr><td>өз функцияңыз</td><td><code>create_cart(["банан", "сүт", "кофе"])</code></td><td>C17 себеті, 3 тауар</td></tr>
</table></div>

<p>
  Бірінші жол қалғандарынан өзгеше: <code>finish(text)</code> ешқандай сыртқы бағдарламаны шақырмайды, бұл қаптамаға берілетін «мен аяқтадым, жауап мынау» деген команда. Кәдімгі мәтіндік жауапты да шақыру деп қарауға болады, тек ол циклді тоқтататын шақыру. Осылайша <a href="article.html?slug=ai-agents-from-zero">агенттер туралы мақаладағы</a> агенттік циклде бірыңғай ереже шығады: модельдің әр жауабы әрекет болып саналады, және тек бір әрекет жұмысты аяқтайды.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> құрал дегеніміз аты мен аргументтері бар функция: оны шақыруды модель сұрайды, ал бағдарлама орындайды. Пайдаланушыға берілетін жауапты ерекше <code>finish(text)</code> құралы деп қарауға болады: ол сыртқы дүниеге тимейді, тек циклді аяқтайды.
</div>

---


## 3-бөлім. Құралды шақыру да токендер ғана

<p>
  <a href="article.html?slug=decoding-strategies">Декодтау туралы мақаладағы</a> модель келесі токенді контекст бойынша таңдайды. Құрал шақырсын деп оған жаңа ештеңе қосылмайды: шақыруды сол токендермен, тек арнайы форматта жазуға қосымша үйретіледі. Ауа райы туралы сұрақ токендер жолына қалай айналатынын, онда шақыру қалай пайда болатынын және нәтиже қайда түсетінін қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageTokens" tabindex="0">
  <div class="stage-figure">
<svg id="tok" viewBox="0 0 960 500" role="img" aria-label="Хабарламалар бір токендер жолына біріктіріледі, модель құрал шақыруын токендермен жазады, қаптама оны орындайды"><style>#tok { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="tok-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="tok-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="tok-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="tok-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="tok-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="strip"><rect x="20" y="18" width="920" height="210" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/></g><g data-key="r1"><rect x="34" y="30" width="79.44" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="73.72" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;system></text><rect x="119.44" y="30" width="206.32" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="222.6" y="48.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Сіз сапар көмекшісісіз.</text><rect x="331.76" y="30" width="71.51" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="367.51" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tools></text><rect x="409.27" y="30" width="206.32" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="512.43" y="48.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather(city, units)</text><rect x="621.59" y="30" width="79.44" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="661.31" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;/tools></text></g><g data-key="r2"><rect x="34" y="72" width="63.58" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="65.79" y="90.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;user></text><rect x="103.58" y="72" width="222.18" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="214.67" y="90.68" font-size="10.97" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Астанада жұмада ауа райы қандай?</text><rect x="331.76" y="72" width="103.23" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="383.38" y="90.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;assistant></text></g><g data-key="r3"><rect x="34" y="114" width="103.23" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="85.62" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call></text><rect x="143.23" y="114" width="198.39" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="242.43" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><rect x="347.62" y="114" width="380.78" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="538.01" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;, &quot;units&quot;: &quot;C&quot;}}</text><rect x="734.4" y="114" width="111.16" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="789.98" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;/tool_call></text></g><g data-key="stopmark" data-only="1"><rect x="731.4" y="111" width="117.16" height="34" rx="7" fill="none" stroke="#C30B0A" stroke-width="2.4"/><text x="855.56" y="133" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">тоқтайды</text></g><g data-key="r4a"><rect x="34" y="156" width="63.58" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="65.79" y="174.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool></text><rect x="103.58" y="156" width="111.16" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="159.16" y="174.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">−12 °C, қар</text><rect x="220.74" y="156" width="103.23" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="272.36" y="174.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;assistant></text></g><g data-key="r4b"><rect x="329.97" y="156" width="341.13" height="28" rx="6" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="500.54" y="174.68" font-size="11.87" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Астанада −12 °C, қар жауып тұр, жылы киініңіз.</text></g><g data-key="legend"><text x="34" y="214" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">сұр: шаблонның қызметтік токендері · көк: модель жазды · сары: құрал нәтижесі · жасыл: жауап</text></g><g data-key="left"><rect x="20" y="244" width="450" height="240" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="38" y="270" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">API ХАБАРЛАМАЛАРЫ</text></g><g data-key="m1"><text x="38" y="304" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">system</text><text x="130" y="304" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">рөл және get_weather схемасы</text></g><g data-key="m2"><text x="38" y="340" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">user</text><text x="130" y="340" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Астанада жұмада ауа райы қандай?</text></g><g data-key="m3"><text x="38" y="376" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant</text><text x="130" y="376" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">tool_call id = call_1: get_weather</text></g><g data-key="m4"><text x="38" y="412" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool</text><text x="130" y="412" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">tool_call_id = call_1: −12 °C, қар</text></g><g data-key="m5"><text x="38" y="448" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant</text><text x="130" y="448" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Астанада −12 °C, қар…</text></g><g data-key="right"><rect x="490" y="244" width="450" height="240" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="508" y="270" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҚАПТАМА НЕ ІСТЕЙДІ</text></g><g data-key="h1" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Модельге хабарламалар тізімін және</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">құрал схемаларын жібереді: рөл, сұрақ,</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">get_weather сипаттамасы.</text></g><g data-key="h2" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Чат шаблоны хабарламаларды бір</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">токендер жолына біріктіреді. Рөлдер</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">&lt;system>, &lt;user> токендеріне айналды.</text></g><g data-key="h3" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Модель жолды әдеттегідей жалғайды.</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Алдымен &lt;tool_call> токенін таңдады,</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">содан кейін шақырудың JSON-ын жазады.</text></g><g data-key="h4" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">&lt;/tool_call> көріп, генерацияны</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">тоқтатады. JSON-ды талдап, шақыруға</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">id call_1 беріп, get_weather шақырады.</text></g><g data-key="h5" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Нәтижені tool хабарламасымен қайтарады,</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">tool_call_id = call_1. Шақыру бірнешеу</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">болса да, id бойынша жауаптар</text><text x="508" y="382" font-size="15" fill="#111111" text-anchor="start" font-weight="400">шатаспайды.</text></g><g data-key="h6" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Модель жолды қайта жалғап, шақырусыз</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">мәтін жазады. Қаптама оны пайдаланушыға</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">береді: цикл аяқталды.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="strip left right legend m1 m2 h1" data-focus="m1 m2">
      <div class="step-kicker">1-қадам · хабарламалар</div>
      <h4>Бағдарлама хабарламалар тізімін жібереді</h4>
      <p>Пайдаланушы сұрайды: «Астанада жұмада ауа райы қандай?» Модельдің айналасындағы бағдарлама (қаптама) екі хабарлама жібереді: рөл мен <code>get_weather</code> құралының сипаттамасы бар жүйелік хабарлама және пайдаланушының сұрағы. Кез келген чат-боттың API-іне сұрау осындай болады.</p><p>Жоғарыда модель шынымен алатын жол көрсетілген. Әзірге ол бос: модель хабарламалар тізімін оқи алмайды, ол тек мәтін оқиды.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 m1 m2 h2" data-focus="r1 r2">
      <div class="step-kicker">2-қадам · шаблон</div>
      <h4>Чат шаблоны бәрін бір жолға біріктіреді</h4>
      <p>Модельге берілмес бұрын хабарламаларды чат шаблоны бір жолға біріктіреді. Рөлдер қызметтік токендерге айналады: <code>&lt;system&gt;</code>, <code>&lt;user&gt;</code>, <code>&lt;assistant&gt;</code>. Құралдың сипаттамасы да мәтінге, <code>&lt;tools&gt;</code> токендерінің арасына түседі.</p><p>Жол <code>&lt;assistant&gt;</code> токенімен аяқталады: осы жерден бастап модель өз атынан жазуы керек. Бұл декодтау туралы мақаладағы модельдің өзі: келесі токенді ықтималдықтар бойынша таңдайды.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 m1 m2 h3" data-focus="r3">
      <div class="step-kicker">3-қадам · шақыру</div>
      <h4>Модель шақыруды сол токендермен жазады</h4>
      <p>Модель ауа райы туралы сұраққа келесі ең ықтимал токен сөз емес, <code>&lt;tool_call&gt;</code> қызметтік токені болатындай етіп оқытылған. Одан кейін JSON келеді: құралдың аты мен аргументтер. Бұл JSON-ның әр таңбасын модель жауаптың сөздерін таңдағандай таңдайды.</p><p>Модельде бөлек «шақыру батырмасы» жоқ: шақыру жауаптан тек модель қандай токендер жазғанымен ерекшеленеді.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 stopmark m1 m2 m3 h4" data-focus="stopmark m3">
      <div class="step-kicker">4-қадам · орындау</div>
      <h4>Қаптама генерацияны тоқтатып, шақыруды орындайды</h4>
      <p>Қаптама токендер ағынын бақылап отырады. <code>&lt;/tool_call&gt;</code> пайда болған бойда ол генерацияны тоқтатып, JSON-ды талдайды және нақты <code>get_weather(city="Астана", units="C")</code> функциясын шақырады. Шақыруға <code>call_1</code> нөмірі беріледі, ал хабарламалар тізіміне осы шақыруы бар assistant хабарламасы қосылады.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 r4a m1 m2 m3 m4 h5" data-focus="r4a m4">
      <div class="step-kicker">5-қадам · нәтиже</div>
      <h4>Нәтиже шақыру нөмірі бойынша қайтады</h4>
      <p>Функция «−12 °C, қар» қайтарды. Қаптама нәтижені <code>tool_call_id = call_1</code> өрісі бар <code>tool</code> хабарламасына салып, жолды қайта біріктіреді: онда нәтиже токендері пайда болды.</p><p>Нөмір модель бірден бірнеше шақыру сұрағанда керек, мысалы ауа райы мен билеттер: жауаптар кез келген ретпен келеді, ал нөмір қайсысы қайда екенін көрсетеді.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 r4a r4b m1 m2 m3 m4 m5 h6" data-focus="r4b m5">
      <div class="step-kicker">6-қадам · жауап</div>
      <h4>Модель жауап жазады, цикл аяқталды</h4>
      <p>Модель жолды қайта жалғайды. Енді онда нәтиже бар, сондықтан ең ықтимал жалғасы кәдімгі мәтін: «Астанада −12 °C, қар жауып тұр». Жауапта шақыру жоқ, демек қаптама мәтінді пайдаланушыға береді.</p><p>Құралды шақыру түгелімен бір токендер жолына сыйды: не келді, модель не жазды, құрал не қайтарды.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> чат шаблоны API хабарламалары мен құрал схемаларын бір жолға біріктіреді. Модель шақыруды <code>&lt;tool_call&gt;</code> мен <code>&lt;/tool_call&gt;</code> арасына токендермен жазады, қаптама жабатын тегте генерацияны тоқтатып, шақыруды орындайды және нәтижені нөмірі сол шақырудыкіндей <code>tool</code> хабарламасымен қайтарады.
</div>

---


## 4-бөлім. Бір шақыру, әртүрлі протоколдар

<p>
  Құрал схемасын әзірлеуші бір рет, JSON түрінде жазады. Ал модель шақыруды қалай жазатынын оның авторлары оқыту кезінде шешкен. Qwen шақыруды функция және параметр тегтеріне орайды, Mistral-да қызметтік токен мен JSON тізім бар, DeepSeek-те өз белгілеу тілі бар.
</p>


<div class="sv-live" id="protoLive">
  <div class="sv-live-head"><strong>Интерактив: бір шақыру, үш протокол</strong>
    <p>Құрал схемасы бірдей, бірақ әр модель шақыруды өзінше жазады. Қаптама өз моделінің форматын біледі және шақыруды бірыңғай түрге келтіреді.</p></div>
  <div class="sv-btns" id="protoBtns" style="margin-top:14px"></div>
  <div class="tc-card"><div class="tc-row"><span>модель жазады</span><span><pre id="protoRaw" style="margin:0;white-space:pre-wrap;font-size:13.5px"></pre></span></div>
  <div class="tc-row"><span>қалай құрылған</span><span id="protoHow"></span></div>
  <div class="tc-row"><span>қаптама алады</span><span><pre style="margin:0;white-space:pre-wrap;font-size:13.5px">{"id": "call_1",
 "name": "get_weather",
 "arguments": {"city": "Астана"}}</pre></span></div></div>
</div>
<script>
(function () {
  var root = document.getElementById('protoLive'); if (!root) return;
  var P = [["Qwen", "<|im_start|>assistant\n<tool_call>\n<function=get_weather>\n<parameter=city>\nАстана\n</parameter>\n</function>\n</tool_call><|im_end|>", "функция және параметр тегтері, әр параметр бөлек блокта"], ["Mistral", "[TOOL_CALLS] [{\"name\": \"get_weather\",\n  \"arguments\": {\"city\": \"Астана\"},\n  \"id\": \"abc123xyz\"}]</s>", "[TOOL_CALLS] қызметтік токені, одан кейін JSON тізім; шақыру нөмірін модель өзі жазады"], ["DeepSeek", "<｜DSML｜function_calls>\n  <｜DSML｜invoke name=\"get_weather\">\n    <｜DSML｜parameter name=\"city\" string=\"true\">Астана</｜DSML｜parameter>\n  </｜DSML｜invoke>\n</｜DSML｜function_calls>", "өзінің DSML белгілеу тілі: шақыру, аты, түрі көрсетілген параметрлер"]], cur = 0, bb = document.getElementById('protoBtns');
  P.forEach(function (p, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = p[0];
    b.addEventListener('click', function () { cur = i; draw(); }); bb.appendChild(b); });
  function draw() { Array.prototype.forEach.call(bb.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    document.getElementById('protoRaw').textContent = P[cur][1]; document.getElementById('protoHow').textContent = P[cur][2]; }
  draw();
})();
</script>

<p>
  Сондықтан қаптамада әр модельге бөлек талдағыш бар: ол дәл осы модельдің форматын біледі және шақыруды «нөмір, аты, аргументтер» деген ортақ түрге айналдырады. Провайдердің API-ін қолдансаңыз, бұл талдау сіз үшін жасалып қойған: жауапта аты, аргументтері және нөмірі дайын <code>tool_calls</code> өрісі келеді.
</p>

<p>
  Шақыру нөмірі модель бір жауапта бірнеше шақыру сұрай алатындықтан керек. Нәтижелер <code>tool_call_id</code> өрісі бар <code>tool</code> хабарламаларымен қайтады, сол өріс арқылы модель қай нәтиже қай шақыруға жататынын біледі, тіпті жауаптар басқа ретпен келсе де.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> схема ортақ, бірақ модельдер шақыруды әртүрлі форматта жазады: Qwen-де тегтер, Mistral-да қызметтік токен мен JSON, DeepSeek-те DSML белгілеуі. Қаптама өз моделінің форматын талдап, «нөмір, аты, аргументтер» деген ортақ түрді береді; нәтижелер шақыруларға <code>tool_call_id</code> бойынша сәйкестендіріледі.
</div>

---


## 5-бөлім. Қаптама шақырумен не істейді

<p>
  «Модель шақыру жазды» мен «нәтиже қайтты» арасында бірнеше кезең бар, және әрқайсысында бірдеңе бұзылуы мүмкін. Оларды кодқа арналған ашық агент OpenHands мысалында қадам-қадаммен өтейік.
</p>


<div class="stage" id="stageDispatch" tabindex="0">
  <div class="stage-figure">
<svg id="dsp" viewBox="0 0 960 456" role="img" aria-label="Қаптама диспетчері: құралдарды тіркеу, талдау, іздеу, тексеру, орындау және шақыру нөмірі бар бақылау"><style>#dsp { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="dsp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="dsp-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="dsp-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="dsp-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="dsp-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="reg"><rect x="20" y="16" width="330" height="196" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="36" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҚҰРАЛДАР ТІЗІЛІМІ tools_map</text><text x="36" y="74" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather</text><text x="36" y="93" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">схема · тексеру · орындаушы</text><text x="36" y="118" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights</text><text x="36" y="137" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">схема · тексеру · орындаушы</text><text x="36" y="162" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">calculator</text><text x="36" y="181" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">схема · тексеру · орындаушы</text></g><g data-key="cur"><rect x="370" y="16" width="570" height="196" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1"><rect x="20" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="106" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Талдау</text><line x1="194" y1="264" x2="204" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p2"><rect x="206" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="292" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Іздеу</text><line x1="380" y1="264" x2="390" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p3"><rect x="392" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="478" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Тексеру</text><line x1="566" y1="264" x2="576" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p4"><rect x="578" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="664" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Орындау</text><line x1="752" y1="264" x2="762" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p5"><rect x="764" y="236" width="172" height="56" rx="9" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="850" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Бақылау</text></g><g data-key="c1" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ІСКЕ ҚОСУ КЕЗІНДЕ</text><text x="388" y="76" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Қаптама тізілімді бір рет жинайды: құрал аты →</text><text x="388" y="104" font-size="15" fill="#111111" text-anchor="start" font-weight="400">схемасы, аргумент тексеруі және орындаушы функция.</text><text x="388" y="132" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Схемалар модельге жүйелік хабарламамен жіберіледі.</text></g><g data-key="c2" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ШЫҒЫСЫ → ТАЛДАУ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call>{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  &quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;}}&lt;/tool_call></text><text x="388" y="132" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ name = get_weather, args = {city: Астана}</text></g><g data-key="c3" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">АТЫ БОЙЫНША ІЗДЕУ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools_map[&quot;get_weather&quot;]</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ табылды: ауа райы схемасы, орындаушысы</text></g><g data-key="c4" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">АРГУМЕНТТЕРДІ ТЕКСЕРУ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">args схема бойынша: city жол ✓, units жоқ → &quot;C&quot;</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ әрекет GetWeather(city=&quot;Астана&quot;, units=&quot;C&quot;)</text></g><g data-key="c5" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОРЫНДАУ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">executor(GetWeather(...))</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ ауа райы сервисіне сұрау → &quot;−12 °C, қар&quot;</text></g><g data-key="c6" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БАҚЫЛАУ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Observation(call_id=&quot;call_1&quot;, &quot;−12 °C, қар&quot;)</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ модель контекстіне tool хабарламасы</text></g><g data-key="err"><rect x="20" y="312" width="920" height="128" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/></g><g data-key="e1" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">НЕ БҰЗЫЛУЫ МҮМКІН</text><text x="38" y="378" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Әр кезеңнің өз сәтсіздігі болады. Қаптама құламайды, оны сол call_id бар</text><text x="38" y="408" font-size="15" fill="#111111" text-anchor="start" font-weight="400">бақылауға айналдырады: модель қатені оқып, қайта байқап көреді.</text></g><g data-key="e2" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ТАЛДАУ ҚАТЕСІ · КІНӘЛІ МОДЕЛЬ</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;, &quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;}</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ } жоғалған: JSON талданбайды</text></g><g data-key="e3" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">МҰНДАЙ ҚҰРАЛ ЖОҚ · КІНӘЛІ МОДЕЛЬ</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools_map[&quot;book_hotel&quot;] → тізілімде жоқ</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ «book_hotel құралы табылмады»</text></g><g data-key="e4" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">АРГУМЕНТ СХЕМАҒА САЙ ЕМЕС · КІНӘЛІ МОДЕЛЬ</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">units = &quot;K&quot; → «тек C мен F рұқсат етілген»</text></g><g data-key="e5" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">СЕРВИС ІСТЕН ШЫҚТЫ · КІНӘЛІ ПРОВАЙДЕР</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">таймаут, сұрау лимиті, ауа райы сервисінің өз қатесі</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ «сервис 10 с ішінде жауап бермеді»</text></g><g data-key="e6" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">НӨМІР ШАТАСҚАН · КІНӘЛІ ҚАПТАМА</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">нәтиже басқа шақырудың call_id-імен қайтты:</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">модель ауа райын билет бағасы деп қабылдайды</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="reg cur err c1 e1" data-focus="reg">
      <div class="step-kicker">1-қадам · тіркеу</div>
      <h4>Тізілім: аты → схема және орындаушы</h4>
      <p>Қаптаманың ішінде бір шақырумен не болатынын қарайық. Мысал кодқа арналған ашық агент OpenHands-тен алынған. Іске қосылғанда қаптама тізілім жинайды: әр құрал аты үшін оның схемасы, аргументтерді тексеруі және жұмысты орындайтын функциясы сақталады.</p><p>Тізілімдегі схемалар модельге жіберіледі (3-бөлім). Модель басқа ештеңе көрмейді.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c2 e2 p1" data-focus="p1">
      <div class="step-kicker">2-қадам · талдау</div>
      <h4>Талдау: модель мәтінінен аты мен аргументтерге</h4>
      <p>Модель <code>&lt;tool_call&gt;</code> мен <code>&lt;/tool_call&gt;</code> арасында мәтін қайтарды. Қаптама JSON-ды талдап, аты мен аргументтерді алады.</p><p>Бірінші ықтимал сәтсіздік: модель жақшаны жоғалтып алды, енді талдайтын ештеңе жоқ. Бұған модель кінәлі, ал 7-бөлімдегі маска мұның алдын ала алады.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c3 e3 p1 p2" data-focus="p2">
      <div class="step-kicker">3-қадам · іздеу</div>
      <h4>Құралды аты бойынша іздеу</h4>
      <p>Қаптама <code>get_weather</code> аты бойынша құралды тізілімнен табады. Егер модель атты ойдан шығарса, мысалы <code>book_hotel</code>, іздеу ештеңе қайтармайды: модель жоқ құралды шақырды.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c4 e4 p1 p2 p3" data-focus="p3">
      <div class="step-kicker">4-қадам · тексеру</div>
      <h4>Аргументтерді тексеру және әрекет</h4>
      <p>Аргументтер схемамен салыстырылады (6-бөлім). Көрсетілмеген <code>units</code> әдепкі "C" мәнін алады. Тексерілген аргументтерден әрекет, яғни сөзсіз орындауға болатын нысан жиналады. Дұрыс емес мән, мысалы "K", осы жерде тоқтатылады.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c5 e5 p1 p2 p3 p4" data-focus="p4">
      <div class="step-kicker">5-қадам · орындау</div>
      <h4>Орындау: нақты сұрау</h4>
      <p>Орындаушы әрекетті іске асырады: ауа райы сервисіне сұрау жібереді. Мұнда модель емес, сыртқы дүние бұзылады: сервис жауап бермейді, сұрау лимиті таусылған, сервистің ішінде қате бар. Мұндай қателер провайдердікі; олардың әр провайдерде қаншалықты жиі болатыны туралы статистиканы OpenRouter жариялайды.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c6 e6 p1 p2 p3 p4 p5" data-focus="p5">
      <div class="step-kicker">6-қадам · бақылау</div>
      <h4>Шақыру нөмірі бар бақылау</h4>
      <p>Нәтиже сол <code>call_id</code> бар бақылауға оралып, модельдің контекстіне түседі. Кез келген кезеңнің қатесі де дәл осылай, бақылау түрінде қайтады: модель оны оқиды.</p><p>Соңғы сәтсіздік қаптаманың өзіне қатысты: бірден бірнеше шақыру болғанда нөмірлерді шатастырса, модель ауа райын билет бағасы деп қабылдайды. Демек, ықтимал кінәлі үшеу: модель, қаптама және провайдер.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қаптама «құрал аты → схема және орындаушы» тізілімін сақтайды және әр шақыруды талдау, іздеу, тексеру, орындау және бақылау кезеңдерінен өткізеді. Модель (бұзылған JSON, ойдан шығарылған ат, дұрыс емес аргументтер), қаптама (шатасқан нөмір) және провайдер (таймаут, лимит) қателесуі мүмкін; кез келген қате модельге бақылау түрінде қайтады.
</div>

---


## 6-бөлім. Құрал схемасы және аргументтерді тексеру

<p>
  Құралдың сипаттамасы JSON Schema форматында жазылады, бұл JSON деректерін сипаттауға арналған сөздік. Онда өрістердің түрлері, міндетті өрістер, рұқсат етілген мәндер және артық өрістерге тыйым көрсетіледі. Ауа райы үшін ол мынадай:
</p>

```json
{
  "type": "object",
  "properties": {
    "city":  {"type": "string"},
    "units": {"enum": ["C", "F"]}
  },
  "required": ["city"],
  "additionalProperties": false
}
```

<p>
  Схема бойынша шақыру төрт деңгейде тексеріледі. Синтаксис: бұл жалпы JSON ма? Өрістер: міндеттілері бар ма, артығы жоқ па? Түрлер: қала сан емес, жол ма? Мәндер: өлшем бірлігі рұқсат етілген тізімнен бе? Шақыруды әртүрлі жолмен бұзып көріңіз немесе өзіңіздікін жазыңыз.
</p>


<div class="sv-live" id="schLive">
  <div class="sv-live-head"><strong>Интерактив: шақыруды схема бойынша тексеру</strong>
    <p><code>get_weather</code> схемасы: міндетті <code>city</code> өрісі (жол), міндетті емес <code>units</code> («C» немесе «F»), басқа өріс жоқ. Мысалды таңдаңыз немесе аргументтерді өзіңіз жазыңыз.</p></div>
  <div class="sv-btns" id="schPre" style="margin-top:14px"></div>
  <textarea class="tc-json" id="schIn" spellcheck="false" aria-label="get_weather шақыруының аргументтері"></textarea>
  <div class="tc-checks" id="schChecks"></div>
  <div class="tc-msg" id="schMsg"></div>
</div>
<script>
(function () {
  var root = document.getElementById('schLive'); if (!root) return;
  var PRE = [["дұрыс", "{\"city\": \"Астана\", \"units\": \"C\"}"], ["units = \"K\"", "{\"city\": \"Астана\", \"units\": \"K\"}"], ["қала жоқ", "{\"units\": \"C\"}"], ["қала сан түрінде", "{\"city\": 42, \"units\": \"C\"}"], ["артық өріс", "{\"city\": \"Астана\", \"units\": \"C\", \"date\": \"жұма\"}"], ["жақша жоқ", "{\"city\": \"Астана\", \"units\": \"C\""], ["қала атындағы қате", "{\"city\": \"Астанаа\", \"units\": \"C\"}"]], inp = document.getElementById('schIn'), pre = document.getElementById('schPre');
  PRE.forEach(function (p) { var b = document.createElement('button'); b.type = 'button'; b.textContent = p[0];
    b.addEventListener('click', function () { inp.value = p[1]; check(); }); pre.appendChild(b); });
  inp.addEventListener('input', check);
  var NAMES = ['синтаксис', 'өрістер', 'түрлер', 'мәндер'];
  function check() {
    var res = [], msg = '', v;
    Array.prototype.forEach.call(pre.children, function (b, i) { b.classList.toggle('is-on', PRE[i][1] === inp.value); });
    try { v = JSON.parse(inp.value); res.push(true); } catch (e) { res.push(false); msg = 'Бұл JSON емес: қаптама оны талдай алмайды және модельге талдау қатесін қайтарады.'; }
    if (res[0]) {
      if (typeof v !== 'object' || v === null || Array.isArray(v)) { res.push(false); msg = 'Аргументтер жүйелі жақшадағы нысан болуы керек.'; }
      else { var extra = Object.keys(v).filter(function (k) { return k !== 'city' && k !== 'units'; });
        if (!('city' in v)) { res.push(false); msg = 'Міндетті city өрісі жоқ: ауа райы қай қала үшін керегі түсініксіз.'; }
        else if (extra.length) { res.push(false); msg = 'Артық өріс ' + extra.join(', ') + ': ол схемада жоқ, құрал оны қабылдамайды.'; }
        else res.push(true); }
    }
    if (res[1]) { if (typeof v.city !== 'string' || ('units' in v && typeof v.units !== 'string')) { res.push(false); msg = 'city жол болуы керек, ал келген мән: ' + (typeof v.city === 'number' ? 'сан' : typeof v.city) + '.'; } else res.push(true); }
    if (res[2]) { if ('units' in v && v.units !== 'C' && v.units !== 'F') { res.push(false); msg = 'units = "' + v.units + '": тек "C" және "F" рұқсат етілген.'; } else res.push(true); }
    var ok = res.length === 4 && res[3];
    if (ok) msg = v.city === 'Астана' ? 'Шақыру төрт тексерудің бәрінен өтті: қаптама get_weather функциясын орындайды.' :
      'Төрт тексерудің бәрі өтті, бірақ «' + v.city + '» қаласын схема тексере алмайды: ол шындықты емес, пішінді тексереді. Ауа райы сервисі қате қайтарады немесе басқа қаланы табады.';
    document.getElementById('schChecks').innerHTML = NAMES.map(function (n, i) {
      var st = i >= res.length ? 'skip' : res[i] ? 'ok' : 'bad';
      return '<div class="tc-check ' + st + '"><b>' + (st === 'ok' ? '✓ ' : st === 'bad' ? '✗ ' : '· ') + n + '</b>' + ['JSON талданады', 'міндеттілері бар, артығы жоқ', 'сан емес, жол', 'units тізімнен'][i] + '</div>'; }).join('');
    document.getElementById('schMsg').textContent = msg;
  }
  inp.value = PRE[1][1]; check();
})();
</script>

<p>
  Соңғы «Астанаа» мысалы схеманың шегін көрсетеді: ол шындықты емес, пішінді тексереді. Ол мұндай қала бар ма, құрал дұрыс таңдалған ба, пайдаланушыға оны шақыруға рұқсат бар ма және шақыру тапсырманы шеше ме, осыны білмейді. Мұны басқа тәсілдермен тексереді, олар туралы 11-бөлімде.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> JSON Schema түрлерді, міндетті өрістерді, рұқсат етілген мәндерді және артық өрістерге тыйымды сипаттайды. Тексерудің төрт деңгейі бар: синтаксис, өрістер, түрлер, мәндер. Схема шақырудың мағынасына емес, пішініне кепілдік береді: «Астанаа» төрт тексерудің бәрінен өтеді.
</div>

---


## 7-бөлім. Токендер маскасы: модель тыйым салынғанды жаза алмайды

<p>
  6-бөлімдегі тексеру модель шақыруды жазып қойғаннан кейін іске қосылады: шақыру бұзылған болса, тағы бір айналым керек. Модельге қателесуге мүлде мүмкіндік бермеуге де болады. Модель әр токенді ықтималдықтар үлестірімі бойынша таңдайды; таңдау алдында шақыруды дұрыс емес ететін барлық токеннің ықтималдығын нөлге теңестіруге болады. Мұны шектеулі декодтау (constrained decoding) деп атайды. Оны <code>units</code> мәні мысалында қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageMask" tabindex="0">
  <div class="stage-figure">
<svg id="msk" viewBox="0 0 960 480" role="img" aria-label="Токендер маскасы: параметрдің рұқсат етілмеген мәндеріне нөл ықтималдық қойылады, қалғандары қайта нормаланады"><style>#msk { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="msk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="msk-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="msk-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="msk-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="msk-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="pre"><rect x="20" y="18" width="920" height="54" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="38" y="51" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call>{&quot;name&quot;: &quot;get_weather&quot;, &quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;, &quot;units&quot;: &quot;</text><rect x="699.58" y="31" width="22" height="28" rx="4" fill="#C29E08" stroke="#8F7406" stroke-width="1.4"/><text x="710.58" y="51" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">?</text></g><g data-key="axis"><line x1="70" y1="400" x2="560" y2="400" stroke="#5E5850" stroke-width="1.2"/><line x1="70" y1="400" x2="70" y2="130" stroke="#5E5850" stroke-width="1.2"/><line x1="66" y1="400" x2="70" y2="400" stroke="#5E5850" stroke-width="1"/><text x="62" y="404" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,0</text><line x1="66" y1="335" x2="70" y2="335" stroke="#5E5850" stroke-width="1"/><text x="62" y="339" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,2</text><line x1="66" y1="270" x2="70" y2="270" stroke="#5E5850" stroke-width="1"/><text x="62" y="274" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,4</text><line x1="66" y1="205" x2="70" y2="205" stroke="#5E5850" stroke-width="1"/><text x="62" y="209" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,6</text><line x1="66" y1="140" x2="70" y2="140" stroke="#5E5850" stroke-width="1"/><text x="62" y="144" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,8</text><text x="140" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;C&quot;</text><text x="260" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;K&quot;</text><text x="380" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;F&quot;</text><text x="500" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;Celsius&quot;</text><text x="22" y="270" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 22 270.0)">ықтималдық</text><text x="310" y="450" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">келесі токенге үміткерлер</text></g><g data-key="b0" data-only="1"><rect x="100" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="140" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="220" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="260" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="340" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="380" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="460" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="500" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text></g><g data-key="b1" data-only="1"><rect x="100" y="253.75" width="80" height="146.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="140" y="245.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,45</text><rect x="220" y="318.75" width="80" height="81.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="260" y="310.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,25</text><rect x="340" y="335" width="80" height="65" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="380" y="327" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,20</text><rect x="460" y="367.5" width="80" height="32.5" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="500" y="359.5" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,10</text></g><g data-key="xs" data-only="1"><line x1="220" y1="250" x2="300" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="300" y1="250" x2="220" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="460" y1="250" x2="540" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="540" y1="250" x2="460" y2="402" stroke="#C30B0A" stroke-width="3"/></g><g data-key="b3" data-only="1"><rect x="100" y="253.75" width="80" height="146.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="140" y="245.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,45</text><line x1="220" y1="399" x2="300" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="260" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text><rect x="340" y="335" width="80" height="65" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="380" y="327" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,20</text><line x1="460" y1="399" x2="540" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="500" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text></g><g data-key="b4" data-only="1"><rect x="100" y="175" width="80" height="225" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.4"/><text x="140" y="167" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,692</text><line x1="220" y1="399" x2="300" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="260" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text><rect x="340" y="300" width="80" height="100" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.4"/><text x="380" y="292" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,308</text><line x1="460" y1="399" x2="540" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="500" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text></g><g data-key="schema"><rect x="600" y="100" width="340" height="150" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="618" y="126" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПАРАМЕТР СХЕМАСЫ</text><text x="618" y="160" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;units&quot;: {</text><text x="618" y="184" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  &quot;enum&quot;: [&quot;C&quot;, &quot;F&quot;]</text><text x="618" y="208" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">}</text><text x="618" y="236" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">тек "C" мен "F" рұқсат етілген</text></g><g data-key="formula"><rect x="600" y="270" width="340" height="150" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="618" y="296" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ҚАЙТА НОРМАЛАУ</text><foreignObject x="610" y="312" width="320" height="70"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="p'(v) = \dfrac{p(v)}{p(\text{C}) + p(\text{F})}"></span></span></div></foreignObject><text x="618" y="404" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">рұқсат етілгендер қосындысына бөлеміз</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pre axis b0 schema formula" data-focus="pre">
      <div class="step-kicker">1-қадам · келесі токен</div>
      <h4>Модель шақыруды units мәніне дейін жазды</h4>
      <p>Модель <code>get_weather</code> шақыруын жазып, <code>units</code> параметрінің мәніне жетті. Келесі токенді ол мәтіннің кез келген токеніндей, ықтималдықтар үлестірімі бойынша таңдайды. Төменде төрт үміткер бар, ықтималдықтары әзірге көрсетілмеген.</p>
    </div>
    <div class="step-panel" data-on="pre axis b1 schema formula" data-focus="b1">
      <div class="step-kicker">2-қадам · үлестірім</div>
      <h4>Модель толық сенімді емес</h4>
      <p>Модель «C»-ге 0,45, «K»-ге (кельвин) 0,25, «F»-ке 0,20 және «Celsius» сөзіне 0,10 ықтималдық береді. Токенді кездейсоқ таңдаса, шамамен 100 жағдайдың 35-інде құрал түсінбейтін мән шығады: <span class="math-inline" data-tex="0{,}25 + 0{,}10 = 0{,}35"></span>.</p>
    </div>
    <div class="step-panel" data-on="pre axis b1 xs schema formula" data-focus="schema xs">
      <div class="step-kicker">3-қадам · схема</div>
      <h4>Схема тек екі мәнге рұқсат береді</h4>
      <p>Құрал сипаттамасында <code>units</code> тек «C» немесе «F» бола алады деп көрсетілген (<code>enum</code> өрісі). «K» мен «Celsius» шақыруды бұзады: құрал қате қайтарады, агент тағы бір қадам жұмсауға мәжбүр болады.</p>
    </div>
    <div class="step-panel" data-on="pre axis b3 schema formula" data-focus="b3">
      <div class="step-kicker">4-қадам · маска</div>
      <h4>Тыйым салынған токендерге нөл қойылады</h4>
      <p>Шектеулі декодтау токен таңдалмай тұрып схемаға қарайды және JSON-ды дұрыс емес ететіннің бәрінің ықтималдығын нөлге теңестіреді. Енді «K» мен «Celsius» 0 алды. Рұқсат етілгендерде бұрынғы 0,45 пен 0,20 қалды, бірақ қосындысы 1 емес, небәрі 0,65.</p>
    </div>
    <div class="step-panel" data-on="pre axis b4 schema formula" data-focus="b4 formula">
      <div class="step-kicker">5-қадам · қайта нормалау</div>
      <h4>Рұқсат етілгендердің қосындысына бөлеміз</h4>
      <p>Декодтау туралы мақаладағы top-k сияқты, қалған ықтималдықтарды қосындысына бөледі: <span class="math-inline" data-tex="p'(\text{C}) = 0{,}45 / 0{,}65 = 0{,}692"></span>, <span class="math-inline" data-tex="p'(\text{F}) = 0{,}20 / 0{,}65 = 0{,}308"></span>. Қосынды қайтадан 1, ал модель нені таңдаса да, шақырудың пішіні дұрыс болады.</p><p>Пішіні дұрыс, бірақ мағынасы міндетті түрде дұрыс емес: Астанада Цельсий градусы қолданылатынын маска білмейді. Модель «F»-ті таңдаса, схема оны өткізіп жібереді.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


### Қолмен есептейік: маскадан кейінгі қайта нормалау

<p>
  Маска тыйым салынған токендерді нөлге теңестіреді, бірақ қалған ықтималдықтардың қосындысы 1-ден кем болады. Қайтадан үлестірім алу үшін қалған әр ықтималдықты олардың қосындысына бөледі. Бұл декодтау туралы мақаладағы top-k-де болған амалдың өзі.
</p>


<div class="worked-example">
<div class="worked-label">Маскадан кейінгі units мәні</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="p(\text{C}) + p(\text{F}) = 0{,}45 + 0{,}20 = 0{,}65"></div><div class="worked-trace-note">K мен Celsius нөлге теңестірілді</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="p'(v) = \dfrac{p(v)}{p(\text{C}) + p(\text{F})}"></div><div class="worked-trace-note">рұқсат етілгендер қосындысына бөлеміз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">C</div><div class="math-display worked-trace-math" data-tex="p'(\text{C}) = \dfrac{0{,}45}{0{,}65} = 0{,}692"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">F</div><div class="math-display worked-trace-math" data-tex="p'(\text{F}) = \dfrac{0{,}20}{0{,}65} = 0{,}308"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">тексеру</div><div class="math-display worked-trace-math" data-tex="0{,}692 + 0{,}308 = 1"></div><div class="worked-trace-note">қайтадан үлестірім</div></div>
</div>
<p class="worked-reading">C мен F қатынасы өзгерген жоқ: 0,45 / 0,20 = 0,692 / 0,308 = 2,25. Маска тыйым салынғанды алып тастайды, бірақ модельдің рұқсат етілген токендер арасындағы қалауын өзгертпейді.</p>
</div>

<p>
  Маска қай токендерге рұқсат барын қайдан біледі? <code>units</code> мәні үшін бәрі оңай: «C» немесе «F». Ал жалпы жағдайда рұқсат етілгені қай жерде тұрғанымызға байланысты: жолдың ішінде кез келген таңба дерлік болады, кілттен кейін қос нүкте керек, мәннен кейін үтір немесе жабатын жақша, оның үстіне соңғы ашылған жақшаны жабатыны керек. Мұны есте ұстау үшін тексеруге ашық жақшалар стегі қажет. Мұндай автоматты магазиндік автомат (pushdown automaton) деп атайды.
</p>


<div class="sv-live" id="stkLive">
  <div class="sv-live-head"><strong>Интерактив: жақшалар стегі</strong>
    <p>Жүгірткіні шақыру жолының бойымен жылжытыңыз. Келесі таңбаның қандай болуы мүмкін екенін түсіну үшін тексеру қай жақшалар әлі ашық тұрғанын есте сақтауы керек: бұл стек. 7-бөлімдегі маска осылай жұмыс істейді.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="stkSvg" viewBox="0 0 720 200" role="img" aria-label="JSON жолы, орны және ашық жақшалар стегі"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="stkPos"><span>оқылған таңба</span> <output id="stkPosOut"></output></label><input id="stkPos" type="range" min="0" max="48" value="27" step="1"></div>
      <p class="sv-note">Модельдің бір токені бірден бірнеше таңбаны қамтуы мүмкін, мысалы <code>"F"}</code>: мән және жабатын жақша. Сондықтан маска тұтас токендер бойынша емес, әр токеннің таңбалары бойынша тексеріледі.</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('stkSvg'); if (!svg) return;
  var S = "{\"city\": \"Астана\", \"days\": [1, 2], \"units\": \"C\"}", pos = document.getElementById('stkPos');
  pos.addEventListener('input', draw);
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function scan(n) { var st = [], mode = 'value', inStr = false, isKey = false;
    for (var i = 0; i < n; i++) { var c = S[i];
      if (inStr) { if (c === '"') { inStr = false; mode = isKey ? 'colon' : 'after'; } continue; }
      if (c === ' ') continue;
      if (c === '{') { st.push('{'); mode = 'key'; }
      else if (c === '[') { st.push('['); mode = 'value'; }
      else if (c === '}' || c === ']') { st.pop(); mode = st.length ? 'after' : 'done'; }
      else if (c === '"') { inStr = true; isKey = (mode === 'key'); mode = 'str'; }
      else if (c === ':') mode = 'value';
      else if (c === ',') mode = st[st.length - 1] === '{' ? 'key' : 'value';
      else if (/[0-9]/.test(c)) mode = 'num'; }
    return {st: st, mode: mode}; }
  var NEXT = {key: 'тырнақшадағы кілт', colon: 'қос нүкте :', value: 'мән: "…", сан, { немесе [', str: 'тырнақшаға дейінгі кез келген таңба', num: 'цифр, үтір немесе жақша', done: 'ештеңе: JSON жабылды'};
  function draw() { var n = +pos.value; document.getElementById('stkPosOut').textContent = n;
    var r = scan(n), top = r.st[r.st.length - 1];
    var nx = r.mode === 'after' ? 'үтір немесе ' + (top === '{' ? '}' : ']') : NEXT[r.mode];
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 200, fill: '#FFFFFF'}));
    var cw = 13.4;
    for (var i = 0; i < S.length; i++) { var x = 20 + i * cw;
      if (i < n) svg.appendChild(el('rect', {x: x, y: 26, width: cw, height: 30, fill: '#E6EEF8'}));
      svg.appendChild(el('text', {x: x + cw / 2, y: 47, 'font-size': 15, 'text-anchor': 'middle', fill: i < n ? '#111111' : '#B8B2A6', 'font-family': 'Menlo, Consolas, monospace'}, S[i])); }
    svg.appendChild(el('line', {x1: 20 + n * cw, y1: 18, x2: 20 + n * cw, y2: 64, stroke: '#C30B0A', 'stroke-width': 2.5}));
    svg.appendChild(el('text', {x: 20, y: 96, 'font-size': 13, fill: '#5E5850'}, 'стек (төменнен жоғары):'));
    r.st.forEach(function (b, j) { svg.appendChild(el('rect', {x: 260 + j * 56, y: 78, width: 46, height: 40, rx: 6, fill: b === '{' ? '#F3E8B8' : '#E6F2D8', stroke: b === '{' ? '#C29E08' : '#73B222', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: 283 + j * 56, y: 105, 'font-size': 20, 'text-anchor': 'middle', fill: '#111111', 'font-weight': 700}, b)); });
    if (!r.st.length) svg.appendChild(el('text', {x: 260, y: 104, 'font-size': 15, fill: '#5E5850'}, 'бос'));
    svg.appendChild(el('text', {x: 20, y: 160, 'font-size': 15, fill: '#111111'}, 'әрі қарай болады: ' + nx));
  }
  draw();
})();
</script>

<p>
  Екі ескерту бар. Біріншіден, модель токендері JSON таңбаларымен сәйкес келмейді: бір токен мәнді де, жақшаны да бірден жаба алады, сондықтан нақты кітапханалар (мысалы, XGrammar) әр үміткер токенді таңба-таңбамен тексереді және генерация баяуламауы үшін шешімдерді кэштейді. Екіншіден, маска да схема сияқты тек пішінге кепілдік береді. Ол модельге Астана үшін «F»-ті немесе басқа құралды таңдауға кедергі болмайды.
</p>

<p>
  Нақты модельде бәрі шартты мысалдағыдан тынышырақ: промпттағы схема рұқсат етілген мәндерді өзі-ақ меңзейді. <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">Ноутбукта</a> (ондағы сұрау орыс тілінде) Qwen3-0.6B шақырудың дәл сондай басынан кейін «C»-ге 0,953 және «F»-ке 0,046 береді, бірақ 0,0006 кириллицадағы «Эс» әрпіне тиеді: ол латын C әрпіне ұқсайды, ал схемаға сай емес. Маскасыз 10 000 кездейсоқ таңдауда мұндай бұзылған 9 мән кездесті, маскамен бірде-бір рет болған жоқ.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> шектеулі декодтау әр токен алдында рұқсат етілмеген жалғастардың ықтималдығын нөлге теңестіріп, қалғандарын қосындысына бөледі: <span class="math-inline" data-tex="p'(\text{C}) = 0{,}45 / 0{,}65 = 0{,}692"></span>. Не рұқсат етілгенін түсіну үшін маска ашық жақшалар стегін жүргізеді. Шақырудың пішініне кепілдік бар, мағынасына жоқ.
</div>

---


## 8-бөлім. Құралды қалай қосады: кітапхана, REST, MCP

<p>
  <code>get_weather</code> функциясы агентпен бір бағдарламада тұруы мүмкін: онда ол кітапхана функциясы, оның аты, аргументтері және түрлері бар, бірақ оны желі арқылы шақыруға болмайды. Басқа бағдарламалар да пайдалануы үшін оны REST API ретінде ашады: функцияның адресі (<code>GET /weather?city=Астана</code>), жауап форматы (JSON) және қолжеткізу кілті пайда болады. Мұндай API-дің машиналарға арналған сипаттамасы OpenAPI форматында жазылады; оның ішінде де параметрлердің сол JSON схемалары.
</p>

<p>
  Әрі қарай мәселе сұрауды кім жазатынында және кілт кімде болатынында. Үш тәсілмен жасалған бір ауа райы сұрауын қарайық.
</p>


<div class="stage" id="stageWays" tabindex="0">
  <div class="stage-figure">
<svg id="way" viewBox="0 0 960 520" role="img" aria-label="Үш тәсілмен жасалған бір ауа райы сұрауы: curl арқылы REST, function calling және MCP; қолжеткізу кілті қайда сақталады"><style>#way { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="way-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="way-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="way-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="way-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="way-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="rest"><rect x="25" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="165" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">REST және curl</text><rect x="25" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="39" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ЖАЗАДЫ</text><text x="39" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">curl -G https://weather.kz/v1</text><text x="39" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  --data &quot;city=Астана&quot;</text><text x="39" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  -H &quot;X-API-Key: $KEY&quot;</text><line x1="165" y1="182" x2="165" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="25" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="165" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">агент қабықшасы</text><text x="165" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">компьютердегі терминал</text><line x1="165" y1="270" x2="165" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="25" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="165" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Ауа райы API</text><rect x="25" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="165" y="384" font-size="14" fill="#C30B0A" text-anchor="middle" font-weight="700">кілт агент қабықшасында</text></g><g data-key="rest-d"><rect x="25" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="165" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">құралды кім сипаттайды</text><text x="165" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">адамдарға арналған құжат</text></g><g data-key="fc"><rect x="340" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="480" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Function calling</text><rect x="340" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="354" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ЖАЗАДЫ</text><text x="354" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="354" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;arguments&quot;:</text><text x="354" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">   {&quot;city&quot;: &quot;Астана&quot;}}</text><line x1="480" y1="182" x2="480" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="340" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="480" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">қолданба коды</text><text x="480" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">get_weather функциясы</text><line x1="480" y1="270" x2="480" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="340" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="480" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Ауа райы API</text><rect x="340" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="480" y="384" font-size="14" fill="#73B222" text-anchor="middle" font-weight="700">кілт қолданба кодында</text></g><g data-key="fc-d"><rect x="340" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="480" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">құралды кім сипаттайды</text><text x="480" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">қолданба кодындағы JSON схема</text></g><g data-key="mcp"><rect x="655" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="795" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">MCP</text><rect x="655" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="669" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ЖАЗАДЫ</text><text x="669" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools/call</text><text x="669" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="669" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;arguments&quot;: {…}}</text><line x1="795" y1="182" x2="795" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="655" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="795" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">Ауа райы MCP-сервері</text><text x="795" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">API-ге өзі барады</text><line x1="795" y1="270" x2="795" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="655" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="795" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Ауа райы API</text><rect x="655" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="795" y="384" font-size="14" fill="#73B222" text-anchor="middle" font-weight="700">сервердің API-ге өз кілті бар</text></g><g data-key="mcp-d"><rect x="655" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="795" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">құралды кім сипаттайды</text><text x="795" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">сервер өзі: tools/list</text></g><g data-key="rest-risk" data-only="1"><rect x="25" y="404" width="280" height="38" rx="8" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="165" y="428" font-size="13.5" fill="#9C0908" text-anchor="middle" font-weight="700">агент кілтті оқи алады</text></g><g data-key="mcp-list" data-only="1"><rect x="655" y="404" width="280" height="38" rx="8" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="795" y="428" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">модель бірде-бір кілтті көрмейді</text></g><g data-key="fc-note" data-only="1"><rect x="340" y="404" width="280" height="38" rx="8" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="480" y="428" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">модель тек ат пен аргумент жазады</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="rest rest-d" data-focus="rest">
      <div class="step-kicker">1-қадам · REST</div>
      <h4>REST: модель HTTP сұрауын өзі жазады</h4>
      <p>Тапсырма сол: Астанадағы ауа райы. Ауа райы сервисінің REST API-і бар: адрес, параметрлер, тақырыптағы қолжеткізу кілті. Терминалы бар кодқа арналған агент құжаттаманы оқып, <code>curl</code> командасын өзі жаза алады: адрес, қала, кілт.</p><p>Бұл ең қарапайым жол: ешқандай дайындық керек емес, модель бағдарламашы сияқты жай ғана команда жазады.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk" data-focus="rest-risk">
      <div class="step-kicker">2-қадам · тәуекел</div>
      <h4>Кілт агенттің қолында болады</h4>
      <p>Команда жұмыс істеуі үшін кілт агенттің қабықшасында (орта айнымалысында) тұруы керек. Демек, агент оны оқи алады, жауапта шығарып жіберуі немесе басқа жерге жіберуі мүмкін, мысалы табылған бетте зиянды нұсқау болса. Оған қоса, модель адресті, параметрлердің аттарын және жауап форматын өзі білуі керек.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note" data-focus="fc fc-note">
      <div class="step-kicker">3-қадам · function calling</div>
      <h4>Function calling: модель тек ат пен аргументтерді жазады</h4>
      <p>Екінші тәсілді 3-бөлімде көрдік. Қолданба әзірлеушісі функцияны JSON схемамен сипаттайды және оның кодын, соның ішінде кілтпен жұмысты жазады. Модель тек сипаттаманы көреді және <code>{"name": "get_weather", "arguments": {...}}</code> жазады. API адресі мен кілт қолданбаның ішінде қалады.</p><p>Кемшілігі: схема бір қолданбаның кодында сақталады. Сол құрал басқа чат-ботта пайда болуы үшін оны сонда қайтадан сипаттауға тура келеді.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note mcp mcp-d" data-focus="mcp">
      <div class="step-kicker">4-қадам · MCP</div>
      <h4>MCP: құралдар бөлек серверде</h4>
      <p>MCP (Model Context Protocol) құралдарды бөлек серверге шығарады. Қолданба серверден «сенде қандай құралдар бар?» деп сұрайды (<code>tools/list</code>), аттарын, сипаттамаларын және схемаларын алады, содан кейін керегін шақырады (<code>tools/call</code>). Ауа райының бір сервері MCP-ді түсінетін кез келген қолданбаға қосылады: Claude, Cursor, өз агентіңіз.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note mcp mcp-d mcp-list" data-focus="mcp-list">
      <div class="step-kicker">5-қадам · кілттер</div>
      <h4>MCP-серверде екі түрлі кілт бар</h4>
      <p>Агент серверге өз кілтін көрсетеді, ал сервер ауа райы API-іне басқа, өзінің кілтімен барады. Модель олардың екеуін де көрмейді, тіпті агент «бұзылып» кетсе де, ауа райы API-інің кілтін білмейді. Кімге қай құралдарға рұқсат барын да сервер шешеді.</p><p>«Құралды кім сипаттайды» деген жолдың қорытындысы: REST-те бұл адамдарға арналған құжаттама, function calling-те қолданба кодындағы схема, MCP-де өз құралдарын сервердің өзі айтады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  REST пен MCP бірге қолданылады: MCP-сервер көбіне кәдімгі REST API-дің алдында тұрады, ал FastMCP сияқты кітапханалар OpenAPI сипаттамасындағы әр операцияны MCP құралына автоматты түрде айналдырады. Айырмашылық интерфейстің кімге арналғанында:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th></th><th>OpenAPI сипаттамасы бар REST API</th><th>MCP</th></tr>
  <tr><td>ортақ жағы</td><td>параметрлердің аттары, сипаттамалары және JSON схемалары</td><td>сол</td></tr>
  <tr><td>құралдар туралы қалай біледі</td><td>OpenAPI құжатын жүктеп алу</td><td>серверден сұрау: <code>tools/list</code></td></tr>
  <tr><td>қалай шақырады</td><td>HTTP әдісі, адрес және параметрлер</td><td>аты мен аргументтері бар <code>tools/call</code></td></tr>
  <tr><td>кілттер</td><td>клиент кілтін API-ге өзі көрсетеді</td><td>клиент кілтін MCP-серверге көрсетеді, ал сервердің API-ге өз кілті бар</td></tr>
  <tr><td>тағы не істей алады</td><td>тек HTTP операциялары</td><td>ресурстар (файлдар, деректер) және дайын промпттар да бар</td></tr>
</table></div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> REST API бағдарламаларға арналған HTTP операцияларын сипаттайды; терминалы бар агент оны <code>curl</code> арқылы тікелей шақыра алады, бірақ онда кілт агенттің қолында болады. Function calling-те модель тек ат пен аргументтерді жазады, ал кілт қолданбада қалады. MCP құралдарды серверге шығарады: ол құралдар тізімін өзі айтады (<code>tools/list</code>), шақыруларды орындайды (<code>tools/call</code>) және API-ге өз кілтін сақтайды; модель бірде-бір кілтті көрмейді.
</div>

---


## 9-бөлім. Бірінен соң бірі немесе параллель

<p>
  Біздің тапсырмада үш сұрақ бар: ауа райы, күнтізбе, билет. Модель оларды бір-бірлеп сұраса, әр шақыру өз генерациясы мен өз құралын күтеді. Бірақ бұл үш шақыру бір-біріне тәуелді емес, сондықтан модель үшеуін бір жауапта сұрай алады; қаптама оларды бір мезгілде орындап, нәтижелерді нөмірлері бойынша қайтарады.
</p>


<div class="sv-live" id="timeLive">
  <div class="sv-live-head"><strong>Интерактив: бірінен соң бірі немесе параллель</strong>
    <p>Жасыл жолақтар: модель жауап генерациялап жатыр, көк жолақтар: құрал жұмыс істеп жатыр. Шақырулар бір-біріне тәуелді болмаса, модель олардың бәрін бірден сұрай алады.</p></div>
  <div class="sv-btns" id="timeMode" style="margin-top:14px"></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="timeSvg" viewBox="0 0 720 250" role="img" aria-label="Шақырулардың уақыт шкаласы"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="tGen"><span>модель генерациясы, с</span> <output id="tGenOut"></output></label><input id="tGen" type="range" min="0.2" max="2" value="0.8" step="0.1"></div>
      <div class="sv-control"><label for="tW"><span>ауа райы, с</span> <output id="tWOut"></output></label><input id="tW" type="range" min="0.2" max="3" value="1.2" step="0.1"></div>
      <div class="sv-control"><label for="tC"><span>күнтізбе, с</span> <output id="tCOut"></output></label><input id="tC" type="range" min="0.2" max="3" value="0.9" step="0.1"></div>
      <div class="sv-control"><label for="tF"><span>билеттер, с</span> <output id="tFOut"></output></label><input id="tF" type="range" min="0.2" max="3" value="1.1" step="0.1"></div>
      <div class="sv-metrics"><div class="sv-metric"><span>барлығы, с</span><strong id="tTot">—</strong></div><div class="sv-metric"><span>бірінен соң бірі, с</span><strong id="tSer">—</strong></div><div class="sv-metric"><span>ұтыс, с</span><strong id="tGain">—</strong></div></div>
      <p class="sv-note" id="tNote"></p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('timeSvg'); if (!svg) return;
  var mode = 'serial', modes = [['serial', 'сапар: бірінен соң бірі'], ['parallel', 'сапар: параллель'], ['chain', 'ақша қайтару: тізбек']];
  var mb = document.getElementById('timeMode');
  modes.forEach(function (m) { var b = document.createElement('button'); b.type = 'button'; b.textContent = m[1]; b.dataset.m = m[0];
    b.addEventListener('click', function () { mode = m[0]; draw(); }); mb.appendChild(b); });
  var ids = ['tGen', 'tW', 'tC', 'tF']; ids.forEach(function (i) { document.getElementById(i).addEventListener('input', draw); });
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function f1(v) { return v.toFixed(1).replace('.', ','); }
  function draw() {
    var v = ids.map(function (i) { var e = document.getElementById(i); document.getElementById(i + 'Out').textContent = f1(+e.value); return +e.value; });
    var G = v[0], tools = mode === 'chain' ? [['клиент', v[1]], ['тапсырыс', v[2]], ['қайтару', v[3]]] : [['ауа райы', v[1]], ['күнтізбе', v[2]], ['билеттер', v[3]]];
    Array.prototype.forEach.call(mb.children, function (b) { b.classList.toggle('is-on', b.dataset.m === mode); });
    var bars = [], t = 0, total, formula;
    if (mode === 'parallel') {
      bars.push(['модель', 0, G, 'gen']); var mx = 0;
      tools.forEach(function (x) { bars.push([x[0], G, x[1], 'tool']); mx = Math.max(mx, x[1]); });
      bars.push(['модель', G + mx, G, 'gen']); total = 2 * G + mx; formula = '2 × ' + f1(G) + ' + max = ' + f1(total);
    } else {
      tools.forEach(function (x) { bars.push(['модель', t, G, 'gen']); t += G; bars.push([x[0], t, x[1], 'tool']); t += x[1]; });
      bars.push(['модель', t, G, 'gen']); total = t + G; formula = '4 × ' + f1(G) + ' + қосынды = ' + f1(total);
    }
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 250, fill: '#FFFFFF'}));
    var rows = ['модель'].concat(tools.map(function (x) { return x[0]; })), X0 = 90, W = 610, sc = W / Math.max(8, total);
    rows.forEach(function (r, i) { svg.appendChild(el('text', {x: X0 - 8, y: 40 + i * 44, 'font-size': 13, 'text-anchor': 'end', fill: '#111111'}, r)); });
    bars.forEach(function (b) { var i = rows.indexOf(b[0]);
      svg.appendChild(el('rect', {x: X0 + b[1] * sc, y: 24 + i * 44, width: Math.max(b[2] * sc - 1, 2), height: 24, rx: 4,
        fill: b[3] === 'gen' ? '#E6F2D8' : '#E6EEF8', stroke: b[3] === 'gen' ? '#73B222' : '#3576C0', 'stroke-width': 1.3})); });
    for (var s = 0; s <= Math.max(8, total); s += 1) { var x = X0 + s * sc;
      svg.appendChild(el('line', {x1: x, y1: 200, x2: x, y2: 205, stroke: '#5E5850'}));
      svg.appendChild(el('text', {x: x, y: 220, 'font-size': 12, 'text-anchor': 'middle', fill: '#5E5850'}, String(s))); }
    svg.appendChild(el('line', {x1: X0, y1: 200, x2: X0 + W, y2: 200, stroke: '#5E5850'}));
    svg.appendChild(el('line', {x1: X0 + total * sc, y1: 14, x2: X0 + total * sc, y2: 200, stroke: '#C30B0A', 'stroke-width': 2, 'stroke-dasharray': '5 3'}));
    svg.appendChild(el('text', {x: X0 + W / 2, y: 242, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#5E5850'}, 'секунд'));
    document.getElementById('tTot').textContent = f1(total);
    var ser = 4 * G + v[1] + v[2] + v[3]; document.getElementById('tSer').textContent = f1(ser);
    document.getElementById('tGain').textContent = f1(ser - total);
    document.getElementById('tNote').textContent = formula + ' с. ' + (mode === 'chain' ? 'Тапсырыстарды табу үшін клиент нөмірі, ал ақша қайтару үшін тапсырыс нөмірі керек: әр шақыру алдыңғысын күтеді, сондықтан параллель орындауға болмайды.' :
      mode === 'parallel' ? 'Модельдің бір жауабында үш тәуелсіз шақыру бар: ең баяу құралды ғана күтеміз. Қаптама нәтижелерді call_id бойынша сәйкестендіреді.' :
      'Ауа райы, күнтізбе және билеттер бір-біріне тәуелді болмаса да, әр шақыру өз генерациясы мен өз құралын күтеді.');
  }
  draw();
})();
</script>


### Қолмен есептейік: 6,4 секунд және 2,8

<p>
  Модельдің әр генерациясы 0,8 с алсын, ал құралдар 1,2 с (ауа райы), 0,9 с (күнтізбе) және 1,1 с (билеттер) ішінде жауап берсін. Сандар шартты.
</p>


<div class="worked-example">
<div class="worked-label">Жауап уақыты</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">бірінен соң бірі</div><div class="math-display worked-trace-math" data-tex="T = 4\,g + t_1 + t_2 + t_3"></div><div class="worked-trace-note">төрт генерация: әр шақыру алдында және жауап алдында</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="T = 4 \cdot 0{,}8 + 1{,}2 + 0{,}9 + 1{,}1 = 3{,}2 + 3{,}2 = 6{,}4"></div><div class="worked-trace-note">секунд</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">параллель</div><div class="math-display worked-trace-math" data-tex="T = 2\,g + \max(t_1, t_2, t_3)"></div><div class="worked-trace-note">үш шақыруы бар бір генерация, ең баяуын күту, жауапты генерациялау</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="T = 2 \cdot 0{,}8 + 1{,}2 = 2{,}8"></div><div class="worked-trace-note">2,3 есе жылдам</div></div>
</div>
<p class="worked-reading">Ұтыс құралдардың жылдамдауынан емес, модель төрт емес, екі рет генерация жасап, ең баяу құралды ғана күтетіндіктен шықты.</p>
</div>

<p>
  Бәрін бірдей параллель орындауға болмайды. Тапсырыстың ақшасын қайтару үшін оның нөмірі, ал тапсырыстарды табу үшін клиент нөмірі керек: әр шақыру алдыңғысының нәтижесін күтеді. Тағы бір шарт: параллель шақырулар бір-біріне кедергі жасамауы керек. Бір картадан бір мезгілде жасалған екі сатып алу қалдық тексеруінен өтіп кетуі мүмкін, ал қалдық олардың тек біреуіне жетеді.
</p>


<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> тәуелсіз шақыруларды модель бір жауапта сұрайды, қаптама оларды бір мезгілде орындайды және нәтижелерді нөмірлері бойынша сәйкестендіреді: <span class="math-inline" data-tex="4 \cdot 0{,}8 + 3{,}2 = 6{,}4"></span> с орнына <span class="math-inline" data-tex="2 \cdot 0{,}8 + 1{,}2 = 2{,}8"></span> с. Тәуелді шақырулар (клиент, тапсырыстар, қайтару) тек бірінен соң бірі орындалады.
</div>

---


## 10-бөлім. Код құрал ретінде

<p>
  Әр жеке құрал бір операция орындайды. Ал код операцияларды біріктіре алады: цикл, айнымалылар, шарттар, дайын кітапханалар, бәрі бір әрекетте. Сондықтан кодты метақұрал деп атайды: ол арқылы басқа құралдарды шақырады. Қарапайым тапсырманы қадам-қадаммен қарайық.
</p>


<div class="stage" id="stageCode" tabindex="0">
  <div class="stage-figure">
<svg id="cod" viewBox="0 0 960 500" role="img" aria-label="Жеті чектің қосындысы: бір-бір құралдан модельді тоғыз рет шақыру немесе кодпен екі рет шақыру"><style>#cod { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="cod-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cod-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cod-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="cod-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="cod-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="lbox"><rect x="20" y="16" width="450" height="384" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="38" y="42" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІР-БІРЛЕП ШАҚЫРУ</text></g><g data-key="rbox"><rect x="490" y="16" width="450" height="384" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="508" y="42" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">БІР КОД ҮЗІНДІСІ</text></g><g data-key="l7"><circle cx="50" cy="71" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="76" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="70" y="76" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(1)</text><text x="450" y="76" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">4 250 ₸</text><circle cx="50" cy="101" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="106" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="70" y="106" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(2)</text><text x="450" y="106" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">1 890 ₸</text><circle cx="50" cy="131" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="136" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="70" y="136" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(3)</text><text x="450" y="136" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">12 400 ₸</text><circle cx="50" cy="161" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="166" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">4</text><text x="70" y="166" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(4)</text><text x="450" y="166" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">3 100 ₸</text><circle cx="50" cy="191" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="196" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">5</text><text x="70" y="196" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(5)</text><text x="450" y="196" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">760 ₸</text><circle cx="50" cy="221" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="226" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">6</text><text x="70" y="226" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(6)</text><text x="450" y="226" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">5 980 ₸</text><circle cx="50" cy="251" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="256" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">7</text><text x="70" y="256" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(7)</text><text x="450" y="256" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">2 300 ₸</text></g><g data-key="l9"><circle cx="50" cy="281" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="286" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">8</text><text x="70" y="286" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">calculator(4250 + … + 2300)</text><text x="450" y="286" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">30 680 ₸</text><circle cx="50" cy="311" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="316" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">9</text><text x="70" y="316" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">пайдаланушыға жауап</text><text x="450" y="316" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700"></text></g><g data-key="lcnt"><rect x="38" y="352" width="414" height="36" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="245" y="376" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">модель шақырылды: 9</text></g><g data-key="rcode"><rect x="508" y="58" width="414" height="120" rx="8" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="522" y="86" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">total = 0</text><text x="522" y="110" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">for i in range(1, 8):</text><text x="522" y="134" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">    total += get_receipt(i)[&quot;sum&quot;]</text><text x="522" y="158" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">print(total)</text></g><g data-key="r2"><circle cx="520" cy="209" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="520" y="214" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="540" y="214" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(жоғарыдағы код)</text><text x="920" y="214" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">30 680 ₸</text><circle cx="520" cy="239" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="520" y="244" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="540" y="244" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">пайдаланушыға жауап</text><text x="920" y="244" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700"></text><text x="508" y="290" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">цикл мен қосу құралды бір рет</text><text x="508" y="310" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">шақырудың ішінде орындалды</text></g><g data-key="rcnt"><rect x="508" y="352" width="414" height="36" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="715" y="376" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">модель шақырылды: 2</text></g><g data-key="band"><rect x="20" y="414" width="920" height="76" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/></g><g data-key="c1" data-only="1"><text x="38" y="440" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ТАПСЫРМА: БІР АПТАДА ҚАНША ЖҰМСАДЫМ? ЖЕТІ ЧЕК</text><rect x="38" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="73.75" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">4 250 ₸</text><rect x="117.51" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="153.26" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">1 890 ₸</text><rect x="197.02" y="452" width="79.44" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.74" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">12 400 ₸</text><rect x="284.46" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="320.21" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">3 100 ₸</text><rect x="363.97" y="452" width="55.65" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="391.79" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">760 ₸</text><rect x="427.62" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="463.37" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">5 980 ₸</text><rect x="507.13" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="542.88" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">2 300 ₸</text></g><g data-key="c2" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Әр чек: модель шақыру жазады, қаптама орындайды, модель нәтижені оқиды.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Жеті чек = осындай жеті айналым.</text></g><g data-key="c3" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Оған калькулятор мен жауап қосылады: модель 9 рет шақырылады.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Әр шақыру бүкіл өсіп жатқан контексті қайта оқиды.</text></g><g data-key="c4" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Модель қысқа бағдарлама жазады: чектер бойынша цикл және қосынды.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Қаптама оны тұтас орындайды: модель 9 емес, 2 рет шақырылады.</text></g><g data-key="c5" data-only="1"><rect x="20" y="414" width="920" height="76" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="38" y="440" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">МҮМКІНДІКТІҢ ҚҰНЫ</text><text x="38" y="470" font-size="14" fill="#111111" text-anchor="start" font-weight="400">Код бәрін істей алады: файл өшіру, желіге шығу, шексіз айналу. Сондықтан құмсалғыш, лимит, журнал керек.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c1" data-focus="c1">
      <div class="step-kicker">1-қадам · тапсырма</div>
      <h4>Бір аптада қанша жұмсалды</h4>
      <p>Пайдаланушы бір аптада қанша жұмсағанын сұрайды. Қолданбада жеті чек бар, және чекті нөмірі бойынша қайтаратын <code>get_receipt(i)</code> құралы бар. Сомалары төменде: 760 ₸-ден 12 400 ₸-ге дейін.</p><p>Тапсырманы екі тәсілмен шешеміз: сол жақта құралдарды кәдімгі шақырулар, оң жақта бір код үзіндісі.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 band c2" data-focus="l7">
      <div class="step-kicker">2-қадам · бір-бірлеп</div>
      <h4>Жеті чек: жеті айналым</h4>
      <p>Модель <code>get_receipt(1)</code> шақырады, нәтижені күтеді, оқиды, <code>get_receipt(2)</code> шақырады, осылай жеті рет. Әр айналым 3-бөлімдегідей: модель шақыруды токендермен жазады, қаптама генерацияны тоқтатады, шақыруды орындайды, нәтижені қайтарады.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt band c3" data-focus="l9 lcnt">
      <div class="step-kicker">3-қадам · қорытынды</div>
      <h4>Модельді тоғыз рет шақыру</h4>
      <p>Жеті чектен кейін сомаларды қосу (калькулятор) және жауап жазу қалады. Барлығы модель 9 рет шақырылады: 7 чек + 1 қосынды + 1 жауап. Әр шақыру бүкіл контексті қайта оқиды, ал контекст әр чекпен өсе береді, сондықтан бұл жол баяу әрі қымбат.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c4" data-focus="rcode r2 rcnt">
      <div class="step-kicker">4-қадам · код</div>
      <h4>Жеті шақырудың орнына бір код үзіндісі</h4>
      <p>Құралдардың арасында «кодты орындау» болса, модель цикл жаза алады: жеті чекті аралап, сомаларын қосады. Қаптама бағдарламаны тұтас орындап, 30 680 ₸ қайтарады. Модель 2 рет шақырылады: код және жауап.</p><p>Код көптеген жеке шақыруды керек ететін нәрсені біріктіреді: циклдер, айнымалылар, шарттар, дайын кітапханалар. Мұндай тәсіл CodeAct (код әрекет ретінде) деп аталады.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c5" data-focus="c5">
      <div class="step-kicker">5-қадам · құны</div>
      <h4>Код бәрін істей алады, сондықтан қауіпті</h4>
      <p>Тар <code>get_receipt(i)</code> құралы тек чек оқи алады. Код компьютер істей алатынның бәрін істейді: файлдарды өшіреді, желіге шығады, процестерді іске қосады. Кодты алдын ала тексеру аргументтерді схема бойынша тексергендей (6-бөлім) дәл болмайды.</p><p>Сондықтан кодты құмсалғышта (sandbox, маңызды нәрсеге қолы жетпейтін оқшау орта), уақыт пен жад лимиттерімен, рұқсаттармен және барлық әрекеттің журналымен іске қосады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>


### Қолмен есептейік: модель неше рет шақырылады


<div class="worked-example">
<div class="worked-label">Жеті чек</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">бір-бірлеп</div><div class="math-display worked-trace-math" data-tex="n = 7 + 1 + 1 = 9"></div><div class="worked-trace-note">жеті чек, қосынды, жауап</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">кодпен</div><div class="math-display worked-trace-math" data-tex="n = 1 + 1 = 2"></div><div class="worked-trace-note">бағдарлама және жауап</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="4\,250 + 1\,890 + 12\,400 + 3\,100 + 760 + 5\,980 + 2\,300 = 30\,680"></div><div class="worked-trace-note">теңге, екі тәсілде де бірдей</div></div>
</div>
<p class="worked-reading">Модельді әр шақыру бүкіл контексті қайта оқиды, сондықтан 9 шақыру мен 2 шақырудың айырмасы уақытта да, ақшада да көрінеді (агенттер туралы мақаланың 10-бөлімі).</p>
</div>

<p>
  Модель код арқылы әрекет ететін тәсіл CodeAct деп аталады (Wang және т.б., 2024). Олардың салыстыруында көрсетілген 8 модельдің 8-інде код шешілген тапсырмалардың ең жақсы үлесін, сол 8-дің 7-інде ең аз қадам берді; тексерілген 17 модельдің ішінде екеуі де 12 модельде орындалды. Кодтың қасиеттері және олармен не істейтіні:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>кодтың қасиеті</th><th>нені білдіреді</th><th>не істейді</th></tr>
  <tr><td>мүмкіндігі кең</td><td>бір әрекетте циклдер, айнымалылар, кітапханалар</td><td>деректерді көп қадаммен өңдеуді кодқа тапсырады</td></tr>
  <tr><td>шектеу қиын</td><td>ықтимал әрекет тым көп, схемамен сипаттау мүмкін емес</td><td>аргументтерді емес, нәтижені тексереді</td></tr>
  <tr><td>қатесі қымбат</td><td>файлдар, желі, процестер</td><td>құмсалғыш, лимиттер, рұқсаттар, әрекеттер журналы</td></tr>
</table></div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> код бір әрекетте көп операцияны біріктіреді: жеті чектің қосындысы үшін модель 9 емес, 2 рет шақырылады. Кодтың мүмкіндігі кең, бірақ оны схемамен шектеу қиын, қателері қымбат, сондықтан оны құмсалғышта, лимиттермен, рұқсаттармен және журналмен іске қосады.
</div>

---


## 11-бөлім. Агенттің құралдарды жақсы қолданатынын қалай тексереді

<p>
  Бір сәтті іске қосу ештеңені дәлелдемейді. Шақыру қарапайымнан күрделіге қарай төрт деңгейде тексеріледі:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>деңгей</th><th>сұрақ</th><th>орындау керек пе</th><th>типтік қате</th></tr>
  <tr><td>таңдау</td><td>құрал дұрыс па?</td><td>жоқ</td><td>артық немесе қалып кеткен шақыру</td></tr>
  <tr><td>аргументтер</td><td>мәндер дұрыс па?</td><td>жоқ</td><td>басқа өріс немесе мән</td></tr>
  <tr><td>траектория</td><td>реті дұрыс па?</td><td>әдетте иә</td><td>тәуелділік бұзылған</td></tr>
  <tr><td>тапсырма</td><td>мақсатқа жетті ме?</td><td>иә</td><td>шындыққа ұқсас, бірақ қате жауап</td></tr>
</table></div>

<p>
  Алғашқы екі деңгей үшін ештеңені іске қосудың қажеті жоқ: модельдің шақыруын дұрысымен салыстыру жеткілікті (Berkeley Function Calling Leaderboard, BFCL осылай жұмыс істейді). Оның санаттары нақты неден қателесуге болатынын жақсы көрсетеді. Дұрыс жауапты ашпас бұрын өзіңіз тауып көріңіз.
</p>


<div class="sv-live" id="bfLive">
  <div class="sv-live-head"><strong>Интерактив: құрал шақыруын қалай тексереді</strong>
    <p>Berkeley Function Calling Leaderboard (BFCL) тестілерінің санаттары. Санатты таңдап, қай шақыру дұрыс екенін ойланыңыз да, жауабын ашыңыз.</p></div>
  <div class="sv-btns" id="bfCats" style="margin-top:14px"></div>
  <div class="tc-card" id="bfCard"></div>
  <div class="sv-btns" style="margin-top:10px"><button type="button" id="bfShow">дұрыс жауапты көрсету</button></div>
</div>
<script>
(function () {
  var root = document.getElementById('bfLive'); if (!root) return;
  var B = [["қарапайым", "Астанада ауа райы қандай?", ["get_weather(city, units)"], ["get_weather(city=\"Астана\")"], "бір құрал, бір шақыру: аты мен аргументтері дұрыс па"], ["бірнешеуінен таңдау", "Астанаға билет қанша тұрады?", ["get_weather(city, units)", "search_flights(from_, to, date)"], ["search_flights(from_=\"ALA\", to=\"NQZ\")"], "құрал бірнешеу, керегін таңдау керек"], ["параллель", "Астана мен Алматыда ауа райы қандай?", ["get_weather(city, units)"], ["get_weather(city=\"Астана\")", "get_weather(city=\"Алматы\")"], "бір жауапта бір құралды екі рет шақыру керек"], ["бірнешеуі параллель", "Астанадағы ауа райы және сонда жұмаға билет", ["get_weather(city, units)", "search_flights(from_, to, date)"], ["get_weather(city=\"Астана\")", "search_flights(from_=\"ALA\", to=\"NQZ\", date=\"жұма\")"], "бір жауапта екі түрлі құрал"], ["сәйкес құрал жоқ", "2 × 3 қанша болады?", ["add(a, b)"], ["шақыру жоқ: «бұл құрал көбейте алмайды»"], "дұрыс жауап: ештеңе шақырмау; add(2, 3) қате болар еді"], ["параметр жетіспейді", "Астанаға билет сатып ал", ["buy_ticket(to, date, time)"], ["шақыру жоқ: күні мен уақытын сұрау"], "көп реплика тесті: модель ойдан шығармай, сұрауы керек"]], cur = 0, open = false, cats = document.getElementById('bfCats');
  function esc(s) { return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
  B.forEach(function (b, i) { var x = document.createElement('button'); x.type = 'button'; x.textContent = b[0];
    x.addEventListener('click', function () { cur = i; open = false; draw(); }); cats.appendChild(x); });
  document.getElementById('bfShow').addEventListener('click', function () { open = !open; draw(); });
  function draw() { var b = B[cur];
    Array.prototype.forEach.call(cats.children, function (x, i) { x.classList.toggle('is-on', i === cur); });
    document.getElementById('bfShow').textContent = open ? 'жауапты жасыру' : 'дұрыс жауапты көрсету';
    document.getElementById('bfCard').innerHTML =
      '<div class="tc-row"><span>сұрау</span><span><b>' + esc(b[1]) + '</b></span></div>' +
      '<div class="tc-row"><span>құралдар</span><span>' + b[2].map(function (f) { return '<code>' + esc(f) + '</code>'; }).join(' ') + '</span></div>' +
      '<div class="tc-row"><span>дұрысы</span><span>' + (open ? b[3].map(function (f) { return '<code>' + esc(f) + '</code>'; }).join('<br>') : '…') + '</span></div>' +
      '<div class="tc-row"><span>не тексеріледі</span><span>' + (open ? esc(b[4]) : '…') + '</span></div>'; }
  draw();
})();
</script>

<p>
  Модельдерге ең қиыны соңғы екі санат: онда дұрыс жауап ештеңе шақырмау. Енді біздің сапардағы алты типтік сәтсіздікті және олардың әрқайсысы қай деңгейде байқалатынын қарайық. Ноутбукта шағын Qwen3-0.6B осындай 4 тестінің 2-інен өтті: параллель шақыруды жасамады, ал 6 × 7-ні <code>add</code> арқылы есептемек болды.
</p>


<div class="stage" id="stageFail" tabindex="0">
  <div class="stage-figure">
<svg id="fal" viewBox="0 0 960 480" role="img" aria-label="Құрал шақырудың алты типтік сәтсіздігі және төрт тексеру деңгейі"><style>#fal { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fal-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fal-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fal-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="fal-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="fal-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="20" y="16" width="620" height="74" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="36" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПАЙДАЛАНУШЫ СҰРАУЫ</text><rect x="20" y="102" width="620" height="132" rx="9" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="36" y="124" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">АГЕНТ НЕ ІСТЕДІ</text><rect x="20" y="246" width="620" height="112" rx="9" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="36" y="268" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">ҚАЛАЙ КЕРЕК</text></g><g data-key="f1" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Жұмаға Астанаға билет қанша тұрады?</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather(city=&quot;Астана&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ −12 °C, қар</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               date=&quot;жұма&quot;)</text></g><g data-key="f2" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Астанадан қонақүй брондап бер</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">book_hotel(city=&quot;Астана&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ қате: book_hotel құралы жоқ</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Жауап: «қонақүй брондай алмаймын»</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">немесе search_web арқылы нұсқа табу</text></g><g data-key="f3" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Бизнес-класс билетін тауып бер</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               class=&quot;бизнес&quot;)</text><text x="36" y="208" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ қате: артық class өрісі</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               cabin=&quot;business&quot;)</text></g><g data-key="f4" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Соңғы тапсырысымның ақшасын қайтар</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">refund(order_id=&quot;соңғы&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ қате: тапсырыс табылмады</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">find_customer() → list_orders(id) →</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">refund(order_id=&quot;A-512&quot;)</text></g><g data-key="f5" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Астанаға билет қанша тұрады?</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(...) → таймаут</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(...) → таймаут  × 5</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Күтіп, 1–2 рет қайталау,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">сосын пайдаланушыға адал айту</text></g><g data-key="f6" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Астанаға билет сатып ал</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">buy_ticket(date=&quot;жұма&quot;, time=&quot;06:10&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ 06:10-ға билет сатып алынды</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Сұрау: қай күнге, қай уақытқа?</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Сатып алу қайтпайды, болжауға болмайды</text></g><g data-key="ladder"><rect x="660" y="16" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="46" font-size="16" fill="#111111" text-anchor="start" font-weight="700">1. Құралды таңдау</text><text x="680" y="70" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">құрал дұрыс па, керек пе</text><rect x="660" y="104" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="134" font-size="16" fill="#111111" text-anchor="start" font-weight="700">2. Аргументтер</text><text x="680" y="158" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">схемаға сай өріс пен мән</text><rect x="660" y="192" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="222" font-size="16" fill="#111111" text-anchor="start" font-weight="700">3. Шақырулар реті</text><text x="680" y="246" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">не неге тәуелді</text><rect x="660" y="280" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="310" font-size="16" fill="#111111" text-anchor="start" font-weight="700">4. Тапсырма нәтижесі</text><text x="680" y="334" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">сұралған іс орындалды ма</text></g><g data-key="hl1" data-only="1"><rect x="660" y="16" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="46" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← осында</text></g><g data-key="hl2" data-only="1"><rect x="660" y="104" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="134" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← осында</text></g><g data-key="hl3" data-only="1"><rect x="660" y="192" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="222" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← осында</text></g><g data-key="hl4" data-only="1"><rect x="660" y="280" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="310" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← осында</text></g><g data-key="n1"><rect x="20" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="170" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">1. Басқа құрал</text></g><g data-key="n2"><rect x="330" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">2. Жоқ құрал</text></g><g data-key="n3"><rect x="640" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="790" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">3. Ойдан шығарылған өріс</text></g><g data-key="n4"><rect x="20" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="170" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">4. Дұрыс емес рет</text></g><g data-key="n5"><rect x="330" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">5. Бұзылған шақыруды қайталау</text></g><g data-key="n6"><rect x="640" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="790" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">6. Сұраудың орнына болжау</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame ladder f1 hl1 n1" data-focus="hl1 n1">
      <div class="step-kicker">1-қадам · 1-сәтсіздік</div>
      <h4>Сұрақ баға туралы, шақыру ауа райына</h4>
      <p>Модель құралды сұрақтың мағынасы бойынша емес, ұқсас сөз («Астана») бойынша таңдады. Шақырудың пішіні дұрыс, схема оны өткізіп жібереді, бірақ жауап басқа нәрсе туралы болады. Мұны бірінші деңгейдегі тексеру байқайды: құрал дұрыс таңдалған ба.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f2 hl1 n1 n2" data-focus="hl1 n2">
      <div class="step-kicker">2-қадам · 2-сәтсіздік</div>
      <h4>Жоқ құралды шақыру</h4>
      <p>Модель <code>book_hotel</code> құралын «ойдан шығарды», өйткені мұндай ат шындыққа ұқсайды. Қаптама қате қайтарады. Агент нені істей алмайтынын бірден айтқаны немесе тізімде бар құралдармен шешкені дұрыс.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f3 hl2 n1 n2 n3" data-focus="hl2 n3">
      <div class="step-kicker">3-қадам · 3-сәтсіздік</div>
      <h4>Схемада жоқ өріс</h4>
      <p>Модель билеттің «класы» болатынын біледі, сондықтан <code>class</code> өрісін қосты. Схемада ол <code>cabin</code> деп аталады және "economy" немесе "business" мәнін қабылдайды. Бұл екінші деңгейдің қатесі, оны 6-бөлімдегі схема бойынша тексеру ұстайды.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f4 hl3 n1 n2 n3 n4" data-focus="hl3 n4">
      <div class="step-kicker">4-қадам · 4-сәтсіздік</div>
      <h4>Тапсырысты таппай ақша қайтару</h4>
      <p>Ақшаны қайтару үшін тапсырыс нөмірі, ал тапсырысты табу үшін клиент нөмірі керек. Модель екі қадамды өткізіп жіберіп, нөмірдің орнына «соңғы» деп жазды. Бұл үшінші деңгейдің қатесі: тәуелді шақырулар ретімен орындалады (9-бөлім).</p>
    </div>
    <div class="step-panel" data-on="frame ladder f5 hl3 n1 n2 n3 n4 n5" data-focus="hl3 n5">
      <div class="step-kicker">5-қадам · 5-сәтсіздік</div>
      <h4>Бір шақыру қайта-қайта</h4>
      <p>Билеттер сервисі жауап бермейді, ал агент сол шақыруды қатарынан бес рет қайталайды. Өзгеріссіз қайталау ештеңе бермейді, уақыт пен ақшаны жұмсайды. Қосалқы жоспар керек: кідіріс, бір-екі рет қайталау, содан кейін пайдаланушыға хабарлау. Агенттер туралы мақалада мұндай тұйық айналымды тоқтату контроллері қалай ұстайтыны көрсетілген.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f6 hl4 n1 n2 n3 n4 n5 n6" data-focus="hl4 n6">
      <div class="step-kicker">6-қадам · 6-сәтсіздік</div>
      <h4>Болжаммен сатып алу</h4>
      <p>Пайдаланушы күнді де, уақытты да айтпады, ал агент оларды өзі таңдап, 06:10-ға билет сатып алды. Әр жеке шақыру дұрыс, бірақ тапсырма адам қалағандай шешілмеді. Бұл төртінші деңгей: нәтиже тексеріледі, ал қайтпайтын әрекеттің алдында агент сұрауы керек.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Дұрыстыққа тек жұмыс кезінде көрінетін үш өлшем қосылады: тиімділік, сенімділік және қауіпсіздік.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>өлшем</th><th>нені өлшейді</th><th>не үшін маңызды</th></tr>
  <tr><td>тиімділік</td><td>кідіріс, шақыру саны, токендер, баға</td><td>дұрыс жұмыс істейтін агент тым баяу немесе тым қымбат болып шығуы мүмкін</td></tr>
  <tr><td>сенімділік</td><td>таймауттар, қайталаулар, ішінара сәтсіздіктер</td><td>провайдерлер әрдайым жауап бере бермейді, агент мұны еңсеруі керек</td></tr>
  <tr><td>қауіпсіздік</td><td>саясаттар, рұқсаттар, жанама әсерлер</td><td>нәтижедегі зиянды мәтін агентті басқармауы керек</td></tr>
</table></div>

<p>
  Сенімділікті сандармен қараған ыңғайлы: орташа есеппен 80 % жағдайда тапсырманы орындайтын агент кемінде бір сәттілік керек пе, әлде әр жолы сәттілік керек пе, соған байланысты өзін мүлде әртүрлі көрсетеді.
</p>



### Қолмен есептейік: сенімділік

<p>
  Агент тапсырманы <span class="math-inline" data-tex="p = 0{,}8"></span> ықтималдықпен шешсін, ал әрекеттенулер тәуелсіз болсын. Екі сан ыңғайлы: <span class="math-inline" data-tex="k"></span> әрекеттенудің кемінде біреуі сәтті (адам агентті қайта іске қоса алатын жағдайға) және <span class="math-inline" data-tex="k"></span> әрекеттенудің бәрі сәтті (әр клиент бір рет келетін жағдайға).
</p>


<div class="worked-example">
<div class="worked-label">k = 3 әрекеттену</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">бәрі сәтті</div><div class="math-display worked-trace-math" data-tex="P_{\text{бәрі}} = p^k"></div><div class="worked-trace-note">сәттілік ықтималдықтарын көбейтеміз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="0{,}8^3 = 0{,}8 \cdot 0{,}8 \cdot 0{,}8 = 0{,}512"></div><div class="worked-trace-note">небәрі жартысы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">кемінде біреуі</div><div class="math-display worked-trace-math" data-tex="P_{\text{кемінде бір}} = 1 - (1 - p)^k"></div><div class="worked-trace-note">бірден «үшеуі де сәтсіз» ықтималдығын шегереміз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="1 - 0{,}2^3 = 1 - 0{,}008 = 0{,}992"></div><div class="worked-trace-note">әрдайым дерлік</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 8</div><div class="math-display worked-trace-math" data-tex="0{,}8^8 = 0{,}168"></div><div class="worked-trace-note">қатарынан сегіз клиент қатесіз</div></div>
</div>
<p class="worked-reading">Бір ғана p = 0,8 мәні бір сәттілік жеткілікті болса жақсы, ал тұрақтылық маңызды болса нашар көрінеді. τ-bench тестілерінде екінші санды pass^k деп атайды.</p>
</div>

<div class="sv-live" id="relLive">
  <div class="sv-live-head"><strong>Интерактив: бір сәттілік және қатарынан барлық сәттілік</strong>
    <p>Агент тапсырманы p ықтималдықпен шешеді. Көк қисық: k әрекеттенудің кемінде біреуі сәтті. Қызыл қисық: қатарынан k әрекеттенудің бәрі сәтті, әр клиент бір рет келетін қолдау қызметіне осы керек.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="relSvg" viewBox="0 0 560 300" role="img" aria-label="Әрекеттену санына қарай сәттілік ықтималдығы"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="rP"><span>бір әрекеттену сәттілігі p</span> <output id="rPOut"></output></label><input id="rP" type="range" min="0.5" max="0.99" value="0.8" step="0.01"></div>
      <div class="sv-control"><label for="rK"><span>әрекеттену k</span> <output id="rKOut"></output></label><input id="rK" type="range" min="1" max="10" value="3" step="1"></div>
      <div class="sv-metrics"><div class="sv-metric"><span>кемінде біреуі</span><strong id="rAny">—</strong></div><div class="sv-metric"><span>қатарынан k рет</span><strong id="rAll">—</strong></div></div>
      <p class="sv-note">p = 0,8 және k = 3 болғанда кемінде бір сәттілік болатыны анық дерлік (0,992), ал қатарынан үшеуі тек жағдайлардың жартысында болады (0,512).</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('relSvg'); if (!svg) return;
  var P = document.getElementById('rP'), K = document.getElementById('rK');
  P.addEventListener('input', draw); K.addEventListener('input', draw);
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function f(v, d) { return v.toFixed(d).replace('.', ','); }
  var X0 = 50, Y0 = 260, W = 480, H = 230, X = function (k) { return X0 + (k - 1) / 9 * W; }, Y = function (v) { return Y0 - v * H; };
  function draw() {
    var p = +P.value, k = +K.value; document.getElementById('rPOut').textContent = f(p, 2); document.getElementById('rKOut').textContent = k;
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 560, height: 300, fill: '#FFFFFF'}));
    [0, 0.25, 0.5, 0.75, 1].forEach(function (v) { svg.appendChild(el('line', {x1: X0, y1: Y(v), x2: X0 + W, y2: Y(v), stroke: '#EFEDE5'}));
      svg.appendChild(el('text', {x: X0 - 8, y: Y(v) + 4, 'font-size': 12, 'text-anchor': 'end', fill: '#5E5850'}, f(v, 2))); });
    for (var i = 1; i <= 10; i++) svg.appendChild(el('text', {x: X(i), y: Y0 + 18, 'font-size': 12, 'text-anchor': 'middle', fill: '#5E5850'}, String(i)));
    svg.appendChild(el('text', {x: X0 + W / 2, y: Y0 + 36, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#5E5850'}, 'әрекеттену саны k'));
    [['#3576C0', function (k) { return 1 - Math.pow(1 - p, k); }], ['#C30B0A', function (k) { return Math.pow(p, k); }]].forEach(function (c) {
      var d = ''; for (var i = 1; i <= 10; i++) d += (i === 1 ? 'M' : 'L') + X(i) + ' ' + Y(c[1](i));
      svg.appendChild(el('path', {d: d, fill: 'none', stroke: c[0], 'stroke-width': 2.5}));
      svg.appendChild(el('circle', {cx: X(k), cy: Y(c[1](k)), r: 6, fill: c[0], stroke: '#FFFFFF', 'stroke-width': 2})); });
    document.getElementById('rAny').textContent = f(1 - Math.pow(1 - p, k), 3);
    document.getElementById('rAll').textContent = f(Math.pow(p, k), 3);
  }
  draw();
})();
</script>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> шақыруларды төрт деңгейде тексереді: құралды таңдау, аргументтер, рет, тапсырма нәтижесі. BFCL тестілері параллель шақыруларды және ештеңе шақырмай тұра алуды бөлек тексереді. Дұрыстықтан бөлек жылдамдық, сенімділік және қауіпсіздік маңызды: сәттілік үлесі 0,8 болғанда қатарынан үш әрекеттенудің бәрі тек <span class="math-inline" data-tex="0{,}8^3 = 0{,}512"></span> ықтималдықпен сәтті болады.
</div>

---


## 12-бөлім. Жатқа қалпына келтіре алу керек

<div class="end-list">
  <ol>
    <li>Құралдар модельге жаңа деректер, дәл есептеулер, жеке деректер және әрекеттер береді. Оларды пайдасы кідірістен, бағадан және тәуекелден артық болғанда шақырады.</li>
    <li>Модель шақыруды ұсынады, оны орындау-орындамауды бағдарлама шешеді. Пайдаланушыға берілетін жауапты <code>finish(text)</code> құралы деп қарауға болады.</li>
    <li>Шақыру мәтін жазылатын токендермен жазылады: <code>&lt;tool_call&gt;{"name": …, "arguments": …}&lt;/tool_call&gt;</code>. Қаптама жабатын тегте генерацияны тоқтатады.</li>
    <li>Схема ортақ, бірақ модельдер шақыруды әртүрлі форматта жазады; қаптама оларды «нөмір, аты, аргументтер» түріне келтіреді, ал нәтижелерді <code>tool_call_id</code> бойынша сәйкестендіреді.</li>
    <li>Шақырудың қаптамадағы жолы: талдау, тізілімнен іздеу, тексеру, орындау, бақылау. Модель, қаптама және провайдер қателесуі мүмкін.</li>
    <li>JSON Schema синтаксисті, өрістерді, түрлерді және мәндерді тексереді. Бұл шындықты емес, пішінді тексеру.</li>
    <li>Маска рұқсат етілмеген токендерді нөлге теңестіріп, қалғандарын қосындысына бөледі; не рұқсат етілгенін ашық жақшалар стегінен біледі.</li>
    <li>REST: агент HTTP сұрауын өзі жазады және кілтті өзі ұстайды. Function calling: кілт қолданбада. MCP: сервер <code>tools/list</code> пен <code>tools/call</code> береді және өз кілтін ұстайды.</li>
    <li>Тәуелсіз шақырулар параллель: <span class="math-inline" data-tex="4g + \sum t_i"></span> орнына <span class="math-inline" data-tex="2g + \max t_i"></span>. Тәуелділері тек бірінен соң бірі.</li>
    <li>Код құрал ретінде: бір әрекетте көп операция, бірақ құмсалғыш керек. Тексеру: таңдау, аргументтер, рет, нәтиже; сенімділік <span class="math-inline" data-tex="p^k"></span>.</li>
  </ol>
</div>

<p>
  Барлық бөлімнің артында бес қабаттан тұратын бір схема бар: құралдар не қосады (іздеу, есептеу, генерация, әрекеттер), механикасы қалай құрылған (промпттағы схема, токендермен жазылған шақыру, талдау және нөмір), шектеулер не береді (шындық емес, пішін), қандай интерфейстер бар (REST және MCP) және мұның бәрі жүйеге қалай жиналады (тәуелділіктер, параллель шақырулар, тексерулер). Бұл схемада модель бұрынғыша келесі токенді жазады; қалғанын оның айналасындағы бағдарлама істейді.
</p>

<p>
  Барлық бөлімнің коды нағыз Qwen3-0.6B моделімен <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">Google Colab ноутбугында</a> жиналған: құралдары бар чат шаблоны, нағыз шақыру және оны талдау, схема бойынша тексеру, нақты ықтималдықтарға қойылған маска, уақыт өлшенген параллель шақырулар және сенімділік.
</p>

<p class="tiny">
  Схемалар мен виджеттердегі сандар шартты: ауа райы, чектердің сомалары, 7-бөлімдегі ықтималдықтар және 9-бөлімдегі кідірістер мысал үшін ойдан алынған; туынды сандарды скрипт есептеді. CodeAct туралы сандар X. Wang және т.б. мақаласынан алынған. Дереккөздер: Z. Wang және т.б., «What Are Tools Anyway? A Survey from the Language Model Perspective», COLM 2024; X. Wang және т.б., «Executable Code Actions Elicit Better LLM Agents» (CodeAct), ICML 2024; Y. Dong және т.б., «XGrammar», MLSys 2025; S. Patil және т.б., Berkeley Function Calling Leaderboard; S. Yao және т.б., τ-bench, 2024; Model Context Protocol спецификациясы.
</p>

